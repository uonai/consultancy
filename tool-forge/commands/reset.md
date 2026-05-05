---
description: Reset a phase (or all phases) of the tool-forge pipeline. Asks for confirmation.
argument-hint: <phase|all>  (phase = init|crawl|requirements|design|architect|build|qa)
allowed-tools: AskUserQuestion, Bash, Read, Glob
model: haiku
---

# Reset

Argument: `$ARGUMENTS`

## Steps

1. Parse the phase from `$ARGUMENTS`. If absent or invalid, list valid options and stop.

2. Map phase → directory:
   - `init` → `.forge-tool/inputs.json` (single file)
   - `crawl` → `.forge-tool/01-crawl/`
   - `requirements` → `.forge-tool/02-requirements/`
   - `design` → `.forge-tool/03-design/`
   - `architect` → `.forge-tool/04-architecture/`
   - `build` → `.forge-tool/05-build/`
   - `qa` → `.forge-tool/06-qa/`
   - `all` → entire `.forge-tool/` directory

3. Use **AskUserQuestion** to confirm:
   - "Delete <path>? This cannot be undone (use git to recover if needed)."
   - Options: "Yes, delete" / "No, cancel"

4. On confirmation, delete via Bash. Report what was removed.

5. Remind the user that downstream phases also need re-running. Resetting `requirements` invalidates `design`, `architect`, `build`, `qa`.

## Guardrails
- Never delete anything outside `.forge-tool/`.
- Never delete without an explicit "Yes, delete" answer through AskUserQuestion.
- Never delete the actual generated monorepo (`apps/`, `services/`, etc.) — those are the user's working code.
