# voonhous/crforge
A deterministic, tick-exact Clash Royale battle simulator in Java (battle core, LibGDX debug visualiser, reinforcement-learning environment with a Python package), held tick by tick to battles recorded in the real game.

## Studied
- URL: https://github.com/voonhous/crforge
- HEAD studied: `ae8017e6` (2026-12-09 19:39 +0800, "feat: play the evolved Battle Ram's follow-up charged hits (#960)"), branch `main`.
- Clone: full clone (repo size 38,198 KB per `gh-axi api repos/voonhous/crforge --jq .size`), at /tmp/claude-1000/s/562493055157/scratchpad/repos/voonhous-crforge. Remote branches `badges`, `twovtwo`, `main1` and several `fix/v17-*` read too; tags read.
- Date of study: 2026-12-09.
- Sources: the git history (1,259 commits); every tracked markdown file, the CI workflows, the PR/issue templates, the lock files, the conformance expectations files at HEAD and at 8 dates; the `badges` branch (coverage score history, 333 commits); all 949 pull requests fetched through the REST API (title, author, base, created, merged, body) and mined for section patterns; 9 PRs read in full (#2, #39, #42, #916, #923 with its review comments, #925, #957, #959, #960); all 8 issues listed and 5 read in full with comments (#758, #876, #879, #889, #909); 3 releases read in full; labels listed. The search API was rate-limited once; the REST listing was used instead, so no gap remained. One issue thread was read but is not cited because its asker is connected to this investigation.

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 1,155 tracked files; 252,416 lines of Java (993 files), 9,898 lines of Python; 23 markdown files totalling 6,880 lines / 772 KB; 2,898 unit tests per data version (PR #960 test plan); 475 `*Test` classes | `git ls-files \| wc -l`; `git ls-files -z -- '*.java' \| xargs -0 cat \| wc -l`; same for `*.py`, `*.md` (`wc -c`) |
| Long-lived | First commit 2026-01-23 (`566b6147`), latest 2026-12-09 (`ae8017e6`). Commits by month: 2026-01 69, 03 282, 04 7, 07 2, 08 6, 09 106, 10 674, 11 77, 12 36. Between 2026-04-06 and 2026-09-14 only dependabot commits | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commit count | 1,259 commits; 949 pull requests | `git rev-list --count HEAD`; REST `pulls?state=all` |
| Authors | `voonhous` 863 + `voon` 354 (same e-mail: one person, 96.7%); `dependabot[bot]` 41 (bot); Henry Alexander 1 (PR #923). PR authors: voonhous 896, dependabot 51, two outside contributors 1 each | `git shortlog -sne HEAD`; PR JSON |
| Model-written | No `Co-authored-by` agent trailers (only dependabot 41 and one `voon`), no "Generated with" footers. Signals instead: `.gitignore` lines `# Claude Code instructions` / `CLAUDE.md` and `# Internal scratch/planning files` / `scratch/` (added `f266fdfe`, 2026-03-18); a committed `CLAUDE.md` titled "crforge — Claude Instructions" (206 lines, added `9e632b56` 2026-03-04, deleted `ec78496c` 2026-03-05); 874 commits and 808,202 added lines from 2026-09-14 to 2026-12-09 (66 active days), up to 89 commits in one day (2026-10-04); commits at every hour except 05-07; uniform long-sentence prose in all commit bodies (avg 27 lines per body since 2026-09-14 versus 8 before May); eight inline review comments on PR #923 in four reviews submitted within 6 seconds | `git log --format=%B \| grep -iE '^co-authored-by:'`; `git log --format=%ad --date=short --author=voon \| sort \| uniq -c \| sort -rn`; `git log --since=2026-09-14 --author=voon --numstat`; `gh-axi pr view 923 --reviews` |
| One person or tiny team | One person writes and merges essentially everything; 199 of the latest 200 PRs have no review | `gh-axi pr list --limit 200` review column |

Verdict: qualifies on all four. Large, about 11 months old (with a 5-month pause), one person. Mostly model-written is Inferred but strong: there is no trailer or footer, but the private Claude Code instructions file, the speed and the uniform prose point the same way.

## What the project is
- Purpose (README.md@ae8017e6 lines 12-17, 41-49): a deterministic Clash Royale battle simulator "held tick for tick, with no tolerance, to battles recorded in the game", meant as a stand-in for the game in AI/ML research. It also has a debug visualiser and replay viewer, and an RL environment that steps vectors of battles behind flat buffers. Claimed speed: about 127,000 steps a second on one thread (from docs/performance.md line 100, a 2026-10-28 baseline).
- Modules (README.md "Modules"; settings.gradle.kts): `core` (the battle core, no GUI), `desktop` (LibGDX visualiser), `conformance` (holds the core against recorded battles), `env` (RL environment), `tables` (decodes the game's own files into tables), `python/` (the `crforge-env` package).
- External data: the game tables and the recorded reference battles live in a private game data repository pinned by `crforge-data.lock` (commit, version under work, compatible versions). The large "coverage sets" (tens of thousands of real battles) live in a private Hugging Face dataset pinned by `coverage.lock`. CI reads both with secrets (`.github/workflows/build-and-test.yml`@ae8017e6 lines 14-25, 270-330).
- Core design rules (docs/battle-core.md@ae8017e6 "Three footings", lines 17-23): time is integer milliseconds stepped by 50; a tick is passes over the whole entity list; commands run before the entity tick. The rule that governs everything else is "What is not modelled yet is refused, never guessed" (docs/architecture.md line 497).
- Two engines in its history. Phase 1 (2026-01 to 2026-03) was "a Clash Royale simulator in Java, ported from a JS reference implementation" (deleted CLAUDE.md@9e632b56 line 4), an entity/component/system engine with float time. Phase 2 (from 2026-09-14) built the "battle core" beside it on a `battle_core` branch. It replaced the first engine (removed 2026-10-08, `8e9e404a` #438) and became `main` on 2026-10-26 (docs/battle-core.md line 725).

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Private agent instructions | `CLAUDE.md` (gitignored) | Claude Code project instructions | not visible; 206 lines when briefly committed | `9e632b56` 2026-03-04 | deleted from git `ec78496c` 2026-03-05; gitignored `f266fdfe` 2026-03-18 | owner/agent | Inferred yes (still in `.gitignore`); content unknown |
| Private scratch/planning | `scratch/` (gitignored) | "Internal scratch/planning files" | not visible | `f266fdfe` 2026-03-18 | n/a | unknown | Inferred yes: CI's hex check excludes `':!scratch'` (build-and-test.yml@ae8017e6 line 121) |
| AGENTS.md | `AGENTS.md` | Request to AI assistants that *port* crforge: cite file and commit; pointers to README and architecture | 16 lines | `246ae41d` 2026-10-10 (#511) | `8c9480a8` 2026-10-28 (#759) | agent-style prose, owner-merged | yes, but outward-facing only |
| llms.txt | `llms.txt` | LLM-facing index of docs | 22 lines | `246ae41d` 2026-10-10 | `5c93378e` 2026-10-30 | same | stale: links to branch `battle_core`, which no longer exists |
| Fidelity ledger | `core/src/main/java/org/crforge/core/fidelity/*` + `@Fidelity` on classes; `./gradlew :core:fidelityReport` | Per-class status TRACED / PARTIAL / GUESS with a required note | 3 classes; 245 annotations: 101 TRACED + 144 PARTIAL (no class is annotated GUESS; unannotated means GUESS) | `b41cf9b6` 2026-09-21 (#39) | ledger code `246ae41d` 2026-10-10; annotation status lines changed in 5 commits after 2026-10-16 (99 before) | agent, build-enforced | partly: annotation counts flat since mid-October |
| Reference expectations | `conformance/reference-expectations/<version>.json` | Outcome of every recorded reference case; CI fails on any change, gains included | 3 files, 1,194-1,196 cases each, all `diagnostic_match` | `2897e82b` 2026-10-04 (#235, then under `parity/`) | `ae8017e6` 2026-12-09 | agent, via `updateReferenceExpectations` | yes; 193 commits touch it under `conformance/`, 288 counting the earlier `parity/` path |
| Data lock | `crforge-data.lock` | Pins the private data repo commit, the version under work and the compatible versions CI tests | 16 lines | `2897e82b` 2026-10-04 | `63ed3cc1` 2026-12-09 | agent | yes; 170 commits |
| Coverage lock + badges branch | `coverage.lock`; branch `badges` (`score-<v>.json`, `history/<commit>/`) | Score of tens of thousands of real battles after each merge; CI fails when the share that matches to the end drops between neighbouring scored commits | 9-line lock; 333 badge commits | `b7aaab49` 2026-10-13 (#551) | lock `81c05ce3` 2026-12-06; badges 2026-12-09 | CI bot (`github-actions[bot]`) | yes |
| CI | `.github/workflows/build-and-test.yml` | lock, build+hex check, python, data-versions, reference (sharded), coverage, coverage-merge, badges | 623 lines (31 in 2026-03, 137 on 2026-10-06, 447 on 2026-10-13) | `63cd32e7` 2026-01-26 | `b4c2b24a` 2026-12-09 | agent | yes; 36 commits |
| Docs site CI | `.github/workflows/docs.yml`, `mkdocs.yml` | `mkdocs build --strict` on PRs touching docs; publishes to Pages | 74 + about 60 lines | `5468f1b3` 2026-11-19 | 2026-12-02 | agent | yes |
| Battle core doc | `docs/battle-core.md` | Engine description, "What is covered today", roadmap (M1-M9) | 733 lines / 83 KB | `1170788d` 2026-09-22 | 2026-12-09 | agent | yes; 331 commits |
| Assumptions ledger | `docs/battle-core-assumptions.md` | "The supplied answers the battle core carries, listed so they are not mistaken for settled behaviour" | 1,730 lines / 217 KB, 87 top-level bullets | split out `5c93378e` 2026-10-30 (#811) | 2026-12-09 | agent | yes; grows monotonically |
| Tests catalogue | `docs/battle-core-tests.md` | Test class by test class: what each test and reference battle holds | 508 lines / 75 KB | `5c93378e` 2026-10-30 | 2026-12-09 | agent | yes |
| Architecture + doc map + Known Gaps | `docs/architecture.md` | Module and package layout, documentation map, "Known Gaps" | 497 lines | `e3d6e178` 2026-03-14 | 2026-12-09 | agent | yes; 90 commits |
| Conformance README | `conformance/README.md` | How a case is checked, the four outcomes, what belongs and what does not belong, coverage scoring | 242 lines | `244c512b` 2026-10-07 | 2026-12-06 | agent | yes |
| Compatibility / game versions | `docs/compatibility.md`, `docs/game-versions.md`, `docs/client-17-upgrade.md` | Which client ranges share the rules; dated log of client and data versions; what changed on client 17 | 100 / 80 / 20 lines | 2026-10-07 / 10-06 / 12-02 | 2026-12-09 | agent | yes |
| Performance and history | `docs/performance.md`, `docs/performance-history.md`, `docs/performance/fork.md` | Baseline and a dated log of optimisation rounds | 136 / 401 / 197 lines | 2026-10-10 / 10-14 / 11-12 | 2026-11-19 | agent | partly: baseline still 2026-10-28 |
| Release tags | tags `v14.593.1-baseline`, `v16.402.17-range-…`, `v16.635.1-range-…`, `v16.635.13-range-…`, `original-engine-final`, `v-rl-bridge-legacy` | Snapshot per client range closure, with match counts per data version; markers before deletions | 6 tags, 3 GitHub releases | 2026-10-05 | 2026-12-01 | owner | yes |
| PR template | `.github/pull_request_template.md` | Summary / Changes / Card-Mechanic affected / Test plan / Checklist | 19 lines | `7f25d01d` 2026-03-15 | 2026-10-08 (test command only) | owner | the template is static; real PR bodies went far beyond it |
| Issue templates | `.github/ISSUE_TEMPLATE/*.yml` | bug, feature | 3 files | 2026-03-15 | 2026-10-08 | owner | rarely used (8 issues in total) |
| Package boundary test | `core/src/test/java/org/crforge/core/battle/BattlePackageDependencyTest.java` | core's main code may hold only `battle`, `pathfinding`, `fidelity`, `util` | 1 test class | with #42, 2026-09-21 | 2026-12 | agent | yes |
| Hex/assembly gate | CI step "Check for hex location references" | No reverse-engineering addresses or assembly snippets in tracked files outside `scratch/` | regex step | `67b2572b` 2026-10-06 (#357) | — | agent | yes |
| Dependabot | `.github/dependabot.yml` | Dependency bumps | 14 lines | `f266fdfe` 2026-03-18 | 2026-10-08 | bot | yes (51 PRs) |
| Card tracker (dropped) | `docs/card-tracker.md` → `docs/card_tracker.md` | Checklist of every card: DONE / PARTIAL / MISSING with counts | 196→199 lines | `b5193684` 2026-03-09 | deleted `47da3f6c` 2026-10-08 | owner/agent | no |
| Issues and labels | GitHub | 8 issues ever; 12 default labels | — | — | — | outsiders and owner | barely used as a tracker |

## How work flows
- Sizing: one behaviour per PR, titled as one behaviour in plain words ("fix: empty the route when a pulled unit is let go (#957)"). Changed lines per commit since 2026-09-14: p25 117, median 242, p75 871, p90 3,058 (`git log --numstat`, 874 commits). Since 2026-09-14, 82% of commits touch tests (716/874) and 57% touch `docs/` (502/874).
- Handing out: no issues are used. `docs/battle-core.md` line 709: "Every change is a pull request into `main`. Open work - mismatches, refused content and the recordings of new data versions - lives in the project's queue, not here." That queue is not in the repository. Inferred: it is in the gitignored `scratch/` or elsewhere in private. PR #925: "Filed for tracing on client 17.456; nothing is ported from a guess."
- Stacking: 127 PR bodies say "Stacked on #N"; 22 PRs targeted a branch other than `main`/`battle_core`. From 2026-09-14 to 2026-10-26 work merged into `battle_core` (674 PRs targeted it, 664 merged), not `main`.
- Review: self-merge after CI. Median time from opening to merge is under 1 hour, p90 1 hour (880 merged owner PRs, REST `created_at`/`merged_at`). 199 of the latest 200 PRs show no review. The exception is outside contributor PR #923: eight detailed inline review comments under the owner's name, in four reviews submitted 15:17:48-15:17:53 (Inferred: posted by a tool). They cite one public rule ("refused, never guessed", README.md line 50, docs/architecture.md line 497) and one that appears nowhere in the public repo (a behaviour with no reference is filed for tracing): "against 'refuse, never guess' and the rule that a behaviour with no reference is filed for tracing, not ported from a guess" (https://github.com/voonhous/crforge/pull/923).
- Gates (build-and-test.yml@ae8017e6): spotless and google-java-format; the hex/assembly grep; the unit tests on the locked data version and on every other compatible version; the reference battles of every compatible version, held to the expectations file (any change fails, gains included); Python lint and tests; on `main` only, coverage scoring and a regression check between neighbouring scored commits.
- PR body format grew beyond the template. `## Summary` appears in 856 owner PRs (from #37); "fail before the change" or "fail without the change" in 87 (from #196); `reference-expectations` named in 164 (from #235); "What crforge got wrong" in 48 (from #843); "How it works in the game" in 27 (from #890); "What rests on what" and "Wrong answers diverge from the recordings" only in #959/#960 (2026-12-09). Counted with jq regex over all PR bodies.

Unit of work 1: a coverage miss to a merged fix (PR #957, https://github.com/voonhous/crforge/pull/957)
1. Signal: after #955, the 17.456.261209 coverage set of 59,029 real battles had one battle left that did not match: battle_21089, first difference at tick 3161 (PR #957 body).
2. New oracle: a reference battle, `fisherman_still_hook_freeze`, was added to the private data repo; `crforge-data.lock` moved to `4691e60d` (PR #957 "Reference battles").
3. Work: branch `fix/v17-fisherman-still`, stacked on #955, which was stacked on #954. One method changed (`GridStateSetter.exitPulled`) plus a test that "fails before the change". A javadoc that claimed the wrong thing was corrected. `docs/battle-core-tests.md` was updated.
4. Evidence in the PR: before/after table per tick; "How it works in the game"; "What crforge got wrong"; test plan with counts (2,893 tests; 1194/1194 and 1196/1196 references; coverage 59,029 of 59,029, was 59,024).
5. Merge: opened 03:32Z, merged 07:16Z on 2026-12-09, no review; squash commit `2461b18c`.
6. Follow-up: the `badges` branch score of 17.456.261209 reads `to_the_end: 100.0` at commit `2461b18c` (`git show origin/badges:score-17.456.261209.json`).

Unit of work 2: a data-version bump and a lost stacked PR (#958 → #959 → #960)
1. #958 moved the data version under work to 17.456.261210. The evolved Battle Ram's new row columns were refused, "so main's build is red since #958" (PR #960 body).
2. #959 was stacked on #958's branch and merged *into that branch* after #958 had merged, so its change "never reached main" (owner's comment on https://github.com/voonhous/crforge/pull/959).
3. #960 carried the same commit rebased onto `main` 8 minutes later. Its body records "What rests on what" (which recorded tick each rule is held by, and which rules "rest on the game's code alone") and a check that "Wrong answers diverge from the recordings" (https://github.com/voonhous/crforge/pull/960).

## Findings by problem

### P1 Cannot tell what is done
- What they do: status is measured against an outside oracle and written into files that CI enforces, at four levels:
  1. Per case: `conformance/reference-expectations/<version>.json` records each case's outcome (`diagnostic_match`, `mismatch` with first tick and path, `unsupported` with the refused feature, `invalid`). "The test fails when any case's outcome changes, a case that newly matches included, so every gain and every regression shows up as a reviewed diff of that file" (conformance/README.md@ae8017e6 line 69).
  2. Per population: the coverage score badge in the README, plus `score-<version>.json` on the `badges` branch: `to_the_end`, `ticks_agreed`, `first_failures`.
  3. Per class: the fidelity ledger (`./gradlew :core:fidelityReport`). Its PARTIAL definition reads "The note says which parts are which, so the remaining work is visible without reading the class" (FidelityStatus.java@ae8017e6).
  4. Per client range: release notes with a "Reference battles matching" table (release `v16.635.13-range-16.635.10-16.635.13`: "1170 of 1240 ... the other 70 are 2v2 team battles, refused as not modelled").
- Evidence that it works as a status view: expectation outcomes over time (`jq '.. | .outcome?'` at dated commits). 2026-10-07: 14.593.1 had 337 match / 8 invalid / 6 mismatch / 4 unsupported, and 16.402.18 had 420 / 11 mismatch / 12 unsupported. 2026-10-12: 620/620 on three versions. 2026-12-01: 16.635.8 had 1,170 match / 70 unsupported. HEAD: 1,196, 1,194 and 1,194, all match. Coverage, read from `badges` history: 16.402.19 went from 88.8% to 100.0% over 2026-10-13..16; 16.635.8 from 92.2% (2026-11-04) to 100.0% (2026-11-05); 17.456.261209 from 99.9% to 100.0% on 59,029 battles.
- Every commit body states the counts before and after. 326 of 874 owner commit bodies since 2026-09-14 contain an "N -> M" number pair, and 444 mention unit tests, reference battles or expectations (awk over `git log --format=%B`). Example: `ea801e05` "Unit tests 2899 -> 2540 (core 2690 -> 2379, data 48 -> 0)".
- Cost: CI is 623 lines with eight jobs, plus a private data repo, a private dataset, secrets, and a bot branch with 333 commits. Every data bump moves the lock (170 commits) and the expectations (193 commits under `conformance/`, 288 with the earlier `parity/` path).
- Where it breaks: (a) open work itself ("the project's queue") is not visible in the repo. You can see what fails, not what is planned. (b) When a data version leaves `compatible`, its expectations file leaves too. The 70 refused 2v2 cases were last tracked in `16.635.8.json` and dropped with it in `cb03da2a` (#926): "The two team battle listings (70 battles) are not carried". After that, 2v2 shows only as prose in "Known Gaps" (docs/architecture.md line 496) and in a release note. (c) The fidelity ledger stopped tracking status (see P10).
- Problem visible: yes, early. In March, `docs/card_tracker.md` said "**109 Done / 12 Partial / 13 Missing**" (`b5193684`) and later 113 DONE (`5b3a15fa`). The September ledger then started at "1 PARTIAL (FormationHelper) and 137 GUESS" (`b41cf9b6` #39): "Most of the simulator is inferred rather than established, and which parts are which is not written down anywhere" (https://github.com/voonhous/crforge/pull/39).

### P2 A fix keeps coming back
- What they do: any change in outcome fails CI, gains included (see P1). Coverage on `main` fails a run if `to_the_end` drops between neighbouring scored commits (build-and-test.yml lines 470-600). Test-data rule: "No unit test hard-codes game data"; a test either writes its own rows, reads the raw column and does its own arithmetic, or is "a census [that] asserts an invariant, never a count" (docs/battle-core.md@ae8017e6 lines 479-487). Bug fixes are written test-first (CONTRIBUTING.md "For bug fixes, follow TDD"; 87 PR bodies state the new test fails before the change).
- Evidence: one revert commit in history (`c41d50bb`, a design reversal, not a regression; see P6). Fixes cluster by mechanic as successive edge cases, not as the same bug returning. Fisherman/hook: `c8471087` #862 (11-09), `af22e085` #901, `081e5381` #902 (11-25), `2677f5d6` #906 (11-26), `2461b18c` #957 (12-09). Each names a different case and a new recorded reference battle (for example #906 adds listing `hook-letgo-arrival-v1`; #957 adds `fisherman_still_hook_freeze`). The files most touched by `fix` commits are `BattleWorld.java` (67) and `docs/battle-core.md` (63), and `crforge-data.lock` (62) is third. Fixes usually arrive with new recordings (`git log --grep='^fix' --name-only | sort | uniq -c`).
- Early-phase contrast (Inferred from subjects): "Fix pathfinding bug causing units to get stuck at bridge" (`6953388c`) was followed the same day by "address unit pathfinding oscillation on bridge" (`f98bc658`). PR #2 says the effect-path duplication was "how the EWiz stun-not-resetting-charge bug originally slipped through".
- Where it breaks: when a new client version changes the rules, the whole oracle has to be recorded again for each data version. Until a recording exists, "the rules of client 16.635.1 rest on the unit tests" (`1e8354e3` #761 diff to battle-core.md).

### P3 Deferred things vanish
- What they do: deferral is a typed refusal in code. An unmodelled column, class or replay field refuses the battle with its reason ("refuse every unit, projectile and area effect column the battle neither reads nor classifies", `237c29c1` #127). The refusal text is stored per case in the expectations file (for example `"outcome": "unsupported", "feature": "the field deck2, which has no mapping"` in 16.635.8.json@43fdb172), and in coverage `first_failures`. A deferred item therefore stays visible as a failing outcome until it is fixed or until its data version leaves CI. The assumptions doc keeps unsettled points in prose; at HEAD it has 15 markers like "No reference battle holds … yet" or "not established", and 142 mentions of "refused".
- Also used: tags before deletions (`original-engine-final`, `v-rl-bridge-legacy`), and a branch for parked work (`twovtwo`, PR #916: "nothing is lost and the work continues there").
- Evidence of vanishing: (1) 2v2: 70 refused cases dropped from tracked expectations at `cb03da2a` (2026-12-02); 0 `tvt` cases in any HEAD expectations file (`grep -c tvt`). (2) March: "Champion abilities, evolutions, and hero mechanics are not implemented. These meta-systems will be explored after the core card mechanics are fully nailed down" (card_tracker.md@5b3a15fa). That list was deleted wholesale in `47da3f6c`, although evolutions, heroes and champions were later built in M7/M8. (3) PR bodies carry deferrals in free text ("Not in this PR (later phases of #889)…", #891; "the fix is left for a separate change", #706), with no tracker to receive them. 22 owner PR bodies contain such lines (jq regex).
- Where it breaks: deferrals that cannot be expressed as a refused input, such as design questions, performance ideas or UI work, end up in PR prose or the private queue. Issues #889/#909 show the issue tracker used for this only twice, both closed with written reasons ("To be reopened if a training run on custom adapters shows their time matters", https://github.com/voonhous/crforge/issues/909).

### P4 The instructions keep growing
- What they do: the project's own agent instructions are kept out of the repository. `CLAUDE.md` was committed for one day (206 lines: overview, module tree, "Key Design Decisions" 1-10, card data pipeline with a private local path, a 15-card table, test table; `9e632b56`), deleted the next day inside an unrelated feature commit (`ec78496c`), and gitignored on 2026-03-18 with "protect private context" (`f266fdfe`). The public `AGENTS.md` (16 lines) addresses *other people's* agents porting the code, not the project's own workers.
- Evidence of growth elsewhere (Inferred): the PR template has not changed in substance since 2026-03-15 (19 lines; the only diff is the test command, 2026-10-08). Yet PR bodies picked up new required-looking sections in Nov-Dec ("What crforge got wrong" from #843, "How it works in the game" from #890, "What rests on what" from #959). Review comments cite a rule that is not in the public repo ("filed for tracing, not ported from a guess", PR #923) beside one that is ("refuse, never guess"; README.md line 50). So the working rules exist and change privately; their size cannot be measured.
- Rules moved into code and docs instead of instructions: the dependency rule in `BattlePackageDependencyTest` ("adding one is a decision made in this list rather than by accident"); the test-data rule (battle-core.md "Tests and game data"); "What belongs here / What does not belong here" (conformance/README.md lines 44-58); the hex gate in CI; the Spotless license header.
- Problem visible: cannot be measured; the evidence is thin by design.

### P5 Cannot tell which part a change belongs to
- What they do: package boundaries are enforced by a test (`BattlePackageDependencyTest`: core may hold only `battle`, `pathfinding`, `fidelity`, `util`). The reason is written in docs/battle-core.md lines 320-324: "Without the rule a single import would let guessed behaviour into a class that claims to be settled". Module dependencies run one way (README "Modules"). Conformance has an explicit "What does not belong here" list. PR template field "Card/Mechanic affected". The `docs/battle-core-tests.md` catalogue maps behaviour to the test or reference that holds it. PR bodies list changes grouped by component ("**Loading** (`UnitRecords`…)", "**The hit** (`HitApplication`…)", #960).
- Evidence: a symptom is placed by the comparison itself. The first divergent tick and JSON path (for example `$.entities[12].x`) name where the simulation diverged (conformance/README.md lines 33-39). God-class splits on 2026-10-30 (#813-#827): "BattleRecords read every table of the battle in one 3,400-line class" (`74c72a0b`).
- Where it breaks: the 2v2 work landed in five PRs and was reverted because "its design is still under review (how the 1v1 code and the team battle code should be separated)" (https://github.com/voonhous/crforge/pull/916).

### P6 Decisions do not persist
- What they do: there are no ADRs. Decisions persist in four places. (1) Long commit and PR bodies that give the reason (`baebb79c`: "State it as a consistency rule instead, so the choice is not re-argued per site"). (2) The assumptions ledger, which lists every "supplied answer" so it is "not mistaken for settled behaviour" (battle-core-assumptions.md line 7). (3) Javadoc on the deciding class (FidelityStatus explains why there is no "not looked at yet" state). (4) Docs that state rules with their reason ("Three footings"; "Ready for `main` meant: …", battle-core.md line 729).
- Evidence: settled questions are given a test or a recording so they cannot be reopened silently. In PR #2 (March) a "Key design decision -- effect ordering" was settled by one test. Later rules are held to recorded game traces.
- Where it breaks: in phase 1 the "Key Design Decisions" (CLAUDE.md@9e632b56: "Tick-based simulation — 30 FPS", "Floats for coordinates") were all reversed by phase 2 (integer ms, 50 ms step; #37 "migrate simulation coordinates to integer game units"). The reversal was a whole new engine rather than an edit (PR #42 "Why a second engine and not a refit"). One decision was reversed within the hour: the PPO trainer added in #682 was removed in #683 ("Training code lives outside this repository from now on", `f8606f6c`).

### P7 The product drifts from the intent
- What they do: the intent is written as testable properties ("Tick-exact", "Accuracy is measured, not assumed: every recorded reference battle is either matched tick for tick, or its first divergence or refusal is recorded", README.md "Goal"). Milestones M1-M9 have a "Held to" column naming the evidence for each (battle-core.md lines 715-725). Behaviour is ported only from established sources: "A milestone whose behaviour is not established yet does not start from a guess. It waits." (line 711).
- Evidence: the March engine drifted from intent. The tracker said 113 cards DONE, but the engine was "written from observation and a reference port, which the fidelity ledger listed almost entirely as a guess" (battle-core.md line 15). It was replaced, not repaired. The scope of the repository is policed: the RL trainer was moved out (`f8606f6c`), as was the gym bridge (`bd187565`, "will be rebuilt on the battle core").
- Where it does not apply: the oracle covers fidelity only. Product intent beyond fidelity (RL usability, visualiser) is tracked by issues from outsiders (#876 fork speed, #889 observations) and by benchmarks (docs/performance*.md), not by a checklist.

### P8 Documents drift from the code
- What they do: docs change in the same PR as the code (57% of commits since 2026-09-14 touch `docs/`). There are periodic sweeps ("docs: drop refusals and roadmap rows later work replaced", `1e8354e3` #761: "Several pages still described the battle core as it stood before later pull requests"; "docs: bring the README and docs up to the 16.635.3 references", `4f899a83` #805; "bring the visualizer and environment docs up to date", `13cf38a3` #760). `mkdocs build --strict` runs on doc PRs. The fidelity notes live on the classes, "where it cannot drift" (PR #39).
- My checks at HEAD:
  - 178 of 178 backticked `*Test` names in docs/battle-core*.md, architecture.md, environment.md and conformance/README.md exist as test classes (comm of sorted lists).
  - All CamelCase backticked names in battle-core.md, architecture.md, conformance/README.md and pathfinding.md that look like classes exist. The 13 misses are game column names, not classes.
- Drift found: (1) docs/battle-core.md line 11 (blame: `13462718` 2026-11-19) says "The battle rules follow game client 16.635.13 … since 2026-11-19". Line 13 says CI holds the 16.635.8 references "to `conformance/reference-expectations/16.635.8.json`". That file was deleted on 2026-12-02 (`cb03da2a`), and compatibility.md says the reference client is 17.456.261206 "from 2026-12-02". battle-core.md mentions 17.456 zero times. (2) `llms.txt` links to `blob/battle_core/...` and tells ports to run `git log <commit>..origin/battle_core`. `git ls-remote --heads origin battle_core` is empty; the branch became `main` on 2026-10-26. `AGENTS.md` was corrected in #759 (`8c9480a8`), but `llms.txt` was not. (3) CONTRIBUTING.md says "The release notes list behaviour corrections per mechanic". The three releases list client ranges and match counts per data version, not corrections per mechanic. (4) #759 itself documents CI drift after the branch rename: "the workflow still gated on battle_core: coverage was never scored on main, the Gradle cache was never written". (5) The README's speed figure (about 127,000 steps a second) comes from the 2026-10-28 baseline on data 16.635.3. It has not been re-measured on 17.456.
- Cost: 21,745 doc lines churned since 2026-09-14; battle-core.md has 331 commits.

### P9 Work is badly sized or handed out
- What they do: small, single-behaviour PRs (median 242 changed lines), stacked when dependent (127 "Stacked on"), each self-contained with its own evidence. Before deleting a large area they tag it, and they removed the old engine in a sequence of PRs on one day (2026-10-08: #426, #427, #428, #429, #431, #432, #436, #438, #439).
- Evidence of failure: stacked work got lost. #959 was merged into the bump branch instead of `main` and was redone as #960 (https://github.com/voonhous/crforge/pull/960). Duplicate direct and PR commits appear for the same change on 2026-10-04 (for example `ec63136f` and `807f3bc9` "switch the movement component on for an area push"). A merge commit "Merge pull request #264 from voonhous/bc_mega_minion_hero_teleport" shows a stack merged by merge commit. Eight remote `fix/v17-*`/`docs/*`/`chore/*` branches are left over after merge.
- Cost: the human's attention is spent on ordering merges rather than on content. Inferred from #959/#960 and #916's note: "a plain merge of that branch would not restore them".

### P10 Cannot trust the output
- What they do: trust is placed in an external oracle, not in review. Rules:
  - A comparison has "no tolerance"; "A comparison that forgives a difference hides it. Fix the battle core, or record the case's real outcome in the expectations file" (conformance/README.md line 58).
  - "no test of the battle core reads a recording or a model's output" (battle-core.md line 487). Goldens that were the simulator's own output were deleted once real recordings held the same behaviour: "None of these goldens is a recording of the game: each is the battle generator's output on the 14.593.1 data, a model of the game's rules" (`c771c4a0` #426); also `baf199cb` #431, `05c513e1` #428.
  - TRACED is reserved "for classes covered by fixtures that would fail if the behaviour regressed, not for code that merely looks right" (FidelityStatus.java).
  - The newest PRs check that wrong answers fail: "With the override read from the first hit, it is a mismatch at 2131" (PR #960).
- Evidence of trust without reading: median merge under 1 hour, no reviews on owner PRs, up to 89 commits a day.
- Where it breaks: (a) The ledger and the docs disagree. README says "every battle core class says which of its parts are settled", and battle-core.md defines "Ready for main" as "no class in the battle package is a guess". Under the ledger's own rule an unannotated class is a GUESS. At HEAD, 91 of 264 files under `core/…/battle/` carry no `@Fidelity`: 33 concrete classes, 32 records, 25 interfaces, 1 enum. Among them are `UnitRecords.java` (1,293 lines) and `AreaEffectRecords.java` (584 lines) (`git grep -L '@Fidelity('`). At the 2026-10-26 merge to `main` the figure was 75 of 243. (b) Annotation status lines changed in 99 commits between 2026-09-14 and 2026-10-15 but in only 5 of the 255 commits after 2026-10-16; the count stayed at 100→101 TRACED and 139→144 PARTIAL. Inferred: once reference/coverage outcomes became the status signal, the ledger stopped being kept up to date. (c) Some rules rest only on the game's code (traced from the binary, which the hex gate keeps out of the repo), not on a recording: "Two rules rest on the game's code alone" (PR #960).

### P11 Overwhelm over time
- What they do: dated logs instead of memory. `docs/game-versions.md` (client and data versions as first seen), `docs/compatibility.md` (client ranges with an SVG timeline), `docs/performance-history.md` (each optimisation round with numbers), release tags at each client-range closure, and coverage history kept for the last 100 commits on `badges`. Status needs no re-reading: a red CI run or a dropped badge names the version and the commit.
- Evidence: the project survived a 5-month pause (2026-04-06 to 2026-09-14, only dependabot) and restarted by building a second engine beside the first. After that, external client updates set the rhythm (client ranges closed 2026-10-27, 11-19, 12-01), and each closure is recorded as a release.
- Cost and limits: the oracle needs the game itself. Every client update forces new recordings and new expectations (16.402 → 16.635 → 17.456 in six weeks). The owner's own capacity is not documented in the repo.

### P12 Document sprawl
- What they do: split large pages and delete pages of retired code. 2026-03-18: the 1,214-line architecture.md was split into 5 docs (`943a39c9`). 2026-10-08: 12 docs deleted with the old engine (`47da3f6c`). 2026-10-30: battle-core.md "had grown to 2,831 lines and 332 KB, three times the next largest doc" and was split into three pages "word for word" (`5c93378e` #811). 2026-10-20: long paragraphs turned into tables and lists (`443c6e4e` #703, +2,467 lines). There is one index (architecture.md "Documentation Map"), a site (mkdocs, 2026-11-19), and llms.txt.
- Evidence: 23 markdown files at HEAD, but four of them hold most of the text: battle-core-assumptions.md 217 KB, environment.md 167 KB, battle-core.md 83 KB, battle-core-tests.md 75 KB. The assumptions ledger grew from 194,018 to 216,560 bytes between 2026-10-30 and 2026-12-09 with 86→87 bullets, so its entries grow longer rather than more numerous. Planning files are kept out of the repo (`scratch/` gitignored).
- Where it breaks: one file growing without limit, not many files. Inferred: the assumptions ledger is append-mostly and is now 1,730 lines of dense prose that no human reads end to end.

### Other: Provenance and legal exposure of an oracle built on a closed game
- What they do: the game data and recordings stay in private repositories, and CI reads them with secrets. A CI step fails on "hex location references or assembly snippets", and "Code, comments, tests and fixtures describe behaviour in their own words" (`67b2572b` #357). Docs were reworded "without provenance framing" (`8654e8a8`). Private paths were scrubbed ("docs: remove references to private parser and decoder pipelines", `9c7ab800`).
- Cost: outsiders cannot run the reference battles. PRs from forks get no secrets, and the tests that need tables fail with a message (build-and-test.yml@ae8017e6 lines 14-21). Issue #879 asked for public traces, which led to three example battles in `examples/` (https://github.com/voonhous/crforge/issues/879).

### Other: Requests to downstream agents
- `AGENTS.md`, `llms.txt`, a five-line Spotless-enforced header in every source file, and `CITATION.cff` ask ports to cite file and commit, so that `git log <commit>..origin/main -- <file>` lists later corrections. The commit's reason: "Most ports of crforge are now made by asking an AI assistant to rewrite its logic in another language" (`246ae41d` #511). This is a way to push fixes to downstream model-written ports.

No evidence found for: none of P1-P12 lacked evidence. P4 rests on indirect evidence only.

## Intent and status: the hypothesis
Partly found, in three successive forms. Each replaced a self-assessed status with a more externally checked one.
1. Card tracker (2026-03-09 to 2026-10-08). A checklist of every card (DONE / PARTIAL / MISSING, summary counts, a "Not yet planned" section). It was updated in about 70 commits, often by the same commit that implemented the card ("test: add Magic Archer integration tests and mark as DONE", `12c34619`). It read 113 DONE when the ledger later judged the engine nearly all GUESS (#39). It was deleted with the engine (`47da3f6c`). It answered "is there code for it", not "does it match the game".
2. Milestones plus fidelity ledger (2026-09-21 onward). The wishes are written as milestones M1-M9, each with a "Held to" column (the recordings or fixtures that prove it), and a "Ready for `main`" definition (battle-core.md line 729). The per-class `@Fidelity` status with a required note answers "where does the product fit or not" class by class, and the build fails if a TRACED/PARTIAL note is empty (#39). This is closest to the hypothesis: written intent, an investigation per part, and a report showing where things stand. It worked through the build-up (99 status-changing commits by mid-October). The milestones were then all marked done and "kept as history" (`1e8354e3`), and the ledger has barely moved since. At HEAD it does not match its own "no class … is a guess" criterion (P10).
3. Oracle outcomes (2026-10-04 onward, current). Intent ("tick-exact") is checked per recorded case and over tens of thousands of real battles. The status is the expectations file plus the coverage badge, with refusals naming what is missing. This is the live status view today. Limits: it covers only fidelity, it depends on recordings that must be redone for every client, and open work is kept outside the repo.

Overall: "write the wishes, check the product against them, show where things stand" is present and enforced by CI, but the check is against recordings of the real game, not against written wishes. The written-intent checklists (tracker, milestones, ledger) were each overtaken once a stronger measurement existed.

## Instruction files in detail
| File | Date | Lines | Notes |
|---|---|---|---|
| `CLAUDE.md` | 2026-03-04 `9e632b56` | 206 | "crforge — Claude Instructions": project overview, module tree, core package tree, 10 "Key Design Decisions", debug controls, card data pipeline ("Source of Truth: crcsvdecoder", a private absolute path, "Always consult and edit `clash_card_parser.py` first"), 15 starter cards, test table with counts ("107 tests"), reference JS files |
| `CLAUDE.md` | 2026-03-05 `ec78496c` | 0 (deleted) | removed inside "feat: implement card leveling system" |
| `.gitignore` entry | 2026-03-18 `f266fdfe` | — | `# Claude Code instructions` / `CLAUDE.md`; `# Internal scratch/planning files` / `scratch/` ("protect private context") |
| `AGENTS.md` | 2026-10-10 `246ae41d` | 16 | "Notes for AI assistants": porting request + "Where to start" (README, architecture.md) |
| `AGENTS.md` | 2026-10-28 `8c9480a8` | 16 | `origin/battle_core` → `origin/main` |
| `llms.txt` | 2026-10-10 / 10-30 | 22 | doc index for LLMs; still on `battle_core` |

- Structure and layering: public layer = AGENTS.md/llms.txt (outward, tiny, stable); private layer = gitignored CLAUDE.md and `scratch/` (inward, unknown). Durable rules were moved into enforced places (tests, CI steps, Spotless header, docs sections). Inferred: the private file is kept smaller this way.
- What moved out: the March CLAUDE.md content (module tree, design decisions, controls, data pipeline) now lives in docs/architecture.md, docs/battle-core.md, docs/game-tables.md and the README. The private pipeline paths were removed from public docs (`9c7ab800`).
- Not visible: the current CLAUDE.md, any skills or commands, and the "queue". Thin evidence.

## What the human reads and what is trusted
- Trusted without reading: owner PRs merge in under an hour with no review; the battle core diffs, commit bodies and the 217 KB assumptions doc are agent prose. Inferred: these are not read line by line.
- Read or checked (Inferred from what is built to be read):
  - the expectations-file diff, which is small: one line per changed case, and any change fails CI ("every gain and every regression shows up as a reviewed diff of that file", conformance/README.md);
  - the coverage badge and CI failures on `main`;
  - PR bodies' before/after tables and count lines;
  - release notes per client range.
  The README badge points at `badges/score-17.456.261209.json`.
- Trusted because it is outside the model's reach: game recordings (private data repo, recorded from a phone on the reference client, compatibility.md "installed on a test phone") and decoded game tables. The model cannot write the oracle. Model-written goldens were removed for exactly that reason (#426).
- Outsiders' PRs get a detailed review (PR #923).

## How practices changed over time
- 2026-01-23: start; direct commits to `main`; "Phase 3", "Phase 4" subjects (`d5532478`, `29b12513`).
- 2026-01-26: CI added (`63cd32e7`, 31 lines later); spotless.
- 2026-01-30: `docs/secret_stats.md` (`711a8c1c`), community-sourced stats used as the oracle ("per RoyaleAPI secret stats", `9e632b56`, 2026-03-04).
- 2026-03-04/05: CLAUDE.md committed, then deleted.
- 2026-03-08: first PR (#2); the rest of March is still direct commits (267).
- 2026-03-09: card tracker adopted.
- 2026-03-14/15: architecture.md split; PR/issue templates; "note champion/evolution/hero mechanics are deferred" (`31d8c55b`).
- 2026-03-18: governance files; CLAUDE.md and `scratch/` gitignored; dependabot.
- 2026-04-06 to 2026-09-14: pause (dependabot only).
- 2026-09-14: restart; integer game units (#37); squash-merged PRs from here on.
- 2026-09-21: fidelity ledger (#39); `battle_core` branch with CI (#40).
- 2026-09-22: battle core as a second engine with milestones (#42).
- 2026-09-29: refuse unread columns (#127).
- 2026-10-04: recorded reference battles in CI, expectations file, `crforge-data.lock` (#235).
- 2026-10-05: tag `v14.593.1-baseline` "final scorecard".
- 2026-10-06: hex/assembly CI gate (#357); game-versions doc.
- 2026-10-07: `parity` renamed `conformance` with README (#376); compatibility doc.
- 2026-10-08: old engine, data module, gym bridge and model-output goldens removed; card tracker and 11 other docs deleted (#426-#439).
- 2026-10-10: AGENTS.md, llms.txt, CITATION.cff, source headers (#511).
- 2026-10-13: coverage scoring and badges branch (#551).
- 2026-10-26: `battle_core` becomes `main`; 2026-10-27 first range-closure release.
- 2026-10-28: CI and docs fixed after the rename (#759); stale-doc sweeps (#760, #761); roadmap marked done.
- 2026-10-30: battle-core.md split in three (#811); BattleWorld/BattleRecords decomposed (#813-#827).
- 2026-11-19: docs site with `mkdocs --strict` (#886).
- 2026-11-26: 2v2 reverted to branch `twovtwo` (#916).
- 2026-12-02: client 17 move; the 70 2v2 cases leave CI (#926).
- 2026-12-09: PR bodies add "What rests on what" and "Wrong answers diverge" (#959/#960).

## Tried and abandoned
- Card implementation tracker. Introduced 2026-03-09 (`b5193684`), deleted 2026-10-08 (`47da3f6c` #439). Replaced by the reference expectations, coverage score and fidelity ledger. Stated reason: the docs "drop every page that only described the old one". Inferred reason: DONE was self-assessed and did not mean matching the game (#39 starts at 137 GUESS).
- Committed CLAUDE.md. 2026-03-04 to 2026-03-05, then gitignored on 03-18. Replaced by a private file plus an outward AGENTS.md (2026-10-10). Stated reason: "protect private context" (`f266fdfe`); it contained a private local path and pipeline.
- Original engine and its design decisions (30 FPS float time, float coordinates, ECS systems). 2026-01 to 2026-10-08 (`8e9e404a` #438, tag `original-engine-final`). Replaced by the battle core. Reason: "Three properties of the established behaviour cut across all of `GameEngine`, so they cannot be reached by fixing one system at a time" (PR #42).
- Model-output goldens and trajectory sweeps (the "48-trajectory sweep", walk/kill/spawn goldens). Introduced with M1-M5 (Sep), deleted 2026-10-08 (#426-#431). Replaced by recorded reference battles. Reason: "None of these goldens is a recording of the game" (`c771c4a0`).
- Community stats and the JS reference port as oracle (`docs/secret_stats.md`, `reference/`). 2026-01 to 2026-10-08. Replaced by the game's own tables and recorded traces.
- Gym bridge / Python environment v1 (to 2026-10-08, tag `v-rl-bridge-legacy`). Replaced by the `env` module and the `crforge-env` package. Reason: "ran on the original engine and will be rebuilt on the battle core" (`bd187565`).
- In-repo PPO trainer: added #682 and removed #683 on 2026-10-16 ("Training code lives outside this repository from now on"). A minimal example trainer was re-added in #887 (2026-11-19).
- Milestone roadmap as a live plan: introduced 2026-09-22, frozen "as history" 2026-10-28 (`1e8354e3`). Replaced by "the project's queue" (private).
- Fidelity ledger as a live status: not deleted, but effectively unmaintained after mid-October (5 status-line commits out of 255). Inferred.
- 2v2 team battles on `main`: landed 2026-11-26 (#910-#915), reverted the same day (#916), parked on `twovtwo`.

## Claims versus evidence
- Author says (README) "Tick-exact … held tick for tick, with no tolerance … on every data version it supports". Backed: every case in the three HEAD expectations files is `diagnostic_match`, and the badges branch has 100.0% on 51,115 and 59,029 battles. I could not run anything, and the recordings are private.
- Author says (README Features) "every battle core class says which of its parts are settled and which are not". Not backed: 91 of 264 battle files are unannotated (GUESS by the ledger's own rule).
- Author says (battle-core.md) "Ready for main meant … no class in the battle package is a guess". Not backed at the merge (75 of 243 unannotated) or at HEAD.
- Author says (CONTRIBUTING) "The release notes list behaviour corrections per mechanic". Not backed by the three releases.
- Author says (battle-core.md line 11) the rules follow client 16.635.13. Contradicted by compatibility.md and client-17-upgrade.md (17.456 since 2026-12-02).
- Author says (README) about 127,000 steps a second. Backed by docs/performance.md line 100 (126,720 ± 7,107, 2026-10-28 baseline), measured on an older data version.
- Author says (conformance/README) that CI fails on any outcome change, gains included. Backed by `ReferenceSuite` usage in CI and the #235 commit body; consistent with PR #960, which updated the expectations file in the same change.

## Costs, limits, and what does not transfer
- Suits: a re-implementation of an existing system whose real behaviour can be recorded as traces (a game client, a protocol, a legacy service, a file format). A single owner who can record new oracle data at will, and a domain where "correct" is exact equality per step.
- Costs: a private data repo and dataset, secrets, a 623-line CI with eight jobs and a bot branch, re-recording everything at each upstream client update, and agent prose docs of 200+ KB that only an agent reads.
- Does not transfer: products with no external ground truth (new features, UX, business rules defined by the owner). There, the equivalents of the expectations file and coverage badge do not exist, and only the earlier tracker/ledger forms apply. Those forms decayed here once a stronger signal appeared.
- Self-assessed status (tracker DONE, ledger annotations) drifted from the truth; only the externally recorded oracle stayed honest. A single person merging around 25 PRs a day relies on CI completely, so oracle gaps (2v2 cases removed with their data version, rules resting "on the game's code alone") go unwatched.
- Keeping the agent instructions private keeps the public repo clean, but no outside study (or new collaborator) can see or audit the working rules.

## Notable excerpts
- FidelityStatus.java@ae8017e6: "There is no state for \"not looked at yet\". Game logic is either written against something established or made up, and whoever wrote it knew which."
- PR #39 (https://github.com/voonhous/crforge/pull/39): "Most of the simulator is inferred rather than established, and which parts are which is not written down anywhere. This records it in the code, where it cannot drift."
- conformance/README.md@ae8017e6 line 58: "**Tolerances or special cases.** A comparison that forgives a difference hides it. Fix the battle core, or record the case's real outcome in the expectations file."
- conformance/README.md@ae8017e6 line 69: "The test fails when any case's outcome changes, a case that newly matches included, so every gain and every regression shows up as a reviewed diff of that file."
- docs/battle-core.md@ae8017e6 line 711: "A milestone whose behaviour is not established yet does not start from a guess. It waits."
- docs/battle-core.md@ae8017e6 line 709: "Open work - mismatches, refused content and the recordings of new data versions - lives in the project's queue, not here."
- `c771c4a0` (#426): "None of these goldens is a recording of the game: each is the battle generator's output on the 14.593.1 data, a model of the game's rules."
- `5c93378e` (#811): "docs/battle-core.md had grown to 2,831 lines and 332 KB, three times the next largest doc."
- `.gitignore`@ae8017e6 lines 60-64: "# Claude Code instructions / CLAUDE.md / # Internal scratch/planning files / scratch/"
- PR #923 review (https://github.com/voonhous/crforge/pull/923): "a guessed behaviour shipped as the decoder's output, against \"refuse, never guess\" and the rule that a behaviour with no reference is filed for tracing, not ported from a guess."
- PR #960: "- [x] Wrong answers diverge from the recordings (see above)".

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Recorded game traces as test oracle, no tolerance | P10, P2, P1 | 2026-10-04 | in use | `2897e82b` #235; conformance/README.md |
| Expectations file per data version; CI fails on any outcome change, gains included | P1, P2, P3 | 2026-10-04 | in use | conformance/reference-expectations/*.json; `2897e82b` |
| Coverage score over tens of thousands of real battles after each merge; regression check between neighbouring commits; README badge | P1, P2, P11 | 2026-10-13 | in use | `b7aaab49` #551; build-and-test.yml `badges` job |
| Refuse, never guess: unmodelled input refused with the reason recorded per case | P3, P10, P7 | 2026-09-29 | in use | `237c29c1` #127; docs/architecture.md line 497 |
| Fidelity ledger (`@Fidelity` TRACED/PARTIAL/GUESS, build-enforced notes, report task) | P1, P7, P10 | 2026-09-21 | changed (largely unmaintained since mid-Oct) | `b41cf9b6` #39 |
| Card implementation tracker (DONE/PARTIAL/MISSING checklist) | P1, P3 | 2026-03-09 | abandoned 2026-10-08 | `b5193684`; `47da3f6c` |
| Milestones with a "Held to" evidence column | P1, P7 | 2026-09-22 | done, kept as history | docs/battle-core.md lines 707-729 |
| Assumptions ledger doc ("supplied answers") | P6, P8, P3 | 2026-09-22 (split out 10-30) | in use, growing | docs/battle-core-assumptions.md; `5c93378e` |
| Tests-and-references catalogue doc | P5, P10 | 2026-10-30 | in use | docs/battle-core-tests.md |
| Data lock pinning private oracle data and compatible versions | P8, P9, P1 | 2026-10-04 | in use | crforge-data.lock; coverage.lock |
| Commit/PR bodies with before→after test and reference counts | P1, P10, P11 | 2026-09 | in use (326/874 bodies) | e.g. `ea801e05`, PR #957 |
| Structured PR body: Problem / How it works in the game / What crforge got wrong / What rests on what / Wrong answers diverge | P10, P6 | #843 (Nov), #959 (Dec) | in use, evolving | PR #960 |
| Self-merge with CI as the only gate | P10, P11 | 2026-09-14 | in use | REST PR data; median <1 h |
| Stacked single-behaviour PRs | P9 | #192 (Oct) | in use; caused a lost PR | PR #959/#960 |
| Private CLAUDE.md and scratch/ (gitignored) | P4, P12 | 2026-03-18 | in use (inferred) | `f266fdfe` |
| Outward AGENTS.md/llms.txt/source header asking ports to cite file+commit | Other | 2026-10-10 | in use (llms.txt stale) | `246ae41d` #511 |
| Package boundary test | P5 | 2026-09-21 | in use | BattlePackageDependencyTest.java |
| Test-data rule: no hard-coded game data; three test forms | P2, P8 | by 2026-10 | in use | docs/battle-core.md "Tests and game data" |
| Delete model-output goldens once recordings hold the behaviour | P10 | 2026-10-08 | done | `c771c4a0`, `baf199cb` |
| Hex/assembly CI gate (provenance) | Other | 2026-10-06 | in use | `67b2572b` #357 |
| Release tag per client-range closure with match tables | P1, P11 | 2026-10-27 | in use | releases v16.402.17…, v16.635.13… |
| Tag before deleting; park unsettled work on a branch | P3, P6 | 2026-10-08; 2026-11-26 | in use | tags `original-engine-final`; PR #916 |
| Doc sweeps after a phase ends | P8 | 2026-10-28 | occasional | `1e8354e3` #761, `4f899a83` #805 |
| Split oversized docs; one documentation map; docs site with `--strict` | P12, P8 | 2026-03-18; 2026-10-30; 2026-11-19 | in use | `943a39c9`; `5c93378e`; `5468f1b3` |
| Second engine beside the first, then replace | P7, P2 | 2026-09-22 | done | PR #42; `8e9e404a` |

## Open questions and thin evidence
- The working agent instructions, any skills or commands, and "the project's queue" are private. P4 and P9 handoff are inferred from PR prose and one review, not read.
- Model authorship is inferred (no trailers). The 2026-01/03 phase may be more hand-written than the 2026-09/12 phase; the prose style changed sharply at the September restart.
- The coverage and reference results could not be reproduced: the data repo and dataset are private and nothing from the clone was run. The 100% figures are as published on the `badges` branch.
- Whether the owner reviews PR diffs before merging cannot be told from the repo. The under-one-hour median and the absence of reviews only show that no review is recorded.
- The fidelity-ledger "freeze" is measured on status lines only. Edits to note text were not counted.
- How deferred items move from "filed for tracing" to a recorded reference is visible only after the fact, in PR bodies.
- Leads: the scholarlygaming Clash Royale engine (README Acknowledgements) as the ancestor of this approach; any project that keeps a per-case expectations file updated on every change ("expectation outcome diff as status") would be worth comparing; the outward AGENTS.md-for-porters pattern may appear in other model-ported libraries.
