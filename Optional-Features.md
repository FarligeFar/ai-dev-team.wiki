# Optional Features

Modules under [`features/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features) are **decoupled and disabled by default**.

Small repos and one-off prototypes should not pay context-window tokens or process ceremony for guardrails they do not need. Keeping optional workflows outside `AGENTS.md`, `roles/`, and `playbooks/` means zero core impact until you explicitly opt in.

---

## Feature Matrix

| Feature | Goal | Repo Path | Status in `NumberGuessingGame` | Wiki Page |
| :--- | :--- | :--- | :--- | :--- |
| **Acceptance-Driven Development (ATDD)** | Separate black-box acceptance test authorship (`QA Tester`) from implementation (`Engineer`) with locked tests and red-on-base proof | [`features/acceptance-driven-dev/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/acceptance-driven-dev) | **Enabled** (Single-PR CI gate + `CODEOWNERS`, `40` acceptance tests at R3) | [ATDD (Acceptance-Driven Dev)](Feature-Acceptance-Driven-Development) |
| **Self-Optimization (Pattern Crystallization)** | Cut recurring token usage by turning repeated tasks into verified, cheap artifacts with shadow-verification and drift fallback | [`features/self-optimization/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/self-optimization) | **Not yet enabled** (disabled by default) | [Self-Optimization](Feature-Self-Optimization) |

---

## How to Enable Safely

1. **Copy only what you use.** Bring over the specific folder under `features/` (and, for hard GitHub enforcement, only the templates you need).
2. **Keep core `AGENTS.md` lean.** Add a single opt-in bullet under **Optional Features (Disabled by Default)** pointing to the module's workflow file instead of pasting rules into `AGENTS.md`.
3. **Verify gates in PRs.** Confirm any copied CI workflows, `CODEOWNERS` rules, or registry checks pass alongside your normal checks in [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md).
4. **Stay reversible.** To disable a feature later, remove its opt-in line from `AGENTS.md` (and any copied workflow or `CODEOWNERS` entries). Nothing in the core 4-role setup depends on `features/`.

---

## Related Pages

- [Agent Gallery](Agent-Gallery) — Includes the optional **Optimizer** role card
- [Design Decisions](Design-Decisions) — Why optional `features/` stay decoupled and off by default
- [Brownfield Case Studies](Brownfield-Case-Studies) — Full R1–R3 walkthrough of `NumberGuessingGame`
