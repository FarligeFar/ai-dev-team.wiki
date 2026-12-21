# Getting Started

This guide summarizes how to adopt `ai-dev-team` without copying the full checklist here. For exact steps, follow the canonical files on `main`.

---

## Greenfield vs. Brownfield

| Aspect | Greenfield (New Repo) | Brownfield (Existing Repo) |
| :--- | :--- | :--- |
| **Starting point** | Click **Use this template** on [`FarligeFar/ai-dev-team`](https://github.com/FarligeFar/ai-dev-team) | Follow [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) |
| **Baseline check** | Not required | Capture `git status` and check existing AI/CI configs first |
| **Core files** | Already present (`AGENTS.md`, `roles/`, `playbooks/`, `docs/`) | Copy only missing `AGENTS.md`, `roles/`, `playbooks/`, and `docs/` |
| **`README.md` / `LICENSE`** | Replace template prose with your project's details | **Never overwrite** existing `README.md` or `LICENSE` |
| **Existing `AGENTS.md` / configs** | Edit `Project Context` directly | Merge manually; never blind-overwrite `.agents/`, `.claude/`, `.cursor/`, or `.github/` |
| **Verification** | Configure & run test, lint/typecheck, and build commands | Discover commands from manifests/CI only; run locally if non-destructive |

---

## What to Copy vs. Skip

- **Always include (core):**
  - [`AGENTS.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/AGENTS.md)
  - [`roles/`](https://github.com/FarligeFar/ai-dev-team/tree/main/roles) (`architect.md`, `engineer.md`, `reviewer.md`, `qa-tester.md`)
  - [`playbooks/`](https://github.com/FarligeFar/ai-dev-team/tree/main/playbooks) (`bootstrap.md`, `pr-checklist.md`)
  - [`docs/`](https://github.com/FarligeFar/ai-dev-team/tree/main/docs) (`orchestration-guide.md`, `quota-tips.md`)
- **Skip unless you use them:**
  - [`CLAUDE.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/CLAUDE.md) — 1-line `@AGENTS.md` bridge for Claude Code only.
  - [`adapters/`](https://github.com/FarligeFar/ai-dev-team/tree/main/adapters) — Copy only the adapter(s) for editors/runners your team actively uses (see [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks)).
  - [`features/`](https://github.com/FarligeFar/ai-dev-team/tree/main/features) — Optional, disabled-by-default modules (`self-optimization`, `acceptance-driven-dev`). Leave off unless explicitly requested.

If you skip `adapters/` or `features/` in a brownfield repo, unlink or remove relative links to them in your copied Markdown files so no dead local links remain.

---

## First 10 Minutes

1. **Fill `Project Context` (2 min):** Remove the `Template Notice` callout in `AGENTS.md`, update its intro line, and fill the 5 placeholders (name, stack, test, lint/typecheck, build). Keep each field to 1 line—add a short `### Key Docs` list (~5–8 links) instead of pasting prose.
2. **Verify your commands (3 min):** Confirm every populated command runs cleanly (or mark `unverified in bootstrap env` / `pre-existing failure on base` as documented in [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md)).
3. **Optional adapter (2 min):** Enable only the tool bridge you need; confirm `AGENTS.md`, `roles/`, `playbooks/`, and `docs/` exist at the repo root first.
4. **Run a demo task (3 min):** Paste prompt #1 (*read-only diff review*) or prompt #3 (*collaborative build loop*) from [`examples/demo-prompts.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/examples/demo-prompts.md).
5. **Pre-merge check:** Use [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) when you have a real diff to review.
