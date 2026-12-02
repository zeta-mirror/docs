---
title: "Avatar edit fields follow Zeta's public character profile layout"
author: Galgalrobot
date: 2026-12-02
branch: docs/4-use-case
cost: { minutes: 1, tokens: 9117 }
id: l-36ca7b58
scope: repo
status: active
src: agent
touches:
  - 01-inception/use-case-specification.md
---

## Decided
- UC-02 avatar edit fields mirror what Zeta's public character profile shows (연령, 종족, 성격 as keyword tags, 【외모】, 【Guest과의 관계】), plus 이름, 말투 and 환경 from the developer's "상황이나 환경" remark. 말투 stays required because Mirror Chat replies depend on it, even though the public profile doesn't show it.
- Zeta calls the user "Guest" in character relationship text, and character URLs live under /plots/.

## Tried and ruled out
- Reading Zeta's character creation form, terms, and my page: they need login or their links were not extractable from the public HTML, so only the public profile and home pages were used. No visual novel, line-editing, or play-style feature text appeared on public pages.

In the code:
- 01-inception/use-case-specification.md UC-02 편집 항목 table
- example profile: https://zeta-ai.io/ko/plots/668e914a-c3c7-4282-b3c7-8d3a7ed6d719/profile
