# Kickoff Document Templates (`start-work`)

> **Localization Rule:** Translate **all** headings, table labels, comments,
> and prose inside generated files into the exact language the user started the
> conversation in. Keep the four filenames canonical: `AGENTS.md`, `SPEC.md`,
> `PLAN.md`, and `PROGRESS.md`. Keep code snippets, file paths, and shell
> commands exact.

Replace `<DOCS_DIR>` with `.` (root) or `docs` (or `docs/specs/<slug>`),
depending on the user's choice in Branch F. Remove placeholder comments and
unused conditional blocks before saving.

---

## 1. `AGENTS.md` (Always at Repository Root — Strictly ≤ 120 lines)

Keep `AGENTS.md` crisp and actionable. Use **Progressive Disclosure**: store
details in `SPEC.md`, `PLAN.md`, and `PROGRESS.md` and link to them rather than
duplicating long text here. If the project uses Claude Code or Gemini CLI,
optionally keep a thin root pointer file (e.g., `CLAUDE.md` containing
`@AGENTS.md`) instead of duplicating rules.

```markdown
# AGENTS.md

## Project Overview & Source of Truth
- **Project**: <1-sentence summary of what this project does>
- **Stack**: <language, framework, key tools>
- **Spec (requirements & boundaries)**: [`SPEC.md`](./<DOCS_DIR>/SPEC.md)
- **Plan (steps & verification gates)**: [`PLAN.md`](./<DOCS_DIR>/PLAN.md)
- **Progress (handoff & decisions)**: [`PROGRESS.md`](./<DOCS_DIR>/PROGRESS.md)

Read `PROGRESS.md` first when resuming work in a new session or after `/compact`.

## Essential Commands
- **Install**: `<install command or "N/A">`
- **Run / Dev**: `<run command>`
- **Test**: `<test command or "None (see smoke check)">`
- **Lint / Typecheck**: `<lint/typecheck command or "N/A">`
- **Build / Smoke Check**: `<build or smoke command>`

## Development & Testing Policy
<!-- Include ONLY the tier selected by the user: -->
- *(Tier 1 — Strict TDD)* Write a failing test first (**Red**), implement the
  minimal change to pass (**Green**), then clean up (**Refactor**). Do not add
  production behavior without a test proving the requirement.
- *(Tier 2 — Pragmatic Tests)* Write automated tests for core business logic,
  edge cases, and critical paths alongside or immediately after implementation.
  Skip brittle tests for trivial glue code.
- *(Tier 3 — No Tests / Smoke Check)* Automated test suite is intentionally
  skipped for this scope. Verify every step with the runnable smoke check or
  manual checklist defined in `PLAN.md`.

## Git & Commit Discipline
<!-- If Git is enabled (Local Git or GitHub): -->
- Make one **atomic commit** after each step whose Verification Gate passes.
- Use clear messages (e.g., `feat: ...`, `fix: ...`, `test: ...`, `docs: ...`).
- Never rewrite pushed history (`git push --force`) or commit secrets/env files.
- **Never run `git push`** or create/modify remote resources without explicit
  user permission.
<!-- If No Git was selected, replace this section with: -->
- Version control is disabled for this project. Do not initialize Git unless asked.

## Execution Isolation
<!-- Include this section ONLY if the user enabled Sandbox and/or Worktree isolation; omit completely for Standard mode: -->
- *(If Sandbox enabled)* **Sandbox mandatory**: Run all shell commands (install,
  build, test, lint, scripts) inside a sandboxed environment (client sandbox,
  container, devcontainer, or isolated VM). Never bypass or disable the sandbox
  without explicit user approval; if a command cannot run in the sandbox, stop
  and ask first. If no sandbox is configured in the active environment, warn
  the user and ask before running commands unsandboxed rather than silently
  ignoring this rule.
- *(If Worktree enabled — requires Git)* **Dedicated worktree per agent/task**:
  Use one `git worktree` per feature/task or parallel agent (not per sequential
  step) on a dedicated branch (prefer built-in client worktree isolation when
  available; otherwise `git worktree add -b <branch> .worktrees/<task-slug>
  <base-branch>` with `.worktrees/` in `.gitignore`). Never edit or commit
  directly on `<base-branch>` during feature work, never share a worktree
  between concurrent agents, and clean up merged worktrees with `git worktree
  remove`.

## Autonomy Matrix
- **Do autonomously**: Read files, edit code inside `SPEC.md` scope, write/run
  tests and verification commands <!-- if Sandbox --> inside the sandbox, update
  `PROGRESS.md`, <!-- if Git --> create local atomic commits after green
  verification <!-- if Worktree --> on your dedicated worktree branch.
- **Ask the user first**: Add/remove/upgrade dependencies, run DB migrations,
  delete files or data, modify Do-Not-Touch areas listed in `SPEC.md`, change
  requirements/scope, <!-- if Sandbox --> bypass the sandbox or run unsandboxed
  commands, <!-- if Worktree --> edit/commit directly on `<base-branch>` or
  delete unmerged worktrees, <!-- if Git --> `git push` or create PRs/releases.

## Verification, Self-Review & Handoff
- A step is **not done** until its Verification Gate command passes with real output.
- Keep `PROGRESS.md` updated at each checkpoint (status, decisions, Exact Next Step).
- Before declaring a milestone or task complete, run a **Self-Review** of
  changed files (`git diff` if Git is enabled) against every Acceptance
  Criterion, Non-Goal, and Do-Not-Touch rule in `SPEC.md`. Use a clean-context
  subagent review when available for larger milestones.
- Follow the `SPEC.md` Non-Goals strictly; avoid unrequested refactors.
```

