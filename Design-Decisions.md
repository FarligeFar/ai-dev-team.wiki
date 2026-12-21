# Design Decisions

Short rationale behind the core choices in `ai-dev-team` (maintainer reference).

---

## 1. Plain Markdown as the Single Source of Truth

Core contracts, role prompts, and playbooks live in plain Markdown (`AGENTS.md`, `roles/`, `playbooks/`). Tool folders under [`adapters/`](https://github.com/FarligeFar/ai-dev-team/tree/main/adapters) stay thin and point back to `AGENTS.md` instead of duplicating full role prompts or playbooks—no SDKs, build steps, or vendor lock-in.

## 2. Collaborative Parallel Peers, Not Waterfall

Roles collaborate around [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md) instead of passing work strictly down a linear chain. `Reviewer` and `QA Tester` run in parallel as soon as a diff exists, and any role may push back with concrete evidence. See [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md) for the collaboration patterns.

## 3. No `roles/orchestrator.md`

The template stops at the four core roles (`architect`, `engineer`, `reviewer`, `qa-tester`). Coordination belongs with the Human Lead, the host runner, and the verification gate rather than a dedicated manager persona that relays messages.

## 4. Two Core Playbooks

Only [`bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) (adoption) and [`pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) (pre-merge readiness) ship at the core. Narrow, reusable checklists keep context lean and easier to maintain.

## 5. Decoupled Optional `features/`

Opt-in modules under [`features/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features) (`acceptance-driven-dev` and `self-optimization`) stay decoupled and disabled by default so smaller repos avoid unnecessary ceremony while preserving a clear opt-in path.
