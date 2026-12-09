# ZeromatterOSS/slug
A one-person, agent-built Rust reimplementation of Bazel 9 (a fork of Buck2 restarted as "V2"), steered almost entirely through a single canonical plan, a one-packet "current-packet" manifest, a Codex orchestration skill, and Bazel itself as the test oracle.

## Studied
- URL: https://github.com/ZeromatterOSS/slug
- HEAD studied: `c3dd1b328` (2026-12-09 05:19 -0800, "Count shared callable and Runfiles mapping rows once"). All `$H` paths below are read at this commit unless another commit is named.
- Clone: an existing blobless clone under the scratchpad was converted to a full clone (`git fetch --refetch` after unsetting the partial-clone filter); 10 `review/*` branches were fetched as remote-tracking refs for inspection.
- Date of study: 2026-12-09.
- Sources: git history (5,735 commits, all read by subject; about 60 read in full); every instruction and management file at HEAD; historical versions of the canonical plan (`c4e73a5f9`, `4eed50f31`, `c5e7414d7`), the V1 roadmap at `e218054d4`, V1 `.claude/` at `9c2a8550f` / `18425ae2f`; GitHub: issues (0 exist, all read), pull requests (2 exist, both read in full), labels (10), tags (0), remote branches (13, via `git ls-remote`).
- Helper: `/tmp/claude-1000/s/562493055157/scratchpad/tools-ZeromatterOSS-slug/links.sh` (checks relative markdown links in a file at a revision with `git cat-file -e`).

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 5,915 tracked files; 1,126,617 lines of Rust in total, 921,483 of them under `app/` (the V2 crates, created from 2026-06-26); 152 Bazel oracle fixtures; `thoughts/` holds 831 files and 15.7 MB (36 markdown, 795 JSON receipts) | `git ls-tree -r --name-only $H \| wc -l`; `git grep -I -c '' $H -- 'app/*.rs'` summed; `git ls-tree -r -l $H -- thoughts` |
| Long-lived | First commit 2026-01-21 (`78f4e300c` "Initial Commit"), latest 2026-12-09; 12 calendar months, 184 distinct commit days; 5,735 commits. Per month: Jan 81, Feb 103, Mar 312, Apr 159, May 827, Jun 245, Jul 497, Aug 1,509, Sep 443, Oct 378, Nov 573, Dec 608 (to the 9th) | `git log --format=%ad --date=format:%Y-%m $H \| sort \| uniq -c`; `git rev-list --count $H` |
| Mostly model-written | V1 era (Jan to Jun, 1,727 commits): 473 commits carry `Co-Authored-By: Claude` trailers (Opus 4.6 201, Opus 4.7 1M 83, Opus 4.6 1M 65, Opus 4.5 59, Sonnet 4.6 51, Opus 4.8 1M 7, Sonnet 4.5 6, bare 1). V2 era (late Jun to Dec): zero trailers, but authors are "Codex" (179 commits) and "Ubuntu" (2,938 commits, a local Linux account), and the workflow is `/goal follow the implementation plan` through a Codex skill (`AGENTS.md` lines 48-50). README: "in large part an exercise in experimenting with agentic programming" (`README.md` lines 38-39). Inferred: V2 commits are agent-written; absence of trailers does not prove this, but the commit bodies are packet receipts written in the orchestration skill's required form | `git log --format=%B $H \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; `git shortlog -sne $H` |
| One person or tiny team | `git shortlog -sne $H`: Walter Gray 2,614 + 1 (two emails), Ubuntu 1,506 + 1,432 (two hostnames, same `wgray` account), Codex 179, Claude 3. One human (GitHub `walter-zeromatter` / `yeswalrus`, named in README "Credits") | `git shortlog -sne $H`; `README.md` lines 85-88 |

Verdict: qualifies on all four criteria: large, about 11 months old, model-written (Claude Code in V1, Codex in V2), one human owner.

## What the project is
- Purpose: "Bazel-compatible build-tool restart in Rust". V2 is "a small Rust crate set, a Bazel oracle fixture harness, DICE and Starlark infrastructure, and stage-owned plans for rebuilding behavior from Bazel source and tests" (`README.md` lines 7-23). It is a Buck2 fork (`README.md` lines 90-95).
- Two eras:
  - V1 (2026-01-21 to 2026-06-26): a Buck2 fork migrated toward Bazel compatibility, steered with Claude Code. It used a HumanLayer-style `.claude/` command set and a January roadmap plus 64 numbered subplans (96 files in `thoughts/shared/plans/slug-bazel-subplans/` at `e218054d4`).
  - V2 (2026-06-26 onward): a "clean restart" with the V1 tree removed from the root (`62d63209e` 2026-06-29 "Remediate Slug V2 clean root"), steered with Codex.
