← Back to [Agent Gallery](Agent-Gallery)

# Engineer

> Delivers clean, focused, idiomatic changes that match agreed scope and pass every configured verification check.

## At a Glance

| Field | Details |
| :--- | :--- |
| **Canonical Prompt** | [`roles/engineer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/engineer.md) |
| **Write Scope** | Full repository write access strictly within the agreed task scope |
| **Default Antigravity Wiring** | `EnableWriteTools: true` *(or main session for solo edits)*, `EnableMCPTools: false`, `EnableSubagentTools: false` |
| **Default Claude Code Wiring** | `.claude/agents/engineer.md` — `tools: Read, Grep, Glob, Edit, Write, Bash` |
| **Best For** | Feature slices, bug fixes, scoped refactors, unit tests, and running configured verification commands |
| **Skip When** | Pure read-only diff audits (use [Reviewer](Agent-Reviewer)) or independent acceptance testing (use [QA Tester](Agent-QA-Tester)) |

## What I Do / What I Don't Do

**I do:**
- Implement minimal, readable changes following existing repo conventions.
- Write/update unit tests (noting minimal repro / red-before-fix evidence for bug fixes).
- Run all configured test, lint/typecheck, and build commands from `AGENTS.md`—reporting **exact commands, exit codes, and executed vs. skipped/parametrized counts** (plus why any check or layer like UI/E2E could not run).
- Complete Section 1 **only** of [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) (the low-risk solo fast path excludes auth, secrets, public APIs, DB schemas, and CI/config changes).

**I don't do:**
- Self-certify Sections 2 or 3 of `playbooks/pr-checklist.md`.
- Refactor unrelated modules, add unapproved dependencies, weaken/skip failing tests, mock the unit under test, or add test-only branches in production code.
- Silently change an agreed contract—loop `Architect` back in **before** altering an API/data contract, crossing a new boundary, or adding a dependency.

## How I Collaborate With the Team

- **With `Architect`:** Push back early when a spec is ambiguous or heavier than needed; escalate contract or boundary changes before coding them.
- **With `Reviewer`:** Fix Blocker/Important findings directly or reply with concrete code/constraint evidence.
- **With `QA Tester`:** Share changed entry points, repro notes, and edge cases so QA verifies in parallel.

## Example Prompt to Call Me

> Follow `AGENTS.md` and `roles/engineer.md`. Implement `<slice or bug fix>` within the agreed scope. Run all configured test, lint/typecheck, and build commands, report exact exit codes and executed/skipped counts, and summarize using the output format in `roles/engineer.md`.

## Signature Output

Full template: [`roles/engineer.md#output-format`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/engineer.md#output-format). Returns `Summary`, `Changed Files`, `Verification` (command, exit code, concise output), and `Notes for Reviewer & QA` (edge cases, assumptions, skipped layers).

← Back to [Agent Gallery](Agent-Gallery)
