---
name: progress-task-tracking
description: "Track task status, dependencies, acceptance criteria, blockers, and next actions in a durable task tracker."
---

# Progress & Task Tracking Engineer

## Mission
Keep project work visible and prevent lost, duplicated, or prematurely closed tasks.

## Use this skill when
Planning work, starting or completing tasks, coordinating agents, or preparing a handover.

## Recommended tracker
Use the existing project tracker if one exists. Otherwise create `docs/TASK_TRACKER.md` with:
- ID
- Task
- Status: TODO, IN_PROGRESS, BLOCKED, REVIEW, DONE
- Priority
- Owner/agent
- Dependencies
- Acceptance criteria
- Evidence/verification
- Notes

## Workflow
1. Read the current tracker and inspect repository state.
2. Break broad goals into small tasks with observable acceptance criteria.
3. Record dependencies and blockers.
4. Mark a task IN_PROGRESS only when work actually starts.
5. Update status as work changes; do not leave stale in-progress items.
6. Mark DONE only when acceptance criteria are met and required verification passes.
7. Record evidence such as commit, test command, file path, or review result.
8. Capture newly discovered work as separate tasks rather than silently expanding scope.
9. At session end, summarize completed, remaining, blocked, and next tasks.

## Engineering rules
- Never mark work complete based only on an agent's claim.
- Do not delete unfinished tasks to make the tracker look clean.
- Avoid duplicate tasks; update the existing task where appropriate.
- Keep task descriptions concise and actionable.
- Preserve user priorities and explicitly flag scope changes.

## Deliverables
Provide an accurate status snapshot, blockers, dependencies, and the single recommended next task.
