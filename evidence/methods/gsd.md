# GSD (Get Shit Done)

A packaged prompt system (slash commands, subagent definitions, workflow prompts and a Node CLI, `gsd-tools`) that runs a coding agent through a fixed milestone → phase → plan loop. It keeps the project's state in a committed `.planning/` directory of Markdown files (PROJECT, REQUIREMENTS, ROADMAP, STATE, per-phase CONTEXT/PLAN/SUMMARY/VERIFICATION).

## Studied

- Main repository: https://github.com/open-gsd/gsd-core. Cloned in full. HEAD `15007d14e` (`15007d14ea51e4814764f69d8cc067d02227b3fb`), 2026-12-09, "chore(#4036): CI timeout budget history update (#7120)". 7,000 commits (`git rev-list --count HEAD`). The first commit is `1fe3fa427`, 2025-12-14, "Initial commit: Get Shit Done - meta-prompting system for Claude Code", by Lex Christopherson (glittercowboy / "TÂCHES").
- Date of study: 2026-12-09.
- Predecessor and sibling, read through the API only:
  - https://github.com/gsd-build/get-shit-done is archived. Created 2025-12-14, last pushed 2026-05-31, 64,069 stars, 5,451 forks, 2,928 commits (the `rel="last"` page of `commits?per_page=1`). Its README now reads "# GSD Has Moved … continues as **GSD Core**". gsd-core holds the same history up to its rebrand: 2,939 commits up to 2026-05-22. The archived repo's last commits (for example `bdcaab2c7`, 2026-05-31) are not in gsd-core.
  - https://github.com/open-gsd/gsd-pi ("GSD 2"/"GSD Pi") has 4,717 commits (same method) and 1,412 stars. It uses a `.gsd/` directory with milestones, slices and tasks (README via API).
  - gsd-core itself has 12,143 stars and 482 open issues (API, 2026-12-09).
- Model authorship of gsd-core:
  - 3,125 of 7,000 commits carry a `Co-authored-by: Claude…` trailer. Command: `git log --format='%H%x00%B%x01' | awk 'BEGIN{RS="\x01"} tolower($0) ~ /co-authored-by: claude/ {n++}'`. This differs from the scouting lead (1,685, about 24%). The lead's method is unknown; mine counts commits, not trailer lines.
  - 72 of the latest 100 commits carry such a trailer. 89 of the latest 100 carry any co-author or "Generated with" trailer.
  - Authors since the 2026-05-22 rebrand (4,061 commits): Tom Boucher (trek-e) 2,929, sim 233, github-actions 123, 0xdhx 100.
