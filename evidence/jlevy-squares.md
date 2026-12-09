# jlevy/squares

A research repository on the square-packing problem s(n) (smallest square holding n unit squares) that began as an agent-run first-party research campaign and became a verified public register of everyone's results, published as a website, almost all of it written by Claude and Codex agents for one owner.

## Studied

- URL: https://github.com/jlevy/squares
- HEAD studied: `06756c7472d4c0552db3acc8fbd60fda79140325`, 2026-12-09 11:21 UTC ("Merge pull request #1174 from jlevy/claude/intake-2026-12-09-stage7-receipts").
- Clone: partial (`--filter=blob:limit=300k --no-checkout`) at `/tmp/claude-1000/s/562493055157/scratchpad/repos/jlevy-squares`. The repository is about 1.54 GB (`gh-axi api repos/jlevy/squares --jq .size` = 1540002 KB). The `origin/tbd-sync` branch, which holds the tbd issue tracker ("beads"), was read in full: 7,964 commits and 7,056 bead files, dumped with `git cat-file --batch`.
- Date of study: 2026-12-09.
- Sources: git history on main (12,745 commits) and on tbd-sync; root documents, `packing/campaign/`, `docs/project/`, `packing/devtools/` docstrings, and `.github/`. GitHub: the full issue list (262 issues), the full PR list (873 PRs) and all 33 labels. Read in full: issues #317, #543 (with comments), #544 and #1163 (with comments), and PRs #64, #201, #1170 and #1174 (with comments). The comment threads of PRs #300, #650, #700, #750, #800, #850, #860, #870, #880, #890, #900, #950, #980, #990, #1000, #1050 and #1100 were sampled to date the review-bot window. Samples were chosen to spread across August to December.

## Qualification

| Criterion | Measure | Source or command |
| --- | --- | --- |
| Large | 12,745 commits; 38,923 tracked files. Python about 1.40M lines (by subtree: `packing/devtools` about 474k, `packing/tests` about 360k, `packing/resources` about 389k, `packing/src` about 66k, `packing/cases` about 62k); Lean about 304k; Rust about 57k; Markdown about 1.31M lines in 4,810 files; YAML about 1.50M | `git rev-list --count HEAD`; `git ls-tree -r HEAD \| awk … \| git cat-file --batch \| wc -l` per extension or subtree (counts include one header line per blob) |
| Long-lived | First commit 2026-07-13 (`cea2e53aad`, "chore: initialize tbd v0.4.0"), latest 2026-12-09. July has 4 commits, then nothing until 2026-08-22. Monthly commits: Jul 4, Aug 713, Sep 2,812, Oct 7,246, Nov 1,689, Dec 281. 99 distinct commit days | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `git log --format=%ad --date=short \| sort -u \| wc -l` |
| Mostly model-written | Author `Claude <noreply@anthropic.com>` 7,894 commits and `Cursor Agent` 142. Trailers: 7,067 "Co-Authored-By: Claude Opus 5.5", 1,086 "Claude Opus 5", 399 "Claude Fable 5.1", 64 "Fable 5.2", 36 "Fable 5", 72 bare "Claude". 7,689 commit bodies carry `claude.ai/code` session links. 9,135 of 12,745 commits (71.7%) have an agent author or trailer. Of the 3,610 without one, 751 are "Merge pull request" commits and 2,209 are non-merge "Joshua Levy" commits | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk count over `%an` + `%B` |
| (cont.) Codex share | Inferred: most of the 2,209 untrailered "Joshua Levy" commits are Codex agent work. Merged branches by prefix: 561 `claude/`, 173 `codex/`. Session records by branch: 66 `codex/`, 45 `claude/`. Session `operator:` fields name "GPT-6.1 Sol high" and "GPT-6 Astra xhigh". OR-2 routes work to GPT and Claude models. Absence of trailers does not prove human authorship | `git log --merges --format=%s`; `git grep 'branch:' -- packing/campaign/agent-sessions` |
| Tiny team | One owner (`jlevy`, 4,590 + 85 + 2 commits under three emails). External contributors: Guzhou0806 19 commits, Hiroaki Hosono (wand125) 10. Bots: github-actions 2. All 873 PRs are opened by `jlevy` (agents act through his account) except 15 by Guzhou0806, 2 by wand125 and 2 by BuddenPing. GitHub review count is 0 on every PR listed | `git shortlog -sne HEAD`; `gh-axi pr list --state all --limit 1200` |

Verdict: large yes; mostly model-written yes; one person yes; long-lived borderline. The span is 5 calendar months, but real work runs from 2026-08-22 to 2026-12-09, about 3.6 months at roughly 129 commits a day. The scout's "about 5 months" is right as calendar time and overstates the active span.

## What the project is

- Purpose. Author says (README.md@06756c7, lines 1–11): the repository is "a full archive of every known result on the square packing problem", rendered as the squaremath.org website, with "agent-based third-party validation that rates how far each new result has been verified". The repository backs this. `packing/frontier/results.yaml` registers 378 results, 344 of them by others (SYNOPSIS.md@06756c7, CURRENT-RESEARCH-STATUS block, line ~575). The generated `packing/frontier/STATUS.md` tabulates every n ≤ 324.
- History of purpose. It started on 2026-07-13/14 as a general "thinking" repository of research reports (Chaitin, Wolfram, Levin; `58ac0c3eed`, `43384c1f10`). It became a square-packing project on 2026-08-22 (`e5daa2d24a`, "research: comprehensive study of packing 11 unit squares"). The unrelated reports moved to jlevy/thinking on 2026-08-28 (`c41346f830`).
- Layout (AGENTS.md@06756c7, "Architecture Overview").
  - The root holds reader documents: README, TUTORIAL, TUTORIAL-ADVANCED, SYNOPSIS, conventions, epistemics, operating-rules, attribution, development, defects (generated) and CHANGELOG (generated).
  - `packing/` holds the Python library `sqpack` (`packing/src`), the tools in `packing/devtools` (721 Python modules, 474k lines, with 140+ `check_*` and 40+ `render_*` modules), tests, a Rust search engine (`sqsearch`) and native verifiers, the literature archive (`packing/resources`, 24,762 files), the frontier register (`packing/frontier`), the atlas, witnesses, the campaign record (`packing/campaign`: agendas, agent-sessions, hypotheses, explorations, series and experiments, issue-intake, resource-usage) and release records.
  - `packages/workbench` is a strict TypeScript browser product. `vendor/` holds submodules.
