---
name: cli-design
description: Patterns for designing engineering CLIs that engineers actually want to use — subcommand structure, flag conventions, output formats, exit codes, error model, config precedence. Used by the interface-designer and tech-architect agents in tech-accelerator-forge.
---

# CLI Design Skill

A CLI that engineers reach for is opinionated, predictable, and quiet by default. This skill encodes the patterns.

## Naming

- Tool name: short, prefixed if it belongs to a suite (e.g., `mood new`, `mood deploy`). Lowercase, hyphens not underscores.
- Subcommands: verbs (`new`, `deploy`, `migrate`, `init`, `add`). Avoid `manage`, `handle`, or any meta-verb.
- Top-level subcommand cap: 8. Beyond that, group into nested subcommands (`mood db migrate` rather than `mood db-migrate` or `mood migrate-db`).

## Argument vs. flag

- Required, ordered: positional argument. `mood new <project-name>`.
- Optional, named, scalar: long flag. `--region us-west`. Always provide a short form for common flags (`-r`).
- Optional, named, boolean: long flag. `--verbose`. Short form for the most common (`-v`).
- Optional, named, multi-value: repeated long flag. `--tag a --tag b`. Or comma-separated, but pick one and document.

## Universal flags (every CLI in the suite implements these the same way)

| Flag | Short | Effect |
|------|-------|--------|
| `--help` | `-h` | Show help. Exit 0. |
| `--version` | | Print version. Exit 0. |
| `--verbose` | `-v` | Debug logs to stderr |
| `--quiet` | `-q` | Suppress non-essential output |
| `--json` | | Machine-readable JSON output to stdout (for scripting) |
| `--no-color` | | Disable ANSI color codes |
| `--yes` | `-y` | Skip interactive prompts; assume yes |
| `--config <path>` | | Override default config file location |
| `--dry-run` | | Print what would happen; do nothing |

## Output

- **stdout** is the data channel. If a user pipes the output to another tool, only the data goes through.
- **stderr** is the human channel. Status messages, progress, warnings, errors all go here.
- **`--json`**: stdout becomes `{ ok: true, data: ... }` or `{ ok: false, error: { code, message, ... } }`. stderr stays human-readable so logs still make sense.
- **Color**: detect TTY and `NO_COLOR` env var; honor `--no-color`. Use color sparingly — error red, warning yellow, success green, prompt cyan. Don't paint everything.
- **Tables**: use a small library (cli-table3, or `console.table` for simple cases). Right-align numbers, left-align text.
- **Progress**: spinners for indefinite work, progress bars only for genuinely measurable progress. Both must respect `--quiet`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | User error (bad input, missing arg, invalid config) |
| 2 | System error (network, filesystem, external tool failure) |
| 64 | Configuration error |
| 65 | Permission / auth error |
| 70 | Internal error (unhandled exception — shouldn't happen) |

Reserve 3–63 for command-specific failure modes; document them in the README.

## Error model

- Errors print to stderr in a consistent format:
  ```
  Error: <one-line message>

  <optional: a few lines of context>

  <optional: a single concrete suggestion: "Did you mean `<command>`?" or "Try `--help` for usage.">
  ```
- Never dump a stack trace to a user without `--verbose`.
- Errors should be actionable. If the user can fix it, tell them how. If they can't, tell them what to report.

## Config precedence

1. Explicit flag (highest priority)
2. Environment variable (`<TOOL>_<VAR>`)
3. Project-level config file (`./<tool>.config.json` or `.<tool>rc`)
4. User-level config file (`~/.<tool>/config.json`)
5. Built-in defaults (lowest priority)

Document this order in the README. Print resolved config under `--verbose`.

## Interactive prompts

- Use `@clack/prompts` or `prompts` (small, accessible, sane defaults).
- Every prompt has a non-interactive equivalent flag, so the CLI works in CI.
- `--yes` answers all yes/no prompts in the affirmative.
- `--no-input` (alias `--non-interactive`) refuses to prompt — fails fast if a required value is missing.

## Help text

- `--help` shows: USAGE, DESCRIPTION, ARGUMENTS, OPTIONS, EXAMPLES.
- Examples are mandatory. At least 3, covering common flows.
- Per-subcommand help: `mood deploy --help`. Don't dump the entire CLI's help on every subcommand.

## Distribution

- Published to internal Azure Artifacts feed (and public npm for commercial accelerators).
- Tagged `latest` on every release.
- Bundled to a single file via `tsup` or `esbuild` so users don't pay install-time dependency resolution.
- `engines.node >= 20` declared.

## Telemetry

- Use `_shared/telemetry`: an anonymous event for command name, success/failure, duration. No arguments, no user data.
- Default ON for internal use (the consultancy's dev environment); default OFF for commercial use until the user opts in at first run.

## Anti-patterns

- A CLI that requires stdin to be a TTY when used in CI (CI failures are the worst kind).
- A CLI that prints its banner on every invocation (annoying in scripts; banner only on `--help` or `version`).
- A CLI that creates files outside the cwd without warning.
- A CLI that asks "Are you sure? (y/N)" twice for the same action.
- A CLI that uses positional arguments where flags would be clearer (`mood new my-project js postgres production` vs. `mood new my-project --stack=js --db=postgres --env=production`).

## Test patterns

- Snapshot the `--help` output for every subcommand. Catches accidental help drift.
- Run every subcommand against `--dry-run` in tests. Catches arg-parsing regressions.
- For CLIs with side effects, mock the I/O layer in tests; integration test against a temp dir for the real path.
