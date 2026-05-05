# consultancy-forge

A Claude Code plugin that runs a six-phase agent pipeline against any website and ships an Aspire-orchestrated monorepo (React + TypeScript SPA, Node + Fastify API, Postgres) deployed via Azure DevOps Pipelines to Azure App Service and Azure Static Web Apps.

## Two modes

The same pipeline runs in two modes — picked at `/crawl` time and persisted in `.forge/mode.txt`:

- **`internal`** — point at the consultancy's *own* site. The pipeline produces internal tools the consultancy will build and use to win and deliver engagements. The buyer is their prospective client; the ROI accrues to the consultancy.
- **`client`** — point at a *prospective client's* site. The pipeline produces a proposed engagement — what the consultancy should pitch to *build for that client*, framed in their language with ROI for their executives. The output includes a discovery brief, exec-readable proposal, and the actual prototype monorepo as a working demo.

A team of specialist agents runs both modes — crawler, requirements analyst, business writer, design-system architect, UX/UI designers, design lead, data modeler, API engineer, frontend engineer, security engineer, devops engineer, tech director, implementer, QA — with explicit human approval gates between phases.

## Install

```bash
# From your project root
mkdir -p .claude/plugins
cp -R /path/to/consultancy-forge .claude/plugins/

# Restart Claude Code; the slash commands will appear under /consultancy-forge:*
```

Or install through your plugin marketplace if you publish it.

## The pipeline

Six phases, each a slash command, each ending with an explicit approval gate.

| Phase | Command | Output |
|-------|---------|--------|
| 1 | `/crawl <url> [--mode=internal\|client]` | `.forge/mode.txt` + `.forge/01-crawl/` — sitemap, services/offerings index, brand tokens (logo, colors, typography), summary |
| 2 | `/requirements` | `.forge/02-requirements/` — business profile, industry analysis, decade-trend forecast, Microsoft Cloud reference architecture, GTM/engagement frame, personas, build PRDs, **business-readable docs** (exec briefs, ROI, FAQ, portfolio rollup, one-pager, glossary, plus a discovery brief in client mode). **Gate: portfolio approval** |
| 3 | `/design` | `.forge/03-design/` — design tokens, design system mock, per-build wireframes and high-fidelity mocks. **Gate: design-lead signoff** |
| 4 | `/architect` | `.forge/04-architecture/` — data model, API spec (OpenAPI), web architecture, security review, devops plan. **Gate: tech-director signoff** |
| 5 | `/build` | The actual Aspire monorepo at the project root. |
| 6 | `/qa` | `.forge/06-qa/` — boot test, contract tests, mock-vs-built diff, defect log. **Final gate: SHIP** |

