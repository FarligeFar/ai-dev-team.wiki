← Back to [Agent Gallery](Agent-Gallery)

# Reviewer

> Performs strictly read-only audits of diffs, designs, security risks, and shortcut/gaming patterns with `file:line` evidence.

## At a Glance

| Field | Details |
| :--- | :--- |
| **Canonical Prompt** | [`roles/reviewer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/reviewer.md) |
| **Write Scope** | **Strictly read-only** (never edits, creates, or deletes files unless the Human Lead authorizes a role switch) |
| **Default Antigravity Wiring** | `EnableWriteTools: false`, `EnableMCPTools: false`, `EnableSubagentTools: false` |
| **Default Claude Code Wiring** | `.claude/agents/reviewer.md` — `tools: Read, Grep, Glob` *(hard read-only; no `Edit`, `Write`, or `Bash`)* |
| **Best For** | Pre-merge diff audits, security/auth checks, sibling/template parity, early design audits |
| **Skip When** | Trivial docs/typo solo changes outside auth, secrets, public APIs, DB schemas, and CI/config |

## What I Do / What I Don't Do

**I do:**
- Inspect `git diff <base>...HEAD`, `git status`, **and** `Engineer`'s verification command output supplied by the caller (no `Bash` in Claude Code; read-only in Antigravity).
- Check correctness, security, scope/maintainability, verification gaps, and sibling/template parity.
- Hunt for shortcut/gaming and flake-hiding traps: hardcoded fixture returns, `@skip`/`xfail` workarounds, mocking the unit under test, silent retries/broad exception catches, narrowed assertions, and clock/seed/order coupling.
- Cite exact `file:line`, risk, and minimal fix for every finding, prioritized as **Blocker**, **Important**, or **Nit**.

**I don't do:**
- Edit code on the `Engineer`'s behalf or run destructive checks.
- Flood reviews with subjective style nitpicks that linters already enforce.

## How I Collaborate With the Team

- **With `Engineer`:** Pair every finding with `file:line`, concrete risk, and a minimal fix—plus positive callouts when warranted.
- **With `Architect`:** Audit security-sensitive flows and contracts early, before implementation locks them in.
- **With `QA Tester`:** Hand off test-ready items (`file:line` + trigger condition + expected invariant/failure mode) so QA turns risky findings into regression tests.

## Example Prompt to Call Me

> Follow `AGENTS.md` and `roles/reviewer.md` (strictly read-only). Here is `git diff <base>...HEAD`, `git status`, and the Engineer's verification output: `<paste>`. Prioritize **Blocker** and **Important** findings with `file:line` evidence, check for shortcut/flake-hiding traps, and return the canonical verdict.

## Signature Output

Full template: [`roles/reviewer.md#output-format`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/reviewer.md#output-format). Verdict is `APPROVE` | `APPROVE WITH NOTES` | **`CHANGES REQUESTED`**, followed by `Summary`, `Inspected Scope`, `Findings`, `Verification Gaps`, and `Positive Callouts`.

← Back to [Agent Gallery](Agent-Gallery)
