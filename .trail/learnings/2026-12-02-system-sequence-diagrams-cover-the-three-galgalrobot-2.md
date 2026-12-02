---
title: "System sequence diagrams cover the three Must use cases, and UC-01 collects chat messages while the user views them"
author: Galgalrobot
date: 2026-12-02
branch: docs/chat-collect-flow
cost: { minutes: 1, tokens: 3302 }
id: l-62d75787
scope: repo
status: active
replaces: l-49db211f
src: agent
touches:
  - 01-inception/diagrams/system-sequence.drawio
  - 01-inception/use-case-specification.md
---

## Decided
- One .drawio file with three pages (UC-01, UC-02, UC-03). UC-04 has no external interaction, so it has no SSD; its operations are only listed in the spec.
- UC-01 no longer reads Zeta's chat list on tab open. It loops addCurrentChat() per chat, and inside it the Zeta page (external lifeline) delivers messages that appear while the user scrolls or plays. requestAnalysis() then uses the collected chats.
- Consent stays a user-to-system operation shared by UC-01 and UC-03; UC-03 asks only when no consent record exists.
- Operation names are design identifiers, not code function names.

## Watch out
- Long return-message labels overflow past the actor lifeline in draw.io; keep them short and check the PNG export per page (-p 1..3).

In the code:
- 01-inception/diagrams/system-sequence.drawio page UC-01 ZBTI 분석받기
- 01-inception/use-case-specification.md section 7
