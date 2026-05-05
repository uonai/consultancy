---
description: Phase 1 — Crawl a website and index services + brand. Run against the consultancy itself (internal tools) or against a prospective client (engagement proposal).
argument-hint: <url> [--mode=internal|client] [--max-pages=40] [--depth=3]
allowed-tools: AskUserQuestion, Task, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 1 / 6 — Crawl & Index

You are kicking off the consultancy-forge pipeline. Argument: `$ARGUMENTS`.

## Modes

- **`internal`** (default): the URL is the consultancy's own site. The pipeline produces internal tools the consultancy will build and use to win presales engagements.
- **`client`**: the URL is a prospective client. The pipeline produces a proposed engagement — what the consultancy should propose to *build for that client*, in their language, with ROI framed for their executives.

The mode threads through every downstream phase. Pick once at crawl time.

## Steps

1. Parse the URL out of `$ARGUMENTS`. If no URL was provided, stop and ask the user for one.
2. Parse `--mode=` from `$ARGUMENTS`. If absent, use **AskUserQuestion** to ask:
   - **Question**: "What is this crawl for?"
   - **Header**: "Target mode"
   - **Options**:
     - "Internal — build tools for the consultancy itself" → `internal`
     - "Client — propose an engagement for this prospective client" → `client`
3. Confirm the URL with the user *only* if it lacks a scheme or looks malformed. Otherwise proceed.
4. Create `.forge/` at the project root if it doesn't exist. Add `.forge/` to `.gitignore` (create the file if missing).
5. Write the chosen mode to `.forge/mode.txt` (single line: `internal` or `client`). All downstream commands read this file as the source of truth.
6. Delegate to the **web-crawler** subagent. Pass the URL and any `--max-pages` / `--depth` flags from `$ARGUMENTS`. Wait for it to finish.
7. Read the resulting `.forge/01-crawl/summary.md` and present a concise summary to the user:
   - Mode in effect (internal or client)
   - URL crawled, pages indexed
   - Top services / offerings found (numbered list, max 8)
   - Brand color and font family detected
8. Tell the user the next command is `/requirements` and that they can review `.forge/01-crawl/` first if they want.

## Guardrails
- Do not crawl the same URL twice in a single session — if `.forge/01-crawl/summary.md` already exists, ask the user whether to re-crawl or skip.
- If the crawler reports it could not load the root page, surface the exact error verbatim and stop.
