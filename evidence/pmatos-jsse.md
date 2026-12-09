# pmatos/jsse

A from-scratch JavaScript engine in Rust ("an agent-coded JS engine"), driven to 100% of test262 by one developer steering Claude Code, and later Codex and a self-built issue-to-merge orchestrator ("symphonika").

## Studied

- URL: https://github.com/pmatos/jsse
- HEAD studied: `d4028807444e1e53de1a112c13744d2d77b9535a`, 2026-11-15 05:29 UTC ("chore(release): 0.14.1 [skip ci]"). No commits on `main` after that date. Open PRs dated up to 2026-12-01 exist (see P11).
- Clone: full clone (repository size 87,853 KB per `gh-axi api repos/pmatos/jsse --jq .size`). Submodules `spec/` and `test262/` were not checked out.
- Date of study: 2026-12-09.
- Sources:
  - Git history: all 2,021 commits. Logs, diffs and file histories were read for every management artefact.
  - Issues and PRs: all 1,629 issues and PRs fetched in bulk through the REST API (640 issues, 989 PRs) for label, author, state, timing and body-text statistics. Another bulk `gh pr list --json` pulled head branches, reviews and comments for all 989 PRs.
  - Read in full (body plus comments): PRs #1131, #789, #838, #433, #879, #594, #627, #572, #1576, #1606, #1613; issues #24, #89, #774, #788, #1214, #1213, #1326, #1181, #810, #807. These were chosen as the most telling for management practice, not at random. Bodies of the 7 `deferred-from-pr` issues and 5 `epic` issues were also read. All 43 "Symphonika marked this issue" comments were tallied by reason.
  - Author blog post https://p.ocmatos.com/blog/jsse-a-javascript-engine-built-by-an-agent.html, read once through a fetch summariser. Its statements are marked "Author says:" below and checked against the repository where possible.

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 575 `.rs` files, 289,004 lines of Rust, of which `src/` has 427 files and 266,451 lines, and ~34.6k lines are generated Unicode/emoji tables. Also 160 `.py` files (30,551 lines), 4,736 tracked files and 344 `.md` files (31,107 lines) | `git ls-files -z -- '*.rs' \| xargs -0 cat \| wc -l`; `wc -l src/unicode_tables.rs src/emoji_strings.rs` |
| Long-lived | First commit 2026-01-27 (`44f9dcac`), last 2026-11-15. Ten months of continuous activity: 129, 318, 188, 122, 106, 63, 408, 54, 159, 423 and 51 commits per month from Jan to Nov | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | README line 5 says: "I didn't touch a single line of code here. Not one." Supporting signals: 274/2,021 commits (13.6%) carry "Generated with Claude Code", concentrated in Feb (146) and Mar (95). 12 commits are authored by `Claude <noreply@anthropic.com>`, plus 6 `Co-authored-by: Claude` and 12 `Claude-Session:` trailers. 754 PR "reviews" posted under the owner account are machine-written ("Automated review (high effort)…", "Code review (high) findings…"). `symphonika/` prompts instruct unattended agents to commit as the owner's address (`symphonika/prompts/impl.md` line 90). From August on, every commit is authored as the owner, so trailers undercount model authorship | `git log --format=%B \| grep -iE '^co-authored-by:'`; `grep -ci 'generated with'`; PR review bodies via `gh pr list --json reviews` |
| One person / tiny team | 1,857/2,021 commits (91.9%) by pmatos under two addresses. Bots: dependabot[bot] 112, semantic-release-bot 36, autofix-ci[bot] 2, codspeed[bot] 1, github-actions[bot] 1. 637/640 issues and 840/989 PRs were opened by pmatos (148 by dependabot) | `git shortlog -sne HEAD`; issues API |

Verdict: qualifies on all four criteria (large, long-lived, mostly model-written, one person). Model authorship rests on the README statement plus heavy circumstantial evidence. Commits carry the human's identity by design, so trailers cannot measure it.

Scout differences:
- The scout counted "about 40 dated ADRs". I count 101 ADR files plus a README in `docs/adr/`.
- The scout's "about 170k lines" comes from the March blog snapshot. At HEAD it is ~289k lines of Rust.

## What the project is

