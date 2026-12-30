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

## UI Slop Audit

Apply this while building, from the first screen. Do not wait until the page is finished. Before marking any page done, run the UI slop audit on that page and remove anything that does not justify itself.

Act as a Senior Product Designer, UX Engineer and Frontend Architect specialising in professional, production-grade web applications.

Perform a comprehensive UI slop audit of my entire application.

Inspect the actual source code, rendered pages, shared components, layouts, typography, spacing, interaction patterns and visual hierarchy.

Identify and eliminate unnecessary complexity, generic AI-generated design patterns, visual noise and inconsistencies.

Make the application feel intentional, refined, professional and easy to use.

Preserve existing functionality, business logic, brand identity and established design patterns wherever appropriate.

𝗦𝗧𝗘𝗣 𝟭 𝗥𝗘𝗠𝗢𝗩𝗘 𝗨𝗡𝗡𝗘𝗖𝗘𝗦𝗦𝗔𝗥𝗬 𝗧𝗘𝗫𝗧

- Remove every sentence users can complete their task without.
- Eliminate unnecessary descriptions, repetitive headings, sublabels and explanatory paragraphs.
- Use simple language customers understand.
- Maintain one consistent term for each concept throughout the application.
- Remove internal engineering terminology, database terminology and implementation details from customer-facing interfaces.
- Move optional explanations into accessible tooltips or contextual help.
- Display each piece of information only once per page.
- Give every input one clear label. Remove redundant helper text unless essential for completion or error recovery.
- Replace generic button labels such as "Submit" with specific actions such as "Create Project".
- Remove marketing slogans, cute headings and unnecessary motivational copy.
- Avoid artificial contrast phrases such as "X, not Y".
- Remove decorative eyebrow labels, unnecessary uppercase text and zero-padded numbering.
- Avoid joining unrelated information using dots, pipes or decorative separators. Organise it through proper layout and spacing.

𝗦𝗧𝗘𝗣 𝟮  𝗘𝗟𝗜𝗠𝗜𝗡𝗔𝗧𝗘 𝗩𝗜𝗦𝗨𝗔𝗟 𝗡𝗢𝗜𝗦𝗘

- Remove unnecessary cards, containers and decorative sections.
- Eliminate cards inside cards and nested borders.
- Remove unnecessary KPI tiles, timestamps, counters, statistics and sharing controls that provide no actionable value.
- Use the minimum number of borders required to communicate structure.
- Never use coloured left borders as decorative accents.
- Reserve badges for meaningful exceptions, warnings or states requiring attention.
- Remove badges displaying ordinary metadata or default states.
- Use colour purposefully and consistently.
- Remove unnecessary gradients, glows, excessive shadows, pulsing dots and decorative backgrounds.
- Remove generic sparkle icons, including IconSparkles.
- Keep icons only when they improve recognition or communicate an action.
- Hide sections that are irrelevant to the current user or context.
- Show empty states with actionable buttons only when users can provide the missing information.
- Preserve a clear explanation when an empty result requires user attention.

Every visible element must justify its existence.

𝗦𝗧𝗘𝗣 𝟯  𝗙𝗜𝗫 𝗟𝗔𝗬𝗢𝗨𝗧 𝗔𝗡𝗗 𝗩𝗜𝗦𝗨𝗔𝗟 𝗛𝗜𝗘𝗥𝗔𝗥𝗖𝗛𝗬

- Give every screen one dominant visual element.
- Make the primary user task immediately identifiable.
- Apply the proximity principle throughout the application.
- Keep related elements close together and create larger gaps between unrelated groups.
- Position controls directly beside the content they affect.
- Keep important information and primary actions visible without excessive scrolling.
- Check whether the main content is visible above the fold on a typical 14-inch laptop.
- Use the existing shared page container.
- Use available horizontal space before wrapping or truncating content.
- Remove unnecessary maximum widths that create artificial whitespace.
- Align headings, labels, buttons, table columns and content precisely.
- Give sibling controls consistent heights and visual proportions.
- Remove oversized headers, excessive padding and unnecessarily large sections.
- Reserve sufficient space for loading, hover, active and selected states.
- Prevent layout shifts during interaction.
- Never change font weight on selection when it causes elements to move.
- Verify layouts at 1440px, 1280px, 1024px, 768px and 390px.

