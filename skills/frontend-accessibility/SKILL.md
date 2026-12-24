---
name: frontend-accessibility
description: "Review and improve frontend accessibility, semantic HTML, keyboard interaction, focus visibility, contrast, forms, dialogs, motion preferences, and screen-reader support."
---

# Frontend Accessibility

## Standard
Use WCAG 2.2 AA as the default target unless the project specifies another applicable standard. This workflow does not certify legal compliance.

## Checklist
- Use semantic landmarks and a logical heading hierarchy.
- Prefer native HTML controls.
- Make all functionality keyboard-operable; avoid keyboard traps.
- Keep focus visible and ensure sticky elements/dialogs do not obscure focused controls.
- Give icon-only controls accessible names.
- Associate fields with labels; describe errors in text and connect them to fields.
- Announce meaningful asynchronous status changes without over-announcing.
- Manage dialog focus, close behavior, and return focus.
- Do not communicate status through color alone.
- Measure text and non-text contrast.
- Respect `prefers-reduced-motion`; avoid flashing content.
- Use useful alt text for informative images and empty alt for decorative images.
- Preserve functionality at zoom and narrow reflow.
- Verify pointer target usability and alternatives at the required conformance level.

## React cautions
Prefer native buttons, links, inputs, selects, and dialogs. Do not use clickable divs when a button/link is correct. Do not add ARIA that contradicts native semantics. Test the actual component-library primitives; do not assume they are automatically accessible.

## Validation
Perform keyboard-only checks (Tab, Shift+Tab, Enter, Space, Escape, expected arrow-key behavior), inspect focus order, use automated tools as assistance rather than proof, test representative screen-reader flows where possible, and record measured contrast values and blockers.
