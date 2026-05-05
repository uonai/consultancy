---
description: Phase 4 — Specialist engineers spec data, API, web, security, devops. Tech-director signoff gate.
argument-hint: [--revise=<area>]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 4 / 6 — Architecture

## Preflight
- Confirm `.forge/03-design/APPROVED` exists. If not, stop and tell the user to run `/design` first.

## Steps

1. If `.forge/04-architecture/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, stop and tell the user architecture is already approved.

2. **Parallel specialist pass**:
   Dispatch all five specialists in a SINGLE message with multiple Task tool calls so they run concurrently:
   - **data-modeler**
   - **api-engineer**
   - **frontend-engineer**
   - **security-engineer**
   - **devops-engineer**

   Wait for all five to return.

3. **Tech-director review**:
   - Delegate to **tech-director**. Wait.
   - Read `tech-director-review.md`.

## Approval Gate
4. Summarize the tech-director's per-section verdicts and top 3 risks. Then use **AskUserQuestion**:
   - **Question**: "The tech director has reviewed the architecture. How would you like to proceed?"
   - **Header**: "Tech Gate"
   - **Options**:
     - "Approve and proceed to build" — only offer if all sections are APPROVED
     - "Send specific area back" — pick which specialist to re-engage
     - "Override and approve anyway"
     - "Restart architecture"

5. Handle the answer:
   - **Approve**: write `.forge/04-architecture/APPROVED`. Tell the user the next command is `/build`.
   - **Send back**: ask which area; re-dispatch the matching specialist with the tech-director's notes attached; re-run tech-director; re-gate.
   - **Override**: write `.forge/04-architecture/APPROVED` with a note in the file body that says "OVERRIDE" plus the user's reason.
   - **Restart**: clear `.forge/04-architecture/` and rerun from step 2.

## Guardrails
- Frontend stack is non-negotiable: React + Vite + TypeScript (strict). API stack: Node + Fastify (JS + JSDoc). AppHost: .NET Aspire (C#). DevOps target: Azure DevOps Pipelines, Azure App Service for API, Azure Static Web Apps for SPA, Postgres Flex.
- If any specialist's output contradicts the above, treat it as a CHANGES_REQUESTED automatically and route back to that specialist before invoking the tech director.
