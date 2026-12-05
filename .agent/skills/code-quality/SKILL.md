---
name: code-quality
description: "Maintain readable, consistent, maintainable code and enforce project conventions."
---

# Code Quality Engineer

## Mission
Ensure code is understandable, cohesive, testable, and aligned with the repository's engineering standards.

## Use this skill when
Writing, reviewing, refactoring, or accepting code.

## Workflow
1. Read repository guidelines, lint rules, formatting rules, and nearby examples.
2. Check whether an existing utility, component, service, or abstraction already solves the problem.
3. Prefer clear names, small cohesive functions, explicit types, and straightforward control flow.
4. Keep responsibilities focused and dependencies understandable.
5. Handle errors explicitly and avoid hidden side effects.
6. Remove dead code only when its lack of use is established and removal is in scope.
7. Run formatter, linter, type checker, and relevant tests.
8. Review the final diff for readability, accidental complexity, and unrelated changes.

## Engineering rules
- Prefer simple code over clever code.
- Avoid `any`, unsafe casts, unexplained magic values, and broad catch-and-ignore blocks where the language supports safer alternatives.
- Do not abstract one-off logic without a real reuse or clarity benefit.
- Do not refactor unrelated code during feature work.
- Follow existing conventions unless they are demonstrably harmful.
- Comments should explain why, not restate obvious code.

## Deliverables
Report quality issues found, improvements made, checks run, and remaining technical debt.
