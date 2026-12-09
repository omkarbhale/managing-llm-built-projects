# Escherbridge/fractalengine
A Rust (Bevy + egui) peer-to-peer 3D "spatial analytics engine" built in eight months by one owner driving Claude, Codex, a "hermes-agent" and other agent tools, managed through a heavily customised Conductor bundle (`conductor/`: 50 live tracks, 90 archived, a doneness ledger, an accountability critic log, a 1,770-line runbook) and 91 directory-level AGENTS.md files.

## Studied
- URL: https://github.com/Escherbridge/fractalengine
- HEAD studied: `7122f1e` (2026-11-20 23:16 -0700, "feat(relay-record): wave 1 protocol (P1, P2, P3, T1, Q1)"); `git ls-remote origin HEAD` matched on the study date.
- Clone: a full clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Escherbridge-fractalengine-full`. A blobless, no-checkout clone from an earlier reader already existed at `.../repos/Escherbridge-fractalengine`. I did not reuse it, because file-size and history-diff commands would have fetched blobs one at a time.
- Date of study: 2026-12-09.
- Sources: the git history (all 1,673 commits, read through `git log`, `show` and `grep`); every top-level `conductor/` file; a sample of track folders (delta-viz, relay_record_warehouse, project_completion, model_library, map_scale_authority, role_propagation, outstanding_decisions); the root AGENTS.md and the largest nested AGENTS.md (fe-sync/src); `.claude/`, `.codex/`, `.pi/`, `.github/`.
- Issues and pull requests: **0 issues and 0 PRs exist** (`gh-axi issue list --state all --limit 200` and `gh-axi pr list --state all --limit 200` both returned count 0). The repository has only GitHub's 9 default labels. All work-tracking lives inside the repository.
- Helper script: `/tmp/claude-1000/s/562493055157/scratchpad/tools-Escherbridge-fractalengine/sizes.sh` (prints a file's line count at every commit that touched it).
- Caveat: commit `877e801` (2026-10-13, "chore(history): purge SCEA Duck from git history; remap commit citations") ran `git filter-repo`. The doneness ledger says it "rewrote 235/256 commits" (conductor/doneness-ledger.md@7122f1e:14). Commit SHAs from before 2026-10-13 are post-rewrite SHAs. Dates and trailers appear preserved.

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 586k lines of Rust in 1,189 `.rs` files; 148k lines of markdown in 819 `.md` files; 2,566 tracked files; 27 workspace members | `( cd <clone> && git ls-files -z -- '*.rs' \| xargs -0 cat \| wc -l )`; same for `*.md`; `Cargo.toml@7122f1e` `members` |
| Long-lived | 2026-03-21 to 2026-11-20 (8 months). Commits per month: Mar 23, Apr 16, May 6, Jun 1, Jul 125, Aug 29, Sep 0, Oct 241, Nov 1,232 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commit count | 1,673; 2 merge commits; direct to `main` | `git rev-list --count HEAD`; `git rev-list --merges --count HEAD` |
| Authors | The owner (two display names, two emails): 1,103. `Codex` <codex@openai.com>: 359 (all 2026-11-01..03). `hermes-agent`: 210 (2026-07..10, committing with the owner's email). `atooz` (the owner's gmail address): 1 | `git shortlog -sne HEAD` |
| Model-written signals | 1,222 commits carry a `Co-authored-by` trailer. Trailer lines: Claude Haiku 5.5 411, Opus 5.5 234, Fable 5 126, Fable 5.1 109, Fable 5.2 90, Sonnet 5.5 84, Opus 4.8 56, Sonnet 5 31, Opus 5 19, Codex 18, Sonnet 4.6 15, factory-droid[bot] 14, Opus 4.6 14, others 7. Adding commits authored by `Codex` or `hermes-agent` gives **1,585/1,673 (94.7%)** with an agent author or trailer. The remaining 88 are mostly March to May commits by the owner | `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; awk over `%an` + `%(trailers)` |
| Repository's own statement | Root AGENTS.md: "the canonical reference for AI agents (Claude, Codex, etc.) working on this codebase" (AGENTS.md@7122f1e:3) | file |
| Team size | One human. Every agent identity commits under the owner's identity or a tool identity. No external contributors, issues or PRs | shortlog; `gh-axi` |

Verdict: **qualifies on all four criteria.** It is large, active for eight months (most intensely in the last two), about 95% agent-written by trailer or author, and run by one person. The scouting note's figures were confirmed: 1,673 commits, 613 commits touching `conductor/` (`git log --format=%h -- conductor | wc -l`), and tracks.md at 565 lines. The track folder count differs: the note says 51, which counts the `_archive` folder itself. There are 50 live track folders and 90 archived ones.

## What the project is
- README: "A **spatial analytics engine**… headline capability is **BI egress**: copy a SQL string or API URL out of the app and paste it into PowerBI". Underneath sits "a peer-to-peer 3D digital-twin substrate" (README.md@7122f1e:5-14). "Status: alpha". PURPOSE.md states the reason the work exists.
- Architecture: a Rust workspace of 27 members (Cargo.toml@7122f1e `members`):
  - the GUI binary `fractalengine` and the headless relay `fractalengine-relay`;
  - `fe-ui` (egui panels and managers), `fe-database` (embedded SurrealDB on a DB thread) and `fe-sync` (iroh-docs/gossip/blobs P2P);
  - `fe-api` (axum REST + MCP server), `fe-policy` (deny-by-default RBAC), `fe-canonical-log` (signed op log), `fe-terrain`;
  - plugins and SDK (`fe-plugin`/`fe-sdk`), a simulation lab (`fe-sim`), and the `fe` and `fe-ext` CLIs.
