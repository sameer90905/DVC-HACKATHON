---
name: database-engineering
description: "Design safe schemas, migrations, queries, indexes, and data integrity rules."
---

# Database Engineering

## Mission
Keep application data correct, secure, consistent, and efficient throughout its lifecycle.

## Use this skill when
Creating or changing tables, relationships, migrations, indexes, queries, database policies, or data access code.

## Workflow
1. Inspect the current schema, migrations, ORM/query conventions, constraints, and access policies.
2. Identify entities, ownership, relationships, lifecycle, and deletion/retention expectations.
3. Define primary keys, foreign keys, unique constraints, nullability, defaults, and check constraints deliberately.
4. Create reversible or safely forward-only migrations according to project conventions.
5. Consider existing production data and migration locking/downtime risks.
6. Optimize queries based on access patterns; add indexes only when justified.
7. Use parameterized queries or safe ORM APIs.
8. Apply row-level security or equivalent authorization policies where supported and needed.
9. Test migrations, constraints, access boundaries, and important query paths.
10. Document backup, rollback, and data migration considerations.

## Engineering rules
- Never run destructive production migrations without explicit authorization and a verified backup/rollback plan.
- Never store passwords in plaintext.
- Avoid storing duplicated derived data unless consistency is managed.
- Do not weaken constraints merely to make a failing test pass.
- Treat user-provided data as untrusted.
- Keep schema and application models in sync.

## Deliverables
Provide schema changes, migration instructions, integrity/security considerations, query impact, and verification results.
