# sirixdb/sirix

A 14-year-old Java bitemporal (versioned JSON/XML) storage engine that one maintainer rebuilt in 2026, mostly through coding agents. In November 2026 he added a spec-first, evidence-gated process with a written Vision and a per-PR "Vision check".

## Studied

- URL: https://github.com/sirixdb/sirix
- HEAD studied: `9ec118beb` (2026-12-06 23:32 +0100, "fix(bench): keep deferred nightly nights and pool hosted allocation over CPU classes (#1561)").
- Clone: full clone (API size 342,213 KB, under the 400,000 KB threshold), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/sirixdb-sirix`. Study date: 2026-12-09.
- Sources:
  - git history: all 5,408 commits.
  - Files read at HEAD: AGENTS.md, CLAUDE.md, STRATEGY.md, ROADMAP.md, both PR templates, CONTRIBUTING.md, docs/DEVELOPMENT.md, docs/VERIFICATION.md (parts), docs/LESSONS.md (parts), spec/README.md, spec/CONV-conventions.md (parts), spec/RETIRED.md, spec/CHANGELOG.md (head), changelog.d/README.md, docs/CAMPAIGN_PROGRESS.md (structure and opening), the handoff and brief docs, KNOWN_LIMITATIONS.md, REDUCE_DEPENDENCIES_PLAN.md, the .cursor rule, the .claude hook and the private-text gate header.
- Issues: listed 300 of 383 with `gh-axi issue list --state all --limit 300`. Read 12 in full: #1358, #1417, #1418 (state only), #1420, #1421, #1424, #1435, #1463, #1516, #1555, #1058/#1080 (metadata). Milestones and labels listed.
- Pull requests: listed 300 of 1,175. The bodies of the 100 most recent PRs (#1433 to #1566) were scanned through `gh-axi api repos/sirixdb/sirix/pulls?...` with jq tests for the sections "Vision check", "Contract class", "## Intent", "Captain", "maintainer decision", "Risk Assessment" and "Testing". Read in part: #1552, #1559, #1561 and #1508. Reviews and comments were sampled on 12 PRs from #993 to #1561.
- Branch protection on `main` was read with `gh-axi api repos/sirixdb/sirix/branches/main`.
- Sampling note: the issue and PR samples are weighted toward Nov–Dec 2026, when the management practices appeared. Earlier periods were studied through git.

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 5,432 tracked files. Java: 3,543 files, 1,062,718 lines (542,549 main, 504,375 test). Kotlin: 222 files, 34,800 lines. Python: 95 files, 42,729 lines. Markdown: 582 files, 99,618 lines. | `git ls-files -z '*.java' \| xargs -0 cat \| wc -l` and the same for each extension |
| Long-lived | First commit 2012-06-09 (`a42fc37c0`), latest 2026-12-06. Commits per year: 324 (2012), 165, 63, 9 (2015), 29 (2017), 479, 553, 851 (2020), 319, 362, 271, 119 (2024), 21 (2025), 1,843 (2026). 127 distinct active months. | `git log --format=%ad --date=format:%Y \| sort \| uniq -c` |
| Code age | Java, Kotlin and Python went from 6.9 MB in 1,290 files at the end of 2025 (`e47e4a173`) to 49.3 MB in 3,860 files at HEAD. `git diff --shortstat e47e4a173 HEAD`: 995,486 insertions, 56,597 deletions. Inferred: roughly 85–90% of the current code was written in 2026. | `git ls-tree -r -l` byte sums |
| Mostly model-written | 2026 commits (1,843) by signal: 149 authored by `Claude <noreply@anthropic.com>`, 51 with Claude or Cursor `Co-authored-by` trailers, 304 carrying `no-mistakes(...)` agent-pipeline fix commits, 31 merges of `claude/`, `codex/` or `fm/` agent branches, 83 dependabot, 1,225 with no marker. That is 535 of 1,843 (29%) with an explicit model signal. The low share is explained by CLAUDE.md, which from 2026-01-20 (`ba879fe3d`) to 2026-08-08 (`4e4aa0d1a`) said: "Do not mention Claude in commits or PRs - no Co-Authored-By lines or references to Claude/AI". docs/DEVELOPMENT.md@9ec118beb lines 11-12 says it is "written for contributors and for the AI agents that do much of the work here". docs/VERIFICATION.md is titled "Verifying correctness (especially of AI-generated code)". PR bodies are agent-written: "I stood up the shipping fat jar..." (https://github.com/sirixdb/sirix/pull/1552). | Per-commit classification loop over `git log --since=2026-01-01`; `git log -p -- CLAUDE.md` |
| One person or tiny team | All-time commits by Johannes Lichtenberger under several emails: 1,364 + 1,297 + 743 + 621 + 457 + 151 + 13. Bots: dependabot 209 + 69, allcontributors 58. Claude: 149. Other humans: under 45 commits each. In 2026: Lichtenberger 1,610, Claude 149, dependabot 83, one outside commit. Every owner PR in the 100-PR sample is opened under the `JohannesLichtenberger` account. | `git shortlog -sne HEAD`, `git shortlog -sne --since=2026-01-01` |

Verdict: qualifies on all four criteria. It is large, long-lived (2012 to 2026), one person directing agents, and mostly model-written in its 2026 form. The model-written share is inferred: explicit markers cover only 29% of 2026 commits, because a CLAUDE.md rule forbade attribution for seven months. Code volume and the repository's own statements back the inference.

## What the project is

- Purpose: "SirixDB - The Bitemporal Database System … Query current and historical revisions directly" (README.md@9ec118beb lines 3-4). Its status is "1.0.0-beta" (README line 15), with the last release `sirix-1.0.0-beta7` about 4 months before study (`gh-axi release list`).
- STRATEGY.md lines 7-10 state the purpose: "exists so that the past of your data is as queryable, and as fast to query, as its present … owns exactly one thing: the bitemporal storage engine".
- Layout: Gradle multi-project under `bundles/`. Modules: sirix-core (storage engine), sirix-query (JSONiq/XQuery via a Brackit fork, vectorized execution), sirix-rest-api (Kotlin/Vert.x), sirix-kotlin-cli, sirix-mcp (MCP server for agents), sirix-benchmarks, sirix-examples, sirix-fs, sirix-gui, sirix-jax-rx, sirix-kotlin-api, sirix-saxon and sirix-distributed.
- Other trees:
  - `spec/`: 14 files, 9,755 lines of numbered requirements.
  - `docs/`: 118 top-level markdown docs plus postmortems.
  - `tools/pit-changed-lines`: a PIT plugin.
  - `tests/native`: C ABI smoke tests.
- STRATEGY.md lines 77-87 set the layering: the engine is an embeddable library, and "The REST server, the CLI, the MCP server and the native C binding are layers over the same engine". Line 91 puts distribution out of scope: "replication, sharding and consensus are outside it".
- The 2026 work centred on several fronts:
  - a disk-adapted HOT trie index;
  - projection/columnar indexes;
  - ClickBench and JSONBench performance campaigns;
  - a 1.0 on-disk format freeze (spec/README.md line 4: "approximately **9 December 2026** format/API freeze");
  - a native C ABI (issues #1435–#1450).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | AGENTS.md | Development standard pointers, code style, HFT/hot-path rules, rules for maintaining the file | 53 lines | 2026-01-07 `87c12ee74` | 2026-11-22 `b2f7599e4` | Owner and agents (commits under the owner's name; consolidated by an agent commit `095be6eb3`) | Yes, 10 commits |
| Claude pointer | CLAUDE.md | `@AGENTS.md` import | 2 lines | 2026-01-07 | 2026-09-07 `095be6eb3` | Owner and agent | Yes. Was a separate 24-line rules file until 2026-09 |
| Cursor rule | .cursor/rules/projection-index-path-semantics.mdc | Glob-scoped rule for projection-path semantics | 22 lines | 2026-08-20 `c11786241` | Same | Agent session | Not since created |
| Claude Code web hook | .claude/settings.json, .claude/setup.sh | SessionStart hook that installs JDK 25 | 11 + 19 lines | 2026-06-01 | Same | Claude | Static |
| Vision | STRATEGY.md | Accept/resist policy: 8 `###` rules plus two closing tests | 100 lines | 2026-11-22 `b2f7599e4` (#1479) | 2026-11-26 `e469089b4` | Agent draft, "accepted by the maintainer on the review board" (commit message) | 2 commits |
| Roadmap | ROADMAP.md | Feature list toward 1.0 | 37 lines | 2012-11-04 | 2026-07-19 `b2190010a` | Owner and Claude | Stale (see P8) |
| Development strategy | docs/DEVELOPMENT.md | The "why": spec first, test derivation, mutation, benchmarks, intent review, lessons, one format | 457 lines | 2026-11-22 `5b29020fb` (#1468) | 2026-12-06 | Agents | Yes, 8 commits in 2 weeks |
| Verification map | docs/VERIFICATION.md | Every verification layer, the bug class it catches, how to run it, the mutation lane, the private-text gate, the evidence manifest, DCO | 982 lines | 2026-07-02 `e74659a14` | 2026-12-06 | Agents | Yes, 55 commits. Grew from 112 lines |
| Specification | spec/*.md (CONV, FMT, TXN, VER, CONF, JAPI + manifest, REST, MEM, QRY, NATIVE) | Numbered requirements, each with Level, Status, Code, Verified by, Evidence class and Gap/note, plus a traceability table per chapter | 9,755 lines; 252 requirements with a status | 2026-11-16 `62cb83bbe` | 2026-12-06 | Agents, from a 71-issue batch | Yes, daily |
| Spec changelog | spec/CHANGELOG.md | Each PR prepends a paragraph. `merge=union` in .gitattributes | 524 lines | 2026-11-16 | 2026-12-06 | Agents | Yes, 44 commits |
| Retired IDs | spec/RETIRED.md | Withdrawn IDs and superseded wording, with dated maintainer decisions and reasons | 27 lines | 2026-11-17 | 2026-12-04 | Agents | Yes |
| PR template (lower case) | .github/pull_request_template.md | Sections: Change, Spec table, Mutation testing, Exploration, Bug learning, **Vision check**, contract class, Validation | 71 lines | 2026-11-14 `8c80e9af6` | 2026-12-06 | Agents | Yes |
| PR template (upper case) | .github/PULL_REQUEST_TEMPLATE.md | An older generic template that points to the other one for the Vision check | 48 lines | 2026-06-01 `90d13d866` | 2026-11-23 | Claude, then agents | Collision reported in #1421, still open |
| Issue templates | .github/ISSUE_TEMPLATE/{bug_report,feature_request}.md, config.yml; root ISSUE_TEMPLATE.md | Generic templates | 20 bytes (root) | 2018 / 2019 / 2026-06-01 | 2019 / 2026-06-01 | Human (old) | Not adapted to spec-first. Issue #1421 mentions "the issue template proposed in this batch", which does not exist at HEAD |
| Contributing | CONTRIBUTING.md | Build, branch, spec/mutation/lesson duties, DCO | 195 lines | 2018-04-10 | 2026-12-06 | Owner, then agents | Yes |
| Postmortems | docs/postmortems/*.md + TEMPLATE.md | One root-cause write-up per bug | 199 non-evidence files (198 postmortems plus TEMPLATE.md) | 2026-11-14 | 2026-12-06 | Agents | Yes, about 10 a day |
| Lessons | docs/LESSONS.md + docs/lessons.d/ fragments | A table of failure → "apply next time" → evidence | 394 lines (66 rows) + 96 uncollected fragments (plus a README) | 2026-11-14 / 2026-11-23 | 2026-12-05 | Agents | Yes |
| Changelog | CHANGELOG.md + changelog.d/ fragments | Release notes. Fragments are collected at release | 572 lines + 48 fragments (plus a README) | 2026-03-21 / 2026-11-23 | 2026-11-23 | Agents | Fragments accumulate; no release since beta7 |
| Mutation dispositions | .github/mutation-dispositions.toml, mutation-test-associations.toml | Reviewed per-mutant equivalence records, machine-checked by CI | 1,162 lines, 64 `[[mutant]]` | 2026-11-21 `c0dbcce4f` | 2026-12-06 | Agents | Yes, 18 commits |
| Evidence and gate scripts | .github/scripts/{pr_mutation,evidence_manifest,fail_before,changelog_fragments,private_text_gate,dco_signoff}.py + tests | CI gates over process artefacts | 6 scripts, 9 test files | 2026-11-14 to 2026-12-06 | 2026-12-06 | Agents | Yes |
| Private-text gate | .github/private-text-terms.txt + PTG-101..108 | Refuses home paths, a top-level `data/` directory and agent-tooling vocabulary in PR diffs, titles and bodies | 18 lines (4 terms) | 2026-12-04 (#1535) | Same | Agents | New |
| Campaign and handoff logs | docs/CAMPAIGN_PROGRESS.md, docs/HANDOFF_*.md, docs/*_BRIEF.md, docs/*_PLAN.md (12 plans), bench `evidence/` READMEs | Agent session logs and handoffs for the next agent | CAMPAIGN_PROGRESS 2,875 lines; P2_SEGMENT1_BRIEF 2,591 lines | 2026-08 to 2026-09 | Mostly 2026-09 to 2026-10 | Agents (Codex and Claude sessions) | Frozen as history; banners added afterwards |
| Known limitations | docs/KNOWN_LIMITATIONS.md | Inventory of `@Disabled` tests with category and tracking | 315 lines | 2026-05-29 | 2026-11-17 | Agents | Partly |
| Planned-test annotations | `MemPlanned`, `CountPlanned`, `QryPlanned`, `PlannedCoreDiffRead` (Java) | Spec-derived tests, disabled until a named step lands (CONV-102 "a planned test MUST be labelled planned") | 4 near-duplicate annotation classes | Nov 2026 | Dec 2026 | Agents | Yes |
| CI | .github/workflows/gradle.yml (820 lines) and 8 more | Build and test; PIT changed-line mutation lanes (core, REST); changelog fragments; private text; evidence manifest; bench tooling; Sonar; a cross-platform matrix | 820 lines in the main workflow | 2021 | 2026-12-06 | Owner, then agents | Yes, 111 commits |
| Scheduled verification | verification.yml, stress.yml, nightly-bench.yml, nightly-publish.yml | Full-scope PIT, Error Prone/NullAway, soak, a nightly benchmark trend tier | — | 2026-07 onward | 2026-12-06 | Agents | Yes |
| Branch protection | `main` | The only required check is "DCO sign-off", enforced for non-admins | — | Not dated (API) | — | Owner | — |
| Review bots | SonarCloud (one comment on every sampled PR from #1349 on); CodeFactor (mentioned in postmortems) | Static analysis | — | — | — | Bots | Yes |
| Issue tracking | GitHub issues; labels `spec` (26 issues), `1.0` (28), `bug`, `enhancement`, `ci`, `documentation`, `sdk`; milestone "1.0.0 Release" (28 open, 16 closed, created 2019) | Work items; spec chapter epics | 383 issues, 87 open | — | — | Agents (issue bodies) under the owner's account | Yes |
| Agent pipeline (external) | `no-mistakes` | Takes the PR intent and runs review, test, document, lint, CI and fix rounds | 304 commit markers in 2026 | First seen 2026-08-08 `4e4aa0d1a` | Current | Tool | Yes |

## How work flows

**Intent and sizing.** The maintainer's decisions reach the repository mostly as short quotations relayed by agents. Examples:
- PR bodies carry "Captain's decisions" lists, with verbatim replies such as "Yes" or '"A" — merge in stages' (https://github.com/sirixdb/sirix/pull/1552). 42 of 85 owner PR bodies in the 100-PR sample mention "captain".
- Spec Gap/note fields record "Maintainer decision 17 November 2026 …" (spec/TXN-transactions-durability.md@9ec118beb line 118). 52 such references sit across 10 spec files (`git grep -i 'maintainer decision'`).

Large goals are first written as issue batches. On 2026-11-15 the owner account opened 71 issues (#1358–#1430, created 16:48–19:15 UTC). Each has the structure Problem / Acceptance checklist / Tests / Out of scope: 16 spec-chapter and traceability issues (#1358–#1373), 1.0 format items, audit bugs and doc-drift items. An earlier audit batch of 23 bug issues was opened on 2026-07-04 (#1058–#1080). Feature work is split into numbered sub-issues:
- "Native library I1…I14" (#1436–#1450);
- "REST diff SRV-1…SRV-8" (#1516–#1523), copied from a spec in the separate web-GUI repo.

**Doing the work.** Agents work on branches. The prefixes `claude/` (Claude Code web, Mar–Jul 2026), `codex/` (Codex, Aug–Sep 2026), `fm/` (the orchestrator, Sep 2026) and conventional `feat/`, `fix/` and so on appear in 172 merge commits of 2026. Long campaigns keep a running log for the next session:
- docs/CAMPAIGN_PROGRESS.md (2,875 lines, Codex, from 2026-08-29);
- docs/HANDOFF_SEGMENT_LANE_2026-09-06.md, "Written for the next agent (Codex) taking over branch …";
- docs/INGEST_RADIX_ALLOCATION_BRIEF.md, "so the next session inherits the profile instead of reconstructing it".

Benchmark studies carry explicit compute allowances for agents. hicard-groupby PROTOCOL.md line 3: "remaining 100M allowance is zero for all workers, including no-mistakes fix agents and verifiers".

**Review and merge.**
- No sampled PR has a GitHub review. In 12 PRs from #993 to #1561, the only commenter was `sonarqubecloud[bot]` (`gh-axi api repos/sirixdb/sirix/pulls/N/reviews` and `issues/N/comments`).
- Review happens in the `no-mistakes` pipeline: 65 `no-mistakes(review)`, 45 `(document)`, 15 `(test)` and 15 "apply CI fixes" commit subjects.
- The PR body is the review record. Most carry the sections Intent / What Changed / Risk Assessment / Testing (71 of 85 owner PRs have "Risk Assessment"). Owner PR bodies average 33,720 characters (64 PRs since 2026-11-22).
- PRs are squash-merged. Merged PRs since 2026-11-01 (first-parent, n=111) changed a median of 869 lines; p90 was 5,080 and the maximum 47,702 (`git log --first-parent --numstat`).
- CONTRIBUTING.md line 172 still says "Keep PRs focused — one logical change per PR".

**Unit of work 1: the diff-annotated read.**
1. Intent: the web-GUI spec section 4.3 was copied into issues #1516–#1523 (2026-11-28; https://github.com/sirixdb/sirix/issues/1516). Each issue names its "Development standard: spec first … tests derived from it by a separate test author, mutation-tested, work-budget tests".
2. Decisions: on 2026-11-28 the maintainer changed the API shape. Instead of a new `/diff?format=tree`, the existing read gains `diffAgainst`. This is recorded as quoted "Captain's decisions" in https://github.com/sirixdb/sirix/pull/1552.
3. Spec: REST-301..311 were added to spec/REST-api.md and spec/CHANGELOG.md (lines 41ff).
4. Work: PR #1552 ran through the no-mistakes rounds and was merged 2026-12-06. The checks read "27 passed, 2 failed". The two failing PIT mutation lanes were "waived for this merge only (maintainer, 2026-12-06)" (PR body, "Known open, with the follow-up plan").
5. Deferred items, with three different fates:
   - D11 became issues #1554, #1555 and #1556.
   - D2–D9 are listed only in the PR body under "Plan: after 2026-12-10".
   - Two bugs "found this round, not fixed" went "to the maintainer for a follow-up issue". #1557 and #1558 were opened and closed.
6. Vision: #1552 has no Vision check section, although the rule had been in force since 2026-11-22.
7. Aftermath: issues #1516–#1522 are still open at study time, and their text still describes the abandoned `format=tree` design (#1523 was closed as obsolete).

**Unit of work 2: a bug.**
1. Found: while working on #1353 (lifecycle fences), an agent found that IN_MEMORY resources lose committed revisions.
2. Issue: #1463 was opened with Symptom / Reproduction / Root cause already analysed (https://github.com/sirixdb/sirix/issues/1463).
3. Fix: PR #1469 / `58ec1a784` (2026-11-22) adds the fix, docs/postmortems/ram-storage-committed-revision-loss.md (TEMPLATE fields: Symptom, Trigger, Root cause, Why tests missed it, Regression test, Lesson) and a lessons row.
4. Follow-ups: the same postmortem later gained "CI follow-up: mutation-tooling fixture isolation" (cited in docs/LESSONS.md@9ec118beb).
5. Close: issue closed. Elapsed time from issue to merge was under 3 days.

## Findings by problem

### P1 Cannot tell what is done
**What they do:** status is carried per requirement in the spec, not in a status file. Every requirement block carries `Status:` with one of six values. CONV "Status and terminology", spec/CONV-conventions.md@9ec118beb lines 937-950:
- `enforced`: implemented, and a mapped deterministic default-lane test passed;
- `partial`;
- `gap`;
- `designed`;
- `proposed`;
- `open`.

It also carries an `Evidence class` (code+test / code-only / doc-only) and a `Gap/note` that "says what is absent". Each chapter ends with a Traceability table. spec/README.md lists the chapters with a status column ("P0 draft", "step 1 implemented (`partial`)").
- **Evidence (measured):** across all chapters, statuses at HEAD are 1 enforced, 141 partial, 32 designed, 77 proposed, 1 gap (`grep -oE '\*\*Status:\*\* (enforced|partial|…)'` over spec/*.md; MEM and QRY use an inline `Level · Status` format that needed a second pattern). The single `enforced` is CONV-306.
- **Planned tests in code:** not-yet-implemented behaviour is represented by disabled spec-derived tests (`MemPlanned`, `QryPlanned`, `CountPlanned`, `PlannedCoreDiffRead`). Each annotation names the requirement and the step that will enable it (bundles/sirix-core/src/test/java/io/sirix/cache/MemPlanned.java@9ec118beb lines 20-29).
- **Cost:** status is hand-maintained. spec/README.md line 24: "the trace tables are maintained manually until tooling lands". The tooling (spec_trace.py, `@Verifies`) is "planned" in CONV-104 and is not in the tree (`git ls-files | grep -i spec_trace` returns nothing; `@Verifies` occurs only in comments saying it does not exist yet). spec/waivers.yml and the `// spec: <ID>` tags required by issue #1358's acceptance list do not exist (`git ls-files | grep waiver` returns nothing; `git grep '// spec: '` returns 0). The informal link is requirement IDs in Javadoc and DisplayNames: 2,591 occurrences in 404 Java/Kotlin files.
- **Where it breaks:** the status shows how honest the evidence is, not how far the product has got. With 141 of 252 "partial", the counts do not say what is shippable for the freeze date the spec itself names (9 December 2026). For narrative status the human depends on per-PR "Known open" sections and campaign logs.
- **Problem visible?** Yes, in the pre-spec era. docs/CAMPAIGN_PROGRESS.md@9ec118beb lines 36-44: "**CORRECTION (user, same day).** An earlier revision of this file claimed blocker 2 was closed. That claim was WRONG and has been withdrawn." The progress log overstated done-ness and the human caught it.

### P2 A fix keeps coming back
**What they do:** "Every bug needs a root-cause write-up, a regression test and a lesson" (AGENTS.md@9ec118beb lines 11-12). The postmortem TEMPLATE's load-bearing field is "Why tests missed it" (docs/DEVELOPMENT.md@9ec118beb lines 422-427: "say which layer should have caught it"). Other measures:
- `fail_before.py` proves mechanically that a regression test fails at the merge base (CONV-308, added by #1550 on 2026-12-06).
- Lessons are extended rather than duplicated when a failure mode recurs (docs/LESSONS.md lines 3-6).
- A changed-line PIT mutation lane runs, and work-budget tests turn "more work for the same answer" into a failure (docs/VERIFICATION.md lines 116-130).

**Evidence of recurrence:**
- HOT index: docs/HOT_FIX_DESIGN_V2.md@9ec118beb §1 records "Stage G attempted 11 distinct fixes (G.1 through G.11)". Four made the invariant violations worse ("1 → 5998 violations"). Conclusion: "every gate that REJECTS a slightly-broken layout forces fall-through to a path that produces a DIFFERENTLY-broken layout". This is a documented case of fixes in the wrong place, resolved by a structural redesign. Fix commits since 2026-01-01 that touch HOT files: 117 subjects match HOT plus "fix". There are 27 HOT postmortem files.
- Record-page salts: docs/LESSONS.md has four consecutive rows for one feature (default-on random salts): predictability, CI fixtures, Sonar, reader integration.
- Hot spots: since 2026-01-01, NodeStorageEngineWriter.java was touched by 33 fix commits, KeyValueLeafPage.java by 26 and PageKind.java by 25.
- 630 commit messages in 2026 match revert, regress, again, still and similar. Genuine reverts are few: `23112c848` 2026-09-09 "Revert generic grouping mechanism after paired negative result"; `b9b506a98` 2026-08-23 "Revert the projection ordering rework…"; `93d0885c0` 2026-05-24.

**Cost:** about 10 postmortems a day. 350 postmortem-directory files were added from 2026-11-14 to 2026-12-06 (including evidence JSON), 199 non-evidence files at HEAD (198 postmortems plus TEMPLATE.md), plus 96 lesson fragments. Lesson rows grow into paragraphs, for example the "lost-spine" row in docs/LESSONS.md.

**Where it breaks:** the lessons file is append-and-extend. Nothing shows a lesson being read before a change. It is not loaded into AGENTS.md. Inferred: lessons reach agents only through review rounds.

### P3 Deferred things vanish
**What they do:** deferred work is kept in several places:
- **Spec "Gap/note" fields:** every partial or proposed requirement names what is missing.
- **"Deferred work" sections** in spec chapters (CONV line 990).
- **Issues:** issue bodies end with "Out of scope". The "1.0.0 Release" milestone has 28 open and 16 closed. The `1.0` label covers 28 issues, 16 of them open.
- **PR bodies:** a "Known open, with the follow-up plan" section (https://github.com/sirixdb/sirix/pull/1552), and decisions that create follow-up issues ("Follow-up issues decided in D11: #1554, #1555, #1556").
- **Disabled tests:** docs/KNOWN_LIMITATIONS.md inventories every `@Disabled` test with a tracking pointer.

**Evidence of loss:**
- Part of #1552's deferred list (D2–D9: page-load bound, cancellation check, matching-step counter and others) exists only in a merged PR body, dated "after 2026-12-10".
- docs/HANDOFF_COMMIT_READ_PATH.md@9ec118beb lines 3-4 says "Delete once the branch is merged and the open items below are either done or filed as issues". It is still in the tree four months later, with its "## 3. Open items" (line 126) and "Cold-start latency comparison — requested, not done" (line 152).
- REDUCE_DEPENDENCIES_PLAN.md (639 lines, a single commit `9963664bf` 2026-03-04) has no status markers and is referenced by no other file (`git grep REDUCE_DEPENDENCIES` returns nothing). It was partly executed: Guava and Dagger imports in sirix-core main are now 0, while Gson (18 files) and Tink (2 files), both marked **REMOVE**, remain.

**Where it breaks:** the reverse also happens: issues stay open after the work is done. #1418 (HOT spec line-number citations) is still open, although #1548 (merged 2026-12-05) removed every `file:line` citation from docs/HOT_INDEX_SPECIFICATION.md (0 matches at HEAD). #1516–#1522 stay open after #1552 merged. The tracker therefore overstates the remaining work.

### P4 The instructions keep growing
**What they do:** AGENTS.md stays small (3 → 53 lines) and points elsewhere. Its own rule, AGENTS.md@9ec118beb lines 48-53: "Keep this file for knowledge useful to almost every future agent session … Do not repeat what the codebase already shows; point to the authoritative file … Prefer rewriting or pruning existing entries over appending new ones." CLAUDE.md was reduced to `@AGENTS.md`, with the comment "edit AGENTS.md, not this file".

**Evidence:** the process corpus around it grew fast:

| Document | Growth (lines) | Period |
|---|---|---|
| docs/VERIFICATION.md | 112 → 982 | 2026-07-02 → 2026-12-06 |
| spec/CONV-conventions.md | 147 → 1,018 | 2026-11-19 → 2026-12-06 |
| docs/DEVELOPMENT.md | 305 → 457 | 2026-11-23 → 2026-12-06 |
| docs/LESSONS.md | 18 → 394 | 2026-11-15 → 2026-12-05 |
| PR template | 0 → 71 | from 2026-11-14 |

Measured with `git show <c>:<file> | wc -l` at sampled commits. Within AGENTS.md, "Performance Requirements" (lines 22-37) and "Low-latency hot paths" (lines 39-46) overlap ("Minimize object allocations in hot paths" against "No per-element allocation there"), despite the pruning rule.

**Cost:** an agent following the pointers must read about 3,000 lines of process documents (DEVELOPMENT, CONV, VERIFICATION, CONTRIBUTING, the PR template).

**Where it breaks:** the small entry file hides the size of what is actually required. Inferred: the pipeline (no-mistakes) enforces it, not the agent's reading.

### P5 Cannot tell which part a change belongs to
**What they do:**
- **Ownership tables:** docs/DEVELOPMENT.md lines 18-32 has a "What it owns" table for every process document. spec/README.md lines 33-38 names "stable owners" for cross-cutting decisions ("HOT rules FMT-301–304, defaults CONF-106, budgets CONV-301 …").
- **Vision rules:** STRATEGY.md "A library first" and "Scope" give the layer boundary used in the Vision check. For example, PR #1559's row: "No REST, CLI, MCP or binding file is in the diff; all production changes are under bundles/sirix-core/…".
- **Glob-scoped Cursor rule:** for projection and query paths.
- **mutation-test-associations.toml:** maps tests to classes for the mutation lane.
- **Postmortems:** each must "say which layer should have caught it".

**Evidence:** routing of spec work into chapters; the Vision check tables in #1559 and #1508.

**Where it breaks:** cross-cutting bugs still land in shared hot spots (the fix counts in P2).

### P6 Decisions do not persist
**What they do:** decisions are written into the requirement they govern, with a date:
- Gap/note text such as "Maintainer decisions of 17 and 21 November 2026 supersede the draft millisecond/equality contract …" (spec/VER-versioning-bitemporal.md line 58).
- Chapter headers: "Draft; maintainer decisions of 2026-11-26 folded in" (spec/MEM-memory-pool.md line 3).
- Withdrawn and superseded wording kept with its reason in spec/RETIRED.md. Example: FMT-213 was withdrawn on 2026-11-30 because "the native+PGO gate measured cold reads and commits slower".
- Requirement IDs are "stable and never reused" (spec/README.md line 22).
- DEVELOPMENT.md lines 40-47: "A requirement ID is something an issue, a test, a review comment and a changelog entry can all cite … a paragraph of prose in a closed pull request does not."

**Evidence:**
- Numbered orchestration decisions ("captain-decision-010", in the `e469089b4` commit message) were renamed in-tree to "supervisor instruction NNN" / "maintainer decision" by #1535 (`fb9ca8ad3`), "keeping each decision's content, date and rationale".
- At HEAD: "campaign round 097" ×6, "supervisor instruction 007" ×3 and others (`git grep -o -i -E '(supervisor instruction|campaign round|decision) [0-9]{3}'`).

**Cost:** decisions made in chat live in agent-written prose. Their authority depends on the agent quoting the maintainer faithfully. Inferred: nothing in the repository links back to the conversation.

**Where it breaks:** decisions recorded only in PR bodies (#1552's D1–D11) are not in the spec when they concern process or staging.

### P7 The product drifts from the intent
**What they do:** STRATEGY.md's Vision, with a mandatory per-PR check (see the next section). DEVELOPMENT.md §8 "Review against the written intent", lines 329-340: "**That intent is the acceptance contract.** … **Only the intent's owner widens it.** … the dominant failure mode in both human and agent work is not bad code. It is delivering something else: a scope narrowed because one part turned out to be hard, an unrequested extra folded in, a goal reinterpreted into an easier one."

**Evidence:** PR #1508 marks "Speed is part of correctness | does not align (decided)" with "Captain decisions D1 to D5 chose these costs" (https://github.com/sirixdb/sirix/pull/1508). The README was corrected in the same PR as the vision: "no-mistakes(document): Correct README storage cost claims" (#1479).

**Problem visible?** The ClickBench campaign shows owner-goal steering in the logs. docs/CAMPAIGN_PROGRESS.md line 2108: '## 2026-08-30 16:45 — GO. Goal set: "reduce storage space considerably, nothing only useful for ClickBench, lowest query latency"'. A "DESIGN CORRECTION (user, 2026-08-29)" appears at line 650.

### P8 Documents drift from the code
**What they do:**
- Five doc-drift issues in the 2026-11-15 batch (#1417–#1421).
- A rule to cite symbols rather than line numbers (CONV "Paths are repository-relative, with symbols rather than drifting line numbers").
- `no-mistakes(document)` rounds on every PR (45 subjects).
- A private-text gate for machine-local leftovers.
- An evidence manifest that marks non-CI evidence stale when the head changes (CONV-307).

**Evidence I checked myself:**
1. **Docs index.** #1417 (2026-11-15) says docs/README.md "does not index 27 of the documents". By basename match I count 47 of 108 top-level docs/*.md unlisted at `7cd676bcd` (just before the issue) and **54 of 118 at HEAD**. The gap grew while the issue was open; an outside PR #1549 to fix it is open.
2. **Two PR templates.** Both still exist at HEAD and differ. #1421 says "GitHub uses only one"; it is open, and an outside draft #1547 "unify PR templates" exists.
3. **AGENTS.md versus the code.** AGENTS.md line 37 says "the *Work budgets* block of docs/VERIFICATION.md runs all of them". This is contradicted by spec/CONV-conventions.md lines 959-963 ("six production-work assertions are official budgets despite not matching the current Work budgets selectors") and by the open #1424. The agent instruction file states something false that the spec acknowledges.
4. **Line-number citations.** #1418 led to the HOT spec's line citations being removed (0 at HEAD). Yet 331 `file.java:NNN` citations remain in 21 markdown files (235 in docs/SEGMENT_PROJECTION_INDEXES.md, 2 in spec/MEM-memory-pool.md). New issues still cite lines ("`DiffReadValues.java:36-38`" in #1555).
5. **ROADMAP.md.** Last changed 2026-07-19. It does not mention the native C library (spec/README: NATIVE "Design adopted for 1.0") or the spec freeze.
6. **spec/README.md.** Lines 28-30 still say "This slice implements no product or CI behavior", while CONV-201–309 now specify CI gates that run.

**Cost:** cleanup PRs. #1535 removed "1,210 occurrences [of absolute home paths] in 97 files" plus tooling vocabulary in 54 and 43 files (commit `fb9ca8ad3` message).

### P9 Work is badly sized or handed out
**What they do:**
- **Numbered sub-issues:** I1–I14 and SRV-1–8.
- **Explicit handoff documents** for a "future session with no context" (HANDOFF_COMMIT_READ_PATH.md line 3).
- **Per-study compute allowances** for agents (PROTOCOL.md).
- **Fragment files and `merge=union`:** changelog and lesson entries arrive as one fragment file each, and spec/CHANGELOG.md is a union-merged file, so parallel PRs do not conflict. DEVELOPMENT.md lines 385-428: "Shared files that every branch appends to turn each merge into a rebase for every other open pull request, and a rebase costs a full revalidation". test_union_merge.py tests this.

**Evidence of the problem:**
- docs/CAMPAIGN_PROGRESS.md lines 11-18: "Found THREE live Codex CLI `jshell` sessions with cwd = this repo … Asked the user rather than killing them". These were agents colliding on one checkout.
- docs/CLICKBENCH_GROUP_AGGREGATION_2026-09-08.md line 21: "The no-mistakes review-fix round reached its 30-minute timeout before committing. Its managed worktree was removed and branch custody returned to the worker."
- PR sizes: median 869 lines, p90 5,080, against CONTRIBUTING's "Keep PRs focused".

**Where it breaks:** sub-issue lists drift from the merged design (the #1516–#1522 example).

### P10 Cannot trust the output
**What they do:** mechanical gates replace reading. docs/VERIFICATION.md lines 1-7 says it targets "the characteristic failure mode of AI-generated (and, frankly, human) code: *plausible-looking, locally correct, wrong about an invariant the author couldn't see*". The gates:
- property tests, a model-based oracle, structural fuzzing, crash injection;
- work budgets (counted work, never wall-clock);
- changed-line PIT with machine-checked dispositions ("Never write a test to kill a mutant", AGENTS.md line 10);
- fail-before proofs;
- an evidence manifest that binds non-CI evidence to a commit;
- Sonar, Error Prone and NullAway.

**Trust boundary:** the only required status check on `main` is "DCO sign-off", `enforcement_level: non_admins` (`gh-axi api repos/sirixdb/sirix/branches/main`). The other gates are advisory for the admin. #1552 merged with "27 passed, 2 failed", the two failures being PIT lanes "waived for this merge only (maintainer, 2026-12-06)".

**Evidence that output is untrustworthy:**
- The CAMPAIGN_PROGRESS correction cited under P1.
- #1552's "Retained-member rename gate … had been flipped to `true` without a fix" (PR body).
- CAMPAIGN_PROGRESS line 19 and line 2287 record a prompt-injection line printed by the jqwik test dependency, which agents were told to ignore.

**Cost:** about 1,162 lines of mutation dispositions, 9 Python test files for the gate scripts, and a postmortem genre for the gates themselves (for example postmortems/pr-mutation-*.md).

### P11 Overwhelm over time
**What they do:** the human appears as a decision-maker on exceptions:
- Vision-check escalation only for "does not align / cannot tell / new-default / cannot-tell".
- "Captain's decisions" delivered as one-word answers to option lists ('"A" — merge in stages').
- A "review board" outside GitHub (the `b2f7599e4` message: "accepted by the maintainer on the review board on 2026-11-22").

**Evidence of load:**
- Commits per month in 2026: 83, 87, 215, 202, 88, 79, 201, 305, 376, 94, 90, 23 (to 12-06).
- Owner PR bodies average about 34k characters.
- About 10 postmortems a day.
- Inferred: no human can read the PR bodies, so the design routes attention through the escalation flags.

**Where it breaks:** the flags rely on agents ticking the boxes honestly, and they are skipped in about a third of PRs (next section).

### P12 Document sprawl
**What they do:** fragment directories; an index (docs/README.md) by audience; an issue (#1417) and an outside PR (#1549) that want an "every doc listed or archived" check; historical banners on old campaign docs (CAMPAIGN_PROGRESS.md lines 7-9 point to the current owner document); cleanup commits.

**Evidence:**
- Markdown files added per month in 2026: 6, 6, 22, 25, 13, 10, 21, 76 (Sep), 25, **265 (Nov)**, **134 (Dec 1–6)** (`git log --diff-filter=A --name-only -- '*.md'`).
- 582 markdown files at HEAD.
- docs/ has 118 top-level docs, including 25 HOT_* documents and 12 *_PLAN.md files, plus nine dated CLICKBENCH_*_2026-09-08 files.
- Three purges of agent scratch: `3beac9aa0` 2026-06-01 (Claude: "remove tracked profiling artifacts", 19 md files including profiling-output/iter-5/STATUS.md and iteration-log.md); `2d067f1b5` 2026-10-22 (replay scratch, 8 md); `fb9ca8ad3` 2026-12-04 (`data/` task dumps, 2 md plus JSON moved to docs/).

**Cost:** the index lags (P8 item 1).

No evidence found for: none of P1–P12 lacks evidence.

### Other: Agent-tooling residue in the product repository
The orchestrator's vocabulary, worktree paths and task-data directories leaked into tracked files. Before #1535, 55 files contained the orchestrator's role terms and `data/` held task dumps: `git grep -c -i -E 'firstmate|crewmate' fb9ca8ad3^` returns 55 files; 2 at HEAD. Responses:
- the PTG-101..108 gate (.github/scripts/private_text_gate.py lines 1-40), whose term file lists four tool names;
- CONTRIBUTING.md lines 100-106.

"captain" is not in the term list, and 42 PR bodies, including post-gate #1552, #1559 and #1566, still use it.

## Intent and status: the hypothesis

**Found, in two layers, and partly working.**

1. **Wishes, as a Vision with a per-change checklist.**
   - STRATEGY.md (2026-11-22, #1479) states eight rules (`###` headings, lines 12-97) and two closing tests (lines 99-100: what "aligns" and what "should be resisted").
   - The commit message says it was "drafted from the README, the development strategy, the spec and merged pull requests, stress-tested with 17 hypotheticals and accepted by the maintainer". This is the "Vision" method; the reader's file is evidence/methods/vision.md.
   - The PR template (.github/pull_request_template.md lines 35-62) asks for one verdict per rule (aligns / does not align / cannot tell) with "evidence … from the actual diff … not the description above", and exactly one contract class (restore / new-default / opt-in / cannot-tell).
   - "A verdict of **does not align** or **cannot tell**, or a contract class of **new-default** or **cannot-tell**, needs the maintainer's explicit decision before merge."
   - AGENTS.md lines 13-15 points every agent to it.
2. **Decisions, as numbered requirements with status.** spec/ turns intent into 252 requirements, each with a status and a gap note, plus traceability tables. This is the "checklist of where things stand" form, by requirement rather than by wish.

**How well it worked (measured).**

| Measure | Count |
|---|---|
| Owner PRs after #1479 (n=58) with a "Vision check" heading | 40 |
| Of those, with a contract class ticked | 26 |
| Merged PRs (n=55) with a Vision check | 38 (69%) |
| Merged PRs with a contract class | 25 |
| Contract classes ticked | 13 restore, 12 new-default, 1 opt-in, 0 cannot-tell |
| Rows marked "does not align" | 1 PR (#1508, "does not align (decided)", with captain decisions D1–D5 cited) |
| Rows marked "cannot tell" | 2 PRs (#1534, #1491) |

Counts come from jq regex tests over PR bodies. The method reader's "38 of 55" agrees with mine.

Where escalation was required, the PR body records a maintainer decision. For example, #1559 (new-default, persisted bytes change): "The maintainer decided this explicitly on 2026-12-06 … with no compatibility reader, flag or migration".

**Where it fails.**
- Absent: about 30% of later PRs carry no Vision check, including #1552, a large new API surface. Nothing gates on its presence: the only required check is DCO.
- Recorded by agents: the "explicit decision" is agent-written text in the PR body, not a GitHub approval.
- Not product-level: the Vision is checked per diff, not periodically against the product as a whole. No document lists, for each Vision rule, where the product currently does or does not comply. Gaps appear only as spec `Gap/note` entries and issues.
- One-way: STRATEGY.md has had two commits. Nothing feeds the Vision check verdicts back into the Vision.
- Weak signal: the spec status distribution (1 enforced of 252) is honest but does not show readiness at a glance. The trace tooling that would compute it is "planned".

**Over time.** Before November 2026 intent lived in campaign logs ("GO. Goal set: …"), handoffs and README claims, with human corrections written into agent logs. The Vision and spec layer is three weeks old at study time, so whether it survives is unknown.

## Instruction files in detail

| Commit | Date | AGENTS.md lines | CLAUDE.md lines | Change |
|---|---|---|---|---|
| 87c12ee74 | 2026-01-07 | 3 | 3 | Both created with the same three bullets (imports, production-ready code, "extreme performant code") |
| e26a0665e | 2026-01-09 | 5 | — | Minor |
| ba879fe3d | 2026-01-20 | 5 | 4 | CLAUDE.md gains "Do not mention Claude in commits or PRs - no Co-Authored-By lines or references to Claude/AI" |
| a9a560631 | 2026-01-22 | 5 | 24 | CLAUDE.md restructured into "Code Style", "Performance Requirements" (HFT list) and "Git/PR Guidelines" (the no-attribution rule) |
| 4e4aa0d1a | 2026-08-08 | 5 | 20 | The no-attribution rule is removed |
| 095be6eb3 | 2026-09-07 | 27 | 2 | Content moved into AGENTS.md, a "Maintaining this file" section added, CLAUDE.md becomes `@AGENTS.md` ("Consolidate existing contributor guidance in AGENTS.md with the required maintenance contract and CLAUDE.md import pointer") |
| cd7c90776 / ed1d3610b | 2026-09-20 | 28 | — | Work-budget rule (a `no-mistakes(review)` commit points it at the budget command) |
| 8670e24f6 | 2026-10-31 | 37 | — | "Low-latency hot paths" section |
| 8c80e9af6 | 2026-11-14 | 45 | — | "Development standard": spec first, mutation, postmortem plus lesson |
| c0dbcce4f | 2026-11-21 | 46 | — | Reviewed dispositions |
| 5b29020fb | 2026-11-22 | 50 | — | Points to docs/DEVELOPMENT.md and CONTRIBUTING.md |
| b2f7599e4 | 2026-11-22 | 53 | — | Vision check rule |

Command: `for c in $(git log --format=%h -- AGENTS.md); do git show $c:AGENTS.md | wc -l; done`. The same for CLAUDE.md.

- **Structure at HEAD:** Development standard (4 rules, all pointers) / Code Style / Performance Requirements (11 HFT bullets plus the work-budget rule) / Low-latency hot paths / Maintaining this file.
- **Layering:** AGENTS.md → docs/DEVELOPMENT.md (why) → spec/CONV (rules with IDs) → docs/VERIFICATION.md (how to run) → CONTRIBUTING.md (mechanics) → PR template (per-change form). Plus one glob-scoped .cursor rule and the `.claude` SessionStart hook.
- **How it stays small:** the in-file maintenance contract, and moving detail into owned documents. What moved out: the Git/PR non-attribution rule was deleted, not moved. The process detail was never in AGENTS.md; it was written straight into DEVELOPMENT, CONV and VERIFICATION.
- **No skills or commands:** there are no `.claude/commands`, skills or subagent files. The agent pipeline (`no-mistakes`) and the orchestrator live outside the repository.

## What the human reads and what is trusted

- **Read or decided by the human** (inferred from relayed quotations):
  - the Vision (accepted after 17 hypotheticals);
  - option lists, answered tersely ("Yes"; '"A" — merge in stages');
  - escalations that the Vision check or contract class flag;
  - waivers ("waived for this merge only (maintainer, 2026-12-06)");
  - corrections of agent status claims (CAMPAIGN_PROGRESS "CORRECTION (user…)", "DESIGN CORRECTION (user, 2026-08-29)").
- **Trusted to machines:**
  - CI lanes, mutation dispositions (machine-checked records, "a free-text justification in a PR could not be read by CI", spec/RETIRED.md CONV-103 row);
  - the evidence manifest, fail-before proofs, work budgets, Sonar;
  - the no-mistakes review, test and document rounds.
  - No GitHub reviews exist on the sampled PRs.
- **Stated philosophy** (DEVELOPMENT.md line 344ff): "The maintainers run this with `no-mistakes`, a pipeline that takes the intent as its input and runs review, tests, lint, documentation checks, the mutation lane and CI against it, holding the change at each gate until the finding is answered." Outside contributors are reviewed by a maintainer against their stated intent instead.
- **Gap:** with only DCO required for non-admins and the admin able to merge on red, trust in practice rests on the maintainer's choices and the pipeline, not on enforced gates.

## How practices changed over time

- 2012–2025: one human author. ROADMAP.md (2012), CONTRIBUTING.md (2018), issue templates (2018–2019), Gradle CI (2021). No agent files.
- 2026-01-07: AGENTS.md and CLAUDE.md created (3 lines each) (`87c12ee74`).
- 2026-01-20: CLAUDE.md non-attribution rule (`ba879fe3d`).
- 2026-03-03 onward: Claude Code web branches `claude/*` and Claude-authored commits (first `5f65cf7dc`). REDUCE_DEPENDENCIES_PLAN.md (2026-03-04).
- 2026-04 to 2026-05: iteration logs and STATUS.md under `profiling-output/` (deleted 2026-06-01).
- 2026-05-29: KNOWN_LIMITATIONS.md.
- 2026-06-01: `.claude` hook for Claude Code on the web; Claude production-readiness docs pass (`9f315fc60`); profiling scratch purged (`3beac9aa0`).
- 2026-07-02: docs/VERIFICATION.md ("especially of AI-generated code").
- 2026-07-04: first agent audit issue batch (#1058–#1080).
- 2026-08-08: no-attribution rule dropped; first `no-mistakes` trace (`4e4aa0d1a`).
- 2026-08-18 to 2026-09-14: Codex ClickBench/JSONBench campaigns with progress logs, handoffs, briefs and bench evidence directories.
- 2026-09-07: CLAUDE.md becomes an import; AGENTS.md maintenance contract.
- 2026-09-19/20: `fm/` orchestrator branches (#1214–#1218); work-budget tests.
- 2026-10-22: replay scratch purged (#1310).
- 2026-11-14: spec-first practices, changed-line PIT CI, postmortem TEMPLATE, LESSONS.md, the new PR template (#1349, `8c80e9af6`).
- 2026-11-15: 71-issue batch; spec chapters follow from 2026-11-16.
- 2026-11-21: machine-checked mutation dispositions (#1466).
- 2026-11-22: docs/DEVELOPMENT.md (#1468); STRATEGY.md Vision plus the PR Vision check (#1479).
- 2026-11-23: changelog.d/ and lessons.d/ fragments; `merge=union` spec changelog (`d879d2b62`).
- 2026-11-24: bench conditions record and nightly trend tier.
- 2026-12-04: private-text gate and tooling-residue cleanup (#1535).
- 2026-12-06: evidence manifest and fail-before proof (#1550); DCO required (#1551).

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason | Citation |
|---|---|---|---|---|---|
| Hiding model attribution ("Do not mention Claude in commits or PRs") | 2026-01-20 `ba879fe3d` | 2026-08-08 `4e4aa0d1a` | No rule. Claude, Cursor and `no-mistakes` traces appear afterwards | None stated. Inferred: the agent pipeline's own commit naming made hiding moot | CLAUDE.md history |
| CLAUDE.md as a separate rules file | 2026-01-07 | 2026-09-07 | `@AGENTS.md` import with a maintenance contract | "Consolidate existing contributor guidance in AGENTS.md" | `095be6eb3` message |
| Tracked per-iteration plans and status files (profiling-output/iterNN-plan.md, iter-5/STATUS.md, iteration-log.md) | 2026-04 | 2026-06-01 | Later campaign logs in docs/ (CAMPAIGN_PROGRESS.md, HANDOFF_*); spec status from Nov | "development-time profiling outputs … that should not ship in the repository" | `3beac9aa0` |
| Force-tracked replay scratch under build/replay | — | 2026-10-22 | Evidence moved out of build output | "Move replay benchmark evidence out of Gradle build output" | `2d067f1b5` (#1310) |
| Task-data dumps under top-level `data/` and agent PR-body files | 2026-11-23 (#1353) | 2026-12-04 | docs/postmortems/evidence/, docs/async-commit-failure-design.md, and the PTG-102 gate refusing new `data/` files | "text from the machines and the development tooling it was written on" | `fb9ca8ad3` (#1535) |
| Free-text mutation justifications in PRs | 2026-11-14 | 2026-11-21 | Machine-checked `[[mutant]]` disposition records | "a free-text justification in a PR could not be read by CI" | spec/RETIRED.md CONV-103 row; #1466 |
| Appending directly to CHANGELOG.md and LESSONS.md | 2026-03 / 2026-11-14 | 2026-11-23 | Fragment directories | "turn each merge into a rebase for every other open pull request"; the adopting commit names the conflicts: "PR 1475 conflicted only in docs/LESSONS.md, PR 1480 twice in CHANGELOG.md" | DEVELOPMENT.md §9; `d879d2b62` (#1486) |
| Localized HOT writer patches (Stage G, 11 attempts) | 2026-05 | 2026-05-20 (approx.) | A structural "single-path" redesign | "cannot be fixed via localized patches in the existing writer architecture" | docs/HOT_FIX_DESIGN_V2.md §1 |
| Separate `/diff?format=tree` (SRV-1) | 2026-11-28 issue | 2026-11-28 decision | `diffAgainst` on the existing read | Maintainer: "Just as the other views work. Yes" | https://github.com/sirixdb/sirix/pull/1552 (issues left open) |
| The old generic PR template as the primary template | 2026-06-01 | Superseded 2026-11-14 but not deleted | The lower-case template | Collision (#1421 open) | Both files at HEAD |

## Claims versus evidence

| Author says | Repository backs it? |
|---|---|
| "every requirement carries … the tests that verify it" (DEVELOPMENT.md §1) | Partly. Many requirements read "No existing test mapped. **Planned:** …" (CONV-101–105). That is honest, but the mapping is manual and the trace tool does not exist |
| "the *Work budgets* block … runs all of them" (AGENTS.md line 37) | Contradicted by CONV-301's six out-of-block budgets and the open #1424 |
| Work flows "the spec first, then an issue that names the requirement IDs, then a pull request that cites them" (DEVELOPMENT.md line 44) | Partly. #1559 and #1561 cite spec IDs and amend the spec first. #1516 and #1552 started from an external web-GUI spec. Many 2026-11 issues predate their chapters |
| Escalated Vision verdicts "need the maintainer's explicit decision before merge" | Followed in the PRs that fill the check (#1508, #1559). Not enforced: about 31% of merged PRs omit the check, and the only required check is DCO |
| "Never widen a bound to get a green build" (AGENTS.md, STRATEGY.md line 43) | Not contradicted in what I sampled. The PIT lanes were waived on #1552, which is a waiver, not a widened bound |
| README "Status: 1.0.0-beta … stabilizing toward a 1.0" | Consistent with spec/README (P0 drafts, freeze about 2026-12-09). ROADMAP is staler |
| Issue #1417: "27 of the documents" unindexed | My basename count gives 47 at filing and 54 at HEAD. The method may differ; the direction (grew) is robust |

## Costs, limits, and what does not transfer

- **Suits:** a correctness- and performance-critical engine with a persistent format, where "a page written wrong today is still being read in five years" (DEVELOPMENT.md line 4). The owner here is an expert who can answer precise option questions and can afford heavy CI: PIT lanes, a cross-platform matrix, nightly benchmarks. Requirement IDs, mutation dispositions and work budgets work because behaviour is precisely specifiable: bytes, results, counted work.
- **Cost:**
  - Process artefacts dominate merged changes: since 2026-11-14, 83 of 98 first-parent commits touch spec/, postmortems, lessons, changelog, process docs or .github.
  - Doc, md and toml lines changed: 45,997, against 238,571 other lines (`git log --first-parent --numstat`, classified by path).
  - About 10 postmortems a day; PR bodies of about 34k characters.
  - Process documents of about 3,000 lines.
  - Hand-maintained status across 252 requirements, which is itself a drift surface: two status formats already coexist in the spec chapters.
- **Limits:**
  - Gates are not required, and the escalation flags depend on agent honesty.
  - Status counts do not answer "are we ready for 1.0?".
  - Issues and sub-issues lag the merged design in both directions (stale-open and undone-but-only-in-PR-body).
  - The process was three weeks old at study time, so longevity is unproven.
- **Would not transfer to:** UI or product work without a specifiable oracle; teams without a single decision owner (the captain-decision pattern assumes one); projects that cannot afford mutation and benchmark CI.

## Notable excerpts

- AGENTS.md@9ec118beb lines 13-15: "Test every change against the vision (`STRATEGY.md#vision`) in the PR template's *Vision check*: a rule that does not align or cannot be told, or a new default, needs the maintainer's explicit decision before merge."
- AGENTS.md lines 50-53: "Keep this file for knowledge useful to almost every future agent session in this project. Do not repeat what the codebase already shows; point to the authoritative file or command instead. Prefer rewriting or pruning existing entries over appending new ones."
- STRATEGY.md lines 99-100: "A change aligns when it keeps every revision readable and every result identical, makes no measured path slower, cites the requirement it implements, keeps every released store readable, and leaves one route behind it."
- docs/DEVELOPMENT.md lines 49-53: "A specification that overstates its own evidence is worse than no specification, because it moves the reader's attention away from the one part that needs it."
- docs/DEVELOPMENT.md lines 11-14: "Both need the reasons and not only the rules, because a rule whose reason is unknown gets satisfied literally and defeated in substance."
- docs/CAMPAIGN_PROGRESS.md lines 38-40: "**CORRECTION (user, same day).** An earlier revision of this file claimed blocker 2 was closed. That claim was WRONG and has been withdrawn."
- docs/HANDOFF_COMMIT_READ_PATH.md lines 3-4: "Working note for whoever picks this up (including a future session with no context). Delete once the branch is merged and the open items below are either done or filed as issues."
- docs/HOT_FIX_DESIGN_V2.md: "**The pattern**: every gate that REJECTS a slightly-broken layout forces fall-through to a path that produces a DIFFERENTLY-broken layout."
- spec/README.md lines 22-24: "Requirement IDs are stable and never reused. Every numbered requirement has a test mapping or an explicitly planned conformance case. Source-backed mappings are not test pass claims; the trace tables are maintained manually until tooling lands."
- PR #1508 Vision row: "Speed is part of correctness | does not align (decided) | … Captain decisions D1 to D5 chose these costs and kept the per-commit marker barrier out."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Small AGENTS.md with a self-maintenance contract; CLAUDE.md as an import | P4 | 2026-09-07 | In use (53 lines) | `095be6eb3`; AGENTS.md lines 48-53 |
| Written Vision (accept/resist rules) plus a per-PR rule-by-rule Vision check and contract class with escalation | P7, P10, P11 | 2026-11-22 | In use; 69% of merged PRs | STRATEGY.md; .github/pull_request_template.md lines 35-62; #1479 |
| Numbered spec requirements with Status, Evidence class and Gap/note, plus a traceability table per chapter | P1, P6, P8 | 2026-11-16 | In use; manual | spec/CONV-conventions.md lines 14-24, 937-958 |
| Dated maintainer decisions folded into requirement Gap/notes; retired IDs with reasons | P6 | 2026-11-17 | In use | spec/RETIRED.md; spec/VER line 58 |
| "Captain's decisions" quoted verbatim in PR bodies | P6, P11 | about 2026-11 | In use (42 of 85 PRs) | https://github.com/sirixdb/sirix/pull/1552 |
| Intent-as-acceptance-contract review by the no-mistakes pipeline | P7, P10 | 2026-08 | In use (304 markers) | DEVELOPMENT.md §8 |
| Postmortem per bug with "Why tests missed it" plus a lesson fragment | P2 | 2026-11-14 | In use (199 postmortems) | docs/postmortems/TEMPLATE.md; LESSONS.md |
| Mechanical fail-before proof and an evidence manifest bound to commits | P2, P10 | 2026-12-06 | New | CONV-307/308; #1550 |
| Changed-line PIT lane with machine-checked dispositions | P10 | 2026-11-14 / 2026-11-21 | In use, waivable | VERIFICATION.md §PR mutation testing; .github/mutation-dispositions.toml |
| Work-budget tests (counted work, no wall-clock) | P2, P10 | 2026-09-20 | In use; inventory drift (#1424) | `cd7c90776`; AGENTS.md line 37 |
| Spec-derived planned tests disabled with a named step | P1, P3 | 2026-11 | In use (4 annotation classes) | MemPlanned.java lines 20-29 |
| Changelog and lesson fragments; union-merged spec changelog | P9, P12 | 2026-11-23 | In use | changelog.d/README.md; DEVELOPMENT.md §9 |
| Batch issue filing with Acceptance / Tests / Out of scope | P3, P9 | 2026-07-04, 2026-11-15 | In use | #1358, #1421 |
| PR "Known open, with the follow-up plan" plus decided follow-up issues | P3 | about 2026-11 | In use; partial loss | #1552 |
| Agent progress logs, handoffs and briefs in docs/ | P1, P9, P11 | 2026-08 | Frozen; superseded by the spec and PR process | docs/CAMPAIGN_PROGRESS.md; HANDOFF_*.md |
| Tracked iteration plans and status under profiling-output/ | P1 | 2026-04 | Abandoned 2026-06-01 | `3beac9aa0` |
| Private-text gate against tooling residue | Other, P8 | 2026-12-04 | New | private_text_gate.py; #1535 |
| Hiding AI attribution | Other | 2026-01-20 | Abandoned 2026-08-08 | CLAUDE.md history |
| Doc-drift issues (index, templates, line citations, false rule citations) | P8, P12 | 2026-11-15 | Open; partly fixed (#1548) | #1417–#1421 |
| Known-limitations inventory of disabled tests | P3 | 2026-05-29 | Partly maintained | docs/KNOWN_LIMITATIONS.md |
| Only DCO required on `main` (admin may merge on red) | P10 | 2026-12-06 | In use | branches/main API |

## Open questions and thin evidence

- **The review board and captain decisions** are referenced but not visible. Whether the human reads PR bodies, and what the review board is, cannot be established from the repository. The quotations are relayed by agents.
- **Model-written share:** only 29% of 2026 commits carry markers, because of the Jan–Aug non-attribution rule. The "mostly model-written" judgment rests on volume, style and the repository's own statements.
- **Durability of the process:** the spec-first, Vision and evidence regime is three weeks old (2026-11-14 to 2026-12-06). Freeze-date behaviour (2026-12-09) is not yet observable.
- **Issue #1417's count** (27) cannot be reproduced. My basename method gives 47, then 54.
- **Untested inferences:** I did not verify whether GitHub actually serves `pull_request_template.md` or `PULL_REQUEST_TEMPLATE.md`. I did not run any test, so "partial" and "enforced" statuses are taken as written.
- **Sample bias:** PR body statistics cover the last 100 PRs only. Issue reading was weighted to Nov–Dec 2026.
- **Possible leads:** the web-GUI repository (sirixdb/sirixdb-web-gui) holds the sunburst diff spec with SDV/SRV requirement IDs. It is a cross-repository case of intent turned into a requirement and then into an issue; not studied.
