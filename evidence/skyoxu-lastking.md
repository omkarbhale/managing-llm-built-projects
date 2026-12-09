# skyoxu/lastking

A Windows-only Godot 4.5.1 + C# single-player tower-defence/survival game ("lastking"), built by one owner with Codex and Claude Code. It runs on a very large Python "harness" that turns PRD/GDD intent into a three-file Taskmaster task set with per-criterion test references, LLM-checked "obligations", overlay acceptance checklists, and per-task review pipelines.

## Studied

- URL: https://github.com/skyoxu/lastking
- HEAD studied: `704880b6881bffb896ed4779d59bb36311041a2a`, 2026-09-23, "sync: align reusable newrouge workflow evolution through #227 (#115)". `git ls-remote origin HEAD` returned the same sha on the study date.
- Clone type: the directory already existed as a `blob:none` partial clone with no checkout. I turned it into a full clone (`git fetch --refetch` with the filter removed) and checked out the working tree. All reads were `git show`, `git log`, `git grep` and plain-text tools. Nothing from the clone was executed.
- Date of study: 2026-12-09.
- Sources:
  - Whole git history: 588 commits.
  - All 116 pull requests listed (`gh-axi pr list --state all --limit 200`). Read in full: #22, #89 and #115. Metadata (comments, review comments, commits, size, timing) read for #1, #23, #35, #63, #98 and #115.
  - Issues: 0 (`gh-axi issue list --state all` returned `count: 0`).
  - Labels: the 9 GitHub defaults only.
  - Owner's repository list via `gh-axi api users/skyoxu/repos`, used for leads.

## Qualification

| Criterion | Measure | Source / command |
| --- | --- | --- |
| First / last commit | 2025-11-06 (`a614e0e`, "初始化项目: Godot 4.5.1 生产级游戏开发模板", author Weiruan) to 2026-09-23 (`704880b`) | `git log --reverse`, `git log -1` |
| Months of activity | 2025-11: 176, 2025-12: 24, 2026-01: 15, 2026-02: 39, 2026-03: 78, 2026-04: 122, 2026-05: 109, 2026-06: 1, 2026-09: 24. Nothing in Jul or Aug 2026. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 588 | `git rev-list --count HEAD` |
| Authors | skyoxu 385 (338 + 47 under two emails); `codex-bot <codex@example.com>` 177 (a Codex agent identity, 154 of them in Nov 2025); Weiruan 22 (template initialisation, Nov 2025); github-actions[bot] 4 (knowledge-catalog publication PRs) | `git shortlog -sne HEAD` |
| Model-written signals | 67 commits carry `Co-Authored-By: Claude` (70 trailer lines), 16 carry `Co-authored-by: codex-bot`, 177 are authored by codex-bot. The union is 259/588 (44.0%). Claude-trailered commits cluster in 2026-04 (43) and 2026-05 (22). The other skyoxu commits have no trailer. Many use an auto-generated body ("- Changes: … - Rationale: (please amend this commit message to explain why)", e.g. the Task 19.1 commit). Missing trailers do not prove human authorship. | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk over `%an` + trailers |
| Repository's own statement | `CLAUDE.md` §0: "Implementation & Quality: Claude Code is primary; SuperClaude automates commits/changelogs/reviews". The workflow assumes LLM generation of tests, acceptance refs and reviews (`workflow.md` §9 "Best Default" steps 4 and 7). | `CLAUDE.md@704880b`, `workflow.md@704880b` |
| Size at HEAD | 2,625 tracked files. Python 141,234 lines (all under `scripts/`); C# 58,977 (of which `Game.Core` 11,774); GDScript 56,925; product code `Game.Core` + `Game.Godot` (cs/gd) about 29,900; tests (`Game.Core.Tests`, `Tests.Godot/tests`) 59,404; Markdown 76,925 lines in 572 files; JSON 234,082 lines. | `git ls-files -z -- '*.ext' \| xargs -0 cat \| wc -l` |
| Team | One owner (skyoxu) plus agent identities. No outside contributors, no PR reviews, no issues. | shortlog; PR metadata |

Verdict:
- Large: yes. The harness is about 141k Python lines against a product of about 30k lines.
- Long-lived: borderline. The span is 10.5 months, but product development ran Feb–May 2026 only. Sept 2026 brought only harness syncs, and there have been no commits since 2026-09-23.
- Mostly model-written: plausible but proven only for 44%.
- Tiny team: yes (one person).

It falls short mainly on "long-lived" and on provable model authorship. The scout's "about 590 commits over 7 months" matches the commit count, but the calendar span is about 10.5 months, with 9 active months. It is studied here as a direct, dense example of intent-to-acceptance tracking.

## What the project is

- Game: day/night survival with castle HP, waves, economy, buildings, barracks, tech, rewards and a BattleMap UI (`README.md@704880b`; task titles in `.taskmaster/tasks/tasks.json@704880b`, 70 tasks).
- Layers, per `AGENTS.md@704880b` "架构与契约规则" and `docs/agents/16-directory-responsibilities.md`:
  - `Game.Core/**`: pure C# domain logic.
  - `Game.Core/Contracts/**`: contract source of truth (SSoT), "BCL-only".
  - `Game.Godot/**`: engine adapters, scenes and GDScript.
  - Tests: `Game.Core.Tests/**` (xUnit) and `Tests.Godot/**` (GdUnit4).
- Architecture docs:
  - arc42-style Base chapters in `docs/architecture/base/` (CH01–CH12).
  - One feature "overlay" family in `docs/architecture/overlays/PRD-lastking-T2/08/`.
  - 34 ADRs in `docs/adr/`.
