# AGENTS.md

Rules for creating and maintaining cross-agent skills in this `SKILLS` repository.

## Repository Layout
```text
skills/<kebab-case-name>/
├── SKILL.md          # Required: main instructions + YAML frontmatter
├── references/       # Optional: detailed checklists, templates, guides
├── scripts/          # Optional: executable helper scripts
└── examples/         # Optional: sample outputs or fixtures
```

- Follow the open Agent Skills standard (`skills/<name>/SKILL.md`) so skills
  work across Antigravity, Claude Code, Codex, Cursor, and `npx skills add`.
- Keep repo-level files minimal: `README.md`, `README.ru.md`, `AGENTS.md`, `LICENSE`, `.gitignore`.

## Skill Authoring Rules
1. **Frontmatter contract**: Every `SKILL.md` must begin with valid YAML
   frontmatter containing:
   - `name`: lowercase `kebab-case`, matching the parent directory name.
   - `description`: crisp third-person summary stating **what** the skill does
     and **when** an agent should activate it.
2. **Progressive Disclosure**: Keep each `SKILL.md` concise (**≤ 250 lines**).
   Move bulky templates, heuristics, and long checklists into `references/` and
   link to them with relative paths (`./references/...`).
3. **No fluff or duplication**: Do not teach general coding basics the model
   already knows. Focus on repeatable procedures, decision gates, and edge cases.
4. **Language consistency**: Write `SKILL.md` and `references/` in English for
   cross-agent reliability; when a skill interacts with users, specify clearly
   how it should match the user's language.
5. **Catalog sync**: Whenever adding, renaming, or removing a skill, update
   both [`README.md`](./README.md) (English) and [`README.ru.md`](./README.ru.md) (Russian).

## Verification Before Committing
- Every skill directory has a valid `SKILL.md` with matching `name` and folder slug.
- `SKILL.md` is ≤ 250 lines; root `AGENTS.md` is ≤ 100 lines.
- All relative Markdown links in `README.md`, `README.ru.md`, and `SKILL.md` resolve to existing files.
- `git status` shows only intentional changes and no secrets or temp files.

## Git & Autonomy
- Commit logically grouped changes with clear messages (`feat:`, `docs:`, `chore:`).
- Ask the user before running `git push`, changing the license, or renaming
  published skill slugs (breaks `npx skills add` links).
