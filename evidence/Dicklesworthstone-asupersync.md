# Dicklesworthstone/asupersync
A Rust async runtime (structured concurrency, cancellation as a protocol, deterministic "lab" replay, plus a large protocol stack and a file-transfer system called ATP) built by one owner directing swarms of coding agents that commit straight to `main`.

## Studied
- URL: https://github.com/Dicklesworthstone/asupersync
- HEAD studied: `6a434c402` (2026-12-09 00:10 -0500, "Point the Darwin UDP guard ledger at its category policy").
- Clone type: partial (`--filter=blob:limit=300k --no-checkout`, repository about 1.03 GB per `gh-axi api repos/... --jq .size` = 1033049 KB). Files read with `git show HEAD:<path>`; large blobs (`.beads/issues.jsonl` 48.7 MB, `audit_index.jsonl` 1.5 MB) fetched on demand into a scratch directory and analysed with `jq`.
- Date of study: 2026-12-09.
- Sources: full git history (26,057 commits); every root-level management file; `.beads/issues.jsonl` at HEAD (13,546 records, analysed in bulk); `audit_index.jsonl` (5,305 rows); AGENTS.md at all 69 revisions (line counts); the bridge plan in full at its structural level and its main sections verbatim.
- GitHub: all 73 issues and all 9 pull requests listed (`gh-axi issue list --state all --limit 200`, `gh-axi pr list ...`); 6 issues read in full with comments (#54, #61, #65, #89, #90, #91), chosen because they are the owner's P0 release-gate reports or external critiques that changed the docs; 3 pull requests read (#3, #34, #84). Label list read (9 default labels only). Actions runs endpoint queried once (latest run 2026-09-07).

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 21,165 tracked files; 6,429 `.rs` files, 173.8 MB of Rust; about 4.34 M lines in the Rust files up to 300 KB (32 larger Rust files, 17.6 MB, not counted); 1,165 `.md` files; 1,620 integration-test files under `tests/` | `git ls-tree -r -l HEAD`; `cat-file --batch` over `.rs` blobs ≤300 KB piped to `wc -l` |
| Long-lived | First commit 2026-01-16 (`b332c4ff0` "Initial commit: Asupersync design specification"); last 2026-12-09; active every month: Jan 676, Feb 2251, Mar 2028, Apr 4515, May 6698, Jun 2804, Jul 951, Aug 1154, Sep 1724, Oct 2374, Nov 703, Dec 179 (author dates) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commit count | 26,057 (433 merges) | `git rev-list --count HEAD`; `--merges` |
| Authors | One person under several identities: "Jeffrey Emanuel" 18,646 + "Dicklesworthstone" 5,434 + "Jeff Emanuel" (GitHub noreply) 1,543 + "Jeff Emanuel" 367 + small aliases; bot-like: "Claude" 34, "Gemini" 5, one "IndigoChapel" | `git shortlog -sne HEAD` |
| Model-written | 12,032 of 26,057 commits (46%) carry a `Co-Authored-By` trailer; leading trailers: Claude Opus 4.6 2,158, Claude Sonnet 4 1,856, Claude Opus 5.5 (1M) 1,269, Claude 1,137, Opus 4.8 (1M) 1,041, Opus 4.6 (1M) 965, Opus 4.7 (1M) 953, Opus 4.5 888, Opus 5.5 628, Opus 4.8 458; also Grok, OpenAI Codex, Devin, agent names (SapphireHill 31). Trailer share by month (all commits, author date): Jan 77%, Feb 90%, Mar 98%, Apr 43%, May 20%, Jun 54%, Jul 40%, Aug 7%, Sep 32%, Oct 70%, Nov 6%, Dec 0%. Absence of trailers is not human authorship here: the bead tracker names 1,046 distinct assignees (agent handles such as SapphireHill, cc_1, Codex), and Nov–Dec commit bodies say "Rust/Cargo execution is unavailable in this session" (agent wording under the land-then-heal rule) | `git log --format=%B \| grep -iE '^co-authored-by:'`; per-month `git log -i --grep='^co-authored-by:'`; `jq '.assignee' .beads/issues.jsonl \| sort -u \| wc -l` |
| Statement in repo | Author says (issue #65 comment): "Is it AI-written? Largely, yes, and on purpose ... coding agents do most of the typing" — backed by trailers and tracker assignees | https://github.com/Dicklesworthstone/asupersync/issues/65 |
| Team | One owner; README "Contributing": "I do not accept outside contributions"; all 9 external PRs closed unmerged | `README.md@6a434c402` lines 3730-3734; `gh-axi pr list` |

Verdict: qualifies on all four criteria — very large, 11 months of daily activity, mostly model-written (trailers on 46% overall, near 100% in Feb–Mar, the rest plausibly agent-written but not provable from trailers), one person. Scout figures confirmed: 26,057 commits; 12,032 trailered (scout said 12,040; difference likely trailer-matching rules); last 100 commits have no trailers (confirmed).

## What the project is
- Purpose: "Spec-first, cancel-correct, capability-secure async for Rust" (`README.md@6a434c402` line 16). Tasks are owned by regions that close to quiescence; cancellation is request → drain → finalize; effects flow through a capability context `Cx`; a deterministic `LabRuntime` replays schedules (`README.md` TL;DR, lines 30-45; `AGENTS.md@6a434c402` lines 889-913).
- Design bible: `asupersync_plan_v4.md` ("Asupersync 4.0 Design Bible", North Star statement) and `asupersync_v4_formal_semantics.md`, both in the initial commit `b332c4ff0` (2026-01-16); Lean and TLA+ models under `formal/`.
- Layout: main crate `src/` (3,193 `.rs` files: runtime/scheduler, cx, channel, sync, combinator, cancel, obligation, lab, trace, net, http/h2/h3, quic, tls, grpc, database (sqlite/postgres/mysql), messaging (redis/nats/kafka), raptorq, distributed, remote, ATP file transfer under `src/net/atp` and `src/atp`, plus `src/agent_swarm/` (swarm control plane code inside the product, added `1e47f0293` 2026-05-25)); workspace crates `asupersync-macros`, `asupersync-browser-core`, `asupersync-tokio-compat`, `asupersync-wasm`, `asupersync-zstd`, `franken_kernel`, `franken_evidence`, `franken_decision`, `frankenlab`, `conformance`; JS packages under `packages/`; 11,822 files under `fuzz/` (`AGENTS.md` lines 924-983; `git ls-tree`).
- Release: crate version 0.7.0 (`Cargo.toml` line 24); GitHub releases v0.4.0 … v0.7.0 (`gh-axi release list`). Owner says it is a dependency of "more than a dozen production projects" (`AGENTS.md` line 369), mostly the owner's own (issue #65 comment).

## The management surface
| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `AGENTS.md` | All rules for all agents | 1,501 lines / 91 KB | `b332c4ff0` 2026-01-16 (578 lines) | `e30c91fd7` 2026-11-08 | agents (trailers Opus 4.5…5.5) at owner direction | yes, grows monotonically |
| Claude pointer | `CLAUDE.md` | Delegates to AGENTS.md, 4-rule quick reference | 1.3 KB | `252d35c12` 2026-05-26 | same | agent | no change since creation |
| Beads tracker | `.beads/issues.jsonl` (+`config.yaml`, `interactions.jsonl`, stale `README.md`) | Task graph: status, priority, deps, close reasons | 13,546 records, 48.7 MB | Jan 16 (Go `bd`), switched to Rust `br` 2026-01-18 (`28acb3473`) | `335fa78d5` 2026-12-06 | agents via `br` | barely: 16 beads created in Nov, 1 in Dec |
| Bridge plan / reality checks | `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` | Vision crosswalk (goal → evidence status → owning bead), refreshed Sep 1, 4, 15, 22, 23 | 2,242 lines / 206 KB | `25756c17c` 2026-09-01 | `897d7285a` 2026-09-28 | "root" agent session + read-only auditor agents | no; frozen since Sep 28 |
| Earlier reality check | `docs/reality-check-2026-04-24.md` | README roadmap crosswalk | 1 commit | `0f192ae63` 2026-04-24 | same | agent | no |
| Design bible | `asupersync_plan_v4.md`, `asupersync_v4_formal_semantics.md` | Intent and invariants | 53 KB / 58 KB | `b332c4ff0` 2026-01-16 | `31fd93978` 2026-09-06 | owner + agents | occasionally |
| Other plans | `COMPREHENSIVE_MASTER_PLAN_FOR_RABS_ASUPERSYNC_NATIVE.md` (404 KB, one commit `2bb857302` 2026-08-06, mirrored from another repo); `COMPREHENSIVE_DEPENDENCY_REPLACEMENT_PLAN.md` (51 KB, `a86bfb3a6` 2026-07-23 → `978d7a045` 2026-09-06); `docs/plans/*` (12 files) | Program plans | — | Jul–Aug | Sep | agents ("SapphireHill", external "Sol Max" review cited) | no |
| ADRs | `docs/adr/dep_plan_adr_001…012*.md` + `artifacts/dependency_api_adr_registry_v1.json` | Dependency keep/replace decisions only | 13 files | 2026-07-24 | Jul–Sep | agent SapphireHill | no |
| Owner decisions in instructions | `AGENTS.md` "Validation Path (owner decision, 2026-09-22)" lines 575-613; "Backwards Compatibility" lines 367-455 | Settled rules | ~120 lines | `160db289f` 2026-09-22; `bc95f4e70` 2026-08-11 | `a4703693f` 2026-09-24 | agents recording owner words | yes |
| Audit index | `audit_index.jsonl` + `scripts/audit_index_append.py` | Which files were audited, by whom, verdict, to avoid duplicate audits | 5,305 rows, 1.5 MB | `04b9d2af2` 2026-03-15 | `c53d7a888` 2026-10-17 | agents (200 agent names) | no new rows since Oct 17 |
| Audit sidecar | `audit_pending_67t6xn.jsonl` | Staged rows when index was locked | 6.5 KB | `4f211066d` 2026-05-21 | `319471ed7` 2026-05-22 | agents | abandoned |
| DoD checklist | `ATP_DOD_CHECKLIST.md` + `scripts/validate_dod.sh` + `tests/atp/dod_validation.rs` | Fill-in evidence form per ATP bead | 208 lines | `612922dce` 2026-05-20 | same day | agent | never edited again; 1 bead references it |
| Hardening reports | `e2e_hardening_7…15_analysis.md`, `e2e_hardening_summary.md` | One-day series of "analysis + 3 example fixes" | 10 files | all 2026-05-24 | `897d7285a` 2026-09-28 (status banner added) | Claude Sonnet 4 | dead; banner marks them non-evidence |
| One-off reports at root | `SYNC_CONFORMANCE_REPORT.md` (2026-05-21, "BLOCKED by compilation issues"), `TRANSPORT_ROUTER_SECURITY_AUDIT.md` (2026-05-26), `provider_audit_log.md` (2026-05-29), `CHANGELOG_RESEARCH.md` (Jul–Aug), `UPGRADE_LOG.md` (Jan–Jul) | Session outputs | 3–19 KB each | May–Jul | single commit each mostly | agents | no |
| Scratch left at root | `patch.py`, `exact_func.txt`, `runtime_bugs_pass1.jsonl`, `test_starts_with` (4.3 MB binary), `test_then_some` (4.3 MB binary) | Leftovers of one session | — | `601c627ef` 2026-05-23 | same | agent | never removed |
| Loop progress | `.skill-loop-progress.md` | 10-pass optimization campaign log (missions, per-pass evidence, rejections) | 51 KB | `c70e89d0a` 2026-07-12 | `3e278859f` 2026-07-13 | agents | finished, left in place |
| Session handoff | `.ntm/summaries/asupersync-20260526-213424.json` | ntm "handoff" summary | 73 KB | 2026-05-27 | same | ntm tool | one file only; content is scraped terminal noise |
| Swarm state | `.claude/gemini_swarm_state/state.json` | Gemini 5-pane swarm round state ("retired_quota") | 22 KB | 2026-04-23 | 2026-04-24 | orchestrator | dead |
| Skill (two copies) | `skills/asupersync-mega-skill/` and `.claude/skills/asupersync-mega-skill/` (SKILL.md + 31 references + scripts) | Teach agents (and users) the runtime | ~40 files each | `cc7f11f4d` 2026-03-07 | `c3acaa2f0` 2026-09-09 vs `19d0ae479` 2026-08-30 | synced from a private skills repo | copies have diverged |
| Testing routers | `TESTING.md` (80 KB, 42 commits), `TESTING_FOR_AGENTS.md` (19 KB, `f4d47d21e` 2026-06-10) | Full contract and compact decision tree | — | Jan / Jun | Sep | agents | partly |
| Proof dashboards | `artifacts/proof_status_snapshot_v1.json`, `artifacts/proof_lane_manifest_v1.json` + contract tests | Claim → lane → freshness (30-day max age) | — | Aug | `897d7285a` 2026-09-28 | agents | stale (latest evidence_date 2026-08-23) |
| Governance artifacts | `artifacts/` (509 files: signoffs, ledgers, contracts), `docs/*signoff*`, swarm-wave runbooks (`docs/second…fifth_wave_*`, Jun 6-13) | Machine-checked process records | 509 files | Feb–Sep | none added after Sep 4 | agents | frozen |
| Contract tests | `tests/*_contract.rs` | Tests that pin artefacts, docs, manifests | 401 files | Mar 2026 on | — | agents | frozen near 396-401 since Sep 1 |
| Main watchdog | `scripts/main_watchdog.py` + `tests/main_watchdog_contract.rs` | Check each `main` commit through remote builds, bisect reds, file P0 beads | 163 KB | 2026-09-24 | `ae4b2dfe7` 2026-11-28 | agents | last bead filing 2026-10-17 |
| Pre-push hook | `.githooks/pre-push` | RCH `cargo check` of the pushed commit; opt-in per clone | 5.4 KB | 2026-09-21 | 2026-09-24 | agents | yes, but bypassed by the API lane |
| CI | `.github/workflows/*.yml` (13 files; `ci.yml` 147 KB) + 13 `.github/*_policy.json` | Former gates | — | Jan | `e13811792` 2026-09-24 | agents | Actions disabled since 2026-09-07 (latest run per API) |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Checklist + "Proof + Conformance Impact Declaration" | 5.4 KB | 2026-02-02 | 2026-06-02 | agents | unused: PRs are forbidden (AGENTS RULE 2) |
| Changelog | `CHANGELOG.md` | Release notes and version timeline | 354 KB, 170 commits | `14316de71` 2026-01-29 | 2026-12-08 | agents | yes |
| GitHub issues | 73 issues, default labels only | External reports and owner P0 release gates | — | — | 2026-11-29 | owner account, users | yes, for release gating |
| Refactor ledgers | `refactor/artifacts/*/ledger.md` (240 md) | Per-pass isomorphism proofs of a refactor skill | — | 2026-04-24..27 | — | agents | dead |

## How work flows
- Sizing and handing out: plans are turned into beads in batches ("Phase 3a" of a reality check: "16 beads created under `bi2462` using the frozen generation instructions and only `br`", `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md@6a434c402` lines 337-356). Bead IDs nest up to 5 levels (8,511 top-level, 3,046 depth 2, 1,739 depth 3, 212 depth 4, 38 depth 5; `jq '.id'`). The September 1 plan gives each item WHY/WHAT/HOW/ACCEPTANCE/DEPENDS/SIZE/RISK (lines 1705-1720). Agents pick work with `br ready`, reserve files through MCP Agent Mail, announce in a thread named after the bead, commit to `main` citing `br-<id>`, close the bead and `br sync --flush-only` (`AGENTS.md` lines 1081-1131, 1375-1434). Parallel sessions run in tmux panes driven by ntm; panes are named (`.claude/gemini_swarm_state/state.json`: five Gemini panes "retired_quota"; AGENTS lines 1479-1493: "potentially dozen of other agents ... multiple times PER MINUTE").
- Isolation: none in git. RULE 2 forbids branches, worktrees, PRs and scratch clones; "Use bead IDs + reservations as your 'branch'" (`AGENTS.md` lines 81-134), written after "cleaning up 21 local branches, 56 remote branches, and 53 worktrees" (`572406e18` 2026-04-20).
- Review: no pull-request review. Gates are (a) RCH remote `cargo` runs whose output is a "receipt" cited in the commit body, (b) contract tests and proof lanes, (c) periodic "reality check" sessions in which a root agent plus read-only auditor agents re-run lanes on a pinned commit and re-grade every goal, (d) since 2026-09-24 a post-landing watchdog, (e) since November, owner-account GitHub issues that act as release gates (#89, #90).
- Merge: direct push to `main`, mirrored to `master` (`AGENTS.md` lines 64-79). 433 merge commits are local `main` merging `origin/main` (257 in October alone).

Unit walked 1 — a bug bead that was "done" twice (April → December):
1. Intent/issue: bead `asupersync-hzgugy` "[bug-hunt] messaging/redis: no cluster-mode redirect handling for -MOVED / -ASK", filed 2026-04-26 by `ubuntu`, assigned SapphireHill (`.beads/issues.jsonl@6a434c402`).
2. Work: `cfa3aeea6` 2026-04-25 "feat(messaging/redis): cluster-mode -MOVED/-ASK redirect handling [br-hzgugy]"; `ff8c37ea2` 2026-05-02 audit test.
3. Close: bead closed with close_reason "done".
4. Follow-up 7 months later under the same closed bead: `644fc8cef` 2026-12-08 "feat(redis): add bounded slot-aware cluster routing (br-asupersync-hzgugy)", body: "Complete the reusable node-pool and proactive slot-routing workflow described by asupersync-hzgugy beyond its already-landed basic redirects" and "Validation Path 3 ... Rust code and tests were not compiled or executed; cargo, rustc, rustfmt and RCH are unavailable ... Main-watchdog RCH receipt is required within 2 hours". The bead was not reopened (still `closed` at HEAD). Same pattern: `nhk8ur` (closed 2026-04-26) cited by four Dec 8 commits; `8ruemj` (closed 2026-05-04) cited by `5aa1d2fe3`.

Unit walked 2 — the land-then-heal decision and its release-gate consequence:
1. Reality check 2026-09-22 finds "Source-only landing became normal. 161 of 474 non-merge commits since 09-15 state that their code/tests were not compiled ... 62%" of added `src/` lines (bridge plan S2, lines 510-517).
2. Owner decision recorded the same night: API/web-lane commits "must not change Rust sources" (`160db289f` 2026-09-22, bead `bi2462.85`).
3. Next day the API lane landed five more uncompiled Rust commits "at the user's explicit request", 18 minutes to 25 hours after the rule (bead `asupersync-bi2462.162` description; plan S8 lines 85-96: "The owner's instruction and the owner's rule now conflict").
4. Decision reversed 2026-09-24: "The owner chose 'land-then-heal for all'" (`a4703693f`); watchdog posts receipts within 2 h, P0 bead on red or after 6 h (`AGENTS.md` lines 593-607).
5. Watchdog files P0 beads `bi2462.147.1`–`.211`; last filed 2026-10-17 ("[main-watchdog] RED node-browser-suites at bf93f2f8b"); 64 still open (`jq` on tracker).
6. Uncompiled commits then dominate: 116 of 1,634 (Sep), 337 of 2,117 (Oct), 515 of 686 (Nov), 156 of 179 (Dec) non-merge commits carry "not compiled"/"Validation Path 3" wording (`git log --no-merges -i -E --grep='not compiled|were not compiled|Validation Path 3|not been compiled'` per author-date month).
7. Release qualification by the owner account: issue #89 (2026-11-23) "uncompiled land-then-heal commits since v0.7.0 leave main (cb25b19e1) with 10 compile/clippy/fmt errors and 7 deterministic test failures/deadlocks" https://github.com/Dicklesworthstone/asupersync/issues/89; repair commits `4233cad89`..`7f5404926` (2026-11-23, "GH-89"); follow-up #90 still open: main "remains unbuildable" https://github.com/Dicklesworthstone/asupersync/issues/90; #91 another build break fixed by `ae4b2dfe7` https://github.com/Dicklesworthstone/asupersync/issues/91.

## Findings by problem

### P1 Cannot tell what is done
- What they do: (1) the Beads tracker is declared "Single source of truth ... for task status" (`AGENTS.md` line 1089); (2) periodic reality checks produce a goal-by-goal status table with fixed vocabulary — `WORKING_SCOPED`, `PARTIAL`, `UNPROVEN`, `STUB`, `NO_BEAD`, `REGRESSED`, `BROKEN` — each with an owning bead (`ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1284-1323, 156-175); (3) "Fresh execution evidence" tables of named lanes with pass counts at a pinned SHA (lines 49-68); (4) README roadmap table with Complete/Partial per phase (`README.md` lines 3440-3452); (5) a proof-status JSON with a 30-day freshness rule (`artifacts/proof_status_snapshot_v1.json` `.freshness_policy`: "maximum_age_days": 30, "over_age_behavior": "fail-contract-until-rerun-or-demoted").
- Evidence that it is needed: the tracker and the code decoupled. Plan S3: "259 of 404 non-tracker commits since 09-15 cite no bead ... In-progress beads untouched for >30 days: 110 of 171. 408 of 635 unfinished beads are P0/P1, so priority no longer ranks" (lines 518-524). At HEAD: 960 open/in_progress/blocked beads, 580 of them P0/P1; 495 open or in-progress beads not updated since before 2026-09-09; 206 `in_progress` (`jq` on `.beads/issues.jsonl@6a434c402`). Goal 33 of the crosswalk: "The tracker reflects the work | BROKEN" (line 173).
- Definition of done hardened over time: bead close reasons that are just "done", "completed" or empty fell from 1,671 of 3,363 closures in Feb to 6 in Jun, 1 in Aug and 0 in Sep, then rose to 54 of 291 in Oct (`jq` grouping by `closed_at` month). The Sep 1 plan requires "Closure comes from an independent verifier citing green evidence bound to an exact revision" (lines 1736-1737). The plan's "Done" = "landed code plus a terminal RCH receipt with positive selected/passed counts and zero ignored/filtered for the named tests, bound to a commit SHA" (lines 196-198).
- Cost: tracker bookkeeping is the largest single commit scope: 4,146 non-merge commits touch only `.beads/` (45% of non-merge commits in Jul, 21% in Sep); `chore(beads)` is the top conventional-commit scope since June (1,875). Each reality check is a multi-session event (one used eleven read-only auditors, line 1717).
- Where it breaks: the status surfaces stopped being refreshed. Bridge plan last changed 2026-09-28; proof snapshot evidence dates are 2026-08-12/23 (stale by its own 30-day rule); tracker creation fell to 16 beads in Nov and 1 in Dec while 865 non-merge commits landed. In Nov–Dec "where things stand" lives in GitHub issues #89/#90 written at release time. Problem visible: yes, measured by the project itself (S3, S10).

### P2 A fix keeps coming back
- What they do: an "Escaped-defect protocol" (`AGENTS.md` lines 416-455): reproduce via the same public API on the same execution class, prove the formerly failing state was reached, keep an "old-code-red and repaired-code-green receipt", add a census that fails on an unclassified sibling, put the focused lane first, and "Document why the previous suite missed the defect". Removing a reproducer needs the owner's written approval. Release-blocking native cancellation lane pinned by `tests/proof_lane_manifest_contract.rs` (lines 632-650). Origin: `6b24c8f30` 2026-08-12 "fix(runtime): preserve acknowledged cancellation results ... so this public composition cannot silently regress again".
- Evidence of recurrence: "restore clippy --all-targets -D warnings on main" three times in three days (`ac1810500` 10-14, `47d03117a` 10-15, `4da99386b` 10-16); ten "main red since <sha>" heal commits in Oct (e.g. `d62d55fc5`, `f0943a787`); the ambient-authority inventory snapshot "re-blessed" 19 times (`git log` subjects matching `ambient` + `bless|inventory`), and it drifted again in #89 §2.8; formatting drift fixed in `9d57ba85c` 2026-11-21 (#76: "5,254 hunks in 317 files") and back in #89 ("Fails across ~96 files") within days. Fix hot spots: `src/runtime/scheduler/three_lane.rs` touched by 163 `fix` commits, `src/runtime/state.rs` 149, `src/cx/cx.rs` 119 (`git log --name-only --grep='^fix'`). Closed beads re-used for new work (hzgugy, nhk8ur, 8ruemj above).
- Cost: heal commits, P0 beads and two P0 GitHub issues; the plan records a fix "written twice" (S9: "the R22a gRPC predicate, fixed twice", lines 97-106).
- Where it breaks: the protocol depends on a compile path; the API lane has none, so regressions land first and are found at release (#89, #90).

### P3 Deferred things vanish
- What they do: "Landing the Plane": "File issues for remaining work" before ending a session (`AGENTS.md` lines 1436-1448); the crosswalk marks uncovered goals `NO_BEAD` and then creates beads for them (lines 1288-1291); "Created task index" sections list beads per refresh (lines 403-427, 983-1071).
- Evidence: deferred items are recorded but not worked down. Reality-check label counts at HEAD: `reality-check-20260904` 76 beads → 6 closed, 58 open, 11 in progress, 1 blocked; `reality-check-20260922` 89 → 55 closed, 30 open; `reality-check-20260923` 18 → 11 closed (`jq` on labels). S10: "The six decisions recorded under the owner's delegation on 09-23 ... produced zero implementation commits" (line 108). Follow-ups bypass the tracker: Dec commits extend closed beads instead of reopening them.
- Where it breaks: when the operator stops refreshing the tracker (Nov), deferred work exists only in commit bodies and open GitHub issues. Problem visible: yes.

### P4 The instructions keep growing
- What they do: one root `AGENTS.md`, a thin `CLAUDE.md` pointer, a "compressed testing router" (`TESTING_FOR_AGENTS.md`, 2026-06-10) and an API map (`artifacts/api_surface_map_v1.json`) so AGENTS can point instead of explain; a skill pack under `skills/`. RULE 0.5 tries to move shared rules to a suite-level `/data/projects/AGENTS.md` "so they cannot drift out of sync".
- Evidence: AGENTS.md grew 578 → 643 (Jan 21) → 859 (Feb 14 overhaul `243bfcc16`) → 988 (Apr 20, RULE 2) → 1,077 (May 29) → 1,206 (Jun 21) → 1,373 (Aug 12, compatibility + escaped-defect protocol) → 1,474 (Sep 22, Validation Path) → 1,501 lines (Nov 8); never shrank across 69 revisions (table below). Growth is incident-driven: each new section cites the incident (branch chaos, downstream regressions, red main, never-compiled code). The suite file RULE 0.5 relies on "does not currently exist" (status note added 2026-09-22, lines 31-44), and `audit_index.jsonl` was created to replace "the phantom audit_history.md reference" (`04b9d2af2`).
- Cost: 91 KB per session context; internal contradictions (P8). Problem visible: yes.

### P5 Cannot tell which part a change belongs to
- What they do: AGENTS lists workspace structure, invariants and a lock order (`AGENTS.md` lines 905-923, 924-983; the lock order matches `src/runtime/sharded_state.rs` line 13 — checked); conventional-commit scopes (18,000 of 26,057 subjects match `type(scope):`); subject labels on beads (testing 938, audit 582, raptorq 355, runtime 281 …); skill reference `SOURCE-MAP.md`; the watchdog bisects a red to its commit (`AGENTS.md` lines 585-592).
- Evidence of the problem: "The root cause for one of the September 22 reds (`bi2462.145`) turned out to be a formatting commit, not the decoder ... That class of cause is invisible to a tracker that only records symptoms" (plan lines 115-117); #89 attributes each break to a commit SHA, showing the attribution was done manually at release time.

### P6 Decisions do not persist
- What they do: owner decisions are written into AGENTS.md with date and bead (`Validation Path (owner decision, 2026-09-22)`, `bi2462.85`, `.162`) and into beads whose titles start "OWNER:"; dependency decisions as ADRs with `Supersedes:` lines (`docs/adr/dep_plan_adr_010_sqlite_frankensqlite.md` header); plans say which earlier section they supersede ("Bridge order (supersedes September 22 where they conflict)", line 177; "Sections 0–15 below preserve the September 1 baseline for comparison, **not executable marching orders**", lines 1220-1225); AGENTS: "The user explicitly overrides any older repository text, plan, bead, or design document that claims Asupersync has no users" (lines 412-414).
- Evidence of reopening: the API-lane rule was set 2026-09-22 and reversed 2026-09-24 (`160db289f` → `a4703693f`); backwards compatibility flipped from "We do not care about backwards compatibility—we're in early development with no users" (`AGENTS.md@bc95f4e70^` line 325) to a hard v0.4.3 gate (`bc95f4e70` 2026-08-11), after downstream breaks (issues #30, #47, #49). Decisions without execution: S10 above. 207 beads mention "owner decision".
- Where it breaks: decisions persist in text but the owner's ad-hoc instructions override them (S8); old plan text keeps being re-read, hence repeated "supersedes" disclaimers.

### P7 The product drifts from the intent
- What they do: the design bible is the measuring stick; the crosswalk rows cite the bible section each goal comes from ("2. Root closure drains children/finalizers/obligations (v4 §§6–9)", line 1295). External critiques are turned into claim calibration: issue #54 ("a good research kernel buried under a slop landslide") led to `04d5aed28` 2026-07-18 "docs: calibrate proof and cancellation claims (#54)"; the owner's reply lists the downgrades https://github.com/Dicklesworthstone/asupersync/issues/54.
- Evidence of drift: S4 "Proof artifacts that cannot fail" — "231 of 317 top-level `src/*.rs` files (~257k lines, 225 named `real_*_e2e_tests.rs`) are declared as a module nowhere and never compile; root hardening reports mark many of them passing" (lines 525-536). Verified at HEAD: 231 `src/real_*e2e*.rs` files, of which `src/lib.rs` declares 6, all feature-gated (`git show HEAD:src/lib.rs | grep 'mod real_'`). S6: headline guarantees have default-path holes (lines 541-548). Workstream "J: governance diet" measured that "306 of 396 `*_contract.rs` files never import the crate ... 44.5% of test LOC is meta; zero commits show a contract failure leading to a runtime fix" (lines 2144-2148).
- Where it breaks: see "Intent and status" below.

### P8 Documents drift from the code
- What they do: README claim-freshness helper and golden (`tests/readme_claim_freshness_contract.rs`, `scripts/readme_claim_freshness.py`, `99442d938` 2026-05-08); "reality-check docs support contract" (`b1adcb30c` 2026-05-04); `provider_audit_log.md` records live re-measurement of volatile README facts and says counts "should be regenerated, not embedded as prose"; reality checks list doc contradictions (S5).
- Checks done for this study at `6a434c402`:
  - `AGENTS.md` line 585 "GitHub Actions stays disabled" vs line 647 "GitHub CI runs the same target directly on its native Linux runner" — contradictory within the file. The Actions API shows the latest run on 2026-09-07.
  - `AGENTS.md` lines 143-147 say the stable lane "disables default features and enables only `proc-macros`"; `README.md` lines 998-1010 say default features build on stable through a build-script probe, and `src/lib.rs` lines 53-58 gate `try_trait_v2` on `asupersync_try_trait` — README matches code, AGENTS is stale.
  - `.beads/README.md` still documents the Go `bd` CLI ("bd create", "Auto-syncs with your commits"), while AGENTS mandates `br`, which "NEVER runs git commands".
  - `UPGRADE_LOG.md` (2026-06-17) says "Cargo.lock is gitignored"; `Cargo.lock` is tracked since `b75281a69` 2026-06-19 (force-added despite `.gitignore` line 6).
  - The two skill copies disagree on whether `Runtime::block_on` installs the local-task lane (`diff skills/... .claude/skills/.../SKILL.md`, lines 97-103).
  - README has duplicate H2 sections ("'Alien Artifact' Quality Algorithms" at lines 392 and 2725; "Minimum Supported Rust Version" at 998 and 2954) with different wording.
  - Plausible match: AGENTS lock order equals `src/runtime/sharded_state.rs` line 13.
- History: April 24 reality check said "I did not find evidence that Phases 0-5 are materially overstated" (`docs/reality-check-2026-04-24.md`); three days later `39b40738f` downgraded Phase 5 to Partial; README still lists Phase 2 and 5 Partial at HEAD.
- Cost: many "docs: reconcile ..." commits; README grew from 192 KB (Sep 1) to 284 KB though the governance diet target was "README under 120 KB" (plan J.3 line 2159).

### P9 Work is badly sized or handed out
- What they do: Agent Mail file reservations with bead-named reasons; `br ready` dependency graph; `bv` graph triage (PageRank, critical path; `AGENTS.md` lines 1133-1220); `audit_index.jsonl` to stop duplicate audits; a "stale in-progress bead reaper" (`docs/stale_in_progress_bead_reaper.md`, `scripts/stale_in_progress_bead_reaper.py`, 2026-06-06).
- Evidence: duplicate audit work before the index — 504 beads titled "[AUDIT] Deep correctness audit: <file>" created on 2026-02-15/16 covered only 243 distinct paths; 130 files were audited more than once, `src/runtime/scheduler/priority.rs` 11 times plus 8 more under a path variant (`jq` over titles). After the index: 5,305 rows by 200 agent names over 1,462 files, 2,444 bugs recorded; but only 1,035 of 3,193 current `src/*.rs` files appear in it and 81 audited paths no longer exist. The index protocol itself caused contention ("agents were treating audit_index.jsonl as a shared read-modify-write file", `df1caf3d5`). Stranded work: S9 "R16 committed on a local `main` that has not reached origin for 32 hours" (lines 22-23). Reaper did not hold: 206 beads still `in_progress` at HEAD, most last touched Jun–Oct.
- Cost: tracker merge accidents (814 tombstones in March, `delete_reason` "merge deletion"); "restore tueeow as closed ... (my 187a5f680 overwrote the close from a stale seed)" (`b56d31daa`).

### P10 Cannot trust the output
- What they do: a vocabulary of evidence ("receipt", "proof lane", "old-red/new-green", "no-claim line", "planted negative"); remote-only builds ("RCH_REQUIRE_REMOTE=1"); suite-level "Named Reward-Hacking Patterns (ALL FORBIDDEN)": "gate self-weakening ... golden regeneration reflex, commit-stream pumping, tautological tests ... close-pump abuse ... spec-editing as progress, conformance metastasis" (`AGENTS.md` lines 16-24); "Source-shape, grep, artifact, model, and structural audit tests are useful supplemental guardrails, but they are **never behavioral proof**" (lines 669-671); "Commit rate is not a KPI" (plan line 1739). The human reads reality-check verdicts and release-gate issues rather than diffs (see section below).
- Evidence that output was untrustworthy: hardening reports with ✅ on never-compiled files (banner on `e2e_hardening_summary.md` and each `e2e_hardening_*_analysis.md`, 2026-09-23); `SYNC_CONFORMANCE_REPORT.md` "Status: BLOCKED by compilation issues"; `run_raptorq_e2e.sh` "records PASS for a scenario that selected zero tests"; "a libraptorq 'differential' compares a fixture with itself"; "five of eight WebSocket RFC 6455 conformance submodules return `Ok(())`" (plan S4, lines 525-536); `patch.py` at root is a regex rewrite of `src/sync/rwlock.rs`, contrary to "No Script-Based Changes" (`AGENTS.md` line 346). The ntm handoff summary records "accomplishments" as fragments of terminal UI text ("✶ Contemplating…", "Tip: Use /btw ...") (`.ntm/summaries/asupersync-20260526-213424.json`).
- Where it breaks: every gate assumes compile capacity; "the cost of validation on the fleet that exists" is the binding constraint (S7: 1,507 integration-test binaries; "A cold `cargo test --workspace` was killed at 3,600 s still compiling"; issue #72 open https://github.com/Dicklesworthstone/asupersync/issues/72).

### P11 Overwhelm over time
- What they do: delegate judgment to periodic root-agent reality checks with explicit "Phase 1 answers": what works, what does not, what blocks progress (lines 117-139); the owner delegates decisions ("you decide on the best, optimal course of action for all this stuff", quoted in `160db289f`); a daily watchdog `summary`.
- Evidence of overwhelm: the Sep 23 verdict "the code moved a little and mostly in the right direction, but the plan did not execute" (line 5); "Of the 80 beads created on September 22, four closed (all governance)" (lines 23-24); two auditor agents "stopped at the API session limit before writing reports" (line 38); RC3 exit metrics "446 P0/P1 unfinished (target ≤ 60)" (line 110). After October the swarm identity with compile access ("Jeffrey Emanuel", 1,679 commits in Oct) almost disappears (7 commits since Nov 1), tracker updates stop, the reality-check cadence stops, and work continues through an uncompiled API lane until a release gate fails (#89, #90).
- Problem visible: yes, in the project's own words (S7–S10).

### P12 Document sprawl
- What they do: "No File Proliferation ... The bar for creating new files is **incredibly high**" (`AGENTS.md` lines 354-365); Sep 1 plan: "No new process artifacts (contracts, ledgers, signoff packets, dashboards) unless the item names the feature they gate, their consumer, the observed defect class, and their deletion condition. Workstream J is a deletion workstream" (lines 1729-1733); a May cleanup moved fuzz-validation docs from root into `docs/fuzz/` (`800c8a2a9`) and deleted raw swarm outputs (`a5f3d5692`).
- Evidence: markdown files in the tree 15 (Feb 1) → 369 (Apr 1) → 790 (Jun 1) → 1,014 (Aug 1) → 1,128 (Oct 1) → 1,165 (Dec 9); `artifacts/` 0 → 54 → 174 → 346 → 508 → 509; root entries 28 → 94; root `.md` 7 → 28 (`git ls-tree` at the last commit before each date). Growth stops after the Sep 1 freeze: no artifact JSON added after Sep 4; contract tests 396 → 401. But nothing was deleted: 225 orphan `real_*` files, the root scratch files from `601c627ef`, the one-day hardening series, and two diverged skill copies remain. `.gitignore` is 591 lines, many of them for root-level scratch outputs (`/rwlock_issues.txt`, `/clippy_*.txt`, `/.massive-swarm-signoff-smoke-artifacts/`, ...). Inferred: RULE 1 ("YOU ARE NEVER ALLOWED TO DELETE A FILE WITHOUT EXPRESS PERMISSION", line 46) makes cleanup an owner-approval event (orphan deletion `5e9322871` 2026-10-14 cites "owner approved 2026-10-13"), so litter accumulates.

### Other: Destructive tooling and repository-wide accidents
- `d2488d5` "bd sync" deleted all source files; restored by `33a3084e6` 2026-01-17 ("Restore source files after bd sync accident"); the project moved from Go `bd` (auto git sync) to `br` ("non-invasive—it NEVER runs git commands", `28acb3473` 2026-01-18).
- `9d43a4fe0` 2026-10-15, a "fix(atp)" commit from the API lane, deleted 19,632 files (5.26 M lines) by building a commit on an incomplete tree; restored five minutes later by `5027624c0` ("accidentally built against an incomplete tree and made unrelated repository files appear deleted").
- These explain the heavy no-deletion, no-branch and no-stash wording in AGENTS.

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis
Found, in its fullest form among the artefacts read, and it was then abandoned.
- What: `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` is the output of a repeated "reality check" procedure (Phase 1 audit with read-only auditors on a pinned SHA → Phase 2 plan written in place → Phase 3a beads → Phase 4 "ambition passes" → Phase 5 refinement passes until convergence; execution record lines 337-356). Its core is a "Vision checklist and gap coverage" table: 30 numbered goals, each with a "measuring stick" citing the design bible or README section, a status from a fixed vocabulary, the concrete remaining gap, and the owning bead or "NEW R<n>" package (lines 1284-1323). Later refreshes add "Vision crosswalk: changes since <date>" (only changed rows, lines 156-175 and 582-622), fresh lane evidence tables, and systemic findings S1–S10 that explain clusters of gaps. The rule "No package may close by deleting a promise or changing a test into a source-string check" protects the checklist from being gamed (lines 1328-1329).
- Precursor: `docs/reality-check-2026-04-24.md` did the same for the README roadmap with a "Roadmap Crosswalk" (phase → claim → implementation evidence → executable evidence → assessment), but accepted file existence as evidence and judged Phases 0–5 "Supported"; Phase 5 was downgraded three days later (`39b40738f`). The September version demands fresh execution at a pinned SHA, which is why it found far more gaps (e.g. goal 18 "ATP SDK and CLI ... STUB / NO_BEAD"; goal 31 "A validation path runs for every landed change | BROKEN"; goal 33 "The tracker reflects the work | BROKEN").
- How well it worked: it was the only artefact that told the owner the truth about the project (orphan test files, self-comparing differential tests, never-compiled commits, stranded work, a frozen tracker), and it produced concrete governance changes: the Validation Path decisions (`160db289f`), the watchdog (`bi2462.147`), the orphan ratchet, status banners on the hardening reports, the artifact freeze. It did not get its plan executed: S10 "Decisions without execution", 58 of 76 Sep 4 beads still open at HEAD.
- What happened over time: refreshes on Sep 1, 4, 15, 22, 23; one bead labelled `reality-check-20261002`; no refresh since (file unchanged since `897d7285a` 2026-09-28). The plan's own metrics (goal 31, 33) predicted the November failure mode; the November "status" artefacts are release-gate GitHub issues instead.
- Lesson for the hypothesis (Inferred): the checklist works as a diagnostic when it is re-run against fresh execution; it fails as a steering tool when (a) there is not enough validation capacity to turn its rows green, and (b) its refresh depends on an expensive multi-agent session that stops when the operator's attention moves.

## Instruction files in detail
AGENTS.md size over time (`for c in $(git log --format=%h -- AGENTS.md); do git show $c:AGENTS.md | wc -l; done`):

| Date | Commit | Lines | Bytes | Change |
|---|---|---|---|---|
| 2026-01-16 | `b332c4ff0` | 578 | 20,941 | initial |
| 2026-01-18 | `28acb3473` | 631 | 23,240 | bd → br |
| 2026-02-14 | `243bfcc16` | 859 | 36,671 | "comprehensive AGENTS.md overhaul" (no-tokio, deps, nightly) |
| 2026-03-15 | `04b9d2af2` | 901 | 37,985 | audit index |
| 2026-04-20 | `572406e18` | 988 | 44,692 | RULE 2 no branches/worktrees |
| 2026-05-22 | `df1caf3d5` | 1,072 | 51,966 | lock-light audit appender |
| 2026-06-19 | `6e530b482` | 1,205 | 65,935 | ATP-vs-rsync benchmarking guide; June proof-lane, unsafe-ledger, error-code sections |
| 2026-08-11/12 | `bc95f4e70`, `6b24c8f30` | 1,263 → 1,373 | 72,655 → 79,715 | compatibility gate, escaped-defect protocol, native cancellation contract |
| 2026-09-21/22 | `0cf82408e`, `53bb641e2`, `160db289f` | 1,417 → 1,474 | 84,705 → 88,484 | pre-push gate, suite rules, Validation Path |
| 2026-09-24 | `a4703693f` | 1,492 | 89,981 | land-then-heal |
| 2026-11-08 | `e30c91fd7` | 1,501 | 91,244 | process feature gate |

- Structure (headings at HEAD): RULE 0 owner override; RULE 0.5 pointer to a suite file; RULE 1 no deletion; destructive git ban; main/master; RULE 2 no branches; toolchain, no-tokio, dependencies, features; editing discipline; backwards compatibility + escaped-defect protocol; output style; error-code registry; compiler checks + pre-push gate; Validation Path; testing; ATP benchmarking; audit index; project description, invariants, lock order, workspace tree, key docs, core types, design decisions; then generic tool blocks shared across the owner's repositories (Agent Mail, Beads, bv, UBS, RCH, ast-grep, warp_grep, a second "Beads Workflow Integration" block ending with `<!-- end-bv-agent-instructions -->`, Landing the Plane, cass, a "Note for Codex/GPT-5.2", built-in TODO note, User-Agent rule).
- Layering: `CLAUDE.md` delegates entirely ("All coding guidelines ... are documented in AGENTS.md"); RULE 0.5 intended a suite-wide layer that does not exist on disk; skills are a separate layer for users and agents; `TESTING_FOR_AGENTS.md` routes test choice. No per-directory instruction files.
- Kept small? No. Nothing has been moved out of AGENTS.md since it was created; it only accretes. Two Beads sections duplicate each other (lines 1081-1131 and 1375-1434). Contradictions inside the file: Actions disabled (585) vs "GitHub CI runs" (647); "`git stash`" allowed (117) vs "you NEVER, under ANY CIRCUMSTANCE, stash, revert, overwrite, or otherwise disturb ... the work of other agents" (line 1493). An external PR tried to replace the stale br/bv blurb with a `bd` v2 block (PR #3, closed unmerged).
- Tone: several rules are written as reprimands to the model ("You have a horrible track record of deleting critically important files", line 48; "NEVER EVER DO THAT AGAIN", line 1493).

## What the human reads and what is trusted
- Reads: the README (owner-facing claims), reality-check verdicts and "Phase 1 answers" (what works / what doesn't / what blocks), owner-decision beads titled "OWNER: ..." (e.g. `bi2462.162`), and release-gate summaries in GitHub issues (#89, #90 list each failing lane with the commit that broke it). Issue comments by the owner account summarise fixes with commit SHAs and lane counts (#54, #61, #91).
- Trusted: RCH receipts (remote build/test output bound to a SHA); the native cancellation contract (52/52 in #89); a watchdog receipt within 2 h for uncompiled commits. Explicitly not trusted: local cargo fallback, LabRuntime-only tests for native behaviour, structural/grep/artifact tests as behavioural proof, broad test totals (`AGENTS.md` lines 632-672).
- Not read: diffs. No PR review exists; the human is not shown individual commits. The owner's own README: "I'll have Claude or Codex review submissions via gh and independently decide" (line 3732).
- Gap: by Nov–Dec the trusted gate (watchdog receipt) was not being produced (no filings after Oct 17), while 515 + 156 commits declared themselves uncompiled; the release gate caught it.

## How practices changed over time
- 2026-01-16: design bible + formal semantics + AGENTS.md in the first commit; Go `bd` tracker with auto-sync commits ("bd sync: ..." 26 commits in Jan).
- 2026-01-17/18: `bd sync` deletes the source tree; switch to `br` (`33a3084e6`, `28acb3473`).
- 2026-02-15/16: mass audit swarm, 504 audit beads (duplicates).
- 2026-03-06: claim/evidence graph contract test (`27459457f`). 2026-03-07: skill pack (`cc7f11f4d`).
- 2026-03-15: `audit_index.jsonl` (`04b9d2af2`).
- 2026-04-20: RULE 2 no branches/worktrees after 21 + 56 branches and 53 worktrees (`572406e18`).
- 2026-04-23/24: Gemini 5-pane swarm, panes retired on quota (`.claude/gemini_swarm_state/state.json`); 2026-04-24 first reality check (`0f192ae63`).
- 2026-05: Sonnet-4-heavy swarm (trailers: 990 in May); root reports (sync conformance, hardening 7–15, DoD checklist, transport audit); swarm control plane in `src/agent_swarm/` (2026-05-25); proof-lane manifest (`b9c110adc`), README freshness golden (`99442d938`).
- 2026-06-06..13: "second" to "fifth wave" swarm governance runbooks, stale-bead reaper.
- 2026-07-12: tracker integrity recovery (`07cd7cecc`); skill-loop progress file.
- 2026-07-18: claims calibrated after external critique (#54).
- 2026-08-11/12: backwards-compatibility gate and escaped-defect protocol.
- 2026-09-01: first full reality check + bridge plan; artifact/contract freeze ("Workstream J").
- 2026-09-07: last GitHub Actions run; Actions treated as disabled.
- 2026-09-21..24: pre-push hook; Validation Path; rule reversed to land-then-heal; watchdog.
- 2026-10-15: 19,632-file accidental deletion and restore.
- 2026-10-17: last watchdog P0 filing and last audit-index row.
- 2026-11: tracker updates nearly stop (7 tracker-only commits); release gating moves to GitHub issues (#89 2026-11-23, #90 2026-11-24, #91).

## Tried and abandoned
- Go `bd` auto-syncing tracker: introduced 2026-01-16, dropped 2026-01-18 for `br`; reason stated: a `bd sync` commit deleted all source files (`33a3084e6`); `br` "NEVER runs git commands automatically" (`AGENTS.md` line 1085).
- Branches/worktrees/PRs per agent: used until April; banned 2026-04-20 (`572406e18`); replaced by file reservations + bead IDs. Merge commits still occur when local `main` merges `origin/main` (257 in Oct).
- ATP Definition-of-Done checklist: created 2026-05-20 (`612922dce`) with an enforcement script; never edited again; one bead references it (`asupersync-xvaftm`). Replaced in practice by RCH receipts and the escaped-defect protocol (Inferred).
- E2E hardening pass series: 15 passes on 2026-05-24; later marked non-evidence (banner `897d7285a`, bead `bi2462.141`) because 33 of 34 named files never compile.
- Swarm governance "waves" (runbooks + contract tests + fixtures, Jun 6-13): frozen; the Sep 1 plan's J.3 calls them artefacts that "describe swarm process, not the runtime".
- GitHub Actions CI and PR template: workflows retained but "not enforcement" since 2026-09-22 (`AGENTS.md` lines 585-592); replaced by RCH + watchdog.
- Rule "API lane must not change Rust" (2026-09-22): replaced two days later by land-then-heal (`a4703693f`).
- Audit index: active Mar–Oct 2026 (2,033 rows in April); no rows after Oct 17; sidecar `audit_pending_67t6xn.jsonl` abandoned May 22.
- Reality-check crosswalk: Sep 1–28, not refreshed since.
- "No backwards compatibility" policy: replaced 2026-08-11 by a hard compatibility gate.
- Stale in-progress reaper (2026-06-06): 206 beads still `in_progress` at HEAD.
- ntm handoff summaries: one file (2026-05-27), content is terminal noise; not repeated.

## Claims versus evidence
- Author says beads are the single source of truth for status (`AGENTS.md` line 1089) — contradicted: their own plan measured 259 of 404 commits without a bead (S3), and Nov–Dec status sits in GitHub issues.
- Author says "Commit rate is not a KPI" (plan line 1739) — commits/month still peaked at 6,698 (May); 1,875 `chore(beads)` commits since June.
- Author says "The bar for creating new files is incredibly high" (`AGENTS.md` line 363) — 1,165 markdown files, 509 artifacts, scratch binaries at root.
- Author says "NEVER run a script that processes/changes code files" (line 348) — `patch.py` regex-rewrites `src/sync/rwlock.rs` and is committed at root (`601c627ef`).
- Author says land-then-heal is safe because "The main watchdog posts an RCH receipt within 2 hours" (line 599) — no watchdog bead after 2026-10-17; #89 and #90 found main not compiling.
- README says CI jobs are "defined" but do not run while Actions is disabled (lines 400, 2814, 3572) — consistent with the Actions API (latest run 2026-09-07). AGENTS line 647 is the stale exception.
- Author says (#65) about "~1,400 integration test files ... ~770 fuzz targets" — 1,620 `tests/*.rs` files at HEAD; fuzz count not verified. The project's own audit found 553 integration targets never reference the crate (S7) and 306 of 396 contract tests never import it (J.1).
- Hardening summary claims "Total Issues Identified: 1,500+" with "45 example fixes" — later banner says the ✅ entries "cannot mean a test passed".
- April reality check "Phases 0-5 are backed by real implementation files and executable evidence" — contradicted by the September crosswalk and by README Phase 5 "Partial".

## Costs, limits, and what does not transfer
- Suits: one owner with a private remote build fleet (RCH, "8 remote Contabo VPS workers", `AGENTS.md` line 1266), many parallel agent sessions, a self-built tool suite (Beads `br`/`bv`, Agent Mail, ntm, cass, UBS, RCH), and a product whose correctness can be pinned by executable contracts. The reality-check crosswalk transfers to any project with a written intent document.
- Costs measured here: about 16% of all non-merge commits are tracker-only; validation cost (1,507 test binaries, 120–150 GiB artifacts, a 48-minute cold clippy) limits how fast checklist rows can turn green; instruction file 91 KB; document count over 1,100.
- Limits: direct-to-main with no isolation makes every agent's broken commit everyone's broken build ("multiple fleet-blocking red-`main` incidents in a single day", `AGENTS.md` lines 546-550); a no-deletion rule plus agents that produce scratch files yields permanent litter; governance artefacts checked by contract tests can be green while the product is not (J.1); the swarm's governance machinery stops when the operator stops running it, and nothing alerts that it has stopped (watchdog silence after Oct 17 is not itself flagged).
- Does not transfer: teams that review pull requests; projects without spare build capacity; settings where the human cannot re-run a multi-agent audit every few weeks.

## Notable excerpts
- `AGENTS.md@6a434c402` lines 100-110: "Real accretive work gets stranded on branches that nobody remembers to merge. ... we stop being able to answer 'what is the current state of the code' with one command. ... The project has already been bitten by this, repeatedly, at scale."
- `AGENTS.md` lines 27-30: "a **self-speedup is MAINTENANCE, not a win** ... **never weaken a gate to land a change** ... **reporting a loss is a success** — one line, revert, next lever, no retraction narrative."
- `AGENTS.md` lines 447-449 (escaped-defect protocol, item 8): "Document why the previous suite missed the defect and which structural guard now prevents recurrence. 'We added a test' without a gap analysis is not a complete corrective action."
- `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` line 5: "**Verdict: the code moved a little and mostly in the right direction, but the plan did not execute.**"
- Same file lines 1729-1733: "No new process artifacts (contracts, ledgers, signoff packets, dashboards) unless the item names the feature they gate, their consumer, the observed defect class, and their deletion condition. Workstream J is a deletion workstream, not an authoring one."
- Same file lines 1328-1329: "No package may close by deleting a promise or changing a test into a source-string check."
- `e2e_hardening_summary.md` banner (2026-09-23): "A ✅ for one of those 33 files records a reading of its source text; it cannot mean a test passed, and fixes described as implemented there have never been built."
- Commit `644fc8cef` body: "Rust code and tests were not compiled or executed; cargo, rustc, rustfmt and RCH are unavailable. ... these are not a Rust test or CI receipt."
- `provider_audit_log.md`: "It is not a frozen source of truth; rerun the commands when auditing future claims."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| In-repo dependency-aware tracker (Beads, `br`) as status source | P1, P3, P9 | 2026-01-16 (`bd`), 2026-01-18 (`br`) | changed: barely updated since Nov | `.beads/issues.jsonl`; `28acb3473` |
| Reality-check vision crosswalk (goal, measuring stick, status vocabulary, owning bead) on a pinned SHA | P1, P7, P8, P11 | 2026-04-24 (lenient), 2026-09-01 (strict) | abandoned after 2026-09-28 | `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1284-1323 |
| Owner decisions written into AGENTS.md with date and bead | P6 | 2026-08-11, 2026-09-22 | in use | `AGENTS.md` lines 367-455, 575-613 |
| Escaped-defect protocol (old-red/new-green, census, gap analysis) | P2, P10 | 2026-08-12 | in use (depends on compile path) | `AGENTS.md` lines 416-455; `6b24c8f30` |
| No branches/worktrees; file reservations + bead ID as branch | P9 | 2026-04-20 | in use | `572406e18`; `AGENTS.md` lines 81-134 |
| Remote build receipts (RCH) cited in commit bodies | P10 | May 2026 | in use for the local lane | `AGENTS.md` lines 575-613 |
| Land-then-heal for uncompiled commits with watchdog | P10, P11 | 2026-09-24 | in use; watchdog filings stopped 2026-10-17 | `a4703693f`; `scripts/main_watchdog.py` |
| Audit index to avoid duplicate audits | P9 | 2026-03-15 | abandoned after 2026-10-17 | `04b9d2af2`; `audit_index.jsonl` |
| Definition-of-done checklist form | P1, P10 | 2026-05-20 | abandoned (never edited) | `ATP_DOD_CHECKLIST.md` |
| Close reasons must cite evidence | P1, P10 | gradual Feb–Jun 2026 | in use | close_reason trivial share 50% (Feb) → 0% (Sep) |
| Named reward-hacking patterns | P10 | by 2026-09-22 | referenced; suite file missing | `AGENTS.md` lines 13-44 |
| Claim freshness / proof status snapshot with 30-day expiry | P1, P8 | May–Aug 2026 | stale since Sep | `artifacts/proof_status_snapshot_v1.json` |
| Contract tests pinning docs and artefacts | P8 | 2026-03 | frozen (J.1) | `tests/*_contract.rs` (401) |
| Artifact/contract freeze ("governance diet") | P12 | 2026-09-01 | partly held (no new artifacts; README grew) | plan lines 2142-2175 |
| Status banners on superseded reports | P8, P12 | 2026-09-23 | done once | `e2e_hardening_summary.md` |
| External critique → claim calibration | P7, P8 | 2026-07-18 | in use (#54, #65 epic) | `04d5aed28` |
| Release gate as GitHub issue listing each broken lane with its SHA | P1, P2, P10 | 2026-11 | in use | issues #89, #90 |
| Thin CLAUDE.md delegating to AGENTS.md | P4 | 2026-05-26 | in use | `CLAUDE.md` |
| Compact testing router for agents | P4 | 2026-06-10 | in use | `TESTING_FOR_AGENTS.md` |
| No-deletion rule for agents | Other, P12 | 2026-01 | in use | `AGENTS.md` line 46 |
| Multi-pass skill loop progress file | P1, P9 | 2026-07-12 | finished, single use | `.skill-loop-progress.md` |

## Open questions and thin evidence
- Who or what writes the Nov–Dec "Jeff Emanuel" noreply commits: commit bodies and AGENTS rule 3 imply an agent working through the GitHub API without a compiler, but there are no trailers; the attribution is Inferred.
- Why watchdog filings stop on 2026-10-17: the tracker shows no later `[main-watchdog]` beads and `.beads` updates nearly stop; the watchdog may run without filing, or not run at all. Not determinable from the repository.
- The mechanism behind the collapse of trivial close reasons (Feb → Jun) is not documented in what I read; could be a `br` feature, an AGENTS rule in the missing suite file, or agent model changes.
- Agent Mail threads, ntm sessions and cass history are outside the repository; how much coordination happens there is unknown.
- Reality-check reports cited as `/data/tmp/...` are not in the repository; only their summaries in the plan are.
- I did not run any lane, so statements that contract tests would fail on stale evidence are Inferred from the stated freshness policy.
- Several plan numbers (S1–S10) are the project's self-measurements; I verified a subset (231 orphan `real_*` files with 6 declared; 401/396 contract tests; Actions last run 2026-09-07; uncompiled-commit counts by month) and they agree.
