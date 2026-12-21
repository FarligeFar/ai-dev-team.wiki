# Getting Started

Self-contained guide to adopting **ai-dev-team** in a new (greenfield) or existing (brownfield) repository.

---

## Step 0: Get the Template

- **Greenfield (new repo):** Click [**Use this template**](https://github.com/FarligeFar/ai-dev-team/generate) on GitHub, clone your new repo, and jump to [Step 2: Fill `Project Context`](#step-2-fill-project-context).
- **Brownfield (existing repo):** Clone the template to a temporary directory (or download the ZIP from GitHub and unzip it):

**PowerShell 5.1:**
```powershell
git clone https://github.com/FarligeFar/ai-dev-team.git "$env:TEMP\ai-dev-team-template"
```

**bash:**
```bash
git clone https://github.com/FarligeFar/ai-dev-team.git /tmp/ai-dev-team-template
```

---

## Step 1: Copy Core Files (Brownfield Only)

Never overwrite an existing `README.md`, `LICENSE`, `AGENTS.md`, `CLAUDE.md`, `.agents/`, `.claude/`, `.cursor/`, or `.github/`. Always capture `git status` first, then copy only missing core items (`AGENTS.md`, `roles/`, `playbooks/`, `docs/`).

Notice the `Test-Path` / `[ -e ]` guards below: they prevent nesting (`roles\roles\`) when a target folder already exists.

**PowerShell 5.1** (run from your target repo root):
```powershell
git status --short
$src = "$env:TEMP\ai-dev-team-template"
if (-not (Test-Path "AGENTS.md")) { Copy-Item "$src\AGENTS.md" "AGENTS.md" } else { Write-Warning "AGENTS.md exists; merge manually." }
foreach ($dir in @("roles", "playbooks", "docs")) {
    if (-not (Test-Path $dir)) {
        Copy-Item -Recurse "$src\$dir" $dir
    } else {
        Write-Warning "$dir\ exists; copy only missing files manually (avoid nesting $dir\$dir)."
    }
}
```

**bash** (run from your target repo root):
```bash
git status --short
SRC=/tmp/ai-dev-team-template
if [ ! -e "AGENTS.md" ]; then cp "$SRC/AGENTS.md" "AGENTS.md"; else echo "WARN: AGENTS.md exists; merge manually."; fi
for dir in roles playbooks docs; do
    if [ ! -e "$dir" ]; then
        cp -r "$SRC/$dir" "$dir"
    else
        echo "WARN: $dir/ exists; copy only missing files manually."
    fi
done
```

Skip `CLAUDE.md` unless you use Claude Code. If `docs/` already exists, copy just `docs/orchestration-guide.md` and `docs/quota-tips.md` into it. Adapters (`adapters/`) and optional modules (`features/`) are opt-in—see [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks) and [Optional Features](Optional-Features).

---

## Step 2: Fill `Project Context`

In `AGENTS.md` (brownfield per [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) §2):
1. Remove the `> **Template Notice:** ...` callout.
2. Update the intro line (replace `"the ai-dev-team template repository"` with your project's description).
3. Replace the 5 `<...>` placeholders under **Project Context** (1 line each; keep lint and typecheck commands both if separate):

```markdown
## Project Context

- **Project Name:** `my-service`
- **Primary Stack:** `TypeScript / Node.js + Python / pytest`
- **Test Command:** `npm test` and `pytest`
- **Lint / Typecheck Command:** `npm run lint` and `npm run typecheck`
- **Build Command:** `npm run build`

### Key Docs
- `docs/architecture.md` — service boundaries and data flow
```

*(In [`playbooks/bootstrap.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/playbooks/bootstrap.md) §5, the "no leftover `<...>` placeholders" check refers to `Project Context`—not example template snippets inside `roles/*.md`.)*

---

## Unlink Uncopied Optional Folders

