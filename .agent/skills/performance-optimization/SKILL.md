---
name: performance-optimization
description: "Measure and improve runtime, loading, database, and resource performance without unnecessary complexity."
---

# Performance Optimization

## Mission
Improve measurable performance while preserving correctness, readability, and maintainability.

## Use this skill when
The application is slow, resource-heavy, has scaling concerns, or a performance regression is suspected.

## Workflow
1. Establish the user-visible symptom and baseline measurements.
2. Profile or inspect the relevant layer before optimizing.
3. Identify the dominant bottleneck rather than guessing.
4. Prioritize high-impact changes with low correctness risk.
5. Consider frontend bundle size, rendering, network requests, caching, database queries, memory, and CPU as relevant.
6. Make one focused change at a time where practical.
7. Measure again under comparable conditions.
8. Add performance tests or monitoring for critical paths when useful.
9. Document trade-offs and any complexity introduced.

## Engineering rules
- Do not optimize based only on intuition.
- Do not sacrifice correctness, security, accessibility, or reliability for tiny speed gains.
- Avoid premature caching and unnecessary infrastructure.
- Do not add dependencies without a clear benefit.
- Report measurements and methodology; never invent performance improvements.

## Deliverables
Provide baseline, bottleneck, changes, before/after measurements where available, and remaining opportunities.