- Layers named by the project. Defect layers are engine, quench, verifier, record, tooling and docs (defects.md@06756c7, "Where they arise"). conventions.md §9 has "Layers That Must Not Blur": "`sqpack` owns validity. `sqsearch` owns move-loop energy"; "Proposers propose and nothing else". The code is split into maturity tiers E0–E3 (development.md@06756c7, "Code Maturity and Placement", line 103).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Agent entry file | `AGENTS.md` | Generated tool blocks (tbd, policy grants, flowmark, pprose) plus build and gate notes and the generated OR summary | 390 lines / 21 KB | 2026-07-13 `cea2e53aad` | 2026-11-02 `27f6e8f4e4` | Claude, Codex, tool installers | Yes until November; frozen since |
| Claude shim | `CLAUDE.md` | `@AGENTS.md` plus a generator comment | 3 lines | 2026-08-25 `44c275e8d0` | same | `pprose install` | Static |
| Operating rules | `operating-rules.md` | OR-1 to OR-19, "how the work is done"; each rule cites the failure that motivated it | 951 lines | 2026-08-29 `379f2d7c16` | 2026-10-22 | Claude (owner-requested additions are noted inline) | Frozen since 2026-10-22 |
| Conventions | `conventions.md` | Shape of artefacts, ids, evidence, provenance, corrections, layers; each rule tagged `[checked]` or `[convention]` | 782 lines | 2026-08-22 `060b99d9bf` | 2026-10-22 | Claude | Frozen since 2026-10-22 |
| Epistemics | `epistemics.md` | V/C/S/N rungs for whole results, "No Blind Trust", review records, policy for others' results | 849 lines | 2026-08-31 `d976e9f3c5` | 2026-10-26 | Claude, from owner decisions | Frozen since 2026-10-26 |
| Attribution policy | `attribution.md` | Contributor identity and credit rules | 316 lines | 2026-10-10 | 2026-11-18 | agents | Light |
| Defect log | `packing/defects.yaml` → `defects.md` (generated) | 523 defects, each with what, consequence, fix, regression, `detected_by`, `recurrence_of`, bead | 17,679 YAML lines; 788 MD lines | 2026-08-23 `a2a22c6447` (under `explorations/packing/`) | 2026-11-12 | Claude | Almost stopped: 417 entries dated Aug, 92 Sep, 13 Oct, 1 Nov |
| Synopsis | `SYNOPSIS.md` | "The single technical account": status roll-up, readiness dashboard, document map, workflow contracts, Current Handoff, Handoff Record, terminology, theory | 8,738 lines / 1.0 MB | 2026-08-23 | 2026-12-09 | agents; generated blocks inside | Yes; 1,776 commits touch it |
| README | `README.md` | Front door; workflow entry points W1–W10; "Where the Contracts Live" table | 589 lines | 2026-07-14 | 2026-12-07 | agents | Yes |
| development.md | `development.md` | Validation tiers, CI walls, merging, labels, site, release | 3,157 lines | 2026-08-24 | 2026-12-09 | agents | Yes |
| Document map | `docs/project/document-map.yaml` | Registry of durable documents (role, lifecycle); renders the synopsis table; checked by `check_documentation` | 1,789 lines, 151 `- path:` entries | 2026-08-25 | 2026-12-09 | agents | Yes; 742 commits |
| Idea board | `packing/campaign/ideas.md` | "The whole idea space on one screen"; never delete a row, move it to Dead ends | 1,329 lines | 2026-08-22 | 2026-10-13 | agents (hand-written input) | Frozen since 2026-10-13 |
| Agendas | `packing/campaign/agendas/` | Bounded commitments (BC-NNN) with entry and exit conditions and budgets | 43 agendas | 2026-08 | last new 2026-10-10 | agents | Dormant since mid-October |
| Agent-session records | `packing/campaign/agent-sessions/session-NNN-*.md` | Schema-validated `AgentSession/v2`: phases, workflow, clocks, kill conditions, stop reasons, next action | 187 records | 2026-08 | last new 2026-10-07 (`a01f9adf5a`) | agents | Dormant since mid-October |
| Resource-usage rollups | `packing/campaign/resource-usage/*.yaml` | Per-session token, turn and tool-call telemetry; feeds the PR cost block | 595 files | 2026-08-29 | — | generated | Yes |
| Hypotheses and experiments | `packing/campaign/hypotheses/`, `series/*/experiments/` | Pre-registered H-NNN and exp-NNN with fixed criteria | 283 H, 246 exp | 2026-08-22 | — | agents | Dormant |
| Generated ledger, agenda map, close report | `packing/campaign/ledger.md`, `agenda-map.md`, `session-close-report.yaml` | Views derived from the records | — | 2026-08 | 2026-10-18/19 | generators | Dormant |
| Result import runbook | `packing/campaign/result-import.md` | Stages 0–7 for others' results (sweep, triage, retain, record, validate, publish, explain, answer) | 2,008 lines | 2026-10 | 2026-12 | agents | Yes, the live process |
| Requests record | `packing/campaign/result-requests.yaml` | Each issue's replies and state; drives "owes a reply" | — | 2026-10 | 2026-12-09 | agents | Yes |
| Workflow runbooks | `packing/campaign/{documentation-pass,remediation-pass,review-planning-oversight}.md` | W8, W9, W10 | — | 2026-09-02 `e86bdf263c` | 2026-10 | agents | Dormant |
| Specs | `docs/project/specs/{active,done,archive,paused,future}/` | Plans, filed by lifecycle | 37 active `.md`, 23 done, 6 archive, 3 paused, 2 future | 2026-08-22 | 2026-11 | agents | Partly: 29 of 34 active plans last touched in October |
| Reviews | `docs/project/reviews/` | Adversarial AI reviews, clean-room intake reviews, dated | 475 files (Aug 13, Sep 148, Oct 231, Nov 55, Dec 28) | 2026-08-22 | 2026-12-09 | agents | Yes |
| Handoffs, postmortems, guides | `docs/project/{handoffs,postmortems,guides}/` | Dated handoffs (7, last 2026-09-22); postmortems (3); guides (5) | — | 2026-08-23 | 2026-10-22 | agents | Handoffs stopped in September; they moved into SYNOPSIS |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Cost, Results and Dispositions table, Changes by Purpose, Validation, Replanning, Limits, S1–S5 label | 101 lines | 2026-09-02 | 2026-11-01 | agents | Yes |
| PR description checker | `packing/devtools/check_pr_description.py` | Refuses a body missing template headings or replacing dispositions with a chronology | — | 2026-09 | — | agents | Called from the forked tbd PR shortcut, not from CI |
| Issue template | `.github/ISSUE_TEMPLATE/result-registration.md` | External result registration | 36 lines | 2026-10-01 | — | agents | Yes |
| Labels | GitHub | Case labels (`n-11` …), `intake`, `tracker`, S1–S5 significance, six `blocked:*` labels (owner-decision, owner-reply, compute, author, dependency, standing-hold), `human-review` (0 issues) | 33 labels | — | — | owner and agents | Yes |
| tbd tracker | `.tbd/config.yml`; beads on branch `tbd-sync` | Beads `think-xxxx`; spec links; dependencies; claims | 7,056 files, 7,054 of them beads (by front-matter `status:`: 5,498 closed, 1,201 open, 350 in_progress, 5 deferred); 7,964 sync commits | 2026-07-13 | 2026-12-09 | agents | Yes, but see P3 and P9 |
| tbd doc forks | `.tbd/doc-forks/forks.yml`, `docs/tbd/shortcuts/*.md` | Repository overrides of tbd's PR shortcuts (add `check_pr_description`) | 2 forks | — | — | tbd plus agents | Yes |
| Skills | `.agents/skills/*` mirrored to `.claude/skills/*` (identical blob hashes, checked) | tbd (613 lines), experiment-loop (437, ported in by the owner 2026-08-22 `4f2fbb8f1f`), pprose-* editing and de-slop, flowmark, softschema | 25 files each | 2026-08-22 | — | tool installers; experiment-loop by owner | Yes |
| Subagent definitions | `.claude/agents/tbd-{fast,moderate,strong,strong-max}.md`, `.codex/agents/*.toml` | Model and effort tiers (for example tbd-strong = claude-opus-5-5, xhigh) | 18 and 15 lines each | — | — | `tbd setup` (generated) | Yes |
| Hooks | `.claude/settings.json`, `.codex/hooks.json`, `lefthook.yml` | SessionStart `tbd-session.sh` (and `--brief` at PreCompact); PostToolUse reminder after git push to close beads; pre-commit flowmark and biome with re-stage | — | 2026-08-22 (lefthook) | 2026-11-02 | tools | Yes |
| CI | `.github/workflows/*.yml` | `packing-validation.yml` (2,256 lines), `pages.yml` (2,474), `deep-gate.yml` (850), branch-mergeability, rerun-starved, windows-supervision, font-diagnostic | 7 workflows | 2026-08-24 | — | agents | Yes |
| Gate | `packing/src/sqpack/cli/validate.py` (`packing-validate`, tiers `--edit`, `--records`, `--fast`, `--push`, full) | Single registry of gate steps, including drift checks of every generated view, `check_synopsis`, `check_readme`, `check_bead_tree`, `render_operating_rules --check`, `check_prose_ceremony`, `check_regressions` | 8,354 lines | 2026-08 | 2026-12 | agents | Yes |
| Review bot | Qodo (`qodo-code-review`) | PR summaries and code review | — | about PR #860 (2026-10-31) | billing-blocked by #950 | bot | Lapsed |