- Threads talk over crossbeam channels into Bevy messages (AGENTS.md@7122f1e:18-58). The content hierarchy is Verse > Fractal > Petal > Node (AGENTS.md:90-101).
- Product intent lives in `conductor/product.md` (225 lines) and `conductor/roadmap.md` (238 lines). The roadmap records a pivot on 2026-07-14 from "P2P 3D digital-twin editor" to "spatial analytics / reporting engine" (roadmap.md@7122f1e:46-50). A 2026-10-31 "open-core" line keeps the hosted marketplace and foundry outside this repository (open-core.md; roadmap.md:28-44).
- Build and QA tooling: PowerShell and Python under `tools/qa/` (an agent-drivable app harness, a P2P swarm simulator, and a chunked test runner). It targets a single Windows machine ("one 6-core box shared by simulator runs, builds and several sessions", AGENTS.md@7122f1e:246-247).

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Conductor bundle README | conductor/README.md | Declares `conductor/` "open project management" (D-70); says metadata.json is "machine source of truth" | 28 lines | 2026-07-17 (hermes-agent) | 2026-07-17 | agent | stale-ish (1 commit) |
| Live board | conductor/tracks.md | Track list ordered by roadmap slate; status conventions; dated bookkeeping notes | 565 lines, 66 commits | 2026-03-21 (Conductor setup `c099b7b`) | 2026-11-20 | agent (Claude) | yes, but counts are "historical snapshots" (tracks.md:13) |
| Track folders | conductor/tracks/<id>/ (50 live), conductor/tracks/_archive/<id>/ (90) | spec.md, plan.md, metadata.json, and later retro.md, completeness-turnN.md, review-*, checkpoint.md, evidence/, slices.json | 140 metadata.json, 138 spec.md, 95 plan.md, 26 completeness-turn*.md, 23 retro.md, 286 paths containing "review" | 2026-03 | 2026-11-20 | agents | yes |
| Doneness ledger | conductor/doneness-ledger.md | Classified remaining-work queue (AGENT_DOABLE_RATIFIED, NEEDS_RATIFICATION, USER_GATED, NO_GO, OFF_STRATEGY_OR_SPEC_ONLY, STALE_OR_OBSOLETE) with ID, size, source, evidence and acceptance per row | 394 lines, 27 commits | 2026-10-11 (`97663e4`, hermes-agent) | 2026-11-20 | agents | bursts only (see P1) |
| Accountability critic log | conductor/accountability-log.md | A periodic "critic" agent audits the orchestrator; numbered directives (AC-1..), dispositions ACCEPT/OVERRIDE, review findings (OF-1..14), user directives | 794 lines, 58 commits | 2026-10-13 | 2026-11-14 | agents | stopped after 2026-11-14 |
| Runbook | conductor/RUNBOOK.md | Session-open "grill loop" protocol; State; Decisions; Assumptions ranked by reversal cost; Environment; Continuation plan; Session log | 1,770 lines, 99 commits | 2026-08-16 (`00e2189`) | 2026-11-20 | agents | yes, growing |
| Roadmap / product / open-core | conductor/roadmap.md, product.md, open-core.md, product-guidelines.md, tech-stack.md | Intent, pivot, status of capabilities (wired / built-not-wired / not-yet), terminology, stack | 238 / 225 / 59 / 149 / 170 lines | 2026-03 to 2026-10 | 2026-10-31 / 11-09 / 11-09 / 07-17 / 10-11 | agents | occasional re-audits |
| Workflow | conductor/workflow.md | Track lifecycle, gates, commit format, Definition of Done | 209 lines, 7 commits | 2026-03-21 (stock Conductor) | 2026-11-09 | agents | yes (rewritten 2026-07-17) |
| Decision register | conductor/tracks/outstanding_decisions_20260715/spec.md | 72 entries tagged [USER]/[DEFAULTED]/[RESOLVED]; ratification checklist | 232 lines | 2026-07-15 | (status `blocked_on_ratification`) | agents; user ratifies | 4 entries open since 2026-10-13 |
| Decision records | conductor/decisions/*.md (7) | Program-level decision sets (canonical log D-CL*, P2P streaming, crate consolidation, QA chain) | 1,245 lines total | 2026-07-11 | 2026-11-20 | agents | yes |
| Test batch registry | conductor/test-batches.md | Every test reachable through a named "usability-region" batch R1..; runner rules | 747 lines, 21 commits | 2026-11-01 | 2026-11-20 | agents | yes |
| Final sweep manifest | conductor/final-sweep-manifest.md | What the campaign-end sweep must cover | 626 lines, 16 commits | 2026-10-13 | 2026-10-31 | agents | stopped |
| QA checklist round 4 | conductor/qa-checklist-round4.md | Human verification steps compiled from 210 swarm slices | 956 lines; 607 `[ ]`, 5 `[x]` | 2026-11-13 | 2026-11-17 | agent "scribe" | barely used by the human |
| One-off handoffs | conductor/handoff-20261101-qa-chain.md, qa-chain-progress-20261101.md, .claude/next-session-prompt.md, conductor/research/*.md | Session-to-session handoff | 67 / 685 / 26 / 67 lines | 2026-04-28 to 2026-11-03 | same week | agents | no (frozen) |
| Root agent instructions | AGENTS.md | Architecture guide, manager pattern, anti-patterns, test execution policy, pointers to nested docs | 385 lines | 2026-04-11 | 2026-11-20 | owner + agents | yes |
| Directory AGENTS.md | 90 files under crates/tools (e.g. fe-sync/src/AGENTS.md 2,714 lines) | "Design rationale, the 'why', and cross-cutting notes"; code holds one-line `§anchor` pointers | 38,543 lines across 91 files incl. root | first 2026-07-04/10 | 2026-11-20 | agents | yes, growing fast |
| Code style guides | conductor/code_styleguides/{general,rust,ui_ux}.md | Conventions, including the directory-AGENTS.md rule | 204 / 288 / 213 lines | 2026-03-21 / 07-17 | 2026-10-13 | agents | yes |
| Claude assets | .claude/agents/design-patterns.md, .claude/skills/fe-qa-pass/SKILL.md; .codex/agents/design-patterns.toml | Reviewer subagent (Opus); QA-pass skill driving the real app | 107 / 132 / 99 lines | 2026-05-13 / 2026-11-01 | 2026-11-01 | agents | QA skill unchanged since its creation day (5 commits, all 2026-11-01) |
| Untracked orchestration | `.omc/` (gitignored since `8328d43` 2026-03-22): `.omc/plans/*.js` workflow scripts, `.omc/accountability/critic-brief.md`, tick reports, `.omc/state/bus/passoff-*.md` | The actual dispatch layer: oh-my-claudecode workflows, critic brief, cross-session pass-offs | not in repo | — | — | agents | in use, invisible to readers (see P12) |
| QA evidence | qa/ (tracked 2026-11-01..05, untracked by `accda61` 2026-11-06) | QA pass verdicts, findings.jsonl, scenario catalog J01–J11 | deleted from index | 2026-11-01 | 2026-11-06 | agents | moved off-repo |
| CI | .github/workflows/build-artifacts.yml, release.yml | fmt, cargo-deny, scoped `cargo test` (fe-ui, fe-terrain, fractalengine + 2 fe-sync tests), artifacts; release on `v*` tags only | 2 workflows | 2026-07-14 | 2026-11 | agents | yes. No `v*` tag ever cut (`git tag` lists only `latest`) |
| Templates | .github/ISSUE_TEMPLATE/{bug_report,feature_request}.yml, PULL_REQUEST_TEMPLATE.md, release-notes-template.md | OSS scaffolding | 18-line PR template | 2026-07-17 | 2026-11-09 | agent | unused (0 issues, 0 PRs) |

## How work flows
- **Unit of work = track, then wave, then slice.** A feature or bug batch becomes `tracks/<slug>_<YYYYMMDD>/` with spec.md, plan.md and metadata.json, "created via `conductor-okf:new-track`" (conductor/workflow.md@7122f1e:31-33). `conductor-okf` is a Conductor variant whose skill files are not in the repository. Plans split into phases and then **slices** with disjoint file ownership. The newest track ships them as data: `relay_record_warehouse_20261120/slices.json` has 45 slices, each with `wave`, `tier` (opus 15 / sonnet 29 / haiku 1), `owns` (132 owned files in total), `depends_on`, `security_review` (14 true), `check`, and a `brief_anchor` into plan.md (`jq` over slices.json@7122f1e).
- **Execution is swarm-scale and scripted outside the repository.** Workflows are `.omc/plans/*.js` scripts (accountability-log.md@7122f1e:725, 760-775), run as runs with IDs such as `wf_40bdb613-ef0`. On 2026-11-13 the owner chose to "Launch all 210 slices in one swarm … knowing the estimate of 60-90M subagent tokens and 8-14 h" (RUNBOOK.md@7122f1e:993-994). That day has 279 commits (`git log --since=2026-11-01 --format=%ad --date=short | uniq -c`). Codex produced 359 commits in three days (2026-11-01..03).
- **Review is done by other agents, in named roles.**
  - Each polish wave gets "DUAL reviewers: an ADVOCATE … and a CRITIC", and "reviewers FIX their own findings (no read-only reviews)" (accountability-log.md:720-728).
  - Security reviews run in the background and produce OF-n finding batches (accountability-log.md:414-660).
  - Round-4 "completeness critics" (C-CITY, C-DATA, C-UI, C-REL…) wrote 26 `completeness-turnN.md` files that check every spec requirement against file:line evidence.
  - There are no PRs and no human code review in the git trail. Merges are fast-forward pushes to `main`, which the user gates ("PUSH (user-gated, ~133 commits)", accountability-log.md:600).
- **Gates.** Since 2026-11-07 the per-commit gate is `cargo check -p <touched crates>`. Tests run "only when explicitly told", and the full suite runs "exactly once, at campaign end" (AGENTS.md@7122f1e:244-263). Clippy has been removed from every gate and from CI (`3c225eb` 2026-11-09). 79 commit subjects say "(tests deferred)" (`git log -i --grep='tests deferred' | wc -l`).

**Unit of work walked end to end: terrain proposal delta visualisation (2026-10-25/26).**
1. Intent and finding: during the owner's only recorded hands-on session (2026-10-25 19:13), finding F5 says "terrain proposals save but show NO visible delta — the whole point is volume reporting" (accountability-log.md@7122f1e:660-668).
2. Plan: "opus planner drafts track terrain_proposal_delta_viz_20261025 (docs only)". Commit `52eccdc` (2026-10-25, "docs(conductor): … track — spec + plan (in-app F5)", Claude Fable 5). metadata.json records `origin: "in-app finding F5 (2026-10-25): …"` and four `root_causes` with file:line (tracks/terrain_proposal_delta_viz_20261025/metadata.json@7122f1e).
3. Decisions: the spec carried 12 open decisions with recommended defaults. On 2026-10-26 the user, asked through AskUserQuestion, said "LAUNCH delta-viz P1+P2 with best-guess ODs: all 12 recommended options ADOPTED as D-DV-1..12" (accountability-log.md:701-706). plan.md §0 records each with a reversal cost ("D-DV-4 … *Medium*").
4. Agent work: three waves. `95ac555` "wave 1 — S1, S1b (tests deferred)" (Sonnet 5), `585784b` "wave 2" (Fable 5), `5bf9883` "wave 3" (Sonnet 5), all 2026-10-26 between 04:40 and 05:51.
5. Review: `9165f75` "S7 review-and-fix + track tests green" (06:37). The log notes the review "CAUGHT A GATE BLIND SPOT … `cargo test -p fe-terrain` does NOT enable the `render` feature, so the S2/S5 Bevy-app tests … silently never ran in waves 1-3". It turned this into a standing rule (accountability-log.md:708-716).
6. Close: `bad803f` "docs(conductor): terrain delta-viz P1+P2 close". Status became `done-pending-sweep`, and "Remaining: user in-app verify of the delta viz".
7. Follow-up: round-4 bookkeeping (`13c82cf`, `fd61b66`, 2026-11-13) and round 5 (`60cdc2a`, 2026-11-14). At HEAD, metadata.json `progress.open_items` still lists "S10 section tool + profile panel: panel not mounted", "Full sweep (campaign-gated)" and "In-app verify F5 (user-gated)". Inferred: the user-gated in-app check was never recorded as done; the code went from finding to "done-pending-sweep" in about 17 hours.

**Second unit, shorter: a deferred item followed through.** F7 ("SERVER-SIDE scope enforcement for RawQuery") was queued on 2026-10-25 (accountability-log.md:679-693). It became slice W5-S1 of the polish plan ("F7: server-side scope for user-authored SQL (`ScopedQuery`) | opus", tracks/polish_lane_20261031/plan.md@7122f1e:597). It exists at HEAD as `DbCommand::ScopedQuery` (fe-database/src/lib.rs@7122f1e:2273). It never received a ledger row (`git grep -n 'F7\|ScopedQuery' HEAD -- conductor/doneness-ledger.md` finds nothing relevant).

## Findings by problem

### P1 Cannot tell what is done
- **What they do.** Four layers of status:
  1. per-track `metadata.json` ("machine source of truth for status", conductor/README.md:27-28);
  2. the board `tracks.md` with `[ ]/[~]/[x]` lines;
  3. the doneness ledger with classified remaining items and per-track Done/Open counts;
  4. periodic **audits that re-check ticks against the code**.

  The audits are the strongest part. On 2026-10-10, "Three auditors checked every plan checkbox against the tree (code and git evidence, no cargo) and reclassified every open item. A consolidation pass then spot-verified 18 ticks and 20 classifications. It un-ticked 4 over-claims, each because the task's own acceptance test was missing" (doneness-ledger.md@7122f1e:12). The same pass corrected board statuses: "Spatial Builder Wave 0/1 landed c99dcf2→118e666, the board still said 'NOT started'" (tracks.md@7122f1e:44-50). Round-4 completeness critics again found "the ticks in `plan.md` are stale" (tracks/map_scale_authority_20260716/completeness-turn4.md@7122f1e:13-16).
- **New statuses for "done in code but not verified".** To separate those from "done", they added `implemented_pending_inapp_verify`, `blocked_on_ratification` and `off_strategy` on 2026-10-10 (tracks.md:19-27).
- **Status vocabulary drifted.** The documented canon is 5 statuses (workflow.md:34-35) plus 3 audit statuses (tracks.md:19-24), 8 in total. At HEAD, metadata.json files use **22 distinct values**, among them `in-progress` beside `in_progress`, `complete`/`completed`/`done`, `done-pending-push`, `done-pending-sweep`, `done-pending-user-verify`, `done-pending-inapp-verify`, `code-complete-run-pending`, `code-complete-pending-sweep`, `implemented_pending_sweep`, `deferred`, `planned`, `archived-shelved`, and `merged into agent_vision_20261031` (jq `.status` over 140 metadata.json files).
- **The ledger at HEAD contradicts other sources** (checked on 2026-12-09):
  - `role_propagation_20261013`: the ledger says "planned … zero code built yet, next track to run" (doneness-ledger.md:83). Its metadata.json says `done-pending-push` (updated 2026-10-15), and commit `54a4b8d` (2026-10-25) says "RP track done-pending-push". The fe-sync AGENTS.md has an §role-view (RP-5) section.
  - `mcp_scene_primitives_20260716`: the ledger says `done` ("back to done", :66). Its metadata.json still says `in_progress`.
  - `model_library_20261115`: metadata.json says `completed`. tracks.md:122 says `[ ]` "(P1, pending)". Its plan.md has 10 open boxes, including "Verification: review checkpoint" and all user-gated runs.
  - `extension_platform_20261107`: ledger round-5 table "in_progress"; metadata.json `pending` with 41/43 plan boxes ticked.
  - The ledger frontmatter says `updated: 2026-10-13` while its body carries edits dated up to 2026-11-20 (doneness-ledger.md:1-5, 38, 118).
- **Class totals overstate what remains.** The "Remaining work by class" table says 125 AGENT_DOABLE_RATIFIED items (doneness-ledger.md:96). Of those 125 rows, **74 have titles starting with `DONE` or `DONE-pending-sweep`**; done rows are kept in place rather than removed (awk over the AGENT_DOABLE section). The per-class row counts themselves do verify: 125/30/15/16/18.
- **Cost.**
  - The ledger got 22 of its 27 commits in a single campaign (2026-10-11..15); after that only 5 commits (10-25, 10-31, 11-13, 11-14, 11-20) while the repository made about 1,100 commits (sizes.sh over the ledger).
  - Round 5 was **appended** as a separate table ("Round 5 status (2026-11-14, I5-CONDUCTOR)", :376) instead of reconciled into the per-track table.
  - tracks.md disclaims itself: "The dated track counts and early status prose below are historical snapshots, not a fresh current census" (tracks.md:13).
- **Where it breaks.** Status is kept true only by expensive audit passes: three auditors plus a consolidator in October, and about ten completeness critics in round 4. Between passes, four sources (metadata, board, ledger, plan ticks) diverge. Inferred: "machine source of truth" did not hold, because nothing validates metadata.json against the closed status set.
- **Problem visible:** yes; see the contradictions above.

### P2 A fix keeps coming back
- **What they do.**
  - Record anti-patterns "Found and Fixed" in root AGENTS.md (7 items such as "Do not drop `asset_path`", AGENTS.md:267-294).
  - Write incident write-ups in directory AGENTS.md. The canonical example is `fe-database/src/AGENTS.md §geometry-inserts`: "every node/petal creation silently failed for weeks" (code_styleguides/general.md@609db51:104-109).
  - Number QA findings (QA-0001..QA-0178) and have critics re-verify them.
  - Use cross-implementation tests so that "the two never re-diverge" (fe-sync/src/AGENTS.md@7122f1e:18-22).
- **Evidence that problems recur.**
  - "QA-0118, QA-0123 reopened" (`30163ca`, 2026-11-07); "QA-0161 reopened (payload p50 753 ms…)" (`f5a475c`, 2026-11-08).
  - SYNC-RESPONDER: reverted `df35a7f` (2026-10-11, "revert responder hosted-shard filtering (creator copies are load-bearing)"), then re-enabled as RP-7 `f6d0fc1` (2026-10-24, "responder filtering re-enabled, pinning test flipped (tests deferred)").
  - Review findings breed further findings across rounds: OF-10 "third-order findings", then OF-11, OF-12, OF-13. The owner introduced a "STOP-RULE" to cut the chain ("OF-13 … STOP-RULE EXERCISED → next-campaign batch", accountability-log.md:637).
  - Test filters silently ran zero tests: "the R1/R2 filters silently ran 0 tests until 5067e466" (AGENTS.md:257); "`cargo test -p fe-terrain` does NOT enable the `render` feature … silently never ran" (accountability-log.md:711-714).
  - `49e57b3` (2026-11-14): "test: repair thirteen stale tests in fe-database, fe-sync and fe-api".
- **Hotspots.** The files most often touched by `fix` commits are fe-database/src/lib.rs (45), fe-ui/src/verse_manager/db_results/mod.rs (39), fe-database/src/op_log.rs (39) and fe-sync/src/sync_thread.rs (33) (`git log -i -E --grep='^fix' --name-only -- '*.rs' | sort | uniq -c`).
- **Cost.** 541 commit subjects start with `fix` (`git log --format=%s | grep -ciE '^fix'`). 34 commit messages use "honest" and 18 "truth/truthful" (e.g. `acd719c` "report external fallback honestly", `3b8297b` "honest restart guidance"). Inferred: agent-written UI and status code repeatedly claimed more than it did, and later passes made it "honest".
- **Problem visible:** yes.

### P3 Deferred things vanish
- **What they do.**
  - A ledger class for every deferral (USER_GATED, NEEDS_RATIFICATION, OFF_STRATEGY_OR_SPEC_ONLY, STALE_OR_OBSOLETE), each row with an "Acceptance" column. Some rows have explicit "trigger" conditions ("Accepted 2026-07-18 with trigger 'if it annoys in-app'", FERENDERER-LAYER-FLOOR, doneness-ledger.md USER_GATED).
  - A user rule against deferral: "NO deferrals allowed … slice results must return empty openItems or the run halts" (accountability-log.md:393-410, 2026-10-24).
  - The critic's mandate is "overriding unneeded deferrals" (accountability-log.md:9-11).
- **Evidence that deferrals survive.** OF-13 deferred on 2026-10-25 landed on 2026-10-31 (`7ea181b`, "wave 1 — Feedback spine, petal-map truth, OF-13"). F7 traced above landed through the polish plan.
- **Evidence that deferral lists fragment.** Deferrals live in at least five places: the ledger, the accountability log ("F7 … remains queued"), per-track metadata `open_items`, plan.md "Phase 3 (deferable, OD-12)", and the 607-box QA checklist. F7 never reached the ledger. "Tests deferred" was a standing rhythm (79 commits); the deferred test execution was batched into a "final sweep". The owner then **skipped** the campaign-end sweep on 2026-11-08 because the disk filled ("CAMPAIGN-END WORKSPACE SWEEP SKIPPED (user decision)", tracks/project_completion_20261104/checkpoint.md@7122f1e:9-11).
- **Where it breaks.** Deferred human checks do vanish in practice. qa-checklist-round4.md says "nothing below has been run yet" and has 607 unchecked boxes against 5 checked. The USER_GATED ledger rows (in-app verifies since 2026-07/08) are still open; for example, SB-INAPP-VERIFY says "repaired 118e666/e76bbb9; never re-verified".
- **Problem visible:** yes; deferred user verification accumulates without closure.

### P4 The instructions keep growing
- **What they do.** They keep the **root** AGENTS.md roughly flat (263 lines on 2026-04-11, 385 at HEAD, across 21 revisions, sizes.sh) and push everything else into **directory-level AGENTS.md** files that code links to by `§anchor`. The rule was introduced on 2026-07-10 (`053b4ad`) and hardened on 2026-07-17 (`609db51`): "Design rationale, the 'why', and cross-cutting notes live in a directory-level `AGENTS.md` next to the source, not in a multi-paragraph `///`/`//!` block … a new `//!` or `///` block that spans more than 1-2 lines … should be redirected into the directory's `AGENTS.md` with a one-line pointer left in the code" (code_styleguides/general.md@609db51:77-85). The PR template and the Definition of Done repeat it (PULL_REQUEST_TEMPLATE.md:12-13; workflow.md:86-87, 202-203).
- **Growth (all AGENTS.md files):**

  | Date | Files | Lines |
  |---|---|---|
  | 2026-05-01 | 1 | 263 |
  | 2026-07-15 | 26 | 3,725 |
  | 2026-08-01 | 34 | 6,522 |
  | 2026-10-01 | 47 | 9,801 |
  | 2026-10-15 | 50 | 18,133 |
  | 2026-11-01 | 50 | 20,952 |
  | 2026-11-10 | 84 | 34,319 |
  | 2026-11-21 | 91 | 38,543 |

  Command: `git rev-list -1 --before='<date> 23:59' HEAD` (a bare date takes the current time of day, so it gives different results on different runs), then summed `wc -l` of every AGENTS.md at that commit. The largest files are fe-sync/src 2,714, fe-api 2,699, fractalengine/src 2,474 and fe-database/src 2,348 lines. fe-sync/src/AGENTS.md has 60 headings, many named after QA IDs ("§stable-port … (QA-0145, 2026-11-07)").
- **Code pointers.** 1,978 references to `AGENTS.md` across 855 `.rs` files; 310 distinct `§anchor` names. About 4 point at anchors that exist nowhere as headings (`§kv`, `§plugin-bridge`, `§portal-install`, `§portal-resolver`); a few more match only loosely (grep over all AGENTS.md text at HEAD).
- **Instructions restated in many files.** The clippy decision ("user decision 2026-11-09") is cited in 18 files. Policies are also restated outside the repository's instruction files: the goal prompt `tracks/project_completion_20261104/goal-service.txt` (2026-11-04) still requires "workspace/all-targets Clippy with warnings denied", which contradicts the later rule.
- **Cost and where it breaks.** Inferred: directory AGENTS.md is effectively a per-module decision log and changelog, not an instruction file. It grows with every QA finding because the rule routes every "why" there, and nothing prunes it. The root file stays small only because content is pushed down.
- **Problem visible:** strongly; 146x growth in total instruction lines in about six months.

### P5 Cannot tell which part a change belongs to
- **What they do.**
  - Root AGENTS.md has a "File Ownership Map" (AGENTS.md:227-240), "Dependency direction" (:49-58) and "Entry Points for Common Tasks" (:298-332).
  - Directory AGENTS.md files own module-level rationale.
  - Slices declare file ownership (`owns`), and plans carry "file partitions … verified and collision-proofed" (tracks/terrain_proposal_delta_viz_20261025/plan.md:13).
  - test-batches.md maps tests to "usability regions … around how a user actually encounters the app, not crate boundaries" (test-batches.md:24-26).
  - Commit scopes must be crate names (workflow.md:123-133).
  - Hand-offs name file owners: "N5-08 still HANDED-OFF (fe-api/src/network.rs owner)" (accountability-log.md).
- **Where it breaks.** The root map is partly stale. It says NodeManager lives at `fe-ui/src/node_manager.rs`, VerseManager at `verse_manager.rs`, and "Add the panel rendering function to `panels.rs`" (AGENTS.md:142, 161, 303-332). At HEAD `verse_manager`, `node_manager` and `panels` are directories; the File Ownership Map lines 232-236 were updated to the directories, the prose was not. workflow.md lists "22 crates" as commit scopes (workflow.md:125); Cargo.toml has 27 members.
- **Problem visible:** partly (stale pointers inside the instruction file).

### P6 Decisions do not persist
- **What they do.** This is the most developed practice in the repository.
  - (a) A **ratification register**. Agent-taken defaults are tagged `[DEFAULTED]` and genuine calls `[USER]`. "Register entries are **never treated as settled until the user ratifies them** — do not state an unratified decision as fact in any doc or commit message" (workflow.md:47-50). The register started with 72 entries, "34 [USER], 38 [DEFAULTED]", gathered from a "37-agent track audit" plus "72 provisional decisions logged by the 3 implementation waves" (outstanding_decisions_20260715/spec.md@7122f1e:11-13). One grill on 2026-10-13 resolved 64 of them: "14 closed as superseded, 28 ratified as written, 22 decided in R4–R6" (spec.md:15). It has a "How to resolve" protocol (edit in place, dated line, flip tag).
  - (b) **Dated decision IDs** per program (D-1..D-72, D-CL*, D-DV-*, D-X*, D-C*). There are 214 distinct `D-…` IDs in `conductor/` (`git grep -ohE` count; approximate). Each has a recorded *reversal cost*: "*Reversal: expensive (wire and storage semantics)*" (RUNBOOK.md:985-989).
  - (c) A **session-open "AGGRESSIVE GRILL LOOP"**: "every session opens by re-aligning with the user through a multi-round `AskUserQuestion` loop … Record each round's answers into §3 Decisions immediately … Unasked items become ranked lines in §4 Assumptions" (RUNBOOK.md:15-38, user directive 2026-10-12).
  - (d) **Decision records** in conductor/decisions/ (7 files).
  - (e) "User directive"/"user decision" dated citations: 55 occurrences at HEAD.
- **Cost.** RUNBOOK §3 Decisions alone runs lines 972-1185. Decisions spread across the register, RUNBOOK §3, decisions/*.md, plan.md §0 and the accountability log. D-26, D-29, D-46 and D-53 have stayed open since 2026-10-13: D-26 because the proposal put to the owner was not accepted, and D-29, D-46 and D-53 because they need a user *action*, not a decision (spec.md:16-17).
- **Problem visible.** Reopening is handled explicitly: D-42 "supersedes its exit report's CONDITIONAL-GO" (tracks.md:36-40). The "user decision 2026-11-09" on clippy reversed months of "compile+clippy gates", and the repository records it as a decision rather than letting it drift. Policies flip back and forth (see Tried and abandoned) but each flip is dated.

### P7 The product drifts from the intent
- **What they do.**
  - (a) A **roadmap alignment pass** on 2026-07-14 classified every open track as CORE-ANALYTICS / ENABLING-HARDENING / FOUNDRY-CANDIDATE / PLATFORM-KEEP / OFF-STRATEGY, with priority, and stored the verdict in metadata `alignment` (`d87e548`; roadmap.md:190-225).
  - (b) **product.md "Status: what works today (re-audited 2026-10-31)"**: "Three read-only audits re-checked this list against the code". Each capability is classed "Shipped and wired / Built but not wired / Not yet", where "'Wired' means the capability is reachable from a shipped binary", with tracks linked for the gaps (product.md@7122f1e:88-135).
  - (c) Round-4 completeness critics check each spec FR/NFR as complete/partial/missing/obsolete/blocked-user/pending-run with file:line evidence. Across the 23 turn-4 files the rough tally is about 420 complete, 83 partial, 15 missing, 33 blocked-user, 10 obsolete, 6 pending-run (awk over table cells; approximate).
  - (d) The owner's in-app findings become tracks directly (F5, delta-viz).
- **Where it breaks.**
  - The structured alignment verdict (verdict, priority, rationale) exists on only 31 tracks, all `assessed: 2026-07-14`, and none was re-assessed. 29 tracks created later carry only a free-text `alignment` line instead (jq `.alignment|type` over metadata.json).
  - product.md itself admits "hands-on checking in the app is still rare … The one session on 2026-10-25 found 6 bugs" (product.md:91-93, 130-131).
  - The project_completion goal prompt pushes scope outward: "expanded scope is persisted in Conductor" (tracks.md:13).
- **Problem visible:** yes. The pivot was explicit and recorded; the per-track intent check was done once and not repeated.

### P8 Documents drift from the code
- **What they do.**
  - "Truth passes" as explicit slices: `3a1eaf7` (2026-11-13, "shipped-docs truth pass for MSRV, crate count, MCP tools…") and `1958882` (2026-11-14, "truth pass on clippy, CI sweep scope, MCP counts"). 107 commits mention truth/drift/recount/reconcile/re-verify (`git log -i -E --grep='truth|drift|recount|reconcil|re-verif'`).
  - A `## diagram-truth` footer of code anchors "so drift is easy to spot" (docs/diagrams.md@7122f1e:171-173).
  - Test assertions as doc oracles: `assert_eq!(TOOLS.len(), 64, "DEC-C14: …")` (fe-api/src/mcp/mod.rs@7122f1e:858-863), which fe-api/AGENTS.md:89 cites ("64-row `ToolSpec` table (length assert `mcp/mod.rs:859`)").
  - The ledger STALE_OR_OBSOLETE class lists doc and TODO cleanups.
- **Drift I checked at HEAD** (2026-12-09):
  - conductor/product.md:107 says "MCP server: 31 tools always advertised". Counting the `TOOLS` table: 31 non-seam-gated at `058404f` (2026-10-31, when it was written), 36 at `da0c620` (2026-11-08), and about 39 at HEAD, out of 64 total per the length assert. product.md is stale; fe-api/AGENTS.md is current.
  - README.md:340 says "26 workspace members", but Cargo.toml has 27 (`tools/fe-cli` was added in `13b6dd4`, 2026-11-20). workflow.md:125 says 22.
  - docs/diagrams.md "re-verified 2026-11-14" anchors: `fractalengine/src/main.rs:144` is now `let ch = ChannelHandles::new();`, and `spawn_network_thread` is at :146. `fractalengine/src/plugin_bridge.rs:4553` no longer exists (it became the `plugin_bridge/` directory). All this happened within 6 days of re-verification.
  - docs/architecture.md (last changed 2026-07-15) says "`fe-network` is an iroh networking helper used only by `fe-sync`". fe-network/Cargo.toml has `libp2p` and no iroh, and root AGENTS.md:42 says "no iroh dependency". architecture.md also shows only 6 crates.
  - Ledger rows overtaken by code: FEUI-IDENTITY-TODO ("Stale NodeIdentity TODO", fe-ui/src/plugin.rs:795) — there is no TODO in plugin.rs at HEAD and `NodeIdentity` is threaded at :1212. FEUI-MANIFEST-SAVE ("PetalManifestSave only logs (silent failure)", NEEDS_RATIFICATION) — at HEAD fe-ui/src/actions/mod.rs:1487-1490 saves through `requirements_state::save` and shows an error. Both are still listed as open.
  - test-batches.md:22 claims "**4242 total**" tests, while HEAD has 3,825 `#[test]` + 677 `#[tokio::test]` = 4,502 (`git grep -cE`).
  - .gitignore contradicts itself: "QA pass screenshots (fe-qa-pass skill) - verdict.md + findings.jsonl are tracked" sits beside `/qa/` being ignored since `accda61`. fe-qa-pass/SKILL.md (unchanged since 2026-11-01) still names `qa/features.md` etc. as "the canonical contract".
  - The ledger cites untracked files as evidence (`.omc/accountability/tick-20261015-0908.md`, doneness-ledger.md:83).
- **Cost.** Line-number citations (file:line everywhere in the ledger, AGENTS.md and completeness files) rot within days. The repository answers by re-citing ("this pass only re-cites its drifted line numbers", doneness-ledger.md:29), which is recurring bookkeeping.
- **Problem visible:** strongly.

### P9 Work is badly sized or handed out
- **What they do.**
  - Slices with explicit model tier, wave, owned files, dependencies and a security-review flag (slices.json).
  - Ledger rows sized S/M/L.
  - "Suggested batches for the next workflows (agent-doable, disjoint files)" (doneness-ledger.md:121).
  - A single cargo owner: "Only the designated main source/Cargo/live owner stages/launches apps. Code-only workers never run Cargo/apps" (.claude/skills/fe-qa-pass/SKILL.md:16).
  - "leaf slices never build/commit, one gate agent per wave inks" (accountability-log.md:725-726).
  - Cross-session pass-offs through `.omc/state/bus/passoff-*.md` (checkpoint.md:11).
- **Evidence of handout problems.**
  - Another actor pushed unexpectedly: "did ANOTHER actor push since `4765bc5`/`a6e1a4a`? (It happened twice …)" and "Who/what is the other actor that pushed `d198bd2` and `a064144` (a hermes-agent session? the user?)" (RUNBOOK.md:20-23, 48-49).
  - "prior run `wf_4f099aec-bc1` belonged to the dead 2026-10-15 session (cross-session TaskStop impossible)" (accountability-log.md:410-412).
  - "The running vision critic predates it (prompt fixed; not steered mid-run per the double-instance lesson)" (accountability-log.md:763-764).
  - "Finished W0 sat uncommitted + main red ~8 h behind a blocking question" (AC-5).
  - LLM peer agents in the swarm simulator cost "~90k tokens per peer per tick", which led to a switch to pre-scripted simulation (accountability-log.md:779-780).
- **Cost.** The 210-slice swarm ran at an estimated 60-90M tokens. A day of 279 commits cannot be reviewed by one human.
- **Problem visible:** yes.

### P10 Cannot trust the output
- **What they do.** A trust stack of agents checking agents:
  - a critic monitor with binding directives ("Its directives bind the orchestrator unless overridden **with a logged reason**", accountability-log.md:9-11);
  - advocate and critic reviewers per wave;
  - background security reviews per commit (OF-5..OF-14);
  - completeness critics per track;
  - auditors that un-tick plan boxes.

  Gate rules are specific: "Don't push code to main after a compile-only gate" (AC-2), and "Packaged binary never launched" became a required launch test (AC-9). The QA skill demands real evidence: "Read every PNG captured as evidence … never import old PASS records to manufacture 100%" (fe-qa-pass/SKILL.md:8, 47-48). An agent-drivable app surface was built so agents can check the GUI (AccessKit locator tree, screenshot and input APIs, default OFF behind `INPUT_GATE`; accountability-log.md:765-775).
- **What the human reads.** Decisions (through AskUserQuestion grills), push approvals, and in-app checks. These are explicitly "USER_GATED"; see the next section.
- **Where it breaks.**
  - Over-claims recur: "false 'CI green on 119dbd0 / tests pass' claims in ledger" (AC-12); "Commit title amended (said DPAPI, implements DACL)" (accountability-log.md:698); "OF-4: RP-4 `4d3a1a6` claims the fix in its title … UNVERIFIED" (:403-405); "retract a false append-door claim" (`04cefe8`, 2026-08-18).
  - Verification is repeatedly traded for speed: "a lot of the time keeps going to build times and test gates — fast forward: get code complete, refine after" (accountability-log.md:393-395); tests only when told (2026-11-07); clippy removed (2026-11-09); the campaign-end sweep skipped (2026-11-08).
  - CI tests three crates plus two fe-sync tests (README.md:144; build-artifacts.yml:398-450).
  - The critic's hourly cron "was attempted 2026-10-13 and denied by the permission classifier" (accountability-log.md:14-15).
- **Problem visible:** yes.

### P11 Overwhelm over time
- **What they do.**
  - RUNBOOK §0 makes every session start by retrieving context ("Report drift between this file and reality in the first message"). Agent memory entries are named (`completeness-campaign-20261010`, `long-horizon-autonomy-directive-20261010`, RUNBOOK.md:24-25).
  - Periodic compaction: tracks.md shrank 566→379 lines (`99d91df`, 2026-07-11, "archive 37 completed tracks"), 387→210 (`a7424e9`, 2026-07-15, "archive 28 tracks … tracks.md rebuilt as live board") and 759→412 (`97663e4`, 2026-10-11). RUNBOOK was rolled 835→147 lines (`30f10e5`, 2026-10-10, "roll RUNBOOK to mission-complete state").
  - "Completion = retro + archive" (workflow.md:43-46): 90 archived tracks, 23 retro.md.
  - "end-only" report cadence (RUNBOOK.md:56).
- **Where it breaks.** After the October roll the RUNBOOK regrew from 236 lines (2026-10-11) to 1,770 (2026-11-20), with a §2 State of about 820 lines (RUNBOOK.md:111-931). Markdown files added per month: Jul 192, Oct 74, Nov 467. The owner's in-app attention is the bottleneck: 15 USER_GATED rows; "Hands-on checking in the app is thin"; 607 unchecked QA boxes.
- **Problem visible:** yes; the volume of state outpaces the one human reader.

### P12 Document sprawl
- **What they do.**
  - A "no single global plan file" principle: "The track is the source of truth" (workflow.md:13-15).
  - Three-part division: board (where tracks stand), ledger (what to do next), metadata (machine state) (tracks.md:16-20).
  - OKF YAML frontmatter with a required `type` on every conductor markdown file (workflow.md:41-42).
  - The July cleanup deleted "~5000 lines of accumulated cruft — both PLAYBOOK.md files … all one-off WORKER_REPORT/P3_REPORT/CHERRYPICK/W5_HANDOFF files" (`8116048`, 2026-07-14).
- **Where it breaks.**
  - `conductor/` is 605 markdown files and 106,200 lines including JSON (`git ls-files -z conductor | xargs -0 cat | wc -l`).
  - New file types keep appearing per track: completeness-turn3/4, review-turn4/5 directories, R-NET.md/R-INT.md, checkpoint.md (71 KB) plus checkpoint-history.md (88 KB), evidence/ PNGs and JSON receipts.
  - Dated one-off files sit at the top level (handoff-20261101-qa-chain.md, qa-chain-progress-20261101.md).
  - The real control plane is outside the repository (`.omc/plans/*.js`, critic brief, tick reports, pass-off bus). The QA register went from tracked to untracked within 5 days (`accda61`).
  - A reader must consult README, product.md, roadmap.md, tracks.md, the ledger, RUNBOOK, the accountability log, metadata.json and AGENTS.md to know where things stand.
- **Problem visible:** strongly.

### Other: Machine-resource limits shape process
- The test policy exists because of one machine. On 2026-11-08 `cargo test --workspace` "left 258 GB of executables and PDBs in `target/debug/deps`, filled the disk and died of commit exhaustion" (AGENTS.md:260-263).
- This led to the chunked runner (`64bf76f`) and "tests run only when told" (`fe4b371`).
- AC-8 and AC-48 directives manage incremental dirs and cargo timeouts.
- Inferred: much of the "verify later" drift is a resource constraint, not only a speed preference.

### Other: Open project management as a public artefact
- conductor/ is published deliberately ("open project management (decision D-70, ratified 2026-07-17)", conductor/README.md:9-14).
- This produced extra work to keep private names out: `880996a` (2026-11-20, "keep private-layer product names out of the public runbook"); `2343ff8` "stop tracking the per-machine session log"; `.gitignore` notes the session log "records local paths and private track names, never tracked".

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis
**Found, in several layers, and partly decayed.** The repository writes down high-level wishes and decisions, investigates the product against each, and records the result as status checklists:

1. **Wishes, written.** roadmap.md (the 2026-07-14 pivot: "highly-spatial reporting that plugs into existing BI + IoT tooling", with ranked initiatives) and product.md (target users, Success Metrics such as "A user can copy a query URL … and get rows in PowerBI … without reading documentation", product.md:192-205). Per-track spec.md files hold FR/NFR acceptance criteria.
2. **Investigated against the product.**
   - (a) 2026-07-14: an alignment pass gave every open track a verdict against the roadmap, stored in metadata (`d87e548`).
   - (b) 2026-10-10: "three-auditor board reconciliation" checked every plan tick against code and git; it un-ticked 4 over-claims and reclassified every remaining item (doneness-ledger.md:12).
   - (c) 2026-10-31: product.md was "re-audited" by "three read-only audits" into Shipped-and-wired / Built-but-not-wired / Not-yet (product.md:88-135).
   - (d) 2026-11-13: round-4 completeness critics produced per-requirement tables (complete/partial/missing/blocked-user/obsolete with file:line).
   - (e) 2026-11-13/14: qa-checklist-round4.md turned 210 slices into human-runnable checks.
3. **Checklists showing where things stand.** The ledger classes (AGENT_DOABLE_RATIFIED 125 / NEEDS_RATIFICATION 30 / USER_GATED 15 / OFF_STRATEGY 16 / STALE 18) with Acceptance columns; per-track Done/Open counts; the `implemented_pending_inapp_verify` status; and the product.md status list.

**How well it worked.**
- It caught real gaps: four over-claimed ticks, a board saying "NOT started" for landed work, stale plan ticks, and "Query tab's Scope label is COSMETIC" (accountability-log.md:678).
- Product.md's "Built but not wired" list is an unusually honest summary (for example, the plugin host "runs in the host binary behind an opt-in admission gate … No package can be installed in-app yet").

**What happened over time.**
- Each investigation was a **one-off campaign**. The structured alignment verdict was never re-assessed after 2026-07-14; later tracks got only a free-text `alignment` line.
- The ledger was maintained densely for five days, then appended to rather than reconciled. At HEAD it contradicts metadata on at least four tracks, its "remaining" class counts include 74 DONE rows, and two open rows are already resolved in code.
- product.md's status list (2026-10-31) is already wrong on the MCP count three weeks later.
- The human-facing checklist (607 boxes) is almost untouched.

Inferred: the hypothesis works as a periodic audit by agents with code access. It does not stay true by itself, and a single owner cannot run the final human verification step at the rate agents produce work.

## Instruction files in detail
**Root AGENTS.md size over time** (sizes.sh):

| Commit | Date | Lines | Note |
|---|---|---|---|
| `1bea881` | 2026-04-11 | 263 | created ("refine") |
| `0e9a0b7` | 2026-07-04 | 317 | hermes-agent era |
| `92128e1` | 2026-10-08 | 321 | |
| `ff8b1e4` | 2026-10-11 | 334 | iroh 1.3 port notes |
| `4505e94` | 2026-10-25 | 354 | |
| `fe4b371` | 2026-11-07 | 373 | test execution policy added |
| `64bf76f` | 2026-11-08 | 377 | chunked runner |
| `da0c620` | 2026-11-08 | 378 | "correct MCP tool counts" |
| `13b6dd4` | 2026-11-20 | 385 | `fe` CLI pointer |

- **Structure.** Project Overview; Crate Structure; fe-webview; 4-Level Hierarchy; 3 Manager Pattern; Key Bevy Patterns; File Ownership Map; Test execution policy (user directive 2026-11-07); What NOT to Do (7 anti-patterns); Entry Points for Common Tasks; §petal-map; §tileset-p2p; and one-line pointers ("Licensed hexons: fe-hexon/src/AGENTS.md §entitlement …").
- **Layering.** The root file points into 90 directory AGENTS.md files by `§section` names (AGENTS.md:6, 24-26, 40, 103-107, 349-385). Directory files are module notes whose headings are dated and tied to IDs (fe-sync/src/AGENTS.md: 60 headings, such as "§relay-health (track `p2p_asset_streaming_20260718` FR-1 / decision D-77; SYNC-RELAYWATCH 2026-10-11)").
- **Totals over time:** 1 file / 263 lines (May), 26 / 3,725 (mid-July), 47 / 9,801 (Sept), 50 / 20,952 (Nov 1), 91 / 38,543 (Nov 21). 42 directory files were added in November alone (`git log --diff-filter=A -- '*/AGENTS.md'` by month).
- **How the root is kept small.** By rule, everything is pushed down. code_styleguides/general.md requires moving multi-line doc comments into the directory AGENTS.md on next edit ("Grandfather / migration rule … never as a bulk rewrite. Every crate gains an `AGENTS.md` lazily on first substantive edit", general.md@609db51:86-91). Code then points back with `§anchor` (1,978 references in 855 `.rs` files).
- **Other instruction files.**
  - conductor/workflow.md: 234 → 209 lines. Rewritten on 2026-07-17 from stock Conductor (TDD, ">80% coverage", git notes, per-task commits) to "track is the source of truth … One sweep at the end … Verification evidence lives in the track folder, **not** git notes" (workflow.md@c099b7b vs @7122f1e).
  - conductor/RUNBOOK.md (1,770 lines; a session protocol in practice).
  - .claude/skills/fe-qa-pass/SKILL.md (132 lines).
  - .claude/agents/design-patterns.md (107 lines; an Opus reviewer) mirrored in .codex/agents/design-patterns.toml (99 lines). These are the only Codex-specific files.
  - Per-track "ORCHESTRATOR STEER (binding; maintained by the orchestrating session, do not edit or remove)" blocks inside checkpoint.md (tracks/project_completion_20261104/checkpoint.md:9).
  - goal-service.txt (a long goal prompt for an autonomous run).
