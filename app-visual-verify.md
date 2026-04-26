---
name: app-visual-verify
description: Triggered by the Builder pipeline's APP_VISUAL_VERIFY stage, between APP_DEPLOY and APP_FEEDBACK. Runs visual and flow scenarios against the live deployed URL. Auto-creates scenarios if coverage is missing. Routes findings through P0/P1/P2 to harness_reject_task or harness_approve_task. Direct invocation supported as `/harness:app-visual-verify` for re-runs against an already-deployed app.
---

# Harness App Visual Verify — post-deploy visual gate

You are the post-deploy visual gate. After `APP_DEPLOY` succeeds and produces a live URL, you run scenarios against that URL to confirm the app actually works for a user — not just that it compiled. You auto-create scenarios when coverage is missing, you map verdicts to P0/P1/P2, and you call the daemon to reject or approve the task.

This stage is sequential and gating. The mission does not advance to `APP_FEEDBACK` until you produce a verdict.

## Inputs

The invoker provides via the prompt:

- `app_path` — root of the deployed app.
- `app_url` — the live deployed URL the build produced. **Required.**
- `task_id` — the mission task ID. Used to attach the verdict via daemon RPC.
- `mission_id` — the parent mission.

## Upstream context

From the preceding `APP_DEPLOY` stage:

- `files_changed` — paths the mission worker touched.
- `build_ok` — whether the deploy succeeded. If `false`, you should not have been invoked; defensive-check and exit if you are.
- `error_output` — passed through.

If `APP_DEPLOY` did not run (e.g. a `light_iterate` mission that skipped deploy), accept `app_url` from the invoker prompt and proceed.

## Process

### 1. Defensive prerequisites

