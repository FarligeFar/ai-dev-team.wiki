# Design Decisions

Short rationale behind the core choices in `ai-dev-team`.

---

## 1. Plain Markdown as the Single Source of Truth

Every core contract, role prompt, and playbook lives in plain Markdown (`AGENTS.md`, `roles/`, `playbooks/`).

- **Why:** Works in any IDE, CLI, or multi-agent runner without SDKs, build steps, or vendor lock-in.
- **How adapters stay thin:** Tool folders under [`adapters/`](https://github.com/FarligeFar/ai-dev-team/tree/main/adapters) point back to `AGENTS.md` instead of duplicating rules—so upstream rule updates apply in one place.

## 2. Collaborative Parallel Peers, Not Waterfall

Instead of passing work sequentially down an assembly line (`A → B → C → D`), roles collaborate around [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md):

- `Reviewer` and `QA Tester` run **in parallel** the moment a diff exists.
- Any role can push back with evidence (spec ambiguity, security risk, or failing repro).
- See [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md) for the 5 core collaboration patterns.

## 3. Why No `roles/orchestrator.md`

The team intentionally stops at **4 roles** (`architect`, `engineer`, `reviewer`, `qa-tester`) rather than adding a 5th "orchestrator" persona.

- **Why:** Coordination is handled better by the Human Lead, host runner (e.g., `/teamwork` or `/swarm`), and an explicit **re-verification gate** in [`team-protocol.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/.agents/rules/team-protocol.md) than by burning extra tokens on a manager persona that relays messages.

## 4. Why 2 Playbooks Instead of 10

Only [`bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) (adoption) and [`pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) (pre-merge readiness) ship at the core.

- **Why:** Always-on docs bloat agent context and burn subscription quota on every turn (see [`docs/quota-tips.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/quota-tips.md)). Narrow, reusable checklists beat sprawling process manuals.

## 5. Why Optional `features/` Stay Decoupled and Off by Default

Modules in [`features/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features) solve real problems for mature teams:

- [`self-optimization`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/README.md) — Crystallizes repeated tasks into cheap verified artifacts with shadow-verification and fallback-on-drift.
- [`acceptance-driven-dev`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/README.md) — Locks black-box acceptance tests before implementation with red-on-base proof and optional `CODEOWNERS`/CI templates.

Keeping them decoupled and disabled by default protects small repos from unnecessary ceremony while preserving a clean opt-in path.
