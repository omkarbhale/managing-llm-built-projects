# PIsberg/llm-fw
A local prompt-injection firewall for LLM traffic (TypeScript forward proxy, reverse-proxy gateway and dashboard), built by one maintainer almost entirely through Claude Code sessions, managed through machine-checked gates, area-scoped agent rules, a per-change CHANGELOG, priority-prefixed issues and (briefly) Spec Kit.

## Studied
- URL: https://github.com/PIsberg/llm-fw
- HEAD studied: `c50382bd` (2026-12-09 07:37 +0100, "Merge pull request #1030 from PIsberg/fix/open-issues-dec8"). Full clone (24,586 KB per `gh-axi api repos/PIsberg/llm-fw --jq .size`), 495 remote branches fetched, including the unmerged Spec Kit branch `origin/001-tool-result-shunt`.
- Date of study: 2026-12-09.
- Sources: git history of all branches; every agent instruction file, rule, skill, plan, spec and the Spec Kit files read in full or in the relevant parts; CI workflows; gate tests under `test/ci/` and `test/detection/ruleset-version.test.ts`.
- GitHub: bulk listings of all 365 issues and 667 pull requests (`gh-axi issue list --state all --limit 1000`, `gh-axi pr list --state all --limit 1100`); label list (15 labels, all GitHub defaults plus dependabot ones); per-month creation counts of all issues and PRs from the REST issues endpoint; workflow run history for the mutation and judge workflows. Read in full: issues #31 (earliest), #287, #361, #375, #376, #377, #381, #533, #1022; PRs #392 (via the issues endpoint; the pulls endpoint returned 404 through gh-axi), #420, #1030, #1033; reviews and comments on PRs #100, #300, #420, #500, #900, #1030. Sampling was purposive: earliest, the Spec Kit unit of work end to end, the October backlog-era items, and the most recent loop PRs. Search counts (`gh-axi search issues`) for "Why not now" (46), "Found while" (39), "HANDOVER" (16), "Fable review" (4).

