# ZETA MIRROR — Design Docs

> 수많은 캐릭터를 만나온 당신, 이제 당신이라는 캐릭터를 만날 시간.

제타에서 캐릭터와 나눈 채팅으로 **나의 플레이 성향(ZBTI)** 을 찾고, 그 성향을 닮은 **나만의 아바타**를 다듬어 **다시 대화(Mirror Chat)** 하는 크롬 확장 프로그램의 요구사항·설계·결정 기록입니다.

스캐터랩 Product Engineer 채용 사전과제로 만든 **비공식 개인 프로젝트**이며, 스캐터랩의 공식 제품이 아닙니다.

| 바로가기 | |
| --- | --- |
| 결과물 (설치·실행 README) | [zeta-mirror/chrome-extension](https://github.com/zeta-mirror/chrome-extension) |
| 설치 파일 | [최신 Release](https://github.com/zeta-mirror/chrome-extension/releases/latest) |
| 통합 테스트 보고서 | [04-transition/test-report.md](04-transition/test-report.md) |
| 결과물 설명서 초안 | [04-transition/result-description-draft.md](04-transition/result-description-draft.md) |
| 작업 관리 | [GitHub Project](https://github.com/orgs/zeta-mirror/projects/1) |

## 한눈에 보기

```text
채팅 담기 → 외부 전송 동의 → ZBTI 분석·근거 → My Avatar 다듬기 → Mirror Chat · My House
```

- **문제:** 제타 사용자는 캐릭터와 대화하고 대사를 직접 고치며 시나리오를 만드는 "공동 작가"지만, 그 과정에서 드러나는 자신의 플레이 성향을 돌아볼 방법이 없다.
- **해결:** 내가 쓴 메시지를 근거로 4축 16유형의 ZBTI를 보여주고, 그 성향을 닮은 아바타를 직접 다듬어 다시 대화하게 한다.
- **원칙:** 내가 본 메시지만 담는다(자동 스크롤·클릭 없음) · 보내기 전에 범위를 보여주고 동의를 받는다 · 데이터는 브라우저에만 둔다.

## 개발 과정 (Lightweight Unified Process)

| 단계 | 기간 | 산출물 |
| --- | --- | --- |
| **Inception** | 12/02 | [Business Modeling](01-inception/business-modeling.md) · [Vision & Scope](01-inception/vision-and-scope.md) · [Use Case 명세](01-inception/use-case-specification.md) · [Use Case Diagram](01-inception/diagrams/use-case.drawio) · [System Sequence](01-inception/diagrams/system-sequence.drawio) · [개념 아키텍처](01-inception/conceptual-architecture.md) ([다이어그램](01-inception/diagrams/conceptual-architecture.drawio)) · [AI Agent Orchestration](01-inception/diagrams/ai-orchestration.drawio) |
| **Elaboration** | 12/03 | [채팅 읽기 PoC](02-elaboration/chat-reader-poc.md) · [LLM 결정](02-elaboration/llm-decision.md) · [메시지 계약](02-elaboration/message-contract.md) · [데이터 모델](02-elaboration/data-model.md) · [Design Sequence](02-elaboration/diagrams/design-sequence.drawio) · [Elaboration 검토](02-elaboration/elaboration-review.md) |
| **Construction** | 12/03~05 | [chrome-extension PR 기록](https://github.com/zeta-mirror/chrome-extension/pulls?q=is%3Apr+is%3Amerged) (Issue #10~#18) |
| **Transition** | 12/03~05 | [통합 테스트 보고서](04-transition/test-report.md) · [결과물 설명서 초안](04-transition/result-description-draft.md) · [Releases](https://github.com/zeta-mirror/chrome-extension/releases) |

다이어그램(`.drawio`)은 [diagrams.net](https://app.diagrams.net)에서 열어 편집할 수 있습니다.

## 핵심 결정

| 결정 | 이유 | 문서 |
| --- | --- | --- |
| "이 채팅 담기": 사용자가 본 메시지만 수집 | 채팅 본문은 다른 도메인 iframe 안에 있고 화면에 보이는 메시지만 존재한다. 이용약관이 자동화·매크로를 금지한다 | [PoC](02-elaboration/chat-reader-poc.md) |
| 서버 없이 사용자 API 키 (BYOK), 외부 호출은 한 경로 | 대화 데이터를 서버에 두지 않는다. Consent Gate → LLM Gateway만 밖으로 나간다 | [개념 아키텍처](01-inception/conceptual-architecture.md) |
| 기본 AI는 Gemini, Claude·모의 모드로 교체 가능 | API 비용 문제로 제공자를 바꿨고, 바꿔 끼울 수 있게 설계해 코드 한 곳만 바뀌었다 | [LLM 결정](02-elaboration/llm-decision.md) |
| 내 메시지는 전부, 캐릭터 대사는 직전 한 줄만 전송 | 분석 대상은 나의 성향이고, 캐릭터 대사는 제작자의 콘텐츠다 | [데이터 모델](02-elaboration/data-model.md) 5장 |
| 근거는 실제 내 메시지 인용만 | AI가 근거를 지어내지 않도록 원문에 있는 인용만 남긴다 | [데이터 모델](02-elaboration/data-model.md) |
| ZBTI 4축 (전개 L/F · 관심 E/P · 표현 R/T · 태도 S/K) | 심리 진단이 아니라 제타에서 이야기를 만드는 방식을 나눈다 | [데이터 모델](02-elaboration/data-model.md) 3장 |
| 고친 대사는 분석 신호로 쓰지 않음 | 제타에서 고친 대사는 원래 대사와 구분되지 않는다 | [Business Modeling](01-inception/business-modeling.md) |

## 어려웠던 점과 해결 (요약)

| 문제 | 해결 |
| --- | --- |
| 채팅 화면인데 페이지 텍스트가 0자 | 본문이 `frame.pingpong.ai`·`labs.zeta-ai.io` iframe에 있음을 구조 탐색으로 확인, iframe에서 동작하는 리더 작성 |
| 지난 메시지가 화면 구조에 남지 않음 (가상 스크롤) | 스크롤하며 나타난 메시지를 고유 키로 모아 순서대로 정렬 (실측 40 → 65개) |
| "목록에서 골라 분석" 기획이 불가능 | "채팅을 열고 담기"로 흐름을 바꾸고 Use Case·순서도·아키텍처를 함께 수정 |
| API 결제 문제 | 제공자 교체 구조 덕분에 Gemini로 전환, 실측으로 모델 선정 |
| 테스트는 통과, 실제 크롬에서만 빈 화면 | 오류 화면을 먼저 넣어 원인(최신 Chrome `scrollIntoView`의 Promise 반환) 확인 후 수정·재발 방지 테스트 |
| 브라우저 자동화로 확장 프로그램 페이지를 열 수 없음 | 개발 빌드에만 들어가는 시험 통로로 실제 화면 검증 |
| AI가 축 점수 방향을 다르게 해석 | 고른 쪽 정도만 받고 위치는 코드가 계산 |
| 무료 API는 이미지 생성 불가 | ZBTI 규칙으로 그리는 캐릭터 얼굴 + 사진 업로드 |

자세한 과정은 [결과물 설명서 초안](04-transition/result-description-draft.md) 5장에 있습니다.

## AI 협업

- Claude Code가 요구사항 정리·설계·구현·테스트를 맡고, 개발자가 범위·ZBTI 축·전송 범위를 결정하고 실제 화면을 검증했다.
- 모든 변경은 Issue → 브랜치 → PR → Squash Merge로 남겼다. 규칙: [git-workflow](conventions/git-workflow.md) · [agent-collaboration](conventions/agent-collaboration.md)
- Codex는 사용량 제한으로 12/05부터 참여해 그 전 PR을 사후 리뷰한다. 교차 리뷰를 거쳤다고 기록하지 않았다.
- 작업 중 알아낸 원인과 결정은 [`.trail/learnings/`](.trail/learnings)에 남겼다.

## 디렉터리 구조

```text
docs/
├── README.md
├── AGENTS.md                          # 에이전트 공통 진입점 (Claude Code · Codex)
├── 01-inception/                      # 문제 정의, 비전·범위, Use Case, SSD, 개념 아키텍처
│   └── diagrams/                      # use-case · system-sequence · conceptual-architecture · ai-orchestration (.drawio)
├── 02-elaboration/                    # 채팅 읽기 PoC, LLM 결정, 메시지 계약, 데이터 모델, 검토
│   └── diagrams/                      # design-sequence (.drawio)
├── 03-construction/
├── 04-transition/                     # 통합 테스트 보고서, 결과물 설명서 초안
└── conventions/                       # Git 워크플로, 에이전트 협업 규칙
```
