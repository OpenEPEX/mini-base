# Architecture Decision Records (ADRs)

Short Markdown records for **irreversible or boundary-changing decisions**.
Read recent ADRs before changing an established pattern (`AGENTS.md`).

## When to write one

- Module/bounded-context boundary change, or a new cross-context contract
- Changing fixed infrastructure (`.devcontainer/`, `AGENTS.md`, workflows)
- Choosing/replacing a stack, runtime, flag, preview, or deploy provider
- A data contract / migration with real rollback cost
- Deliberate debt (note the payback plan)
- Reversing a previous ADR

Routine, easy-to-reverse implementation choices do **not** need an ADR.

## Process

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-<slug>.md` (next number).
2. Fill it in before/with the change. Keep structural and behaviour changes separate.
3. Set status to `Accepted` when decided; link it from the PR/issue; update `docs/architecture.md` if boundaries moved.
4. Never rewrite an accepted decision. Supersede it with a new ADR.

## Index

| # | Title | Status |
|---|---|---|
| 0000 | [(template — not a decision)](0000-template.md) | — |

_Add accepted ADRs here._
