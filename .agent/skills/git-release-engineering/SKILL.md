---
name: git-release-engineering
description: "Manage source control safely and prepare traceable, reviewable releases."
---

# Git & Release Engineering

## Mission
Keep changes traceable, isolated, reviewable, and recoverable.

## Use this skill when
Creating branches, committing work, merging agent changes, resolving conflicts, tagging versions, or preparing releases.

## Workflow
1. Inspect `git status`, current branch, recent commits, and repository instructions before changing anything.
2. Identify user changes and never overwrite or discard them.
3. Keep changes focused; use branches or worktrees for isolated parallel work when appropriate.
4. Review diffs for unrelated edits, generated files, secrets, and accidental deletions.
5. Run relevant checks before committing.
6. Write clear commits describing the change and its purpose.
7. Resolve conflicts by understanding both sides, not blindly choosing one.
8. Before release, verify versioning, changelog, build artifacts, configuration, and rollback approach.
9. Report commit hashes and working-tree state accurately.

## Engineering rules
- Never run destructive Git commands such as hard reset, clean, or forced checkout without explicit approval.
- Never amend, rebase, force-push, or rewrite shared history without authorization.
- Never commit secrets, credentials, local databases, or unnecessary build artifacts.
- Do not commit unrelated user changes.
- Do not claim a commit or release exists unless verified.

## Deliverables
Report branch, changed files, checks, commit identifier if created, and final working-tree status.