- Lineage. The repository began as a copy of a reusable "Godot + C# template":
  - `ADR-0024-template-lineage-and-naming.md` still says "本仓库：作为'上游模板（Upstream Template）'".
  - `docs/migration/MIGRATION_INDEX.md` describes a "LegacyProject → lastking" stack migration (Phase 1–22 docs).
  - It is one of a family of sibling repositories by the same owner: `skyoxu/godotgame` (template), `skyoxu/newrouge`, `skyoxu/sanguo`, `skyoxu/ji-mu-yun` and others.
  - Most of the harness is authored upstream (godotgame, later newrouge) and synced in ("sync: 对齐 godotgame PR#64" #27; "sync: align reusable newrouge … through #227" #115).
- Harness entrypoints: `scripts/python/dev_cli.py` (1,025 lines), with 201 files in `scripts/python` and 131 in `scripts/sc`. `workflow.md` (1,580 lines) defines "Chapters" 2–7:
  - bootstrap;
  - task-triplet generation;
  - overlays/contracts;
  - semantics stabilisation;
  - the single-task daily loop (TDD + review pipeline);
  - UI wiring closure.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Agent router | `AGENTS.md` | Routing table, non-negotiables, authority list, recovery signals | 130 lines | 2025-11-09 `7cea59c` | 2026-09-23 `704880b` | skyoxu + agents; reshaped by upstream syncs | yes (19 commits) |
| Claude file | `CLAUDE.md` | Template-era guidance (Chinese comms, Windows, no emoji, "完整实现，禁止MVP/占位/TODO", BMAD/Taskmaster/SuperClaude/Serena/Zen stack) | 689 lines | 2025-11-06 `a614e0e` | 2026-02-08 `5820e34` | template author | no (stale; points to missing files) |
| Agents docs | `docs/agents/00-index.md` … `16-directory-responsibilities.md` | Content moved out of AGENTS.md on 2026-03-26 | 17 files, 888 lines | 2026-03-26 `43bad55` | 2026-09-23 | upstream sync | yes |
| Workflow | `workflow.md` (+ `workflow.example.md`) | Normative Chapter 2–7 procedure | 1,580 lines (+298) | 2026-03-26 `c48af8f` | 2026-09-23 | upstream sync, localised | yes (18 commits; grew from 494 to 1,632) |
| Chapter skills | `.agents/skills/workflow-chapter{2..7}-*/SKILL.md`, `maintain-knowledge-base` | One skill per chapter, with `references/business-repos/{newrouge,sanguo}.md` "Generated by `update_workflow_chapter_skills.py`. Do not edit by hand." | 7 skills, 75–117 lines each | 2026-04-28 / 2026-09 | 2026-09-23 | generated + synced | yes |
| Claude subagents/commands | `.claude/agents/{adr-compliance-checker,performance-slo-validator}.md`, `.claude/commands/*.md` | Template-era subagents and slash commands | 8 files, 2,340 lines | 2025-12-12 | 2026-03-27 | template | no |
| Delivery profile | `DELIVERY_PROFILE.md`, `scripts/sc/config/delivery_profiles.json` | One strictness switch (`playable-ea` / `fast-ship` / `standard`) driving every gate and LLM threshold | 283 lines | 2026-03-26 | 2026-09-23 | upstream | yes |
| PRD / design intent | `.taskmaster/docs/prd.txt` (3,149 lines), `docs/prd/PRD-LASTKING-v1.2-*.md` (6 files), `_bmad-output/{gdd,epics,game-architecture}.md` | Locked v1.2 PRD; BMAD-generated GDD and epics | 2,482 lines in `docs/prd`; 6,377 in `_bmad-output` | 2026-02-12 `521f0bb` | prd 2026-02-12; bmad-output 2026-05-05 | LLM (BMAD) + owner | frozen since Feb (PRD) |
| PRD execution checklist | `docs/prd/PRD-LASTKING-v1.2-EXEC-CHECKLIST.md` | Checkbox gate "convert locked design rules into deterministic implementation tasks" | 146 lines, 41 `[ ]`, 0 `[x]` | 2026-02-12 | 2026-02-12 | LLM/owner | no (never ticked) |
| GDD / UI specs | `docs/gdd/` | UI GDD flow, BattleMap specs, combat-loop GDD, task-candidate docs, audits | 24 files, 3,920 lines | 2026-04-20 | 2026-05-23 | "Owner: codex" in front-matter | dormant since May |
| Task triplet | `.taskmaster/tasks/tasks.json` (master), `tasks_back.json`, `tasks_gameplay.json` (views) | Single task-state authority; views carry `acceptance` (each with `Refs:`), `test_refs`, `adr_refs`, `chapter_refs`, `overlay_refs`, `contractRefs`, `semantic_review_tier` | 70 tasks each; views about 290 KB; master 272 KB | 2026-02-12 `521f0bb` | 2026-05-23 `35bbc0a` | scripts + LLM | views 103 commits each; master 30 |
| Obligation freeze baselines | `.taskmaster/config/obligations-freeze-*.json`, `scripts/sc/llm_extract_task_obligations.py` + 13 `_obligations_*` modules | LLM extracts falsifiable obligations from task text and checks each against acceptance; 3-run majority "jitter" runs frozen into an immutable baseline | 6 JSON files; baseline covers tasks 1–40 | extractor 2026-01-06 `3b9bac1`; baselines 2026-02-19 to 21 | baseline pointer 2026-02-21; extractor 2026-04-13 | scripts | baseline not refreshed for tasks 41–70; heavy toolchain now "默认不要跑" |
| Overlay acceptance checklist | `docs/architecture/overlays/PRD-lastking-T2/08/ACCEPTANCE_CHECKLIST.md` | Check IDs AC-001..AC-005 with pass/fail/evidence columns, plus per-task-range acceptance rules (T41–T46, T47–T53) | 80 lines | 2026-02-12 `44ba7a8` | 2026-05-01 `b0bd46b` | agent | partly |
| Overlay index + drift baseline | `docs/architecture/overlays/PRD-lastking-T2/08/_index.md` | Holds a `TASK_BASELINE` JSON block with sha256/bytes of the three task files; a gate fails when they differ | 72 lines | 2026-02-12 | 2026-05-23 | scripts | 83 commits; the most-touched file by `fix` commits (35) |
| Decision logs | `decision-logs/` + `README.md`/`TEMPLATE.md` | Durable decisions with Branch/Git Head/Why now/Recovery impact/Validation/Supersedes | 117 files (104 are `*residual*`) | 2026-03-26 | 2026-09-19 | mostly script scaffold (`_recovery_doc_scaffold.py`) | policy changed 2026-09-23 |
| Execution plans | `execution-plans/` + README/TEMPLATE | Durable progress: Goal/Current step/Stop-loss/Next action/Recovery command/Exit criteria | 174 files (incl. README and TEMPLATE); 161 are `Status: active`; 100 are `*residual-followup*` | 2026-03-26 | 2026-09-19 | mostly script scaffold | same |
| Tech-debt register | `docs/technical-debt.md` | Auto-managed block for deferrable P2–P4 review findings | 16 lines, empty auto block | 2026-03-26 `43bad55` | 2026-03-26 (1 commit) | `run_review_pipeline.py` / `chapter6_route.py` | named as the residual sink only from 2026-09-23 |
| Capability status | `docs/PROJECT_CAPABILITIES_STATUS.md` | Implemented / Backlog / NotImplemented per template capability | 270 lines | 2025-11-20 | 2026-03-26 | template agent | no |
| Phase backlogs | `docs/migration/Phase-*-Backlog.md` | Deferred template capabilities (Sentry, perf, release…) | 10 backlog files | 2025-11 | various | template agent | no |
| Intent audits | `docs/gdd/t1-t46-m1-wiring-audit.md`, `docs/gdd/bmad-epic-task-alignment.md` | Epic-level and task-level "runtime judgement" tables | 134 and 82 lines | 2026-04-29/30 | 2026-05-23 | "Owner: codex" | one-off |
| Project Health | `docs/workflows/project-health-dashboard.md`, `scripts/python/project_health_*.py`, `serve_project_health.py` | Locally generated `logs/ci/project-health/latest.html` with active-task cards, recommended actions, stop-loss fields; `/knowledge/` page added Sept | doc 161 lines | 2026-03-25 | 2026-09-12 | upstream | yes (output is gitignored: `.gitignore` lines 40/97 `logs/`) |
| Knowledge control plane | `knowledge/**`, ADR-0035 | Hash-bound catalogs/indexes so agents locate authority; bot republishes on main | 49 files, 203k lines (JSON) | 2026-09-12 | 2026-09-22 | github-actions + scripts | yes (bot PRs #104–#116) |
| Semantic topology | `docs/planning/semantic-topology/**`, ADR-0038 | Planned GDD-to-delivery trace graph (Source Blocks, Semantic Requirements, edges to Task/Acceptance/Test) | README + 6 schemas, no data | 2026-09-22 | 2026-09-22 | upstream sync | not yet populated |
| MVG integration | `docs/workflows/mvg-integration-acceptance.md`, `docs/testing/mvg/battlemap-pilot.json`, `.github/workflows/mvg-integration.yml` | Cross-task "minimum viable game" flow manifests with producer/consumer/owner tasks | — | 2026-09-18/19 | 2026-09-23 | upstream sync | new |
| Cross-repo reconciliation | `docs/migration/reconciliation/` (43 files), `check_cross_repo_migration.py` (in hard gate) | Classifies every upstream changed file (`copy_exact`, `adapt_target_native`, `business_only_drop`…) | 6,957 lines | 2026-09-19 | 2026-09-23 | agent | yes |
| CI | `.github/workflows/*.yml` (8 files) | `ci-windows.yml` runs `run_gate_bundle.py --mode hard` over the task views, the acceptance check for the task id, dotnet/GdUnit; plus quality-gate, release, export, smoke, MVG, knowledge-publish | 1,391 lines | 2025-11-09 | 2026-09-19 | template + agents | yes (80 commits) |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Task IDs (NG/GM), ADR refs, C4 components, contracts/tests/Sentry checklists | 72 lines | 2025-12-07 | 2025-12-07 | template | unchanged; real PR bodies follow a lighter variant |
| Root leftovers | `mcpuse.md`, `tmp_review_security.md`, `.superclaude/commit-template.txt`, `.claude/mcp.json`, `docs/prdneed1.md`, `docs/prdneed2.md` | Old tool notes and scratch | small | 2025-11 to 2026-05 | never updated | — | no |

## How work flows

How work is sized:
- Intent enters as the PRD (`.taskmaster/docs/prd.txt`, PRD v1.2 "LOCKED" docs) and, later, as GDD/UI specs written per feature area (`docs/gdd/battle-map-*.md`, `combat-loop-gdd.md`).
- Tasks are batches of a few to sixteen (T1–T40 Feb 2026; T41–T46 Chapter 7 UI wiring Apr 22; T47–T53 combat loop May 1; T54–T70 BattleMap May 5).
- Each view task has 7 to 28 acceptance items (1,090 in `tasks_back.json`, all containing `Refs:`). The master has 0–5 subtasks (79 total).
- Every task is tier `semantic_review_tier: "full"` (70/70). Measured with `jq` over `.taskmaster/tasks/*.json@704880b`.

How work is handed out:
- One task per branch (`task/T14`, `task/T55`…) and roughly one PR per task. Of 116 PRs, 79 have titles starting "Task" (`gh-axi pr list | grep -c`); several tasks have two PRs (#22/#23 for T14, #25/#26 for T16, #40/#41 for T27, #57/#64 for T41).
- There are no issues and no GitHub review.
- Sampled PRs (#1, #23, #35, #63, #98, #115) all have `comments=0 review_comments=0`, and PRs merge within 7 minutes to 5 hours of opening. Example: #63 has 278 files, +44,442 lines, opened 04:25 and merged 08:49 on 2026-04-28.

How work is done (Chapter 6 loop, `workflow.md` §6, §9 "Best Default"):
1. `resume-task`
2. `check_tdd_execution_plan.py`
3. `llm_generate_tests_from_acceptance_refs.py --tdd-stage red-first`
4. green
5. refactor
6. `run_review_pipeline.py` (sc-test, sc-acceptance-check, sc-llm-review with reviewer agents such as `review-code-reviewer`, `review-security-auditor`, `review-semantic-equivalence-auditor`), then `agent_to_agent_review.py` writes a `block` / `needs-fix` / `pass` verdict (`docs/agents/07-agent-to-agent-review.md`)
7. `llm_review_needs_fix_fast.py` only when Needs Fix
8. `run-local-hard-checks` before commit

Stop-loss and rerun:
- Stop-loss signals (`rerun_guard`, `llm_retry_stop_loss`, `sc_test_retry_stop_loss`, `waste_signals`) are listed in `AGENTS.md`. Together with `chapter6-route --recommendation-only`, they decide whether to rerun, narrow, or "record residual".

### Unit of work 1: Task 14, "Implement Economy and Tax System for Residences"

1. Intent. PRD v1.2 economy rules (`docs/prd/PRD-LASTKING-v1.2-EXEC-CHECKLIST.md` §4 "Economy and Queue Gate", unticked). Master task 14 `details` begins "Story: BACKLOG-LASTKING-M1 / ADR Refs: ADR-0021; ADR-0022; ADR-0018 / Chapters: CH05; CH06…" (`.taskmaster/tasks/tasks.json@704880b`).
2. Plan. `execution-plans/2026-04-06-task-14-chapter6-daily-loop.md`: "Current step: 6.9 completed, ready for commit/PR handoff"; "Exit criteria: review pipeline ok, needs-fix-fast clean, local hard checks ok".
3. Decision. `decision-logs/2026-04-06-task-14-chapter6-tradeoffs.md`: "Why now: T14 had repeated long-running loops… Decision: Keep 6.7 on playable-ea with targeted LLM timeout; run 6.8 only when needed; enforce 6.9 repo hard checks before commit."
4. Work and review. Branch `task/T14`. The harness itself was changed on the same branch (`3232f7e` 2026-04-08 "feat(t14): harden chapter6 recovery pipeline and review surfaces").
5. Merge. PR https://github.com/skyoxu/lastking/pull/22 (8 commits, merged 2026-04-09T09:14Z), then https://github.com/skyoxu/lastking/pull/23 (12 commits, merged 2026-04-09T17:23Z). Neither had review comments. The PR #22 body lists 14 test files, ADR/CH refs, overlays, and "Refs: Taskmaster: tasks.json#14, tasks_back.json#NG-0014, tasks_gameplay.json#GM-0114". All 14 test files exist at HEAD (16 path matches for `ResidenceTax|test_residence`).
6. Follow-up. At HEAD the plan is still `Status: active`. Task 14 shows `pending` in all three task files. The master was set `done` in `39de48a` (2026-04-22) and set back to `pending` in `6f70966` (2026-05-11, the Task 63 commit); the views never moved off `pending`.

The work shipped, but the status ledger says it did not.

### Unit of work 2: Task 64, "Implement Pressure State Mapping With Existing Inputs"

1. PR https://github.com/skyoxu/lastking/pull/89 (merged 2026-05-11, "3 passed" checks, no review). The body records:
   - "sc-test: OK";
   - "sc-review-pipeline: pipeline_clean";
   - "needs-fix-fast: status=ok, final reviewer verdicts = OK";
   - "residual recording: 已落盘";
   - refs to `decision-logs/2026-05-11-task-64-chapter6-residual-needs-fix.md` and `execution-plans/2026-05-11-task-64-chapter6-residual-followup.md`.
2. At HEAD:
   - Task 64 is `pending` in the master and both views.
   - The residual plan is `active` with "Scope: No low priority findings were captured."
   - The evidence it points to (`logs/ci/2026-05-11/...`) is gitignored and not in the repository.

## Findings by problem

### P1 Cannot tell what is done

What they do:
- Status lives in the task triplet (`AGENTS.md` "权威来源": "Taskmaster 三联"). ADR-0038 restates "Taskmaster triplet remains the sole task-state authority".
- Each view task carries `acceptance` items with `Refs:` to test files, and `test_refs`.
- The overlay `ACCEPTANCE_CHECKLIST.md` lists pass/fail criteria and the commands that prove them.
- A local Project Health page shows active-task cards and recommended actions (`docs/workflows/project-health-dashboard.md`).
- `resume-task --recommendation-only` prints a compact status for one task.
- Two one-off audits give an epic-level judgement table (`docs/gdd/bmad-epic-task-alignment.md` §3: Epic 1 "basically implemented"… Epic 5 "partially implemented").

Evidence that it does not work at HEAD. The three task files disagree:
- Master: `done=48, pending=22`. Views: `done=21, pending=49`.
- 27 tasks are `done` in the master and `pending` in the views (5, 6, 8, 9, 10, 15, 18, 19, 22–40). Command: `jq` comparison over `.taskmaster/tasks/*.json@704880b`.

How the drift arose:
- `39de48a` (2026-04-22, "chore: finalize chapter 7 routing artifacts") flipped the master to `done=40` for all 40 tasks, while the views stayed at `done=6`.
- `6f70966` (2026-05-11, a Claude-co-authored Task 63 commit, body "Rationale: Close Task 63 fast-ship Chapter 6 loop…") rewrote `tasks.json` from 217,712 to 270,474 bytes. It reset tasks 12, 13, 14, 16, 17, 20 and 21 from `done` to `pending`, and dropped `adrRefs`/`archRefs`/`subtasks` from 11 master tasks (1, 2, 3, 11, 12, 13, 14, 16, 17, 20, 21). Measured by diffing `jq` output between `90dc6feb` and `6f709662`.

The "pending" tasks were merged:
- Merged PRs exist for tasks 12 (#19), 13 (#20), 14 (#22/#23), 16 (#25/#26), 17 (#28), 20 (#29) and 21 (#33).
- Tasks 55–66 and 68–70 all have merged PRs (#80–#95) but are `pending` everywhere.

Consequence downstream: `docs/workflows/mvg-integration-acceptance.md@704880b` says the BattleMap pilot "因 Task 12 仍为 `pending`，明确记录 `blocking_task_ids: [12]`". The stale status now blocks a "critical/full" integration claim.

Cost: the overlay drift-baseline gate (P8) produced 38 commits whose subject is only "refresh overlay task (drift) baseline" (`git log -i --grep=baseline | grep -iE 'overlay|drift'`), yet the gate checks only hashes, not cross-file status agreement.

Where it breaks:
- Per-task gates (`validate_task_test_refs.py`, called from `scripts/sc/_acceptance_steps.py:137`) run only when a task is closed.
- Nothing re-checks closed tasks, and the master/view status agreement is not enforced in the hard gate (Inferred from the gate list in `scripts/python/run_gate_bundle.py@704880b` lines 150–372, which has no status-agreement step).

Problem visible in repository: yes, strongly.

### P2 A fix keeps coming back

What they do:
- Stop-loss signals in `AGENTS.md` and `workflow.md` §8 stop repeated reruns of the same failing family.
- "Fix-through" and P1 floor rules decide which findings must be fixed.
- `workflow.md` 6.x guardrails (2026-09-23) require "Automated RED must be causal".

Evidence of recurrence:
- Most-touched files under `fix` commits: `_index.md` 35, `HUD.cs` 8, `BattleMapScreen.gd` 7, the task views 7 each, `windows-quality-gate.yml` 7 (`git log -i -E --grep='^fix' --name-only`).
- The BattleMap and HUD area was reworked repeatedly. T9 "basic UI" was done, then T41–T46 "Wire UI" (Apr), T54 "Battle Map Screen…", and T55–T70 "Replace Prototype Summary Text…", "Reduce BattleMapScreen.gd To A Coordinator" (May). Then come `9c948f0` 2026-06-18 "Fix battlemap build placement hang" and `83d960f` 2026-05-17 "Fix follow-up Godot test regressions".
- Decision logs record same-family loops: `decision-logs/2026-05-06-task-55-chapter6-residual-after-repeated-review-needs-fix-family.md` ("Three consecutive runs stayed in review-needs-fix…") and `2026-05-14-task-70-stop-loss-repeated-needs-fix.md`.

Cost: Task 22 has 3 residual decision logs and Task 24 has 5 (`ls decision-logs | grep task-24`).

Problem visible: yes. These are review loops rather than product regressions; the product-level regressions are inferred from the BattleMap rework only.

### P3 Deferred things vanish

What they do. The mechanism changed twice:
1. Template era: `docs/migration/Phase-*-Backlog.md` and `docs/PROJECT_CAPABILITIES_STATUS.md` (Implemented/Backlog/NotImplemented).
2. From 2026-04-11 (`f2f0037`), `AGENTS.md`: "若存在未修复 `Needs Fix`，必须先记录到 `decision-logs/**`，并在 `execution-plans/**` 写明后续修复入口与证据路径". `scripts/python/_recovery_doc_scaffold.py` `record_chapter6_residual_followup` generates the pair automatically.
3. From 2026-09-23 (`704880b`): "允许延期的 findings 进入 `docs/technical-debt.md`。只有真实政策/权威/不可逆决定才写 Decision Log".

Evidence:
- The April–May rule created 104 residual decision logs and 100 residual follow-up plans.
- 95 of the 104 logs and 95 of the plans contain "No low priority findings were captured." That is the default string from `scripts/python/chapter6_route.py:216` when the findings list is empty.
- The deferred item therefore records that something was deferred without saying what. The real content sits in `logs/ci/...`, which `.gitignore` excludes; only `logs/ci/2026-05-02/mcp-push-probe.txt` is tracked.
- 161 of 174 execution plans remain `Status: active`, including 98 of the 100 residual follow-ups (one is `done`, one `blocked`) (`grep -m1 '^- Status:'`).
- `docs/technical-debt.md`, the designated sink, has an empty auto block and one commit (2026-03-26).
- The obligations freeze baseline covers tasks 1–40 only and was never re-promoted after T41–T70 were added (`.taskmaster/config/obligations-freeze-whitelist.baseline.current.json@704880b`, `promoted_at 2026-02-21`).
- The PRD execution checklist has 41 unticked boxes and was never updated.

Cost: about 200 generated markdown files in two months. Inferred: noise that the new routing rule ("不要用'目录中最新 plan/decision'猜测当前任务") had to defend against.

Problem visible: yes. The fix (technical-debt-only residuals) landed in the last commit and is not yet exercised by any task.

### P4 The instructions keep growing

What they do:
- `AGENTS.md` was cut from 645 to 78 lines on 2026-03-26 (`43bad55`), with content moved to 16 `docs/agents/*.md` files, `DELIVERY_PROFILE.md`, `docs/workflows/*` and others.
- `docs/agents/11-agents-construction-principles.md` states the rule: "This document explains how `AGENTS.md` is built and how to extend it without recreating the old 600-line monolith"; "Keep `AGENTS.md` below the threshold where a fresh session can no longer scan it quickly."

Evidence:
- After the cut, `AGENTS.md` regrew 78 → 130 lines in six months (see the table under "Instruction files in detail").
- `workflow.md` grew 494 → 1,632 → 1,580 lines.
- `docs/workflows/` now holds 81 files and 14,629 lines; `script-entrypoints-index.md` alone is 1,707 lines.
- `CLAUDE.md` (689 lines) was never cut and was last touched 2026-02-08.

Cost: instruction weight moved rather than shrank. An agent following the Chapter 6 route reads `AGENTS.md`, the relevant `workflow.md` section (§6 alone runs from line 713 to 1,317) and a skill.

Problem visible: yes. Root file kept small; the total grew.

### P5 Cannot tell which part a change belongs to

What they do:
- Layer rules in `AGENTS.md`.
- Each view task carries a `layer` field (e.g. `"layer": "ci"` for NG-0001) and `owner`.
- `check-directory-boundaries` (Project Health) enforces "Game.Core/Contracts staying free of Godot.*" and "docs/architecture/base/ staying free of PRD-* leakage".
- Commit subjects carry the touched areas, e.g. "chore(core,godot,repo,tests): update core,godot,repo,tests" (50 such generic subjects, counting 14 whose subject starts with a byte-order mark).

Spot check:
- `grep -rln 'using Godot\|Godot\.' Game.Core --include=*.cs` returns nothing, consistent with BCL-only.
- `grep 'PRD-' docs/architecture/base/*.md` (excluding encoding fixtures) returns nothing.

Cost: the 50 generic "update core,docs,…" subjects say where, not why.

Problem visible: little; the layer rule holds at HEAD.

### P6 Decisions do not persist

What they do:
- 34 ADRs in `docs/adr/`, with `ADR_INDEX_GODOT.md`. `AGENTS.md` says "若阈值、契约、安全口径、发布策略改变，必须新增或 supersede ADR".
- Decision logs with Supersedes/Superseded-by fields (`decision-logs/README.md`).
- Game-rule ADRs were added for gameplay choices (ADR-0031 path blocking, ADR-0032 wave budget channels, ADR-0033 reward pool, 2026-02-12).
- Workflow decisions live in upstream PRs and arrive by sync.

Evidence of weak persistence:
- `docs/architecture/ADR_INDEX_GODOT.md@704880b` lists 18 of the 34 ADRs and omits ADR-0031/0032/0033/0038, although ADR-0032 is cited by 20 view tasks.
- ADR-0021 and ADR-0022 are still `Status: Proposed` but are cited by 42 and 44 view tasks respectively (`jq -r '.[].adr_refs[]' | sort | uniq -c`).
- ADR numbers 0013, 0014, 0034 and 0036 are missing. Inferred: numbering kept in step with upstream.
- The decision-log channel was 89% auto-generated stop-loss records (104/117), which buried the 11 substantive logs.

Problem visible: yes (index drift; Proposed ADRs used as authority).

### P7 The product drifts from the intent

What they do. This repository's central practice is a chain from intent to obligations to acceptance:
- The PRD is "LOCKED".
- Tasks carry `acceptance` items each with `Refs:` to tests.
- An LLM extracts "falsifiable / auditable" obligations from task text and marks each `covered` against acceptance (`scripts/sc/_obligations_guard.py@704880b` lines 275–318: "If ANY obligation is not covered => status must be 'fail'").
- 3-run majority baselines are frozen.
- The overlay checklist ties tasks to ADRs.
- `docs/gdd/bmad-epic-task-alignment.md` judges epics against runtime.
- ADR-0038 plans a GDD→delivery topology because "Direct GDD → Task compression makes omissions difficult to distinguish from intentionally deferred or globally owned constraints."

Evidence of drift anyway:
- The UI built by T9 and T41–T46 ("T41-T46 can be treated as complete", `t1-t46-m1-wiring-audit.md` §8, 2026-04-30) was followed five days later by 18 battle-map, combat-feedback and outcome UI GDD/spec documents and 16 new tasks T55–T70 for a "BattleMapScreen redesign and migration effort" (`docs/gdd/battlemapscreen-epics.md`, `e6d1e6a` 2026-05-05). Inferred: what passed acceptance did not match what the owner wanted to see on screen.
- The obligation check covers task text against acceptance. It does not cover PRD against task. That gap is acknowledged in ADR-0038 (2026-09-20) and is still unfilled (topology schemas only, no data).

Problem visible: yes (rework wave).

### P8 Documents drift from the code

What they do:
- Many deterministic doc gates in the hard bundle: `docs_utf8_integrity`, `overlay_task_drift`, `task_contract_refs_gate`, `validate_contracts`, `validate_recovery_docs`, `contract_interface_docs`, `check_gate_bundle_consistency`, `check_workflow_gate_enforcement` (`scripts/python/run_gate_bundle.py@704880b`).
- `guard_archived_overlays.py`.
- `knowledge/**` hash-binds catalog entries to source bytes (ADR-0035).

Drift found at HEAD by spot checks:
- 7 `test_refs` paths in the task views do not exist (`comm -23` of all `test_refs` against `git ls-tree`). `Tests.Godot/tests/UI/test_hud_config_audit_surfaces.gd` is cited by `done` tasks T46 and T53 and by the audit `t1-t46-m1-wiring-audit.md` front matter. It was deleted in `fe30f23` (2026-05-19, "Prune stale HUD feedback-layer test surfaces").
- `decision-logs/2026-05-01-t47-t53-chapter4-overlay-and-contract-delta-governance.md` cites four ADR files that never existed in this repository's history: `ADR-0010-delivery-profile-security-baseline.md`, `ADR-0011-overlay-execution-governance-and-task-triplet-linkage.md`, `ADR-0019-run-protocol-recovery-order-and-stop-loss.md`, `ADR-0025-recovery-docs-and-run-evidence-governance.md`. Checked with `git log --all --name-only | grep`. Inferred: names hallucinated or imported from another repository.
- `ADR-0038` references `ADR-0036-project-health-investigation.md` (absent).
- `ADR-0024` references `ADR-0018-godot-csharp-tech-stack` (absent).
- `docs/agents/09-quality-gates-and-done.md` maps "Security & Privacy Baseline → … ADR-0031", but ADR-0031 here is path-blocking.
- `CLAUDE.md` points to `architecture_base.index`, `prd_chunks.index`, `shards/flattened-adr.xml`, `shards/flattened-prd.xml` and `tasks/tasks.json`; none exists. It also says "ADRs: 21 files" (34 exist).
- `DELIVERY_PROFILE.md` says "当前模板仓默认档位", and `ADR-0024` calls this repository the upstream template.

Cost: the drift gates are hash-based and so generate churn. The overlay `_index.md` was changed in 83 commits, 38 of which only refresh the baseline. Their subjects include "fix(ci): refresh overlay task-drift baseline for run 25118605136".

Problem visible: yes, in many places.

### P9 Work is badly sized or handed out

What they do:
- Tasks are generated in batches from GDD "task candidates" (`docs/gdd/combat-loop-task-candidates.md`, `ui-gdd-flow.candidates.json`).
- From Sept, a Chapter 3 pipeline: requirement anchors → normalized intents → candidates → enrichment → coverage matrix → triplet patch (`workflow.md` §3.2–3.8; "Do not let an LLM write `.taskmaster/tasks/tasks.json` directly"; "Missing `P0/P1` requirement coverage blocks triplet compilation").
- One branch and PR per task.
- Execution plans exist for cross-session work.

Evidence:
- Tasks are large. Task 1 has 26 acceptance items and 15 test refs.
- Harness changes ride on task branches (`3232f7e` "feat(t14): harden chapter6 recovery pipeline…" on `task/T14`; PR #63 +44,442 lines).
- Duplicate PRs per task (above). PR #54 (Task 40) was closed unmerged, yet the master marks Task 40 `done`.
- The Chapter 3 pipeline arrived on 2026-09-22 (`0140473`), after all 70 tasks existed, so it has not been exercised here.

Problem visible: partly.

### P10 Cannot trust the output

What they do:
- No human or GitHub review at all.
- Trust rests on:
  - deterministic gates (gate bundle, acceptance check with `--require-headless-e2e` in CI);
  - LLM reviewer agents with severities P0–P4 and a "P1 must-fix floor";
  - `agent_to_agent_review.py` verdicts;
  - 3-run majority voting for LLM obligation extraction ("majority_pass_rule: at least 2/3 runs verdict=ok", "freeze_invalidation: acceptance_changed, master_details_changed, tooling_or_prompt_changed");
  - "causal RED" rules (`workflow.md` 6.x).
- `docs/agents/01-session-recovery.md` "What To Trust First" ranks decision logs, plans, `summary.json`, `latest.json`, `repair-guide`, `agent-review`.

Evidence: the gates did not catch the status rewrite in `6f70966`, the deleted test still referenced by done tasks, or the fabricated ADR filenames above.

Cost:
- 141k lines of Python harness against about 30k lines of product.
- LLM reviewer time is the explicit cost the stop-loss machinery was built to cut ("Prevents repeated compute waste", Task 70 log).

Problem visible: yes.

### P11 Overwhelm over time

What they do:
- "Recovery First" (`README.md`): `resume-task`, then `inspect-run`, then `chapter6-route`.
- Machine-readable sidecars (`latest.json`, `active-task`, `run-events.jsonl`).
- The Project Health dashboard.
- Since 2026-09-23, task-scoped routing instead of a 14-document preload list. The removed `AGENTS.md` list included "12. `execution-plans/` 最新文件 / 13. `decision-logs/` 最新文件".

Evidence of overwhelm:
- Product commits stop after 2026-05-23, apart from one fix on 2026-06-18.
- Sept 2026 work is harness sync and alignment; the only Game.Godot changes come with #99 "close workflow, knowledge and impact alignment gaps" (`214cb8f`) (259 of 536 file-change entries since 2026-06-01 are under `scripts/`, 24 under `Game.Godot`, per `git log --since=2026-06-01 --name-only`; PR #115 states "branch diff: 0 changes under Game.Core / Game.Godot / … / .taskmaster").
- The status ledger, plans and decision logs are left inconsistent (P1, P3).

Inferred: maintaining the harness, and syncing it from upstream, displaced product work.

Problem visible: yes.

### P12 Document sprawl

What they do:
- Index files: `docs/PROJECT_DOCUMENTATION_INDEX.md`, `docs/agents/00-index.md`, `docs/workflows/script-entrypoints-index.md`, `docs/workflows/stable-public-entrypoints.md`.
- The knowledge catalog (ADR-0035), so agents can locate authority "without blind repository scans".

Evidence:
- 572 markdown files at HEAD.
- Markdown files added per month: 2025-11: 160; 2026-02: 616 (mostly the BMAD toolkit); 2026-04: 423 (246 BMAD skills plus residual plans and logs).
- `docs/gdd` has 24 overlapping UI spec files written in 3 weeks.
- `_bmad-output` keeps translation audit files (`zh-translation-audit*.txt`, `mojibake-repair-samples.txt`).
- Root scratch (`tmp_review_security.md`).

Problem visible: yes.

### Other: Template/upstream lineage drift

- Most of the management system is authored in sibling repositories (`skyoxu/godotgame`, then `skyoxu/newrouge`) and copied in.
- A reconciliation hard gate (`check_cross_repo_migration.py --require-manifests`) classifies every upstream file.
- PR #115 had to repair "target-native merge regressions" after the sync: "restore missing `subprocess` import…", "remove two obsolete target assertions that contradicted the upstream v2 direct recommendation contract".
- Template self-descriptions persist in business docs (`ADR-0024`, `DELIVERY_PROFILE.md`, `docs/PROJECT_CAPABILITIES_STATUS.md` "Godot+C# 模板版").

No evidence found for: none of P1–P12 is without evidence.

## Intent and status: the hypothesis

The repository does write down high-level wishes and decisions, check the product against them, and produce checklists. It does so at three levels.

1. PRD to task to acceptance to test, at the most granular level. This works best.
   - `PRD-LASTKING-v1.2-LOCKED-SUMMARY.md` and the master task `details`/`testStrategy` are the intent.
   - `tasks_back.json` / `tasks_gameplay.json` carry `acceptance` statements, each ending in `Refs: <test path>` (1,090 in the back view; 0 without `Refs:`).
   - `llm_extract_task_obligations.py` (since 2026-01-06) asks a model to list "one falsifiable obligation" per requirement, each with a verbatim `source_excerpt`, and to mark it `covered` only when "an acceptance item clearly implies it"; uncovered means `fail`.
   - Because model verdicts jittered, they ran each task three times (`run_obligations_jitter_batch5x3.py`), took a 2/3 majority, and froze the result as an immutable, sha256-pointed baseline (`obligations-freeze-whitelist-2026-02-21-r1.json`; `stable_ok` 38 tasks, `jitter_ok_majority` [2, 12]). The baseline is invalidated by "acceptance_changed / master_details_changed / tooling_or_prompt_changed".
   - At HEAD `workflow.md` §8 says "默认不要跑重型 obligations freeze toolchain" and §5.1.4 warns against adding more stop-loss complexity. The freeze is now an optional batch-instability tool. Per-task obligation checking continues inside the light lane and gate bundle (`llm_obligations_self_check`).
2. Overlay acceptance checklist. `ACCEPTANCE_CHECKLIST.md` gives table rows (Check ID, Pass Criterion, Fail Condition, Evidence) that are mostly about document and link integrity (AC-001..005), plus prose acceptance rules per task range (T41–T46, T47–T53) written as intent constraints, e.g. "`T53` 的验收必须证明玩家可以在战后直接读到结果、损耗和下一步建议". It has no status column.
3. Epic and runtime judgement, written ad hoc.
   - `bmad-epic-task-alignment.md` and `t1-t46-m1-wiring-audit.md` (both 2026-04-30, "Owner: codex") give the closest match to "where things stand against the wishes": an Epic/Theme/Current Judgment table and a Task/Status/Runtime Judgment table.
   - They were written once and not refreshed. Five days later the BattleMap redesign showed the owner's intent was not met.
   - The earlier `PRD-LASTKING-v1.2-EXEC-CHECKLIST.md` (41 checkboxes) was never ticked.
   - `PROJECT_CAPABILITIES_STATUS.md` is the template-era equivalent (Implemented/Backlog) and is stale.

How well it worked:
- Per-task traceability is real and mostly intact: 338 of 345 distinct `test_refs` exist.
- The status side failed. The checklist of "where things stand" is the task `status` field, which is inconsistent across files and contradicted by merged PRs (P1).
- The gates verify links and hashes, not truth of status.
- The hypothesis's middle step, "investigate each wish for where the product does or does not fit", was done by an agent writing prose audits. It was not repeatable, and it was outpaced by redesigns.
- The planned fix is ADR-0038's semantic topology (Source Blocks → Semantic Requirements → typed edges to Task/Acceptance/Test, "Capability … has no task status"). Only schemas exist.

## Instruction files in detail

`AGENTS.md` line count per commit:

| Commit | Date | Lines | Note |
| --- | --- | --- | --- |
| 7cea59c | 2025-11-09 | 665 | template CI commit |
| eb5ab06 | 2025-11-16 | 619 | |
| e261291–cd39d89 | 2025-12-08 to 2026-02-22 | 644–645 | 7 commits, renames and profile defaults |
| 43bad55 | 2026-03-26 | 78 | "docs(alignment): sync workflow guides, indexes, and governance docs": −723 lines, +16 `docs/agents/*` files |
| 19b4a7b–8ecc385 | 2026-03-26/27 | 82–84 | recovery routing |
| c694f0e | 2026-03-30 | 89 | |
| 3232f7e | 2026-04-08 | 96 | stop-loss signals |
| f2f0037 | 2026-04-11 | 116 | adds "record Needs Fix in decision-logs" rule and a 12-item preload list (14 items from `bab30cf`) |
| bab30cf | 2026-04-13 | 120 | prototype lane |
| 704880b | 2026-09-23 | 130 | task-route table replaces the preload list; technical-debt-only residuals |

`CLAUDE.md`: 660 (2025-11-06) → 661 → 663 → 689 (2025-12-08) → 690 → 689 (2026-02-08), then frozen. It is not referenced from `AGENTS.md`'s routing table. Both files are read by different tools, so a Claude session gets the stale 689-line file. Inferred from the file roles; the repository does not say how the two are reconciled.

`workflow.md`: 494 (2026-03-26) → 641 (03-31) → 845 (04-04) → 993 (04-06) → 1,034 (04-08) → 1,121 (04-11) → 1,186 (04-13) → 1,299 (04-20) → 1,624 (09-12) → 1,632 (09-19) → 1,580 (09-23).

Structure and layering:
- `AGENTS.md` is a router: project identity, non-negotiables (Chinese with the user, Windows, UTF-8, no emoji, English in code, `logs/**` for evidence), a task-scope table, an authority list, core commands, stop-loss signals, layer and test rules, task-view rules.
- Detail lives in `docs/agents/*` (17 files), `workflow.md`, the chapter skills, and `docs/workflows/*`.
- Skills embed "Business Repo Evidence" generated from sibling repositories' logs.

How it is kept small:
- An explicit construction-principles document (`docs/agents/11-…`) with a "Practical Test": "A new session can find startup, repo map, harness recovery, and quality gates in under a minute."
- What was moved out: security baseline, tests/logs/Test-Refs, quality gates, DoD (map in `docs/agents/09-quality-gates-and-done.md` "Old AGENTS Coverage Map").

Why the total is not small: every harness feature comes with a doc, and upstream syncs bring their docs along.

## What the human reads and what is trusted

- The owner talks to agents in Chinese (`AGENTS.md`: "与用户沟通统一使用中文").
- Only one decision log records an explicit user instruction ("user requested to record first before further edits", `decision-logs/2026-04-05-task-13-p2-deferred-and-recorded.md`).
- There is no GitHub review on any sampled PR, and PRs merge within hours. Inferred: the human reads compact recommendation outputs (`resume-task --recommendation-only`, `chapter6-route`), the Project Health HTML page ("Use this section to spot tasks that should go straight to `needs-fix-fast`"), `agent-review.md`, and PR bodies written by agents.
- Trust is placed in:
  - deterministic gates (`summary.json`; "If `active-task` and `latest.json` disagree, trust the validated producer `latest.json`", `docs/agents/01-session-recovery.md`);
  - majority-voted LLM verdicts;
  - the P1 floor.
- Human-experience evidence was formalised late (2026-09-23): "`passed` human evidence requires both a real evidence file and `human_evidence_revision` binding" (`workflow.md` 6.x).
- `docs/workflows/mvg-integration-acceptance.md`: "MVG 运行结果只证明 manifest 范围内…不授权把 Taskmaster 状态改为 done" (status changes are reserved).

## How practices changed over time

- 2025-11-06: Repository initialised from a "生产级游戏开发模板", with `CLAUDE.md` (660 lines), `.claude/mcp.json`, and the migration Phase docs.
- 2025-11-09: `AGENTS.md` (665 lines) and CI.
- 2025-11-10 to 16: codex-bot does 154 commits of CI/build firefighting.
- 2025-12-07 to 20: PR template, PRD docs, `check_tasks_all_refs.py` / `validate_task_master_triplet.py` (`5aaf44c`), acceptance-check in the quality gate (`ebd60ea`), SuperClaude commit template.
- 2025-12-25: "upgrade task semantics gates" (PR #17).
- 2026-01-06: `llm_extract_task_obligations.py` and `llm_check_subtasks_coverage.py` (`3b9bac1`).
- 2026-01-07: "acceptance semantics methodology" doc.
- 2026-01-13: `.codex/config.toml` MCP config removed (`1000f15`).
- 2026-02-08: Project renamed to lastking.
- 2026-02-12: PRD v1.2 locked; task triplet created with 40 tasks (`521f0bb`); overlay execution and archived-overlay gates (`44ba7a8`); BMAD toolkit synced from newrouge (`93324cb`).
- 2026-02-19 to 21: Obligation jitter runs and freeze baselines r1–r3, then promoted r1.
- 2026-03-04: Unified review pipeline (`bb1a102`); Task 1 done; PR #1.
- 2026-03-26: Big alignment (`43bad55`): AGENTS split, `docs/agents/*`, `decision-logs/`, `execution-plans/`, `DELIVERY_PROFILE.md`, `docs/technical-debt.md`, `workflow.md`, `run-protocol.md`.
- 2026-04-04 to 13: Syncs from godotgame PR58/59/64; Chapter 6 recovery lane (`08b5fb5`); residual scaffolding auto-generated per stop-loss.
- 2026-04-11: `AGENTS.md` rule to record Needs Fix in decision-logs plus execution-plans.
- 2026-04-20 to 28: Chapter 7 UI wiring; T41–T46 generated from `ui-gdd-flow.candidates.json`; 51 BMAD skills added under `.agents/skills` (`4097078`).
- 2026-05-01: BMAD assets pruned (822 files deleted, `b0bd46b`, no reason given).
- 2026-05-05: BattleMap GDD/spec set and T55–T70.
- 2026-05-11: Master task file rewritten with status regressions (`6f70966`).
- 2026-05-23: Last product task commit (T67 done).
- 2026-09-12 to 23: Upstream newrouge evolution synced in eight PRs: Project Health knowledge page, knowledge control plane (ADR-0035) with bot publication PRs, MVG integration (ADR-0037), semantic topology schemas (ADR-0038), Chapter 3 PRD→triplet pipeline, cross-repo reconciliation gate, chapter skills, workflow-v2 (task-scoped routing, single reviewer with lenses, technical-debt-only residuals, causal RED); BMAD config removed (`79b63d4`).

## Tried and abandoned

1. Monolithic `AGENTS.md` (645–665 lines).
   - Introduced 2025-11-09; replaced 2026-03-26 (`43bad55`) by a router plus `docs/agents/*`.
   - Reason, stated in `docs/agents/11-agents-construction-principles.md`: avoid "recreating the old 600-line monolith".
2. Fixed preload list after context reset, including "`execution-plans/` 最新文件" and "`decision-logs/` 最新文件".
   - Introduced 2026-04-11 (`f2f0037`); dropped 2026-09-23 (`704880b`).
   - Replaced by the task-scope routing table and the rule "不要用'目录中最新 plan/decision'猜测当前任务".
   - Reason (from PR #115, upstream newrouge #219): "workflow optimization v2: task-scoped context routing".
3. Residual Needs Fix recorded as a decision log plus an execution plan per task.
   - Introduced 2026-04-11; produced 104 + 100 files, 95 of each with no findings captured.
   - Dropped 2026-09-23 in favour of `docs/technical-debt.md` ("only real policy/authority/irreversible decisions get a Decision Log").
   - The old files remain, still `active`.
4. Heavy obligations freeze toolchain as default.
   - Used Feb 2026 (baselines 2026-02-19/21).
   - Now "默认不要跑重型 obligations freeze toolchain" (`workflow.md` §8, present since `c48af8f` 2026-03-26); reserved for multi-task instability.
   - Baseline never extended to T41–T70.
5. BMAD toolkit and skills.
   - `_bmad/` synced 2026-02-12; 51 `bmad-*` skills added 2026-04-28; both pruned 2026-05-01; BMAD config removed 2026-09-17.
   - Only `_bmad-output/` (generated GDD/epics) remains. No reason given in the commit messages.
6. Template-era tools: SuperClaude commit template (2025-12-15, unchanged since), Serena/Zen MCP (`CLAUDE.md`), and the `.codex/config.toml` MCP config (removed 2026-01-13).
   - `workflow.md` §1.3 demotes Serena to "加速器，不是阻塞器".
7. PRD execution checklist with checkboxes (2026-02-12): never ticked. Replaced in practice by per-task acceptance in the views.
8. Template capability status file and Phase backlogs: stale since 2026-03-26.

## Claims versus evidence

- Claim: "Taskmaster triplet remains the sole task-state authority" (ADR-0038). Evidence: the three files disagree on 27 statuses, and 22 tasks marked pending have merged PRs. Not backed.
- Claim, `AGENTS.md`: "acceptance 条目必须有 `Refs:`，并与 tasks 视图与 overlay 回链一致". Evidence: 1,090/1,090 back-view acceptance items contain `Refs:`. Backed. But 7 referenced test paths are missing, two of them on done tasks.
- Claim: "契约代码必须 BCL-only，不得引用 `Godot.*`". Evidence: no `Godot` reference under `Game.Core`. Backed.
- Claim, `decision-logs/README.md`: decision logs hold "durable decisions". Evidence: 104/117 are auto-generated residual stop-loss records and 95 have no content. Mostly not backed.
- Claim, `docs/technical-debt.md`: "This file is updated by scripts/sc/run_review_pipeline.py". Evidence: never updated since creation. Not backed so far.
- Claim, `CLAUDE.md`: "Single source of truth for how AI tools work together… Keep this file short". Evidence: 689 lines; 5 referenced paths absent. Not backed.
- Claim, ACCEPTANCE_CHECKLIST: "Task 级实现上下文必须包含 `adrRefs` 与 `archRefs`". Evidence: 11 master tasks lack `adrRefs`/`archRefs` since `6f70966`. Not backed.
- Author says (PR #115 body): "branch diff: 0 changes under Game.Core / Game.Godot / … / .taskmaster". Backed by the `git log --since=2026-06-01` file distribution.
- Claim, `ADR_INDEX_GODOT.md` as the architecture entry (`AGENTS.md` table). Evidence: it omits 4 accepted ADRs used by tasks. Partly backed.

## Costs, limits, and what does not transfer

Costs:
- 141k lines of Python harness (4.7 times the product code) and 14.6k lines of workflow docs.
- 38 checksum-refresh commits.
- About 200 generated recovery files in two months.
- A harness maintained in a sibling repository and synced with per-file reconciliation manifests (43 files).
- LLM review runs per task, with stop-loss logic built to contain their cost.

Suits:
- One owner running a family of similar game repositories from one template who wants to reuse a heavily scripted, gate-driven agent loop.
- Windows-only Godot/C#.
- Work cut into PRD-derived tasks with checkable acceptance.
- The per-criterion `Refs:` binding and the "uncovered obligation means fail" model check are transferable ideas, and cheap relative to the rest.

Does not transfer or breaks:
- Status truth. Gates check links and hashes at task close, not the ledger afterwards, so status rots silently.
- Prose intent audits are one-off.
- Machinery copied from upstream brings foreign names and missing files (P8).
- Evidence kept in gitignored `logs/` makes repository-only recovery impossible for anyone without that machine.
- The approach assumes one machine with the sibling repositories side by side ("Template and business repositories are siblings under one parent directory", Chapter 6 skill).

## Notable excerpts

- `AGENTS.md@704880b`: "本文件是 `lastking` 的路由层，不承载大段细节。稳定规则放到 `docs/agents/**`、`docs/workflows/**`、`docs/adr/**`、`docs/architecture/**`。"
- `AGENTS.md@704880b`: "历史日志是证据而不是当前指令。…source 缺失且影响边界判断时 fail closed，不用摘要猜测替代。"
- `scripts/sc/_obligations_guard.py@704880b` (prompt): "Each obligation MUST include source_excerpt copied verbatim from the provided task text; if you cannot cite an excerpt, do NOT include that obligation." / "Be conservative: mark covered ONLY when an acceptance item clearly implies it."
- `.taskmaster/config/obligations-freeze-whitelist.baseline.current.json@704880b`: `"notes": ["This is a draft whitelist baseline, not a permanent gate bypass.", "Any acceptance/content change invalidates the freeze baseline."]`
- `workflow.md@704880b` §3.0: "An LLM may generate or refine task candidates, but it must not directly write the final `tasks.json`."
- `workflow.md@704880b` §5.1.4: "如果一轮全量 5.1 日志里，绝大多数任务都还是 `first_failed_step = extract`…那么不要继续给 5.1 增加新 stop-loss。"
- `docs/adr/ADR-0038-semantic-delivery-topology.md@704880b`: "Direct GDD → Task compression makes omissions difficult to distinguish from intentionally deferred or globally owned constraints."
- `execution-plans/2026-04-20-task-35-chapter6-residual-followup.md` (typical of about 95): "Scope: No low priority findings were captured." / "Current step: Residual Needs Fix recorded; wait for a change that hits the previous reviewer anchors before paying for another 6.8."
- `docs/gdd/bmad-epic-task-alignment.md@704880b`: "Older audit text treated T41-T46 as the major open closure area. That is stale relative to the current repository state."
- Commit `375737c` (2026-04-19), one of 38: "fix(gates): refresh overlay task baseline to resolve drift" (5 lines changed in `_index.md`: sha256/bytes only).

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
| --- | --- | --- | --- | --- |
| Short router `AGENTS.md` with content moved to `docs/agents/*` and a construction-principles document | P4, P12 | 2026-03-26 | in use (regrew 78→130) | `43bad55`; `docs/agents/11-agents-construction-principles.md` |
| Task triplet (master + two views) as task-state authority with cross-file id mapping | P1, P9 | 2026-02-12 | in use, statuses inconsistent | `.taskmaster/tasks/*.json@704880b`; `6f70966` |
| Per-acceptance `Refs:` to tests plus `test_refs`, validated at task close | P1, P7, P10 | 2025-12 to 2026-02 | in use; not re-validated after close | `tasks_back.json`; `scripts/sc/_acceptance_steps.py:137` |
| LLM obligation extraction (falsifiable, verbatim excerpt, uncovered means fail) | P7, P10 | 2026-01-06 | in use (light lane, gate self-check) | `scripts/sc/_obligations_guard.py` |
| 3-run majority jitter plus frozen, hash-pointed obligation baseline with invalidation triggers | P10, P6 | 2026-02-19 | abandoned as default ("默认不要跑") | `.taskmaster/config/obligations-freeze-*`; `workflow.md` §8 |
| Overlay ACCEPTANCE_CHECKLIST with Check ID / Pass / Fail / Evidence and per-task-range rules | P7, P8 | 2026-02-12 | in use, partly stale | `docs/architecture/overlays/PRD-lastking-T2/08/ACCEPTANCE_CHECKLIST.md` |
| Hash-based overlay/task drift baseline gate | P8 | 2026-02/03 | in use; 38 refresh-only commits | `_index.md` `TASK_BASELINE`; `git log --grep baseline` |
| Delivery profile as a single strictness switch | P10, P11 | 2026-03-26 | in use | `DELIVERY_PROFILE.md` |
| Per-task LLM review pipeline with P0–P4 severities, P1 floor, agent-to-agent verdict | P10 | 2026-03-04 | in use (v2: single reviewer with lenses) | `docs/agents/07-agent-to-agent-review.md`; `workflow.md` 6.x |
| Stop-loss signals and recommendation-only recovery commands | P2, P11 | 2026-04-08 | in use | `AGENTS.md`; `README.md` "Recovery First" |
| Residual Needs Fix as decision-log plus execution-plan pair (auto-scaffolded) | P3, P6 | 2026-04-11 | abandoned 2026-09-23 | `_recovery_doc_scaffold.py`; `704880b` |
| Technical-debt register for deferrable P2–P4 findings | P3 | 2026-03-26 (file); 2026-09-23 (as sink) | in use, empty | `docs/technical-debt.md`; `scripts/python/chapter6_route.py` |
| Decision logs and execution plans with recovery fields and a validator | P6, P9, P11 | 2026-03-26 | in use, diluted | `decision-logs/README.md`; `validate_recovery_docs.py` |
| Epic and task runtime-judgement audits written by an agent | P1, P7 | 2026-04-30 | abandoned (one-off) | `docs/gdd/bmad-epic-task-alignment.md`; `t1-t46-m1-wiring-audit.md` |
| PRD execution checklist with checkboxes | P7 | 2026-02-12 | abandoned (never ticked) | `docs/prd/PRD-LASTKING-v1.2-EXEC-CHECKLIST.md` |
| Project Health local dashboard of active-task state | P1, P11 | 2026-03-25 | in use (output gitignored) | `docs/workflows/project-health-dashboard.md` |
| Knowledge control plane (hash-bound catalogs, bot publication) | P12, P8 | 2026-09-12 | in use | ADR-0035; `knowledge/**`; PRs #104–#116 |
| Chapter 3 PRD/GDD→anchors→intents→candidates→coverage matrix→triplet patch | P7, P9 | 2026-09-22 | adopted, not yet exercised | `workflow.md` §3; `0140473` |
| Semantic delivery topology (design-to-delivery trace graph) | P7 | 2026-09-22 | schemas only | ADR-0038 |
| MVG cross-task integration manifests | P2, P7 | 2026-09-19 | pilot | `docs/workflows/mvg-integration-acceptance.md` |
| Upstream template sync with per-file reconciliation manifests in the hard gate | Other (lineage), P8 | 2026-09-19 | in use | `docs/migration/reconciliation/README.md`; PR #115 |
| BMAD toolkit and skills | P7, P12 | 2026-02-12 | abandoned 2026-05-01 / 09-17 | `93324cb`, `b0bd46b`, `79b63d4` |

## Open questions and thin evidence

- Model authorship beyond 44% is inferred, not proven. Many skyoxu commits use an auto-generated body template, but no trailer.
- I did not read the gitignored `logs/ci/**` evidence that every plan, log and PR points to. Whether CI was green at HEAD after `704880b` is unknown: PR #115 reports Quality Gate runs #474/#475 failing, then a fix and #476 "queued".
- Whether tasks 5–40 and 55–70 are really done in the owner's eyes cannot be settled from the repository. Merged PRs say yes, the views say no, and the master is mixed. This is reported as a contradiction, not a verdict.
- Why `6f70966` reset seven task statuses and dropped fields is not explained. Inferred: a stale copy was merged during the Task 63 loop.
- Why BMAD was pruned three days after its skills were added is not stated.
- Who reads what: the repository shows no human review artefacts. The human reading list above is inferred from the recovery docs and dashboard design.
- Sampling: 3 PR bodies were read in full and 6 sets of PR metadata; the remaining PRs were judged by title only.
