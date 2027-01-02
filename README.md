# SKILLS

**English** | [Русский](./README.ru.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Format-Agent%20Skills-2ea44f)](./AGENTS.md)
[![Skills CLI](https://img.shields.io/badge/Install-npx%20skills-000000)](#installation)

A curated collection of cross-agent skills built with the open Agent Skills
standard (`skills/<name>/SKILL.md`). Compatible with Antigravity, Claude Code,
Codex, Cursor, and the Skills CLI (`npx skills`).

## Available Skills

| Skill | Type | Description |
| :--- | :--- | :--- |
| [`start-work`](./skills/start-work/SKILL.md) | Markdown-only | Structured project or feature kickoff: silent audit, hybrid `grill-me` interview (or Fast-Track defaults), drafts `AGENTS.md`, `SPEC.md`, `PLAN.md`, and `PROGRESS.md`, sets 3-tier TDD, Git/GitHub, and optional sandbox/worktree isolation rules, and pauses at a Hard Approval Gate before coding. |
| [`brainstorm`](./skills/brainstorm/SKILL.md) | Markdown-only | Red Team critical brainstorm and stress-test for architecture, product, stack, and plans with zero sycophancy: `review` and `steelman` modes, on-demand decision-doc logging, tight `start-work` pairing, main-chat and isolated subagent support, explicit Stop Condition, and end-of-session risk summary. |

### `start-work`

Turn an idea into an approved spec, concise agent rules, a verifiable plan, and
a handoff progress log — **before** writing product code or initializing
repositories.

**Use when:**
- `"Start a new project for ..."`
- `"Plan this major feature before coding"`
- `"Set up AGENTS.md, SPEC.md, PLAN.md, and PROGRESS.md for this repo"`
- `"Kick off a complex multi-session task with TDD and clear boundaries"`

**Skip when:**
- Trivial bugfixes, 1–2 file edits, quick Q&A, or exploratory debugging.

**Workflow:**

```mermaid
flowchart LR
    A["1. Silent Audit"] --> B["2. Discovery / Fast-Track"]
    B --> C["3. Draft 4 Docs"]
    C --> D["4. Hard Approval Gate"]
    D --> E["5. Git Bootstrap & Execution"]
```

**Highlights:**
- **Greenfield & Brownfield audit** — inspects existing code, tooling, Git, worktrees, container configs, and docs first so it never re-asks obvious facts.
- **Hybrid `grill-me` interview + Fast-Track mode** — uses `grill-me` if available or runs a sequential built-in protocol; when given a detailed brief, consolidates defaults into a single confirmation checkpoint (never skipping Phase 4).
- **Beginner-friendly smart defaults** — proposes concrete options (with a plain-language "why") instead of expecting users to invent test commands, non-goals, or autonomy rules.
- **3-tier Testing / TDD choice** — Strict TDD (`Red -> Green -> Refactor`), Pragmatic tests, or No tests with explicit smoke checks.
- **Git & GitHub bootstrap** — No Git, Local Git, or GitHub repo via `gh` CLI (with manual fallback), atomic commits, and no silent `git push`.
- **Optional execution isolation (Sandbox & Worktrees)** — checks whether a real sandbox exists before recommending it, uses `<base-branch>` (no hardcoded `main`), enforces one `git worktree` per task or parallel agent (not per sequential step), and handles Greenfield vs Brownfield ordering plus worktree environment bootstrap.
- **Flexible docs placement** — `AGENTS.md` always at root (with optional thin `CLAUDE.md` / `GEMINI.md` pointer to `@AGENTS.md`); asks on every kickoff whether `SPEC.md`, `PLAN.md`, and `PROGRESS.md` go in the root or `docs/`.
- **6 modern agent practices** — concise `AGENTS.md` (≤ 120 lines) with Progressive Disclosure, Verification Gates / Backpressure, Non-Goals & Do-Not-Touch boundaries, Handoff + mini-ADR in `PROGRESS.md`, Autonomy Matrix, and Self-Review against `SPEC.md`.
- **Hard Approval Gate** — writes drafts first, presents a concise summary, and stops until the user explicitly approves.
- **Matches user language** — conducts the interview and writes generated project docs in the exact language the user started in.

### `brainstorm`

Challenge architecture, product, stack, and execution decisions as a pragmatic
Red Team / devil's advocate — surfacing load-bearing flaws before you build,
without praise or arguing for arguing's sake.

**Use when:**
- `"Brainstorm and stress-test this architecture before we build"`
- `"Find weak spots and blind spots in this plan"`
- `"Steelman my approach, then attack the strongest version"`
- `"Run an isolated subagent review on SPEC.md with no chat history"`
- `"Stress-test SPEC.md and PLAN.md before we start, and log accepted risks into PROGRESS.md"`

**Skip when:**
- Routine coding, implementation requests, bugfixes, or factual Q&A.

**Workflow:**

```mermaid
flowchart LR
    A["1. Thesis / Spec"] --> B["2. Mode: review / steelman"]
    B --> C["3. Assumptions + Stress Test + Counter-Option"]
    C --> D["4. Counterargument or Accept Risk"]
    D --> E["5. Risks / Questions / Delta Summary"]
```

**Highlights:**
- **Anti-sycophancy Red Team stance** — bans praise and hedging (`"Great idea"`, `"Overall logical, but..."`), focusing strictly on flaws that break reliability, budget, timelines, or user outcomes.
- **Truth over contrarianism** — refuses to nitpick or invent fake objections when a design holds up.
- **Mandatory 3-part breakdown** — challenges every claim with **Hidden Assumptions**, **Stress Test (1–2 failure scenarios)**, and **Counter-Option** (explicit *Gain* / *Cost*).
- **Two modes** — `review` (default direct critique) and `steelman` (strongest version first, then attack it).
- **Main chat & isolated subagent ready** — handles multi-turn debate (top 2–3 claims/turn) and clean-context single-shot spec reviews via [`references/attack-lenses.md`](./skills/brainstorm/references/attack-lenses.md).
- **Living decision docs & `start-work` pairing** — writes/updates `BRAINSTORM.md` or custom decision docs on request, or maps accepted risks, Mini-ADR entries, and approved edits directly into `start-work`'s `SPEC.md`, `PLAN.md`, and `PROGRESS.md`.
- **Clear Stop Condition & wrap-up** — drops a point once countered with evidence or explicitly accepted, closing with **Accepted Risks**, **Open Questions**, and **Decision Delta**.
- **Matches user language** — translates all headings and critique into the exact language of the prompt.

### Pairing `start-work` + `brainstorm`

Both skills work 100% standalone, or together as a two-way workflow:
- **`brainstorm` → `start-work`:** stress-test an idea and save settled choices to `BRAINSTORM.md` (or `docs/decisions/<slug>.md`); `start-work` picks it up in Phase 1 and Fast-Tracks Phase 2 without re-asking.
- **`start-work` → `brainstorm` → `start-work`:** at the Phase 4 Hard Approval Gate, Red Team the drafted `SPEC.md` and `PLAN.md` (in chat or an isolated subagent), log accepted risks and approved edits directly into `SPEC.md`/`PLAN.md`/`PROGRESS.md`, then approve and enter Phase 5.

## Installation

Install a single skill using the Skills CLI:

```bash
npx skills add nikklaud/SKILLS@start-work
npx skills add nikklaud/SKILLS@brainstorm
```

Install all skills from this repository:

```bash
npx skills add nikklaud/SKILLS
```

Common CLI flags:

```bash
npx skills add nikklaud/SKILLS --list                               # preview available skills
npx skills add nikklaud/SKILLS@start-work -g                        # install globally for all projects
npx skills add nikklaud/SKILLS@brainstorm -a claude-code -a cursor  # target specific agents
```

### Updating

Installed skills are copied locally and do **not** auto-update:

```bash
npx skills check              # check for available updates
npx skills update             # update all installed skills (or pass a skill name)
```

### Manual Installation

Copy the desired folder from `skills/<name>/` into your agent's skills directory:
- **Antigravity**: `.agents/skills/<name>/` (workspace) or `~/.gemini/config/skills/<name>/` (global)
- **Claude Code / Codex / Cursor**: `.agents/skills/<name>/` or your client's configured skills path

## Security & Trust

- All current skills in this repository are **instruction-only Markdown** — they contain no hidden executable scripts (`scripts/`).
- **Disclaimer:** Skills are instruction sets for AI agents; review and test them in your own environment before relying on them for critical tasks.

## Repository Structure

```text
.
├── AGENTS.md                       # Rules for maintaining this repository
├── LICENSE                         # MIT License
├── README.md                       # Documentation (English)
├── README.ru.md                    # Documentation (Russian)
└── skills/
    ├── brainstorm/
    │   ├── SKILL.md                # Red Team brainstorm instructions
    │   └── references/
    │       └── attack-lenses.md    # Domain probes, decision doc & subagent templates
    └── start-work/
        ├── SKILL.md                # Main skill instructions
        └── references/
            ├── interview-guide.md  # Audit checklist & interview protocol
            ├── templates.md        # Templates for AGENTS/SPEC/PLAN/PROGRESS
            └── git-setup.md        # Git, GitHub & optional worktree setup
```

## Adding New Skills

See [`AGENTS.md`](./AGENTS.md) for layout, frontmatter, Progressive Disclosure,
and verification rules.

## License

MIT — see [`LICENSE`](./LICENSE).
