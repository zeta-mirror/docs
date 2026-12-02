---
title: "Users bring their own LLM key, consent is asked once, and one gateway is the only way out of the browser"
author: Galgalrobot
date: 2026-12-02
branch: docs/6-conceptual-architecture
cost: { minutes: 9, tokens: 58266 }
id: l-a7c06583
scope: repo
status: active
src: agent
touches:
  - 01-inception/conceptual-architecture.md
---

## Decided
- The developer chose user-provided API keys (BYOK) because this is a pre-interview assignment tested by the developer; the key stays in the browser and goes only to the LLM API. This added UC-06 (API key setup) and a Must row in Vision & Scope.
- Consent for external sending is asked once and recorded; it can be revoked from the data screen (UC-04), which blocks sending until consent is given again.
- All outbound calls pass Consent Gate then LLM Gateway in the service worker; the content script inside the Zeta page never receives the API key or results.
- frontend/core split: Side Panel UI is frontend; chat reader, router, core domain, consent gate, gateway and storage are core. The only shared contract is the system-operation message names and shapes, to be fixed first in Elaboration so both sides can build in parallel.

## Tried and ruled out
- Asking consent on every analysis: the developer chose once.
- A backend proxy for the LLM key: ruled out by the no-backend constraint and BYOK.

In the code:
- 01-inception/conceptual-architecture.md sections 1 (D1-D5), 3 (operation allocation), 5 (split), 6 (Q1-Q6 for Elaboration)
- 01-inception/use-case-specification.md UC-06, UC-I2, saveApiKey / revokeConsent
