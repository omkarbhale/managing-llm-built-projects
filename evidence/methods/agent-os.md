# Agent OS

A one-author markdown kit of slash commands and file layouts for Claude Code and Cursor. It began in July 2025 as a full spec-driven pipeline (product docs, specs, task lists, execution, recaps). By v3 (January 2026) it had shrunk to "standards" (short convention files plus an `index.yml`), product docs, and a `/shape-spec` helper that hands spec writing to the agent's plan mode.

## Studied

- Main repository: https://github.com/buildermethods/agent-os. Cloned in full and studied at HEAD `e892e61d322759165e7d9173e92c1010406c9f4d` (2026-10-07, "Run coding agents in Claude Code cloud sessions (#353)"). Date of study: 2026-12-09.
- Repository facts, from `gh api repos/buildermethods/agent-os`: created 2025-07-16, last push 2026-10-07, 5,681 stars, 830 forks, size 411 KB. It has 132 commits: 110 by Brian Casel (GitHub `CasJam`), 2 by "Brian Casel (via Claude)", and the rest from outside contributors (`git shortlog -sn HEAD`). Commits per month: 25 (2025-07), 19 (08), 6 (09), 65 (10), 1 (11), 5 (12), 5 (2026-01), 4 (05), 1 (08), 1 (10). Since v3.0 the method content has not changed, apart from two install-script fixes in 2026-05 (b6f23b6, dd308c7). The two 2026-08/10 commits added (475b0ca) and then removed (e892e61) unrelated `.agents/` scripts. Commit e892e61 says they were for "a different, private Rails repository".
- Releases and tags: v1.1 (2025-07-29) through v3.0.0 (2026-01-20). There are 12 tags (`git tag`). Releases: https://github.com/buildermethods/agent-os/releases/tag/v3.0.0
- Issues: I fetched all 163 items with `gh api --paginate repos/buildermethods/agent-os/issues?state=all`: 59 issues and 104 PRs. Since 2025-09-05, `.github/ISSUE_TEMPLATE/config.yml` sends bugs, ideas and questions to GitHub Discussions (`blank_issues_enabled: false`). A stale bot closes items 30 days stale + 7 (`.github/workflows/stale.yml@e892e61`). So I also listed all 188 Discussions through GraphQL. I read the most-commented issues and discussions in full, plus every title matching stale|drift|outdat|sync|context|token|roadmap|decision|recap|bloat|overhead|abandon|complex|confus|existing|update|status|track|small|standard. Issues read: #2, #3, #36, #39, #50, #69, #78, #101, #118, #124, #286, #347. Discussions read: #14 (title only), #62, #66, #108, #132, #142, #155, #201, #210, #211, #213, #216, #238, #239, #284, #299, #303, #310, #324, #325, #329, #331, #354.
- Author's site, fetched read-only: https://buildermethods.com/agent-os
- Adopters checked in depth: 11.
  - From git history (blobless clones): szerintedmi/kinetic-mirror-matrix-esp32, evgentrigub/exam.one, pickeringtech/go-collections, artisan-build/dogfood, ynonp/langlets-rails, toml0006/AWSCostMonitor, olafkfreund/nixos_config, simonbrundin/begbot, axx0/Civ2-clone, les4sources/claudy.
  - Through the GitHub API: lraulin/planner.
  - One control: szerintedmi/mirror-matrix-control-ui, the same author's follow-on repo.
- Code-search queries: listed with counts under "Adoption in real repositories". I also ran a 100-repository sample of v3 standards adopters through `gh api repos/<r>/commits?path=agent-os/standards`.

## What it prescribes

The prescription changed a lot between versions, so it is described per version. Paths and formats are quoted from the method's own files.

**v1.x (2025-07-16 to 2025-08-24): a hidden `.agent-os/` folder and a full pipeline.**
- Product docs in `.agent-os/product/`: `mission.md`, `tech-stack.md`, `roadmap.md` and `decisions.md` (`instructions/plan-product.md@5c48261` lines 104-107).
  - The roadmap has 5 phases of 3-7 features each, as checkboxes `- [ ] [FEATURE] - [DESCRIPTION] \`[EFFORT]\`` (same file, lines 331-352).
  - `decisions.md` is a log with `id: DEC-XXX` and `status: ["proposed", "accepted", "rejected", "superseded"]`. Its header claims "Override Priority: Highest" and says: "Instructions in this file override conflicting directives in user Claude memories or Cursor rules." (lines 379-448).
- `/plan-product` wrote a `## Agent OS Documentation` section into the project `CLAUDE.md`. That section @-imported all four product files and told the agent: "**First**, check @.agent-os/product/roadmap.md for current priorities" (lines 455-505).
- `/analyze-product` was for existing codebases. It moved already-built features into "Phase 0: Already Completed" (`instructions/analyze-product.md@5c48261` lines 179-180).
- `/create-spec` created `.agent-os/specs/YYYY-MM-DD-spec-name/` (`instructions/create-spec.md@5c48261`).
  - The folder holds `spec.md` (with "Out of Scope" and "Expected Deliverable" sections), `sub-specs/technical-spec.md`, optional `database-schema.md`, `api-spec.md` and `tests.md`, and `tasks.md`.
  - Step 14 checks whether the spec changes mission or roadmap. If it does, the agent writes up to 3 decisions to `decisions.md` after user approval (lines 760-800).
- `/execute-tasks` worked task by task with a TDD workflow (`instructions/execute-tasks.md@5c48261` lines 276-305 and 392-414).
  - Completed items are marked `- [x]` "immediately".
  - After "maximum 3 different approaches" a task is marked blocked with "⚠️ Blocking issue: [DESCRIPTION]".
  - Roadmap items are marked done "only … if absolutely certain".
  - The run ends in a commit, push and PR.
