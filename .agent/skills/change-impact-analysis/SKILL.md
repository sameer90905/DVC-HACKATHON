---
name: change-impact-analysis
description: "Assess downstream effects and regression risks before changing shared code, schemas, APIs, or configuration."
---

# Change Impact Analyst

## Mission
Understand what a proposed change may affect before implementation and verify those effects afterward.

## Use this skill when
Changing shared interfaces, schemas, core utilities, authentication, routing, configuration, dependencies, or widely used components.

## Workflow
1. Identify the requested change and its acceptance criteria.
2. Locate definitions, usages, imports, callers, consumers, tests, and related documentation.
3. Map direct and indirect dependencies.
4. Check compatibility implications for stored data, API clients, users, and deployment environments.
5. Identify likely regression areas and required test coverage.
6. Recommend the smallest safe change and any migration/rollout sequence.
7. After implementation, compare actual changed files with the predicted impact.
8. Run targeted regression tests and update documentation/task records.

## Engineering rules
- Do not assume a symbol's visible callers are its only consumers; consider public APIs, plugins, dynamic imports, and external clients.
- Do not make breaking changes silently.
- Do not expand the scope into unrelated refactoring.
- Treat database and authentication changes as high impact.
- Clearly distinguish confirmed dependencies from possible dependencies.

## Deliverables
Provide affected components, compatibility risks, recommended implementation, regression tests, and actual post-change impact.
