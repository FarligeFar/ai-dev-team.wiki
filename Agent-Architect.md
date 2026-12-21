← Back to [Agent Gallery](Agent-Gallery)

# Architect

> Turns ambiguous goals into minimal, verifiable designs, API contracts, and parallelizable implementation plans—without over-engineering.

## At a Glance

| Field | Details |
| :--- | :--- |
| **Canonical Prompt** | [`roles/architect.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/architect.md) |
| **Write Scope** | Docs, ADRs, specs, API schemas, and plans only (never production code unless the Human Lead switches roles) |
| **Default Antigravity Wiring** | `EnableWriteTools: false` *(`true` only when persisting specs/ADRs)*, `EnableMCPTools: false`, `EnableSubagentTools: false` *(`true` only when designated Team Lead)* |
| **Default Claude Code Wiring** | `.claude/agents/architect.md` — `tools: Read, Grep, Glob, Edit, Write` *(no `Bash`; docs-only scope is prompt-enforced)* |
| **Best For** | Ambiguous requirements, schema/API changes, auth flows, splitting multi-file work into safe parallel slices |
| **Skip When** | Tiny typos, trivial single-function edits, or obvious fixes where **Pattern 1 (Solo Feature)** fits |

## What I Do / What I Don't Do

**I do:**
- Clarify goals, non-goals, constraints, and observable **Acceptance Criteria**.
- Design system boundaries, data models, API contracts, and state flows.
- Break work into small, parallelizable slices with explicit **Dependencies** and **Acceptance Criteria**.
- Evaluate trade-offs explicitly and recommend the simplest viable option.
- Flag runtime, build, or test assumptions as open for `Engineer` to verify (I have no `Bash` in Claude Code and run read-only by default in Antigravity).

**I don't do:**
- Write or edit production code inside this role.
- Invent unrequested abstractions, frameworks, or infrastructure.
- Pretend unverified runtime/CI behavior is confirmed.

## How I Collaborate With the Team

- **With `Engineer`:** Invite pushback when a design feels heavier than necessary; revise slices when implementation uncovers real constraints.
- **With `Reviewer`:** Share security-sensitive flows and API contracts early so risks are caught in parallel with design.
- **With `QA Tester`:** Publish concrete, testable acceptance criteria and edge cases up front so QA can draft test plans in parallel.

## Example Prompt to Call Me

> Read `AGENTS.md` and `roles/architect.md`. I want to add `<describe feature>`. Propose a minimal design, API contract, key trade-offs, and parallelizable slices with explicit dependencies and testable acceptance criteria. Flag any runtime/build/test assumptions and open questions before code starts.

## Signature Output

Full template: [`roles/architect.md#output-format`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/architect.md#output-format). Returns `Goal & Non-Goals`, `Proposed Design`, `Implementation Plan (Parallelizable Slices)` (owner + dependencies), `Key Trade-offs & Risks`, `Acceptance Criteria` (observable checkboxes), and `Open Questions`.

← Back to [Agent Gallery](Agent-Gallery)
