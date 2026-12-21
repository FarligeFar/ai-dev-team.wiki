# Acceptance-Driven Development (ATDD)

An **opt-in, decoupled** workflow under [`features/acceptance-driven-dev/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/acceptance-driven-dev) where **`QA Tester`** writes independent, black-box acceptance tests **before** **`Engineer`** writes production code—and those tests are locked so the implementer cannot lower the bar it is judged against.

When the same agent writes both code and tests, green tests only prove the code matches that agent's *own assumption*. ATDD adds **test-first authorship**, **independent black-box tests**, **human/technical locking**, and **red-on-base proof**.

```mermaid
flowchart LR
    AC["Acceptance Criteria<br/>(Step 0 contract)"] --> QA["QA Tester writes<br/>locked tests"]
    QA --> Red["Red-on-base proof<br/>(must fail on base)"]
    Red --> Eng["Engineer implements<br/>minimal change"]
    Eng --> Green["Green-on-PR +<br/>CI gate"]
    Green --> Receipt["ATDD Receipt<br/>(Step 6 verification)"]
```

*(See [Optional Features](Optional-Features) for how to opt in and keep core `AGENTS.md` lean.)*

---

## Core Files & Hard-Enforcement Templates

Plain Markdown defines the process; GitHub templates add real enforcement (prompts alone cannot physically block edits):

| File | Purpose |
| :--- | :--- |
| [`features/acceptance-driven-dev/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/README.md) | 4 interlocking principles, risk-based team flow table, opt-in / disable steps |
| [`features/acceptance-driven-dev/atdd-loop.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/atdd-loop.md) | 6-step loop (public contract → black-box tests → shortcut audit → red-on-base → lock → implement → receipt) |
| [`templates/CODEOWNERS.example`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/templates/CODEOWNERS.example) | Requires human Code Owner approval for `tests/acceptance/`, `CODEOWNERS`, workflows, and runner configs |
| [`templates/acceptance-red-on-base.yml.example`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/templates/acceptance-red-on-base.yml.example) | Single-PR GitHub Actions template proving changed acceptance tests fail on `base.sha` and pass on PR |

---

## Real-World Implementation: `NumberGuessingGame`

[`NumberGuessingGame`](https://github.com/FarligeFar/NumberGuessingGame) uses the **Single-PR ATDD model** in production across three releases (R1–R3).

### 1. CI Workflow & Locking
- **[`.github/workflows/acceptance-check.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/acceptance-check.yml):** Runs on every `pull_request` (no `paths:` filter, so required checks never hang) and exits cleanly when `tests/acceptance/` is unchanged. When changed, it checks out the PR branch and pinned `base.sha` (passing `BASE_SHA` / `PR_SHA` via `env:`), uses SHA-pinned `actions/checkout` (`v7.0.1`) and `actions/setup-python` (`v7.1.0`, Python `3.12`), blocks deletion of `tests/acceptance/`, runs `python -m unittest discover -v -s tests/acceptance -p "test_*.py"` against **base** (rejecting exit `0`, `5`, `126`, `127` as invalid red proofs), then requires green on the **PR branch**.
- **[`.github/CODEOWNERS`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/CODEOWNERS):** Locks `/tests/acceptance/`, `/.github/CODEOWNERS`, `/.github/workflows/`, `/.vscode/settings.json`, and `/.agents/` to `@FarligeFar`.

### 2. Local `atdd-loop.md` Tweak
Compared to the upstream template, [`NumberGuessingGame/features/acceptance-driven-dev/atdd-loop.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/features/acceptance-driven-dev/atdd-loop.md) adds one bullet under **Step 0** (`MNT-16`) requiring a canonical **`Test Target`** label before writing tests:
- `` `tests/acceptance/` (red-on-base) `` — new behavior or bug fixes that fail on base under `acceptance-check.yml`
- `` `test_*.py` (characterization) `` — tests for *already-working* behavior (must not go in `tests/acceptance/`)
- `` `doc/spike checklist` `` — docs, process, workflow, or spike items

### 3. Acceptance Test Suite & Growth (R1 → R2 → R3)

All tests live in a **package-less** `tests/acceptance/` directory (no `__init__.py`). Growth across verified release notes:

| Release | Baseline Commit | Acceptance Tests | Unit Tests (`test_guess.py`) | CI Coverage |
| :--- | :--- | ---: | ---: | ---: |
| **R1** ([`r1-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-final.md)) | `fcfd3ee` | `11` | `5` | `95%` |
| **R2** ([`r2-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r2-final.md)) | `6f750fd` | `27` | `6` | `92%` |
| **R3** ([`r3-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r3-final.md)) | `6e0fbea` | `40` | `16` | `99%` |

Current `tests/acceptance/` files (`40` `def test_*` methods total):

| File | Methods | Focus |
| :--- | ---: | :--- |
| [`test_dev01_difficulty.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_dev01_difficulty.py) | `10` | `DIFFICULTY_PRESETS`, CLI flags, loss reveal, `GameConfig` validation (`DEV-01`) |
| [`test_repo_hygiene.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_repo_hygiene.py) | `10` | Workflow/SHA/hygiene checks |
| [`test_game_engine.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_game_engine.py) | `8` | Pure `ADR-001` engine contract with injected `rng` (`MNT-13`) |
| [`test_mnt34_post_finish.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_mnt34_post_finish.py) | `3` | `status="round_over"` after won/lost rounds (`MNT-34`) |
| [`test_range_validation.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_range_validation.py) | `3` | Out-of-range guesses without attempt penalty (`MNT-11`) |
| [`test_windows_encoding.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_windows_encoding.py) | `3` | Windows `cp1252` / `PYTHONUTF8=0` emoji safety (`MNT-08`) |
| [`test_invalid_input.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_invalid_input.py) | `2` | Invalid input & Unicode superscript `isdigit()` (`"²"`) crash (`MNT-04`) |
| [`test_replay_loop.py`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/tests/acceptance/test_replay_loop.py) | `1` | Iterative replay loop (`MNT-10`) |

### 4. Key Lessons from Strategy & Retrospectives
Sources: [`docs/test-strategy.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/test-strategy.md), [`R2-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R2-retrospective-notes.md), and [`R3-retrospective-notes.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/retrospectives/R3-retrospective-notes.md):

- **Test Pyramid Guardrail (`PR #21`):** Track tests by **execution layer and speed**, not folder name. Pre-PR #21 snapshot (`46` tests, `~2.6s`): `22` unit/static (`48%`), `18` integration/tooling (`39%`), and `6` true game E2E subprocess (`13%`). Forward-looking rule: keep `tests/acceptance/` to **1–5 lean black-box contract/journey tests per feature** and put exhaustive edge-case matrices in root `test_*.py`.
- **`tests/acceptance/` does not feed the CI coverage floor:** `python-tests.yml` measures root unit tests with `--fail-under=90`. PR #21's first push (`7ae9663`) dropped to `82%` before `c70bf98` raised it to `99%` with `+10` fast unit tests.
- **Step 2 shortcut audits catch real bugs:** Audits caught `DEV-01` gaps (`GameConfig` `bool`/non-`int`/negative `min_val` validation and `play_game()` loss reveal) before implementation began.
- **Real red-on-base + unmocked checks:** Pair red-on-base acceptance tests with unmocked subprocess checks (`cp1252` + `PYTHONUTF8=0`, CLI smoke test) so I/O bugs cannot hide behind mocks.

*(See [Brownfield Case Studies](Brownfield-Case-Studies) for the broader R1–R3 release story.)*