- Architecture: V2 crates `app/slug_*_v2` (core, loading, bzlmod, analysis, build_api, reapi, query, cli and others); retained Buck2 infrastructure (`dice`, `starlark-rust`, `superconsole`, `allocative`, `gazebo`, `pagable`, `shed`); a Python oracle harness `tools/v2_oracle*` that runs pinned Bazel 9.2 and Slug against `tests/v2_oracle/fixtures/*/fixture.toml` (152 fixtures) (`README.md` "Active Surface"; `git ls-tree $H`).
- Milestones M0 to M9: M0 to M6 "accepted"; M7A "partial; current milestone"; M8 bootstrap "blocked on M7A"; the cache library, M7B and M9 deferred (`thoughts/shared/plans/2026-06-26-slug-v2-clean-restart.md` lines 15-28). The product goal is Linux self-hosting: Slug builds Slug, reaching a stage1/stage2 fixed point (same file lines 62-72 and 109-120).
- No CI in V2. The V1 `.github/` workflows were deleted in `62d63209e`, and Live Status says "CI not admitted" (plan line 25). All validation runs locally and is recorded in commit bodies and JSON receipts.

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `AGENTS.md` | Compatibility target, non-negotiables, repo workflow, allocation rules, pointer to DICE doc, validation, out-of-scope | 115 lines | 2026-04-17 `d00cc194e` | 2026-10-10 `b59c59fcc` | human and agents (25 commits) | yes |
| V1 Claude instructions | `.claude/CLAUDE.md` | V1 repository overview and build/test guide | 308 lines at `9c2a8550f` | 2026-01-21 | deleted 2026-06-29 `62d63209e` | human/Claude | abandoned |
| V1 Claude commands and agents | `.claude/commands/*.md` (27), `.claude/agents/*.md` (6), `.claude/skills/buck2-rule-basics` | HumanLayer research/plan/implement/handoff/ralph commands | — | 2026-01-21 | deleted 2026-06-29 | vendored | abandoned |
| V1 task queue | `agent/tasks/{active,archive}/`, `_counter.txt` | Ticket store referenced by `ralph_plan.md` | only `.gitkeep` files | 2026-01-21 | deleted 2026-06-29 | vendored | never used |
| V1 workflow scripts | `.claude/workflows/plan61-*.js` | Survey, rank and auto-implement Plan 61 slices | 3 files | 2026-05-29 `18425ae2f` | deleted 2026-06-29 | Claude (Opus 4.8) | abandoned |
| Orchestration skill | `.codex/skills/slug-agent-orchestration/SKILL.md` | Root procedure: start, route, packet, accept, recover, validate and close | 186 lines / 11 KB | 2026-07-22 `fc957a65a` | 2026-12-08 `e89c569a1` | agents and human (38 commits) | yes |
| Worker template | `.../references/implementation-worker.md` | Bounded worker prompt (task, allowed files, forbidden, validation) | 68 lines | 2026-07-23 | 2026-09-14 | agents | yes |
| Reviewer template | `.../references/design-reviewer.md` | Independent design or final review; ACCEPT, REVISE or REPLAN | 63 lines | 2026-07-23 | 2026-09-14 | agents | yes |
| Source anchors | `.../references/parity-source-anchors.md` | Bazel source citations moved out of AGENTS.md | 17 lines | 2026-07-27 `facaf5abf` | 2026-07-27 | agent | static |
| Routing log | `.../references/routing-log.md` | Last 20 packet rollups plus reusable lessons; capped by script | 27 lines / 7.6 KB (cap 250 lines, 16 KiB, 20 rows) | 2026-07-22 | 2026-11-26 `2ab04ca8c` | agents (815 commits) | yes, capped |
| Routing history | `.../references/routing-history-2026-07.md`, `-2026-08.md` | Archived per-delegation rows (route, model, cost, outcome) | 306 KB and 297 KB; 405 and 397 rows | 2026-07-23 / 2026-08-04 | 2026-08-04 / 2026-09-18 | agents | frozen |
| Buck2 reuse skill | `.codex/skills/slug-buck2-utility-reuse/SKILL.md` | When to reuse Buck2 data structures | 39 lines | 2026-06-29 | 2026-07-27 | agent | static |
| Canonical plan | `thoughts/shared/plans/2026-06-26-slug-v2-clean-restart.md` | Milestone Live Status table, current packet, bootstrap queue, non-negotiables, stage map | 150 lines / 12 KB (peak 8,106 lines, about 500 KB, on 2026-09-10) | 2026-06-26 `c4e73a5f9` | 2026-12-04 | agents (2,411 commits) | yes |
| Active packet manifest | `thoughts/shared/plans/slug-v2-subplans/current-packet.md` | The one active work contract: result, compatibility classes, ownership, gates, evidence links | 302 lines / 20 KB (peak 3,758 on 2026-08-13) | 2026-07-27 `18f4b2db4` | 2026-12-09 | agents (2,907 commits) | yes |
| Authoring guide | `thoughts/shared/plans/slug-v2-plan-authoring-guide.md` | Required packet record, donor policy, complexity and document hygiene, performance discipline | 193 lines | 2026-08-12 `fb0d6bd48` | 2026-09-14 | human-steered agent | yes, stable |
| Plan history index | `thoughts/shared/plans/plan-history.md` | Topic and line-range index into git-pinned archived plan text | 133 lines | 2026-09-11 `3e2147932` | 2026-10-18 | agents | partly (later compactions use inline permalinks) |
| Stage owner plans 00 to 11 | `thoughts/shared/plans/slug-v2-subplans/0*-*.md`, `10-*`, `11-*` | Subsystem invariants and acceptance gates | 04: 10,124 lines; 02: 6,778; 09: 4,138; 06: 2,926 (peak 23,981) | 2026-06-26 | ongoing | agents | yes |
| Archived evidence stubs | `05-bzlmod-checkpoint-evidence{,-2,-3}.md` | 13-line pointers to git-pinned text (largest was 19,819 lines) | 13 lines each | 2026-07 | 2026-09-11 | agents | frozen |
| Bootstrap readiness matrix | `slug-v2-subplans/bootstrap-readiness.md` | Finite obligation, status, owner and exit-evidence table for M7A to M8 | 594 lines / 68 KB | 2026-09-11 | 2026-11-27 | agents (194 commits) | yes |
| Adoption roadmap | `slug-v2-subplans/zabel-adoption-roadmap.md` | Ordered adoption gates from a peer implementation ("Zabel"); explicitly not a scheduler | 236 lines | 2026-08-12 | 2026-11-29 | agents | occasional |
| Packet design docs | `slug-v2-subplans/wp1225-*.md`, `wp899-*.md`, `solib-*`, `configured-cli-fixture.md` | Per-packet designs | wp1225 design: 4,362 lines | 2026-09 onward | ongoing | agents | yes |
| JSON receipts | `slug-v2-subplans/*.json` (795 files, 13.1 MB) | Machine-readable validation receipts per packet step (source sha, toolchain, image hashes, test counts, wall time) | — | 2026-09-21 `245f67b63` | ongoing | agents | yes, growing |
| Launcher prompts | `thoughts/shared/prompts/2026-06-29-...-generic-implementer.md`, `2026-07-23-...-root-orchestrator.md`, `2026-08-12-...-plan-author.md` | Short entry prompts that point to the skill and guide | 21, 18, 25 lines | 2026-06-29 to 2026-08-12 | 2026-09-11 | human/agent | stable |
| DICE reference | `docs/developers/dice.md` | Long-form DICE ownership and lock hazard, moved out of AGENTS.md | 125 lines | 2026-06-12 `4fc8bcb98` | 2026-12-06 | human then agents | yes |
| V1 archive record | `V1_ARCHIVE.md` | Archive ref policy | 122 lines | 2026-06-26 | 2026-07-25 | agent | stale on GitHub (see P8) |
| Plan/packet checker | `scripts/v2_plan_status.py` | Checks exactly one `Packet:` line in plan and manifest and that they match; enforces routing-log caps | 63 lines | 2026-09-11 | 2026-11-26 | agent | yes |
| Archive and sprawl guard | `scripts/v2_archive_status.sh` | V1 refs, no V1 root paths, allowlist of `thoughts/` paths | — | 2026-06/07 | — | agent | yes |
| Test preflight | `scripts/v2_test_preflight.py` | Rejects zero-test or ignored-test selections before a gate counts | 74 lines | 2026-09-11 | 2026-09-11 | agent | yes |
| Oracle harness and fixtures | `tools/v2_oracle*`, `tests/v2_oracle/fixtures/*/fixture.toml` | Bazel 9.2 is the expected-output generator; fixtures record provenance | 152 fixtures | 2026-06-26 | ongoing | agents | yes |
| Review branches | `review/wp425-*` (10 on GitHub) | Preserve unaccepted candidates and receipts outside main | 15 to 27 commits ahead of main each | 2026-11-27/28 | 2026-11-28 | agents | preserved, not merged |
| Issues / PRs / labels | GitHub | Not used for work tracking: 0 issues; 2 PRs (Codex Cloud, May 2026); default labels plus `codex` | — | — | — | — | unused |

## How work flows
- Unit of work: the packet. One packet is active at a time, named by a single `Packet: WP-...` line that must match in the canonical plan and in `current-packet.md` (`scripts/v2_plan_status.py` lines 19-27, 51-53). Packet names encode stage, milestone and topic, for example `WP-7-425-m7a-general-repository-process`.
  - Measured: 1,633 distinct `Packet:` values appear in the plan and manifest history (2026-07: 33; 2026-08: 1,063; 2026-09: 339; 2026-10: 197; 2026-11: 1). Command: `git log -G'^Packet: '` over both files, then `grep -m1 '^Packet:'` at each commit, deduplicated (see `slug_packets.txt` in the scratchpad).
- Sizing: the authoring guide requires each packet to name "an observable result, exact file allowlist, exclusions, production and test growth estimates ... and explicit `REPLAN` conditions" (`slug-v2-plan-authoring-guide.md` lines 80-86). Routing rows record caps such as "under 620/700/1,320 caps" (`routing-history-2026-08.md` line 335). A size estimate is "a review trigger, not an automatic failure" (guide line 83).
- Handing out: the root agent "owns priority, architecture, worktree safety, integration, status, and commits" (`SKILL.md` lines 8-9). Workers get "concrete assignments and writers disjoint files or worktrees" and context through `fork_turns="none"` (`SKILL.md` lines 37-41, 53-57). Parallelism was raised by user steer to "three alongside the root" (`AGENTS.md` lines 61-67; commits `8b043b0e8` and `73aad3fac`, 2026-09-18/19).
- Review: independent design and final reviews are required for a new shared public boundary, a semantic identity, ownership or DICE locking change, lifecycle risk, and milestone close (`SKILL.md` lines 43-51). The reviewer returns exactly one of ACCEPT, REVISE (at most five blockers) or REPLAN (`design-reviewer.md` lines 46-60).
- Merge: no pull requests. Agents commit straight to `main` ("Use the active checkout for solo integration on `main` ... Merge only after acceptance", `SKILL.md` lines 121-124). Unaccepted candidates are preserved on `review/*` branches (10 on GitHub at study time, none merged except `review/wp425-rooted-integration`, which is 0 ahead).
- Closing: "At acceptance or a genuine blocker, update the owner contract ... and the manifest/canonical plan for scheduling. Run the plan status checker. Commit accepted chunks with a compact receipt" (`SKILL.md` lines 181-186).

