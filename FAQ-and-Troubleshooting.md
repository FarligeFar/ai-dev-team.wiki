# FAQ and Troubleshooting

### Do I need all 4 roles for a typo?

No. Use the **low-risk solo fast path** in [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) (excludes auth, secrets, public APIs, DB schemas, and CI/config changes) and Pattern 1 in [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md).

### Why are `features/` disabled by default?

[`acceptance-driven-dev`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/README.md) and [`self-optimization`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/README.md) add process, artifacts, or CI templates that small teams may not need on day one. Keeping them decoupled lets teams opt in deliberately (see [Optional Features](Optional-Features)).

### Why did links break after a core-only brownfield bootstrap?

The template's `AGENTS.md`, `playbooks/`, and `docs/` link to optional `adapters/` and `features/` folders. If you skipped copying them, unlink or remove those relative links — see the snippet in [Getting Started](Getting-Started#unlink-uncopied-optional-folders) and [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) §4.

### Why didn't a CI test wrapper run locally—and why avoid `;`?

If a wrapper tool (such as `coverage`) is missing locally, keep the CI command as primary in `Project Context` and mark it env-blocked per [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) §2 and §5. Do not join multi-step CI `run:` commands with `;` — it can mask an earlier failure (see [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks#1-multi-step-ci-run-commands-and--masking)).

### What if an agent ignores `AGENTS.md`?

1. Confirm `AGENTS.md` sits at the repository root and has no leftover `<...>` placeholders in `Project Context`.
2. Verify the tool actually loads `AGENTS.md` or has its adapter installed (see [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks)).
3. For Cursor, Copilot, or Codex/Zed, start the prompt by explicitly pointing to `AGENTS.md` and `roles/<role>.md`.

### What if a subagent returns `UNVERIFIED`?

Usually the subagent was spawned without shell/write access (for example, direct `.agents/agents/*.md` spawns in Google Antigravity, or Claude Code `reviewer`, which omits `Bash`). Either wire write/exec tools via `define_subagent` (see [Agent Gallery](Agent-Gallery#antigravity-define_subagent-flag-matrix)) or pass `git diff <base>...HEAD` and `git status` output directly in the parent prompt.

### What if context gets too big?

Keep `AGENTS.md` lean: 1 line per `Project Context` field and a short `### Key Docs` bullet list (~5–8 links max) instead of pasting prose or directory trees. Load `roles/*.md` and `playbooks/*.md` on demand per task rather than stuffing everything into one rule file.

### How do I upgrade from upstream?

Diff upstream `AGENTS.md`, `roles/`, `playbooks/`, and `docs/` against your local copy and merge structural updates manually — never overwrite `Project Context`, `### Key Docs`, or local rules. Re-run the link check and inspect `git diff` (see [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) §7).

### How do I uninstall `ai-dev-team`?

Delete the files you added (`AGENTS.md`, `roles/`, `playbooks/`, `docs/orchestration-guide.md`, `docs/quota-tips.md`, plus any optional `CLAUDE.md`, `.agents/`, `.claude/`, `.cursor/`, `.github/copilot-instructions.md`, `features/`, or ATDD workflow/`CODEOWNERS` entries). If you merged rules into an existing `AGENTS.md` or `CLAUDE.md`, remove only the added sections via `git diff`.

### How do I avoid dirtying tracked cache or bytecode files?

Check `git ls-files` before running verification commands and disable bytecode/cache writes where supported (e.g., `$env:PYTHONDONTWRITEBYTECODE=1` in PowerShell or `PYTHONDONTWRITEBYTECODE=1` in bash). Compare `git status` against your baseline afterwards.

### What does `check-docs.yml` check?

[`.github/workflows/check-docs.yml`](https://github.com/FarligeFar/ai-dev-team/blob/main/.github/workflows/check-docs.yml) runs on `push` and `pull_request` touching `**/*.md` (or the workflow itself), plus manual **`workflow_dispatch`**. It checks every `.md` file outside `.git` for:

- Unclosed fenced code blocks (`` ``` `` / `~~~`).
- Broken relative links and links escaping the repo root (fenced code blocks and inline code spans are skipped).
- Broken `#anchor` fragments targeting headings in **`.md` files only** (anchors on non-`.md` targets are not checked).
