# miniCOVE Framework

**Status:** Normative for every repository instantiated from this base template.
**Reading rule:** `FRAMEWORK.md` says *why* and *in what order*; `AGENTS.md` tells humans and AI agents *how, in this repo, right now*; `docs/architecture.md` + `docs/adr/` record *boundaries and irreversible decisions*; `docs/bets/` records shaped bets; `mise.toml` + `hk.pkl` *execute* the rules. If these documents disagree, stop and reconcile them — drift is a defect.

> miniCOVE's thesis: for a solo builder, the scarce assets are *problem clarity, boundaries, tests, and feedback* — not process. Keep the engineering rails strict and the product loop light. AI makes code cheap; it does not make understanding, judgment, or observability cheap.

## 1. Purpose

- **miniCOVE** is the operating framework. This repository is its reference implementation: a tech-agnostic base whose fixed infrastructure stays stable while a thin adapter layer plugs in each stack (`README.md`).
- **Goal:** continuously turn real problems into small, shipped, verified outcomes — with fast learning and low ceremony.
- **Non-goals:** not a ticket factory, not Scrum theatre, not big-up-front design, not "ship without validation because it's easy now."

## 2. Principles (keep the wisdom, drop the ceremony)

| Principle | Consequence |
|---|---|
| Essential vs. accidental complexity (Brooks) | `mise`/`hk`/CI remove accidental friction. Spend cognition on the real problem, not tooling. Never "catch up" by adding scope pressure; cut scope. |
| Information hiding & deep modules (Parnas, Ousterhout) | Decompose by *decision likely to change* behind a small interface. Boring, clear modules beat clever shallow ones. |
| Simplicity & separation of concerns (Dijkstra, Hickey) | Prefer the simple (unentangled) design. Isolate one concern at a time. Green tests are evidence, never proof. |
| Tidy then change (Beck) | Structural tidying and behaviour change are separate commits/PRs. Small, reversible steps. |
| Bounded context & ubiquitous language (Evans) | One vocabulary per context. Boundaries are guardrails for humans and LLMs. |
| Automate the gate, not the judgment (Forsgren/Humble/Kim) | Quality gates run in CI and locally; humans (you) own intent, risk, and outcome. |
| Own production (Majors et al.) | If it ships, you can tell whether it's healthy. Smoke check + basic signals, not hope. |

## 3. The loop

One person wears all hats (product, design, engineering). Separate the *hats*, not the *people*: when shaping, argue value; when building, argue feasibility; when reviewing, argue risk.

```mermaid
flowchart TD
  A["Capture<br/>problem / idea"] --> B["Shape<br/>bet note"]
  B --> C{"Worth doing now?<br/>clear outcome + small enough?"}
  C -->|"no — park/drop"| X["Drop / Park<br/>note why"]
  C -->|"yes"| D["Build<br/>small vertical slice"]
  D --> E["Ship<br/>merge → CI → deploy"]
  E --> F["Learn<br/>signal / smoke / feedback"]
  F --> G{"Outcome moved?"}
  G -->|"yes"| A
  G -->|"no — reframe"| B
```

| Step | What you produce | Done when |
|---|---|---|
| Capture | A GitHub Issue (or short note) with the problem, who it hurts, and why now | Problem stated in one sentence; not a solution |
| Shape | A bet note (`docs/bets/`, template) | Outcome/success signal, appetite, smallest slice, risks/unknowns, "not doing" written down |
| Build | A short-lived branch/PR with a vertical slice | Deterministic tests; `mise run check:full && mise run test` green; risky/incomplete work flagged |
| Ship | Merged to `main`, deployed/released | CI green; smoke check passes; rollback = revert the squash commit (or disable flag) |
| Learn | A short note on the issue/bet | Success signal checked; next action decided (next bet / reshape / drop) |

**Rules of the loop**
- **WIP = 1** (max 2). Finish or drop before starting.
- **Appetite is fixed, scope bends.** Pick `S` (≤2 days), `M` (≤1 week), or `L` (≤2 weeks). When appetite runs out: ship the smallest useful slice, or reshape/drop — never silently extend.
- **"No" is cheap.** Drop/park with a one-line reason. Killing a weak bet is success.
- **Ambiguous?** Write assumptions before coding (`AGENTS.md`).

## 4. Working rules

### 4.1 Trunk-based, small, reversible
- `main` is always deployable. Branches live hours to <2 days; squash-merge (one PR = one atomic, revertible commit). Enable auto-delete head branches.
- Prefer small vertical slices. No long-lived branches. No "big bang" PRs.
- Spikes/experiments may live on a throwaway branch, but they never merge as-is — re-implement cleanly as a slice.