𝗦𝗧𝗘𝗣 𝟰  𝗜𝗠𝗣𝗥𝗢𝗩𝗘 𝗧𝗬𝗣𝗢𝗚𝗥𝗔𝗣𝗛𝗬 𝗔𝗡𝗗 𝗦𝗣𝗔𝗖𝗜𝗡𝗚

- Audit every font family, size, weight and line height.
- Establish a clear and limited typography hierarchy.
- Remove unnecessary bold text and oversized typography.
- Avoid using multiple font sizes for information of equal importance.
- Improve readability and text contrast.
- Standardise spacing using the existing design tokens.
- Remove arbitrary margins and padding values.
- Maintain consistent border radii across equivalent components.
- Use monospace fonts only for machine-readable content such as code, commands and identifiers, or established button and badge themes.
- Use the standard body font for dropdowns and menu options.
- Align numerical values consistently in tables.
- Improve information density without sacrificing readability.
- Eliminate excessive whitespace that forces users to scroll unnecessarily.

𝗦𝗧𝗘𝗣 𝟱  𝗙𝗜𝗫 𝗜𝗡𝗧𝗘𝗥𝗔𝗖𝗧𝗜𝗢𝗡𝗦 𝗔𝗡𝗗 𝗕𝗘𝗛𝗔𝗩𝗜𝗢𝗨𝗥

- Make navigable rows clickable across their full available area.
- Provide a visible interaction cue before hover.
- Preserve independent row actions, keyboard access and text selection.
- Display summaries before detailed information.
- Collapse long lists using meaningful "Show more" controls.
- Use one filled primary action per view wherever possible.
- Visually distinguish primary, secondary and destructive actions.
- Never nest modals. Replace them with an appropriate drawer, inline interaction or dedicated page.
- Preserve relevant tabs, filters, sorting and pagination in the URL.
- Ensure refreshing or sharing a URL restores the expected view.
- Use one loading skeleton that accurately represents the final layout.
- Eliminate chained skeletons, unnecessary spinners and loading flashes.
- Never display an empty state while data is still loading.
- Provide clear feedback after user actions.
- Prevent accidental duplicate submissions.
- Remove unnecessary animations and transitions that delay interaction.

𝗦𝗧𝗘𝗣 𝟲  𝗦𝗧𝗔𝗡𝗗𝗔𝗥𝗗𝗜𝗦𝗘 𝗧𝗛𝗘 𝗘𝗡𝗧𝗜𝗥𝗘 𝗔𝗣𝗣𝗟𝗜𝗖𝗔𝗧𝗜𝗢𝗡

- Inventory all existing shared components before creating new ones.
- Reuse existing buttons, inputs, tables, dropdowns, dialogs and navigation patterns.
- Identify duplicated components performing the same function.
- Apply improvements consistently across every sibling page.
- Standardise headers, action placement, navigation and content alignment.
- Maintain consistent hover, focus, disabled, selected and error states.
- Use a consistent icon library, icon size and stroke width.
- Use recognisable brand logos for integrations, dependencies and external services wherever appropriate.
- Preserve accessible names for logos and icon-only controls.
- Maintain one strong visual anchor on each screen.
- Keep the interface simple without making every screen feel identical or bland.
- Remove unnecessary charts that provide no actionable insight.
- Use straight lines and square data markers for line charts where appropriate.
- Always display isolated data points, including single-value datasets.
- Ensure charts communicate information accurately without decorative distortion.

