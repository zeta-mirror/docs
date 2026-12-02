# Elaboration 검토 (Lifecycle Architecture)

- Issue: #20
- 작성: Claude Code (2026-12-03). **검토와 진입 판단: Human.** Codex 사후 리뷰 대상 (12/05)
- 대상 산출물: [채팅 읽기 PoC](chat-reader-poc.md), [LLM 결정](llm-decision.md), [메시지 계약](message-contract.md), [데이터 모델](data-model.md), [Design Sequence](diagrams/design-sequence.drawio), chrome-extension 골격(#2)·PoC 코드(#3, docs#17)·계약 타입

## 1. 미결정 사항 정리

| # | 항목 | 결과 | 문서 |
| --- | --- | --- | --- |
| Q1 | LLM 제공자·모델 | Gemini `gemini-2.5-flash` 기본, Claude 대안, mock | llm-decision L1·L2 |
| Q2 | 아바타 형태 | 텍스트 프로필 | llm-decision L6 |
| Q3 | 제타 화면 읽기 | 일반 채팅 가능, 비주얼 노벨 부분 가능 → "사용자가 본 만큼만 담기" | chat-reader-poc |
| Q4 | 분량 상한 | 60,000자 (약 3.5만 토큰, 실측 비율) | llm-decision L7 |
| Q5 | 저장 방식 | 전부 `chrome.storage.local` | data-model 1장 |
| Q6 | 이용약관 | 명시적 금지 없음, 위험 수용 (수동 수집, 전송 최소화) | chat-reader-poc 3장 |
| — | ZBTI 유형 체계 | 4축 16유형 확정 (2026-12-03 개발자) | data-model 3장 |

## 2. MVP 성공 기준 영향

| # | 기준 | Elaboration 결과로 본 상태 |
| --- | --- | --- |
| S1 | 사이드 패널·ZBTI 탭 | 골격에서 패널 열림 확인 (Human) |
| S2 | 채팅 1개 이상일 때만 분석 | 담기 방식으로 구현 가능 |
| S3 | 동의 전 전송 없음 | Consent Gate 한 경로로 설계 |
| S4 | ZBTI·근거 표시 | Gemini 구조화 응답 확인. 분석 품질은 Construction에서 확인 |
| S5 | 아바타 생성·편집 | 텍스트 프로필, 편집 항목·제한 확정 |
| S6 | 편집이 대화에 반영 | 아바타 프로필을 매 응답 입력에 포함하도록 설계 |
| S7 | 오류 안내 | 오류 코드 15종과 문구 확정 |
| S8 | 데이터 조회·삭제 | `data/*` 요청 확정 |

막는 항목은 없다.

## 3. 남은 위험과 대응

| 위험 | 대응 | 담당 Issue |
| --- | --- | --- |
| 비주얼 노벨 대사 감지 방법 미확인 | 구현하며 확인, 실패 시 일반 채팅 우선 | chrome-extension#11 |
| 제타 화면 구조 변경 | `role`·`aria`·`data-key` 우선 선택자, `READER_FAILED` 안내 | #11 |
| Gemini 무료 등급 한도·과부하(503, 지연) | mock 대체, 재시도 안내, 시연 전 실측 | #12, #7 |
| 무료 등급 데이터 이용 조건 | 동의 화면에 제공자와 조건 표시 | #14 |
| `storage.local`을 content script가 읽을 수 있음 | 설정 모듈 미사용, 접근 수준 제한 가능 여부 확인 | #10 |
| Codex 12/05 투입으로 교차 리뷰 지연 | 미투입 기간 PR에 사후 리뷰 표시, 12/05 리뷰 | 전체 |
| 일정 (Construction·Transition 모두 12/05) | 의존 순서대로 구현, My House는 범위 밖 유지 | 전체 |

## 4. Construction 계획

zeta-mirror/chrome-extension, Milestone Construction.

| Issue | 내용 | 선행 | Area |
| --- | --- | --- | --- |
| #10 | background 코어: 메시지 라우터와 저장소 | — | core |
| #11 | Chat Reader: 채팅 담기 | #10 | core |
| #12 | LLM Gateway: Gemini·mock 어댑터, Consent Gate | #10 | core |
| #13 | ZBTI 분석과 아바타 생성 | #11, #12 | core |
| #14 | 사이드 패널: 기본 화면, 담기, 동의, 설정 | #10 | frontend |
| #15 | 사이드 패널: ZBTI 결과, 아바타 편집 | #13, #14 | frontend |
| #16 | Mirror Chat | #12, #15 | core·frontend |
| #17 | 데이터 조회·삭제, 공통 오류 안내 | #14 | frontend |
| #18 | 핵심 로직 단위 테스트 | #11, #12, #13 | core |

Transition: #7 실제 LLM 검증, #19 통합 테스트(S1~S8), #20 Release·시연·제출.

병렬 가능한 묶음: #10 이후 {#11, #12, #14}가 동시에 가능하다. 12/05 Codex 투입 시 남은 core Issue와 #18을 Codex에 배정하고, 그 전에 병합된 PR은 Codex가 사후 리뷰한다.

## 5. 진입 판단

- [ ] Human: Construction 진입 승인
- [ ] Elaboration Milestone 종료
