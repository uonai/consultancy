---
name: engineering-aesthetic
description: Visual aesthetic for internal engineering web tools — dense layouts, monospace where appropriate, dark mode default, low chrome. Different from a marketing or productivity-tool aesthetic. Used by interface-designer when an accelerator's type is web-tool.
---

# Engineering Aesthetic Skill

Engineering web tools have different aesthetic requirements than marketing sites or consumer SaaS. Engineers spend hours in these tools; the design should respect that.

## Guiding philosophy: Atomic Design (engineering edition)

Engineering web tools compose upward through **Atomic Design** (Brad Frost), the same as consumer/business UIs but with a denser, more functional roster:

| Level | Engineering examples |
|---|---|
| **Atoms** | Button, Input, Code (monospace inline), Kbd (keyboard key), Badge, StatusDot, Icon, Spinner, Divider |
| **Molecules** | FormField, SearchField, FilterChip, CommandPaletteItem, KeyboardShortcut (Kbd + label), LogLine (StatusDot + timestamp + monospace text), Breadcrumb, Pagination |
| **Organisms** | AppHeader (compact wordmark + global search + user menu), NavRail (collapsed 48 / expanded 220), DataTable (dense rows, sortable, sticky header), CommandPalette (Cmd+K), LogStream (LogLine list with virtual scroll), Form, EmptyState, ConfigEditor |
| **Templates** | ConsoleTemplate (NavRail + DataTable + DetailDrawer), DashboardTemplate (Stats grid + LogStream), AuthTemplate, EmptyTemplate |
| **Pages** | Concrete screens drawn from the consultancy's actual delivery patterns |

**Composition rules** are the same — atoms don't depend on atoms; molecules compose only atoms; organisms compose molecules + atoms; templates compose organisms; pages = templates with real content.

**Why this matters for engineering tools:** the same engineer probably uses 5–10 internal tools per day. Sharing the atomic vocabulary across the suite means one mental model — they learn the FilterChip molecule once and recognize it everywhere.

The implementer scaffolds web-tool packages with:
```
packages/<slug>/src/components/
├── atoms/
├── molecules/
├── organisms/
└── templates/
```

CLI / library / generator / template-repo accelerators don't have a UI surface, so the atomic hierarchy doesn't apply to them — but the design-system-architect's atomic roster carries straight into any web-tool accelerator in the suite.

## Core principles

1. **Dense by default.** Engineers want to see more, not less. Lean on 8/12/16 spacing more than 24/32/48. White space is fine, but generous white space wastes attention.
2. **Dark mode default.** Most engineers run dark IDEs and dark terminals. The web tool that matches their environment gets used; the bright white one gets a 25% trust deduction.
3. **Monospace where it carries information.** Code, file paths, IDs, timestamps, version numbers, hashes. Don't monospace headings or marketing copy.
4. **Low chrome.** Minimize borders, shadows, gradients, animation. The data is the product.
5. **Information density is a feature.** A dashboard that fits on one screen beats one that requires scrolling. Tables with smaller row heights, smaller text where appropriate.

## Spacing

- Tighten the scale. While the suite-wide rule is `4, 8, 12, 16, 24, 32, 48, 64, 96`, engineering tools should lean on `8, 12, 16, 24` with sparing use of 32+.
- Table row height: 28–32px (vs. 40–48px in consumer SaaS).
- Form field height: 32px standard (vs. 40px in consumer SaaS).
- Vertical rhythm in dashboards: 8px or 12px between cards, not 24+.

## Typography

- Body: 13px or 14px (vs. 16px in consumer SaaS). The information density is worth the smaller text. Line-height 1.5.
- Headings: small. Section headings 14–16px. Page headings 18–20px. Don't overdo hero typography.
- Monospace family: JetBrains Mono, Berkeley Mono, IBM Plex Mono, or system monospace. Use for: IDs, hashes, timestamps, code, paths, version strings.
- Numeric tabular: use the OpenType `tnum` feature so columns of numbers align. `font-variant-numeric: tabular-nums`.

## Color

- Dark default with explicit light mode opt-in.
- Background: near-black (e.g., `#0a0a0a` to `#141414`), not pure black. Pure black is too hard on the eyes.
- Surface (cards, modals): a step lighter (`#1a1a1a` to `#1f1f1f`).
- Text: not pure white (`#fafafa` to `#f0f0f0`), with secondary text at 60–70% opacity.
- Brand accent: used sparingly. Only on primary CTAs and active states. The rest of the UI is neutral.
- Semantic colors: muted versions of standard semantics. `#5fa372` not `#22c55e` for success, `#d4a73e` not `#f59e0b` for warning. Saturated greens and yellows feel cheap on dark.

