---
title: "My House items come from the same analysis call, so the feature adds no external sending"
author: Galgalrobot
date: 2026-12-02
branch: docs/31-my-house
cost: { minutes: 2, tokens: 13858 }
id: l-b7d33ffc
scope: repo
status: active
src: agent
touches:
  - 02-elaboration/data-model.md
  - 01-inception/use-case-specification.md
---

## Decided
- The developer moved My House from Could to Should after the Must features were done and chose AI-picked memory items (1a) and a 3x3 grid room with the avatar fixed in the center (2a).
- Memory items (3-6: emoji, name, description, source key, quote) are added to the existing analysis response schema; no extra LLM call, so cost and consent scope are unchanged.
- Quotes are kept only when the text really exists in the input lines (user or context), the same check as evidence.
- HouseState = items + 9 slots (index 4 is always the avatar); a new analysis replaces items and auto-places them in empty slots.
- This was a short design iteration inside Construction rather than reopening the Elaboration phase.

In the code:
- 02-elaboration/data-model.md 2.7; 02-elaboration/message-contract.md house/get, house/save; 01-inception/use-case-specification.md UC-05
