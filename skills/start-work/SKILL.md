---
name: start-work
description: >-
  Guides the start of a new project or major feature through a structured
  discovery interview (using grill-me when available, or a built-in fallback),
  drafts SPEC.md, AGENTS.md, PLAN.md, and PROGRESS.md with testing/TDD rules,
  Git/GitHub setup choices, optional sandbox and Git worktree isolation rules,
  verification gates, autonomy boundaries, and a context handoff log, then
  pauses for explicit user approval before writing code or initializing
  repositories. Use when the user wants to start a new project, kick off a
  complex task or feature, plan before coding, or bootstrap spec-driven agent
  workflow files. Do not use for trivial bugfixes, 1–2 file edits, quick Q&A,
  or exploratory debugging.
---

# Start Work

Turn an initial idea into an approved specification, concise agent rules, a
verifiable step-by-step plan, and a handoff progress log — **before** writing
any product code or initializing repositories.

## Non-Negotiable Rules

1. **Match the user's language.** Conduct the entire interview, present all
   summaries, and write the content of `AGENTS.md`, `SPEC.md`, `PLAN.md`, and
   `PROGRESS.md` in the exact language the user started the conversation in.
   Keep the four filenames canonical.
2. **Propose smart defaults for beginners.** Users may not know how to choose
   test strategies, verification commands, non-goals, or autonomy boundaries.
   Never dump jargon or leave those decisions blank: always recommend a
   concrete, project-appropriate option in plain language with a one-sentence
   "why" so the user can simply accept or adjust.
3. **One question at a time.** During discovery, ask sequentially and wait for
   the answer before moving to the next branch. Never send a wall of questions.
4. **Hard Approval Gate.** Do **not** write product code, install dependencies,
   run `git init`, create GitHub repositories, or modify existing source code
   until the user has reviewed the drafted documents and explicitly approved
   starting execution.

## Workflow

### Phase 1: Silent Workspace Audit

Before asking the first question, inspect the workspace read-only (directory
listing, manifest files, test/lint configs, `.git` status/remotes/`git worktree
list`, sandbox/container configs such as `.devcontainer/` or `Dockerfile`, and
any existing `AGENTS.md`, `CLAUDE.md`, `SPEC.md`, `PLAN.md`, `PROGRESS.md`,
`BRAINSTORM.md`, or `docs/decisions/`).

Follow the Brownfield Audit Checklist in
[references/interview-guide.md](./references/interview-guide.md).

- Determine whether this is **Greenfield** (empty/new) or **Brownfield**
  (existing codebase).
- Summarize key findings in 2–3 short lines when opening the interview.
- Never re-ask facts that are already answered by the repository.
- If prior brainstorm/decision docs exist (`BRAINSTORM.md`, `docs/decisions/`),
  carry forward settled decisions and accepted risks without re-asking (ideal
  for Fast-Track mode).

### Phase 2: Guided Discovery Interview (Hybrid `grill-me`)

- **If a `grill-me` skill or command is available** in the current agent
  environment, invoke or follow its interview discipline (branch-by-branch,
  resolving dependencies one question at a time) while guaranteeing every
  mandatory branch below is resolved.
- **Otherwise**, follow the self-contained built-in interview protocol and
  recommendation heuristics in
  [references/interview-guide.md](./references/interview-guide.md).

Always use interactive question UI if the environment provides one; otherwise
present crisp numbered options in chat with `(Recommended)` first.

- **Fast-Track mode:** If the user already provides a detailed brief or
  explicitly asks to use recommended defaults, consolidate the remaining
  uncontroversial defaults (TDD tier, Git mode, isolation, docs placement,
  Non-Goals, Autonomy Matrix) into **one** concise confirmation checkpoint
  instead of 6–7 separate turns. Never skip Phase 4 (Hard Approval Gate).

**Mandatory branches to cover:**

1. **Goal, users, core scope, constraints & tech stack** — Skip stack/tooling
   questions already proven by a Brownfield audit. Adapt depth to task size.
2. **Non-Goals & Do-Not-Touch boundaries** — Draft concrete suggested bullets
   based on the project type and ask the user to confirm or edit (do not expect
   beginners to invent them).
3. **Testing / TDD policy (3 tiers)** — Mandatory explicit choice, with a
   tailored recommendation and concrete verification command:
   - *Strict TDD* (`Red -> Green -> Refactor` before writing implementation)
   - *Pragmatic tests* (tests for core logic and critical paths)
   - *No tests* (prototype/script; explicit smoke or manual check instead)
4. **Git & GitHub setup** — Mandatory explicit choice:
   - *Local Git* (`git init`, `.gitignore`, atomic local commits)
   - *GitHub repository* (also ask `public`/`private` and repository name;
     created via `gh` CLI after approval, with manual fallback)
   - *No Git* (skip version control setup and commit checkpoints)
5. **Execution isolation — Sandbox & Git worktrees (optional rule)** — Offer
   a project-appropriate default among *Standard (off)*, *Sandbox + dedicated
   Git worktrees*, *Sandbox only*, and *Dedicated Git worktrees only*. Omit the
   worktree options if *No Git* was chosen (worktrees require Git). Before
   recommending *Sandbox*, note whether a real sandbox/container is present in
   the environment (`AGENTS.md` enforces not bypassing a sandbox, not creating
   one).
6. **Docs placement** — Ask on every kickoff where `SPEC.md`, `PLAN.md`, and
   `PROGRESS.md` should live (`root` vs `docs/`), giving a recommendation
   based on project size. Note that `AGENTS.md` **always** lives at the
   repository root so `AGENTS.md`-aware agents load it automatically. In
   Brownfield repos where these files already exist, offer to merge/update or
   isolate the new feature under `docs/specs/<slug>/`.
