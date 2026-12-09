# lraulin/planner

A one-person web reimplementation of the discontinued Windows time-management app Effexis Achieve Planner (outline, weekly schedule, Task Chooser) that grew a large personal-finance module, built in about four months mostly by Claude, Codex, Grok, Cursor and Copilot agents under the Agent OS spec workflow.

## Studied

- URL: https://github.com/lraulin/planner
- HEAD studied: `9f29b44c` (2026-12-07 14:41 UTC, "Close Google social sign-up so invites stay the only create path", authored by "Cursor Agent").
- Clone: full clone (repo size 35,115 KB per `gh-axi api repos/lraulin/planner --jq .size`) at `/tmp/claude-1000/s/562493055157/scratchpad/repos/lraulin-planner`.
- Date of study: 2026-12-09.
- Sources: git history (1,892 commits, all read as subjects; about 40 commit bodies read in full); every agent instruction file, skill, standard, product doc, `agent-os/specs/README.md`; 4 spec folders read in full and all 214 `plan.md` status lines and checkboxes counted by script; 3 of 22 overnight reports read in full and all 22 summarised by script.
- GitHub: issues: 0 exist (`gh-axi issue list --state all` returned count 0). Pull requests: all 68 listed; 5 read in full with reviews and comments (#6, #21, #42, #61, #64), chosen to cover the Copilot agent PR, the first owner PRs of late September, the October feature PR, and the two December PRs with bot reviews. Labels: only GitHub defaults plus `dependencies`/`javascript` (11).
- Assignment notes said "about 215 specs, a 1,549-line roadmap ledger and overnight run logs". Verified: 214 spec folders plus `agent-os/specs/README.md` (215 entries), roadmap is 1,549 lines (117,382 bytes) at HEAD, 22 overnight reports.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 2,830 tracked files; `src/` TypeScript 312,650 lines (all `.ts` 241,502 + `.tsx` 73,130 lines repo-wide); 504 test files; 107 SQL migrations; 925 markdown files (100,431 lines), of which `agent-os/**/*.md` is 87,907 lines | `git ls-files \| wc -l`; `git ls-files -z -- '*.ts' \| xargs -0 cat \| wc -l` and same for `src/*.ts src/*.tsx` |
| Long-lived | First commit 2026-07-26, last 2026-12-07; commits per month: Jul 120, Aug 807, Sep 503, Oct 311, Nov 146, Dec 5; 91 distinct commit days | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 598 of 1,892 commits (32%) carry a model trailer: Claude Opus 5.5 264, Claude Opus 5 249, Claude Sonnet 5.5 38, Claude Sonnet 5 34, Claude 7, Cursor 6; after the attribution ban was dropped (2026-08-08), 598 of 1,461 non-merge, non-Dependabot commits (41%) carry one. Two commits authored by "Claude", two by "Cursor Agent", one closed PR by `app/copilot-swe-agent`. Trailers undercount: an attribution ban existed in AGENTS.md until `c5441fed` (2026-08-08), and Codex, Grok and Copilot sessions leave no trailer. The repo's own files say "This code is mostly agent-written" (AGENTS.md:163-165 @9f29b44c) and "Most of the code here is written by an agent and reviewed by one person in a hurry" (`agent-os/standards/development/clean-code.md`:3) | `git log --format=%B \| grep -iE '^co-authored-by:'`; `git shortlog -sne HEAD` |
| One person or tiny team | One human (GitHub `lraulin`) under three email identities: 1,861 commits; `dependabot[bot]` 27 (bot); "Claude" 2 and "Cursor Agent" 2 (agents) | `git shortlog -sne HEAD` |

Verdict: qualifies on all four criteria. It is large, one person, and mostly model-written by the repo's own statement, with trailers on 32% to 41% of commits. "Long-lived" holds only at the low end: about 4.5 months of activity, intense in August and September and tapering to maintenance by November and December.

## What the project is

- Purpose: "A web reimplementation of Effexis Achieve Planner, a Windows time-management app that is no longer developed" (README.md:3-4 @9f29b44c). The core model is "Result Areas → Goals → Projects → Tasks" with ABCD priorities, effort tracking and a weekly schedule built from time-blocked project blocks (README.md:6-8). Mission: single user ("Primarily Lee"), built "multi-user ready" (`agent-os/product/mission.md`:22-27).
- Stack: Next.js App Router, TypeScript, Tailwind, Drizzle ORM, PostgreSQL (Neon in production), Better Auth, deployed on Vercel (README.md:20; `agent-os/product/tech-stack.md`). Migrations run at deploy (`scripts/migrate-on-deploy.mjs`).
- Layers, from `agent-os/standards/development/clean-code.md`:13-45: `src/app/**` (routes, thin `actions.ts`) → `src/components/**` → `src/lib/<domain>/` (pure modules, `queries.ts`, `mutations.ts`) → `src/db/`. Every mutation takes `userId` first.
- Modules (pages under `src/app/(shell)/`): plan (outline, projects, tasks, goals, wishes, overview), schedule (calendar, week-plan, day, agenda, time charts), chooser, find, organize, notes, metrics, fitness, library (brain, contacts, houses, jobs, residences, timeline, resources), and finances (accounts, activity, bills, budget, dashboard, insights, orders, payees, register, scenarios, statements, supplies).
- Finance became the largest domain: `src/lib/finances` plus `src/components/finances` total 102,105 lines of about 312k in `src` (measured with `git ls-files -z src/lib/finances src/components/finances | xargs -0 cat | wc -l`). 69 of the 214 spec folder names are finance terms (`ls agent-os/specs | grep -ciE 'financ|budget|bill|bank|...'`).
- Agent-facing API: tool-shaped HTTP at `POST /api/agent/{tool}` and MCP at `/api/mcp`, with the canonical registry in `src/lib/agent/tools.ts` and a generated `docs/agent-api.md` (README.md:22-52; `docs/agent-api.md`:1).
- External intent references: `docs/achieve-planner/` (8,568 lines: the scraped user manual, online help, workflow and training, FAQ, file formats, grid-column inventory) and `docs/actual-budget/README.md` (130 lines, which maps budget semantics to the open-source Actual Budget repository and lists divergences).

## The management surface

All sizes and dates were measured at HEAD `9f29b44c` with `wc -l` and `git log --format=%ad -- <path>`.

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `AGENTS.md` | Always-loaded rules for every harness: git, reference packs, code shape, Deslop, tests, design choice, bug fixing, prod DB, Agent OS lifecycle, Cursor Cloud notes | 282 lines / 17 KB | 2026-07-26 (`8c003689`, 19 lines) | 2026-11-04 | Agent sessions on the owner's instruction (e.g. `4ab3391f` has a Claude trailer); the Next.js block is auto-written by `next dev` | Yes |
| CLAUDE.md symlink | `CLAUDE.md` | Pointed Claude Code at AGENTS.md | 1 line | July | Deleted 2026-10-30 (`bc848277`) | Owner | Dropped |
| Product mission | `agent-os/product/mission.md` | Problem, users, four differentiators | 43 lines | 2026-07-27 (`d5a5a379`) | 2026-08-03 | Agent (plan-product) | Not updated since Aug 3 |
| Roadmap ledger | `agent-os/product/roadmap.md` | Product map with ✅ entries citing specs, deferrals, open questions, phase sketch | 1,549 lines / 117 KB; 130 ✅, 1 🟡; cites 150 distinct spec folders | 2026-07-27 (43 lines) | 2026-11-10 | Agents at spec freeze (147 of 165 roadmap commits also touch `agent-os/specs/`) | Yes, but its summary sections are stale (see P8) |
| Tech stack | `agent-os/product/tech-stack.md` | Stack decisions with reasons (Drizzle over Prisma, Neon Auth declined) | 100 lines | 2026-07-27 | 2026-10-22 | Agents | Yes |
| Achieve idea inventory | `agent-os/product/achieve-backlog-notes.md` | "idea inventory, not a commitment list" from Achieve menus | 75 lines | 2026-07-28 | 2026-08-10 | Agents | No: stale since Aug 10 |
| Spec workflow doc | `agent-os/specs/README.md` | Lifecycle (shape → active → freeze), delta relationships, retrieval order | 122 lines | 2026-07-28 | 2026-08-10 | Agents | Partly stale (see P8) |
| Feature specs | `agent-os/specs/{YYYY-MM-DD-HHMM-slug}/{plan,shape,standards,references}.md` | One folder per significant change: decisions, acceptance checkboxes, Changes from original plan, follow-ups, status | 214 folders; plan 39,649 lines, shape 14,477, references 13,765, standards 7,513 | 2026-07-27 | 2026-11-10 | Agents in plan mode, frozen by agents | Creation stopped after Oct 30 (no spec folders in Nov or Dec) |
| Standards | `agent-os/standards/{api,components,database,development,product}/*.md` + `index.yml` | Coding and UX rules, loaded on demand via `index.yml` descriptions | 18 markdown files, 3,484 lines, plus 47-line `index.yml`; `components/data-grid.md` alone 768 lines / 54 KB | 2026-07-27 | 2026-11-10 | Agents (discover-standards), edited after incidents | Yes |
| Skills (canonical) | `.agents/skills/{shape-spec,fix-bug,overnight,inject-standards,discover-standards,index-standards,plan-product,run-planner}/SKILL.md` | Workflows; Claude Code reads them through the `.claude/skills` → `../.agents/skills` symlink | 2,075 lines in total (shape-spec 422, run-planner 306, inject-standards 278, discover-standards 276, overnight 262, plan-product 215, fix-bug 180, index-standards 136) | 2026-07-27 as `.claude/commands/agent-os/*`; moved 2026-08-08 (`79a693ac`) | 2026-11-02 | Agent OS upstream templates, then edited by agents | Yes |
| Harness pointers | `.claude/commands/*.md` (12-15 lines each), `.github/prompts/*.prompt.md`, `.agents/skills/*/agents/openai.yaml`, `.agents/skills/README.md` | One-line shims so Claude, Grok, Copilot and Codex reach the same SKILL.md | 7+7+7 shims, 36-line README | 2026-08-05/08 | 2026-10-30 | Agents | Yes |
| Overnight reports | `agent-os/overnight/YYYY-MM-DD.md` | Morning report from unattended `/overnight` runs: Shipped, Tried and backed out, Needs a decision, Noticed but didn't touch, Gate status | 22 files, 47-608 lines each | 2026-08-04 | 2026-10-16 (last run) | Agents | Dormant since Oct 16 |
| Git hooks | `.husky/pre-commit`, `.husky/pre-push`, `.husky/commit-msg` | Lint and typecheck and unit tests on commit; full suite with Postgres on push; commit-message limits and `Spec:` trailer path check | 3 files | July and August | 2026-09-30 | Agents | Yes |
| Quiet gate wrapper | `scripts/gate.sh` | Silent on pass, so passing output does not cost agent tokens | 17 lines | 2026-08-26 (`171aafa4`) | — | Agent | Yes |
| Claude/Codex Stop hook | `.claude/hooks/lint-changed.sh`, `.claude/settings.json`, `.codex/hooks.json` | Lint changed files at end of each agent turn; exit 2 feeds errors back | — | August | — | Agents | Yes |
| Prod access permissions | `.claude/settings.json`, `scripts/prod.ts`, `docs/production-access.md` | read is allowed; a rehearsal on a throwaway Neon branch is allowed; `apply` requires asking | — | October | — | Agents | Yes |
| CI | `.github/workflows/ci.yml` | lint, typecheck, migrate and full test on pull_request only | 76 lines | 2026-08-27 (`9368cb1e`) | same | Agent | Yes |
| Lint ratchets | `eslint.config.mjs` | 600-line cap with a may-only-shrink `OVERSIZE_FILES` list, no `!`, no classes, NavLink rule, ban on type re-exports from "use server" files | 219 lines | July | October/November | Agents | Yes |
| Duplicate-code MCP | `.mcp.json`, `.codex/config.toml`, `.cursor/mcp.json`, `.deslop.toml`, `scripts/deslop-mcp.sh` | "Call `find-similar` before authoring" (AGENTS.md:69-101) | — | 2026-10-30 (`e8b61862`) | — | Agent | Yes |
| Check scripts | `scripts/smoke.mjs`, `scripts/test-future.mjs`, `scripts/flow-audit.ts`, `scripts/route-round-trips.mjs`, `generate-agent-docs.ts --check` | Incident-born checks run by hand: render every route; run the suite with the clock moved forward; preview a reclassification; count sequential DB round trips; detect a stale generated API doc | — | Aug to Oct | — | Agents | Yes, but none is in a hook or CI |
| Review bots | Cursor Bugbot and "Cursor Approval Agent: Pull Request Router and Approver" on PRs; Vercel preview comments; Dependabot | Automated PR review and auto-approval | — | First seen on PR #61 (2026-12-01) | 2026-12-07 | Bots | New in December |
| Issue tracker | GitHub issues | — | 0 issues | — | — | — | Never used |

## How work flows

Sizing and handing out work. Significant work goes through `/shape-spec`, which must run in plan mode. It asks structured questions, finds governing specs, greps the roadmap rather than reading it whole, and saves a spec folder whose Task 1 is "Save spec documentation" and whose last task is "Verify, freeze spec, update roadmap" (`.agents/skills/shape-spec/SKILL.md` Steps 1-9 @9f29b44c). "Shaping ends when the spec folder is saved": implementation starts in a fresh session so that "the shaping context ... does not ride along into it" (AGENTS.md:244-248). Workflows "are meant to fire on their own": a feature request pulls in `/shape-spec` and a bug report `/fix-bug` (AGENTS.md:223-225). Unattended work goes through `/overnight`, which runs only when invoked explicitly (`allow_implicit_invocation: false` in `.agents/skills/overnight/agents/openai.yaml`). Several agents can share one checkout: "Other agents may be working in this checkout, on the same git index. Stage explicit paths ... never `git add -A`" (AGENTS.md:16-19).

Doing and merging. Until late September everything was committed straight to `master`: "Committing and pushing is pre-authorized" (AGENTS.md:9-10). Commits.md says "there is no reviewer standing between a bad commit and `master`" (`agent-os/standards/development/commits.md`:3-5). The gates are local hooks: pre-commit runs lint, typecheck and unit tests; pre-push runs the full suite with Postgres. From 2026-09-29 the owner also opened PRs (PR #19 onward), and from October cloud agents worked on branches named `claude/*` and `cursor/*`. 54 merge commits exist in total (`git log --merges | wc -l`).

Review. There is no human review record on GitHub: 0 issues, and PR reviews come only from `cursor[bot]` (Bugbot, plus an "Approval Agent" that approves when Bugbot is clean and "no approval policy on master requires human review") (PR #64 review, https://github.com/lraulin/planner/pull/64). In the repository the human-facing outputs are overnight "Needs a decision" queues and spec freeze commits.

### Unit of work 1: a small spec, shaped, built and frozen in 13 minutes

1. Intent: the Register page's "Upcoming (next 14 days)" strip duplicated the restored Bills page. `ed4905c5` (2026-09-07 12:19) "Shape a Bills days-remaining column in place of the Register strip" adds `agent-os/specs/2026-09-07-1216-bills-days-remaining/{plan,shape,standards,references}.md` (234 lines) with trailer `Spec: agent-os/specs/2026-09-07-1216-bills-days-remaining`.
2. The plan (`plan.md`:5-11 @9f29b44c) opens with "Spec relationships": two Extends lines, a Supersedes scoped to "**only Task 8**" of an earlier spec, and an explicit "Does not supersede" line. It has decisions D1-D7 (D7 lists what is out of scope) and five acceptance checkboxes.
3. Implementation: `7b0d5ca3` 12:24 "Show days remaining on Bills next to Next charge"; `160863ff` 12:27 "Remove the Register upcoming-bills strip". Neither carries a `Spec:` trailer, although commits.md:106 asks for one "when the work implements a shaped spec".
4. Freeze: `f77fb524` 12:32 "Freeze the Bills days-remaining spec and record it on the roadmap". The plan gets "As built", checked boxes, one row in "Changes from original plan" (the column closes over `todayKey` because sort and filter get no column context), a live-data check ("Rent next charge 9/24 → 17 ..."), "Follow-ups: None", and a roadmap edit of 12 lines.
5. Review: none visible beyond the agent's own browser check, which the plan records.

### Unit of work 2: an open question that circled overnight reports for two months

1. The 2026-08-07 overnight report first raises per-user time zones. The 2026-09-12 report says: "**Per-user timezone is still the biggest open date question** (08-07, 08-25, 08-30). About 40 server-side `localDateKey(...)` calls read the _server's_ zone, UTC on Vercel ... The test suite pins `TZ=America/New_York`, so nothing in the gate sees it" (`agent-os/overnight/2026-09-12.md`:424-427 @9f29b44c).
2. In the meantime fixes landed site by site: `7e29ea96` 2026-08-25 "Read finance today from the wall clock, not UTC"; `2c0f0272` and `4e85beef` 2026-09-12; `af10984c` 2026-10-01 "Read "today" in Eastern time for the finance agent tools".
3. The decision was finally made in code, not in a spec or the overnight queue: `3cad66a8` 2026-10-13 creates `src/lib/schedule/readerZone.ts`, whose comment reads "One constant rather than a lookup: this is a one-person app and Lee's zone is the reader's zone" (`readerZone.ts`:12-14), with `READER_TIME_ZONE = "America/New_York"`, now appearing 24 times in 10 files under `src` (`git grep -o READER_TIME_ZONE HEAD -- src`). `agent-os/standards/development/dates.md` does not mention it (`git grep READER HEAD -- agent-os` returns nothing).

### Unit of work 3 (late phase): a cloud agent breaks master, and a bot-approved PR repairs it

`9f29b44c` (authored "Cursor Agent", 2026-12-07) went directly to `master` and failed typecheck. PR #64 (https://github.com/lraulin/planner/pull/64) says: "**Master does not typecheck, so production did not deploy.** ... production is still serving the Dec 2 build (42f7c961)". The PR was auto-approved by the Cursor Approval Agent ("Cursor Bugbot did not run on this PR after the wait window, and no approval policy on master requires human review"). It was still open at study time. CI runs only `on: pull_request` because "CI on push would duplicate the pre-push hook" (`.github/workflows/ci.yml`:6-8). Inferred: that assumption fails for cloud agents, which push without the local Husky hooks.

## Findings by problem

### P1 Cannot tell what is done

What they do: three layers of written status.
(a) Every spec `plan.md` has a status line, `**Status: active**` or `**Status: frozen / complete** (date)`, and acceptance checkboxes (`agent-os/specs/README.md`:45-48 @9f29b44c). At HEAD: 207 frozen, 7 active; frozen specs hold 1,849 checked and 57 unchecked boxes (script over `agent-os/specs/*/plan.md`, saved at `/tmp/claude-1000/s/562493055157/scratchpad/specboxes.txt`).
(b) `roadmap.md` is a ledger of "✅" entries, each citing its spec folder: 130 ✅, 1 🟡 ("Immediate navigation and an in-memory page cache", line 150), with "Still deferred:" notes inline.
(c) Overnight reports list "Shipped" with SHAs and "Gate status at end of run".

Evidence that it works: all 150 spec paths cited by the roadmap exist (script check: 0 missing). Spot checks of ✅ entries against code hold: Advanced Find at `/find` with `⇧⌘F` (`src/lib/commands/chords.ts`:147); `/chooser`, `/schedule/plan` and `/metrics` pages exist. Pomodoro is not marked ✅, and `git grep -il pomodoro HEAD -- src` finds nothing.

Cost: every freeze edits the roadmap, so 147 of its 165 commits also touch spec folders.

Where it breaks:
- Status lines lag reality. `5bc3d713` (2026-11-10) "Freeze eight specs whose work is done and verified" says "Six had every acceptance box met and were only never closed".
- Freezing does not guarantee checked boxes. `2026-08-22-1948-zero-based-budget/plan.md` is frozen (2026-08-22, line 3) with all 9 acceptance boxes unchecked (lines 234-250), and ten frozen specs have unchecked boxes.
- 64 of 214 spec folders are not cited in the roadmap, including October work such as `2026-10-30-0900-mcp-budget-editing`, so the roadmap is not a complete "done" list.
- Seven specs are still active, and at least three of them wait on a human step. `2026-07-30-2126-apple-reminders-drain` reads "server side complete and verified; awaiting on-device Shortcut run", and `c7d869fa` (2026-10-24) "Spell out the Amazon capture Lee runs before both specs freeze" records the blocking step.

The problem is visible in the repository: yes (the cleanup commit above).

### P2 A fix keeps coming back

What they do: turn each incident into a written rule plus a mechanical check.
- The Aug 1 → Jul 31 date bug became the UTC-noon encoding standard, with "Do **not** 'fix' with `startOfDay` on the server — that is process-local and reintroduces the bug" (`agent-os/standards/development/dates.md`:24-35) and required regression tests (lines 108-126).
- A `ReferenceError` that shipped on every page with "lint, typecheck, 2000 tests and the build all passing" became `npm run smoke` (AGENTS.md:124-131; `scripts/smoke.mjs` header) and an ESLint ban on type re-exports from "use server" files (`eslint.config.mjs`:120-136).
- Two date-bomb test failures (Oct 1 and Oct 10) became `scripts/test-future.mjs` ("each patched after it had already broken a push", header lines 9-15).
- The `/fix-bug` skill says "the patch is small, plausible, passes review, and leaves the cause in place, so the bug returns wearing different clothes" and requires checking whether "the same pattern repeats" (`.agents/skills/fix-bug/SKILL.md`:22-26; AGENTS.md:163-166).
- A completion-cascade decision that "an agent once proposed changing to paper over" became a warning comment on `scheduleStatusById` (`4ab3391f` body).

Evidence of recurrence: the time-zone class (unit of work 2) was fixed at least six times site by site (`7e29ea96`, `2c0f0272`, `4e85beef`, `af10984c`, `3cad66a8`, `a1ceb697`) before one constant settled it. Files most touched by commits starting Fix/Stop/Keep/Refuse: `DataGrid.tsx` 14, `tree/mutations.ts` 12, `schema.ts` 11, `OutlineGrid.tsx` 11.

Where it breaks: smoke, test-future and flow-audit are "a step you take, not one that takes itself" (AGENTS.md:130-131); none runs in a hook or CI.

### P3 Deferred things vanish

What they do:
- Each frozen spec ends with "Follow-ups (new work — not amendments to this frozen spec)" (`agent-os/specs/README.md`:100-101).
- Overnight reports have "Needs a decision" ("the queue Lee works from in the morning", `overnight/SKILL.md`:246-248) and "Noticed but didn't touch".
- The roadmap carries "Still deferred:" notes and a "What remains unresolved" section for GTD.
- The overnight skill tells unattended agents to take "deferred follow-ups explicitly listed at the end of a frozen spec" (`overnight/SKILL.md`:96-99).

Evidence of loss:
- 151 frozen plans have a Follow-ups heading, holding 447 top-level bullet items; only 10 of those bullets contain the word done, shipped or superseded, and some of those 10 are not completion markers (script over `##`/`###` Follow-ups headings in frozen `agent-os/specs/*/plan.md`, top-level `- ` bullets). By rule frozen specs are not edited, so a follow-up done later is never marked there. Inferred: the follow-up lists are effectively write-only unless the roadmap repeats them.
- Overnight "Noticed but didn't touch" holds 113 items across 22 reports. The roadmap never references `agent-os/overnight/` (`grep -c overnight roadmap.md` = 0). Example: the 2026-10-16 report notes a monthly task recurrence drifting from the 31st to the 28th (`src/lib/recurrence/pattern.ts:134`), and `pattern.ts` has no commit since.
- Only the first three overnight reports (Aug 4-6) mark their decisions closed ("Decisions — done ... closed on 2026-08-07"); 2026-08-07 through 2026-10-12 carry 45 "Needs a decision" items with no closed markers (script count), apart from one struck-through item on 10-16.
- Roadmap deferrals went stale the other way: `ef7117aa` (2026-09-10) "Stop the roadmap deferring Find deep links that shipped ... A reader planning from the roadmap would have picked up finished work."

### P4 The instructions keep growing

What they do: AGENTS.md grew from 19 lines (2026-07-26) to 282 (HEAD), with two deliberate trims.
- `c82da1aa` (2026-08-08, 182 → 136): "the spec lifecycle was a third copy of what agent-os/specs/README.md and shape-spec/SKILL.md already document ... the always-loaded file paid for guidance that was authoritative elsewhere and free to drift."
- `4ab3391f` (2026-10-30, 240 → 227): "AGENTS.md loads into every session of every harness ... so it should hold only what binds every session. An audit against the 'measure, delete the discoverable, remove contradictions' method found ..."

They also keep detail out of the always-loaded file:
- "Full rules:" pointers to standards (AGENTS.md:62, 105, 135, 156).
- Standards load through `index.yml` one-line descriptions and `/inject-standards`.
- Spec `standards.md` files reference standards rather than copying them (`171aafa4`; `cf70698c` removed 51,132 lines of inlined standards from 33 specs).
- Quiet gates (`scripts/gate.sh`): "A passing gate that narrates itself costs tokens in every agent session" (`.husky/pre-commit`).

Cost and limits: growth resumed after each trim (136 → 240 → 282) as new tools and environments arrived (Deslop +30 lines in `e8b61862`, Cursor Cloud +21 lines in `684d60fb`, production access +22 lines in `c8a620a1`). Standards grew the same way: `components/data-grid.md` went from 170 lines (2026-08-04) to 768 (HEAD). See "Instruction files in detail".

### P5 Cannot tell which part a change belongs to

What they do: a written four-layer dependency rule ("This is the highest-value rule in the file. It is what lets an agent work inside `src/lib/fitness/` without touching the schedule", `clean-code.md`:13-45). "When a change wants to cross a layer the wrong way, that is the signal to stop and move logic down." For domain semantics, two external reference packs decide where truth lives: "When behavior is ambiguous ... Check `docs/achieve-planner/`" (AGENTS.md:24-38), and for budget numbers "Actual still defines the envelope arithmetic. But where Actual and YNAB disagree, YNAB is the default answer" (AGENTS.md:40-58).

Doc against code: `git grep 'from "@/app/' HEAD -- 'src/lib/**'` returns 0 hits, and no component imports the `db` client. One component makes a value import from `@/db/schema` (`src/components/houses/HouseDrawer.tsx:29` imports `HOUSE_STATUSES`), where the rule says components "may `import type`". The layer rule is not lint-enforced: there is no import-boundary rule in `eslint.config.mjs`.

### P6 Decisions do not persist

What they do:
- Frozen specs are "Historical as-built decision record[s]". Change goes through a "new delta-spec" with **Extends** and **Supersedes** lines that name the exact decision replaced (`agent-os/specs/README.md`:76-89).
- Commits carry `Spec:` trailers, so `git blame` leads back to intent, and `.husky/commit-msg` rejects malformed or nonexistent spec paths (`0bea0c62`, 2026-08-10).
- Retrieval order: "Specs say what must be true; commits say how ... If specs, code, and history disagree, surface the mismatch — never infer a new requirement from a commit or silently rewrite a frozen spec" (AGENTS.md:200-207).
- `/fix-bug` Step 1 checks whether behaviour "is **deliberate**" and if so says "do not silently reverse a decision".
- Standing preferences are written with the reason they are needed, e.g. "This is a decision, not an oversight — do not 'fix' it" about not using Conventional Commits (commits.md:66-71).

Evidence it was needed: `4ab3391f` found that the YNAB-wins budget rule "lived only in Claude's private memory, so every other harness started from the opposite default", and that "The completion-cascade decision was likewise memory-only". Both moved into the repository.

Where it breaks:
- `Spec:` line use fell from 405 commits in August to 67 in September and 58 in October (commits whose message has a line starting `Spec:`, `git log --format=%B`; git's trailer parser finds only 333, 29 and 29 because many messages put a blank line between `Spec:` and `Co-Authored-By:`). Implementation commits often omit it (unit of work 1).
- Decisions settled in code comments (`READER_TIME_ZONE`) do not reach the standards.

### P7 The product drifts from the intent

What they do: intent is written at three levels. `mission.md` (Achieve fidelity, "Default when ambiguous: match Achieve", line 36). `roadmap.md` phases. External reference packs that act as an oracle for "correct": the overnight skill tells agents "Deltas between a spec's acceptance criteria and the code are bugs, not design questions" (`overnight/SKILL.md`:49-51). For Achieve parity there is an explicit coverage matrix (see hypothesis section). Deliberate divergence must be stated in the spec: "If we intentionally differ from Achieve, say so in the active feature spec" (AGENTS.md:34-35). Budget divergences from Actual are listed in `docs/actual-budget/README.md` "Where we diverge".

Evidence of drift:
- Finance started as Phase 3 "Exploratory ... not yet committed" (original roadmap, `d5a5a379`). It became 102k lines (about a third of `src`), 697 lines of the roadmap's "Financial planning" section, and the majority of commits in August through November (finance paths: Aug 223, Sep 138, Oct 88, Nov 63 commits).
- `mission.md` was last edited 2026-08-03 and never mentions finance (`grep -c -i 'financ|budget' mission.md` = 0).

Inferred: the drift is owner-chosen and recorded in the roadmap, but the top-level intent document was never updated to match. A reader of the mission alone would misjudge the product.

### P8 Documents drift from the code

What they do:
- Generated docs where possible: `docs/agent-api.md` is "Generated by npm run agent:docs. Do not edit by hand", with a `--check` mode.
- Hygiene is part of overnight work: "Correct stale documentation: a frozen spec that describes something that was later changed ... `roadmap.md` marking something as pending that has shipped" (`overnight/SKILL.md`:115-117).
- A rule against numbers in prose: `d6c6f398` "Drop counts and a Node version from run-planner that had gone stale ... since a number in prose is wrong the next time anything is added"; `061b8d1f` "Stop the smoke note naming a route count".
- Harness wiring is single-sourced (one SKILL.md, thin pointers).

Drift found at HEAD by this reader:
1. `agent-os/specs/README.md`:16 still describes `standards.md` as "Standards that applied (often full text + why)", which contradicts AGENTS.md:209 "A spec references standards; it never copies them" (rule added `171aafa4` 2026-08-26; README last changed 2026-08-10).
2. `.agents/skills/shape-spec/SKILL.md` Step 4 says the roadmap "is ~86 KB". It is 117,382 bytes at HEAD. This is the same kind of stale number `d6c6f398` removed elsewhere.
3. The roadmap's "Phase order (dependency sketch)" (lines 1509-1540) still starts "Phase 1 remaining ──► weekly planning workflow", which shipped as ✅ "Weekly planning wizard" (line 58), and lists "later: ... Plaid", while the body records the move back to SimpleFIN (line 1481).
4. `achieve-backlog-notes.md` says "`getCurrentUserId` is still a hard-coded dev user — Phase 2 Better Auth" and lists Task Chooser as future. Both shipped (roadmap lines 209 and 534).
5. `mission.md`:20 refers to "`Agents.md`" (the file is `AGENTS.md`).
6. `agent:docs:check` exists in `package.json`:18 but is not wired into `.husky/*` or `ci.yml` (grep), so the generated doc can drift silently. Whether it currently has: not verified, because nothing from the clone was run.

The ratchet claim held: every file in `OVERSIZE_FILES` is still over 600 non-blank lines by a rough count.

### P9 Work is badly sized or handed out

What they do:
- Size by spec: "If an item is big enough to deserve a spec, it is too big for tonight. Rule of thumb: if you can't describe the finished behavior in two sentences without using the word 'maybe', skip it" (`overnight/SKILL.md`:105-107).
- Size commits: "One logical change per commit ... the one agents break by default. An agent can produce a forty-file diff in a minute" (commits.md:26-30); "A 40-file diff at 3am nobody reviewed is a liability, not progress" (`overnight/SKILL.md`:139-140).
- Separate sessions: shaping and implementation run in different sessions (AGENTS.md:244-248).
- Overnight cycles: "Two abandoned cycles in a row on the same subsystem means leave that subsystem alone for the night" (`overnight/SKILL.md`:190-194).
- Parallel agents in one checkout: explicit-path staging and waiting out `.git/index.lock` (AGENTS.md:16-19).

Evidence: spec creation was 19 in July, 152 in August, 27 in September, 16 in October, 0 in November and December (`ls agent-os/specs | cut -c1-7 | sort | uniq -c`). Peak days reached 86 and 77 commits (2026-09-11 and 09-12, both overnight-heavy: the 09-12 report spans 53 commits). PR #21 bundles "Thirteen commits, one change each" (https://github.com/lraulin/planner/pull/21). Hand-off gaps show as specs left active (P1) and cloud-agent commits bypassing local gates (unit of work 3).

### P10 Cannot trust the output

What they do: the repository states its trust model plainly. "Since nobody reviews these before they land, the message is the record" (AGENTS.md:15). "Review agent output like a junior's ... Confident, plausible, and wrong is the failure mode" and "Put human effort into the expensive parts — layer boundaries, the data model, the `userId` scoping, domain rules" (`clean-code.md`:162-177).

Gates:
- pre-commit: lint (`--max-warnings=0`), typecheck, unit tests.
- pre-push: the full suite, starting Postgres if needed, because "a push with Docker stopped shipped unverified database code" (`.husky/pre-push`).
- commit-msg: limits "measured against the log".
- A Stop hook lints changed files at the end of each agent turn.
- CI on PRs.
- Lint ratchets.
- A cross-user test rule: "it is not done until a second user has tried to read, change, and delete the first user's row and failed" (AGENTS.md:111-114).
- Production writes are gated by a human: "Only after Lee has read the branch receipt and said yes" (AGENTS.md:180-182), enforced by `"ask": ["Bash(npx tsx scripts/prod.ts apply scripts/*)"]` in `.claude/settings.json`.

Overnight reports must say whether DB tests "actually ran (or skipped with Postgres down)" and cite a test name or screenshot for every shipped item. "A UI change you only typechecked is not verified" (`overnight/SKILL.md`:168-170).

Where it breaks:
- Gates live in local hooks, so a cloud agent's direct push broke master and production deploy at HEAD (PR #64).
- PR review is a bot approving bot-written code: "Approved. Cursor Bugbot completed successfully ... with no unresolved findings" (PR #61, https://github.com/lraulin/planner/pull/61). Bugbot did find a medium-severity issue on #61's first head ("Newest rows hide valid mismatch candidates").
- "A green gate is not proof the app runs" (AGENTS.md:124) is answered only by manual smoke.

### P11 Overwhelm over time

What they do: the overnight report is written "to be read over coffee", and "Needs a decision ... is the queue Lee works from in the morning" with a recommendation attached (`overnight/SKILL.md`:8-10, 246-248). Agents are told to retrieve narrowly rather than read everything ("Retrieve context narrowly", AGENTS.md:200). The roadmap is grepped, not read (shape-spec Step 4).

Evidence of strain:
- The decision queue stopped being visibly closed after the first three reports (P3).
- The time-zone question recurred across four reports.
- Overnight runs stopped after 2026-10-16.
- Spec creation stopped after Oct 30.
- November work shifted to dependency PRs and a burst of Deslop-driven deduplication (2026-11-01 and 11-02: 111 commits such as "Share the transaction-row and analytics-row test builders").
- `5bc3d713` was a catch-up sweep that freezes eight specs.

Inferred: the project reached maintenance mode, and the management apparatus (overnight, specs) was not kept running at low intensity. Whether that is overwhelm or completion cannot be told from the repository.

### P12 Document sprawl

What they do: a fixed layout (`agent-os/product`, `agent-os/standards`, `agent-os/specs/<dated-slug>`, `agent-os/overnight/<date>`), with one roadmap as the index into specs. They also prune duplicates: `cf70698c` "Replace inlined standards in 33 specs with references and a pinned SHA" says the copies were "3.05 MB ... 54% of all spec markdown" and "any grep over agent-os/specs returned the standard 33 times before it returned the spec that discussed it". `c6f4c1ce` reorganised a 190-file scrape into `docs/achieve-planner/`.

Evidence of sprawl: `agent-os/**/*.md` is 87,907 lines against 312,650 lines of `src` code. Specs make up 75,404 markdown lines in plan, shape, standards and references files (841 markdown files under `agent-os/specs`). Markdown files added per month: July 108, August 836, September 116, October 67. The single place to look (the roadmap) is itself 117 KB, which the instructions tell agents not to read whole.

### Other: Multi-harness instruction parity

Five harnesses (Claude Code, Codex, Grok, Copilot, Cursor) must see the same rules. The solution is one canonical `SKILL.md` per workflow plus a thin pointer per harness (`.agents/skills/README.md`), with AGENTS.md read natively by Codex, Cursor and (since `bc848277`) Claude Code. The failure it addressed was a rule that existed only in one harness's private memory (`4ab3391f`). Another was a commit rule ("no AI attribution") that never held because "AGENTS.md never carried it, so the harness's attribution instruction won on 400 commits since the rule appeared" (`e37a1aeb`, 2026-10-30).

No evidence found for: (none; every problem P1-P12 has evidence).

## Intent and status: the hypothesis

Partly present, in three forms.

1. Per-feature intent → checklist → frozen record. Each spec writes decisions (D1..Dn), out-of-scope items and acceptance checkboxes. Implementation checks them, records "Changes from original plan" (planning guess against as-built), then freezes. The roadmap aggregates frozen specs into ✅ entries. This is close to the hypothesis at feature scale, and it largely worked: 1,849 of 1,906 frozen checkboxes are checked, and every roadmap spec reference resolves. Its weaknesses: status lines lag (8 specs closed in a sweep on 2026-11-10); freezing does not enforce checked boxes (zero-based-budget frozen with 9 unchecked); follow-ups are write-only; 64 specs never reached the roadmap; and the practice stopped (no specs after October 30).

2. Reference-product parity matrix. `docs/achieve-planner/grid-columns.md` is a full inventory of the original app's grid fields (the "wish" list), and `agent-os/specs/2026-08-04-1530-grid-column-parity/plan.md` holds a coverage matrix that marks each field ✓ default / ✓ optional / unsupported with a note, plus stated rules for when a field is deliberately not added ("do not add a blank placeholder or invent a data model solely to fill a grid menu"). This is exactly "investigate each wish for where the product fits, and turn it into a checklist". It was frozen the same day (2026-08-04) and never re-run. Its "unbuilt Contacts, File Organizer, Resources" entries are now stale because `/library/contacts` and `/library/resources` exist. Only three later specs cite it. The budget equivalent, `docs/actual-budget/README.md` "Where we diverge", is a maintained divergence list (last changed 2026-09-05), but it records only divergences, not coverage.

3. Overnight as an intent checker. `/overnight` tells agents to "Read the recent specs ... and check the as-built behavior actually matches. Deltas between a spec's acceptance criteria and the code are bugs" (`overnight/SKILL.md`:49-51). The 2026-08-04 report is a clean example: a frozen decision (expiry derived at read time) was found implemented "in most places rather than all of them", fixed, and closed. This was used for 22 nights (Aug 4 to Oct 16), then stopped.

Missing: no living, product-wide matrix of high-level wishes (mission-level) against current state. `mission.md` was not maintained (P7), and the roadmap is a narrative ledger rather than a checklist with statuses for unfulfilled wishes (only one 🟡 marker; no explicit "not yet" markers apart from prose).

## Instruction files in detail

AGENTS.md line count over its history (`git show <c>:AGENTS.md | wc -l` for every commit touching it):

| Commit | Date | Lines | Change |
|---|---|---|---|
| 8c003689 | 2026-07-26 | 19 | created |
| f4d483ad | 2026-07-28 | 72 | spec lifecycle added |
| 16467a89 | 2026-07-28 | 90 | harness-portable commands |
| b637f6f6 | 2026-07-28 | 110 | testing standard |
| c6f4c1ce | 2026-08-03 | 126 | Achieve reference pack |
| 9a5b733a | 2026-08-04 | 128 | overnight |
| 7141d793 | 2026-08-07 | 139 | commit style |
| 49e9f1b5 | 2026-08-07 | 147 | smoke check |
| 025370aa | 2026-08-08 | 163 | /fix-bug |
| 79a693ac | 2026-08-08 | 177 | .agents/skills canonical |
| 12fb9b24 | 2026-08-08 | 182 | symlink staging warning |
| c82da1aa | 2026-08-08 | 136 | trim: duplicated lifecycle removed |
| c5441fed | 2026-08-08 | 133 | attribution ban dropped |
| 0bea0c62 | 2026-08-10 | 142 | intent vs history retrieval |
| 54ca979f | 2026-08-22 | 156 | budget references |
| c6d5c1fb | 2026-08-23 | 177 | "change the model" rule |
| 171aafa4 | 2026-08-26 | 191 | reference-not-copy, token economy |
| 8b04ba3e | 2026-08-27 | 208 | — |
| c8a620a1 | 2026-10-23 | 231 | production DB access |
| d2e641b9 | 2026-10-30 | 240 | TypeScript/React code shape |
| 4ab3391f | 2026-10-30 | 227 | trim: audit, memory-only rules moved in |
| e8b61862 | 2026-10-30 | 257 | Deslop MCP |
| dcaf2a6f | 2026-10-30 | 261 | Deslop suppression rule |
| 684d60fb | 2026-10-31 | 282 | Cursor Cloud section (Cursor Agent) |

Structure at HEAD: Git (pre-authorised push, commit style pointer, shared index, worktrees) → Achieve reference → budget references → Code shape → Deslop → Tests → Choosing the design → Fixing bugs → Production database → Agent OS and spec lifecycle → Cursor Cloud → the Next.js auto-block, which `next dev` re-adds ("Removing it from a diff only re-creates the uncommitted change", line 280).

Layering:
- Always loaded: AGENTS.md (282 lines).
- On demand: 8 skills (2,075 lines), 18 standards (3,484 lines, selected via the 47-line `index.yml` descriptions), the specs README, the reference packs.
- Per harness: 1-15-line pointers.
- Mechanically enforced: ESLint config comments that cite the standard they enforce (e.g. "development/typescript-react.md"), hooks with rationale comments.

How it is kept small:
- Pointer pattern: "Full rules: `agent-os/standards/...`. The short version ...".
- Two audit-driven trims.
- Moving maintainer-only material to `.agents/skills/README.md` (`4ab3391f`).
- "Hook-enforced detail ... only the pitfall each implies stays" (`4ab3391f` body).

Why it is not smaller: each new tool (Deslop), environment (Cursor Cloud) or risk (production access) added an always-loaded section.

Skills: shape-spec grew from 267 lines (as `.claude/commands/agent-os/shape-spec.md` in `e9757f78`, the Agent OS upstream import) to 422. Other skills are near their imported size and rarely edited (fix-bug 2 commits, plan-product 2, index-standards 2).

## What the human reads and what is trusted

- Read by the human, by the repository's own design:
  - Overnight "Needs a decision" items with recommendations.
  - Production data-change receipts before `apply` ("the receipt goes to Lee", AGENTS.md:178-182).
  - Shaping Q&A through structured questions (shape-spec Steps 1-7).
  - Freeze steps that need a human action (on-device Shortcut runs, Amazon capture, `2026-10-24` commits).
  - The 2026-08-04 overnight report addresses the owner directly ("No reconsideration needed in the morning").
- Trusted without human reading: commits to master ("nobody reviews these before they land", AGENTS.md:15); PRs approved by the Cursor Approval Agent; Dependabot PRs merged in batches (e.g. 2026-11-11 to 12-02).
- What carries the trust: the hooks; tests with a cross-user case; `smoke`; and the commit body as the record of "What you verified" (commits.md:96-99). The owner's stated priority is where human effort goes: "layer boundaries, the data model, the `userId` scoping, domain rules" (`clean-code.md`:176-177).

## How practices changed over time

- 2026-07-26 AGENTS.md (19 lines), Claude settings.
- 2026-07-27 Agent OS imported: commands under `.claude/commands/agent-os/`, `standards/index.yml`, product mission/roadmap/tech-stack (`e9757f78`, `d5a5a379`); first spec.
- 2026-07-28 Spec lifecycle "active → freeze" with "Changes from original plan" (`f4d483ad`); Prettier pre-commit; testing standard.
- 2026-08-03 Achieve reference pack reorganised (`c6f4c1ce`).
- 2026-08-04 `/overnight` added (`9a5b733a`); first overnight report; grid-column parity matrix.
- 2026-08-05 Copilot and Codex configuration.
- 2026-08-07 Commit standard written from "the commit style 305 commits already follow" (`7141d793`); commit-msg hook; smoke check.
- 2026-08-08 `/fix-bug`; skills moved to `.agents/skills` canonical (`79a693ac`); first AGENTS.md trim; attribution ban dropped and Claude trailers begin (`0c047b4e` is the first).
- 2026-08-10 Intent and history separation; Extends/Supersedes; `Spec:` trailer validated by hook (`0bea0c62`).
- 2026-08-26 Token economy: quiet gates, reference-not-copy, roadmap grepped not read (`171aafa4`); 51k lines of inlined standards removed (`cf70698c`).
- 2026-08-27 CI on pull requests (`9368cb1e`).
- 2026-09-29 First owner PRs (#19-#21); PR flow alongside direct pushes.
- 2026-10-13 Read-latency standard, perf scripts.
- 2026-10-16 Last overnight report.
- 2026-10-23 Production access rules in AGENTS.md.
- 2026-10-30 Audit trim of AGENTS.md; CLAUDE.md symlink dropped; no-AI-attribution rule dropped; Deslop MCP; 600-line ratchet; last spec folder created.
- 2026-10-31 Cursor Cloud agent section (PR #44, branch `cursor/cloud-agent-notes-895a`).
- 2026-11-01/02 Deslop deduplication burst; Node 26, ESLint 10 PRs.
- 2026-11-10 Catch-up freeze of eight specs.
- 2026-12-01 to 07 Claude cloud session PR #61; Cursor Bugbot and Approval Agent reviews; Cursor Agent direct push breaks typecheck (PR #64).

## Tried and abandoned

- **CLAUDE.md symlink.** Introduced in July, dropped 2026-10-30 (`bc848277`). Replaced by Claude Code reading AGENTS.md natively. Stated reason: "the symlink no longer does anything; checked with a fresh headless session".
- **Workflows as `.claude/commands/agent-os/*.md`.** Introduced 2026-07-27, replaced 2026-08-08 by `.agents/skills/*/SKILL.md` plus per-harness pointers (`79a693ac`, which deleted 7 command files). Reason (inferred from `.agents/skills/README.md`): one canonical copy for four or five harnesses.
- **AI-attribution ban.** In AGENTS.md until `c5441fed` (2026-08-08): "That restriction exists for the client-deliverable work repos, not here". It reappeared in commits.md on 2026-08-07 and was dropped `e37a1aeb` (2026-10-30) because "it never held here anyway".
- **Inlining standards into each spec's `standards.md`.** From the Agent OS template (July) until 2026-08-26. Replaced by references plus a pinned standards SHA (`cf70698c`). Reason: write-only copies that polluted search (quoted in P12).
- **Reading the roadmap whole while shaping.** Dropped 2026-08-26 (`171aafa4`), replaced by grep plus reading the matching phase section.
- **`/overnight` unattended runs and reports.** 2026-08-04 to 2026-10-16. Never formally retired (the skill was still edited 2026-10-30). No stated reason. Inferred: overtaken by cloud agents working through PRs and by reduced activity.
- **`achieve-backlog-notes.md` idea inventory.** 2026-07-28 to 2026-08-10, silently abandoned and now stale (P8). The roadmap took over.
- **Teller as bank-sync provider.** A spec renamed to `live-bank-sync` and retargeted to Plaid (`5d97fb56`, 2026-08-15), then SimpleFIN; the roadmap records the moves (line 1465-1481). This is a product pivot, shown as an example of a spec being renamed rather than frozen and superseded.
- **Copilot SWE agent PR.** PR #6 (2026-08-14) was closed unmerged (https://github.com/lraulin/planner/pull/6), and no further Copilot agent PRs followed.

## Claims versus evidence

- Author says "Significant work is shaped with `/shape-spec`" (AGENTS.md:194). Backed through October (214 specs). Not after: 0 spec folders in November and December despite 151 commits, and some November commits are behaviour changes (e.g. "Retire the budget Move up and Move down commands", 2026-11-10).
- Author says "Specs ... say so" when diverging, and frozen specs are as-built records. Mostly backed (1,849 checked boxes); counter-example: zero-based-budget frozen with 9 unchecked.
- Author says commits.md "trailer ... is the link from a blamed line back to intent". Partly backed: 541 `Spec:` lines, concentrated in August (405 commits); implementation commits often lack it.
- Author says "Nobody reviews these before they land" (AGENTS.md:15). Backed: 0 human reviews on any PR; only bot reviews.
- Author says the AGENTS.md 2026-10-30 audit removed contradictions. Mostly backed, but the specs README contradiction (standards "often full text") survives, and shape-spec's "~86 KB" is stale.
- Author says "This code is mostly agent-written" (AGENTS.md:164). Plausible; trailers show 32% to 41% (see Qualification for the undercount reasons). Not independently verifiable.
- Assignment notes say "a status-against-intent example". Backed at feature level (specs plus roadmap) and for one parity matrix. Not backed at mission level.

## Costs, limits, and what does not transfer

- Cost:
  - 87,907 lines of agent-os markdown for 312,650 lines of code.
  - Every feature produces 4 files, around 250 lines even for a 13-minute change (unit of work 1).
  - The roadmap needs an edit at every freeze (147 commits).
  - Cleanup sweeps were needed (33-spec de-inlining, 8-spec freeze sweep, roadmap correction commits).
- Suits: one owner, a reimplementation with an external oracle (the Achieve manual, Actual Budget source) that defines "correct", high-velocity agent output, and an owner willing to answer structured questions during shaping and to read a morning report.
- Breaks down when:
  - The owner's attention drops: freeze sweeps lag, the overnight decision queue stops being closed, and spec authoring stopped.
  - Work moves to cloud agents without the local hooks.
  - A decision is made in code during unspecced work (READER_TIME_ZONE).
  - The single index (the roadmap) outgrows what any agent should read.
- Does not transfer:
  - The "frozen spec, never edit" rule makes follow-ups write-only. A team would need a live backlog, which this repository never had (0 issues).
  - Direct pushes to master without review depend on a single owner.
  - The external-reference-pack approach depends on a reference product existing.

## Notable excerpts

- "**Clear, durable intent is the scarce asset; code is regenerable.** Specs capture what we meant to build and why — not every line of implementation detail." (AGENTS.md:197-198 @9f29b44c)
- "A later delta overrides only the decisions it explicitly supersedes. If specs, code, and history disagree, surface the mismatch — never infer a new requirement from a commit or silently rewrite a frozen spec." (AGENTS.md:204-207)
- "This is **spec-anchored during active work**, then **spec-first (frozen)** after completion — not 'markdown as Terraform.'" (`agent-os/specs/README.md`:115-116)
- "**Needs a decision** is the most valuable section — it is the queue Lee works from in the morning. Every time you decline an item for ambiguity, it goes there with your recommendation, not just the question." (`.agents/skills/overnight/SKILL.md`:246-248)
- "That rule lived only in Claude's private memory, so every other harness started from the opposite default." (`4ab3391f`, 2026-10-30)
- "These 33 standards.md files held 3.05 MB of verbatim copies ... any grep over agent-os/specs returned the standard 33 times before it returned the spec that discussed it." (`cf70698c`, 2026-08-26)
- "A passing gate that narrates itself costs tokens in every agent session that commits, and nobody reads a green vitest run." (`.husky/pre-commit`)
- "Six had every acceptance box met and were only never closed" (`5bc3d713`, 2026-11-10)
- "A reader planning from the roadmap would have picked up finished work." (`ef7117aa`, 2026-09-10)
- "Approved. Cursor Bugbot did not run on this PR after the wait window, and no approval policy on master requires human review." (PR #64 review by cursor[bot], https://github.com/lraulin/planner/pull/64)

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Dated spec folder per significant change (plan/shape/standards/references) | P1, P6, P9 | 2026-07-27 | Changed: unused since 2026-10-30 | `agent-os/specs/README.md`; `ls agent-os/specs` |
| Active → frozen lifecycle with "Changes from original plan" | P6, P8 | 2026-07-28 (`f4d483ad`) | In use while specs are written | `agent-os/specs/README.md`:39-105 |
| Delta specs with Extends/Supersedes naming the replaced decision | P6 | 2026-08-10 (`0bea0c62`) | In use | `agent-os/specs/README.md`:76-89 |
| `Spec:` commit trailer validated by commit-msg hook | P6 | 2026-08-10 | Changed: used far less after August | `.husky/commit-msg`; trailer counts |
| Roadmap as ✅ ledger citing spec folders, updated at freeze | P1, P3, P7 | 2026-07-27, ledger form from about 2026-07-28 | In use; summary sections stale | `agent-os/product/roadmap.md` |
| Shaping and implementation in separate sessions | P9, P4 | 2026-08-26 (`171aafa4`) | In use | AGENTS.md:244-248 |
| `/overnight` unattended runs with a morning report and decision queue | P3, P10, P11 | 2026-08-04 (`9a5b733a`) | Dormant since 2026-10-16 | `.agents/skills/overnight/SKILL.md`; `agent-os/overnight/` |
| `/fix-bug` root-cause protocol and "check whether the pattern repeats" | P2 | 2026-08-08 (`025370aa`) | In use | `.agents/skills/fix-bug/SKILL.md`; AGENTS.md:154-166 |
| Incident → standard plus check script (dates.md, smoke, test-future, flow-audit) | P2, P10 | Aug to Oct | In use; scripts manual only | `dates.md`:24-35; `scripts/test-future.mjs` |
| External reference packs as the oracle for "correct" (Achieve, Actual) | P5, P7 | 2026-08-03 / 2026-08-22 | In use | AGENTS.md:24-58; `docs/` |
| Parity coverage matrix against the reference inventory | P7, P1 | 2026-08-04 | Abandoned after one use (frozen) | `agent-os/specs/2026-08-04-1530-grid-column-parity/plan.md` |
| Always-loaded AGENTS.md audited and trimmed; detail behind "Full rules:" pointers | P4 | 2026-08-08, 2026-10-30 | In use; file still growing | `c82da1aa`, `4ab3391f` |
| Standards loaded on demand via `index.yml` descriptions | P4, P12 | 2026-07-27 | In use | `agent-os/standards/index.yml` |
| Reference standards with pinned SHA, never copy | P12, P4 | 2026-08-26 | In use | `cf70698c`; AGENTS.md:209-215 |
| One canonical SKILL.md with thin per-harness pointers | P4, P8, Other | 2026-08-08 | In use | `.agents/skills/README.md` |
| Moving memory-only rules into repo files | P6 | 2026-10-30 | In use | `4ab3391f` |
| Quiet gates (silent on pass) | P4, P11 | 2026-08-26 | In use | `scripts/gate.sh` |
| Local hook gates (pre-commit, pre-push with Postgres) | P10 | July/August | In use; bypassed by cloud agents | `.husky/*`; PR #64 |
| CI on pull_request only | P10 | 2026-08-27 | In use; gap for direct pushes | `.github/workflows/ci.yml` |
| Lint ratchets (600-line cap, may-only-shrink list) | P10, P4 | 2026-10-30 | In use | `eslint.config.mjs`:15-30, 153-166 |
| Deslop find-similar before authoring | P2, P10 | 2026-10-30 | In use | AGENTS.md:69-101 |
| Human approval for production data changes via permission rules | P10 | 2026-10-23 | In use | `.claude/settings.json`; AGENTS.md:168-188 |
| Remove numbers from prose instructions | P8 | 2026-09-12 / 2026-10-12 | In use (one miss: "~86 KB") | `061b8d1f`, `d6c6f398` |
| Generated API doc from executable registry | P8 | August | In use; check not wired into gates | `docs/agent-api.md`:1; `package.json`:18 |
| Bot PR review and auto-approval (Cursor Bugbot, Approval Agent) | P10 | 2026-12 | New | PRs #61, #64 |
| Catch-up freeze sweep | P1 | 2026-11-10 | One-off | `5bc3d713` |

## Open questions and thin evidence

- Model share is uncertain: trailers cover 32% to 41%. Codex, Grok and Copilot sessions leave no mark, and before 2026-08-08 attribution was banned. The repository's "mostly agent-written" claim is not independently testable.
- Why `/overnight` stopped after 2026-10-16 is not stated anywhere. Neither is whether the 45 open "Needs a decision" items were resolved off-repository (for example in chat).
- The `planner-agent` repository named in README.md:50-52 (conversation prompts and skills) is not public, so the assistant-side management cannot be studied.
- Whether `docs/agent-api.md` matches the registry at HEAD was not verified (nothing was run).
- November and December show little management activity. It cannot be told whether the project is complete in the owner's eyes or paused.
- Claude's "private memory" (mentioned in `4ab3391f`) was an unversioned instruction layer whose size and content are invisible here.
- The roadmap's ✅ entries were spot-checked (about 6), not audited exhaustively.
