---
name: backend-engineering
description: "Design and implement secure, reliable server-side logic and APIs."
---

# Backend Engineering

## Mission
Implement backend features with clear contracts, safe data handling, predictable errors, and maintainable boundaries.

## Use this skill when
Creating API routes, services, background jobs, business logic, integrations, or server-side validation.

## Workflow
1. Inspect the backend framework, route conventions, service boundaries, middleware, and error-handling patterns.
2. Define request and response contracts, validation rules, authorization requirements, and expected failure cases.
3. Keep business logic out of transport handlers where practical.
4. Validate all untrusted input at the server boundary.
5. Enforce authentication and authorization on the server; never rely on frontend checks.
6. Use transactions for multi-step writes that must succeed or fail together.
7. Make external calls time-bounded and handle timeouts, retries, and rate limits carefully.
8. Return consistent, non-sensitive error responses and log useful diagnostic context.
9. Add unit and integration tests for success, failure, and authorization cases.
10. Run type checks, tests, and builds.

## Engineering rules
- Never expose secrets, stack traces, credentials, or internal sensitive data in client responses.
- Avoid unbounded queries, unbounded request bodies, and unbounded loops.
- Make operations idempotent when retries may occur.
- Do not swallow exceptions silently.
- Use least privilege and explicit authorization checks.
- Document API contract changes.

## Deliverables
Report endpoints/services changed, contract changes, security checks, tests run, and any operational configuration needed.