### 4.2 Feature flags & previews (when risky)
- Use an OpenFeature-compatible flag (or a simple config/guard) when work is incomplete, risky, or needs safe rollout. Not mandatory for every small, complete change.
- Use a preview deploy when UI/UX review matters. Not mandatory for every PR.
- Removing a flag / changing a default is a deliberate change: note it in the PR (and ADR if it's a real contract/behaviour shift).

### 4.3 Architecture & decisions
- Read `docs/architecture.md` before introducing modules or cross-boundary dependencies. Keep modules deep and boundaries explicit (see `docs/architecture.md`).
- Write a short ADR (`docs/adr/`) for irreversible or boundary-changing decisions (new dependency/provider, boundary change, data contract, deliberate debt). Don't write ADRs for routine choices.
- Pay debt deliberately: note it, size it, and schedule it — or don't take it.

### 4.4 The automation substrate (mise + hk)

| Layer | Artefact | Purpose |
|---|---|---|
| Intent | `FRAMEWORK.md` | why / in what order |
| Instructions | `AGENTS.md` (+ `CLAUDE.md` → `@AGENTS.md`) | how, in this repo, now |
| Verbs | `mise.toml` tasks | one command contract for human, agent, CI |
| Gates | `hk.pkl` | fast local checks, slow/full checks in CI |
| Evidence | CI workflows + smoke checks | did it pass and work? |

Standard verbs (identical across stacks): `bootstrap`, `check`, `check:full`, `fix`, `test`, `test:watch`, `test:acceptance`, `build`, `deploy:preview`, `deploy:prod`, `test:smoke`.

- **Rules:** stack commands live inside `mise.toml` tasks, never in docs/CI/agent instructions. A stub that exits 1 is a guardrail until the adapter defines it. Pin tool versions in `mise.toml`. `check` is read-only; `fix` is a deliberate local mutation; CI never auto-fixes.
- **Fast vs slow:** commit-time hooks stay fast (<~2s). Heavy/type/architecture checks run with `--slow` / in CI.

## 5. AI guardrails (solo-real)

- **Repo rules are the contract.** `AGENTS.md` + architecture + ADRs bound every agent. Surgical changes only; no drive-by refactors.
- **Tests are the contract — don't self-certify.** Every behaviour change needs a deterministic automated test. Acceptance/spec tests (the ones that define "done") live in a clearly marked path (e.g. `tests/acceptance/`) and are **spec-owned**: write/lock them from the spec before implementation, and do not let an agent rewrite them unless you explicitly ask and review the diff. Passing tests you just wrote yourself are consistency, not evidence.
- **Boundaries before prompts.** Give agents clear modules, names, and interfaces. Vague structure produces vague code at speed.
- **Gates over heroics.** The finish line is `mise run check:full && mise run test` green. Human review focuses on intent, risk, and design — not formatting.
- **Observability is an asset.** When code is cheap to regenerate, tests, specs, and signals are what keep value.

## 6. Definition of Done

**A slice is done when:**
- [ ] Problem/bet is linked (issue or `docs/bets/` note) and the outcome signal is named
- [ ] Deterministic tests cover the behaviour change; acceptance/spec tests pass (and were not silently weakened)
- [ ] `mise run check:full && mise run test` green locally/CI
- [ ] Risky/incomplete work is behind a flag (or explicitly justified as safe without one)
- [ ] Rollback is trivial: revert the squash commit (and/or disable flag); note any exception
- [ ] Boundaries/ADRs updated if a contract or boundary moved
- [ ] Smoke/health signal checked when the slice ships

**A bet is done when:**
- [ ] Success signal observed (or a clear "didn't move" recorded)
- [ ] Learning captured in one line on the issue/bet note
- [ ] Follow-up bet shaped, or the idea parked/dropped with a reason
- [ ] Flag/debt cleaned up, or explicitly kept with a reason

## 7. Measurement (light)

Track what helps you learn; ignore vanity metrics.

- **Outcome:** the bet's success signal (did the user/problem actually improve?).
- **Flow/health:** lead time (change → shipped), deploy frequency, and whether a deploy broke something (and how fast you fixed it).
- **Quality:** flaky/broken tests and rework are signals to fix the system, not to work harder.

No story points, no velocity, no line/token counts as success.

## 8. References (selected)

- Brooks, *No Silver Bullet* (1986) / *The Mythical Man-Month* (1975)
- Parnas, *On the Criteria To Be Used in Decomposing Systems into Modules* (1972)
- Dijkstra, *The Humble Programmer* (1972); Knuth, *Structured Programming with go to Statements* (1974)
- Ousterhout, *A Philosophy of Software Design* (2018); Hickey, *Simple Made Easy* (2011)
- Beck, *Tidy First?* (2023) / *Extreme Programming Explained* (1999)
- Evans, *Domain-Driven Design* (2003); Fowler, *Refactoring* (2018)
- Forsgren/Humble/Kim, *Accelerate* (2018); Majors/Fong-Jones/Miranda, *Observability Engineering* (2022)
- Shape Up (Basecamp) for appetite/fixed-time thinking; Torres, *Continuous Discovery Habits* (2021)
