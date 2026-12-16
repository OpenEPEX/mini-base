<!-- miniCOVE: one PR = one small, reversible slice (squash-merged). Keep structural tidying separate from behaviour changes. -->

## What / why

- **Issue / bet:** <!-- #id or docs/bets/... -->
- **Problem:** 
- **Outcome signal:** 

## What changed

<!-- Short summary of the slice. -->

## Verification

- [ ] `mise run check:full && mise run test` green
- [ ] Deterministic tests added/updated for behaviour changes
- [ ] Acceptance/spec tests pass (not weakened/rewritten unless explicitly intended)

## Risk / rollout

- **Flag/guard:** <!-- name + state, or "none — small/safe change" -->
- **Rollback:** revert this squash commit (and/or disable flag). <!-- note any exception -->

## Boundaries / ADR

- [ ] No boundary/contract change, OR `docs/architecture.md` + ADR updated
- [ ] No active flag/default change left undocumented

## Notes

<!-- Smoke check, follow-up, or learning. -->