### Walk 1: an August packet in three commits (2026-08-14)
1. Intent: Live Status row M1 "partial; root-module frontier design next" (diff of `db162cf49` to the canonical plan).
2. Design commit `db162cf49` 16:14 "Design root module observation frontier". It touches only the canonical plan (+2/-2, which moves the M1 row to "implementation next" and the Current packet link to `WP-2A-m1-root-module-frontier-implementation`), stage owner `02-rust-skeleton...md` (+60), and `current-packet.md` (+136/-93). The new manifest says "Live source inspection and independent design review accept exactly one new retained DICE key in `host_module.rs` plus one non-retained async preflight helper in `host_include.rs`" and lists a seven-point "Frozen implementation contract" (`db162cf49:thoughts/shared/plans/slug-v2-subplans/current-packet.md` lines 1-60).
3. Implement commit `2640d1c09` 16:53: exactly the two allowed files, `host_include.rs` (+323/-35) and `host_module.rs` (+900/-209).
4. Record commit `2a8cc8d90` 16:57 "Record root module frontier completion": plan, stage 02 (+58), manifest rewritten for the next packet.
5. Follow-up: the next three commits design, add and record the "root module anchor frontier carrier" (`f4ce158fd`, `c6e61d605`, `a1e58d60b`), all the same day. 2026-08-14 alone has 30 commits by author date, nearly all plan, design, activate, implement, record or replan steps (`git log --format=%ad --date=short`).

### Walk 2: the current packet WP-7-425 (2026-11-07 to now)
1. Intent: bootstrap command queue row 1, "Authentic Rust cquery through general APIs" (canonical plan lines 62-69).
2. Packet opened `954ae56f0` 2026-11-07 together with design doc `wp1225-general-repository-workspace-design.md` (now 4,362 lines).
3. Agent work: daily commits by "Ubuntu" with receipt bodies, for example `74b6100c1` "Release O3 passed six focused Core tests and both pinned Bazel 9.2 replay comparisons ... The configured graph reached WorkDeadline at 27.15 seconds."
4. Review: unaccepted proofs kept on `review/wp425-*` branches (2026-11-27/28). Acceptance is recorded in JSON receipts, for example `wp1225-current-protected-correctness-2026-11-29.json`: 1,222 tests, 1,219 passed, 3 failed, with the cause and the correction recorded.
5. Status: the manifest says "Status: INACTIVE_IMPLEMENTATION_IN_PROGRESS. General production remains Disabled." (`current-packet.md` line 5). Its gates section still lists open items (lines 246-261). The packet had been active for 32 days at study time, against hours per packet in August.

## Findings by problem

### P1 Cannot tell what is done
What they do:
- A milestone Live Status table in the canonical plan: status word plus "accepted boundary / remaining gate" per milestone (plan lines 13-28).
- A four-row "Bootstrap command queue" (lines 62-69).
- A single `Packet:` line naming the active work, checked by `scripts/v2_plan_status.py`.
- A finite readiness matrix for the next milestone: obligation, current status / reusable evidence, owner, required exit evidence (`bootstrap-readiness.md` lines 266-307).
- Compatibility class per surface: exact, Slug-native, or unsupported/deferred (`AGENTS.md` lines 7-10).

Evidence:
- The Live Status table (milestone, status, gate) has existed since `830fd718f` 2026-07-23 ("docs: codify root orchestration workflow"; `git log -S'## Live Status'`).
- The readiness matrix was created in `3e2147932` 2026-09-11 and has 194 commits.
- V1 had a weaker version: a roadmap "Sub-Plans" status column using "one of four top-level statuses: Proposed, Partial, Complete, or Superseded/Historical", with "Avoid 'functional' as a completion state unless every documented success criterion is checked" (`e218054d4:thoughts/shared/plans/2026-01-21-slug-bazel-compatible-build-tool.md` lines 280-289).

Cost:
- About 2,411 commits touched the canonical plan and 2,907 touched the manifest. In Aug 2026, 1,022 of 1,509 commits (67%) changed only docs and instructions; Jul 62%, Sep 46%, Oct 14%, Nov 35%, Dec 33%. Command: `git log --since=2026-06-26 --format='@%cd' --date=format:%Y-%m --name-only`, classifying a commit as docs-only when every path is under `thoughts/`, `.codex/`, `AGENTS.md`, `README` or `V1_ARCHIVE`.

Where it breaks:
- The manifest's "Current result" is dense measurement prose ("reaches 110 Archives and 156 finalizations before `WorkDeadline`", `current-packet.md` lines 9-44). Inferred: it states where the agent stands, but not plainly whether the owner's goal is met.

Problem visible:
- In V1, yes. Plan 64's "Finding A: Plan Status Drift Hides Open Work": "Main roadmap still marks Plan 62 as `[ ] Proposed`, while Plan 62 says `Status: In Progress`"; "Plan 63 exists as a real subplan but is not linked from the main roadmap" (`e218054d4:.../64-plan62-implementation-review-remediation.md` lines 30-45). The fix commit: `a00217ced` 2026-06-12 "docs: reconcile plan status, add Plan 64, audit notes".
- In V2, the packet-ID mismatch class of this drift is machine-checked.

### P2 A fix keeps coming back
What they do:
- They turn a recurring hazard into a rule with a worked example. On 2026-06-10, `0a89a105f` "docs(agents): forbid holding a global mutex across DICE computations ... so future agents don't reintroduce a lock held across an .await that re-enters DICE". Two days later the rule moved into `docs/developers/dice.md` (`4fc8bcb98`), leaving a pointer in AGENTS.md (lines 92-99).
- Reusable lessons go into the routing log. Example: "Candidate copies and Cargo freshness (WP425, 2026-11-07) ... A source hash and matching manifest path alone do not prove that a cached artifact contains that source" (`routing-log.md`, last section).
- "Keep rejected experiments and their measurements in a compact ledger so later work does not repeat them" (guide lines 168-170). The manifest records retired trials: "Retire the scheduling change" (`current-packet.md` line 35). Commits starting "Retire": 24.
- Every parity change needs "accepted discriminating Bazel 9.2 oracle evidence or a pinned-source regression" (`AGENTS.md` lines 107-109).

Evidence of the problem:
- V1 Plan 64 Finding B found the materialization lock still violated the DICE lock rule after it was written down (`64-...md` "Finding B").
- 2 revert commits by subject, both V1 (`92d0a0c75` 2026-05-07 'Revert "propagate native toolchain constraints"', `4cf2f9d2a` 2026-04-10).
- No reverts in V2 by subject. Inferred: V2 rejects candidates before they reach main (review branches) rather than reverting.

Cost: rules accrete in AGENTS.md unless moved out (see P4).

### P3 Deferred things vanish
What they do:
- Deferral is a first-class compatibility class: every packet classifies changed behaviour as exact, Slug-native or "unsupported/deferred" (`AGENTS.md` lines 7-10). The manifest lists deferred items explicitly ("Unsupported/deferred. Networking in Execute, async, ...", `current-packet.md` lines 205-210).
- Milestone rows name what is deferred and until when ("Cache library release | deferred until M8", plan lines 26-28).
- A fallback ledger rule: "A temporary bridge or fallback names the violated invariant, exact deletion condition, owning future packet, and regression that prevents it from becoming permanent. A fallback without those four fields is not plan-ready" (guide lines 75-79).
- V1 had an "Unowned Parity Gaps" table with a proposed owner per gap, and the rule "Every completed plan with deferred work must name the successor plan" (`e218054d4:...build-tool.md` lines 287-316).

Evidence of use:
- "deferred" appears 146 times in stage 04, 71 in stage 02, 46 in stage 06 and 35 in stage 09 (`git grep -c -iE 'deferred' $H -- thoughts/...`).
- The phrase "deletion condition" appears in only 3 plan files at HEAD (`git grep -c -iE 'deletion condition|fallback ledger'`).

