# AGENTS.md — zeta-mirror/docs

Claude Code와 Codex가 이 저장소에서 작업할 때 먼저 읽는 파일이다.

## 이 저장소

ZETA MIRROR(제타 대화 기반 플레이 성향 분석 + 미러링 대화 크롬 익스텐션)의 요구사항·설계 산출물 저장소다. 제품 코드는 `zeta-mirror/chrome-extension`에 있다. 구조와 산출물-Issue 매핑은 `README.md`를 본다.

## 반드시 지킬 것

- 규칙 문서: `conventions/git-workflow.md`, `conventions/agent-collaboration.md`
- `main`에 직접 Push하지 않는다. Issue 단위 브랜치 `<type>/<issue>-<slug>` → PR(`Closes #n`) → Human이 Squash Merge.
- 에이전트는 PR을 병합하지 않는다.
- 선행 Issue가 닫히지 않은 작업은 시작하지 않는다.
- 아직 정의되지 않은 설계 내용을 추측으로 채우지 않는다. 미결정 사항은 '미결정'으로 표기한다.
- 빈 산출물 파일을 미리 만들지 않는다.
- 다이어그램은 diagrams.net에서 열리는 `.drawio` 원본으로 작성한다.
- 검증하지 않은 협업 기능과 효과는 완료·성과로 기록하지 않는다.
- API 키, 토큰, `.env` 값, 실제 사용자 대화는 커밋하지도 Shared Memory에 기록하지도 않는다.

## 시작 · 종료

- 시작: 담당 Issue 확인 → Shared Memory `zeta-mirror` 검색 → Project Status `In Progress`
- 종료: PR 템플릿 작성 → Status `In Review` → Shared Memory에 한 줄 인계
