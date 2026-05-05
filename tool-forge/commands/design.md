---
description: Phase 3 — Build the design system from the client brand (and inspiration if present), produce mocks for every screen. Design-lead signoff gate.
argument-hint: [--revise]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 3 / 6 — Design

## Preflight
- Confirm `.forge-tool/02-requirements/APPROVED` exists. If not, tell the user to run `/requirements` first and stop.

## Steps

1. If `.forge-tool/03-design/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, tell the user design is already approved and stop.

2. **Design system pass** (if `tokens.json` does not yet exist):
   - Delegate to **design-system-architect**. Wait.
   - Surface the `system-mock.html` location to the user so they can preview the system in a browser.

3. **UX pass**:
   - Delegate to **ux-designer**. Wait.

4. **UI pass**:
   - Delegate to **ui-designer**. Wait.

5. **Design-lead review**:
   - Delegate to **design-lead**. Wait.
   - Read `design-lead-review.md`.

## Approval Gate
6. Summarize the design-lead's verdict to the user. Use **AskUserQuestion**:
   - **Question**: "How would you like to proceed?"
   - **Header**: "Design Gate"
   - **Options** (assemble dynamically based on the lead's verdict):
     - If APPROVED: "Approve and proceed to architecture", "Revise specific screen", "Restart design"
     - If CHANGES_REQUESTED: "Apply lead's changes and re-review", "Override and approve anyway", "Restart design"

7. Handle the answer:
   - **Approve / Override**: write `.forge-tool/03-design/APPROVED`. Tell the user the next command is `/architect`.
   - **Revise specific screen**: ask which screen, then re-dispatch the ui-designer for that screen, re-run design-lead, re-gate.
   - **Apply lead's changes**: re-dispatch ui-designer with the lead's notes attached, re-run design-lead, re-gate.
   - **Restart**: clear `.forge-tool/03-design/` and rerun from step 2.

## Guardrails
- The design-lead's review is advisory — the user can override it — but their notes are preserved in `design-lead-review.md` regardless.
