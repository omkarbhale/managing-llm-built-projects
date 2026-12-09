# TeFuirnever/Murmur

A local-first Chinese speech-to-text desktop app (Electron + React + an embedded Python FunASR/ONNX subprocess) that one owner rebuilt from an upstream project between May and October 2026, mostly through AI coding agents, with a written VISION, an audit-to-ledger task loop, GitHub "spec + T-ticket" issues, and agent-run review gates.

## Studied

- URL: https://github.com/TeFuirnever/Murmur
- HEAD studied: `f742a1de6272cec3e887c8494b415fe9ed0a737d` (2026-10-12 08:56 +0800, a Dependabot merge; last non-bot commit `cc8f376` 2026-10-12). No non-bot commits on any branch after 2026-10-13 (`git log --all --since=2026-10-13` returns only 13 dependabot commits).
- Clone: existing partial clone (`--filter=blob:none`, no checkout) at /tmp/claude-1000/s/562493055157/scratchpad/repos/TeFuirnever-Murmur, refreshed with `git fetch`; files read with `git show HEAD:<path>`.
- Date of study: 2026-12-09.
- Sources: full git history (621 commits); every management file listed below read in full or in the cited parts; GitHub: issue list (167 issues, all titles), PR list (323 PRs, all titles + review state), label list (27 labels) and per-issue labels via REST GET for all 167 issues. Read in full: issues #197, #217, #246, #253 (metadata), #258 (part), #299, #336, #412 (body + 4 comments), #413, #471/#472 (metadata), #485; PRs #203, #205, #257, #427, #435, #465. Sampling: the two largest specs (#412 ONNX, #299 README), the audit-derived batch (#246-#257), the wayfinder map (#217), the follow-up tracker (#197), the recurring model-download bug series (#176 #196 #212 #216 #256 #336 #485), and the instruction-file PRs (#203 #205 #427 #428). One secondary rate-limit hit on `search`; worked around with `gh api` GET.

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 779 tracked files; TS 77,374 lines (303 files) + TSX 27,877 (83) + Python 17,515 (51); product code (src/ + main.ts + preload.ts + funasr_server.py) 37,374 lines; tests/ 77,580 lines of ts/tsx/py/md; 104 markdown files outside website/tests, 50 under docs/research/ | `git ls-tree -r HEAD \| awk ... \| git cat-file --batch='' \| wc -l` per extension and directory |
| Long-lived | First commit 2025-09-19 (`b1f21ca`, upstream "QuQu" by yan5xu); gap Oct 2025-May 2026 (2 commits); current owner's era 2026-05-11 (`c9986bf` "rename project to Murmur") to 2026-10-12. Commits/month: 2025-09 33, 2025-10 2, 2026-05 167, 06 43, 07 60, 08 36, 09 172, 10 108 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commit count | 621 total (560 non-merge, 61 merges); 586 since 2026-05-01; 13 tags v1.0.0-v1.6.0 + `models-onnx-int8-1` | `git rev-list --count HEAD`, `--no-merges`, `--merges`; `git tag` |
| Authors | woshiguanxiaoliang 312; 阿舟的AI小站（超级个体）140 + （超级个体🌟）78 (both GitHub user TeFuirnever, mostly squash merges); dependabot[bot] 37; yan5xu 24 + Yanwu 2 (upstream, 2025-09); a QQ Mail address 16; 5 others with 1-5 each | `git shortlog -sne HEAD` |
| One person / tiny team | Inferred: woshiguanxiaoliang, TeFuirnever and the QQ Mail address are one person: the audit and inventory record local paths in one home directory (`/Users/<name>/...`) whose name resembles the first author's handle and the QQ address's author name (`docs/research/2026-08-20-scout-full-audit.md@f742a1d` table §0; `.azhou/repo-pedant/inventory.json@f742a1d` line ~5); 150 `Co-authored-by: woshiguanxiaoliang` trailers on TeFuirnever squash merges. Since 2026-05 the only other human committer is AfteratiadLily (3). 200 of 203 non-bot PRs authored by TeFuirnever | `git log --format=%B \| grep -i '^co-authored-by:'`; `gh-axi pr list` |
| Mostly model-written | Trailers are sparse: `Co-Authored-By: ZCode` 5, `Claude` 1, "Generated with ZCode" 5, "Generated with Claude Code" 1. Stronger signals are in the repo's own files: AGENTS.md is written for agents; PR bodies say "自动化执行工单 #413" (automated ticket execution) (PR #435) and "Autopilot 端到端完成 P1/P2/P3 全部 8 项" (PR #257); `tasks/lessons.md@f742a1d` 2026-10-06 entry: "ONNX 迁移工单梯 #413–#425 自动执行，16 PR 全程复盘 ... ≥10 个实施者"; 125 of 167 issues labelled `ready-for-agent`; 2 commits authored by the `no-mistakes(review|document)` pipeline on main (9 across all branches); `docs/plans/e2e-test-plan.md` "Author: Planner Agent (revised by Architect + Critic)". Absence of trailers does not prove human authorship here | `git log --format=%B \| grep -ciE ...`; GitHub REST labels |
| Verdict | Partly qualifies. Large enough (~37K product lines, ~78K test lines), one person, mostly agent-written (strong in-repo evidence, weak trailer evidence). Falls short on long-lived: the owner's active era is 5 months (2026-05-11 to 2026-10-12), not the "about 620 commits over 7 months" the scouting note said; the 13-month span includes 33 upstream commits and a 7-month gap. Read as a direct example of the hypothesis, as assigned. | |

## What the project is

