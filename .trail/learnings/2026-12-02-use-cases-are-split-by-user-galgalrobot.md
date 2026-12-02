---
title: "Use cases are split by user goal, with chat import and consent as shared included steps"
author: Galgalrobot
date: 2026-12-02
branch: docs/4-use-case
cost: { minutes: 2, tokens: 34160 }
id: l-51c08c3e
scope: repo
status: active
src: agent
touches:
  - 01-inception/use-case-specification.md
---

## Decided
- ZBTI result and My Avatar are produced in one use case (UC-01) because the developer's flow generates them together; editing (UC-02) and Mirror Chat (UC-03) are separate user goals.
- Chat import (UC-I1) and external-send consent (UC-I2) are «include» use cases; consent is included by both UC-01 and UC-03 because Mirror Chat also sends avatar settings and messages to the LLM.
- Avatar edit fields (name, personality, tone, situation, environment) are a proposal from the developer's "상황이나 환경, like Zeta character creation" remark, pending review.
- Numeric limits (selection size, chat history length) are left to Elaboration because they depend on the undecided LLM provider.

## Watch out
- draw.io desktop is installed at /Applications/draw.io.app; export a PNG with its CLI and look at it before committing a .drawio, since overlapping edges are not visible from the XML.

In the code:
- 01-inception/use-case-specification.md sections 2-6
- 01-inception/diagrams/use-case.drawio; export: /Applications/draw.io.app/Contents/MacOS/draw.io -x -f png -o out.png <file>.drawio
