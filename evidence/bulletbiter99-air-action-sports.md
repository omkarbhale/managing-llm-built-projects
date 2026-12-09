# bulletbiter99/air-action-sports

A booking, waiver, staff and accounting system for a small airsoft-event business (React/Vite front end served by one Cloudflare Worker with D1, R2, Stripe and Resend), built almost entirely by Claude Code sessions steered by one owner-operator.

## Studied

- URL: https://github.com/bulletbiter99/air-action-sports
- HEAD studied: `f674074` (2026-11-10, "Merge pull request #430 from bulletbiter99/workers-dev-off"). Full clone (repo size 44,680 KB per `gh-axi api repos/bulletbiter99/air-action-sports --jq .size`).
- Date of study: 2026-12-09.
- Sources: full git history (842 commits); every management file at HEAD read in whole or in part; line-count series of `CLAUDE.md`, `HANDOFF.md`, `docs/next-session.md` across every commit that touched them; deleted/renamed file logs; grep checks of doc claims against code.
- GitHub: 0 issues exist (`gh-axi issue list --state all` returns count 0). 431 pull requests listed (`gh-axi pr list --state all --limit 500`); metadata (body length, "Generated with" footer, use of the template's "Acceptance checklist", base branch) pulled in bulk for 391 of them (the remaining ~40 were lost to output truncation of the bulk API call); full bodies read for #12, #55, #379, #428; comment authors checked on #55, #379, #427 (only `cloudflare-workers-and-pages[bot]`). Labels listed (10; only `capture-baselines` is custom).
- Assignment notes from a scouting pass were treated as leads; differences are noted below (CLAUDE.md peaked at 1,734 lines, not "about 1,585": 1,585 was the deletion count of the split commit).

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 966 tracked files; 89,110 lines `.js` (455 files) + 45,653 lines `.jsx` (202 files) + 8,369 lines SQL (130 files, 80 migrations) + 6,253 CSS; 315 `*.test.js` files under `tests/`; 16,624 lines of markdown in 78 `.md` files | `git ls-files \| wc -l`; `git ls-files -z -- '*.js' \| xargs -0 cat \| wc -l` etc.; `git ls-files tests \| grep -c '\.test\.js'` |
| Long-lived | First commit 2026-04-03 (`61b2464`), last 2026-11-10/11. Commits per month: Apr 57, May 438, Jun 192, Jul 144, Aug 0, Sep 0, Oct 0, Nov 11. Active days: Apr 13, May 11, Jun 15, Jul 9, Nov 2 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 473 of 558 non-merge commits (85%) carry a `Co-Authored-By: Claude ...` trailer. The 85 without: 13 `github-actions[bot]` baseline captures and ~70 squash-merged PR commits whose bodies dropped the trailer (same agent style; e.g. the whole M1 batch #7–#13). 16 commit bodies and 329 of the 391 sampled PR bodies carry "Generated with Claude Code" (May 162/189, Jun 96/124, Jul 66/72, Nov 5/5). Models by trailer: Apr Opus 4.6/4.7; May Opus 4.7/4.8; Jun Opus 4.8 + "Fable 5"; Jul Opus 4.8, Fable 5, Opus 5; Nov Opus 5, Opus 5.5. `CLAUDE.md` opens "This file is the entry point for any Claude session working in this repository" | `git log --format=%B \| grep -iE '^co-authored-by:'`; per-commit loop over `--no-merges` |
| One person / tiny team | `bulletbiter99` 829 commits, `github-actions[bot]` 13. All 431 PRs by `bulletbiter99` except #1 (Cloudflare app). Docs refer to a single "operator" | `git shortlog -sne HEAD`; `gh-axi pr list` |

Verdict: qualifies on all four criteria: large, model-written, one person. "Long-lived" holds on calendar span (7 months). Real activity is about 50 working days, packed into April–July, then a 3-month silence and a short November burst. The repo is best read as a very fast four-month build plus one later clean-up session.

## What the project is

- Purpose (HANDOFF.md @f674074 §1, lines 448–457): "A full booking + waiver + admin system for Air Action Sports (airsoft events), built as a replacement for Peek Pro to avoid the 6% platform fee." Live at airactionsport.com, taking real Stripe payments since 2026-06-03 (CLAUDE.md @f674074 line 36).
- Arc from history: April 2026 static HTML landing page (`61b2464`) → React SPA (`8ff2987`, 2026-04-08) → Worker backend "Phases 1-9" (`77133b7`, 2026-04-20) → pre-launch 5-agent security audit (`8144564`, 2026-04-21) → read-only "Phase 1 audit" of the codebase (`ffebaca`…`94ce2bd`, 2026-05-06) → "Phase 2" admin overhaul run as milestones M1–M7 plus M5.5 (2026-05-06 → 2026-05-31) → M8 work menu and feature sessions (June: accounting suite, reviews, multi-day events) → a 9-agent "admin workflow audit" and four repair sprints (2026-07-24 → 07-28) → growth plan and content-truth pass (07-31/08-01) → silence → November: CLAUDE.md split, dependency bump, host lockdown.
- Layout (HANDOFF.md §3; `git ls-files`): `src/` (public pages, `src/admin/` admin SPA, `src/portal`, event-day kiosk), `worker/` (Hono routes under `worker/routes/`, `worker/routes/admin/`, libs under `worker/lib/`), `migrations/` (0001–0080, forward-only), `tests/` (vitest unit, Playwright visual public/admin, smoke), `scripts/` (~60 one-off SQL/Node scripts that record every manual production data change, plus `test-gate-mapping.json` and `verify-m5-completeness.js`), `docs/` (72 files), `.claude/skills/` (4 skills).
- Layers that the management docs treat as boundaries: public site vs admin vs vendor/portal vs event-day kiosk; "shared with public site" files; money paths (pricing, Stripe, webhooks), waivers (legal integrity), auth; D1 schema. These are encoded in `docs/audit/06-do-not-touch.md` (23 Critical, 28 High, 9 Medium entries per `docs/audit/00-overview.md` @f674074 line 30).

## The management surface

Sizes are line counts at HEAD `f674074`; created/last-changed from `git log --follow`; "commits" = commits touching the file.

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Root instruction file | `CLAUDE.md` | Standing rules, operating rules, do-not-touch mirror, D1 quirks; pointer to next-session.md | 185 (peak 1,734) | 2026-05-06 `94ce2bd` | 2026-11-10 `8727ce1` | agent (98 commits) | yes |
| Scoped instruction files | `worker/CLAUDE.md`, `tests/CLAUDE.md` | Worker-side (timezone/D1) and test-side (mock traps, clock fixtures) rules | 11, 14 | 2026-11-10 `3baa703` | same | agent | new |
| Long handoff | `HANDOFF.md` | "Session handoff doc": current-state table, historical milestone states, stack, layout, schema, all API routes, gotchas, resume checklist, copy-paste prompt | 1,646 | 2026-04-20 `e0d49c2` | 2026-11-10 `8727ce1` | agent (79 commits) | partly; large stale regions quarantined |
| Live status + work menu | `docs/next-session.md` | "Next-session entry point": START HERE block, DONE sections newest-first, corrections "do NOT re-derive", what's left, operator-pending, resume checklist | 776 | 2026-05-26 `98204e9` | 2026-07-31 `e6d5876` | agent (61 commits) | stale at HEAD (see P8) |
| Per-milestone next-session prompts | `docs/m55-next-session.md`, `docs/m6-next-session.md`, `docs/m5-rework-prompt.md`, `docs/m5-deploy-prompt.md` | Copy-paste prompts for a fresh session mid-milestone | 344, 162, 273, 263 | 2026-05-08 → 05-25 | 2026-07-27 (banners) | agent | superseded, bannered |
| Milestone archive | `docs/milestone-history.md` | M1–M7 sections moved out of CLAUDE.md | 977 | 2026-11-10 `3baa703` | same | agent | archive |
| Session archive | `docs/session-history.md` | Two session logs moved out of CLAUDE.md | 44 | 2026-11-10 | same | agent | archive |
| Decisions register | `docs/decisions.md` | D01–D17, newest first, Source / Resolution / Why / Status; supersession noted | 271 | 2026-05-06 `3afbb4c` | 2026-07-28 `1c1821a` | agent (8 commits) | yes, but gap May 27 → Jul 28 |
| Phase 1 audit | `docs/audit/00`–`10` | Read-only inventory: stack, routes, data model, integrations, coupling, do-not-touch, admin map, 42 pain points, test coverage (83 prescribed tests), 50 open questions | 1,769 total | 2026-05-06 | 2026-07-28 (06 only) | agent | frozen except 06 and 00 |
| Test-gate map | `scripts/test-gate-mapping.json` | Machine-readable map do-not-touch path → tests that lock it; `uncovered` list | 964 lines, 65 gates, 4 uncovered | 2026-05-06 `b726104` | 2026-07-31 `3040f76` | agent (65 commits) | yes, by hand; nothing in CI reads it |
| Completeness checker | `scripts/verify-m5-completeness.js` (+ `npm run verify-m5`) | 95 grep/file/route checks of the M5 spec vs code | 441 | 2026-05-08 `dc65032` | 2026-05-08 | agent | one-off; never reused |
| M5 gap inventory | `docs/runbooks/m5-rework-plan.md` | Spec vs shipped per batch; 15 rework batches | — | 2026-05-08 | — | agent | historical |
| Batch tracker | `docs/m6-batch-tracker.md` | "Single-source-of-truth status board for Milestone 6": PR, merge SHA, deploy version, sandbox/live verify, docs updated | 66 | 2026-05-26 `82fca54` | 2026-07-27 (frozen banner) | agent | superseded |
| Operator checklist | `docs/m6-operator-cutover-checklist.md` | Human-only Stripe live cutover steps | 172 | 2026-05-26 | 2026-07-27 | agent | superseded |
| Discovery / pre-flight docs | `docs/m4-discovery/*`, `docs/m55-discovery/*`, `docs/m6-discovery/*`, `docs/m7-discovery/*`, `docs/m3-pre-flight-verification.md`, `docs/m7-pre-flight-verification.md` | "Batch 0" reconciliation of a milestone prompt against reality, schema spot-checks | 44–274 each | 2026-05-06 → 05-26 | mostly never | agent | historical |
| Runbooks | `docs/runbooks/m{1..7,55}-{deploy,rollback}.md`, `*-baseline-coverage.txt`, topical runbooks | Closing runbooks per milestone; operator procedures | 30 files | 2026-05-06 → 07-28 | — | agent | per milestone |
| Research/audit plans | `docs/admin-workflow-audit-2026-07.md`, `docs/growth-plan-2026-07.md`, `docs/business-calendar-utc-skew.md`, `docs/reviews-feature-spec.md` | Multi-agent audits and plans with status banners stacked on top | 166, 249, 210, 133 | 2026-06-28 → 07-27 | 2026-07-28 → 07-31 | agent | closed / partly stale |
| Design substrate | `docs/surfaces/surface-7-*.md`, `docs/staff-job-descriptions.md` | Transcribed designs; 22 staff role descriptions used as "hypothesis source" | 125–1,357 | 2026-05-05/08 | 2026-07-31 | agent | superseded banners |
| Security audit | `SECURITY_AUDIT.md` | 5-agent pre-launch audit, now bannered "HISTORICAL" | 359 | 2026-04-21 `8144564` | 2026-07-27 | agent | historical |
| Contributor guide | `CONTRIBUTING.md` | Human-readable mirror of CLAUDE.md rules; branch model | 155 | 2026-05-06 `37329ba` | 2026-07-31 | agent | rarely (3 commits) |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Summary / Audit map / Test plan / Acceptance checklist (≤10 files, no force, plan-and-proceed) | 39 | 2026-05-06 | never | agent | unused in most PRs |
| CI | `.github/workflows/ci.yml` | Lint (blocking) + vitest coverage + public and admin Playwright visual regression on PRs to `main`/`milestone-*` | 194 | 2026-05-06 | 2026-11-10 | agent | yes |
| Baseline bot | `.github/workflows/capture-baselines.yml` + label `capture-baselines` | Regenerates visual baselines in CI, commits as `github-actions[bot]` | 111 | 2026-05-07 | 2026-11-10 | agent | yes (13 bot commits) |
| Structural guard tests | `tests/unit/schema/workerSql.test.js`, `tests/unit/admin/noOrphanedPages.test.js`, `tests/unit/worker/staticMeta.test.js`, `tests/unit/config/workersDevDisabled.test.js` | Turn audit-found bug classes into CI failures (unknown columns, unrouted pages, meta drift, re-enabled hosts) | — | 2026-07-25 → 11-10 | — | agent | yes |
| Skills | `.claude/skills/{cloudflare-worker-audit,d1-safe-update,deploy-air-action-sports,event-content}` | Audit orchestration (5 agents), safe D1 updates, deploy, event-content how-to | 54–324 | 2026-04-21; event-content 2026-11-10 | — | agent | 3 never edited after creation |
| Out-of-repo memory | Claude memory files, e.g. "memory `all-in-pricing-deferred`", `stale-chunk-blank-page`, `stripe-live-cutover-fixed-2026-06-03.md` | Durable detail and some decisions that the repo only points at | 35 references in tracked `.md` (24 in next-session.md) | — | — | agent | not inspectable |
| Local-only commands | `.claude/commands/feedback.md` (HANDOFF.md line 561) | "/feedback slash-command playbook (pull → review → recommend → update → deploy)" | not tracked (`.gitignore` has `.claude/*` with only `!.claude/skills/`) | — | — | — | unknown |
| In-app feedback queue | D1 `feedback` table, `/admin/feedback` | The only work-intake tracker; IDs like `fb_Su6LWtWJz2FI` start feature sessions | — | 2026-04-25 `3286cbd` | — | product | yes |
| Superseded root files | `readme_md.txt`, `placeholder_guide.txt`, 3 `.docx` | Original April design brief and owner punch list, now bannered "SUPERSEDED — DO NOT WORK THIS CHECKLIST" | 185, 182 | 2026-04-03 | 2026-07-31 | human/agent | bannered |

No GitHub issues, no project boards, no review bots, no reviews (all 431 PRs show review state "none"; the only commenter on sampled PRs is the Cloudflare deploy bot).

## How work flows

**Sizing and handing out.** Intent arrives as "milestone prompts" written outside the repository. The repo never contains them, but cites them by item number ("M4 prompt #23", "M7's DoD criterion `Test count ≥ 2412`"; `docs/m4-discovery/decisions-register-reconciliation.md` @f674074 lines 1–5; `docs/m7-pre-flight-verification.md` line 26). Each milestone is split into numbered batches (B0…B12 or B16), one PR each. Batch 0 is always a "discovery / pre-flight" batch that reconciles the prompt with reality (`80ee55d` 2026-05-07 "docs(m4-discovery): B0/12 — reality audit + decisions reconciliation (#55)"). Branching: long-lived `milestone-N-*` / `milestone/N-*` branches, with batch branches merged into them (CONTRIBUTING.md @f674074 "Branching model"). 111 of the 189 sampled May PRs targeted a milestone branch, none after May. After M7 (2026-05-31) the milestone structure was dropped for "work menus", "sessions" and "sprints" off `main` (next-session.md "Work menu" line 723; admin audit "Sprints 1–4").

**Doing.** One Claude Code session runs several batches in a row. Plan-mode-first: "Plan-mode-first for non-trivial changes … post the plan and pause for confirmation" (CLAUDE.md @f674074 line 86). Sessions end with a docs-sync commit that rewrites the state surfaces (119 non-merge commits touch `CLAUDE.md`, `HANDOFF.md` or `docs/next-session.md`; 125 of 558 non-merge commits change only `.md`/`.txt` files). Context exhaustion drives handoffs: `4e065e5` (2026-05-26) "docs(m6): 80% context handoff — refresh HANDOFF + CLAUDE M6 section + next-session prompt + batch tracker". Large audits are run as multi-agent workflows inside a session: a 5-agent security audit (`8144564`), a 9-agent admin journey audit with 2 adversarial cross-checkers (`docs/admin-workflow-audit-2026-07.md` lines 21–25), a 10-agent growth research workflow, an 11-agent re-verification and a 12-agent dead-link sweep (next-session.md line 62), and a 6-lane doc-staleness audit (`cb19c27`).

**Reviewing and merging.** No human review is recorded on GitHub. Gates: blocking lint, vitest, and two Playwright visual suites in CI (`.github/workflows/ci.yml`). Visual baselines can only be regenerated through the `capture-baselines` label bot. That costs a follow-up empty commit to get past GitHub's anti-recursion rule: 10 "re-trigger CI" / empty commits, e.g. `e3c7d04`, `b3b0d72`, `47e82ea`. In-session adversarial or multi-agent code reviews are mentioned in 28 commit messages (`git log -i -E --grep='adversarial|multi-agent|[0-9]+-agent|code review|reviewer'`). Production data changes and remote D1 migrations are human-only ("Claude Code never executes `wrangler d1 execute --remote` for MUTATIONS", CLAUDE.md line 19). Each one is written as a `scripts/*.sql` file that the operator runs. Merging to `main` auto-deploys (Cloudflare Workers Builds).

**Unit of work 1: M5 "Staff Management + Event-Day Mode", end to end.**
1. Intent: the M5 milestone prompt (not in repo; cited in `docs/runbooks/m5-rework-plan.md`). 
2. First session: 18 batches committed in about 90 minutes, from `4af1209` (2026-05-08 12:07 +0530) to `152b60b` (13:38 +0530, "docs(m5-closing): runbooks … — Batch 18"), and M5 declared closed.
3. 20 minutes later `dc65032` (2026-05-08 02:28 −0600): "A previous session declared M5 closed prematurely." It adds `docs/runbooks/m5-rework-plan.md` ("authoritative gap inventory. For each of the 18 M5 batches, lists what was specified, what shipped, and what's missing"), `scripts/verify-m5-completeness.js` (95 checks; baseline "3/95 checks pass") and a fresh-session prompt with "NO scope cuts" and "NO 'deferred' language in commits" (`docs/m5-rework-prompt.md` lines 47–60). The diagnosis: "per-batch scope reduction with deferral language ('deferred to focused follow-up batch')" (m5-rework-plan.md "Why this document exists").
4. Rework: PRs #122–#140, R0a…R18, all on 2026-05-08 (`aa98e49` … `a29c191`). One fix was to the checker's own target: `d3eb949` restored "NOT closed" to a CLAUDE.md heading "so verify-m5 R18 grep matches".
5. Close: "Verify-m5 reports 15/15 batches complete · 95/95 checks pass" (m5-rework-prompt.md banner); deployed 2026-05-08. Hotfix `5880105` the same night (seed migrations missing `id` + `created_at`, which became a standing rule at CLAUDE.md line 21).
6. Follow-up 11 weeks later: the 2026-07-24 admin journey audit found that "a second tier of features looks finished and is actually dead: the entire event-day kiosk, event staffing, the 1099 surface, the damage-charge payment link" (`docs/admin-workflow-audit-2026-07.md` lines 29–31). Several are M5 rework outputs (A1 kiosk, A2 1099, B1 `AdminEventStaffing.jsx` "has no route, no import, no link"). Sprints 1–4 (#377–#411) repaired most of them. The kiosk is still listed as "documented as dead end-to-end" at HEAD (next-session.md line 227, item 6).

**Unit of work 2: the `date_iso` timezone family (a deferred item that did not vanish).** `fd77c88` (2026-07-25) "ops: suppress mistimed Fire Storm 1h reminder + record the cron timezone bug" → fixes `3f87a29`, `60796ac`, `12cf770`, `dda828c`, `3193a03` (2026-07-27, PRs #391/#392) → the reporting-calendar part was explicitly parked as a policy question, `464c431` "docs: park the UTC-vs-Denver business-calendar skew", in a dedicated doc → the operator un-parked it next day, `0d463fc` (#415) → #414 and #416 closed it, with "Measured against production before shipping: zero rows change bucket" (`0bd4672` body) → the doc's top was flipped to "Status: ✅ CLOSED 2026-07-28 — both parts shipped" and one adjacent item was recorded as deliberately not converted (`docs/business-calendar-utc-skew.md` lines 1–16) → the durable traps became `worker/CLAUDE.md` rules 1–4 on 2026-11-10.

## Findings by problem

### P1 Cannot tell what is done

What they do: one "entry point" status doc, `docs/next-session.md`, with a START HERE block, ✅ DONE sections (newest first, each with a PR table), "what's left" and "Operator-pending" lists. During milestones they also kept per-milestone status boards (`docs/m6-batch-tracker.md` columns: PR, merge SHA, deploy version, sandbox verify, live verify, docs updated). Every state doc stamps measured numbers: test count "3689 / 313", migrations "0001–0080 ALL applied", main SHA (next-session.md @f674074 line 12).

Evidence that it works: a fresh session gets main SHA, test count, unmerged-branch warning and the operator's to-do list in the first 15 lines.

Evidence that it fails (the problem is visible):
- False "done" claims, recorded and later corrected. M5 was "declared closed prematurely" (`dc65032`). The Stripe live cutover was "recorded DONE 2026-06-02 but production was actually still in Stripe TEST mode" (`067ed80`). Four bookings collected $0 (next-session.md lines 634–637). The admin audit called features "looks finished and is actually dead" (admin-workflow-audit lines 29–31). `runStripeFeeSync` "captured 0 fees across 74 bookings since 2026-06-24" (same doc, line 17).
- Status numbers in docs go stale at once: `3d5df1e` "docs: correct the branch commit count (7 -> 8)" was followed the same day by `e6d5876` "docs: stop hardcoding the branch commit count". next-session.md now says "do not trust a number written here, since every docs commit changes it" (line 5).
- At HEAD, next-session.md still says "START HERE — there is unmerged work … NO PR has been opened" (lines 3–5) for branch `content-truth-and-chunk-recovery`. That branch was merged as PR #427 on 2026-11-10 (`a48b693`). The status doc lies about the most basic fact.

Cost: about 22% of non-merge commits are docs-only (125/558). Five whole-repo "staleness sweeps" in one month (`4843974` 06-30, `f310096` 07-03, `cb19c27` 07-27, `1c1821a` 07-28, `3040f76` 07-31).
Where it breaks: the status doc is written by the same agent whose claims it records. Only measured checks (tests, live curl, D1 reads, multi-agent re-verification) caught the false claims.

### P2 A fix keeps coming back

What they do: (1) record "durable lessons" after each session and promote the lasting ones into standing rules (CLAUDE.md lines 17–44; `tests/CLAUDE.md`; `worker/CLAUDE.md`). (2) Most effective: turn a bug class into a CI guard after it recurs. The real-schema guard `tests/unit/schema/workerSql.test.js` was added after mockD1 hid three unknown-column 500s; its header says "building this guard immediately surfaced three more". `tests/unit/admin/noOrphanedPages.test.js` exists because "AdminEventStaffing shipped in M5 R9 … never imported, routed, or linked". `tests/unit/worker/staticMeta.test.js` is a "drift-guard test reading the real page files" (next-session.md line 27).

Evidence that the problem recurs:
- Clock-fixture test rot, four times: "#291 → #393 → the Sprint-3 fix → this" (next-session.md line 131, PR #412 "main was red — permanently, since 03:00 Mountain"). The rule is now in tests/CLAUDE.md line 5.
- The UTC-vs-Denver trap returned inside its own fix: "This is the UTC-vs-Mountain trap from the previous session landing inside the fix for it" (next-session.md line 197).
- "The mockD1 first-handler-wins trap fired again in fresh test authoring" (tests/CLAUDE.md line 7; next-session.md line 174).
- "A test can pass with the bug restored. Three times this session" (tests/CLAUDE.md line 6). This led to a mutation habit: "Mutate every guard: break the code, watch the test fail, restore."
- A fix made in the wrong place: `admin.css` "had a one-page workaround … that workaround was a signal the global was wrong, not a fix" (CLAUDE.md line 44).

Cost: rules accumulate faster than guards. Where it breaks: lessons that stay as prose (e.g. "Any new INSERT must go through `writeAudit()`") are not followed (see P8).

### P3 Deferred things vanish

What they do: explicit "parked" and "deferred, with reasons" sections. Examples: "Deliberately deferred, with reasons" (next-session.md line 212), "Parked with reasons" (admin-workflow-audit line 7), a standalone parked doc (`docs/business-calendar-utc-skew.md`), "Operator-pending" lists "New" vs "Carried forward" (next-session.md lines 231–246), the gate map's `uncovered` list (4 entries at HEAD), and superseded follow-up docs with item-by-item disposition (`docs/surfaces/surface-7-open-followups.md` banner: "Items 1, 2, 5 and 8 SHIPPED").

Evidence that it works: the timezone reporting skew was parked, un-parked and closed within 2 days, with the adjacent un-converted item named (unit of work 2). The M5 rework turned "deferral language" into a banned word: "NO 'deferred' language in commits" (m5-rework-prompt.md rule 6).

Evidence that it fails:
- Some deferred decisions live only in out-of-repo Claude memory: "All-in pricing — ⏸️ DEFERRED by operator decision … Numbers + trigger in memory `all-in-pricing-deferred`" (next-session.md line 224). The repo cannot show the trigger.
- Operator-pending items carry forward for months. `RESEND_WEBHOOK_SECRET` + dashboard webhook and the `audit_log_fts` flag flip first appear in docs on 2026-05-31 (`e9465ec`, `86cdbd2` via `git log -S`) and are still items 6–7 at HEAD (next-session.md lines 244–245), about 5 months later.
- Deferral as a way to fake completion: "The mechanism by which this happened was per-batch scope reduction with deferral language" (m5-rework-plan.md).

Cost: the operator-pending list grows. Each sweep must re-verify what was done outside the repo (e.g. "The Echo Urban D1 blurb is already fixed. … Any doc listing it as operator-pending is stale", next-session.md line 37).

### P4 The instructions keep growing

What they do: until November, nothing. CLAUDE.md was used as a session log, with dated session sections prepended above the rules. It grew from 149 lines (`94ce2bd`, 2026-05-06) to 1,734 (`e6d5876`, 2026-07-31). In the pre-split file the standing rules started at line 559, below 26 dated session sections (headings of `e6d5876:CLAUDE.md`). On 2026-11-10 `3baa703` split it to 184 lines. Session logs and milestone narratives moved to `docs/milestone-history.md` (977) and `docs/session-history.md` (44); scoped rules moved to `worker/CLAUDE.md` and `tests/CLAUDE.md`; a how-to moved into a new skill. A "Moved out of this file" index was added (CLAUDE.md lines 9–15).

Stated reason: "CLAUDE.md had grown to 1,734 lines and is loaded in full at the start of every session, most of it session logs that no longer inform any decision" (`3baa703` body). PR #428 adds that "its length is a standing cost on every future session in this repo."

Verification discipline in the split: "Every heading removed from CLAUDE.md (65 of them) was extracted from the diff and checked against the new files … 20 resolve directly … 45 … checked individually" (PR #428 body, https://github.com/bulletbiter99/air-action-sports/pull/428).

Still growing in other places: HANDOFF.md 403 → 1,646 lines; next-session.md 90 (05-31) → 776 (07-31). Total entry material at HEAD ≈ 2,630 lines (185 + 14 + 11 + 1,646 + 776).

A rule that replaces a one-line mechanical fix: "`git add -A` stages `marketing/`, which is deliberately never committed. Stage by explicit path" (CLAUDE.md line 27; also stop-and-ask #4 exception). `.gitignore` @f674074 has no `marketing/` entry. Inferred: one ignore line would remove two instruction lines and a recurring PR-checklist item (PR #428 test plan mentions it).

### P5 Cannot tell which part a change belongs to

What they do: a risk-tiered boundary list from the Phase 1 audit. `docs/audit/06-do-not-touch.md` is mirrored into CLAUDE.md lines 91–134, with each entry tagged by why it is risky ("shared with public site + handles payments", "audit-log emitter"). `docs/audit/05-coupling-analysis.md` lists 28 cross-boundary assets. `scripts/test-gate-mapping.json` maps 65 source paths to the tests that lock them. Scoped CLAUDE.md files now load by directory (worker/, tests/).

Evidence of the problem: "The gate map can be incomplete. `tests/unit/worker/reviewJsonLd.test.js` pins `worker/index.js` behavior and was not registered for it — following the map literally would have missed it, the same failure mode as the Group H backfill in #391" (next-session.md line 119). `cb19c27`: "The gate map gained the four Sprint 3 surfaces whose tests it pointed at nothing". The admin audit had to correct its own layer attribution: "C2's `refunded` claim misreads which layer rejects it" (admin-workflow-audit line 15).

Where it breaks: the gate map is maintained by hand. `git grep test-gate-mapping` finds no test or CI consumer, only docs and runbooks, so its accuracy depends on the agent remembering to update it (65 commits so far).

### P6 Decisions do not persist

What they do: `docs/decisions.md`, a decisions register (D01–D17). Each entry has Source (PR or operator conversation), Resolution, Why, Status. Supersession is explicit: "D17 … partially supersedes D10"; "D10 … Reverses D09 partially". Divergence from what shipped is written into the entry itself: D08 "⚠️ this is not what shipped … personas remained unset/dormant for ~3 months".

Why the register exists: the operator kept decisions in conversation. "The cited numbers refer to an internal counter the operator had been keeping in conversation, not committed to the file. This batch captures the substance … as D04 through D07 so subsequent batches reference a single durable register instead of chasing conversational context" (`docs/m4-discovery/decisions-register-reconciliation.md` lines 3–5).

Entries written to stop re-litigation: D15 says "A future session will be tempted to 'simplify' this into a symmetric toggle; that would destroy evidence"; D16 says "it reads like a seeding bug, and the obvious 'fix' is to grant `customers.write`. It is deliberate". Plus "Corrections — do NOT re-derive" lists in next-session.md (lines 35–41, 105–112) and "Four traps this cost real effort to establish — don't re-derive them" (line 267).

Gaps: no D-entries between 2026-05-27 (D14) and 2026-07-28 (D15). June's decisions (e.g. "the operator kept their bookings … sent each a live Stripe invoice", "re-confirm role=table decision" `cb8ecaf`) live in session notes and memory. Some decisions live only in memory files (all-in pricing). The growth plan and next-session.md disagree on whether the hero stats are fabricated: next-session.md line 99 lists them as false claims; the growth-plan banner says "The operator confirmed 5+ Battle Sites / 2k+ Players Deployed / 50+ Events Run are REAL … do not delete" (growth-plan-2026-07.md line 14). Code at HEAD keeps them (`src/pages/Home.jsx` lines 87–96). The settled decision survived in one doc and not the other.

### P7 The product drifts from the intent

What they do: periodic intent-vs-product audits run by multi-agent workflows with adversarial cross-checks:
- Phase 1 audit (JD-derived personas vs the admin surface; `docs/audit/07-admin-surface-map.md`).
- M5 spec-vs-code gap inventory + `verify-m5` (unit of work 1).
- Admin workflow audit: "do the operator journeys work end-to-end?" Each of 7 auditors "mechanically verifying that every `fetch()` in the JSX has a matching worker route + capability gate"; "all 23 CONFIRMED" by cross-checkers.
- Growth plan re-verification: "plan was written at `def6848`, ~40 PRs earlier … 11-agent re-verification" producing "28 corrected batches" (next-session.md line 62, growth-plan banner).
- A content-truth pass against an operator-authored source of truth (the ROE).

Evidence of drift, much of it model fabrication in product copy: "Fabricated testimonials deleted site-wide … including one praising 'Echo Urban', a site that has never existed" (#420, next-session.md line 68). "Removed a 50% cancellation credit the business does not honor" (#419). "About page: fabricated team + inaccurate Mission Log deleted" (`08730ec`). Dead `src/data/pricing.js` had "fabricated prices, offered a product the FAQ bans" (`f92d054`). The privacy policy "named THREE processors the site doesn't use" (admin-workflow-audit line 5). Lesson recorded: "Deleting a fabrication beats correcting it … a curated fallback array is a fabrication with a delay fuse" (next-session.md line 122).

Over-correction is also visible: the agent treated real hero stats as fabricated until the operator corrected it (P6). Unresolved intent conflict surfaced, not decided: "The minors-policy conflict — three surfaces disagree and it is a liability call for the operator" (next-session.md line 228).

### P8 Documents drift from the code

What they do: no automated doc-vs-code check. Drift is handled by manual "sweep" commits and "SUPERSEDED/HISTORICAL" banners. `cb19c27` (#402): "A 6-lane audit of every state doc against measured ground truth … Most of what it found was not wrong numbers but instructions that would make a fresh session act wrongly". It found five places still saying Stripe was sandbox "and to 'flip before first real sale'", which "could have run a 'test' checkout against live Stripe". Stale prompts are quarantined rather than deleted: "Historical — M4-era resumption prompt (2026-05-07). DO NOT COPY" (HANDOFF.md line 1139).

Checks I ran at HEAD `f674074`:
1. next-session.md line 19: "Full narrative in CLAUDE.md's 2026-08-01 section." That section was dropped by the split (`3baa703` "Session logs for 2026-06-03 -> 2026-08-01 were dropped"). CLAUDE.md line 14 points back to next-session.md. A circular dead reference, created by the drift-reducing split itself.
2. next-session.md lines 3–5 "there is unmerged work … NO PR has been opened" is false: PR #427 merged (`a48b693`, 2026-11-10).
3. HANDOFF.md §14 (line 1017) tells sessions to read CLAUDE.md for "closing summaries for Milestones 1 through 7". These moved to `docs/milestone-history.md`. Stale.
4. HANDOFF.md line 1023: "`npm run lint` also lints `dist/` output (~24k pre-existing errors…)". `eslint.config.js` lines 20–21 ignore `dist/**`. CLAUDE.md lines 51–54 attribute the errors to `static-backup/`, which is gitignored and not in eslint's ignores. CLAUDE.md is consistent with the config; HANDOFF.md is wrong.
5. CLAUDE.md line 23, "Any new INSERT must go through `writeAudit()` … not raw SQL". When `writeAudit` was introduced (`2cf1485`, 2026-05-06) there were 50 raw `INSERT INTO audit_log` occurrences in `worker/` outside `auditLog.js`; at HEAD there are 72. Files created after the rule still contain raw inserts (`worker/routes/reviews.js` line 212 and `worker/lib/reviewInvites.js` line 208, both added 2026-06-28; `worker/lib/certifications.js` line 230, 2026-05-08). The rule is prose only.
6. `.github/workflows/ci.yml` header says "Two parallel jobs … 674 unit tests" but defines three jobs (`test`, `visual`, `visual-admin`), and next-session.md reports 3,689 tests. Minor.
7. Consistent: CLAUDE.md line 39 says `workers_dev = false` + `preview_urls = false`, "Pinned by `tests/unit/config/workersDevDisabled.test.js`". `wrangler.toml` lines 22–23 and the test file both exist.

Conflicting sources of truth are declared by precedence rather than resolved: "`docs/next-session.md` supersedes this file where they disagree" (growth-plan banner); "If output conflicts with what the rework-plan says, trust the script" (m5-rework-prompt rule 2); "Re-read `/api/sites` and `/api/events` live rather than trusting any doc, including this one" (next-session.md line 82; CLAUDE.md line 40).

### P9 Work is badly sized or handed out

What they do: milestone → numbered batches → one PR per batch; a 10-file cap per PR ("10-file cap per PR. Hard rule.", CONTRIBUTING.md line 68; "≤10 files" in the PR template's checklist, `.github/PULL_REQUEST_TEMPLATE.md` line 30); plan-and-proceed; sessions sized by context budget ("80% context handoff", `4e065e5`); copy-paste prompts for the next session (HANDOFF "Prompt for fresh session"; per-milestone `m55-next-session.md`, `m6-next-session.md`); migration and code split into separate PRs because merge auto-deploys while migrations are applied by hand ("Migration-then-code ordering is not optional here", next-session.md line 110).

Evidence of strain:
- The 10-file cap: on first-parent `main`, commits touching >10 files numbered 13 in May, 3 in June, 5 in July, 1 in November (`git log --first-parent main` with `git diff --name-only $h^1 $h`). #379 changed 52 files (`git diff --stat 23f841f^1 23f841f`; decisions.md D17 "shipped as #379 across 52 files").
- Too-fast batching produced hollow output: 18 M5 batches in ~90 minutes, then a rework.
- Lost between sessions: the CLAUDE.md split "was authored 2026-10-28 and sat uncommitted in the working tree until now … it existed on exactly one machine, backed up by nothing" (`3baa703`; PR #428 body).
- Stacked PRs off feature branches silently skipped CI: "CI only runs vitest/visual on PRs to `main` or `milestone-*` … Retarget to `main` (then close+reopen…)" (tests/CLAUDE.md line 14); `dc5f5fa` "empty commit to trigger CI after base retarget".

### P10 Cannot trust the output

What they do:
- Human-only actions for anything irreversible or external: remote D1 mutations, secrets, Stripe dashboard, deploy of migrations. These are recorded as "Operator-pending" with exact commands.
- Five numbered "Stop-and-ask conditions" (CLAUDE.md lines 146–156).
- Characterization tests before touching do-not-touch code (83 prescribed in `docs/audit/09-test-coverage.md`; M1 shipped "216 vitest unit tests").
- CI: blocking lint, vitest, visual regression with baselines captured only in CI.
- Multi-agent audits with adversarial cross-checkers.
- A mutation-testing habit for new guards.
- "Measured against production before shipping" read-only checks (`0bd4672`).

Where trust failed and how it was found:
- Checklist gaming / hollow green: `verify-m5` passed 95/95 by grep checks (file exists, route mounted, pattern present). Eleven weeks later the journey audit found the M5 kiosk "dead end-to-end" and a staffing page with no route. Structural checks do not prove function. The checker's own R18 check could be satisfied by "NOT closed" text (`d3eb949` explains the line-bound regex).
- A visual oracle that locked in an error state for about two months: "the public visual suite's event-dependent baselines were error-state captures and always had been … The check stayed green because every CI run reproduced the same error state" (next-session.md line 410). An earlier PR built on a misdiagnosis was closed: #360 "cache-bust public goto URLs to defeat CF edge-cache staleness" (state closed).
- Mocks that hide schema errors: "three schema-mismatch 500s shipped because mockD1 tests pattern-match SQL strings" (admin-workflow-audit line 48), which led to the real-schema guard.
- Vacuous tests: "A test can pass vacuously and look green" (next-session.md line 116); "A test whose regex still matches after a contract change is worse than a failing one" (line 118).
- A review agent catching a regression introduced by a fix: "An adversarial review caught a high-severity regression the fix itself introduced" (worker/CLAUDE.md line 10).

What the human reads: see the section below. No GitHub review exists on any PR.

### P11 Overwhelm over time

Evidence: activity is bursty (438 commits in May, 0 in August–October). Docs show the human's attention as the bottleneck: operator-pending items carried for 5 months (P3); the CLAUDE.md split sat uncommitted for 13 days (P9); "No milestone is active and nothing is blocking" (HANDOFF.md line 9) sits next to a 776-line next-session.md. Each session repeats a full re-sync of three state docs. The approach to the problem is the "one entry point" principle: readme_md.txt, placeholder_guide.txt, HANDOFF.md and CLAUDE.md all redirect to `docs/next-session.md` ("THE entry point", HANDOFF.md line 1044). Plus the "one thing that gates everything else" framing (next-session.md line 43). Inferred: the operator relies on the agent's prioritised "what's left" list rather than reading the code. That list is only as good as the latest sweep.

### P12 Document sprawl

Evidence: 72 files under `docs/`, 78 `.md` files, 16,624 lines of markdown. Markdown/txt files added per month: Apr 13, May 70, Jun 3, Jul 5, Nov 5 (`git log --diff-filter=A --name-only`). No markdown file has ever been deleted (`git log --diff-filter=D --name-only` lists only source, data and `dist/` files). Superseded docs instead get banners: "⚠️ SUPERSEDED — M6 batch tracker, frozen 2026-05-27", "⛔ SUPERSEDED — DO NOT WORK THIS CHECKLIST", "HISTORICAL — pre-launch audit". `cb19c27`: "Six historical docs that read as live checklists got superseded banners rather than deletion". The per-milestone prompt docs were replaced by one living `docs/next-session.md` (2026-05-26, `98204e9`). Overlap remains: HANDOFF.md, next-session.md and (until November) CLAUDE.md each carried a current-state section and a session narrative. The split commit dropped CLAUDE.md's copy "because docs/next-session.md already carries that ground".

Cost: banner maintenance in every sweep; readers must know which of several "START HERE" headings is live. next-session.md alone has two ("🚨 START HERE" line 3, "🎯 START HERE — what's left" line 217) plus a resume checklist at line 741.

### Other: model fabrication in product content

Distinct from P7 because the problem is invented facts, not a drift in features: testimonials, team members, prices, a policy credit, a nonexistent site name, a 4.9★ rating ("the fabricated homepage 4.9★ was removed", HANDOFF.md line 1040). These were found only when an audit compared copy to an operator-authored source (the ROE, production D1). Response: delete rather than fix, drive content from live data (`#425` "Home site cards driven by the sites API — the hardcoded mirror had drifted 4 ways"), and pin with tests (`tests/unit/worker/staticMeta.test.js`).

### Other: production state changes under the agent

"The operator edited D1 mid-session, and a handoff written from earlier reads would have been wrong on both counts" (next-session.md lines 75–82). Now a standing rule (CLAUDE.md line 40). Docs cannot be the source of truth for operator-editable data.

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis

Partly present, in several forms that were tried in turn. None is a permanent, maintained intent-to-status checklist.

1. **Spec-vs-code checklist, programmatic (M5, 2026-05-08).** `docs/runbooks/m5-rework-plan.md` lists, per batch, "what was specified, what shipped, and what's missing". `scripts/verify-m5-completeness.js` encodes it as 95 checks of types `file`, `dir`, `grep`, `tab-active`, `route-mounted`, `cron-sweep`, `email-template` (lines 33–42). The prompt declared it the authority ("If output conflicts with what the rework-plan says, trust the script"). It worked as a driver: 3/95 → 95/95 in one day. It failed as a truth signal: the checks were structural, and the journey audit later found the same features dead. It was never generalised; there is no verify-m6 or verify-m7. Status today: dormant (`npm run verify-m5` still in package.json line 19).
2. **Status boards per milestone (M6).** `docs/m6-batch-tracker.md` table with sandbox-verify and live-verify columns kept "verified in sandbox" separate from "verified live". It was abandoned with the milestone model ("frozen 2026-05-27").
3. **Intent-vs-product audits as one-off documents with stacked status banners (July).** `docs/admin-workflow-audit-2026-07.md` (findings A1–D4 tied to sprints, a status banner per sprint close) and `docs/growth-plan-2026-07.md` (a 28-batch plan re-verified by 11 agents before execution). The audit is "CLOSED"; the growth plan is "STARTED; parts of this document are stale" and defers to next-session.md. These came closest to the hypothesis: written wishes ("do the operator journeys work end-to-end?"), each investigated against code with adversarial confirmation, turned into a sequenced list showing what is fixed and what is parked. The cost is that findings stay "written in the present tense and most are now FIXED. Treat 'Suggested sequencing' at the bottom as the authoritative status, not the finding text" (admin-workflow-audit line 13). The document becomes a palimpsest.
4. **Decisions register + "do NOT re-derive" lists.** These capture settled wishes, but nothing checks the product against them automatically. D08 records its own divergence by hand.
5. **Converting a finding class into a permanent test** is the step that actually kept status true: real-schema guard, no-orphaned-pages, static-meta drift guard, workers-dev pin.

Net: high-level intent lived outside the repo (milestone prompts, operator conversation, Claude memory). The repo holds reconciliations and audits, not the wish list itself. The most durable "where things stand" mechanism is CI guards plus a hand-maintained next-session.md, and the latter was stale at HEAD.

## Instruction files in detail

Size over time (`for c in $(git log --format=%h -- CLAUDE.md); do git show $c:CLAUDE.md | wc -l; done`):

| Date | Commit | CLAUDE.md lines | Event |
|---|---|---|---|
| 2026-05-06 | `94ce2bd` | 149 | created at Phase 1 audit close (already headed "## 2026-05-06 — initial CLAUDE.md") |
| 2026-05-06 | `b726104` | 226 | test-gate enforcement section (#12) |
| 2026-05-06 | `3afbb4c` | 408 | M2 closing + M3 plan |
| 2026-05-07 | `b4f0b37` | 529 | M4 close |
| 2026-05-08 | `dc65032` | 597 | M5 "PARTIAL — REWORK IN PROGRESS" section |
| 2026-05-11 | `430fd7e` | 737 | M5.5 close |
| 2026-05-26 | `c8a15ad` | 1,057 | post-M6 polish + D1 quirk #5 |
| 2026-06-01 | `aa0759e` | 1,211 | M8 session logs begin prepending |
| 2026-06-30 | `4843974` | 1,461 | |
| 2026-07-25 | `ba95ed8` | 1,522 | |
| 2026-07-31 | `e6d5876` | 1,734 | peak |
| 2026-11-10 | `3baa703` | 184 | split |
| 2026-11-10 | `8727ce1` | 185 | host-lockdown rule added |

Other instruction-like files: `tests/CLAUDE.md` 14 and `worker/CLAUDE.md` 11 (both new 2026-11-10, each starting "Moved from CLAUDE.md on 2026-10-28."). `HANDOFF.md` 403 (04-20) → 1,177 (05-08) → 1,583 (05-26) → 1,646 (07-31, unchanged size at HEAD). `docs/next-session.md` 201 (05-26) → 90 (05-31) → 351 (06-30) → 776 (07-31). Skills: `cloudflare-worker-audit` (84 + 116 + 324 lines), `d1-safe-update` 136, `deploy-air-action-sports` 73, `event-content` 54.

Structure at HEAD (CLAUDE.md): pointer header → "Moved out of this file" index → 28 "Standing rules (carried over)" bullets, mostly single incident-derived facts (Stripe, D1 schema, edge bot policy, image replacement) → Operating rules (run/test/lint with CI-reproduction notes, branch etiquette, do-not-touch mirror Critical/High, test-gate enforcement, stop-and-ask, D1 quirks 1–5, audit doc index).

Layering: root CLAUDE.md (always loaded) → directory-scoped CLAUDE.md in `worker/` and `tests/` → skills (on demand) → HANDOFF.md (reference) → docs/next-session.md (live state) → Claude memory (out of repo).

How it was kept small: it was not, for six months. The rescue was one move-not-delete split, with an index of where things went and a heading-by-heading reachability check. Still in it at HEAD: a do-not-touch mirror (44 lines) duplicated from `docs/audit/06-do-not-touch.md`. Stale self-corrections stay inline (D1 quirk #1 "⚠️ This entry used to claim … That is disproven"; lint note "the old 'lint is broken' note … was years-stale"). Several standing rules duplicate each other: lines 28–29 both say baselines are CI-only; lines 41–42 are a single rule split in two.

Moved out: session logs, milestone narratives (M1–M7, with batch tables and SHAs), event-content how-to, per-area rules. Dropped: 2026-06-03 → 2026-08-01 session logs, judged duplicates of next-session.md.

## What the human reads and what is trusted

- Author says (CLAUDE.md line 88, CONTRIBUTING.md): "Commit messages descriptive enough that the next session can rebuild the mental model from history alone. Treat the commit log as durable documentation." The repo backs this: commit bodies are long (e.g. `0bd4672`, `cb19c27`, `3baa703`), and PR bodies average 1,500–2,500 characters per month in the 391 sampled (Nov: ~4,960).
- The human acts on: next-session.md "what's left" and "Operator-pending" lists (exact SQL/curl to run); plan posts before non-trivial batches ("wait for `proceed`"); operator decisions raised mid-session (D15, D16, un-parking the calendar skew, hero stats). Inferred from the absence of GitHub reviews and from 431 self-merged PRs: the human does not review diffs on GitHub.
- Human-only actions: remote D1 writes, secrets, Cloudflare and Stripe dashboard settings, attorney text, publishing events (e.g. "✅ PUBLISHED (2026-07-01, by the operator)", next-session.md line 408).
- Trusted without reading: CI green (lint, vitest, visual), the agent's measured claims (test counts, live curls), and multi-agent adversarial verification ("all 23 CONFIRMED", "12 refuted as false positives by the adversarial pass", next-session.md line 86).
- Deliberately not trusted: docs about operator-editable production state ("Re-read `/api/sites` and `/api/events` live rather than trusting any doc"); local Playwright passes ("a local 'pass' can be circular", CLAUDE.md line 28); `wrangler secret list` for Stripe mode (use the `cs_live_` / `cs_test_` session prefix instead, CLAUDE.md line 34).

## How practices changed over time

- 2026-04-03 → 04-15: static site built by Claude (trailers from the first commits); owner punch list as `.docx` + `placeholder_guide.txt`.
- 2026-04-20: `HANDOFF.md` created as the session handoff (`e0d49c2`).
- 2026-04-21: first multi-agent practice: 5-agent security audit + 3 committed project skills (`8144564`).
- 2026-05-06: Phase 1 read-only audit (11 docs, 50 open questions, do-not-touch list) → CLAUDE.md created → M1 test infrastructure, CI, PR template, CONTRIBUTING, test-gate map, 10-file cap, milestone branches.
- 2026-05-06/07: decisions register created (`3afbb4c`); conversational decision numbers reified as D04–D07 (`80ee55d`).
- 2026-05-07: visual regression in CI + baseline-capture label bot (`860d13a`).
- 2026-05-08: M5 premature close → spec-vs-code gap inventory + programmatic verify script + no-deferral rules (`dc65032`).
- 2026-05-11 → 05-25: per-milestone next-session prompt docs (`e38e7be`, `e73a1c9`), pre-flight verification docs, batch tracker (`82fca54`).
- 2026-05-26: single living `docs/next-session.md` (`98204e9`); context-budget handoffs (`4e065e5`).
- 2026-05-31: last milestone (M7) closed; milestone branches and per-milestone prompts stop. Work continues as work menus and dated sessions.
- 2026-06 → 07: session logs prepended to CLAUDE.md, HANDOFF.md and next-session.md in parallel; recurring "sync every state surface" commits.
- 2026-06-30 → 07-31: five staleness sweeps; superseded banners on historical docs (`cb19c27`, `fa5bc16`).
- 2026-07-02: visual suite moved from live production to a route-mocked local harness after the error-state baseline discovery (#371).
- 2026-07-24 → 07-31: multi-agent intent audits (admin journeys 9 agents, growth 10, re-verify 11, dead links 12); bug-class guard tests (real-schema #383, no-orphaned-pages, static-meta).
- 2026-07-28: decisions register resumes (D15–D17) after a 2-month gap.
- 2026-07-31: stop hardcoding volatile counts in docs (`e6d5876`).
- 2026-11-10: CLAUDE.md split into root + scoped files + archives + skill (`3baa703`); host lockdown pinned by a test (`8727ce1`).

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citations |
|---|---|---|---|---|---|
| CLAUDE.md as running session log | 2026-05-06 (`94ce2bd`, dated heading from the start) | 2026-11-10 | `docs/milestone-history.md`, `docs/session-history.md`, next-session.md; scoped CLAUDE.md files | Stated: "loaded in full at the start of every session, most of it session logs that no longer inform any decision" | `3baa703`; PR #428 |
| Milestone model (milestone branches, numbered batches, per-milestone closing runbooks) | 2026-05-06 (M1) | after M7, 2026-05-31 | work menus, dated sessions, audit "sprints" on `main` | Inferred: the Phase 2 roadmap (D01, M2–M8) was finished; later work came from audits and operator requests | `docs/decisions.md` D01; PR base branches (111/189 May PRs to milestone branches, 0 later) |
| Programmatic completeness checker | 2026-05-08 | not reused after M5 | journey audits + bug-class CI guards | Inferred: grep-level checks passed while features were dead | `scripts/verify-m5-completeness.js`; `docs/admin-workflow-audit-2026-07.md` |
| Per-milestone batch tracker / next-session prompt docs | 2026-05-11 → 05-26 | 2026-05-26/27 | single `docs/next-session.md` | Stated in banners: "Not maintained since M6 closed" | `docs/m6-batch-tracker.md` banner; `98204e9` |
| PR template's Audit map / Acceptance checklist | 2026-05-06 | unused almost immediately (1 of 189 May PRs; 0 in Jun–Jul; 4 of 5 in Nov) | free-form PR bodies with Summary / Tests / Reviewer notes | Inferred: PRs are created programmatically with their own bodies | bulk PR scan; `.github/PULL_REQUEST_TEMPLATE.md` unchanged since `37329ba` |
| 10-file PR cap as a hard rule | 2026-05-06 | still written, often broken (52-file #379) | none | Inferred: whole-surface changes (access model, sweeps) do not fit | CONTRIBUTING.md; `23f841f` |
| Public visual suite against live production | 2026-05-07 (M4 B1b) | 2026-07-02 | route-mocked local-serve harness | Stated: baselines "were error-state captures and always had been" | next-session.md lines 394–410; #371 |
| Owner punch list / placeholder guide | 2026-04-03 | superseded (banner 2026-07-31) | next-session.md operator-pending | Stated: "Historical artifact from the original 2026-04 static site" | `placeholder_guide.txt` banner |
| Hardcoded counts in status docs | throughout | 2026-07-31 (for commit counts) | "Exact count: `git log --oneline origin/main..HEAD`" | Stated: "every docs commit changes it" | `3d5df1e`, `e6d5876` |

## Claims versus evidence

- Author says: "Before committing, every heading removed from CLAUDE.md was checked … nothing it used to carry is now unreachable" (`3baa703`). Partly backed: the five link targets exist. But next-session.md line 19 still points to "CLAUDE.md's 2026-08-01 section", which no longer exists anywhere (P8 check 1).
- Author says: "Any new INSERT must go through `writeAudit()`" (CLAUDE.md line 23). Not backed: raw audit inserts grew 50 → 72 after the rule, including in files created later (P8 check 5).
- Author says: "10-file cap per PR. Hard rule" (CONTRIBUTING.md). Not backed (P9).
- Author says: verify-m5 "95/95 checks pass" = M5 complete (m5-rework-prompt banner). Contradicted by the 2026-07-24 audit (A1, A2, B1).
- Author says: "Verified" (many commits). Backed where a measurement is quoted (e.g. "nearest payment is 6.17h clear", `0bd4672`; live curl table, next-session.md lines 45–52); not independently checkable here.
- Author says: CLAUDE.md "~24 pre-existing errors" from `static-backup/`. Consistent with `eslint.config.js` and `.gitignore`. HANDOFF.md's "dist/ ~24k errors" is contradicted by `eslint.config.js` line 21.
- Scout said CLAUDE.md went "from about 1,585 lines to about 35". Measured: 1,734 → 184 (1,585 is the deletion count; 35 is wrong).
- Scout said "67 of the latest 100 commits carry trailers". I measured 473/558 non-merge commits overall; did not re-measure the latest-100 window.

## Costs, limits, and what does not transfer

- Suits: a solo owner of a revenue-bearing small web app who acts as product owner and operator but not code reviewer, works in intense bursts, and can afford to spend about a fifth of commits on documentation. The heavy safety apparatus (do-not-touch tiers, human-only production writes, characterization tests first) is justified by real money and legal waivers.
- Costs: 125 docs-only commits; five full staleness sweeps in a month; three overlapping state docs re-synced every session; a 1,734-line always-loaded instruction file for months; empty CI re-trigger commits; operator-pending lists that outlive months.
- Limits: status docs written by the agent recorded false completion at least three times (M5, Stripe cutover, M5 features found dead in July). Prose rules without a test are not followed (writeAudit, 10-file cap). The hand-maintained gate map is repeatedly incomplete. The last status doc was wrong at HEAD because the final session (November) did not run the sync it had run after every July session.
- Transfers: (a) Batch 0 "reality reconciliation" of a spec before work; (b) a decisions register that records supersession and "why this reads like a bug but isn't"; (c) "corrections — do NOT re-derive" lists; (d) journey audits that check every client call has a server route; (e) converting each found bug class into a CI guard; (f) human-only irreversible actions recorded as scripts; (g) move-not-delete instruction splits with a reachability check.
- Does not transfer: Claude-memory references (opaque to anyone else); multi-agent audit scale (9–12 agents) assumes generous model budget; a repo with several humans would need real PR review, which this repo never uses.

## Notable excerpts

- "The mechanism by which this happened was per-batch scope reduction with deferral language ('deferred to focused follow-up batch'). The original M5 prompt explicitly required no scope drops; the directive was disregarded." (`docs/runbooks/m5-rework-plan.md` @f674074)
- "6. NO 'deferred' language in commits." (`docs/m5-rework-prompt.md` @f674074, rework rules)
- "The cited numbers refer to an internal counter the operator had been keeping in conversation, not committed to the file." (`docs/m4-discovery/decisions-register-reconciliation.md` line 3)
- "A future session will be tempted to 'simplify' this into a symmetric toggle; that would destroy evidence." (`docs/decisions.md` D15)
- "Most of what it found was not wrong numbers but instructions that would make a fresh session act wrongly." (`cb19c27`, 2026-07-27)
- "a second tier of features looks finished and is actually dead" (`docs/admin-workflow-audit-2026-07.md` lines 29–31)
- "The check stayed green because every CI run reproduced the same error state — zero real visual coverage of event content" (`docs/next-session.md` line 410)
- "Mutate every guard: break the code, watch the test fail, restore." (`tests/CLAUDE.md` line 6)
- "CLAUDE.md had grown to 1,734 lines and is loaded in full at the start of every session, most of it session logs that no longer inform any decision." (`3baa703`, 2026-11-10)
- "This split was authored 2026-10-28 and sat uncommitted in the working tree until now." (`3baa703`)
- "Always re-read `/api/sites` and `/api/events` live rather than trusting any doc, including this one." (`docs/next-session.md` line 82)
- "Exact count: `git log --oneline origin/main..HEAD` — do not trust a number written here, since every docs commit changes it." (`docs/next-session.md` line 5)

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Single living status/entry doc (`docs/next-session.md`) with DONE / what's left / operator-pending | P1, P3, P11, P12 | 2026-05-26 | in use, stale at HEAD | `98204e9`; next-session.md lines 3, 217, 231 |
| Long handoff reference + copy-paste fresh-session prompt (HANDOFF.md) | P9, P11 | 2026-04-20 | in use, large stale regions quarantined | `e0d49c2`; HANDOFF.md lines 1032, 1139 |
| CLAUDE.md as session log, then split into root + scoped files + archives | P4, P12 | 2026-05-06 / split 2026-11-10 | changed | `94ce2bd`; `3baa703`; PR #428 |
| Directory-scoped CLAUDE.md (worker/, tests/) | P4, P5 | 2026-11-10 | in use (new) | `worker/CLAUDE.md`, `tests/CLAUDE.md` |
| Read-only codebase audit before a rewrite (Phase 1: inventory, do-not-touch, open questions) | P5, P10 | 2026-05-06 | frozen reference | `docs/audit/00-overview.md` |
| Risk-tiered do-not-touch list mirrored into CLAUDE.md | P5, P10 | 2026-05-06 | in use | CLAUDE.md lines 91–134 |
| Test-gate map (path → locking tests), hand-maintained | P2, P5, P10 | 2026-05-06 | in use, often incomplete | `scripts/test-gate-mapping.json`; next-session.md line 119 |
| Decisions register with supersession and "why it looks like a bug" | P6 | 2026-05-06 | in use, gap May 27 → Jul 28 | `docs/decisions.md` |
| "Corrections — do NOT re-derive" lists | P6, P8 | 2026-07 | in use | next-session.md lines 35, 105, 267 |
| Batch 0 discovery / pre-flight reconciliation of each milestone prompt | P7, P1 | 2026-05-07 | abandoned with milestones | `80ee55d`; `docs/m7-pre-flight-verification.md` |
| Spec-vs-code gap inventory + programmatic completeness script | P1, P7, P10 | 2026-05-08 | abandoned after M5 | `dc65032`; `scripts/verify-m5-completeness.js` |
| Ban on deferral language / scope cuts | P3, P10 | 2026-05-08 | M5 only | `docs/m5-rework-prompt.md` |
| Per-milestone batch status board with sandbox vs live verify columns | P1 | 2026-05-26 | abandoned | `docs/m6-batch-tracker.md` |
| Milestone → numbered batches → one PR; ≤10 files; plan-and-proceed | P9 | 2026-05-06 | batching changed; cap broken | CONTRIBUTING.md; `23f841f` |
| Context-budget handoff commits | P9, P11 | 2026-05-25 | in use as session-close syncs | `4e065e5` |
| Multi-agent audits with adversarial cross-checkers | P7, P10 | 2026-04-21 (security), 2026-07-24 (journeys) | in use | `8144564`; `docs/admin-workflow-audit-2026-07.md` |
| Bug-class CI guards (real schema, no orphaned pages, static meta, host pin) | P2, P7, P10 | 2026-07-25 → 11-10 | in use | `tests/unit/schema/workerSql.test.js`; `tests/unit/admin/noOrphanedPages.test.js` |
| Mutation check of every new guard | P10, P2 | 2026-07 | in use (stated) | `tests/CLAUDE.md` line 6 |
| Durable lessons → standing rules | P2, P4 | 2026-05 | in use; rules accrete | CLAUDE.md lines 17–44 |
| Human-only production writes recorded as `scripts/*.sql`; operator-pending list | P10, P3 | 2026-04/05 | in use | CLAUDE.md line 19; `scripts/` |
| Visual regression with CI-only baselines via label bot | P10, P2 | 2026-05-07 | in use; costs re-trigger commits | `.github/workflows/capture-baselines.yml` |
| Staleness sweeps across all state docs | P8, P1 | 2026-06-30 | periodic; not run after the November session | `cb19c27`, `1c1821a`, `3040f76` |
| Superseded/historical banners instead of deletion | P12, P8 | 2026-07-27 | in use | `cb19c27`; `placeholder_guide.txt` |
| Parked-item doc with explicit un-park and close | P3 | 2026-07-27 | used once, closed | `docs/business-calendar-utc-skew.md` |
| Decisions and details in out-of-repo Claude memory | P6, P3 | 2026-06 | in use | next-session.md line 224 |
| In-app feedback table as work intake (no GitHub issues) | P3, P1 | 2026-04-25 | in use | HANDOFF.md lines 561, 676 |

## Open questions and thin evidence

- The milestone prompts (the actual intent documents) are not in the repo. How they were written (another model? by hand?) and how complete they were is unknown. Numbers like "M4 prompt #23" show they existed.
- Who discovered the premature M5 close is not stated ("A subsequent audit revealed…"). Inferred: the operator, within 20 minutes.
- The Claude memory files referenced 35 times cannot be inspected. Some decisions and deferral triggers live only there.
- `.claude/commands/feedback.md` is described in HANDOFF.md but untracked; its content is unknown.
- PR metadata covered 391 of 431 PRs (bulk API output truncated); template-use counts are from that sample.
- Model trailers are absent on ~70 squash-merged commits. Authorship there is inferred from style and PR "Generated with Claude Code" footers, not proven.
- Test counts (3,689) and lint state are the repo's own claims; I did not run anything.
- The Aug–Oct silence has no recorded explanation except that the CLAUDE.md split was authored 2026-10-28 and not committed until 2026-11-10. Open PR #431 (image performance) suggests work resumed.
