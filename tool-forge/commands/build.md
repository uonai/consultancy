---
description: Phase 5 — Implementer scaffolds the Aspire/JS+TS monorepo for the single tool from the approved architecture.
argument-hint: [--dry-run]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 5 / 6 — Build

## Preflight
- Confirm `.forge-tool/04-architecture/APPROVED` exists. If not, tell the user to run `/architect` first and stop.
- Check the project root for existing `apps/`, `services/`, `apphost/`, or `packages/` folders. If ANY exist, **stop** and ask the user via AskUserQuestion whether to:
  - "Build into a `forge-tool/` subdirectory instead"
  - "Overwrite the existing scaffold"
  - "Cancel"

  Do NOT overwrite without explicit consent.

## Steps

1. Tell the user the build is starting and roughly what to expect (~3–6 minutes for a fresh scaffold of one tool).
2. Delegate to the **implementer** subagent. Pass `$ARGUMENTS` through (the implementer respects `--dry-run` by writing files into `.forge-tool/05-build/preview/` instead of the project root).
3. Wait for it to finish.
4. Read `.forge-tool/05-build/build-log.md` and present a concise summary:
   - Top-level folders created
   - Total file count
   - Smoke-test result (install, build, dry-run migrate)
   - Any deviations the implementer flagged

5. Tell the user how to bring the app up locally:
   ```
   pnpm install
   pnpm db:migrate
   pnpm db:seed
   dotnet run --project apphost
   ```
   And that the next command is `/qa`.

## Guardrails
- The implementer must not modify anything outside the project root and `.forge-tool/05-build/`.
- If the smoke test fails, surface the exact error and do NOT create `.forge-tool/05-build/READY-FOR-QA`. Ask the user whether to send the failure back to the tech-architect or to attempt a fix in place.
