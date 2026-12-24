---
name: frontend-performance
description: "Audit and optimize frontend loading, responsiveness, visual stability, React rendering, JavaScript bundles, images, fonts, and animation performance."
---

# Frontend Performance

## Measure first
Identify route, device/network context, and symptom. Inspect build output, bundle composition, images/fonts, network waterfall, runtime behavior, and existing metrics. Establish a baseline where tools are available. Never invent Lighthouse or Core Web Vitals scores.

## Core Web Vitals reference
Use current web.dev guidance and field data. Established "good" thresholds at the 75th percentile:
- LCP <= 2.5 seconds
- INP <= 200 milliseconds
- CLS <= 0.1
Re-check current guidance before treating thresholds as immutable.

## Optimization opportunities
- Serve correctly sized modern images; use responsive images and lazy-load below-the-fold media.
- Do not lazy-load the primary LCP image; prioritize it appropriately.
- Reserve media dimensions to prevent layout shifts.
- Optimize/subset fonts and avoid excessive weights.
- Split large routes/features and defer noncritical code.
- Remove unused dependencies only when safe.
- Avoid long main-thread tasks and expensive synchronous work.
- Virtualize genuinely large lists when measurement supports it.
- Prefer efficient animation properties; avoid expensive scroll handlers.
- Justify autoplay video/3D with clear product value and fallbacks.
- Use skeletons only when they improve continuity; prevent layout shifts.
- Profile React rendering before memoizing broadly.

## Guardrails
Do not sacrifice accessibility, clarity, or correctness for synthetic scores. Consider privacy and invalidation before caching/prefetching sensitive data. Do not change freshness semantics without understanding requirements. Test low-end mobile/constrained networks when relevant.

## Delivery
Report baseline and post-change evidence, optimizations, trade-offs, tools used, and what could not be measured.