𝗦𝗧𝗘𝗣 𝟳  𝗥𝗘𝗩𝗜𝗘𝗪 𝗧𝗛𝗘 𝗗𝗘𝗦𝗜𝗚𝗡 𝗕𝗘𝗙𝗢𝗥𝗘 𝗜𝗠𝗣𝗟𝗘𝗠𝗘𝗡𝗧𝗔𝗧𝗜𝗢𝗡

- Study the application's purpose, target audience and most important user tasks.
- Review relevant professional design references using Mobbin or suitable alternatives when available.
- Identify proven interaction and layout patterns relevant to my product.
- Preserve the product's identity while applying appropriate design principles.
- For large redesigns, create three structurally different design options using Figma, Paper, Subframe or an available design tool.
- Explain the benefits and trade-offs of each option.
- Wait for my selection before implementing a major redesign.
- Proceed independently with small, clearly justified improvements.
- Critique your own design before presenting it.
- Perform a second simplification pass and remove anything that still lacks a clear purpose.

𝗦𝗧𝗘𝗣 𝟴  𝗜𝗠𝗣𝗟𝗘𝗠𝗘𝗡𝗧 𝗔𝗡𝗗 𝗩𝗘𝗥𝗜𝗙𝗬

- Implement confirmed improvements incrementally.
- Fix shared component issues at their source.
- Remove obsolete styles, unused imports, redundant state and abandoned UI logic created by removed elements.
- Verify that removed code has no remaining consumers.
- Preserve existing API contracts, database schemas, authentication and permissions.
- Test all affected buttons, menus, forms, filters and interactions.
- Verify loading, empty, populated, error and disabled states.
- Capture before-and-after screenshots at equivalent viewport sizes using identical data.
- Check for overflow, clipping, alignment problems and layout shifts.
- Run existing type checks, lint checks, builds and relevant automated tests.
- Inspect the final rendered application visually before declaring completion.

𝗜𝗠𝗣𝗢𝗥𝗧𝗔𝗡𝗧 𝗥𝗨𝗟𝗘𝗦

- Do not introduce a new design system unnecessarily.
- Do not redesign unrelated features.
- Do not introduce decorative elements to make the application appear premium.
- Do not remove useful functionality for visual simplicity.
- Do not hide essential information inside tooltips.
- Do not sacrifice accessibility for aesthetics.
- Do not replace real functionality with mock data or placeholders.
- Do not install unnecessary dependencies.
- Do not modify production infrastructure or deploy changes.
- Do not claim visual verification without actually inspecting rendered screens.
- Every change must have a clear usability or maintainability justification.

𝗙𝗜𝗡𝗔𝗟 𝗗𝗘𝗟𝗜𝗩𝗘𝗥𝗔𝗕𝗟𝗘

1. Page-by-page UI slop audit.
2. Prioritised list of usability and visual hierarchy issues.
3. Unnecessary elements identified and removed.
4. Before-and-after copy improvements.
5. Components simplified, consolidated or reused.
6. Before-and-after screenshots.
7. Responsive layout verification.
8. Functional regression test results.
9. Obsolete code removed.
10. Remaining issues requiring manual design decisions.

For every significant change, explain what was wrong, why it affected the user, what you changed and how you verified the improvement.

Before finishing, review every screen one final time and ask yourself:

Can the user understand this page within five seconds?

Can they immediately identify their next action?

Can anything else be removed without reducing usefulness?

If yes, simplify it again.

The next time your AI-generated website looks unfinished, resist the temptation to add another card, another gradient or another animation.

Sometimes the best design improvement is deleting half of what your AI coding assistant generated.

Bookmark this before asking AI to make your website look premium again.

Global interaction motion, locked 30 December 2026: hover/touch feedback on every clickable item on every page/screen, not homepage only. Hover lift 2px clickable, 3px cards, image scale 1.035, active press scale 0.97 fast 140ms, focus visible. Persistent scroll reveal replays up and down everywhere via shared GlobalMotion auto-tagging meaningful main blocks per route, optimized one observer system, transform/opacity only, no CLS, no shadow transition, reduced motion respected.
