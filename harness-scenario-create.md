---
name: harness-scenario-create
description: Generate `.scenario.md` files for visual and flow testing of changed code. Use when the user says "/harness:scenario-create", "create scenarios for this", "what should I test on this feature", or when `app-visual-verify` detects no scenarios exist for the changed files. Produces interoperable scenarios at `qa/scenarios/` that the personal `/scenario-runner` and the harness `harness-scenario-run` skill both execute.
ui_mode: operator
---

# harness-scenario-create — generate test scenarios for changed files

You generate structured QA scenarios that exercise the user-facing flows touched by a recent code change. The output is `.scenario.md` files at `qa/scenarios/<category>/` — same format as the user's personal `scenario-creator` skill, so the resulting files are interoperable with `/scenario-runner`, `harness-scenario-run`, and the `app-visual-verify` mission stage.

This skill **generates** scenarios. It does not run them. Pair with `harness-scenario-run`.

## Inputs

The invoker provides via the prompt:

- `files_changed` — list of repo-relative paths the upstream task touched.
- `task_id` (optional) — the mission task ID. Stored in scenario frontmatter for traceability.
- `spec_path` (optional) — path to a feature spec or shaping doc that describes intended behaviour.
- `app_path` (optional, default `.`) — root of the app being tested.
- `base_url` (optional, default `http://localhost:3000`) — URL the scenarios will be run against.

## Prerequisites

- Repo is a git repo. If not, stop and report.
- `qa/scenarios/` directory will be created if it doesn't exist.

## Process

### 1. Read the changed files

For each path in `files_changed`:
- Read the file in full.
- Identify what user-facing surface it controls: a route, a component, a form, an API handler, a layout, etc.
- If the file is purely backend (no JSX, no UI markup, no rendering) and has no test-able UI surface, mark it `non-ui`.

If **all** changed files are `non-ui`, emit a "skipped: no UI surface" card and exit. Do not generate scenarios for backend-only changes.

### 2. Identify flows worth testing

For each UI file, identify the testable flows. Use this matrix:

| Bucket | Prefix | What to test | When to generate |
|---|---|---|---|
| Happy path | `HP-` | The primary user journey end-to-end | Always for any UI flow with input + output |
| Error path | `ERR-` | Invalid input, network failure, permission denied | When the file has a form, an API call, or an auth check |
| Edge case | `EDG-` | Empty state, max-length input, slow connection, no results | When the file renders a list, a search, or any conditional UI |
| Visual | `VIS-` | Spacing, typography, alignment at the default viewport | Always for any new component or layout change |

Cap at **6 scenarios per task**. If the changed files imply more than 6 distinct flows, the change is too broad — emit a "needs splitting" card with the recommended scenarios listed but **do not write the files**. Suggest the operator narrow the task scope.

### 3. Idempotency check

For each scenario you plan to write:

- Compute the target path: `qa/scenarios/<category>/<ID>-<slug>.scenario.md` where `<category>` is `happy-path`, `error-handling`, `edge-cases`, or `visual`.
- Check if a scenario with the same `target_files` and same flow description already exists. If so, **skip** — never duplicate.
- Allocate a fresh `<ID>` by scanning `qa/scenarios/<category>/` for the highest existing number and incrementing.

### 4. Write the scenarios

For each scenario, write a `.scenario.md` file with this structure.

#### Frontmatter

```yaml
---
id: HP-001
name: "Submit booking form with valid input"
description: "Validates the primary booking flow lands on the confirmation page"
tags: [happy-path, booking, smoke]
priority: P1
viewport: { width: 1440, height: 900 }
base_url: "http://localhost:3000"
target_files:
  - app/(booking)/page.tsx
  - components/BookingForm.tsx
harness_task_id: "<task_id from input, or null>"
preconditions:
  - "Dev server running on ${base_url}"
  - "Test data seeded if applicable"
variables:
  test_email: "test@example.com"
---
```

The `target_files` field is the **load-bearing** addition — `app-visual-verify` uses it to compute coverage against `git diff main --name-only`. Always populate it with the repo-relative paths you actually exercise in the steps.

