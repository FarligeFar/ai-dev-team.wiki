# ai-dev-team Wiki

- **Plain Markdown, no framework lock-in:** A single [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md) contract, four peer role prompts, and two checklists that work in any editor or CLI.
- **Built for existing and new repos:** Copy only core files into a brownfield repo without overwriting `README.md`, `LICENSE`, or CI, or generate a new repo from the template.
- **Opt-in rigor:** Advanced modules like [ATDD](Feature-Acceptance-Driven-Development) and [Self-Optimization](Feature-Self-Optimization) stay decoupled and disabled by default.

**Is it for you?** Good fit if you want structured human-in-the-loop agent roles without SDKs; not a fit if you need fully unattended execution or OS-level sandboxing from Markdown alone. Read [Why and Limitations](Why-and-Limitations) first.

---

## The 10-Minute Path

1. Decide your path (**greenfield** template vs. **brownfield** existing repo) in [Getting Started](Getting-Started).
2. Fill the 5 `Project Context` lines in `AGENTS.md` and run every command once.
3. Optionally wire your editor/CLI with [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks).
4. Review the peer team in [Agent Gallery](Agent-Gallery) and run your first prompt from [`examples/demo-prompts.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/examples/demo-prompts.md).

### One Normal PR

- **Typo / tiny low-risk edit:** `Engineer` runs Section 1 of [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) (excluding auth, secrets, public APIs, DB schemas, CI/config).
- **Normal feature / bug fix:** `Engineer` implements → parallel `Reviewer` (read-only) + `QA Tester` verify → [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) → `Human Lead` merges.
- See [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md) for parallel handoff patterns.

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

## Pages

- [Why and Limitations](Why-and-Limitations)
- [Getting Started](Getting-Started)
- [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
- [Glossary](Glossary)
- [Agent Gallery](Agent-Gallery)
- [Optional Features](Optional-Features) ([ATDD](Feature-Acceptance-Driven-Development), [Self-Optimization](Feature-Self-Optimization))
- [Worked Example: NumberGuessingGame](Brownfield-Case-Studies) ([Appendix](Brownfield-Case-Study-Appendix))
- [Design Decisions](Design-Decisions) *(Maintainers)*

*Last verified against `main`: [`4aadba8`](https://github.com/FarligeFar/ai-dev-team/commit/4aadba8) (`2026-12-21`).*
