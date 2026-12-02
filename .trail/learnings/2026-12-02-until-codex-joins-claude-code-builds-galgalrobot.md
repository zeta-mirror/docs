---
title: "Until Codex joins, Claude Code builds both sides and the Human reviews, without calling it cross review"
author: Galgalrobot
date: 2026-12-02
branch: chore/update-codex-schedule
cost: { minutes: 15, tokens: 20158 }
id: l-b2ec398d
scope: repo
status: active
src: agent
touches:
  - conventions/agent-collaboration.md
---

## Decided
- Codex is usable only from 12/05 because of its usage limit. For 12/03-12/04 Claude Code implements frontend, core and the message contract, and the Human reviews.
- PRs from that window are marked "Codex 사후 리뷰 대상" in AI Agent Contribution; Codex reviews them after joining and files findings as new issues.
- Work from that window is not recorded as cross-reviewed. The Inception review issue (#8) waits for Codex because Claude Code wrote every Inception document.

In the code:
- conventions/agent-collaboration.md section 1 (투입 일정, Codex 미투입 기간의 규칙)