## How work flows

Two regimes, one after the other.

**Regime 1, first-party research campaign (2026-08-22 to about 2026-10-13).**
- Hierarchy (README.md@06756c7, "Layers of Work"): bead (`think-xxxx`) → bounded commitment (BC-NNN in an agenda, with entry conditions, acceptable exits, owner and budget) → agent session (schema record with workflow phases) → slice (at most 30 minutes, OR-6).
- Every phase declares one of ten workflows, W1 `research-survey` to W10 `review-planning-oversight` (README "Workflow Entry Points"; OR-5).
- A coordinator runs three to five sub-agents at a model and effort chosen from OR-2's table. The table assigns GPT-5.6 Sol or Opus to mechanical work and GPT-6 Astra or Fable to mathematics. Lanes are "disjoint in deliverables and in files"; one coordinator owns identifiers, shared registries, integration and commits (OR-6).
- Long unattended runs (eight to ten hours, overnight) are chained by recurring triggers (OR-8).
- A PR opens at the first completed block and is refreshed each block (OR-9). Its body starts with a generated cost block (`devtools.render_pr_rollup`) and a dispositions table.
- After each agenda, W10 closes it: every item terminal, generated views refreshed, SYNOPSIS reconciled, documents given an "update-or-current decision", exactly one next entry selected (OR-11).

**Regime 2, intake of others' results (about 2026-10-05 onward; dominant from mid-October).**
- The owner says "run the intake". An agent runs `make intake` (`devtools.intake_sweep`), which reads GitHub issues, the Kingbird catalogue and watched repositories, and exits nonzero while any item lacks an open, non-quiet bead (result-import.md@06756c7, lines 25–150).
- Each external result passes Stages 0–7. Stage 4 is two context-free lanes: a full replay and a mathematical review, often "blind clean-room". Stage 5 publishes, Stage 7 answers the issue.
- PRs are drafts labelled `intake`. CI is the full gate. The policy grant `github-merge: autonomous` since 2026-10-19 (`8d10621666`, "process(policy): authorize reviewed autonomous merges") lets agents merge.
- Commit subjects show the shift. "intake/issue"-type subjects: Aug 7, Sep 27, Oct 1,200, Nov 551, Dec 81. Campaign-type subjects: Sep 419, Oct 72, Nov 1, Dec 0 (awk classifier over `git log --format='%ad %s'`; approximate).

