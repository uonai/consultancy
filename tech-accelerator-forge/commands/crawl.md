---
description: Phase 1 — Crawl the consultancy's site for technical delivery patterns. Indexes accelerator catalog, case-study tech stacks, integrations, and identifies recurring re-done work.
argument-hint: <consultancy-url> [--max-pages=40] [--depth=3]
allowed-tools: Task, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 1 / 6 — Tech Pattern Crawl

You are kicking off the tech-accelerator-forge pipeline. Argument: `$ARGUMENTS`.

## Steps

1. Parse the consultancy URL out of `$ARGUMENTS`. If no URL was provided, stop and ask the user.
2. Confirm the URL with the user only if it looks malformed.
3. Create `.forge-tech/` at the project root if it doesn't exist. Add `.forge-tech/` to `.gitignore` (create if missing).
4. Delegate to the **tech-pattern-crawler** subagent. Pass the URL and any flags. Wait.
5. Read the resulting `.forge-tech/01-crawl/summary.md` and present a concise summary:
   - Pages indexed and case studies found
   - Top 3 most-frequent technologies in the consultancy's delivery
   - Top 3 most-frequent integrations
   - Top 3 highest-leverage acceleration opportunities (the patterns that get re-done most often)
6. Tell the user the next command is `/requirements`.

## Guardrails
- If `.forge-tech/01-crawl/summary.md` already exists, ask via AskUserQuestion whether to re-crawl or skip.
- If the crawler reports it could not load the root page, surface the exact error verbatim and stop.
