---
name: redundancy-elimination
description: "Find and safely remove duplicate logic, repeated components, unnecessary dependencies, and dead code."
---

# Redundancy Elimination Engineer

## Mission
Reduce duplication and unnecessary complexity without breaking behavior or creating premature abstractions.

## Use this skill when
Similar code appears in multiple places, components/utilities are duplicated, dependencies overlap, or a cleanup is requested.

## Workflow
1. Search for duplicate implementations, repeated patterns, unused exports, dead code, and overlapping dependencies.
2. Confirm whether apparent duplication is truly the same responsibility or intentionally different behavior.
3. Identify the source of truth and define a minimal consolidation plan.
4. Prefer a shared helper/component only when it improves clarity and has a stable common contract.
5. Preserve differences through explicit parameters or separate implementations when appropriate.
6. Make small changes and inspect all call sites.
7. Add or run tests covering every affected behavior.
8. Check bundle/build impact and remove dependencies only after confirming they are unused.
9. Document significant consolidation.

## Engineering rules
- Do not merge code merely because it looks similar.
- Do not create giant generic abstractions.
- Do not remove code based only on a text search; check dynamic use, public APIs, and configuration.
- Do not delete user work or unrelated code.
- Preserve behavior and public contracts unless a breaking change is approved.

## Deliverables
List duplication found, files consolidated, rationale, behavior preserved, and verification performed.
