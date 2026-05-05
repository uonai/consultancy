---
description: Phase 3 — Build the design system from the brand and produce per-tool mocks. Design-lead signoff gate.
argument-hint: [--revise=<tool-slug>]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 3 / 6 — Design System & Mocks

## Preflight
- Confirm `.forge/02-requirements/APPROVED` exists. If not, stop and tell the user to run `/requirements` first.

## Steps

1. If `.forge/03-design/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, tell the user design is already approved and stop.

2. **Design system pass** (if `tokens.json` does not yet exist):
   - Delegate to **design-system-architect**. Wait.
   - Show the user the `system-mock.html` location so they can preview the system in a browser.

3. **UX pass** (parallel-safe — runs once for all tools):
   - Delegate to **ux-designer**. Wait.

4. **UI pass** (one specialist per tool, run in parallel):
   - Read the approved tool list from `.forge/02-requirements/APPROVED`.
   - For each tool, dispatch a **ui-designer** subagent with the tool slug as input. Run all dispatches in a SINGLE message with multiple Task tool calls so they execute concurrently.
   - Wait for all to return.

5. **Design-lead review**:
   - Delegate to **design-lead**. Wait.
   - Read `design-lead-review.md`.

## Approval Gate
6. Summarize the design-lead's per-tool verdicts to the user. Then use **AskUserQuestion**:
   - **Question**: "The design lead has reviewed the mocks. How would you like to proceed?"
   - **Header**: "Design Gate"
   - **Options** (assemble dynamically based on the lead's verdict):
     - If lead APPROVED all: "Approve and proceed to architecture", "Revise specific tool", "Restart design"
     - If lead requested changes: "Apply lead's changes and re-review", "Override lead and approve anyway", "Restart design"

7. Handle the answer:
   - **Approve / Override**: write `.forge/03-design/APPROVED`. Then **dispatch the `preview-packager` subagent** to bundle the approved mocks + design system + business docs into a self-contained drag-and-drop static site at `.forge/03-design/preview/`. After it returns, surface the path to the user and remind them they can drag the `preview/` folder onto Netlify Drop, Vercel, or Azure Static Web Apps to get a shareable URL for customer/leadership review. Tell the user the next command is `/architect`.
   - **Revise specific tool**: ask which tool, then re-dispatch a single ui-designer for that tool, re-run design-lead, re-gate.
   - **Apply lead's changes**: re-dispatch ui-designers for the tools the lead flagged, re-run design-lead, re-gate.
   - **Restart**: clear `.forge/03-design/` and rerun from step 2.

## Guardrails
- Run UI designers in parallel only when they target different tools. Never dispatch two for the same tool.
- The design-lead's review is advisory — the user can override it — but their notes are preserved in `design-lead-review.md` regardless.