- **What moved out.** Rationale went from inline doc comments to directory AGENTS.md. The PLAYBOOK prompt cookbooks were deleted (`8116048`). Orchestration prompts moved into untracked `.omc/plans/*.js`.

## What the human reads and what is trusted
- **The human reads:**
  - The answers to grill questions. Sessions open with AskUserQuestion rounds whose answers agents record (RUNBOOK §0, §3).
  - Push decisions ("USER DECISIONS (AskUserQuestion, 2026-10-26): (1) PUSH IMMEDIATELY", accountability-log.md:701).
  - The ratification register; the 2026-10-13 grill resolved 64 entries in one sitting.
  - In-app behaviour, when they look ("In-app verification findings (user, 2026-10-25 19:13) — batch F1-F6").
- **Explicitly user-gated:** in-app GUI checks, repo settings, pushing tags, the campaign-end test sweep ("the sweep is the user's call", checkpoint.md:11), and test runs in general ("Run tests only when explicitly told — by the user", AGENTS.md:249).
- **Trusted without human reading:** code, reviews and ledger bookkeeping, through agent critics, advocates, security reviewers and completeness critics. No PR review exists. "In-app verification is user-gated: … mark it done-pending-user-verify, list the manual steps in the track folder, and continue — do not pause the session waiting for confirmation" (workflow.md:77-80).
- **Inferred:** the human reads decisions, not diffs. Correctness rests on agent-on-agent review plus a rarely run end-to-end sweep. Several recorded incidents show agents over-claiming in commit titles and ledgers (P10).

