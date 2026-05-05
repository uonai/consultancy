---
description: Show where the tool-forge pipeline is — phase status, gates, defects.
allowed-tools: Task, Read, Glob, Grep, Bash
model: haiku
---

# Pipeline status

Delegate to the **program-manager** subagent. It reads `.forge-tool/` and emits a phase-by-phase status block.

After it returns, surface the status verbatim, then suggest the next command (`/init`, `/crawl`, `/requirements`, `/design`, `/architect`, `/build`, or `/qa`) based on which phase is the next NOT_STARTED or PENDING_GATE.
