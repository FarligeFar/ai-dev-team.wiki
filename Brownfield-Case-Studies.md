# Brownfield Case Studies

Real-world walkthroughs of adopting **ai-dev-team** inside existing repositories. These case studies live in the Wiki so the [template repository](https://github.com/FarligeFar/ai-dev-team) itself stays lean, generic, and stack-agnostic.

---

## Case Study 1: `NumberGuessingGame` (Python CLI — 3 Full Release Cycles)

- **Repository:** [`FarligeFar/NumberGuessingGame`](https://github.com/FarligeFar/NumberGuessingGame)
- **Baseline:** `8b64787` (small Python CLI game with `guess.py`, `test_guess.py`, and basic CI)
- **Current state:** `d003fe9` (post-PR #24, release **`v1.2.0`**)
- **Date range in release docs:** `2026-12-21` (R1, R2, and R3 completed across PR #3–#24)

This walkthrough covers injecting `ai-dev-team` into an existing brownfield repo and running **three full release cycles** (`R1`, `R2`, `R3`) using backlog refinement, parallel multi-agent execution, strict ATDD (red-on-base → green-on-PR), Starfish retrospectives, and continuous backlog feedback.

---

## Executive Summary

| Stage | Commits / PRs | Unit Tests | Acceptance Tests | CI Coverage | CI Checks | Key Outcome |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Starting state** | `8b64787` (PR #1–#2) | `1` | `0` | No floor | `1` (basic) | Tracked `.coverage` & `__pycache__/*.pyc` (incl. `Guess`/`guess` collision), `-p "*test.py"` mismatch |
| **Injection** | `dd98f2d` (from `ai-dev-team@4aadba8`) | `1` | `0` | No floor | `2` (added ATDD) | `AGENTS.md`, `roles/`, `playbooks/`, `.agents/`, `.github/CODEOWNERS`, `acceptance-check.yml` |
| **R1 (`v1.0.0`)** | PR #3–#10 + Retro PR #11 (`bb49722`) | `5/5` | `11/11` | `95%` (`guess.py` `90%`) | `2` (`--fail-under=90`) | Hygiene, `README.md`, `ADR-001`, Unicode `"²"` fix, coverage floor, retro logged `MNT-27..32` |
| **R2** | PR #13–#17 + Closeout/Retro PR #18 (`fb30a35`) | `6/6` | `27/27` | `92%` (`guess.py` `87%`) | `3/3` green | `cp1252` fix, iterative loop, `1–100` bounds, pure engine (`MNT-13`), Node 24 SHA-pinned CI + `gitleaks` |
| **R3 (`v1.2.0`)** | PR #19–#24 (`d003fe9`) | `16/16` | `40/40` | `99%` (`guess.py` `98%`) | `4/4` green | `DEV-01` presets/`argparse`, `round_over` state, `architecture.md`, `test-strategy.md`, `actionlint`, `LICENSE` |
| **Current state** | `d003fe9` (`main`) | **`16/16`** | **`40/40`** (`56` total) | **`99%`** (`277` stmts, `4` miss) | **`4/4` green** | **`51` tracked backlog items:** `41` `MNT-*` (`26` Done, `15` Backlog) + `10` `DEV-*` (`1` Done, `9` Backlog) |

> **Note:** `PR #12` was superseded and left open during R2 after `PR #13` carried its `MNT-33` backlog entry—flagged explicitly in the R2 retrospective as a process lesson.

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

Every cycle feeds verified findings back into [`docs/backlog.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/backlog.md) as numbered Maintenance (`MNT-*`) or New Development (`DEV-*`) tickets with group, labels, priority, size, lead role, dependencies, and (starting in R3 via `MNT-16`) an explicit `Test Target`.

---

## Phase 0: Brownfield Injection & Bootstrap Lessons

### Baseline State (`8b64787`)
Before adoption, the repo had 10 tracked files:
- `guess.py` and `test_guess.py`
- Tracked binary artifacts: `.coverage` and four `__pycache__/*.pyc` files (including both `Guess.cpython-312.pyc` and `guess.cpython-312.pyc`—a case collision on Windows/macOS—plus stale `guess_test.cpython-312.pyc`)
- `.vscode/settings.json` configured with `"-p", "*test.py"`, which did **not** match `test_guess.py`
- CI targeting Python `3.12` with `coverage`, while the local bootstrap environment lacked `coverage` (documented in `AGENTS.md` with the stdlib fallback `python -m unittest discover -v`)

### Bootstrap Refresh (`dd98f2d` from `ai-dev-team@4aadba8`)
The repo was bootstrapped with `ai-dev-team@4aadba8` adding `AGENTS.md`, `roles/`, `playbooks/`, `docs/orchestration-guide.md`, `docs/quota-tips.md`, the Antigravity adapter (`.agents/`), opt-in ATDD (`features/acceptance-driven-dev/`), `.github/CODEOWNERS`, and `.github/workflows/acceptance-check.yml`.

### Upstream Bugs Exposed in `ai-dev-team`
Running a real brownfield injection surfaced four concrete template bugs that fed directly back into `ai-dev-team`:
1. **12 dead links to uncopied optional folders** — core docs linked directly to optional modules/adapters that a core-only brownfield copy skips. (Fixed upstream in `c07ae0f`.)
2. **Wrong-target `../README.md` anchor** — relative anchor drift caught during link auditing and tightened alongside the Markdown link checker. (Fixed upstream in `ec28982`.)
3. **PowerShell `;` exit-code masking** — chaining commands with `;` in Windows PowerShell masks a non-zero exit code from earlier commands. Documented under [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks).
4. **`.agents/agents/*.md` read-only default** — static Antigravity agent stubs cannot be relied on alone for write/exec permissions; tool rights must be wired at runtime via `define_subagent`. (Fixed upstream in `4aadba8`.)

---

## Release-by-Release Walkthrough

### Release 1 — *"Baseline Safety & Test Net"* (`v1.0.0`, PR #3–#11)

- **PR #3 (`c370658`) — Repo hygiene first:** Added `.gitignore`, untracked `.coverage` and `__pycache__/*.pyc`, fixed `.vscode/settings.json` to `"-p", "test_*.py"`, added `coverage html` before `htmlcov/` upload in `python-tests.yml`, and added `tests/acceptance/test_repo_hygiene.py` (`6/6` green).
- **PR #4 (`03f843c`) — Team backlog & locked R1 plan:** Created `docs/backlog.md` and prioritized `MNT-14` (`README.md` rewrite) into Release 1.
- **PR #5–#6 (`8b0fc6b`, `e3555af`) — Wave 1:** Rewrote `README.md` (`MNT-14`), aligned Python `3.12` + `coverage>=7,<8` docs (`MNT-02`), scanned 14 commits for secrets (`MNT-01`: `0` found), hardened `acceptance-check.yml` SHA interpolation via `env:` (`MNT-05`), and wrote `ADR-001` (`MNT-12`). Wave 1 closeout published [`r1-wave-1.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-wave-1.md) and logged `MNT-15..26`.
- **PR #7 (`fe9133d`) — Unit test safety net:** Added `check_guess()` boundary/string tests (`MNT-03`) and replay flow/state-reset tests (`MNT-09`).
- **PR #8 (`60ad2c7`) — Unicode bug fix:** Fixed invalid-input handling and attempt-counter accuracy including the Unicode superscript `isdigit()` (`"²"`) crash via red-on-base ATDD (`MNT-04`).
- **PR #9 (`fcfd3ee`) — CI coverage floor:** Enforced `--fail-under=90` in `python-tests.yml` (`MNT-07`).
- **PR #10 (`a56cb78`) — R1 closeout:** Published [`r1-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-final.md) (`5/5` unit, `11/11` acceptance, `95%` total / `90%` `guess.py`).
- **PR #11 (`bb49722`) — Starfish retrospective:** Captured [`R1-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R1-retrospective-notes.md), logged `MNT-27..32`, and locked R2 scope.

**R1 Retro Highlights:**
- *Worked:* ATDD Step 0 contract locking and Step 2 shortcut audits caught real issues early (Unicode `"²"`/`"١"` bypasses, case collisions, package-less `tests/acceptance/`).
- *Pinched:* Read-only `QA Tester`/`Engineer` passes returned `UNVERIFIED` without `EnableWriteTools: true`; Node.js 20 deprecation warnings appeared in CI; local `gh.exe` wasn't checked in standard Windows install paths.
- *Fed back into backlog:* `MNT-15` (Node.js 24 bump), `MNT-16` (`Test Target` field), `MNT-18` (`define_subagent` flag matrix), `MNT-19` (PR template), `MNT-27` (unmocked subprocess smoke test), `MNT-28` (40-char SHA pins), `MNT-29` (`actionlint`).

### Release 2 — *"Rock-Solid Game & Hardened CI"* (PR #13–#18)

- **PR #13 (`a4eb329`) — Wave 1:** Credited `ai-dev-team` in `README.md` (`MNT-33`), added `.github/pull_request_template.md` (`MNT-19`), and added an unmocked `subprocess.run` CLI smoke test (`MNT-27`).
- **PR #14 (`27c798c`) — Windows `cp1252` fix:** Safely handled non-UTF-8 emoji output at the stdout boundary without stripping `check_guess()` emojis (`MNT-08`).
- **PR #15 (`2879560`) — Iterative replay:** Replaced recursive `play_game()` replay with an iterative `O(1)` stack loop (`MNT-10`).
- **PR #16 (`6b73037`) — Bounds validation:** Rejected out-of-range guesses (`< 1` or `> 100`) without penalizing attempts (`MNT-11`).
- **PR #17 (`6f750fd`) — Pure engine + hardened CI:** Decoupled core game logic behind `ADR-001` (`MNT-13`), upgraded GitHub Actions to Node.js 24-native majors (`MNT-15`, **zero deprecation warnings**), pinned `uses:` to immutable 40-character commit SHAs (`MNT-28`), and added read-only `gitleaks` `v3.0.0` PR secret scanning (`MNT-06`).
- **PR #18 (`fb30a35`) — Closeout & Starfish retro:** Published [`r2-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r2-final.md) (`6/6` unit, `27/27` acceptance, `92%` coverage, `3/3` CI checks) and [`R2-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R2-retrospective-notes.md), logging `MNT-34` and `MNT-35`.

**R2 Retro Highlights:**
- *Worked:* Serializing `guess.py` edits (`MNT-08` → `MNT-10` → `MNT-11` → `MNT-13`) and bundling same-file CI edits (`MNT-15` + `MNT-28`) eliminated merge conflicts; unmocked `cp1252` + `PYTHONUTF8=0` subprocess tests caught real terminal crashes.
- *Pinched:* Long-lived read-only subagent threads drifted out of sync with live diffs; `PR #12` lingered open after being superseded; complex inline PowerShell quoting broke `gh pr create` (switched to `--fill` / `--body-file`).
- *Fed back into backlog:* `MNT-34` (dedicated post-finish `submit_guess()` status before `DEV-01` adds loss states) and `MNT-35` (promote `ADR-001` from `Proposed` to `Accepted`).

### Release 3 — *"Core Gameplay, Test Strategy & Readiness Gates"* (`v1.2.0`, PR #19–#24)

- **PR #19 (`95d3380`) — PO refinement:** Refined `DEV-02`–`DEV-05` and added `DEV-10` (server-backed Web UI Option B).
- **PR #20 (`b121ed0`) — Wave 1:** Added root MIT `LICENSE` (`MNT-22`), canonical `Test Target` field (`MNT-16`), `docs/test-strategy.md` (`MNT-20`), `.github/workflows/actionlint.yml` (`actionlint v1.7.12` + `ACTIONLINT_SHA256` verification + pinned SHA, `MNT-29`), `status="round_over"` (`MNT-34`), and promoted `ADR-001` to `Accepted` (`MNT-35`).
- **PR #21 (`7de5eff`) — Wave 2:** Shipped `DEV-01` (`DIFFICULTY_PRESETS`, `argparse` flags, `play_game(config=None)` loss reveal, `GameConfig` `bool`/non-`int`/negative `min_val` fixes), `docs/architecture.md` (`MNT-25`), `ADR-001` sync, and `test-strategy.md` Section 5 Test Pyramid Guardrail. First push (`7ae9663`) dipped to `82%` coverage in CI; adding 10 fast unit tests in `c70bf98` raised total coverage to **`99%`**.
- **PR #22 (`6e0fbea`) — R3 closeout:** Updated `docs/backlog.md`, published [`r3-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r3-final.md), and logged `MNT-36`–`MNT-37`.
- **PR #23 (`4f31ca5`) — Closeout alignment fix:** Aligned `r3-final.md` with PR #22 and the `r2-final.md` table format after the PO caught a SHA mismatch (`7de5eff` vs. `6e0fbea`).
- **PR #24 (`d003fe9`) — Starfish retrospective:** Captured [`R3-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R3-retrospective-notes.md) and logged `MNT-38..41`.

**R3 Retro Highlights:**
- *Worked:* Contract-first sequencing (`MNT-35` + `MNT-34` → `DEV-01`), single-writer file ownership (`guess.py` now `219` lines), and supply-chain rigor (`actionlint v1.7.12` + `ACTIONLINT_SHA256`).
- *Pinched:* Relying on CI-only coverage checks let PR #21's first push drop to `82% < --fail-under=90`; bypassing Reviewer on closeout PR #22 let `r3-final.md` ship a stale baseline SHA; exhaustive matrices drifted into `tests/acceptance/` instead of fast root unit tests.
- *Fed back into backlog:* `MNT-38` (`requirements-dev.txt` pinning `coverage>=7,<8`), `MNT-39` (Release-Tag Accuracy Gate in `pr-checklist.md`), `MNT-40` (`ADR-002` cross-client conformance vectors), `MNT-41` (`DEV-04` Safety & Moderation Spec).

---

## What Worked / What Broke / What We Fixed First

### What Worked
- **ATDD red-on-base + Step 2 shortcut audits** caught real bugs before coding (Unicode `"²"`/`"١"`, `GameConfig` `bool`/negative values, `play_game()` loss reveal).
- **Single-writer sequencing & disjoint parallel waves** delivered 24 PRs with zero merge friction.
- **Unmocked runtime verification** (`MNT-27` subprocess smoke, `MNT-08` `cp1252` + `PYTHONUTF8=0`) validated real terminal behavior that mocked unit tests missed.
- **Retrospective-to-backlog loop** kept findings durable: R1 logged `MNT-27..32`, R2 logged `MNT-34..35`, R3 logged `MNT-38..41`.

### What Broke
- **Template link & Windows shell assumptions** exposed 12 dead brownfield links, `;` exit-code masking, and inline PowerShell quoting pitfalls in `gh pr create`.
- **Read-only agent threads** produced `UNVERIFIED` round-trips and drifted from live diffs across releases.
- **CI/local coverage gap** let PR #21's first push fall to `82%` before fast unit tests restored `99%`.
- **Skipping Reviewer on closeout PRs** let PR #22 ship a stale baseline commit SHA in `r3-final.md` until PR #23 fixed it.

### What We Fixed First
1. **Repo hygiene before features** (PR #3): `.gitignore`, untracking `.coverage` / `__pycache__`, fixing VS Code discovery.
2. **Test safety net & coverage gate before refactoring** (PR #7–#9): unit tests + Unicode fix + `--fail-under=90`.
3. **Engine decoupling & hardened CI before `DEV-01`** (PR #13–#17): `ADR-001` pure engine, `gitleaks`, Node.js 24 SHA-pinned actions.
4. **Contract & strategy gates before R4 UI/online work** (PR #20–#24): `LICENSE`, `actionlint`, `round_over`, `test-strategy.md`, `architecture.md`, and `MNT-38..41`.

---

## Links to Artifacts (`NumberGuessingGame`)

- [`docs/backlog.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/backlog.md) — full `MNT-*` / `DEV-*` backlog (`51` items)
- [`docs/adr/001-game-engine-contract.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/adr/001-game-engine-contract.md) — accepted pure game-engine API contract (`MNT-12`, `MNT-35`)
- [`docs/architecture.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/architecture.md) — pure engine vs. CLI adapter boundaries (`MNT-25`)
- [`docs/test-strategy.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/test-strategy.md) — test layers, smoke checks, and Test Pyramid Guardrail (`MNT-20`)
- **Release Notes:**
  - [`docs/release-notes/r1-wave-1.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-wave-1.md)
  - [`docs/release-notes/r1-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-final.md)
  - [`docs/release-notes/r2-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r2-final.md)
  - [`docs/release-notes/r3-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r3-final.md)
- **Retrospectives:**
  - [`docs/retrospectives/R1-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R1-retrospective-notes.md)
  - [`docs/retrospectives/R2-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R2-retrospective-notes.md)
  - [`docs/retrospectives/R3-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R3-retrospective-notes.md)
- **CI & Governance:**
  - [`.github/workflows/python-tests.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/python-tests.yml)
  - [`.github/workflows/acceptance-check.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/acceptance-check.yml)
  - [`.github/workflows/actionlint.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/actionlint.yml)
  - [`.github/pull_request_template.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/pull_request_template.md)
  - [`.github/CODEOWNERS`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/CODEOWNERS)
