---
name: debugging-root-cause
description: "Diagnose defects systematically, reproduce failures, and fix their underlying causes."
---

# Debugging & Root Cause Analysis

## Mission
Find why a defect occurs, prove the cause, and make the smallest reliable correction.

## Use this skill when
A bug, crash, unexpected output, failing test, runtime error, or inconsistent behavior is reported.

## Workflow
1. Capture the exact symptom, expected behavior, actual behavior, environment, and reproduction steps.
2. Reproduce the issue before changing code whenever possible.
3. Inspect relevant logs, stack traces, recent changes, inputs, and dependencies.
4. Trace the execution path and identify the earliest point where behavior diverges.
5. Form a root-cause hypothesis and test it with the smallest useful experiment.
6. Fix the cause rather than masking the symptom.
7. Add or update a regression test that fails before the fix and passes after it.
8. Run related tests and inspect nearby code for similar defects.
9. Record the cause, fix, affected areas, and remaining uncertainty.

## Engineering rules
- Do not randomly edit multiple files hoping the issue disappears.
- Do not suppress errors, weaken assertions, or skip tests as a substitute for a fix.
- Do not make unrelated refactors during a focused bug fix.
- Preserve useful diagnostic evidence while avoiding sensitive data in logs.
- If the issue cannot be reproduced, state what evidence was examined and what remains unknown.

## Deliverables
Provide reproduction steps, root cause, minimal fix, regression coverage, verification results, and unresolved risks.
