# tech-accelerator-forge

A Claude Code plugin that builds a **suite of dual-use engineering accelerators** for a consultancy: CLIs, libraries, code generators, internal web tools, and template repos that the technology team uses on client engagements AND that the consultancy can sell as products.

This is the third sibling in the forge family:

|  | `consultancy-forge` | `tool-forge` | `tech-accelerator-forge` |
|---|---|---|---|
| Builds | Portfolio of presales/business tools | One focused tool | Suite of engineering accelerators |
| Audience | Consultancy's prospective clients | One specified user | Internal tech team + paying customers |
| Output shape | Aspire monorepo with multiple tools | Aspire monorepo with one tool | Multi-package pnpm monorepo (CLIs, libs, generators, web tools) |
| Pricing model | n/a | n/a | Each accelerator has internal-use AND commercial-product framing |
| Industry research | Deep, decade trends | Skipped | Skipped — focus is delivery patterns, not GTM |

## What this plugin produces

A pnpm-workspace monorepo where every accelerator is its own package, plus a shared `_shared/` package that handles cross-cutting concerns (config, telemetry, entitlement, branding) the same way across all accelerators.

```
/
├── packages/
│   ├── _shared/                      # config, telemetry, entitlement, branding, logging
│   ├── <accelerator-1>/              # e.g., a CLI for D365 migration
│   ├── <accelerator-2>/              # e.g., a library of integration connectors
│   ├── <accelerator-3>/              # e.g., a code generator for medallion ETL pipelines
│   └── ...
├── .azuredevops/
│   ├── azure-pipelines-ci.yml
│   ├── azure-pipelines-publish-internal.yml      # publishes to internal Azure Artifacts feed
│   └── azure-pipelines-publish-commercial.yml    # publishes to public registry, manual approval
├── .changeset/                       # independent versioning per package
├── docs/
│   ├── COMMERCIAL.md                 # suite-wide commercial doc index
│   └── TELEMETRY.md                  # what we collect, why, opt-in
├── package.json                      # workspace root
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── README.md
```

## The dual-use story

Every accelerator the pipeline proposes has TWO framings in its PRD:

