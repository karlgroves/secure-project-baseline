# secure-project-baseline — Backlog plan

As of 2026-11-28. Tier 6. Tracker: GitHub karlgroves/secure-project-baseline.
Sources read: 1 open issue, 0 open PRs, memory
`backlog/github/karlgroves__secure-project-baseline.md`, no Jira, local `origin/main`@c2b92f9
(2026-05-23), the last 2 comments on #1 (read-only `gh`), `npm view @afixt/quality-config`.
Not checked: the merged spec §29 text (local refs predate PR #2's merge on 2026-11-08).

## Goal

Issue #1 closes. The 2026-11-07 floor decision exists both as spec §29 (done) and as a
published `@afixt/quality-config` package.

## Definition of Done

- [ ] `@afixt/quality-config` exists in a repo Karl names (Decision 2), with `.jscpd.json`
      and coverage thresholds that match spec §29: jscpd threshold 1, minTokens 50,
      tests and generated code ignored; coverage lines 80, statements 80, branches 70,
      functions 75.
- [ ] `npm view @afixt/quality-config version` returns a version. Karl publishes it.
- [ ] spec §29 links to the package by name.
- [ ] #1 closed by a merged PR that says "Closes #1".
- [ ] Every merged PR has a `/pr-review` verdict recorded at its head SHA.

Nothing outside this list is required for Done.

## Current state

- measured: PR #2 merged 2026-11-08. It added spec §29 Default Code Quality Thresholds
  (memory; #1 comment 2026-11-07).
- measured: #1 stays open because the package is not delivered (memory, 2026-11-08).
- measured: `npm view @afixt/quality-config` returns 404 on 2026-11-28. It is not
  published, or this login cannot see it.
- measured: this repo tracks only LICENSE, README.md and spec.md. No package.json,
  tests or CI.
- measured: local branch `issue-drain/1-quality-thresholds` is 1 behind its upstream.
  Its work merged as PR #2 (squash). Safe for its owner to delete; not this plan's job.
- hypothesis: the package belongs in a separate repo, not here, because this repo has no
  package tooling.

## Finish first: existing work

- No open PRs. WIP rule: 1 PR open at a time.

## Work items (in order)

### Milestone 1 — the package

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| Part of #1: create `@afixt/quality-config` | package holds `.jscpd.json` and a coverage-threshold export equal to spec §29 | `npm pack --dry-run` lists the files; a test asserts the numbers equal §29 | M | Decisions 1, 2 |
| Part of #1: publish | `npm view @afixt/quality-config version` succeeds | that command | S | Karl publishes |

### Milestone 2 — link and close

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| #1: link package from spec §29 | §29 names the package and its version | `grep -n quality-config spec.md` | S | Milestone 1 |

This PR says "Closes #1". Append text inside §29. Do not renumber sections (README links
§7, §12, §14).

## Close or defer (not in this plan)

- Defer: rolling the package out to the fleet's repos. #1 asks for one decided number,
  not a fleet migration. It comes back as its own issue.

## Decisions needed from Karl

1. Is the package still wanted, or does spec §29 alone settle #1? Recommended: keep the
   package (the 2026-11-07 decision said both). If not, close #1 as done by PR #2.
   Blocks: everything.
2. Where does `@afixt/quality-config` live? Recommended: a new small repo under AFixt,
   because this repo has no package tooling. Blocks: Milestone 1.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block a Done line.
  They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line stating why.
- Stop condition: when every Done line is checked, stop and report. Do not keep polishing.
- The numbers are a FLOOR (2026-11-07 decision). Do not change them in the package.
- Do not re-triage #1. Karl ruled on 2026-11-07.
- Publishing to npm is Karl's step.

## Risks

1. measured: spec.md already has many markdownlint findings on `main`. Mitigation: diff
   findings before and after; fix only new ones.
2. hypothesis: the package numbers drift from §29 later. Mitigation: a unit test pins the
   package values to the §29 values.
3. measured: the AFixt org Actions budget is exhausted, so CI cannot publish. Mitigation:
   Karl publishes by hand after a local `npm pack` check.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 0 PRs, no Jira).
