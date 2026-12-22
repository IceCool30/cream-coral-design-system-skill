# Cream Coral Design System

A general design system skill. Cream ground, ink text, coral main action,
lime, lavender and peach accents, Inter type, floating white cards and pill
shapes.

It belongs to no single project. Load it on any project that should carry
this feel. The host project keeps its own name, logo and content.

## Files

- `SKILL.md`. The skill itself. Colours, type, shape, layout patterns,
  components, states, accessibility, logo rules and copy rules.
- `tokens.css`. CSS variables and core component styles. Import it, or copy
  the variables into your own stylesheet.
- `tokens.json`. The same values as data, for Tailwind, React Native or any
  build tool.

## How to use

1. Point your agent or developer at `SKILL.md` before any design or front
   end work.
2. Build from the token values. Do not hard-code near colours or new radii.
3. One coral button per screen. Lime means selected. Flat colour only,
   Inter only.
4. Use the host project's own logo, at 120px wide or more, never recoloured
   or stretched.

## The system in one line

Cream carries the page, white carries cards, ink carries text, coral means
act now.

Motion is persistent and optimized: reveal 420ms, hero 520ms, stagger 35ms capped at index 4, rise 12px, fast 140ms, base 220ms, image hover 350ms, ease cubic-bezier(0.23,1,0.32,1), ease-out cubic-bezier(0.16,1,0.3,1). Reveals replay on scroll up and down, entry-only transition with instant offscreen exit, one IntersectionObserver plus one MutationObserver, skip redundant writes, will-change animating only, no shadow transition, transform/opacity only, no CLS, reduced-motion and no-JS content visible. See SKILL.md motion section and motion tokens.
