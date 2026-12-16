# AGENTS.md

## Environment & Verification Contract
All tooling and task commands are standardised via `mise` and `hk`.
- Bootstrap environment & dependencies: `mise install && mise run bootstrap`
- Fast check (lint, format, secrets): `mise run check`
- Auto-fix formatting/lint issues: `mise run fix`
- Full verification gate (must pass before finishing): `mise run check:full && mise run test`

## Context & Architectural Boundaries
- Read `docs/architecture.md` before introducing new modules or cross-boundary dependencies.
- Review recent records in `docs/adr/` before changing established patterns.
- Module boundaries (template defaults — confirm/replace with this project's rules in [architecture.md](docs/architecture.md) at instantiation):
  1. Core/domain depends on nothing; infrastructure adapters depend on core via stable interfaces.
  2. Cross-context access only through documented contracts — never direct internal imports, shared tables, or shared mutable state.
  3. Fixed vs. adapter layer: `.devcontainer/`, `AGENTS.md`, `.github/workflows/` change rarely (and deliberately); `mise.toml`/`hk.pkl` stack sections and `src/`/`tests/` are the per-project adapter.
  4. Acceptance/spec tests (e.g. `tests/acceptance/`) are spec-owned: do not weaken or rewrite them unless the human explicitly asks and reviews the change ([AI guardrails](FRAMEWORK.md#5-ai-guardrails-solo-real)).

## Engineering Guardrails
- Make surgical changes only; avoid unrelated "drive-by" refactors.
- Every behaviour change requires a deterministic automated test.
- Use feature flags/config guards for risky or incomplete work; don't bypass or silently remove an active flag.
- If requirements, invariants, or edge cases are ambiguous, stop and surface assumptions first.
