---
title: "Design sequence diagrams put every LLM call behind the consent gate, and draw.io labels need escaped generics"
author: Galgalrobot
date: 2026-12-02
branch: docs/20-elaboration-review
cost: { minutes: 5, tokens: 26462 }
id: l-544932f5
scope: repo
status: active
src: agent
touches:
  - 02-elaboration/diagrams/design-sequence.drawio
---

## Decided
- design-sequence.drawio has three pages: UC-01-a chat collection, UC-01-b ZBTI analysis, UC-03 Mirror Chat; message names match the contract exactly.
- Every outbound LLM call, including each Mirror Chat turn, is preceded by Consent Gate assertAllowed(provider).

## Watch out
- draw.io labels use html=1, so generic types like Result<ChatSummary> vanish unless < and > are escaped as &lt; &gt; inside the label.

In the code:
- 02-elaboration/diagrams/design-sequence.drawio
