# jeffreyp/goread2
GoRead2, a multi-user Google-Reader-style RSS reader (Go on Google App Engine with a JavaScript web client and a SwiftUI iOS/iPadOS/macOS app), built by one maintainer almost entirely through Claude Code, with all work tracked in beads (`bd`) and a small, audited set of docs.

## Studied
- URL: https://github.com/jeffreyp/goread2
- HEAD studied: `ed05c73c5d31f778ee4d6a744a610eeb80ed66f6`, 2026-12-07, "Merge pull request #90 from jeffreyp/dependabot/go_modules/minor-and-patch-9f70d907b9". API size 70519 KB, so a full clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/jeffreyp-goread2`. Remote refs also include `refs/dolt/data` (the beads Dolt database, not readable with git tools) and tag `v1.0.0` (2025-11-10, the only tag; no GitHub releases).
- Date of study: 2026-12-09.
- Sources: full git history (1150 commits); every instruction, doc, workflow, hook and script at HEAD; all historical versions of `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`; the beads export `.beads/issues.jsonl` at HEAD (404 records, analysed in bulk with `jq`) and at 20 historical commits; deletion records in `.beads/deletions.jsonl` (before 77209df8).
- Beads issues read in full (about 20): gr-has0 and children .1, .7, .16, .17, .19; gr-u7t0, gr-u7t0.8, gr-u7t0.22; gr-87j; gr-ao18; gr-3e1d, gr-u1t7, gr-xqfa; gr-pkff; gr-886; plus close reasons of the 23 UX-review items gr-63..gr-85.
- GitHub (read-only): all 22 issues listed (all from 2025, #1-#22), 4 read in full (#9, #12, #15, #22); all 71 PRs listed (70 dependabot, 1 maintainer PR #23), #23 read, comment threads of #63 and #91 read; label list (14, all GitHub defaults plus dependabot ones).

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 1150 commits; 297 tracked files; Go 50553 lines (17370 non-test, 33183 in `*_test.go`), JS 9599, Swift 5012, CSS 3083, Markdown 5456 | `git rev-list --count HEAD`; `git ls-files \| wc -l`; `( cd <clone> && git ls-files -z -- '*.go' \| xargs -0 cat \| wc -l )` and the same per extension, `':!*_test.go'` for non-test |
| Long-lived | First commit 2025-07-27 (`6994fd86` "Initial commit: GoRead2 - Google Reader inspired RSS reader", authored "Claude Code"), last 2026-12-07; 18 calendar months with commits. Busy months: 2025-08 (170), 2025-11 (124), 2026-07 (122), 2026-10 (104), 2026-11 (105); a quiet stretch 2026-01..2026-04 (17, 18, 16, 7) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 949 of 1056 non-merge, non-dependabot commits (90%) carry a Claude marker (author "Claude Code", a `Co-Authored-By: Claude...` trailer, or a "Generated with Claude Code" footer); 44 of the remaining 107 are unmarked beads automation ("bd daemon sync", "bd init", "bd: backup"); since 2026-01 essentially every maintainer-authored non-automation commit has a Claude trailer. Trailers: "Claude" 400 (2025-07..2026-02), "Claude Sonnet 4.6" 233, "Claude Opus 5.5" 142, "Claude Sonnet 5" 49, "Claude Fable 5" 42, "Claude Opus 5" 17, "Claude Sonnet 4.5" 15, "Claude Fable 5.2" 15, "Claude Opus 4.5" 6, "Claude Opus 4.6" 6, "Claude Fable 5.1" 1; "Generated with" footer 415 (stops after 2026-02). `CLAUDE.md` makes the two-trailer rule mandatory, and all 62 non-dependabot, non-merge commits since 2026-11-09 comply | `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; awk cross-tab of author by marker; `CLAUDE.md@ed05c73` lines 27-34 |
| One person or tiny team | Jeffrey Pratt 850, "Claude Code" 250 (agent identity, both local and cloud sessions; 41 commits carry a `Claude-Session:` trailer, all 2026-09), dependabot[bot] 50. No other humans | `git shortlog -sne HEAD` |

Verdict: qualifies on long-lived, mostly model-written and one person; "large" is borderline (about 68k lines of code, about two thirds of the Go being tests; 1150 commits). The scout's numbers check out (1150 commits; 850/250/50 authors; 415 "Generated with"; 400 + 233 trailers). The scout's "80% marked" is my 84% of all commits or 90% of non-merge, non-bot commits. One caveat: absence of a trailer in 2025 does not prove human authorship (e.g. `9a5049d6` 2025-08-03 "More secret leakage. C'mon, Claude." and `22577073` "Maybe I should have let Claude do this after all." are human-typed).

