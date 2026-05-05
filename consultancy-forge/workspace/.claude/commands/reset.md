---
description: Reset a phase (or all phases) of the consultancy-forge pipeline. Asks for confirmation.
argument-hint: <phase|all>  (phase = crawl|requirements|design|architect|build|qa)
allowed-tools: AskUserQuestion, Bash, Read, Glob
model: haiku
---

# Reset

Argument: `$ARGUMENTS`

## Steps

1. Parse the phase from `$ARGUMENTS`. If absent or invalid, list valid options and stop.

2. Map phase → directory:
   - `crawl` → `.forge/01-crawl/`
   - `requirements` → `.forge/02-requirements/`
   - `design` → `.forge/03-design/`
   - `architect` → `.forge/04-architecture/`
   - `build` → `.forge/05-build/`
   - `qa` → `.forge/06-qa/`
   - `all` → entire `.forge/` directory

3. Use **AskUserQuestion** to confirm:
   - "Delete all files under <path>? This cannot be undone (use git to recover if needed)."
   - Options: "Yes, delete" / "No, cancel"

4. On confirmation, run `rm -rf <path>` via Bash. Report what was removed.

5. Remind the user that downstream phases also need re-running (e.g., resetting `requirements` invalidates `design`, `architect`, `build`, `qa` — they should reset those too or just reset `all`).

## Guardrails
- Never delete anything outside `.forge/`.
- Never delete without an explicit "Yes, delete" answer through AskUserQuestion.
- Never delete the actual generated monorepo (`apps/`, `services/`, etc.) — those live outside `.forge/` and are the user's working code.
