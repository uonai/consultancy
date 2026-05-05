# Seed data templates

The implementer agent copies `personas.json` into `packages/db/seed/personas.json` and writes a `run.js` that loads the rows via parameterized `pg` queries.

## Structure

`personas.json` ships with five generic SaaS-style fictional companies across industries (industrial automation, healthtech, DTC consumer, fintech, supply chain). Each has at least one deal in a different sales stage so every screen of every tool has data to render. The data-modeler can extend the JSON with tool-specific entities once the schema is final — keep new entities in a sibling file (e.g. `seed/tool-<slug>.json`) so this base file stays portable.

## Conventions

- All UUIDs are deterministic (`00000000-…-N`) so re-seeding produces identical foreign keys.
- All emails use `.test` TLD per RFC 6761 — never resolve, safe to send to.
- All website URLs use the `example-` prefix and a fictional name — never resolve to a real site.
- Trigger events are written as a sentence, not a phrase, so they read like real CRM notes.

## Loading

The seed runner is idempotent by default:

```js
// packages/db/seed/run.js
import fs from 'node:fs';
import { Pool } from 'pg';

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const data = JSON.parse(fs.readFileSync(new URL('./personas.json', import.meta.url)));

await pool.query('BEGIN');
try {
  await pool.query('TRUNCATE company, contact, deal, project CASCADE');
  for (const c of data.companies) {
    await pool.query(
      'INSERT INTO company (id, name, industry, size, stage, hq, website) VALUES ($1,$2,$3,$4,$5,$6,$7)',
      [c.id, c.name, c.industry, c.size, c.stage, c.hq, c.website],
    );
    // ...contacts, deals, projects
  }
  await pool.query('COMMIT');
} catch (e) {
  await pool.query('ROLLBACK');
  throw e;
}
```
