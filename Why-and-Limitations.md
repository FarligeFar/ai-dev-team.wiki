# Why and Limitations

## What Problem It Solves

Solo developers and small teams using AI coding agents often hit the same friction: every session re-explains repo conventions, the same agent writes both code and tests, and there is no lightweight, tool-agnostic way to review diffs or enforce guardrails without adopting a heavy framework.

**One-sentence value:** `ai-dev-team` gives you a plain-Markdown, tool-agnostic collaboration contract (`AGENTS.md`), four role prompts, and two reusable checklists you can copy into any repo in under 10 minutes.

---

## Who It Is For

- Developers and small teams who want structured peer roles (`Architect`, `Engineer`, `Reviewer`, `QA Tester`) across editors or CLIs without SDKs or vendor lock-in.
- Existing repositories that want to add guardrails incrementally without overwriting `README.md`, `LICENSE`, or CI workflows.
- Teams that want optional, opt-in workflows like black-box [Acceptance-Driven Development](Feature-Acceptance-Driven-Development) only where risk justifies them.

## Who It Is Not For

- Teams looking for fully autonomous, unattended agent execution with no human review or sign-off.
- Organizations that require hard OS-level or sandboxed role isolation out of the box from Markdown files alone.
- Throwaway one-off scripts where a single prompt in chat is faster than maintaining repo rules.

---

## Honest Limitations

- **Prompt-level enforcement, not hard locks.** Rules like *read-only `Reviewer`*, *no secrets*, and *no destructive git commands* are Markdown conventions. For hard enforcement, pair this repo with host-runner tool permissions (e.g., Claude Code `tools` allowlists), `.gitignore`, secret scanning, and Git branch protections (see [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md#shared-guardrails)).
- **Google Antigravity direct spawns are read-only.** `.agents/agents/*.md` has no documented write/exec frontmatter key in `agy-customizations`, so direct invocations spawn read-only. Write-capable roles require runtime `define_subagent` wiring where `EnableWriteTools: true` bundles file writes and shell execution together (see [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks)).
- **Evidence base is a single small demo repo.** The worked example in this wiki ([Worked Example: NumberGuessingGame](Brownfield-Case-Studies)) is a small, single-author Python CLI repository across three releases completed on `2026-12-21`.
- **Untested stacks and hosts.** The adapters for Cursor, GitHub Copilot, and Codex/Zed are thin documented bridges; native `AGENTS.md` loading and multi-role adherence across every host mode have not been exhaustively verified in CI or multi-team repos.
- **Human in the loop is required.** The Human Lead approves specs/locks, resolves disagreements, reviews waivers in `playbooks/pr-checklist.md`, and makes the final merge decision.
