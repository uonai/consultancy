---
description: Phase 1 — Crawl the client site for brand and (optionally) the inspiration site for design patterns.
argument-hint: (no args; reads .forge-tool/inputs.json)
allowed-tools: Task, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 1 / 6 — Crawl

## Preflight
- Confirm `.forge-tool/inputs.json` exists. If not, tell the user to run `/init <client-url>` first and stop.

## Steps

1. Read `.forge-tool/inputs.json` and extract `client_url` and `inspired_by`.

2. **Dispatch in parallel** (single message, multiple Task calls):
   - **brand-crawler** — pass the client URL. Outputs to `.forge-tool/01-crawl/client/`.
   - **inspiration-crawler** — pass the inspiration URL if present. Outputs to `.forge-tool/01-crawl/inspiration/`. If `inspired_by` is null, the agent will exit immediately and write a `SKIPPED` marker.

3. Wait for both to finish.

4. Read `client/summary.md` and (if present) `inspiration/inspiration-summary.md`. Present a concise summary to the user:
   - **Client**: company name, what they do (1 sentence), brand color and font detected
   - **Inspiration** (if present): named site, the design language it offers (1 sentence)
   - **Inspiration** (if skipped): "No inspiration site — design system will derive from client brand only."

5. Tell the user the next command is `/requirements`.

## Guardrails
- Run the two crawlers in parallel only when an inspiration URL is supplied. If skipped, just dispatch the brand-crawler.
- If the brand-crawler reports it could not load the client root, surface the exact error and stop.
- If the inspiration-crawler reports the inspiration URL is unreachable, log it and proceed with client-brand-only design — don't block the pipeline on an optional input.
