# Dicklesworthstone/beads_viewer

`bv`, a Go terminal UI and "robot" JSON CLI that does graph-aware triage of Beads issue trackers. It is built almost entirely by coding agents and is used to manage its own development.

## Studied

- URL: https://github.com/Dicklesworthstone/beads_viewer
- HEAD studied: `4bd0957a7f173c48fc19a906250ebf790dbc4501`, 2026-12-08 23:03 -0500, "fix(watcher): ignore unchanged CHMOD events to prevent macOS SQLite reload loop (#220)". `origin/master` is the same sha as `origin/main`.
- Clone: blobless partial clone (`--filter=blob:none`, no checkout) at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Dicklesworthstone-beads_viewer`. Files were read with `git show HEAD:<path>`. Blobs were fetched on demand.
- Date of study: 2026-12-09.
- Sources used:
  - The whole git history: 2,527 commits.
  - Every management file listed below, read at HEAD.
  - `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` (4,144 lines). Read in full: lines 1-170, 1286-1330, 1621-1680, 3079-3200 and 3493-4144. The rest was skimmed through its headings.
  - `.beads/issues.jsonl` at HEAD (781 records), analysed with jq.
  - The history of `AGENTS.md` across all 43 non-merge commits that touched it (44 with merges).
  - GitHub: a bulk listing of all 173 issues, all 45 pull requests, 9 labels and 50 releases. I read in full issues #194, #199, #204 and #217 and PR #193. I also fetched metadata for #155, #171, #189 and #191. These were chosen because they show recurrence, deferral and the external-contribution policy, not as a random sample.
- Second source, as the notes asked: `Dicklesworthstone/ultimate_bug_scanner` (blobless clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Dicklesworthstone-ultimate_bug_scanner`, HEAD `80c5efc` 2026-12-08). I read `docs/reports/REALITY_CHECK_2026-09-02.md` (92 lines), the headings of `docs/reports/REALITY_CHECK_2026-09-08.md`, and the top of `docs/planning/TODO.md`.
- Cross-reference: the evidence files `Dicklesworthstone-asupersync.md`, `Dicklesworthstone-frankensqlite.md`, `Dicklesworthstone-mcp_agent_mail_rust.md` and `methods/beads.md` in this worktree.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 552 first-party `.go` files: about 430k lines in total, of which about 246k are `_test.go` and about 184k are non-test. Plus 25 Rust files (the `bv-graph-wasm` crate), 22 JS files (5.5 MB, e.g. `pkg/export/viewer_assets/viewer.js` at 10,869 lines) and a 158 MB vendored `vendor/` tree. 5,243 tracked files. The largest files are `pkg/ui/model.go` (24,044 lines), `cmd/bv/main.go` (16,751) and `cmd/bv/robot_registry.go` (10,072). README.md is 4,841 lines. | `git ls-tree -r HEAD \| awk '$4 ~ /\.go$/ && $4 !~ /^(vendor\|third_party)\// {print $3}' \| git cat-file --batch \| wc -l` (about 552 header lines included); `git ls-tree -r -l HEAD` summed by extension |
| Long-lived | 2025-11-26 (`61ff39dd`, "feat: massive upgrade to v0.1.0 ...") to 2026-12-08. Every one of the 14 calendar months has commits: 139, 833, 207, 74, 43, 16, 139, 57, 7, 167, 469, 29, 342, 5. 50 GitHub releases (v0.1.0 to v0.29.1) and 67 tags. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `gh-axi release list` |
| Mostly model-written | 1,149 of 2,527 commits (45%) carry a `Co-Authored-By:` trailer: Claude Opus 4.5 736, "Claude" 142, Opus 4.6 47+20, Fable 5.1 34, Opus 5.5 32+18, Opus 4.8 32+12, Opus 5 31, Opus 4.7 26, Fable 5 10, Antigravity 7, Grok 2. The trailer share is 70-98% from Dec 2025 to Apr 2026, then falls (Aug 20/167, Nov 25/342, Dec 0/5). The repository itself shows other agents too: AGENTS.md has a "Note for Codex/GPT-5.2"; bead assignees include `Codex`, `Codex-independent-verifier` and Agent-Mail agent names (`LavenderBridge`, `BrownBear`, `BrightBison`, ...); planning docs name their writers ("Agent: CopperHeron (Opus 4.5)"). Inferred: untrailered commits since mid-2026 are mostly Codex or agents running without trailers, not hand-written. A missing trailer does not prove that a human wrote the code. | `git log --format=%B \| grep -iE '^co-authored-by:' ...`; per-month trailer count via `%(trailers:key=Co-Authored-By)`; `AGENTS.md`@HEAD lines 880-905; `jq .assignee .beads/issues.jsonl` |
| One person or tiny team | One human identity under 3 names (Jeffrey Emanuel / Dicklesworthstone / Jeff Emanuel) and 4 email addresses: 1,432 + 1,006 + 89 commits = 100%. Only 1 of 45 PRs was ever merged (#1, by the owner). External PRs are closed and reimplemented. | `git shortlog -sne HEAD`; `gh-axi pr list --state all` |

Verdict: qualifies on all four criteria. It is large (about 184k non-test Go lines plus a comparable amount of test code), long-lived (12.5 months of continuous activity), mostly model-written (trailers on 45% of commits, plus repository-internal signs of Codex and other agents), and run by one person.

## What the project is

- Purpose: "The elegant, keyboard-driven terminal interface for the Beads issue tracker" (`README.md`@HEAD line 7). It also serves as an "AI sidecar". Agents call `--robot-*` flags to get deterministic JSON (triage, plan, insights, priority, forecast and others; 47 robot commands as of the 2026-11-25 reality check, `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` line 27) instead of parsing `.beads/issues.jsonl` themselves (`AGENTS.md`@HEAD "Using bv as an AI sidecar").
- Architecture (`AGENTS.md`@HEAD lines 267-321):
  - `.beads/{beads.db,issues.jsonl}` → `internal/datasource` + `pkg/loader` → graph build.
  - Phase 1 metrics run instantly. Phase 2 (PageRank, betweenness, HITS, eigenvector, cycles) runs asynchronously with size-tiered timeouts.
  - The output is either robot JSON (`cmd/bv`, robot registry) or the bubbletea TUI (`pkg/ui`).
  - Static-site export: an SQLite FTS5 bundle plus a WASM graph engine in `bv-graph-wasm`.
  - Packages: `pkg/{analysis,correlation,search,export,recipe,drift,agents,cass,workspace,watcher,updater,...}` and `internal/{datasource,docgen,env}`.
- Distribution: Homebrew, Scoop, Nix flake, install.sh/ps1, GoReleaser (`README.md`@HEAD lines 33-60; `.goreleaser.yaml`).
- It eats its own cooking. The repository's own `.beads/` tracker (781 issues) is the project's task list. `bv` itself is run on that tracker during planning: the 2026-11-25 reality check found a live priority bug by running `bv --robot-priority` on its own graph (`REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 40, 149).
- It also writes instructions into other projects. `pkg/agents` injects a versioned "bv-agent-instructions-v8" blurb into other repositories' AGENTS.md files (`pkg/agents/blurb.go`@HEAD lines 13-30). This repo's own AGENTS.md carries that block (lines 914-1038).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `AGENTS.md` | Rules, toolchain, project map, tool docs, landing-the-plane steps, the bv blurb | 1,038 lines | 2025-11-26 `61ff39dd` (39 lines) | 2026-11-21 `6952a1fb` | Agents (commits co-authored by Claude); the human's voice in RULE 0/1 and the Codex note | Yes, 43 commits |
| Suite-wide rules (outside repo) | `/data/projects/AGENTS.md` (referenced, not tracked) | "Named Reward-Hacking Patterns", "Work-Graph Discipline" | n/a | referenced from 2026-09-22 `18afafae` | n/a | owner | Unknown (not in repo) |
| Claude skill | `SKILL.md` | Front-matter skill describing bv for Claude Code | 315 lines | 2026-01-13 `3d393e05` | 2026-11-28 | agents | Yes, 19 commits |
| Generated agent blurb | `pkg/agents/blurb.go` (`BlurbVersion = 8`) and the block in AGENTS.md | Versioned instructions bv injects into other repositories | ~120 lines of the blurb | 2025-12 | 2026-11 | agents | Yes; `TestDocsParity_RepoAgentsMDHasCurrentBlurb` |
| Reality-check bridge plan | `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` | Vision checklist (42, later 43 goals), gap list, bridge plan, bead map, dated rescorings; new sections are prepended | 4,144 lines (531 → 1,067 → 2,839 → 3,265 → 3,721 → 3,980 → 4,144) | 2026-09-01 `5002eb51` | 2026-11-28 `566261f7` | agents (first commit co-authored by "Antigravity") | Yes, 77 commits (60 in Sep, 1 in Oct, 16 in Nov) |
| Issue tracker | `.beads/issues.jsonl` (+ `beads.db`, ignored) | Task graph: 781 issues (774 closed, 5 open, 2 blocked); 57 epics, 610 tasks, 73 bugs | `issues.jsonl` 3.8 MB; 4 tracked jsonl files, 5.6 MB in total (`git ls-tree -r -l HEAD .beads`) | 2025-11-27 | 2026-11 | agents via `bd`/`br` | Episodic: `.beads` commits per month were 591 (Dec 2025), 67, 24, 6, 0, 3, 0, 1, 19, 223 (Sep 2026), 1, 29 |
| Beads sidecars | `.beads/{sprints,sync_base,correlation_feedback}.jsonl`, `feedback.json`, `tree-state.json` | Product state for bv features, plus a br sync base | small | 2025-12 to 2026-03 | 2026-09-22 | tools | Partly. The sidecars caused a bug: Gap 1 of the Sep 1 plan |
| Optimisation loop log | `.skill-loop-progress.md` | Pass-by-pass log of `extreme-software-optimization` skill campaigns (June, Aug 23, Aug 24) with "anti-ceremony and honesty audit" sections | 2,010 lines | 2026-06-06 `1f79f30b` | 2026-08-24 | agents | Dormant since 2026-08-24 |
| Perf ledgers | `tests/artifacts/perf/{HYPOTHESIS_LEDGER.md,HOTSPOT_TABLE.md,baseline.json,golden/*.json,pages_load.json,robot_wall.json,toon_vs_json.md}` | Falsifiable perf hypotheses, recorded baselines, golden robot outputs | 244 / 1,001 lines etc. | 2026-06-06 and 2026-09-02 | `pages_load.json` 2026-11-28 | agents | Ledgers dormant since Aug; `pages_load.json` re-recorded 3 times |
| Changelog | `CHANGELOG.md` | Version-by-version notes with explicit "scope window" commit ranges; "Unreleased" section | 2,444 lines | 2026-03-21 `bbccfb19` | 2026-12-03 | agents | Yes, 113 commits |
| Changelog research | `CHANGELOG_RESEARCH.md` | Evidence notes for the changelog skill (`changelog-md-workmanship`) | 1,241 lines | 2026-09-07 | 2026-09-16 | agents | Dormant |
| Upgrade logs | `UPGRADE_LOG.md` (root, 933 lines) and `docs/planning/UPGRADE_LOG.md` (48 lines); `claude-upgrade-progress.json` | Dependency-update campaigns | see left | root re-created 2026-05-14 `483db1e3` after the original was moved on 2026-04-27 | 2026-09-12 / 2026-11-25 | agents | Two files with the same name: duplication |
| Release process | `docs/RELEASING.md`; `scripts/release_gate.sh` (968 lines) | 10-11-stage gate (gofmt, vet, race tests, e2e, docs parity, action pins, vendor hashes, robot smoke, bench compare, govulncheck); per-release verification records | 564 lines | 2026-09-02 | 2026-11-25 | agents | Yes, 38 commits |
| CI definitions | `.github/workflows/*.yml` (7 files) | Kept only "as input for local DSR/act execution. GitHub Actions stays disabled." (`ci.yml` line 3) | 31-172 lines | 2025-11 | 2026-11-20 | agents | Files kept; execution moved to DSR |
| Docs-vs-code tests | `tests/e2e/docs_parity_test.go`; `internal/docgen` → `docs/generated/{flags,env,keys,alerts,presets,recipes,sort_modes}.md`, `constants.json` | Fail the build when README, AGENTS, SKILL or CHANGELOG disagree with code | 2,873 lines, 30 tests | 2026-09-02 `ef576798` | 2026-11 | agents | Yes, 24 commits |
| Robot smoke | `scripts/robot_smoke.sh` | Runs every registered robot command (47/47) | — | 2026-09-02 | 2026-11 | agents | Yes |
| Historical plans | `docs/planning/*` (11 files), `docs/*-feature-plan.md`, `docs/complementary-features-analysis.md` | Old plans, including paired GPT and OPUS performance plans and the original prompt log | 55-2,038 lines each | 2025-11 to 2026-01 | status banners added 2026-09-02 `fa67c048` | agents | Frozen with "Status: historical" banners |
| Original intent | `docs/planning/CLEANED_UP_PROMPTS_USED_TO_CREATE_PROJECT.md` | The owner's prompt sequence plus "GEMINI 3 IDEAS" and "GPT-5 CODEX IDEAS" brainstorms | 1,118 lines | 2025-11-27 | 2026-04-27 (moved) | owner prompts | Frozen |
| Swarm tool residue | `.ntm/logs/*.log`, `.ntm/pids/*`, `.ntm/rate_limits.json` | Logs from the owner's agent-session manager (agent mail, br daemon, cass memory) | 8-54 lines | 2026-03-22 `eff53f51` | 2026-03-22 | tool | Accidentally tracked (Inferred) |
| GitHub issues | 173 issues, 45 PRs, 9 default labels | External bug reports; no labels in use | — | — | — | outside users plus the owner | Yes; the owner answers with a fix commit sha |

## How work flows

Sizing and hand-out:
- Work is a bead with a priority (P0-P4), an `estimated_minutes`, an acceptance list, and dependency edges.
- Of the 240 beads created since 2026-09-01, 85 carry an `estimated_minutes`; their mean is 156 minutes (55 if the 155 beads without an estimate are counted as zero; `jq .estimated_minutes`). The 2026-11-25 completeness audit states non-epic estimates of 90-180 minutes (`REALITY_CHECK_BRIDGE_PLAN...` line 152).
- Reality-check work is cut into implementation and proof pairs: "4 cohesive implementation + independent companion proof pairs (`WS-24`..`WS-27` ...), 8 new beads total" (line 118). 40 beads carry the `proof` label and 48 carry `implementation`.
- Pairs are planned for "zero file overlap" so that parallel agents do not collide ("exact disjoint `viewer.js` seams", line 151).
- Agents pick work with `bv --robot-triage`, verify with `br show/ready`, claim with `br update <id> --claim`, close, then `br sync --flush-only` (`AGENTS.md`@HEAD lines 1018-1025).
- Hand-off at session end is "Landing the Plane": file issues for remaining work, run gates, update status, sync beads, hand off (`AGENTS.md`@HEAD lines 874-890).

Doing and review:
- There is no PR review.
  - Agents commit straight to `main` (31 merge commits in 2,527).
  - External PRs are not merged. Author says (PR #193 comment, 2026-08-22): "Per project policy I don't merge outside PRs (I have Claude review them via `gh` and implement independently)". https://github.com/Dicklesworthstone/beads_viewer/pull/193
  - The repository backs this: 44 of 45 PRs are closed unmerged, and the fix landed as `ef9b8ef`/`767263b`/`cbbb8b9`/`b9fc0df`.
- Verification comes from gates instead of review:
  - `scripts/release_gate.sh`, run locally or through the owner's DSR. GitHub Actions is forbidden: "GitHub Actions must NEVER be used for ANY purpose in this project" (`AGENTS.md`@HEAD line 3; added 2026-11-01 `cee4e614`).
  - Docs-parity tests.
  - Robot smoke.
  - "independent verifier" agents: bead assignees `Codex-independent-verifier` and `ui_readiness-independent`; "Profile-reopen independent verifier" in `.skill-loop-progress.md` line 729.
- 204 commit subjects carry `[skip ci]`.

Unit of work 1: the 2026-09 reality check (plan → beads → code → rescore → release).
1. Intent and audit. `5002eb51` (2026-09-01 22:57, co-authored by Antigravity) adds the bridge plan. It records 5 critical, 16 major and 18 minor gaps, "0 had bead coverage when found", 541/541 beads closed (`REALITY_CHECK...` lines 3493-3500). It also sets the cross-cutting decisions D1-D5 (lines 3508-3557).
2. Each gap is written with:
   - a status transition ("PARTIAL → WORKING");
   - "Vision goals served";
   - the current state with file:line;
   - the target state;
   - checkbox "Success criteria" naming specific tests;
   - "Would existing beads close it?"
   - a complexity size (lines 3563-3582).
3. Tracker repair first. Gap 3: `br` refused the stale DB with "SCHEMA_MISMATCH expected 17, found 0". The DB was rebuilt from a normalised JSONL, and the old DB was renamed aside, not deleted (lines 3603-3625).
4. Beads. 70 beads were created on 2026-09-02 (9 epics, 61 tasks, 93 edges, label `reality-check-2026-09` plus a `ws-*` label) and mapped plan-key → bead in a table (lines 3956-3957, 4028-4094). Each epic description has "Vision goals served" and "Done when", e.g. `bv-3n9s`: "All child tasks closed; `tests/e2e/robot_scoping_test.go` passes for every registered command ..." (`.beads/issues.jsonl`@HEAD).
5. Code. `cf4b0817` (2026-09-02 00:31) "feat(core): complete robot envelope (D1), correlation strategies (Gap 8), and recipe engine (Gap 13)" cites the gap and bead ids in its body. 104 commits are author-dated 09-01 to 09-04 (`git log --format=%ad --date=short`).
6. Rescore. Section 9 "Re-score 2026-09-02" (lines 4098-4144) gives every gap a status and names the test or open bead that owns it. Three items remained open: F1 (table generation, "a maintainer call recorded on the bead"), G3 and G4, plus their two epics (line 4144).
7. Release. v0.23.0 on 2026-09-04: "Reality Check hardening sweep, 10-stage release gate, ..." (`CHANGELOG.md`@HEAD line 37). The changelog has a section "Reality check 2026-09 (bridge plan ...)" (line 1276).
8. Follow-up. Two days later the 2026-09-04 reassessment found that "Several closed tasks delivered narrower results than their titles or acceptance criteria; zero remaining tasks did not mean zero remaining work" (lines 3108-3110). It opened new epics `bv-apal` and `bv-oonu` and a final bead `bv-oonu.11`. That bead is still open at HEAD with 79 dependencies (78 `blocks` plus one parent-child).

Unit of work 2: an external bug (#217).
1. A user reports the "Priority Hint" line flashing on v0.28/0.29.
2. The owner's account replies with the root cause, a reproduction, the fix commit `63287b74` with regression test `TestReloadKeepsPriorityHintUntilPhase2`, a follow-up commit `9db3cf1c`, and then "shipped in v0.29.1". https://github.com/Dicklesworthstone/beads_viewer/issues/217
3. Inferred from tone and structure: the replies are model-written and posted under the owner's account. No bead was created for this one. GitHub issues and beads run as separate channels: only 16 beads mention a GitHub issue number in #150-#229.

## Findings by problem

### P1 Cannot tell what is done

What they do:
- (a) The Beads graph gives counts. Every reality check opens with a tracker baseline, e.g. "773 total issues (766 closed, 5 open, 2 blocked ..., 0 ready, 0 cycles)" (`REALITY_CHECK...` line 21).
- (b) The "vision checklist" scores every accepted product goal WORKING, PARTIAL, UNPROVEN or STUB against fresh evidence (tests run, live commands), with file:line and the owning bead.
- (c) Each check answers five fixed questions: what works, what does not, what blocks, "would completing the existing beads get us to the vision?", and which goals had no bead (`NO_BEAD`) (lines 46-64, 3090-3115).
- (d) The check separates three code states: "Shipped binary ... Committed HEAD ... Uncommitted working tree" (lines 17-20).

Evidence that closed tasks do not mean done:
- On 2026-09-04: "There were no open beads. Several closed tasks delivered narrower results than their titles ... zero remaining tasks did not mean zero remaining work" (lines 3108-3110).
- The 09-01 baseline was "541/541 beads closed, 0 open" and still had 39 gaps (lines 3496-3497).
- An explicit rule against inferring progress from issue counts: "No percentage of product completion is inferred from issue counts" (line 3115).

The answer it gives is not stable. My tally of the "Status" column across the 43-goal rescore tables:

| Rescore | WORKING | PARTIAL | UNPROVEN |
|---|---|---|---|
| 09-04 | 25 | 13 | 4 |
| 09-06 | 33 | 10 | 0 |
| 09-08 (as written at `5003be9d`) | 34 | 9 | 0 |
| 10-13 (the 09-08 section's table rewritten in place, "Updated 2026-10-13") | 39 | 4 | 0 |
| 11-12 | 12 | 31 | 0 |
| 11-13/15 (post-execution) | 41 | 2 | 0 |
| 11-19/20 | 4 | 39 | 0 |
| 11-25 | 32 | 11 | 0 |

(Command: `sed -n <range>p rc.md | grep -E '^\| [0-9]+ \|' | awk -F'|' '{print $4}'`, per section.)

The rule behind the swings is "Fresh negative evidence overrides prior `Working` classifications per project rule" (lines 68, 231). Inferred: each new adversarial audit finds at least one defect in most rows, so the "where we stand" picture swings from 41/43 to 4/43 within a week. The swings reflect how hard the auditor looked more than how far the product moved. The checklist is reliable on what is broken and weak on overall progress.

Cost: the plan is 4,144 lines; reading the latest section alone takes about 170 lines of dense prose. Where it breaks: there is no compact current dashboard, only the newest prepended section.

### P2 A fix keeps coming back

What they do:
- Structural "choke-point" fixes instead of point patches. Phase 4 "Ambition round 1" of every check asks for them: "Structural choke-points over point patches" (line 129); "From point-fixes to four structural choke-points" (line 457).
- Metamorphic and differential tests with planted mutants (MR-1..MR-13; lines 137-141).
- Pre-fix negative controls ("+ pre-fix negative control", line 7).
- A rule that "a self-speedup is MAINTENANCE, not a win" and "never weaken a gate to land a change" (`AGENTS.md`@HEAD lines 33-37).

The problem shows in the repository:
- Data-source discovery broke four times:
  - #155 (2026-05-17): the watcher targets the wrong file.
  - #171 (2026-06-20): History follows the wrong file.
  - #194 (2026-08-23): a sidecar was picked up; the reporter withdrew it as specific to their fork.
  - Gap 1 on 2026-09-01: "The June skill-loop fix ('BUG-D1') only stopped sprints.jsonl from winning, not the warning" (line 3566). That ended in decision D2, "Discovery allowlist, never a denylist" (lines 3535-3537).
- Deferred status needed more than one fix:
  - #191 (defer_until, fixed 2026-08-22).
  - #199 (status=deferred leaking into triage, 2026-09-02). The fix: "One status predicate. `isActionableStatus` ... is now applied inside `GetActionableIssues`" (owner comment on https://github.com/Dicklesworthstone/beads_viewer/issues/199).
- Recurring fixes concentrate in a few files: of fix commits, 131 touch `cmd/bv/main.go`, 94 `pkg/ui/model.go` and 50 README (`git log --grep='^fix' --name-only`).
- Regressions are named in the checklist: goal 9 was "Partial (LIVE REGRESSION/BUG)" on 11-25 (line 80). Gap 3 was "REGRESSED → WORKING" (line 3603).
- A size budget was re-recorded three times, and the agent said so openly. Issue #204, filed by the owner's account, refuses to re-record the Pages bundle baseline. Later comments then report that the baseline "has been re-recorded twice since this issue was filed: 9,806,430 to 17,529,729 in 4db2f8dc (2026-09-29), then to 20,600,571 in 6952a1fb" and later a third time in `566261f7`: "Most of the original +75% now sits in the baseline". The issue stays open. https://github.com/Dicklesworthstone/beads_viewer/issues/204

Cost: the same subsystems keep coming back across waves (Waves up to 34 by 2026-11-25).

### P3 Deferred things vanish

What they do:
- (a) "Landing the Plane" step 1: "File issues for remaining work" (`AGENTS.md`@HEAD line 880).
- (b) Each reality check asks "What parts of the vision lacked bead coverage (`NO_BEAD`)?" and files beads for every such gap (lines 63-64, 3956).
- (c) A final "RC final" bead, `bv-oonu.11`, is "deliberately open: writing this plan does not fix the product". It has 79 dependency edges (78 `blocks`, one parent-child) and 5 of the 12 checkboxes in its description are ticked. It was created 2026-09-04 and updated 2026-11-25 (`.beads/issues.jsonl`@HEAD).
- (d) A "Rule 1 Maintainer-Approval Cleanup Table" lists files the agents may not delete; they await a written decision from the human (lines 155-165, 327).
- (e) "Open decisions for the ambition round" (7 items, lines 4018-4026), each later given a recorded disposition, e.g. "Recorded decisions explicitly narrow learned semantic embeddings to hashed keyword vectors (`bv-9hti.3`), scheduling to heuristics (`bv-9hti.5`)" (lines 3133-3137).
- (f) Old brainstorm ideas "retain their recorded scope dispositions; they are not silently counted as implemented or expanded" (lines 1323-1325).

Where it breaks:
- Hardware-blocked items (`bv-oonu.9`, physical darwin/amd64 and linux/arm64) have been blocked since September and hold up a chain of 5 beads (line 11).
- Gap 38 leftovers: `.beads/recovery_20260902T023914Z/` "stays until the maintainer runs the recursive removal" (line 4141). Deferred items that need the human pile up.
- The problem itself showed before the practice: a "31,234-line hardening sweep is stranded on a wip branch" (Gap 5, line 3647). Its resolution partly retired hunks "as superseded".

### P4 The instructions keep growing

What they do: little.

Growth of AGENTS.md (full table in "Instruction files in detail"):
- 39 lines (2025-11-26) → 249 (2025-11-30) → 548 (2025-12-19 rewrite) → 922 (2026-02-14 "latest multi-agent conventions", +569/-325) → 984 (2026-09-03) → 1,014 (2026-09-22) → 1,038 (2026-11-21). That is 26 times the first version.

Countermeasures:
- One layering move: RULE 0.5 (2026-09-22 `18afafae`) points to `/data/projects/AGENTS.md` for the reward-hacking patterns and work-graph discipline, "NOT duplicated below, so they cannot drift out of sync".
- A versioned generated block (`<!-- bv-agent-instructions-v8 -->`) replaces hand-edited blurb text.
- Some AGENTS.md content is tested: `TestAgentsMD_HasRCHTrustBoundary` and `TestDocsParity_RepoAgentsMDHasCurrentBlurb` (`tests/e2e/docs_parity_test.go`@HEAD).

Inferred: most of the length is a template shared across the owner's repositories (docs for agent-mail, br, bv, UBS, RCH, ast-grep, Morph, cass at lines 452-872). Only lines 259-451 are about this project. The file grows mainly when suite-wide conventions are synchronised in.

### P5 Cannot tell which part a change belongs to

What they do:
- The AGENTS.md project-structure map and architecture diagram (lines 267-321).
- Reality-check gaps cite file:line and the vision goals they serve.
- Workstream labels (`ws-*`) on beads.
- Commit scopes (`fix(ui)`, `fix(export)`, `fix(release)`).

Doc drift here: `pkg/xfetch` (added 2026-03-22 `eff53f51`) is missing from the AGENTS.md project map. `git grep -c xfetch HEAD -- AGENTS.md README.md` returns no matches.

Inferred: the "No File Proliferation" rule ("The bar for creating new files is incredibly high", `AGENTS.md`@HEAD lines 134-145) helps concentrate changes in giant files: `pkg/ui/model.go` is 24,044 lines, and `cmd/bv/main.go` grew from 3,855 lines (2025-12-16) to 9,993 (2026-09-09) to 16,751 (HEAD). That makes "which part" harder at file level.

### P6 Decisions do not persist

What they do:
- Named cross-cutting decisions D1-D5 with rationale, referenced by gap id (lines 3508-3557):
  - "D2. Discovery allowlist, never a denylist"
  - "D3. No write-only state: Every persisted store must have a consumer whose effect is proven by a test"
  - "D4. Documentation is tested against code"
- Several are enforced by tests: `TestEnv_NoRawGetenvInProductionCode` and `TestModelUnexportedMethodsUsePointerReceivers` are cited as rules in `AGENTS.md`@HEAD lines 333-337.
- Recorded scope narrowings (semantic search, scheduling, path correlation) are re-asserted in later checks so they are "not silently reinstated" (line 3136).
- Durable policy statements live at the top of AGENTS.md: DSR only, no deletion, main not master.

Where it breaks: there is no separate decision log. Decisions live inside a 4,144-line plan and in AGENTS.md prose.

### P7 The product drifts from the intent

What they do: this is the reality-check practice; see "Intent and status: the hypothesis".
- Intent source: README promises, numbered as 42 testable goals with their README section ("Testable goal and documentation source", lines 3141-3189), plus one missed goal (43, causality) added on 09-06 (line 2526).
- Original prompts are preserved in `docs/planning/CLEANED_UP_PROMPTS_USED_TO_CREATE_PROJECT.md`.

Evidence of drift found:
- On 09-01: "the README, several 'intelligence' subsystems, the data-source layer, and the verification pipeline have drifted from the promise" (line 3502).
- Examples: "Triage feedback never changes triage — STUB" (Gap 6); "Placeholders ship in production robot output" (Gap 9).

### P8 Documents drift from the code

What they do: D4 "Documentation is tested against code" (lines 3543-3553), implemented in four ways.
- (a) `internal/docgen` generates `docs/generated/{flags,env,keys,...}.md`; "`go generate ./...` produces no diff" is a gate check (line 4016).
- (b) `tests/e2e/docs_parity_test.go`: 30 tests, 2,873 lines, e.g. `TestDocsParity_EnvVarsDocumented`, `_RobotCommandsDocumented`, `_KeyBindingsDocumented`, `_ToonAdviceMatchesMeasuredSizes`, `_RobotWallProseMatchesArtifact`.
- (c) A `bv:pending` marker for README claims ahead of code, with a test that fails if any remain: "a new marker means a doc claim landed ahead of its code and must not ship" (`docs_parity_test.go`@HEAD lines 592-600).
- (d) "Status (2026-09-02): historical ..." banners on stale planning docs (`fa67c048`, 8 files; the commit touches 11).

The problem still shows:
- The 11-25 check found "4D contract & cross-doc drift": `README.md:3271` and `SKILL.md:78` omit `remove:from:to`, "contradicting `README.md:3424` & `docs/generated/flags.md:97`"; `CHANGELOG.md` was missing 7 commits (line 44).
- Cost: the parity tests now include wave-specific tests (`TestDocsParity_Wave22_RC_C43_ContractAndArtifactParity`) and assertions that pin changelog headings ("CHANGELOG.md Unreleased section must distinguish Post-516e96aa gap-closure work", lines 1438-1441). Inferred: some of these guard process wording rather than product behaviour.

Checks I made myself:
- TOON size advice is consistent across README line 321, AGENTS line 947, the `cmd/bv/main.go` line 12103 help string and `tests/artifacts/perf/toon_vs_json.md` (2026-09-02: graph 0.93, triage 1.13). It is stale against the 11-25 live measurement "`--robot-graph` `-3%`, `--robot-triage` `+4%`" (plan line 37).
- AGENTS.md "Backwards Compatibility: ... we're in early development with no users" (line 149) contradicts 173 GitHub issues from outside users and Homebrew/Scoop distribution. It is a template line not adapted to this project.
- AGENTS.md "Cobra/pflag" matches go.mod (`spf13/cobra v1.10.2`, `pflag v1.1.0`).
- `origin/master` equals `origin/main`, as AGENTS.md requires.
- The `pkg/xfetch` omission is noted under P5.

### P9 Work is badly sized or handed out

What they do:
- Implementation and proof pairs.
- "zero file overlap" planning between parallel tracks.
- Five "plan-space refinement passes" before execution, including "Programmatic completeness audit ...: 0 missing descriptions, 0 missing acceptance criteria, 0 missing notes, 0 missing non-epic estimates" (line 152).
- Agent identities from MCP Agent Mail.
- File reservations described in AGENTS.md lines 452-504.

The problem shows:
- Concurrent agents in one working tree. AGENTS.md's Codex note: "those are changes created by the potentially dozen of other agents working on the project at the same time ... multiple times PER MINUTE" (lines 888-904).
- Lost work:
  - `ecdea397` (2026-08-31) "fix(build): restore lost recomputeNodeDegrees, repair main compile".
  - `fa67c048` "These edits were verified earlier today but lost to an external 'git reset' to origin/main at 18:12 UTC; re-applied from the saved edit scripts".
  - Three "Sync concurrent agent changes" commits on 2026-01-21.
  - Revert `0cc5f24a` (2026-09-22) of a "beads-sync tracker lane" merge.
  - Stranded wip branch (Gap 5).
- Over-handing by the human: "The operator explicitly overrode the earlier two-zero-pass stopping condition and requires all 50 iterations" (`.skill-loop-progress.md`@HEAD lines 745-752). That run produced passes 40-50 that "changed no production or test source" (line 2002). 9 passes are recorded as "zero change".

### P10 Cannot trust the output

What they do:
- No human code review. Trust comes from:
  - (a) the release gate;
  - (b) separate "proof" beads verified by another agent;
  - (c) honesty audits.
- The "Anti-ceremony and honesty review" in the plan (lines 1621-1675) and in `.skill-loop-progress.md` (lines 425-450) works through a numbered worksheet ("Honesty inventory (current audit; question numbers from the skill worksheet)"). It asks whether tests, validators, goldens or thresholds were weakened, whether a zero-run success was claimed, and whether checked acceptance items overstated coverage.
- In one case it found and corrected exactly that: "9: Yes, existing checked P2 acceptance overstated coverage. Corrected in place by unchecking `.3` items 3/5 and `.4` item 3" (lines 1652-1655).
- The suite-wide "Named Reward-Hacking Patterns" (gate self-weakening, golden regeneration reflex, close-pump abuse, spec-editing as progress, ...) are referenced from `AGENTS.md`@HEAD lines 23-31.
- Claims are bounded: "Proof boundary: ... No deployed, browser, soak, release ... claim" (`.skill-loop-progress.md` lines 448-449).

The problem shows:
- The 09-04 finding of closed tasks that delivered less than their titles.
- 11-19 found 39 of 43 goals PARTIAL one week after 41 of 43 were WORKING.
- The re-recorded size baseline (#204).

Inferred: the human reads verdicts, five-question answers and the maintainer-approval tables, not diffs.

### P11 Overwhelm over time

What they do:
- Episodic campaigns instead of continuous tracking. `.beads` commits come in bursts: Dec 2025 (591), Sep 2026 (223), Nov 2026 (29); there are near-zero months.
- Beads created per month: 39, 450, 52, then none from Feb to Aug 2026, then 135, 7, 98.
- Between campaigns, work is driven by GitHub issues from users and by skill loops (`extreme-software-optimization`, `library-updater`, `changelog-md-workmanship`).
- The reality check is the re-entry point after a gap: each one starts with a "Fresh verification baseline" and the five questions.
- The anti-ceremony review names the risk of over-auditing: "Verdict: DRIFTING if further general auditing displaces implementation" (line 1635). Also: "The audit consumed substantial reading time without shipping a fix" (line 1668).

Cost: the bridge plan reached 4,144 lines. Inferred: the human depends on agents to summarise it.

### P12 Document sprawl

What they do:
- Root clean-up `abadc13f` (2026-04-27) moved 10 root markdown files to `docs/planning/` and dropped binaries.
- "No File Proliferation" rule.
- Status banners on historical docs.
- One plan file that is prepended rather than many dated files. Compare UBS, which uses one file per check in `docs/reports/`.
- Explicit anti-sprawl instructions inside the plan: "Add `docs/planning/BEADS_TRACKER_RECOVERY_2026-09-01.md` notes to this section rather than a new file" (line 3622); "Reuse this existing plan and Beads; no new repository report or framework" (line 1626).

The problem shows:
- `UPGRADE_LOG.md` was re-created at root (`483db1e3`, 2026-05-14) two weeks after the original was moved to `docs/planning/UPGRADE_LOG.md`. Both are maintained (root 933 lines; planning 48 lines, last touched 2026-11-25).
- Root also holds `CHANGELOG_RESEARCH.md`, `claude-upgrade-progress.json`, `.skill-loop-progress.md` and tracked `.ntm/` logs.

### Other: Destructive agent actions

What they do: RULE NUMBER 1, "NO FILE DELETION ... You have a horrible track record of deleting critically important files" (`AGENTS.md`@HEAD lines 41-47). There is also an "Irreversible Git & Filesystem Actions" protocol requiring the exact user text that authorised the command to be recorded (lines 49-57).

Evidence it is followed:
- Every reality check ends with a "Rule 1 Maintainer-Approval Cleanup Table".
- Old DBs are renamed aside ("never deleted").
- "the recursive removal, which the shell guard refuses to agents" (line 4141).
- Only a handful of deletions exist in the whole history (`git log --diff-filter=D`).

Cost: stale artefacts block the release preflight ("6 gitignored `pkg/export/viewer_assets/wasm/*` files ... awaiting Rule-1 written maintainer removal permission", line 39).

No evidence found for: none. All of P1-P12 have some evidence.

## Intent and status: the hypothesis

The hypothesis is found, in a fairly complete form, and it has been run repeatedly.

Wishes are written down:
- The wishes are the README's promises, turned into a numbered "vision checklist". The 09-04 version has 42 rows, each a "Testable goal and documentation source", e.g. "Read current br and legacy JSONL; README 'Generating the JSONL File'" (lines 3141-3189).
- A missed goal (43, "Recorded waits and evidenced causal links") was added on 09-06: "all 42 original rows plus the missed causality goal" (line 2526).
- The original prompts survive in `CLEANED_UP_PROMPTS_USED_TO_CREATE_PROJECT.md`.
- Decisions that narrow the intent are recorded as dispositions, not deletions (lines 3133-3137).

Each wish is investigated for fit:
- Each row gets a status from a fixed vocabulary (WORKING / PARTIAL / UNPROVEN / STUB / WRONG_APPROACH / REGRESSED / NOT_STARTED / NO_BEAD) and evidence with file:line, tests run and live commands.
- Definitions are given: "`WORKING` means a real path with passing tests and relevant local execution ... `UNPROVEN` identifies an unverified promise, not a demonstrated failure" (lines 3143-3146).
- Gaps are written with current state, target state and checkbox success criteria.

Status checklists are produced:
- (a) A gap list with "X → Y" transitions.
- (b) Beads: one epic per workstream with "Vision goals served" and "Done when". 9 `.beads` epics contain "Done when" (jq), all from 2026-09-02.
- (c) A rescore table after execution, with every row naming the test or the open bead that owns it (lines 4098-4144).
- (d) A deliberately open final bead that requires "Rescore all 42 vision checklist rows ... in place. WORKING needs actual evidence; UNPROVEN does not become WORKING through a closing comment" (`bv-oonu.11` description).

How often it ran:
- Assessments are dated 2026-09-01, 09-04, 09-06, 09-08, 10-13, 11-12, 11-19/20 and 11-25. Execution closures were recorded 09-02, 10-14, 11-13/15 and 11-25.
- Beads are labelled per check: `reality-check-2026-09` 75, `-09-04` 44, `-09-08` 2, `-10-13` 2, `-11-12` 22, `-11-16` 8, `-11-19` 12, `-11-25` 8.

How well it worked:
- Strong at turning "all beads closed" into a list of real gaps. Each check found `NO_BEAD` defects that the tracker did not know about.
- The 09-01 check produced D1-D5, the docs-parity suite, the release gate and robot smoke, all still in use.
- Weak points:
  - (1) Volatility: overall status swings with audit depth (see the P1 table).
  - (2) The prose gets denser over time: the November sections are packed with metrics, backticks and exclamation marks ("only `598 KB` below the 25% CI cliff!", line 34).
  - (3) The final acceptance bead has stayed open for three months.
  - (4) The plan is a single growing file. Older sections are kept as "superseded above" (line 3493) and the file has grown about 8 times.
- Inferred: it works as an audit-then-burst cycle run by an external skill ("frozen bead-generation prompt", "frozen Phase 5 checklist", "skill worksheet" are referenced but not in the repository). The same template (bridge plan dated 2026-09-01, five questions, NO_BEAD) appears in sibling repositories (`evidence/Dicklesworthstone-asupersync.md` line 37; `-mcp_agent_mail_rust.md` line 52; `-frankensqlite.md` line 43).

Second source, UBS:
- The same practice is kept as separate dated reports: `docs/reports/REALITY_CHECK_2026-09-02.md` (92 lines) and `REALITY_CHECK_2026-09-08.md` (598 lines, updated through 2026-10-13, with "Preserved historical report — September 8" kept inside it).
- The 09-02 report has a 27-row "Vision checklist" with columns "Promise (source) | Status | Evidence". It uses `NO_BEAD` tags, e.g. "Sub-5-second feedback ... MISSING · NO_BEAD", and measured contradictions such as "README: '3.2s for 50K lines' ... (measured ≈ 730 lines/s)".
- The same five questions, and a closing epic table of 11 bridge epics (A-K).
- Separately, `docs/planning/TODO.md` (955 lines, 45 commits) is a dated checkbox work log that "reference[s] Beads issue IDs so progress stays traceable".
- Difference: UBS keeps one file per check and a separate running TODO. bv prepends everything into one plan and relies on beads for the running list.

## Instruction files in detail

`AGENTS.md` size over time (`git show <c>:AGENTS.md | wc -l`, selected commits):

| Date | Commit | Lines | Event |
|---|---|---|---|
| 2025-11-26 | `61ff39dd` | 39 | first version |
| 2025-11-27 | `0b75bee4` | 130 | README/AI integration guide |
| 2025-11-30 | `ca5dc143` | 249 | docs/config update |
| 2025-12-15 | `fd7f62df` | 276 | "remove Agent Swarm Protocol (out of scope, use mcp_agent_mail)" |
| 2025-12-18 | `5497d8e1` | 380 | hybrid search docs |
| 2025-12-19 | `d695b05d` | 548 | "rewrite AGENTS.md with Go-specific guidance and safety rules" |
| 2026-01-17 | `df80ccd7` | 657 | |
| 2026-01-21 | `6820811a` | 678 | |
| 2026-02-14 | `ae99fb77` | 922 | "latest multi-agent conventions" (+569/-325; RULE 0, RULE 1, irreversible-actions, main-not-master, no script changes, no file proliferation, no backwards compatibility) |
| 2026-08-21 | `0c0cea7e` | 950 | user-agent rule |
| 2026-09-02 | `312550f3` | 983 | after reality check |
| 2026-09-22 | `18afafae` | 1,014 | RULE 0.5 suite-wide pointer |
| 2026-11-01 | `cee4e614` | 1,025 | DSR-only policy at the top |
| 2026-11-21 | `6952a1fb` | 1,038 | HEAD content |

Structure at HEAD:
- A DSR-only CI policy banner, placed above the title.
- RULE 0 (the human's override), RULE 0.5 (suite-wide rules), RULE 1 (no deletion), irreversible-action protocol, main/master.
- Toolchain, editing discipline, backwards compatibility, compiler checks, testing.
- The project section (lines 259-451).
- Tool manuals: Agent Mail, br, bv, UBS, RCH with a "Trust boundary" subsection, ast-grep, Morph, cass.
- Landing the Plane; the Codex note; the TODO note.
- The generated bv blurb v8 (lines 914-1038).

Layering:
- (1) `/data/projects/AGENTS.md`, suite-wide, outside the repo.
- (2) Repo AGENTS.md.
- (3) A generated, versioned blurb block maintained by `pkg/agents`.
- (4) `SKILL.md` for Claude Code (264 → 315 lines).
- (5) External skills referenced by name only (`extreme-software-optimization`, `repeatedly-apply-skill`, `library-updater`, `changelog-md-workmanship`, reality-check worksheet).

How it is kept small: mostly it is not.
- The only content moved out is the RULE 0.5 externalisation of the reward-hacking and work-graph sections.
- Some AGENTS.md assertions are tested (`TestAgentsMD_HasRCHTrustBoundary`, current-blurb test).
- No CLAUDE.md, `.cursor` or `.claude/` directory is tracked. A `.claude/scheduled_tasks.lock` was removed in `d8df097f` (2026-03-23).

The human's voice is visible in the instructions: "If I tell you to do something ... YOU MUST LISTEN TO ME. I AM IN CHARGE, NOT YOU." (line 15) and "NEVER EVER DO THAT AGAIN" (Codex note).

## What the human reads and what is trusted

- Inferred from the artefacts addressed to "the user" or "the maintainer":
  - the five-question verdicts;
  - the "Rule 1 Maintainer-Approval Cleanup Table";
  - "Open decisions" lists;
  - release authorisations ("The user authorized all established publication venues, all five supported targets, and DSR", lines 1678-1680);
  - external-facing actions. Agents leave GitHub issue closure to the human: "GitHub issues #195 and #197 were not closed from this session: that is an outward-facing action left to the maintainer" (line 4144).
- Trusted without human reading:
  - code diffs (no PR review);
  - closures backed by cited evidence. The mean `close_reason` is 231 characters; 104 of 774 closed beads have none.
  - gate results.
- Reviewed by machine or by another agent: external PRs ("I have Claude review them via gh", PR #193) and proof beads.
- Explicit distrust of prior agent claims: "UNPROVEN does not become WORKING through a closing comment" (`bv-oonu.11`); "checked task/plan prose cannot substitute for the positive journey" (line 1655).

## How practices changed over time

- 2025-11-26: project starts. AGENTS.md is 39 lines. A Beads tracker appears on 2025-11-27 (`.beads/metadata.json`).
- 2025-12: peak bead use. 450 beads created and 379 commit subjects cite bead ids. Agent Swarm Protocol removed in favour of mcp_agent_mail (`fd7f62df`, 2025-12-15). AGENTS.md rewritten with safety rules (2025-12-19).
- 2026-01: paired competing plans from two models (`PLAN_FOR_ADVANCED_OPTIMIZATIONS_ROUND_1__GPT.md` / `__OPUS.md`, 2026-01-09/10). `SKILL.md` added (2026-01-13). `UPGRADE_LOG.md` added (2026-01-18). Move from `bd` to `br` around 2026-01-17 (`methods/beads.md` line 210).
- 2026-02-14: AGENTS.md jumps to 922 lines with suite-wide conventions (RULE 0/1, no deletion, no file proliferation).
- 2026-02 to 2026-08: no new beads. Work is driven by GitHub issues (#130-#194) and releases v0.15-v0.22.
- 2026-03-21: `CHANGELOG.md` created retroactively ("comprehensive CHANGELOG.md documenting project history").
- 2026-04-27: root clean-up moves planning docs to `docs/planning/`.
- 2026-06-06 to 2026-08-24: skill-loop campaigns with `.skill-loop-progress.md`, a hypothesis ledger, goldens and "anti-ceremony and honesty audit" sections.
- Between 2026-08-16 and 2026-09-01, GitHub Actions was found disabled: "Last successful CI: 2026-08-16 ... 161 commits since" (Gap 4, line 3630).
- 2026-09-01/02: reality check #1. Bridge plan, D1-D5, 70 beads, release gate, docs-parity tests, docgen, robot smoke, status banners on historical docs.
- 2026-09-04 to 09-08: reality checks #2 to #4. Anti-ceremony review added to the reality check. Implementation and proof bead pairs. "RC final" bead.
- 2026-09-22: RULE 0.5 externalises suite-wide rules.
- 2026-10-13/14: reality check #5 (Idea-Wizard, "Brenner Hypothesis Opportunity Matrix", line 637).
- 2026-11-01: DSR-only CI policy; GitHub Actions forbidden permanently.
- 2026-11-12 to 11-25: reality checks #6 to #8 in "Waves" (up to Wave 34), metamorphic laws MR-1..MR-13, 3-state baselines (shipped / HEAD / working tree).
- 2026-11-28 onward: the plan file is untouched. Work returns to GitHub-issue fixes (#217, #220).

## Tried and abandoned

- GitHub Actions CI.
  - Introduced: v0.1.0 (`61ff39dd`, "CI/CD").
  - Dropped: in practice by 2026-08-16 ("disabled_manually", line 3630); by policy on 2026-11-01 (`cee4e614`).
  - Replaced by: local `scripts/release_gate.sh` via the owner's DSR. The workflow YAML is kept "as input for local DSR/act execution".
  - Stated reason: "permanent policy, not a billing, quota, or outage workaround" (`AGENTS.md` line 3).
- Agent Swarm Protocol inside AGENTS.md.
  - Removed 2025-12-15 (`fd7f62df`, "out of scope, use mcp_agent_mail").
  - Replaced by: the MCP Agent Mail section.
- Continuous bead tracking.
  - From Feb to Aug 2026 no beads were created. Tracking resumed only with reality checks.
  - Inferred: not formally abandoned, but used episodically (also `methods/beads.md` line 234).
- Per-plan markdown files for features.
  - `docs/bead-history-feature-plan.md`, `labels-view-feature-plan.md` and six other docs were frozen with "Status (2026-09-02): historical ..." banners, e.g. "historical plan, superseded by the shipped History view" on the first (2026-09-02 `fa67c048`).
  - Replaced by: the single bridge plan plus beads.
- Skill-loop progress file.
  - Active 2026-06-06 to 2026-08-24, then dormant.
  - Its honesty-audit practice moved into the reality check (the "Anti-ceremony and honesty review", lines 1621-1675).
- `bv:pending` doc markers.
  - Introduced by the 09-01 reality check. All were resolved, and a test now forbids new ones (`docs_parity_test.go` lines 592-600).
  - Status: the marker mechanism is kept as a guard but is not in active use.
- Generated README tables (F1, `bv-fx5t.1`).
  - Planned on 09-01 (D4: "README embeds it between markers and `go generate` rewrites it").
  - Recorded as "generated tables (F1) not built ... a maintainer call" (lines 4120, 4144).
  - Separate `docs/generated/*.md` files exist instead, and the README stays "hand-maintained".

## Claims versus evidence

- "README has drifted ... documentation that is tested against code so drift cannot recur" (line 3502). The parity tests exist and grew, but later checks keep finding cross-doc drift (11-25 item 6). The tests cover enumerations, not every claim.
- Author says: "Per project policy I don't merge outside PRs (I have Claude review them via gh and implement independently)" (PR #193). Backed: 1 of 45 PRs merged, and that one by the owner.
- AGENTS.md "We do not care about backwards compatibility — we're in early development with no users" (line 149). Contradicted by 173 user issues, 50 releases and package-store distribution.
- Changelog v0.23.0: "Reality Check hardening sweep ... and full tracker completion" (`CHANGELOG.md` line 37). Partly contradicted two days later by "Several closed tasks delivered narrower results" (lines 3108-3110).
- 11-25 header: "8/8 Actionable Beads Closed" (line 3). True for that wave, but 7 beads remain non-closed, including the final acceptance bead.
- `.skill-loop-progress.md`: "converged after pass 8 of at most 50", followed by an operator override to 50 passes in which passes 40-50 changed nothing. The record itself says so honestly.

## Costs, limits, and what does not transfer

- Who it suits: one owner running many concurrent agents (Claude, Codex, Antigravity, Grok) on a CLI or tool with a crisp, documentable surface. There, README promises can be turned into testable goals and checked with live commands (robot smoke, `--debug-render`, headless Chrome).
- Costs:
  - The single bridge plan is 4,144 lines; about 77 commits went to plan maintenance alone.
  - The parity test file is 2,873 lines, including wave-specific and heading-pinning tests.
  - The release gate is 968 lines.
  - Status swings between audits.
  - Very large files (`pkg/ui/model.go` 24k lines).
  - Human attention is reserved for deletions and publication. Cleanup items wait for weeks (Rule 1 tables repeat across checks).
- Where it does not transfer:
  - Products whose intent is not enumerable as README claims.
  - Teams that want code review as the trust mechanism.
  - Projects where a single agent works at a time; the elaborate concurrency rules would be overhead there.
  - The practice depends on external skills, external suite-wide rules and owner tooling (DSR, RCH, br, Agent Mail, cass) that are not in the repository. Someone copying the files alone would miss the worksheet that drives the five questions and the honesty inventory.
- Inferred: the audit cycle is valuable as a periodic catch-up, but on its own evidence it risks "DRIFTING if further general auditing displaces implementation" (line 1635).

## Notable excerpts

- "This document is the Phase 2 artifact of the reality-check workflow. Phase 1 (the honest assessment) found that the product the README describes exists and runs, but that the README, several 'intelligence' subsystems, the data-source layer, and the verification pipeline have drifted from the promise." (`docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md`@4bd0957 line 3502)
- "Would completing the existing open beads finish the vision? No. There were no open beads. Several closed tasks delivered narrower results than their titles or acceptance criteria; zero remaining tasks did not mean zero remaining work." (same file, lines 3108-3111)
- "D3. No write-only state. Every persisted store must have a consumer whose effect is proven by a test." (same file, lines 3539-3541)
- "This task closes the delivery loop only after all fifteen gap companions pass. It is deliberately open: writing this plan does not fix the product." (`.beads/issues.jsonl`@4bd0957, `bv-oonu.11`)
- "Verdict: **DRIFTING** if further general auditing displaces implementation. Correction: finish the requested bounded phases, then direct the next implementation block to P6 ... No new audit infrastructure." (plan lines 1635-1638)
- "a self-speedup is MAINTENANCE, not a win ... never weaken a gate to land a change ... reporting a loss is a success" (`AGENTS.md`@4bd0957 lines 33-37)
- "a new marker means a doc claim landed ahead of its code and must not ship" (`tests/e2e/docs_parity_test.go`@4bd0957 lines 592-595)
- "Filing rather than re-recording the baseline, because the test's own comment says a bundle that grew by more than a quarter is 'a regression to record on purpose, not silently'" (https://github.com/Dicklesworthstone/beads_viewer/issues/204)
- "The operator explicitly overrode the earlier two-zero-pass stopping condition and requires all 50 iterations" (`.skill-loop-progress.md`@4bd0957 lines 747-749)

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| README promises as a numbered vision checklist, rescored with fresh evidence | P1, P7, P10 | 2026-09-01/04 | In use (last rescore 2026-11-25) | `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 66-115, 3141-3189 |
| Five fixed reality-check questions including "would existing beads finish it?" and NO_BEAD | P1, P3, P7 | 2026-09-01 | In use | same file, lines 46-64, 3090-3115 |
| Gap → epic with "Vision goals served" and "Done when" | P1, P3, P7 | 2026-09-02 | Changed (later waves use implementation/proof pairs) | `.beads/issues.jsonl` `bv-3n9s` |
| Implementation and independent proof bead pairs | P9, P10 | 2026-09-04 | In use | plan line 118; 40 `proof` labels |
| Deliberately open final acceptance bead | P1, P3 | 2026-09-04 | In use (open with 79 deps) | `bv-oonu.11` |
| Named cross-cutting decisions D1-D5 | P6, P5 | 2026-09-01 | In use | plan lines 3508-3557 |
| Docs-parity tests, docgen and `bv:pending` markers | P8 | 2026-09-02 | In use; growing | `tests/e2e/docs_parity_test.go`; `internal/docgen` |
| Status banners on historical docs | P8, P12 | 2026-09-02 | In use (frozen) | `fa67c048` |
| Local release gate instead of GitHub Actions (DSR) | P10, P2 | 2026-09-02 gate; 2026-11-01 policy | In use | `docs/RELEASING.md`; `AGENTS.md` line 1-5 |
| Anti-ceremony and honesty audit worksheet | P10, P11 | 2026-08-23 (skill loop) → 2026-09-08 (reality check) | In use during audits | `.skill-loop-progress.md` lines 425-450; plan lines 1621-1675 |
| Maintainer-approval table for deletions (Rule 1) | P3, Other | 2026-02-14 rule; tables from 2026-09 | In use | `AGENTS.md` lines 41-47; plan lines 155-165 |
| Landing-the-plane hand-off | P3, P9, P11 | by 2026-02 | In use | `AGENTS.md` lines 874-890 |
| Suite-wide rules moved to an external AGENTS.md | P4 | 2026-09-22 | In use | `18afafae`; `AGENTS.md` lines 19-37 |
| Versioned generated agent blurb (v8) | P4, P8 | 2025-12 | In use | `pkg/agents/blurb.go` lines 13-30 |
| Skill loop with pass ledger and stopping rule | P9, P11 | 2026-06-06 | Dormant since 2026-08-24 | `.skill-loop-progress.md` |
| Paired competing plans from two models (GPT vs OPUS) | P7 | 2026-01-09 | Abandoned (frozen docs) | `docs/planning/PLAN_FOR_ADVANCED_OPTIMIZATIONS_ROUND_1__*.md` |
| External PRs reviewed by Claude and reimplemented, never merged | P10 | by 2026-08 (author says) | In use | https://github.com/Dicklesworthstone/beads_viewer/pull/193 |
| Recorded perf baselines with a 25% budget, growth "recorded on purpose" | P2, P10 | 2026-09-02 | In use; re-recorded 3 times | `tests/artifacts/perf/pages_load.json`; issue #204 |
| GitHub Actions CI | P10 | 2025-11-26 | Abandoned (policy forbids) | `cee4e614`; `.github/workflows/ci.yml` line 3 |

## Open questions and thin evidence

- The reality-check skill's worksheet ("frozen bead-generation prompt", "frozen Phase 5 checklist", numbered honesty questions 1-20) and the suite-wide `/data/projects/AGENTS.md` are not in the repository. Their exact text, and how much of the practice they impose, cannot be verified here.
- Authorship of untrailered commits (55%, dominant since May 2026) is inferred to be agents (Codex and others) from the AGENTS.md Codex note and the bead assignees. It is not proven.
- The status tallies across rescores came from my parse of differently formatted tables. The 09-08 table mixes "WORKING;"-style cells, and at HEAD it carries the 2026-10-13 rewrite; the 09-08 counts come from `5003be9d`. The counts are approximate, but the 41 → 4 → 32 swing is clear.
- How the human actually consumes the plan (reads the top section, asks an agent, or relies on `bv --robot-triage`) is not documented. The sections addressed to "the maintainer" or "the user" are the only signal.
- GitHub issue replies under the owner's account appear model-written (inferred from structure). No trailer or statement confirms this.
- I did not re-run any tests or commands (read-only rules). Claims of passing gates are the agents' records.
- Leads:
  - `Dicklesworthstone/ultimate_bug_scanner`: same practice with per-check report files plus a running beads-linked `docs/planning/TODO.md`. A good contrast on one file versus many.
  - The owner's DSR (`doodlestein_self_releaser`), referenced as the CI replacement.
  - The owner's skills collection (`extreme-software-optimization`, `repeatedly-apply-skill`, the reality-check skill), not located.
  - Sibling repositories with the same 2026-09-01 bridge-plan template (asupersync, frankensqlite, mcp_agent_mail_rust; evidence exists).
