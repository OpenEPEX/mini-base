# Architecture: module boundaries & contracts

> **Template status:** the structure and default rules below are a starting point.
> At instantiation, confirm or replace the boundary rules in section 2 with this
> project's own (2–4 rules minimum), record changes as an ADR, and delete this notice.
> If this file disagrees with `FRAMEWORK.md`, reconcile — drift is a defect.

## 1. How to use this file

- Read this before introducing a new module or a cross-boundary dependency (`AGENTS.md`).
- Review recent `docs/adr/` records before changing an established pattern.
- Decompose by **decision likely to change**, hidden behind a stable interface (Parnas) — not by flowchart step.
- Prefer **deep modules** (small interface, real behaviour behind it) over shallow pass-throughs (Ousterhout). Prefer the simple/unentangled design (Hickey).

## 2. Boundary rules (template defaults — confirm/replace at instantiation)

1. **Core depends on nothing; adapters depend on core.** Domain logic must not import infrastructure (HTTP, DB, queues, vendor SDKs). Infrastructure implements core-facing interfaces.
2. **Cross-context access only through documented contracts.** Expose other contexts only the contract in section 4 — never direct internal imports, shared tables, or shared mutable state. If two contexts need each other cyclically, redraw the boundary and record an ADR.
3. **Fixed vs. adapter layer.** `.devcontainer/`, `AGENTS.md`, and `.github/workflows/` are fixed infrastructure (change deliberately). `mise.toml`/`hk.pkl` stack sections and `src/`/`tests/` are the per-project adapter ([FRAMEWORK.md](../FRAMEWORK.md#44-the-automation-substrate-mise--hk)).
4. **Acceptance/spec tests are spec-owned.** The acceptance/contract suite under `tests/acceptance/` (or the project's chosen path) defines "done" and is not weakened or rewritten by an implementation agent unless the human explicitly asks and reviews the diff ([AI guardrails](../FRAMEWORK.md#5-ai-guardrails-solo-real)).

## 3. Bounded contexts & ubiquitous language

One shared vocabulary per context (Evans). Replace the example row; add one row per context. Terms in code, issues, and events must match this glossary.

| Context | Owns (decisions/data) | Ubiquitous-language terms | Must NOT own |
|---|---|---|---|
| _example: Ordering_ | _order lifecycle, pricing_ | _Order, LineItem, Quote_ | _payments, inventory_ |
| _<context>_ | _<decisions likely to change together>_ | _<terms>_ | _<neighbour's decisions>_ |

## 4. Service / module contracts

For each module/context, record its public interface, inputs/outputs, error model, and events emitted.

| Module/context | Public interface | Emits (events) | Consumes |
|---|---|---|---|
| _<name>_ | _<API / port / function signatures>_ | _<structured events>_ | _<events, flags, config>_ |

Non-obvious guarantees (idempotency, ordering, consistency) belong here. Contract changes that break consumers require an ADR and an updated acceptance/spec test.

## 5. Dependency & enforcement

- No stack command (`pnpm …`, `pytest …`) outside `mise.toml` task definitions ([FRAMEWORK.md](../FRAMEWORK.md#44-the-automation-substrate-mise--hk)).
- Enforce boundary rules mechanically where practical: add a slow `architecture` step in `hk.pkl` (dependency-cruiser / import-linter / ArchUnit or equivalent) and a `check:arch` task in `mise.toml`; keep it in `--slow`/CI, not on commit.
- Cross-module dependencies require reading this file first; boundary changes require an ADR before (or with) the code change, and structural tidying stays separate from behaviour changes.

## 6. Feature flags & observability

- Incomplete/risky work ships behind a flag or config guard with a safe default; document the flag state in the PR/issue ([Definition of Done](../FRAMEWORK.md#6-definition-of-done)).
- When a slice ships, verify a basic health/smoke signal. Instrument the critical path with structured events/logs where it pays off.

## 7. When an ADR is required

Boundary/context change · fixed-layer change · new dependency/provider · data contract change · deliberate debt (with a payback note) · changing a default that affects users. See `docs/adr/README.md`.
