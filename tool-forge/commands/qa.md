---
description: Phase 6 — QA boots the app, walks the flow, diffs against mocks, and files defects.
argument-hint: (no args)
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 6 / 6 — QA

## Preflight
- Confirm `.forge-tool/05-build/READY-FOR-QA` exists. If not, tell the user to run `/build` first and stop.

## Steps

1. Delegate to the **qa-engineer** subagent.
2. Wait for it to finish.
3. Read `.forge-tool/06-qa/qa-report.md` and present:
   - Boot result
   - Per-screen verdict table
   - Defect counts by severity (P0/P1/P2)
   - SHIP recommendation or list of follow-ups

## Final Gate
4. Use **AskUserQuestion**:
   - If QA recommended SHIP: "Mark as shipped? Optionally cut a tag and open a PR."
   - If QA flagged defects: "Route defects back?" with options for which agent to re-engage (tech-architect / implementer / ui-designer).

5. Handle the answer:
   - **SHIP**: write `.forge-tool/06-qa/SHIP` with date. Suggest a commit/tag to the user.
   - **Route defects**: for each P0/P1, dispatch the matching agent with the defect notes attached. After fixes, the user can re-run `/qa` to re-validate.

## Guardrails
- QA does not commit or push. Surface SHIP and tagging suggestions to the user; let them run git themselves.
- If the app fails to boot, file a P0 against the most likely owner (tech-architect for architectural error, implementer for build error) and stop.
