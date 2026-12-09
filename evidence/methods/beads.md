# Beads

Beads (`bd`) is a command-line issue tracker for coding agents. It stores issues with priorities, statuses and dependency links. `bd ready` lists the work with no open blockers. Agents are told to use it instead of markdown plans and TODO lists. Issues started as a JSONL file committed to git and now live in a Dolt database.

## Studied

- Main repository: https://github.com/gastownhall/beads (formerly steveyegge/beads, which redirects). HEAD `b9fabb2983135bf9bb8a5d318ca55f82f84d3cb5`, 2026-12-09, "docs(engdocs): re-review CI_CLEANUP_PLAN.md against current CI (#8697)". Studied on 2026-12-09.
- Size and age: 11,686 commits (`git rev-list --count HEAD`), first commit `704515125` 2025-10-11 "Initial commit: Beads issue tracker with security fixes", 145 tags from v0.9.1 (2025-10-14) to v1.4.0-rc.4 (2026-11-20). GraphQL on 2026-12-09 reported 29,519 stars, 1,984 forks, 3,062 issues and 5,495 PRs.
- Authors: `git shortlog -sn HEAD` gives Steve Yegge 4,742, matt wilkie 722, Julian Knutsen 691, coffeegoddd 485, then agent identities "beads/crew/emma" 386 and "beads/refinery" 247. 99 of the last 100 commits carry a Claude, Codex or Agent-Signature trailer. Another reader covers beads as a project, so this file covers the method and its adoption.
- Adopters checked in depth, using blobless clones and history read with git only:
  - steveyegge/efrit, HEAD a4d9001, 2026-07-04
  - quarto-dev/q2, HEAD d7626915, 2026-12-09
  - subsy/ralph-tui, HEAD c0424d7, 2026-11-04
  - Dicklesworthstone/ultimate_bug_scanner (UBS), HEAD 80c5efc, 2026-12-08
  - Dicklesworthstone/beads_viewer, HEAD 4bd0957, 2026-12-08
  - gastownhall/gastown, HEAD 94cc8228, 2026-11-12
  - atgreen/evergreen, HEAD 9f240e9d, 2026-11-22
  - abapify/adt-cli, HEAD b5d984b0, 2026-12-09
  - adrianco/retort, HEAD 88e27432, 2026-12-08, read as an evaluation harness that uses beads as an experiment factor, not as an adopter.
- Helper scripts, written outside the clones under `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/beads/`:
  - `adopter.sh` counts commits touching `.beads` against all commits, with first and last dates.
  - `stats.sh` gives the status, type and field-use distribution of `.beads/issues.jsonl` at a revision, using jq.
  - `age.sh` counts open, in-progress and blocked items by days since their last update.
- Code-search queries: listed under Adoption.
- Issues read: the 40 most-commented issues (GraphQL search `repo:gastownhall/beads is:issue sort:comments-desc`), plus keyword searches for "AGENTS.md in:title", "stale in:title", "pollution", "TodoWrite", "abandon OR switched away OR moved to" and "bloat OR overhead". The following were read in full, with their first comments: #2573, #2938, #429, #376, #243, #3135, #340, #225, #486, #295, #2139, #4404 and #5025.

## What it prescribes

**The artefacts and who writes them**
- `.beads/` in the project. At first this held a SQLite cache and the git-tracked `.beads/issues.jsonl` (README @ v0.9.1: "JSONL records stored in git, synced across machines"). It now holds a Dolt database: `.beads/embeddeddolt/` (embedded, the default) or `.beads/dolt/` (server mode). Both are gitignored.
  - README.md @ b9fabb2 says sync goes through `bd dolt push` / `bd dolt pull` to `refs/dolt/data` on the git remote. It also says "`.beads/issues.jsonl` is an export for viewers and interchange, not the source of truth or a backup".
- Agents write every record through the CLI.
  - README @ v0.9.1: "You don't use Beads directly as a human. Your coding agent will file and manage issues on your behalf."
  - Each issue has an id (hash-based since v0.20.0, e.g. `bd-a1b2`, hierarchical `bd-a3f8.1`), title, description, `design`, `acceptance_criteria`, notes, status (`open`, `in_progress`, `blocked`, `deferred`, `closed`), priority 0–4, type and labels.
  - Types (`docs/cli-reference/types.md` @ b9fabb2): bug, task, feature, chore, epic, decision, spike, story, milestone, plus system types.
  - Dependencies: `blocks`, `parent-child`, `discovered-from` and `related`. Later additions are `tracks`, `until`, `caused-by`, `validates`, `relates-to` and `supersedes` (`docs/cli-reference/dep.md` @ b9fabb2).
- A managed block in AGENTS.md and CLAUDE.md, between `<!-- BEGIN BEADS INTEGRATION -->` markers. `bd init` writes it and `bd setup <agent>` refreshes it.
  - Templates at b9fabb2: `internal/templates/agents/defaults/beads-section.md` (131 lines, full profile) and `beads-section-minimal.md` (53 lines).
  - Since v0.61.0 the markers carry a version and hash (`v:1 profile:minimal hash:…`), so `bd` can detect a stale block (CHANGELOG.md @ b9fabb2, line 12127, "Prime SSOT").
