# AI dev tasks

A set of two (at first three) plain markdown prompt files that tell a coding agent to write a feature PRD after asking clarifying questions, turn it into a checkbox task list under `/tasks/`, and tick boxes as it works.

## Studied

- Main repository: https://github.com/snarktank/ai-dev-tasks, HEAD `efbffaa` (efbffaac10e68c94e14aaa587c79b7d5015b5ebd), 2025-11-05 "Revise task generation rules and instructions". Date of study 2026-12-09. Cloned to `/tmp/claude-1000/s/562493055157/scratchpad/repos/snarktank-ai-dev-tasks`.
- Repository metadata (GitHub API `repos/snarktank/ai-dev-tasks`, read 2026-12-09): created 2025-04-19, last push 2025-11-05, 7,799 stars, 1,695 forks, 10 open issues/PRs, not archived. No tags, no releases, no CHANGELOG (`gh api repos/snarktank/ai-dev-tasks/tags` and `/releases` both empty).
- History: 65 commits (46 non-merge), `git rev-list --count HEAD`; top committers by `git shortlog -sn`: the author (36 as "Ryan Carson" plus 9 as "snarktank", the same GitHub account), then 13 other committer names with 1 to 3 commits each.
- Issues and PRs: all 78 issues/PRs listed with `gh api 'repos/snarktank/ai-dev-tasks/issues?state=all' --paginate`, sorted by comment count. Read in full: the ten most-commented (#16, #47, #5, #34, #43, #38 title only, #29 title only, #28, #23, #25 title only), plus every thread about removal, staleness, collaboration, context, scope or complexity: #4, #7, #9, #11, #26, #30, #36, #44, #46, #49, #52, #54, #55, #57, #60, #61, #65, #66, #67, #70, #73, #77, #78.
- Adopters checked in depth (blobless clones, `git log`/`git show` only), with the HEAD read: FHFHockey-dev/fhfhockey.com `40e8ce1d`, bxmty/dotca `ea7b059`, ChrisRomp/playa-plan `3c5a47b`, bluewings1211/codebase-RAG `339ec59`, robkhoughton/TrainingMonkey-Clean `0476f86`, treycausey/flowstate `1738574`, pertrai1/eslint-plugin-llm-core `16e02e1`, Art-of-Technology/collab `549e22e4`, trove-app/trove `ffcd560`, olafgeibig/knowledge-mcp `f611a6f`, terrybvaughn/tradehabit-backend `68d819e`. All 11 were picked from code-search hits, keeping the longest-lived and most active. The three named in the scouting leads are included.
- Per-adopter numbers come from a helper script (`/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/adt/survey.sh`) that runs `git log` over these pathspecs: `**/tasks/*prd*.md`, `**/tasks/tasks-*.md`, `**/create-prd.md*`, `**/generate-tasks.md*`, `**/process-task-list.md*` and the `.mdc` variants. Checkbox counts are `grep -c -E '^\s*- \[[xX]\]'` and `grep -c -E '^\s*- \[ \]'` over `git show HEAD:<file>`.
- Code-search queries (GitHub REST `search/code`, 2026-12-09) are listed under Adoption.

## What it prescribes

Artefacts (current HEAD `efbffaa`):
- `create-prd.md` (81 lines). The user tags it in a prompt with a feature description. The agent "*must* ask only the most essential clarifying questions … Limit questions to 3-5 critical gaps", in numbered A/B/C/D form so the user can answer "1A, 2C, 3B" (create-prd.md@efbffaa lines 10, 25-29). It then writes `prd-[feature-name].md` in `/tasks/` (line 12, lines 71-75). The PRD has nine fixed sections: Introduction/Overview, Goals, User Stories, Functional Requirements (numbered), Non-Goals (Out of Scope), Design Considerations, Technical Considerations, Success Metrics, Open Questions (lines 57-65). The reader is assumed to be "a **junior developer**" (line 69). Closing rule: "Do NOT start implementing the PRD" (line 79).
- `generate-tasks.md` (70 lines). It takes "user requirements, feature requests, or existing documentation", which since 2025-11-05 need not be a PRD (generate-tasks.md@efbffaa line 5). Phase 1 writes parent tasks ("likely to be about 5"), with "task 0.0 'Create feature branch'" always first, then stops: "Respond with 'Go' to proceed" (line 17). Phase 2 writes sub-tasks and a `Relevant Files` list with test files (lines 19-20). The output is `/tasks/tasks-[feature-name].md` (lines 9-11, 22). The task file template carries its own execution instruction: "As you complete each task, you must check it off in this markdown file by changing `- [ ]` to `- [x]` … Update the file after completing each sub-task, not just after completing an entire parent task" (lines 43-50).
- Removed on 2025-10-29: `process-task-list.md` (47 lines at 692b95b^). It said: one sub-task at a time and "Do **NOT** start the next sub-task until you ask the user for permission"; when all sub-tasks of a parent are done, run the full test suite, then `git add .` only if tests pass, then a conventional commit; "Add newly discovered tasks"; "Keep 'Relevant Files' accurate and up to date".
- README.md (130 lines): the five steps are 1 create PRD, 2 generate tasks, 3 examine the task list, 4 "Please start on task 1.1 from the generated task list.", 5 Progress ("The AI will continue working through the remaining tasks in the list.", README.md@efbffaa lines 21-79). Installation means cloning or copying the `.md` files and tagging them (lines 100-109).

Roles: a human who answers the clarifying questions, says "Go" between phases and (originally) "yes" after each sub-task, and a single agent that writes everything. Loop: one PRD and one task list per feature, then a new pair for the next feature. There is no project-level artefact, no index of PRDs, no status other than the checkboxes, no rule for archiving or closing a PRD, and no rule for what happens to a PRD after shipping.

What it says it solves, in its own words: "Building complex features with AI can sometimes feel like a black box. This workflow aims to bring structure, clarity, and control" (README.md@efbffaa line 9). Benefits listed include "Step-by-Step Verification: Allows you to review and approve AI-generated code at each small step" and "Clear Progress Tracking: Provides a visual representation of completed tasks, making it easy to see how much has been done and what's next" (lines 95, 98). The author's own framing of its scope is "a very lightweight, simple AI dev task management tool. If you want all the power features, highly recommend Task Master" (https://github.com/snarktank/ai-dev-tasks/issues/7, comment 2025-05-30). Elsewhere he calls it "a beginner way for folks to start using tasks with their AI dev process" (https://github.com/snarktank/ai-dev-tasks/issues/9, comment 2025-06-23).

## Problems it addresses

- P1 (done versus remaining). It says the checkbox task list gives "Clear Progress Tracking" (README@efbffaa line 98). My reading: this only works within one feature, and only while the agent keeps ticking. There is no cross-feature view and no reconciliation step. In adopters the boxes often do not match reality: the 0/77 list in flowstate for a shipped app, and the 0/30 list in codebase-RAG for implemented fixes (see below). Partly addressed, and fragile.
- P3 (deferred items vanish). The PRD's "Non-Goals (Out of Scope)" and "Open Questions" sections record exclusions per feature (create-prd.md@efbffaa lines 61, 65). Nothing collects them across PRDs or brings them back later. The removed process file said "Add newly discovered tasks", but only into the current list. Weakly addressed.
- P6 (decisions persist). Not addressed. There is no decision artefact. The author answered a request for a technical design document with "the detailed tasks that get created tend to cause the AI to think through the architecture" (https://github.com/snarktank/ai-dev-tasks/issues/4) and closed the TDD PR as "intermediate territory" (https://github.com/snarktank/ai-dev-tasks/pull/5). Adopters added a "Decisions (settled)" section to their own PRDs (bxmty/dotca, below).
- P7 (product drifts from intent). The clarifying-question gate and the Goals and Success Metrics sections capture intent per feature before any code is written. Nothing checks the built product against the PRD afterwards. Addressed at entry only.
- P9 (work badly sized). This is its main concern. It splits the feature into about 5 parent tasks plus sub-tasks, and puts a human "Go" between the two levels. The original process file kept work to one sub-task per approval. There is no notion of parallel work or of handing work between agents; a fork added `[depends on: X.Y]` and the author did not adopt it (https://github.com/snarktank/ai-dev-tasks/issues/16). Addressed for one serial agent only.
- P10 (trust and review). Originally it reviewed every sub-task ("Stop after each sub-task and wait for the user's go-ahead", process-task-list.md@692b95b^), and the commit for each parent task was gated on the test suite. Both rules were removed on 2025-10-29 (see timeline). The README still promises "review and approve each change" (README@efbffaa line 13). Was addressed; now it is only a claim.
- P2, P4, P5, P8, P11, P12: not addressed by the method. P12 gets worse: each feature adds two files to `/tasks/` and there is no retirement rule. PR #66 (open, https://github.com/snarktank/ai-dev-tasks/pull/66) proposes per-feature folders.

## How it changed over time

- 2025-04-19 `4bdea49` "Initial commit". Three Cursor rule files with `alwaysApply: false` front matter: `create-prd.mdc`, `generate-tasks-from-prd.mdc`, `task-list.mdc`. Filenames were `PRD-[MEANINGFUL-FEATURE-NAME].md` and `TASKS-[PRD-FILE-NAME].md`. "Likely to be 3-5" parent tasks. Relevant Files came after the task list.
- 2025-04-29 `9636f4c`: `generate-tasks-from-prd.mdc` renamed to `generate-tasks.mdc`; PRD filename changed.
- 2025-05-03 `7b58098`: TDD added (Test/Implement/Verify sub-task triples, jest notes, "junior developer"). 2025-05-06 `0bfa77a`: the TDD-specific terms removed three days later. The jest note survives to HEAD, and issue #57 (open, https://github.com/snarktank/ai-dev-tasks/issues/57) reports that it conflicts in Python projects.
- 2025-05-27 `b0d5c2f`: `task-list.mdc` renamed to `process-task-list.mdc` (issue #2).
- 2025-06-16 `d0ab100` (PR #17) and 2025-06-19 `7e7dceb` (PR #20), both contributed: the process file gains "run the full test suite … Only if all tests pass: Stage changes … Commit" per parent task.
- 2025-06-17 `5a4d75c` (PR #18): clarifying questions given as letter/number lists.
- 2025-06-23: the author closes PR #5 (TDD document step): "I want to keep this workflow as simple as possible … adding a TDD edges us into intermediate territory" (https://github.com/snarktank/ai-dev-tasks/pull/5). The same day he declines Linear sync (#9) and points team users to Task Master.
- 2025-07-01 `ee6a7bc` (PR #28): `.mdc` to `.md`, after the #16 discussion: "it doesn't need to use .mdc files at all … they're just markdown instructions" (https://github.com/snarktank/ai-dev-tasks/issues/16, author comment 2025-06-16).
- 2025-07-11 `c5e0338` (PR #34, merged 2025-07-21): "Assess Current State" step added, so the agent reviews the existing codebase before writing tasks.
- 2025-07-23: PR #36 (task complexity score) closed: "I want to keep this framework as simple as possible" (https://github.com/snarktank/ai-dev-tasks/pull/36).
- 2025-08-08 `9979ac0`: markdownlint config (added 2025-06-20, `be46ee8`) removed "as unused".
- 2025-08-16 `18aa6ba` (PR #41) introduced a truncated sentence ("It's likely to be about "), reverted 2025-09-14 `e9cd5a5` (PR #45). Reported in #46; wording fixed 2025-09-30 `1f518c8`.
- 2025-09-07 `338c7cc` (PR #43, merged 2025-09-27): zero-padded sequence numbers `0001-prd-…`, `tasks-0001-prd-…`.
- 2025-09 to 2025-10: the author closes enhancement PRs: #44 complexity plus per-task docs ("adds extra complexity"), #49 Claude-specific setup ("I do not want to support or favor one agent. AGENTS.md is supported by the most agents"), #52 context confirmation, #54 Cursor commands, #55 subagents ("I'd like to keep this as simple as possible").
- 2025-10-29 (one Amp session; commits carry `Amp-Thread-ID`), a reversal:
  - `62ecb34` removes step 3 "Examine Your Task List" "as agents no longer need hand-holding". `378e903` puts it back the same day ("agents may still benefit from reviewing the generated task list").
  - `692b95b` "Remove process-task-list.md file": "Since step 3 was removed and agents no longer need hand-holding, this file is no longer necessary in the workflow." The step it cites as the reason was restored, but the file stayed deleted.
  - `8e4d9eb` removes the per-task `@process-task-list.md` prompt. `8049340` renames step 5 from "Review, Approve, and Progress" to "Progress" and deletes "If the changes are good, simply reply with 'yes' … You'll see a satisfying list of completed items grow".
  - `5a95c47` removes all tool-specific setup (Cursor, Claude Code custom commands, CLAUDE.md snippet). `494b38b` removes "Originally built for Cursor".
  - Asked why, the author said: "it's no longer needed given the intelligence of current SOTA models" (https://github.com/snarktank/ai-dev-tasks/issues/60, 2025-11-15).
- 2025-11-05 `83b1fad`: sequence numbering reversed (back to `prd-[feature-name].md`) and questions limited to "3-5 critical gaps". `efbffaa` (last commit): generate-tasks takes any requirements, not only a PRD. The filename becomes `tasks-[feature-name].md`. "0.0 Create feature branch" is added. The checkbox instruction moves into the task-file template. The "Assess Current State" step from PR #34 is silently dropped. Its contributor called this a regression and re-filed it as PR #61, still open (https://github.com/snarktank/ai-dev-tasks/pull/34, comments 2025-11-15; https://github.com/snarktank/ai-dev-tasks/pull/61).
- After 2025-11-05: no commits. Open PRs #59, #61, #65, #66, #67 have no maintainer response. Issue #70 (2026-02-01) asks for "your new version of this tool". The author's next repository, snarktank/ralph (first commit `842e766`, 2026-01-07), keeps a `prd` skill that "saves output to `tasks/prd-[feature-name].md`" but replaces the markdown task list with `prd.json` user stories carrying `passes: true` flags, run by an autonomous loop (snarktank/ralph README.md@`6c53cb0` lines 5, 98, 128, 139). Inferred: the method's evolution continued in ralph, and ai-dev-tasks is effectively frozen.

Net direction: almost every change the author made reduces ceremony (fewer files, no tool-specific setup, no per-sub-task approval, no test or commit protocol, fewer questions). Every contributor attempt to add process (TDD, design docs, dependencies, complexity, Linear sync, per-task documentation, debug template, folder organisation) was declined or left unanswered.

## Adoption in real repositories

Code-search counts (GitHub REST `search/code`, 2026-12-09). These count files, not repositories. Legacy code search returns estimates and only the default branch.

| Query | Count (files) |
|---|---|
| `path:tasks filename:tasks-prd` | 600 |
| `filename:create-prd.md "Clarifying Questions"` | 533 |
| `filename:generate-tasks.md "Relevant Files"` | 448 |
| `filename:process-task-list.md "One sub-task at a time"` | 314 |
| `filename:process-task-list.mdc "One sub-task at a time"` | 156 |
| `filename:generate-tasks.mdc "Relevant Files"` | 158 |
| `"Instructions for Completing Tasks" "Relevant Files" path:tasks` (text only in the post-2025-11-05 template) | 277 |
| `"Create feature branch" "Relevant Files" path:tasks` (post-2025-11-05) | 213 |
| `filename:create-prd.md "Limit questions to 3-5"` (post-2025-11-05) | 74 |
| `"I have generated the high-level tasks based on"` | 590 |
| `"stale" "checklist" path:tasks filename:tasks-prd` | 30 (not inspected individually) |
| `path:tasks filename:prd- "Non-Goals" "Open Questions"` | 2,300 (contaminated: snarktank/ralph's `prd` skill and other PRD templates write the same sections to `tasks/prd-*.md`) |

The scouting counts of 600 and 533 reproduce exactly. Paging through the first query returned only 338 items (API cap) from 178 distinct repositories. Most were small: by `gh api repos/<r>`, only 19 of the 178 have 2 or more stars. Rule-file counts (533 and 448) include copies of the prompt files with no generated PRD. The 1,695 forks of the method repository are a separate, larger adoption signal.

Adopters checked (artefact commits = commits touching the pathspecs above; "all" = all commits in the repository):

| Repository | Size and age (commits; first to last commit) | Artefacts added | Artefact commits and span | Still used or dropped | What artefacts look like in use |
|---|---|---|---|---|---|
| FHFHockey-dev/fhfhockey.com | 4,837; 2022-07-06 to 2026-12-05 | 2025-07-09 `34b2518d` (`web/rules/*.mdc`, first task list) | 384 commits, 2025-07-09 to 2026-11-21. In 2026-03, 139 of 147 commits touched artefacts; in 2026-11, 23 of 1,395 | Used, but transformed past recognition. `process-task-list.mdc` deleted 2026-08-05 `0f2658b4` after growing to 211 lines, then restored unchanged 2026-10-09 (`d75f8f91` "ptl"); present at HEAD | 108 task lists by HEAD. At HEAD, 75 lists under `tasks/TASKS` hold 10,268 checked and 352 open boxes, and 41 of the 75 have zero open. A 5,991-line "Master Task List" acts as a reconciliation ledger. 10,317 files under `tasks/` |
| bxmty/dotca | 1,607; 2025-03-17 to 2026-11-16 | 2025-08-22 (`.cursor/rules/*.mdc` plus `tasks/`) | 87 commits, 2025-08-22 to 2026-10-19 | Used. PRDs moved to `tasks/archive/` (`ffa352b` 2026-02-19, `b122b14` 2026-07-12); the newest PRD absorbs its own task list | Archived "superseded" lists keep open boxes: resend 5 of 40 checked, umami 18 of 65. The current PRD has a Status line, "Decisions (settled)" and "Outstanding manual steps" |
| ChrisRomp/playa-plan | 1,120; 2025-04-04 to 2026-12-01 | 2025-05-28 `cc7496a` | 44 commits in `tasks/`, 2025-05-28 to 2025-06-05 | Dropped. Rule files deleted 2026-05-14 `e3b2118` "consolidate agent instructions into AGENTS.md". Later work goes through GitHub issues and Copilot agent PRs | Both PRD task lists fully checked (116/116, 144/144). Two older lists from before the method are partly open (189/270, 138/166). All `tasks/` files last touched 2025-06-05 |
| bluewings1211/codebase-RAG | 121; 2025-06-30 to 2025-12-11 | 2025-06-30 | 59 commits in 5 days, 2025-06-30 to 2025-07-04 (58 touched `tasks/`) | Dropped. The December 2025 work used `docs/plan-two-stage-rag-reranking.md` instead | 13 PRDs in 5 days. 7 of 13 lists fully checked. `tasks-prd-search-functionality-bug-fixes.md` is 0/30 although "fix: Implement comprehensive search functionality bug fixes" (`b7c8849`, 2025-07-04) was merged |
| robkhoughton/TrainingMonkey-Clean | 313; 2025-08-24 to 2026-12-04 | 2025-08-24 `b051c88` | 12 commits, 2025-08-24 to 2025-12-12 | Dropped. Deleted as "files that should be ignored" (`cc283ab`, 2025-09-07), re-added in a bulk reorganisation (`e57cd6d`, 2025-12-12), untouched since. Replaced by a single roadmap with an idea "Landing Strip" (30 commits 2026-06-09 to 2026-12-03) plus `CONTEXT.md` | Lists at HEAD: 73/127, 0/61, 59/59, 71/166, 0/24, 67/67 checked |
| treycausey/flowstate | 92; 2025-09-08 to 2026-12-03 | 2025-09-08 | 5 commits, 2025-09-08 to 2026-08-16 | Explicitly demoted. `c615e1c` (2026-08-11) "docs: flag stale task checklist as not the source of truth" | 0 of 77 boxes checked for an app that shipped |
| pertrai1/eslint-plugin-llm-core | 954; 2026-04-01 to 2026-12-04 | 2026-05-07 `2edb452` | 9 commits, 2026-05-07 to 2026-05-27 | Short burst. The first PRD and task pair was deleted in the commit that added the prompts (`c472943`). No touches after 2026-05-27 | Heavily customised: task list has no checkboxes, uses acceptance criteria, PRD mapping, estimates and an Assumptions section, and links GitHub issue #188, which carries the status (closed 2026-05-27) |
| Art-of-Technology/collab | 3,067; 2025-03-24 to 2026-12-08 | 2025-12-12 `5514d6c7` "Project cleanup" | 1 commit | One-shot. Rule files sit in `.pm/` untouched | Committed once after the work, at 33/44 |
| trove-app/trove | 57; 2025-05-06 to 2026-12-04 | 2025-05-29 | 4 commits, 2025-05-29 to 2025-06-01 | One feature, then unused; rule files remain in `.cursor/rules` | 46/54 checked |
| olafgeibig/knowledge-mcp | 64; 2025-04-22 to 2026-02-13 | 2025-07-12 | 5 commits, 2025-07-12 to 2025-07-13 | Prompt files deleted the next day, `260eb75` "cleanup" | 20/20 checked |
| terrybvaughn/tradehabit-backend | 223; 2025-06-01 to 2026-05-03 | 2025-06-01 | 3 commits, 2025-06-01 to 2025-07-30 | Unused after 2025-07 | 31/31 checked; a second PRD (`prd-goal.md`) never got a task list |

Verification of scouting leads: the playa-plan "44 commits in tasks/ from 2025-05-29 to 2025-06-06" reproduces as 44 commits from 2025-05-28 to 2025-06-05 by author date (`git log --date=short -- tasks/`). The one-day shift is probably a time-zone difference. eslint-plugin-llm-core: I count 9 artefact commits (2026-05-07 to 2026-05-27), not 3 on 2026-05-27. Three of them do fall on 2026-05-27 in `tasks/`, and the other six are under `docs/` on 2026-05-07. collab: 1 commit on 2025-12-12 confirmed.

## What happens in use

- **It is used in bursts per feature.** In 9 of 11 adopters, all artefact activity fits inside days or a few weeks: codebase-RAG made 13 PRDs in 5 days; playa-plan made 44 commits in 9 days; trove, knowledge-mcp and eslint-plugin each had one burst. The repositories then keep going for months without touching `tasks/` (survey table). Only FHFHockey-dev and bxmty used it across more than a year.
- **The checkbox ledger stops matching reality.** flowstate's maintainer (with a model co-author) found "All 77 checkboxes … are unchecked despite the PRD having shipped in September 2025, and AGENTS.md pointed agents at tasks/ as the source of truth with no caveat -- so an agent reading the checklist would conclude nothing was built" (treycausey/flowstate `c615e1c`, 2026-08-11). In codebase-RAG a fully implemented and merged bug-fix list stays 0/30 on main. Inferred: it was worked in a parallel worktree via the adopter's own `/parallelize` command (`ai_docs/parallelize.md`@339ec59), and the ticks never came back. bxmty/dotca archives lists as "superseded" with most boxes open. Archived does not mean done, and only the commit message says so (`b122b14`).
- **The per-sub-task approval loop is the first thing dropped.** The method author dropped it himself (2025-10-29). FHFHockey's customised `generate-tasks.mdc` generates "parent tasks and their sub-tasks in a single pass by default" and pauses "only when necessary". It also adds "minimizing unnecessary planning churn and token waste" and "Task numbers are reference IDs, not a required execution order … identify independent tasks that may be delegated and worked on concurrently" (tasks/TASKS/rules/generate-tasks.mdc@40e8ce1d lines 10, 22-24).
- **The process rule grows, is removed, then comes back.** In FHFHockey, `process-task-list.mdc` grew from 51 lines (2025-07-09 `34b2518d`) to 68 (2026-03-27), 188 (2026-04-11 `91ae8d31` "Big change before PRD workflow test") and 211 (2026-07-15). It added sections on Edit Strategy, Supabase Data Access, Test Strategy, Context Management, Temporary Documentation Control and Ambiguity Escalation. It was then deleted (2026-08-05 `0f2658b4`), and guidance also moved into a 130-line `AGENTS.md` and a delegation file (`mise-en-place.md`, AGENTS.md@40e8ce1d line 13). On 2026-10-09 the 211-line file was restored unchanged (`d75f8f91` "ptl") and is still at `tasks/TASKS/rules/process-task-list.mdc`@40e8ce1d. This is P4 inside one adopter.
- **A rule against new markdown files did not stop doc sprawl.** The 2026-04-11 version of FHFHockey's process rule says: "Do **not** create ad hoc markdown notes, scratchpads, memory files, status logs … For any single task list, create **at most one** new documentation markdown file" (process-task-list.mdc@`0f2658b4^` "Temporary Documentation Control"). Measured with `git ls-tree -r --name-only <rev> -- tasks web/tasks | wc -l` at the last commit before each date, the `tasks/` tree grew from 462 files (2026-04-30) to 609 (2026-08-31), 3,729 (2026-10-31) and 10,317 (2026-12-06). Most are dated `tasks/artifacts/*-2026-1x-xx` directories and `tasks/diaries/`. AGENTS.md now says `tasks/` holds "plans, PRDs, and artifacts … Consult only when the task names one" and "Do not create a planning artifact for routine fixes" (AGENTS.md@40e8ce1d lines 44, 124). P12.
- **The PRD becomes a status log.** FHFHockey's super-goal PRD begins with dated bold paragraphs ("**2026-08-04 local standings timeout-bound correction:** …") prepended above the original sections (tasks/TASKS/super-goal/prd/prd-fhfh-comprehensive-completion-audit-optimization.md@40e8ce1d lines 1-30). Its paired task list is 5,991 lines, touched by 457 commits. It opens with "mechanical master: **5,142/5,307 checked, 165 open**; raw imported: **5,029/5,135 checked, 106 open**" and maintains "imported parity" counts against the 70-odd per-feature lists (same file, line 5). On 2026-10-19 an agent even ticked the six example rows in the template rule itself, annotating them "Historical-only disposition … checked for administrative classification, not implementation", so that a repository-wide count of open boxes would be accurate (tasks/TASKS/rules/generate-tasks.mdc@40e8ce1d, "Output Format"; commit `b8fe1072`). Inferred: checkbox counts had become the project's status metric, so non-work boxes had to be neutralised.
- **What replaces it:**
  - playa-plan: GitHub issues and Copilot coding-agent PRs. After 2025-06-07, 89 of 547 commits are by `copilot-swe-agent[bot]` (`git log --since=2025-06-07 --format=%an | sort | uniq -c`), and the repository has 72 issues and 188 PRs (`search/issues`), of which 41 PRs are by `app/copilot-swe-agent`.
  - eslint-plugin-llm-core: a GitHub issue carries status; the task list carries only the plan.
  - TrainingMonkey: one roadmap file with an untriaged "Landing Strip" that ideas land in and are later triaged into categories with statuses ("docs/architecture/YTM Roadmap.md"@0476f86 "Protocol" section), plus a `CONTEXT.md` glossary.
  - codebase-RAG: one plan doc per feature under `docs/`.
  - bxmty/dotca: one long PRD per initiative with status, settled decisions and manual steps in it, plus a numbered `tasks/code-review-followups.md` for deferred findings.
  - FHFHockey: dated registers, reconciliation files and per-task diaries.
- **Surviving parts:** the clarifying-questions-then-PRD step and the PRD section skeleton (Goals, Non-Goals, Open Questions) survive longest. eslint-plugin-llm-core extended the A/B/C/D question format to task generation (docs/generate-tasks.md@16e02e1 "Clarifying Questions"). The `tasks/` directory name and `prd-`/`tasks-prd-` filenames persist even after process rules are deleted. The checkbox task list survives only where someone actively reconciles it (FHFHockey, at great cost) or where the feature is finished in one sitting.

## Intent and status: the hypothesis

The hypothesis: "write the high-level wishes or decisions, investigate each for where the product does or does not fit, and turn that into checklists that show where things stand".

- What the method writes: per-feature wishes (PRD Goals, User Stories, numbered Functional Requirements, Non-Goals, Success Metrics) and a checklist derived from them. That covers the first and last parts of the hypothesis for new features.
- What it does not do: it has no step that investigates the existing product against the wishes. The "Assess Current State" step that came closest (PR #34, merged 2025-07-21) was dropped on 2025-11-05 (`efbffaa`) and is now only an open PR (#61). The checklist records work to do, not fit or gap. Boxes are ticked by the implementing agent, with no evidence, no link to code and no re-check. Wishes are per feature and never project-level, so there is nothing to check the whole product against. No PRD is ever marked superseded or reconciled.
- How it works in adopters:
  - In short bursts the checklist shows where a single feature stands, accurately: playa-plan 116/116 and 144/144, knowledge-mcp 20/20, tradehabit 31/31.
  - Over months, checklists stop telling the truth (flowstate 0/77 for a shipped product; codebase-RAG 0/30 for merged fixes; dotca archives with open boxes).
  - The one long-lived adopter that kept the idea, FHFHockey-dev, built the "investigate and reconcile" step on top. It has a super-goal PRD for "Comprehensive Completion, Audit, and Optimization", reconciliation files (`completion-gate-reconciliation.md`, `documentation-parity-checkpoint.md`, `end-to-end-state-reconciliation.md` and others under `tasks/TASKS/super-goal/`), and a master list that imports per-feature lists and reports parity counts.
  - That project does get a number for where things stand (165 open of 5,307). The cost is a 5,991-line ledger, more than 10,000 support files and hundreds of documentation-only commits ("docs: record …", "docs: reconcile …" on 2026-08-03/04 in the log of that file).
  - bxmty/dotca reached a lighter answer: a PRD with a top-line Status, a "Decisions (settled)" section and an "Outstanding manual steps" checklist (tasks/prd-paid-checkout-and-email-redundancy.md@ea7b059 lines 3, 10, 80).
- Reading: the method supports the hypothesis's first and third steps per feature. Adopters show that without the middle step (investigate fit) and without someone who owns reconciliation, the checklists decay within weeks. Where the middle step was added, it was added by the adopter and grew heavy.

## Costs, limits, and where it does not apply

- Files: two new markdown files per feature in `/tasks/`, with no index and no retirement rule. adopters invent `archive/` (dotca), per-feature folders (FHFHockey `tasks/TASKS/<initiative>/`; proposed upstream in #66), or delete the files (eslint-plugin `c472943`, TrainingMonkey `cc283ab`).
- Ceremony per change: clarifying questions, then the PRD, then parent tasks, then "Go", then sub-tasks. This is heavy for small fixes. FHFHockey's AGENTS.md now forbids "a planning artifact for routine fixes" (line 124). A contributor's debug template for bugs (#65) was never merged. The method has no path for bugs.
- Context load: the prompts are small (81 plus 70 lines). The cost is in the generated lists. FHFHockey's lists reach 940, 1,967 and 5,991 lines, and its agents' instructions say to consult `tasks/` only when named.
- Drift risk: high. The only status signal is checkboxes edited by the implementing agent. Nothing ties a box to a commit or test, and nothing detects when code ships outside the list (parallel worktrees, later sessions, other tools).
- Lock-in: none. It is plain markdown, which is also why adopters reshape it freely.
- Internal inconsistency of the method itself (P8 within the method):
  - README step 2 still refers to `MyFeature-PRD.md` (README@efbffaa lines 41, 47), while create-prd writes `prd-[feature-name].md`.
  - The README still promises review and approval at each step (lines 13, 95) after the approval step and file were removed.
  - generate-tasks still tells every project to "Use `npx jest`" (line 41; issue #57).
- Suits: a single developer and a single agent building one well-bounded feature in one or a few sessions, especially beginners. The author says so himself (#7, #9, and a contributor (carwei) agreeing in #47: "This repo is for entry level coders making small AI projects, not enterprise settings").
- Does not apply to:
  - team or multi-agent work (#9 is declined, with no dependency or ownership model; #16's dependencies were not adopted)
  - long-running products that need a project-level view
  - bug and maintenance flow
  - anything where "done" needs evidence beyond a ticked box

## Claims versus evidence

- Author says: "Clear Progress Tracking: … easy to see how much has been done and what's next" (README@efbffaa line 98). Partly backed. It holds within a single burst (playa-plan, knowledge-mcp, tradehabit fully ticked). It is contradicted over time (flowstate `c615e1c`; codebase-RAG 0/30; dotca archives with open boxes).
- Author says: "Step-by-Step Verification: Allows you to review and approve AI-generated code at each small step" (line 95). Not backed by the method's own current files: the per-step approval was removed on 2025-10-29 (`692b95b`, `8049340`). No adopter checked shows a review record per sub-task.
- Author says: "this method has proven to be a very reliable way to build out larger features with AI assistance" (line 79). Not measurable from repositories. Adopters do complete individual features with fully ticked lists, but most stop using the method after one to a few features.
- Author says: the process file is "no longer needed given the intelligence of current SOTA models" (https://github.com/snarktank/ai-dev-tasks/issues/60). Partly consistent with adopters: playa-plan deleted its copy, FHFHockey deleted its copy and restored it two months later (`0f2658b4`, `d75f8f91`), and FHFHockey removed the stop-and-ask defaults. But the tick-as-you-go instruction it carried was moved into the task template, and adopters show the ticks are still not reliably made.
- Author says: "the detailed tasks that get created tend to cause the AI to think through the architecture and technical design" (https://github.com/snarktank/ai-dev-tasks/issues/4). Not backed or refuted by repository evidence. Adopters that needed decisions to persist added them to PRDs themselves (dotca "Decisions (settled)"; eslint-plugin "Assumptions").

## Notable excerpts

- "Stop wrestling with monolithic AI requests and start guiding your AI collaborator step-by-step!" (README.md@efbffaa line 5)
- "Limit questions to 3-5 critical gaps in understanding." (create-prd.md@efbffaa line 10)
- "**IMPORTANT:** As you complete each task, you must check it off in this markdown file by changing `- [ ]` to `- [x]`." (generate-tasks.md@efbffaa line 45)
- "Do **NOT** start the next sub‑task until you ask the user for permission and they say "yes" or "y"" (process-task-list.md@692b95b^ line 6, removed 2025-10-29)
- "Since step 3 was removed and agents no longer need hand-holding, this file is no longer necessary in the workflow." (`692b95b` commit message, 2025-10-29)
- "Yes - it's no longer needed given the intelligence of current SOTA models." (author, https://github.com/snarktank/ai-dev-tasks/issues/60)
- "I want to keep this workflow as simple as possible … adding a TDD edges us into intermediate territory." (author, https://github.com/snarktank/ai-dev-tasks/pull/5)
- "If folks are using task management in a team environment, I'd suggest they use a more powerful and complex tool like Task Master." (author, https://github.com/snarktank/ai-dev-tasks/issues/9)
- "I use the same chat for the entire task list. If I think the context is getting muddy or too full, then I'll usually reset the context and re-tag the PRD and the task list" (author, https://github.com/snarktank/ai-dev-tasks/issues/30)
- "the generated tasks list often ends up only showing a visible, testable result at the very end … for bigger ones it often fails completely." (user report, https://github.com/snarktank/ai-dev-tasks/issues/11)
- "This was the change that regressed it" (contributor on `efbffaa` dropping codebase assessment, https://github.com/snarktank/ai-dev-tasks/pull/34)
- "an agent reading the checklist would conclude nothing was built" (treycausey/flowstate `c615e1c`, 2026-08-11)
- "`tasks/tasks-prd-aquarium-water-tracker.md` is a stale, unmaintained checklist from before the September 2025 ship — do not use its checkbox state to judge what's built." (treycausey/flowstate AGENTS.md after `c615e1c`)
- "Prefer the smallest task structure that still preserves clarity, sequencing, and reviewability." (FHFHockey-dev/fhfhockey.com tasks/TASKS/rules/generate-tasks.mdc@40e8ce1d)
- "Do **not** create one markdown file per parent task, sub-task, milestone, or bug fix." (FHFHockey-dev/fhfhockey.com process-task-list.mdc@0f2658b4^, a rule the repository then outgrew 20-fold)
- "Move completed/superseded planning docs into tasks/archive now that the paid-checkout PRD owns the Resend work." (bxmty/dotca `b122b14`)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| Ask 3-5 numbered A/B/C/D clarifying questions before writing a PRD | P7 | yes (kept and even extended to task generation) | create-prd.md@efbffaa l.10-29; pertrai1/eslint-plugin-llm-core docs/generate-tasks.md@16e02e1 |
| Per-feature PRD with fixed sections (Goals, Non-Goals, Success Metrics, Open Questions) in `/tasks/` | P7, P3 | yes (filenames and sections persist; PRDs grow status and decisions sections) | create-prd.md@efbffaa l.57-65; bxmty/dotca tasks/prd-paid-checkout-and-email-redundancy.md@ea7b059 |
| Two-phase task generation with a human "Go" gate | P9, P10 | partly (FHFHockey made it single-pass by default; eslint-plugin kept a confirm step) | generate-tasks.md@efbffaa l.17-18; FHFHockey tasks/TASKS/rules/generate-tasks.mdc@40e8ce1d l.22-24 |
| Checkbox task list ticked by the agent after each sub-task | P1 | partly (accurate in single bursts; stale over months: flowstate 0/77, codebase-RAG 0/30; FHFHockey keeps it only with a reconciliation ledger) | generate-tasks.md@efbffaa l.43-50; treycausey/flowstate c615e1c |
| "Relevant Files" list per task list | P5 | unknown (present in generated lists; no evidence it is maintained) | generate-tasks.md@efbffaa l.20, 29-36 |
| One sub-task at a time with user approval (removed upstream 2025-10-29) | P10, P9 | no (removed by the author; playa-plan deleted the process file; FHFHockey deleted it and then restored it) | process-task-list.md@692b95b^; FHFHockey 0f2658b4, d75f8f91; ChrisRomp/playa-plan e3b2118 |
| Run tests and commit per completed parent task (removed upstream 2025-10-29) | P2, P10 | unknown (not verifiable from file history) | process-task-list.md@692b95b^ l.10-22 |
| "Add newly discovered tasks" to the list (removed upstream) | P3 | partly (FHFHockey adds dated rows and superseding notes; others no) | process-task-list.md@692b95b^ l.30, 44 |
| Task 0.0 "Create feature branch" | P9 | unknown (added 2025-11-05; 213 search hits) | generate-tasks.md@efbffaa l.17, 54-55 |
| Junior-developer reader assumption | P10 | yes (kept in customised copies) | create-prd.md@efbffaa l.69; pertrai1 docs/generate-tasks.md@16e02e1 l.5 |

## Open questions and thin evidence

- Only 2 of 11 adopters used it for more than a year. The long-use picture rests mostly on FHFHockey-dev/fhfhockey.com, which is an outlier: thousands of agent commits per month and heavy custom process, much of it beyond this method.
- I did not inspect the 30 files matched by `"stale" "checklist" path:tasks filename:tasks-prd`. They may contain more flowstate-style demotions.
- Whether checked boxes are true (box versus code) was verified only by spot checks: codebase-RAG's 0/30 against merged commits, and flowstate's own admission. I did not audit FHFHockey's 10,268 checked boxes.
- The 1,695 forks were not sampled. Forks may hold the method's real variants (TDD, dependencies, Linear sync) that upstream refused.
- No evidence was found on how many adopters adopted the post-2025-11-05 version (without the process file). The counts of 74 to 277 for text unique to it are file counts and may include rule copies only.
- The code-search counts are estimates from legacy search, and `tasks-prd` and `prd-` filenames are shared with snarktank/ralph and other PRD workflows, so they overstate this method alone.
- The author's reason for dropping the codebase-assessment step on 2025-11-05 is not recorded. The commit message says only "Revise task generation rules".
