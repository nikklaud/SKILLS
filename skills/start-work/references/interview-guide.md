# Discovery Interview Guide (`start-work`)

Use this reference during **Phase 1 (Silent Workspace Audit)** and **Phase 2
(Guided Discovery Interview)**. Always communicate with the user in the exact
language they started the conversation in.

---

## 1. Brownfield Audit Checklist (Run Silently First)

Before asking any question, inspect the workspace read-only:

- **Directory layout**: top 2–3 levels, existing `src/`, `app/`, `tests/`,
  `docs/`, scripts.
- **Language & manifests**: `package.json`, `pyproject.toml`,
  `requirements.txt`, `Cargo.toml`, `go.mod`, `pom.xml`, `*.csproj`,
  `Makefile`, `justfile`, `Dockerfile`.
- **Quality & test tooling**: existing test scripts, pytest/vitest/jest/go
  test configs, linters/formatters (ESLint, Ruff, Clippy, Biome), typecheckers
  (`tsconfig.json`, mypy/pyright), CI workflows (`.github/workflows/`).
- **Version control**: `.git` directory presence, `git status`, current branch,
  `git remote -v`, `git worktree list` (existing worktrees).
- **Sandbox / container configs**: `.devcontainer/`, `Dockerfile`,
  `docker-compose*`, Nix, or custom sandbox configs.
- **Existing agent & planning docs**: `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`,
  `.cursorrules`, `SPEC.md`, `PLAN.md`, `PROGRESS.md`, `docs/specs/`,
  `BRAINSTORM.md`, `docs/decisions/`.

**Audit output rule:** When opening the interview, summarize what you found in
2–3 concise lines (or note that the folder is empty / Greenfield). Do **not**
ask questions whose answers are already clearly established by the codebase.

---

## 2. Built-In Interview Protocol (Hybrid `grill-me`)

- If a `grill-me` skill is installed/available in the environment, follow its
  branch-by-branch interviewing style while ensuring every mandatory branch in
  Section 4 is answered.
- If `grill-me` is not available, run this standalone protocol:
  1. **One question per turn.** Wait for the user's answer before asking the
     next question.
  2. **Walk down the design tree.** Resolve upstream decisions (goal, scope,
     stack) before downstream ones (testing commands, folder placement).
  3. **Use structured choices.** Use the environment's interactive question
     tool if available; otherwise present 2–4 numbered options in chat.
  4. **Lead with `(Recommended)`.** Put the best default first with a concise
     one-sentence plain-language explanation of *why* it fits.
  5. **Keep it proportional.** Aim for ~4–5 questions for a small script or
     focused feature, and ~7–10 questions for a full greenfield project.
  6. **Confirm concrete proposals instead of quizzes.** For concepts beginners
     often struggle to define (Non-Goals, Do-Not-Touch, Verification Gates,
     Autonomy Matrix), draft smart bullets yourself and ask the user to accept
     or tweak them.
  7. **Fast-Track option.** When the user gives a comprehensive initial brief
     or explicitly asks to accept smart defaults, present a single compact
     summary of proposed defaults (Non-Goals, TDD tier, Git mode, isolation,
     docs placement, Autonomy Matrix) for one-shot confirmation or tweaks, then
     move straight to Phase 3 (still enforcing the Phase 4 Hard Approval Gate).

---

## 3. Beginner-Friendly Recommendation Heuristics

Use this table to pick smart defaults when the user is unsure:

