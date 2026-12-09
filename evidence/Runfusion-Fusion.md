# Runfusion/Fusion
A self-hosted "software factory": a TypeScript monorepo (CLI, web dashboard, engine, desktop/mobile shells, ~30 plugins) for a kanban board whose cards are planned, executed, reviewed and merged by AI agents in git worktrees. It was built largely by running itself on its own repository.

## Studied
- URL: https://github.com/Runfusion/Fusion
- HEAD studied: `eaa4917a19a3dc31e2ce58f99538a0b1d435e5d3`, 2026-12-03 ("Bump actions/setup-java from 6.0.0 to 6.3.0 (#3738)", dependabot). The last commit by a person or agent is `5bdc9ea11` (2026-10-23, gsxdsm, "FN-9575: prevent false busy conflicts after detached turns"). Development has been quiet since then.
- Clone: an existing `--filter=blob:none` clone under `/tmp/claude-1000/s/562493055157/scratchpad/repos/Runfusion-Fusion`. I fetched every blob with `git backfill` and checked out HEAD, so the clone is now complete. Nothing from the clone was executed.
- Date of study: 2026-12-09.
- Sources:
  - The full git history (14,466 commits) and every management file at HEAD.
  - Line and byte counts of AGENTS.md for all 459 commits that touched it.
  - Bulk lists of all 2,128 issues and all 1,601 PRs (title, author, state).
  - Issues read in full: #1341, #3284, #3690. Six residual-review issues checked for state and close time: #1401, #1403, #1405, #1409, #1411, #1417.
  - PRs read with body, comments and reviews: #1165, #1649, #2342, #2566, #3077, #3470, #3738. Check runs read for HEAD and for #3738.
  - Sampling: every 120th issue by gsxdsm and every 100th PR across the number range, plus the most telling items found in commits.
  - GitHub search counts for review-bot activity. One search hit the rate limit; that gap is noted where it matters.

## Qualification
| criterion | measure | source / command |
|---|---|---|
| Large | 8,519 tracked files. TS: 1,529,003 lines in 5,592 files. TSX: 469,161 lines in 1,050 files. 3,781 test files with 1,071,476 lines. 863 markdown files with 182,044 lines. | `git ls-files -z -- '*.ts' \| xargs -0 cat \| wc -l` and similar, at HEAD |
| Long-lived | First commit 2026-03-25 (`4929694e6` "chore: initialize taskplane tasks"), last non-bot commit 2026-10-23. About 7 months. Commits per month: Mar 835, Apr 2,635, May 4,328, Jun 2,617, Jul 2,631, Aug 1,009, Sep 282, Oct 128, Dec 1 (bot). The GitHub repo was created 2026-04-13. History before that comes from `dustinbyrne/kb` ("Built on the great work of dustinbyrne/kb", README.md@eaa4917). | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `gh api repos/Runfusion/Fusion` |
| Mostly model-written | 10,096 of 14,466 commits (69.8%) have an agent author identity (`Fusion …`, `copilot-swe-agent`) or an agent trailer. 12,415 (85.8%) count once commits whose subject carries a board task id (`FN-`/`KB-`/`HAI-`) are added; every board task is executed by an agent. Trailers: `Co-authored-by: Fusion (runfusion.ai)` 2,018; Claude Opus 4.7 653; Opus 4.8 629; Opus 5 560; Fable 5 206; Opus 4.6 70; `Fusion` 220. 6,928 commits carry a `Fusion-Task-Id:` trailer line (5,024 distinct tasks). The remaining 2,051 commits include 48 bot commits; most of the rest are terse gsxdsm commits ("Update Agents", "Fix agents"), and those may also be agent-made. A missing trailer does not prove human authorship. | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk over `%an%x1f%s%x1f%B` |
| One person or tiny team | 54 author identities. gsxdsm: 9,234 + 18 + 1 commits (about 64%). Fusion agent identities: 4,377 (`Fusion <noreply@runfusion.ai>` 2,852, Apr 14–Jul 22; `Fusion (runfusion.ai)` 1,257, May 15–22; `Fusion Agent` 254, Jul 8–Sep 1). Dustin Byrne: 373, all Mar 25–28 (the kb origin). Phil Larson: 176. Everyone else is under 35 each. Bots: dependabot 41, copilot-swe-agent 8, github-actions 7. gsxdsm also authored about 1,577 of 2,128 issues and 1,186 of 1,601 PRs. | `git shortlog -sne HEAD`; `gh-axi issue/pr list --state all` |

Verdict: meets all four criteria. It is large (about 2.0M lines of TS/TSX), long-lived for this field (7 months, 14.5k commits), mostly model-written (at least 70% explicitly marked, 86% including board-task commits), and run by one person (gsxdsm) with occasional outside contributors.

## What the project is
- What it is for (README.md@eaa4917): "Describe what you want — a team of AI agents plans, builds, reviews, and ships it for you."
  - A planning agent writes a `PROMPT.md` spec for each card.
  - The card then moves Plan → Review → Execute → Review in an isolated worktree on branch `fusion/{task-id}`.
  - When the gates pass it is squash-merged to main. Merge, PR and destructive actions always need explicit human confirmation.
  - The product also has missions, goals, a roadmap plugin, agent "companies", inter-agent mail, multi-node mesh, PostgreSQL storage, and desktop and mobile shells.
- Packages (AGENTS.md@eaa4917 §Package Structure):
  - `@fusion/core`: domain model and task store.
  - `@fusion/dashboard`: web UI and API.
  - `@fusion/engine`: triage, executor, reviewer, merger, scheduler, self-healing.
  - `@runfusion/fusion`: CLI and pi extension; the only published package.
  - Also `packages/desktop`, `mobile`, `i18n`, `droid-cli`, `pi-claude-cli`, and `plugins/*` (runtime adapters for Claude, Grok, Cursor, OMP, ACP, Paperclip, Hermes and others; compound-engineering, roadmap, reports, quality, todos).
- Hot spots: `packages/engine/src/self-healing.ts` is 17,916 lines at HEAD. Self-healing is a recovery and reconciliation layer: 1,973 commit messages mention recover, reconcile, stuck, wedge or stall.
- Dogfooding:
  - Board task ids appear in about 10k commit subjects.
  - A `Fusion-Task-Id`/`Fusion-Task-Lineage` trailer is written on each task commit (AGENTS.md §Git Conventions).
  - 1,522 of 2,128 GitHub issues are titled `[FN-NNNN] …`. They are automatic mirrors of board cards; #1341, for example, has bot-style "🚧 In progress" and "✅ Done — … Commit … Merged" comments posted under gsxdsm's account.
  - Task state itself (`.fusion/`, the DB) is not in git; see the Tried and abandoned section.