## What the project is
- Purpose: "GoRead2 is a multi-user RSS reader inspired by Google Reader and [GoRead](https://github.com/madelynnblue/goread)" (`README.md@ed05c73` line 7). Author says in GitHub issue https://github.com/jeffreyp/goread2/issues/9: "One of the main reasons I built this was that I want a specific UI for my iPad." Commercial elements: Stripe subscriptions ("GoRead2 Pro"), a free trial, GDPR export/deletion/retention.
- Architecture (`docs/architecture.md@ed05c73`): one Go binary on App Engine standard (`app.yaml`: `runtime: go126`, `min_instances: 0`, `max_instances: 10`, verified) serving templates, a JSON API and cron jobs; Google Datastore in production and SQLite locally behind a `database.Database` interface; Secret Manager; Stripe; Google OAuth; App Engine Cron to Cloud Tasks (`cron.yaml`, 6 jobs).
- Layout: `main.go`, `internal/{auth,cache,config,database,handlers,middleware,secrets,services,assets}`, `cmd/` (admin CLI and 4 tools), `web/` (templates, `static/js` 5101 lines, Jest tests in `web/tests/`), `ios/` (SwiftUI app for iOS, iPadOS, macOS from one target, fastlane), `test/` (integration, security, helpers, fixtures), `monitoring/` (dashboards, 8 alert policies), `scripts/`, `docs/` (17 guides).
- Delivery: every push to `main` runs `Tests`; success triggers `deploy-staging.yml` (zero-traffic version); `deploy-prod.yml` promotes after a GitHub "production" environment approval, then smoke check, ~15-minute health watch and automatic rollback (`.github/workflows/deploy-prod.yml@ed05c73` lines 70, 105-134).

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `CLAUDE.md` | Build/test commands, doc pointer, commit trailers, beads workflow, session-completion protocol, "no planning docs in repo", CAO roles | 126 lines | 2025-09-21 `c8958791` (29 lines; untracked 2025-09-30 `3eb03dad`); re-added 2026-06-03 `d7134c46` | 2026-11-19 `d9b3e9f1` | Claude (all commits co-authored), maintainer directs | Yes |
| Claude Code project settings | `.claude/settings.json` | Empty hooks object `{"hooks": {}}` | 3 lines | 2026-06-28 `003713ff` | same | Claude (bd doctor fix) | Inert |
| Former agent instructions | `AGENTS.md` (deleted) | beads workflow, `history/` rule, "landing the plane", CAO multi-agent roles | peaked 315 lines | 2025-11-24 `90a77045` | deleted 2026-06-03 `03360dfd` | beads installer + Claude | Replaced by CLAUDE.md |
| Former Copilot instructions | `.github/copilot-instructions.md` (deleted) | A copy of the beads project's own Copilot file ("We dogfood our own tool"), describing beads, not GoRead2 | 132 lines | 2025-11-24 `90a77045` | deleted 2026-06-03 `03360dfd` | beads installer | Dropped |
| Contributor guide (human-facing rules) | `CONTRIBUTING.md` | Writing-style rules, doc map (code area to doc), testing and security rules, bd commands | 245 lines (651 before 2026-11-12) | 2025-08 as `docs/contributing.md`; moved to root 2026-06-03 `c51e5879` | 2026-11-18 `136485aa` | Claude | Yes |
| Docs index | `docs/README.md` + 17 guides in `docs/` | Audience-indexed reference; "Each guide describes the product as it currently is" | 5456 md lines repo-wide (8369 on 2026-11-08) | index 2026-11-09 `794bafd3` | 2026-11 | Claude | Yes, audited twice |
| Issue tracker | `.beads/` (`issues.jsonl`, `config.yaml`, `metadata.json`, `hooks/`, stale `sync_base.jsonl` and `issues.jsonl.bak` from 2026-03-06) | All task tracking; Dolt DB synced via `refs/dolt/data`, `issues.jsonl` "a passive export ... committed to git for visibility" (`CONTRIBUTING.md` line 172) | 404 issues (382 closed, 21 open, 1 in progress); 663 KB | 2025-10-14 `4c45a817` | 2026-12-05 `fb83bb6f` | Claude and maintainer through `bd`; 445 commits touch `issues.jsonl` | Yes |
| GitHub Issues | github.com/jeffreyp/goread2/issues | Used only 2025-08..2025-10 (#1-#22), imported into beads 2025-10-14 (`b92acd38`), mass-closed 2025-10-15 | 22 issues | 2025-08-08 | 2025-10-15 | Maintainer | Abandoned for beads; CONTRIBUTING keeps it for outsiders |
| Pre-commit hook | `.githooks/pre-commit` | beads flush plus golangci-lint | 52 lines | 2026-05-28 | same | Claude | Opt-in (`core.hooksPath`) |
| beads hooks | `.beads/hooks/*` | bd-installed git hooks | 5 files | 2026-03-04 `32e426f5` | 2026-10-11 | bd | Tool-managed |
| CI tests | `.github/workflows/test.yml` | Unit (race, coverage), devlogin, integration tests against Firestore emulator; golangci-lint (two build tags); ESLint + Jest; benchmark regression vs cached baseline (20% threshold) | 281 lines | 2025-08-02 | 2026-12-06 (dependabot) | Claude/maintainer | Yes |
| Docs check | `.github/workflows/docs.yml`, `make docs`, `.markdown-link-check.json`, `scripts/check-docs-style.js` | Link/anchor check and a 275-line doc linter: writing style plus doc-to-code references (paths, make targets, Test names, env vars both ways) | 39 + 275 lines | link check 2026-07-09 `3bd5eaf7`; style/reference script 2026-11-12 `6b839475` | 2026-12-06 | Claude | Yes |
| Benchmark gate | `scripts/check-benchmark-regression.sh` | Fails CI when benchstat shows a significant >20% sec/op regression | 47 lines | 2026-07-06 | same | Claude | Yes |
| Deploy gates | `deploy-staging.yml`, `deploy-prod.yml`, `rollback.yml`, `scripts/smoke-check.sh`, `scripts/post-promote-health-watch.sh` | Staging on every green main; human approval; smoke check; auto-rollback | 147 + 182 + 91 + 132 + 136 lines | 2026-07-03..05 (epic gr-f6v) | 2026-12-03 | Claude | Yes |
| Monitoring | `monitoring/` (2 dashboards, `alert-policies.yaml` with 8 policies, deploy scripts) | Production cost/usage dashboards and alerts | 6 files | 2025-11-19 | 2026-11-08 | Claude | Yes |
| Text audit tool | `scripts/audit_text.py` | Collects user-visible strings into one report | 333 lines | 2026-04-04 `447bafb8` (report `docs/text-audit.md` deleted 2026-10-22 `d2d253de` as stale) | 2026-11 | Claude | Tool yes, report no |
| Dependabot | `.github/dependabot.yml` | Grouped minor/patch updates | n/a | 2026-09-13 `44740be5` | 2026-10-07 (`290ed2ad` grouping) | maintainer/Claude | Yes; 70 PRs |
| Codecov | step in `test.yml` | Coverage upload, PR comment | n/a | 2025 | | bot | Yes (noise on dependabot PRs, e.g. #91) |
| Not present | No ADR/decision folder, no roadmap, no CHANGELOG, no PLAN/TODO/status file ever committed (`git log --all --name-only` grep for plan/todo/roadmap/changelog/adr/decision/status/progress returned nothing), zero `TODO` comments in Go/JS/Swift at HEAD (`git grep -n TODO HEAD -- '*.go' '*.js' '*.swift'`), no PR/issue templates, no review bot other than Codecov | | | | | | |

## How work flows
- Sizing and handout. Work is a beads issue; large work is an epic with dotted children (8 epics; 138 parent-child, 98 blocks, 58 discovered-from, 6 related, 1 supersedes dependency edges in `issues.jsonl@ed05c73`). Children are often ordered by `blocks` edges so "test seams land before the fixes that need them" and the epic says "Work them one per session via bd ready" (gr-u7t0 description). A "decision gate" issue can block a whole epic: gr-87j "Kick off CI/CD pipeline implementation ... All subsequent CI/CD issues are blocked on this one — nothing else in the epic will appear as ready until this is closed." `CLAUDE.md` lines 40-47 gives the loop: `bd ready`, `bd update <id> --claim`, implement/test/document, file discovered work with `discovered-from`, `bd close`, commit `.beads/issues.jsonl` with the code.
- Where work comes from. Three sources: (1) the maintainer's wishes (GitHub issues in 2025, then beads); (2) model-run audits that are filed as a batch of beads: 23 UX ideas from "comprehensive UI review" (`1469dd32`, 2025-10-21), 19 findings from a services code review (`de2cd4be`, 2025-11-15), 9 test-coverage gaps (`960f42ac`, 2026-06-03), 22 GDPR follow-ups (`f8855252`, 2026-10-16), 23 documentation findings (`791906d2`, 2026-11-06), govulncheck findings (`99d3efc9`); (3) bugs found in production logs (the gr-3e1d fix `6daf0ec8` cites "Production logs show every one of the 46 Load More requests in the last three days returned no articles").
- Doing and reviewing. Work goes straight to `main` (only 5 non-dependabot merges in history; the one maintainer PR, https://github.com/jeffreyp/goread2/pull/23, was closed unmerged and its change landed directly). `CLAUDE.md` lines 89-112: "Work is **not done** until `git push` succeeds ... Never say 'ready to push when you are'; push it." There is no code review step for agent commits; the review is CI plus staging plus a human approval of the production promotion. `CONTRIBUTING.md` lines 70-81 describe a fork, PR and "review approval" flow, which is for outside contributors and does not describe how the project is actually run.
- Close-out. Close reasons are substantive (381 close reasons: median 146 characters, 90th percentile 474; 34 are one word: "Closed" 32 times, "Done:" once and, for gr-87j, "test"). Commit subjects carry the bead ID (298 subjects, 409 bodies); from 2026-06 on, 225 commits change `.beads/` together with code, 157 change code only, 105 change only `.beads/`.

Unit of work 1: GDPR deletion retry (gr-u7t0.8)
1. Intent: the maintainer added GDPR export/deletion/retention on 2026-10-16 (`80ce35f1`, `1fb5e3c6`, `715c2286`), then had a model audit those commits; the findings became epic gr-u7t0 with 22 children (`f8855252`, trailer "Claude Fable 5.1").
2. Plan: gr-u7t0.8 has a problem statement ("an active subscriber keeps being charged indefinitely"), a 5-step "Proposed design", acceptance criteria ("a user with a pending deletion cannot sign in; an alertable log line exists and is documented; tests cover the marker, the sign-in block, and the retry"), and `blocks` edges from .1, .2, .3, .23.
3. Agent work: `d258a7b3` (2026-11-09, Claude Sonnet 4.6, 27 files) on branch `wip/gr-u7t0-8-deletion-retry`, with "NOT YET VERIFIED: make test and make lint have not completed successfully in this environment (severe memory constraints ...). Needs to be validated on a higher-memory machine before merging to main."
4. Handoff: `563c8345` "Record gr-u7t0.8 WIP-branch handoff in beads (gr-pkff)"; gr-pkff holds the context, the branch name and "Next steps".
5. Verification in a later session: `bce490a9` (Claude Opus 5.5) "Fix the tests that kept the deletion-retry marker off main (gr-pkff)": two real test failures fixed; "files gr-u7t0.27 for a faster retry cadence", done in `b8300f5f` minutes later.
6. Follow-up: `baa140d5` closes the epic and files gr-s049 for the undeployed alert policy; `94186e70` closes gr-s049. Epic close reason: "All audit follow-ups closed; alert policy 8 deployment tracked in gr-s049".

Unit of work 2: documentation audit (gr-has0, 2026-11-06..12), 23 commits
- `791906d2` files the audit ("Records the findings of an audit of all tracked markdown files against the code"; trailer Claude Opus 5.5). gr-has0.1 is a `decision` issue with a verdict, five problems, a recommended 17-doc taxonomy, size targets per doc ("testing 1383 to about 450 lines ... CONTRIBUTING 651 to about 150"), an alternative, and "If accepted, the taxonomy child tasks proceed. If rejected, close them". Closed by the maintainer: "Accepted: flat docs/ with the audience-indexed 17-doc taxonomy" (`4524f787`).
- Each child names wrong lines against a pinned commit ("Line numbers refer to commit 692a14be"), ends with "Read the doc in full before editing ... and run `make docs`", and is closed with a detailed reason. gr-has0.16 escalated a product question out of the doc work ("This is a commitment to customers, so it is a product decision rather than a documentation fix"), closed as "Not promised; removed 'Priority support'..." (`55682aee`).
- The last child, gr-has0.19, turned the audit's mechanical checks into `scripts/check-docs-style.js` so "other rules drift between audits" stops: "Land this after those beads, or the check fails from day one."

## Findings by problem

### P1 Cannot tell what is done
- What they do: beads is the single status surface. `bd ready` shows unblocked work; epics' children and close reasons show what is done. `.beads/issues.jsonl` is committed "for visibility" (`CONTRIBUTING.md@ed05c73` line 172), so state is readable without running anything: at HEAD 382 closed, 21 open, 1 in progress; open items are the iOS epic (in progress), macOS epic, i18n epic, Android epic (11 P4 items), and 3 business tasks (sales tax, App Store/Stripe link, moving the repo to an LLC org). Production status: monitoring dashboards and 8 alert policies (`monitoring/alert-policies.yaml`, consistent with `docs/monitoring.md` sections 1-8, checked).
- Evidence: issue counts by `jq -r .status .beads/issues.jsonl | sort | uniq -c`; epic close reasons such as gr-has0's "All 23 children closed. Every tracked markdown file ... has been corrected".
- Cost: the export is 663 KB of JSON lines; reading it without `bd` needs `jq`. 253 of the 1150 commits (22%) touch only `.beads/` files (`git log --no-merges --name-only`), among them "bd sync" (42), "bd daemon sync" (15), "Update beads JSONL ..." and "bd: backup" (4) commits; 45 subjects start "Close gr-" (`git log --format=%s | grep -cE '^Close gr-'`).
- Where it breaks: the record of 2025 is not in the tracker. At HEAD, no issue has a `closed_at` before 2026-01 (`jq -r 'select(.closed_at!=null)|.closed_at[0:7]'`), although commit subjects reference 46 distinct `goread2-*` IDs from 2025. See P3. What is "done" for 2025 can only be read from commit messages.
- Problem visible: yes, for history; not for current work.

### P2 A fix keeps coming back
- What they do: regression tests in close reasons (about 40 close reasons mention added tests; 33 to 43 depending on the pattern), a benchmark regression gate (`scripts/check-benchmark-regression.sh`), tests against a real Datastore emulator in CI (`test.yml` lines 42-88), and production-log evidence when a bug returns.
- Evidence of recurrence: the phantom "Load More" button. gr-u1t7 (2026-10-13, "Regression test added"), gr-xqfa (2026-10-14, "gr-u1t7 only handled the full-page case"), gr-3e1d (description; fixed 2026-11-16 in `6daf0ec8`): "Third report of a phantom Load More button (after gr-u1t7 and gr-xqfa). Production logs: all 46 Load More requests in 3 days returned no articles, and in 17 of 20 startups the article list arrived before the unread counts, which disabled the gr-xqfa check and was never re-evaluated". Earlier Load More fixes: `d770f0d3`/`5028d2e1` (2025-08-17), `93b6c5ba` (2025-10-11), `74f57981` (2025-10-14), `c79dfd35` (2025-10-29), `f5bfb86e` (2026-10-13, the gr-u1t7 fix), `fa6e5d58` (2026-10-13), `6daf0ec8` (2026-11-16): at least 8 commits over 15 months. Unread counts: about 17 "fix/debug unread count" commits in 2025-08..2025-09. Most fix-touched files: `internal/database/datastore.go` 41, `web/static/js/app.js` 40, `internal/database/schema.go` 30, `internal/services/feed_service.go` 29 (fix-commit file counts via `git log -i -E --grep='^fix' --name-only`). Two reverts: `fdb71372` (2025-11-21, cron background jobs) and `21dafb03` (2025-12-24, unread/total count display gr-84).
- What changed after gr-3e1d: the fix now has its own Jest file `web/tests/load-more.test.js` "run against the real `GoReadApp` methods" (`docs/testing.md@ed05c73` line 193).
- Where it breaks: each fix covered the case reported; the race between two parallel startup fetches was only found from production logs. Inferred: unit tests with mocked fetch ordering did not expose ordering bugs.
- Problem visible: yes, explicitly named "Third report" in the tracker.

### P3 Deferred things vanish
- What they do: one tracker for everything. `CLAUDE.md` line 38: "Do NOT use markdown TODOs, TodoWrite, TaskCreate, or other tracking methods." Discovered work is linked with `discovered-from` (58 edges; 54 closed, 4 open). Docs may not hold TODOs ("Do not use a doc as a TODO list", `CONTRIBUTING.md` line 96). There are zero `TODO` comments in code at HEAD. Deferred items get an explicit decision when closed: 19 close reasons decline the work (won't do, will not fix, superseded, not needed, not implemented or similar) and 20 more say it was already done (e.g. gr-74 "Won't fix — the app is intentionally minimal and targets RSS power users", gr-83 "Won't do: feed folders/grouping is not planned", gr-o082 "Won't do for now. The LLC doesn't own the code yet"). A doc-only audit filed code bugs it found instead of fixing them in scope: "Filed gr-9lex, gr-vci8, gr-kj4l for real code/workflow bugs found along the way ... rather than fixing them here" (`637400c6`).
- Evidence that it works: the 23-item UX brainstorm of 2025-10-21 was triaged item by item in 2026-06 and 2026-11 (gr-68..gr-83 close reasons); the P4 Android epic has stayed visible and open since 2026-06-30.
- Where it breaks: (1) Tool churn deleted history. On 2025-11-28 a `bd-doctor-hydrate` step wrote 86 deletion records "Hydrated from git history" (`.beads/deletions.jsonl` before `77209df8`); a later `bd init` re-initialisation on 2026-03-06 dropped 21 tombstoned records (`acc7c620` 132 rows to `0b874cd1` 111 rows), including closed work such as gr-0qk (closed by `88e9720f`) and the reverted feature gr-84. Inferred: closed 2025 work no longer exists in the tracker, only in commit messages. (2) IDs inside descriptions go stale: gr-87j refers to "gr-hoak (iOS) and gr-hoal (Android)", which do not exist at HEAD; commit `3f9638a5` names them gr-ezwq and gr-i90t. (3) beads "memories" (`bd remember`, `CLAUDE.md` line 59) live only in the Dolt DB, not in git.
- Problem visible: yes (record loss in the tracker itself); not visible as forgotten product work.

### P4 The instructions keep growing
- What they do: one agent file, `CLAUDE.md`, periodically deduplicated and trimmed; human-facing rules moved out to `CONTRIBUTING.md`; mechanical rules moved into a linter.
- Evidence (sizes in "Instruction files in detail"): the file oscillated 112 to 199 to 126 lines. Growth came mostly from tool installers, not the maintainer: `bd init` appended a second copy of the beads section to AGENTS.md (`32e426f5`, 202 to 315 lines) and later "Commit beads integration block auto-appended to CLAUDE.md by bd init" (`003713ff`, 135 to 184). Each was removed by a dedup commit: `d7134c46` ("Deduplicates the beads section (appeared twice in AGENTS.md)") and `20f61434` ("The plugin-inserted 'Beads Issue Tracker' and 'Session Completion' blocks repeated the hand-written sections above them almost verbatim", -53 lines). The doc audit then moved the writing rules and doc map to CONTRIBUTING ("human contributors have no reason to read CLAUDE.md", gr-has0.7 close reason; `f2cd0f22`, CLAUDE.md 173 to 126) and enforced them with `scripts/check-docs-style.js`.
- Cost: about 6 commits of instruction maintenance; a 132-line Copilot file that described a different project lived 6 months unnoticed.
- Where it breaks: instructions that are no longer exercised stay: the CAO multi-agent section (`CLAUDE.md` lines 118-126) has no trace of use after the day it was written (only `9b04958c` and `18749dd4`, 2026-01-19, mention it). Hidden instruction layer: bd memories (gr-has0.17 found "Stale bd memory: `datastore-emulator-runs-locally-on-this-machine-if` tells agents to start the emulator directly with gcloud, which this file forbids").
- Problem visible: yes, and corrected each time.

### P5 Cannot tell which part a change belongs to
- What they do: a doc map that routes code areas to docs ("When touching… | Read/update…", `CONTRIBUTING.md@ed05c73` lines 109-133, 19 rows, e.g. "`internal/auth/`, OAuth flow, sessions | `docs/authentication.md`"), added to CLAUDE.md first (`8dfc76ed`, 2026-06-03) and moved to CONTRIBUTING in 2026-11. `docs/architecture.md` (added 2026-11-09 `de685e21`) gives packages and the data model. Security boundaries as rules: "Filter every database query by the authenticated user's ID; there is no other isolation between accounts" (`CONTRIBUTING.md` line 163).
- Evidence the map is checked: I verified 6 mapped paths exist (`internal/services/user_data_service.go`, `retention_service.go`, `internal/handlers/account_handler.go`, etc.) and `RequireAuth`/`RequireAdmin` exist in `internal/auth/middleware.go` lines 71 and 126; the doc linter checks backticked paths in docs (not in CLAUDE.md).
- Where it breaks: thin. The map is about docs, not about where a fix belongs; the Load More recurrence (P2) moved between server cursor logic (gr-u1t7) and client logic (gr-xqfa, gr-3e1d).

### P6 Decisions do not persist
- What they do: decisions go in a commit message or a bd issue, explicitly not in docs: "Documentation describes the current state of the product, not its history. Do not use a doc as a TODO list or a record of past decisions. Record decisions in a commit message or a bd issue, not in `docs/`." (`CONTRIBUTING.md` line 96). beads has a `decision` issue type (3 at HEAD: gr-has0.1, gr-has0.16, gr-u7t0.22), each with options and a one-line recorded outcome, e.g. gr-u7t0.22: "Decided: expiring tombstone (24 months) for retention deletions; permanent for self-requested; never shortened; expired ones purged monthly." Won't-do closures record product scope (P3). Commit bodies carry rationale, e.g. `0de8d882` "Document naming decision: promoted versions keep staging-<sha> name ... Confirmed with Jeffrey after the first live promotion succeeded".
- Evidence that a decision persisted: the staging-name decision was removed from `docs/deployment.md` as "history narration" in the audit (gr-has0.5), but five months later `90ed85e1` (2026-12-03) changed only the displayed version and kept the version ID "since deploy-staging.yml's cleanup filter and deploy-prod.yml/rollback.yml still key off the staging-<sha> prefix": the decision held because the code depends on it.
- Where it breaks: decisions in commit messages are not discoverable except by `git log` search; the tracker lost 2025 records (P3); one decision rationale remains in a doc against the rule ("Xcode Cloud's managed signing was rejected because its configuration lives in the App Store Connect UI", `docs/apple-releases.md` line 38). The decision gate gr-87j was closed with the reason "test".
- Problem visible: no clear case of a settled question reopened was found.

### P7 The product drifts from the intent
- What they do: intent is held by the maintainer and expressed as issues and won't-do closures, not as a written vision. GitHub issues of 2025 are one-line wishes ("Currently only Google is supported. We should add others.", https://github.com/jeffreyp/goread2/issues/12). Model-proposed features are pruned: of the 23 "UX improvement beads from comprehensive UI review" (`1469dd32`), at HEAD at least 11 are closed as won't do or superseded (gr-69, 70, 71, 72, 74, 76, 77, 78, 80, 81, 83), with reasons such as "speculative UX backlog item from comprehensive UI review (1469dd3), no specific user need identified" (gr-81).
- A product claim checked against reality: gr-has0.16 found the UI advertised "Priority support" with no process behind it and removed it (`55682aee`). The privacy policy was rewritten to "match actual data handling" (`ee33efd7`, `8184a7ae`).
- Where it breaks: no document says what GoRead2 is for beyond README line 7; intent lives in the maintainer's head and in close reasons. Inferred: this works because one person decides everything and closes items personally (167 of 224 assigned issues are assigned to the maintainer).

### P8 Documents drift from the code
- What they do: (1) rule to update the mapped doc "in the same commit" (`CLAUDE.md` line 25; `CONTRIBUTING.md` line 111), also written into epic gr-87j as a "DOCUMENTATION POLICY"; (2) two full audits: 2026-07-08 (`637400c6` "A month of CI/CD, deployment, security, and frontend work had left the docs stale in dozens of places: wrong cookie names, removed UI elements still documented, nonexistent CLI commands and env vars, stale coverage numbers...") and 2026-11-06 (gr-has0); (3) mechanical enforcement in CI since 2026-07-09 (links) and 2026-11-12 (style and doc-to-code references, `scripts/check-docs-style.js` header lines 6-19); (4) rules that remove drift-prone content: no line numbers ("Refer to code by file and function ... not by line number, which goes stale"), no dates, no copied figures ("Check current sizes with `ls -la ...`; this doc doesn't keep its own copy of them", `CONTRIBUTING.md` line 145).
- Evidence of the problem: the 2026-11 audit found model-written docs with invented content: "Removed 11 fictional test function names and their illustrative-but-nonexistent code blocks" (gr-has0.6), "`helpers.SetupTestDB`, `CreateAuthenticatedSession`, and `MakeAuthenticatedRequest` do not exist" (gr-has0.7), "API response shapes that do not match the handlers, invented commands and variables, stale cost figures, and contradictions between docs" (gr-has0). `docs/testing.md` was 1383 lines. Also `c96a4d54` "Fix false claim that minified frontend assets are checked into the repo". Total Markdown fell from 8369 lines (2026-11-08) to 5413 (2026-11-14).
- My spot checks at HEAD: `make` targets named in CLAUDE.md exist and `make all` runs `test-quick` (Makefile line 4) as stated; 8 alert policies match the docs; `max_instances: 10` matches architecture.md; `NewMockHTTPClient` exists. Two drifts found: (a) `CLAUDE.md` line 116 says planning docs go "in `history/` which is gitignored", but no tracked `.gitignore` has ever contained `history` (`git log --all -G'history/' -- '.gitignore' '**/.gitignore'` is empty; Inferred: it may be in a local `.git/info/exclude`); CLAUDE.md is not covered by the doc linter (`DOC_FILES` in `scripts/check-docs-style.js` lines 30-37). (b) `docs/testing.md` line 193 says Jest has "161 tests total", last updated 2026-11-16 (`6daf0ec8`); `b2c4353f` (2026-11-25) added tests to `accessibility.test.js` without touching testing.md; a crude count (`grep -cE '^\s*(test|it)\('`) rose from 153 to 165 between those commits, so the figure is probably stale by about 12. This is the kind of copied figure the audit removed elsewhere.
- Cost: 91 commits whose subjects concern docs, staleness or README; two audit waves of 10+ and 23 commits.
- Problem visible: yes, repeatedly, and the remedy evolved from audits to a linter.

### P9 Work is badly sized or handed out
- What they do: epics with dotted children; `blocks` ordering; a "decision gate" issue that keeps an epic out of `bd ready` until the human closes it (gr-87j); "Work them one per session via bd ready" (gr-u7t0); "Pass the issue ID between agents; they fetch details via `bd show <id>`" (`CLAUDE.md` line 126); 110 issues have `work_type: mutex` (Inferred: a beads field for exclusive claims). Handoff across sessions through an issue when a session cannot finish (gr-pkff, unit 1) and "Update beads state: unclaim gr-e8b5 at session pause" (`7ae38aea`).
- Evidence of scoping discipline: gr-87j's "SCOPE NOTE" splits mobile CI out of the backend epic "so native app release pipelines aren't lost in the backend CI/CD sequencing" (`3f9638a5`).
- Where it breaks: the multi-agent (CAO) supervisor/developer/reviewer setup is documented but unevidenced (P4). Sessions on a weak machine could not run the gates (gr-pkff: "~1GB RAM ... every attempt thrashed swap"); gr-has0.7's close reason also says "make lint and make test could not complete on this box".

### P10 Cannot trust the output
- What they do: gates, not line-by-line review. Local: "Run `make test` and `make lint` after any Go changes before committing" (`CLAUDE.md` line 19), optional pre-commit lint hook. CI: race-enabled unit tests, devlogin tests, integration tests, Datastore-emulator tests, golangci-lint, ESLint, Jest, benchmark regression, doc linter. Deploy: automatic staging, human approval in a GitHub environment ("pauses here for human approval", `deploy-prod.yml` line 70), smoke check, 15-minute health watch, automatic rollback. Audits by a model of the model's own recent commits (GDPR, docs, services review, test coverage, UX). Honest status in commits: 8 commit bodies say tests could not be run or are unverified, e.g. `d258a7b3` "NOT YET VERIFIED", kept off `main` on a WIP branch.
- Evidence that unreviewed output was wrong: secrets leaked by the model in 2025 ("More secret leakage. C'mon, Claude.", `9a5049d6`; `0ad8f34d` "SECURITY: Remove foo.env from repository"); fictional docs (P8); security findings filed in 2025-10 (goread2-45..57, e.g. "CRITICAL: TLS Certificate Verification Disabled in Production") and fixed (`270cbc01`, `54b0e24b`); stored XSS and IDOR fixed 2026-09-30 (`f6d34ad9`).
- Where it breaks: no second reader for agent commits on `main`; CONTRIBUTING's "review approval" applies only to outside PRs (and there are none). The production approval gate is the human checkpoint.

### P11 Overwhelm over time
- What they do: a short loop for each session (`bd ready`, claim, close, push; "Run `bd prime` after compaction or at the start of a new session to reload full workflow context", `CLAUDE.md` line 38); batches of findings turned into epics that are worked down over days; a "Session Completion Protocol" that ends with filing remaining work and pushing.
- Evidence: activity comes in bursts (2026-01..04: 17, 18, 16, 7 commits; 2026-06..07: 93, 122; 2026-10..11: 104, 105) and the tracker carries state across the gaps; e.g. the UX brainstorm of 2025-10 was triaged 8 months later. Epics close with summary reasons a returning human can read.
- Cost: beads tooling maintenance itself: about 25 commits titled "bd doctor", "bd init", Dolt migration, hook upgrades, merge-driver removal (`1c8711d6` "Remove broken bd JSONL merge driver config"), "Migrate local Dolt db to remote schema (v32 -> v53)" (`748876d8`); 253 commits that touch only `.beads/` (P1).

### P12 Document sprawl
- What they do: early sprawl at the root (`ADMIN_GUIDE.md`, `ADMIN_QUICK_START.md`, `README_TESTING.md`, `SETUP.md`, `STRIPE_SETUP.md`, `GITHUB_SETUP.md`, `GITHUB_INTERFACE_ISSUE.md`, `SECURITY.md`, `TESTING.md`) was consolidated into `docs/` (`9c17a1b7` 2025-08-17 "Reorganize documentation into sensible structure"; `2c7ececd` 2025-10-04 "Consolidate and standardize documentation structure"; deletions `4526b51f`, `bcb4447f`, `b856a4d9`, `3f52af9f`). Planning documents are banned from the repo ("Do NOT create planning or design documents (PLAN.md, DESIGN.md, ARCHITECTURE.md, etc.) in the repo root", `CLAUDE.md` line 116). The 2026-11 taxonomy decision fixed the set at 17 audience-indexed docs, merged `caching.md` into `performance.md`, retired `feature-flags.md`, `web/tests/README.md`, `.beads/README.md`, and set a template ("Each guide opens with a one-paragraph summary and a table of contents, and ends with Related Documentation", `docs/README.md` line 50).
- Evidence: 22 Markdown files at HEAD (excluding vendor); Markdown files added peaked in 2025-08 (14) and 2025-09 (9); since 2026-07 only 6 new md files: `docs/ios.md` (2026-07), `docs/apple-releases.md` (2026-11-06, gr-ir9w) and 4 created by the taxonomy decision (`docs/README.md`, `architecture.md`, `configuration.md`, `privacy.md`).
- Leftovers: `.beads/sync_base.jsonl` and `.beads/issues.jsonl.bak` (stale since 2026-03-06) are still tracked.

### Other: agent-tool churn as a management cost
- The tracker itself changed format six times: GitHub Issues (2025-08), beads `issues.jsonl` (2025-10-14), `beads.jsonl` (2025-10-31 `fe2b07f4`), back to `issues.jsonl` (2025-11-24 `fb738b8d`), sync branch plus inline tombstones (2025-12-16 `77209df8`), Dolt backend (2026-03-04 `d2cfbb10`), embedded Dolt v1.0.3 (2026-04-27 `dcb9ee43`), remote schema v53 (2026-09-07 `748876d8`). ID prefix changed `goread2-` to `gr-` (2025-12-16 `fa8c6a54`). Each change cost commits and, once, data (P3).

No evidence found for: none of P1-P12 entirely lacks evidence; P5 evidence is thin.

## Intent and status: the hypothesis
Partly found, in a narrower form than the hypothesis. There is no written list of high-level wishes for the product. What the repository does repeatedly is: pick a body of recent work or a standard (GDPR obligations, the writing rules, the code itself, accessibility/UX, test coverage), have a model audit the product against it, file every gap as a beads issue under one epic (with `decision` children where the human must choose), work the children down, and close the epic with a summary. The epic and its children are the checklist that shows where things stand (`bd show <epic>`; the committed export). Instances: UX review (`1469dd32`, 23 items, 2025-10), services code review (`de2cd4be`, 19 items, 2025-11), test audit (`960f42ac`, 9 items, 2026-06), GDPR audit (gr-u7t0, 22+ items, 2026-10-16 to 11-08), documentation audit (gr-has0, 23 items, 2026-11-06 to 11-12).
How well it worked: the GDPR and docs audits closed fully within 3 weeks and 1 week; the docs audit cut Markdown by 35% and produced a permanent check (gr-has0.19), which is the step from checklist to gate. The UX review worked poorly: a model-generated wish list that the owner mostly rejected months later (P7). The checklist is one-off: there is no standing list of intents re-checked over time, and the tracker lost its 2025 records (P3).

## Instruction files in detail
| Date | Commit | File | Lines | Change |
|---|---|---|---|---|
| 2025-09-21 | `c8958791` | CLAUDE.md | 29 | First version: "Begin each request by first planning its implementation, showing a todo list, and confirming the approach"; "Debugging statements should be used as a last resort to minimize unnecessary production deployments"; build/test/lint before commit |
| 2025-09-30 | `953320ab` | CLAUDE.md | 33 | Makefile pointer |
| 2025-09-30 | `3eb03dad` | CLAUDE.md | 0 | Untracked: "CLAUDE.md is a local development file that should not be shared. It will remain in .git/info/exclude" |
| 2025-11-24 | `90a77045` | AGENTS.md / copilot-instructions.md | 134 / 132 | beads installer docs; Copilot file is beads' own |
| 2025-12-27 | `3c92f04a` | AGENTS.md | 160 | |
| 2026-01-19 | `9b04958c` | AGENTS.md | 202 | CAO multi-agent roles (gr-886) |
| 2026-03-04 | `32e426f5` | AGENTS.md | 315 | `bd init` appended a duplicate beads section (+113) |
| 2026-06-03 | `d7134c46` | CLAUDE.md | 112 | "converted from AGENTS.md": dedup, stale commands fixed, Copilot/MCP sections removed, project context added |
| 2026-06-03 | `03360dfd` | AGENTS.md, copilot | 0 | "This project uses Claude Code exclusively" |
| 2026-06-03 | `8dfc76ed` | CLAUDE.md | 135 | feature-area to doc map |
| 2026-06-28 | `003713ff` | CLAUDE.md | 184 | beads block auto-appended by `bd init` committed |
| 2026-07-08 | `4df58524` | CLAUDE.md | 195 | writing-style rules |
| 2026-07-09/16 | `3bd5eaf7`, `25f203f0` | CLAUDE.md | 196-199 | `make docs`, iOS guide row |
| 2026-09-13 | `20f61434` | CLAUDE.md | 155 | dedup of plugin-inserted blocks |
| 2026-10-25/31 | `71841d9d`, `4e40ab37` | CLAUDE.md | 156-159 | `make dev-login`, `make test-datastore` |
| 2026-11-09 | `997f09cd` etc. | CLAUDE.md | 161-173 | audit fixes: trailer rule says "the current model", doc-map rows |
| 2026-11-12 | `f2cd0f22` | CLAUDE.md | 126 | writing rules and doc map moved to CONTRIBUTING.md |
| 2026-11-19 | `d9b3e9f1` | CLAUDE.md | 126 | Firestore emulator in Datastore mode |
Structure at HEAD: project one-liner; Build/Test/Lint (commands plus emulator rule); Documentation Conventions (one paragraph pointing to CONTRIBUTING); Commit Conventions (two trailers); beads workflow, commands, types, priorities, rules; Session Completion Protocol; Ephemeral Planning Documents; Multi-Agent Orchestration (CAO). Layering: CLAUDE.md (agent-only workflow) points to CONTRIBUTING.md (rules for humans and agents) which points to the mapped doc per code area; mechanical rules live in `scripts/check-docs-style.js`; bd memories are an invisible fourth layer. It is kept small by deduplicating installer-appended blocks and by moving anything humans also need out of it. The beads section (lines 36-87, about 40% of the file) is tool boilerplate. The CLAUDE.md file explicitly exempts itself from the human writing rules ("this file is instructions for coding agents and addresses its reader directly, so it does not follow them itself", line 25).

## What the human reads and what is trusted
- Reads: the beads issues the agent files, especially `decision` issues, which are written for a human choice (gr-has0.1 ends "If accepted ... If rejected ..."), and items flagged for a human (gr-ao18: "A human should decide whether to trim, move to history/, or keep each of these as-is"). The maintainer closes most epics and decisions personally (`4524f787`, `baa140d5`). The production promotion requires the maintainer's approval in GitHub (`deploy-prod.yml` line 70; `384b2e6f` "Create 'production' GitHub environment with required-reviewer approval gate"). Commit `0de8d882` records a confirmation by the maintainer.
- Trusted: agent commits to `main` with CI and staging as gates; doc conformance to the linter; dependency updates (dependabot PRs merged with no reviews, e.g. #90, #92, #93).
- Not trusted without proof: agent claims that tests pass when they could not run (kept on a WIP branch, gr-pkff); docs (audited and then linted, because they contained invented content).
- Inferred: the human's reading is concentrated on decisions and on production behaviour (logs cited in gr-3e1d), not on diffs.

## How practices changed over time
- 2025-07-27: initial commit authored by Claude Code; no instructions in repo.
- 2025-08: 22 "add debugging" commits deployed to production to debug (e.g. `91899d75`..`69d63ac3`); human fixes model's secret leaks (`9a5049d6`..`22577073`). GitHub Issues used for wishes (#1-#22).
- 2025-08-17: root Markdown sprawl consolidated into `docs/` (`9c17a1b7`).
- 2025-09-21: first CLAUDE.md with plan-first, test-before-commit and debug-as-last-resort rules; 2025-09-30 untracked (local only).
- 2025-10-14: beads adopted; GitHub issues imported (`b92acd38`) and closed 2025-10-15; model audits start being filed as beads (security, UX, code review).
- 2025-11 to 2025-12: beads format churn, deletion hydration, dedup; AGENTS.md and a Copilot file from the beads installer.
- 2026-01-19: CAO multi-agent roles documented (no later evidence of use).
- 2026-03-04: beads moved to Dolt; `bd init` re-init drops tombstoned records.
- 2026-06-03: switch to Claude Code only: AGENTS.md and Copilot file deleted, CLAUDE.md re-created and tracked; two-trailer rule; doc map.
- 2026-07-03..07: CI/CD epic gr-f6v: staging, approval gate, smoke check, auto-rollback, benchmarks; "doc-per-commit" policy.
- 2026-07-08..12: first doc-drift audit; writing rules; link check in CI (`3bd5eaf7`).
- 2026-10-16..11-08: GDPR audit epic.
- 2026-11-06..12: documentation audit; taxonomy decision; rules moved to CONTRIBUTING; doc linter with doc-to-code references.

## Tried and abandoned
- GitHub Issues as the tracker: 2025-08-08 to 2025-10-15; replaced by beads; reason inferred: an agent-operable CLI tracker in the repo (`f40a73ac` "Update documentation with Beads issue tracking guide"). GitHub issues remain only for outside reporters (`CONTRIBUTING.md` line 218).
- Tracked CLAUDE.md, then local-only CLAUDE.md: tracked 2025-09-21, untracked 2025-09-30 ("should not be shared", `3eb03dad`), re-tracked 2026-06-03 (`d7134c46`).
- AGENTS.md and `.github/copilot-instructions.md`: 2025-11-24 to 2026-06-03; replaced by CLAUDE.md; stated reason "This project uses Claude Code exclusively" (`03360dfd`). The Copilot file described beads, not GoRead2, the whole time.
- "Plan first, show a todo list, confirm the approach" rule: in CLAUDE.md 2025-09-21; absent from every tracked version since 2026-06-03. Replaced by beads issues with designs and acceptance criteria. Inferred, no stated reason.
- Debug-by-deploy: 22 debug-logging commits in 2025-08, 2 in 2025-09, none later; replaced by the debug-as-last-resort rule (2025-09-21), then local `make dev-login` (2026-10-25 `71841d9d`), emulator tests and staging (2026-07). Inferred causation.
- beads formats: `beads.jsonl` filename (2025-10-31 to 2025-11-24), `deletions.jsonl` (to 2025-12-16, "migrated to inline tombstones"), `interactions.jsonl` (removed 2026-03-04/06), bd JSONL merge driver (removed 2026-07-25 `1c8711d6`, "broken").
- Committed generated artefacts: `node_modules`, `venv`, binaries, coverage reports, minified assets removed 2025-09-30 to 2026-10-09.
- A stored "text audit" report (`docs/text-audit.md`, 2026-04-04 to 2026-10-22, "Remove the stale user-facing text audit report"); the generating script stayed, the report did not: reports that go stale are regenerated on demand instead.
- Decision narration in docs: allowed until 2026-07 (`0de8d882` documented a naming decision in docs/deployment.md), then banned and removed (gr-ao18 `d091ed2f`, gr-has0.5 `84da97e1`).

## Claims versus evidence
- Author says (CLAUDE.md line 47): "`.beads/issues.jsonl` should always be committed with the related code changes." Backed partly: since 2026-06, 225 commits change both, 157 change code only.
- Author says (CLAUDE.md line 116): planning docs go in `history/` "which is gitignored". Not backed by any tracked `.gitignore` (P8).
- Author says (CONTRIBUTING lines 70-81): PRs with "review approval" are a merge requirement. Not how the maintainer works; all work goes to `main` directly.
- Author says (CONTRIBUTING line 96): no decisions in docs. Mostly backed after two clean-ups; one remains in `docs/apple-releases.md` line 38.
- Author says (CLAUDE.md lines 118-126): multi-agent CAO roles. No evidence of use beyond the documenting commit.
- Author says (`docs/README.md` line 3): "Each guide describes the product as it currently is." Backed by the linter for references and env vars; figures such as Jest test counts can still drift (P8).
- Author says (CLAUDE.md lines 29-34): every commit ends with two trailers. Backed: 62 of 62 since the rule was corrected on 2026-11-09.

## Costs, limits, and what does not transfer
- Suits: one owner who decides everything, a modest product with production users and money involved (Stripe, GDPR), and a single agent vendor. Direct-to-main plus strong CI and a human production gate is cheap for one person.
- Costs: 22% of commits (253 of 1150) touch only the tracker's `.beads/` files; beads upgrades and migrations repeatedly needed repair commits and once lost closed records. Audits are periodic, and drift builds up between them (the 2026-07 audit found "dozens of places").
- Does not transfer: direct pushes without review would not suit a team; the CAO section suggests interest in multi-agent work but no practice to copy. The "decision" issue and "decision gate" patterns transfer well. The doc linter that checks doc-to-code references (paths, make targets, test names, env vars both ways) transfers to any repository with a docs folder.

## Notable excerpts
- `CLAUDE.md@ed05c73` line 112: "Never stop before pushing, since that leaves work stranded locally. Never say \"ready to push when you are\"; push it."
- `CLAUDE.md@ed05c73` line 38: "This project uses **bd (beads)** for ALL issue tracking. Do NOT use markdown TODOs, TodoWrite, TaskCreate, or other tracking methods."
- `CONTRIBUTING.md@ed05c73` line 96: "Documentation describes the current state of the product, not its history. Do not use a doc as a TODO list or a record of past decisions. Record decisions in a commit message or a bd issue, not in `docs/`."
- `CONTRIBUTING.md@ed05c73` line 100: "Refer to code by file and function or type ... not by line number, which goes stale."
- gr-87j description: "Decision gate for beginning CI/CD pipeline work ... nothing else in the epic will appear as ready until this is closed."
- gr-has0.19 description: "The audit found no em dashes and almost no \"you/your\", which suggests that prior sweeps held, but other rules drift between audits."
- gr-3e1d description: "Third report of a phantom Load More button (after gr-u1t7 and gr-xqfa)."
- `d258a7b3` body: "NOT YET VERIFIED: make test and make lint have not completed successfully in this environment ... Needs to be validated on a higher-memory machine before merging to main."
- `20f61434`: "The plugin-inserted \"Beads Issue Tracker\" and \"Session Completion\" blocks repeated the hand-written sections above them almost verbatim."
- `c8958791` CLAUDE.md (2025-09-21): "Begin each request by first planning its implementation, showing a todo list, and confirming the approach."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| All tracking in beads, export committed for visibility | P1, P3, P11 | 2025-10-14 | In use | `4c45a817`; `CLAUDE.md` l.36-87; `CONTRIBUTING.md` l.172 |
| No TODO lists in markdown or code; discovered work linked `discovered-from` | P3 | 2025-11 (AGENTS.md), 2026-06 (CLAUDE.md) | In use (0 TODO comments) | `CLAUDE.md` l.38, l.45 |
| Model audit filed as an epic of beads, worked down, closed with summary | P1, P7, P8, P10 | 2025-10-21 | In use | `1469dd32`, `f8855252`, `791906d2` |
| `decision` issue type with options and recorded outcome | P6, P7 | 2026-10-16 | In use (3) | gr-u7t0.22, gr-has0.1, gr-has0.16 |
| Decision-gate issue blocking an epic | P9, P11 | 2026-06/07 | Used once | gr-87j, `3f9638a5` |
| Decisions in commits/issues, never in docs | P6, P8 | 2026-07-08 | In use, one exception | `CONTRIBUTING.md` l.96; `docs/apple-releases.md` l.38 |
| Explicit won't-do closures with reasons | P3, P7 | 2026-06 | In use (19) | gr-74, gr-81, gr-83 |
| Code-area to doc map, update doc in same commit | P5, P8 | 2026-06-03 | In use (moved to CONTRIBUTING) | `8dfc76ed`; `CONTRIBUTING.md` l.109-133 |
| Periodic full doc audit | P8, P12 | 2026-07-08 | In use (2 so far) | `637400c6`; gr-has0 |
| Doc linter: style plus doc-to-code references in CI | P8, P4 | 2026-07-09 (links), 2026-11-12 (refs) | In use | `3bd5eaf7`; `6b839475`; `scripts/check-docs-style.js` |
| Single agent file; dedupe installer-appended blocks; move human rules out | P4 | 2026-06-03 | In use | `d7134c46`, `20f61434`, `f2cd0f22` |
| Mandatory model + maintainer co-author trailers | P10 | 2026-06-03 | In use (100% since 2026-11-09) | `CLAUDE.md` l.27-34 |
| Session completion protocol: file remaining work, gates, push | P3, P9, P11 | 2025-11 (AGENTS.md "Landing the Plane") | In use | `CLAUDE.md` l.89-112 |
| WIP branch plus handoff issue when gates cannot run | P9, P10 | 2026-11-09 | Used once | `d258a7b3`, gr-pkff, `bce490a9` |
| CI gates incl. emulator tests and benchmark regression | P2, P10 | 2025-08 / 2026-07 | In use | `.github/workflows/test.yml` |
| Staging on every green main, human-approved promotion, smoke check, auto-rollback | P10 | 2026-07-03..05 | In use | `deploy-prod.yml` l.70-134 |
| No planning docs in repo (`history/`) | P12 | 2025-11 | Rule in use; ignore entry missing | `CLAUDE.md` l.114-116 |
| CAO supervisor/developer/reviewer roles | P9 | 2026-01-19 | Documented, unused | `9b04958c`; `CLAUDE.md` l.118-126 |
| GitHub Issues as tracker | P1, P3 | 2025-08-08 | Abandoned 2025-10-15 | issues #1-#22 |
| AGENTS.md + Copilot instructions | P4 | 2025-11-24 | Abandoned 2026-06-03 | `03360dfd` |
| Plan-first, todo list, confirm approach (CLAUDE.md rule) | P9, P10 | 2025-09-21 | Dropped | `c8958791` |

## Open questions and thin evidence
- The beads Dolt database (`refs/dolt/data`) and bd memories are not readable with git; the export at HEAD is my only view of the tracker, and it lacks 2025 records. Whether the Dolt history keeps them is unknown.
- How much of the maintainer's own review happens (reading diffs locally) cannot be seen; the repository shows only gates and decisions.
- Which commits came from cloud versus local sessions is only partly marked (`Claude-Session:` trailer on 41 commits in 2026-09).
- Whether `history/` exists locally with planning documents (CLAUDE.md implies yes) cannot be verified.
- The Jest count drift is from a crude grep, not a test run.
- Who runs the audits (which model, prompted how) is visible only from trailers; the audit prompts are not in the repository.
