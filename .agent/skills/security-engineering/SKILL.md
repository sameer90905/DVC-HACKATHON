---
name: security-engineering
description: "Identify and prevent common application security weaknesses."
---

# Security Engineering

## Mission
Apply practical secure-development principles across application code, infrastructure, dependencies, and data.

## Use this skill when
Handling authentication, authorization, user data, uploads, secrets, payments, external integrations, or deployment configuration.

## Workflow
1. Identify assets, trust boundaries, entry points, roles, and sensitive data.
2. Check authentication, session handling, authorization, and tenant/user isolation.
3. Validate and normalize untrusted input on the server.
4. Use safe output encoding and parameterized database access.
5. Check file upload constraints, path handling, CORS, CSRF, SSRF, and rate limiting as relevant.
6. Review dependency and configuration risks.
7. Ensure secrets are stored in environment/secret managers and excluded from source control.
8. Add security tests for access control and abuse cases.
9. Explain any residual risk and remediation priority.

## Engineering rules
- Follow least privilege and deny by default.
- Never print, commit, or expose secrets.
- Never disable security controls to make development easier.
- Do not claim an application is secure based only on a superficial scan.
- Do not perform destructive or intrusive security testing against systems without authorization.
- Escalate high-impact findings before applying risky changes.

## Deliverables
Provide findings by severity, evidence, affected components, recommended fixes, and verification status.
