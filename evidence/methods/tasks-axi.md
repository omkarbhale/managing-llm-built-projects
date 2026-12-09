# tasks-axi

An agent-facing command-line tool (npm package `tasks-axi`) that makes small, targeted edits to a human-readable `backlog.md` (sections In flight / Queued / Done, one line per task, dependency edges, structured "holds"), so the model never rewrites the backlog file itself; extracted from, and mainly used by, the firstmate orchestrator.

## Studied

- Main repository: https://github.com/kunchenguid/tasks-axi, cloned in full. HEAD studied: `9401ff8` (2026-09-22, "chore(main): release tasks-axi 0.2.6 (#38)"). This is also the last commit: no commits from 2026-09-22 to the study date. Study date: 2026-12-09.
- Repository facts (GitHub API `repos/kunchenguid/tasks-axi`, 2026-12-09): created 2026-06-22, 77 stars, 59 forks, 39 open issues and PRs. 34 commits (`git rev-list --count HEAD`): kunchenguid 24, github-actions[bot] 9, escidmore 1 (`git shortlog -sne HEAD`). Nine tags, `tasks-axi-v0.1.1` to `tasks-axi-v0.2.6`.
- npm downloads (api.npmjs.org): 255,489 from 2026-11-09 to 2026-12-08; 1,017,527 from 2026-06-22 to 2026-12-08. Inferred: these count installs, not users. The skill runs the CLI through `npx -y tasks-axi`, and firstmate's bootstrap requires the CLI on every profile, so a small number of fleets could produce a large count.
- Main adopter, read in depth: https://github.com/kunchenguid/firstmate (full clone, HEAD `b9f97fa5`, 2026-12-08, 1,307 commits since 2026-06-11; 9,439 stars and 2,876 forks per GitHub API on 2026-12-09).
- Other adopters, read through blobless clones and history: thapr0digy/flowryn, sjwestern/plan-axi, sjwestern/dotnet-test-axi, TeFuirnever/Murmur, hamdi-ab/ethiolink, charlesdr13/cstack, edheltzel/Forge, minhtri2710/agentcut, renderedstep/server, LeadGrowGTM/research-process-builder, ShayGus/software-factory, punk-raven/dotnix. I also checked these and rejected them as tasks-axi adopters: MVPavan/coding-ritual (its `backlog.md` is generated from beads), schlomo/github-backup-app and schlomo/multi-screen-recorder-macos (a different numbered-item backlog style), mukeshwar9/game-night, 0x7067/horse-bench, danieluhl/Soulkeen-Calendar and thellmwhisperer/combo-chen (one to three touches, too thin to judge).
- Code-search queries: listed with their counts under "Adoption in real repositories".
- Issues and PRs: I listed all 89 through `gh api repos/kunchenguid/tasks-axi/issues?state=all`. I read the bodies and comments of #24, #26, #43, #49, #51, #55, #57, #63, #73, #79, #87, #88 and #89. I chose them because they mention data loss, drift, stale state, overhead or adoption. I did not read the two most-commented PRs, #53 and #85 (5 comments each, both Beads backends), beyond their titles.

## What it prescribes

**Artefacts.**
- `backlog.md` is the source of truth and stays editable by hand. Location: `backlog.md`, then `data/backlog.md`, or a path set in `.tasks.toml` (README.md@9401ff8 lines 194-247).
  - The section heading decides a task's state, not the bullet: `## In flight`, `## Queued`, `## Done` (README lines 208-209).
  - A task line is `- [ ] <id> - <title>`, followed by trailing tags: `(repo: X)`, `(kind: X)`, `(priority: 0-4)`, `(since DATE)`, `(merged|reported|done DATE)`, `blocked-by: <id> [- reason]`, `parent:`, `discovered-from:`, `(hold: …)`, `(hold-kind: captain|external|load|parked|future)`, `(hold-until: DATE)` (README lines 212-221).
  - The indented lines under a task are its "body" (notes). They are cut short in listings (README line 124).
  - Lines without an id are "free-form": kept byte for byte and never operated on (AGENTS.md@9401ff8 line 27).
- `done-archive.md`: Done tasks beyond `done_keep` (default 10) are moved here: "prune archives, never deletes" (AGENTS.md lines 46-47).
- `note-archive.md`: when `update --body … --archive-body` replaces a body, the old body goes here (README lines 21-22, 248).
- `.tasks.toml`: backend, path, archive and `done_keep` (README lines 232-245). Only the markdown backend exists: "sqlite | planned", "github / jira / linear | planned" (README lines 250-258). The repository description says "pluggable backends (markdown, sqlite, remote trackers)". At 0.2.6 only markdown is pluggable in practice.
- `skills/tasks-axi/SKILL.md`: a 26-line generated stub that sends the agent to the live CLI's help (SKILL.md@9401ff8).
- An optional `SessionStart` hook (`tasks-axi setup hooks`) for Claude Code, Codex and OpenCode, which "surfaces the live backlog at the start of each session" (README lines 52-63; src/commands/setup.ts lines 4-7).

