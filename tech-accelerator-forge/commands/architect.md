---
description: Phase 4 — Tech architect produces per-accelerator implementation specs and a suite-wide architecture (monorepo, CI/CD, productization, telemetry, entitlement). Tech-director signoff gate.
argument-hint: [--revise=<slug|suite>]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 4 / 6 — Architecture

## Preflight
- Confirm `.forge-tech/03-design/APPROVED` exists. If not, stop and tell the user to run `/design` first.

## Steps

1. If `.forge-tech/04-architecture/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, stop and tell the user architecture is already approved.
2. Delegate to the **tech-architect** subagent. It produces:
   - `<slug>/tech-spec.md`, `risks.md`, `tests.md`, `docs.md` per accelerator
   - `SUITE.md` (monorepo, CI/CD, release strategy)
   - `PRODUCTIZATION.md` (tenancy, entitlement, telemetry, branding, dual READMEs)
   Wait.
3. Delegate to the **tech-director** subagent. Wait.
4. Read `tech-director-review.md`.

## Approval Gate
5. Summarize the tech-director's per-section verdicts and top 3 risks. Use **AskUserQuestion**:
   - **Question**: "How would you like to proceed?"
   - **Header**: "Tech Gate"
   - **Options**:
     - "Approve and proceed to build" — only if APPROVED across the board
     - "Send specific area back" — pick suite-wide / productization / specific accelerator
     - "Override and approve anyway"
     - "Restart architecture"

6. Handle:
   - **Approve**: write `.forge-tech/04-architecture/APPROVED`. Tell the user the next command is `/build`.
   - **Send back**: ask which area, re-dispatch tech-architect with notes, re-run tech-director, re-gate.
   - **Override**: write APPROVED with body note "OVERRIDE" + the user's reason.
   - **Restart**: clear `.forge-tech/04-architecture/` and rerun.

## Guardrails
- Convention is non-negotiable: TypeScript strict everywhere, pnpm workspaces, Changesets, Azure DevOps Pipelines, internal feed + public registry split for the dual release tracks.
- If the tech-architect's output contradicts the convention, treat as CHANGES_REQUESTED automatically and route back before the tech-director.
