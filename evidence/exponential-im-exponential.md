# exponential-im/exponential

An open-source "operating system for AI-native organisations" (goals, projects, actions, tickets, meetings, decisions, CRM, an assistant called Zoe) built on Next.js/tRPC/Prisma with Electron and Tauri shells, developed by one person who uses the product itself as the tracker for building it.

## Studied

- URL: https://github.com/exponential-im/exponential
- HEAD studied: `6f1dbbb9` (2026-12-09 09:40 -0300, "feat: Bug flow: narrow the section to one label (#1299)").
- Clone type: full clone (`gh api repos/exponential-im/exponential --jq .size` = 84143 KB), LFS smudge skipped.
- Date of study: 2026-12-09.
- Sources used:
  - git history (all 2926 commits): logs, file histories, line counts of instruction files at every commit that touched them, deletions, renames.
  - Files at HEAD: CLAUDE.md, AGENTS.md, CONTEXT.md (sampled), docs/agents/*, docs/adr/* (5 read in full, the rest counted and grepped), dev-docs/AGENT_QUALITY.md, AGENT_PRINCIPLES_AUDIT.md, DOCS_AUDIT_2026-09.md, DOCS_QUARTERLY_AUDIT.md, design/PRODUCT.md, .pr_agent.toml, all 18 workflows (6 read in detail), .husky/pre-commit, .claude/settings.json, .taskmaster/, .beads/ (from git, at `930e7415`), .ralphrc, cursor-era files, content/docs/build/features-prds-tickets.md, content/docs/method/agent-principles.md, content/blog/the-self-steering-method.md.
  - GitHub: all 61 issues listed (titles, authors, states); all 1237 pull requests listed via the REST API (title, author, head and base branch, labels, body length, merged_at) and via GraphQL (merged-by, comment and review authors for every PR); 3428 issue/PR comments since 2026-06-01 pulled in bulk and filtered by author; 6 PRs read in full (#400, #800, #1100, #1184, #1190, #1268, #1290, #1299); GitHub search counts for phrases in PR bodies; workflow run counts for 6 workflows; job logs of the last 30 runs of `exponential-requirements.yml` (2026-11-29 to 2026-12-09).
- Not reachable: the work tracker itself. Features, PRDs, EARS requirement rows, tickets, decisions (D-numbers) and Knowledge pages live in the hosted Exponential app (workspace `exponential`), not in git. Everything said here about that tracker is from the repository's own docs, workflows, commit messages, PR bodies and CI logs.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 4362 tracked files; 678,726 lines of `.ts`/`.tsx` (2113 `.ts`, 1117 `.tsx`), 311 `.sql` migration files; 1237 pull requests | `git ls-files \| wc -l`; `git ls-files -z -- '*.ts' '*.tsx' \| xargs -0 cat \| wc -l`; PR list via REST API |
| Long-lived | First commit 2025-02-15 (`464fc89b`, "Initialize T3 App"), latest 2026-12-09; 20 active months out of 23 (no commits in 2025-05, 2025-06, 2025-11); 2926 commits | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `git rev-list --count HEAD` (scout said 2924; HEAD has moved) |
| Mostly model-written | 807 of 2926 commits (27.6%) carry a `Co-Authored-By: Claude …` trailer. By month: 0 before 2025-07; 21/190 in 2025-08; 85/403 in 2026-02; 70/145 in 2026-05; 7/131 in 2026-07; 62/160 in 2026-09; 182/229 in 2026-10; 223/267 in 2026-11; 16/19 in 2026-12. PR bodies containing "Claude Code": 31/188 (Jun 2026), 9/113 (Jul), 22/178 (Aug), 95/161 (Sep), 211/225 (Oct), 256/268 (Nov). Trailer models: Claude Opus 4.5 to 5.5, Sonnet 4.5/4.6, Fable 5 to 5.2. 52 commit messages carry a "Generated with [Claude Code]" footer; 6 commits are authored by "Claude" | awk over `git log --format='%B%x01'`; GitHub search `is:pr created:<month> "Claude Code" in:body` |
| One person or tiny team | positonic (1206 commits) and "J△MΞS" (1623; squash merges made through the GitHub UI) share one email: 2829 of 2926 commits (96.7%). Others: Prajjawalk 66, 0xandi 25, Claude 6. 1204 of 1237 PRs opened by positonic | `git shortlog -sne HEAD`; PR authors from the API |

Verdict: large yes; long-lived yes (22 months); one person yes; mostly model-written only for the last three months (82% trailered since 2026-10: 421 of 515; October alone 79%), 28% overall by trailer. Inferred: the 2026-06 to 2026-08 PRs (PR-template bodies, "Ships: <ticket>" footers, worktree branch names) are probably agent-written without trailers, but absence of a trailer does not prove human authorship, so the overall share is a lower bound.

## What the project is

- README (`README.md@6f1dbbb9` line 7): "An open-source productivity and project management platform built with the T3 Stack. Manage projects, track goals and key results, plan your day with AI, and collaborate across workspaces." `design/PRODUCT.md@6f1dbbb9`: "Exponential is the operating system for AI-native organizations: goals cascade into projects, projects into actions and tickets, and AI agents handle execution alongside people." CONTEXT.md line 3: "Productivity OS that turns meeting transcripts into projects, actions, and decisions."
- Stack (CLAUDE.md "Architecture Overview"; `package.json`): Next.js 15.5, React 18, tRPC, Prisma/PostgreSQL, NextAuth v5 beta, Mantine 7 + Tailwind, Mastra agents in a separate repo (`../mastra`, reached through `MASTRA_API_URL`), Electron (`electron/`) and Tauri (`src-tauri/`) desktop shells, self-host Docker images.
- Layout: `src/app` (App Router; `(sidemenu)/w/[workspaceSlug]/…` workspace routes), `src/server/api/routers` (tRPC), `src/server/services` (business logic, access control in `services/access/`), `src/plugins/product` (products, features, tickets), `prisma/` (schema + 311 migrations), `content/docs` (user docs, 60 pages), `e2e/` (68 Playwright files), `contracts/` (the input shapes of procedures the Mastra agent tools call).
- The product contains the owner's management system: Products → Features → Scopes → EARS Requirements → Tickets → Actions; a Decision Log that projects ADR markdown from enrolled git repos (ADR-0060); a Product Roadmap view derived from feature status (ADR-0035); agent principals and "fixed principles" for agents (ADR-0071). PRODUCT.md: "The team building Exponential dogfoods it as its own tracker, so the builders are also the heaviest users."

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Main agent instructions | `CLAUDE.md` | commands, hard rules (colours, DB safety, merge rules), tracker usage, architecture notes, doc pointers | 732 lines | `a19cd47e` 2025-07-09 (152 lines) | `63018d8d` 2026-11-18 | owner, later agents (trailers on most 2026-10+ edits) | yes, but carries stale sections (see P8) |
| Agent pointer | `AGENTS.md` | points to CLAUDE.md and the Exponential tracker | 8 lines (was 40) | `44cfe22e` 2026-02-11 (beads onboarding text) | `96e5e607` 2026-11-15 | owner/agent | yes |
| Domain glossary | `CONTEXT.md` | canonical vocabulary with `_Avoid_` synonyms, inline dated decisions, ADR links | 1029 lines, 237,882 bytes | `12425856` 2026-05-14 (79 lines) | `5df90d60` 2026-12-08 | agents via `/grill-with-docs` and feature PRs | yes; touched by 171 commits |
| Architecture decision records | `docs/adr/` | hard-to-reverse decisions with alternatives | 101 files, numbers 0001 to 0090, 11 numbers used twice or three times | first ADR files 2026-05-15 | 2026-12-09 | agents in feature PRs | yes; 142 commits |
| Per-repo skill configuration | `docs/agents/` (issue-tracker 92, ai-bug-fixer 208, commenting 73, domain 43, estimation 41, git-flow 24, triage-labels 15 lines) | maps generic skills (mattpocock-derived, forked as `positonic/skills`) onto this repo's tracker, statuses, branches, estimation anchors | 7 files, 496 lines | `2b5f12d1` 2026-05-13 | `96e5e607` 2026-11-15 | agents | yes |
| Developer docs | `dev-docs/` | subsystem guides (ACCESS_CONTROL 609 lines, CRM_ARCHITECTURE 540, styling-architecture 472, AGENT_RUNS, AGENT_QUALITY, OBSERVABILITY …), plans, audits | 48 files | bulk-renamed from `docs/` in `97797f14` 2026-04-08 (30 renames) | 2026-12-02 | mixed | partly: 19 files have one commit (2026-04-08) and were never touched again |
| Quality pattern | `dev-docs/AGENT_QUALITY.md` | one procedure for a bad assistant answer; check layers; a status table of monitors | 93 lines | `63018d8d` 2026-11-18 (PR #1190) | 2026-11-18 | agent | yes |
| Principles audit matrix | `dev-docs/AGENT_PRINCIPLES_AUDIT.md` | maps each fixed principle to enforcement point, test and status (`enforced`/`tool-surface only`/`gap`/`guidance`) | 160 lines | `94dcb693` 2026-10-11 (PR #911) | `4caa4e26` 2026-11-15 | agents in each Phase 3 PR | yes |
| Docs audit and runbook | `dev-docs/DOCS_AUDIT_2026-09.md`, `DOCS_QUARTERLY_AUDIT.md`, `DOCS_STYLE_GUIDE.md`, `DOCS_PAGE_TEMPLATE.md` | one-off audit of user docs; quarterly checklist | 329 + 18 + 145 + 62 lines | 2026-09-28/29 | 2026-09-29 | agent | runbook yes; audit is a snapshot |
| Product intent | `design/PRODUCT.md`, `design/DESIGN.md` | users, purpose, positioning, anti-references, design principles; read by a design skill via `IMPECCABLE_CONTEXT_DIR=design` in `.claude/settings.json` | 44 + 121 lines | `33cf14bb` 2026-07-19 | 2026-08-13 / 2026-10-23 | owner/agent | lightly |
| PR review bot config | `.pr_agent.toml`, `.github/workflows/pr_agent.yml` | PR-Agent (Qodo) review-only, house rules mirrored from CLAUDE.md, `[blocker]`/`[minor]` tags | 127 + 81 lines | `5a459db0` 2026-06-29 (PR #309) | `01b8e151` 2026-11-18 | agents | yes; 7 commits |
| Auto-merge gate | `.github/workflows/pr-agent-automerge.yml` | squash-merges when CI is green and PR-Agent left nothing blocking on the reviewed commit | 356 lines | `a4ca2d72` 2026-10-09 (dry run, #850) | `a2d46544` 2026-11-14 | agents | yes; merged 196 of the PRs opened in Nov 2026 |
| Tracker merge hooks | `.github/workflows/exponential-promote.yml`, `exponential-requirements.yml` | on merge: move linked tickets QA→DONE; tick the merged scope's requirement rows | 86 + 103 lines | `cfcd20e0` 2026-07-23 (#413) | `bd6b5a76` 2026-10-11 | agents | yes; 850 runs each, last 100 all successful |
| Tracker token canary | `.github/workflows/exponential-auth-canary.yml` | alarms when the CI token for the tracker dies | 150 lines | 2026-08-12 (#560) | — | agent | yes; 39 of last 100 runs failed |
| Autonomous worker | `.github/workflows/ai-bug-fixer.yml`, `scripts/ai-bug-fixer/`, `docs/agents/ai-bug-fixer.md` | hourly: pick oldest `READY_TO_PLAN` ticket labelled `ai-fixable`/`ai-buildable`, run Claude Code, open a PR | 528-line workflow | `b0c77d02` 2026-06-21 (#269) | `d2dd8509` 2026-07-30 | agents | runs (3412 runs) but has produced one PR (#435) |
| Quarterly docs audit | `.github/workflows/docs-quarterly-audit.yml` | opens a tracker ticket each quarter with `docs:check` output and the checklist | 66 lines | 2026-09-29 | 2026-09-29 | agent | yes; 1 run so far |
| CI | `.github/workflows/test.yml` (+ e2e, preview-smoke, selfhost-smoke, prisma-migration-check, tauri-tests) | tsc, lint, `tokens:check`, unit tests, `docs:check`, migrations, integration tests (testcontainers), build, smoketest | 200 lines (test.yml); 18 workflows, 2308 lines total | first workflow 2025-08-07; test.yml `ff42b570` 2026-02-22 | 2026-11-29 | agents | yes |
| Commit hook | `.husky/pre-commit` | unit tests, docs `updated:` stamping, schema-without-migration block, hex colour grep, design-token ratchet | 72 lines | 2025-08 | `ace1a86b` 2026-10-23 | mixed | yes |
| Edit hook | `.claude/settings.json`, `.claude/hooks/eslint-check.sh` | PostToolUse ESLint on each edited file; allow-list | — | 2026-02-08 | 2026-07-24 | owner | yes |
| Agent contract | `contracts/agent-procedures.json`, `contracts/README.md`, `src/server/agentContract/` | inputs of procedures the Mastra tools call; unit test fails until regenerated | 2 files + 6 | `41989969` 2026-11-17 | 2026-12-07 | agent | yes |
| PR template | `.github/pull_request_template.md` | Type of change, DB changes, testing, checklist, docs, related issues | 41 lines | `b2e07d54` 2025-08-18 | `8962672c` 2026-09-28 | owner/agent | yes; filled on sampled PRs |
| Cursor era | `.cursorrules`, `.cursor/rules/*` (3), `cursor-tasks.md` | rules for Cursor; a checkbox task list | 124 + 41 lines | 2025-02-23/24 | 2025-08-14 | owner (no trailers) | no |
| Spec prompt | `.instructions/workflow-launch-sprint.md` | step-by-step build spec for one feature | 146 lines | `f61897a4` 2025-03-22 | same | owner | no |
| Task Master | `.taskmaster/` (tasks.json 1365 lines: 35 tasks in tags `master` and `whatsapp`, all `done`; 8 PRDs; `.taskmaster/CLAUDE.md` 417 lines), `.claude/commands/tm/` (48 files), `.claude/TM_COMMANDS_GUIDE.md`, `auto-implement-all-tasks.sh`, `.mcp.json` | PRD → tasks → automated implementation loop | 13 + 48 files | `78be3e20` 2025-08-09 | tasks 2025-08-12; PRD files to 2026-02-19 | agent tool | no; import dropped 2026-06-17, files and MCP config still present |
| beads | `.beads/` (issues.jsonl 589 issues) | in-repo issue tracker for agents | deleted | `a7295bb0` 2026-02-13 (mandate) | deleted `96e5e607` 2026-11-15 | agents | retired |
| Ralph loop | `.ralphrc` (2 lines: global rules file outside the repo, `TEST_CMD="npm run check"`), `.ralph-logs/.skipped` (empty) | autonomous loop config | 2 lines | `64971405` 2026-02-23 | same | owner | no evidence of use |
| Other agent assets | `.claude/agents/` (build-tester, log-analyzer), `.claude/prompts/` (3), `.claude/skills/` (56 files: react-best-practices, web-design-guidelines, vercel deploy), `.claude/commands/` (worktrees, smart-merge, serena), `.claude/plans/2026-04-27-actions-extraction.md` (735 lines), `.claude/templates/` (Serena) , `.kombai/` (25 files of design reviews) | personas, imported skills, one plan, design reviews | — | 2025-08 to 2026-04 | mostly one commit each | mixed | mostly no |
| Status files | `dev-docs/UX_IMPROVEMENT_PLAN.md` (status table with beads ids), `dev-docs/perf/page-load-baseline-2026-09-16.md` | a tracked list of friction points; a perf baseline | 125 / 120 lines | 2026-04-08 / 2026-09-16 | 2026-11-15 | agent | partly |
| Research notes | `docs/research/` (5), `docs/strategy/` (1) | competitor teardowns, strategy | 1,717 lines | 2026-08-05 | 2026-11-15 | agent | snapshots |
| User-facing changelog | `content/docs/whats-new.md` via `scripts/generate-whats-new.ts` | generated from merged `feat`/`fix` PR titles | — | `828ccc42` 2026-09-29 | — | script | yes |
| GitHub issues and labels | 61 issues; labels `no-automerge` (24 PRs), `pr-agent-ack`, `ai-bug-fixer`, `has-migrations`, `fast-track`, PR-Agent "Review effort N/5" | early tracker (2025), now only external reports and CI alarms | — | 2025 | issue #1074 (CI alarm) | owner, bots | marginal |
| Review bots on PRs | CodeRabbit (PRs #48 to #311, to 2026-06), PR-Agent via github-actions (from 2026-06), Greptile (#792 to #914, 2026-10 only), Codex connector (#985 to #1299), `exponential-automerge` bot | automated review and merge | — | — | — | bots | PR-Agent, Codex, automerge active |
| External, not in git | the Exponential app (features, requirements, tickets, decisions D-NNNN, Knowledge pages); `positonic/skills` plugin (`/grill-with-docs`, `/to-prd`, `/to-robo-prd`, `/to-tickets`, `/start-ticket`, `/implement`, `/ship-ticket`, `/to-bug`, `/estimate-points`, `/wayfinder`); a global Claude Code hook that blocks tracker CLI calls without the agent `HOME=` prefix; the `pr-agent-ack-guard` hook | the actual tracker and most of the process | — | 2026-02-11 onward | — | owner + agents | yes |

## How work flows

Sizing and handing out (as documented, 2026-10 onward):
- Feature work: `/grill-with-docs` → `/to-prd` (a PRD Knowledge page plus EARS requirement rows on the Feature, pinned to Scopes) → `/to-robo-prd` (agent section appended to the same page) → `/to-tickets` ("few tickets, default one per scope, with the vertical slices as ordered actions") (`docs/agents/issue-tracker.md@6f1dbbb9`; CLAUDE.md lines 685-690; `content/docs/build/features-prds-tickets.md` lines 45-95).
- Build: "one fresh session per ticket": `/start-ticket` (claims, moves to In progress, checks out the ticket's branch), `/implement` ("Works through the actions in order, test-first, one commit each"), `/ship-ticket` (checks, opens PR, links it, moves ticket to QA) (features-prds-tickets.md lines 86-95). Branches are named after the ticket's two-word short id: 202 of 1237 PR head branches match `word.word-slug` (e.g. `cool.heron-bug-flow-narrow-to-one-label`), first seen 2026-06, 63 in 2026-11. Another 279 are `claude/*` worktree branches (2026-08 to 2026-11).
- Small work: "Quick / small / single-step work … no tracker needed, or an ephemeral `TodoWrite` list. Don't manufacture a ticket for a 5-minute change." (CLAUDE.md line 694).
- Estimation: `/estimate-points` scores tickets against 16 real anchor tickets in `docs/agents/estimation.md` (first calibrated run 2026-10-29 over 410 done tickets): "Change the anchors here, deliberately … Never recalibrate inside one estimation run".
- Autonomous hand-off: a ticket in `READY_TO_PLAN` with label `ai-fixable` or `ai-buildable` (not `security`, not priority 0, not `ai-attempted`) is picked up hourly by `ai-bug-fixer.yml` (`docs/agents/ai-bug-fixer.md` lines 1-60).
- Review and merge: PR-Agent (GLM 5.3 via OpenRouter since `7badbd34` 2026-10-11) reviews every push; Codex connector also reviews (from PR #985); `pr-agent-automerge.yml` squash-merges, pinned to the reviewed sha, when required checks pass and no finding is `[blocker]` or untagged, no security concern, no schema change, and the review was complete. CLAUDE.md lines 477-496: "**Agent sessions do not merge PRs.** … Never add the `pr-agent-ack` label … Only James applies it". Merged-by (GraphQL): positonic merged nearly all PRs until 2026-09; for PRs opened in 2026-10 the bot merged 103 and positonic 119; 2026-11: bot 196, positonic 64; 2026-12 (to the 9th): bot 15, positonic 4.
- Close-out: on merge, `exponential-promote.yml` moves linked tickets QA→DONE with a "Shipped" comment, and `exponential-requirements.yml` ticks the scope's requirement rows. In the last 30 runs (2026-11-29 to 2026-12-09) 15 merges matched no ticket, 10 matched one, 4 matched two, and 40 requirement rows were ticked (job logs, grep for `Matched` and `check c…`).

Unit of work 1, ticket `cool.heron` (tracker ticket 1048) → PR #1299 (https://github.com/exponential-im/exponential/pull/1299):
1. Intent: feature "Bug flow on the Metrics page" in the tracker (not visible; named in the PR body).
2. Branch `cool.heron-bug-flow-narrow-to-one-label`; PR body follows the template, lists tests ("Unit suite after the merge: 799 files, 10120 tests pass. Typecheck, lint and `tokens:check` are clean"), docs ("Updated `content/docs/build/retros-insights-metrics.md` … and added an ADR-0047 amendment"), ends "Ships: cool.heron" and "Generated with Claude Code".
3. The PR records a hand-off fault in the previous unit: "#1298 merged before its last review fix was pushed. That fix … answers PR-Agent's finding on #1298." So the auto-merge gate merged #1298 on a reviewed commit while the agent was still pushing; the fix rode along in the next PR.
4. Review: Codex review (no findings), PR-Agent review with three `[minor]` findings across pushes, marked resolved by later commits.
5. Merge: `exponential-automerge[bot]` comment "PR-Agent: nothing blocking on `ed3086b` (1 unresolved finding(s) (1 tagged minor)) — required checks passed, merged." merged_by = `exponential-automerge[bot]`, 35 minutes after opening.
6. Follow-up: merge hooks run (promote, requirements).

Unit of work 2, the assistant-quality incident `woody.spider` (ticket 957):
1. Symptom: on a meeting page the assistant answered from the first 2,000 characters of a transcript "after its search tool had failed on every call for six months" (`dev-docs/AGENT_QUALITY.md` lines 7-9).
2. Fix split across repos: Mastra repo PR for the missing `workspaceId`; app PR #1184 (https://github.com/exponential-im/exponential/pull/1184) makes the agent target the meeting in view, classifies tool errors, and files a ticket for every broken tool call ("once per tool per turn. The title names tool, procedure and field and carries no ids, so recurrences share one ticket"). Merged by the bot.
3. Checks left behind: contract file (#1187, `41989969`), daily tool canary (#1188, `7251492b`), local real-agent smoke instructions (#1185).
4. Process captured: PR #1190 (https://github.com/exponential-im/exponential/pull/1190) writes `dev-docs/AGENT_QUALITY.md` because the handling "was spread across tickets 957 to 962, two labels and one section of `OBSERVABILITY.md`. A second chat has since gone wrong, and there was no one place that says what to do." It adds one pointer line to CLAUDE.md. "The team-facing version is the Knowledge page …" (a second copy in the product).

## Findings by problem

### P1 Cannot tell what is done
- What they do: the status lives in the product, not in markdown. Tickets carry statuses (`BACKLOG … QA, DONE, DEPLOYED, ARCHIVED`), features carry `IDEA → DEFINED → IN_PROGRESS → SHIPPED`, and requirement rows are ticked by CI on merge (`exponential-requirements.yml` header: "This hook ticks a scope's requirements because that scope's PR merged into main green -- i.e. verified-shipped, not merely written"). ADR-0035 adds a cross-product "Product Roadmap" board derived from feature status with an "Unaligned" lane. ADR-0039: "Checking off requirements gives the registry a live 'how much of the spec is met' signal per feature/scope without a status machine on requirements."
- In-repo status tables exist where the subject is code: `dev-docs/AGENT_PRINCIPLES_AUDIT.md` (per-row `enforced`/`gap`), the monitor table in `AGENT_QUALITY.md` ("A row that says 'Live' must be true", line 68), `UX_IMPROVEMENT_PLAN.md` (Done 7 / Open 5).
- Dogfooded metrics: the last three PRs at HEAD (#1297-#1299) build a "Bug flow" section on the product's Metrics page (open bugs per week, share fixed within 7 days), with a switch to leave out machine-filed tickets (#1296).
- Cost: the CI token for the tracker breaks: issues #574 and #895 "EXPONENTIAL_TOKEN is not authenticating" (https://github.com/exponential-im/exponential/issues/574, https://github.com/exponential-im/exponential/issues/895); 39 of the last 100 auth-canary runs failed; four commits fixed the merge hooks (`64b3c988`, `eec2d6cb`, `54785154`, `bd6b5a76`).
- Where it breaks: the requirements hook assumes "ticket = one scope = one PR. If a scope ever spans multiple PRs, the FIRST of them to merge ticks the whole scope and over-claims" (workflow header). Half the sampled merges matched no ticket, so status for that work exists only in git. None of this is visible to someone without an account on the hosted app.
- Problem visible: yes in the beads era (51 issues left `in_progress` when beads was abandoned, see P3).

### P2 A fix keeps coming back
- What they do: "every incident leaves a check behind. A fix without a check is half done" (`dev-docs/AGENT_QUALITY.md` line 5), with a table choosing "the cheapest layer that would have caught it": contract test, unit test, tool canary, eval case. Class-level fixes are common: after a production wipe, `1ef23e90` (2026-05-04) removed the `DATABASE_URL` fallback and added four guards (hostname blocklist, row-count threshold, marker table); CLAUDE.md now says "DO NOT remove the safety guard … They exist because a previous incident wiped production". The 2026-09 docs audit found docs naming sidebar items that do not exist; `scripts/check-docs.ts` now fails on "'**Label** in the sidebar' with a label that is not a real app sidebar item", run in CI. Design tokens are ratcheted ("counts may only go down", CLAUDE.md).
- Evidence of recurrence: a revert storm on 2025-12-29/30 (`af8a09f0` "Revert 'feat(pwa): Add web app manifest file'", `66e9960e` "Revert 'Revert …'", `9bdce269`, `050c9769` "Remove Serwist/PWA to fix slow Vercel builds", `d2dcdecf` "Remove all parsing code to isolate build issue") before trailers or PR review. Files most touched by `fix` commits: `src/server/api/routers/mastra.ts` (40), `routers/action.ts` (36), `ManyChat.tsx` (27), `globals.css` (24), `api/chat/stream/route.ts` (24) (`git log -i --grep='^fix' --name-only`). The automerge race in #1298/#1299 put a review fix in the wrong PR.
- Cost: each check is a new maintained artefact (contract regeneration step, canary, docs rules). AGENT_QUALITY's own status table lists the golden eval set as "not started" and the tool canary as "off until a non-production target is configured".
- Applies best to: failures that can be turned into a mechanical check; "Model behaviour" incidents need eval cases, which did not exist yet.

### P3 Deferred things vanish
- What they do now: deferred items become tracker tickets; the agent principles say "Unfinished work. Give it an explicit disposition: continue, defer, escalate, cancel or archive. Never let a material commitment disappear silently" (`content/docs/method/agent-principles.md`). ADRs carry "Deferred, not rejected" lines (ADR-0035) and "planned follow-up" (ADR-0040). The product's Inbox flags "PR merged — promote?" when a ticket was left in QA (features-prds-tickets.md line 57). CONTEXT.md line 1008 (postmortems): "an owner/status table in prose is never the tracker, because it drifts from the Tickets."
- Evidence that items did vanish: beads. At the last commit before removal (`930e7415`), `.beads/issues.jsonl` held 589 issues: 441 closed, 97 open, 51 `in_progress` (jq over the file). The retirement commit `96e5e607` (2026-11-15): "Beads had no activity since June 2026. Its 148 unclosed issues were triaged against the code: 53 still-open ones moved to Exponential tickets, the bounty/payment chain is parked in one ticket (micro.grove), the rest were shipped, superseded or duplicates." Verified: 97 + 51 = 148. So for five months after the June switch (#226) 148 items sat in a tracker no session read.
- PR bodies record deferrals in prose: GitHub search counts "follow-up" in 214 PR bodies, "not in this PR" 75, "Deferred" 47, "Out of scope" 44. Whether each became a ticket cannot be checked from the repo.
- Cost: a periodic sweep (the beads triage), and stale status markdown (`UX_IMPROVEMENT_PLAN.md` still lists beads ids with a note that they moved).

### P4 The instructions keep growing
- Evidence: CLAUDE.md grew from 152 lines (`a19cd47e` 2025-07-09) to 425 (2025-08-24), 636 (2026-02-22), 694 (2026-06-14), 732 (2026-11-18); the only real cut was −29 lines when beads and the Task Master import were removed (`9077a450`, 2026-06-17). From 2025-08-09 to 2026-06-17 it also imported `.taskmaster/CLAUDE.md` (417 lines) via `@./.taskmaster/CLAUDE.md`. CONTEXT.md, which CLAUDE.md says to "skim … before non-trivial work" (line 729), grew from 79 lines (2026-05-14) to 1029 lines / 237,882 bytes (2026-12-08) in 171 commits. `.pr_agent.toml` grew 31 → 127 lines, mostly a copy of CLAUDE.md house rules ("Mirrors CLAUDE.md — keep the two in sync when a rule changes").
- What they do: layering by pointer. New subsystems get a dev-doc and one CLAUDE.md line ("See `/dev-docs/AGENT_RUNS.md` before touching `services/agentRuns/`"; "See `/dev-docs/AGENT_QUALITY.md` before working on a chat that went wrong"). AGENTS.md shrank from 40 lines (beads "Landing the Plane" protocol) to an 8-line pointer. Mechanical enforcement replaces some prose (pre-commit, ESLint, `tokens:check`, contracts test).
- Where it breaks: nothing prunes. CLAUDE.md still carries 2025 material: "Rule Improvement Triggers" … "Documentation Updates" boilerplate (added `911e958d` 2025-08-14, lines 611-680), Serena auto-indexing rules (line 579), the develop-branch git flow (line 465), and `build-tester` subagent instructions. CONTEXT.md is about 60k tokens if read whole (Inferred from bytes/4).

### P5 Cannot tell which part a change belongs to
- What they do: CONTEXT.md fixes vocabulary per concept, with `_Avoid_` lines (e.g. Meeting vs Scheduled meeting vs Occurrence). ADR-0040 makes feature Areas exclusive ("a Feature belongs to exactly one Area or none … If features regularly fit two Areas, the Area definitions are wrong"). AGENT_QUALITY.md diagnoses a bad answer into one of four causes, each with "Where the fix goes" (tool in the Mastra repo, procedure here, page context, or prompt). Cross-repo boundary is pinned by `contracts/agent-procedures.json` ("A unit test fails until you do", CLAUDE.md). ADR-0084 assigns radius/border/surface to primitives.
- Evidence the problem existed: #1184 split one symptom into a Mastra fix and an app fix; the woody.spider ticket had three causes at once.
- Applies to: a product with many named concepts; less to a library.

### P6 Decisions do not persist
- What they do: three tiers. ADRs "sparingly" when all three hold: hard to reverse, surprising, real trade-off (CLAUDE.md line 731); "Supersede, don't delete" (line 732); "If your work contradicts an existing ADR, flag it explicitly in the PR description — never silently override" (line 729). Smaller decisions go inline in CONTEXT.md (48 occurrences of "decision YYYY-MM-DD", 128 ADR references). Since ADR-0060 (2026-09-09) workspace decisions are rows (D-0001 …) in the product's Decision Log, beside ADRs projected from git; agent-logged decisions are drafts a person confirms (ADR-0070). 29 distinct D-numbers appear in commit messages (3 mentions in 2026-09, 13 in 10, 29 in 11, 6 in 12).
- Evidence it works: 14 PR bodies say "supersedes ADR", 5 say "Contradicts ADR" (GitHub search). ADR statuses at HEAD (first line under `## Status`): 86 Accepted (several of them amendments, e.g. "Supersedes §5 and §6 of ADR-0078"), 1 Proposed, 1 Deferred; 13 files have no `## Status` heading.
- Evidence it breaks: `158922dd` (#630): "The stale 'PRD body' comment led an agent to file a ticket proposing to collapse the PRD into the feature" — a schema comment reopened a settled decision (ADR-0039). ADR numbering collides under parallel sessions: 11 numbers are used by two or three files (0020, 0023, 0029×3, 0030, 0033, 0036, 0039, 0040, 0055, 0059, 0072); three renumbering commits fixed some (`6f92c282` #174, `e902d12e` #326, `7924bfd7` #1215), the rest remain.
- Cost: CONTEXT.md is the price (see P4); every feature PR edits it.

### P7 The product drifts from the intent
- What they do: see "Intent and status" below. Intent is written at three levels: design/PRODUCT.md and DESIGN.md (users, anti-references, principles, fed to a design skill); features with EARS requirement rows ticked on merge; and the agent "fixed principles" (ADR-0071) with an audit matrix of where each is enforced. CONTEXT.md on Cycle brief aims: "never derived from tickets, because closing every ticket does not mean the aim was met" (line 393).
- Evidence of drift found: the 2026-09 docs audit (`dev-docs/DOCS_AUDIT_2026-09.md`) found user docs that describe "an app that no longer exists" and an assistant with two names ("Paddy" on 14 pages, "Zoe" in the product). The audit was followed the same day by "Docs v2 Phase 0/1" (#735, #736; 35 doc pages deleted or moved in `996e3b35`).
- Where it breaks: requirements are ticked by merge, not by checking behaviour, and only when a PR is linked to a ticket with a scope.

### P8 Documents drift from the code
- What they do: `docs:check` in CI for user docs (links, anchors, sidebar labels, `updated:` frontmatter stamped by the pre-commit hook); quarterly audit ticket opened by cron; "Update inline, don't batch … Stale docs lose trust fast" (CLAUDE.md line 730); PR #1190 asserts "Every path and command the doc cites exists on `main` … as of today."
- Drift I found by checking claims against code at `6f1dbbb9`:
  1. CLAUDE.md line 465 describes "a hybrid git flow optimized for a small team (2 developers)" with a `develop` branch for migrations; `docs/agents/git-flow.md` line 18 says "a `develop` branch exists on the remote but is stale and intentionally ignored". Only 3 PRs targeted `develop` after 2026-08.
  2. `.pr_agent.toml` line 127 tells the reviewer "Prettier already formats this repo"; CLAUDE.md line 69: "This repo is NOT Prettier-formatted … ~1350 of the repo's ~1400 source files differ from it."
  3. CLAUDE.md lines 10-11: "NEVER USE RGB/RGBA COLORS … THE BUILD WILL FAIL if you introduce ANY hardcoded color". The pre-commit hook greps hex only; the ESLint rule matches hex literals; `check-design-tokens.ts` checks rgba only in shadows. `grep -rn -E "rgba?\(" src --include=*.tsx` finds 21 lines, e.g. `src/app/_components/TodayButton.tsx:37 color: 'rgba(147, 197, 253, 0.9)'`.
  4. CLAUDE.md line 182: "Pre-push git hook automatically runs `Vercel build` before pushing". No pre-push hook has ever been tracked (`git log --all -- '*pre-push*'` is empty; `.husky/` holds only `pre-commit`).
  5. CLAUDE.md lines 579-600 tell Claude to manage Serena indexing; the Serena server was removed from `.mcp.json` in `559abd71` (2026-04-08). `.mcp.json` still configures `task-master-ai`, dropped in June.
  6. `.cursorrules` line 8, `.cursor/rules/styling.rules`, the pre-commit message and the ESLint messages cite `docs/styling-architecture.md`; the file has been `dev-docs/styling-architecture.md` since 2026-04-08.
  7. CLAUDE.md lists auth providers "Discord, Google, Notion"; `src/server/auth/config.ts` also has two Credentials providers and email sign-in codes (ADR-0056).
- Drift caught and fixed by the owner/agents: `158922dd` (#630) "CLAUDE.md named /to-expo as the breakdown skill and never mentioned /to-tickets, contradicting docs/agents/issue-tracker.md".
- Where it breaks: the mechanical checks cover user docs (`content/docs`) only; nothing checks CLAUDE.md, dev-docs or the duplicated PR-Agent rules. 19 dev-docs files have not been touched since the 2026-04-08 bulk move.

### P9 Work is badly sized or handed out
- What they do: one ticket per scope, one branch, one PR; slices as ordered actions within a ticket; "If a ticket wants more than about ten actions, it is probably two tickets" (features-prds-tickets.md, Tips); `/to-expo` restricted because "It creates one ticket per small slice, which floods a backlog"; estimation anchors with a note that the 13-point anchor "should have been split"; one fresh agent session per ticket; branch named after the ticket; the claim is the assignee ("The assignee is the claim", issue-tracker.md, Wayfinding).
- Evidence of collisions from parallel sessions: `91858851` "fix: main typecheck after V1 and V5 crossed (#1267)"; duplicate ADR numbers (P6); the #1298/#1299 merge race; PR-Agent's default 32k diff budget left "#1046/#1047 (85–92 files, 57 and 73 files unreviewed)" partly reviewed (`.pr_agent.toml` comment; `ac5c48de` raised it to 128k).
- Autonomous hand-off is barely used: `ai-bug-fixer.yml` has 3412 runs (hourly) and one PR with an `ai/ticket-` branch (#435, 2026-07-27).

### P10 Cannot trust the output
- What is gated: required CI (tsc, lint, tokens, unit, docs:check, integration, build, smoke); pre-commit (tests, hex colours, schema-without-migration); PR-Agent review with severity tags; the auto-merge gate (blocks on `[blocker]` or untagged findings, security concerns, any change under `prisma/`, incomplete reviews, drafts, forks, bot authors, `no-automerge`); a second reviewer (Codex, from #985); an "Adversarial review" run posted as a PR comment on 15 PRs (#185 to #1290, GitHub search). Agent identities are separated from the human's: CLI calls must use an agent `HOME=` so tickets and comments are not "misattributed to a human who didn't do it" (CLAUDE.md lines 192-205).
- What the human keeps: schema migrations ("migrations go through `develop` and are merged by a human, never auto-merged into main", automerge header); the `pr-agent-ack` override ("only counts when one of ACK_BY applied it … a Claude Code hook blocks sessions from adding it"); `no-automerge` PRs (24 labelled); PRs the gate cannot pass ("left for James with a comment saying what blocks it").
- Hardening of the gate itself: `26268da8` "make a green PR-Agent check mean a review actually happened" (#532); `0adc90aa` "gate only honours pr-agent-ack from a person; fail closed on unreadable review" (#857); a week of dry run before going live (`a4ca2d72` → `c9be1eaa`); `a2d46544` "automerge gate says when PR-Agent reviewed only part of a PR".
- Cost: reviewer vendor churn (see Tried and abandoned); per-push paid review ("Every push is reviewed again and paid for, so batch fixes into one push", CLAUDE.md line 485; about $0.18 per full review of a big PR at 128k, `.pr_agent.toml`); the reviewer was down from about PR #789 to #849 because "the bot's `ANTHROPIC_KEY` secret is out of credit" (comment on PR #800; `a723e2ec` "park the PR Agent reviewer until its Anthropic key is funded").
- Where it breaks: the gate reads a model's own severity tag; agents run `gh` as the owner's account, so attribution on GitHub cannot distinguish them (automerge header says so).

### P11 Overwhelm over time
- What they do: shift merges to a bot (75% of PRs opened in Nov 2026 were merged by `exponential-automerge[bot]`); scheduled rituals instead of memory (quarterly docs audit cron; daily agent-health digest and canary posts to an "ops room", AGENT_QUALITY.md status table); weekly estimation; dogfooded inbox ("Waiting on me") and metrics. The owner's stated method is "you steer, AI drives" (Author says: `content/blog/the-self-steering-method.md`, 2026-02-24); the repository backs this with the gate and tracker hooks, not with any record of what the owner reads.
- Evidence of load: 1237 PRs, 225 to 268 PRs a month in Oct-Nov 2026; of 192 comments by the owner's account on PRs since 2026-06, 58 carry an agent footer and the sampled remainder read as agent replies to reviewer findings ("PR-Agent findings on 8b23f04: … fixed in b64b8ae"), so Inferred: very few PR comments are typed by the human.
- Where it breaks: tools were adopted and left in place (Task Master, Ralph, Serena, Kombai) rather than removed, and the repo's docs keep describing them; the attention cost moves to CI alarms (token canary failures, hook breakages).

### P12 Document sprawl
- Evidence: 401 tracked markdown files; markdown files added per month peak in 2025-08 (96, Task Master commands), 2026-01 (84, imported skills), 2026-09 (65, docs v2). Locations: `docs/adr` 101, `.claude/commands` 62, `content/docs` 60, `.claude/skills` 54, `dev-docs` 45, `.taskmaster/docs` 8, `docs/agents` 7, `docs/research` 5, plus root strays untouched since 2025 (`api-key-update-summary.md`, `SLACK_SECURITY_IMPLEMENTATION.md`, `test-fireflies-notification.md`, `webhook-testing.md`, `performance-security-test-plan.md`, `infrastructure-map.md`, `cursor-tasks.md`). Process docs are also duplicated into the product (AGENT_QUALITY.md has a Knowledge-page twin, #1190).
- What they do: "Exponential is the single source of truth for work items" (CLAUDE.md line 685); one glossary and one ADR directory ("Single-context", `docs/agents/domain.md`); user docs restructured with a style guide, page template and CI check. Plans and PRDs moved out of git into the product after 2026-06 (the last in-repo plan is `.claude/plans/2026-04-27-actions-extraction.md`, "ready for `/plan-to-beads`").
- Where it breaks: nothing deletes old management files; the 2026-04-08 move from `docs/` to `dev-docs/` left stale references (P8).

### Other: agent actions attributed to the human
- CLAUDE.md lines 192-205 require an agent-specific `HOME=` for every tracker CLI call: "Without the prefix an agent authenticates as **James's personal account**, so every ticket, comment and status transition it writes is misattributed". A global hook blocks unprefixed calls. In the product, external agents are first-class principals (ADR-0049, ADR-0067) and the audit matrix tracks `human` / `agent` / `agent_for_human`. On GitHub the separation is not possible ("Agent sessions run `gh` as that same person", automerge header).

## Intent and status: the hypothesis

Found, in three forms, the first one fully automated.

1. Feature registry with EARS requirements (ADR-0039, 2026-07-09, `ed45706d`). Wishes are written as Features (one paragraph, a status, a vision), argued in an optional PRD page, and turned into requirement rows: "one free-text EARS-flavoured `statement` … checkable met/unmet, ordered … **Rows are canonical**; the PRD is the argument that produced them and ages into history." User stories were dropped because "the triples are filled to satisfy the template, not to record information … agents verify statements, not empathy." Tickets are one per scope; on merge, `exponential-requirements.yml` ticks the scope's unchecked requirements; the Product Roadmap (ADR-0035) shows features by status in swimlanes by Objective, with an "Unaligned" lane as "a governance signal ('we are building things that serve no OKR')". It is live: 850 runs, last 100 successful, 40 requirement rows ticked across the last 30 merges. Weakness stated in the workflow itself: a tick means "the PR merged green", not "the behaviour was verified", and a scope split over several PRs over-claims. Half of the sampled merges were linked to no ticket, so the checklist covers planned feature work, not fixes.
2. Principles audit matrix (`dev-docs/AGENT_PRINCIPLES_AUDIT.md`, 2026-10-11). Four "fixed principles" for agents (ADR-0071, written for users in `content/docs/method/agent-principles.md`) are investigated against the code operation by operation: enforcement point, test, status, "Next" ticket. The copy may call a principle "enforced" only when every row is. Each Phase 3 ticket "updates the rows it closes, in the same PR". Measured over its history (rows minus the legend row): at `94dcb693` (2026-10-11) 8 enforced, 20 gap, 1 tool-surface only, 5 guidance; at `5b9677d2` (same day) 13/16/1/4; at `152b0791` (2026-11-14) 22/5/1/4; at HEAD 23 enforced, 5 gap, 1 tool-surface only, 4 guidance, plus 2 rows marked `partial` (also present at `152b0791`). This is the hypothesis in its clearest form: wish → investigation → checklist that shows where things stand → closed row by row.
3. Docs against product. The 2026-09 audit read the user docs against the app in three passes and listed defects; the fixes became `docs:check` rules and a quarterly checklist ticket.

Also relevant: design/PRODUCT.md writes the owner's wishes for the product's feel (anti-references, principles) and is wired into a design skill through `.claude/settings.json`, but nothing records whether screens meet it. CONTEXT.md keeps Cycle-brief aims as human-judged, "never derived from tickets".

## Instruction files in detail

| File | Size over time (lines) | Notes |
|---|---|---|
| `CLAUDE.md` | 152 (2025-07-09) → 207 (2025-08-09, adds `@./.taskmaster/CLAUDE.md` import of 417 lines) → 354 (2025-08-14, styling) → 425 (2025-08-24, ESLint) → 506 (2026-01-04, workspaces) → 594 (2026-02-13, beads mandate) → 636 (2026-02-22, tests) → 684 (2026-05-14, ADR/CONTEXT rules) → 694 (2026-06-14) → 665 (2026-06-17, beads and Task Master removed) → 697 (2026-08-07) → 719 (2026-10-11, PR-Agent section) → 735 (2026-11-11) → 732 (2026-11-18) | 55 commits; never restructured |
| `AGENTS.md` | 40 (2026-02-11, beads "Landing the Plane": "NEVER say 'ready to push when you are' - YOU must push") → 8 (2026-11-15) | now a pointer |
| `CONTEXT.md` | 79 (2026-05-14) → 248 (06-08) → 454 (06-21) → 582 (07-17) → 736 (09-13) → 830 (10-23) → 944 (11-14) → 1029 (12-08) | 171 commits; glossary with inline decisions |
| `.cursorrules` | 113 (2025-02-26) → 124 (2025-08-14) | frozen |
| `.taskmaster/CLAUDE.md` | 417 (2025-08-09) | imported into CLAUDE.md for ten months |
| `.pr_agent.toml` | 31 (2026-06-29) → 81 (2026-08-04, house rules) → 110 (2026-10-11) → 127 (2026-11-18) | reviewer rules duplicate CLAUDE.md |
| `docs/agents/*` | 136 (2026-05-13) → 496 at HEAD | per-skill configuration |

Structure of CLAUDE.md at HEAD: (1) shouted hard rules (no colours, shape tokens); (2) commands, DB safety ("ALWAYS ASK THE USER TO RUN MIGRATIONS MANUALLY", "ABSOLUTELY NEVER USE `db:push` … It has already caused database issues in this project before"), test-DB safety tied to the prod-wipe incident; (3) tracker usage with the agent `HOME=` rule; (4) architecture overview, directory tree, patterns (workspaces, access control); (5) git flow and "Who merges"; (6) styling details; (7) Markdown content rule (ADR-0017); (8) logs; (9) worktrees, Serena, reusable prompts; (10) generic "Rule Improvement Triggers"/"Rule Deprecation" boilerplate; (11) Task Tracking (Exponential single source, beads retired); (12) Agent skills, issue tracker, commenting, triage labels, domain docs, ADR/CONTEXT upkeep.

Layering: CLAUDE.md → `docs/agents/*.md` (skill configuration) → `dev-docs/*.md` ("Read X before touching Y") → CONTEXT.md and `docs/adr/` → skills outside the repo (`positonic/skills`) → global hooks outside the repo. Rules that matter most are also machine-enforced (pre-commit, ESLint, tokens ratchet, migration check, contracts test, automerge gate), and rules for the reviewer are duplicated into `.pr_agent.toml`.

Moved out: the beads protocol (−50 lines, 2026-06-17 and 2026-11-15), the Task Master import. Kept despite being obsolete: Serena, the develop flow, build-tester, the rule-improvement boilerplate, the `.cursorrules` family.

## What the human reads and what is trusted

- Trusted without a human read: any PR that passes CI and whose PR-Agent findings are all `[minor]` or resolved, on the reviewed commit, with no schema change (`pr-agent-automerge.yml`). By Nov 2026 that was 196 of the ~260 merged PRs opened that month.
- Read by the human (stated in files): PRs the gate holds (blockers, security, schema, incomplete review, `no-automerge`); migrations ("ALWAYS ASK THE USER TO RUN MIGRATIONS MANUALLY", CLAUDE.md); overrides (`pr-agent-ack` is human-only); agent-drafted decisions, which stay drafts until a person confirms (ADR-0070, enforced in the server per the audit matrix); proposed time entries (ADR-0088). AGENT_QUALITY step 5: "Run a real chat before calling it done … If you could not, say so in the PR in plain words."
- Read in summary form: tracker statuses, requirement ticks, the Product Roadmap, the Metrics page, ops-room digests, the quarterly audit ticket.
- Not visible in the repo: whether the owner reads PR bodies, which are long (median merged PR body 2696 characters) and written by agents.

## How practices changed over time

- 2025-02-15: project starts (T3 app), no agent files.
- 2025-02-23/24: `cursor-tasks.md` (checkbox task list, all ticked), `.cursorrules` and `.cursor/rules`.
- 2025-03-22: `.instructions/workflow-launch-sprint.md`, a step-by-step feature spec.
- 2025-07-09: CLAUDE.md appears (152 lines); first Claude trailers in 2025-07.
- 2025-08-09 to 08-13: Task Master: two PRD-derived task tags (calendar/onboarding, WhatsApp), 35 tasks all done in four days; `auto-implement-all-tasks.sh` loops `claude -p` over `/project:tm/next`; `.claude/agents` build-tester and log-analyzer; husky pre-commit colour check (`911e958d`); PR template and develop/fast-track git commands (`b2e07d54` 2025-08-18); Serena MCP (`aa18aa48` 2025-08-19); ESLint integration (`269f9edf` 2025-08-24). CodeRabbit reviews PRs from #48 (2025-09).
- 2025-09 to 2025-12: low activity (21, 10, 0, 66 commits). 2025-12-29/30 PWA revert storm.
- 2026-01: 341 commits; `.claude/prompts` and imported `.claude/skills` (react best practices).
- 2026-02-11: "feat: hook code up to exponential" (`b145d4c3`): the product becomes the tracker; AGENTS.md (beads); 2026-02-13 beads mandate in CLAUDE.md ("Create a beads issue BEFORE writing code"); Kombai design reviews; 2026-02-23 `.ralphrc`.
- 2026-04-08: `docs/` → `dev-docs/` bulk move (30 renames); Serena removed from `.mcp.json`.
- 2026-05-04: prod-wipe hardening of the test DB.
- 2026-05-13/14/15: Matt Pocock-style skills configured (`docs/agents/`), CONTEXT.md, first ADRs.
- 2026-06: PR-per-change flow (188 PRs that month), squash merges; 2026-06-17 #226 "consolidate task tracking to Exponential (wind down beads, drop Task Master)"; 2026-06-21 AI bug fixer; 2026-06-29 PR-Agent replaces CodeRabbit.
- 2026-07-09: Features V2 (areas, EARS requirements); 2026-07-19 design/PRODUCT.md; 2026-07-23 merge hooks (promote + requirements) and trunk-based `git-flow.md`.
- 2026-08-03/04: agent visual testing (seeded fixture, Playwright); PR-Agent taught house rules and moved to Claude Opus 5.
- 2026-09-09: Decision model (ADR-0060); 2026-09-28/29 docs audit, Docs v2, `docs:check` in CI, quarterly audit cron.
- 2026-10-02 to 10-11: PR-Agent parked (unfunded key), reactivated, auto-merge gate dry run then live, moved to GLM 5.3; Greptile reviews in Oct only; principles audit matrix; `/to-tickets` routing fixed in CLAUDE.md. Trailered share rises to about 80% (182 of 229 commits in October).
- 2026-10-29: estimation anchors.
- 2026-11: Codex connector reviews; diff budget 128k; beads deleted (`96e5e607`); contracts and tool canary; AGENT_QUALITY.md.
- 2026-12-09 (HEAD): feature work on Metrics "Bug flow", merged by the bot.

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Stated or inferred reason | Citations |
|---|---|---|---|---|---|
| Checkbox task file in the repo | `01c6771d` 2025-02-23 | one commit, never updated | GitHub issues, then Task Master | Inferred: single-feature scratch list | `cursor-tasks.md` |
| Cursor rules | `4aa0569a` 2025-02-24 | last edit `911e958d` 2025-08-14 | CLAUDE.md | Inferred: switch from Cursor to Claude Code (CLAUDE.md "Code Style (from .cursorrules)") | `.cursorrules`, `.cursor/rules/` |
| Task Master (PRD → tasks, `tm` commands, auto-implement loop) | `78be3e20` 2025-08-09 | unused after 2025-08 per `9077a450` (2026-06-17): "Also drops the dead Task Master import (unused since Aug 2025)" | beads, then the product's tracker | stated: unused | `.taskmaster/`, `auto-implement-all-tasks.sh`, `.mcp.json` (still configured) |
| Serena MCP code index | `aa18aa48` 2025-08-19 | removed from `.mcp.json` `559abd71` 2026-04-08 | nothing named | stated: "unused" | CLAUDE.md still instructs it |
| develop branch / fast-track flow | `b2e07d54` 2025-08-18 | `git-flow.md` 2026-07-23: develop "stale and intentionally ignored" | trunk-based on main; schema PRs held from auto-merge | Inferred: PR volume and squash merges | CLAUDE.md lines 465-475 still describe it |
| GitHub issues as tracker | issues #4 to #109 (2025 to early 2026) | after 2026-02 | Exponential app | Inferred: dogfooding | 61 issues total |
| beads (`bd`) in-repo tracker | `a7295bb0` 2026-02-13 (mandatory "BEFORE writing code") | wound down `9077a450` 2026-06-17; deleted `96e5e607` 2026-11-15 | Exponential tickets; `TodoWrite` for small work | stated: single tracker; "no activity since June 2026"; 148 unclosed | see P3 |
| Ralph loop | `64971405` 2026-02-23 | no further commits | nothing named | Inferred: trial only; rules file lives outside the repo; logs empty | `.ralphrc`, `.ralph-logs/.skipped` |
| CodeRabbit review | by PR #48 (2025-09) | last on PR #311 (2026-06) | PR-Agent | not stated | GraphQL comment authors |
| PR-Agent on Anthropic models | `6a0f0578` 2026-08-04 (Opus 5) | `a723e2ec` 2026-10-02 parked; `7badbd34` 2026-10-11 GLM 5.3 via OpenRouter | GLM 5.3 | stated: key out of credit; cost | `.pr_agent.toml` |
| PR-Agent code suggestions as a merge blocker | gate dry run 2026-10-09 | review-only by 2026-10-11 | review findings with severity tags | stated: "never scored above 7 here, and generating them was half of every push's model calls" | `pr-agent-automerge.yml` header |
| Greptile review | PR #792 | PR #914 (2026-10) | Codex connector (from #985) | not stated | GraphQL comment authors |
| User stories on features | before 2026-07 | ADR-0039 2026-07-09 | EARS requirement rows | stated: filler, untestable | ADR-0039 |
| `/to-expo` for feature work | 2026-05 | `158922dd` 2026-10-10 | `/to-tickets` (one ticket per scope) | stated: floods the backlog with thin tickets | CLAUDE.md lines 685-690 |
| "Agents must push" | AGENTS.md 2026-02-11 | 2026-10 auto-merge gate | agents stop at "in review"; bot or owner merges | stated in CLAUDE.md "Who merges" | `44cfe22e`, CLAUDE.md lines 477-496 |
| Autonomous ticket worker | `b0c77d02` 2026-06-21 | not dropped, but one PR (#435) in 3412 runs | interactive sessions per ticket | Inferred: tickets are not labelled for it | workflow run count |

## Claims versus evidence

- Author says "Exponential is the single source of truth for work items" (CLAUDE.md line 685). Backed for active work (beads deleted; merge hooks; branch names from tickets). Not fully: Task Master files and `.mcp.json` entry remain, `UX_IMPROVEMENT_PLAN.md` is a status list in markdown, GitHub issues still receive CI alarms.
- Author says "Task Master … unused since Aug 2025" (`9077a450`). Backed: all 35 tasks done by 2025-08-12; later `.taskmaster` commits only add PRD files.
- Author says beads had "148 unclosed issues" (`96e5e607`). Verified exactly (97 open + 51 in_progress at `930e7415`).
- CLAUDE.md "THE BUILD WILL FAIL if you introduce ANY hardcoded color" and "NEVER USE RGB/RGBA". Partly false: hex is enforced; 21 `rgb(`/`rgba(` lines exist in `.tsx` files.
- CLAUDE.md "Pre-push git hook automatically runs `Vercel build`". Not backed: no pre-push hook has been tracked.
- CLAUDE.md "small team (2 developers)". Commit history shows one dominant author (96.7%).
- `.pr_agent.toml` "Prettier already formats this repo". Contradicted by CLAUDE.md line 69.
- Requirements "ticked when met" (user docs) — backed by CI logs, with "met" meaning "PR merged green".
- "Every incident leaves a check behind" (AGENT_QUALITY.md). Backed by several instances (test-DB guard, docs sidebar rule, contracts, canary); the doc's own status table says the eval set is not started.
- Author says (blog, 2026-02-24) the method is "you steer, AI drives". The repository backs the "AI drives" half with the auto-merge gate and tracker hooks; the "steer" half lives in the hosted tracker and is not visible here.
- Scout notes: commit count 2924 (now 2926); 806 trailered (I count 807); "82 of the latest 100" consistent with 223/267 in Nov; Ralph "loop with logs" — the logs directory holds one empty file, so there is no evidence the loop ran.

## Costs, limits, and what does not transfer

- Suits: a solo owner building a product that is itself a tracker, with a hosted backend available to CI, and money for per-push model review. The hypothesis is implemented inside the product (features, EARS rows, merge hooks, derived roadmap), which few projects can do; the transferable part is the shape: canonical requirement rows separate from the PRD argument, ticked by a merge event, and an audit matrix per principle with `enforced`/`gap` rows closed in the same PR as the fix.
- Costs seen: tracker-token breakage (two GitHub issues, 39/100 canary failures, four hook-fix commits); reviewer churn across four vendors in five months and a reviewer outage when a key ran out; merge races under auto-merge; a 237 KB glossary agents are told to read; stale instructions that nothing removes; process documentation kept in two places (repo and Knowledge pages).
- Limits: the source of truth for status and decisions is outside git, so it cannot be audited from the repository, forked with it, or read by a reviewer without an account. "Met" means "merged", not "verified". Agents act on GitHub as the owner's account. Most practices date from the last six months; the long tail before 2026-06 is a sequence of tools tried for days or weeks.
- Would not apply: teams without a tracker API; projects where a PR does not map to one scope; open-source projects with outside contributors (the gate refuses forks and bot authors by design).

## Notable excerpts

- CLAUDE.md lines 729-732 (`6f1dbbb9`): "**Update inline, don't batch.** When a term is resolved or sharpened in conversation, update `CONTEXT.md` in the same change. When an architectural decision is made, write the ADR in the same PR. Stale docs lose trust fast." / "**Write ADRs sparingly.** A new ADR is warranted only when **all three** are true: (1) the decision is hard to reverse, (2) it would surprise a future reader without context, (3) there was a real trade-off with rejected alternatives."
- `.github/workflows/exponential-requirements.yml` lines 1-11: "This hook ticks a scope's requirements because that scope's PR merged into main green -- i.e. verified-shipped, not merely written … ASSUMPTION: ticket = one scope = one PR. If a scope ever spans multiple PRs, the FIRST of them to merge ticks the whole scope and over-claims."
- ADR-0039: "In practice the triples are filled to satisfy the template, not to record information … we are deliberately siding with the spec-driven camp because agents verify statements, not empathy." / "**Rows are canonical**; the PRD is the argument that produced them and ages into history."
- `dev-docs/AGENT_PRINCIPLES_AUDIT.md` lines 4-7: "Copy … may call a principle *enforced* only when every row for it is `enforced` … Each Phase 3 ticket updates the rows it closes, in the same PR."
- `dev-docs/AGENT_QUALITY.md` line 5: "The rule that everything here serves: **every incident leaves a check behind.** A fix without a check is half done." Line 68: "A row that says 'Live' must be true."
- `pr-agent-automerge.yml` header: "an untagged finding blocks, so a model that ignores the instruction fails safe." / "Agent sessions run `gh` as that same person, so this check can't tell them apart — the `pr-agent-ack-guard` Claude Code hook stops sessions adding the label on their side."
- `96e5e607` commit message: "Beads had no activity since June 2026. Its 148 unclosed issues were triaged against the code: 53 still-open ones moved to Exponential tickets …"
- `158922dd` commit message: "The stale 'PRD body' comment led an agent to file a ticket proposing to collapse the PRD into the feature."
- CONTEXT.md line 1008: "an owner/status table in prose is never the tracker, because it drifts from the Tickets."
- `docs/agents/estimation.md`: "Change the anchors here, deliberately, when a score feels wrong. Never recalibrate inside one estimation run, or this week's points stop being comparable with last week's."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Product dogfooded as the tracker (tickets, features, decisions) via CLI | P1, P3, P12 | 2026-02-11 | in use | `b145d4c3`; CLAUDE.md line 685 |
| EARS requirement rows on features, ticked by a merge hook | P1, P7 | 2026-07-09 / 2026-07-23 | in use | ADR-0039; `exponential-requirements.yml` |
| Ticket status promoted on merge | P1, P3 | 2026-07-23 | in use | `exponential-promote.yml` |
| Derived Product Roadmap with "Unaligned" lane | P1, P7 | 2026-06-30 | in use | ADR-0035 |
| Principles audit matrix (enforced/gap rows closed in the same PR) | P7, P1, P10 | 2026-10-11 | in use | `dev-docs/AGENT_PRINCIPLES_AUDIT.md` |
| PRD → robo-PRD → one ticket per scope, slices as ordered actions | P9, P12 | 2026-05 / 2026-10-10 | in use | `docs/agents/issue-tracker.md`; `158922dd` |
| One fresh session per ticket; branch named after ticket short id | P9, P11 | 2026-06 | in use | features-prds-tickets.md; PR head branches |
| Estimation anchors from real tickets | P9 | 2026-10-29 | in use | `docs/agents/estimation.md` |
| Glossary (CONTEXT.md) updated inline with every change | P5, P6 | 2026-05-14 | in use, growing | CLAUDE.md line 730 |
| ADRs with a three-part bar; supersede, don't delete; flag contradictions in PR | P6 | 2026-05-14 | in use; numbering collides | CLAUDE.md lines 729-732 |
| Decision Log rows (D-NNNN); agent decisions are drafts a person confirms | P6, P10 | 2026-09-09 | in use | ADR-0060, ADR-0070 |
| "Every incident leaves a check behind"; cheapest-layer table | P2 | 2026-11-18 | in use | `dev-docs/AGENT_QUALITY.md` |
| Class-level guard after the prod wipe | P2, P10 | 2026-05-04 | in use | `1ef23e90`; `src/test/test-db.ts` |
| Agent-tool contract file and test | P2, P5, P8 | 2026-11-17 | in use | `contracts/README.md` |
| Pre-commit and ESLint style gates; token ratchet | P2, P10 | 2025-08-14 / 2026-10-23 | in use (hex only) | `.husky/pre-commit`; `scripts/check-design-tokens.ts` |
| PR-Agent review with `[blocker]`/`[minor]` tags | P10 | 2026-06-29 / 2026-10-09 | in use | `.pr_agent.toml` |
| Auto-merge gate pinned to reviewed sha; schema PRs human-only; human-only ack label | P10, P11 | 2026-10-09 | in use | `pr-agent-automerge.yml`; CLAUDE.md lines 477-496 |
| Agents do not merge PRs | P10 | 2026-10 | in use | CLAUDE.md line 480 |
| Agent identity separate from the human's (`HOME=` prefix, external agent principals) | Other, P10 | 2026-08-07 | in use | CLAUDE.md lines 192-205; `26268da8` (first appearance of the prefix), `4fee395c` 2026-11-09 |
| `docs:check` in CI; quarterly docs audit ticket by cron | P8 | 2026-09-28 / 2026-09-29 | in use (user docs only) | `scripts/check-docs.ts`; `docs-quarterly-audit.yml` |
| Design intent file fed to a design skill | P7 | 2026-07-19 | in use, lightly | `design/PRODUCT.md`; `.claude/settings.json` |
| Autonomous hourly ticket worker | P9, P11 | 2026-06-21 | running, nearly unused (1 PR) | `ai-bug-fixer.yml` |
| Cursor rules and checkbox task file | P4, P1 | 2025-02 | abandoned | `.cursorrules`, `cursor-tasks.md` |
| Task Master PRD→tasks + auto-implement loop | P9, P1 | 2025-08-09 | abandoned (files remain) | `.taskmaster/`; `9077a450` |
| beads in-repo tracker with session-close protocol | P3, P1, P9 | 2026-02-13 | abandoned 2026-06, deleted 2026-11-15 | `a7295bb0`; `96e5e607` |
| Ralph loop config | P9 | 2026-02-23 | no evidence of use | `.ralphrc` |
| develop/fast-track git flow | P10 | 2025-08-18 | abandoned for trunk (still in CLAUDE.md) | `docs/agents/git-flow.md` |
| Serena MCP indexing | P5 | 2025-08-19 | abandoned (still in CLAUDE.md) | `559abd71` |
| Review bots CodeRabbit → PR-Agent → Greptile → Codex | P10 | 2025-09 to 2026-10 | PR-Agent and Codex in use | GraphQL comment authors |

## Open questions and thin evidence

- The tracker is outside git. How many features have requirement rows, how many are ticked, and whether the owner reads the roadmap or the metrics cannot be checked here; the only direct evidence is 30 CI logs (40 ticks).
- The Ralph loop: config only; no logs, no commit mentions it except its own creation. The scout's "Ralph loop with logs" is not supported. The February 2026 burst (403 commits, many tiny `feat:` commits on 2026-02-23 and 02-26) might be loop output, but nothing ties it to Ralph.
- Model authorship in 2025 and mid-2026 is not measurable from trailers. Positonic-account PR comments are mostly agent-written by style; I could not count human-typed comments reliably.
- The skills (`/to-prd`, `/to-tickets`, `/start-ticket`, `/ship-ticket`, `/estimate-points`, `/wayfinder`, adversarial review) and the global hooks live outside this repository (`positonic/skills` marketplace `syntrofi`), so their content and growth were not read.
- Whether deferrals written as "follow-up" in 214 PR bodies became tickets is unknown.
- The ai-bug-fixer's 3412 runs: I did not read their logs; Inferred that almost all found no eligible ticket.
- Duplicate ADR numbers: I counted files, not whether any reference points at the wrong one of a pair.
- Leads: `positonic/skills` (the PRD/ticket/estimation skills and how they changed); `exponential-im/mastra` (the agent half, tool contracts, canary docs); mattpocock/skills (origin of `/grill-with-docs`, CONTEXT.md and the triage-role mapping); the "CLEAR" repositories the auto-merge gate was modelled on (Greptile auto-merge); qodo-ai/pr-agent as a review gate.
