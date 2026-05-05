---
description: Phase 0 — Initialize the tool-forge pipeline. Captures the client URL, the tool description, and an optional design-inspiration URL into .forge-tool/inputs.json.
argument-hint: <client-url> [--description="<what to build>"] [--inspired-by=<url>]
allowed-tools: AskUserQuestion, Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Phase 0 — Init

You are kicking off the tool-forge pipeline. Argument: `$ARGUMENTS`.

## Steps

1. **Parse the client URL** out of `$ARGUMENTS`. The first non-flag token is the client URL. If no URL is provided, stop and ask the user for one.

2. **Parse `--description="..."`** if present. This is the tool description.

3. **Parse `--inspired-by=<url>`** if present. This is the design-inspiration URL (optional).

4. **If `description` is missing**, use **AskUserQuestion** to ask:
   - **Question**: "Describe the tool you want to build, in 1-2 sentences. Who is the user, and what's the one thing they do with it?"
   - **Header**: "Tool description"
   - **Options**: This is a free-text answer — the user will use the "Other" path. Provide 2 example labels to seed thinking:
     - "A field service scheduler for HVAC techs to book and track jobs"
     - "A discovery brief tool for sales teams to capture call notes and produce client-shareable PDFs"

5. **If `inspired-by` is missing**, use **AskUserQuestion** to ask:
   - **Question**: "Should the design system follow a reference site's design language? (Optional — pick None if the client's brand alone is enough.)"
   - **Header**: "Design inspiration"
   - **Options**:
     - "None — client brand only"
     - "linear.app"
     - "stripe.com"
     - "notion.so"

6. **Confirm the URLs** with the user only if they look malformed. Otherwise proceed.

7. **Create `.forge-tool/`** at the project root if it doesn't exist. Add `.forge-tool/` to `.gitignore` (create the file if missing).

8. **Write `.forge-tool/inputs.json`**:
   ```json
   {
     "client_url": "<url>",
     "description": "<the tool description>",
     "inspired_by": "<inspiration url or null>",
     "initialized_at": "<ISO timestamp>"
   }
   ```

9. **Echo the captured inputs** back to the user as a confirmation. Tell them the next command is `/crawl`.

## Guardrails
- If `.forge-tool/inputs.json` already exists and `$ARGUMENTS` does not contain `--reset`, ask the user via AskUserQuestion whether to overwrite it or keep the existing setup.
- Never create the file without confirming both URLs and the description with the user (either via parsed arguments or AskUserQuestion answers).
