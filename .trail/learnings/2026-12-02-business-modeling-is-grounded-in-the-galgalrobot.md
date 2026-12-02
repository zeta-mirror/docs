---
title: "Business modeling is grounded in the developer's own Zeta experience, with unverified claims tagged"
author: Galgalrobot
date: 2026-12-02
branch: docs/2-business-modeling
cost: { minutes: 3, tokens: 27493 }
id: l-071c3fa5
scope: repo
status: active
src: agent
touches:
  - 01-inception/business-modeling.md
---

## Decided
- The As-Is in 01-inception/business-modeling.md comes from the developer's own Zeta use: AI-assisted concept setup, scene changes per dialogue like a visual novel, and the user editing character lines mid-conversation, which makes the user a co-author of the scenario.
- User edits to character lines are treated as a candidate strong signal for play style (ZBTI), but only as a hypothesis until the DOM PoC shows edited lines can be told apart.
- Every claim carries a source tag: [개발자], [Notion], or [확인 필요]. Nothing without a source is stated as fact.

## Tried and ruled out
- Writing the problem statement purely from the Notion draft: it had no As-Is, so the developer was asked for their real usage first.

## Watch out
- Section 8 holds four open questions (similar feature in Zeta, edited lines distinguishable, single vs multiple conversations, visual novel vs normal mode). Vision & Scope (#3) depends on their answers.

In the code:
- 01-inception/business-modeling.md sections 2 (As-Is), 3 (Problem Statement), 6.2 (risks), 8 (open questions)
