# Agent Gallery

Meet the four core peer roles of **ai-dev-team**—plus one optional, disabled-by-default role. Roles collaborate around [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md) with bidirectional feedback instead of a rigid waterfall.

```mermaid
flowchart TB
    Human(["Human Lead<br/>(Goals & Final Approval)"])
    Contract["AGENTS.md<br/>(Shared Contract & Guardrails)"]

    Architect["Architect<br/>Design, APIs & Plans"]
    Engineer["Engineer<br/>Focused Implementation"]
    Reviewer["Reviewer (Read-Only)<br/>Diff, Security & Edge Cases"]
    QA["QA Tester<br/>Test Suites & UI Verification"]

    Human <--> Contract
    Contract --- Architect
    Contract --- Engineer
    Contract --- Reviewer
    Contract --- QA

    Architect <-->|"Spec feedback & trade-offs"| Engineer
    Engineer <-->|"Review findings & fixes"| Reviewer
    Engineer <-->|"Repro steps & test gaps"| QA
    Architect <-->|"Acceptance criteria & edge cases"| QA
    Reviewer <-.->|"Early security / API audit"| Architect
```

## Core Roles

| Role | Primary Focus | Write Scope | Antigravity `define_subagent` | Best For | Profile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Architect** | System design, API contracts, data models, slice plans | Docs, specs, ADRs only | `EnableWriteTools: false` *(`true` only to persist specs/ADRs)* | Ambiguous goals, schema/API changes, multi-slice plans | [Architect](Agent-Architect) |
| **Engineer** | Focused feature implementation, bug fixes, scoped refactors | Full repo (agreed scope) | `EnableWriteTools: true` *(or main session)* | Shipping slices, bug fixes, running verification gates | [Engineer](Agent-Engineer) |
| **Reviewer** | Diff, security, shortcut/gaming, and parity audit | **Strictly read-only** | `EnableWriteTools: false` | Catching bugs, security gaps, and shortcuts before merge | [Reviewer](Agent-Reviewer) |
| **QA Tester** | Automated tests, regression repros, UI/browser checks | Test files & QA reports | `EnableWriteTools: true`, `EnableMCPTools: true` *(UI only)* | Boundary tests, flake triage, verifying acceptance criteria | [QA Tester](Agent-QA-Tester) |

*(All `EnableSubagentTools` default to `false` except an explicitly designated Team Lead `Architect`. See [`adapters/antigravity/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/README.md) and [`adapters/claude-code/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/claude-code/README.md) for full adapter tables.)*

## Optional Feature Role

### Optimizer — *Optional — Disabled by Default*

> Spots recurring, predictable work and proposes cheaper, verified, reusable artifacts so frontier models focus on novel reasoning.

- **Canonical Prompt:** [`features/self-optimization/optimizer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/optimizer.md) (module: [`features/self-optimization/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/self-optimization))
- **Write Scope:** Optimization proposals and registry file (e.g., `docs/crystallized-library.md`); hands approved `scripts/` changes to `Engineer` and `playbooks/` changes to `Architect` / Human Lead.
- **How It Works:** Prefers **Tier 1** (deterministic scripts/rules) > **Tier 2** (playbooks/skills) > **Tier 3** (local models), pairing every proposal with a **break-even estimate**, **shadow-verification plan**, and **fallback trigger**.
- **Guardrail:** Never optimizes one-off tasks, bypasses shadow-verification, automates/modifies locked `tests/acceptance/`, or touches CI verification gates.