- Purpose: "**Goal: 100% test262 pass rate.**" (README.md:7 at HEAD). AGENTS.md:4 adds: "No JS parser/engine libraries allowed as dependencies — every detail must be implemented by us."
- Pipeline (docs/architecture.md at HEAD): `src/lexer.rs` → `src/parser/` (recursive descent) → `src/ast.rs` → `src/interpreter/`. Eligible bodies compile to a stack bytecode VM (`src/interpreter/bytecode/`, 42 files), which has been the default since `37339f31` (2026-10-08, #875). Everything else falls back to a tree-walker (`--no-bytecode`).
- Runtime: a mark-and-sweep, later generational, GC with a strict LIFO root stack; inline caches; and a large builtins tree (`src/interpreter/builtins/`) including Temporal and Intl via ICU4X.
- Phases of the product, inferred from the history:
  1. Jan to Mar 2026: test262 conformance, reaching 100% non-staging (`c8eedae8` 2026-03-09 "(100.00%)"; `9fe542c1` 2026-03-27 "Update test262 pass count to 99,148 (100.00%) — zero failures").
  2. Apr to Jul: hardening, Node-compat library harnesses (`scripts/libs/`, `scripts/README.md`) and fuzzing.
  3. Jul to Oct: performance (bytecode VM, JetStream 3, boa comparisons in `docs/perf/`).
  4. Late Oct to Nov: an opt-in `--node` host mode that runs TypeScript 6.0.3's `tsc` and its whole test suite (epic https://github.com/pmatos/jsse/issues/1214; `node-lib/`, `ts-suite/`).
- Oracles: test262 (`test262-pass.txt` baseline, 100,231 lines); `test262-extra/` for spec behaviour not in test262; Node as a reference engine only, with the authority order spec > test262 > node (AGENTS.md:21); the TypeScript suite with pass lists and known-failure lists in `ts-suite/`; fuzzers (7 targets, ClusterFuzzLite); and CodSpeed benchmarks.

## The management surface

| Artefact | Path | Purpose | Size (HEAD) | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `CLAUDE.md` → `AGENTS.md` | Rules, layout, test commands, conventions; links to topic docs | 188 lines / 19,975 bytes, 25 bytes under the 20,000-byte cap | 2026-01-27 (`44f9dcac`) as CLAUDE.md. AGENTS.md was a symlink from 2026-04-14 and became the real file on 2026-10-04 (#838) | 2026-10-31 | Agents, through PRs | Yes |
| Topic instruction pages | `docs/agents/*.md` (73 files) | Detail moved out of AGENTS.md, plus one page per TypeScript-suite issue | 3,584 lines | 2026-05-19 (skills config); bulk from 2026-10-19 (#1131) | Nov 2026 | Agents | Yes, growing |
| Domain glossary | `CONTEXT.md` | Ubiquitous language: terms with "_Avoid_:" synonyms | 350 lines / 31,140 bytes | 2026-07-10 (`c6d35409`) | 2026-11-13 | Agents (domain-modeling / pm-deepen refactors) | Yes, 53 commits |
| ADRs | `docs/adr/` | Decisions; "Superseded in part by …" amendments in place | 101 ADRs + README | 2026-07-10 (0001) | 2026-11-01 | Agents | Yes (111 ADR commits in Oct) |
| Design specs | `docs/specs/YYYY-MM-DD-*-design.md` | Per-feature design notes | 54 files | 2026-07-16 | 2026-09-06 | Agents | Stopped after 2026-09-06 |
| Perf reports | `docs/perf/<date>/` | Benchmark data, repros, findings per audit | 85 `.md`, 383 files | 2026-05-07 | 2026-11-09 | Agents | Yes |
| Master plan (deleted) | `PLAN.md` + `plan/` | Phased roadmap with status column, per-builtin pass table and current pass rate | 92 lines at start, 343 at deletion | 2026-01-27 (`17904995`) | Deleted 2026-04-21 (`657981cd`, issue #89); `plan/` deleted 2026-03-27 (`1b8def04`) | Claude | Abandoned |
| Per-feature plans (deleted) | `docs/plans/` | design + impl doc pairs | 10 files | 2026-02-19 | Deleted 2026-04-21 (`3d552aa1`) | Claude | Abandoned |
| Architecture backlog (deleted) | `.architecture/backlog.md`, `.architecture/reviews/` | Scored, append-only candidate list for the `pm-deepen` routine | 493 lines, 50 entries at deletion | 2026-09-01 (`9a98f53e`) | Deleted 2026-09-22 (`383834c1`, committer "GitHub", web UI) | Agent routine | Abandoned in repo |
| Orchestrator contract | `symphonika/workflow.yml`, `symphonika/prompts/*.md` | Finite-state machine issue → plan → implement → review → simplify → merge | 218 + 492 lines | 2026-09-01 (#542) | 2026-10-08 (#879) | Agents | Yes |
| Claude settings / hooks | `.claude/settings.json` | SessionStart hook install; PreToolUse gate blocks tools until git hooks exist; rustfmt on edit; "entire" session-capture hooks | 1 file | 2026-02-13 | 2026-10-27 (#1376) | Agents | Yes |
| Skills (in repo) | `.claude/skills/{fuzzing,performance-analyse,performance-fix}` | Run/triage workflows | 238 / 123 / 104 lines + references | 2026-03-28 / 2026-09-04 | 2026-10-23 | Claude | Partly (perf skills untouched since 2026-03-31) |
| Skills (outside repo) | `pm-plan`, `pm-autofix-pr`, `pm-deepen`, `/code-review`, `/simplify`, mattpocock skills (`/triage`, `/wayfinder`, `/domain-modeling`) | Referenced by prompts and docs, not stored here | — | 2026-05-19 onward | — | — | Not inspectable |
| Pi agent extension | `.pi/extensions/entire/index.ts` | Forwards Pi coding-agent lifecycle to Entire CLI | 1 file | 2026-10-27 | 2026-10-27 | Generated by `entire enable` | — |
| Agent session launcher | `scripts/agent-session.sh`, `scripts/ensure-hooks.sh`, `scripts/require-agent-hooks.sh` | Provision a worktree's hooks before an agent starts | 22 + 46 + 9 lines | 2026-10-19 (#1131) | — | Agent | Yes |
| File-size gate | `scripts/check_staged_file_tokens.py`, `.gitattributes` `token-limit-ignore` | Reject authored files > 20,000 bytes; ratchet existing ones | 150 lines | 2026-10-19 (#1131) | — | Agent | Yes, also in CI `build` |
| test262 baseline | `test262-pass.txt` | Definition of done / regression baseline, read from `origin/main` | 100,231 lines | 2026-01-28 | 2026-11-06 | Runner (`--update-baseline`) | Yes (286 commits; only 11 since April) |
| Engine comparison snapshots | `test262-pass-boa.txt`, `test262-pass-node.txt` | One-off 3-engine comparison | 83,260 / 79,201 lines | 2026-03-10 (`8419e80c`) | Same | Agent | Frozen snapshot |
| TS-suite oracles | `ts-suite/*.json`, `*known-failures*.txt` | Pass lists with gain-only ratchet; known failures split alphabetically | ~30 files | 2026-10-27 onward | Nov | Agents | Yes |
| Library status table | `scripts/README.md` "Current status" | Per-library pass counts | 21 rows | 2026-07-15 | Rows stale since ~2026-07-20 | Agents | Partly stale (see P8) |
| README progress table (deleted) | `README.md` + `scripts/update-readme.py` | Generated test262 progress table | — | 2026-01-27 (`a499a46c`) | Script deleted 2026-04-17 (`063d7ea2`); manual count dropped 2026-09-02 (#572) | Script, then agents | Abandoned |
| Blog data | `docs/data.md`; formerly `plan/blog-post-data.md` + `ccusage_daily.json` | Snapshot metrics for the blog | 611 lines | 2026-03-10 / 03-17 | — | Agent | Frozen |
| Changelog / releases | `CHANGELOG.md`, `.releaserc.json`, `commitlint.config.cjs` | semantic-release from Conventional Commits; 38 releases (v0.2.0 to v0.14.1) | 779 lines | 2026-07-20 | 2026-11-15 | Bot | Yes |
| CI | `.github/workflows/` (25 files) | `ci.yml` build gate; nightly full test262 (every 5 days); GC stress; fuzzing; Miri; CodeQL; Semgrep; Sonar; CodSpeed; Claude code review; TS-suite nightlies | — | 2026-01-27 | Nov | Agents | Yes |
| Review bots | chatgpt-codex-connector (299 reviews, Mar to Sep), claude[bot] (32 reviews, Jul to Sep), SonarCloud (469 comments, Oct to Nov), CodSpeed (341), Gemini/Copilot/CodeRabbit (a handful) | Advisory review / quality gates | — | Mar 2026 | — | Bots | Codex and Claude reviews stop after Sep |
| Labels | 37 labels: `agent-ready`, `human-ready`, `needs-triage`, `deferred-from-pr`, `epic`, `fail:test262`, `pm-deepen`, `sym:*` (claimed/running/stale/blocked/failed/human-needed), `released` | Triage and orchestrator state | — | — | — | Agents, orchestrator, bots | Yes |
| Research | `research/third-party-testsuites.md` | Candidate external suites | 1 file | 2026-02-27 | Same | Claude | Frozen |

## How work flows

Four eras of work handling show in the branch prefixes of the 840 owner PRs (from `gh pr list --json headRefName`):
- 2026-01 to 2026-03: direct commits to `main` by a Claude Code session (PRs per month: 2 in Feb, 16 in Mar). Author says the loop was "Read the first unfinished item in PLAN.md, plan and implement it, mark it as complete, commit and push", run in YOLO mode, starting with a Ralph loop. The repository backs the PLAN.md part: PLAN.md and `plan/phase-*.md` were committed by `17904995`, and commit subjects carry the pass rate. I found no trace of a Ralph loop in the repository; `git log --all -i --grep=ralph` returns nothing.
- `codex/*` (18 PRs, 2026-03-15 to 05-04): Codex cloud tasks.
- `claude/*` (30 PRs, 2026-02-25 to 11-24).
- `ptt/refactor-audit/<timestamp>` (18 PRs, 2026-07-02 to 08-19): a scheduled architecture-audit routine using an `improve-codebase-architecture` skill, for example PR body "Architecture audit (via the `improve-codebase-architecture` skill) surfaced…".
- `sym/jsse/<issue>-<slug>` (262 PRs, 2026-07-16 to 11-16): the symphonika orchestrator. `sym/jsse/routine/refactor-audit/*` (43 routine PRs, 2026-08-16 to 11-16) is the `pm-deepen` routine.
- `jsse/session-*` (78, 2026-05-04 to 10-29), `perf/*` (67, Oct), `vibe/*` (171 in one week, 2026-10-26 to 11-01, the TypeScript epic). I could not establish from the repository what tooling produced `vibe/` and `ptt/`.

Sizing and hand-out (symphonika era):
- Issues are written by agents with a "Why deferred" or "Follow-up from #N" section; 47 issue bodies say "Follow-up from/to".
- An issue gets `agent-ready` (`docs/agents/triage-labels.md`: "Fully specified, ready for an AFK agent"). Symphonika claims it (`sym:claimed`) and runs the FSM in `symphonika/workflow.yml`: `plan` (pm-plan skill writes and commits `PLAN.md`) → `implement` (TDD, full local test262, opens a PR, deletes PLAN.md) → `wait_for_pr_open` → `code_review_fix` (`/code-review --fix`) → `simplify` (`/simplify`) → `wait_for_pr` → `merge` (squash), with `autofix` and `resolve_conflicts` loops.
- Each state advances only on the agent's final `success` or `blocked` claim plus repository predicates (`artifact_exists: PLAN.md`, `branch_advanced_since_attempt_start`, `pr_open`).
- A blocked run gets `sym:human-needed`. 43 such comments were tallied by reason: 37 `workflow_terminal_blocked`, 3 `pull_request_discovery_exhausted`, 1 `workspace_workspace_conflict`, 1 `no_pull_request_tracked`.
- Sizing rule (plan.md line 68): "**Many small changes beat one large change.** If the issue is broad, plan the minimal first slice that closes the issue and list the rest as follow-ups."
- Big goals become epics with many child issues. Epic #1214 has 100 sub-issues (`sub_issues_summary` total 100, completed 100), including mechanical slices such as "compiler runner, test files D–F".
- Median issue lifetime is 1.5 days over closed issues (issues API, created→closed).

Walk 1, issue to merge, deferral on the way (all 2026-10-02):
1. Intent. https://github.com/pmatos/jsse/issues/774 was filed by an agent as "Follow-up from #772 / #773", with a "**Why deferred:** out of scope for both #772 … and #773". Symphonika later commented "Symphonika marked this issue `sym:human-needed` … `workspace_workspace_conflict`".
2. Plan and work. Branch `sym/jsse/774-lower-await-in-array-pattern-defaults-…` carries 7 commits: "docs(plan): add implementation plan for issue #774", "fix(generators): …", "test(generators): …", "docs(adr): correct stale array-pattern lowering claims for issue #774", "test(test262-extra): …", "chore: drop stage-handoff PLAN.md", and a merge from main.
3. PR https://github.com/pmatos/jsse/pull/789. The body is long and agent-written, with "Notable findings along the way", including "One ADR correction is not attributable to this PR". The agent corrected three stale ADRs as part of the fix.
4. Review. No review objects. SonarCloud's gate failed (15.5% duplication). An agent comment under the owner's account answered: "**Out of scope for this PR** … Tracked as #791", which is a `deferred-from-pr` issue.
5. Merged the same day: created 09:22Z, merged 14:33Z, merger `pmatos` (the orchestrator merges with the owner's token, per `plan.md` line 77: "The orchestrator squash-merges the PR … Do not plan for … a human merging").
6. Follow-up. Writing the test exposed a pre-existing bug, filed as https://github.com/pmatos/jsse/issues/788 (`deferred-from-pr`, "## Why this blocked a planned #774 test"), closed the same day. semantic-release then commented that the fix shipped in v0.10.0.

Walk 2, a tooling change: https://github.com/pmatos/jsse/pull/1131 (2026-10-18/19), from branch `jsse/session-c0ade3f9`.
- Motivation in the body: "Agents can begin feature work in new worktrees without Git hooks installed, and commits currently accept authored files of any size."
- Work: added the 20,000-byte file gate and split "the existing 50 KB AGENTS file's detailed architecture, performance, and library guidance into linked topic files".
- An agent comment (owner account) reports a Sonar fix, a rebase, and "Independent regression review found no issues", and ends with "CI wait budget reached (`TOTAL_CI_BUDGET` = 15 minutes) … Resume remote validation with `/pm-autofix-pr 1131`."
- No human-visible review. Merged 05:45Z.

## Findings by problem

### P1 Cannot tell what is done
- What they do: a numeric oracle is the status display. For the test262 era, the pass rate was written into four places:
  - `PLAN.md` "**Current pass rate:**", a line changed in 115 of the 199 non-merge commits that touch PLAN.md (`git log -G`); for example 12,878/42,076 (30.61%) on 2026-01-29 rising to 90,698/91,986 (98.60%) on 2026-03-04, measured across `git log -- PLAN.md`.
  - A per-builtin pass table in PLAN.md.
  - A README table generated by `scripts/update-readme.py` (`a499a46c`, 2026-01-27).
  - Commit subjects: 168 subjects in Jan to Mar contain a pass count or percentage (`git log --format=%s | grep -E '[0-9]+\.[0-9]+%|…'`), for example `63662dc8` "Block-scope redeclaration early errors (+90 passes, 88.78%)".
- The repository-wide status is `test262-pass.txt`, a list of every passing scenario. The runner "exits non-zero for baseline regressions" (README) and reads the baseline from `origin/main` (AGENTS.md:94).
- Later work areas each got their own countable oracle: the Node-compat library table (`scripts/README.md` "Current status"), the `ts-suite/jsse-pass-1296.json` pass list with a gain-only ratchet (`docs/agents/library-tests-typescript.md`), and perf audits with "Where we are" tables in epics. For example https://github.com/pmatos/jsse/issues/1213 reports a jsse/boa wall geomean of 0.75 → 0.56 and a "Watch list (measured, not filed)".
- Evidence that hand-estimated status rotted while measured status did not: at deletion (`657981cd~1:PLAN.md`), the phase table still said "Runtime Core 🟡 ~30%", "Built-in Objects 🟡 ~40%" and "Advanced Features 🟡 ~20%". The same file's measured line said "99,015 / 99,020 (99.99%)" (it read "91,572 / 91,986 (99.55%)" until `a2aabddd`, 2026-04-17) and its per-builtin table showed 100% for almost every builtin.
- Cost: in the parallel-agent era, putting status in a tracked file conflicts. PR #572 measured that "**last 40 commits on `main` touched `README.md`** … the test262 pass count", and "any two concurrent PRs conflict on that line **100% of the time** … semantically unresolvable" (https://github.com/pmatos/jsse/pull/572). They removed it.
- Where it breaks: after 100% (March), test262 no longer says what remains. The "what remains" signal moved to issues, epics and new oracles. Epic body checklists were not ticked: #1214 closed with 0 of 86 boxes checked, while its 100 GitHub sub-issues are all completed. #897 closed with 38 boxes unchecked and #1045 with 14 (issues API body text). The live status is the referenced issues' states, not the checkboxes.
- Visible in the repo: yes. The stale phase-percentage column and the stale library table (P8) are both visible.

### P2 A fix keeps coming back
- What they do: turn a recurring bug class into a mechanical gate or a single seam.
  - GC rooting bugs are the clearest case: 89 commits match `gc.*root|root.*gc|unroot`, spread over every month and peaking at 30 in October. Responses:
    - ADR `docs/adr/2026-09-10-2014-gc-root-scope-guard.md` (the `with_gc_root_scope` combinator).
    - A strictly LIFO `RootStack` with debug asserts at native-call, job, timer and run boundaries (#800, #805, #810).
    - `JSSE_GC_STRESS` mode, blocking in CI (#799, #809).
    - A nightly GC-stress job and a `gc_stress` fuzz target (ADR 2026-10-23-1800).
    - AGENTS.md "GC Root-Stack Discipline".
  - The `pm-deepen` routine explicitly hunts "fix applied in N places" drift. The deleted backlog entry `state-machine-terminator-dispatch` cites commits that "rewrote `SwitchDispatch` twice in one commit … **neither touched `eval.rs`**" and records "**8 defects reproduce today**" before routing three drivers through one seam (PR #694; `.architecture/backlog.md` at `383834c1~1`).
  - Regression tests go to `test262-extra/` and "follow the exact same patterns of test262 tests" (AGENTS.md:121-122).
  - A gain-only ratchet on the TypeScript pass list (`scripts/check_ts_pass_list_ratchet.py` as a pre-commit hook).
  - A bytecode-vs-tree-walker differential in the `execute` fuzz target (README "Fuzzing").
- Cost: the full test262 run is required locally before every PR (impl.md lines 68–79). PR CI runs only a smoke set, a 10% sample and test262-extra; the full suite runs in CI only every five days (`nightly-test262-coverage.yml` cron `0 2 */5 * *`).
- Where it breaks: few literal reverts, 7 commits whose subject starts with "Revert", for example `b62eba00` 2026-07-28 reverting the dual-mode test262-extra CI run. The recurring-class problem is real and visible (GC rooting), but no individual bug was seen fixed three times.

### P3 Deferred things vanish
- What they do: deferral is supposed to produce a GitHub issue.
  - The `deferred-from-pr` label is on 7 issues, all closed.
  - Prompts demand follow-ups: plan.md requires an "**Out of scope**" section and "list the rest as follow-ups".
  - 115 issue bodies mention follow-up, deferred or out of scope (issues API regex).
  - Agents' PR comments file an issue and link it: #789 → #791; "Follow-up for the deferred runner-up candidate … filed as #462" (PR comment 2026-08-18).
  - The `pm-deepen` backlog was "Persistent candidate memory … Never delete rows; they are the memory that stops re-surfacing the same work" (`.architecture/backlog.md` header).
- Evidence of vanishing:
  - (a) The whole `.architecture/` directory (backlog plus 10 review files) was deleted through the GitHub web UI on 2026-09-22 (`383834c1`, committer "GitHub", no message body). At deletion it held 31 `proposed`, 9 `landed`, 9 `dropped` and 1 `in-flight` entries. The `pm-deepen` routine kept running (27 PRs labelled `pm-deepen` up to 2026-11-16), so its memory presumably moved outside the repository (Inferred). The 31 proposed items are no longer visible in the repo.
  - (b) AGENTS.md:137 still says the bytecode root stack "does not yet get `gc_assert_root_depth`-style equality checks … just not done yet (issue #807 follow-up)". #807 is closed, no open issue mentions the remaining work (body search for `gc_bytecode_roots`), and the code still asserts only at chunk exit (`src/interpreter/bytecode/vm.rs:762,824` versus boundary asserts on `gc_temp_roots` only). The deferral lives only in an instruction file.
- Cost: low ceremony. The backlog is small: 6 open issues at study time (issues API).
- Visible: yes, see (a) and (b).

### P4 The instructions keep growing
- What they do: an enforced byte budget. Since #1131 (2026-10-19), every authored file, AGENTS.md included, must be ≤ 20,000 bytes ("5,000 tokens, estimated as bytes/4"). Existing oversized files may be edited only if they do not grow ("a ratchet against its size at the base commit", README). The gate runs as a pre-commit hook and in the required CI `build` job.
- Growth evidence, measured per commit with `git show <c>:<file> | wc -c` (table in "Instruction files in detail"): CLAUDE.md went from 1,043 bytes (21 lines, 2026-01-27) to 21,428 bytes (195 lines, 2026-10-03). AGENTS.md then reached 51,583 bytes (257 lines) on 2026-10-19. Growth came mostly from perf PRs each appending a line about their fast path. The split cut it to 17,638 bytes; it then crept back to 19,975 bytes by 2026-10-31, 25 bytes under the cap.
- The ratchet visibly bites: CONTEXT.md (grandfathered at 31,625 bytes on 2026-10-19) shrank monotonically to 31,140 bytes over the next 12 commits while refactor PRs kept adding terms.
- Cost: the budget pushes content into many small files. `docs/agents/` holds 73 files, about 60 of them per-issue TypeScript pages, for example `library-tests-typescript-conformance-v8-messages-1511-stage4.md`. The TS index says: "It was a 19 KB list of oracles and hit the 20,000-byte budget … A new page goes in a new file and gets one line here." Known-failure lists are split alphabetically (`compiler-known-failures-d-f.txt`).
- The budget also shapes code layout. ADR `2026-10-26-0854-node-host-mode.md` says prelude files "stay there because the staged-file token ratchet bars moving an oversized file to a new path". A PR body says "Oversized files did not grow: … fourteen functions/tests moved verbatim to sibling files" (https://github.com/pmatos/jsse/pull/1576).
- Where it breaks: the budget limits bytes per file, not total instruction volume. Read on demand ("Before changing the interpreter, read …"), the total instruction surface keeps growing: 3,584 lines in docs/agents alone (P12).

### P5 Cannot tell which part a change belongs to
- What they do:
  - `CONTEXT.md` defines module seams ("**Seam**: A place where one module's interface ends and another's begins … _Avoid_: boundary, layer").
  - AGENTS.md "Source Layout" is a file-by-file map (lines 40–95).
  - `docs/agents/architecture-vm.md` and `architecture-runtime.md` are "read before changing the interpreter".
  - plan.md requires "**Files to touch** — exact paths" and a "**Regression risk**" section naming shared machinery: tree-walker hot paths, the property MOP, GC rooting, `ObjectKind` matches, the bytecode fast path.
  - The `pm-deepen` routine scores candidates on "leverage, locality, blast radius, heat" and applies a "deletion test" (backlog entries; PR #1606 body).
- Visible: the routine's own findings show logic split across sites. For example "the private-element read/write match … was **hand-inlined at ~10 sites** … four had **diverged into spec violations**" (a `ptt/refactor-audit/20260818T230001Z` PR body).

### P6 Decisions do not persist
- What they do: ADRs plus a glossary, read by every pipeline stage. plan.md and impl.md list "`docs/adr/` — accepted architecture decisions" under "Source of truth", and plan.md requires "Plan updates to `CONTEXT.md` or `docs/adr/` whenever the work resolves a domain or architecture decision". `docs/agents/domain.md` says: "If your output contradicts an existing ADR, surface it explicitly rather than silently overriding".
- ADRs are amended in place with dated supersession notes, for example "_Superseded in part by ADR-2026-09-22-2326…_" (grep for "supersed" finds about 15 such lines across ADRs).
- ADR naming moved from sequential numbers to timestamps because of parallel-agent collisions: "This scheme is collision-prone under concurrent PRs — s11 hit it once … and symphonika hit it a dozen+ times" (`docs/adr/README.md`, 2026-09-03).
- Cadence: 4 ADR commits in Jul, 2 in Aug, 15 in Sep, 111 in Oct, 2 in Nov (`git log -- docs/adr`). 46 ADR files are dated 2026-10-26 to 10-28 (45 of them `node-host`/`node-*`), nearly one per node-host ticket (`git ls-tree HEAD docs/adr/`).
- Weak spots:
  - Source rarely points back to ADRs: 26 `src` files mention `docs/adr`, and 4 lines carry an `ADR-` id.
  - `symphonika/workflow.yml` cites "ADR-2026-10-02-1909", which does not exist in `docs/adr/` (probably the orchestrator repository's ADR; Inferred).
  - A settled design was reopened correctly: PR #789 found an ADR's "array patterns stay excluded" claim stale and corrected three ADRs.

### P7 The product drifts from the intent
- What they do: intent is a single measurable goal ("100% test262") plus a fixed authority order (spec > test262 > node). Prompts forbid gaming the oracle: "**Plan to the spec, not to the test.** Special-casing a test262 file, or matching an observed `node` behavior the spec does not require, is not a fix" (plan.md line 70; impl.md line 62).
- Evidence the oracle alone hid gaps: `Math.random` returned the constant 0.5 from the start until July. The design doc says it "currently returns the constant `0.5`, which satisfies test262's range check but prevents randomness-dependent library tests from exercising their real assertions" (`docs/specs/2026-07-16-math-random-design.md`). It was fixed via issue #255 ("Math.random is a deterministic 0.5 stub…", PR #261 merged 2026-07-16).
- The broader oracles were adopted to catch this kind of gap: real npm libraries cross-checked against Node (from 2026-02-19 / 2026-07-15), fuzzers, then the full TypeScript suite with a written "Definition of done" in epic #1214 ("`hereby runtests-parallel --light=false` on jsse passes every test that passes on Node…").
- Author says (blog): "make the number go up while not making it go down". The repository backs this with the baseline regression gate.

### P8 Documents drift from the code
- What they do:
  - Early on, an issue explicitly about drift: https://github.com/pmatos/jsse/issues/24 ("When the code and the repo-level guidance disagree, contributors stop trusting the docs and automation"), fixed in `360e3061` / #28. It added CI validation of the README updater.
  - Later they delete volatile facts instead of maintaining them (#572).
  - Implementing agents correct stale ADRs (PR #789).
- Checks I ran against code at HEAD:
  - Accurate: every file named in AGENTS.md "Source Layout" exists. The identifiers `run_chunk_with_var_prologue`, `is_plain_dense_array`, `proto_chain_index_free`, `merge_sort_by`, `assign_ic_sites`, `IcStore` and `CurrentIc` exist. README's "Seven `cargo-fuzz` targets" matches `fuzz/fuzz_targets/` (7 files). ADR 0003's NaN-boxed `JsValue` exists (`src/types.rs`).
  - Stale: README.md:29 still says "Interpreter: tree-walking execution with environment chain scoping", and AGENTS.md:53 labels `src/interpreter/` "Tree-walking interpreter". The bytecode VM has been default since #875 (2026-10-08), and AGENTS.md's layout omits `src/interpreter/bytecode/` (42 files) even though plan.md lists it. `docs/architecture.md` was updated (#875).
  - Stale and contradictory: `scripts/README.md` "Current status" says `zod` "❌ hangs (jsse#340)" and luxon "⚠️ 1,045 / 1,152 … blocked on #262–#265". Issues #340, #262, #263, #264, #265, #274, #275 and #355 are all closed (between 2026-07-16 and 07-24). Meanwhile `docs/agents/library-tests.md` says zod "reports 2,178 passing" and luxon "passes 1,002". That is two sources of truth disagreeing with each other and with the tracker.
  - Commit `657981cd` (2026-04-21) calls `plan/` "the never-materialized plan/ directory", but `plan/phase-01…10` were committed in `17904995` (2026-01-27) and deleted in `1b8def04` (2026-03-27). The agent's commit message is wrong about history.
  - `test262-pass-boa.txt` / `test262-pass-node.txt` are single-commit snapshots from 2026-03-10 that still sit at the root next to the live baseline.

### P9 Work is badly sized or handed out
- What they do:
  - Size by issue, then slice by TDD (plan.md "TDD slices — ordered, small red-green-refactor steps").
  - Stage hand-off through a committed `PLAN.md` that the next stage deletes ("`PLAN.md` is a stage-handoff artefact, not a deliverable", impl.md line 22).
  - Epics with 80–100 child issues.
  - Isolation per issue through worktrees and `scripts/agent-session.sh --worktree`.
- Failure cases the contract was patched for, each documented in the YAML comments:
  - (a) An implement run "backgrounded the quality gate, ended its turn waiting on it, and never reached the 'Open the PR' step", which added `wait_for_pr_open` (https://github.com/pmatos/jsse/pull/627, citing vow-lang/vow#1277).
  - (b) A plan stage could "coast on a PLAN.md an earlier attempt left in the workspace", which added `branch_advanced_since_attempt_start`.
  - (c) "`exit 1` only ends that subshell", so stages moved to final-message `success`/`blocked` claims and the `BLOCKED.md`/`EVIDENCE.md` sentinels were dropped (https://github.com/pmatos/jsse/pull/879).
  - (d) Implementation switched from Codex to Claude because "Codex is currently out of usage credits and blocks every run it's assigned" (https://github.com/pmatos/jsse/pull/594).
- Visible: 43 `sym:human-needed` escalations; 88 issues labelled `sym:stale`; 32 PRs closed without merge; README pass-count conflicts between concurrent PRs (#572: "PR #558 hit this **three times in one sitting**").

### P10 Cannot trust the output
- Gates that exist: required CI `build` (fmt, clippy twice, unit tests, test262 smoke plus a seeded 10% sample, test262-extra on VM and tree-walker, release-checked root-stack asserts, GC stress, file-size check) and PR-title lint. Only `build` and `Validate PR title` are required, per https://github.com/pmatos/jsse/issues/1326. Pre-commit hooks: commitlint, typos, ruff, the token limit and the TS ratchet. Advisory: SonarCloud, CodSpeed, CodeQL, Semgrep, Miri, ClusterFuzzLite (blocking on PRs per README).
- Review is mostly model-on-model:
  - chatgpt-codex-connector posted 299 reviews (Mar to Sep). Commit subjects show long loops such as "[test] Address Codex re-review 15: …" (`adcad804` 2026-07-15); 72 commits mention Codex.
  - The symphonika pipeline runs `/code-review --fix` and `/simplify` on every PR.
  - The CI Claude review skips the owner's PRs ("self-reviewing adds no value", `.github/workflows/claude-code-review.yml` line 34, since #639 on 2026-09-17). Since nearly every PR is authored as the owner, the CI Claude reviewer effectively stopped running on agent work (Inferred). Its posted reviews end in September.
- Human merge checkpoint removed: code-review-fix.md says "this pipeline squash-merges with no human checkpoint". The only human-like PR comments found are a few lines such as "@codex review", "@dependabot rebase", "No need to land." and "@codspeedbot explain why performance improved" (24 short owner comments over 10 months, `gh pr list --json comments`).
- Trust is placed in oracles and gates, not in reading diffs (Inferred).

### P11 Overwhelm over time
- What they do: automation absorbs routine attention. Examples:
  - semantic-release tags and comments every shipped issue (38 releases; 385 issues labelled `released`).
  - The orchestrator escalates only blocked runs.
  - Scheduled routines (refactor audit, nightly suites).
  - Author says (blog): about four hours of hands-on keyboard time over the first six weeks. Not verifiable from the repository.
- Visible signals of strain:
  - 339 issues were opened in October alone versus 82 in September (issues API).
  - 83 ADRs and 222 new markdown files were added in October (`git log --diff-filter=A`).
  - Activity on `main` stops on 2026-11-15. At study time 20 PRs are open, including 15 dependabot PRs from 2026-11-17 to 12-01 and five agent PRs (#1606, #1613–#1616) not merged. The previously routine "@dependabot rebase" handling stopped.
  - Inferred: the operator's attention or the pipeline paused in mid-November. The repository gives no reason.

### P12 Document sprawl
- Evidence: markdown files added per month (excluding fixtures and submodules) were 14, 25, 12, 1, 4, 0, 35, 23, 40, 222 and 28 from Jan to Nov. At HEAD: `docs/adr` 102, `docs/perf` 85, `docs/agents` 73, `docs/specs` 54 (`git ls-files '*.md'`).
- Two cleanups so far: `plan/` deleted on 2026-03-27 (27 files, 10,145 lines, "no longer needed"), and PLAN.md plus `docs/plans/` deleted on 2026-04-21 ("The source code is now the design doc; git history preserves the originals if needed", `3d552aa1`). Design docs came back as `docs/specs/` in July (54 files, none added after 2026-09-06).
- Indexes exist (the `docs/agents/library-tests-typescript.md` index, the AGENTS.md links), but there is no single status page.
- Cost: the token budget (P4) adds files rather than consolidating them.

### Other: Parallel agents make shared status files unmergeable
- Global, whole-tree facts (pass counts, sequential ADR numbers, a single baseline file) conflict under parallel PRs, so they were redesigned:
  - The baseline is read from `origin/main` and rolled forward only on main (`063d7ea2`, 2026-04-17).
  - The README count was removed (#572).
  - ADRs are named by UTC minute (`docs/adr/README.md`).
- This tension does not appear in single-agent projects.

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis

Partly present, in three successive forms:

1. **PLAN.md (Jan to Apr 2026).** Claude generated it from the spec and test262 (Author says; the repo shows it in `17904995`). The high-level intent is a 10-phase roadmap mapped to spec sections, with "Est. Tests" per phase and cross-cutting checkboxes. The check against the product was the measured test262 pass rate per area: a "Current Built-in Status" table with pass rates per builtin, in a file changed by 199 non-merge commits. This is close to the hypothesis (wish → investigate fit → checklist of where things stand). It worked while there was one agent and one oracle.
   - What happened: the measured table stayed current while the hand-estimated "Status" column rotted ("Runtime Core ~30%" at 99.99%). Once 100% was reached the plan was declared obsolete (#89: "PLAN.md and subfiles were created to design the initial engine but they are not needed any longer"). It was deleted on 2026-04-21, after `plan/` on 2026-03-27.
2. **Epics with goal, approach, "Definition of done" and child-issue checklists (Oct to Nov 2026).** #1214 states a goal ("runs completely on jsse … with results at parity with Node") and a testable definition of done, then lists 86 child issues. Status is tracked by GitHub sub-issues (100/100 completed), not by the checkboxes (0/86 ticked). Perf epics (#897, #1045, #1213) carry "Where we are" measurement tables and a "Watch list (measured, not filed)". This is the hypothesis applied per goal: the wish, the measured gap, and issues per gap.
3. **Oracle files as the standing checklist.** `test262-pass.txt`, `ts-suite/jsse-pass-*.json` and the `*known-failures*` lists say exactly what passes and what is known not to. The ratchets stop regressions. Known-failure entries record a reason; formats are in `docs/agents/typescript-suite-triage.md`.

Not found: a standing written list of the owner's wishes beyond "100% test262", the "from scratch, no engine crates" rule and the authority order. The intent statements live in AGENTS.md "Key Rules" and do not change.

How well it worked: very well where an external oracle exists, because conformance suites define the wishes. Hand-written status prose rotted. The `pm-deepen` backlog, a scored list of architecture wishes with statuses (proposed/in-flight/landed/dropped/rejected), was the closest artefact to a persistent checklist of design intent, and it was removed from the repository after three weeks.

## Instruction files in detail

Size over time of the root instruction file (`git show <c>:CLAUDE.md|AGENTS.md | wc -l / wc -c`):

| Date | Commit | File | Lines | Bytes | Event |
|---|---|---|---|---|---|
| 2026-01-27 | `44f9dcac` | CLAUDE.md | 21 | 1,043 | Initial: overview, layout, key rules |
| 2026-01-30 | `3075181c` | CLAUDE.md | 58 | 3,619 | Source layout, build, architecture notes |
| 2026-02-21 | `a166495e` | CLAUDE.md | 86 | 5,712 | Acorn test infrastructure |
| 2026-04-21 | `657981cd` | CLAUDE.md | 88 | 6,285 | PLAN.md references removed |
| 2026-05-19 | `25f75a34` | CLAUDE.md | 113 | 7,847 | "Agent skills" block for mattpocock skills |
| 2026-07-15 | `17109396` | CLAUDE.md | 121 | 10,846 | Library-test harness |
| 2026-08-27 | `285b131c` | CLAUDE.md | 175 | 15,834 | Perf counters |
| 2026-09-02 | `1c9beccb` | CLAUDE.md | 174 | 15,757 | Rule 5 (update README pass count) removed |
| 2026-10-03 | `b7e63ac2` | CLAUDE.md | 195 | 21,428 | GC stress / root-stack sections |
| 2026-10-04 | `60fc5520` | AGENTS.md | 195 | 21,428 | CLAUDE.md moved to AGENTS.md (#838) |
| 2026-10-12 | `9703e359` | AGENTS.md | 219 | 24,192 | Perf PRs each append fast-path notes |
| 2026-10-16 | `2a86956e` | AGENTS.md | 251 | 43,804 | jemalloc etc. |
| 2026-10-19 | `a217156d` | AGENTS.md | 257 | 51,583 | Peak |
| 2026-10-19 | `d60f0ce0` | AGENTS.md | 173 | 17,638 | Split into `docs/agents/*` + 20 KB gate (#1131) |
| 2026-10-31 | `ece41617` | AGENTS.md | 188 | 19,975 | HEAD state, at the cap |

- Structure at HEAD: Project Overview, Repository Layout, Key Rules (6), Required Hook Setup, Source Layout (≈55 lines of file-by-file description), Building, Conventions, Testing, GC Stress Mode, GC Root-Stack Discipline, Long-Running Builds & Tests, then pointers for Execution Counters, Mutation Testing, Library Tests, Node host / TypeScript suite and Architecture Notes, and finally Agent skills (issue tracker, triage labels, domain docs).
- Layering:
  - root AGENTS.md
  - `docs/agents/` topic pages ("read before …")
  - `CONTEXT.md` glossary and `docs/adr/`
  - `.claude/skills/` (3 in repo)
  - external user-level skills (`pm-plan`, `pm-autofix-pr`, `/code-review`, `/simplify`, mattpocock `/triage`, `/wayfinder`, `/domain-modeling`)
  - `symphonika/prompts/*.md`, which restate the key rules and override agent memory ("Defer to this prompt over any agent-side persistent memory, skills, or default conventions", impl.md line 158)
  - `.claude/settings.json` hooks, which enforce rather than instruct (a PreToolUse gate blocks Bash/Edit/Write until git hooks are installed).
- Kept small by: the byte cap and ratchet, and moving perf, GC-counter and library detail to `docs/agents/` (#1131). Also by removing rules whose only output was churn: rule 5 was removed in #572, which also noted the orchestrator prompt "independently instructs every agent to reconcile the README" and had to be changed too.
- Not kept small: the long Source Layout list and GC sections stay inline. Every perf PR in Oct 12–19 added a line (21 KB → 52 KB in 7 days).
- Other instruction files: `symphonika/prompts/impl.md` grew from 142 to 158 lines over 4 commits. `CONTEXT.md` grew from 55 lines (2026-09-04) to 350 lines / 31 KB (2026-11-13) and has been ratchet-shrinking since 2026-10-19. The perf skills have not changed since 2026-03-31.

## What the human reads and what is trusted

- Author says (README:5): "This repo is a write-only data store." The repository is consistent with the human not reading diffs:
  - PR reviews under the owner account are model-written: 753 of 754 are "COMMENTED", and their bodies are automated review text.
  - The orchestrator merges "with no human checkpoint" (code-review-fix.md).
  - The only human-looking comments are short commands to bots.
- What the human appears to own (Inferred from labels and prompts): the `human-ready` label (7 issues at study time; PR #433 says 8 at its rename; for example #1326 "make SonarCloud a required check"); `sym:human-needed` escalations; the `sym:*` operational labels ("The operator owns those", impl.md line 139); and actions that need owner credentials (#1181 step 5 "(owner action)"). Epics and goals look authored with the human in the loop; they carry no agent signature. The deletion of `.architecture/` was done through the GitHub web UI.
- What is trusted: the oracles (test262 baseline from main, test262-extra, TS pass-list ratchet, Node cross-checks, fuzzers, GC stress), the required `build` job, and structured claims from agents (`claim_status`). SonarCloud is advisory: agents argued failures "out of scope" (PR #789), and #1326 proposes making it required.
- Prompts also tell agents what they may not touch: `spec/`, `test262/`, `symphonika/`, `sym:*` labels, and the baseline on feature branches.

## How practices changed over time

- 2026-01-27: CLAUDE.md (21 lines), PLAN.md + `plan/phase-*.md` with a pass-rate status line, `scripts/update-readme.py` README table, CI, test262 runner and baseline.
- 2026-02: pass counts in commit subjects (94 in Feb); "Generated with Claude Code" footers (146); `.claude/settings.json` (02-13) and the rustfmt PostToolUse hook (02-25); `docs/plans/` design + impl pairs (from 02-19).
- 2026-03-09: 100.00% test262 (commit `c8eedae8`); 3-engine snapshots (03-10); Claude Code review and PR-assistant workflows (03-14); Codex cloud tasks and Codex review (from 03-15).
- 2026-03-27: `plan/` deleted; 0 failures. 03-28: performance skills.
- 2026-04-14: AGENTS.md symlink. 04-17: README updater deleted; baseline read from `origin/main`. 04-21: PLAN.md and `docs/plans/` deleted.
- 2026-05-19: mattpocock engineering-skills config (`docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md`; labels `agent-ready`/`human-ready`).
- 2026-07-02: scheduled `ptt/refactor-audit` routine. 07-10: CONTEXT.md and ADR 0001. 07-14: `claude.yml` assistant workflow deleted. 07-16: symphonika `sym/` branches begin; `docs/specs/` design docs. 07-20: Conventional Commits + commitlint + semantic-release; 100% conventional subjects from August.
- 2026-09-01: symphonika contract tracked in-repo (#542); `.architecture/backlog.md` for `pm-deepen`. 09-02: README pass counts removed (#572). 09-03: ADRs switch to timestamp names; implement provider Codex → Claude (#594). 09-14: `wait_for_pr_open` (#627). 09-17: CI Claude review skips owner PRs (#639). 09-22: `.architecture/` deleted.
- 2026-10-04: CLAUDE.md → AGENTS.md (#838). 10-08: pm-plan stage + claim-based gates (#879). 10-19: 20 KB file gate, AGENTS.md split, hook-provisioned agent sessions (#1131). 10-23: ClusterFuzzLite + 5 fuzz-target ADRs. 10-26 to 11-01: TypeScript epic (#1214), 45 node-host ADRs in 3 days, 171 `vibe/` PRs. 10-27: Entire CLI hooks + Pi extension (#1376).
- 2026-11-15: last commit on main. From 11-24: unmerged agent PRs from a "claude.ai/code project thread" (#1613–#1616).

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citation |
|---|---|---|---|---|---|
| PLAN.md master roadmap with status | 2026-01-27 `17904995` | 2026-04-21 `657981cd` | Issues/epics; test262 baseline | Stated: "initial engine design roadmap and is no longer needed" (`657981cd`, closing #89) | https://github.com/pmatos/jsse/issues/89 |
| `plan/` per-phase and per-feature plans (27 files) | 2026-01-27 | 2026-03-27 `1b8def04` | — | Stated: "no longer needed" | commit `1b8def04` |
| `docs/plans/` design + impl pairs | 2026-02-19 | 2026-04-21 `3d552aa1` | Code as design doc; later `docs/specs/` and ADRs | Stated: "The source code is now the design doc" | commit `3d552aa1` |
| Generated README progress table | 2026-01-27 `a499a46c` | 2026-04-17 `063d7ea2` | Manual README line (then none) | Inferred: format drift (#24) and baseline-workflow rework | https://github.com/pmatos/jsse/issues/24 |
| Manual README pass count rule | ~2026-01 (CLAUDE.md rule 5) | 2026-09-02 (#572) | README line 11: "Run `uv run python scripts/run-test262.py` for the current pass rate." | Stated: 100% merge-conflict rate under parallel PRs; "semantically unresolvable" | https://github.com/pmatos/jsse/pull/572 |
| Sequential ADR numbers | 2026-07-10 | 2026-09-03 | `YYYY-MM-DD-HHMM-slug` names | Stated: collisions under concurrent PRs | `docs/adr/README.md` |
| `.architecture/` pm-deepen backlog + reviews | 2026-09-01 | 2026-09-22 `383834c1` (web UI) | Unknown, likely external state (Inferred); routine continues | None stated | commit `383834c1` |
| Codex as implementer; Codex connector reviews | 2026-03 / symphonika 09-01 | 2026-09-03 (#594); reviews end Sep | Claude implement + `/code-review` stage | Stated: "Codex is currently out of usage credits" | https://github.com/pmatos/jsse/pull/594 |
| Claude PR assistant workflow `claude.yml` | 2026-03-14 | 2026-07-14 `8196effb` | Local orchestrator | Not stated; prior trust-gate hardening commits suggest security cost (Inferred) | `git log -- .github/workflows/claude.yml` |
| CI Claude review on owner PRs | 2026-03-14 | 2026-09-17 (#639) | Pipeline `/code-review --fix` | Stated: "self-reviewing adds no value" | `.github/workflows/claude-code-review.yml` line 34 |
| `BLOCKED.md` / `EVIDENCE.md` sentinel files, `exit 1` signalling | 2026-09-01 | 2026-10-08 (#879) | Final-message `success`/`blocked` claims | Stated: exit codes only end the subshell | https://github.com/pmatos/jsse/pull/879 |
| Pass counts in commit subjects | 2026-01 | ~2026-03 (none after May except perf %) | Conventional Commits | Inferred: commitlint and the end of the conformance phase | `git log --format=%s` |
| `docs/specs/` design docs | 2026-07-16 | No new ones after 2026-09-06 | ADRs (timestamped), PR bodies | Inferred | `git log --diff-filter=A -- docs/specs` |

## Claims versus evidence

- "I didn't touch a single line of code here." (README:5). Not directly verifiable, since commits are authored as the owner. Consistent with: agent-written PR bodies and reviews, symphonika prompts that set the commit email to the owner's (impl.md line 90), 274 "Generated with Claude Code" footers, and Claude-authored commits.
- "I didn't even create this repo by hand -- my agent did that." Not verifiable from git.
- Blog: 100% non-staging test262 after 42 days (Jan 27 to Mar 9). Backed: `c8eedae8` 2026-03-09 "(100.00%)". "Zero failures" came later (`9fe542c1`, 2026-03-27), and 100% is a rounded figure on 03-09.
- Blog: "592 commits and roughly 170,000 lines". Backed by the in-repo snapshot `plan/blog-post-data.md` (`06b31997`): 592 commits, ~170,000 lines.
- Blog cost figures differ from the repository snapshot: the blog says $4,618.94 across 302 sessions; the committed snapshot says $3,773.07 across 169 sessions. These are different snapshot dates (Inferred).
- Blog: Ralph loop, chiefloop.com overnight runs, parallel worktrees. Not backed by repository artefacts for Jan–Mar. Worktree launching appears only in October (`scripts/agent-session.sh`).
- Blog: "It is a tree-walking interpreter". True in March; README still says so at HEAD although bytecode is the default (drift, P8).
- `docs/adr/README.md`: ADRs 0001-0003 are "referenced by number … in source comments and design docs under `docs/specs/`". Partly true: references found in `docs/specs/2026-07-26-nan-boxed-js-value-design.md` and a handful of `src` files.
- `657981cd` message "never-materialized plan/ directory". False (see P8).
- AGENTS.md:113 "After any implementation work, run the full test262 suite". Enforced only by prompt. CI runs the full suite every 5 days (impl.md lines 68–79 say so explicitly).

## Costs, limits, and what does not transfer

- Suits projects with an external, enumerable, authoritative oracle (conformance suites, a reference implementation to diff against, upstream test suites). Status, intent and done-ness all reduce to pass lists, and ratchets make regressions mechanical. With such an oracle, one person can run hundreds of agent PRs a month without reading diffs.
- Costs:
  - Heavy local compute: a full test262 run per stage and per review/simplify pass (impl.md, code-review-fix.md, simplify.md).
  - A large self-built orchestrator whose contract needed repeated patches for agent failure modes (#627, #879).
  - Bot noise: 618 github-actions, 469 Sonar and 341 CodSpeed PR comments.
  - Documentation volume: 222 markdown files in one month.
  - A byte budget that shapes code layout (files cannot be moved) and splits lists alphabetically.
  - Owner-identity authorship, which erases the human/agent distinction in history.
- Does not transfer:
  - Products whose intent is not captured by a suite (UX, business rules). The Math.random stub shows that even a strong oracle leaves gaps that only broader oracles catch.
  - Teams where a human must sign off on merges.
  - Projects without an orchestrator investment.
  - The 20 KB per-file cap pays off only together with a ratchet and CI enforcement. Without an index discipline it multiplies small files.
- Hand-written status (phase percentages, library tables) rotted even here. Only machine-checked lists stayed true.

## Notable excerpts

- README.md:5 (HEAD): "An agent-coded JS engine in Rust. I didn't touch a single line of code here. Not one. This repo is a write-only data store."
- AGENTS.md:21 (HEAD): "For debugging and comparison, `node` is available as a reference engine. Authority order: (1) ECMAScript spec, (2) test262, (3) node."
- README.md:120–124 (HEAD): "A file that is already over the limit may be edited as long as it does not grow (a ratchet against its size at the base commit), so large files shrink as code is extracted from them".
- `symphonika/prompts/plan.md` lines 68–70: "**Many small changes beat one large change.** If the issue is broad, plan the minimal first slice that closes the issue and list the rest as follow-ups. … **Plan to the spec, not to the test.**"
- `symphonika/prompts/code-review-fix.md` lines 20–21: "PR CI runs only a smoke set plus a seeded 10% sample before this pipeline squash-merges with no human checkpoint."
- `symphonika/prompts/impl.md` lines 9–12: "A correct, fully-committed fix that never gets pushed and opened as a PR is, from the orchestrator's point of view, indistinguishable from having done nothing".
- `.architecture/backlog.md` (at `383834c1~1`): "Persistent candidate memory for the `pm-deepen` architecture routine. … Never delete rows; they are the memory that stops re-surfacing the same work."
- PR #572 body: "Git merges line-by-line, so any two concurrent PRs conflict on that line **100% of the time**. … The pass rate is a global property of the whole tree".
- `3d552aa1` message: "The source code is now the design doc; git history preserves the originals if needed."
- `docs/agents/library-tests-typescript.md`: "It was a 19 KB list of oracles and hit the 20,000-byte budget of authored files … A new page goes in a new file and gets one line here."
- `docs/specs/2026-07-16-math-random-design.md`: "JSSE currently returns the constant `0.5`, which satisfies test262's range check but prevents randomness-dependent library tests from exercising their real assertions."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| External conformance suite as definition of done (test262 pass list, baseline from main, regression exit) | P1, P2, P7, P10 | 2026-01-28 | In use | `test262-pass.txt`; AGENTS.md:94; README "Running test262" |
| Pass rate as status in PLAN.md / README / commit subjects | P1 | 2026-01-27 | Abandoned (#89, #572) | `17904995`; https://github.com/pmatos/jsse/pull/572 |
| Spec-derived phased roadmap (PLAN.md + plan/) | P1, P7, P9 | 2026-01-27 | Abandoned 2026-03/04 | `1b8def04`, `657981cd` |
| Broader oracles: Node-compat library suites, TypeScript suite with pass-list ratchet and known-failure lists | P7, P2, P1 | 2026-02-19 / 2026-10-27 | In use | `scripts/README.md`; `ts-suite/`; `docs/agents/library-tests-typescript.md` |
| `test262-extra/` for spec behaviour test262 misses | P2, P7 | 2026-02 | In use | AGENTS.md:121 |
| Recurring bug class → mechanical gate (GC stress mode, LIFO root asserts, gc_stress fuzz) | P2 | 2026-09/10 | In use | ADR `2026-09-10-2014-gc-root-scope-guard.md`; `ci.yml` |
| Scheduled architecture-deepening routine with scored backlog | P2, P5, P3 | 2026-07-02 (ptt), 2026-09-01 (backlog) | Routine in use; in-repo backlog abandoned 2026-09-22 | `383834c1`; PR #1606 |
| CONTEXT.md glossary with "_Avoid_" synonyms | P5, P6 | 2026-07-10 | In use | `CONTEXT.md` |
| ADRs amended in place with supersession notes; timestamp naming | P6, P8 | 2026-07-10 / 2026-09-03 | In use | `docs/adr/README.md` |
| Issue → plan → implement → review → simplify → merge FSM with claim-based gates | P9, P10, P11 | 2026-07-16 (in repo 2026-09-01) | In use | `symphonika/workflow.yml` |
| Committed stage-handoff PLAN.md deleted before PR | P9 | 2026-09-01 | In use | `symphonika/prompts/impl.md` lines 92–110 |
| `deferred-from-pr` follow-up issues; "Out of scope" plan section | P3 | 2026-07 | In use | https://github.com/pmatos/jsse/issues/788 |
| Epics with Definition of done + sub-issues; perf epics with measurement tables and watch lists | P1, P7, P9 | 2026-10 | In use (checkboxes unmaintained) | https://github.com/pmatos/jsse/issues/1214, /issues/1213 |
| 20,000-byte per-file cap with grandfather ratchet, in pre-commit and required CI | P4, P12 | 2026-10-19 | In use | https://github.com/pmatos/jsse/pull/1131 |
| Root instructions split into "read before X" topic pages | P4 | 2026-10-19 | In use | AGENTS.md:146–174 |
| Hook-gated agent sessions (SessionStart install, PreToolUse block) | P10 | 2026-10-19 | In use | `.claude/settings.json`; `scripts/agent-session.sh` |
| Model-on-model review (Codex connector, Claude action, `/code-review`, `/simplify`) | P10 | 2026-03-14 | Changed: in pipeline only | `.github/workflows/claude-code-review.yml`; `symphonika/prompts/code-review-fix.md` |
| Conventional Commits + semantic-release closing comments | P1, P11 | 2026-07-20 | In use | `06bb83ae`, `a8dd6845` |
| Remove volatile facts from docs instead of maintaining them | P8, Other | 2026-09-02 | In use | PR #572 |
| Session capture via Entire CLI hooks | P11 | 2026-10-27 | In use (optional) | `.claude/settings.json`; `.pi/extensions/entire/index.ts` |

## Open questions and thin evidence

- The skills that drive most of the work (`pm-plan`, `pm-autofix-pr`, `pm-deepen`, `/code-review`, `/simplify`, the mattpocock suite) and the orchestrator itself (pmatos/symphonika, per the PR #879 reference https://github.com/pmatos/symphonika/pull/880) are outside this repository. I could not inspect their rules or their backlog state.
- Where the `pm-deepen` backlog went after `.architecture/` was deleted is unknown, and the deletion has no stated reason.
- The tooling behind the `vibe/`, `ptt/` and `jsse/session-*` branches is not identified in the repository.
- How much the human reads is inferred from the near-absence of human-looking comments; private reading leaves no trace.
- The halt after 2026-11-15 (unmerged dependabot and agent PRs) has no explanation in the repository.
- Blog statements (Ralph loop, chiefloop, ~4 hours of keyboard time, cost) were read through a summariser and are only partly backed by in-repo data (`plan/blog-post-data.md`, `docs/data.md`).
- "Model-written" share by commit cannot be measured, because authorship is the owner's for agent commits by design.
