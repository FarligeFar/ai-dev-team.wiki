# Acceptance-Driven Development (ATDD)

Opt-in workflow under [`features/acceptance-driven-dev/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/acceptance-driven-dev) that runs **Steps 0–6** ([`atdd-loop.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/atdd-loop.md)): `QA Tester` writes locked black-box acceptance tests **before** `Engineer` writes production code, with red-on-base proof and an `ATDD Receipt`.

```mermaid
flowchart LR
    AC["Acceptance Criteria<br/>(Step 0 contract)"] --> QA["QA Tester writes<br/>locked tests"]
    QA --> Red["Red-on-base proof<br/>(must fail on base)"]
    Red --> Eng["Engineer implements<br/>minimal change"]
    Eng --> Green["Green-on-PR +<br/>CI gate"]
    Green --> Receipt["ATDD Receipt<br/>(Step 6 verification)"]
```

---

## Core Files & Optional Hard-Enforcement Templates

| File | Purpose |
| :--- | :--- |
| [`features/acceptance-driven-dev/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/README.md) | Principles, risk-based flow table, opt-in / disable instructions, and caveats |
| [`features/acceptance-driven-dev/atdd-loop.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/atdd-loop.md) | **Steps 0–6** collaborative loop and `ATDD Receipt` format |
| [`templates/CODEOWNERS.example`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/templates/CODEOWNERS.example) | Requires human approval for `tests/acceptance/`, `CODEOWNERS`, and workflows *(test-runner configs are optional/commented examples to uncomment per stack)* |
| [`templates/acceptance-red-on-base.yml.example`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/templates/acceptance-red-on-base.yml.example) | Single-PR GitHub Actions template proving changed tests fail on `base.sha` (template rejects exit `0`, `126`, `127`) and pass on the PR |

*(See [Optional Features](Optional-Features) for how to opt in.)*

---

## Worked Example: `NumberGuessingGame` (Demo Repo)

[`NumberGuessingGame`](https://github.com/FarligeFar/NumberGuessingGame) enabled the **Single-PR ATDD model** across releases R1–R3:

- **CI workflow ([`.github/workflows/acceptance-check.yml`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/workflows/acceptance-check.yml)):** Runs on every `pull_request` (no `paths:` filter) and exits cleanly when `tests/acceptance/` is unchanged. Uses SHA-pinned `actions/checkout` (`v7.0.1`) and `actions/setup-python` (`v7.1.0`, Python `3.12`), passes `BASE_SHA`/`PR_SHA` via `env:`, blocks deletion of `tests/acceptance/`, and runs `python -m unittest discover -v -s tests/acceptance -p "test_*.py"`. **Repo-specific check:** in addition to rejecting exit `0`, `126`, and `127` (from the template), it also rejects exit `5` (no tests collected) as an invalid red proof.
- **Locking ([`.github/CODEOWNERS`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/.github/CODEOWNERS)):** Protects `/tests/acceptance/`, `/.github/CODEOWNERS`, `/.github/workflows/`, `/.vscode/settings.json`, and `/.agents/` (`@FarligeFar`).
- **Local `atdd-loop.md` tweak (`MNT-16`):** [`NumberGuessingGame/features/acceptance-driven-dev/atdd-loop.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/features/acceptance-driven-dev/atdd-loop.md) adds a Step 0 **`Test Target`** requirement with three values: `` `tests/acceptance/` (red-on-base) ``, `` `test_*.py` (characterization) ``, and `` `doc/spike checklist` ``.
- **Suite size & growth (package-less [`tests/acceptance/`](https://github.com/FarligeFar/NumberGuessingGame/tree/main/tests/acceptance)):**
  - **R1** ([`r1-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r1-final.md), `fcfd3ee`): `11` acceptance tests (`5` unit tests, `95%` CI coverage)
  - **R2** ([`r2-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r2-final.md), `6f750fd`): `27` acceptance tests (`6` unit tests, `92%` CI coverage)
  - **R3** ([`r3-final.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/release-notes/r3-final.md), `6e0fbea`): **`8` files / `40` `def test_*` methods** (`16` unit tests, `99%` CI coverage) — covering `DEV-01` CLI/difficulty (`10`), repo hygiene (`10`), `ADR-001` engine (`8`), `MNT-34` `round_over` (`3`), range validation (`3`), Windows `cp1252` encoding (`3`), invalid input/`"²"` (`2`), and iterative replay (`1`).

### Key Lessons from Strategy & Retrospectives
- **Test Pyramid Guardrail (`PR #21`):** Pre-PR #21 snapshot in [`docs/test-strategy.md`](https://github.com/FarligeFar/NumberGuessingGame/blob/main/docs/test-strategy.md) (`46` tests, `~2.6s`): `22` unit/static (`48%`), `18` integration/tooling (`39%`), `6` E2E subprocess (`13%`). Rule adopted: keep `tests/acceptance/` to **1–5 lean black-box contract/journey tests per feature** and place exhaustive edge-case matrices in root `test_*.py`.
- **Coverage floor separation:** `python-tests.yml` measures root unit tests (`--fail-under=90`), not `tests/acceptance/`. PR #21's first push (`7ae9663`) dipped to `82%` before `c70bf98` raised it to `99%` with `+10` fast unit tests.
- **Step 2 shortcut audits & unmocked checks:** Audits caught `DEV-01` gaps (`GameConfig` `bool`/non-`int`/negative `min_val` validation and `play_game()` loss reveal) before coding; unmocked `cp1252` subprocess checks caught real terminal crashes.

*(See [Worked Example: `NumberGuessingGame`](Brownfield-Case-Studies) and its [Release & PR Appendix](Brownfield-Case-Study-Appendix) for full context.)*
