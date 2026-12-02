---
title: "Zeta chat text lives in cross-origin iframes and only on-screen messages exist, so the reader must collect passively"
author: Galgalrobot
date: 2026-12-02
branch: docs/ext3-chat-reader-poc
cost: { minutes: 2, tokens: 25581 }
id: l-9626de75
scope: repo
status: active
src: agent
touches:
  - 02-elaboration/chat-reader-poc.md
---

## Decided
- Normal chats render inside a frame.pingpong.ai iframe and visual novels inside a labs.zeta-ai.io iframe; a top-frame content script sees no chat text. Content scripts must match both iframe hosts with all_frames.
- The normal chat list is virtualized (about five message groups in the DOM); visual novel shows only the current line. Reading is therefore passive: collect what appears while the user scrolls or plays, deduped by data-key, never auto-scroll, auto-click or navigate.
- Proposed (pending developer decision): select chats by opening each one and pressing "이 채팅 담기" in the side panel, since the room list has only titles and links.

## Tried and ruled out
- Reading iframe console logs with the browser console tool: it only shows the top page's domain, so the probe relays its summary through the background to the top-frame content script.
- Treating the visual novel's document icon as a history log: it opens character diaries; no backlog was found.

## Watch out
- The iframe URL fragment may carry session data; never read or send it.
- Zeta's terms ban automation/macros (including manual imitation) and reverse engineering, and restrict using third-party content for personal gain; keep reading passive and minimize what goes to the LLM.
- Tailwind class names change easily; prefer role="log", aria-label="Chat messages", data-key and element order.

In the code:
- 02-elaboration/chat-reader-poc.md sections 2-4
