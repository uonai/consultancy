---
description: Phase 6 — QA agent boots the app, walks every flow, diffs against mocks, and files defects.
argument-hint: [--tool=<slug>]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 6 / 6 — QA

## Preflight
- Confirm `.forge/05-build/READY-FOR-QA` exists. If not, stop and tell the user to run `/build` first.

## Steps

1. Delegate to the **qa-engineer** subagent. If `$ARGUMENTS` includes `--tool=<slug>`, scope QA to that tool only.
2. Wait for it to finish.
3. Read `.forge/06-qa/qa-report.md` and present:
   - Boot result
   - Per-tool verdict table
   - Defect counts by severity (P0/P1/P2)
   - SHIP recommendation or list of follow-ups

## Final Gate
4. Use **AskUserQuestion**:
   - If QA recommended SHIP: "Mark as shipped? Optionally cut a tag and open a PR."
   - If QA flagged defects: "Route defects back to specialists?" with options for which agents to re-engage.

5. Handle the answer:
   - **SHIP**: write `.forge/06-qa/SHIP` with date. Suggest a commit/tag to the user.
   - **Route defects**: for each P0/P1, dispatch the matching specialist (api-engineer, frontend-engineer, etc.) with the defect notes attached. After fixes, the user can re-run `/qa` to re-validate.

## Guardrails
- QA does not commit or push anything. Surface SHIP and tagging suggestions to the user; let them run git themselves.
- If the app fails to boot, file a P0 against the most likely owner (devops-engineer for tooling, api-engineer for API crash, frontend-engineer for SPA build, data-modeler for migration error) and stop.
