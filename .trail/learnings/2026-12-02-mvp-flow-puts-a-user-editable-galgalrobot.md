---
title: MVP flow puts a user-editable avatar between analysis and Mirror Chat
author: Galgalrobot
date: 2026-12-02
branch: docs/3-vision-and-scope
cost: { minutes: 1, tokens: 16071 }
id: l-45d0dc4d
scope: repo
status: active
src: agent
touches:
  - 01-inception/vision-and-scope.md
---

## Decided
- The developer set the MVP flow: ZBTI tab, pick one or more Zeta chats (visual novel or normal, the user chooses), consent, AI generates ZBTI plus My Avatar, the user edits the avatar like creating a Zeta character, then a button starts Mirror Chat.
- My Avatar moved from Medium to Must; avatar editing is Must. The reason given for editing is user freedom; do not frame it as correcting AI mistakes, by the developer's request.
- My House / Memory is Could, added last only if time remains. Reverse Mirror is Won't for this MVP because it is not in the developer's flow.

## Tried and ruled out
- Limiting analysis to visual novel mode only: the developer wants both modes selectable.

## Watch out
- Whether My Avatar is a text profile or also an image changes cost and timeline; it is left undecided for the architecture step.

In the code:
- 01-inception/vision-and-scope.md sections 3 (flow), 4 (MoSCoW), 6 (success criteria S1-S8)
