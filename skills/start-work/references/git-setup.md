# Git & GitHub Bootstrap Procedure (`start-work`)

> **Precondition:** Run this procedure **only** during **Phase 5**, after the
> user has explicitly approved the drafted `SPEC.md`, `AGENTS.md`, `PLAN.md`,
> and starting execution. Never run `git init` or create remote repositories
> during the interview or draft phase.

Communicate status and any manual instructions in the exact language the user
started the conversation in.

---

## Mode 1: No Git

1. Do **not** run `git init`, create `.gitignore`, or call `gh`.
2. Confirm `AGENTS.md` and `PLAN.md` do not contain Git commit checkpoints.
3. Proceed directly to updating `PROGRESS.md` and starting Step 1.

---

## Mode 2: Local Git

1. **Check whether a Git repository already exists:**
   ```bash
   git rev-parse --is-inside-work-tree
   ```
   - **If already inside a Git repo (Brownfield):**
     - Do **not** run `git init`.
     - Do **not** overwrite an existing `.gitignore` (only append obviously
       missing stack ignores — or `.worktrees/` if in-repo worktree isolation
       is enabled — and mention it).
     - Inspect `git status` and commit only the approved kickoff documents
       (if appropriate and unrelated dirty files are left untouched). **If Git
       worktree isolation is enabled**, do **not** commit new feature kickoff
       docs directly onto a shared or protected `<base-branch>` — create the
       feature worktree first (see the Worktree section below) and commit
       kickoff docs inside that worktree branch.
   - **If NOT inside a Git repo (Greenfield):**
     - Check `git --version`. If Git is missing, explain briefly and continue
       without failing the whole task.
     - Create a clean, stack-appropriate `.gitignore` (include OS files, IDE
       dirs, logs, secrets/env files like `.env`, build artifacts, dependencies
       such as `node_modules/` or `.venv/`, and `.worktrees/` if in-repo worktree
       isolation is enabled).
     - Initialize on `main`:
       ```bash
       git init -b main
       ```
2. **Verify Git commit identity:**
   ```bash
   git config user.name
   git config user.email
   ```
   - If either value is empty, **ask the user** for the name/email they want to
     use (do not invent fake credentials).
3. **Stage and commit the approved kickoff files:**
   ```bash
   git add .gitignore AGENTS.md <path-to-SPEC.md> <path-to-PLAN.md> <path-to-PROGRESS.md>
   git commit -m "chore: initialize project spec, plan, and agent rules"
   ```
4. Verify with `git status` and report the commit briefly.

---

## Mode 3: GitHub Repository

1. **Complete Mode 2 (Local Git)** first, including the local initial commit.
   - If a `origin` remote already exists (Brownfield), do **not** overwrite it;
     report it and stop for instructions if it differs from what the user asked.
2. **Check GitHub CLI availability and auth:**
   ```bash
   gh --version
   gh auth status
   ```
3. **Path A — `gh` is installed and authenticated:**
   - Use the exact repository name and visibility (`--public` or `--private`)
     confirmed by the user during the interview and approval gate:
     ```bash
     gh repo create <repo-name> --<public|private> --source=. --remote=origin --push
     ```
   - Note: Since the user explicitly requested creating the GitHub repository
     and approved the plan, this initial creation + push is authorized. All
     *subsequent* `git push` commands still require explicit permission.
   - Confirm the created repository URL in your update.
4. **Path B — `gh` is missing, unauthenticated, or fails:**
   - **Never abort the project.** Keep the clean local Git commit intact.
   - Show concise 3-step manual instructions (in the user's language):
     1. Create an empty `<public/private>` repository named `<repo-name>` on
        https://github.com/new (without initializing README/LICENSE/.gitignore).
     2. Connect it:
        ```bash
        git remote add origin https://github.com/<your-username>/<repo-name>.git
        ```
     3. Push the initial branch:
        ```bash
        git push -u origin main
        ```
   - Mention that the user can also run `gh auth login` later if they want
     automated creation next time.
   - Record the pending remote setup in `PROGRESS.md` and proceed to Step 1.

---

## Optional: Dedicated Git Worktree Procedure (When Enabled)

Applies only to **Modes 2 & 3** when dedicated Git worktree isolation is
enabled. Skip this section for **Mode 1 (No Git)** or Standard / Sandbox-only
modes.

- **Base branch (`<base-branch>`):** In Greenfield repos this is `main` after
  the initial kickoff commit. In Brownfield repos use the repository's detected
  default or current base branch (e.g., `main`, `master`, or `develop`).
- **Greenfield vs Brownfield ordering:**
  - *Greenfield:* Make the initial kickoff commit on `main` first
    (`git worktree add` fails on an unborn branch with zero commits), then
    create the feature worktree.
  - *Brownfield:* Create the feature worktree from `<base-branch>` **first**
    (ensure `.worktrees/` is listed in `.gitignore`), move/write feature kickoff
    docs there, and commit inside the worktree branch so `<base-branch>` stays
    clean.
- **Granularity:** Use **one worktree per feature/task or per parallel agent**
  — do **not** spin up a new worktree for each sequential step in `PLAN.md`.
- **Harness built-in isolation first:** If the active agent client/harness
  provides native worktree isolation for the session or subagent, use it rather
  than nesting manual worktrees.
- **Manual setup:**
  - *Workspace-sandbox-compatible default* (ensure `.worktrees/` is listed in
    `.gitignore`):
    ```bash
    git worktree add -b <branch-name> .worktrees/<task-slug> <base-branch>
    ```
  - *Sibling directory alternative* (when outside-repo writes are permitted
    and preferred):
    ```bash
    git worktree add -b <branch-name> ../<repo-name>-wt-<task-slug> <base-branch>
    ```
  - Verify with `git worktree list`.
- **Worktree environment bootstrap:** `git worktree` only checks out tracked
  files (not `node_modules/`, `.venv/`, `target/`, or `.env`). Before running
  verification in a fresh worktree, install existing lockfile dependencies
  using the install command from `AGENTS.md`, and ask the user before copying
  or creating gitignored secret `.env` files.
- **Multi-agent discipline:** Give each concurrent agent/subagent its own
  branch and worktree (e.g., `agent/<task-slug>`). Never share a worktree
  across concurrent agents, and coordinate updates to shared `PROGRESS.md` when
  integrating to avoid merge conflicts.
- **Integration & cleanup:** Verify inside the worktree first; merge or open a
  PR back to `<base-branch>` per the Autonomy Matrix. Remove merged worktrees
  with:
  ```bash
  git worktree remove <worktree-path>
  git branch -d <branch-name>
  ```
  Never force-remove an unmerged worktree without explicit user confirmation.

---

## Ongoing Safety Rules (Modes 2 & 3)

- **Atomic commits**: Commit after each step in `PLAN.md` passes its
  Verification Gate. Stage only files belonging to that step.
- **No silent pushes**: Never run `git push` without explicit user permission.
- **No destructive history edits**: Never force-push or amend already-pushed
  commits unless the user explicitly asks.
- **Secret hygiene**: Never stage `.env`, API keys, tokens, or credentials.
- **Worktree discipline (if enabled)**: Edit, verify, and commit only inside
  your dedicated worktree branch — never directly on `<base-branch>` during
  feature work.
- **Sandbox discipline (if enabled)**: Run all `git`, build, test, and script
  commands inside the sandbox; stop and ask before any unsandboxed execution.
