# Agent Gallery

The four core peer roles of **ai-dev-team**—plus one optional, disabled-by-default role—collaborate around [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md) with bidirectional feedback loops.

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

---

## Core Role Comparison

| Role | Primary Focus | Write Scope | Signature Output / Verdicts |
| :--- | :--- | :--- | :--- |
| **[Architect](#architect)** | Designs, API contracts, data models, parallelizable slices, trade-offs | Docs, ADRs, specs, schemas, plans only | `Goal & Non-Goals`, `Proposed Design`, `Implementation Plan`, `Acceptance Criteria` |
| **[Engineer](#engineer)** | Focused feature implementation, bug fixes, scoped refactors, unit tests | Full repo (agreed task scope) | `Summary`, `Changed Files`, `Verification`, `Notes for Reviewer & QA` |
| **[Reviewer](#reviewer)** | Read-only audit of diffs, correctness, security, shortcuts, sibling parity | **Strictly read-only** | `APPROVE` \| `APPROVE WITH NOTES` \| `CHANGES REQUESTED` |
| **[QA Tester](#qa-tester)** | Automated tests, boundary/regression checks, flaky repro, UI/browser checks | Test files, fixtures, external mocks, QA reports | `PASS` \| `PASS WITH RISKS` \| `FAIL` |

---

## Antigravity `define_subagent` Flag Matrix

This is the single Wiki copy of the runtime wiring table from [`adapters/antigravity/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/README.md) (because direct `.agents/agents/*.md` invocations spawn read-only):

| Role | `EnableWriteTools` | `EnableMCPTools` | `EnableSubagentTools` |
| :--- | :--- | :--- | :--- |
| `engineer` | `true` *(or main session for solo edits)* | `false` | `false` |
| `qa-tester` | `true` | `true` *(only when UI/browser MCP checks are needed)* | `false` |
| `reviewer` | `false` *(true read-only; parent passes `git diff <base>...HEAD` & `git status`)* | `false` | `false` |
| `architect` | `false` *(`true` only when persisting specs/ADRs)* | `false` | `false` *(`true` only when explicitly designated Team Lead)* |

> `EnableWriteTools: true` is a coarse boolean bundling file writes and shell execution. Always check `git diff` / `git status` after `qa-tester` or doc-writing `architect` runs.

---

## Architect

- **Tagline:** Turns ambiguous goals into clear, minimal designs, API contracts, and parallelizable slices.
- **Canonical prompt:** [`roles/architect.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/architect.md)
- **Write scope:** Documentation, ADRs, specs, API schemas, and implementation plans. Does **not** modify production code unless the Human Lead authorizes a role switch.
- **When to use / skip:** Use for ambiguous goals, API/schema changes, and multi-slice work. Skip for tiny typo fixes or straightforward scoped edits.
- **Example prompt:** *"Act as `Architect` following `roles/architect.md`. Design the contract and parallelizable slices for adding rate limiting to `/api/upload`. Return non-goals, trade-offs, and testable acceptance criteria."*
- **Signature output:** `Goal & Non-Goals`, `Proposed Design`, `Implementation Plan (Parallelizable Slices)`, `Key Trade-offs & Risks`, `Acceptance Criteria`, `Open Questions`.

## Engineer

- **Tagline:** Delivers clean, focused, idiomatic changes that satisfy agreed scope and pass verification.
- **Canonical prompt:** [`roles/engineer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/engineer.md)
- **Write scope:** Full repository write access within agreed scope. Does **not** refactor unrelated modules, add unapproved dependencies, weaken/delete failing tests, add `@skip`/`xfail` workarounds, mock out the system under test, hardcode test-specific branches, narrow assertions, or silently alter public APIs.
- **When to use / skip:** Use for feature slices, bug fixes, scoped refactors, and running all configured `AGENTS.md` test, lint/typecheck, and build commands.
- **Example prompt:** *"Act as `Engineer` following `roles/engineer.md`. Implement slice 1 from the approved design, add unit tests, and run the configured test, lint/typecheck, and build commands from `AGENTS.md`."*
- **Signature output:** `Summary`, `Changed Files`, `Verification` (exact command, exit code, concise output), `Notes for Reviewer & QA`.

*(Pre-merge hygiene checks live in [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) Section 1.)*

## Reviewer

- **Tagline:** Performs a strictly read-only audit of diffs, correctness, security, shortcut/gaming patterns, and sibling/template parity.
- **Canonical prompt:** [`roles/reviewer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/reviewer.md)
- **Write scope:** **Strictly read-only** (prompt-level rule; pair with runner tool allowlists and `git status --porcelain` for hard enforcement). Does **not** edit, create, or delete files unless the Human Lead authorizes a role switch.
- **When to use / skip:** Use whenever a diff or security-sensitive design exists (can run in parallel with `QA Tester`). Skipped only on the low-risk solo fast path in [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) (which excludes auth, secrets, public APIs, DB schemas, and CI/config changes).
- **Example prompt:** *"Act as `Reviewer` following `roles/reviewer.md`. Audit this diff (`git diff main...HEAD`) for correctness, security, shortcuts, and sibling parity. Return severity-ranked `file:line` findings and a verdict."*
- **Signature output & verdicts:** `APPROVE` | `APPROVE WITH NOTES` | `CHANGES REQUESTED`, plus `Summary`, `Inspected Scope`, `Findings` (`Blocker` / `Important` / `Nit`), `Verification Gaps`, and `Positive Callouts`.

## QA Tester

- **Tagline:** Validates behavior against acceptance criteria through automated tests, boundary/regression checks, flaky repro, and UI/browser verification.
- **Canonical prompt:** [`roles/qa-tester.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/roles/qa-tester.md)
- **Write scope:** Test files, fixtures, mocks (for external boundaries only—never mock the unit under test), and QA reports/checklists. Does **not** edit production code or delete/skip existing tests without explicit approval.
- **When to use / skip:** Use for bug fixes (verifying the test fails before the fix), boundary/regression checks, checking executed vs. skipped vs. parametrized/`subTest` counts, flaky repro (`3–5x` runs, failure category), and UI/browser flows. Skipped only on the low-risk solo fast path in [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md).
- **Example prompt:** *"Act as `QA Tester` following `roles/qa-tester.md`. Write and run tests for the login timeout acceptance criteria, verify counts match the matrix, and return a QA verdict."*
- **Signature output & verdicts:** `PASS` | `PASS WITH RISKS` | `FAIL` *(any failed or unverified critical acceptance criterion forces `FAIL`)*, plus `Test Matrix`, `Commands / Checks Executed`, `Bugs Found` (`High` / `Medium` / `Low`), and `Remaining Gaps`.

---

## Optional Feature Role

### Optimizer — *Optional — Disabled by Default*

- **Canonical prompt:** [`features/self-optimization/optimizer.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/optimizer.md) (module: [Self-Optimization](Feature-Self-Optimization))
- **Write scope:** Optimization proposals and the registry file (e.g., `docs/crystallized-library.md`); hands approved `scripts/` changes to `Engineer` and `playbooks/` changes to `Architect` / Human Lead.
- **Guardrail:** Never optimizes one-off tasks, bypasses shadow-verification, automates `QA Tester`'s independent acceptance-test authoring, or modifies locked `tests/acceptance/` or CI verification gates.
