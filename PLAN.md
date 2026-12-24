# secure-project-baseline — Backlog plan

As of 2026-11-28, refreshed 2026-12-10. Tier 6. Tracker: GitHub
karlgroves/secure-project-baseline.
Sources read: 1 open issue, 0 open PRs, memory
`backlog/github/karlgroves__secure-project-baseline.md`, no Jira, `origin/main`
@a2ac843, all comments on #1 (read-only `gh`), AFixt/quality-config#1,
`npm view @afixt/quality-config`.
Spec §29 text read at `spec.md:1484` (2026-12-10).

## Goal

Issue #1 closes. The 2026-11-07 floor decision exists both as spec §29 (done)
and as a published `@afixt/quality-config` package.

## Definition of Done

- [x] `@afixt/quality-config` exists in AFixt/quality-config (Decision 2) and
      ships spec §29's `quality/config/quality-thresholds.json` verbatim: jscpd
      threshold 1, minTokens 50, tests and generated code ignored; coverage
      lines 80, statements 80, branches 70, functions 75. Done by
      AFixt/quality-config#1, merged 2026-12-02.
- [x] `npm view @afixt/quality-config version` returns a version. Karl
      published 0.1.0 on 2026-12-19.
- [x] spec §29 links to the package by name.
- [ ] #1 closed by a merged PR that says "Closes #1".
- [ ] Every merged PR has a `/pr-review` verdict recorded at its head SHA.

Nothing outside this list is required for Done.

## Current state

- measured: PR #2 merged 2026-11-08. It added spec §29 Default Code Quality
  Thresholds at `spec.md:1484`.
- measured: Karl decided on 2026-12-02 (#1 comment): the package lives in
  AFixt/quality-config, which is private, and the package is `UNLICENSED`. It
  ships the §29 contents only, with no ESLint or Prettier standard.
- measured: AFixt/quality-config#1 merged 2026-12-02. It holds §29's
  `quality-thresholds.json` pinned to the spec by a test, jest, vitest and
  jscpd presets, and the `afixt-quality-floor` checker.
- measured: `npm view @afixt/quality-config version` returned 0.1.0 on
  2026-12-24. §29 and the README link the package.
- measured: this repo tracks only LICENSE, README.md and spec.md. No
  package.json, tests or CI.

## Finish first: existing work

- No open PRs. WIP rule: 1 PR open at a time.

## Work items (in order)

### Milestone 1 — the package

- Part of #1: create the package. Done: AFixt/quality-config#1, merged
  2026-12-02. Size: M.
- Part of #1: publish. Done when: `npm view @afixt/quality-config version`
  returns a version. Verify: that command. Size: S. Depends on: Karl
  publishes.

### Milestone 2 — link and close

- #1: link the package from spec §29. Done when: §29 names the package and its
  version. Verify: `grep -n quality-config spec.md`. Size: S. Depends on:
  Milestone 1.

This PR says "Closes #1". Append text inside §29. Do not renumber sections
(README links §7, §12, §14).

## Close or defer (not in this plan)

- Defer: rolling the package out to the fleet's repos. #1 asks for one decided
  number, not a fleet migration. It comes back as its own issue.

## Decisions needed from Karl

1. Is the package still wanted, or does spec §29 alone settle #1? Answered
   2026-12-02: keep the package.
2. Where does `@afixt/quality-config` live? Answered 2026-12-02:
   AFixt/quality-config, private, `UNLICENSED`, §29 contents only.

No decision is open. Publishing is Karl's step (Milestone 1).

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block a
  Done line. They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line stating why.
- Stop condition: when every Done line is checked, stop and report. Do not keep
  polishing.
- The numbers are a FLOOR (2026-11-07 decision). Do not change them in the
  package.
- Do not re-triage #1. Karl ruled on 2026-11-07.
- Publishing to npm is Karl's step.

## Risks

1. measured: spec.md already has many markdownlint findings on `main`.
   Mitigation: diff findings before and after; fix only new ones.
2. hypothesis: the package numbers drift from §29 later. Mitigation: a unit
   test pins the package values to the §29 values (in AFixt/quality-config#1).
3. measured: the AFixt org Actions budget is exhausted, so CI cannot publish.
   Mitigation: Karl publishes by hand after a local `npm pack` check.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 0 PRs, no Jira).
- 2026-12-10: Refreshed after review. Decisions 1 and 2 were answered on
  2026-12-02 and AFixt/quality-config#1 merged, so the create-package row is
  done. The DoD now names §29's `quality-thresholds.json`. Removed a
  machine-local branch note.
- 2026-12-24: Ticked the publish and §29 link lines, and replaced the current
  state lines that said the package was not published.
