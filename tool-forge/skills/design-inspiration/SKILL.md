---
name: design-inspiration
description: How to extract and adopt the design *language* of a reference site (Linear, Stripe, Notion, Vercel, Figma, Arc, etc.) without copying its identity. Used by the inspiration-crawler and design-system-architect agents in tool-forge.
---

# Design Inspiration Skill

When a user says "design it like Linear" they don't mean *use Linear's logo and purple color*. They mean *adopt the discipline, restraint, and tempo that make Linear feel the way it does*. This skill encodes how to extract the right things and leave the wrong things alone.

## What to take

These are the patterns worth adopting from any well-designed reference site:

### 1. Spacing rhythm
The recurring spacing values reveal the underlying scale. Most well-designed sites use a base-4 or base-8 system. Identify which one and how dense or generous the application of it is.

- Linear: tight, dense, base-4. Lots of 8/12/16 in close proximity.
- Stripe: comfortable, base-4 with strong reliance on 16/24 for content rhythm.
- Notion: generous, base-8 with a strong vertical rhythm at 32/48.
- Arc: extremely tight on chrome, generous on content.

### 2. Type ratio and weight choices
The heading-to-body ratio (visual scale) and the weight choices tell you the typographic personality.

- Linear: low ratio (1.2–1.25), 500/600 weights, sentence-case headings, monospace accent.
- Stripe: medium ratio (1.333), 500/700, title-case headings, sans throughout.
- Notion: high ratio (1.414), 600/700, sentence-case, occasional serif accent.

### 3. Color discipline
*How much* color, not *which* color. The discipline is the pattern.

- Restrained palettes (one brand color, mostly neutrals): Linear, Notion, Stripe.
- Generous palettes (multiple saturated colors used distinctively): Figma, Loom.
- Where the color appears: CTAs only? Distributed? Tied to content categories?

### 4. Component shape philosophy
Corner radius philosophy is a strong identity cue.

- Sharp (0–4px): Stripe, Vercel.
- Soft (8–12px): Linear, Notion, Arc.
- Pill (9999px) for actions: Stripe CTAs, Linear pills.
- Mixed (sharp containers, soft inputs): common in modern productivity tools.

### 5. Elevation philosophy
Flat / layered / dramatic.

- Flat-with-borders: Linear, Notion (depth via 1px borders, almost no shadow).
- Layered-soft-shadow: Stripe, Vercel (subtle shadows for hierarchy).
- Dramatic shadow: rare in modern productivity UI; common in marketing.

### 6. Motion character
Snappy, smooth, dramatic, or absent.

- Snappy (100–150ms, ease-out): Linear, Arc.
- Smooth (200–300ms, custom easing): Stripe, Notion.
- Dramatic (400ms+, multi-stage): Apple marketing, some agency sites.
- Absent (no transitions): some developer-tool defaults.

### 7. Voice cues
Copy character is part of design language.

- Terse, sentence-case: Linear, Arc.
- Explanatory, sentence-case: Stripe, Notion.
- Marketing-loud, title-case: most enterprise SaaS.

## What to leave behind

Never adopt these from a reference site:

- **Logo / wordmark / icon system** — these belong to the reference site's brand, not yours.
- **Exact color values** — borrowing the inspiration's primary color is brand confusion. Use the *level of saturation and the color discipline*, not the hue.
- **Exact font choices** — adopt the *weight distribution and ratio*, but the family stays whatever the client's brand uses.
- **Specific copy patterns or microcopy** — the inspiration's onboarding tour copy is not yours to lift.
- **Distinctive UI patterns that are signature features** — Linear's keyboard command palette, Stripe's stairstep onboarding, Notion's slash-menu — these are *theirs*. Adopt the spirit (keyboard-first, progressive disclosure, etc.) without cloning the artifact.

## How to apply

When the design-system-architect adopts inspiration patterns, the rule of thumb is:

> The design system's **structural decisions** (spacing, ratio, radius, elevation, motion) follow the inspiration. The design system's **identity decisions** (logo, primary color, font family, voice) follow the client.

A test you can apply: if a stranger looked at the final design system mock and the client's existing website side by side, they should think "these belong to the same company." If they looked at the design system mock and the inspiration site side by side, they should think "these have similar discipline."

## Documenting the choice

In `design-system.md`, the architect should write:

```
## Design language adopted: <inspiration name>

Patterns adopted:
- Spacing: <density choice> — leaning on <which scale values>
- Type: <ratio> with <weight distribution>
- Radius: <philosophy>
- Elevation: <philosophy>
- Motion: <character>
- Voice: <character>

Patterns NOT adopted (and why):
- <inspiration's distinctive feature>: not adopted because <reason — usually "that's their signature, not ours">
```

This documentation is the design lead's checklist at review time. It also gives downstream engineers a written reference for *why* the system feels the way it does.
