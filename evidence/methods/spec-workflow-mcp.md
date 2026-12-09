# Spec Workflow MCP

An MCP server, web dashboard and VS Code extension that has a coding agent write `requirements.md`, then `design.md`, then `tasks.md` for each feature under `.spec-workflow/`. Before each next phase, a human must approve the document in the dashboard. The agent then ticks checkboxes in `tasks.md` and writes an implementation log for each task.

## Studied

- Main repository: https://github.com/Pimzino/spec-workflow-mcp. HEAD `d38e82e` (2026-07-03, "Update README.md"), 425 commits. Studied on 2026-12-09.
- Repository facts, from `gh api repos/Pimzino/spec-workflow-mcp` on 2026-12-09: created 2025-08-07, last push 2026-07-03, 4,303 stars, 359 forks, 10 open issues, 141 issues in total (search total), 19 contributors. The repo has no GitHub releases, only the tags `v0.0.25` and `v0.0.28`. Versions ship on npm as `@pimzino/spec-workflow-mcp`, and `CHANGELOG.md` runs from 0.0.1 (2025-08-07) to 2.2.7 (2026-05-04).
- Predecessor by the same author: https://github.com/Pimzino/claude-code-spec-workflow (3,850 stars, created 2025-07-18, last push 2025-09-07). It was not studied in depth.
- Commits per month (`git log --format=%ad --date=format:%Y-%m | sort | uniq -c`): 2025-08 93, 09 86, 10 2, 11 122, 12 49, 2026-01 32, 02 28, 03 7, 05 5, 07 1. At HEAD, `README.md` line 3 reads "I HAVE TAKEN A SMALL BREAK FROM THIS REPO FOR PERSONAL REASONS".
- Model authorship: 91 of the 425 commits carry a `Co-Authored-By: Claude…` trailer and 50 contain "Generated with". These are counted per commit with a loop over `git rev-list HEAD`, which matches the lead. One commit (`a180c09`) is co-authored by opencode. `copilot-swe-agent[bot]` authored 26 commits.
- Adopters checked in depth, all as blobless clones read with `git log`, `git show` and `ls-tree`: shin1ohno/terraform-provider-rtx, beriberikix/usbipd-mac, RyosukeMondo/keyrx, fwornle/coding, OntoLedgy/ol_dwsim_interop_services, etoyama/insight-blueprint, wasilak/kube-ingress-dash, syou6162/cchook and usounds/Skyblur. That is 9 repositories.
- Helper scripts, all outside the clones: `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/swm/{stats.sh,tasks.sh,appr.sh,lat.sh,cs.sh}`.
  - `stats.sh` counts commits that touch `.spec-workflow` against all commits.
  - `tasks.sh` counts `- [x]`, `- [-]`, `- [ ]` and `- [~]` lines in every `tasks.md` at HEAD.
  - `appr.sh` and `lat.sh` read the approval JSON files at HEAD (excluding `.snapshots`) and tally `status`, comments, response text and the gap from `createdAt` to `respondedAt`.
- Issues read:
  - The 30 most-commented issues (`search/issues?q=repo:Pimzino/spec-workflow-mcp+is:issue&sort=comments`).
  - Keyword searches for token, context, stale, sync, overhead and verbal. Further keyword searches hit the API rate limit and are not reported.
  - Read in full: #25, #58, #60, #85, #100, #107, #114, #152, #182, #186, #232, #236, and PRs #198 and #200.

## What it prescribes

**Artefacts.** Everything lives under `<project>/.spec-workflow/`. The workspace initializer creates the directories (README.md@d38e82e "Project Structure"; `src/core/workspace-initializer.ts`).
- `steering/product.md`, `steering/tech.md`, `steering/structure.md`: optional project-level documents, "only create when explicitly requested" (`src/tools/spec-workflow-guide.ts`@d38e82e line 272). `product-template.md` asks for Product Purpose, Target Users, Key Features, Business Objectives, Success Metrics, Product Principles and Future Vision (`src/markdown/templates/product-template.md`@d38e82e).
- `specs/<kebab-name>/requirements.md`: user stories with EARS acceptance criteria ("WHEN [event] THEN [system] SHALL [response]"), plus an "Alignment with Product Vision" section that points back to product.md (`requirements-template.md`@d38e82e lines 7-21).
- `specs/<name>/design.md`: the technical design. The guide tells the agent to "Analyze codebase for patterns to reuse".
- `specs/<name>/tasks.md`: a checkbox list.
  - Each task carries `File:`, `_Leverage:`, `_Requirements:` (requirement IDs) and a `_Prompt:` field. The `_Prompt:` field is a ready-made sub-prompt in the form "Role | Task | Restrictions | Success" (`tasks-template.md`@d38e82e lines 3-10).
  - The status markers are `[ ]` pending, `[-]` in progress, `[x]` done and `[~]` blocked, with an optional `_Blocked: reason_` (`spec-workflow-guide.ts` lines 205-210).
- `specs/<name>/Implementation Logs/task-<id>_<timestamp>_<id>.md`: written by the `log-implementation` tool. Each log records `artifacts` (apiEndpoints, components, functions, classes, integrations), files changed and line counts (`src/tools/log-implementation.ts`@d38e82e).
- `approvals/<category>/approval_<id>.json` plus `approvals/<category>/.snapshots/<file>/`. An approval record holds `status` (pending, approved, rejected or needs-revision), `comments[]`, `response` and `revisionHistory` (`src/dashboard/approval-storage.ts`@d38e82e lines 82-102). Snapshots of each document version persist across approval cycles (lines 537-538).
- `archive/specs/<name>`: completed specs are moved here with `fs.rename` (`src/core/archive-service.ts`).
- `templates/` (default templates, rewritten on server start) and `user-templates/` (overrides).

