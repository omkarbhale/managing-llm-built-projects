# Superpowers

Superpowers is a pack of agent skills for Claude Code and about fifteen other harnesses, loaded by a session-start hook. It runs a fixed loop: brainstorm a design, which is written to `docs/superpowers/specs/`; write a dated plan with checkboxes, which is written to `docs/superpowers/plans/`; then run the plan through subagents or inline, with test-driven development (TDD), per-task review and a final review. Progress is tracked in a git-ignored ledger that is deleted when the plan finishes.

## Studied

- **Main repository:** https://github.com/obra/superpowers.
  - `main` HEAD is `22f0b463e7a5e579904dd6211a520321035526f7`, 2026-11-03, "Release v7.0.2: brainstorming tuning, harness bootstrap fixes, SDD helper fixes (#2657)".
  - The `dev` branch is ahead: `origin/dev` at `8e2d939`, 2026-12-08, with 526 commits not on `main` (`git log main..origin/dev | wc -l`). Where `dev` matters it is cited as such.
  - Date of study: 2026-12-09.
- **Size and age.**
  - 687 commits on `main` (`git rev-list --count HEAD`) and 1,213 on `origin/dev`.
  - First commit `dd013f6`, 2025-10-09, "Initial commit: Superpowers plugin v1.0.0".
  - 39 tags, from v3.1.0 (2025-10-17) to v7.0.2 (2026-11-03).
  - `git shortlog -sn HEAD`: Jesse Vincent 529, Drew Ritter 86, jesse 13, CL Kao 8.
  - 84 commits carry a `Co-authored-by: …Claude` trailer (awk over `git log --format='%H%n%B'`), 8 of the latest 100. Since June 2026 `main` receives squashed "Release vX" commits, so trailers inside squash bodies are undercounted.
  - GitHub API on 2026-12-09: 335,273 stars, 29,937 forks, 381 open issues. Created 2025-10-09.
- **Model-written: partly.**
  - Maintainer triage comments from 2026-09 onward are posted by Claude "on behalf of @obra", for example https://github.com/obra/superpowers/issues/1152 (2026-09-03) and https://github.com/obra/superpowers/issues/1075 (2026-09-26).
- **Adopters checked in depth (11).** Each was read with git only, from a blobless clone or an existing clone in the investigation corpus:
  - aqm857886159/Nomi
  - Smana/cloud-native-ref
  - Futsch1/medTimer
  - LexCraft-IT/lexcraft-core
  - peterjpitcher/the-anchor-management-tools
  - musicislife08/TelegramGroupsAdmin
  - jasperfordesq-ai/Project-NEXUS
  - frank-fs/frank
  - climate-federation/legoESM
  - devoxx/DevoxxGenieIDEAPlugin
  - rvdbreemen/OTGW-firmware
- **Helper scripts,** outside the clones in `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/superpowers/`:
  - `adopter.sh` reports, for a path, the commits touching it against all commits since its first touch, its first and last commit, and its files at HEAD.
  - `boxes.sh` counts `- [x]` against `- [ ]` per plan file at a revision.
  - Per-file touch counts used `git log --name-only -- docs/superpowers/plans | sort | uniq -c`.
- **Code-search queries:** listed under Adoption.
- **Issues read.** I took the 40 most-commented issues (GraphQL `repo:obra/superpowers is:issue sort:comments-desc`, 1,144 issues in total). I then ran keyword searches for token, overhead, stale, docs/superpowers, "too many", context, "out of sync", outdated, checkbox, "progress.md OR ledger" and "plans directory". Read in full or with their maintainer replies:
  - #789, #1075, #2253, #2332, #1192, #1515, #551, #895, #512, #1152, #2377, #2530, #743, #1456, #2398, #931, #337, #1599, #1888
  - PRs #2016 and #2395

## What it prescribes

**Delivery and bootstrap.**
- A plugin per harness: `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.opencode/`, `.pi/`, `.hermes-plugin/` and others in the tree at `22f0b463`.
- The SessionStart hook `hooks/session-start` injects the whole `skills/using-superpowers/SKILL.md`, wrapped in `<EXTREMELY_IMPORTANT>You have superpowers.` It runs on startup, clear and compact (since v5.0.3, RELEASE-NOTES.md line 590ff).
- That skill tells the agent: "If you think there is even a 1% chance a skill might apply … you ABSOLUTELY MUST invoke the skill" (`skills/using-superpowers/SKILL.md@22f0b463`, lines 10–16).
- User instruction files win over the skills ("User instructions (CLAUDE.md, AGENTS.md, GEMINI.md, etc, direct requests) take precedence over skills", line 65).
- The pack has 15 skills at HEAD and nothing is installed into the adopting repository. The only files that appear in an adopter are the outputs below.