Plus helpers: `/status` (pipeline status — shows mode), `/reset <phase>` (clear a phase's outputs).

## The agent roster

Each agent has a focused brief, a tool whitelist, and a clear "done means" contract.

| Agent | Phase | Role |
|-------|-------|------|
| `web-crawler` | 1 | Indexes the site; saves the logo, favicon, fonts, and color palette |
| `requirements-analyst` | 2 | Business deep-dive, industry analysis, 10-year trend forecast, Microsoft Cloud system recommendations, build PRDs (mode-aware) |
| `business-writer` | 2 | Executive-readable docs per build: exec brief, ROI, FAQ, portfolio rollup, one-pager, glossary; discovery brief in client mode |
| `design-system-architect` | 3 | Builds tokens (color/type/spacing/elevation/motion) from the captured brand |
| `ux-designer` | 3 | Flows, screen inventories, low-fi wireframes per build |
| `ui-designer` | 3 | One assigned per build; produces hi-fi token-driven HTML mocks on a strict 4/8/16/32 grid |
| `design-lead` | 3 | Audits brand fidelity, gestalt, grid discipline; signs off |
| `data-modeler` | 4 | ERD, schema.sql, seed plan |
| `api-engineer` | 4 | Fastify spec + OpenAPI contract |
| `frontend-engineer` | 4 | React + Vite + TS structure, component library, data flow, SWA config |
| `security-engineer` | 4 | Threat model + concrete controls (Entra External ID, Key Vault, headers, etc.) |
| `devops-engineer` | 4 | Aspire AppHost orchestration, pnpm monorepo, Azure DevOps Pipelines, Bicep |
| `tech-director` | 4 | Reviews coherence, pragmatism, risk; signs off |
| `implementer` | 5 | Scaffolds the actual monorepo, runs smoke tests |
| `qa-engineer` | 6 | Boots the app, walks every flow, diffs against mocks, files defects |
| `program-manager` | any | Reads `.forge/`, reports phase status (mode-aware) |

## The gates

Approval gates are enforced via `AskUserQuestion`, not chat inference. Nothing advances without an explicit answer. The relevant `APPROVED` marker file is the only signal downstream phases trust.

```
.forge/02-requirements/APPROVED        # gate 1: GTM
.forge/03-design/APPROVED              # gate 2: design lead
.forge/04-architecture/APPROVED        # gate 3: tech director
.forge/05-build/READY-FOR-QA           # build complete, ready for QA
.forge/06-qa/SHIP                      # final ship marker
```

## What gets built (phase 5 output)

```
/
├── apphost/                    # .NET 9 Aspire orchestrator (C#, ≤50 lines)
├── services/api/               # Fastify API (JS + JSDoc)
├── apps/web/                   # React + Vite + TypeScript (strict)
├── packages/shared/            # OpenAPI-generated types + Zod + API client
├── packages/db/                # node-pg-migrate migrations + seed/personas.json
├── .azuredevops/               # CI + per-target deploy pipelines
├── package.json                # pnpm workspaces
└── README.md
```

Local dev is one command:

```
pnpm install
pnpm db:migrate
pnpm db:seed
dotnet run --project apphost
```

The Aspire dashboard exposes logs, traces, metrics for the JS services, and the local Postgres container is provisioned automatically.

## Cloud target

Microsoft cloud, end to end. The requirements-analyst evaluates the full stack and the devops-engineer wires it:

- **API** → Azure App Service (Linux, B-tier to start)
- **SPA** → Azure Static Web Apps
- **Database** → Azure Postgres Flexible Server
- **Auth** → Microsoft Entra External ID (B2C successor)
- **Secrets** → Azure Key Vault + Managed Identity
- **Observability** → Application Insights / Azure Monitor
- **CI/CD** → Azure DevOps Pipelines (workload identity federation, no stored secrets)
- **IaC** → Bicep
- **Optional adds** based on the consultancy's roadmap: Azure AI Foundry, Azure AI Search, Cosmos DB, Functions, Service Bus, Microsoft Graph, Microsoft Fabric

## Embedded skills

| Skill | Purpose |
|-------|---------|
| `aspire-js-monorepo` | Boilerplate decisions for the scaffold (folder layout, AppHost, tsconfig, pipelines) |
| `design-system` | Gestalt, the strict 4/8/16/32 spacing scale, component primitives roster |
| `presales-templates` | Discovery brief, scoping doc, proposal, SOW, kickoff agenda — the artifact shapes the tools should produce |

## Model selection

Most agents run on **Sonnet** by default — it's the right balance of capability and cost for code generation, mock production, schema design, and QA.

Three agents do strategic, taste-driven work where **Opus** materially raises quality. Set these to Opus before running the pipeline:

| Agent | Why Opus |
|-------|----------|
| `requirements-analyst` | Decade-out trend forecasting, industry analysis, picking the right tools/builds — the most judgment-heavy step |
| `design-lead` | Discrimination at the design gate; pushes back on mocks that look fine but aren't |
| `tech-director` | Catches architectural inconsistencies before they cement into the implementer's scaffold |

How to set them:

```yaml
# in agents/requirements-analyst.md, agents/design-lead.md, agents/tech-director.md
---
name: ...
description: ...
tools: ...
model: opus    # ← change from sonnet to opus
---
```

The remaining 13 agents stay on Sonnet (and `program-manager` stays on Haiku — it just inspects files). If a specific Sonnet agent disappoints on a run, upgrade just that one rather than blanket-upgrading the pipeline.

## Conventions the plugin enforces

- TypeScript strict on the SPA. No `any` without a justification.
- JS + JSDoc on the API, with `// @ts-check` where it pays off.
- Spacing is **only** 4, 8, 12, 16, 24, 32, 48, 64, 96 px. No exceptions. The QA agent greps for violators.
- One primary action per screen. The design-lead rejects mocks that don't.
- Real content from the consultancy's actual services in every mock — no lorem.
- Approval gates use `AskUserQuestion`. Inferring approval from chat is forbidden.

## Customizing for your team

- Edit any `agents/*.md` to change a specialist's brief or constraints.
- Edit any `commands/*.md` to change a phase's flow.
- Edit `skills/*/SKILL.md` to revise the deep-knowledge templates.
- Edit `templates/seed/personas.json` to ship different fictional client data with the local DB.

## License

MIT.
