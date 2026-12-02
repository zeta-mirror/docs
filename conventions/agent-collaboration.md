# 에이전트 협업 규칙

Claude Code와 Codex가 같은 저장소에서 작업하기 위한 규칙이다. 역할 분담, 작업 할당, 교차 리뷰의 세부 설계는 #7(AI Agent Orchestration 설계)에서 확정하며, 이 문서는 그 전까지 쓰는 최소 규칙이다.

## 투입 일정

| 날짜 | 투입 | 비고 |
| --- | --- | --- |
| 12/02 | Claude Code | 환경 초기화, Inception 산출물 작성. Codex는 사용량 제한으로 미투입 |
| 12/03 ~ | Claude Code + Codex | Issue 선행 관계 기준 병렬 작업, 교차 리뷰 |

## 역할 (Notion 기획 초안, #7에서 확정)

| 에이전트 | 주 담당 | 리뷰 |
| --- | --- | --- |
| Claude Code | UI/UX(`area:frontend`), 설계 문서 | Codex 작업물 |
| Codex | 코어 로직(`area:core`), 테스트 | Claude Code 작업물 |
| Human | 요구사항 결정, 최종 검토, PR 병합 | 전체 |

- 구현 담당과 리뷰 담당은 항상 다르다.
- Project의 `Agent` 필드에 실제로 참여한 에이전트를 기록한다. 계획만 하고 참여하지 않았다면 작업 후 제거한다.

## 작업 시작 · 종료 절차

**시작**
1. 담당 Issue의 Description, TO-DO, Acceptance Criteria, Dependencies를 읽는다. 선행 Issue가 닫히지 않았으면 착수하지 않는다.
2. Shared Memory MCP를 `zeta-mirror` 키워드로 검색해 최근 인계 내용을 확인한다.
3. Project `Status`를 `In Progress`로 바꾸고 Issue 브랜치(또는 worktree)를 만든다.

**종료**
1. PR을 열고 템플릿을 채운 뒤 `Status`를 `In Review`로 바꾼다.
2. Shared Memory에 한 줄 인계를 남긴다 (아래 형식).
3. 리뷰는 다른 에이전트가 하고, 병합은 Human이 한다.

## 공유 정보와 확정 문서의 구분

| 종류 | 위치 | 성격 |
| --- | --- | --- |
| 확정 문서 | 이 저장소의 `main` 브랜치 | 리뷰·병합을 거친 결정. 근거로 인용 가능 |
| 진행 중 산출물 | PR, Issue 코멘트 | 리뷰 전 초안 |
| 에이전트 간 공유 정보 | Shared Memory MCP | 인계 메모, 진행 상태. 결정의 근거로 쓰지 않는다 |

Shared Memory의 내용과 확정 문서가 다르면 확정 문서를 따른다.

## Shared Memory 기록 형식

- 엔티티: `zeta-mirror/docs`, `zeta-mirror/chrome-extension`, 기능 단위는 `zeta-mirror/<기능>`
- 관찰(observation): `<무엇을 했는지 / 남은 일> (<에이전트>, YYYY-MM-DD HH:MM)` 한 줄
- 비밀값(API 키, 토큰, `.env` 값)은 기록하지 않는다. 변수 이름만 적는다.

## 실행 기록

멀티 에이전트 실행 과정, 오류, 해결 내역은 해당 PR의 `AI Agent Contribution`과 Issue 코멘트에 남긴다. 기록 위치는 #7에서 확정한다.
실제로 검증하지 않은 협업 기능과 성능 개선 효과는 완료나 성과로 기록하지 않는다.

## 도구 현황 (2026-12-02 확인)

| 도구 | 상태 | 비고 |
| --- | --- | --- |
| Shared Memory MCP | Claude Code 연결 확인, Codex 설정 등록 확인 | Codex 세션에서 읽기·쓰기는 미검증 |
| Trail-Code | CLI 0.29.0, 이 저장소 `trail init` 완료 (Claude Code 훅, AGENTS.md 섹션), Codex MCP 설정 등록 | 문서 저장소라 코드 그래프는 비어 있음. Codex 세션에서 사용은 미검증 |
| Git Worktree | git 2.50.1 지원 | 실제 병렬 작업에서 미사용 |
| Orca | 미설치 (실행 바이너리 없음) | 도입 여부는 #7에서 결정 |
