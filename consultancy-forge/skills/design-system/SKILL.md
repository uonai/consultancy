---
name: design-system
description: Reference for building a modern software design system from a website's brand. Covers Gestalt principles, the strict 4/8/16/32 spacing scale, color/type/elevation tokens, and component primitives. Used by the design-system-architect, ux-designer, ui-designer, and design-lead agents.
---

# Design System Skill

A working consultancy-grade design system, fast.

## Guiding philosophy: Atomic Design

Every component, every screen, every page in this system composes upward through **Atomic Design** (Brad Frost). This is the primary mental model — every designer and engineer working in the system thinks in these levels:

| Level | What it is | Examples |
|---|---|---|
| **Atoms** | Smallest indivisible UI primitives. No composition; just tokens applied to a single HTML element. | Button, Input, Label, Badge, Icon, Avatar, Spinner, Divider, Link, Tag |
| **Molecules** | Small groups of atoms that function together as a single unit. | SearchField (Input + Button + Icon), FormField (Label + Input + HelpText + ErrorText), ButtonGroup, Breadcrumb, Pagination, Toast, Tooltip |
| **Organisms** | Distinct sections of the interface composed of molecules and atoms. Carry meaningful UI roles. | Header (Logo + Nav + UserMenu), Sidebar, DataTable (Toolbar + Rows + Pagination), Modal, Form (multiple FormFields + ButtonGroup), Card, EmptyState, NavRail |
| **Templates** | Page-level layouts that arrange organisms into a structure. No real content yet — placeholders. | DashboardTemplate, DetailTemplate, FormTemplate, AuthTemplate, EmptyTemplate |
| **Pages** | Specific instances of templates with real content drawn from the consultancy's actual services. | The actual screens in `mocks/<tool-slug>/01-empty.html`, `02-input-form.html`, etc. |

**Composition rules:**
- Atoms never depend on other atoms.
- Molecules compose only atoms (and tokens).
- Organisms compose molecules and atoms.
- Templates compose organisms.
- Pages are templates with real content swapped in.
- Never reach down past the next level (a page should not import an atom directly when an organism would do).

**Why this matters:**
- Mocks become composable from the start; the implementer's React components mirror the same hierarchy.
- Every tool in the suite reuses the same molecules and organisms — no per-tool reinvention.
- A new screen is mostly assembly: pick a template, drop in organisms, populate with content.
- Design-lead audits become structural ("does this organism exist?") rather than vibe-based.

