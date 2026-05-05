---
name: design-system
description: Reference for building a modern software design system from a website's brand. Covers Gestalt principles, the strict 4/8/16/32 spacing scale, color/type/elevation tokens, and component primitives. Used by the design-system-architect, ux-designer, ui-designer, and design-lead agents.
---

# Design System Skill

A working consultancy-grade design system, fast.

## Guiding philosophy: Atomic Design

Every component, every screen composes upward through **Atomic Design** (Brad Frost):

| Level | What it is | Examples |
|---|---|---|
| **Atoms** | Indivisible primitives. One HTML element + tokens. | Button, Input, Label, Icon, Badge, Avatar, Spinner |
| **Molecules** | Small atom groups acting as one unit. | FormField, SearchField, Breadcrumb, Toast, Tabs |
| **Organisms** | Distinct sections composed of molecules + atoms. | AppHeader, DataTable, Modal, Form, Card, EmptyState |
| **Templates** | Page layouts arranging organisms. No content yet. | DashboardTemplate, DetailTemplate, FormTemplate |
| **Pages** | Templates filled with real content from the crawl. | The actual screen mocks |

**Composition rules:**
- Atoms never depend on other atoms
- Molecules compose only atoms + tokens
- Organisms compose molecules + atoms
- Templates compose organisms
- Pages = templates with real content
- Never reach down past the next level

The design-system-architect produces the atomic roster. The ui-designer composes pages by referencing organisms by name. The implementer scaffolds:

```
apps/web/src/components/
├── atoms/         # Button.tsx, Input.tsx, Icon.tsx, ...
├── molecules/     # FormField.tsx, SearchField.tsx, Breadcrumb.tsx, ...
├── organisms/     # AppHeader.tsx, DataTable.tsx, Modal.tsx, ...
└── templates/     # DashboardTemplate.tsx, DetailTemplate.tsx, ...
```

## The non-negotiables

1. **Spacing scale**: only `4, 8, 12, 16, 24, 32, 48, 64, 96` px. No 10, no 20, no 25. `gap`, `padding`, `margin` all conform. `grep` your own output to verify.
2. **Brand fidelity**: the client's actual logo, primary color, and font families come from `.forge-tool/01-crawl/client/brand-tokens.json` and `assets/`. Do not invent a new identity — adopt theirs and harden it for software UI use.
3. **No emojis. Use a real icon library.** Use the library detected on the client's site (when permissively licensed) or default to **Lucide** (MIT, 1100+ icons, `lucide-react` for React). Every visual symbol comes from the library. Reasons: emojis fail accessibility (screen-reader inconsistency), internationalization (regional variants), and brand consistency (font-family-dependent rendering).
4. **One primary action per screen.** It is the most visually-dominant element after the headline.
5. **Real content, not lorem.** Every mock uses content drawn from the client's actual offerings (`client/summary.md`).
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

**Mobile-first cascade.** Author CSS for mobile first, then layer up with `min-width` queries. `max-width` queries signal desktop-first thinking; avoid them.

**Mobile rules** every mock must observe:
- Viewport meta: `<meta name="viewport" content="width=device-width, initial-scale=1" />`
- Touch targets ≥ 44px on every interactive element
- Stack, don't squish — desktop multi-column collapses to single column on mobile
- Mobile nav: top bar + hamburger / bottom nav / slide-in drawer; never a shrunk sidebar
- Modals → full-screen sheets on mobile
- Body ≥ 16px on mobile (do not shrink); H1 48→30, H2 36→24, H3 30→20
- Forms full-width on mobile, labels above inputs
- Sticky primary action on long forms
- Tables → stacked cards or horizontal-scroll containers with visible affordance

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

A real icon library is part of the design system. Default: **Lucide** (`lucide-react`, MIT, 1100+ icons, 1.5px stroke). Adopt the client's existing library if detection in `brand-tokens.json` shows high/medium confidence and the library is permissively licensed.

Tokens (under `icons` in `tokens.json`):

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
- In buttons: 16 (sm), 20 (default), 24 (lg)
- Standalone interactive: 24 with 8px padding (44px hit area)
- Decorative: `aria-hidden="true"`. Meaningful: `aria-label="..."`.
- Never mix outline + filled icons; pick one style across the system.
- Never mix stroke widths.
- For HTML mocks, embed icon SVGs inline (Lucide markup at `https://lucide.dev/icons/<name>`).
- For React, `import { ChevronRight } from 'lucide-react'`; pass `size={20}` `strokeWidth={1.5}`.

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

### Pending-functionality
Buttons that can't be functional must be visibly marked: pending pill in label, `disabled` + tooltip, or inline status note. A button with none of those is a defect.

### Vanilla JS rules
Inline `<script>` at the bottom; no imports/CDN/build; ≤50 lines per mock.

## Logo handling

The client's logo, captured during `/crawl`, is the visual contract for brand fidelity. Render rules:
- **App shell header**: 28–32px height, top-left, with 16–24px padding around it.
- **Marketing/auth screens**: 40–48px height, more generous padding.
- Always set explicit `width` and `height` to prevent layout shift.
- If `logo-dark.*` was crawled, use it on dark surfaces; otherwise the light version with no filters.
- Include the favicon: `<link rel="icon" href="assets/favicon.ico" />` on every page.
- If no logo was crawled, fall back to the client name in the heading font at 18–20px weight 600 — and flag this so a human can supply the asset.

## Component primitives roster

A real design system has these and not more:

- **Button**: variants `primary | secondary | ghost | danger`, sizes `sm | md | lg`. Disabled state is opacity 0.5, not a different color.
- **Input / Textarea / Select**: shared focus ring (`outline: 2px solid color-mix(in srgb, var(--color-primary) 40%, transparent)`).
- **Checkbox / Radio / Switch**: 16px hit target minimum 44px.
- **Card**: `--shadow-2`, `--radius-md`, padding `--space-5`.
- **Modal**: `--shadow-4`, `--radius-lg`, max-width responsive.
- **Toast**: bottom-right desktop, top mobile. Auto-dismiss 4s default.
- **Tabs**: underline style, never full-pill.
- **Table**: zebra optional but at `--color-neutral-50` not 100. Sticky header.
- **Badge**: pill, semantic colors with reduced-saturation backgrounds.
- **Avatar**: circle, sizes 24/32/40/48. Initials fallback.
- **Tooltip**: 200ms delay, `--shadow-3`.
- **EmptyState**: a deliberate composition, not just centered text.
- **Skeleton**: matches the shape of the content it replaces, not generic rectangles.
- **Toolbar**: dense (32px height), used inside containers not at page edges.
- **NavRail**: 64px collapsed, 240px expanded. Icons at 20px, labels at 14px.

## Mock checklist (per screen)

- [ ] Imports `tokens.css`, no hard-coded colors
- [ ] All numeric spacing in {4, 8, 12, 16, 24, 32, 48, 64, 96}
- [ ] One unambiguous primary action
- [ ] Visible focus ring on every interactive element
- [ ] Empty / loading / error states present (one of these per tool, not necessarily per screen)
- [ ] Real content
- [ ] Mobile media query at ≤767px
- [ ] design-notes.md cites Gestalt principle(s) used
