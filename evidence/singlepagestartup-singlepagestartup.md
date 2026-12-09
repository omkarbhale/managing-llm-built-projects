# singlepagestartup/singlepagestartup

An Nx/TypeScript startup framework (Bun+Hono API, Next.js host, MCP server, 15 business modules, a "Studio" for business documents), run by one person who since February 2026 has built it mostly through Claude Code and Codex sessions governed by a status-gated research-plan-implement workflow, a large provider-neutral `.agents/` instruction tree, and a committed `thoughts/` directory.

## Studied

- URL: https://github.com/singlepagestartup/singlepagestartup
- HEAD studied: `3b66bab1a5` (2026-11-30 22:27 +0300, "Merge pull request #444: customer orders, consultations and service delivery").
- Clone: existing blobless clone (`--filter=blob:none`, no checkout) at `/tmp/claude-1000/s/562493055157/scratchpad/repos/singlepagestartup-singlepagestartup`; all files read with `git show HEAD:<path>`. Repo size reported by the API: 452,499 KB.
- Date of study: 2026-12-09.
- Sources: git history (4,809 commits); every agent instruction file at HEAD and the history of `AGENTS.md`/`CLAUDE.md`; `.agents/**` workflows and contracts; a sample of `thoughts/**` (process logs, handoffs, plans, research, retros, PR descriptions); GitHub issues and PRs via `gh-axi` (read only). Issues: bulk listing of all 154 issues and all 314 PRs (states, labels, authors via the REST issues endpoint, 5 pages); read in full or in substantial part: issues #442, #162, #226, #216, #386, #178; PR #444 (body, 129 review comments, 81 reviews), reviewer/comment counts on PRs #222, #250, #252, #374, #382, #413, #415, #417, #422, #444; check runs on #444. Sampling: the most recent large features (#418/#422, #442/#444), the deferred-cleanup issues, and the oldest workflow-era items.
- Gap: GitHub Projects v2 status (the workflow's actual status store) is only reachable through GraphQL, which I did not use; Project status values are therefore not observed directly, only through the helper scripts, issue comments and `thoughts/` files.
- Helper output (outside the clone): `/tmp/claude-1000/s/562493055157/scratchpad/tools-singlepagestartup-singlepagestartup/` (`fm.sh` frontmatter tabulator, `processes.txt`, `proc_vs_gh.txt`, `issues2.txt`, `issue_labels.txt`).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Long-lived | First commit 2023-02-14 (`44d2f6f07d` "initial"), last 2026-11-30; commits in every month from 2023-02 to 2026-11 (46 months). Busiest months 2024-05 (461) and 2024-06 (389); 2026-11 (343) is the busiest since. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Large | 32,023 tracked files at HEAD. TypeScript: 13,415 `.ts` files (17.2 MB) + 7,767 `.tsx` (14.5 MB); 1,084 `.md` (10.5 MB); 7,365 `.json`. 15 modules under `libs/modules`, 9 apps. Line counts not measured (blobless clone; blob sizes used instead). | `git ls-tree -r -l HEAD` summed by extension |
| Commit count | 4,809 | `git rev-list --count HEAD` |
| One person or tiny team | `rogwild` 4,510 commits (2 emails, 93.8%); `flakecode` 208 (4.3%) shares the email `flakedevcode@gmail.com` with `rogwild` (Inferred: same person; `flakecode` is the GitHub account that opens every issue and PR and clicks every merge: 120 of its 129 commits since 2026-01 are merges). Others: FiaLDI 36, RockyAtoyan 17, Llitvinchuk 16, StepanTeshka 8, degoev 5 (all before 2026); dependabot[bot] 9 commits and 80 PRs. Since 2026-01-01 only rogwild 1,207, flakecode 129, dependabot 8. | `git shortlog -sne HEAD`; `--since=2026-01-01` |
| Model-written | Trailers undercount by policy: `.agents/workflows/engineering/utilities/commit.md` L71 "**NEVER add co-author information or Claude attribution**". Measured signals: 42 `Co-Authored-By: Claude*` trailers (Opus 5: 21, Opus 5.5: 13, Opus 4.6: 4, Claude Code: 3, Sonnet 4.6: 1), almost all 2026-02-27..28 and 2026-09-19..25; 101 merges from agent branches in HEAD's history (63 `claude/…`, 38 `codex/…`, 2026-05..11); 785 commits carry `Downstream-Impact:` trailers, which the contract requires of "Every agent-created commit" (Sep 208/214, Oct 272/273, Nov 222/228 non-merge commits, by committer month); median commit subject 15 chars before 2026-02 vs 60 since 2026-09; 710 files under `thoughts/` (629 commits touch it). The repository's own files say agents do the work (process logs: "Три агента Sol 6.2 High исследовали маршруты…" = "Three Sol 6.2 High agents researched routes…", `thoughts/shared/processes/singlepagestartup/ISSUE-442.md`; plan #418 assigns every package to "GPT-6.2 Sol с уровнем рассуждения xhigh"). | `git log --format=%B \| grep -iE '^co-authored-by:'`; `git log --merges --format=%s \| grep -E 'claude/\|codex/'`; `grep -c '^Downstream-Impact:'` per month |
| Model-written share of history | 1,261 of 4,809 commits (26%) fall after the agent infrastructure arrived (`9475009193`, 2026-02-27); Inferred: the 2023–2025 bulk was hand-written (short subjects like "fixed build", "new dump"). | `git rev-list --count --since=2026-02-27 HEAD` |

Verdict: large, long-lived, one person: yes. Mostly model-written: yes for the last ten months (2026-02 to 2026-11, with near-total agent authorship from 2026-09), not for the 2023–2025 history. It qualifies as a course-change case: a long human-built codebase that switched to agent-driven development.

## What the project is

- `README.md` @HEAD: "SinglePageStartup (SPS) is a modular framework designed to dramatically accelerate the development of web projects … every business entity is implemented as a separate model with its own REST API and frontend display components." It is a template that downstream "child" projects fork and later pull updates from (hence the `Downstream-*` commit trailers and `adapt-upstream` workflow).
- Layout (`AGENTS.md` @HEAD, "Repository Overview"): `apps/api` (Bun + Hono), `apps/host` (Next.js App Router, Next 16.4.6 per `package.json`), `apps/mcp` (MCP server for content operations), `apps/studio` (Storybook-based business-document and design workspace), `apps/telegram`, `apps/llm`, `apps/db`, `apps/redis`; `libs/modules/<module>/{models,relations}/<entity>` with backend (repository/service/controller), SDK and frontend layers; 177 of 183 model/relation directories carry their own `README.md` (`git ls-tree` count).
- Layer order is itself a written contract: `.agents/contracts/engineering/module-dependencies.md` fixes a 15-module order (`agent` → `host` → … → `broadcast`) and "A lower module must not import a higher module".
- Two products are described in the repository's own business documents: "Code Framework" (the repo) and "AI Chat" (a paid service built on it) (`apps/studio/workspace/strategy/singlepage.md` @HEAD).
- Work language: commits in English (Cyrillic appears in 2 of 723 non-merge commit messages Sep–Nov 2026); issues, PRs, process logs, plans and some contracts in Russian since about 2026-10.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Provider-neutral entry | `AGENTS.md` | Universal agent entry: overview, key rules, workflow map, review checklist | 154 lines / 13,297 B | `89d5159a66` 2025-09-24 | `2ed633e2e0` 2026-11-30 | Agents under owner's identity | Yes (35 commits) |
| Claude entry | `CLAUDE.md` | Same as AGENTS.md plus BDD test format and `/core/*` command list | 173 lines / 13,574 B | `8b5089fde0` 2025-11-17 (deleted same day, re-added `9d08e705fd` 2026-01-09) | 2026-11-30 | Agents | Yes (33 commits) |
| Supplemental guide | `AI_GUIDE.md` | Architecture, MCP usage, revalidation doc order | 9,014 B | 2026-01-09 | 2026-11-11 | Agents | Yes |
| Canonical agent system | `.agents/` (91 files, 590 KB at 2026-11-15) | `workflows/` (engineering core 00-30, utilities, pre-development), `contracts/` (12 shared + 7 engineering), `roles/` (15), `templates/` (17), `pipeline/pre-development.yaml`, `tools/catalog.yaml`, `references/` | 91 files | `bf5ac69b2c` 2026-08-04 | 2026-11-19 | Agents | Yes (47 commits) |
| Claude adapters | `.claude/commands/**` (29 files, ~470 B each), `.claude/agents/*.md` (15), `.claude/references/` (3 stubs) | One-paragraph adapters "Canonical source: <path>" | 63 files | `9475009193` 2026-02-27 | 2026-10-23 | Agents | Yes |
| GitHub automation | `.claude/helpers/*.sh` (13 scripts) | Read/update Project status, create issues, comment, submit PR for review | 13 files | 2026-02-28 | 2026-10-23 | Agents | Yes |
| Codex adapters | `.codex/skills/*/SKILL.md` (24), `.codex/agents/*.toml` (15) | Same adapters for Codex | 41 files | `0c61dbc867` 2026-03-23 | 2026-11 | Agents | Yes |
| Cursor rules | `.cursor/rules/*.mdc` (5) | Older backend/frontend/structure rules | 15.8 KB | `16c63f5542` 2025-04-27 | 2026-11-02 | Owner | Barely (8 commits) |
| Removed-command record | `.claude/REMOVED_COMMANDS.md` | Table of 12 deleted commands and replacements | 2,005 B | `d61472797f` 2026-03-04 | same | Agent | Frozen |
| Process logs | `thoughts/shared/processes/singlepagestartup/ISSUE-N.md` (87) + evidence folders (130 files) | "durable operational memory": phase status, incident log | 217 files | 2026-04-18 | 2026-11-29 | Agents | Written, frontmatter not closed (see P1) |
| Handoffs / progress | `thoughts/shared/handoffs/singlepagestartup/` (79) | Per-issue progress file with phases, incident log, PR link; session handoffs | 79 files | 2026-03-02 | 2026-11-29 | Agents | Written; cleanup rule followed once |
| Tickets | `thoughts/shared/tickets/singlepagestartup/ISSUE-N.md` (75) | Local copy of the issue body | 75 | 2026-02-28 | 2026-11-26 | Agents | Yes |
| Research | `thoughts/shared/research/singlepagestartup/` (153) | file:line research per issue; audits; reviews; rule ledger | 153 | 2026-02-28 | 2026-11-28 | Agents | Yes |
| Plans | `thoughts/shared/plans/**` (106) | Phase plans with checkboxes | 106 | 2026-02-28 | 2026-11-29 | Agents | Yes |
| PR descriptions | `thoughts/shared/prs/<n>_description.md` (73) | PR body source, synced with `gh pr edit --body-file` | 73 | 2026-05-02 | 2026-11-29 | Agents | Yes (312 commits) |
| Retrospectives | `thoughts/shared/retrospectives/**` (6) | Post-commit workflow retro | 6 | 2026-04-19 | 2026-11-30 | Agents | Rarely used |
| Business intent docs | `apps/studio/workspace/{brief,strategy,brand,design}/singlepage.md`, `products/singlepage/**` | Brief, Strategy, Brand, Design, per-product docs for the framework itself | Brief 29.5 KB, Brand 6.8 KB | 2026-08 | 2026-11 | Agents with owner review | Yes |
| Stage cursor | `apps/studio/workspace/utils/pre-development/singlepage.yaml` | Per-section progress (`prepared`/`in_progress`) | 17 lines | 2026-08 | 2026-11-01 | Agents (CLI) | Yes |
| Intent reconciliation ledger | `apps/studio/workspace/utils/pre-development/github/singlepage.yaml` | Path rules mapping code to intent artefacts; per-commit `material` / `no-material-effect` verdicts | 127 entries | `160ba86315` 2026-09-11 | 2026-11-01 | Agents | Stopped at commit of 2026-10-22 |
| Agent checks | `tools/agents/{duplicate-sentences,statement-form,code-placement,module-dependencies}.*`, `editorial-pass.test.mjs` | Lint the instruction corpus and code placement / module order | 10 files | 2026-09-18 | 2026-11-19 | Agents | Yes, local only |
| Upstream migration tool | `tools/upstream/migrations.mjs` | Validates `Downstream-*` trailers; `adapt-upstream` cursor | 1 file + test | 2026-09-11 | same | Agent | Yes |
| Issue template | `.github/ISSUE_TEMPLATE/issue.yml` | Type, size, area dropdowns; "xs/small are picked up by automated workflows" | 2,193 B | 2026-02-27 | 2026-11-03 | Agent | Yes |
| Labels | 21 labels: `size:xs/small/medium/large`, 11 `area:*`, dependency labels | Sizing and routing | — | 2026-02-27 | — | `/setup_github_project` | Size labels on 123 of 153 issues parsed |
| CI | `.github/workflows/*.yml` (11) | Deploy, Docker, release; no lint/test job | — | 2023 | 2026-09-26 (`34b6d14fb1`) | Mixed | Deploy only |
| Review bots | CodeQL default setup, Socket Security | Checks on PRs (6 runs on PR #444 head, all security) | — | — | — | GitHub apps | Yes |
| Releases | GitHub releases 0.0.x (latest 0.0.337) trigger `release.yml` | Versioned deploys | — | — | 2026-11 | Owner | Yes |

No ADR directory, changelog, roadmap or TODO file exists (`git ls-tree` search for adr/decision/roadmap/todo/backlog/changelog found none).

## How work flows

Pipeline (`.agents/workflows/engineering/core/*.md`, `.claude/commands/README.md` @HEAD): `create → research → plan → implement → done`, each phase a separate command with a hard status gate read from a GitHub Project: "Each command has an explicit **status gate** — you can only proceed when the issue is in the correct GitHub Project status." `core/next` reads the Project status and dispatches ("The developer should not need to look at GitHub Project to know what to run next", `core/next.md`). Human gates: "Research in Review" and "Plan in Review" must be moved by a person; after merge the person moves the issue to "Done". `core/30-implement.md`: "**HARD GATE — no exceptions.** Do NOT proceed if the status check fails, even if the user explicitly invoked this command."

Artefacts per issue: ticket → research (with file:line refs) → plan (phases, automated vs manual verification, "What We're NOT Doing") → handoff/progress file with incident log → persistent process log → PR description file → PR → issue comment via `submit_pr_for_code_review.sh` (moves status to "Code Review"). Context handoff at "~70% of the context window" (`30-implement.md` step 7g). Recurring incidents (`Occurrences >= 2`) are promoted to a "Known Pitfalls" section in research (step 8c).

Sizing: issue template requires `size:*`; `oneshot_plan.md` skips the plan gate and is "only appropriate for `size:xs` / `size:small` issues". Large features are split by the lead into parallel agent packages (see unit 2).

Review and merge: no CI tests; verification is run locally by the agent and recorded as checked boxes in the PR description (e.g. `thoughts/shared/prs/417_description.md`: "1 798 модульных тестов RBAC … 264 интеграционных теста"). The owner reviews PRs line by line in GitHub (PR #444: 81 reviews and 129 review comments, all by `flakecode`; PR #374: 43 reviews, 75 comments), the agent answers under the same account and fixes, and the owner merges with the GitHub button (120 merge commits by `flakecode` since 2026-01).

### Unit 1: issue #442 "Заказы покупателя и Social Chat в профиле" (customer orders and chat in profile)

1. Intent: issue created 2026-11-26 from the ticket template (body begins with ticket frontmatter `status: Triage`), https://github.com/singlepagestartup/singlepagestartup/issues/442; ticket `thoughts/shared/tickets/singlepagestartup/ISSUE-442.md`.
2. Research: issue comment "Исследование завершено…" with path `thoughts/shared/research/singlepagestartup/ISSUE-442.md`; the plan summary posted as a comment with `status: approved`.
3. Approval: the process log records the owner delegated the gates: "Пользователь поручил опубликовать задачу, самостоятельно согласовать исследование и план, проверить реализацию в двух браузерах" ("The user instructed [the agent] to publish the task, approve the research and plan itself, and verify the implementation in two browsers") and "План принят самостоятельно согласно поручению" ("Plan accepted by [the agent] itself as instructed") (`thoughts/shared/processes/singlepagestartup/ISSUE-442.md` @HEAD).
4. Implementation: commits `b2a3b5ef50` 2026-11-26 … `2ed633e2e0` 2026-11-30 (25 commits touching ISSUE-442 artefacts); scope widened mid-issue by an owner comment ("Продолжаем #442 услугами ИИ-агентов…", continuing with AI-agent services) and a second plan commit `3b30887024` "Plan Framework agent services and reusable customer knowledge in #442".
5. Review: PR #444 https://github.com/singlepagestartup/singlepagestartup/pull/444, 30 KB body; owner review comments such as "Зачем ты поменял функцию сидинга? У нас от нее зависит много проектов, надо убрать эти изменения" ("Why did you change the seeding function? Many projects depend on it, remove these changes") and "складывается впечатление о том, что ты захардкодил какие-то функции базирующиеся на тестовых кейсах" ("it looks like you hard-coded functions based on the test cases we used to describe the task").
6. Follow-up: post-commit retro `thoughts/shared/retrospectives/singlepagestartup/ISSUE-442/2026-11-30_22-19-24.md` classifies 48 review discussions into four instruction gaps; "Quick Wins": rules added to the frontend-components and backend contracts (`2ed633e2e0` "Clarify frontend and backend contracts from the order and catalog review", which also touched AGENTS.md/CLAUDE.md).
7. Closure state: PR merged and issue closed 2026-11-30 19:27Z, but the process log still says `status: in_review`, `current_phase: implement`, `last_updated: 2026-11-28`, and `ISSUE-442-progress.md` is still in `handoffs/` although the post-merge rule says delete it.

### Unit 2: issue #418 (CRM funnels, assistants and order fulfilment), PR #422

The plan `thoughts/shared/plans/singlepagestartup/ISSUE-418.md` @HEAD has a "Организация работы" (work organisation) section: "Архитектуру, финансовые основания и приёмку дизайна ведёт руководитель. Исполнитель каждого пакета — GPT-6.2 Sol с уровнем рассуждения `xhigh`. При выдаче работы руководитель указывает разрешённые каталоги, входные контракты, зависимые пакеты и конкретный пример приёмки." ("The lead owns architecture, financial grounds and design acceptance. Each package's executor is GPT-6.2 Sol at xhigh reasoning. When handing out work the lead names the allowed directories, input contracts, dependent packages and a concrete acceptance example.") A 7-stage table assigns parallel agents to disjoint directories, names one integrator for shared registrations/migrations, and ends with "Независимый агент проверки повторяет сквозные сценарии" (an independent verification agent repeats end-to-end scenarios). It records out-of-scope items inline ("Обучение собственных моделей … не входят"). Merged via PR #422 on 2026-11-26 from branch `codex/issue-418-crm-workflows` (merge commit message). A companion `ISSUE-418-store-service-followup.md` plan holds the follow-up.

## Findings by problem

### P1 Cannot tell what is done

- What they do: GitHub Project status is the single status store, read by `core/next` and enforced as hard gates by every phase command; per-issue process logs carry `status`/`current_phase`; plan checkboxes; `npm run singlepagestartup:pipeline:check` prints which pre-development stage is complete for the business documents ("prints which stage is complete, which gaps remain and why", `GETTING_STARTED.md` L121); the stage cursor YAML shows section progress (`singlepage.yaml`: brief, strategy, brand, design `prepared`; materials `in_progress`).
- Evidence the file-based status goes stale: of 87 process logs, only 6 say complete in `status` (5 `complete`, 1 `done`); 34 say `status: active` with `current_phase: complete`; 15 say `active/implement` though their issue is closed; 8 `active/create` belong to log-watch issues closed 2026-05-03 (#171–#184); 5 `active/research` closed. Overall 72 logs point at closed issues. (`fm.sh` over `thoughts/shared/processes`, joined to the issues API; `/tmp/claude-1000/s/562493055157/scratchpad/tools-singlepagestartup-singlepagestartup/proc_vs_gh.txt`.) Examples: ISSUE-309 `active/implement`, last_updated 2026-09-26, issue closed 2026-11-11; ISSUE-442 `in_review` after merge.
- Plans: 106 plans, 950 checked and 514 open boxes (`git grep -c '- \[x\]'` / `'- \[ \]'`). Recent plans (e.g. `ISSUE-442.md`: 5 checked, 0 open) are closer to closed than older ones.
- Tracker lags too: issue #162 "Migrate host app to Next.js 16.2.4" is open although `b13a273275` (2026-11-02) "upgrade to stable Next 16.4.3" landed and `package.json` has `"next": "16.4.6"`; issue #226 is open although its research comment found both deferred files already deleted in `160ba86315` (2026-09-11).
- Cost: every phase command writes status in up to four places (Project, issue comment, process log, progress file); none is reconciled. Where it breaks: the only fresh status is the GitHub Project, which a reader without Project access (or a later reader of the repo) cannot see; the files in the repo go stale at the last agent step, because closing happens by a human click that triggers no agent.

### P2 A fix keeps coming back

- What they do: incident logs with `Occurrences` counters in progress and process files; "When the **same root cause** appears again … increment `Occurrences`" and promote recurring ones to research "Known Pitfalls" (`core/30-implement.md` steps 5, 8c); knowledge-first lookup order puts the process log first: "Never re-debug a problem that is already recorded here" (`.agents/contracts/engineering/knowledge-first.md`).
- Evidence of use: 607 `### Incident` entries across 124 process/handoff files; 52 with Occurrences ≥ 2 (519 at 1, 36 at 2, 12 at 3, 2 at 4, 2 at 5); 11 research files have "Known Pitfalls" (`git grep` counts; process and handoff copies overlap by design, so entries are double-counted).
- Problem visible: about 25 "restore" commits since 2026-09 (`git log --format=%s | grep -iE ' restore'`), e.g. `b124c57c41` 2026-09-19 "restore the 422 category the mapper lost": "removed from the pattern table in 9d60d206df without touching the README that documents it or the spec that asserts it … Nobody saw them fail because the project declared an Nx target named test rather than jest:test, so the suite belonged to no lane"; four days later `a1551a076e` "classify unprocessable payloads as 422 rather than 500" in the same mapper; issue #240 "Fix scoped test lanes …" is still open. `51ae2658be` "Restore two tested Admin count grants lost in the catalog dump". A revert of a whole feature: `74a29844f2` 2026-06-10 reverts the Next 16 merge for #162.
- Where it breaks: no CI runs tests (`.github/workflows` has deploy/Docker/release only; PR checks are CodeQL and Socket), so a regression is caught only if an agent happens to run the right lane locally.

### P3 Deferred things vanish

- What they do: deferred removals become their own GitHub issues with a start condition, e.g. #216 "Remove temporary natural-key repair after SPS rollout", #386 "Удалить временные проверки и обходы миграции после обновления всех SPS-проектов" ("Работа начинается после явного подтверждения владельца, что все поддерживаемые проекты обновлены" = work starts after the owner confirms all maintained projects are updated), #226 "Remove legacy pre-development files after downstream project migration" (all open). Plans carry "What We're NOT Doing" (57 of 106 plans) or inline exclusions; follow-up plans sit beside the main plan (`ISSUE-376-platform-followup.md`, `ISSUE-418-store-service-followup.md`). The duplicate-sentence check keeps its 10 known duplicates in a `KNOWN` list "so anything new fails while the debt stays countable" (rule ledger research, L876; `tools/agents/duplicate-sentences.ts` L38–49).
- Problem visible: #226's deferred files were deleted on 2026-09-11 and the issue is still open three months later; the `KNOWN` list has not shrunk since it was written (only 3 commits ever touch the tool, last 2026-09-19); "What We're NOT Doing" items are not collected anywhere across plans (Inferred from absence of any index file). 51 of 154 issues open at study time (state from the REST issues endpoint).

### P4 The instructions keep growing

- What they do: (a) one canonical home per rule in `.agents/`, provider files are adapters ("An adapter that also states a rule creates a second home for it, and the two copies drift the moment either is edited", `.agents/README.md`); (b) a sentence-level rule ledger of the whole pre-development corpus: "Files: 43. Sections: 239. Normative sentences: 2268. Exact duplicates: 104 sentences in 23 groups", each sentence given a disposition and a target (`thoughts/shared/research/singlepagestartup/2026-09-18-pre-development-rule-ledger.md` + 580 KB `.tsv`); (c) "goldens" (pipeline-check output snapshots) that every rewrite phase must reproduce (`2026-09-18-pre-development-goldens*.txt`); (d) an executable duplicate-sentence lint and an adapter-points-to-canonical test (`tools/agents/duplicate-sentences.ts`, `editorial-pass.test.mjs`), wired into `studio:validate` (`project.json` L33–49).
- Evidence of growth and compaction (byte sizes of the corpus at the last commit before each date, `git ls-tree -r -l`):

| Date | `.agents` files/bytes | `.claude` | `.codex` | AGENTS.md | CLAUDE.md |
|---|---|---|---|---|---|
| 2026-02-26 | — | — | — | 5,628 | 887 |
| 2026-03-10 | — | 38 / 186,940 | — | 2,704 | 3,738 |
| 2026-06-30 | — | 54 / 258,423 | 29 / 53,759 | 12,762 | 5,617 |
| 2026-08-31 | 70 / 375,929 | 62 / 87,815 | 37 / 37,517 | 17,560 | 10,106 |
| 2026-09-17 | 77 / 506,553 | 63 / 88,421 | 38 / 38,471 | 23,989 | 17,073 |
| 2026-09-19 | 78 / 421,317 | 62 / 87,649 | 39 / 67,541 | 8,501 | 8,701 |
| 2026-10-15 | 82 / 498,305 | 63 / 88,137 | 40 / 46,655 | 11,242 | 11,519 |
| 2026-11-15 | 91 / 590,383 | 63 / 91,315 | 41 / 47,905 | 13,275 | 13,552 |

- Reading: the August move of process text from `.claude` (258 KB) into `.agents` shrank provider files to adapters but the canonical tree grew; the 2026-09-18 compaction cut AGENTS.md from 327 to 127 lines (`7094d9195a` "Phase 3 of the pre-development instruction compaction … both now hold one identical paragraph") and `.agents` by 85 KB; within two months AGENTS.md regrew to 154 lines (+56% bytes) and `.agents` to 590 KB, larger than before compaction. The handoff that started it counted "about 25,000 words of duplicated process instructions per invocation" (`thoughts/shared/handoffs/singlepagestartup/general/2026-09-18_09-12-28_agents-pipeline-compaction.md` L19).
- Regrowth driver: review retros feed rules into contracts and entry files (`2ed633e2e0`; `87e24afeed` "Fix AI Chat review findings and enforce module boundaries"; `353c15ea98` code placement after "Three files were placed wrongly in one session"). The frontend contract alone is 25.6 KB.
- Cost and breakage: compaction lost a rule. The BDD test-format section existed (twice) in AGENTS.md before `7094d9195a` and is absent after it (`git show 7094d9195a:AGENTS.md | grep -c BDD` = 0; CLAUDE.md keeps it, 4 matches). So Codex agents no longer receive the rule; 422 of ~890 test files carry the BDD header. The duplicate checker counts AGENTS.md and CLAUDE.md as one "home", so it cannot detect a rule present in only one of them.

### P5 Cannot tell which part a change belongs to

- What they do: a written module order plus an executable check (`.agents/contracts/engineering/module-dependencies.md`; `npm run check:module-dependencies` inside `npm run lint`, `package.json`); `code-placement.md` with an executable part (`tools/agents/code-placement.mjs`): "Put a new file where its kind already lives, not beside whatever calls it … Do not add a layer, a top-level directory, or a shared package to make a change fit" (AGENTS.md key rules); per-entity READMEs (177/183) and a documentation order; a "Placement Preflight" in `30-implement.md`; GitHub `area:*` labels; review checklist "Confirm every new file sits with its own kind".
- Evidence of the problem: `353c15ea98` (2026-09-21) "Three files were placed wrongly in one session before the pattern was named"; PR #444 owner comment "не надо описывать логику на уровне подключения модулей, это должно быть либо в middlewares либо в самих модулях" ("don't put logic at the module-wiring level; it belongs in middlewares or the modules"); the #442 retro: "Решение сервиса о выборе записи попадало в репозиторий" (a service's decision leaked into the repository layer). `thoughts/shared/research/singlepagestartup/2026-10-14-module-order-import-audit.md` audits upward imports.
- Where it breaks: the checks are local (`npm run lint`); no CI job runs them.

### P6 Decisions do not persist

- What they do: no ADRs. Decisions live in (a) contracts under `.agents/contracts/**` ("changes to the order or exceptions require operator confirmation", AGENTS.md "Code Review Rules"); (b) why-first commit messages with `Downstream-Reason`/`Downstream-Action` trailers so downstream projects inherit the rationale (`.agents/contracts/engineering/downstream-migrations.md`: "Preserve intent that cannot be recovered from the diff alone"); (c) issue comments marked as invariants, e.g. #162: "Architecture invariant for all future work on this issue (confirmed 2026-07-28): `apps/host/app/[[...url]]/page.tsx` must remain the single catch-all composition entry point" (https://github.com/singlepagestartup/singlepagestartup/issues/162); (d) "Decisions taken" sections in the rule ledger; (e) the intent-reconciliation ledger (see hypothesis).
- Evidence of reopening: PR #444 review "давай у нас не будет какого-то мультиплаера, а будет явно описанная функция калькуляции в самом товаре" (owner overrides a pricing design the agent chose); the #442 retro found "Для тарифа существовали два источника" (two sources for the tariff). Inferred: decisions get re-litigated at PR review because the plan gate was self-approved by the agent in #442.
- Cost: 785 commits with multi-line trailers; trailer validator "checks completeness of the format, not the truth of the rationale" (downstream-migrations.md).

### P7 The product drifts from the intent

- What they do: a full business-intent layer for the framework itself (Brief, Strategy, Brand, Design, per-product docs) under `apps/studio/workspace/**`, a stage machine with executable checks and `manual_review` criteria per stage (`.agents/pipeline/pre-development.yaml`), and a path-rule ledger tying code areas to intent artefacts (see next section). Plans have an "Intent clarification checkpoint (before drafting)" (`core/20-plan.md` L66) and the implement phase stops on owner comments that change scope ("Significant changes … stop and inform the user", `30-implement.md` step 4).
- Evidence: Strategy names "Ближайший приоритет сайта — понятные поиску страницы продуктов и статей" (the nearest site priority is search-friendly product and article pages, `strategy/singlepage.md`); issue #380 "SEO: корректная сборка метаданных и индексация страниц Host" was opened 2026-10-28 and closed 2026-11-01 with plan `ISSUE-380.md`. 40 of 127 reconciled commits were judged `material` to Strategy/Brand/Products.
- Where it breaks: the reconciliation ledger stopped (last entry `aa780be0f9`, 2026-10-22; 330 later commits touch mapped paths), and on 2026-11-01 the check became optional. Mid-issue scope growth (#442 grew from "orders in profile" to "AI expert services", PR #444 30 KB) happened through owner comments, not through the intent documents.

### P8 Documents drift from the code

- What they do: duplicate-sentence lint, adapter test, statement-form check, BDD-format rule for tests; agents told "Every path it names was verified to exist" (`353c15ea98`); the commit workflow makes each agent commit list downstream actions; `knowledge-first.md` says "verify every load-bearing claim".
- Drift found at HEAD (checked myself):
  - `core/30-implement.md` L210, L261 and `implement_plan.md` L54 send the agent to `AGENTS.md`, "Validation timing and machine resources"; that section was deleted from AGENTS.md in `e538fea541` (2026-11-01) and exists nowhere at HEAD (`git grep "Validation timing"` matches only the three references).
  - `GETTING_STARTED.md` (one commit, 2026-09-18) describes "five stages" and "every review document carries a confirmation stamp recorded against the exact text you approved"; at HEAD the pipeline has six stages (`05-products` added) and `document-confirmation.md` says "Поля согласования, отпечатки проверок и зависимые статусы в документы не добавляются" (approval fields, check fingerprints and dependent statuses are not added to documents).
  - `.claude/README.md` (644 lines, last changed 2026-09-18) lists 6 subagents; `.claude/agents/` holds 15.
  - CLAUDE.md says shared sections "must stay in sync"; the BDD section is only in CLAUDE.md and the "Single source of truth" table only in AGENTS.md (`diff` of the two files).
  - Claims that held: `apps/api/app.ts` exists; `@sps/providers-db:consistency-check` target exists (`libs/providers/db/project.json` L48); `studio:validate` runs the duplicate and editorial checks.
- `.agents/README.md`: "Both run in the repository checks" — true only for the local `studio:validate` target; no CI workflow runs them. `e538fea541` itself reports "The full Studio suite passes 344 tests and reports 17 failures … these remain unresolved", so the suite that hosts the drift checks was red when committed.

### P9 Work is badly sized or handed out

- What they do: size labels on issues (123 of 153 issues parsed have `size:*`); `oneshot_plan` only for xs/small; one issue = one branch = one PR (`codex/issue-416-module-services`, `claude/issue-230-paykeeper-validation`); context-limit handoffs at ~70%; incident logs shared "when multiple agents are working in parallel on the same issue" (`30-implement.md` step 3); parallel research sub-agents (`codebase-locator/analyzer/pattern-finder`, `thoughts-locator/analyzer`); for large features a lead/executor/integrator/verifier organisation with disjoint directories (plan #418).
- Evidence of trouble: the compaction handoff: "the main checkout is shared with a live Codex session that edits `.agents` and `apps/studio/workspace` files. Never work in the main checkout" (L45); two pairs of identical commits on two lines of history, each pair with the same author time and the same patch, committed under a minute apart and merged separately (`d170721056`/`72414f7c20` "restore New thread button", 15:38; `c9fde47190`/`16f3e93dcc` "restore thread creation preview", 12 minutes later; `git patch-id`); `a362210d5e` "Restore unrelated issue 310 documents to main"; issue #267 "Namespace PR description artifacts by repository" (open) after `5355f494eb` "record issue 267 on the thoughts namespace collision"; a 30-commit security wave 2026-09-19..25 over ~30 small issues (#269–#322) merged branch by branch with repeated "Merge main into claude/issue-…" commits.
- Where it breaks: issues are sized at creation, but #442 and #418 grew to multi-week, multi-plan efforts inside one issue.

### P10 Cannot trust the output

- Gates that exist: (1) human status moves at research and plan review (by design); (2) owner line-by-line PR review on GitHub (PR #444: 129 review comments; #374: 75; #415: 21) with the agent answering and fixing in the same PR; (3) owner merges; (4) CodeQL and Socket on PRs ("CodeQL default setup fails a PR on any new high alert", compaction handoff L49); (5) local checks recorded as checked boxes in PR descriptions; (6) for big features an "independent verification agent" and an "independent review-pr PASS" (`ISSUE-376-platform-followup.md`: "Итоговый независимый review-pr: code_review_readiness PASS").
- What is not gated: no CI test, lint or type check on PRs (`.github/workflows`); agent self-reports are trusted ("Pipeline checks pass 21 tests…", `e538fea541`). The agent's own branch review notes the same: "В `.github/workflows` нет workflow, запускающего этот навык или общий review workflow на каждый commit" (no workflow runs the review on each commit, `2026-10-14-branch-code-review.md`).
- Shift over time: the research and plan gates were delegated back to the agent in #442 ("approve the research and plan itself"); `oneshot_plan` exists to skip the plan gate. Inferred: the owner's attention moved from plan review to PR review. The retro step turns what the owner had to say in review into contract rules (#442 retro, 48 discussions → 4 rule gaps).

### P11 Overwhelm over time

- What they do: `core/next` hides the board ("The developer should not need to look at GitHub Project"); handoffs at 70% context; knowledge-first lookup; `post_commit_retro` to improve "the agent operating system"; a dated rule ledger and goldens to make a big rewrite checkable; the owner chooses one audit point at a time ("The user chose to work through the findings one at a time and started with point 1", compaction handoff L19).
- Evidence of load: commit volume tripled (51 commits 2026-02 → 343 in 2026-11, author-date count); 629 commits touch `thoughts/`; markdown files added per month 297 in 2026-09, 183 in 2026-10, 131 in 2026-11 (`git log --diff-filter=A -- '*.md'`); only 6 retrospectives in 8 months; reconciliation ledger and process-log closure fell behind in Oct–Nov (P1, P7). The owner reads Russian; the handoff notes "The user reviews in Russian; documents and commits stay in English", and by November issues, PRs and process logs are in Russian.

### P12 Document sprawl

- What they do: fixed `thoughts/shared/<kind>/<repo>/ISSUE-N.md` naming (`0871204d99` 2026-03-10 "Rename all thoughts files from YYYY-MM-DD-ISSUE-{NUMBER}-description.md to ISSUE-{NUMBER}.md"); a post-merge deletion rule for progress files ("The progress file is deleted because its operational tracking content is already captured in git history", `30-implement.md`); one canonical `.agents` tree with thin adapters; business docs under one workspace with indexes.
- Evidence of sprawl: 710 files under `thoughts/` (217 process, 153 research, 106 plans, 79 handoffs, 75 tickets, 73 PR descriptions, 6 retros), 1,084 markdown files in the repo. Handoff cleanup was done once (`6395fe386a` 2026-07-28 "clean up handoff file for #218 (merged)"); 58 of 61 issue-numbered handoff files at HEAD belong to closed issues. Each issue produces up to six documents (ticket, research, plan, progress, process, PR description) plus issue comments that restate them. Several pre-namespace plans remain at `thoughts/shared/plans/*.md` outside the repo namespace.

### Other: downstream propagation of changes to forks

- The repo is a template for child projects. Every agent commit must carry `Downstream-Impact/Reason/Applies-To/Action/Verify` trailers, validated by `node tools/upstream/migrations.mjs message`; children run an explicit `adapt-upstream` workflow that reads these from local history (`.agents/workflows/engineering/adapt-upstream.md`, `193531f0c3`). Measured: 785 commits with the trailer; e.g. `7094d9195a` tells children how to resolve conflicts in AGENTS.md/CLAUDE.md. Business documents follow a `singlepage → startup → default` layer resolution (`.agents/contracts/inheritance.md`). Cost: long commit bodies; Inferred: only one live downstream project ("`flakecode/m2commerce` … is the only live downstream project with a Studio workspace", compaction handoff, update section).

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis

Found, partly, and then weakened.

1. Written wishes: the framework's own Brief, Strategy, Brand, Design and per-product documents (`apps/studio/workspace/{brief,strategy,brand,design}/singlepage.md`, `products/singlepage/**`), produced through the `/singlepagestartup` pre-development workflow by role agents (account-manager, strategist, brand-designer…) from 2026-08.
2. Checks against the wishes: `.agents/pipeline/pre-development.yaml` defines six stages with owners, `active_artifacts`, executable `checks` (e.g. `brief.sections`, `sales.schema`, `catalog.structure`) and `manual_review` criteria ("Semantic candidates without measurements remain hypotheses"); `npm run singlepagestartup:pipeline:check` "prints which stage is complete, which gaps remain and why". Stage progress lives in `utils/pre-development/singlepage.yaml` (brief/strategy/brand/design `prepared`, materials `in_progress`). These check document shape and completeness, not whether the code fulfils the Strategy.
3. Code-to-intent reconciliation (closest to the hypothesis): `utils/pre-development/github/singlepage.yaml` maps code paths to intent artefacts (`framework-capabilities`: `apps/api/**`, `apps/host/**`, `apps/mcp/**`, `libs/modules/**` → `singlepage.products`, `.strategy`, `.brand`). Each relevant published commit had to be inspected and recorded: "A matching path suggests something to inspect; it does not establish a changed business fact. Record `no-material-effect` with a concrete reason … For a `material` change, name the affected fact or decision" (`.agents/contracts/github-reconciliation.md`). 127 commits were recorded (40 `material`, 87 `no-material-effect`), e.g. `e98f76e674`: "The published product-model migration retires standalone Business … Strategy remains a changed proposal for separate review."
4. Approval stamps: from 2026-09-11/14 each intent document carried `confirmation: {confirmed, by, at, source, content_sha256}`, so "change the text and the stamp becomes invalid" (`document-confirmation.md` @`434791de34`; `GETTING_STARTED.md`).
5. What happened: the stamps cascaded into noise ("Strategy, Brand and Design are stale and cascade to 43 of 53 documents", compaction handoff L52; "a stale/confirmation mechanism whose signal became noise", L19). On 2026-11-01 (`e538fea541`) the stamps were removed ("approval fields, check fingerprints and dependent statuses are not added to documents"), review became "on request", and reconciliation went from a fail-closed preflight ("Before every `singlepagestartup` invocation, inspect the configured GitHub repository … A GitHub or fetch failure is fail-closed", removed lines) to "an optional diagnostic … not a prerequisite". The ledger's last entry is a 2026-10-22 commit; 330 later commits touch the mapped paths unreconciled.
6. On the engineering side, the "checklist that shows where things stand" is the GitHub Project status plus plan checkboxes; the repo copies (process logs) are stale (P1).

Verdict: the repository wrote wishes down, tied code paths to them, and kept a per-commit fit ledger for about six weeks; it worked as a record (every verdict has a reason) but the per-commit cost and the whole-file stale cascade made it unsustainable for one person, and it was demoted to optional after two and a half months.

## Instruction files in detail

Size over time (lines / bytes):

| Commit | Date | AGENTS.md | CLAUDE.md | Note |
|---|---|---|---|---|
| `89d5159a66` | 2025-09-24 | 62 / 4,180 | — | "added agents.md" |
| `8b5089fde0` / `6e6db3e6e1` | 2025-11-17 | — | 133 / 9,536 then deleted | "remove CLAUDE.md file defining the role of AI digital agency strategic consultant" |
| `9d08e705fd` | 2026-01-09 | 80 / 5,371 | 25 / 887 | "documentation" |
| `5ac64cb879` | 2026-03-02 | 64 / 2,704 | 64 / 2,719 | |
| `d61472797f` | 2026-03-04 | — | 85 / 3,738 | core commands listed |
| `d496585ced` | 2026-06-14 | 155 / 12,762 | 94 / 5,617 | "AGENTS.md canonical" |
| `bf5ac69b2c` | 2026-08-04 | 167 / 13,146 | 105 / 6,178 | `.agents/` created |
| `818f097d22` | 2026-09-18 | 327 / 24,994 | 267 / 18,078 | peak |
| `7094d9195a` | 2026-09-18 | 127 / 8,501 | 146 / 8,701 | compaction phase 3 |
| `72ca7a3100` | 2026-10-26 | 155 / 13,507 | 174 / 13,784 | "Validation timing" section added |
| `e538fea541` | 2026-11-01 | 153 / 12,993 | 172 / 13,270 | that section removed |
| `2ed633e2e0` | 2026-11-30 | 154 / 13,297 | 173 / 13,574 | HEAD |

(Command: `for c in $(git log --format=%h -- AGENTS.md); do git show $c:AGENTS.md | wc -l -c; done`.)

Structure at HEAD: AGENTS.md has Repository Overview, Documentation order, Key rules (13 bullets, several of 60–90 words each), editorial-pass paragraph, Environment, Setup, AI Development Workflow (single-source table, pre-development paragraph, downstream adaptation), Code Review Rules, Code Review Checklist (11 bullets). CLAUDE.md is the same text plus "Test format (BDD)" and "Development Workflow Commands" minus the single-source table.

Layering: entry files → `.agents/workflows/**` (process) → `.agents/contracts/**` (cross-cutting rules: editorial pass, evidence, inheritance, research ownership, engineering contracts) → `.agents/roles/**` (15 professions, one file each: "responsibility, boundary, method, thresholds and handoff") → `.agents/templates/**` → provider adapters (`.claude/commands`, `.claude/agents`, `.codex/skills`, `.codex/agents`) that only say "Canonical source: <path>. Read the canonical file completely and execute it" (`.claude/commands/core/30-implement.md`). Module READMEs are the code-level docs. Each workflow ends with "Final editorial pass" pointing at `.agents/contracts/editorial-pass.md` (enforced by `editorial-pass.test.mjs`).

How it is kept small (or not): adapters are ~470 B each; the entry files keep only pointers for pre-development; the duplicate lint blocks second homes. Moved out of the entry files on 2026-09-18: the 1,300-word pre-development summary, stage definitions, pipeline mechanics, readability preference, design method, Sales schema, confirmation rules (`7094d9195a` message). What grows back: key rules from PR reviews (frontend Widget/presentation split, route values via Page readers, Drizzle consistency), and the review checklist. The `.agents` corpus is large (590 KB, frontend contract 25.6 KB, brand-designer role 31.6 KB) because it doubles as the method library for the business-document roles.

## What the human reads and what is trusted

- Reads: PR diffs, line by line, with questions in Russian (PR #444, #374, #415); merges each PR himself. Reads research and plan documents when the gate is used ("Action required: Review the research findings and advance the issue", `core/next.md`), but in #442 delegated both approvals to the agent. Confirms business documents on request and "operator confirmation" for module order changes and new seams. Answers the decision questions an agent raises (four decisions recorded in the compaction handoff's phase-3 update).
- Trusts: agent-reported local test runs (PR description checkboxes, commit bodies stating counts); the agent's reconciliation verdicts; process and progress files (not read after close, Inferred from staleness); the retro's proposed rule changes, which the agent commits.
- Machine gates trusted: CodeQL and Socket (security only), local `npm run lint` with module-order check, `studio:validate` for the instruction corpus. No CI tests.

## How practices changed over time

- 2023-02 to 2025-08: human-built framework; no agent files except `.cursor/rules` (2025-04-27).
- 2025-09-24: `AGENTS.md` added (62 lines).
- 2025-11-17: a CLAUDE.md casting the AI as "digital agency strategic consultant" added and removed the same day.
- 2026-01-09: CLAUDE.md (25 lines) and AI_GUIDE.md.
- 2026-02-27: HumanLayer-style infrastructure vendored (`9475009193`: ralph commands, 6 sub-agents, GitHub Project with 12 statuses, size/area labels, issue template, `ai.sh`); `thoughts/` starts 2026-02-28.
- 2026-03-04: 31 commands collapsed into `core/00-create … 30-implement` + `core/next` with hard status gates; 12 commands deleted and recorded in `.claude/REMOVED_COMMANDS.md`.
- 2026-03-10: thoughts naming changed to `ISSUE-{N}.md`.
- 2026-03-23: Codex skills and agents added (`0c61dbc867`).
- 2026-04-18/19: persistent process logs and post-commit retros appear.
- 2026-05-03: production log-watch errors batch-copied into issues #169–#185 and mostly closed the same day.
- 2026-06-14: AGENTS.md made canonical, provider-neutral (`d496585ced`).
- 2026-08-04: `.agents/` canonical tree; `.claude` reduced to adapters; pre-development business workflow (`bf5ac69b2c`, #222).
- 2026-09-11: Downstream-* trailers and `adapt-upstream` (`193531f0c3`); GitHub reconciliation ledger moved to `utils/pre-development/github/singlepage.yaml`; confirmation stamps.
- 2026-09-18: instruction compaction in six phases (rule ledger, goldens, stage machine, prose rewrite, duplicate lint, dry run); `GETTING_STARTED.md` written.
- 2026-09-19..25: security hardening wave through ~30 `claude/issue-*` branches.
- 2026-09-21: code-placement contract.
- 2026-10-13..15: frontend boundaries contract and module-order check after the PR #374 review (76 KB remediation plan `2026-10-15-pr-374-review-remediation.md`).
- 2026-10-26: "Validation timing and machine resources" added to entry files; removed 2026-11-01.
- 2026-11-01: confirmation stamps dropped; reconciliation made optional; pre-development navigation separated from diagnostics (`e538fea541`).
- 2026-11: multi-agent plans with lead/executors (#418); owner delegates research/plan approval (#442); retros feed review findings into contracts.

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citations |
|---|---|---|---|---|---|
| Vendored HumanLayer command set (ralph_*, create_plan*, iterate_plan*, research_codebase*, _nt variants, ci_commit) | 2026-02-27 `9475009193` | 2026-03-04 `d61472797f` (12 deleted; ralph kept as "Legacy wrapper") | `core/00-30` + `core/next` | "31 command files … with overlapping responsibilities … lacks explicit phase gates and focus" (`2026-03-02-DEVFLOW-linear-cycles-research.md`) | `.claude/REMOVED_COMMANDS.md` |
| Dated thoughts file names | 2026-02-28 | 2026-03-10 `0871204d99` | `ISSUE-{N}.md` | "to match the project convention used in tickets" | commit message |
| Process text inside `.claude/commands` | 2026-02-27 | 2026-08-04 | `.agents/workflows/**` + adapters | one home per rule; providers drift | `.agents/README.md` |
| Whole-document confirmation stamps with `content_sha256` | 2026-09-11/14 | 2026-11-01 `e538fea541` | on-request review, Git history | stale cascade "43 of 53 documents"; "signal became noise" (handoff); contract now forbids approval fields | `document-confirmation.md` @`434791de34` vs HEAD |
| Fail-closed GitHub reconciliation preflight before every pre-development invocation | 2026-08-14 `838f6e6dc1` | 2026-11-01 `e538fea541` (made optional) | optional `singlepagestartup:github:check` | Inferred: per-commit cost and blocking local work; new text "never a prerequisite for local work" | contract diff in `e538fea541` |
| "Validation timing and machine resources" section in entry files | 2026-10-26 `72ca7a3100` | 2026-11-01 `e538fea541` | nothing (dangling references remain) | not stated | P8 |
| Pre-development summary duplicated in CLAUDE.md and AGENTS.md | 2026-08 | 2026-09-18 `7094d9195a` | one identical paragraph + pointers | 1,300 duplicated words | commit message |
| Post-merge deletion of progress files | 2026-03 (rule) | Inferred: lapsed after 2026-07-28 | none | not stated; 58 stale handoffs | `6395fe386a` only deletion |
| Playwright E2E | before 2026-04 | 2026-04-04 (#150 "Replace flaky Playwright E2E with module-wide unit+integration test matrix", opened and closed that day) | scoped unit/integration/scenario lanes | flakiness | README "Browser E2E/Playwright is not part of scoped validation" |
| AI-agency CLAUDE.md persona | 2025-11-17 | same day | — | not stated | `6e6db3e6e1` |
| Migration procedures in instructions (8) | before 2026-09 | 2026-09-18 | `.agents/migrations/` decision, then trailers | "no live workspace carries a legacy shape" | compaction handoff update |

## Claims versus evidence

- Author says (AGENTS.md): "shared rules in both files must stay in sync". Partly backed: the duplicate lint treats both as one home, but the BDD section exists only in CLAUDE.md and the single-source table only in AGENTS.md.
- Author says (`.agents/README.md`): duplicate and editorial checks "run in the repository checks". Backed only for local `studio:validate`; not in CI; that suite had 17 known failures on 2026-11-01.
- Author says (`core/30-implement.md`): "HARD GATE — no exceptions" for unreviewed plans. In #442 the owner had the agent approve its own plan; `oneshot_plan` is an official bypass. The gate is real in code (status check) but the review behind it is optional.
- Author says (`30-implement.md`): progress files are deleted after merge. Not backed: 1 deletion commit, 58 stale files.
- Author says (`GETTING_STARTED.md`): five stages and confirmation stamps. Contradicted by HEAD (six stages; stamps removed).
- Scout lead: "adopted research-plan-implement in 2026-02 and uses a thoughts directory in about half its commits". I measured 629 of 1,261 commits since 2026-02-27 touch `thoughts/` (49.9%), matching. Monthly thoughts commits by committer date: 132 (Sep), 175 (Oct), 156 (Nov), which differ from the lead's 132/168/163 (different date basis).
- Scout lead: "79 `status: active`, of which 34 have `current_phase: complete`; 9 of 16 logs stuck at create belong to issues closed 2026-05-03". I measured 34 active/complete, 16 active/create of which 8 closed on 2026-05-03 (ISSUE-171,172,176,177,178,179,182,184) and 8 belong to open issues; total `active` = 79 by my parse (34+18+16+9+2), matching the lead.
- Scout lead: "106 plans, 58 with What We're NOT Doing; 950 checked / 514 open". I measured 106 / 57 / 950 / 514.

## Costs, limits, and what does not transfer

- Suits: one experienced owner who reads diffs, a codebase with strong, nameable conventions (module order, entity layering, SDK providers), and a template with forks that need migration notes. The canonical-home-plus-adapters layout transfers to anyone running two agent providers.
- Costs: up to six documents per issue plus issue comments; multi-paragraph commit trailers on every commit; the instruction corpus at 590 KB and growing; per-commit intent reconciliation proved too expensive within ten weeks; status written in four places and kept current in one (the GitHub Project).
- Limits: no CI tests means the owner's PR review and the agent's self-report are the only correctness gates; file-based status (frontmatter) is not closed by any step that runs after a human merge; compaction tooling checks duplicates but not omissions (BDD rule lost) nor dangling section references.
- Does not transfer: the business-intent pipeline (Brief → Strategy → Brand → Design → Products) is tailored to a startup-agency product; the Downstream trailer system only pays off when forks exist; Russian/English split is specific to this owner.

## Notable excerpts

- `.agents/README.md` @HEAD: "An adapter that also states a rule creates a second home for it, and the two copies drift the moment either is edited; the providers stop behaving alike, and the difference only surfaces when someone notices the output is worse on one of them."
- `core/next.md` @HEAD: "You determine what the next action is for a given issue and run the appropriate phase command automatically. The developer should not need to look at GitHub Project to know what to run next."
- `core/30-implement.md` @HEAD: "**HARD GATE — no exceptions.** Do NOT proceed if the status check fails, even if the user explicitly invoked this command."
- Rule ledger @HEAD: "the ledger is the checklist for the rewrite in phase 2, where every sentence must end in exactly one place or be removed with a recorded reason."
- `github-reconciliation.md` @HEAD: "A matching path suggests something to inspect; it does not establish a changed business fact. Record `no-material-effect` with a concrete reason when applicable."
- Compaction handoff L52: "On the framework workspace only Brief and the shared model are confirmed; Strategy, Brand and Design are stale and cascade to 43 of 53 documents."
- `b124c57c41` message: "Nobody saw them fail because the project declared an Nx target named test rather than jest:test, so the suite belonged to no lane."
- `353c15ea98` message: "Three files were placed wrongly in one session before the pattern was named … Each read as the kind of thing its neighbours were, which is the cost — a reader opens the folder, not the file."
- `downstream-migrations.md` @HEAD: "The validator checks completeness of the format, not the truth of the rationale."
- `commit.md` @HEAD L71: "**NEVER add co-author information or Claude attribution**"

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| GitHub Project status as hard phase gates + `core/next` dispatcher | P1, P9, P10, P11 | 2026-02-27 / 2026-03-04 | In use; review gates sometimes delegated to agent | `core/*.md`; `d61472797f` |
| Per-issue ticket/research/plan/progress/process files in committed `thoughts/` | P1, P6, P9, P12 | 2026-02-28 (process logs 2026-04-18) | In use; frontmatter status stale | `thoughts/shared/**`; `proc_vs_gh.txt` |
| Incident log with Occurrences, promoted to Known Pitfalls | P2 | 2026-03..04 | In use (607 entries, 11 promotions) | `30-implement.md` steps 5, 8c |
| Knowledge-first lookup order | P2, P5, P11 | 2026-08-04 | In use | `knowledge-first.md` |
| Context-limit handoff at ~70% | P9, P11 | 2026-03 | In use | `30-implement.md` step 7g |
| Post-merge deletion of progress files | P12 | 2026-03 | Lapsed (1 deletion, 58 stale) | `6395fe386a` |
| Canonical `.agents/` with thin provider adapters | P4, P8 | 2026-08-04 | In use | `.agents/README.md` |
| Sentence-level rule ledger + goldens for instruction compaction | P4 | 2026-09-18 | One-off; corpus regrew | ledger `.md`/`.tsv`; `7094d9195a` |
| Duplicate-sentence lint and adapter test | P4, P8 | 2026-09-18 | In use locally; baseline not shrinking | `tools/agents/duplicate-sentences.ts` |
| Module order contract + import check | P5 | 2026-10-13/15 | In use (in `npm run lint`, not CI) | `module-dependencies.md`; `87e24afeed` |
| Code-placement contract + check | P5 | 2026-09-21 | In use | `353c15ea98` |
| Downstream-* commit trailers + adapt-upstream | P6, Other | 2026-09-11 | In use (785 commits) | `downstream-migrations.md`; `193531f0c3` |
| Business intent documents + stage machine with checks | P7, P1 | 2026-08 / 2026-09-18 | In use (navigation; diagnostics read-only) | `pre-development.yaml` |
| Code-path → intent reconciliation ledger | P7, P8 | 2026-08-14 | Changed to optional 2026-11-01; ledger stopped 2026-10-22 | `github/singlepage.yaml`; `e538fea541` |
| Content-hash confirmation stamps on intent docs | P6, P7, P10 | 2026-09-11 | Abandoned 2026-11-01 | `document-confirmation.md` history |
| Owner line-by-line PR review, agent answers in thread | P10 | visible 2026-10 | In use | PR #444, #374 |
| Post-commit retro turning review findings into contract rules | P4, P10, P2 | 2026-04-19 | Rare (6 retros) | `retrospectives/**`; `2ed633e2e0` |
| Lead/executor/integrator/verifier plans for large issues | P9 | 2026-11 | In use | `plans/.../ISSUE-418.md` |
| Size labels; oneshot only for xs/small | P9 | 2026-02-27 | In use | issue template; `oneshot_plan.md` |
| Deferred cleanup as conditional GitHub issues | P3 | 2026-07/08 | In use; some stale (#226) | #216, #226, #386 |
| PR descriptions stored in `thoughts/shared/prs` with verification checklists | P10, P1 | 2026-05-02 | In use | `prs/417_description.md` |
| No-attribution commit rule | (affects model-authorship measurement) | 2026-02-27 | In use | `commit.md` L71 |

## Open questions and thin evidence

- GitHub Project status values were not observed (GraphQL only); I could not check whether Project statuses are current or also stale.
- Model authorship before 2026-02 cannot be ruled out (no trailers by policy after 2026-02; before that, no signals either way). The 2026-09..11 attribution rests on trailers required of "agent-created" commits, branch names, and the repo's own process logs, not on a direct measure.
- Why the fail-closed reconciliation and the "Validation timing" section were dropped is not stated in any commit; the noise rationale is stated only for confirmation stamps (handoff), the rest is inferred.
- Whether the owner reads research/plan documents for most issues is unknown; #442 shows delegation, #162 and the compaction handoff show the owner answering decisions.
- Line counts were not measured (blobless clone); sizes are bytes from `git ls-tree -l`.
- The number of live downstream projects comes from one handoff sentence (m2commerce); not verified.