Where it breaks:
- Deferred items live inside very large stage plans (stage 04 has 10,124 lines). There is no single deferred list.
- Compaction moves history into git-pinned text and says it "changes no ... deferred runtime admission" (`plan-history.md` lines 5-8). Inferred: deferred items that existed only in compacted chronology now need a `git show <sha>:<path> | sed -n` lookup to be found again.
- V1's deferred "de-slop" plan (PR #1, https://github.com/ZeromatterOSS/slug/pull/1) was merged on GitHub, but its file is not on main: commit `edc0fd22f` is not an ancestor of HEAD and is reachable only via branch `codex/de-slop-the-repository`. Number 59 was reused on main for "59-analysis-parity-guardrails.md" (`bf44f3f12` 2026-05-13). This is a deferred plan that vanished from the active tree.

### P4 The instructions keep growing
What they do:
- AGENTS.md is kept around 100 lines by moving specialised material out to files read on demand: the DICE lock hazard to `docs/developers/dice.md`, whose own text says "`AGENTS.md` carries only a pointer to it, because the locking hazard below is specialized and does not need to be in every agent's context" (`dice.md` lines 6-8); Bazel source anchors to `references/parity-source-anchors.md` (`facaf5abf`).
- The skill uses read-only-when-needed clauses ("Read `references/routing-log.md` only when a recent analogous packet may change an unclear route", `SKILL.md` lines 31-33).
- The routing log has a hard cap enforced by script: 16 KiB, 250 lines, 20 rows (`v2_plan_status.py` lines 14-16, 30-40). Older rows are pinned by revision ("Earlier rows are in this file at `1405f5a20...`", `routing-log.md` line 8).
- Size of AGENTS.md over time is in "Instruction files in detail". The 2026-07-27 commits "docs: streamline Slug agent orchestration" and "docs: reduce Slug agent token overhead" cut AGENTS.md from 140 to 68 lines and the skill from 139 to 106 to 122 lines.
- The authoring guide says "Keep worker prompts short. Put durable architecture and evidence requirements in plans" (lines 12-14).

Problem visible:
- The routing log grew to 230 lines and 153,680 bytes by 2026-08-26 (`5e9039fed`) before being split into monthly history files (306 KB and 297 KB) and then capped.
- The skill is 186 lines and has crept back up from 175 (2026-11-26) through a run of validation-scratch rules in Dec (`9d6f4f3f1` to `e89c569a1`, 2026-12-01 to 12-08).
- AGENTS.md has crept from 68 to 115 lines since the 2026-07-27 cut.

### P5 Cannot tell which part a change belongs to
What they do:
- Every packet must name a "Natural semantic owner ... the producer, DICE key or tracked dependency, and retained value that own every changed semantic fact" (guide lines 38-46).
- Stage plans are "ownership boundaries, not execution order" (plan line 109).
- The manifest has a "Semantic ownership and limits" section naming which crate owns what ("Bzlmod owns immutable reservations ... Loading evaluates originals ... Core owns the single actual root", `current-packet.md` lines 212-222).
- Worker templates forbid "Direct filesystem discovery outside the observation owner" (`implementation-worker.md`).
- The V1 Stage 9 extraction ledger records "an owner, oracle proof, and cleanup decision" per extraction (plan line 135).

Evidence: a typical design-review outcome is "Root rejected a non-DICE vendor capability because it hides path lifecycle and Need evidence" (`routing-history-2026-07.md`, 2026-07-26 row).

Where it breaks: the Stage 9 "V1 extraction ledger" now opens with "## WP425 rooted repository consumers" and memory-layout decisions (`09-v1-extraction-ledger.md` lines 1-40, 4,138 lines). Inferred: the file's purpose has drifted from V1 extraction to a general reuse ledger.

### P6 Decisions do not persist
What they do:
- Decisions are written as "Non-Negotiables" in the canonical plan (lines 74-105) and as dated resets that survive compaction in summarised form.
- Examples of user decisions recorded:
  - "Slug production is permanently Rust-native. Do not embed or launch a JVM" (`AGENTS.md` lines 15-19; "docs(v2): adopt Rust-native identity boundary" `c2987dc36` 2026-08-08).
  - "Bazel 9 only" (plan line 76).
  - "Current platform priority is Linux bootstrap" (plan lines 30-33).
  - "The user clarified that 12 seconds was a guideline, not a hard deadline ... The user removed the historical 60-second preparation cap" (`SKILL.md` lines 98-101).
- Packets must state "Decision and non-decisions" (guide lines 33-37).
- The reviewer's REPLAN verdict must "Name the precise decision" (`SKILL.md` line 114).

Problem visible: replanning churn. 107 commits whose subject contains "replan" after a space in Aug 2026, 58 in Jul, 10 in Sep (41, 41 and 9 start with it) (`git log --format='%ad %s' | grep -iE ' (docs: )?replan'`); the routing history for August has REPLAN in 227 of 397 rows. The fix, `3e2147932` 2026-09-11: "Allow bounded invocation and implementation recovery within a packet; reserve replanning for actual design or prerequisite decisions". Afterwards: "A second correction calls for reassessment, not automatic `REPLAN`" (`SKILL.md` lines 88-89).

### P7 The product drifts from the intent
What they do: explicit direction resets and "progress" definitions written into the plan.
- "2026-07-22 Direction Reset: The immediate goal is not broader build execution. It is one trustworthy, incremental semantic graph ..." with an "Integration-first freeze" that forbids expanding Stage 5 substrate or Stage 7 cache breadth (`c5e7414d7:...clean-restart.md` lines 6704-6750).
- A non-negotiable against building parts without integration: "Progress is demonstrated by a vertical Bazel-shaped build, not by independent identity, parser, DICE-shaped, action, or REAPI data models. A wrapper trait or stable-serialization helper is scaffolding until the owner fixture drives it through the real runtime boundary" (plan lines 93-96).
- The whole V2 restart is an intent correction. The V2 plan lists V1 surfaces "Do not import ... without redesign: Buck cell identity ... Direct-local executor shortcuts used as compatibility proof ... Process-global semantic registries, hidden bridges, or fallback scanners" (`c4e73a5f9:...clean-restart.md` lines 64-72).

Evidence:
- The 2026-07-22 reset says the "already-landed first-build and NativeLink-backed REAPI fixtures ... prove a narrow vertical slice; they do not prove the DICE ownership ... described above". This is a case where the product had drifted toward demos.
- V1 intent was a concrete external target: "make Slug build `//sdk:sdk_contents` in the zeromatter repo and produce output identical to the equivalent Bazel 9 invocation" (`62d63209e^:thoughts/shared/prompts/2026-05-10-sdk-parity-loop-manager.md` lines 9-12).

Cost and break: the restart discarded V1's root tree, so about five months of work survive only as "extraction sources" (`V1_ARCHIVE.md`).

### P8 Documents drift from the code
What they do:
- Link and consistency checks run by agents on doc changes ("51 local links, history/candidate integrity, archive positive/negative checks", `3e2147932` body; "39 local Markdown links/anchors", `09be5c36d` body).
- The plan status checker.
- The archive guard script, which also fails if untracked kinds of `thoughts/` files appear.
- Bazel is the oracle, so the expected outputs are regenerated from pinned Bazel 9.2 rather than written by hand (`fixture.toml` `generation_command` and `verification_command`, for example `tests/v2_oracle/fixtures/lockfile-mode-off/fixture.toml`).

Checks I ran:
- All 20 relative links in the canonical plan and all 16 in `current-packet.md` resolve at `$H` (helper `links.sh`).
- README build claims match the code: `app/slug_cli_v2/Cargo.toml` declares `[[bin]] name = "slug"`, and `tools/v2_oracle/__main__.py` exists.
- Commits cited in Live Status and plan-history exist on main: `9897e940`, `ed38f82a`, `f00e99db`, `c5e7414d7`, `dfea17988`, `e218054d4` are all ancestors of `$H`.
- Drift 1: `CONTRIBUTING.md` links `./HACKING.md`, which was deleted in `62d63209e` (2026-06-29). CONTRIBUTING.md was last changed 2026-05-12, outside the checked plan set. It also says "We use GitHub issues to track public bugs", and there are 0 issues.
- Drift 2: `README.md` (lines 44-45) and `V1_ARCHIVE.md` say V1 "is preserved by the `slug-v1-archive` tag and `v1-archive` branch". GitHub has 0 tags and no `v1-archive` branch (`git ls-remote origin`; `gh-axi api repos/ZeromatterOSS/slug/tags` is empty). V1_ARCHIVE says "reverified locally". The V1 commit `e218054d4` is still an ancestor of main, so the content is reachable, but not by the documented names.
- Drift 3: `plan-history.md` cites candidate `27e9e9c0c` on branch `review/output-conflict-r2`. That object is not on GitHub, and the file itself says "Nothing is pushed" and names a host-local worktree path (`plan-history.md` lines 87-101).
- Drift 4: `plan-history.md` says "Do not append new worker chronology to this index" (line 20) but appends per-packet acceptance sections for Oct 15 and Oct 18 (lines 106-133). Later compactions (`2ab04ca8c`, `cec8f300c`) stopped using it and instead pin history with GitHub permalinks inside `current-packet.md` (lines 272-281).

