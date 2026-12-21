# Worked Example: `NumberGuessingGame` (Demo Repo)

> **Context:** [`FarligeFar/NumberGuessingGame`](https://github.com/FarligeFar/NumberGuessingGame) is a **small, single-author Python CLI demo repository** where `ai-dev-team` was adopted to improve an existing codebase across three releases (`R1`, `R2`, `R3`). All three releases happened on **`2026-12-21`** (compressed demo cycle).

For the full PR-by-PR and release-by-release log, see the [Release & PR Appendix](Brownfield-Case-Study-Appendix).

---

## Executive Summary

| Stage | Commits / PRs | Unit Tests | Acceptance Tests | CI Coverage | CI Checks | Key Outcome |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Starting state** | `8b64787` (PR #1–#2) | `1` | `0` | No floor | `1` (basic) | Tracked `.coverage` & `__pycache__/*.pyc` (incl. `Guess`/`guess` collision), `-p "*test.py"` mismatch |
| **Injection** | `dd98f2d` (from `ai-dev-team@4aadba8`) | `1` | `0` | No floor | `2` (added ATDD) | `AGENTS.md`, `roles/`, `playbooks/`, `.agents/`, `.github/CODEOWNERS`, `acceptance-check.yml` |
| **R1 (`v1.0.0`)** | PR #3–#10 + Retro PR #11 (`bb49722`) | `5/5` | `11/11` | `95%` (`guess.py` `90%`) | `2` (`--fail-under=90`) | Hygiene, `README.md`, `ADR-001`, Unicode `"²"` fix, coverage floor, retro logged `MNT-27..32` |
| **R2** | PR #13–#17 + Closeout/Retro PR #18 (`fb30a35`) | `6/6` | `27/27` | `92%` (`guess.py` `87%`) | `3/3` green | `cp1252` fix, iterative loop, `1–100` bounds, pure engine (`MNT-13`), Node 24 SHA-pinned CI + `gitleaks` |
| **R3 (`v1.2.0`)** | PR #19–#23 (`4f31ca5`, tag) + Retro PR #24 (`d003fe9`) | `16/16` | `40/40` | `99%` (`guess.py` `98%`) | `4/4` green | `DEV-01` presets/`argparse`, `round_over` state, `architecture.md`, `test-strategy.md`, `actionlint`, `LICENSE` |

*(The repo also had `PR #12` left open after being superseded during R2—recorded as a process lesson in the R2 retrospective.)*

---

## The Operating Loop

```mermaid
flowchart LR
    A["Inject<br/>ai-dev-team"] --> B["Discover &<br/>Backlog"]
    B --> C["Refinement<br/>(Architect / PO / Team)"]
    C --> D["Locked Scope &<br/>Execution Waves"]
    D --> E["Parallel Execution<br/>(Engineer + Reviewer + QA<br/>ATDD red -> green)"]
    E --> F["Release Closeout &<br/>Release Notes"]
    F --> G["Starfish<br/>Retrospective"]
    G -->|"New MNT-* / DEV-*<br/>action items"| B
```

### Project Artifacts vs. Template Files

The following files were created **by the `NumberGuessingGame` team for its own continuous improvement loop**—they are **NOT part of the `ai-dev-team` template**:

- Backlog & refinement notes: [`docs/backlog.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/backlog.md) (`51` tracked items using `MNT-*` / `DEV-*` IDs)
- Release notes: [`r1-wave-1.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-wave-1.md), [`r1-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-final.md), [`r2-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r2-final.md), [`r3-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r3-final.md)
- Starfish retrospectives: [`R1`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R1-retrospective-notes.md), [`R2`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R2-retrospective-notes.md), [`R3`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R3-retrospective-notes.md)
- Project architecture & strategy docs: [`docs/adr/001-game-engine-contract.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/adr/001-game-engine-contract.md), [`docs/architecture.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/architecture.md), [`docs/test-strategy.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/test-strategy.md)

---

## What We Fixed in the Template Because of This

Adopting `ai-dev-team` inside an existing repository exposed four generalizable template issues that were fed back upstream:

1. **Dead links to uncopied optional folders** — core docs linked to optional `adapters/` and `features/` folders skipped by core-only brownfield copies. *(Fixed upstream in `c07ae0f`.)*
2. **Wrong-target `../README.md` anchor** — caught during link auditing and tightened alongside `.github/workflows/check-docs.yml`. *(Fixed upstream in `ec28982`.)*
3. **Multi-step `;` exit-code masking** — joining commands with `;` in CI `run:` blocks masks earlier non-zero exit codes. *(Documented in `playbooks/bootstrap.md` and [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks).)*
4. **Antigravity `.agents/agents/*.md` read-only default** — static agent stubs cannot grant write/exec permissions; runtime `define_subagent` wiring is required. *(Fixed upstream in `4aadba8`.)*

---

## What Worked / What Broke

### What Worked
- **ATDD red-on-base + Step 2 shortcut audits** caught concrete bugs before coding (Unicode `"²"`/`"١"` input handling, `GameConfig` `bool`/non-`int`/negative `min_val` validation, `play_game()` loss reveal).
- **Single-writer file ownership & parallel disjoint waves** kept edits on `guess.py`, `README.md`, and CI workflows cleanly separated across PR #3–#24.
- **Unmocked subprocess verification** (`MNT-27` CLI smoke test, `MNT-08` `cp1252` + `PYTHONUTF8=0`) caught real terminal encoding bugs that mocked unit tests missed.
- **Retrospective-to-backlog loop** turned findings into durable follow-ups (`MNT-27..32`, `MNT-34..35`, `MNT-38..41`).

### What Broke
- **Read-only agent threads** returned `UNVERIFIED` without `EnableWriteTools: true` and drifted from live diffs when reused across releases.
- **CI-only coverage check gap** allowed PR #21's first push (`7ae9663`) to drop to `82%` (below `--fail-under=90`) before `+10` fast unit tests in `c70bf98` raised it to `99%`.
- **Skipping Reviewer on closeout PRs** allowed PR #22 to ship a stale baseline SHA in `r3-final.md` (`7de5eff` instead of `6e0fbea`) until PR #23 fixed it.
- **Overloading `tests/acceptance/`** with exhaustive matrices instead of keeping `1–5` lean black-box contract tests per feature and putting unit matrices in root `test_*.py`.
