# Red Team Attack Lenses & Subagent Template (`brainstorm`)

Use this reference when auditing complex specs, reviewing plans from
`start-work`, or running `brainstorm` inside an isolated subagent. Respond in
the exact language of the prompt.

---

## 1. Domain Attack Lenses (Load-Bearing Risks Only)

Pick only probes that can break correctness, budget, timelines, or user value.
Skip generic checklists.

### Architecture & Data
- **Single points of failure:** Which component failure stops the entire flow,
  and how is it detected and recovered?
- **State & consistency:** Where can retries, partial failures, or race
  conditions corrupt or duplicate data?
- **Irreversible schemas:** Which data model or API contract choices lock you
  into painful migrations once real users exist?
- **Operational burden:** Who monitors, backs up, patches, and debugs each new
  moving part at 2 AM?
- **Scaling cliffs:** At 10× traffic or 10× data size, which query, lock, queue,
  or cost item breaks first?

### Product & Scope
- **Unvalidated demand:** What observable evidence proves users actually want
  this before spending weeks building it?
- **Wrong persona / job:** Does the flow solve the buyer's urgent pain or an
  edge case nobody pays to fix?
- **MVP bloat:** Which 30–50% of scope can be cut without failing the core
  scenario?
- **Missing escape hatch:** How do users undo mistakes, export data, or fall
  back manually when automation fails?

### Tech Stack & Build-vs-Buy
- **Team skill mismatch:** Is this stack chosen for real constraints or novelty
  (resume-driven development)?
- **Build-vs-buy trap:** Are you rebuilding auth, billing, search, queues, or
  email from scratch with no clear differentiator?
- **Vendor / pricing cliffs:** What happens when usage grows, pricing changes,
  or an API enforces strict rate limits?
- **Ecosystem maturity:** Are core dependencies actively maintained, or will
  one abandoned library stall upgrades?

### Plans, Budget & Timeline
- **Hidden dependencies:** Which external team, API approval, data source, or
  security review sits on the critical path?
- **Optimistic happy-path estimates:** Where are testing, data migration,
  observability, and rollback hours missing from the plan?
- **One-way doors early:** Which irreversible decisions are scheduled before
  the riskiest assumption is tested?
- **Integration risk:** Which boundary between systems is tested last instead
  of first?

---

## 2. Isolated Subagent Handoff & Single-Shot Report Template

Use this prompt when spawning a clean-context subagent to challenge a spec or
plan (without leaking persuasive chat history):

```text
Activate the `brainstorm` skill in `<review | steelman>` mode.
Audit the attached document/thesis independently with zero chat history.
Do not ask clarifying questions and do not praise the proposal.
Return a single-pass report highlighting the top 3–5 load-bearing flaws using
the mandatory breakdown format and closing summary.

Target document / thesis:
<paste spec, plan, RFC, or thesis — or link its exact file path>
```

Expected single-shot report skeleton (translate headings to user's language):

```markdown
# Red Team Report (`review` | `steelman`)

*(If `steelman`)* **Steelman:** <2–4 sentence strongest version of the thesis>

## 1. <Short flaw title>
- **Claim:** <...>
- **Hidden Assumptions:** <...>
- **Stress Test:**
  1. <trigger -> failure mechanism -> blast radius>
  2. <trigger -> failure mechanism -> blast radius>
- **Counter-Option:** <...>
  - *Gain:* <...>
  - *Cost:* <...>

*(Repeat for top 3–5 load-bearing flaws only.)*

## Session Summary
- **Accepted Risks:** None yet (single-shot review).
- **Open Questions:** <missing constraints / unverified assumptions>
- **Decision Delta (Recommended Changes):** <concrete edits before execution>
```

---

## 3. Decision Doc Template & `start-work` Mapping

Translate headings and labels into the user's language; keep filenames
canonical (`BRAINSTORM.md`, `SPEC.md`, `PLAN.md`, `PROGRESS.md`).

### Living `BRAINSTORM.md` (or `docs/decisions/<slug>.md`)

```markdown
# Brainstorm & Decision Log: <Topic>

## Context & Thesis
- **Goal**: <1–2 lines on what decision is being stress-tested>
- **Original Thesis**: <initial proposal>
- **Mode**: `review` | `steelman`
- **Last Updated**: `<YYYY-MM-DD>`

## Decision Log (Mini-ADR)
| Date | Decision | Rationale | Counter-Option / Trade-offs |
| :--- | :--- | :--- | :--- |
| `<YYYY-MM-DD>` | <chosen decision> | <why it survived scrutiny> | <rejected option + gain/cost> |

## Accepted Risks
- **<Risk summary>** — *Why accepted:* <user rationale>. *Revisit trigger / mitigation:* <condition or check>.

## Open Questions
- [ ] <Unverified assumption requiring proof before/during implementation>

## Decision Delta (What Changed)
- **Before:** <original assumption or choice> → **After:** <revised choice>
```

### `start-work` Integration Mapping

When auditing or feeding into `start-work` documents, update existing files
directly instead of creating duplicate logs:

| Brainstorm Output | Target `start-work` File & Section |
| :--- | :--- |
| Accepted risks & trade-off rationale | `PROGRESS.md` → `Decision Log (Mini-ADR)` + `Pitfalls & Lessons Learned` |
| Unresolved questions / missing constraints | `PROGRESS.md` → `Blockers & Open Questions` |
| Approved goal, architecture, or Non-Goal edits | `SPEC.md` → relevant section + `Acceptance Criteria` |
| Approved step or verification changes | `PLAN.md` → affected steps + `Verification Gate` |
