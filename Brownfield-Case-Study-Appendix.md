# `NumberGuessingGame` — Release & PR Appendix

Detailed per-PR and per-release log supporting [Worked Example: `NumberGuessingGame`](Brownfield-Case-Studies). All three releases occurred on `2026-12-21` in a small, single-author Python CLI demo repository.

---

## Baseline & Injection

- **Baseline (`8b64787`):** `10` tracked files including `guess.py`, `test_guess.py`, tracked `.coverage` and four `__pycache__/*.pyc` files (including `Guess.cpython-312.pyc` / `guess.cpython-312.pyc` case collision and stale `guess_test.cpython-312.pyc`), and `.vscode/settings.json` using `"-p", "*test.py"` (mismatching `test_guess.py`).
- **Bootstrap refresh (`dd98f2d` from `ai-dev-team@4aadba8`):** Added `AGENTS.md`, `roles/`, `playbooks/`, `docs/orchestration-guide.md`, `docs/quota-tips.md`, `.agents/`, `features/acceptance-driven-dev/`, `.github/CODEOWNERS`, and `.github/workflows/acceptance-check.yml`.

---

## Release 1 — *"Baseline Safety & Test Net"* (`v1.0.0`, PR #3–#11)

- **PR #3 (`c370658`) — Repo hygiene:** Added `.gitignore`, untracked `.coverage` and `__pycache__/*.pyc`, fixed `.vscode/settings.json` to `"-p", "test_*.py"`, added `coverage html` before `htmlcov/` upload in `python-tests.yml`, and added `tests/acceptance/test_repo_hygiene.py` (`6/6` green).
- **PR #4 (`03f843c`) — Team backlog & R1 plan:** Created `docs/backlog.md` and prioritized `MNT-14` (`README.md` rewrite).
- **PR #5–#6 (`8b0fc6b`, `e3555af`) — Wave 1:** Rewrote `README.md` (`MNT-14`), aligned Python `3.12` + `coverage>=7,<8` docs (`MNT-02`), scanned 14 commits for secrets (`MNT-01`: `0` found), hardened `acceptance-check.yml` SHA interpolation via `env:` (`MNT-05`), and wrote `ADR-001` (`MNT-12`). Wave 1 closeout published [`r1-wave-1.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-wave-1.md) and logged `MNT-15..26`.
- **PR #7 (`fe9133d`) — Unit test safety net:** Added `check_guess()` boundary/string tests (`MNT-03`) and replay flow/state-reset tests (`MNT-09`).
- **PR #8 (`60ad2c7`) — Unicode bug fix:** Fixed invalid-input handling and attempt-counter accuracy including the Unicode superscript `isdigit()` (`"²"`) crash via red-on-base ATDD (`MNT-04`).
- **PR #9 (`fcfd3ee`) — CI coverage floor:** Enforced `--fail-under=90` in `python-tests.yml` (`MNT-07`).
- **PR #10 (`a56cb78`) — R1 closeout:** Published [`r1-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-final.md) (`5/5` unit, `11/11` acceptance, `95%` total / `90%` `guess.py`).
- **PR #11 (`bb49722`) — Starfish retro:** Captured [`R1-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R1-retrospective-notes.md), logged `MNT-27..32`, and locked R2 scope.

---

## Release 2 — *"Rock-Solid Game & Hardened CI"* (PR #13–#18)

- **PR #12 (superseded):** Left open during R2 after PR #13 carried its `MNT-33` backlog entry.
- **PR #13 (`a4eb329`) — Wave 1:** Credited `ai-dev-team` in `README.md` (`MNT-33`), added `.github/pull_request_template.md` (`MNT-19`), and added an unmocked `subprocess.run` CLI smoke test (`MNT-27`).
- **PR #14 (`27c798c`) — Windows `cp1252` fix:** Safely handled non-UTF-8 emoji output at the stdout boundary without stripping `check_guess()` emojis (`MNT-08`).
- **PR #15 (`2879560`) — Iterative replay:** Replaced recursive `play_game()` replay with an iterative `O(1)` stack loop (`MNT-10`).
- **PR #16 (`6b73037`) — Bounds validation:** Rejected out-of-range guesses (`< 1` or `> 100`) without penalizing attempts (`MNT-11`).
- **PR #17 (`6f750fd`) — Pure engine + hardened CI:** Decoupled core game logic behind `ADR-001` (`MNT-13`), upgraded GitHub Actions to Node.js 24-native majors (`MNT-15`, zero deprecation warnings), pinned `uses:` to immutable 40-character commit SHAs (`MNT-28`), and added read-only `gitleaks` `v3.0.0` PR secret scanning (`MNT-06`).
- **PR #18 (`fb30a35`) — Closeout & Starfish retro:** Published [`r2-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r2-final.md) (`6/6` unit, `27/27` acceptance, `92%` coverage, `3/3` CI checks) and [`R2-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R2-retrospective-notes.md), logging `MNT-34` and `MNT-35`.

---

## Release 3 — *"Core Gameplay, Test Strategy & Readiness Gates"* (`v1.2.0`, PR #19–#24)

- **PR #19 (`95d3380`) — PO refinement:** Refined `DEV-02`–`DEV-05` and added `DEV-10` (server-backed Web UI Option B).
- **PR #20 (`b121ed0`) — Wave 1:** Added root MIT `LICENSE` (`MNT-22`), canonical `Test Target` field (`MNT-16`), `docs/test-strategy.md` (`MNT-20`), `.github/workflows/actionlint.yml` (`actionlint v1.7.12` + `ACTIONLINT_SHA256` check + pinned SHA, `MNT-29`), `status="round_over"` (`MNT-34`), and promoted `ADR-001` to `Accepted` (`MNT-35`).
- **PR #21 (`7de5eff`) — Wave 2:** Shipped `DEV-01` (`DIFFICULTY_PRESETS`, `argparse` flags, `play_game(config=None)` loss reveal, `GameConfig` `bool`/non-`int`/negative `min_val` fixes), `docs/architecture.md` (`MNT-25`), `ADR-001` sync, and `test-strategy.md` Section 5 Test Pyramid Guardrail. First push (`7ae9663`) dipped to `82%` coverage in CI; adding `10` fast unit tests in `c70bf98` raised total coverage to `99%`.
- **PR #22 (`6e0fbea`) — R3 closeout:** Updated `docs/backlog.md`, published [`r3-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r3-final.md), and logged `MNT-36`–`MNT-37`.
- **PR #23 (`4f31ca5`) — Closeout alignment & `v1.2.0` tag:** Aligned `r3-final.md` with PR #22 and the `r2-final.md` table format after a SHA mismatch (`7de5eff` vs. `6e0fbea`) was caught. Tag **`v1.2.0`** was cut at `4f31ca5` post-PR #23.
- **PR #24 (`d003fe9`) — Post-release Starfish retro:** Captured [`R3-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R3-retrospective-notes.md) and logged `MNT-38..41`.

---

## CI & Governance Files (`NumberGuessingGame`)

- [`.github/workflows/python-tests.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/python-tests.yml)
- [`.github/workflows/acceptance-check.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/acceptance-check.yml)
- [`.github/workflows/actionlint.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/actionlint.yml)
- [`.github/pull_request_template.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/pull_request_template.md)
- [`.github/CODEOWNERS`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/CODEOWNERS)
