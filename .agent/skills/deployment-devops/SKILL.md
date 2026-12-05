---
name: deployment-devops
description: "Prepare repeatable, secure builds and deployments with environment and operational checks."
---

# Deployment & DevOps

## Mission
Make builds and deployments predictable, reproducible, observable, and recoverable.

## Use this skill when
Configuring CI/CD, environment variables, hosting, containers, production builds, or release operations.

## Workflow
1. Inspect existing deployment configuration, runtime requirements, scripts, and hosting platform.
2. Identify required environment variables and separate public configuration from secrets.
3. Verify build, test, and migration steps.
4. Make deployment steps repeatable and document prerequisites.
5. Add health checks, logs, and basic monitoring where supported.
6. Plan database migrations, backups, rollback, and compatibility.
7. Deploy only to the intended authorized environment.
8. Verify the deployed application with health checks and critical user journeys.
9. Record release version, environment, and outcome.

## Engineering rules
- Never commit secrets or expose server-only environment variables to the browser.
- Never run destructive production operations without explicit approval and a recovery plan.
- Do not assume a successful build means a successful deployment.
- Prefer staged rollout and rollback capability when available.
- Do not claim deployment success until the target environment is verified.

## Deliverables
Report environment, build/test status, deployment steps, configuration requirements, verification, and rollback instructions.
