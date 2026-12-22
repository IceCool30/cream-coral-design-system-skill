---
name: cream-coral-design-system
description: General design system skill. Cream ground, ink text, coral main action, lime, lavender and peach accents, Inter type, floating white cards and pill shapes. Load it for any project, page, screen or visual that should carry this feel.
---

# Cream Coral Design System

A general design system. It belongs to no single project. Load it on any
project and build from its values. The host project keeps its own name, logo
and content. This skill supplies the look, layout and rules only.

Build from `tokens.css` or `tokens.json` beside this file. Do not hard-code
near colours or new radii.

## Colours

- Cream `#FFF8EE`. Page background. Warm, calm, human.
- Ink `#171412`. Main text and strong buttons.
- Coral `#FF5C38`. Main action colour. One coral button per screen.
- Coral hover `#E84A2B`. The one derived value, for the hover state.
- Lime `#C6F24E`. Energy and selection. Selected cards, chips, text on ink
  buttons.
- Lavender `#D9CFFF`. Soft accent. Chips and background shapes.
- Peach `#FFE4D3`. Soft accent. Chips and background shapes.
- White `#FFFFFF`. Floating cards.
- Muted `#6B635C`. Secondary text.
- Line `#E8E0D3`. Warm borders.

Colour balance: cream carries the page, white carries cards, ink carries
text. Coral is rare and means act now. Lime, lavender and peach are accents
in chips, shapes and selection, never large text blocks. Background shapes
stay soft and clipped at frame edges, never behind form text.

Do not drift to navy, indigo, teal or amber. No navy panels, no blue links,
no grey backgrounds, no sharp square cards.

## Type

Inter throughout. No other font.

- Display: Extra Bold, 64. Big headline.
- H1: Extra Bold, 34. Card title.
- H2: Bold, 21. Section heads.
- Body: Regular, 16 to 19.
- Body small: Regular, 14.
- Label: Semi Bold, 12, uppercase in forms.
- Button: Bold, 16.
- Chip: Semi Bold, 13.

## Shape

- Floating white cards on cream, radius 32, warm line border.
- Pill buttons, pill toggles, pill chips. Radius 999.
- Choice cards radius 18. Inputs radius 14.
- Flat colour only. No gradients on buttons, cards or backgrounds.

## Layout patterns

- Header: host project logo top left, a quiet help or secondary pill top
  right.
- Hero or auth screen: big headline left, supporting line under it, chips
  below that, a people or trust row, then the form or action card on the
  right where it fits.
- Chips rotate lime, peach, lavender and white. Ink text always.
- People row: overlapping initial circles in coral, lime, lavender and peach
  with cream rings. Use real initials from real people, or drop the letters.
- Trust pill: ink fill, white Semi Bold 15, pill radius. Only with a real,
  sourced figure behind it.
- Background shapes: large soft circles in lavender, lime and peach, clipped
  by the frame edge.
- Desktop page padding 64, content max width about 1312. Form or action card
  width 560, padding 56, radius 32.
- Mobile: stack headline first, card full width, 20 page padding, chips wrap,
  buttons full width. Never shrink desktop text to fit. Shorten the order
  instead, so the main action and trust signal land early.
- Spacing steps: 8, 12, 16, 24, 32, 48, 64. Form fields 24 apart. Card
  sections 32 apart.
- One entry system per screen. Do not repeat the same navigation as hero
  chips, popular chips and a category rail. Keep content parity between
  desktop and mobile unless there is a clear reason, stated.

## Components

- Main button: coral fill, white Bold 16 text, height 56, pill radius, arrow
  after the label where it moves forward. One per screen.
- Strong button: ink fill, lime Bold 16 text, height 56, pill radius. It
  must not compete with the coral action. If both appear, one stays quiet.
- Secondary button: white fill, warm line border, ink Semi Bold 14, height
  52, pill radius.
- Input: cream fill, warm line border 1.5, radius 14, height 50, label above
  in Semi Bold 12 uppercase, placeholder muted 14.
- Toggle: cream pill track, ink pill for the active side, white text active,
  muted text inactive.
- Chips: pill, Semi Bold 13, rotate lime, peach, lavender, white. Ink text
  always. Minimum touch height 44.
- Choice cards: radius 18, selected lime, unselected white with warm border.
  Title Bold 15, helper Regular 12. Selected also carries bold title text,
  never colour alone.
- Cards: white, radius 32, warm line border. Keep content tight. No mostly
  empty cards. Align price or action baselines when titles wrap.

## States