**Commands and loop.**
- Running `tasks-axi` with no arguments prints a dashboard: in-flight tasks, counts of queued and ready tasks, up to 10 queued rows with blockers, and the number of Done tasks retained (src/commands/home.ts lines 12-101).
- Mutations: `add` (the caller supplies the id, or `--mint` makes one), `start`, `done --pr/--report/--note` (auto-prunes), `reopen`, `update --body/--body-file/--title [--archive-body]`, `block/unblock`, `hold/unhold`, `rm`, `mv <id>… --to <file>` (an atomic move across files), `prune`, `render` (README lines 87-121).
- `ready` lists queued work with no unresolved blocker and no active hold. The dependency and ready-query model is "borrowed" from beads (README line 14).
- Every write starts with an `ok:` line, can return `--json`, and is idempotent (`already: true`) (README lines 127-135).
- Body notes are "inspect-then-update": read with `show --full`, then replace the whole body. Agents should "write back the curated current state rather than appending a journal entry" (README line 125).
- `public-followup` is a separate typed state machine for promised public replies. It is firstmate-specific, and src/public-followup.ts plus src/commands/public-followup.ts total 2,699 lines out of about 8,517 in src (`wc -l`) (README lines 140-192).

**Roles.** The model calls the CLI. The human may hand-edit the file at any time; an advisory lock, atomic rename and fresh re-read guard against clobbering (README line 207). A hold of kind `captain` marks a task that waits on a human decision (README lines 100-101, 219).

**What it says it solves, in its own words.** "Every backlog mutation today regenerates markdown through the model, which is expensive output tokens and risks dropped, duplicated, or reordered items. tasks-axi reduces that to the length of one short command plus a compact confirmation read back as cheap input." (README.md@9401ff8 lines 18-19).

## Problems it addresses

