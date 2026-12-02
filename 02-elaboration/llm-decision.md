# LLM 제공자 · 아바타 형태 · 분량 상한 결정

- Issue: #17
- 상태: 결정. **2026-12-03 개정: 기본 제공자를 Gemini로 변경** (개발자가 Gemini API 키 제공, 실제 호출 확인). Claude는 대안으로 유지
- 관련 미결정: [개념 아키텍처](../01-inception/conceptual-architecture.md) Q1(제공자·모델), Q2(아바타 형태), Q4(분량 상한)

## 1. 결정 요약

| # | 항목 | 결정 | 근거 |
| --- | --- | --- | --- |
| L1 | 제공자 | **Google Gemini API** (기본), Anthropic Claude (대안) | 개발자 결정 (2026-12-03). Gemini 키로 실제 호출 확인, Claude는 크레딧 미충전 |
| L2 | 모델 | `gemini-2.5-flash` (ZBTI 분석, 아바타 생성, Mirror Chat 공통) | 7장 실측: 구조화 응답 정상, 약 1.1초. `gemini-flash-latest`는 503, `gemini-3.5-flash`는 60초 초과 |
| L3 | 호출 방식 | 확장 프로그램 service worker에서 사용자 API 키로 직접 호출 | 결정 D1(BYOK), D3(백엔드 없음) |
| L4 | 응답 형식 | 구조화 출력(Gemini `responseMimeType: application/json` + `responseSchema`, Claude `output_config.format`)으로 받고, 형식 검사를 통과한 응답만 저장 | NFR-08 |
| L5 | 제공자 교체 | LLM Gateway를 제공자 어댑터(`gemini`, `claude`, `mock`)로 나눈다 | 2장, #18 메시지 계약 |
| L6 | My Avatar 형태 | **텍스트 프로필** | MVP 범위. Gemini에는 이미지 생성 모델이 있으나 이미지는 Could로 둔다 |
| L7 | 분량 상한 | 담긴 채팅 전체 **60,000자** (약 3.5만 토큰, 7장 실측 비율) | 4장 |
| L8 | 개발 방식 | 화면 개발은 모의 모드, 기능 확인은 개발자의 Gemini 키로 실제 호출 | 개발자 결정 (2026-12-03) |

## 2. 제공자 어댑터

| 어댑터 | 모델 | 용도 | 상태 |
| --- | --- | --- | --- |
| `gemini` | `gemini-2.5-flash` | 기본 | 실제 호출 확인 (7장) |
| `claude` | `claude-opus-5-5` (Mirror Chat effort `low`) | 대안. 사용자가 Anthropic 키를 넣으면 사용 | 코드 작성·빌드만 확인, 실제 호출 미실행 |
| `mock` | — | 화면 개발, 키 없는 시연 | Construction에서 구현 |

어댑터 선택은 사용자가 입력한 키 종류로 정한다 (Construction에서 설정 화면 UC-06 구현 시 확정).

## 3. 다른 제공자 검토

| 후보 | 결과 |
| --- | --- |
| ChatGPT 구독 | 앱 전용. API는 별도 결제가 필요해 이점 없음 |
| Gemini API (Google AI Studio 키) | 결제 없이 시험 가능 → **기본 제공자로 채택**. 무료 등급은 보낸 내용이 서비스 개선에 쓰일 수 있는 조건이 있을 수 있어, 외부 전송 동의 화면(UC-I2)에 제공자와 이 조건을 표시한다 |
| Claude API | 크레딧 충전 필요. 대안 어댑터로 유지 |



## 4. 분량 상한 (잠정)

- 모델의 컨텍스트(1M 토큰)는 충분하다. 상한은 **비용과 응답 시간**을 위해 둔다.
- 값: 담긴 채팅 전체 60,000자. Gemini 실측 비율(글자당 0.584토큰)로 약 3.5만 토큰이다.
- 무료 등급의 분당·일일 요청 한도와 응답 지연이 실제 제약이 될 수 있다. Construction에서 실제 채팅 분량으로 다시 잰다.
- 상한에 도달하면 더 모으지 않고 사용자에게 알린다 (UC-01 4b).

## 4-1. 추억 아이템 (docs#31)

- 분석 응답 스키마에 `memories`(3~6개: emoji, name, description, chatId, messageKey, quote)를 추가한다. 별도 호출을 하지 않아 비용과 전송 범위가 그대로다.
- `quote`는 입력에 실제로 있는 문장일 때만 남긴다 (근거 인용과 같은 검사).

## 5. 외부로 보내는 범위 (PoC 제안 P3)

- 사용자 메시지는 그대로 보낸다.
- 캐릭터 대사와 해설은 사용자 메시지의 맥락을 이해하는 데 필요한 만큼만 보낸다. 구체적인 방식(예: 직전 대사만 포함)은 #18 데이터 모델에서 정한다.
- 이유: 캐릭터 대사는 제작자의 콘텐츠이고(이용약관 제3자 콘텐츠 조항), 비용도 줄어든다.

## 6. 구현 상태

| 항목 | 상태 |
| --- | --- |
| Gemini 호출 | 개발자 키로 REST 호출 확인 (7장). 확장 프로그램 어댑터는 Construction에서 구현 |
| Claude 호출 코드 (`lib/llm/claude.ts`) | 작성, 타입 검사·빌드 통과. 실제 호출 미실행 |
| 모의 모드 | Construction에서 메시지 계약(#18)에 맞춰 구현 |

## 7. 실측 (2026-12-03, 개발자 Gemini 키, 로컬 터미널)

| 모델 | 결과 |
| --- | --- |
| `gemini-flash-latest` | HTTP 503 (사용량 폭주, 일시적) |
| `gemini-2.5-flash` | HTTP 200, 약 1.1초, JSON 스키마 응답 정상. 응답의 `modelVersion`은 `gemini-3.5-flash-lite`로 표시됨 |
| `gemini-3.5-flash` | 60초 안에 응답 없음 |

- 한국어 합성 문장(262자, 실제 사용자 대화 아님): 153토큰, **글자당 0.584토큰** (Gemini `countTokens`).
- 짧은 요청 1회 사용량: 입력 22, 출력 25토큰.
- 별칭 모델은 응답 모델이 바뀔 수 있어, 응답의 `modelVersion`을 함께 기록한다.
