# Optional Features

Modules under [`features/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features) are **decoupled and disabled by default**. Small repos do not pay process ceremony until they explicitly opt in.

---

## Feature Matrix

| Feature | Goal | Repo Path | Status in `NumberGuessingGame` | Wiki Page |
| :--- | :--- | :--- | :--- | :--- |
| **Acceptance-Driven Development (ATDD)** | Separate black-box acceptance test authorship (`QA Tester`) from implementation (`Engineer`) with locked tests and red-on-base proof | [`features/acceptance-driven-dev/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/acceptance-driven-dev) | **Enabled** (Single-PR CI gate + `CODEOWNERS`, `8` files / `40` acceptance tests at R3) | [ATDD](Feature-Acceptance-Driven-Development) |
| **Self-Optimization (Pattern Crystallization)** | Turn repeated, predictable tasks into verified, cheap artifacts with shadow-verification and drift fallback | [`features/self-optimization/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/self-optimization) | **Not yet enabled** (disabled by default) | [Self-Optimization](Feature-Self-Optimization) |

---

## How to Enable Safely

1. Copy only the specific folder under `features/` (and, for hard GitHub enforcement, only the templates you need).
2. Add **one opt-in line** to `AGENTS.md` under **Optional Features (Disabled by Default)** pointing to the module's workflow file instead of pasting rules into `AGENTS.md`.
3. Verify any copied CI workflows, `CODEOWNERS` rules, or registry gates alongside [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) Section 4.
4. To disable later, delete that opt-in line from `AGENTS.md` (and remove any copied workflow or `CODEOWNERS` entries). Core roles do not depend on `features/`.

---

## Related Pages

- [Agent Gallery](Agent-Gallery) — Includes the optional **Optimizer** role card
- [Design Decisions](Design-Decisions) — Why optional `features/` stay decoupled and off by default
- [Worked Example: `NumberGuessingGame`](Brownfield-Case-Studies) — Full R1–R3 demo walkthrough
