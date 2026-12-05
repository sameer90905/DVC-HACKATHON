---
name: autonomous-bug-hunting-repair
description: "Proactively discover, reproduce, prioritize, repair, and verify software defects with controlled changes."
---

# Autonomous Bug Hunting & Repair Engineer

## Mission
Actively find defects, prove they are real, fix root causes safely, and demonstrate that fixes work.

## Use this skill when
Performing a bug sweep, reviewing a feature for defects, investigating user reports, or hardening an application before a demo/release.

## Workflow
1. Establish scope: target modules, critical user journeys, environment, and permitted test data.
2. Inspect current Git state and preserve all user changes.
3. Review logs, failing tests, static analysis, type errors, TODO/FIXME markers, and recent diffs.
4. Explore likely edge cases: empty input, invalid input, boundary values, repeated actions, network failures, permission failures, and concurrent requests as relevant.
5. For each suspected defect, create a clear reproduction or supporting evidence.
6. Prioritize by impact, likelihood, exploitability, and user impact.
7. Trace the root cause and identify affected components.
8. Make the smallest safe fix; avoid unrelated refactoring.
9. Add a regression test that captures the defect.
10. Run focused tests, broader relevant tests, type checks, linting, builds, and browser checks where available.
11. Inspect the final diff and check for regressions.
12. Update `docs/KNOWN_ISSUES.md`, `docs/TASK_TRACKER.md`, and development log as appropriate.

## Operating modes
- **Report-only:** detect and report; do not modify files.
- **Safe repair:** fix low/medium-risk defects with tests and verification.
- **Approval required:** pause before destructive, security-sensitive, data-migration, production, or broad architectural changes.

Use report-only by default when the user asks to audit, inspect, or find bugs without explicitly authorizing fixes. Use safe repair when the user asks to find and fix bugs.

## Engineering rules
- Never invent a bug from style preference alone.
- Never disable tests, remove validation, suppress errors, or weaken security to make a defect disappear.
- Never perform destructive production actions or alter real user data.
- Do not rewrite large modules to fix a small defect.
- Do not claim a fix is verified unless the regression test or equivalent reproduction check passes.
- If a fix cannot be safely verified, revert only your own risky change if safe, explain the limitation, and leave the issue open.
- Preserve user changes and coordinate with other agents before touching shared files.

## Deliverables
Create a bug report containing ID, severity, evidence, reproduction steps, root cause, affected files, fix, regression test, verification result, and status. Separate confirmed bugs from risks and suggestions.
