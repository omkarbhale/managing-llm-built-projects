# erpvarsha-star/forge-os-trial
A live bilingual (English/Hindi) attendance, HR and payroll app for one Indian forging plant (Expo/React Native app, a static HTML dashboard, Supabase Postgres + Deno edge functions, Google Apps Script bridges). One owner steered it, and Claude Code sessions wrote almost all of it in about four months.

## Studied
- URL: https://github.com/erpvarsha-star/forge-os-trial (public; default branch `claude/forge-os-backend-setup-7woj4t`; the repo has no `main` branch).
- HEAD studied: `4561716` (2026-12-09 12:44 UTC, "docs: APK-149 verified — Chatbot + Select All + VFL5467 all shipped").
- Clone: full clone (repo size 6,250 KB from `gh-axi api repos/erpvarsha-star/forge-os-trial --jq .size`), at /tmp/claude-1000/s/562493055157/scratchpad/repos/erpvarsha-star-forge-os-trial.
- Date of study: 2026-12-09.
- Sources:
  - git history on all branches (588 commits on HEAD, 70 remote branches);
  - every control file at HEAD and at key commits (CLAUDE.md at 233 revisions, PENDING.md at 248 revisions);
  - GitHub: both issues (#10, #11, read in full), the full list of 106 pull requests, review counts for every PR number 1–108 (scripted, 0 formal reviews found), PRs #1, #3, #77 and #108 read in full, metadata for #9, #28, #35, #61, #82 and #83, and all 6 issue/PR comments posted under the owner's account. The comment authors across the repo are netlify[bot] 87, dependabot[bot] 7 and erpvarsha-star 6 (`gh-axi api 'repos/.../issues/comments?per_page=100'`).
- Personal names of plant employees appear in the repo's files. This file refers to people by role or employee code only.

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 611 tracked files. Without `reference/` and lockfiles: TS 15,868 lines, TSX 17,016, SQL 19,246 (148 SQL files under `scripts/`, 136 of them `PATCH_*`), Apps Script 6,430. There are also 18 edge functions (plus `supabase/functions/_shared`) and 7 role groups of screens. The scout's "3.5 MB of JS/TS" probably counted package-lock/JSON; my line counts are lower | `git ls-files -z -- '*.ts' ':!reference/**' \| xargs -0 cat \| wc -l`, and the same for other extensions |
| Long-lived | First commit 2026-08-02 (`0527bb3`), last 2026-12-09. About 4.25 months, active on 58 distinct days. Commits per month: Aug 106, Sep 113, Oct 175, Nov 179, Dec 15. No commits from 2026-11-22 to 2026-12-06 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `git log --since=2026-11-22 --until=2026-12-05` returns 0 |
| Mostly model-written | 588 commits. Authors: `Claude <noreply@anthropic.com>` 513, erpvarsha-star 64+1, dependabot[bot] 7, `Kimi Code` 3. Of the 65 owner-authored commits, 55 carry Claude markers (Co-Authored-By or Claude-Session); the other 10 are squash merges of agent PRs, the 9 Dec CLAUDE.md shrink and two Apps Script imports. Trailer lines: Sonnet 5 279, Sonnet 5.5 149, Sonnet 4.6 69, Opus 5 67, Opus 5.5 49, plain "Claude" 48, Fable 5.2 5, Haiku 4.5 2, Kimi Code 2. 123 of the latest 100 commit bodies contain `claude.ai/code` (squash bodies carry several). About 97% of commits carry an agent marker | `git shortlog -sne HEAD`; `git log --format=%B \| grep -iE '^co-authored-by:'`; awk classifier over `git log --author=erpvarsha` |
| One person / tiny team | One human account (erpvarsha-star). The other actors are agents and bots | shortlog above. The repo's own files describe one owner, HR and plant staff as users, not as developers |

Verdict: large, mostly model-written and run by one person. Long-lived is a near miss at about 4 months, with a two-week silence in late November. It qualifies as a near-miss case that shows one practice very clearly: a single ever-growing instruction and state file, then an emergency split of it.

## What the project is
- Purpose: in the README (`README.md@4561716` L1–6), "Plant intelligence system for **Varsha Forgings Pvt Ltd** (VFPL) — 109 employees, 7 roles, 3 rotating shifts". It replaces paper registers, WhatsApp coordination and Google Forms. The work narrowed in October to "Goal 1": make the app the system of record for salary and leave, and retire the parallel Google Sheets (`SHEETS_RETIREMENT.md@4561716` L1–8; `HANDOFF_KIMI_29Oct2026.md` §1).
- Architecture, per `CLAUDE.md@4561716` L39–48:
  - Expo SDK 51 app with file-based routing under `app/(owner|plant-head|hr-admin|manager|supervisor|security|worker)/`;
  - NativeWind and i18next (`i18n/en.json`, `i18n/hi.json`);
  - Supabase Postgres with RLS. The schema of record is `scripts/FINAL_SCHEMA_02Aug2026.sql`, and every change after it is an additive `scripts/PATCH_NN_*.sql` file;
  - 18 Deno edge functions in `supabase/functions/` (plus `_shared`) (payroll-run, fraud-detector, reminders, hr-help-chatbot and others);
  - a payroll engine in `lib/payroll/*`, vendored into `supabase/functions/payroll-run/lib/` with a "VENDORED COPY ... do not edit here" header;
  - a static `dashboard/index.html` on Netlify;
  - Apps Script files (`scripts/*.gs`) plus a snapshot of the legacy sheet system under `reference/hr-os/`.
- Release: each push builds an Android APK in `.github/workflows/build-apk.yml` and publishes it as release `apk-N`. The owner installs "latest" (`CLAUDE.md` L144–149).
- Note: the README is a scaffold from 2026-08-03/08-12 (last changed `42b6017`, 2026-08-12) and is now largely stale (see P8).

## The management surface
| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Claude instruction and decision file | `CLAUDE.md` | "Active locked rules, architecture, schema, guardrails, standing owner decisions" (L10) | 191 lines / 14 KB. Peak 4,067 lines / 407 KB at `4a1b887` | `f52b1d4` 2026-08-09 (Claude, "CLAUDE.md handoff") | `f67cadb` 2026-12-09 | Claude (233 revisions); the shrink was committed under the owner's account | Yes, rebuilt 9 Dec |
| State and resume file | `PENDING.md` | "RESUME STATE block, active work, open owner decisions" (CLAUDE.md L11) | 98 lines. Peak 2,938 lines / 321 KB | `cd4969a` 2026-08-12 | `4561716` 2026-12-09 | Claude (248 revisions) | Yes, every session |
| History ("why") store | `ARCHIVE.md` | "Closed / superseded history — the "why" record"; "**Never binding. Never a to-do.**" (CLAUDE.md L12) | 7,791 lines / 772 KB | `49e651d` 2026-11-10 | `f67cadb` 2026-12-09 | Claude; the 9 Dec move was committed by the owner | Append-only dump |
| Rules for non-Claude agents | `AGENTS.md` | "House rules for any coding agent (Copilot, Kimi Code, human)" | 44 lines | `fe742e4` 2026-10-21 | `100e8b6` 2026-10-29 | Claude | No, stale since 29 Oct |
| Vendor handoff | `HANDOFF_KIMI_29Oct2026.md` | Kimi Code's handoff: goal, completion contract, builds, open decisions | 142 lines | `90d765d` 2026-10-29 (Kimi Code) | `100e8b6` 2026-10-29 (Claude corrections) | Kimi Code, then Claude | No (frozen) |
| Early handoff | `HANDOFF_SUMMARY.md` | 31 Aug "Build 22–23" summary for sharing | 113 lines | `f211881` 2026-09-02 | `100e8b6` 2026-10-29 (marked "SUPERSEDED") | Claude | No, superseded |
| Goal checklist | `SHEETS_RETIREMENT.md` | Goal-1 checklist: 19 sheet/process rows × in-app replacement × remaining-to-retire, scope bands P0 and parked | 122 lines | `0482a0c` 2026-10-29 (PR #32, from Kimi Code) | `100e8b6` 2026-10-29 | Kimi Code, then Claude | No, never updated after 29 Oct |
| Gap audit | `scripts/FY2026_27_GAP_AUDIT.md` | Verified sheet-vs-app data gaps | 99 lines | 2026-10-29 | 2026-10-29 | Kimi Code / Claude | No |
| Runbook | `ForgeOS_Activation_Runbook_02SEP2026.md` | 4 owner-run "blockers" with times ("Prepared by: CODE (Claude Code Agent)") | 298 lines | `5512f89` 2026-09-02 ("Task 1 (ACTIVE QUEUE #13)") | same | Claude | No |
| Payroll gate reports | `scripts/PAYROLL_TEST_SEP2026*.md`, `PAYROLL_SIM_SEP2026_RERUN_RESULTS.md`, `OCT2026_PRE_RUN_REHEARSAL_30Oct2026.md` | Compare the app's payroll with the real September payouts; October pre-run rehearsal | 66–353 lines each | 2026-10-20 to 2026-10-30 | same | Claude | No (point-in-time) |
| Golden regression test | `scripts/payroll-engine.sept2026.test.ts` plus 16 other `scripts/*.test.ts` | Fixtures are "the ACTUAL payouts from the legacy HR OS sheets" (file header) | 17 test files | 2026-10-20/21 | ongoing | Claude | Yes, run in CI |
| CI | `.github/workflows/ci.yml` | tsc against a "baseline" of 7 errors, i18n check, every `scripts/*.test.ts` | 54 lines | `05a541c` 2026-11-07 (PR #61) | 2026-12-09 | Claude | Yes |
| APK build / deploy workflows | `.github/workflows/build-apk.yml`, `deploy-functions.yml`, `deploy-dashboard.yml`, `codeql.yml` | Build and deploy | 190 / 29 / 64 / 40 lines | 2026-08-03 to 2026-11-07 | 2026-12-09 | Claude | Yes |
| PR / issue templates, Dependabot | `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/*`, `.github/dependabot.yml` | Testing checklist (tsc baseline, i18n, test counts) plus a "Payroll / Supabase impact" box | 33 / 74+45 / 19 lines | `05a541c` 2026-11-07 | same | Claude | Template exists. Issues unused after it was added |
| Issues with `agent-task` label | GitHub issues #10, #11 | "[Agent 1]/[Agent 2]" build tasks, each saying "Read AGENTS.md first" | 2 issues | 2026-10-19 | closed 2026-11-12, 0 comments | owner account | No, used once |
| Notion "Brain" sync | PR #1 (`.github/workflows/sync-to-notion.yml`, `scripts/sync_notion.py`) | Mirror CLAUDE.md/PENDING.md to Notion pages | — | PR opened 2026-08-26 | closed unmerged 2026-11-12 | Claude | Abandoned |
| Bots | netlify[bot] (87 comments), dependabot[bot] (7 merged commits, ~35 PRs) | Deploy previews; dependency bumps | — | — | — | bots | Yes |
| Squash-merged agent branches | 46 `claude/*`, 11 `ccr-*`, 2 `kimi/*`, `review-noop` | One branch per task or session | 70 remote branches; 53 not ancestors of HEAD (most were squash-merged) | — | — | agents | Ongoing |

Not present: ADR/RFC directories, a roadmap file, a backlog tool (.beads, .taskmaster), `.claude/` commands or skills, `.cursor` rules, CODEOWNERS, review bots (CodeRabbit and similar), a link checker or doc-drift checker. The product specification ("ForgeOS Master System Definition v1.0", README L8) and the chatbot spec ("hros correction.md", `PENDING.md` L94) live outside the repository.

## How work flows
- **Unit of work = one owner conversation turn.** The owner talks to a Claude Code session (cloud sessions; `Claude-Session: https://claude.ai/code/session_...` trailers; `ccr-*` branch names). Decisions arrive in chat. A locked rule makes the session write them down "the moment Yash gives it, in this file, before doing anything else" (`CLAUDE.md` L32; first added 27 Sep "after Yash caught this file re-asking a question he had already answered", pre-shrink `CLAUDE.md@4a1b887` L189–193).
- **Sizing:**
  - Owner rule of 13 Nov: "ONE issue at a time, ONE question, with time estimates" (`CLAUDE.md` L165; `218bc57`).
  - The 14 Nov "close-out plan" grouped work into four "waves" by who must act: Claude alone without an APK, Claude with an APK, owner/HR, decisions only (pre-shrink `PENDING.md@4a1b887` L1023–1067).
  - On 21 Nov there was a numbered 9-item plan: "Resume at item 5" (`PENDING.md@4a1b887` L105–228).
- **Handing out:**
  - The main session must "Delegate all code/research/deploy to Sonnet agents (`model:"sonnet"`). Claude plans, briefs, verifies ... Never hand-edit code in-session" (`CLAUDE.md` L30). The rule came from an owner decision on 8 Oct and was restated on 20 Oct "after Claude hand-edited `payroll-run/index.ts` itself" (pre-shrink L158–181).
  - Other vendors got `AGENTS.md` and GitHub issues labelled `agent-task` (#10, #11, 19 Oct).
  - Kimi Code worked on branches `kimi/leave-system-v1` and `kimi/per-category-pay-runs` (PRs #34, #35) between 27 and 29 Oct.
- **Review:**
  - No GitHub review exists. A script over PRs 1–108 found 0 formal reviews. PRs are opened and merged under the owner's account.
  - Of 62 merged owner-account PRs on the first API page, the median time from creation to merge is 0 minutes and 39 were merged in under 10 minutes (`gh-axi api 'repos/.../pulls?state=all&per_page=100'`, jq over `merged_at - created_at`).
  - Inferred: the agent creates and merges PRs itself through the owner's GitHub connector. The 6 comments under the owner's account are agent-written, for example PR #67's "Declining this one deliberately — not stale, not unreviewed", which ends with "_Generated by [Claude Code]_".
  - Verification is done by the main model session: it re-runs gates, re-reads diffs and runs live SQL probes. For larger items an "Opus review" was requested ("OPUS VERDICT: APPROVE WITH CHANGES", `ARCHIVE.md` L6619; owner: "approved but need claude opus to confirm also", L3493).
- **Merge and deploy:**
  - Squash-merge into the authoritative branch. Edge functions deploy via the `deploy-functions.yml` workflow or Supabase MCP.
  - SQL patches are applied live, either by the agent with owner approval in chat or by the owner in the SQL Editor (`AGENTS.md` rule 1).
  - The APK builds on push. A session then writes "APK-N verified" into PENDING.md (`4561716`).
- **Session end:** "End every job with a full brief: what was asked · steps run · what Claude verified vs an agent claimed · live/merged/draft/untested · numbered open questions" (`CLAUDE.md` L31). Then the RESUME STATE block at the top of PENDING.md is rewritten (rule of 29 Oct: "7am IST restart + record progress at every stage", `30f3c34`).

**Walk 1: HR Help Chatbot (6–9 Dec 2026).**
1. Intent: the owner's external note "hros correction.md". PENDING.md recorded a "Next task — HR Help Chatbot" spec with table columns, cron times, model and a guardrail ("Verify OpenRouter is live ... BEFORE delegating the build to a Sonnet agent") (`PENDING.md@4561716` L94–96).
2. The 9 Dec shrink commit `f67cadb` landed first. The work then ran on branch `claude/wonderful-lamport-r7y7fo` and went in as PR #108 (https://github.com/erpvarsha-star/forge-os-trial/pull/108): 15 files, +1,226. Its body has a template-free summary and an unchecked "Test plan" of 8 boxes. It was created 10:22 UTC and merged 11:03 UTC. The only comments are netlify[bot] previews and there is no review.
3. Follow-up `736b756` "remove temp CI branch trigger post PR#108 merge; fix VFL5467 auth metadata".
4. A Select All feature was cherry-picked from the orphan branch `ccr-84c293c0-fxl8s4` (`6585974`).
5. The new RESUME STATE (`4561716`) declares "All three features SHIPPED ✅". It lists cron jobs "live" and "0 new TS errors".
6. All 8 test-plan boxes in PR #108 remain unchecked on GitHub, and the evidence is the agent's own narrative. Meanwhile the "Next task — HR Help Chatbot" heading was left in the same file below the "shipped" block (L94).

**Walk 2: the CLAUDE.md archive split and its audit (10 Nov 2026).**
1. `49e651d` (Sonnet 5, on branch `ccr-9feb6882-let9qi`, "never raised as a PR") moved 4 "fully superseded" sections to a new ARCHIVE.md: CLAUDE.md 3,082→2,904 lines, PENDING.md 2,009→1,975.
2. The same day, an Opus 5 session audited it (`a24891e`; PR #77 https://github.com/erpvarsha-star/forge-os-trial/pull/77, merged 73 minutes after opening). The audit found that the split had archived four live guardrails: no DELETE policies, the PATCH_12 RLS rationale, the RoleGate second auth layer and the deviceId invariant, each "at ZERO occurrences in the post-split CLAUDE.md". It restored them and rescued three unchecked items hidden inside "found and fixed" sections ("Unchecked items: 26 before, 26 after").
3. The audit added the "three-file contract" and a 4-step "archiving discipline", and `c139c6b` added "When to read ARCHIVE.md" triggers plus a session-start protocol.
4. The 9 Dec shrink (`f67cadb`) then broke parts of that discipline (see P3, P4 and P8).

## Findings by problem

### P1 Cannot tell what is done
- **What they do:** a single "RESUME STATE" block at the top of PENDING.md is the only current status: "Read PENDING.md's top RESUME STATE block first — the only current one" (`CLAUDE.md` L19). Status is expressed with emoji markers (✅ shipped, 🟡 partial, 🔴 blocking, ⏳ waiting) and the labels "live / merged / draft / untested" that every end-of-job brief must use (`CLAUDE.md` L31). For the goal, `SHEETS_RETIREMENT.md` gives a 19-row table with ✅/🟡/⬜ per sheet and a "Remaining to retire" column.
- **Evidence:**
  - Blocks were stacked rather than replaced. Before the shrink there were 25 dated RESUME STATE / IN-FLIGHT headers, now under `ARCHIVE.md` L4917–7763.
  - Some were mislabelled. The 10 Nov audit relabelled a bottom banner "RESUME STATE 2 Nov (latest)" that was "four days OLDER than the top block and would mislead a session searching for 'latest'" (`a24891e`).
  - `de8413e` (13 Nov): "The 13 Nov session's own RESUME STATE block ... were committed to an unmerged work branch ... A fresh session would have read superseded state."
- **Countermeasure: "Verify live, never recite."** Before quoting headcount, versions, cron health and the like, the session must query live systems (`CLAUDE.md` L21; pre-shrink L63–67: "A cron showing `active` is not proof it delivered; a deploy call returning success is not proof the deployed source matches the repo (fetch it back and grep)").
- **Cost:** 359 of 588 commits (61%) touch CLAUDE.md, PENDING.md or ARCHIVE.md; 233 (40%) touch only markdown (`git log --format=%h -- CLAUDE.md PENDING.md ARCHIVE.md | wc -l`; awk over `--name-only`). Docs-only PRs are common: #45–#49, #52, #54–#60 and #95 are "Record ..." or "Docs: ..." PRs.
- **Where it breaks:** the status is narrative prose that only a model (or a very patient human) can read. A session's "done" claims are self-reported. The 6 Dec block says "Everything else in both files checked ... no stale claims found" while listing a bug fixed two weeks earlier as still open (P8).

### P2 A fix keeps coming back
- **What they do:** "Live code invariants (each was a real bug once — do not undo)" (`CLAUDE.md` L136–142). "Keep the *reason* attached to the rule", because "the IST-date, Shift 4/5 tie-breaker and approved-leave regressions happened: the rule survived, but the *reason* was removed, so a later session 'simplified' it away" (pre-shrink `CLAUDE.md@4a1b887` L42–44). ARCHIVE.md read-trigger 3 says: "A bug smells familiar ... Check whether it is a recurrence before root-causing from scratch" (now at `ARCHIVE.md` L4680).
- **Evidence that the problem occurs:**
  - Stray "noop" commits under the owner's account blanked `supabase/functions/payroll-run/index.ts` to one line four times on 20 Oct: `ab7c907`, `d825fa1`, `d7bc15b` (−281 lines each), `28c2cbc` (−267) and `3ca8725` (−104), all on `claude/payroll-lifecycle`, plus 2 on `review-noop`. ARCHIVE records "blanked `payroll-run/index.ts` to `x` again, same as `ab7c907`" (L1778). The cause was listed as open ("source of the stray 'noop' commits", L1610) and the guard became a pre-deploy diff ritual: "if the repo file is 1 line/'x', the stray-noop incident happened again" (L1590). I found no recorded resolution.
  - An employee's PIN was fixed three times: on 30 Sep, then "re-fix CON24 PIN" (`8c1c23e`, 6 Oct), then "Fix the real cause of CON24's repeat PIN breakage (PATCH_73)" (`e5c1806`, 6 Oct). The body says the shared `reset_employee_pin()` "only ever implemented the VFL-style formula", which earlier sessions had wrongly taken for "a stale SQL Editor query", "so every HR reset silently gave him the wrong PIN". Inferred from that body: the earlier fixes corrected his PIN and the `HR_reset_pin.sql` script, not the shared function.
  - The payroll AI review was fixed three times in three days: PR #78 "drop deprecated temperature param" (12 Nov), PR #81 "token cap too low for a thinking model" (12 Nov), and `6bfc96e` "stop false 'concern'" (14 Nov).
  - The 5S generator went Gemini → DeepSeek → OpenRouter → fallback chain → trimmed to 3 models in five commits on 13 Nov (`17fcdba`, `99e3987`, `dbe0465`, `faaec8d`, `3fd33ae`). The feature had "never worked" (`4a586b4` subject: "5S table is empty (feature never worked)").
  - IST: "this has now been corrected three times; do not make it a fourth" (pre-shrink `CLAUDE.md@4a1b887` L228–229), plus the 27 Sep audit that fixed 16 files (`c3e2c6e`). Shared helpers `lib/istDate.ts` and `supabase/functions/_shared/istDate.ts` now exist (verified present at HEAD). App code mostly complies: 12 `new Date()` uses in `app/ hooks/ components/`, all `.toISOString()` timestamps except `components/SafetyTip.tsx` L14 `new Date().getDay()`.
  - Files most touched by fix commits: `i18n/*.json` 22 each, `app/(worker)/home.tsx` 15, `hooks/useAttendance.ts` 12, `components/CheckInCard.tsx` 12 (`git log -i --grep=fix --name-only`).
- **Oracle:** `scripts/payroll-engine.sept2026.test.ts`, whose fixtures are the actual September payouts. Its assertion counts grew: "58/0" (Oct) → 87 → 101 → "105/0" (`ARCHIVE.md` L3732, L3757, L3759). CI (from 7 Nov) runs every `scripts/*.test.ts`.
- **Where it breaks:** the oracle covers the engine, not the feed loader. October payroll was finalized after verification "four ways, all consistent" (`ARCHIVE.md` L4505–4514) but underpaid "89 of 91" staff and workers, because `loadFeeds()` read `attendance_records` unpaginated and PostgREST silently capped it at about 1,000 of 2,731 rows (`ARCHIVE.md` L4533–4560; PR #83). A pagination test (`scripts/payroll-pagination-correction.test.ts`) was added afterwards.

### P3 Deferred things vanish
- **What they do:**
  - PENDING.md began on 12 Aug as "a living checklist grouped by who is blocked: Yash-blocked, needs-a-decision, untested-on-device, known code gaps, and done" (`cd4969a` body), with "`[x]` only when verified, not merely written" (`PENDING.md@cd4969a` L3–4).
  - Archiving discipline step 1: "grep it for `- [ ]`/'still open'/'not yet'/'not done'/`⏳` and lift every hit to PENDING.md" (`CLAUDE.md` L14).
  - Deferrals are labelled explicitly ("DEFERRED (owner, 29 Oct)", `SHEETS_RETIREMENT.md` L61).
- **Evidence that the problem occurs (strong):**
  - The 9 Dec shrink moved PENDING.md from 2,938 lines to 69. Unchecked `- [ ]` items went from 26 in PENDING.md to 0, and ARCHIVE.md now holds 29 (`grep -c -- '- \[ \]'` on `f67cadb^:PENDING.md`, HEAD PENDING.md, HEAD ARCHIVE.md). CLAUDE.md labels ARCHIVE.md "Never binding. Never a to-do." (L12), and ARCHIVE.md opens with "Nothing here is a to-do." (L3).
  - These dated deferrals now appear only in ARCHIVE.md, with 0 hits in CLAUDE.md and PENDING.md:
    - "November Extras report ... **Build it the first week of December**" (pre-shrink PENDING L189–197);
    - "December encashment" of unused leave on 31 Dec 2026 (`ARCHIVE.md` L3468, L6639);
    - "OD / C-off paid-day mapping: DEFERRED ... freeze when we see October salary calculation in November" (`ARCHIVE.md` L3502). I found no closure for it;
    - "OTA silent updates (EAS Update) — deferred by agreement".
  - The 6 Dec cleanup block (still in PENDING.md L30–88) says "Nothing carries forward from this cleanup pass". It treated "everything below line ~260" as "deliberately historical ... not re-read line-by-line" (L37–40).
  - The earlier audit `a24891e` had found exactly this failure: three unchecked items and one open follow-up "inside sections titled 'found and fixed'".
  - An owner decision of 26 Nov (an employee reactivation) and a login fix exist only on the unmerged branch `ccr-7a21c62b-uohrif` (`44e4555`, `c8013d6`). The HEAD control files have no record of the reactivation (`git grep VFL1441 HEAD -- CLAUDE.md PENDING.md` returns nothing; ARCHIVE mentions only the older deactivation).
- **Cost:** recurring reconciliation passes. Sixty-one commits match "reconcil|stale|clean-up|supersed|relabel|rescue|orphan". One example: "FOUR STALE ITEMS CLOSED WITH LIVE EVIDENCE (they were listed as open but are not)" (pre-shrink PENDING L955).
- **Where it breaks:** deferred items live in narrative, not in a tracker. Archiving by line range and declaring the archive "not a to-do" silently retires any deferral that was not lifted first.

### P4 The instructions keep growing
- **What they do:** CLAUDE.md is the single binding rule file. Every owner decision was appended to it as a dated section ("Owner answers of 29 Oct 2026 (night) — recorded the moment given"; 60+ such headers in pre-shrink `CLAUDE.md@4a1b887` L938–3994). Two shrinks followed:
  - 10 Nov: archive 4 sections, then audit and restore guardrails;
  - 9 Dec: a "Token-reduction split", `f67cadb` "shrink CLAUDE.md 4068->191 lines, move history to ARCHIVE.md", with CLAUDE.md L78–81 saying "now in ARCHIVE.md **verbatim** (nothing dropped)".
- **Evidence:** CLAUDE.md line counts per revision are in "Instruction files in detail" below. Growth was roughly linear at about 30–40 lines a day of active work, peaking at 4,067 lines / 406,640 bytes. Before the shrink, CLAUDE.md + PENDING.md came to about 728 KB, all of it designated "read at session start" in part.
- **Conservation check (mine):** comparing the unique non-blank lines of `f67cadb^:CLAUDE.md` with the union of post-shrink CLAUDE/PENDING/ARCHIVE gives 77 of 3,467 missing; PENDING.md's lines were fully conserved (0 missing). The missing lines are the three-file contract text, the session-start protocol and the paste-in starter prompt; the archived block is labelled "lines 100-349" (`ARCHIVE.md` L4661). CLAUDE.md L25 says "(Full paste-in starter prompt text lives in ARCHIVE.md.)", but `grep -n 'Forge OS session start\|starter prompt' ARCHIVE.md` finds nothing. So the shrink condensed, rather than moved, the very rules about how to move things.
- **Result:** total control text grew. At HEAD it is CLAUDE 191 + PENDING 98 + ARCHIVE 7,791 = 8,080 lines, against 7,940 before the shrink. The shrink cut what is loaded by default, not what exists.
- **Cost:** two audit passes, several hours of agent time and one restored-guardrail incident.
- **Where it breaks:** the "When to read ARCHIVE.md" triggers now live inside ARCHIVE.md (L4663) while CLAUDE.md L23 only says "unless a trigger fires". A session cannot see the triggers without opening the file it is told not to open.

### P5 Cannot tell which part a change belongs to
- **What they do:**
  - CLAUDE.md names the authoritative schema file and lists tables that "DO exist" and "do NOT exist (old-code references)" (L60–64).
  - Paired-file rules: the IST helpers are split frontend/edge/SQL (L33). `lib/istDate.ts` and `lib/serverClock.ts` "must always change together" (pre-shrink PENDING L880–883). Vendored payroll copies carry a "do not edit here; edit the source and re-vendor" header (`supabase/functions/payroll-run/lib/engine.ts` L1).
  - RLS: "FINAL_SCHEMA is the schema, NOT the policy" (L131–134).
- **Evidence:** the RLS rule exists because diffing live against FINAL_SCHEMA "shows a mismatch — **do NOT revert it**". This boundary confusion was nearly re-introduced by the 10 Nov split, which archived it (`a24891e`).
- **Where it breaks:** no CI step checks that the vendored copies match the source (`ci.yml` has only tsc, i18n and tests). The check depends on a session diffing by hand ("vendored-copy diffs (clean — header + `.ts` specifiers only)", `HANDOFF_KIMI_29Oct2026.md` L28).

### P6 Decisions do not persist
- **What they do:**
  - The "record a decision the moment Yash gives it" locked rule (`CLAUDE.md` L32).
  - 🔒 markers for locked rules; an "Owner decisions (Nov 2026, all 🔒)" list.
  - "Decided business rules (do not relitigate)" in `AGENTS.md` L23.
  - Closed decisions carry anti-reopen text: "Staying on Free ... closed decision; do not re-raise Pro unless usage approaches limits" (`CLAUDE.md` L54). Dependabot PRs are closed "each with a reason comment ... so the label cannot mislead a later reader" (`3052fc1`).
- **Evidence that the problem occurs:**
  - The rule itself was added "after Yash caught this file re-asking a question he had already answered — VFL5463 was wrongly flagged as a duplicate" (pre-shrink L189–192).
  - "NO production questions until Goal 1 is complete (owner, 14 Nov 2026 — said TWICE)" (`ARCHIVE.md` L5621).
  - IST quoting was corrected three times.
  - "BUNG/Consultant exposure — ALREADY CORRECTED LIVE, 20 Nov 2026, by a session that never recorded it ... Found by the Phase-1 investigation agent, not by this file" (pre-shrink PENDING L290–294). The same event appears as "PATCH_140 (retroactive record) ... never documented until a 21 Nov investigation found it" (pre-shrink CLAUDE L3993–3994).
- **Contradictions between decision stores:**
  - `AGENTS.md` L32–33: "finalized runs are immutable — corrections via adjustment runs only". Yet PATCH_139 disabled the immutability trigger and rewrote 87 finalized `pay_run_items` on owner approval (`ARCHIVE.md` L4560–4570).
  - `AGENTS.md` L13–15: "Payroll math is frozen ... Do not change calculation logic". Yet `lib/payroll/engine.ts` changed 5 times after it was written (`38ca865`, `06bf0cc`, `a04d55f`, `bb6b2c1`, `a31209b`, 31 Oct–4 Nov), each on owner decisions. AGENTS.md was not updated.
- **Cost:** decision sections made up most of CLAUDE.md's growth (P4).
- **Where it breaks:** decisions recorded on branches that never merged are lost (`ccr-7a21c62b`, P3). Two decision files for two audiences diverge.

### P7 The product drifts from the intent
- **What they do:** in late October they wrote a goal with a completion contract and scope bands (see "Intent and status"). The written intent was reinforced by owner scope rules: "Production sync is an ADD-ON (Goal 2), never a payroll dependency; no production questions until HRMS + payroll is complete" (`CLAUDE.md` L171–172). The legacy system is kept as a reference implementation (`reference/hr-os/`, PR #15) and as a numeric oracle: the payroll gate simulation against the September actuals failed (PR #28, "verdict FAIL") and was re-run after owner answers (PR #29).
- **Evidence that drift occurred:**
  - The README's intent ("Google Sheets stays the source of truth for the Employee Master", README L67–71; step 5 "Paste `scripts/MigrateToSupabase.gs`") is the opposite of Goal 1, where the "`scripts/MigrateToSupabase.gs` must stay UNINSTALLED" (`SHEETS_RETIREMENT.md` L39).
  - The early "HANDOFF_SUMMARY" (31 Aug) declared "Everything else is done" (L113) for features later found never to work: 5S had 0 rows until 13 Nov, and push needed an EAS projectId (`ARCHIVE.md` L962).
- **Where it breaks:** the master product definition and the newest spec are outside the repo, so the repository alone cannot show product-versus-intent beyond Goal 1.

### P8 Documents drift from the code
- **What they do:** "Notes here are 'true when written'" (pre-shrink L65); "Treat every date in it as 'true when written'" (ARCHIVE). They run periodic reconciliation passes (10 Nov, 13 Nov, 14 Nov, 21 Nov, 6 Dec, 9 Dec) and use self-dated headers ("last updated 9 Dec 2026 · 191 lines", `CLAUDE.md` L1).
- **Checks I made at HEAD:**
  - **Stale "still open" item.** `PENDING.md` L59 lists "The 720-minute late-calculation off-by-one" as "correctly still open". The fix `5f9df6b` (2026-11-21, "Fix 720-minute boundary") is an ancestor of HEAD, and `lib/istDate.ts` L26 reads `return diff >= 720 ? 0 : diff`. The block was written on 6 Dec by a pass that "cross-checked every 'NOT done' / '🔴' / '⏳' flag".
  - **Stale "Next task".** `PENDING.md` L94 still shows "⏭️ Next task — HR Help Chatbot" below the block saying it shipped.
  - **Removed file still cited.** `CLAUDE.md` L61 says "**never** `types/database.ts` (old schema)", but that file was deleted on 2026-08-12 (`069fcc7`). Harmless but stale.
  - **Wrong pointer.** `CLAUDE.md` L25 points to a starter prompt that is not in ARCHIVE.md (P4).
  - **References to a section that no longer exists.** `ci.yml` and `.github/pull_request_template.md` cite "CLAUDE.md's tsc baseline convention"; after the shrink CLAUDE.md mentions tsc only in passing (L30), with no baseline of 7.
  - **Stale test count.** `AGENTS.md` "Regression suite passes (58 assertions)" (L42), while the suite reached "105/0" by 4 Nov (`ARCHIVE.md` L3759).
  - **Stale README** (last edited 12 Aug): "six Edge Functions" (18 exist); schema "in supabase/migrations" while CLAUDE.md says `scripts/FINAL_SCHEMA_02Aug2026.sql` is authoritative.
  - **Earlier example.** CLAUDE.md's PATCH_138 section said "NOT deployed" for 3 weeks after deploy, found and fixed on 6 Dec (`4a1b887` body).
  - **Claims that held:**
    - `components/RoleGate.tsx` is referenced 3 times in each of the 7 role `_layout.tsx` files;
    - `lib/deviceId.ts` exists and documents replacing `Constants.deviceId`;
    - `HALF_DAY_MAX_HOURS = 4` (`lib/workingHours.ts` L18);
    - `PRESENT_STATUSES` and `isPresentStatus` exist in `constants/index.ts` L47–48. There is one inline re-listing, `['P','L','HL']`, in `app/(manager)/reports.tsx` L98 and L111, which breaks the "never re-list inline" rule.
- **Cost:** about 61 reconciliation-type commits. HANDOFF/KIMI files were corrected under "Kimi-file corrections needing owner permission" (`100e8b6`).
- **Where it breaks:** nothing mechanical checks the docs. Every reconciliation is a model reading prose against live systems, and the passes themselves introduce new stale claims.

### P9 Work is badly sized or handed out
- **What they do:**
  - "One task = one branch = one PR" (`AGENTS.md` rule 5).
  - Delegation to Sonnet subagents with the main session verifying.
  - "Build once — one canonical implementation per feature" (`SHEETS_RETIREMENT.md` L118).
  - Numbered one-at-a-time plans.
  - Session-start step 2 has the session confirm the branch itself, "the Branch line above has been stale before" (`CLAUDE.md` L20).
- **Evidence that the problem occurs:**
  - Orphaned work: `49e651d` was "on branch ccr-9feb6882-let9qi, which was pushed but never raised as a PR" (PR #77 body), and a 13 Nov record was rescued "from an unmerged work branch" (`de8413e`). The 26 Nov work on `ccr-7a21c62b-uohrif` was never merged.
  - Kimi Code's handoff reports a "two-assistant worktree collision" caught by verification (`HANDOFF_KIMI_29Oct2026.md` L111).
  - The 2-issue `agent-task` experiment was closed without comment 24 days later.
  - Very large PRs: PR #9 is +4,023 across 39 files and PR #108 is +1,226 across 15. Both were merged without review.
- **Where it breaks:** handoffs between sessions and vendors depend entirely on the RESUME STATE prose being merged to the authoritative branch.

### P10 Cannot trust the output
- **What they do:** layered self-verification, with no human code review.
  - "what Claude verified vs an agent claimed" is a mandatory brief field.
  - The mandated safety protocol is "verify from ≥2 sources → read-only dry-run → review-only PR → transaction + preview + rollback in SQL → nothing auto-applied → full gate on every branch" (`HANDOFF_KIMI_29Oct2026.md` L110).
  - Larger items get an Opus review.
  - CI checks tsc ≤ 7 errors, i18n and 17 test scripts.
  - The owner is shielded from technical decisions: "Claude DECIDES technical questions (report in one line); only business/money/people/policy go to the owner" (`CLAUDE.md` L170; `3052fc1`).
- **Evidence it caught things:** the PATCH_111 dry-run "caught a wrong approach before it shipped"; PATCH_137 "advance recovery had NEVER worked — wrong JSON key casing", caught "minutes before finalize" (pre-shrink PENDING L479).
- **Evidence it failed:**
  - October payroll was "Verified live, four ways" and still underpaid 89 of 91 (P2).
  - A session applied a live payroll correction on 20 Nov and did not record it (P6).
  - "No automated test suite exists in repo — '40+/21/24' counts are dev-time verification tallies" (PR #3 body, 2 Sep, on the "✅ 40+ logic tests pass" claim in `HANDOFF_SUMMARY.md` L25, L32–34).
- **What the human does:** the owner reviews business outputs (payslips, the salary-sheet xlsx and HR's complaint about the October totals) rather than code. HR's complaint, not a gate, found the October bug (`ARCHIVE.md` L4535–4536).

### P11 Overwhelm over time
- **What they do:**
  - Owner process rules to protect attention: one issue and one question at a time with time estimates (13 Nov); technical decisions delegated to Claude (14 Nov).
  - Rules exist for the physical environment: "Commit and push after every completed step. Power and internet drop frequently at this site" (pre-shrink L154–156).
  - A fixed restart point ("7am IST restart", `30f3c34`).
  - The "Prefer connectors/scripts over manual user steps" target split: "Claude does ~85%; the user does authentication, approval, and running a script" (pre-shrink L145–147).
- **Evidence:**
  - The control files grew to about 728 KB before the 9 Dec "Token-reduction split".
  - The owner's own wording, relayed in PENDING (L34–37): "review pending and claude[.md]... update and plan to complete any execution left to have a clean claude and pending.md file."
  - A wrong message from the owner earlier that session ("about a nonexistent 'international.md'") was recorded.
  - A two-week gap (22 Nov–6 Dec) with an unmerged branch in the middle.
- **Where it breaks:** the only memory is the prose files. When they outgrow a context window, the remedy (archive) creates P3.

### P12 Document sprawl
- **What they do:** the three-file contract (CLAUDE/PENDING/ARCHIVE) is meant to be the single place. Other root docs are marked superseded at the top ("**SUPERSEDED (29 Oct 2026).** ... Do not act on anything below", `HANDOFF_SUMMARY.md` L1). Kimi's handoff carries a state note saying "`CLAUDE.md` is authoritative where anything here conflicts" (L4).
- **Evidence:** 20 markdown files at HEAD. Eight dated one-off reports and runbooks remain in the root or `scripts/` (`ForgeOS_Activation_Runbook_02SEP2026.md`, `HANDOFF_*`, `SHEETS_RETIREMENT.md`, `scripts/*_SEP2026*.md`, `OCT2026_PRE_RUN_REHEARSAL_30Oct2026.md`, `FY2026_27_GAP_AUDIT.md`). None is maintained after its date. Sprawl was low in file count but extreme within files.
- **Where it breaks:** concentration into one file moved the sprawl inside it (P4).

### Other: Secrets and personal data in a public repo
- Rules: "Redaction: codes and structure only; no names, no pay figures ≥ ₹1,000 (public repo rule)" (`HANDOFF_KIMI_29Oct2026.md` L6). A "partial token prefix" was removed (`100e8b6`).
- The control files at HEAD nonetheless hold employee full names, death and termination notes, and per-person pay figures (for example `ARCHIVE.md` L4533–4560, L7420–7441). Inferred: moving history into a public append-only archive concentrated the sensitive material. This matters for anyone copying the "archive everything verbatim" practice.

No evidence found for: (all P1–P12 have evidence).

## Intent and status: the hypothesis
Found, partly. It worked once, then was abandoned without being closed.
- **Written intent:** "Goal 1 (owner, 28 Oct): Forge OS is the system of record for salary generation + leave management; the parallel Google Sheets are retired." It has a four-condition "completion contract":
  1. every P0 row of `SHEETS_RETIREMENT.md` is built in-app, used by HR, sheet writes stopped and owner-confirmed;
  2. the October run is fully in-app;
  3. the FY27 gap audit shows zero sheet-only gaps;
  4. the quality gate is green.

  Sources: `HANDOFF_KIMI_29Oct2026.md` L12–20; `ARCHIVE.md` L3466. Scope bands: P0 rows 1, 2, 3, 5, 6, 7, 8, 9, 12, 13, 15 and 19; ops rows "parked to Goal 2".
- **Investigation per wish:** `SHEETS_RETIREMENT.md` has one row per legacy sheet or process, with columns "What it holds / In-app replacement / Remaining to retire" and ✅/🟡/⬜ states, followed by "P0 code findings from leave-closure audit", "...advance/bank-file closure audit" and "...salary-export closure audit". Each finding is checked against live data and code and marked ✅ confirmed sound / 🟡 gap / 🔴 deferred (L58–74). The numeric oracle is the September gate simulation (PR #28 FAIL → PR #29 re-run with a per-population table of exact / PASS_U2 / PASS_EXCEPTION / OPEN / FAIL; `scripts/PAYROLL_SIM_SEP2026_RERUN_RESULTS.md` L24–31).
- **How it went:**
  - The checklist was written by Kimi Code on 28–29 Oct and corrected by Claude on 29 Oct (`100e8b6`). After that it was never updated (last change 29 Oct).
  - Condition 2 was met on 15 Nov: "the first payroll month run entirely in-app ... the core milestone of Goal 1" (`ARCHIVE.md` L4525–4530). That session explicitly listed what remained ("the remaining SHEETS_RETIREMENT.md rows, the FY27 gap audit showing zero sheet-only gaps, and the owner's own sign-off") and then wrote "None of that blocks anything".
  - Condition 2 was then undermined two days later by the underpayment finding. The owner chose "use HR's sheet figure directly", so HR's sheet stayed the real payroll authority.
  - At HEAD, CLAUDE.md mentions Goal 2 only in passing (L171) and PENDING.md does not mention Goal 1, SHEETS_RETIREMENT.md or the completion contract at all (`grep` returns 0). The goal's status cannot be read anywhere current.
- **Verdict on the hypothesis:** a good example of the method working while one goal is being driven: wishes → per-row investigation → checklist with states → a numeric gate. It also shows the method's main failure: the checklist was a separate file not wired into the session-start protocol, so once the headline milestone passed it went stale and the remaining rows quietly dropped out of view.

## Instruction files in detail
**CLAUDE.md: line count over time** (from `git show <c>:CLAUDE.md | wc -l` across all 233 revisions; last revision per date shown, selected dates):

| Date | Commit | Lines | Event |
|---|---|---|---|
| 2026-08-09 | `f52b1d4` | 256 | created: "full context — schema truth, role map, screen inventory, edge function map, known issues, pending items" |
| 2026-08-13 | `e5d7642` | 410 | |
| 2026-09-09 | `2fb07c3` | 520 | |
| 2026-09-28 | `3563ccc` | 798 | decision-section era begins (27–29 Sep owner decisions) |
| 2026-09-29 | `adb53e2` | 1,309 | |
| 2026-10-07 | `f3d71f5` | 2,103 | |
| 2026-10-21 | `aa4cb69` | 2,549 | payroll module |
| 2026-10-29 | `fb5950f` | 2,792 | Goal 1 / Kimi reconciliation |
| 2026-11-06 | `68d809b` | 3,070 | |
| 2026-11-10 | `49e651d` | 2,904 | first archive split |
| 2026-11-14 | `171c6d2` | 3,496 | |
| 2026-11-21 | `2d1a334` | 4,034 | |
| 2026-12-07 | `4a1b887` | 4,067 (406,640 bytes) | peak |
| 2026-12-09 | `f67cadb` | 191 (14,334 bytes) | "Token-reduction split" |

**PENDING.md:** 123 (12 Aug) → 673 (25 Aug) → 1,312 (26 Sep) → 2,001 (6 Nov) → 1,355 after the 10 Nov audit → 2,938 (7 Dec, 321 KB) → 69 (9 Dec) → 98 (HEAD).
**ARCHIVE.md:** 194 (10 Nov) → 935 (10 Nov audit) → 7,791 (9 Dec).
**AGENTS.md:** 43 (21 Oct) → 44 (29 Oct); unchanged since.

**Structure at HEAD** (`CLAUDE.md`):
- three-file contract table plus a one-paragraph archiving discipline (L7–14);
- 5-step session-start protocol (L18–23);
- 6 working rules (L29–35);
- stack, Supabase, authoritative schema, roles (L39–70);
- "Standing decisions & invariants (locked — consolidated 8 Dec 2026)" grouped by topic: work week, check-in, shifts, attendance counting, working hours, payslip, leave/advance chains, RLS, live code invariants, app build, NEVER-do list, owner decisions, employee facts, navigation (L76–191).

**Layering:** CLAUDE.md is binding rules; PENDING.md's top block is binding for what's next; ARCHIVE.md is a non-binding "why" store to grep on triggers. AGENTS.md is a separate, smaller rule set for other agents and humans, with its own "Decided business rules" and "Definition of done".

**How it is kept small:** by periodic manual splits only.
- No size limit, linter or CI check exists. The header line self-reports its size ("· 191 lines").
- The 9 Dec version groups rules by topic, where earlier versions used dated decision logs, and keeps the reason as a short clause ("each was a real bug once — do not undo").

**What moved out:**
- every dated decision and PATCH narrative;
- the SQL patches table;
- the 56-screen map;
- the IST rationale;
- the 6-trigger "when to read ARCHIVE" section (now inside ARCHIVE.md);
- the starter prompt (dropped; see P4).

**Why it grew:** the "record a decision the moment given, in this file" rule plus "Keep the reason attached to the rule" made every owner answer a permanent section. Archiving was itself treated as risky: "a safety-critical edit, not housekeeping" (pre-shrink L24).

## What the human reads and what is trusted
- **The owner reads:**
  - chat briefs ending in numbered questions (mandated format);
  - business artefacts: salary-sheet exports, payslips, the October sheet-versus-app comparison;
  - the live APK.

  The 9 Dec RESUME STATE is written to him ("Needs Your Call", APK download link).
- **The owner does not read code:**
  - 0 formal reviews on 106 PRs;
  - owner-account PRs merged in a median of 0 minutes;
  - "Claude DECIDES technical questions ... only business/money/people/policy go to the owner" (`CLAUDE.md` L170);
  - "he should not be asked to adjudicate technical choices he has no basis to judge" (`3052fc1`).
- **Kept for the human:** approval of live mutations ("get agreement before touching live state", `CLAUDE.md` L22; "Mutate a `pay_runs` status ... without confirming no one has that screen open" is a NEVER), DROP statements, key rotation and money decisions.
- **Trusted without human check:** the main session's verification of subagent output, CI's tsc-baseline/i18n/test gate, and "Opus review" for selected items. Trust is graded inside the agent stack: subagent claims are distrusted by the main session ("what Claude verified vs an agent claimed"). Live data is the final arbiter for the agent ("Verify live, never recite").
- **External human checks that mattered:** the HR manager's complaint (October underpayment), the owner's spot checks ("The owner reported seeing 'one row'", `ARCHIVE.md` L4516), and an HR sheet used as ground truth.

## How practices changed over time
- 2026-08-02: scaffold. Schema and README written from an external "Master System Definition".
- 2026-08-03: the frontend was replaced wholesale with "a newer, self-consistent generation from Kimi" (`7d795ce`).
- 2026-08-09: CLAUDE.md created as a handoff ("Project handoff: CLAUDE.md: full context", `f52b1d4`).
- 2026-08-12: PENDING.md created as a checklist grouped by blocker owner. Working rules adopted: connectors over manual steps; commit and push after every step (`cd4969a`).
- 2026-08-26: Notion "Brain" sync proposed (PR #1). It never got its secret, its CI check failed (owner-account comment 1 Sep), and it was closed 12 Nov.
- 2026-09-02: "council session" / "CODE agent" / "ACTIVE QUEUE" vocabulary (PR #3, runbook `5512f89`), with an external Drive-based queue. This vocabulary disappears afterwards.
- 2026-09-27: "record a decision the moment given" locked rule. The IST locked rule followed a 16-file audit.
- 2026-10-08 and 10-20: delegate-to-Sonnet-subagents rule, restated after a violation.
- 2026-10-19: `agent-task` issues #10 and #11 for parallel agents. Payroll branch work.
- 2026-10-21: AGENTS.md for other agents. Golden regression test from actual payouts.
- 2026-10-26: "end every job with a full brief" locked rule.
- 2026-10-27 to 10-29: Kimi Code works in parallel. Goal 1 completion contract and `SHEETS_RETIREMENT.md`. Handoff doc. Opus review gate. RESUME STATE block adopted (`30f3c34`, 28 Oct).
- 2026-11-06 and 11-07: CI test workflow, PR template, issue templates, Dependabot, CodeQL (`05a541c`, PR #61).
- 2026-11-10: first archive split; audit; three-file contract; archiving discipline; ARCHIVE read triggers; session-start protocol with starter prompt.
- 2026-11-13: "one issue, one question, with time estimates".
- 2026-11-14: "Claude decides technical questions".
- 2026-11-22 to 12-05: no commits on HEAD. One unmerged branch (26 Nov).
- 2026-12-06 and 12-07: doc-cleanup pass.
- 2026-12-09: "Token-reduction split". CLAUDE.md 4,067 → 191; PENDING 2,938 → 69; history to ARCHIVE.md.

## Tried and abandoned
- **Notion "Brain" mirror of CLAUDE.md/PENDING.md.** Introduced in PR #1 on 2026-08-26 (https://github.com/erpvarsha-star/forge-os-trial/pull/1). It was blocked on the `NOTION_TOKEN` secret, and its failing `sync` check showed up on unrelated PRs. PENDING.md tracked it as "Notion Sync Setup". The PR was closed unmerged on 2026-11-12. Replaced by nothing; the repo files stayed the only store. Inferred reason: it was never configured, and the file-based protocol made it redundant.
- **GitHub issues as agent task cards.** Issues #10 and #11 (2026-10-19, label `agent-task`, "Read AGENTS.md first", with a per-task definition of done). Closed 2026-11-12 with no comments. Replaced by chat-driven sessions and PENDING.md plans. No stated reason.
- **Multi-vendor agents (Kimi Code / "Kimi").** The frontend generation came from Kimi on 3 Aug. Kimi Code built PRs #34–#36 on 27–29 Oct and wrote the handoff. Its last commit was 2026-10-29. Replaced by Claude only.
  - The scout's note "later handed to Kimi" is not supported: Kimi's period was 3 days in the middle, and Claude both preceded and followed it.
  - Coordination costs are visible: a "worktree collision", Claude correcting Kimi's files only "with owner permission" (`100e8b6`), and AGENTS.md left stale.
- **Handoff-summary documents.** `HANDOFF_SUMMARY.md` (31 Aug) was superseded on 29 Oct, and `HANDOFF_KIMI_29Oct2026.md` was frozen on 29 Oct. Replaced by the RESUME STATE block in PENDING.md.
- **Stacked RESUME STATE blocks with "READ THIS FIRST" banners.** Adopted 28 Oct. The banners were repeatedly relabelled (10 Nov, 13 Nov). Old blocks were moved to ARCHIVE on 9 Dec. At HEAD, PENDING.md holds one current RESUME STATE block (L1) and one "PREVIOUS STATE" block (L30), a layout that first appears in `40fc4cb` (9 Dec).
- **Dated decision-log sections in CLAUDE.md.** From about 27 Sep to 7 Dec. Replaced on 9 Dec by topic-grouped invariants, with the dated logs moved to ARCHIVE. The stated reason is "Token-reduction" (`CLAUDE.md` L78).
- **Goal checklist (`SHEETS_RETIREMENT.md`).** Created 29 Oct. Not abandoned explicitly, but unmaintained after 29 Oct and absent from current control files.
- **Owner-run activation runbooks with time estimates** (2 Sep). Not repeated. Later sessions applied changes directly with owner approval in chat.

## Claims versus evidence
- **Author/agent says (CLAUDE.md L78–81):** the 9 Dec split moved sections "**verbatim** (nothing dropped)". Partly backed: PENDING.md was conserved 100%. 77 unique CLAUDE.md lines (the contract, the session protocol and the starter prompt) are in no file, and the L25 pointer to the starter prompt is false.
- **6 Dec cleanup block:** "Everything else in both files checked ... no stale claims found" and "Nothing carries forward". Contradicted by the 720 off-by-one listed as open though fixed in `5f9df6b`, and by the December deferrals now only in ARCHIVE.
- **`AGENTS.md`:** "Payroll math is frozen ... proven against ACTUAL September 2026 payouts". The engine was changed 5 times after this, each on owner decisions. The September gate first returned "verdict FAIL" (PR #28).
- **15 Nov:** October run "Verified live, four ways, all consistent". It was wrong for 89 of 91 staff and workers (17 Nov). The checks verified internal consistency, not correctness.
- **`HANDOFF_SUMMARY.md`:** "40+ logic tests pass". A later agent wrote that "No automated test suite exists in repo — '40+/21/24' counts are dev-time verification tallies" (PR #3). Real committed tests start 2026-10-20.
- **Scout:** "PENDING.md cut by 2,872 lines". Confirmed: `f67cadb` stat shows PENDING.md 2,875 lines changed, 2,938 → 69.
- **Scout:** "CLAUDE.md from 4,068 lines to 191". Confirmed as 4,067 by `wc -l`; the commit subject says 4068.
- **Scout:** "Kimi Code has 3, claude 507". I count Claude 513 on HEAD and Kimi Code 3; 588 commits rather than 579 (repo HEAD moved on).
- **README:** "six Edge Functions" and the Sheets-as-source-of-truth architecture. Not backed: there are 18 function directories (plus `_shared`) and the opposite architectural intent.

## Costs, limits, and what does not transfer
- **Suits:** a single non-technical owner running a live internal business system with one agent stack. Decisions arrive conversationally and often, and the agent has live access (Supabase MCP, GitHub connector, Drive). The "record every decision in the binding file" rule did stop re-asking in many cases, and the "verify live, never recite" rule is cheap and transferable.
- **Costs:**
  - About 61% of commits touch control files.
  - Six reconciliation passes in a month.
  - A 728 KB control-file peak before an emergency split.
  - Guardrails lost and restored in one split.
  - Deferrals lost in the next.
  - Personal and pay data accumulated in a public archive.
- **Limits:**
  - Status, deferrals and goals all live in narrative markdown that only a model can process at scale. There is no tracker, no structured checklist that sessions must update, and no mechanical doc check.
  - The authoritative-branch model fails silently when a session's branch never merges.
  - Self-verification by the same model family caught many defects but missed the largest one; a domain-expert human (HR) caught it.
- **Does not transfer:**
  - to multi-developer teams (no review, PRs self-merged under one account);
  - to projects where decisions must be auditable outside the agent (decisions are buried in prose);
  - to public repos holding personal data;
  - "Archive verbatim and declare non-binding" does not transfer without first lifting open items into a structured list. The project's own discipline says this, but the 9 Dec pass skipped it.

## Notable excerpts
- `CLAUDE.md@4561716` L12: "| **ARCHIVE.md** | Closed / superseded history — the "why" record | **Never binding. Never a to-do.** |"
- `CLAUDE.md@4561716` L14: "**Archiving discipline (safety-critical):** before moving any section to ARCHIVE — (1) grep it for `- [ ]`/“still open”/“not yet”/“not done”/`⏳` and lift every hit to PENDING.md; (2) grep “never/must/do not/always/keep in sync” and promote every **live constraint** here; (3) prove conservation ... (4) leave a pointer."
- `CLAUDE.md@4561716` L21: "**Verify live, never recite** — query before stating headcount / who's active / pending approvals / config / cron health / deployed function version."
- `CLAUDE.md@4a1b887` L42–44: "This is why the IST-date, Shift 4/5 tie-breaker and approved-leave regressions happened: the rule survived, but the *reason* was removed, so a later session "simplified" it away. Keep the reason attached to the rule."
- `CLAUDE.md@4a1b887` (8 Oct rule, restated 20 Oct): "No size exception: **every** code edit, research sweep, review or deploy step — even a three-line fix with the exact code supplied — goes to an Agent call with `model: "sonnet"`."
- `a24891e` body: "RESTORED to CLAUDE.md four guardrails the split had archived as "closed history" when they are in fact live constraints (each was at ZERO occurrences in the post-split CLAUDE.md)".
- `PENDING.md@4a1b887` L290–292: "## ✅ BUNG/Consultant exposure — ALREADY CORRECTED LIVE, 20 Nov 2026, by a session that never recorded it / **Found by the Phase-1 investigation agent, not by this file.**"
- `3052fc1` body: "he should not be asked to adjudicate technical choices he has no basis to judge. Anything resting on knowledge of this codebase ... is the architect's call, reported in one line."
- `cd4969a` body: "PENDING.md is a living checklist grouped by who is blocked ... Previously this state lived scattered across chat messages".
- `SHEETS_RETIREMENT.md` L2–3: "One row per sheet/process. A row is done only when all three states are ticked and the owner/HR confirms real use."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Single binding CLAUDE.md for rules and decisions | P4, P6 | 2026-08-09 | changed (shrunk 9 Dec) | `f52b1d4`, `f67cadb` |
| Record each owner decision in CLAUDE.md the moment given | P6 | 2026-09-27 | in use | `CLAUDE.md` L32 |
| PENDING.md checklist grouped by who is blocked | P1, P3 | 2026-08-12 | changed into RESUME STATE prose | `cd4969a` |
| RESUME STATE block at top of PENDING.md as only current state | P1, P9, P11 | 2026-10-28 | in use | `30f3c34`; `PENDING.md` L1 |
| Three-file contract (binding / next / never-binding archive) | P4, P8, P12 | 2026-11-10 | in use (condensed) | `a24891e`; `CLAUDE.md` L7–12 |
| Archiving discipline (lift open items, promote constraints, prove conservation, leave pointer) | P3, P4 | 2026-11-10 | written, not followed on 9 Dec | `CLAUDE.md` L14; `f67cadb` |
| Triggers for when to read the archive | P2, P6 | 2026-11-10 | moved inside ARCHIVE.md | `c139c6b`; `ARCHIVE.md` L4663 |
| Session-start protocol (+ paste-in starter prompt) | P1, P9, P11 | 2026-11-10 | in use; starter prompt lost | `CLAUDE.md` L18–25 |
| Verify live, never recite | P1, P8, P10 | 2026-11-10 (earlier as part of decision rule) | in use | `CLAUDE.md` L21 |
| Delegate all code to Sonnet subagents; main session verifies | P9, P10 | 2026-10-08 (restated 10-20) | in use | `CLAUDE.md` L30 |
| Full end-of-job brief incl. verified-vs-claimed and numbered questions | P1, P10, P11 | 2026-10-26 | in use | `CLAUDE.md` L31 |
| "Each was a real bug once — do not undo" invariants with reasons | P2 | 2026-11-10 | in use | `CLAUDE.md` L136–142 |
| Golden regression test from actual payouts; CI runs all tests | P2, P10 | 2026-10-20 / 2026-11-07 | in use | `scripts/payroll-engine.sept2026.test.ts`; `ci.yml` |
| tsc error baseline in CI | P10 | 2026-11-07 | in use | `ci.yml` |
| Goal + completion contract + per-row retirement checklist | P7, P1 | 2026-10-29 | abandoned (stale since 29 Oct) | `SHEETS_RETIREMENT.md`; `HANDOFF_KIMI_29Oct2026.md` §1 |
| Numeric gate against legacy actuals (Sept gate sim) | P7, P10 | 2026-10-26 | done (one-off) | PR #28, #29 |
| One issue / one question / time estimates | P9, P11 | 2026-11-13 | in use | `CLAUDE.md` L165 |
| Claude decides technical questions; owner only business | P10, P11 | 2026-11-14 | in use | `CLAUDE.md` L170; `3052fc1` |
| Opus review of large changes | P10 | 2026-10-29 | occasional | `ARCHIVE.md` L6619 |
| AGENTS.md for non-Claude agents | P9, P6 | 2026-10-21 | stale | `AGENTS.md` |
| `agent-task` GitHub issues | P9 | 2026-10-19 | abandoned | issues #10, #11 |
| Notion mirror of control files | P11, P12 | 2026-08-26 | abandoned | PR #1 |
| Vendor handoff documents | P9 | 2026-09-02 / 10-29 | abandoned (superseded) | `HANDOFF_*.md` |
| Commit + push after every step | P11 | 2026-08-12 | in use | `CLAUDE.md` L34 |
| Dependabot PRs closed with reason comments so they are not reopened | P6 | 2026-11-14 | in use | PR #67 comment; `3052fc1` |
| Vendored copies with "do not edit here" header | P5 | 2026-10-21 | in use (no CI check) | `supabase/functions/payroll-run/lib/engine.ts` L1 |

## Open questions and thin evidence
- Who or what produced `f67cadb` (owner account, empty body, +0530 timezone)? The text inside CLAUDE.md is model-style. Inferred: an agent session run locally by the owner. Not verifiable.
- I cannot verify live-system claims (deployed versions, cron jobs, the reactivation on 26 Nov, whether the OD/C-off mapping was later settled live). My P3 findings show only that the repository no longer tracks these items, not that they were never done.
- Subagent delegation cannot be measured from git: commits carry the parent session's model trailer. The Opus-trailered code commits of 13–15 Nov may or may not be delegated work.
- The external artefacts (Master System Definition, Drive "ACTIVE QUEUE", "council" sessions, "hros correction.md") likely held intent and task queues. Their absence makes P7 evidence partial.
- The "noop" blanking commits' origin was never identified in the repo. Inferred: a misbehaving connector write under the owner's token.
- Only 4 months of history, with the 9 Dec restructuring on the last day, so how the shrunk layout performs cannot be judged.
