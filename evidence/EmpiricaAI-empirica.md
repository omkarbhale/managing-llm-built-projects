# EmpiricaAI/empirica

A Python CLI, library and Claude Code plugin ("epistemic infrastructure for AI") that makes an agent declare what it knows before acting, gates edits behind a hook, stores findings, decisions, goals and dead ends across sessions, and grades its self-assessment against evidence; its owner builds it with itself.

## Studied

- URL: https://github.com/EmpiricaAI/empirica
- HEAD studied: `main` at `20a5d78d6` (2026-12-07, "chore: automated release 1.18.1"). `origin/develop` was 15 commits ahead (`675fe4d99`, 2026-12-09); not studied beyond noting it.
- Clone: full clone (repository size 192,897 KB by `gh-axi api repos/EmpiricaAI/empirica --jq .size`), at /tmp/claude-1000/s/562493055157/scratchpad/repos/EmpiricaAI-empirica.
- Date of study: 2026-12-09.
- Sources: git history (all 5,153 commits, by `git log`, `shortlog`, `-S`, `--numstat`, `--diff-filter`); files at HEAD and at earlier commits; GitHub issues (all 69 listed by `gh-axi issue list --state all`; #365 read in full with comments); pull requests (all 334 listed through the REST API with month and author; #352 and #401 read in full; titles of 200 read); labels (12, all GitHub defaults plus dependabot ones). `git ls-remote` of the GitHub remote shows no `refs/notes/*`.
- Large gap in what is visible: the project's own work tracker (Empirica goals, tasks, findings, decisions in `.empirica/sessions/sessions.db`) and its git-notes mirror are git-ignored (`.gitignore` lines 32-37, 56) and pushed only to a private Forgejo (CHANGELOG.md at `20a5d78d6` line 596: pushing notes to GitHub/GitLab/Bitbucket/Codeberg is refused). Specs, proposals, plans and AI-to-AI prompts are also git-ignored (`.gitignore` lines 63-74, 115-122). The public repository shows the management system's outputs (commit subjects citing goal ids, tests, ROADMAP.yaml, skills), not its contents.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Long-lived | First commit 2025-09-26 (`8df64e86a`, "Initial Release: Semantic Self-Aware Kit v1.0.0"); 3 commits before 2025-11; continuous from 2025-11 to 2026-12 (14 months, 160-665 commits each month); 242 CHANGELOG release entries, 258 tags | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `grep -c '^## \[' CHANGELOG.md`; `git tag \| wc -l` |
| Large | 5,153 commits; 2,111 tracked files; Python 463,059 lines (`empirica/` 259,289, `tests/` 194,409); Markdown 66,071 lines; CHANGELOG.md alone 12,056 lines / 893,751 bytes | `git rev-list --count HEAD`; `git ls-files -z -- '*.py' \| xargs -0 cat \| wc -l` |
| Mostly model-written | 3,923 of 5,153 commits (76%) carry a Claude `Co-Authored-By` or "Generated with" line; 89 of the latest 100 (the 11 others are release automation). Share by month: 14/189 (2025-11), 112/355 (2025-12), then 68%-94% every month from 2026-01. 1,879 commits also carry `Epistemic-AI:` trailers (1,900 trailer lines) written by a local hook. Nov-Dec 2025 commits without trailers are still agent work by their own text (handoff files addressed to Qwen, Minimax, Sonnet, Rovo Dev, e.g. `620edb2f2` 2025-12-05). CONTRIBUTING.md prescribes the trailer. | `git log --format=%B \| grep -iE '^co-authored-by:'`; per-commit loop over `git log --format=%H` |
| One person or tiny team | `.mailmap` maps "Empirica System", "Nubaeon" and other identities to one owner: 5,094 of 5,153 commits (98.9%). Next: "Test User" 16, kars85 14, pschwinger 12, dependabot 8. PRs: 275 of 334 by Nubaeon. | `git shortlog -sne HEAD`; `.mailmap`; PR list via REST |

Verdict: qualifies on all four criteria (large, about 14 months active, about 76% marked model-written and plausibly more, one owner with 98.9% of commits). Scout numbers verified: 5,153 commits, 76% marked, latest 100 all authored "Empirica System" with 89 trailers. The scout's "about 19 MB of code" was not reproduced as a figure; I measured lines instead.

## What the project is

- Purpose (README.md at `20a5d78d6`, lines 10-12): "Empirica tracks what AI knows, gates what it does, and compounds learning across session boundaries." An "epistemic transaction" is PREFLIGHT (declare 13 belief "vectors") → investigate (noetic) → CHECK (gate) → act (praxic) → POSTFLIGHT (re-declare, graded against tests, commits, artifact counts) (ARCHITECTURE.md lines 20-41).
- Enforcement lives in Claude Code hooks (`empirica/plugins/claude-code-integration/hooks/`): `sentinel-gate.py` (6,906 lines) classifies every tool call as read-only or mutating and blocks mutation before CHECK; `pre-compact`/`post-compact` persist state across compaction; `transaction-enforcer` caps turns per transaction (ARCHITECTURE.md lines 125-139).
- State: SQLite (`.empirica/sessions/sessions.db`, 83 tables), git notes (`refs/notes/empirica/*`), optional Qdrant vector search (ARCHITECTURE.md lines 77-118).
- Layout at HEAD: `empirica/core` (319 .py files), `empirica/cli` (159), `empirica/data` (47), `empirica/plugins` (27 skills, 4 agents, hooks, a 684-line system-prompt template), `tests/` (1,082 .py files, 11,194 `def test_` functions), `docs/` (144 files), `scripts/` (30, including the 3,244-line `release.py`), `contract/` and `conformance/` (REST contract with a sibling server "Cortex").
- An optional "mesh": several Claude "practices" (this repo, `empirica-cortex`, `empirica-outreach`, `mesh-support`, a workspace practice) exchange proposals through a mailbox with Accept/Decline (README lines 59, ARCHITECTURE.md lines 150-163). Commit bodies show the owner's rulings arriving through it, e.g. "David 2026-12-06 via mesh-support prop_6nfymewa" (in `git log --format=%B`).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions (repo) | `AGENTS.md` | Work tracking with Empirica goals/tasks; "Do not keep markdown TODOs" | 20 lines | `d668cd620` 2025-12-18 (63 lines, beads-first) | `5fd54dd3e` 2026-11-24 | agent, owner ruling | yes |
| Shipped system prompt (also what the owner's own sessions include via `~/.claude/CLAUDE.md`) | `empirica/plugins/claude-code-integration/templates/empirica-system-prompt-lean.md` | always-loaded rules: identity, vocabulary, vectors, transaction discipline, effort scaling, reporting, compaction | 684 lines / 7,302 words | `0d9501815` 2026-03-26 (152 lines) | `acceeed31` 2026-12-04 | agent | yes, 99 commits |
| Monolithic prompt (deleted) | `.../templates/CLAUDE.md` | full standalone prompt | 889 lines at deletion | ≤2026-02-11 | deleted `879958a56` 2026-06-20 | agent | no |
| Legacy per-model prompts (deleted) | `docs/human/developers/system-prompts/` (CLAUDE.md, CANONICAL_CORE.md, GEMINI.md, QWEN.md, ROVODEV.md, model_deltas/) | one canonical core + per-model deltas synced by a script | CLAUDE.md 641 lines at deletion | 2026-01-07 (`459f2a3af`) | deleted `cd7829302` 2026-05-10 | agent | no |
| Other-harness instructions | `.github/copilot-instructions.md` (540 lines), `.cursorrules` (191 lines) | Copilot/Cursor versions of the prompt | | 2025-11-15 / 2026-01-05 | 2026-06-20 / 2026-11-04 | agent | partly (copilot file last changed 2026-06-20) |
| Skills (27) | `empirica/plugins/claude-code-integration/skills/*/SKILL.md` | load-on-demand guidance; several are management tools (forecast, capability-review, pre-publish, eat-the-broccoli, epistemic-gardening, code-docs-align, agent-review, agent-pipeline, reporting-discipline, authoring-guidance, empirica-constitution index) | 40,312 words total | 2026-01 (5 skills) | 2026-12-07 | agent | yes |
| Graded forecast (roadmap) | `docs/ROADMAP.yaml` | predictions with confidence, evidence kind, falsifier, horizon, dated revisions; rendered into README "What's Coming" | 402 lines, 22 items (16 shipped, 2 dropped, 4 predicted) | `9b662c981` 2026-10-25 | 2026-12-06 | agent drafts, owner confirms | yes, 26 commits |
| Stale-doc registry | `docs/acknowledged-stale.json` + `tests/test_docs_temporal_drift.py` | docs untouched >180 days must be fresh, archived or acknowledged with a reason and a `review_by` date | 15 entries (8 verified_current, 7 pending_review) | `e7a563b41` 2026-09-06 | 2026-12-02 | agent | yes |
| Deprecation register | `empirica/config/deprecated_commands.yaml` + `tests/test_deprecated_commands.py` + `config/removed_names.yaml` | deferred removals with `since`/`remove_in`; test fails when a name outlives its release | 1 flag pending | `30b88bde7` 2026-11-20 | 2026-12-06 | agent, owner approves batches | yes |
| By-design audit verdicts | `.broccoli-accept` | findings judged intentional, each with "Reverse if ..." | 17 lines | `a46332b5d` 2026-07-28 | 4 commits | agent | yes |
| Principles with amendment log | `docs/architecture/SENTINEL_CONSTITUTION.md` | nine principles constraining the gate code; amendment table | 212 lines | `8534859b5` 2026-03-06 | 2026-11-16 | agent, "Ruled by David" | yes |
| Architecture map | `ARCHITECTURE.md` | one-page map, "Known tensions" | 211 lines | stub 2026-03-13; filled `6c4f3e137` 2026-08-02 | `cd116d71d` 2026-12-06 | agent | partly (see P8) |
| Contributor guide | `CONTRIBUTING.md` | branches, commit trailer, tests, release, dogfooding workflow | 190 lines | 2025 | rewritten `cd7829302` 2026-05-10 | agent | partly |
| Changelog | `CHANGELOG.md` | per-release notes; README "What's New" generated from its Highlights | 12,056 lines | 2025-12 | every release (696 commits) | agent + `release.py` | yes |
| Release script | `scripts/release.py` | version sweep, docs regeneration, roadmap validation (evidence-kind caps, no internal ids), build, publish | 3,244 lines | 2025-12 | 52 fix commits | agent | yes |
| Drift checks | `scripts/check_prompt_parser_drift.py` (CI), `scripts/doc_health_audit.py`, `scripts/generate_cli_docs.py`, `tests/test_union_of_stack_gate.py` | prompts/skills vs live CLI parser; obligations kept in always-loaded layer | 332 lines (drift script) | `5f494e82e` 2026-07-16; union gate `974a26fe3` 2026-08-04 | 2026-08-03 | agent | yes |
| CI | `.github/workflows/ci.yml`, `nightly.yml`, `release.yml`, `dependency-scan.yml` | ruff, format, pyright, prompt drift, pytest on 3.11/3.13; compliance report (informational); pip-audit (blocking); nightly integration + clean-env suite | 179 / 89 / 320 / 52 lines | | | agent | yes |
| Pre-push hook | `scripts/git-hooks/pre-push` | CI-parity ruff, pyright on changed files, full suite | 142 lines | | | agent | yes |
| Beads tracker | `.beads/issues.jsonl` (32 issues), `.beads/README.md` | bd issue tracker, optional | 32 lines | 2025-12-16 | issue data last `2c6e2ef00` 2026-08-01 | agent | effectively retired ("BEADS retired", `5fd54dd3e` 2026-11-24) |
| Project config | `.empirica-project/PROJECT_CONFIG.yaml`, `README.md` | turn limits read by hooks; the README lists which keys code reads | 20 / 50 lines | 2025 | 2026-12-03 | agent | yes |
| Cross-repo contract | `contract/routes.yaml` (502 lines), `conformance/` | REST contract derived from core's call sites; vendored server conformance suite | | `80d17e87d` 2026-11-10 | | agent | yes |
| GitHub issues | 69 issues, all closed | external bug reports (macOS, Windows, Postgres users) | | #2 2025-12 | #415 | humans + their agents | yes, all closed |
| Code owners | `.github/CODEOWNERS` | Chocolatey packaging and `.ps1` to kars85 | 3 lines | | | owner | yes |
| Not in public repo | `.empirica/` DB, git notes, `docs/specs/`, `docs/architecture/PROPOSAL_*.md`, `docs/superpowers/`, `docs/**/PROMPT_FOR_*.md`, `docs/**/*OVERNIGHT*PLAN*.md`, `.claude/`, `.empirica/ROADMAP.private.yaml` | the actual goal graph, design drafts, overnight build briefs, inter-agent prompts | | | | | unknown |

No issue templates, PR templates, labels beyond GitHub defaults, project boards, or review bots (CodeRabbit etc.) exist. Dependabot is the only bot.

## How work flows

- Sizing: the always-loaded prompt maps work size to ceremony: a one-line fix needs no transaction; "a contained change you are already grounded in" gets PREFLIGHT → act → POSTFLIGHT with no CHECK; multi-file work gets the full loop; "Spans 3+ files, 2+ goals, or several noetic→praxic cycles" loads `/epistemic-transaction` to plan it (`empirica-system-prompt-lean.md` at `20a5d78d6`, lines 468-484). AGENTS.md: "Decompose into tasks when the work starts, not after it is done. Commit after each completed task, and cite the commit as the task's evidence."
- Recording: goals and tasks live in the git-ignored SQLite store. Their only public trace is the goal id in commit subjects: 480 commit subjects cite `goal <8 hex>` (192 distinct ids), almost all from 2026-10 onward (15 in Oct, 356 in Nov, 104 in Dec) (`git log --format=%s | grep -E 'goal [0-9a-f]{8}'`).
- Owner's intent enters as dated quotes in commit bodies: 61 commits contain "David YYYY-MM-DD" (47 of them in Nov-Dec 2026), and 92 mention "approved by David" or "David's ruling/review" (`git log --format=%B | grep ...`). Example `70f533427` (2026-12-07): "David 2026-12-06: a prompt alone moved 0 of 17 search-tagged findings to cite a source ... Off by default ('some people may not want to force sources ...')".
- Branches and merges: CONTRIBUTING.md says `main` takes PRs and `develop` takes direct maintainer commits. In practice PRs were used for the owner's own work only in June-July 2026 (94 and 180 PRs created, 90 and 173 of them by Nubaeon; 7 in Aug, 5 by Nubaeon; 1 in Sep and 1 in Dec, neither by Nubaeon; from the REST list); before and after, agents commit directly to `develop`, sometimes from isolated worktrees (`a16685682` 2026-12-06 "Merge branch 'worktree-agent-a8ae70e38c4102242' into develop"). Owner PRs in the listed 200 have review "none"; external PRs (#410, #411) show "required".
- Review: not by humans per PR but by agent sweeps before each release. `/pre-publish` prescribes scope → deterministic gates → "One read-only reviewer per area, in parallel" → "Trace every finding yourself ... Keep three numbers and report them: candidates, confirmed, fixed" → time the hook hot path → re-run on the exact commit → cut only "on the owner's explicit word" (`skills/pre-publish/SKILL.md` lines 13-38, 58). The history shows it: commits whose message mentions a sweep, a second/third pass or a final look rose from 13 (2026-03) to 93 (2026-10) and 122 (2026-11); e.g. `6bbcd1ae8` "1.18.1 sweep fixes", `8307de2c0` "1.18.1 second-pass fixes", `c047e606d` "(1.18.1 final look)", all 2026-12-07.
- Release cadence: 242 releases from v1.0.0 (2025-12-18) to v1.18.1 (2026-12-07), often several a day (1.17.21, 1.17.22, 1.17.23 and 1.18.0 on 2026-12-03 to 2026-12-06).

### Unit of work 1: retiring unused commands (2026-11-20 to 2026-12-06)

1. Intent: "David 2026-11-20: a skill to refresh people and the AI on Empirica's workflows, commands and skills, and to decide what to make more prominent, encode in the instructions, or retire. One skill, three modes (his ruling)" (`8a37b44bc`, goal cfc94d52).
2. Measurement: `efficiency-report` added as a usage census (`694de1b37`); `/capability-review` skill added the same day, with "No hand-written inventory: every list comes from a live source".
3. Proposal and approval: "First /capability-review assess, approved by David 2026-11-20. From the 30-day census (312 sessions on this machine) and reading each command's references: the 28 aliases nobody used ... Each prints a notice from 1.17.14 and goes in 1.17.15; the gate test fails if one outlives that" (`3cf0639f7`). Rescheduled to 1.18.0 the same day (`5664c587b`, goal fbffee1c).
4. Deferred item made enforceable: `deprecated_commands.yaml` with `remove_in`; `tests/test_deprecated_commands.py` "fails while a name outlives its removal release" (file header, lines 1-14).
5. Forecast: ROADMAP item `deprecated-surface-removed` predicted 37 names gone in 1.18.0 with confidence 0.9, evidence "measured", and a falsifier (`docs/ROADMAP.yaml` lines 343-352).
6. Execution: `77b26dcbb` (remove 33 commands and aliases and 4 flags), `1e4dc05d6`, `f5afd8d04`, `8412e9229` "drop every reference to the names removed in 1.18.0, and guard them", all goal 17a05c2f, merged from a worktree agent branch (`a16685682`).
7. Review: `e5909e496` "1.18.0 sweep fixes", `628a00126` "second-pass fixes", `5d99b7e54` "(1.18.0 final review)".
8. Follow-up: `99696824f` "docs(roadmap): deprecated-surface-removed graded shipped in 1.18.0 (all 37 names refuse with a hint)"; upgrade guide `docs/guides/UPGRADE_TO_1.18.md`; `removed_names.yaml` "so they stay gone".

### Unit of work 2: an external bug report (issue to PR)

https://github.com/EmpiricaAI/empirica/issues/365 (macOS hang in `status` and `postflight-submit`, filed by an outside user with a full diagnosis) → PR https://github.com/EmpiricaAI/empirica/pull/375 "fix(cockpit): bound psutil process-table walks" merged 2026-07-21 → owner's closing comment on the issue explains root cause and the 3-second bounded walk. No review recorded on the PR. External issues are the only use of GitHub issues; all 69 are closed.

## Findings by problem

### P1 Cannot tell what is done

- What they do: (a) goals and tasks with evidence strings (`goals-complete-task --evidence "<commit SHA, test result, path>"`, AGENTS.md); `goals-list --status drift` lists goals whose status text and completion flag disagree (`checkpoint_parsers.py` lines 2236-2239); (b) a live statusline in the terminal (` empirica │ CHECK 78% │ G3 U5 A2 F4/D1 │ ...`: open goals, unknowns, assumptions, findings logged; README line 49); (c) `project-bootstrap` at session start lists open goals, unknowns, assumptions, capped findings, with coverage counts (ROADMAP item `bootstrap-whole-picture`, reason text); (d) README "What's New" and "What's Coming" generated from CHANGELOG Highlights and ROADMAP.yaml at release (`release.py` lines 89-92); (e) replies to the human are "Done ... Next ... keyed to goals"; "A Next line that cannot cite a goal id means the work was never goaled: fix the goals, not the wording" (lean prompt lines 636-639).
- Evidence the problem existed: Dec 2025 had a hand-written `docs/FEATURE_STATUS.md` ("Completed Features (13) ... In-Progress Goals (9) ... Assigned to Rovo (5)") created `4ccd30829` 2025-12-31 and removed and git-ignored the next day as a "dev tracking file" (`778e24ba6` 2026-01-01). In Nov-Dec 2025 at least 26 files named *STATUS*, 16 *PROGRESS*, 112 *SUMMARY* and 180 *COMPLETE* were added (count of added .md basenames, Nov-Dec 2025).
- Doc honesty about "done": `docs/architecture/COMPLETION_TRACKING.md` says evidence "is a free string ... Nothing parses or verifies it", and that `empirica/core/completion/` has no production caller. Checked: only `tests/integration/test_goal_architecture_e2e.py` imports it (`git grep core.completion HEAD`).
- Cost: the status surface is in a private database; an outsider (and this study) can only see goal ids in commit subjects.
- Where it breaks: CI's compliance report is "informational; doesn't gate merge yet" (`ci.yml`), so "release-ready" is a local judgment.

### P2 A fix keeps coming back

- Visible in the repository: (1) The pre-compact hook's auto-commits. `778e24ba6` (2026-01-01) "Removed auto-commit from pre-compact.py (was polluting git history)"; at that commit the hook has no `git commit` call. `78ab44ea6` (2026-01-08) "Sync claude-code-integration plugin with installed version ... syncs the source with the evolved installed version" copied the stale installed hook back into the source, reintroducing the call (present at `78ab44ea6`, `5bca90f85`, `f7050a409`). 88 "[auto] Pre-compact snapshot" commits landed in January 2026 until `5458402b9` (2026-01-29) replaced the commit with a stash. A fix made in the source was undone from the deployed copy. (2) The shell classifier in `sentinel-gate.py`: 246 commits touch it, 162 of them `fix`; it is the file most touched by fix commits (165, `git log --grep='^fix' --name-only`). Repeated "bypass", "hole", "over-gated" fixes from 2026-03 to 2026-09 (`e9a14af27`, `1b482763b`, `9e1068d36`, `dc78040f3`, `92aeb0a0e`, `bff08502b`, `17fe85316`). (3) Formatting failures on push "recurred repeatedly (#204, #248, #342, 2026-07-17)" (`scripts/git-hooks/pre-push` header).
- What they do: turn a recurring class into a mechanical check. A differential fuzzer with bash as the oracle: "Every review pass of 1.17.5 found the same class of defect ... Example tests kept missing the next combination" (`tests/test_shell_classifier_fuzz.py` lines 1-4, added `e0549c066` 2026-11-17); `/pre-publish` notes its first wide run "found a hidden `git push` three review passes had missed". The pre-push hook replaces memory: "This hook runs the exact ruff gate locally so local == CI mechanically, instead of relying on memory". "Rules earned, each from an incident" in `/pre-publish` (lines 40-58). `.broccoli-accept` records why a flagged pattern is intentional with "Reverse if ..." so the same finding is not re-raised.
- Cost: release sweeps routinely need a second and third pass (`89e724856` "second-pass findings on the sweep fixes", `7808f5073` "third-pass findings", 2026-11-25); `/pre-publish`: "A second pass that is not clean means the first was wrong."

### P3 Deferred things vanish

- What they do: deferred items carry a date or release and a test fails when it passes: `deprecated_commands.yaml` (`remove_in`), `acknowledged-stale.json` (`review_by`; "the test fails when it passes"), ROADMAP items (`horizon`; "the docs step flags each one that has passed, and stops on one that was already past at the last release with no revision since", ROADMAP.yaml header lines 13-17); "an item is never deleted, only resolved". An `empirica note` scratchpad for "a doubt, a follow-up" is "triaged at POSTFLIGHT" (lean prompt line 634). `/pre-publish`: "Say plainly which confirmed ones are still open."
- Evidence it works: the 14 pending_review docs hit `review_by` 2026-12-01 and were decided the next day: "tests/test_docs_temporal_drift.py failed on the date. Each doc was read in full and checked against HEAD" (`fb790687e` 2026-12-02; 3 archived, others rewritten). ROADMAP `cockpit-rejoin` was moved seven times, each with a dated revision and a lowered confidence, then "Dropped at 1.17.11 ... as planned work rather than a forecast" (ROADMAP.yaml lines 109-150).
- Where it shows the problem: the early markdown follow-ups (e.g. `docs/DOCS_CLEANUP_TODO.md`, "Add documentation cleanup TODO for next session", `cad6b42e7` 2025-12-24, archived 2025-12-27; `_archive/ISSUES_found_2026-01-13.md`) were moved out rather than closed. Not verifiable whether their items reached the goal DB.

### P4 The instructions keep growing

- Visible: the "lean" prompt that replaced an 889-line monolith grew back past most of it: 161 lines / 831 words (2026-03-31) → 407 / 3,164 (2026-05-31) → 723 / 7,010 (2026-08-31) → 746 / 7,478 (2026-09-30) → 666 / 6,856 (2026-10-31) → 684 / 7,302 (2026-12-04) (`git show <rev-list -1 --before>:<file> | wc -lw`). 99 commits; growth comes in many small additions (largest: +47 `fbb182e66`, +44 `c0fcc071c`, +38 `8fc838f41`). Skills grew from 5 (4,604 words, 2026-01) to 27-28 (40,312 words, 2026-12). The monolithic `templates/CLAUDE.md` had grown 232 → 880 lines between 2026-02-11 and 2026-06-03 before deletion.
- What they do: (1) layering: thin `~/.claude/CLAUDE.md` that `@include`s the lean prompt plus per-org and per-practice includes; deep material in skills loaded "by the MOMENT you need it" (`empirica-constitution/SKILL.md`; deletion rationale in `879958a56`). (2) Measuring whether guidance is used: "The constitution was loaded 12 times against ~540 session starts, and most of its 3,300 words were already carried by the always-loaded prompt" → split into three trigger skills plus a 360-word index (`d70b392b6` 2026-10-23). "`/reporting-discipline` was loaded 3 times against about 4,970 POSTFLIGHTs because its trigger ... asks the model to catch a moment it cannot see from inside. Deliver such a trigger from a tool" (`authoring-guidance/SKILL.md`). (3) One home per idea: "the lean prompt drops 811 words, the constitution takes the unique 286" (`3cfee2ec2` 2026-10-22). (4) Whole-file rewrites instead of edits ("amendment 5"): `epistemic-transaction` skill "5790 -> 2206 words, every wire format intact", with 9 tests that parse the payload examples (`697fe40a3` 2026-08-04); `dispatch-agent` 1012 → 671 words (PR https://github.com/EmpiricaAI/empirica/pull/401). (5) A union-of-stack test so that trimming two files cannot remove an obligation from both: "two locally-correct trims can each defer to the other's file and empty the union" (`tests/test_union_of_stack_gate.py` lines 1-22). (6) Rules for where guidance goes: "anything re-typed twice belongs in a tool or a skill"; "Never instruct what the platform cannot do"; "Inventories live in live surfaces" (`authoring-guidance/SKILL.md`).
- Cost and limit: despite these, always-loaded text is 4.4x its first lean version and the skill corpus is about 5.5x the prompt. Inferred: measurement and splitting slow accretion but do not reverse it; the main shrink events are owner-triggered passes (Aug "Claude-5 pass", Oct "one home per idea").

### P5 Cannot tell which part a change belongs to

- What they do: ARCHITECTURE.md as "the map" across 46 topic docs ("each good on its subject and none of them a map"); a noetic/praxic boundary defined by effect not name ("`sed 's/x/y/'` ... flows free; `sed -i` edits files and gates"); "message-* carries words; mailbox * carries authority" (ARCHITECTURE.md lines 157-160). Cross-repository boundary as data: `contract/routes.yaml` built from "Core's call sites ... not cortex's responses" plus a vendored conformance suite (`contract/README.md`). `docs/architecture/MODULE_MANIFEST.md`: "Core owns this schema ... The only reference describing the mechanism lived in a peer repo, documented a key core rejects, and two practices followed it in good faith".
- Evidence of the problem: `/architecture-review` vs `/code-audit` vs `/eat-the-broccoli` are separated by "altitude" (architecture-review SKILL description). Goal verbs are defined in `checkpoint_parsers.py` (lines 2028-2362), not a goal module: Inferred, module names no longer match contents.

### P6 Decisions do not persist

- What they do: decisions are typed artifacts (`decision-log`, 514 decisions per ARCHITECTURE.md lines 85-94: Author says; the DB is not public). In the public repo: dated owner rulings quoted in commit bodies (61 commits); the constitution's amendment log with "Ruled by" (`SENTINEL_CONSTITUTION.md` lines 181-198); `.broccoli-accept` lines like "complexity:... The branching IS the specification ... Reverse if a sixth gate lands without a matching test"; `removed_names.yaml` "so they stay gone"; ROADMAP "a change to confidence, prediction, falsifier, horizon or evidence after a release needs a dated entry under `revisions`" enforced by `release.py` (`_ROADMAP_GUARDED`, line 96).
- Evidence the problem existed: Beads adoption was debated as issues in Dec 2025 ("Analyze current BEADS adoption: 5/104 goals linked (4.8%)", "What breaks if BEADS is default?", "Document final decision with epistemic transparency", `.beads/issues.jsonl` ids empirica-2ap, empirica-5am, empirica-s5s, all created and closed 2025-12-19 within 6 minutes); the retirement was only settled 2026-11-24 ("David's rulings: BEADS retired (AGENTS.md goals-first)", `5fd54dd3e`).

### P7 The product drifts from the intent

- What they do: principles written as a constitution that "constrain code, not vice versa" (SENTINEL_CONSTITUTION.md lines 200-203), and a claim-by-claim check of docs against code that also checks the constitution. Found: `f83597648` (2026-10-13) "records the wider Principle II contradiction (weights in the lean prompt since 2026-04-13, no logged amendment, three documents and two delivery channels)". Resolved by amending the principle, not the code, on 2026-11-16: "A principle that is broken every day teaches that the principles are optional" (lines 55-82; `3c1b3e472`).
- Visible: the principle "Measurement Opacity" was contradicted by the shipped prompt for six months before detection and seven before amendment.
- Also: `/capability-review` compares what is provided with what is used ("which commands are dead"); the owner's 2026-12-06 note that a prompt "moved 0 of 17 search-tagged findings to cite a source" led to a hard POSTFLIGHT hold (`70f533427`). Inferred: intent is checked by measuring behaviour (load counts, census, citation rates), not by a list of wishes.

### P8 Documents drift from the code

- What they do: CI fails when a prompt or skill names a CLI verb or flag the parser lacks (`check_prompt_parser_drift.py`, "the #348 failure mode (prune a verb, leave a dangling reference in a skill / system prompt)"; PR https://github.com/EmpiricaAI/empirica/pull/352); generated CLI reference (`CLI_COMMANDS_UNIFIED.md`, 5,778 lines, regenerated at release); the 180-day temporal drift test ("Conflating the two is how an unread document becomes an endorsed one", `acknowledged-stale.json` `_readme`); whole-file rewrites "read-then-WRITE"; `/code-docs-align` skill; `/pre-publish` "A claim about current code cites HEAD, not a report"; ARCHITECTURE.md "Numbers here are measured against this repo ... They will drift".
- Evidence of large drift fixed: `cd7829302` (2026-05-10) deleted `system-prompts/` docs that "claimed authoritative status while pointing at retired infrastructure" (CLAUDE.md "7 versions stale", CANONICAL_CORE.md "16 versions stale"); `5fd54dd3e` found "33 places where removed or deprecated things were still presented as current"; `fb790687e` archived docs where "every class's fields were wrong".
- Checked myself at `20a5d78d6`: (1) ARCHITECTURE.md tree table says `empirica/core/` 247 files, `tests/` 410 files "~5,600 tests", "~168k lines of Python". Those match the tree at `6c4f3e137` (2026-08-02: core 247, tests 410). At HEAD: core 319 .py, tests 1,082 .py with 11,194 test functions (a commit on 2026-11-24 reports "Full suite 15230 passed"), and 259,289 lines in `empirica/`. Five later edits to ARCHITECTURE.md updated the CLI count but not this table. (2) CONTRIBUTING.md says "12-check audit" and "Compliance must report all 12 checks passing"; `compliance_report_commands.py` defines 17 checks (lint ... governance_integrity); `/pre-publish` mentions "15 of 16". (3) README "230+ commands" and ARCHITECTURE "236 commands": consistent with an approximate parser grep (~234). (4) AGENTS.md verbs all exist in the parser. (5) COMPLETION_TRACKING.md's `goals-list --status` list omits `abandoned`, which the parser accepts (minor).
- Where the drift test is blind (Inferred): it reads `git log -1 --format=%ct` per file, and each release's version sweep edits `docs/README.md`, `EXTENDING_EMPIRICA.md`, `02_INSTALLATION.md` (`f25e86750`), so those files never age; and a file like ARCHITECTURE.md that is edited in one place counts as fresh in all of it.

### P9 Work is badly sized or handed out

- Early handoffs by markdown between models: `HANDOFF_TO_QWEN_TEST_UPDATES.md` (2025-12-05: "From: Claude Code (Code Lead) To: Qwen (Testing Specialist) ... Timeline: 10-12 days"), `HANDOFF_TO_SONNET_DOCS_UPDATE.md`, `MINIMAX_SESSION10_HANDOFF.md`; 61 *HANDOFF* .md files added Nov-Dec 2025, moved out to an `empirica-dev` repo (`bdf08158c` 2025-12-06, `6f6809fa2` 2025-12-10). Mean files changed per commit in 2025-12 was 130 (mass moves); from 2026-01 it stays at 3.9-7.5 (`git log --shortstat`).
- Now: effort table (above); subagents with "Delegate freely, verify always ... Trust its artifacts ..., never its verdict" and "A subagent's epistemic state does not persist into the practice" (lean prompt lines 487-497); worktree isolation for parallel agents (PR #401 text); `/agent-pipeline` tiers work by what can be mechanically checked: map (Sonnet) → tag with a test written first (Opus) → default-refute skeptic with a planted false control → act (Haiku, sandboxed clone, hidden test) → `agent-review`; measured on one run "about $90" for 11,053 lines, "10 of 45 diffs flagged by a reviewer although the tests passed" (`agent-pipeline/SKILL.md`). Cross-practice work goes through mailbox proposals gated by Accept/Decline.
- Where it breaks: the forecast's `steered` flag shows "16 shipped (0 of them not on the plan when predicted)" (README What's Coming), i.e. the forecast mostly restates planned work.

### P10 Cannot trust the output

- Gates: CI (ruff, format, pyright, prompt drift, pytest on two Pythons; pip-audit blocking; compliance informational); pre-push (ruff, pyright on changed files, full suite); nightly integration and clean-environment suites (run inside `release.py --prepare` after "The Nightly workflow was red every night for eight days ... while four releases' CI was green", `/pre-publish`); differential fuzzer; per-release read-only reviewer sweeps with candidates/confirmed/fixed counts; `/agent-review` (a fresh reviewer stamps a finished thread, anchors checked by a script). In the product: CHECK claims must carry grounding `read|ran|retrieved|assumed`, and "retrieved/assumed/unscoped-ran do not certify" (`d70b392b6`).
- The human: per-release go ("Do not publish on a go you inferred"), rulings on proposals and batches, "David's second pass" (PR #401). Humans do not review PR diffs (owner PRs show no reviews).
- A self-measurement that cannot be trusted, visible in history: 1,884 commits carry `Epistemic-*` trailers (1,900 `Epistemic-Model:` lines) from a local `prepare-commit-msg` hook (built `d31d69816` 2025-12-06, "Every commit now shows what the AI learned making it"). Every one says `Epistemic-Model: claude-haiku-4-5`, including 577 since 2026-10 co-authored by Claude Opus. Since 2026-10-01 (committer date), 908 commits carry only 14 distinct `Epistemic-Session` ids (up to 150 commits share one), so the "learning delta" is a session value repeated, not per commit. The hook is not tracked; the last tracked mention was removed 2026-03-28 (`d6e7202dd`). Inferred: an abandoned-in-repo practice still running on the owner's machine, producing plausible-looking but stale data; no doc mentions it.

### P11 Overwhelm over time

- What they do: externalise everything to a graph and resolve it ("A graph that only ever grows is an archive, not a model of what you believe now", lean prompt COMPACTION); `/epistemic-gardening` to retract and archive; compaction treated as routine; one statusline; replies limited to Done/Next/Waiting; "Anything waiting on the user is a predicted answer, not an open question" with the prediction marked Recommended (lean prompt lines 640-642); `/forecast` "routes human attention by impact and confidence" (README "Plans cannot be wrong" and "Humans in the loop at the wrong places", lines 27-28); `/capability-review` because the owner and the AI "lost track of what Empirica provides".
- Cost visible: 242 releases in a year; CHANGELOG 893 KB; ~12 commits per day in Nov 2026 (665); 1,128 commits from 2026-09-29 to 2026-12-07 carry one `Claude-Session` URL (Inferred: one long-running, repeatedly compacted session, or a fixed seat). CLI surface regrew: PR #348 (2026-07-16) "prune 28 dead/unwired/subsumed verbs (surface 210→182)", yet ARCHITECTURE.md now says 236 commands "after 1.18.0 removed 37 names" and "The CLI surface is too large ... The default answer to 'add a verb' is no".

### P12 Document sprawl

- Visible: 1,490 .md files added in 2025-12 and 662 in 2025-11 (including 600 under a vendored `node_modules` and 341 for a website), then 8-88 per month in 2026 (`git log --diff-filter=A -- '*.md'`). Cleanups: `9237fb424` (2025-11-20, 242 .md removed, "247MB"), `04f970a06` (2025-11-21, "Move to empirica-dev repo"), `cbb74662f` (2025-12-02, "Remove 36 non-production session work files from root"), `17912fd78` (2025-12-22, 612 .md, folders moved to separate repos), `c4da5324a` (2025-12-28, root plans and proposals deleted).
- What they do: an explicit policy, first in the system prompt (`983a2898a` 2025-12-21 "Default: NO auto-documentation (AI uses findings/git as memory) ... Only create docs when user explicitly asks"), restated because of "the recurring issue of AIs creating unsolicited documentation" (`c4da5324a`); AGENTS.md "Do not keep markdown TODOs or task lists"; the prompt's MEMORY LAYER OVERRIDE: "Do NOT write project/reference memories. A memory file cannot be retracted or resolved, so a stale one keeps coming back as current"; ephemeral docs git-ignored by pattern (`*_investigation_*.md`, `PROMPT_FOR_*.md`, `*OVERNIGHT*PLAN*.md`, `docs/specs/`); archive by moving out of the public tree. The doc tree is split `docs/human/` vs `docs/architecture/` ("For AI context loading", docs/README.md).
- Remaining: 144 files in `docs/`, 66k lines of Markdown, 46 architecture docs; ARCHITECTURE.md exists because none of them is a map.

### Other: deployed copy diverges from source

- The plugin is installed into `~/.claude`; the owner's sessions run the installed copy. `78ab44ea6` synced source from the installed copy (reintroducing a removed bug, P2). Later mitigations: `plugin-sync`, a `hook_vintage.py` version stamp swept at release (`f25e86750`), and "deploy-staleness" as a named pattern in `/eat-the-broccoli`. `.claude/` (plans, duplicate skills) was untracked on 2026-04-15 (`8e58fdfac`).

No evidence found for: none of P1-P12 lacked evidence.

## Intent and status: the hypothesis

Partly present, in three separate mechanisms, none of them a wishes-to-checklist table:

1. Principles checked against the product. `SENTINEL_CONSTITUTION.md` (since 2026-03-06) states nine principles and "These principles constrain code, not vice versa", with an amendment process and log. A docs-against-code check on 2026-10-13 found the prompt had contradicted Principle II since 2026-04-13; the owner amended the principle on 2026-11-16 with the reason recorded. It worked once, late (about six months), and only because a doc sweep happened to read it. No checklist lists principle by principle where the product fits.
2. Graded forecast as status. `docs/ROADMAP.yaml` (since 2026-10-25) writes directions as predictions with confidence capped by evidence kind (measured 0.95, reviewed 0.85, reported 0.70, inferred 0.60), a falsifier "checkable by someone outside the project", a horizon, and dated revisions; `release.py` refuses violations and renders open items into README "What's Coming" with a public hit record ("16 shipped ... 2 dropped, 0 retracted"). It shows where things stand for the 4 open directions, not for the whole product, and its own `steered` flag shows almost all items were already-planned goals.
3. Usage census against what is offered. `/capability-review` (2026-11-20) measures which commands and skills are used, proposes keep/promote/demote/retire, and the owner approves; approved retirements become a dated register enforced by tests. This is the closest to "investigate each wish for fit and turn it into a checklist", applied to the product's own surface rather than to the owner's wishes.

What came before: a hand-written `FEATURE_STATUS.md` table of 13 "COMPLETE" features and in-progress goals (2025-12-31), removed the next day. A per-person "workflow protocol" interview (`/ewm-interview` writes `workflow-protocol.yaml`) captures how a user wants to work, but no tracked instance for this repository exists.

## Instruction files in detail

| File | Lines over time | Notes |
|---|---|---|
| `CLAUDE.md` (root) | existed 2025-11-18 to 2025-11-29 (8 commits) | per-model system prompt; moved into docs |
| `GEMINI.md` (root) | 2025-11-18 to 2025-11-20 | same |
| `AGENTS.md` | 63 (2025-12-18, beads-first: "This project uses bd (beads) for ALL issue tracking") → 20 (2026-11-24, goals-first) | 4 commits |
| `.github/copilot-instructions.md` | 439 (2025-11-17) → 558 → 624 → 791 (2025-12-10) → 365 (2025-12-24) → 302 (2026-01) → 537 (2026-02-21) → 540 (2026-06-20) | 36 commits, mostly version bumps; unchanged since 2026-06 |
| `.cursorrules` | 191 | 2 commits (2026-01-05, 2026-11-04) |
| `docs/human/developers/system-prompts/CLAUDE.md` (+ CANONICAL_CORE.md, model_deltas/) | 212 (2026-01-07) → 430 → 351 → 485 → 273 → 459 → 630 (2026-02-20) → 641 (2026-05-05) → deleted 2026-05-10 | "CANONICAL_CORE+model_deltas+sync_system_prompts.py pipeline ... retired in 1.7" (`cd7829302`) |
| `.../templates/CLAUDE.md` (monolith) | 232 (2026-02-11) → 459 → 630 → 668 → 737 → 832 → 880 (2026-06-03) → deleted 2026-06-20 | "the 'apply parallel diff to keep both in sync' subtask was its standing tax" (`879958a56`) |
| `.../templates/empirica-system-prompt-lean.md` | 161 (2026-03) → 258 → 407 → 476 → 597 → 723 → 746 (2026-09) → 666 (2026-10) → 679 → 684 (2026-12) | 99 commits; Jinja conditionals (`{% if cortex %}`) remove mesh text for non-mesh installs |
| Skills | 5 / 4.6k words (2026-01) → 11 / 16.4k (2026-03) → 15 / 27.0k (2026-05) → 18 / 29.8k (2026-07) → 16 / 26.1k (2026-08) → 26 / 36.3k (2026-10) → 27 / 40.3k (2026-12) | largest: eat-the-broccoli 5,939 words (vendored from `EmpiricaAI/broccoli`), epistemic-transaction 2,648, code-audit 2,402, forecast 2,359 |
| Subagent definitions | `plugins/.../agents/{architecture,performance,security,ux}.md` | generated by `scripts/generate_agents.py` |

Structure of the lean prompt (headings at HEAD): IDENTITY, VOCABULARY, 13 EPISTEMIC VECTORS, THINKING PHASES, TRANSACTION DISCIPLINE, NOETIC FIREWALL, OPERATIONAL GOVERNANCE, WHEN TO LOAD SKILLS, CORE COMMANDS, EFFORT AND DELEGATION, PROACTIVE BEHAVIORS, MEMORY LAYER OVERRIDE, COLLABORATIVE MODE, REPORTING, COMPACTION. Layering: `~/.claude/CLAUDE.md` (user's own nuance) `@include`s the lean prompt plus org and practice includes (private; `check_prompt_parser_drift.py --include-private` scans `~/.claude/empirica-*.md`, "where the densest verb guidance lives (CI can't see them)"). The repository's own AGENTS.md is small because the real instructions for this repo's agents are the product prompt plus private includes. Moved out: per-model variants (deleted), constitution text (split to `/artifact-graph`, `/practice-model`, `/authoring-guidance`), worked examples (cut in rewrites), "protocol skills" moved out of the open plugin (PR https://github.com/EmpiricaAI/empirica/pull/407, "SER strip-phase").

## What the human reads and what is trusted

- Reads: replies in Done/Next/Waiting form keyed to goal ids; predicted-answer questions; the statusline; README What's New/What's Coming; proposals in the mailbox for Accept/Decline; release go/no-go. Owner rulings recorded in commits ("approved by David", "David's rulings").
- Trusts mechanically: tests (11k functions), CI, pre-push, fuzzer, drift checks, roadmap validation in `release.py`, deprecation and stale-doc deadlines.
- Trusts with verification: agent sweeps, where every finding is traced by the main agent, and subagent output ("Trust its artifacts ..., never its verdict").
- Does not read: PR diffs (no reviews on owner PRs), most of the 893 KB changelog (README shows Highlights only: "what is left out is counted and linked, never dropped silently", `release.py` lines 89-92).
- Author says (ARCHITECTURE.md line 195, "Calibration is only as honest as the reporting"): self-reported vectors are beliefs; evidence is observed. The repository backs the principle in code (CHECK grounding enums) but the commit-trailer vectors show self-measurement output that nobody appears to read.

## How practices changed over time

- 2025-09-26: initial commit of a predecessor ("Semantic Self-Aware Kit"); renamed to empirica 2025-11-14 (`c30e1c65d`).
- 2025-11: several models (Claude Code, Qwen, Minimax, Gemini, Copilot, Rovo Dev) coordinated through root-level HANDOFF/STATUS/PHASE markdown files; per-model system prompts at root (CLAUDE.md, GEMINI.md, 2025-11-18).
- 2025-11-20/21: first mass cleanups; dev docs moved to a separate `empirica-dev` repo.
- 2025-12-06: local commit hook adds `Epistemic-*` trailers.
- 2025-12-16 to 2025-12-31: Beads adopted (32 issues; AGENTS.md beads-first 2025-12-18); BEADS-as-default debated and not adopted.
- 2025-12-21/28: "NO auto-documentation" policy in all model prompts.
- 2025-12-22: non-product folders moved to other repos.
- 2025-12-31 / 2026-01-01: FEATURE_STATUS.md added and removed; pre-compact auto-commit removed, reintroduced 2026-01-08, removed again 2026-01-29.
- 2026-01-07: docs split into `human/` and AI-facing `architecture/`; CANONICAL_CORE + model_deltas prompt pipeline.
- 2026-02: monolithic CLAUDE.md template grows (232 → 630 lines in a month).
- 2026-03-06: Sentinel constitution. 2026-03-26: lean prompt "experimental"; 2026-03-28: sync script archived.
- 2026-04-15: `.claude/` untracked. 2026-04-30 / 2026-05-16: specs and proposals made local-only.
- 2026-05-10: legacy system-prompt docs deleted; CONTRIBUTING rewritten.
- 2026-06 to 2026-07: one PR per change for the owner's own work (~270 PRs), then dropped in August.
- 2026-06-20: monolith deleted; lean prompt the only source. 2026-06-26: eat-the-broccoli skill; 2026-07-28: `.broccoli-accept`.
- 2026-07-16: CLI pruned 210 → 182 verbs; prompt↔parser drift check in CI.
- 2026-08-02: ARCHITECTURE.md filled. 2026-08-03/04: "Claude-5 pass" whole-file rewrites under numbered audit amendments; union-of-stack gate.
- 2026-09-06: doc ageing requires a decision (temporal drift test).
- 2026-10-05/06: agent-review and agent-pipeline. 2026-10-22/23: "one home per idea"; constitution split by moment using load counts.
- 2026-10-25: graded forecast in ROADMAP.yaml; README What's New/Coming generated.
- 2026-10 onward: goal ids in commit subjects become routine.
- 2026-11-04: MCP server removed ("the CLI is the one integration surface"). 2026-11-16: constitution amended. 2026-11-17: differential fuzzer. 2026-11-20: capability review and deprecation register. 2026-11-24: Beads retired.
- 2026-12-06: 1.18.0, "A release that removes, and adds no behaviour".

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citations |
|---|---|---|---|---|---|
| Markdown handoff/status/plan files between models | 2025-11 | 2025-12 (moved out); later git-ignored by pattern | goal/task DB, git notes, mailbox proposals; local-only PROMPT_FOR files | "recurring issue of AIs creating unsolicited documentation ... maintenance burden and context pollution" | `c4da5324a`, `6f6809fa2`, `.gitignore` 69-74 |
| Per-model system prompts (CLAUDE/GEMINI/QWEN/ROVO/COPILOT) with CANONICAL_CORE + model_deltas + sync script | 2025-11 / 2026-01 | 2026-03 (retired in 1.7), docs deleted 2026-05-10 | single lean prompt + skills | docs "claimed authoritative status while pointing at retired infrastructure" | `cd7829302`, `b54907042` |
| Monolithic CLAUDE.md template | ≤2026-02-11 | 2026-06-20 | thin @include shell + lean prompt | duplicate copy, "apply parallel diff to keep both in sync" tax | `879958a56` |
| Beads (bd) as the tracker | 2025-12-16 | effectively 2026-01 (31 of 32 issues created in December 2025, one more on 2026-07-29); formally 2026-11-24 | Empirica goals | low uptake ("5/104 goals linked (4.8%)"); owner ruling "BEADS retired" | `.beads/issues.jsonl`, `5fd54dd3e` |
| Hand-written FEATURE_STATUS.md | 2025-12-31 | 2026-01-01 | DB, statusline, later ROADMAP.yaml | "dev tracking file", internal | `4ccd30829`, `778e24ba6` |
| Pre-compact auto-commit snapshots | ≤2025-12-30 | 2026-01-29 (after a failed removal) | git stash + git notes | "creating [auto] snapshot commits that diverge from remote" | `778e24ba6`, `78ab44ea6`, `5458402b9` |
| `.claude/` plans and skills tracked in repo | ≤2026-04 | 2026-04-15 | local only | "don't belong in the repo" | `8e58fdfac` |
| PR per change for owner's work | 2026-06 | 2026-08 | direct develop commits, worktree agent branches, pre-release sweeps | not stated; Inferred: no human reviewer, PRs added ceremony only | REST PR list by month |
| MCP server (79 tools) | 2025-10 | 2026-11-04 | CLI only | "a second surface to keep in step with every verb, in CI, nightly, release, docs and hook hints" | `6055a3030` |
| Constitution principle "Measurement Opacity" | 2026-03-06 | 2026-11-16 | "Observation Integrity" | contradicted by shipped prompt; "A principle that is broken every day teaches that the principles are optional" | SENTINEL_CONSTITUTION.md 55-82 |
| Commit trailers with per-commit learning deltas | 2025-12-06 | not dropped; docs removed by 2026-03-28, hook still runs | none | Inferred: forgotten local hook | `d31d69816`, trailer counts |

## Claims versus evidence

- Author says "Empirica is developed with Empirica" (`.empirica-project/README.md`, CONTRIBUTING.md). Backed indirectly: 480 commit subjects cite goal ids; skills used by the project are the product's; ROADMAP grading and deprecation flow run through product commands. Not verifiable directly: the DB and notes are private.
- Author says (ARCHITECTURE.md lines 85-94): "Currently in this repo: findings 4,287, goals 1,468, decisions 514 ...". Not verifiable from the public repository.
- Author says "Numbers here are measured against this repo". True on 2026-08-02; the tree table is stale at HEAD (core 247 vs 319 files; tests 410 vs 1,082; ~5,600 tests vs 11,194 functions / "15230 passed").
- CONTRIBUTING.md: "12-check audit"; code has 17 checks.
- CONTRIBUTING.md: `main` "Not allowed (PR + review)". Owner PRs carry no reviews; recent releases land on main via `release.py --prepare` merges.
- Load-count claims ("loaded 12 times against ~540 session starts"; "3 times against about 4,970 POSTFLIGHTs") come from private telemetry; not verifiable here.
- README "No telemetry": consistent with the census being local ("312 sessions on this machine", `3cf0639f7`).
- Scout notes: "it tracks and gates agent work, using beads plus its own epistemic tooling". Beads was a minor, early, abandoned component; the tracking is Empirica goals.

## Costs, limits, and what does not transfer

- Suits: a single owner running many concurrent Claude sessions on a tool whose own subject is agent discipline, who is willing to build tooling (a 3,244-line release script, a 6,906-line gate hook, a fuzzer) to replace attention, and who ships tiny releases very often.
- Costs: very high ceremony; the system prompt is 7.3k words plus 40k words of skills; release sweeps of two or three passes; the gate hook is the largest recurring fix site; 893 KB changelog.
- Does not transfer: most management state is in a private database and private git notes, so a collaborator or reviewer cannot see goals, decisions or findings from the repository; the practices depend on Claude Code hooks ("Claude Code is the harness with a full integration today"); the measurement data (load counts, census) needs the product itself.
- Transferable ideas without the product: deadlines enforced by tests (deprecations, stale-doc review_by, forecast horizons); a stale-doc registry that separates "verified_current" from "pending_review"; a CI check that prompts only name commands the parser has; a union check over instruction layers; counting how often a skill is loaded before keeping it; differential testing with an oracle when example tests keep missing a class; forecasts with an evidence kind that caps confidence and a falsifier.

## Notable excerpts

- AGENTS.md (`20a5d78d6`): "Work in this project is tracked with **Empirica goals and tasks**. Do not keep markdown TODOs or task lists."
- `authoring-guidance/SKILL.md`: "**The discriminator: anything re-typed twice belongs in a tool or a skill.**" / "**Never instruct what the platform cannot do.** An impossible instruction is not a strict rule — it teaches the reader that the guidance is unreliable".
- `d70b392b6` (2026-10-23): "The constitution was loaded 12 times against ~540 session starts, and most of its 3,300 words were already carried by the always-loaded prompt".
- `tests/test_union_of_stack_gate.py`: "two locally-correct trims can each defer to the other's file and empty the union ... A check that cannot fail is not weak, it is false."
- `docs/acknowledged-stale.json` `_readme`: "Conflating the two is how an unread document becomes an endorsed one."
- `docs/ROADMAP.yaml` header: "a prediction that was wrong when written (its basis was false) is `retracted`, not `dropped` ... an item is never deleted, only resolved".
- ROADMAP revision reason (repeated): "the confidence drops, because a prediction that misses its horizon was over-confident about when."
- Lean prompt REPORTING: "A Next line that cannot cite a goal id means the work was never goaled: fix the goals, not the wording."
- Lean prompt COMPACTION: "A graph that only ever grows is an archive, not a model of what you believe now."
- `/pre-publish`: "A reviewer's verdict is an uncalibrated self-report." / "Do not publish on a go you inferred."
- `879958a56`: "the 'apply parallel diff to keep both in sync' subtask was its standing tax".
- `scripts/git-hooks/pre-push`: "That miss has recurred repeatedly (#204, #248, #342, 2026-07-17). This hook runs the exact ruff gate locally so local == CI mechanically, instead of relying on memory."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Goals and tasks in a local DB, closed with evidence; goal id in commit subject | P1, P3, P9 | DB 2025-12; ids in subjects 2026-10 | in use | AGENTS.md; 480 subjects |
| "No markdown TODOs / no auto-documentation" policy | P12, P3 | 2025-12-21 | in use | `983a2898a`, AGENTS.md |
| Ephemeral docs git-ignored by name pattern; design drafts local-only | P12 | 2025-12-21; 2026-04-30 | in use | `.gitignore` 63-74, 115-122 |
| Markdown handoff files between models | P9 | 2025-11 | abandoned 2025-12 | `620edb2f2`, `6f6809fa2` |
| Hand-written feature status table | P1 | 2025-12-31 | abandoned 2026-01-01 | `4ccd30829`, `778e24ba6` |
| Beads issue tracker | P1, P3 | 2025-12-16 | abandoned (retired 2026-11-24) | `.beads/issues.jsonl`, `5fd54dd3e` |
| Per-model prompt pipeline (canonical core + deltas + sync) | P4, P8 | 2026-01 | abandoned 2026-03/05 | `cd7829302` |
| Monolithic prompt template | P4 | 2026-02 | abandoned 2026-06-20 | `879958a56` |
| Thin CLAUDE.md shell + lean prompt + moment-triggered skills | P4 | 2026-03-26 | in use, growing | lean prompt; `d70b392b6` |
| Skill load counts drive splits and trigger placement | P4, P7 | 2026-10 | in use | `d70b392b6`, `authoring-guidance` |
| Whole-file rewrite with parsing guards instead of edits | P4, P8 | 2026-08-03 | in use | `697fe40a3`, PR #401 |
| Union-of-stack test over instruction layers | P4 | 2026-08-04 | in use | `tests/test_union_of_stack_gate.py` |
| Prompt↔parser drift check in CI | P8 | 2026-07-16 | in use | PR #352 |
| Stale-doc registry with review_by deadlines enforced by a test | P8, P3 | 2026-09-06 | in use | `acknowledged-stale.json`, `fb790687e` |
| Generated CLI reference and README sections at release | P8, P1 | ≤2026 / 2026-10-25 | in use | `release.py` |
| Graded forecast (confidence capped by evidence kind, falsifier, horizon, revisions) | P1, P7, P11 | 2026-10-25 | in use | `docs/ROADMAP.yaml` |
| Principles document with amendment log, checked against code | P7, P6 | 2026-03-06 | in use (one amendment) | SENTINEL_CONSTITUTION.md |
| Owner rulings quoted with dates in commit bodies | P6, P7 | 2026-05 (routine from 2026-11) | in use | 61 commits |
| `.broccoli-accept` by-design verdicts with "Reverse if" | P6, P2 | 2026-07-28 | in use | `.broccoli-accept` |
| Usage census + capability review + deprecation register with test-enforced removal | P3, P7, P11 | 2026-11-20 | in use | `3cf0639f7`, `deprecated_commands.yaml` |
| Pre-release independent read-only sweeps, findings traced, counts reported | P10, P2 | 2026-03 (rising to 2026-11) | in use | `/pre-publish` |
| Tiered agent pipeline with planted controls and hidden tests | P9, P10 | 2026-10-06 | in use (opt-in) | `agent-pipeline/SKILL.md` |
| Differential fuzzer with bash as oracle for the gate classifier | P2, P10 | 2026-11-17 | in use | `e0549c066` |
| Pre-push CI-parity hook | P2, P10 | 2026-07-18 (`83673658a`) | in use | `scripts/git-hooks/pre-push` |
| Edit gate hook (Sentinel) and transaction turn limits on the agent | P10, P9 | in source by 2026-01-08 (`78ab44ea6`) | in use | ARCHITECTURE.md 125-139 |
| Done/Next replies keyed to goal ids; predicted-answer questions | P11, P1 | 2026-08/09 | in use | lean prompt REPORTING |
| PR per change for owner's own work | P10 | 2026-06 | abandoned 2026-08 | PR list |
| Epistemic commit trailers | P10, P1 | 2025-12-06 | still emitted, stale, undocumented | `d31d69816`; trailer counts |
| Cross-repo REST contract as data + vendored conformance suite | P5, P8 | 2026-11-10 | in use | `contract/`, `conformance/` |

## Open questions and thin evidence

- The goal/task/decision graph, the skill load telemetry and the usage census are private; I could not check how many goals are open, how often deferred goals are closed versus abandoned, or whether load counts are accurate.
- Whether the owner reads anything beyond rulings and release go/no-go is not recorded; "David's second pass" appears in PR #401 but its scope is unknown.
- Why the PR-per-change flow ended in August 2026 is not stated anywhere I found.
- The `Claude-Session` trailer shared by 1,128 commits over ten weeks could mean one long session or a fixed identifier; I could not tell which.
- ARCHITECTURE.md's "~168k lines of Python" did not match my count at its own date (203,520 lines in `empirica/` at `6c4f3e137`); the author may have counted differently.
- The forecast is young (since 2026-10-25, 22 items); whether it helps steering beyond restating planned goals is not yet shown.
- Develop was 15 commits ahead of the studied main HEAD.