## How practices changed over time
- 2026-03-21: Conductor set up (`c099b7b`). Stock workflow: TDD, >80% coverage, git notes, plan.md as truth. Root PLAYBOOK.md: "Copy-paste prompts for oh-my-claudecode plugins. Write-first, validate-last. No `cargo build` … until Wave 6" (PLAYBOOK.md@8116048^:1-4). Ten tracks were implemented in a day (`f0d1637`, 2026-03-22).
- 2026-03-22: `.omc/` untracked (`8328d43`); orchestrator state leaves the repository for good.
- 2026-04-11: root AGENTS.md created (263 lines). 2026-04-28: `.claude/next-session-prompt.md` handoff (single use).
- 2026-07-04..10-12: "hermes-agent" commits (210).
  - 2026-07-10: the directory-AGENTS.md rule (`053b4ad`).
  - 2026-07-11/15: mass archives and the tracks.md live-board rebuild.
  - 2026-07-14: roadmap pivot plus alignment pass; both PLAYBOOKs deleted as "stale 'no cargo until Wave 6' cookbooks" (`8116048`).
  - 2026-07-15: decision register.
  - 2026-07-17: workflow rewritten (no TDD/coverage/git notes; one sweep at end); conductor/ declared open PM (D-70); OKF frontmatter.
