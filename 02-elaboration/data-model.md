# 데이터 모델과 저장 방식

- Issue: #18
- 상태: 확정 (3장 ZBTI 유형 체계는 2026-12-03 개발자 확인)
- 코드: `zeta-mirror/chrome-extension` → `lib/contract/model.ts`
- 관련: [메시지 계약](message-contract.md), [LLM 결정](llm-decision.md), [채팅 읽기 PoC](chat-reader-poc.md), 개념 아키텍처 Q5

## 1. 저장 위치 (Q5 결정)

| 데이터 | 저장소 | 이유 |
| --- | --- | --- |
| 담긴 채팅, 분석 결과, 아바타, Mirror Chat 기록, My House | `chrome.storage.local` | 상한 6만 자라 용량이 작다. IndexedDB보다 구현이 단순하다 |
| 설정: 제공자, API 키, 동의 기록 | `chrome.storage.local` | 브라우저를 다시 켜도 유지해야 한다 |

- 별도 서버나 클라우드 동기화(`storage.sync`)는 쓰지 않는다.
- **API 키 보호:** `storage.local`은 확장 프로그램의 content script도 기술적으로 읽을 수 있다. 우리 content script는 설정 모듈을 가져오지 않고 키를 요청하는 메시지도 없다. 제타 페이지의 스크립트는 content script의 격리된 환경과 확장 프로그램 저장소에 접근할 수 없다. Construction에서 `storage.local`의 접근 수준을 신뢰 컨텍스트로 제한할 수 있는지 확인하고, 가능하면 적용한다.
- 저장 키 이름은 `zm:` 접두사를 붙인다 (`zm:chats`, `zm:analysis`, `zm:avatar`, `zm:mirror`, `zm:house`, `zm:settings`).

## 2. 엔터티

```text
Settings ─┐
          │ (provider, apiKey, consent)
CollectedChat 1..n ──> AnalysisResult 1 ──> AvatarState 1 ──> MirrorSession 1
   └─ CollectedMessage 0..n        └─ Evidence 0..n
```

MVP는 분석 결과, 아바타, Mirror Chat을 **최신 1개씩** 유지한다. 새로 분석하면 이전 결과·아바타·대화는 사용자 확인 후 대체한다.

### 2.1 CollectedChat (담긴 채팅)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | string | 확장 프로그램이 만든 로컬 ID |
| `mode` | `'chat' \| 'vn'` | 일반 채팅 / 비주얼 노벨 |
| `roomId` | string | 제타 URL의 채팅방 ID. 같은 채팅을 중복으로 담지 않기 위해 쓴다. **LLM으로 보내지 않는다** |
| `title` | string | 화면의 채팅 제목 (캐릭터·플롯 이름) |
| `status` | `'collecting' \| 'stopped' \| 'limit'` | 수집 상태 |
| `messages` | `CollectedMessage[]` | 모은 메시지 (화면 순서) |
| `charCount` | number | 메시지 텍스트 글자 수 합 |
| `createdAt`, `updatedAt` | string (ISO) | |

### 2.2 CollectedMessage

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `key` | string | 중복 제거용. 일반 채팅은 화면의 `data-key` + 묶음 내 순번, 비주얼 노벨은 대사 텍스트 해시 + 순번 |
| `speaker` | `'user' \| 'character' \| 'narration'` | 화자 종류 |
| `name` | string? | 캐릭터 이름 또는 사용자 페르소나 이름 |
| `text` | string | 메시지 텍스트 |

### 2.3 AnalysisResult

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | string | |
| `createdAt` | string | |
| `provider`, `model`, `modelVersion` | string | 어떤 모델이 만들었는지 (응답의 실제 모델 기록) |
| `chatIds` | string[] | 분석에 쓴 채팅 |
| `zbti` | `ZbtiResult` | 3장 |
| `evidence` | `Evidence[]` | 근거. `{ chatId, messageKey, quote(최대 120자), reason }` |
| `disclaimer` | string | "심리 진단이 아닌 플레이 성향 분석", 고친 대사 한계 안내 (NFR-07) |

### 2.4 AvatarState / AvatarProfile

`AvatarState = { generated: AvatarProfile; current: AvatarProfile; updatedAt }`
`generated`는 AI가 만든 원본(UC-02 되돌리기용), `current`는 사용자가 편집한 값이다.

| AvatarProfile 필드 | 필수 | 길이 제한 | UC-02 편집 항목 |
| --- | --- | --- | --- |
| `name` | 예 | 20자 | 이름 |
| `personality` | 예 | 키워드 1~6개, 각 12자 | 성격 |
| `tone` | 예 | 200자 | 말투 |
| `basics` | 아니오 | 100자 | 기본 정보 (연령·종족 등) |
| `appearance` | 아니오 | 300자 | 외모 |
| `relationship` | 아니오 | 300자 | 나와의 관계 · 상황 |
| `setting` | 아니오 | 300자 | 환경 (세계관) |

### 2.5 MirrorSession

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `avatarUpdatedAt` | string | 어떤 아바타 버전으로 시작했는지 |
| `turns` | `MirrorTurn[]` | `{ role: 'user' \| 'avatar', text, at }` |

### 2.6 Settings

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `provider` | `'gemini' \| 'claude' \| 'mock'` | 사용할 어댑터. 키가 없으면 `mock` |
| `apiKey` | string? | 사용자 키. UI에는 앞 4자리만 보여주는 `SettingsView.maskedKey`로만 나간다 |
| `consent` | `{ provider, givenAt } \| null` | 동의 기록. 제공자가 바뀌면 다시 동의를 받는다 |

