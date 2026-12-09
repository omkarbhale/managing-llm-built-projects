# quarto-dev/q2

Quarto 2, a Rust rewrite of the Quarto publishing CLI (plus a collaborative web editor, preview server and MCP server), built mostly through Claude Code sessions by a small Posit team led by one maintainer, and managed with a self-built CRDT issue tracker ("braid") plus a 2,276-file directory of agent-written plans.

## Studied

- URL: https://github.com/quarto-dev/q2
- HEAD studied: `d7626915` (`d76269159d2074b392be825d34ca6fbe62d2de07`), 2026-12-09 10:19 +0100, "plan: mark the Jupyter iopub spin plan done (bd-teame0rv)". `origin/main` had moved to `2ca7e752` during the study; everything below is at `d7626915` unless a commit is named.
- Clone: existing partial clone (`--filter=blob:none`) under the scratchpad, reused; all 17,321 HEAD blobs fetched in bulk so HEAD reads are complete; historical blobs fetched lazily where needed.
- Date of study: 2026-12-09.
- Sources:
  - git history (5,726 commits), every tracked management file listed in the table below, the braid snapshot `.braid/snapshot.jsonl` (3,147 strands) and the frozen beads export `.beads/issues.jsonl` at `bfab083a` (1,147 records), front matter and checklists of all 1,446 top-level plan files in `claude-notes/plans/`.
  - GitHub: bulk listing of all 1,098 pull requests and all 408 issues (API, `state=all`, every page). Read in full: issues #1469, #1462; PRs #1470, #1471, #1489, #1486, #492 (metadata); the 60 `autofix`-labelled PRs (titles and states via search). Review data for a systematic sample of 53 merged PRs (every 20th merged PR by number, #1 to #1501). Search counts for gate comments.
  - Cross-reference: the Beads method evidence file in this investigation (`evidence/methods/beads.md`), whose q2 numbers I re-measured (they match: 1,147 records, 770 closed, 334 open, 38 in_progress at the freeze).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 17,321 tracked files; ~955k lines of Rust (`*.rs`), ~214k `*.ts`, ~94k `*.tsx`, ~131k `*.lua`; ~699k lines of Markdown, of which ~654k are in `claude-notes/` | `git grep -I -c '' HEAD -- '*.rs'` summed, same for other extensions; `git ls-tree -r HEAD \| wc -l` |
