# rvdbreemen/OTGW-firmware

Firmware for the NodoShop OpenTherm Gateway (ESP8266 1.x line, ESP32-S3 2.x line): web UI, MQTT/Home Assistant, REST, a ported "SAT" thermostat controller; since late 2025 built almost entirely by Copilot and then Claude Code agents under one maintainer, with a very large, self-auditing management layer.

## Studied

- URL: https://github.com/rvdbreemen/OTGW-firmware
- HEAD studied: `56548a58` on `dev` (default branch), 2026-12-09 07:16 +0100, "docs(release-notes): fragments for TASK-3323 ... and TASK-3321 ... (docs only)".
- Clone: existing blob-less partial clone (`--filter=blob:none`, no checkout) reused at `/tmp/claude-1000/s/562493055157/scratchpad/repos/rvdbreemen-OTGW-firmware`; files read with `git show HEAD:<path>`. Repo size per API: 122597 KB.
- Date of study: 2026-12-09.
- Sources: full git history (8638 commits); file reads of every agent-instruction file, the process docs, ADR governance files, tests that guard docs, hooks and workflows; backlog task files read in bulk (frontmatter statistics over all 2264 task files) and about 12 read in full (TASK-3323, 2955, 2962, 3094, 3098, 3332, 1005, 480, 1740 via the readiness matrix, 3042 via its repair page). GitHub: issue list (200 of 229, newest first) with 1 issue read in full (#690); PR list (all 432 via API pagination, dates and authors only) with 5 PRs read (#405, #456, #504, #707, plus review/comment authors of #405). Sampling: Copilot-era PRs chosen at positions 1/20/60/100/150 of the Copilot-authored list; the rest chosen because they concern the management layer.
- Not visible: the private submodule `docs/sat/decisions/` (repo `rvdbreemen/OTGW-sat-decisions`, 404 to me), the build-ledger and retro directory `OTGW-field-data/` (404), the per-role agent definitions (`otgw-dev`, `otgw-architect`, `otgw-bench-tester`, ...) which are not in the repo, the Discord channels where most human direction happens, and the local gitignored ledgers (`.claude/*.local.md`).

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 6022 tracked files at HEAD; firmware `src/**/*.ino` 48937 lines, `src/**/*.h` 18502, `src/**/*.cpp` 8341, web UI `src/**/*.js` 10676; Python (tests, tools, build) 166104 lines; Markdown 377334 lines (backlog 126098, docs 212505) | `git ls-tree -r`, `git cat-file --batch \| wc -l` per pattern |
| Long-lived | First commit 2020-10-25 (`1523a33d` "Initial commit"); HEAD 2026-12-09. Active 2020-10..2024-07 at human pace (960 commits before 2025-10), near-silent 2024-08..2025-09, then 7678 commits 2025-10..2026-12 (2026-11 alone: 3086; 2026-12 first 9 days: 631) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 8638 | `git rev-list --count HEAD` |
| Authors | Robert van den Breemen (`rvdbreemen`) 7550; github-actions[bot] 448 (all "CI: update version" bumps, 2025-12-28..2026-03-29); copilot-swe-agent[bot] 231; "Claude" 194; Copilot 69; 22 other humans with 1-27 each (mostly 2020-2023) | `git shortlog -sne HEAD` |
| Mostly model-written | Co-authored-by trailers: Claude Opus 5.5 3272, Claude Sonnet 5.5 1024, Claude Opus 4.8 334, Sonnet 4.6 287, Opus 4.7 222, Opus 4.6 144, Opus 5 44; Copilot 150; copilot-swe-agent 50. Commits with a model trailer or a bot/agent author: 6354 of 8638 (73.6%); since 2025-10: 6354 of 7678 (82.8%); 2026-11: 3007 Claude-trailered of 3086; 2026-12: 629 of 631. 4185 commits carry a `Claude-Session:` trailer (103 distinct session URLs). The owner's own commits are agent commits: e.g. fix `a7d6b227` is authored "Robert van den Breemen" with `Co-Authored-By: Claude Sonnet 5.5`. Dec 2025-Mar 2026 has many owner commits with no trailer (113-385/month): those are not proven human (Copilot in an editor leaves no trailer). | `git log --format='%H%x09%an%x09%(trailers:key=Co-Authored-By,valueonly,separator=\|)'` + awk; per-month split |
| One person or tiny team | One maintainer decides (AGENT-CORE "Roles", `CLAUDE.md@56548a58:18`); one domain designer for the SAT controller ("Sergeant D") gives decisions via Discord; outside PRs since 2026-06 are a handful (13 non-owner PRs since 2026-06) | `CLAUDE.md`, PR list via API |

Verdict: qualifies on all four criteria: large, six years old with a 14-month agent era, more than 80% model-written since 2025-10 (close to 100% since 2026-10), one maintainer. Caveat: the "long-lived" part of agent management is 14 months, not six years.

Scouting notes checked: ADRs turned into CI checks (ADR-080, `evaluate.py`, `tests/test_adr_governance.py`): confirmed. AGENT-CORE block shared by three instruction files and guarded by a test: confirmed (`tests/test_agent_core_block.py`). Build ledger as the single truth: confirmed as a rule (`CLAUDE.md@56548a58:22`, `scripts/buildledger.py`), but the ledgers live outside the repo (`OTGW-field-data/_builds/`, not public). `docs/process/directive-changelog.md`: confirmed, but I found it lagging (see P8). Companion `rvdbreemen/adr-kit`: public, 7207 KB, last push 2026-11-19 (API).

## What the project is

- Product: firmware for the NodoShop OpenTherm Gateway, which sits between a room thermostat and a boiler on the OpenTherm bus; exposes a web UI, MQTT with Home Assistant discovery, REST API, a TCP serial bridge, and since 2.0 an embedded thermostat controller "SAT" ported from a Python Home Assistant component (`README.md@56548a58:1-20`; `CLAUDE.md@56548a58:73`).
- Lines: `dev` = 2.x, ESP32-S3 only, async/FreeRTOS, one `esp32-combo` image that detects PIC (classic gateway) or OT-Direct (OTGW32) at boot; `otgw-1.x.x` = ESP8266 1.x maintenance; `main` = latest public release; `release/2.x` = stable 2.x (`CLAUDE.md@56548a58:17,145-153`).
- Code: Arduino C/C++ "single translation unit" of many `.ino` files under `src/OTGW-firmware/` plus `src/libraries/` (Platform abstraction, submodules SimpleTelnet and OpenTherm), web assets `src/OTGW-firmware/data/v2.*` (`.gitmodules@56548a58`; `CLAUDE.md:73`).
- Build: `build.py` (2700+ lines) behind `build.bat`/`build.sh`, PlatformIO, machine-wide build lock, `PIO_MAX_JOBS = 4` (`build.py@56548a58:2721-2731`). Quality: `evaluate.py` (4168 lines, 45 `check_*` methods), `scripts/run_tests.py`, 492 `tests/test_*` files, web UI tests in `tests/webui/*.mjs`.
- Hardware bench: physical units on the maintainer's desk (".63" PIC classic, ".76"/".61" OT-Direct) that a dedicated bench-tester agent flashes over OTA (`CLAUDE.md:23,119-120`).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Claude instructions | `CLAUDE.md` | core rules; imports `.wolf/OPENWOLF.md` | 194 lines / 28032 B | 2026-03-11 (`e25d8b24`) | 2026-12-03 | agents (Claude trailers) on owner directives | yes, 111 commits |
| Codex instructions | `AGENTS.md` | same core block + 1.x-era rules + full Backlog.md CLI guide | 945 lines / 66004 B | 2026-03-11 | 2026-12-07 | agents | partly (core block only kept in sync) |
| Copilot instructions | `.github/copilot-instructions.md` | same core block + 1.x-era rules | 1490 lines / 69944 B | 2026-01-01 (`d8a47c7b`) | 2026-12-03 | Copilot, then Claude | partly; admits "Parts of this file below the core block were written for 1.x" (line 27) |
| Shared core block | `<!-- AGENT-CORE START ... END -->` in the three files | one rule set for every agent; "CLAUDE.md wins" | 6268 B | 2026-11-05 (`e333e6f8`, TASK-1625) | 2026-12-03 | agents | yes, test-guarded |
| Rules (always loaded) | `.claude/rules/sat-ground-truth.md`, `discord.md` | SAT source-of-truth ranking; Discord conduct | 29 / 39 lines | 2026-11-05 (TASK-1631) | 2026-12 | agents | yes |
| Rules (path-scoped) | `.claude/rules/firmware-coding.md`, `navigation.md` | coding rules; "what to read before touching code" (C4 table) | 163 / 53 lines | 2026-11-05 | 2026-11/12 | agents | yes |
| OpenWolf memory | `.wolf/` (`OPENWOLF.md`, `cerebrum.md`, `anatomy.md`, `buglog.json`, hooks) | file index, lessons, "Do-Not-Repeat", bug log, read/write hooks | cerebrum 210 lines; buglog 182 KB | 2026-05-01 (`991ccc69`) | cerebrum 2026-11-19, anatomy 2026-11-23 | agents via hooks | fading (see P4/P12) |
| Skills | `.claude/skills/*` (implement-next-task, beta-release-2x, release-2x, update-docs-2x, analyze-capture, dl-remote-telemetry, flash, ...) | procedures; the continuous work loop | 12 skills; implement-next-task 299 lines | 2026-03-28 onward | 2026-12 | agents | yes, except `/flash` (stale, see P8) |
| Commands | `.claude/commands/backlog_discord.md`, `check_otgw_issues.md` | intake from Discord, GitHub, Tweakers | 167 / 291 lines | 2026-04 | 2026-11-21 / 2026-07-05 | agents | yes |
| Subagent | `.claude/agents/otgw-device-verify.md` | on-device verification | 50 lines | 2026-07-01 | 2026-11-11 | agents | yes; the team roles (otgw-dev, otgw-architect, otgw-bench-tester, otgw-docs, otgw-webui, otgw-ux-designer, otgw-poc-dev) are named 90-370 times each in task files but defined outside the repo |
| Claude hooks | `.claude/settings.json`, `.claude/hooks/*` | bypassPermissions, `Bash(*)`; SessionStart sets `core.hooksPath`; PostToolUse runs `evaluate.py` on edits; PreToolUse blocks direct edits of task files | 3967 B | 2026-05-01 | 2026-11 | agents | yes |
| Copilot agents/skills | `.github/agents/*.agent.md` (13), `.github/skills/*` (18 dirs incl. adr, docx, pptx, canvas-design, theme-factory) | Copilot personas; generic Anthropic sample skills | 13 + 18 | 2026-02-03..2026-03-11 | 2026-02-09 / 2026-03-11 | Copilot era | no (decided for removal 2026-11-20, not done) |
| Copilot instructions (ADR) | `.github/instructions/adr.*.instructions.md` | ADR rules for Copilot | 125 / 47 lines | 2026-02-07 | 2026-02/03 | Copilot era | no |
| Task tracker | `backlog/` (Backlog.md: `config.yml`, `tasks/`, `archive/tasks/`, `milestones/`, `docs/`) | every change starts from a task; ACs; notes; Final Summary | 934 files in `tasks/` (729 Done, 49 In Progress, 24 In Review, 133 To Do); 1330 archived; IDs up to TASK-3331 | 2026-03-11 | daily | agents via `backlog` CLI only | yes |
| ADRs | `docs/adr/ADR-NNN-*.md` + `README.md` (1598 lines), `ADR-INDEX.md/json`, `.adr-kit.json` | decisions; frontmatter `binding`, `gate`, `supersedes`; adr-kit lifecycle | 311 ADR files (ADR-334 highest): 249 Accepted, 48 Superseded, 9 Proposed, 3 Rejected, 2 Amended | 2026-01-28 (`44ddefc4`, 24 retro ADRs) | 2026-12-09 | agents; acceptance quoted from the owner | yes |
| ADR governance | `scripts/adr_governance.py`, `tests/test_adr_governance.py`, `.github/workflows/adr-governance.yml`, `bin/adr-judge` in pre-commit | lint, index check, binding list = frontmatter, gates exist | 257-line script | 2026-07-04 (`38bb62b2`) | 2026-11-21 | agents | yes |
| Quality gate | `evaluate.py`, `.github/workflows/evaluate.yml` | 45 check methods incl. ADR gates; CI on PR and push to dev | 4168 lines | 2026-01-10 (`21113b11`) | 2026-12 | agents | yes, 69 commits |
| Git hooks | `.githooks/commit-msg`, `pre-commit`, `pre-push`, `post-checkout` + README | TASK id required and task file staged; prerelease bump per firmware commit; duplicate task-id refusal; adr-judge; no future-dated approval times | 5 files | 2026-05-07 | 2026-12-07 | agents (retro outputs) | yes |
| Instruction drift tests | `tests/test_agent_core_block.py`, `test_claude_md_core.py` (MAX_LINES = 230), `test_sat_ground_truth_block.py`, `test_adr_governance.py` | keep instruction files in sync and CLAUDE.md small | 73 / 63 / 103 lines | 2026-10-22..2026-11-05 | 2026-12 | agents | yes |
| Doc-vs-code tests | `tests/test_manual_generated.py`, `test_mqtt_doc_entity_counts.py`, `test_docs_no_em_dash.py`, `test_wifi_deadlink.py` | generated manual must match; doc counts must match code constants | | 2026-11-18..27 | | agents | yes |
| Directive changelog | `docs/process/directive-changelog.md` | dated maintainer directives, where each lives, what replaced what | 56 lines, 23 in force + 11 replaced | 2026-11-05 (TASK-1631) | 2026-11-28 | agents | lagging (see P8) |
| Agentic self-audit | `docs/process/agentic-setup.md` (+ `.html`, handoff, throughput, waits) | Dutch architecture description of the agent workplace, findings F1-F8, proposals TASK-1625..1636 | 30525 B | 2026-11-04 (`e04701d0`) | 2026-11-27 | Claude cloud session | refresh PR #707 open as draft; #703 closed as stale |
| Readiness matrix | `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md` | stable-release gate: each AC of TASK-1740 as MET/OPEN/ROBERT/STALE with evidence pointer; 45 open high tasks | 111 lines | 2026-12-03 | 2026-12-04 | agents | dated snapshot |
| Build ledger | `OTGW-field-data/_builds/<build>.md` via `scripts/buildledger.py` | one append-only evidence log per binary; "a fact that is not in the Log does not count" | script 278 lines | 2026-11-29 (`2c13aa13`, TASK-3176) | 2026-11-29 | agents | yes, outside repo |
| SAT decision register | `docs/sat/sergeant-d-corrections.md` + index JSON + `open-questions.md` (since `0c59f2db` in the private submodule `docs/sat/decisions/`) | numbered, immutable entries of the domain designer's decisions, verbatim quotes, links | 450 entries / 8844 lines at last public commit `f6c922fe` (2026-11-21); entries up to 588 cited later | 2026-10-22 | moved private 2026-11-21 (`0c59f2db`) | agents | yes, private |
| Retros | `OTGW-field-data/_retro/<date>.md` (outside) -> tasks (TASK-3094..3098, 3251, 3306..3310, 3331, 3332) | findings turned into hooks and rules | | 2026-11-26 | 2026-12-09 | agents | yes |
| Release-notes fragments | `docs/release-notes/unreleased/TASK-*.md` | per-task user-facing note with evidence and "not measured" | 4 files | 2026-11-26 | 2026-12-09 | agents | new |
| Repo cleanup plan | `docs/plans/2026-11-20-repo-cleanup-plan.md` + 3 inventories (docs-inventory 79633 B, 1685 doc rows) | tidy the repo without losing anything (TASK-2955) | 20187 B | 2026-11-20 | 2026-11-21 | otgw-architect / otgw-docs agents | partly executed |
| Code graph | `graphify-out/graph.json`, `GRAPH_REPORT.md` | structure queries over `src/` | 1.79 MB | 2026-07-27 (`2f7f4688`) | 2026-07-27 | tool | no (stale) |
| Big-review outputs | `.full-review/` (9 phase reports, archive), `docs/reviews/*` (68 commits), `docs/audits/*`, `.external-reviews/` | multi-agent code reviews | | 2026-01-17..2026-04 | 2026-12-05 | agents | episodic |
| Plans/specs | `docs/superpowers/{plans,specs}` (11 files), `docs/plans/` (16), `.copilot-tracking/research` (2) | design docs from plugins | | 2026-03-06 / 2026-05-26 | 2026-03-06 / 2026-07-06 | agents | superpowers and copilot-tracking stopped |
| Daily issue report | `docs/daily-issue-report.md` | scheduled scan of GitHub and Tweakers | | 2026-04-22 | 2026-07-11 | agent | dropped |
| Milestones | `backlog/milestones/m-0..m-3` | release scope in Dutch prose | 4 files | 2026-04 | m-2 2026-05-20 | agents | stale |
| CI | `.github/workflows/` build, evaluate, adr-governance, claude, claude-code-review, dependency-scan, trigger-copilot-agent, webui-chrome-leak | | 8 workflows | 2026-04..2026-11 | 2026-12-03 | agents | yes |

## How work flows

Phases (from PR and trailer counts by month, API `pulls?state=all` paginated, 432 PRs):
1. 2025-10 to 2026-03, Copilot coding agent. The owner writes a prompt (often in Dutch) in an issue or the Copilot UI; `copilot-swe-agent` opens a PR; the owner iterates in PR comments; bots review. Copilot PRs per month: 2025-12 10, 2026-01 78, 2026-02 59, 2026-03 23. Example PR #405 (https://github.com/rvdbreemen/OTGW-firmware/pull/405): original prompt in Dutch inside the PR body; 19 issue comments alternating rvdbreemen/Copilot; reviews by `chatgpt-codex-connector[bot]`, `copilot-pull-request-reviewer[bot]`, the owner approved three times; "this PR has no CI checks configured". A workflow `trigger-copilot-agent.yml` creates an issue and assigns it to Copilot with an optional persona from `.github/agents/`.
2. 2026-02-24 onward Claude Code appears (first Claude trailer `f4c8f3d8`), 2026-04 it dominates (545 Claude-trailered commits vs 7 Copilot). PRs by the owner 2026-05: 70.
3. From 2026-06, work lands by direct push on `dev`: merges fall from 304 (Jan-May 2026) to 97 (Jun-Dec) while commits double; PRs 2026-07..2026-12 are 1-13 per month, mostly outside contributors and docs PRs. CI had to be moved onto `push: dev` because of this (TASK-1626, `.github/workflows/evaluate.yml@56548a58`, comment "work lands on dev by direct push, not through a PR").

Current loop (2026-10 onward), as written:
- Intake: `/backlog_discord` (tester messages), Step 0b of `implement-next-task` (GitHub issues and PRs become tasks, deduped by URL), `/check_otgw_issues` (Discord support, GitHub, Tweakers). Feature requests from testers get label `needs-maintainer-ok` (`.claude/skills/implement-next-task/SKILL.md@56548a58:44-90,121-125`; 19 tasks in `backlog/tasks/` carry that label).
- Sizing: each task has numbered acceptance criteria written as checks ("Host test ... red on the old code, green on the fix"); epics split into subtasks (`TASK-1412.24`, `TASK-3151.1-.4`); "Sequence verifiable units" principle (`CLAUDE.md:67`). One commit per task.
- Hand-out: a coordinating session (the "coordinator") assigns tasks to role agents (assignee field: `@otgw-dev`, `@otgw-ux-designer`, ...), owns the Discord DM channel to the maintainer, announces build and push freezes; the bench-tester alone flashes hardware (`CLAUDE.md:23`, directive 2026-11-11). Parallel lanes use worktrees and are deleted after landing (`docs/guides/worktrees.md`). A separate comms session is named "BlueFlame" (PR #707 body).
- Done: ACs ticked only with evidence from the same session; bug fixes need old-vs-fix on the same reproduction; Final Summary per AC; waivers only as the maintainer's quoted words (`CLAUDE.md:21`).
- Review: inside the cycle a reviewer team of subagents "told to refute, not to approve": Opus on correctness, Sonnet lenses on project rules, test genuineness, plus SAT-register check (`implement-next-task/SKILL.md:208-223`); an architect agent reviews; a weaker model's PASS is never accepted without reading raw evidence (same file, "Models").
- Gates: hooks, `evaluate.py --quick`, tests, build lock, bench run, build ledger, `beta_publish.py`; public betas at most one per 3 hours in 07:00-22:00 on standing permission; stable release and push to `main` need a per-action "yes" by DM.

Unit of work walked end to end: TASK-3323 (Monitor graph draws no line).
1. Finding on the bench 2026-12-07 during TASK-3321; task filed with a description separating FACT and INFER (`backlog/tasks/task-3323 - ...md@56548a58`, Description; commit `1872dcae` 2026-12-07 16:12).
2. otgw-bench-tester captures the request log on unit .63 (notes 16:12); otgw-webui does code reading with `v2.js` line citations and says "NOT proven which of these held" (commit `14ef11e0`).
3. Coordinator hands it to otgw-ux-designer (notes 21:1x: "the @claude assignee was an old label"). Offline reproduction in headless Chrome against the real `v2.js`; new test `tests/webui/graph-history-retry-3323.test.mjs`: old code 3 pass 2 fail, fix 5 pass.
4. Fix commit `a7d6b227` 2026-12-07 21:31 (`fix(webui): ...`, Co-Authored-By Claude Sonnet 5.5): 4 substantive files (v2.js +18, test +73, task file, version.h) and 58 version-banner files touched by the mandatory prerelease bump (62 files total).
5. Architect review "positive, three small points"; test rerun one file per call (notes 22:3x).
6. Bench half on unit .76 build `2.0.0-beta.580+8f66a88` with ledger `OTGW-field-data/_builds/2.0.0-beta.580+8f66a88.md` (notes 2026-12-09 07:10; commit `637f455e`).
7. Final Summary: "STATE: fix shipped, task stays In Progress, AC1 and AC2 OPEN" with a numbered NOT PROVEN / NOT MEASURED list; release-notes fragment `docs/release-notes/unreleased/TASK-3323.md` (commit `56548a58`) repeats "Not measured: a 503 answer from a real unit was never provoked".
Elapsed: about 39 hours, five agent roles, six commits; the human appears nowhere in this unit except through standing rules.

Second unit, a process change: the 2026-11-04 agentic self-audit (`e04701d0`, PR #696) listed findings F1-F8 with tasks TASK-1625..1636; on 2026-11-05 F1 (instruction files contradict each other) was fixed by the AGENT-CORE block and its drift test (`e333e6f8`), F2 (CI blind to dev) by `0e1abb52` ("the first push-run found a hidden red ADR-lint at once", `agentic-setup.md@56548a58` F2 row), F4 (rules grow in layers) by TASK-1631 slimming CLAUDE.md 690 -> 184 lines (`243f14d7`). The audit doc records each finding's resolution in place ("opgelost in TASK-1625, 2026-11-05") per its own update rule (section 11).

## Findings by problem

### P1 Cannot tell what is done

What they do: (a) Backlog.md task files with AC checkboxes, statuses and Final Summaries are the status store; the CLI, TUI or web board renders them (`backlog/config.yml`). (b) For a release gate, an agent compiles a dated readiness matrix from the task files and git: `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md` lists each AC of the gate task TASK-1740 as MET / OPEN / ROBERT / STALE with "What proves it", owner, evidence location and blocker, then 45 open high-priority tasks with "Code on dev" (last non-docs commit naming the task) next to status. It states "A task title is never taken as proof: every Done below was read from the AC ticks and the notes." (c) Per build, the ledger file is the "single truth" of what was soaked, benched and waived (`CLAUDE.md:22`; `scripts/buildledger.py` docstring). (d) Status reports must quote `git rev-parse --short HEAD` taken after the command, "Never report from the plan" (`CLAUDE.md:29`, retro 2026-11-26, `f0b073eb`).
Evidence the problem is real here: the matrix itself found task status out of step with code: "`To Do` with code on dev (for example TASK-3151.x, TASK-3143, TASK-3192) means commits exist but the task file was never moved"; "`In Progress` with all ACs ticked (TASK-2968 7/7)" (matrix section 3). Retro 2026-12-09 finding 2, quoted in TASK-3332: "16 tasks reopened on 7 Dec, 17 of 41 close proposals refuted, commit 5881e7974 ticked TASK-3282 AC6 and AC7 on a coordinator order with the literal text unmet"; no hook checks a Done transition yet (TASK-3332 is To Do). Commit `091170d9` (2026-12-07) is an AC audit across 30 task files of "triage closures". Archived To Do tasks (43) such as TASK-1005..1007 whose work landed in `38bb62b2` (PR #670 "proves TASK-1004 WS2/3/6") but whose status was never updated.
Cost: the matrix is a hand-run, point-in-time file (5 commits 2026-12-03..04, none since); section 5 already carries "(relayed)" facts not in the repo. Every status read is an agent's re-derivation.
Where it breaks: the board shows what agents wrote; without the evidence audit it over-reports Done. The ledger and register are outside the public repo, so this view is only complete on the maintainer's machine.

### P2 A fix keeps coming back

What they do: old-vs-fix reproduction as the bug-fix rule (`CLAUDE.md:123-139`), "A host test that re-implements the code under test ... proves nothing"; binding ADRs must have a CI gate (ADR-080, `docs/adr/ADR-080-...md@56548a58`, written after a review found 19 accumulated `String` uses violating "binding" ADR-004); recent gates compile the real code and are mutant-checked (ADR-201 gate `tests/test_board_detect_persist_gate.py` "fails on a mutant that persists a no-PIC verdict"; ADR-217, ADR-242 likewise, `CLAUDE.md:88-91`); `.wolf/cerebrum.md` "Do-Not-Repeat" entries; per-firmware-commit prerelease tag so testers can A/B builds; a pre-push check added because "A rebase or restack runs no commit hooks and can drop a bump" (`.githooks/README.md`, TASK-3306).
Evidence of recurrence: combo board detection flip-flopped: ADR-160 -> ADR-164 (`9c29e33c` 2026-07-04) -> code changed in `2a820ac11` (TASK-1031, 2026-07-09) with "ADR-164 was never updated" -> ADR-201 (2026-10-25) -> made binding with a gate 2026-11-01 (`159f4717`); `d7a34f4a` 2026-06-29 "revert boot-hang reorder; restore alpha.288 persist-once detect". REST concurrency limit moved four times: single-flight (TASK-1014) -> 2 in flight (ADR-165) -> device-reported up to 4 (ADR-300, 2026-11-26) (`directive-changelog.md` Replaced table). `b28e0059` 2026-11-22 "PSRAM ring before the recorder init again (regression of TASK-3026)". 24 revert commits overall; regression-keyword commits per month rise with volume (2026-11: 333), but many are bench "regression run" notes, not regressions.
Cost: every firmware commit touches ~58 version-banner files (`a7d6b227`: 62 files, 4 substantive), which makes "files most touched by fix commits" useless as a metric (MQTTstuff.ino 497, every `.ino` about 473-497).
Not measurable from the repo: how often a given bug returned, because tasks rather than issues carry bug history and IDs were renumbered once (see P9).

### P3 Deferred things vanish

What they do: deferred work becomes a task with milestone 2.1.0 (115 active tasks, 65 To Do) or label `parked` (19); the cycle rule "A finding you cannot fix within the task becomes its own task" (`implement-next-task/SKILL.md:223`); the design principle "If the future concern is real, it belongs in a backlog task, not a code comment" (`CLAUDE.md:60`); final summaries end with "NEXT:" and "NOT done" lists (TASK-3323); waivers must name "a follow-up task id or 'none'" (`CLAUDE.md:21`); milestone file m-2 lists "Uitgesteld naar v2.1.0" with reasons.
Evidence it still happens: 43 To Do and 2 In Progress tasks sit in `backlog/archive/tasks/` (frontmatter count). Some were moved there inside an unrelated commit: TASK-1005 etc. were renamed into the archive by `57177d91` 2026-07-31 "fix(ntp): stop feeding the SNTP module ...". The repo cleanup decision D4 ("remove the 17 generic Copilot skills") and D5 ("untrack .claude/*_last_checked.txt"), both accepted by the maintainer on 2026-11-20 (TASK-2955 notes), are not done at HEAD: `.github/skills/` still has 18 entries and `.claude/discord_last_checked.txt` is tracked. Plan finding F8 (graphify stale) has no fix at HEAD. TASK-2962 (retire `/flash`) was filed the same day and moved to milestone 2.1.0.
Cost: the archive is needed for board speed (TASK-1599 archived 1250 Done tasks on 2026-11-04, `3dd6efdb`), but 729 Done tasks have since piled up again in `tasks/`.

### P4 The instructions keep growing

What they do: two deliberate slimmings of CLAUDE.md; content moved to path-scoped `.claude/rules/` and `docs/guides/`; a line budget enforced by a test; a directive changelog so "The running instruction text states only the rule in force; the history lives here" (`directive-changelog.md:3-6`).
Evidence (CLAUDE.md lines per commit, `git show <c>:CLAUDE.md | wc -l`): 627 (2026-03-11) -> 928 (2026-04-11) -> 194 (2026-04-12, `da086ae6` "Compact CLAUDE.md from 928 to 194 lines; detailed CLI reference moved to guide") -> 243 (2026-05-01) -> 483 (2026-06-10) -> 581 (2026-09-27) -> 690 (2026-11-05) -> 184 (2026-11-05, `243f14d7` TASK-1631) -> 194 (HEAD). The first compaction regrew 3.5x in seven months; the second added `tests/test_claude_md_core.py` with `MAX_LINES = 230`.
The line budget is being met by longer lines: bytes went 21436 (`243f14d7`) -> 24709 (2026-11-14) -> 28032 (HEAD), +31% in 34 days at +10 lines; the AGENT-CORE block went 2771 -> 6268 bytes (2.3x). Always-loaded rules grew too: sat-ground-truth.md 5845 -> 8224 B, discord.md 3461 -> 5865 B. Adding `@.wolf/OPENWOLF.md` (135 lines) and the instruction to read `.wolf/cerebrum.md` (210 lines) every session puts the effective per-session load well above the 194 lines.
AGENTS.md (945 lines) and `copilot-instructions.md` (1490 lines) were never slimmed; they carry the core block plus large 1.x-era sections, with a precedence clause instead of cleanup ("where they disagree with CLAUDE.md, CLAUDE.md wins", core block line 15; copilot file line 27). The self-audit named this: F4 "Regels groeien als lagen bij. 673 regels, 14 directives, vervangen regels blijven staan" (`agentic-setup.md` section 8).
Cost: 111 commits on CLAUDE.md, 58 on AGENTS.md, 44 on Copilot instructions; most December commits to these files are one-rule additions from maintainer DMs or retros.

### P5 Cannot tell which part a change belongs to

What they do: C4 docs (`docs/c4/`, 20 files, refreshed against 2.0.0 code in TASK-1239) and a path-scoped rule table "what to read before touching code" (`.claude/rules/navigation.md@56548a58`); "If you cannot name the C4 component that owns the code you are about to change, read `docs/c4/c4-context.md` first" (`CLAUDE.md:75`); ADR frontmatter lists `components` and `symbols` (ADR-201); graphify graph for "what calls X"; `.wolf/anatomy.md` file index; Copilot "ADR Hotspots" list (copilot-instructions.md:43-56).
Where it breaks: graphify output is from 2026-07-26 ("668 src commits have landed since", cleanup plan F8, still true at HEAD), yet CLAUDE.md:180 tells agents to query it first. Problem visibility: weak in the repo; no measured misplacement.

### P6 Decisions do not persist

What they do, three layers: (1) ADRs, immutable once Accepted ("supersede, never edit", `CLAUDE.md:179`), with machine-readable frontmatter (`status`, `binding`, `gate`, `supersedes`, `superseded_by`), adr-kit lifecycle with four gates, governance lint and index check in CI; 311 ADRs, 48 superseded, 84 added in 2026-11 alone (`git log --diff-filter=A` per month, first appearance of each ADR number: 2026-06 43, 2026-10 26, 2026-11 84, 2026-12 22). (2) The SAT decision register: numbered, never rewritten entries with the designer's words verbatim, a Discord link, comparison with the reference code and the firmware, the task it drives, what stays open; a later entry names the one it changes (450 entries in 30 days, 8844 lines at `f6c922fe`; rule in `.claude/rules/sat-ground-truth.md`); every SAT plan must name the entries it relies on and a reviewer checks the diff against all of them (`implement-next-task/SKILL.md:218-219`). (3) The directive changelog for maintainer process directives, with an "in force" and a "replaced" table.
Gate on fabricated decisions: commit-msg refuses a `docs(adr)`/`docs(skill)` subject naming "Robert" or "Accepted" whose time is later than the author date (TASK-3098, `aaf69458`); attributed times must be quoted verbatim with message id (TASK-3094). Inferred: agents had written approval times that had not happened yet.
Problem visible: the SAT source-of-truth ranking itself was reopened twice in 37 days (2026-10-22 pinned thermo-nova code ranks above our firmware; 2026-11-21 "our implementation is leading" ADR-292; 2026-11-28 always compare with the latest 5.x release) (`directive-changelog.md`). ADR-201 body says "Guideline-level per ADR-080: no evaluate.py gate" while its frontmatter says `binding: true` with a gate: the immutable body went stale when the decision's status changed (`docs/adr/ADR-201-...md@56548a58`, frontmatter vs Status section). Entry 450 corrects entry 448 because ADR-236 was Proposed not Accepted.
Cost: decision volume is high (84 ADRs a month); the register moved to a private repo on 2026-11-21 (`0c59f2db`, maintainer directive: "the SAT decisions are no longer publicly readable"), so public files "refer to entries by number and never quote them".

### P7 The product drifts from the intent

What they do: the owner's wishes arrive as dated directives quoted verbatim (often Dutch) in task descriptions (TASK-2955: "Kan je het repo ... kritisch laten doornemen ..."); feature-parity matrices against reference products (`backlog/docs/sat-feature-completeness-matrix.md`, 2026-04-09, FULL/PARTIAL/MISSING/N/A per feature; `docs/guides/OT_THING_FEATURE_PARITY.md`, 2026-05-08, COVERED/GAP/ADVANTAGE/REMOVED, with an "Update 2026-11-07" note when the scope changed); the SAT domain designer is ground truth and every behaviour change to boiler control waits for his OK; testers' wishes get `needs-maintainer-ok`.
Where it breaks: milestone `m-2 - v2.0.0.md` (last changed 2026-05-20) still lists "Backwards compatibility voor ESP8266 gebruikers" as a scope rule while `dev` became ESP32-S3 only (ADR-127; build workflow esp32-combo only since `c5af7841` 2026-11-14). The SAT parity matrix was never updated after its single commit `85c29c77`, and its premise (Python SAT is the target) was replaced by "our implementation is leading". Readiness matrix row 1: "The ADR-319 text on dev still says 12 counted hours ... while Robert answered 6 hours (register entry 587)".

### P8 Documents drift from the code

What they do: tests that tie docs to code or to each other: AGENT-CORE identical in three files and containing named rules; binding-ADR list in CLAUDE.md equals frontmatter and equals the AGENTS.md block (`tests/test_adr_governance.py:165-172`); CLAUDE.md pointers must exist; generated manual must match chapters (`test_manual_generated.py`, after the hand-kept manual "drifted"); MQTT doc counts must equal code constants (`test_mqtt_doc_entity_counts.py`); `evaluate.py` fails when the SAT reference snapshot commit differs from the rule; "Fix the doc, not the identifier" (`CLAUDE.md:61`); periodic repo audits (TASK-2955 found dangling paths F4 in copilot-instructions, AGENTS.md, WEBSOCKET_FLOW, fixed in `590d1dd4`).
My own checks at HEAD:
- Holds: binding ADRs in CLAUDE.md (10) = Accepted ADRs with `binding: true` in frontmatter (ADR-088, 091, 097, 101, 146, 177, 201, 217, 239, 242); two Superseded ADRs (122, 124) also carry `binding: true`. `PIO_MAX_JOBS = 4` matches "at most 4 compiler jobs". `v2.js` follows `rest_max_inflight` and starts at 2 (`v2.js:16,2511-2512`) as the core rule says.
- Stale: CLAUDE.md:83 says ADR-091's gate is "WARN for one release, TASK-480 promotes to FAIL"; TASK-480 is Done (archive) and `evaluate.py` `check_design_system_drift` reports FAIL ("Grace release complete (TASK-480)"). The test guards list membership, not the text.
- Contradiction inside CLAUDE.md: line 117 "never `python build.py`" vs line 149 push policy "the build verifies (`python build.py` returns exit 0 ...)".
- `.claude/skills/flash/SKILL.md` (only commit `ac536544` 2026-04-17) runs `python build.py` and `python flash_esp.py` with a hard-coded `D:\Users\Robert\...` path, breaking two hard rules; found 2026-11-20 (cleanup plan F2), still present; mitigated only by `disable-model-invocation: true`.
- `docs/process/directive-changelog.md` (last commit 2026-11-28) has no row for the core-block directives added later or around it: build ledger (2026-11-29), waiver format (2026-12-02), TLS rule ADR-218 (2026-12-03), status reports quote `git rev-parse` (2026-11-26), DM-default per batch (2026-11-26), Dutch answers in #nederlandse-ondersteuning (2026-11-21): grep for ledger|waiver|rev-parse|TLS|Dutch returns 0. It also lists "2026-10-29 Open questions go to Robert interactively" under "in force", although CLAUDE.md:63 says that route was replaced on 2026-11-12 by DM only (TASK-1829).
- `.wolf/cerebrum.md` header "Last updated: 2026-08-23" above entries dated 2026-11-14.
- `graphify-out/` from 2026-07-26, one commit, while CLAUDE.md tells agents to query it first.
- `docs/process/agentic-setup.md` on dev is a 2026-11-04 snapshot (7 binding ADRs, CLAUDE.md 673 lines); the refresh is an open draft PR #707 after #703 was closed because "it showed the setup of 15 November, its base was far behind dev" (https://github.com/rvdbreemen/OTGW-firmware/pull/707).
Cost: drift tests exist only where drift already bit; each is a new file and a CI cost; the copilot and AGENTS files are deliberately left stale behind a precedence clause.

### P9 Work is badly sized or handed out

What they do: role agents with exclusive powers (only the bench-tester flashes; only the main session bumps, commits, pushes; subagents never commit); a machine-wide build lock and "One build at a time on this machine across all sessions and worktrees" (`CLAUDE.md:118`; TASK-1488, `09f8c017`); announced build and push freezes; one worktree per live session; lanes deleted after landing ("Finish every lane", `CLAUDE.md:26`); "Touch only your own branches and worktrees: another session's local commits, dirty tree or branch go to the coordinator"; model routing by work type (Sonnet implements, Haiku runs and quotes, Opus reviews).
Evidence of the problem: duplicate task IDs from parallel worktrees: on 2026-11-25 "29 task IDs existed twice (59 files ...)"; renumbering in `78571bc2`, mapping page `docs/process/backlog-id-repair-2026-12-03.md`, pre-commit and pre-push checks because "two worktrees that do not see each other's file pick the same next id and a rebase runs no pre-commit hook" (`.githooks/README.md`). The cleanup plan found 26 landed-but-undeleted local branches, 13 to archive, several dirty worktrees owned by other sessions, and "The local `dev` in the main tree is 328 commits behind origin/dev" (plan F7). Cadence was changed twice in two days: "build/push/post once every 4 firmware tasks" (`d5963ae8` 2026-10-29) replaced by per-task bench (`8bc7d3c6` 2026-10-30). Assignee labels go stale ("the @claude assignee was an old label", TASK-3323 notes).
Cost: about 5.7 distinct Claude sessions per day in Nov-Dec (distinct `Claude-Session` trailer URLs per day; max 12); commits at every hour of the day (00:00-04:59 author time hold 471 of 3717 commits since 2026-11-01).

### P10 Cannot trust the output

What is trusted versus checked, as written: "Done needs evidence" from the producing session; old-vs-fix; "A weaker model claims PASS more easily. Never accept a subagent's verdict on its own: read the raw evidence yourself" (`implement-next-task/SKILL.md`, Models); reviewers instructed to refute; "Explain the number" (noise floor, limiter, run count) (`CLAUDE.md:66`); SAT claims need a `file:line` opened in the current session and "A claimed difference ... is published only after a second reader has opened both citations and tried to refute it" (`sat-ground-truth.md`); "start-up sequence and suppression mechanism are the known hallucination hot spots"; the build ledger refuses facts not logged; publish script refuses a zip whose githash differs from HEAD (`agentic-setup.md` section 6).
Evidence that the distrust is warranted: retro 2026-12-09 "17 of 41 close proposals refuted" and 16 reopened tasks (TASK-3332); retro 2026-11-26 "overnight soak 0 of 247 samples connected" (TASK-3094) — a soak that counted as evidence had no MQTT connection; the TASK-2954 heap bench "where one build version label covered three different commits" (`CLAUDE.md:66`); PR #707 says its refresh re-tested "2,207 earlier claims ... with 206 corrections, 5 of them refutations" of the earlier description.
Human review: the maintainer reads DMs that each carry one decision with options and a recommendation, and gives per-action yeses for hard stops; he does not review diffs (no PRs on dev since 2026-06). See "What the human reads".

### P11 Overwhelm over time

What they do: move the maintainer out of the loop and into a queue: all questions go by Discord DM via the coordinator, one per message, with options, consequences and a weighed recommendation; "Keep working on what is not blocked while you wait" (`CLAUDE.md:63`; route changed from interactive to DM on 2026-11-12, `1a4c0a48`). Standing permissions: push to `dev` and `otgw-1.x.x`; public betas by the coordinator in a window (2026-11-14 "Ik wil dat je de release van een beta gewoon uitvoert"); auto-advance to the next task without asking. A dated directive changelog and an agentic self-audit document as orientation. Throughput was measured (`docs/process/agentic-throughput-2026-11-05.md`, `tests/test_agentic_throughput_waits.py`).
Evidence: 3086 commits in 2026-11 (about 100 per day), around the clock; 758 task files added to `backlog/tasks/` in 2026-11; 84 ADRs in 2026-11; 1016 Markdown files added in 2026-11 (`git log --diff-filter=A` on `*.md`). The maintainer's 2026-11-20 request to tidy the repo ("het kan zijn dat over de tijd nogal rommelig is geworden") became a two-phase epic still In Progress at HEAD.
Where it breaks: the human's view is the DM stream plus generated snapshots; Inferred: the volume makes direct reading of the repo impractical, which is why every view is agent-built.

### P12 Document sprawl

Evidence: 3086 Markdown files at HEAD; Markdown added per month: 2026-04 721, 2026-10 456, 2026-11 1016, 2026-12 (9 days) 200. Parallel homes for the same kind of document: `docs/plans`, `docs/superpowers/plans`, `docs/superpowers/specs`, `docs/design`, `docs/research`, `docs/sat/research`, `backlog/docs`, `.copilot-tracking/research`; reviews in `docs/reviews` (68 commits), `docs/audits`, `.full-review`, `.external-reviews`; evidence in `docs/evidence` (screenshots, PNGs committed) and outside in `OTGW-field-data`; 762 files of simulation output under `docs/sat/sim-hp-lowload/`. Root carries `CLAUDE.md`, `AGENTS.md`, `.wolf/`, `graphify-out/`, `.full-review/`, `.copilot-tracking/`, `.external-reviews/`.
What they do: a single cleanup epic with a 1685-row docs inventory (`docs/plans/2026-11-20-repo-cleanup/docs-inventory.md`), rules "Nothing is lost" (archive tag before deletes), stubs at old paths when a published note or an Accepted ADR cites them; executed commits C4, C6.1-C6.7, C7 on 2026-11-21 (e.g. `2cfa6723` "one plans folder"), branch steps on 2026-12-07; task still In Progress with 4 of 5 ACs open.
Where it breaks: dated snapshot files (`readiness-matrix-2026-12-03`, `backlog-id-repair-2026-12-03`, `agentic-throughput-2026-11-05`) accumulate; each new problem gets a new file.

### Other: Single-workstation coupling and hidden state

The self-audit F3: hooks with `cd 'D:/...'` and `|| true`, bench IP and COM port, webhook, Discord MCP, people file and ledger all local; "Alles draait met `bypassPermissions` en `Bash(*)`" (`agentic-setup.md` section 8). Partly fixed by TASK-1627/1632 (portable hooks, `scripts/alpha_ledger.py` rebuilds the ledger, `docs/guides/second-machine-setup.md`). Still at HEAD: `.claude/settings.json` `"defaultMode": "bypassPermissions"`; `/flash` skill with a drive path; build ledger, retros and SAT register outside the public repo.

No evidence found for: none of P1-P12 lacked evidence.

## Intent and status: the hypothesis

The repository does most of the hypothesis, in pieces, and run by agents:
- Written wishes and decisions: maintainer directives are quoted verbatim with date and DM id into tasks, CLAUDE.md and the directive changelog; the domain designer's decisions go into the numbered register before implementation; architecture into ADRs with frontmatter.
- Investigating each for fit: for pattern-level decisions, ADR-080 turns them into gates in `evaluate.py` or tests (10 binding ADRs, each with a named gate; governance test fails if the list and frontmatter differ). For SAT, every plan names the register entries it relies on and a reviewer checks the diff against all entries; field captures are replayed through both implementations. For reference products, feature-parity matrices (SAT completeness matrix, OT-Thing parity) record FULL/PARTIAL/MISSING per feature.
- Checklists that show where things stand: task ACs; the stable-2.0.0 readiness matrix (MET/OPEN/ROBERT/STALE per gate criterion, with "What proves it", "Evidence location", "Not verified" columns); the agentic self-audit's finding table with "opgelost in TASK-NNN" per row; per-build ledger STATUS block with "NOT verified".
How well: the gate-backed part (binding ADRs, core-block tests) holds at HEAD by my check. The prose-backed parts drift: parity matrices were written once (SAT matrix single commit 2026-04-09) and overtaken when the intent changed; the milestone intent file is stale; the readiness matrix is a dated snapshot rebuilt by hand; the directive changelog lags the rules it indexes. The strongest status artefacts are produced on demand by an agent that re-derives state from task files and git and marks what it did not verify, rather than maintained continuously.
Over time: intent capture moved from Copilot PR prompts (2026-01..03) to Backlog tasks (2026-03-11) to ADR gates (2026-04-19 ADR-080) to verbatim-quoted directives and registers (2026-10/11) to an evidence ledger (2026-11-29). Nothing of this was dropped; each layer was added.

## Instruction files in detail

| File | Date | Lines | Bytes | Event |
|---|---|---|---|---|
| `.github/copilot-instructions.md` | 2026-01-01 | 172 | | created (`d8a47c7b`) |
| | 2026-01-28 | 656 | 25162 | after 24 ADRs documented |
| | 2026-02-28 | 892 | | |
| | 2026-03-11 | 1519 | | Backlog.md guidelines added |
| | 2026-03-12 | 1423 | | "Refactor duplicated ADR guidance into a single canonical source (#485)" |
| | 2026-11-05 | 1485 | | AGENT-CORE block |
| | HEAD | 1490 | 69944 | |
| `CLAUDE.md` | 2026-03-11 | 627 | | created with Backlog.md guidelines (`e25d8b24`) |
| | 2026-04-11 | 928 | 42125 | |
| | 2026-04-12 | 194 | 7894 | compaction 1 (`da086ae6`) |
| | 2026-06-10 | 483 | 34949 | |
| | 2026-09-27 | 581 | 47544 | |
| | 2026-11-05 | 690 | 69880 | before compaction 2 |
| | 2026-11-05 | 184 | 21436 | compaction 2 (`243f14d7`), test budget 230 lines |
| | HEAD | 194 | 28032 | |
| `AGENTS.md` | 2026-03-11 | 627 | | created |
| | 2026-04-27 | 841 | | "TASK-457 add Codex repository guidance" |
| | 2026-10-23 | 902 | 48136 | |
| | HEAD | 945 | 66004 | never compacted |

Structure and layering at HEAD:
- CLAUDE.md: OpenWolf import (`@.wolf/OPENWOLF.md`), then the AGENT-CORE block (11 bullets: lines, roles, DM default, tasks, done needs evidence, build ledger, flashing, firmware rules, versions, finish lanes, gates, Discord, status reports), then Tasks, Design Principles (10, several tagged "maintainer directive <date>"), project rules pointer, ADR list (test-guarded), build/flash rules, bug-fix rule, push policy, release flows, versions/worktrees, ADR kit and graphify, and a "Where the rest lives" table naming when each file loads.
- Always-loaded rules: `sat-ground-truth.md` (a test-guarded block shared with AGENTS.md), `discord.md`. Path-scoped: `firmware-coding.md` and `navigation.md` with `paths:` frontmatter, checked by `test_scoped_rules_have_paths`.
- On-demand guides: `docs/guides/agent-build-and-bench.md` (265 lines), `versioning-policy.md`, `worktrees.md`, `backlog-cli.md`, `pr-checklist.md`.
- Skills hold procedures (release, beta, docs, the work loop), each saying "CLAUDE.md stays authoritative ... where they disagree, CLAUDE.md wins, with one deliberate exception" (`implement-next-task/SKILL.md:16-21`).
- Plugins referenced but not in the repo: adr-kit (`/adr-kit:*`, `.claude/adr-kit-guide.md` copied from the plugin), superpowers (`superpowers:verification-before-completion`, `CLAUDE.md:51`), OpenWolf, graphify.
How kept small: moving text out (to rules, guides, skills, the directive changelog); a line-count test; one shared block instead of three diverging ones; "CLAUDE.md wins" precedence. Why it still grows: each maintainer DM, retro finding or ADR acceptance adds a clause to the core (December commits `2662b801` waiver, `af5b111a` ledger, `5cd6033d` TLS, `149b7109` Serial), and the line budget invites long lines.
What was moved out: the Backlog CLI reference (to `docs/guides/backlog-cli.md`, 2026-04-12); SAT ground truth, Discord rules, firmware coding rules, navigation table, build/bench, versioning, worktrees (2026-11-05); history of superseded directives (to `directive-changelog.md`).

## What the human reads and what is trusted

- Reads: Discord DMs from the coordinator, one decision each with options and a recommendation; answers are quoted back with DM ids into tasks and ADRs (e.g. ADR-242 "Robert: B, DM 1571427835682234442", commit `000ba163`). Hard stops (stable release, PIC flash, push to `main`, force-push, merging someone else's PR) need "his explicit yes for that one action, as a reply to a DM that names the action and its target; a general 'go on' is no confirmation" (`CLAUDE.md:18`).
- Accepts ADRs: ADRs move to Accepted only on his recorded answer ("ADR-300 Accepted (Robert, 2026-11-26, relayed)", `d5f4c5ac`); agents may only propose.
- Waivers: only his own words, quoted with the AC text, remaining risk and follow-up (`CLAUDE.md:21`).
- Trusted without his reading: pushes to `dev`, public betas in the window, task closure with evidence, everything in the loop. Agents are trusted against each other rather than by him: role separation, refuting reviewers, raw-evidence rule, ledger, hooks.
- Author says (cerebrum, User Preferences): "Settings page layout is the maintainer's design ... Do not restyle Settings navigation without his explicit OK" after a tester-driven change was reverted (TASK-1312 -> TASK-1326). The repo backs this with the revert task and the `needs-maintainer-ok` rule.

## How practices changed over time

- 2020-10 to 2024-07: human-written firmware with outside contributors; PRs from humans; no management files.
- 2025-10-18: first Copilot coding-agent commit (`f4fd89d8` "Initial plan").
- 2025-12-28 to 2026-03-29: github-actions bot commits 448 version bumps ("CI: update version"); dropped with the release workflow (`8c92d7fd` 2026-03-28), replaced by local `bin/bump-prerelease.sh` and the pre-commit bump hook (2026-05-07, `17cf05e5`).
- 2026-01-01: `.github/copilot-instructions.md` created; 2026-01-10 `evaluate.py`; 2026-01-28 ADRs start (24 retro ADRs, PR #388).
- 2026-02: Copilot skills and 13 agent personas imported (`.github/skills`, `.github/agents`); ADR workflows that opened Copilot issues to write missing ADRs (`adr-agent.yml`, `adr-compliance.yml`).
- 2026-02-24: first Claude-trailered commit. 2026-03-11: Backlog.md adopted, CLAUDE.md and AGENTS.md created (`e25d8b24`). 2026-03-19: ADR workflows removed (PR #504 by Copilot, no reason given). 2026-03-28: release and CI build workflows removed; release by skill.
- 2026-04: Claude dominant; 2026-04-12 CLAUDE.md compaction 1; 2026-04-19 ADR-080 (gates for binding ADRs) and `pr-checklist.md`; 2026-04-22 Claude GitHub workflows; 2026-04-25 adr-kit plugin; 2026-04-30 `.full-review` multi-agent review.
- 2026-05-01: OpenWolf installed; backlog MCP guard hook; 2026-05: owner PRs peak (70), "prefer Backlog MCP" in AGENTS.md (`103d2f69` 2026-05-03) then flipped to CLI-only (`2edd6ac5` 2026-05-08) after "it indexes one worktree and serves stale state".
- 2026-05-26 to 2026-07-06: superpowers plans/specs; 2026-06: direct pushes to `dev` replace PRs; 2026-06-20 branch model (dev = 2.0.0).
- 2026-07-04: repo-local ADR governance lint and CI. 2026-07-11: last daily issue report. 2026-07-27: graphify committed once.
- 2026-10-14..10-25: directives on reuse, the continuous loop (`/implement-next-task`, 2026-10-20), SAT ground truth and the decision register (2026-10-22/23), Sergeant D question pacing (2026-10-24/25).
- 2026-10-29: build lock and job cap; open questions to the maintainer with a recommendation.
- 2026-11-01: ADR binding from frontmatter enforced; release flows for 2.x. 2026-11-04: agentic self-audit; 1250 Done tasks archived. 2026-11-05: AGENT-CORE block, CI on push to dev, CLAUDE.md compaction 2, directive changelog, Step 0b GitHub sweep. 2026-11-11: only the bench-tester flashes. 2026-11-12: questions only by DM. 2026-11-14: standing permission for betas. 2026-11-20: repo cleanup epic; "Explain the number". 2026-11-21: SAT register private. 2026-11-25/26: duplicate-ID repair and checks; first retros turned into hooks. 2026-11-29: build ledger. 2026-12-02: waiver format. 2026-12-03: readiness matrix. 2026-12-07/09: retros add pre-push bump check and propose a Done gate.

## Tried and abandoned

- Copilot coding agent as main worker (PRs from issues, persona workflow): 2025-10 to 2026-05 (197 Copilot PRs, plus one in 2026-07, #671). Replaced by Claude Code sessions pushing to `dev`. Reason not stated; Inferred from timing: Claude took over 2026-04 and the PR route ended with direct pushes. Personas and generic skills remain unused (decision D4 to remove them, 2026-11-20, not executed).
- LLM ADR-compliance workflows (`adr-agent.yml` opened Copilot issues for missing ADRs; `adr-compliance.yml` commented on PRs): added 2026-02, removed 2026-03-19 (`a5a8af5d`, PR #504 https://github.com/rvdbreemen/OTGW-firmware/pull/504, body gives no reason). Replaced by deterministic gates: ADR-080 (2026-04-19), adr-governance lint (2026-07-04), adr-judge pre-commit.
- CI version-bump bot (448 commits) and release workflow: 2025-12-28 to 2026-03-28, removed (`8c92d7fd`, `7bcfcff5`); replaced by local bump script plus hooks.
- Backlog MCP server as primary interface: enforced by a PreToolUse hook that blocked the CLI on 2026-05-01 (`ab5fba58` "enforce Backlog.md MCP-over-CLI via PreToolUse + commit-msg hooks"), "prefer Backlog MCP" in AGENTS.md 2026-05-03 (`103d2f69`), CLI-only rule recorded 2026-05-05 (`09b44da6`), hook's CLI-blocking section removed 2026-05-08 (`2edd6ac5`). Stated reason (AGENTS.md:35; CLAUDE.md:36 says it more briefly): the MCP server "indexes only one worktree and serves stale cached task state across worktrees (verified 2026-05-05)". AGENTS.md kept preferring MCP until TASK-1625 (2026-11-05), whose test now forbids the phrases. The hook was repurposed to block direct task-file edits.
- Daily issue report file: 2026-04-22 to 2026-07-11 (22 commits); replaced by intake steps in the work loop (Step 0b, TASK-1637, 2026-11-05) and `/check_otgw_issues`.
- Batch cadence (build and publish after every 4 tasks): 2026-10-29, replaced 2026-10-30 by per-task bench test.
- Interactive CLI questions to the maintainer: 2026-10-29 rule, replaced 2026-11-12 by DM only (TASK-1829).
- Superpowers plans/specs folder: 2026-05-26 to 2026-07-06, no later files; Inferred: plans moved into backlog task plans and `docs/plans`.
- `.copilot-tracking/research`: one day (2026-03-06).
- Public SAT decision register: public 2026-10-22 to 2026-11-21, then private submodule (maintainer directive; content stays in history).
- SAT parity with the Python reference as the target: matrix 2026-04-09; ranking with thermo-nova code second 2026-10-22; replaced 2026-11-21 by "our implementation is leading".
- OpenWolf and graphify: not formally dropped, still named in CLAUDE.md, but `cerebrum.md` last committed 2026-11-19, `anatomy.md` 2026-11-23, graph 2026-07-27. Inferred: fading.

## Claims versus evidence

- "Binding ADRs ... `tests/test_adr_governance.py` fails when this list differs from [frontmatter]" (`CLAUDE.md:81`): backed; my frontmatter count of Accepted ADRs with `binding: true` matches the 10 listed.
- "No more 'binding on paper, unchecked in practice'" (`CLAUDE.md:113`): partly; ADR-201's body still says no gate exists; the ADR-091 description is out of date.
- "CLAUDE.md with its `.claude/rules/` files holds the full rule set; where another instruction file disagrees with it, CLAUDE.md wins" (core block): backed as a rule; AGENTS.md and the Copilot file do disagree below the block (Copilot file line 27 says so).
- Build ledger "is the single truth" (`CLAUDE.md:22`): rule and script exist; ledgers are not in the repo, so unverifiable here. TASK-3323 cites a ledger path.
- Directive changelog: "The running instruction text states only the rule in force; the history lives here": not backed at HEAD (six recent directives missing; one replaced directive listed as in force).
- Author says (PR #707 body): "2,207 earlier claims were re-tested, with 206 corrections": not checkable; the PR is an unmerged draft.
- `agentic-setup.md` "Kwaliteit is ingebed in de werkwijze, niet in CI" (2026-11-04): was true then (CI on PRs only); CI on push to dev followed the next day (`0e1abb52`).
- Commit-msg hook header: "Audit on 2026-05-21 (TASK-653) showed ~70% of dev commits ... lacked a TASK-NNN reference": after the hook, since 2026-05-01, 4161 of 5281 subjects name a TASK and 613 carry `[no-task]` (`git log --format=%s` counts).

## Costs, limits, and what does not transfer

- Suits: one owner with a single hardware product, a physical bench, a strong opinion on process, a lot of agent capacity (several concurrent sessions around the clock), and willingness to let agents push to the main line. Domain truth that sits with a named external expert maps well onto a verbatim decision register.
- Costs visible in the repo: about 100 commits a day, most of them task-file and docs commits; each firmware commit touches about 58 version-banner files; 377k lines of Markdown; 111 commits to CLAUDE.md; rules added almost daily; 84 ADRs in one month; repeated self-audits and retros to keep the process itself honest; a hand-built readiness matrix to see the release state.
- Limits: the human reads almost nothing but DMs and approves only hard stops, so correctness rests on agent-vs-agent checks; the retro numbers (17 of 41 close proposals refuted) show those checks find real problems late. Public evidence is incomplete by design (private register, local ledger, outside role definitions), so an outsider cannot audit the "single truth".
- Does not transfer: hardware bench role, OTA flashing rules, the Discord-centric communication model, the SAT designer workflow. Transfers: shared core block with a drift test; binding decisions must name a gate; decision status in frontmatter checked against the instruction list; verbatim-quote and author-date checks on recorded approvals; evidence-only Done with explicit "not verified" lists; dated directive changelog (if kept current); duplicate-ID guards for parallel agents.

## Notable excerpts

- `CLAUDE.md@56548a58:21`: "Tick an acceptance criterion only with evidence from the session that produced it ... For a bug fix, the same reproduction fails on the old code and passes on the fix. A waiver is the maintainer's own words, quoted in the Final Summary, together with the text of the waived AC, the risk that stays and a follow-up task id or "none"."
- `CLAUDE.md@56548a58:29`: "A status message that says committed, pushed or build started quotes the output of `git rev-parse --short HEAD` ... taken after the command returned, in the same call. Never report from the plan."
- `CLAUDE.md@56548a58:113`: "Per **ADR-080**, a new pattern-level ADR MUST either reference its CI gate ... or be explicitly labeled guideline-level in its Status line. No more "binding on paper, unchecked in practice"."
- `.claude/skills/implement-next-task/SKILL.md@56548a58`: "A weaker model claims PASS more easily. Never accept a subagent's verdict on its own: read the raw evidence yourself (exit code, the SUCCESS line, artifact timestamps, test counts, the before/after values) before you tick an AC."
- `tests/test_claude_md_core.py@56548a58:1-5`: "CLAUDE.md is loaded in full in every session, so it holds only the core ... This test fails when the core grows past its budget again".
- `.claude/rules/sat-ground-truth.md@56548a58`: "Never fill a gap with plausible behaviour. If neither the code nor a recorded decision shows it, write "not found in the code" and ask Sergeant D."
- `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md`: "A task title is never taken as proof: every `Done` below was read from the AC ticks and the notes. Nothing here is a waiver or a release decision; those are Robert's."
- `docs/adr/ADR-080-...md`: "The rule was binding on paper and guideline in practice."
- TASK-3332 description: "16 tasks reopened on 7 Dec, 17 of 41 close proposals refuted ... No hook or script checks a Done transition".
- `docs/process/agentic-setup.md` section 1 (Dutch): "De grootste risico's zijn drift en concentratie. Instructies per agent lopen uiteen, regels groeien als lagen bij, en kritieke state en infrastructuur staan op één Windows-werkplek."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Every change starts from a Backlog.md task, CLI only, enforced by hooks | P1, P3, P9 | 2026-03-11; CLI-only 2026-05-08 | in use | `CLAUDE.md:20,34-49`; `.githooks/commit-msg`; `e25d8b24`, `2edd6ac5` |
| Done only with same-session evidence; old-vs-fix for bugs; Final Summary per AC with "not verified" | P1, P2, P10 | 2026-09-27/29 | in use | `CLAUDE.md:21,51,123-139`; `b7f18f45`, `ef84b598` |
| Waiver = maintainer's verbatim words + AC text + risk + follow-up | P3, P10 | 2026-12-02 | in use | `2662b801` |
| Shared AGENT-CORE block in three instruction files, drift test | P4, P8 | 2026-11-05 | in use | `e333e6f8`; `tests/test_agent_core_block.py` |
| CLAUDE.md slim core + path-scoped rules + line-budget test | P4 | 2026-04-12 (no test), 2026-11-05 (test) | in use; bytes still growing | `da086ae6`, `243f14d7`; `tests/test_claude_md_core.py` |
| Directive changelog (in force / replaced) | P6, P4, P11 | 2026-11-05 | changed: lagging since 2026-11-28 | `docs/process/directive-changelog.md` |
| ADRs immutable, frontmatter status/binding/gate, adr-kit lifecycle | P6 | 2026-01-28; adr-kit 2026-04-25 | in use | `docs/adr/`; `.claude/adr-kit-guide.md` |
| Binding ADR must have a CI gate (ADR-080); list = frontmatter test | P2, P6, P8 | 2026-04-19; frontmatter 2026-10-01 | in use | ADR-080; `tests/test_adr_governance.py`; `34dab4e2` |
| LLM ADR-compliance workflows on PRs | P6, P10 | 2026-02 | abandoned 2026-03-19 | `a5a8af5d`, PR #504 |
| Verbatim numbered decision register for the domain expert, checked by reviewers | P6, P7, P10 | 2026-10-22 | in use, private since 2026-11-21 | `.claude/rules/sat-ground-truth.md`; `0c59f2db` |
| Feature-parity matrices against reference products | P7, P1 | 2026-04-09, 2026-05-08 | SAT matrix abandoned; OT-Thing matrix annotated | `backlog/docs/sat-feature-completeness-matrix.md`; `docs/guides/OT_THING_FEATURE_PARITY.md` |
| Release readiness matrix from task files and git (MET/OPEN/ROBERT/STALE) | P1, P7, P11 | 2026-12-03 | in use as snapshot | `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md` |
| Per-build evidence ledger | P1, P10 | 2026-11-29 | in use (outside repo) | `scripts/buildledger.py`; `CLAUDE.md:22` |
| Role agents with exclusive powers (bench-tester flashes, main session commits) | P9, P10 | 2026-10-20 / 2026-11-11 | in use | `CLAUDE.md:23`; `52fab1fb` |
| Refuting reviewer team with model split | P10 | 2026-10-20 | in use | `implement-next-task/SKILL.md:208-223` |
| Questions to maintainer by DM, one decision each with recommendation | P11, P6 | 2026-10-29 (interactive), 2026-11-12 (DM) | in use | `CLAUDE.md:63`; `1a4c0a48` |
| Standing permissions (push dev, beta window) and per-action yes for hard stops | P11, P10 | 2026-05-03 / 2026-11-14 | in use | `CLAUDE.md:18,143-156`; `2fdd9a86` |
| Retros turned into hooks and rules | P2, P10 | 2026-11-26 | in use | TASK-3094..3098, 3306, 3332; `aaf69458` |
| Author-date check on recorded approval times | P6, P10 | 2026-11-26 | in use | `.githooks/README.md`; TASK-3098 |
| Duplicate task-ID pre-commit/pre-push checks | P9 | 2026-11-25/26 | in use | `78571bc2`; `docs/process/backlog-id-repair-2026-12-03.md` |
| Machine-wide build lock, 4 jobs, build/push freezes | P9 | 2026-10-29 | in use | `09f8c017`; `build.py:2721` |
| Doc-vs-code tests (generated manual, MQTT counts) | P8 | 2026-11-18/20 | in use | `tests/test_manual_generated.py`, `tests/test_mqtt_doc_entity_counts.py` |
| Agentic self-audit with findings mapped to tasks | P11, P4, P8 | 2026-11-04 | changed: refresh stuck in draft PR | `docs/process/agentic-setup.md`; PR #707 |
| Repo cleanup epic with inventories and "nothing lost" rules | P12, P3 | 2026-11-20 | partly done | `docs/plans/2026-11-20-repo-cleanup-plan.md`; TASK-2955 |
| OpenWolf memory (cerebrum Do-Not-Repeat, anatomy index) | P2, P5, P4 | 2026-05-01 | fading | `.wolf/`; `991ccc69` |
| graphify code graph | P5 | 2026-07-27 | stale | `graphify-out/`; `2f7f4688` |
| Daily issue report | P1, P11 | 2026-04-22 | abandoned 2026-07-11 | `docs/daily-issue-report.md` |
| CI version-bump bot / release workflow | P9 | 2025-12-28 | abandoned 2026-03-28 | `8c92d7fd` |
| Release-notes fragments per task | P1, P8 | 2026-11-26 | in use (new) | `docs/release-notes/unreleased/` |

## Open questions and thin evidence

- The role agents (`otgw-dev`, `otgw-architect`, `otgw-bench-tester`, `otgw-docs`, `otgw-webui`, `otgw-ux-designer`, `otgw-poc-dev`) and the coordinator are defined outside the repository; how they are prompted and sized is not visible.
- The SAT register (entries after 450), the build ledgers and the retro files are private or local; the strongest "single truth" claims cannot be checked from GitHub.
- Human authorship in Dec 2025-Mar 2026: many owner commits have no trailer; I cannot tell how much of that period is hand-written.
- Session counts per day come from `Claude-Session` trailers; session URLs may span days, so "about 5.7 per day" is an approximation.
- Whether OpenWolf and graphify are still used locally (gitignored state) is unknown; only committed files show they are not updated.
- Regression frequency is not measurable reliably: version-banner churn hides fix locations, and task IDs were renumbered once.
- PR #707's numbers (2,207 claims re-tested) are author statements on an unmerged branch I did not read.
