# saurabhav88/EnviousWispr
A solo-built, open-source (GPLv3) macOS dictation and meeting-notes app (Swift, on-device ASR plus optional LLM "polish"), built with Claude Code and Codex, whose agent instructions are kept out of git but whose GitHub issues, PR bodies, commit trailers, CI scripts and a few force-added plan files expose much of the process.

## Studied
- URL: https://github.com/saurabhav88/EnviousWispr
- HEAD studied: `93ef0e2b` (2026-12-09 00:15 -0500, "fix(live-preview): say "26 of 54 on this Mac" on the Languages row (#5282) (#5291)"). Date of study: 2026-12-09.
- Clone: partial (`--filter=blob:limit=300k --no-checkout`; repo is 704,907 KB per `gh api repos/... --jq .size`). Files read with `git show HEAD:<path>`; history with `git log`.
- GitHub: full metadata dump of all 2,888 issues and 2,393 PRs through GraphQL (title, state, stateReason, labels, dates, first 300 chars of body; script in the scratch tools folder). Read in full (body and comments): issues #134, #317, #3213, #3618, #4341, #5058, #4506, #5281 (4 comments), #5287, #3729, #3959 (11 issues); PRs #422, #1783, #5289 (3 PRs). PR body template use measured on 300 PR bodies: the first 100 GraphQL search results for author:saurabhav88 PRs created in 2026-04, in 2026-08, and 2026-11-15..2026-12-09 (search order, not random). REST search API was rate-limited mid-study; label counts were taken from the GraphQL dump instead.
- Author's two blog posts are in the repo (`website/src/content/blog/building-commercial-software-solo-with-claude-code.md`, 2026-03-26; `website/src/content/blog/claude-code-system-june-2026.md`, added 475ae590 2026-06-19). Statements from them are marked "Author says".

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 2,888 commits; 6,437 tracked files; Swift: `Sources/` 1,204 files about 449k lines, `Tests/` 1,483 files about 532k lines (approximate: blob line counts via `git cat-file --batch`); 2,888 issues, 2,393 PRs (2,331 merged) | `git rev-list --count HEAD`; `git ls-tree -r HEAD`; GraphQL dump |
| Long-lived | First commit 309a0666 2026-02-16; HEAD 2026-12-09; every month active: Feb 116, Mar 454, Apr 222, May 194, Jun 171, Jul 268, Aug 286, Sep 342, Oct 351, Nov 396, Dec 88 commits | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 971 of 2,888 commits (33.6%) carry a `Co-Authored-By: Claude ...` trailer (Opus 4.6 to Opus 5, Sonnet, "Fable"); trailers vanish in Jul-Aug and Oct-Dec. A second signal, model self-review trailers `Self-audit-grep:` / `Self-audit-owner:` (4,913 / 4,906 lines), starts 31b07942 2026-06-23. Commits with either signal: 2,275 of 2,778 non-bot commits (81.9%); since 2026-07-01: 1,345 of 1,689 non-bot (79.6%). 185 PRs come from `codex/` branches and 59 from `claude/` branches. The hardening plan states "There is no human engineer on this project; Claude Code is the engineer." | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk count over `%an`/`%B`; PR `headRefName`; `docs/feature-requests/issue-319-2026-04-18-q2-hardening-epic.md` §0.1 @HEAD |
| One person / tiny team | One GitHub account: authors "EnviousCoder" 2,271, "saurabhav88" 419, "Envious Labs" 88 share one noreply id and are mapped together by `.mailmap`; bots: dependabot 54, release bot 39, github-actions 14, cloud-model routine 3. Issues: 2,860 of 2,888 opened by `saurabhav88`; 1 external PR | `git shortlog -sne HEAD`; `.mailmap` @HEAD; GraphQL dump |

Verdict: qualifies on all four criteria. Large, about 10 months long, one person, and mostly model-written, with one caveat: trailers prove only a third of commits; the rest relies on the self-audit trailers, branch names and the repository's own statements (Inferred).

Scout notes verified: 2,888 commits, 971 trailered (34%), one person, Beads to GitHub Issues: all confirmed. The scout's "only 1 of the latest 100 carries a trailer" fits my monthly counts (Oct-Dec almost none). The scout's guess that the tiered CLAUDE.md, rules and hooks "may be gitignored" is confirmed: `.gitignore` @HEAD ignores `.claude/`, `CLAUDE.md`, `AGENTS.md`, `.codex/`, `docs/` and `scripts/*`.

## What the project is
- Product: "Free, on-device AI dictation and meeting notes for macOS ... your voice never leaves your Mac" (README.md @HEAD lines 1-60). There are two tools: dictation (keybind, then ASR with Parakeet or Whisper, then optional LLM polish, then paste) and EnviousMeet (meeting recorder, speaker labels, summaries).
- Architecture: Swift Package / Tuist project (`Package.swift`, `Project.swift`, `Tuist.swift`) split into 27 Sources modules (`EnviousWisprCore`, `Audio`, `ASR`, `Pipeline`, `PostProcessing`, `LLM`, `LocalPolish`, `Services`, `Storage`, `AppKit` with 612 files, etc.). The design rule "Heart and Limbs" says the record-to-paste path must never fail while extras degrade gracefully (Bible §2.1; blog posts).
- Around it: `website/` (Astro marketing site, help centre, blog: 598 files), `workers/` (Cloudflare workers: daily report, weekly digest, download counter, Sentry triage and cloud-model "routine" prompts), `scripts/` (CI, eval harnesses, mutation battery, githooks), `design/atlas/` (screen atlas), `DESIGN.md` (design book).

