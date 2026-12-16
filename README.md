# miniCOVE base

miniCOVE is a lightweight, solo-first framework for turning real problems into small, shipped, verified outcomes.
This repository is its reference implementation / base template for starting a new project.

Tech-agnostic base: the fixed infrastructure stays the same across stacks (Node, Python, Go, Rust, polyglot, etc.); you plug in the project-specific tools.

- **Fixed infrastructure** (rarely touched per project): `.devcontainer/devcontainer.json`, `AGENTS.md`, and `.github/workflows/`.
- **Project adapter layer** (per project): `mise.toml` and `hk.pkl`.
- Every repo built from this base exposes the same command contract (`bootstrap`, `check`, `check:full`, `fix`, `test`, `test:watch`, `test:acceptance`, `build`, `deploy:preview`, `deploy:prod`, `test:smoke`), so humans, AI agents, devcontainers, and CI never need to know which language or package manager sits underneath.

## Opinionated choices

- **`mise` + `hk` are the only interface.** Tool versions are pinned in `mise.toml`; quality gates live in `hk.pkl`. Stack commands (e.g. `pnpm …`, `pytest …`) belong inside `mise.toml` task definitions — never in docs, CI, or agent instructions ([Automation substrate](FRAMEWORK.md#44-the-automation-substrate-mise--hk)).
- **Trunk-based, small, reversible.** `main` is always deployable; branches live hours to <2 days and merge by squash (one PR = one atomic, revertible commit). Spikes never merge as-is ([Working rules](FRAMEWORK.md#41-trunk-based-small-reversible)).
- **Flags & previews when risky.** Use feature flags/config guards for incomplete or risky work; use preview deploys when UI/UX review matters. Not mandatory for every small, safe change ([Flags & previews](FRAMEWORK.md#42-feature-flags--previews-when-risky)).
- **Appetite over estimates.** Pick a time box (`S` ≤2 days, `M` ≤1 week, `L` ≤2 weeks); scope bends, time doesn't ([The loop](FRAMEWORK.md#3-the-loop)).
- **Tests are the contract, not self-certification.** Behaviour changes need deterministic tests. Acceptance/spec tests are spec-owned: lock them before implementation and don't let an agent rewrite them unless you explicitly ask and review the diff ([AI guardrails](FRAMEWORK.md#5-ai-guardrails-solo-real)).
- **Check vs. fix separation.** `check`/`check:full` are read-only evidence; `fix` is a deliberate local mutation. CI never auto-fixes.
- **Progressive disclosure.** `FRAMEWORK.md` = why/order; `AGENTS.md` = how here/now; `docs/` = boundaries, ADRs, bet notes. Don't duplicate rules across files.

## Starting a project from this base

This repo is a template, not yet a project-specific "running" setup. The fail-fast `test`/`build`/`deploy:*` stubs in `mise.toml` are intentional until you define your adapter ([Instantiation checklist](docs/instantiation-checklist.md)).

Quick start:
1. `mise install && mise run bootstrap`
2. Wire your stack in `mise.toml` + `hk.pkl` (replace stubs) and pass the [instantiation checklist](docs/instantiation-checklist.md).
3. Capture a bet as a GitHub Issue, shape it (`docs/bets/`), ship a small slice.

## Documentation map

| Path | Purpose |
|---|---|
| `FRAMEWORK.md` | miniCOVE doctrine: principles, loop, rules, Definition of Done |
| `AGENTS.md` | Short, binding instructions for humans and agents in this repo |
| `docs/architecture.md` | Module boundaries and contracts |
| `docs/adr/` | Short Architecture Decision Records (+ template) |
| `docs/bets/` | Bet notes (problem, outcome, appetite, slice, risks) |
| `docs/instantiation-checklist.md` | Checklist for turning this template into a running project |
| `.github/ISSUE_TEMPLATE/` | Bet/task issue form |
| `.github/workflows/` | CI / preview / production workflows (via mise tasks) |
