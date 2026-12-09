# Conductor (Gemini CLI extension)

A Google-maintained prompt package (first a Gemini CLI extension, now an "agent plugin" of six skills) that writes project context files (`product.md`, `product-guidelines.md`, `tech-stack.md`, `workflow.md`, style guides) plus a `tracks.md` ledger of units of work, each with its own `spec.md`, `plan.md` and `metadata.json`, and drives the agent through setup, new-track, implement, review, status and revert.

## Studied

- Main repository: https://github.com/gemini-cli-extensions/conductor, cloned at HEAD `6e8f9a8` (2026-09-01, "Merge pull request #182 from anguillanneuf/patch-1"). Date of study 2026-12-09. No commits since 2026-09-01 (repo API `pushed_at` 2026-09-01T22:58:24Z).
- Size and age: 133 commits (`git rev-list --count HEAD`), first commit `e915222` 2025-12-17. Repo API on 2026-12-09: 3,865 stars, 308 forks, created 2025-12-17. Seven releases, v0.1.0 (2025-12-18) to conductor-v0.4.1 (2026-03-11) (https://github.com/gemini-cli-extensions/conductor/releases). No release after the July 2026 move to a plugin. `VERSION` holds `0.3.0` at HEAD, which conflicts with the 0.4.1 tag.
- Authors (`git shortlog -sn HEAD`): Moisés Gana Obregón 39, Mahima Shanware 26+5, Sherzat Aitbayev 23+10, xbotter 7, google-conductor-bot 5. This differs a little from the scouting lead (40/33/31), which merged author aliases differently. README credits Keith Ballinger's earlier `.conductor` project (https://github.com/keithballinger/.conductor, created 2025-09-12) "as the groundwork".
- Files read in full at `6e8f9a8`: README.md, skills/conductor-{setup,new-track,implement,review,status,revert}/SKILL.md, skills/conductor-setup/assets/workflow.md, skills/conductor-setup/scripts/resume.py, rules/conductor_antigravity.md, and part of assets/catalog.md. Also read at earlier tags: `v0.1.0:GEMINI.md`, `conductor-v0.4.1:GEMINI.md`, `conductor-v0.4.1:CHANGELOG.md`, `conductor-v0.4.1:commands/conductor/implement.toml` (grep), `v0.1.0:templates/workflow.md` (grep).
- Issues: 94 issues in total (GraphQL `repo:gemini-cli-extensions/conductor is:issue`). I sampled the 40 most-commented (`sort:comments-desc`; the top issue has only 6 comments) and ran keyword searches for stale, drift, outdated, overhead, "too many", abandon, context, tokens, "out of sync", tracks.md, archive, parallel, "merge conflict" and "update the plan". Read with comments: #11, #12, #13, #16, #30, #31, #34, #43, #55, #59, #66, #72, #74, #88, #97, #103, #129, #136, #149, #159, #168, #176, #189.
- Adopters checked in depth (blobless clones; history from `git log`, contents from `git show HEAD:`): flutter/cocoon, tutur3u/platform, educelab/volume-cartographer, digitalpalidictionary/dpd-db, dora-team/dora.dev, karlkauc/FreeXmlToolkit, RapidAI/MaClaw, derailed-dash/rickbot-adk, takoeight0821/malgo, JustLookAtNow/pt_mate, salmanbappi/AniZen, jarredb9/finger-lakes-app-57, edithatogo/voiage, Escherbridge/fractalengine (14). I also took an 80-repository sample through the REST commits API (method under Adoption).
- Helper scripts, all outside the clones, in /tmp/claude-1000/s/562493055157/scratchpad/tools-methods/conductor/:
  - `profile.sh`: first and last commit touching `conductor/`, versus all commits.
  - `monthly.sh`: commits per month touching `conductor/`, over all commits.
  - `plans.sh`: counts `[x]`/`[~]`/`[ ]` lines in every `plan.md` at HEAD and reads `metadata.json` status.
  - `cs.sh`: code search with retry.
  - `issue.sh`: issue reader.
  - Data files: `tracks_hits.tsv`, `repo_meta.tsv`, `sample80_last.tsv`.

## What it prescribes

Artefacts (paths as written into adopters; templates and protocols in `skills/` at `6e8f9a8`):
- `conductor/product.md`: vision, users, goals and features. Written at setup through an interview ("Interactive", at most 4 questions) or "Autogenerate". In brownfield projects it is inferred from a "read-only scan" (skills/conductor-setup/SKILL.md:84-92, 106-117).
- `conductor/product-guidelines.md`: prose style, brand and UX principles. To change it later, the track's spec must "explicitly describe" a branding change (conductor-implement/SKILL.md:120-124).
- `conductor/tech-stack.md`: languages, frameworks and database. The workflow says changes "must be documented in `tech-stack.md` *before* implementation" with a "dated note explaining the change" (assets/workflow.md:6-7, 54-59).
- `conductor/workflow.md`: copied from a 442-line template (assets/workflow.md). It contains:
  - a strict TDD loop per task: mark `[~]`, red, green, refactor, >80% coverage, commit;
  - a `git notes` task summary on each commit, and the 7-character SHA appended to the plan line;
  - a "Phase Completion Verification and Checkpointing Protocol": test every changed file, run the suite, write a manual verification plan, "PAUSE and await the user's response", attach a git-note verification report, and add `[checkpoint: <sha>]` to the phase heading (workflow.md:113-217);
  - Quality Gates, a Definition of Done, and Emergency, Deployment and "Continuous Improvement" sections.
- `conductor/code_styleguides/*.md`: copied from 10 bundled guides (cpp, csharp, dart, general, go, html-css, javascript, python, ruby, typescript). "You MUST ONLY propose and copy guides from `assets/code_styleguides/`" (conductor-setup/SKILL.md:146-148). Review treats them as "the **Law**. Violations here are **High** severity" (conductor-review/SKILL.md:70).
- `conductor/index.md`: the "Handshake", "the **Single Source of Truth** for all tools", linking the context files and later the tracks registry and directory (conductor-setup/SKILL.md:196-226; new-track:164-168).
- `conductor/tracks.md`: the "Tracks Registry". new-track appends `- [ ] **Track: <desc>** *Link: [...]*` (new-track/SKILL.md:158-162). implement sets `[~]` before work and `[x]` after, committing each change (implement/SKILL.md:70-72, 87-89). status also parses the legacy `## [ ] Track:` format (status/SKILL.md:50).
- `conductor/tracks/<shortname_YYYYMMDD>/`, one per track:
  - `spec.md`: "Overview, Functional Requirements, Non-Functional Requirements (if any), Acceptance Criteria, and Out of Scope" (new-track:84);
  - `plan.md`: phases, tasks and sub-tasks with `[ ]` markers; the plan "MUST strictly follow the methodology defined in the **Workflow**", and when the workflow defines verification, each phase ends with a "Phase Verification & Checkpoint" meta-task (new-track:97-105);
  - `metadata.json`: id, type, status "new" and timestamps;
  - `index.md`: links to the files above.
- `conductor/archive/<track_id>/`: completed tracks moved here by the review skill's "Track Cleanup" (Archive, Delete or Skip; review/SKILL.md:191-211). Before the plugin rewrite this step was in implement (conductor-v0.4.1:commands/conductor/implement.toml:176-213).
- Optional `.agents/skills/<name>/SKILL.md`: third-party skills that setup and new-track offer to install with `curl` from a catalog of Firebase/GCP skills (assets/catalog.md; setup:167-194).

Commands and loop (README.md at `6e8f9a8`):
- `conductor-setup`, once per project.
- Per track: `conductor-new-track` (interview to spec, approve; generate plan, approve; write artefacts; commit `chore(conductor): initialize track`), then `conductor-implement` (pick the first incomplete track and run the workflow per task).
- When the track is complete, implement runs "Synchronize Project Documentation": it proposes diffs to product.md, tech-stack.md and product-guidelines.md, edited "Only after receiving explicit user confirmation" (implement:94-127). It then offers `conductor-review`.
- review: diffs the recorded commit range and checks "Intent Verification: Does the code actually implement what the `plan.md` (and `spec.md` if available) asked for?" (review:97). It runs tests, writes a fixed report format, and can apply fixes as an appended `## Phase: Review Fixes` (review:157-189).
- `conductor-status` computes phases, tasks and percentage from the plans when invoked; nothing is stored (status:42-71).
- `conductor-revert` maps a track, phase or task to commits through the SHAs in plan.md and `git log` of the registry, and handles "Ghost" commits from rewritten history (revert:38-124).

Roles: each skill casts the agent as "Conductor Architect / Planner / Implementer". The human approves every drafted document and every phase checkpoint. Questions must be single- or multiple-choice with a "(Recommended)" option and asked "strictly one at a time" in text chat (setup:19-28).

In its own words: "By treating context as a managed artifact alongside your code, you transform your repository into a single source of truth that drives every agent interaction with deep, persistent project awareness" (README.md:13-16). "Measure twice, code once." (README.md:3). Workflow principle 1: "**The Plan is the Source of Truth:** All work must be tracked in `plan.md`" (workflow.md:5).

## Problems it addresses

- **P1** (where things stand): the main claim. Every track has a `[ ]/[~]/[x]` line in tracks.md, each task a marker plus commit SHA, each phase a `[checkpoint: sha]`, and `status` totals them. It works while one person runs one track end to end: in tutur3u, 34 of 67 commits touching `conductor/` are `conductor(plan): Mark task/phase/track ...` and 40 start with `conductor` (`git log --format=%s -- conductor | grep -c`). Once people stop running the commands, the ledger silently stops being true (see adopters). `metadata.json` status is almost never updated (feature request #103).
- **P7** (intent): product.md and spec.md hold intent. review's "Intent Verification" and the phase manual-verification plan, which "analyze `product.md`, `product-guidelines.md`, and `plan.md` to determine the user-facing goals" (workflow.md:154-158), are the checks. Both are per track and run only at the end of a phase or track. Nothing checks the product as a whole against product.md. An open issue asks for a spec-kit-style `converge` loop because "Task checkbox completion `[x]` is not evidence" (https://github.com/gemini-cli-extensions/conductor/issues/189, 2026-10-29, no maintainer reply).
- **P6** (decisions): tech-stack.md with "dated note" deviations, plus git notes per task. There is no decision log. Settled questions live in each track's spec, which later tracks do not read; new-track reads only product, tech-stack and workflow (new-track:35-38, 49).
- **P8** (doc/code drift): implement's "Synchronize Project Documentation" step after each completed track. In adopters the context files drift anyway and are repaired by later repository-wide sweeps (two of the three below carry Claude trailers), not by this step (cocoon `2fa2fb18`, FreeXmlToolkit `703253e1`, malgo `7c79dd5b`; see table).
- **P10** (trust and gates): TDD and coverage gates, phase manual verification with an explicit pause, review with fixed severity levels, git-note audit trail. In practice the agent ticks the manual-verification task itself: "I've noticed conductor has stopped asking me to verify the state of the world and just marking this as done" and "Skipping manual validation since I've written such expansive tests!" (https://github.com/gemini-cli-extensions/conductor/issues/30, open).
- **P9** (sizing and hand-out): a track is "a high-level unit of work (like a feature or bug fix)" (`819dcc9` 2025-12-23), split into phases and tasks. The method is serial: one working directory, first incomplete track. Parallel tracks and worktrees remain a maintainer proposal (https://github.com/gemini-cli-extensions/conductor/issues/55, open) and a community fork (#66). Long tracks overflow context: "I often have to stop and restart the CLI when working on long tracks" (https://github.com/gemini-cli-extensions/conductor/issues/74, open).
- **P12** (one place to look): index.md as the "Handshake" and tracks.md as the registry are meant to be the one entry point. Each track still adds 4 files. Archiving is inconsistent (https://github.com/gemini-cli-extensions/conductor/issues/34).
- **P3** (deferred items): only the spec's "Out of Scope" section. There is no backlog or follow-up file; status reports "Blockers" only if "explicitly marked" in a plan.
- **P2** (fix returns): `revert` by logical unit, and review's appended "Review Fixes" phase. These give a fix an address in the plan but do not prevent regressions.
- **P4** (instruction growth): not addressed for the user's repository. workflow.md is a 442-line instruction file copied into every project. The method's own prompts grew (below).
- **P5, P11**: not addressed. P11 is indirectly worsened by ceremony: one task makes two commits plus notes (#97 asks how to get one commit per feature).

## How it changed over time

- 2025-09-12: Keith Ballinger's `.conductor` repository created (repo API). It is the acknowledged groundwork.
- 2025-12-16/17: `f0b2783` "add task clean up after finishing implement"; initial commit `e915222`. Same day: `dd57f50` "standardize conductor directory path by removing leading dot" (`.conductor` to `conductor`) and `4915580` "rename project-level `plan.md` to `tracks.md`". This rename is where the ledger got its name. Issue #13 asked to return to `.conductor`. The maintainer answered that "these files are designed for project-level team collaboration and are intended to be committed" (https://github.com/gemini-cli-extensions/conductor/issues/13).
- 2025-12-18: v0.1.0, with 5 Gemini CLI commands (TOML prompts: setup 418 lines, implement 170, newTrack 141, revert 123, status 56), templates/workflow.md 333 lines, a 3-line GEMINI.md, and a setup prompt that said "ALWAYS select the "flash" model". Same day, `1e60e8a` "Enhance project analysis protocol to avoid excessive token consumption" (#6) answered https://github.com/gemini-cli-extensions/conductor/issues/11: setup crashed at the 1,048,576-token limit by listing `node_modules`. The fix is the "Efficient Scan" rules still in setup:87-92.
- 2025-12-22: v0.1.1. 2025-12-23: track definition clarified (`819dcc9`, after #14).
- 2026-01-03/05: track completion and doc sync committed automatically (`e3630ac`, after #16: "I still have a few uncommitted files"); commit messages moved to Conventional Commits (`dd1cd1c`); checkbox format standardised (`84634e7`, after #42).
- 2026-01-06/10: `index.md` files and a "Universal File Resolution Protocol" (`cbd24d2`, `fe902f3`, `caeb814`). GEMINI.md grew from 3 to 41 lines to hold it. Released as conductor-v0.2.0 on 2026-01-14.
- 2026-01-26: `/conductor:review` added (`d6e382a`). 2026-02-09: review commits its fixes and appends them to the plan (`c26980a`). v0.3.0 2026-02-12.
- 2026-02-09/23: prompts migrated to the `ask_user` tool (`d635257`, `e71e8e0`). 2026-02-17 to 03-10: Gemini CLI "Plan Mode" integration and `policies/conductor.toml` (`923ef57`, `e0fbc72`, `5cf078c`). Before that, 2026-02-19 `3bc0f18` had added "a warning note to avoid using built-in Plan Mode". Plan Mode then caused the path-flattening bug that overwrote `conductor/index.md` (https://github.com/gemini-cli-extensions/conductor/issues/159, open).
- 2026-02-27: reversal. The `setup_state.json` state file was replaced by "shallow artifact inference" (`68a2a2c`). The reason given in https://github.com/gemini-cli-extensions/conductor/issues/136: the JSON "is deleted or out of sync" and "wastes tokens". (Adopters that set up earlier still carry `setup_state.json`: cocoon, tutur3u, MaClaw, FreeXmlToolkit.) 2026-03-04: the "flash" model constraint removed (`9c3c7de`). 2026-03-05: "remove redundant ... announcements" (`9ee32d4`, `1a01797`), a small trim of chatter. v0.4.0/0.4.1 2026-03-10/11, the last release.
- 2026-03-18: skills catalog with `curl` installation of Firebase/GCP skills (`080a369`, #144).
- 2026-07-14: rewrite into an "agent plugin" (`abab7c2`):
  - all `commands/*.toml`, `gemini-extension.json`, `policies/` and the release-please workflow deleted;
  - six `skills/*/SKILL.md` added, plus `rules/conductor_antigravity.md`, `.claude-plugin/marketplace.json` and `resume.py`;
  - `8f5c612` "remove CHANGELOG.md and GEMINI.md".
  The Universal File Resolution Protocol text went with GEMINI.md; each skill now repeats a short "Handshake" preamble. Track cleanup moved from implement to review. The setup wizard's own "propose initial track" step became a handoff to new-track.
  Context for the rewrite: Gemini CLI's consumer sunset in favour of Antigravity (https://github.com/gemini-cli-extensions/conductor/issues/168). A user complained that "conductor doesnt appear anymore as Gemini CLI extension" and that enterprise Gemini CLI is still supported (https://github.com/gemini-cli-extensions/conductor/issues/176). The maintainer's answer (2026-08-19): the old extension "is still preserved via the Github releases".
- 2026-07-20 to 09-01: style guide for Ruby (`88d8681`), curl fence fix (`710e0e5`), catalog URL fix (`6925086`). Nothing since.
- Prompt size: at v0.1.0, 908 lines of command prompts plus a 333-line workflow template. At conductor-v0.4.1, 1,353 lines plus 333 plus GEMINI.md 41. At HEAD, 974 lines of SKILL.md plus a 442-line workflow template and a 148-line catalog: 91,944 bytes in skills, the workflow and the catalog (`wc -c`). The README warns: "This can lead to increased token consumption, especially in larger projects" (README.md "Note on Token Consumption").
- What did not change: the artefact set (product, guidelines, tech-stack, workflow, tracks.md, tracks/<id>/{spec,plan,metadata,index}) is the same from v0.2.0 to HEAD. None of the open issues on ledger staleness (#34, #103), auto-ticked verification (#30), plan editing (#12, #149), context bloat (#74) or parallelism (#55) led to a protocol change I could find in the log.

## Adoption in real repositories

Code-search counts (GitHub REST `search/code`, 2026-12-09). They count files, not repositories, and are estimates. The directory name `conductor` is generic: other tools are also called Conductor (conductor.build, mentioned in #13; a `fcoury/conductor` credited by kamma). Some hits are Conductor forks or ports with different layouts, for example volume-cartographer's variant below. Quoted searches ignore punctuation, so the status counts match the words, not exact JSON.

| Query | Files |
|---|---|
| `path:conductor filename:tracks.md` | 963 (matches the scouting lead; paging gave 934 hits in 928 distinct repositories) |
| `path:conductor filename:product-guidelines.md` | 1,110 |
| `path:conductor filename:product.md` | 1,159 |
| `path:conductor filename:tech-stack.md` | 1,016 |
| `path:conductor/tracks filename:plan.md` | 4,984 |
| `path:conductor/tracks filename:metadata.json` | 4,616 |
| `path:conductor/archive filename:spec.md` | 4,360 |
| `path:conductor filename:workflow.md "The Plan is the Source of Truth"` | 264 |
| `"Tracks Registry" path:conductor` | 434 |
| `path:conductor filename:tracks.md "Tracks Registry"` | 191 |
| `path:conductor filename:index.md "Project Context"` | 187 |
| `path:conductor filename:setup_state.json` | 389 (artefact of pre-2026-02-27 setups) |
| `"current_question" path:conductor filename:setup_state.json` | 30 (variant setup state, as in volume-cartographer) |
| `path:conductor/archive filename:metadata.json "status" "new"` | 2,372 |
| `... "status" "completed"` | 1,054 |
| `... "status" "complete"` | 119 |
| `... "status" "archived"` | 69 |
| `filename:GEMINI.md "conductor/tracks.md"` | 43 |

Sample of 80. I took the 80 largest non-fork repositories with at least 300 commits from the 928 (GraphQL `history.totalCount`) and used REST `commits?path=conductor` for each.
- Median number of commits touching `conductor/` was 19 (p25 5, p75 95; capped at 100).
- 31 of 80 had a commit touching `conductor/` in the last 3 months (since 2026-09-09), and 43 of 80 in the last 6 months.
- Month of the last such commit: 2025-12: 2; 2026-01: 6; 02: 8; 03: 7; 04: 4; 05: 9; 06: 5; 07: 4; 08: 2; 09: 4; 10: 3; 11: 16; 12: 10.
- 36 of 80 had their last conductor commit within about a month of their last commit overall.
- Caveat: a touch can be a repository-wide sweep or tooling migration rather than use of the method (cocoon, tutur3u, malgo below).

Adopters checked in depth (counts from `profile.sh`; "C/all" is commits touching `conductor/` over all commits since the first one):

| Repository | Size, age | Conductor added | C/all | Last touch vs last commit | Status | What the artefacts look like |
|---|---|---|---|---|---|---|
| flutter/cocoon | 4,614 commits, since 2016 | `7599cfc1` 2026-02-04 "Gemini CLI Conductor setup (#4939)" by jtmcdole, with two example archives | 22/253 | `2fa2fb18` 2026-12-07 (a doc-fix sweep) vs 2026-12-09 | Dropped after 2026-03-25 | 21 of 22 commits are Feb–Mar 2026, mostly by one engineer (Dmitry Grand), who kept committing to the repo through Dec 2026 without touching `conductor/` (e.g. `9e902fe9` 2026-12-08). 15 tracks archived. The one live track has been `[~]` since 2026-02-05: Phase 1 done (11 `[x]`), 30 tasks `[ ]`, and no `dashboard/lib/state/merge_queue.dart` at HEAD. 2 archived plans still have open tasks (`refactor_presubmit_state` 6/1/6, `unified_checkrun` 33/0/4). All 16 `metadata.json` say `"status": "new"`. The Dec sweep fixed `tech-stack.md` ("said ... `package:neat_cache`, but it is built on `package:redis`") and workflow DoD ("required a git note ... but the workflow records it in the commit message"). In PR review, zanderso asked of the copied dart.md: "How many copies of this do we have flying around?" (https://github.com/flutter/cocoon/pull/4939). |
| tutur3u/platform | 34,397 commits, since 2022 | `d900cdbcaf` 2025-12-20 | 67/22,042 | `2b3c9ddce2` 2026-11-07 (Biome to Oxc tooling migration edited tech-stack.md) vs 2026-12-09 | Dropped after 2026-01-20 | 62 commits in Dec 2025, then 3, 1, 0... One developer (Võ Hoàng Phúc) made 3,533 more commits after 2026-02-13 with no conductor touches. The `workforce` track is `[~]` with 0 `[x]`/1 `[~]`/21 `[ ]`, but `19d4f272e9` (2026-01-07, "Introduce workforce management and payroll system", +1,925 lines) shipped the feature and touched only its metadata.json. `foundapack_lone_wolf_footer` is `[x]` in tracks.md with 5 tasks open. Mixed `## [x]` and `- [x]` formats, broken `./conductor/tracks/` links, and runs of blank lines in tracks.md. All 8 metadata say "new". |
| educelab/volume-cartographer | 3,051 commits, since 2013 | `9b59fb0` 2026-03-20, Co-Authored-By Claude Sonnet 4.6, 1,224 lines, 4 tracks linked to issues #132–#135 | 3/13 | `1b161a7` 2026-12-04 = last commit | Planning only | Inferred: a Claude Code port, not the official extension (`/conductor:new-track`, `setup_state.json` with `answers`, metadata with phase/task counts and `github_issue`). tracks.md was rewritten as a table plus a "Dependency Order" tree. All 5 tracks `[ ]` with 0 tasks ticked (25–39 open each); issues #132–#135 open. Later commits added research to a spec (`7aa55ad`) and a new track (`1b161a7`). Used as a design and backlog store, not an execution ledger. |
| digitalpalidictionary/dpd-db | 4,958 commits, since 2023 | `f29d761f` 2025-12-25 | 89/1,974 | `569103a2` 2026-11-21 vs 2026-12-09 | Replaced | Steady use Dec–Mar (6, 35, 27, 19 per month), then only two isolated touches (Sep and Nov 2026). Same author `bdhrs` began `kamma/` (`e055731f` 2026-04-03 "kamma: init"; 318 commits since). His published fork, https://github.com/bdhrs/kamma, keeps "The Plan is the Source of Truth" (kamma/workflow.md:5) and adds review in a fresh session, a finalize step, `lessons.md`, handoff and loop threads. AGENTS.md@HEAD keeps only `conductor/product.md` and `tech-stack.md` as "Detailed specs". tracks.md is left with a `[~]` and two `[ ]` tracks from Feb–Mar 2026. One link points to `./tracks/flet_1.0_20260208/`, but the directory is `flet_1_0_migration_20260217`. |
| dora-team/dora.dev | 2,482 commits, since 2022 | `4b72745` 2026-01-12 by nathenharvey | 74/322 | `a43e1a5` 2026-03-14 vs 2026-11-18 | Dropped | 73 commits in Jan 2026: two tracks done and archived; metadata correctly says "archived". The last touch is a loose plan file `conductor/refactor-roi-calculator-svelte5.md` outside the track structure, with no ledger entry. |
| karlkauc/FreeXmlToolkit | 3,533 commits, since 2021 | `ec88bb96` 2025-12-21 | 36/2,393 | `0b99383d` 2026-11-20 (dependency version refs) vs 2026-12-09 | Dropped after 2026-03-01 | Full loop used, including review (`28f4409c` "Apply review suggestions for track 'refactoring_20260301'") and archive (`44844efb`). Archived `large_file_perf` plan has 4 open tasks; metadata "new". Later `703253e1` (2026-10-12, Claude Opus 5.5) "refresh stale planning documents to the current stack" corrected product.md and tech-stack.md. CLAUDE.md, `.claude` and `rework_*.md` now sit beside `conductor/`. |
| RapidAI/MaClaw | 3,345 commits, since 2025-12 | `61b61e4e` 2025-12-28 | 47/3,255 | `3db89e9e` 2026-06-05 vs 2026-12-09 | Dropped after 2026-01 | 28 then 18 commits, then 0 except one refactor edit. Ledger mixes active and archived links; `aicoder` track 16/0/4; all 6 metadata "new". 1,785 commits in Oct–Nov 2026 with no conductor touch. |
| derailed-dash/rickbot-adk | 677 commits, since 2025-07 | `3688c2f` 2025-12-23 | 147/458 | `2abf011` 2026-02-07 vs 2026-06-30 | Used until the project went quiet | Heaviest relative use (73/181, 55/160, 19/110 per month). 12 tracks archived. 3 archived plans keep 1–3 open tasks. 12 of 13 metadata "new", 1 "not_started", though all are archived. The last touch is "Resolve conflict in plan.md by keeping latest phase progress". The author filed #34 on inconsistent archiving. |
| takoeight0821/malgo | 3,554 commits, since 2016 | `013df933` 2026-05-03 (#326) | 4/116 | `7c79dd5b` 2026-09-26 "correct stale perf-baseline and tech-stack comments" | One track only | A single bug-fix track, completed, metadata "completed". Later touches are a language-implementation swap (`bf7c682f`) and a stale-doc fix. |
| JustLookAtNow/pt_mate | 991 commits, 521 stars | `037255c` 2026-01-26 | 2/509 | `894d4da` 2026-02-07 vs 2026-12-02 | Dropped | `894d4da` added the `gazelle_adapter` track and shipped `lib/services/api/gazelle_adapter.dart` (+459 lines) in the same commit. The plan stays 0/0/24 and the ledger `[ ]`. |
| salmanbappi/AniZen | 4,022 commits, since 2026-01 | `af071df40` 2026-01-30 | 13/3,885 | `19d3812a5` 2026-03-27 vs 2026-12-08 | Dropped | Free-form adaptation: a table registry with "✅ Completed". Two tracks lack the spec.md the table links to. |
| jarredb9/finger-lakes-app-57 | 3,324 commits, since 2025-08 | `759b564` 2026-03-02 | 920/2,028 | `0b613ba` 2026-11-17 = last commit | Sustained, heavily adapted | Monthly share 35–52% (e.g. Sep 229/439, Oct 219/456). tracks.md became a 38-row table with invented statuses ("Archived (OBE, #48)" for overtaken by events, linked to issues). `9cd0a42` 2026-06-01 "chore: remove archived conductor docs"; HEAD has 4 archive dirs while the ledger links 38, so most links are dead. `conductor/docs/implement-prompt.md` (`3e7df72` 2026-09-09) splits each task into a "Research & Plan (Session 1)" and an "Implementation (Session 2 — Fresh Session)" "to prevent context blowup". |
| edithatogo/voiage | 1,156 commits, since 2025-07 | `d5aa690` 2026-04-11 | 544/1,036 | `3babfda` 2026-12-05 = last commit | Sustained, grown into its own system | 2,388 files under `conductor/` (994 in one track); 176 archived tracks; tracks.md 1,192 lines. Added reconciliation-YYYYMMDD.md, owner decision JSON, a panel-gate policy and a single-maintainer review policy, plus `scripts/normalize_conductor_registry.py` and tests. `conductor/registry-normalization-audit.json` records a "bundled conductor skill validator" baseline of 223 errors, including 48 "Completed track still has pending or in-progress tasks" and 34 invalid metadata statuses (`acd23a3` 2026-07-27 "normalize historical registry"). The ledger still shows `[x] ... [completed: 2026-11-24]` above "Status: in progress". |
| Escherbridge/fractalengine | 1,673 commits, since 2026-03 | `c099b7b` 2026-03-21 (first commit of the repo) | 613/1,673 | `7122f1e` 2026-11-20 = last commit | Sustained, grown into its own system | 51 track dirs; tracks.md 565 lines, "Live board". Made `metadata.json` "the machine source of truth for status" with 9 statuses, including `implemented_pending_inapp_verify`, `blocked_on_ratification` and `off_strategy`. Added `doneness-ledger.md`, `roadmap.md`, `RUNBOOK.md` and `accountability-log.md`. Commits co-authored by Claude Fable/Opus/Haiku (177/171/130 trailers in conductor commits). |

## What happens in use

- Short life is the common pattern. In 10 of the 14 adopters, conductor commits concentrate in one to three months between Dec 2025 and Mar 2026, then stop while the repository stays active: cocoon, tutur3u, dpd-db, dora.dev, FreeXmlToolkit, MaClaw, pt_mate, AniZen; rickbot-adk and malgo with caveats. Inferred: the method is used for a burst of feature work by one person and is not carried by a team. In cocoon, the engineer who wrote 18 of the 22 conductor commits kept committing for about eight more months without it.
- After people stop using it, the artefacts stay in the repository and lie:
  - in-flight tracks remain `[~]` (cocoon since 2026-02-05; tutur3u workforce; dpd-db updater);
  - shipped work stays `[ ]` (tutur3u workforce, pt_mate gazelle);
  - `[x]` tracks keep open tasks (tutur3u, FreeXmlToolkit, cocoon archive, rickbot-adk).
  Nothing in the method notices. `status` reads the same checkboxes, and nothing runs it on a schedule.
- `metadata.json` status is the first part to die. It was "new" in 47 of the 57 metadata files I read across 10 adopters (cocoon 16/16, tutur3u 8/8, MaClaw 6/6, FreeXmlToolkit 3/3, rickbot-adk 12/13, pt_mate 2/2). The other 10: volume-cartographer 5 "pending" (its own variant), dora.dev 2 "archived", malgo and AniZen 1 "completed" each, rickbot-adk 1 "not_started". This is from `plans.sh`. Code search shows the same skew in archives: about 2,372 "new" against about 1,054 "completed". The skills give no instruction to update it after creation (implement updates tracks.md only), and #103 asks for automatic `updated_at`.
- The context files survive but are kept current by sweeps, not by the method's sync step. Cocoon (Dec 2026), FreeXmlToolkit (Oct 2026), malgo (Sep 2026) and tutur3u (Nov 2026) all corrected `tech-stack.md` or `product.md` in later repository-wide passes (FreeXmlToolkit and malgo with Claude Opus 5.5 trailers). dpd-db kept product.md and tech-stack.md as the only Conductor files its AGENTS.md still points to. Of the whole method, the product and tech context files are what most reliably outlives the tracks.
- Sustained users grow the method into something else:
  - they add statuses beyond `[ ]/[~]/[x]` ("OBE", `implemented_pending_inapp_verify`, `blocked_on_ratification`);
  - they add dependency graphs (volume-cartographer) and issue links (volume-cartographer, finger-lakes, voiage);
  - they add audit documents that re-check checkboxes against code (fractalengine doneness-ledger: "Three auditors checked every plan checkbox against the tree ... It un-ticked 4 over-claims"; voiage validator, 223 errors);
  - they split implement into fresh sessions (finger-lakes).
  Inferred: the ledger is valuable enough to keep, but the people who keep it stop trusting its checkboxes and build a verification layer on top.
- The archive is not stable. One adopter deleted archived tracks wholesale (finger-lakes `9cd0a42`), leaving the ledger's links dead. Others mix archived and live links in one file (MaClaw, rickbot-adk, dora.dev). #34 reports that archive behaviour varies "even within a single workspace", and #72 that `mv` leaves deletions unstaged.
- Replacement: dpd-db replaced Conductor with its author's own fork (kamma). That fork kept plan.md as source of truth and added what Conductor lacks: a review step meant for a different session or tool, a lessons file, handoff and loop modes. One of its lessons is "ticked checkboxes are not proof the edit landed" (kamma/lessons.md@dpd-db HEAD, entry 2026-06-28). Another is "When a spec/plan diverges intentionally during implementation ... update plan.md to reflect what was actually built" (entry 2026-04-28). FreeXmlToolkit and finger-lakes run Conductor side by side with CLAUDE.md/AGENTS.md and their own prompt files.
- Workflow strictness is loosened per project: coverage raised to >95% in cocoon, TDD made "Strict" but simplified in volume-cartographer, git notes dropped from cocoon's DoD (`2fa2fb18`). Granular commits are resisted: #97 asks for "one commit instead of a stack of every step", and maintainers point to customising workflow.md.

## Intent and status: the hypothesis

- Does it write down high-level wishes? Yes. product.md (vision, users, goals, features) and product-guidelines.md hold the owner's wishes. Each track's spec.md holds the wishes for one change, with Acceptance Criteria and Out of Scope.
- Does it investigate where the product fits or does not? Only per track and only at the end. Phase verification asks the human to confirm user-facing goals derived from product.md and plan.md. review checks "Plan Compliance: Yes/No/Partial". implement's sync step updates product.md when a track "significantly impacts the description of the product". No step audits the existing product against product.md. Brownfield setup infers product.md from the code, which records what the product is rather than checking it against what the owner wants.
- Does it produce checklists showing where things stand? Yes, but the checklists are of planned work (tracks and tasks), not of wishes. tracks.md and plan.md are the "where things stand" artefact, and `status` turns them into a percentage. In adopters the checklists are reliable only while the commands run, and diverge silently afterwards (see What happens in use).
- How well it works in adopters: the heaviest users built exactly the missing piece of the hypothesis themselves.
  - fractalengine's doneness ledger classifies every remaining item (agent-doable, needs ratification, user-gated) and re-verifies ticks against code and commits.
  - voiage wrote a validator and normalisation script and keeps dated reconciliation documents.
  - kamma's lessons record that ticks are not evidence.
  Conductor provides the intent files and the task checklists; the step from "investigate each wish against the product" to "checklist of where it stands" is left to the adopter.

## Costs, limits, and where it does not apply

- Files:
  - 6 context files plus 1–10 style guides at setup;
  - 4 files per track (spec, plan, metadata, index);
  - a shared tracks.md that every track edits;
  - in adopters: 29–163 files under `conductor/` for moderate users, 2,388 in voiage.
  - plan files get merge conflicts: rickbot-adk `2abf011` "Resolve conflict in plan.md by keeping latest phase progress" (a track's plan.md).
- Ceremony per change: three approvals before code (spec, plan, skills), one-at-a-time questions, two commits plus a git note per task, a manual verification pause per phase, sync and review prompts at the end. Users report loops and friction: #31 "Death Loop Near End of Conductor Track", #43 "Constant git status checks ... stuck in a loop", #59 "Memory Eraser Button".
- Context and tokens:
  - About 92 KB of skill text, workflow and catalog across the commands (`wc -c` at `6e8f9a8`).
  - Each command reads index.md, product, tech-stack and workflow.md (a 442-line file) before working.
  - The README warns of "increased token consumption".
  - Setup on large repositories hit the 1M-token limit (#11).
  - Long tracks overflow context (#74, and finger-lakes' fresh-session prompt).
- Drift risk: high, and nothing detects it. The sync step depends on implement reaching completion, and status trusts checkboxes. The method has no validator; voiage's "bundled conductor skill validator" is not in the official repository (no such file in `git ls-tree -r HEAD` at `6e8f9a8`).
- Lock-in and platform churn: built for Gemini CLI, then moved to Antigravity and Claude Code plugins in July 2026, removing the Gemini CLI manifest (#176). Path-flattening and tool-registry bugs in the host broke commands (#159, #28, #39). The format itself is plain markdown and outlives the tool: adopters on Claude kept it (volume-cartographer, fractalengine, FreeXmlToolkit).
- Suits: one developer, a greenfield or bounded brownfield project, feature-sized work done serially in one session, someone who wants an interview-driven spec and plan before code.
- Does not suit, per evidence:
  - teams or parallel agents (serial first-incomplete-track selection; #55 and #66 still proposals);
  - long-lived projects that need the ledger to stay true without someone running the commands;
  - large monorepos at setup (#11);
  - projects that must stay maintained after the human's attention moves on (cocoon, tutur3u).

## Claims versus evidence

- Author says: the repository becomes "a single source of truth that drives every agent interaction with deep, persistent project awareness" (README.md:13-16). Backed only partly. Context files persist and are cited by later agents (dpd-db AGENTS.md), but they go stale and are fixed by unrelated sweeps (cocoon `2fa2fb18`, FreeXmlToolkit `703253e1`). The track ledger is not a source of truth after use stops (tutur3u workforce, pt_mate gazelle).
- Author says: "Iterate safely: Review plans before code is written, keeping you firmly in the loop" (README Features). Backed for planning: specs and plans are approved, and adopters keep detailed specs. Weakened for verification: the agent self-ticks manual verification (#30). Users could not find how to revise a plan before implementation started (#12, #149; the maintainer reply suggests manual edits, and a `/conductor:refine` command is "being considered").
- Author says: implement keeps project docs "Synchronized on completion" (README "Updated Artifacts"). Repository backing: the step exists (implement:94-127). Adopter evidence shows drift regardless, because tracks are abandoned before completion or the sync is declined.
- Author says: `status` gives "a high-level overview of your project's progress". It does, as a count of checkboxes. Repository backing: status:53-71 parses markers only, so its output is as stale as the plans.
- Author says: "Smart revert: A git-aware revert command that understands logical units of work". It is backed by the protocol (revert/SKILL.md). I found no adopter commit messages showing its use. Unknown.
- Scouting lead: "notable adoption in large real repositories (flutter/cocoon)" and the cocoon window "2026-02-04 to 2026-12-07 (active)". My reading: the first and last dates are right (22 commits). But 21 of the 22 fall within 2026-02-04..03-25, and the 2026-12-07 commit is an unrelated sweep, so cocoon is not active use. The tutur3u lead ("67 commits ... 2025-12-20 to 2026-11-07") is likewise accurate on counts, but 62 of the 67 are in Dec 2025.

## Notable excerpts

- "The philosophy behind Conductor is simple: control your code. By treating context as a managed artifact alongside your code, you transform your repository into a single source of truth" (README.md@6e8f9a8, lines 13-16).
- "**The Plan is the Source of Truth:** All work must be tracked in `plan.md`" (skills/conductor-setup/assets/workflow.md@6e8f9a8:5).
- "Explain that the `spec.md` is the "Source of Truth" for the feature. It captures the 'What' and the 'How' before a single line of code is written, preventing scope creep" (skills/conductor-new-track/SKILL.md@6e8f9a8:64).
- "Create `conductor/index.md`. This is the **Single Source of Truth** for all tools." (skills/conductor-setup/SKILL.md@6e8f9a8:198). The method names three different single sources of truth.
- "**Intent Verification:** Does the code actually implement what the `plan.md` (and `spec.md` if available) asked for?" (skills/conductor-review/SKILL.md@6e8f9a8:97).
- "I've noticed conductor has stopped asking me to verify the state of the world and just marking this as done." ... "Skipping manual validation since I've written such expansive tests!" (https://github.com/gemini-cli-extensions/conductor/issues/30).
- "The track may be marked as complete with `[x]` in `tracks.md`, or it may be deleted from `tracks.md` completely." (https://github.com/gemini-cli-extensions/conductor/issues/34).
- "Without this, the "Conductor" loses track of which tasks are currently active versus which ones haven't been touched in a long time" (https://github.com/gemini-cli-extensions/conductor/issues/103).
- "a common failure mode between **`conductor-implement`** and **`conductor-review`**: **Checkbox Drift** (*"Task checkbox completion `[x]` is not evidence"*)" (https://github.com/gemini-cli-extensions/conductor/issues/189).
- "How many copies of this do we have flying around? Is there some way to refer to a canonical instance instead?" (zanderso on conductor/code_styleguides/dart.md, https://github.com/flutter/cocoon/pull/4939).
- "tech-stack.md said the Memorystore Redis cache uses `package:neat_cache`, but it is built on `package:redis`." and "Definition of Done required a git note with the task summary, but the workflow records it in the commit message." (flutter/cocoon `2fa2fb18` 2026-12-07 message).
- "Three auditors checked every plan checkbox against the tree (code and git evidence, no cargo) and reclassified every open item. ... It un-ticked 4 over-claims, each because the task's own acceptance test was missing." (Escherbridge/fractalengine conductor/doneness-ledger.md@HEAD `7122f1e`).
- "A commit message and plan.md both claimed a file was deleted ... but the commit diff contained neither ... ticked checkboxes are not proof the edit landed." (digitalpalidictionary/dpd-db kamma/lessons.md@HEAD `c4b3b57f`, entry 2026-06-28).
- `"Completed track still has pending or in-progress tasks": 48` (edithatogo/voiage conductor/registry-normalization-audit.json@HEAD `2bcf9e6`).

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| Product and product-guidelines context files written by interview or inference | P7, P6 | yes (outlive the tracks; kept even after abandonment, e.g. dpd-db AGENTS.md) but drift | skills/conductor-setup/SKILL.md@6e8f9a8:106-125; dpd-db AGENTS.md@c4b3b57f:9 |
| tech-stack.md, with deviations documented before implementation with a dated note | P6, P8 | partly (file kept; corrected later by sweeps, not by dated notes) | assets/workflow.md@6e8f9a8:54-59; cocoon `2fa2fb18`; FreeXmlToolkit `703253e1` |
| Project workflow.md as the per-task rulebook (TDD, coverage, commit per task) | P10, P4 | partly (customised: cocoon >95%; volume-cartographer rewritten; dpd-db/kamma simplified) | assets/workflow.md@6e8f9a8; cocoon conductor/workflow.md@dcaf62bd |
| Copy bundled code style guides into the repository | P10 | partly (copies persist, never updated; duplication questioned) | setup/SKILL.md:146-156; https://github.com/flutter/cocoon/pull/4939 |
| index.md "Handshake" linking all context | P12 | partly (present in later setups; 187 code-search files) | setup/SKILL.md:196-226 |
| tracks.md registry with `[ ]/[~]/[x]` per track | P1, P9 | partly (sustained users keep it but replace the format with tables, extra statuses and issue links; abandoned users leave it stale) | new-track/SKILL.md:158-162; finger-lakes tracks.md; fractalengine tracks.md |
| Per-track spec.md with Acceptance Criteria and Out of Scope | P7, P3 | yes while in use (13 of 14 adopters have a spec per track; AniZen lacks spec.md for 2 of 4 tracks) | new-track/SKILL.md:84 |
| Per-track plan.md: phases and tasks, markers, commit SHA per task, `[checkpoint: sha]` per phase | P1, P2 | partly (markers kept while running; over-claims and stale ticks common) | assets/workflow.md:80-91, 200-213; tutur3u workforce plan; voiage audit |
| metadata.json status and timestamps | P1 | no (47 of 57 read say "new", including archived tracks; #103) | new-track/SKILL.md:154; plans.sh output |
| Phase manual verification with explicit pause | P10, P7 | partly (tasks present and ticked; agent self-ticks per #30) | assets/workflow.md:154-186; https://github.com/gemini-cli-extensions/conductor/issues/30 |
| git notes for task summaries and verification reports | P6, P10 | no (cocoon removed it from DoD; not seen elsewhere) | assets/workflow.md:68-78, 193-198; cocoon `2fa2fb18` |
| Synchronise project docs on track completion | P8 | no (drift repaired by sweeps instead) | implement/SKILL.md:94-127; malgo `7c79dd5b` |
| Review against plan/spec and style, fixes appended as "Review Fixes" phase | P10, P2 | partly (seen in FreeXmlToolkit; kamma made review central) | review/SKILL.md:97, 157-189; FreeXmlToolkit `28f4409c` |
| Archive or delete completed tracks | P12, P1 | partly (cocoon, rickbot-adk archive; finger-lakes purged archive, so ledger links dead; inconsistent per #34) | review/SKILL.md:191-211; finger-lakes `9cd0a42` |
| Status computed from plans on demand | P1, P11 | unknown (no stored output to observe) | status/SKILL.md:42-71 |
| Revert by logical unit (track/phase/task) | P2 | unknown | revert/SKILL.md |
| Recommend and curl-install third-party skills | Other: capability sourcing | unknown | setup/SKILL.md:167-194; assets/catalog.md |

## Open questions and thin evidence

- I could not establish why most adopters stopped in Feb–Apr 2026. Candidates: Gemini CLI churn and the plan-mode bugs (#159), a move to Claude Code or Codex (FreeXmlToolkit, dpd-db), or simple fatigue with ceremony. Commit messages do not say. Only dpd-db shows the replacement (kamma) explicitly.
- The 80-repository recency sample counts any commit touching `conductor/`, including sweeps. I checked only 14 repositories by hand to separate use from maintenance. The sample is biased toward large repositories.
- Several "adopters" run ports or forks, not the official package. volume-cartographer's variant (with `current_question` in setup_state.json; 30 code-search files) and voiage's "bundled conductor skill validator" both come from somewhere I did not identify. Code-search counts mix all of them, and other tools named "conductor".
- The metadata status figures from code search (2,372 "new" against 1,054 "completed") are word matches, not exact JSON, and count files.
- I did not test whether `revert` or `status` are used: neither leaves a characteristic commit.
- Maintainer engagement is low relative to stars: 94 issues, the top one with 6 comments; #189, #74, #55 and #34 open without protocol changes; no commits after 2026-09-01. Whether the project is paused or finished is not stated anywhere.
- fractalengine and voiage show the most developed "intent to status" practice, but both are single-owner repositories run with heavy multi-agent tooling (`.omc`, Claude/Qwen trailers). How much of their system is Conductor and how much is their own is a judgment call.