- **P1 (where things stand).** It prints a dashboard and `ready`/`list --state held` views without running the product (home.ts). The dashboard shows task state only: it does not check the product against anything. In adopters, "Done" is only as true as the agent that closed the task. Ethiolink marked tasks "(merged …)" days before the PR merged (see adoption). Issue #88 shows the cause in code: `closureVerb` returns `merged` whenever a PR link is present (https://github.com/kunchenguid/tasks-axi/issues/88). Partly addresses P1.
- **P3 (deferred items vanish).** Holds with a kind and an until-date, `blocked-by` edges, and an archive instead of deletion all target this (AGENTS.md lines 46, 52-57). It also offers an explicit migration from prose markers (`HELD`, `PARKED`, `DEFERRED`, `CAPTAIN-DECISION`) to structured holds (README lines 226-228).
  - cstack uses tasks-axi kinds `deferred`, `blocked-human` and `pending-decision` so that these items come back at session start (cstack README.md@fc44ac8 line 495).
  - Firstmate's heartbeat sweep treats every ready or in-flight item without a typed reason as an orphan (firstmate docs/configuration.md@b9f97fa5 line 3797).
  - Gaps: auto-prune moved a hand-kept Done entry out of view without saying which one (https://github.com/kunchenguid/tasks-axi/issues/43). A captain hold with `--until` "stops being held on its date, so the call becomes ready work" (https://github.com/kunchenguid/tasks-axi/issues/87, title).
  - Addresses P3, with sharp edges.
- **P6 (decisions persist).** Not a decision log. Firstmate reuses holds as one: "A decision is simply a task held for the captain" (firstmate AGENTS.md@b9f97fa5 line 374). The record of the decision itself lives in prose in the body. Plan-axi keeps decisions in ADRs and uses tasks-axi only for state (plan-axi docs/decisions/0013…md@7f03558).
- **P9 (sizing and handing out work).** Caller-supplied ids act as join keys. `ready` shows dispatchable work. Atomic multi-id `mv` hands linked sets to another home's backlog (commit f75ebbd, 2026-07-09). The lock guards concurrent writers. Concurrency gaps remain open: #31 (both of two concurrent `done` calls report success) and #73 (a lost body write), at https://github.com/kunchenguid/tasks-axi/issues/31 and https://github.com/kunchenguid/tasks-axi/issues/73. It says nothing on how to size a task.
- **P4 (growing instructions).** Its own skill was cut to a stub that defers to the CLI: "Installed skills go stale when the npm package is bumped. Keep only identity frontmatter plus pointers to live CLI help so regeneration cannot re-inflate baked command docs." (commit d9175b6, 2026-08-23). The skill went from 60 lines to 26 (`git show d9175b6^:skills/tasks-axi/SKILL.md | wc -l`). It also moves backlog syntax out of the adopter's AGENTS.md: firstmate's AGENTS.md defers to "`.tasks.toml`, `docs/configuration.md`, and current `tasks-axi --help`" (firstmate AGENTS.md line 381). Addresses P4 for its own surface.
- **P8 (documents drift from code).** Only as format integrity: the byte-exact round-trip keeps one owner of the file format. It does not compare the backlog with the code or with PR state. Inside its own repo, CI fails if SKILL.md drifts from its generator (AGENTS.md line 79).
- **P10 (trust).** `ok:` confirmations and `--json` let an agent check that a write landed without re-reading the file (commit 6d39143). That checks the write, not the work.
- **P11 and P12.** One file, a ten-item Done window, and cold archives keep the active file short. Addresses them indirectly.
- **Other: token cost of backlog upkeep.** This is the stated purpose (README lines 18-19). I could not measure it from repositories.
- P2, P5, P7: not addressed.

## How it changed over time

- **2026-06-22/23**, `d18dd4e`, `239b320` (#1): first version with the markdown backend MVP behind a `Store` seam, 19 verbs, a generated skill and 112 tests. Its commit series has 16 review fixes from `no-mistakes(review)`. The commit message says sqlite (P2) and remote trackers (P3) "slot in" later; they never shipped.
- **2026-06-23**, `891555c` (#4): parses firstmate's real backlog format (`- [ ] id` in In flight, `blocked-by: id - reason`). Firstmate had "silent-launched detection-only because of two format incompatibilities". Firstmate's matching commit 7651a3c0 (2026-06-23) says adoption was deferred because v0.1.0 "would drop in-flight tasks and prematurely dispatch blocked work".
- **2026-06-29**, `6d39143` (#6), v0.1.2: write output that leads with a confirmation, state-aware hints, and `--json`. It fixed hints that suggested the action just performed.
- **2026-07-08**, v0.2.0, breaking: structured holds `0f283ed` (#8), and `a7993d2` (#10), which **removed `update --append`**. "Agents must inspect the current body and replace it with --body or --body-file, optionally passing --archive-body" (CHANGELOG.md lines 50-57). The author chose curated current state over an append-only journal.
- **2026-07-09**, `0229c56` (#11): body parsing stopped at the first blank line, so `mv/start/done` "orphaned post-blank paragraphs". Fixed.
- **2026-07-09**, `f75ebbd` (#13), v0.2.2: atomic multi-id `mv`. The earlier workaround "was non-atomic and dropped the `blocked-by: <id> - <reason>` reason text". Firstmate then deleted its own two-pass awk parser, "the source of the PR #401 body-orphaning drift", and delegated to `tasks-axi mv` (firstmate 31afb8c6, 2026-07-10).
- **2026-07-13**, `d7845d3` (#16), v0.2.3: adds `public-followup` obligations (+5,736 lines across 30 files).
- **2026-08-08**, `9a86c7c` (#36): accepts Forgejo PR URLs. This is the only external contribution merged. Requests for GitLab, GHE, Bitbucket and Gitea URLs remain open (#60, #61, #62, #69, #74, #75, #76, #77).
- **2026-08-11**, `8acfbeb`: removed 53 committed `no-mistakes` evidence files (−3,001 lines) and moved them to an orphan branch.
- **2026-08-16**, `48a5a90`: CLAUDE.md changed from a symlink to an `@AGENTS.md` import.
- **2026-08-20 to 09-21**: CI gates that require `no-mistakes` attestation (`7b9291f`, `24ddd22`, `4c09455`, `7342f8b`). On 2026-09-21 the owner exempted himself from the gate (`bec5e0c`).
- **2026-08-23**, `d9175b6` (#48): skill shrunk to a stub that defers to the CLI (see P4).
- **2026-09-22**, `603c901` (#67) and release 0.2.6 (`9401ff8`): last activity.
- **After 2026-09-22**: about 22 issues and PRs (#68-#89) with no maintainer response or merge. Examples: a Beads backend in three competing PRs (#52, #53, #84, #85), labels (#82), body append (#79), compare-and-set (#64), archive-inclusive list (#89). Some were opened by agents acting for users: #87 begins "Claude Fable 5.2 responding on behalf of MDgoodlife", and #63 has a comment that begins "Trillium Firstmate here". #73 notes "Its upstream workflow runs are waiting for maintainer approval." Inferred: the method stalled at 0.2.6 while its main consumer (firstmate, commits to 2026-12-08) kept moving.
- **Reversal pressure.** v0.2.0 removed `--append`. Issue #57 (2026-09-07) reports body replacements that wiped 6,126- and 2,949-character bodies, "delivery evidence, disclosed decisions and pull-request outcomes that nothing else recorded". It asks for "An `--append` verb" back. PR #79 (2026-10-27) re-adds `--append-body`; it is unmerged (https://github.com/kunchenguid/tasks-axi/issues/57, https://github.com/kunchenguid/tasks-axi/pull/79).

## Adoption in real repositories

Code-search queries (GitHub `search/code`, 2026-12-09). The counts are file counts, not repositories, and are estimates. The main backlog file `data/backlog.md` is gitignored in firstmate and its forks (firstmate `.gitignore`@b9f97fa5), so committed artefacts undercount real use.

| Query | Files | Notes |
|---|---|---|
| `"tasks-axi"` | 3,336 | I paged the first 200 results (rate limit). They came from 76 distinct repositories, and most were firstmate forks or derivatives (scripts and tests that call tasks-axi). |
| `filename:backlog.md "tasks-axi"` | 2 | edheltzel/Forge, MVPavan/coding-ritual (the latter is a beads-generated list that names tasks-axi only as something to study). |
| `filename:backlog.md "## In flight" "## Queued"` | 40 | Mixed. The grammar is firstmate's and predates tasks-axi. It includes templates, fixtures and unrelated backlogs. |
| `filename:.tasks.toml` | 361 | Mostly unrelated (`*.tasks.toml` command files from other tools). |
| `filename:.tasks.toml backend` | 37 | 33 are firstmate or its forks or derivatives (firstmate tracks `.tasks.toml`). 4 are unrelated `.gemini`/mise files. |
| `"npx -y tasks-axi"` | 25 | The skill copied into skill collections and dotfiles, plus plan-axi and Forge. |
| `"tasks-axi" filename:AGENTS.md` | 53 | About 30 firstmate forks or derivatives. Others: plan-axi, dotnet-test-axi, Murmur, Forge, flowryn, punk-raven/dotnix, karanmrn/kstack and others. |
| `"tasks-axi" filename:CLAUDE.md` | 2 | |
| `"tasks-axi" filename:SKILL.md` | 150 | Contaminated by firstmate skills that mention it. |
| `filename:done-archive.md` | 24 | About 5 tasks-axi archives (Murmur, ethiolink, cstack, fixtures). The rest are unrelated names. |
| `filename:note-archive.md` | 286 | Not checked; likely mostly unrelated. |
| `"(hold-kind:"` / `"hold-kind: captain"` | 330 / 227 | Probably firstmate-family scripts and tests; not paged. |
| `"tasks-axi:public-followup/v1"` | 13 | Firstmate-family only (not paged). |

Plainly: almost all adoption comes through firstmate, which makes tasks-axi a required bootstrap tool on every profile (firstmate docs/configuration.md lines 2679-2684). Standalone adoption that leaves committed artefacts is small: I found about 10 repositories.

Adopters checked. "Touch ratio" means commits touching the artefact divided by all commits since the artefact was added (`git rev-list --count --since=<added> HEAD [-- path]`).

| Repository | Size and age | Artefacts added | Last touched vs last commit | Status | What the artefacts look like in use |
|---|---|---|---|---|---|
| kunchenguid/firstmate | 1,307 commits, 2026-06-11 to 12-08 | Groundwork 7651a3c0 2026-06-23; mutations a1d66d66 2026-06-23; default backend 50085136 2026-06-29; tracked `.tasks.toml` | The backlog itself is gitignored. 61 of 1,307 commits touch the wrapper, hold or handoff scripts. Wrapper library last touched 06e2a47f 2026-10-23. Version floor `FM_TASKS_AXI_MIN=0.2.6` (bin/fm-tasks-axi-lib.sh line 59) | In use and required | All calls go through the `bin/fm-tasks-axi.sh` wrapper. Captain decisions are holds. Spawn moves the item to In flight (AGENTS.md line 214). There is a heartbeat orphan sweep. But `bin/fm-fleet-snapshot.sh` reparses `backlog.md` itself in jq (lines 395-560), including a "LOAD-BEARING" workaround for tasks-axi 0.2.5 kind inference (line 426). Its docs describe a Beads adapter that tasks-axi does not ship (configuration.md line 532; https://github.com/kunchenguid/tasks-axi/issues/63). |
| thapr0digy/flowryn | 729 commits, 2026-09-23 to 12-08 | From M0 (d9e4fa8, 2026-09-23) | Active | In use | A successor orchestrator to firstmate. It runs contract "spikes" against tasks-axi 0.2.5 (docs/m0-verdicts.md@HEAD lines 51-60). It writes every tasks-axi mutation through an intent journal. A reconciler flags divergence between live runs and the backlog (AGENTS.md lines 40-41). It found "`mv` is not idempotent" and "`--json` exists only on mutations". |
| sjwestern/plan-axi | 373 commits, 2026-10-15 to 12-08 | `backlog.md` and `.tasks.toml` at 2632639, 2026-10-16 | 58 of 269 commits touch the backlog. Last 2922ab8 on 2026-12-08, which is also the last commit | In use | A planning layer built on tasks-axi. It has one task per change (`kind: change`/`idea`), a tasks-axi `tasks.md` per change (28 files) whose bodies say "Spec: NN-step.md", and `done_keep = 1000`. The rule: "Never hand-edit `tasks.md` or `backlog.md`" (AGENTS.md line 39). 25 Done, 5 Queued. |
| sjwestern/dotnet-test-axi | 73 commits, 2026-11-10 to 12-08 | a3db15c 2026-11-10 | 4 of 19 since added. Last 5a21711 2026-12-08 | In use | Uses plan-axi's layout. |
| TeFuirnever/Murmur | 621 commits, 2025-09-19 to 2026-10-12 | `backlog.md` 7e174a0 2026-08-20 (with VISION.md); `done-archive.md` 412c7dc; `note-archive.md` 63e1a1e | 12 of 280 since added. Last cc8f376 2026-10-12, the same as the last commit | In use until the repo went quiet | AGENTS.md: "Use `tasks-axi` … for all task state — never hand-edit task lines" (line 183). Its tasks were seeded from a scout audit, each with "证据:审计报告 §…" (evidence: audit report §…). It keeps a parallel `docs/follow-ups.md` (117 lines, 7 touches after the backlog existed). Closed lines lost `(since …)`. |
| hamdi-ab/ethiolink | 163 commits, 2026-10-20 to 11-14 | c92c219 2026-10-20: "add backlog with 9 dependency-mapped tickets" | 49 of 163. Last 9103df5 2026-11-11 against last commit 2026-11-14 | Used for the repo's whole life | Its use is canonical: tickets with `blocked-by` chains, and a `done-archive.md` of 52 lines. Tasks were marked `(merged 2026-10-30)` and `(merged 2026-11-11)` while the PRs actually merged on 2026-11-14 (GitHub API, PRs #39 and #44). The issue #88 failure appears in the wild. |
| charlesdr13/cstack | 145 commits, 2026-08-11 to 11-23 | `done-archive.md` 8511595 2026-09-03 | 3 touches. Last 2026-10-08 | Optional integration | A plugin harness: "Where `tasks-axi` is installed it owns the items, since it already resurfaces them at session start; otherwise they live in `RUN.md`" (README.md line 495). The archive holds `deferred` (4), `blocked-human` (3) and `pending-decision` (1) items. |
| edheltzel/Forge | 23 commits, 2026-08-29 to 11-12 | e228926 2026-09-21 | 5 of 12. Last 8ef5809 2026-09-27 against last commit 2026-11-12 | Unclear | "Track durable work as a GitHub issue. Mirror in-flight work with `npx -y tasks-axi`" (AGENTS.md line 105). The backlog mirrors issues and PRs: "docs: sync backlog with merged PRs 9, 10, and 11". |
| minhtri2710/agentcut | 1,209 commits, 2026-11-05 to 12-09 | d23e5a3 2026-11-24, in canonical form | 50 commits touch it. Last 91b5320 2026-12-08 | The grammar survives; the tool apparently does not | On 2026-11-25 (d573911) the `## Done` heading was deleted. Since then closed items sit in `## Queued` (one in `## In flight`) as `- [x]` rows with `(done DATE)` tags (27 rows at 91b5320); four queued scout rows carry a non-canonical `(noted DATE)` tag. Under tasks-axi's rule that the section decides state, the closed rows read as queued or in flight. Commits read "docs(backlog): mark X done". Inferred: hand-edited. A "MAP" task body carries `## Destination`, `## Decisions so far`, `## Out of scope`. |
| renderedstep/server | 1,047 commits, 2025-01-07 to 2026-12-04 | 8bee09c 2026-09-03 | 4 touches. Last 6989308 2026-09-17 ("Remove project-management wording from root docs") | Left to rot (Inferred) | 3 queued tasks with long bodies were never updated across 571 later commits. |
| LeadGrowGTM/research-process-builder | 303 commits, 2026-03-05 to 10-06 | d4b2a73 2026-08-10; `note-archive.md` 6c3c7cf | 14 touches. Last 955c669 2026-08-25 ("dedupe backlog Queued header, move finished cleanup entry to Done") | Stopped 2026-08-25. 60 more commits followed | One queued item has been left open since then. The Done lines carry long result prose (scores, approvals). |
| ShayGus/software-factory | 1,349 commits, 2026-06-11 to 11-22 | Vendored `tools/tasks-axi` (version 0.2.6) | Commits f007ec6 and 78310f0, 2026-11-21 | Forked the tool | Added `src/backends/beads.ts`, `beads-sql.ts` and `beads-transport.ts`, the backend upstream never merged. |

## What happens in use

- **What survives months of use.** The three-section markdown grammar and the line format (id, title, trailing tags) survive best. They outlive the tool itself: agentcut keeps the format while hand-editing it. `blocked-by` and `ready` survive in ethiolink, Murmur and firstmate. Captain holds as a decision queue survive in firstmate. `done-archive.md` pruning survives in Murmur, ethiolink and cstack.
- **What gets reimplemented next to it.** Its own consumers keep re-parsing the file because reads cannot output JSON. Firstmate's fleet snapshot carries a full jq grammar (fm-fleet-snapshot.sh@b9f97fa5 lines 395-560). Issue #55 names it "a second implementation of `src/backends/markdown-grammar.ts`, maintained downstream, drifting independently" (https://github.com/kunchenguid/tasks-axi/issues/55). Flowryn keeps its own "backlog snapshot holds the whole text tasks-axi's `list` cuts" (flowryn docs/v1-status.md line 125). The "single owner of the format" goal (firstmate 31afb8c6) was met for writes only.
- **What breaks.** Most damage happens around the body:
  - Replace-only notes plus a failed read wipe content (#57).
  - Concurrent read-modify-write loses edits (#73).
  - `--report` and `--pr` get folded into the title (#24, closed 10 minutes after it was filed, with no fix commit found in the log; #49 is still open).
  - `(since)` is dropped on close (#89; seen in ethiolink and Murmur).
  - Auto-prune hides which entries it moved (#43).
- **What replaces it, or wraps it.**
  - Beads, for multi-machine fleets (#63: "the mirror drifts from the bead: this week the same 'first bead' was recorded differently on two surfaces"). software-factory vendored tasks-axi and added a Beads backend.
  - GitHub issues as the durable record, with tasks-axi only mirroring in-flight work (Forge).
  - Plan or ADR documents for intent, with tasks-axi kept for state (plan-axi).
  - Wrappers that pin a version floor and probe features (firstmate's `fm-tasks-axi-lib.sh`), and an intent journal plus a reconciler (flowryn).
- **What gets dropped.** renderedstep (after 2 weeks) and LeadGrowGTM (after 2 weeks of a 7-month repo) stopped touching the backlog while code work continued. Agentcut dropped the Done section and the tool, but not the file.

## Intent and status: the hypothesis

- tasks-axi does not write down high-level wishes or decisions, and nothing in it checks the product against them. It records work items and their state. A task's title and body are free text. "Done" means an agent ran `done` with a PR link or report path, not that any intent was verified. The closure word "merged" comes from the presence of a link alone (issue #88; ethiolink's dates show it in practice).
- Adopters who come close to the hypothesis add the intent layer themselves:
  - **Murmur** seeded its backlog the same day as `VISION.md` (commit 7e174a0) and filled it from a full audit (`docs/research/2026-08-20-scout-full-audit.md`). Every task cites the audit section that proves the gap ("证据:审计报告 §4.3-1/§5.2/§6-1"). The pattern is "investigate for where the product does not fit, then turn it into checklist items". Its status view still shows only task state.
  - **Firstmate** treats a decision as "simply a task held for the captain" (AGENTS.md line 374), and its snapshot builds a `decisions_open` list from structured hold fields (fm-fleet-snapshot.sh lines 21-47, 258-262).
  - **plan-axi** keeps intent in `proposal.md`, step files and ADRs. It uses tasks-axi to show which change and which step are done.
  - **agentcut** puts "Destination / Decisions so far / Out of scope" inside a task body. tasks-axi truncates bodies in `list`, so this intent is hidden unless someone runs `show --full`.
- Verdict: tasks-axi can serve as the checklist end of the hypothesis (state, blockers, holds, a cheap dashboard). It provides neither the intent end nor the fit investigation. In adopters, the checklist is accurate when an orchestrator writes it (firstmate spawn and done, plan-axi). It drifts or rots when it depends on an agent remembering (ethiolink's early "merged", renderedstep, LeadGrowGTM).

## Costs, limits, and where it does not apply

- **Files.** `backlog.md`, `done-archive.md`, `note-archive.md`, `.tasks.toml`. All are small. The archives grow without limit (ethiolink's reached 52 lines in 3 weeks; #89 mentions a 1,726-entry archive), and `list` cannot read them (#89).
- **Ceremony.** One CLI call per state change. Notes require reading before replacing (two calls plus care), or they risk data loss (#57).
- **Context load.** Low by design: TOON output, truncated bodies, a 26-line skill. The SessionStart hook adds the dashboard to every session. A fork PR describes a bare `list` printing "~96 queued rows of truncated titles into supervisor context on every queue re-evaluation" (https://github.com/kunchenguid/tasks-axi/pull/51; opened upstream by mistake and closed).
- **Drift risk.**
  - Hand edits are allowed, so the file can leave the grammar silently (agentcut).
  - Closure labels are derived rather than verified (#88).
  - Holds expire on their date even for captain decisions (#87).
  - Consumers re-parse the file and pin version-specific quirks (firstmate line 426).
- **Lock-in and maintenance.** Low for the data (plain markdown). High for anything relying on the CLI's specifics, and upstream has been silent since 2026-09-22. Contributions must pass the author's `no-mistakes` gate (CONTRIBUTING.md lines 7-14). Only one external PR has been merged.
- **Where it fits.** One person or one orchestrator running agents across a few repos on one machine, with a single markdown backlog per "home", tokens a concern, and a human who wants to read or edit the file directly.
- **Where it does not fit.**
  - Multiple machines sharing one backlog (no remote backend; #63).
  - GitLab, GHE or Bitbucket workflows (`--pr` rejects their URLs; #60, #76).
  - Teams needing history queries over closed work (#89).
  - Any need to check the product against intent.
  - Heavy concurrent multi-agent writes to the same task body (#73).

## Claims versus evidence

- "the markdown stays the source of truth" (README line 13). Partly backed. Firstmate and flowryn keep shadow parsers or snapshots (fm-fleet-snapshot.sh lines 395-560; flowryn docs/v1-status.md line 125). Murmur keeps a parallel follow-ups doc.
- "byte-exact round-trip … `render(parse(src)) === src`" (README line 197). Backed by tests in the repo (test/fixtures). Adopters report no corruption of untouched lines. Moved tasks are deliberately re-rendered (README line 205).
- "Mutations are idempotent … re-running one is safe" (README line 128). Contradicted for `mv` by flowryn's spike: "the second run exits 1 with `NOT_FOUND`" (flowryn docs/m0-verdicts.md line 57).
- "a hand-edit and a CLI-edit cannot clobber each other" (README line 207). Backed for file-level races. Body-level read-modify-write races between agents are not covered (#73).
- "prune archives, never deletes" (AGENTS.md line 46). Backed: Murmur and ethiolink archives hold the pruned rows. The visible effect still looked like loss (#43).
- "near-zero output-token cost" (README line 12). Author says. No repository measures it. Inferred plausible, given that the model emits one short command per mutation.
- "pluggable backends (markdown, sqlite, remote trackers)" (GitHub description). Not backed: markdown only at 0.2.6. Firstmate's docs nonetheless describe a Beads adapter (#63).
- "Durable public follow-ups … fail closed" (README lines 140-192). Backed by tests (`test/commands/public-followup.test.ts`, +1,199 lines in `d7845d3`; +444 test lines in `603c901`). Used only by firstmate.

## Notable excerpts

- "Every backlog mutation today regenerates markdown through the model, which is expensive output tokens and risks dropped, duplicated, or reordered items." (README.md@9401ff8 line 18)
- "`update --body` and `update --body-file` replace the body wholesale, so agents should inspect the current body first and write back the curated current state rather than appending a journal entry." (README.md@9401ff8 line 125)
- "Do not bulk-rewrite live backlogs just to chase these tags; migrate only when touching the task or when a hold migration specifically targets them." (README.md@9401ff8 line 228)
- "Installed skills go stale when the npm package is bumped. Keep only identity frontmatter plus pointers to live CLI help so regeneration cannot re-inflate baked command docs." (commit d9175b6, 2026-08-23)
- "Keep this file for knowledge useful to almost every future agent session in this project. … Prefer rewriting or pruning existing entries over appending new ones." (AGENTS.md@9401ff8 lines 103-105)
- "fm-backlog-handoff.sh's two-pass awk was a second parser of the backlog format and the source of the PR #401 body-orphaning drift. Delete it and delegate the move to `tasks-axi mv <id>... --to <dest>`" (firstmate commit 31afb8c6, 2026-07-10)
- "A decision is simply a task held for the captain" (firstmate AGENTS.md@b9f97fa5 line 374)
- "# LOAD-BEARING, do not remove as a duplicate definition of the kind field. # tasks-axi 0.2.5 omits the (kind: ...) metadata when a title starts with # uppercase SCOUT or SHIP" (firstmate bin/fm-fleet-snapshot.sh@b9f97fa5 lines 426-428)
- "Every step behaved as documented. Nothing warned. Exit 0." … "The destroyed content was delivery evidence, disclosed decisions and pull-request outcomes that nothing else recorded." (https://github.com/kunchenguid/tasks-axi/issues/57)
- "In one fleet, a task closed after a refused merge attempt retained a merged label in the backlog." (https://github.com/kunchenguid/tasks-axi/issues/88)
- "Today FirstMate mirrors every bead as a markdown backlog line in each home, and the mirror drifts from the bead" (https://github.com/kunchenguid/tasks-axi/issues/63)
- "Track durable work as a GitHub issue. Mirror in-flight work with `npx -y tasks-axi`." (edheltzel/Forge AGENTS.md@ee40f94 line 105)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| One markdown backlog with In flight / Queued / Done sections; the section decides state | P1, P12 | yes (the grammar even outlives the tool, as in agentcut) | README.md@9401ff8 lines 208-209; agentcut d573911 |
| The model mutates through CLI verbs, never by rewriting the file | Other: token cost; P8 | partly (firstmate, plan-axi, flowryn, Murmur yes; agentcut and probably renderedstep no) | README lines 18-19; plan-axi AGENTS.md line 39; Murmur AGENTS.md line 183 |
| Caller-supplied stable ids as join keys | P9 | yes (ETL-0xx, ticket-n, slug ids) | AGENTS.md line 45; ethiolink c92c219 |
| `blocked-by` edges plus a `ready` query | P9, P3 | yes (ethiolink, Murmur, agentcut, plan-axi step files) | README lines 99-104; ethiolink done-archive.md |
| Structured holds with kind and until-date (captain = waiting on a human) | P3, P6, P11 | partly (firstmate heavily; cstack via kinds; the date semantics are disputed, #87) | README lines 130-134; firstmate AGENTS.md line 374; issue #87 |
| Migrate prose markers to holds only when touching the task | P3 | unknown | README lines 226-228 |
| `done --pr/--report` records evidence on close | P1, P10 | partly (used; but "merged" is inferred from the link, #88, ethiolink dates) | README line 95; issue #88 |
| Keep N Done entries, archive the rest (never delete) | P11, P12 | yes (Murmur, ethiolink, cstack); plan-axi effectively disables it with `done_keep = 1000` | AGENTS.md lines 46-47; plan-axi .tasks.toml |
| Inspect-then-replace notes; optional `note-archive.md` | P6, P8 | partly (note-archive.md rarely used: 1 touch in Murmur and in LeadGrowGTM; #57 and #79 push back toward append) | CHANGELOG 0.2.0; issues #57, #79 |
| Truncated bodies in listings; `show --full` on demand | P11, Other: context cost | yes, but consumers build full-text snapshots around it | README line 124; flowryn v1-status.md line 125 |
| No-args dashboard / SessionStart hook injecting the backlog | P1, P11 | partly (cstack relies on it; firstmate uses its own session-start digest) | README lines 52-63; cstack README line 495; firstmate 815f7af9 |
| `ok:` confirmation and `--json` on every write | P10 | yes (firstmate and flowryn consume `--json`) | commit 6d39143; flowryn m0-verdicts.md line 57 |
| Atomic multi-id `mv` between backlogs (handoff) | P9 | yes (firstmate handoff delegates to it) | f75ebbd; firstmate 31afb8c6 |
| Minimal skill that defers to live `--help` | P4 | yes in its own repo; copies of the skill appear in about 25 files of dotfiles and skill collections | d9175b6; search `"npx -y tasks-axi"` |
| Hand edits allowed and preserved byte-exact | P8 | partly (preserved, but they let files leave the grammar: agentcut) | README line 197; agentcut HEAD backlog.md |

## Open questions and thin evidence

- **Real usage is mostly invisible.** Firstmate and its forks gitignore `data/`, so I could not inspect any firstmate backlog, archive or hold history. What firstmate does with tasks-axi in practice is inferred from scripts, docs and issues written by fleet operators (#43, #57, #87, #88, #89).
- **Adoption numbers conflict.**
  - npm reports about 1.0M downloads, and firstmate has 2,876 forks that require the tool.
  - Yet only about 10 standalone repositories leave committed artefacts.
  - The scouting lead's "`filename:backlog.md "tasks-axi"` = 2 files; adoption is negligible" matches my count of 2 files. That query cannot see gitignored backlogs or backlogs that do not name the tool, so I do not accept "negligible" for usage. I do accept it for standalone, committed use.
- **Code search was cut short.** Rate limits stopped `"tasks-axi"` paging after 200 of 3,336 results, so the shares by repository are a sample. I did not page the counts for `note-archive.md`, `hold-kind` and `public-followup`.
- **Adopter identification is uncertain.**
  - Several backlogs use the grammar without naming tasks-axi (agentcut, renderedstep, LeadGrowGTM, ethiolink). I classed them as tasks-axi-shaped by their canonical tags and archive files, which only tasks-axi writes. They could have been written by hand or by firstmate's manual mode.
  - Ethiolink's AGENTS.md names `treehouse` and `.no-mistakes.yaml` (the same author's tool family) but not tasks-axi.
- **Unmeasured claims.** No repository measures the token savings the README claims.
- **Upstream status is unclear.** It is not known whether upstream will resume. Its silence since 2026-09-22 against an active main consumer is the main risk signal. Whether firstmate plans a Beads or other backend is unclear: its docs describe one (configuration.md lines 532-566) that upstream does not ship.
- **Leads for other readers.**
  - Flowryn's docs/m0-verdicts.md: contract spikes against dependencies, as a practice for P10.
  - Murmur's audit-to-backlog flow with evidence citations (P7, the hypothesis).
  - plan-axi's ADR 0013 on unplanned kinds and rejected work ("Work decided against is recorded as an accepted ADR and the item removed") for P3 and P6.
