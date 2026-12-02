# 공통 메시지 계약

- Issue: #18
- 상태: 확정 (Construction 구현 기준). 변경은 이 문서와 `chrome-extension/lib/contract/`를 같은 시기에 고치고, Shared Memory에 `[lock]`을 남긴 뒤 한 PR에서 한다.
- 코드: `zeta-mirror/chrome-extension` → `lib/contract/messages.ts`, `lib/contract/model.ts`
- 입력: [Use Case 명세](../01-inception/use-case-specification.md) 7장 시스템 오퍼레이션, [개념 아키텍처](../01-inception/conceptual-architecture.md) 3장, [LLM 결정](llm-decision.md), [데이터 모델](data-model.md)

## 1. 원칙

- frontend(Side Panel UI)와 core(background, content script)는 **이 문서의 메시지로만** 대화한다. UI는 저장소와 LLM을 직접 부르지 않는다.
- 모든 요청은 `{ type, payload }`이고, 모든 응답은 `Result`다.

```ts
type Result<T> = { ok: true; data: T } | { ok: false; error: { code: ErrorCode; message: string } };
```

- `message`는 사용자에게 그대로 보여줄 수 있는 한국어 문장이다. API 키, 채팅 원문, iframe 주소를 넣지 않는다.
- 요청 이름은 `영역/동작` 형식이다. 영역: `chats`, `analysis`, `consent`, `avatar`, `mirror`, `house`, `data`, `settings`, `reader`.

## 2. UI → background 요청

| type | payload | 응답 data | 시스템 오퍼레이션 | UC |
| --- | --- | --- | --- | --- |
| `chats/list` | — | `ChatSummary[]` | `openZbtiTab()` | UC-01 1 |
| `chats/addCurrent` | `{ tabId }` | `ChatSummary` | `addCurrentChat()` | UC-01 3 |
| `chats/stop` | `{ chatId }` | `ChatSummary` | `addCurrentChat()`의 수집 중지 | UC-01 4a |
| `chats/remove` | `{ chatId }` | `null` | `removeChat(chatId)` | UC-01 4a |
| `analysis/preview` | — | `AnalysisPreview` | `requestAnalysis()` | UC-01 6~7 |
| `consent/give` | `{ provider }` | `Consent` | `giveConsent()` | UC-01 7, UC-03 2 |
| `consent/revoke` | — | `null` | `revokeConsent()` | UC-04 |
| `analysis/run` | — | `AnalysisResult` | 분석 요청 처리, `retryAnalysis()` | UC-01 8~10, 8a |
| `analysis/latest` | — | `AnalysisResult \| null` | 결과 다시 보기 | UC-01 9 |
| `avatar/get` | — | `AvatarState \| null` | `openAvatarEditor()` | UC-02 1~2 |
| `avatar/save` | `{ profile }` | `AvatarState` | `saveAvatar()` | UC-02 4~5 |
| `avatar/setImage` | `{ image \| null }` | `AvatarState` | 프로필 사진 설정·해제 (브라우저에만 저장, LLM 미전송) | UC-02 |
| `mirror/start` | — | `MirrorSession` | `startMirrorChat()` | UC-03 1~3 |
| `mirror/send` | `{ text, retry? }` | `MirrorTurn` | `sendMessage(text)`, `retrySend()` | UC-03 4~7, 5a |
| `data/list` | — | `StoredDataSummary` | `listStoredData()` | UC-04 |
| `data/delete` | `{ target }` | `null` | `deleteData(target)` | UC-04 |
| `settings/get` | — | `SettingsView` | 설정 화면 표시 | UC-06 |
| `settings/saveApiKey` | `{ provider, apiKey }` | `SettingsView` | `saveApiKey(key)` | UC-06 |
| `settings/deleteApiKey` | — | `SettingsView` | 키 삭제 | UC-06 |
| `house/get` | — | `HouseState \| null` | My House 보기 | UC-05 |
| `house/save` | `{ objects, avatar }` | `HouseState` | 가구·추억 소품·캐릭터 옮기기, 놓기, 치우기 | UC-05 |
| `house/reset` | `{ theme }` | `HouseState` | 테마 기본 배치로 다시 꾸미기 (AI 추천 배치로 되돌리기 포함) | UC-05 |

UI에서만 처리하고 메시지가 없는 오퍼레이션:

| 오퍼레이션 | 이유 |
| --- | --- |
| `declineConsent()` | 아무것도 보내지 않고 이전 화면으로 돌아가기만 한다 |
| `updateAvatarField(field, value)` | 저장 전 편집 상태는 UI가 가진다 |
| `resetAvatarField(field)` | `avatar/get`이 돌려준 `generated` 값으로 UI가 되돌린다 |

## 3. background → UI 알림

| type | payload | 쓰는 때 |
| --- | --- | --- |
| `chats/updated` | `ChatSummary` | 수집 중인 채팅에 메시지가 추가되거나 상한에 도달했을 때 |