- Hover: main button darkens to coral hover, chips lift 1px. No new hue.
- Focus: 2px ink outline with 2px offset. Visible on cream and white.
- Selected: lime fill, ink text. Lime always means selected or energy, never
  error.
- Error: coral border and coral helper text under the field. Layout stays
  still, no shaking.
- Disabled: muted fill, white text, no shadow.
- Loading: keep button size, replace the label with a simple spinner and
  short text.

## Accessibility

- Ink text on cream, white, lime, lavender and peach.
- White on coral is for large bold button text only, never body copy.
- Muted text is for secondary copy at 14 or larger, never essential
  instructions.
- Touch targets at least 44 tall. Chips, buttons and inputs all meet this.
- Never rely on colour alone.

## Logo rules, generalised

Use the host project's own logo. This skill carries no logo of its own.

- Light version on cream and white. Dark version on ink. Monochrome white on
  dark surfaces and as a watermark.
- Clear space around the logo equals half the logo mark height.
- Minimum horizontal logo width 120 on screen. Below that, use the mark
  alone.
- Watermark at 8 to 12 percent opacity, in a corner, never over faces or
  form fields.
- Never recolour, stretch, outline or add shadow to a logo. Never squeeze it
  into a pill or square smaller than the minimum.

## Copy

Short, human, confident. Sentence case. No corporate filler.

- Headlines promise an outcome.
- Buttons say the action.
- No invented counts, ratings, testimonials or guarantees. If a figure is
  not real and sourced, it does not go on the screen.
- Partner or press logos, if the host project has them: normalise heights,
  keep one clean row, monochrome where colour would break the palette.

## Do not

- Do not return to navy panels, indigo buttons, or teal and amber accents.
- Do not add gradients. Flat colour is the system.
- Do not mix in another font. Inter only.
- Do not put more than one coral button on a screen.
- Do not leave dead space in a column while the other column runs long.
  Rebalance the layout instead.

## Motion: persistent, optimized

Animation is continuous and persistent, present on scroll up and scroll down, on every interaction at any time. Not first-visit only, not once-only reveal that disappears after first interaction. Carry this through every page and screen.

- Tokens: fast 140ms, base 220ms, reveal 420ms, hero 520ms, image hover 350ms, stagger 35ms capped at index 4 (max delay 140ms), rise 12px, ease cubic-bezier(0.23,1,0.32,1), ease-out cubic-bezier(0.16,1,0.3,1). Transform and opacity only. No CLS, no layout shift. No heavy animation library by default.
- Persistent reveal: one IntersectionObserver created once for the page (threshold about 0.12), plus one MutationObserver that registers newly added reveal elements with that same observer. Elements animate in every time they enter the viewport, scrolling down or up. Do not unobserve after first reveal. Never create a new observer per element, per list change or per render; disconnect both observers only on teardown.
- Entry-only transition, instant exit: the transition lives only on the entering/in-view state. Reset to the pre-reveal state only when fully offscreen, with no transition, so exit is instant and invisible and re-entry replays cleanly. No flicker while partly visible, no animated fade-out on scroll away.
- Skip redundant writes: track each element's current state and only write class, style or attribute changes when the state actually changes. No repeated class toggles, style writes or delay recalculation for elements already in the target state.
- will-change only while animating: set `will-change: transform, opacity` only for the duration of an animation (for example an `is-animating` class removed on `transitionend`/`transitioncancel`), never permanently on reveal, card or image classes.
- No shadow transition: never transition `box-shadow`. Hover lift is transform only; any shadow change is instant/static, not animated.
- Hero entrance in reading order over 520ms: headline, copy, search/action, trust line, staggered 35ms capped at index 4. Replays on page entry.
- Every interaction answers every time: cards lift 3-4px on hover (base 220ms, transform only, no shadow transition), press feedback (fast 140ms), images scale 1.035 on hover over 350ms, arrows nudge 3px, chips pop scale 0.96 to 1.025 to 1 on selection, drawer slides with backdrop fade (base 220ms), FAQ/accordion smooth (base 220ms), focus transitions visible.
- Content visible by default. Hiding only after JS confirms motion is allowed (gate the hidden pre-reveal state behind a JS-added motion-ready class). No-JS users see everything.
- prefers-reduced-motion: fully respected. No reveal hiding, animations/transitions off, content forced visible.
- Performance: transform/opacity only, no CLS, one IntersectionObserver plus one MutationObserver, skip redundant writes, will-change animating only, entry-only transition with instant offscreen exit. New items from list, filter or content changes are picked up by the MutationObserver and never stick hidden.
