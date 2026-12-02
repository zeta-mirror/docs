---
title: "System sequence diagrams cover the three Must use cases, one page each, with Zeta and the LLM as external lifelines"
author: Galgalrobot
date: 2026-12-02
branch: docs/5-system-sequence
cost: { minutes: 2, tokens: 31260 }
id: l-49db211f
scope: repo
status: active
src: agent
touches:
  - 01-inception/use-case-specification.md
---

## Decided
- One .drawio file with three pages (UC-01, UC-02, UC-03). UC-04 has no external interaction, so it has no SSD; its operations are only listed in the spec.
- Reading the Zeta page is drawn as a system-to-external-system message (the page is an external actor), at two points: listing chats on tab open, and reading selected chat contents on requestAnalysis.
- Consent is a user-to-system operation (giveConsent / declineConsent) shared by UC-01 and UC-03; UC-03 asks only when no consent record exists. Whether consent is per-analysis or once is still left to the architecture step.
- Operation names (openZbtiTab, requestAnalysis, sendMessage, ...) are design identifiers, not code function names.

## Watch out
- Long return-message labels overflow past the actor lifeline in draw.io; keep them short and check the PNG export per page (-p 1..3).

In the code:
- 01-inception/diagrams/system-sequence.drawio pages: UC-01 ZBTI 분석받기, UC-02 My Avatar 편집하기, UC-03 Mirror Chat 하기
- 01-inception/use-case-specification.md section 7 system operations table
