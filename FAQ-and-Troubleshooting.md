# FAQ and Troubleshooting

### Do I need all 4 roles for a typo?

No. Use **Pattern 1 (Solo Feature)** from [`docs/orchestration-guide.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/docs/orchestration-guide.md): run `Engineer` directly and mark Sections 2–3 of [`playbooks/pr-checklist.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/pr-checklist.md) as `N/A — low-risk solo change`. This fast path **excludes** auth, secrets, public APIs, DB schemas, and CI/config changes.

### Why are `features/` disabled by default?

Both modules—[`self-optimization`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/self-optimization/README.md) and [`acceptance-driven-dev`](https://github.com/FarligeFar/ai-dev-team/blob/main/features/acceptance-driven-dev/README.md)—add extra process, artifacts, or CI templates that small teams do not need on day one. Keeping them decoupled adds minimal context overhead when disabled (0 module tokens loaded unless enabled) and lets teams opt in deliberately.

### Why did links break after a core-only brownfield bootstrap?

The template's `AGENTS.md`, `playbooks/`, and `docs/` contain relative links pointing to `adapters/` and `features/`. If you copied only core files (`AGENTS.md`, `roles/`, `playbooks/`, `docs/`), unlink (leave as plain code paths) or remove the relative links to any uncopied optional folders, as noted in [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md).

### Why didn't `coverage` or CI test wrappers run in my bootstrap environment—and why avoid `;`?

If a CI wrapper tool (such as `coverage`) is not installed locally, keep the CI command as primary in `Project Context`, label it `(unverified in bootstrap env: <reason>)`, and optionally note a passing native/stdlib fallback. Reserve `N/A — <reason>` strictly for commands absent from the repo.

Avoid joining multi-step commands with `;` in CI or verification blocks—a trailing passing command can mask an earlier non-zero exit code. Keep commands separate or use `&&` where your shell supports it (PowerShell 5.1 does not).

### How do I avoid dirtying accidentally tracked cache or bytecode files?

Before running verification commands during bootstrap, check `git ls-files` for tracked generated/cache artifacts and disable cache/bytecode writes when possible (for example, `PYTHONDONTWRITEBYTECODE=1`). Compare `git status` against your pre-flight baseline afterwards.

### How do I update from upstream without losing `Project Context`?

Diff upstream `AGENTS.md`, `roles/`, `playbooks/`, and `docs/` against your local copy and merge structural updates manually. Never overwrite `Project Context`, `### Key Docs`, or local repo rules, then re-check relative Markdown links and `git diff` (see [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md)).

### What does `check-docs.yml` check?

[`.github/workflows/check-docs.yml`](https://github.com/FarligeFar/ai-dev-team/blob/main/.github/workflows/check-docs.yml) runs on pushes/PRs touching `**/*.md` (or the workflow itself). A Python check scans every Markdown file outside `.git` for:

- Unclosed fenced code blocks.
- Broken relative links and links escaping the repo root.
- Broken `#anchor` fragments targeting headings in `.md` files.
