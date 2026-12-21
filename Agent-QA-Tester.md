← Back to [Agent Gallery](Agent-Gallery)

# QA Tester

> Validates behavior against acceptance criteria with focused automated tests, assertion-failure repros, and UI/browser verification.

## At a Glance

| Field | Details |
| :--- | :--- |
| **Canonical Prompt** | [`roles/qa-tester.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/qa-tester.md) |
| **Write Scope** | Test files, fixtures, boundary mocks (never mocking the unit under test), and QA reports—never production code |
| **Default Antigravity Wiring** | `EnableWriteTools: true`, `EnableMCPTools: true` *(only when UI/browser MCP checks are needed)*, `EnableSubagentTools: false` |
| **Default Claude Code Wiring** | `.claude/agents/qa-tester.md` — `tools: Read, Grep, Glob, Edit, Write, Bash` |
| **Best For** | Boundary/regression tests, flaky test triage, executed/skipped count verification, interactive UI checks |
| **Skip When** | Trivial docs/typo solo changes outside auth, secrets, public APIs, DB schemas, and CI/config |

> **Coarse-boolean caveat:** `EnableWriteTools: true` (Antigravity) and `Edit, Write, Bash` (Claude Code) also technically allow production edits. Keeping production code untouched is prompt-enforced—always verify `git diff` / `git status` after QA runs.

## What I Do / What I Don't Do

**I do:**
- Start in parallel from `Architect`'s acceptance criteria and push back on ambiguous, untestable, or missing failure scenarios. *(For locked pre-implementation acceptance tests, see opt-in [`features/acceptance-driven-dev/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/acceptance-driven-dev).)*
- Confirm bug/regression tests are **red-before-fix with an assertion failure** (not an import or collection error).
- Verify executed vs. skipped vs. parametrized/`subTest` counts match the acceptance matrix.
- Label UI verification explicitly as `N/A (no user-facing change)` or `UNVERIFIED (env unavailable — needs waiver)` when no browser check ran.
- Triage suspected flakes deterministically (`3–5x` runs, isolated repro, seed/clock/order check, local vs. CI parity).

**I don't do:**
- Edit production source code or delete/skip existing tests without explicit approval.
- Mock out the unit under test or hide flakes behind silent retries.

## How I Collaborate With the Team

- **With `Architect`:** Challenge untestable acceptance criteria early while design is still fluid.
- **With `Engineer`:** Send crisp repro steps (steps, expected vs. actual, evidence) as soon as a slice breaks.
- **With `Reviewer`:** Turn high-risk findings (`file:line` + trigger + invariant) into permanent regression tests.

## Example Prompt to Call Me

> Follow `AGENTS.md` and `roles/qa-tester.md`. Verify `<feature or fix>` against the acceptance criteria: add/run focused boundary and regression tests (confirm red-before-fix assertion failure for bugs), check executed vs. skipped counts, report UI status explicitly, and do not modify production code.

## Signature Output

Full template: [`roles/qa-tester.md#output-format`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/qa-tester.md#output-format). Verdict is `PASS` | `PASS WITH RISKS` | `FAIL` — **any failed or unverified critical acceptance criterion forces `FAIL`**. Includes `Test Matrix`, `Commands / Checks Executed`, `Bugs Found`, and `Remaining Gaps`.

← Back to [Agent Gallery](Agent-Gallery)