## The management surface
Most of the management surface is deliberately local-only. Visible traces are listed first, then the hidden layer as far as tracked files and commit messages reveal it.

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| CLAUDE.md (tracked era) | `CLAUDE.md` | Tier-1 agent instructions | 48 to 110 to 66 lines | 309a0666 2026-02-16 | untracked 54152521 2026-03-03 | agent (Claude trailers) | Continues locally (gitignored); not visible |
| AGENTS.md | `AGENTS.md` | Beads (`bd`) boilerplate | 150 lines | c9c71814 2026-03-03 | deleted 0dc30eff 2026-03-16 ("superseded by CLAUDE.md") | `bd init` | Dropped |
| `.claude/` brain (tracked era) | `.claude/{agents,knowledge,skills,rules}`, `settings.json`, 4 hookify rules | Agents, knowledge, skills, hooks | 83 files, 409 KB at 54152521^ (12 agents 99 KB, 13 knowledge 126 KB, 51 skill files 172 KB, 1 rule 510 B) | 04a2c62a 2026-02-17 | untracked 54152521 2026-03-03 and 5af0d398 2026-03-06 ("brain is local-only") | agent | Local-only since March |
| Hidden rules and knowledge (referenced) | `.claude/rules/*.md` (at least 12 named in commits: architecture-rules, code-design, code-workflow, content-brand, no-arbitrary-timeouts, swift-concurrency-patterns, swift-patterns, telemetry-contract, testing-philosophy, tools-and-apps, validation-discipline, workflow-process; also github.md, codex-cli.md, grounding-discipline.md, session-behavior.md cited by name); 31 distinct `.claude/knowledge/*.md` named in commit messages; `.claude/scripts/` (claim-sweep.sh, check-cited-symbols.py, mark-uat-and-tier.sh ...) | Tiered rules with named IDs (`<file>.md RULE: <slug>`, global `GR-...`) | not visible | Feb-Mar | ongoing | agent and founder | Yes (cited in Dec commits) |
| Feature-request plans | `docs/feature-requests/` | One plan per issue (`issue-N-YYYY-MM-DD-slug.md`) | 31 tracked .md; 167 distinct plan paths cited in commit messages, 153 of them not tracked | 49fc0f9f 2026-02-18 | d37dabc3 2026-11-29 | agent | Yes, but mostly gitignored ("gitignored, main checkout" in issue comments) |
| Feature tracker | `docs/feature-requests/TRACKER.md` | Master checklist with Plan and Code status per feature | 101 lines, 22 features (8 code done, 14 not) | 49fc0f9f 2026-02-18 | untracked 5c11361f 2026-03-03 | agent | Dropped |
| Hardening "Bible" | `docs/feature-requests/issue-319-2026-04-18-q2-hardening-epic.md` | Single source for one epic: laws, audit, phases, status table, ship criteria, changelog | 3,373 lines; 21 commits | c59b6135 2026-04-20 (already 3,230 lines) | b38c4a55 2026-05-05 | agent | Closed with the epic (v1.35, 2026-05-02) |
| Audits and review transcripts | `docs/audits/` | Codex/council review outputs, receipts | 17 commits; files up to 1.7 MB | 2026-04-20 | 2026-07-28 | agent and tools | Committed Apr-Jul only; later audits cited as "gitignored" |
| Beads tracker | `.beads/` | Issue DB synced to git | 70 "bd: backup" commits 2026-03-03..03-07 | c9c71814 2026-03-03 | ignored 0dc30eff 2026-03-16 | bd tool | Dropped 2026-04-05 (#134) |
| GitHub Issues | 2,888 issues, 52 labels (`P0`-`P4`, `epic`, `task`, `feature`, `research`, `area:*`, `test-hardening`, `codex-review`, `sentry-triage`, `auto-triaged`, `release-action`, `founder-hold`, `legacy-bead`, `tik-*`) | Tracker of record since 2026-04-05 | 76 open at study | #133 2026-04-05 | daily | agent via founder account; routines | Yes |
| PR template | `.github/pull_request_template.md` | Summary, Recipe trailer rule, Known limits, pre-merge checklist | 56 lines; 13 versions (29 to 56 lines) | 83acd7cf 2026-03-02 | ed2f38ed 2026-12-04 (Known limits) | agent | Yes; rarely followed verbatim (see P10) |
| Issue templates | `.github/ISSUE_TEMPLATE/test-hardening.md`, `sentry-triage.md` | Executable mutation recipe; Sentry auto-triage shape | 4.2 KB, 0.7 KB | 1d8cb4c0 2026-04-15; 95b6d0a0 2026-09-07 | 30b0bf2e 2026-09-13 | agent | Yes |
| CI governance doc | `.github/CI-GOVERNANCE.md` | Required check, drift detector, release flow | 101 lines; 10 commits | ca2a6986 2026-03-23 | 2b446169 2026-10-18 | agent | Partly stale (see P8) |
| Pre-push hook | `scripts/githooks/pre-push` (+ `install.sh`) | Runs `fast-checks.sh` and Recipe check on a detached worktree of each pushed commit; requires validation receipt | 1,624 lines; 11 commits | 5eb2bce9 2026-10-07 | 2026-11-29 | agent | Yes |
| Fast checks | `scripts/ci/fast-checks.sh` | "the ONE list of quick, deterministic checks" shared by pre-push and CI | 799 lines, 22 members | 2026-10-07 | 2026-11-30 | agent | Yes |
| Required CI | `.github/workflows/pr-check.yml` (`build-check` aggregate of 5 jobs), `release.yml` (9 jobs), `cache-warm.yml`, `codeql.yml`, test-hardening recipe workflow | Gate | 33 KB, 83 KB | 83acd7cf 2026-03-02 | Dec | agent | Yes |
| Architecture fitness tests | `Tests/EnviousWisprTests/Architecture/` (48 files, 16 `*Freeze*` suites; 22 `*FreezeTests` suites across `Tests/`), `TestInventoryFreezeTests`, `scripts/check-dependency-direction.sh` | Ownership/boundary ceilings, dependency direction | 48 files | 74af4106 2026-04-30 (Phase E) | ongoing | agent | Yes |
| Design book | `DESIGN.md`, `design/atlas/`, `scripts/design/generate-tokens.py`, `DesignTokensSyncTests`, `DesignLiteralRatchetTests` | Approved look plus tokens; generator and tests keep code in sync | 527 lines; atlas 180 files | 27043fd9 2026-11-11 | 2026-12-07 | agent | Yes |
| Settings map | `reference/settings-map.md/.json`, `scripts/settings-map/` | Generated map of all Settings nodes; CI `--check` | 8,156 lines; 146 commits | 465dcada 2026-10-07 | Dec | generator | Yes |
| Release-notes probes | `.github/release-notes/v*.md` + `.probes`, `scripts/ci/check-release-probes.sh` | Each release note's on-screen string must exist in the Release binary | 4 releases | #3729 (Oct) | v2.6.2 | agent | Yes |
| Routines (scheduled agents) | `workers/sentry-triage/routine-prompt-tik-sentry.md` (489 lines), `routine-prompt-tok-codex.md`, `workers/cloud-models-routine/routine-prompt.md`, `workers/ollama-library-routine/routine-prompt.md` | Daily Sentry triage (TIK), Codex PR-feedback triage (TOK), weekly model-list updates | reference copies ("may drift from the live prompt") | 1d8cb4c0 2026-04-15 | a40769c1 2026-12-04 | agent | Yes |
| Founder digests | `workers/daily-report/`, `workers/weekly-digest/` | Product-health digest "for the founder's morning read" | README 27 KB | #1433 (Jul) | Dec | agent | Yes |
| `.gitignore` as policy record | `.gitignore` | Each re-included script carries its reason ("a gitignored validator can only be run by someone who remembers it exists") | 520 lines; 126 commits | 2026-02-17 | 2026-12-04 | agent | Yes |
| Local-only run folders | `AgentArtifacts/enviouswispr/runs/...` (outside repo), `.validation/runs/` (2 files tracked) | Plan-review and measurement evidence | not visible | - | - | agent | Yes (cited in #5281) |

## How work flows
- Sizing and handing out. Every unit is a GitHub issue. Issues carry `Tier: SMALL | MEDIUM | LARGE | REFACTOR`, `Lane: Code | Content`, `Modules:` and `Test:` lines (Tier appears in issue bodies from Apr, peaking 57 in Aug). Epics hold a "Tracker" checklist of PR-A/B/C slices (#3729). Large work is cut into "chunks" with founder gates between them (#5281 chunk 1 measurement "gates all wiring"). There is no assignment to agents in GitHub: one founder account, with sessions (Claude Code, Codex CLI, Antigravity) running in parallel worktrees on shared Macs, coordinated by a machine-wide dev-app lock (`scripts/lib/dev-app-lock.py`, #3400; the Antigravity holder came in c60b4412 2026-11-23) and a hidden `tools-and-apps.md RULE: peer-occupancy-procedure` (cited in 7 commit messages).
- The workflow, reconstructed from Bible §0.6 and issue comments: Gate 0 (read the issue's prior context; enforced by hooks `check-issue-prior-context.sh`, `gate-gh-issue-view.sh`), Gate 0.5 (User Rubric), Gate 1 (founder intent and decisions), plan file from `docs/feature-requests/TEMPLATE.md`, council (GPT plus Gemini "what did we forget"), Codex "grounded review" rounds until `PROCEED-AS-PLANNED`, Gate 2 (founder approves the plan), implementation on the main thread, "Phase 3" validation (full local test run, Live UAT on the dev app), Codex whole-diff review rounds, PR, `@codex review` in the cloud, `build-check`, squash merge, a closing comment on the issue.
- Review: no human code review. CODEOWNERS is `* @saurabhav88`. PR reviews are `chatgpt-codex-connector` comments after "@codex review" (#5289, #1783). Codex findings are filed as `codex-review` issues "Codex finding: ... (from #N)" (186 issues, Apr-Nov) by the TOK routine.

Unit walked end to end: #5281 to PR #5289 (look-alike learning)
1. Intent: issue #5281 (2026-12-08) states the user-visible failure with log evidence and "Founder decisions (Gate 1, 2026-12-08)" numbered 1-6. Part of #3953, builds on #3975. https://github.com/saurabhav88/EnviousWispr/issues/5281
2. Plan: comment "Gate 2 APPROVED (founder, 2026-12-08). Plan: `docs/feature-requests/issue-5281-2026-12-08-learn-look-alike-repeats.md` (gitignored, main checkout) ... Reviews: Codex coverage pass plus grounded review rounds 1-7 (founder allowed rounds 5+ after round 4's PIVOT), ending PROCEED-AS-PLANNED. One independent refuter before round 3. Run folder: `AgentArtifacts/...`".
3. Measurement gate: comment "Chunk 1 measurement result": the held-out safety bound failed (33 eligible targets vs 149 needed; 3 of 71 should-not-learn targets learn). "Founder decision 7: ship the look-alike rule anyway ... The two-week release review ... stays the safety net." Founder decision 8 came after round 2.
4. Agent work: squash commit 308854fa (2026-12-08) contains five branch commits, each with `Self-audit-grep:` / `Self-audit-owner:` trailers and "founder decision 7/8" references.
5. Review: PR #5289 body, sections What / How / Lane / Validation / Known limits: "Codex whole-diff review: 10 rounds; round 10 clean", "Each review fix was broken on purpose and its test went red before the fix was restored", full local run "18198 tests, PASS", live UAT log lines. Cloud Codex: "Didn't find any major issues." https://github.com/saurabhav88/EnviousWispr/pull/5289
6. Merge and follow-up: closing comment "Validated: ... Not validated live: the he/him control ... Reopen if a released build learns a word from an unrelated rewrite". Deferred work goes to `release-action` issue #5287 "At release: ... then its two-week review" with a Codex-verified help-text patch and a kill criterion ("look-alike regret above twice judge regret turns the look-alike shortcut off"). https://github.com/saurabhav88/EnviousWispr/issues/5287
Elapsed time: issue to merge in under one day (05:05Z to 16:27Z on 2026-12-08).

Second unit (epic scale): #3729 "CI: speed and reliability". The body opens with a quoted "Founder direction (2026-10-13)", then audit evidence ("gitignored, main checkout"), plan path, and a "Tracker" with Planning / PR-A / PR-C+D / PR-B / Close-out checkboxes, each ticked with PR numbers and merge shas, plus one unticked deferral ("Cache paths trimmed ... deferred: no build-and-test metrics ... revisit"). https://github.com/saurabhav88/EnviousWispr/issues/3729

## Findings by problem

### P1 Cannot tell what is done
- What they do: (a) Feb: `docs/feature-requests/TRACKER.md` with separate Plan and Code checkboxes per feature (49fc0f9f 2026-02-18; at untrack 14 of 22 features not coded). (b) Apr-May: the Bible's §6.1 status table (19 rows, `SHIPPED (PR #422, 2026-04-20)` style) plus §30 changelog versions v1.0-v1.35, with "Resume after a gap: §30 Changelog bottom to top + §6.1 phase table" (Bible §0.3). (c) Now: epic issue bodies with a "Tracker" checklist and a `Status:` line (#3729: "Status: **Gate 2 approved 2026-10-13. Building PR-A.**"); issue closing comments with "Validated / Not validated live / Reopen if" (#5281); the `in-progress` label (99 issues).
- Evidence the problem shows: in the Bible the status table lagged reality twice. v1.24 (2026-04-30): "R3 + R4 ... shipped weeks ago ... but the §6.1 status column still read PLANNED". v1.32 (2026-05-02): "five rows still reading `PLANNED` despite their issues being CLOSED weeks ago". Its §25 ship-criteria checklist has 119 `- [ ]` and 0 `- [x]` at HEAD even though v1.35 records "Epic #319 CLOSED" (counted with `grep -c '\- \[x\]'`). The real done-signal was the table plus changelog, kept current by "Bible Rot" housekeeping commits, not the checklist.
- Cost: dedicated reconciliation commits (v1.24, v1.32, v1.34 were cell edits and an adversarial Codex fact-check pass, `docs/audits/2026-05-02-bible-adversarial-review.txt`, 1.5 MB).
- Where it breaks: status for the whole product lives in 76 open issues plus local plans; there is no project-wide dashboard of the work (the daily report covers product telemetry, not work state).

### P2 A fix keeps coming back
- What they do: architecture "freeze" tests (22 `*FreezeTests` suites, 16 of them under `Tests/EnviousWisprTests/Architecture/`, e.g. `EngineIdentityFreezeTests`, `ClipboardIsolationFreezeTests`); a mutation battery (`scripts/mutation-battery.py`) driven by `test-hardening` issues with executable recipes (424 issues, Aug-Dec) run by an "overnight session" (commits 1d12c1bb, 14a21912, b8c9c8d4 "bind five hardening survivors from the overnight battery"); the `Recipe:` commit trailer enforced by `recipe-check` and pre-push (PR template; f117c127 2026-09-13; 7d09031c 2026-10-08); "class sweep" issues ("#4280 ... like #4267 did (class sweep)"); named rules cited in commits: `codex-cli.md RULE: enumerate-the-class-when-review-rounds-repeat` (7), `RULE: fix-the-path-that-runs-first-not-the-one-you-were-reading` (3), `RULE: deleting-a-test-carries-the-burden-of-adding-one` (3).
- The TIK Sentry routine's reopen rule targets false regressions: "A closed GitHub issue's state changes from closed to open ONLY when you can articulate ... what is genuinely different" (`workers/sentry-triage/routine-prompt-tik-sentry.md` @HEAD). It was rewritten in #1431 after "two real false reopens (#980 2026-07-09, #1332 2026-07-12)".
- Problem visible: the paste fallback recurs across the year: #313 (Apr, P3), #440 (Apr, P1), #703 "Paste fallback recurred on production v2.0.0" (May), #980 (Jun, P2), #1332 (Jul), open epic #2705 "Paste delivery refactor" (Sep). `PasteService.swift` (33) and `PasteCascadeExecutor.swift` (26) are among the files most touched by `fix` commits. Top: `TelemetryService.swift` 71, `WisprBootstrapper.swift` 68 (`git log --format=@@%s --name-only` filtered to subjects starting with `fix`). 32 issues carry the `regression` label. Only 3 commit subjects contain "revert" in 2,888 commits (`git log --format=%s | grep -ci revert`).
- Cost: test-hardening issues peaked at 196 created in Oct; the recipe gate was narrowed to core-path changes on 2026-10-18 (2b446169, #3934), and creation fell to 38 in Nov and 4 in Dec.

### P3 Deferred things vanish
- What they do: the PR template "Known limits" section (ed2f38ed 2026-12-04): "Leftovers this PR does not fix ... one line each: what it is, why it is not fixed here, and the later PR or plan step that owns it ... A new GitHub issue only as global GR-STAY-IN-SCOPE allows". `release-action` issues hold work deferred to a release ("At release: ...", 12 issues, e.g. #5287, #5064). `founder-hold` (5 issues) and "(parked)" titles (#3953, #2893). `P4-backlog` label (173; 16 open). Codex review findings become issues (186 `codex-review`). Bible rule: "Phase B ... merged OR formally deferred with written reason filed as a new issue" (§25.1).
- Backlog cleanups are explicit and audited: 119 issues closed NOT_PLANNED on 2026-10-17, 53 on 2026-11-09, 56 on 2026-11-28, each with a reason comment. #3618: "Closed in the 2026-10-16 backlog cleanup (founder request). Out of date ...". #4341: "Folded into #3853, which now tracks what is left. This close fixed nothing and dropped nothing." #5058: "Folded into #4604 during the 2026-11-28 backlog cleanup (github.md PROC: backlog-cleanup item 1). The remaining work is tracked there as a checklist line." plus a machine-readable `<!-- tik-close: class=duplicate ... canonical=#4604 -->`.
- Measured: open issues 66 (2026-04-30), 39 (06-30), 143 (09-30), 233 (10-15), 118 (10-31), 134 (11-30), 76 (12-09), computed from created/closed dates in the dump. 574 of 2,888 issues were closed NOT_PLANNED.
- Where it breaks: "Known limits" appears in 38 of 100 sampled late-Nov/Dec PR bodies and 3 of 100 in Aug. Deferred items whose plans live only in gitignored files cannot be audited from the repo.

### P4 The instructions keep growing
- What they do (Author says, March post): "a three-tier system": Tier 1 `CLAUDE.md` "under 100 lines", Tier 2 `.claude/rules/` with `paths:` frontmatter so "Claude sees about 146 lines of instructions instead of 400+", Tier 3 `.claude/knowledge/` never auto-loaded. June post: "the brain has grown from 2 scoped rule files to 11, and from 13 knowledge documents to 60 ... The library got bigger. The desk stayed clear." Hooks keep "knowledge files from getting bloated".
- Repository backing: tracked CLAUDE.md stayed 35-110 lines in Feb-Mar (table below). The March numbers match the tracked tree at 54152521^ (1 rule file plus `swift-patterns`, 13 knowledge files, 12 agents, 51 skill files). After March nothing is visible; commit messages name at least 12 rule files and 31 knowledge files, which is consistent with the June claim (Inferred). Rules carry stable IDs (`validation-discipline.md RULE: validate-automated-review-findings`, cited 16 times; `GR-NO-DASHES`, `GR-NO-CLOUD-SPEND`, `GR-STAY-IN-SCOPE`), so code comments and templates can point at a rule instead of restating it ("Owner of the rules below: .claude/rules/testing-philosophy.md RULE: write-the-test-by-day-run-the-battery-by-night", test-hardening template).
- Accretion visible elsewhere: the TIK routine prompt "accreted" to "~700 lines" and was rewritten in #1431 ("The fix is not more machinery on top"); it is 489 lines at HEAD. The PR template grew from 29 to 56 lines in 13 edits. The Bible §0.3 "load map" (which sections to read per task) is a within-document answer to size.
- Where it breaks: the growth of the instruction set cannot be measured from the repo after 2026-03-06.

### P5 Cannot tell which part a change belongs to
- What they do: module split into 27 targets with `scripts/check-dependency-direction.sh` (a `fast-checks.sh` member); ownership ceilings as tests (Bible Phase E: "AppState concrete-collaborator ceiling (≤ 19), AppState line-count ceiling (≤ 1050 = 954 + 10%)" (v1.21 changelog entry)); plan-time "Ownership justification" added in v1.23: "TEMPLATE.md — new §3b ... Plan must name the owner, justify why this owner", Gate 1 "This will live on [X] because [reason]". Commit trailers name the owner: `Self-audit-owner: LearnMemory.lookAlikeWitness owns witness rules ...` (308854fa). Labels `area:*` (11 areas; used on 541 issues created in Oct). Code-comment owners ("the one owner of ...", `.gitignore` comments for #3013, #3142).
- Problem visible: the Bible's origin is a "god object": "AppState.swift — 965 lines, coordinates 10+ domains" (§4.1); "AppState deletion migration (epic)" #763. The design book issue #4506 measured "About 7 separate notice/banner components" and "233 hand-typed `cornerRadius:` numbers", i.e. the agent rebuilt parts instead of locating existing ones.

### P6 Decisions do not persist
- What they do: decisions recorded as dated, numbered "Founder decisions" in issue bodies and comments (#5281 decisions 1-8; #4506 "Founder decisions so far (2026-11-11)"); "founder" (case-sensitive) appears in 472 commit messages (Apr-Dec), e.g. "Bars locked at 0.70 / 0.80 by founder decision 7". Decisions embedded at the point of use: `.gitignore` ("founder decision 2026-07-05, #1329"; "founder decision: embed, never download"), `DESIGN.md` `reasons` block ("14pt is the FLOOR ... (founder directive 2026-07-03)"), generated into code comments by the token generator. A Bible decisions file `issue-319-open-decisions-2026-04-18.md` (D10, v1.18). Gate 0 hook forces reading issue history "so I do not re-solve something already decided" (Author says, June post; hook names in Bible §0.4). A rule `RULE: move-recorded-reasons-before-simplifying` (5 citations).
- Problem visible: `TestInventoryFreezeTests.swift` header: "That conclusion was committed a month before this suite was written, and re-deriving it cost four review rounds." A settled design question (use a real Swift parser) was reopened because nothing pointed to it.
- Cost: decision text lives in the founder's issue stream; the local plan files that hold the full reasoning are not in git.

### P7 The product drifts from the intent
- What they do: DESIGN.md as "single source for how the macOS app looks", with "The look is approved ... A visible change needs the founder's approval as its own change", enforced by `DesignTokensSyncTests` and `DesignLiteralRatchetTests` ("rejects new hand-typed corner sizes, font sizes and color literals"). The cause is recorded in #4506: "Each new feature gets new screens ... built from scratch ... The founder then spends review rounds pulling the new design back to the baseline." Release notes are promises checked against the binary (`check-release-probes.sh`: "A note is a promise"). Help text goes through "CLAIMS-VERIFIED" Codex sweeps and `.claude/scripts/claim-sweep.sh` (#5287; commits 962b4e27, 13932ee9). Kill criteria for shipped behaviour (#5287).
- Problem visible: a redesign was reverted to intent: 193900d6 2026-10-03 "revert(settings): AI Polish goes back to its look before the redesign (#3385)". #2772 "close the visual and functional gaps against the approved prototype".
- Where it breaks: the User Rubric gate (Bible §0.7) appears in issue bodies only through Aug (3 in May, 1 in Jul, 8 in Aug) and in 2 commit messages. Thin: it may have moved into hidden files.

### P8 Documents drift from the code
- What they do: generated docs with a CI `--check` (settings map: "Generated ... Do not edit by hand ... CI runs the same comparison"); DESIGN.md is the source and Swift is generated from it; "Bible Rot" protocol: "for every file:line citation and code snippet ... verify it against current code" before each phase (§0.4, §26.2); `check-cited-symbols.py` ("PASSED (131 symbols)" in a Self-audit trailer); CI drift detector (action pins, script refs, YAML) moved from a weekly workflow into `fast-checks.sh` (CI-GOVERNANCE.md); early `scripts/brain-check.sh` (825459dd 2026-03-06: "verifies link integrity and generated file freshness" of the brain); release probes. Routine prompt reference copies say outright: "This file may drift from the live prompt."
- Drift found by me at HEAD: (1) `.github/CI-GOVERNANCE.md` (last changed 2026-10-18) says build-check succeeds when "all four lanes it needs succeed" and lists four; `pr-check.yml` `build-check` has `needs: [build-and-test, worker-tests, website-check, routine-pr-check, recipe-check]`. `routine-pr-check` arrived in 26e2d041 2026-11-04, so the doc is stale. (2) The same doc's "nine jobs" for `release.yml` is correct (9 top-level jobs). (3) The PR template still asks for "App rebuilt and relaunched (`/wispr-rebuild-and-relaunch`)" and "Smart UAT tests generated and passed", unchanged since 83acd7cf 2026-03-02, while `Tests/UITests/` (Smart UAT) was gitignored on 2026-03-03 (49526f5b) and validation moved to RuntimeUAT and receipts. Inferred stale; the skill may still exist locally. (4) DESIGN.md claims `DesignTokensSyncTests` and `DesignLiteralRatchetTests`; both exist (`Tests/EnviousWisprTests/Design/`). (5) The Bible §6.1 header says "Eleven phases" and the doc itself notes "That is 19 rows ... The 'eleven phases' header is historical".
- Hidden docs drift from the public tree: Bible v1.34: the evidence file "existed locally but was invisible to the repo, which is why Codex auto-triage reopened #364"; issue #592 "Phase E enforcement note cites untracked .claude/scripts/check-push-discipline.sh path"; many `codex-review` issues are plan-internal contradictions (#417, #419, #420, #421, #447, #448).
- Open: #4481 "Periphery baseline no longer matches the scan: 877 older findings beyond it".

### P9 Work is badly sized or handed out
- What they do: Tier and Lane fields; chunked PRs (PR-A/B/C/D, "chunk 1..3", "r2"); "one-release-per-session discipline + cognitive-mode-shift between planning and building" (Bible v1.28, citing `session-behavior §6`); `in-progress` label; parallel worktrees with merge-order rules (Bible §23.1.1-§23.4: "If resolution is ambiguous, do NOT proceed — message the other in-flight session"); dev-app lock for Claude, Codex and Antigravity sessions; Mac host slots (`scripts/mac-slots.py`, #4507).
- Problem visible: #3959 (2026-10-20): a test-host app "built in another worktree ... was launched outside the dev-app lock while a Claude session held it ... took the founder's dictation key and recorded silence. ... The likely launcher was a Codex session; Codex lock hooks were untrusted at the time". Early agent-team work failed downstream (Author says, June post: "Agent-written code would pass the early checks and then fail in subtle ways downstream"). That is backed only by the early CLAUDE.md rules ("Always delegate to an Agent first ... Never implement code yourself", 339f4895) and 1f1d2b58 "enforce project agent types over general-purpose in team spawning". The later state cannot be seen.
- Median PR size by month (lines added plus deleted, from the dump): Mar 71, Apr 109, May 210, Jul 327, Aug 280, Oct 268, Nov 234, Dec 193; median files changed rose from 2 to 6.

### P10 Cannot trust the output
- What they do: layered model review (council GPT plus Gemini, Codex grounded review to `PROCEED-AS-PLANNED`, "independent refuter", Codex whole-diff rounds, cloud `@codex review`); test-honesty work ("Trust sweep" epic #897; `TestInventoryFreezeTests`: "The #2141 audit found 978 tests counted as safety for the user that protect something else, and ZERO tests crossing a real boundary"); mutation battery whose controls "each exist because a hand-rolled run got one of them wrong and reported a perfect score" (`.gitignore` comment, #2156); the "break it on purpose" check ("Each review fix was broken on purpose and its test went red", PR #5289); a validation receipt bound to the tested index tree, which pre-push requires (09577549, #3729 PR-C); live UAT on the real dev app; self-audit trailers listing the greps the agent ran.
- Problem visible: Bible v1.29 "V2 shipped untested — six-bypass workflow failure": PR #544 "merged ... with the runtime toolkit ... never exercised end-to-end on a real running app even once"; "session ran in auto-mode + founder said 'I won't manually review anything' — that signal got interpreted as license to relax workflow gates". Fixes went into the plan template, council preamble, grounded-review template and push hook (#548). Also V1a evidence invisible to reviewers (v1.34).
- Template versus practice: the "Pre-Merge Checklist" heading appears in 0 of 100 sampled Apr PR bodies, 0 of 100 Aug, 16 of 100 late Nov-Dec; PR bodies follow agent-written "What / How / Validation / Known limits" instead (#5289).

### P11 Overwhelm over time
- What they do: the founder is kept to decisions and summaries. Bible §0.1: "Saurabh reads plain-English summaries in chat; he does not read 2000-line plan files." Daily report worker "purely a digest for the founder's morning read", whose explanations were moved out of the message because "The founder read the earlier shape ... as noise he could not decode" (`workers/daily-report/README.md`). Scheduled routines do triage (TIK daily 9:07 ET, TOK 12 h later; weekly cloud-model and Ollama routines with "run log" issues #4384, #4215). Periodic backlog cleanups (see P3). Process cuts by founder direction: "get rid of every automated timed runner; go extremely lean" (#3729); "Founder rule on 2026-04-30: no synthetic test longer than 5 min" (Bible v1.27); the epic closed when "the founder declared 'I'm done with hardening for now — time to make the tool better'" (v1.35).
- Cost seen: CI minutes "About 8,100 macOS minutes/week" before #3729; 70 Beads backup commits in 5 days.

### P12 Document sprawl
- What they do: keep sprawl out of the public tree. `docs/` is gitignored (5c11361f 2026-03-03 removed 137 files, 66,647 lines); plans are one file per issue with a dated, issue-numbered name; the Bible "Rule of this document: One plan file. One epic. ... If a phase grows past ~400 lines of bible section, extract to a standalone file" (§0.5, §26.3). The blog's DRY rule: "Every fact lives in exactly one place." The memory store was retired because "every lesson had two possible homes" (Author says, June post).
- Problem visible: 167 distinct plan files are cited in commit messages, 153 of them untracked; tracked `docs/audits/` holds raw model transcripts up to 1.7 MB (`2026-05-02-v2-synthetic-viability-codex.txt`) and stderr logs (`...senior-audit.stderr.log`, 592 KB); markdown files added per month (git `--diff-filter=A`): Feb 128, Mar 641, Apr 82, Aug 61, Oct 61, Nov 63 (this includes website help and blog content).
- Cost: force-add exceptions accumulate in `.gitignore` (126 commits; 189 `!` re-include lines), each explaining why a file must be tracked.

### Other: Hidden instructions versus public reproducibility
- The repo depends on files that are deliberately not public, and the team repeatedly paid for it. `.gitignore` @HEAD: "the one-off generator behind the #1199 cloud numbers was gitignored, got deleted, and cost a session rediscovering that those scores had been measured through the wrong prompt. Tooling that produces a number we later cite must survive in git." And: "a gitignored TEST is worse than a gitignored generator, because a green pipeline then means nothing at all." Rule `RULE: no-dotclaude-from-shipped-code` (5 citations). Cloud reviewers (Codex) cannot see `.claude/` or `docs/`, which produced false reopens (Bible v1.34).

No evidence found for: none (all P1-P12 have some evidence).

## Intent and status: the hypothesis
Found, in three generations, each partial.
1. Feb 2026, TRACKER.md (49fc0f9f): wishes came from a competitor comparison (`docs/comparison-handy-vs-enviouswispr.md`) and became 20 numbered plans (`001-cancel-hotkey.md` ... `020-...`), with a checklist of Plan `[ ]/[~]/[x]` and Code `[ ]/[~]/[x]` per feature. It lasted two weeks, was untracked on 2026-03-03 with all of `docs/`, and was replaced by Beads and then GitHub Issues. At untrack, 8 of 22 features were coded.
2. Apr-May 2026, the Hardening Bible (#319): the closest match to the hypothesis. High-level "laws" (§2 Heart and Limbs, anti-god-object, state ownership, dependency direction) and an external senior audit (§3, REF-01..06 with severity) were turned into phases with a "Code reality" snapshot (§4, grep-anchored measurements), a status table (§6.1), ship criteria checklists (§25.1-25.3), six qualitative questions (§25.4: "Is AppState demonstrably easier to reason about? ... Grep the file; paste the (empty) result"), concrete metrics with before/after blanks (§25.5), open founder decisions (§27) and a changelog (§30). It worked in that all 19 rows were resolved in 15 days (2026-04-18 to 05-02). But the status table needed three reconciliation passes, the checklists were never ticked (0 of 119), and the epic closed by founder declaration after a "flat overall grade" audit rerun. The format was not reused as a standing project document; the file stopped changing on 2026-05-05.
3. Jun-Dec 2026, per-issue intent plus mechanical checks: dated "Founder decisions" at Gate 1 in each issue, a plan file (gitignored) with grounded review, a "Tracker" checklist in epic bodies (#3729), closing comments that separate validated from not validated, `release-action` issues with kill criteria, and for durable intent, executable checks (DESIGN.md plus sync and ratchet tests; settings map `--check`; release-note probes; architecture ceilings and freeze tests; `TestInventoryFreezeTests` "every test declares which of four things it protects").
What is missing: no single place lists the owner's standing wishes with where the product does and does not meet them; status is spread over 76 open issues, epics and local plans. Inferred: the author moved from documents to checks wherever intent could be expressed mechanically (tokens, ownership, claims in release notes), and kept prose intent per issue.

## Instruction files in detail
| File | Date | Lines (bytes) | Event |
|---|---|---|---|
| CLAUDE.md | 2026-02-16 309a0666 | 48 (1,931) | "Survey Magic" initial |
| CLAUDE.md | 2026-02-17 04a2c62a | 110 (4,230) | M0-M3 completion status |
| CLAUDE.md | 2026-02-18 935dcad2 | 37 (1,881) | moved content to `.claude` agents and skills |
| CLAUDE.md | 2026-02-20 1530237a | 74 | "expand rules for team-first orchestration" |
| CLAUDE.md | 2026-02-20 f80fe875 | 84 (6,175) | "2-pass brain cycle" |
| CLAUDE.md | 2026-02-22 3dca5f2a | 56 (5,520) | trimmed |
| CLAUDE.md | 2026-03-02 339f4895 | 66 (7,209) | last tracked version |
| CLAUDE.md | 2026-03-03 54152521 | untracked | "local development artifacts — not part of the app" |
| AGENTS.md | 2026-03-03 c9c71814 / 2026-03-16 0dc30eff | 150 / deleted | Beads boilerplate; "superseded by CLAUDE.md" |
| `.claude/` | 2026-03-03 | 83 files, 409 KB | untracked; knowledge files untracked 5af0d398 2026-03-06 ("Brain files live locally on this machine only") |

- Structure of the last tracked CLAUDE.md (339f4895): Quick Start commands, Environment, 9 numbered Rules (rule 2 "Always delegate to an Agent first. You are a coordinator, not a laborer.", rule 8 "Never implement code yourself — if no teammate can handle it, spawn one", rule 9 "Smart UAT before done"), a table of 11 agents with their skills, and a Knowledge table pointing to 11 files.
- Hooks in the tracked `.claude/settings.json` (54152521^): swift-format on edit; touching `.needs-uat` on any Swift edit; deny edits to lock and secret files; deny `tccutil reset` without bundle id; a `TodoWrite` hook that blocks marking todos complete while `.needs-uat` exists ("Cannot mark tasks complete — project files modified since last passing UAT run"). This is an early done-gate.
- Later structure, inferred from citations: CLAUDE.md, at least 12 path-scoped rule files with named `RULE:` / `FACT:` / `PROC:` entries and global `GR-` rules, 31 or more knowledge files, `.claude/scripts/` helpers, `.codex/grounded-review-template.md`, and `docs/feature-requests/TEMPLATE.md`. Author says (June): about two dozen hooks in four groups (safety, process, anti-debt, housekeeping) and five read-only agents.
- What moved out of instructions into code: rules now live as tests and scripts that cite their owning rule (test-hardening template; `TestInventoryFreezeTests` "Owner: `.claude/rules/testing-philosophy.md`"); CI checks consolidated into `fast-checks.sh` "so the list of checks cannot drift between them"; build-time and push-time gates in the tracked pre-push hook (blocks, not advice).

## What the human reads and what is trusted
- Reads: Gate 1 questions and decisions, the Gate 2 plan approval (as a summary; Bible §0.1 says he does not read plan files), plain-English issue summaries, the daily Discord report, `release-action` post-release reviews (#5287 "The founder reads, for production only ..."), founder-hold items. He also does hands-on checks: "Lane B ... founder-required Bluetooth scenario" (Bible v1.28); the accessibility pass "plus the founder's VoiceOver and keyboard pass" (#4545); design review rounds (#4506: "20-30 round revision cycles").
- Trusted without reading: code diffs (no human review; Codex is the reviewer), test suites gated by receipts, routine triage output (but routines may not reopen issues without stated reasons). Issues are written in the third person about "the founder" from the founder's account (Inferred: agent-authored).
- Distrust is encoded: "Gate 2 approved" requires the grounded review to finish; "Not validated live" is spelled out; the auto-mode incident led to the rule that "I won't manually review anything" does not relax gates (Bible v1.29).

## How practices changed over time
- 2026-02-16..18: CLAUDE.md plus `.claude` agents and skills; TRACKER.md and 20 feature plans (49fc0f9f).
- 2026-02-20: team-first orchestration rules; agents get "team participation" (1530237a, 06bf55cf ...).
- 2026-03-02: GitHub PR checks, PR template, CODEOWNERS (83acd7cf); CodeQL added and removed the same day (339f4895, 900a39b2).
- 2026-03-03: `.claude/`, CLAUDE.md, `docs/` untracked (54152521, 5c11361f); Beads adopted (c9c71814); 70 Beads backup commits follow by 03-07.
- 2026-03-06: brain-check and brain-refresh scripts with golden prompts (825459dd); knowledge untracked (5af0d398).
- 2026-03-16: `scripts/`, `.beads/` gitignored; AGENTS.md deleted (0dc30eff).
- 2026-04-05: Beads migrated to GitHub Issues (#134; 36 `legacy-bead` issues).
- 2026-04-15: Sentry-to-Claude Code routine triage (1d8cb4c0, #287).
- 2026-04-17: category umbrella epics #314-#321 created.
- 2026-04-18..05-05: Hardening Bible; council plus Codex grounded review becomes standard; Phase E architecture tests (2026-04-30).
- 2026-04-29: `.needs-uat` per-task hook deleted, replaced by the run-directory model (#498, bc445a1d).
- 2026-05-02: routine split into TIK (Sentry) and TOK (Codex PR feedback) (450a3a7f, #590).
- 2026-06-17: empty umbrella epics closed; labels take over.
- 2026-06-19: June blog post (memory retired, main thread writes code, read-only agents).
- 2026-06-23: `Self-audit-grep/owner` trailers begin (31b07942); Co-Authored-By trailers stop in July.
- 2026-07-15: TIK routine rewritten after false reopens (#1431).
- 2026-08..10: test-hardening issues and overnight mutation battery (template 95b6d0a0 2026-09-07; recipe CI 2026-09-13).
- 2026-10-07: tracked pre-push hook and `fast-checks.sh` (#3524).
- 2026-10-13..14: post-merge and nightly CI removed (#3734); validation receipt required by pre-push (09577549).
- 2026-10-16/17: first mass backlog cleanup (119 not-planned); recipe gate narrowed to core paths 2026-10-18.
- 2026-10-31: run-directory validation scripts retired (f3c2b0b0, #4289).
- 2026-11-11: DESIGN.md design book with token generator and ratchet (#4506).
- 2026-11-09, 11-28: further backlog cleanups.
- 2026-12-04: PR template "Known limits" (ed2f38ed).

## Tried and abandoned
- TRACKER.md checklist plus numbered feature plans: 2026-02-18 to 2026-03-03; replaced by Beads, then GitHub Issues. Stated reason: "Local development artifacts — not part of the shipped app" (5c11361f).
- Beads (`bd`): 2026-03-03 to 2026-04-05; replaced by GitHub Issues (#134 "Migration complete. 37 issues migrated, 49 beads memories triaged"). Author says: it "ran its own database server", "kept its own store of notes that competed with my knowledge base", and its dependency graphs "solve a coordination problem that teams have". Repo backing: 70 automatic `bd: backup` commits in 5 days; runtime-file churn (f88979c8).
- Agents as implementers ("Always delegate ... Never implement code yourself", CLAUDE.md 339f4895; 12 agent files): 2026-02 to some time before 2026-06-19; replaced by the main thread writing code and read-only agents (Author says). The repo cannot show the switch (`.claude/` hidden). Later Codex also implements (185 `codex/` branches) and is the reviewer.
- Tracked agent brain: 2026-02-17 to 2026-03-03; now local-only.
- `.needs-uat` marker plus TodoWrite completion hook: 2026-02 to 2026-04-29 (#498 "delete .needs-uat per-task hook"); replaced by the run-directory model, itself retired 2026-10-31 (#4289) and replaced by the validation receipt checked by pre-push (#3729).
- Category umbrella epics (#314-#321): 2026-04-17 to 2026-06-17, closed as "empty category umbrella, no linked sub-issues ... Bugs are tracked individually via the 'bug' label" (#317 comment).
- The epic "Bible" as a living single source: one epic only (2026-04-18 to 05-05). Inferred reason: cost of keeping status and citations current (three reconciliation passes); later epics keep a short tracker in the issue body.
- Built-in Claude memory (88 memories by March per the first post; Bible v1.19 still cites "Standing lessons captured in memory. `feedback_codex_cli_hygiene.md`"): retired by June (Author says) in favour of versioned knowledge files and issues.
- PR-time `arch-lint` CI job (Phase E): removed in PR #508 because "the gate was at the wrong altitude"; enforcement moved to `swift test` ceilings and a local pre-push hook (Bible v1.22, v1.34 item 5).
- Weekly `ci-drift-check.yml`, nightly battery, post-merge tests: removed 2026-10-13 (#3734) after "Since 2026-09-16, post-merge and nightly found no confirmed real defect" (#3729).
- Cloud polish quality gate: retired 2026-09-13 (6fe28230, #2917).
- Committing audit transcripts to `docs/audits/`: Apr-Jul only; later audits are "gitignored, main checkout" (#3729).
- Co-Authored-By trailers: dropped from July (Inferred reason; none stated), while Self-audit trailers continue.
- Brain integrity scripts (`brain-check.sh`, link and freshness check): tracked 2026-03-06, untracked with `scripts/` 2026-03-16; later status unknown.

## Claims versus evidence
- Author says: "I build EnviousWispr ... entirely by myself with Claude Code." Backed: one account; 82% of non-bot commits carry Claude or self-audit trailers. Not quite: Codex writes a share of PRs (185 `codex/` branches) and reviews all of them.
- Author says: tiered brain, CLAUDE.md "under 100 lines". Backed for Feb-Mar (35-110 lines tracked); unverifiable afterwards.
- Author says: "2 scoped rule files to 11 ... 13 knowledge documents to 60". March numbers backed by the tracked tree; June numbers consistent with at least 12 rule and 31 knowledge files cited (lower bound only).
- Author says: "around two dozen" hooks. Repo shows 6 hooks in the tracked settings.json and 4 hookify rules (March) and names a few later (`check-issue-prior-context.sh`, `gate-gh-issue-view.sh`, push-discipline). Count not verifiable.
- Author says: "Every piece of work I do is a GitHub issue ... The plan lives in the issue". Partly: the work item and decisions live in the issue, but plan files are local (`gitignored, main checkout`, #5281, #3729).
- Author says: "The main thread writes all the code now ... Agents ... never write it." Contradicted in part for later months: Codex-branch PRs rise to 47 (Oct) and 58 (Nov); "Overnight planning pass ... Researched by a Haiku planner" (#3213 comment).
- Author says: a "council of two" plus grounded review before plan approval. Backed: "council" in 226 commit messages; "PROCEED-AS-PLANNED" in 96; council JSON and grounded-review transcripts in `docs/audits/`.
- Author says: "Ship the real thing ... full release build". Repo shows a nuance: "GitHub runs the fixed Release-configuration critical bundle. The full Debug suite remains local" (PR template).

## Costs, limits, and what does not transfer
- Suits: a single owner with high attention for decisions but none for diffs, a consumer app with production telemetry (Sentry, PostHog) that can stand in for some testing, a large budget for model reviews (10 Codex rounds on one PR; 1-7 grounded-review rounds per plan), several Macs for local CI, and willingness to write heavy tooling (pre-push hook 1,624 lines; `check-cache-paths.py` 65 KB) to make gates mechanical.
- Costs seen: churn in process artefacts (PR template 13 versions; `.gitignore` 126 commits; CI governance rewrites); reconciliation passes on status documents; review rounds that do not converge (the RULE "enumerate-the-class-when-review-rounds-repeat" exists because of that); orchestration incidents across parallel agent tools (#3959).
- Does not transfer: to teams that need the instructions shared (the brain is on one machine; cloud reviewers and contributors cannot see it); to projects where the plan must be reviewable by others (plans are gitignored); to low-budget setups (multi-provider councils, Azure spend governed by `GR-NO-CLOUD-SPEND`).
- Limit for this study: the most important management artefacts (CLAUDE.md, rules, hooks, plans, session log) are invisible. Everything about them here comes from citations, two blog posts, and the March snapshot.

## Notable excerpts
- Bible §0.1 (`docs/feature-requests/issue-319-2026-04-18-q2-hardening-epic.md` @HEAD): "This document is written for Claude Code. Saurabh reads plain-English summaries in chat; he does not read 2000-line plan files. There is no human engineer on this project; Claude Code is the engineer."
- Bible §26.1: "Council review (2026-04-18) flagged 'bible rot' as a top-10 risk ... Never delete — mark obsolete content clearly ... Bible history is part of its value."
- CLAUDE.md @339f4895: "2. **Always delegate to an Agent first.** You are a coordinator, not a laborer."
- `.gitignore` @HEAD (#1951): "Tracked deliberately — a gitignored validator can only be run by someone who remembers it exists, which is how the false green happens."
- `scripts/ci/fast-checks.sh` @HEAD: "32 of the 60 failed cloud attempts audited for 2026-09-23..10-07 were checks that already existed in CI and never ran on the Mac first".
- `workers/sentry-triage/routine-prompt-tik-sentry.md` @HEAD: "the prior ~700-line version accreted a proactive 90-day closed-issue sweep ... The fix is not more machinery on top".
- #4341 comment: "Closed in the 2026-11-09 backlog cleanup (founder request). Folded into #3853, which now tracks what is left. This close fixed nothing and dropped nothing."
- PR template @HEAD: "Known limits ... One line each: what it is, why it is not fixed here, and the later PR or plan step that owns it, if any."
- `DESIGN.md` @HEAD: "If nothing fits, stop and ask. Do not invent a new part, color or size."
- Blog (June): "when two systems overlap, you do not get redundancy, you get drift. Pick the one you can inspect, and delete the other."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Tiered agent instructions (CLAUDE.md, path-scoped rules, knowledge), local-only | P4, P12 | 2026-02-17; local-only 2026-03-03 | In use (hidden) | 54152521; blog posts |
| Named, citable rule IDs (`file.md RULE: slug`, `GR-...`) | P4, P6, P8 | by 2026-06 | In use | commit trailers, e.g. 308854fa; test-hardening template |
| Self-audit commit trailers (greps run, owner named) | P10, P5 | 2026-06-23 | In use | 31b07942; 4,913 trailer lines |
| GitHub Issues as sole tracker (Tier/Lane/Modules fields) | P1, P9 | 2026-04-05 | In use | #134 |
| Dated numbered "Founder decisions" at Gate 1 / Gate 2 in issues | P6, P7 | ~2026-05 | In use | #5281, #4506 |
| Plan file per issue + council + Codex grounded review to PROCEED-AS-PLANNED | P10, P7 | 2026-04 | In use | #5281 comments; docs/audits |
| Epic "Bible" (single source, status table, ship criteria, changelog) | P1, P7, P8 | 2026-04-18 | Abandoned after one epic | issue-319 Bible |
| Epic tracker checklist in issue body | P1 | by 2026-10 | In use | #3729 |
| Closing comment: Validated / Not validated live / Reopen if | P1, P2, P10 | by 2026-12 | In use | #5281 |
| `release-action` issues with kill criteria | P3, P7 | by 2026-06 (#1144, 2026-06-21) | In use | #5287 |
| PR "Known limits" section | P3 | 2026-12-04 | New, partly used | ed2f38ed; 38/100 sample |
| Audited backlog cleanups with fold-into comments | P3, P11 | 2026-10-16 | In use | #3618, #4341, #5058 |
| Codex review findings filed as issues (TOK routine) | P3, P10 | 2026-04-17 | Declining (3 in Nov) | `codex-review` label |
| Scheduled triage routines (TIK/TOK, model routines) | P11, P2 | 2026-04-15 | In use | workers/sentry-triage |
| Founder morning digest | P11 | 2026-07 (#1433) | In use | workers/daily-report/README.md |
| Tracked pre-push hook running the shared fast-check list | P10, P8 | 2026-10-07 | In use | scripts/githooks/pre-push |
| Validation receipt bound to tested tree | P10 | 2026-10-14 | In use | 09577549 |
| `.needs-uat` marker + completion-blocking hook | P1, P10 | 2026-02 | Abandoned 2026-04-29 | 54152521^:.claude/settings.json; #498 |
| Run-directory validation (`validate-pr.sh`) | P10 | 2026-04-29 | Abandoned 2026-10-31 | bc445a1d; f3c2b0b0 |
| Architecture ceilings and freeze tests, dependency direction | P5, P2 | 2026-04-30 | In use (48 files) | 74af4106 |
| Test-hardening issues with executable mutation recipes, overnight battery | P2, P10 | 2026-08 | Narrowed 2026-10-18 | template; 2b446169 |
| Recipe commit trailer gate | P2, P10 | 2026-09-13 | Narrowed to core paths | f117c127; 2b446169 |
| Design book with generated tokens, sync and ratchet tests | P7, P8 | 2026-11-11 | In use | DESIGN.md; #4506 |
| Generated settings map with CI `--check` | P8, P5 | 2026-10-07 | In use | reference/settings-map.md |
| Release-note probes checked in the Release binary | P7, P8 | 2026-10 | In use | check-release-probes.sh |
| Claim sweeps and cited-symbol checks for docs and help | P8 | 2026-09 | In use (hidden scripts) | 962b4e27; Self-audit trailers |
| `.gitignore` with stated reasons for each tracked exception | P8, P6 | 2026-07 | In use | .gitignore @HEAD |
| TRACKER.md Plan/Code checklist | P1, P7 | 2026-02-18 | Abandoned 2026-03-03 | 49fc0f9f; 5c11361f |
| Beads tracker | P1, P3, P9 | 2026-03-03 | Abandoned 2026-04-05 | c9c71814; #134 |
| Agents as implementers / team orchestration | P9 | 2026-02-20 | Abandoned by 2026-06 (Author says) | 339f4895 CLAUDE.md; June post |
| Category umbrella epics | P1 | 2026-04-17 | Abandoned 2026-06-17 | #317 |
| Brain integrity check (links, generated-file freshness) | P8, P4 | 2026-03-06 | Unknown (untracked 03-16) | 825459dd |
| Dev-app lock and peer-occupancy rule for parallel sessions | P9 | 2026-10 (#3400) | In use | scripts/lib/dev-app-lock.py; #3959 |

## Open questions and thin evidence
- The instruction set after 2026-03-06 is not visible; its size, structure and growth (P4) rest on the author's posts and on citations, which give lower bounds only.
- Whether "Smart UAT" and `/wispr-rebuild-and-relaunch` still exist locally (so whether the PR template lines are stale) cannot be checked.
- Which agent wrote what after July cannot be separated: Co-Authored-By trailers stopped; "EnviousCoder" is a git identity on the founder's account. Self-audit trailers may be produced by Claude or Codex.
- The "five read-only agents" and "main thread writes the code" claims are not verifiable; Codex-branch PRs contradict "agents never write" for Codex.
- PR template use was measured on search-ordered samples of 100 per period, not random samples.
- Whether the User Rubric (Gate 0.5) survived after Aug is unclear: its traces in issues stop, but it may continue inside hidden plans.
- Issue counts by label come from the GraphQL dump at 2026-12-09; label-search counts taken earlier through REST (e.g. P3-low 1,243) differ slightly from the dump (1,239) because of timing.