## Layout

- 12-column grid still applies, but engineering tools often use 16-column (denser).
- Sidebars are common: persistent nav rail (collapsed 48px / expanded 220px). Most actions are reachable without leaving keyboard reach.
- Top bar: minimal. Logo + active context + user menu. Don't pack the top bar with marketing-style nav links.
- Page width: full-width is fine for tables and dashboards. Cap at 1400–1600px for forms and content.

## Interaction

- Snappy. 100–150ms on hover/active transitions. No 300ms eases.
- Focus rings always visible. Engineers use keyboards.
- Shortcuts. Add a `?` shortcut overlay listing all keyboard bindings for the page. Implement Cmd+K command palette where the tool has more than ~5 routes.
- Loading states: skeletons are fine, but a 100ms+ visible spinner is frustrating. Optimistically render or use route-level prefetch.

## Components

- Buttons: 32px height, 12–16px horizontal padding. Primary, secondary, ghost, danger. No oversized rounded "tactile" buttons.
- Inputs: 32px height. 1px border, no shadow.
- Tables: zebra striping subtle (`color-neutral-100` on dark, `color-neutral-50` on light). Sticky headers. Sort indicators built in.
- Code blocks: fenced, monospace, syntax-highlighted (Shiki, Highlight.js). Copy button on hover, top-right.
- Status badges: small, pill, monospace if it's an ID or status code, not all-caps unless truly a constant.

## Icon library

Engineering tools use a real icon library. Default: **Tabler Icons** (`@tabler/icons-react`, MIT, 4000+ icons, 1.5px stroke — perfect match for dense engineering UIs). Lucide is the alternative when Tabler doesn't have what you need or when matching a parent brand. Detection from the consultancy's existing tools (in `tech-stack.md`) overrides the default if the library is permissive.

Usage:
- 16px inline-with-text, 20px in buttons, 24px standalone
- 1.5px stroke; never mix stroke widths
- Never mix outline + filled icons in the same UI
- `aria-hidden="true"` for decorative; `aria-label="..."` for meaningful
- Never use emoji characters as substitutes for icons. Engineering CLIs and web tools must work in restricted terminal/CI environments where emoji rendering is unreliable.

## Logo handling

If the consultancy's logo is available at `.forge-tech/01-crawl/assets/logo.*`, copy it into the web tool and render in the top-left header at 24–28px height (smaller than consumer SaaS — engineering UIs use a small mark, not a hero logo). If no logo is available, render the consultancy name in the monospace heading font at 14–16px weight 600. Always include the favicon.

## CLI status output (no emoji)

Engineering CLIs use plain ASCII status labels, never emojis:

```
OK   2 packages built
FAIL contract test failed in @consultancy/connectors
WARN deprecated flag --legacy used
```

Or unicode box-drawing where it carries hierarchical meaning (`├─`, `└─`, `│`). Color via ANSI escapes when the terminal supports it (green for OK, red for FAIL, yellow for WARN). Never `✅` / `❌` / `⚠️` — they break in Windows cmd, log aggregators, CI dashboards, and screen readers.

## Dark/light implementation

- CSS variables under `[data-theme="dark"]` (default) and `[data-theme="light"]`. User toggle persisted in localStorage.
- Respect `prefers-color-scheme: light` only as a one-time initial guess; don't override the user's explicit toggle.

## Voice

- Sentence-case headings. "Recent deployments" not "Recent Deployments".
- Terse copy. "No data" not "It looks like there's nothing here yet."
- Show numbers, not adjectives. "1,243 events in 24h" not "lots of events recently".
- Use technical terms. Engineers want to read "pod", "container", "tenant ID", "scope" — not their friendlier translations.

## Anti-patterns

- Hero sections on internal engineering tools. There's no marketing job to do — go straight to data.
- Onboarding modals on every visit. Show once; let engineers dismiss permanently.
- Animations on data updates. A live chart can update without a wave-on animation; the wave is just delay.
- Tooltips for things you could label inline. If a column needs a tooltip to be understood, rename the column.
- Iconography that doesn't carry meaning. An "edit" icon next to "Edit" text is decoration, not information.

## When to break the rules

- A web tool that's commercial-facing and aimed at non-engineer buyers (e.g., a billing portal in the suite) can use a friendlier aesthetic.
- A first-run setup wizard can be roomier and more illustrated than the daily-use UI.
- A marketing landing page that links to the tool is not bound by these rules.

The aesthetic applies to *daily-use engineering UI*, not every screen the suite ever ships.
