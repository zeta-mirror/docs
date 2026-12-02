# 제품 개념 아키텍처

- Issue: #6
- 상태: 초안 (개발자 검토 전)
- 다이어그램: [`diagrams/conceptual-architecture.drawio`](diagrams/conceptual-architecture.drawio)
- 입력: [Use Case 명세](use-case-specification.md) 7장 시스템 오퍼레이션, [Vision & Scope](vision-and-scope.md) 제약
- 범위: 확장 프로그램을 이루는 논리 구성요소, 책임, 데이터 흐름, 외부 전송 경계. 기술 선택과 상세 설계는 Elaboration에서 정한다. 개발 에이전트 협업 구조는 #7에서 다룬다.

## 1. 결정 사항 (2026-12-02)

| # | 결정 | 근거 |
| --- | --- | --- |
| D1 | LLM 호출은 **사용자가 입력한 API 키**로 한다. 키는 사용자 브라우저에만 저장한다 | 개발자 결정. 면접 전 과제로 테스트하는 범위 |
| D2 | 외부 전송 동의는 **처음 한 번** 받고 기록한다. 사용자는 설정에서 동의를 철회할 수 있다 | 개발자 결정 |
| D3 | 별도 백엔드 서버를 두지 않는다. 확장 프로그램이 LLM API를 직접 호출한다 | Notion, Vision & Scope |
| D4 | 제타 화면은 Content Script가 **읽기만** 한다. 비공개 API와 인증 토큰은 쓰지 않는다 | Notion 제약, NFR-05 |
| D5 | 외부로 나가는 요청은 **LLM Gateway 한 곳**에서만 보낸다. 그 앞에 Consent Gate를 둔다 | NFR-01 |

D1에 따라 Use Case에 UC-06 API 키 설정하기를 추가했고, D2에 따라 UC-I2의 동의 단위를 확정했다 ([Use Case 명세](use-case-specification.md)).

## 2. 구성요소와 책임

| 구성요소 | 위치 | 책임 | Area |
| --- | --- | --- | --- |
| Side Panel UI | 확장 프로그램 사이드 패널 | 모든 화면(ZBTI 탭, 채팅 선택, 동의, 결과, 아바타 편집, Mirror Chat, 설정). 사용자 입력을 시스템 오퍼레이션 메시지로 보낸다 | `area:frontend` |
| Content Script: Chat Reader | 제타 채팅 iframe 안 (`frame.pingpong.ai`, `labs.zeta-ai.io`) | 담기 중인 채팅에서 화면에 나타난 메시지를 모아 보낸다. 화자 종류·캐릭터 이름 구분, 비주얼 노벨·일반 채팅 구분. 스크롤·클릭을 스스로 하지 않는다 | `area:core` |
| Message Router | Service Worker | UI와 Content Script 사이 메시지를 중계하고 해당 도메인 기능을 부른다 | `area:core` |
| Core Domain | Service Worker | ZBTI Analyzer, Avatar Generator, Mirror Chat Engine. 프롬프트를 만들고 LLM 응답의 형식을 검사한다 | `area:core` |
| Consent Gate | Service Worker | 동의 기록이 없으면 외부 전송을 막는다 | `area:core` |
| LLM Gateway | Service Worker | 사용자 API 키로 LLM API를 호출한다. 제공자 어댑터(`gemini`, `claude`, `mock`)를 둔다. 외부로 나가는 유일한 출구 | `area:core` |
| Local Storage | 사용자 브라우저 | ZBTI 결과, 아바타, 대화 기록, 설정(API 키, 동의 기록) 저장 | `area:core` |

Notion 설계안의 기술 후보: Side Panel UI는 React / TypeScript, 확장 프로그램 구성은 WXT / Manifest V3, 저장은 IndexedDB, 응답 검사는 Zod. 확정은 Elaboration PoC 후 한다.

## 3. 시스템 오퍼레이션 할당