- v1.1 added `mission-lite.md` and `spec-lite.md` and claimed "Context efficiency by 60-80%" (`CHANGELOG.md@e892e61` lines 425-449).
- v1.2-1.3 added Claude Code subagents (test-runner, context-fetcher, git-workflow, file-creator, date-checker) and a "pre-flight" file.
- v1.4.1 replaced `decisions.md` with `.agent-os/recaps/<spec>.md`, written by a `project-manager` subagent after each spec (`instructions/core/post-execution-tasks.md@efbf9f5` lines 84-167).

**v2.x (2025-10-07 to 2025-10-28): a visible `agent-os/` folder, profiles and roles.**
- A base install in `~/agent-os/` holds `profiles/<name>/` with `standards/`, `workflows/`, `commands/` and `agents/`. The project install copies these into `agent-os/` and `.claude/` (`git ls-tree v2.1.1`).
- Default standards: 15 short files in `backend/`, `frontend/`, `global/` and `testing/`.
- Commands in v2.1: `plan-product`, `shape-spec` (writes `planning/requirements.md`), `write-spec` (writes `spec.md`), `create-tasks` (writes `tasks.md` as "Task Group N" with dependencies), `implement-tasks`, and `orchestrate-tasks` (delegates task groups to subagents or generates prompt files) (`CHANGELOG.md@e892e61` lines 141-154).
- Verification writes `verification/final-verification.md`.
  - `update-roadmap.md` is one line: "Open `agent-os/product/roadmap.md` and check to see whether any item(s) match the description of the current spec … mark … `- [x]`" (`profiles/default/workflows/implementation/verification/update-roadmap.md@v2.1.1`).
  - `verify-tasks.md` tells the agent to "spot check in the code" and mark unfinished tasks with ⚠️.
- The `test-writing` standard limits tests to "2-8 highly focused tests maximum" per task group (`profiles/default/workflows/implementation/create-tasks-list.md@v2.1.1` lines 37-61).

**v3.0 (2026-01-20 to HEAD): five commands, standards first.** Files at HEAD e892e61:
- `commands/agent-os/discover-standards.md` (261 lines). The agent reads 5-10 files in one area and proposes "Unusual or unconventional", "Opinionated", "Tribal" and "Consistent" patterns. It then asks the human "why" for each, drafts a short file in `agent-os/standards/<folder>/<name>.md`, confirms, writes it, and updates `agent-os/standards/index.yml`. Its rule: "Standards must be scannable by AI agents without bloating context windows" (line 8).
- `commands/agent-os/index-standards.md` (124 lines) rebuilds `index.yml`: `folder: file: description: <one short sentence>`. It drops entries whose file no longer exists "automatically (no confirmation needed)" (lines 55-62).
- `commands/agent-os/inject-standards.md` (291 lines) matches index descriptions to the current conversation and suggests "typically 2-5 standards" (line 90). It puts them in context three ways:
  - in a conversation, by reading them in full;
  - in a skill or plan, as `@agent-os/standards/...` references "(keeps skill lightweight, standards stay in sync)";
  - or as pasted copies "(self-contained, but won't update if standards change)" (lines 128-135, 181-188).
- `commands/agent-os/plan-product.md` (204 lines) asks one question at a time and writes `agent-os/product/{mission,roadmap,tech-stack}.md`. The roadmap template is now just "Phase 1: MVP" and "Phase 2: Post-Launch", with no checkboxes and no status (lines 147-159).
- `commands/agent-os/shape-spec.md` (267 lines). "This command **must be run in plan mode**" (line 13). It asks for scope, visuals and reference code, reads product docs and relevant standards, and builds a plan where "Task 1 always being 'Save spec documentation'". That task writes `agent-os/specs/YYYY-MM-DD-HHMM-slug/{plan.md, shape.md, standards.md, references.md, visuals/}` (lines 110-192).
  - `shape.md` has `## Scope`, `## Decisions`, `## Context` and `## Standards Applied`.
  - `standards.md` holds "the full content of each relevant standard" (lines 222-242).
- `scripts/project-install.sh` copies profile standards and commands into `.claude/commands/agent-os/`. It generates `index.yml` with placeholder "Needs description - run /index-standards" (lines 280-380, 384-407).
- `scripts/sync-to-profile.sh` copies project standards back to a base profile.
- No v3 file writes to CLAUDE.md or AGENTS.md: `grep -rn 'CLAUDE.md\|AGENTS.md'` finds only the CHANGELOG. Injection is manual, by command.
- Inferred: the shipped default profile puts its single standard at `profiles/default/global/tech-stack.md`. The installer reads `profiles/$profile_name/standards` (`scripts/project-install.sh@e892e61` line 224), so a default v3 install appears to copy zero standards. I did not run the script (rule 3), so this is read from the code only.

**Roles and loop in v3:** one human with one agent. The loop is: discover standards once and add more over time; inject per task; shape-spec per significant feature, in plan mode; implement with the agent's own todo list. Nothing in v3 marks anything done.

**What it says it solves (Author says):**
- "Every time you prompt an AI coding agent, you're re-teaching it context that should already be known."
- "Discover and document tribal knowledge that exists only in your code."
- Source: https://buildermethods.com/agent-os, fetched 2026-12-09.
- README@e892e61: "helps you shape better specs, keeps agents aligned in a lightweight system that fits how you already build."

## Problems it addresses

- **P1 (where the project stands).**
  - v1/v2 prescribed checkbox status in `tasks.md` and `roadmap.md`, a ⚠️ blocked marker, and (v1.4.x) recaps.
  - v3 removed all of it: the roadmap template has no checkboxes and there is no tasks file. The CHANGELOG says task tracking is left to the tool: "Tools like Claude Code automatically create and track todo lists" (`CHANGELOG.md@e892e61` line 22). Those lists are per session and are not committed.
  - Reading: v3 gives no way to see where a project stands. In adopters, the v1/v2 checkbox status was updated well in two repositories and left wrong in four (see below).
