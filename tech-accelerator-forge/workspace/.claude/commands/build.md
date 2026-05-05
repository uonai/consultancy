---
description: Phase 5 — Implementer scaffolds the multi-package accelerator monorepo from the approved architecture (one package per accelerator, plus _shared, plus dual-track CI/CD).
argument-hint: [--dry-run]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 5 / 6 — Build

## Preflight
- Confirm `.forge-tech/04-architecture/APPROVED` exists. If not, stop.
- Check the project root for existing `packages/`, `apps/`, or `services/` folders. If any exist, **stop** and ask via AskUserQuestion whether to:
  - "Build into a `forge-tech/` subdirectory instead"
  - "Overwrite the existing scaffold"
  - "Cancel"

  Do NOT overwrite without explicit consent.

## Steps

1. Tell the user the build is starting (~5–10 minutes for a fresh suite scaffold depending on accelerator count).
2. Delegate to the **implementer** subagent. Pass `$ARGUMENTS` through (the implementer respects `--dry-run` by writing into `.forge-tech/05-build/preview/`).
3. Wait.
4. Read `.forge-tech/05-build/build-log.md` and present:
   - Top-level monorepo layout
   - Per-package summary (slug, type, files generated)
   - Smoke-test result (install + build + typecheck + test across all packages)
   - Any deviations the implementer flagged

5. Tell the user how to bring it up locally:
   ```
   pnpm install
   pnpm -r build
   pnpm -r test
   ```
   And that the next command is `/qa`.

## Guardrails
- The implementer must not modify anything outside the monorepo root and `.forge-tech/05-build/`.
- If the smoke test fails, surface the exact error and do NOT create `READY-FOR-QA`. Ask whether to send the failure back to the responsible specialist.