- Hooks and skills. `bd init` "also installs the project Claude Code, Codex, and Cursor integrations" (README @ b9fabb2).
  - In abapify/adt-cli the single `bd init` commit `6205d18b` (2026-11-20, #368) wrote 10 files and 406 lines: `.agents/skills/beads/SKILL.md`, `.claude/settings.json` hooks, `.codex/hooks.json`, `.cursor/hooks.json`, `.cursor/rules/beads.mdc`, `.gitignore`, `AGENTS.md` (+80) and `CLAUDE.md` (+77).
- `bd prime`, run from SessionStart and PreCompact hooks, prints the workflow context. `docs/cli-reference/prime.md` @ b9fabb2: "MCP mode: Brief workflow reminders (~50 tokens) / CLI mode: Full command reference (~1-2k tokens) … Designed for Claude Code, Gemini CLI, and Codex SessionStart hooks to prevent agents from forgetting bd workflow after context compaction". A project can override it with `.beads/PRIME.md`.
- Persistent memories: `bd remember` / `bd recall` / `bd forget`, added in v0.58.0 on 2026-03-02 (CHANGELOG line 12302). They are stored in the database and injected by `bd prime`. The minimal template says: "Use `bd remember` for durable project facts — not per-tool memory files".

**The loop.** From the template `beads-section.md` @ b9fabb2, "Workflow for AI Agents":
1. "Check ready work: `bd ready`".
2. "Claim your task atomically: `bd update <id> --claim`".
3. "Work on it".
4. "Discover new work? Create linked issue … `--deps discovered-from:<parent-id>`".
5. "Complete: `bd close <id> --reason "Done"`".

The "Session Completion" protocol, first called "land the plane" (Yegge in #225, 2025-11-06), adds four steps:
1. "File issues for remaining work".
2. Run quality gates.
3. Update issue status.
4. Sync and push according to the active profile, then hand off.

**Rules.** The full template says:
- "✅ Use bd for ALL task tracking"
- "❌ Do NOT create markdown TODO lists"
- "❌ Do NOT use external issue trackers"
- "❌ Do NOT duplicate tracking systems"

The minimal template adds "do NOT use TodoWrite, TaskCreate".

**Hygiene and lifecycle commands** listed in the template:
- `bd defer` / `bd supersede`.
- `bd stale` (default 30 days), `bd orphans` and `bd lint`.
- `bd human <id>` "to flag for human decisions".
- `--acceptance` / `--design` fields and `--validate`.
- `bd formula` / `bd mol pour` for templated workflows ("molecules").
- `bd admin compact` for semantic "memory decay" of closed issues, `bd flatten` for squashing history, and `bd rules audit` / `bd rules compact` for `.claude/rules/*.md`.

**Roles.** The template defines agent context profiles: "Conservative (default)", "Minimal" and "Team-maintainer". Only the last may commit and push at session close. The method gives the human three things:
- `bd human`: "the ~15 essential commands that human users need most often" out of "70+ commands" (`docs/cli-reference/human.md` @ b9fabb2).
- Labels for human-needed items.
- Third-party viewers such as beads_viewer.

There are 119 files under `docs/cli-reference/` @ b9fabb2.

**What it says it solves, in its own words**
- README @ v0.9.1: "Your agents will use issue tracking with proper epics, rather than creating a swamp of rotten half-implemented markdown plans."
- Also README @ v0.9.1: "solving their amnesia when dealing with complex nested plans. They can trivially query the ready work, orient themselves, and land on their feet as soon as they boot up."
- And: "Agents using Beads will no longer silently pass over problems they notice due to lack of context space -- instead, they will automatically file issues for newly-discovered work as they go. No more lost work, ever."
- README @ b9fabb2: "Beads provides a persistent, structured memory for coding agents. It replaces messy markdown plans with a dependency-aware graph, allowing agents to handle long-horizon tasks without losing context."

## Problems it addresses

**P1 (what is done and what remains)**
- What the method says: `bd ready`, `bd list` and `bd show` answer "what is open, what is unblocked, what is closed", and the human can "check on things" with them (README @ v0.9.1).
- Reading: it answers this only for work that has been filed. It records claimed status, not verified status.
- Adopters show status rot:
  - quarto-dev/q2 froze with 38 `in_progress` items, the oldest last touched 2025-12-02, six months before the freeze on 2026-06-08 (`age.sh` on `.beads/issues.jsonl` @ bfab083a).
  - UBS has 63 `in_progress` items at HEAD, the oldest from 2026-09-02.
- The method has no link from an issue to checked product behaviour. Adopters that wanted one built it themselves (see the hypothesis section).

**P3 (deferred items vanish)**
- What the method says: this is the core claim. Use `discovered-from` links, file follow-ups at session close, use `bd defer`, and banned markdown TODOs.
- Reading: deferred items do get captured.
  - In q2, 344 of 1,147 issues carry `discovered-from` links (`stats.sh`, q2 HEAD).
  - Captured items then pile up: q2 had 372 open-like items at its freeze, 263 of them untouched for more than 30 days and 96 for more than 90 days.
  - `bd stale` exists, but nothing in the adopters shows it being run on a schedule.
- So the method moves the problem from "vanish" to "accumulate".

**P4 (instructions keep growing)**
- What the method says:
  - #340 (2025-11-19) asked for detailed instructions to move out of AGENTS.md "to prevent context pollution". It was resolved by restructuring beads' own AGENTS.md, from 963 to 626 lines.
  - #295 (2025-11-12) measured the MCP server at 10.5k tokens and led to hooks plus `bd prime`.
  - #2139 (2026-02-26) found init/setup/prime overlap "wastes ~300 tokens/session". It led to "prime SSOT" and the minimal profile.
  - v1.0.0 added `bd rules audit` and `bd rules compact` (CHANGELOG line 11954).
- Reading: the tool shrank its own footprint over time, but it still adds blocks to every agent file.
  - evergreen's AGENTS.md is 635 lines and carries two separate "Beads Issue Tracker" sections: the managed block at line 573 and a "BEGIN BEADS CODEX SETUP" block at line 613 (`git show HEAD:AGENTS.md`). This is the duplication reported in #5161.

**P6 (decisions do not persist)**
- What the method says: there is a `decision` issue type (v0.50.0), `supersedes` links (`docs/core-concepts/graph-links.md`), `--design` fields and `bd remember`.
- Reading: adopters do not use the decision features.
  - 0 issues of type `decision` and 0 `supersedes` links in q2, UBS, beads_viewer and efrit at HEAD (jq over `issues.jsonl`).
  - Decisions live in free-text descriptions and in separate plan files (q2 `claude-notes/plans/`, 2,276 files).
  - efrit deleted closed issues in bulk: 285 deletions with reason "cleanup" between 2025-11-27 and 2025-12-03 in `.beads/deletions.jsonl` @ a4d9001.
  - Whatever reasoning sat in those closed issues was removed from the live tracker. Inferred: it is recoverable only from git history.

**P9 (work sizing and handing out)**
- What the method says: claims are atomic (`--claim`), ids are hash-based so parallel agents do not collide (v0.20.0), and `bd ready` computes the ready set.
- Reading: this is the strongest fit, and multi-agent use is real. evergreen's `.beads/interactions.jsonl` logs 1,152 field changes across 826 distinct issues, including 722 closures, between 2026-09-02 and 2026-10-08.
- Claim leaks are the visible failure: `in_progress` items left orphaned (see P1).

**P11 (overwhelm over time)**
- What the method says: compaction ("memory decay") and `bd stale`.
- Reading: adopters' trackers grow into the hundreds or thousands (q2 1,147, then 3,147 strands in braid at HEAD; beads_viewer 781).
- The beads tool itself became a source of overwhelm for some users. #2938 is titled "Beads feels painful to use" and its author logged "at least 9.5h" of tool care.

**P12 (document sprawl)**
- What the method says: "replaces messy markdown plans".
- Reading: this happens partly.
  - efrit consolidated docs from 27 files to 10 a week after adopting (`a5f49bb`, 2025-11-28, "Deleted 20 files of cruft (design docs, implementation plans, stale status)"). STATUS.md, which called itself the "Single source of truth for Efrit's current state", was deleted.
  - q2 kept writing plans alongside the tracker: plan files dated 2026-10 number 182 and 2026-08 number 178. Its AGENTS.md says "We use plans for additional context and bookkeeping … reference the plan file in the strands" (AGENTS.md @ d7626915, lines 69–71).

**P10 (trust and review)**
- What the method says: almost nothing. There are `bd human` labels for human decisions, and the Conservative profile does not commit without permission.
- Reading: closure is self-reported by the agent through `--reason`. Nothing checks that a closed issue is really done.

**P5, P7, P8 and P2**
- The method does not address these directly.
- P8 shows up inside the tool itself: stale managed blocks (#2139: "Projects initialized months ago still carry stale instructions (e.g., `bd sync` which is now a no-op)").
- ralph-tui's AGENTS.md (146 lines) still instructs `br ready` and `br create` at HEAD c0424d7. Yet `.beads/issues.jsonl` has not changed since 2026-01-23, over 9 months of continued commits.

## How it changed over time

From CHANGELOG.md @ b9fabb2 (line numbers given), the commits named, and the issues.

- **2025-10-11/14, v0.9.0–0.9.1.** SQLite cache plus git-tracked JSONL, four dependency types, `bd ready`. README @ v0.9.1 tells the user to add one line to CLAUDE.md: "We track work in Beads instead of Markdown. Run `bd quickstart`".
- **2025-10-20, v0.10/0.11.** `bd onboard` writes agent docs (CHANGELOG line 16961: "Bootstrap workflow: Add 'BEFORE ANYTHING ELSE: run bd onboard' to AGENTS.md").
- **2025-10-30, v0.20.0.** Hash-based ids replace sequential ids to stop multi-clone collisions (line 16664). A per-workspace daemon registry also arrived.
- **2025-11.**
  - MCP server context cost complaint: #295 (10.5k tokens) leads to hooks plus `bd prime`.
  - The "land the plane" session-end protocol is added (#225 comment, 2025-11-06).
  - Agents keep reverting to the built-in TodoWrite: #429 (2025-11-30), #486 (2025-12-08). Yegge's answer in #486 points to "`bd prime` runs on SessionStart AND PreCompact to reinforce the workflow".
  - #376 (2025-11-25, "I want to love Beads but the AI generated docs make it impossible") leads to a rename of ARCHITECTURE.md.
- **2025-12.** Molecules, formulas and wisps (templated workflows) for Gas Town, Yegge's multi-agent orchestrator built on beads. Beads' own agent instructions move between files; the combined length of AGENTS.md, CLAUDE.md and AGENT_INSTRUCTIONS.md over time is under P4 in What happens in use.
- **2026-01-26.** Beads' own repository stops tracking `.beads/issues.jsonl` (`f4050946f`, "switch beads to dolt-native sync mode … Git becomes append-only ledger for completed work").
- **2026-02-14, v0.50.0.** "Dolt is now the default backend for new `bd init` projects" (line 12787). A `decision` type is added.
- **2026-02-23, v0.56.0.** "JSONL sync pipeline — the entire JSONL-based sync system … has been removed … `bd sync` is now a deprecated no-op" (line 12500).
  - The same release removed embedded Dolt (line 12498). An earlier removal of embedded mode in 0.49.x was "reverted post-release" (line 12872).
  - Embedded mode was later rebuilt by the Dolt team and is the default today (line 12053: "46 commits from the Dolt team … completing embedded Dolt support"; README @ b9fabb2).
- **2026-02-27.** Beads' own export is rebuilt "post-reap, post-pollution cleanup", with 704 issues (`385c0c031`).
- **2026-03-10.** `.beads/` is fully untracked from beads' own repository (`7993ed65c`, removing 15 files and 5,694 lines).
- **2026-03-02 to 2026-03-05, v0.58.0–0.59.0.** The SQLite backend is removed (line 12357). The daemon is removed (line 12255). `bd remember` arrives (line 12302).
- **2026-03.** Users report breakage and leave.
  - #2573, "Moving to dolt pretty much made beads unusable for me" (2026-03-13). Commenters report moving to "td and sidecar" and to beads_rust, or pinning v0.49.6 ("the last before the Dolt switch").
  - #2938 ("Beads feels painful to use", 2026-03-31) and #3135 ("Clarify git vs dolt as source of truth", 2026-04-08).
- **2026-03-15 to 2026-03-21, v0.61.0–0.62.0.** "Prime SSOT … versioned hash-based markers … for staleness detection" (line 12127) and `--agents-profile minimal` (line 12068). Gas Town concepts are removed from core (line 12080).
- **2026-04-02, v1.0.0.** `bd rules audit` and `bd rules compact`. A "Release stability gate" responds to upgrade breakage (line 11969, GH#2951).
- **2026-07 to 2026-11, v1.1–v1.4-rc.** Versioned beads, a Memory Beads proposal (#5877, 134 comments, the most-commented issue), the BDP protocol, `bd serve`, and Graph Preview.
- **2026-10-05.** Beads' own repository makes GitHub Issues the public tracker. AGENTS.md @ b9fabb2: "Maintainers also keep an internal bd ledger. It is optional for contributors and not a substitute for the GitHub issue." The change came in PR #7223 (`0773e6334`). It also added a guard: "root AGENTS.md at or under 20 KB".

Reversals: JSONL-in-git, which was the founding idea, was removed. Embedded Dolt was removed and then restored. The daemon and SQLite were removed. Each was answered by forks that kept the earlier design (Dicklesworthstone/beads_rust, created 2026-01-18: "local-first, non-invasive issue tracker storing tasks in SQLite with JSONL export for git collaboration"; 1,183 stars by GraphQL).

## Adoption in real repositories

**Code-search counts.** These come from the GitHub REST `search/code` API on 2026-12-09. They count files, not repositories. The API's `total_count` is an estimate. `.beads/issues.jsonl` is also written by forks (beads_rust `br`), so these counts are Beads-format adoption, not `bd` adoption.

| Query | Count |
|---|---:|
| `path:.beads filename:issues.jsonl` | 2,992 (matches the scouting lead's 2,992) |
| `path:.beads filename:config.yaml` | 2,840 (matches the lead) |
| `path:.beads filename:metadata.json` | 3,840 |
| `path:.beads filename:interactions.jsonl` | 996 |
| `path:.beads filename:deletions.jsonl` | 75 |
| `path:.beads filename:beads.db` | 28 |
| `"bd ready" filename:AGENTS.md` | 3,204 |
| `"bd ready" filename:CLAUDE.md` | 2,118 |
| `"BEGIN BEADS INTEGRATION"` (any file) | 4,504 |
| `"bd dolt push" filename:AGENTS.md` | 1,468 (Dolt-era template) |
| `"beads_rust" filename:AGENTS.md` | 341 |
| `path:.beads filename:issues.jsonl "dolt"` | 139 |
| `"br ready" filename:AGENTS.md` | not measured (rate limit) |

A 100-result sample of the `"bd dolt push" filename:AGENTS.md` query held 102 distinct repositories (sorted with `sort -u`). Most are small or recent. The largest by commit count were peterkc-io/beads (a copy of beads), fullofcaffeine/beadshx-public, trillium/brain, atgreen/evergreen (3,165 commits, 71 stars), lprior-repo/veloxide and abapify/adt-cli (1,685 commits). GraphQL `history.totalCount` was used for the commit counts.

Since v1.0 a Dolt-era adopter's issues are invisible in the git tree. They live in `refs/dolt/data`: `git ls-remote origin 'refs/dolt/*'` shows that ref on both evergreen and adt-cli. So file-search counts undercount current use, and the git history of `.beads/issues.jsonl` overstates current use, because many such files are frozen exports.

**Adopters checked**

| Repository | Size and age | Tracker artefacts added | Last touched | Status | What it looks like in use |
|---|---|---|---|---|---|
| steveyegge/efrit (Emacs agent; method author's own) | 632 commits, 2025-07-23 to 2026-07-04; 462 stars | `06f5dcb` 2025-11-21 "Initialize Beads issue tracker"; AGENTS.md "Issue Tracking with Beads" | `a4d9001` 2026-07-04 "beads: close ef-lx4c, ef-b10b", the repository's last commit | In use while the repository is active. 413 of 622 non-merge commits touch `.beads`; 171 touch only `.beads`; 135 have the subject "bd sync: <timestamp>" | 170 records: 167 closed, 3 open. 306 records in `deletions.jsonl` (285 "cleanup" by stevey, 2025-11-27 to 12-03), so closed work was purged. The tracker replaced STATUS.md and plans (`a5f49bb`). Activity is bursty: `.beads` commits ran 233 in 2025-11, 147 in 2025-12 and 31 in 2026-06 |
| quarto-dev/q2 (Quarto 2, Rust) | 5,726 commits since 2025-03-10; 330 stars | First beads mention 2025-11-21; JSONL committed `416f48a5` 2025-12-05 "sync beads jsonl file since it's now safe to do so" | `.beads/issues.jsonl` last `bfab083a` 2026-06-08 | **Replaced twice.** bd to beads_rust in `d0b8229c` 2026-01-31 ("attempt to migrate from bd to br"), two weeks before bd made Dolt the default. Then br to braid (an automerge CRDT tracker) in `bfab083a` 2026-06-08. `.beads/README.md` reads "⛔ FROZEN — migrated to braid" | 1,147 records at the freeze: 770 closed, 334 open, 38 in_progress. 263 of 372 open-like items were untouched for more than 30 days. 344 have discovered-from links. The ids were kept: "412 distinct `bd-` ids are referenced across 1141 locations in tracked source/plans/docs" (`claude-notes/plans/2026-06-08-braid-migration.md` @ bfab083a). The tracker's concepts survived; the storage did not |
| subsy/ralph-tui (Ralph-loop TUI; 2,478 stars) | 1,652 commits, 2026-01-11 to 2026-11-04 | In the initial commit `1003718`, 2026-01-11 | `3cf6e73` 2026-01-23 (merge); last record updated 2026-01-21 | **Dropped silently** after 12 days, with no removal commit. AGENTS.md still says "This project uses **br** (beads-rust)" at HEAD. Later work runs on GitHub-issue-numbered PRs (e.g. #424 "fix-420-brready-gate") | 165 records: 113 closed, 22 open, 30 tombstones, frozen. 1,040 commits in 2026-01 alone; the tracker kept up only during that bootstrap burst |
| Dicklesworthstone/ultimate_bug_scanner | 2,555 commits, 2025-11-16 to 2026-12-08; 319 stars | `cb00090` 2025-11-16 "Initialize Beads issue tracker"; moved to beads_rust `br` around `2cda34d` 2026-01-17 | `4a90162` 2026-12-06 | In use, but episodic. Monthly `.beads` commits against all commits: 2026-04 0/137, 2026-05 3/184, then 2026-09 60/552 and 2026-11 151/457. Daemon logs were committed by mistake until `6aa840c` 2026-05-05 "stop tracking Beads runtime artifacts" | 440 records: 310 closed, 54 open, 63 in_progress, 2 blocked. 139 have acceptance criteria. Big epics labelled `reality-check-20261006` audit the README against the code (see the hypothesis section) |
| Dicklesworthstone/beads_viewer (bv, a beads triage TUI; 1,744 stars) | 2,527 commits, 2025-11-26 to 2026-12-08 | 2025-11-27; moved to `br` around `df80ccd` 2026-01-17 | `566261f` 2026-11-28 | In use, episodic. `.beads` commits ran 591 of 833 in 2025-12, 223 of 469 in 2026-09 and 1 of 29 in 2026-10. 506 of 2,496 non-merge commits touch only `.beads` | 781 records: 774 closed, 5 open, 2 blocked. Closure clusters: 204 closed on 2025-12-16, 140 on 12-17 and 61 on 2026-09-02. 670 close reasons and 140 acceptance criteria. `reality-check-2026-09` epics carry "Vision goals served: Rows …" and "Done when" |
| gastownhall/gastown (orchestrator on beads; 19,048 stars) | 7,783 commits, 2025-12-15 to 2026-11-12 | Initial commit `4c782bc5` 2025-12-15 | `.beads` last `5d579367` 2026-05-14 | **JSONL removed from git.** `a98299b8` 2026-03-01 "ci: remove .beads/issues.jsonl blocking all PRs (#2226)", with a CI check "Reject issues.jsonl". `.beads/` now holds `backup/*.jsonl` and `PRIME.md` | `.beads` commits ran 1,061 in 2025-12, 63 in 2026-01, 129 in 2026-02, 92 in 2026-03, then 2 and 1. 1,101 of 6,667 non-merge commits touch only `.beads`. The tracker moved into Dolt and out of view |
| atgreen/evergreen (Common Lisp implementation) | 3,165 commits, 2026-08-10 to 2026-11-22; 71 stars | `385af64c` 2026-08-13 "bd init"; `.beads/hooks/*`, `config.yaml`, `interactions.jsonl` | `interactions.jsonl` last `38594384` 2026-10-08 | In use through the Dolt remote. Commit subjects citing `bliss-` bead ids: Aug 316/944, Sep 592/1,120, Oct 51/1,013, Nov 0/60. Commit bodies: Oct 722/1,013, Nov 57/60. Ids moved from subjects to PR bodies after `6266499c` 2026-10-04 "Adopt a branch-and-PR workflow" ("Claim or create the Bead, then create a … branch such as `fix/<bead>-<topic>`") | 826 issues touched and 722 closures in 5 weeks (interactions log). "Record completed overnight Beads work" (`fb2a46ea`). The `sync.remote` fix `4ca41a11` says `bd bootstrap` "fails on every fresh clone" with a bad remote |
| abapify/adt-cli (SAP ABAP tooling) | 1,685 commits since 2024-10-07; 31 stars | `6205d18b` 2026-11-20 "bd init" (10 files, +406 lines); `.beads/*` gitignored; `refs/dolt/data` on origin | 2026-11-20 config follow-ups (`63b77252`; a pre-push guard added in `cb6705fa` and reverted in `56615253` the same day) | Too new to judge (3 weeks). It shows the current footprint of an install. AGENTS.md says "The canonical Beads guidance lives in `.agents/` … managed blocks are generated per runtime and must not diverge from it" | Commit messages since adoption cite `adt-` ids (e.g. "adt-25n" ×6), so the tracker is in use but not visible in the tree |
| adrianco/retort (agent experiment harness; 217 stars) | 875 commits since 2026-04-10 | Uses `tooling: beads` vs `none` as an experimental factor, not an adopter | n/a | n/a | `experiments/adrianco/experiment-1/results.md`: single-session REST CRUD tasks, n=1–3 per cell. Beads runs mostly cost more and took longer; pass rates were mixed. README line 92: "`beads` tooling +10% … `beads` measurably *adds* cost". These are short tasks, so they do not test the long-horizon claim |

## What happens in use

**What survives across adopters**
- The id-plus-dependency graph and `ready` survive, even when the bd tool does not.
  - q2 carried its `bd-` ids through bd to br to braid, with "1051 / 1051" dependencies preserved (migration plan @ bfab083a).
  - UBS and beads_viewer kept the format after moving to beads_rust.
  - The idea of "a queryable graph of small issues, ids cited in commits" is the durable part. Commit and PR references to bead ids are common: evergreen bodies 722/1,013 in Oct 2026; q2 subjects like "(bd-jby1i)".
- Agent-written close reasons and acceptance criteria survive where the owner insists on them.
  - beads_viewer: 670/781 close reasons. UBS: 139 acceptance criteria.
  - efrit has close reasons as terse as "Closed".

**What gets dropped or replaced**
1. *Git-tracked JSONL as truth.* Beads itself dropped it (v0.56.0). Gastown deleted it from git and blocks it in CI (`a98299b8`). The adopters who wanted git-visible issues left bd for beads_rust (q2, UBS, beads_viewer, ralph-tui) or for a CRDT tracker (q2 to braid).
   - Users in #2573 and #2938 report data loss, a "tasks disappear" effect, and hours spent repairing the tool after the Dolt move.
2. *Using the tracker continuously.*
   - ralph-tui stopped after 12 days.
   - UBS went quiet for months (Feb–Aug 2026: 13 `.beads` commits against 419 total) and then came back for planning bursts.
   - beads_viewer and efrit show the same burst pattern.
   - Inferred: the tracker gets used heavily when an owner runs a planning or "reality check" pass, then drifts while agents just ship.
3. *"Only the tracker, no markdown."* q2 kept 2,276 plan files and links them from issues. beads_viewer and UBS keep big planning documents (e.g. `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md`) and derive beads from them ("Synchronize 34 new open beads and 79 dependency edges via br", `7393a06`). Plans did not die; they became the source that issues are generated from.
4. *Lifecycle features.* `decision` type, `supersedes`, `bd remember`, molecules and `bd human` do not appear in the adopters' git artefacts (0 decision issues, 0 supersedes in four trackers). Caveat: `bd remember` data lives in the database, which is not visible in git.
5. *Closed-issue retention.* efrit purged 285 issues as "cleanup". The method's own compaction summarises closed issues by design ("memory decay").

**Tracker as git noise.** Commits that touch only `.beads/`, as a share of non-merge commits:

| Repository | Share |
|---|---|
| efrit | 171/622 (27%) |
| beads_viewer | 506/2,496 (20%) |
| gastown | 1,101/6,667 (17%) |
| ralph-tui | 160/1,287 (12%) |
| UBS | 246/2,504 (10%) |
| q2 | 150/4,960 (3%) |

This was measured by listing each commit's paths with `git show --name-only` after `git log --no-merges -- .beads`. The Dolt move was partly meant to stop this noise and the merge conflicts (#376; `f4050946f`).

**Agent compliance is fragile.** Several issues report agents ignoring the tracker and using built-in todo tools: #225 "Finding Claude is struggling to use bd consistently", #429 and #486. The fixes were hooks (`bd prime` at SessionStart and PreCompact), a skill, and stronger template wording ("do NOT use TodoWrite, TaskCreate").

**Instruction size (P4) in beads' own repository.** Combined lines of AGENTS.md, CLAUDE.md and AGENT_INSTRUCTIONS.md, from `git show <tag>:<file> | wc -l`:

| Tag | Date | Combined lines |
|---|---|---:|
| v0.20.1 | 2025-10-31 | 908 |
| v0.24.0 | 2025-11-20 | 1,008 |
| v0.30.1 | 2025-12-16 | 1,211 |
| v0.49.6 | 2026-02-07 | 517 |
| v1.1.0 | 2026-07-03 | 914 |
| HEAD | 2026-12-09 | 254 at root (AGENTS 245, AGENT_INSTRUCTIONS 9) |

At HEAD, nested `cmd/bd/AGENTS.md` (102 lines) and `engdocs/AGENTS.md` (45 lines) sit behind a routing table, with a docsync size guard (`0773e6334`). The project went through bloat, consolidation, regrowth, and then routing plus a hard cap.

## Intent and status: the hypothesis

Hypothesis: "write the high-level wishes or decisions, investigate each for where the product does or does not fit, and turn that into checklists that show where things stand".

**What Beads itself provides:** the bottom half only. Issues have `acceptance_criteria` and `design` fields and `--validate` checks "description completeness". Epics hold children, and `bd ready` / `bd list` show where the work stands. Beads has no artefact for high-level wishes and no step that compares the product to them. Status is the agent's claim (`bd close --reason`), not a check result. The method's charter scopes this out on purpose. `engdocs/PROJECT_CHARTER.md` @ b9fabb2: "Beads owns issue tracking primitives … should not encode orchestration-layer policy".

**What adopters built on top**, in the two Dicklesworthstone repositories, which use the beads_rust fork:
- In beads_viewer, wishes are the README's promises, numbered as "vision goals". A "reality check" investigates each against the code with file and line evidence. Every gap becomes a beads epic.
  - Example: bv-283r says the README "describes a four-strategy correlation engine … The code runs one strategy. `Correlator` (`pkg/correlation/correlator.go:16-36`) constructs only the co-commit extractor".
  - Each epic has "Vision goals served: Rows 16, 24, 25, 28, 30" and "Done when: Child tasks closed; … `--robot-history | jq .stats.method_distribution` shows `explicit_id >= 6`" (`.beads/issues.jsonl` @ 4bd0957).
  - The plan document `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` @ 4bd0957 keeps "The five reality-check answers": "What actually works right now?", "What does NOT work…", "What blocks us right now?" It also records the tracker baseline ("773 total issues (766 closed, 5 open, 2 blocked …)").
  - Tasks such as bv-kaxg.7 "re-scored vision checklist" and bv-oonu.11 "Re-run the complete vision acceptance against source and packaged binary" (open) close the loop.
- UBS runs the same pattern: epic `ultimate_bug_scanner-mj1j`, labelled `reality-check-20261006` (43 issues).
  - It has an "Objective and current reality" section with measured evidence ("manifest 490/490; core 427/427").
  - Its anti-gaming rules: "These need independently authored probes and fixes, not new headings, a weakened gate, changed expectations or closed-count progress"; "Plan/report/graph edits are not implementation progress".

**How well it works.** In beads_viewer the reality-check passes closed most of their epics (10 of 12 reality-check-labelled epics are closed at HEAD; the 2 still open are bv-apal and bv-oonu). The November plan section reports "8/8 Actionable Beads Closed" with only hardware-blocked items left. In UBS, many probe and implementation pairs remain `in_progress` (63 items). That pattern is the "claimed in progress, not finished" risk.

This is the strongest real-world instance found of the hypothesis on a tracker. Two cautions:
- It is the adopter's own layer: a planning document plus labels plus discipline, not part of Beads.
- It appears in one owner's repositories. Neither q2, efrit, gastown, evergreen nor ralph-tui shows a wishes-to-checklist audit in its tracker.

## Costs, limits, and where it does not apply

**Ceremony**
- Every unit of work means create, claim, close and sync.
- 10–27% of commits in four of six adopters touch only the tracker (figures above).
- Session-close protocol: file follow-ups, run gates, update statuses, push.

**Context load**
- MCP mode cost 10.5k tokens (#295).
- CLI `bd prime` is "~1-2k tokens" plus memories, which have caps since memories "can exceed what a session-start hook host will ingest, and hosts truncate silently" (`prime.md` @ b9fabb2).
- Managed blocks are 53–131 lines per agent file, often duplicated across AGENTS.md, CLAUDE.md, a Cursor rule and a skill (adt-cli `6205d18b`; evergreen's AGENTS.md has two blocks).

**Tool-maintenance load and lock-in**
- The tool changed storage three times in 14 months: SQLite plus JSONL, then Dolt server, then embedded Dolt.
- Upgrades needed migrations ("exactly one designated clone runs `bd migrate schema`", README @ b9fabb2).
- Issue reports describe hours of tool care: #2938, "at least 9.5h" and "I've banned my agents from running `bd doctor`".
- Users report data loss (#2573: "2+ complete database wipes").
- After v1.0 the data sits in a Dolt database and in `refs/dolt/data`, which ordinary git and GitHub tools do not show (#3135 comment: "this ref is not easily visible on GitHub").
- Leaving means an export and import. q2 had to write a migration plan and keep ids stable.

**Drift risk**
- Statuses rot: in_progress items stay open for months (q2, UBS).
- Instructions rot: ralph-tui still instructs `br` with no tracker activity for over 9 months, and #2139 found stale blocks.
- Checks can misfire: #5025 reports `bd doctor --check=pollution` scoring legitimate work as test pollution at a "100% false-positive rate" and offering deletion.

**Who it suits and where it does not apply**
- It suits a single owner or small team running many parallel agents on one repository over weeks, where the main pain is handing out work and capturing follow-ups. Gastown and evergreen are the clearest cases: hundreds of issues closed per month.
- It suits less well:
  - teams that already have a public tracker. Beads' own repository moved public tracking to GitHub Issues and kept bd as an optional "internal ledger".
  - short single-session tasks (retort's cost result).
  - people who want the plan readable in the repository as text.
  - projects whose real need is "is the product what I wanted", which Beads does not answer.

## Claims versus evidence

- **Author says: "No more lost work, ever" (README @ v0.9.1).** Partly backed. Follow-ups are captured: 344 discovered-from links in q2. But captured work accumulates unprocessed (q2: 263 of 372 open-like items untouched for more than 30 days at the freeze). Closed work is sometimes purged (efrit: 285 "cleanup" deletions). Users reported real data loss after the Dolt move (#2573, #3135).
- **Author says: agents "will use it spontaneously" (README @ v0.9.1).** Contradicted by issues #225, #429 and #486, which report agents reverting to TodoWrite. The project's own answer was hooks and stronger instructions.
- **Author says: "replaces messy markdown plans" (README @ b9fabb2).** Partly backed: efrit `a5f49bb` deleted 20 doc and plan files. Contradicted in q2, which keeps 2,276 plan files with issues pointing at them. In beads_viewer and UBS, plans are the generator of issues, not replaced by them.
- **Author says: "Zero Conflict: Hash-based IDs … prevent merge collisions" (README @ b9fabb2).** Backed for ids. But git-tracked JSONL still produced conflicts and CI blocks: gastown `a98299b8` "blocking all PRs", #376 "I still end up with merge conflicts, a locked database, and lost issues". That is why sync moved to Dolt.
- **Author says: "Compaction: Semantic 'memory decay' … to save context window" (README @ b9fabb2).** No adopter evidence of semantic compaction in use was found. #243 notes that compact "seems to require an Anthropic key".
- **Scouting lead: "Thoughtworks Radar notes the weight gain".** Not verified; no repository source was found.
- **Scouting lead: commit counts "steveyegge 4,805 plus 'Steve Yegge' 1,934".** My `git shortlog -sn HEAD` gives "Steve Yegge 4742". The lead's split by identity differs from name-based shortlog; not reconciled.
- **Scouting lead: q2 has "335 commits from 2025-12-05 to 2026-09-21".** Confirmed (335). But the q2 tracker was beads_rust from 2026-01-31 and braid from 2026-06-08; the 2026-09-21 commit `a9078562` ("Replace CLAUDE.md with AGENTS.md as canonical agent instructions") changed only `.beads/README.md` (2 lines).
- **Scouting lead: ralph-tui "178 commits from 2026-01-11 to 2026-01-22 (stopped)".** Confirmed (178; the last is a merge on 01-23).
- **Scouting lead: UBS "496 commits in .beads … (active)".** Confirmed (496), but it has been on beads_rust since about 2026-01-17 and its use is episodic.

## Notable excerpts

- "Your agents will use issue tracking with proper epics, rather than creating a swamp of rotten half-implemented markdown plans." (README.md @ v0.9.1)
- "You don't use Beads directly as a human. Your coding agent will file and manage issues on your behalf." (README.md @ v0.9.1)
- "`.beads/issues.jsonl` is an export for viewers and interchange, not the source of truth or a backup." (README.md @ b9fabb2)
- "❌ Do NOT create markdown TODO lists … ❌ Do NOT duplicate tracking systems" (internal/templates/agents/defaults/beads-section.md @ b9fabb2)
- "Use `bd remember` for durable project facts — not per-tool memory files, which fragment across accounts" (internal/templates/agents/testdata/managed-section-minimal.md @ b9fabb2)
- "Maintainers also keep an internal bd ledger. It is optional for contributors and not a substitute for the GitHub issue." (AGENTS.md @ b9fabb2)
- "Beads development now happens within Gas Town using Dolt backend … Git becomes append-only ledger for completed work." (commit `f4050946f`, 2026-01-26)
- "Previous JSONL was stale from Feb 25 with pollution. Fresh export from clean Dolt: 704 issues." (commit `385c0c031`, 2026-02-27)
- "Projects initialized months ago still carry stale instructions (e.g., `bd sync` which is now a no-op)" (https://github.com/gastownhall/beads/issues/2139)
- "it feels like frequent bugs and sharp edges lead me to spend a bunch of time caring for beads itself instead of doing beads." (https://github.com/gastownhall/beads/issues/2938)
- "The problem is that TodoWrite is a built-in tool I'm trained to use … That default behavior overrides the project-specific beads instruction." (agent output quoted in https://github.com/gastownhall/beads/issues/486)
- "This project no longer uses beads. Issue tracking moved to **braid** on 2026-06-08. `.beads/` is kept only as a **read-only historical archive**" (quarto-dev/q2 `.beads/README.md` @ d7626915)
- "These need independently authored probes and fixes, not new headings, a weakened gate, changed expectations or closed-count progress." (UBS issue `ultimate_bug_scanner-mj1j`, `.beads/issues.jsonl` @ 80c5efc)
- "The reality check found: only 6 of ~40 commands emit `as_of` …" (beads_viewer epic bv-3n9s, `.beads/issues.jsonl` @ 4bd0957)
- "Deleted 20 files of cruft (design docs, implementation plans, stale status)" (steveyegge/efrit `a5f49bb`, 2025-11-28)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| All work as tracker issues; ban markdown TODOs and plans | P3, P12, P1 | partly (q2 and Dicklesworthstone keep plan docs; efrit dropped them) | beads-section.md @ b9fabb2; efrit `a5f49bb`; q2 AGENTS.md @ d7626915 l.69–71 |
| `bd ready`: compute unblocked work from a dependency graph | P9, P1 | yes (survives every fork and migration: br, braid) | README @ b9fabb2; q2 migration plan @ bfab083a ("`ready` / `blocked` parity") |
| Atomic claim (`--claim`, in_progress) | P9 | partly (used; stale in_progress leaks: q2 38, UBS 63) | template @ b9fabb2; `age.sh` results |
| `discovered-from` links for found work | P3 | partly (q2 344/1,147; UBS 21; beads_viewer 1; efrit and ralph-tui 0) | `stats.sh` @ HEADs |
| Session-close protocol ("land the plane") | P3, P11, P9 | unknown (not visible in git; closure bursts suggest batch closing) | template; #225 |
| Bead ids in commit messages | P1, P8 | yes (evergreen 722/1,013 Oct bodies; q2 subjects; adt-cli) | evergreen log; AGENTS.md @ b9fabb2 "(bd-abc)" |
| Hash ids for parallel agents and branches | P9 | yes | CHANGELOG v0.20.0 |
| Git-tracked `issues.jsonl` as shared truth | P1, P12 | no (removed by beads v0.56.0 and gastown `a98299b8`; kept only via forks) | CHANGELOG l.12500; gastown `a98299b8`; q2 `bfab083a` |
| Dolt storage plus `bd dolt push` to `refs/dolt/data` | P9 | yes in Dolt-era adopters (evergreen, adt-cli) | `git ls-remote` on both; evergreen `4ca41a11` |
| Managed AGENTS.md / CLAUDE.md block plus `bd prime` hooks | P4, P11 | yes, but duplicated and stale in places (evergreen two blocks; ralph-tui stale) | evergreen AGENTS.md l.573/613; #2139; #5161 |
| Acceptance and design fields, `--validate` | P7, P10 | partly (beads_viewer 140, UBS 139 acceptance; q2 3; ralph-tui 0) | `stats.sh` |
| `decision` type, `supersede`, graph links | P6 | no (0 in four trackers) | jq over issues.jsonl @ HEADs |
| `bd remember` memories injected by prime | P6, P4 | unknown (stored in the database, not in git) | CHANGELOG l.12302 |
| `bd stale` / `bd orphans` / `bd lint` hygiene | P3, P11 | unknown; the stale backlogs suggest not routinely | docs/cli-reference/stale.md; q2 ages |
| Compaction or purge of closed issues | P11, P4 | partly (efrit manual purge of 285; semantic compaction not seen) | efrit deletions.jsonl |
| `bd human` flags for human decisions | P10 | no visible use (0 issues labelled `human` in q2, UBS, beads_viewer, efrit and ralph-tui) | human.md; `stats.sh` label lists |
| `bd rules audit` / `compact` for rule files | P4 | unknown (not seen in adopters) | CHANGELOG l.11954 |
| Agent context profiles (conservative, minimal, team-maintainer) | P10 | yes (evergreen and adt-cli carry `profile:minimal` markers) | evergreen AGENTS.md l.573; adt-cli AGENTS.md l.34 |
| Adopter-added: README-promises "reality check" turned into epics with "Done when" | P7, P1, P8 | yes, in 2 repositories of one owner | beads_viewer `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md`; UBS mj1j |

## Open questions and thin evidence

- Dolt-era adopters keep their issues in `refs/dolt/data`, which I did not read: fetching Dolt refs needs the Dolt tool, which I did not run. For evergreen and adt-cli I therefore saw only commit references and the interactions log, not issue contents, statuses or staleness.
- Four of the six deep adopters with a visible tracker (UBS, beads_viewer, q2 after January 2026, ralph-tui at the end) ran the beads_rust fork, not bd. Their evidence speaks to the Beads *format and method*, not to the current `bd` tool. Two come from one owner, Dicklesworthstone, who also wrote the viewer and the fork.
- Code-search counts mix bd, br and copies of beads itself, and count files. `"br ready"` could not be measured (rate limit), so the bd and br split is unknown.
- How many adopters abandoned the tool: only qualitative evidence (#2573 commenters; q2; ralph-tui). No systematic measurement of repositories whose `.beads/issues.jsonl` stopped changing was attempted. That would be a useful next query: last-commit dates across a sample of the 2,992 files.
- Whether `bd stale`, compaction, `bd remember` and `bd human` get real use cannot be told from git.
- The retort experiment uses very small n on short tasks, so it says nothing about long-horizon benefit.
- The scouting lead's Thoughtworks Radar mention and the author's blog posts (ARTICLES.md lists them) were not read. Statements from them are not used here except as listed in ARTICLES.md @ b9fabb2.
