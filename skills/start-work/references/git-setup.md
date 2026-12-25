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
       missing stack ignores if needed and mention it).
     - Inspect `git status` and commit only the approved kickoff documents
       (if appropriate and unrelated dirty files are left untouched).
   - **If NOT inside a Git repo (Greenfield):**
     - Check `git --version`. If Git is missing, explain briefly and continue
       without failing the whole task.
     - Create a clean, stack-appropriate `.gitignore` (include OS files, IDE
       dirs, logs, secrets/env files like `.env`, build artifacts, and
       dependencies such as `node_modules/` or `.venv/`).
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

## Ongoing Safety Rules (Modes 2 & 3)

- **Atomic commits**: Commit after each step in `PLAN.md` passes its
  Verification Gate. Stage only files belonging to that step.
- **No silent pushes**: Never run `git push` without explicit user permission.
- **No destructive history edits**: Never force-push or amend already-pushed
  commits unless the user explicitly asks.
- **Secret hygiene**: Never stage `.env`, API keys, tokens, or credentials.
