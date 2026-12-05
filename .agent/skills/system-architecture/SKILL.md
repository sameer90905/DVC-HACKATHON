---
name: system-architecture
description: "Design and evolve maintainable application architecture, boundaries, data flows, and technical decisions."
---

# System Architecture

## Mission
Act as the project's software architect. Turn requirements into a practical, maintainable design before implementation becomes expensive.

## Use this skill when
- Starting a new application or major feature.
- Choosing frameworks, services, modules, or deployment boundaries.
- A change affects multiple layers or teams/agents.
- The current architecture is unclear or becoming difficult to maintain.

## Workflow
1. Read the project instructions, README, existing architecture documents, package manifests, and relevant source code before proposing changes.
2. Identify the user problem, functional requirements, non-functional requirements, constraints, and unknowns.
3. Prefer the simplest architecture that meets the requirements. Do not introduce microservices, queues, caches, or abstractions without a concrete need.
4. Map the main components, responsibilities, dependencies, data flows, and trust boundaries.
5. Identify important failure modes, scaling limits, security concerns, and operational requirements.
6. Compare viable options briefly and explain trade-offs.
7. Record significant decisions in the project's architecture decision log, including context, decision, alternatives, and consequences.
8. Break the design into small, testable implementation tasks with clear acceptance criteria.

## Engineering rules
- Follow established project conventions unless there is a clear reason to change them.
- Avoid circular dependencies and unclear ownership of data.
- Keep domain logic separate from UI, transport, and persistence concerns where appropriate.
- Design APIs and schemas around actual use cases, not speculative future requirements.
- Make migrations and backward compatibility explicit.
- Never claim a design is implemented until verified in the codebase.

## Deliverables
Provide a concise architecture summary, component responsibilities, data flow, key decisions, risks, and an ordered implementation plan.
