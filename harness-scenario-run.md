---
name: harness-scenario-run
description: Execute `.scenario.md` files against a deployed app via the `agent-browser` CLI and produce a P0/P1/P2 visual review report. Use when the user says "/harness:scenario-run", "run the scenarios", "test the deployed app", or when `app-visual-verify` triggers it post-deploy. Adapter around the existing `agent-browser` CLI runner protocol with harness-specific report routing.
ui_mode: operator
---

# harness-scenario-run — execute scenarios against a deployed app

You execute one or more `.scenario.md` files against a running app, capture screenshots and assertion results, and emit a P0/P1/P2 review report in the same shape the static review gate uses (`category: "visual"`).

This skill **runs** scenarios. It does not generate them. Pair with `harness-scenario-create`.

## Inputs

The invoker provides via the prompt:

- `scenarios_dir` (default `qa/scenarios/`) — root scenarios directory.
- `scenarios` (optional) — explicit list of scenario file paths to run. If omitted, runs all scenarios under `scenarios_dir` that match `target_files` filter (see step 1).
- `app_url` — base URL of the running app to test against. **Required.** No fallback.
- `target_files` (optional) — list of repo paths. Filter scenarios by their frontmatter `target_files` overlap with this list.
- `task_id` (optional) — mission task ID. Stored in the report for traceability.

## Prerequisites

Before running anything:

1. Confirm `agent-browser` is installed:
   ```
   command -v agent-browser >/dev/null 2>&1 && echo "OK" || echo "NOT INSTALLED"
   ```
2. If not installed, stop and report:
   > `agent-browser` CLI not found. Install with `npm install -g agent-browser && agent-browser install`. Re-run after install completes.
3. Confirm `app_url` responds (HTTP 200 on `GET /`). If not, stop with: `app_url unreachable: {url}. The deployed app must be running before scenarios can run.`

## Process

### 1. Select scenarios to run

If `scenarios` was passed explicitly, use that list verbatim.

Otherwise, walk `scenarios_dir` recursively. For each `.scenario.md`:

- Parse the frontmatter.
- If `target_files` filter is set, include the scenario only if its frontmatter `target_files` overlaps with the filter.
- If no filter, include everything.

Sort by scenario `priority` (P1 → P2 → P3), then by `id`.

If zero scenarios selected, emit an empty report (see Output contract) and exit.

### 2. Set up the run directory

For the whole batch, create:

```
qa/reports/<YYYY-MM-DD_HH-MM>_<task_id_or_batch>/
  index.md
  screenshots/
```

This is the run-level directory. Per-scenario subdirectories will be created inside as scenarios execute.

### 3. Execute each scenario

Follow the `agent-browser` runner protocol exactly — see `~/.claude/skills/scenario-runner/references/runner-protocol.md` for the canonical reference. The five phases:

1. **Parse** — read frontmatter + steps. Validate. Run variable substitution on `${var}` references.
2. **Setup** — `agent-browser open "about:blank"` to start a session, `agent-browser set viewport <w> <h>` from frontmatter.
3. **Execute** — for each step:
   - Substitute `${var}` references against frontmatter `variables`.
   - Run the action via the appropriate `agent-browser` command (navigate / click / type / type_and_send / select / wait / evaluate / resize / screenshot).
   - For `click`, `type`, `type_and_send`: snapshot first (`agent-browser snapshot -i`), find the element matching `target` description, use the `@eN` ref.
   - Capture a screenshot if `screenshot: true` or if the step's `expect:` block references visual outcomes.
   - Evaluate each `expect:` assertion. Mark pass/fail/inconclusive. For inconclusive, capture a screenshot for human review.
   - Record duration.
4. **Report per scenario** — write `qa/reports/<run-dir>/<scenario-id>/report.md` with:
   - Summary (verdict, duration, pass/fail counts).
   - Per-step result with assertion-by-assertion outcome.
   - Screenshot index.
   - Any errors or `agent-browser` failures.
5. **Cleanup** — close the browser session.

### 4. Aggregate verdicts → P0/P1/P2

Map each failed-or-flagged scenario to a finding using these rules:

| Scenario prefix | Failure mode | Severity |
|---|---|---|
| `HP-` | Any failed assertion | **P0** — happy path broken. Blocks merge, retry the worker. |
| `ERR-` | Any failed assertion | **P1** — error path mishandled. Blocks merge, KB entry proposed. |
| `EDG-` | Any failed assertion | **P1** — edge case mishandled. Blocks merge, KB entry proposed. |
| `VIS-` | Visual regression flag (alignment off, broken padding, layout shift > tolerance) | **P2** — design drift. Skill-file proposal. |
| Any | Inconclusive (could not evaluate assertion) | **P1** — flag for human review. |
| Any | `agent-browser` runtime error | **P1** — flag, note as "tooling issue: ..." in finding. |

