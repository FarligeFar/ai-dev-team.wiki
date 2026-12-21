# Self-Optimization (Pattern Crystallization)

> **Status:** *Optional, disabled by default; not yet enabled in `NumberGuessingGame`.*

An **opt-in, fully decoupled** module under [`features/self-optimization/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/self-optimization) that reduces recurring token usage by turning repeated, predictable tasks into cheap, verified, reusable artifacts—without modifying `AGENTS.md`, `roles/`, or `playbooks/`.

*(See [Optional Features](Optional-Features) for the side-by-side comparison and opt-in steps.)*

---

## Artifact Tier Hierarchy

Always choose the **cheapest reliable tier** that solves the recurring task:

| Tier | Artifact Type | Token Cost | Speed | Best For | Reviewability |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Default)** | Deterministic script, linter rule, regex, AST transform, JSON schema | **0 tokens** | Milliseconds | Formatting, validation, parsing, scaffolding, mechanical checks | High (plain code diff) |
| **Tier 2** | Concise on-demand playbook or skill (progressive disclosure) | **Low** | Seconds | Repeatable multi-step procedures needing light judgment | High (plain Markdown diff) |
| **Tier 3 (Optional / Research)** | Local tiny classifier / distilled model / future **Weight Space Programming** module | **0 API tokens** | Milliseconds | High-volume fuzzy classification or routing where rules fall short | Low (requires strong evals & fallback) |

Tier 1 comes first because frontier models are far more reliable at writing reviewable scripts and rules than hand-authoring raw neural network weights.

---

## Safety Guardrails

1. **Break-even estimate first.** Only flag tasks that repeat frequently with consistent inputs/outputs where automation + verification clearly costs less than continuing to use the frontier model. Skip one-off tasks.
2. **Shadow-verification before promotion.** Run candidate artifacts in parallel with the frontier model while still using the frontier model's output. Exit shadow mode only after testing a meaningful sample of real inputs (recommended: `>= 20` representative cases plus explicit adversarial/edge cases) **and** passing a **negative fallback test** (malformed, unknown, or out-of-scope input triggers a non-zero exit or structured error—never silent corrupt output).
3. **Fallback-on-drift pattern.** Wrappers/routers running a promoted artifact must route back to the frontier model when input falls outside known patterns, confidence is low, schema validation fails, or a test breaks. *(Plain Markdown does not execute this automatically; code/hooks must implement and test it.)*
4. **Human Lead promotion bar.** Promoting an artifact to `active` requires **Human Lead sign-off** (assisted by read-only `Reviewer` audit—never LLM approval alone).
5. **Reversible & retired when stale.** Every artifact is version-controlled and easy to disable/delete; stale shortcuts that drift constantly should be retired instead of endlessly patched.
6. **ATDD non-interference boundary.** When [ATDD](Feature-Acceptance-Driven-Development) is enabled, Self-Optimization must **never** crystallize/automate `QA Tester`'s independent acceptance-test authoring or modify locked `tests/acceptance/` or CI verification gates.

---

## Optional `Optimizer` Role

The module includes an optional peer role prompt, [`optimizer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/optimizer.md), that observes recurring work, writes proposals, and maintains the artifact registry (handing approved `scripts/` changes to `Engineer` and `playbooks/` changes to `Architect` / Human Lead). See the [Optimizer card in Agent Gallery](Agent-Gallery#optimizer--optional--disabled-by-default).

---

## Core Files

| File | Purpose |
| :--- | :--- |
| [`features/self-optimization/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/README.md) | Overview, 5-step Mermaid flow, enable/disable instructions, and when *not* to enable |
| [`features/self-optimization/crystallization-loop.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/crystallization-loop.md) | Full 5-step loop (Solve → Detect → Crystallize → Shadow-Verify → Promote/Fallback), tiers, and governance |
| [`features/self-optimization/optimizer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/optimizer.md) | Optional `Optimizer` role prompt, write scope, ATDD boundary, and output format |
| [`features/self-optimization/registry-template.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/registry-template.md) | Lightweight table for tracking `shadow`, `active`, and `retired` artifacts |
