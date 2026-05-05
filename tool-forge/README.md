# tool-forge

A focused Claude Code plugin for building **one tool** from minimal inputs. Give it a client website (for brand) and a one-sentence description of what to build. Optionally point at a reference site (Linear, Stripe, Notion, etc.) to inform the design language. The pipeline ships a single Aspire-orchestrated monorepo with React + TypeScript SPA, Node + Fastify API, Postgres, deployed via Azure DevOps Pipelines to Azure App Service and Static Web Apps.

This is the **single-tool sibling** of [`consultancy-forge`](../consultancy-forge/). Same process shape, different scope:

|  | `consultancy-forge` | `tool-forge` |
|---|---|---|
| Output | Portfolio of 3–5 tools | One tool |
| Industry research | Deep, with decade trends | Skipped |
| Business documentation | Exec briefs, ROI, FAQ, portfolio rollup, one-pager | Skipped |
| Architecture phase | 5 specialists in parallel | One tech-architect, single pass |
| Approval gates | 3 (GTM, design, tech) | 3 (PRD, design, tech) |
| Required inputs | Just a URL | URL + one-sentence description |
| Optional inputs | None | Design-inspiration URL |

If you need a single, focused tool shipped fast, use this. If you want to design and build a portfolio of tools, use `consultancy-forge`.

## Install

Copy the plugin folder into Claude Code's plugins directory:

```powershell
# Windows PowerShell — user-level install (works without admin)
mkdir "$env:USERPROFILE\.claude\plugins" -Force
Copy-Item -Recurse -Force `
  "C:\Users\csmcc\Downloads\MOOD Accelerators\tool-forge" `
  "$env:USERPROFILE\.claude\plugins\"
```

Or place the agents/commands directly in your project's `.claude/` folder if you'd rather not use the plugin system:

```powershell
cd "C:\path\to\your\project"
mkdir .claude\agents, .claude\commands, .claude\skills -Force
Copy-Item -Recurse -Force "C:\Users\csmcc\Downloads\MOOD Accelerators\tool-forge\agents\*"   .claude\agents\
Copy-Item -Recurse -Force "C:\Users\csmcc\Downloads\MOOD Accelerators\tool-forge\commands\*" .claude\commands\
Copy-Item -Recurse -Force "C:\Users\csmcc\Downloads\MOOD Accelerators\tool-forge\skills\*"   .claude\skills\
```

Restart Claude Code. Run `/help` to confirm the new commands appear.

## The pipeline

Seven commands. Six phases. Three gates.

| Phase | Command | What it does |
|-------|---------|--------------|
| 0 | `/init <client-url> [--description="..."] [--inspired-by=<url>]` | Captures inputs to `.forge-tool/inputs.json` |
| 1 | `/crawl` | Brand crawler runs on client URL; inspiration crawler runs in parallel if `inspired-by` is set |
| 2 | `/requirements` | Requirements analyst asks clarifying questions if needed, produces a single PRD. **Gate: PRD approval** |
| 3 | `/design` | Design system from client brand (+ inspiration discipline if present), wireframes, hi-fi mocks. **Gate: design-lead signoff** |
| 4 | `/architect` | Tech architect produces data + API + web + security + devops in one pass. **Gate: tech-director signoff** |
| 5 | `/build` | Implementer scaffolds the Aspire monorepo |
| 6 | `/qa` | QA boots app, walks flow, diffs against mocks. **Final gate: SHIP** |

Plus helpers: `/status`, `/reset <phase>`.

## Quick example

From any empty project folder:

```
/init https://acme-hvac.com --description="A scheduler tool that lets dispatchers book HVAC techs to job sites and texts the customer a confirmation" --inspired-by=https://linear.app
```

The pipeline will:
1. Crawl `acme-hvac.com` for brand (logo, color, fonts) — saves to `.forge-tool/01-crawl/client/`
2. Crawl `linear.app` for design-language patterns (spacing rhythm, radius philosophy, motion character) — saves to `.forge-tool/01-crawl/inspiration/`
3. Ask 2–3 clarifying questions (who exactly schedules? do dispatchers see all techs or only their assigned ones? does the customer get a link to reschedule?) and produce a single PRD
4. Build a design system with **acme-hvac's logo + colors + fonts**, but **Linear's discipline** (tight density, sentence-case, soft 8px radius, snappy 150ms motion)
5. Produce hi-fi mocks for every screen
6. Spec data + API + web + security + devops in one pass
7. Scaffold a working Aspire monorepo
8. QA-validate against the mocks

