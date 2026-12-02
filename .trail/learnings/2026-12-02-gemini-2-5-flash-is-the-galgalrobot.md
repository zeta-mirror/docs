---
title: "Gemini 2.5 Flash is the default LLM with Claude kept as an adapter, and the Korean token ratio is 0.584 per character"
author: Galgalrobot
date: 2026-12-02
branch: docs/17-switch-to-gemini
cost: { minutes: 3, tokens: 22390 }
id: l-b7dd4336
scope: repo
status: active
replaces: l-9fb83312
src: agent
touches:
  - 02-elaboration/llm-decision.md
---

## Decided
- The developer supplied a Gemini API key, so Gemini became the default provider (gemini-2.5-flash) and Claude (claude-opus-5-5) stays as an alternative adapter; a mock adapter covers UI work. The adapter is chosen from the key the user enters.
- My Avatar stays a text profile for the MVP; Gemini image models exist, so an avatar image is a Could item.
- The 60,000-character cap is about 35k tokens at the measured 0.584 tokens per Korean character.
- The consent screen must name the provider and that free-tier data may be used by Google.

## Tried and ruled out
- gemini-flash-latest returned 503 (high demand) and gemini-3.5-flash did not answer within 60 seconds; gemini-2.5-flash answered in about 1.1 s with a valid JSON schema response.

## Watch out
- Alias models can be served by another version (gemini-2.5-flash answered as gemini-3.5-flash-lite); record modelVersion from each response.
- Free-tier rate limits and demand spikes are a real risk for the demo.
- The key lives only in the developer's browser storage and a session scratch file; never commit or log it.

In the code:
- 02-elaboration/llm-decision.md sections 1, 2, 7; 01-inception/conceptual-architecture.md Q1, Q4 and LLM Gateway row