---

## 2. `SPEC.md` (Saved at `<DOCS_DIR>/SPEC.md`)

```markdown
# Specification: <Project / Feature Name>

## 1. Goal & Problem Statement
<What problem this solves and what success looks like in 2–4 crisp sentences.>

## 2. Users & Core Scenarios
- **Primary user(s)**: <who uses this>
- **Core scenarios**:
  1. <Scenario 1 — user action and expected outcome>
  2. <Scenario 2 — user action and expected outcome>

## 3. Functional Requirements
- [ ] **R1**: <Clear, testable requirement>
- [ ] **R2**: <Clear, testable requirement>
- [ ] **R3**: <Clear, testable requirement>

## 4. Technical Stack & Architecture
- **Runtime / Language**: <...>
- **Frameworks / Libraries**: <...>
- **Data / Storage**: <... or "None">
- **Project structure (planned)**:
  - `<path>` — <responsibility>

## 5. Non-Goals (Out of Scope)
Explicitly **not** included in this version (do not implement without approval):
- <Non-goal 1>
- <Non-goal 2>

## 6. Do-Not-Touch Boundaries
Files, modules, or areas that must not be modified without explicit approval:
- <Boundary 1, e.g., secrets/`.env`, unrelated existing modules, CI workflows>

## 7. Testing & Verification Strategy
- **Selected Tier**: <Strict TDD | Pragmatic Tests | No Tests (Smoke Check)>
- **Rationale**: <1-sentence reason>
- **Execution Isolation**: <Standard | Sandbox only | Dedicated Git Worktrees | Sandbox + Dedicated Git Worktrees> — <1-sentence rationale or "No extra isolation required">
- **Test / Lint / Build Commands**:
  - `<command>` — <what it verifies>
- **Smoke Check (if applicable)**: <exact manual or CLI check>
- *(If Tier 3 — No Tests)* **Accepted Risk**: Skipping automated tests is an
  explicit decision for this scope; compensate with smoke checks on each step.

## 8. Acceptance Criteria
The work is complete only when all of the following are true:
- [ ] **AC1**: <Observable, verifiable outcome tied to R1>
- [ ] **AC2**: <Observable, verifiable outcome tied to R2>
- [ ] **AC3**: All planned Verification Gates pass with zero unresolved errors.
- [ ] **AC4**: No Non-Goals were added and no Do-Not-Touch rules were violated.
```

---

## 3. `PLAN.md` (Saved at `<DOCS_DIR>/PLAN.md`)

