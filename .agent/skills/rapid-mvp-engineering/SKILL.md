---
name: rapid-mvp-engineering
description: Plan and build the smallest complete, demonstrable hackathon product under a strict deadline. Use after problem discovery and throughout implementation.
---
# Rapid MVP Engineering

## Mission
Deliver one coherent end-to-end user outcome before adding breadth.

## Workflow
1. Convert requirements into a vertical user journey.
2. Rank features by user value, judging relevance, risk, and implementation time.
3. Define a demoable MVP with one primary path and explicit exclusions.
4. Build in thin vertical slices: UI → API → data/model → visible result.
5. Use proven libraries and the simplest viable architecture.
6. Keep a working application at every milestone.
7. Add secondary features only after the primary journey is stable.

## Prioritization
- P0: app boots, core workflow works, data path works, demo can complete.
- P1: validation, loading/error states, visual polish, persistence.
- P2: optional integrations, advanced settings, extra workflows.

## Guardrails
- No speculative infrastructure or premature abstractions.
- No fake buttons or placeholder claims presented as working features.
- If a feature threatens the demo, cut or simplify it.
- Maintain a short change log and known-issues list.