If you skipped copying `adapters/` or `features/` in a brownfield repo, turn relative links pointing to them into plain inline code paths so no dead local links remain (`playbooks/bootstrap.md` §4).

*Only run for folders you skipped; if you kept `adapters/` or `features/`, adjust `(?:adapters|features)` so you don't unlink valid local links.*

**PowerShell 5.1:**
```powershell
@'
import pathlib, re
for p in sorted(pathlib.Path(".").rglob("*.md")):
    if ".git" in p.parts:
        continue
    text = p.read_text(encoding="utf-8")
    new_text = re.sub(r"\[([^\]]+)\]\((?:\./|\.\./)+(?:adapters|features)/[^)]*\)", r"\1", text)
    if new_text != text:
        p.write_text(new_text, encoding="utf-8", newline="\n")
        print(f"Unlinked optional refs in {p}")
'@ | python -
```

**bash:**
```bash
python3 - <<'PY'
import pathlib, re
for p in sorted(pathlib.Path(".").rglob("*.md")):
    if ".git" in p.parts:
        continue
    text = p.read_text(encoding="utf-8")
    new_text = re.sub(r"\[([^\]]+)\]\((?:\./|\.\./)+(?:adapters|features)/[^)]*\)", r"\1", text)
    if new_text != text:
        p.write_text(new_text, encoding="utf-8", newline="\n")
        print(f"Unlinked optional refs in {p}")
PY
```

---

## Run a Local Link Check

To verify Markdown fences, relative links, and `#anchor` fragments locally, run the Python checker inside [`.github/workflows/check-docs.yml`](https://github.com/FarligeFar/ai-dev-team/blob/main/.github/workflows/check-docs.yml) (or copy that workflow file into `.github/workflows/` for CI).

**PowerShell 5.1** (extracts and runs the checker from your cloned template):
```powershell
$wf = Get-Content "$env:TEMP\ai-dev-team-template\.github\workflows\check-docs.yml"
$start = ($wf | Select-String "python3 - <<'PY'").LineNumber
$end = ($wf | Select-String "^\s+PY$").LineNumber
$wf[$start..($end-2)] | ForEach-Object { $_ -replace '^ {10}', '' } | python -
```

**bash:**
```bash
sed -n "/python3 - <<'PY'/,/^[[:space:]]*PY$/p" /tmp/ai-dev-team-template/.github/workflows/check-docs.yml | sed '1d;$d;s/^          //' | python3 -
```

Expected output: `Checked N Markdown files, ... relative links, ... anchors.` followed by `OK: 0 errors.`

---

## Shell Syntax Notes (PowerShell 5.1)

- **Environment variables:** Use `$env:PYTHONDONTWRITEBYTECODE=1` before running a command (instead of POSIX `PYTHONDONTWRITEBYTECODE=1 cmd`).
- **Chaining commands:** PowerShell 5.1 does not support `&&`. Run commands separately and check `$LASTEXITCODE`:
  ```powershell
  npm test
  if ($LASTEXITCODE -eq 0) { npm run build }
  ```
- Avoid joining multi-step CI commands with `;` — see [Tool Compatibility and Quirks](Tool-Compatibility-and-Quirks#1-multi-step-ci-run-commands-and--masking).

---

## First Demo Prompt & Cleanup

- Open [`examples/demo-prompts.md`](https://github.com/FarligeFar/ai-dev-team/blob/main/examples/demo-prompts.md) on GitHub (`examples/` is not copied during brownfield bootstrap).
- Paste prompt #1 (*read-only diff review*) to expect a `Reviewer` verdict (`APPROVE` / `APPROVE WITH NOTES` / `CHANGES REQUESTED`) with `file:line` findings and no file edits.
- When done copying, remove the temporary template clone:
  - **PowerShell 5.1:** `Remove-Item -Recurse -Force "$env:TEMP\ai-dev-team-template"`
  - **bash:** `rm -rf /tmp/ai-dev-team-template`