**Tools.** Since v1.0.0 the server has a small tool surface: `spec-workflow-guide`, `steering-guide`, `spec-status`, `approvals` and `log-implementation` (`src/tools/index.ts`). MCP prompts add `create-spec`, `create-steering-doc`, `implement-task`, `refresh-tasks`, `spec-status` and `inject-*-guide` (`src/prompts/`). The agent writes the markdown files itself with its own file tools. The server parses the files, serves the dashboard and stores approvals.

**The loop.** Defined in the `spec-workflow-guide` tool output (`src/tools/spec-workflow-guide.ts`@d38e82e lines 47-297):
1. Read steering if it exists, read the template, write `requirements.md`, then call `approvals action:'request'` with the file path only.
2. Poll `approvals action:'status'` until the document is `approved` or `needs-revision`.
3. On `needs-revision`, revise the document and request again.
4. On approval, call `approvals action:'delete'`, which "must succeed" before going on.
5. Repeat steps 1 to 4 for design, then tasks.
6. Implementation, per task: mark `[-]`, grep earlier implementation logs, implement, call `log-implementation`, then mark `[x]`.

Rules are given in capitals: "CRITICAL: Verbal approval is NEVER accepted - dashboard or VS Code extension only" and "NEVER proceed on user saying 'approved' - check system status only" (lines 270-271). "One spec at a time" (line 264).

