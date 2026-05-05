---
description: Phase 6 — QA validates each accelerator end-to-end (CLI invocations, library imports, generator runs, web tool boots, template clones), checks docs match interfaces, runs suite-wide consistency audits.
argument-hint: [--package=<slug>]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 6 / 6 — QA

## Preflight
- Confirm `.forge-tech/05-build/READY-FOR-QA` exists. If not, stop.

## Steps

1. Delegate to the **qa-engineer** subagent. If `$ARGUMENTS` includes `--package=<slug>`, scope QA to that package only.
2. Wait.
3. Read `.forge-tech/06-qa/qa-report.md` and present:
   - Workspace check results (install, build, typecheck, test, no-circular)
   - Per-accelerator verdict table
   - Suite-wide consistency results (flag conventions, distribution, ESM/CJS support)
   - Defect counts by severity (P0/P1/P2)
   - SHIP recommendation or list of follow-ups

## Final Gate
4. Use **AskUserQuestion**:
   - If QA recommends SHIP: "Mark the suite as ready to publish? Optionally cut a Changesets release."
   - If QA flagged defects: "Route defects back?" with options for which agent to re-engage.

5. Handle:
   - **SHIP**: write `.forge-tech/06-qa/SHIP` with date. Suggest `pnpm changeset` and a tag to the user.
   - **Route defects**: dispatch the matching agent with notes attached. After fixes, re-run `/qa`.

## Guardrails
- QA does not commit, push, or publish. Surface SHIP and Changesets/tag suggestions; let the user run them.
- If suite-wide checks fail (typecheck, lint, build, test) on any package, file P0 against the responsible agent and stop.
