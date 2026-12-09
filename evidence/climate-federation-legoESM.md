# climate-federation/legoESM
A differentiable Earth System Model (atmosphere, ocean, land, sea ice, lakes, coupler) written in JAX, built in nine months by two scientists steering Claude, Codex and GLM. It has about 24,700 commits and 2,355 pull requests.

## Studied
- URL: https://github.com/climate-federation/legoESM
- HEAD studied: `785d4851f0` (2026-12-08 22:07 -0800, "Merge pull request #2730 from climate-federation/feat/esoteric-diagnostics").
- Clone: partial (`--filter=blob:limit=300k --no-checkout`), because the repository is 646,052 KB (`gh-axi api repos/climate-federation/legoESM --jq .size`). Files were read with `git show HEAD:<path>`. Date of study: 2026-12-09.
- Sources:
  - Full git history: authors, trailers, file histories, deleted files, renames, and commit vocabulary.
  - Bulk metadata for all 478 issues and all 2,355 pull requests, from `gh-axi api .../issues` and `.../pulls --paginate --full`. Fields: number, state, author, dates, labels, comment count, body length, head branch, title.
  - Issues read in full: #1455 (body plus its last 8 comments), #1699 (all comments), #2779, #2778, #2380, #2827.
  - Pull requests read in full: #1636, #2032 (head of body), #2796, #2222.
  - Review state of 30 merged PRs, sampled as every 75th merged PR across the whole number range (#227 to #2817).
  - Two rulesets, workflow run counts, and the release list.
- Gaps: comments on issues other than #1455 and #1699 were not read. Commit messages were read for a targeted sample of about 60 commits, not exhaustively.

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 12,990 tracked files at HEAD. Python lines: 713,775 in `packages/`, 1,046,563 in `tests/`, 827,307 in `scripts/`. Markdown: 923,690 lines in 2,481 `.md` files. Total commits 24,657. | `git ls-tree -r --name-only HEAD \| wc -l`; `git grep -I -c '' HEAD -- 'packages/*.py'` (and the same for the other paths); `git rev-list --count HEAD` |
| Long-lived | First commit 2026-02-28 ("Initial commit"); last 2026-12-08. Active in 11 calendar months and on 283 distinct days. Commits per month: Mar 285, Apr 640, May 2932, Jun 2838, Jul 2606, Aug 2646, Sep 4496, Oct 5791, Nov 2344, Dec (to the 8th) 77. Average 87 commits per active day; busiest day 427 (2026-09-26). | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `... --date=short \| sort \| uniq -c` |
| Mostly model-written | 18,582 of 22,201 non-merge commits (83.7%) carry a `Co-Authored-By:` trailer naming Claude. By month: Mar 17%, Apr 80%, May 81%, Jun 98%, Jul 97%, Aug 65%, Sep 86%, Oct 82%, Nov 87%. Trailer models: Claude Fable 5.1 (4,169), Opus 5.5 (4,130), Opus 5 (3,048), Opus 4.7 1M (2,995), Opus 4.8 1M (2,570), Fable 5 (2,212), and others. 14,148 `Claude-Session:` trailers; 469 "Generated with" footers; 407 `Co-Authored-By: Happy`; 15 Codex trailers. Codex and GLM are mainly reviewers ("codex" appears in 5,389 commit messages, "GLM" in 1,945). Issue bodies are agent-written too: 26 of the latest 34 issues mention Claude Code, codex or GLM. | awk over `git log --no-merges --format='%H%x00%B%x01'`; `gh-axi api issues --jq test(...)` |
| One person or tiny team | Two people dominate. Pierre Gentine (`gentine`), across several identities: 14,253 commits (57.8%). Dhruv Balwada: 9,173 (37.2%). Alex Connolly 758; about 25 others have 1 to 104 commits each. Pull requests: `gentine` opened 2,041 of 2,355 and merges almost all of them. 20 commits are authored as "Claude" and 7 as "Codex". | `git shortlog -sn HEAD`; prs.tsv, column 3 |

Verdict: all four criteria are met. The repository is large, has nine months of high-rate activity, is overwhelmingly model-written (84% of commits carry trailers, and the trailer-free March commits probably understate it), and is run by two people with a long tail of occasional collaborators.

Scout notes versus my measurements: 24,657 commits and 646 MB confirmed. The scout counted "18,795 co-authored-by: claude"; I count 18,582 non-merge commits with a Claude trailer, and the raw trailer-line count is higher because some commits carry several trailers. The scout's 9,255 + 2,201 + 2,103 + 262 for gentine fits my identity-merged 14,253. The scout called `project_status.md` a project status file. It is in fact an auto-generated run-status table for experiment templates only (see below).

## What the project is
- Author says (`README.md` at HEAD, lines 1–11): "a fully differentiable Earth System Model spanning weather to climate timescales. Built from scratch in JAX, it couples atmosphere, ocean, land, sea ice, lakes and a tile-based surface coupler … Dynamical cores, physics schemes, grids, vertical coordinates and time integrators are swappable bricks, hence the 'lego'." The code layout backs this.
- Layout: a uv workspace of nine members under `packages/<member>/legoesm/<subpkg>/`: atmosphere, core, coupler, ice, land, ml, ocean, tools, and others (`FEDERATION.md`). Layering is enforced by four import-linter contracts in `pyproject.toml`. `src/legoesm/` holds only the CLI, config, factory and `supported_matrix.py`.
- Other top-level parts:
  - `scripts/` (4,471 files) in buckets `run/ matrix/ bench/ plot/ validate/ data/ experiment/ cluster/ tmp/`. It includes 1,085 `.sbatch` cluster jobs.
  - `tests/` (4,186 files).
  - `docs/` (2,273 files; 1,825 of them under `docs/ocean/fidelity/`).
  - `.physics-validator/` (322 review-packet files).
  - `evaluations/` (WeatherBench and AMIP scoring).
- Science method: much of the work is "oracle fidelity". Reference Fortran models (NEMO 5.0.2, FV3, CAM6, WRF, IFS, E3SM, MOM6) are ported term by term and compared against dumped intermediates of the reference runs. Bars are often exact ("bit-for-bit", "0 ULP"). Examples: PR titles #1980 "Shallow-water double gyre: legoESM on GPU matches NEMO bit-for-bit" and #2459 "SI3: full sea-ice step (O17) exact to NEMO".
- Releases: tags `v1.0.0`, `v1.0.1` and `final_v1`. `CHANGELOG.md` dates 1.0.0 to 2026-10-01 and 1.0.1 to 2026-10-16. GitHub shows one release (`land-carbon-ic-v1`).

## The management surface
| Artefact | Path | Purpose | Size (HEAD) | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Main rulebook | `CLAUDE.md` | House rules: 5 numbered RULEs, "ABSOLUTE RULE — no unasked choices", gates table, epistemic and attribution gates, layout, naming, response style | 1,254 lines / 111,753 bytes; 86 commits | 2026-03-26 (`780c9c601b`, 84 lines) | 2026-11-08 | gentine with Claude (77 of 86 commits), Balwada 8 (4 of them merges), Pacal 1 | Yes. Grows with every failure. |
| Agent orientation | `AGENTS.md` | "short version plus the map" for any agent; the DINO/NEMO campaign is the "active campaign" | 108 lines; 1 commit | 2026-08-27 (`24be4d763c`, Balwada) | 2026-08-27 | Balwada with Claude | No. Frozen, and stale (see P8). |
| Ralph loop (frankbria/ralph-claude-code) | `.ralphrc`, `.ralph/PROMPT.md`, `.ralph/AGENT.md`, `.ralph/fix_plan.md` | Autonomous loop configuration, prompt, build notes, task queue | 72 / 59 / 27 / 632 lines | 2026-04-02 (`f2e63dd7d4`, "Cubed-sphere correction with Ralph Loop") | `.ralphrc` 2026-07-29; `fix_plan.md` 2026-07-30 (17 commits) | gentine (enable), Balwada (DINO run) | Dormant since 2026-07-30. `PROMPT.md` and `AGENT.md` are the unedited `ralph enable` templates. |
| Ralph plugin state (Claude official ralph-loop) | `.claude/ralph-loop.local.md` | Live loop prompt with completion promise "DONE" | — (deleted) | 2026-04-08 (`9a9180f4b3` "Ralf loop") | deleted 2026-04-16 (`0a7d63f777`) | gentine | Plugin disabled 2026-06-12 (`b92419d15d`) |
| Ralph task specs | `.claude/ralph_dino_fidelity_to_bar_task.md`, `ralph_nemo_term_correlation_task.md`, `ralph_internal_tide_staircase_task.md`, `ralph_s5_dissipation_findings.md`; `docs/dev-notes/planning/*_ralph.md` (3) | One spec per loop campaign: goal, method, FALSIFIED list, stopping rule, escalations, human decisions | 321 / 342 / 100 / 174; 446 / 135 / 615 | 2026-06-15 to 2026-07-28 | 2026-07-30 (one updated 2026-10-01) | Balwada, gentine | Frozen once each campaign ended |
| Subagent definitions | `.claude/agents/*.md` (13) | dycore-expert, physics-validator, slopbuster, test-* agents, validate-matrix, guardrail-runner, ocean-model-expert | 83 to 995 lines each | 2026-03-25 | Mostly 2026-06/07; test-scalability 2026-10-02 | gentine | Mostly frozen since July |
| Skill | `.claude/skills/oracle-fidelity/SKILL.md` | Rules 0 to 12 for term-by-term oracle matching, "each earned by a failure" | 369 lines; 8 commits (192 → 369) | 2026-07-26 | 2026-09-06 | Balwada | Frozen since September |
| Hooks | `.claude/hooks/check_banned_literals.py` (PreToolUse), `require_review_artifact.py` (Stop); wired in `.claude/settings.json` | Block banned physical-constant literals; once per session, remind about Codex review of uncommitted numerics | 118 / 141 lines | 2026-06-09 (`25f4408a45`) | 2026-07-23 / 2026-08-21 | gentine | Yes |
| Plugins | `.claude/settings.json` `enabledPlugins` | codex, ponytail ("laziest working solution"), caveman (terse register), superpowers; ralph-loop set to false | 63 lines; 9 commits | 2026-03-20 | 2026-09-26 | gentine | Yes |
| Review artefacts | `.claude/reviews/iter127…154.patch` (12) | Codex review patches from the May FV3 loop | — | 2026-05-07 | 2026-05-07 | loop | Abandoned |
| Physics review packets | `.physics-validator/<topic>/{inventory,static,packet-N,review-N,verdict-N}` | Evidence trail of the `physics-validator` subagent's Codex-adversarial iterations | 322 files, 21 topic dirs | 2026-05-02 | 2026-11 | agents | Sporadic (Jul 36 commits, Aug 15, then 1 to 4 per month) |
| Slopbuster | `.slopbuster.yaml`, `.claude/agents/slopbuster.md`, `slopbuster[bot]` reviews | AI-slop / dead-code audit | 29 / 282 lines | 2026-03-15 | 2026-03-15 / 2026-07-09 | gentine | Abandoned. Mentioned in commits Mar–Jun only (13/19/25/20 per month), none after June. |
| Template status | `project_status.md` | "Auto-generated by `scripts/experiment/validate_templates.py --write-status`": maturity and validity of 33 experiment templates | 43 lines; 7 commits | 2026-06-04 (`e4de2dd679`) | 2026-12-04 (`0a2ff6b2a4`) | generator, run by agents | Regenerated only occasionally (gap 2026-06-04 → 2026-10-12) |
| Campaign gate | `scripts/validate/ocean_fidelity/dino_1226/fidelity_bar_gate.py` | Machine verdict AT BAR / DEBT / UNMEASURED / WAIVED per NEMO term; "never relax BAR_*" | 4,093 lines; 84 commits | 2026-07-27 (`a8b10ca4d4`) | 2026-08-28 | Balwada with Claude | Frozen after the DINO campaign closed |
| Campaign status board / synthesis / debt queue / state digest | `docs/ocean/fidelity/dino_1226_status_board.md`, `dino_campaign_synthesis.md`, `dino_outstanding_fidelity_debt.md`, `dino_1226_state.md` | Human-readable board (FIXED / IN PROGRESS / TO FIX); one-document synthesis; ranked queue; "one file for agent briefs to point at" | 184 / 900 / 392 / 1,804 lines | 2026-07-27 to 2026-08-26 | 2026-08-21 / 2026-08-30 / 2026-10-02 / 2026-10-31 | Balwada with Claude | Frozen after September |
| Pre-registrations and receipts | `docs/ocean/fidelity/PREREG_*.md` (637 at the top level), `*receipt*` (641 names) | Number to be produced plus CONFIRM/REFUTE criteria written before a run; receipts afterwards | 1,825 files under `docs/ocean/fidelity/` | 2026-08 | 2026-11 | Balwada loop | In use for the ocean lane |
| Citation gate | `scripts/validate/ocean_fidelity/testcases/nemo_testcase_receipt_citation_gate.py` plus `..._reanchor.py`; 24 `test_*_receipt_citations.py` | Checks that `file:line` citations in receipts still point at the cited text | — | about 2026-09-05 (`116cfdedfa` "the citation gate was shift-blind") | 2026-11 | Balwada loop | In use; 356 "re-anchor" commits |
| Living tracker issues | #1226 → #1455 → #1699 (DINO/NEMO); #2380, #2474 | GitHub issue as checklist and evidence ledger | #1455: 74 comments | 2026-07-19 | #1699 closed 2026-09-14 | Balwada's agents, gentine's agents | Replaced by per-defect issues |
| Shrink-only CI ratchets | `tests/test_no_hardcoded_constants.py`, `test_dispatch_hardening.py`, `test_physics_contracts.py` (`CONTRACT_TODO`), `test_no_inline_physics_coeffs.py` + `_inline_coeff_baseline.py`, `test_param_specs.py`, `unit/test_param_bounds_agree.py`, `test_no_private_cross_imports.py` | Encode rules as tests with grow-only or shrink-only baselines | e.g. `CONTRACT_TODO` 81 → 3 entries (created 2026-06-09 in `25f4408a45`; 3 on main from 2026-07-03, PR #752); inline-coefficient baseline 613 → 56 lines (Jun 13) | 2026-06-09 onward | 2026-11 | gentine with Claude | Yes (run locally; see CI row) |
| CI | `.github/workflows/ci.yml` (259 lines), `mpi-*.yml`, `release.yml`, `claude.yml`, `claude-code-review.yml` | Lint, import-linter, mypy, unit tests, ratchets; Claude PR review | — | 2026-03-02 to 2026-10-16 | ci.yml 2026-12-04 | gentine | Files maintained, but Actions has not run since 2026-05-27 (945 CI runs and 492 Claude-review runs, latest 2026-05-27). Only GitHub-side Copilot code review and dependency-graph runs appear later. |
| Branch rules | Rulesets "Review to merge into main" (2026-06-12, empty `include`) and "Rule_master" (2026-10-07, default branch, 1 approval, thread resolution) | Require review | — | 2026-06-12 | 2026-10-08 | owners | Configured, but 28 of 30 sampled merged PRs have no GitHub review at all |
| Contributor guide | `CONTRIBUTING.md` | Non-negotiables; "Merging: one at a time, and verify it landed" | 180 lines; 5 commits | 2026-06-01 | 2026-08-10 | gentine | Partly stale ("CI must be green") |
| Changelog | `CHANGELOG.md` | Keep-a-Changelog | 436 lines; 26 commits | 2026-05-22 | 2026-12-08 | gentine | Thin: 26 commits against 2,239 merged PRs |
| Early plan checklist | `NEXT_STEPS.md` → `docs/planning/` → `docs/dev-notes/planning/NEXT_STEPS.md` | 12-task plan with targets | 699 lines; 6 commits | 2026-03-08 (`b44be936a1`) | content frozen 2026-03-09 (`9588770e72` marks all 12 tasks ✅ COMPLETE) | gentine | Abandoned |
| Gap list | `docs/next_implementations.md` | Medium/low-priority missing schemes "tracked as scoped future work" | 66 lines; 1 commit | 2026-07-02 | 2026-07-02 | gentine | Never updated |
| Loop logs | `FV3_3D.md` → `docs/science/specs/FV3_3D.md`; `docs/archive/rrtmgp.iter20…80-backup.md`; `docs/dev-notes/SIMULATION_FULL_CHECK_PROGRESS.md`, `OCEAN_DEVELOPMENT_LOG.md` | Per-iteration investigation logs of autonomous loops | FV3_3D.md 5,354 lines (870 commits) | 2026-05-07 | 2026-10-02 | loops | Archived |
| Doctrine | `docs/architecture/ai_guardrails/domain_architect_vs_syntax_engine.md` | "human dictate logic … AI fill body"; tripwires not proofs | 136 lines | 2026-06-09 | 2026-06-21 | gentine | Frozen |
| Labels and templates | 16 labels (9 GitHub defaults plus `amip`, `ocean`, `scaling`, …); no issue or PR templates | — | 72 of 478 issues labelled | — | — | — | Labels barely used |

## How work flows
- Two lanes, two people. Gentine's commits since 2026-06-01 touch `tests/unit`, `packages/atmosphere`, `scripts/cluster`, `scripts/validate`, `scripts/run` and `packages/{ocean,coupler,core}`. Balwada's touch `scripts/validate` (7,549 file-touches), `docs/ocean` (5,073), `tests/ocean`, `packages/ocean` and `packages/ice`. Counted with `git log --no-merges --author=... --name-only --since=2026-06-01`. Gentine also merges nearly everything: in every one of the 30 sampled merged PRs, `merged_by` is `gentine`, including PRs authored by `dhruvbalwada` and `mmammes`.
- How commits reached main changed over time. First-parent non-merge commits on main, with squash-style "(#N)" counts in brackets:
  - March: 264 (0 squash). Almost everything was pushed directly.
  - April: 181 (26). May: 273 (14).
  - June: 278 (127). July: 220 (207).
  - From August, almost every first-parent non-merge commit is a squash PR (total/squash): Aug 110/110, Sep 42/32, Oct 48/48, Nov 22/22, Dec 12/12.
  - Source: `git log --first-parent --no-merges` plus a grep for `\(#[0-9]+\)$`.
- Work units: an issue or campaign tracker, then an agent session (with Claude-Session trailer), then many small commits on a feature branch (`fix/` 831, `feat/` 471, `perf/` 92, `port/` 64, `fidelity/` 37 head-branch prefixes), then a PR with a long agent-written body (median 2,479 characters, p90 5,619), then a merge by gentine.
- Review happens before the PR, inside the agent session, not on GitHub. Codex and GLM adversarial review is done locally and its verdicts are written into commit and PR bodies (`CLAUDE.md` "DUAL adversarial review is the DEFAULT"). The words "review round" appear in 2,775 commit subjects.
- Loops come in phases, each with its own vocabulary:
  - April: "Ralph iter N".
  - May–June: "FV3_3D iter N" (1,280 commits, 2026-05-07 to 05-13), "simulation_full_check iter", "rrtmgp iter-".
  - Late July: "#1226 …" Ralph DINO loop.
  - September–October: Balwada's "round N" ORCA2 lane, 2,802 commits up to round 354. Commits with "round N" in the subject: 1,145 in September and 1,880 in October.
  - November onward: per-issue fixes with "Votes (author / codex / GLM)".

**Unit 1: issue → fix with voted side decisions → status regenerated (December 2026).**
1. Intent: during a documentation update (PR #2774), the agent found that the Held–Suarez template is refused at run time while `validate_templates` reports 33/33 valid. It filed https://github.com/climate-federation/legoESM/issues/2779 (author `gentine`, body ends "🤖 Generated with Claude Code", with code citations and "Verified on origin/main `101c5afe9c`").
2. Work: commit `0a2ff6b2a4` (2026-12-04) "validate_templates: build recipe atmosphere templates through the run path (#2779)". The validator now builds every template through dycore construction in a child process. Its message records five side decisions as "Votes (author / codex / GLM): … A / A / A", following the 2026-11-03 CLAUDE.md rule. It says "Template content (grid/levels/precision/lane) left to the owner."
3. Status artefact: the same commit regenerated `project_status.md` (now "**31/33 templates valid.**", with the two failures shown as ❌ plus the error text).
4. PR: https://github.com/climate-federation/legoESM/pull/2796. Its body has a `## NEEDS-USER` section listing the owner's options and the agent's recommendation. Checks: "0 passed, 0 failed — this PR has no CI checks configured". No GitHub review. Merged by gentine 2026-12-09.
5. Follow-up: #2779 stays open on purpose ("validator half fixed; template content needs the owner"). The README's Getting-started section now warns "The Held–Suarez template does not run as written on current `main`" (`README.md` HEAD lines 33–41).

**Unit 2: a Ralph loop on a measurable goal (DINO/NEMO ocean fidelity, July–September 2026).**
1. Intent: make the DINO ocean "statistically indistinguishable from NEMO 5.0.2" (`AGENTS.md`). Tracked in https://github.com/climate-federation/legoESM/issues/1226 (opened 2026-07-19).
2. Gate first: `a8b10ca4d4` (2026-07-27) "feat(validate): #1226 machine-enforced fidelity bar gate — 4/38 terms actually at the bar". The docstring says terms "recorded as 'MATCHED'/'FAITHFUL'/'CLOSED'" at 0.99x were moving on, so "This gate removes the judgment call".
3. Loop: `4971e68a41` (2026-07-28) points `.ralph/fix_plan.md` at the task file. `.ralphrc` is edited (`604ee4698c`, 2026-07-29): "REMOVED 2026-07-28: Bash(git push *). An unattended loop making autonomous numerics commits should not be able to reach the shared remote … The human pushes after reviewing", and the timeout goes from 15 to 45 minutes. The fix_plan requires that the gate's `AT BAR n | DEBT n | UNMEASURED n` line be reported "at the START and END of every loop".
4. Human steering lives inside the task file: "HUMAN DECISIONS (2026-07-30)", "ESCALATION 1–3", a "TOKEN ECONOMY" rule ("Subagent lanes are ~95% of this campaign's spend … ONE Sonnet lane per iteration"), and a "Per-row STOPPING RULE" (`.claude/ralph_dino_fidelity_to_bar_task.md` lines 17–37 and 139–175).
5. Close: `abc0aef791` (2026-07-30) "#1226 session close — handoff state, two-null acceptance result, resume conditions". Tracking moved to https://github.com/climate-federation/legoESM/issues/1455, a "living checklist (successor to #1226/#1397)" whose body says "Please do not close while unchecked boxes remain". It got 74 comments and was closed 2026-09-01 with a 15-row box-by-box table: 7 DONE, 7 "STILL-LIVE → #1699", 1 SUPERSEDED. Its wording: "residual work transferred to #1699 rather than erased."
6. Follow-up: #1699 was closed 2026-09-14 by gentine in "a sweep over every open issue, with codex on the code and GLM on the disposition", as an umbrella with "no acceptance criteria". The closing comment says "It is not done" and "Nothing is lost: the child issues stay open".

## Findings by problem

### P1 Cannot tell what is done
- What they do: they turn "done" into a script's exit code and a tally line.
  - The DINO gate prints `AT BAR n | DEBT n | UNMEASURED n`, and the Ralph task defines done as that gate exiting 0 (`.claude/ralph_dino_fidelity_to_bar_task.md` lines 3–9).
  - `project_status.md` is a generated table of template maturity (`run_tested` / `init_only` / `structurally_validated`) and validity.
  - Shrink-only baselines show the remaining debt, for example `CONTRACT_TODO` 81 → 3 modules.
  - `supported_matrix.py` calls itself "the single source of truth for which dynamical core + discretization + grid combinations are genuinely distinct implementations".
  - Living issues carry checkboxes (#1455).
- Evidence the problem existed:
  - The gate's own docstring: "Repeatedly, a term measured at 0.99x was recorded as 'MATCHED'/'FAITHFUL'/'CLOSED' and the campaign moved on" (`fidelity_bar_gate.py` HEAD lines 1–13). Its first run found "4/38 terms actually at the bar" (`a8b10ca4d4`).
  - The early plan `NEXT_STEPS.md` was created 2026-03-08 with 12 tasks, including "Task 12: 10-Year AMIP Run at C48/L40". All 12 were marked "✅ COMPLETE" in one commit the next day (`9588770e72`, 2026-03-09, "Resolved bugs after major integration"; the COMPLETE count goes 0 → 12). Inferred: that completion was premature. At HEAD the README says the Held–Suarez template does not run as written, and issue #2781 (2026-12-04) says "Lat-lon AMIP with run_amip defaults fails".
- Cost: the gate is 4,093 lines with 84 commits. There is no project-wide status view: status is split across 4 campaign docs, 3 living issues, `project_status.md` (templates only) and the gates, all per lane.
- Where it breaks: a status generator can itself be wrong. `validate_templates` reported "33/33 valid" while two templates could not run (#2779). Inside `project_status.md` at HEAD, held_suarez is listed as Maturity `run_tested` and Valid ❌ at the same time: the maturity column is declared by hand, and only the validity column is measured.

### P2 A fix keeps coming back
- What they do: CLAUDE.md RULE 3, "A FIX WHOSE DEFAULT KEEPS THE BUG IS NOT A FIX. IT IS A BUG WITH A KNOB" (CLAUDE.md HEAD lines 170–203). The rule exists because #1394 added `hines_launch_p` and left its default at `0.0` = surface launch: "Every production run since has carried the defect the fix was written to remove". Also:
  - "A retraction lives in the tool, not the commit message … this failure has recurred four times" (`AGENTS.md` HEAD).
  - Non-vacuity rule: every new test must be shown to fail when its fix is reverted.
  - RULE 5 requires three stored tests for every smoothed switch.
- The problem shows clearly in the history:
  - The cubed-sphere edge-artifact saga: Ralph loop `f2e63dd7d4` (2026-04-02, "boundary_fix … eliminates edge artifacts") → "Ralph iter 60" fixes (2026-04-17) → 1,280 "FV3_3D iter" commits in May. The loop log says "Edge artifacts: Asymptotically converging, not eliminated" (`docs/science/specs/FV3_3D.md` HEAD lines 20–30). Then the FV3-native grid phases (July, `6f808d9a2d`). Finally retirement: "User decision: 2026-11-13. FV3 duo is the only supported cubed-sphere atmosphere dynamical core" (`docs/architecture/cube_duo_only_retirement.md`, `e137cbf996`). Commits mentioning edge artifacts or cube imprint: Mar 15, Apr 15, May 94, Jun 13, Jul 4.
  - `fix_plan.md` warns about this pattern: "for THIS term the oracle's choice is STATIC, the OPPOSITE of the three live-ladder fixes already made — do not 'fix' it in the direction that felt right last time". `d2f528e7f0` (2026-07-29) is titled "static-depth-ladder defect, THIRD call site".
  - 103 commits whose subject starts "Revert"; 550 subjects matching revert|regress|again|refix|still|reintroduc; "retract" appears in 529 commit messages (Jul 43, Aug 224, Sep 202, Oct 54).
- Cost: the review churn is large (2,775 "review round" subjects).

### P3 Deferred things vanish
- What they do:
  - Living-issue successions that state what transfers: "#1455 … residual work transferred to #1699 rather than erased", with a disposition table (https://github.com/climate-federation/legoESM/issues/1455).
  - `HUMAN-WAIVED` rows that "stay visible, never deleted" in the gate (`ralph_dino_fidelity_to_bar_task.md` "HUMAN DECISIONS").
  - "Open naming debt" in CLAUDE.md.
  - `dino_outstanding_fidelity_debt.md` (a ranked queue).
  - Shrink-only baselines.
  - RULE 5 asks agents to "Record the gap as a KNOWN DIFFERENCE where the code lives (docstring) and in the PR body".
  - Agent PR bodies have `NEEDS-USER` sections (#2796).
- Where it breaks:
  - #1699, which received seven "STILL-LIVE" rows from #1455, was closed after 13 days as an umbrella without acceptance criteria. The comment says "the child issues stay open". Inferred: the transferred rows (K33 zero bucket, +0.404 W/m² form residual, Rule-8 ladder tracking-worse, restart-start instability, formation vs ventilation, sub-annual output, y60 extension) were rows in an issue body, not child issues, so closing it took them out of any open list. I did not find dedicated open issues for them (titles in issues.tsv searched for K33, restart-start, y60: none).
  - `docs/next_implementations.md` (2026-07-02) says it "tracks the remaining MED / LOW gaps as scoped future work". It has one commit and was never updated.
  - The CLAUDE.md naming debt still quotes "`T_sfc`(368)/`T_surface`(59)" from 2026-05-29 (`782ae65af0`). My count at HEAD over `packages/` and `src/` (`git grep -w -o`) is T_sfc 697 and T_surface 156. The method may differ from theirs, but the debt clearly did not shrink.
  - `docs/land/known_issues_todo.md` was deleted 2026-08-04 (`d253ed9b8e`, subject "Delete docs/land/known_issues_todo.md", no stated reason or successor).

### P4 The instructions keep growing
- What they do: every failure becomes a dated rule with a quoted user directive (64 dates in CLAUDE.md HEAD; 10 lines quoting a "User directive"). They tried shrinking twice, and then moved enforcement into gates.
- Evidence: CLAUDE.md went 84 lines (2026-03-26) → 186 (2026-05-25 shrink) → 233 (07-20) → 497 (07-31) → 1,016 (08-21) → 1,254 (11-08). Most growth was July 25 to August 21 (240 → 1,016) and came from rules written after failures: "after 8 retracted claims" (`772388ea63`), "attribution gates from the 2026-07 failure set" (`aab9be8dc8`), "diagnosis-discipline rules from the OMIP session (~5 wasted arms)" (`c9e90486da`).
- The response-style section alone records the user asking for brevity again and again: "RULE 1 … Eleventh ask", "Twelfth ask" (2026-09-08), "RULE -3 … (2026-08-18, FIFTH callout)", "RULE -2 … (THIRD callout)", "PLAIN LANGUAGE FIRST — the rule that finally worked". It also says: "RULE -2 and RULE 0 below already said this and I still shipped multi-section replies."
- Turning point: PR #1636 / `1b78058860` (2026-08-21), "chore: gates for the rules, not more emphasis on them". Its RULE 2: "Both rules broken in the session that prompted this were ALREADY in this file … adding a MECHANICAL GATE does." It adds a table of 9 gated rules and 5 "honour-system" rules.
- Cost: about 112 KB loaded into every session. Inferred: roughly 28k tokens at 4 bytes per token.
- Where it breaks: rules contradict each other and the file says how to resolve it ("That section disagree with this one → this one win", CLAUDE.md lines 53–54). The PR #1636 body says "`CLAUDE.md` shrank", but its parent has 880 lines / 89,886 bytes and the result has 974 lines / 93,529 bytes.
- Layering to keep the core small: `AGENTS.md` (108 lines, "the short version"), the oracle-fidelity skill, per-campaign Ralph task files, and four memory wiki-links (`[[reuse-the-working-path-dont-rebuild]]` and others) pointing to Claude memory outside the repository.

### P5 Cannot tell which part a change belongs to
- What they do:
  - Federation packages with import-linter contracts. `FEDERATION.md` claims "the four import-linter contracts in `pyproject.toml` hold". Checked: 4 contracts; #2 has an empty `ignore_imports`, #1/#3/#4 have baselines, which matches the corrected text.
  - A per-module `__physics_contract__` (units/signs/conserves/differentiable/reference) gated by `tests/test_physics_contracts.py`.
  - "Lane" vocabulary (MPAS lane, CAM6 lane, lat-lon C-grid lane) in issue titles.
  - CLAUDE.md "Attribution Gates": "PROVE THE PATH EXECUTES before blaming a line … FAILURE: blamed positivity clamps at `model_driver.py:10923` … they live in `_run_per_step` while century run `_run_column`".
  - The fix_plan and oracle-fidelity skill use a method of walking dumped intermediates "in execution order … Find the first stage whose err_norm jumps".
- The problem shows: CLAUDE.md RULE 4 (2026-08-23) came from "a nearest-neighbour-on-the-sphere regridder … written into a data script while the coupler ALREADY had a grid-remap module". The Hidden-choices section cites `use_multilayer_land: false` on MPAS "ran NO land model … Three waves of convection tuning against it."
- The ownership question also shows up between people: #2380, "we are both porting SI3 … our two efforts now overlap in the same files".

### P6 Decisions do not persist
- What they do:
  - Decisions are written into whatever the agent reads next: dated user directives in CLAUDE.md; "Established 2026-07-28 (do NOT re-litigate)" and "FALSIFIED" lists in Ralph task files; "Exonerated (do NOT re-chase)" in #1455.
  - `docs/architecture/cube_duo_only_retirement.md` starts with "User decision: 2026-11-13".
  - Since 2026-11-03, detail decisions go to a GLM + codex + author majority vote, with votes recorded in the commit ("Votes (author / codex / GLM)"). Commits matching `Votes? \(|VOTED|majority`: Jul 1, Sep 3, Oct 9, Nov 281, Dec 16.
- Evidence the problem existed:
  - The "ABSOLUTE RULE — NO UNASKED CHOICES" (2026-08-21) and its "2026-10-16 EXTENSION — NO SIDE IMPLEMENTATION DECISIONS" exist because agents "fill gap in task with plausible decision instead of question. Decision usually defensible — exactly why it go unchallenged."
  - The fix_plan records reversals inside one day: "CORRECTED AGAIN 2026-07-29", "superseded: RESOLVED TO (B)".
- Cost: an end-of-task "ASKED / VOTED / UNASKED" list is required on every task. Commits mentioning UNASKED: Aug 1, Sep 16, Oct 1, Nov 25.
- No ADR directory exists. Decisions are scattered across CLAUDE.md, task files, issue comments and commit bodies.

### P7 The product drifts from the intent
- What they do: intent is expressed as an external oracle plus an exact bar, which is unusually checkable. Examples: "match NEMO 5.0.2 bit for bit"; the fidelity bar "corr = 1.0 AND ratio = 1.0" (`dino_1226_status_board.md`); RULE 0 conservation, where every physics change "states its budget and proves it closes"; RULE 5, "DIFFERENTIABILITY IS NEVER TRADED FOR ORACLE FIDELITY" (user 2026-10-20).
- Where it drifts:
  - Fidelity work can pull against the product's core intent of differentiability. RULE 5 was written when a port's hard switch would have matched the reference better: "keep the current smoothing - differentiability cannot be traded off!"
  - Hidden defaults drift the product from the user's intent: the GWD surface launch (RULE 3) and "a lever nothing selects" (CLAUDE.md Hidden-choices list).
  - Recent agent-written issues measure drift against CAM6 directly, e.g. #2824 "RRTMGP tropospheric aerosol differs from CAM6 in five ways" and #2827.

### P8 Documents drift from the code
- What they do:
  - A citation gate re-checks every `file:line` cited in fidelity receipts. A rigid shift is allowed when "the cited text at the new lines is byte-identical to the text at the old lines" ("This is the rigid shift the preregistration allows", `7f505799b6`). There are 356 "re-anchor" commits (Sep 142, Oct 188).
  - "Prose is pointer, never citable fact" (CLAUDE.md HEAD lines 250–251; also "PROSE IS A POINTER, NEVER A CITABLE FACT", line 604) and "every number cited anywhere must come from a committed probe with provenance stamps" (AGENTS.md).
  - A docs truth sweep on 2026-12-04 (PR #2774 and issues #2775–#2785) found doc claims that were false. Examples: #2778 "FEDERATION.md: import-linter contracts called 'zero-ignore', but three of four carry ignore lists"; #2785 "v1.0.1 is tagged but CHANGELOG.md has no 1.0.1 entry"; #2780 "legoesm test / legoesm benchmark are offered by the CLI but always raise".
  - The README states which steps were re-verified, at which sha and when ("Steps 3–6 were re-run on `main` at `da9d4a82b2` on 2026-12-03").
- My own checks at HEAD:
  - (a) `AGENTS.md` (only commit 2026-08-27) tells agents to read `#1455 — the live evidence trail … Post yours there too`. #1455 was closed 2026-09-01. Its "Current state (2026-08-27)" predates the ORCA2/SI3 work that dominated Sep–Dec. **Stale.**
  - (b) `CONTRIBUTING.md` says "CI must be green", but no Actions workflow has run since 2026-05-27, and PRs report "this PR has no CI checks configured" (#1636, #2796, #2730). **Contradicted.**
  - (c) `CONTRIBUTING.md` says "add a `CHANGELOG.md` entry" for each PR. 26 CHANGELOG commits against 2,239 merged PRs. **Not followed.**
  - (d) The CLAUDE.md root-layout rule ("Root keeps ONLY: README.md, CLAUDE.md, CONTRIBUTING.md, CHANGELOG.md, FEDERATION.md, project_status.md …") does not list `AGENTS.md` or `CITATION.cff`, which exist at root. **Minor drift.**
  - (e) `.ralph/AGENT.md` gives the run command `python -m legoesm`, but no `legoesm/__main__.py` exists at HEAD (`git ls-tree -r --name-only HEAD | grep legoesm/__main__.py` returns nothing). **Wrong, never edited since the template.**
  - (f) CLAUDE.md still says "Slopbuster periodic: `/slopbuster audit all`". Slopbuster has not appeared in any commit since June. **Stale.**
  - (g) Every gate file listed in CLAUDE.md's RULE 2 table exists at HEAD (all 10 checked). **Holds.**
  - (h) README `legoesm --help` → `{run,reproduce,wizard}` matches `src/legoesm/cli.py`. **Holds.**
  - (i) FEDERATION.md's contract description matches `pyproject.toml` after the #2792 fix. **Holds.**
- Cost: 356 re-anchor commits are pure upkeep for doc-to-code links, and a dedicated sweep was needed in December.

### P9 Work is badly sized or handed out
- What they do:
  - "One PR = one finished unit … Mark PR bodies COMPLETE and never push more commits to an open PR's branch" (AGENTS.md).
  - "ONE Sonnet lane per iteration … CAP THE SCOPE IN THE BRIEF: 'do steps 1-2, report, STOP.'" (Ralph DINO task).
  - Fix_plan rule "ONE task per loop".
  - "Do not work in a checkout another agent occupies (use `git worktree`)".
  - CONTRIBUTING's "Merging: one at a time, and verify it landed".
- The problem shows:
  - Lost merges. "Measured on 2026-08-10: seven PRs were lost this way … from a loop that merged the queue back to back" (`CONTRIBUTING.md` lines 142–160). Recovered by `8e76f1fc5d` "restore: five squash merges that GitHub reported as merged but never landed on main (#1557)".
  - A second wave on 2026-10-26: stacked PRs "were merged … into stacked base branches whose own PRs had already merged to main, so none of their content reached main". 11 `recover/*` PRs followed (#2210–#2250; body of https://github.com/climate-federation/legoESM/pull/2222).
  - Giant PRs. #1696: 588 commits, +176,618 lines, 421 files, "[Codex-authored] (COMPLETE)". #2322 "rounds 303-346": 91 files, +15,600. Source: `gh-axi api pulls/N`.
  - "twice a PR branch was merged early and stranded its tail" (AGENTS.md).
  - Two people's agents ported SI3 in parallel and conflicted in 9 files (#2380).
- Cost: the token-economy measurement, "Subagent lanes are ~95% of this campaign's spend (~30 lanes x 100-400k tokens on 2026-07-30)" (Ralph DINO task).

### P10 Cannot trust the output
- What is trusted:
  - Mechanical gates with self-tests: "Controls must be able to fail. Every check ships a planted violation that proves it fires" (AGENTS.md).
  - The `--self-test` of the fidelity gate.
  - Oracle comparisons against reference Fortran at an exact bar.
  - Dual adversarial review by two other models: "Claude-authored → codex + GLM-5.2; … Author NEVER review own code" (CLAUDE.md Operating Mode).
  - A CONFIRMED vs PLAUSIBLE label on every claim. Agent-written issues follow it, e.g. #2827: "Status: offline diagnostics, not yet reviewed by codex or GLM … CONFIRMED by reading".
  - Pre-registration: "Any measurement lane writes down, in a committed file, the number it will produce and the values that CONFIRM vs REFUTE — before the run" (AGENTS.md). There are 637 PREREG files.
  - The `.physics-validator/` packet → review → verdict trail.
- Evidence the problem is real: "2026-07-25 duogrid lesson: 8 confident claims, all retracted" (CLAUDE.md Validation). 529 commit messages mention retraction. The #1455 closure corrects its own headline numbers.
- Where it breaks:
  - Actions has been disabled since 2026-05-27. `a5b524e132` (2026-08-01) found "5900+ commits have merged unverified" and four gate configurations had "silently rotted": for example, mypy "typechecked NOTHING" because of `|| true`. Workflow run counts show CI's last run is still 2026-05-27 at HEAD. Inferred: the ratchets run only when an agent runs them locally.
  - GitHub review is mostly absent: 28 of 30 sampled merged PRs have zero reviews. The exceptions are one Copilot COMMENTED (#1313) and three `slopbuster[bot]` comments (#227). The "Rule_master" ruleset (2026-10-07) requires one approval, yet the sampled PRs after it (#1999 to #2817) show none. Inferred: owner bypass.
  - The "honour-system" rules have, by the repository's own account, no gate: dual review on merges, no unasked choices, controlled comparison, instrument validation, non-vacuity (CLAUDE.md RULE 2). A "14-conflict merge shipped unreviewed on 2026-08-20".

### P11 Overwhelm over time
- What they do:
  - Compress what reaches the human. CLAUDE.md RULE 1 caps replies at "~60 words … Verdict first line … at most 3 short bullets"; the caveman and ponytail plugins are enabled.
  - Detail decisions are delegated to a model vote since 2026-11-03: "For such detailed question do not ask me but check with [GLM] and codex and use the majority of votes. Just ask me big picture / important questions" (CLAUDE.md, the 2026-11-03 section).
  - Campaign digests exist so agents need not re-read history: `dino_1226_state.md`, "one file for agent briefs to point at" (`93286444c0`), and `dino_campaign_synthesis.md`, "the whole campaign in one document".
  - Periodic sweeps: the 2026-09-14 "sweep over every open issue"; the 2026-12-04 docs truth sweep.
- Evidence of overwhelm: twelve recorded brevity callouts; "I really don't understand when you talk to me. Things are incredibly unclear" (CLAUDE.md, PLAIN LANGUAGE FIRST, 2026-08-07); "Background-task notifications get NO reply at all unless a result is ready".
  - #1699 closing comment: "umbrella issues without acceptance criteria rot and generate triage noise … so the next sweep does not re-read the whole thread".
  - The commit rate peaks at 427 per day.
- Where it breaks: each campaign's status artefacts freeze when the campaign ends (status board last 2026-08-21, synthesis 2026-08-30, AGENTS.md 2026-08-27). Inferred: there is no running top-level view, so the thread is held by the person running each lane.

### P12 Document sprawl
- What they do: CLAUDE.md "File Layout (audit — enforce on EVERY new file; no random files)": "No `.md` notes accumulating at repo root → `docs/`", "Debug / throwaway / one-off → `scripts/tmp/` ONLY". There was a docs restructure into a category hierarchy (`419f51f28d`, 2026-06-21) and an archive (`docs/archive/` holds `CLAUDE.original.md` and `rrtmgp.iter20…80-backup.md`).
- The problem shows strongly:
  - Markdown files at month ends: Mar 23 → Apr 63 → May 202 → Jun 314 → Jul 534 → Aug 851 → Sep 1,427 → Oct 1,876 → Nov 2,480. Source: `git ls-tree` at month ends.
  - Markdown files added per month: Sep 764, Oct 817.
  - At HEAD, 2,481 `.md` files totalling 76.5 MB and 923,690 lines. 1,754 are in `docs/ocean` and 799 sit flat in `docs/ocean/fidelity/` (868 files of all kinds), 637 of them prefixed `PREREG_`.
  - 2,885 tracked paths contain "roundNNN", for example 24 per-round `test_…_roundNNN_receipt_citations.py`.
  - Only 85 `.md` files were ever deleted, 55 of them in March.
- Cost: inferred. Nobody can read this. What makes it navigable is the gate scripts and the single "synthesis" and "state" docs. The sprawl is the audit trail the epistemic rules demand (pre-register, receipt, cite).

### Other: Tooling and infrastructure failing silently
- The ralph-loop plugin's Stop hook "ran its full body on every Stop because a stale .claude/ralph-loop.local.md … survived, and this node has no jq" (`b92419d15d`).
- The review hook "could not see a merge" (PR #1636).
- A local clone needed a rescue: "HEAD pointing to nonexistent .invalid branch, dual ref backends, Google-Drive-induced index corruption" (`57c01a2368`).
- Bare `git stash` "has bitten twice" (AGENTS.md).

No evidence found for: none. Every problem P1 to P12 has evidence.

## Intent and status: the hypothesis
Found, in a strong but lane-local form. For the DINO/NEMO ocean campaign the repository does nearly exactly what the hypothesis describes:
1. **The wish is written down.** "make legoESM's DINO ocean statistically indistinguishable from NEMO 5.0.2" (AGENTS.md), with a bar ("corr = 1.0 AND ratio = 1.0").
2. **Each part is investigated for fit.** Each of 38 to 53 NEMO terms is a row, measured by a committed probe with provenance.
3. **A checklist shows where things stand.** `fidelity_bar_gate.py` classifies each row AT BAR / DEBT / UNMEASURED / WAIVED. A human-readable board (`dino_1226_status_board.md`) groups rows into "FIXED — real bugs found and corrected" (18 numbered bugs), "IN PROGRESS", and "TO FIX — the remaining debt". Living issue #1455 carries checkboxes with commit references.

The tally moved over time:
- "4/38 terms actually at the bar" (2026-07-27, `a8b10ca4d4`)
- "AT BAR 10 · DEBT 29 · UNMEASURED 6 · total 45" (status board, 2026-07-28)
- "AT BAR 15 | DEBT 32 | UNMEASURED 5 | WAIVED 1 | total 53" (#1455 body, 2026-08-02)
- At closure, "fresh gate tally recorded (26 residual DEBT rows, not claimed zero)" and "Active-call coverage 34/37 (91.9%); accounting 116/116 with explicit waivers" (#1455 closing comment, 2026-09-01).

The stated reason for the gate is the hypothesis itself: prose verdicts ("MATCHED", "FAITHFUL") were unreliable, so the verdict moved into an exit code.

How well it worked: it produced a concrete 18-bug list and a closure with an honest residual. The repository also shows the limits:
- (a) It is per campaign, and every campaign builds its own gate and board. After September the ORCA2 lane moved to per-round receipts and gates (`round161_debt_ranking_gate.py`), and the DINO board froze.
- (b) It works because an external oracle supplies the truth. For the atmosphere, where wishes are "realistic AMIP climate", the equivalent is weaker: `evaluations/` scores and a WeatherBench harness, with no row-by-row checklist found.
- (c) The checklist can be wrong when the checker is shallow (`validate_templates`, 33/33 valid while 2 refused; #2779).
- (d) Wishes that are not oracle-shaped became rules instead of checklists: RULE 0 conservation, RULE 5 differentiability, "no unasked choices". RULE 2 explicitly separates rules that have a gate from rules that do not (five honour-system rules).

The earlier form of the idea was abandoned: `NEXT_STEPS.md` (March), with 12 target-bearing tasks all ticked ✅ in one commit and never revisited.

## Instruction files in detail
| File | Lines over time | Notes |
|---|---|---|
| `CLAUDE.md` | 84 (2026-03-26) · 147 (03-28 "lessons from slopbuster audit") · 220 (05-13) · **186 (05-25 shrink)** · 193 (06-10) · 233 (07-20) · 240 (07-25) · 299 (07-26) · 434 (07-30) · 497 (07-31) · 570 / 633 (08-06) · 797 (08-10) · 842 (08-12) · 850 (08-20) · 974 (08-21 #1636) · 1,016 (08-21 restructure) · 1,127 (08-23) · 1,141 (09-27) · 1,160 (10-12) · 1,190 (10-20) · 1,207 (10-24) · 1,235 (11-03) · 1,254 (11-08) | `for c in $(git log --format=%h -- CLAUDE.md); do git show $c:CLAUDE.md \| wc -l; done`. Bytes: 33,234 → 21,552 at the May shrink (`57c01a2368` claims "~46% byte reduction"; I measure 35% against its parent); 111,753 at HEAD. |
| `AGENTS.md` | 108 (single version, 2026-08-27) | "the short version plus the map"; defers to CLAUDE.md ("everything there binds you too"). |
| `.ralph/PROMPT.md` / `AGENT.md` | 59 / 27, unchanged since 2026-04-02 | Stock `ralph enable` templates ("LIMIT testing to ~20% of your total effort per loop", "PRIORITIZE: Implementation > Documentation > Tests"). These contradict CLAUDE.md's test-first gates, and the project never edited them. Real steering lived in `fix_plan.md` and the `.claude/ralph_*_task.md` files. |
| `.ralph/fix_plan.md` | 24 (template) → 632 | Became a dense measurement log ("READ FIRST, EVERY LOOP … this file is only the queue"). |
| `.claude/skills/oracle-fidelity/SKILL.md` | 192 → 201 → 221 → 312 → 347 → 355 → 362 → 369 (2026-07-26 to 09-06) | Rules 0 to 12, each "written after a real mistake". |
| `.claude/agents/*.md` | 83 to 995 lines; 13 files, mostly 2026-03-25 | Largest: test-land-ice 995, test-scalability 924. |

CLAUDE.md structure at HEAD, in order: RULE 0 (conservation), RULE 1 (concise), RULE 2 (gates table), Role, Repo Facts, Training, RULE 4 (search before build), RULE 5 (differentiability), RULE 3 (default keeps bug), ABSOLUTE RULE (no unasked choices, plus extensions dated 08-21, 10-16, 11-03 twice), Operating Mode (dual review, iterate-with-codex), side-by-side table rule, Accuracy first, Epistemic rules, Verification (JAX), Scope, Attribution Gates, Implementation Discipline, Assumption Gates ("from six wrong assumptions in ONE session"), Compute Discipline, Diagnosis Discipline, JAX, Earth System, Parallel/HPC, Oracle-Recipe Fidelity, Validation, AI guardrails, Commands, File Layout, Bug Triage, Hygiene, Constants/Params, Naming (with "Open naming debt"), Dispatch, Common Mistakes, Assets, Response Style (RULE -3, -2, -1, -1, 0, PLAIN LANGUAGE FIRST, earlier callouts), iterate-with-codex agent.

How it is kept small, or why it is not:
- Two explicit shrinks: May 25 ("Collapse per-cycle audit narratives into the surviving rule lines") and the August 21 merge of three duplicated sections.
- The repository's own answer to growth is RULE 2: build a gate rather than add prose. "When a gate does not exist, build one before adding more prose. Two of the rows above were written the day the rule they enforce was broken."
- Content moved out: oracle method → skill; campaign state → `dino_1226_state.md` and AGENTS.md; physics-validation protocol → subagent; constants and dispatch rules → AST ratchets and the PreToolUse hook.
- What stays is the epistemic and behavioural rules. These cannot be gated, so the file keeps growing. Inferred.

## What the human reads and what is trusted
- The human reads:
  - Short replies, by rule. "Plain words. No file:line, function names, config keys, job ids, PR numbers unless asked — those go in commit."
  - Decision questions: "Decision needed = one question, numbered options, your pick named".
  - `NEEDS-USER` sections in PR bodies.
  - RULE 3 default questions in issues ("does the default stay off … or move to on (CAM6 default)? … this is the user's call", #2827).
  - Escalations in Ralph task files. Design and direction questions only, since 2026-11-03.
- Trusted without reading: the model-vote outcome on detail decisions; gate exit codes; codex+GLM verdicts reported in PR bodies; merge by gentine, with no GitHub review in 28 of 30 sampled PRs.
- Not trusted: the model's own verdict ("Never let probe print own verdict"); prose labels ("never call a 0.99 'matched'"); single-reviewer passes; reviewer findings ("A REVIEWER'S FINDING IS A HYPOTHESIS, NOT AN INSTRUCTION: measure before fix"); declarations ("Instantiate and print; never trust a declaration", skill Rule 10).
- Pushing: the unattended Ralph loop was denied `git push`. "The human pushes after reviewing" (`.ralphrc`).

## How practices changed over time
- 2026-02-28: initial commit. March: direct pushes to main (264 first-parent commits, 0 PRs).
- 2026-03-08/09: `NEXT_STEPS.md` 12-task plan; all ticked complete next day; abandoned.
- 2026-03-15: `.slopbuster.yaml`. 2026-03-25: 9 `.claude/agents`. 2026-03-26: `CLAUDE.md` created (84 lines).
- 2026-04-02: Ralph enabled (`.ralphrc`, `.ralph/`). 2026-04-06: `claude-code-review.yml` and `claude.yml`. 2026-04-08 to 04-16: Claude ralph-loop plugin state file used, then deleted.
- 2026-05: iteration loops (FV3_3D iter, 1,280 commits; rrtmgp iter; simulation_full_check). Per-iteration logs and `.claude/reviews/*.patch`. `.physics-validator/` created (05-02). CLAUDE.md shrink (05-25).
- 2026-05-27: last GitHub Actions run (CI, Claude review, MPI). Actions disabled; never resumed as of HEAD.
- 2026-06-04: `project_status.md` generator. 06-09: AI-guardrail harness (hooks, `__physics_contract__`, ratchets). 06-12: ralph-loop plugin disabled; first ruleset. 06-21: docs restructured into a category hierarchy. June–July: switch to PRs.
- 2026-07-20 to 08-23: CLAUDE.md more than quadruples (233 → 1,127) as failure-driven gates are added. 07-26: oracle-fidelity skill. 07-27: fidelity bar gate. 07-28 to 30: Ralph DINO loop with human-decision and escalation sections; last Ralph use.
- 2026-08-01: CI configs repaired, but Actions still off. 08-10: lost-merge recovery and the CONTRIBUTING merge protocol. 08-21: "gates for the rules, not more emphasis" (RULE 2), no-unasked-choices rule. 08-27: `AGENTS.md`.
- 2026-09/10: ORCA2 "round N" lane (about 3,000 commits); PREREG/receipt sprawl; citation gate and 356 re-anchor commits. 09-14: issue sweep closes umbrella trackers. 10-07: "Rule_master" ruleset. 10-16: "no side implementation decisions". 10-20: RULE 5. 10-26 to 29: stacked-PR recovery (11 PRs).
- 2026-11-03: detail decisions by GLM/codex/author majority vote (votes in 281 November commits). 11-13: cube retirement decision.
- 2026-12-04: docs truth sweep (#2774, #2775–#2785); `project_status.md` regenerated through the run path.

## Tried and abandoned
- **Ralph loop (frankbria ralph-claude-code)**
  - Introduced 2026-04-02 (`f2e63dd7d4`). Last used 2026-07-30 (`abc0aef791`).
  - Replaced by: interactive Claude sessions with subagent "lanes", codex/GLM review rounds, and per-issue PRs.
  - Stated reason: none for stopping. Inferred: the task needed constant human decisions (three ESCALATIONs and a HUMAN DECISIONS section within 3 days) and cost (the token-economy section). `PROMPT.md` was never adapted; "Bash(git push *)" was removed for safety.
- **Claude ralph-loop plugin**
  - Introduced 2026-04-02 (enabled in settings) / 04-08 (state file). Disabled 2026-06-12 (`b92419d15d`).
  - Stated reason: its Stop hook errored on every stop because of a stale state file and a missing `jq`. "Re-enable in .claude/settings.json to get /ralph-loop back." Never re-enabled.
- **Slopbuster audits and `slopbuster[bot]`**
  - Introduced 2026-03-15. Last commit mention June 2026.
  - Replaced by AST ratchets (2026-06-09) and the ponytail plugin ("Ponytail FULL is the default", RULE 4). Inferred replacement, no stated reason.
- **GitHub Actions CI and the Claude Code Review action**
  - Introduced 2026-03-02 / 04-06. Stopped 2026-05-27 (Actions disabled).
  - Replaced by local gates and codex+GLM review in-session. Configs repaired 2026-08-01, and a never-passing job removed 2026-12-04 (`7cd08b1ab8`), but runs never resumed.
  - Reason not stated. The commit `a5b524e132` reports it as a discovered fact ("GitHub Actions is disabled repo-wide").
- **NEXT_STEPS.md plan checklist**
  - Introduced 2026-03-08. Frozen 2026-03-09.
  - Replaced by campaign issues and gates. Inferred.
- **Iteration-log files per loop** (FV3_3D.md, rrtmgp iter backups, `.claude/reviews/iterN.patch`)
  - Introduced May 2026. Archived or moved to `docs/science/specs/` and `docs/archive/` in May–June.
  - Replaced by commit messages and PREREG/receipts.
- **Umbrella tracking issues** (#1455 → #1699)
  - Introduced 2026-07/08. Closed 2026-09-14 in a sweep.
  - Stated reason: "umbrella issues without acceptance criteria rot and generate triage noise". Replaced by per-defect issues.
- **Asking the user every side decision**
  - Introduced 2026-08-21 / 10-16. Changed 2026-11-03.
  - Replaced by a majority vote of GLM, codex and author for detail choices. The user asked three times in one day ("User, repeated three times in one day", CLAUDE.md HEAD lines 341–342, the 2026-11-03 REFINEMENT).

## Claims versus evidence
- Author says: "5900+ commits have merged unverified" (`a5b524e132`). Backed: workflow runs end 2026-05-27, and 6,178 commits are dated between 2026-05-27 and 2026-08-01 (`git rev-list --count --since=2026-05-27 --until=2026-08-01 HEAD`).
- PR #1636 says "`CLAUDE.md` shrank". Not backed by size: 880 → 974 lines, 89,886 → 93,529 bytes against the parent.
- `57c01a2368` says "CLAUDE.md shrink (~46% byte reduction)". I measure 35% (33,234 → 21,552 bytes against the parent). Directionally true.
- `CONTRIBUTING.md` says "CI must be green". Contradicted: no CI runs since 2026-05-27; PRs show no checks.
- `CONTRIBUTING.md` says "One logical change per PR". Contradicted by #1696 (588 commits, 421 files) and #2322 (rounds 303–346).
- AGENTS.md says "Maintainers merge fast, at whatever state the branch is in". Backed by the PR merge pattern (gentine merges, often within hours) and by stranded-tail recoveries.
- `NEXT_STEPS.md`: "Task 12: 10-Year AMIP Run at C48/L40 ✅ COMPLETE" (2026-03-09). Inferred unsupported: no run record is committed, and later issues report AMIP lanes failing at defaults (#2781).
- `validate_templates` docstring said "a template that validates here is runnable" (quoted in #2779). False until `0a2ff6b2a4`, which removed the claim.
- README: Getting-started steps "re-run on `main` at `da9d4a82b2` on 2026-12-03". The README itself notes "no committed run record" for steps 1–2. The repository partly backs this.
- #1699 closing: "Nothing is lost: the child issues stay open". Partly backed. The seven transferred rows had no dedicated child issues that I could find.
- The scout note "project_status.md (7 commits 2026-06-03 to 2026-12-04)": 7 commits confirmed, first on 2026-06-04. It is a template-status table, not a project status file.

## Costs, limits, and what does not transfer
- Suits: a domain where truth is external and executable (a reference model to match bit-for-bit, conservation budgets, analytic test cases), steered by domain experts who can write exact bars, plus a budget for heavy model usage (about 87 commits per active day; subagent lanes of 100k–400k tokens each). The gate-not-prose approach (RULE 2, the fidelity gate, ratchets with planted-violation self-tests) transfers to any project with checkable invariants.
- Costs seen:
  - CLAUDE.md at about 112 KB.
  - 356 citation re-anchor commits.
  - 2,775 "review round" commits.
  - About 924k lines of markdown.
  - Two lost-merge incidents and 11 recovery PRs.
  - CI dark for more than six months.
  - Repeated human callouts recorded verbatim. The human's attention went into writing rules against model behaviour (brevity, unasked choices) more than into reviewing code.
- Does not transfer:
  - Products without an oracle. Intent like "good user experience" has no AT BAR / DEBT row. Here the atmosphere and AMIP side, without an exact oracle, shows weaker status tracking.
  - Teams that need GitHub-visible review or CI as a record. Here review lives in commit and PR prose written by the agents themselves.
  - The per-campaign status artefacts do not aggregate. A newcomer, or the second maintainer, must find the right lane's board.
  - The two-person division (one person per lane, one merger) avoids coordination cost until lanes meet (#2380).

## Notable excerpts
- CLAUDE.md RULE 2 (HEAD line 56ff): "RULES DO NOT ENFORCE THEMSELVES. CHECK THE GATE, NOT THE TEXT. … MORE TEXT DOES NOT. Both rules broken in the session that prompted this were ALREADY in this file."
- CLAUDE.md RULE 3: "A FIX WHOSE DEFAULT KEEPS THE BUG IS NOT A FIX. IT IS A BUG WITH A KNOB. … NOBODY CHOSE THIS. That is precisely why it survived."
- CLAUDE.md, 2026-11-03: "For such detailed question do not ask me but check with [GLM] and codex and use the majority of votes. Just ask me big picture / important questions such as on design or main directions."
- `fidelity_bar_gate.py` docstring: "Repeatedly, a term measured at 0.99x was recorded as 'MATCHED'/'FAITHFUL'/'CLOSED' and the campaign moved on. This gate removes the judgment call."
- `.ralph/fix_plan.md` HEAD: "## The gate IS the definition of done — drive off it, not off impressions … NEVER weaken the gate".
- `.ralphrc` HEAD: "REMOVED 2026-07-28: Bash(git push *). An unattended loop making autonomous numerics commits should not be able to reach the shared remote … The human pushes after reviewing."
- Ralph DINO task: "An escalation after an exact match that failed is a SUCCESS of this process, not a failure."
- AGENTS.md: "A retraction lives in the tool, not the commit message. If a claim is withdrawn, the code that printed it must stop printing it (this failure has recurred four times)."
- #1455 closing comment: "residual work transferred to #1699 rather than erased."
- #1699 closing comment: "umbrella issues without acceptance criteria rot and generate triage noise … It is not done."
- `.claude/ralph-loop.local.md` (`9a9180f4b3`, 2026-04-08): "Do not improvise, follow exactly the FV3 implementation … until the wind field is perfect. Do not accept approximate solution".
- `docs/architecture/ai_guardrails/domain_architect_vs_syntax_engine.md`: "Honest framing — a tripwire, not a proof."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Large failure-driven rulebook with dated user directives (CLAUDE.md) | P4, P6, P10 | 2026-03-26 | In use, growing (1,254 lines) | `CLAUDE.md` history |
| "Gates, not more emphasis": rule→gate table plus explicit honour-system list | P4, P10 | 2026-08-21 | In use | `1b78058860`, PR #1636 |
| Shrink-only / grow-only AST ratchets with self-tests | P1, P3, P10 | 2026-06-09 | In use (local only) | `tests/test_physics_contracts.py`, `_inline_coeff_baseline.py` |
| PreToolUse banned-literal hook; Stop review-reminder hook | P10 | 2026-06-09 | In use | `.claude/hooks/*`, `.claude/settings.json` |
| Ralph loop with gate-defined done, no push, human escalations | P1, P9, P10 | 2026-04-02 / 07-28 | Abandoned after 2026-07-30 | `.ralphrc`, `.ralph/fix_plan.md`, `abc0aef791` |
| Machine fidelity gate (AT BAR / DEBT / UNMEASURED / WAIVED) plus human status board | P1, P7 | 2026-07-27 | Frozen with the campaign | `fidelity_bar_gate.py`, `dino_1226_status_board.md` |
| Living checklist issues with explicit successor transfer | P1, P3, P11 | 2026-07-19 | Abandoned (sweep 2026-09-14) | issues #1226, #1455, #1699 |
| Pre-registration plus receipts for every measurement | P10, P6 | about 2026-07/08 | In use (ocean lane) | AGENTS.md; 637 `PREREG_*.md` |
| Citation gate with re-anchoring of file:line in receipts | P8 | about 2026-09-05 | In use | `nemo_testcase_receipt_citation_gate.py`; 356 commits |
| Dual adversarial review by two other models (codex + GLM), recorded in PR body | P10 | 2026-08-12 | In use | CLAUDE.md Operating Mode |
| Majority vote (author / codex / GLM) for detail decisions, votes in commit | P6, P11 | 2026-11-03 | In use (281 commits in November) | `3520a049bc`, `0a2ff6b2a4` |
| NEEDS-USER / RULE 3 default question in PRs and issues | P6, P7, P11 | 2026-08-22 | In use | PR #2796, issue #2827 |
| Generated template status table | P1 | 2026-06-04 | In use, irregular | `project_status.md`, `0a2ff6b2a4` |
| Campaign digest and synthesis docs for agent briefs | P11, P12 | 2026-07-30 | Frozen | `dino_1226_state.md`, `dino_campaign_synthesis.md` |
| AGENTS.md orientation for non-Claude agents | P4, P9 | 2026-08-27 | Stale | `24be4d763c` |
| Oracle-fidelity skill (Rules 0–12) | P2, P5, P10 | 2026-07-26 | Frozen since 2026-09-06 | `.claude/skills/oracle-fidelity/SKILL.md` |
| Physics-validator subagent with packet/verdict trail | P10 | 2026-05-02 | Sporadic | `.claude/agents/physics-validator.md`, `.physics-validator/` |
| Merge protocol: one at a time, verify ancestry and content | P9 | 2026-08-10 | In use (second loss in October anyway) | `CONTRIBUTING.md`; `8e76f1fc5d`; PRs #2210–#2250 |
| Brevity and plain-language response rules plus caveman/ponytail plugins | P11, P4 | 2026-08-06 | In use (twelve callouts) | CLAUDE.md Response Style; settings.json |
| Slopbuster audits | P10, P12 | 2026-03-15 | Abandoned (June) | `.slopbuster.yaml`; commit counts |
| GitHub Actions CI and Claude PR review | P10, P8 | 2026-03-02 / 04-06 | Abandoned de facto since 2026-05-27 | workflow run counts; `a5b524e132` |
| NEXT_STEPS 12-task plan checklist | P1, P7 | 2026-03-08 | Abandoned 2026-03-09 | `b44be936a1`, `9588770e72` |
| Periodic sweeps (open-issue sweep, docs truth sweep) | P8, P11 | 2026-09-14 / 12-04 | Occasional | #1699 comments; #2774–#2785 |

## Open questions and thin evidence
- Why Actions was disabled on 2026-05-27, and whether that was deliberate, is not recorded. I only see that runs stop and that `a5b524e132` discovers it.
- How the "Rule_master" ruleset (one approval required) coexists with unreviewed self-merges. Inferred: admin bypass. Not verifiable read-only.
- Model attribution before April. March commits have trailers only 17% of the time, but `f2e63dd7d4` (April 2, no trailer) has Claude-style output tables. The human-versus-model share for early work is uncertain.
- Whether the "round N" ORCA2 lane (about 2,800 commits) ran as an unattended loop like Ralph. The commits carry Claude-Session trailers, and the PRs are batched by round ranges, but no loop configuration file for it was found.
- The fate of the seven rows transferred from #1455 to #1699. I searched issue titles only, not bodies or comments of later issues.
- Comments on most issues and PRs were not read. Review dynamics between the two maintainers, for example whether Balwada ever reviews Gentine's PRs, rest on a 30-PR sample.
- Naming-debt counts: my `git grep -w -o` count may use a different method from the 2026-05-29 count in CLAUDE.md.
- Claude memory files referenced by `[[...]]` links (e.g. `[[reuse-the-working-path-dont-rebuild]]`) live outside the repository, so part of the instruction layer cannot be seen.