- Purpose (Author says, README.md@f742a1d and VISION.md@f742a1d:1-5): turn Chinese users' speech into usable text on their own computer: cursor-inserted text, searchable transcript history, AI-polished drafts. Local-first is the "identity". The repository backs this: ASR runs in an embedded Python subprocess (`funasr_server.py`, 105 KB); AI polish uses user-configured OpenAI-compatible endpoints (`src/helpers/ipc/aiHandlers.ts`).
- Architecture (CONTRIBUTING.md@f742a1d "架构概览"; AGENTS.md@f742a1d "High-risk areas"): Electron main process (`main.ts`, `src/helpers/*Manager.ts`), IPC contract layer (`src/helpers/ipc-contracts.ts`, `src/helpers/ipc/*Handlers.ts`, `preload.ts` with sandboxed renderer), React renderer with three windows (main, history, settings), SQLite via `node:sqlite` (spec #226), Python subprocess speaking a stdin/stdout JSON protocol, a vendored animation engine `src/bot/` (spec #224), a `murmur` CLI and MCP server (`cli/`, spec #258), and an Astro website (`website/`).
- In v1.6.0 (2026-10-06) the ASR stack moved from fp32 torch to funasr-onnx int8 (spec #412, ADR-016/017/018).
- Releases are tag-triggered with "five release gates" in `.github/workflows/build.yml` (AGENTS.md@f742a1d "CI build" bullet; tasks/lessons.md L7).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Agent instructions (single source) | `AGENTS.md` | Principles, MUST DO, high-risk areas, code rules, gates, change-tag rules, doc index, agent tooling, operational lessons, gstack skill routing | 226 lines | 2025-09-20 `c2954b7` (upstream); re-added 2026-06-01 `1a8c153` (#17) | 2026-10-06 `986dcd9` | Agents in owner sessions; one edit by backpass tool (#427) | Yes (25 commits) |
| CLAUDE.md (deleted) | `CLAUDE.md` | Second instruction file, coexisted with AGENTS.md 2026-06-01 (`1a8c153`) to 2026-09-26 (pointer only from 2026-05-21; sole instruction file 2026-05-24 `c0ad963` to 2026-06-01) | 224 lines at deletion | 2026-05-21 `399a265` (5-line pointer `@AGENTS.md`) | deleted 2026-09-26 `73f13b0` (#428) | Agents | Merged into AGENTS.md |
| Vision / acceptance policy | `VISION.md` | High-level wishes: local-first, Chinese-first, positioning, docs-match-reality, root-cause, single-maintainer sustainability, scope, accept/reject rule | 83 lines | 2026-08-20 `7e174a0` (#203) | same (1 commit) | Agent-drafted, owner verdicts | Not updated since creation |
| Vision verdict record | `docs/vision-answers.md` | 10 "pressure-test" hypotheses H-1..H-10 with owner verdicts verbatim, resolution of 2 conditionals, edit trail from draft to final | 66 lines | 2026-08-20 `7e174a0` | same | Agent + owner verdicts | Not updated |
| Positioning + go/no-go gates | `docs/competitive-positioning.md` §8 | Streaming transcription gates G1-G3 | n/a | 2026-07-31 `51b38b5` (#129) | 2026-08-20 `7e174a0` | Agent | Not updated |
| Shared task ledger | `backlog.md` | "In flight / Queued / Done" lines with id, evidence pointer (`§3-G/§6-5`), repo, kind, priority, dates | 31 lines; In flight and Queued empty | 2026-08-20 `7e174a0` | 2026-10-12 `cc8f376` | `tasks-axi` CLI only ("never hand-edit", AGENTS.md@f742a1d:181-183) | Yes, but sparse (14 commits) |
| Ledger archives | `done-archive.md`, `note-archive.md` | Done items rotated out of backlog.md; archived notes | 26 / 6 lines | 2026-09-07 `412c7dc` / 2026-09-06 `65262a7` | 2026-10-12 / 2026-09-06 | tasks-axi | done-archive yes |
| Scout audit (intent-vs-product check) | `docs/research/2026-08-20-scout-full-audit.md` | Read-only "first voyage" audit at `353793b`: every feature rated 完好/断裂/缺失 with file:line, IPC matrix, test-to-feature map, e2e real runs, 10 numbered recommendations | 266 lines | committed 2026-09-06 `65262a7` (audit dated 2026-08-20) | 2026-09-06 `63e1a1e` | Agent ("scout") | Snapshot, not updated |
| Tracked tech debt | `docs/follow-ups.md` | Deferred items by origin (strategic, dev-startup, vision H-5, spec #392 out-of-scope, ONNX T1/T6b); resolved items kept with strikethrough + ✅ | 117 lines | 2026-05-23 `026a3f7` | 2026-10-06 `96ba60e` | Agents | Yes (20 commits; 42→128→117 lines) |
| Lessons | `tasks/lessons.md` | 11 reusable failure modes / rules (L1-L8 + 3 dated entries) | 140 lines | 2026-06-07 `539078f` | 2026-10-12 `cc8f376` | Agents (retros) | Yes (10 commits, 51→140 lines) |
| ADRs | `docs/adr/001..018` (19 files; two numbered 013) | Decisions with status | 22-312 lines each | 2026-05-23 | 2026-10-06 (016-018) | Agents | Partly: 006/007 stale (see P8) |
| Changelog | `CHANGELOG.md` | Shipped record per version, cites specs/issues/PRs | 394 lines | 2026-05-20 `aacb57f` | 2026-10-06 `a6c3e77` | Agents | Yes (35 commits) |
| Strategic plan (frozen) | `docs/strategic-plan-gap-analysis.md` | May 2026 benchmark vs OpenClaw/OpenCode, prioritized actions, execution progress | 858 lines | 2026-05-23 `e3c4e18` | 2026-07-31 `74516ed` (frozen) | Agents ("多轮 Review", "三方共识") | Abandoned 2026-07-31 |
| Research docs | `docs/research/*` | Audits, spikes, adversarial reviews, A/B verdict JSON | 50 files | 2026-07-25 onward | 2026-10-06 | Agents | Index `docs/research/README.md` frozen 2026-07-25 (lists 11) |
| Plans | `docs/plans/e2e-test-plan.md`, `website-content-audit.md` | RALPLAN-style plan ("Status: pending approval", 17 open boxes) | 293 / 146 lines | 2026-06-07 / 2026-08-03 | 2026-08-02 / 2026-08-03 | "Planner Agent (revised by Architect + Critic)" | Stale |
| Release manual checklist | `docs/qa/release-manual-checklist.md` | L5 human acceptance before each `v*` tag, results to be posted to a release issue | 109 lines, 26 ☐ | 2026-09-06 `5393aa0` | 2026-09-07 `412c7dc` | Agent (Spec #266 T02) | Stale (still "1.2GB 模型 / torch 冷启动") |
| Agent tool docs | `docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md`, `no-mistakes-gate.md` | Adapters for mattpocock/skills (issue tracker, 5 triage labels, CONTEXT.md/ADR lookup) and the no-mistakes push gate | 22 / 15 / 51 / 36 lines | 2026-05-21 `399a265`; gate doc 2026-08-20 `1196dae` | 2026-08-20; 2026-09-26 | Agents | Mostly static |
| Local gate | `scripts/ci-check.js` + `pnpm ci:check` | Mirrors CI: format, lint, license, typecheck ×2, python unit, debt markers, builds ×4, vitest+coverage, dev smoke | 356 lines | 2026-05-23 `e11036a` | 2026-09-18 | Agents | Yes |
| Debt-marker gate | `scripts/check-debt-markers.js` | Fails CI on any TODO/FIXME/HACK in code; debt must live in follow-ups/backlog | 126 lines | 2026-09-18 `1ddb2d8` (#382, "ADHA-2") | same | Agent | Yes |
| Release evidence chain | `scripts/release-evidence/check-evidence-chain.js` | Walks spec #412's recorded evidence (T2/T4/T7/T8/T9) and fails on the first missing item ("缺项即红") | 512 lines | 2026-10-06 `ba203a7` (#424) | same | Agent | New |
| Docs contract test | `tests/unit/readme-contract.test.ts` | Pins README version claims to package.json, link integrity, zh/en heading parity | n/a | 2026-09-07 (Spec #299) | 2026-09-13 | Agents | Yes |
| Harness scorecard | `scripts/harness-audit.js` | "deterministic repository harness scorecard", 7 categories × 10 | 820 lines | 2026-06-07 `539078f` | 2026-09-26 | Agent | Unknown use |
| Tool state | `.azhou/repo-pedant/{inventory,execution}.json`, `.azhou/super-caveman/sessions/*.json` | Doc-sync tool ("repo-pedant reconcile") inventory of 343 files and check results; session flags of another tool | 4,579 + 72 lines; 8 session files | 2026-09-06 `65262a7` | 2026-09-07 `8d5344f` | Tools | Tracked by accident: `.azhou/` is now in `.gitignore@f742a1d:174` |
| Worktree pool | `treehouse.toml` | `max_trees = 16` for parallel agent worktrees | 6 lines | 2026-08-20 `8d21cde` (#204) | same | Agent | Static |
| CI | `.github/workflows/ci.yml` (208 lines) + build.yml, asr-ab.yml, onnx-resource-gate.yml, onnx-win-spike.yml, poc-named-pipe.yml, deploy-website.yml | Mac+win matrix; boot-health e2e blocking; full e2e still `continue-on-error: true` (ci.yml@f742a1d:206-208) | | 2026-05-20 | 2026-10 | Agents | Yes |
| Issue/PR templates | `.github/ISSUE_TEMPLATE/*`, `.github/PULL_REQUEST_TEMPLATE.md` | Generic OSS templates | 26 lines (PR) | 2026-05-20 `aacb57f` | never changed | Agent | Unused by agent PRs |
| Local-only agent config | `.omc/ .agents/ .codex/ .claude/ .zcode/ .gstack/ .backpassrc.json` | oh-my-claudecode, Codex, Claude skills, ZCode orchestrator, gstack, backpass | not tracked | Skills tracked 2026-05-23..27 then removed (`0dca3f0`) | | | Out of the repo |
| GitHub issues and labels | 167 issues; labels `ready-for-agent` (125), `P1`-`P6` (50), `wayfinder:map/research/grilling/task` (7), `needs-triage` (4), `parked` (1) | Specs (PRD format) with sub-issue T-tickets; wayfinder decision maps; owner verdicts as comments | | 2026-07 (#142) | 2026-11-10 (#485) | Agents under owner account | Yes until 2026-10-12 |

## How work flows

Sizing and hand-out. Large work is written as a GitHub "[Spec]" issue in a fixed PRD shape (Problem Statement, Solution, User Stories, Implementation Decisions, Testing Decisions, Out of Scope, Further Notes; e.g. #412, #299, #258), then split into GitHub sub-issues named "T1..Tn" each with "Parent", "What to build", "Acceptance criteria" checkboxes and "Blocked by" (#413). Every ticket gets `ready-for-agent` (125/167 issues). The PRD shape and labels come from mattpocock/skills (`docs/agents/triage-labels.md@f742a1d`: "Label in mattpocock/skills | Label in our tracker"). Exploratory work uses a "Wayfinder" map issue (#217: "Destination", "Decisions so far" index with one line per closed sub-issue, "Not yet specified") with `wayfinder:research/grilling/task` sub-issues #218-#223, ending in an implementation spec (#224). Audit findings and small follow-ups go into `backlog.md` via `tasks-axi`. Specs record their evidence base, e.g. "共识 v2（2026-09-26 grill 会话，经四路对抗评审修订）" (#412 body).

Doing. Tickets are executed by agents in worktrees (`treehouse.toml` max_trees 16; branches `agent/onnx-413`, `agent/murmur-qa-release/adha-2`, `fm/murmur-e2e-repair-pack`). Inferred from vocabulary: the owner runs firstmate-style orchestration ("船长参照" (captain's reference) and "首航" (maiden voyage) in the audit header; `fm/` branch prefix; `docs/agents/no-mistakes-gate.md@f742a1d` "An agent delivers work in firstmate's `no-mistakes` ship mode"), plus oh-my-claudecode (`.omc/`, "RALPLAN-DR" in e2e-test-plan, "Ralph" in docs/research/README.md), gstack skill routing (AGENTS.md@f742a1d:206-226) and ZCode (`.zcode/` "编排器 workflow 草稿", PR #435).

Review and merge. No GitHub review exists on any of 323 PRs (`gh-axi pr list`: review = none for all). Review is done by agents before push and reported in the PR body: per-ticket TDD plus "独立 code-review" (independent review separated from the implementation context), "security-reviewer" and "architect" final reviews (PR #257), or the `no-mistakes` pipeline (AI review, tests, docs, lint; "changes of intent require your approval in the terminal", `docs/agents/no-mistakes-gate.md@f742a1d`). Merge needs CI green on main-targeted PRs; branch pushes produce no checks, so agents must dispatch CI (`AGENTS.md@f742a1d:189-195`).

Unit of work 1: audit, ledger, issues, batch PR, archive.
1. Intent: VISION.md (2026-08-20) says "对外展示的每条命令、每个徽章、每项能力,都必须在当前版本真实可用" (VISION.md@f742a1d:39-43).
2. Investigation: the scout audit (2026-08-20, baseline `353793b`) rates 15 features and lists 8 breaks A-H with file:line, e.g. F "热键自定义 ... toast 指向不存在的设置项" and H "i18n 覆盖断裂", then 10 numbered recommendations (§6).
3. Ledger: `51f62b7` (2026-09-06) "chore: sync backlog with ticket states and priorities" shows 11 entries each ending "证据:§3-F/§6-2" etc.
4. Issues: #246-#255 created 2026-09-05, body "来源:整仓审计(tasks-axi: hotkey-settings-ui,证据 §3-F/§6-2)" (#246), priority labels P1/P2/P5.
5. Agent work: PR #257 (merged 2026-09-06) "Autopilot 端到端完成 P1 / P2 / P3 全部 8 项 ... 每票 TDD + 独立 code-review,终审 security-reviewer 与 architect 通过"; "捕获 2 个 BLOCKER ... MAJOR 若干,全部修复并补回归测试"; "pnpm ci:check 11/11 全绿"; coverage numbers.
6. Close-out: #246 closed with comment "已随 #257 落地(autopilot/p1p2p3,15 commits,ci:check 11/11 绿)"; ledger lines flipped to `[x]` and rotated to `done-archive.md` (entries "Archived 2026-09-07 ... 2026-10-12").
7. What leaked: audit recommendations 8 (isolate e2e userData) and 10 (`useRecording.ts:193` arrayBuffer) never entered the ledger. Rec 8 was rediscovered on 2026-09-26 during PR #411 and parked as `docs/follow-ups.md@f742a1d` "设置页整治 ... 8. e2e 启动器 userData 未隔离"; `tests/e2e/helpers/electron-launch.ts@f742a1d` still has no userData redirection. Rec 10 is unchanged at `src/hooks/useRecording.ts@f742a1d:193`.

Unit of work 2: spec #412 ONNX migration, automated ticket ladder.
1. Evidence base: four `docs/research/2026-09-26-*` documents (benchmarks, measurements, SeACo ONNX spike, industry check); spec #412 created 2026-09-26 after a "grill" session and "四路对抗评审 ... 32 条发现已全部消化".
2. Plan: 15 numbered Implementation Decisions, three test "seams", Out of Scope, and 13 sub-issues #413-#425.
3. Agent work: e.g. PR #435 "自动化执行工单 #413 ... 门禁:pnpm ci:check 通过(第 2 轮);独立评审:通过. Closes #413". 16 PRs (#435-#462), some duplicated: #436/#440 both "T3 A/B", #457 closed and #458 merged with the same title.
4. Owner decisions as issue comments on #412: "T4 NO-GO 议决(owner,2026-10-01) ... 口径调整,判决翻 GO" (split the hotword gate into zh hard / en observe-only); "资源门禁测量环境澄清(owner 授权,2026-10-06)".
5. Gate: `scripts/release-evidence/check-evidence-chain.js` encodes spec decision 13 as a pre-tag checklist that fails on any missing artefact; v1.6.0 released 2026-10-06 (PR #465, whose body is a no-mistakes "Risk Assessment / Live validation: 2 of 4 scenarios driven live" report).
6. Close-out: "收尾归档(owner 委托 agent,2026-10-11) ... 残余项各有归属 ... 后续不在此单追踪" (#412 comment 4); retro lesson in `tasks/lessons.md` (2026-10-06 entry) and a new AGENTS.md section "Branch CI validation" (`986dcd9`).
7. Follow-up: #485 (2026-11-10, open, 0 comments, label `bug` only): on v1.6.0 Windows, the main "开始下载" button fails with "Error invoking remote method 'download-models': Error: No module named 'modelscope'". Inferred root cause: the main window still calls the legacy route (`src/App.tsx@f742a1d:379` → `useModelStatus.downloadModels` → `window.electronAPI.downloadModels()` (`src/hooks/useModelStatus.tsx@f742a1d:302`) → `modelManager.downloadModels`, which spawns `download_models.py` (`src/helpers/modelManager.ts@f742a1d:478-488`), which imports `modelscope` (`download_models.py@f742a1d:119`)), while the v1.6.0 embedded Python lock no longer contains modelscope (`scripts/embedded-python/requirements.lock@f742a1d`: 0 matches). The ONNX route (`downloadOnnxModels`) is wired only into `MigrationDialog`. Meanwhile `docs/follow-ups.md@f742a1d` says "**接线完成**：v2 下载/就绪面已接入生产启动流".

## Findings by problem

### P1 Cannot tell what is done

What they do: three layers. (a) Ledger `backlog.md` with In flight / Queued / Done, each line carrying an id, evidence pointer, kind, priority and dates (`backlog.md@f742a1d`), mutated only by `tasks-axi`. (b) GitHub specs with sub-issue T-tickets; the spec's last comment summarizes which tickets landed (#412 comment 4; #197 comment 2). (c) `CHANGELOG.md` per version citing specs/PRs (394 lines). (d) The scout audit's per-feature verdict table (完好/断裂/缺失) is a one-shot "where does the product stand" view.
Evidence: at HEAD `backlog.md` In flight and Queued are both empty and Done has 9 items; done-archive.md holds 7 more.
Cost: the ledger covers only a fraction of work. Of 167 issues, the ledger ever named about 13 items (audit items, #414, #422, two follow-ups); the ONNX ladder's 13 tickets appear only as `414` and `t422`. Inferred: the real status surface is GitHub issues + PR bodies, not backlog.md.
Where it breaks: closed T-tickets keep unchecked acceptance boxes (#413 body: six "- [ ]" while closed), so issue checkboxes say nothing about done-ness; closure = merged PR with "Closes #n". `docs/plans/e2e-test-plan.md@f742a1d` still says "Status: `pending approval`" with 17 open boxes although the e2e suite was built, repaired (#213) and partly promoted (#277). README roadmap is wrong about what is done (see P8).
Visible in repo: yes; stale status markers in plans and README.

### P2 A fix keeps coming back

What they do: VISION.md@f742a1d:49 "同一类问题反复出现时,治理它的结构性温床,而不是继续打补丁"; AGENTS.md MUST DO 3 "No bug fix without a regression test"; lessons file. Structural fixes are explicit: better-sqlite3 ABI breakage recurred until spec #226 removed the native addon (`backlog.md@f742a1d` ci-e2e-structural-fix note "【2026-09-05 二补·前提已变】... 'e2e 前加 rebuild'的处方已作废"; `predev-force-rebuild.test.ts` "反转为'禁止再引入原生重建'的钉子"). `docs/vision-answers.md@f742a1d` cites "#117 统计 16 次复发后根除温床".
Evidence of recurrence: model download / model-ready failures reported by users seven times: #176, #196, #212, #216, #256, #336 ("v1.5.0 macOS 仍复现 #216"), #485 (v1.6.0, open). Each fix added tests (#336 closing comment: "新增 26 个回归测试(Python 15 + TS 11,均先红后绿)"), yet the next release broke the same user path in a new way (see unit of work 2 step 7). `funasr-output-swallow` backlog line: "(#207 只修了崩溃形态)", a partial fix that needed a second ticket (#208). Release pipeline: "every release before v1.3.2 shipped broken while CI stayed green" (AGENTS.md@f742a1d "Releases"; tasks/lessons.md L7).
Cost: many fix-round commits per ticket ("fix(#422): 评审修复", "评审修复补遗", "ci:check 修复", 6 commits on 2026-10-06 for #422).
Where it breaks: tests guard the path that was fixed, not the user path that the migration changed; the spec's "五处清单核对" for funasr/torch references (#412 decision 14) did not list the download IPC route.

### P3 Deferred things vanish

What they do: (a) zero debt markers in code, enforced: `scripts/check-debt-markers.js@f742a1d` header "debt is tracked in docs/follow-ups.md / backlog.md, never as marker comments"; (b) `docs/follow-ups.md` sections per origin, with "范围外发现" (out-of-scope findings) registered at the end of each epic (spec #392 list of 9; ONNX T1 list of 6; T6b list of 3), resolved items struck through rather than deleted; (c) a GitHub tracker issue for leftovers scattered in closing comments: #197 "本 issue 集中跟踪各 ticket 关票评论中记档的遗留项,避免只活在评论里"; (d) "parked" label (#253).
Evidence of vanishing: #197 closed 2026-09-17 with "剩余项维持原状：#3 ... #4 ... #5 ... #6 ... #8"; none of #3/#4/#6/#8 (DSP import boot check, stereo contract, 30s boundary gain step, 4-core real-device test) appears in follow-ups.md, backlog.md or any open issue (`git grep -iE 'stereo|4 核|find_spec|crossfade' HEAD -- docs backlog.md` finds nothing relevant). ADR-016 defers a decision "低成本修复候选 ... 是否实施回 #412 议决,本 ADR 不替 owner 拍板" (`docs/adr/016-onnx-int8-engine-switch.md@f742a1d`), but #412 closed with no such decision and its residual list omits it. Audit recommendations 8 and 10 never entered the ledger (rec 8 rediscovered 5 weeks later). The full-e2e promotion ("promote it ... only after boot health above has been green on 2-3 consecutive PRs on BOTH matrix legs") lives only as a YAML comment (`ci.yml@f742a1d:202-205`) after its ledger item was marked done.
Stale but not vanished: follow-ups.md "sandbox 决策评估: v1 release 后写 ADR" (blame `026a3f77` 2026-05-23) and "内部代码区分 ASR vs AI ... v1 发布后再统一重构" (2026-05-23) still open at HEAD; v1.0.0 shipped 2026-05-27; no sandbox ADR exists in `docs/adr/`.
Open user issues: #485 open 29 days with no reply or triage label; #471/#472 (Dependabot evaluations) open since 2026-10-12.

### P4 The instructions keep growing

What they do: one always-loaded file with an explicit token budget, measured and pruned with a tool. `73f13b0` (#428, 2026-09-26): "Merge both files (they had drifted in both directions ...) and dedupe 6 overlapping blocks ... Remove obsolete GBrain sections (tool no longer used) ... Always-loaded instruction budget: 5479 -> 4805 / 5000 tok (148 -> 114 instructions), back within budget". `6bc1d76` (#427): backpass "对 AGENTS.md 做了一次反向传播优化。证据池：30 天内 2 个 interactive session ... 6 正 1 负 ... 99 条指令无删除候选（0 harm-sessions）... 预算健康（3,801/5,000 tok）". Details that are not always needed are pushed to `tasks/lessons.md` ("Update tasks/lessons.md only when the work exposes a reusable policy", AGENTS.md "Subagents & Lessons"), `docs/agents/*.md`, CONTRIBUTING.md (release gates) and code tag comments.
Evidence: sizes in "Instruction files in detail". Combined AGENTS.md + CLAUDE.md peaked at 198 + 224 = 422 lines before #428 cut them to 222. Since then AGENTS.md grew back to 226 (`986dcd9` added "Branch CI validation" after the ONNX retro).
Cost: tool sections accreted inside the instruction file (GBrain config with local paths, "configured by /setup-gbrain"; gstack skill routing) and had to be removed by hand; two files drifted for four months.
Where it breaks: AGENTS.md points to local-only artefacts outside the repo: `.omc/skills/electron-perf-stall-patterns.md` (AGENTS.md@f742a1d:59; `.omc/` is gitignored) and the `/ci-gate` skill (AGENTS.md@f742a1d:130,165; its SKILL.md was removed from the repo in `0dca3f0` 2026-05-27), so the instructions are not portable to a fresh clone.

### P5 Cannot tell which part a change belongs to

What they do: AGENTS.md "High-risk areas" names exact files and boundaries (main/preload IPC bridge, `ipc-contracts.ts`, funasrManager/Server, windowManager, database, audioPathValidator, `src/bot/`, packaging, i18n) with "stronger planning, review, and verification". Contract tests make boundary breakage visible: `ipc-contract-completeness`, `ipc-contracts-orphans` (renderer-caller dimension added after the audit found dead channels that "仓库自带测试网不到", audit §3), settings schema single source (Prohibited rule 5; lesson L5). `docs/research/murmur-architecture-map.md` (992 lines, "7 个子系统架构图、测试 seam、关键路径"). Specs name "seams": #412 "缝策略:三个既有缝,只扩展不新造" (protocol seam, downloader seam, packaging/CI seam); "stdin/stdout 服务器协议字节级不变（这是整个迁移的解耦缝）".
Evidence it works: dead IPC channels A-E found by the audit became an automated check (backlog `orphans-test-renderer-dim`, done 2026-09-07).
Where it breaks: #485 shows a migration that changed one side of a boundary (embedded Python deps) without the renderer-side route.

### P6 Decisions do not persist

What they do: ADRs (18 numbers, 19 files); VISION.md rule "战略决策记录为 ADR 或等价的可追溯文档" (VISION.md@f742a1d:65); `docs/vision-answers.md` keeps owner verdicts verbatim with "未来修改 VISION.md 前先读这里"; wayfinder map issue #217 keeps a "Decisions so far" index and marks settled items "已记录不再议" (recorded, not to be reopened); owner rulings recorded as dated issue comments ("T4 NO-GO 议决(owner,2026-10-01)"); 577 distinct change tags in code (`[YYYYMMDD_Type_Summary]`, AGENTS.md "Change Annotation Rules": "The tag comment must explain root cause or rationale so future readers don't need git history"), 3,147 tag lines in 495 files, 1,133 of them in product code (37,374 lines).
Evidence of decay: ADR-007 "FTS5 full-text search ... Status: Accepted" (`docs/adr/007-fts5-search.md@f742a1d`) although FTS5 was removed on 2026-08-15 (`src/helpers/database.ts@f742a1d:267` "[20260815_Refactor_DeadIpc] The FTS5 virtual table + sync triggers were ..."). ADR-006 "Accepted" still describes torch CUDA/MPS detection; the README audit found MPS is skipped, and v1.6.0 removed torch; ADR-016 does not supersede 006. Two ADRs share number 013. ADR-014 status "Investigation — needs human follow-up" since 2026-07-26.
Cost: tag comments are heavy (about 3% of product lines are tag lines).

### P7 The product drifts from the intent

What they do: VISION.md as acceptance policy (ends with "一项变更与愿景对齐,当它... ; 一项变更应当被拒绝,当它..."), derived from 114 merged PRs and pressure-tested by 10 hypotheticals with owner verdicts; then a full audit of the product against its promises; findings → ledger → tickets (see hypothesis section). Conditional strategic items get explicit gates (streaming G1-G3 in `docs/competitive-positioning.md@f742a1d` §8).
Evidence of use: VISION.md is never cited in any later commit message, PR body sampled, or spec (git log `--grep='vision|愿景'` returns only `7e174a0` and unrelated hits; `git grep VISION.md` outside the vision files finds only the AGENTS.md index, the `docs/competitive-positioning.md` §8 gates written in the same commit `7e174a0`, the repo-pedant tool inventory, and one spike note: "在 VISION.md 的验收口径下评估第三方模型信任问题", `docs/research/2026-09-26-seaco-onnx-feasibility-spike.md@f742a1d:98`). Spec #412 user story 13 ("全部推理仍然完全本地") and the self-export trust chain are consistent with the vision but do not cite it.
Where it breaks: G1 asks for "AI 功能激活率 ≥40% + 文件转录使用率 ≥30%" measured by "遥测/用户调研", but the app has no telemetry (`git grep -il 'telemetry|analytics|sentry' HEAD -- src main.ts preload.ts` finds only a code comment), and the vision forbids data leaving the device; Inferred: G1 cannot be measured as written. Gates also move when the product misses them: the A/B hotword gate was split and the verdict flipped to GO by owner decision (#412 comment 2); VISION allows this ("度量口径可以调整,但调整之后不允许沿用旧口径的数字").

### P8 Documents drift from the code

What they do: VISION section "文档与现实一致"; Spec #299 named the root cause "漂移不可见 ... 人肉流程必漏" and added `tests/unit/readme-contract.test.ts` (version pins, link integrity, zh/en heading parity); "knowledge sync" commits after each spec by the repo-pedant tool ("repo-pedant reconcile", `.azhou/repo-pedant/execution.json@f742a1d` checks inventory/readback/tests/links/diff/coverage); a dated README audit (`docs/research/readme-end-to-end-audit-2026-09-07.md`) that found ~5 factual drifts and 8+ zh/en gaps; coverage numbers in CONTRIBUTING "与 vitest.config.ts 一致,由契约测试看护漂移".
Checks I made against code at HEAD:
- README roadmap "In Progress / Planned" (`README.md@f742a1d:281-287`, same in `README.zh-CN.md@f742a1d:270-276`) still lists "CLI mode (`murmur transcribe --file`)", "Long audio chunked transcription" and "AI streaming response". CLI shipped in v1.5.2 (`CHANGELOG.md@f742a1d:39`; `cli/murmur.mjs` has `transcribe`), main-process SSE streaming in Spec #193 T8 (PR #321, 2026-09-08), ≤60s sub-chunking in v1.6.0 (`CHANGELOG.md@f742a1d:19`). The 2026-09-07 audit had judged "Roadmap accuracy is good: none of the 'planned' items ... has shipped" (audit line 24): correct then, stale three weeks later. The contract test pins versions and links, not roadmap items. README "Done" list (`README.md@f742a1d:267`) and tech-stack table (`:244`) still say "Paraformer-large"; the engine has been SeACo-Paraformer since PR #200 (2026-08-19) and ONNX int8 since v1.6.0 (ADR-016).
- `docs/qa/release-manual-checklist.md@f742a1d` §2 still tests "1.2GB 级模型下载、torch 冷启动" after the ONNX switch (~660 MB, no torch).
- ADR-006 and ADR-007 contradict code (P6).
- AGENTS.md "Delivery Gates" lists 11 steps of `pnpm ci:check`; `scripts/ci-check.js@f742a1d:265-302` also runs `test:python:unit` and `build:cli`. Minor.
- `docs/follow-ups.md` claims the v2 downloader is wired into production; the main download button is not (unit of work 2).
- `AGENTS.md` claims ci.yml triggers on main push/PR + workflow_dispatch: matches `ci.yml@f742a1d:3-13`. `CONTRIBUTING.md:108` thresholds 88/83/88/89 match `vitest.config.ts@f742a1d:89-92`.
Cost: dedicated "docs: sync knowledge base to post-#NNN reality" PRs (#167, #175, #209, #311, #426, #429) and tool runs.
Visible: yes, as above.

### P9 Work is badly sized or handed out

What they do: spec → T-tickets with "Blocked by" and an ordering constraint ("实施顺序约束：自导出 ticket 必须最先", #412); "independent review separated from implementation context" per ticket; worktree pool of 16; specs labelled with batches ("P0×5 → P1×10 → P2×8", #266).
Evidence of handoff loss: lesson 2026-10-06: "自动执行 16 张票时，≥10 个实施者各烧掉一整轮修复'从零发现'同一事实链 ... #457 连续四次合并被拒后才定位到这一层 ... 在飞 PR 转 BEHIND 又是一类独立失败", rule ⑤ "开 PR 前先 `gh pr list --head <branch>` 查已有 PR，撞车复用而非重开"; duplicate PRs #436/#440 and #457/#458. Their fix was to write the shared fact into AGENTS.md (`986dcd9`), so every agent loads it.
Cost: one round of re-discovery per agent, at least 10 times in one ladder (author's count).
Where it breaks: the ledger does not carry ticket state for automated ladders, so agents rely on GitHub issue state and PR lists.

### P10 Cannot trust the output

What they do: layered gates, explicitly framed as the single maintainer's leverage: VISION "门禁只增不减,除非有记录在案的替代方案" and "覆盖率...阈值是只升不降的回归地板" (VISION.md@f742a1d:67-69). Local `pnpm ci:check` must pass before push; `git push no-mistakes` pipeline; CI matrix mac+win with blocking boot-health e2e; five release gates on the installed artefact (lesson L7 "Build green ≠ artifact works"); release evidence chain; debt-marker gate; coverage meta-pins; golden-set ASR regression; A/B corpus verdicts. Agent-truthfulness rules distilled from failures: AGENTS.md "Verify Before Claiming Done ... Don't assert repo state or past-run results from memory — confirm with a tool call" (backpass, #427, with the negative sample quoted in the PR); lesson "rtk hook 会吞 prettier 退出码 ... 凡'代理层/管道层打印成功'而未经退出码核验的通过声明，一律视为未验证" (2026-09-26); lesson "jsdom greens are not evidence a renderer global exists at runtime. The no-mistakes pipeline's Playwright run against the real Electron bundle caught what 17 TDD tickets did not" (2026-09-26).
Evidence the problem is real: the audit found the e2e suite "在 CI 上从未真正绿过,也从未拦过任何回归" (audit §4.3-1) because it ran behind `continue-on-error`; ci.yml still notes "the Windows leg has never been observed green in CI" for boot health before promotion (`ci.yml@f742a1d:191-193`). Full e2e is still non-blocking at HEAD (`ci.yml@f742a1d:206-208`).
What humans read: see "What the human reads".

### P11 Overwhelm over time

What they do: VISION "单人可持续 ... 范围的扩张以单人维护者可长期承受为前提"; vision-answers cites "#129「17 项行动对 1 人团队不现实」"; the 858-line strategic plan was frozen as a "HISTORICAL SNAPSHOT" and replaced by follow-ups + CHANGELOG + ADRs (`docs/strategic-plan-gap-analysis.md@f742a1d:3-12`); automation (ticket ladders, tasks-axi, repo-pedant) absorbs execution.
Evidence: bursty activity (172 commits in 2026-09, 108 in 2026-10, then none after 2026-10-12). After the v1.6.0 release the repository went quiet: #485 (user bug on the just-released version) unanswered for 29 days; 25 PRs open, mostly Dependabot; #471/#472 "评估" issues open.
Inferred: the system runs well while the owner drives a spec ladder; nothing in the repository surfaces incoming user bugs to the owner when no session is active (no triage label applied to #485, no ledger entry).

### P12 Document sprawl

What they do: an index in AGENTS.md "Docs & Reference" (one line per doc family); the strategic plan explicitly demoted with a pointer to the current sources; research index `docs/research/README.md`.
Evidence: 104 markdown files outside website/tests; markdown files added per month (excluding `.claude/`): 2026-05 29, 06 4, 07 24, 08 10, 09 26, 10 13 (`git log --diff-filter=A --name-only -- '*.md' ':!.claude/*'`). `docs/research/` has 50 files (incl. JSON evidence) but its README index is dated 2026-07-25 and lists 11 ("总计：11 份文档"). Status lives in at least six places: backlog.md, done-archive.md, note-archive.md, docs/follow-ups.md, GitHub issues, CHANGELOG.md, plus README roadmap. Two research docs are kept local and gitignored by name (`.gitignore@f742a1d:179-180`).
Cost: per-spec doc-sync passes; drift (P8) between these places.

### Other: tool-state pollution in the repository

`.azhou/repo-pedant/inventory.json` (4,579 lines of absolute local paths) and eight `.azhou/super-caveman/sessions/*.json` were committed in a test commit (`65262a7` "test: cover review-fix branches; push coverage past the 92% gate", which also added the scout audit and three research docs) and remain tracked although `.azhou/` was later gitignored (`.gitignore@f742a1d:174`). Inferred: agent commits bundle unrelated management artefacts; the commit subject does not reveal that the audit entered the repo here.

No evidence found for: none of P1-P12 lacked evidence.

## Intent and status: the hypothesis

Found, partly, and in two forms.

1. Wishes written down and checked against the product, once. VISION.md (2026-08-20) states high-level wishes as acceptance rules. It was drafted by an agent from "114 个合并 PR(精读 #194 #165 #151 ...)", then the owner answered 10 hypotheticals on a "lavish-axi 评审板" (In vision / Off mission / Conditional), and each verdict is traced to a VISION edit (`docs/vision-answers.md@f742a1d` "变更清单"). The same day a scout agent audited the whole product at `353793b` against what it promises: each feature rated 完好/断裂/缺失 with file:line, broken promises listed A-H (e.g. a toast pointing to a settings item that does not exist; bilingual claim "只兑现了约一半"), and test coverage mapped per feature. The 10 recommendations became `tasks-axi` ledger lines that cite audit sections ("证据:§3-G/§6-5"), then GitHub issues (#246-#255) citing the same sections, then one batch PR (#257), then `[x]` lines rotated into `done-archive.md`. Vision verdicts also produced immediate fixes: H-5 (no Linux) → README platform badge changed (`docs/follow-ups.md@f742a1d` "~~README 平台徽章承诺了未发布的 Linux~~ ✅ 已处理"). This is the hypothesis' loop done once, with a checklist that shows where things stand.
2. Spec decisions turned into machine-checked checklists. Spec #412's decisions became a release evidence chain script that fails on the first missing artefact (`scripts/release-evidence/check-evidence-chain.js@f742a1d` header). Spec #299 turned README facts into contract tests. The settings rule became a schema with a test.

How well it worked: the batch from the audit landed in two days (issues created 2026-09-05, PR merged 2026-09-06) and turned one blind spot into a permanent check (orphan-channel test). But: (a) the audit was never repeated; VISION.md and the audit are both single-commit snapshots, and the vision is not cited in later specs, PRs or commits; (b) two of ten audit recommendations dropped out of the ledger; (c) the ledger was later used only for a few items while spec ladders tracked themselves in GitHub; (d) the product drifted from a VISION rule ("每项能力都必须在当前版本真实可用") again within weeks: README roadmap stale, release checklist stale, and v1.6.0's main download path broken (#485) while follow-ups said the wiring was complete. What persisted is the checklist-as-gate form (contract tests, evidence chain), not the periodic intent-vs-product review.

## Instruction files in detail

Size over time (lines; `git show <c>:<file> | wc -l`):

| Date | Commit | AGENTS.md | CLAUDE.md | Event |
|---|---|---|---|---|
| 2025-09-20 | `c2954b7` | 83 | - | Upstream author yan5xu adds AGENTS.md |
| 2025-09-25 | `d6447d9` | 135 | - | "添加 GitHub Project 项目管理信息" |
| 2026-05-11 | `c9986bf` | 152 | - | Rename to Murmur |
| 2026-05-20 | `aacb57f` | deleted | - | "comprehensive open-source documentation overhaul" |
| 2026-05-21 | `399a265` | 183 | 5 | CLAUDE.md = "@AGENTS.md / When the write/edit object is CLAUDE.md, the write/edit object becomes AGENTS.md." |
| 2026-05-23 | `047892b`, `f28623f` | 184 | 5 | gates reference ci:check |
| 2026-05-24 | `c0ad963` | deleted | 180 | Content moved into CLAUDE.md inside a feature commit ("fix: unify recording & file-import ...") |
| 2026-06-01 | `1a8c153` (#17) | 131 | 180 | AGENTS.md re-added as a separate file |
| 2026-06-02 | `86cd027` | 164 | 180 | "add Change Annotation Rules" (by AfteratiadLily) |
| 2026-08-02 | `4437e32` | 192 | 216 | |
| 2026-08-20 | `24a6cb6`/`353793b` | 193 | 223-224 | agent tooling (gh-axi, tasks-axi, chrome-devtools-axi) added to CLAUDE.md |
| 2026-09-26 | `6bc1d76` (#427) | 198 | 224 | backpass strengthens AG-036 |
| 2026-09-26 | `73f13b0` (#428) | 222 | deleted | Unified; 5479→4805 / 5000 tok |
| 2026-10-06 | `986dcd9` | 226 | - | Branch CI validation pointer + cross-platform test-path rule |

Structure at HEAD (AGENTS.md@f742a1d): header comment with generated/updated dates and reason; "single source of truth" statement and harness fallback note; Identity & Principles (Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution, Core Principles); MUST DO (7); Workflow (Planning & Risk with high-risk file list; Subagents & Lessons); Cross-Platform Support; Code Rules + Prohibited (6, one a tombstone comment for a removed rule); Verification (Delivery Gates, Commit Guidance); Change Annotation Rules; Docs & Reference index; Agent Tooling (issue tracker, triage labels, domain docs, shared task ledger, push gate, branch CI validation, browser automation, Operational Lessons from `.backpass/gap-ledger.json`); Claude Code Skill Routing (gstack commands, "Other agent tools: ignore this section").
Layering: always-loaded AGENTS.md → linked `docs/agents/*.md` (tool adapters), `tasks/lessons.md` (11 lessons, 140 lines, not always loaded), CONTRIBUTING.md (release gates), ADRs, user-level skills not in the repo (`/no-mistakes`, `/ci-gate`, gstack, mattpocock/skills), and in-code tag comments for rationale.
How kept small: an explicit 5,000-token budget for always-loaded instructions, measured in two PRs; a tool (backpass) that proposes deletions only when sessions show harm and additions only when gap clusters pass a threshold; obsolete tool sections removed (GBrain). Removed rules leave a tombstone (`<!-- [20260816_Refactor_RemoveEffects] Rule removed ... -->`). Lesson L5 records that the "4-places" settings discipline was retired by a schema, and AGENTS.md Prohibited 5 points to the schema instead.
Why it still grows: each retro adds a rule to the always-loaded file (Branch CI validation, cross-platform test paths, "Operational Lessons").
Moved out: GBrain config, CLAUDE.md "Scope & Precedence" block, duplicated blocks (6), tracked skills (`.claude/skills/*` removed `0dca3f0`).

## What the human reads and what is trusted

- Human reads (Author says, backed by records): owner verdicts on hypotheticals (vision board, `docs/vision-answers.md`); owner decisions at gates written as issue comments ("owner 议决", "owner 授权", #412); "changes of intent require your approval in the terminal" in the no-mistakes pipeline; specs are the product of "grill" sessions with the owner (#412 body; #217 "用户已定(制图轮 grilling,2026-09-04)"); release manual checklist (no evidence it was ever filled: no release issue with checklist results exists among 167 issues; v1.6.0 PR #465 carries an automated live-validation table instead).
- Trusted without human reading: code diffs. Zero GitHub reviews on 323 PRs. Agent reviewers (independent code-review, security-reviewer, architect, no-mistakes AI review) and gates (ci:check, CI matrix, release gates, evidence chain) carry the trust. PR bodies are long agent reports with evidence (commands, run ids, coverage numbers).
- Distrust rules for agents: "Don't assert repo state or past-run results ... from memory", exit-code rule, "jsdom greens are not evidence", "Build green ≠ artifact works", and "红的身份按 AssertionError 内容 + 失败文件:行号核验,不认裸退出码" (lesson 2026-10-11).
- Delegation of close-out: "收尾归档(owner 委托 agent)" on #412; repo-pedant and tasks-axi write ledgers and docs.

## How practices changed over time

- 2025-09-20: upstream AGENTS.md (83 lines) and a GitHub Project mention (yan5xu).
- 2026-05-20/21: OSS documentation overhaul (CHANGELOG, CONTRIBUTING, PR/issue templates); mattpocock/skills adapters `docs/agents/*` (issue tracker, triage labels, domain docs); CLAUDE.md as pointer to AGENTS.md.
- 2026-05-23: ADR-001..009 in one day; `docs/follow-ups.md`; `docs/strategic-plan-gap-analysis.md` (multi-reviewer plan); `scripts/ci-check.js` + `/ci-gate` skill.
- 2026-05-24: AGENTS.md content moved into CLAUDE.md.
- 2026-05-27: tracked `.claude/skills` removed; husky/lint-staged.
- 2026-06-01/02: AGENTS.md re-added; Change Annotation (tag comment) rules.
- 2026-06-07: `tasks/lessons.md`; `scripts/harness-audit.js`; RALPLAN e2e plan.
- 2026-07-25: research-doc rounds and index (TS migration, "Ralph" test campaign).
- 2026-07-31: strategic plan frozen; positioning doc.
- 2026-08-16: release-gate lessons (L7) after v1.2.0-v1.3.2 shipped broken.
- 2026-08-20: VISION.md + vision-answers; backlog.md (tasks-axi); treehouse worktree pool; no-mistakes gate doc; gh-axi/tasks-axi/chrome-devtools-axi rules; scout audit run.
- 2026-09-04/05: Wayfinder map issues (#217-#223); P1-P6 priority labels on issues.
- 2026-09-06/07: audit batch #257; done-archive rotation; repo-pedant reconcile; README audit; Spec #299 contract tests.
- 2026-09-16: CI dispatch workaround (`[20260916_Fix_373_CiDispatch]`).
- 2026-09-18: debt-marker CI gate.
- 2026-09-26: backpass instruction tuning; CLAUDE.md merged into AGENTS.md with token budget.
- 2026-09-30 to 10-06: automated ONNX ticket ladder; release evidence chain script; ADR-016/017/018.
- 2026-10-06/12: retro lessons; AGENTS.md "Branch CI validation"; ledger close-outs. Then no owner activity to 2026-12-09.

## Tried and abandoned

- Strategic plan as roadmap: `docs/strategic-plan-gap-analysis.md`, 2026-05-23 → frozen 2026-07-31 (`[20260731_StrategicPlan_Freeze]`). Replaced by follow-ups.md + CHANGELOG + ADRs, and later VISION.md. Stated reason: "不是当前活跃的路线图 ... 待执行清单从未启动" and numbers based on an old coverage scope.
- Two instruction files: AGENTS.md and CLAUDE.md swapped roles three times (2026-05-21 pointer, 05-24 content moved to CLAUDE.md, 06-01 AGENTS.md re-added) and coexisted until 2026-09-26. Replaced by AGENTS.md only. Stated reason (#428): the files "had drifted in both directions"; Claude Code now falls back to AGENTS.md.
- Tracked skills in `.claude/skills/` (2026-05-23 → removed 2026-05-27, `0dca3f0` "clean tracked skills"); skills moved to user level and `.gitignore`. Reason not stated beyond the subject.
- GBrain semantic-search sections in CLAUDE.md (setup 2026-05-21; removed 2026-09-26: "tool no longer used").
- "4-places" settings discipline (lesson L5, 2026-07-29) replaced by the schema single source (#403, 2026-09-26).
- Priority labels P1-P6 on issues: used on 50 issues around 2026-09-05..09-13; not applied to the ONNX tickets (#412-#425 carry only `ready-for-agent`). Inferred replacement: spec-internal ordering (T-numbers, "Blocked by").
- Wayfinder map issues: used once (#217, 2026-09-04/05). Not repeated; later specs used "grill" sessions recorded in the spec body.
- The audit → ledger → issue loop: used once (Aug/Sep); later backlog.md entries are only #414, #422 and two CI follow-ups. Inferred replacement: GitHub spec sub-issues.
- Research index `docs/research/README.md`: last updated 2026-07-25, abandoned as files grew from 11 to 50.
- E2E plan "pending approval" (`docs/plans/e2e-test-plan.md`): never closed; superseded by specs #259/#266.

## Claims versus evidence

- Author says "Roadmap ... In Progress / Planned: CLI mode, long audio chunking, AI streaming response" (README.md@f742a1d:281-287): contradicted by CHANGELOG 1.5.1/1.5.2/1.6.0 and code (P8).
- Author says (follow-ups.md) "接线完成：v2 下载/就绪面已接入生产启动流": the main window download button still uses the legacy modelscope path (Inferred, cited in unit of work 2); the open user bug #485 matches.
- AGENTS.md "single source of truth for all agent instructions": partly; it references local-only skills and `.omc/` files not in the repository.
- VISION "门禁只增不减": backed: e2e moved from non-blocking to blocking boot-health; thresholds rebased only with a recorded scope change (CONTRIBUTING.md@f742a1d:138); hotword gate redefined by recorded owner decision.
- VISION "战略决策记录为 ADR": backed for new decisions (ADR-015..018), not maintained for superseded ones (ADR-006/007).
- PR #257 "每票 TDD(失败测试先行)": agent claim; the follow-up commit `65262a7` exists to "push coverage past the 92% gate" after review fixes; not independently verifiable from history.
- Lesson 2026-10-06 "≥10 个实施者": author's count, partly backed by duplicate PRs (#436/#440, #457/#458) and the lesson's cited run ids; not countable from git alone.
- `docs/vision-answers.md` "114 个合并 PR": plausible (PR numbers up to #203 at that date, ~120 Dependabot PRs exist overall); not checked exactly.
- Scouting note "about 620 commits over 7 months": 621 commits confirmed; active months under the current owner are 6 calendar months (May-Oct 2026) and about 5 months of time.

## Costs, limits, and what does not transfer

- Suits: a single owner with strong opinions, a product with a clear identity that can be stated as accept/reject rules, and an agent tool stack (orchestrator, worktree pool, push gate, ledger CLI). The spec + T-ticket ladder with agent review and recorded evidence works well for large, well-specified migrations (ONNX: 13 tickets in about 10 days, with measured gates).
- Costs: heavy process text (PR bodies of thousands of characters, 3,147 tag-comment lines, 50 research docs); per-spec doc-sync passes; repeated fix rounds per ticket; tool state leaking into the repository; dependence on local, untracked tooling (`.omc`, `.zcode`, gstack, backpass, repo-pedant, tasks-axi, no-mistakes) that a contributor cannot reproduce from the repo.
- Limits: the intent check (vision + audit) was done once and not scheduled again; the ledger captured only the audit batch; status sources multiplied; user-reported bugs fall outside the spec machinery when the owner is not running a session (#485). Gates guard what was specified, not user paths a migration silently changed.
- Does not transfer: to teams with code review culture (no human review here), to projects without a release-artefact acceptance model, or where the owner cannot spend sessions answering "grill" questions; the G1 gate design shows the risk of writing gates that the product's own privacy stance makes unmeasurable.

## Notable excerpts

- VISION.md@f742a1d:39-43: "对外展示的每条命令、每个徽章、每项能力,都必须在当前版本真实可用。 / 路线图中的未来能力可以宣传,但必须显式标注为未发布,不得伪装成当前可用。"
- VISION.md@f742a1d:67: "测试与 CI 门禁是维护者的杠杆而不是负担,门禁只增不减,除非有记录在案的替代方案。"
- docs/vision-answers.md@f742a1d: "本文件是 VISION.md 的校准材料: 记录每条假设、作者裁决与理由,以及裁决如何改写草案。未来修改 VISION.md 前先读这里。"
- backlog.md@f742a1d (ledger line): "- [x] default-mode-cleanup - default_mode 死设置:读端在(useRecording/useFileTranscription)写端无(不在 ALLOWED_SETTING_KEYS)。补 UI+allowlist 或删读端。证据:§3-G/§6-5 (repo: murmur) (kind: ship) (priority: 1) (done 2026-09-06)"
- AGENTS.md@f742a1d:181-183: "`backlog.md` is the shared task ledger for all agent sessions and worktrees. Use `tasks-axi` (`add` / `start` / `done` / `block` / `ready`) for all task state — never hand-edit task lines in the ledger."
- `73f13b0` commit message: "Always-loaded instruction budget: 5479 -> 4805 / 5000 tok (148 -> 114 instructions), back within budget"
- Issue #197 body: "本 issue 集中跟踪各 ticket 关票评论中记档的遗留项,避免只活在评论里。"
- scripts/release-evidence/check-evidence-chain.js@f742a1d header: "this script walks the chain and FAILS on the first missing item — '缺项即红' is the gate's whole reason to exist."
- tasks/lessons.md@f742a1d (2026-09-26): "jsdom greens are not evidence a renderer global exists at runtime. The no-mistakes pipeline's Playwright run against the real Electron bundle caught what 17 TDD tickets did not."
- docs/strategic-plan-gap-analysis.md@f742a1d:3-5: "⚠️ STATUS: HISTORICAL SNAPSHOT (2026-05-24) ... 本文件是 2026-05-24 的战略快照，**不是当前活跃的路线图**。"
- Issue #217: "外观 = 忠实保留 x.ai 复刻(用户基于 MIT 的知情决定; ... 公开分发的风险由用户自担,已记录不再议)"

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| VISION.md as accept/reject policy, drafted from merged PRs and owner verdicts on 10 hypotheticals | P7, P6 | 2026-08-20 | Changed: written once, not cited or updated since | `VISION.md`, `docs/vision-answers.md` @f742a1d; PR #203 |
| Full-product scout audit (feature verdicts with file:line, IPC matrix, test map, recommendations) | P1, P7, P5 | 2026-08-20 | Abandoned after one run | `docs/research/2026-08-20-scout-full-audit.md` |
| Audit sections → tasks-axi ledger lines → GitHub issues → batch PR → done-archive | P1, P3, P7 | 2026-08-20/09-06 | Changed: ledger now sparse | `backlog.md`, `done-archive.md`, #246, PR #257 |
| Spec (PRD) issue + T-ticket sub-issues labelled ready-for-agent | P9, P1 | 2026-08 (#177) | In use | #412, #413, labels |
| Wayfinder decision-map issue with "Decisions so far" index | P6, P9 | 2026-09-04 | Abandoned after one use | #217-#223 |
| Owner rulings as dated issue comments at gates | P6, P10 | 2026-09 | In use | #412 comments |
| Streaming go/no-go gates G1-G3 | P7 | 2026-08-20 | Unmeasurable as written (no telemetry) | `docs/competitive-positioning.md` §8 |
| follow-ups.md with per-epic out-of-scope registration, strike-through on resolve | P3 | 2026-05-23 | In use; some items stale since May | `docs/follow-ups.md` |
| Follow-up tracker issue for leftovers in closing comments | P3 | 2026-08-19 | Closed with leftovers unrecorded | #197 |
| Debt-marker CI gate (no TODO/FIXME/HACK in code) | P3 | 2026-09-18 | In use | `scripts/check-debt-markers.js`, #382 |
| Single AGENTS.md with token budget | P4 | 2026-09-26 | In use | `73f13b0` |
| backpass session-evidence instruction tuning | P4, P10 | 2026-09-26 | Used once | PR #427 |
| lessons.md for reusable failure modes | P2, P4, P9 | 2026-06-07 | In use | `tasks/lessons.md` |
| Change-tag rationale comments in code | P6 | 2026-06-02 | In use (577 tags) | AGENTS.md "Change Annotation Rules" |
| ADRs | P6 | 2026-05-23 | In use for new; old ones stale | `docs/adr/` |
| README contract tests | P8 | 2026-09-07 | In use; roadmap not covered | `tests/unit/readme-contract.test.ts`, #299 |
| repo-pedant reconcile / "sync knowledge base" passes | P8, P12 | 2026-08 / 09-07 | Intermittent | `.azhou/repo-pedant/execution.json`, PRs #167 #175 #209 #311 |
| Local ci:check mirror + no-mistakes push gate | P10 | 2026-05-23 / 08-20 | In use | `scripts/ci-check.js`, `docs/agents/no-mistakes-gate.md` |
| Release gates on installed artefact + release evidence chain | P10, P2 | 2026-08-16 / 10-06 | In use | lessons L7, `check-evidence-chain.js` |
| Agent truthfulness rules (no memory claims, raw exit codes) | P10 | 2026-09-26 | In use | AGENTS.md, lessons |
| Worktree pool + parallel agents | P9 | 2026-08-20 | In use | `treehouse.toml` |
| Strategic plan doc as roadmap | P1, P7 | 2026-05-23 | Abandoned 2026-07-31 | `docs/strategic-plan-gap-analysis.md` |
| Priority labels P1-P6 | P1, P9 | ~2026-09-05 | Abandoned | GitHub labels |
| Release manual checklist posted to a release issue | P10 | 2026-09-06 | No evidence of use; content stale | `docs/qa/release-manual-checklist.md` |
| Research docs index | P12 | 2026-07-25 | Abandoned | `docs/research/README.md` |

## Open questions and thin evidence

- How many sessions, agents and which models wrote the code cannot be counted from trailers (only 6 tool trailers in 621 commits); the "mostly model-written" verdict rests on in-repo statements and process artefacts.
- The identity of the three owner accounts as one person is inferred from local paths and co-author trailers.
- The firstmate / oh-my-claudecode / gstack / ZCode attribution is inferred from vocabulary, branch prefixes and gitignored directory names; their configuration is not in the repository.
- Whether the owner reads diffs locally before merge is unknowable; GitHub shows no reviews.
- The #485 root cause is my inference from static code reading; I did not run the app.
- `scripts/harness-audit.js` (820 lines) purpose is clear from its header, but no record shows it was run or acted on.
- Whether the release manual checklist was executed off-GitHub is unknown; no trace in issues.
- The scouting note's "parallel follow-ups document" is `docs/follow-ups.md`; confirmed.
- Activity ends on 2026-10-12; it is unclear whether the project is paused or the owner works elsewhere.