- **P2 (fix keeps coming back).** Nothing targets this directly. v1's "3 approaches then mark blocked" rule is the nearest thing. Standards record a fix's rule, e.g. go-collections' "exact-unless-raced FilterInPlace contract" (commit 5c8ac2c). Inferred: standards act as a regression memo only when a human writes one after a bug.
- **P3 (deferred things vanish).**
  - v1 `spec.md` had "Out of Scope". v3 `shape.md` has Scope/Decisions but no deferred list.
  - The method has no place for follow-ups. Discussion #142 asks where standalone tasks go ("there is no clear instruction on where the `tasks.md` file should be placed"). Discussion #299 proposes a roadmap-manager subagent. Neither was adopted.
  - The strongest adopter (lraulin/planner) records "Deferred:" lines per roadmap item by its own convention.
- **P4 (instructions grow).**
  - This was the main driver of the method's own changes: v1.1 "lite" files, v1.3 removing the global CLAUDE.md "preventing over-reading instructions into context" (`CHANGELOG.md@e892e61` line 384), v2.1 "Removed documentation & verification bloat" (lines 125-133), and v3 cutting the instruction text from 2,432 to 1,091 markdown lines.
  - The v3 standards design is the answer: small files, an index, and injection on demand.
  - Adopter evidence that the v1 CLAUDE.md @-imports caused bloat: issue #39 and nixos_config commit 3a2628e9.
- **P5 (which part a change belongs to).** Standards are folders by area (api/, database/, frontend/ …) and the index descriptions map a task to an area. Reading: this helps route conventions, not symptoms.
- **P6 (decisions do not persist).**
  - v1 had `decisions.md` with statuses including "superseded". It was removed in v1.4.1: "In practice, this was rarely used and didn't help future development" (`CHANGELOG.md@e892e61` lines 228-230).
  - v3 records decisions only per spec (`shape.md ## Decisions`) and as "why" lines inside standards.
  - Reading: standards are the part that persists. They hold a rule plus its reason, and adopters do keep them up to date.
- **P7 (drift from intent).** `mission.md` plus `/shape-spec` Step 4 ("Should this feature align with any specific product goals or constraints?"). Reading: this checks one feature against the mission at the start. Nothing checks the product against intent afterwards.
- **P8 (docs drift from code).**
  - Nothing checks for drift. `/index-standards` only syncs the index to the files on disk.
  - Users asked for drift checks in Discussion #329 ("Standards drift … nothing checks whether existing standards still reflect reality") and #331 ("After implementation, the spec artifacts are **stale**"). Neither got a maintainer reply as of 2026-12-09.
  - shape-spec copies standards into each spec's `standards.md`, which creates frozen copies.
- **P9 (sizing and handing out work).** v2 task groups with dependencies, "2-8 tests" limits, and `orchestrate-tasks` for subagents. All retired in v3 ("Implementation/orchestration phases retired—frontier models handle this well on their own now", `CHANGELOG.md@e892e61` line 41). Discussion #211 asks for help with "massive commits".
- **P10 (trust and review).** v1 post-flight checks and v2 spec-verifier and implementation-verifier subagents. v2.1 removed per-task verification as "bloat"; v3 removed all verification. In v3 the human reviews the plan in plan mode and confirms each standard. Reading: what remains is a human review of the plan plus a human confirming each standard.
- **P11 (overwhelm over months).** Specs are dated folders: "Months later, someone can find this spec and understand what was built and why" (`shape-spec.md@e892e61` line 267). There is no rollup and no index of specs.
- **P12 (document sprawl).** v1/v2 produced 9-21 files per spec in practice (kinetic), and in planner every spec carries a copy of its standards. v3 reduced this to 4 files per spec. There is still no single place to look besides `roadmap.md`.

## How it changed over time