```markdown
# Execution Plan: <Project / Feature Name>

> **Execution Rule:** Work sequentially. Do not advance to the next step until
> the current step's **Verification Gate** passes and `PROGRESS.md` is updated.
> If a step hits an unexpected design choice or blocker, stop and ask the user.
> <!-- If Sandbox/Worktree enabled: Run all commands inside the sandbox; execute each task/agent stream in its own git worktree branch and clean up after merge. -->

- **Feature Branch / Worktree**: `<branch>` in `<worktree-path>` *(omit if Worktree isolation is off; create separate worktrees only for parallel subagent streams, not sequential steps)*

## Phase 1: Foundation & Setup

### Step 1: <Short imperative title>
- **Objective**: <Concrete outcome of this step>
- **Target Files**: `<file1>`, `<file2>`
- **TDD / Implementation Approach**:
  - <If Strict TDD: Red test to write -> minimal Green code -> Refactor check>
  - <If Pragmatic: what to build + which targeted tests to add>
  - <If No Tests: minimal implementation + smoke check design>
- **Verification Gate**: `<exact command>` -> Expected: <pass condition>
- **Commit Checkpoint**: `<commit message, e.g. feat: ...>` *(omit if No Git)*

## Phase 2: Core Implementation

### Step 2: <Short imperative title>
- **Objective**: <...>
- **Target Files**: `<...>`
- **TDD / Implementation Approach**: <...>
- **Verification Gate**: `<exact command>` -> Expected: <pass condition>
- **Commit Checkpoint**: `<commit message>` *(omit if No Git)*

<!-- Add as many small, verifiable steps as needed (typically 3–8 for an MVP). -->

## Phase N: Final Verification & Self-Review

### Step N: Self-Review against `SPEC.md`
- **Objective**: Verify the entire diff against every Acceptance Criterion,
  Non-Goal, and Do-Not-Touch boundary in `SPEC.md`.
- **Target Files**: All modified/created files (`git diff` if Git is enabled).
- **Review Checklist**:
  - Check every `AC` in `SPEC.md` with evidence (command output or test name).
  - Confirm no stray debug files, secrets, or out-of-scope edits.
  - Run full verification suite end-to-end.
  - Update `PROGRESS.md` with final status and summary.
- **Verification Gate**: `<full test/lint/build or smoke command>` -> Expected: green
- **Commit Checkpoint**: `docs: finalize progress after self-review` *(omit if No Git)*
```

---

## 4. `PROGRESS.md` (Saved at `<DOCS_DIR>/PROGRESS.md`)

Designed as a **session handoff sheet** so work survives `/compact` or a fresh
chat without losing context.

```markdown
# Progress & Handoff Log

## Current Handoff State
- **Status**: `Awaiting Approval` <!-- Awaiting Approval | In Progress | Blocked | Complete -->
- **Current Phase / Step**: `Phase 0 — Kickoff Docs Drafted`
- **Last Updated**: `<YYYY-MM-DD>`
- **Git Mode**: `<Local Git | GitHub (pending setup) | No Git>`
- **Execution Isolation**: `<Standard | Sandbox only | Worktree only | Sandbox + Worktree>`
- **Active Branch / Worktree**: `<branch>` (`<path>`) *(omit if Worktree isolation is off)*
- **Exact Next Step**: Wait for user review and explicit approval of `SPEC.md`,
  `AGENTS.md`, and `PLAN.md`, then execute Phase 5 (Git bootstrap & Step 1).

## Completed Checkpoints
- [x] Silent workspace audit completed
- [x] Discovery interview completed (TDD tier: `<tier>`, Git mode: `<mode>`,
  isolation: `<mode>`, docs placement: `<path>`)
- [x] Draft kickoff documents created (`AGENTS.md`, `SPEC.md`, `PLAN.md`,
  `PROGRESS.md`)
- [ ] User approval received
- [ ] Git / GitHub initialized *(remove if No Git)*
- [ ] Task worktree created (`<path>` on `<branch>`) *(remove if Worktree isolation is off)*
- [ ] Step 1: <title>

## Decision Log (Mini-ADR)
| Date | Decision | Rationale | Alternatives Considered |
| :--- | :--- | :--- | :--- |
| `<YYYY-MM-DD>` | Testing tier: `<tier>` | `<1-line reason>` | `<other tiers>` |
| `<YYYY-MM-DD>` | Git mode: `<mode>` | `<1-line reason>` | `<other modes>` |
| `<YYYY-MM-DD>` | Execution isolation: `<mode>` | `<1-line reason>` | `<other options>` |
| `<YYYY-MM-DD>` | Docs placement: `<path>` | `<1-line reason>` | `<other placement>` |

## Pitfalls & Lessons Learned
- *(Record non-obvious traps, gotchas, or environment quirks discovered during work.)*

## Blockers & Open Questions
- *(None — awaiting initial user approval.)*
```