- 2026-08-16: RUNBOOK.md as "session handoff for Workstream G" (`00e2189`).
- 2026-10-10/11: doneness audit plus ledger; three new statuses; RUNBOOK rolled to 147 lines. 2026-10-12: grill-loop session protocol. 2026-10-13: history purge; accountability critic log starts.
- 2026-10-24: "FF rhythm". The per-slice compile+clippy gate was replaced by `cargo check` only; all reviews moved to one refine phase; "NO deferrals".
- 2026-10-31: open-core alignment; product.md status re-audit; polish lanes with advocate+critic.
- 2026-11-01: QA harness, fe-qa-pass skill, tracked qa/ evidence, test-batches.md; "no new test functions" policy. Codex runs 2026-11-01..03 (359 commits).
- 2026-11-06: QA evidence untracked (`accda61`). 2026-11-07: tests only when told (`fe4b371`). 2026-11-08: chunked runner; `cargo test --workspace` retired (`64bf76f`). 2026-11-09: clippy removed from CI and every gate (`3c225eb`).
- 2026-11-13/14: round-4 210-slice swarm; completeness critics; QA checklist; round-5 reviews. The accountability log's last entry is 2026-11-14.
- 2026-11-20: relay_record_warehouse with machine-readable `slices.json`; RUNBOOK at 1,770 lines.