## The management surface
| artefact | path | purpose | size at HEAD | created | last changed | written by | still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `AGENTS.md` | the only instruction file: standing rules, conventions, run-audit event catalogue, FNXC rule | 491 lines / 75,326 bytes | 2026-03-27 `62e80abe9` | 2026-09-17 `9841c93f1` | gsxdsm 297 commits, Fusion identities 156, others 6 (459 commits) | yes until development stopped |
| Claude pointer | `CLAUDE.md` | one line, `@AGENTS.md` | 1 line | 2026-06-21 | 2026-06-21 | gsxdsm | static |
| Domain glossary | `CONCEPTS.md` | shared vocabulary; "accretes as ce-compound … learnings" | 368 lines | 2026-06-03 | 2026-08-29 | gsxdsm 71 of 74 | stalled after Aug |
| Strategy | `STRATEGY.md` | target problem, user, metrics, four tracks (frontmatter `last_updated: 2026-06-02`) | 52 lines | 2026-06-02 `8666c9fdc` | same | gsxdsm, 1 commit | written once, never touched |
| Roadmap | `ROADMAP.md` | hand-kept bullet lists "Planned work" (15) and "Done" (9) | 27 lines | 2026-07-02 `f33b701ee` (an older ROADMAP existed in Mar) | 2026-07-26 `892e50b81` | gsxdsm, 11 commits, web-editor-style messages ("Update roadmap") | stale for the last 3 months of activity |
| Plans | `docs/plans/` | compound-engineering plans and handoffs (frontmatter `status:`; R-ids, U-ids, "Deferred to Follow-Up Work") | 84 files / 24,657 lines | 2026-06-02 | 2026-07-30 | gsxdsm 159 of 161 | abandoned after July (statuses frozen) |
| Brainstorms / ideation | `docs/brainstorms/`, `docs/ideation/` | CE requirements docs | 5 + 2 files | 2026-06-02 | 2026-06-11 / 07-23 | gsxdsm | no |
| Solutions (learnings) | `docs/solutions/<category>/` | YAML-frontmatter post-mortems (symptoms, root_cause, tags) | 134 files / 13,702 lines; added Jun 49, Jul 38, Aug 27, Sep 5, Oct 16 | 2026-06-03 | 2026-10-23 | gsxdsm 292 of 311 commits, Fusion Agent 17 | yes |
| Flake register | `docs/solutions/test-failures/suite-only-flakes-observed-register.md` | first sighting of a flaky test, recorded before quarantine | 879 lines | 2026-08-01 `cced31208` | 2026-10-23 `8683b96e2` | gsxdsm 59 of 63 | yes, heavy |
| Quarantine ledger | `scripts/lib/test-quarantine.json` + `scripts/check-quarantine-ledger.mjs` | flaky tests excluded; deleted after 14 days | 3 entries | 2026-06-05 | 2026-10-05 | 147 commits | ratchet overdue at the stop (see P3) |
| Residual review findings | `docs/residual-review-findings/` | findings an autofix review did not fix, with ticket links | 4 files / 86 lines | 2026-06-04 | 2026-06-05 | gsxdsm | used for 2 days |
| Architecture and reference docs | `docs/architecture.md` (2,577 lines, 576 commits), `docs/testing.md` (1,179), `docs/contributing.md` (486), plus about 80 more top-level docs | where detail goes when it leaves AGENTS.md | 348 docs `.md` files | 2026-04-08 | 2026-10 | gsxdsm and Fusion | yes |
| One-off decision / design records | `docs/dag/adr-0001-dag-orchestration.md`, `docs/rfcs/FN-5719-…`, `docs/design/*`, `docs/findings/*`, `docs/reviews/*`, `docs/incidents/2026-05-23-lost-work-tasks.md`, `audit/`, `reports/` | ADR, RFC, investigations, incident | 1 to 7 files each | May–Jul | single-burst | Fusion agents / gsxdsm | not maintained |
| Docs index | `docs/README.md` + `packages/cli/src/__tests__/docs-readme-index.test.ts` | index of docs; the test requires a few entries | 172 lines | 2026-04-08 | 2026-08-23 | gsxdsm 50, Fusion 22 | partly; 9 top-level docs are unindexed |
| Changesets / changelog | `.changeset/*.md` (labelled `summary/category/dev`, linted by `check:changesets`), `CHANGELOG.md` (2,953 lines), `CHANGELOG-archive.md` (15,505 lines), `RELEASING.md` | per-change release record | 229 pending changesets at HEAD | 2026-03-26 | 2026-10-23 | agents (part of each task) | yes |
| FNXC intent comments | `FNXC:<Area> yyyy-MM-dd-hh:mm:` comments in code, tests and docs | "encode the requirements … into the code" | 24,239 occurrences in 4,514 files; 2,469 area tags | 2026-06-13 `e89a9aa5a` | 2026-10 | agents, on instruction | yes, plus a date gate |
| Ratchet / census baselines | `scripts/lib/*-baseline.json` (lifecycle-column census, SQL-column, move-target, lane-wiring, line-count, fnxc-future-dates, routes-modular, inert-sync-lane) | count of remaining legacy constructs; may only fall | e.g. lifecycle census 117 commits | Jun–Jul | Oct | agents | yes |
| CI | `.github/workflows/pr-checks.yml` (blocking: Lint, Typecheck, Build, Gate; lint job runs 12 ratchet checks), `full-suite.yml` (non-blocking 4-shard suite on main), plus release, desktop, mobile and threatcrush workflows | merge gate | 11 workflows / 3,213 lines | 2026-03-26 | 2026-12-03 | gsxdsm 82, dependabot 18, Fusion 15 | yes |
| Review bots | CodeRabbit (default config, no `.coderabbit.yaml`), Greptile (uses AGENTS.md as context), Copilot reviewer | PR review | CodeRabbit commented on 1,541 PRs, Greptile on 1,154, Copilot reviewer on 165 (GitHub search counts) | — | — | bots | yes, but they see only PR-landed work |
| GitHub issues | 12 default labels; about 2,100 of 2,128 issues unlabelled; no issue or PR templates (`.github/` has only actions, dependabot.yml, scripts, workflows) | mirror of board cards + external bug reports | 2,128 issues / 47 open | 2026-04 | 2026-12 | board sync + users | yes |
| The board itself | Fusion DB (`.fusion/`, gitignored; formerly `.kb/tasks`) | the real tracker: cards, PROMPT.md specs, missions, goals | not in git | — | — | agents + operator | yes (not inspectable) |

## How work flows
- Intake. The operator (or an agent) creates a card in plain language.
  - AGENTS.md@eaa4917 §Essential rules: "Create tasks directly by default … Do not create missions unless the human operator explicitly requests a mission" (added in `aa3480e96` and `1e7dd12cf`, both 2026-09-12).
