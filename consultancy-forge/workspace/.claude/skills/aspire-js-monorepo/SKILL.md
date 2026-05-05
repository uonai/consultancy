---
name: aspire-js-monorepo
description: Scaffold patterns for a .NET Aspire AppHost orchestrating a Node Fastify API and a React+Vite+TypeScript SPA, with a Postgres-backed pnpm monorepo, deployed via Azure DevOps Pipelines to App Service + Static Web Apps. Use this skill from the implementer agent when generating the project scaffold.
---

# Aspire JS+TS Monorepo Skill

This skill encodes the boring decisions so the implementer can focus on the parts that matter.

## Repo layout

```
/
├── apphost/                          # .NET 9 Aspire AppHost (C#)
│   ├── AppHost.csproj
│   └── Program.cs                    # ≤50 lines
├── services/api/                     # Fastify API (JS + JSDoc)
│   ├── package.json
│   ├── src/
│   │   ├── server.js                 # Fastify bootstrap
│   │   ├── plugins/                  # @fastify/* plugins, auth, rate-limit
│   │   ├── routes/<tool>/index.js    # one folder per tool
│   │   ├── lib/db.js                 # pg pool
│   │   └── lib/auth.js               # JWT verify, dev bypass
│   └── README.md
├── apps/web/                         # React + Vite + TS (strict)
│   ├── package.json
│   ├── tsconfig.json                 # strict, noUncheckedIndexedAccess
│   ├── vite.config.ts
│   ├── index.html
│   ├── src/
│   │   ├── main.tsx
│   │   ├── app/router.tsx
│   │   ├── routes/<tool>/...
│   │   ├── lib/api/                  # generated client
│   │   ├── lib/auth/
│   │   ├── components/{Button,Card,...}.tsx
│   │   ├── components/<tool>/
│   │   └── styles/{tokens.css,global.css}
│   ├── public/staticwebapp.config.json
│   └── README.md
├── packages/shared/                  # OpenAPI types + Zod + API client
│   ├── package.json
│   ├── openapi.yaml                  # source of truth
│   ├── codegen.mjs                   # runs openapi-typescript + zod gen
│   └── src/
│       ├── types.ts                  # generated
│       ├── schemas.ts                # generated zod
│       └── client.ts                 # thin fetch wrapper
├── packages/db/
│   ├── package.json
│   ├── migrations/                   # node-pg-migrate format
│   ├── seed/personas.json            # seed data
│   ├── seed/run.js
│   └── README.md
├── tools/                            # one-off scripts
├── .azuredevops/
│   ├── azure-pipelines-ci.yml
│   ├── azure-pipelines-api.yml
│   ├── azure-pipelines-web.yml
│   └── azure-pipelines-db.yml
├── package.json                      # root: pnpm workspaces, scripts
├── pnpm-workspace.yaml
├── .nvmrc                            # 20
├── .gitignore
└── README.md
```

## Root package.json scripts

```json
{
  "name": "consultancy-forge-app",
  "private": true,
  "packageManager": "pnpm@9",
  "scripts": {
    "dev": "dotnet run --project apphost",
    "build": "pnpm -r build",
    "lint": "pnpm -r lint",
    "test": "pnpm -r test",
    "db:migrate": "pnpm --filter @forge/db migrate",
    "db:seed": "pnpm --filter @forge/db seed",
    "codegen": "pnpm --filter @forge/shared codegen"
  }
}
```

## Aspire AppHost reference (apphost/Program.cs)

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithDataVolume()
    .AddDatabase("forge");

var api = builder.AddNpmApp("api", "../services/api", "dev")
    .WithReference(postgres)
    .WithHttpEndpoint(env: "PORT")
    .WithExternalHttpEndpoints();

builder.AddNpmApp("web", "../apps/web", "dev")
    .WithReference(api)
    .WithHttpEndpoint(env: "PORT")
    .WithExternalHttpEndpoints();

builder.Build().Run();
```

Required AppHost.csproj package refs: `Aspire.Hosting.AppHost`, `Aspire.Hosting.NodeJs`, `Aspire.Hosting.PostgreSQL`.

## Fastify API skeleton (services/api/src/server.js)

```javascript
// @ts-check
import Fastify from 'fastify';
import sensible from '@fastify/sensible';
import cors from '@fastify/cors';
import { authPlugin } from './plugins/auth.js';
import { dbPlugin } from './plugins/db.js';
import { registerRoutes } from './routes/index.js';

