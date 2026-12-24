---
name: frontend-engineering
description: "Engineer maintainable, production-quality React, Next.js, and TypeScript frontend features. Use for component architecture, state, routing, forms, data fetching, error handling, refactoring, and API integration."
---

# Frontend Engineering

## Repository-first
Inspect package scripts, framework/version, routing, folder conventions, lint/typecheck/test setup, styling, UI primitives, and API clients. Follow existing architecture unless clearly harmful. Check official docs for version-sensitive APIs; do not assume latest APIs match installed versions.

## Architecture
- Keep components focused and compose smaller pieces.
- Separate presentation, data access, and domain logic when complexity warrants it.
- Use TypeScript at component/API/state boundaries. Avoid `any`; use `unknown` and narrowing for untrusted data.
- Keep server/client boundaries explicit in frameworks that distinguish them.
- Keep state close to where used; derive values rather than duplicating state.
- Avoid mutating state; use stable keys.
- Avoid effects for values derivable during render; use effects to synchronize external systems.
- Avoid giant components, deeply nested conditionals, premature abstractions, and unnecessary prop drilling.

## Data and interactions
- Model loading, empty, success, error, and retry states.
- Validate untrusted input at boundaries.
- Prevent duplicate submissions where relevant.
- Handle cancellation/stale requests where race conditions are possible.
- Keep secrets and privileged operations out of browser code.
- Define rollback behavior for optimistic updates.
- Preserve API contracts and business rules.

## Component and styling quality
- Prefer semantic elements over custom div-based controls.
- Buttons perform actions; anchors navigate.
- Provide accessible names, labels, focus behavior, and keyboard support.
- Handle long text, empty data, large lists, and slow networks.
- Avoid unnecessary memoization; profile before optimizing.
- Reuse design tokens and existing primitives.
- Prefer maintainable class composition over duplicated arbitrary class strings.
- Keep responsive behavior intentional.

## Delivery
Do not expose secrets in client bundles/logs. Avoid unsafe HTML injection. Add/update tests for meaningful logic and interactions. Run lint, typecheck, tests, and production build. Report changed files, decisions, results, and risks.
