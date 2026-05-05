---
name: accelerator-monorepo
description: Multi-package pnpm monorepo for engineering accelerator suites. Each accelerator is its own package (CLI, library, generator, web tool, or template). Shared infrastructure includes config loading, telemetry, entitlement, and dual-track release pipelines (internal Azure Artifacts feed + commercial public registry). Used by the implementer agent in tech-accelerator-forge.
---

# Accelerator Monorepo Skill

This skill encodes the boring decisions for a dual-use accelerator suite — internal team tools that also ship as commercial products.

## Repo layout

```
/
├── packages/
│   ├── _shared/                    # cross-cutting: logger, config, telemetry, entitlement, branding
│   │   ├── src/
│   │   │   ├── logger.ts
│   │   │   ├── config.ts
│   │   │   ├── telemetry.ts
│   │   │   ├── entitlement.ts
│   │   │   └── branding.ts
│   │   ├── package.json            # name: @<consultancy>/shared
│   │   └── tsconfig.json
│   ├── <accelerator-1>/
│   ├── <accelerator-2>/
│   └── <accelerator-N>/
├── tools/                          # one-off scripts (qa harnesses, release helpers)
├── .azuredevops/
│   ├── azure-pipelines-ci.yml
│   ├── azure-pipelines-publish-internal.yml
│   └── azure-pipelines-publish-commercial.yml
├── .changeset/
│   ├── config.json
│   └── README.md
├── docs/
│   ├── COMMERCIAL.md               # suite-wide commercial doc index
│   └── TELEMETRY.md                # what we collect, why, opt-in
├── package.json                    # workspace root
├── pnpm-workspace.yaml
├── tsconfig.base.json              # strict everywhere
├── .nvmrc                          # 20
├── .gitignore
└── README.md
```

## Root `package.json`

```json
{
  "name": "<consultancy>-accelerators",
  "private": true,
  "packageManager": "pnpm@9",
  "scripts": {
    "build": "pnpm -r build",
    "test": "pnpm -r test",
    "lint": "pnpm -r lint",
    "typecheck": "pnpm -r typecheck",
    "changeset": "changeset",
    "version": "changeset version",
    "release:internal": "pnpm build && changeset publish --tag internal",
    "release:commercial": "pnpm build && changeset publish --tag commercial"
  },
  "devDependencies": {
    "@changesets/cli": "^2",
    "typescript": "^5",
    "vitest": "^1",
    "tsup": "^8"
  }
}
```

## `tsconfig.base.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

Each package extends this with its own `outDir`, `rootDir`, and `include`.

## `_shared` package skeleton

### `_shared/src/config.ts`

```ts
// Resolves config in precedence: flag > env > config file > default.
// Config file lookups (in order): ./<consultancy>.config.json, ~/.<consultancy>/config.json
export function loadConfig<T>(defaults: T, schema: ZodSchema<T>): T { /* ... */ }
```

### `_shared/src/telemetry.ts`

```ts
// Anonymous events. Default OFF for commercial; default ON for internal use.
// Detects internal vs commercial via the entitlement license key (internal dev key vs paid key vs absent).
export function track(event: string, props?: Record<string, unknown>): void { /* ... */ }
```

### `_shared/src/entitlement.ts`

```ts
// Validates a license key against a remote endpoint. Caches a signed JWT for up to 24h.
// Internal dev key bypasses validation. Free-tier features run without a key.
export async function checkEntitlement(feature: string): Promise<{ allowed: boolean; tier: string }> { /* ... */ }
```

### `_shared/src/branding.ts`

```ts
// Returns the banner / logo / display name. Reads `branding.*` from config; falls back to consultancy defaults.
export function brand(): { name: string; banner: string } { /* ... */ }
```

## CLI package template

```
packages/<slug>/
├── src/
│   ├── index.ts              # CLI entry — parse argv, dispatch
│   ├── commands/
│   │   ├── new.ts
│   │   ├── deploy.ts
│   │   └── status.ts
│   ├── lib/                  # shared helpers
│   └── ui/
│       ├── text.ts           # human-readable output formatter
│       └── json.ts           # --json output formatter
├── bin/<slug>                # shim: `#!/usr/bin/env node` + require dist
├── package.json
├── tsconfig.json
├── tsup.config.ts            # bundle to single dist/index.js with all deps
├── README.md                 # internal docs
└── docs/
    └── COMMERCIAL.md         # paying-customer docs