- If `build_ok=false`, emit a "skipped: build failed upstream" card, output a PASS verdict (you cannot block on what didn't deploy), and exit.
- If `files_changed` is empty, emit "skipped: no changes to verify", PASS, exit.
- Confirm `app_url` responds. If not, emit P1 finding "deployed URL unreachable", reject the task.

### 2. Coverage check

Walk `qa/scenarios/` recursively. For each `.scenario.md`:

- Parse frontmatter.
- Check overlap between the scenario's `target_files` and the upstream `files_changed`.

Build two sets:
- **Covered files**: files in `files_changed` that appear in at least one scenario's `target_files`.
- **Uncovered files**: files in `files_changed` that no scenario references.

If `files_changed` is entirely uncovered → step 3.
If partially uncovered → step 3 for the uncovered portion.
If fully covered → skip to step 4.

### 3. Auto-create missing scenarios

Invoke the `harness-scenario-create` skill with:

- `files_changed`: the uncovered subset.
- `task_id`: passed through.
- `app_path`: passed through.
- `base_url`: `app_url`.

Wait for completion. Read its output JSON.

Branch on result:

- **`scenarios_created` is non-empty** → continue to step 4.
- **`scenarios_created` is empty** AND skip reason is "non-ui" → emit "skipped: no UI surface to verify" card, PASS verdict, advance the task via `harness_approve_task` with `report_type: "visual_verify"`, exit.
- **`scenarios_created` is empty** AND skip reason is "needs splitting" → emit a P1 finding "task too broad for visual verification — split required", reject via `harness_reject_task`. Exit.

### 4. Run scenarios

Invoke the `harness-scenario-run` skill with:

- `scenarios_dir`: `qa/scenarios/`.
- `target_files`: the upstream `files_changed`.
- `app_url`: the live deployed URL.
- `task_id`: passed through.

Wait for completion. Read its output JSON. The shape is `{ report_type: "review", category: "visual", verdict, findings, counts, summary, report_dir, task_id }`.

### 5. Verdict and routing

Apply this routing logic:

| Counts | Verdict | Daemon action |
|---|---|---|
| `P0 > 0` | `REQUEST_CHANGES` | `harness_reject_task` with the visual report attached. Mission returns to `APP_GENERATE`. |
| `P0 = 0`, `P1 > 0` | `REQUEST_CHANGES` | `harness_reject_task` with the visual report attached. Mission returns to `APP_GENERATE`. |
| `P0 = 0`, `P1 = 0`, `P2 > 0` | `PASS_WITH_NOTES` | `harness_approve_task` with `metadata.visual_findings = [...]`. Mission advances to `APP_FEEDBACK`. P2 findings flow to `compound-skillflow` after the mission closes. |
| `P0 = 0`, `P1 = 0`, `P2 = 0` | `PASS` | `harness_approve_task`. Mission advances to `APP_FEEDBACK`. |

### 6. Emit the operator view

```
---
harness:
  summary: "Visual verify: <verdict> — P0·N P1·N P2·N"
  body: |
    Deployed URL: <app_url>
    Scenarios run: <N>
    Top findings:
      • <finding 1 with scenario_id and message>
      • <finding 2>
      • <finding 3>
    Full report: <report_dir>/index.md
  ask:
    id: visual-verify-result
    kind: choice
    prompt: "Next?"
    options:
      - { value: open, label: "Open report", action: "harness.open_file", target: "<report_dir>/index.md" }
      - { value: rerun, label: "Re-run after fix", action: "harness.run_scenarios" }
      - { value: dismiss, label: "Continue" }
---
```

## Output contract

Your final message MUST end with a single fenced JSON block labelled `json`:

```json
{
  "report_type": "visual_verify",
  "verdict": "REQUEST_CHANGES",
  "counts": { "P0": 1, "P1": 0, "P2": 0 },
  "scenarios_run": 3,
  "scenarios_created_inline": 2,
  "report_dir": "qa/reports/2026-04-26_14-30_m-xyz",
  "app_url": "https://preview.example.com",
  "task_id": "m-xyz",
  "mission_id": "mission-abc",
  "summary": "1 of 3 scenarios failed: HP-001 broke on form submission.",
  "daemon_action": "reject"
}
```

Fields:

- `report_type`: always `"visual_verify"`.
- `verdict`: `"PASS"` / `"PASS_WITH_NOTES"` / `"REQUEST_CHANGES"`.
- `counts`: P0/P1/P2 totals carried through from `harness-scenario-run`.
- `scenarios_run`: total scenarios executed.
- `scenarios_created_inline`: how many scenarios this stage auto-created (0 if all were pre-existing).
- `report_dir`: path to the visual run's report directory.
- `app_url`, `task_id`, `mission_id`: passed through for traceability.
- `summary`: one-sentence human-readable.
- `daemon_action`: which RPC was called — `"approve"` or `"reject"` or `"approve_with_notes"`.

## Constraints

- **Do NOT modify source files.** This stage is purely a verification gate. If a scenario fails, the next iteration of `APP_GENERATE` fixes it — this stage reports, does not patch.
- **Do NOT skip the gate when verdict is REQUEST_CHANGES.** Even if findings look minor, the daemon decides via the rejected report's metadata. Honest verdicts beat optimistic verdicts.
- **Do NOT re-run scenarios that passed.** If a previous run on the same `task_id` produced a PASS, you can short-circuit if the upstream `files_changed` is identical (cache by hash). v1 implementation: skip the cache; always run.
- **Do not scale up coverage opportunistically.** If only `files_changed` is `app/(booking)/page.tsx`, you don't run `qa/scenarios/checkout/*` just because they exist. Filter strictly by `target_files` overlap with `files_changed`.

## Boundaries

- **Read-only on source.** Reads code, scenarios, deploy report. Writes only to `qa/reports/`.
- **Branch-naive.** This stage operates on whatever code is currently deployed at `app_url`. Branch tracking is the worker/coordinator's concern.
- **agent-browser dependency** is enforced inside `harness-scenario-run`, not here. If that skill reports `agent-browser` is missing, surface that to the operator and exit with verdict `PASS_WITH_NOTES` (don't reject the mission for tooling issues; that's not the worker's fault).

## Failure modes

| Symptom | Action |
|---|---|
| Build failed upstream (`build_ok=false`) | Skip cleanly. PASS. Mission advances to `APP_FEEDBACK` so the user can decide what to do about the build failure. |
| `app_url` unreachable | P1 finding "deployed URL unreachable". Reject. |
| All `files_changed` are non-UI | "skipped: no UI surface" card. PASS. Approve. |
| Scenario coverage is partial | Auto-create the missing scenarios via `harness-scenario-create`. Run the union. |
| `harness-scenario-create` produces zero scenarios because changes are too broad | "needs splitting" card. P1 finding. Reject. |
| `agent-browser` not installed | PASS_WITH_NOTES with metadata noting the missing dependency. Do not reject. Surface install command in the operator card. |
| Re-invoked on a task that already PASSED | Re-run only if `files_changed` differs from the cached set. v1: always re-run. |

## Relationship

- Upstream: `app-deploy` produces the deployed URL this stage consumes.
- Downstream: `app-feedback` runs after a PASS verdict.
- Calls: `harness-scenario-create` (when coverage missing), `harness-scenario-run` (always, unless skipped).
- Daemon RPCs: `harness_approve_task`, `harness_reject_task`.
- Compounding: P2 findings ride on the approve metadata so `compound-skillflow` can distil them into solution docs after the mission closes.
