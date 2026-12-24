---
name: ui-generation
description: "Design and implement polished, distinctive, production-ready frontend interfaces from requirements, screenshots, wireframes, or existing application context."
---

# UI Generation

## Goal
Create interfaces that are distinctive, coherent, usable, responsive, accessible, and implementable in the repository's actual stack. "Modern" does not automatically mean gradients, glass effects, oversized headings, or animation.

## Before coding
1. Inspect framework/version, routing, styling, UI library, icon library, fonts, tokens, and existing conventions.
2. Inspect adjacent pages and shared components. Reuse established patterns unless there is a clear reason to improve them.
3. Identify users, primary task, content hierarchy, product goal, and device context.
4. If details are missing, make conservative assumptions and state them; ask only for blockers.

## Design workflow
1. Define the page's primary job and dominant action.
2. Establish hierarchy: title/context, primary content, secondary metadata, grouping, readable line lengths.
3. Define or extend semantic tokens for color, type, spacing, radius, borders, shadows, and motion.
4. Choose layout based on content: editorial for storytelling, modular/bento for genuinely independent blocks, dense aligned layouts for operational dashboards. Do not card-wrap everything.
5. Add visual identity through typography, restrained palette, whitespace, imagery, and a small number of deliberate details.
6. Make mobile behavior intentional, not merely a compressed desktop view.
7. Include loading, empty, error, success, disabled, hover, and focus states where relevant.

## Trend-aware design (2026 snapshot)
- Expressive typography and variable fonts can strengthen identity when readable.
- Bento/modular layouts suit independent content blocks; they can fragment reading order or collapse badly on mobile.
- Motion should explain state, hierarchy, continuity, or feedback; respect `prefers-reduced-motion`.
- Dark mode should use semantic tokens and be tested as a complete theme.
- 3D, video, glass effects, gradients, kinetic type, and experimental navigation are optional tools, not defaults. Adopt only when they support product value and pass performance/accessibility checks.
- Prefer product-specific identity over copying trend galleries.

## Engineering rules
- Use the existing stack and dependencies; do not migrate or install packages without justification.
- Use semantic HTML and existing design-system primitives.
- Build reusable components when patterns repeat; avoid premature abstraction.
- Use realistic content, not lorem ipsum or fake functionality.
- Use the installed icon library; do not use emoji as interface icons unless intentional.
- Preserve routes, data contracts, and business logic.
- Every button, link, form, and interaction must work.

## Validation
Run available lint, typecheck, tests, and build. Inspect narrow mobile, tablet, and desktop. Check keyboard navigation, visible focus, contrast, reduced motion, console errors, and broken assets.

## Report
Summarize visual direction, files changed, component decisions, responsive behavior, validation performed, results, and remaining limitations. If asked to propose only, do not edit files.
