---
description: Phase 4 — Tech architect produces a single-pass spec covering data, API, web, security, devops. Tech-director signoff gate.
argument-hint: [--revise]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 4 / 6 — Architecture

## Preflight
- Confirm `.forge-tool/03-design/APPROVED` exists. If not, tell the user to run `/design` first and stop.

## Steps

1. If `.forge-tool/04-architecture/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, tell the user architecture is already approved and stop.

2. **Single-pass architecture**:
   - Delegate to **tech-architect**. It produces `data.md`, `api.md`, `web.md`, `security.md`, `devops.md`, and `risks.md` in one focused pass. Wait.

3. **Tech-director review**:
   - Delegate to **tech-director**. Wait.
   - Read `tech-director-review.md`.

## Approval Gate
4. Summarize the tech-director's per-section verdicts and top 3 risks. Use **AskUserQuestion**:
   - **Question**: "How would you like to proceed?"
   - **Header**: "Tech Gate"
   - **Options**:
     - "Approve and proceed to build" — only offer if all sections are APPROVED
     - "Send architecture back to tech-architect" — for changes
     - "Override and approve anyway"
     - "Restart architecture"

5. Handle the answer:
   - **Approve**: write `.forge-tool/04-architecture/APPROVED`. Tell the user the next command is `/build`.
   - **Send back**: re-dispatch the tech-architect with the tech-director's notes attached, re-run tech-director, re-gate.
   - **Override**: write `.forge-tool/04-architecture/APPROVED` with a body note "OVERRIDE" plus the user's reason.
   - **Restart**: clear `.forge-tool/04-architecture/` and rerun from step 2.

## Guardrails
- Frontend stack is non-negotiable: React + Vite + TypeScript (strict). API stack: Node + Fastify (JS + JSDoc). AppHost: .NET Aspire (C#). DevOps: Azure DevOps Pipelines, Azure App Service, Static Web Apps, Postgres Flex.
- If the tech-architect's output contradicts the above, treat it as CHANGES_REQUESTED automatically and route back before invoking the tech director.
