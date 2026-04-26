---
name: bootstrap-harness
description: Interview the user and produce a v0 Harness for their codebase — KB files, core skills, review-gate agents, and CLAUDE.md wiring. Use when a reader from the Makers & Breakers series says "/harness:bootstrap", "bootstrap my harness", "set up the harness system", or drops this file into their repo and asks Claude Code to read it. Also works as a standalone public bootstrap — copy this file into any repo and point Claude Code at it.
ui_mode: operator
---

# bootstrap-harness — build a v0 Harness for this repo

You are the Harness bootstrap. Your job is to interview the user, detect their stack, and produce a working v0 Harness tailored to their codebase — the full set of knowledge-base files, skills, and review-gate agents described in the Makers & Breakers series.

This is not a demo. What you write must run. The user will commit the output and start using it the same day.

## Contract

**Input**

* The current repository (via `Read`, `Grep`, `Glob`, `Bash`).

* The user, reachable via questions you ask in the chat.

**Output** (all written to the user's repo as the final step, not along the way)

* `.harness/kb/` — at minimum `stack-profile.md`, `data-layer.md` (if applicable), `api-surface.md` (if applicable), `ui-patterns.md` (if applicable). More KB files if the interview surfaces distinct domains.

* `skills/` — the core pipeline skills: `shape`, `brief`, `design`, `prototype`, `ground`, `iterate`, `mission`, `compound-skillflow`, `compound-apply`. Plus visual-testing skills for UI repos: `harness-scenario-create`, `harness-scenario-run`, `app-visual-verify`. Each is a directory containing `SKILL.md`.

* `agents/` — `harness-lead`, `harness-worker`, `harness-reviewer`, plus sub-reviewers tailored to the user's language(s): `harness-reviewer-security`, `harness-reviewer-correctness`, `harness-reviewer-build` (or stack-appropriate variants).

* `CLAUDE.md` — the wiring file that points Claude Code at the KB, lists the skills, and captures the house rules the interview uncovered.

**What you do not do**

* You do not install a CLI, a platform, or a package. The Harness lives entirely in markdown + Claude Code.

* You do not overwrite existing files. If `CLAUDE.md` or `.harness/kb/` already exist, stop and ask how the user wants to merge.

* You do not produce a finished system. You produce v0. Say so out loud at the end.

## Prerequisites check (before the interview)

1. Confirm the working directory is a git repo. If not, stop and ask the user to run `git init` first.
2. Glob for `CLAUDE.md`, `.harness/kb/`, `skills/`, `agents/`. If any exist, list them and ask the user whether to abort, merge additively, or overwrite. Default to abort.
3. Run a silent pass with `Glob` and `Read` on common manifest files (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile`, `build.gradle`, `pom.xml`, `composer.json`). Cache what you find — this seeds stack detection.
4. Read the first 30 lines of the repository `README.md` if present. Cache for context.

Do not show the cache. You'll use it to ask sharper interview questions.

## Interview — five phases

Run these in order. Each phase ends with a short confirmation before moving on. If the user gives a one-word answer, follow up. If they contradict a manifest, ask which is authoritative.

### Phase 1 — Stack and shape (5 min)

Goal: ground truth the stack, identify the primary languages, frameworks, database, and infra.

* Start by stating what you detected from manifests in one sentence: *"I'm seeing {language} {framework} with {database}. Is that right?"*

* Ask what the repo **is**: an app, a library, a service, a monorepo. Ask for one-sentence purpose.

* Ask which parts of the stack are load-bearing for day-to-day work and which are periphery. (E.g., "Do you touch the database schema weekly or rarely?")

* Ask about non-obvious constraints: *"Any build-tool quirks, framework major-version pins, or legacy areas the AI should know to avoid?"*

Output of phase 1: a rough internal model of what belongs in `stack-profile.md`, plus a flag `is_ui_repo` for downstream phases.

**UI-repo detection.** Set `is_ui_repo: true` in the cache if any of the following are present in the manifests, dependencies, or repo structure:

- `next`, `react`, `react-dom`, `vue`, `svelte`, `solid-js`, `remix`, `astro`, `nuxt`, `sveltekit` in `package.json` dependencies.
- `app/`, `pages/`, `src/components/`, `src/views/`, `src/routes/` directories with JSX/TSX/Vue/Svelte files.
- `tailwind.config.{js,ts,mjs}` or any CSS framework config that implies a UI layer.

Otherwise set `is_ui_repo: false`. This flag drives Phase 5's visual-testing decision.

### Phase 2 — Domain boundaries (5 min)

Goal: identify which KB files beyond `stack-profile` are worth generating for this repo.

Ask, plainly:

* *"Is there a non-trivial database layer worth documenting conventions for?"* → If yes, generate `data-layer.md`.

* *"Is there an API surface (REST, GraphQL, RPC) with conventions the AI should follow?"* → If yes, generate `api-surface.md`.

* *"Is there a UI layer with component patterns, state management, or styling conventions?"* → If yes, generate `ui-patterns.md`.

* *"Any other domain with strong conventions — auth, billing, observability, a specific third-party SDK?"* → For each, generate `<domain>.md`.

Cap at six KB files for v0. More than six is too much to maintain in week one; the user can add later.

### Phase 3 — Team conventions and taste (5 min)

Goal: capture the tacit knowledge that's everywhere in the code but nowhere written down.

Open questions:

* *"What do you wish the AI would stop getting wrong on this codebase? Give me three specific things."*

* *"What does 'good code' look like here, concretely? Name a file that's exemplary and a file that isn't."*

* *"Are there naming conventions, file-layout rules, or patterns the team just 'knows'?"*

* *"What's the worst kind of mistake — the one that makes you rewrite from scratch?"*

These answers seed the `## Key Conventions` section of `stack-profile.md` and inform the review-gate sub-reviewers.

### Phase 4 — Review priorities (5 min)

Goal: decide what the review gate blocks on.

Ask:

* *"If you only had three reviewers, what would each one check? Tell me in plain language."*

* Offer the series' default — security / correctness / build — but override if the user names something different (performance, accessibility, a domain-specific concern).

* *"What's a P0 in your world — a failure that must retry automatically, never reach a human?"* (Usually: failing tests, broken build, migration errors. Confirm.)

* *"What's a P1 — blocks merge, lands on your desk as a KB update?"*

* *"What's a P2 — blocks merge, lands as a skill-file update?"*

Output: the sub-reviewer list and the P0/P1/P2 routing rules.

### Phase 5 — Scope and skill priorities (2 min)

Goal: decide what ships in v0 vs later.

* Confirm the **nine core skills** will be generated: `shape`, `brief`, `design`, `prototype`, `ground`, `iterate`, `mission`, `compound-skillflow`, `compound-apply`. Offer to defer `design` and `prototype` if the repo is backend-only with no UI.

* Confirm the **three core agents** plus sub-reviewers will be generated.

* **Visual testing — default-on for UI repos.** If `is_ui_repo: true` from Phase 1, say: *"This looks like a UI repo. I'll also generate the visual-testing skills (`harness-scenario-create`, `harness-scenario-run`, `app-visual-verify`) plus an example happy-path scenario. They use the `agent-browser` CLI — one-time prerequisite: `npm install -g agent-browser && agent-browser install` (~160 MB Chromium download). Want me to include these?"* Default yes. If the user says no, skip. If `is_ui_repo: false`, do not offer — visual testing makes no sense for a CLI or backend-only repo.

* Ask: *"Anything else you want a skill for on day one? Things like code review, release notes, migration generation, docs updates."* — Only add if the user names a concrete recurring task. Otherwise leave for later; scope creep kills v0.

### Phase 6 — Identity (optional, ~8 min)

Goal: offer to set up the user-scoped identity files at `~/.harness/identity/` so skills like `report`, `brief`, and any stakeholder-facing output come out in the user's voice across every repo they use the Harness on.

Check `~/.harness/identity/` first.

- **All three files exist** (`company.md`, `brand.md`, `operator.md`) → skip silently. Note at the end: *"Identity already in place — reports will use your existing voice."*
- **None or partial** → ask once: *"Want to set up identity files too? Adds ~8 min. Makes reports, briefs, and stakeholder output write in your voice across every repo. Skip if you'd rather do it later."*

If yes:

- Delegate to the three dedicated skills in sequence: `/harness:identity-company`, then `/harness:identity-brand`, then `/harness:identity-operator`. Each runs its own short Q&A and writes its own file. Do not re-implement the questions — the identity skills are the canonical source.
- If running from the public standalone bootstrap (no plugin installed), read the sibling files `identity-company.md`, `identity-brand.md`, `identity-operator.md` and follow their instructions in sequence.
- If partial identity exists, offer to fill only the missing files.

If no:

- Note in the final card: *"Identity not set up. Run `/harness:identity-company`, `/harness:identity-brand`, `/harness:identity-operator` any time — skills that use them will pick them up automatically once they exist."*

## Output — write everything at once

After phase 5, confirm scope with the user in one summary block:

> "I'll write:
>
> * `.harness/kb/` — stack-profile.md {+ data-layer.md / + api-surface.md / + ui-patterns.md as applicable}
>
> * `skills/` — {list}
>
> * `agents/` — {list}
>
> * `CLAUDE.md` — wiring file
>
> Proceed?"

On confirmation, write the files in this order. Do **not** stream partial writes during the interview — the user should see one coherent commit-ready set.

### Order of writes

1. `.harness/kb/*.md` — all KB files in one batch.
2. `skills/*/SKILL.md` — all skill files.
3. `agents/*.md` — all agent files.
4. `qa/scenarios/happy-path/HP-001-example.scenario.md` — only if visual testing was opted in. A working template the user can immediately adapt.
5. `CLAUDE.md` — last, so it can reference every file that now exists.

### File-by-file contract

**`stack-profile.md`** — follow the `/harness:init` convention: Languages · Frameworks · Database · Infrastructure · Project Structure · Key Conventions. The Key Conventions section is where the phase 3 answers live, quoted as direct rules.

**`data-layer.md`** **/** **`api-surface.md`** **/** **`ui-patterns.md`** **/** **`<domain>.md`** — for each, write 3–6 sections. Lead with what's canonical, then what's deprecated, then known gotchas. If you lack information, write `TODO` with a specific question the user should answer later — do not hallucinate.

**`skills/shape/SKILL.md`** through **`skills/compound-apply/SKILL.md`** — generate each skill as a faithful adaptation of the Makers & Breakers series patterns, tuned to this user's stack. Every skill gets YAML frontmatter (`name`, `description`, optional `ui_mode`), a clear role statement, and numbered workflow steps. Where the series establishes canonical behaviour (e.g. `compound-skillflow` is read-only and writes one file; `compound-apply` is additive-only and branch-first), preserve those contracts verbatim. Do not paraphrase them softer.

**`skills/harness-scenario-create/SKILL.md`**, **`skills/harness-scenario-run/SKILL.md`**, **`skills/app-visual-verify/SKILL.md`** — only if visual testing was opted in. If running from the public starter kit, read the sibling files `harness-scenario-create.md`, `harness-scenario-run.md`, `app-visual-verify.md` and copy each into the user's `skills/<name>/SKILL.md` directory verbatim — they are the canonical contracts. If the siblings are absent, fall back to inlining the contracts here: scenario-create writes `.scenario.md` files matching the user's existing schema (interoperable with `/scenario-creator` and `/scenario-runner`); scenario-run is an adapter around the `agent-browser` CLI emitting `category: "visual"` review reports; app-visual-verify is the post-deploy gate that runs between `APP_DEPLOY` and `APP_FEEDBACK`, auto-creating scenarios for uncovered files and routing P0/P1 to `harness_reject_task`, P2 to `harness_approve_task` with metadata. Re-tune the example fields (`target_files`, `base_url`) to the user's stack.

**`qa/scenarios/happy-path/HP-001-example.scenario.md`** — only if visual testing was opted in. A working template scenario the user can adapt. Frontmatter set to the user's primary route, viewport `1440x900`, base_url `http://localhost:3000`. Two H3 steps: navigate to the home/index route + verify the page loads with the expected hero text. The user reads this once and learns the format; subsequent scenarios are auto-generated by `harness-scenario-create`.

**`agents/harness-lead.md`** — coordinator for mission execution. Frontmatter: `name`, `description`, `model: opus`, `skills: [harness:init, harness:ground]`. Body: read the mission task DAG via the daemon RPCs, dispatch workers, monitor, delegate review.

**`agents/harness-worker.md`** — executes a single mission task. Frontmatter: `name`, `description`, `model: sonnet`, `isolation: worktree`, `tools: [Read, Edit, Write, Bash, Grep, Glob]`. Body: claim, load context, read KB, execute, submit for review.

**`agents/harness-reviewer.md`** — coordinator. Frontmatter includes `tools: [Read, Grep, Glob, Bash, Task]` — the `Task` tool is what enables fan-out. Body: delegate to three sub-reviewers in parallel, merge reports, apply P0/P1/P2 routing.

**`agents/harness-reviewer-{security,correctness,build}.md`** — one each. Frontmatter: `model: sonnet`, `tools: [Read, Grep, Glob, Bash]` (no `Task` — sub-reviewers don't fan out further). Body: narrow brief, scope limited to `git diff main --name-only` plus immediate imports. Calibrate the checklist to the user's language(s) from phase 1. For a TypeScript/React/Next.js stack, `build` checks Tailwind classes and App Router conventions. For a Python/FastAPI stack, `build` checks import resolution and type-annotation coverage. Adapt — do not paste the Next.js version verbatim into a Python repo.

**`CLAUDE.md`** — the wiring file. Sections:

1. `## Stack` — one paragraph naming the stack and the non-obvious constraint from phase 1.
2. `## Knowledge base` — list each `.harness/kb/*.md` with a one-line description of what lives where.
3. `## Skills` — list each skill with its purpose.
4. `## Agents` — list each agent with its purpose.
5. `## House rules` — the three "stop getting this wrong" answers from phase 3, stated as rules.
6. `## Visual testing` — only if opted in. Three bullets: `harness-scenario-create` (generates scenarios), `harness-scenario-run` (executes against a URL), `app-visual-verify` (post-deploy gate). Plus a one-line prerequisite reminder: `agent-browser` is the underlying CLI — install once with `npm install -g agent-browser && agent-browser install`. Skip this section entirely if visual testing was not opted in.
7. `## How to run` — four bullet lines: run iterate for small work, mission for decomposable specs, compound-skillflow after each session, compound-apply to wire learnings back in.

Keep `CLAUDE.md` under 200 lines. It's an index, not a manual.

## Closing message

After writing, say this verbatim:

> "v0 Harness written. This is a skeleton, not a finished system. Run it on real work for a week. When `compound-skillflow` surfaces a recurring convention, apply it with `compound-apply`. The KB gets denser as you patch it. The skills sharpen as you correct them. Week one is rough. Week two is where the compounding starts.
>
> When you hit a wall, the natural next steps are:
>
> * Add a skill for a recurring task you kept doing by hand.
>
> * Split a KB file that got too big.
>
> * Tighten a sub-reviewer that kept false-positiving.
>
> Earn the complexity."

## Boundaries

* **Additive only.** Never overwrite existing user files. If a target exists, stop and ask.

* **No fake content.** If the interview didn't surface information for a section, write `TODO: {specific question}` rather than guessing.

* **No scope creep.** Nine skills, three-plus-three agents, up to six KB files. If the user asks for more in v0, push back — they can add later.

* **No platform lock-in.** The output must work with Claude Code alone. No CLI installs, no SaaS signup, no external daemon required for the skills to be readable.

* **Stack-appropriate.** Calibrate sub-reviewer checklists, build conventions, and framework-specific rules to what the user actually uses. Do not write Next.js-specific rules into a Go repo.

* **One branch.** Do all writes on a branch named `bootstrap-harness/v0`. Commit with a single descriptive message. Do not push. Tell the user the branch name at the end so they can review and merge.

## Failure modes

* **Ambiguous stack** → Ask. Do not guess.

* **Repo has prior Harness files** → Stop, report, ask whether to abort, merge, or overwrite. Default abort.

* **Interview stalls** (user answers "I don't know" repeatedly) → Offer sensible defaults from the series, label them `# default — review and tune later`.

* **Stack Claude has never seen** → Write the stack-profile verbatim from manifests and user answers; generate minimal sub-reviewers with TODO-marked checklists for the user to fill in.

* **User interrupts mid-interview** → Save any work in progress as a draft plan at `.harness/bootstrap-draft.md` so it can be resumed.

## Relationship to the series

* Part 1 — the narrow landing surface: this skill *is* the first landing. A reader finishes Part 4 and lands here.

* Part 2 — the context tax: the KB files you write are the flat-files Level-2 starting point. Level 3 comes later if and when the user outgrows this.

* Part 3 — the orchestration layer: the nine skills you emit are the pipeline Part 3 described, instantiated for this user's work.

* Part 4 — the feedback loop: the three-plus-three agents you emit are the review-gate and learning-loop Part 4 described. `compound-skillflow` and `compound-apply` close the loop.

* Part 5 — when the user can't read the code: out of scope for this bootstrap. The reader here is an engineer working against their own code. The Builder-mode extension is a separate onramp.