### P9 Work is badly sized or handed out
What they do:
- File allowlists per packet.
- Growth caps (for example "exact +1,605/-0" and "under 45/180/225 successor caps" in the routing history).
- "Activate only named surfaces; do not broaden a packet because adjacent work is convenient" (guide lines 87-88).
- Disjoint writers. "Never run concurrent Cargo commands sharing a target directory" (`SKILL.md` line 55; `AGENTS.md` lines 68-69).
- A "design checkpoint within the implementation packet" instead of separate design packets, unless "an unresolved choice prevents defining an implementable contract" (`SKILL.md` lines 44-47).

Evidence of the problem:
- Over-splitting in Aug: 1,063 distinct packets that month; design/implement/record triplets several times an hour (Walk 1). The 2026-09-14 commit `09be5c36d` "docs: tighten packet scope and reduce iteration overhead" moved to "Separate design checkpoints from final acceptance ... batch exact-test preflight per unchanged executable".
- Then the opposite: WP-7-425 has run from 2026-11-07 to 2026-12-09 as one packet, with the manifest regrowing to 654 lines (2026-12-06; 631 just before compaction `cec8f300c`).
- The busiest days: 185 commits on 2026-08-26 and 162 on 2026-11-29 (`git log --format=%ad --date=short | sort | uniq -c | sort -rn`).

Cost: the August overhead was mostly docs-only commits (67%).

### P10 Cannot trust the output
What they do: layered gates, none of them human code review.
1. An external oracle: pinned Bazel 9.2 generates expected outputs, and "A parity claim needs a local Bazel source citation or an oracle fixture result" (plan lines 78-79). 152 fixtures record `bazel_commit`, `source_anchors` and `translation_notes`.
2. Independent model review with fixed verdicts, mandatory at named risk classes. The reviewer instruction is "Counts, line caps and hashes alone do not establish semantics" (`design-reviewer.md`), and the skill says "line counts, hashes, and a passing test count do not establish semantics" (`SKILL.md` lines 86-87).
3. "Inspect the worker's actual diff/findings; do not accept its summary alone" (initial skill, `fc957a65a`, Orchestration Loop step 4).
4. Test-selection integrity: "zero tests never prove a gate" (`SKILL.md` lines 155-156), enforced by `scripts/v2_test_preflight.py`.
5. Receipts: JSON files with source sha, toolchain, image hashes, counts, failures and causes (for example `wp1225-current-protected-correctness-2026-11-29.json`).
6. Explicit non-claims in commit bodies ("No runtime fixture/R2/bootstrap acceptance or measured throughput claim is added", `3e2147932`).

