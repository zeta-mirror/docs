# ZETA MIRROR — Design Docs

> 수많은 캐릭터를 만나온 당신, 이제 당신이라는 캐릭터를 만날 시간.

ZETA MIRROR는 제타에서 AI 캐릭터와 나눈 대화를 바탕으로 플레이 성향(ZBTI)을 분석하고, 그 성향을 반영한 가상의 자아와 대화하는 크롬 익스텐션이다. 스캐터랩 Product Engineer 채용 사전과제를 위한 비공식 개인 MVP이며, 스캐터랩의 공식 제품이 아니다.

이 저장소는 요구사항·설계 산출물을 관리한다. 제품 코드는 [zeta-mirror/chrome-extension](https://github.com/zeta-mirror/chrome-extension)에 있다.

- 개발 방법론: Lightweight Unified Process
- 개발 전략: GitHub Flow + AI Multi-Agent Collaboration (Claude Code, Codex)
- 작업 관리: [GitHub Project — ZETA MIRROR Development](https://github.com/orgs/zeta-mirror/projects/1)

## Milestones

| 단계 | 마감 | 주요 산출물 |
| --- | --- | --- |
| Inception | 2026-12-02 | Business Modeling, Vision & Scope, Use Case, SSD, 개념 아키텍처, AI Agent Orchestration |
| Elaboration | 2026-12-03 | 상세 아키텍처, Design Sequence Diagram, 기술 PoC |
| Construction | 2026-12-05 | ZBTI · Mirror Chat 구현, 교차 리뷰 |
| Transition | 2026-12-05 | 통합 테스트, 문서, Release |

## 디렉터리 구조

산출물 파일은 담당 Issue의 PR에서 생성한다. 아직 생성되지 않은 파일은 (예정)으로 표시한다.

```text
docs/
├── README.md
├── AGENTS.md                         # 에이전트 공통 진입점 (Claude Code · Codex)
├── 01-inception/
│   ├── business-modeling.md          # #2
│   ├── vision-and-scope.md           # #3
│   ├── use-case-specification.md     # #4, #5
│   ├── conceptual-architecture.md    # #6
│   └── diagrams/
│       ├── use-case.drawio               # #4
│       ├── system-sequence.drawio        # #5
│       ├── conceptual-architecture.drawio # #6
│       └── ai-orchestration.drawio       # #7
├── 02-elaboration/
│   ├── chat-reader-poc.md            # chrome-extension#3
│   ├── llm-decision.md               # #17
│   ├── message-contract.md           # #18
│   ├── data-model.md                 # #18
│   ├── elaboration-review.md         # #20
│   └── diagrams/
│       └── design-sequence.drawio    # #19 (UC-01 담기·분석, UC-03)
├── 03-construction/
├── 04-transition/
└── conventions/
    ├── git-workflow.md               # 브랜치 · 커밋 · PR 규칙
    └── agent-collaboration.md        # 에이전트 협업 · 핸드오프 규칙
```

다이어그램은 diagrams.net(draw.io)에서 편집 가능한 `.drawio` 원본으로 관리한다.

## Inception 작업 순서

| # | Issue | 선행 |
| --- | --- | --- |
| 1 | [Chore] 프로젝트 문서 및 협업 환경 초기화 | — |
| 2 | [Docs] Business Modeling 및 문제 정의 | #1 |
| 3 | [Docs] Vision & Scope 정의 | #2 |
| 4 | [Docs] Use Case Diagram 및 명세서 작성 | #3 |
| 5 | [Docs] System Sequence Diagram 작성 | #4 |
| 6 | [Docs] 제품 개념 아키텍처 설계 | #5 |
| 7 | [Docs] AI Agent Orchestration 설계 | #1, #6 |
| 8 | [Docs] Inception 산출물 검토 | #2 ~ #7 |

## 협업 규칙

- [Git 워크플로](conventions/git-workflow.md)
- [에이전트 협업](conventions/agent-collaboration.md)
