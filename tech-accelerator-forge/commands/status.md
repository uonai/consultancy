---
description: Show where the tech-accelerator-forge pipeline is — phase status, gates, defects, per-accelerator state.
allowed-tools: Task, Read, Glob, Grep, Bash
model: haiku
---

# Pipeline status

Delegate to the **program-manager** subagent. It reads `.forge-tech/` and emits a phase-by-phase status block including the per-accelerator state.

After it returns, surface the status verbatim, then suggest the next command (`/crawl`, `/requirements`, `/design`, `/architect`, `/build`, `/qa`) based on which phase is the next NOT_STARTED or PENDING_GATE.