UI는 이 알림을 받아 모은 메시지 수를 갱신한다 (UC-01 4).

## 4. content script ↔ background

| type | 방향 | payload | 설명 |
| --- | --- | --- | --- |
| `reader/start` | background → 채팅 iframe | `{ chatId }` | 이 프레임에서 수집 시작 |
| `reader/stop` | background → 채팅 iframe | `{ chatId }` | 수집 중지 |
| `reader/messages` | 채팅 iframe → background | `{ chatId, source, messages }` | 화면에 새로 나타난 메시지 묶음 |
| `reader/error` | 채팅 iframe → background | `{ chatId, code }` | 화면 구조를 읽지 못함 (`NOT_ZETA_CHAT`, `READER_FAILED`) |

- content script는 **API 키, 동의 기록, 분석 결과를 받지도 읽지도 않는다.** 채팅 iframe에서 돌아가는 코드는 `lib/contract/`의 타입과 reader 코드만 가져온다.
- content script는 스크롤·클릭·페이지 이동을 하지 않는다 ([채팅 읽기 PoC](chat-reader-poc.md) P1).

## 5. 오류 코드

| code | 뜻 | 사용자 안내 예 | 관련 확장 흐름 |
| --- | --- | --- | --- |
| `NOT_ZETA_CHAT` | 현재 탭이 제타 채팅 화면이 아님 | 제타 채팅 화면에서 다시 시도해 주세요 | UC-01 3a |
| `READER_FAILED` | 채팅 화면 구조를 읽지 못함 | 채팅을 읽지 못했어요. 페이지를 새로고침한 뒤 다시 담아 주세요 | UC-01 3a |
| `LIMIT_REACHED` | 분량 상한(60,000자) 도달 | 분석할 수 있는 분량을 다 채웠어요 | UC-01 4b |
| `NO_CHATS` | 담긴 채팅 없음 | 먼저 채팅을 담아 주세요 | UC-01 6a |
| `NO_API_KEY` | API 키 없음 | 설정에서 API 키를 입력해 주세요 | UC-01 6b, UC-03 1a |
| `CONSENT_REQUIRED` | 동의 기록 없음 | 외부 전송에 동의해야 분석할 수 있어요 | UC-01 7, UC-03 2 |
| `NO_AVATAR` | 아바타 없음 | 먼저 ZBTI 분석을 받아 주세요 | UC-03 사전 조건 |
| `INVALID_INPUT` | 아바타 필수 항목 누락·길이 초과 | 표시된 항목을 확인해 주세요 | UC-02 5a |
| `LLM_AUTH` | API 키 오류 | API 키가 올바르지 않아요 | UC-01 8a |
| `LLM_RATE_LIMIT` | 요청 한도 초과 | 요청이 많아요. 잠시 뒤 다시 시도해 주세요 | UC-01 8a, UC-03 5a |
| `LLM_UNAVAILABLE` | 네트워크 오류, 제공자 과부하, 시간 초과 | AI 서버가 응답하지 않아요. 다시 시도해 주세요 | UC-01 8a, UC-03 5a |
| `LLM_REFUSED` | 제공자가 안전 정책으로 응답 거절 | 이 내용으로는 결과를 만들 수 없어요 | UC-01 8a |
| `LLM_BAD_RESPONSE` | 응답이 정해진 형식에 맞지 않음 | 결과를 만들지 못했어요. 다시 시도해 주세요 | UC-01 8b |
| `STORAGE_FAILED` | 저장소 읽기·쓰기 실패 | 저장하지 못했어요 | 전체 |
| `UNKNOWN` | 그 외 | 알 수 없는 오류가 났어요 | 전체 |

## 6. LLM 제공자 어댑터

LLM Gateway는 아래 인터페이스 하나로 제공자를 바꿔 끼운다 ([LLM 결정](llm-decision.md) 2장).

```ts
interface LlmProvider {
  id: 'gemini' | 'claude' | 'mock';
  analyze(input: AnalysisInput): Promise<AnalysisOutput>; // ZBTI + 근거 + 아바타 초안
  reply(input: MirrorReplyInput): Promise<string>;         // Mirror Chat 응답 한 번
}
```

- 어댑터는 실패를 위 오류 코드(`LLM_*`)로 바꿔 던진다. 제공자 원문 오류와 키는 밖으로 내보내지 않는다.
- `mock`은 키 없이 동작하며, 정해진 예시 결과를 약간의 지연과 함께 돌려준다. 오류 상황 시험을 위해 지정한 오류 코드를 낼 수 있다.
- 입력 데이터 구성(무엇을 보내는지)은 [데이터 모델](data-model.md) 5장을 따른다.

## 7. 오퍼레이션 추적 확인

Use Case 명세 7장의 시스템 오퍼레이션(분석 요청 처리 포함)이 모두 2장의 요청 또는 "UI에서만 처리" 표에 대응한다.