| Project / Task Type | Recommended TDD Tier | Typical Verification Gate | Recommended Git Mode | Recommended Docs Placement | Recommended Isolation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Quick script / prototype / experiment** | No tests (smoke check) | Run script on sample input + check exit code/output | Local Git (or No Git if throwaway) | `root` (easy to find & delete later) | Standard (off) (or Sandbox only for untrusted inputs) |
| **Web app / frontend / fullstack** | Pragmatic tests (core logic + key flows) | Test runner + typecheck + build (`npm test && npm run typecheck && npm run build`) | GitHub repo (private by default) or Local Git | `docs/` (keeps app root clean) | Standard (solo) or Sandbox + Worktree (multi-agent / parallel work) |
| **Backend API / service / payments / data** | Strict TDD (`Red -> Green -> Refactor`) | Unit + integration tests + linter (`pytest && ruff check` / `go test ./...`) | GitHub repo (private by default) | `docs/` | Sandbox + Worktree (or Sandbox only for solo sequential work) |
| **Library / SDK / CLI tool** | Strict TDD (`Red -> Green -> Refactor`) | Unit tests + typecheck/build + CLI help/smoke check | GitHub repo (public if open-source) | `docs/` | Sandbox only or Sandbox + Worktree (multi-agent) |
| **Brownfield feature in existing repo** | Match repo maturity; Strict TDD for critical logic, Pragmatic otherwise | Reuse repo's exact existing test/lint/build commands | Keep existing Git setup (never re-init) | `docs/specs/<slug>/` if root docs belong to the repo | Sandbox + Worktree (protects existing main tree) |

When explaining a technical term to a beginner (e.g., *Strict TDD*, *smoke
check*, *typecheck*, *atomic commit*, *sandbox*, *git worktree*), use one short
plain-language phrase — never an academic lecture.

---

## 4. Mandatory Branches

Ensure all seven branches below are resolved before moving to Phase 3 (or
confirmed together in Fast-Track mode).

### Branch A: Goal, Scope & Stack
- What problem are we solving, and what does "done" look like for the first
  working version (MVP)?
- Who uses it (just you, a team, public users)?
- Tech stack / runtime / key constraints (skip if already clear from Brownfield
  audit). If the user is unsure, recommend one simple, mainstream stack with a
  1-line reason.

### Branch B: Non-Goals & Do-Not-Touch Boundaries
Do **not** ask an open-ended question like "What are your non-goals?" Instead,
propose a short, tailored list and ask the user to confirm or tweak:
- **Non-Goals (Out of Scope)**: e.g., auth, admin UI, deployment, multi-language
  i18n, performance tuning beyond basic needs.
- **Do-Not-Touch Boundaries**: e.g., existing unrelated modules, database
  schemas outside this task, CI configs, secrets/env files.

### Branch C: Testing & TDD Policy (Mandatory Question)
Ask explicitly which of the 3 tiers to enforce, highlighting the recommended
option and showing the concrete verification command you plan to use:

1. **Strict TDD (`Red -> Green -> Refactor`)** — Write a failing test first,
   write the minimal code to make it pass, then refactor. Best for core
   business logic, APIs, libraries, and bug-prone areas.
2. **Pragmatic tests** — Implement core features alongside/followed by targeted
   tests for critical logic and happy/error paths. Best for UI-heavy apps and
   balanced iteration speed.
3. **No tests (smoke / manual check)** — Skip automated test suites; verify
   each step with an explicit runnable smoke command or checklist. Best for
   throwaway scripts, spikes, and quick prototypes.

If the user picks tier 1 or 2 in a Greenfield project, recommend a standard
test runner for the chosen stack (e.g., `pytest`, `vitest`, `cargo test`,
`go test`).

### Branch D: Git & GitHub Setup (Mandatory Question)
Adapt based on the workspace audit:

- **If no `.git` exists yet**, offer:
  1. **Local Git repository** — Initialize `.git` on `main`, generate
     `.gitignore`, commit verified steps locally (no external upload).
  2. **GitHub repository** — Same as Local Git, plus create and link a remote
     repo on GitHub via `gh` CLI (with clear manual instructions if `gh` is
     unavailable).
  3. **No Git** — Skip version control initialization and commit checkpoints.
- **If the user selects GitHub repository**, ask a quick follow-up:
  - Visibility: `private` (Recommended default for personal/work projects) vs
    `public` (for open-source).
  - Repository name (suggest a clean slug derived from the folder/project name).