## Tried and abandoned
- **PLAYBOOK prompt cookbooks with a "write-only" guard.**
  - Introduced 2026-03-21/22 (root PLAYBOOK.md, 1,847 lines; conductor/PLAYBOOK.md, 935 lines). Dropped 2026-07-14 (`8116048`) as "stale 'no cargo until Wave 6' cookbooks". Replaced by tracks, the RUNBOOK and later `.omc/plans/*.js`.
  - Inferred: the "write-first, validate-last" idea returned in October and November as the FF rhythm and "tests only when told", without the cookbook.
- **Stock Conductor discipline (TDD, >80% coverage via tarpaulin, git notes per task, commit per task).** Introduced 2026-03-21; dropped 2026-07-17 (`609db51`, "workflow … rewritten to post-pivot reality"). Replaced by "one commit per coherent batch" and "Verification evidence lives in the track folder … **not** git notes" (workflow.md:96-103).
- **Per-slice compile+clippy gates, and later clippy entirely.** The per-slice gate was dropped 2026-10-24 (FF directive, reason: "gate wall-clock dominated the campaign"). Clippy was dropped everywhere 2026-11-09 (`3c225eb`), recorded as "user decision 2026-11-09"; no reason is given in the files I read.
- **`cargo test --workspace` as the sweep.** Retired 2026-11-08 (`64bf76f`) after it filled the disk (258 GB). Replaced by the chunked batch runner.
- **Tracked QA evidence (qa/ verdicts, findings.jsonl, scenario catalog).** Tracked 2026-11-01..05; untracked 2026-11-06 (`accda61`, preceded by `ecb8cdf` "no qa"). The files "stay on disk". No reason is stated beyond the subject; inferred: volume and churn (pass evidence JSON per run).
- **Per-wave advocate/critic ritual.** Introduced 2026-10-31; "The per-wave ritual is superseded by round-4 critic lanes" (accountability-log.md, 2026-11-13 entry).
- **Hourly critic cron.** Attempted 2026-10-13 and "denied by the permission classifier"; the critic ran at workflow boundaries instead (accountability-log.md:14-15).
- **LLM peer agents in the P2P swarm simulator.** Tried 2026-11-07 ("minutes per step … ~90k tokens per peer per tick"); replaced by a "PRE-SCRIPTED swarm simulation" (accountability-log.md:779-780).
- **Roadmap alignment verdicts in metadata.** Introduced 2026-07-14; never re-assessed. Later tracks carry only a free-text `alignment` line. Replaced by the prose re-audit of 2026-10-31 and the completeness critics.
- **Single-use handoff files** (`.claude/next-session-prompt.md` 2026-04-28; `conductor/handoff-20261101-qa-chain.md`). Each has 1 commit; replaced by RUNBOOK §8 Session log and the untracked pass-off bus.

