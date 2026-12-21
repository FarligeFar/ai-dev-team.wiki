# Self-Optimization (Pattern Crystallization)

> **Status:** *Optional, disabled by default; not yet enabled in `NumberGuessingGame`.*

An **opt-in, decoupled** module under [`features/self-optimization/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/self-optimization) that turns recurring, predictable tasks into cheap, verified, reusable artifacts (with shadow-verification and fallback-on-drift).

**How to enable:** Copy [`registry-template.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/registry-template.md) into your project and add **one opt-in line to `AGENTS.md`** under **Optional Features (Disabled by Default)**—full steps are in [`features/self-optimization/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/README.md#how-to-enable-opt-in). See [Optional Features](Optional-Features) for the side-by-side matrix.

---

## Core Loop, Tiers & Promotion Bar

Rather than duplicating the full loop table here, follow the canonical spec in [`crystallization-loop.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/crystallization-loop.md):

- **Tier hierarchy:** Prefer **Tier 1** (deterministic scripts/rules) over **Tier 2** (playbooks/skills) and **Tier 3** (local distilled models / future Weight Space Programming).
- **Guardrails before promoting:**
  1. Honest **break-even estimate** (skip one-off tasks).
  2. **Shadow-verification** alongside the frontier model (including a negative fallback test on malformed/out-of-scope inputs).
  3. **Fallback-on-drift** implemented in code/hooks (plain Markdown cannot execute routing automatically).
  4. **Human Lead sign-off** assisted by read-only `Reviewer` audit.
  5. **Reversibility & retirement** of stale artifacts.
  6. **ATDD non-interference boundary:** When [ATDD](Feature-Acceptance-Driven-Development) is enabled, never crystallize/automate `QA Tester`'s independent acceptance-test authoring or modify locked `tests/acceptance/` or CI verification gates.

---

## Optional `Optimizer` Role

The module ships [`optimizer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/optimizer.md) as an optional peer role that drafts proposals and maintains the artifact registry (handing approved `scripts/` changes to `Engineer` and `playbooks/` changes to `Architect` / Human Lead). See the [Optimizer card in Agent Gallery](Agent-Gallery#optimizer--optional--disabled-by-default).

---

## Core Files

| File | Purpose |
| :--- | :--- |
| [`features/self-optimization/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/README.md) | Overview, Mermaid flow, enable/disable steps, and when *not* to enable |
| [`features/self-optimization/crystallization-loop.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/crystallization-loop.md) | 5-step loop, artifact tier table, concrete promotion bar, and governance |
| [`features/self-optimization/optimizer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/optimizer.md) | Optional `Optimizer` role prompt, write scope, ATDD boundary, and output format |
| [`features/self-optimization/registry-template.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/registry-template.md) | Table for tracking `shadow`, `active`, and `retired` artifacts |