### 2.7 HouseState / MemoryItem (My House, docs#31 · ext#35)

`HouseState = { theme, recommended, themeReason, items: MemoryItem[], objects: PlacedObject[], avatar: { x, y }, updatedAt }`

- 방은 가로 8 × 세로 6 타일이다. 위 2줄은 벽, 아래 4줄은 바닥이다 (`ROOM`).
- `recommended`·`themeReason`은 분석 때 AI가 고른 방 테마(`bar`·`cafe`·`library`·`bedroom`·`studio`·`garden`)와 이유다. `theme`은 지금 꾸민 테마다. 새로 분석하면 추천 테마의 기본 배치로 다시 꾸민다.
- `PlacedObject = { id, kind: 'furniture' | 'memory', ref, x, y }`. 가구는 `ref`가 가구 종류, 추억 소품은 `MemoryItem.id`다. `x, y`는 왼쪽 위 타일이다.
- 배치 규칙: 벽 장식은 벽 줄에만, 가구는 바닥 줄에만 놓는다. 러그를 빼면 서로 겹칠 수 없다. 캐릭터는 빈 바닥 타일 하나에 선다. 최대 40개이며, 추억 소품은 한 번씩만 놓는다. 추억 소품은 벽에 걸면 액자, 바닥에 두면 받침대로 그린다.
- 1.1.0의 3×3 방(`slots`)이 저장돼 있으면, 같은 추억 소품으로 서재 기본 배치를 만들어 바꾼다.

| MemoryItem 필드 | 타입 | 제한 | 설명 |
| --- | --- | --- | --- |
| `id` | string | | 로컬 ID |
| `emoji` | string | 이모지 1개 | 아이템 그림 |
| `name` | string | 20자 | 아이템 이름 (예: "자정의 비밀 서가") |
| `description` | string | 80자 | 이 장면이 왜 기억에 남는지 |
| `chatId`, `messageKey` | string | | 출처 |
| `quote` | string | 80자 | 그 장면의 원문 인용. 입력에 실제로 있는 문장만 (사용자 메시지·맥락 줄 모두 가능) |

## 3. ZBTI 유형 체계 (2026-12-03 개발자 확정)

ZBTI는 심리 진단이 아니라 **제타에서 이야기를 만들어 가는 방식**을 4개 축으로 나눈 플레이 성향이다. 축마다 두 성향 중 하나를 고르고, 4글자 코드(16유형)로 표시한다.

| 축 | 성향 A | 성향 B | 채팅에서 보는 신호 (예) |
| --- | --- | --- | --- |
| 전개 | **L** 주도형: 사건과 장면을 직접 연다 | **F** 동행형: 캐릭터가 이끄는 흐름을 따라간다 | 새 사건·장소 제안 빈도, 질문 대 행동 비율 |
| 관심 | **E** 감정형: 관계와 감정선에 집중 | **P** 서사형: 사건과 세계관에 집중 | 감정 표현 대 상황 묘사 비중 |
| 표현 | **R** 롤플형: 지문·행동 묘사로 캐릭터가 된다 | **T** 대화형: 대사 위주로 주고받는다 | `*행동*` 묘사 비율, 메시지 길이 |
| 태도 | **S** 다정형: 배려하고 다가간다 | **K** 장난형: 밀당·도발·반전을 즐긴다 | 말투, 갈등 유도 빈도 |

`ZbtiResult`

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `code` | string | 예: `LERS` |
| `title` | string | 유형 별칭 (AI가 생성, 예: "무대를 여는 다정한 주연") |
| `summary` | string | 2~3문장 설명 |
| `axes` | `{ axis, pole, score(0~100), reason }[]` | 축 4개 각각의 기울기와 이유 |

코드는 축 개수와 글자를 상수(`ZBTI_AXES`)로 두어 이후 조정을 쉽게 한다.

## 4. 분량과 정리 규칙

- 담긴 채팅 전체 텍스트 합이 **60,000자**에 도달하면 수집을 멈추고 `LIMIT_REACHED`를 알린다 ([LLM 결정](llm-decision.md) L7).
- 한 메시지 텍스트는 4,000자에서 자른다 (비정상적으로 긴 메시지 방지).
- 사용자가 모든 데이터를 지우면 설정의 API 키와 동의 기록은 남기고, 따로 지울 수 있게 한다 (UC-04, UC-06).

## 5. LLM으로 보내는 범위 (PoC 제안 P3 결정)

| 데이터 | 보냄 | 형태 |
| --- | --- | --- |
| 사용자 메시지 | 예 | 전문 |
| 캐릭터 대사·해설 | 일부 | 각 사용자 메시지 **바로 앞의 캐릭터 대사·해설 1개**를 300자까지 |
| 채팅 제목 | 예 | 맥락용 |
| `roomId`, iframe 주소, 제타 계정 정보 | 아니오 | |
| 아바타 프로필 (Mirror Chat) | 예 | 전문 |
| Mirror Chat 기록 | 예 | 최근 20턴 |
| 추억 아이템, 방 테마 | 추가 전송 없음 | 기존 분석 요청의 응답에 함께 받는다 |

- 근거(`evidence.quote`)는 사용자 메시지에서만 인용한다.
- `analysis/preview`는 보낼 채팅 수, 글자 수, 위 규칙 요약, 제공자 이름을 보여준다 (UC-I2).
