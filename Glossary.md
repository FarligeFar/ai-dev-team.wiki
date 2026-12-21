# Glossary

Short definitions for terms used across this wiki and the [`ai-dev-team`](https://github.com/FarligeFar/ai-dev-team) repository.

| Term | Meaning |
| :--- | :--- |
| **ATDD** | Acceptance-Driven Development — opt-in workflow where `QA Tester` writes black-box acceptance tests before `Engineer` writes production code ([`features/acceptance-driven-dev/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features/acceptance-driven-dev)). |
| **Red-on-base** | Proof that new or changed acceptance tests **fail** on the pinned base commit (with an assertion failure, not a setup/collection error) before passing on the PR branch. |
| **Steps 0–6** | The ATDD workflow phases in `atdd-loop.md`: Step 0 (public contract), Step 1 (black-box tests), Step 2 (shortcut audit), Step 3 (red-on-base check), Step 4 (human lock), Step 5 (implement), Step 6 (verification receipt & review). |
| **ATDD Receipt** | Compact verification summary attached at Step 6 recording model (`Single-PR`/`Two-PR`), base red result, change green result, whether `Engineer` modified `tests/acceptance/`, and shortcut tests included. |
| **Human Lead** | The human owner who sets goals, approves Step 4 locks and optional feature promotions, resolves open questions, authorizes role switches, and approves merges. |
| **Handoff format** | Standard Markdown block in `AGENTS.md` (`Summary`, `Changed / Inspected Files`, `Verification`, `Risks & Open Questions`) used when passing work between roles. |
| **Waves** | Grouping of independent, non-overlapping tasks executed in parallel during a release or slice, with file-ownership sequencing where edits touch the same file. |
| **Crystallization / shadow-verification** | Optional [Self-Optimization](Feature-Self-Optimization) pattern: turn repeated tasks into cheaper artifacts, run them alongside the frontier model in shadow mode first, and require a fallback trigger on drift before promoting. |
| **Starfish retro** | Retrospective format organizing learnings into five buckets: *Keep Doing*, *More Of*, *Less Of*, *Stop Doing*, and *Start Doing*. |
| **Brownfield / greenfield** | **Brownfield:** adopting `ai-dev-team` inside an existing repository without clobbering files. **Greenfield:** starting a brand-new repository from the GitHub template. |
| **`MNT-*` / `DEV-*` IDs** | Maintenance and New Development ticket prefixes used in the [`NumberGuessingGame`](Brownfield-Case-Studies) worked example — **project-specific conventions, not part of the `ai-dev-team` template**. |