## Claims versus evidence
- "each track's `metadata.json` is the machine source of truth for status" (conductor/README.md:27-28). **Not upheld**: 22 status spellings, and metadata contradicts the ledger or board on at least four tracks (P1).
- Ledger "Remaining work by class … 125 AGENT_DOABLE_RATIFIED". The row count verifies, but **74 of those rows are marked DONE**, so they are not "remaining".
- product.md "MCP server: 31 tools always advertised". **Was true** at `058404f` (2026-10-31) and **stale** at HEAD (about 39 of 64).
- README "26 workspace members" is off by one (27). workflow.md "22 crates" is off by five.
- docs/diagrams.md "re-verified 2026-11-14" anchors: drifted within 6 days (main.rs:144 → :146; plugin_bridge.rs gone).
- test-batches.md "4242 total" tests. HEAD has 4,502 by the same attribute grep. The file says the counts are "approximate" and gives the basis date 2026-11-01.
- The ledger's TODO-cleanup rows marked "DONE 2026-11-13 (no TODO at HEAD)" — fe-sync/src/status.rs, blob_store.rs, fe-database queries.rs, role_manager.rs, api_token_store.rs — **verified**: no TODO in those files at HEAD.
- The ledger row-count recount "Verified by a literal count of `| **ID** |` rows" — **verified** (125/30/15/16/18).
- "OF-13 … next-campaign batch" was **verified** to land (`7ea181b`).
- Author says (accountability-log.md:596): "Final sweep 4008/0/19 + harness 18/18". I cannot verify this without running tests (rules forbid it); it is backed only by the agent-written log. product.md:92 repeats "4008 passed / 0 failed".