V1 equivalent: cross-model review files `62-opus-review-round{1,2,3,5}.md` ("Model: anthropic/opus4-8 ... Overall Verdict: Legit, not slop, but not fully Bazel-9-parity-correct", `e218054d4:.../62-opus-review-round1.md` lines 1-8), and a planned "De-slop Remediation and Agentic Debt Burn-Down" (PR #1).

Where it breaks:
- There is no CI, so all gates are run by the same agent system on one host.
- GitHub shows both PRs with no passing checks (2 failed and 4 cancelled check runs each), and they were merged anyway (https://github.com/ZeromatterOSS/slug/pull/1, https://github.com/ZeromatterOSS/slug/pull/2).
- Inferred: trust rests on oracle fixtures plus model reviewers. The human's direct review surface is the plan and commit stream, not diffs.

### P11 Overwhelm over time
What they do:
- One small entry point, the canonical plan (150 lines; milestone table plus the current packet).
- Periodic compaction of growing documents into git-pinned archives with an index: "Original text remains in immutable Git commit `c5e7414d7` ... Retrieve a specific owner and range without loading the full archive: `git show c5e7414d7:... | sed -n '23695,23876p'`" (`plan-history.md` lines 5-17).
- A rule that compaction is "bounded docs-only", "cannot alter milestone state, packet authority, compatibility, evidence, or the selected successor", and "never delays an otherwise ready semantic packet" (guide lines 151-157).

Evidence: the canonical plan's size cycles.
- 123 lines (2026-06-26)
- 1,040 lines (2026-07-27)
- 1,654 (2026-08-14)
- 8,106 lines and about 500 KB (`ea226eada` 2026-09-10)
- 137 (`3e2147932` 2026-09-11)
- 1,234 (`dfea17988`)
- 151 (`217a72d69` 2026-10-05)
- 348 then 156 (`139b561b5` 2026-10-09)
- 362 then 135 (`2ab04ca8c` 2026-11-26)
- 150 at HEAD

Commands: per-commit `git show c:$P | wc -l` over `git log -- $P`.

The same cycle in other files:
- `current-packet.md`, created as a "compact" manifest on 2026-07-27 at 41 lines: 3,758 lines (2026-08-13), then 1,053 (2026-10-05), 654 (2026-12-06), and 302 at HEAD.
- Stage 06: 208 lines (2026-06-26), 23,981 (2026-09-10), 1,643 (2026-09-21), 2,926 at HEAD.
- `thoughts/` total: 3.29 MB at V1's end, 117 KB after the restart (2026-06-30), 5.49 MB (2026-09-10), 1.52 MB after compaction (2026-09-12), 15.7 MB now, mostly JSON receipts (`git ls-tree -r -l <rev> -- thoughts` at month ends).

Cost:
- About 10 named compaction commits (`git log -i --grep=compact`, plan-related).
- Inferred: the steady-state burden has moved from markdown to 795 JSON receipts (13.1 MB), which are not compacted.

### P12 Document sprawl
What they do:
- An allowlist guard: `scripts/v2_archive_status.sh` fails when tracked `thoughts/` files fall outside the canonical plan, the authoring guide, plan-history, one evidence file, `slug-v2-subplans/**` and the three named prompts.
- The guide's rule: "Do not open an endlessly growing 'active evidence' companion. A stage owner should describe current architecture and reusable decisions; it should not be the only archive of every worker turn" (guide lines 146-149).
- Manifest rollover: "replace the manifest with the new active contract plus at most one compact immediate-predecessor summary; do not prepend another contract to an unbounded historical tail" (lines 151-153).

Evidence:
- The V2 restart cut `thoughts/` from 133 markdown files to 12 (2026-06-25 vs 2026-06-30).
- The three `05-bzlmod-checkpoint-evidence*.md` companions (up to 19,819 lines) were reduced to 13-line stubs on 2026-09-11.

Where it breaks: the allowlist admits all of `slug-v2-subplans/**`. That directory grew from about 20 files to 824 (795 JSON receipts plus per-packet design docs such as the 4,362-line `wp1225-...-design.md`).

### Other: Model and cost routing
- The initial skill (`fc957a65a` 2026-07-22) routed "each bounded packet to the least-cost model likely to complete it once", with a table of Terra medium, Terra high and Sol low, and required recording "exact tokens/cost if exposed, otherwise `not exposed`".
- The routing history shows 405 of 405 July rows and 308 of 397 August rows recorded cost as "not exposed".
- Dropped on 2026-09-11 (`3e2147932`): "Use the user's selected model and delegation preferences; there is no mandatory model-name or effort downgrade". Later "The user favors faster progress over modest token savings while weekly usage has headroom" (`AGENTS.md` lines 64-65).

### Other: Validation resource discipline
- In Dec, a run of skill edits (`9d6f4f3f1` to `e89c569a1`) added scratch-slot, disk-growth and child-reaping rules (`SKILL.md` lines 170-179).
- Inferred: these rules respond to host-resource incidents during long validations. The commit subjects say so ("Stop supervised validation when filesystem growth exceeds its budget"), but no incident record was found.

All P1 to P12 have evidence.

## Intent and status: the hypothesis
Partly present, and in more than one layer:
1. High-level wishes are written as non-negotiables and dated direction resets (canonical plan lines 74-105; the 2026-07-22 reset; the 2026-08-08 Rust-only reset). They are checked against the product only indirectly, through packet compatibility classes and reviewer gates, not through a list.
2. The product goal is decomposed into a finite checklist with status, owner and exit evidence: `bootstrap-readiness.md` "Readiness matrix" (lines 266-307). The matrix rows are obligations in the Slug CLI production closure (Bazel builds the CLI root; authentic MODULE/registry sources; rules_rust evaluation; execution groups; FileWrite; Spawn; ArgsWrite; symlink/runfiles; input transfer; per-family comparator coverage; shared cache core; REAPI execution proof; stage0/1/2 fixed point). The "Current status / reusable evidence" column says "Accepted bounded", "Partial" or "Open". This is closest to the hypothesis: wishes, then an investigation of where the product fits, then a checklist of where things stand.
3. Live Status is a milestone-level checklist with "accepted boundary / remaining gate".
4. The "Bootstrap command queue" lists observable results in order.

How well it worked:
- The matrix has 194 commits since 2026-09-11. Its own authority section admits it can be stale: "This records the known boundary at the documentation review baseline `c5e7414d7`. It does not claim a fresh Bazel/Cargo closure audit" (lines 22-27). An attempt to reconcile it with a live Bazel query failed twice and was closed with "live Bazel coverage remains unknown" (lines 47-60).
- The readiness rows are long prose cells; there is no generated or test-derived status.
- The oracle fixtures give the mechanical "does the product fit" check per behaviour. The matrix itself is updated by hand, by agents.

Over time: V1 had a roadmap status table plus "Unowned Parity Gaps" (the same idea, applied to plan statuses); it suffered status drift (Plan 64 Finding A). V2 replaced that with the milestone table, the one-packet manifest, a checker for the packet ID only, and from 2026-09-11 the readiness matrix. The checker validates the scheduling pointer, not the status claims.

## Instruction files in detail
AGENTS.md line counts (`git log --follow --format=%h -- AGENTS.md`, then `git show c:AGENTS.md | wc -l`):

| Date | Commit | Lines | Note |
|---|---|---|---|
| 2026-04-17 | `d00cc194e` | 35 | First AGENTS.md (V1; `.claude/CLAUDE.md` at 308 to 314 lines was the main file) |
| 2026-05-22 | `237fc3a02` | 93 | "Document slug agent workflow" |
| 2026-06-10 | `0a89a105f` / `b7e56c587` | 131 / 138 | DICE mutex rule added inline |
| 2026-06-12 | `a00217ced` | 79 | Rule moved to `docs/developers/dice.md` |
| 2026-06-26 | `c4e73a5f9` | 89 | V2 plan pointer |
| 2026-07-22 | `fc957a65a` | 99 | Cost-aware orchestration |
| 2026-07-23 | `830fd718f` | 124 | Root orchestration workflow |
| 2026-07-27 | `dbaa93e5a` | 140 | Peak |
| 2026-07-27 | `facaf5abf` | 68 | "reduce Slug agent token overhead": source anchors and parity examples moved out |
| 2026-08-08 | `c2987dc36` | 85 | Rust-native identity boundary |
| 2026-09-18/19 | `8b043b0e8`, `73aad3fac` | 95 to 98 | Parallel-worker preference |
| 2026-10-05 | `c5b2f077c` | 111 | Allocation discipline |
| 2026-10-10 | `b59c59fcc` | 115 | HEAD content |

Orchestration skill `SKILL.md` line counts:

| Date | Lines |
|---|---|
| 2026-07-22 | 112 |
| 2026-07-23 | 197 |
| 2026-07-23 | 103 ("bound orchestration routing history") |
| 2026-07-24 | 139 |
| 2026-07-27 | 106 to 141 |
| 2026-08-12 | 161 |
| 2026-09-11 | 191 |
| 2026-09-14 | 170 |
| 2026-10-10 | 192 |
| 2026-11-26 | 175 |
| HEAD | 186 |

Layering at HEAD:
1. `AGENTS.md`: always read. Target, non-negotiables, workflow, pointers.
2. `SKILL.md`: read for any plan-following request (`AGENTS.md` lines 48-50).
3. References read on condition: the worker and reviewer templates when delegating or reviewing; `routing-log.md` "only when a recent analogous packet may change an unclear route"; `parity-source-anchors.md` "only when the packet touches one of its listed surfaces".
4. The authoring guide, "before creating or materially revising a packet".
5. `docs/developers/dice.md`, before editing DICE keys or locks.
6. The current packet manifest, the active contract.
7. Stage plans, "only for a reserved decision or unresolved contradiction" (`SKILL.md` lines 19-21).
8. Launcher prompts in `thoughts/shared/prompts/`, each under 26 lines, which only point at the above.

How it is kept small: by moving content to conditional files, script-enforced caps (routing log), and explicit "do not repeat" rules ("This is the authoritative authoring checklist; role prompts consume the resulting packet, not another copy of this list", guide lines 21-23; "workers need not reread the guide", `SKILL.md` lines 65-66).

What still accretes: user clarifications (test time limits, parallelism, usage headroom) are appended as prose with their history ("the historical 12/15-second test ceilings no longer apply", `SKILL.md` lines 98-99) rather than replaced. Validation-environment rules grew in Dec.

V1 instruction set: `.claude/CLAUDE.md` (314 lines in the initial commit, a Buck2-derived overview), 27 commands and 6 agents vendored from the HumanLayer set (`ralph_plan.md` "read the task file at `agent/tasks/active/TASK-XXXX.md`"). All were deleted on 2026-06-29.

## What the human reads and what is trusted
- Read by the human (Inferred from structure, since there are no PR reviews or issue comments): the canonical plan's Live Status and the current packet, and the commit stream with its receipt bodies. Human steering shows up as recorded "user" decisions in instructions:
  - "The user favors faster progress over modest token savings" (`AGENTS.md` line 64)
  - "The user clarified that 12 seconds was a guideline" (`SKILL.md` line 98)
  - "User instructions and session authorization take precedence over packet-local stops" (`SKILL.md` lines 93-94)
- Commits under the human's own name in V2 are mostly instruction and plan steering (for example `3e2147932`, `09be5c36d`, `8b043b0e8`, `73aad3fac`). Inferred: these may themselves be agent-authored from the human's machine; the identity cannot separate them.
- Trusted without human reading: code diffs. They are gated by Bazel oracle comparisons, model reviewers (ACCEPT/REVISE/REPLAN), test-preflight checks and JSON receipts. The 2 GitHub PRs were merged with failing checks and no reviews (https://github.com/ZeromatterOSS/slug/pull/1, https://github.com/ZeromatterOSS/slug/pull/2).
- Explicitly not trusted: an agent summary ("do not accept its summary alone", `fc957a65a`), test counts and hashes as proof of semantics (`design-reviewer.md`), zero-test runs, and donor implementations as oracle ("Donor output vectors are regression candidates, not acceptance authority", guide lines 100-102).

## How practices changed over time
- 2026-01-21: Initial commit vendors HumanLayer-style `.claude/` commands and agents, `agent/tasks/` (never used), `.claude/CLAUDE.md`, and the January roadmap `thoughts/shared/plans/2026-01-21-...md` (`78f4e300c`, `8f395746c`).
- 2026-01 to 2026-06: V1 numbered subplans grow to 64 (96 files). Roadmap with status words, "Current Blockers / Next Work", dependency map, "Plan Hygiene Rules", "Unowned Parity Gaps" (`e218054d4` roadmap lines 245-316).
- 2026-04-17: AGENTS.md first appears (`d00cc194e`).
- 2026-05-12: Project renamed from "kuro" to "slug" (`9c2a8550f`). Codex Cloud PR #1 merged (de-slop plan); PR #2 (helper refactor) followed on 2026-05-14.
- 2026-05-29: Claude workflow scripts for the Plan 61 burn-down, with auto-implement limits and a "2-consecutive-no-shrink halt rule" (`18425ae2f`).
- 2026-06-08 to 06-12: Opus review rounds on Plan 62. Plan 64 created for status drift and implementation-review remediation (`a00217ced`). DICE lock rule added to AGENTS.md (`0a89a105f`), then moved to `dice.md` (`4fc8bcb98`).
- 2026-06-26: V2 clean-restart plan (`c4e73a5f9`). V1 frozen at `e218054d4`.
- 2026-06-29: `.claude/`, V1 plans, V1 CI and V1 code removed from the root. Codex skill `slug-buck2-utility-reuse` added (`62d63209e`).
- 2026-07-22: Cost-aware Codex orchestration skill and routing log (`fc957a65a`). Direction Reset written into the plan.
- 2026-07-23: Live Status table, worker and reviewer templates, root orchestrator prompt (`830fd718f`). Routing history split into monthly files (`b06a9102a`).
- 2026-07-27: `current-packet.md` compact manifest created (`18f4b2db4`). AGENTS.md and skill trimmed for tokens (`dbaa93e5a`, `0e9c991d3`, `facaf5abf`).
- 2026-08: Peak churn, 1,509 commits and about 1,063 packets. Plan and stage files balloon. Replan surge (107).
- 2026-08-12: Plan-authoring guide and Zabel adoption roadmap (`fb0d6bd48`).
- 2026-09-11: Big compaction with the `plan-history.md` index. `v2_plan_status.py`, `v2_test_preflight.py`, bootstrap readiness matrix. Model routing dropped. REPLAN narrowed (`3e2147932`).
- 2026-09-14: Packet scope tightened; design checkpoint inside the implementation packet (`09be5c36d`).
- 2026-09-18/19: Parallel workers raised to three (`8b043b0e8`, `73aad3fac`).
- 2026-09-21: First JSON receipt files (`245f67b63`). From Oct, receipts dominate `thoughts/` growth.
- 2026-10-05 / 10-09: Second and third compactions (`217a72d69`, `139b561b5`).
- 2026-10-07 to 10-18: Commits under author "Codex" (179). Packets WP-7-307 to WP-7-360 opened in two days (2026-10-10/11).
- 2026-11-07: WP-7-425 opens. One packet runs for over a month.
- 2026-11-26: Routing-log budget enforced by script. Packet plans compacted (`2ab04ca8c`). Later compactions pin history with GitHub permalinks inside the manifest (`cec8f300c`, 2026-12-06).
- 2026-11-27/28: `review/wp425-*` branches pushed to GitHub to preserve unaccepted proofs.
- 2026-12-01 to 12-08: Validation scratch-slot rules added to the skill.

## Tried and abandoned
1. HumanLayer-style Claude Code command set (research_codebase, create_plan, implement_plan, ralph_*, handoffs) and six subagents.
   - Introduced: 2026-01-21 (`78f4e300c`). Dropped: 2026-06-29 (`62d63209e`).
   - Replaced by the Codex skill `.codex/skills/slug-agent-orchestration` (2026-07-22).
   - Reason: none stated. Inferred: the switch from Claude Code to Codex at the V2 restart. The Claude trailers stop after June.
2. `agent/tasks/` ticket queue.
   - Introduced 2026-01-21; never used (only `.gitkeep` and `_counter.txt`, touched only by the add and delete commits). Deleted 2026-06-29.
   - Replaced by plan-file packets.
3. Numbered V1 subplans with a roadmap status column, plus history companions (`61-true-dice-bzlmod-history.md`, 298 KB) and review-round files (`62-opus-review-round*.md`).
   - Introduced Jan to Jun 2026. Archived at the restart (`62d63209e`).
   - Replaced by one canonical plan, stage owner plans and a single active manifest.
   - Stated reason: status drift (Plan 64 Finding A) and the V1 architecture (`c4e73a5f9` "Operating Decision").
4. Claude workflow scripts for autonomous burn-down (`.claude/workflows/plan61-*.js`).
   - Introduced 2026-05-29. Deleted 2026-06-29. `MAX_AUTO = 0` in the checked-in version: auto-implementation was configured off.
5. Cost-aware model routing (Terra/Sol by complexity, with token/cost recording).
   - Introduced 2026-07-22. Dropped 2026-09-11 (`3e2147932`).
   - Replaced by "Use the user's selected model".
   - Inferred reason: costs were never exposed (713 of 802 archived routing rows say "not exposed"), and the user later prioritised throughput.
6. Append-only routing log with full interaction rows.
   - Introduced 2026-07-22. It reached 153 KB by 2026-08-26.
   - Replaced by monthly archives (frozen 2026-09-18) and then a capped 20-row log enforced by script (2026-11-26).
7. Separate design packets for every boundary decision.
   - Heavy use in Jul and Aug (285 design commits in Aug). Narrowed 2026-09-14: "a separate design packet is useful only when an unresolved choice prevents an implementable contract" (guide lines 178-180).
8. "Active evidence" companion files per stage (`05-bzlmod-checkpoint-evidence-3.md`, up to 19,819 lines).
   - Introduced 2026-07-25. Frozen as stubs 2026-09-11. Now forbidden by the guide (lines 146-149).
9. `plan-history.md` as the single archive index.
   - Introduced 2026-09-11. Not updated since 2026-10-18.
   - Replaced in later compactions by inline GitHub permalinks to pinned line ranges in `current-packet.md` "Evidence and history".
10. Hard per-test time ceilings (12 s / 15 s, a 60-second preparation cap).
    - Relaxed by user clarification on 2026-09-17 (`00d26ee7b` "Apply clarified test runtime guidance"). The current text is in `SKILL.md` lines 95-104.
11. CI (GitHub Actions: build-and-test, a Plan 34 REAPI workflow).
    - Removed 2026-06-29 with V1. Not reinstated ("CI not admitted", plan line 25).

## Claims versus evidence
- README: "The canonical roadmap is the V2 clean restart plan". Backed: the AGENTS.md, skill, prompts and checker all point to it.
- README: "The V1 implementation is preserved by the `slug-v1-archive` tag and `v1-archive` branch". Not backed on GitHub: no tags, no such branch (`git ls-remote origin`). V1_ARCHIVE says "reverified locally". The commit is reachable as an ancestor of main.
- Author says (README): "in large part an exercise in experimenting with agentic programming". Backed by trailers (V1), "Codex" authorship, `.codex/` skills and the `/goal` workflow (V2).
- Plan: "Historical evidence is indexed in plan-history.md and never selects work". Partly backed: plan-history exists, but the later compactions bypass it (see P8 drift 4).
- Guide: "Keep canonical Live Status to a milestone table, current packet link and short ready/blocked queue". Backed at HEAD (150 lines). Violated repeatedly between compactions (8,106 lines on 2026-09-10).
- Guide: "a touched production file above 2,000 lines" is a review trigger. 44 non-test production Rust files under `app/` exceed 2,000 lines, the largest being `slug_bzlmod_v2/src/source_preparation.rs` at 19,499 lines (`git grep -I -c '' $H -- 'app/*.rs'`, excluding test paths). Inferred: the trigger is not stopping growth, and the guide says triggers are "not automatic rewrite orders".
- Scout note: "touched by about 92% of recent commits". Verified for Sep (402 of 438 commits touch the canonical plan) and Oct (355 of 376). But in Nov (123 of 615) and Dec (55 of 566) the canonical plan is touched far less, and `current-packet.md` took over (436 of 615 and 508 of 566). Commits touching anything under `thoughts/shared/plans` are 91% in Nov (563 of 617) and 92% in Dec (519 of 564) (`git log --since --until -- thoughts/shared/plans | wc -l`, by committer date).
- Scout note: `scripts/v2_plan_status.py` is a "status checker". It checks only the packet-ID match and the routing-log caps (63 lines). It does not compute milestone status.

## Costs, limits, and what does not transfer
- Suits: a single owner with an external, executable oracle (Bazel) and very high agent throughput (up to 185 commits a day). Here the human steers by editing a short plan and recording decisions, and trusts gates rather than reading diffs.
- Costs:
  - Planning overhead dominated at peak: 67% docs-only commits in Aug.
  - Documents balloon between compactions; at least 4 major compactions of the canonical plan in 3 months.
  - 13 MB of uncompacted JSON receipts.
  - The scheduling surface turned into a dense lab notebook that a human cannot skim (`current-packet.md` "Current result").
- Limits:
  - With no CI and no PRs, every gate depends on the same agent host.
  - Local-only refs (archive tag, `review/output-conflict-r2`) are cited as durable but are not public.
  - The readiness matrix is hand-maintained and admits it may be stale.
- Does not transfer:
  - The Bazel-as-oracle trust model needs a reference implementation to compare against. Most products lack one.
  - A one-active-packet regime fits one owner and one integration branch, not a team with parallel features.
  - The full restart (V1 to V2) is affordable only in a research project "with no stability or migration obligation" (`AGENTS.md` lines 41-42).

## Notable excerpts
- "This plan owns milestone priority and acceptance state. The current packet owns the one active contract; stage plans own subsystem invariants and future acceptance gates ... Historical evidence is indexed in plan-history.md and never selects work." (`2026-06-26-slug-v2-clean-restart.md` lines 5-11)
- "Progress is demonstrated by a vertical Bazel-shaped build, not by independent identity, parser, DICE-shaped, action, or REAPI data models." (same file, lines 93-94)
- "Keep exactly one explicit `Packet: WP-...` line in both canonical and manifest; run `python3 scripts/v2_plan_status.py` after changes. Move completed chronology to Git history with a pinned commit/path and a compact topic index. Do not open an endlessly growing 'active evidence' companion." (`slug-v2-plan-authoring-guide.md` lines 144-147)
- "A temporary bridge or fallback names the violated invariant, exact deletion condition, owning future packet, and regression that prevents it from becoming permanent." (same file, lines 76-78)
- "Original text remains in immutable Git commit `c5e7414d7`, an ancestor of main. Historical words such as current, next, stop and authorized refer only to their original packet." (`plan-history.md` lines 8-10)
- "Review the actual change and discriminating evidence for each material invariant; line counts, hashes, and a passing test count do not establish semantics." (`SKILL.md` lines 86-87)
- "Route each bounded packet to the least-cost model likely to complete it once." (`fc957a65a:.codex/skills/slug-agent-orchestration/SKILL.md` line 9, later dropped)
- "Allow bounded invocation and implementation recovery within a packet; reserve replanning for actual design or prerequisite decisions." (`3e2147932` commit body)
- "Finding A: Plan Status Drift Hides Open Work ... Main roadmap still marks Plan 62 as `[ ] Proposed`, while Plan 62 says `Status: In Progress`." (`e218054d4:.../64-plan62-implementation-review-remediation.md`)
- "Document the hard invariant (with the materialization-lock self-deadlock as the worked example) so future agents don't reintroduce a lock held across an .await that re-enters DICE." (`0a89a105f` body)

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Canonical plan with milestone Live Status table | P1, P11 | 2026-07-23 | in use | `830fd718f`; plan lines 13-28 |
| One active packet with a single `Packet:` line, mirrored and machine-checked | P1, P9 | 2026-07-27 (manifest), 2026-09-11 (checker) | in use | `18f4b2db4`; `scripts/v2_plan_status.py` |
| Finite readiness matrix (obligation, status, owner, exit evidence) | P1, P7 | 2026-09-11 | in use | `bootstrap-readiness.md` lines 266-307 |
| Exact / Slug-native / unsupported-deferred classification per change | P3, P7, P10 | 2026-07 | in use | `AGENTS.md` lines 7-10 |
| Fallback ledger (four required fields) | P3 | 2026-08-12 | in use (rarely cited) | guide lines 75-79 |
| Non-negotiables and dated direction resets in the plan | P6, P7 | 2026-06-26 / 2026-07-22 | in use (resets summarised) | plan lines 74-105; `c5e7414d7` lines 6704-6750 |
| Compaction into git-pinned archives with topic/line index | P11, P12, P8 | 2026-09-11 | changed (index replaced by inline permalinks) | `3e2147932`; `plan-history.md`; `cec8f300c` |
| `thoughts/` path allowlist in the archive guard | P12 | 2026-06/07 | in use (admits all of subplans/**) | `scripts/v2_archive_status.sh` |
| Move specialised rules out of AGENTS.md to on-demand docs | P4 | 2026-06-12 | in use | `4fc8bcb98`; `dice.md` lines 6-8 |
| Script-enforced size cap on the routing log | P4, P12 | 2026-11-26 | in use | `2ab04ca8c`; `v2_plan_status.py` lines 14-40 |
| Root/worker/reviewer roles with templates; workers get allowlisted files | P9, P10 | 2026-07-23 | in use | `SKILL.md`; `implementation-worker.md` |
| Independent model review with ACCEPT/REVISE/REPLAN | P10, P6 | 2026-07-23 | in use | `design-reviewer.md` |
| Bazel 9.2 oracle fixtures with provenance | P10, P2, P8 | 2026-06-26 | in use (152 fixtures) | `tests/v2_oracle/fixtures/*/fixture.toml` |
| Test-selection preflight (zero tests never prove a gate) | P10 | 2026-09-11 | in use | `scripts/v2_test_preflight.py`; `SKILL.md` lines 155-156 |
| JSON validation receipts per packet step | P10, P1 | 2026-09-21 | in use, growing (795) | `245f67b63`; `wp1225-*.json` |
| Review branches preserving unaccepted candidates | P10, P2 | 2026-09 (local), 2026-11-27 (pushed) | in use | `review/wp425-*`; `plan-history.md` lines 88-101 |
| Rejected-experiment ledger / "Retire" commits | P2 | 2026-08-12 | in use | guide lines 168-170; 24 "Retire" commits |
| Cost-aware model routing table | Other: cost | 2026-07-22 | abandoned 2026-09-11 | `fc957a65a`; `3e2147932` |
| Separate design packets per boundary | P9 | 2026-07 | changed 2026-09-14 (checkpoint inside packet) | `09be5c36d` |
| V1 roadmap status words and "Unowned Parity Gaps" | P1, P3 | 2026-01 to 2026-06 | abandoned at restart | `e218054d4` roadmap lines 280-316 |
| HumanLayer `.claude` commands, subagents, `agent/tasks` | P9, P11 | 2026-01-21 | abandoned 2026-06-29 | `78f4e300c`; `62d63209e` |
| Claude workflow burn-down scripts | P9 | 2026-05-29 | abandoned 2026-06-29 | `18425ae2f` |
| Cross-model review round files (Opus reviewing) | P10 | 2026-06-08 | abandoned with V1 (became reviewer template) | `e218054d4:.../62-opus-review-round1.md` |
| No CI; local validation only | P10 | 2026-06-29 | in use | `62d63209e`; plan line 25 |

## Open questions and thin evidence
- Which V2 commits the human typed versus agents is unknowable from git: three identities, no trailers. Commits under the human's name in Aug and Sep include high-rate packet commits (Walk 1), so they are probably agent sessions on another machine. Inferred, not verified.
- How the human actually monitors progress (which file he reads, how often) is not recorded anywhere. There are no issues, PR discussions or handoff notes in V2.
- "Zabel" (the donor project and the `../zabel` sibling checkout) is not linked publicly in the repository. Its nature (from `fs/observations.zig` references) is inferred to be a Zig implementation.
- Why PR #1's de-slop plan (merged on GitHub 2026-05-12) is absent from main is unclear. Possibly main was rewritten, or the merge was to another base. Only `codex/de-slop-the-repository` holds it.
- Whether the readiness matrix rows are ever closed against fresh evidence: its last commit is 2026-11-27, while WP-7-425 receipts continue to 2026-12-09.
- Receipt JSON growth (about 350 files a month in Oct and Nov) has no compaction policy in the guide. Whether it becomes the next sprawl problem is open.
- Month counts differ slightly between author-date (`--date=format`) and committer-date (`--since/--until`) measurements; both are given with their commands.