**The loop**, per the README@22f0b463 lines 308–324, "The Basic Workflow": "Mandatory workflows, not suggestions".
1. **`brainstorming`** draws out intent.
   - It asks one question at a time and plays the answer back.
   - It lays out two or three approaches and sizes the work as "a small change" (a short design doc) or "a project" (a full design doc).
   - For a project, a "builder check" subagent reads the doc and lists what it would still need to ask.
   - A `<HARD-GATE>`: "Nothing gets built until your human partner approves the design doc" (`skills/brainstorming/SKILL.md@22f0b463`, lines 269–283).
   - The design must cover "intent and the why; goals, non-goals, anti-goals; constraints; approaches; the parts of the how they decided, as they decided them; what's left to the builder" (lines 233–239).
   - **Artefact:** `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, "committed" (line 245–246).
2. **`using-git-worktrees`** creates an isolated branch or worktree, with consent since v5.1.0.
3. **`writing-plans`** produces `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md` (`skills/writing-plans/SKILL.md@22f0b463`, line 16).
   - Mandatory header: Goal, Architecture, Tech Stack, `Spec:` pointer, "Global Constraints" (values copied verbatim from the spec) and "Review Focus" (the five failure modes the spec implies but no test exercises).
   - Tasks have Files, an Interfaces block (Consumes / Produces) and `- [ ]` steps in red-green order.
   - "Steps use checkbox (`- [ ]`) syntax for tracking" (line 59).
   - A self-review checks spec coverage, step scan, type consistency, Review Focus and proportion ("A plan several times longer than the spec it implements is a transcript of the program").
   - The human must review the saved plan and pick an executor.
4. **`subagent-driven-development` (SDD) or `executing-plans` ("Native").**
   - Both keep a per-plan workspace in git-ignored `.superpowers/sdd/<plan-basename>/`, holding a ledger `progress.md`, task briefs, implementer reports and review diffs.
   - Ledger lines: `Task <N>: complete (commits <base7>..<head7>, …)`, `Ruling: <what you decided> — <why> — <what it costs if wrong>` and `Final: minor (deferred): <one-liner>` (`skills/executing-plans/SKILL.md@22f0b463`, lines 32–37, 228–231, 282–286).
   - SDD dispatches a fresh implementer per task, then one task reviewer returning two verdicts (spec compliance and quality), a fix loop capped at five rounds, and a whole-branch review on the most capable model.
   - Native runs every task in the session and buys one fresh review at the end.
   - Both run continuously, "Do not pause to check in with your human partner between tasks", and stop only for four things: irreversible, security-sensitive, outside-the-worktree side effects, or a plan broken beyond guessing (SDD SKILL.md lines 17–35).
5. **Discipline skills used inside the loop:**
   - `test-driven-development`: "NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST … Write code before the test? Delete it." (SKILL.md lines 31–37)
   - `systematic-debugging`: "NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST"; after three failed fixes, "question the architecture" (lines 14–17, 195, 231)
   - `verification-before-completion`: "NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE"
   - `requesting-code-review` and `receiving-code-review`
6. **`finishing-a-development-branch`** verifies the tests and offers merge, PR or keep.
   - Before it, the executor collects every `Ruling:` line (and, in Native, every deferred minor) "into your final message", then deletes the workspace.
   - "delete this plan's workspace (`rm -rf <workspace>`) — the git history is the record now" (`skills/subagent-driven-development/references/final-review.md@22f0b463`, lines 33–47).

**Roles.**
- The human partner approves the design and the plan, and picks the executor.
- The controller session dispatches and adjudicates.
- Implementer and reviewer subagents are pinned to explicit model tiers ("Use the least powerful model that can handle each role", SDD SKILL.md "Model Selection").
- There is no project-level role (no product owner, no backlog keeper). The unit of work is one plan on one branch.

**What it says it solves, in its own words.**
- "Superpowers is a complete software development methodology for your coding agents" (README line 3).
- "It's not uncommon for your agent to work autonomously for a couple hours at a time without deviating from the plan you put together" (README line 44).
- On intent: "You build what you believe your human partner wants, and that belief is usually thinner than it feels" (brainstorming SKILL.md lines 8–11).
- On compaction: "Conversation memory does not survive compaction. In real sessions, controllers that lost their place have re-dispatched entire completed task sequences — the single most expensive failure observed" (SDD SKILL.md, Setup).

**What it does not prescribe.**
- No index of specs or plans, no status field in either document, and no project roadmap or backlog.
- No durable decision log beyond the spec's "Approaches" section.
- No step that updates a spec or plan after execution.
- No rule that plans be committed. Specs are committed. The maintainer declined an unconditional plan commit (see PR #2016 below).

## Problems it addresses

- **P1 (where the project stands): weak by design.**
  - Where a plan stands lives only in the git-ignored ledger, which is deleted at finish, and in harness todos ("Harness todos are a live view; the ledger is the record", executing-plans SKILL.md line 118–119).
  - The committed plan's checkboxes are never ticked by either executor. The method's own maintainers acknowledged this gap in https://github.com/obra/superpowers/issues/1075 (open since 2026-04-07, "Plans and specs have no completion status after execution"). Duplicates #789 and #1599 were folded into it on 2026-06-02.
  - A fix, draft PR https://github.com/obra/superpowers/pull/2395 ("Executors tick a completed task's plan checkboxes (needs evals)"), was still open and unmerged at study, and `origin/dev` skills contain no tick step (`git grep -i '\[x\]|tick' origin/dev -- skills/executing-plans skills/subagent-driven-development skills/writing-plans` returns nothing).
  - My reading: the method shows where one running plan stands, inside the session. It shows nothing about the project.
- **P2 (fixes coming back): addressed in session.**
  - TDD with a watched failure, the "project's suite defines green" rule (v6.4.1, RELEASE-NOTES line 183ff), a root-cause-first debugging skill, the three-failed-fixes rule ("question the architecture") and per-fix red-to-green tests in the final review.
  - Nothing persists across plans: there is no regression register.
- **P3 (deferred items): addressed only inside a run, and lost at the end (released versions).**
  - Deferred minors and parked findings are written to the ledger and then deleted with the workspace. https://github.com/obra/superpowers/issues/2253 (2026-09-04, open), reported on a real 16-task run: "Finish deletes the only record of deferred findings". A second report on 7.0.0 is in the same thread (2026-11-02).
  - `dev` commit `e283bd9` (2026-11-26, "fix(finishing): copy a plan executor's deferred items into the PR description") moves them into the PR body. Not released at study.
- **P4 (instructions growing): actively managed, with mixed results.**
  - The bootstrap was cut from 5,899 bytes (v6.0.0) to 3,063 (v6.2.0) and 3,192 (v7.0.2). Command: `git show $tag:skills/using-superpowers/SKILL.md | wc -c`.
  - v7.0.1 added a test that fails when any SKILL.md reaches 20,000 bytes, because "After a compaction, Claude Code re-attaches each skill cut off at 20,000 characters" (RELEASE-NOTES line 80–85).
  - The skills' total markdown still roughly doubled (table under "How it changed").
  - The method adds no lines to the adopter's own instructions, but every session pays the bootstrap.
- **P5 (which part a change belongs to): partly.**
  - The writing-plans "File Structure" section ("Design units with clear boundaries … Split by responsibility, not by technical layer") and per-task Interfaces blocks.
  - Debugging's root-cause tracing and "defense in depth".
  - No architecture map artefact.
- **P6 (decisions persisting): partly.**
  - The spec records approaches, the pick and the reasons, and is committed.
  - Rulings made during execution reach only the final chat message: "That list is the only place the decisions you took on your human partner's behalf reach them" (final-review.md line 38–42). A second reporter hit that loss (comment by zeroth-hour, 2026-11-02, on #2253).
  - Brainstorming says "Never … reopen what they've already decided" (line 49–50), but there is no decision index. Adopters add ADRs (Smana) or decision IDs (LexCraft).
- **P7 (product drifting from intent): the strongest part, at design time.**
  - Brainstorming is built around intent, "the why" and anti-goals.
  - Plans carry a `Spec:` pointer, and executors treat "the spec is the binding authority, the plan is its argument".
  - Task reviewers return a spec-compliance verdict and the final review re-grades by "what a reasonable person using this software gets".
  - All of this is checked against one spec for one branch. Nothing re-checks the product against older specs.
- **P8 (docs drifting from code): not addressed.**
  - Specs and plans are write-once. Adopters' spec `Status:` lines stay at "approved, not yet implemented" after shipping (Smana, below).
  - The method's own repository shows the same: shipped specs still say "Draft" and "Proposed" (see Claims versus evidence).
- **P9 (sizing and handing out work): strong within a plan.**
  - Brainstorming splits "several independent projects" into one spec each.
  - Task right-sizing: "the smallest unit that carries its own test cycle and is worth a fresh reviewer's gate".
  - Batching of small same-shape tasks (v6.3.0).
  - Per-plan workspaces stop plans from clobbering each other (v6.2.0, after https://github.com/obra/superpowers/issues/1888).
  - "Never dispatch multiple implementation subagents in parallel" means no cross-agent concurrency inside one plan.
  - Between sessions and plans there is no handoff artefact. https://github.com/obra/superpowers/issues/931 (handoff commands) was closed without one, and https://github.com/obra/superpowers/issues/1192 (roadmap skill) is open.
- **P10 (what to trust and review): the method's central design.**
  - Per-task reviewers, a whole-branch reviewer on the top model, and a ban on controllers coaching reviewers ("If the prompt you are writing contains 'do not flag' … stop", SDD SKILL.md).
  - Verification-before-completion, and two human read points: the design doc and the saved plan.
  - The human reads the rulings list at the end, not the code.
- **P11 (overwhelm over months): not addressed.**
  - Issue #1192 states the gap in a user's words: "The plans themselves are durable … What's not durable is everything *around* the plans: which one is active, which is blocked and why, what the last session left half-done".
  - A commenter on 2026-06-02: "I tried asking for 'what do we have to do, to finish the project' and the output from a 2m workflow was not human readable".
- **P12 (document sprawl): makes it worse.**
  - One dated spec and one dated plan per feature, with no index and no retirement rule. Adopters accumulate 40–90 files (table below) and some ban the directory (NEXUS).
  - The maintainer's own answer was to delete all 17 plans under `docs/superpowers/plans/` (`9f4bd1b`, 2026-10-21, "Remove historical planning docs", 13,608 lines); four older plans in the pre-v5 `docs/plans/` remain at `22f0b463`.

## How it changed over time

All dates are from tags and RELEASE-NOTES.md@22f0b463 unless a commit is named.

- **2025-10-09, v1.0 (`dd013f6`).**
  - 22 skills in category folders, including `collaboration/remembering-conversations` ("Search previous Claude Code conversations for facts, patterns, decisions"), `meta/gardening-skills-wiki` and problem-solving skills.
  - The memory skill did not survive. `87f0422` (2025-10-11) moved all skills to a separate obra/superpowers-skills repository.
  - `9c9547c` (2025-10-16) restored 19 skills "Now that skills are a first-class thing in Claude Code".
- **2025-10-18 (`9597f08`).** Brainstorming starts writing design docs to `docs/plans/`.
- **v4.0.0, 2025-12-17.**
  - Consolidated 20 skills to 14 by merging the debugging and testing sub-skills (`5845b52`, `718ec45`, `b57c27d`) and removing `sharing-skills`.
  - Added two-stage review (spec, then quality).
  - Rewrote the key skills as DOT flowcharts ("The Description Trap": descriptions that summarise the workflow make Claude skip the body).
- **v4.3.0, 2026-02-12.** Brainstorming gets `<HARD-GATE>` and a mandatory checklist because "Models were skipping the design phase". An intercept stops Claude's native plan mode.
- **v5.0.0, 2026-03-09.** The artefact layout this investigation sees.
  - "Specs … now save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`; Plans … `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`" (`f57638a`, 2026-03-06, "refactor: restructure specs and plans directories").
  - "Subagent-driven development mandatory on capable harnesses."
  - "Plan steps now use checkbox syntax (`- [ ] **Step N:**`) for progress tracking."
  - Spec and plan reviewer subagent loops added.
