# Tool Compatibility and Quirks

`AGENTS.md` is the single source of truth. Tool-specific files are thin, optional bridges pointing back to `AGENTS.md`, `roles/`, and `playbooks/`.

---

## Compatibility Matrix

| Tool | Native Support | Optional Adapter | Enforcement Style |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | Reads `AGENTS.md` natively | [`adapters/antigravity/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/README.md) (`.agents/`) | Prompt-level; direct `.agents/agents/*.md` spawns read-only (see quirk below) |
| **Claude Code** | Root [`CLAUDE.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/CLAUDE.md) imports `@AGENTS.md` | [`adapters/claude-code/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/claude-code/README.md) (`.claude/agents/`) | Hard `tools` allowlist (`reviewer` omits `Edit`, `Write`, `Bash`; `architect` omits `Bash`) |
| **Cursor** | Manual / chat reference | [`adapters/cursor/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/cursor/README.md) (`.cursor/rules/agents.mdc`) | Prompt-level (`alwaysApply: true` bridge) |
| **GitHub Copilot** | Reads `AGENTS.md` in some modes | [`adapters/copilot/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/copilot/README.md) (`.github/copilot-instructions.md`) | Prompt-level (best-effort when Copilot skips bare file paths) |
| **OpenAI Codex / Zed / others** | Reads `AGENTS.md` natively | None needed | Prompt-level / host runner permissions |

---

## Real-World Quirks to Know

### 1. Google Antigravity: Direct Subagents Spawn Read-Only

Because Antigravity's `.agents/agents/*.md` format has no documented write/exec frontmatter key in `agy-customizations`, invoking those files directly spawns them **read-only**.

- **Workaround:** Register subagents at runtime via `define_subagent` as documented in [`team-protocol.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/.agents/rules/team-protocol.md) and [`adapters/antigravity/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/README.md) (`EnableWriteTools: false` for `reviewer`, `true` for `engineer`/`qa-tester`, and `true` for `architect` only when persisting specs/ADRs).
- **Trade-off:** `EnableWriteTools: true` is a **coarse boolean** that bundles file writes and shell execution together. Always check `git diff` and `git status` after `qa-tester` or doc-writing `architect` runs.
- Host slash commands (`/teamwork`, `/swarm`, `/boost`, `/run-workflow`) are built-in Antigravity workflows—not bundled files. See [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md#optional-runner-mapping-google-antigravity).

### 2. Windows PowerShell Pitfalls

- **`Copy-Item -Recurse` / `cp -r` nesting:** Copying into an already-existing target directory can nest folders inside it or overwrite files unexpectedly. Always guard copies with `Test-Path` and merge manually—see [`README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/README.md#how-tools-connect-to-agentsmd).
- **No `&&` in PowerShell 5.1:** Windows PowerShell 5.1 does not support `&&` command chaining or POSIX inline env syntax like `FOO=bar cmd`. Keep commands separate when recording cross-platform `Project Context` lines.

### 3. Prompt-Level Guardrails vs. Real Enforcement

Markdown role limits (`read-only`, `no secrets`, `no destructive git`) are **prompt-level conventions**, not hard security locks. For technical enforcement, pair `ai-dev-team` with:

- Host-runner tool permissions (e.g., Claude Code `tools` allowlists or Antigravity `EnableWriteTools: false`).
- `.gitignore` and secret scanning.
- Git branch protections, CI checks, and `CODEOWNERS` (see the Defense-in-Depth Note in [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md)).
