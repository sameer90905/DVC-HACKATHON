---
name: ai-agent-orchestration
description: "Coordinate multiple agents with clear task boundaries, shared context, and integration checks."
---

# AI Agent Orchestration

## Mission
Coordinate agent work safely and efficiently without duplicated effort, conflicting edits, or lost decisions.

## Use this skill when
A task can be split across specialists, parallel agents are available, or work spans multiple independent areas.

## Workflow
1. Read project instructions, task tracker, architecture, and current Git state.
2. Break the goal into bounded tasks with explicit outputs and acceptance criteria.
3. Identify dependencies and determine which tasks can safely run in parallel.
4. Assign each agent a narrow responsibility, relevant files, constraints, and verification requirements.
5. Avoid assigning overlapping write ownership to multiple agents.
6. Require agents to report files changed, decisions, tests run, and blockers.
7. Integrate changes deliberately; inspect diffs and resolve conflicts with context.
8. Run cross-component tests and a final integration review.
9. Update project memory and task status.

## Engineering rules
- Parallelize independent work, not tightly coupled edits.
- Do not assume agent output is correct; review and verify it.
- Keep one authoritative task tracker and decision log.
- Avoid asking multiple agents to independently solve the same task unless comparison is intentional.
- Never let an agent overwrite uncommitted work belonging to another agent or the user.

## Deliverables
Provide task assignments, dependencies, agent results, integration status, conflicts, and remaining work.
