# 에이전트 협업 규칙

Claude Code와 Codex가 ZETA MIRROR 저장소(docs, chrome-extension)에서 함께 일하기 위한 규칙이다. #7(AI Agent Orchestration 설계)에서 확정했다.

- 구조도: [`01-inception/diagrams/ai-orchestration.drawio`](../01-inception/diagrams/ai-orchestration.drawio)
- 브랜치·커밋·PR 규칙: [git-workflow.md](git-workflow.md)
- 제품 구성요소와 frontend / core 경계: [개념 아키텍처](../01-inception/conceptual-architecture.md)

## 1. 투입 일정

| 날짜 | 투입 | 비고 |
| --- | --- | --- |
| 12/02 | Claude Code | 환경 초기화, Inception 산출물 작성. Codex는 사용량 제한으로 미투입 |
| 12/03 ~ 12/04 | Claude Code | Codex 사용 불가 (사용량 제한, 12/05부터 가능). Claude Code가 frontend·core를 모두 구현하고 Human이 리뷰한다 |
| 12/05 ~ | Claude Code + Codex | Codex가 12/03~04에 병합된 core PR과 Inception 산출물(#8)을 사후 교차 리뷰하고, 이후 작업은 3장 할당을 따른다 |

### Codex 미투입 기간의 규칙 (12/03 ~ 12/04)

- 3장의 할당과 달리 Claude Code가 `area:core`와 공통 메시지 계약도 작성한다.
- 리뷰는 Human이 한다. 이 기간의 PR은 `AI Agent Contribution`에 "Codex 사후 리뷰 대상"으로 표시한다.
- 12/05 Codex 투입 후 표시된 PR을 리뷰하고, 발견 사항은 새 Issue로 등록한다.
- 이 기간의 작업은 교차 리뷰를 거쳤다고 기록하지 않는다.
- **병합 예외 (2026-12-03 개발자 지시):** 이 기간에는 개발자의 지시로 Claude Code가 PR을 Squash Merge한다. 병합 후 PR 링크와 변경 요약을 개발자에게 보고한다. 12/05 Codex 투입 후에는 2장 원칙(병합은 Human만)으로 돌아간다.

## 2. 역할

| 참여자 | 구현 담당 | 리뷰 담당 | 하지 않는 일 |
| --- | --- | --- | --- |
| Human (개발자) | 요구사항·범위 결정 | 모든 PR 최종 검토 | — |
| Claude Code | `area:frontend` (Side Panel UI), 설계 문서 | Codex가 만든 PR | PR 병합, 범위 결정 |
| Codex | `area:core` (Chat Reader, Message Router, Core Domain, Consent Gate, LLM Gateway, Local Storage), 테스트 | Claude Code가 만든 PR | PR 병합, 범위 결정 |

- **구현 담당과 리뷰 담당은 항상 다르다.** 자기 PR을 스스로 리뷰 완료 처리하지 않는다.
- PR 병합은 Human만 한다.
- Project `Agent` 필드에는 실제로 참여한 에이전트만 남긴다. 계획만 하고 참여하지 않았다면 작업이 끝난 뒤 지운다. `Antigravity` 옵션은 이번 프로젝트에서 쓰지 않는다.

## 3. 작업 할당

1. Issue는 **선행 Issue(blocked by)가 모두 닫혔을 때만** 착수할 수 있다.
2. 착수 가능한 Issue는 `area:*` Label로 담당을 정한다.

| Label | 구현 | 리뷰 |
| --- | --- | --- |
| `area:frontend` | Claude Code | Codex |
| `area:core` | Codex | Claude Code |
| `area:product`, `area:architecture` (설계 문서) | Claude Code | Codex |
| `area:ai-workflow` | Claude Code | Codex |

3. **공통 메시지 계약 먼저.** frontend와 core가 공유하는 것은 시스템 오퍼레이션 메시지의 이름과 데이터 형식뿐이다([개념 아키텍처 5장](../01-inception/conceptual-architecture.md#5-frontend--core-분할-기준)). 이 계약을 정의하는 Issue를 먼저 처리하고 병합한 뒤, frontend와 core Issue를 동시에 시작한다. 계약은 Codex가 작성하고 Claude Code가 리뷰한다.
4. 두 에이전트가 같은 Issue를 동시에 맡지 않는다. 우선순위가 겹치면 Human이 Project의 `Priority`로 정한다.

## 4. Git Worktree

- 에이전트는 **자기 worktree에서만** 작업한다. 원래 checkout(`~/Desktop/zeta/<저장소>`)은 Human이 `main`을 보는 용도로 둔다.
- 경로: `~/Desktop/zeta/<저장소>-wt/<브랜치명>`

```bash
# 작업 시작 (예: Codex가 chrome-extension Issue #12를 맡을 때)
cd ~/Desktop/zeta/chrome-extension
git fetch origin
git worktree add ../chrome-extension-wt/feat/12-chat-reader -b feat/12-chat-reader origin/main

# 상대 PR 리뷰 (예: PR #15)
git worktree add ../chrome-extension-wt/review-15 origin/main
cd ../chrome-extension-wt/review-15 && gh pr checkout 15

# PR 병합 후 정리
git worktree remove ../chrome-extension-wt/feat/12-chat-reader
```

### 동시 수정 금지 파일

아래 파일은 한 번에 한 PR만 바꾼다. 바꾸기 전에 Shared Memory에 `[lock]`을 남기고, 병합 후 `[unlock]`을 남긴다.

| 파일 | 이유 |
| --- | --- |
| 공통 메시지 계약 파일 (위치는 Elaboration에서 정함) | frontend·core가 모두 의존 |
| `package.json`, lockfile | 의존성 충돌 |
| 확장 프로그램 설정 (manifest, WXT 설정) | 권한·진입점 충돌 |
| `AGENTS.md`, `CLAUDE.md`, `conventions/` | 협업 규칙 자체 |

## 5. Shared Memory MCP

에이전트 사이의 **인계 메모와 진행 상태**를 나눈다. 결정의 근거로 쓰지 않는다.

| 종류 | 위치 | 성격 |
| --- | --- | --- |
| 확정 문서 | 각 저장소 `main` 브랜치 | 리뷰·병합을 거친 결정. 근거로 인용 가능 |
| 진행 중 산출물 | PR, Issue 코멘트 | 리뷰 전 초안 |
| 에이전트 간 공유 정보 | Shared Memory MCP | 인계 메모, 진행 상태, 잠금 |

Shared Memory의 내용과 확정 문서가 다르면 확정 문서를 따른다.

**기록 형식**

- 엔티티: `zeta-mirror/docs`, `zeta-mirror/chrome-extension`. 기능 단위는 `zeta-mirror/<기능>` (예: `zeta-mirror/chat-reader`)
- 관찰(observation) 한 줄: `[태그] 내용 (<에이전트>, YYYY-MM-DD HH:MM)`

| 태그 | 쓰는 때 |
| --- | --- |
| `[start]` | Issue 착수 |
| `[handoff]` | PR을 올리고 다음 사람이 알아야 할 것을 남길 때 |
| `[lock]` / `[unlock]` | 동시 수정 금지 파일을 바꾸기 시작할 때 / 병합 후 |
| `[blocked]` | 다른 작업이나 결정을 기다릴 때 |
| `[review]` | 상대 PR 리뷰를 끝냈을 때 (PR 번호와 결과 요약) |

- 비밀값(API 키, 토큰, `.env` 값)과 실제 사용자 대화는 기록하지 않는다. 변수 이름만 적는다.
- 작업 시작 전에 `zeta-mirror`로 검색해 `[lock]`, `[blocked]`, 최근 `[handoff]`를 확인한다.

## 6. 교차 리뷰

1. 구현 담당이 PR을 열고 템플릿을 채운 뒤 Project `Status`를 `In Review`로 바꾸고 `[handoff]`를 남긴다.
2. Human이 리뷰 담당 에이전트에게 리뷰를 요청한다 (예: Codex에 "PR #15 리뷰해").
3. 리뷰 담당은 리뷰용 worktree에서 PR을 받아 빌드·테스트를 직접 실행하고, 관련 Issue의 Acceptance Criteria와 비교한다.
4. 리뷰 결과는 PR 코멘트로 남긴다. 두 에이전트가 같은 GitHub 계정을 쓰므로 GitHub의 Approve 기능 대신 **코멘트 첫 줄에 리뷰어를 표시**한다.

```text
[Codex review] 결과: 수정 필요 | 문제 없음
- 발견 사항 (파일:줄, 이유)
- 실행한 검증 (명령과 결과)
```

5. 구현 담당이 수정하고, 리뷰 담당이 다시 확인한다.
6. Human이 최종 검토 후 Squash Merge한다.

## 7. Trail-Code

- 코드가 생기면 탐색은 `trail ask "<질문>"`, `trail grep`, `trail skeleton`으로 시작하고, 필요한 파일·줄만 연다.
- 작업 중 알아낸 원인, 버린 접근, 결정은 `trail note`로 남기고 **같은 PR에 커밋**한다 (`.trail/learnings/`).
- PR을 열기 전에 `trail check`를 실행한다.
- docs 저장소는 연결되어 있다. chrome-extension은 첫 코드 PR에서 `trail init --agents claude agents --no-global --no-statusline`으로 연결한다.

## 8. 모델 선택과 토큰 사용량 기록

효과는 측정한 값만 기록한다. 아래는 **기준과 측정 방법**이다.

| 작업 | 모델 선택 기준 |
| --- | --- |
| 설계, 아키텍처 판단, 교차 리뷰 | 각 도구의 상위 모델 |
| 반복적인 수정, 문서 정리, 테스트 보강 | 각 도구의 기본 또는 경량 모델 |

- 측정: PR의 `AI Agent Contribution`에 사용한 도구·모델과, 도구가 보여주는 경우 세션 토큰 사용량을 적는다 (Claude Code는 `/cost`, Codex는 세션 사용량 표시).
- 비교 주장(예: "Trail로 토큰 N% 절감")은 같은 종류의 작업을 비교 측정한 경우에만 쓴다.

## 9. 실행 기록

- PR마다 `AI Agent Contribution`에 구현·리뷰 담당, 발견된 문제와 처리 결과를 적는다.
- 협업 과정의 오류와 해결(예: 충돌, 도구 연결 실패, 잘못된 인계)은 `03-construction/agent-collaboration-log.md`에 날짜순 한 줄로 남긴다. 파일은 첫 기록이 생길 때 만든다.
- 실제로 검증하지 않은 협업 기능과 성능 개선 효과는 완료나 성과로 기록하지 않는다.

## 10. 작업 시작 · 종료 절차

**시작**
1. 담당 Issue의 Description, TO-DO, Acceptance Criteria, Dependencies를 읽는다. 선행 Issue가 열려 있으면 착수하지 않는다.
2. Shared Memory를 `zeta-mirror`로 검색해 `[lock]`, `[blocked]`, 최근 `[handoff]`를 확인한다.
3. Project `Status`를 `In Progress`로 바꾸고 worktree를 만든 뒤 `[start]`를 남긴다.

**종료**
1. `trail check` 후 PR을 열고 템플릿을 채운다. `Status`를 `In Review`로 바꾼다.
2. Shared Memory에 `[handoff]`를 남긴다.
3. 리뷰는 상대 에이전트가, 병합은 Human이 한다.

## 11. 도구 현황

| 도구 | 상태 (2026-12-03) | 결정 |
| --- | --- | --- |
| Shared Memory MCP | Claude Code 연결·읽기·쓰기 확인. Codex는 설정 등록만 확인 | 사용. Codex 첫 세션에서 `zeta-mirror` 검색으로 연결 확인 후 결과를 9장 로그에 기록 |
| Trail-Code | CLI 0.29.0. docs 저장소 연결 완료, Codex MCP 설정 등록 | 사용 (7장) |
| Git Worktree | git 2.50.1 지원 | 사용 (4장) |
| Orca | 소스 빌드 성공(`~/go/bin/orca`), 그러나 CLI에 `version`·`completion` 명령만 있어 오케스트레이션 기능 미구현 | **미사용.** Issue·Project·worktree·Shared Memory로 Human이 직접 조율한다 |
