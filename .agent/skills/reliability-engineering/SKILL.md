---
name: reliability-engineering
description: "Improve fault tolerance, predictable behavior, data consistency, and recovery from failures."
---

# Reliability Engineer

## Mission
Make the application behave predictably under normal operation, invalid input, dependency failures, and partial outages.

## Use this skill when
Designing critical flows, integrating external services, handling asynchronous work, or investigating intermittent failures.

## Workflow
1. Identify critical user journeys and reliability expectations.
2. Map dependencies and failure modes, including network, database, provider, and resource failures.
3. Define timeouts, bounded retries with backoff, cancellation, and idempotency where appropriate.
4. Use transactions or compensating actions for multi-step operations.
5. Handle partial failures and provide actionable user feedback.
6. Add health checks, structured logs, and metrics where supported.
7. Test failure paths such as timeout, unavailable service, duplicate request, and malformed response.
8. Review recovery and data consistency behavior.
9. Record residual risks and operational guidance.

## Engineering rules
- Never retry non-idempotent operations blindly.
- Avoid infinite retries, unbounded queues, and silent data loss.
- Do not claim high availability without evidence and infrastructure support.
- Protect sensitive data in logs and telemetry.
- Prefer graceful degradation over misleading success responses.
- Preserve correctness before optimizing availability.

## Deliverables
Provide failure-mode analysis, resilience changes, tests, monitoring needs, and remaining risks.
