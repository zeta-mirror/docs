---
title: "Everything is stored in chrome.storage.local, only user lines go to the LLM in full, and ZBTI is a four-axis draft"
author: Galgalrobot
date: 2026-12-02
branch: docs/18-contract-data-model
cost: { minutes: 3, tokens: 36855 }
id: l-812035c0
scope: repo
status: active
src: agent
touches:
  - 02-elaboration/message-contract.md
  - 02-elaboration/data-model.md
---

## Decided
- All data (collected chats, latest analysis, avatar, Mirror Chat, settings) lives in chrome.storage.local under zm: keys; volumes are small under the 60,000-character cap, so IndexedDB is not needed.
- Only the latest analysis, avatar and Mirror Chat are kept; a new analysis replaces them after user confirmation.
- LLM input: user messages in full, plus the one character or narration line just before each user message up to 300 characters; roomId, iframe URLs and account data are never sent; evidence quotes come only from user messages.
- ZBTI draft: four axes L/F (drive), E/P (focus), R/T (expression), S/K (attitude) giving 16 four-letter codes; pending developer confirmation.

## Watch out
- Content scripts can technically read chrome.storage.local; ours never import settings, and Construction should check whether the local area's access level can be restricted to trusted contexts.

In the code:
- 02-elaboration/message-contract.md sections 2-6; 02-elaboration/data-model.md sections 1-5