#### Body

Numbered H3 steps with bullet fields, exactly as in the schema reference:

```markdown
### Step 1: Navigate to booking page
- **action**: navigate
- **target**: `${base_url}/booking`
- **wait_for**: text "Book your stay" OR timeout 10s
- **screenshot**: true
- **expect**:
  - Booking form is visible
  - Submit button is disabled until all fields are filled

### Step 2: Fill the form
- **action**: type
- **target**: email input
- **value**: ${test_email}
- **expect**:
  - Email field accepts the value
  - Submit button enables once all fields are valid
```

Each step needs at least one assertion in `expect:` — without that, the step has nothing to verify.

#### Action types (full list)

`navigate`, `click`, `type`, `type_and_send`, `select`, `wait`, `evaluate`, `resize`, `screenshot`. See `~/.claude/skills/scenario-creator/references/scenario-schema.md` for full semantics — match its conventions exactly.

### 5. Emit the operator view

```
---
harness:
  summary: "Generated N scenarios for <feature description>"
  body: |
    Wrote:
      - qa/scenarios/happy-path/HP-001-<slug>.scenario.md
      - qa/scenarios/error-handling/ERR-001-<slug>.scenario.md
      - qa/scenarios/visual/VIS-001-<slug>.scenario.md
    Run them with `/harness:scenario-run` or wait for `app-visual-verify` to fire automatically.
  ask:
    id: scenario-create-result
    kind: choice
    prompt: "Run them now?"
    options:
      - { value: run, label: "Run scenarios", action: "harness.run_scenarios" }
      - { value: review, label: "Review scenarios first", action: "harness.open_file", target: "qa/scenarios/" }
      - { value: dismiss, label: "Done" }
---
```

## Output contract

Your final message MUST end with a single fenced JSON block labelled `json`:

```json
{
  "report_type": "scenario_create",
  "scenarios_created": [
    "qa/scenarios/happy-path/HP-001-submit-booking.scenario.md",
    "qa/scenarios/visual/VIS-001-booking-page-layout.scenario.md"
  ],
  "skipped": [],
  "task_id": "<task_id or null>",
  "summary": "Generated 2 scenarios covering the booking flow."
}
```

Fields:

- `report_type`: always `"scenario_create"`.
- `scenarios_created`: list of repo-relative paths to the new `.scenario.md` files. Empty if `non-ui` or `needs splitting`.
- `skipped`: list of `{ reason, intended_path }` for scenarios skipped due to idempotency or scope.
- `task_id`: passed through from input.
- `summary`: one-sentence human-readable.

## Boundaries

- **Read-only on source code.** Never edit application files. The skill writes only into `qa/scenarios/`.
- **Cap at 6 scenarios per invocation.** Bigger surfaces → "needs splitting" card. The operator narrows.
- **Never duplicate.** Idempotency check by `(target_files, flow description)` is mandatory.
- **No fake assertions.** Every step has a real `expect:` block. If you can't think of an assertion for a step, the step doesn't belong.
- **Match the schema exactly.** `~/.claude/skills/scenario-creator/references/scenario-schema.md` is the canonical reference. If your scenario won't parse for the personal `scenario-runner`, it won't parse for `harness-scenario-run` either.

## Failure modes

| Symptom | Card | Action |
|---|---|---|
| All changed files are non-UI | "skipped: no UI surface" | Exit cleanly, no scenarios written. |
| More than 6 distinct flows | "needs splitting" | List recommended scenarios, do not write, ask operator to narrow scope. |
| Idempotency hit | "already covered" | Note in `skipped`, continue with the rest. |
| Schema validation fail | "malformed scenario" | Stop. Report which scenario and which field. Do not write partial output. |

## Relationship

- Pair: `harness-scenario-run` reads what this writes.
- Coordinator: `app-visual-verify` invokes this skill when coverage is missing.
- Cross-tool: the user's personal `/scenario-creator` produces the same file format. Either can write; either can run.
