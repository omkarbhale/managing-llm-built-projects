# tsz-org/tsz
A TypeScript type checker and compiler written in Rust (native and WASM) that aims to match `tsc` exactly and run faster than `tsgo`; it was built almost entirely by fleets of Claude Code and Codex sessions working under one owner, and it is being rewritten from scratch.

## Studied
- URL: https://github.com/tsz-org/tsz (formerly `mohsen1/tsz`; moved to the org in commit `4ed076958b` 2026-06-04 "chore(repo): migrate to tsz-org and native queue (#12561)").
- HEAD studied: `0b4641ac285f5991a3e805e395e7e4f9ef71f90e`, 2026-10-15, "chore: clear clippy lints new in Rust 1.99 (#17863)". I also fetched the open rewrite pull request's head (`refs/pull/17847/head` = `259efa1b9d`, 2026-09-02) read-only so I could read its roadmap.
- Clone: full clone (`gh api repos/tsz-org/tsz --jq .size` = 250,207 KB, under the 400 MB threshold).
- Date of study: 2026-12-09.
- Sources:
  - git history: 33,438 commits.
  - Every file under `.claude/`, `.agents/`, `.codex/`, `.github/`, `docs/plan/`, `docs/superpowers/` and `docs/architecture/NORTH_STAR.md`, and parts of `scripts/` (arch guard, LLM context audit, known-failures, conformance snapshot).
  - The GitHub API. The search API reports 13,310 PRs and 4,551 issues.
- Sampling:
  - Bulk-listed the 300 most recent and the 200 oldest issue and PR numbers, plus all 47 open items.
  - Read in full 16 issues and PRs: #16, #57, #58, #13157, #14351, #15654, #15994, #16310, #16311, #17313, #17314, #17835, #17837, #17847, and the bodies of the first 5 and last 8 comments on the coordination boards.
  - Read 11 PR bodies sampled at numbers ~1500, 3000, ... 16500 (one every ~1,500).
  - Checked review lists on 23 PRs spread across the numbering.
