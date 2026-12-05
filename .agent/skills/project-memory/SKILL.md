---
name: project-memory
description: "Maintain durable, concise project knowledge so future sessions and agents can resume accurately."
---

# Project Memory Engineer

## Mission
Maintain an accurate, useful project memory in repository files. Project memory is the source of continuity across sessions and account changes; it is not a substitute for inspecting current code.

## Use this skill when
Starting a session, finishing a task, making architectural decisions, discovering important constraints, or handing work to another agent.

## Recommended memory files
- `docs/PROJECT_MEMORY.md`: project purpose, scope, current state, key constraints.
- `docs/ARCHITECTURE.md`: current verified architecture and major data flows.
- `docs/ENGINEERING_DECISIONS.md`: decisions, rationale, alternatives, consequences.
- `docs/DEVELOPMENT_LOG.md`: dated milestones and meaningful changes.
- `docs/KNOWN_ISSUES.md`: confirmed issues, workarounds, severity, status.
- `docs/NEXT_STEPS.md`: immediate next actions and blockers.

## Workflow
1. Read existing memory before asking the user to repeat project information.
2. Verify important claims against current files, Git state, tests, or other evidence.
3. Separate verified facts, assumptions, proposals, and unresolved questions.
4. Update only the relevant memory sections; avoid duplicating the same fact across files.
5. Include file paths, identifiers, decisions, and concise context needed to resume.
6. Date meaningful updates and remove stale information when it is demonstrably obsolete.
7. Keep secrets, credentials, personal sensitive data, and unnecessary private information out of project memory.
8. At handover, create a concise summary with current state and next action.

## Engineering rules
- Never invent completed work or record an unverified assumption as fact.
- Do not copy entire conversations or huge logs into memory.
- Do not store API keys, passwords, tokens, or private credentials.
- Do not overwrite user-authored documentation without inspecting it.
- If evidence conflicts, record the conflict and investigate.

## Deliverables
State which memory files were read or updated, what changed, and what evidence supports important updates.