**Sizing.** Regime 1 sized work by clock: 30-minute slices, four-hour checkpoints, 2–12-hour integrated PRs (OR-6, OR-9). Regime 2 sizes by compute cap ("the owner's 40 CPU-hours where the pass sets none", result-import.md line ~60) and by stacked "layers" (issue #544 lists layers 1–5 of one intake pass as separate PRs).

**Unit of work 1, intake of issue #1163, end to end.**
1. Intent. External contributor JoostdeWinter files https://github.com/jlevy/squares/issues/1163 (exact sides at n = 146 and n = 293).
2. Tracking. The bead "Import Joost de Winter … (#1163)" (`is-01m9cjtf6pgph8psae6jyb7k69`, label `result-import`, delegate `r1163`) is created 2026-12-09 05:01Z. A coordinator bead `think-t610` owns the registration.
3. Agent work. Commit `d650f092ea` (2026-12-09, "intake(think-t610): register T-376 (n=146) and T-377 (n=293) exact sides (#1163)") is followed by `916e42fac4` ("fix(intake): clean prose ceremony, refresh STATUS/SYNOPSIS …") after `check_prose_ceremony` found problems.
4. Review. The Stage 4 clean-room review lives at `docs/project/reviews/review-2026-12-08-de-winter-1163-n146-n293.md`. A second, parallel blind lane (r1163) did the same review on branch `claude/intake-2026-12-09-review-1163`, which was not merged. Its bead note reads: "No pull request was opened from this lane: draft PR 1170 … already carries a stage 4 review and T-376/T-377 … Left open on the coordinator's instruction."
5. Merge. https://github.com/jlevy/squares/pull/1170 merged 2026-12-09T09:47Z with checks "31 passed, 0 failed, 40 skipped". The body follows the template: cost first, then dispositions (`retire-success`). Its only comment is Qodo's "trial has ended" notice. No GitHub review.
6. Follow-up. An agent posts the reply on #1163 (the issue's sole comment, authored as `jlevy`) and closes it. https://github.com/jlevy/squares/pull/1174 then records the "Stage 7 reply receipts" in `result-requests.yaml`; its "Selected next entry" is to close `think-t610` and `think-9kgh` after `check_bead_tree --before-close`.
7. Human involvement. No human action is visible in the repository. Inferred: the owner said "run the intake" and possibly gave the merge word, though `github-merge: autonomous` makes even that optional.

**Unit of work 2, PR #64, regime 1.** https://github.com/jlevy/squares/pull/64 (merged 2026-08-31) opens with a generated cost table: 1,226 agent turns, 739 tool calls, 1.05M generated tokens, 279M cache reads, 2.5 h wall, "from 5 rollups (the session log plus four read-only investigators)". Then "Session-049, taken in agenda-009's own order", with BC-085/087/086/088/089 dispositions. The body notes a queue-state drift it repaired: "`BC-085` and `BC-087` had landed … while the agenda still advertised both as ready — the `D-374` failure shape one agenda later."

## Findings by problem

### P1 Cannot tell what is done

- What they do. Status is a generated view of schema-validated records, checked in the gate.
  - The CURRENT-RESEARCH-STATUS block in SYNOPSIS.md@06756c7 (around line 575) gives the counts: 43 agendas "20 active; 16 completed; 6 paused; 1 superseded"; 443 commitments; 186 sessions; 283 hypotheses by verdict; 246 experiments; 378 frontier results.
  - The product-level checklist is `packing/frontier/STATUS.md`, generated by `devtools.render_research_tables`: one row per n ≤ 324 with reported and verified bounds, formal status, verification origin, gap and reviewed date.
  - The "Current research readiness" table (SYNOPSIS lines 770–832) gives, per layer, "Safe use now | Blocking boundary or next gate | Owner".
  - "What Is Built" uses three states: built, built-not-admissible and unbuilt (SYNOPSIS line 4489).
  - Every whole result carries a rung (V0–V5, C0–C5) and a significance score (S1–S5).
- Evidence the view is checked. `check_synopsis.py` docstring: "Fifteen checks … 11. the current research-status roll-up matches its source records and generated ledger … 13. the cold-start handoff agrees with the latest terminal session and its next entry".
- Where it breaks.
  - The counts are accurate and stale in meaning. "20 active" agendas and "Commitments … 20 in progress" describe a structure that has had no new session since 2026-10-07 (`a01f9adf5a`) or agenda since 2026-10-10.
  - "Current Handoff" (SYNOPSIS line 2255) still says agenda-046 is "paused pending launch" and "The next entry is W10 launch selection". The plan it cites says "**Status:** Suspended. Owner decision of 2026-10-13: new s(17) work is suspended pending Overbeck's proof" (`docs/project/specs/future/plan-2026-10-10-n17-eight-hour-proof-block.md`@06756c7, lines 1–20).
  - Inferred: check 13 compares the handoff with the latest session record, not with owner decisions or plan status. When work moved out of the session/agenda machinery, nothing kept the handoff current.
  - The live work queue (intake) is visible only by running `make intake` or reading open issues with `blocked:*` labels, not in SYNOPSIS.
- The problem shows. Postmortem `docs/project/postmortems/postmortem-2026-10-05-orphaned-catalogue-intake.md`: three catalogue results sat as `pending_catalogue_intake` "from 2026-09-30 until the owner asked about them on 2026-10-05" (D-519).

### P2 A fix keeps coming back

- What they do. Every defect is logged with `regression:` (the check that now stops it) and `recurrence_of:`.
  - defects.md@06756c7 "The short version": "121 fixes left no regression check behind. That list is the best predictor of what comes back", followed by about 85 recurrence pairs (for example "D-017 repeats D-010 … D-395 repeats D-358, D-397 repeats D-358").
  - `packing/defects.yaml`@06756c7 has 87 `recurrence_of:` fields among 523 entries (16.6%) and 149 `regression: none`.
  - `devtools/check_regressions.py` docstring: "Regression checks, each naming the defect it exists to prevent … D-010 and D-017 are the same mistake made twice, six days and two authors apart, because the first fix had none."
  - The detector table counts gate 83 and review 306, and states that the gate caught "none of the 109 soundness defects". Verified: of 109 `class: soundness` entries, `detected_by` is review 83, inspection 14, control_cell 8, drift_check 2, design 1, pre_registered_rule 1, gate 0.
- Worked example. D-358 (an unattended run misread its clock by a factor of four and stopped early) was marked "None automatic", recurred as D-386, and then got `devtools/check_session_clocks`. D-395 (a run stopped on a budget it set itself) recurred again and became rule OR-8.
- Instruction-level recurrence. AGENTS.md@06756c7 (Build & Test) says a wrong-interpreter `SyntaxError` claim "has caught four sub-agents" (D-397, OR-2: "Three for three is not bad luck").
- Cost. Logging nearly stopped once the regime changed: 417 defects dated August, 92 September, 13 October, 1 November; the last change to defects.yaml was 2026-11-12. SYNOPSIS.md is the file most touched by `fix`-prefixed commits (126). Next are `validate.py` (80), `release.py` (77) and `results.yaml` (76) (`git log -i -E --grep='^fix' --name-only`).
- Where it breaks. Inferred: defects found in the intake regime (prose ceremony, News omissions) are recorded in postmortems and commits rather than in the log, so the recurrence statistics cover mostly August–September.

### P3 Deferred things vanish

- What they do.
  - `check_bead_tree.py` (gate step) enforces: "No open bead sits under a closed parent"; "No two open beads under one parent share a title"; and "Every deferral a record declares names a bead that is still open".
  - The intake sweep "exits nonzero while any item lacks an open bead to own it, its bead has gone quiet (no update in 7 days …)" (result-import.md line ~33).
  - ideas.md keeps a "Dead ends" section: "Killing: never delete a row."
  - The PR template requires "Deferred candidates" and a disposition per row: `defer-dependency`, `continue`, and so on.
  - Owner decisions are batched in GitHub issues with checkboxes and `blocked:owner-decision` (21 issues), for example https://github.com/jlevy/squares/issues/543.
- The problem shows, with the fixes that followed.
  - postmortem-2026-10-05 ("Three Catalogue Intakes Nobody Owned").
  - postmortem-2026-10-22-results-without-news.md: "News was built on 13 to 16 October, and announcing results on it was never made anyone's job … No bead, no step of the intake pass and no tool owns that next change". 26 S3+ results landed without News. The fix is a records-tier failure while a News item is owed.
- The problem still shows on tbd-sync (awk over bead front matter).
  - 350 beads are `in_progress`; 290 of them were last updated in October or earlier (2 Aug, 16 Sep, 272 Oct). 1,201 are `open`, 1,065 of them last updated in October or earlier (front-matter `status:` and `updated_at:` of each bead file).
  - Temporary relaxations become permanent: OR-14 makes the PR-wall budget "advisory under `think-g4n9` … until that bead holds them at or under 180 seconds". That bead is still `open`, last updated 2026-10-06. Its sibling `think-be1s` is open since 2026-10-01.
  - The human-oversight decision RR-1 on #543 has been open since 2026-10-12 (the issue is titled "Owner decisions from the 2026-10-11 intake pass").
- Cost. 7,964 tbd-sync commits, about 0.6 per main-branch commit. An `outbox` mechanism was cleaned by hand at least three times on 2026-10-07 (`7f684078d6`, `c0b1a63749`, `e64676d582`, "chore: drain follow-up outbox after verified native sync").

### P4 The instructions keep growing

- What they do.
  - AGENTS.md says the process lives elsewhere: "How work is conducted is not in this file … the summary above is the whole of what belongs here". It carries a one-line-per-rule summary generated from operating-rules.md by `devtools.render_operating_rules`, drift-checked in the gate.
  - On 2026-08-29 rules OR-4 to OR-6 moved out of AGENTS.md (`379f2d7c16`, "so that file is shorter than before despite gaining three rules"). Six minutes later `07adca82a0` ("process: cut the operating rules to what an agent would not already do") deleted 121 lines and added 75.
  - OR-15 makes process revision scheduled: "Between those blocks, follow the process where it is inconvenient and record the friction with evidence, rather than routing around it in the moment".
- Evidence of growth (line counts in the instruction file history below).
  - AGENTS.md went from 36 lines (2026-07-13) to 113 (08-22), 198 (08-31), 238 (09-15), 325 (09-30), 382 (10-15) and 390 (11-02), about 11×.
  - operating-rules.md went from 221 (08-31) to 554 (09-07), 764 (09-30) and 951 (10-31).
  - Rules accrete one incident at a time. OR-8 cites D-395, OR-12 cites D-466, and OR-19 was added on 2026-10-13 and amended twice that day (`754253f22e`, `968f08d521`, `0436f7b908`).
  - About a third of AGENTS.md is tool-installed blocks: tbd (with policy grants), flowmark and pprose, each between BEGIN/END markers with a `format=` version.
- Where it breaks. Rules are written and not followed. A commit dated 2026-09-22 (`6cce509f8a`) records "the efficiency block OR-12 was seventeen terminal blocks overdue for". OR-12 itself concedes "Nothing schedules this, and nothing can." OR-1 measured its own violation rate (954 of 3,416 tool calls, 27.9%, one-off code) and chose not to gate it.
- Since 2026-10-26 no instruction file has grown much, and none shrank. Inferred: they stopped growing because the campaign regime stopped, not because of a pruning practice.

### P5 Cannot tell which part a change belongs to

- What they do.
  - Defects carry `layer:` (engine 11, quench 23, verifier 15, record 162, tooling 196, docs 116; defects.md).
  - conventions.md §9 "Layers That Must Not Blur" pins validity to `sqpack`.
  - Code is placed by maturity, E0–E3 (development.md line 103).
  - "Every declared path in the record is repository-relative … A packing-relative path in any of those places is a bug" (AGENTS.md, Architecture Overview).
  - Workflow IDs W1–W10 classify the kind of change, and each PR groups changes "by purpose".
- Evidence that it matters. Most defects are not in the mathematics: record 162 + tooling 196 + docs 116 = 474 of 523. Inferred: most of the work is bookkeeping about results rather than the results.

### P6 Decisions do not persist

- What they do.
  - Decisions are written into the rule text with their date and cost, so a future agent "inheriting a rule it finds pointless has somewhere to check what the rule was for" (operating-rules.md, General Principles). Examples: "The owner specified the OpenAI and Claude choices during the PR 127 handoff review on 2026-09-08" (OR-2); "Added that day at the owner's request" (OR-3); "The owner set this on 2026-10-03" (OR-16).
  - epistemics.md keeps "What Changed on 2026-09-30", recording the ladder change, its effect, and that "Dated prose … describes the ladder in force when it was written".
  - `check_prose_ceremony.py` quotes owner statements verbatim as its rationale ("The owner, on 2026-10-01 … 'Hashes can be recorded at the point of ingestion but should not appear in text.'").
  - Corrections preserve the original and add a dated correction (conventions.md §7).
- There is no separate ADR directory. Decisions live in rule documents, review documents, epistemics, and owner-decision issues (#543).
- Where it breaks. Decisions taken in issue comments (for example "The owner's decisions of 17 November 2026 settle three of its lines", #543 comment) are reflected in records, but the SYNOPSIS handoff does not reflect the 2026-10-13 suspension (P1).

### P7 The product drifts from the intent

- What they do.
  - Intent is written as principles and success criteria. README "Operating Principles": Correctness (veto), Process, Insight, Efficiency.
  - The campaign question in ideas.md: "the map is the deliverable … records as corollaries".
  - Each claim gets a classification ladder. Hypotheses are pre-registered: "The hypothesis, criterion, regime, budget, and stop rule are fixed before measurement" (README "The Autonomous Work Loop").
- Drift visible in the documents (Inferred).
  - ideas.md@06756c7 still says "the map is the deliverable", and SYNOPSIS still says "a validated map of terminal components is the intended deliverable, and records are corollaries" (SYNOPSIS line ~826).
  - README since 2026-10-11 (`ef3aa2849c`, "Rename the site to The Squares Project") describes "a full archive of every known result".
  - The readiness table at HEAD still marks the basin atlas "not admissible" and the unattended numerical runner "**NO-GO**", and the work no longer pursues either.
  - The intent changed (owner decision 2026-10-13 to suspend n = 17 work; the register replaced the campaign as the product). The stated intent documents were not rewritten.

### P8 Documents drift from the code

- What they do. Drift-checking is the most developed practice here.
  - Every generated view carries a `GENERATED by …` banner and is rebuilt and compared in the gate (`check_generated_markdown` makes such files exempt from flowmark).
  - `check_synopsis` (15 checks), `check_readme` (6 checks, including "The layout tree matches the directory" and "README … may not repeat a numeric aggregate owned by `defects.yaml`"), and `check_documentation` (document-map coverage, lifecycle, footers, links).
  - conventions.md tags each rule `[checked]`, `[checked: hook]`, `[checked: differential test]` or `[convention]`. §11 "What the Gate Actually Enforces" lists the enforced set.
  - Claim documents in SYNOPSIS carry the rule that "the artifact is authoritative where the two differ. `devtools.check_synopsis` enforces that in the gate." OR-7 and W8 require reader documents to agree before a result lands.
- Doc claims checked against the repository at HEAD, all holding.
  1. AGENTS says the OR summary is generated from the 19 rules; both files list OR-1..OR-19.
  2. conventions §11 says skills are "mirrored between `.agents` and `.claude`"; `ls-tree` blob hashes are identical.
  3. AGENTS says the allowlist in `packing/devtools/embedded-javascript.yaml` "is empty"; `allowlist:` has no entries.
  4. defects.md says 523 and yaml `count: 523`; the README claim "No soundness defect in the log was caught by [the gate]" also holds.
- Where it breaks.
  - Doc-to-doc and doc-to-decision drift is not caught: the Current Handoff versus the suspended plan, and the intent statements versus the README (P1, P7).
  - 29 of 34 "active" specs were last changed in October, and `plan-2026-08-23-overnight-cartography-run.md` is still under `active/`.
- Cost. 3,095 of 12,745 commits (24%) touch SYNOPSIS.md, README.md, development.md or document-map.yaml. SYNOPSIS alone: 1,776 commits.

### P9 Work is badly sized or handed out

- What they do.
  - OR-2 sets three to five sub-agents. Model and effort come from a task table, named in every dispatch.
  - OR-6 caps slices at 30 minutes, with parallel lanes "disjoint in deliverables and in files" and a `parallel_group` in the agenda.
  - OR-10 lets a session continue across a Claude↔Codex or Linux↔macOS handoff.
  - OR-19 requires a confirmed bead owner: `tbd start <id> --as <unique-agent-name> --json`, then read `claimed` and `skipped`, "since a skipped claim also exits zero". For delegated work, "the coordinator claims the assigned beads under the worker’s name" (both quotes from the OR-19 pointer in AGENTS.md@06756c7 lines 53–56; operating-rules.md OR-19 says the same in other words).
  - OR-4: "Take the next slice from the handoff, not from the backlog … `tbd ready` mixes in the historical backlog".
  - Generated subagent tiers live in `.claude/agents/tbd-*.md` and `.codex/agents/*.toml`.
- The problem shows.
  - D-025: "Two bead trees claimed the same spec phase after the plan was rebuilt … An arriving agent could not tell which tree was live" (the origin of `check_bead_tree`).
  - The unmerged duplicate review lane for #1163 (How work flows).
  - 350 `in_progress` claims, mostly stale.
  - OR-10's origin: a matched handoff was "provisionally stopped" and "the owner had to clarify".
  - D-358 and D-395: unattended runs stopped early.
- Cost. One coordinator does all integration. Delegation is heavy: session records show operators such as "Codex senior review sub-agent", "/root/astra_strategy; GPT-6 Astra xhigh".

### P10 Cannot trust the output

- What they do. A formal trust ladder.
  - epistemics.md "No Blind Trust": "Every rung from 4 up names the human who examined the work … A kernel check, a passing certificate replay and an AI review are evidence; a human reading them is what turns evidence into a rung."
  - V4 needs "two retained adversarial AI reviews by distinct reviewers … plus a retained human oversight record".
  - Intake Stage 4 uses two lanes "that share no context". Reviews are "blind clean-room", with frozen findings pushed (and hashed) before reading the PR (bead note for #1163).
  - OR-2: "A sub-agent's report is evidence, not a verdict".
  - Negative controls (`run_negative_controls.py`, `controls.yaml`) must "fire" for checks to count.
  - `check_pr_description` refuses unstructured PR bodies.
- What the human reads.
  - On 2026-09-30 the owner raised the bar, and "Every result that held `V4` moved to `V3` … because no retained record of human oversight existed" (epistemics.md "What Changed on 2026-09-30").
  - At HEAD, `results.yaml` has 335 results at V3 and 43 at V0, none at V4 or V5, and `reviewer_kind: ai` on every review record (337), human 0 (grep over `packing/frontier/results.yaml`@06756c7).
  - Issue #543 has been open since 2026-10-12: "RR-1 … One human oversight record would move 14 entries … to V4/C4 at once". Still unchecked.
  - The `human-review` label has 0 issues. GitHub review count is 0 on all PRs. Qodo was tried for roughly PRs #860–#900 and lapsed (P12/abandoned).
- Inferred: the human reads owner-decision issues and spot-checks the site. The system records honestly that human oversight is the rung it cannot reach.

### P11 Overwhelm over time

- What they do.
  - "An agent that wakes up reads what has been done and what comes next, because both are written down, and that is the whole mechanism" (OR-12).
  - Owner input is funnelled into batched decision issues with `blocked:owner-decision` (21) and `blocked:owner-reply` (2).
  - The intake runs only "when the owner asks for one", never on a schedule.
  - PR bodies lead with cost and dispositions so the owner can judge without reading diffs (OR-9).
  - The policy grant moved merges from `confirm-session` to `autonomous` on 2026-10-19.
- The problem shows.
  - Volume: 12,745 commits in 99 days; 475 review documents; SYNOPSIS at 1 MB with an 860-line "Current Handoff" and a 1,374-line "Handoff Record".
  - OR-11's origin: after a ten-hour agenda, "The operator then had to ask what actually changed, why the scientific work did not complete … Those are not optional questions".
  - OR-12's origin: CI went from 499 s to 1,369.60 s for six days, "found by an operator noticing that a wait had got long".
  - Inferred: the campaign apparatus (agendas, sessions, W10 closeouts, idea board, defect log, operating rules) stopped being maintained at about the time the project pivoted (mid-October). That fits an apparatus too heavy to sustain alongside a new workload, but no commit says so.

### P12 Document sprawl

- What they do.
  - A document map registers every durable document by role and lifecycle (151 entries; `check_documentation` enforces coverage and that "a project document sits where its kind says", `136b0160b4`).
  - Specs are filed by lifecycle (`2a8ce4aeab`, 2026-10-13: "active/ goes from 55 plans to 21 …").
  - README has a "Where the Contracts Live" table naming one owner per topic.
  - Handoffs moved from `docs/project/handoffs/` (last 2026-09-22) into SYNOPSIS sections.
  - `pprose-common-edit` and de-slop passes run at block boundaries (OR-7).
- The problem shows.
  - Markdown files added (excluding `packing/resources`): Aug 447, Sep 1,186, Oct 871, Nov 158, Dec 37.
  - The "one screen" idea board is 1,329 lines.
  - TUTORIAL.md fell from 1,592 lines (2026-09-30) to 385 (2026-10-15), with TUTORIAL-ADVANCED.md (2,173) split out.
  - development.md is 3,157 lines. The README "Where the Contracts Live" table has 14 owners.

### Other: Unattended-run stopping and clock honesty

- D-358, D-386, D-395 and OR-8: "Under an open-ended mandate … only three things end a run: the user says so, an external blocker makes progress impossible, or the work is genuinely exhausted." The continuity trigger must be recurring, and "Deleting that trigger requires the user to ask".
- `check_session_clocks` refuses session records with impossible timestamps.

### Other: Cost accounting as a management signal

- OR-9: every PR leads with "what the branch cost", generated from harness telemetry (`resource-usage/*.yaml`, 595 files). The cost is shown in three columns, never "collapsed to one number".
- OR-14 sets a 2–2.5-minute PR-cycle target and records per-step timing registers.

No evidence found for: (none; every problem P1–P12 has evidence).

## Intent and status: the hypothesis

Partly found, with a clear record of how it decayed.

- Intent and decisions written down. README Operating Principles; the campaign question ("the map is the deliverable"); pre-registered hypotheses (H-NNN) with fixed criteria; the epistemics ladder, which states what each claim must have to stand at each rung; owner decisions in OR texts and in issue #543.
- Checked against the product. Each result's rung is derived by a checker from retained evidence and reviews (epistemics.md "Enforcement and Register"). Per-hypothesis verdicts are derived in `ledger.md`. The "What Is Built" built / built-not-admissible / unbuilt table and the "Current research readiness" table map each intended capability to its state and blocking gate.
- Checklists that show where things stand.
  - `packing/frontier/STATUS.md`, one row per n with reported versus verified bounds and the gap.
  - The CURRENT-RESEARCH-STATUS counts.
  - Owner-decision issues with checkboxes (#543), and tracker issues with checklists of layers and beads (#544).
  - The PR template's per-row dispositions (`retire-success`, `defer-dependency`, …).
- How it worked. Very well at the result level: every one of 378 results has a derived, checked status, and the 2026-09-30 demotion shows the checklist forcing honesty. Poorly at the intent level. When the owner's intent changed (suspension of n = 17 work on 2026-10-13; the public register as product), the intent documents (ideas.md campaign question, SYNOPSIS deliverable statement, readiness table, Current Handoff) were not revised, and no check compares them with owner decisions. The status counts still report "20 active" agendas that nobody works on.
- Inferred lesson: status generated from records stays true only for the records that are still being written. Checks covering intent need a check that the intent itself is current.

## Instruction files in detail

| Date (first-parent HEAD) | AGENTS.md | operating-rules.md | conventions.md | epistemics.md | SYNOPSIS.md | README.md | development.md |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-07-13 | 36 | — | — | — | — | — | — |
| 2026-08-24 | 113 | — | — | — | — | 28 | — |
| 2026-08-31 | 198 | 221 | 547 | — | 3,211 | 699 | 493 |
| 2026-09-07 | 235 | 554 | 658 | 145 | 4,395 | 630 | 1,027 |
| 2026-09-15 | 238 | 630 | 662 | 145 | 5,466 | 695 | 1,186 |
| 2026-09-30 | 325 | 764 | 694 | 278 | 7,072 | 862 | 1,580 |
| 2026-10-15 | 382 | 914 | 764 | 832 | 8,227 | 580 | 2,769 |
| 2026-10-31 | 382 | 951 | 782 | 849 | 8,459 | 584 | 3,093 |
| 2026-12-09 | 390 | 951 | 782 | 849 | 8,738 | 589 | 3,157 |

(Command: `git rev-list -1 --first-parent --before=DATE HEAD` then `git show C:FILE | wc -l`. The table cites SYNOPSIS and development.md because AGENTS.md routes agents to them.)

- Structure of AGENTS.md@06756c7.
  - Generated tbd block, about 50 lines: commands, the instruction to "operate tbd on the user's behalf", and policy grants recorded 2026-10-19.
  - Repository rule on confirming bead claims (OR-19 pointer).
  - Generated OR-1..OR-19 summary.
  - Build & Test: the Python 3.14 trap; five fresh-clone preconditions; the validation-tier command table; the intake pointer.
  - JavaScript/CSS floor; Markdown formatting rules (with measured reasons for exclusions); Architecture Overview; Conventions & Patterns.
  - Generated flowmark block; generated pprose block.
- CLAUDE.md is a 3-line `@AGENTS.md` include. Skills are installed by tools (tbd, pprose, flowmark, softschema) and mirrored to `.claude/` and `.agents/`, with the mirror checked. Subagent tier files are generated by `tbd setup` for both Claude and Codex.
- Layering. AGENTS.md is the always-loaded index. operating-rules.md holds how to work, conventions.md the shape of outputs, epistemics.md the claim standards, development.md commands and tiers. SYNOPSIS holds state and handoff. The runbooks (result-import.md 2,008 lines, campaign README, W8/W9/W10) hold procedures. tbd guidelines and shortcuts load on demand (`tbd guidelines …`, `tbd shortcut …`; the `docs_cache` in `.tbd/config.yml` lists about 100 guideline and shortcut docs).
- Kept small by:
  - moving procedures out (2026-08-29 `379f2d7c16`);
  - "cut the operating rules to what an agent would not already do" (`07adca82a0`, 121 lines deleted, 75 added);
  - generating the summary;
  - stating "How work is conducted is not in this file".
- Not kept small because each incident adds a paragraph of evidence ("the citation is the argument", operating-rules.md preamble). The Build & Test section carries extensive failure explanations, for example the uv/interpreter chain written after the 2026-09-22 fresh-clone failure.

## What the human reads and what is trusted

- The owner reads:
  - owner-decision issues (#543 and the 21 `blocked:owner-decision` items);
  - PR cost and disposition blocks;
  - the site (Inferred from "Check deployment before claiming publication" and postmortems that start with "the owner asked about them").
  The owner intervenes by message: OR texts record "at the owner's request" and "the owner explicitly selected".
- The owner does not read or approve code. Zero GitHub reviews on 873 PRs. Merges are autonomous since 2026-10-19 under a recorded grant. Agents post issue replies under the owner's account (each ends "Generated by Claude Code", #543).
- What is trusted:
  - Machine replay with negative controls, plus two independent AI reviews (V3/C3).
  - What is not trusted without a human: V4 and above (zero results). External reports start at `assurance: reported`.
  - "Results that look unusually good receive the strongest challenge because many soundness defects have pointed in that direction" (README "Defects and Corrections"): 85 of 109 soundness defects were "flattering" (defects.md).
- Gates:
  - pre-commit (flowmark, biome, table-cell check);
  - `packing-validate` tiers;
  - a hosted PR surface of seven jobs;
  - the deferred "deep gate" (27–37 min, OR-3);
  - branch-mergeability;
  - `check_pr_description`, run by the PR shortcut and not by CI.

## How practices changed over time

- 2026-07-13: tbd initialized (`cea2e53aad`); AGENTS.md 36 lines, all tbd.
- 2026-08-22:
  - The project restarts as square packing.
  - Flowmark and lefthook auto-format (`6f5c870d37`).
  - The experiment-loop skill is ported in (`4f2fbb8f1f`).
  - The campaign record (ideas.md, hypotheses, series) appears.
- 2026-08-23: defect log, SYNOPSIS, first handoffs and postmortem (soundness class). D-025 leads to the bead-tree check.
- 2026-08-24: workflow entry points defined (`74e6beeb84`); CI `packing-validation.yml`.
- 2026-08-25: document map; pprose skills.
- 2026-08-28: docs hoisted to the root; unrelated reports moved out (`c9fae9eb11`, `c41346f830`).
- 2026-08-29: operating-rules.md created and generated into AGENTS (`379f2d7c16`), then cut the same day (`07adca82a0`). OR-7.
- 2026-08-30/31: OR-8 (unattended stop), OR-9 (cost-first PRs), epistemics ladder (`d976e9f3c5`).
- 2026-09-02: W8–W10 post-agenda workflows; PR template (`e86bdf263c`).
- 2026-09-05: OR-12 to OR-15 (efficiency cadence, CI coverage, cycle time, scheduled process revision).
- 2026-09-08: OR-2 model and effort routing table; OR-3 CI beside research; parallel-lane agendas (Agenda 030).
- 2026-09-17: PR-wall budgets made advisory under `think-g4n9` (still open at HEAD).
- 2026-09-21/22: OR-17 wall ceilings; the fresh-clone bootstrap check, run with OR-12 "seventeen blocks overdue".
- 2026-09-30: epistemics ladder re-based; all V4 demoted to V3 for lack of human oversight.
- 2026-10-01 to 05: result-registration issue template; result-import process; intake postmortem (D-519).
- 2026-10-03/04: policy grants recorded in AGENTS; OR-16 and OR-18 (no hash-binding; bulk data out of Git).
- 2026-10-11/13:
  - Site renamed "The Squares Project" (`ef3aa2849c`).
  - Owner suspends n = 17 work.
  - Specs filed by lifecycle (`2a8ce4aeab`).
  - OR-19 bead ownership.
  - Last agenda (10-10) and last session record (10-07).
- 2026-10-19: `github-merge: autonomous` (`8d10621666`).
- 2026-10-22: postmortem "results without news". Last edits to operating-rules and conventions.
- About 2026-10-31 to early November: Qodo PR review trial (PRs about #860–#900); billing-blocked by #950.
- 2026-11-12: last defect-log change.
- November–December: intake and register work only; root governance documents frozen; SYNOPSIS, development.md and runbooks still edited.

## Tried and abandoned

- **Agenda, session and W10 research-campaign machinery.**
  - Introduced 2026-08-22/24; agendas, sessions and W8–W10 added 2026-09-02.
  - Dormant since 2026-10-07 (last session) and 2026-10-10 (last agenda). Never formally retired: 20 agendas still "active" in the generated status.
  - Replaced by the result-import process (Stages 0–7) driven by `make intake`.
  - Reason: Author says (plan status line) the owner suspended n = 17 work on 2026-10-13 "pending Overbeck's proof … which likely subsumes it". Inferred: external contributors outpaced first-party research, and the product became the register.
- **Dated handoff files** (`docs/project/handoffs/`). Introduced 2026-08-23, last 2026-09-22. Replaced by "Current Handoff" and "Handoff Record" sections in SYNOPSIS. Reason not stated. Inferred: one place for an arriving agent, as OR-4 cites `SYNOPSIS.md#current-handoff`.
- **Enforced PR-wall regression budgets.** Enforced from about 2026-09-15; advisory since 2026-09-17 (`think-g4n9`) and 2026-10-01 (`think-be1s`), because hosted-runner variance (2.3× on identical code) failed green runs (OR-14 text). Meant to be temporary; still open.
- **Qodo review bot.** Active about PRs #860–#900 (#860 merged 2026-10-31); billing-blocked notices on #950, #980, #990, #1000, #1100, #1170 and #1174. Only 2 commits mention it (`91eb50681d`, `d99e75bd27`). Reason: trial ended (bot comment text). Nothing replaced it; review stays with agent lanes.
- **The `confirm-session` merge policy.** Replaced by `autonomous` on 2026-10-19 (`8d10621666`). No reason in the commit.
- **Defect logging as a running practice.** 417 entries in August, 1 in November; last change 2026-11-12. Not formally dropped. Postmortems and review documents carry newer failures.
- **The V4/C4 machine-verification meaning of rung 4.** Used 2026-08-31 to 2026-09-30, then re-based to require human oversight, which has not been supplied since.

## Claims versus evidence

- Author says, SYNOPSIS@06756c7: "Every number here also appears in a schema-validated artifact … `devtools.check_synopsis` enforces that in the gate." Backed for numbers: 15 checks are registered in `validate.py` around line 3921. Not backed for prose state: the Current Handoff contradicts the suspended plan.
- Author says, ideas.md: "This page is the whole idea space on one screen." Not backed: 1,329 lines.
- Author says, OR-12: one efficiency block every four to eight blocks. Not followed: "seventeen terminal blocks overdue" (`6cce509f8a`).
- Author says, OR-14: the PR-cycle target is 2–2.5 minutes, with three as the outer edge. Its own enforcement is advisory, and the bead to restore it has been open since 2026-10-06. Thin: hosted run times after September were not measured here.
- Author says, epistemics "No Blind Trust": every rung of 4 or more names a human. Backed: no result holds V4 or above, so the rule is enforced by absence.
- Author says, README: "No soundness defect in the log was caught by [the gate]." Backed (counts in P2).
- Author says, AGENTS: the embedded-JS allowlist is empty, and skills are mirrored. Both backed.
- Scout said "cursoragent 142" and "jlevy 4,590 + Joshua Levy 85". Both match `git shortlog`. The scout called the human share "tiny team: jlevy"; this study adds that most untrailered "Joshua Levy" commits are probably Codex (Inferred), so the human share of authorship is unknown and probably small.

## Costs, limits, and what does not transfer

- Cost.
  - Management tooling outweighs the library: `packing/devtools` is about 474k lines of Python against about 66k in `packing/src`, though devtools also holds case-specific mathematical checkers.
  - About 24% of commits touch the four overview and contract documents.
  - tbd-sync runs to 7,964 commits.
  - The CI workflow files total about 6,700 lines.
  - The owner's attention is the binding constraint: one oversight record has been pending for two months.
- Suits: a domain where truth is checkable by machine (exact arithmetic, certificate replay, proof assistants), so an agent's claim can be refused mechanically; and an owner with a strong epistemic standard who wants an auditable public record and can afford very high agent throughput.
- Does not transfer well.
  - Products whose correctness is a matter of taste or user behaviour: there is no replayable certificate.
  - Owners who cannot sustain the process. The campaign apparatus fell silent within about seven weeks of its peak, and its status views kept reporting a dormant structure as "active".
  - The generated-view-plus-drift-check pattern transfers widely. Clock-based slices and multi-hour unattended loops depend on harness specifics (recurring triggers, session telemetry).

## Notable excerpts

- operating-rules.md@06756c7, preamble: "Each rule below is here because it was broken and cost something; the citation is the argument."
- operating-rules.md, OR-4: "`tbd ready` mixes in the historical backlog, so it informs a coordinator checkpoint but is never the queue."
- operating-rules.md, OR-12: "**An agent that wakes up reads what has been done and what comes next, because both are written down**, and that is the whole mechanism."
- operating-rules.md, OR-15: "Friction noticed during a research slice is an input to the next efficiency block, not a licence to change the rules mid-slice."
- operating-rules.md, OR-2: "A sub-agent's report is evidence, not a verdict … a report can be right about five real defects and confidently wrong about a sixth."
- defects.md@06756c7: "**the automated gate caught 83 of 523, and none of the 109 soundness defects.** Gates confirm what you already thought to check."
- defects.yaml D-017: "The same defect as D-010, made by the reviewer who had raised it against someone else's work hours earlier … D-010 was fixed with no regression check, and this is what that costs."
- check_bead_tree.py docstring: "A closed epic is a statement that its line of work is over; an open child under it is work nobody will list."
- epistemics.md: "A kernel check, a passing certificate replay and an AI review are evidence; a human reading them is what turns evidence into a rung."
- postmortem-2026-10-22: "News was built on 13 to 16 October, and announcing results on it was never made anyone's job."
- AGENTS.md: "How work is conducted is not in this file … the summary above is the whole of what belongs here."
- Commit `379f2d7c16` (2026-08-29): "the lesson for each already existed somewhere nobody reads before acting".

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
| --- | --- | --- | --- | --- |
| Generated views with drift checks in the gate (defects.md, ledger, status tables, OR summary, CHANGELOG) | P1, P8 | 2026-08-23 | In use | defects.md banner; `check_generated_markdown.py`; `render_operating_rules --check` in `validate.py` |
| SYNOPSIS reconciled against records (`check_synopsis`, 15 checks) | P1, P8 | 2026-08-23 | In use; misses prose state | `packing/devtools/check_synopsis.py` |
| README checked against the directory (`check_readme`) | P8, P12 | 2026-08 | In use | `packing/devtools/check_readme.py` |
| Rules tagged `[checked]` or `[convention]` | P8, P10 | 2026-08-22 | In use | conventions.md §9–11 |
| Defect log with detector, layer, regression, recurrence_of | P2, P5 | 2026-08-23 | Nearly dormant (last 2026-11-12) | `packing/defects.yaml` |
| Regression checks labelled by defect id | P2 | 2026-08 | In use | `packing/devtools/check_regressions.py` |
| Operating rules, each citing the incident that caused it; generated one-line summary in AGENTS | P4, P6 | 2026-08-29 | Frozen since 2026-10-22 | `379f2d7c16`, `07adca82a0` |
| Scheduled process revision (efficiency block every 4–8 blocks) | P4, P11 | 2026-09-05 | Not followed (17 overdue) | OR-12, OR-15; `6cce509f8a` |
| Workflow entry points W1–W10 declared per phase | P5, P9 | 2026-08-24 | Dormant with campaign | README; `74e6beeb84` |
| Bounded commitments, agendas, session records with kill conditions | P1, P9, P11 | 2026-08-22 | Dormant since mid-October | `packing/campaign/agendas/`, `agent-sessions/` |
| W10 closeout selects exactly one next entry | P1, P7, P11 | 2026-09-02 | Dormant | OR-11; `review-planning-oversight.md` |
| Current Handoff in SYNOPSIS as the agent queue (not `tbd ready`) | P1, P9 | 2026-08/09 | Stale since 2026-10-13 | OR-4; SYNOPSIS line 2255 |
| Bead tree invariants plus every deferral names an open bead | P3, P9 | 2026-08-23 (D-025) | In use | `check_bead_tree.py` |
| Intake sweep fails while an item has no owner or its bead is quiet | P3 | 2026-10 | In use | result-import.md lines 25–60 |
| Owner-decision issues with checkboxes and `blocked:*` labels | P3, P6, P11 | 2026-10-12 | In use (RR-1 pending) | https://github.com/jlevy/squares/issues/543 |
| Tracker issues listing layered PRs and beads | P1, P9 | 2026-10 | In use | https://github.com/jlevy/squares/issues/544 |
| V/C/S/N ladder derived by checker; human oversight required for rung 4 | P10, P7 | 2026-08-31; re-based 2026-09-30 | In use; 0 results at V4 | epistemics.md |
| Two context-free validation lanes (replay plus blind review) | P10 | 2026-10 | In use | result-import.md Stage 4 |
| Cost-first PR template plus `check_pr_description` | P10, P11 | 2026-08-31 / 2026-09-02 | In use (shortcut, not CI) | OR-9; `.github/PULL_REQUEST_TEMPLATE.md` |
| Model and effort routing table for sub-agents | P9 | 2026-09-08 | In use | OR-2 |
| Confirmed bead claim (`tbd start --as … --json`) | P9 | 2026-10-13 | In use; 350 stale `in_progress` | OR-19 |
| Recurring continuity trigger; only the user ends an open-ended run | Other: unattended stopping | 2026-08-30 | Dormant with campaign | OR-8; D-395 |
| Document map with lifecycle, and specs filed by lifecycle | P12, P8 | 2026-08-25 / 2026-10-13 | In use; many "active" specs stale | `document-map.yaml`; `2a8ce4aeab` |
| Postmortems for process gaps | P3, P11 | 2026-08-23 | Occasional (3) | `docs/project/postmortems/` |
| Prose ceremony checker (no hashes or clocks in reader text) | P8, P12 | 2026-10-01 | In use | `check_prose_ceremony.py` |
| AI review bot (Qodo) | P10 | about 2026-10-31 | Abandoned (trial ended) | PR #900 comments; #950 onward billing-blocked |
| Autonomous merge grant | P10, P11 | 2026-10-19 | In use | `8d10621666` |

## Open questions and thin evidence

- The authorship of the 2,209 untrailered "Joshua Levy" commits is inferred, not proven. The human's own share of writing is unknown.
- The reason for the pivot from campaign to intake is documented only for n = 17 (the suspension of 2026-10-13). No document retires the campaign machinery. "Too heavy to sustain" is inference.
- CI wall times after September were not measured here (no Actions API timing pulled), so whether OR-14's target is met today is unknown.
- How much of the owner's attention goes to the site and decision issues versus other channels (chat with agents) cannot be seen. Owner instructions appear only as quotations in rule texts and records.
- tbd bead counts come from the first `status:` line of each bead file in a 15 MB dump. A grep over every `status:` line gives 356 `in_progress` and 1,202 `open`, because some bead bodies quote a parent bead's front matter.
- Line counts by language include one cat-file header line per blob and the `packing/resources` archive, so treat them as approximate.
- The issue and PR samples are small (4 issues and 4 PRs read in full). Review-bot dating rests on 17 sampled PR comment threads.