**Component naming convention** (carries through into the implementer's React code):
- Atoms: simple noun (`Button`, `Input`)
- Molecules: composed noun (`SearchField`, `FormField`)
- Organisms: domain noun + role (`AppHeader`, `ProposalDataTable`, `KickoffEmptyState`)
- Templates: page-shape noun + `Template` suffix (`DashboardTemplate`, `DetailTemplate`)

The design-system-architect produces the **atom + molecule + organism roster** in `design-system.md`. The ui-designer composes pages by referencing these by name in `design-notes.md`. The implementer scaffolds the `components/` folder in atomic order:

```
apps/web/src/components/
├── atoms/         # Button.tsx, Input.tsx, Icon.tsx, Badge.tsx, ...
├── molecules/     # SearchField.tsx, FormField.tsx, Breadcrumb.tsx, ...
├── organisms/     # AppHeader.tsx, DataTable.tsx, Modal.tsx, ...
└── templates/     # DashboardTemplate.tsx, DetailTemplate.tsx, ...
```

## The non-negotiables

1. **Spacing scale**: only `4, 8, 12, 16, 24, 32, 48, 64, 96` px. No 10, no 20, no 25. `gap`, `padding`, `margin` all conform. `grep` your own output to verify.
2. **Brand fidelity**: the consultancy's actual logo, primary color, and font families come from `.forge/01-crawl/brand-tokens.json` and `assets/`. Do not invent a new identity — adopt theirs and harden it for software UI use.
3. **No emojis. Use a real icon library.** Use the library detected on the consultancy's site (when permissively licensed) or default to **Lucide** (MIT, 1100+ icons, `lucide-react` for React). Every visual symbol — status, navigation, action, decoration — comes from the library. Reasons: emojis fail accessibility (screen-reader inconsistency), internationalization (regional variants), and brand consistency (font-family-dependent rendering).
4. **One primary action per screen.** It is the most visually-dominant element after the headline.
5. **Real content, not lorem.** Every mock uses content drawn from the consultancy's actual services (`.forge/01-crawl/services-index.md`).
6. **Empty states are designed first.** A loading or empty UI is not a degraded version of the populated one — it has its own composition.

## Gestalt principles, applied

- **Proximity**: group related items by spacing. Related items at `--space-2` (8) or `--space-3` (12); unrelated at `--space-5` (24) or more.
- **Similarity**: variants of the same component look like each other. Don't change two visual properties to signal one variant; change one.
- **Continuity**: align everything to the column grid. The eye should be able to draw a straight line through the page without obstacles.
- **Closure**: cards/containers communicate boundaries with elevation or a single neutral border, never both.
- **Figure/ground**: surface elevation increases with importance. App shell `--shadow-1`, cards `--shadow-2`, modals `--shadow-4`.

## Grid system & responsive discipline

| Breakpoint   | Columns | Gutter | Margin  |
|--------------|---------|--------|---------|
| ≥1280 (desk) | 12      | 24     | 32      |
| 768–1279     | 8       | 16     | 24      |
| <768 (mob)   | 4       | 16     | 16      |

**Mobile-first cascade.** Author CSS for mobile first, then layer up with `min-width` queries:

```css
/* base = mobile */
.layout { display: grid; grid-template-columns: 1fr; gap: var(--space-4); }

@media (min-width: 768px) {
  .layout { grid-template-columns: repeat(2, 1fr); gap: var(--space-5); }
}

@media (min-width: 1280px) {
  .layout { grid-template-columns: repeat(3, 1fr); gap: var(--space-6); }
}
```

`max-width` queries are a code smell — they signal desktop-first thinking. Use them only for narrow exceptions (e.g., a print stylesheet).

**Mobile rules** every mock must observe:
- Viewport meta: `<meta name="viewport" content="width=device-width, initial-scale=1" />`
- Touch targets ≥ 44px on every interactive element
- Stack, don't squish — desktop multi-column collapses to single column on mobile
- Mobile navigation: top bar (logo + hamburger) plus bottom nav OR slide-in drawer; never a shrunk sidebar
- Modals become full-screen sheets on mobile (slide-up or full overlay)
- Body text ≥ 16px on mobile (do not shrink); headings scale down (H1 48→30, H2 36→24, H3 30→20)
- Forms full-width on mobile, labels above inputs
- Sticky primary action on long forms so the user never scrolls back to act
- Tables become stacked card lists or horizontal-scroll containers (with visible affordance), never tiny illegible grids

CSS:
```css
.container {
  max-width: 1200px;
  margin-inline: auto;
  padding-inline: var(--space-6);
}
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-5);
}
```

## Color discipline

- **Primary**: brand color from the website. Used for CTAs and key highlights only — not headers, not body, not borders.
- **Neutral ramp**: 11 stops, perceptually uniform. Use OKLCH if the toolchain supports it; otherwise even L steps in HSL.
- **Semantic**: `success` (green), `warning` (amber), `danger` (red), `info` (blue). Never reuse the brand color for these.
- **Contrast**: body text vs background ≥ 4.5:1, large text ≥ 3:1, UI elements (focus rings, borders) ≥ 3:1. Verify with WCAG math, not eyeballs.

## Typography

- One body family, one heading family. Two max.
- Type scale: `12, 14, 16, 18, 20, 24, 30, 36, 48, 60` (1.250 ratio, rounded). Body 16, default heading 24.
- Line heights: 1.5 body, 1.2 heading, 1.3 small text.
- Weights: 400 body, 500 emphasis, 600 headings, 700 only for marketing-style hero copy.

## Elevation

Subtle, low-blur. No "fluffy" shadows. Use color (`rgb(0 0 0 / 0.04)` baseline) plus a hint of vertical offset.

```css
--shadow-1: 0 1px 2px rgb(0 0 0 / 0.04);
--shadow-2: 0 2px 4px rgb(0 0 0 / 0.06);
--shadow-3: 0 4px 12px rgb(0 0 0 / 0.08);
--shadow-4: 0 12px 24px rgb(0 0 0 / 0.10);
```

## Motion

- 100ms for state changes (hover, press)
- 200ms for layout shifts within a screen
- 300ms for cross-screen transitions
- Easing: `cubic-bezier(0.2, 0, 0, 1)` for default. `ease-out` for entering, `ease-in` for exiting.

## Icon system

A real icon library is part of the design system. Default: **Lucide** (`lucide-react`, MIT, 1100+ icons, single 1.5px stroke, framework-agnostic). Adopt the consultancy's existing library if detection in `brand-tokens.json` shows high/medium confidence and the library is permissively licensed.

Tokens (in `tokens.json` under `icons`):

```json
{
  "library": "lucide",
  "package": "lucide-react",
  "default_size": 20,
  "sizes": { "xs": 12, "sm": 16, "md": 20, "lg": 24, "xl": 32 },
  "stroke_width": 1.5,
  "default_color": "currentColor"
}
```

Usage rules:
- Inline-with-text: 16px, vertically centered to text cap-height
- In buttons: 16 (sm button), 20 (default), 24 (lg button)
- Standalone interactive: 24 with 8px padding for a 44px hit area
- Decorative: `aria-hidden="true"`. Meaningful: `aria-label="..."`.
- Never mix outline + filled icons in the same UI. Pick a style across the system.
- Never mix stroke widths. The library's native stroke is the system's stroke.
- For HTML mocks, embed the icon's SVG inline (Lucide icons are at `https://lucide.dev/icons/<name>` — copy the SVG markup, set `width`/`height` from the token, and use `currentColor` for the stroke).
- For React, `import { ChevronRight } from 'lucide-react'` and pass `size={20}` `strokeWidth={1.5}`.

## Functional interactions in mocks

Mocks are not pictures. Every interactive element either works in the static file or is visibly marked pending. Use native HTML primitives first; reach for vanilla JS only when CSS can't do the job.

| Pattern | Native primitive |
|---|---|
| Cross-screen nav | `<a href="<NN>-<screen>.html">` |
| Tabs | CSS `:checked` (hidden radios + adjacent siblings) |
| Modals | `<dialog>` + `showModal()` / `close()` |
| Dropdowns | `<select>` for forms, `<details>` / `<summary>` for non-form |
| Accordions | `<details>` / `<summary>` |
| Tooltips | CSS `:hover`/`:focus` + `aria-describedby` |
| Form submit | `<form action="<next>.html" method="get">` |
| Loading | CSS keyframe spinner + small "→ View example result" link |
| Filter / search | Vanilla JS `input` listener toggling `display:none` on rows |
| Sort | Vanilla JS toggling `aria-sort` and reordering rows |

### Pending-functionality patterns

Anything that can't be made functional in a static mock must be visibly marked. Pick one:

```html
<!-- Pill badge inside the button -->
<button class="btn btn-secondary">
  Generate AI Brief
  <span class="pill pill-pending">Pending</span>
</button>

<!-- Disabled + describedby tooltip -->
<button disabled aria-describedby="tip-1">Send to client</button>
<span role="tooltip" id="tip-1">Wired in the build phase</span>

<!-- Inline status next to the button -->
<button class="btn" disabled>Sync with D365</button>
<small class="text-muted">Pending — connects to D365 in build phase</small>
```

Pending pill styling:
```css
.pill-pending {
  background: var(--color-warning-50);
  color: var(--color-warning-900);
  border-radius: var(--radius-pill);
  padding: 4px 8px;
  font-size: 12px;
  font-weight: 500;
  margin-left: 8px;
}
```

A button with no `href`, no handler, no pending badge, AND no `disabled` is a defect.

### Vanilla JS rules for mocks
- Inline `<script>` at the bottom of the mock
- No imports, no CDN, no build step
- ≤ 50 lines per file
- `addEventListener`, `querySelector`, class toggles only

## Logo handling

The consultancy's logo, captured during `/crawl`, is the visual contract for brand fidelity. Render rules:
- **App shell header**: 28–32px height, top-left, with 16–24px padding around it.
- **Marketing/auth screens**: 40–48px height, more generous padding.
- Always set explicit `width` and `height` to prevent layout shift.
- If `logo-dark.*` was crawled, use it on dark surfaces.
- Include the favicon on every page: `<link rel="icon" href="assets/favicon.ico" />`.
- If no logo was crawled, fall back to the consultancy name in the heading font at 18–20px weight 600 — and flag so a human can supply the asset.

## Component roster (organized by atomic level)

### Atoms
- **Button** — variants `primary | secondary | ghost | danger`, sizes `sm | md | lg`. Disabled = opacity 0.5.
- **Input / Textarea** — shared focus ring (`outline: 2px solid color-mix(in srgb, var(--color-primary) 40%, transparent)`).
- **Select** — native `<select>` styled to match.
- **Checkbox / Radio / Switch** — 16px visual, 44px min hit area on mobile.
- **Label** — text element bound to inputs via `for=`.
- **Badge / Tag / Pill** — small status carriers.
- **Avatar** — circle, sizes 24/32/40/48. Initials fallback.
- **Icon** — wrapper around the chosen icon library. Sizes 12/16/20/24/32.
- **Spinner** — CSS-keyframe loading indicator.
- **Divider** — horizontal or vertical 1px line at `--color-neutral-200`.
- **Link** — text link with underline-on-hover.

### Molecules
- **FormField** — Label + Input/Textarea/Select + optional HelpText + optional ErrorText.
- **SearchField** — Input + leading Icon + clear Button.
- **ButtonGroup** — segmented Button row sharing a state.
- **Breadcrumb** — Links + Dividers.
- **Pagination** — Buttons + page indicator.
- **Tooltip** — trigger + popup, 200ms delay.
- **Toast** — Icon + text + dismiss Button. Bottom-right desktop, top mobile. Auto-dismiss 4s.
- **Tabs** — underline style. ARIA-compliant tabs molecule.
- **Disclosure** — `<details>`/`<summary>`-based.
- **Stat** — Label + big number + optional trend Badge.

### Organisms
- **AppHeader** — Logo (real captured) + primary nav + UserMenu.
- **AppSidebar / NavRail** — vertical nav. 64 collapsed / 240 expanded. Icons 20px, labels 14px.
- **DataTable** — Toolbar (filters + actions) + Rows (with sortable headers) + Pagination. Zebra striping at `--color-neutral-50`. Sticky header.
- **Card** — `--shadow-2`, `--radius-md`, padding `--space-5`. May contain Stats, FormFields, etc.
- **Modal** — `<dialog>` element. `--shadow-4`, `--radius-lg`. Full-screen sheet on mobile.
- **Form** — multiple FormFields + ButtonGroup + optional inline error / success state.
- **EmptyState** — deliberate composition: Icon + Headline + body + primary action. Not just centered text.
- **Toolbar** — dense (32px), used inside containers not at page edges.
- **Skeleton** — shape-matched loading placeholder for any organism.

### Templates
- **DashboardTemplate** — AppHeader + AppSidebar + main content slot for Stats + DataTable.
- **DetailTemplate** — AppHeader + Breadcrumb + content slot + sidebar metadata slot.
- **FormTemplate** — AppHeader + Breadcrumb + Form + sticky primary-action bar on mobile.
- **AuthTemplate** — full-bleed Logo + centered Form. No AppHeader.
- **EmptyTemplate** — AppHeader + EmptyState centered.

Pages are concrete instances of templates with real content from `.forge/01-crawl/services-index.md`.

## Mock checklist (per screen)

- [ ] Imports `tokens.css`, no hard-coded colors
- [ ] All numeric spacing in {4, 8, 12, 16, 24, 32, 48, 64, 96}
- [ ] One unambiguous primary action
- [ ] Visible focus ring on every interactive element
- [ ] Empty / loading / error states present (one of these per tool, not necessarily per screen)
- [ ] Real content
- [ ] Mobile media query at ≤767px
- [ ] design-notes.md cites Gestalt principle(s) used
