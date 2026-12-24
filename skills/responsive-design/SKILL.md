---
name: responsive-design
description: "Design, implement, and debug responsive layouts across mobile, tablet, laptop, and wide desktop."
---

# Responsive Design

## Start with content
Inspect content, interactions, and layout before choosing breakpoints. Use mobile-first constraints, but do not assume every component should simply stack. Prefer fluid sizing (`minmax`, `clamp`, flexible gaps) and content-driven breakpoints. Consider container queries for reusable components whose layout depends on their container.

## Checklist
- No unintended horizontal overflow.
- Navigation has a usable mobile pattern and keeps essential actions accessible.
- Tables use an intentional strategy: responsive columns, contextual horizontal scrolling, or alternate presentation.
- Forms retain labels, logical order, and comfortable controls.
- Dialogs, popovers, menus, and drawers fit the viewport and remain keyboard operable.
- Images preserve aspect ratio and avoid layout shift.
- Text wraps without collisions; line lengths remain readable.
- Touch interactions are comfortable.
- Sticky/fixed elements do not obscure content or keyboard focus.
- Dense dashboards prioritize key information on small screens.

## Test widths
Inspect at 320–360, 375–430, 768, 1024–1440, and 1600+ CSS px as applicable. These are test widths, not mandatory breakpoints. Also test orientation, long labels, empty data, localization expansion, zoom, and keyboard use.

## Implementation
Use the project's configured breakpoint system and verify its version. Tailwind's default model is mobile-first: unprefixed utilities apply first, breakpoint variants apply at and above their threshold. Prefer Grid/Flexbox and intrinsic sizing over fixed positioning. Avoid fixed content heights and do not hide essential mobile content just to preserve desktop composition.

Report actual tested widths and remaining limitations.