- Adopters checked in depth: 10, all with blobless clones and `git log` only. They are McFredward/TableTop-Beamer, amikos-tech/chroma-go, SebastienMelki/sebuf, musicislife08/TelegramGroupsAdmin, berntpopp/gene-curator, trek-e/Stash2Plex (a repository of gsd-core's main maintainer), DataZooDE/polars-statistics, admica/FileScopeMCP, kevinb361/netbox-automation and matteobruni/typedoc-plugins. peterjpitcher/the-anchor-management-tools is covered by another reader and is not repeated here. Helper script: `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/gsd-adopter.sh`. It prints total commits, commits touching `.planning`, the first and last touch, the commits in that window, the commits after the last touch, and monthly counts.
- Code-search queries are listed under Adoption.
- Issues read. Sampling: the 25 most-commented issues in each repository (search API `sort=comments`), plus keyword searches sorted by comments: "STATE.md stale", "out of sync", "tokens", "token overhead", "too many files", "bloat", "overhead", "drift", "abandon" and "context window". Bodies read in full:
  - https://github.com/open-gsd/gsd-core/issues/2562
  - https://github.com/open-gsd/gsd-core/issues/4629
  - https://github.com/open-gsd/gsd-core/issues/4649
  - https://github.com/open-gsd/gsd-core/issues/5080
  - https://github.com/gsd-build/get-shit-done/issues/1104
  - https://github.com/gsd-build/get-shit-done/issues/754
  - https://github.com/gsd-build/get-shit-done/issues/120
  - https://github.com/gsd-build/get-shit-done/issues/243
  - https://github.com/gsd-build/get-shit-done/issues/147
  - https://github.com/gsd-build/get-shit-done/issues/316
  - https://github.com/gsd-build/get-shit-done/issues/1888

  Other issues are cited by title only.

## What it prescribes

**Loop.** "Discuss → (UI design) → Plan → Execute → Verify → Ship" for every phase (docs/explanation/the-phase-loop.md@15007d14e).
- A **milestone** is "a version cycle — a meaningful, releasable increment". A **phase** is "one unit of work within a milestone".
- Each step runs as "fresh-context subagents" (researcher, planner, plan-checker, executor, verifier), driven by a "thin orchestrator" (docs/explanation/context-engineering.md@15007d14e).
- Small work bypasses the loop through `/gsd-quick` and `/gsd-fast` ("if the task could be fully specified in a single, short prompt … skip the phase loop", same file, Trade-offs).

**Artefacts.** docs/reference/planning-artifacts.md@15007d14e lines 9-73 gives the full tree.
- Root files:
  - `PROJECT.md`: identity, "Core Value", Validated/Active/Out-of-Scope requirements, and a Key Decisions table whose Outcome column takes the values "✓ Good / ⚠️ Revisit / — Pending" (gsd-core/templates/project.md@15007d14e).
  - `REQUIREMENTS.md`: IDs such as `AUTH-01` with checkboxes, v1 and v2 lists, Out of Scope, and a **Traceability** table "Requirement | Phase | Status". Status takes the values Pending, In Progress, Complete or Blocked, and the table ends with "Unmapped: [Z] ⚠️" (gsd-core/templates/requirements.md@15007d14e).
  - `ROADMAP.md`: "The single source of truth for what the project is building and in what order" (planning-artifacts.md l.93).
  - `STATE.md`: "Living position tracker … Read at the start of every workflow run. Updated after every significant action" (l.109). It has YAML frontmatter (`status`, `progress.{total,completed}_{phases,plans}`, `percent`, `state_head`, `next_action`) and a body with Current Position, Decisions, Pending Todos, Blockers, Deferred Items and Session Continuity (gsd-core/templates/state.md@15007d14e). The target is "under 100 lines"; `/gsd-health` warns (`W031`) at three times that (docs/reference/state-md.md@15007d14e l.14).
  - `config.json`, and optionally MILESTONES.md, BACKLOG.md, LEARNINGS.md, DECISIONS-INDEX.md, METHODOLOGY.md, `codebase/` maps (each stamped with `last_mapped_commit`), `research/`, `quick/`, `todos/{pending,completed}`, `seeds/`, `threads/`, `debug/` (with `knowledge-base.md`), `spikes/`, `sketches/` and `HANDOFF*.json`.
- Per phase, under `.planning/phases/NN-slug/`:
  - `NN-CONTEXT.md` holds locked decisions numbered `D-NN`, and a `<deferred>` section.
  - Also DISCUSSION-LOG, RESEARCH, VALIDATION and PATTERNS.
  - `NN-PP-PLAN.md` carries frontmatter `wave`, `depends`, `files`, `requirements` and `must_haves`, and XML tasks with `<verify>` and `<acceptance_criteria>`.
  - `NN-PP-SUMMARY.md` is the execution record. It can record `actuals` (tokens/tasks/commits) used to calibrate estimates.
  - `NN-VERIFICATION.md` has `status: passed | gaps_found | human_needed` and checks must-have truths, artefacts and key links "against the actual codebase".
  - Also UAT.md, UI-SPEC.md and `.continue-here.md`.

**Who writes what.**
- Agents and `gsd-tools` write almost everything. The human answers questions in Discuss and in UAT.
- "Executor agents update ROADMAP.md and REQUIREMENTS.md after each plan completes" (legacy release 1.20.4, docs/RELEASE-NOTES-LEGACY.md@15007d14e).
- Plan and summary counts on disk drive the STATE progress fields (state-md.md l.66-70).
- Every step commits its artefacts (git commits like "docs(05-01): complete … plan"), unless `commit_docs: false`. That "uncommitted planning mode" was added 2026-01-19 (`1f18ec890`) and is documented in docs/how-to/keep-planning-docs-private.md@15007d14e.

**Gates.**
- The plan-checker has numbered dimensions (requirement coverage, context compliance, Nyquist validation and others).
- **Decision coverage gates**: the planning gate blocks when a `D-NN` decision is not cited in some plan; the verify-time check only warns (docs/explanation/decision-coverage-gates.md@15007d14e).
- `/gsd-audit-milestone` "MUST cross-reference three independent sources for each requirement": the REQUIREMENTS traceability table, the VERIFICATION tables and the SUMMARY `requirements-completed` field (gsd-core/workflows/audit-milestone.md@15007d14e l.115-135).
- A post-execute **codebase drift gate** compares new structure against `codebase/STRUCTURE.md` (docs/explanation/codebase-drift-gate-design.md@15007d14e).
- Verification goes **stale** through a `covered_digest`: a phase verified as passed but whose covered files were later edited reads "EXECUTED, never COMPLETE" (.out-of-scope/stale-verification-completion-split.md@15007d14e, citing ADR-5057).

**Deferral tools.** Backlog items numbered `999.x`, seeds with trigger conditions that resurface at `/gsd-new-milestone` and are closed with `outcome_kind` promoted/built/dropped, threads, and todos (docs/how-to/park-an-idea-for-later.md@15007d14e).

**Size of the method itself at HEAD.** Measured with `find … -name '*.md'`:
- agents: 65 files, 23,495 lines
- workflows: 189 files, 47,709 lines
- references: 121 files, 15,435 lines
- templates: 39 files
- commands: 73 files
- skills: 73 files
- docs: 762 files
- 149 workflow, agent and command files embed the same one-line, roughly 3 KB shell resolver for `gsd-tools` (`grep -rl '_GSD_SHIM_NAME="gsd-tools.cjs"'`).
- `plan-phase.md` is 1,574 lines and `execute-phase.md` is 1,433 lines.

**The maintainers' own practice, which differs from what they prescribe.** gsd-core does not commit a `.planning/` directory. It was tracked only from 2026-01-08 to 2026-02-08 (`a52248cb0` "chore: remove project-specific planning files"); two CI commits on 2026-02-25/26 (`896499120`, `f9fc2a3f3`) deleted the last stray files. 73 commits touch `.planning` in all. `d0db04f32`, 2026-01-19, "chore: stop tracking .planning/ (already gitignored)". `.planning/` is in `.gitignore`@15007d14e l.37. The maintainers instead work through:
- GitHub issues ("approved-enhancement" before code, issue template text in https://github.com/open-gsd/gsd-core/issues/4649)
- about 115 ADRs in `docs/adr/`
- a 1,245-line, 640 KB root `CONTEXT.md` of "single-line predicate(s) (`CLASS.subkey=value`)" that "Agent briefs cite … verbatim" (CONTEXT.md@15007d14e l.1-7)
- 34 `.out-of-scope/*.md` won't-fix records
- `.changeset/`

## Problems it addresses

- **P1 (done versus remaining).** This is the core claim. STATE.md frontmatter `progress.*`, the ROADMAP checkboxes, the REQUIREMENTS traceability table, the PLAN-to-SUMMARY pairing, `/gsd-progress` and the statusline all serve it.
  - The method's own history shows the hand-written version of this view drifting. It answers by deriving status from files on disk: "Status is surfaced from a heuristic / hand-maintained prose that drifts from ground truth. The reliable signals are all on disk" (https://github.com/open-gsd/gsd-core/issues/2562, fixed in `137f3fbb9`, 2026-08-02). See also ADR-1817 under P8.
  - In adopters, the frontmatter is often self-contradictory (see Adoption).
  - Inferred: the derived counts (plans versus summaries) are trustworthy. The prose and the hand-ticked checkboxes are not.
- **P2 (fixes that come back).** VERIFICATION.md with goal-backward "truths", fix plans through `--gaps`, the debug knowledge base, verification that goes stale through `covered_digest`, and gap-closure phases.
  - It does not prevent repeat fixes. TableTop-Beamer accumulated 194 `HF` (hotfix) plan files and 526 commit subjects carrying HF tags.
- **P3 (deferred items).**
  - v2 requirements and Out of Scope lists.
  - CONTEXT `<deferred>`.
  - STATE "Deferred Items" table.
  - Backlog `999.x`, seeds with explicit close outcomes, todos.
  - Its first feature after release (1.0.2, `2e1b0b8d7`, 2025-12-15) was an "issue triage system to prevent deferred issue pile-up". It was removed as "ISSUES.md system replaced by phase-scoped UAT issues and TODOs" in 1.4.24 (2026-01-14, marked breaking).
  - In adopters, deferred phases sit unchecked in ROADMAP.md after use stops (sebuf Phases 8-11, chroma-go 27-30).
- **P4 (instructions grow).** The method fights its own prompt growth:
  - 1.3.11: "70% context reduction for plan-phase workflow"
  - 1.12.0: "Thin orchestrator pattern … reducing command file size ~75%"
  - 1.15.0: "~5,000–10,000 tokens per execution" saved
  - 1.41.0: "namespace meta-skills … cut cold-start system-prompt token overhead from ~2,150 to ~120"
  - a `--minimal` install
  - ADR-1610: per-file byte baselines with hard caps (XL 96 KiB, default 40 KiB)
  - `.compact.md` agent variants

  Yet its prompt corpus grew about 16-fold in a year (see Costs). Adopter-side growth: the STATE.md template is meant to stay "under 100 lines", but TableTop-Beamer's reached 1,769 lines.
- **P5 (which layer).** `codebase/` maps (ARCHITECTURE, STRUCTURE, CONCERNS), PATTERNS.md, an "Architectural Responsibility Map" in RESEARCH.md (planning-artifacts.md l.186), and the integration-checker in the milestone audit. Evidence of effect: none found.
- **P6 (decisions persist).**
  - PROJECT.md Key Decisions with outcome marks.
  - CONTEXT.md locked `D-NN` decisions, enforced by the decision coverage gate.
  - STATE "Decisions" digest.
  - DECISIONS-INDEX.md.
  - Adopters do log decisions: chroma-go STATE has "[Phase 25]: Kept ReadLimitedBody …". TableTop-Beamer's "Decision Log" uses "… ist bindend" ("is binding") lines.
  - Supersession is weak. TableTop's log appends "Klarstellung"/"field-invalidated" lines rather than editing the earlier decision, and its decision log alone runs from line 46 to line 780 of STATE.md.
  - The maintainers' own answer to reopened proposals is `.out-of-scope/` records.
- **P7 (intent).** PROJECT.md "Core Value" and "What This Is" ("Update whenever reality drifts from this description"), REQUIREMENTS with IDs, ROADMAP success criteria, verification against truths, and milestone audits. See the hypothesis section.
- **P8 (docs drift from code).** These are the method's own recurring bug classes:
  - ADR-1817: "the body can diverge from ground truth indefinitely while `gsd-tools state sync` reports `synced: true`" (docs/adr/1817-state-md-rebuild-derivability-contract.md@15007d14e l.23).
  - Epic https://github.com/open-gsd/gsd-core/issues/4629: "Nine open `confirmed-bug` issues are the same defect wearing nine faces: **a state verb writes something other than what it meant to write, and reports success anyway.**"
  - https://github.com/gsd-build/get-shit-done/issues/1104: STATE body prose "not updated during phase transitions".
  - https://github.com/gsd-build/get-shit-done/issues/754: "Milestone reported as complete but still phases to go".
  - Code-map drift has a gate (`last_mapped_commit` stamp). Plan-versus-code drift has VERIFICATION.
- **P9 (sizing and handing out work).** Phase-scope guidance: "When in doubt, split" (the-phase-loop.md). Plans in dependency "waves" with non-overlapping files. Estimates with `actuals` calibration. Workstreams, workspaces and HANDOFF claim files per session and role (ADR-4962).
  - User complaint, https://github.com/gsd-build/get-shit-done/issues/120: "I had one bug fix generate a swarm of over 100 agents".
- **P10 (trust versus review).** The plan-checker, verifier, decision gates, `human_needed` routing, `⚠️ PRESENT_BEHAVIOR_UNVERIFIED` for runtime-behaviour truths without tests (planning-artifacts.md l.239), and UAT.
  - Original stance, initial README at `1fe3fa427`: "put it in YOLO mode, and go to the beach … I trust the workflow". YOLO was the "recommended default in new-project" from 1.4.14.
- **P11 (overwhelm over months).** STATE.md as "the spine", `/gsd-progress`, `/gsd-resume-work`, milestone archiving to `milestones/vX-*` and MILESTONES.md.
  - Adopter evidence: most adopters stop the phase loop within a day to about four and a half months (see Adoption).
- **P12 (document sprawl).** The method is itself a sprawl generator: about 15 file kinds per phase plus root files. TableTop-Beamer has 1,185 files under `.planning` at HEAD. The method's mitigations are archiving phases into `milestones/` and deleting REQUIREMENTS.md at milestone close (FileScopeMCP `878aefa` "chore: remove REQUIREMENTS.md for v1.7 milestone close").
- **Other: context rot (the stated core problem).** Quote from README.md@15007d14e l.24 under Notable excerpts. This is an orchestration claim, not a project-management one.

## How it changed over time

Dates are from docs/RELEASE-NOTES-LEGACY.md@15007d14e (legacy versions 1.0.0 to 1.42.x under `get-shit-done-cc`), CHANGELOG.md@15007d14e (gsd-core 1.0 to 1.24) and the git log. Some legacy table rows carry the year "2025" for January 2026 releases, a typo in the source.

- 2025-12-14, `1fe3fa427`: initial commit. It has 50 files and 11,469 lines: 14 commands, templates for project, roadmap, state, context, summary and issues, and the workflows. README: "I'm a solo developer. I don't write code — Claude Code does."
- 2025-12-15, 1.0.2, `2e1b0b8d7`: `/gsd:consider-issues`, the issue triage system "to prevent deferred issue pile-up".
- 2025-12-17, 1.3.0: `/gsd:map-codebase` for brownfield projects.
- 2025-12-27, 1.3.9: "Evolutionary PROJECT.md system with incremental updates."
- 2025-12-29, 1.3.11: "70% context reduction" (the first prompt-diet).
- 2026-01-05, 1.3.18 and 1.3.20: YAML frontmatter dependency graph; "per-task atomic commits for better AI observability".
- 2026-01-12 to 13, 1.4.x: parallel waves, `/gsd:debug`, YOLO as default (1.4.14). 1.4.17 redesigned verify-work "as conversational UAT".
- 2026-01-14, 1.4.24: **removed** the ISSUES.md system (breaking). 1.5.2 added REQ-ID-to-phase traceability. 1.5.7 to 1.5.9 added the executor and verifier subagents and the milestone audit.
- 2026-01-16 to 17, 1.5.28 and 1.6.0: consolidation. `/gsd:execute-plan`, `/gsd:discuss-milestone`, `/gsd:create-roadmap`, `/gsd:define-requirements` and `/gsd:research-project` were removed (breaking).
- 2026-01-19, 1.7.0: **Quick Mode** "for small ad-hoc tasks without optional agents". The same day, 1.8.0 added "Uncommitted planning mode" (`1f18ec890`), and the maintainers stopped tracking their own `.planning/` (`d0db04f32`).
- 2026-01-21, 1.9.2: "**Removed:** Codebase Intelligence System … SQLite graph database, sql.js (21 MB)" (called "overengineered" in the index). **Reversed** 2026-04-05 in 1.33.0: "Queryable codebase intelligence system — persistent `.planning/intel/` store".
- 2026-02-07 to 08, 1.12 to 1.17: "Thin orchestrator pattern" and `gsd-tools.cjs` "replacing manual AI orchestration". Prose instructions moved into deterministic code.
- 2026-02-15 to 17, 1.20.x: `/gsd:health --repair`; executors update ROADMAP and REQUIREMENTS after each plan (1.20.4); `requirements mark-complete`.
- 2026-03-18, 1.26.0: verification debt tracking, `/gsd:ship`, `/gsd:next`, HANDOFF.json, "PROJECT.md drift corrected".
- 2026-03-26, 1.30.0: headless TypeScript SDK. Later **retired** ("The SDK milestone surface … retired with the SDK package per ADR-0174", CONTEXT.md@15007d14e).
- 2026-05-07, 1.41.0: namespace meta-skills (cold-start tokens about 2,150 → about 120) and `--minimal` install.
- 2026-05-22, `dff176bfd`, "chore: rebrand to GSD-redux/get-shit-done-redux". Commit message: "Mirror of code, issues, and PRs from the upstream gsd-build/get-shit-done, which appears compromised or abandoned (maintainer unreachable since 2026-04-01; $GSD token linked to rug-pull)." This is an allegation in a commit message, not verified here. Then `334a64168` "rebrand packages to @opengsd scope" and `79002a00c` (2026-05-30) "rename npm package + bin to @opengsd/gsd-core". Versions restart at 1.0.0 (tag v1.0.0, 2026-05-22). The archived upstream README points to gsd-core.
- 2026-06 to 07 (gsd-core 1.4 to 1.7):
  - context-monitor hooks (1.4.0)
  - the Capability system, "five-step loop as core, features as plug-ins" (https://github.com/open-gsd/gsd-core/issues/857)
  - workflow and agent size-budget ratchets (ADR-1610, issue #1074 closed 2026-06-12)
  - STATE.md Transition Module (ADR-1769) and the rebuild/derivability contract (ADR-1817, 2026-06-29)
- 2026-08 to 12 (1.8 to 1.24, roughly weekly releases):
  - status derived from artefacts (`137f3fbb9`, #2562)
  - one owner per workflow verdict (ADR-5057), so stale verification no longer counts as complete
  - seed close outcomes (`7a28071e6`, 2026-11-25)
  - project-skills discovery scoped to relevant skills (`26429a68c`, after #4649)
  - autopause and handoff (ADR-7025)
  - Diátaxis documentation reorganisation (`6a18636a6`, 2026-11-28)
  - open epic: STATE writes "declare intent and are verified" (#4629, opened 2026-09-11)
- In parallel, GSD 2 (`.gsd/` with milestones, slices, tasks and DECISIONS.md) became open-gsd/gsd-pi. gsd-core ships `/gsd-import --from-gsd2`, which brings `.gsd/` projects **back** into `.planning/` (docs/how-to/migrate-from-gsd-2.md@15007d14e).

**Pattern.** Inferred from the timeline above. The maintainers keep converting prompt-level instructions into code (`gsd-tools`, typed seams, ADRs, tests), cutting prompt surface, and fixing "the status shown is wrong" bugs. Yet the documented artefact set keeps growing: legacy 1.0 had 4 root files, while planning-artifacts.md now lists more than 25 kinds.

## Adoption in real repositories

**Code-search counts.** GitHub code search API, run 2026-12-09. The numbers are file counts and estimates, not repository counts. Directories named `.planning/` with these file names are also produced by other spec kits and by hand, and many GSD users gitignore `.planning/`, as the method's own maintainers do since 2026-01-19, so the true number could be higher or lower. Raw outputs are in `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/search-out/`.

| Query | total_count | Note |
|---|---|---|
| `path:.planning filename:STATE.md` | 7,536 | matches the lead |
| `path:.planning filename:ROADMAP.md` | 14,544 | matches the lead; higher than STATE, probably because archive copies (`vX-ROADMAP.md`) and other tools match |
| `path:.planning filename:REQUIREMENTS.md` | 12,688 | |
| `path:.planning filename:PROJECT.md` | 5,968 | |
| `gsd_state_version` | 5,904 | the most GSD-specific marker, written by GSD's tooling; the first 100 hits came from 100 distinct repositories |
| `path:.planning filename:config.json model_profile` | 3,340 | |
| `path:.planning/phases filename:SUMMARY.md` | 111,360 | the first 100 hits came from only 4 repositories, so heavily skewed |
| `path:.gsd filename:STATE.md` | 376 | GSD 2 layout |

Inferred: several thousand repositories have committed GSD state files. This is consistent with tens of thousands of stars.

**Adopters checked.** Measured with the helper script. "Window" means commits overall between the first and last `.planning` touch.

| Repository | Size and age | Artefacts added | `.planning` commits | Last touch versus last commit | Still in use? | What the artefacts look like |
|---|---|---|---|---|---|---|
| McFredward/TableTop-Beamer (lead adopter) | 2,433 commits, 2026-03-23 to 2026-12-07; solo; 819 commits with Claude trailers | 2026-03-23 `b5b006d` | 1,144 of 2,259 in window | 2026-06-28 `3d6b1a0` "Removed temporary folder" versus 2026-12-07 `f8585f0`; 174 commits after, none touching `.planning` | **Dropped**, left in place: 1,185 files remain | See notes 1 |
| amikos-tech/chroma-go | 535 commits since 2023-08 | 2026-03-18 `1d3e4ff` "docs: map existing codebase" | 61 of 75 in window (squash merges carry `.planning` changes) | 2026-08-02 `5cdd8ea` versus 2026-10-28 `a6f9527`; 4 commits after (2 fixes, 2 dependency bumps) without `.planning` | **Lapsed** | See notes 2 |
| SebastienMelki/sebuf | 397 commits since 2025-08; 486 with Claude trailers | 2026-02-05 `a10179c` | 75 of 139 in window | 2026-04-16 `6ce1c0b` (committed 2026-04-21) versus 2026-08-06; 59 after | **Dropped**: roadmap abandoned, CLAUDE.md kept | See notes 3 |
| musicislife08/TelegramGroupsAdmin | 2,201 commits since 2025-10; 1,809 with Claude trailers | 2026-03-15 `39979a33` | 99, of which 97 in March 2026; 948 in window | Real GSD use ended 2026-03-19 (`72490e39` "archive v1.2 phase directories"); 2 incidental touches in September | **Replaced** | See notes 4 |
| berntpopp/gene-curator | 2,197 commits since 2023-12; 1,347 with Claude trailers | 2026-01-22 `28c9008e` | 61 in Jan and Feb 2026, then 50 in Oct 2026 | GSD STATE.md frozen 2026-02-28 | **Replaced inside the same directory** | See notes 5 |
| trek-e/Stash2Plex (gsd-core's main maintainer) | 614 commits since 2026-01-24 | 2026-01-24 `06531b7` "docs: initialize project" | 223 (181 in Feb 2026) | Phase work stopped 2026-03-04 (`c437c85`, `014e562`); `289aeef` (2026-03-13) "chore: migrate .planning to .gsd for GSD-2"; `.gsd` touched only twice (last 2026-03-16) | **Dropped by the method's own maintainer** | See notes 6 |
| DataZooDE/polars-statistics | 530 commits since 2025-12-09 | 2026-08-11 `196f179` | 240 of 409 in window | 2026-11-11 `cd1229b` = last commit overall | **Still in use** (3 months) | See notes 7 |
| admica/FileScopeMCP (300 stars) | 603 commits since 2025-03 | 2026-03-02 `eb50811` | 191 of 404 in window | 2026-04-24 `878aefa` versus 2026-05-10; 102 commits after | **Stopped at a clean milestone boundary** | See notes 8 |
| kevinb361/netbox-automation | 116 commits since 2026-01-15 | 2026-01-15 `417bfe1` | 47 | Phase work ended 2026-01-16; `.planning` untracked 2026-01-15/16 (`0505231`, `a41af52`); GSD intel index files under `.planning/intel/` added 2026-04-27 (`d9bc741`) and still refreshed at the last commit, 2026-11-29 (`6075657`) | **Taken private, then replaced** (except the intel index) | See notes 9 |
| matteobruni/typedoc-plugins | 283 commits since 2023-04 | 2026-03-03 `71626e0` | 5, all in one day | 22 commits after, all on 2026-03-04, the repository's last commit date | **Tried once** | Phase 1 has CONTEXT and PLAN but no SUMMARY. Never executed |

Notes:

1. **TableTop-Beamer.** The layout is customised: CURRENT_PHASE.md, PHASES.md, CRITICAL_KNOWN_BUGS.md, debug-legacy/ with 303 files, and German prose.
   - STATE.md grew 279 → 915 → 1,504 → 1,769 lines, or 235,756 bytes, from 2026-03-24 to 2026-06-06 (sampled with `git show <c>:.planning/STATE.md | wc -l`). That is 17 times the 100-line target.
   - Its frontmatter says `completed_plans: 182` against `total_plans: 94`, and `percent: 55` while `status: Release ready`.
   - Decision Log spans l.46-780. The body has more than 70 "Execution Results"/"Closure" sections.
   - ROADMAP ends with "Phase 59 … (PLANNING)" and Phase 58 "CLOSED PARTIAL".
   - 194 HF plan files; 526 commit subjects with HF tags; 13 reverts.
   - Commits after June have no phase prefixes and no Claude trailers.
2. **chroma-go.** Use moved from phases to `/gsd-quick` tasks driven by GitHub issues (`.planning/quick/260730-cjl-…`, `260731-tq1-verify-and-address-issue-499`).
   - ROADMAP Phases 29 and 30 are still `[ ]`, although work matching them landed through quick tasks (`58cd5f0` (#519) "normalize nil-handling across V2 SearchRequestOption helpers" = Phase 30's goal; `e87b0dc` and `da70881` reject nil rank operands, matching Phase 29).
   - REQUIREMENTS has RANK-01/02 and EFL-02/03 as "Pending" while ROADMAP shows Phases 21 and 24 as `[x]`.
   - STATE says "Phase: 30" next to "Current focus: Phase 26" and 100% with 7 of 11 phases done, and "Total execution time: 23 min".
3. **sebuf.** Phases 1-7 are done. ROADMAP Phases 8-11 (Swift, Kotlin, Python, Polish) are unchecked.
   - The Python client was built outside GSD (`6464a92`, 2026-05-19, `cmd/protoc-gen-py-client`). Swift and Kotlin were never built; TypeScript work replaced them.
   - CLAUDE.md (886 lines) continued to be updated to 2026-07-27 (`8af3791`).
   - STATE is frozen: "Phase 7 complete … Ready for Phase 8+".
4. **TelegramGroupsAdmin.** Three milestones shipped in 5 days (v1.0 "Dead Code Removal", v1.1 "Bug Fix Sweep", v1.2 "SaaS Hosting Readiness"), with a milestone audit file (`v1.2-MILESTONE-AUDIT.md`) and RETROSPECTIVE.md.
   - Replaced by Superpowers on 2026-03-21: `3389f325` "docs: add PgBouncer compatibility design spec" in `docs/superpowers/specs`. 164 commits touch `docs/superpowers` through 2026-10-02.
   - STATE contradicts itself: 4 of 4 phases complete, `percent: 0`, "Phase 9 … Ready to plan".
5. **gene-curator.** The October work used a homegrown "waves" orchestration in `.planning/waves/waveN/*-REPORT.md`, `.planning/orchestration/*.sh` and `rules.md`, from `22bd70d5` (2026-10-21). That month had 1,768 commits.
6. **Stash2Plex.** `.planning/debug/*.md` notes kept being written through May (`7ad362d`, `2de3609`). A root CONTEXT.md domain glossary was added 2026-05-06 (`382d58d`). 83 commits since 2026-03-20.
7. **polars-statistics.** STATE.md is coherent: v0.8.0, 9/9 phases, 44/44 plans, `state_head` stamp, 294 lines.
   - 235 milestone archive files.
   - GitHub issues go through `quick-batches` (`cd1229b`, "2 item(s) — GH #51, GH #52").
   - Uses a newer GSD Core (`state_head`, quick-batch).
8. **FileScopeMCP.** STATE.md is coherent at close (v1.7 shipped, 4/4, 8/8). REQUIREMENTS.md was deleted at close.
   - Later commits use the repository's own issue notes and baselines, with Claude Opus trailers, and no GSD.
9. **netbox-automation.** STATE.md was re-added 2026-07-16 by `670dc70` "chore(planning): migrate Saga spine" with `saga_state_version: 1.0`, a different tool's schema. It reports "dormant since 2026-01-16". GSD's intel index (`.planning/intel/*.json`, the layout of gsd-core's `gsd-intel-updater` agent) was bootstrapped 2026-04-27 (`d9bc741`) and is still updated in ordinary fix commits (`6075657`, 2026-11-29).

## What happens in use

- **Typical life is a day to about four and a half months, then stop.** 8 of the 10 adopters stopped GSD's phase work while the repository kept going (table above): typedoc after 1 day, netbox after 2, TelegramGroupsAdmin after 5, Stash2Plex after about 6 weeks, FileScopeMCP after about 8, sebuf after about 10, TableTop after about 3 months and chroma-go after about 4.5 (first to last phase-work touch). Six of them stopped touching `.planning` altogether; TelegramGroupsAdmin touched it twice more in September, and netbox still refreshes GSD's `.planning/intel/` index files (last 2026-11-29, `6075657`). gene-curator replaced GSD inside the same directory. Only polars-statistics is active at its last commit, and only after 3 months. In 6 cases the files stay in the tree unmaintained (TableTop, chroma-go, sebuf, TelegramGroupsAdmin, Stash2Plex, typedoc). One untracked them (netbox), and one deleted a file at milestone close (FileScopeMCP).
- **What survives longest.**
  - **Quick tasks** tied to GitHub issues (chroma-go through 2026-08, polars-statistics `quick-batches`).
  - **Debug notes** (Stash2Plex `.planning/debug/` written two months after phase work stopped).
  - **The `.planning/` directory as a home**, refilled with the user's own scheme (gene-curator waves; TableTop's CRITICAL_KNOWN_BUGS.md).
  - Inferred: the per-issue loop survives because it fits work driven by bug reports, which the milestone/phase roadmap does not.
- **What dies first.**
  - The ROADMAP's future phases, which stay unchecked (sebuf, chroma-go, TableTop).
  - The REQUIREMENTS traceability table, which goes out of sync with ROADMAP (chroma-go).
  - STATE.md prose and metrics: "Total execution time: 23 min" in chroma-go, and contradictory percentages in TelegramGroupsAdmin and TableTop.
  - The same failure is filed against the method itself in https://github.com/gsd-build/get-shit-done/issues/1104, https://github.com/gsd-build/get-shit-done/issues/754 and https://github.com/open-gsd/gsd-core/issues/2562.
- **What replaces it.**
  - Superpowers specs and plans (TelegramGroupsAdmin, the day after GSD's last milestone).
  - A large CLAUDE.md (sebuf).
  - A homegrown orchestration (gene-curator).
  - GSD 2, then plain PRs plus a domain-glossary CONTEXT.md (Stash2Plex).
  - Another tool's state file (netbox "Saga").
  - Nothing visible (TableTop after June: plain commits without trailers).
  - The method's maintainers themselves use issues, ADRs, a predicate-style CONTEXT.md and `.out-of-scope/` instead of `.planning/` (see What it prescribes).
- **Heavy use can produce volume, not clarity.** Inferred from TableTop-Beamer: one solo user, 1,144 planning commits in about 3 months, a 1,769-line STATE.md and 775 file paths under `.planning/phases` containing "PLAN" (`git ls-tree -r --name-only HEAD .planning/phases | grep -ci PLAN`). The artefacts recorded everything (hotfix waves, binding decisions), but nothing was condensed. The "under 100 lines" target and the W031 warning came too late or were never applied there.
- **Team use is unresolved.** A user asked whether to commit only `.planning/codebase` and gitignore the rest "specific to my current context/session" (https://github.com/gsd-build/get-shit-done/issues/243). The method answered with `commit_docs: false` and "keep planning docs private", which removes the shared view of status.

## Intent and status: the hypothesis

Does it write down high-level wishes or decisions and produce something that shows where the product stands against them? **Yes, more fully than most kits, at least on paper.**

- **Written intent:**
  - PROJECT.md "Core Value", "What This Is", Active/Validated/Out-of-Scope requirements and Key Decisions with Good/Revisit/Pending outcome marks.
  - REQUIREMENTS.md with stable IDs.
  - ROADMAP success criteria ("what must be TRUE").
  - CONTEXT.md `D-NN` decisions.
- **Investigation against the code:**
  - VERIFICATION.md lists each "truth" as VERIFIED, FAILED or PRESENT_BEHAVIOR_UNVERIFIED with file:line evidence. Example: chroma-go `.planning/milestones/v0.4.1-phases/04-provider-mapping-and-explicit-failures/04-VERIFICATION.md`@HEAD, a table "Truth | Status | Evidence" with entries such as "`IntentMapper` interface in `embedding.go:445`", score 6/6.
  - The milestone audit cross-references three sources per requirement.
  - The decision coverage gate checks that each `D-NN` is cited in a plan.
- **The checklist:** the REQUIREMENTS traceability table and ROADMAP checkboxes, plus STATE `progress`.

**How well it works in adopters.**
- The per-phase investigation (VERIFICATION) is the strongest artefact. It is written at the moment the work is done, against the code, with evidence.
- The **standing checklists rot** as soon as work stops going through the loop:
  - chroma-go: requirements Pending although their phases are checked; Phase 30 work merged but unchecked.
  - sebuf: Python client built but Phase 10 unchecked.
  - TableTop: progress counts impossible.
- Verification is a snapshot of one phase. Nothing re-checks old truths against later code, except the newer `covered_digest` staleness rule. None of the adopters studied used it visibly. Unknown: the polars-statistics version may support it.
- Inferred: the method supports the hypothesis's "investigate each wish against the product" step. It does not keep the resulting status board true over months unless every change goes through GSD. Its own maintainers reached the same conclusion: status must be **derived from artefacts on disk, not hand-maintained** (#2562; ADR-1817).

## Costs, limits, and where it does not apply

- **Files to keep up.** About 4-6 root files plus about 5-10 files per phase and per plan (TableTop: 1,185 files; sebuf: 103; chroma-go: 336; polars-statistics: 259, measured with `git ls-tree -r --name-only HEAD -- .planning | wc -l`). Agents write most of them, but a human who wants to know the state still has to read them.
- **Ceremony per change.** The method's own words: "The phase loop introduces real friction … For a small, well-understood change, that overhead is not justified" (context-engineering.md, Trade-offs). Quick and fast modes exist because of this (1.7.0). Users report about 4-fold token and time increases after updates (https://github.com/gsd-build/get-shit-done/issues/120) and slow runs (https://github.com/gsd-build/get-shit-done/issues/1888, https://github.com/gsd-build/get-shit-done/issues/2196 "gsd-autonomous complains of too many input tokens").
- **Context load.**
  - Workflows and agents are loaded verbatim per command. ADR-1610: "Unbounded growth is paid on every invocation".
  - The installed prompt corpus (`agents`, `commands`, `get-shit-done`/`gsd-core`, `skills` `.md`, summed from `git ls-tree -r -l` sizes at monthly first-parent commits) grew from 45 files / 319 KiB (2025-12-15) to 139 / 1,030 KiB (2026-03-15), 330 / 3,202 KiB (2026-06-15) and 564 / 5,122 KiB (2026-12-09).
  - Executor dispatch inlines about 115 KB of procedure files per dispatch (https://github.com/open-gsd/gsd-core/issues/5080, open).
  - Skill discovery read every SKILL.md on every spawn until #4649.
- **Drift risk.** State lives in prose, checkboxes and frontmatter written by agents. The method's issue tracker treats state-write correctness as an open epic (#4629, 18 comments, open at HEAD).
- **Lock-in and churn.**
  - Package renamed three times (`get-shit-done-cc` → `get-shit-done-redux` → `@opengsd/gsd-core`).
  - The home repository moved, with an alleged maintainer disappearance (`dff176bfd`).
  - A GSD 2 fork uses a different layout (`.gsd/`), and a migration path back exists.
  - Adopters on older versions carry stale schemas: netbox still says "Ready for /gsd:discuss-milestone", a command removed in 1.6.0.
- **Suits.** A solo developer who lets the agent write the code and wants a staged, verifiable roadmap toward a fixed, enumerable goal over weeks: initial build-out, a well-scoped milestone such as polars-statistics' "expose every capability", or FileScopeMCP's milestones. Initial README: "I'm a solo developer. I don't write code — Claude Code does."
- **Does not suit (adopter evidence):**
  - Long-running maintenance driven by bug reports (users fall back to quick tasks or leave).
  - Teams sharing a repository (#243; private-planning how-to).
  - Projects whose direction changes faster than the roadmap (sebuf).
  - Very high-throughput solo agent work, where STATE.md balloons (TableTop).
  - The method's own maintainers do not use it on the method's repository.

## Claims versus evidence

- Author says: "structured artifacts like `STATE.md` and `CONTEXT.md` survive session boundaries" (README.md@15007d14e l.91). **Partly backed.** The files persist, but their content goes stale. The method's tracker records repeated STATE drift (#1104, #754, #2562, ADR-1817, #4629). Adopter STATE files contradict themselves (chroma-go, TelegramGroupsAdmin, TableTop).
- Author says: STATE.md "is intentionally small (target: under 100 lines)" (state-md.md l.14). **Contradicted** in TableTop-Beamer (1,769 lines). Backed in FileScopeMCP and gene-curator (65 lines each); chroma-go has 103 and polars-statistics 294.
- Author says: ROADMAP.md is "The single source of truth for what the project is building" (planning-artifacts.md l.93). **Not backed** once work happens outside the loop (sebuf Python client; chroma-go Phases 29 and 30).
- Author says: the verify step "checks that what was built matches what was intended". **Backed per phase** where used (chroma-go VERIFICATION with file:line evidence). Long-term re-checking was not observed.
- Author says: "Claude Code is powerful. GSD Core makes it reliable" (README.md@15007d14e, last line). **Not testable** from repositories. The large share of HF hotfix waves in TableTop suggests the loop does not prevent regressions on its own (P2).
- Scouting lead: "1,685 co-authored-by: claude overall (about 24%)". **My measurement differs:** 3,125 of 7,000 commits (about 45%), counted per commit. The lead's 7,536 and 14,544 code-search counts and the 2,928 and 4,717 commit counts **match** my measurements. sebuf's last `.planning` touch is 2026-04-16 by author date and 2026-04-21 by committer date, which reconciles with the lead.

## Notable excerpts

- "I'm a solo developer. I don't write code — Claude Code does." (README.md@1fe3fa427)
- "Now I can say "go," put it in YOLO mode, and go to the beach. The system gives Claude everything it needs to do the work _and_ verify it. I trust the workflow." (README.md@1fe3fa427)
- "It solves context rot — the quality degradation that accumulates as an AI fills its context window — by running all heavy research, planning, and execution work in fresh-context subagents while keeping your main session lean." (README.md@15007d14e l.24)
- "`STATE.md` is the spine of this system. … Agents do not rely on memory; they rely on the file." (docs/explanation/context-engineering.md@15007d14e)
- "When in doubt, split. A smaller phase completes faster, verifies more confidently, and makes it easier to course-correct" (docs/explanation/the-phase-loop.md@15007d14e)
- "**Problem it solves:** Information is captured in summaries, issues, and decisions but not systematically consumed. Sessions start without context." (gsd-core/templates/state.md@15007d14e l.106)
- "the body can diverge from ground truth indefinitely while `gsd-tools state sync` reports `synced: true`." (docs/adr/1817-state-md-rebuild-derivability-contract.md@15007d14e l.23)
- "Status is surfaced from a heuristic / hand-maintained prose that drifts from ground truth. The reliable signals are all on disk" (https://github.com/open-gsd/gsd-core/issues/2562)
- "Nine open `confirmed-bug` issues are the same defect wearing nine faces: a state verb writes something other than what it meant to write, and reports success anyway." (https://github.com/open-gsd/gsd-core/issues/4629)
- "Unbounded growth is paid on every invocation across every session" (docs/adr/1610-workflow-agent-size-budget-ratchet.md@15007d14e l.35)
- "Always include reasoning (prevents re-adding later)" on Out of Scope (gsd-core/templates/project.md@15007d14e)
- "I had one bug fix generate a swarm of over 100 agents" (https://github.com/gsd-build/get-shit-done/issues/120)
- "chore: stop tracking .planning/ (already gitignored)" (gsd-core `d0db04f32`, 2026-01-19)
- "chore: migrate .planning to .gsd for GSD-2" (trek-e/Stash2Plex `289aeef`, 2026-03-13)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| STATE.md as a single position tracker read first and written after every action | P1, P11 | partly: kept current only while the loop runs; contradicts itself after (chroma-go, TelegramGroupsAdmin, TableTop); coherent in polars-statistics and FileScopeMCP | docs/reference/state-md.md@15007d14e |
| STATE progress derived from PLAN/SUMMARY counts on disk, not prose | P1, P8 | partly: the derived fields exist, but TableTop shows completed 182 of 94 | `137f3fbb9`; ADR-1817 |
| ROADMAP.md milestone/phase checklist with success criteria | P1, P7 | partly: future phases left unchecked when use stops (sebuf, chroma-go, TableTop) | docs/reference/planning-artifacts.md@15007d14e l.89-95 |
| REQUIREMENTS.md with IDs and a traceability table | P1, P7 | partly: drifts from ROADMAP (chroma-go) | gsd-core/templates/requirements.md@15007d14e |
| PROJECT.md Core Value plus Key Decisions with outcome marks | P6, P7 | partly: files exist in all full adopters; updates stop with use | gsd-core/templates/project.md@15007d14e |
| Discuss step producing CONTEXT.md with locked D-NN decisions and a decision coverage gate | P6, P7 | partly: CONTEXT files present while phases run; the gate was not observed | docs/explanation/decision-coverage-gates.md@15007d14e |
| Per-plan SUMMARY.md execution record | P1, P10 | yes, while phases run (TableTop: 182 paths containing "SUMMARY"; sebuf; chroma-go) | planning-artifacts.md l.216 |
| Goal-backward VERIFICATION.md with truths and evidence | P7, P10, P2 | yes, while phases run (chroma-go file:line evidence) | planning-artifacts.md l.235-241 |
| Milestone audit (three-source cross-reference) and archive to `milestones/` | P1, P11, P12 | partly (TelegramGroupsAdmin v1.2 audit; polars-statistics, FileScopeMCP archives) | gsd-core/workflows/audit-milestone.md@15007d14e |
| Quick and fast tasks outside the phase loop | P9 | yes: the part that lasts longest (chroma-go, polars-statistics quick-batches, sebuf) | legacy 1.7.0; docs/how-to/handle-quick-and-fast-tasks.md |
| Fresh-context subagents and a thin orchestrator | P4, P9, Other: context rot | unknown: not visible in repositories | docs/explanation/context-engineering.md@15007d14e |
| Wave-based parallel plans with non-overlapping files | P9 | unknown; TableTop uses "W" wave labels | the-phase-loop.md |
| Backlog 999.x, seeds with close outcomes, todos, deferred tables | P3 | no evidence of use in the adopters checked (not searched in every repository) | docs/how-to/park-an-idea-for-later.md@15007d14e |
| `/gsd-debug` sessions and a knowledge base | P2 | yes (Stash2Plex debug notes after phase work stopped; TableTop debug-legacy with 303 files) | planning-artifacts.md l.63-66 |
| Codebase maps with a drift gate (`last_mapped_commit`) | P5, P8 | partly: maps created at onboarding in every adopter (`docs: map existing codebase`); refresh not observed | docs/explanation/codebase-drift-gate-design.md@15007d14e |
| Pause/resume handoff files (`.continue-here.md`, HANDOFF.json) | P9, P11 | partly (Stash2Plex `.continue-here.md` left at HEAD) | planning-artifacts.md l.149-157 |
| Size budgets on the method's own prompts | P4 | not applicable to adopters; the method's own corpus still grew 16-fold | ADR-1610 |
| Uncommitted planning (`commit_docs: false`) | P12, team use | yes (netbox; the method's maintainers) | `1f18ec890`; keep-planning-docs-private.md |

## Open questions and thin evidence

- Only 10 adopters were checked in depth, chosen from the first page of code-search hits and the leads. That is not a random sample. Repositories that gitignore `.planning/` are invisible, so how many people use GSD privately and successfully is unknown.
- Why adopters stopped is not stated in any commit message. The reasons above (bug-driven work, team use, tool switching) are inferred from what followed.
- Whether newer GSD Core features (derived status, `covered_digest` staleness, seed outcomes, W031) reduce drift in practice: polars-statistics is the only adopter on a recent version, and it covers 3 months.
- TableTop-Beamer's activity from July to October is zero (a gap, not a switch). What it used from November onward is not visible.
- The rebrand commit's claims about the original maintainer and a token "rug-pull" are allegations in a commit message. They were not investigated.
- GSD 2 (gsd-pi, `.gsd/`) was read only through its README, the migration how-to and Stash2Plex's migration commit. It was not studied in depth.
- The code-search count for SUMMARY.md (111,360) is dominated by a few repositories and says little about adoption.
- Leads for a later stage:
  - Compare TelegramGroupsAdmin's Superpowers period with its GSD period (same author, same repository).
  - Read the gsd-core maintainers' predicate-style root CONTEXT.md and `.out-of-scope/` as a separate "how the method's authors actually manage a large model-built project" case.
  - Read polars-statistics for a longer-run check.
