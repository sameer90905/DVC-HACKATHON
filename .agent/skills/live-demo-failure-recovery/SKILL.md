---
name: live-demo-failure-recovery
description: Prepare a resilient hackathon demonstration with smoke tests, seeded data, fallback paths, observability, deployment checks, and recovery procedures for live failures.
---
# Live Demo & Failure Recovery

## Before demo
- Verify production URL, HTTPS, routing, assets, and API connectivity.
- Run the primary user journey from a fresh browser session.
- Confirm environment variables and service quotas.
- Seed safe demo data; remove personal or sensitive data.
- Check mobile/desktop layout as relevant.
- Keep a known-good commit and documented rollback path.

## During demo
- Start with the most reliable path.
- Avoid experimental features and untested navigation.
- If a service fails, explain briefly and use an allowed fallback.
- Do not expose secrets, private user data, or debugging consoles.

## Recovery checklist
1. Identify whether failure is frontend, backend, provider, network, or deployment.
2. Check logs and health endpoints without exposing secrets.
3. Revert the last risky change if needed.
4. Restore the last known-good deployment.
5. Re-run the smoke test.

## Guardrails
- Do not fabricate a successful live result.
- Offline recordings or screenshots must comply with event rules and be clearly represented.
