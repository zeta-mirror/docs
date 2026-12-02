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

- 역할: Claude Code는 `area:frontend`·설계 문서 구현과 Codex PR 리뷰, Codex는 `area:core`·테스트 구현과 Claude Code PR 리뷰. 자세한 규칙은 `conventions/agent-collaboration.md`.
- 시작: 담당 Issue와 선행 Issue 확인 → Shared Memory `zeta-mirror` 검색(`[lock]`, `[blocked]`, `[handoff]`) → Project Status `In Progress` → 자기 worktree 생성 → `[start]` 기록
- 종료: `trail check` → PR 템플릿 작성 → Status `In Review` → Shared Memory `[handoff]` 기록
- 리뷰: 리뷰용 worktree에서 PR을 받아 빌드·테스트를 직접 실행하고, 코멘트 첫 줄에 `[Codex review]` 또는 `[Claude Code review]`를 적는다.

<!-- trail:start -->
## Trail — repo context graph

This repo is indexed in `.trail/cache/`: small linked markdown nodes that explain each
system and carry exact file:line spans, kept in sync with the code through git.

For ANY task here — understanding how something works, finding where code lives,
or scoping a change — get context from the graph before grepping or opening
source files. Re-ask freely (it's cheap) and reuse literal identifiers you
already have (symbol, error string, file name) as the query. New to this repo?
Run `trail map` first — a token-budgeted orientation (dir clusters, hubs,
hotspots), no LLM, no key.

- Run `trail ask "<your question>" --source` → ranked nodes with the relevant
  code spans inlined (each hit's ≤8-line crux by default; `--full` for whole
  definitions when the crux isn't enough). Match the tool to the task shape:
  for understanding or editing, the top node IS the answer — cite its
  `covers:` file:line spans and edit straight from `--source`. For
  exhaustive tasks ("every occurrence / every caller of this pattern"), ranked
  results are top-N, not complete — run `trail grep "<literal>"` instead
  (exhaustive over indexed files, grouped by enclosing symbol), falling back
  to raw `grep -rn` only for unindexed files.
- `trail skeleton <file>` → every definition's signature + span, ~10× cheaper
  than reading the file; use it to skim an API surface.
- `trail callers <symbol>` gives precomputed, exact edges — who calls this.
  Add `--direction out` for what it calls, or `--depth N` to walk
  transitively for the full blast radius. For structural questions, skip
  ranking and use this directly.
- Or browse: `.trail/cache/INDEX.md` lists every node; follow the links.
- Monorepos and folders of multiple repos rank fairly across sub-projects —
  hits carry `[scope/]` labels naming which one they're from. Narrow with
  `trail ask "<task>" --in <scope>/` once you know where you're working.

If a returned span is truncated ("+N more lines"), open the file at that exact
range before finalizing. Only open source files when a node genuinely lacks a
needed detail, and then at the exact file:line the node points to — never
re-read whole files.

After big code changes, refresh the graph with `trail build` (deterministic,
no API key, $0).
<!-- trail:end -->