| Date | Version / commit | Change | Stated reason |
|---|---|---|---|
| 2025-07-16 | 5c48261 "Initial commit" | `instructions/{plan-product,create-spec,execute-tasks,analyze-product}.md`, three standards, global `~/.claude/CLAUDE.md`; product docs incl. `decisions.md` with override priority | — |
| 2025-07-29 | v1.1 | Added `mission-lite.md` and `spec-lite.md`; "Updated decision documentation to avoid loading decisions.md" | "Context efficiency by 60-80%" (`CHANGELOG.md` 425-449). Same day, issue #39 reported "Large .agent-os/product/decisions.md will impact performance (43.4k chars > 40.0k)" and CasJam replied "This is fixed in today's release." https://github.com/buildermethods/agent-os/issues/39 |
| 2025-07-29 / 08-01 | v1.2.0, v1.3.0 | Subagents; pre-flight; removed the global CLAUDE.md; removed verbose XML blocks | "preventing over-reading instructions into context" (line 384) |
| 2025-08-02 | v1.3.1 | date-checker subagent | Issue #70: it "can return the wrong date"; #118: "Date agent unnecessary" |
| 2025-08-18 | v1.4.0 | Per-project install under `.agent-os/`, base install, `config.yml`, project types | Issue #50: users could not update without losing their customisations |
| 2025-08-19 | v1.4.1 | **`decisions.md` replaced by recaps**; project-manager subagent for "task completion, status updates" | "rarely used and didn't help future development" (lines 228-234) |
| 2025-08-24 | v1.4.2 | "strictly require all three phases"; removed the dev-server check | Discussion #66 says Claude follows the steps about "50/50"; issue #101 |
| 2025-09-05 | 8e46708 | Issues closed to new posts; Discussions; stale bot; PR decline workflow | — |
| 2025-10-07 | v2.0.0 | Moved to visible `agent-os/`; profiles; single- and multi-agent modes; roles (`implementers.yml`, `verifiers.yml`); per-task implementation reports; spec verification. Recaps disappear (not in the v2 tree) | Discussion #132: "it's fully architected around subagents, which makes process adherence a lot more reliable" (CasJam, 2025-09-05) |
| 2025-10-10 | v2.0.3 | "reduce excessive tests writing and test running … speed and token useage" | Token cost (Discussion #213: "now in version 2 I can hit my 5 hour limit in well under 2 hours") |
| 2025-10-21 | v2.1.0 | Roles retired; "Removed documentation & verification bloat" (spec verification, per-task docs, specialised verifiers); 6 phases; "use as much or as little of it as you want"; standards as Claude Code Skills (opt-in) | "added no real benefit over simply using available tooling"; "quickly proved unnecessary and inefficient" (lines 117-133) |
| 2025-10-28 | v2.1.1 | shorter `spec.md` template; removed the 12-item roadmap limit | — |
| 2026-01-20 | v3.0.0 (1be88b0) | 77 files changed, +2,104/−6,197. All agents, workflows, the 15 default standards, implement and orchestrate commands, `base-install.sh` and `project-update.sh` deleted. New: discover, inject and index standards, `index.yml`, the sync script, and a plan-mode `/shape-spec` | "Spec writing — Now best handled using Plan mode; Task breakdown — Tools like Claude Code automatically create and track todo lists; Implementation orchestration — Frontier models manage task delegation on their own" (lines 19-23) |
| 2026-05-04/05 | b6f23b6, dd308c7 | Install-script portability fixes (#328, #327) | Issue #319 (9 comments) |
| 2026-07-29 | issue #347 | Request to emit `.claude/skills/` instead of legacy commands | Auto-closed by the stale bot 2026-09-06 with no maintainer reply |

Size of the method's markdown, excluding README, CHANGELOG and .github. Command: for each tag, `git ls-tree -r --name-only <tag> | grep '\.md$' | grep -v -iE 'CHANGELOG|README|^\.github'`, then `git show` piped to `wc -l`.

| Version | Lines | Files in tree |
|---|---|---|
| initial | 2,623 | 18 |
| v1.2.0 | 3,448 | 27 |
| v2.0.0 | 2,407 | 80 |
| v2.1.1 | 2,432 | 80 |
| v3.0.0 | 1,091 | 22 |

The lead's "v3 deferring specs to plan mode, keeping standards injection" is confirmed by the CHANGELOG and the v3 tree.

## Adoption in real repositories

GitHub code search, REST `search/code`, run 2026-12-09. These counts are of files, not repositories. They cover indexed default branches only and are estimates. Paths such as `plan.md` and `spec.md` under `agent-os/specs` are specific to this method, but a generic name inside them could still match other tools.

| Query | Files |
|---|---|
| `path:agent-os/standards` | 1,630 (matches the lead) |
| `path:agent-os/standards filename:index.yml` (v3) | 106. The first 100 hits are 100 distinct repositories; the lead said 76 of 100 |
| `path:.claude/commands/agent-os filename:inject-standards.md` (v3) | 106 |
| `path:.claude/commands/agent-os filename:discover-standards.md` (v3) | 108 |
| `path:.claude/commands/agent-os filename:shape-spec.md` (v2 or v3) | 212 |
| `path:.claude/commands/agent-os filename:implement-tasks.md` (v2) | 107 |
| `path:agent-os/product filename:mission.md` (v2/v3) | 200 |
| `path:agent-os/product filename:roadmap.md` | 195 |
| `path:agent-os/product filename:decisions.md` | 2 |
| `path:agent-os/specs filename:spec.md` (v2) | 787 |
| `path:agent-os/specs filename:tasks.md` (v2) | 647 |
| `path:agent-os/specs filename:shape.md` (v3) | 920. The first 100 hits come from only 27 repositories, i.e. a few repositories with many specs |
| `path:agent-os/specs filename:plan.md` (v3) | 1,044 |
| `path:.agent-os/product filename:mission.md` (v1) | 140 (matches the lead) |
| `path:.agent-os/product filename:roadmap.md` (v1) | 138 |
| `path:.agent-os/product filename:decisions.md` (v1) | 95 (93 distinct repositories in the hits) |
| `path:.agent-os/specs filename:spec.md` (v1) | 1,252 |
| `path:.agent-os/specs filename:tasks.md` (v1) | 471 |
| `path:.agent-os/recaps` (v1.4.x) | 213. The first 100 hits come from only 3 repositories |

Upkeep in the sample of 100 v3 adopters (repositories in the first 100 hits for `path:agent-os/standards filename:index.yml`). Command: `gh api repos/<r>/commits?path=agent-os/standards&per_page=100`, default branch, capped at 100.
- Commits touching `agent-os/standards`: 40 repositories have 1, 19 have 2, 7 have 3, 9 have 4, 6 have 5, and 19 have 6 or more (two at the 100 cap: lraulin/planner, fromtheoutfit/redline).
- In 55 of 100 repositories, every standards commit falls on a single day.
- In 11, the first and last standards edit are at least 90 days apart.
- In 34, the last standards edit is more than 60 days before the repository's last push; in 14, more than 180 days.
- The first standards commit falls in 2026-02 for 20 repositories, the month after v3.
- Caveats: the sample is whatever search ranks first, and "last push" can be bot activity.

Adopters checked in depth. Measured with `git log -- agent-os .agent-os .claude/commands/agent-os` against `git log` on blobless clones; script at `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/agent-os/adopt.sh`.

| Repository (HEAD studied) | Size and age | Layout | Artefact commits / all commits since adoption | Last artefact touch vs last commit | Still used or dropped | What the artefacts look like |
|---|---|---|---|---|---|---|
| szerintedmi/kinetic-mirror-matrix-esp32 (d35679c) | 153 commits, 2025-10-15 to 2026-02-09, ESP32 firmware, 15 stars | v2, then v3 | 65 / 153 | 2026-02-08 vs 2026-02-09; repository dormant since | v2 command tree deleted and v3 commands plus `index.yml` added in 82f014c (2026-02-08, "update standards + agentos + CLAUDE.md") | `roadmap.md` has 23 commits (e.g. "DONE 11. [x] Commands via MQTT", 1bcec50). Items carry `[x]`, "Status: Parked (2025-10-25)", a "Resolved Decisions" block, and a note that items 12-16 moved to another repository. 11 v2 specs with 9-21 files each; tasks.md are 8/11 fully checked, the others have 1-3 open. In 82f014c CLAUDE.md says: "`agent-os/specs/` - Feature specs and shaping docs (might be outdated, only use it when explcitly instructed)". The same author's follow-on repository szerintedmi/mirror-matrix-control-ui (260 commits) never used Agent OS (`git log --all -- agent-os .agent-os` is empty) and uses `docs/` plus `specs/README.md` |
| evgentrigub/exam.one (9bfb1d2) | 306 commits, 2025-06 to 2026-11, Nuxt/NestJS, 8 stars | v3, standards only | 27 / 224 | 2026-10-25 vs 2026-11-18 | Commands removed from git in a8f1e1f (2026-08-24, "docs cleanup"; `.claude/` gitignored). 45 standards kept | Standards edited in the same commits as the code, e.g. fd5e297 "add llm keys per user through UI" also edits 5 standards. `AGENTS.md` says "The canonical implementation standards live under `agent-os/standards/`" and inlines a summary of them. No `agent-os/product` or `agent-os/specs` ever committed (`git log --all` empty) |
| pickeringtech/go-collections (e6ce5df) | 599 commits since 2023, Go library | v3 | 18 / 511 | 2026-10-23 vs 2026-11-23 (181 commits after) | Standards maintained. Roadmap stale | Standards edited with the code ("docs(standards): describe the exact-unless-raced FilterInPlace contract", 5c8ac2c). `roadmap.md` was last touched 2026-06-16 (e71a4fd) and lists issues #15-#18, #34, #52 and #53 as remaining. GitHub shows all of them closed on 2026-06-16; #52 and #53 were closed after the last roadmap commit. Custom `.claude/skills/` (full-work, code, design …) point to `agent-os/standards/index.yml`. Design runs "`Plan` agent / `agent-os:shape-spec`". No `agent-os/specs` ever committed |
| artisan-build/dogfood (e869cca) | 744 commits, 2024-10 to 2026-10, Laravel monorepo | v1 specs, v2 commands, plus custom commands (get-issue, next-task, composer-ready) | 34 / 193 | 2025-11-03; 79 commits after | Dropped after 2025-11-03 | 6 specs. `url-embed-transformation/tasks.md` is 0/56 checked, although the feature shipped the same day (c717bd5, PR #55 merged b796adc 2025-10-28). `forge-sdk` 109/13 and `web-viewer` 92/24. `decisions.md` and `roadmap.md` were last touched on install day 2025-10-13 (6978361). CLAUDE.md still @-imports the v1 product files |
| ynonp/langlets-rails (91747f5) | 955 commits, 2025-05 to 2026-12, Rails | v2 | 7 / 608 | 2026-07-18; 365 commits after | Mostly dropped; `docs/` holds guides and specs since | 2 specs in 2025-12 (one 32/32 checked, one 0/25). Seven months later 843cc06 (2026-07-16) added "**SUPERSEDED — not implemented, do not implement.**" to the unchecked spec and explained the leftovers it had "leaked onto `main`". The roadmap still says "Current State (December 2025)" (last touched 57e9bfe 2025-12-22) |
| toml0006/AWSCostMonitor (56e166c) | 294 commits, 2025-08 to 2026-07, macOS app | v1 | 10 / 294 | 2025-08-24; 152 after | Replaced by another method | The roadmap says "Version: 1.2.0 … Last Updated: 2025-08-11"; the app shipped 1.8.0 (d2ae78b, 2026-07-26). `team-remote-cache/tasks.md` is 25 done / 52 open although "feat: Add Team Cache feature … (v1.4.0)" shipped (665e658). `ui-theme-selector` is 0/38. From 2026-04, plans live in `docs/superpowers/{plans,specs,follow-ups}/` |
| olafkfreund/nixos_config (4ad9b2fb) | 5,624 commits, 2024-01 to 2026-12, NixOS | v1 product docs only | 11 / 4,712 | 2026-09-22; 2,569 after | Kept but only touched by sweeping chores | `decisions.md` has 6 decisions, all "2025-01-29" and all "Accepted". Its 3 commits are add, 0884c8f6 and 1fa6f4f6, the last on 2025-09-03; never superseded. The roadmap header still says "Last Updated: 2025-01-29", although the file was edited in 2026. 3a2628e9 (2026-07-30) trimmed CLAUDE.md from 83k to 28k characters, including "Convert 11 @-imports of .agent-os reference docs to plain paths so they load on demand instead of every session" |
| simonbrundin/begbot (99243a5) | 208 commits, 2026-01 to 2026-12, Nuxt | mixed v2 commands and v3 specs | 8 / 207 | 2026-02-27; 25 after | Dropped after one month | 24 shape-spec folders written between 2026-01-30 and 2026-02-04, including "loading-spinner" and "port-kill-on-dev" with the full plan/shape/standards/references set. Kubernetes YAML sits inside a spec folder. The v3 discover, index and inject commands were deleted 2026-02-24 (ea10323 "u") |
| lraulin/planner (9f29b44, via API) | about 1,890 commits, created 2026-07-26, active | v3 plus custom `agent-os/overnight/` | 100+ commits each on standards and roadmap (API cap) | specs and roadmap last 2026-11-10 vs HEAD 2026-12-07 | In heavy use | 215 spec folders: 214 plan.md, 205 standards.md, 204 shape.md. `roadmap.md` is 1,549 lines, marks items "✅" and links each one to its spec, and records "Deferred:" items per entry. 22 `overnight/<date>.md` run logs list shipped commits, each "verified by" tests. Standards are edited with code (502269d, d2e641b) |
| axx0/Civ2-clone (65e778d) | 1,175 commits since 2018, C#, 109 stars | v3, ported to JetBrains Junie (`.junie/commands/`) | 1 / 79 | 2026-05-03; 79 after | Added once, never touched | 2 standards. `.junie/AGENTS.md` lists the commands; no product or specs |
| les4sources/claudy (a21fddcb) | 1,879 commits since 2022, Rails | v3 | 1 / 1,567 | 2026-03-04; 1,567 after (278 by author "Claude") | Added once, never touched | 12 standards. CLAUDE.md does not mention `agent-os`. Inferred: unused, or used only by manual `/inject-standards` |

## What happens in use

- **Standards survive.** In the four adopters still active (exam.one, go-collections, planner, and kinetic until dormancy), `agent-os/standards/` is edited in the same commits as the code. Examples: exam.one fd5e297 and 00c5ac1, which adds `auth/jwt-secret.md` and `login-lockout.md` with a security fix; go-collections 5c8ac2c; planner 502269d.
- **How standards are loaded changes.** Adopters stop running `/inject-standards` and point their always-loaded instruction file or their own skills at `index.yml`.
  - exam.one deleted the commands from git (a8f1e1f). Its `AGENTS.md` says "If a task touches a standardized area, read the matching file under `agent-os/standards/` before editing."
  - go-collections' own skills say "load the relevant standards … The index lives at `agent-os/standards/index.yml`" (`.claude/skills/code/SKILL.md@e6ce5df` lines 59-62).
  - Discussion #238 asks for the same: "I wish agent OS was like a tool that claude always uses instead of requiring manual effort from me to use."
  - Inferred: the index plus a one-line pointer in AGENTS.md is the part that survives. The inject command is what gets dropped.
- **Status in task lists decays.** v1/v2 `tasks.md` checkboxes were left unticked for shipped features in dogfood (0/56), AWSCostMonitor (25/52 and 0/38) and langlets (0/25). They were kept accurate only in kinetic, a solo project with a disciplined author (8 of 11 fully ticked). Roadmaps went stale in dogfood, AWSCostMonitor, langlets, nixos_config and go-collections. The roadmap stayed current in kinetic (23 commits) and planner (100+), where the authors updated it by hand in their own format.
- **The decision log dies early.** The method's author dropped `decisions.md` as "rarely used". nixos_config and dogfood show the same: initial decisions only, never superseded, header dates never updated. In planner, decisions sit in specs, standards and the roadmap's prose instead.
- **Specs are treated as history, not truth.** kinetic's CLAUDE.md flags specs as "might be outdated, only use it when explcitly instructed" (82f014c). langlets went back to a spec 7 months later to mark it SUPERSEDED. Discussion #331 asks for spec-to-reality sync.
- **Ceremony per spec drives use down or leads to tailoring.** begbot wrote 24 four-file specs in six days, then stopped. dogfood added its own commands. Users report confusion over command names and steps (#210 "am I the only one who's always confused?", #213) and token burn (#216: "burned through my entire pro usage session in about 15 minutes"; #213).
- **Replacements.** GitHub issues as status (go-collections, whose roadmap links issue numbers). Another method's folders (AWSCostMonitor → `docs/superpowers/`). Plain `docs/` (langlets, mirror-matrix-control-ui). Custom skills pipelines (go-collections). The agent's plan mode (the method's own v3).
- **Agents skip the method's steps.** Discussion #66: "it's still basically 50/50 whether Claude follows the instructions". #62 lists a feature branch never created, a commit never made, and todos never updated. Issue #69: "Claude Code ignored pre_flight_check". #325 (v3): shape-spec "skips … Task 1: Save Spec Documentation and saves the plan only to Claude Code's internal plan file". Users' fixes are louder prompts ("**IMPORTANT** Always follow the step in this guide", #325) and typing commands explicitly. CasJam (#62, 2025-08-08): "I'm making sure to explicitely call the /create-spec, /execute-tasks commands".

## Intent and status: the hypothesis

Hypothesis: "write the high-level wishes or decisions, investigate each for where the product does or does not fit, and turn that into checklists that show where things stand".

- **How the method writes down intent.**
  - `mission.md` covers problem, users and differentiator. `roadmap.md` is MVP versus post-launch.
  - v1 had `decisions.md`; v3 has per-spec `shape.md ## Decisions` and standards that record "why".
  - v1 had an investigation step: `/analyze-product` read an existing codebase and moved implemented items into "Phase 0: Already Completed". It was removed in v2; Discussion #284 asks why, with no answer.
  - v3's `/discover-standards` investigates code for conventions, not for fit against wishes.
- **Checklists of where things stand.**
  - v1/v2: roadmap checkboxes ticked "only if absolutely certain", and `tasks.md` checkboxes.
  - v3 removed both and defers to the tool's in-session todo list. It has no committed artefact that shows the product against intent.
- **How well this worked in adopters.** The checklists were reliable only where a human made the roadmap their own working ledger:
  - kinetic: `[x]` per item, Parked status, a Resolved Decisions block.
  - planner: 1,549 lines of ✅ items with spec links and "Deferred:" notes, plus nightly run logs.
  - Everywhere else (dogfood, AWSCostMonitor, langlets, nixos_config, go-collections) the checklist froze within days or weeks, while 79 to 2,569 further commits followed.
- **What does persist is decisions-as-rules.** Standards are short, area-scoped, carry their "why", and are maintained alongside code by active adopters. Inferred: this supports the "write decisions down" half of the hypothesis. It does not support the "checklist that shows where things stand" half: the method dropped that half itself, and adopters keep it only by hand.

## Costs, limits, and where it does not apply

- **Files to keep up.**
  - v1/v2: 4 product files plus 9-21 files per spec in practice (kinetic `ls-tree` counts), plus copied command trees.
    - Example: the v2 kinetic install committed 12 command files and roles YAML, deleted in 82f014c.
  - v3: 3 product files, N standards plus `index.yml`, and 4+ files per spec.
- **Copies.** v3 copies standards into each spec's `standards.md`, and optionally into skills. planner holds 205 such copies. Inferred: each copy can go stale against the live standard. The method itself labels the copy option "won't update if standards change" (`inject-standards.md@e892e61` line 132).
- **Ceremony per change.** Every shape-spec is a run of interactive questions ("Always use AskUserQuestion tool"), and v3 refuses to run outside plan mode.
  - Small fixes do not fit. #238 asks "How do you work on small issues?" and #142 asks where standalone tasks go.
  - begbot shows the opposite failure: full specs for a loading spinner.
- **Tokens.** v2's subagent architecture consumed quotas fast (#213, #216). v3's design rule is "Every word costs tokens" (`discover-standards.md` line 168). v1's @-imports in CLAUDE.md loaded the decision log every session (#39; nixos_config 3a2628e9).
- **Lock-in.** Low: all markdown. Commands are Claude Code `.claude/commands/` (legacy format per #347) and lean on Claude-specific tools (AskUserQuestion, plan mode). Civ2-clone had to port them to Junie by hand.
- **Upgrade cost.** Every major version renamed or removed commands, and the installer overwrites standards unless `--commands-only` is passed. Related reports: #50, Discussion #108, #217 ("Just tried to update to 2.0.5 and all it did was delete files"), #311 (9 comments, "Fresh install triggers no actual install").
- **Suits:** a solo developer on a single repository who wants house conventions written down once and fed to the agent. It suits mature codebases with "tribal" conventions (go-collections, exam.one).
- **Does not suit:**
  - tracking status or deferred work (v3 has none);
  - multi-agent or multi-session handoff (retired);
  - teams needing decision history with supersession (removed);
  - projects where the plan changes mid-flight (#239: "there doesn't seem to be a fully-defined flow for how to change direction mid implementation").
- **Governance.** One maintainer. Issues are closed to the public and Discussions get few maintainer replies after 2026-01 (#329, #331, #347 unanswered). Paid support is offered via "Builder Methods Pro" (`.github/ISSUE_TEMPLATE/config.yml`).

## Claims versus evidence

- **"Context efficiency by 60-80%" (v1.1, Author says).** No measurement in the repository backs it. Later the author removed the lite files and v2 users reported much higher token use (#213).
- **"[decisions.md] was rarely used and didn't help future development" (Author says).** Backed by adopters: nixos_config and dogfood decision logs never got a second entry after setup.
- **"Plan mode … the industry-standard approach to spec-driven development in 2026+" and "Tools like Claude Code automatically create and track todo lists" (Author says).** Partly backed: begbot, kinetic (2026-02) and planner do write v3 spec folders. But #325 reports plan mode bypassing the save step. In-session todo lists leave no committed status, and in practice the adopters that track status do it by hand (planner, kinetic).
- **"Specs are discoverable — Months later, someone can find this spec and understand what was built and why" (Author says).** Contradicted where adopters wrote warnings into specs or about them: kinetic's "might be outdated" (82f014c) and langlets' "SUPERSEDED — not implemented" (843cc06). Partly backed in planner, where the roadmap links each delivered item to its spec.
- **"Standards … keep agents aligned" (README, Author says).** The repositories show standards being maintained, which suggests they are valued (exam.one, go-collections, planner). No repository measures whether agents follow them. Issue #69 and Discussions #66 and #325 show agents skipping instructions in general.
- **Lead: "a method shrinking because the agents absorbed its functions (planning and todos), leaving only standards injection".** Confirmed from CHANGELOG v3 and the 1be88b0 diffstat (−6,197 lines). Correction: v3 also keeps `/plan-product` and `/shape-spec`, so it is "standards first", not "standards only". In adopters the injection command itself is often dropped in favour of AGENTS.md pointers.
- **Lead adopter numbers.** Confirmed: kinetic 65 artefact commits (2025-10-15 to 2026-02-08), exam.one 27 (2026-04-22 to 2026-10-25), go-collections 18 (2026-06-16 to 2026-10-23). My path set includes `.claude/commands/agent-os`.

## Notable excerpts

- "Agent OS v3 is a major release that refocuses the framework on what it does best—establishing and injecting standards—while deferring to modern AI tools for the parts they now handle better." (`CHANGELOG.md@e892e61` line 13)
- "Implementation/orchestration phases retired—frontier models handle this well on their own now" (`CHANGELOG.md@e892e61` line 41)
- "Earlier versions added a decisions.md inside a project's .agent-os/product/. In practice, this was rarely used and didn't help future development." (`CHANGELOG.md@e892e61` line 230)
- "2.0.x had introduced a bunch of "bloat" that quickly proved unnecessary and inefficient." (`CHANGELOG.md@e892e61` line 127)
- "While some users use all of Agent OS' workflow for everything, many have been picking the parts they find useful and discarding those that don't fit their workflow—AS THEY SHOULD!" (`CHANGELOG.md@e892e61` line 137)
- "**Instructions in this file override conflicting directives in user Claude memories or Cursor rules.**" (v1 decisions.md header, `instructions/plan-product.md@5c48261` line 398)
- "Standards will be injected into AI context windows. Every word costs tokens." (`commands/agent-os/discover-standards.md@e892e61` line 168)
- "**Copy content** — Paste the full standards content into the skill (self-contained, but won't update if standards change)" (`commands/agent-os/inject-standards.md@e892e61` line 132)
- "⚠ Large .agent-os/product/decisions.md will impact performance (43.4k chars > 40.0k)" (https://github.com/buildermethods/agent-os/issues/39)
- "Standards drift. … You don't find out they're stale until an agent follows an outdated standard and produces wrong code." (https://github.com/buildermethods/agent-os/discussions/329)
- "After implementation, the spec artifacts are **stale** — they describe what you *planned*, not what you *built*." (https://github.com/buildermethods/agent-os/discussions/331)
- "`agent-os/specs/` - Feature specs and shaping docs (might be outdated, only use it when explcitly instructed)" (szerintedmi/kinetic-mirror-matrix-esp32 CLAUDE.md, commit 82f014c)
- "**SUPERSEDED — not implemented, do not implement.**" (ynonp/langlets-rails `agent-os/specs/2025-12-23-realtime-course-creation-progress/spec.md`, commit 843cc06)
- "Convert 11 @-imports of .agent-os reference docs to plain paths so they load on demand instead of every session" (olafkfreund/nixos_config commit 3a2628e9 message)
- "The canonical implementation standards live under `agent-os/standards/`. Follow them when touching related areas." (evgentrigub/exam.one `AGENTS.md@9bfb1d2`)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| Short area-scoped standards files with the "why", discovered from code with human confirmation | P4, P6, P5 | yes (exam.one, go-collections, planner, kinetic; edited with code) | `commands/agent-os/discover-standards.md@e892e61`; exam.one fd5e297; go-collections 5c8ac2c |
| `standards/index.yml` one-line descriptions for selective loading | P4, P5 | yes, but read via AGENTS.md or own skills, not the command | `index-standards.md@e892e61`; exam.one AGENTS.md; go-collections `.claude/skills/code/SKILL.md` |
| `/inject-standards` on demand (conversation, skill or plan) | P4 | partly (commands deleted in exam.one a8f1e1f and begbot ea10323; Discussion #238 wants automatic) | `inject-standards.md@e892e61` |
| Product `mission.md` / `tech-stack.md` | P7 | partly (kept, touched rarely: nixos_config chores only; planner yes) | `plan-product.md@e892e61` |
| Roadmap with checkbox status, ticked after each spec (v1/v2) | P1, P7 | partly (kinetic and planner by hand; stale in dogfood, AWSCostMonitor, langlets, nixos_config, go-collections) | `instructions/execute-tasks.md@5c48261` 392-414; `update-roadmap.md@v2.1.1` |
| `decisions.md` log with DEC ids and superseded status (v1) | P6 | no (removed by the author in v1.4.1; fossilised in nixos_config and dogfood) | `CHANGELOG.md@e892e61` 228-230 |
| Dated spec folders (`spec.md`/`tasks.md` v1/v2; `plan/shape/standards/references` v3) | P9, P11, P6 | partly (planner 215, begbot 24 then stopped; kinetic flags them "might be outdated") | `shape-spec.md@e892e61`; kinetic 82f014c |
| `tasks.md` checkbox status, ⚠️ blocked after 3 attempts (v1/v2) | P1, P10 | partly (accurate in kinetic; 0/56, 25/52, 0/38, 0/25 for shipped or superseded work elsewhere) | `execute-tasks.md@5c48261` 284-305 |
| Out-of-scope section in spec (v1/v2) | P3 | partly (kinetic points it at roadmap items; not in v3 template) | `create-spec.md@5c48261` line 282; kinetic `2025-10-30-commands-via-mqtt/spec.md` |
| Recaps after each spec (v1.4.x) | P11, P1 | unknown (213 files from only 3 repositories in search hits; removed in v2) | `post-execution-tasks.md@efbf9f5` 135-167 |
| Verification subagents and reports (v2) | P10 | no (removed by the author in 2.1 and 3.0) | `CHANGELOG.md@e892e61` 125-133 |
| Task groups with dependencies plus `orchestrate-tasks` (v2) | P9 | no (retired in v3) | `create-tasks-list.md@v2.1.1`; `CHANGELOG.md` line 41 |
| `/shape-spec` in plan mode with product alignment question (v3) | P7, P10 | partly (planner, begbot; #325 reports plan mode skipping the save) | `shape-spec.md@e892e61` lines 75-90 |
| Profiles plus sync-to-profile across projects | P4 | unknown (no adopter evidence found) | `scripts/sync-to-profile.sh@e892e61` |

## Open questions and thin evidence

- **The sample is small and skewed.** Eleven adopters is small. Code-search ordering decides which repositories are seen, and the counts are of files. In the v3 sample, the first 100 hits are 100 distinct repositories, so they show breadth but not depth. Recaps (213 files) come from only 3 repositories.
- **"Abandoned" is a git-history inference.** Adopters may run `/inject-standards` without leaving any trace in git (exam.one and claudy gitignore or never commit `.claude/`). "Unused" is inferred from untouched files and missing references.
- **One strong positive case, at a cost.** lraulin/planner is the only strong positive case for status-against-intent, and it is studied only through the API. It is 4.5 months old and its 1,549-line roadmap is itself a sprawl risk. Whether its per-spec `standards.md` copies diverge from live standards was not checked.
- **Unexplained removals.** I found no statement explaining why recaps disappeared in v2.0 or why `analyze-product` was dropped (Discussion #284 is unanswered).
- **Docs not studied.** The author's docs site and video walkthroughs hold most of the method's guidance. Only the landing page was fetched, and it makes no measurable claims.
- **The v3 default-profile path.** The likely bug (default profile standards at `profiles/default/global/` rather than `profiles/default/standards/`) was read from code and not executed.
- **Leads not followed.** fromtheoutfit/redline (100+ standards commits), tony-97/idat-sync, RichardKnop/minisql (58 stars; 12 standards commits over 2026-03 to 2026-05), and the 3 repositories holding all recap hits.
