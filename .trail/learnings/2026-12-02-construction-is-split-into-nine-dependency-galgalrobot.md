---
title: Construction is split into nine dependency-ordered issues so core and side panel work can run in parallel after the router lands
author: Galgalrobot
date: 2026-12-02
branch: docs/20-elaboration-review
cost: { minutes: 1, tokens: 0 }
id: l-06d1c824
scope: repo
status: active
src: agent
touches:
  - 02-elaboration/elaboration-review.md
---

## Decided
- Construction issues chrome-extension #10-#18: router and storage first (#10), then reader (#11), LLM gateway (#12) and side panel base (#14) in parallel, then analysis (#13), result and avatar UI (#15), Mirror Chat (#16), data deletion (#17) and unit tests (#18).
- Transition: #7 live LLM verification, #19 integration test of S1-S8, #20 release, demo video and submission.
- My House stays out of scope for the deadline.

## Watch out
- Construction and Transition share the 12/05 deadline; Codex joins on 12/05 and should take remaining core issues plus post-reviews.

In the code:
- 02-elaboration/elaboration-review.md sections 3-4
