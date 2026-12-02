---
title: "Claude Opus 5.5 for everything, text-only avatar, a 60k-character cap, and mock mode until credits are bought"
author: Galgalrobot
date: 2026-12-02
branch: docs/17-llm-decision
cost: { minutes: 1, tokens: 13228 }
id: l-9fb83312
scope: repo
status: active
src: agent
---

## Decided
- Provider Anthropic, model claude-opus-5-5 for analysis, avatar generation and Mirror Chat (effort medium for analysis, low for chat). Haiku 5.5 for chat is an option the developer decides after live comparison.
- My Avatar is a text profile because the Claude API cannot generate images.
- Collected chats are capped at 60,000 characters for cost and latency, assuming about one token or fewer per Korean character; the ratio is unmeasured.
- Development continues in a mock mode; live calls wait until the developer buys API credits (chrome-extension#7).

## Tried and ruled out
- Using the developer's ChatGPT or Gemini subscriptions: consumer plans do not include API access. Gemini's free API tier is kept as a fallback, with a note that free-tier data may be used by Google.

## Watch out
- Re-measure tokens per character and update the cap when live calls run.

In the code:
- 02-elaboration/llm-decision.md sections 1-6; 01-inception/conceptual-architecture.md Q1, Q2, Q4