- I hit the search API rate limit once, which cut short a per-month issue/PR count. The rest of the evidence comes from git and the REST API.

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 2,652,768 lines of Rust in 5,387 `.rs` files; 6,470 tracked files. By crate: tsz-checker 1.13M lines, tsz-solver 468k, tsz-emitter 377k, tsz-core 180k, tsz-cli 176k, tsz-lsp 144k. Plus 330k lines of py/mjs/sh/js/ts tooling and 45,648 lines of markdown in 170 files | `( cd <clone> && git ls-files -z -- '*.rs' \| xargs -0 cat \| wc -l )`; per-crate `git ls-files crates/<c>/*.rs` |
| Long-lived | First commit 2026-01-17 ("Initial commit: Zang - TypeScript compiler in Rust/WASM"); last 2026-10-15. Dense activity for 8 months, then a trickle. Commits per month: Jan 2,178 · Feb 9,208 · Mar 7,983 · Apr 4,031 · May 5,351 · Jun 2,328 · Jul 980 · Aug 1,377 · Sep 0 · Oct 2. The rewrite branch continues to 2026-09-02 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 3,134 commits carry an agent co-author trailer (3,415 counting commits authored as Claude/Codex), but trailers are sparse before May: 0% of commits in Mar, 1% in Feb and Apr, 18% in May, 41% in Jun, 77% in Aug (counting Co-authored-by Claude/Cursor/Codex/Copilot/Devin, "Generated with [Claude", or commits authored as Claude/Codex; trailers alone give 61% in Aug). 267 commits are authored as "Claude", 15 as "Codex". Commit rates are not humanly possible: 359 commits on 2026-03-15, 9,208 in February. Early commits name the agents outright: "Worker worker-14", "Merge workers 14-24", "[EM-1/W-1] … *Automated by Claude Code Orchestrator*" (#58). Agents run under the owner's account: board comments and merges by agent seats show up as `mohsen1`. The README says it is "built the with help of AI-assistant coding. Many tools and AI models were used during its development"; the repo description says "An experiment in fully hand-off software engineering" | `git log --format=%B \| grep -iE '^co-authored-by:'`; per-month awk count; README.md@0b4641ac28 line 20; https://github.com/tsz-org/tsz/pull/58 |
| One person or tiny team | `git shortlog -sne`: the owner (mohsen1, several noreply/host identities) has 32,349 of 33,438 commits (96.7%). Bots: github-actions 680, dependabot 24, tsz-release/readme/conformance bots 14, copilot-swe-agent 7. Agent identities: Claude 267, Codex 15. Other humans: andrewtdiz 79, one other 3 | `git shortlog -sne HEAD` |

Verdict: qualifies on all four criteria. It is very large (2.65M lines of Rust), ran 8 months, is overwhelmingly agent-written under one owner's account, and is run by one person. One caveat: commit trailers undercount agent authorship before May 2026, so for Feb–Apr the authorship evidence is commit volume and in-repo statements, not trailers.

Scout numbers verified:
- 33k commits: confirmed (33,438).
- 96% one human: confirmed (96.7%).
- README 96.9% (11,667/12,043): confirmed in README.md@0b4641ac28 and `scripts/conformance/conformance-snapshot.json`.
- The scout's "proofline-test-account 163" is a GitHub login mapping. In git the same 163 commits are one of the owner's email identities, so I count them as the owner.
- The scout's "8 months, Jan to Aug": confirmed for dense activity. HEAD itself is from October.

## What the project is
- Purpose (README.md@0b4641ac28): "a performance-first TypeScript compiler in Rust … The goal is a correct, fast, drop-in replacement for `tsc`, with both native and WASM targets". It currently targets `TypeScript@7.0.2`. The README shows three progress bars that bots and agents refresh between HTML-comment markers:
  - Type checker conformance: 96.9%, 11,667/12,043 runnable.
  - Emit: JS 100.0% (11,562/11,563), DTS 99.1% (1,377/1,390).
  - Language service (fourslash): 100% (6,562/6,562).
- Architecture: the pipeline is `scanner -> parser -> binder -> checker -> solver -> emitter` (`.claude/CLAUDE.md`@0b4641ac28 lines 15-26). Crates: tsz-scanner, -parser, -binder, -checker, -solver, -lowering, -emitter, -lsp, -cli, -core, -wasm, -common, -website, plus `conformance`. The hard rule: "Type semantics belong in solver or a solver-backed query boundary" (line 29).
- Test oracles that make up the product's definition of done:
  - TypeScript's own conformance suite (12,585 candidates).
  - JS/DTS emit baselines.
  - The fourslash language-service suite.
  - A "project corpus" of 69 real-world projects (`scripts/bench/project-rows.mjs`) compared against `tsc`, with `tsgo` speed comparisons.
- Status at HEAD: main is frozen. Open draft PR #17847 "rewrite TSZ from a clean foundation" (2026-08-20; 57 commits; +586,853 / −1,707,530 lines) deletes the compiler and restarts it. The commit `153b25adb3` (2026-08-25, "ci: pause automated pull request creation") hard-disables the snapshot, release and README bots "while the compiler is being rewritten".

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Agent contract | `.claude/CLAUDE.md` (and `AGENTS.md` symlink to it) | Always-loaded rules: architecture, testing, PR conventions, anti-hardcoding gate, skill index, context hygiene | 204 lines | As AGENTS.md 2026-01-17 (`776122e4bd`); moved to `.claude/` 2026-03-09 (`ae0b16c93e`); symlink re-added 2026-05-14 (`d9b7396fe7`) | 2026-07-25 (`5a1aa359de`) | Agents in PRs (139 commits) | Yes |
| Context budget script | `scripts/agents/llm-context-audit.py` (+ test) | Caps instruction file at 260 lines / 20 KB, skills at 120 lines / 900 words; forbids startup hooks that `cat AGENTS.md` or `git pull` | 198 lines | 2026-06-02 (`c02f97cd74`) | — | Agent (PR #12183) | Run by hand per CLAUDE.md line 192; not wired into any workflow (grep of `.github/workflows` finds no reference) |
| Repo skills | `.agents/skills/*` (13), `.claude/skills/*` (3: rust-debugger, tsz-emit, tsz-tracing; two duplicated, `tsz-emit` symlinked) | Procedures: worktree intake, disk hygiene, PR coordination, CI, architecture, conformance, emit, tracing, debugger, perf, bench, iteration audit, hygiene audit | 31 files, 1,869 lines; each SKILL.md 42–119 lines | 2026-05-15 to 2026-07-04 | 2026-06 to 2026-07 | Agents | Partly: `tsz-conformance` and `tsz-pr-coordination` contradict CLAUDE.md (see P8) |
| Agent hooks | `.claude/settings.json`, `.codex/hooks.json`, `.codex/config.toml` | SessionStart reminders ("run tsz-worktree-intake; read docs/plan/ROADMAP.md"), cargo fmt after every .rs edit | 116 / 34 / 10 lines | 2026-02 | 2026-06-10 | Agents | Yes |
| Roadmap | `docs/plan/ROADMAP.md` | "single living roadmap": North Star, four goals (green/fast/grow/hold), required project rows, standing rules, coordination, definition of done | 193 lines (peak 802) | 2026-04-25 (`8491a57d99`, consolidating 10 plan files) | 2026-08-16 (`c2abec2050`) | Agents (224 commits) | Yes, but stale numbers (P8) |
| Plan appendices | `docs/plan/PERFORMANCE_PLAN.md` (167), `LSP_ROADMAP.md` (152), `SOUND_MODE.md` (1,870), `campaign-flag-ledger.md` (171) | Durable contracts per topic; ledger of default-off env flags | 2,360 lines | 2026-04 to 2026-07 | 2026-07 | Agents | Ledger last changed 2026-07-17 |
| Handoff files | `docs/plan/handoff/*.txt` (3) | Unit-test failure classification for "the 133-PR integration" | 1,057 lines | 2026-07-08 (`c3982e0e24`) | same | Agent | No, one-shot |
| Architecture docs | `docs/architecture/` (15 files incl. NORTH_STAR.md, BOUNDARIES.md 528 lines, dated audits) | Layer ownership contracts, inventories | 4,039 lines | NORTH_STAR 2026-01-28; BOUNDARIES 2026-02-14 (`506e4fe498`) | NORTH_STAR 2026-05-19 | Agents | Partly |
| Codebase guide | `docs/how-tsz-works/` (85 files; 38 internals, 31 generated inventory pages) | Narrative guide plus a generated inventory that "proves that every repository file path is mentioned" | 30,639 lines | 2026-06-21 (`00d30427f3`, one PR) | 2026-08-10 | Agent | No: 808 tracked files are missing from the inventory at HEAD (P8) |
| Behaviour specs | `docs/specs/` (6, incl. `TS_UNSOUNDNESS_CATALOG.md`, `TSC_LIB_LOADING.md`) | tsc behaviour reference | 2,209 lines | 2026-02/03 | — | Agents | Kept by the rewrite ("behavioral specs … survive") |
| Superpowers design docs | `docs/superpowers/specs/*`, `plans/*` (3) | Design specs from the "superpowers" skill flow, e.g. `2026-06-10-workflow-simplification-design.md` "Status: approved" | 175 lines | 2026-05-27 | 2026-06-10 | Agents | Sporadic |
| Hourly routine prompt | `docs/development/hourly-agent-routine.md` | The prompt four Claude-on-web accounts ran every hour, plus the claim-board protocol | 271 lines | 2026-07-30 (`2f8ecab3f8`) | 2026-07-30 (`a2b5192ffe`) | Agent | Ran until ~2026-08-20 |
| Coordination board | Issues #15994 (2,500 comments, capped), #17314 (1,133 comments, open), duplicates #15995/#17313/#17315 | CLAIM/DONE/DROP/BLOCK/NOTE log for hourly agents; body holds a roster and "Standing gotchas" | 3,600+ comments | 2026-07-30 | 2026-08-20+ | Agents (via owner account) | Dormant since the rewrite |
| Arch guard | `scripts/arch/arch_guard*.py`, `arch_guard_policy.toml` (393 lines), CI job `arch-size` | Forbidden-pattern scans, 2000-line file cap with shrink-only allowlist ratchets, counters (CheckerContext ≤ 255 fields) | ~25 files | 2026-03 | 2026-08 | Agents | Yes; one of 2 per-merge gates |
| Ratchet ledgers | `scripts/ci/known-failures.txt`; `scripts/conformance/conformance-accepted-regressions.txt` | Failing-test lists that may only shrink | 1 and 0 active entries at HEAD | 2026-07-04; 2026-05-16 (series start) | 2026-08-19; 2026-07-11 | Agents | Yes |
| Snapshots | `scripts/conformance/conformance-snapshot.json` (914 commits), emit and fourslash detail JSON | Committed pass/fail state, read by the dashboard and README | large JSON | 2026-02-25 | 2026-08-20 | Bots plus agents | Paused 2026-08-25 |
| CI | `.github/workflows/` (17 files): `ci.yml` (491 lines; fast lane clippy+arch-size; nightly heavy lane), `ci-health.yml` (every 15 min; files a "main CI is red" sentinel issue), `conformance-snapshot-refresh.yml`, `readme-benchmark-refresh.yml`, `refresh-green-prs.yml`, `rerun-on-comment.yml`, bench, release | Gates, dashboards, bot PRs | ~3,300 lines | 2026-01-17 | 2026-08-25 | Agents | Yes; bot PR creation paused |
| Git hooks | `scripts/githooks/pre-commit` (138 lines, was 556), pre-push (153) | Local clippy + arch guard before commit | 368 lines | 2026-01-23 | 2026-07-31 | Agents | Yes |
| Templates | `.github/pull_request_template.md` (Goal / Verification / Provenance), `ISSUE_TEMPLATE/bug-report.yml`, `project-direction.yml` | Structured PR/issue bodies | 15 / 105 / 106 lines | PR template 2026-02-14, deleted 2026-03-09, re-added 2026-05-15 | 2026-06-10 | Agents | Yes |
| Labels | 72 labels: layer (`checker`, `solver`, `binder`…), family (`false-positive`, `type-display`…), goal (`green`/`fast`/`grow`/`hold`), `WIP`, `TypeScript bug`, `tech-debt`, `accepted-regression`, `Project Direction` | Routing and goal tagging | — | — | 13 `agent:*` lane labels deleted after 2026-06-10 | Agents | Yes |
| Rewrite roadmap (branch only) | `docs/plan/ROADMAP.md` on `refs/pull/17847/head` | Post-mortem ("Why The Reset Exists"), milestones R0–R5 (R0 keeps new hand-written compiler code below 15,000 lines), an 8-condition "R0 Conviction Gate" | 266 lines | 2026-08-20 | 2026-09-02 | Codex (GPT-5) per PR provenance | Live on branch |

Removed management artefacts are listed under "Tried and abandoned".

## How work flows
How work flowed changed roughly every month (see the timeline). At HEAD the contract is:
- **Picking work.** `docs/plan/ROADMAP.md`@0b4641ac28 lines 109-121 rank the sources:
  1. Red or yellow required benchmark rows.
  2. `two_x_target.target_gaps` entries.
  3. Open `bug`/`false-positive`/`tech-debt` issues that block a goal.
  4. New corpus projects.

  It adds: "Cluster issues by structural invariant rather than starting one branch per issue. The reported repro is one witness, not the scope."
- **Sizing.** No size rule for tasks. The size rules apply to files: no file over 2,000 lines, enforced by `arch-size`. In the hourly era, the hour itself was the unit: "10 min orient + claim, 10 min drain your own PRs, 25 min build, 10 min verify, 5 min ship" (`docs/development/hourly-agent-routine.md`@0b4641ac28).
- **Handing out.** "There are no ownership lanes, no manager, and no reviewer role" (CLAUDE.md line 96). A PR "with a clear body claims active work" (ROADMAP line 162-163). From 2026-07-30 the hourly agents also posted CLAIM records with a 2-hour `until` on the board issue.
- **Doing.** Agents work in worktrees (the `tsz-worktree-intake` skill), state a structural rule ("When <structural condition>, tsc does X; tsz does X through <owner>", CLAUDE.md line 155-156), and test adjacent cases with varied binder names.
- **Reviewing.**
  - No human review in my sample. 0 review comments on all 11 sampled PRs. Review bots appear only on a few: devin-ai-integration on #1200/#1700/#2200 (late April), copilot-pull-request-reviewer on #6970/#8200 (May).
  - Agents sometimes run their own "independent adversarial review" or "independent P0/P1 review" subagents and report the result in PR comments (https://github.com/tsz-org/tsz/pull/17847, comments of 2026-08-21/22).
- **Merging.** "The PR author lands their own PR through GitHub's native merge queue … `gh pr merge <pr> --match-head-commit <sha>`" (CLAUDE.md lines 123-126). The only required check is "CI Summary", which needs only clippy + arch-size per merge (`5a1aa359de`).

**Unit 1, end to end: issue #17835 to PR #17837 (2026-08-20, hourly-board era).**
1. 08:57Z: an agent files https://github.com/tsz-org/tsz/issues/17835 "TS2370 under-reported". The issue has a structural rule, an owner layer and an oracle table against `typescript@7.0.2`, and carries labels `bug,WIP,checker,hold`.
2. 09:09Z: an agent opens https://github.com/tsz-org/tsz/pull/17837 (branch `claude/affectionate-dirac-tu3hwn`, +209/−58, 6 files). Its body has the structural rule, the owner layer, an adjacent matrix ("25/25 cases match"), `Goal: hold`, and Provenance (`Machine: cloud / Assistant: claude-code / Model: claude-opus-4-8 / Effort: high`). It also says "Full `cargo test -p tsz-checker --lib` regression run in progress; will confirm green before merge".
3. 09:39Z: a different agent seat (`ClaudeClaude-n4wq2z`) posts on board #17314 that it is "Draining #17837 … no AgentName in its Provenance … treating as an orphaned/no-live-claim PR". It reviews the diff ("reuses `check_rest_parameter_types` … shared boundaries (no hardcoding)") and merges `2770da8`. The issue closes at 09:39:32Z.
4. Total: 42 minutes from issue to merge. No human appears, and the "will confirm green before merge" full-suite run is never reported. 2770da88d4 later became the "parent checkpoint" named by the rewrite roadmap.

**Unit 2, end to end: the workflow simplification (2026-06-10).**
1. Intent: design spec `docs/superpowers/specs/2026-06-10-workflow-simplification-design.md` ("Status: approved"). It names the problem: "13 `agent:*` lane labels, 15 per-lane goal files, a manager/reviewer lane, a 705-line ten-track roadmap, and an `AgentName` PR-body identity … built for a launch phase that is over".
2. PR: https://github.com/tsz-org/tsz/pull/13157, opened 11:45Z and merged 12:42Z the same day (+413 −5,810, 52 files, 0 comments, 0 reviews). Provenance: `claude-code`, `claude-opus-4-8`.
3. Follow-up: "delete the 13 `agent:*` labels". This was done: none remain among the 72 labels (`gh-axi label list`).
4. Later drift: the spec's `pr-body-gate` job was deleted 22 days later in `e7f30b4ba0` (2026-07-02). On 2026-07-25 commit `5a1aa359de` noted that `pr-body-gate` "is referenced in CLAUDE.md, CONTRIBUTING.md, LSP_ROADMAP.md and a design spec but is defined in no workflow". ROADMAP.md line 157 still says "CI enforces this" at HEAD.

## Findings by problem

### P1 Cannot tell what is done
- **What they do.** Progress is defined as external oracles (TypeScript's own test suites), and the numbers are pushed everywhere:
  - README progress bars between `<!-- CONFORMANCE_START -->` markers, refreshed by `scripts/refresh-readme.py` and bots. README.md was changed by github-actions[bot] 127 times in Feb–Apr, later by PRs titled `chore(readme): refresh …`.
  - A committed `conformance-snapshot.json` (914 commits) with per-area pass rates.
  - Pass counts in commit messages: 892 commit subjects carry "N/M" conformance counts; 325 commit lines mention conformance/snapshot with a count over 12,000.
  - `query-conformance.py --dashboard`, a public dashboard at tsz.dev, and `node scripts/bench/project-row-summary.mjs --markdown` for project rows, with Green/Yellow/Red/Gray states (ROADMAP lines 27-34).
  - `ci-health.yml` runs every 15 minutes and files a single "🔴 main CI is red" sentinel issue (example: https://github.com/tsz-org/tsz/issues/17638).
- **Evidence: the progress curve can be rebuilt from history alone.** Conformance pass counts from `git show <c>:scripts/conformance/conformance-snapshot.json` for each commit touching it:
  - 2026-03-09: 10,228/12,581 (81.3%).
  - 03-22: 11,144 (88.6%).
  - 04-03: 11,618 (92.3%).
  - 04-22: 12,089 (96.1%).
  - 05-05: 12,453 (99.0%).
  - 05-16: 12,582/12,582 (100%).
  - 06-03: 12,585/12,585.
  - 07-12, after `02d8ac33bb` "upgrade TypeScript pin to 7.0.2": 11,019/12,043 (91.5%).
  - 07-30: 11,430.
  - 08-20: 11,667/12,043 (96.9%).

  Commit messages give the earlier part: 5,785/12,379 (46.7%) on 2026-01-31 (`3f8f3bf687`); 8,479/12,555 on 2026-02-15 (`5a3f1976c9`). The issue #57 body (2026-01-20) shows the very start: "Conformance (500 tests) 30.0%".
- **Where it breaks.** The meter ended up measuring the wrong thing.
  1. It overstated readiness. An agent audit found "the published compatibility dashboard covers 39 of 69 corpus rows — all 20 application rows are absent … 9 gray rows are dropped silently, and the artifact is a hand-run local snapshot" (https://github.com/tsz-org/tsz/issues/16310). Another found that the bench fixtures replace dependency types with "105 `declare module` shims, 719 `any` members" (https://github.com/tsz-org/tsz/issues/16311). I verified 105 `declare module` lines in `scripts/bench/project-fixtures.sh` plus `lib/project-fixture-stubs*.sh` at HEAD (3,729 lines).
  2. The 100% conformance in May–June did not make the compiler ready. The rewrite roadmap says the old implementation's "Required/canary dashboards also overstated real coverage" and that real projects timed out or produced false positives (`refs/pull/17847/head:docs/plan/ROADMAP.md`, "Why The Reset Exists").
  3. Hidden status: "npm-publish has failed since 2026-06-04; v0.1.17-v0.1.59 (43 versions) are tagged but unpublished" (https://github.com/tsz-org/tsz/issues/16126, filed 2026-08-01). Nothing surfaced this for two months.
- **Cost.**
  - 539 bot commits "chore(auto-clean): apply cargo fmt on main" (2026-02-20 to 04-20).
  - 914 snapshot commits.
  - Eight `docs(plan): refresh open bug count` commits on 2026-05-27 alone (`aa2b15111d`, `aa6218a1f0`, `3581711533`).
- **Does the problem show?** Yes. The status was always visible, but by the project's own later judgment it was misleading.

### P2 A fix keeps coming back
- **What they do.**
  - Ratchet ledgers that may only shrink. `scripts/ci/known-failures.txt` went from 108 entries (end of 2026-07-10; 117 at first fill that day) to 1 (2026-08-19), with `check-known-failures-growth.py` requiring a generation bump to grow. It did grow: nine generation bumps (marker `r1` to `r10`) let it climb back to 64 entries on 2026-07-29. `conformance-accepted-regressions.txt` went from 65 entries (2026-05-16) to 0 (2026-06-22), with `check-accepted-regression-growth.py` guarding growth.
  - The "subset-delta" merge model: a wave passes only if its failing set is a subset of the pinned baseline (https://github.com/tsz-org/tsz/issues/15654).
  - "Adjacent cases" rules: "Behavior fixes need adjacent cases: renamed binders, alias/wrapper/nesting, generic and concrete forms" (CLAUDE.md lines 157-158).
  - An anti-hardcoding gate against fixture-name or printed-string fixes (CLAUDE.md lines 165-182; `arch_guard_policy.toml` "Production code must not branch on conformance fixture identity").
- **Evidence.**
  - 132 commit subjects start with "revert": Jan 4, Feb 34, Mar 32, Apr 35, May 4, Jun 2, Jul 11, Aug 10 (180 mention "revert" anywhere in the subject). 281 subjects mention "regress".
  - Issue #17813 (unique-symbol display) got three fix commits in one day: `53002fefe3`, `8488be11c0`, `e34ca90828`.
  - "main-health" issues name the culprit PR: "#17755 regressed `genericCallWithGenericSignatureArguments.ts`" (https://github.com/tsz-org/tsz/issues/17761); "#17631 adds a false-positive TS2345" (#17641); "#17618 adds 5 false-positive TS2416 on the zod required row (conformance-invisible)" (#17630).
  - Revert `25de0e2a13` (2026-04-28) shows the cost: reverting #1608 "recovers 56 of the 74 tests broken … with 22 newly-failing tests where post-#1608 commits had come to depend on" it.
  - `crates/tsz-checker/tests/conformance_issues.rs` was touched by 737 commits, 480 of them with subjects starting "fix"; TS2322 appears in 422 commit subjects.
- **Where it breaks.** The deepest recurring failure was architectural, not a single bug. The rewrite roadmap gives the lesson: "TSZ forced deferred forms into concrete copies before inference and relation; TypeScript 7 often relates or infers over the symbolic forms directly". It notes that two big fix ideas, "'hash every declaration'" and "'add one SCC fixpoint'", "were tested and did not explain the canaries". Issue https://github.com/tsz-org/tsz/issues/14351 (96 comments) records framings being "measured false" one after another.
- **Does the problem show?** Strongly: repeated symptom fixes in one diagnostic family (TS2322 display) led to a full rewrite.

### P3 Deferred things vanish
- **What they do.**
  - "Tech debt lives in issues, not in this file" (ROADMAP line 115). Labels `tech-debt`, `WIP`, `accepted-regression`, `TypeScript bug`.
  - Upstream tsc bugs are filed, not patched: "If an observed behavior is a definite `tsc` bug, do not patch away from parity. File/comment in tsz with the `TypeScript bug` label" (CLAUDE.md lines 162-163).
  - The shrink-only ledgers above.
  - `campaign-flag-ledger.md` exists because flag verdicts "previously lived only across long comment threads on #14344 / #14345 — a new contributor could not tell which flags are flippable, blocked, or superseded (issue #15317)" (`docs/plan/campaign-flag-ledger.md`@0b4641ac28 lines 4-10).
  - Board NOTE records. The "Standing gotchas" index sits in the body of #15994.
- **Evidence.**
  - Open at HEAD: 45 issues, many large WIP trackers left open when the rewrite started: #14344–#14348 [arch] series, #13250 "Fast goal master plan" (115 comments), #12271 "benchmark alert" (155 comments).
  - Deferred items in plan files vanished in bulk: 951 claim files (36,571 lines) in `6e5d1d2d8b` (2026-05-14); 10 plan files folded into the roadmap in `8491a57d99` (2026-04-25). Nothing migrated their content item by item.
  - The rewrite branch keeps "Known remaining owners" lists in PR #17847's body.
- **Where it breaks.** Knowledge that lives in comments hits GitHub's 2,500-comment cap. #15994 stopped accepting comments on 2026-08-13 and its successors forked three ways (#17313, #17314, #17315; body of https://github.com/tsz-org/tsz/issues/17314).
- **Does the problem show?** Partly. Deferred work is visible in open issues, but plan-file deferrals were deleted wholesale twice.

### P4 The instructions keep growing
- **What they do.**
  - Repeated compaction, and a cap enforced by script: `MAX_INSTRUCTION_LINES = 260`, `MAX_SKILL_LINES = 120` in `scripts/agents/llm-context-audit.py`.
  - A "LLM Context Hygiene" section: "Keep always-loaded instructions small. Put repeatable workflows in skills, scripts, or focused docs. Startup hooks must not print `AGENTS.md`…" (CLAUDE.md lines 184-193).
  - Repeatable procedures moved into 13 skills.
- **Evidence.** The instruction file's size over time (table under "Instruction files in detail") swings seven times between ~30 and 1,431 lines. Peaks: 530 (01-18), 461 (02-06), 1,431 (02-14 for two hours), 766 (05-27). Each peak was followed by a cut: to 122 (01-19), 29 (02-06, after an intermediate 166), 152 (02-14) and 178 (06-02). On 02-06 the file bounced back to 467 within the hour of the cut to 29 (`6086ccd641`), then settled at 183. The 06-02 cut (`c02f97cd74`, "audit LLM startup context") also trimmed six skills and added the budget script. The findings note behind it says session-start hooks "silently ran `git pull --rebase origin main` and printed the entire `AGENTS.md` / `.claude/CLAUDE.md`" and forced `CLAUDE_CODE_MAX_OUTPUT_TOKENS=64000` (`.agents/skills/tsz-iteration-audit/references/2026-05-26-findings.md`).
- **Cost.** 139 commits to the instruction file. Since the 06-02 cut it grew only from 178 to 204 lines in 2 months.
- **Where it breaks.**
  - The budget script is not in CI, only "run after editing".
  - Moving rules into skills created a second copy that drifted (P8).
  - Growth also moved elsewhere: the hourly prompt (271 lines) and the board body's "Standing gotchas" (an issue body of 17,816 bytes) became the new always-read context for hourly agents.
- **Does the problem show?** Yes, very clearly in history; contained at HEAD.

### P5 Cannot tell which part a change belongs to
- **What they do.** This is the project's strongest practice.
  - Layer ownership is written down in the agent contract ("Hard rules", CLAUDE.md lines 28-38), in `docs/architecture/NORTH_STAR.md` ("Solver owns semantics … Checker owns source context … Binder owns identity … Emitter owns output") and in `BOUNDARIES.md` (528 lines).
  - It is enforced by `scripts/arch/arch_guard*` in the per-merge `arch-size` job: forbidden-pattern scans, counters (the CheckerContext field cap "ratcheted at `255`", ROADMAP lines 103-107), and arch-contract tests in the checker crate.
  - Every PR body must name an "owner layer". Issue templates have a required "Owner Area" dropdown (`.github/ISSUE_TEMPLATE/project-direction.yml`). Labels exist per layer.
  - The bug discipline: "Before coding, identify the wrong semantic operation: relation, inference, narrowing, … emit transform" (CLAUDE.md lines 151-154).
- **Evidence.** Sampled PRs from June on all state an owner (#13500, #15000, #16500, #17837). The 133-PR integration's failure list is mostly arch-contract tests (`docs/plan/handoff/pre-existing-vs-main.txt`), so the guards fire.
- **Where it breaks.** The rewrite post-mortem lists structural sprawl that the guards did not prevent: "a 258-field checker context, two mutable type environments, and mirrored writes; about 127 cache-like structures and 111 `TSZ_*` behavior knobs" (`refs/pull/17847/head:docs/plan/ROADMAP.md`). Counters were ratcheted upward with a ROADMAP note (`a0b1263c78` 2026-08-02 "ratchet CheckerContext field-count cap to 255").
- **Does the problem show?** Yes. Ownership confusion is the subject of #14344–#14348.

### P6 Decisions do not persist
- **What they do.**
  - Decisions go into the roadmap's "Standing Rules … These survive any goal reshuffle" (ROADMAP lines 123-149).
  - Design specs carry a "Status: approved" header (docs/superpowers).
  - Dated audit docs (`docs/architecture/ROBUSTNESS_AUDIT_2026-04-26.md`, `LSP_PERF_EXPERIMENTS_2026-05-16.md`).
  - Long [arch] issues with consolidated status banners (#14351 opens with "Status update — 2026-07-01 … Several load-bearing framings … were **measured false**").
  - A "Tier 0 exit decision record" landed in the roadmap (`48fc4d8735` 2026-05-10).
- **Evidence that decisions were carried forward.** The rewrite roadmap records what was learned and why. Its "The decisive semantic lesson" names two refuted approaches so they are not retried.
- **Evidence of reopening and churn.** The workflow model was reversed many times (timeline below), each time with a stated reason ("Why We Changed the Model Again", `scripts/session/AGENT_PROTOCOL.md`@4c9be6d7ce^). Settled facts went stale in docs, and agents had to keep correcting each other: a board NOTE on 2026-07-30 says "ROADMAP 'Hold' still claims `14` entries — that number is stale, do not spend an hour 'paying down' a ledger that is already empty". It was fixed 17 days later in `c2abec2050`.
- **Does the problem show?** Partly. Big decisions persisted through rewrites of the roadmap. Small facts (counts, gate existence) did not.

### P7 The product drifts from the intent
- **What they do.**
  - One-sentence North Star: "Same project result as `tsc`, substantially faster when it succeeds, with clear failure categorization when it does not" (ROADMAP lines 14-15).
  - Four goals, each with a measurable test and a definition of done (lines 182-193).
  - Every PR names its goal (`Goal: green|fast|grow|hold`).
  - The ROADMAP's required-rows table is checked against code: `scripts/bench/test-project-rows.mjs` reads `docs/plan/ROADMAP.md` and fails on "ROADMAP required project row labels drifted" (lines 218-296).
- **Evidence of drift.** For months the work optimised the conformance percentage. The later intent was "real-project-compatible", and agent audits (#16310, #16311, #13806 "Architectural audit: 4 systemic mistakes behind the canary false-positive + timeout losses") showed the product did not meet it.

  The owner's response was a reset with a gate tied to intent, not to percentage. "R0 and R1 gates are capability gates … Broad percentage is informational until the compiler can parse and bind the full corpus", and "the rewrite never claims progress by lowering the old floor" (rewrite roadmap, "Scoring During The Rewrite").
- **Does the problem show?** Yes, decisively. The README still shows 96.9% while the owner judged the compiler needed rewriting.

### P8 Documents drift from the code
- **What they do.**
  - Roadmap-to-metadata test (above).
  - Generated inventory plus `scripts/docs/check-how-tsz-docs-coverage.mjs`.
  - The README is rewritten by script from artifacts.
  - The roadmap rule: "Delete or rewrite stale notes instead of appending contradictory history" (`8491a57d99` ROADMAP).
  - Commit `5a1aa359de` fixed doc statements "already false".
- **Contradictions I checked at HEAD `0b4641ac28`:**
  1. **PR-body gate.** ROADMAP.md:157 says "CI enforces this". `.agents/skills/tsz-pr-coordination/SKILL.md:33` says "The `pr-body-gate` CI job enforces:" and `references/pr-body-checklist.md:30` says "If `pr-body-gate` fails…". `docs/plan/LSP_ROADMAP.md:146` names the job. But `.claude/CLAUDE.md:100-101` and `docs/CONTRIBUTING.md:80` say no such job exists, and `grep` of `.github/workflows/` finds none.
  2. **Who runs conformance.** `.agents/skills/tsz-conformance/SKILL.md` says "Do not run full conformance locally" and "CI owns broad runs". CLAUDE.md:59-64 says "Local runs are the source of truth … run `./scripts/conformance/conformance.sh snapshot --workers 12 --force`". Commit `5a1aa359de` called the old instruction "now exactly backwards" but did not update the skill.
  3. **Parity floors, three versions.** ROADMAP.md:87-89 says "Diagnostic conformance: exact `12,585 / 12,585`", "JavaScript emit: exact `13,530 / 13,530`", "Declaration emit: exact `1,669 / 1,669`". These are pre-TS7 numbers. README says 11,667/12,043 conformance, 11,562/11,563 JS and 1,377/1,390 DTS. CLAUDE.md:66 says "must hold 11562 JS / 1375 DTS".
  4. **2,000-line rule.** CLAUDE.md:55-56 says "No hand-authored source, test, script, or generated-code shard may exceed 2000 physical lines. Split instead of adding local allowlists or ceilings." At HEAD 31 `.rs` files exceed 2,000 lines (largest 2,392, `crates/tsz-parser/src/parser/state_statements_class_members.rs`), held by a per-file allowlist in `scripts/arch/arch_guard_file_limits.py` (comments at lines 4, 69, 410, 939, 1031-1040).
  5. **Generated inventory.** "The inventory proves that every repository file path is mentioned" (`docs/how-tsz-works/12-maintaining-this-guide.md`). Comparing back-ticked paths in `docs/how-tsz-works/file-inventory/*.md` with `git ls-files`: 808 of 6,470 tracked files are missing, mostly `crates/tsz-checker/src` (340) and `crates/tsz-checker/tests` (234). One example, `assignment_declared_types.rs`, was added 2026-07-12. The coverage checker is not referenced in any workflow.
  6. **Arch guard messages.** They tell agents to "update ROADMAP.md … workstream 3/4" (`scripts/arch/arch_guard_counts.py` lines 55-56, 230-231, 673-674), but the current roadmap has no workstreams.
  7. **Roadmap date.** The ROADMAP header says "Date: 2026-06-10" but quotes a fourslash run "at exact head `50b76b8`, 2026-08-16".
- **Cost.** The same doc fact had to be fixed repeatedly. Agents lose hours to stale numbers (board NOTE of 2026-07-30 quoted under P6).
- **Where it breaks.** Checks exist only where someone wrote a test (project rows). Prose in skills is not checked at all.
- **Does the problem show?** Yes, in at least seven places at HEAD.

### P9 Work is badly sized or handed out
- **What they do.** In turn:
  1. Early "director/EM/worker" orchestration (PRs titled "AI: …" and "[EM-1/W-1]", https://github.com/tsz-org/tsz/pull/58).
  2. A "12 Agents" distribution in `PROJECT_DIRECTION.md` (deleted `0b12596e25` 2026-01-26).
  3. Session status files `docs/sessions/tsz-N.md` "for 4 parallel Claude Code sessions" (`c1aa471777` 2026-02-03).
  4. Campaigns with `campaigns.yaml` (2026-03-14).
  5. A random-failure picker `quick-pick.sh` (2026-04-20), then roadmap claims.
  6. Per-PR claim files (`6bc47943d5` 2026-04-26).
  7. 13 machine/session lanes with `agent:*` labels and per-lane `/goal` files (`docs/plan/agents/`, 2026-05-20 to 06-10).
  8. Four goals with no lanes (06-10).
  9. Four hourly cloud agents with a claim board (07-30).
- **Evidence.**
  - Roadmap claims "was the single most common cause of merge conflicts in this repo — every parallel PR appended a new line at the same anchor" (`6bc47943d5` body). The fix allowed `gh pr merge --admin` on ROADMAP-only conflicts.
  - Lost work: "this remote branch was moved afterward and now carries additional unmerged diff (30 files, +3247/-641)" (PR #9000, AgentName M5Manager).
  - The claim board forked when two agents created it 17 seconds apart (#15994 vs #15995; "Aster … and ClaudeT … BOTH claimed #15913"). The board rule "Every parallel-duplicate pair on this board so far came from an unclaimed pivot" became rule 7.
  - Agents declared others' containers dead too early: "Confirmed twice on 2026-08-13: #17310 landed ~20 min after its claim was declared abandoned" (#17314 body rule 8).
  - A backlog of ~189 open PRs had to be drained in a five-day "integrator" campaign (#15654), including a 133-PR integration (`c3982e0e24`).
- **Where it breaks.** Each coordination scheme was simplified away once its own overhead dominated. 951 claim files; 81 commits to `docs/plan/agents/`; 3,600+ board comments.
- **Does the problem show?** Yes, throughout.

### P10 Cannot trust the output
- **What they do.**
  - Trust is placed in external oracles (the pinned `typescript@7.0.2` via `scripts/conformance/oracle.sh`), mechanical gates (clippy, arch guard, pre-commit hook), ratchet ledgers, and PR-body evidence: before/after counts, "Verification" commands, "Provenance".
  - Human review is explicitly absent: "no reviewer role" (CLAUDE.md:96).
  - Agents review each other's PRs when draining, and run "independent P0/P1 review" subagents (PR #17847 comments).
- **Evidence of gates being relaxed.**
  - `ci.yml` shrank from 1,886 lines (2026-07-02, its peak) to 263 in `e7f30b4ba0` the same day, and stood at 491 by 2026-07-31. `e7f30b4ba0` "ci: run only core PR checks" includes "ci: accept current conformance aggregate drift".
  - `5a1aa359de` made conformance/emit/fourslash/unit nightly-only: "Per landed PR: ~1720 -> ~100 timeout-minutes (95% less)".
  - The retro says CI was "quota-frozen … (org Actions spending-limit exhaustion)" and "main carries ~174 pre-existing unit failures that CI's unit job masks (it returns 0)" (https://github.com/tsz-org/tsz/issues/15654).
  - Earlier, a script audited "missed important review comments" from bots across 500 merged PRs and found 49 candidates (`docs/plan/review-comment-audit-latest.md`, deleted `6e5d1d2d8b`).
- **Evidence of tests not being trusted either.** "A RED TEST IS NOT PROOF THE COMPILER IS WRONG — oracle the expectation first" and "'Emit floors held' is NOT proof no emit row regressed" (Standing gotchas, #15994 body).
- **Does the problem show?** Yes. The project's own conclusion was that the green numbers overstated readiness (P1, P7).

### P11 Overwhelm over time
- **What they do.** Repeated resets of process and plans:
  - February: the 90-file session-doc purge.
  - April: roadmap consolidation.
  - May: agent verification moved to CI (`36428c457b`, −3,841 lines), then the 1,199-file claims and perf-runs purge.
  - June: workflow simplification (−5,810).
  - August: the code rewrite.
- **The human's attention budget.** Little is written about it, apart from two lines: "Admin exact-head merge by Studio-C under user direction to merge the full PR queue, including drafts" (`0282bfdcfa`), and the 07-25 CI split. Automation was paused when the rewrite began (`153b25adb3`).
- **Volume the owner faced.**
  - 13,310 PRs and 4,551 issues in ~7 months.
  - Coordination boards with 3,600+ comments.
  - Issue trackers of 96–155 comments each (#14351, #13250, #12271, #14346 with 110).
- **Inferred:** no human could read this stream. The owner steered through the roadmap, design specs and resets, not by reading PRs.
- **Does the problem show?** Yes. The rewrite PR states the scale: 1.37M lines of non-test Rust plus 1.27M lines of tests.

### P12 Document sprawl
- **What they do.**
  - A "single living roadmap" with rules against new plan files: "Do not add new roadmap files under `docs/plan/`" (`8491a57d99`). Appendices "must not accumulate dated run logs or branch-local status" (ROADMAP lines 178-180).
  - Mass deletions.
  - `docs/README.md` as a map.
- **Evidence.**
  - Markdown files added per month: Jan 320, Feb 547, Mar 36, Apr 227, May 862, Jun 100, Jul 12, Aug 1. Deleted: Jan 262, Feb 555, Mar 34, Apr 19, May 1,027, Jun 24, Jul 3.
  - Tracked `.md` count: 49 (Feb 1), 272 (May 1, mostly claims), 33 (May 14), 169 (Aug 1). (`git log --diff-filter=A/D --name-only -- '*.md'`; `git ls-tree` at month starts.)
  - Session notes: 176 distinct files under `docs/sessions/` were touched by 1,263 commits between 02-03 and 03-08, and 90 files (14,163 lines) were deleted in `50cf0b0825` "docs: drop session and status markdown artifacts".
  - The 2026-06-21 guide added 30,639 lines in one PR.
- **Does the problem show?** Yes, as two growth-then-purge cycles. The guide is the current sprawl and is already stale.

### Other: Infrastructure cost and disk as a management constraint
- Disk and CI money shaped the workflow:
  - CLAUDE.md "Worktree And Disk" (lines 82-93) and the `tsz-disk-cache-hygiene` skill.
  - Retro #15654: "four disk-zero-adjacent incidents, two of them full bricks".
  - Board gotcha: "`cargo build -p tsz-checker --tests` … burns an entire 30 GB cloud allowance in one command".
  - CI moved platform three times: GitHub Actions → CircleCI on 2026-04-21 (`34b54386d5`) → GCP Cloud Build on 04-22 (`05a35db320`) → back to Actions with the native merge queue on 06-04 (`4ed076958b`). Then the heavy lanes went nightly for cost.

### Other: Agents running under the owner's identity
- Board posts and merges by agent seats (AgentName `ClaudeClaude-n4wq2z`, `Wozniak-…`) appear as `mohsen1` (https://github.com/tsz-org/tsz/issues/17314 comments).
- Identity is therefore carried in text: first `AgentName:` lines, then the `## Provenance` block. The spec says AgentName "is misleading: it is a made-up stable nickname that answers none of the real provenance questions" (design spec 2026-06-10), yet the hourly board re-introduced self-chosen names (roster table in #15994).

No evidence found for: none. All twelve problems have evidence.

## Intent and status: the hypothesis
Partly yes, in three generations.

1. **Generation 1 (Jan–May): intent as a test-suite percentage.**
   - Intent was "match tsc exactly" (first line of every AGENTS.md version, e.g. `ac7af7f193`).
   - Status was a single number from TypeScript's own suite, shown in README bars, snapshot JSON and commit messages.
   - It worked as a meter: the history shows a near-steady climb (with small dips) to 100% by 2026-05-16.
   - It did not check the product against the broader wish (a drop-in replacement for real projects).
2. **Generation 2 (Apr 25 – Aug): intent written as goals with checklists.**
   - The 2026-04-25 roadmap had "Current Public Metrics" tables and "Active Implementation Claims", and its rule was to update it when "A measured metric changes" (`8491a57d99`). It grew to 802 lines of status and was cut.
   - The 2026-06-10 roadmap gave four goals, each with a measurable gate:
     - Green: a required-rows table with per-row states Green/Yellow/Red/Gray and "first blocker".
     - Fast: zero `two_x_target.target_gaps`.
     - Grow: new rows reach Green + Fast.
     - Hold: exact parity floors.
   - It has a "Definition Of Done" list, and every PR is tagged with a goal.
   - The required-rows table is machine-checked against code (`test-project-rows.mjs`). This is the closest match to the hypothesis: wishes → per-row investigation → a checklist that shows where things stand.
   - It also has a rule to keep the plan from becoming a status log: "Do not use this file for routine PR status; update it only when a goal, gate, or metric durably changes" (ROADMAP lines 7-8).
   - What happened: agents audited the checklist itself and found it incomplete and inflated (#16310, #16311). The Hold numbers in the roadmap went stale after the TS7 pin (P8).
3. **Generation 3 (rewrite branch, Aug 20+): intent as semantic rules plus capability gates.**
   - Fifteen "Semantic Rules" ("Port behavior, do not redesign TypeScript", "Validation never repairs the product").
   - Milestones R0–R5 with an explicit "R0 Conviction Gate" checklist of 8 conditions.
   - Three separate records: "legacy checkpoint" (frozen, "never used as the new floor"), "rewrite capability", and "full-corpus observation".
   - Agents report against the gate in every checkpoint comment ("R0 size remains NOT READY at 46,031 >= 15,000", PR #17847 comment 2026-08-23).

Verdict on the hypothesis: the repository did turn wishes into checklists. Its own history shows the failure mode: a checklist that measures a proxy (suite pass rate, dashboard rows with stubbed dependencies) can show "done" while the intent is unmet. The repair was to audit the checklist against the intent and separate capability claims from observations.

## Instruction files in detail
Size of the root agent instruction file over time. AGENTS.md until 2026-03-09, then `.claude/CLAUDE.md`; a separate root CLAUDE.md existed 2026-02-18 to 03-09 (193–209 lines). Measured with `git show <c>:<file> | wc -l` over all 139 commits touching these paths.

| Date | Commit | Lines | Event (commit subject) |
|---|---|---|---|
| 2026-01-17 | 776122e4bd | 51 | Initial commit |
| 2026-01-17 | 0d5bef0e41 | 421 | "Merge em-2 branch" |
| 2026-01-18 | 87104f71e2 | 530 | "Worker worker-14: Test Infrastructure and Conformance" |
| 2026-01-19 | 6a46156c3d | 122 | "Refactor AGENTS.md to clarify architecture rules and anti-patterns" (−470) |
| 2026-01-21 | 1ad7a55086 | 60 | |
| 2026-01-28 | 0d695e171f | 255 | |
| 2026-01-29 | 2d72ad27db | 96 | |
| 2026-02-04 | de0a6bf8cd | 328 | Gemini "Two-Question Rule" era (48 mentions of Gemini) |
| 2026-02-06 | a0ed961133 | 461 | |
| 2026-02-06 | ac7af7f193 | 29 | "simpler agents.md" |
| 2026-02-14 | 8db8d992af | 1,431 | "docs: agents.md" (NORTH_STAR inlined) |
| 2026-02-14 | 379220acaf | 152 | "docs: compact AGENTS.md for LLM-first consumption" (2 hours later) |
| 2026-03-09 | ae0b16c93e | 326 | "move CLAUDE.md to .claude/ … Consolidate AGENTS.md content" |
| 2026-04-20 | 4c9be6d7ce | 389 | campaign spec trimmed to a pointer |
| 2026-04-30 | bbbbfa9909 | 610 | "forbid hardcoded names, printer-output regexes, single-test suppressions" |
| 2026-05-14 | 0948cb3229 | 537 | |
| 2026-05-27 | 0c8d8106fa | 766 | peak: "TSZ AGENT SPEC (LLM-COMPACT)", 26 numbered sections incl. "20.1) Agent Identity & Collaboration" (84 lines) |
| 2026-06-02 | c02f97cd74 | 178 | "audit LLM startup context" (+ budget script) |
| 2026-06-10 | 97689e3edc | 189 | four goals |
| 2026-07-25 | 5a1aa359de | 204 | CI split; "Testing And Commands" rewritten |

- **Structure at HEAD (204 lines).** Goal; Read First; Architecture + Hard rules; Compatibility Model (Judge/Lawyer); Data And Organization; Testing And Commands; Worktree And Disk; GitHub And PR Coordination; Repo Skills (index of 12); Bug And Fix Discipline; Anti-Hardcoding Gate with a 4-item review checklist; LLM Context Hygiene; PR-Type Notes; Local Setup.
- **Layering.**
  - Root contract → `docs/plan/ROADMAP.md` (read first for most work) → 13 skills loaded on demand (`.agents/skills`, with `.claude/skills` holding three, two of them duplicates) → focused docs (`docs/development/TOOLING.md` 508 lines, `docs/HOW_TO_CODE.md` 428).
  - Hooks inject one-line reminders only.
  - Hourly cloud agents got an extra layer: the routine prompt (271 lines) plus the board issue body.
- **What moved out.**
  - At 06-02, out to skills: architecture contracts per layer (§8–§17), tracing, disk hygiene, agent identity/collaboration, conformance maintenance, the TS2322 checklists.
  - At 06-10, out of the file entirely: lane rules.
  - At 04-20, earlier: the campaign spec (§20.25) became "a short pointer at the new entry point" (`4c9be6d7ce` body).
- **Other instruction artefacts.**
  - The prompt files `scripts/session/conformance-agent-prompt.md` (2026-03-23 to 05-12, 51 commits), `code-cleanup-agent-prompt.md` (513 lines) and `CLEANUP_PROMPT.md`, all deleted in `36428c457b`.
  - `scripts/session/AGENT_PROTOCOL.md` (2026-03-14 to 04-20), which opened with "ultrathink".
  - 16 per-lane goal files in `docs/plan/agents/`.
- **How it is kept small.** Line and word budgets in `llm-context-audit.py`, rules about hooks, and the habit of compaction commits. It is not enforced in CI.

## What the human reads and what is trusted
- **Stated:** "There are no ownership lanes, no manager, and no reviewer role" (CLAUDE.md:96; ROADMAP:153-154). The repository describes itself as "An experiment in fully hand-off software engineering" (GitHub description).
- **Trusted mechanically:**
  - The pinned tsc oracle and suite snapshots.
  - clippy and the arch guard per merge.
  - Shrink-only ledgers.
  - The exact-head `CI Summary` check.
  - Local before/after numbers reported in the PR body.
- **Read by the human, as far as the repo shows:** almost nothing directly. Every sampled merge is by the owner's account, but the board shows those are agent seats ("merged by the mohsen1-account seat", #17314 comment 2026-08-20T09:38Z). The human's footprints:
  - Approved design specs.
  - "user direction to merge the full PR queue, including drafts" (`0282bfdcfa`).
  - Process resets.
  - Authoring the hourly routine (`2f8ecab3f8`; even this has agent provenance).
  - Opening the rewrite.
- **Inferred:** the human reads dashboards and roadmap-level documents and judges by outcome (real-project canaries), not PRs. The decision to rewrite rests on aggregate evidence (LOC, cache counts, canary failures), not on code review.
- **Thin evidence:** no file states what the owner personally reviews.

## How practices changed over time
- **2026-01-17**: Initial import; AGENTS.md 51 lines. Within a day: CCO "Claude Code Orchestrator" workflow "with 8 workers for up to 6 hours" (`5f69a08160` 01-18), "Director Review" PRs (#16, #19, #32), EM/W task PRs (#58).
- **2026-01-18 / 01-22**: Orchestrator removed: "Remove orchestrator (will rebuild later)" (`d50659ea98`), "remove orchestrator" (`40d228daf8`).
- **2026-01-21**: `ask_gemini.js` added; Gemini consultation skill follows (`cf36c27090` 02-03).
- **2026-01-26**: `PROJECT_DIRECTION.md` (744-line, 12-agent plan, 101 commits) deleted.
- **2026-02-03**: `docs/sessions/` scaffolding for 4 parallel Claude Code sessions (`c1aa471777`).
- **2026-02-04/05**: "Two-Question Rule" (ask Gemini before and after). 451 commits mention Gemini on Feb 4–6.
- **2026-02-06**: "simpler agents.md" (166 → 29 lines; the file had been 461 lines earlier that day). Gemini rule dropped from AGENTS.md.
- **2026-02-14**: Session/status docs dropped (`50cf0b0825`, 90 files). AGENTS.md compacted "for LLM-first consumption". BOUNDARIES.md and PR template added (`506e4fe498`, `86f24bc048`).
- **2026-02-20 to 04-21**: Bot `auto-clean` pushes `cargo fmt` to main every 30 min (539 commits).
- **2026-02-25**: Committed conformance snapshot begins (`9f429ee048`).
- **2026-03-09**: Root declutter: CLAUDE.md → `.claude/`, AGENTS.md removed. PR template deleted (`414bbc28c2`). Gemini skill deleted.
- **2026-03-14**: Campaign protocol + `campaigns.yaml` + progress JSONs (v1 → v3 "Post-93% Fingerprint Era").
- **2026-04-20**: Campaigns collapsed into "a single random-pick entry point". Agents switch "from direct push-to-main to pull requests" (`4c9be6d7ce`, −3,161 lines).
- **2026-04-21/22**: CI to CircleCI, then GCP Cloud Build.
- **2026-04-25**: Single roadmap with in-file claims (`8491a57d99`; 10 plan files deleted).
- **2026-04-26**: Per-PR claim files (`6bc47943d5`). 920 claim files added Apr–May.
- **2026-04-30**: Anti-hardcoding directive (`bbbbfa9909`).
- **2026-05-12**: "move agent verification to CI" (`36428c457b`): pre-commit 556 → small; session prompts and pickers deleted.
- **2026-05-14**: "update agent operating model" (`6e5d1d2d8b`): claims, perf-runs and the review-comment audit deleted (1,199 files, −96,180 lines). AGENTS.md symlink restored.
- **2026-05-15/26**: Repo skills created under `.agents/skills/`.
- **2026-05-20**: Multi-session launch plan, 13 `agent:*` lanes across M1/M4/Studio machines (`5f3bc4e016`).
- **2026-06-02**: LLM context audit and budgets (`c02f97cd74`).
- **2026-06-04**: Move to `tsz-org`, native merge queue.
- **2026-06-10**: Four goals, Provenance, no lanes (`97689e3edc`).
- **2026-06-21**: how-tsz-works guide + generated inventory (`00d30427f3`). [arch] root-cause issues #14344–#14351.
- **2026-07-02**: CI cut to core PR checks; `pr-body-gate` removed (`e7f30b4ba0`). Known-failures ledger (#15399).
- **2026-07-04 to 07-09**: "drain-189-PRs-to-zero" integrator campaign (#15654).
- **2026-07-12**: Oracle retargeted to TypeScript 7.0.2 (`02d8ac33bb`). Conformance falls from 100% to 91.5% overnight.
- **2026-07-25**: Fast lane plus nightly heavy lane; "Local runs are the source of truth" (`5a1aa359de`).
- **2026-07-30**: Hourly four-agent routine with claim board (`2f8ecab3f8`; #15994).
- **2026-08-13**: Board hits the 2,500-comment cap; successor #17314.
- **2026-08-20**: Rewrite PR #17847 opened (Codex/GPT-5 provenance).
- **2026-08-25**: Automated PR creation paused (`153b25adb3`).
- **2026-10-15**: Two maintenance commits on main; nothing since.

## Tried and abandoned
- **Claude Code Orchestrator (director → EM → worker PRs).** In: 2026-01-18 (`5f69a08160`; PRs #1–#79 titled "AI: …", "[EM-n/W-n]", "Director Review"). Out: 2026-01-18/22 ("Remove orchestrator (will rebuild later)", `d50659ea98`; `40d228daf8`). Replaced by direct agent sessions pushing to main. No reason recorded beyond "will rebuild later". **Inferred:** early PRs show odd tasks ("Create basic Express app", "hello_world function", PRs #37–#41), which suggests poor task control.
- **12-agent plan doc** (`PROJECT_DIRECTION.md`). In: 2026-01-17. Out: 2026-01-26 (`0b12596e25`). No reason stated.
- **Cross-model consultation ("Two-Question Rule", ask Gemini before and after coding).** In: 2026-01-21 (`63ba6589a9`); peak in AGENTS.md 2026-02-04 to 06 ("Evidence-Based: Investigation proves skipping Gemini = broken code", `a0ed961133` line 456). Out: removed from AGENTS.md 2026-02-06 (`ac7af7f193`); skill and script deleted 2026-03-09 (`95ae8dccb0`). No stated reason. The claim that skipping Gemini breaks code is not backed by any measurement in the repo.
- **Session status files** (`docs/sessions/tsz-N.md`, per-session history). In: 2026-02-03. Out: 2026-02-14 (`50cf0b0825`, 90 files) and 2026-03-08 (`690ad61eff`). Replaced by commit messages and later PRs. **Inferred** reason: 1,263 commits in 5 weeks of churn.
- **Auto-format bot pushing to main.** In: 2026-02-20. Out: 2026-04-21/22 with the CI migration. Replaced by the PostToolUse `cargo fmt` hook and the pre-commit hook.
- **Campaign protocol** (`AGENT_PROTOCOL.md`, `campaigns.yaml`, progress JSONs, start-campaign scripts). In: 2026-03-14. Out: 2026-04-20 (`4c9be6d7ce`): "Collapse the multi-agent campaign coordination layer into one workflow".
- **Random-failure picker + agent prompts** (`quick-pick.sh`, `pick.py`, `spin.sh`, `conformance-agent-prompt.md`). In: 2026-03-23 / 04-20. Out: 2026-05-12 (`36428c457b`, "move agent verification to CI").
- **Roadmap as claim board, then per-PR claim files.** In: 2026-04-25 / 04-26. Out: 2026-05-14 (`6e5d1d2d8b`, 951 files). The stated problem: "the single most common cause of merge conflicts". Replaced by the PR body as the claim, then by lanes.
- **Bot review plus missed-review-comment audit.** Devin reviewer on late-April PRs; `audit_missed_review_comments.py` added 2026-05-12 (#5740). Out: script deleted 2026-05-12, report 2026-05-14. Replaced by nothing equivalent; agents self-review.
- **Multi-machine ownership lanes** (`docs/plan/agents/`, `agent:*` labels, manager/reviewer lane, AgentName). In: 2026-05-20. Out: 2026-06-10 (`97689e3edc`): "built for a launch phase that is over … `AgentName` is misleading". Replaced by four goals and Provenance.
- **PR-body CI gate (`pr-body-gate`).** In: renamed and kept 2026-06-10. Out: 2026-07-02 (`e7f30b4ba0`). Became "a review convention, not an enforced gate" (CLAUDE.md:100). Docs still claim enforcement (P8).
- **Full CI per merge.** In: through 2026-07. Out: 2026-07-25 (`5a1aa359de`). Reasons: cost (95% fewer timeout-minutes) and a quota freeze (#15654). Replaced by local runs plus a nightly lane.
- **Hourly autonomous agents with a claim board.** In: 2026-07-30. Out: dormant after 2026-08-20; automated PR creation paused 2026-08-25. Replaced by one long rewrite PR run by Codex.
- **The whole compiler.** In: 2026-01. Out: proposed in PR #17847 (draft, open at HEAD). Stated reason: "The retired implementation accumulated approximately: 1.37 million non-test-ish Rust lines … about 127 cache-like structures and 111 `TSZ_*` behavior knobs; a 258-field checker context" (rewrite roadmap).

## Claims versus evidence
- **"Model-written / fully hand-off" (repo description, README).** Backed by 3,134 commits with agent trailers, 282 agent-authored commits, commit rates of hundreds per day, agent seat names on the board, and Provenance blocks. Weakly backed for Feb–Apr, where trailers are absent.
- **"`tsz` runs TypeScript's own test suite … 96.9%" (README).** Backed by `scripts/conformance/conformance-snapshot.json`@0b4641ac28 (passed 11,667 of 12,043, timestamp 2026-08-20). The project's own rewrite roadmap says these dashboards "overstated real coverage".
- **"CI enforces this" (ROADMAP:157), "The `pr-body-gate` CI job enforces" (skill).** Not backed: no such job exists in `.github/workflows/` at HEAD.
- **"No hand-authored … shard may exceed 2000 physical lines" (CLAUDE.md:55).** Not backed literally: 31 `.rs` files are over the limit under a ratchet allowlist.
- **"The inventory proves that every repository file path is mentioned" (how-tsz-works).** Not backed at HEAD: 808 files are missing.
- **"Investigation proves skipping Gemini = broken code" (AGENTS.md@a0ed961133:456).** No investigation in the repo backs it; the rule was dropped two days later.
- **"zero unverified code landed by the crew across five days … one escape" (#15654).** Partly backed. The revert of #15477 via #15615 is in the history (Inferred from the retro's own account). I did not verify the merge counts.
- **"Diagnostic conformance: exact `12,585 / 12,585`" (ROADMAP:87).** True on 2026-06-03 (`648cb76662`); false since the TS7 pin on 2026-07-12.

## Costs, limits, and what does not transfer
- **Suits:** projects with an external, executable oracle. A reference compiler and its test suites gave a numeric "done" that agents could chase without human judgment, and gave history a progress curve for free. Also suits one owner with money for many machines and cloud agents who is willing to reset process monthly.
- **Costs:**
  - Enormous churn: 33k commits, 13k PRs, ~2,000 markdown files created and mostly deleted.
  - 3,600+ coordination comments.
  - Repeated infrastructure moves.
  - CI cost pressure that ended merge-time testing.
  - A mostly unread codebase of 2.65M lines that the owner chose to rewrite after 7 months.
- **Limits:**
  - A suite pass rate is a proxy. At 100% conformance the compiler still failed real projects. Dashboards built by agents inherited stubs (`any` shims) that hid the gap.
  - Documents multiplied faster than checks. Only places with a code test (project rows) stayed consistent.
  - GitHub issues as a coordination log hit hard platform limits (the 2,500-comment cap; angle brackets stripped from comments, per the #15994 body).
- **Does not transfer:** products without an oracle. Most product work has no "tsc" to diff against, so the green/hold machinery would have nothing to score. The parallel-agent schemes tied to this repo's tooling (worktrees, 30 GB disk budgets, nightly 12k-test suites) do not transfer either.

## Notable excerpts
- `.claude/CLAUDE.md`@0b4641ac28 lines 9-10: "Do not update the roadmap for routine status, small fixes, cleanup, or PR bookkeeping. Use PR bodies, PR/review comments, or issues."
- `.claude/CLAUDE.md`@0b4641ac28 lines 155-156: "State the structural rule: `When <structural condition>, tsc does X; tsz does X through <owner>.`"
- `.claude/CLAUDE.md`@0b4641ac28 lines 184-186: "Keep always-loaded instructions small. Put repeatable workflows in skills, scripts, or focused docs."
- `docs/plan/ROADMAP.md`@0b4641ac28 lines 5-8: "Status: single living roadmap … Do not use this file for routine PR status; update it only when a goal, gate, or metric durably changes."
- `6bc47943d5` (2026-04-26): "Adding a new entry to `ROADMAP.md`'s flat `Active Implementation Claims` section was the single most common cause of merge conflicts in this repo".
- `docs/superpowers/specs/2026-06-10-workflow-simplification-design.md` lines 8-12: "The multi-computer launch system (13 `agent:*` lane labels, 15 per-lane goal files, a manager/reviewer lane, a 705-line ten-track roadmap, and an `AgentName` PR-body identity) was built for a launch phase that is over."
- `5a1aa359de` (2026-07-25): "`pr-body-gate` is referenced in CLAUDE.md, CONTRIBUTING.md, LSP_ROADMAP.md and a design spec but is defined in no workflow, and the 'never run full suites locally, ready-review CI owns them' instruction is now exactly backwards."
- Rewrite roadmap (`refs/pull/17847/head:docs/plan/ROADMAP.md`): "Historical results remain evidence. They are never relabeled as rewrite results, and the rewrite never claims progress by lowering the old floor."
- Rewrite roadmap, Semantic Rule 15: "Validation never repairs the product. … Oracle answers, altered retries, output surgery, omitted rows, and fixture stubs cannot count as parity or performance evidence."
- Body of https://github.com/tsz-org/tsz/issues/15994: "A RED TEST IS NOT PROOF THE COMPILER IS WRONG — oracle the expectation first."
- https://github.com/tsz-org/tsz/issues/15654: "main carries ~174 pre-existing unit failures that CI's unit job masks (it returns 0), so 'green CI' did **not** mean 'no new failures.'"
- `scripts/session/AGENT_PROTOCOL.md`@4c9be6d7ce^: "## The 93% Reality: Why We Changed the Model Again".

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| External test-suite pass rate as progress meter, written into commit messages, README and a snapshot JSON | P1, P7 | 2026-01-20 (issue #57), snapshot 2026-02-25 | In use on main; demoted to "informational" in the rewrite | `conformance-snapshot.json` (914 commits); README markers |
| Single living roadmap with goals, gates and definition of done; status kept out | P1, P6, P7, P12 | 2026-04-25; status ban 2026-06-10 | In use (stale numbers) | `8491a57d99`, `97689e3edc` |
| Machine check that a roadmap table matches code metadata | P7, P8 | by 2026-06 | In use | `scripts/bench/test-project-rows.mjs` lines 218-296 |
| Four goal labels per PR (`Goal:` line) | P7, P9 | 2026-06-10 | In use (convention, not gated) | `.github/pull_request_template.md` |
| PR Provenance block (machine/assistant/model/effort) | P10, Other: identity | 2026-06-10 (replacing AgentName) | In use; gate removed 2026-07-02 | `97689e3edc`, `e7f30b4ba0` |
| Structural-rule + owner-layer + adjacent-matrix PR bodies; anti-hardcoding gate | P2, P5, P10 | 2026-04-30 | In use | CLAUDE.md 148-182; `bbbbfa9909` |
| Architecture guard with counters and shrink-only allowlist ratchets (2000-line cap) | P5, P2 | 2026-02/03, per-merge 2026-07-11 | In use | `scripts/arch/*`; `397689a415` |
| Shrink-only failure ledgers (known-failures, accepted-regressions) | P2, P3, P10 | 2026-05-16 / 2026-07-04 | In use (1 and 0 entries) | `scripts/ci/known-failures.txt`; `conformance-accepted-regressions.txt` |
| Instruction-size budget script (260 lines, skills 120) | P4 | 2026-06-02 | In use by hand, not in CI | `scripts/agents/llm-context-audit.py` |
| Repo skills for procedures, indexed from the contract | P4 | 2026-05-15 | In use; partly drifted | `.agents/skills/*` |
| Process self-audit skill ("iteration audit") | P11, P4 | 2026-05-26 | In use | `.agents/skills/tsz-iteration-audit/SKILL.md` |
| CI health sentinel issue every 15 min | P1, P2 | by 2026-06 | In use (bot) | `.github/workflows/ci-health.yml`; issue #17638 |
| Auto-refreshed README and snapshot by bot PRs | P1, P8 | 2026-02 | Paused 2026-08-25 | `153b25adb3` |
| Fast per-merge lane + nightly heavy lane; local runs as truth | P10, Other: cost | 2026-07-25 | In use | `5a1aa359de` |
| Orchestrator director/EM/worker PRs | P9 | 2026-01-18 | Abandoned 2026-01-22 | `5f69a08160`, `40d228daf8` |
| Cross-model "ask Gemini twice" rule | P10 | 2026-01-21 | Abandoned 2026-02-06 / 03-09 | `a0ed961133`, `ac7af7f193` |
| Per-session status markdown files | P9, P11 | 2026-02-03 | Abandoned 2026-02-14 | `c1aa471777`, `50cf0b0825` |
| Campaign protocol / random picker / agent prompt files | P9 | 2026-03-14 | Abandoned 2026-04-20 / 05-12 | `4c9be6d7ce`, `36428c457b` |
| Roadmap claims, then per-PR claim files | P9, P3 | 2026-04-25 / 04-26 | Abandoned 2026-05-14 | `6bc47943d5`, `6e5d1d2d8b` |
| Missed-review-comment audit of bot reviews | P10 | 2026-05-12 | Abandoned 2026-05-14 | `3c5ae19c47`; `6e5d1d2d8b` |
| Machine/session ownership lanes with `agent:*` labels | P9 | 2026-05-20 | Abandoned 2026-06-10 | `5f3bc4e016`, `97689e3edc` |
| Hourly cloud agents + issue claim board (CLAIM/DONE/DROP/BLOCK/NOTE) | P9, P3, P11 | 2026-07-30 | Dormant since 2026-08-20 | `docs/development/hourly-agent-routine.md`; #15994, #17314 |
| Generated "every file is mentioned" doc inventory | P8, P12 | 2026-06-21 | Stale (808 files missing) | `00d30427f3`; my comparison |
| Retrospective issues and post-mortem in the plan | P6, P11 | 2026-06-11 (#13250), 07-09 (#15654), 08-20 (rewrite roadmap) | In use | issues #13250, #15654; PR #17847 |
| Reset with capability gates (R0 conviction gate, three separate scorecards) | P7, P1, P11 | 2026-08-20 | Live on the rewrite branch | `refs/pull/17847/head:docs/plan/ROADMAP.md` |

## Open questions and thin evidence
- **Human review.** It is unclear how much the owner reads. All merges and comments appear under the owner's account whether a human or an agent acted; only board text and Provenance distinguish them. I found no file describing the owner's own review routine.
- **Agent authorship in Feb–Apr.** Inferred from volume and in-repo text, not trailers (Mar 2026: 0 of 7,983 commits carry an agent trailer).
- **Sample size.** I sampled 11 PR bodies and 23 review lists out of 13,310 PRs. "No human review" is a sample finding, not a census.
- **The rewrite's outcome is unknown.** PR #17847 is still a draft. Its last checkpoint comment (2026-08-23) reports R0 "NOT READY at 46,031 >= 15,000", and the branch head is 2026-09-02. Whether the project resumes cannot be told from the repository.
- **Retro counts unverified.** The #15654 retro (61 merges, one escape) is stated by an agent; I did not reconcile it with merge history.
- **CI money.** "quota-frozen … spending-limit exhaustion" is stated only in the retro; the repository does not show billing.
- **The 2026-05-12 jump.** Conformance went from 12,563 to 12,581 in one day; the commit body attributes it to a "stale on-disk baseline" and intervening fixes. I did not audit whether any of the 100%-era passes relied on later-removed shortcuts. The rewrite roadmap implies the dashboards overstated coverage but does not single out the conformance suite.
