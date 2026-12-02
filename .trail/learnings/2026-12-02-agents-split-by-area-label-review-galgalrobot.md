---
title: "Agents split by area label, review each other through tagged PR comments, and Orca is not used"
author: Galgalrobot
date: 2026-12-02
branch: docs/7-ai-orchestration
cost: { minutes: 3, tokens: 36822 }
id: l-6f898d48
scope: repo
status: active
src: agent
touches:
  - conventions/agent-collaboration.md
---

## Decided
- Claude Code implements area:frontend and design docs and reviews Codex PRs; Codex implements area:core and tests and reviews Claude Code PRs. Only the Human merges.
- The shared message contract PR is written by Codex, reviewed by Claude Code, and merged before frontend and core work start in parallel.
- Each agent works in its own worktree at ~/Desktop/zeta/<repo>-wt/<branch>; reviews happen in a separate review worktree after gh pr checkout, with build and tests actually run.
- Both agents share one GitHub account, so GitHub Approve can't separate reviewers; reviews are PR comments starting with [Codex review] or [Claude Code review].
- Shared Memory observations use tags [start] [handoff] [lock] [unlock] [blocked] [review]; files every PR depends on (message contract, package.json/lockfile, manifest/WXT config, AGENTS.md, conventions/) are changed by one PR at a time after a [lock].

## Tried and ruled out
- Orca as the orchestrator: built from source, but its CLI only has version and completion, so the Human coordinates through Issues, Project fields, worktrees and Shared Memory instead.

## Watch out
- Codex's Shared Memory connection is configured but not yet verified from a Codex session; the first Codex session should search zeta-mirror and log the result.

In the code:
- conventions/agent-collaboration.md sections 2-11; AGENTS.md 시작·종료·리뷰; conventions/git-workflow.md Git Worktree
- 01-inception/diagrams/ai-orchestration.drawio