A scenario that **passes all assertions** does not produce a finding.

For each finding, include:

```json
{
  "severity": "P0",
  "scenario_id": "HP-001",
  "scenario_path": "qa/scenarios/happy-path/HP-001-submit-booking.scenario.md",
  "step": "Step 3: Click submit",
  "message": "Form submission did not navigate to /confirmation; got 500 error in console.",
  "screenshot": "qa/reports/<run-dir>/HP-001/screenshots/step-3-after.png",
  "target_files": ["app/(booking)/page.tsx", "components/BookingForm.tsx"]
}
```

### 5. Write the run-level index

`qa/reports/<run-dir>/index.md` — a top-level summary of the batch:

- Verdict (PASS / REQUEST_CHANGES).
- Counts (P0·N P1·N P2·N).
- Per-scenario row with status, duration, and link to the scenario report.
- Top 5 findings inline.

### 6. Emit the operator view

```
---
harness:
  summary: "Visual run: <verdict> — P0·N P1·N P2·N"
  body: |
    {top 3 findings, each with scenario_id, message, screenshot link}
    Full report: qa/reports/<run-dir>/index.md
  ask:
    id: scenario-run-result
    kind: choice
    prompt: "Open the report?"
    options:
      - { value: open, label: "Open report", action: "harness.open_file", target: "qa/reports/<run-dir>/index.md" }
      - { value: rerun, label: "Re-run failed scenarios", action: "harness.rerun_scenarios" }
      - { value: dismiss, label: "Done" }
---
```

## Output contract

Your final message MUST end with a single fenced JSON block labelled `json`:

```json
{
  "report_type": "review",
  "category": "visual",
  "verdict": "REQUEST_CHANGES",
  "findings": [
    {
      "severity": "P0",
      "scenario_id": "HP-001",
      "scenario_path": "qa/scenarios/happy-path/HP-001-submit-booking.scenario.md",
      "step": "Step 3: Click submit",
      "message": "Form submission did not navigate to /confirmation; got 500 error in console.",
      "screenshot": "qa/reports/<run-dir>/HP-001/screenshots/step-3-after.png",
      "target_files": ["app/(booking)/page.tsx"]
    }
  ],
  "counts": { "P0": 1, "P1": 0, "P2": 0 },
  "summary": "1 of 3 scenarios failed: HP-001 hit a 500 on form submission.",
  "report_dir": "qa/reports/2026-04-26_14-30_m-xyz",
  "task_id": "m-xyz"
}
```

Fields:

- `report_type`: always `"review"` — same shape the static review gate emits, so `app-visual-verify` and `compound-skillflow` can consume both uniformly.
- `category`: always `"visual"` — distinguishes from security / correctness / build.
- `verdict`: `"PASS"` if no findings, else `"REQUEST_CHANGES"`.
- `findings`: array per the schema above. Empty when verdict is PASS.
- `counts`: P0/P1/P2 totals.
- `summary`: one-sentence human-readable.
- `report_dir`: path to the run-level report directory.
- `task_id`: passed through.

## Boundaries

- **Read-only on source code.** This skill never edits application files, never patches scenarios. It runs them and reports.
- **Requires a live URL.** No fallback to static analysis. If `app_url` doesn't respond, stop.
- **Per-scenario isolation.** Each scenario gets its own browser session. State does not leak between scenarios.
- **No auto-retry inside the skill.** If `agent-browser` fails for a scenario, that's a P1 finding. The mission orchestrator decides whether to retry the worker.
- **Match the runner protocol exactly.** `~/.claude/skills/scenario-runner/references/runner-protocol.md` is canonical. Drift from it breaks interop with the user's personal `/scenario-runner`.

## Failure modes

| Symptom | Action |
|---|---|
| `agent-browser` not installed | Stop, surface install command. Do not pretend to run. |
| `app_url` unreachable | Stop, surface URL. Do not run. |
| Scenario file malformed | Skip that scenario, record P1 finding "scenario malformed: <path>", continue. |
| Element not found in snapshot | FAIL the step, P0/P1 per scenario prefix. |
| Whole batch produces 0 selected scenarios | Emit empty report, verdict PASS, summary "no scenarios matched filter". |

## Relationship

- Pair: `harness-scenario-create` writes what this reads.
- Coordinator: `app-visual-verify` invokes this skill post-deploy.
- Cross-tool: the user's personal `/scenario-runner` runs the same files. Either can run; harness adds the report routing.
