---
description: Phase 2 — Turn the tool description into a focused PRD. Asks clarifying questions if needed. Approval gate at the end.
argument-hint: [--revise]
allowed-tools: Task, AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 2 / 6 — Requirements

## Preflight
- Confirm `.forge-tool/01-crawl/client/summary.md` exists. If not, tell the user to run `/crawl` first and stop.

## Steps

1. If `.forge-tool/02-requirements/APPROVED` already exists and `$ARGUMENTS` does not contain `--revise`, tell the user requirements are already approved and stop.

2. Delegate to the **requirements-analyst** subagent. It reads `inputs.json` and the crawl outputs, asks the user clarifying questions via AskUserQuestion if needed, and produces a single PRD. Wait for it to finish.

3. Read the resulting `tool-prd.md` and `summary.md`. Present a concise summary to the user:
   - Tool name and one-liner
   - Primary user
   - Core action
   - The artifact the user leaves with

## Approval Gate
4. Use **AskUserQuestion** to ask:
   - **Question**: "Approve the PRD and proceed to design?"
   - **Header**: "PRD Gate"
   - **Options**:
     - "Approve and proceed to design" → APPROVED
     - "Revise — change scope or details" → REVISE
     - "Reject — restart requirements" → RESTART

5. Handle the answer:
   - **APPROVED**: write `.forge-tool/02-requirements/APPROVED` containing the date and the tool name. Tell the user the next command is `/design`.
   - **REVISE**: ask what specifically to change, then re-invoke the requirements-analyst with that guidance. Repeat the gate when it returns.
   - **RESTART**: delete `.forge-tool/02-requirements/` contents (keep the folder) and re-invoke requirements-analyst from scratch.

## Guardrails
- Never write the APPROVED file without an explicit "Approve" answer through AskUserQuestion. Inferring approval from chat is forbidden.
- The APPROVED file freezes the tool spec. Subsequent phases reference it as the single source of truth.
