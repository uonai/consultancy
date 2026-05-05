---
description: Phase 2 — Propose 3-7 dual-use accelerators (internal tools + purchasable products) with PRDs, productization plan, and a roadmap. Approval gate at the end.
argument-hint: [--revise]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 2 / 6 — Requirements

## Preflight
- Confirm `.forge-tech/01-crawl/summary.md` exists. If not, stop and tell the user to run `/crawl` first.

## Steps

1. If `.forge-tech/02-requirements/APPROVED` exists and `$ARGUMENTS` lacks `--revise`, tell the user requirements are already approved and stop.
2. Delegate to the **requirements-analyst** subagent. Wait.
3. Read `accelerators-prd.md`, `roadmap.md`, `product-company-plan.md`, and `summary.md`.
4. Present a concise summary:
   - Top 3 acceleration opportunities by hours-saved
   - Proposed accelerators (numbered list with one-liner, type, AND pricing model)
   - First three to ship internally
   - The product company transition headline
   - Pointer to `accelerators-prd.md` for the full per-accelerator detail (each PRD has both internal use AND commercial product sections)

## Approval Gate
5. Use **AskUserQuestion** to ask:
   - **Question**: "Approve the proposed accelerator suite and proceed to interface design?"
   - **Header**: "Suite Gate"
   - **Options**:
     - "Approve all and proceed" → APPROVED
     - "Revise — drop, add, or change accelerators" → REVISE
     - "Reject — restart requirements" → RESTART

6. Handle the answer:
   - **APPROVED**: write `.forge-tech/02-requirements/APPROVED` containing the date and the approved accelerator list. Tell the user the next command is `/design`.
   - **REVISE**: ask what to change, then re-invoke the requirements-analyst with that guidance. Repeat the gate.
   - **RESTART**: clear `.forge-tech/02-requirements/` (keep the folder) and re-invoke from scratch.

## Guardrails
- Never write APPROVED without an explicit approval through AskUserQuestion.
- The APPROVED file freezes the suite. Subsequent phases reference it as the source of truth.
- Each PRD has both an internal-use section AND a commercial product section. If any accelerator's commercial section is missing or vibey ("clients will love this"), the user should reject and request a revise to sharpen the commercial story.
