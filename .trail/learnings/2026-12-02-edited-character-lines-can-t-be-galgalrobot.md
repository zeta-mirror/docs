---
title: "Edited character lines can't be detected, so analysis uses the final visible conversation across several chats"
author: Galgalrobot
date: 2026-12-02
branch: docs/2-business-modeling
cost: { minutes: 1, tokens: 1615 }
id: l-425d7265
scope: repo
status: active
replaces: l-071c3fa5
src: agent
touches:
  - 01-inception/business-modeling.md
---

## Decided
- The developer confirmed that when a user edits a character's line in Zeta, the screen shows no marker, like editing a message in a chat app. Edit history is not used as a play-style signal.
- Character lines on screen may contain text the user wrote; analysis works on the final visible conversation and the result screen should state this limit.
- The analysis unit is several Zeta conversations (chats with characters), chosen together. "대화" in these docs means a Zeta chat, never the developer's collaboration with Claude Code or Codex.

## Tried and ruled out
- Treating user-edited lines as the strongest play-style signal: ruled out because edits can't be told apart in the page.

## Watch out
- Asking the developer about "대화" without saying it means a Zeta chat caused confusion with agent collaboration; define the term when asking.

In the code:
- 01-inception/business-modeling.md sections 2.2, 5 (대화, 대사 수정), 6.2, 8