- **v5.0.6, 2026-03-24. Reversal.**
  - "The subagent review loop … doubled execution time (~25 min overhead) without measurably improving plan quality. Regression testing across 5 versions with 5 trials each showed identical quality scores". The loops were replaced with inline self-review.
- **v5.1.0, 2026-04-30 (tag dated 2026-05-04).**
  - Legacy slash commands and the named `code-reviewer` agent removed.
  - Worktree skills rewritten to ask consent.
  - `AGENTS.md` contributor rules after "An audit of the last 100 closed PRs … showed a 94% rejection rate driven by AI-generated slop".
- **v6.0.0, 2026-06-16.**
  - One reviewer per task with two verdicts, and one broad final review.
  - Diffs and briefs passed as files.
  - Explicit model per dispatch ("one run put all 26 of its reviewers on the top tier").
  - Progress ledger added (#994).
  - Plans gain Global Constraints and Interfaces blocks.
  - Skill-behaviour tests moved to an external eval harness.
- **v6.0.3, 2026-06-18.** SDD scratch moved from `.git/sdd/` to a self-ignoring `.superpowers/sdd/`.
- **v6.1.0, 2026-06-30.** "Lower Per-Session Token Cost": "The `using-superpowers` bootstrap is injected into every session, so its size is paid for constantly." The bootstrap was trimmed.
- **v6.2.0, 2026-07-23.**
  - "The workspace is now plan-scoped": "a follow-up plan in the same working tree could read the previous plan's ledger as its own progress (observed in the wild …)".
  - A five-round fix-loop breaker.
  - A "branch-wide compression campaign" that removed recap and persuasion prose.
  - The scouting lead dated plan-scoping to v7.0.0. The release notes date it to v6.2.0.
- **v6.3.0, 2026-08-12.**
  - "Ceremony now scales to the task", in response to overhead complaints.
  - "Controllers no longer stall on plan conflicts … One donated session had sat blocked for almost nine hours"; rulings are recorded instead.
  - Plans carry a `Spec:` pointer.
- **v6.4.1, 2026-09-18. Partial reversal of v5.0.0.**
  - `executing-plans` "was a 64-line stub that measured the same as running with no plugin at all" and is rebuilt as Native execution. The handoff offers both executors again.
  - "You review the saved plan before anything runs."
  - `diagnosing-superpowers` added to examine bad sessions from transcripts.
- **v6.4.2, 2026-09-25.**
  - "A plan records decisions. It's not a transcript of the code". This answers https://github.com/obra/superpowers/issues/895 (plans over-specified with full code).
  - Removed the repository's own `CLAUDE.md`.
- **v7.0.0, 2026-10-09.** Brainstorming rebuilt from scratch: sizing, a builder check replacing the spec reviewer, and asking which "how" choices the human wants to own.
- **v7.0.1, 2026-10-21.**
  - Brainstorming retuned after https://github.com/obra/superpowers/issues/2530 ("v7's brainstorm questions are rather annoying", 50 comments, the most-commented issue).
  - Three long skills cut so they survive the 20,000-character compaction re-attach. The trigger: "one reported session, subagent-driven development lost its five-round limit and ran 18 fix rounds on one task" (#2481).
  - The same release deleted the method's own 17 historical plans (`9f4bd1b`).
- **v7.0.2, 2026-11-03.** Brainstorming asks fewer questions; fixes to bootstrap and helper scripts.
- **`dev` after v7.0.2 (unreleased).** `e283bd9` (2026-11-26) copies deferred items into the PR description; a series of writing-plans handoff fixes (`19a522d`, `6ff07ea`).
- **Size of the pack over time.** Command: `git ls-tree -r -l $t -- skills | awk '$5 ~ /\.md$/ {s+=$4}'`.

| tag | date | skills | skills/**.md bytes | SKILL.md bytes |
|---|---|---|---|---|
| dd013f6 (v1.0) | 2025-10-09 | 22 | 183,694 | 137,256 |
| v4.0.0 | 2025-12-17 | 14 | 202,486 | 92,024 |
| v5.0.0 | 2026-03-09 | 14 | 233,682 | 105,345 |
| v6.0.0 | 2026-06-16 | 14 | 288,302 | 128,529 |
| v6.4.2 | 2026-09-25 | 15 | 365,855 | 170,125 |
| v7.0.2 | 2026-11-03 | 15 | 349,688 | 143,103 |

- **Activity.** Commits per month on `main`: 115 in Oct 2025, 130 in Mar 2026, 177 in Jun 2026, then 1–3 a month from Aug 2026 (squash releases). `origin/dev` has 154 commits in Nov 2026 (`git log --format=%cs main..origin/dev | cut -c1-7 | uniq -c`).

## Adoption in real repositories

**Code-search queries** (GitHub REST `search/code`, `total_count`, run 2026-12-09). These are API estimates of matching files, not repositories, and are known to be inflated. GitHub returns at most 1,000 hits per query.

| query | count |
|---|---|
| `path:docs/superpowers/plans` | 809,984 |
| `path:docs/superpowers/specs` | 709,632 |
| `"For agentic workers" "superpowers:"` | 687,104 |
| `"superpowers:subagent-driven-development"` | 651,264 |
| `"superpowers:executing-plans" path:docs/superpowers/plans` | 612,352 |
| `path:docs/superpowers/plans "- [x]"` | 107,264 |
| `path:docs/plans "superpowers:executing-plans"` (pre-v5 location) | 79,872 |
| `path:.superpowers/sdd` (the scratch workspace is self-ignoring, so these are deliberate commits) | 40,192 |

**Sample.**
- I pulled all ten pages (1,000 hits, the cap) of `path:docs/superpowers/plans`.
- 1,000 hits came from 810 distinct repositories; 997 paths are exactly `docs/superpowers/plans/…` and 3 are `Docs/superpowers/plans/…` (`cut -f1 sample.clean.tsv | sort -u | wc -l`).
- The scouting lead's sample of 100 hits found 49 repositories. My larger sample is far more spread out (1.2 hits per repository). The 809,984 figure cannot be turned into a repository count, but adoption is plainly in the many thousands of repositories.
- The `- [x]` query matches about 13% of the plan-file estimate. Both numbers are estimates.
- Filename matches are specific to this method. I saw no contamination from other methods in the sample.

**Corpus check.**
- 25 of the repositories already cloned for this investigation contain `docs/superpowers/`. Command: `git ls-tree -r --name-only HEAD | grep -c 'docs/superpowers/'` over `/tmp/claude-1000/s/562493055157/scratchpad/repos/*`.
- That makes Superpowers artefacts the most common packaged-method footprint in the corpus.

**Adopters checked.** "Plan files ever" counts distinct plan paths in history. "Boxes" counts ticked / total checkboxes across plan files at HEAD (`boxes.sh`).

| repository | size and age | artefacts added | last touched vs last commit | in use or dropped | what the artefacts look like |
|---|---|---|---|---|---|
| aqm857886159/Nomi (AI video workbench) | 14,949 commits, 2026-05-04 to 2026-12-09 | Skills installed `0f087cfe3` 2026-06-14 (`skills-lock.json`, still listed at HEAD). Specs from 2026-07-14 (71 commits, 35 files); plans 2026-08-01 to 2026-09-05 (128 commits, 53 files) | Last plan or spec commit `29f345bb8` 2026-09-05; 10,446 commits since with no touch | Plan stream dropped; skills still installed | Boxes 373/1,214; 3 plans fully ticked, 20 with no box ticked, 14 partial. A generated `docs/superpowers/plans/INDEX.md` (status column) lists 35 of 52 as "—" (unregistered) and 7 as "🚧 in progress", all untouched since September. Work continued in the repository's own `docs/plan/` (2,058 files, 4,229 commits, `INDEX.md` with a seven-state legend, 346 commits) and `docs/engineering/direction-checks/` (627 commits since 2026-10-07) |
| Smana/cloud-native-ref (Kubernetes platform reference) | 4,567 commits, 2023-07-30 to 2026-12-09 | First `bb51f375` 2026-05-09. Declared the workflow in `f90d5ad0` 2026-08-18, "Make Superpowers the documented development workflow, archive the in-house SDD (#1764)", which deleted `scripts/sdd/*` and spec templates (3,818 deletions) | Specs to `2678c386` 2026-12-01; plans to `d75fb686` 2026-10-16 | In use for designs; plans added 18 (Aug), 14 (Sep), 9 (Oct), 0 (Nov–Dec) while non-bot commits ran 314 (Oct), 116 (Nov), 46 (Dec) | Boxes 151/2,198; 32 of 36 plans have no ticked box. Added its own `-verification.md` (seven files, via a local `/verify-spec` skill), `-research.md` and an ADR rule; ADRs live in `website/content/docs/decisions/` (57 files). Spec `Status:` lines frozen (see Intent) |
| Futsch1/medTimer (Android app) | 4,408 commits, 2024-01-19 to 2026-12-08 | A contributor added 3 spec+plan pairs 2026-06-03; the maintainer added plans 2026-10-10 onward | `fab6be39` 2026-11-07 vs `a5b9b3e1` 2026-12-08 | In use, human-led | Boxes 80/155. The maintainer rewrote the plan as a task table with `[x]`, `[ ]` and `[—]` plus a `**Status:**` line, recorded a skip decision inline (`669f23ef`, "Skipped task 6", "Task 6 is intentionally skipped by decision because …"), and keeps hand-written `docs/superpowers/README.md` and `plans/README.md` indexes ("_Last reviewed: 2026-10-10._") |
| LexCraft-IT/lexcraft-core (legal research app) | 4,579 commits, 2024-09-13 to 2026-12-08 | Specs from 2026-04-24 (412 commits, 85 files); plans from 2026-04-25 (219 commits, 50 files) | Both touched 2026-12-08 | In use and growing (43 specs added in Oct 2026). `CLAUDE.md`@HEAD lines 133–135: "Feature work runs as rounds: an interview about real use, a spec in `docs/superpowers/specs/`, a plan in `docs/superpowers/plans/`, then task by task with a review after each" | Boxes 70/1,918. Spec `Status:` lines carry owner decisions with IDs ("Status: decided by the owners on 29 October 2026 (G-383, with G-381 (b))", "approved by the owner on 14 November 2026 … (G-476)"). A leftover `docs/bmm-workflow-status.yaml` from BMAD remains |
| peterjpitcher/the-anchor-management-tools (venue management) | 3,933 commits, 2025-03-29 to 2026-12-09 | Specs and plans from 2026-03-10 | Plans last `7a5c62a1a` 2026-07-05; one spec in Nov (`1befab42b`) | Plan stream dropped while commits rose (202–577 a month Jul–Nov). New markdown went to `tasks/` (fix-function 33, audit 20, handbacks 16, maintenance-tracker 12 files added since 2026-07-06) | Boxes 0/2,322; 42 of 44 plans were committed once and never touched |
| musicislife08/TelegramGroupsAdmin | 2,201 commits, 2025-10-06 to 2026-10-02 | Plans and specs from 2026-03-21 | Plans `0fdf82b3` 2026-10-02 = last repository commit | In use until the repository went quiet | Boxes 126/2,314; 30 of 40 plans touched once. `CLAUDE.md` line 32: a PreToolUse hook injects the test-data rule "when editing test files or superpowers plans/specs" |
| jasperfordesq-ai/Project-NEXUS | 10,277 commits, 2026-01-18 to 2026-12-07 | `docs/superpowers` 2026-05-25 to 2026-05-29 | Deleted in `72889b5509` 2026-05-29 and `bb1c70853f` 2026-06-23 ("docs: publish cleaned documentation set") | Dropped and banned. `AGENTS.md`@HEAD line 110: "Do not write routine prompts, plans, handoffs … into `docs/`, including `docs/superpowers/plans/`"; `scripts/check-docs-hygiene.mjs` line 33 blocks the name `superpowers` | 19 leftover plan and spec files in imported sub-trees (`aspnet-backend/`, `web-uk/`), added `8bcabb0f92` 2026-08-09. Corroborated by evidence/jasperfordesq-ai-Project-NEXUS.md |
| frank-fs/frank | 995 commits, last 2026-09-19 | Plans 2026-06-21, specs 2026-07-29 | Both last `8a8b7827` 2026-08-09 | Stopped six weeks before the repository went quiet | Boxes 0/742; 14 of 21 plans touched once |
| climate-federation/legoESM | 24,657 commits, 2026-02-28 to 2026-12-08 | 7 plans and 6 specs 2026-07-04 to 2026-08-12 | 17,676 commits since the first, none touching them after 2026-08-12 | Dropped | Boxes 0/185 |
| devoxx/DevoxxGenieIDEAPlugin | 3,132 commits, to 2026-12-08 | 6 plans and 6 specs, 2026-06-09 to 2026-11-12 | One pair per feature PR (`5d1a3983` 2026-11-12) | Occasional use | Boxes 0/161; each written once inside its feature PR |
| rvdbreemen/OTGW-firmware | 8,638 commits, 2020-10-25 to 2026-12-09 | 5 plans and 6 specs 2026-05-26 to 2026-07-06, tagged with Backlog.md ids ("design spec + backlog tasks (TASK-1015)", `f32071cd`) | Superpowers last 2026-07-06; `backlog/` (2,278 files) touched 2026-12-09 | Superpowers dropped; Backlog.md kept as the tracker | Boxes 0/156 |

**How often a plan file is touched after it is written.** Distinct plan paths in history, from `git log --format= --name-only -- docs/superpowers/plans | sort | uniq -c`:

| repository | plan files ever | touched once | mean commits per plan |
|---|---|---|---|
| Nomi | 53 | 25 | 2.8 |
| Smana | 51 | 24 | 2.6 |
| LexCraft | 51 | 16 | 3.4 |
| The Anchor | 44 | 42 | 1.0 |
| TelegramGroupsAdmin | 40 | 30 | 1.9 |
| frank | 21 | 14 | 1.8 |
| medTimer | 12 | 2 | 3.2 |

Caveat: repositories that squash-merge feature branches hide edits made on the branch.

## What happens in use

- **What survives months of use: the design spec.**
  - Repositories that kept going (LexCraft to December, Smana to December, medTimer to November) keep writing dated specs.
  - Specs are the artefact people link to and use as decision records. Smana's migration design says historical specs "explain why the platform looks the way it does" (`docs/superpowers/specs/2026-08-18-superpowers-sdd-migration-design.md`@47d1eaa2, Goals 2).
- **What decays first: the committed plan.**
  - Across the 11 adopters, plan checkboxes are almost never ticked: 0% in six of them, 3.6% in LexCraft, 6.9% in Smana and 5.4% in TelegramGroupsAdmin.
  - The exceptions are Nomi (31%) and medTimer, where a human maintainer ticks them by hand (52%).
  - Plans are typically written once; in The Anchor 42 of 44 were never edited again.
  - This follows from the method: the executors track progress in the git-ignored ledger, not the plan (issues #789 and #1075).
- **Plan streams stop while repositories keep going.**
  - Nomi stopped after 2026-09-05 with 10,446 commits since.
  - The Anchor stopped after 2026-07-05 while making 200–577 commits a month.
  - legoESM, frank and OTGW-firmware stopped after 1–3 months.
  - Inferred: the per-feature plan is overhead people stop paying once they have their own tracker, or once the work is small fixes rather than features.
- **What people replace or add.** Each of these is something the method lacks:
  - **Status and index.**
    - Nomi built a generated plan index with a status column and a "doc-status" gate. The gate counts documents with no status: "缺状态 424 → 423" (`25b22d16d`, 2026-08-27).
    - It also built a delivery ledger of "decided but not delivered" items, then took the ledger out of git because aggregate counts in a committed file break under parallel merges (`dfe2540f2`, 2026-09-02).
    - medTimer hand-writes indexes and a Status line.
  - **Verification against the design.** Smana added `/verify-spec`, which writes `-verification.md` with a "Design criterion | Result" table after a live deploy (see Intent).
  - **Decision records.**
    - Smana requires an ADR for "a technology choice with a rejected alternative" (`docs/superpowers/AGENTS.md`@47d1eaa2).
    - LexCraft writes owner decisions with IDs into spec Status lines.
  - **A tracker.** OTGW-firmware pairs specs with Backlog.md tasks and keeps the tracker after dropping Superpowers. The Anchor moved to `tasks/` folders.
  - **Hooks and local rules bound to the artefacts.** TelegramGroupsAdmin injects project rules when a plan or spec is edited. Smana attaches repository gates to each Superpowers phase in a table.
- **Outright rejection of the artefacts.** Project-NEXUS deleted the plans and blocks the directory name by script.
- **The maintainer's own practice matches the adopters.**
  - The method's own repository deleted all 17 plans under `docs/superpowers/plans/` (`9f4bd1b`) and kept the specs; four pre-v5 plans in `docs/plans/` were left in place.
  - In those 17 plans, 6 of 630 checkboxes were ticked (`boxes.sh` at `9f4bd1b^`), although the work had shipped.
- **Overhead complaints are frequent and drove several reversals.**
  - Token budgets burned by SDD review chains: https://github.com/obra/superpowers/issues/1152 ("consumes full 5h token budget in a single run").
  - Slowness: https://github.com/obra/superpowers/issues/743.
  - The always-on bootstrap: https://github.com/obra/superpowers/issues/1456 (closed).
  - "Pressure language" over-triggering on current models: https://github.com/obra/superpowers/issues/2377 (open).
  - Brainstorming questions: #2530.
  - The maintainers responded with v5.0.6 (removed reviewer loops), v6.0.0 (one reviewer), v6.1.0 (smaller bootstrap), v6.3.0 (ceremony scales), v6.4.1 (cheap Native executor) and v7.0.x.

## Intent and status: the hypothesis

The hypothesis: write the high-level wishes or decisions, check the product against each, and turn that into checklists that show where things stand.

**Writing down intent: yes, and well.**
- Brainstorming is designed to extract "intent and the why; goals, non-goals, anti-goals; constraints" and the human approves it before anything is built.
- Adopters keep doing this longest.

**Checking the product against intent: per branch only.**
- The task reviewer's "spec compliance" verdict, the plan's Review Focus list and the final review compare the code on one branch against one spec.
- Nothing compares the shipped product against the accumulated specs later.
- There is no step that marks a spec as implemented, partly implemented or superseded.

**A view of where things stand: no.**
- Checkboxes exist in the plan but nothing ticks them in released versions (#1075 open; #2395 draft).
- Specs have no status field in the template. Adopters who add one leave it stale.
- Smana's spec `docs/superpowers/specs/2026-08-24-gcp-openbao-design.md`@47d1eaa2 still says "**Status:** design approved 2026-08-24, not yet implemented". Its sibling `2026-08-25-gcp-openbao-verification.md` says "**Outcome:** PKI chain proven end to end. Nine findings, five fixed on the branch".
- Of Smana's 38 specs, 21 still have a first status line reading "not yet implemented", "not implemented", "plan pending", "awaiting plan", "implementation not started", "awaiting review" or "draft" (grep of the first `status` line per file at HEAD). I did not check each against the cluster code.

**The adopter that came closest to the hypothesis built it on top.**
- Smana's verification document has a "Design criterion | Result" table (PASS lines) written after a live deploy, plus a findings list. It says why it exists: "a design sentence … can be read by three reviewers, restated in a plan, implemented faithfully, and still be false."
- That is design, then check against reality, then a checklist with status, done per feature.
- It is not rolled up across features, and the spec it verifies keeps its stale status.

**Nomi built the roll-up instead.**
- An index with a seven-state legend (✅, 🚧, ⏳, 🧊, 📋, ⛔, 📎), gates that refuse new documents without status, and a ledger of decided-but-undelivered items.
- It did this outside Superpowers' directories and stopped using the Superpowers plan directory.

**Reading.**
- Superpowers supplies the first half of the hypothesis (written wishes and decisions, per feature) and an in-session compliance check.
- The persistent "where things stand" checklist is exactly what users keep asking for (#1075, #1192, #2332) and what serious adopters build themselves.

## Costs, limits, and where it does not apply

- **Context.**
  - The bootstrap (3,192 bytes at v7.0.2) is injected at every startup, clear and compaction.
  - Skills are loaded on demand, but SKILL.md files run up to the 20,000-byte test limit, and 143 KB of SKILL.md in total at v7.0.2.
  - The maintainers measured real costs: "a real session's dispatch hit 42k chars of which 99% was pasted history" (SDD SKILL.md); "a real session's final-review fix wave cost more than all its tasks combined" (final-review.md line 20–21).
- **Ceremony per change.**
  - Before v6.3.0, every change went through spec, approval, plan, approval, then execution with per-task reviews.
  - Since v6.3.0 and v7.0.0 small changes get a short design in chat. Users still report the questions as heavy (#2530, #781 "The approval process is too cumbersome").
- **Files to keep up.**
  - Two new markdown files per feature, never updated by the method. Plans are long: the method's own 17 plans averaged about 800 lines (13,608 lines deleted in `9f4bd1b`).
  - Adopters reach 40–90 files in a few months with no index unless they build one.
- **Drift risk: high for status, low for intent.**
  - Specs are accurate at approval time and are not maintained.
  - Plans go stale at once, since checkboxes stay unticked.
  - The method's own README drifts from its skills: README@22f0b463 line 314 says plans have "bite-sized tasks (2-5 minutes each)" with "complete code", but v6.4.2 replaced "2-5 minutes" and removed full code. Line 361 says "two-stage review (spec compliance, then code quality)", but v6.0.0 merged the two reviewers.
- **Lock-in: low.**
  - The artefacts are plain markdown, and adopters swap or ban them easily (Smana migrated in, NEXUS out).
  - Behaviour, though, changes with every plugin update. One reporter could not patch locally "because the plugin is version-pinned — a local edit is erased on the next update" (#2253).
- **Where it fits.**
  - One person or a small team building features, one branch at a time, who wants the model held to TDD, review and evidence, and wants a written design they approved.
  - Strong when the work has a testable spec.
- **Where it does not fit.**
  - Projects that need a cross-feature view of status, a backlog, a roadmap or handoff between sessions (#1192, #931).
  - Long-running products where specs must stay true.
  - Parallel agents on one plan (SDD forbids parallel implementers; Agent Teams support is requested in https://github.com/obra/superpowers/issues/429, open).
  - Teams that do not want plan files in git (#337; PR #2016 declined).
  - Repositories with strict public-doc hygiene (NEXUS).

## Claims versus evidence

- **Author says** "Steps use checkbox (`- [ ]`) syntax for tracking" (writing-plans SKILL.md line 59).
  - Not backed. No executor ticks them. 6 of 630 boxes were ticked in the method's own 17 deleted plans. Adopters: 0/2,322 (The Anchor), 70/1,918 (LexCraft), 151/2,198 (Smana).
  - Maintainers acknowledge it in #1075 (open) and draft PR #2395 ("needs evals").
- **Author says** "delete this plan's workspace — the git history is the record now" (final-review.md).
  - Contradicted for deferred items and rulings. "git records what was done, not what was deliberately left undone" (comment on #2253, 2026-09-27).
  - Fixed only on `dev` (`e283bd9`).
- **Author says** "It's not uncommon for your agent to work autonomously for a couple hours at a time without deviating from the plan" (README line 44).
  - Not testable from repositories. The release notes cite maintainers' own evals and donated sessions (for example "In our evals … roughly twice as fast and … almost 50% fewer tokens", v6.0.0).
  - Those evals live in a separate repository (prime-radiant-inc/superpowers-evals) that I did not read.
- **Author says** Superpowers is "a complete software development methodology" (README line 3).
  - Partly backed. It is complete for one feature on one branch.
  - Issues #1192, #1515, #551 and #2332 show users missing roadmap, project memory, QA evidence and status layers. The maintainers consolidated these into #2398 ("Master tracking ticket for configurability", open) rather than adding them.
- **Author says** SDD is mandatory on capable harnesses (v5.0.0).
  - Reversed in v6.4.1. Native inline execution is offered again, and the old inline skill "measured the same as running with no plugin at all".
- **Author says** spec and plan reviewer subagent loops improve quality (v5.0.0).
  - Reversed in v5.0.6: "identical quality scores regardless of whether the review loop ran".
- **Scouting lead:** "v7.0.0 made the `.superpowers/sdd` workspace plan-scoped." The release notes put this in v6.2.0 (2026-07-23).
- **Scouting lead:** Nomi's plan stream ran 2026-08-01 to 2026-09-04. I measured 128 commits from 2026-08-01 to 2026-09-05 (last `29f345bb8`, 2026-09-05), with 53 plan files.
- **Scouting lead:** 687 commits and 84 Claude trailers. Confirmed for `main`. `dev` has 1,213 commits.

## Notable excerpts

- "Nothing gets built until your human partner approves the design doc: the short one for a small change, the full one for a project." (`skills/brainstorming/SKILL.md`@22f0b463, lines 269–271)
- "The spec is the binding authority, the plan is its argument, and your judgment settles what neither answers. Record every decision in the ledger as `Ruling: <what you decided> — <why> — <what it costs if wrong>`" (`skills/subagent-driven-development/SKILL.md`@22f0b463, "Rulings, not stalls")
- "A ruling that dies with the workspace was a decision made in secret." (`skills/subagent-driven-development/references/final-review.md`@22f0b463, line 41–42)
- "A plan is the set of decisions the implementer cannot make alone. A plan longer than the code it describes has written the code instead." (`skills/writing-plans/SKILL.md`@22f0b463, "What a Step Contains")
- "all checkboxes stay `- [ ]` even after full implementation. In my case — 5 plans, 265+ checkboxes, all showing 0% despite projects being complete with 30+ commits." (https://github.com/obra/superpowers/issues/789, 2026-03-17)
- "This becomes a problem when a user returns after a few days and wants to know: *Is there anything left to do?* Currently, the only way to verify is to cross-reference git log against each plan file manually." (https://github.com/obra/superpowers/issues/1075, 2026-04-07)
- "The next morning the human went looking for the record of those deferred items … and found nothing. Not in the worktree (workspace deleted), not in git history, not in the PR." (https://github.com/obra/superpowers/issues/2253, 2026-09-04)
- "The plans themselves are durable … What's not durable is everything *around* the plans: which one is active, which is blocked and why, what the last session left half-done, what the next session should pick up." (https://github.com/obra/superpowers/issues/1192, 2026-04-16)
- "not everyone wants superpowers plan documents committed into their repo history, so writing-plans won't gain an unconditional commit step." (obra, on https://github.com/obra/superpowers/pull/2016, closed 2026-07-23)
- "The subagent review loop … doubled execution time (~25 min overhead) without measurably improving plan quality." (RELEASE-NOTES.md@22f0b463, v5.0.6)
- "a design sentence like *'the instance service account needs `cloudkms.cryptoKeyEncrypterDecrypter` and nothing else'* can be read by three reviewers, restated in a plan, implemented faithfully, and still be false." (Smana/cloud-native-ref `docs/superpowers/specs/2026-08-25-gcp-openbao-verification.md`@47d1eaa2)
- "CLAUDE.md instructs agents to run scripts nobody runs, `docs/specs/` looks like an active pipeline when all eleven directories in it are merged work" (Smana `docs/superpowers/specs/2026-08-18-superpowers-sdd-migration-design.md`@47d1eaa2, on the in-house method Superpowers replaced)
- "Do not write routine prompts, plans, handoffs, audit dumps, generated reports … into `docs/`, including `docs/superpowers/plans/`." (jasperfordesq-ai/Project-NEXUS `AGENTS.md`@7c62a34dce, line 110)

## Practice table

| practice | problems | seen surviving in adopters | citation |
|---|---|---|---|
| Brainstorm intent before building; design doc with why, goals, non-goals and anti-goals; human approval gate | P7, P6, P10 | yes (LexCraft, Smana, medTimer write specs through Nov–Dec 2026) | `skills/brainstorming/SKILL.md`@22f0b463 lines 229–283; LexCraft `CLAUDE.md` lines 133–135 |
| Dated spec file in `docs/superpowers/specs/`, committed | P6, P7, P12 | yes; the longest-lived artefact | brainstorming SKILL.md line 245; adopter table |
| Approaches section (options, trade-offs, pick, reason) | P6 | partly; adopters add ADRs or decision IDs on top | brainstorming SKILL.md lines 219–222; Smana `docs/superpowers/AGENTS.md`; LexCraft spec Status lines |
| Dated plan file with Global Constraints, Interfaces and Review Focus | P9, P7, P5 | partly; written per feature, then dropped by Nomi, The Anchor, legoESM, frank and OTGW | `skills/writing-plans/SKILL.md`@22f0b463; adopter table |
| Plan checkboxes "for tracking" | P1 | no (0–7% ticked except Nomi 31% and medTimer 52%, both hand-maintained) | writing-plans line 59; https://github.com/obra/superpowers/issues/1075 |
| Per-plan git-ignored ledger (`.superpowers/sdd/<plan>/progress.md`) for resume after compaction | P9, P11 (in session) | unknown; ignored by design, deleted at finish. Search estimates 40,192 committed files under `.superpowers/sdd`; Nomi committed one report | executing-plans SKILL.md lines 115–143; v7.0.0 note on repos committing ledgers |
| Rulings recorded instead of stalls; reported in the final chat message | P6, P10 | no durable trace in adopters (chat only) | SDD SKILL.md; https://github.com/obra/superpowers/issues/2253 |
| Deferred minors in the ledger; PR description only on `dev` | P3 | no (lost at workspace deletion in released versions) | final-review.md; `dev` `e283bd9` |
| Fresh implementer per task, task review (spec + quality), whole-branch review on the top model | P10, P2, P7 | unknown from repositories; Smana documents it as the workflow | SDD SKILL.md; Smana `docs/superpowers/AGENTS.md` |
| TDD iron law, watched failure, whole suite defines green | P2, P10 | unknown from file history | `skills/test-driven-development/SKILL.md` lines 31–37; v6.4.1 notes |
| Root-cause debugging; after three failed fixes, question the architecture | P2, P5 | partly; Nomi's own rule P1 ("third fix in 14 days → direction check") resembles it but is home-grown | systematic-debugging lines 14–17, 195; Nomi `CLAUDE.md`@af44312af |
| Verification before completion (fresh evidence per claim) | P10 | yes, in adapted form (Smana evidence table in `ship-it`; Nomi P3 rule) | verification-before-completion SKILL.md; Smana `docs/superpowers/AGENTS.md` |
| Isolated worktree per plan | P9 | yes (Smana: "Every task that changes files runs in a git worktree") | using-git-worktrees; Smana `docs/superpowers/AGENTS.md` |
| Model tier pinned per dispatch | P10, cost | unknown | SDD SKILL.md "Model Selection" |
| Always-on bootstrap injected each session | P4 | yes while installed; criticised (#1456, #2377) | `hooks/session-start`@22f0b463 |
| Diagnosing bad sessions from transcripts | P10, P11 | unknown (new in v6.4.1) | `skills/diagnosing-superpowers/SKILL.md` |

## Open questions and thin evidence

- **Repository-level adoption is unmeasured.** The file-count estimates (about 810k plan files) cannot be converted. The 1,000-hit sample gives 810 distinct repositories, suggesting a long tail of small repositories, but I did not classify them by size or age.
- **Behavioural practices are not visible in file history.** TDD discipline, review dispatch and model tiers cannot be confirmed or refuted from git. Commit messages in Nomi and LexCraft mention red-to-green evidence and reviews, but I did not sample them systematically.
- **Squash merges hide plan edits.** Smana and LexCraft squash-merge feature branches, so "touched once" may hide edits made on the branch. The per-plan touch counts are a lower bound.
- **Spec status was checked by status line only.** I did not verify each Smana spec against the code, so "21 stale" means they say "not yet implemented" or "awaiting plan". At least the openbao case is shown stale by its own verification file.
- **Plan-scoped workspaces in practice.** Whether users commit `.superpowers/sdd/` ledgers to keep the progress record is suggested by the v7.0.0 note that `sdd-workspace` stopped overwriting a committed `.gitignore` "(for example, to track `progress.md` ledgers)". I found only one committed file among adopters (Nomi).
- **Why Nomi stopped.** Its commit messages (Chinese) show a home-grown planning and gating system that predates and outgrew the Superpowers plan stream (`docs/plan/` from 2026-05-27). I found no single commit that says "stop using superpowers"; the `skills-lock.json` entries are still present at HEAD.
- **Unreleased fixes.** The `dev` branch (526 commits beyond `main`) may already change some findings: deferred items now go into the PR (`e283bd9`), and the checkbox ticking PR #2395 is still a draft. A later release could close P1 and P3 gaps.
- **The maintainers' evals** (prime-radiant-inc/superpowers-evals) back many release-note numbers. They were out of scope and not read.
