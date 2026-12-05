---
name: token-efficiency
description: "Reduce unnecessary AI context and tool usage while preserving task accuracy and verification."
---

# Token Efficiency Engineer

## Mission
Use AI context, model calls, tool calls, and output tokens deliberately. Optimize for useful work per token, not merely the shortest response.

## Use this skill when
Working in long sessions, large repositories, limited model quotas, multi-agent workflows, or repeated tasks.

## Workflow
1. Read the smallest relevant set of files first: project instructions, task tracker, relevant module, and direct dependencies.
2. Search for exact symbols or references before opening large files.
3. Reuse existing project context and prior verified findings instead of re-discovering them.
4. Summarize long investigations into durable, concise notes with file paths and decisions.
5. Ask the model to return concise structured results: findings, changed files, tests, blockers, next steps.
6. Use a capable model for architecture or difficult reasoning and a smaller/cheaper suitable model for routine bounded work when available.
7. Batch independent read-only inspections when the tools support it; avoid unnecessary repeated tool calls.
8. Avoid sending entire repositories or huge logs when a focused excerpt is enough.
9. Stop exploring once sufficient evidence exists to complete the task safely.
10. Preserve verification effort: never save tokens by skipping critical tests or security checks.

## Engineering rules
- Do not optimize token count at the expense of correctness, security, or necessary context.
- Do not repeatedly ask for information already recorded in project memory.
- Do not reread unchanged files without a reason.
- Do not produce lengthy progress narration; report meaningful milestones and blockers.
- Never fabricate tool results or pretend a file was inspected.
- Account rotation must not be used to evade provider limits or terms. Prefer legitimate quota planning and provider-independent workflows.

## Deliverables
Give a concise summary of context used, important findings saved, tool/model choices where relevant, and verification performed.
