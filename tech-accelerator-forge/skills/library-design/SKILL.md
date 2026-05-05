---
name: library-design
description: Patterns for designing internal-and-commercial TypeScript libraries — public API surface, type philosophy, error model, semver discipline, ESM/CJS dual builds, side-effect policy. Used by the interface-designer and tech-architect agents in tech-accelerator-forge.
---

# Library Design Skill

A library that gets adopted is small, opinionated, and well-typed. This skill encodes the patterns.

## Public API surface

- Every export is a deliberate choice. If it's not documented, it's not public — keep it in `src/internal/` and don't re-export.
- Prefer named exports over default exports. Default exports break renaming and tree-shaking.
- Cap the public API at ~10 entry points for v1. More usually means the library is doing too much.
- Group related exports into namespaces only when the namespace makes calling code clearer (`fmt.date()`, `fmt.bytes()`). Otherwise keep them flat.

## Type philosophy

- TypeScript first-class. No "TS optional" libraries — types are part of the API.
- `strict: true` and `noUncheckedIndexedAccess: true` in `tsconfig.json`.
- Public types exported alongside their functions (`export type Result, export function parse`).
- Generics where they add value, not for cleverness. A function that takes any type and returns the same type is generic. A function that has 5 type parameters is a code smell.
- No `any` in the public API. Ever. Use `unknown` and force the caller to narrow.

## Error model

Pick one for the library and document:

### Pattern A: Throw typed errors
```ts
export class ParseError extends Error {
  constructor(public input: string, public reason: string) { super(reason); }
}
```
- Use when failure is exceptional / programmer error.
- Document every error class the library throws.

### Pattern B: Return Result types
```ts
export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
```
- Use when failure is expected / part of normal control flow.
- Adopt across the whole library — don't mix.

Don't return `null` or `undefined` to signal failure unless the failure mode is "value not found" and that's the only failure mode.

## Async model

- Promises by default.
- `async`/`await` in implementation; expose Promise-returning functions to callers.
- AbortSignal support for any function that does I/O or might run long. `parse(input, { signal })`.
- Streams only when the data genuinely streams (not just because it could).

## Side effects

- `sideEffects: false` in `package.json` so bundlers can tree-shake.
- If a side effect is unavoidable, document it in the README under "Side effects". Examples: reads env vars at import time, registers a global, writes to disk on first import.
- Prefer functions that take their inputs explicitly over functions that read globals. `serialize(value, options)` not `serialize(value)` that reads `process.env.SERIALIZE_FORMAT`.

## ESM + CJS dual build

- Ship both. CJS for legacy consumers, ESM for everyone else.
- Use `tsup` (or `unbuild`) to produce both from a single source.
- `package.json` `exports` field — explicit per-format paths. No fallback to `main` only.

```json
"exports": {
  ".": {
    "types": "./dist/index.d.ts",
    "import": "./dist/index.js",
    "require": "./dist/index.cjs"
  }
}
```

## Semver discipline

- Major: breaking change in any public API.
- Minor: new export, new optional argument, expanded behavior.
- Patch: bug fix, internal change, doc update.
- Public API is anything in `exports`. Anything in `internal/` is not subject to semver.
- Use Changesets to record the type of change at PR time.

## Documentation

- README has: install, quick example, full API list with one-line description per export, link to detailed docs.
- Every public export has TSDoc with at least: description, `@param`, `@returns`, `@throws` (if applicable), `@example`.
- For internal accelerator use: minimal README, link to suite docs.
- For commercial use: `docs/COMMERCIAL.md` with onboarding, license activation, configuration, support contact.

## Test patterns

- Vitest. `pnpm test` runs in <5s for a healthy library.
- Test the public API, not the implementation. If a refactor changes internal modules but not behavior, the tests should pass without modification.
- Test the type surface with `expect-type` or similar — types are part of the API and need test coverage.
- Snapshot test the public API surface (`expect(Object.keys(lib)).toMatchSnapshot()`) — catches accidental exports.

## Anti-patterns

- A library that requires a `setup()` call before any other function works. Make functions self-contained or document the requirement loudly.
- A library that exposes its dependencies' types as part of its public API, locking users to specific versions.
- A library with optional `peerDependencies` that don't make sense together.
- A library that calls `console.log` in production code paths. Use a logger that the consumer can configure or silence.
- A library with a `default` export that's an object containing all the actual exports. Forces consumers to bind to the default and prevents tree-shaking.

## Productization signals

A library transitions from internal to commercial when:
- The API is documented well enough that a stranger can use it.
- The error messages are friendly enough for a paying customer.
- The semver discipline holds (no surprise breaking changes in patch versions).
- License gating is in place for paid features (via `_shared/entitlement`).
- Telemetry is opt-in and documented.
- A `docs/COMMERCIAL.md` exists.

If any of those is missing, the library is internal-only — don't ship it to paying customers yet.
