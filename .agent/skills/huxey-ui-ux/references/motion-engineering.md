# Motion Engineering

## Purpose

Motion may communicate state, hierarchy, continuity, causality, or personality.
If it does none of these, remove it.

## Timing and easing

Use short durations for direct feedback and longer durations only for
meaningful transitions. Prefer easing that matches the physical or semantic
action. Avoid springiness everywhere. Keep repeated interactions predictable.

## Choreography

Use a small number of coordinated moments:
- one opening moment if it helps establish the page;
- one signature interaction that demonstrates the product;
- subtle state transitions for controls.

Do not animate every card on scroll. Avoid long intro sequences that delay
content, constant floating, cursor-following gimmicks, and parallax without
meaning.

## Performance and implementation

Prefer transform and opacity. Avoid layout-triggering animation on frequent
updates. Avoid `transition: all`. Respect reduced motion. Cancel or clean up
timelines, observers, listeners, and animation contexts on unmount. For GSAP
with React, scope selectors to component refs and revert context on cleanup.
For server-rendered frameworks, keep browser-only animation setup client-side.

## Motion acceptance test

Check the animation at normal speed and reduced motion. It must not obscure
content, cause layout jumps, trap focus, or interfere with input.
