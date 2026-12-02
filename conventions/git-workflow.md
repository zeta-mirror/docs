# Git 워크플로

docs, chrome-extension 두 저장소에 공통으로 적용한다.

## 원칙

- `main`에 기능·설계 변경을 직접 Push하지 않는다. 모든 변경은 PR로 들어간다.
- Issue 하나에 브랜치 하나를 만든다.
- PR은 Squash Merge로 병합하고, 병합 후 head branch는 자동 삭제된다.
- 최종 Merge는 개발자(Human)가 검토한 뒤 수행한다. 에이전트는 PR을 병합하지 않는다.

## 브랜치

`<type>/<issue 번호>-<짧은-설명>`

- `type`은 Label의 `type:*`과 같은 값을 쓴다: `feat`, `fix`, `docs`, `chore`, `test`, `refactor`
- 예: `docs/3-vision-and-scope`, `chore/1-init-collaboration-env`, `feat/12-zbti-analysis`

## 커밋 (Conventional Commits)

`<type>(<scope>): <요약>`

- `scope`는 선택이며 `area:*` 값이나 산출물 이름을 쓴다. 예: `docs(inception): add vision and scope`
- 에이전트가 작성한 커밋에는 `Co-Authored-By` 트레일러로 에이전트를 남긴다.
- API 키, 토큰, `.env` 값, 실제 사용자 대화 데이터는 커밋하지 않는다.

## PR

- `.github/PULL_REQUEST_TEMPLATE.md`를 채운다.
- `Closes #<번호>`로 Issue를 연결한다. 다른 저장소의 Issue는 `zeta-mirror/docs#<번호>` 형식으로 참조한다.
- `AI Agent Contribution`에 구현 담당과 리뷰 담당을 구분해 적는다.
- `Test / Verification`에는 실제로 확인한 것만 적는다.

## Label · Project 필드

| 구분 | 위치 | 값 |
| --- | --- | --- |
| Type | Label | `type:feat` `type:fix` `type:docs` `type:chore` `type:test` `type:refactor` |
| Area | Label | `area:product` `area:architecture` `area:ai-workflow` `area:frontend` `area:core` |
| Priority | Organization Issue Field | Urgent / High / Medium / Low |
| Agent | Project 필드 (Multi-select) | Claude Code / Codex / Human / Antigravity |
| Status | Project 필드 | Todo → In Progress → In Review → Done |

## Git Worktree

병렬 작업 시 에이전트마다 별도 worktree를 쓴다. 경로는 `~/Desktop/zeta/<저장소>-wt/<브랜치명>`이며, 리뷰용 worktree와 동시 수정 금지 파일 규칙은 [agent-collaboration.md 4장](agent-collaboration.md#4-git-worktree)을 따른다.

```bash
git worktree add ../<저장소>-wt/<브랜치명> -b <브랜치명> origin/main
```