export async function build() {
  const app = Fastify({ logger: { level: process.env.LOG_LEVEL ?? 'info' } });
  await app.register(sensible);
  await app.register(cors, { origin: process.env.WEB_ORIGIN ?? true, credentials: true });
  await app.register(dbPlugin);
  await app.register(authPlugin);
  await app.register(registerRoutes, { prefix: '/v1' });
  return app;
}

if (import.meta.url === `file://${process.argv[1]}`) {
  const app = await build();
  const port = Number(process.env.PORT ?? 3001);
  await app.listen({ port, host: '0.0.0.0' });
}
```

## Vite + TS web skeleton (apps/web)

`tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "baseUrl": "src",
    "paths": { "@/*": ["./*"] }
  },
  "include": ["src"]
}
```

`src/main.tsx`:
```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { RouterProvider } from 'react-router-dom';
import { router } from './app/router';
import './styles/tokens.css';
import './styles/global.css';

const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 30_000, refetchOnWindowFocus: false } },
});

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  </StrictMode>,
);
```

## Tokens.css generation

Read `.forge/03-design/tokens.json` and emit `apps/web/src/styles/tokens.css`:

```css
:root {
  /* Color */
  --color-primary: #...; /* from tokens.json */
  --color-neutral-0: #fff;
  --color-neutral-50: ...;
  /* etc */

  /* Spacing — strict scale */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --space-8: 64px;
  --space-9: 96px;

  /* Type */
  --font-body: ...;
  --font-heading: ...;

  /* Radius */
  --radius-none: 0;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-pill: 9999px;

  /* Elevation */
  --shadow-1: 0 1px 2px rgb(0 0 0 / 0.04);
  --shadow-2: 0 2px 4px rgb(0 0 0 / 0.06);
  --shadow-3: 0 4px 12px rgb(0 0 0 / 0.08);
  --shadow-4: 0 12px 24px rgb(0 0 0 / 0.10);

  /* Motion */
  --duration-1: 100ms;
  --duration-2: 200ms;
  --duration-3: 300ms;
  --easing-default: cubic-bezier(0.2, 0, 0, 1);
}
```

## Static Web Apps config (apps/web/public/staticwebapp.config.json)

```json
{
  "navigationFallback": { "rewrite": "/index.html" },
  "globalHeaders": {
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains; preload",
    "X-Content-Type-Options": "nosniff",
    "Referrer-Policy": "strict-origin-when-cross-origin",
    "Permissions-Policy": "geolocation=(), camera=(), microphone=()"
  },
  "routes": [
    { "route": "/api/*", "rewrite": "https://<api-host>/v1/*" }
  ]
}
```

## node-pg-migrate setup (packages/db)

`package.json` scripts:
```json
{
  "scripts": {
    "migrate": "node-pg-migrate -m migrations -d $DATABASE_URL up",
    "seed": "node seed/run.js"
  }
}
```

First migration (`migrations/0001_init.js`) should `pgm.sql(fs.readFileSync('../../.forge/04-architecture/data/schema.sql'))` — copy the file content into the migration so the spec doesn't have to live alongside the migration.

`seed/run.js` reads `seed/personas.json` and inserts via parameterized `pg` queries. Idempotent: truncate-and-load by default, configurable.

## Azure DevOps Pipelines reference

`.azuredevops/azure-pipelines-ci.yml`:

```yaml
trigger:
  branches: { include: [main] }
pr:
  branches: { include: [main] }

pool: { vmImage: ubuntu-latest }

variables:
  - name: NODE_VERSION
    value: '20'

steps:
  - task: NodeTool@0
    inputs: { versionSpec: $(NODE_VERSION) }
  - script: corepack enable && corepack prepare pnpm@9 --activate
    displayName: Setup pnpm
  - script: pnpm install --frozen-lockfile
    displayName: Install
  - script: pnpm lint
    displayName: Lint
  - script: pnpm -r typecheck
    displayName: Typecheck
  - script: pnpm test
    displayName: Test
  - script: pnpm -r build
    displayName: Build
```

`azure-pipelines-api.yml` deploys via `AzureWebApp@1` task with an ARM service connection (workload identity federation, no secrets). `azure-pipelines-web.yml` deploys via `AzureStaticWebApp@0`. `azure-pipelines-db.yml` is a manual-trigger pipeline with environment approvals.

## Conventions

- All TS strict; no `any` without an inline justification.
- All API responses validated via the same OpenAPI schema both server-side (Fastify schema option) and client-side (Zod parse before use).
- Every endpoint has a smoke test in `services/api/test/`.
- Every component has a Storybook-or-equivalent fixture page under `apps/web/src/routes/_dev/` (gated behind `import.meta.env.DEV`).
- Commit messages follow Conventional Commits.