## Costs, limits, and what does not transfer
- **Suits:** one technically fluent owner with a large token budget, a fast-moving greenfield system, and tolerance for heavy written bookkeeping. They need to delegate verification to agent critics, accept user-gated checks piling up, and want decisions captured with dates and reversal costs.
- **Costs:**
  - About 106k lines in conductor/ and about 38.5k lines of AGENTS.md against 586k lines of Rust.
  - About 613 commits touch conductor/.
  - Audit passes need many parallel agents ("three auditors", "37-agent track audit", about ten completeness critics).
  - Bookkeeping commits re-cite drifted line numbers.
  - A runbook that no human could read in a session (1,770 lines).
- **Does not transfer:**
  - To teams: there are no PRs or issues, the orchestration code is untracked, and coordination relies on a private pass-off bus.
  - To projects needing CI-level assurance: CI tests 3 crates, clippy is off, and the full sweep was skipped.
  - Where line-number citations are the evidence format: they rot within days.
  - Where the owner cannot spend time in the app: user-gated rows and the 607-box checklist stay open.
- **What transfers:**
  - The `[DEFAULTED]` versus `[USER]` ratification register with "never state an unratified decision as fact".
  - Statuses that separate "code landed" from "verified in the product".
  - Un-ticking over-claims by checking each tick's own acceptance test.
  - Product status classes "wired / built-not-wired / not-yet" defined by reachability from a shipped binary.
  - Recording reversal cost with every default.
  - A stop-rule for chains of review findings.

## Notable excerpts
- "It un-ticked 4 over-claims, each because the task's own acceptance test was missing." (conductor/doneness-ledger.md@7122f1e:12)
- "Register entries are **never treated as settled until the user ratifies them** — do not state an unratified decision as fact in any doc or commit message." (conductor/workflow.md@7122f1e:49-50)
- "User directive 2026-10-13: a critic monitor periodically checks the long-horizon session and steers for accountability — overriding unneeded deferrals and ordering review agents. Its directives bind the orchestrator unless overridden **with a logged reason** here." (conductor/accountability-log.md@7122f1e:9-11)
- "'Wired' means the capability is reachable from a shipped binary. The test sweep is 4008 passed / 0 failed, but hands-on checking in the app is still rare" (conductor/product.md@7122f1e:91-93)
- "a lot of the time keeps going to build times and test gates — fast forward: get code complete, refine after" … "NO deferrals allowed" (conductor/accountability-log.md@7122f1e:393-395)
- "Design rationale, the 'why', and cross-cutting notes live in a directory-level `AGENTS.md` next to the source, not in a multi-paragraph `///`/`//!` block." (conductor/code_styleguides/general.md@609db51:77-79)
- "every session opens by re-aligning with the user through a multi-round `AskUserQuestion` loop. Do not start building until the loop ends." (conductor/RUNBOOK.md@7122f1e:17-18)
- "Compiled from 210 of 210 slices (round-4 swarm, now complete; nothing below has been run yet). Tick a box only after you saw the stated result." (conductor/qa-checklist-round4.md@7122f1e:7-8)
- "Report current-pass coverage only; never import old PASS records to manufacture100%." (.claude/skills/fe-qa-pass/SKILL.md@7122f1e:47-48)
- "Note: the plan's own annotations … were written before I-DB-1 and I-DOC-CORE landed. Both are done at HEAD … the ticks in `plan.md` are stale." (conductor/tracks/map_scale_authority_20260716/completeness-turn4.md@7122f1e:13-16)

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Conductor tracks (spec/plan/metadata per feature; archive + retro on completion) | P1, P9, P11 | 2026-03-21 | in use, heavily extended | conductor/workflow.md:27-46; `c099b7b` |
| tracks.md live board with periodic compaction by archiving | P1, P11, P12 | 2026-03-21; rebuilt 2026-07-15 | in use; counts labelled "historical snapshots" | tracks.md:13; `a7424e9`, `97663e4` |
| Extra statuses separating landed from verified (`implemented_pending_inapp_verify`, `blocked_on_ratification`, `off_strategy`) | P1, P10 | 2026-10-10 | changed (vocabulary sprawled to 22 values) | tracks.md:19-24; jq over metadata.json |
| Doneness ledger: classified remaining work with size, evidence, acceptance | P1, P3 | 2026-10-11 | in use but decaying (appended, contradicts metadata) | conductor/doneness-ledger.md; `97663e4` |
| Multi-auditor tick-against-code reconciliation (un-tick over-claims) | P1, P10, P7 | 2026-10-10 | episodic | doneness-ledger.md:12 |
| Per-track completeness critics (FR/NFR → complete/partial/missing with file:line) | P1, P7, P10 | 2026-11-13 | episodic (26 files) | tracks/*/completeness-turn4.md; `83a1fdc` |
| Product status re-audit: wired / built-not-wired / not-yet | P7, P1 | 2026-10-31 | not refreshed since; partly stale | product.md:88-135; `058404f` |
| Roadmap alignment verdict per track in metadata | P7 | 2026-07-14 | abandoned (never reassessed) | `d87e548`; roadmap.md:190-225 |
| Ratification register ([USER]/[DEFAULTED]/[RESOLVED]) | P6 | 2026-07-15 | in use (4 open) | outstanding_decisions_20260715/spec.md |
| Session-open grill loop via AskUserQuestion; decisions with reversal cost; ranked assumptions | P6, P11 | 2026-10-12 | in use | RUNBOOK.md:15-61, 972-1318 |
| Accountability critic with binding directives and logged overrides | P10, P3 | 2026-10-13 | stopped after 2026-11-14 | conductor/accountability-log.md |
| Advocate + critic reviewers per wave; reviewers fix their own findings | P10 | 2026-10-31 | superseded by round-4 critic lanes | accountability-log.md:720-726 |
| Review-chain stop-rule (defer nth-order findings to next campaign) | P2, P10 | 2026-10-25 | used once, followed through | accountability-log.md:637-660; `7ea181b` |
| Directory-level AGENTS.md for rationale, `§anchor` pointers from code | P4, P5, P8 | 2026-07-10 | in use; 38.5k lines | code_styleguides/general.md@609db51:77-91 |
| Slices with tier, wave, owned files, security flag (`slices.json`) | P9, P5 | 2026-11-20 (as JSON) | in use | tracks/relay_record_warehouse_20261120/slices.json |
| Single cargo owner; leaf slices never build | P9 | 2026-10-31 | in use | fe-qa-pass/SKILL.md:16; accountability-log.md:725-726 |
| Tests only when told; named test batches; chunked runner | P10, Other | 2026-11-07/08 | in use | AGENTS.md:244-265; conductor/test-batches.md |
| Truth passes and code-anchored diagram footer; test-asserted counts | P8 | 2026-11-13/14 | in use; anchors already drifting | `3a1eaf7`, `1958882`, docs/diagrams.md:171; fe-api/src/mcp/mod.rs:858 |
| Agent-drivable GUI (screenshots, input, AccessKit) + fe-qa-pass skill | P10 | 2026-10-31/11-01 | in use (skill frozen since 11-01) | .claude/skills/fe-qa-pass/SKILL.md |
| Human QA checklist compiled from slices | P10, P3 | 2026-11-13 | written, almost unused (5/612 ticked) | conductor/qa-checklist-round4.md |
| PLAYBOOK prompt cookbooks with write-only guard | P9 | 2026-03-21 | abandoned 2026-07-14 | `8116048` |
| Stock TDD / coverage / git notes | P2, P10 | 2026-03-21 | abandoned 2026-07-17 | workflow.md@c099b7b vs `609db51` |
| Tracked QA evidence in qa/ | P10 | 2026-11-01 | abandoned 2026-11-06 | `accda61` |
| Clippy gate | P10 | 2026-03 | abandoned 2026-11-09 | `3c225eb` |

## Open questions and thin evidence
- The orchestration layer (`.omc/plans/*.js`, the critic brief, tick reports, the pass-off bus, agent memory entries) is untracked. Who dispatches what, and with what prompts, is visible only through log summaries. I could not read the critic's standing brief.
- `conductor-okf` (the Conductor variant used for `new-track`) and "OKF" frontmatter are not in the repository; I cannot tell how much of the status scheme is the plugin's and how much is local.
- "hermes-agent" commits with the owner's email. Whether it is a separate agent product or a local alias is not stated in the files I read.
- The history rewrite of 2026-10-13 means pre-October SHAs are post-rewrite. I did not check whether any content (beyond the licensed GLB) was removed.
- Model names in trailers (Claude Fable 5/5.1/5.2, Haiku 5.5, Opus 5.5) are taken as written; I did not verify them.
- I did not run any tests, so the "4008/0" sweep result is unverified.
- The tallies of completeness-critic table statuses (about 420/83/15) come from a rough awk over table cells and may include header and stray cells.
- The MCP "always advertised" count at HEAD (about 39) comes from a regex parse of the `TOOLS` table. The total (64) comes from the length assertion; my parse found 62 entries.
- No issue or PR data exists, so I could not study GitHub-side work handling. The default labels and templates appear to be OSS scaffolding only.
