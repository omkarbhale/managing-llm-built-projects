# AntaresAndBharani/crosstrainingapp

An offline-first Android (Kotlin/Compose/Room/Firebase) CrossFit-style training and body-weight tracker with a Cloud Run MCP server, built in about five months by one person driving Gemini/Antigravity and Claude agents through four successive management regimes (in-repo agent pipeline, external orchestrator, Spec Kit, global rules plus an auto-merging Claude reviewer).

## Studied

- URL: https://github.com/AntaresAndBharani/crosstrainingapp
- HEAD studied: `56c47656c4eda5194f6f914d3784fd52ce2f1a25` (2026-12-09 07:33 +0100, "feat(timer): configurable 2m default transition and in-workout transition controls (#753)").
- Clone: full clone (repo size 6,544 KB by `gh-axi api repos/AntaresAndBharani/crosstrainingapp --jq .size`), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/AntaresAndBharani-crosstrainingapp`.
- Date of study: 2026-12-09.
- Sources: whole git history (389 commits on `main`); every tracked management file at HEAD; deleted management files read at their last version (`c57feac^`, `ce8062d^`); bulk listing of all 754 issues and pull requests (474 issues, 280 PRs) via the REST API; all 963 issue/PR comments listed (author, date, first 90 characters); review-verdict comments extracted for all 45 PRs from #611 to #753; full bodies and comments read for PRs #721, #724, #126, #451, #586, #753 (body) and issues #67, #78, #563, #620, #725, #749; samples of PRs #474, #499, #521, #549, #572, #591, #601, #609 for review comments; Actions run counts for `claude.yml` and `pr-review.yml`. Sampling was by era: early manual (Jun–Aug 22), in-repo pipeline (Aug 23–Sep 2), external orchestrator (Sep 3–Oct 22), Spec Kit plus Claude reviewer (Oct 22–Dec 2), post-Spec-Kit (Dec 6–9).
- Context read outside the repository (read-only API, used only where this repository points to it): `AntaresAndBharani/graph-engineering` (README, `docs/draft-requisites/crosstrainingapp-pipeline-deprecation.md`, `skills/e2e-sdlc/SKILL.md` header, recent commit list) and `AntaresAndBharani/gh-development-dashboard` (`.agents/rules/00`–`03` and their commit dates). These are marked "external" wherever used.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 656 tracked files; app main Kotlin 113 files / 70,804 lines; app test Kotlin 106 files / 42,277 lines; MCP server TypeScript 17,315 lines; PowerShell 5,379 lines; Markdown 333 files / 22,391 lines (of which `specs/` 20,218) | `git ls-files`; `( cd <clone> && git ls-files -z -- 'app/src/main/*.kt' \| xargs -0 cat \| wc -l )` and same for other globs |
| Long-lived | First commit 2026-06-28 (`86a8b41` "Initial commit"), latest 2026-12-09; about 5.4 months. Commits per month: Jun 10, Jul 28, Aug 226, Sep 54, Oct 28, Nov 33, Dec 10. A quiet gap 2026-07-06 to 2026-07-30 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 68 of 389 commits (17.5%) carry a `Co-authored-by` trailer: claude[bot] 41, Claude Sonnet 5 12, Claude Opus 4.8 5, Claude Opus 5.5 8, Claude Fable 5 3, Claude Haiku 4.5 4, "Fractanomics" 4. Latest 100 commits: 45 with trailers (matches the scout). Trailers are absent from almost all August–October commits, but the repository itself describes agents writing and merging that code: `GEMINI.md` at `c57feac` ("DevTest ... opens PR, and squash-and-merges upon 100% passing remote CI"), 102 issues labelled `dev-implemented` ("Implementation completed by DevTest node"), PR comments signed "Developer comment:" and "DevTest Sequential Advance" (e.g. issue #563). Inferred: the large majority of code is model-written; trailers undercount it | `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; label counts from the issues API |
| One person or tiny team | One git author name ("Fractanomics", 389 commits; 276 committed by "GitHub" = squash merges); one GitHub login, `Antares1980`, authored all 754 issues/PRs and all 632 non-Actions comments (bots post through the owner's PAT, so agent and human comments share the account) | `git shortlog -sne HEAD`; issues API `user.login` |

Verdict: qualifies on all four criteria (large, about 5.4 months, mostly model-written by the repository's own account of its pipeline, one person), with the caveat that commit trailers alone show only 17.5% and agent comments are posted under the owner's account.

## What the project is

- Purpose (Author says, `README.md` at `56c4765`): "An offline Android app to track CrossFit-style strength progression" with cycles, library, session logging, progress charts and CSV backup. The README also says "Everything is stored locally on the device ... No account, no server, no cost", which the repository contradicts (Firebase Auth/Firestore sync since `2882e75` 2026-07-31; a Cloud Run MCP server since `1ba142f` 2026-11-06). See P8.
- Architecture (`docs/architecture.md` at `56c4765`, lines 7–10 and 14–108): Android app (MVVM/UDF, single `AppViewModel` of 1,974 lines, `Repository`, `DataModeManager` real/demo databases, Room schema v12 with 11 tables, Firebase sync with tombstones, a foreground `TimerService`); `mcp-server/` (Node 22/TypeScript, 45 MCP tools, OAuth 2.1, Cloud Run); a Google Sheets export bridge; a GCP billing kill-switch. View 2 of the same file maps CI: `build.yml` (script tests on Ubuntu and Windows, MCP tests, Gradle unit tests), `pr-review.yml` (Claude review, auto-fix, auto-merge), `claude.yml` (`@claude` assistant), `release.yml` (signed APK release on every merge).
- Largest files at HEAD: `ProgressScreen.kt` 6,048 lines, `SimplifiedBlockLogComponents.kt` 4,503, `LibraryScreen.kt` 4,471, `SessionEditor.kt` 4,341, `FatLossAnalytics.kt` 4,078 (`wc -l`).
- Releases: tags `v3.0.253`–`v3.0.262` in the last week (`gh-axi release list`), one per merge; `app/build.gradle.kts` still says `versionName = "3.0.0"` (line 18).

## The management surface

Present at HEAD (`56c4765`) unless marked deleted.

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Gemini/Antigravity project instructions | `GEMINI.md` | Stack, commands, 8 core guidelines, definition of done | 26 lines (peak 64 on 2026-08-25) | `8e376c8` 2026-08-14 | `ce8062d` 2026-12-06 | agent commits | yes, but partly stale (P8) |
| Antigravity workspace rules | `.agents/rules/01_stack_and_architecture.md`, `02_testing_verification.md`, `03_compose_ui_standards.md`, `04_build_and_apk_sync.md`, `local_test_apk.md` | Layering, testing gate, Compose standards, build/APK, emulator CLI | 28+28+15+22+29 = 122 lines | `a71a41a` 2026-08-13 / `8e376c8` 2026-08-14 | 01: `e7ec3fc` 2026-12-07 | agent commits; 01 extended by the Claude reviewer's auto-fix in PR #724 | partly; 02 still references the removed snapshot pre-release |
| Skill | `.agents/skills/android-build-and-test/SKILL.md` | Build/test runbook | 27 lines | `8e376c8` 2026-08-14 | same | agent | unchanged since creation |
| Claude PR reviewer | `.github/workflows/pr-review.yml` + `.github/workflows/prompts/pr-review.md` | Review diff, auto-fix in place, file follow-up issues, wait for CI, squash-merge, close parent story | 327 + 65 lines | first version `620f261` 2026-08-24 (deleted `c57feac` 2026-09-03); current version `9a0b9f5` 2026-10-23 (#611) | `ce8062d` 2026-12-06 / `e7ec3fc` 2026-12-07 | agent commits | yes; 180 runs total |
| `@claude` assistant | `.github/workflows/claude.yml` | Interactive mentions | 40 lines | `9a0b9f5` 2026-10-23 | same | agent | present but never ran: all 143 runs "skipped" (Actions API, two pages) |
| CI, release | `.github/workflows/build.yml`, `release.yml` | Unit/script/MCP tests, sticky test summary; signed release on merge | 125 + 206 lines | both `6d4ff55` 2026-06-28 | `a51d7d4` 2026-11-10 / `8927ee5` 2026-08-26 | agents | yes |
| Workflow and doc contract tests | `scripts/tests/*.Static.Tests.ps1` (14 test files total, 3,356 lines in `scripts/tests/`) | Regex assertions that workflows, prompts, `docs/architecture.md`, `README.md` and `.agents/rules/local_test_apk.md` contain required text | e.g. `ClaudeWorkflows.Static.Tests.ps1` 170 lines | Aug 25 onwards | `e7ec3fc` 2026-12-07 | agents | yes |
| Issue templates | `.github/ISSUE_TEMPLATE/user-story.yml`, `subtask.yml` | SMART user story; subtask "under two hours, one pull request" | 171 + 150 lines | `a40cef2` 2026-08-19 | `c57feac` 2026-09-03 | owner ("org-wide issue templates") | dormant: no `[Story]` issue since October |
| Changelog | `CHANGELOG.md` | Keep-a-Changelog; one very long paragraph per PR | 643 lines, 243,181 bytes; longest line 4,292 chars | `70f7041` 2026-08-18 (#33) | every PR (228 commits) | agents (PR reviewer adds entries) | yes; but everything since 3.0.8 (2026-08-17) sits under `[Unreleased]` (lines 10–424) while release tags reached v3.0.262 |
| Architecture map | `docs/architecture.md` | Two Mermaid views plus inventory, functionality-to-system and pipeline matrices | 176 lines | `e7ec3fc` 2026-12-07 (#748) | `56c4765` 2026-12-09 | agent, under external "Global Rule 4" | yes; reviewer checks freshness each PR |
| Feature specs (Spec Kit output) | `specs/001-…` to `specs/036-…` (035 folders; 033 never committed) | spec, plan, research, data-model, contract, quickstart, tasks, checklists per feature | 390–908 lines per folder; 20,218 lines total | `c5584b8` 2026-10-22 | `624b9bf` 2026-12-02 | agents (Spec Kit skills) | frozen: kept as history after Spec Kit removal |
| Design system | `design-system/crosstraining/MASTER.md` + 7 `pages/*.md` | UI source of truth (generated with a third-party `ui-ux-pro-max` skill) | 125 + 483 lines | `cebfba3`/`3956f7a` 2026-11-22/23 | `e1a907a` 2026-12-06 | agents | stalled; 47 absolute `file:///c:/…` links remain (issue #727 open) |
| Orphan verification doc | `docs/ARCHITECT-WORKFLOW-VERIFICATION.md`, `scripts/tests/test-architect-workflow.sh` | Verification of the deleted `architect.yml` | 128 lines | `018ea13` 2026-09-01 | same | agent | orphaned (issue #726 open; also scheduled for deletion in an external plan dated 2026-09-02) |
| Tech-debt backlog | GitHub issues labelled `tech-debt` | Non-blocking review follow-ups filed by `pr-review.yml` | 97 open, 0 closed among those filed since October (the 93 older, August-era `tech-debt` issues are all closed; search API) | 2026-10-23 (#612) | 2026-12-09 (#755) | Claude reviewer via workflow | written, never worked (P3) |
| Labels | 32 labels; 15 described "Automated pipeline label …" plus 9 pipeline-state labels (`needs-triage`, `queued`, `ready-for-dev`, `dev-implemented`, `review:approved`, …) | Pipeline state | — | Aug 2026 | Sep 3 purge of 23 labels (`c57feac` CHANGELOG entry) | workflows | leftover taxonomy (issue #725 open) |
| Deleted: Spec Kit | `.specify/` (constitution, templates, PowerShell+Python scripts, workflow), `.agents/skills/speckit-*` (10 skills) | Spec-driven lifecycle | 4,237 + 2,464 lines deleted | `c5584b8` 2026-10-22 | deleted `ce8062d` 2026-12-06 (#724) | Spec Kit 1.2.2 installer, `agy` integration | abandoned |
| Deleted: constitution | `.specify/memory/constitution.md` | 7 principles, quality gates, governance | 36–50 lines; v1.3.0 | 2026-10-22 | amended 2026-11-10; deleted 2026-12-06 | agents | principles 1–5 and 7 folded into `.agents/rules/01` |
| Deleted: plan files | `docs/draft-requisites/implementation-plan.md` (+5 archived copies, +5 per-feature drafts, 1 HTML mockup) | Living per-feature plan with multi-round "3-Amigos" reviews | 80–1,471 lines per version; 6,429 lines deleted | `c57feac` 2026-09-03 | deleted 2026-12-06 | agents | abandoned |
| Deleted: living architecture | `.graph/architecture.md`, `.graph/ISSUE_SPECIFICATION.md` | Layer boundaries, 20 patterns, anti-patterns; per-story spec scratch file | 377→781 lines; 135–391 lines | `b13f8f6` 2026-08-29; `29780e7` 2026-10-06 | last real update `ef484ee` 2026-09-20; deleted 2026-12-06 | orchestrator agents | abandoned; replaced by `docs/architecture.md` |
| Deleted: in-repo agent pipeline | `.github/workflows/{architect,three-amigos,dev-test,merge,pr-review}.yml`, 7 prompts, `.claude/tasks/` (5), `.antigravity/tasks/` (4), `scripts/local-pipeline/` (4 wrappers, 2,565 lines), 3 Architect test suites | Architect → Three Amigos → Dev & Test → PR Review → Merge → Backlog Triage | 6,262 lines deleted in `c57feac` | 2026-08-23 (`83eb79c`) | deleted 2026-09-03 | Claude Sonnet 5 co-authored | abandoned; moved to external `graph-engineering` |
| Deleted: Antigravity personas | `.antigravity/agents/developer.md`, `tester.md`, `rules.md`, `workflows/android-tdd.md` | Developer persona denied writes to `app/src/test/**` | 60 lines | 2026-08-14 | deleted 2026-12-06 | agent | abandoned; the rule text survives in `.agents/rules/02` §4 referring to a non-existent `@Developer` |

## How work flows

Five regimes, each visible in the history:

1. **Jun 28 – Aug 22: owner prompts an agent directly.** Merge-commit PRs #1–#20 from `feat/*` branches, version bumps inside feature commits (e.g. `f62fa86` "bump version to 1.3.0"). From 2026-08-19 to 08-23 the owner ran a manual two-agent loop in issue comments: a Claude reviewer posted numbered review points and an Antigravity/Gemini developer replied "Developer comment: … I have pushed fixes" (issues #36–#53; e.g. comments on #40 2026-08-20 "Third round of review, after commit `8c44352`").
2. **Aug 23 – Sep 2: in-repo agent pipeline.** Owner ("PO") writes a SMART story with `user-story.yml`; label `status:ready-for-architect` triggers the Architect (Claude Opus, later Sonnet 5) which creates INVEST subtasks; Three Amigos (Gemini) issues a batch verdict; Dev & Test (Antigravity `agy.exe`, Windows scheduled task) implements one subtask per PR; PR Review (Claude) comments and labels, files follow-up issues; Merge node merges; Backlog Triage clusters follow-ups into new stories (`GEMINI.md` at `38b6eaf`, section "Agentic SDLC Pipeline"). Sizing rule: "One subtask = one deliverable, under two hours, one pull request" (`.github/ISSUE_TEMPLATE/subtask.yml` line 9). Average squash commit in August: 142 changed lines (first-parent `--shortstat`).
3. **Sep 3 – Oct 22: external Graph Orchestrator.** In-repo pipeline deleted (`c57feac`); a Python daemon in `AntaresAndBharani/graph-engineering` (external README: "Streamlined 2-Node Parallel Engine: Architect ... and 3-Amigos DevTest") drives labels `needs-triage → architect-processed → queued → ready-for-dev → dev-implemented` (`GEMINI.md` at `c57feac`). Each feature's plan is written into `docs/draft-requisites/implementation-plan.md` with review iterations, then copied into the story issue (issue #563 body "Final Decision Plan ... Tri-Role Architect Council Deliberation (FA, TL, QA)"); DevTest merges subtasks sequentially on green CI with no LLM code review (PRs #474–#609 sampled carry only CI comments; #451 comment "Reviewer Gatekeeper: Deterministic Quality Gate passed (CI 100% Green, mergeable). Approving and executing auto-merge").
4. **Oct 22 – Dec 2: Spec Kit + Claude reviewer.** One feature = one spec folder = one PR (`feat/0NN-…` branches). The owner's words go into `spec.md` "Input" (e.g. `specs/026-…/spec.md`: "After the latest changes ... we cannot add reps/cal/time ... We have to get that functionality back."). An external `/e2e-sdlc` skill ran grill-me → `speckit-constitution` → specify → clarify → plan → HTML mockup approval gate → checklist → tasks → analyze → implement → converge → PR (external `graph-engineering/skills/e2e-sdlc/SKILL.md` lines 1–41). `pr-review.yml` reviews with Claude Opus 5.5, edits the branch itself, approves, waits for CI, squash-merges, and files follow-ups as `tech-debt` issues. Average squash commit in November: 3,044 changed lines.
5. **Dec 6 – Dec 9: global rules + reviewer.** Spec Kit removed (#724). External cross-repository rules created 2026-12-07 in `gh-development-dashboard/.agents/rules/` (grill-me refinement-only; `/plan` with research subagent, HTML mockup and approval gate; pre-PR audit and CI watch; `docs/architecture.md` standard). PR bodies now carry "Architecture Impact" and "Pre-PR Audit & Blast-Radius" (true for #748, #750, #753; false for #728–#740 on Dec 6). No spec files are written any more; intent lives in the PR body and the agent conversation.

### Unit of work 1 (Spec Kit era): SPEC-036 workout undo and reorder

- Intent: `specs/036-workout-undo-and-reorder/spec.md` line 6 quotes the owner: "if we remove a block or exercise by mistake, I want to have the chance to un-do that ... I want to be able to sort the new exercise/complex".
- Plan and tasks: `plan.md` (92 lines), `tasks.md` (117 lines, 23 of 24 tasks ticked; the unticked T024 is "commit, ... push ..., open PR" because the file is committed before that step), two checklists (34 items, all ticked, including "Written for non-technical stakeholders" although the spec names `SnackbarDuration.Long`, `uiKey`, `CompactBlockEditor`). Spec header "Status: Complete".
- Agent work: PR #721 (https://github.com/AntaresAndBharani/crosstrainingapp/pull/721), 22 files, +3,282/−73 (`624b9bf`); body "Mission Plan" cites spec, plan and design-system page, local test counts (966 tests).
- Review: Claude verdict at 05:19 (PR opened 05:12): APPROVED with auto-fix. The reviewer found and fixed a real cross-screen bug ("Edit Session could change the live Log workout's timer queue through legacy timer keys (violated FR-017)"), moved hardcoded strings to `strings.xml`, and added a CHANGELOG note.
- Merge: squash-merged at 05:22 by the workflow under the owner's PAT, 10 minutes after opening.
- Follow-up: two non-blocking items filed as issues #722 and #723; both still open. SPEC-036 was then superseded four days later by PR #728 "unify cross-screen undo recovery, reordering, and cascade protection" (+4,282/−1,141), which has no spec folder.

### Unit of work 2 (pipeline era): story #67 and its descendants

- Intent: issue #67 (https://github.com/AntaresAndBharani/crosstrainingapp/issues/67), a SMART story: surface unit-test results in the CI summary and a sticky PR comment.
- Plan: Architect comment 2026-08-24 15:44 "Created: #69 #70 #71"; Three Amigos batch verdict READY at 16:03 with per-subtask BDD scenarios.
- Agent work and review: PR #77 created `scripts/summarize-unit-tests.ps1`; PR Review filed follow-ups, e.g. issue #78 "Harden summarize-unit-tests.ps1 so no input can make it exit non-zero" ("Flagged during review of #77, deliberately not blocking it").
- Follow-up: Backlog Triage closed #78 as "absorbed and consolidated into parent story #106", which was decomposed and implemented (e.g. PR #126), whose reviews filed further follow-ups, and so on. Between 2026-08-23 and 2026-08-27 there were 149 commits, none touching `app/src/main` (`git log --since=2026-08-23 --until=2026-08-28 -- app/src/main` returns nothing; only `app/build.gradle.kts` changed once); `scripts/` grew from 11,311 to 250,664 bytes (`git ls-tree -r -l` at the commit before the window and at its last commit; 311,760 by the end of 08-28). Story #67 itself had to be closed by hand: "it predates the 2026-08-25 native Sub-issues migration, so the automated close-check ... couldn't find the link".

## Findings by problem

### P1 Cannot tell what is done
- What they do: in each era a different surface: issue labels and sub-issue progress (Aug–Oct: `architect-processed`, `dev-implemented`, `status:done` set when all sub-issues close, `pr-review.yml` step "Close the parent story once every subtask is done"); per-spec `Status:` header and `tasks.md` checkboxes (Nov); release tags and sticky CI comments (always); `docs/architecture.md` as a map of what exists (Dec).
- Evidence the problem shows: spec `Status:` values are meaningless after merge. Across the 35 folders: "Ready" ×9, "Approved" in various wordings ×19, "Draft" ×4 (019, 020, 027, 031, all shipped), "Clarified" ×1, "Complete" ×2 (`grep -m1 '**Status**' specs/*/spec.md`). Every `tasks.md` is fully ticked except a final "commit/push/open PR" task left open in 022, 025, 027, 036 because the spec is committed in the same squash commit as the code. Checklists are 100% ticked in all 35 folders. CHANGELOG has not cut a version since 3.0.8 (2026-08-17) while the release workflow has published up to v3.0.262. The Sep 3 label purge stripped labels from the 261 issues closed in August (483 of 754 items now unlabelled), erasing the earlier status record.
- Cost: none of these surfaces is maintained after merge; the owner has no persistent "where the product stands" view inside the repository. Inferred: the external `gh-development-dashboard` (an Android app with `ArchitectureComplianceSection.kt`, `AnalyticsScreen.kt`) may be that view; not verified.

### P2 A fix keeps coming back
- What they do: unit tests per change (unit tests grew from 16 at PR #126 on 2026-08-25 to 440 by 2026-09-13, 601 by 2026-10-06, 966 by 2026-12-02 and 1,053 by 2026-12-09, per sticky test comments and PR bodies); constitution principle V "strictly idempotent by natural entity identity" written after repeated sync bugs; the reviewer checks tombstone reconciliation when `UserCloudSyncManager.kt` changes (`prompts/pr-review.md` lines 9–11).
- Evidence the problem shows: cloud sync was fixed repeatedly. `UserCloudSyncManager.kt` history: "add 10-second timeout to cloud sync" (`c9e9fc4` 07-31), "prevent routine duplication ... cloud sync" (`7582950` 08-05), "resolve Cloud Sync authentication and timeout issues" (`7551490` 08-12), a 4-subtask story on "Sync Now" errors (`3c0e6d4`, `7aa226d`, `8f9d798`, `5db9fcc` 09-03), tombstones (`b330ff0` 09-07), "enforce idempotent cloud synchronization and clean duplicate database entries (SPEC-015)" (`19a6d56` 11-07); and open issues #639, #651, #679, #729, #730, #731, #734 are still about sync. Google sign-in was fixed in #18, #19 ("Developer Error 10"), #27 ("fix duplicate Google account chooser"), then migrated to Credential Manager (`3c0e6d4`). A feature regressed across specs: SPEC-026's input is "After the latest changes ... we cannot add reps/cal/time ... We have to get that functionality back" (`specs/026-…/spec.md`), restoring what SPEC-019 had added and SPEC-025 had removed. The timer needed "enforce single timer loop" (`a4363a1`, #750, "Fixed a 2x+ concurrent coroutine loop bug", CHANGELOG line 14).
- Cost and limits: tests are written by the same agents and gated by the same reviewer; no E2E check runs any more (see "Tried and abandoned").

### P3 Deferred things vanish
- What they do: since 2026-10-23 every PR review may emit `followup_backlog_issues`, which `pr-review.yml` turns into GitHub issues labelled `tech-debt` (`pr-review.yml` at `56c4765`, Python block `for item in data.get('followup_backlog_issues', [])`). In August a Backlog Triage node consumed such issues; its prompt required "Every issue listed above must end up in exactly one cluster this run — none may be left out" (`.antigravity/tasks/backlog-triage.md` at `c57feac^`).
- Evidence the problem shows, two opposite failures: (a) August: exhaustive triage turned every review nit into a story, decomposed and implemented, producing more nits. Issues #55–#415 (260 issues in five days) are almost all about the pipeline's own PowerShell and CI (231 match a CI/script keyword regex; the rest are also scripts, e.g. #377 "Find-RawGhApiCommentCalls constant propagation ignores lexical scope boundaries"). (b) Since October: 97 `tech-debt` issues opened, 0 closed, and none of their numbers appears in any commit message or in `CHANGELOG.md` (loop over issue numbers with `git log --since=2026-10-23 | grep "#N"`: no output). Some were silently fixed: #620 asks to replace hardcoded `Color(0xFF10B981)` in `WeightedAverageEstimationRowItem`; the colour was removed by SPEC-030 (`git log -S '0xFF10B981'` → `3956f7a` 2026-11-23) but #620 is still open. Some decided cleanups never happened: the external deprecation plan of 2026-09-02 lists `docs/ARCHITECT-WORKFLOW-VERIFICATION.md` and `test-architect-workflow.sh` as "DELETE"; both are still at HEAD and were re-filed as issue #726 on 2026-12-06.
- Cost: an unbounded, unread backlog (about 2.2 issues per reviewed PR, 97/45) versus, in August, an unbounded self-feeding work queue.

### P4 The instructions keep growing
- What they do: keep `GEMINI.md` short and push rules elsewhere: changelog rule "migrate changelog maintenance rules to global config (#34)" (`d63c8eb` 2026-08-18 deleted `.agents/rules/05_changelog_maintenance.md`); the pipeline quick-reference was replaced by a pointer ("Full design and rationale live in the `AntaresAndBharani/graph-engineering` repo ... this is the quick-reference ... not a copy", `GEMINI.md` at `45c6b48`); since 2026-12-07 planning/audit/architecture rules live in another repository's `GEMINI.md` and `.agents/rules/`, mirrored for "local Antigravity IDE parity" (external `gh-development-dashboard/.agents/rules/01_global_plan_workflow.md` header).
- Evidence: `GEMINI.md` 20 → 64 lines (Aug 14 → Aug 25) → 45 (Sep 3) → 26 (Dec 6); see the size table below. `.agents/rules/01` grew from 18 to 28 lines when the reviewer folded constitution principles into it in PR #724. Instruction volume did not shrink overall: it moved into Spec Kit skills (2,464 lines), the constitution, `prompts/pr-review.md` (65 lines of review checklist), and external repos.
- Where it breaks: rules now live in at least four places (`GEMINI.md`, `.agents/rules/`, `prompts/pr-review.md`, external global rules), with overlaps that disagree (P8).

### P5 Cannot tell which part a change belongs to
- What they do: `.agents/rules/01_stack_and_architecture.md` names UI, Data and Utility layers; `.graph/architecture.md` (Aug 29 – Sep 20) had "Layer Boundaries & Clean Architecture", 20 named patterns and anti-patterns; `docs/architecture.md` (Dec 7) has a "Functionality → System Call Matrix" (lines 89–108) mapping each user flow to entry-point files and target systems; the PR reviewer is told to "Check MVVM & UDF boundaries".
- Evidence the problem shows: no automated layering check exists; four data-layer files import UI packages (`grep -rl 'import com.fractanomics.crosstraining.ui' app/src/main/java/.../data` → `DataModeManager.kt`, `RelativeStrengthAnalytics.kt`, `CycleGoal.kt`, `SessionTiming.kt`); the reviewer files this as tech-debt (#755 "Decouple DataModeManager (data layer) from ui.timer types"; #626 "Move CycleGoal display formatting out of the data model") rather than blocking. The 1,974-line `AppViewModel` serves every screen, while rule 03 requires a stateful route plus stateless screen with `onAction` per screen; only 3 main files use `onAction` (grep).

### P6 Decisions do not persist
- What they do: decisions recorded as "Locked Product & UX Decisions" in per-feature drafts (`docs/draft-requisites/routine-timer-queue.md` at `ce8062d^`), "Final Decision Plan" sections, "Clarifications" in specs, the constitution (versioned 1.3.0 "Ratified 2026-10-22 | Last Amended 2026-11-10"), and process decisions in commit bodies (`653dd41`: "PO chose simplicity over throughput for now"; `c720d88`: "PO's explicit cost call").
- Evidence the problem shows: the plan file was a single path overwritten per feature (`docs/draft-requisites/implementation-plan.md` 755 → 1,265 → 630 → 357 → 1,471 → 572 → 1,211 → 311 → 443 → 80 → 259 → 284 lines across 14 commits, Sep 3 – Oct 23), so earlier decisions survive only in git history; five timestamped archives existed only from Oct 22 to Dec 6. The constitution was deleted on Dec 6; the reviewer, not the owner, decided in PR #724 to carry its principles forward ("the deleted constitution held core principles that weren't documented anywhere else ... I added a short Core Project Principles section", PR #724 verdict comment) and to drop principle VI. Intent decisions referenced by 10 specs live in external Gemini share links (`share.gemini.google/...` in `specs/011`, `013`, `016`–`019`, `021`–`023`, `028`).

### P7 The product drifts from the intent
- What they do: capture the owner's raw words (spec `Input:` lines; plan "Background & User Requisites"); force a refinement interview (`/grill-me`) and an HTML mockup approval gate before coding (external `e2e-sdlc` skill; external global rule 01 "STOP and wait for approval"); the Sep-era "Verdict Matrix" compared each proposal item with "Ground Truth Codebase Analysis" (`implementation-plan.md` at `c57feac`, lines 21–27).
- Evidence the problem shows: SPEC-026 restores lost functionality (P2). The weight-pace and forecast card was reworked again and again: 24 of the 37 commits between 2026-10-06 and 2026-11-13 have "weight", "pace", "forecast", "estimat", "momentum", "velocity" or "expected today" in their subject (`git log --since=2026-10-06 --until=2026-11-14 --format=%s | grep -icE ...`), with specs 001–005, 007–010, 016, 017 and 020. Many are small owner corrections such as SPEC-008 "I think there is a bug ... the expected today for 14,21 and 28 don't look good". Inferred: intent was refined by trying the shipped APK, not fixed up front.

### P8 Documents drift from the code
- What they do: static contract tests assert that docs and workflows contain required text (`ClaudeWorkflows.Static.Tests.ps1` lines 153–169 check `docs/architecture.md` has View 1/View 2/matrices and that `README.md` links it; `LocalTestingDocumentation.Static.Tests.ps1` checks `.agents/rules/local_test_apk.md` and `docs/local-testing.md` mention the CLI flags); the PR reviewer must check "Architecture Diagram Freshness" and may "auto-fix deterministic drift in-place" (`prompts/pr-review.md`); issue #749 proposes asserting pinned counts.
- Checked at HEAD: `docs/architecture.md` pinned counts are correct (Room `version = 12` at `AppDatabase.kt` line 50; 11 `@Entity` files; 45 `registerTool(` calls in `mcp-server/src/mcp.ts`; 14 `*.Tests.ps1` files). Stale elsewhere: `README.md` "No account, no server, no cost" and "Every pull request runs the PR Snapshot Build & Pre-Release workflow" (snapshot removed `aef9b84` 2026-08-27; `build.yml` is now "PR CI & Test Verification"); `.agents/rules/02` §6 "complete ... once the PR checks pass and the snapshot pre-release is published" (same removal); `.agents/rules/02` §4 names `@Developer`, a persona deleted with `.antigravity/` on Dec 6; `GEMINI.md`'s "Full Pre-PR Verification Suite" omits `lintDebug` which `.agents/rules/02` includes. The deleted `.graph/architecture.md` still said "Migrations v1-v8" and mentioned MCP zero times on 2026-12-05 while the database was at v10 and the MCP server had existed for a month (`git show ce8062d^:.graph/architecture.md | grep`). The contract tests also freeze obsolete content: issue #725 notes `ClaudeWorkflows.Static.Tests.ps1:98` asserts the obsolete `dev-implemented` label.

### P9 Work is badly sized or handed out
- What they do: Aug: subtasks "under two hours, one pull request" with XS/S/M size fields (`subtask.yml`; Architect output schema `"size": "XS | S | M"` in `.claude/tasks/architect-decompose.md` at `c57feac^`); "one story at a time" instead of a lock (`653dd41`); Sep–Oct: DevTest "deterministically resolves the lowest open subtask in ascending ID/sequence order" (`GEMINI.md` at `c57feac`); Nov: one spec per PR; Dec: one feature per PR with a blast-radius section.
- Evidence: average changed lines per first-parent commit by month: Aug 142, Sep 871, Oct 1,379, Nov 3,044, Dec 3,714 (max 14,215 for #724). Recent PRs: #744 +4,676/−319 over 36 files; #728 +4,282/−1,141. In August, tiny units plus automatic follow-up generation produced the runaway in P3. Handoff friction: the August pipeline needed a "pipeline lock" issue (#61 "[Infra] Antigravity pipeline lock — do not close"), then dropped it; `ff87519` merged two scheduled tasks because "PO hit Gemini's 5-hour Antigravity quota ... Every poll spawns a brand-new session".

### P10 Cannot trust the output
- Gates now: CI (`build.yml`, Ubuntu+Windows script tests, MCP tests, Gradle unit tests); Claude Opus 5.5 reviewer with an Opus advisor that edits the branch and approves; merge only after CI passes on the post-fix SHA; a 3-round cap that escalates with `status:needs-po-input`; release signing verification.
- Evidence: all 45 PRs from #611 to #753 were checked: 41 got "APPROVED" with "Auto-Fix Applied", 1 APPROVED without fix (#715), 3 got no verdict (#683, #688, #689), 0 "CHANGES_REQUESTED", 0 escalations. 42 of 45 merged within 15 minutes of opening (median 7.5 minutes; GitHub `created_at`/`merged_at`). The 3 missing verdicts led to "fix(ci): harden Claude PR Review workflow against silent skips" (`46adba3` 2026-11-21, pushed directly to `main`) and a "Fail when review produced no verdict" step. The reviewer does find real bugs (PR #721 timer-queue key collision), but the same agent then approves its own fix. From Sep 3 to Oct 22 there was no LLM review at all, only a CI gate. Contract tests are regex checks on text, not behaviour. The `@claude` workflow never ran (143 skipped runs).
- Where it breaks: no human approval step is recorded on any PR since August; verdict comments appear under the owner's login because the workflow uses `ORCHESTRATION_PAT`, so the record cannot show whether the human read anything.

### P11 Overwhelm over time
- What they do: automate the human out of the loop ("Past that point the whole loop ... runs without you", `GEMINI.md` at `38b6eaf`); cut model cost (`c720d88`, `a92d6fa` "move Architect from high to medium reasoning effort"); move orchestration out of the repo (Sep 3) and then out of the daemon (Dec); delete accumulated process files in bulk (Sep 3: −6,262 lines; Dec 6: −14,201 lines).
- Evidence the problem shows: the August spiral (P3) consumed five days and about 150 commits with no product change; the external deprecation plan says leftover pipeline files "actively pollute context for AI agents, causing label confusion" (external `crosstrainingapp-pipeline-deprecation.md` line 13). After each regime change, remnants linger: orchestrator labels (#725), orphan verification doc (#726), absolute local links (#727), 97 unworked issues.

### P12 Document sprawl
- Evidence: Markdown files added per month: Aug 39, Sep 3, Oct 90, Nov 246, Dec 11; deleted: Aug 8, Sep 16, Dec 33 (`git log --diff-filter=A/D --name-only -- '*.md'`). Each Spec Kit feature adds 8–10 files (spec, plan, research, data-model, contracts, quickstart, tasks, 1–2 checklists); in November each also added a `docs/draft-requisites/*.md` and a `design-system/.../pages/*.md`. At HEAD, `specs/` is 20,218 lines against 70,804 lines of app code. `CHANGELOG.md` is 243 KB of single-paragraph entries. Sprawl was cut by bulk deletion (#724) and by consolidating architecture into one required file (`docs/architecture.md`, "a single canonical architecture & infrastructure document", external global rule 03).

### Other: Process churn (the management system itself becomes the project)
- Evidence: in August, more commits went to the pipeline than to the app (P3 numbers). Five regimes in about four months (see timeline). Each regime was introduced inside or alongside feature work (Spec Kit arrived inside feature PR #607, `c5584b8`) and removed in a single bulk PR.

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis

Partly present, never as a durable status surface.
- Closest match (Sep 3 – Oct 23): `docs/draft-requisites/implementation-plan.md` started from the owner's wishes ("Background & User Requisites": e.g. "Real Data as Absolute Default ... Entering as a Guest must never force Demo Data"), then a "Verdict Matrix" investigated each item against "Ground Truth Codebase Analysis" with file and line references and a verdict (APPROVE / MODIFY), followed by numbered "Resilience Invariants" and a "Final Decision Plan" (at `c57feac`, lines 1–60). A second iteration corrected the first against the code ("Corrected in Iteration 2: `_demoMode` already defaults to `false` at `DataModeManager.kt:37`"). This is the hypothesis applied per feature. But it was one file overwritten for each new feature, so it never showed where the product stands overall, and it was deleted on Dec 6.
- Spec Kit era: wishes are in spec `Input:` lines and user stories with acceptance scenarios; checklists exist, but they check the spec's quality ("No [NEEDS CLARIFICATION] markers remain"), not the product, and they are 100% ticked in all 35 folders; status headers are inconsistent (P1). The constitution recorded durable product-level decisions (display-unit rounding, idempotent sync, 360dp/1.3x font layout, MCP schema compatibility) and the reviewer checks every PR against the same list (`prompts/pr-review.md` "Your Responsibilities" 1), which is a continuous product-versus-decision check. It produces only per-PR verdicts and tech-debt issues, never a checklist of where the product stands.
- Now: principles in `.agents/rules/01` §3 plus the reviewer's checklist; `docs/architecture.md` as a status map of systems (not of wishes). Issue #749 shows the owner's agents want the doc checked mechanically rather than by review.

## Instruction files in detail

| File | Size over time (lines) | Notes |
|---|---|---|
| `GEMINI.md` | 20 (`8e376c8` 08-14) → 22 (`06d4f00` 08-15) → 26 (`be254e3` 08-15) → 27 (`70f7041` 08-18) → 26 (`d63c8eb` 08-18) → 28 (`f1c6e13` 08-18) → 54 (`45c6b48` 08-23) → 61 (`fab481b` 08-25) → 64 (`38b6eaf` 08-25) → 60 (`aef9b84` 08-27) → 45 (`c57feac` 09-03) → 44 (`664feb4` 11-12) → 26 (`ce8062d` 12-06) | Growth came from pipeline label docs and snapshot-release details; both removed. Contains a machine-specific token script path (twice). |
| `.agents/rules/01_stack_and_architecture.md` | 18 → 27 (12-06, reviewer added "Core Project Principles ... Carried over from the retired Spec-Kit constitution") → 28 (12-07, link to `docs/architecture.md`) | Absorbed the constitution |
| `.agents/rules/02_testing_verification.md` | 21 → 24 → 28 → 29 → 28 → 29 → 28 (11-12) | E2E duty replaced by an E2E prohibition on 11-12 |
| `.agents/rules/03`, `04`, `local_test_apk.md`, skill | 15; 17 → 22; 5 → 29; 27 | `local_test_apk.md` text is locked by a contract test |
| `.antigravity/rules.md` | 7 → 8 → 7 → deleted 12-06 | Pointer file to `GEMINI.md` and `.agents/rules` |
| `.specify/memory/constitution.md` | 50 (10-22) → 36 (10-23) → 46 (10-23) → 46 (11-07) → 49 (11-10) → deleted | Principle VI held CI workflow details (concurrency group, label names), i.e. operational detail inside a "constitution" |
| `.graph/architecture.md` (agent-facing standards) | 377 (08-29) → 379 → 393 → 552 → 563 → 656 → 663 → 781 (09-20) → 781 (11-30) → deleted | Updated roughly weekly by "docs(architecture): update architectural standards" commits (`b13f8f6`, `310ce78`, `efd0450`, `9a5c784`, `ef484ee`), then frozen |
| `.github/workflows/prompts/pr-review.md` | 55 (Aug version, deleted 09-03); 65 now | The de facto quality rulebook since October |
| `.claude/tasks/*.md` (5 files, 513 lines), `.antigravity/tasks/*.md` (up to 4 files, 429 lines) | Aug 24 – Sep 3 | Became "judgment-only" prompt templates when the wrappers took over all `gh`/`git` steps (`fd81ab7`: "Do not add any command instructions to this file") |

Layering: `GEMINI.md` (always loaded by Antigravity) → `.agents/rules/*` (workspace rules) → skills → external global rules (whenever `gh-development-dashboard` is attached, per its rule headers) → the CI reviewer prompt. No `CLAUDE.md` or `AGENTS.md` has ever existed (`git log -- CLAUDE.md AGENTS.md` is empty), although Claude co-authors commits and runs the reviewer. How kept small: by moving rules into other repos and into CI prompts, and by deleting whole regimes; rule text is not pruned item by item.

## What the human reads and what is trusted

- Reads (evidence): the owner writes or dictates intent (spec `Input:` lines; issue #67's SMART story); answers grill-me/clarify questions (files in spec folders 001–006, 010, 020, 026 and 030 mention `grill-me`); approves an HTML mockup before coding (external `e2e-sdlc` "single upfront Visual Approval Gate"; `docs/draft-requisites/mockups/workout-warmup-timer-mockup.html` existed until Dec 6); installs APKs from releases (README "Installing on your phone"). Owner decisions appear in commit bodies as "PO chose ...", "PO's explicit cost call".
- Trusted without recorded human reading: code, tests, CHANGELOG entries, spec files and checklists, tech-debt issues, and the merge itself (median 7.5 minutes from PR open to merge for #611–#753, merged by the workflow). Inferred: the owner judges results by using the app, as the steady stream of small corrective specs (P7) suggests.
- Not readable from the repository: whether the owner reads verdict comments, because agents post under the owner's account.

## How practices changed over time

- 2026-06-28: repo created; CI APK pipeline in the first feature commit (`6d4ff55`).
- 2026-07-06 to 07-31: feature PRs with version bumps; no management files.
- 2026-08-13/14: `.agents/rules/` (5 files), `.agents/skills/android-build-and-test`, `.antigravity/` personas, `GEMINI.md` (`a71a41a`, `8e376c8`).
- 2026-08-14: squash-merge PRs start (#21).
- 2026-08-15: automated PR snapshot pre-release and release-on-merge (`be254e3`).
- 2026-08-16: Maestro E2E suite (#29); 08-20 to 08-23 E2E evidence on PRs, failure screenshots, delta E2E (#40, #50, #53).
- 2026-08-18: `CHANGELOG.md` (#33); changelog rule moved to global config (#34).
- 2026-08-19: SMART user-story and subtask templates (`a40cef2`).
- 2026-08-23: headless Architect + Three Amigos workflows (`83eb79c`).
- 2026-08-24: PR Review, Merge, Backlog nodes (`620f261`); Antigravity scheduled tasks (`ea5d45e`); lock protocol added then replaced by "one story at a time" (`b405631`, `653dd41`).
- 2026-08-25: native sub-issues (`fab481b`); Backlog Triage generalised (`caaef49`); cost cut to Sonnet 5 (`c720d88`); Three Amigos merged into Dev & Test (`ff87519`).
- 2026-08-26: all nodes moved to local PowerShell "Fetch → Judge → Act" wrappers (`fd81ab7`, `bd7f8b1`, `d60258c`, `b9ec17b`).
- 2026-08-27: PR snapshot pre-release removed (`aef9b84`).
- 2026-08-29: `.graph/architecture.md` "living architecture" (`b13f8f6`).
- 2026-09-03: in-repo pipeline purged, 23 labels purged, external Graph Orchestrator taxonomy (`c57feac`); `docs/draft-requisites/implementation-plan.md` begins.
- 2026-09-20: last real update of `.graph/architecture.md`.
- 2026-10-06 to 10-13: `.graph/ISSUE_SPECIFICATION.md` used as per-story scratch spec.
- 2026-10-22: Spec Kit 1.2.2 with constitution installed inside PR #607 (`c5584b8`).
- 2026-10-23: Claude GitHub App reviewer with auto-fix, auto-merge and tech-debt follow-ups; `claude.yml` (#611).
- 2026-11-06: MCP server (#638).
- 2026-11-12: E2E duty replaced by an E2E prohibition (`664feb4`).
- 2026-11-21: reviewer hardened against silent skips (`46adba3`).
- 2026-11-22/23: design-system MASTER and page overrides (`cebfba3`, `3956f7a`).
- 2026-11-29: reviewer on Opus 5.5 High plus Opus advisor (#715).
- 2026-12-06: Spec Kit, `.graph/`, `.antigravity/`, draft-requisites removed (#724).
- 2026-12-07: `docs/architecture.md` with reviewer freshness check (#748); external global rules created the same day.

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citations |
|---|---|---|---|---|---|
| In-repo multi-agent SDLC pipeline (Architect, Three Amigos, Dev & Test, PR Review, Merge, Backlog Triage) as GitHub Actions, then Antigravity scheduled tasks, then PowerShell wrappers | 2026-08-23 | 2026-09-03 | External Python Graph Orchestrator | Stated externally: per-repo scripts "actively pollute context for AI agents, causing label confusion"; scheduled tasks already disabled; consistency with other repos (external deprecation plan, 2026-09-02). The commit `c57feac` gives no reason. Inferred contributing cause: the self-feeding follow-up loop (P3) | `83eb79c`, `620f261`, `fd81ab7`, `c57feac` |
| Pipeline lock issue | 2026-08-24 (`b405631`) | 2026-08-24 (`653dd41`) | "one story at a time" rule | "PO chose simplicity over throughput" | `653dd41`, issue #61 |
| Exhaustive Backlog Triage of review follow-ups | 2026-08-25 (`b97e7d6`, `caaef49`) | 2026-09-03 | Nothing; since Oct follow-ups accumulate unworked | Inferred: it generated work faster than product work | `.antigravity/tasks/backlog-triage.md` at `c57feac^` |
| PR snapshot pre-release APK | 2026-08-15 (`be254e3`) | 2026-08-27 (`aef9b84`) | Release on every merge | No reason stated | `aef9b84` |
| Mandatory E2E (Maestro) visual evidence before UI PRs | 2026-08-16 to 08-23 (#29, #40, #50, #53); made mandatory in `GEMINI.md` rule 4 | 2026-11-12 (`664feb4`) | "NEVER start an Android emulator ... unless the user explicitly asks" | Not stated in repo; Inferred: speed/cost (external `graph-engineering` `455c1e1` 2026-09-20 "prohibit emulator boots") | `GEMINI.md` diff in `664feb4`; `e2e/` last changed 2026-09-16 |
| Living architecture standards doc | 2026-08-29 | stale after 2026-09-20; deleted 2026-12-06 | `docs/architecture.md` (systems map, not patterns) plus reviewer freshness check | Inferred: no trigger kept it current (still "v1-v8", no MCP) | `.graph/architecture.md` history |
| Single overwritten plan file with "3-Amigos"/"Tri-Party" reviews | 2026-09-03 | 2026-10-23 (last version); deleted 2026-12-06 | Spec Kit `specs/NNN/` folders | Not stated | `docs/draft-requisites/implementation-plan.md` history |
| Spec Kit (constitution, 10 skills, templates, scripts) | 2026-10-22 | 2026-12-06 | External global rules (grill-me, plan with mockup and approval gate, pre-PR audit, architecture standard) plus the existing Claude reviewer; principles moved to `.agents/rules/01` | Not stated anywhere in the repository: PR #724 body only lists what was removed and kept. Inferred: ceremony without status value (P1), 8–10 files per feature (P12), and a move to cross-repo rules created the next day | PR #724 https://github.com/AntaresAndBharani/crosstrainingapp/pull/724 |
| Developer/Tester personas with write-deny on tests | 2026-08-14 | 2026-12-06 | Text rule in `.agents/rules/02` §4 only | Not stated | `.antigravity/agents/developer.md` at `8e376c8` |
| Interactive `@claude` workflow | 2026-10-23 | effectively never used (143 skipped runs) | — | — | Actions API |

What was kept from Spec Kit: the 35 historical `specs/` folders, the constitution's principles (minus the CI-governance principle VI, "because the static workflow tests already enforce it", PR #724 verdict comment), and the reviewer workflow the constitution described.

## Claims versus evidence

- Author says (`README.md`): "No account, no server, no cost." Not backed: Firebase auth/sync since 2026-07-31; Cloud Run MCP since 2026-11-06; `docs/architecture.md` lists GCP billing guardrails.
- Author says (`GEMINI.md` rule 8): "Development is only complete when ... all remote GitHub Actions CI checks pass." Backed: `pr-review.yml` merges only after `completed:success` on the exact SHA.
- Author says (`.agents/rules/03`): "Never hardcode raw hex colors." Mostly backed at HEAD: all 116 `Color(0x…)` literals in `app/src/main` are in `ui/theme/Color.kt`.
- Author says (`.agents/rules/03`): stateful route plus stateless screen taking `(uiState, onAction)` for every screen. Not backed: 3 main files use `onAction`; one shared 1,974-line `AppViewModel`.
- Author says (`.agents/rules/01`): data layer separate from UI. Partly broken: 4 data files import UI packages (issue #755).
- Spec checklists claim "Written for non-technical stakeholders" and "No implementation details". Not backed by the specs' content (spec 036 names Compose APIs and internal keys).
- Scout notes: 389 commits, 45/100 trailers, 2026-06-28 to 2026-12-09, PR #724 deleting 14,201 lines in 60 files, `specs/001-036` with 033 missing: all confirmed. Corrections: the git author name is "Fractanomics" (the GitHub login is Antares1980); of the 14,201 deleted lines, 6,429 were `docs/draft-requisites` (pre-Spec-Kit plans and November drafts), about 6,700 Spec Kit tooling and skills, 987 `.graph/` files; `.antigravity/` deleted there held personas and workflow only (its tasks had already gone on Sep 3). SPEC-033 was implemented (PR #712, `9f1ff3e`) without a spec folder, only a design-system page.

## Costs, limits, and what does not transfer

- Suits: a single owner building a personal product who can judge results by using the app daily, tolerates large agent-written PRs, and accepts an AI reviewer as the only code reader. The reviewer-with-auto-fix plus CI-gated auto-merge kept throughput high (Nov–Dec: 43 PRs, average about 3,000 changed lines) with no visible review queue.
- Costs: about five days of agent work and roughly 150 commits in August spent on the pipeline's own scripts; repeated bulk rewrites of the process (two purges of 6,262 and 14,201 lines); an unread backlog of 97 issues; stale instruction text after each change; status information that is lost when labels or files are purged.
- Does not transfer: to teams needing human review or audit (verdicts are posted under the owner's account and no human approval is recorded); to projects where the owner cannot test the product directly; to repositories without a CI-runnable test suite (the merge gate is CI only). Exhaustive automatic triage of review follow-ups is shown here to be unsafe without a budget or a human filter.

## Notable excerpts

- `.antigravity/tasks/backlog-triage.md` at `c57feac^`: "**Every issue listed above must end up in exactly one cluster this run — none may be left out.** ... Leaving an issue unclustered means it sits open indefinitely waiting for a poll that groups it, which this pipeline never wants".
- `ff87519` (2026-08-25): "PO hit Gemini's 5-hour Antigravity quota, asked for scheduled tasks to be more efficient. Every poll spawns a brand-new session ... and pays a session-setup cost regardless of how much real work happens inside".
- `653dd41` (2026-08-24): "PO chose simplicity over throughput for now ... Closes the confusion around issue #61 (now closed) by removing the mechanism rather than explaining it further."
- `GEMINI.md` at `38b6eaf`: "**Nothing gets implemented until Three Amigos clears the batch.** Past that point the whole loop — Dev & Test's implementation, PR Review, fix-up rounds, and Merge — runs without you."
- `.github/workflows/prompts/pr-review.md` at `56c4765`: "Only set `\"verdict\": \"CHANGES_REQUESTED\"` if there is a blocking product ambiguity or an architectural issue that cannot be safely fixed without human decision."
- PR #724 verdict comment (2026-12-06): "the deleted constitution held core principles that weren't documented anywhere else in the repo. I added a short *Core Project Principles* section ... I left out the CI-governance principle because the static workflow tests already enforce it."
- `implementation-plan.md` at `c57feac`, verdict matrix row: "**P1: Real Data by Default** | ... | `AppNavigation.kt` (L163) explicitly forces `viewModel.setDemoMode(true)` on `onContinueAsGuest` ... | **APPROVE**".
- `specs/026-daily-routine-metric-targets/spec.md`: "User request (`/e2e-sdlc --full --prompt`): \"After the latest changes when we create a daily routine or logging a workout we cannot add reps/cal/time to the exercises. We have to get that functionality back.\""
- Issue #749: "docs/architecture.md pins several values that drift easily ... so a mismatch fails CI instead of relying only on review-time checks."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Short `GEMINI.md` plus `.agents/rules/` split by topic | P4 | 2026-08-13/14 | in use, partly stale | `8e376c8`; `GEMINI.md` size history |
| Moving rules to a global/cross-repo config | P4, P11 | 2026-08-18 (changelog rule); 2026-12-07 (global rules) | in use | `d63c8eb`; external `gh-development-dashboard/.agents/rules` |
| SMART story + "under two hours" subtask templates | P7, P9 | 2026-08-19 | dormant | `a40cef2`; `.github/ISSUE_TEMPLATE/*.yml` |
| Multi-agent in-repo pipeline (Architect/Three Amigos/DevTest/Review/Merge/Triage) | P9, P10, P11 | 2026-08-23 | abandoned 2026-09-03 | `83eb79c` … `c57feac` |
| Exhaustive triage of review follow-ups into stories | P3 | 2026-08-25 | abandoned | `caaef49`; backlog-triage prompt |
| Review follow-ups filed as `tech-debt` issues, never triaged | P3, P10 | 2026-10-23 | in use (97 open, 0 closed) | `pr-review.yml`; issues API |
| Native GitHub sub-issues + auto-close parent story | P1 | 2026-08-25 | in workflow, unused since Oct | `fab481b`; `pr-review.yml` close_story_step |
| External orchestrator with label state machine | P1, P9 | 2026-09-03 | abandoned (leftover labels, #725) | `c57feac`; external README |
| Single living plan file with per-item verdict matrix against code | P6, P7, hypothesis | 2026-09-03 | abandoned 2026-12-06 | `docs/draft-requisites/implementation-plan.md` history |
| Living architecture standards doc | P5, P8 | 2026-08-29 | abandoned (stale after 09-20) | `.graph/architecture.md` |
| Spec Kit spec folder per feature with constitution | P6, P7, P12 | 2026-10-22 | abandoned 2026-12-06; folders kept | `c5584b8`, `ce8062d` |
| Owner's raw words kept in spec `Input:` | P7 | 2026-10-22 | ended with Spec Kit | `specs/*/spec.md` |
| Grill-me refinement + HTML mockup approval gate | P7, P10 | Oct (external skill); 2026-12-07 global rule | in use (external) | external `e2e-sdlc` and rule 01 |
| Claude reviewer that auto-fixes, approves and auto-merges after CI | P10, P2 | 2026-10-23 (earlier advisory form 2026-08-24) | in use | `pr-review.yml`; 45-PR verdict count |
| Review round cap with escalation label | P10 | 2026-08-24 | in use, never triggered since Oct | `pr-review.yml` ROUND_CAP |
| Regex contract tests over workflows, prompts and docs | P8, P4 | 2026-08-25 onwards | in use | `scripts/tests/*.Static.Tests.ps1` |
| Single canonical `docs/architecture.md` + reviewer freshness check + "Architecture Impact" in PR body | P5, P8, P12 | 2026-12-07 | in use | `e7ec3fc`; PRs #748–#753 |
| Changelog entry per PR | P1, P8 | 2026-08-18 | in use, unversioned since 3.0.8 | `CHANGELOG.md` |
| Mandatory E2E visual evidence | P2, P10 | 2026-08-16 | abandoned 2026-11-12 (now prohibited) | `664feb4` |
| Developer persona barred from editing tests | P10 | 2026-08-14 | abandoned (text rule only) | `.antigravity/agents/developer.md` at `8e376c8` |
| Bulk deletion of a process regime in one PR | P11, P12 | 2026-09-03, 2026-12-06 | recurring | `c57feac`, `ce8062d` |

## Open questions and thin evidence

- Why Spec Kit was dropped is not written anywhere in this repository; PR #724 lists only what changed. The inference (ceremony without status value, file sprawl, move to global rules the next day) is mine. The external `/e2e-sdlc` skill, updated 2026-12-03, still requires `.specify/`, so the drop also retired that workflow for this repo (Inferred).
- Human reading cannot be measured: bots post through the owner's PAT under `Antares1980`; human-written comments are indistinguishable except by tone.
- Model attribution for August–October commits rests on the repository's own pipeline descriptions and labels, not on trailers.
- The external repositories (`graph-engineering`, `gh-development-dashboard`) were only skimmed; how the owner tracks status across repositories (possibly the dashboard app) was not verified.
- Whether `ORCHESTRATION_PAT` is configured (issue #612) and which agent opened PRs since October (local Antigravity, Claude Code, or a cloud VM; PR #753 mentions "this Linux VM") is not determinable from the repository.
- The external deprecation plan names other repositories (`BasketIQ/biq-app`, `biq-app-native`, `biq-playbook`) run by the same orchestrator; not checked.