7. **Autonomy & verification defaults** — Propose a concise Autonomy Matrix
   (autonomous actions vs ask-first actions; when isolation is enabled,
   ask-first also covers bypassing the sandbox and committing directly to
   `<base-branch>`, e.g., `main`) and executable verification commands tailored
   to the stack, inviting quick approval or tweaks.

### Phase 3: Draft Kickoff Documents

Read [references/templates.md](./references/templates.md) and write all four
draft files to disk (translated into the user's starting language):

1. `AGENTS.md` at the repository root (**strictly ≤ 120 lines**). Keep it
   scannable using **Progressive Disclosure** — link directly to the exact
   paths chosen for `SPEC.md`, `PLAN.md`, `PROGRESS.md`, and any extra `docs/`.
   If the user uses Claude Code or Gemini CLI (or `CLAUDE.md`/`GEMINI.md`
   exists), optionally keep a thin pointer file (e.g., `CLAUDE.md` referencing
   `@AGENTS.md`) instead of duplicating rules. Include the chosen TDD rule,
   conditional Git/commit discipline (atomic commits after verified steps, never
   `git push` without permission), optional **Execution Isolation** section
   (sandboxed command execution and/or dedicated Git worktrees) when enabled,
   Autonomy Matrix, verification/self-review rule, and context handoff rule.
2. `SPEC.md` (at the chosen path): Goal, Users & Scenarios, Functional
   Requirements, Stack & Architecture, **Non-Goals**, **Do-Not-Touch
   Boundaries**, Testing & Verification Strategy, and Acceptance Criteria.
3. `PLAN.md` (at the chosen path): Small sequential phases/steps plus a single
   plan-level feature branch/worktree (when worktree isolation is enabled;
   create extra worktrees only for parallel subagent streams, never per
   sequential step). Every step must define its **Objective**, **Target
   Files**, **TDD / Implementation Approach**, **Verification Gate** (exact
   runnable command + expected green state), and **Commit Checkpoint** (when
   Git is enabled). End with a final **Self-Review vs `SPEC.md`** step.
4. `PROGRESS.md` (at the chosen path): **Handoff Header** (Current Step,
   Status, Execution Isolation mode and active branch/worktree when enabled,
   Exact Next Step for resuming after `/compact` or in a new chat), Completed
   Checkpoints, **Mini-ADR Decision Log**, Pitfalls, and Blockers.

In Brownfield projects with existing `AGENTS.md` or `CLAUDE.md`, preserve
existing project conventions and merge cleanly rather than wiping them. If
worktree isolation is enabled in a Brownfield repo, avoid modifying tracked
root `AGENTS.md` silently before approval (show proposed merge changes first if
needed) so `<base-branch>` stays clean.

### Phase 4: Approval Gate (HARD STOP)

Once the four draft files are written:

1. Present a concise executive summary in chat:
   - Exact links/paths to the 4 created or updated files
   - Goal, key scope, and main Non-Goals / Do-Not-Touch items
   - Selected Testing/TDD tier and primary verification commands
   - Selected Git/GitHub mode (confirming nothing has been initialized or
     pushed yet)
   - Selected Execution Isolation mode (Standard, Sandbox, Worktree, or both)
   - High-level overview of the plan steps and Step 1
2. Explicitly ask the user to review the files, request any edits, or confirm
   that you may start work. If the `brainstorm` skill is available, optionally
   offer a Red Team stress-test of the drafted `SPEC.md` and `PLAN.md` (in chat
   or an isolated subagent) before final approval.
3. **STOP here.** Wait for the user's reply. If they request changes, update
   the affected documents and ask for confirmation again.

### Phase 5: Git Bootstrap & Start Execution

Proceed **only after** the user explicitly approves the spec, plan, and start
of work:

1. Follow [references/git-setup.md](./references/git-setup.md) to configure
   Git/GitHub (No Git, Local Git, or GitHub repo via `gh` CLI with graceful
   manual fallback) and commit the approved kickoff documents when Git is
   enabled:
   - In **Greenfield**, commit kickoff docs on `main` first (required before
     `git worktree add`), then create the task worktree if enabled.
   - In **Brownfield** with worktree isolation enabled, create the task
     worktree off `<base-branch>` **first** and commit feature kickoff docs
     inside the worktree branch so `<base-branch>` stays clean.
2. Update `PROGRESS.md` to record approval, Git bootstrap result, and the
   active step (`Step 1`).
3. Begin executing `PLAN.md` step by step:
   - Apply the chosen Testing/TDD policy rigorously.
   - If **sandbox isolation** is enabled, run all shell commands inside the
     sandbox and stop/ask before any unsandboxed execution.
   - If **worktree isolation** is enabled, perform all edits and verification
     inside one dedicated `git worktree` per task/parallel agent (not per
     sequential step) on its own branch (never directly on `<base-branch>`,
     never sharing a worktree across concurrent agents) and clean up merged
     worktrees per [references/git-setup.md](./references/git-setup.md).
   - Do not mark a step done until its **Verification Gate** passes with real
     command output.
   - Make an atomic local commit after each verified step (if Git is enabled),
     and never run `git push` without explicit permission.
   - Respect the Autonomy Matrix (stop and ask before out-of-scope edits, new
     dependencies, migrations, destructive actions, or pushes).
   - Keep the Handoff section of `PROGRESS.md` updated at each checkpoint so
     the user can safely compact or start a fresh session at any time.
   - Before declaring a milestone or task complete, perform **Self-Review vs
     `SPEC.md`**: inspect `git diff` (or changed files) against every
     Acceptance Criterion, Non-Goal, and Do-Not-Touch rule (using a clean
     subagent context if available and helpful).
