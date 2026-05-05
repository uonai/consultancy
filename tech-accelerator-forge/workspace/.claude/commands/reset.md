---
description: Reset a phase (or all phases) of the tech-accelerator-forge pipeline. Asks for confirmation.
argument-hint: <phase|all>  (phase = crawl|requirements|design|architect|build|qa)
allowed-tools: AskUserQuestion, Bash, Read, Glob
model: haiku
---

# Reset

Argument: `$ARGUMENTS`

## Steps

1. Parse the phase from `$ARGUMENTS`. If absent or invalid, list valid options and stop.

2. Map phase → directory:
   - `crawl` → `.forge-tech/01-crawl/`
   - `requirements` → `.forge-tech/02-requirements/`
   - `design` → `.forge-tech/03-design/`
   - `architect` → `.forge-tech/04-architecture/`
   - `build` → `.forge-tech/05-build/`
   - `qa` → `.forge-tech/06-qa/`
   - `all` → entire `.forge-tech/` directory

3. Use **AskUserQuestion** to confirm:
   - "Delete all files under <path>? This cannot be undone (use git to recover if needed)."
   - Options: "Yes, delete" / "No, cancel"

4. On confirmation, delete via Bash. Report what was removed.

5. Remind the user that downstream phases also need re-running.

## Guardrails
- Never delete anything outside `.forge-tech/`.
- Never delete without an explicit "Yes, delete" answer through AskUserQuestion.
- Never delete the actual generated monorepo (`packages/`, etc.) — those are the user's working code.
