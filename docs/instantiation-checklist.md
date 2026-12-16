# Instantiation checklist (miniCOVE)

> Use this when turning this template into a real project. The goal is a working, honest baseline — not paperwork.
> The `mise.toml` fail-fast stubs are intentional until you complete section A.

## A. Adapter — wire the stack (required)

- [ ] Stack tools pinned in `mise.toml [tools]`; env configured
- [ ] Real `bootstrap` (idempotent install)
- [ ] Real `test` and `test:watch` (deterministic; no fail-fast stub on the delivery path)
- [ ] `test:acceptance` defined for the acceptance/spec suite (spec-owned; see [AI guardrails](../FRAMEWORK.md#5-ai-guardrails-solo-real))
- [ ] Real `build` defined
- [ ] `hk.pkl` stack steps: fast format/lint (<~2s on commit) + slow (`--slow`/CI) typecheck/architecture as needed
- **Evidence:** `mise install && mise run bootstrap && mise run check:full && mise run test` green locally and in CI.

## B. Boundaries & docs (required)

- [ ] `docs/architecture.md`: confirm/replace boundary rules (2–4 rules) and fill first context/contract rows
- [ ] `AGENTS.md` reviewed (keep short; matches the real project)
- [ ] `docs/adr/` in use (first real ADR filed for an actual decision)
- [ ] `README.md` updated for this project
- **Evidence:** links to architecture rules + first ADR.

## C. Repo hygiene (required)

- [ ] `main` is the deployable trunk; branch protection / PRs / squash-merge set as you prefer
- [ ] `.github/CODEOWNERS` updated (you)
- [ ] Dependabot ecosystems match the stack (`.github/dependabot.yml`)
- [ ] CI workflow runs on the repo (`.github/workflows/ci.yml`)
- **Evidence:** CI run link / screenshot.

## D. Product/ops wiring (when relevant)

- [ ] Outcome signal defined for the first bet (what "better" means)
- [ ] Feature-flag/config-guard approach decided (only if you need risky/incomplete rollout)
- [ ] Preview deploy wired (`deploy:preview`) if UI review matters
- [ ] Deploy + smoke check wired (`deploy:prod`, `test:smoke`) if there is a deployed environment
- [ ] Basic error/log visibility for the critical path
- **Evidence:** links/notes.

## E. First bet (required)

- [ ] One GitHub Issue captured and shaped (problem, outcome signal, appetite, smallest slice)
- [ ] One small vertical slice shipped through the loop (build → ship → learn)
- [ ] Learning noted; flag/debt cleaned up or explicitly kept
- **Evidence:** issue + PR + one-line learning.

---
**Status:** ☐ Ready · ☐ Not yet — remaining: ___