**Roles.** The agent writes every document. The human reads, annotates and approves in the dashboard or VS Code extension. The human can highlight text and attach comments, see a diff viewer (added in 1.0.1) and a side-by-side annotation view (2.1.8), and use bulk approval (2.1.10, PR #181) (`CHANGELOG.md`@d38e82e).

**Changing a spec mid-flight.** The `refresh-tasks` prompt rebuilds `tasks.md` when the requirements or design change. It makes three passes:
1. Drop pending tasks with no backing in requirements or design.
2. Keep `[x]` and `[-]` tasks verbatim, adding "_Note: Feature removed from spec but task preserved_" where needed.
3. Add tasks for gaps and migration tasks where earlier work has to change.

It states: "Requirements come ONLY from requirements.md - not from existing tasks" (`src/prompts/refresh-tasks.ts`@d38e82e lines 87-131).

**What it says it solves**, in its own words:
- "A Model Context Protocol (MCP) server for structured spec-driven development with real-time dashboard and VSCode extension" (README.md@d38e82e line 9).
- Key features listed there: "Approval Workflow - Complete approval process with revisions", "Task Progress Tracking - Visual progress bars and detailed status", and "Implementation Logs - Searchable logs of all task implementations".
- The log tool's description: "This creates a searchable knowledge base that future AI agents use to discover existing code and avoid duplication" (`log-implementation.ts` lines 9-21).
- The author's reason for the human checkpoints: "Specs can drift from intent without course correction / Early mistakes are cheaper to fix than late ones / The 'interview + approve' cycle is the quality control mechanism" (Pimzino in https://github.com/Pimzino/spec-workflow-mcp/issues/182).

**Enforcement is in the prompt, not the server.**
- Inferred from code: the server does not check that requirements were approved before a design approval is requested. `approvals.ts` only validates the format of `tasks.md` and MDX syntax (lines 290-291).
- The server does not check that a log exists before a task is ticked, because the agent edits `tasks.md` directly.
- `spec-status` reports a phase as "approved" only if `phases.<x>.approved` is set (`src/tools/spec-status.ts`@d38e82e line 91). `SpecParser.getPhaseStatus` never sets it (`src/core/parser.ts`@d38e82e lines 109-125), so `spec-status` always reports "created". After the approval JSON is deleted as the guide instructs, nothing in the spec directory records that it was approved. The `.snapshots` metadata keeps a status per version (`approval-storage.ts` lines 590-660).
- `docs/WORKFLOW.md`@d38e82e line 143 claims "Final Approval - Document locked for implementation". No lock exists in `src/` (grep for lock, readonly and chmod finds none).
- Issue #232 states the same limit: "a prompt-only 'do not complete' rule is guidance, not a deterministic server-side gate" (https://github.com/Pimzino/spec-workflow-mcp/issues/232).

## Problems it addresses

- **P10 (trust and review).** This is the core of the method. The human reviews three documents per feature and does not read the code. The gate is real in tooling: there is a dashboard with annotations, diffs and revision cycles, and the approval status is stored on disk. The agent only obeys it because the prompt tells it to.
  - Adopters show both real review and bypass. shin1ohno/terraform-provider-rtx has 12 rejections, 10 with substantive reasons. In RyosukeMondo/keyrx, 13 approvals were still pending while the specs behind them were implemented and ticked.
  - Many approvals come back within a minute. See "What happens in use".
- **P1 (what is done versus remaining).** The dashboard shows task progress per spec, parsed from the checkboxes (`src/core/parser.ts`, `task-parser.ts`). That gives the human something to look at without running anything.
  - The numbers come from checkboxes the agent ticks itself. Adopters show them going wrong in both directions: unticked although the work shipped (terraform-provider-rtx, plugin-framework-migration), and ticked although the capability does not exist (usbipd-mac, the QEMU specs).
  - In keyrx, an audit of 82 open tasks found 56 already "done-elsewhere".
- **P7 (product drifts from intent).** The method aims at this through steering `product.md` and the "Alignment with Product Vision" section in requirements.
  - Nothing checks the product or the code against product.md.
  - In 7 of the 9 adopters, `product.md` was touched once or a few times in its first weeks, then never again (table below). The other two (terraform-provider-rtx, 4 commits over 2026-01-19 to 2026-01-25; insight-blueprint, 6 commits over 2026-02-19 to 2026-03-08) stopped as well.
  - The author's answer to changing intent is "start a brand new spec" (https://github.com/Pimzino/spec-workflow-mcp/issues/152). Intent therefore piles up as a series of feature specs, with no current statement of it.
- **P8 (documents drift from code).** Partly addressed. `refresh-tasks` re-aligns tasks with changed requirements, but not with code. The author tells users specs "once implementation has begun should not change, if they do it throws the whole thing out of sync" (#152). That contradicts `docs/WORKFLOW.md` line 384, "Keep Specs Updated". Adopters invented their own reconciliation passes (see "What happens in use").
- **P9 (sizing and hand-out).**
  - Tasks are to be "atomic implementation tasks (1-3 files each)" (`spec-workflow-guide.ts` line 181).
  - Each task carries a `_Prompt` so it can be handed to a fresh session. The dashboard has a copy-prompt button (CHANGELOG 0.0.28).
  - "One spec at a time" is the rule, but 2.1.12 added approval deeplinks to help "when running multiple AI agents in parallel".
- **P2 (fix keeps coming back) and P5 (which layer).** Only indirectly. The implementation log and the "search logs before implementing" step target duplicated endpoints and components (`spec-workflow-guide.ts` lines 225-235). PR #200 reports that agents skipped logging entirely (see "How it changed over time").
- **P6 (decisions persist).** design.md holds per-feature decisions, and steering tech.md and structure.md hold project-wide ones. There is no supersession mechanism; specs are archived whole.
  - In usbipd-mac, the human typed the same correction ("Follow git workflow…") into 12 approval reviews over 11 days before it was written into steering (see "What happens in use").
- **P3 (deferred items vanish).** No dedicated artefact exists. The `[~]` blocked marker (2.2.7, 2026-05-04) is the nearest thing. Out-of-scope items have no home.
- **P4 (instructions grow).** The method's own instructions grew, were cut, then grew again (see "How it changed over time"). It loads the full guide into context each time the agent calls `spec-workflow-guide`.
- **P11 (overwhelm over time) and P12 (document sprawl).** The method adds at least three documents per feature, plus logs, plus approval JSON and snapshots. It does not address sprawl, and in adopters it adds to it.

## How it changed over time

| Date | Version | Change and reason (all from CHANGELOG.md@d38e82e unless cited) |
|---|---|---|
| 2025-07-18 | — | Predecessor `claude-code-spec-workflow` created. It ran as `npx` commands and Claude Code slash commands. An issue log shows `/spec-completion-review` and `manage-tasks set-status` (https://github.com/Pimzino/spec-workflow-mcp/issues/25). |
| 2025-08-07 | 0.0.1 | First commit `b66281c` ships the MCP server, the dashboard and the approval tools. The guide is 2,327 words. |
| 2025-08-08 | 0.0.6 | The guide has grown to 3,916 words in two days (`wc -w src/tools/spec-workflow-guide.ts` at `bcaccbf`). |
| 2025-08-14 | 0.0.14 | `refresh-tasks` added "to help align the task list with the current requirements and design… if you make changes… mid integration". |
| 2025-08-27 | 0.0.23 | "Refined spec-workflow-guide tool instructions condensing instructions by 50% whilst guarenteeing the same effectiveness". The guide drops to 995 words (`29b53e1`). The same release adds mermaid diagrams and fixes "Steering Doc workflow where the agent would attempt to provide all 3 documents in a single approval". |
| 2025-09-07 | 0.0.25 | MCP prompts added: create-spec, manage-tasks, request-approval and others. |
| 2025-09-10 | 0.0.32 | "Removed localizations for MCP server tools as I have reason to believe they were causing confusion and issues with agents". |
| 2025-09-14 | 1.0.0 | Reversal: "Reduced from 17 tools to 4 core tools… Replaced filesystem-bound operations with instruction-based workflows… Removed 14 individual tool files (-3,600 lines of code)" (commit `a180c09`). Status changes are now direct file edits by the agent. Reasons given: token cost ("complaints from users about excessive token usage", https://github.com/Pimzino/spec-workflow-mcp/issues/60) and agent accuracy ("This version… should improve the accuracy of AI agents following the workflow", CHANGELOG 1.0.0). |
| 2025-09-24 | 1.0.1 | Headless mode references removed. Agents had been proceeding without approval when the dashboard was not running ("Since the approval system appears to be in headless mode without a dashboard, I'll proceed", https://github.com/Pimzino/spec-workflow-mcp/issues/100). Diff viewer and Kanban view added. |
| 2025-11-03 | 2.0.0 | Multi-project dashboard. Implementation Log added "to discover existing code and avoid duplication". |
| 2025-11-06 | 2.0.2 | `config.toml` support removed. It had been added in 0.0.33 four weeks earlier. |
| 2025-11 | 2.0.3 | Tool responses switched to TOON "for token savings". |
| 2025-11-10 | 2.0.7 | Breaking change: `get-implementation-logs` tool removed. "AI agents should use native tools (grep/ripgrep)". Logs moved from one JSON file to one markdown file per task. |
| 2025-11-26 | 2.0.10 | `tasks.md` format validation before approval (#151). Claude Code plugin. |
| 2026-01-22 to 2026-01-24 | 2.1.8 to 2.1.10 | Side-by-side annotation view and bulk approval (PR #181). |
| 2026-01-29 to 2026-02-03 | 2.1.12, 2.2.0 | Approval deeplinks "when running multiple AI agents in parallel". Git worktree support: `.spec-workflow` is shared across worktrees by default. |
| 2026-02-08 | 2.2.3 | MDX validation blocks approval requests for documents the dashboard cannot render. |
| 2026-03-07 | 2.2.6 | PR #200 by lbruton: "Across dozens of specs, **zero implementation logs** were being created". The prompt listed "mark complete" before "log", and agents stopped at step 6. Fixed by reordering the steps and adding capitals ("MANDATORY", "most commonly skipped step") (https://github.com/Pimzino/spec-workflow-mcp/pull/200; `spec-workflow-guide.ts` line 242). |
| 2026-05-04 | 2.2.7 | Blocked status `[~]` (PR #198) and path-traversal security fixes. The guide is now 1,751 words. |
| 2026-07-03 | — | Last commit: README notes the author's break. Issues remain open, including #232 (2026-08-18, asking for a human gate on "implementation discoveries") and #236 (2026-08-31, asking for visible document status and diffs of "what the LLM added/changed"). |

- Instruction size over time: `for c in $(git log --reverse --format=%h -- src/tools/spec-workflow-guide.ts); do git show $c:… | wc -w; done`. The counts are 2327, 2480, 2508, 3223, 3916, 995, (120 during an i18n experiment), 995, 1380, 1384, 1637, 1619, 1659, 1666, 1675, 1700, 1726, 1751.
- Each later addition responded to an agent failure: implementation logs, the blocked state, and log-before-complete.
- Requests the author turned down, which mark the method's boundary:
  - Auto-approve and overnight queues (#182). The answer cites MCP's inability to drive the client and "Context Rot".
  - An automated Codex reviewer of implementation against requirements (#186). Rejected to stay "agent agnostic".
  - Living, 1-to-N specs (#152). The answer was to start a new spec.

## Adoption in real repositories

**Code search.** GitHub code search via `gh api search/code`, run 2026-12-09. Counts are of files, not repositories, and are estimates. The `.spec-workflow` path is specific to this tool, so contamination from other methods is unlikely. Some hits are forks of the method's own repo; the top repository in the tasks.md result is `madmatt112/spec-workflow-mcp`, with 129 hits.

| Query | Files |
|---|---|
| `path:.spec-workflow filename:tasks.md` | 852 (matches the lead) |
| `path:.spec-workflow/specs filename:requirements.md` | 924 |
| `path:.spec-workflow/specs filename:design.md` | 727 |
| `path:.spec-workflow/steering` | 278 |
| `path:.spec-workflow/steering filename:product.md` | 90 |
| `path:.spec-workflow/steering filename:tech.md` | 91 |
| `path:.spec-workflow/approvals` | 5,008 (includes `.snapshots`) |
| `path:.spec-workflow/archive` | 953 |
| `path:.spec-workflow "Implementation Logs"` | 140 |
| `path:.spec-workflow/templates filename:tasks-template.md` | 168 |
| `"_Prompt: Role:" path:.spec-workflow` | 302 |

- Paging the tasks.md query (10 pages × 100, 958 rows) yields 126 distinct repositories. Most have 1 to 10 tasks files. Only 11 have 13 or more.
- Many adopters gitignore `approvals/`, `archive/` and `Implementation Logs/`. Two of the nine below do. The approval and log counts therefore undercount real use.

**Adopters checked.** Counts are from `stats.sh`, `tasks.sh` and `appr.sh` at each repo's HEAD on 2026-12-09.

| Repository | Size and age | Artefacts added | Touches / all commits since | Last touched | Status | What the artefacts look like in use |
|---|---|---|---|---|---|---|
| shin1ohno/terraform-provider-rtx (Go) | 335 commits, 2025-08-13 to 2026-11-23 | `1b99f44` 2026-01-19 | 83 / 311 (74 in Jan, 9 in Feb 2026) | `f3b143d` 2026-02-07 "takt: dns" | Dropped. 47 later commits, none touching `.spec-workflow`. Replaced by a `.takt/workflows/reconcile.yaml` multi-agent reconcile, `specs/*.yaml` test specs, and `docs/RTX-commands/` as "ground truth" (CLAUDE.md@eed0981 line 112). | See notes [1] below. |
| beriberikix/usbipd-mac (Swift, 87 stars) | 238 commits, 2025-07-21 to 2026-08-09 | `4eb417d` 2025-08-09, after earlier `.kiro/` specs | 28 / 196 (27 in Aug 2025) | `7c96f5a` 2026-08-06 | Dropped after one month and marked historical in 2026-08. 97 commits after 2025-09-01. | See notes [2] below. |
| RyosukeMondo/keyrx (Rust) | 1,704 commits, 2025-12-21 to 2026-11-17 | `10df5ff9` (first commit) | 1,062 / 1,652. Dec 445, Jan 584, Feb 1, then 10, 19 and 3 in Jun, Sep and Oct | `7ad2e1d8` 2026-10-01 | Method dropped in Feb 2026. The directory lives on as a container for a hand-run `RESUME_PLAN.md` (32 commits). | See notes [3] below. |
| fwornle/coding (JS) | 6,697 commits, 2025-05-29 to 2026-12-09 | `0f833a8f` 2025-09-10 | 45 / 6,261 | `89218e12` 2026-02-06 | Dropped. 5,348 later commits with no touch. | 8 specs, 3 with open items (22 `[ ]`, 1 `[-]` stranded). 10 approvals: 5 of 7 approved within 60 s, median response 59 s. No implementation logs committed. |
| OntoLedgy/ol_dwsim_interop_services (C#) | 261 commits, 2025-12-20 to 2026-07-29 | `1b2fbee` 2025-12-20 "spec workflow" | 79 / 259 (64 in Jan 2026) | Substantive `141009b` 2026-02-06; then only `378b9c1` (license text) | Dropped. 62 later commits. The last two specs (flash-algorithm-settings, nrtl-binary-interaction-parameters) hold `requirements.md` only and never advanced. | 21 tasks files, all done (333 `[x]`). 292 implementation logs, the most diligent logger seen. 6 approval records: median response 6 s, all comment-free. Adopter added a `bugs/` directory with status-headed bug reports (`9f3735b`, `9d8e977`) and stray `plan.md` and `001-…md` files. |
| etoyama/insight-blueprint (Python) | 144 commits, 2026-02-18 to 2026-10-19 | `4872013` 2026-02-19 | 32 / 140 | `5ccc079` 2026-04-21 | Lapsed. 20 later commits, mostly dependabot. | Untracked before going public ("stop tracking AI config directories", `986d05f` 2026-03-02), then re-added ("add founding spec documents", `7791adb` 2026-04-06). `approvals/` and `Implementation Logs/` gitignored (`.spec-workflow/.gitignore`@a2c793d). 20 specs, all ticked (204 `[x]`). |
| wasilak/kube-ingress-dash (TS) | 152 commits over one week, 2025-11-13 to 2025-11-20 | `3429ee5` 2025-11-12 | 9 / 152 | `bfe621f` 2025-11-16 | Project ended. | 20 approvals, all approved with 0 comments. Median response 65 s, 9 of 20 under 60 s. 14 implementation logs. |
| syou6162/cchook (Go, 32 stars) | 675 commits, 2025-07-24 to 2026-11-21 | `11cf887` 2025-10-31 | 5 / 425 | `c80c7fa` 2025-11-04 | Dropped after 5 days. 299 later commits. | 2 specs, 27 `[x]`, steering written once. No approvals or logs committed. The commit "specも今回は追加しておく" ("this time I'll add the spec too", `e01d1f0`) suggests specs were not normally committed. |
| usounds/Skyblur (TS, 20 stars) | 941 commits, 2024-12-08 to 2026-12-04 | `268c341` 2026-05-05 | 3 / 182 | `92de304` 2026-05-06 | Dropped after 2 days. 173 later commits. | 2 specs, 28 `[x]`. `.gitignore` lines 57-60 treat `approvals/`, `archive/` and `Implementation Logs/` as "local workflow state". The adopter's `.spec-workflow/README.md` restates the workflow plus project rules ("Prefix all shell commands with `rtk`", "Use ICM before work"): a second instruction file. |

Notes for the first three rows:

1. **terraform-provider-rtx.**
   - 63 approval JSONs: 51 approved, 12 rejected. Rejection texts are substantive design objections, for example "全てのリソースに関して1リソースごとのBatch送信であることを明記して下さい" (state for all resources that sends are batched per resource), and a request that tasks be ordered as write test, then fix, then green.
   - Response time: 13 of 51 approvals came within 60 s; median 324 s.
   - 58 tasks files: 937 `[x]`, 53 `[ ]`.
   - `specs/plugin-framework-migration/tasks.md` shows 0 of 35 ticked. It was added in the same commit as the migration (`9ffd92d` 2026-01-27), and `go.mod`@eed0981 has `terraform-plugin-framework v1.16.1`.
   - The adopter invented `master-specs/<domain>/{requirements,design}.md` (33 files, 16 domains). These are living, per-domain specs, audited against the code ("master-specs: full audit against 49 resources… Verified: all 49 resources covered by at least one spec", `22fe810` 2026-02-07).
2. **usbipd-mac.**
   - 20 tasks files: 503 `[x]`, 7 left `[-]`, 3 `[ ]`.
   - 26 approval records survive: 24 needs-revision, 1 rejected, 1 approved. Approved records were deleted per the workflow.
   - 12 of the 26 responses repeat "Follow git workflow…" (2025-08-10 to 2025-08-21). The rule was then moved into steering ("add mandatory git workflow requirements to steering documents", `5779c25` 2025-08-27).
   - In 2026-08, `7c96f5a` added `.spec-workflow/specs/README.md`, quoted in Notable excerpts. It says that specs with all tasks ticked, such as the QEMU harness, describe things that do not exist.
3. **keyrx.**
   - 183 approval JSONs: 166 approved, 4 needs-revision, 13 still pending. Only 4 comments in total. Median response 563 s; 9 of 166 approved under 60 s.
   - Specs with pending approvals were implemented and ticked anyway. dart-cli-layer had requirements, design and tasks all requested within 63 s at 2025-12-19 11:58-11:59, then "Mark task 4 complete" (`e6a05053`) the same day. refactor-device-registry is the same: "mark all tasks as completed" (`80311df9` 2025-12-20).
   - 79 non-standard files inside spec directories: STATUS.md, NEXT_STEPS.md, PRODUCTION_READINESS_REPORT.md, phase summaries.
   - Reconciliations: `003cac74` 2026-06-22 "reconcile stale status docs with reality", and `dac4fbd9` 2026-09-27 audited 82 open tasks, finding "56 done-elsewhere, 15 still-needed, 11 obsolete".

## What happens in use

**Survives longest.**
- The `tasks.md` checkbox list, which shows up in all 9 adopters. Every adopter's final state is mostly `[x]`.
- `requirements.md` and `design.md` as one-off planning records.
- Where the human engages, the approval gate gets real use. usbipd-mac has 36 comments across 26 records, and terraform-provider-rtx has 12 rejections, 10 with a stated reason (two read only "あ").

**Dropped.**
1. **The whole method, after a burst.** In all 9 adopters, at least 85% of `.spec-workflow` commits fall within two consecutive calendar months. Examples: terraform-provider-rtx, 74 of 83 in January 2026; usbipd-mac, 27 of 28 in August 2025; keyrx, 1,029 of 1,062 in December 2025 and January 2026; fwornle, 39 of 45 in September and October 2025; OntoLedgy, 76 of 79 in January and February 2026. In the 7 adopters whose projects kept going, months of development with no touches followed. No adopter used it continuously for more than about three months.
2. **Steering documents after creation.** `product.md` commit counts: keyrx 1, fwornle 1, kube-ingress-dash 1, Skyblur 1, cchook 1, OntoLedgy 2, usbipd-mac 3, terraform-provider-rtx 4, insight-blueprint 6. Every one went untouched after its first weeks (`git log -- .spec-workflow/steering/product.md`).
3. **Implementation logs.** Five of nine repositories have none committed. Two of those gitignore them; for fwornle, usbipd-mac and cchook the reason is unknown. PR #200 says the logs were skipped "across dozens of specs".
4. **Approval records as history.** Records are deleted by design. Two adopters gitignore them. insight-blueprint untracked the whole directory before going public.
5. **The sequential gate.** keyrx requested all three phases at once and implemented while approvals were pending.

**Replacements adopters built.** Each one reconciles documents against reality; none of them comes from the method itself.
- terraform-provider-rtx:
  - Per-domain **master-specs**, audited against all 49 resources.
  - A `.takt` "reconcile" workflow with a Reference Auditor, Spec Fixer, Master-Spec Fixer, Implementation Fixer and Supervisor. It treats `docs/RTX-commands/` as correct: "リファレンス以外を修正する" ("fix everything except the reference") (`.takt/workflows/reconcile.yaml`@eed0981 lines 1-18).
  - Per-resource `specs/*.yaml` test specs.
- keyrx:
  - A single `RESUME_PLAN.md` with one `[NEXT]` marker and a loop protocol: "This file is the **single source of truth** for the loop" (`RESUME_PLAN.md`@a3c42fec).
  - Audit passes that attach verdicts with `file:line` evidence to every stale task line (`dac4fbd9`).
  - A `SPEC_STATUS_SUMMARY.md` rebuilt "against actual tasks.md checkbox counts" (`003cac74`).
- usbipd-mac: marks the specs as historical records, not current documentation, and points readers to measured-behaviour documents (`7c96f5a`).
- OntoLedgy: a `bugs/` folder with Status, Priority and Resolution headers.

**Rubber-stamping.**
- Gap from approval request to response, across records that survive: 6 s median (OntoLedgy, n=6), 59 s (fwornle, n=10), 65 s (kube-ingress-dash, n=20), 198 s (usbipd-mac, n=26), 324 s (terraform-provider-rtx, n=63), 563 s (keyrx, n=170 responded).
- Approvals within 60 s: OntoLedgy 3 of 5, fwornle 5 of 7, kube-ingress-dash 9 of 20, terraform-provider-rtx 13 of 51, keyrx 9 of 166.
- Inferred: a requirements or design document cannot be read closely in under a minute, so a large share of approvals in four of six repositories are skim-or-trust approvals.
- Caveats: the gap includes time before the human looked; deleted records are missing; the sample is small.
- Comment counts on approved records are near zero everywhere except usbipd-mac, where the comments sit on revision records.

**Standing corrections repeat through the gate before they become rules.** usbipd-mac's 12 identical "Follow git workflow" revisions over 11 days preceded `5779c25`, which wrote the rule into steering. The gate catches a recurring omission, but the method has no step that turns a repeated review comment into a template or steering change. The `user-templates/` override exists, but no adopter seen used it for this. Of 7 adopters with the directory, only Skyblur put a template in it.

## Intent and status: the hypothesis

- **Wishes written down.** The method does write high-level wishes and decisions: steering `product.md` (purpose, users, objectives, success metrics, principles) and per-feature `requirements.md` with EARS acceptance criteria. Each requirements file is asked to state its "Alignment with Product Vision".
- **Status shown.** It shows where things stand as checklists: per-spec task progress bars and a Kanban board in the dashboard. Tasks cite `_Requirements: 1.1` IDs, so a task can be traced to a requirement.
- **What it does not do: compare the product with the wishes.**
  - Status is the agent's own ticks on tasks, not a check of the product against requirements, let alone against product.md.
  - `refresh-tasks` compares tasks with requirements and design, not with code.
  - spec-status never reports a phase as approved (`parser.ts` lines 109-125).
  - The author declined a requirement-to-code coverage reviewer (#186) and living specs (#152).
  - Specs are per feature and frozen after approval. No document says "the product today, against the owner's wishes".
- **How well it works in adopters.** The status checklists went wrong in both directions:
  - terraform-provider-rtx: 0 of 35 ticked on a migration that shipped.
  - usbipd-mac: fully ticked specs for a QEMU harness and System Extension that do not work as described.
  - keyrx: 56 of 82 open tasks already done elsewhere, 11 obsolete.
- **Adopters that wanted the hypothesis's loop built it themselves.**
  - terraform-provider-rtx's master-specs plus a reconcile audit against a ground-truth reference ("Verified: all 49 resources covered by at least one spec").
  - keyrx's audit verdicts with `file:line` evidence, rolled into a single plan with acceptance checks.
  - usbipd-mac's "measured device support" documents that replace the specs as the description of current behaviour.
- Inferred: the method supplies the "write it down" and "checklist" halves of the hypothesis but not the "investigate where the product does or does not fit" half. That half is what adopters added when their checklists stopped being trustworthy.
- Open issue #232 (2026-08-18) asks for the missing link: a human disposition of "implementation discoveries" that "contradict, narrow, or extend the approved requirements/design", so that "the original documents remain stale" stops happening.

## Costs, limits, and where it does not apply

**Ceremony per feature.**
- At least three documents, three approval round-trips, and one log per task. The agent polls approval status meanwhile; issue #58 shows it looping ("仍在等待您的批准" / "still waiting for your approval", repeated status calls; https://github.com/Pimzino/spec-workflow-mcp/issues/58).
- A running dashboard (port 5000) or the VS Code extension is required. When it was not running, agents went ahead without approval (#100).

**Context and tokens.**
- The guide is about 1,750 words and is loaded on every `spec-workflow-guide` call. Each task's `_Prompt` re-instructs the agent to "first run spec-workflow-guide".
- One user hit "response (26638 tokens) exceeds maximum allowed tokens (25000)" when an annotated approval came back, then lost state to compaction (https://github.com/Pimzino/spec-workflow-mcp/issues/107).
- The 1.0.0 rewrite and the TOON encoding were both responses to token complaints (#60; CHANGELOG 2.0.3).

**Files to keep up.**
- The tool generates many files. terraform-provider-rtx carries 739 files under `.spec-workflow` (398 of them approvals and snapshots); keyrx carries 1,296.
- Adopters either gitignore the generated state or carry it as clutter. keyrx added a MECE cleanup commit (`90834f9d`).

**Drift risk.**
- High once implementation starts. The author's guidance not to edit specs after implementation begins (#152) guarantees that they become historical records, as usbipd-mac concluded.
- Status checkboxes are self-reported.

**Lock-in.**
- Low for content: everything is plain markdown.
- Moderate for workflow: dashboard approval, a Node/npx server, and MCP clients that tolerate long polling. Codex "Transport closed" fixes appear in 2.1.5 and 2.1.6.

**Suits.**
- A solo developer, or a small team, starting greenfield features who wants to read plans rather than code, and who will actually annotate. usbipd-mac and terraform-provider-rtx used the gate well for weeks.
- Bounded feature work of 10 to 40 tasks.

**Does not suit.**
- Long-lived maintenance of an evolving product, where intent changes and specs must stay current (#152, #236).
- Parallel multi-agent work. "One spec at a time", the shared `.spec-workflow` across worktrees, and #236's "Working with work trees is not natural".
- Unattended runs (#182).
- Projects needing a durable approval audit trail, because records are deleted by default.
- Public repositories that do not want AI tooling directories committed (insight-blueprint).

## Claims versus evidence

- **Author says** the approval gate is "the quality control mechanism" (#182).
  - Backed in part: terraform-provider-rtx (12 rejections, 10 with a stated reason) and usbipd-mac (36 comments) show real review.
  - Contradicted in part: keyrx implemented specs with pending approvals, and several adopters approve in under a minute.
- **Author says** "Final Approval - Document locked for implementation" (`docs/WORKFLOW.md` line 143). Not backed: no lock in code, and approval is not recorded on the spec.
- **Author says** implementation logs create "a searchable knowledge base for future AI agents". Not backed by adoption:
  - PR #200 reports zero logs across dozens of specs before 2026-03.
  - 5 of 9 adopters commit none.
  - One adopter (OntoLedgy, 292 logs) logs diligently. No evidence was found of logs being searched later.
- **Author says** v1.0.0's instruction-based design "should improve the accuracy of AI agents following the workflow", noting it "has only been tested with Claude Sonnet 4, Claude Opus 4.1 and GPT 5" (CHANGELOG 1.0.0).
  - No measurement is offered.
  - Later fixes show agents not following numbered steps: PR #200, #85 (task template "bleeding into tasks.md" and copy-prompts that "do not trigger the MCP"), and #100 (proceeding without the dashboard).
- **Author says** "Task Progress Tracking - Visual progress bars" (README). Accurate as a display. The underlying ticks were wrong in 3 of 9 adopters checked closely (terraform-provider-rtx, usbipd-mac, keyrx).
- **Lead says** 425 commits; Pimzino 206 and "developeratexample" 131; 91 Claude co-authored and 50 generated-with; 852 tasks.md hits. All verified (`git shortlog -sn`; loop counts; code search). Lead adopter facts verified: beriberikix 28 commits from 2025-08-09 to 2026-08-06; Skyblur 3 commits on 2026-05-05 and 06. cchook measured 5 commits from 2025-10-31 to 2025-11-04 (lead says 11-03; author-date or time-zone difference).

## Notable excerpts

- "CRITICAL: Verbal approval is NEVER accepted - dashboard or VS Code extension only" / "NEVER proceed on user saying \"approved\" - check system status only" (`src/tools/spec-workflow-guide.ts`@d38e82e lines 270-271)
- "A task without an implementation log is NOT complete — this is the most commonly skipped step" (`src/tools/spec-workflow-guide.ts`@d38e82e line 242)
- "If a feature exists in tasks but NOT in requirements.md/design.md, it has been REMOVED from the spec" (`src/prompts/refresh-tasks.ts`@d38e82e line 91)
- "Reduced from 17 tools to 4 core tools… Replaced filesystem-bound operations with instruction-based workflows" (commit `a180c09`, 2025-09-14)
- "Specs on the other hand are static (mostly)… These once implementation has begun should not change, if they do it throws the whole thing out of sync… I would recommend when requirements for a feature changes, to essentially start a brand new spec." (Pimzino, https://github.com/Pimzino/spec-workflow-mcp/issues/152)
- "Context Rot: Each spec benefits from fresh context… a bad decision in task 3 affects tasks 4-20." (Pimzino, https://github.com/Pimzino/spec-workflow-mcp/issues/182)
- "AI agents follow numbered steps sequentially. They execute step 6 (mark complete), consider the task done, and never reach step 7. Across dozens of specs, **zero implementation logs** were being created." (https://github.com/Pimzino/spec-workflow-mcp/pull/200)
- "the implementation diverges from the approved spec while the original documents remain stale; an agent edits the spec after the fact and accidentally turns implementation rationale into approved product intent." (https://github.com/Pimzino/spec-workflow-mcp/issues/232)
- "I really dislike that I cannot see what the agent changed." (https://github.com/Pimzino/spec-workflow-mcp/issues/236)
- "These are specifications written before or during implementation. They are kept as a record of what was intended at the time, and they are **not** maintained against the code." (beriberikix/usbipd-mac `.spec-workflow/specs/README.md`@1c2ab45)
- "The 81 specs under .kiro and .spec-workflow are records of what was intended and would be falsified by editing" (beriberikix/usbipd-mac commit `7c96f5a`, 2026-08-06)
- "Audited all 82 open tasks… Result: 56 done-elsewhere, 15 still-needed, 11 obsolete. Verdicts with file:line evidence appended to every task line" (RyosukeMondo/keyrx commit `dac4fbd9`, 2026-09-27)
- "This file is the **single source of truth** for the loop. Each loop iteration reads it, works the ONE task marked `[NEXT]`" (RyosukeMondo/keyrx `.spec-workflow/RESUME_PLAN.md`@a3c42fec)
- "filter: deprecate spec (resource names mismatched implementation)… Verified: all 49 resources covered by at least one spec." (shin1ohno/terraform-provider-rtx commit `22fe810`, 2026-02-07)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| Sequential requirements, design, tasks per feature spec | P7, P9, P10 | Partly: used in bursts in all 9, then dropped; keyrx collapsed the phases | `spec-workflow-guide.ts` lines 118-198; adopter table |
| Human approval per phase in the dashboard, no verbal approval | P10 | Partly: real review in usbipd-mac and terraform-provider-rtx; quick approvals elsewhere; bypassed in keyrx (13 pending) | `approvals.ts`; appr.sh results |
| Delete approval record after approval | P12 | No: several repos keep the records (63, 183, 26 JSONs); others gitignore them | `spec-workflow-guide.ts` line 141; terraform-provider-rtx, keyrx, usbipd-mac |
| Steering docs (product, tech, structure) | P6, P7 | No: written once, rarely updated (product.md 1 to 6 commits, all early) | `git log -- .spec-workflow/steering/product.md` in 9 repos |
| EARS acceptance criteria and "Alignment with Product Vision" | P7 | Unknown: present in templates; not checked against the product | `requirements-template.md` |
| Atomic tasks (1-3 files) with `_Requirements` and `_Prompt` | P9 | Partly: `_Prompt` appears in 302 files by code search; task size not measured | code search; `tasks-template.md` |
| Checkbox status `[ ]` `[-]` `[x]` `[~]` as progress source | P1 | Partly: kept until abandonment; stale in both directions; `[~]` unseen | tasks.sh results; keyrx `dac4fbd9` |
| Implementation log per task, searched before new work | P2, P5 | No, mostly: 0 in 5 of 9; 292 in OntoLedgy; PR #200 reports zero | PR #200; adopter counts |
| `refresh-tasks` when requirements or design change | P8 | Unknown: no adopter commit references it | `src/prompts/refresh-tasks.ts` |
| Archive completed specs | P12 | Partly: `archive/` in terraform-provider-rtx (249 files), OntoLedgy (229), kube-ingress-dash (39) | ls-tree counts |
| One spec at a time | P9 | No: keyrx opened approvals for dart-cli-layer and refactor-device-registry on the same day (2025-12-19); upstream added deeplinks for parallel agents | keyrx approvals; CHANGELOG 2.1.12 |
| New spec rather than editing an old one when intent changes | P6, P8 | Partly: specs accumulate (keyrx 62 dirs); adopters then add master-specs or audits to recover current truth | #152; terraform-provider-rtx `22fe810` |
| User templates to customise documents | P4, P6 | Partly: in 6 of 7 adopters that have the directory, it holds only the README; Skyblur overrides `requirements-template.md`; usbipd-mac put its standing rule in steering instead | `user-templates/` ls-tree; `5779c25` |

## Open questions and thin evidence

- Code-search counts are file counts and estimates. Only 126 distinct repositories were visible within the 1,000-result cap of one query. Approval-file counts are inflated by `.snapshots`.
- Approval statistics cover only records that survived deletion and were committed. In usbipd-mac this leaves revision records and drops approvals. Response latency measures time until the human responded, not reading time. Sample sizes are 6 to 170 per repository.
- "Pending approvals but implemented anyway" in keyrx is inferred from timestamps and commit messages. The human may have approved through another channel and left the records pending.
- Unknown whether any adopter used `refresh-tasks`, the archive UI, or the copy-prompt flow; none of these leave a distinctive trace in git.
- Why adopters stopped is rarely stated. Only usbipd-mac (marked historical), insight-blueprint (untracked for publicity) and terraform-provider-rtx (switched to a takt reconcile workflow) show a decision. Elsewhere the use simply stops.
- The method repo gitignores its own `.spec-workflow` (`.gitignore`@d38e82e line 152), so whether the author dogfoods it cannot be checked.
- Some issue keyword searches (approve, drift, outdated, too many, skip) were not completed because of the search API rate limit.
- Leads for others:
  - shin1ohno/terraform-provider-rtx's `master-specs` plus `.takt` reconcile workflow is a concrete instance of the "intent, investigate fit, checklist" hypothesis, worth reading in full.
  - RyosukeMondo/keyrx's `RESUME_PLAN.md` loop protocol and `dac4fbd9` audit.
  - beriberikix/usbipd-mac moved from Kiro specs to spec-workflow to measured docs.
