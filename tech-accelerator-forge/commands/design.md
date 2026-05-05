---
description: Phase 3 — Interface designer produces a surface design per accelerator (CLI command structure / library API / generator I/O / web mocks / template layout). Design-lead signoff gate.
argument-hint: [--revise=<slug>]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 3 / 6 — Interface Design

## Preflight
- Confirm `.forge-tech/02-requirements/APPROVED` exists. If not, stop and tell the user to run `/requirements` first.

## Steps

1. If `.forge-tech/03-design/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, tell the user design is already approved and stop.
2. Delegate to the **interface-designer** subagent. It produces a per-accelerator interface spec under `.forge-tech/03-design/<slug>/interface.md` for each approved accelerator. Wait.
3. Delegate to the **design-lead** subagent. Wait.
4. Read `design-lead-review.md`.

## Approval Gate
5. Summarize the design-lead's per-accelerator verdicts. Use **AskUserQuestion**:
   - **Question**: "How would you like to proceed?"
   - **Header**: "Design Gate"
   - **Options** (assemble dynamically based on the lead's verdict):
     - If APPROVED across the suite: "Approve and proceed to architecture", "Revise specific accelerator", "Restart design"
     - If CHANGES_REQUESTED: "Apply lead's changes and re-review", "Override and approve anyway", "Restart design"

6. Handle:
   - **Approve / Override**: write `.forge-tech/03-design/APPROVED`. Then **dispatch the `preview-packager` subagent** to bundle the approved interface specs + mocks (for web-tool accelerators) + suite roadmap + product-company plan into a self-contained drag-and-drop static site at `.forge-tech/03-design/preview/`. After it returns, surface the path to the user and remind them they can drag the `preview/` folder onto Netlify Drop, Vercel, or Azure Static Web Apps for a shareable customer/leadership review URL. Tell the user the next command is `/architect`.
   - **Revise specific accelerator**: ask which slug, re-dispatch interface-designer for that one, re-run design-lead, re-gate.
   - **Apply lead's changes**: re-dispatch interface-designer with the lead's notes attached, re-run design-lead, re-gate.
   - **Restart**: clear `.forge-tech/03-design/` and rerun.

## Guardrails
- The design-lead's review is advisory — the user can override — but their notes are preserved regardless.
- A "RECONSIDER (move to a different type)" verdict is a signal to revise the PRD, not just the design. Surface this explicitly to the user.