```

`package.json` essentials:
```json
{
  "name": "@<consultancy>/<slug>",
  "version": "0.1.0",
  "type": "module",
  "bin": { "<slug>": "./bin/<slug>" },
  "main": "dist/index.js",
  "files": ["dist", "bin", "README.md", "docs"],
  "engines": { "node": ">=20" },
  "publishConfig": {
    "registry": "https://pkgs.dev.azure.com/<consultancy>/_packaging/internal/npm/registry/"
  }
}
```

For commercial publishing, the `publishConfig` is overridden by the publish-commercial pipeline to point at the public registry.

## Library package template

```
packages/<slug>/
├── src/
│   ├── index.ts              # public exports
│   ├── <module>/<name>.ts
│   └── types.ts
├── test/
├── package.json
├── tsconfig.json
├── tsup.config.ts            # ESM + CJS + .d.ts dual build
├── README.md
└── docs/
    └── COMMERCIAL.md
```

`package.json` essentials:
```json
{
  "name": "@<consultancy>/<slug>",
  "version": "0.1.0",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  },
  "sideEffects": false,
  "files": ["dist", "README.md", "docs"]
}
```

`tsup.config.ts`:
```ts
import { defineConfig } from "tsup";
export default defineConfig({
  entry: ["src/index.ts"],
  format: ["esm", "cjs"],
  dts: true,
  sourcemap: true,
  clean: true,
  treeshake: true,
});
```

## Code-generator package template

```
packages/<slug>/
├── src/
│   ├── generator.ts          # orchestrator
│   ├── prompts.ts            # interactive prompts (use @clack/prompts)
│   ├── templates/            # template files with __VAR__ placeholders
│   └── hooks/                # pre-/post-generation hooks
├── package.json              # bin field if invoked as `pnpm create <name>`
├── README.md
└── docs/COMMERCIAL.md
```

For `pnpm create` distribution, name the package `create-<slug>` per pnpm convention.

## Web-tool package template

For internal-only or simple commercial web tools, skip Aspire and use plain Vite + Fastify side-by-side. For more complex commercial deployments (multi-tenant, observability dashboards), the consultancy-forge `aspire-js-monorepo` pattern applies — but as a separate sub-monorepo, not nested in the accelerator suite.

## Template-repo package

For template-repo accelerators, the `packages/<slug>/` folder contains the template content under `template/` plus a `scripts/setup.mjs` post-clone runner.

```
packages/<slug>/
├── template/                 # the actual repo to be cloned
│   └── ... (full project structure with __VAR__ placeholders)
├── scripts/
│   └── setup.mjs             # post-clone: prompts for vars, substitutes, runs git init
├── .github/template.yml      # marks as a GitHub template repo
├── package.json
├── README.md
└── docs/COMMERCIAL.md
```

## Azure DevOps pipelines

### `.azuredevops/azure-pipelines-ci.yml`

```yaml
trigger:
  branches: { include: [main] }
pr:
  branches: { include: [main] }

pool: { vmImage: ubuntu-latest }

steps:
  - task: NodeTool@0
    inputs: { versionSpec: '20' }
  - script: corepack enable && corepack prepare pnpm@9 --activate
  - script: pnpm install --frozen-lockfile
  - script: pnpm lint
  - script: pnpm typecheck
  - script: pnpm test
  - script: pnpm build
```

### `.azuredevops/azure-pipelines-publish-internal.yml`

Runs on tags that look like `internal-v*`. Authenticates against the internal Azure Artifacts feed via workload identity. Runs `pnpm release:internal`.

### `.azuredevops/azure-pipelines-publish-commercial.yml`

Runs on tags that look like `commercial-v*`. Gated by manual approval in the `commercial-prod` environment. Authenticates against the public npm registry (token in Key Vault, accessed via Managed Identity). Runs `pnpm release:commercial`.

## Changesets configuration

`.changeset/config.json`:
```json
{
  "$schema": "https://unpkg.com/@changesets/config/schema.json",
  "changelog": "@changesets/cli/changelog",
  "commit": false,
  "fixed": [],
  "linked": [],
  "access": "restricted",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "ignore": []
}
```

Independent versioning per package. Engineers run `pnpm changeset` to record a change, mark it `internal` or `commercial`, and the pipeline picks up which feed to publish to.

## Conventions

- Every package has a `lint` script (`eslint src test`), a `typecheck` script (`tsc --noEmit`), a `test` script (`vitest run`), and a `build` script (`tsup`).
- Every package has a `README.md` for internal users and a `docs/COMMERCIAL.md` for paying customers.
- No package depends on a sibling without declaring it in `package.json` `dependencies`. pnpm enforces this.
- `_shared` is consumed via `@<consultancy>/shared` workspace alias.
- No circular dependencies. The CI pipeline checks via `madge --circular`.