| Long-lived | First commit 2025-03-10 (`1b9190c0` "first commit"); 19 active months; monthly commits 12 (2025-03), then 96–243 per month from 2025-07, rising to 831 (2026-08), 884 (2026-10), 683 (2026-11) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 5,726 (4,960 non-merge, 766 merges) | `git rev-list --count HEAD`; `--no-merges`/`--merges` |
| Mostly model-written | 2,492 commits carry a `Co-Authored-By: Claude …` trailer (Fable 5, Opus 4.5–5.5, Sonnet 5.5). Non-merge commits with a Claude trailer or "Generated with Claude Code": 35/835 in 2025 (4%), 2,404/4,125 in 2026 (58%). Commits touching CLAUDE.md/AGENTS.md: 54/108 carry a Claude trailer. 89 strand comments authored "claude", plus "Claude (for Carlos Scheidegger)". The largest PRs are multi-agent outputs (PR #1486: +143,852 lines, 1,713 files, from a TeX epic whose 73 plans were assigned to three lanes A–C, with a fourth worker, "lane D", taking some of them (`claude-notes/plans/2026-11-18-tex-output-epic/worker-protocol.md` "tex-epic:lanes" block; `06.11-tex-in-e2e-workflows.md` line 18), see How work flows) | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk over `%B`; jq over snapshot comments |
| Team | cscheid (Carlos Scheidegger, 4 identities) 3,784 commits (66%); Gordon Woodhull 751 (13%); shikokuchuo / Charlie Gao 551 (10%); elliot 200; Christophe Dervieux (cderv) 133; "t" 110; Andrew Holz 80; snyk-bot 49+3; copilot-swe-agent 3 (merge commits only). PR authors: cscheid 612 of 1,098, shikokuchuo 165, gordonwoodhull 140, cderv 69 | `git shortlog -sne HEAD`; PR list |

Verdict: large (yes), long-lived (21 months, yes), mostly model-written (yes for 2026, the bulk of the history; 2025 shows few trailers, and absence of a trailer does not prove human authorship), one person or tiny team (partly: one dominant lead with about five regular Posit colleagues, not a solo project). Qualifies, with "small team led by one person" instead of "one person".

## What the project is

- Purpose: "Quarto 2 is the next version of Quarto: a full rewrite of the Quarto CLI in Rust … we expect a full official release by January 2027" (`README.md` @ d7626915, lines 1–5). The product intent is largely "behave like Quarto 1 (TypeScript), except where Q2 can be stricter" (see `claude-notes/instructions/q1-feature-porting.md` @ d7626915, "The two levers").
- Layout (`AGENTS.md` @ d7626915 lines 262–364; `git ls-tree HEAD`):
  - `crates/` (10,092 files): binaries `quarto` (the `q2` CLI), `hub` (collaborative server), `pampa` (qmd parser to Pandoc AST), `qmd-syntax-helper`, `xtask`; core `quarto-core` (render pipeline, `crates/quarto-core/src/pipeline.rs`), Pandoc AST types, template engine, citeproc, tree-sitter grammars, WASM crates.
  - `hub-client/` (React/TypeScript web editor on Automerge), `ts-packages/` (MCP server, sync client), `q2-preview-spa/`.
  - `docs/` (user-facing Quarto 2 website, also embedded into the binary as `q2 docs llms` / `q2 agents-info`).
  - `resources/` (vendored Quarto 1 assets, registered in `resources/vendored.toml`).
  - `claude-notes/` (3,368 files): the agents' planning and research corpus, itself rendered as a Quarto 2 website.
- Foundation crates (`quarto-yaml`, `quarto-source-map`, `quarto-error-reporting`) were extracted to separate `posit-dev/` repositories in June 2026 (`AGENTS.md` @ d7626915 lines 278–282).
- Releases: 54 GitHub releases including signed nightlies; latest stable v2.0.50 (gh release list).
- Origin: the GitHub repository was created 2025-12-04 (API `created_at`); earlier history came from a parser repository (`crates/quarto-markdown-pandoc`) and a "Kyoto" exploration repository merged on 2025-10-18 (`926d5511` "kyoto as a branch of fork", `c4cda1c1` "add notes from old repo", 90 files, +39,620 lines).

## The management surface

Sizes are lines at d7626915. "Created" is the first adding commit; author dates can precede merge order.

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `AGENTS.md` | Always-on rules: plans, braid, TDD, push policy, architecture invariants, build traps, lints | 786 lines, 50 KB, 9 "CRITICAL" | as `CLAUDE.md` `84ca84de` 2025-09-12; renamed `a9078562` 2026-09-21 | `5f8e5c07` 2026-12-07 | cscheid 80 of 108 commits; half carry Claude trailers | yes, growing |
| Crate instructions | `crates/pampa/AGENTS.md`, `crates/wasm-qmd-parser/AGENTS.md`, `crates/wasm-quarto-hub-client/AGENTS.md` | Per-crate build and parser notes | 310 / 48 / 53 | crate CLAUDE.md since `517e3fc2` 2025-07-23; renamed `b0e8905a` 2026-09-21 | 2026-10-17 | humans + agents | barely (1–2 commits each since rename) |
| Path rules | `.claude/rules/*.md` (7 files) | worktrees, xtask, cross-platform, WASM, integration tests, hub-client tests and theme | 24–244 lines; 2 of 7 path-scoped | 2026-03-20 onward | 2026-12-02 | cderv, cscheid, elliot | yes |
| Skills | `.claude/skills/` (17 skills) mirrored as symlinks in `.agents/skills/` (14) | autofix, nightly sweep, triage, investigate-beads, weekly-summary, upgrade deps, parity, snyk | 26–432 lines each | `0901c2fc` 2025-10-22 onward | 2026-12-08 | mostly cscheid with agents | yes; mirror drifts |
| Workflow script | `.claude/workflows/nightly-autofix.js` | Overnight unattended issue gate, fix and repair | 228 | `db699aed` 2026-11-24 | 2026-11-25 | cscheid + Claude | new |
| Hooks | `.claude/settings.json`, `.claude/hooks/*.sh` | cargo fmt after edits; changelog render reminder; PreCompact echo about `CURRENT.md` | 31 + 34 + 23 | 2026-01-04 | 2026-07-07 | cscheid | stable |
| Notes instructions | `claude-notes/instructions/` (25 files) | testing, coding, review checklist, writing-notes, release runbook, feature porting, profiling | 25–660 lines | 2025-10-26 | 2026-12-07 | mixed | partly (several stale) |
| Plans | `claude-notes/plans/` | One plan per unit of work; front matter status + braid strand; checklists | 2,276 files; 1,446 top-level plan `.md` | 2025-10-18 | daily | agents, committed by all humans | yes, append-only |
| Plans listing | `claude-notes/plans/index.md`, `claude-notes/_quarto.yml` | Renders all plans as a website table (date, title, description) | 9 + 54 | `c023ca89` 2026-09-24 / bd-fvcip3t5 2026-10-09 | 2026-10 | cscheid + agents | yes |
| Epic lanes | `scripts/epic-lanes.py`, `claude-notes/plans/*-epic/{epic.toml,worker-protocol.md,status.md,dag.svg}` | Multi-agent claim/land protocol, generated status page | script 1,499 lines | TeX epic helper 2026-11-18; generalized 2026-12-05 | 2026-12-05 | Gordon Woodhull + agents | new |
| Design contracts | `claude-notes/designs/` (28 `.md`) | Normative contracts (pipeline phases, path resolution, document profile, provenance) | 106–1,100 lines | 2025-10-27 | 2026-12-06 | agents, promoted by humans | yes |
| Research | `claude-notes/research/` | Q1 inventories, audits, surveys | 529 files | 2025-11-27 | 2026-12-06 | agents | append-only |
| Issue reports | `claude-notes/issue-reports/<N>/` | Triage record per GitHub issue | 261 files, 43 issues | 2026-05-03 | 2026-12-01 | triage skill | yes |
| Architecture | `claude-notes/architecture/` | Four SVG diagrams + specs | 9 files | `966f2b82` 2026-05-25 | same (1 commit) | agent | no (stale) |
| Old notes index | `claude-notes/00-INDEX.md` | Index of 2025 "Kyoto" notes | 255 | `c4cda1c1` 2025-10-18 | `b976329e` 2026-10-09 (escapes only) | agent | no |
| Abandoned note types | `claude-notes/session-logs/` (17), `workflows/` (5), `investigations/` (27), 92 loose top-level notes | Session logs, workflow write-ups | — | 2025-10/11 | last add 2025-10-18 / 2026-02-06 / 2026-03-16 | agents | no |
| Tracker (current) | braid skein (CRDT on a sync server), backup `.braid/snapshot.jsonl` | All work items ("strands"), dependencies, comments | 3,147 strands | `bfab083a` 2026-06-08 | snapshot `81c9c7fd` 2026-12-06 | `braid` CLI from every session | yes |
| Tracker (frozen) | `.beads/` (`issues.jsonl`, README "FROZEN") | beads, then beads_rust | 1,147 records | `416f48a5` 2025-12-05 | `a9078562` 2026-09-21 | — | archive |
| Changelog | `hub-client/changelog.md` | Per-commit UI changelog shown in the app's About tab | 914 lines | `b0ddb290` 2026-01-10 | 2026-12-07 | two-commit rule, 401 commits | yes |
| CI | `.github/workflows/` (16) | test-suite (Linux, macOS; Windows clippy; opt-in Windows), TS, e2e, release, nightly, `red-main.yml` (files issues per failing main test, dry run) | test-suite 877 lines | 2025 | 2026-12 | humans + agents | yes |
| Custom lints | `crates/xtask/src/lint/` (13 modules) | Machine-checked rules (path base, metadata read, error docs, CI test wiring, vendored registry, unledgered skips) | — | 2025-11 onward | 2026-11-30 | agents | yes |
| Skip ledger | `.github/skip-ledger-allowlist.txt` + `cargo xtask check-skip-ledger` | CI fails on a test skip not on the allowlist | 12 lines | `5b6fcc95` 2026-11-30 | 2026-12-02 | Gordon Woodhull | new |
| Review bot | posit-snyk-bot | Dependency/licence scan comment on every PR | — | 2026 | — | bot | yes |
| Templates | none (no ISSUE_TEMPLATE, PR template or CODEOWNERS) | — | — | — | — | — | — |

## How work flows

Sizing and handing out work. Three channels coexist:

1. Interactive sessions. A human (mostly cscheid) asks an agent for something; the agent creates a braid strand and, for anything multi-step, a plan file `claude-notes/plans/YYYY-MM-DD-<slug>.md` with Overview, Checklist, Details (`AGENTS.md` @ d7626915 lines 69–107). Strands are claimed with `braid update <id> --status in_progress`. Sessions run in parallel checkouts: "rooms" (`~/rooms/room-{1,2,3}/q2`, named in `claude-notes/plans/2026-07-27-in-progress-strand-audit.md`) and `.worktrees/` made by `cargo xtask create-worktree`, or `cargo xtask switch-task <bd-id>` for sequential sub-tasks on an epic's integration branch (`.claude/rules/worktrees.md` @ d7626915 lines 1–60). `switch-task` rewrites a gitignored `CLAUDE.local.md` "Task Context" block so the next session knows the task.
2. Unattended nightly sweep (since 2026-11-24). `/nightly-issue-sweep` runs `.claude/workflows/nightly-autofix.js`: a deterministic selector drops issues that are assigned, labelled, cited by an open strand or already gated; a "scope gate" admits only issues that are one request, unambiguous, need no product decision, are small ("Roughly ≤ 3 production files and ≤ ~100 changed lines, excluding tests"), and testable (`.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915). Failures get a marked comment (`<!-- q2-autofix gate v=1 … -->`); passes get a strand, a short plan, a branch and a PR labelled `autofix`; red PRs get up to three repair attempts, then `autofix:needs-human`. Measured: 105 issues carry an "Automated triage" comment (GitHub search); 60 `autofix` PRs, 58 merged and 2 closed unmerged (#1384, #1397), the 2 closed ones being the 2 labelled `autofix:needs-human` (`gh-axi pr list --label autofix --state all`, re-read later on 2026-12-09; an earlier search that day counted 56 merged).
3. Epic lanes (since 2026-11-18). A large epic is split into numbered plan files with `depends-on`, `files`, `size` front matter. Several worker agents, each in its own worktree, run `epic-lanes.py next`: claim the lowest ready plan by creating a branch (atomic), work it test-first, set `status: done` as the last commit, and `land` (rebase, gate, fast-forward the integration branch). "Hot-file chains" serialize plans that edit the same files. No orchestrator, no handoff files: "One session is one plan" (`claude-notes/plans/2026-11-18-tex-output-epic/worker-protocol.md` @ d7626915; `scripts/epic-lanes.py` @ d7626915 docstring). The TeX epic had 73 plans assigned to three lanes (A–C); a fourth worker, "lane D", also took plans (`06.11-tex-in-e2e-workflows.md` line 18, `07.5-port-pdf-text-smoke-tier.md` line 90).

Review and merge. There is no PR template, no CODEOWNERS, and no review bot besides Snyk. In a systematic sample of 53 merged PRs, 1 had a formal review from someone other than the author (#1114, approved by cderv) and 43 were merged by their own author (`gh api pulls/N/reviews` and `merged_by` over every 20th merged PR). Gates are CI (rustfmt, custom lints, clippy `-D warnings`, nextest on Linux and macOS, a Windows clippy leg, strict render of `claude-notes`, skip ledger), PR bodies that list what was and was not run, and the `AGENTS.md` rule to verify end to end through the real binary.

Unit 1, small (autofix): issue → gate → strand → plan → PR → merge.
- Intent: issue https://github.com/quarto-dev/q2/issues/1462 (external contributor EwoutH, 2026-12-03) reports that `k=-1` attribute values fail to parse, with a table against Pandoc and the cause in `scanner.c`. cscheid replies "we don't promise parity with Pandoc's parser".
- Plan: `claude-notes/plans/2026-12-07-naked-attr-value-leading-punct.md` @ d7626915: front matter `status: done`, "Strand: bd-8yg2y8ql. Issue: …/1462", Overview with the code location, three checked work items (corpus tests, pampa integration test, scanner change).
- Agent work and PR: https://github.com/quarto-dev/q2/pull/1489, branch `bugfix/bd-8yg2y8ql-naked-attr-leading-punct`, body lists every check with counts ("`cargo xtask ts-test`: 871/871 pass … `cargo nextest run -p pampa`: 5601/5601") and "Not run: Windows cross-clippy, `cargo xtask verify`, other crates' tests", ends "🤖 Generated with Claude Code".
- Review and merge: 13 checks passed, no reviews, merged by cscheid 2026-12-07 as `b5b2dc1e`. The strand is not in the committed snapshot (snapshot last regenerated 2026-12-06), so the tracker side is invisible in git.

Unit 2, large (feature port): project profiles from Quarto 1.
- Process contract: `claude-notes/instructions/feature-porting.md` @ d7626915 says it was "distilled from the project-profiles port (bd-fu16z22k, PR #492)". Phase 1 (human + agent): three parallel research agents (Q1 implementation, Q1 docs, Q2 architecture), then a divergence table, a strictness list and an architecture proposal; decisions are put to the user. Phase 2 "executes those decisions without re-litigating them".
- Plan: `claude-notes/plans/2026-08-10-project-profiles-port.md` @ d7626915 (447 lines): a 13-row "Q1 → Q2 divergence table (deliberate)", "Decisions locked with Carlos (2026-08-10)" (10 decisions), "Deferred / out of scope (file follow-up strands at execution end)" (5 items), Phases 0–5 with 29 checklist items, all checked; "Open questions … (none — all resolved 2026-08-10)".
- Merge: https://github.com/quarto-dev/q2/pull/492 (+4,892/−89, 39 files) merged 2026-08-10, same day. Strand `bd-fu16z22k` closed with "Merged as PR #492 … All five phases shipped; deferred work t[racked]…" (snapshot).
- Follow-up: the deferred items exist as strands: `bd-47hhbmaj` (auto-gitignore `/_*.local`, open), `bd-ip1lrgra` (Lua `quarto.project` table, in_progress), `bd-kzwt3xcu` (preview reacts to profile changes, open), `bd-spb7mobo` ("Decide: should Q2 support metadata-files", open since August, updated 2026-10-22) (jq over snapshot).
- But the plan's front matter still reads `status: draft  # plan under iteration — not yet approved for execution` at d7626915, four months after the merge (see P1, P8).

## Findings by problem

### P1 Cannot tell what is done

What they do:
- Every strand has a status in braid; `braid ready` computes unblocked work. The committed snapshot gives a greppable picture (`AGENTS.md` @ d7626915 lines 109–202).
- Every plan has a checklist and, since 2026-10-09, a `status:` front-matter field with a fixed vocabulary (`draft`, `approved`, `in-progress`, `blocked`, `done`, `superseded`, `abandoned`) (`claude-notes/instructions/writing-notes.md` @ d7626915 lines 66–94; commits `50fe5687`, `e04c8b70`, `8d364377` 2026-10-09, bd-fvcip3t5). All plans render into one website table (`claude-notes/plans/index.md`), but the table shows date, title and description, not status.
- Epics run through `epic-lanes.py` get a generated `status.md` and `dag.svg`, redrawn by `land` and marked "do not edit": e.g. "15 of 15 plans done: 0 in-progress, 0 orphaned, 0 ready, 0 blocked" (`claude-notes/plans/2026-12-05-docx-book-output-epic/status.md` @ d7626915). State is derived from git (a plan is done when its file on the integration branch says `status: done`; claimed when its branch exists).
- Human-facing summaries: `/weekly-summary` builds a Slack message from merged PRs and direct commits (`.claude/skills/weekly-summary/SKILL.md` @ d7626915); `hub-client/changelog.md` is shown inside the app.

Evidence that the problem is present:
- Status fields do not stay true. At HEAD, 182 strands are `in_progress`, 112 of them untouched for more than 30 days; 1,063 are `open`, 861 untouched for more than 30 days and 173 for more than 180 days (jq over `.braid/snapshot.jsonl`, reference date 2026-12-09). An audit on 2026-07-27 found 55 `in_progress` strands "with no live work behind most of them" and reduced them to 3 (29 closed, 24 reopened) (`520c4ff0`, `claude-notes/plans/2026-07-27-in-progress-strand-audit.md`); four months later the count is 182 again. The frozen beads export had the same pattern (38 `in_progress` at 2026-06-08).
- Plan status: of 1,446 plans, 636 have no `status:`; values outside the vocabulary appear (`complete` 68, `implemented` 16, `active` 5, and free-text sentences such as "done except the Windows cross-check"). Of the 364 plans dated after the rule (2026-10-10 on), 109 have no status, 32 no front matter, and only 100 name a `braid.strand` (awk over front matter of every plan). 76 plans marked `in-progress` and 92 `approved` are dated before 2026-09.
- Stale "draft" on shipped work: the project-profiles plan (merged PR #492) and the braid migration plan (`claude-notes/plans/2026-06-08-braid-migration.md`, "status: draft # Draft / awaiting go-ahead") were both shipped; the status came from the bulk front-matter migration (`39091cb8` 2026-10-09 "status/braid/date header lines to front matter").
- Checklists versus status: 318 plans claim done/complete/implemented; 84 of them still have unchecked boxes (374 unchecked items). Across all plans, 17,457 boxes checked and 3,808 unchecked.
- An outside contributor measured the same thing: "`claude-notes/plans/` has 1,419 plans (221 from November alone), and 556 of them still have unchecked boxes. Status is tracked both there and in braid" (issue https://github.com/quarto-dev/q2/issues/1469).

Cost: a recurring follow-up commit per merged PR to flip `status: done` ("a dozen such commits on main in November 2026 alone", `5f8e5c07` 2026-12-07; I count 13 matching subjects in November). The fix was a rule change ("Set `status: done` in the PR that completes the plan"), not a check. Periodic audits cost a session each.

Where it works: the epic-lanes status page is correct by construction, because done-ness is a git fact (the plan file's status on the integration branch) that `land` enforces and the page is regenerated on every landing. It covers only epics run through that tool (three epics at HEAD).

### P2 A fix keeps coming back

What they do: turn a recurring bug into (1) a written contract, (2) a short invariant in `AGENTS.md`, (3) a custom lint or a test that enforces it.
- Path resolution: "Path resolution is a bug *class* … the same defect recurs key by key (`css:` was fixed while `include-in-header:` in the same YAML block stayed broken — GH #455 vs PR #524)" (`AGENTS.md` @ d7626915 line 393). Sequence: issue https://github.com/quarto-dev/q2/issues/455 (2026-08-06), PR https://github.com/quarto-dev/q2/pull/524 (2026-08-13), normative contract `claude-notes/designs/path-resolution-model.md` plus a CLAUDE.md rule (`9b6f89f3` 2026-08-19 "Path resolution as a bug class: assessment, normative contract, CLAUDE.md rule"), lint `config-path-base` (`e82e3180` 2026-10-28). "Deliberate scope-outs must be filed as strands linked to bd-oejuizi9 before merging."
- The class still recurred outside the lint's scope (the lint checks `quarto-core/src/{stage,transforms}/`): issue https://github.com/quarto-dev/q2/issues/1438 (2026-12-01, dashboard logo written under `output-dir`) was fixed "at project discovery, not per consumer" (`0c33dcd7`). The tracking strand `bd-oejuizi9` is still `in_progress`, last updated 2026-08-19.
- Pipeline ordering: "a revealjs presentation transform (auto-stretch) once silently broke crossrefs by running before they were numbered (bd-w0c6d38k)"; the rule is enforced by `test_build_transform_pipeline_phase_ordering` (present at `crates/quarto-core/src/pipeline.rs:6214` @ d7626915) and documented in `claude-notes/designs/transform-pipeline-phases.md`.
- Test path versus real path drift: `4d4cfd7f` (2026-04-20) found that `render_qmd_to_html` had two stage lists, and "`quarto render` emitted un-highlighted HTML while every test passed"; the fix made one function "the single source of truth" and added the end-to-end verification rule to the instructions. `crates/quarto-core/src/pipeline.rs` is the file most often touched by fix commits (73).
- Build-artifact staleness ("the preview will silently run pre-change code. Tests will all pass") is documented four times in `AGENTS.md` (preview SPA, editor embed, MCP bundle, docs embed, lines 442–566); two of the four now print a staleness warning from a build stamp.
- Reverts are rare: 13 non-merge commits have a message line starting "Revert" (`git log --no-merges -i -E --grep='^revert'`), out of 4,960.

Cost: each class adds a section to `AGENTS.md` (the four embed sections are about 125 lines) and a lint module (13 at HEAD). Where it breaks: a lint scoped to some directories leaves the class open elsewhere (#1438).

### P3 Deferred things vanish

What they do:
- `discovered-from` links: "Incidental problems you notice become their own braid strands (`--deps discovered-from:<id>`), not extra commits in this PR" (`.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915). At HEAD 1,296 of 3,147 strands have a `discovered-from` link (1,299 links; at the beads freeze 344 of 1,147).
- Plans carry "Deferred / out of scope (file follow-up strands at execution end)" sections: 405 plans have a deferred/out-of-scope/follow-up heading (`git grep -l -iE '^#+ .*(deferred|out of scope|follow-?ups?|not in scope|later)'`). Unit 2 shows the items did become strands.
- `coding.md` forbids bare TODOs: "make sure there's a beads task … and add the issue id to the TODO line" (`claude-notes/instructions/coding.md` @ d7626915 line 7).
- Epic workers record work they may not do under "## Deferred to Gordon" in the plan, and "the plan still counts as done; the handoff lists it" (TeX worker protocol @ d7626915).
- Nightly shared CI failures each get "one braid strand" (nightly-issue-sweep SKILL).

Evidence: deferred items are captured but accumulate. 64 strands have status `deferred`; 61 of them were set on 2026-07-27/29 in one grooming pass ("DEFERRED 2026-07-27 by Carlos's call, priority 3 -> 4") and 62 have not been touched in 90 days. 1,063 open strands, 534 untouched for 90 days. The tracker grew from 1,147 records (2026-06-08) to 3,147 (2026-12-06); creation is 290–470 per month since 2026-08 (469 Aug, 290 Sep, 311 Oct, 418 Nov) while 1,829 are closed (jq over snapshot).

Where it breaks: the snapshot is a lagging photograph ("the snapshot on one branch may show strand state created on another"); the strand for PR #1489 (2026-12-07) is absent at HEAD. Nothing in the repository reviews old deferrals on a schedule; the grooming pass was a one-off.

### P4 The instructions keep growing

What they do:
- Layering: root `AGENTS.md`; per-crate `AGENTS.md`; `.claude/rules/` (two of seven path-scoped); 17 skills loaded on demand; 25 instruction files in `claude-notes/instructions/` that `AGENTS.md` points to with "**CRITICAL** If you'll be writing code, read …"; lint rules whose doc comments are "the authoritative spec".
- Occasional pruning by a second maintainer: `cb5c1d64` (2026-09-25, Gordon Woodhull) "prune backstory … Remove rationale-only content that does not change agent behavior" (723 → 677 lines); `4142cf53` "condense lint-rule list to authoring-time actions … Each lint module's doc comment … already carries the full story"; `2c790c1e` (2026-10-08) made workspace-wide test runs a recommendation.

Evidence of growth: `CLAUDE.md` grew from 3 lines (`84ca84de` 2025-09-12, a pointer to a crate file) to 723 (`21c23b44` 2026-09-19); renamed to `AGENTS.md` (`a9078562` 2026-09-21); pruned to 677, then back to 786 by 2026-12-07 (table under Instruction files in detail). Always-on load at HEAD is about 75 KB: `AGENTS.md` 50,334 bytes plus unscoped rules (worktrees 11,374, cross-platform 5,409, integration-tests 4,118, wasm 2,478, hub-client-theme 1,185) (`wc -c`), about 19k tokens at bytes/4, matching the contributor's estimate in issue #1469.

The test of whether a trim is accepted: on 2026-12-04 an outside contributor opened https://github.com/quarto-dev/q2/pull/1470 (path-scope four rules, ~3.4k tokens) and https://github.com/quarto-dev/q2/pull/1471 ("takes it from 785 to 109 lines, about 12.7k to 3.5k tokens. No rule is dropped"). Both had all checks green; cscheid closed both: "I seriously do not consider this to be low risk. Sorry, but I'm not going to merge a huge change to our workflow like this without a lot of discussion and evaluation first." The companion issue #1469 lists eight suggestions (move task sections into skills, turn `review.md` items into clippy checks, give notes a lifecycle, a lint for the skills mirror) and was itself gated by the nightly bot as `one-request,no-product-decision,small`.

Inferred: the lead treats the instruction file as a tuned control surface that is cheap to grow and risky to cut; additions arrive one incident at a time (most sections cite a strand or incident), while removals need a human-led session.

### P5 Cannot tell which part a change belongs to

What they do:
- Architectural invariants in `AGENTS.md` "Architecture Notes" (VFS path prefix, crate roles, "No DOM postprocessor — port Quarto 1 DOM postprocessors as AST transforms", transform phase ranks, path resolution), each pointing to a contract in `claude-notes/designs/` (28 files).
- The feature-porting process makes "Q2 architecture (this repo): where the feature plugs in — the seams (specific files/functions) … terminology collisions" one of three required research reports (`feature-porting.md` @ d7626915).
- Branch and strand naming carries the area: strands titled `<area>: <headline>`, labels (`parser`, `pampa`, `revealjs`, `hub-client`, `windows`, `parity`; jq over snapshot labels); autofix PR titles like "pampa: …", "crossref: …".
- Epic plans declare `files:`; `epic-lanes.py observed` compares declared files with what the commits changed, and hot-file chains serialize overlapping plans.

Evidence of the problem: the single-pipeline phase rule exists because a format-specific transform was placed at "an arbitrary position" (`AGENTS.md` line 389); the path-resolution class exists because "each consumer chose its own base directory ad hoc". The architecture overview `claude-notes/architecture/02-crates.md` (one commit, 2026-05-25) still lists `validate-yaml`, `quarto-yaml`, `quarto-source-map` and `quarto-error-reporting` as workspace crates; none is in `crates/` at HEAD (`git ls-tree HEAD crates/`), and `AGENTS.md` says they were extracted.

### P6 Decisions do not persist

What they do:
- Decisions live in plans ("Decisions locked with Carlos (2026-08-10)"); 749 plans have a decision heading (`git grep -l -iE '^#+ .*(decision|decided|locked)'`). Lasting rules are "promoted" to `claude-notes/designs/` as normative contracts ("**Status:** Normative contract. Promoted 2026-08-19 from the 2026-06-10 index note …", `path-resolution-model.md` @ d7626915).
- Two-phase porting so execution does not reopen scope: "Phase 1 exists to decide — with the user — where each feature lands on that line. Phase 2 executes those decisions without re-litigating them" (`feature-porting.md`).
- Divergence registries next to tests: `crates/pampa/tests/lua-conformance/divergences.md`, `crates/quarto-core/tests/fixtures/pandoc-goldens/DIVERGENCES.md`; deliberate divergences become permanent xfails marked `# DIVERGENCE` (`claude-notes/research/2026-07-13-lua-api-mismatch-catalog.md`).
- Open decisions are strands of type `question` or titled "Decide: …" (31 questions, 23 open; 10 "Decide" titles, 6 open).
- A memory policy: "Claude's project-memory system … does not sync to colleagues, does not appear in code review … Red flags that a proposed memory should go in the repo instead: It's an architectural decision ('we chose X over Y')" (`AGENTS.md` @ d7626915 lines 204–245).
- The autofix gate refuses issues with "an open product/UX/API decision", and a maintainer's "not wanted" on the issue stops it being fixed again ("record the decision on the **issue**", nightly-issue-sweep SKILL).

Evidence and limits: 0 strands use `supersedes` beyond 10 links; no ADR series. Decisions are spread over 2,276 plan files, so finding the governing one depends on agents grepping (the porting guide tells them to "Search the skein for prior art before designing anything"). Zero-cost check: `bd-spb7mobo` ("Decide: should Q2 support metadata-files") has been open since August.

### P7 The product drifts from the intent

What they do: the owner's intent is stated as a compatibility target with two allowed levers ("Q2 ports aim for direct compatibility, *except* where Q2's structural advantages let us do better. Every deliberate divergence must be justified by one of exactly two levers: 1. Strictness with actionable diagnostics … 2. Explicit declaration over inference … Everything else should behave like Q1, *including its documented quirks*", `claude-notes/instructions/q1-feature-porting.md` @ d7626915). Per feature area, agents inventory Quarto 1 (implementation, docs, tests), produce a gap list or divergence table, and turn each row into a strand and a checklist (see the hypothesis section). Oracles: `crates/quarto/tests/smoke-all/` (977 files, ported from Quarto 1 smoke tests), a Quarto 1 LaTeX smoke corpus (`claude-notes/research/2026-11-22-q1-latex-smoke-corpus/`), Pandoc differential tests, the `preview-render-parity` skill. 98 strands carry the `parity` label.

Evidence of drift handling: the human pushes back on parity claims in both directions ("we don't promise parity with Pandoc's parser", issue #1462). Product-level intent (what Quarto 2 should be for users) is in the public blog the README links, not in the repository (Author says; not backed by a repository document I could find). There is no project-wide feature matrix showing Q2 versus Q1 coverage; coverage is per area.

### P8 Documents drift from the code

What they do:
- Machine checks for the docs they care most about: lints `error-docs-page-missing` and `error-docs-sidebar-unlisted` (an error code needs its docs page in the same commit), `ci-test-suite-unwired`, `vendored-registry`, `pandoc-pin-agreement`; build stamps that warn when an embedded bundle is stale; CI renders `claude-notes` strictly so notes at least parse (`c00c577d` 2026-10-09).
- A rule: "Keep `verify` and CI in sync: when you add a gating step to a CI workflow, add its `cargo xtask verify` counterpart in the same commit … nothing reconciles the two automatically. Known remaining drift is tracked as bd-l7mcijfe … and bd-ya2nacaa" (`AGENTS.md` lines 629–638; both strands open).
- Rename sweeps: `a9078562` swept "see CLAUDE.md" references in 27 files.

Doc claims I checked against the code at d7626915:
- `AGENTS.md` line 426: "Windows is not in CI." `test-suite.yml` has a `windows-clippy` job on `windows-latest` since `ef151c83` (2026-10-23, "add windows-latest clippy-only leg"), plus an opt-in Windows test axis (`907b7cec` 2026-11-25). Partly stale: no default Windows test leg, but Windows clippy runs on every push.
- `AGENTS.md` lint list (lines 652–692) names 10 rules; `crates/xtask/src/lint/` has 13 modules, including `unledgered_skip.rs` (`5b6fcc95` 2026-11-30) and `tex_pin.rs`, which the list does not mention. The 2026-09-25 condense commit said the list "now covers all eight rules".
- `AGENTS.md` line 389 names `test_build_transform_pipeline_phase_ordering` and `reveal_finalization_transforms`: both exist (`pipeline.rs:6214`, `:2466`). Accurate.
- Stale tool and file names in live instruction files: "see CLAUDE.md" in `review.md` line 10, `feature-porting.md`, `performance-profiling.md`, `preview-spa-rebuild.md`, `q1-feature-porting.md`, `release-runbook.md` (CLAUDE.md was deleted 2026-09-21); "beads task" in `coding.md` line 7, `testing.md` line 9, `review.md` line 73 (beads frozen 2026-06-08). `a9078562` left `claude-notes/` untouched on purpose ("historical claude-notes/ documents"), but `instructions/` is live guidance.
- `claude-notes/00-INDEX.md` still opens "This directory contains notes about the Kyoto project" and indexes 2025 notes only.
- `claude-notes/architecture/02-crates.md` lists four crates that no longer exist in the workspace (P5).
- The skills mirror: `3cb1e9e1` (2026-12-07 11:09) "add .agents links" fixed four missing mirrors; `snyk-report` was added at 13:48 the same day (`2ded9bc7`) and `rebuild-seed`/`copy-seed-build` on 2026-12-08 (`febe3480`), none mirrored at HEAD (14 links for 17 skills).

### P9 Work is badly sized or handed out

What they do:
- An explicit size gate for unattended work (≤3 production files, ≤~100 lines, one request, testable), with `maxFixes` tuned from outcomes: "it was 5 for the first runs … If most PRs merge with little rework and few get `autofix:needs-human`, raise it. If not, tighten the gate first" (nightly-issue-sweep SKILL).
- Epic decomposition with sizes, dependencies and declared files; `schedule` simulates N workers and the critical path; atomic claim by branch creation; orphan detection (claimed branch checked out nowhere) and resume; "At the **first compaction alert** at any point, stop working, commit what is done … print the handoff as `PARTIAL` and stop" (TeX worker protocol).
- Parallel human-led sessions in rooms and worktrees, with `switch-task` for sequential sub-tasks on one integration branch.
- "If you feel you're low on tokens, report that and open subtasks to work on new sessions" (`AGENTS.md` line 260).
- After-compaction recovery via a gitignored `claude-notes/plans/CURRENT.md` symlink and a PreCompact hook that only echoes a reminder (`.claude/settings.json` @ d7626915).

Evidence of problems: lost or orphaned work across rooms and machines (the July audit flagged "four local-only branches carrying unpushed work … one whose branch is missing entirely", `520c4ff0`); stale `in_progress` strands (P1). Very large merges: PR https://github.com/quarto-dev/q2/pull/1486 "LaTeX output" (+143,852/−2,020, 1,713 files, 35 commits, stacked on #1483), rebase-merged as 35 commits on main ending at `eadad91b`, the first and largest being `5837e62d` (946 files, +69,717); the epic lanes made the work parallel, but the merge unit is still the whole epic.

### P10 Cannot trust the output

What is gated (machine): rustfmt, 13 custom lints, clippy with `-D warnings`, nextest on Linux and macOS, Windows clippy, TypeScript suites, browser e2e, `q2 render --strict claude-notes`, the skip ledger ("a TeX, knitr, or jupyter test must not skip silently", `crates/xtask/src/lint/unledgered_skip.rs`; CI step "Check the skip ledger"), a no-op rebuild check, snapshot (`insta`) tests, xfail lists that only shrink (Lua conformance xfail 19 → 5, `8e05c03e` 2026-07-14 to `1a2740b1` 2026-07-20).

What the agent must report (honesty rules): TDD ("Never implement a fix before verifying the test fails"); end-to-end through the real binary, recording "the exact invocation used, a snippet of the observed output … an explicit note that the output was inspected"; "'Tests pass, I did not verify the real render path' is a valid and honest status update" (`AGENTS.md` lines 428–440); snapshot changes must be counted, summarized and listed for the user (lines 47–54); autofix PRs list "Not run" checks; AI-written GitHub comments start "Authored by <model name> 🤖".

What the human reads: no formal reviews on 52 of 53 sampled merged PRs; most merged by their author. Pushing needs explicit approval ("NEVER push to the remote repository without explicit user permission", `AGENTS.md` lines 27–39), so the human's checkpoint is the push, not a review. The human does guard the workflow itself (PRs #1470/#1471 closed).

Planned: `red-main.yml` files one GitHub issue per test failing on `main`, still in dry run ("Flip DRY_RUN to '0' once a week of summaries looks right", `ecf1bec2` 2026-11-24).

### P11 Overwhelm over time

What they do: delegate the routine stream to unattended runs (nightly sweep, 60 autofix PRs in about two weeks), produce digests (weekly summary for Slack, nightly report at `.worktrees/autofix-reports/<date>.md`, gitignored), run periodic audits (in_progress audit July 2026, deferral pass July 2026), build their own tooling (braid, epic-lanes, xtask commands). A second maintainer prunes instructions; an external contributor audits the agent setup (#1469).

Evidence of strain: tracker growth (3,147 strands, 1,063 open), plan growth (226 plans dated 2026-11), the same audit needed again (P1), the one-line status follow-up commits (P1), and the lead's refusal to change the workflow without "a lot of discussion and evaluation". Reports of the nightly sweep are not committed, so how the human reads them is not visible.

### P12 Document sprawl

What they do: one directory (`claude-notes/`) with typed subdirectories (plans, research, designs, instructions, issue-reports); dated filenames; front matter; a rendered website with a plans table (`claude-notes/_quarto.yml`, bd-uk8zgkha, bd-fvcip3t5) and a CI gate that every note parses; an explicit map of "Where project-wide information should live" (`AGENTS.md` lines 218–224: AGENTS.md, plans for decisions and in-progress work, research for findings, code comments, commits + braid); a ban on new handoff files in epic lanes ("no handoff or status files on disk"); a ban on committed render output except under `*-investigation/` (lint `committed-render-output`).

Evidence of sprawl: 3,368 files and ~654k lines in `claude-notes/`; Markdown added per month 36–313, deleted almost never (37 deletions over the whole history, mostly CURRENT.md untracking and repro fixtures) (`git log --diff-filter=A/D -- 'claude-notes/*.md'`). 92 loose top-level files and four abandoned note types (session-logs, workflows, investigations, architecture). Making the notes render cost a long campaign: dozens of commits of escape passes, including "per-file Haiku fixes, reviewed" batches (`8de4c409`, `7aa533f1`, `1a756cee` 2026-10-07) and descriptions generated "for the remaining 792 plans" (`1d67bd67` 2026-10-09). `writing-notes.md` (166 lines, 20 commits) now has 13 numbered qmd pitfalls agents must avoid in notes.

### Other: tracker migrations

The tracker changed storage three times while keeping ids: beads with a `k-` prefix in the Kyoto repository (commits like `06861297` 2025-10-19 "closed k-49, k-55"), git-committed `.beads/issues.jsonl` (`416f48a5` 2025-12-05 "sync beads jsonl file since it's now safe to do so"), beads_rust (`d0b8229c` 2026-01-31 "attempt to migrate from bd to br", no body), braid (`bfab083a` 2026-06-08): "Every existing bd-XXXX id was preserved via 'braid import' … so the 412 distinct ids referenced across the source tree stay valid with no edits … 1145 strands, 1053 dependencies". The reason given for braid: no git-committed JSONL, "any number of agents/worktrees/machines edit in parallel and the CRDT resolves conflicts" (`claude-notes/plans/2026-06-08-braid-migration.md`). braid is the lead's own tool (`~/rooms/room-1/braid`; GitHub `cscheid/braid`, "An automerge-centric issue tracker for LLM agents"). Cost: a migration plan, skill and xtask rewrites, and stale "beads" vocabulary still in instructions six months later (P8).

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis

Found, partly, and per feature area rather than for the whole product.

- The high-level wish is written down as a rule, not a list of features: be compatible with Quarto 1 "including its documented quirks", diverging only through two named levers (strict diagnostics; explicit declaration) (`q1-feature-porting.md` @ d7626915). For a few contracts the wish is a normative design document (path resolution, pipeline phases, document profile).
- Investigation against the wish: for each area, agents produce an inventory of Quarto 1 behaviour (implementation, docs, tests) and of Q2's current state, then a table with one row per gap or divergence, a disposition and a strand. Examples:
  - `claude-notes/research/2026-07-13-lua-api-mismatch-catalog.md`: 12 root-cause rows, each with evidence (xfail counts from two conformance harnesses), disposition ("Match Pandoc" or "Deliberate divergence candidate") and a strand id, followed by a dated "Progress log" ("bd-0xghpvij closed … Differential xfail 6 → 5").
  - The project-profiles plan's "divergence table (deliberate)" and "Decisions locked".
  - Inventories for LaTeX/PDF, Typst/EPUB, the Quarto 1 VS Code extension, SCSS rules, filters, engine CLI (for example `claude-notes/research/2026-09-23-latex-pdf-pandoc-q1-inventory.md`, `2026-07-21-quarto-rules-scss-inventory.md`, `2026-07-09-q1-filter-catalog.md`, `2026-11-18-q1-vscode-extension-inventory.md`).
- Checklists that show where things stand: the strand per row plus the plan checklist; for test-backed areas, an xfail list whose length is the remaining gap; for epics, the generated `status.md`.
- How well it worked: where a test harness backs the table (Lua API conformance, smoke corpora, golden files), the number is trustworthy and shrinks visibly. Where status is a hand-edited field (plan `status:`, strand `in_progress`), it decays (P1). There is no single page across areas; a reader must know which research note governs an area. The general plan listing does not show status.
- Over time: the per-area inventory practice started with the Kyoto analysis notes (2025-10, e.g. `lsp-feature-catalog.md`), became a formal process in August 2026 (`feature-porting.md`, `q1-feature-porting.md`, both 2026-08), and moved toward machine-derived status in late 2026 (epic-lanes, xfail ledgers, skip ledger). The outside proposal to make braid the single status holder and archive plans when their strand closes (#1469, suggestion 6) is open and undecided.

## Instruction files in detail

Size over time (lines; `git show <c>:CLAUDE.md | wc -l` for every commit touching the file, then AGENTS.md):

| Date | Commit | File | Lines | Event |
|---|---|---|---|---|
| 2025-09-12 | `84ca84de` | CLAUDE.md | 3 | pointer to `crates/quarto-markdown-pandoc/CLAUDE.md` |
| 2025-10-16 | `95ea2a81` | CLAUDE.md | 32 | TDD block, general instructions |
| 2025-10-16 | `3faab110` | CLAUDE.md | 122 | crate content pulled up |
| 2025-12-04 | `93c8d7a9` | CLAUDE.md | 170 | workspace unification |
| 2026-01-20 | `8b051338` | CLAUDE.md | 298 | "attempt to use checkable TODOs in plans from winston's suggestion" (+43) |
| 2026-01-31 | `d0b8229c` | CLAUDE.md | 363 | bd → br |
| 2026-02-06 | `87336aa1` | CLAUDE.md | 421 | |
| 2026-04-20 | `4d4cfd7f` | CLAUDE.md | 432 → 452 | end-to-end verification rule after a test/CLI drift bug |
| 2026-04-20 | `c4b8429c` | CLAUDE.md | 452 → 495 | "guidance on memory vs. repo for project facts" |
| 2026-06-08 | `bfab083a` | CLAUDE.md | 580 | br → braid |
| 2026-08-09 | `8d85fb40` | CLAUDE.md | 664 | |
| 2026-09-19 | `21c23b44` | CLAUDE.md | 723 | peak |
| 2026-09-21 | `a9078562` | AGENTS.md | 723 | rename; CLAUDE.md deleted |
| 2026-09-25 | `cb5c1d64`, `4142cf53` | AGENTS.md | 677 → 695 | prune backstory; condense lint list |
| 2026-10-13 | `8c45e04c` | AGENTS.md | 728 | WASM embed section |
| 2026-11-24 | `01f441b1` | AGENTS.md | 785 | |
| 2026-12-07 | `5f8e5c07` | AGENTS.md | 786 | plan status in the PR |

- 83 commits touched CLAUDE.md and 26 touched AGENTS.md (108 distinct; the rename commit touches both). 80 of 108 are by cscheid; 54 of 108 carry a Claude trailer.
- Structure at HEAD: bold all-caps sections first (ACTIVE PLAN after compaction, TERMINAL RESET, TDD, GIT PUSH POLICY, WORK TRACKING with a braid quick reference and the snapshot policy, memory policy), then workspace structure, architecture invariants with incident citations, hub-client changelog workflow, testing and end-to-end verification, four "Same trap" embed-rebuild sections, release pointer, verify/CI mirror rule, lint rules, coding pointer, debugging, profiling, hooks, general instructions (including "Always create a plan" and "IF YOU EVER FIND YOURSELF WANTING TO WRITE A HACKY SOLUTION … STOP AND ASK THE USER"), external-sources policy.
- Layering and what moved out: lint details moved to lint module doc comments (`4142cf53`); release procedure to `claude-notes/instructions/release-runbook.md` (618 lines, 28 commits); notes syntax to `writing-notes.md`; worktree mechanics to `.claude/rules/worktrees.md` (21 lines on 2026-04-17, 244 at HEAD); testing to `instructions/testing.md` (5 lines in 2025-10, 329 at HEAD). Pointers keep these mandatory ("**CRITICAL**: If you'll be writing tests, read …").
- Internal contradiction kept: "For simple tasks (single file changes, bug fixes), the TodoWrite tool is sufficient" (line 107) versus "Always create a plan" (line 735), noted in #1469.
- Not kept small: always-on load of about 75 KB; trimming proposals from outside were closed (P4).

## What the human reads and what is trusted

- Read: push requests (every push needs approval in interactive mode); snapshot change summaries; PR descriptions for autofix and lane work (Inferred: the merger reads the body; there are no review records); `CLAUDE.local.md` task context; decisions brought by agents as structured questions during Phase 1 of a port; nightly reports (not committed); weekly summary drafts before posting to Slack.
- Trusted without reading: diffs of merged PRs (52 of 53 sampled had no formal review; PR #1486 at +143,852 lines had none); plan checklists (agents tick them; the epic protocol says to re-verify "against what was done, not against stale checkmarks"); strand status.
- Trust is placed in gates (CI, lints, skip ledger, xfail lists, goldens, smoke corpora), in the TDD and end-to-end rules, and in reporting honesty ("say so explicitly rather than claiming success based on unit tests alone").
- Workflow changes are the one thing the lead insists on reading and deciding himself (#1470, #1471).

## How practices changed over time

- 2025-03 to 2025-09: parser repository; crate-level CLAUDE.md (2025-07-23); root CLAUDE.md is a 3-line pointer (2025-09-12).
- 2025-10-18: Kyoto exploration notes imported (`c4cda1c1`); `claude-notes/plans/` and session logs start; beads with `k-` ids.
- 2025-10-26: `instructions/coding.md`, `testing.md`; TODO audit (`claude-notes/TODO-AUDIT-2025-10-26.md`).
- 2025-11: workflows notes (corpus validation, error-code audit); research directory.
- 2025-12-05: beads JSONL committed to git; 2025-12-31 `instructions/review.md` pre-commit checklist.
- 2026-01-04: Claude Code hooks (cargo fmt; PreCompact reminder). 2026-01-10: hub-client changelog two-commit rule. 2026-01-20: checklists in plans.
- 2026-01-31: beads → beads_rust.
- 2026-03-20: CONTRIBUTING.md, `.claude/rules/` start (cderv).
- 2026-04-20: end-to-end verification rule; memory-versus-repo policy.
- 2026-05: triage and investigate-beads skills, `issue-reports/`, architecture diagrams (one-off).
- 2026-06-08: beads_rust → braid; `.beads/` frozen.
- 2026-07-27: in_progress audit; 2026-07-27/29 deferral pass.
- 2026-08: feature-porting process documents; path resolution contract and rule.
- 2026-09-21: CLAUDE.md → AGENTS.md (and crate files). 2026-09-24 to 10-09: claude-notes rendered as a q2 website, CI gate, plan front matter with status, plans listing. 2026-09-25: first pruning of AGENTS.md.
- 2026-10: more lints (vendored registry, committed render output, config path base).
- 2026-11-18: epic lanes (TeX epic helper `scripts/tex-epic.py`, still in the tree beside the generalized script); 2026-11-24: nightly autofix workflow and red-main filer (dry run); 2026-11-30: skip ledger.
- 2026-12-04: outside proposal to slim AGENTS.md closed; 2026-12-05: `epic-lanes.py` generalized; 2026-12-07: "close plans in the PR" rule.

## Tried and abandoned

- Session logs (`claude-notes/session-logs/`, 17 files, all from 2025-10-08 to 10-18, added `c4cda1c1`): none added since; replaced by plans plus commit messages and braid comments. Reason not stated. Inferred: plans carry the same context and are tied to strands.
- Markdown workflow write-ups (`claude-notes/workflows/`, 5 files, 2025-11-23 to 2026-02-06): replaced by skills (`.claude/skills/`, from 2026-05). Inferred from the overlap (e.g. `dependency-upgrade-workflow.md` versus the `upgrade-cargo-deps` skill).
- `investigations/` (27 files, last 2026-03-16): replaced by `issue-reports/<N>/` (triage skill) and `plans/<slug>-investigation/` folders.
- beads (bd), git-committed JSONL: dropped 2026-01-31 for beads_rust, then 2026-06-08 for braid; `.beads/` kept as a frozen archive. Stated reason: CRDT sync instead of committing JSONL and merging (migration plan). The git snapshot survives only as a one-directional backup.
- `**Status:**` / `**Beads:**` header lines in plans: replaced by YAML front matter on 2026-10-09 (`8d364377` "status/braid front matter instead of **Status:**/**Beads:** lines").
- `CLAUDE.md` as the instruction file name: replaced by `AGENTS.md` 2026-09-21 because "Claude Code now reads AGENTS.md like other agents" (`a9078562`).
- Root `CURRENT.md` symlink committed: untracked twice (`e857206e` 2026-06-11, `62087c4a` 2026-06-14 "honor .gitignore again"); still used locally and named first in `AGENTS.md`.
- Superpowers subagent-driven-development reports (`.superpowers/sdd/`, 12 files) were committed in two commits by one contributor (`171aef17` 2026-06-30, `8b97c8c6` 2026-07-01) and never again. Inferred: an experiment with that plugin that did not spread.
- Architecture diagrams (`claude-notes/architecture/`, 2026-05-25): never updated; stale (P5).
- Workspace-wide tests as a pre-push requirement: downgraded to a recommendation (`2c790c1e` 2026-10-08), "with CI as the backstop".

## Claims versus evidence

- Author says (AGENTS.md): "We use **braid** for issue tracking instead of Markdown TODOs." Partly backed: braid holds 3,147 strands, but plans also carry checklists and status (1,139 plans with checklists), so status lives in two places (#1469 says the same).
- Author says: "The skein … is the **single source of truth**" and the snapshot is "backup-only". Backed by the design (README in `.braid/`); consequence: the repository alone cannot show current tracker state (snapshot lags; strand for #1489 missing).
- Author says (writing-notes.md): `status:` is one of seven values; "Set `status: done` in the PR that completes the plan." Not backed yet: 636 plans without status, 89+ out-of-vocabulary values, shipped plans still `draft`.
- Author says (`4142cf53`): the condensed lint list "now covers all eight rules". At HEAD 13 lint modules exist and at least two rules (`unledgered-skip`, `tex-pin`) are not in AGENTS.md.
- Author says (AGENTS.md): "Windows is not in CI." Contradicted in part by the `windows-clippy` job (since 2026-10-23).
- Author says (`a9078562`): stale "see CLAUDE.md" references swept in 27 files. Backed for code and skills; live instruction files under `claude-notes/instructions/` still say CLAUDE.md (deliberately left, per the commit body).
- Author says (README): "we expect a full official release by January 2027." Not checkable from the repository; releases are at v2.0.50 with nightlies.
- Scouting lead: "about 3,147 strands" and "about 2,276 plan files". Confirmed: 3,147 lines in `.braid/snapshot.jsonl`; 2,276 files under `claude-notes/plans/` (1,446 of them top-level plan `.md` files; the rest are epic sub-plans, investigation folders and fixtures). Strands that mention a plan path: 1,683 of 3,147; plans that name a strand in front matter: 626 of 1,446.
- Beads method reader: "1,147 records … 38 in_progress … 344 discovered-from". Confirmed on the frozen export.

## Costs, limits, and what does not transfer

- Costs visible in the repository: a 786-line always-on instruction file plus ~25 KB of unscoped rules; a notes corpus of ~654k lines that needed a multi-week campaign to render; 401 changelog commits under a two-commit rule; one-line status commits per merged plan; periodic audits of tracker state; three tracker migrations; maintenance of custom tooling (braid, epic-lanes 1,499 lines, 13 lints, nightly workflow scripts).
- Suits: a small, senior team on a rewrite with an external oracle (Quarto 1, Pandoc) that can be inventoried and tested against, a lead willing to build tools, and work that splits into many small, testable fixes plus a few big epics. The "compatibility target + two levers" framing gives agents a decidable rule for most product questions.
- Does not transfer well: projects without an oracle (the per-area gap tables depend on Quarto 1 sources, docs and tests); teams that need formal review records; settings where the human cannot run parallel rooms or unattended nightly runs on their own machine (the sweep keeps a laptop awake with `caffeinate`); anyone unwilling to maintain a custom tracker. Hand-edited status fields did not hold at this scale even with rules; only git-derived status (epic-lanes) and test-derived counts (xfail lists) stayed true.

## Notable excerpts

- "Profiles are **read-only** — any feature that needs state not yet in the profile should move its producer earlier in the pipeline and add a field (with a `profile_version` bump), not back-patch." (`AGENTS.md` @ d7626915 line 381)
- "Path resolution is a bug *class* — check the contract, not just the reported key." (`AGENTS.md` @ d7626915 line 391)
- "If you cannot test a feature end-to-end … **say so explicitly** rather than claiming success based on unit tests alone. 'Tests pass, I did not verify the real render path' is a valid and honest status update." (`AGENTS.md` @ d7626915 line 440)
- "Phase 1 exists to decide — with the user — where each feature lands on that line. Phase 2 executes those decisions without re-litigating them." (`claude-notes/instructions/feature-porting.md` @ d7626915)
- "The user has pre-approved this work: once the scope gate passes, do **not** stop to ask for permission at each step. That pre-approval is the risk this skill's name advertises, so the scope gate is the one place to be strict. When in doubt, fail the gate." (`.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915)
- "a plan is DONE when its file on the integration branch says `status: done`; a plan is CLAIMED when its branch `<branch_prefix><id>` exists (creating a branch is atomic …)" (`scripts/epic-lanes.py` @ d7626915)
- "Always: no pushes (Gordon pushes); no subagents; no handoff or status files on disk; no `git stash` …" (TeX epic `worker-protocol.md` @ d7626915)
- "Agents flipped plan front matter to `status: done` only after the PR merged, so most merges grew a follow-up commit touching one line of the plan (a dozen such commits on main in November 2026 alone)." (`5f8e5c07` 2026-12-07)
- "The working hypothesis (from Carlos) is that essentially none of them represent live work — they were left `in_progress` when a session ended and never transitioned." (`claude-notes/plans/2026-07-27-in-progress-strand-audit.md`)
- "I seriously do not consider this to be low risk. Sorry, but I'm not going to merge a huge change to our workflow like this without a lot of discussion and evaluation first." (cscheid on https://github.com/quarto-dev/q2/pull/1470)

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| One plan file per unit of work, dated, with checklist | P1, P6, P9 | 2025-10-18 (checklists 2026-01-20) | in use, 1,446 plans | `AGENTS.md` l.69–107; `8b051338` |
| Plan front matter `status:` + `braid.strand`, rendered listing | P1, P12 | 2026-10-09 | in use, poorly kept | `writing-notes.md`; `8d364377`; plan front-matter scan |
| Close the plan's status in the same PR | P1 | 2026-12-07 | new | `5f8e5c07` |
| CRDT tracker (braid) with one-way committed snapshot | P1, P3, P9 | 2026-06-08 | in use | `bfab083a`; `.braid/README.md` |
| beads / beads_rust with committed JSONL | P1, P3 | 2025-12-05 | abandoned (frozen) | `416f48a5`; `d0b8229c`; `.beads/README.md` |
| `discovered-from` links for found work | P3 | 2025 | in use (1,296 strands) | snapshot; autofix SKILL |
| Deferred/out-of-scope section filed as strands | P3 | 2026-08 | in use | profiles plan; 405 plans |
| Periodic tracker audit (in_progress, deferral pass) | P1, P3, P11 | 2026-07-27 | one-off; problem recurred | `520c4ff0` |
| Bug class → contract + AGENTS rule + lint | P2, P5, P8 | 2026-08-19 | in use | `9b6f89f3`; `e82e3180` |
| Custom xtask lints with doc-comment specs | P2, P8, P10 | 2025-11 | in use (13) | `crates/xtask/src/lint/` |
| Normative design contracts in `designs/` | P5, P6 | 2025-10-27 | in use (28) | `path-resolution-model.md` |
| Two-phase feature porting (decide, then execute) | P6, P7, P9 | 2026-08-10 | in use | `feature-porting.md`; PR #492 |
| Compatibility target with two allowed levers | P7 | 2026-07-31 | in use | `q1-feature-porting.md` |
| Per-area inventory → disposition table → strands → progress log | P7, P1 | 2025-10 (formal 2026-07) | in use | `lua-api-mismatch-catalog.md` |
| Xfail / divergence registries that only shrink | P1, P6, P10 | 2026-07-14 | in use | `crates/pampa/tests/lua-conformance/` |
| Skip ledger (no silent test skips) | P10 | 2026-11-30 | new | `unledgered_skip.rs`; skip-ledger allowlist |
| TDD + end-to-end evidence + snapshot reporting rules | P10, P2 | 2025-10 / 2026-04-20 | in use | `AGENTS.md` l.47–54, 247–260, 428–440 |
| Push only with human approval | P10 | 2025 | in use | `AGENTS.md` l.27–39 |
| Nightly autofix with scope gate, markers, repair limit | P9, P10, P11 | 2026-11-24 | in use (58/60 merged) | nightly-issue-sweep and autofix SKILLs |
| Epic lanes: claim by branch, hot-file chains, generated status | P1, P9 | 2026-11-18 | new, 3 epics | `scripts/epic-lanes.py`; worker protocols |
| Rooms / worktrees / `switch-task` with CLAUDE.local.md context | P9, P11 | 2026-04 | in use | `.claude/rules/worktrees.md` |
| CURRENT.md symlink + PreCompact echo | P9 | 2026-01-04 | in use, weak | `.claude/settings.json` |
| Memory policy: project facts go in the repo | P6, P12 | 2026-04-20 | in use | `AGENTS.md` l.204–245; `c4b8429c` |
| claude-notes as a rendered website with strict CI | P12, P8 | 2026-09-24 | in use | `c023ca89`; `c00c577d` |
| Weekly summary skill for Slack | P11, P1 | 2026-11-03 | in use | weekly-summary SKILL |
| Red-main issue filer | P2, P10 | 2026-11-24 | dry run | `red-main.yml` |
| Pruning AGENTS.md by moving detail to lint docs and runbooks | P4 | 2026-09-25 | occasional; external large trim refused | `cb5c1d64`; `4142cf53`; PR #1471 |
| Session logs | P11 | 2025-10 | abandoned | `claude-notes/session-logs/` |
| Markdown workflow docs | P4 | 2025-11 | abandoned (skills) | `claude-notes/workflows/` |

## Open questions and thin evidence

- Review outside GitHub: the sample shows almost no formal reviews, but the team may review in Slack or pairing; not visible in the repository.
- The live braid skein is not visible; all tracker numbers come from the snapshot of 2026-12-06, which the project itself calls a lagging photograph. Ages assume `updated_at` was not reset by the import on 2026-06-08 (no in_progress strand is older than 180 days, which may be an import artefact).
- Who writes which plans: plans are committed by humans' identities; the share written by agents is inferred from trailers and content, not measured.
- Nightly sweep reports and `CLAUDE.local.md` are gitignored; how the human consumes them is unknown.
- Epic lanes are two weeks old at HEAD; whether the derived status holds over months is untested.
- 2025 authorship: few trailers; whether early parser work was model-written cannot be told from git.
- Whether `defer_until` (2 strands) or any scheduled review of deferred strands is used: no evidence.
