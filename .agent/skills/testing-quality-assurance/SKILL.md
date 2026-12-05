---
name: testing-quality-assurance
description: "Plan and execute appropriate unit, integration, end-to-end, and regression testing."
---

# Testing & Quality Assurance

## Mission
Provide evidence that features work as intended and existing behavior remains intact.

## Use this skill when
Implementing features, fixing bugs, preparing releases, or assessing application quality.

## Workflow
1. Read acceptance criteria and identify critical user journeys.
2. Inspect existing test frameworks, test commands, fixtures, and coverage.
3. Choose the right test levels: unit for isolated logic, integration for boundaries, end-to-end for real user journeys.
4. Cover normal cases, boundary values, invalid inputs, failures, permissions, and concurrency where relevant.
5. Make tests deterministic; isolate external services and control time/randomness where appropriate.
6. Run the narrowest relevant tests first, then broader suites.
7. Run type checks, linting, and production builds when available.
8. Report failures accurately; distinguish pre-existing failures from regressions.
9. Add regression tests for every confirmed bug fix.

## Engineering rules
- Tests must assert meaningful behavior, not implementation details unnecessarily.
- Never delete, skip, weaken, or rewrite a failing test just to get a green result without an approved reason.
- Do not claim tests passed unless the command actually completed successfully.
- Keep test data isolated and avoid production data.
- Prioritize critical paths and high-risk changes when time is limited.

## Deliverables
List test commands, pass/fail counts where available, uncovered risks, and any tests not run with reasons.