| 오퍼레이션 | 담당 구성요소 (처리 순서) |
| --- | --- |
| `openZbtiTab()` | UI → Router → Local Storage (담긴 채팅 목록) |
| `addCurrentChat()` | UI → Router → Chat Reader(제타 채팅 iframe 안, 화면에 나타난 메시지 수집) → Router → Local Storage |
| `removeChat(chatId)` | UI → Router → Local Storage |
| `requestAnalysis()` | UI → Router → Local Storage(담긴 채팅) → UI (전송 범위 미리보기) |
| `giveConsent()` | UI → Router → Consent Gate → Local Storage |
| `declineConsent()` | UI (전송 없이 이전 화면) |
| (분석 요청 처리) | Router → Core Domain(ZBTI Analyzer, Avatar Generator) → Consent Gate → LLM Gateway → Core Domain(형식 검사) → Local Storage |
| `retryAnalysis()` | UI → Router → (분석 요청 처리와 같음) |
| `openAvatarEditor()` | UI → Router → Local Storage |
| `updateAvatarField(field, value)` | UI (편집 중인 값만 관리) |
| `resetAvatarField(field)` | UI (생성 당시 값은 아바타와 함께 저장됨) |
| `saveAvatar()` | UI → Router → Core Domain(입력 검사) → Local Storage |
| `startMirrorChat()` | UI → Router → Consent Gate(동의 기록 확인) → Local Storage(아바타, 이전 대화) |
| `sendMessage(text)` | UI → Router → Core Domain(Mirror Chat Engine) → Consent Gate → LLM Gateway → Local Storage |
| `retrySend()` | UI → Router → (sendMessage와 같음) |
| `listStoredData()` | UI → Router → Local Storage |
| `deleteData(target)` | UI → Router → Local Storage |
| `saveApiKey(key)` (UC-06) | UI → Router → Local Storage |
| `revokeConsent()` (UC-04) | UI → Router → Consent Gate → Local Storage |

## 4. 데이터 흐름과 외부 전송 경계

| 데이터 | 출발 | 도착 | 외부 전송 |
| --- | --- | --- | --- |
| 채팅 목록, 채팅 내용 | 제타 화면 (Chat Reader) | Service Worker | 아니오 (브라우저 안) |
| 선택한 채팅 내용 | Core Domain | LLM API | **예**, 동의 후 |
| 아바타 설정, Mirror Chat 메시지·이력 | Core Domain | LLM API | **예**, 동의 후 |
| ZBTI 결과, 아바타, 대화 기록 | Core Domain | Local Storage | 아니오 |
| API 키 | UI | Local Storage → LLM Gateway | LLM API 인증에만 쓴다. 제타 화면과 Content Script로는 보내지 않는다 |

- 외부 전송 경계는 LLM Gateway와 LLM API 사이 한 곳이다.
- Content Script는 제타 페이지 안에서 실행되므로 API 키와 분석 결과를 받지 않는다.
- 사용자가 동의를 철회하거나 데이터를 삭제하면 이후 외부 전송은 다시 동의할 때까지 막힌다.

## 5. frontend / core 분할 기준

병렬 작업(#7)의 분할 기준 후보다.

| 구분 | 구성요소 | 다른 쪽과의 접점 |
| --- | --- | --- |
| `area:frontend` | Side Panel UI | 시스템 오퍼레이션 메시지를 보내고 결과 메시지를 받는다 |
| `area:core` | Chat Reader, Message Router, Core Domain, Consent Gate, LLM Gateway, Local Storage 접근 | 같은 메시지를 받아 처리한다 |

- 두 영역이 공유하는 것은 **시스템 오퍼레이션 메시지의 이름과 데이터 형식**뿐이다. 이 형식을 먼저 확정하면 UI와 core를 동시에 만들 수 있다.
- 메시지 형식의 구체적인 정의(필드, 오류 형식)는 Elaboration에서 정한다.

## 6. 미결정 사항 (Elaboration PoC로 넘김)

| # | 항목 | 영향 |
| --- | --- | --- |
| Q1 | ~~LLM 제공자와 모델~~ → Gemini `gemini-2.5-flash` 기본, Claude 대안 ([LLM 결정](../02-elaboration/llm-decision.md)) | 해결 |
| Q2 | ~~My Avatar 형태~~ → 텍스트 프로필 ([LLM 결정](../02-elaboration/llm-decision.md)) | 해결 |
| Q3 | ~~제타 화면에서 두 모드의 채팅을 읽을 수 있는지~~ → 일반 채팅 가능, 비주얼 노벨 부분 가능. 담기 방식으로 결정 ([PoC](../02-elaboration/chat-reader-poc.md)) | 해결 |
| Q4 | ~~채팅 분량 상한~~ → 60,000자 (약 3.5만 토큰, 실측 비율) ([LLM 결정](../02-elaboration/llm-decision.md)) | 해결 |
| Q5 | ~~저장소 세부~~ → 전부 `chrome.storage.local`, API 키 보호 방식 기록 ([데이터 모델](../02-elaboration/data-model.md) 1장) | 해결 |
| Q6 | 이용약관: 명시적 금지 없음, 자동화·제3자 콘텐츠 조항 위험 → 수동 수집과 전송 최소화로 대응 ([PoC](../02-elaboration/chat-reader-poc.md) 3장) | 위험 수용 |
