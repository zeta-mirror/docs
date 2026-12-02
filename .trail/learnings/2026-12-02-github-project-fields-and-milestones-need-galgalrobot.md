---
title: GitHub Project fields and milestones need specific API calls to set correctly
author: Galgalrobot
date: 2026-12-02
branch: chore/1-init-collaboration-env
cost: { minutes: 1, tokens: 1938 }
id: l-48858402
scope: repo
status: active
src: agent
touches:
  - conventions/git-workflow.md
---

## Decided
- Priority (listed in conventions/git-workflow.md's field table) is an organization Issue Field, not a project single-select: its project field shows no options. Set it on the issue itself, not on the project item.
- Agent is a project multi-select field; set it through GraphQL with the option ids passed as a list variable.
- Milestone due dates are sent at noon UTC so the stored date matches the intended day.

## Tried and ruled out
- Sending milestone due_on at T00:00:00Z: GitHub stored the previous day (12-02 became 12-01).
- Building the multiSelectOptionIds list by string interpolation in zsh: unquoted vars don't word-split in zsh, so all ids became one string and the API answered "option Ids do not belong to the field".

## Watch out
- Both repos needed an empty initial commit on main before any PR could be opened; that is the only direct push to main.

In the code:
- conventions/git-workflow.md: Label / Project field table these calls set
- Priority: `setIssueFieldValue(input:{issueId, issueFields:[{fieldId:"IFSS_kgDOAwYdAw", singleSelectOptionId:<High id>}]})`; option ids via `ProjectV2SingleSelectField.issueField{... on IssueFieldSingleSelect{options{id name}}}`
- Agent: `updateProjectV2ItemFieldValue(... value:{multiSelectOptionIds:$o})` with `gh api graphql -f 'o[]=<id>' -f 'o[]=<id>'`; options via `ProjectV2MultiSelectField.multiSelectOptions`
- Milestones: `gh api -X PATCH repos/zeta-mirror/docs/milestones/<n> -f due_on=YYYY-MM-DDT12:00:00Z`
- Dependencies: `POST repos/zeta-mirror/docs/issues/<n>/dependencies/blocked_by -F issue_id=<database id>`
