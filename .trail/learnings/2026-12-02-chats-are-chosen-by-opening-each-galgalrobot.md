---
title: "Chats are chosen by opening each one and pressing add, not from a list"
author: Galgalrobot
date: 2026-12-02
branch: docs/chat-collect-flow
cost: { minutes: 2, tokens: 26345 }
id: l-a53b1829
scope: repo
status: active
src: agent
touches:
  - 01-inception/use-case-specification.md
  - 01-inception/vision-and-scope.md
---

## Decided
- The developer adopted the PoC proposal: the user opens a chat in Zeta and presses "이 채팅 담기"; while they scroll (normal chat) or play (visual novel), only messages that appear on screen are collected. Repeat for more chats, then analyze one or more collected chats.
- System operations changed: selectChat(chatId) was replaced by addCurrentChat() and removeChat(chatId); openZbtiTab() now shows collected chats instead of reading Zeta's list.
- Concept architecture Q3 is resolved and Q6 (terms) is accepted as a risk handled by passive collection and sending as little as possible.

## Tried and ruled out
- Picking several chats from Zeta's room list and analyzing them at once: the list page holds only titles and links, and opening chats automatically would look like automation under Zeta's terms.

In the code:
- 01-inception/use-case-specification.md UC-01 main scenario and extensions 3a-8b, UC-I1, section 7
- 01-inception/vision-and-scope.md flow step 2 and the 채팅 담기 row; 01-inception/conceptual-architecture.md sections 2, 3, 6
