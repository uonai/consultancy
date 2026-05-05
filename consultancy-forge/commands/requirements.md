---
description: Phase 2 — GTM analysis + PRDs for the tools the consultancy should ship. Approval gate at the end.
argument-hint: [--revise]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 2 / 6 — Requirements & GTM

## Preflight
- Confirm `.forge/01-crawl/summary.md` exists. If not, tell the user to run `/crawl <url>` first and stop.

## Steps

1. If `.forge/02-requirements/APPROVED` already exists and `$ARGUMENTS` does not contain `--revise`, tell the user requirements are already approved and stop.
2. Delegate to the **requirements-analyst** subagent. Wait for it to finish.
3. Delegate to the **business-writer** subagent. It produces executive-readable documentation per tool plus a portfolio rollup at `.forge/02-requirements/business-docs/`. Wait for it to finish.
4. Read `tools-prd.md` and `business-docs/portfolio-overview.md`. Extract the proposed tool names and the one-page bet.
5. Present a concise summary to the user:
   - The portfolio "bet" (one sentence from `portfolio-overview.md`)
   - 3 GTM bets from `gtm-analysis.md`
   - Top 3 trends from `trends-and-cloud-bets.md`
   - 2–3 buyer personas from `personas.md`
   - Numbered list of proposed tools with their one-liners
   - Pointer to `business-docs/one-pager.md` for the leader-readable version

## Approval Gate
6. Use **AskUserQuestion** to ask:
   - **Question**: "Approve the proposed tools and proceed to design?"
   - **Header**: "GTM Gate"
   - **Options**:
     - "Approve all and proceed" → APPROVED
     - "Revise — drop or change tools" → REVISE
     - "Reject — restart requirements" → RESTART

7. Handle the answer:
   - **APPROVED**: write `.forge/02-requirements/APPROVED` containing the date and the approved tool list. Tell the user the next command is `/design` and that they can hand `business-docs/one-pager.md` to leadership for a parallel sign-off.
   - **REVISE**: ask which tools to drop and what to change, then re-invoke the requirements-analyst with that guidance. After it returns, re-invoke the business-writer to refresh the docs. Repeat the gate.
   - **RESTART**: delete `.forge/02-requirements/` contents (except keep the folder) and re-invoke requirements-analyst from scratch, followed by business-writer.

## Guardrails
- Never write the APPROVED file without an explicit "Approve" answer through AskUserQuestion. Inferring approval from chat is forbidden.
- The APPROVED file freezes the tool roster. Subsequent phases reference it as the single source of truth.