- **If `.git` already exists (Brownfield)**, confirm that you will keep the
  existing repo/remotes as-is and only enforce atomic local commits (never
  `git push` without permission).

### Branch E: Execution Isolation — Sandbox & Git Worktrees (Optional Rule)
Ask whether to add an optional Execution Isolation rule to `AGENTS.md` (lead
with `(Recommended)` and a 1-sentence plain-language "why"):

- **Sandbox reality check:** `AGENTS.md` is a behavioral rule (it prevents
  bypassing a sandbox), not a sandbox runtime. Check the Phase 1 audit and
  active environment first — if no sandbox or container is configured, tell the
  user plainly that enabling *Sandbox* makes unsandboxed commands ask-first
  until a client sandbox or container is active.
- **If Git is enabled (Local Git or GitHub)**, offer:
  1. **Standard workspace (off)** — Work in the default workspace without extra
     sandbox or worktree rules.
  2. **Sandbox + dedicated Git worktrees** — Agents must run all shell commands
     inside a sandbox (no unsandboxed bypass without approval) and work in their
     own `git worktree` branch (never directly on `<base-branch>`).
  3. **Sandbox only** — Agents must run all shell commands inside a sandbox,
     without the overhead of separate worktrees.
  4. **Dedicated Git worktrees only** — Each agent or parallel task works in
     its own `git worktree` branch, without extra sandbox rules.
- **If `No Git` was chosen in Branch D**, omit the worktree options and offer
  only **Standard workspace (off)** vs **Sandbox only** (briefly noting that
  Git worktrees require Local Git or GitHub).
- **If worktrees are selected**, use **one worktree per feature/task or per
  parallel agent** (not one per sequential step) and briefly confirm the path
  default: prefer the agent client's built-in worktree isolation when
  supported; otherwise default to `.worktrees/<task-slug>` (gitignored, works
  inside workspace-scoped sandboxes), with sibling directory
  `../<repo>-wt-<task-slug>` as an alternative if outside-repo writes are
  permitted and preferred.

### Branch F: Documentation Placement (Mandatory Question)
Ask on **every** kickoff where `SPEC.md`, `PLAN.md`, and `PROGRESS.md` should
be saved (remind the user that `AGENTS.md` always stays at the root so
`AGENTS.md`-aware agents load it automatically; Claude Code / Gemini CLI users
can keep a thin `CLAUDE.md` / `GEMINI.md` pointer to `@AGENTS.md`):

1. **Repository root** (`AGENTS.md`, `SPEC.md`, `PLAN.md`, `PROGRESS.md`) —
   Recommended for small projects and single-purpose repos where everything
   should be visible immediately.
2. **`docs/` folder** (`AGENTS.md` at root + `docs/SPEC.md`, `docs/PLAN.md`,
   `docs/PROGRESS.md`) — Recommended for larger apps and repos where you want
   to keep the root directory uncluttered.

**Brownfield collision rule:** If `SPEC.md`, `PLAN.md`, or `PROGRESS.md`
already exist at the chosen location, add a third option: create a dedicated
feature folder `docs/specs/<feature-slug>/` (`SPEC.md`, `PLAN.md`,
`PROGRESS.md`) while keeping/merging the root `AGENTS.md`.

### Branch G: Autonomy Matrix & Verification Defaults
Propose a concise Autonomy Matrix tailored to the choices already made in
Branches C, D, and E, and confirm the concrete Verification Gate commands for
the stack:
- *Autonomous*: read files, edit code within `SPEC.md` scope, install existing
  lockfile dependencies inside a fresh worktree if needed, run tests/linters
  (inside the sandbox if enabled), update `PROGRESS.md`, make local atomic
  commits after green checks (on the dedicated worktree branch if enabled).
- *Ask first*: add/upgrade dependencies, delete files, DB migrations, edit
  Do-Not-Touch areas, change scope from `SPEC.md`, `git push` or create
  PRs/releases, bypass sandbox restrictions (if enabled), or edit/commit
  directly on `<base-branch>` (if worktree isolation is enabled).
