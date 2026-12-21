# ai-dev-team Wiki

**ai-dev-team** is a vendor-neutral GitHub template repository for running a collaborative multi-agent software engineering team using plain Markdown—no proprietary framework lock-in, no rigid waterfall.

> **New repo?** Click [**Use this template**](https://github.com/FarligeFar/ai-dev-team/generate) on GitHub, fill in 5 lines in [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md), and start shipping.

---

## Start Here

- **Starting a fresh repo (Greenfield):** Jump to [Getting Started](Getting-Started#greenfield-vs-brownfield) — clone or generate from the template, replace the placeholders in `Project Context`, and run your first prompt from [`examples/demo-prompts.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/examples/demo-prompts.md).
- **Adopting in an existing repo (Brownfield):** Follow [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) to copy only missing core files without clobbering `README.md`, `LICENSE`, or existing tool configs.

---

## Wiki Pages

| Page | What It Covers |
| :--- | :--- |
| [Getting Started](Getting-Started) | Greenfield vs. brownfield setup, what to copy vs. skip, and a first 10-minute workflow |
| [Agent Gallery](Agent-Gallery) | Peer team diagram, comparison matrix, core role cards ([Architect](Agent-Architect), [Engineer](Agent-Engineer), [Reviewer](Agent-Reviewer), [QA Tester](Agent-QA-Tester)), and optional Optimizer |
| [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks) | Antigravity, Claude Code, Cursor, Copilot, Codex/Zed mapping, PowerShell pitfalls, and enforcement limits |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Quick answers on role sizing, broken brownfield links, bootstrap verification, upstream updates, and CI |
| [Design Decisions](Design-Decisions) | Why plain Markdown, parallel peers, no 5th orchestrator role, 2 playbooks, and opt-in `features/` |
| [Optional Features](Optional-Features) | Decoupled opt-in modules disabled by default: [ATDD (Acceptance-Driven Dev)](Feature-Acceptance-Driven-Development) (with `NumberGuessingGame` walkthrough) and [Self-Optimization](Feature-Self-Optimization) |
| [Brownfield Case Studies](Brownfield-Case-Studies) | Real-world walkthrough of injecting `ai-dev-team` into `NumberGuessingGame` across 3 releases (R1–R3) |

---

## Canonical Sources on `main`

This wiki links out instead of duplicating rules or role prompts:

- [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md) — Single source of truth for project context, roles, guardrails, and handoffs
- [`README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/README.md) — Overview, team diagram, and repository layout
- [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md) — Parallel collaboration patterns and Antigravity runner mappings
- [`docs/quota-tips.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/quota-tips.md) — Keeping multi-agent runs lean on subscription quotas