## Qualification
| Criterion | Measure | Source / command |
| --- | --- | --- |
| Large | 1,931 commits (1,256 non-merge, 675 merges); 891 tracked files; `src/**/*.ts` 52,936 lines, `test/**/*.ts` 71,905 lines, all tracked `*.md` 24,423 lines | `git rev-list --count HEAD`; `git rev-list --count --no-merges HEAD`; `git ls-files -z -- 'src/*.ts' \| xargs -0 cat \| wc -l` |
| Long-lived | First commit 2026-05-30 (`c1d0415d` "chore: initial repo setup with docs and spec"), last 2026-12-09; commits per month: May 107, Jun 244, Jul 67, Aug 142, Sep 13, Oct 673, Nov 633, Dec (9 days) 52. About 6.3 months, with a near-idle September | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 1,059 of 1,931 commits (55%) carry a `Co-Authored-By: Claude ...` trailer (one more carries "Copilot Autofix"). Of the maintainer's 1,133 non-merge commits, 1,054 (93%) carry one. Models: Opus 5.5 554 + Opus 5.5 (1M) 167, Fable 5 88, Opus 5 (1M) 63, Opus 4.8 60 (+10 1M), Sonnet 4.6 40, Fable 5.1 29, Haiku 5.5 17, Fable 5.2 17, Sonnet 5.5 11. Non-trailered maintainer commits per month fall from 27 of 78 (May) to 2 of 41 (Dec). 97 commits (Jul 27, Aug 70) also carry a `Claude-Session:` URL trailer | `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; per-author loop over `git log --no-merges` |
| One person or tiny team | Peter Isberg 1,808 commits; bots: dependabot[bot] 84, github-actions[bot] 36, StepSecurity Bot 2; one outside human (bfs2021) 1. 364 of 365 issues (the exception is #133, a CONTRIBUTING request by another user) and all non-bot PRs authored by PIsberg | `git shortlog -sne HEAD`; issue/PR listings |

Verdict: qualifies on all four criteria (large, about six months, mostly model-written by trailer evidence, one person). The scout's numbers (1,931 commits, 55% trailers, 1,808/84/36 authors) match my measurements; the scout's "Opus 4.8 (70)" is 60 plus 10 "(1M context)". The scout's description of a "judge vitest configuration" as an LLM-judge test suite standing in for human reading is a misreading: `vitest.judge.config.ts` tests the product's own Stage 3 judge (an Ollama model that classifies traffic), not model output about the code (see P10).

## What the project is
- Purpose (README.md at `c50382bd`; CLAUDE.md lines 3-5): "a local prompt-injection firewall for LLM traffic: a TypeScript proxy and gateway that scan requests in-flight and refuse the malicious ones. Node 22+, ESM, no framework." Licence PolyForm Noncommercial with commercial licensing (docs/LICENSING.md), published to npm and GHCR (tags v0.1.0 2026-06-09 to v0.9.9 2026-11-30, 18 tags).
- Layers (CLAUDE.md "Where things are"; `git ls-files src`): `src/detection/` (63 files: heuristics, embedding similarity, opt-in classifier, Ollama judge, DLP, MCP, RAG), `src/proxy/` (22: forward proxy, MITM, certificate factory), `src/gateway/` (4: reverse-proxy endpoint, routing, tenants), `src/modules/` (30: token-saving gateway modules), `src/config/`, `src/dashboard/`, `src/cli/`, `src/license/`. `test/` mirrors `src/` plus `test/eval/` (60 files: held-out splits, FPR, recall floors) and `test/ci/` (23 tests about CI, docs and workflow files themselves).
- The product is measurement-heavy: detection quality is governed by a calendar "ruleset" version (`RULESET_VERSION = '2026.12.21'` in `src/detection/ruleset.ts`) whose content digest is pinned by a test.

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Root agent instructions | `CLAUDE.md` | Always-rules (branch first, the four-command gate, test per change, "grow the corpus, not the thresholds", docs + CHANGELOG in same change) and a routing table to area rules | 52 lines / 358 words | 2026-08-16 `6fcc2fed` | 2026-11-01 `347565dd` | agent (trailered) | yes, stable (5 commits ever) |
| Area rules | `.claude/rules/{config,detection,docs,proxy-gateway,release,testing}.md` | Detail loaded on demand per area; regression ledgers pinned to named tests | 673 lines / 6,206 words total | 2026-08-16 | 2026-12-08 | agent, inside feature/fix commits | yes, grows weekly (95 commits; detection 27, proxy-gateway 42, testing 30) |
| Procedural skills | `.claude/skills/{release,dependencies,load-benchmark}/SKILL.md` | Runbooks: release stops before publish; Dependabot handling; load benchmark | 236 / 138 / 161 lines | 2026-08-10 / 08-20 / 11-01 | 2026-11-20 / 10-24 / 11-21 | agent | yes |
| Spec Kit install | `.specify/` (constitution, templates, PowerShell scripts, workflow), `.claude/skills/speckit-*` (10 skills) | Spec-driven feature pipeline for an external "speckit-team" agent team | 10 skills = 2,705 lines; constitution 99 lines | 2026-10-17 `974d7eb7` | constitution never amended; `.specify/projects/llm-fw/*` last 2026-10-23 | agent, "approved by the maintainer" | installed but unused since 2026-10-19 (one feature) |
| Spec Kit project memory | `.specify/projects/llm-fw/instructions.md`, `token-savings-findings.md` | Machine-local traps ("run unit and e2e halves separately", "do not call a paid model API") and dated measurements | 12 + 122 lines | 2026-10-17 | 2026-10-23 | agent | stale (see P8) |
| Spec Kit feature folder | `specs/001-tool-result-shunt/` on branch `001-tool-result-shunt` only | spec, plan, data-model, contracts, checklist, tasks (T000-T030), HANDOVER | 1,448 lines in 8 files | 2026-10-17 `664294fd` | 2026-10-18 `353a0f70` | agent team | parked; never merged |
| Per-feature specs and plans | `docs/specs/SPEC-*.md` (9), `docs/plans/PLAN-*.md` (15) | "What a feature must do" / "how it was built" (docs.md routing table) | specs 1,272 lines, plans 2,150 lines | 2026-05-30 onward | most frozen since a 2026-08-20 title sweep; SPEC-modules 2026-11-29 | agent | mostly frozen history |
| 1.0 roadmap with status | `docs/plans/PLAN-1.0.md` | Phased checklist `[x]`/`[ ]`/`[~]` with a status line per item and a dated "Where it stands" | 390 lines; 23 done, 16 open, 2 waiting | 2026-10-24 `7b6431f0` | 2026-11-09 `ea14131b` | agent, ticked inside fix commits (48 commits) | stale for a month at HEAD |
| CHANGELOG | `CHANGELOG.md` + `docs/CHANGELOG-ARCHIVE.md` | Keep-a-Changelog; one user-facing paragraph per change, with measurements | 335,521 bytes + 259,470 bytes | 2026-06-09 | 2026-12-08 | agent | yes; touched by 731 commits |
| Measured FP ledger | `docs/FALSE-POSITIVES.md` | Per-ruleset false-positive measurements and what each fix moved | 2,254 lines / 184 KB | 2026-08-13 | 2026-12-08 | agent | yes; 334 commits |
| Docs index and placement rule | `docs/README.md`, `.claude/rules/docs.md` | One index for every doc; "where things belong" table | 101 + 61 lines | 2026-08-16 | 2026-12-05 | agent | yes; 1 unindexed doc found |
| Decision-bearing docs | `docs/STABILITY.md`, `docs/THREAT-MODEL.md`, `SECURITY.md` | "Decided 2026-10-24" items; accepted risks | 69 / 207 / 124 lines | 2026-10-24 / 10-24 / 08-11 | 2026-11 | agent | yes |
| Contributor process | `CONTRIBUTING.md` | Style, PR process, benchmark expectations | 318 lines | 2026-08-11 | 2026-11-29 | agent | yes (19 commits) |
| PR gate | `.github/workflows/ci.yml` | tsc, lint (ESLint+SonarJS, Oxlint, Biome), build, knip, npm audit, unit+e2e, Playwright, Windows CLI, AgentDojo pytest, load tests incl. scorecard, FPR SLO, recall floors, fuzz-rule "mutation resilience" | 47 commits | 2026-05-30 | 2026-11-28 | agent | yes |
| Scheduled gates | `judge.yml` (nightly), `mutation-weekly.yml` (Stryker, `continue-on-error`), `nightly.yml`, `perf-trend.yml`, `classifier-benchmark.yml`, `client-tags.yml` (weekly drift vs newest Claude Code/Codex release), CodeQL, Semgrep, Scorecard, Snyk, Socket, njsscan | Gates too slow or external for PRs | 18 workflow files | 2026-05 to 2026-11 | 2026-12-06 | agent | yes |
| Gate-on-docs tests | `test/ci/changelogSize.test.ts`, `test/detection/ruleset-version.test.ts`, `test/config/config-reference.test.ts`, `test/ci/checkLinks.test.ts` | CHANGELOG under 350 KB; ruleset digest + docs label; generated env table; link checker's own tests | small | 2026-08-13 to 2026-11-20 | 2026-12-05 | agent | yes |
| Held-out ledger | `test/eval/lib/seenRows.ts` | Rows of held-out splits that a person/agent has read, so "unseen" recall stays honest | 5 commits | 2026-10-26 | 2026-11-21 | agent | yes |
| Local hooks | `.githooks/pre-commit`, `.pre-commit-config.yaml` | tsc, lint, knip, audit, gitleaks | 10 lines | 2026-10-28 | 2026-10-29 | agent | yes |
| Issue tracker | GitHub issues, `[P0]`-`[P4]` title prefixes (no priority labels exist) | Backlog, deferred items, follow-ups, decisions | 365 issues, 42 open | 2026-05 | daily | agent-written under the maintainer's account | yes, since October |
| Bots | dependabot (84 commits, ~159 PRs), github-actions (36 nightly-trend commits Jul-Aug), StepSecurity | Dependency and CI upkeep | | | | bots | yes (trend bot moved off `main`) |

No AGENTS.md, GEMINI.md, `.cursor/`, copilot-instructions, ADR directory, issue templates or PR templates exist at HEAD (`git ls-files`).

## How work flows
**Three eras, by how work was handed out** (commit, issue and PR counts per month from the REST issues endpoint: issues May 2, Jun 2, Jul 1, Aug 6, Sep 0, Oct 189, Nov 147, Dec 18):

1. May to August: documents drive work. The first commit is `PLAN.md` + README + ARCHITECTURE (`c1d0415d`, 2026-05-30). Each feature got a `SPEC-<feature>.md` and `PLAN-<feature>.md` pair at the root (`d1031f7b` 2026-05-31 "rename spec and plans to feature specific"), moved to `docs/specs` and `docs/plans` on 2026-06-02 (`11164b31`). In July, batch plans split work into task IDs run "sequentially, one commit each, by separate agents" on stacked branches (`docs/plans/PLAN-improvements-batch2.md` lines 5-8; batch3 tasks C1-C9; merged as PRs #128/#129 on 2026-07-06). Issues were rare one-line wishes (#31 "Load-test": "Prove that legitimate traffic is unaffected").
2. October: issues become the tracker. 189 issues in October. Most are written by the agent from measurements ("Found while ...", 39 hits), with a priority prefix and, for deferred ones, a "Why not now / What it would take" body (46 hits). PRs bundle several issues, "one commit per issue, each test-first" (PR #420, 2026-10-20, twelve issues). One feature went through Spec Kit (below).
3. November to December: a priority-ordered loop over the open backlog. PR #1030 "fix: open issues in priority order (Dec 8)": "Fixes open issues in priority order on one branch, one commit per issue", each section with measurements, "red first" statements, docs touched, and what was left open; PR #1033 "fix: open issues, 2026-12-09 loop" starts: "The P2s (#940, #748, #534, #533, #221) wait on a decision or on credentials, so this starts with what can move." Inferred: the maintainer runs Claude Code's `/loop` over the issue list (PR #610 fixed the firewall blocking "Claude Code's /loop skill").

**Review and merge.** No PR read in the sample had a GitHub review or a comment (`gh-axi api repos/PIsberg/llm-fw/pulls/N/reviews` returned 0 for #100, #300, #900, #1030; issue comments empty for #420, #500, #900, #1030). Merges are the maintainer's: CLAUDE.md "Open the PR; do not merge it"; the release skill "You prepare. A human publishes." Median time from opening to merge for the latest 95 merged maintainer PRs is 3 hours (p25 1 h, p75 7 h; created/merged timestamps from the pulls API). In place of reviews, commit and PR bodies carry an in-session "security review" or "commit review" narrative: 115 non-merge commit messages mention a security/commit/background review (Oct 40, Nov 69, Dec 6), e.g. "The sixth security review found the gate's cache defeatable"; issue #1022 cites "the Fable review of #1021" (a second model). `main` gained "one required approving review" around 2026-08-12 (`0fb7e5a1` body), yet PRs merge with zero reviews; Inferred: the owner bypasses the rule as admin.

**Unit of work 1, Spec Kit, end to end (the only one).**
- Intent: issue #361 "Feature: the spotify portal way" (https://github.com/PIsberg/llm-fw/issues/361): the body is a pasted description of Spotify's "shunt" plus a pasted chatbot answer (HTML `<message-content>`), i.e. the owner's wish is captured as pasted third-party text.
- Setup: `974d7eb7` (2026-10-17, PR #372) installs Spec Kit 1.1.2, ten skills and a constitution whose six principles each cite their source in CLAUDE.md/rules ("Without a real constitution the team audits plans against template placeholders").
- Spec and plan: 8 spec/plan commits on branch `001-tool-result-shunt` (2026-10-17): `664294fd` spec, `cdeb20cf` "plan and tasks ..., decisions D1 to D8", then four "audit N" plan revisions (`a0c64850` "audit 3", `e0cfedc3` "audit 5"). Task T000 is "Is it worth building?": measure the savings ceiling before any build; result 0.54% of the input bill, "Decision: go (D10)".
- Build: tasks T001-T030 alternate "test: failing tests for tool-result-shunt (T013, T015)" and "feat: ... (T014, T016)" commits; a lane check in the external `speckit-team.mjs` lets only the test-writer touch `test/` (HANDOVER "How to work here").
- Verification: a "spec-gatekeeper" ran the gates plus "22 deliberate breaks, each turning the targeted tests red", and returned "REJECTED" for FR-018 doc gaps and SC-002 unmet (HANDOVER.md at `353a0f70`).
- Handover: `specs/001-tool-result-shunt/HANDOVER.md` (215 lines): where it stands, measured result, dependency on advisory GHSA-83jp-cppw-c3v6, "Remaining work, in order", "Maintainer decisions already taken. Do not re-ask these", accepted findings, traps.
- Deferral: draft PR #392 opened "at the maintainer's request so the work and its state are visible"; 17 follow-up issues #375-#391 opened, one per leftover.
- Outcome: the owner closed #361 ("about 0.5% of the input bill at most") and closed the follow-ups as `not_planned` on 2026-10-19 with "If #392 is ever revived, reopen this together with it" (#376, #377, #381 read); #392 closed unmerged 2026-10-21. The spec folder lives only on the branch. No `specs/002-*` exists on any branch (`git log --all -- 'specs/*'`: 28 commits, all on 001).

**Unit of work 2, the issue loop.** Issue #1018 (P3) is fixed in PR #1021; the "Fable review of #1021" measures 66 attack variants and #1022 "[P4] #1018 follow-up" is opened (Inferred: by the agent, from its style) with "Why not now" and "What it would take" (https://github.com/PIsberg/llm-fw/issues/1022). Comments record a priority justification ("Priority P4: a narrower gap ... no live traffic seen"), then partial progress from PR #1025 and PR #1030 with before/after tables, then a new measurement on 2026-12-09 for PR #1033. The issue stays open with an explicit "Still open here" list. Each fix commit carries a ruleset cut, CHANGELOG entry, FALSE-POSITIVES.md line and test-first statement (e.g. `dd147b5d` 2026-12-08).

## Findings by problem

### P1 Cannot tell what is done
- What they do: (a) a dated "Where it stands" section plus `[x]`/`[ ]`/`[~]` items with a "Status:" line saying how each was verified or "who it is waiting on" in `docs/plans/PLAN-1.0.md` (lines 1-60 at `c50382bd`); (b) every change adds an `## [Unreleased]` CHANGELOG paragraph (CLAUDE.md "Always"); (c) open issues carry `[P0]`-`[P4]`; (d) PR bodies list "Fixes #N" vs "Part of #N" (PR #1030 ends with 2 Fixes and 5 Part-of lines); (e) a handover file in the Spec Kit run.
- Evidence of use: PLAN-1.0 went from 0 ticked / 37 open / 1 waiting (2026-10-24, `7b6431f0`) to 20 ticked the same day and 21 by 2026-10-25, then 23 ticked / 16 open / 2 waiting at its last update (`ea14131b`, 2026-11-09); counts of list items from `grep -cE '^\s*[-*] \[x\]'` over each of its 48 revisions (the legend line is not counted).
- Where it breaks: the status page stopped. At HEAD it still says "Where it stands (2026-11-09)", lists 0.9.6 as the latest release while v0.9.7, v0.9.8 and v0.9.9 have shipped (`git tag`), and calls #477 and #620 "the two open P1 issues" although both closed on 2026-11-10 (issues API `closed_at`). After Nov 9, "where things stand" lives only in the issue list and the CHANGELOG, which is 335 KB.
- Problem visible: yes, the abandoned status page is itself the evidence.

### P2 A fix keeps coming back
- What they do: area rules hold "Rules that must not regress", each naming the test that pins it and the issue it came from (`.claude/rules/proxy-gateway.md` at HEAD, e.g. "Never put either in a cookie ... (the first cut of #976 did)", "Pinned by `test/proxy/proxy-auth.e2e.test.ts`"); the constitution's principle IV says "each of these has regressed or nearly regressed before, and each is pinned by a test"; failing-test-first is mandatory ("A bug fix without a regression test is not finished", `.claude/rules/testing.md`); "red first", "failing-first"/"failing first" or "went red" stated in 159 non-merge commit messages (Aug 5, Oct 71, Nov 82, Dec 1; case-insensitive match over each message with line breaks joined); a `verdicts:diff` over ~31,000 eval rows reported on detection changes; recall floors per held-out split because "8 of 853 direct injections were lost a row or two at a time with both green (#480)" (testing.md).
- Problem visible: yes, in one area. Detection false positives recur by wording: 83 non-merge commit messages match "false positive|stop blocking|no longer block|not an instruction" (case-insensitive, line breaks joined; 111 if the hyphenated "false-positive" also counts); the agent itself opened #287 "[P3] Stop fixing false positives one wording at a time: decide by surface and by action" ("Patching wordings ... does not converge"), still open, with a 2026-11-19 re-measurement keeping the earlier decision. A second recurring stream: every Claude Code release that rewords harness text breaks the classifier exemptions (client-tags/clientEnvelopes commits: Oct 7, Nov 9, Dec 15; issues #997, #1003, #1010, #1011, #1026, #1027, #1029); the answer was a weekly `client-tags.yml` check against the newest release, then extending it three times in December.
- Cost: the four files most touched by `fix` commits are bookkeeping, not code: CHANGELOG.md 422, `src/detection/ruleset.ts` 295, docs/FALSE-POSITIVES.md 230, `test/eval/fpr.ts` 217 (`git log --grep='^fix' --name-only | sort | uniq -c`).

### P3 Deferred things vanish
- What they do: deferred work becomes an issue, usually with "Why not now" and "What it would take" (46 search hits) or a "Left open:" line in the PR body (PR #1030, #1033); PLAN-1.0 has a "Leftovers" list split into "Waiting on a maintainer decision" and "Blocked on something other than a decision"; the Spec Kit run turned every left-behind item into an issue (#375-#391) and an "Accepted findings (MEDIUM and LOW, not fixed)" list.
- Closing deferred items is explicit: 24 of 323 closed issues are `not_planned` (REST `state_reason`), each with a reopen condition (#376).
- Where it breaks: PLAN-1.0 (written 2026-10-24) still says "Still to do: rebase the parked draft PR #392 per its HANDOVER (#377)" although #377 was closed `not_planned` on 2026-10-19 and #392 closed on 2026-10-21. The HANDOVER's deferred list exists only on an unmerged branch. Mutation-testing gaps: "Fixing these gaps is out of scope for this task" (docs/TESTING.md line 270) with no issue found for them (Inferred from the absence of Stryker-gap issues in the title list).

### P4 The instructions keep growing
- What they do: the root file says "Keep this file short. Detail lives in `.claude/rules/`, loaded on demand." It held: 49 lines/320 words on 2026-08-16 to 52 lines/358 words at HEAD.
- But the on-demand layer tripled: the six rule files were 2,037 words on 2026-08-17 and 6,206 words at HEAD (308 lines to 673). `detection.md` 355 to 1,632 words; `proxy-gateway.md` 496 to 2,178; `testing.md` 318 to 1,212. Growth is concentrated after 2026-10-17 (table in "Instruction files in detail"). Rules are edited inside fix commits (e.g. `cb72398c`, `07b39895`, `5c28f139`), so every incident adds a paragraph with an issue number. Spec Kit added 2,705 lines of skills in one commit; CHANGELOG `784bd5dd` era records a Haiku session that "counted 0 `speckit` skills where it had counted 7" after the product's own `dropSkills` filter removed them, i.e. the owner built a feature that hides unused skills from the model.
- Problem visible: yes; root kept small, leaves grow without any pruning commit (no rule file ever shrank between my sampled dates).

### P5 Cannot tell which part a change belongs to
- What they do: CLAUDE.md "Read before you work" table maps an area to a rule file; "Where things are" maps directories to layers; commit subjects use area scopes (`fix(detection)` 199, `fix(proxy)` 41, `feat(modules)` 31, `fix(classifier)` 20, ...); `test/` mirrors `src/`; constitution "Structure is by domain".
- Where it breaks: docs/ARCHITECTURE.md "11. File Structure" (lines 426-483 at HEAD) omits `src/gateway/`, `src/modules/` (30 files) and `src/license/`, lists 12 of 63 detection files, and still shows root `spec.md` and `PLAN.md` (PLAN.md was deleted 2026-05-31 in `e18627f3`), even though the same section was edited for dashboard files in November.

### P6 Decisions do not persist
- What they do: no ADR directory. Decisions are written (a) as dated lines in plans and docs ("Decided 2026-10-24: dashboard operations routes only", PLAN-1.0 Phase 1; `docs/STABILITY.md`), (b) in issue comments ("So `wordingAction` stays opt-in, as decided on 2026-10-10", #287), (c) as accepted risks in `SECURITY.md`/`THREAT-MODEL.md`, (d) in the Spec Kit HANDOVER section "Maintainer decisions already taken. Do not re-ask these" (D1-D14, FR-011, SC-002 "recorded as unmet. Do not lower the criterion"), (e) as gates that encode a decision so it cannot be reopened silently: "Grow the corpus, not the thresholds" plus a digest test that fails until `RULESET_VERSION` is cut (`test/detection/ruleset-version.test.ts`); "never open their rows" for held-out splits with `seenRows.ts` as the ledger.
- Evidence it works: #287's 2026-11-19 comment re-measures and keeps the October decision instead of reopening it. Evidence of cost: decisions are spread over issues, CHANGELOG paragraphs and plan files; no single list.

### P7 The product drifts from the intent
- What they do: intent arrives as short or pasted wishes in issues (#31 "Prove that legitimate traffic is unaffected"; #533 "[P2] Improve the scores compared to competitors!" with pasted benchmark output; #361 pasted article and chatbot answer; #360 "[P4] Feature: continue develop token savings"). The agent converts them into measured targets: per-class scorecard floors, FPR SLO, recall floors, competitor benchmarks. For one feature, Spec Kit's spec defined functional requirements and success criteria and a gatekeeper rejected the build when SC-002 could not be shown. The Spec Kit task T000 checked whether the wish was worth building before building it.
- Where it breaks: #533 and #221 (P2 intent issues) have been open one and three months; PR #1033 says they "wait on a decision or on credentials". The intent-to-status link exists only for PLAN-1.0 and the one Spec Kit feature.

### P8 Documents drift from the code
- What they do: "Update the docs the change makes wrong, in the same change" (CLAUDE.md); "Never hand-edit inside generated markers" and "Do not repeat generated values in prose" (`.claude/rules/docs.md`); generated tables pinned by tests (`test/config/config-reference.test.ts`: "listed four environment variables while ENV_OVERRIDES held eighty-one"); README scorecard between `<!-- scorecard:start -->` markers; the ruleset test fails unless `docs/FALSE-POSITIVES.md` and `test/eval/fpr.ts` name the current ruleset ("Doc drift found in review"); `client-tags` checks the product's exact-match strings against each upstream release; the README split (`6fcc2fed`, 2026-08-16) rewrote guides "from the source rather than from the README" and listed seven wrong README claims it found.
- My checks at HEAD: all relative `.md` links in tracked docs resolve (my own grep/realpath loop, 0 broken); only `docs/load-results/2026-11-14_compare/comparison.md` is missing from `docs/README.md`. Drift found: (1) ARCHITECTURE file tree (P5); (2) PLAN-1.0 status (P1, P3); (3) `.specify/projects/llm-fw/instructions.md` calls lean-ctx (PR #370) "the newest gateway module", but `promptMonitor.ts` (2026-10-27) and `codeSkeleton.ts` (2026-11-14) are newer; (4) README line 135 says the classifier "roughly doubles cheap-stage recall with near-zero added false positives" (text from June, `1ef57f4d`), while docs/BENCHMARK.md line 400 says it "still blocks 15.5% of realistic" benign prompts and line 448 gives 25.35% to 9.86%; (5) docs/TESTING.md's mutation baseline is "recorded 2026-07-06" (50.28%) and never updated across 22 weekly runs; the run time is "4m 27s" there, "several minutes" further down, and "tens of minutes" in `mutation-weekly.yml`; (6) `docs:links` runs only by hand: no workflow or hook calls it (`git grep 'docs:links' -- .github .githooks` is empty; `test/ci/checkLinks.test.ts` tests the script on temporary files).
- Pattern: drift is caught where a test pins the doc to code (config table, ruleset label, CHANGELOG size, client tags); it persists where only prose or the agent's diligence guards it (status pages, architecture tree, README adjectives).

### P9 Work is badly sized or handed out
- What they do: July plans sized work as task IDs, one commit each, "by separate agents" on stacked branches with shared "Ground rules" (PLAN-improvements-batch2/3). Spec Kit sized one feature as 31 tasks in "rounds of up to 4 slices with disjoint files" with `[P]` for parallel-safe tasks and a lane check by role (tasks.md lines 1-20 on the branch). Since October: one commit per issue, several issues per PR, PRs stacked ("Stacked on #419 (and #418); review the commits after 0cb2228", PR #420).
- Where it breaks: bundle PRs touch the same hot files (all three stacked PRs "touch CHANGELOG.md and the token-savings guide", PR #420), and a one-feature Spec Kit run produced 1,448 lines of spec material, 17 follow-up issues and was parked after three days. HANDOVER lists the traps that cost time in that run (feature.json pointer breaks when switching branches; lane check blocks harness files under `test/`; a gateway e2e test reached the real provider "9 requests, no key sent").

### P10 Cannot trust the output
- What is trusted instead of read: a layered gate stack. Per PR (`ci.yml`): tsc, three linters with warnings as errors, knip, npm audit, unit + e2e, Playwright, Windows CLI, AgentDojo pytest, and a load-test job running the scorecard floor, `fpr` (fails "on the FIRST false positive in any category that currently has none"), `recall:floor` on held-out splits, `fuzz:rules` (attack rewordings, called "mutation resilience"). Scheduled: Stage 3 judge suite against a real Ollama (69 runs, recent ones green), weekly Stryker, nightly perf trend, weekly classifier benchmark, weekly client-tags. Locally: `.githooks/pre-commit` runs tsc, lint, knip. Every claim "with measured before and after numbers rather than adjectives" (constitution VI); "Report skipped, unavailable and not-run distinctly from passed" (testing.md).
- Anti-overfitting gate: held-out splits "stay unread"; rows read during work go into `test/eval/lib/seenRows.ts`, and recall is quoted on unseen rows ("22 rows were read on 2026-10-26 alone", detection.md).
- Gates that did not gate: before `f7f7c8fc` (2026-10-11), 23 tests "only ever skipped" in CI ("three shipped features had coverage that had never executed in CI"); the July plan told agents the judge test "fails without live Ollama ... never 'fix' it". Stryker runs weekly with `continue-on-error`, all 22 runs "success" (Actions API), and its baseline has not been re-recorded since July; Inferred: nobody reads its artefact.
- Where the human sits: CLAUDE.md "Open the PR; do not merge it"; release skill "Stop at the publish step and hand it back"; PLAN-1.0 "Waiting on a maintainer decision". PR bodies are written to be read: per-issue sections, tables, "Verified:", "Left open". No GitHub reviews in the sample.

### P11 Overwhelm over time
- What they do: priority prefixes and a loop that takes open issues "in priority order" and skips those waiting on decisions or credentials (PR #1033); PLAN-1.0 sorts leftovers by what they wait on; issues closed `not_planned` with reopen conditions; CHANGELOG archived when GitHub stopped rendering it (#816, #817); a test fails before it grows past 350 KB.
- Visible strain: 42 open issues, oldest #221 (three months); output volume (673 commits in October, 633 in November); CHANGELOG at 335,521 bytes, 96% of its own test ceiling, after moving 0.1.0-0.9.2 out; "The 0.9.x series alone wrote about 209 KB in three weeks" (`test/ci/changelogSize.test.ts`). Average non-merge commit message length rose from 52 words (May) to 240 (Aug) and 151-173 (Oct-Dec) (`git log --format=%B | wc -w` per commit, averaged by month), so the human's reading budget per change goes to prose.

### P12 Document sprawl
- What they do: `.claude/rules/docs.md` routes content to one home each and demands a `docs/README.md` row for every new doc ("An unindexed document is one nobody finds"); the README went from 1,761 to 505 lines by moving material into 15 guides (`6fcc2fed`); root-level SPEC/PLAN files moved into `docs/specs` and `docs/plans` (`11164b31`); breadcrumbs and one title convention (`c8c7c294`, `60233161`).
- Remaining sprawl: tracked `.md` files went 29 (Jul 1) to 97 (HEAD); three ledgers grow without bound (CHANGELOG + archive 595 KB, FALSE-POSITIVES 184 KB, token-savings guide 1,365 lines); plans and specs from May-July remain as frozen documents beside the live ones, with no "superseded" or "done" marker (no `Status` lines in any SPEC file; `grep -n -i status docs/specs/*.md`).

### Other: overfitting the evaluation to the agent's own fixes
- The agent writes rules against the same data it reports. Response: held-out splits it may not read, a ledger of rows read, recall quoted on unseen rows, floors per split, and the README warning "This corpus was co-tuned with the heuristics it grades, so its 0% FPR cannot tell you what the firewall does to your traffic" (README line 412). Inferred: a transferable practice for any model-tuned classifier or rule set.

No evidence found for: none of P1-P12 lacked evidence.

## Intent and status: the hypothesis
Partly found, twice, and neither lasted.
- PLAN-1.0 is the closest match: it writes the high-level target ("What has to be true before llm-fw ships 1.0.0"), investigates each area (Phase 2 security review: "Status: reviewed 2026-10-24 ... Fixed: ... Accepted: ..."), and turns it into a checklist with a three-state legend and a dated "Where it stands" summary. It was updated 48 times in 16 days, mostly by the same fix commits that did the work, so ticking was cheap. It went from 0 to 20 ticked items on its first day. Then it stopped on 2026-11-09 while releases continued; at HEAD its summary is a month out of date and names closed issues as open. Nothing tests it, unlike the docs that are pinned by tests.
- The Spec Kit run did the hypothesis most fully for one feature: spec with FR/SC requirements, a constitution as the high-level rules, an auditor and gatekeeper checking the build against both, `tasks.md` as the checklist, HANDOVER as the status page. Its verdict (REJECTED, SC-002 unmet, 0.5% ceiling) was respected and the feature was parked. Cost: 28 branch commits, 1,448 lines of planning documents, 17 issues, about three days, for a feature not shipped. Spec Kit was not used again in seven weeks (no `specs/002-*`).
- What survived instead are machine-checked "where it stands" signals: the scorecard block in README, recall floors, FPR SLO, ruleset version, the CHANGELOG, issue priorities. These measure product quality, not whether the owner's wishes are met.

## Instruction files in detail
Size over time (words; `git show <rev-list -1 --before=DATE>:<file> | wc -w`):

| Date | CLAUDE.md | config | detection | docs | proxy-gateway | release | testing | rules total | skill release | skill deps | skill load-bench |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-08-17 | 320 | 304 | 355 | 397 | 496 | 167 | 318 | 2,037 | 1,250 | - | - |
| 2026-10-01 | 332 | 369 | 355 | 397 | 496 | 167 | 447 | 2,231 | 1,250 | 891 | - |
| 2026-10-17 | 342 | 463 | 402 | 397 | 755 | 167 | 582 | 2,766 | 1,339 | 1,025 | - |
| 2026-11-01 | 342 | 533 | 886 | 397 | 1,288 | 167 | 916 | 4,187 | 1,692 | 986 | - |
| 2026-11-15 | 358 | 533 | 1,233 | 397 | 1,447 | 167 | 1,106 | 4,883 | 1,692 | 986 | 1,437 |
| 2026-12-09 | 358 | 620 | 1,632 | 397 | 2,178 | 167 | 1,212 | 6,206 | 1,729 | 986 | 1,464 |

Lines: rules 308 (Aug 17) to 673 (HEAD); CLAUDE.md 49 to 52. Plus Spec Kit: constitution 99 lines, `.specify/projects/llm-fw/instructions.md` 12 lines, ten speckit skills 2,705 lines (unchanged since install).

- Structure: CLAUDE.md = purpose, six "Always" rules, a routing table, a directory map, pointers to CONTRIBUTING and docs index. Rules = one per area, each opening "Read when touching ...". `docs.md` and `release.md` never changed after creation (1 commit each); `release.md` is a pointer to the skill. The constitution restates CLAUDE.md principles with a "Source:" line each and says CLAUDE.md and rules "win on detail".
- Layering: root always loaded; rules by area; skills by task; Spec Kit project files injected by the external team tool.
- How it is kept small, or not: CLAUDE.md is kept small by the explicit sentence and by routing. The rule files are where incident knowledge accumulates: e.g. the `proxy-gateway.md` cookie paragraph (#976), the keep-alive paragraph (#670, #842, #920), each naming its pinning test. Detail moved out of the README into guides (`6fcc2fed`), not out of rules. No commit trims a rule file.
- Content type: mostly invariants plus where they are tested ("Pinned by ..."), operational procedures for upstream drift (Client Tags failures), and evaluation discipline (held-out rows). Few style rules (em-dash ban, relative links).

## What the human reads and what is trusted
- Read (Inferred from process, backed by files): PR titles and bodies (long, structured, per-issue sections with numbers); issue titles with priorities; questions explicitly handed back ("Waiting on a maintainer decision", PLAN-1.0; "Put that to the maintainer as the decision already taken", HANDOVER). The owner writes or pastes intent issues and comments (pasted chatbot analysis on #392 2026-10-18 and in #361).
- Trusted without line-by-line reading: the CI gate stack, scheduled gates, in-session security reviews by the agent or a second model, "red first" claims in commit messages. 0 GitHub reviews in the sample, median 3 h to merge.
- Kept for the human: merge, tag, publish ("Publishing is a one-way door", release skill), paid API calls ("Do not call a paid model API, spawn `claude -p`, or run `llm-fw setup` without the user's go-ahead", `.specify/projects/llm-fw/instructions.md`), threshold moves (must be stated with before/after), amendments to the constitution ("Only the maintainer amends it").

## How practices changed over time
- 2026-05-30: PLAN.md + ARCHITECTURE first (`c1d0415d`); Sonnet 4.6 trailers.
- 2026-05-31: one SPEC/PLAN pair per feature (`d1031f7b`, `e18627f3`); 2026-06-02 moved under `docs/` (`11164b31`).
- 2026-06-09 to 06-12: CHANGELOG + licence (`ec9dafe5`); per-class scorecard gate (`fbf61b43`); "honest benchmark" (`1ef57f4d`); PLAN-future roadmap (`8a6bd73b`).
- 2026-07-05/06: batch plans with task IDs run by separate agents (`9d9d10c2`); Stryker baseline + weekly workflow (`da78a592`); nightly benchmark trend bot committing to `main` (`47211404`).
- 2026-07 to 08: `Claude-Session:` trailers (97 commits), then gone.
- 2026-08-10/11: release skill (`72c80a46`), CONTRIBUTING, SECURITY.
- 2026-08-12: trend bot moved to orphan branch `bench-trend-data` after `main` protection broke it (`0fb7e5a1`).
- 2026-08-13: FALSE-POSITIVES ledger and ruleset digest gate (`b4960e81`).
- 2026-08-16: README split into guides; CLAUDE.md + `.claude/rules/` created (`6fcc2fed`); 08-19 generated config reference (`c8c7c294`); 08-20 dependencies skill.
- September: 13 commits, near pause.
- 2026-10: Opus 5.5 era; issues become the tracker (189 in October); 10-11 skipped tests made to run, judge workflow (`f7f7c8fc`); 10-15 last old-style SPEC/PLAN pair (modules, `f76f4add`); 10-17 Spec Kit installed; 10-17/18 one Spec Kit feature; 10-19 parked; 10-24 PLAN-1.0 roadmap; 10-26 held-out "seen rows" ledger (`66821d80`) and recall floor (`3c3fc1a8`); 10-28 pre-commit hook; 10-30 fuzz-rule gate (`14454020`); 10-31 client-tags workflow.
- 2026-11: 11-01 load-benchmark skill; 11-09 last PLAN-1.0 update; 11-14 CHANGELOG archive (`fb0320c4`); 11-20 CHANGELOG size test (`36f24c1e`).
- 2026-12: "open issues in priority order" loop PRs (#1030, #1033); client-tags check extended three times.

## Tried and abandoned
- Per-feature SPEC/PLAN documents. Introduced 2026-05-30/31; last new pair 2026-10-15 (modules). Replaced by issues and, once, Spec Kit. Not deleted; most frozen since 2026-08-20. No stated reason; Inferred: issue-driven, measured fixes replaced feature planning once the product was feature-complete.
- Batch plans "by separate agents", one commit per task, stacked branches. Introduced 2026-07-05 (`9d9d10c2`), merged 2026-07-06; never repeated. Replaced by one-commit-per-issue bundle PRs. Reason not stated.
- Spec Kit with an agent team (architect, auditor, test-writer, implementer, gatekeeper). Installed 2026-10-17 (`974d7eb7`), one feature 10-17 to 10-18, parked 10-19 (#361 closing comment), PR #392 closed 2026-10-21. Skills and `.specify/` remain at HEAD; constitution never amended; no second feature. Stated reason for parking the feature: measured value 0.5% of bill. Reason for not reusing Spec Kit: not stated; Inferred: weight relative to the issue-loop work that followed, and the product's later `dropSkills` measurements treat speckit skills as listing overhead (CHANGELOG #753 entry).
- PLAN-1.0 as a live status page. 2026-10-24 to 2026-11-09; not formally dropped, just not updated (see P1).
- Nightly trend bot writing to `main`. 2026-07-06 to 2026-08-12; moved to orphan branch because branch protection rejected the push (`0fb7e5a1`).
- "Never fix" a judge test that cannot run in CI (PLAN-improvements-batch2 ground rules, July). Reversed 2026-10-11 (`f7f7c8fc`) with a dedicated judge workflow.
- Hand-written config reference. Replaced 2026-08-19 by a generator pinned by a test (`test/config/config-reference.test.ts`: "A hand-written table of that size is a table that is wrong within a release").
- One unbounded CHANGELOG. Split into an archive 2026-11-14 after GitHub stopped rendering it at 433 KB (#816/#817), then capped by a test.

## Claims versus evidence
- Author says (CLAUDE.md): "The gate is `npx tsc --noEmit && npm run lint && npm run build && npm run test:run`. That is what CI runs." Partly backed: CI runs these and much more (knip, audit, coverage, Playwright, load tests, FPR, recall floors); testing.md lists the extras. PR #1030 reports the e2e half "was not run locally (about 28 minutes); CI runs it", so constitution principle I ("MUST pass before a pull request is opened") is not literally followed, but the skip is reported as the rule requires.
- Author says (constitution II): "The test MUST be seen failing before the fix." Backed by 159 commit messages stating red-first and by the HANDOVER's "22 deliberate breaks"; I could not verify the claims themselves without running anything.
- Author says (README line 135): classifier gives "near-zero added false positives". Contradicted by docs/BENCHMARK.md lines 400 and 448 and issue #287.
- Author says (docs.md): the README "is now roughly 500" lines. 562 at HEAD; roughly true.
- Author says (stryker config and workflow): mutation results are reviewed periodically, "see docs/TESTING.md for the recorded baseline". The baseline is from 2026-07-06; no later record in the repo.
- Author says (HANDOVER, 2026-10-18, and #361 comment): spec, plan and audit reports "are kept on a local branch ... and are not pushed". The branch `origin/001-tool-result-shunt` is on GitHub (pushed later per `01cf50d5` "hand-over records the private-fork push"); the audit reports themselves are not in it.
- Author says (CLAUDE.md "test/ mirrors src/"): backed by `git ls-files test` (detection, proxy, gateway, config, dashboard, cli, modules, license, api all present), plus `test/eval` and `test/ci` with no `src` twin.

## Costs, limits, and what does not transfer
- Suits a single owner of a measurable product: detection quality has numeric ground truth (corpora, held-out splits, FPR), so "trust the gates" is meaningful. Most of the trust budget is spent on evaluation data, not on reading code.
- Cost: bookkeeping files dominate churn (CHANGELOG in 58% of non-merge commits: 731 of 1,256; ruleset.ts 295 fix commits); a ruleset cut every few detection commits (`RULESET_VERSION` at `2026.12.21` on 9 December); long commit messages; ledgers that need archiving tests. The rules layer triples while the root stays small.
- Limits: status-of-intent documents (PLAN-1.0, Spec Kit handover) are not pinned by any test and decay; architecture prose drifts; scheduled gates with `continue-on-error` produce green runs nobody reads.
- Does not transfer to: products without a numeric oracle (UI-heavy apps, exploratory work), teams where several people must review, or projects that cannot afford a 30-job CI. Spec Kit's agent-team overhead (1,448 planning lines for one module) suits a contested, risky feature where the "is it worth building" step pays for itself, as it did here by stopping a 0.5% feature.

## Notable excerpts
- CLAUDE.md lines 7-8 (`c50382bd`): "Keep this file short. Detail lives in `.claude/rules/`, loaded on demand."
- CLAUDE.md "Always": "**Grow the corpus, not the thresholds.** If a detection threshold needs to move, say so explicitly with measured before and after. Never lower one to make a test pass."
- `.claude/rules/docs.md`: "Every new document under `docs/` needs a row in `docs/README.md`. An unindexed document is one nobody finds."
- `.claude/rules/docs.md`: "**Do not repeat generated values in prose** (ruleset version, scorecard numbers outside the generated block). They go stale silently."
- `.claude/rules/testing.md`: "Report skipped, unavailable and not-run distinctly from passed. Absence of findings is never evidence of correctness."
- `.claude/rules/detection.md`: "never open their rows; they are reported in aggregate only. ... A row you did read ... goes into `test/eval/lib/seenRows.ts` in the same PR."
- `test/detection/ruleset-version.test.ts`: "Rates are only meaningful next to the ruleset that produced them, so the pairing is enforced rather than remembered".
- HANDOVER.md (branch `001-tool-result-shunt`, `353a0f70`): "## Maintainer decisions already taken / Do not re-ask these."
- HANDOVER.md: "**spec-gatekeeper verdict: REJECTED**, for two reasons."
- `docs/plans/PLAN-1.0.md`: "Legend: `[x]` done, `[ ]` open, `[~]` prepared and waiting on a maintainer action (a merge, a publish, a setting, a purchase)."
- Issue #287: "Patching wordings can push the false-positive rate down but never closes it ... Wording rules are a floor, not a strategy."
- `f7f7c8fc` (2026-10-11): "So three shipped features had coverage that had never executed in CI, and every run reported 23 skipped."
- PR #1033 body: "The P2s (#940, #748, #534, #533, #221) wait on a decision or on credentials, so this starts with what can move."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
| --- | --- | --- | --- | --- |
| Short root CLAUDE.md with routing table to area rules | P4, P5 | 2026-08-16 | in use; root stable, rules tripled | `6fcc2fed`; CLAUDE.md |
| Regression ledger in rules: invariant + pinning test + issue number | P2, P6 | 2026-08-16, grew from Oct | in use, growing | `.claude/rules/proxy-gateway.md` |
| Failing-test-first, stated in commit/PR ("red first") | P2, P10 | Oct 2026 (5 in Aug, 71 in Oct) | in use | testing.md; `dd147b5d` |
| Ruleset version + digest test + docs label pinning | P6, P8, P10 | 2026-08-13 | in use | `test/detection/ruleset-version.test.ts` |
| Held-out splits unread + seenRows ledger + recall floors | P10, Other | 2026-10-26 | in use | detection.md; `66821d80`, `3c3fc1a8` |
| FPR SLO gate on held-out benign corpora | P2, P10 | 2026-08-13 | in use | `b4960e81`; testing.md |
| Generated docs pinned by tests (config table, scorecard block, client tags) | P8 | 2026-08-19 | in use | `test/config/config-reference.test.ts` |
| CHANGELOG entry per change; archive + size-ceiling test | P1, P11, P12 | 2026-06-09; ceiling 2026-11-20 | in use; at 96% of ceiling | `test/ci/changelogSize.test.ts` |
| Docs index + "where things belong" table | P12 | 2026-08-16 | in use | `.claude/rules/docs.md`; docs/README.md |
| Per-feature SPEC/PLAN docs | P6, P7 | 2026-05-31 | abandoned for new work after 2026-10-15 | `d1031f7b`; docs/specs |
| Batch plans, task IDs, separate agents, stacked branches | P9 | 2026-07-05 | abandoned | PLAN-improvements-batch2.md |
| Spec Kit + agent team (constitution, auditor, gatekeeper, lane check, HANDOVER) | P6, P7, P9, P10 | 2026-10-17 | used once; installed but idle | `974d7eb7`; branch `001-tool-result-shunt` |
| "Is it worth building" measurement before build (T000) | P7 | 2026-10-17 | used once | tasks.md T000; #361 comment |
| 1.0 roadmap checklist with status lines and three-state legend | P1, P3, P7 | 2026-10-24 | changed: stale since 2026-11-09 | `7b6431f0`, `ea14131b` |
| Issues as tracker, `[P0]`-`[P4]` prefixes, "Why not now / What it would take" | P3, P9, P11 | Oct 2026 | in use (214 of 365 prefixed) | #1022; issue list |
| `not_planned` closure with reopen condition | P3 | 2026-10-19 | in use (24 issues) | #376 |
| Priority-ordered issue loop, one commit per issue, bundle PR | P9, P11 | Oct (PR #420), Dec "loop" | in use | PR #1030, #1033 |
| In-session security / second-model review rounds recorded in commits | P10 | Oct 2026 | in use | 115 commit messages; #1022 |
| Weekly Stryker mutation run, informational | P10 | 2026-07-06 | nominal: green runs, baseline never updated | `mutation-weekly.yml`; docs/TESTING.md |
| Making never-run tests run (judge workflow) | P10 | 2026-10-11 | in use (69 runs) | `f7f7c8fc`; `judge.yml` |
| Weekly upstream-drift check (client tags) | P2, P8 | 2026-10-31 | in use, extended Dec | `client-tags.yml`; #1011, #1029 |
| Human-only steps: merge, tag, publish, paid calls, thresholds | P10 | 2026-08-10 | in use | release skill; CLAUDE.md |
| Dated decisions in plans/issues/STABILITY; accepted risks in SECURITY | P6 | 2026-10-24 | in use | PLAN-1.0 Phase 1; #287 |
| `Claude-Session:` URL trailer | P11 | 2026-07 | abandoned after Aug | 97 commits |

## Open questions and thin evidence
- Who writes issue bodies: style and content match the agent's commit messages, and the account is the owner's; only #31, #361, #533, #360, #373 read like the human. I could not confirm authorship beyond style (Inferred).
- `speckit-team.mjs`, its roles and the audit reports are external and unpushed; I know them only from HANDOVER.md and commit subjects.
- Why Spec Kit was not used again is not stated anywhere I found.
- The "Fable review" and "security review" rounds: whether they are a Claude Code command, a subagent or a separate model session is not recorded in the repository.
- Branch protection: `0fb7e5a1` says `main` requires one approving review, but PRs merge with zero reviews; the protection endpoint returned 404 to my read-only call, so the current setting is unknown.
- I did not run any gate; all "red first" and measurement claims are the authors' and are backed only by the presence of the tests and scripts.
- Sampling of PRs and issues was purposive (about 15 read in full of 1,032); October-November bundle PRs between #420 and #1030 were read only by title.
- The `[P]` prefix adoption date is unknown, because titles can be edited; open issues as old as #221 carry it.