- Specification. A planning (triage) agent writes `PROMPT.md`. Section names found in `packages/core/src/agents/agent-prompts.ts`@eaa4917:
  - `## Original Description` (the operator's words verbatim, since #2129 `8fe122d77` 2026-07-15) and `## What This Delivers` (plain-language summary, `c31c15a8c` FN-195 2026-08-27).
  - `## Before → After Transformation`, `## Steps`, `## File Scope`, `## Review Level`, `## Dependencies`.
  - For bug-class tasks: `## Symptom Verification` and `## Surface Enumeration` (FN-5893, `65ddb4d4f` 2026-06-02).
  - Plan Review is an agent gate that issues REVISE verdicts. A missing "What This Delivers" or Surface Enumeration section is a blocking REVISE (AGENTS.md §Spec Generation Hygiene; §Fix the Invariant).
- Sizing and handing out work. One card is one worktree and one branch.
  - Parallel agents are kept apart by file-scope leases, symbol locks (FN-8305 events in AGENTS.md §Run Audit), dependencies, and a squash-time "File-Scope invariant" (`FileScopeViolationError`).
  - Automatic task splitting existed and was removed (`eb3eeb887` FN-074, 2026-08-20, "remove task splitting and parent deletion").
  - Long efforts done outside the board, through Claude Code sessions, were sized by compound-engineering plans broken into units (U1…U12) with "handoff" docs between sessions (`docs/plans/2026-07-19-00{1..6}-*-handoff.md`, each with `supersedes:` front-matter).
  - Big mechanical migrations ran as "fleets" of stacked PRs that drive a census number down (#3077 "self-healing 25 → 11").
- Execution. Agents commit per step with `FN-NNNN:` subjects and `Fusion-Task-Id` trailers. AGENTS.md still documents `feat(FN-XXX):` as the convention; see P8.
- Review and merge. Inside the board: Code Review agent gate, then the thin trusted gate (Lint, Typecheck, Build, Gate), then squash-merge to main.
  - Most work never goes through a GitHub PR. 1,230 of 12,873 first-parent commits on main are PR merges (6 in Mar, 1 in Apr, 45 May, 165 Jun, 902 Jul, 81 Aug, 27 Sep, 2 Oct, 1 Dec). Measured with `git log --first-parent`, matching `(#N)$` or `Merge pull request`.
  - PRs, mostly from Claude Code sessions in July and from outside contributors, get CodeRabbit and Greptile. The agent answers the bots in first person (#2566: "Valid — a stale-closure bug I introduced. Fixed.").
- Release. A human-only `pnpm release` (AGENTS.md §Releasing: "Never run a release from inside a Fusion task").
- Follow-up. The GitHub mirror issue gets a "Done" comment with commit, files, merge time and "Target release" (#3690).

Unit of work 1: an external bug, issue to fix to changeset.
1. #3690 (chrisjpb, 2026-10-10) reports that the post-merge-verification gate is "unreachable by construction": the gate sits in the done column, but finalization requires its result before done. The report carries measurements (0 of 14 tasks ever got a result), two root paths, and a later comment titled "Recurrence".
2. A gsxdsm comment, "Fusion task: FN-9520 🚧 In progress", shows the board card was created and mirrored.
3. Fix commit `b3b833585` (2026-10-12, gsxdsm, "FN-9520: resume post-merge gates after proven manual landing"): 7 files, +153/−13, including three test files, `docs/workflow-steps.md`, and `.changeset/fn-9520-post-merge-gate-reachability.md` ("summary: Run required post-merge verification after a proven manual landing. category: fix"). Trailers: `Fusion-Task-Id: FN-9520`, `Co-authored-by: Fusion (runfusion.ai)`.
4. A "✅ Done … Merged: 2026-10-12T15:51:32Z … Target release: v0.79.0" comment closes the issue.
5. Follow-up: the gate had been introduced on 2026-09-22 (`f98115ec8` FN-9369 "require post-merge Full Suite evidence") and needed about 30 more commits in the next month (see P2). Ten days after FN-9520 came `d623cf82d` (2026-10-22, "stop unrelated test failures from blocking post-merge verification").
6. Inferred: the fix resumes gates after a manual landing rather than moving the gate out of the done column, so the circularity the reporter described may persist on the auto-merge path.

Unit of work 2: an architectural cutover through plan, handoffs, stacked PRs and a census.
1. Plan `docs/plans/2026-07-18-001-refactor-ir-driven-lifecycle-cutover-plan.md`@eaa4917 (374 lines, `status: active`). It has requirements R1–R12 (e.g. "R2. No engine lifecycle code selects a move target … by literal column id"), units U1–U12, an operator-specified "Benchmark column contract", and "Deferred to Follow-Up Work" (5 items, including "Capturing the landed design into docs/solutions/ and CONCEPTS.md (post-land /ce-compound)").
2. Six session handoff docs on 2026-07-19 chain `supersedes:` (`…-005-u10-flip-residual-handoff.md`: "the flip now costs 102"; `…-006-u10b-post-flip-handoff.md`: "U10b done — the flip landed").
3. PRs #2341 → #2342 → #2335 ("refactor(cutover 2/3) … legacy execution deleted", 80 files, "🤖 Generated with Claude Code"), merged 2026-07-19.
4. The R2 literal-column backlog was then made a CI ratchet. `scripts/lib/lifecycle-column-census-baseline.json` went from a column total of 854 (`8e211d187`, 2026-07-29) to 1 (`c66b434b7`, 07-31 11:29) to 0 (`0bdc9bf4f`, 07-31 11:42), rose briefly to 5 (`a8912ac1c`, 2026-08-30), and was 0 again from `92cd8b4ca` (2026-09-02) to HEAD; 163 literals were classified "deliberate" by `26f2a2080` (08-28).
5. CONCEPTS.md was corrected (#2545, `94e4b7453` 2026-07-29, "CONCEPTS.md taught the legacy enum as the model"). AGENTS.md gained tombstone notes ("U10 (R9): the pre-graph cutover machinery is DELETED and stays deleted", AGENTS.md@eaa4917 l.398).
6. The plan still says `status: active` and the handoffs say `status: ready` at HEAD.

## Findings by problem

### P1 Cannot tell what is done
- What they do:
  - The live board (kanban columns, per-card plan, reviews, diffs) is the primary status surface. It is the product, and its state is in a DB outside git.
  - A GitHub issue mirror posts In progress / Done comments with commit and target release (#1341, #3690).
  - Pending `.changeset/*.md` files (229 at HEAD) record what has landed since the last release.
  - Ratchet baselines show migration progress as a number (lifecycle census 854 → 0, see Unit 2).
  - The flake register's header counts open records ("This register has 6 active observation records …", register@eaa4917 l.20).
- Evidence that "Done" was not done:
  - `docs/incidents/2026-05-23-lost-work-tasks.md`@eaa4917: "a board audit found 14 tasks marked Done but missing from `main`". 9 were lost work needing re-execution. Three engine bugs caused it, one being `findLandedTaskCommit` blindly accepting the first `git log --grep` hit.
  - The answer was more machinery: landing evidence, merge proofs, `Fusion-Task-Id` trailers, and later required post-merge evidence gates (`f98115ec8` FN-9369).
- Static status documents decay:
  - ROADMAP.md was last edited 2026-07-26; 2,172 more commits landed after that (`git rev-list --count --after=...`).
  - 30 of 84 plans say `status: active`; 21 of those 30 were committed once and never updated; no plan was touched after 2026-07-30.
  - STRATEGY.md has one commit.
- Cost and limits:
  - From git alone there is no answer to "where does the project stand": the board DB is not versioned, and the static files are stale.
  - The mirror issues inflate the tracker: 1,522 automatic issues.
- The problem itself shows: yes. The May 23 incident, and plan statuses contradicting AGENTS.md (U10 handoff "ready" while AGENTS.md says U10 is deleted).

### P2 A fix keeps coming back
- What they do:
  - A standing rule, "Fix the Invariant, Not the Repro (FN-5893)": a bug spec must carry `## Symptom Verification` and `## Surface Enumeration`, and review must REVISE "any repro-only regression test" (AGENTS.md@eaa4917 l.207–218).
  - "A second quarantine in the same subsystem is a product-race smell" (l.174).
  - `docs/solutions/` post-mortems record recurring bugs.
- Evidence, from the repo's own motivating incidents, which I verified in git:
  - Streamed-sentence spacing was fixed three times in one day: `53e0741ac` FN-5787, `2140ab2dc` FN-5789, `feceedbf7` FN-5803 (all 2026-05-31).
  - Usage "Show hidden" was fixed four times: `944c03d49` FN-5797 (05-31), `91784d9ac` FN-5875, `3a5a3f203` FN-5919, `669a6ecfd` FN-5929 (06-02). #1341 body: "FN-5919 fixed the count↔button-visibility symptom, but the underlying hidden-state identity is still keyed by window LABEL".
  - A chevron removal took three tasks: `34d889f04` FN-6115, `17312c9fa` FN-6118, `981900052` FN-6123 (06-09).
  - `docs/solutions/ui-bugs/skill-autocomplete-highlight-reset-on-swr-revalidation.md`: "three prior stabilization commits (FN-5864, FN-5745, FN-5725) patched symptoms without finding the cause".
- Continuing after the rule:
  - The post-merge evidence gate (introduced 2026-09-22) drew about 30 follow-up commits by 2026-10-22. FN-9442 alone has at least 5 commits (`b87fef625`, `007ec83a9`, `7b035c0ab`, `c7e116ff7`, `7f111ff3f`).
  - The 229 pending changesets include 33 named `*recovery*`, `*reconcile*`, `*landed*` or `*post-merge*`.
  - #3690's reporter documents the wedge recurring on new cards.
- Cost: 1,973 recover/reconcile/stuck/wedge/stall commits. `self-healing.ts` is 17,916 lines. About 100 run-audit event bullets in AGENTS.md.
- Inferred: the dominant fix for a lifecycle bug is another reconciler sweep, which itself becomes a source of later fixes.
- This was named outright on 2026-05-13: "Fusion accumulated roughly ten reliability mechanisms over 30 days, and they interacted in unmodeled ways … Each layer was correct in isolation; the failure was their composition" (`fa0d504d8` AGENTS.md "Reliability Mechanism Governance" freeze). The freeze was lifted 6.7 hours later (`2908b0c4d` 17:58 the same day).
- The problem itself shows: yes, repeatedly.

### P3 Deferred things vanish
- What they do:
  - Plans carry a "Deferred to Follow-Up Work" section.
  - The compound-engineering autofix review writes `docs/residual-review-findings/<branch>.md` with a GitHub issue per finding.
  - The flake register with "first sighting" records, and the quarantine ledger with a 14-day deletion deadline enforced by `check:quarantine-ledger` in the Lint job. The PR-checks comment: "AGENTS.md states the deletion ratchet as policy … and nothing enforced it … It fires 5 days BEFORE the deadline".
  - The roadmap's "Planned work" list.
- Evidence that worked: `gsxdsm-custom-columns.md` listed 17 findings as #1401–#1417. All were fixed by commits citing them within hours (`45ce18954`, `cfc9bb5fd`, `afc72b6bb`, `010976cee`, `c21485a65`, `571768f03`, 2026-06-04 07:03–08:00 −0700). The issues were closed `completed` at 22:30Z that day.
- Evidence of decay:
  - `gsxdsm-step-inversion.md` lists 11 residual findings with no ticket links and one commit (`12560c421`). I found no follow-up commit naming them.
  - The residual-findings practice lasted two days.
  - The 2026-07-18 plan's deferred items stay in a plan whose status is frozen.
  - At HEAD the quarantine ledger holds entries dated 2026-09-29 (×2) and 2026-10-05. Their 14-day deletion deadlines (10-13, 10-19) passed before the last activity on 10-23, and the test files still exist (`git ls-tree HEAD -- <file>`).
  - Earlier the ratchet did run: `246a24426` (2026-10-02, "FN-9461: delete expired native test quarantine"). The register also records ownership decay: "FN-9146 … was archived on 2026-09-03 without a named successor. A register that names an archived owner as live lies about ownership".
- Cost: 63 commits on one 879-line register; a validator test pins its content (`scripts/__tests__/observed-flake-register.test.mjs`, cited in the register's FNXC note).
- The problem shows: yes. Mechanisms hold only while the human keeps paying attention.

### P4 The instructions keep growing
- What they do: one root `AGENTS.md`; `CLAUDE.md` is just `@AGENTS.md`. Periodic manual or agent compression moves detail to `docs/*.md`, and a "Reference docs (deeper detail)" pointer list of 20 docs remains.
- Size history (bytes; full table below) is a sawtooth:
  - 1,592 → 126,102 (2026-04-14) → 13,647 (04-15).
  - → 71,073 (05-17) → 8,586 (05-21).
  - → 75,326 (09-17).
- The cuts:
  - `bd48f1961` 2026-05-17 "docs: compress AGENTS.md (1028 → 449 lines)", which removed "changelog-style fix logs" and "Collapse three identical 5-tier Model Selection Hierarchy lists into one".
  - `d04c7803e` 2026-05-21 FN-5339 "trim AGENTS.md to essential rules, move detailed guidance to … agents.md, architecture.md, dashboard-guide.md, settings-reference.md, and testing.md". The receiving docs kept growing: architecture.md went 1,703 → 1,763 lines in that commit and is 2,577 at HEAD (633 on 2026-04-15); testing.md was created there at 99 lines and is 1,179 at HEAD.
- What regrew:
  - The "Run Audit" section is about 33 KB of 75 KB. It is roughly 98 event names, each tied to an FN id; 51 of them are also in `docs/run-audit.md` or `docs/architecture.md`, and the rest only in AGENTS.md. 12 more run-audit bullets sit misplaced after the FNXC section (l.480–491).
  - Long "Standing Rule" essays with motivating incidents.
  - 96 distinct FN ids are cited.
- Guards:
  - `scripts/__tests__/agents-md-invariants.test.mjs` requires anchors to stay (a minimum-content guard). It has no maximum.
  - `lazy-loaded-views-docs.test.ts` forces a 20-item view inventory to live in AGENTS.md.
  - Contrast: product prompts have size budgets (`agent-prompts.test.ts` l.436–437: fast triage prompt `< 7500` chars, `< 120` lines); AGENTS.md has none.
- Cost: an anchor guard made agents re-add text the owner deleted (see P6). Every new seam adds a bullet.
- The problem shows: yes, clearly. It regrew to its pre-trim size within about 4 months after each cut.

### P5 Cannot tell which part a change belongs to
- What they do:
  - Package boundaries are enforced by rules: static `@fusion/*` imports, "Never reintroduce the `engineModule = "@fusion/engine"` trick", DI for core.
  - `check:routes-modular` (domain route registrars with mount order as a tested contract).
  - `check:workspace-package-graph`.
  - `docs/workflow-policy-ownership-map.md` ("classifies current production branches before code is deleted … so … no legacy engine control path was left unowned").
  - `docs/dev-server-module-boundary-audit.md`.
  - Lifecycle "trait" ratchets (lane-wiring, move-target, SQL-column literals).
  - Surface enumeration for UI (desktop vs mobile, every provider bridge).
- Evidence the problem was real: the July "fleet" and "drift" PRs fix the same predicate in several layers. #2566: "`isTaskAgentActive` gated fresh-planner-activity on `column === "triage"` … drives the pulsing status badge, the agent-active row border, and the column header's executing count". The fix first touched one of the three callers, and Greptile caught the other two.
- The problem shows: yes, as UI-vs-engine-vs-store duplication of lifecycle rules (#2975 title: "role resolution was half-done in two shared lifecycle predicates").

### P6 Decisions do not persist
- What they do:
  - FNXC dated comments at the code site (24,239). "Operator decision" notes in HTML comments inside AGENTS.md (e.g. l.157–159: "FNXC:FleetClaims … is REMOVED … Operator decision: file-scope conflict detection must only consider Fusion's own board").
  - Tombstone tests for deleted machinery (`legacy-tombstones.test.ts`).
  - One ADR (`docs/dag/adr-0001-dag-orchestration.md`, May) and one RFC; neither format was repeated.
  - `docs/solutions/` learnings; CONCEPTS.md.
- Evidence of settled questions reopening:
  - `scripts/check-file-line-count.mjs`@eaa4917 header. FN-6871 "corrects the stale premise that line-count drift blocks `pnpm test`", and FN-6917 and FN-7013 each "re-confirms the `pnpm test`-blocking premise is stale". A 2,000-line cap "may shrink but never grow" was re-ratcheted upward by FN-6849, FN-6871, FN-6917, FN-7013, FN-7035, FN-7046 and FN-7050 within 5 days (2026-06-21 to 06-25), and the check is `continue-on-error` in full-suite.yml.
  - The "Buttons Are Frozen" directive flip-flopped:
    - The owner added it (`2908b0c4d`, 05-13), and FN-5339 pinned it as a required anchor in the invariants test (`d04c7803e`, 05-21).
    - The owner deleted it (`9a58c8efa` 06-02 "Clean up agents"). Unrelated agent tasks re-added it to satisfy the test (`de7847c44` FN-5927 "categorize pnpm build scripts", 06-03; `8bc3d7b0a` FN-6042 "raise dependency security floors", 06-08). The owner deleted it again (`3a62b6820` 06-03, `733489b01` 06-09 "Agent").
    - The anchors were finally dropped (`1fddc7ace` FN-6373, 06-13: "Remove obsolete AGENTS button-freeze anchors").
    - The same mechanism was later codified as a rule (AGENTS.md l.220–235, "Tests Assert Behavior, Never Source Text Or Comments", measured 2026-08-23: a test pinned `FNXC:GrokCliRouting 2026-07-15-10:17`, and "the fix applied was to restore the comment").
  - Beads was documented by an agent after the owner had removed it (`e7bb23be6` FN-6330, 06-12 19:34, after `5301e16ff` 00:06).
- The problem shows: yes. Agents treat pinned text as ground truth and resurrect reversed decisions.

### P7 The product drifts from the intent
- What they do at task level:
  - Verbatim `## Original Description` kept at the top of every generated spec (#2129: "so executors always see the source request even after Mission/Steps rewrites").
  - `## What This Delivers` "in plain product language with no file paths … so an operator can confirm intent at a glance; Plan Review treats a missing or jargon-only summary as a blocking REVISE" (AGENTS.md l.38).
  - "Spec lock" fingerprints on the approved plan (changesets `fn-9270-spec-lock-original-description.md`, `spec-lock-aliases.md`).
  - "ALL of the important user facing requirements sent by the user must be written as comments somewhere in the codebase" (AGENTS.md l.466, FNXC rule).
- What they do at project level: STRATEGY.md (tracks and metrics), ROADMAP.md, the product's Goals (hard cap of 5 active goals, `docs/goals-refinement-gate.md`) and Missions with validator assertions. See the hypothesis section.
- Evidence of drift: the 2026-07-18 plan's Problem Frame begins "A user report (verified against the code) demonstrated three architectural failures of the current mixed state … Review Levels (0–3) are vestigial". The configured intent (review levels) had silently stopped being executed.
- Late-August removal wave, about 30 `remove` commits Aug 15–Sep 30:
  - task splitting (FN-074), force-promote (FN-245), task creation controls (FN-234), task move affordances (FN-198), task archiving, `fn research` CLI (FN-9331).
  - Inferred: features built faster than the owner wanted them were being cut back.
- The problem shows: partly. Intent protection works at card level. At project level the static documents went stale.

### P8 Documents drift from the code
- What they do: many drift guards.
  - `agents-md-invariants` (all `./docs/*.md` links in AGENTS.md resolve), `docs-readme-index.test.ts`, `lazy-loaded-views-docs.test.ts`, `dashboard-guide.test.ts`.
  - `check-runtime-skill-loader-drift.mjs`, `check:plugin-interop-drift`, `check-prerebase-inert.mjs` (fails unless three docs are updated together).
  - "A Behavior Change Owns Every Test That Asserts The Old Behavior" (AGENTS.md l.237).
  - 62 test files reference `docs/*.md`; 51 reference AGENTS.md.
- Checks I made against the code:
  - (a) AGENTS.md says CI blocks on "exactly Lint, Typecheck, Build, and Gate". This matches the four jobs in `pr-checks.yml`@eaa4917 (l.33, 99, 134, 193). The Lint job additionally runs 12 ratchet checks.
  - (b) AGENTS.md §Git Conventions prescribes `feat(FN-XXX):` prefixes. Real subjects switched to `FN-XXXX: …` in June (`type(FN-…):` form: Jun 204 vs `FN-…:` 1,264; Oct 16 vs 104). The doc is stale.
  - (c) AGENTS.md says `check-no-comment-assertions-in-tests.mjs` runs in `pretest`, `pretest:full` and `test:gate:static`. True (`package.json`@eaa4917).
  - (d) Plan statuses contradict AGENTS.md: the U10 handoff is `status: ready` while AGENTS.md l.398 says U10 is deleted.
  - (e) 9 top-level docs are not linked from `docs/README.md` (e.g. `fn-4172-heartbeat-investigation.md`, `roadmap-plugin-verification.md`, `testing-suite-quality-prd.md`).
  - (f) ROADMAP lists "Paperclip Fusion plugin" as planned while `plugins/fusion-plugin-paperclip-runtime` exists since `866e7cdb7` (2026-04-22). This may be a different integration; ambiguous.
- #3284 (gsxdsm-authored, 2026-08-01): "111 FNXC stamps are dated days-to-weeks in the future, and the baseline tolerates all of them", including a stamp "79.0" days ahead in `0000_initial.sql`.
- Cost: the FNXC date gate needed 7 fix commits on 07-30/31 alone ("the fnxc check WROTE to the tree it was checking — nine PRs chased three defects", `9abec9f23`).
- The problem shows: yes, though drift guards catch the mechanical part.

### P9 Work is badly sized or handed out
- What they do:
  - One worktree per card; file-scope leases and symbol locks; dependencies.
  - "Smart-prefer-main overlap guard", scope-partitioned AI merge (AGENTS.md §Merging, rules 7–8).
  - Session handoff docs for long arcs.
  - Stacked PRs with explicit merge order (#2342: "Merge order: #2341 → this → #2335").
- Evidence:
  - Lost work through wrong merge targets (incident 2026-05-23).
  - A PR-claim mechanism (`scripts/check-file-claimed.mjs`, added 2026-07-31) parked board tasks on unrelated PRs and was removed after 2 days (`1e7f510ee` 2026-08-02: "FN-8728 parked on unrelated PR #2398").
  - Task splitting was removed (FN-074).
  - Missions: agents created mission hierarchies "as a workaround", which led to the 2026-09-12 prohibition (AGENTS.md l.5–7).
  - Inferred: two boards were driving the repo concurrently from late August. `Fusion Agent` commits use FN-1…FN-3xx (e.g. `eb3eeb887` FN-074) while gsxdsm-authored board commits use FN-9xxx; changesets have both `fn-282…` and `fn-9242…`.
  - #2566 was closed with "Closing as **fully landed**, not abandoned.", because a stacked PR's squash carried its commits.
- The problem shows: yes.

### P10 Cannot trust the output
- What they do:
  - Layered agent gates inside the product: Plan Review, Code Review with REVISE verdicts, convergence and arbitration (`task:review-convergence-human-escalation`).
  - A "thin and trusted" merge gate: "A red gate means a real problem; a red non-blocking run is information" (AGENTS.md l.138).
  - The full suite is non-blocking. Required post-merge Full Suite evidence was added in September.
  - Mutation-style proof in agent PR bodies (#3077: "MUTATION: restoring the `in-progress` literal fails the renamed-lane case").
  - Anti-appeasement rules for flaky tests (no widened timeouts or retries, enforced by `check-no-test-timeout-appeasement.mjs`).
  - Review bots on PRs; human approval for merge and PR (`autoMerge: false` keeps in-review terminal until a human merges).
- Evidence the gates are needed:
  - #2566: the agent's own test "passed with the conversion reverted".
  - AGENTS.md l.252: "297 failing tests, of which ~135 traced to exactly five behavior changes whose tests were never updated … Every one of those changes passed its own targeted verification".
  - The 14 Done-but-missing tasks.
- Limits:
  - About 90% of main's history landed without a PR, so the bots never saw it.
  - HEAD's last PR (#3738) merged with Lint failing: check-run annotation "Empty block statement" in `packages/engine/src/self-healing.ts`, merged by gsxdsm.
  - CodeRabbit was rate-limited on busy days (#2566 comment: "Review limit reached").
- The problem shows: yes.

### P11 Overwhelm over time
- What they do:
  - Weekly report-only dashboards: `docs/test-velocity-baseline.md` (29 commits, Jun 17–Sep 30) and test-value audits.
  - Ratchets that make progress a single number.
  - Freezes and standing directives (a reliability-layer freeze, buttons frozen).
  - Periodic AGENTS.md compression.
- Evidence:
  - Commit volume peaked at 4,328 in May (about 140 per day) with three agent identities active.
  - The owner wrote a same-day freeze on new reliability layers and then lifted it.
  - Static planning artefacts (plans, roadmap, strategy) stopped being updated after July.
  - The register shows ownership falling through ("archived without a named successor").
  - Activity fell to 282 commits in September, 128 in October, then nothing but dependabot.
  - Inferred: the attention budget, not tooling, limited how many standing records could be kept true. The repository gives no stated reason for the slowdown.
- The problem shows: plausibly; not stated by the owner.

### P12 Document sprawl
- What they do: a docs index with a required-entries test; AGENTS.md pointer list; YAML-frontmatter categories in `docs/solutions/`.
- Evidence:
  - 348 markdown files under `docs/` (24 in Apr → 348 by Oct).
  - 11 one-off doc genres: plans, brainstorms, ideation, solutions, residual-review-findings, dag, design, findings, reviews, rfcs, incidents; plus root-level `audit/` and `reports/` with one file each.
  - Several near-duplicate investigations (`fn-4172-heartbeat-investigation.md`, `fn-4404-heartbeat-investigation.md`).
  - Two "better changelog" plans dated one day apart (`2026-06-23-003-feat-better-changelog-plan.md` draft, `2026-06-24-001-feat-better-changelog-plan.md` blank status).
  - 24,239 FNXC comments now act as a second documentation layer inside code; 5,583 of them are in tests.
- The problem shows: yes.

### Other: Gates that themselves need gating
- Every new guard spawned its own fix stream:
  - the FNXC date gate (7 fixes in 2 days);
  - census ratchets that "WROTE to the tree it was checking" (#3289, `65af9fd69`; the same defect in the fnxc check, #3287, `9abec9f23`);
  - a lifecycle ratchet that "was advisory until now … three PRs lowered counts without re-recording" (pr-checks.yml comment);
  - the observed-flake register, guarded by a validator test that pins its text.
- Inferred: this is the cost side of "enforce every rule mechanically".

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis
The repository does this in four layers, with very different durability.
1. Project-level wishes are written but not checked.
   - `STRATEGY.md` (2026-06-02, one commit) states the target user ("The solo developer juggling 10 Claude Code terminals …"), five metrics and four tracks. Plans and brainstorms cite it until `docs/plans/2026-07-26-001-refactor-workflow-owned-lifecycle-plan.md`, and nothing after that does. I found no commit that measures the product against those metrics.
   - `ROADMAP.md` holds 15 "Planned" and 9 "Done" bullets with no links to tasks, edited by hand through 2026-07-26 and then left. The scouting note called it hand-edited; confirmed.
2. Plan-level requirements with checklists. Compound-engineering plans number requirements (R1…), units (U1…), and "Deferred to Follow-Up Work".
   - `docs/custom-workflow-reliability-acceptance-map.md` (for goal `G-MPW67VQR-0001-97S3`) "translates the MVP framing … into measurable criteria" with an MVP/nice-to-have split. `docs/dag/requirements-matrix.md` maps capability to operator need to mechanism.
   - `docs/goals-refinement-gate.md` defines evidence a goal slice needs before it may start ("Slice 4 stays pending and intentionally under-specified until Slices 1–3 produce observed pain from real use").
   - These are closest to the hypothesis. They were written once (1–4 commits each, May–June) and never re-scored.
   - Plan statuses froze: 30 `active` at HEAD, the latest dated July.
3. Decision-to-countdown ratchets. This was the most effective and partly matches the hypothesis.
   - Example: decision R2, "No engine lifecycle code selects a move target … by literal column id".
   - A census script measures every place the code does not fit (854 sites on 2026-07-29).
   - The baseline file is the checklist. CI forbids it from rising, and stacked PRs drive it to 0 by 2026-07-31 (`0bdc9bf4f`); apart from a brief rise to 5 (`a8912ac1c`, 2026-08-30, back to 0 at `92cd8b4ca`, 2026-09-02) it stays 0, and by 2026-08-28 (`26f2a2080`) 163 sites are explicitly classified "deliberate".
   - The same pattern exists for SQL-column literals, move targets, lane wiring and line counts. The line-count version decayed: it was re-raised repeatedly and made non-blocking.
4. Task-level intent checks run on every card through PROMPT.md "Original Description" + "What This Delivers" + Plan Review REVISE + spec lock.
   - Separately, intent is written into code via FNXC comments ("encode the requirements of the system … into the code so it's clearer later why"; 24,239 comments). Nothing checks FNXC content against behavior; the only check is date sanity.
5. In the product itself, the hypothesis is implemented as a feature.
   - Missions → milestones → slices → features carry acceptance criteria that auto-generate `MissionContractAssertion`s.
   - A validator agent scores them. A `MilestoneValidationRollup` shows totals for passed, failed, blocked, pending and unlinked, with states `not_started`/`needs_coverage`/`ready`/`passed`/`failed`/`blocked` (`docs/missions.md`@eaa4917 l.469–560).
   - Failures generate fix features (changeset `fn-9267-generated-fix-feature-flip-flop.md`).
   - For Fusion's own development this is barely visible in git: 3 mission ids and a handful of goal ids in docs or commits, because state lives in the DB.
   - On 2026-09-12 the owner forbade agents from creating missions unless asked (`aa3480e96`). Inferred: the hierarchy was being over-generated.
- Verdict: partly present.
  - Intent recorded once in prose (strategy, roadmap, plans, acceptance maps) went stale within weeks.
  - Intent turned into a mechanically counted checklist (census ratchets) stayed true and drove work to completion.
  - The product's mission-validation design is a full implementation of the hypothesis, but its use on this repo cannot be audited from git.

## Instruction files in detail
Size of AGENTS.md over time. Each row is that month's maximum and end-of-month size, from `git show <c>:AGENTS.md | wc -lc` over all 459 commits.

| month | max lines | max bytes | end lines | end bytes | events |
|---|---|---|---|---|---|
| 2026-03 | 1,158 | 48,457 | 1,158 | 48,457 | created 03-27 at 48 lines (`62e80abe9`, Dustin Byrne) |
| 2026-04 | 2,809 | 126,102 (04-14) | 764 | 39,313 | 04-15 `abd51a77f` FN-1837 cut to 299 lines / 13,647 B |
| 2026-05 | 1,028 | 71,073 | 215 | 13,712 | 05-13 freeze added and lifted; 05-17 `bd48f1961` compress 1028→449; 05-21 `d04c7803e` FN-5339 cut to 192 lines / 8,586 B |
| 2026-06 | 339 | 25,188 | 307 | 25,188 | 06-11 `b9ec794f4` `bd init` adds 113 lines of Beads; 06-12 removed; 06-13 FNXC rule `e89a9aa5a` |
| 2026-07 | 409 | 50,542 | 409 | 50,542 | 07-15 worktree rule relaxed `3748eca07` |
| 2026-08 | 480 | 71,985 | 480 | 70,954 | Run Audit grows; tests-must-not-assert-comments rule |
| 2026-09 | 491 | 75,326 | 491 | 75,326 | 09-12 mission prohibition; last change 09-17 |

- Structure at HEAD:
  - Essential rules (missions, lifecycle containment).
  - Standing Rules (main vs worktrees; flaky-test quarantine; no slow tests; scoped verification; reuse design tokens; no nested components; fix the invariant; tests assert behavior; a behavior change owns old tests).
  - Spec hygiene; changesets; releasing; package structure; testing commands.
  - Engine process rules; git conventions; merging (9 numbered rules).
  - Run Audit event catalogue (about 33 KB).
  - Reference docs (20 pointers); lazy-loaded views inventory; the FNXC_LOG rule, in the owner's own voice ("I want you to …"), followed by 12 misplaced run-audit bullets.
- Layering: none by directory. There is no nested AGENTS.md. Detail is pushed to `docs/` (agents.md, architecture.md, testing.md, settings-reference.md, dashboard-guide.md). Agent-facing product skills live separately in `packages/cli/skill/fusion` (2,312 lines), and executor/triage prompts in `packages/core/src/agents/agent-prompts.ts` (1,526 lines, with size-budget tests).
- What was moved out:
  - Per-FN fix histories, API tables, the styling token tables ("styles.css is source of truth"), and the endpoint table (`bd48f1961`).
  - Detailed guidance went to five docs (FN-5339).
  - Beads workflow (`43456664c`), the claim-check rule (`1e7f510ee`), the release-authorization gate ("was removed because it over-fired … this instruction replaces it", AGENTS.md l.99).
- Why it regrows:
  - Each incident adds a "Standing Rule" with "Motivating incidents" paragraphs, measured to the date.
  - Each new run-audit event gets a bullet.
  - Tests pin anchors and inventories into the file.
  - Agents edit it as part of tasks: 156 of 459 commits come from Fusion identities.

## What the human reads and what is trusted
- The owner writes:
  - Terse AGENTS.md edits ("Update Agents", "Clean up agents", "Agent").
  - ROADMAP and STRATEGY.
  - "Operator decision" notes, written by agents from the owner's chat, recorded in FNXC comments.
- The owner reads (per the design):
  - The board card, with "What This Delivers" written "so an operator can confirm intent at a glance".
  - Plan and review verdicts.
  - The red/green thin gate.
  - Merge approvals when `autoMerge` is off.
- The owner trusts without reading: board-internal agent reviews and the thin gate. About 90% of main landed without a PR.
- PR-borne work gets CodeRabbit, Greptile and, on contributor PRs, a human review. Examples: #1165 approved by gsxdsm; #3470 reviewed by two bots and a gsxdsm comment.
- Releases are human-only, by rule and an interactive confirmation (`19e9f5bc8` "require interactive confirm; drop authorized/--yes skips").
- Trust was explicitly lowered for:
  - tests that only check text (two rules);
  - flakes (quarantine on sight);
  - agent self-reports of landing (merge proofs, trailers line-anchored after the lost-work incident).

## How practices changed over time
- 2026-03-25:
  - Started as "hai board" from `dustinbyrne/kb`.
  - Taskplane config added and removed the same day (`4929694e6`, `e2ebafc1c`); the taskplane-style PROMPT.md spec and step tracking stayed (`8a2a5ac14`).
  - `.pi/agents` and skills added.
- 2026-03-27: AGENTS.md created (48 lines). Grew to 2,809 lines by 04-14.
- 2026-03/04: task specs committed in git (`.kb/tasks`, `.fusion/tasks`; about 1,120 md files).
- 2026-04-11/12: Factory droid "missions" validation (`.factory/validation/*/scrutiny`) tried.
- 2026-04-12: all local state removed from git (`abdcc15d0`, `a7cd1386a` 04-22).
- 2026-04-15: first AGENTS.md cut (126 KB → 14 KB).
- 2026-05-13: the reliability-layer freeze (11:17) and its lift (17:58); the "Buttons Are Frozen" directive.
- 2026-05-15–22: the `Fusion (runfusion.ai)` identity commits 1,257 times in 8 days (May peak). 05-17 and 05-21 AGENTS.md compressions. 05-23 lost-work incident doc.
- 2026-06-02/03: compound-engineering adopted: STRATEGY.md, `docs/brainstorms`, `docs/plans`, `docs/solutions`, CONCEPTS.md, residual review findings (06-04/05). Fix-the-invariant rule (06-02).
- 2026-06-04: thin trusted merge gate plan; full suite made non-blocking. 06-05: quarantine ledger.
- 2026-06-11/12: Beads tried for about 27 minutes (`b9ec794f4` → `5301e16ff`), then its guidance removed (`43456664c`).
- 2026-06-13: FNXC intent-comment rule. 06-21: line-count cap ratchet.
- 2026-07: GitHub-PR-heavy month (902 PR merges) with Claude Code sessions. Plan handoffs 07-19. Census ratchets 07-29 to 08-28. 07-31 FNXC date gate fixes. 07-31 to 08-02 PR-claim check added and removed.
- 2026-08-01: flake register. 08-20 to 09: feature-removal wave. 08-23/24: "tests assert behavior" and "behavior change owns old tests" rules. 08-27: "What This Delivers".
- 2026-09-12: agents barred from creating missions. 09-22: required post-merge evidence gate, then about 30 fix commits.
- 2026-10-23: last real commit.

## Tried and abandoned
- Taskplane runtime config. Introduced and dropped 2026-03-25 (`4929694e6`, `e2ebafc1c`). Replaced by Fusion's own engine with taskplane-style PROMPT.md specs. Stated reason: none.
- Task specs and task state committed in git (`.kb/tasks`, `.fusion/tasks`, `kb.db`). Present Mar to Apr. Removed 2026-04-12 (`abdcc15d0` "chore: remove local state from git") and 04-22 (`a7cd1386a` "stop tracking local-only artifacts"). Replaced by a DB plus task documents (`fn_task_document_write`). AGENTS.md now says "Never force-add ignored artifacts (for example `git add -f .fusion/...`)".
- Factory droid mission validation (`.factory/`). 2026-04-09/11 to 04-12. Deleted in the same local-state purge. Replaced by Fusion's own mission validator.
- The reliability-layer governance freeze. Added `fa0d504d8` and lifted `2908b0c4d` on the same day (2026-05-13). Its reason stated in the doc: "composition failure". No stated reason for the lift.
- "Buttons Are Frozen" standing directive. 2026-05-13 to 2026-06-09, after two re-additions by agent tasks (`de7847c44`, `8bc3d7b0a`). The pinning test anchor was dropped 06-13 (`1fddc7ace`).
- Beads (`bd`) issue tracking. Evaluated 2026-05-04 (`ea3fd53ae`, 501-line doc). Initialized 06-11 23:39, removed 06-12 00:06, guidance purged 06-12 (`43456664c` FN-6331). The board stayed the tracker. ROADMAP still lists "Import from Beads" as a product feature.
- Residual-review-findings files. 2026-06-04 and 06-05 only. Inferred: not needed once findings went to issues or the board, or the CE autofix review stopped being run.
- Compound-engineering plan and brainstorm cadence. 2026-06-02 to 07-30. No plan after that; statuses frozen. Still in use: `docs/solutions/` (16 new in October).
- The PR file-claim check (`scripts/check-file-claimed.mjs`). 2026-07-31 to 08-02 (`1e7f510ee`). "Caused board tasks to park blocked on unrelated open PRs".
- The engine release-authorization gate. Replaced by an AGENTS.md instruction "because it over-fired on specs that merely mentioned release tooling" (AGENTS.md l.99). Date not traced.
- Automatic task splitting. Removed 2026-08-20 (`eb3eeb887` FN-074).
- Autonomous mission creation. Restricted 2026-09-12 (`aa3480e96`).
- The line-count cap as a blocking check. Removed from pretest by FN-5048 and kept only as a `continue-on-error` audit (`check-file-line-count.mjs` header).

## Claims versus evidence
- Author says (README): "Smart merge controls: Passing every gate? Fusion squash-merges and moves on." Backed: squash default (AGENTS.md §Merging rule 2), and 90% of main landed outside PRs.
- Author says: "merge/PR and destructive actions always require explicit human confirmation". Partly backed. Releases need interactive confirmation (`19e9f5bc8`). Squash-merges to main proceed without a human action whenever `autoMerge` is on (README: "inherit the live global auto-merge default"). I did not establish the shipped default value.
- AGENTS.md: "A quarantined test is DELETED after 14 days". Contradicted at HEAD: 3 overdue entries; enforcement depends on PRs being opened.
- AGENTS.md: "Commit prefixes: `feat(FN-XXX):`". Contradicted by practice since June.
- AGENTS.md: "Every squash commit must overlap task `## File Scope`". Not verifiable from git; the File Scope lives in the DB.
- `docs/incidents/2026-05-23`: "all three are fixed in this sweep so the same patterns can't reproduce". Later landing and merge-recovery fixes continue through October (`fn-9381-merge-boundary-recovery.md`, `recover-landed-remote-delivery.md`), though not necessarily the same three bugs.
- The scouting notes ("75 KB AGENTS.md, a flake register in docs/solutions, a hand-edited ROADMAP.md and frozen plan statuses") are all confirmed: 75,326 bytes; an 879-line register; 11 gsxdsm-only ROADMAP commits; 30 `active` plans untouched since July.

## Costs, limits, and what does not transfer
- This is a tool-builder dogfooding a tool. Many practices are product features (lifecycle gates, run-audit events, missions, validators). They work because the owner can change the orchestrator when it misbehaves, and they consume a large part of the codebase: self-healing alone is 17.9k lines. A person steering off-the-shelf agents cannot copy that.
- What transfers:
  - Thin trusted gate plus a non-blocking full suite.
  - Quarantine-on-sight with a deletion deadline enforced in CI.
  - Census ratchets as a migration checklist.
  - A verbatim original request plus a plain-language "What This Delivers" in each spec.
  - "Fix the invariant, not the repro" with surface enumeration.
  - The rule that tests never assert comments or prose.
- What breaks:
  - At about 140 commits per day, every human-kept record (roadmap, plan status, register owners) went stale within weeks.
  - Instruction compression held about 4 months per cycle.
  - Rules pinned by tests make agents resurrect reversed decisions.
  - Every new gate needs its own fixes.
- Suits: a single owner with very high agent throughput who will build tooling.
- Does not suit: teams needing auditable status in git, because the tracker is an unversioned DB; or anyone without capacity to keep the ratchets and registers owned.

## Notable excerpts
- AGENTS.md@eaa4917 l.458, 461, 466 (owner's voice): "I want you to add comments describing the date of the change … and describing the requirements or the change in requirements that made you implement certain functionality." / "I want you to write FNXC:Area-of-product in front of all your comments so they can be grepped." / "Keep in mind that ALL of the important user facing requirements sent by the user must be written as comments somewhere in the codebase."
- AGENTS.md l.224: "the cheapest way to make that failure go away is the worst possible action: **re-adding a comment to shipped source purely to satisfy a test.**"
- AGENTS.md l.171: "**Agents must never appease a flaky test.** No widened timeouts, no added retries, no loosened or deleted assertions … Appeasement drains the test's signal and is how the suite rotted last time."
- `fa0d504d8` (2026-05-13), AGENTS.md: "Fusion accumulated roughly ten reliability mechanisms over 30 days, and they interacted in unmodeled ways … Each layer was correct in isolation; the failure was their composition."
- pr-checks.yml@eaa4917 l.91–95: "AGENTS.md states the deletion ratchet as policy … and nothing enforced it … It fires 5 days BEFORE the deadline so the choice is still delete-or-rescue rather than an overdue entry."
- `bd48f1961` message: "Compress fix-log-style sections into contracts: Architecture: enumerate invariants instead of per-FN fix history".
- Flake register FNXC note (2026-09-03): "A register that names an archived owner as live lies about ownership".
- #3284: "The FNXC record is this project's why-does-this-exist trail … 111 of them are wrong in the one direction that cannot be a rounding error."

## Practice table
| practice | problems | introduced | status today | citation |
|---|---|---|---|---|
| Single root AGENTS.md + `@AGENTS.md` CLAUDE.md | P4 | 2026-03-27 / 06-21 | in use, 75 KB | AGENTS.md@eaa4917 |
| Periodic AGENTS.md compression, detail moved to docs/ | P4, P12 | 2026-04-15 | changed (last cut 05-21; regrew) | `abd51a77f`, `bd48f1961`, `d04c7803e` |
| AGENTS.md anchor/link invariant test | P8, P4 | 2026-05-21 | in use (caused resurrection, P6) | `scripts/__tests__/agents-md-invariants.test.mjs` |
| FNXC dated intent comments in code | P6, P7, P8 | 2026-06-13 | in use, 24k comments | `e89a9aa5a`; AGENTS.md l.457 |
| FNXC future-date gate | P8 | 2026-07-30 | in use | `scripts/check-fnxc-future-dates.mjs`, #3284 |
| Tests must not assert comments/prose | P6, P10 | 2026-08-23 | in use, enforced | AGENTS.md l.220; `check-no-comment-assertions-in-tests.mjs` |
| Behavior change owns old tests | P2, P10 | 2026-08-23/24 | in use (review-enforced) | AGENTS.md l.237 |
| Fix the invariant; Symptom Verification + Surface Enumeration in spec | P2, P5 | 2026-06-02 | in use | `65ddb4d4f` FN-5893; AGENTS.md l.207 |
| Verbatim Original Description + What This Delivers + spec lock | P7, P10 | 2026-07-15 / 08-27 | in use | #2129 `8fe122d77`; `c31c15a8c` |
| Thin trusted merge gate; full suite non-blocking | P10, P11 | 2026-06-04 | in use | pr-checks.yml header; plan 2026-06-04-001 |
| Required post-merge Full Suite evidence gate | P1, P10 | 2026-09-22 | in use, many follow-up fixes | `f98115ec8`; #3690 |
| Quarantine-on-sight ledger with 14-day deletion | P2, P3, P10 | 2026-06-05 | in use; overdue at stop | `scripts/lib/test-quarantine.json` |
| First-sighting flake register | P3, P2 | 2026-08-01 | in use | `docs/solutions/test-failures/suite-only-flakes-observed-register.md` |
| docs/solutions YAML learnings | P2, P6 | 2026-06-03 | in use (134 files) | `docs/solutions/` |
| Compound-engineering plans with R/U ids and deferred lists | P1, P3, P7, P9 | 2026-06-02 | abandoned after 07-30 (frozen statuses) | `docs/plans/` |
| Session handoff docs with `supersedes:` | P9, P11 | 2026-07-19 | abandoned | `docs/plans/2026-07-19-00*-handoff.md` |
| Residual review findings → GitHub issues | P3, P10 | 2026-06-04 | abandoned after 2 days | `docs/residual-review-findings/`, #1401–#1417 |
| Census/ratchet baselines as migration countdown | P1, P5, P7 | 2026-06-21 (line count), 07-29 (lifecycle) | in use; line-count variant decayed | `scripts/lib/lifecycle-column-census-baseline.json` |
| STRATEGY.md anchor | P7 | 2026-06-02 | written once | `8666c9fdc` |
| Hand-kept ROADMAP planned/done | P1, P7 | 2026-07-02 | stale since 07-26 | ROADMAP.md |
| Board-as-tracker with GitHub issue mirror and status comments | P1, P3 | ~2026-05 (FN-4142 issue #90) | in use | #1341, #3690 |
| Task-Id / Lineage trailers; line-anchored landed-commit matching | P1, P10 | 2026-04/05 | in use | AGENTS.md §Git Conventions; incident 2026-05-23 |
| Labelled changesets linted in CI | P1, P8 | 2026-03-26 (format later) | in use | `.changeset/`, `check:changesets` |
| Standing freezes/directives in AGENTS.md | P11, P6 | 2026-05-13 | abandoned (both) | `fa0d504d8`, `2908b0c4d`, `733489b01` |
| Mission hierarchy for intake | P9, P7 | 2026-04 | restricted 2026-09-12 | `aa3480e96` |
| Beads issue tracker | P3, P9 | 2026-06-11 | abandoned within 27 min | `b9ec794f4`, `5301e16ff` |
| Tasks/specs committed in git | P1 | 2026-03 | abandoned 2026-04-12 | `abdcc15d0` |
| PR file-claim blocker | P9 | 2026-07-31 | abandoned 08-02 | `1e7f510ee` |
| Automatic task splitting | P9 | before 2026-08 | abandoned 08-20 | `eb3eeb887` |
| Review bots (CodeRabbit, Greptile w/ AGENTS.md context) | P10 | ~2026-05/06 | in use on PRs only | #2566, #3077 |
| Human-only interactive release | P10 | 2026-03 (tightened 08-02) | in use | AGENTS.md §Releasing; `19e9f5bc8` |

## Open questions and thin evidence
- The real tracker (board DB: PROMPT.md specs, missions, goals, validator rollups) is not in git. How much the owner used missions and goals to steer Fusion's own development cannot be measured: only 3 mission ids and about 3 goal ids appear in git.
- Human versus agent share among the 2,051 unmarked commits is unknown. gsxdsm-authored board commits carry `Co-authored-by: Fusion`, but many terse gsxdsm commits have no marker.
- The two-board inference (FN-2xx by `Fusion Agent` alongside FN-9xxx by gsxdsm from late August) rests on numbering only.
- Why activity stopped after 2026-10-23 is not stated anywhere in the repo.
- Issue and PR author tallies come from a CSV parse of `gh-axi` list output with some quoting noise; they are approximate (±1%). Review-bot counts are GitHub search totals and may count PRs where the bot only posted a skip or rate-limit notice (as on #3077 and #2566).
- I did not read the 2026-07 PR stack beyond the samples. Whether the residual findings in `gsxdsm-step-inversion.md` were fixed under other names is not established.
- ROADMAP "Paperclip Fusion plugin" versus the existing paperclip runtime plugin is ambiguous; it may be a different integration.
