# Work tracking (solo)

> Canonical rules live in [FRAMEWORK.md](../FRAMEWORK.md). If this file disagrees, `FRAMEWORK.md` wins — fix the drift.

miniCOVE uses a simple loop: **Capture → Shape → Build → Ship → Learn** (drop/park anytime). No board ceremony required.

## Where work lives

- **GitHub Issues** are the source of truth for bets/tasks (tracking home).
- **`docs/bets/`** holds optional bet notes for shaped work (problem, outcome signal, appetite, risks, slice).
- **`docs/adr/`** holds irreversible decisions.

## Minimal issue fields (GitHub Issues)

| Field | Use |
|---|---|
| Title | Outcome/problem, not a solution (`<who> can <do what>` / `<problem>`) |
| Body | Bet note or link to `docs/bets/<name>.md` |
| Labels (optional) | `bet`, `bug`, `debt`, `spike` |
| Appetite | `S` (≤2 days) / `M` (≤1 week) / `L` (≤2 weeks) — note in body |

## Working rules

- **WIP = 1** (max 2). Finish or drop before starting.
- **Appetite is fixed, scope bends.** When time runs out: ship the smallest useful slice or reshape/drop.
- **Branches:** short-lived (`feat/*`, `fix/*`, `chore/*`), squash-merge to `main`. `spike/*` branches never merge as-is.
- **Done** = Definition of Done in [FRAMEWORK.md](../FRAMEWORK.md#6-definition-of-done).
