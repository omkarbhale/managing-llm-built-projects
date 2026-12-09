# uzh-bf/klicker-uzh
KlickerUZH: a university audience-interaction and learning platform (live quizzes, practice, assessments, course chatbots) in a pnpm/Turborepo TypeScript monorepo, built since 2017 and, since early 2026, driven almost entirely by one maintainer steering Claude/Codex agents.

## Studied
- URL: https://github.com/uzh-bf/klicker-uzh (default branch `v3`).
- HEAD studied: `46e389708ae22b8ae1a0792eba17f100b80a28a4`, 2026-12-08 00:13 +0100, "deploy(prd): promote v3.4.0-alpha.104 (#7187)". Integration branch `origin/v3-ai` (head `f22713388`, 2026-12-08) consulted for the changelog.
- Clone: existing partial clone, `--filter=blob:none --no-checkout` (repo is 418,016 KB per `gh api repos/uzh-bf/klicker-uzh --jq .size`); files read with `git show HEAD:<path>`; 464 remote branches present.
- Date of study: 2026-12-09.
- Sources: git history (9,769 commits); all instruction, wiki, ADR, skill and `project/` files listed below; PR list of the 200 most recent PRs (of 6,961) via `gh-axi pr list --state all --limit 200`; 14 PR bodies read in full or in part (#4867, #5122, #5145, #5450, #5488, #5924, #6997, #7147 plus review lists of #4692, #4747, #4932, #4987, #5145, #5450, #5488, #6997, #7152, #7167, #7175, #7181, #7184, #7185, #7188); 13 issues read (the "wayfinder" map #5269 and its 11 sub-issues, plus the issue list head); 42 labels. Sampling: recent PRs (last 200) plus PRs that created or removed management artefacts found through `git log`, plus older PRs (2025) for review comparison. GitHub secondary rate limit hit once (search API); counts that needed search were done from git instead.

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 4,088 tracked files at HEAD; GitHub reports 14.6 MB TypeScript, 0.74 MB Shell, 0.63 MB JS (Inferred: several hundred thousand lines of TS; line count not taken because the partial clone would have to fetch every blob); 14 apps + 15 packages | `git ls-tree -r --name-only HEAD \| wc -l`; `gh-axi api repos/uzh-bf/klicker-uzh/languages`; `git ls-tree --name-only HEAD apps/ packages/` |
| Long-lived | First commit 2017-05-16 (`bd694b6e5` "Initial commit"), latest 2026-12-08; activity in nearly every month 2017-05..2026-12; 9,769 commits | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `git rev-list --count HEAD` |
| Mostly model-written | Weak trailer signal: only 4 `Co-authored-by: Claude`, 1 `Claude Opus 5.5`, 1 jules, 1 factory-droid, 1 Copilot in all history. Strong other signals: 21 `claude/*`, 42 `codex/*`, 144 `rs/*` remote branches; 128 of 317 `project/` markdown files name Claude/Codex/subagents/Opus/GPT-5; plans state "Author: expert planning session (Claude, Opus 5 research subagents)" (`project/2026-08-27-product-updates-roadmap.md`:3-4 @HEAD) and "Independent plan review — Reviewer: Codex CLI" (`project/plans_wip/PLAN-5145-llm-wiki-and-skills.md` @HEAD); PR bodies end with "Local Session Artifacts ... Worktree: `trees/...`, Review reports: `project/_local/reviews/`" (https://github.com/uzh-bf/klicker-uzh/pull/5450); 155 mainline PRs by one person in 2026-09 | `git log --format=%B \| grep -iE '^co-authored-by:'`; `git branch -r \| sed 's#origin/##' \| awk -F/ 'NF>1{print $1}' \| sort \| uniq -c`; `git grep -lI -iE 'claude\|codex\|subagent\|opus\|gpt-5\|agent session' HEAD -- project/ \| wc -l`; `git log --first-parent --since=2024-07-01 --format='%ad\|%an' --date=format:%Y-%m` |
| One person or tiny team | All time: Roland Schläfli/Schlaefli 4,928 commits, Julius Schlapbach (both identities) ~1,590, bots ~2,970 (ibf-renovate 1,872, dependabot-preview 941, renovate 127 ...). Since 2026-06-01: 667 of 703 commits by Roland Schläfli; 386 of 406 squash-merged mainline PRs by him; others: Patrick Louis Aldover 12, Lena Maria Fiedor 3, Jannis Alsbach 3, Pascal 1. A 2026-08-29 roadmap calls this "the two-person reality" (`project/2026-08-29-v3-ai-production-readiness-roadmap-v4.md` @HEAD, "Executive ruling" item 6) | `git shortlog -sne HEAD`; `git log --since=2026-06-01 --format=%an \| sort \| uniq -c`; `git log --first-parent --since=2026-06-01 --format='%an\|%s' \| grep -E '\(#[0-9]+\)$'` |

Verdict: qualifies on all four criteria for the 2026 era (large, long-lived, one maintainer plus 1-4 occasional contributors), with "mostly model-written" resting on branch names, plan authorship statements, PR-body format and throughput rather than trailers (Inferred). Before 2026 it was a small human team (Julius Schlapbach authored 388 of 411 mainline PRs in 2025); the agent-managed era starts around 2026-01. The scouting note "probably a small team" is correct; "2017" is correct.

## What the project is
- Purpose: "open-source audience interaction platform ... developed by the Teaching Center of the Department of Finance at the University of Zurich" (`README.md`:7 @HEAD). AGPLv3.
- Architecture (from `AGENTS.md` "Repo Layout" and "Tech Stack" @HEAD, checked against `git ls-tree`): Next.js 16 / React 19 frontends (`apps/frontend-pwa` students, `frontend-manage` lecturers, `frontend-control`, `auth`, `chat` AI chat); `apps/backend-docker` GraphQL Yoga + Pothos; `apps/response-api` + Hatchet workers for async response processing; `apps/lti`, `apps/olat-api` LMS integration; `apps/analytics` (Python); `apps/office-addin`; `apps/docs` (Docusaurus user docs); packages `prisma` (Prisma 7 split schema), `graphql`, `grading`, `i18n`, `shared-components`, `hatchet`, `export`, `feature-flags`, `word-cloud`, etc. Verified: `apps/frontend-manage/package.json` pins `next` 16.3.4, `packages/prisma/package.json` pins `prisma` 7.8.0.
- Branch model: `v3` main; integration chain `v3` -> `v3-ai` -> `v3-audit` / `v3-adaptive-learning`, synchronised by bot-maintained draft "sync" PRs (`AGENTS.md`:10-17 @HEAD). AI releases are tagged on `v3-ai` (ADR 0051), so `CHANGELOG.md` on `v3` stops at alpha.75 (2026-09-09) while `origin/v3-ai` has alpha.104 (`git log -2 origin/v3-ai -- CHANGELOG.md`).
- Deployment: Helm charts under `deploy/`, ArgoCD, staging promoter and `deploy(prd)` promotion PRs (https://github.com/uzh-bf/klicker-uzh/pull/7187).

## The management surface
| Artefact | Path | Purpose | Size @HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `AGENTS.md` (`CLAUDE.md` is a symlink to it) | overview, commands, branch/sync rules, secrets rules, wiki pointer, skills roster | 384 lines / 30,898 bytes | 2026-01-24 `79c862819` | 2026-12-04 `d6b0ae9e0` (77 commits) | maintainer + agents (PRs) | yes, growing |
| Nested agent notes | `apps/office-addin/AGENTS.md` + `CLAUDE.md` | package invariants | 36 lines | 2026-07-27 `7ed533edf` | same | agent PR | yes (only nested file left) |
| Former nested CLAUDE.md set | 18 files (`CLAUDE.md`, `apps/*/CLAUDE.md`, `packages/*/CLAUDE.md`, `cypress/`, `bruno/`) | per-module guides | 4,744 lines total | 2025-05-19 `2358fa120` (#4692) | deleted 2025-08-30 `2093e4b47` | Julius Schlapbach PR | abandoned |
| Serena memories | `.serena/memories/*.md` | MCP-tool memory store | 13 files (2025-08) -> 6 (2026-02) -> 0 | 2025-08-30 `41adeb1a4` (#4867) | deleted 2026-09-14 `51b0ed152` (#5924) | maintainer | abandoned; `.serena/project.yml` kept |
| Codebase notes | `project/CODEBASE_NOTES.md` | "living document" of gotchas | 76 lines peak -> 5-line pointer stub | 2026-06-15 `1f35b4a85` (#5122) | 2026-08-20 `9f38b4e9a` | agents | retired 2026-07-07 |
| Engineering wiki (OKF v0.1) | `docs/*.md` (15 area guides) | durable non-obvious "what/how" | 79 md files, 9,492 lines incl. ADRs/solutions/agents | 2026-07-07 `e6f307c16` (#5145) | 2026-12-07 | agents, same-PR rule | yes, heavily |
| Wiki CI page | `docs/ci-and-deployment.md` | CI, review routing, runners, release | 1,603 lines; 42 lines at creation | 2026-07-07 | 2026-12-04 (158 commits) | agents | yes, ballooning |
| Wiki chat page | `docs/chat-platform.md` | chat app facts | 1,312 lines (75 commits) | 2026-07-07 | recent | agents | yes |
| ADRs | `docs/adr/NNNN-*.md` + `README.md` | "why" records | 29 ADRs + 47-line README | 2026-08-04 `d43a1b420` | 2026-12-07 `658b6e352` | agents in feature PRs | yes |
| Solutions | `docs/solutions/<category>/*.md` | resolved-problem lessons (compound-engineering style frontmatter: `problem_type`, `symptoms`, `root_cause`) | 29 files | 2026-07-16 `948301a0a` | recent | agents | yes |
| Glossary | `CONTEXT.md` | one shared domain vocabulary | 342 lines, 53 bold terms | 2026-08-22 `3ff732d59` (#5488) | 2026-10-12 | agents | yes (8 commits) |
| Skill config for external skill pack | `docs/agents/{issue-tracker,triage-labels,domain}.md` | maps `mattpocock/skills` conventions to ClickUp | 44 + ~20 + ~50 lines | 2026-08-22 (#5488) | same | agent | static |
| Repo skills | `.agents/skills/` (canonical; `.claude/skills`, `.github/skills` symlinks) | 8 `klicker-*` task skills + vendored skills (agent-browser, playwright-*, vercel-react, web-design) + `ocr-reviewer`, `steward`, `devrouter`, `df-safe-database-scripting` | 18 SKILL.md; klicker-* total 1,616 lines incl. others | 2026-01-24 `b5e1c7b9a` (as `.factory/skills`) | 2026-12-04 | agents | yes |
| Skill lock | `skills-lock.json` | hashes of 3 skills from GitHub sources | 3 entries | n/a | n/a | tool | partial |
| Plans, reviews, roadmaps | `project/` (files in `plans_wip/` 40 (29 `.md`), `plans_archive/` 29 (19 `.md`), `plans_future/` 10 (9 `.md`), `plans/` 3, `docs/` 3; 243 dated `project/YYYY-MM-DD-*.md` files plus 3 dated folders) | per-task plan / review / readiness / roadmap with Progress logs | 317 md files, 87,299 lines | 2025-08 (as `project/PLAN-*.md`) | 2026-12 | agents | append-only: 0 deletions ever |
| Local-only artefacts | `project/_local/`, `trees/`, `.claude/worktrees/` | review reports, worktrees | ignored | n/a | n/a | agents | ignored by `.gitignore`:36,72,94 |
| Task tracker | ClickUp (external, via `clickup_*` MCP) | "source of truth" | not visible | n/a | n/a | n/a | `AGENTS.md`:321 |
| GitHub issues | 111 total; 2026 only the "wayfinder" map #5269 + 11 sub-issues | decision map | n/a | 2026-07-31 | closed 2026-09-21 `not_planned` | maintainer + agent | abandoned |
| Labels | `wayfinder:{map,research,grilling,prototype,task}`, `needs-triage`, `ready-for-agent`, `ready-for-human`, `size:*`, `codex`, `claude-pr-steward-*` | triage / agent routing | 42 labels | n/a | n/a | n/a | mostly unused on GitHub |
| PR template | `.github/pull_request_template.md` | ClickUp link, check:all, agent-browser screenshots, "Updated CODEBASE_NOTES.md" box | ~30 lines | 2026-07-08 `bd6df485b` (#5140) | same | agent | stale on arrival (see P8) |
| Issue templates | `.github/ISSUE_TEMPLATE/{bug_report,feature_request,user_story}.md` | legacy | small | 2018-08 / 2019-03 | old | humans | unused |
| CODEOWNERS | `.github/CODEOWNERS` | single owner `@rschlaefli` for everything | 7 lines | n/a | n/a | maintainer | yes |
| AGENTS.md checker | `util/check-agents-md.mjs` in `pnpm run check:all` | links resolve, `pnpm run` scripts exist; "Warn-only for now (always exits 0)" | ~90 lines | 2026-07-08 (#5140) | 2026-08-05 | agent | yes, still warn-only |
| Removed-artefact guard | `util/check-removed-doc-artifacts.mjs` in `check:all` | fails if `docs/index.md`, `docs/log.md`, `docs/log/` reappear | 30 lines | 2026-08-23 `e872be740` (#5499) | same | agent | yes |
| CI | `.github/workflows/` 43 workflows, `.github/scripts/` ~110 scripts + tests, `.github/actions/` 9 | required checks, Playwright sharding, image builds, staging promoter, sync-PR controller, CI-reuse audits | 214 files under `.github` | 2017+ | daily | agents | yes, very active |
| AI review gate (OpenCodeReview "OCR"/CommandCode) | `.github/workflows/check-ocr-{review,final-review}.yml`, `.github/open-code-review/` (rules, schemas, qualification fixtures), `.agents/skills/ocr-reviewer/SKILL.md` | on-demand `/review-draft`, `/review-stack` LLM review that reads `AGENTS.md`, `CONTEXT.md`, `docs/`, skills as trusted policy | 103-line skill + fixtures | 2026-08-24 plan; skill 2026-10-18 | 2026-12 | agents | yes |
| Other review bots | CodeRabbit, Copilot reviewer, Greptile (`.greptile/config.json`), hosted Claude Code Review + Claude PR Steward (`.agents/skills/steward/SKILL.md`), SonarCloud, CodeQL, gitleaks | advisory reviews | n/a | Claude workflow 2025-07-13 (#4779) | `.github/workflows/claude.yml` removed 2026-12-04 (#7147) | n/a | yes |
| Changelog | `CHANGELOG.md` (standard-version from conventional commits) | release notes | 8,827 lines | 2021-08-09 | on `v3-ai` 2026-12-07 | script | yes |
| Public roadmap | `apps/docs/src/pages/development.tsx` | per-theme use cases with status ("Released in v3.2", "Work in Progress") | ~150 lines | 2025-01 | content last changed 2025-07 (`101d9e2dd`); link-only edit 2026-08-25 | humans | stale (Inferred) |

## How work flows
- Intake: "Task tracking: ClickUp is the source of truth; GitHub Issues are not actively used." (`AGENTS.md`:321 @HEAD); `docs/agents/issue-tracker.md` @HEAD tells agents to use `clickup_*` MCP tools and "If those tools are not available ... say so and stop rather than falling back to GitHub Issues or to local files." ClickUp itself is invisible to this study.
- Sizing: plans split work into "slices" (one commit per slice) or "W-items" ("One W-item = one branch = one PR", `project/2026-08-27-product-updates-roadmap.md` "How to work on this"). Since 2026-07-30 `AGENTS.md` requires native GitHub stacked PRs "for larger features: substantial cross-layer or multi-concern work" (`f424f03a1`, #5229). The external skills named (`$stacked-change`, `$gh-stack`, `rs-sliced-development-workflow`, `rs-llm-wiki-okf`, `df-*`) live in the maintainer's user-level skill set, not in the repo (Inferred from paths like `~/.agents/skills/rs-llm-wiki-okf/scripts/validate.sh` in `.agents/skills/klicker-wiki-maintenance/SKILL.md`).
- Doing: each task runs in a git worktree under `trees/<branch>` with a devcontainer started by the maintainer's own `devrouter` tool (`AGENTS.md`:167-277). Plans carry explicit "Authority" / "Approval mode" lines that list what the agent may do without asking (commits, draft PRs) and what keeps a "named gate" (merge, deploy, live data): e.g. "Approval mode: **direction-only**. The current request authorizes this detailed roadmap and a takeover handoff, not activation" (`project/2026-09-13-ci-efficiency-roadmap.md`:21-24 @HEAD).
- Review: owner PRs merge with bot reviews only. Sampled reviews: #7152, #7175, #7184, #7185, #7188 have only `claude[bot]` + `copilot-pull-request-reviewer[bot]` COMMENTED; #5450 and #5488 had no review at all; #7167 had Claude, Copilot and a Greptile APPROVED (`gh api repos/uzh-bf/klicker-uzh/pulls/N/reviews`). Contributor PRs get a human approval (#6997, by TheHummel, approved by jabbadizzleCode), and at least one owner PR did too (#5145, by rschlaefli, approved by jabbadizzleCode on 2026-07-07). The v4 roadmap states the constraint: "`.github/CODEOWNERS` names a single owner; GitHub forbids self-approval, so required approvals stay at 0 and always-reporting checks carry the gate." (`project/2026-08-29-v3-ai-production-readiness-roadmap-v4.md` §1). In 2025, owner PRs still got human review (#4747: rschlaefli CHANGES_REQUESTED on jabbadizzleCode's PR; #4692 rschlaefli COMMENTED).
- Required gates: `check`, `check-gitleaks`, `test-graphql-status`, `test-playwright-status`, `test-unit-status`, `test-olat-api-status`, `test-intl-production-status`, `build-images-status`; "Biome and Knip advisory steps, AI reviews, CodeQL analysis, and the SonarCloud analysis remain outside this deterministic required baseline" (`docs/ci-and-deployment.md`:281-325 @HEAD).
- Merge/release: squash merge for feature PRs; merge commits for sync PRs (a `sync-ancestry` guard fails squashed syncs, `AGENTS.md`:12); `pnpm run release:alpha` + `deploy(prd)` promotion PRs.

### Unit of work 1: the engineering wiki (#5145)
1. Intent: let "Junior + coding agent go clone -> reviewed feature without senior. Done = behavioral: fresh agent ships dogfood feature using only repo + brief." (`project/plans_wip/PLAN-5145-llm-wiki-and-skills.md` "Goal" @HEAD).
2. Plan: same file, 128 lines: decisions D1-D5 "approved 2026-07-07", slices S0-S12, "Independent plan review — Reviewer: Codex CLI ... DONE_WITH_CONCERNS, 11 findings ... All accepted".
3. Agent work: Progress log records per-slice commits (`a93185f8f`, `7166e943e`, `acabbf703`, `aee4cfd72`, `18b68f754`, `a23c1ff2a`, `b8589199a`, `3675e1828`, `1bb0b5fca`, `cf9811eaf`), evidence files `project/docs/WIKI_BOOTSTRAP_BRINGUP.md` and `WIKI_BOOTSTRAP_INVENTORY.md`, and "Inline fact-checking ... caught and fixed 3 real errors" (PR body).
4. Review: PR https://github.com/uzh-bf/klicker-uzh/pull/5145, merged 2026-07-07 (squash `e6f307c16`): Copilot, Greptile, jabbadizzleCode APPROVED.
5. Follow-up: plan says "S9 independent review DEFERRED by user ... S11 dogfood also deferred"; "Next steps: Post-merge / later per user: independent review ... and S11 dogfood run". No later commit message mentions dogfood (`git log --since=2026-07-08 -i --grep=dogfood` empty); the plan stayed in `plans_wip/` with one commit. The stated definition of done was never tested (Inferred).
6. Afterlife: the wiki's `index.md`/`log.md` were removed six weeks later (#5450), and its CI page grew 38-fold (see P4/P12).

### Unit of work 2: FSRS-7 scheduling (#6997, contributor TheHummel)
ADR `docs/adr/0059-fsrs-7-orders-spaced-repetition-practice.md` added in the same PR; PR body follows the template (Description/Proposed Changes/Verification; "Backfill on a local copy of exported production data: 623,441 responses updated in 73 s"); reviews: 5 CodeRabbit, 9 claude[bot], 1 Copilot, Claude PR steward comments, human approval by jabbadizzleCode; merged 2026-12-07 (`658b6e352`), also appending the ADR to `docs/adr/README.md`'s index. Deferred work ("SM-2 ... fields stay in the schema, unchanged, until a later cleanup removes them", ADR 0059:29-30) is recorded only in the ADR's consequences.

## Findings by problem

### P1 Cannot tell what is done
- What they do: status lives per workstream, in long agent-written plan/roadmap files with an append-only dated "Progress" section and an explicit "Next action". Example: `project/2026-09-13-ci-efficiency-roadmap.md` (2,257 lines, 14 commits 2026-09-13..09-20) logs each package with PR, commit, test counts and "Remaining (named gate)". `project/2026-08-27-product-updates-roadmap.md` (1,872 lines) has W1..W11 work items and a "Progress (append-only, dated)" section with states like "W7 pr_ready (#5666)". Readiness reports per PR: 20 `*production-readiness*.md` files.
- Cost: 87,299 lines of plan text in `project/`; 288 of 334 tracked `project/` md files were committed once and never touched again (`git log --format='@%h' --name-only -- 'project/*.md' 'project/**/*.md'` distribution: 288x1, 31x2, 6x3, 1x4, 5x5, 2x6, 1x14).
- Where it breaks: there is no repository-level view. `plans_wip/` holds 40 files (29 markdown), some from 2026-01, none ever moved to `plans_archive/` since 2025-09 (no `project/` renames after `05ae21a49`, 2025-09-13; zero deletions ever). Status of a feature has to be reconstructed from PRs, sync PRs and ClickUp (invisible). The public roadmap page still marks "Course Chatbots" as "Work in Progress" (`apps/docs/src/pages/development.tsx` @HEAD) although chat ships to production (`deploy(prd)` PRs).
- Problem visible: yes. 716 checked and 392 unchecked boxes across `project/` (`git grep -hE '^\s*[-*] \[ \]' HEAD -- project/ | wc -l`), most in files that are never updated.

### P2 A fix keeps coming back
- What they do: `docs/solutions/` (29 files since 2026-07-16) records resolved problems with `symptoms`, `root_cause`, evidence run links (e.g. `docs/solutions/test-failure/playwright-login-pre-hydration-race.md` @HEAD, from #6083). The AI reviewer reads `docs/` and skills as trusted policy (`.agents/skills/ocr-reviewer/SKILL.md`; `docs/ci-and-deployment.md` "Trusted review configuration"). Test-backed CI scripts (each `.github/scripts/*.cjs` has a `.test.cjs`).
- Evidence of recurrence: few explicit reverts in the squashed history (6 matches since 2025-06 for `revert|regress|again|re-?fix|still|reintroduc`, e.g. `92fabf9f6` 2026-10-18 "revert(playwright): restore public build task concurrency (#6597)"). Fix commits concentrate on CI and chat: since 2026-06-01, 71 `fix(ci)` and 35 `fix(chat)` subjects; `.github/workflows/check.yml` touched by 19 fix commits, `apps/chat/src/app/api/chatbots/[chatbotId]/chat/route.ts` by 14, `ocr-mistral-adapter.cjs` by 14.
- Thin: squash merges hide intra-PR churn; I did not establish a specific bug fixed three times.

### P3 Deferred things vanish
- What they do: deferred items are written into (a) PR bodies ("Follow-Up After Merge" checklists), (b) plan "Next steps", (c) ADR "Consequences", (d) `project/plans_future/`, (e) the wayfinder map's "Not yet specified" and "Out of scope" sections (https://github.com/uzh-bf/klicker-uzh/issues/5269).
- Problem visible, three cases:
  1. #5450's "Follow-Up After Merge: Handle the 12 retained-file OKF conformance errors in a separate bounded cleanup" (https://github.com/uzh-bf/klicker-uzh/pull/5450). No later commit mentions OKF/frontmatter/conformance (`git log --since=2026-08-20 -i --grep='okf\|frontmatter\|conformance'` empty). At HEAD, 26 of 29 ADR files have no frontmatter and 12 solution pages lack `type:` (my scan of first lines; validator not run), so the deferred cleanup was not done and the error count grew.
  2. #5145's S9 independent review and S11 dogfood run (see Unit 1): deferred "per user", never recorded as done.
  3. The wayfinder map: 11 sub-issues; 4 completed, then 7 sub-issues plus the map closed `not_planned` on 2026-09-21 with no closing comment (`gh api repos/uzh-bf/klicker-uzh/issues/N --jq .state_reason`). The work continued in a plan file (`project/2026-09-19-dpo-first-release-completion-plan.md`), so the decisions moved rather than vanished, but the open questions ("Decide what happens to stored credential emails", #5282) were closed without a recorded answer on GitHub.
- Also: `docs/graphql-api-layer.md`:13 @HEAD still carries a "Migration in flight (2026-07)" banner for tRPC PR #5132, which is still open in December (`gh api repos/uzh-bf/klicker-uzh/pulls/5132` state open); `project/plans_future/2026-07-07-wiki-skills-migration-roadmap.md` staged doc changes for it that never triggered.
- Cost: none visible; that is the problem (Inferred).

### P4 The instructions keep growing
- What they do: repeated slimming and relocation. 2025-08-30: 18 nested CLAUDE.md files (4,744 lines) deleted "for now (focus on serena memories)" (`2093e4b47`). 2026-06-15: `AGENTS.md` 324 -> 170 lines, "Codebase Learnings" moved to `project/CODEBASE_NOTES.md`, because it "had grown into an outlier ... That matches neither the agents.md spec ... nor the house style across our other repos (80–170 lines, no learnings dump)" (https://github.com/uzh-bf/klicker-uzh/pull/5122). 2026-07-07: notes absorbed into the wiki. The file states the rule: "**Keep this file high-level.** Durable, non-obvious engineering knowledge lives in [docs/](docs/) ... rather than growing this overview." (`AGENTS.md`:329 @HEAD). `check:agents-md` validates links and script names (warn-only).
- Problem visible: yes. AGENTS.md regrew from 170 lines / 8,721 bytes (2026-06-15) to 384 lines / 30,898 bytes (2026-12-04), 3.5x in bytes, past its pre-slim peak (324 / 22,401). Growth came from devcontainer/devrouter setup (+35 lines `51f5a1ed9`, +28 `3872caee7`), local chat MCP fixture (+42 `e69dc1316`), sync-chain rules, secrets handling. Lines plateau at 377 from 2026-09-18 while bytes keep rising (28,234 -> 30,898): rules get appended inside existing paragraphs (e.g. the devrouter version history sentence at `AGENTS.md`:244).
- The growth also moved into the wiki: `docs/ci-and-deployment.md` 42 -> 1,603 lines (158 commits), `docs/chat-platform.md` 1,312 lines, `.agents/skills/klicker-testing-verification/SKILL.md` 42 -> 245 lines (42 commits).
- Cost: `docs/ci-and-deployment.md` is the file most touched by `fix` commits since 2026-06 (48), `AGENTS.md` 12 (`git log --since=2026-06-01 -E --grep='^fix' --format='format:@@' --name-only`).

### P5 Cannot tell which part a change belongs to
- What they do: `CONTEXT.md` glossary with "what the term is **not**" (e.g. "A user is never called a participant"); boundary ADRs (0006 "What public KlickerUZH keeps when Catalyst is absent", 0022 "The manage surface shows no student-authored text", 0008 identity boundary); the change-type -> page map in `.agents/skills/klicker-wiki-maintenance/SKILL.md`; the "Layer footprint" question in `klicker-feature-design`; explicit boundary notes in `AGENTS.md` ("`Participation.isActive` is a **leaderboard opt-in flag**, not an enrollment ... flag", lines 161-165). The old `docs/index.md` told agents to read ADR 0006 "so that work is not written in the wrong place and reclassified later" (`git show 9f38b4e9a^:docs/index.md`).
- Branch-level placement is a recurring rule: which of `v3`/`v3-ai`/`v3-audit` a change goes to (`AGENTS.md`:10-17; DPO plan "Put chat-specific integration in a focused companion targeting `v3-ai`").
- Problem visible: Inferred only; the number of boundary rules suggests misplacement happened, but I found no explicit incident.

### P6 Decisions do not persist
- What they do: ADRs since 2026-08-04 with a three-part gate ("record an ADR only when the decision is **hard to reverse**, **surprising without context**, and the result of a **real trade-off**", `docs/adr/README.md`:10); "Supersede, don't rewrite" (0028 marked "Superseded by ADR-0051 — 2026-10-08"); plans carry "Non-negotiables (do not re-litigate)" (`project/2026-08-27-product-updates-roadmap.md`:85) and the wayfinder map says "Re-opening migration sequencing ... Settled by the 2026-07-06 review; re-litigating them was explicitly declined" (#5269). `docs/agents/domain.md` tells agents to "Flag ADR conflicts" explicitly. Decisions that are enforced mechanically: `check-removed-doc-artifacts.mjs`, `sync-ancestry` guard.
- Problem visible: yes, in the documentation system itself. #5450 (2026-08-20) removed "the optional root index, wiki logs, and manually maintained ADR index that create recurring merge conflicts"; six days later `docs/adr/README.md` was created with an "## Index" list (`c8411c567`, #5460, 15 entries; now 27). The wiki-maintenance skill still says "do not maintain a separate ADR index" (`.agents/skills/klicker-wiki-maintenance/SKILL.md` @HEAD). ADR numbering is not stable across parallel branches: 0001, 0003 and 0008 are each used twice; "`0005` is reserved by an open PR, and open branches claim numbers through `0018`" (`docs/adr/README.md`:42-47); ADR 0022 cites "ADR 0005 on the learning-analytics line", which does not exist on `v3`.
- Cost: README maintenance in every ADR PR; numbering coordination across branches.

### P7 The product drifts from the intent
- What they do: intent is recorded per initiative, not per product: plan "Goal / Non-goals", roadmap "Approval summary", "Executive ruling" in the v4 readiness roadmap ("Nothing is parked ... Student generation joins the release"), and a "decision-grill" ("complete decision-grill rulings of 2026-08-29 (decision log, §4.2)"). Roadmaps are versioned and reviewed: roadmap (v2) -> review -> v3-review -> v4 "authoritative. Supersedes v3" (four files, all committed in `795568a4a`).
- Product-level intent: only the public roadmap page (`apps/docs/src/pages/development.tsx`) lists themes and per-use-case status; content not updated since 2025-07 (Inferred stale; see P1).
- Where it breaks: no artefact checks the shipped product against the owner's wishes across initiatives; the closest is the per-PR "production-readiness" reports. Thin.

### P8 Documents drift from the code
- What they do: "same-change-set rule": "A PR updates the affected pages in `docs/` and relevant skills ... **in the same PR** when it makes existing guidance inaccurate ... When documentation or skills disagree with reality, reality wins" (`klicker-wiki-maintenance/SKILL.md`); "Cite `path:Symbol` ... not line numbers. **Verify against the source before writing — never from memory.**"; label commands **verified** vs **config-derived**; plans pin "every `file:line` ... verified against `origin/v3` at commit `d0eab767345`" (product-updates roadmap); explicit re-verification tickets: #5270 "Re-verify the plan's 13 codebase claims against current v3" produced a fresh/stale/changed table: "Eleven rows fresh, two changed, one stale — and the table is missing a row" (comment on https://github.com/uzh-bf/klicker-uzh/issues/5270). Retired stores were deleted when they went stale: "The tracked Serena memory store is removed with this package, so its stale scanning claims no longer exist to correct" (`project/2026-09-12-sonarqube-security-ci-roadmap.md`:401-403, added in #5924).
- My spot checks of doc claims at HEAD:
  - Correct: Next.js 16 (`next` 16.3.4), Prisma 7 (7.8.0); `CLAUDE.md` -> `AGENTS.md`, `.claude/skills` and `.github/skills` -> `../.agents/skills` symlinks; the 14 apps listed in `AGENTS.md` Repo Layout match `apps/`.
  - Drift: `AGENTS.md` Repo Layout omits packages `export`, `feature-flags`, `word-cloud`.
  - Drift: `.github/pull_request_template.md` asks "Updated [CODEBASE_NOTES.md](project/CODEBASE_NOTES.md) ...?"; that file was retired one day before the template was added (template `bd6df485b` 2026-07-08 vs stub `e6f307c16` 2026-07-07) and the template was never edited after. #6997 still fills that heading ("rationale described in ADR 0059").
  - Drift: `docs/adr/README.md`:3 links to `../index.md`, deleted by #5450; its index omits ADRs 0052 and 0055.
  - Drift: `klicker-feature-design` says plans go in `project/plans_wip/PLAN-<slug>.md` and "move to `project/plans/` ... when done"; practice is 243 dated markdown files at `project/` root, 3 files in `project/plans/`.
  - Drift: `README.md` says "An updated deployment documentation for self-hosting KlickerUZH v3.0 will be added until the end of the year" (v3.0 was 2023) and "The KlickerUZH project is publicly managed and documented in this repository", contradicting `AGENTS.md`:321 (ClickUp).
  - Contradiction: `PLAN-growthbook-feature-flags.md` and `PLAN-growthbook-feature-flags-implementation.md` exist both in `project/` and `project/plans_wip/` with different blob hashes, all four added in one commit (`c4d69c7f6`, #5444).
- Cost: docs are the most frequently edited files (P4). The wiki CI page is turning into a receipt log ("Older receipts report unknown outcome details", `docs/ci-and-deployment.md` AI review routing section) despite the wiki being "not a prose mirror of the code or a change log".

### P9 Work is badly sized or handed out
- What they do: slices with per-slice commit and verification; W-items "one branch = one PR"; required native stacks for large cross-layer work; draft sync PRs maintained by a controller for the integration chain; "takeover" handoffs between sessions ("Next action: receiving task reads this roadmap and the global handoff", CI roadmap Progress); `steward` skill limits the Claude PR Steward to "a bounded repair" handed off explicitly; labels `ready-for-agent` / `ready-for-human` (from `mattpocock/skills`, mapped to ClickUp tags).
- Problem visible: parallel branches collide on shared files. The single-file wiki log was split into per-batch files "so concurrent branches cannot conflict" (old `docs/log.md`), then deleted with the index because they "create recurring merge conflicts" (#5450); ADR numbers collide across branches (P6). #5145's plan notes #5132 "edits `AGENTS.md` ... conflicts with #5145". At the end of the PR sample, 43 of the last 200 PRs were open, most of them owner drafts.
- Cost: a whole CI subsystem for sync PRs, ancestry guards, duplicate-run audits (`.github/scripts/draft-sync-prs.cjs`, `sync-ancestry-guard.cjs`, `ci-duplicate-audit.cjs`, each with tests).

### P10 Cannot trust the output
- What they do: (1) deterministic required checks with "fail closed" evidence rules ("Missing, cancelled, failed, or unexpectedly skipped evidence blocks the summary"); (2) layered advisory AI review with an explicit cost ladder: CommandCode `/review-draft`, `/review-stack`; Greptile tiers from `base` (1 credit) and `plus` (3) up to `apex` (10) (`docs/ci-and-deployment.md`:405); "Reserve hosted Claude Code Review for a consequential merge candidate once CI passes and earlier findings are settled. Batch corrections" (`AGENTS.md`:19; `docs/ci-and-deployment.md`:399-410); (3) a self-built LLM review controller with qualification fixtures (`.github/open-code-review/qualification/fixtures/02-false-blocker-trap.json`, `04-prompt-injection-as-data.json`, `08-incomplete-fails-closed.json`); (4) mandatory browser evidence for UI: "`agent-browser` — **mandatory** verification for any change touching frontend apps ... don't rely on 'the logic looks correct'" (`AGENTS.md`:343); (5) distrust of bots: "Automated reviewers ... flag many false positives. Before 'fixing' a finding, check whether guards or fallbacks already exist" (`docs/developing-a-feature.md`); (6) "verified" vs "config-derived" labels and "No build or application test run is claimed for documentation-only work" in progress logs.
- What the human reads: Inferred from the PR sample, the maintainer does not approve his own PRs (GitHub forbids self-approval; required approvals 0). Merge authority stays with him ("merge authority stays with the user", CI roadmap). Plans repeatedly record user rulings ("The user approved these product boundaries on 19 September 2026", DPO plan).
- Cost: very high. Since 2026-06-01, 249 of 695 non-merge commits on `v3` touch `.github/` and the docs page about it is 1,603 lines. Review bots rate-limit (CodeRabbit "Review limit reached" on #5450). The legacy `@claude` workflow "fired on every `@claude` mention and started a duplicate session on an outdated Opus model" (https://github.com/uzh-bf/klicker-uzh/pull/7147).

### P11 Overwhelm over time
- What they do: per-session handoff discipline: plans have "Identity and continuity" sections (worktree, branch, base sha), Progress logs, "Next action"; PR bodies carry "Local Session Artifacts ... Machine-local pointers for resuming this branch". Named authority gates keep the human decision points few and explicit.
- Problem visible: volume. 274 non-merge commits touched `project/` and 327 touched `docs/` since 2026-06-01; 243 dated plan files in four months; plan versions v2/v3/v4 plus reviews of each. Self-stated limits in plans: "Review: main-session evidence/contract review under the user's no-subagent instruction" and "subagent fan-out hit server-side API rate limits twice" (PLAN-5145).
- Inferred: the human's attention is spent on approval gates and rulings, not on reading diffs; whether the 87k lines of plans are read by a human is not visible.

### P12 Document sprawl
- What they do: a strict taxonomy written into the wiki skill: "User-facing documentation belongs in `apps/docs`, procedures belong in `.agents/skills/`, task plans and reviews belong in `project/`, and change history belongs in Git." Facts -> area guides, decisions -> ADRs, lessons -> `docs/solutions/`, words -> `CONTEXT.md`. A ban on central indexes and logs: "The OKF index and log paths (`docs/index.md`, `docs/log.md`, and `docs/log/`) are intentionally absent and must never be created or restored because they duplicate directory discovery and Git history." (`AGENTS.md`:333), enforced by `util/check-removed-doc-artifacts.mjs` in `check:all`. "Link new pages directly from the closest relevant guide, skill, or `AGENTS.md`; do not create a central inventory." Successive memory stores were consolidated and deleted (nested CLAUDE.md -> serena -> CODEBASE_NOTES -> wiki).
- Problem visible: yes, in `project/`, which the taxonomy treats as a dump. 317 markdown files, 87,299 lines, never pruned; four parallel subfolder conventions (`plans_wip`, `plans_archive`, `plans_future`, `plans`) abandoned for flat dated files; duplicate GrowthBook plans; root-level stray docs (`GAMIFICATION_IMPROVEMENTS.md` 557 lines, `GAMIFICATION_RESEARCH.md`, `GAMIFICATION_STREAKS.md`, `CHAT_UPGRADES.md`, each committed 1-2 times in 2026-02/03). Markdown files added per month on `v3`: 138 (2026-01), 88 (06), 50 (07), 199 (08), 129 (09), 65 (10), 2 (11), 4 (12) (`git log --diff-filter=A --format='@%ad' --date=format:%Y-%m --name-only -- '*.md'`). The ADR index reappeared (P6).
- Where it works: the curated `docs/` stayed at 15 area guides; discovery by directory and grep.

### Other: Agent operating authority
Plans and the repository define what an agent may do without asking: "Task-branch commits and ordinary PR delivery are covered by standing implementation authority; target merges, protected-branch synchronization, deployment, and real-data cleanup require their named authorization" (`project/2026-09-19-dpo-first-release-completion-plan.md`); `AGENTS.md`:16 "Agents leave [the sync PR body] to the controller"; `steward` skill: "Leave base updates, CI reruns, paid review requests, marking ready, approvals, merges, releases and deployments to the owner."

### Other: Data hygiene in a public repo
"**Data hygiene before every commit.** Review staged content ... for secrets _and_ real personal data" (`AGENTS.md`:325), gitleaks pre-commit, `project/_local/` ignored "so a new round cannot leak data" (`.gitignore`:87-94). Public issues: "Severity statements about vulnerabilities are fine; mechanism and reproduction detail is not" (#5269).

No evidence found for: none of P1-P12 entirely lacks evidence; P2 and P7 are thin.

## Intent and status: the hypothesis
Partly found, in three forms, none product-wide:
1. Wayfinder decision map (https://github.com/uzh-bf/klicker-uzh/issues/5269, 2026-07-31): a "Destination" ("the PR #5128 plan is decision- and implementation-ready"), "Decisions so far" (one line per closed ticket), "Not yet specified", "Out of scope", and typed sub-issues (`wayfinder:research|grilling|task|prototype`). One research ticket checked the plan's claims against the code row by row (fresh/changed/stale with `file:line`; #5270). This matches the hypothesis closely (write decisions, investigate each against the product, track status). Outcome: 4 of 11 tickets completed in two days, 7 plus the map closed `not_planned` on 2026-09-21 with no comment; the work continued in a plan file. Used once, abandoned.
2. Initiative roadmaps with W-items and append-only Progress (product-updates roadmap; CI efficiency roadmap with "Contracts that all packages preserve" and per-package progress; v3-ai readiness roadmap v2 -> v4 with an "Executive ruling" and decision log). These hold intent, constraints and status together and were actively updated while the initiative ran (CI roadmap: 14 commits in a week), then frozen.
3. Public product roadmap page (`apps/docs/src/pages/development.tsx`): themes -> use cases -> status. Hand-maintained, last content change 2025-07, so it no longer reflects the AI work (Inferred).
ADRs and `CONTEXT.md` record decisions durably and the OCR reviewer reads them as policy, so decisions are checked against changes at review time, but there is no checklist that shows where the product stands against them.

## Instruction files in detail
Size of `AGENTS.md` over time (`for c in $(git log --reverse --format=%h -- AGENTS.md); do git show $c:AGENTS.md | wc -l -c; done`):
| Date | Commit | Lines | Bytes | Event |
|---|---|---|---|---|
| 2026-01-24 | `79c862819` | 124 | 5,805 | created in a feature PR (#4987) |
| 2026-02-08 | `5bc3460e7` | 303 | 15,309 | CLAUDE.md becomes symlink; agent-browser block |
| 2026-06-15 | `7d5154210` | 324 | 22,401 | peak before slimming |
| 2026-06-15 | `1f35b4a85` | 170 | 8,721 | slimmed (#5122) |
| 2026-07-07 | `51f5a1ed9` | 205 | 12,387 | devcontainer/devrouter (#5119) |
| 2026-07-19 | `3872caee7` | 239 | 15,158 | worktree startup |
| 2026-08-13 | `e69dc1316` | 289 | 19,943 | local chat MCP fixture |
| 2026-08-22 | `3ff732d59` | 303 | 20,542 | "Agent skills" section (#5488) |
| 2026-09-09 | `44e3bcdbb` | 372 | 26,630 | sync-chain rules |
| 2026-10-18 | `27421631d` | 378 | 30,185 | |
| 2026-12-04 | `d6b0ae9e0` | 384 | 30,898 | HEAD |

Earlier generations: root `CLAUDE.md` 416 lines plus 17 nested CLAUDE.md files (138-440 lines each, 4,744 total), 2025-05-19 to 2025-08-30; `.serena/memories/` 13 files (2025-08-30), reduced to 6 (`dbf1577be`, 2026-02-14, "start_here.md", "architecture.md", ...), deleted 2026-09-14.

Structure at HEAD: Quick Reference; Stacked PRs (sync chain, review routing); Release preparation; Commands; Repo Layout; Tech Stack; GraphQL/Database workflow; Auth Model; Local Dev Setup (devcontainer, OpenRouter local chat with secret-injection rules, Auto Mode routing, devrouter version history, legacy host stack, test credentials, load-test login); Code Conventions; Pre-commit; Important Notes; Engineering Wiki; AI Assistance (Skills); Agent skills (from `mattpocock/skills` setup); a generated `<!-- devrouter -->` block (lines 347-384) written by the maintainer's tool.

Layering: `AGENTS.md` (overview + hard rules) -> `CONTEXT.md` (words) -> `docs/` area guides (facts) -> `docs/adr/` (why) -> `docs/solutions/` (lessons) -> `.agents/skills/` (procedures) -> `project/` (task plans). Nested: only `apps/office-addin/AGENTS.md` ("This file only records the package-specific invariants that are easy to miss").

How it is kept small, or why not: the "Keep this file high-level" rule and the move of detail to `docs/` were applied once (June). After that, setup and safety rules for the devcontainer, secrets and sync chain went into `AGENTS.md` rather than into `docs/getting-started.md` or the devrouter skill, and a tool-generated block was appended. Moved out over time: Codebase Learnings (to CODEBASE_NOTES, then wiki), agent-browser workflow (to its skill), dev URL/port table (later partly re-added as "Legacy host-based stack" table at lines 261-277).

Skills: 8 `klicker-*` skills written 2026-07-07 (29-245 lines); `klicker-testing-verification` grew 42 -> 245 lines in 42 commits; `klicker-cypress-e2e` and `cypress-author` deleted with Cypress (`89f48ed3b`, 2026-08-05).

## What the human reads and what is trusted
- Trusted without human review: owner PRs merge after required deterministic checks plus advisory bot reviews (sample above). Single CODEOWNER; "required approvals stay at 0 and always-reporting checks carry the gate" (v4 roadmap).
- Human gates kept: merging, release tags, production activation, deployment, live-data actions, product boundaries ("Merges, live settings, host changes, publication and deployment retain their named gates", CI roadmap). Plans record the human's rulings and approval scope.
- What the human evidently reads: rulings in plans ("A4 RULED 2026-08-31 — approved as recommended"), local verification ("2026-08-31 — full stack running locally for user verification", "user verification feedback, two fixes shipped"; product-updates roadmap Progress). Screenshots of UI changes are required by the PR template and `AGENTS.md`.
- Human approval by another team member: jabbadizzleCode approved contributor PR #6997 and owner PR #5145.
- Bots are explicitly not trusted blindly ("flag many false positives", `docs/developing-a-feature.md`); the AI reviewer's own outputs are qualified against fixtures including a "false-blocker trap".

## How practices changed over time
- 2017-05: repo created; 2018-08 issue templates; 2021-08 standard-version CHANGELOG.
- 2025-05-19: 18 CLAUDE.md files added (Julius Schlapbach, #4692).
- 2025-07-13: Claude Code review GitHub workflow (#4779); prompts tuned 2025-07..10 (sonnet 4.5 on 2025-10-22).
- 2025-08-30: CLAUDE.md files removed "for now (focus on serena memories)"; serena memories added (#4867). `project/` plans appear (2025-08), subfolders `plans_archive`/`plans_future` formed 2025-09-13.
- 2026-01-24: `AGENTS.md` created; skills added under `.factory/skills` (`b5e1c7b9a`).
- 2026-02-08: `CLAUDE.md` -> symlink to `AGENTS.md`.
- 2026-06-15: `AGENTS.md` slimmed; `project/CODEBASE_NOTES.md`; `.factory` -> `.agents` canonical with symlinks (#5122).
- 2026-07-07: OKF engineering wiki `docs/` with index and single log; 7 `klicker-*` skills; CODEBASE_NOTES retired (#5145).
- 2026-07-08: PR template, `check:agents-md` (#5140).
- 2026-07-16: first `docs/solutions/` page.
- 2026-07-19: Claude Code review workflow deleted (moved to `workflow_drafts`).
- 2026-07-30: stacked PRs required for larger features (#5229).
- 2026-07-31: wayfinder decision map on GitHub issues.
- 2026-08-04: first ADRs; wiki log split into per-batch files (#5248).
- 2026-08-05: Cypress suite and its skills removed (#5304).
- 2026-08-20: wiki index, logs and ADR index removed (#5450).
- 2026-08-22: `CONTEXT.md` + `docs/agents/` (ClickUp, triage labels, domain docs) (#5488).
- 2026-08-23: guard against recreating index/log (#5499).
- 2026-08-24..25: OpenCodeReview / manual final AI review gate plans; 2026-08-26 ADR README with index (#5460).
- 2026-09-14: serena memories deleted (#5924).
- 2026-09-21: wayfinder map closed `not_planned`.
- 2026-10-18: `ocr-reviewer` skill (portable AI reviewer reading the wiki as policy).
- 2026-12-04: legacy `@claude` workflow removed (#7147); `steward` skill added for Claude PR Steward.

## Tried and abandoned
| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citation |
|---|---|---|---|---|---|
| Nested per-module CLAUDE.md files (18 files, 4,744 lines) | 2025-05-19 | 2025-08-30 | serena memories | stated: "for now (focus on serena memories)" | `2358fa120`, `2093e4b47` |
| Serena MCP memories in repo | 2025-08-30 | 2026-09-14 | `docs/` wiki | stated: "The tracked Serena memory store is removed with this package, so its stale scanning claims no longer exist to correct" (`project/2026-09-12-sonarqube-security-ci-roadmap.md`:401-403) | `41adeb1a4` (#4867), `51b0ed152` (#5924) |
| Learnings list inside AGENTS.md | by 2026-02 | 2026-06-15 | `project/CODEBASE_NOTES.md` | stated: AGENTS.md "had grown into an outlier" | #5122 |
| CODEBASE_NOTES "living document" | 2026-06-15 | 2026-07-07 | wiki area pages + skills | stated in plan D2 | `e6f307c16`, PLAN-5145 |
| `.factory/skills` location | 2026-01-24 | 2026-06-15 | `.agents/skills` + symlinks | stated: single canonical location | #5122 |
| Wiki single append log `docs/log.md` | 2026-07-07 | 2026-08-04 | per-batch `docs/log/YYYY-MM-DD-*.md` | stated: "single-file append logs conflict on every concurrently open branch" | old `docs/log.md` (`9f38b4e9a^`) |
| Wiki index + per-batch logs + ADR index | 2026-07-07 / 08-04 | 2026-08-20 | directory discovery, Git history; guard script | stated: "create recurring merge conflicts" | #5450, #5499 |
| (Re-adopted) ADR index in `docs/adr/README.md` | 2026-08-26 | still present | n/a | not stated; contradicts the skill | `c8411c567` |
| Plan lifecycle folders `plans_wip` -> `plans_archive` | 2025-09-13 | in practice by 2026-07 | flat dated `project/YYYY-MM-DD-*.md` | not stated (Inferred: agents defaulted to dated files from external skills) | `05ae21a49`; file counts |
| GitHub-issue wayfinder decision map | 2026-07-31 | 2026-09-21 | plan files (DPO plan) | not stated | #5269 |
| Claude Code review Actions workflow; `@claude` mention workflow | 2025-07-13 | 2026-07-19; 2026-12-04 | hosted Claude review app (manual), OCR/CommandCode, Greptile | stated for `@claude`: duplicate sessions on outdated model | #4779, `212a924c1`, #7147 |
| Cypress e2e + its two skills | pre-2025 | 2026-08-05 | Playwright + `klicker-playwright-e2e` | migration decision | #5304 |
| GitHub issue templates as intake | 2018/2019 | de facto | ClickUp | stated: "GitHub Issues are not actively used" | `AGENTS.md`:321 |

## Claims versus evidence
- Author says (`AGENTS.md`:329): "Keep this file high-level." Not backed: the file grew 3.5x in bytes after the June slimming and holds detailed procedures (OpenRouter injection, Auto Mode routing, devrouter version notes).
- Author says (wiki skill): docs are "not a prose mirror of the code or a change log". Partly backed for most guides; not for `docs/ci-and-deployment.md`, which accumulates per-change receipts (1,603 lines).
- Author says (wiki skill): "do not maintain a separate ADR index". Contradicted by `docs/adr/README.md` "## Index".
- Author says (`AGENTS.md`:321 and `docs/agents/issue-tracker.md`): GitHub issues are not used. Mostly backed (no issues after 2026-08-01), but the July wayfinder map used GitHub sub-issues, and `README.md` says the project is "publicly managed ... in this repository".
- Author says (#5145): "Done = behavioral: fresh agent ships dogfood feature using only repo + brief." Not backed: the dogfood run was deferred and never recorded.
- Author says (#5122): "Nothing dropped" when moving learnings. Backed: 22 entries moved; later absorbed into wiki pages per PLAN-5145 progress log (I did not verify each entry).
- Author says (#5488): "Every claim is taken from the Prisma schema rather than from memory." Spot-checked one: CONTEXT.md "Participation" as course-scoped state is consistent with `AGENTS.md`'s `Participation.isActive` note; not further verified.
- Scouting note: "explicit ban on index and log files" — confirmed and mechanically enforced; but the ADR index was re-created.

## Costs, limits, and what does not transfer
- Suits: a single senior maintainer with strong infrastructure skills, his own tooling (devrouter, rs-/df- skills, OpenCodeReview runtime), budget for several paid AI reviewers and self-hosted runners, and an institution that needs audit trails (privacy officer packages, staged releases). The layered knowledge model (AGENTS overview / CONTEXT words / area guides / ADR why / solutions lessons / skills procedures / project plans) is clear and transferable.
- Costs: documentation and CI meta-work dominate `v3` history since June 2026 (non-merge commits touching `docs/` 327, `project/` 274, `.github/` 249, `apps/` 200, `packages/` 160 of 695; caveat: feature work also lands via `v3-ai` and sync merges). 87k lines of plans that are mostly write-once. Bot review volume and rate limits.
- Limits: status is per initiative, not per product; deferred items scattered across PR bodies, plans, ADR consequences and closed issues; the index/log ban removed one conflict source but left no single "where are we" view; ADR numbering breaks under parallel branches; a single code owner means no human review of the owner's own changes.
- Does not transfer: to teams without a stable branch/CI expert (the sync-chain and CI rules are long and specific); to projects that cannot afford multi-bot review; ClickUp-based tracking makes the repository alone insufficient to judge progress.

## Notable excerpts
- "The OKF index and log paths (`docs/index.md`, `docs/log.md`, and `docs/log/`) are intentionally absent and must never be created or restored because they duplicate directory discovery and Git history." (`AGENTS.md`:333 @HEAD)
- "Procedures belong in a skill, facts in the engineering guides, decisions in ADRs, and resolved failure knowledge in solutions. Skills may link to engineering pages; engineering pages must remain understandable without skill content." (`.agents/skills/klicker-wiki-maintenance/SKILL.md` @HEAD)
- "Gate — record an ADR only when the decision is **hard to reverse**, **surprising without context**, and the result of a **real trade-off**. All three must hold." (`docs/adr/README.md`:10 @HEAD)
- "This file exists only to explain the convention — single-file append logs conflict on every concurrently open branch." (`docs/log.md` at `9f38b4e9a^`)
- "remove the optional root index, wiki logs, and manually maintained ADR index that create recurring merge conflicts" (https://github.com/uzh-bf/klicker-uzh/pull/5450)
- "`AGENTS.md` had grown into an outlier — a ~22-entry flat 'Codebase Learnings' list plus a ~90-line `agent-browser` block duplicating its `SKILL.md`." (https://github.com/uzh-bf/klicker-uzh/pull/5122)
- "Re-opening migration sequencing, slice order, and the Slice 4 encryption approach. Settled by the 2026-07-06 review; re-litigating them was explicitly declined when this map was chartered." (https://github.com/uzh-bf/klicker-uzh/issues/5269)
- "Eleven rows fresh, two changed, one stale — and the table is missing a row." (comment on https://github.com/uzh-bf/klicker-uzh/issues/5270)
- "`.github/CODEOWNERS` names a single owner; GitHub forbids self-approval, so required approvals stay at 0 and always-reporting checks carry the gate." (`project/2026-08-29-v3-ai-production-readiness-roadmap-v4.md` §1)
- "Automated reviewers (Copilot/CodeRabbit/SonarCloud/claude-code-review) flag many false positives. Before 'fixing' a finding, check whether guards or fallbacks already exist" (`docs/developing-a-feature.md` @HEAD)
- "**AGENTS.md is a living document.** When you discover a non-obvious pattern, gotcha, or architectural decision during work, add it to the Codebase Learnings section below before the task is marked complete." (`AGENTS.md`:196 at `7d5154210`, 2026-06-15, the rule that preceded the slimming)
- "Warn-only for now (always exits 0); graduate to exit(1) once stable." (`util/check-agents-md.mjs`:3 @HEAD)

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Layered knowledge: AGENTS overview / CONTEXT glossary / area guides / ADRs / solutions / skills / project plans | P4, P5, P6, P12 | 2026-07-07..08-22 | in use | #5145, #5488, `klicker-wiki-maintenance/SKILL.md` |
| Ban on wiki index and log files, enforced by a check script | P12, P9 | 2026-08-20 / 08-23 | in use (ADR index re-added) | #5450, `util/check-removed-doc-artifacts.mjs` |
| Same-change-set doc rule ("reality wins") | P8 | 2026-07-07 | in use | `klicker-wiki-maintenance/SKILL.md` |
| `path:Symbol` citations; verified vs config-derived labels | P8, P10 | 2026-07-07 | in use | wiki skill; old `docs/index.md` |
| ADRs with three-part gate and supersede-not-rewrite | P6 | 2026-08-04 | in use (numbering collisions) | `docs/adr/README.md` |
| `docs/solutions/` lesson files with symptoms/root cause | P2 | 2026-07-16 | in use (29) | `docs/solutions/` |
| Shared glossary `CONTEXT.md` with "what it is not" | P5, P6 | 2026-08-22 | in use | `3ff732d59` |
| Slim AGENTS.md by moving detail out | P4 | 2026-06-15 | changed: file regrew 3.5x | #5122; size table |
| `check:agents-md` link/script checker | P8, P4 | 2026-07-08 | in use, warn-only | `util/check-agents-md.mjs` |
| Nested CLAUDE.md per module | P4, P5 | 2025-05-19 | abandoned 2025-08-30 | `2093e4b47` |
| Serena memories | P4, P8 | 2025-08-30 | abandoned 2026-09-14 | #5924 |
| CODEBASE_NOTES living document | P2, P8 | 2026-06-15 | abandoned 2026-07-07 | `e6f307c16` |
| Per-task plan files with Progress log, authority/approval lines, "Next action" | P1, P9, P11 | 2025-08 | in use; 288 of 334 written once | `project/` |
| Plan lifecycle folders wip/archive/future | P1, P3 | 2025-09-13 | abandoned in practice | file counts |
| Initiative roadmaps with W-items, contracts, append-only progress | P1, P7, P9 | 2026-08-27 | in use per initiative | product-updates, CI-efficiency roadmaps |
| Versioned roadmap with independent reviews (v2 -> review -> v4 "authoritative") | P6, P7, P10 | 2026-08-28 | used once | `795568a4a` |
| Wayfinder decision map on GitHub issues with claim re-verification | P3, P6, P7, P8 | 2026-07-31 | abandoned 2026-09-21 | #5269, #5270 |
| ClickUp as external tracker via MCP | P1, P3 | by 2026-01 | in use (not visible) | `AGENTS.md`:321, `docs/agents/issue-tracker.md` |
| Native stacked PRs for large work; slices; one W-item per PR | P9 | 2026-07-30 | in use | `f424f03a1` |
| Bot-maintained sync PRs + ancestry guard for branch chain | P9 | 2026-09 | in use | `AGENTS.md`:12-16 |
| Deterministic required checks, fail-closed evidence | P10 | 2026 | in use | `docs/ci-and-deployment.md`:281 |
| Tiered on-demand AI review (CommandCode, Greptile credits, hosted Claude last) | P10 | 2026-08..12 | in use | `AGENTS.md`:19 |
| Self-built LLM review controller with qualification fixtures, reads wiki as policy | P10, P8, P6 | 2026-08-24 | in use | `.github/open-code-review/`, `ocr-reviewer` skill |
| Mandatory agent-browser screenshots for UI changes | P10 | 2026-01-24 | in use | `AGENTS.md`:343; already in `79c862819` |
| Named authority gates; agent may commit/draft-PR, human merges/deploys | P10, P11 | 2026-08 | in use | DPO plan, CI roadmap, `steward` skill |
| Claude PR Steward limited to explicit bounded repairs | P9, P10 | 2026-12-04 | in use | `.agents/skills/steward/SKILL.md` |
| Public product roadmap page with status per use case | P7, P1 | 2025-01 | stale | `apps/docs/src/pages/development.tsx` |
| PR template with verification and notes checkbox | P8, P10 | 2026-07-08 | in use, stale item | `.github/pull_request_template.md` |

## Open questions and thin evidence
- ClickUp holds the task tracker; what is done or deferred there is invisible, so P1/P3 findings are lower bounds.
- Model authorship is inferred from branch names, plan statements and PR formats; commit trailers barely exist. I did not measure what share of code (as opposed to docs) is agent-written.
- The external skills that drive the workflow (`rs-sliced-development-workflow`, `rs-llm-wiki-okf`, `$stacked-change`, `$gh-stack`, `df-*`) are not in the repository; their content was not studied.
- Feature work largely lands on `v3-ai`/`v3-audit` and arrives on `v3` through sync merges; my per-area commit shares are for `v3` history and may understate product work.
- I did not run the OKF validator; frontmatter counts come from reading first lines.
- Why the ADR index came back six days after its removal is not stated anywhere I found.
- Whether the maintainer reads the 87k lines of plans, or only the rulings and Progress tails, is not visible.
- TypeScript line count not measured (partial clone); size given in bytes from the GitHub languages API.
