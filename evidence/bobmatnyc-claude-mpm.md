# bobmatnyc/claude-mpm

Claude MPM ("Claude Multi-Agent Project Manager") is a Python framework and Claude Code plugin. It wraps Claude Code in a "PM" orchestrator prompt that hands work to specialist subagents. It also adds skills, hooks, MCP integrations, session pause/resume, ticketing and a monitoring dashboard. The project is developed largely by running claude-mpm on itself.

## Studied

- URL: https://github.com/bobmatnyc/claude-mpm
- HEAD studied: `25203d34f20982c5871574b5059949ab85ab5a6b`, 2026-08-31 ("ci: restrict GITHUB_TOKEN to read-only in deepeval-tests.yml (#959)").
- Clone: full clone (API size 61,148 KB) with `GIT_LFS_SKIP_SMUDGE=1`, at `/tmp/claude-1000/s/562493055157/scratchpad/repos/bobmatnyc-claude-mpm`.
- Date of study: 2026-12-09.
- Git sources:
  - All 4,572 commits, as subject lines, dates and trailers.
  - Full message bodies for about 45 commits.
  - Line-count series for `CLAUDE.md` (68 versions), `src/claude_mpm/agents/PM_INSTRUCTIONS.md` (133 versions), `WORKFLOW.md`, `BASE_PM.md` and `BASE_AGENT.md`.
  - Deletion, rename and `.gitignore` history for every tracker directory (`tasks/`, `tickets/`, `.ai-trackdown/`, `.aitrackdown/`, `.claude/todos/`, `todos/`, `kuzu-memories/`, `docs-local/`, `docs/research/`).
  - Docs file counts at 16 dates.
- Files read at HEAD:
  - `CLAUDE.md`, `PM_INSTRUCTIONS.md` and `.claude-mpm/memories/PM_memories.md`.
  - `docs/specs/README.md` and `AUTHORING.md`, `docs/prd/README.md` and `docs/features/adr.md`.
  - `docs/process/direct-to-main-exceptions.md` and `docs/caveman/roadmap.md`.
  - `tests/test_startup_context_budget.py` and `tests/data/startup_context_baseline.json`.
  - `.github/workflows/test.yml`, `.githooks/pre-commit`, `.pre-commit-config.yaml` and `tools/dev/structure_linter.py` (header).
  - One session report and one archived session-pause file.
- GitHub sources:
  - Metadata for all 962 issue and PR numbers (650 issues, 312 PRs) through `gh-axi api repos/.../issues?state=all` (10 pages): number, type, state, dates, author, labels, comment count, title.
  - Read in full: issues #891, #931, #947, #759, #941 (with both comments) and #255, and PRs #890 and #950. Closure reason and timeline of #63; closure reason of #266.
  - Search counts: issues closed "not planned" (14, all titles listed); PRs with `review:approved` (17, titles listed), `review:changes_requested` (7) and merged with no review (255).
  - Full label list (201 labels).
  - Metadata for three related repos (`bobmatnyc/trusty-tools`, `bobmatnyc/ai-trackdown-pytools`, `bobmatnyc/mcp-ticketer`).
