# SKILLS

[English](#english) | [Русский](#русский)

---

## English

A curated collection of cross-agent skills built with the open Agent Skills
standard (`skills/<name>/SKILL.md`). Compatible with Antigravity, Claude Code,
Codex, Cursor, and the Skills CLI (`npx skills`).

### Available Skills

| Skill | Description |
| :--- | :--- |
| [`start-work`](./skills/start-work/SKILL.md) | Structured project/feature kickoff: silent workspace audit, hybrid `grill-me` interview, drafts `AGENTS.md`, `SPEC.md`, `PLAN.md`, and `PROGRESS.md`, sets 3-tier TDD/testing, Git/GitHub, and optional sandbox & Git worktree isolation rules, enforces beginner-friendly defaults and modern agent practices, and pauses for explicit user approval before coding. |

#### What `start-work` includes
- **Greenfield & Brownfield audit** — inspects existing code, tooling, Git, and docs first so it never re-asks obvious facts.
- **Hybrid `grill-me` interview** — uses `grill-me` if available, or runs a built-in sequential one-question-at-a-time protocol.
- **Beginner-friendly defaults** — proposes concrete options (with plain-language "why") instead of expecting users to invent test commands, non-goals, or autonomy rules.
- **3-tier Testing / TDD choice** — Strict TDD (`Red -> Green -> Refactor`), Pragmatic tests, or No tests with explicit smoke checks.
- **Git & GitHub bootstrap** — No Git, Local Git, or GitHub repo via `gh` CLI (with manual fallback), plus atomic commits and no silent `git push`.
- **Optional execution isolation (Sandbox & Worktrees)** — optionally adds rules to `AGENTS.md` and execution workflow requiring agents to run shell commands inside a sandbox and work in dedicated `git worktree` branches.
- **Flexible docs placement** — `AGENTS.md` always at root; asks on every kickoff whether `SPEC.md`, `PLAN.md`, and `PROGRESS.md` go in the root or `docs/`.
- **6 modern agent practices** — short `AGENTS.md` with Progressive Disclosure, Verification Gates / Backpressure, Non-Goals & Do-Not-Touch boundaries, Handoff + mini-ADR in `PROGRESS.md`, Autonomy Matrix, and Self-Review against `SPEC.md`.
- **Hard Approval Gate** — writes drafts first, presents a concise summary, and stops until the user approves.
- **Matches user language** — conducts the interview and writes generated project docs in the language the user started in.

### Installation

Install a single skill using the Skills CLI:

```bash
npx skills add nikklaud/SKILLS@start-work
```

Install all skills from this repository:

```bash
npx skills add nikklaud/SKILLS
```

#### Updating

Installed skills are copied locally and do **not** auto-update:

```bash
npx skills check              # check for available updates
npx skills update start-work  # update start-work (or `npx skills update` for all)
```

#### Manual Installation

Copy the desired folder from `skills/<name>/` into your agent's skills directory:
- **Antigravity**: `.agents/skills/<name>/` (workspace) or `~/.gemini/config/skills/<name>/` (global)
- **Claude Code / Codex / Cursor**: `.agents/skills/<name>/` or your client's configured skills path

### Repository Structure

```text
.
├── AGENTS.md                       # Rules for maintaining this repository
├── LICENSE                         # MIT License
├── README.md                       # This file (EN + RU)
└── skills/
    └── start-work/
        ├── SKILL.md                # Main skill instructions
        └── references/
            ├── interview-guide.md  # Audit checklist & interview protocol
            ├── templates.md        # Templates for AGENTS/SPEC/PLAN/PROGRESS
            └── git-setup.md        # Git, GitHub & optional worktree setup
```

### Adding New Skills

See [`AGENTS.md`](./AGENTS.md) for layout, frontmatter, Progressive Disclosure,
and verification rules.

---

## Русский

Коллекция кросс-агентных скиллов в открытом стандарте Agent Skills
(`skills/<name>/SKILL.md`). Совместима с Antigravity, Claude Code, Codex,
Cursor и пакетным менеджером Skills CLI (`npx skills`).

### Доступные скиллы

| Скилл | Описание |
| :--- | :--- |
| [`start-work`](./skills/start-work/SKILL.md) | Структурированный старт проекта или крупной фичи: тихий аудит папки, гибридное интервью `grill-me`, черновики `AGENTS.md`, `SPEC.md`, `PLAN.md` и `PROGRESS.md`, настройка правил TDD/тестов, Git/GitHub и опциональных правил песочницы и Git worktree, умные дефолты для новичков, современные агентные практики и жёсткая точка подтверждения до начала кодинга. |

#### Что умеет `start-work`
- **Greenfield и Brownfield аудит** — сначала сам сканирует код, конфиги, тесты, Git и существующие доки, чтобы не переспрашивать очевидное.
- **Гибридное интервью (`grill-me`)** — использует `grill-me`, если он установлен, либо работает полностью автономно по встроенному протоколу (один вопрос за раз).
- **Умные дефолты для новичков** — сам предлагает конкретные варианты простым языком (с кратким объяснением «почему»), чтобы пользователю не приходилось самому придумывать команды проверок, Non-Goals или правила автономности.
- **3 уровня тестирования / TDD** — строгий TDD (`Red -> Green -> Refactor`), прагматичные тесты (ключевая логика) или без тестов (с явной smoke-проверкой).
- **Настройка Git и GitHub** — без Git, локальный Git или репозиторий на GitHub через `gh` CLI (с понятным ручным фолбэком), атомарные коммиты и запрет на `git push` без разрешения.
- **Опциональная изоляция выполнения (песочница и Git worktree)** — позволяет опционально добавить в `AGENTS.md` и рабочий процесс правило выполнять команды только в песочнице и работать каждому агенту/задаче в своём `git worktree`.
- **Выбор расположения файлов** — `AGENTS.md` всегда в корне; на каждом старте спрашивает, класть ли `SPEC.md`, `PLAN.md` и `PROGRESS.md` в корень или в `docs/`.
- **6 продвинутых практик** — короткий `AGENTS.md` с Progressive Disclosure, Verification Gates / Backpressure на каждый шаг, Non-Goals и Do-Not-Touch, Handoff + mini-ADR в `PROGRESS.md`, матрица автономности и Self-Review против `SPEC.md`.
- **Жёсткий Approval Gate** — сначала пишет черновики, показывает краткую выжимку и останавливается до правок и явного подтверждения пользователя.
- **Язык пользователя** — ведёт интервью и генерирует документацию проекта на том языке, на котором начал пользователь.

### Установка

Установить один скилл через Skills CLI:

```bash
npx skills add nikklaud/SKILLS@start-work
```

Установить все скиллы из репозитория:

```bash
npx skills add nikklaud/SKILLS
```

#### Обновление

Установленные скиллы копируются локально и **не** обновляются автоматически:

```bash
npx skills check              # проверить наличие обновлений
npx skills update start-work  # обновить start-work (или `npx skills update` для всех)
```

#### Ручная установка

Скопируйте нужную папку из `skills/<name>/` в директорию скиллов вашего агента:
- **Antigravity**: `.agents/skills/<name>/` (в проекте) или `~/.gemini/config/skills/<name>/` (глобально)
- **Claude Code / Codex / Cursor**: `.agents/skills/<name>/` или путь к скиллам вашего клиента

### Добавление новых скиллов

Правила структуры, frontmatter, Progressive Disclosure и проверки перед
коммитом описаны в [`AGENTS.md`](./AGENTS.md).

## License

MIT — see [`LICENSE`](./LICENSE).
