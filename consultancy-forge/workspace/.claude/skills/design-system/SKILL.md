---
name: design-system
description: Reference for building a modern software design system from a website's brand. Covers Gestalt principles, the strict 4/8/16/32 spacing scale, color/type/elevation tokens, and component primitives. Used by the design-system-architect, ux-designer, ui-designer, and design-lead agents.
---

# Design System Skill

A working consultancy-grade design system, fast.

## The non-negotiables

1. **Spacing scale**: only `4, 8, 12, 16, 24, 32, 48, 64, 96` px. No 10, no 20, no 25. `gap`, `padding`, `margin` all conform. `grep` your own output to verify.
2. **Brand fidelity**: the consultancy's actual logo, primary color, and font families come from `.forge/01-crawl/brand-tokens.json` and `assets/`. Do not invent a new identity — adopt theirs and harden it for software UI use.
3. **One primary action per screen.** It is the most visually-dominant element after the headline.
4. **Real content, not lorem.** Every mock uses content drawn from the consultancy's actual services (`.forge/01-crawl/services-index.md`).
5. **Empty states are designed first.** A loading or empty UI is not a degraded version of the populated one — it has its own composition.

## Gestalt principles, applied

- **Proximity**: group related items by spacing. Related items at `--space-2` (8) or `--space-3` (12); unrelated at `--space-5` (24) or more.
- **Similarity**: variants of the same component look like each other. Don't change two visual properties to signal one variant; change one.
- **Continuity**: align everything to the column grid. The eye should be able to draw a straight line through the page without obstacles.
- **Closure**: cards/containers communicate boundaries with elevation or a single neutral border, never both.
- **Figure/ground**: surface elevation increases with importance. App shell `--shadow-1`, cards `--shadow-2`, modals `--shadow-4`.

## Grid system

| Breakpoint   | Columns | Gutter | Margin  |
|--------------|---------|--------|---------|
| ≥1280 (desk) | 12      | 24     | 32      |
| 768–1279     | 8       | 16     | 24      |
| <768 (mob)   | 4       | 16     | 16      |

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
