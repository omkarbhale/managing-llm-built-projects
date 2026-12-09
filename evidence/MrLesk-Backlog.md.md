# MrLesk/Backlog.md

A Markdown-in-git task manager (CLI, terminal board, local web UI) for humans and AI agents, built by its maintainer through its own `backlog/` task ledger, with almost every unit of work recorded as a task file before, during and after an agent does it.

## Studied

- URL: https://github.com/MrLesk/Backlog.md
- HEAD studied: `b52fc8b4` (2026-12-09 09:04 +0100, "BACK-905 - Replace Web UI Markdown editor with CodeMirror 6 toolbar, smart paste, and right-panel record stack").
- Clone: full clone (API size 121,854 KB), reused from `/tmp/claude-1000/s/562493055157/scratchpad/repos/MrLesk-Backlog.md`. Date of study: 2026-12-09.
- Sources: git history (1,580 commits); every file under `backlog/` (900 task files parsed into a table of folder, ID, created month, first assignee, line count and status by a helper script `tools-MrLesk-Backlog.md/taskmeta.sh`); all agent instruction files and their histories; GitHub API: bulk listing of all 1,314 issues and pull requests (429 issues, 885 PRs) via `gh api repos/MrLesk/Backlog.md/issues?state=all --paginate`; 212 releases; recent Actions runs; the label list.
- Read in full: issues #1064, #556, #684; PRs #669 (with its comment thread), #345, #349, #377, #555, #974, #1094 (body, 39 inline review comments, commit list), #1285. Review and comment metadata (who reviewed, how many inline comments) for a time-spread sample of 24 PRs: #26, #64, #147, #209, #300, #355, #414, #470, #535, #564, #626, #686, #740, #798, #899, #974, #1023, #1094, #1150, #1189, #1240, #1285, #1309, #1316. GitHub search for agent-attributed comments ("Alex's agent", "tracked in Backlog", "Owner decision").
- Note: `gh-axi api` shortened long output by cutting out the middle, so the bulk listing used plain `gh api` GET calls (read-only).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 1,734 tracked files; 189,036 lines of `*.ts`/`*.tsx` (98,368 non-test lines in `src/`, 89,429 test lines in 320 test files); 940 files under `backlog/` | `git ls-files \| wc -l`; `git ls-files -z -- '*.ts' '*.tsx' \| xargs -0 cat \| wc -l`; `git ls-files -- 'backlog/*'` |
| Long-lived | First commit 2025-06-02 (`c5c37af2` "TASK-0 - Bootstrap Backlog.md Project Definition with Initial Tasks"); latest 2026-12-09; active in all 19 months (216 commits 2025-06 down to 11 in 2026-06, peaks 184 in 2026-07 and 251 in 2026-08) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 1,580 on `main`; 80 merge commits; 638 subjects end in `(#NNN)` (squash-merged PRs) | `git rev-list --count HEAD`; `git log --merges` |
| One person or tiny team | Maintainer identities (handle MrLesk, four email identities) = 1,480 of 1,580 (93.7%). Of these, 128 are automation under the maintainer's noreply identity (124 "docs: update README with latest board status" release commits, 4 version syncs). github-actions[bot] 10. 65 outside contributors with 1 to 5 commits each. 637 of 717 merged PRs were opened by MrLesk | `git shortlog -sne HEAD`; author/subject grouping; PR listing |
| Mostly model-written | Author says (README.md line 48 at HEAD, added in `d0f3cffc` 2026-07-04): "nearly all of Backlog.md's own code is written by AI agents working through Backlog.md itself." Backing: (a) task assignees: of 684 assignee entries across 900 task files, agent names dominate: @codex 346 (+8 @Codex, +~30 `@codex-<n>`/`@codex-<topic>` worker names), @claude/@Claude 172, @alex-agent 40, @antigravity 18, @gpt-5.5-xhigh 4, @grok 3, @Cursor 3, @gemini 2, plus worker names such as `@test-hygiene-slice-a`, `@triage-pr798-codex`; human handles (@MrLesk 2, @mjgs 3, a few contributors) are a handful; 200 tasks have empty assignee; (b) PR labels `codex` (127 PRs, 109 of them in June 2025), `cc` (5), `amp` (5), `aardvark` (1); (c) review replies on PRs signed "Alex's agent:" (18 of 39 inline comments on #1094); (d) trailers: only 23 commits carry an AI `Co-authored-by` (Claude models; 24 trailer lines, one commit names two), 8 carry "Generated with Claude Code". Absence of trailers does not show human authorship here: the maintainer squash-merges agent PRs under his own identity | awk over task front matter; `gh api .../pulls/1094/comments`; `git log --format=%B \| grep -i '^co-authored-by:'` |

Verdict: qualifies on all four criteria: large, 18 months old, one maintainer, and model-written. The model-written claim rests on the README statement plus agent assignees in the task ledger and agent-signed review replies, not on commit trailers.

Scout numbers checked: 1,580 commits, 121,854 KB and 212 releases (v0.1.0 2025-06-13 to v1.57.4 2026-11-22) all match. "MrLesk 1,480" matches but includes 128 automated commits. The scout counted 23 Claude co-author trailers; a recount finds 23 commits (24 trailer lines). "585 completed" matches, but HEAD also holds 224 task files in `archive/tasks` and 91 in `tasks`. "backlog/decisions has only 2 commits (July 2025)" matches.

## What the project is

- Purpose (README.md at `b52fc8b4`, lines 7, 25-49): "AI agents write the code. You review the tasks: before, during, and after." Each task is a Markdown file with front matter, description, acceptance criteria (AC), Definition of Done (DoD), plan, notes and final summary. The pitch names three review checkpoints: review the spec, review the plan, review the code ("one task = one context window = one PR").
- Shape: one Bun/TypeScript binary with a canonical CLI (`src/cli.ts`, `src/commands/`), a shared core (`src/core/`), Markdown storage (`src/file-system/`, `src/markdown/`), a terminal UI (`src/ui/`), a local web server and React UI (`src/server/`, `src/web/`), and shipped agent and human instruction text (`src/guidelines/`). There was an MCP server (`src/mcp/`) from 2025-10-13 (`049a9afc`, TASK-287) until 2026-12-08 (`38e220d1`, BACK-895 inside the "Backlog 2.0" commit).
- Architecture is described twice: in prose in `MANIFESTO.md` ("Surface Hierarchy": CLI canonical, then CLI instructions, then TUI and browser) and as a generated C4-style map in `groma/` (33 component files, 6 groups, 1 flow, built by the maintainer's separate Groma tool). The map is published to GitHub Pages by `.github/workflows/architecture.yml`.
- Releases: GitHub Releases drive `.github/workflows/release.yml` (686 lines); 212 releases in 18 months.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Task ledger (active) | `backlog/tasks/` | One file per open or recently finished task | 91 task files (53 To Do, 4 In Progress, 34 Done) | 2025-06-02 as `.backlog/tasks` (`c5c37af2`); moved to `backlog/` 2025-07-04 (`d79a1443`) | 2026-12-09 | Agents via the `backlog` CLI; maintainer edits ("chore(backlog): ...") | Yes |
| Completed tasks (retired) | `backlog/completed/` | Finished tasks moved off the board by `backlog cleanup` (TASK-174, `fd1a8eed` 2025-07-12) | 585 files, all Done | 2025-07-12 | 2026-10-19 (`0367215d`) | CLI cleanup | No. The product stopped reading this folder on 2026-12-08 (see P8) |
| Archive | `backlog/archive/tasks/`, `archive/drafts`, `archive/milestones` | Since BACK-719 (2026-10-16) the single way off the board; keeps IDs | 224 task files: 170 Done, 44 To Do, 1 "To do", 3 In Progress, 6 Won't Do | 2025-06-02 | 2026-12-08 ("Archive old tasks", `f558af6c`, 169 renames) | CLI | Yes |
| Drafts | `backlog/drafts/` | Ideas not ready to be tasks | 15 drafts, all created 2025-06-04 to 2025-06-10; untouched since a prefix sweep on 2026-01-15 | 2025-06-02 | 2026-01-15 | Maintainer, early | Dormant |
| Milestones | `backlog/milestones/` | Groups of tasks | m-6, m-7, m-8 (m-0 to m-5 deleted in the 2025-07-04 folder move); 34 task files carry `milestone:` | 2025-06-02 | 2026-07-13 (`31744007`) | Agents | Little use |
| Decisions | `backlog/decisions/` | ADR-style records | 1 decision (`decision-1`, Tailwind v4, 2025-06-22, still `status: proposed`) | 2025-06-02 | 2025-07-12 | Agent or maintainer | No |
| Docs | `backlog/docs/` | Project docs | 3 docs (testing style guide, editor setup, browser as a service) | 2025-07-04 | 2026-11-16 | Agents in task PRs | Yes (doc-001 updated by BACK-535) |
| Config and project DoD | `backlog/config.yml` | Statuses, `task_prefix: "back"`, project-wide `definition_of_done` checklist copied into every new task | 17 lines | 2025-07-04 | 2026-10-15 (`cc052ebf`) | Maintainer and agents | Yes |
| Root agent instructions | `AGENTS.md` (`CLAUDE.md` is a symlink to it since 2026-03-15, `7f4cbde7`) | Working agreement, scope rules, design rules, tests, review and completion, git workflow, PR descriptions, releases, plus injected Backlog and Groma blocks | 217 lines / 15,370 bytes | 2025-06-02 | 2026-12-08 (`b2dbe163`) | Maintainer (direct commits) and agents (in task PRs) | Yes |
| Constitution | `MANIFESTO.md` | Who it serves, core loop, source of truth, surface hierarchy, principles, boundaries, risks, guiding questions | 127 lines | 2026-07-12 (`4c1bfedc`) | 2026-12-08 (`38e220d1`, two MCP lines removed) | Maintainer | Yes (2 commits) |
| Shipped agent guides | `src/guidelines/cli-agent-nudge.md` + `src/guidelines/cli-instructions/*.md` (7 guides) + `human-instructions/*.md` (2) | Text the product injects into users' AGENTS.md and prints from `backlog agent-instructions <step>` | 3 + 186 + 66 lines | nudge and guides 2026-06-15 (`5a6d8617`, BACK-507) | 2026-12-08 | Agents in task PRs | Yes |
| Legacy shipped guide | `src/guidelines/agent-guidelines.md` | The single big agent guide copied into users' projects | 184 lines (2025-07) to 873 lines (2026-12-07); deleted | 2025-07-03 | deleted 2026-12-08 | Agents | Removed |
| Copilot instructions | `.github/copilot-instructions.md` | Commands, structure, git workflow | 51 lines | 2025-07-05 | 2026-10-15 | Maintainer | Stale: points at the deleted `agent-guidelines.md` and the old `TASK-123` prefix |
| Claude subagent | `.claude/agents/project-manager-backlog.md` | Task-creation and breakdown subagent | 195 lines | 2025-07-25 (`45c0ca8b`) | 2026-10-16 | Agents | Left behind: BACK-896 removed the product template that installed it |
| Skills | `.claude/skills` (symlink to `.codex/skills`) | Codex and Claude skills | Dangling symlink at HEAD; `.codex/` holds only `.gitignore` | 2026-01-15 (`850dd937`) | skills deleted 2026-07-12 and 2026-09-24 | Maintainer | Abandoned |
| Architecture map | `groma/` + `.github/workflows/architecture.yml` + `groma-pr-request.yml` | C4-style component map; per-PR "Groma architecture comparison" comment from github-actions | 50 files (49 Markdown); workflows 247 + 15 lines | 2026-10-07 (`6b3f5258`, `89b5e26c`) | 2026-12-08 | Groma tool plus agents curating | Partly: still lists deleted MCP files (P8) |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Maintainer-approval link, Backlog task link, task checklist | 26 lines | 2025-06-09 (`98e01129`, TASK-29) | 2026-11-22 (`7be17167`, BACK-826) | Maintainer and agents | Yes; its task-guidelines link is broken |
| Issue templates | `.github/ISSUE_TEMPLATE/{bug_report,feature_request}.md` | Bug and feature intake; apply `bug` and `enhancement` labels | small | 2025-06-09 | — | — | Yes |
| CI | `.github/workflows/ci.yml` (256 lines) | Types, Biome, tests on 3 OSes, interactive TUI regression tests (source and compiled binary), compile and smoke on 6 targets, Nix package | — | 2025-06-09 | 2026-11-19 | Agents in task PRs | Yes; failing on `main` since `38e220d1` |
| Pre-commit hook | `.husky/pre-commit` | `bun lint-staged` (Biome rewrite) | 5 lines | 2025-06-07 | 2025-11-24 | — | Yes |
| Review bots | `chatgpt-codex-connector[bot]` (Codex review and security review); `greptile-apps[bot]` once (#470, Jan 2026) | Automated review on every PR | — | first seen on #414 (2025-10-22) in the sample | through 2026-12 | Bot | Yes |
| Claude Code Action | `.github/workflows/claude.yml` | `@claude` in comments, maintainer only | 57 lines | 2025-07-13 (`e833930c`) | deleted 2025-11-24 inside contributor PR #433 (`bf077dc7`) | — | Removed |
| README board | README `<!-- BOARD_START -->` section, release job `update-readme` | Kanban board exported into README on every release | 124 auto commits | 2025-07-13 (`f09b0d17`, TASK-177) | removed 2026-02-16 (`0dde9e83`, BACK-383) | Release workflow | Removed |
| Exported board file | `backlog.md` (repo root) | One-off board snapshot | — | 2025-07-12 (`4454943c`) | deleted 2025-12-28 (`aa3f3fd2`) | CLI | Removed |
| Other root docs | `README.md`, `CLI-INSTRUCTIONS.md` (511 lines, since 2026-02-16), `ADVANCED-CONFIG.md` (75), `DEVELOPMENT.md` (308), `CONTRIBUTING.md` (19), `SECURITY.md` | User and contributor docs | — | various | 2026-12-08 / 2026-11-19 | Agents in task PRs | `DEVELOPMENT.md` stale on MCP |
| Labels | GitHub labels: 9 defaults + `codex`, `cc`, `amp`, `aardvark` | Defaults sort issues; the four extras mark which agent produced a PR (inferred) | 13 labels | — | — | Maintainer | Agent labels used mostly in 2025 |

## How work flows

Intake. GitHub issues are treated as "reports, proposals, or evidence, not implementation specs" (`AGENTS.md` line 165). The maintainer (often his agent, signing "Alex's Agent:") decides a direction in the issue, records it in a Backlog task, and closes the issue: "Closing this GitHub issue as tracked in Backlog." (https://github.com/MrLesk/Backlog.md/issues/556, 2026-04-25). Triage runs in batches: commit `f6657a16` (2026-10-11) "Add tasks for the issues triaged on 2026-10-11" added 11 task files. 216 task files link a GitHub issue URL.

Sizing. The shipped task-creation guide (`src/guidelines/cli-instructions/task-creation.md` at `b52fc8b4`) says: "Keep each task small enough for one focused, reviewable pull request". It distinguishes single tasks, subtasks (`-p`, a shared goal inside one subsystem) and dependencies (ordered work across components), requires the description to carry "why", and forbids "premature plans" at creation time. The manifesto's principle 9 is "Small reviewable units." Parent tasks with numbered subtasks are common: 151 files carry `parent_task_id`. Example: BACK-535 had subtasks .1 to .14.

Handing out. Agents claim tasks by setting status and assignee (`-a @your-name`). Parallel workers got per-task names such as `@codex-719`, `@codex-1127` and `@test-hygiene-slice-a`. From 2026-02-21 to 2026-09-24 a Codex skill `backlog-technical-project-manager` (181 lines) ran a "TPM" agent: one sub-agent per task in a dedicated clone (`../Backlog.md-copies/backlog-<taskId>`), a plan-approval gate, a finalization gate, and "one task should produce exactly one PR". It was deleted as "remove legacy skill" (`fd20f714`). Task IDs come from a CLI allocator with a lock ("Use the CLI allocator and lock for task IDs; do not manually pick or reserve IDs", `AGENTS.md` line 171). That rule exists because the ledger itself collected ten duplicate-ID groups that had to be repaired (`0367215d`, 2026-10-19).

Doing. A task file accumulates, in order: Description, AC, DoD (copied from `config.yml`), Implementation Plan (written when the work starts), Implementation Notes, `modified_files`, Final Summary. Mutations must go through the CLI ("Change Backlog records exclusively through the `backlog` CLI", `AGENTS.md` line 210).

Review. Every PR gets an automated Codex review. The agent answers each finding inline, signed "Alex's agent:", with "Fixed in <sha>" or "Not changed" plus a reason. Since October 2026 a github-actions bot also posts a Groma architecture comparison (components added, modified, removed). `AGENTS.md` lines 132-161 tell the agent to perform its own specification and quality reviews, run an external `codehygiene` skill, and for substantial changes obtain "one cold simplicity review" (a reviewer with no conversation history) and then "one separate complexity review". A review finding blocks only if it hits an accepted requirement, a DoD item, the manifesto, a documented contract or a reproduced failure.

Merge. Squash merges titled `BACK-123 - Title` (654 of 717 merged PRs, 91%, carry a task ID in the title; 82% in 2025, 98% in 2026). The `main` branch is not protected (`gh api repos/MrLesk/Backlog.md/branches/main` returns `protected: false`). Documentation-only and AGENTS.md-only changes go straight to `main` by rule (`AGENTS.md` lines 177-179, added 2026-11-22 in `696ad8e8`).

Unit of work 1, BACK-719 (single archive flow):
1. Intent: issue https://github.com/MrLesk/Backlog.md/issues/1064 (2026-10-06) reported that `task complete` was one-way and that "Backlog.md's own guidance steers agents into it".
2. Decision: the maintainer commented on the issue (2026-10-11): "the easiest solution is a breaking change. Remove the complete api in favor of archive and introduce a new deletion api."
3. Tasks: `f6657a16` (2026-10-11) created BACK-719 among 11 triaged tasks; `380b8f83` added BACK-730/731 (delete, restore). The task description restates the owner decision and adds a "Settled for this task:" paragraph. Five ACs.
4. Agent work: assignee `@codex-719`. PR https://github.com/MrLesk/Backlog.md/pull/1094 (+3,822/-2,373 lines, 115 files) is the first of four stacked PRs (BACK-719, 730, 731, 720) and is based on #1099 (BACK-732). The PR lists 27 commits over 2026-10-11 to 2026-10-15; one is "BACK-719 - Record approved PR repair plan" (`c631d7d6`).
5. Review: 8 Codex review rounds and 39 inline comments: 21 from the bot, 18 replies signed "Alex's agent". Out-of-scope findings were pushed to a "Follow-ups" list in the PR description. The Groma bot reported 21 components modified.
6. Merge and follow-up: squash `bea1d1f8` (2026-10-16). The task file ended at 312 lines (38 KB) with a 40-line plan, 82 lines of notes and a final summary. It was archived later, and the stack's sibling PRs merged the same day (`1f27426b`, `987e8213`, `aedba82b`).

Unit of work 2, BACK-664 (an instruction-cost fix, small):
1. Intent: maintainer observation that the shipped nudge made agents re-read the overview "for every user request".
2. Task created 2026-08-30 (assignee `@claude`) with three ACs and a one-line plan.
3. PR https://github.com/MrLesk/Backlog.md/pull/974 changed four files (+49), including this repository's own `AGENTS.md` copy of the nudge. Codex reviewed it; it merged as `dedeaa06` (2026-08-30).
4. The final summary records the checks run: "Verified with bunx tsc --noEmit, bun run check ., and src/test/cli-init-create.test.ts (44 pass)".

A counter-example at HEAD, Backlog 2.0 (2026-12-07 to 2026-12-09): BACK-884 to BACK-905 (assignee `@antigravity` on most) went to `main` as seven direct commits. `38e220d1` alone touches 417 files (+28,368/-25,774) and squashes "BACK-884 through BACK-897 and BACK-757". BACK-884 was created 00:10 and marked Done 01:00 on 2026-12-07, with DoD boxes checked. CI on `main` has failed on all seven of these commits (lint-and-unit-test on all three OSes; the "Check types" step reports "Cannot find module 'mdast' or its corresponding type declarations"), per `gh api repos/MrLesk/Backlog.md/actions/runs?head_sha=...`.

## Findings by problem

### P1 Cannot tell what is done
- What they do: status lives in the task files (`status:`, checked AC and DoD boxes, final summary), and the product renders it as a board (TUI, web), `backlog overview` and statistics, and `task list --ready`. The README pitch: "Afterwards, the completed tasks remain in Git as a permanent record".
- Evidence: 900 task files, each with the same front matter (one `status:` key each). Adoption of the status-bearing sections by task creation month (my count): Final Summary 0/137 in 2025-06, 19/45 in 2026-01, 55/58 in 2026-11; DoD 0% before 2026-01, 100% from 2026-02. Final Summary was added by BACK-367 (`180ed547`, 2026-01-19); DoD defaults by BACK-354 (`bae504f9`, 2026-01-18).
- Tried and dropped: a board snapshot written into README.md on every release (TASK-177, `f09b0d17`, 2025-07-13). It produced 124 "docs: update README with latest board status" commits until BACK-383 removed the release job (`0dde9e83`, 2026-02-16) during a README restructure; no reason is stated for dropping the board. A root-level `backlog.md` export (`4454943c`, 2025-07-12) was never regenerated and was deleted 2025-12-28 (`aa3f3fd2`).
- Cost: 427 of 1,580 commits (27%) touch only `backlog/` files, by my count of commits whose every changed path is under `backlog/` or `.backlog/`. Examples: "Mark Done after merge" commits (11 between 2026-08-30 and 2026-09-03), "Archive old tasks" (169 renames), "mark tasks as completed" (130 renames).
- Where it breaks: "Done" in a task file means the agent checked its own boxes. At HEAD, 34 task files in `backlog/tasks` are Done, including the 2.0 tasks whose DoD says "bun run check:types passes", while CI's type check fails on `main`. The status view cannot be trusted further than the agent's own verification.
- Problem visible: yes. The board shows the 585 tasks in `backlog/completed/` no longer (see P8).

### P2 A fix keeps coming back
- What they do: when a fix recurs, the next task demands a reproduction on release-like artefacts and a CI oracle. AGENTS.md: "For a bug fix, show the regression test failing before the fix and passing after it when practical" (line 125). CI runs `scripts/run-tui-interactive-tests.sh` against the source and against the compiled binary.
- Evidence: the TUI editor handoff broke repeatedly. TASK-202 (`1da2857b`, 2025-07-23) "Fix editor integration regression with Helix"; Task-318 (`bf077dc7`, 2025-11-24) stdio inheritance; BACK-389 (`6e987568`, 2026-02-21) "Fix TUI editor handoff regression for issue #457 with deterministic interactive tests"; BACK-396 (`14747297`, 2026-02-22) "Permanently fix shipped TUI editor handoff regression". BACK-396's ACs require "Regression is reproduced against a release-equivalent compiled path (not only source tests)" and "Root cause is documented with primary-source evidence".
- Duplicate task IDs recur as a theme: TASK-186 (2025), BACK-516 (`82938ac1`, 2026-07-09, detect and warn), BACK-539, BACK-772 (`0367215d`, repair of ten duplicate groups in the project's own ledger), BACK-790, BACK-800, BACK-903.
- A revert: `d8d6609a` (2026-05-03) reverts "BACK-463 - Fix BACK-441 web filter UI regressions" on the same day.
- Lessons memory tried and dropped: the TPM skill kept a section "Common Agent Mistakes (Keep Updated)" with 7 entries. Entry 5: "Introducing undeclared transitive dependencies", with the symptom "local tests pass, but CI/compile fails with \"Cannot find module ...\"". The skill was deleted 2026-09-24 (`fd20f714`). Inferred: the CI failure on `main` since 2026-12-08 ("Cannot find module 'mdast'") is that same recorded mistake recurring after its reminder was removed.
- Problem visible: yes, as above.

### P3 Deferred things vanish
- What they do: a deferred item becomes a task file, not a note. The shipped finalization guide: "Do not create or start follow-up tasks without user approval". In practice, approved follow-ups become their own commits: "Add follow-up task BACK-631 ...", "Add follow-up tasks BACK-627 and BACK-628 from the BACK-624 verification round" (2026-08-10, 6 such commits that day). 144 task files mention follow-ups. Issues are closed once a task exists ("Closing this GitHub issue as tracked in Backlog", #556). Review findings judged out of scope are listed under "Follow-ups" in the PR description (#1094 inline reply).
- Evidence that deferrals survive: BACK-601 collects deferrals from four review rounds of PR #873 with exact detail ("Round-4 deferrals from PR #873 ...").
- Where it breaks:
  - (a) Stale deferrals stay open. BACK-601 says "re-scope or close this once BACK-672 lands". BACK-672 landed 2026-09-01 (`f1c14f6a`), yet BACK-601 is still To Do at HEAD.
  - (b) BACK-438 "Add automatic core-level task drift detection" (from issue #556, To Do since 2026-04-25) requires Web, MCP and CLI consumers; MCP was removed 2026-12-08, so the task's premise is partly void and nobody has updated it.
  - (c) 44 To Do tasks were archived without being done, mostly in sweeps on 2026-01-15 (a prefix migration) and 2026-12-08 (MCP-related items BACK-594, BACK-625, BACK-632). Archiving is the drop mechanism, and the reasons are not recorded in the files I sampled.
  - (d) 15 drafts from June 2025 (for example "Create CHANGELOG", GUI items for a GUI that became the web UI) sit untouched.
  - (e) Closing GitHub issues on conversion hides the backlog from the issue tracker. 97 issues are open, 77 of them opened since 2026-09.
- Problem visible: partly. Items do not vanish, but they go stale in place.

### P4 The instructions keep growing
- What they do: alternating growth and cuts, and, from June 2026, progressive disclosure. The root file holds only a short injected block, and step guides are fetched on demand (`backlog agent-instructions task-creation`, and so on).
- Evidence, root file: AGENTS.md grew 25 lines (2025-06-02) → 154 (2025-06-21) → cut to 40 (`1f4277d5` "Optimize agent guidelines", 2025-07-03: "more concise and more likely to be followed by AI Agents") → 139 (2026-10-21) → 214 (`3ccf8f87` 2026-10-28 "docs: refresh repository agent guidance") → 233 → 217 at HEAD.
- Evidence, shipped guide: `src/guidelines/agent-guidelines.md` grew 184 lines (2025-07) → 461 (2025-09) → 635 (2026-04) → 867 (2026-11-09) → 873 (2026-12-07), and was deleted in Backlog 2.0. BACK-896 calls it "1,100 lines of unused legacy agent markdown". The replacement is a 3-line nudge plus 7 step guides totalling 186 lines.
- Evidence, the nudge: a `<CRITICAL_INSTRUCTION>` block, "For every user request in this project, run `backlog instructions overview`" (AGENTS.md at 2026-07-01), became "once per conversation" (BACK-664, 2026-08-30) and then a conditional, non-shouting 3-line block (BACK-899, 2026-12-08). BACK-899 measured the cost: "up to 11 KB per command" help dumps, "a 5.5 KB default agent-instructions overview", "7.5 KB full-body echoes on task create/edit --plain".
- Vendor-file duplication cut: `.cursorrules` (357 lines in June 2025; deleted 2026-01-15, `0d6007c9` "cleanup agent instructions"), `GEMINI.md` (89 lines; deleted 2026-03-15), CLAUDE.md (233 lines; a symlink since 2026-03-15).
- Cost: instruction files were rewritten as side effects of the product's own `init`. CLAUDE.md jumped 50→156 lines on 2025-07-12 when a feature commit regenerated its injected block.
- Where it breaks: the October 2026 refresh tripled the hand-written part of AGENTS.md (scope, design, review rules). The cut came from moving product workflow out, not from shrinking the human rules.
- Problem visible: yes, strongly.

### P5 Cannot tell which part a change belongs to
- What they do: two layers. (1) Prose rules: the manifesto's surface hierarchy ("New capabilities begin in the shared product model and canonical CLI workflow"), and AGENTS.md's "find the owning domain before adding files, layers, or dependencies" and "Design for a junior developer ... identify who owns each responsibility". (2) From 2026-10-07, a generated architecture map (`groma/`) with components bound to source files, and a bot comment on each PR counting changed components. Tasks can list component IDs in `references:`; BACK-719 lists core, file-storage, task-identity, content-store and others.
- Evidence: only 14 of 900 task files reference a Groma component ID (my count against the 33 component IDs). BACK-895's description names an ownership inversion: "CLI and Web currently import MilestoneHandlers and workflow guide definitions from src/mcp, which inverts domain ownership."
- Where it breaks: the map at HEAD still lists `mcp-server` bound to `src/mcp/server.ts` and other files deleted on 2026-12-08, and the architecture workflow reported success on those commits (Actions runs for `38e220d1` through `b52fc8b4`).
- Problem visible: yes, as "surface drift" (the manifesto's risk 2). 33 task titles contain parity, across or align, for example BACK-436 "Align document management across CLI, Web UI, and MCP".

### P6 Decisions do not persist
- What they do: the product has a decisions folder and decision records, but this repository uses one decision record (`decision-1`, 2025-06-22, still `status: proposed`). Decisions persist in four other places:
  - (a) `MANIFESTO.md` (2026-07-12), declared the "constitution": "Do not edit the manifesto as a side effect of implementation. Changes to it require an explicit product decision" (AGENTS.md lines 9-11).
  - (b) "Settled for this task:" paragraphs in task descriptions. 30 task files contain "Settled for this task", "Owner decision", "maintainer decision" or "Decided".
  - (c) "Owner decision:" comments on issues, posted by the maintainer's agent (10 search hits), for example https://github.com/MrLesk/Backlog.md/issues/684: "Owner decision: `updated_date` should represent meaningful task/content edits, not ordering-only changes."
  - (d) "Decided to keep ..." replies on PR review threads (#1094).
- Where it breaks:
  - `decision-1` says to use `@tailwindcss/vite`, but the build uses `bun-plugin-tailwind` with no Vite (`package.json` lines 39 and 56), so the only decision record is stale.
  - Settled questions do get reopened. BACK-719 "reverses the rule from BACK-691". PR #669's i18n was closed in July 2026 as "outside the current project scope" (https://github.com/MrLesk/Backlog.md/pull/669, 2026-07-01), and nine-language web i18n shipped in BACK-885 in December 2026. The manifesto called MCP "a legacy, optional adapter" (removed line in `38e220d1`); MCP had been the primary integration from 2025-10 and was removed entirely on 2026-12-08.
  - Inferred: decisions reverse deliberately, but no record links the old decision to its replacement. The product added decision "supersession" in the same 2.0 commit, while this repository did not use it.
- Problem visible: yes.

### P7 The product drifts from the intent
- What they do: the manifesto states the intent and ends with "The Questions That Guide Product Changes" (six questions). Tasks cite its principles as their reason: BACK-580 ("violates the manifesto principle of failing closed on ambiguous identity"), BACK-597 ("Surface drift: the manifesto makes the CLI canonical"), BACK-645 ("layered per the manifesto"). 13 task-file mentions in total. The AGENTS.md review step compares the result "with the task's acceptance criteria, Definition of Done, manifesto, and documented behavior". Contributor PRs are judged against scope (PR #669).
- Evidence of drift: the manifesto's principle 9 ("Small reviewable units") and risk 4 ("Automation outrunning review ... Mitigation: small units and explicit review checkpoints") against the 2.0 delivery (seven direct commits, one of 417 files, CI red). The README's "one task = one context window = one PR" against BACK-884, whose five ACs cover workspaces, a UI redesign, i18n and an embedded architecture map.
- Where it breaks: no artefact audits the whole product against the manifesto. Checking is per task and per review only.
- Problem visible: yes, at HEAD.

### P8 Documents drift from the code
- What they do: AGENTS.md line 15-17 says "Read the relevant repository files before claiming how commands ... work ... Report stale instructions when they disagree with those facts." Docs are updated inside task PRs, and ACs often name the docs to update (BACK-895 AC 3: "MANIFESTO.md, AGENTS.md, and README.md reflect the removal of the MCP surface"). "Test shipped help or instruction output when it proves a supported contract; do not freeze incidental wording" (line 109). There is no doc-link or doc-drift CI check (`ci.yml` steps listed above).
- Doc claims checked against code at HEAD:
  1. `backlog/completed/` (585 task files) is no longer read. `ARCHIVED_TASK_DIRECTORIES = [..., "completed"]` was deleted from `src/constants/index.ts` in `38e220d1`; `git grep 'completed/' HEAD -- src` finds nothing outside tests; BACK-897 AC 3: "backlog/completed directory scanning ... removed". BACK-719 had promised that a leftover `completed/` folder "is read as part of the archive until `backlog doctor --fix` moves it", yet this repository never ran the move. The README says "The full task ledger lives in this repo's backlog folder". Inferred: two thirds of the dogfooded history is now invisible to the tool that wrote it.
  2. `DEVELOPMENT.md` lines 133-209 document "MCP Development Setup" (`bun run mcp`, `src/mcp/tools/`). There is no `mcp` script in `package.json` and no `src/mcp` at HEAD. BACK-895's doc AC listed MANIFESTO, AGENTS and README only.
  3. `.github/copilot-instructions.md` line 4 and `.github/PULL_REQUEST_TEMPLATE.md` line 14 link `src/guidelines/agent-guidelines.md`, deleted 2026-12-08. Copilot instructions still use `TASK-123` and `tasks/task-123-...` (the prefix became `back` on 2026-01-15).
  4. `groma/project.md` says "an optional MCP server", and `groma/.../mcp-server.md` binds to deleted files.
  5. `.claude/skills` points at a `.codex/skills` directory that no longer exists.
  6. `backlog/decisions/decision-1` describes Vite.
  7. BACK-438 and BACK-601 reference surfaces and code that changed.
- What agrees: `CLI-INSTRUCTIONS.md` and `README.md` contain no MCP mentions at HEAD; `MANIFESTO.md` was updated.
- Cost: README and doc churn inside feature PRs. Releases, not doc checks, catch drift.
- Problem visible: yes, many instances, concentrated after the 2.0 commit.

### P9 Work is badly sized or handed out
- What they do:
  - Sizing rules: the task-creation guide, the manifesto principle, and the README's "one task = one context window = one PR".
  - Splitting enforced on contributors: PR #669 (161 files, +21k) was refused ("I can't review a single PR that touches so many things at once"), split by the maintainer into a nine-PR stack (#675-#683), then closed. This led to "Docs - Clarify issue-first PR process" (`eeb77bb3`, 2026-07-01) and later the PR template's "Maintainer approval" section (`7be17167`, 2026-11-22).
  - The maintainer's own large efforts are split into many small PRs and integrated on a branch: #1272-#1288 were closed unmerged and integrated through #1285 (BACK-847, 193 files).
  - Parallel workers isolated by dedicated clones and branches (TPM skill), with task-ID locking (`scripts/smoke-parallel-task-locking.sh`).
  - Bake-off: on 2025-09-13 the same tasks (TASK-243, 244, 259, 260, 262) were opened as competing PRs labelled `cc` (#344-#348) and `amp` (#349-#353). All ten were closed; TASK-262 later merged from another branch (#377, 2025-09-27). Inferred: a comparison of agents, abandoned after one round.
- Evidence of trouble: duplicate task IDs minted on parallel branches (`0367215d` repaired 10 groups). Task files grew from an average of 46 lines (June 2025) to 95-100 (Oct-Dec 2026), with maxima of 312. Commit size per month (first-parent commits, excluding `backlog/`, lockfiles and README): median 39 lines in 2025-06, about 150-190 in 2026-07 to 2026-10, and 964 in 2026-12 (28 commits; the two middle values are 934 and 994) with a maximum of 52,337.
- Where it breaks: the maintainer's own Backlog 2.0 push breaks every sizing rule above.
- Problem visible: yes.

### P10 Cannot trust the output
- What they do:
  - Gates: pre-commit Biome; CI on 3 OSes with interactive TUI tests against the compiled binary; Codex review bot on every PR; agent self-review per AGENTS.md (specification review, quality review, codehygiene); cold and complexity reviewers for large changes; human "maintainer QA" for some (`9a9fe226` "Mark BACK-548 and BACK-665 Done after maintainer QA").
  - The finalization guide: "Code presence, grep output, and implementation intent are not verification evidence." "Check only proven items."
  - Test-suite trust work: BACK-535 (14 subtasks: "Tests labelled as CLI ... execute that real surface"). Pruning: BACK-706 (-2,076 lines), and BACK-827 (`c54cf883`, -2,954 lines) "Remove unit tests below cognitive complexity six". AGENTS.md now says to skip a unit test for a function whose `cccc` cognitive score is 5 or lower.
- Evidence of limits:
  - DoD boxes checked while CI fails on `main` (2.0 tasks).
  - Review replies are themselves agent-written ("Alex's agent: Fixed in b99d2d7a ..."), so the human does not have to read the bot findings. Whether he reads the agent's replies is not visible.
  - Branch protection is off.
- Problem visible: yes. See "What the human reads and what is trusted".

### P11 Overwhelm over time
- What they do: the product's own premise ("The bottleneck is no longer writing code. It's your attention", README line 31). Batch triage days. Closing issues into tasks. Periodic archive sweeps ("Archive old tasks", BACK-541 "Archive one-week-old completed backlog tasks"). An agent posting under the maintainer's name for public replies (AGENTS.md line 172: "say whose agent you are when attribution is needed").
- Evidence: issues opened per month rose from 5-22 (mid-2025) to 38-59 (2026-07 to 2026-11). Open issues are 97 (77 opened since 2026-09). Commit bursts: 184 in 2026-07 and 251 in 2026-08, against 11 in 2026-06. Agent mix shifts over time (by created month): @claude dominant in 2025-07, @codex from 2025-08 to 2026-07, @claude in 2026-08 (71 tasks), @codex in 2026-10 and 2026-11, @antigravity in 2026-12.
- Inferred: the maintainer switches agent vendors every few months, and each switch arrives with a new instruction layer (TPM skill, context-hunter skill, codehygiene) that is later removed.
- Problem visible: partly. The rising open-issue count and the stale deferrals point to limited attention. There is no explicit "attention budget" artefact.

### P12 Document sprawl
- What they do: nearly all new Markdown goes into the structured ledger rather than free-form docs. My count of markdown files added per month: `backlog/` 11 to 256 per month, everything else 0 to 13 in most months (45 in 2026-10, the Groma map). At HEAD there are 9 root Markdown files, 50 Groma files, 10 shipped guides, 4 `backlog/docs` and 1 decision. Audits live inside task notes (BACK-535 AC 1, "A versioned repository-level risk audit", lives in the task file) rather than as new docs.
- Where it breaks: the ledger itself sprawls. 900 task files sit across three folders with different semantics (`tasks`, `completed`, `archive/tasks`), and one of those folders was retired by the product without migration. Root docs overlap: README, CLI-INSTRUCTIONS, ADVANCED-CONFIG and DEVELOPMENT, plus agent files for four vendors in 2025.
- Problem visible: moderate.

### Other: the tool's own data model churns under its own ledger
Changes to the product changed how the repository's history is stored: `.backlog` to `backlog` (2025-07-04), `task-` to `back-` prefix (2026-01-15, every file renamed), completed to archive (2026-10-16), completed scanning removed (2026-12-08), duplicate-ID renumbering (2026-10-19). Each change rewrote or orphaned history files. This is a cost of dogfooding a storage format that is still evolving.

No evidence found for: none of P1 to P12 lacks evidence.

## Intent and status: the hypothesis

Partly present, at two levels, with no layer joining them.
- Per unit of work, fully: each task carries intent (Description, required to state "why"), a checklist of outcomes (AC), a project-wide checklist (DoD), and an end state (Final Summary). The board and `task list` show where every unit stands. The README sells this as "three review checkpoints". It worked well enough to become 98% of 2026 PR titles. Its weak point is that the agent ticks the boxes.
- Product level, prose only: `MANIFESTO.md` (2026-07-12) writes the high-level wishes, principles, boundaries and risks, and ends with six guiding questions. Agents are told to check work against it (AGENTS.md lines 3-11, 134). Individual tasks cite manifesto principles as the reason for a fix (BACK-580, BACK-597). Milestones (m-7 "Agent CLI Workflow", m-8 "TUI Task Composer") carry one-paragraph intents with task membership; only 34 task files use milestones at all.
- Missing: an investigation of each manifesto principle against the current product, turned into a standing checklist. The closest things are the "parity" and "align" tasks (33 titles) and BACK-535's audit, each a one-off. BACK-438 (automatic task-to-code drift detection) was proposed and is still To Do.
- Over time: intent moved from milestones m-0 to m-5 (2025-06, GUI plans never built as such, deleted in the 2025-07 move) to a manifesto (2026-07). The manifesto was itself edited by an implementation commit when MCP was removed (`38e220d1`), which is what its own rule warns against unless an explicit product decision exists. BACK-895 AC 3 serves as that decision.

## Instruction files in detail

| Date | AGENTS.md | CLAUDE.md | .cursorrules | GEMINI.md | copilot | PM subagent | MANIFESTO | shipped agent-guidelines.md | skills (SKILL.md lines) |
|---|---|---|---|---|---|---|---|---|---|
| 2025-06-10 | 41 | 63 | 198 | – | – | – | – | – | 0 |
| 2025-07-01 | 154 | 165 | 357 | – | – | – | – | 118 | 0 |
| 2025-07-10 | 50 | 50 | 236 | 50 | 50 | – | – | 184 | 0 |
| 2025-10-01 | 56 | 171 | 234 | 50 | 50 | 193 | – | 526 | 0 |
| 2026-01-01 | 84 | 216 | 234 | 72 | 50 | 193 | – | 529 | 0 |
| 2026-04-01 | 102 | symlink | deleted | deleted | 50 | 193 | – | 623 | 322 |
| 2026-07-15 | 119 | symlink | – | – | 50 | 193 | 129 | 786 | 181 |
| 2026-11-01 | 223 | symlink | – | – | 51 | 195 | 129 | 866 | 0 |
| 2026-12-09 | 217 | symlink | – | – | 51 | 195 | 127 | deleted | 0 (dangling link) |

Source: `git show $(git rev-list -1 --before=<date> HEAD):<file> | wc -l` for each file. AGENTS.md has 51 commits; the per-commit line series is in P4.

- Structure at HEAD (`AGENTS.md`): read MANIFESTO first; repository facts; working agreement and scope; design for a junior developer; product and public contracts; UI descriptions; commands table; tests (`cccc` cutoff); review and completion; maintainer workflow; git workflow; PR descriptions; releases; then two generated blocks (`<!-- BACKLOG.MD GUIDELINES START -->` 3 lines, `<!-- groma:start -->` 3 lines).
- Layering:
  - Layer 1: the root file, hand-written rules.
  - Layer 2: MANIFESTO, the product constitution.
  - Layer 3: shipped step guides fetched by command (`backlog agent-instructions <step>`, `groma agent-instructions`), the same text every user's agents get.
  - Layer 4: external skills referenced by URL (codehygiene, cccc). The in-repo skills were tried and dropped.
- How it is kept small: workflow content is moved into the product and fetched per step. Vendor files collapsed into a symlink. Periodic "Optimize" cuts (2025-07-03: 154→40 lines). Token costs are measured in tasks (BACK-899).
- What was moved out:
  - The Backlog workflow (into `src/guidelines/cli-instructions/`, 2026-06-15).
  - Vendor files (deleted 2026-01 and 2026-03).
  - The context-hunter skill (141 lines; replaced by the manifesto and the AGENTS.md design rules on 2026-07-12).
  - The TPM skill (181 lines; deleted 2026-09-24).
  - An LLM-wiki skill (369 lines) and AGENTS wiki rules that came with a contributor PR stack (#669 split) and never reached `main`.
- What remains duplicated or stale: `.github/copilot-instructions.md` and `.claude/agents/project-manager-backlog.md` (P8).

## What the human reads and what is trusted

- Read, by the product's design (README lines 30-43): task specs (description plus AC) before work, the agent's plan before code, and a diff small enough to read. The task-execution guide's "Review checkpoint": "If the plan contains a material product, architecture, or workflow decision ... present it and wait for explicit approval before implementation."
- Visible human acts:
  - Issue decisions (#1064 comment).
  - Refusing oversized PRs (#669).
  - "Mark ... Done after maintainer QA" (`9a9fe226`).
  - "This record-only repair was explicitly requested and approved by the maintainer" (`0367215d` body).
  - "Record approved PR repair plan" (#1094 commit `c631d7d6`).
  - Short direct edits to AGENTS.md ("Improve AGENTS.md", "Update AGENTS.md").
- Delegated or trusted: replies to bot review findings are agent-written and signed as the maintainer's agent. The first-pass review is Codex's. The agent performs its own specification and quality reviews (AGENTS.md line 134). Small fixes and doc changes "use the agent's own review unless external review is explicitly requested" (line 153). Doc-only changes go straight to `main` on the maintainer's request (line 177).
- Gates that cannot be bypassed by the agent: none in configuration. `main` is unprotected, and CI failure did not stop seven pushes on 2026-12-08/09.
- Inferred: the human reads intent and plans, and spot-checks behaviour. Code-level reading is delegated to bots and agents, and that delegation widened over time (no review bot before late 2025; agent-signed replies from 2026).

## How practices changed over time

- 2025-06-02: hand-written `.backlog/` with milestones m-0 to m-5, tasks, `config.yml` and AGENTS.md (25 lines), before the tool existed (`c5c37af2`).
- 2025-06: Codex cloud opens PRs labelled `codex` (109 PRs that month). Task anatomy is description plus AC. Implementation Plan section added (TASK-76, `7f3e85ff`, 2025-06-19). DoD rules added to AGENTS.md (TASK-4.11, `b72e5651`).
- 2025-07-03: guideline cut ("Optimize agent guidelines"). 2025-07-04: `.backlog` becomes `backlog`. 2025-07-12/13: `backlog cleanup` into `completed/`; board export; README board automation; Claude Code Action workflow.
- 2025-09-13: cc against amp bake-off PRs (all closed).
- 2025-10-13: MCP added as the agent integration; agent guidelines gain MCP blocks. Codex review bot appears (#414, 2025-10-22).
- 2025-11-24: Claude Code Action workflow deleted.
- 2026-01-15: prefix `task-` to `back-` across the ledger; `.cursorrules` deleted.
- 2026-01-18/19: project-wide DoD and Final Summary fields.
- 2026-02-16: README board automation removed.
- 2026-02-21: TPM skill added (and context-hunter, 2026-02-16/17 updates).
- 2026-03-15: CLAUDE.md becomes a symlink; GEMINI.md deleted.
- 2026-04-25: `modified_files` field (BACK-412).
- 2026-06-15: CLI-first instructions (BACK-507): short nudge plus step guides; MCP made optional.
- 2026-07-01: issue-first PR rule after #669.
- 2026-07-04: README rewritten around "review-surface" value and the dogfooding claim.
- 2026-07-12: MANIFESTO added; context-hunter skill deleted.
- 2026-07 to 2026-08: test-suite reliability audit (BACK-535) and burst of 435 commits.
- 2026-08-30: nudge from per-request to once per conversation.
- 2026-09-24: TPM skill deleted.
- 2026-10-07: Groma architecture map and PR comparison comments.
- 2026-10-16: complete replaced by archive (BACK-719).
- 2026-10-19: duplicate-ID repair of the ledger.
- 2026-10-28: AGENTS.md refresh (139 to 214 lines).
- 2026-11-22: unit-test cutoff by cognitive complexity; tests below 6 deleted (BACK-827); codehygiene review; maintainer-approval PR template; direct-push rule for doc changes.
- 2026-12-07 to 2026-12-09: Backlog 2.0 by @antigravity, pushed directly. MCP removed; `completed/` scanning removed; legacy guide deleted; nudge made conditional; `task ask/answer` questions in task bodies (BACK-850, `03e8f189`).

## Tried and abandoned

- README live board. Introduced 2025-07-13 (`f09b0d17`, TASK-177); dropped 2026-02-16 (`0dde9e83`, BACK-383, README restructure). Replaced by the web and TUI boards and `backlog overview`. No reason stated. Inferred: 124 bot commits of churn, and a README that became a landing page.
- Committed board export file `backlog.md`. 2025-07-12 to 2025-12-28 (`aa3f3fd2` "Delete backlog.md"). Never regenerated.
- Vendor-specific instruction files (`.cursorrules`, `GEMINI.md`, separate `CLAUDE.md`). 2025-06 to 2026-01/03. Replaced by a single AGENTS.md (CLAUDE.md symlink). BACK-896's stated reason: "Coding agents now read AGENTS.md natively".
- Big monolithic shipped agent guide (`agent-guidelines.md`, up to 873 lines). 2025-07 to 2026-12-08. Replaced by a short nudge plus per-step guides; reason in BACK-899 (token overhead, over-triggering).
- `<CRITICAL_INSTRUCTION>` per-request nudge. 2026-06 to 2026-08-30 (per conversation) and 2026-12-08 (conditional). Reason in BACK-664: "agents re-read static content many times per conversation".
- MCP as the agent channel. 2025-10-13 to 2026-12-08. Replaced by CLI plus agent-instructions. BACK-895: "redundant maintenance and token overhead across every feature".
- Claude Code GitHub Action (`@claude` on comments). 2025-07-13 to 2025-11-24 (deleted inside contributor PR #433). No reason stated.
- Agent bake-off (cc against amp PRs on the same tasks). 2025-09-13 only; all ten closed (#344-#353). No stated reason.
- TPM coordinator skill with a living "Common Agent Mistakes" list. 2026-02-21 to 2026-09-24 ("remove legacy skill"). No stated replacement. Inferred: superseded by the AGENTS.md review rules and the CLI guides. One of its recorded mistakes recurred on `main` in December 2026.
- context-hunter skill (complexity gate L0, L1, L2 before coding). 2026-02 to 2026-07-12. Replaced by MANIFESTO and AGENTS.md design rules in the same commit. Tasks as late as 2026-09-27 still say they read "context-hunter" (BACK-705 notes), so it may have lived on outside the repository.
- "Mark Done after merge" bookkeeping commits. 2026-08-30 to 2026-09-03 (11 commits). Replaced by finalizing on the task branch; the TPM skill had said "Do not perform standalone task-record sync commits on `main`".
- `backlog/completed/` as the done store. 2025-07-12 to 2026-10-16 (archive flow), with reading removed 2026-12-08. Replaced by `archive/tasks` with ID preservation; the repository's own 585 files were not moved.
- ADR-style decision records. One record, 2025-06-22, never revisited. Replaced in practice by the manifesto, "Settled for this task" paragraphs and "Owner decision" issue comments.
- `.codex/skills` and `.claude/skills` symlink. 2026-01-15 to 2026-09-24. The symlink now dangles.

## Claims versus evidence

- Author says "nearly all of Backlog.md's own code is written by AI agents working through Backlog.md itself" (README). Backed by agent assignees on most assigned task files, `codex`/`cc`/`amp` PR labels, and agent-signed review replies. Not backed by commit trailers (23 of 1,580 commits). "Working through Backlog.md" is backed: 98% of 2026 merged PRs carry a task ID, and 427 commits are ledger-only.
- Author says "The full task ledger lives in this repo's backlog folder". True on disk. But at HEAD the tool reads `tasks/`, `drafts/` and `archive/` only; the 585 files in `completed/` are no longer scanned (`src/constants/index.ts` diff in `38e220d1`; BACK-897 AC 3).
- Author says "one task = one context window = one PR" and "Diffs stay a size a human can actually read". Mostly true for 2026-01 to 2026-11 (median non-ledger commit about 100-190 lines). False for the 2.0 delivery (a 417-file commit, 15 tasks squashed, no PR).
- MANIFESTO: "Do not edit the manifesto as a side effect of implementation". The only edit since creation is inside the 2.0 implementation commit, though a task AC asked for it.
- AGENTS.md Releases step 1: "Merge the reviewed changes after required CI checks pass". Checks were red on `main` for the last seven commits; no release has been cut since v1.57.4 (2026-11-22), so the release rule is not yet violated.
- BACK-884 to BACK-905 DoD "bun run check:types passes": the CI "Check types" step fails on those commits with a missing-module error. Inferred: the checks ran in a local environment that had the transitive types available.
- Shipped finalization guide: "Code presence, grep output, and implementation intent are not verification evidence". In the BACK-664 and BACK-719 final summaries, verification is recorded as concrete commands and pass counts. That part is backed.

## Costs, limits, and what does not transfer

- Suits: a single maintainer who wants every agent session to start from a readable, self-contained spec and to leave a durable record, on a CLI-shaped product where the tool being built is also the tracker. The ledger makes "what was intended and what was done" searchable per task for 18 months.
- Costs measured here:
  - 27% of commits are ledger bookkeeping.
  - Task files doubled in length.
  - Instruction text grew to hundreds of lines twice and had to be cut twice.
  - Every product data-model change rewrote or orphaned the project's own history (prefix rename, archive change, completed-folder removal, ID renumbering).
  - The maintainer delegated review replies and doc upkeep to agents, and drift accumulated in the files nobody's task named (copilot instructions, DEVELOPMENT.md, Groma map, skills symlink).
- Limits:
  - Status is self-reported by agents; nothing outside CI checks a "Done".
  - No product-level checklist joins the manifesto to the current product.
  - Decisions are scattered across issue comments, task paragraphs and the manifesto.
  - Deferred items persist as files but go stale.
  - The discipline held for months and then lapsed in one burst (2.0), so the practice depends on the maintainer's stamina rather than on enforced gates (no branch protection).
- Does not transfer well to:
  - Teams that need cross-task views (roadmaps, decision logs) without building them.
  - Projects where the tracker cannot be the product, so there is no feedback loop from using it.
  - Repositories with many concurrent writers unless ID allocation is centralised (the duplicate-ID repairs show the cost).

## Notable excerpts

- `AGENTS.md` lines 3-11 at `b52fc8b4`: "At the beginning of each conversation, read [MANIFESTO.md] ... It is the project's constitution ... Do not edit the manifesto as a side effect of implementation. Changes to it require an explicit product decision."
- `AGENTS.md` line 165: "Treat GitHub issues as reports, proposals, or evidence, not implementation specs."
- `AGENTS.md` lines 155-158: "A finding blocks completion only when it identifies an unmet accepted requirement, Definition of Done item, manifesto rule, documented public contract, or reproduced failure in the supported flow. Keep other improvements as optional follow-ups."
- `MANIFESTO.md` risk 4: "Automation outrunning review. Agents can create more work and code than a human can responsibly inspect. Mitigation: small units and explicit review checkpoints."
- `src/guidelines/cli-instructions/task-finalization.md`: "Code presence, grep output, and implementation intent are not verification evidence."
- `src/guidelines/cli-instructions/task-creation.md`: "No premature plans: For future work, do not add --plan or speculative implementation steps at creation time."
- Commit `1f4277d5` (2025-07-03) body: "making them more concise and more likely to be followed by AI Agents".
- Deleted TPM skill (`fd20f714^:.codex/skills/backlog-technical-project-manager/SKILL.md`): "## Common Agent Mistakes (Keep Updated) — This section is a living checklist for future TPMs. Update it after each multi-task takeover."
- https://github.com/MrLesk/Backlog.md/pull/669, MrLesk 2026-06-02: "I need to be able to verify the code that builds each task and right now it would be impossible for me to understand what code paths belong to each of the tasks."
- https://github.com/MrLesk/Backlog.md/issues/556, 2026-04-25: "Alex's Agent: ... Closing this GitHub issue as tracked in Backlog."
- BACK-899 description: "an unconditional turn-1 <CRITICAL_INSTRUCTION> nudge that over-triggers on read-only questions, a 5.5 KB default agent-instructions overview packed with ADR and archive edge cases".

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| One Markdown file per task with description, AC, plan, notes, final summary | P1, P3, P9, P12 | 2025-06-02 | In use | `c5c37af2`; 900 task files under `backlog/` |
| Project-wide DoD copied into each task | P1, P10 | 2026-01-18 | In use | `bae504f9`; `backlog/config.yml` |
| Plan written at start, not at creation; plan review checkpoint | P7, P10 | 2025-06-19 (section); guide wording 2026-06 | In use | `7f3e85ff`; `task-creation.md`, `task-execution.md` |
| Task ID in PR title and commit subject | P1, P5 | 2025-06 | In use (98% in 2026) | AGENTS.md line 186; PR listing |
| Issues converted to tasks and closed | P3, P11 | by 2026-04 | In use | issue #556 |
| Follow-up tasks recorded from review rounds | P3 | 2026-08 | In use | `11c598da` and siblings; BACK-601 |
| MANIFESTO as constitution read first | P6, P7 | 2026-07-12 | In use | `4c1bfedc`; AGENTS.md lines 1-11 |
| "Settled for this task" / "Owner decision" text in tasks and issues | P6 | 2026 | In use | BACK-719 file; issue #684 |
| ADR decision records | P6 | 2025-06-22 | Abandoned (1 record, stale) | `backlog/decisions/decision-1` |
| Short injected nudge plus per-step guides fetched by command | P4 | 2026-06-15 | In use (refined 2026-08-30, 2026-12-08) | BACK-507 `5a6d8617`; BACK-664; BACK-899 |
| Monolithic shipped agent guide | P4 | 2025-07 | Abandoned 2026-12-08 | `src/guidelines/agent-guidelines.md` history |
| Vendor-specific instruction files | P4, P8 | 2025-06 | Abandoned (symlink, deletions) | `0d6007c9`, `7f4cbde7` |
| TPM coordinator skill with living mistakes list | P2, P9 | 2026-02-21 | Abandoned 2026-09-24 | `fd20f714` |
| context-hunter complexity-gate skill | P5, P9 | 2026-02 | Abandoned 2026-07-12 | `4c1bfedc` |
| Codex review bot plus agent-signed replies | P10 | 2025-10 (bot); 2026 (replies) | In use | PR #1094 |
| Cold simplicity review and complexity review for large changes | P10 | 2026-10-28 | In use (rule) | AGENTS.md lines 149-153 |
| Interactive TUI regression tests on compiled binary in CI | P2 | 2026-02 | In use | BACK-389/396; `ci.yml` |
| Unit-test cutoff by cognitive complexity | P10, P4 | 2026-11-22 | In use | AGENTS.md lines 114-116; `c54cf883` |
| Generated architecture map plus PR component diff | P5, P8 | 2026-10-07 | In use, stale on MCP | `groma/`; `architecture.yml` |
| README board auto-updated on release | P1 | 2025-07-13 | Abandoned 2026-02-16 | `f09b0d17`, `0dde9e83` |
| Agent bake-off (competing PRs per task) | P9, P10 | 2025-09-13 | Abandoned | PRs #344-#353 |
| Issue-first PRs and maintainer-approval link in PR template | P9, P7 | 2026-07-01 / 2026-11-22 | In use | `eeb77bb3`, `7be17167` |
| Small PRs integrated through an integration branch | P9 | 2026-11 | In use | PR #1285 and closed #1272-#1288 |
| CLI ID allocator with lock | P9, P2 | 2026 | In use | AGENTS.md line 171; `0367215d` |
| Direct push to main for doc and AGENTS.md changes | P11 | 2026-11-22 | In use; extended de facto to 2.0 | AGENTS.md lines 177-179; `38e220d1` |
| Periodic archive sweeps of finished tasks | P11, P12 | 2025-07-15 | In use | `2d58ca6d`, `d2eea5dc`, `f558af6c` |

## Open questions and thin evidence

- How much the maintainer reads per PR is not visible. Review comments under his account are signed by his agent, and there is no record of plan approvals except occasional "approved plan" commits.
- Why the README board, the Claude Action, the bake-off and the TPM skill were dropped: no stated reasons; the inferences are marked.
- Whether `backlog/completed/` is really invisible to the tool at HEAD: inferred from source (constant and scan removed); not executed, per rules.
- The cause of the CI failure on `main` (a missing `mdast` types module, a bun2nix lock check) was read from Actions annotations only; I did not read full logs.
- Agent identity from assignee names is a proxy. `@alex-agent` and empty assignees (200 files) cannot be attributed. Early 2025 tasks often had no assignee.
- Groma is a separate product by the same maintainer. Its role here (architecture as a management surface) is new (2 months), so evidence of its effect is thin.
- The `cc`/`amp`/`aardvark` label meanings are inferred from names and from the PR pairs; no label descriptions were read.