**Internal use** (the consultancy's tech team):
- Used by named roles on real engagements
- Hours saved per engagement (with stated assumptions)
- Internal distribution via Azure Artifacts feed
- Telemetry default-on
- Hardcoded to the consultancy's standards

**Commercial product** (paying customers):
- A specific buyer persona (CTO at a competing consultancy, VP eng at a mid-market firm, etc.)
- Pricing model and range (per-seat / per-engagement / freemium tier with paid upgrade / etc.)
- Multi-tenant config via `<consultancy>.config.json`
- License key entitlement for paid features
- White-label support (`branding.name` / `branding.banner` overrides)
- Telemetry default-off, opt-in at first run
- Public registry distribution + customer portal
- Documented SLA per pricing tier

The architect agent threads productization through suite-wide infrastructure: shared config loader, shared telemetry module, shared entitlement layer, dual READMEs (internal + commercial), and a two-track release pipeline.

## The pipeline

Six phases, three approval gates.

| Phase | Command | Output |
|-------|---------|--------|
| 1 | `/crawl <consultancy-url>` | `.forge-tech/01-crawl/` — tech stack, accelerator catalog, delivery patterns, integrations |
| 2 | `/requirements` | `.forge-tech/02-requirements/` — team profile, opportunities, accelerator PRDs (internal + commercial), suite roadmap, product company plan. **Gate: suite approval** |
| 3 | `/design` | `.forge-tech/03-design/<slug>/interface.md` per accelerator (CLI commands / library API / generator I/O / web mocks / template layout). **Gate: design-lead signoff** |
| 4 | `/architect` | `.forge-tech/04-architecture/` — per-accelerator specs, plus suite-wide `SUITE.md` and `PRODUCTIZATION.md`. **Gate: tech-director signoff** |
| 5 | `/build` | The actual multi-package monorepo at the project root |
| 6 | `/qa` | `.forge-tech/06-qa/` — workspace checks, per-accelerator end-to-end validation, suite-wide consistency audit. **Final gate: SHIP** |

Plus helpers: `/status`, `/reset <phase>`.

## Agent roster

| Agent | Role |
|-------|------|
| `tech-pattern-crawler` | Indexes the consultancy's tech stack, accelerator catalog, integrations, and recurring delivery patterns |
| `requirements-analyst` | Proposes 3-7 dual-use accelerators with internal-use AND commercial-product framings; produces a product company transition plan |
| `interface-designer` | Designs the surface area per accelerator type (CLI / library / generator / web tool / template) |
| `design-lead` | Reviews suite-wide consistency and per-accelerator interface quality |
| `tech-architect` | Per-accelerator implementation specs + suite-wide `SUITE.md` + `PRODUCTIZATION.md` covering multi-tenancy, entitlement, telemetry, dual READMEs |
| `tech-director` | Reviews architecture coherence, productization completeness, and pragmatism |
| `implementer` | Scaffolds the multi-package monorepo, builds each accelerator per its type-specific spec, wires CI/CD with dual release tracks |
| `qa-engineer` | Validates every accelerator end-to-end (CLI invocations, library imports, generator runs, web tool boots, template clones), checks suite-wide consistency |
| `program-manager` | Reads `.forge-tech/`, reports phase status with per-accelerator state |

## Embedded skills

| Skill | Purpose |
|-------|---------|
| `accelerator-monorepo` | Multi-package pnpm workspace, dual-track CI/CD, Changesets, package templates per type |
| `cli-design` | Engineering CLI patterns: subcommands, universal flags, output channels, exit codes, error model, config precedence |
| `library-design` | TypeScript library patterns: API surface, type philosophy, error model, semver, ESM+CJS dual build, side-effect policy |
| `engineering-aesthetic` | When a web tool is needed: dense, dark-default, monospace where appropriate, low chrome |

## Install

Same pattern as the sibling plugins:

```powershell
mkdir "$env:USERPROFILE\.claude\plugins" -Force
Copy-Item -Recurse -Force `
  "C:\Users\csmcc\Downloads\MOOD Accelerators\tech-accelerator-forge" `
  "$env:USERPROFILE\.claude\plugins\"
```

Or drop the contents into a project's `.claude/agents/`, `.claude/commands/`, and `.claude/skills/` folders directly. Restart Claude Code; run `/help` to confirm the new commands appear.

## Quick run

```
cd C:\path\to\fresh\monorepo\folder
claude --dangerously-skip-permissions
```

Then in Claude:

```
/crawl https://your-consultancy.com
/requirements         # asks for approval after the suite is proposed
/design               # asks for approval after design-lead reviews
/architect            # asks for approval after tech-director reviews
/build                # scaffolds the entire multi-package monorepo
/qa                   # validates end-to-end
```

Three gates, six phases. End-to-end runtime depends on suite size — typically 60–120 minutes for a 5-accelerator suite.

## Model selection

Same default as the siblings: Sonnet across the board, with Opus recommended for `requirements-analyst`, `design-lead`, and `tech-director` if budget allows. The requirements-analyst especially benefits from Opus on this plugin because the productization framing is judgment-heavy (pricing, buyer personas, GTM split).

To upgrade an agent, change `model: sonnet` to `model: opus` in its frontmatter.

## Conventions enforced

- TypeScript strict everywhere, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`.
- pnpm workspaces. Vitest for tests. tsup for builds.
- Changesets for versioning, with two release tracks (`internal` and `commercial`).
- Every package has a README (internal) AND `docs/COMMERCIAL.md` (paying customers).
- Cross-cutting concerns live in `_shared/` — never duplicated.
- Telemetry default-on for internal, default-off for commercial (opt-in).
- License keys gate paid-tier features via `_shared/entitlement`.
- Approval gates use `AskUserQuestion`. Inferring approval from chat is forbidden.

## License

MIT.