You walk three approval gates along the way. End-to-end runtime depends on model speed and how cleanly the gates close, but for a typical small tool: 30–60 minutes elapsed.

## Inspiration mode

The `--inspired-by` parameter is what makes this plugin different from `consultancy-forge`. When present:

- The `inspiration-crawler` agent extracts the abstract design language of the reference site (spacing rhythm, type ratio, radius philosophy, elevation, motion, voice). It does **not** capture brand assets from the inspiration.
- The `design-system-architect` adopts those structural patterns while keeping the client's brand (logo, color, fonts) intact.
- The result: a tool that looks like it was made for the client but feels like the inspiration's discipline.

Recognized examples that work well: `linear.app`, `stripe.com`, `notion.so`, `vercel.com`, `figma.com`, `arc.net`, `superhuman.com`. Any well-designed site can serve.

If you skip `--inspired-by`, the design system comes purely from the client's brand and applies a sensible default discipline (comfortable density, 1.250 type ratio, 8px soft radius, low-blur shadows, 200ms ease-out motion).

## What gets built

The same Aspire monorepo shape as `consultancy-forge`, scoped to one tool:

```
/
├── apphost/                    # .NET 9 Aspire orchestrator (C#, ≤50 lines)
├── services/api/               # Fastify API (JS + JSDoc)
├── apps/web/                   # React + Vite + TypeScript (strict)
├── packages/shared/            # OpenAPI types + Zod + API client
├── packages/db/                # node-pg-migrate migrations + seed
├── .azuredevops/               # CI + per-target deploy pipelines
├── package.json                # pnpm workspaces
└── README.md
```

Local dev:

```
pnpm install
pnpm db:migrate
pnpm db:seed
dotnet run --project apphost
```

## Cloud target

Microsoft cloud, end to end. Same as `consultancy-forge`:

- API → Azure App Service (Linux, B-tier)
- SPA → Azure Static Web Apps
- Database → Azure Postgres Flexible Server
- Auth → Microsoft Entra External ID (only if the PRD calls for it; "open" auth is a valid PRD answer)
- Secrets → Azure Key Vault + Managed Identity
- Observability → Application Insights / Azure Monitor
- CI/CD → Azure DevOps Pipelines (workload identity federation, no stored secrets)
- IaC → Bicep

## Agent roster (lighter than consultancy-forge)

| Agent | Role |
|-------|------|
| `brand-crawler` | Captures client brand: logo, favicon, fonts, colors, 1-page company summary |
| `inspiration-crawler` | (Optional) Extracts abstract design language from a reference site without copying its identity |
| `requirements-analyst` | Turns a one-sentence description into a single focused PRD; asks clarifying questions |
| `design-system-architect` | Builds tokens from the brand + adopts inspiration discipline if present |
| `ux-designer` | Flow + screen inventory + low-fi wireframes |
| `ui-designer` | Hi-fi mocks for every screen, 4/8/16/32 grid, real client content |
| `design-lead` | Reviews and signs off on the design system + mocks |
| `tech-architect` | One-pass spec for data, API, web, security, devops (replaces the 5-specialist parallel pass from consultancy-forge) |
| `tech-director` | Reviews and signs off on architecture |
| `implementer` | Scaffolds the actual Aspire monorepo |
| `qa-engineer` | Boots app, walks flow, diffs against mocks, files defects |
| `program-manager` | Reads `.forge-tool/`, reports phase status |

## Model selection

Same recommendation as `consultancy-forge`:

| Agent | Default | Recommended for higher quality |
|-------|---------|--------------------------------|
| `requirements-analyst` | Sonnet | Opus (PRD quality scales with model strength) |
| `design-lead` | Sonnet | Opus (taste-driven review) |
| `tech-director` | Sonnet | Opus (catches architectural inconsistencies) |
| All others | Sonnet | Sonnet is the right level |

To upgrade an agent, change `model: sonnet` to `model: opus` in its frontmatter. Each subagent's model is independent of the parent session.

## Conventions enforced

- TypeScript strict on the SPA. No `any` without justification.
- JS + JSDoc on the API.
- Spacing **only** 4, 8, 12, 16, 24, 32, 48, 64, 96 px.
- One primary action per screen.
- Real client content from the actual website — no lorem.
- Approval gates use `AskUserQuestion`. Inferring approval from chat is forbidden.
- Inspiration influences *structural* decisions (spacing, type ratio, radius, elevation, motion). The client's brand owns *identity* decisions (logo, color, fonts, voice).

## License

MIT.
