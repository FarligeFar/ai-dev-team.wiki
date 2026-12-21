# Tool Compatibility and Quirks

`AGENTS.md` is the single source of truth. Tool-specific files under [`adapters/`](https://github.com/FarligeFar/ai-dev-team/tree/main/adapters) are thin, optional bridges pointing back to `AGENTS.md`, `roles/`, and `playbooks/`.

---

## Compatibility Matrix

| Tool | Native `AGENTS.md` Support | Optional Adapter | Enforcement Style | Last Verified |
| :--- | :--- | :--- | :--- | :--- |
| **Google Antigravity** | Not verified beyond adapter docs | [`adapters/antigravity/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/antigravity/README.md) (`.agents/`) | Prompt-level; direct `.agents/agents/*.md` spawns read-only (see quirk below) | `2026-12-21` (adapter docs & `NumberGuessingGame`) |
| **Claude Code** | Via root [`CLAUDE.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/CLAUDE.md) (`@AGENTS.md`) | [`adapters/claude-code/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/claude-code/README.md) (`.claude/agents/`) | Hard `tools` allowlist (`reviewer`: `Read, Grep, Glob`; `architect`: no `Bash`) | `2026-12-21` (docs review only — not runtime-verified) |
| **Cursor** | Not verified | [`adapters/cursor/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/cursor/README.md) (`.cursor/rules/agents.mdc`) | Prompt-level (`alwaysApply: true` bridge) | `2026-12-21` (docs review only — not runtime-verified) |
| **GitHub Copilot** | Reads `AGENTS.md` in some modes (adapter note; not independently verified) | [`adapters/copilot/README.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/adapters/copilot/README.md) (`.github/copilot-instructions.md`) | Prompt-level (best-effort when Copilot does not open bare file paths) | `2026-12-21` (docs review only — not runtime-verified) |
| **OpenAI Codex / Zed / others** | Not verified | None shipped | Prompt-level / host runner permissions | Not verified |

---

## Per-Tool Quickstarts

### Google Antigravity
- **Files to copy:** Contents of `adapters/antigravity/.agents/` → `.agents/` at repo root (merge manually if `.agents/` exists).
- **Requires:** `AGENTS.md`, `roles/`, `playbooks/`, and `docs/` at repo root.
- **How to invoke a role:** Direct `.agents/agents/*.md` spawns are **read-only**; register roles at runtime with `define_subagent` using the [flag matrix in Agent Gallery](Agent-Gallery#antigravity-define_subagent-flag-matrix).
- **Built-in slash workflows:** `/teamwork`, `/swarm`, `/boost`, `/run-workflow` (listed in [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md#optional-runner-mapping-google-antigravity)).
- **How to verify it loaded:** Run a read-only check or ask the agent to summarize the roles in `AGENTS.md`; inspect `git status` after write-capable runs.

### Claude Code
- **Files to copy:** Root `CLAUDE.md` (`@AGENTS.md`, merge if existing) plus the four `.md` files from `adapters/claude-code/.claude/agents/` → `.claude/agents/`.
- **Requires:** `AGENTS.md`, `roles/`, and `playbooks/` at repo root.
- **How to invoke a role:** Select/invoke the project subagent (`architect`, `engineer`, `reviewer`, `qa-tester`); pass `git diff <base>...HEAD` and `git status` to `reviewer` since it omits `Bash`.
- **Enforcement note:** `tools` allowlists are hard limits (`reviewer` has no `Edit`, `Write`, `Bash`; `architect` has no `Bash`). Keeping `qa-tester` off production code and `architect` on docs/specs remains prompt-enforced.
- **How to verify it loaded:** Reload or restart the Claude Code session if newly copied subagents do not appear immediately.

### Cursor
- **Files to copy:** `adapters/cursor/.cursor/rules/agents.mdc` → `.cursor/rules/agents.mdc` (guard with `Test-Path` / `[ -e ]`; merge if existing).
- **Requires:** `AGENTS.md`, `roles/`, and `playbooks/` at repo root.
- **How to invoke a role:** Ask Cursor to adopt `roles/architect.md`, `roles/engineer.md`, `roles/reviewer.md`, or `roles/qa-tester.md` (and follow `playbooks/pr-checklist.md` for pre-merge checks).
- **Native `AGENTS.md` behavior:** Not verified; the `alwaysApply: true` rule bridges to it.
- **How to verify it loaded:** Ask Cursor *"Which roles exist in this repo?"*

### GitHub Copilot
- **Files to copy:** `adapters/copilot/.github/copilot-instructions.md` → `.github/copilot-instructions.md` (guard with `Test-Path` / `[ -e ]`; merge if existing).
- **Requires:** `AGENTS.md`, `roles/`, and `playbooks/` at repo root.
- **How to invoke a role:** Ask Copilot to consult `roles/architect.md`, `roles/engineer.md`, `roles/reviewer.md`, or `roles/qa-tester.md` (and follow `playbooks/pr-checklist.md` for PR readiness).
- **Native `AGENTS.md` behavior:** Adapter notes Copilot reads `AGENTS.md` in some modes; not independently verified.
- **How to verify it loaded:** Ask Copilot *"Which roles exist in this repo?"*

### OpenAI Codex / Zed / others
- **Files to copy:** Core files only (`AGENTS.md`, `roles/`, `playbooks/`, `docs/`). No adapter folder is shipped.
- **Requires:** Manual or native tool reading of `AGENTS.md` — not verified in this repo.
- **How to invoke a role:** Reference `AGENTS.md` and the relevant `roles/<role>.md` file directly in chat.
- **Enforcement note:** Prompt-level only unless backed by host-runner permissions.
- **How to verify it loaded:** Ask the tool *"Which roles exist in this repo?"* and confirm it names the four roles from `AGENTS.md`.

---

## Key Quirks & Guardrails

### 1. Multi-Step CI `run:` Commands and `;` Masking
In multi-step CI `run:` blocks (and shell verification scripts), joining commands with `;` can **mask a non-zero exit code** from an earlier command if the final command succeeds. Keep commands on separate lines/steps, or chain with `&&` where your shell supports it (Windows PowerShell 5.1 does not support `&&` — see [Getting Started](Getting-Started#shell-syntax-notes-powershell-51)).

### 2. Google Antigravity Direct-Spawn Read-Only Default
Because `.agents/agents/*.md` has no documented write/exec frontmatter key in `agy-customizations`, direct spawns are read-only. Use `define_subagent` with the [flag matrix in Agent Gallery](Agent-Gallery#antigravity-define_subagent-flag-matrix), and re-check if a future Antigravity release adds frontmatter keys.

### 3. Defense-in-Depth Enforcement
Markdown role limits (`read-only`, `no secrets`, `no destructive git`) are **prompt-level conventions**, not hard security locks. Per the Defense-in-Depth Note in [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md#shared-guardrails), pair this repo with:
- Host-runner tool permissions
- `.gitignore`
- Secret scanning
- Git branch protections

*(For optional hard locking of acceptance tests with `CODEOWNERS`, see [ATDD](Feature-Acceptance-Driven-Development) and the adapter READMEs.)*
