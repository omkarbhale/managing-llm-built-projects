# kenn-io/msgvault
A local-first Go archive (daemon, CLI, TUI, Svelte web UI, HTTP API, MCP server) for email, chat, meetings, calendars and contacts, built since January 2026 by a small core of maintainers and contributors who drive many different coding agents, with an agent reviewer (roborev) commenting on nearly every pull request.

## Studied
- URL: https://github.com/kenn-io/msgvault (formerly wesm/msgvault)
- HEAD studied: `2f0a9679` 2026-12-09 "feat(mcp): include sender authentication in message records (#1758)"
- Clone: full clone (repository API size 67,184 KB) at /tmp/claude-1000/s/562493055157/scratchpad/repos/kenn-io-msgvault
- Date of study: 2026-12-09
- Sources:
  - git history: all 1,709 commits. There are no merge commits (`git rev-list --merges --count HEAD` = 0). Every PR is squash-merged, so each commit carries its PR body.
  - GitHub metadata: all 2,572 issue and PR records listed (600 issues, 1,972 PRs) with `gh api --paginate .../issues?state=all`. All 1,972 PR bodies were pulled and scanned with jq for conventions ("Model used:", "Supersedes", "Test plan", "benefit").
  - Review sample: every 25th merged PR by number (62 PRs, #55 to #2564). For each I read the review list, the comment authors and `merged_by`.
  - Read in full or in large part: issues #534, #1002, #1369 (with comments), #1555, #397 (with timeline), #2553, #1215, #1552, #1449 and #2612; PRs #1616, #1305/#1316 (comments), #228 (comments), #1991 (comments), #1016 and #1535 (reviews and roborev comments).
  - Repository rulesets, read through the API (GET).
  - Sibling repositories, repo metadata only: kenn-io/roborev, kenn-io/constitution, kenn-io/kata.

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 6,930 tracked files. Go is 1,579,987 lines, of which 844,137 are in `_test.go`. TypeScript 113,242 lines and Svelte 32,666 lines. 280 Markdown files: 122 docs plus 158 changelog fragments. | `git ls-files \| wc -l`; `git ls-files -z -- '*.go' \| xargs -0 cat \| wc -l` (and the same for `*_test.go`, `*.ts`, `*.svelte`) |
| Long-lived | First commit 2026-01-28 (`e9965d86` "Initial commit"), latest 2026-12-09: about 10.5 months, with activity in every month. Commits per month: Jan 110, Feb 136, Mar 21, Apr 37, May 43, Jun 46, Jul 75, Aug 110, Sep 204, Oct 283, Nov 485, Dec (9 days) 159. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commit count | 1,709 commits; 1,565 merged PRs, 293 closed unmerged, 114 open | `git rev-list --count HEAD`; pulls API |
| Authors | 75 author identities. wesm 474 (27.7%), rodboev 449 (26.3%), salmonumbrella ("Rusty Shackleford") 287 (16.8%), mariusvniekerk 116 (6.8%), cpcloud 61 (3.6%). The top 3 have 70.8% and the top 5 have 81.2%. Bots: renovate 42, dependabot 36, kenn-hound[bot] 8. | `git shortlog -sne HEAD` |
| Mostly model-written | 710 of 1,709 commits (41.5%) carry a model `Co-authored-by` (Claude, Codex, Antigravity, GPT, Gemini, Cursor), a "Generated with" footer or a "Model used:" line. That is 69 of the last 100 commits and 252 of the 389 since the disclosure rule of 2026-11-10. Trailer counts: Claude Opus 5.5 345 (+9), Claude Opus 4.5 148+35, Codex 125, Antigravity 98, Claude Opus 4.6 37+21, GPT-6.1 Terra 23, GPT-6 18, Claude Fable 5.2 16, and others. 283 commits carry "🤖 Generated with Claude Code". Monthly share: Jan 98/110 and Feb 114/136, then 12–48 per month May–Oct, then Nov 243/485 and Dec 93/159. The mid-year dip lines up with squash-merge PR bodies that left trailers out (rodboev has 44 of 449 commits tagged; his PR prose reads model-like but is not marked). Absence of trailers does not prove human authorship here. | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk over `%B` (commands in the body text) |
| Tiny team | Partial. Three humans write about 71% of commits, and three merge almost everything (sample of 62 merged PRs: wesm 29, mariusvniekerk 17, cpcloud 15, rodboev 1). There is also a long tail of more than 60 outside contributors, many of them running their own agents. | `git shortlog`; `merged_by` from the pulls API on the sample |

Verdict: large (yes, strongly), long-lived (yes, about 10.5 months), mostly model-written (partly: 41.5% marked overall, about 65–70% since November, and the real share is understated by unmarked squash bodies), tiny team (partly: a core of 3–5 maintainers and a long tail of contributor-agents). Useful mainly as a multi-agent, multi-contributor project with machine review at every PR.

## What the project is
- Purpose: "a local-first, open-source archive for email, chat, meetings, calendars, and contacts" (README.md@2f0a9679 lines 21–26). It is alpha software: "APIs, storage format, and CLI flags may change" (README.md lines 27–28).
- Architecture, per AGENTS.md@2f0a9679 lines 9–13, with three boundaries:
  1. One daemon owns archive access (`cmd/msgvault`, `internal/api`, `internal/scheduler`). It serves the Svelte web UI and `/api/v1/`, and the CLI, TUI, MCP and remote clients go through it.
  2. Authoritative storage (SQLite by default or PostgreSQL, plus a content-addressed attachment store) is kept separate from rebuildable indexes (DuckDB/Parquet, FTS5, vector).
  3. Observed evidence (importers) is kept separate from curated people, identity bindings and consented external calls.
- Layout at HEAD: `internal/` 3,849 files, `web/` 1,747, `cmd/` 852, `docs/` 308, `pkg/` 65, `scripts/` 39 (`git ls-files | awk -F/ '{print $1}' | sort | uniq -c`).
- Many sources: Gmail, IMAP, Microsoft 365, Teams, Slack, Beeper, Telegram, Signal, iMessage, Matrix, Discord and others (docs/usage/*.md).
- Shared organisation libraries are pinned from sibling kenn-io repos: `go.kenn.io/kit` (lint plugin, telemetry, packstore) and `@kenn-io/kit-ui` (.custom-gcl.yml; PRODUCT.md).

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent guide (authoritative) | AGENTS.md | Repo-wide rules for all agents: architecture boundaries, where-to-read table, build/test, code/SQL/schema rules, privacy, roborev guardrail, git/PR rules | 55 lines, 10,720 B | 874f8410 2026-05-26 (wesm) | cd143809 2026-12-03 (mariusvniekerk, "Model used: Gemini 4 Neon") | maintainers via agents; 31 commits | Yes |
| Claude shim | CLAUDE.md | `# Claude Code` / `@AGENTS.md` | 3 lines, 26 B | af9c7a1c 2026-01-28 (231 lines) | 377d8dd7 2026-09-08 | wesm | Yes (stub since Sep 8) |
| Shared agent constitution | CONSTITUTION.md | Versioned general principles pinned from kenn-io/constitution ("Clanker Constitution") | 82 lines, 5,420 B | 281d1ce7 2026-08-29 (Shantanu Singh) | be4183ef 2026-12-06 (cpcloud) | copied from an external repo | Yes (3 versions) |
| Product design context | PRODUCT.md | Users, purpose, brand, anti-references and design principles for the web UI | 35 lines | 9cc39bde 2026-08-26 (mariusvniekerk) | same | one commit; referenced nowhere (`git grep PRODUCT.md` returns nothing) | No (never updated) |
| Stray review-fix plan | REVIEW-FIX-PLAN.md | "Remaining Fix Plan" for PR #228: Opus-authored, to be executed by Sonnet, with a findings table and a "NOT being fixed (by design)" table | 353 lines | 8c188caa 2026-04-02 (contributor's squash) | same | model (header: "Created: 2026-04-01 by Opus, for Sonnet to execute") | No; leftover in the root |
| Agent reviewer config | .roborev.toml | `review_guidelines` for roborev: what not to flag, and which trust boundaries to flag | 84 lines | af9c7a1c 2026-01-28 (4 lines) | d73cc761 2026-11-25 | maintainers; 16 commits | Yes, grows |
| Agent review bot | roborev-ci[bot] PR comments | "Combined Review" with a verdict and findings by severity, from several reviewer agents (for example "Reviewers: codex, codex (security) / Synthesis: codex") | 60 of 62 sampled merged PRs; 461 bot comments in the sample; up to 53 on one PR (#1323) | in place by PR #139 (2026-02-16) | ongoing | bot (external GitHub App; not in `.github/workflows`) | Yes |
| Kata config | .kata.toml | `[project] name = "msgvault"` for kenn-io/kata ("local-first issue tracking for AI-assisted software work") | 4 lines | 1bf706cd 2026-06-28 (contributor squash, Teams PR) | same | contributor | Inferred: unused for the repo's own tracking; issues live on GitHub |
| Hooks | prek.toml | pre-commit `make fmt`; pre-push `make lint-ci`, `make huma-check` | 32 lines | 93134d6b 2026-03-28 (replaced .githooks) | cd54f930 2026-10-22 | maintainers | Yes |
| Linters | .golangci.yml, .custom-gcl.yml | golangci with Kit's `kennlint` plugin (sleeptest, deadline checks), testifylint, noctx, wrapcheck, forbidigo, usetesting | 290 + 5 lines | early 2026 | 1b5f8806 2026-12-04 | maintainers | Yes; prose rules turned into lint |
| CI | .github/workflows/*.yml (13 files, 1,794 lines; ci.yml 1,365) | Full suite on PR and main; smaller suite in the merge queue; codex-isolation test; sibling-pins; docs build | — | 2026-02 | 2026-12 | maintainers | Yes |
| Rulesets | GitHub rulesets (API) | Squash only; `required_approving_review_count: 0`; merge queue with the single required check "CI gate"; "Sibling pins on main"; a merger allowlist (oss-default-branch-mergers) | — | 2026-02 to 2026-11 | 2026-11-27 | org and maintainers | Yes |
| CODEOWNERS | .github/CODEOWNERS | @wesm owns workflows, go.mod/go.sum, renovate.json, SECURITY.md | 20 lines | 2026-02 | — | wesm | Yes, but required reviews = 0 (see P10) |
| Docs contributor guide | docs/README.md | Page ownership table, writing rules, changelog fragments, "living architecture vs historical records" | 169 lines | 2026-06-21 | 2026-12 | maintainers | Yes |
| Developer guide | docs/development.md | Build/test/CI/merge queue, timing waits, schema/API version rules, SQL guidelines (moved out of AGENTS.md) | 827 lines (310 on 2026-09-23) | 6e39c047 2026-06-21 | 546253cd 2026-12-06 | maintainers; 50 commits | Yes, grows fast |
| Architecture docs | docs/architecture/{overview,storage,postgresql,search-ranking,backup-format}.md | Current system: responsibilities, invariants, "Not implemented" lists | 5 files | 2026-06 | 2026-11 | maintainers | Yes |
| Engineering records | docs/internal/ (27 files, about 16,100 lines) | Design docs, superpowers-style plans/specs, PG tracker, audits. The README says they "are not current operating instructions" | e.g. web-ui-overhaul-pr4-plan.md 2,701 lines | 2026-04 onward | 2026-12-08 | mostly written once (most files have 1–2 commits) | Archive; index maintained |
| Changelog and fragments | docs/changelog.md + docs/changelog.d/*.md | Release notes; per-PR fragments since 2026-11-23 | 2,282 lines; 158 fragments | 2026 | 2026-12-08 | PR authors' agents; maintainers in catch-up sweeps | Yes |
| Docs checks | scripts/check-docs.sh, docs/scripts/check_*.py, ci "check documented commands against latest release" | Built-site checks, media placement, Markdown companions, release-command check | 103 + scripts | 2026-06 | 2026-11 | maintainers | Yes |
| Roadmap issues | GitHub issues titled "Roadmap: …" (24 found) | Intent, outcomes, delivery sequence, design constraints, "what works today" gap analysis, status, linked-PRs block | — | #534 2026-07-30 onward | 2026-12-07 | mainly salmonumbrella (model-assisted), also rodboev, wesm, contributors | Yes |
| Follow-up issues | e.g. #1555 "Large-room policy: follow-ups from review", #397 "Planned (deferred) work" | Deferred review findings and design-vs-shipped gaps | — | 2026-06 onward | — | maintainers and contributors | Yes |
| Labels | 15 labels | Barely used: 1,853 of 1,972 PRs and 590 of 600 issues carry no label. `autopr` (31 PRs, rodboev), `parked` (1), `takeover` (0 items) | — | — | — | — | Effectively unused |
| Issue/PR templates | none | — | — | never existed (`git log --all` shows no `.github/ISSUE_TEMPLATE` or PR template) | — | — | — |

## How work flows
- **Intent.**
  - Larger work starts as a GitHub "Roadmap:" issue. The issue gives Outcomes, a Delivery sequence of numbered PRs, Design constraints, Adjacent items, and, in the newer ones, "What works today, and why it is not enough" (#1449, #2553, #2612), which #2553 reads against a named `main` sha (`4169316`); #534, #1002 and #1369 have no such section.
  - Smaller work starts as an issue in a fixed shape: "The situation / What works today, and why it is not enough / Ask", with file and line citations (#2612, salmonumbrella, 2026-12-09).
  - Many issues are filed in bursts: 27 issues on 2026-12-09 alone, nearly all by salmonumbrella (items.tsv from the issues API).
- **Sizing.**
  - Work is split into numbered stacked PR series: titles like `[MCP Events N/13]`, `[Open loops N/10]`, `[Timeline N/10]`, `[Who knows N/5]`, `[Large-room policy N/6]`.
  - 94 PRs carry such prefixes: 13 merged, 64 closed unmerged, 17 open. 81 of the 94 are by salmonumbrella (2 merged), and 13 by wesm (11 merged) (`awk` over prs.tsv).
  - AGENTS.md now caps fork PRs at "at most one unreviewed PR per stack and 10 open PRs total" (AGENTS.md@2f0a9679 line 55).
- **Doing.**
  - Each contributor drives their own agents. PR bodies end with `Model used:` (200 commit bodies, 264 PR bodies). The models named include Opus 5.5, Gemini 4 Neon, GPT-6.1 Terra, GPT-6 Codex and Fable 5.2, sometimes split by role ("GPT-6.1 Terra (implementation); Opus 5.5 (PR description)": 6 PRs; "Gemini 4 Neon (writing), Opus 5.5 (fact checks)": 21 PRs).
  - Commit bodies sometimes record agent-on-agent validation: "Validation: approved by spec review subagent; scanned the spec for TODO/TBD/FIXME placeholders" (6e39c047 2026-06-21).
- **Review.**
  - roborev-ci[bot] posts a "Combined Review" on each push, with a verdict and findings by severity: 60 of 62 sampled merged PRs, up to 52 rounds on #1535 and 53 on #1323.
  - Authors' agents reply to findings in PR comments: "Written by an AI agent (Claude) on behalf of @jasonkuhrt. Roborev's review of `fe0fc6c`, addressed in `84f9d6e3`" (#1991 comments, 2026-11-08).
  - Human GitHub approvals are rare: 1 APPROVED review in the 62-PR sample (#349). Only 20 of the 62 had a comment from a human other than the author.
- **Merge.**
  - Squash only, through a merge queue whose single required check is "CI gate". Required approving reviews are 0 (ruleset "Default branch pull request policy"; ruleset "Merge queue").
  - Only maintainers can update main (ruleset "oss-default-branch-mergers"). In the sample, 61 of 62 merges were by wesm, mariusvniekerk or cpcloud.
- **Follow-up.**
  - Deferred findings go into a follow-up issue (#1555) or a roadmap's "Adjacent" or "Deferred" rows.
  - Release notes go into `docs/changelog.d/` fragments. Maintainers run periodic docs catch-up PRs before releases (a4257083, 51acef11, 3191ad17, f628b12e).
  - Maintainers take over or rebuild contributor PRs: 32 PR bodies say "Supersedes #…" or "Supersedes https…", 18 of them by rodboev and 10 by wesm.

### Unit of work 1: Open loops (intent → contributor stack → maintainer rebuild → merge → follow-ups)
1. **Intent.** Roadmap #534 (People, salmonumbrella, 2026-07-30), step 22: "Track open loops per conversation … (in progress)". On 2026-10-18 salmonumbrella opens Roadmap #1369 "Open loops" with Outcomes and a Delivery sequence ("The ten core PRs below are implemented and open for review; they are not yet merged").
2. **Agent work.** A 10-PR stack, #1305 and #1308–#1316 (all opened 2026-10-17). salmonumbrella comments on #1369: "Could you please review the direction when you have a chance? Sorry for the stacked PRs."
3. **Rework.** rodboev folds slices into #1305 ("Folded into …/pull/1305 … Reopen it if that one doesn't land", #1316 comment, 2026-10-20). On 2026-10-22 he records on #1369 what changed from the plan: "derives results when a list is requested; freshness, background derivation, and MCP remain separate work, and mute controls are deferred".
4. **Maintainer rebuild.** wesm, 2026-10-31 on #1369: "The core open-loops series is now a seven-part stack … #1305, #1311, #1312, #1315, and #1357 are closed in favor of it. Source freshness, background derivation, mute, and Kata linking are not in the stack; any of them can return as a follow-up built on it." PR #1616's body: "This PR starts a six-part stack that rebuilds the open-loops series from #1305 and #1315 as reviewable layers … Review risk concentrates in the walker in `internal/loops/detect.go`."
5. **Review.** roborev-ci on the stack, e.g. "Changes require fixes for 7 findings. High: … `TestLoopsHelpStatesEachGracePeriod` compares hardcoded help prose … Fix: Delete" (comment on #1616's stack).
6. **Merge.** #1616–#1621 merged 2026-11-02 to 2026-11-08 by wesm (prs.tsv).
7. **Follow-up.** salmonumbrella, 2026-11-10 on #1369: "Three small follow-ups to open loops, each its own PR". #1369 is still open at HEAD.

The cost is visible: 10 PRs written, then closed, then re-implemented as 6, across about three weeks and three people.

### Unit of work 2: design-vs-shipped gap closed back into the spec (#397)
1. **Spec.** docs/internal/accounts-identities-collections-dedup/spec.md (jesserobbins, created 2af34c26 2026-05-05). It says: "If a code change disagrees with this document, one of them is wrong. Open a PR against either to reconcile."
2. **Gap issue.** jesserobbins files #397 (2026-06-19), "Planned (deferred) work", which lists two spec capabilities that "the initial implementation deliberately did not ship". It links spec line ranges and `internal/dedup/dedup.go#L792-L811`, and notes that the user docs were aligned to shipped behaviour.
3. **Implementation.** Cross-referenced PRs #540 and #1056 ("feat(identity): complete survivor metadata and OAuth evidence"). wesm closes the issue as completed on 2026-10-03, and commit 549ae7e1 (2026-10-02) updates spec.md (issue timeline API).

## Findings by problem

### P1 Cannot tell what is done
- **What they do.**
  - The status of a feature area lives in its GitHub Roadmap issue. #534 has a numbered delivery sequence with inline "(in progress)" or "in review" markers, plus a `<!-- linked-prs:start -->` block listing each PR as "(merged)", "(open)" or "(closed)" with a one-line summary.
  - #1215 has a "## Status" section: "Ready to merge. All 13 PRs and the #1100 prerequisite pass CI and are mergeable against current main."
  - #2553 has a table with an "Issue" column whose cells read "none yet" or "#2550".
  - Contributors post status as comments ("Roadmap status: #589 has merged … #611 is open", #534, 2026-08-14).
- **Earlier practice.** CLAUDE.md carried "## Implementation Status / ### Completed / ### Not Yet Implemented" from af9c7a1c (2026-01-28), the commit right after the "Initial commit" e9965d86. It was updated once, when the Web UI moved to Completed in 84f50105 (2026-07-25). It was dropped in 377d8dd7 (2026-09-08).
- **Evidence it is not a status catalog.**
  - docs/internal/README.md@2f0a9679 lines 5–6: "A recorded proposal or task list does not establish that a feature is implemented, approved, or scheduled."
  - docs/README.md lines 99–100: "Do not infer completion or approval from a plan's existence or checkboxes."
  - The 7 superpowers-style plans in docs/internal hold 425 `- [ ]` checkboxes and 0 `- [x]`, although the work shipped (`grep -c '\- \[ \]' docs/internal/*.md`).
- **Release view.** The release-level "what shipped" view is docs/changelog.md plus fragments. Architecture pages carry "Not implemented:" lists (docs/architecture/postgresql.md lines 172–183).
- **Cost.** Roadmap bodies are long (#2553 has per-source tables and details blocks) and are hand-edited or edited by agents. Inferred: the linked-PRs block looks generated (a uniform format inside HTML comment markers), but I found no script for it in the repository.
- **Where it breaks.**
  - Status lives across about 24 roadmap issues and 144 open issues. There is no single page that answers "where does the whole project stand".
  - Roadmap #1215 said "Ready to merge" with 13 PRs, yet all 13 `[MCP Events N/13]` PRs were closed unmerged (prs.tsv). The status line was not updated to match.
- **Problem visible?** Yes. A stated status ("Ready to merge") and the actual state (closed) diverge on #1215.

### P2 A fix keeps coming back
- **What they do.** Recurring classes of bug are turned into rules, and the rules into lint:
  - **Timing-flaky tests.** A CLAUDE.md "Timing and liveness tests" rule (b565a034 2026-08-30). Then Kit's `sleeptest` check (ca0576e3 2026-09-26). Then "fail tests that race the wall clock with sub-second budgets" (ef771457 2026-10-08), whose body says "fails lint before it flakes in CI". Then "catch hidden test deadlines" (f80990e6 2026-10-30). Then a constitution rule against wall-clock assertions in unit tests (be4183ef 2026-12-06).
  - **Tautological tests.** "Forbid tautological bash content checks" (f2664e92 2026-06-21) extended the "fake TDD" guidance after it "did not explicitly cover content-grep assertions".
  - **Context propagation.** Moved into lint (`noctx`, 42f580c8 2026-11-06).
- **Evidence the problem persists.**
  - Commit subjects matching flak/stabiliz/determinis/synctest/wait for/deadline/race/timing/sleep per month: Apr 8, Aug 7, Sep 8, Oct 15, Nov 15, Dec 4 (`git log --format='%ad %s' | grep -iE …`).
  - A whole PR label, `autopr` (31 PRs by rodboev), is mostly "test(…): wait for …" or "make … deterministic". Example: #2151 "test(web): wait for desktop controls before checking shortcuts".
  - kenn-hound[bot] commits are the same kind: "test(mcp): wait for both search reads before disconnecting" (f9251b4a 2026-11-17).
- **Duplicated code from parallel agent PRs.** Roadmap #1002 (rodboev, 2026-09-29): "Msgvault features each build their own consent tables, key stores and helpers … A bug fixed in one copy stays in the others." It lists 16 PRs merged in August and September that each added copies. Its 7 PRs (#1013, #1015–#1018, #1145, #1204; #1014 is not one of them) merged 2026-10-02 to 10-11 and remove "about 3,000 to 4,200 lines".
- **Cost.** About 1 in 25 commits in Oct–Nov are flake fixes. A bot (kenn-hound) and an `autopr` lane exist for them.
- **Problem visible?** Yes, both as the repeated flake commits and as the consolidation roadmap.

### P3 Deferred things vanish
- **What they do.**
  - **Follow-up issues for review findings.** #1555 (wesm, 2026-10-28): "Review of the large-room policy stack (#1532–#1535) raised these items. Each one needs a design decision or broader change than fits the stack, so they are tracked here instead of blocking it." wesm appended "Another deferred item from review of #1535" on 2026-10-30.
  - **Design-vs-shipped issue.** #397: "These were planned from the start — not drift … Filing this so the design-vs-shipped gap is tracked". Closed as completed 2026-10-03.
  - **Roadmap "Bonus" or "parked" sections.** #534: "Automatic merge is parked as bonus research".
  - **Explicit "Deferred" table rows.** #1002 lists "Work leases … Deferred" and "Run history … Deferred".
  - **Living "Not implemented" lists in architecture docs.** The PG tracker's "Follow-up work recorded at the time" (docs/internal/PG_STATUS.md) reappears as "Not implemented: SQLite to PostgreSQL archive migration; PostgreSQL Parquet or materialized aggregate acceleration …" in docs/architecture/postgresql.md@2f0a9679 lines 172–183. I checked the code: `cmd/msgvault/cmd/migrate.go` is a schema migrator, not SQLite→PG, so the doc claim holds.
  - **Known gaps in SECURITY.md.** "No encryption at rest" (SECURITY.md line 54).
- **Where items vanished or were left to luck.**
  - #1002 was closed with "Work leases and run history stay deferred, as the issue says, so I'm closing this" (rodboev, 2026-10-16). No open issue on leases or run history exists. The only "lease" issue is #2363, a separate bug. The deferral now lives only in a closed issue.
  - The CLAUDE.md "Not Yet Implemented: App-level encryption" line disappeared with CLAUDE.md on 2026-09-08 (377d8dd7). REVIEW-FIX-PLAN.md still says "L7 Plaintext token storage: Known gap, tracked in CLAUDE.md as 'not yet implemented'". That pointer is now dangling. The item survives only in SECURITY.md.
  - Open loops: "Source freshness, background derivation, mute, and Kata linking are not in the stack; any of them can return as a follow-up built on it" (wesm on #1369). Inferred: whether they return depends on someone re-filing them. salmonumbrella asked "can you please add Kata linking … as step 8?" the same day.
- **Problem visible?** Yes, partially. Deferred items are recorded well at the moment of deferral, but a closed issue becomes their grave.

### P4 The instructions keep growing
- **What they do.** Three consolidations:
  1. **2026-09-08 (377d8dd7).** "Consolidate shared agent instructions in `AGENTS.md`, make `CLAUDE.md` import it". CLAUDE.md went from 449 lines (21,326 B) to 3 lines. AGENTS.md went from 66 to 123 lines. Most material moved to docs (development.md, docs/README.md, architecture).
  2. **AGENTS.md regrowth.** It grew from 6,972 B (Oct 1) to 13,965 B (Dec 1) through about 15 one-rule PRs (table below).
  3. **2026-12-03 (cd143809) "trim AGENTS.md for progressive disclosure".** It went from 247 lines and 13,965 B to 55 lines and 10,720 B. The stated reason: "keeping combined repository, constitution, and user instructions well below Codex's 32 KiB `project_doc_max_bytes` limit". The method: "Fold durable subsystem rules into existing owning guides" and "Drop linter-enforced and duplicated prose: removed descriptions of checks already enforced by golangci-lint (noctx, usetesting, testifylint, wrapcheck, kennlint) and prek".
- **Generic material goes to a shared file.** It lives in CONSTITUTION.md, pinned from kenn-io/constitution (adopted 281d1ce7 2026-08-29; updated 079a2f43 2026-11-30 and be4183ef 2026-12-06).
- **Cost: the bytes move rather than disappear.**
  - docs/development.md grew from 153 lines (Sep 1) to 827 lines (Dec 9).
  - CONSTITUTION.md grew from 3,484 to 5,420 B.
  - .roborev.toml grew from 57 to 84 lines.
  - Always-loaded bytes are about 16 KB (AGENTS 10.7 KB + CONSTITUTION 5.4 KB) at HEAD, against about 24 KB on Sep 1 (CLAUDE 18.5 KB + AGENTS 3 KB + CONSTITUTION 3.5 KB) (`git show <rev>:<file> | wc -c` at month ends).
- **Where it breaks.** The 55-line AGENTS.md uses very long lines (195 B per line on average), so the line count overstates the trim. Bytes fell 23%.
- **Problem visible?** Yes. Two cycles of growth and trim inside four months.

### P5 Cannot tell which part a change belongs to
- **What they do.**
  - AGENTS.md opens with "Three architectural boundaries guide most engineering decisions here", each mapped to package paths (lines 9–13). A "When touching… / Read first" routing table follows (lines 15–23).
  - docs/README.md has a page-ownership table: "Give each fact an owning guide or reference and link to it elsewhere" (lines 5–16, 33–36).
  - Mechanical boundary checks:
    - "classify every `/api/v1/` route in `internal/api/operation_policy.go`" (AGENTS.md line 39; the file exists).
    - `huma-check` on pre-push.
    - Schema-version contracts: `store.SchemaVersion`, `api.APISchemaVersion` and an API contract check in CI (`API_CONTRACT_BASE_REF` in ci.yml).
  - The PR checklist says: "extend the closest existing command, importer, query, or library and name it (or explain why not)" (AGENTS.md line 54).
- **Problem visible?** Yes. #1002's table shows parallel agent PRs that put the same job (consent tables, key stores, lease code) in different places; the fix came three weeks to two months later. The checklist rule (f5ce8b38 2026-11-12) followed: "Reviewers get fewer PRs that do nothing alone or need restacking."

### P6 Decisions do not persist
- **What they do.**
  - **Settled decisions are written where the reviewer agent will read them.** .roborev.toml accretes "documented design decisions — do not flag" paragraphs: Windows `\N` NULL sentinel; "HTTP remote defaults … are documented design decisions — see code comments at each site"; the single-user threat model (070db692 2026-02-13); "Do not flag redirect handling in internal/vector/rerank/jev.go"; the same-version CLI/daemon decision (d73cc761 2026-11-25).
  - **The reverse direction.** A wrong settled decision was corrected when it hid real problems: "The RoboRev guidelines told reviewers that anyone with API access is privileged, so a delegated agent token reading outside its grant would not be reported" (f5d8f3c8 2026-11-01, cpcloud).
  - **Design records.** docs/internal/README.md routes each topic to an engineering record and the current guide. docs/README.md says to "Preserve rationale, recorded approvals, and active exceptions, including the conditions for removing them."
  - **Roadmap "Design constraints".** E.g. #534: "SQLite and PostgreSQL remain behaviorally equivalent … Name, email, or phone similarity alone is not enough for an irreversible merge". #1002 has the same kind of list.
  - **Direction changes recorded in place.** "Direction change on step 13: msgvault should not become a CardDAV server … Roadmap body updated to match; the 'CardDAV serving is next' note above is superseded" (salmonumbrella on #534, 2026-08-16).
  - **"Not being fixed (by design)" tables.** REVIEW-FIX-PLAN.md lines 332–339.
- **Cost.** .roborev.toml review_guidelines grew from 4 to 84 lines over 16 commits.
- **Where it breaks.** Decisions recorded only in roborev guidelines are invisible to humans reading docs. The guideline text references code comments rather than a decision log.
- **Problem visible?** Yes, indirectly. a88e2d9b (2026-05-04) exists because the reviewer kept asserting build failures it had not run: "Inferred compile or test failures are not findings."

### P7 The product drifts from the intent
- **What they do.**
  - Intent is written in roadmap issues: Outcomes plus Design constraints, and "What works today, and why it is not enough", read against a `main` sha (#2553: "Read against `main` at `4169316`. The Beeper rows were verified live … Nothing was run against a live account").
  - The PR checklist says: "build for a real use and run on real data where applicable … make the PR useful on its own" (AGENTS.md line 54). PRs must state "a user-facing or developer-experience benefit" (ed44430c 2026-10-05): "Maintainers spend less time reviewing and closing changes that help no one."
  - PRODUCT.md records UI intent: "Anti-references: … A mail-client imitation that obscures the analytical model or makes deletion feel casual."
- **Where it breaks.**
  - PRODUCT.md has been touched once (2026-08-26) and is referenced from nowhere. Its scope ("Message Vault stores email and other message sources … inspect, organize, export, and delete") now trails the README's people- and relationship-centred product.
  - Roadmaps are written mostly by one heavy contributor (salmonumbrella, 116 of 144 open issues). Inferred: the "owner's intent" is spread between wesm's merge decisions and contributors' roadmaps. wesm's own comments are mostly sequencing ("each one needs review and hardening so I'll go as fast as I'm able", #534, 2026-08-12).
- **Problem visible?** Inferred, partially. Of 94 stacked roadmap PRs, 64 were closed unmerged, which suggests a gap between contributor-written intent and what maintainers accept.

### P8 Documents drift from the code
- **What they do.**
  - In June 2026 the docs moved into the code repository (6e39c047 2026-06-21 "Integrate docs into msgvault"; previously kenn-io/msgvault-docs, referenced in #397).
  - `make docs-check` builds the site and checks companions, media and redirects (scripts/check-docs.sh).
  - CI checks README and installer command examples against the latest release's `--help` (c6d42157 2026-11-10).
  - Living architecture pages are kept separate from historical records (docs/README.md lines 89–105).
  - The "unreleased" marker convention: "For a command that has not shipped, put `Not in the latest release yet`" (docs/README.md lines 48–51).
  - Per-PR changelog fragments (5ebd5f34 2026-11-23): "54 of 289 `main` commits touched it that fortnight".
- **Evidence the drift recurs.**
  - 3191ad17 (2026-11-19): "The Unreleased changelog was missing entries for most of what merged after 0.25.0, and it gave the wrong archive schema."
  - 51acef11 (2026-12-06): "a dozen user-facing features and fixes merged without `docs/changelog.d/` fragments".
  - a4257083 (2026-12-08): "An audit of `v0.26.0..origin/main` found four missing unreleased changelog entries … and outdated or incomplete coverage across the website, Web UI guide, source/importer guides … (49 files)".
  - Five catch-up docs PRs since 2026-09-08 (list in "How practices changed").
  - The most-touched files in `fix` commits are docs/cli-reference.md (62), docs/configuration.md (37) and docs/api-server.md (37). Docs change together with code in fixes.
- **What I checked myself.**
  - **Drift found.** v0.27.0 was tagged at 830ce8f4 (2026-12-08) and published as a GitHub release, but docs/changelog.md@HEAD has no 0.27.0 section. Its top headings are "## Unreleased" and "## 0.26.0", and 154 fragments were still in changelog.d at the tag. README.md lines 28–29 still say "see the 0.26.0 changelog".
  - **Drift found.** ea40eace (2026-12-08, PR #2258 opened 2026-11-17) edited `## Unreleased` in changelog.md directly. That breaks the fragment rule, and the "move its note into a fragment when you rebase it" instruction was not followed (docs/README.md lines 76–77). No mechanical check rejects it.
  - **Holds.** AGENTS.md's cited Makefile targets (lint-ci, docs-check, huma-check, api-check, web-check, web-test, test-pg-both, test-pg-nocgo) all exist. `internal/api/operation_policy.go`, `web/src/lib/settings/cron.ts` and `cron-corpus.json` exist.
  - **Holds.** REVIEW-FIX-PLAN.md's fixes were applied in the same squash: `sanitizeEmail` null-byte replacement at internal/microsoft/oauth.go:932, and `nosniff` at :550. The file itself is stale: a plan for work already done, left at the repository root since 2026-04-02.
  - **Version label stale.** CONSTITUTION.md's version header still says "v2026.11.30" after be4183ef changed its content ("update Clanker Constitution to 9e58d09").
- **Cost.** Recurring maintainer catch-up PRs, each touching dozens of files.
- **Problem visible?** Yes.

### P9 Work is badly sized or handed out
- **What they do.**
  - Numbered stacked PR series with "merge in numbered order" instructions. PR bodies state "which commits are new" (#1215: "Stacked PRs carry their parent's commits; each PR body says which commits are new, so review only those").
  - Caps on open PRs:
    - d9c7e5b9 (2026-11-12): "one contributor opened five slices of a single stack in parallel, and outside contributors have peaked at 35 to 260 open PRs in one repo".
    - a361f1d6 (2026-11-12) loosened this the same day: "Maintainers' agents stop closing their own PRs to stay under the open-PR cap. Both caps now apply only to PRs opened from a fork."
  - Roadmap rows are not pre-filed as PRs: "These are rows, not queued PRs. A row gets an issue and a PR when it is next and review has room" (#2553, 2026-12-07). Inferred: this is a later answer to the October stacks.
  - Contributors claim work in roadmap comments ("I'll pick up #532 for now, and #608 once …", rodboev on #534, 2026-09-05).
  - The constitution says: "When parallel agents are allowed and useful, give them non-overlapping work and integrate their results" (CONSTITUTION.md §3).
- **Evidence of mis-sizing.**
  - 94 stacked-series PRs: 64 closed unmerged, 13 merged, 17 open.
  - Closed-unmerged PRs per month: Oct 108, Nov 75, against 2–23 in earlier months. 140 of the 293 closed-unmerged PRs are salmonumbrella's.
  - Open-loops stack rebuilt by a maintainer (unit of work 1). MCP Events 13-PR stack closed in full.
- **Cost.** Maintainer rework and takeovers (32 "Supersedes" PRs), plus review rounds.
- **Problem visible?** Yes, strongly.

### P10 Cannot trust the output
- **What they do.**
  - **Layered gates.**
    - Local hooks (prek: fmt, lint-ci, huma-check).
    - A large CI suite: ci.yml has 1,365 lines and covers SQLite, PostgreSQL, Windows, macOS, web e2e and release smoke.
    - The merge queue re-runs a smaller suite and requires "CI gate".
    - roborev-ci agent review on every push.
    - Maintainer merge rights.
  - **No required human approval.** Ruleset: `required_approving_review_count: 0`. CODEOWNERS names @wesm for workflows and go.mod, but `require_code_owner_review: false`.
  - **The reviewer is tuned to cut churn.** "Please be pragmatic about reviews, raising theoretical or highly pedantic concerns will result in unnecessary code churn and wasted review-fix cycles" (.roborev.toml lines 3–7).
  - **Agents must not run reviews on their own.** "Never run `roborev review` in any form, or invoke a roborev skill, unless the user explicitly asks". Reason: "Automated review runs can consume resources and create persistent review state even when review was not part of the requested task" (24225f6e 2026-07-10). Narrowed to the `review` subcommand in f152bdb6.
  - **Model disclosure so reviewers can "check it accordingly".** 4ce26c5e 2026-11-10.
  - **Tests must exercise real behaviour.** "Test behavior and contracts, not source text, configuration tautologies, or mocked versions of the same logic" (CONSTITUTION.md §5). Also AGENTS.md line 32.
  - **Test plans left out of PR bodies.** The rule dates from b82fa49a 2026-03-24 ("Do not include test plans"). PR bodies with "## Test plan/Validation" fell from 49 in Feb to 0–7 a month from April on, with none in August (jq over PR bodies).
  - **PR bodies tell the human where review risk sits** (#1616: "Review risk concentrates in the walker in `internal/loops/detect.go`"). AGENTS.md line 53: "focus descriptions on problem, resulting behavior, and review boundaries".
- **Cost.** Review rounds: #1535 got 52 roborev comments and #1323 got 53. The 62-PR sample averaged 7.4 bot comments per PR (461 in total). A March plan file records "12 roborev CI review cycles on PR #228" (REVIEW-FIX-PLAN.md line 5); the bot posted 15 comments on #228.
- **Where it breaks.** Human review is mostly absent from the GitHub record (1 approval in 62). Trust rests on CI, the bot and the merger's judgment, which is not recorded.
- **Problem visible?** Yes: the need to tell the bot not to invent build failures, and the review-fix plan written by Opus for Sonnet to execute.

### P11 Overwhelm over time
- **Evidence.**
  - Commit volume quadrupled: 110 per month in Aug, 485 in Nov (`git log` by month).
  - 144 open issues; 116 are by one contributor and 59 were opened in the 9 days of December.
  - wesm on #534 (2026-08-12): "each one needs review and hardening so I'll go as fast as I'm able".
  - The rules added in Oct–Nov are explicitly about maintainer attention:
    - benefit required (ed44430c): "Maintainers spend less time reviewing and closing changes that help no one";
    - English only (0deac31a): "Maintainers can review every contribution without translating it first";
    - the PR checklist (f5ce8b38);
    - the PR caps (d9c7e5b9).
- **What they do.**
  - The merge queue cut from "26 jobs to 9" (c70de6a4 2026-11-11).
  - CI time cuts (684fd709 2026-09-02 "cut Linux test lanes from ~50 to ~11 minutes").
  - Agents run only the tests for changed packages: "local checks take seconds instead of minutes" (d876d78f).
  - Constitution §6: "Lead with the outcome … Describe pull requests as they exist now, not as a history of discarded approaches. Avoid walls of text."
- **Problem visible?** Yes, in the rule history and the backlog.

### P12 Document sprawl
- **What they do.**
  - docs/README.md assigns every fact an owning page: "Update that section instead of appending a running implementation diary … Indexes should route readers, not repeat implementation status."
  - Engineering records are fenced into docs/internal/ behind an index that "must not become a second implementation-status catalog". "New work does not need a mandatory template or a design document unless the problem warrants one" (docs/README.md lines 101–105).
  - The constitution says: "Scale process to the task. Do not impose specification, planning, or approval ceremony on straightforward work."
  - Planning artefacts are deleted after use:
    - 5d88ee7d (2026-06-21): "The docs integration accidentally merged the superpowers planning/spec files … Leaving them under `docs/superpowers` makes the docs tree noisier and can confuse future docs inventory work";
    - docs/superpowers files were also removed in 1c6dec7f (2026-07-03) and 1a959f99 (2026-07-14).
  - Changelog fragments are deleted at release (`make changelog-release`).
- **Evidence of sprawl.**
  - Non-fragment Markdown added per month: Jun 38, Jul 24, then 4–18.
  - docs/internal holds 27 files and about 16,100 lines of mostly write-once plans. web-ui-overhaul-pr4-plan.md has 2,701 lines and one commit.
  - Stray files in the root: REVIEW-FIX-PLAN.md, .kata.toml and PRODUCT.md were each committed once inside an unrelated contributor or feature squash and never touched again.
  - check-docs.sh still excludes `docs/superpowers/**` (line 59), a directory that no longer exists.
- **Problem visible?** Partly. Sprawl is contained to docs/internal and the root strays.

### Other: Squash-merge erases agent attribution
- **What they do.** AGENTS.md line 52: "end every PR description with `Model used: <model>` … and `Co-authored-by:` (squash-merge keeps only the PR body)" (4ce26c5e 2026-11-10).
- **Evidence.** Model-signal share by month fell to 12–48 per month during May–Oct, while PR volume grew. It rose to 243 of 485 in November after the rule.

No evidence found for: none. All of P1–P12 have some evidence.

## Intent and status: the hypothesis
Partly found, and done in GitHub issues rather than files.
- **The format.** "Roadmap:" issues (24 found by title) write the high-level wish as "Outcomes" and add "Design constraints". The newer ones (#1449, #2553, #2612) add a "What works today, and why it is not enough" section: a gap analysis of the product against the wish, with file and line citations; #2553 reads it against a named `main` sha (`4169316`), #1449 and #2612 name none. They then list numbered rows (a delivery sequence, or a table with an Issue or PR column marked "none yet", "#2550", "(merged)", "(in progress)"). That is close to the hypothesis: wish → investigate fit → checklist of where things stand.
- **How it is maintained.**
  - #534 is the most mature example. It has 25 numbered steps with inline status and a linked-PRs block listing 23 PRs with state.
  - Contributors post "Roadmap status:" comments.
  - Direction changes are written back into the body ("Roadmap body updated to match").
  - The design-vs-shipped variant (#397) checked a spec against `internal/dedup/dedup.go` line ranges and was closed when the gap closed, with the spec updated (549ae7e1).
- **How well it worked.**
  - It gives a reader a place to see a feature area's state without running the code.
  - It is maintained by hand (Inferred: by the author's agent), so it goes stale. #1215 still says "Ready to merge" after its 13 PRs were closed.
  - Roadmaps written by one contributor generated far more PRs than maintainers could take: 64 of 94 stacked PRs closed unmerged. Maintainers rebuilt the work in their own shape. The newest roadmap (#2553) responds by not pre-filing PRs: "A row gets an issue and a PR when it is next and review has room."
- **What was tried in files and dropped.**
  - The CLAUDE.md "Implementation Status" list lasted Jan–Sep 2026 and was updated once.
  - PG_STATUS.md was retitled "historical implementation tracker" on 2026-09-08.
  - Superpowers plans with checkboxes: 425 unchecked, 0 checked.
  - The repository now forbids treating plans or checkboxes as status (docs/README.md lines 99–100; docs/internal/README.md lines 5–6).
- **Release level.** "Wish versus product" at release level is checked only through the changelog and the docs catch-up audits ("An audit of `v0.26.0..origin/main` found …", a4257083).
- **What is missing.** There is no project-wide intent document checked against the product. PRODUCT.md is UI-design context only and is unmaintained.

## Instruction files in detail
| Date | Commit | CLAUDE.md | AGENTS.md | CONSTITUTION.md | Change |
|---|---|---|---|---|---|
| 2026-01-28 | af9c7a1c | 231 L | — | — | Overview, layout, commands, key files, keybindings, schema, Parquet, Implementation Status, SQL guidelines, config |
| 2026-02-07 | 8c076543 | 249 L | — | — | "Always commit after every turn" (Claude Opus 4.6 co-authored) |
| 2026-03-24 | b82fa49a | 268 L | — | — | PR descriptions: no test plans |
| 2026-05-26 | 874f8410 | 318 L | 29 L | — | AGENTS.md created: "Project guide: `CLAUDE.md` (this file is authoritative; AGENTS.md inherits its rules)"; testify migration |
| 2026-06-21 | 6e39c047, f2664e92 | 327–332 L | 36–41 L | — | Docs integration; tautological bash-test ban |
| 2026-07-10 | 24225f6e, f152bdb6 | 337 L | 48–49 L | — | roborev restriction |
| 2026-08-29 | 281d1ce7 | 393 L | 60 L | 56 L (3,484 B) | Constitution adopted, plus "Feature Discovery". "Motivated by the steering required while developing #706 … based on positive qualitative use, not a formal evaluation." |
| 2026-09-07 | 887659f3 | 449 L (21,326 B) | 66 L | 56 L | Peak CLAUDE.md |
| 2026-09-08 | 377d8dd7 | 3 L (`@AGENTS.md`) | 123 L (6,972 B) | 56 L | Layering flipped: AGENTS authoritative; content moved to docs |
| 2026-10-05 → 11-23 | ed44430c, 0deac31a, d876d78f, 9cc793a8, 4ce26c5e, f5ce8b38, d9c7e5b9, a361f1d6, 5ebd5f34 and others | 3 L | 125 → 247 L (13,965 B) | 56 → 72 L | One incident, one rule (benefit, English, tests, Conventional Commits, model disclosure, checklist, caps, fragments) |
| 2026-12-03 | cd143809 | 3 L | 55 L (10,720 B) | 72 L | Progressive-disclosure trim (Codex 32 KiB limit) |
| 2026-12-06 | be4183ef | 3 L | 55 L | 82 L (5,420 B) | Constitution adds a no-benchmarks-in-unit-tests rule and "Keep project guidance in `AGENTS.md` alone" |

- **Structure at HEAD.** AGENTS.md has these sections:
  - a pointer to CONSTITUTION.md and to linters/hooks;
  - "What msgvault Is & How It Fits Together" (three boundaries);
  - "Where to Read Next" (a routing table to the owning docs);
  - Build and Test;
  - Code, SQL, and Schema Boundaries;
  - Privacy, Documentation, and Agent Guardrails;
  - Git and Pull Request Rules (7 numbered).
- **Layering.**
  - CONSTITUTION.md holds general, cross-repository principles, versioned upstream.
  - AGENTS.md holds repo-wide rules only.
  - docs/development.md and docs/README.md hold subsystem rules.
  - .roborev.toml holds reviewer-specific settled decisions.
  - Linters (kennlint, testifylint, noctx, forbidigo) hold everything that can be mechanised.
  - CLAUDE.md only imports.
  - skills/claude-code/SKILL.md is product (an end-user query skill), not developer instruction.
- **How it is kept small.**
  - Rules that can be linted are moved to linters, and the prose is deleted (cd143809).
  - Subsystem rules move to the owning docs.
  - The constitution says "Keep project guidance in `AGENTS.md` alone: repo-wide rules, plus links to subsystem guides" and "Do not create agent-private memories instead of updating shared instructions".
  - The binding constraint was a tool limit (Codex `project_doc_max_bytes` 32 KiB), not a measured quality effect.
- **Why it regrows.** Each rule is added in its own PR with an incident attached, about 15 PRs between Oct 5 and Nov 23. Most were written by rodboev, whose messages give the maintainer-time reason for each rule.

## What the human reads and what is trusted
- **Read by humans (stated).**
  - PR bodies, shaped for that purpose: "State whether the PR delivers a user-facing or developer-experience benefit; focus descriptions on problem, resulting behavior, and review boundaries, omitting routine `Validation`/`Test plan` command-run sections" (AGENTS.md line 53).
  - The `Model used:` line, "so reviewers can see which model wrote a change and check it accordingly" (4ce26c5e).
  - Constitution §6: "Lead with the outcome … Explain material decisions, tradeoffs, risks, and blockers instead of routine mechanics."
- **Trusted to machines.**
  - The CI gate, a single required check in the merge queue.
  - Linters and hooks: "Rely on linters and hooks (`prek`, `make lint-ci`, `make docs-check`) for mechanical checks" (AGENTS.md line 3).
  - roborev's combined multi-agent review. It is advisory but nearly universal: 60 of 62 sampled PRs.
  - Schema and API version contract tests.
  - The release-command docs check.
- **Gated by humans.**
  - Merge rights: three maintainers did 61 of 62 sampled merges.
  - CODEOWNERS on workflows and dependencies. Not enforced as a required review; Inferred: it is advisory.
  - "Do not merge a pull request without user authorization. Plan or specification documents do not grant merge authority" (CONSTITUTION.md §2).
  - `make install` "requires intentional authorization" (AGENTS.md line 27).
- **Not recorded.** What the merging maintainer actually read. There are almost no GitHub approvals (1 of 62).

## How practices changed over time
- 2026-01-28: CLAUDE.md (231 lines) with an Implementation Status section. `.roborev.toml` (4 lines) from the same commit (af9c7a1c).
- 2026-02-05: custom security review bot added (c0649251). Removed 2026-02-08 (63b11dfb) in favour of roborev.
- 2026-02-07: commit-every-turn rule (8c076543).
- 2026-02-13: roborev threat-model "do not flag" guidance begins (070db692).
- By 2026-02-16: roborev-ci[bot] comments on PRs (#139).
- 2026-03-24: no test plans in PR descriptions (b82fa49a).
- 2026-03-28: .githooks replaced by prek (93134d6b).
- 2026-04-02: REVIEW-FIX-PLAN.md lands inside contributor PR #228 (8c188caa).
- 2026-05-04: roborev must cite commands for build claims (a88e2d9b).
- 2026-05-26: AGENTS.md created, subordinate to CLAUDE.md (874f8410).
- 2026-05-27: a batch of linters enabled by cpcloud (e7e8593c, f151ff8a and others).
- 2026-06-21: docs moved into the repository (6e39c047). Superpowers plans removed (5d88ee7d).
- Jul–Oct 2026: design and plan docs kept in docs/internal (e.g. 51f3186a, f891e482, 0b48fa82–5e8fff62).
- 2026-07-10: agents may not trigger roborev reviews themselves (24225f6e, f152bdb6).
- 2026-07-30: first "Roadmap:" issue (#534).
- 2026-08-26: PRODUCT.md (one commit).
- 2026-08-29: CONSTITUTION.md adopted (281d1ce7).
- 2026-09-08: CLAUDE.md reduced to an import. The Implementation Status section is dropped. PG_STATUS becomes historical. The docs/internal index is created (377d8dd7).
- 2026-09-26 → 10-30: timing rules move from prose to Kit lint (ca0576e3, ef771457, f80990e6).
- 2026-09-29 → 10-16: consolidation roadmap #1002 and its 7 PRs.
- Oct 2026: stacked roadmap series peak; 108 closed-unmerged PRs that month.
- 2026-10-05 → 11-23: about 15 AGENTS.md rule PRs (benefit, English, tests, Conventional Commits, disclosure, checklist, caps, fragments).
- 2026-11-02 / 11-04: merge queue ruleset created (API). Merge-queue CI cut from 26 jobs to 9 (c70de6a4, 2026-11-11).
- 2026-11-10: release-command docs check (c6d42157).
- 2026-11-23: changelog fragments (5ebd5f34).
- 2026-12-03: AGENTS.md trim (cd143809).
- 2026-12-07: roadmap rows no longer pre-filed as PRs (#2553).

## Tried and abandoned
- **Implementation Status section in CLAUDE.md.** Introduced 2026-01-28 (af9c7a1c). Updated once (84f50105, 2026-07-25). Dropped 2026-09-08 (377d8dd7). Replaced by the changelog as "the single catalog of released and unreleased changes" (377d8dd7 body), architecture "Not implemented" lists, and roadmap issues. The stated reason was consolidation; the commit does not justify dropping the section specifically.
- **CLAUDE.md as the authoritative guide.** Ran 2026-01-28 to 2026-09-08, with AGENTS.md "inherits its rules" (874f8410). Inverted in 377d8dd7 once several agent vendors were in use (Codex, Antigravity, Claude trailers).
- **Custom GitHub Actions security review bot.** Ran 2026-02-05 (c0649251) to 2026-02-08 (63b11dfb): "I'm in the process of replacing this with a bot managed by https://roborev.io".
- **.githooks/pre-commit script.** Replaced by prek on 2026-03-28 (93134d6b).
- **Superpowers specs and plans under docs/superpowers/.** Added in 6e39c047, 1bf706cd and 825bb4b9 (June–July 2026). Removed in 5d88ee7d, 1c6dec7f and 1a959f99: "internal implementation artifacts, not public documentation source or maintainer reference material". Later plans of the same style were kept under docs/internal as historical records. Their checkboxes were never ticked.
- **Status trackers as live docs.** PG_STATUS.md "Implementation Status … Current State" (6d816c79) was retitled "historical implementation tracker" on 2026-09-08.
- **Pre-filing an entire roadmap as a stacked PR series.** Oct 2026: MCP Events 13 PRs and Open loops 10 PRs closed; Timeline 10 PRs mostly still open. Replaced by caps (d9c7e5b9, a361f1d6) and "rows, not queued PRs" (#2553). The stated reason: "Maintainers get fewer stacks to rebuild and fewer PRs going stale while they wait" (d9c7e5b9).
- **Open-PR cap of 5 per person across all agents.** Introduced in d9c7e5b9 and changed the same day in a361f1d6 (forks only, cap 10), because "Maintainers' agents stop closing their own PRs to stay under the open-PR cap".
- **Editing `## Unreleased` in changelog.md.** Replaced by fragments in 5ebd5f34 (2026-11-23), because of merge conflicts.
- **delete-waiting-runs workflow.** Removed in 7a6181e4 (2026-12-03); reason not read.

## Claims versus evidence
- **"Author says"** (281d1ce7): the constitution "is based on positive qualitative use, not a formal evaluation." The repository backs that it was adopted and is maintained (3 versions). I found no measurement.
- **"Author says"** (cd143809): the trim keeps instructions "well below Codex's 32 KiB `project_doc_max_bytes` limit". Measured at HEAD: AGENTS.md 10,720 B plus CONSTITUTION.md 5,420 B = 16,140 B. Backed.
- **"Author says"** (d9c7e5b9): "outside contributors have peaked at 35 to 260 open PRs in one repo". The 260 figure may refer to other repositories ("in one repo"). I cannot verify it from msgvault alone. Here, salmonumbrella has 116 open issues and 16 open stacked PRs at HEAD.
- **"Author says"** (#1002): the consolidation removes "about 3,000 to 4,200 lines". Measured from the PR API: #1016 −1,884 net, #1013 +168, #1015 +593, #1017 −34, #1018 −125, #1204 −741, #1145 −1. Net about −2,024 lines including tests, which is below the estimate (the issue's figure excluded tests and also counted a test-deletion PR).
- **Roadmap #1215, "Ready to merge. All 13 PRs …"** Contradicted: all 13 `[MCP Events N/13]` PRs are closed unmerged (prs.tsv).
- **AGENTS.md rule 4 (model trailers on every commit).** Partly followed: 252 of 389 commits since 2026-11-10 carry a model signal.
- **README lines 28–29, "see the 0.26.0 changelog".** Stale: v0.27.0 was released 2026-12-08, with no changelog section.
- **REVIEW-FIX-PLAN.md L7 points to "tracked in CLAUDE.md as 'not yet implemented'".** Stale since 2026-09-08.

## Costs, limits, and what does not transfer
- **Suits** a project with:
  - several maintainers who each run several agent vendors;
  - a strong CI investment (1,365-line ci.yml; a merge queue; Windows, macOS and PostgreSQL lanes);
  - an organisation that owns shared tooling (kenn-io/kit lint plugin, kenn-io/constitution, kenn-io/roborev, kenn-io/actions sibling-pins). Much of the discipline is pinned from sibling repositories rather than written here.
- **Costs.**
  - Review-bot rounds: up to 52–53 per PR, averaging 7.4 in the sample.
  - Maintainers rebuilding contributor stacks.
  - Recurring docs catch-up PRs before releases.
  - Flaky-test fix traffic big enough for its own label and bot.
  - Two instruction growth-and-trim cycles in four months.
- **Limits.**
  - Status lives in many GitHub issues, with no project-wide view.
  - Roadmap bodies go stale.
  - Human review is unrecorded.
  - Settled decisions are scattered (.roborev.toml, docs/internal, roadmap "Design constraints", code comments).
- **Does not transfer**
  - to a solo developer without a review bot or merge queue;
  - to a project whose agents cannot read GitHub issues;
  - to a team without the budget for long CI.
- **Transfers well**
  - "Move rules into lint and delete the prose".
  - "Every rule commit states the incident and the maintainer-time benefit".
  - "Give the reviewer agent a list of settled decisions not to flag".
  - "Read the gap against a named main sha before writing the roadmap".

## Notable excerpts
- AGENTS.md@2f0a9679 line 3: "Read [CONSTITUTION.md](CONSTITUTION.md) first; `CLAUDE.md` imports this file, so keep shared project guidance here. Rely on linters and hooks (`prek`, `make lint-ci`, `make docs-check`) for mechanical checks, and read the owning guide before editing a specialized subsystem."
- AGENTS.md line 55: "**Fork PRs only**: keep at most one unreviewed PR per stack and 10 open PRs total; at 10, hold the next PR and tell the user."
- docs/internal/README.md lines 3–6: "These documents preserve design rationale, investigations, and implementation plans. They are outside the public documentation build and are not current operating instructions. A recorded proposal or task list does not establish that a feature is implemented, approved, or scheduled."
- docs/README.md lines 99–100: "Do not infer completion or approval from a plan's existence or checkboxes."
- .roborev.toml lines 9–15: "CI already builds and tests this project. Do not assert that code fails to compile, tests fail, symbols are undefined, APIs do not exist, or similar build-verifiable facts unless you personally ran the relevant command during this review and can cite the exact failing command and output."
- REVIEW-FIX-PLAN.md lines 3–5: "**Created:** 2026-04-01 by Opus, for Sonnet to execute / **Source:** Combined findings from Opus deep review, Sonnet security review, and 12 roborev CI review cycles on PR #228"
- #2553 (2026-12-07): "These are rows, not queued PRs. A row gets an issue and a PR when it is next and review has room."
- cd143809: "Drop linter-enforced and duplicated prose: Removed descriptions of checks already enforced by `golangci-lint` (`noctx`, `usetesting`, `testifylint`, `wrapcheck`, `kennlint`) and `prek`".
- 4ce26c5e: "Reviewers can see which model wrote a change and check it accordingly … The trailer sits in the description because squash-merge keeps only that."
- CONSTITUTION.md §2: "Scale process to the task. Do not impose specification, planning, or approval ceremony on straightforward work."
- #1555: "Each one needs a design decision or broader change than fits the stack, so they are tracked here instead of blocking it."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Roadmap issues: Outcomes, Delivery sequence, Design constraints, gap read against a main sha, linked-PRs/status block | P1, P7, P6, P9 | 2026-07-30 (#534) | In use; newer ones add "What works today" and rows that are not yet PRs | #534, #1369, #2553 |
| Implementation Status section in CLAUDE.md | P1 | 2026-01-28 af9c7a1c | Abandoned 2026-09-08 | 377d8dd7 |
| Plans and checkboxes treated as historical, never as status | P1, P12, P8 | 2026-09-08 | In use (rule) | docs/README.md lines 99–100; docs/internal/README.md |
| Living architecture pages with "Not implemented" lists | P3, P8 | 2026-06/09 | In use | docs/architecture/postgresql.md lines 172–183 |
| Follow-up issue for deferred review findings | P3, P10 | 2026-10-28 | In use | #1555 |
| Design-vs-shipped gap issue, closed with spec update | P3, P7, P8 | 2026-06-19 | Done once; pattern | #397, 549ae7e1 |
| Settled decisions written into the review-agent config ("do not flag") | P6, P10 | 2026-02-04 | In use, growing (84 lines) | .roborev.toml; 0ff64fcf (first "do not flag"), 070db692, a88e2d9b, f5d8f3c8 |
| Agent review bot on every PR (roborev-ci, multi-agent combined review) | P10 | by 2026-02-16 | In use (60/62 sampled) | sample_reviews; #1016, #1535 |
| Agents forbidden from triggering reviews themselves | P10, P11 | 2026-07-10 | In use | 24225f6e, f152bdb6; AGENTS.md line 45 |
| Merge queue with a single required "CI gate"; 0 required approvals; maintainer-only merge | P10 | 2026-11-02 (queue) | In use | rulesets API; docs/development.md lines 412–439 |
| Shared versioned constitution pinned from an org repo | P4, P6 | 2026-08-29 | In use (3 versions) | CONSTITUTION.md; 281d1ce7, 079a2f43, be4183ef |
| CLAUDE.md imports AGENTS.md (single source for all agent vendors) | P4, P8 | 2026-09-08 | In use | 377d8dd7 |
| Progressive-disclosure trim: routing table, rules moved to owning docs, linted rules deleted | P4, P12 | 2026-12-03 | In use | cd143809 |
| One-incident-one-rule AGENTS.md PRs with the maintainer-time benefit stated | P4, P11, P9 | 2026-10-05 | In use | ed44430c, 0deac31a, f5ce8b38, d9c7e5b9 |
| Prose rules turned into custom lint (sleeptest, deadlines, noctx, testifylint) | P2, P4 | 2026-05-27 to 10-30 | In use | e7e8593c, ca0576e3, ef771457, f80990e6 |
| Consolidation roadmap to undo duplicated code from parallel agent PRs | P2, P5 | 2026-09-29 | Done (closed 2026-10-16) | #1002 |
| Numbered stacked PR series | P9 | 2026-10 | Changed: capped; rows not pre-filed | prs.tsv; #2553 |
| Open-PR caps for fork PRs | P9, P11 | 2026-11-12 | In use (changed the same day) | d9c7e5b9, a361f1d6 |
| PR body: benefit statement, review boundaries, no test plan, `Model used:` | P10, P11 | 2026-03-24 / 10-05 / 11-10 | In use | b82fa49a, ed44430c, 4ce26c5e |
| Maintainer takeover or rebuild of contributor PRs ("Supersedes", keep authorship) | P9, P10 | 2026-02 | In use (32 PRs) | #1287, #1288, #1616 |
| Changelog fragments per PR | P8, P9 | 2026-11-23 | In use, not mechanically enforced | 5ebd5f34; ea40eace violated it |
| Periodic docs and changelog catch-up audits before release | P8 | 2026-09-08 | In use (5 PRs) | 377d8dd7, 3191ad17, f628b12e, 51acef11, a4257083 |
| Docs in the code repo, with a built-site check and a release-command check | P8 | 2026-06-21 / 11-10 | In use | 6e39c047, c6d42157, scripts/check-docs.sh |
| Docs page-ownership table ("each fact has an owning guide") | P5, P8, P12 | 2026-09-08 | In use | docs/README.md lines 5–36 |
| Superpowers specs and plans in the repository | P9, P12 | 2026-06 | Abandoned for docs/superpowers; kept as records in docs/internal | 5d88ee7d, 1c6dec7f |
| Opus-written fix plan for Sonnet to execute | P10, P9 | 2026-04-01 | One-off; stale file left in the root | REVIEW-FIX-PLAN.md |
| Custom security review bot | P10 | 2026-02-05 | Abandoned 2026-02-08 → roborev | c0649251, 63b11dfb |
| PRODUCT.md UI intent | P7 | 2026-08-26 | Unmaintained, unreferenced | 9cc39bde |

## Open questions and thin evidence
- **Who maintains the `<!-- linked-prs -->` block in #534?** I found no script for it in the repository. It may be a tool in a sibling repository or the issue author's agent.
- **roborev's own configuration and behaviour.** They live in kenn-io/roborev, which I did not read (metadata only: created 2026-01-05, 1,844 stars). The CI bot is a GitHub App, so I cannot see its trigger or synthesis rules from msgvault.
- **What humans actually read before merging.** Not recorded: 1 formal approval in 62 sampled PRs, and the review sample is every 25th merged PR. Comment counts come from issue comments only; inline review comments were not counted.
- **Model authorship is understated.** Squash bodies from May to October mostly omit trailers, and rodboev's 449 commits carry only 44 model signals. I cannot tell how much of that is human-written.
- **Is salmonumbrella ("Rusty Shackleford") a human driving agents, or a largely automated account?** Their issues and roadmaps have a uniform template and arrive in bursts (27 issues in one day), and 49 of their PRs disclose a model. Inferred: heavily agent-produced. Not provable from the repository.
- **.kata.toml.** Kata is a kenn-io issue tracker. I found no evidence that msgvault's own work is tracked in it; the integration in docs/usage/kata-issues.md is a product feature.
- **Why v0.27.0 shipped without a changelog section.** Possibly the release notes live only on the GitHub release, which I did not read.
- **Count of roadmap issues.** "24" comes from a title grep and may miss differently titled tracking issues.