- Sampling: the issue and PR metadata was read in bulk. Items were picked for full reading because they were the most telling: follow-up, deferred, process or instruction-size items, and the July 2026 release-pipeline audit.
- Not read: the author's blog post on TrackDown, named in the assignment notes. Statements about it below are marked "Author says (per notes)".

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 3,638 tracked files. Python: 353,412 lines in `src/` (1,046 files) and 318,049 lines in `tests/` (970 files). Markdown: 936 files, 384,006 lines, of which 474 files and 205,878 lines are under `docs/` (487 files of all kinds in `docs/`) | `git ls-files \| wc -l`; `git ls-files -z -- 'src/*.py' \| xargs -0 cat \| wc -l` (same for tests and md) |
| Long-lived | First commit 2025-07-24 (e1b584a9a; it already holds 295 files, so the work was imported from earlier). Last commit 2026-08-31. Commits per month: 2025-07 83, 08 374, 09 190, 10 283, 11 272, 12 627; 2026-01 424, 02 441, 03 304, 04 307, 05 694, 06 513, 07 58, 08 2. There are commits on 305 distinct days | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 3,281 of 4,572 commits (71.8%) carry a `Co-Authored-By: Claude…` trailer, a "Generated with [Claude …]" footer, a "Generated with trusty-mpm" footer or an `X-AI-Model` trailer. Trailer counts: "Claude MPM" 2,078, "Claude" 1,112, "Opus 4.5" 644+11, "Opus 4.6" 164+22, "Sonnet 4.5" 144, "Sonnet 4.6" 45, "Sonnet 4" 17. Of the 1,291 commits without a marker, 478 are release-bump or lock-file commits. The latest 100 commits have 76 marked. Absence of a trailer does not prove human authorship | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk over `%B` (commands in this study) |
| One person or tiny team | Matsuoka identities (Bob Matsuoka, Robert (Masa) Matsuoka [GitHub squash merges], Masa Matsuoka, and others): 4,406 (96.4%). Maciek Klimkowski / "mac" (MacPhobos / mac-duetto): 151 (3.3%). Other people: 15 (0.3%). No bot commit authors; `dependabot[bot]` opened 8 PRs. Of 962 issues and PRs, 801 were opened by `bobmatnyc` and 39 by `bob-duetto` (the same owner's second account per `CLAUDE.md` "must be bobmatnyc, not bob-duetto") | `git shortlog -sne HEAD`; issues TSV |

The scout reported "4,572 commits; 2025-07-25 to 2026-08-31; 74 of latest 100 trailered". I confirm the commit count. My first date is 2025-07-24 (author date). I count 76 of the latest 100 as marked because I also count trusty-mpm and `X-AI-Model` markers.

**Verdict:** it meets all four criteria: large, long-lived (13 months), mostly model-written (about 72% marked) and one person (96% of commits). Activity collapsed after June 2026 (58 commits in July, 2 in August). Inferred: the author's agent work moved to `bobmatnyc/trusty-tools` (created 2026-05-19, pushed 2026-12-09 per the API). Its "trusty-mpm" generated this repo's last commits (see "How practices changed over time").

## What the project is

- Author says (README.md at 25203d3, lines 1–8): "A comprehensive workflow and agent management framework for Claude Code that transforms your AI coding assistant into a full-featured development platform with multi-agent orchestration, skills system, MCP integration, session management, and semantic code search." The repository backs this with the layout below.
- Architecture (CLAUDE.md lines 72–90): `CLI (click) → Services → Agents → Claude Code subprocess`, with skills and MCP servers below. Packages under `src/claude_mpm/`:
  - `cli/`: Click commands.
  - `agents/`: framework instruction files `PM_INSTRUCTIONS.md`, `WORKFLOW.md`, `BASE_*.md` and `MEMORY.md`, plus bundled agent templates.
  - `skills/`: 61 bundled `SKILL.md` files.
  - `hooks/`: PreToolUse and PostToolUse handlers.
  - `mcp/`, `services/` (a monitor dashboard over Socket.IO), `migrations/` and `commander/` (multi-project orchestration).
- A `plugin/` tree (56 skills) ships as a Claude Code plugin through a separate marketplace repo.
- Agent definitions are pulled from an external git repo (`bobmatnyc/claude-mpm-agents`, cited in PR #890) into `~/.claude-mpm/cache`.
- The product *is* a management layer for model workers. Several of the practices below are product features (circuit breakers, verification gates, session pause/resume, ticketing agent, spec-linked docs, ADR skill, context-budget test) that the author also applies to this repository. Inferred: this makes the repository a rare case where the instruction files are both the shipped product and the developer's own instructions.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `CLAUDE.md` | Dev rules for agents working on the repo: priority-tagged rules, one-file-per-commit, release, security, tests, architecture | 153 lines / 6,661 B | e1b584a9a 2025-07-24 (78 lines) | fd4a23387 2026-06-11 | Agent (Claude trailers); overwritten for 5.5 months by a memory tool's template (see P4) | Yes until June 2026; one stale model id (see P8) |
| PM framework prompt | `src/claude_mpm/agents/PM_INSTRUCTIONS.md` | The orchestrator prompt shipped to users and used on this repo; versioned with `<!-- PM_INSTRUCTIONS_VERSION: 0016 -->` | 394 lines / 24,070 B | eeb9e4406 2025-07-25 (as `INSTRUCTIONS.md`); current name 5e7a75ad5 2025-09-18 | 3ed29947a 2026-07-17 | Agent | Yes; 133 commits |
| Other framework instructions | `agents/WORKFLOW.md`, `BASE_PM.md`, `BASE_AGENT.md`, `BASE_ENGINEER.md`, `MEMORY.md`, `AGENT_DELEGATION.md` | Phase workflow, delivery workflow, base rules per agent type | 245 / 40 / 171 / 395 / 118 / 67 lines | 2025-07 to 2025-08 | 2026-06 | Agent | Yes |
| PM skills (on demand) | `src/claude_mpm/skills/bundled/pm/mpm-*` (21 dirs) | Content moved out of PM_INSTRUCTIONS into skills loaded by trigger (`[SKILL: mpm-pr-workflow]`) | 21 skills | 1b72d7518 2025-12-28 ("populate PM skill files with extracted content") | 2026-06 | Agent | Yes |
| Project-local agent memory | `.claude-mpm/memories/PM_memories.md`, `research.md`, `research_memories.md` | Project overrides: "STRICT DELEGATION RULE (project-specific override)"; MCP stack notes | 125 / 33 / 63 lines | f2754e1c3-era 2025-08; re-added 6ee276972 2026-03-28 | a9a0cd2f2 2026-06-11 | Agent | Yes to June 2026 |
| Repo skills | `.claude/skills/*` (7 skills) | auto-bug-reporter, migration-wizard, trusty-* service skills, test-quality-inspector | 124–243 lines each | 2026-04 to 2026-05 | 2026-06 | Agent | Yes |
| Context-size gate | `tests/test_startup_context_budget.py` + `tests/data/startup_context_baseline.json` | Hard-fails if the 5 framework files + CLAUDE.md exceed 1.2× the committed byte baseline (54,244 B) | 2 files | cd57e70bd 2026-06-11 (#746) | fd4a23387 2026-06-11 | Agent | Yes (in the CI pytest run) |
| Spec-linked docs (SLD) | `docs/specs/*.md` (8 subsystem specs, `README.md`, `AUTHORING.md`, `research/` 7 files), `tests/test_spec_traceability.py` | Behaviour contracts with IDs `SPEC-{SUBSYSTEM}-{NN}~{rev}`; a CI checker verifies docstring ↔ spec IDs (COVERED/UNCOVERED/ORPHANED/OUTDATED) | 72 declared IDs; specs 131–950 lines | fef0d8540 / 391668777 2026-06-01 | hooks.md 2c24b4db3 2026-07-03 | Agent | Written in a burst 2026-06-01..04; little touched after |
| WWL granularity ratchet | `docs/specs/.wwl-baseline.json`, `tests/test_wwl_granularity.py` | Every function over 50 LOC or CC 10 needs WHAT/WHY/LINK docstrings; legacy violations are frozen in a baseline that may only shrink | 3,154 baseline entries (from 3,433) | b409c4237 2026-06-02 | 275b84ab1 2026-06-15 | Agent | Gate yes; draining stopped 2026-06-15 |
| PRD standard | `docs/prd/README.md`, `TEMPLATE.md` | Product intent docs with `PRD-{AREA}-{NN}` IDs that link down to specs | 2 files, **no PRDs** | d40db52ba 2026-06-04 | same | Agent | Template only |
| ADR feature | `docs/features/adr.md`, skill `mpm-adr`, `cli/commands/mpm_init/adr_scaffold.py` | Opt-in ADRs for users' projects | — | 2026-06 | 2026-06 | Agent | **No ADR exists in this repo** |
| Direct-to-main exception log | `docs/process/direct-to-main-exceptions.md` | Audit log of each push that bypassed PR review, with reason and disposition | 1 entry | 2026-06-05 (#664) | same | Agent | One entry only |
| Session reports | `docs/session-reports/<uuid>.{md,html,jsx}` | Per-session cost, autonomy share ("bob_pct 7.9 / mpm_pct 92.1"), turns, title | 1 session | 3e9f43ae3 2026-06-11 (#741) | same | Tool-generated | One preserved |
| Session pause files | `.claude-mpm/sessions/` (gitignored); one archived in `docs/_archive/sessions-2025/session-pause-20251209.md` | "Work Completed / Commits / Pending Work / Resume Instructions" | — | 2025-12 | — | Tool / agent | Feature live; files not committed |
| Optimisation roadmap | `docs/caveman/roadmap.md` | Phase table (Phase 1 COMPLETE; 2–4 Planned; 5 Proposed) | 1 file | aa57725cc 2026-04-05 | same | Agent | Never updated after creation |
| Release notes | `CHANGELOG.md` (11,584 lines), `docs/releases/v6.5.md` (521 non-blank lines) | Release history, appended per `make release-*` | — | 2025-07 | b6a0ff493 2026-07-27 | Agent / release tooling | Yes; ordering defect at the top (see P8) |
| Build counters | `VERSION` (6.5.83), `src/claude_mpm/VERSION`, `BUILD_NUMBER` (602) | Version single source; build counter | — | 357840eab 2025-08-18 (build tracking) | 2026-07-27 | Release tooling | Yes |
| Structure linter | `tools/dev/structure_linter.py`, `make lint-structure` (part of `pre-publish`) | "enforces the project structure rules defined in docs/STRUCTURE.md" (file placement) | — | 39bfba994 2025-08-17 | d97b6607c 2026-07-06 | Agent | Yes; the docstring path is stale (file is now `docs/reference/STRUCTURE.md`) |
| CI workflows | `.github/workflows/test.yml` (pytest + WWL ratchet + clean-workspace guard), `deepeval-tests.yml` (LLM-judged PM/agent behaviour), `guard-sensitive-paths.yml`, `release-wheels.yml` | Gates | 4 files | deepeval d60698ccc 2025-12-06; guard 5a4e16c66 2026-06-05; test.yml 100764389 **2026-06-12** | 25203d34f 2026-08-31 | Agent | Yes |
| Git hooks | `.githooks/pre-push` (blocks direct pushes to main touching sensitive paths), `.githooks/pre-commit` (VERSION→package.json sync), `.pre-commit-config.yaml` (ruff, bandit, detect-secrets, doc8, commitizen) | Local gates | 199 / 50 lines | 2025-08 to 2026-06 | 2026-06 | Agent | Yes |
| Branch protection | GitHub `main` | Required status check `pytest` added July 2026; 0 required reviews by choice | — | (per #941 comment, 2026-07) | — | Owner | Yes |
| Issue tracker | GitHub Issues (650), 201 labels | Primary tracker since Dec 2025 | — | first issue 2025-07-28 | — | Agent through the "ticketing" agent; owner | Yes; 1 open issue at study time |
| Earlier trackers | `tasks/`, `tickets/{epics,issues,tasks}` (ai-trackdown), `.aitrackdown/`, `.ai-trackdown/`, `.claude/todos/`, `todos/`, Linear workspace "1m-hyperdev" (IDs `1M-NNN`) | Ticket files and todo state | — | 2025-07 | removed 2025-08 to 2026-03 | Agent / tool | **No** (see Tried and abandoned) |
| Commit cost trailers | `X-AI-Tokens-In/Out`, `X-AI-Model`, `X-MPM-Version` git trailers via a commit hook | Per-commit model cost attribution | 826 commits | 2026-06-01 | 2026-07-27 | Hook | Stopped when trusty-mpm took over |
| CODEOWNERS | `.github/CODEOWNERS` | Owner review for sensitive paths | 10 lines | 2026-06 | — | Agent | Yes |

## How work flows

**Sizing.** PM_INSTRUCTIONS.md lines 153–168 (HEAD) define a "Task Complexity Detection" table:

| | Simple | Complex |
|---|---|---|
| Scope | <200 lines, one file type, <30 min | >500 lines, multi-service, >1 hour |
| Delegation | One engineer delegation | 5-phase workflow |

The 5 phases are Research → Code Analysis → Implementation → QA → Documentation, each with a gate and a "Skip When" column (lines 171–185). Epics are GitHub issues with checklists of sub-issues (e.g. #255 "[EPIC] Installation and Onboarding Issues - v5.6.101", body lists #276–#278). Earlier, in Aug 2025, epics were ai-trackdown files (`tickets/epics/EP-0001.md` at e1b584a9a, YAML front matter with `subtasks: [ISS-0001…]`).

**Handing out.** A human prompts the PM. The PM must delegate all edits, reads beyond 3 files, `make`, `pytest`, `gh issue` and similar to named agents. This is enforced by a "Prohibitions (CANONICAL -- single source of truth)" table P1–P12 and numbered circuit breakers (PM_INSTRUCTIONS.md lines 11–30 and 261–290). A project-local override makes this stricter: ".claude-mpm/memories/PM_memories.md: 'The "trivial edit < 5 lines" exception in PM instructions does NOT apply here. The user has explicitly requested stricter delegation.'" Subagents run in git worktrees (`isolation: "worktree"`; CLAUDE.md "Worktree Development Workflow").

**Doing.** CLAUDE.md line 23 says "ONE FILE PER COMMIT", rule added 4db85a52a 2026-04-15. Measured adherence is the share of non-merge commits touching exactly one file:

| Months | Share |
|---|---|
| 2025-07 to 2026-03 | 4–33% |
| 2026-04 | 68% |
| 2026-05 | 85% |
| 2026-06 | 54% (squash merges bundle the one-file commits) |

Command: `git log --no-merges --shortstat` per month. Squash-merge bodies keep one bullet per single-file sub-commit (e.g. a556c4605, 76d86363d, 3ed29947a).

**Reviewing and merging.**
- Until 2026-05 almost all work went straight to `main`. First-parent commits ending "(#N)" per month: 0 for 2025-07..11; 36/617 in 2025-12; 7/307 in 2026-04; 99/587 in 2026-05; 178/512 in 2026-06.
- "PR-based delivery workflow as framework default" landed a556c4605 2026-06-02 (#602/#603). PM_INSTRUCTIONS.md line 320 now says: "No direct-to-main… issue-first… squash-merge after CI + QA pass… If `trusty-review` MCP is available… call `review_pr`… APPROVE/APPROVE* proceeds, REQUEST_CHANGES remediates first, BLOCK escalates to user, errors fail open."
- Review is done by a model reviewer (trusty-review) outside GitHub. GitHub search finds 255 merged PRs with no review (about 232 of them by `bobmatnyc` or `bob-duetto`) and 17 approved PRs. 15 of the approved ones are external or second-contributor PRs (e.g. #322, #324, #524); the other two are the owner's two accounts approving each other (#293 by `bobmatnyc`, approved by `bob-duetto`; #558 by `bob-duetto`, approved by `bobmatnyc`). Apart from those, the owner's PRs are not reviewed on GitHub.
- Review findings surface in commit or issue text, e.g. #891 "Reference: PR #890 (trusty-review, grade B+, APPROVE*)".

**Unit of work 1: a release gate that never ran (July 2026).**
1. Intent: v6.5.82 release trouble (#941 second comment: "root-causing why v6.5.82 required three stashes of `.claude/settings.json` and why `make release-patch` failed").
2. Issue #947 was opened by trusty-mpm with root cause, file:line and fix: "Version-consistency validation has therefore been a no-op for every release since ~v4.3.3 (about 10 months)". Cause: the Makefile pointed at `scripts/check_version_consistency.py`, renamed in f4be0f25a 2025-09-19, and `|| echo` masked the failure.
3. PR #950 "fix: restore pre-publish version-consistency enforcement (#947)": 7 checks passed, 0 reviews, merged 2026-07-27, squash b165d569e.
4. Release v6.5.83 (b6a0ff493) followed, with notes appended to `docs/releases/v6.5.md`.
5. Five sibling issues (#943–#948) went through the same path that day.

**Unit of work 2: review → deferred items → follow-up issue → PR (June 2026).**
1. PR #890 added a hook that rewrites "Generated with Claude Code" footers (merged 2026-06-22, 7 checks).
2. The trusty-review grade "B+, APPROVE*" produced 6 "non-blocking advisory items". These were filed as #891 "gh_footer_hook: advisory hardening follow-ups from PR #890 review" (labels `hooks;tech-debt`).
3. PR #903 "fix: gh_footer_hook advisory hardening follow-ups (#891)" closed it on 2026-06-25.
4. A month later the second contributor (`mac-duetto`) hit a different defect in the same hook (#937, "silent in-place mutation… present through v6.5.81"), fixed by PR #938.

Other review-to-follow-up pairs: #878→#879→#880, #883→#884→#885, #650→#651→#669.

## Findings by problem

### P1 Cannot tell what is done

- **What they do:**
  - Status lives in GitHub issues (1 open of 650 at study time) and in release notes appended per release (`docs/releases/v6.5.md`, `CHANGELOG.md`).
  - A live dashboard (`claude-mpm monitor`) shows agent activity, not project status.
  - Session-pause files summarise "Work Completed / Pending Work" per session (`docs/_archive/sessions-2025/session-pause-20251209.md`).
  - A session report records cost and autonomy share (`docs/session-reports/692a072a…md`: `bob_pct: 7.9`, `mpm_pct: 92.1`, cost $12.93, 10h 24m).
  - Earlier, ai-trackdown epics carried progress: commit 40120d5f9 2026-02-08 "docs(tickets): Update EP-0002 progress (2/6 tasks completed)"; 32b965cc2, 3de94641d, b2770c110 and 4d57c358c mark TSK-0002..0005 completed one by one.
- **Evidence the problem shows:**
  - Issue open/close counts are unreliable as status. 42 issues were closed on 2025-11-21 (41 with no comment; 47 issues and PRs in all) and 49 on 2026-02-03 (35 with no comment), all "completed" (GitHub search `closed:<date>`; #63: `state_reason completed`, timeline "labeled 2025-08-20; closed 2025-11-21", 0 comments).
  - The phase epics #62–#74 ("Phase 1: Split Large Files" …) were closed in that sweep. Inferred: a backlog purge rather than verified completion.
  - The SLD checker yields a status per spec ID (COVERED/UNCOVERED/ORPHANED/OUTDATED; `docs/specs/README.md` §7), but only as pytest output. No human-readable status page is generated.
- **Cost:** the agent-generated ticket progress needed one commit per ticket state change (5 commits for EP-0002).
- **Where it breaks:** no single "where things stand" artefact survives. The only roadmap with a status table (`docs/caveman/roadmap.md`, Phase 2–4 "Planned") was never updated after aa57725cc 2026-04-05.

### P2 A fix keeps coming back

- **What they do:**
  - Regression tests per fix, e.g. "test: cover nested-worktree exclusion in structure linter" in d97b6607c.
  - Hook-level "deterministic backstops" on top of instructions: PR #890 says "Instruction + deterministic hook = belt and suspenders".
  - Enforcement moved from prose to code: #922 "Enforce agent `deprecated: true` at the tool-dispatch layer, not just in prose".
- **Evidence the problem shows:**
  - **The `/mcp` slash-command shadowing bug was fixed at least four times:** #438 (2026-04-06), #497 (2026-05-08), #736/#748 (2026-06-11), #932 (2026-07-09). Then a user comment on #931 showed it still present in 6.5.79 because "Migrations only rename directories, never patch content" and "`migrate_skill_cleanup.py`… is not registered". It was finally fixed in 3ed29947a 2026-07-17, which registers the migration and patches `name:`. The commenter: "#438, #497, #736 all hit this same pattern, indicating this will recur."
  - **Instruction patches recur.** `PM_INSTRUCTIONS.md` is the joint third most fix-touched hand-written source file (38 `fix` commits, level with two generated dashboard build files; after `cli/startup.py` 83 and `cli/commands/configure.py` 48; version, lock, changelog and build-number files rank higher; `git log -i --grep='^fix' --name-only`). The PM delegation rule alone was tightened or loosened repeatedly:
    - 168962eed 2025-12-25 "reinforce PM delegation rules"
    - 5f0fc2483 2025-12-29 "PM delegation enforcement"
    - 1d5863fef 2025-12-31 "strengthen PM delegation enforcement to prevent direct source code reading"
    - 137331fa1 2026-02-06 "Allow direct execution of simple operational commands (#291)" (a loosening)
    - abdc3ac67 2026-02-10 "Add 4 critical PM instruction improvements to prevent thrashing"
    - 6ee276972 2026-03-28 "tighten PM delegation rules — eliminate direct execution loopholes"
  - **A gate silently dead for ~10 months** (#947, above). The fix was made in the right place only after a release-pipeline audit.
- **Cost:** 1,277 non-merge commit subjects start with `fix` (28% of 4,544); 1,325 non-merge commits have a message line starting with `fix` (`git log --no-merges -i --grep='^fix'`).
- **Where it breaks:** when the fix lives in an instruction file, the model can still ignore it. The repo answers by adding hooks, but hooks themselves regress (#906 "WorktreeCreate hook outputs `{"continue": true}`… breaking all worktree-isolated agent delegations"; #937).

### P3 Deferred things vanish

- **What they do (2026-06 onward):**
  - Non-blocking review findings become a "follow-ups" issue right away and are usually closed within days: #891→#903 (3 days), #879→#880 (same day), #884→#885 (1 day), #651→#669 (1 day), #931→#934 (8 days), #779 "sweep low-severity review nits from audit PRs".
  - `docs/specs/AUTHORING.md` §3.1 gives every spec an "Open Questions / Future Work" section.
  - The `tech-debt` label (6 uses).
- **Evidence the problem shows:**
  - Deferred items in the earlier trackers did vanish. At removal (af9b0622b 2026-03-14), `tickets/` held 22 tickets, 16 still `status: open`. The commit says "obsolete ticket storage, superseded by mcp-ticketer"; nothing shows they were migrated.
  - The earlier deletion of 204 ticket files (9a600268c 2026-01-07) sat inside a commit titled "feat(dashboard): fix event categorization, file tree enhancements". Its body only says "Archive old scripts and configs to _archive/", yet the tickets were deleted, not moved (`git show -M --name-status`: 204 `D`).
  - Linear-era deferrals (`1M-NNN`, Nov–Dec 2025) live in a private workspace. Docs at HEAD still link to them (`docs/user/agent-sources.md:1447` "[1M-442 …](https://linear.app/workspace/issue/1M-442)").
  - Agent research docs are deliberately not committed (`.gitignore` line 382 `docs/research/*.md`, added 7c1781059 2025-12-08; `docs-local/` "AI-generated planning/research artifacts (branch-local, not for main)", added f0eae1877 2026-03-01). 139 `docs/research` files were added over time; 1 remains.
  - The SLD "Open Questions" sections and the WWL baseline (3,154 legacy violations) are deferred-work stores that stopped draining on 2026-06-15.
- **Cost:** issue-per-follow-up is cheap because agents open the issues (trusty-mpm signature on #947 and #941).
- **Where it breaks:** this only works while the owner is actively running sessions. After July 2026 no follow-up issues appear.

### P4 The instructions keep growing

- **What they do:**
  - Periodic large compressions. PM_INSTRUCTIONS.md peaked at 3,283 lines (a86c9f09b 2025-11-24, "add ticket completeness protocol"). Cuts followed:
    - 2aba66b05 2025-11-25: 2,556, "optimize PM_INSTRUCTIONS.md for token efficiency"
    - 8f28813a7 2025-12-01: 1,684, "extract MCP-specific instructions to agent files"
    - 3efad0cc1 2025-12-23: 947, "holistic cleanup reducing 313 lines (22%)"
    - f4b7b41f8 2025-12-28: 969, "consolidate with skill references"
    - aa57725cc 2026-04-05: **1,142 → 234 lines**, "caveman prompt optimization — 77% token reduction": "Merge 4 duplicate prohibition sections into 1 canonical table… Convert agent catalog from 618 lines of prose to compact routing table… Remove examples/anti-patterns (rules sufficient for frontier models)"
  - It regrew to 394 lines by 2026-07-17.
  - A written rule (e7f4e2e46 2026-04-06): "All agent instruction changes must apply caveman compression before committing: tables over prose, terse voice, no filler… Every token is multiplied by N delegations." This was later moved out of CLAUDE.md (e01290968).
  - A **budget test** (cd57e70bd 2026-06-11, #746): `tests/test_startup_context_budget.py` "hard-fails when the TOTAL exceeds 1.2x the baseline total". Its stated reason: "The assembled PM prompt has grown organically. Without a size guard, incremental additions go unnoticed." At HEAD, PM_INSTRUCTIONS is 24,070 B against a 22,854 B baseline and WORKFLOW.md is 11,669 B against 10,802 B. Both are within budget.
  - Progressive disclosure: 21 `mpm-*` skills loaded by trigger ("Loaded on-demand at 70%+ context usage", PM_INSTRUCTIONS.md "Session Management"). Lazy loading of WORKFLOW.md is in PR #777 ("~1,150 tokens/session saved").
  - CLAUDE.md rewrite (4db85a52a 2026-04-15): "Keep under 200 lines per best-practice constraint". Dedup issue #759 cut CLAUDE.md 7,478 → 6,661 B.
- **Evidence the problem shows:** the PM_INSTRUCTIONS line series is a sawtooth: 229 (2025-09-23) → 1,144 (2025-10-20) → 3,283 (2025-11-24) → 947 (2025-12-23) → 1,510 (2026-01-06) → 801 (2026-01-08) → 1,155 (2026-03-18) → 234 (2026-04-05) → 394 (2026-07-17). Each growth phase matches commits that add a "protocol" after a failure ("enforce ticket-first workflow", "scope protection protocol", "research gate protocol", all 2025-11-23/24).
- **The CLAUDE.md surprise:** the repo's own `CLAUDE.md` was overwritten by the kuzu-memory tool's generated 51-line "# Project Memory Configuration … Framework: Flask" template (`git show <c>:CLAUDE.md | head -1`). This happened at de19fbba0 2025-10-26, f145e2800 2025-11-10, b05187fc2 2025-12-01, 055da463e 2025-12-19, 41ceeb45d 2026-01-23 and 6d168b1a0 2026-02-13 (51, 51, 51, 51, 52 and 50 lines). Four of these erased longer versions: 377 lines (727848be6), 755 (8d6bed311), 350 (e83de3977) and 264 (0872411af); the last two rewrote a file that was already the template. Hand-added rules then accreted on top of the template: 74 lines at a3dff5efb, 85 at 1c060b360, 99 at e7f4e2e46. Removal of kuzu references was authored 2026-03-12 but committed 2026-04-09 (0c8ee0e5c, committer date). The rewrite to a project-specific 152-line file came on 2026-04-15. One overwrite (b05187fc2) was hidden inside "chore: apply code formatting and linting fixes for v5.0.1 release". Inferred: for about 5.5 months the agents working on this repo were reading a memory-tool boilerplate as the project's root instructions.
- **Cost:** at least 10 dedicated compression or refactor commits; a new test and baseline file.
- **Where it breaks:** the 1.2× budget allows 20% growth before failing, and the baseline can be regenerated with `UPDATE_STARTUP_BASELINE=1`.

### P5 Cannot tell which part a change belongs to

- **What they do:**
  - SLD specs per subsystem: CLI, hooks, agents, skills, sessions, integrations, manifest, mutation. Each has a table "ID → section → implementing module(s)" and a `References: SPEC-…` docstring convention.
  - The structure linter enforces file placement.
  - CLAUDE.md "Architecture Overview" lists key packages and links `docs/developer/AGENT_ASSEMBLY_PIPELINE.md`.
  - The "Framework vs. Project Work" distinction was added to CLAUDE.md in 02be1234b 2025-11-23: "Clarifies when working ON Claude MPM framework vs. USING it for projects… Prevents confusion between editing source files vs. deployed agent files".
- **Evidence the problem shows:**
  - The same agent definition exists in several places: bundled source, `.claude/agents/` deployed copies, the external agents repo and a `src/.claude/agents/` mirror.
  - #861 "Agent source-of-truth: src/.claude/agents/ is a non-deploying mirror that drifts from the external source".
  - #862 ".claude/agents/code-analyzer.md and code-critic.md are force-tracked deployed artifacts that drift on every deploy".
  - #764 "sync drifted bundled seed agents (ticketing, rust-engineer); clarify canonical source".
- Coverage at HEAD: 98 of 1,046 Python source files carry spec IDs (`git grep -l -E 'SPEC-[A-Z]+-[0-9]+~[0-9]+' HEAD -- src`).

### P6 Decisions do not persist

- **What they do:**
  - Decisions are recorded inline where agents will read them:
    - CLAUDE.md, 4ed4976fb 2026-04-08: "document adaptive thinking decision — do NOT disable"
    - PM_memories: "neither is deprecated" for kuzu vs trusty
    - Issue comments: #941 "Require ≥1 review for non-member PRs — rejected… Recorded here as a considered decision, not an oversight."
    - The exception log in `docs/process/direct-to-main-exceptions.md`
  - The SLD "Rationale (WHY)" section is part of each spec contract. `~{rev}` bumps mark contract changes, and docstrings on an old revision fail CI as OUTDATED (`docs/specs/README.md` §4).
  - The product ships an ADR feature with an explicit threshold ("Use an ADR only when all three… Architecturally significant… Costly to reverse… Non-obvious from code", `docs/features/adr.md`).
- **Evidence the problem shows:**
  - No ADRs exist in this repo (`git log --all --name-only | grep -iE '(adr|decisions)/'` finds none).
  - The memory backend decision flipped:
    - kuzu-memory made "required dependency" (ba3929be4 2025-10-19)
    - "optional" (aa2e40e91 2025-12-29)
    - "mandatory PM behavior" (935ec70af 2026-03-13)
    - "replace kuzu-memory and mcp-vector-search with trusty-memory and trusty-search" (e66b3048e 2026-05-10)
    - then both supported, "neither is deprecated" (5edf9b08e 2026-05-23, PM_memories.md)
    - PM_INSTRUCTIONS at HEAD labels kuzu "*(deprecated — legacy fallback…)*". The README says "deprecated — superseded by trusty-memory". These contradict PM_memories.
  - The ticketing default flipped three times: aitrackdown → mcp-ticketer primary (5c06f708b 2025-11-13) → GitHub default plus "ask before creating" (c110f5ecf 2026-04-20).
- **Where it breaks:** decisions recorded in a private Linear workspace (Nov–Dec 2025) are not reachable from the repo.

### P7 The product drifts from the intent

- **What they do:**
  - A PRD standard exists (`docs/prd/README.md`: "What problem are we solving, for which users, what must the solution do, and what does success look like?"), designed to link down to spec IDs.
  - The PM's "Verification Ownership" rules require evidence of the actual runtime artefact (PM_INSTRUCTIONS.md lines 210–245: "QA observes the **actual artifact**… NOT sufficient: Unit tests passing, engineer says 'it works'").
  - DeepEval suites (`tests/eval/`, 128 files; CI in `deepeval-tests.yml` since d60698ccc 2025-12-06) check that agents behave as the instructions intend. The intent being tested is the PM's behaviour, not product requirements.
- **Evidence the problem shows:** no PRD was ever written (`docs/prd/` holds only README and TEMPLATE). There is no README-level feature list checked against code; the README version line is stale (see P8). Inferred: owner intent travels through prompts and issues, not through a persisted intent document.

### P8 Documents drift from the code

- **What they do:**
  - SLD's checker catches missing and broken links (not wrong ones; see "Claims versus evidence").
  - The WWL ratchet keeps docstrings on large functions.
  - Periodic "reconcile drifted docs" PRs: 275b84ab1 2026-06-15 "remove ~24.3K LOC of dead code + reconcile drifted docs (#847)"; 6cf1d8292 "reconcile documented minimum Claude Code version (closes #849)"; #914/#915 "audit and correct stale/inaccurate content in 6 bundled mpm-* skills"; #916/#920 "correct stale auto-pause claims".
  - `claude-mpm doctor` checks instruction files (c3fe7a485 2025-08-25 "detecting duplicate CLAUDE.md files").
- **Doc claims I checked against the code at 25203d3:**
  - README line 16: "Current stable version: v6.5.43". `VERSION` is 6.5.83. **Stale.**
  - CLAUDE.md line 83: Planner "routes complex architecture/planning tasks to `claude-opus-4-7`". `src/claude_mpm/manifest/presets/default.json:15` says `"model": "claude-opus-4-8"`. The model refresh in #934 missed CLAUDE.md. **Stale.**
  - CLAUDE.md line 6: "Framework: FastAPI + Click CLI". `pyproject.toml` lists both (plus flask, aiohttp). **Accurate** but incomplete.
  - README lines 34, 519: "56 skills" in the plugin. `plugin/skills` has 56 `SKILL.md` files. **Accurate.**
  - `pyproject.toml` line 13 still declares `"ai-trackdown-pytools>=1.4.0"` as a hard dependency, although 332c2a1d4 2026-03-26 "remove obsolete ai_trackdown_pytools dependency" removed all source uses (0 matches for `ai_trackdown|aitrackdown` under `src/`). **Drift between the commit's claim and the build file.**
  - `CHANGELOG.md` line 1 is "## [6.4.9] (2026-05-25)", above "## v6.5.83 (2026-07-27)" at line 22. **Ordering defect.**
  - `tools/dev/structure_linter.py` docstring cites `docs/STRUCTURE.md`. That file is now `docs/reference/STRUCTURE.md`. **Stale.**
  - Docs link private Linear tickets (`docs/reference/cli-agent-source.md:5`). **Dangling for outside readers.**
- **Problem visible:** the version-consistency gate was dead for ~10 months (#947), a doc/script-path drift with real consequences.

### P9 Work is badly sized or handed out

- **What they do:**
  - The complexity table and phase skipping ("Phase skipping is encouraged for simple tasks. Don't force 5 phases when 2 will do.", PM_INSTRUCTIONS.md line 185).
  - Worktree isolation per subagent.
  - A retry ladder ("Attempt 1 re-delegate… Attempt 2 escalate to Research… Attempt 3 block + require user input", line 189).
  - One file per commit.
- **Evidence the problem shows:**
  - The worktree machinery itself caused regressions: #948 "subagent worktrees clobber the primary checkout's .git/hooks/pre-commit"; #906; #929 (the structure linter "walked into nested git worktrees" and reported 1,080 false-positive violations; "This blocked **every release** for any contributor with an active worktree").
  - Parallel fan-out loses output: PM_INSTRUCTIONS.md line 151, "Empty Output Defect (#573)… prefer **sequential** delegation over large parallel fan-out".
  - Early mega-commits: a0f6098f7 2025-08-06 touched 458 obsolete files plus features; 9a600268c bundled 374 files under a dashboard-fix title.
  - Label sprawl from agents creating labels ad hoc: 201 labels, including 13 priority variants (`priority:high`, `priority: high`, `high-priority`, `P0`–`P3`, …) and 11 phase variants (`phase-1`, `phase:1`, …) (`gh-axi label list`).

### P10 Cannot trust the output

- **What they do:**
  - Forbidden-phrase lists and an evidence format ("`[Agent] verified with [tool]: [specific evidence]`"; forbidden: "should work", "looks correct", "I believe it's working"; PM_INSTRUCTIONS.md lines 201–208).
  - "The PM must specify the observable", with a worked example of a failure: "Engineer returns: '38 tests passing' + commit hashes / PM: '✅ Done — cutting release'. This is CB#3 + CB#8."
  - "Raw Output Rule: show actual test runner output, not paraphrased claims" (BASE_AGENT, aa57725cc).
  - An LLM reviewer (trusty-review) with grades.
  - DeepEval behavioural tests in CI.
  - Mutation testing to "kill mutation survivors" (71fa52a39; `claude-mpm mutate`, 910125490).
  - Code-contract pyramid (CLAUDE.md "Code Contracts").
  - A pre-push guard plus CI backstop for credential files. The owner reads those (CODEOWNERS) and logs every bypass.
- **Evidence the problem shows:**
  - CI had no general pytest job until **2026-06-12** (test.yml header: "Before this workflow the repository had no general pytest CI job, so the WWL baseline ratchet (and every other test) could silently rot").
  - `main` required zero status checks until July 2026 (#941: "there was no gate"). The owner then added `pytest` as required but kept 0 required reviews: "this repo is effectively solo-maintained — a global `required_approving_review_count: 1` would force an admin-bypass on every self-authored PR… trains exactly the 'bypass is routine' habit".
  - A release gate faked success for 10 months (#947).
  - "release CI watch selects the wrong workflow run and reports false success" (#946).
  - Tests corrupted real config (#945).
- **What the human reads (inferred from the artefacts):**
  - credential and security paths (forced PR, CODEOWNERS)
  - review verdicts that escalate (BLOCK → user)
  - session reports and costs
  - external contributor PRs (15 of the 17 approved PRs; the other 2 are the owner's two accounts approving each other)

  The owner trusts the model on everything else: 255 merged PRs have no review.

### P11 Overwhelm over time

- **What they do:**
  - Session pause/resume (files with "Pending Work" and "Resume Instructions").
  - Auto-pause at 70/85/95% context (README; later disabled: da5166603 2026-06-04 "disable context auto-pause, preserve token metering").
  - Persistent memory MCP (kuzu → trusty-memory) queried before research: "Context-First Protocol (MANDATORY)… 1. Query memory first".
  - Session reports with autonomy percentage and cost.
  - Per-commit token and cost trailers (826 commits with `X-AI-Tokens-Out`, 2026-06-01 to 2026-07-27).
  - "PM Autonomous Mode… Never ask 'should I proceed?'" (PM_INSTRUCTIONS.md line 197) to save human attention.
- **Evidence the problem shows:**
  - Tracker churn: five tracking systems in 13 months (see "Tried and abandoned").
  - Mass issue closures.
  - Repeated documentation purges (P12).
  - Activity stopped after July 2026 as the author's tooling moved to trusty-tools (Inferred).
- **Cost:** memory tooling generated churn of its own. It is the source of the CLAUDE.md overwrites (P4), and "kuzu" appears in 34 commit subjects (`git log --format=%s | grep -ci kuzu`).

### P12 Document sprawl

- **What they do:** periodic mass pruning plus archive folders, plus gitignoring agent research output.
- **Evidence the problem shows** (`git ls-tree -r HEAD -- docs | wc -l` at each date):

| Date | Files in `docs/` |
|---|---|
| 2025-07-31 | 176 |
| 2025-08-31 | 685 |
| 2025-09-30 | 733 |
| 2025-10-27 | 583 |
| 2025-10-29 | **21** |
| 2025-12-07 | 379 |
| 2025-12-09 | **152** |
| 2026-01-31 | 384 |
| 2026-03-31 | 410 |
| 2026-06-30 | 487 |
| HEAD | 487 |

- The purges, with their commit messages:
  - 61fd4f228 2025-10-28: "Aggressive pruning: 364 files → 13 files (97% reduction)… Documentation: 159,578 lines → 4,313 lines"
  - 33bdb1c4c 2025-10-22: "remove /docs/_archive/ directory (1.3 MB, 151 files)… Archive content is historical and redundant with git history"
  - 2d596b625 2025-12-08: "Remove 200+ obsolete research, implementation, and QA reports"
  - e03ced779 2026-01-07: "comprehensive documentation restructure and cleanup"
- `docs/_archive/` came back after deletion and holds 195 files at HEAD (dated sub-folders such as `research-2026-q1`, `sessions-2025`).
- Totals: 3,431 markdown files were added in history and 2,495 deleted (`git log --no-renames --name-status -- '*.md'`; 3,431 − 2,495 = the 936 at HEAD). Root markdown peaked at 24 files on 2025-08-31.
- Inferred cause: PM_INSTRUCTIONS "Documentation Routing" tells agents to write `{docs_path}/{topic}-{date}.md` when there is no ticket (lines 329–335). That route produces dated research files.
- **Cost:** each purge is a large commit that is hard to review (e.g. 238 md files deleted in 2d596b625). Archive deletions rely on "/tmp" backups (33bdb1c4c: "Created backup at /tmp/docs_archive_backup_…").

### Other: Dogfooding instability (the tool manages its own repo)

- Because claude-mpm and its integrations run on their own source tree, product bugs damage the management surface:
  - the kuzu template overwriting CLAUDE.md (P4)
  - `.etag_cache.json` written into skill trees: #882; 34 such files are still tracked under `plugin/skills` at HEAD
  - "outputStyle guard reads global settings but writes project-local, causing permanent tracked-file drift" (#943)
  - the test suite corrupting `.claude-mpm/configuration.yaml` (#945)
  - deployed agents force-tracked and drifting (#862)
- `.claude/` was committed with 91 TodoWrite JSON files and 39 shell snapshots until 56a18e086 2025-08-13 "remove .claude directory from version control".

## Intent and status: the hypothesis

Partly found, late, and only for the engineering-contract half.

- **High-level wishes:**
  - A PRD standard was created on 2026-06-04 (d40db52ba, "two distinct documentation standards — Product PRD + Engineering Spec (de-hybridized)"). It has an ID grammar `PRD-{AREA}-{NN}` and a "Linked Specs" traceability table meant to point down to specs.
  - **No PRD was ever written**; `docs/prd/` holds only `README.md` and `TEMPLATE.md`. The owner's wishes live in prompts, GitHub issues and instruction files.
- **Decisions and contracts checked against the product:**
  - Spec-Linked Documentation (SLD) was built over 2026-06-01..04: 7 research docs, a convention guide, 8 subsystem specs, a zero-dependency pytest checker (391668777) and a WWL ratchet (b409c4237).
  - It does exactly "investigate each for where the product does or does not fit", but mechanically. Each spec ID gets a four-status verdict (COVERED / UNCOVERED / ORPHANED / OUTDATED), and OUTDATED fails CI when code cites an old `~rev`.
  - The WWL baseline is the checklist of where code lacks a WHAT/WHY/LINK: 3,433 entries at creation, 3,422 on 2026-06-02, 3,402 on 2026-06-12, 3,154 on 2026-06-15. It was not updated after that.
  - Seventy-two spec IDs are declared. Code cites 78 distinct ID strings; the extras are examples inside skill reference files, not orphans. 98 of 1,046 source files carry spec references.
- **How well it worked:**
  - The checker runs in CI and forced follow-up commits (8bbf6e86d "add WWL doc-comment to SessionPauseManager._terminate_one_mcp_process (#933)", subject "unblock CI" in the PR list).
  - One spec was updated with a feature (hooks.md in 2c24b4db3 2026-07-03).
  - The others have not been edited since 2026-06-02..17.
  - The authors call the gate a floor, not proof: "Treat a passing traceability check as a signal that the codebase is maintaining the form of the convention, not as proof that the codebase correctly implements its specs" (`docs/specs/README.md` §3).
  - There is no human-facing status view; the status is pytest output.
- **What happened over time:** it was introduced in the project's last full month of activity (June 2026). Activity then stopped, so it is too young to judge. Inferred: it is the most complete instance of the hypothesis in this repo. Its weak link is the missing top layer (PRDs), so it checks code against engineering contracts written by the same agents rather than against owner intent.
- **The earlier, operational version of "status checklists":**
  - ai-trackdown epics with `- [ ] ISS-0001…` checklists (EP-0001 at e1b584a9a) and agent commits marking tasks completed (EP-0002, Feb 2026).
  - Epics as GitHub issues with sub-issue lists (#255).
  - Both were dropped or bulk-closed (see below).

## Instruction files in detail

**Sizes over time (lines; `git show <c>:<file> | wc -l`):**

| Date | Commit | CLAUDE.md | PM_INSTRUCTIONS.md (incl. predecessor `INSTRUCTIONS.md`) | Note |
|---|---|---|---|---|
| 2025-07-24 | e1b584a9a | 78 | — | first import |
| 2025-08-14 | c2dac5095 | 256 | — | |
| 2025-09-18 | 5e7a75ad5 / 332a8cfca | 336 | 510 → 121 | "pre-optimization checkpoint" then "optimize PM instructions" |
| 2025-10-20 | 4d8394c6c | 377 | 1,144 | |
| 2025-10-26 | de19fbba0 | **51** (kuzu template) | | first overwrite |
| 2025-11-07 | edc629d3c | 0 (renamed to `docs/developer/memory-integration.md`) | | |
| 2025-11-10 | 8d6bed311 → f145e2800 | 755 → **51** | 974 | overwritten the same day |
| 2025-11-24 | a86c9f09b | 197 | **3,283** (peak) | ticket protocols |
| 2025-12-01 | e83de3977 → b05187fc2 | 350 → **51** | 1,684 → 1,210 | |
| 2025-12-05 | 0872411af | 264 | 1,175 | |
| 2025-12-19 | 055da463e | **51** | | |
| 2025-12-23 | 3efad0cc1 | | 947 | "holistic cleanup" |
| 2026-01-06/08 | 0ed3282b5 / 10de4062e | 52 | 1,510 / 801 | |
| 2026-03-18 | 474ce9566 | 85 (template + rules) | 1,155 | |
| 2026-04-05 | aa57725cc | | **234** | caveman −77% |
| 2026-04-09 | 0c8ee0e5c (committed) | 42 | | kuzu removed |
| 2026-04-15 | 4db85a52a | 152 | | rewrite, "Keep under 200 lines" |
| 2026-06-02 | a556c4605 | 188 | 384 | PR-delivery rules |
| 2026-06-11 | fd4a23387 | 153 | 390 | dedup (#759) + budget test |
| 2026-07-17 | 3ed29947a | 153 | 394 | |

Other files:
- WORKFLOW.md: 359 → 110 lines (3efad0cc1), 245 at HEAD.
- BASE_PM.md: peak 481 (2025-09), 40 at HEAD.
- BASE_AGENT.md: 420 (2026-03) → 171 at HEAD.

**Structure at HEAD:**
- CLAUDE.md uses priority tiers (🔴 CRITICAL / 🟡 IMPORTANT / 🟢 RECOMMENDED / ⚪ OPTIONAL) with short sections and pointers out ("Canonical worktree workflow: see `src/claude_mpm/agents/WORKFLOW.md`").
- PM_INSTRUCTIONS.md is tables-first:
  - a "single source of truth" Prohibitions table
  - an allowlist and model routing
  - complexity detection and the 5-phase table
  - verification gates and circuit breakers
  - one-line `[SKILL: …]` pointers to on-demand skills

**Layering:**
1. Shipped framework files (PM_INSTRUCTIONS, WORKFLOW, MEMORY, AGENT_DELEGATION, BASE_*), assembled by `InstructionCacheService`.
2. The project's CLAUDE.md.
3. Project memory overrides (`.claude-mpm/memories/PM_memories.md`, stricter than the framework).
4. On-demand skills (bundled `mpm-*`, repo `.claude/skills/`).
5. Agent definitions from an external repo.

A "PM instruction override system with self-awareness" (2908a1cd0 2026-03-19) and a deployed copy `PM_INSTRUCTIONS_DEPLOYED.md` with a version tag (#757) sit between layers 1 and 2.

**How it is kept small:**
- tables over prose and no examples (caveman)
- moving rarely used content to skills (c2a2e278d, f4b7b41f8, 1b72d7518)
- lazy-loading WORKFLOW.md (#777)
- the 1.2× byte-budget test
- dedup issues (#759, #763 "resolve skill overlaps + stale content")

Moved out:
- MCP specifics → agent files (8f28813a7)
- release workflow → local-ops memory (3efad0cc1)
- model tiering and adaptive-thinking docs → `docs/optimization.md` (e01290968)
- ticketing detail → `mpm-ticketing-integration` skill

**Why it is not small:** each behavioural failure is answered with a new protocol or circuit breaker (circuit breakers numbered up to CB#14; "Anti-pattern that caused this failure" sections), and the file accretes them between compressions.

## What the human reads and what is trusted

Evidence-based (not stated as a policy):
- **Forced human review:**
  - Credential and identity files (CLAUDE.md "Security: credential files"; `.githooks/pre-push`; `guard-sensitive-paths.yml`; CODEOWNERS).
  - Every bypass is logged with a disposition in `docs/process/direct-to-main-exceptions.md`. Even that entry was "retroactively reviewed (trusty-review verdict: APPROVE, B+…)".
- **Escalations:**
  - trusty-review BLOCK → user.
  - "Ask user ONLY if <90% success probability" (PM_INSTRUCTIONS.md line 197).
  - The ticketing agent must "confirm with user before auto-creating a GitHub issue" (c110f5ecf).
- **Summaries:** session reports (cost, autonomy %, delegations), session-pause summaries, release notes, and QA reports that must quote the observable "verbatim".
- **External contributions:** nearly all PRs with GitHub reviews (15 of 17 approved; the other 2 are cross-approvals between the owner's two accounts; 7 changes-requested).
- **Trusted without human reading:** the 255 PRs merged with no review (about 232 by the owner's two accounts), gated by CI (since 2026-06-12) and the model reviewer. #941 makes the trade-off explicit (no required reviews on a solo repo).
- The session report shows the human did 7.9% of turns in one 10-hour session (`docs/session-reports/692a072a…md`). That is a single sample.

## How practices changed over time

| Date | Event | Citation |
|---|---|---|
| 2025-07-24 | Import with ai-trackdown `tasks/` and `tickets/` (EP/ISS/TSK files) and a `scripts/ticket` wrapper; TODO-extraction tickets auto-generated from QA output ("This ticket was automatically generated by Claude Code hooks") | e1b584a9a `tickets/tasks/TSK-0002.md` |
| 2025-07-28 | ai-trackdown items mirrored to GitHub issues ("ISS-0031: Implement Module Security Controls", #14–#24) | issues #1–#24 |
| 2025-08-06 | 79 ticket files deleted in a mixed "major system improvements" commit | a0f6098f7 |
| 2025-08-10 / 08-13 | `.claude-mpm/` and `.claude/` (91 TodoWrite JSONs) removed from git | 0093afe35, 56a18e086 |
| 2025-08-17 | Structure linter | 39bfba994 |
| 2025-08-20/21 | Refactor epics and phases as GitHub issues (#48–#74) | issues list |
| 2025-09–10 | No tracker IDs in commits (0 trackdown/Linear refs in Sep) | commit-message scan |
| 2025-10-19 | kuzu-memory made required; its template starts overwriting CLAUDE.md (10-26) | ba3929be4, de19fbba0 |
| 2025-10-28 | docs purge 364 → 13 files | 61fd4f228 |
| 2025-11-13..24 | mcp-ticketer + Linear (`1M-NNN`); "ticket-first workflow with mandatory traceability"; PM_INSTRUCTIONS peaks at 3,283 lines | 5c06f708b, 02be1234b, a86c9f09b |
| 2025-11-21 | 42 issues bulk-closed | issues TSV; GitHub search `closed:2025-11-21` |
| 2025-12-05/06 | DeepEval PM-behaviour tests + CI; "TkDD protocol (Ticket-Driven Development)" | 78f2ced0f, d60698ccc |
| 2025-12-08 | docs purge (200+ files); `docs/research/*.md` gitignored | 2d596b625, 7c1781059 |
| 2025-12 | GitHub issues become primary (55 commits cite `#N`; last Linear refs) | commit-message scan |
| 2025-12-28 | PM content moved into `mpm-*` skills | 1b72d7518, f4b7b41f8 |
| 2026-01-07 | 204 ticket files deleted inside a dashboard commit; AutoTodos POC (hook errors → todos) | 9a600268c, 7b58b42cf |
| 2026-02-08..16 | `tickets/` briefly revived (EP-0002, EP-0003, TSK-0001..6) | 8d2c558e7 … 4a456ed4f |
| 2026-03-01 | `docs-local/` gitignored as branch-local AI planning | f0eae1877 |
| 2026-03-14 | `.ai-trackdown/` + `tickets/` + `_archive/` removed, "superseded by mcp-ticketer" | af9b0622b |
| 2026-04-05/06 | Caveman compression −77% and a rule to apply it to every instruction change | aa57725cc, e7f4e2e46 |
| 2026-04-09/15 | kuzu template removed from CLAUDE.md; rewrite with priority tiers and the one-file-per-commit rule | 0c8ee0e5c, 4db85a52a |
| 2026-04-20 | GitHub is the default tracker; aitrackdown "last-resort"; ask before creating issues | c110f5ecf, 0e9e987ea |
| 2026-05-10 | kuzu/mcp-vector-search → trusty-memory/trusty-search | e66b3048e |
| 2026-06-01..04 | SLD specs + checker + WWL ratchet + PRD/Spec standards | fef0d8540, 391668777, b409c4237, d40db52ba |
| 2026-06-01 | Per-commit X-AI token trailers | first `X-AI-Tokens` commit |
| 2026-06-02 | PR-based delivery is the default; trusty-review gate before squash-merge | a556c4605 |
| 2026-06-05 | Sensitive-path guard + exception log | 5a4e16c66, #664 |
| 2026-06-11 | Startup-context budget test | cd57e70bd |
| 2026-06-12 | First general pytest CI workflow | 100764389 |
| 2026-06-17 | Mutation testing service | e5aa16190, 910125490 |
| 2026-07-17 → 08-31 | Commits signed "Generated with trusty-mpm"; `ws/tm-claude-mpm-01` workstream labels; required `pytest` check added | 3ed29947a, #941 |

## Tried and abandoned

1. **ai-trackdown file tickets (`tasks/`, `tickets/`, `.aitrackdown/`, `.ai-trackdown/`).**
   - Introduced: before the first commit (present at e1b584a9a 2025-07-24).
   - Peak: 204 files (2025-09-14 to 2025-12-01).
   - Mass-deleted in 9a600268c 2026-01-07 (inside a dashboard commit), briefly revived Feb 2026, removed in af9b0622b 2026-03-14: "legacy AI trackdown config, superseded by mcp-ticketer… obsolete ticket storage".
   - The dependency `ai-trackdown-pytools` was "removed" in 332c2a1d4 2026-03-26 but is still in `pyproject.toml`.
   - Replaced by mcp-ticketer → GitHub Issues.
   - Author says (per notes): a blog post "Why I Switched My Workflow to TrackDown". The repository confirms TrackDown use (ai-trackdown-pytools, created 2025-07-11 per the API) and then its abandonment within this repo. The last push to `ai-trackdown-pytools` was 2025-08-24.
2. **Linear via mcp-ticketer (`1M-NNN`).**
   - 37 commits in Nov 2025 and 39 in Dec 2025 cite Linear IDs; none before or after.
   - Replaced by GitHub issues (c110f5ecf 2026-04-20 made GitHub the default).
   - Stated reason: none found. Inferred: public repo, external contributors, and `gh`/GitHub MCP tooling.
3. **Committed agent todo state (`.claude/todos/*.json`, `todos/`, `.claude-mpm/todos/`).**
   - Jul–Aug 2025; removed by 56a18e086 2025-08-13: "properly separates version-controlled source from runtime-generated files".
   - Replaced by none in-repo; AutoTodos (2026-01) is a hook-error-to-todo POC.
4. **Hook-generated tickets from QA output (TODO extraction).**
   - Present 2025-07. Only one `auto-generated` ticket remained at removal.
   - Inferred: dropped because it generated noise.
5. **kuzu-memory as required project memory, and its generated CLAUDE.md.**
   - Required 2025-10-19; optional 2025-12-29; "mandatory PM behavior" 2026-03-13; replaced by trusty-memory 2026-05-10; then both "supported" 2026-05-23.
   - The `kuzu-memories/` dir was removed by 0c8ee0e5c.
6. **Archive folders as the way to keep old docs.**
   - `docs/_archive` deleted 2025-10-22 ("redundant with git history"), recreated, 195 files at HEAD.
   - Root `_archive/` removed 2026-03-14. Not abandoned; cycles.
7. **Very long PM prompt with examples and anti-patterns.**
   - Abandoned 2026-04-05: "Remove examples/anti-patterns (rules sufficient for frontier models)".
   - Partly reintroduced: the "Anti-pattern that caused this failure" section is back at HEAD (PM_INSTRUCTIONS.md lines 240–245).
8. **Direct-to-main development.**
   - Default until 2026-06-02; replaced by issue → branch → PR → squash with an exception log.
9. **Auto-pause at context thresholds.**
   - Advertised in the README; disabled by da5166603 2026-06-04 ("disable context auto-pause, preserve token metering"). The README still advertises it (README "Auto-Pause - Automatic context summaries at 70%/85%/95% thresholds"), so this is also P8.
10. **claude-mpm itself as the orchestrator for this repo.**
    - Inferred: superseded by trusty-mpm from `bobmatnyc/trusty-tools`. The last 7 trailer-bearing commits use "Generated with trusty-mpm", and trusty-tools' description says "…and the MPM multi-agent platform".

## Claims versus evidence

- **"Caveman" compression preserved all rules and improved quality.**
  - Author says (aa57725cc): "All functional rules preserved… Pilot validation: Quality improved from 3.75/5 to 4.40/5 on Weather Alerting Service challenge" (`docs/caveman/roadmap.md`).
  - Backing in the repo: line counts confirm the size claim (1,142 → 234). The quality figure is a single pilot whose data I did not find in the repo.
  - Later fixes re-added rules (e.g. c5f625bcf "add worktree git-repo guard and CB#11", 2026-05-20).
- **SLD "atomic spec+docstring+code update as a single agent action".**
  - Author says: `docs/specs/README.md` §3.
  - Backing: the checker exists and runs in CI. However, 7 of 8 specs were not edited after early June, while their subsystems kept changing. Example: 28 `fix` commits touched `src/claude_mpm/hooks` in June–July 2026, against one hooks.md update (2c24b4db3). The README is candid that the check "does not catch wrong links".
- **"No direct-to-main".**
  - Author says: PM_INSTRUCTIONS.md line 320.
  - Backing: in 2026-06, 178 of 512 first-parent commits are PR squashes. Of the rest, excluding release bumps, lock updates and release notes (allowed exemptions), 119 non-PR commits landed on 2026-06-01/02 (before and while the rule was introduced) and about 65 more through the month (e.g. 21 on 2026-06-15). The exception log has 1 entry. Inferred: the rule was not fully followed in its first month.
- **"ONE FILE PER COMMIT".** Followed by 85% of non-merge commits in May 2026, from about 30% before the rule.
- **README "47+ Specialized Agents".** Agents live in an external repo; not verifiable here.
- **README "Current stable version: v6.5.43".** False at HEAD (6.5.83).
- **The ticket "superseded" claim in af9b0622b.** 16 open tickets were deleted, with no migration evidence.

## Costs, limits, and what does not transfer

- **Suits:** a single owner running many parallel model sessions on a tool whose product *is* agent governance. Investing in hooks, budget tests and behavioural evals pays off twice there, because the same machinery ships to users.
- **Costs seen in the repo:**
  - 28% of non-merge commit subjects are fixes.
  - PM_INSTRUCTIONS is the joint third most-fixed hand-written source file.
  - Five tracker systems in 13 months.
  - Repeated documentation purges of hundreds of files.
  - 201 labels with duplicate vocabularies.
  - A root CLAUDE.md clobbered for 5.5 months by the project's own integration.
  - Gates that were absent (no CI pytest until June 2026; no required checks until July 2026) or silently dead (#947).
  - Instruction compression is repeated work, because failure-driven protocols re-accrete.
- **Does not transfer:**
  - Many enforcement mechanisms assume Claude Code specifics (PreToolUse hooks, Agent tool `isolation: "worktree"`, model-frontmatter bugs such as anthropics/claude-code#44385 cited in PM_INSTRUCTIONS).
  - The trusty-* review and memory services are the author's own infrastructure.
  - The "no required reviews" stance fits a solo repo only.
  - SLD needs specs to be kept current by the same agents that write code. Here that discipline lasted about two weeks before activity stopped, so its long-term upkeep is untested.
- **Would not apply:** teams needing a human-readable status board. Nothing in the repo renders where things stand, apart from the GitHub issue list and pytest output.

## Notable excerpts

- CLAUDE.md (25203d3) lines 23–25: "**ONE FILE PER COMMIT.** Never bundle multiple file changes into a single commit. … Use `Closes #N` in the commit body to auto-close a GitHub issue".
- PM_INSTRUCTIONS.md (25203d3) line 11: "## Prohibitions (CANONICAL -- single source of truth)  All other sections reference this table. Violation = Circuit Breaker triggered." Line 30: "No exceptions for 'trivial', 'documented', or cost-saving arguments."
- PM_INSTRUCTIONS.md lines 240–245: "### Anti-pattern that caused this failure > Engineer returns: '38 tests passing' + commit hashes > PM: '✅ Done — cutting release'. This is CB#3 + CB#8."
- e7f4e2e46 (2026-04-06): "All agent instruction changes must apply caveman compression before committing: tables over prose, terse voice, no filler, remove generic advice. Every token is multiplied by N delegations."
- `tests/test_startup_context_budget.py` header: "WHY: The assembled PM prompt has grown organically. Without a size guard, incremental additions go unnoticed until they cause measurable token-cost and latency regressions in production."
- `docs/specs/README.md` §3: "The CI check is a necessary condition, not a sufficient condition. … An agent … may write `References: SPEC-HOOKS-01` under the wrong function. The CI check will pass. The trace will look correct. The coverage is a lie."
- Issue #947: "Version-consistency validation has therefore been a no-op for every release since ~v4.3.3 (about 10 months). The fallback wording is actively misleading".
- Issue #941 (owner comment): "this repo is effectively solo-maintained — a global `required_approving_review_count: 1` would force an admin-bypass on every self-authored PR …, which trains exactly the 'bypass is routine' habit this issue is trying to close off."
- af9b0622b (2026-03-14): "tickets/: obsolete ticket storage, superseded by mcp-ticketer".
- 61fd4f228 (2025-10-28): "Aggressive pruning: 364 files → 13 files (97% reduction)".

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| ai-trackdown file tickets (EP/ISS/TSK) with checklists | P1, P3, P9 | ≤2025-07-24 | Abandoned 2026-03-14 | e1b584a9a; af9b0622b |
| Linear via mcp-ticketer (`1M-NNN`) | P1, P3 | 2025-11 | Abandoned (GitHub default 2026-04-20) | 5c06f708b; c110f5ecf |
| GitHub issues as tracker; epics with sub-issue lists | P1, P3, P9 | 2025-07-28 (primary from 2025-12) | In use | #255; issues TSV |
| Review findings → "follow-ups" issue → PR | P3, P10 | 2026-06 | In use (until activity stopped) | #891/#903; #879/#880; #651/#669 |
| PM delegation prohibitions + circuit breakers | P9, P10 | 2025-08 | In use, repeatedly re-tuned | PM_INSTRUCTIONS.md L11–30, L261–290; 6ee276972 |
| Project-local stricter override in agent memory | P4, P9 | 2026-03-28 | In use | `.claude-mpm/memories/PM_memories.md` |
| Verification gates: observable artefact, forbidden phrases | P10, P7 | 2025-09 (strengthened 2026-06) | In use | PM_INSTRUCTIONS.md L201–245 |
| Caveman compression of instructions | P4 | 2026-04-05 | Rule moved out of CLAUDE.md; file regrew 234→394 | aa57725cc; e7f4e2e46; e01290968 |
| Instruction content moved to on-demand skills | P4, P12 | 2025-12-28 | In use | 1b72d7518; f4b7b41f8 |
| Startup-context byte budget test (1.2×) | P4 | 2026-06-11 | In use | cd57e70bd; tests/test_startup_context_budget.py |
| Priority-tiered CLAUDE.md under 200 lines | P4 | 2026-04-15 | In use | 4db85a52a |
| One file per commit | P9, P2 | 2026-04-15 | In use (85% in May 2026) | CLAUDE.md L23 |
| PR-based delivery, squash-merge, model PR review (trusty-review) | P10, P2 | 2026-06-02 | In use | a556c4605; PM_INSTRUCTIONS.md L320 |
| Direct-to-main exception log | P10, P6 | 2026-06-05 | In use (1 entry) | docs/process/direct-to-main-exceptions.md |
| Sensitive-path pre-push guard + CI backstop + CODEOWNERS | P10 | 2026-06-05 | In use | 5a4e16c66 |
| General pytest CI; required `pytest` status check | P10, P2 | 2026-06-12 / 2026-07 | In use | 100764389; #941 |
| DeepEval behavioural tests of agent instructions | P10, P7 | 2025-12-05 | In use (rarely edited after Dec 2025) | 78f2ced0f; d60698ccc |
| Spec-Linked Documentation + traceability checker | P8, P5, P6, P7 | 2026-06-01 | In use; specs mostly unedited after June | docs/specs/README.md; 391668777 |
| WWL docstring ratchet with frozen legacy baseline | P8, P3 | 2026-06-02 | Gate in use; baseline draining stopped 2026-06-15 | b409c4237; 275b84ab1 |
| PRD standard linking to specs | P7 | 2026-06-04 | Template only, no PRDs | docs/prd/README.md |
| ADR feature (opt-in, threshold) | P6 | 2026-06 | Shipped to users; none in this repo | docs/features/adr.md |
| Structure linter in pre-publish | P12, P5 | 2025-08-17 | In use | 39bfba994; d97b6607c |
| Mass documentation purges + `_archive/` | P12, P8 | 2025-10 | Recurring | 61fd4f228; 2d596b625; 33bdb1c4c |
| Gitignore agent research and planning output | P12, P3 | 2025-12-08 / 2026-03-01 | In use | 7c1781059; f0eae1877 |
| Session pause/resume summaries | P11, P1 | 2025-12 | In use (files gitignored) | session-pause-20251209.md |
| Session reports with cost and autonomy % | P11, P10 | 2026-06-11 | One preserved | docs/session-reports/692a072a… |
| Per-commit AI token and model trailers | P11, P10 | 2026-06-01 | Stopped 2026-07-27 | `X-AI-Tokens-*` in 826 commits |
| Memory MCP queried before research (kuzu → trusty) | P11, P6 | 2025-09 | In use (backend churned) | e66b3048e; PM_INSTRUCTIONS "Context-First Protocol" |
| Mutation testing to test the tests | P10 | 2026-06-17 | On-demand only | 910125490; test.yml header |
| Committing `.claude/todos` agent state | P1, P3 | 2025-07 | Abandoned 2025-08-13 | 56a18e086 |

## Open questions and thin evidence

- **Why trackers were switched:** no commit states a reason for leaving Linear, or for leaving ai-trackdown beyond "superseded". The author's blog was not read, and the repo does not show the TrackDown *adoption* moment because it predates the first commit.
- **Bulk issue closures** (2025-11-21, 2026-02-03, 2026-03-28, 2026-06-11): 41 of the 42 issues closed on 2025-11-21 had no comments, and I did not verify which were actually done. Some 2026-06 bulk days are genuine one-day PR bursts (#761–#780).
- **trusty-review:** verdicts are not stored in GitHub (no GitHub reviews on the owner's PRs apart from two cross-approvals between his two accounts, #293 and #558). I saw grades only in issue and commit text, so I cannot measure how often it blocked.
- **Missing workflow files:** dependabot PRs in Aug 2025 bumped actions (e.g. `actions/checkout`, `nwtgck/actions-netlify`), yet no workflow file other than the four current ones ever appears in history (`git log -- .github`). Either the PRs targeted nothing or history was rewritten; unresolved.
- **Whether work stopped or moved:** that activity moved to trusty-tools is inferred from footers, labels (`trusty-mpm`, `ws/tm-claude-mpm-01`) and the other repo's metadata. I did not study trusty-tools.
- **SLD effectiveness:** only about 2.5 months between its introduction and the last commit, too short to judge whether spec upkeep survives.
- **Long-lived checker:** the checker has a "draft-status exemption" (cfad34757); I did not measure how many specs or sections are Draft.
