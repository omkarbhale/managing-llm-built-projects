# 2389-research/orrery

A local-first "adaptive knowledge graph" service (FastAPI orchestrator, Python job worker, Next.js galaxy visualisation, Tauri desktop wrapper) that classifies documents into domains, refines extraction specs with an LLM "simmer" loop, extracts and normalises entities, and draws them as a galaxy; built almost entirely by one developer working through Claude Code.

## Studied

- URL: https://github.com/2389-research/orrery
- HEAD studied: `333fd14e559a9eb394ac4bf673d810b194940c47`, 2026-12-08 ("Merge pull request #149 from 2389-research/feat/session-subagents").
- Clone: full clone (API size 75,291 KB), `GIT_LFS_SKIP_SMUDGE=1`, at `/tmp/claude-1000/s/562493055157/scratchpad/repos/2389-research-orrery`.
- Date of study: 2026-12-09.
- Sources: git history (all 1,013 commits; message bodies read for about 40); every management file at HEAD (CLAUDE.md, docs/README.md, docs/adr, experiments/, contracts/, docs/active/future_work.md, docs/orchestrator/design.md, .github/workflows/test.yml, docs/superpowers/ headers and status lines); GitHub API: all 38 issues listed, 9 read in full (#7, #28, #35, #107, #112, #116, #119, #132, plus events and comments on #112); all 110 PRs listed and their bodies saved with `gh-axi pr view N --full`, then searched for patterns; reviewer logins pulled for every PR (`/pulls/N/reviews`); 11 PRs read in full (#17, #22, #27, #29, #89, #91, #123, #126, #141, #143, #145); check runs for #120–#123 and #141; the `main` ruleset (`/rulesets/18894383`); release list.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 823 tracked files; Python 61,976 lines in 398 files (tests included); TSX 8,529 lines in 63 files; JS 3,896; Rust 973; Markdown 47,619 lines in 219 files. Python bytes went from 241,700 (2026-04-01) to 2,800,753 (HEAD). Tests: 112 orchestrator test files (836 `def test_`), 81 worker test files (564) | `git ls-files -z -- '*.py' \| xargs -0 cat \| wc -l` and the same for other extensions; `git ls-tree -r -l <rev>` summed over `*.py` |
| Long-lived | First commit 2026-03-27 (35e8c52 "Initial commit"), last 2026-12-08. Commits per month: Mar 187, Apr 193, May 24, Jun 43, Jul 46, Aug 188, Sep 131, Oct 150, Nov 2, Dec 49 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 772 of 900 non-merge commits (86%) carry a `Co-Authored-By: Claude …` trailer. By month (trailered/total non-merge): Mar 126/147, Apr 177/214, May 18/20, Jun 34/38, Jul 20/42, Aug 116/153, Sep 112/115, Oct 133/135, Nov 1/1, Dec 35/35. 98 of 110 PR bodies end "🤖 Generated with [Claude Code]". Models named across time: Opus 4.6 → 4.7 → 4.8 → Opus 5 → Sonnet 5.5 / Opus 5.5 | awk count of `Co-Authored-By: Claude` in `git log --no-merges --format=%B`; grep over saved PR bodies. Scout said "77 of the latest 100"; the whole history measures higher at 86% |
| One person or tiny team | `sugi-chan` 869 + `Michael Sugimura` 102 (same noreply email, so the same person; the second name is on GitHub web merges) = 971/1,013 (95.9%); `harperreed` 29 (2.9%, Mar–Apr Docker/relay work and Aug desktop signing); `yjaguar` 13 (1.3%, Jun–Jul Tauri). No bot commit authors. Bots act on PRs and issues: `coderabbitai[bot]` (reviews on 71 PRs), codesmith/Blacksmith footer (90 PR bodies), `jiffy-2389` (one issue) | `git shortlog -sne HEAD`; per-PR `/reviews` |

Verdict: it meets all four criteria. Size is at the low end of "large" (about 62k lines of Python plus about 48k lines of Markdown). It is long-lived (8.5 months, with a quiet May–July) and mostly model-written (86% of commits trailered). In practice it is a one-developer project.

## What the project is

- Author says (README.md at 333fd14, lines 1–14): "An adaptive knowledge graph pipeline. Upload documents and images, the system classifies them into domains, builds extraction specs through iterative refinement, extracts entities, and visualizes the result as an interactive galaxy map." The code confirms the pipeline stages: `orchestrator/src/routes/` has 23 route modules and `worker/src/jobs/` about 45 job modules.
- Parts and layers (CLAUDE.md lines 9–72; top-level layout):
  - `orchestrator/`: FastAPI REST API with pure `pipeline/` functions and a `repositories/sqlite_store.py`.
  - `worker/`: a poll-loop job runner for simmer, batch extraction, and repo, PDF, session and transcript ingestion.
  - `frontend/`: Next.js, with a self-contained Canvas2D viz in `frontend/public/cosmic-viz.html` and `frontend/public/viz/`.
  - `packages/orrery-relay`: the single LLM client over gateway, Bedrock, Ollama and OpenAI-compatible backends. There are also `packages/orrery-codesum` and `orrery-tracksum`.
  - `tauri/`: the desktop app.
  - `contracts/`: the published REST and graph contracts.
  - An external `simmer-sdk` repo supplies the judge contract.
- Two processes share SQLite files. Several modules exist in two copies (orchestrator and worker): `db.py`, `classifier.py`, `silo.py`, `model_targets.py`. These copies are kept identical by a test (`orchestrator/tests/test_schema_mirror.py`).
- History: the repo began as "Noospheric-Orrery". It had a Firebase/Cloud multi-tenant design in March–April 2026, then removed it all in the "local-first simplification" (848817c, 2026-04-12; tags `firebase-archive-v1`, `firebase-archive-v1-restore`). It was renamed to `orrery` in August (PR #85, #86). Later work (Sep–Dec) added ingestion of agent sessions, transcripts and repos, MCP tools, "graph slices", and per-noosphere model routing.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `CLAUDE.md` | Structure map, run instructions, "Key Patterns", invariants, gotchas | 507 lines / 33,301 bytes | c4ab264 2026-03-28 (214 lines) | 2b69b86 2026-12-07 | Agent-written (Claude trailers on edits); 2 edits by harperreed | Yes; grows with nearly every feature (37 commits) |
| Frontend agent rules | `frontend/AGENTS.md`, `frontend/CLAUDE.md` (`@AGENTS.md`) | Next.js scaffold boilerplate ("This is NOT the Next.js you know") | 5 lines / 1 line | d7dc8b3 2026-03-27 | same | Generated by the scaffold | Never edited |
| Docs rules for agents | `docs/README.md` | "Rules for Agents: New specs go in `active/` … move it to `archive/` … Don't delete docs" | 34 lines | 9becc3f 2026-04-04 | 10915d4 2026-08-20 (rename only) | Agent | No; the rules are not followed (see P12) |
| Design specs | `docs/superpowers/specs/*.md` (27 files), `tauri/docs/superpowers/specs/` (3) | Per-feature design from a brainstorm, with a "Status:" line | 34–443 lines each | 2026-03-31 | e6bf52f 2026-12-06 | Agent (superpowers brainstorm skill), reviewed by agent "spec review" passes | New ones added for most features; old ones are never updated |
| Implementation plans | `docs/superpowers/plans/*.md` (27) | Task-by-task TDD plans headed "REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development" with `- [ ]` steps | 64–2,427 lines | 05649da 2026-03-31 | 2026-12-05 | Agent | Written per feature; no checkbox is ever ticked (0 `- [x]` in all 27) |
| Early plan and specs | `docs/orchestrator/implementation-plan.md` (3,311 lines), `docs/orrery_impl_spec_from_architect.md` (1,109), `docs/orchestrator/design.md` | Original "architect" spec handed to an "implementation agent"; design.md has a "Current State … Built and Shipped" checklist | as listed | 2026-03-27/30 | design.md acf651f 2026-05-21 | Agent | No; frozen since May |
| Deferred and status list | `docs/active/future_work.md` | DONE / REMAINING (High, Medium, Low) / KNOWN ISSUES | 79 lines | 448708e 2026-04-01 | 58498de 2026-05-19 | Agent | No; abandoned after 2026-05-19 |
| Folder lifecycle | `docs/active/`, `docs/archive/`, `docs/archived/`, `docs/done/` | Status by folder move | 1 + 3 + 11 + 4 files | Apr 2026 | 58498de 2026-05-19 | Agent | No; abandoned after May |
| Decision records | `docs/adr/README.md`, `docs/adr/0001-decomposed-simmer-over-agentic-refine.md` | Nygard ADRs, "immutable: supersede it, never rewrite it" | 16 + 66 lines | 6147af8 2026-06-30 | same | Agent (PR #32) | One ADR only; nothing added after |
| Lab notebook | `experiments/README.md` + 3 dated experiment dirs | Dated, append-only experiment records cited by ADRs; bulky artefacts kept in a separate DS-scratch repo | 6 files | 6147af8 2026-06-30 | b9f7a1e 2026-07-06 | Agent | Not added to since July |
| Canonical subsystem doc | `docs/graph-corrections.md` | "canonical reference … read/update it when touching this code" (CLAUDE.md line 458) | 127 lines | f55eafc 2026-07-06 | 2026-08 | Agent | Yes (pointed to from CLAUDE.md) |
| Gotcha logs | `docs/gotchas.md` (Tauri only, "Newest first"), CLAUDE.md "Common Gotchas", `docs/IMPLEMENTATION-NOTES.md`, `docs/troubleshooting-local-dev.md` | Traps found while debugging | 38 / ~12 / 270 / 57 lines | 2026-08-10 / 2026-03-28 / 2026-03-29 / 2026-09-16 | de1c3d9 2026-08-10 / Dec / 7a1395b 2026-04-03 / Sep | Agent | Partly; four separate places |
| Published contracts | `contracts/openapi.json`, `graph_v5_golden.json`, `graph_v5_sample.json`, `contracts/README.md` | REST schema and graph payload golden for outside consumers (the orrery-frontend repo); tests fail until they match | 7,815 + 847 + 861 + 27 lines | 318186a 2026-12-02 (PR #140) | f240aeb 2026-12-07 | Agent; regenerated by tests | Yes; regenerated in feature PRs (#145, #148) |
| Scenario file | `scenarios.jsonl` | One given/when/then record of a macOS signing scenario | 1 line | 1b0c274 2026-08-04 (harperreed, PR #39) | same | harperreed's agent | No; nothing references it |
| MCP config | `.mcp.json` | Points Claude Code at the project's own MCP server, using an absolute path on the main developer's machine | 12 lines | be1a109 2026-04-01 | 58498de 2026-05-19 | Agent | Stale (old repo name in the path) |
| CI | `.github/workflows/test.yml` | orchestrator pytest, orrery-relay pytest, desktop signing + cargo test, frontend Playwright + axe | 184 lines | fe61699 2026-05-28 (PR #22) | 59c8614 2026-12-03 | Agent and harperreed | Yes; no worker job |
| Release CI | `.github/workflows/release-images.yml`, `release-desktop.yml` | GHCR images; signed and notarised desktop builds on `v*` tags | — | 537566d 2026-04-06; 2d56104 2026-08-04 | — | harperreed | Releases stop at v0.5.2 (Aug 2026) |
| Branch ruleset | GitHub ruleset `main_protection` (id 18894383) | 1 approving review, last-push approval, required checks `orchestrator pytest` and `frontend e2e` | — | created 2026-07-13 (UTC, per API) | same | Owner | Present but routinely bypassed (see P10) |
| Review bots | CodeRabbit (`coderabbitai[bot]`), codesmith (Blacksmith footer) | Automated PR review and summaries | reviews on 71/110 PRs | PR #1 (2026-03) | Dec 2026 | Bots | Yes |
| Issue-to-agent bot | label `jiffy:run`, `jiffy-2389` | Runs an agent on a labelled issue | 1 issue | 2026-10-27 (#112 labelled by harperreed) | 2026-11-05 | Bot | Tried once, failed 5 times |
| Issues | 38 issues; default labels plus `jiffy:run` | Feature wishes (harperreed batch #40–#52, 2026-08-06), bugs, parked "future work" | — | #7 2026-04 | #137 2026-12-02 | Humans and agent ("🤖 Generated with Claude Code" in #35) | Yes, lightly |
| Archive tags | `firebase-archive-v1`, `exp/pre-decomposition-simmer`, `entity-organic-working` | Keep abandoned code reachable instead of in the tree | — | Apr, Jun, Sep | — | Developer | Yes (ADR-0001 cites one) |
| Code-level fences | `ABOUTME:` headers in 210 of 398 .py files; "Chesterton's-Fence" comments in `simmer_core.py` | Say why a file exists, next to the code | — | from 2026-03 | — | Agent | Yes |

## How work flows

- **Intent arrives** as a conversation with the developer (spec status lines say "approved (conversation, 2026-10-23)"; `docs/superpowers/specs/2026-10-23-meridian-work-unit-resolution-design.md`), as a GitHub issue (harperreed filed 13 product-wish issues, #40–#52, within seconds of each other on 2026-08-06), or as a bug the agent finds and files (#70–#72, #112–#115).
- **Design and plan.** For a non-trivial feature the agent writes a dated spec under `docs/superpowers/specs/` and then a plan under `docs/superpowers/plans/`. Both are reviewed by further agent passes before code is written: commits such as 47519cb "docs(spec): address spec review — pin layout math and colour agreement", 18c4efc "docs(plan): fix plan-review blockers — Task 9 integration…", and ffbb600/e9708b9 "docs(spec): fix cross-package placement + defer SigLIP (review pass 1)" / "(review pass 2)" (2026-09-10 to 09-16). 18 PR bodies link their spec or plan.
- **Sizing.** Large features are split into numbered stacked PRs with one plan each. Graph slices became `2026-10-21-graph-slices-pr1..pr4.md` and PRs #120–#123, all merged within about 36 hours. PR bodies state file overlap explicitly, for example #60: "touches no files #59 touches — branched from `main`, so the two are independent."
- **Build.** The work is done by "subagent-driven" execution: PR #123 says "Subagent-driven (fresh implementer per task + an independent adversarial pre-merge review → MERGE-READY, no blockers)"; PR #121 reports "Per-task reviews + a full **independent pre-merge review** → **MERGE-READY, no blockers**". Commits are conventional and typed: feat 329, fix 307, docs 141, test 27, refactor 27, review 8. Bodies have a median of 8 lines and a 90th percentile of 25 (measured over all non-merge commits).
- **Review.** CodeRabbit reviews almost every PR. The agent answers each round with commits titled "address CodeRabbit on #145" or "address review on #144" (30 non-merge commit subjects mention CodeRabbit; 14 more match "address … review"). Second human reviews are almost absent. Reviewer logins across all PRs are only `coderabbitai[bot]` (71 PRs), `sugi-chan` (9 PRs: replies on his own PRs, plus the only APPROVED review in the history, on yjaguar's PR #25, 2026-06-25, before the ruleset existed) and `harperreed` (3 of his own PRs). 39 PRs have no review at all.
- **Merge.** The developer merges on GitHub. Merge commits are authored "Michael Sugimura" (97 of 113 merges).

**Unit of work walked end to end: per-noosphere model targets (PR #145, 2026-12-05 to 12-07)**
1. Intent: route each noosphere's summaries, classification and extraction to a chosen model target, motivated by a benchmark on a GPU box. Spec `docs/superpowers/specs/2026-12-05-per-noosphere-model-targets-design.md`, lines 20–27: "Defaults are what runs today."
2. Spec and plan committed together: 0f648e1 2026-12-05 15:15 "docs: per-noosphere model targets — design + plan". The plan carries the superpowers header and 29 open checkboxes. None is ever ticked.
3. Build: five feature commits between 15:19 and 15:30 (c0acb8e, 8b2197c, 551910b, 1e8f9a8, 2363a28), a docs commit 61c1532 (CLAUDE.md +23 lines), then ff4e770 15:38 "fix(models): address final review". PR body: "Reviewed by an independent whole-branch reviewer. Its Important findings are fixed in ff4e770."
4. Review: CodeRabbit posted three `changes_requested` reviews (2026-12-06 20:22, 22:06; 12-07 04:08) with 14 inline findings. Several were Major, for example "Named Bedrock targets ignore the configured AWS credentials and region" and "Ollama targets send requests to the local Ollama server". Fixes came in 5d4cffd "address PR #145 review" and e2bb33b "address CodeRabbit on #145".
5. Scope grew during review. e6bf52f "feat(concurrency): run independent model calls in parallel, per target" was added to the same PR ("## Concurrency per target (added)"). The body says it "folds in the `LLM_CONCURRENCY` patch from the Dec 4 aibox2 benchmark, which was never opened as a PR."
6. Merge: 2026-12-07 04:46 UTC with the last review still `changes_requested` and no approval. The body reports "Worker suite: 542 pass. The 7 failures are the pre-existing `test_summarization_model_routing` ones on main." CI does not run the worker suite.
7. Follow-up: the next day brought #147 (worker lanes) and #148 (fallback target), each with review-fix commits that also edit CLAUDE.md (df498a3, f240aeb). CLAUDE.md went from 454 lines (61c1532) to 507 lines (2b69b86) in three days.

**Second unit: the #27 regression and its fence (2026-06-23 to 06-30)**
- PR #27 (merged 2026-06-24) rebuilt the simmer loop for local models "with no LLM judges". Its body also notes "the worker suite isn't in CI".
- PR #29 (2026-06-25) "Restores the simmer judge → ASI → reflect stages that PR #27 collapsed". It added the CLAUDE.md "READ THE THEORY BEFORE TOUCHING IT" section (ddf65ff), Chesterton's-Fence comments, and `worker/tests/test_simmer_core.py` plus `test_golden_phase_is_judged_not_bare_map` ("Regression guard for #27", `worker/tests/test_simmer_general.py` line 66).
- PR #32 (2026-06-30) ran a cost bake-off recorded in `experiments/2026-06-29-agentic-vs-decomposed-simmer/` and wrote ADR-0001.
- Issue #35 (agent-written) proposed CODEOWNERS, an SDK pin and making the simmer test a required check. None of these exists at HEAD: there is no CODEOWNERS file, CI does `git clone --depth 1` of simmer-sdk `main` (test.yml lines 125–128), and the required checks are only `orchestrator pytest` and `frontend e2e`.
- Issue #28, the proposal that the ADR settled, is still open.

## Findings by problem

### P1 Cannot tell what is done
- What they do now: nothing project-wide. Status lives in each PR body (a "Tested" section with counts, a "Deferred" section) and in CLAUDE.md, which describes current behaviour rather than progress.
- Earlier attempts, each abandoned:
  - (a) `docs/active/future_work.md`, with DONE blocks by date and REMAINING by priority. Last changed 58498de on 2026-05-19, 6.5 months before HEAD. Its REMAINING list has items such as "GHCR Multi-Arch Images" and "Re-simmer Button in UI"; no later commit records whether they were done.
  - (b) folder-as-status (`active/` → `done/`/`archive/`/`archived/`). Last move 2026-05-19.
  - (c) `docs/orchestrator/design.md` "Current State (as of 2026-05-20) … Updated at implementation time", with a `- [x]` "Built and Shipped" list of 21 items. It is the only file in the tree with ticked boxes (`git grep -c -- '- \[x\]' HEAD`). Not touched since acf651f 2026-05-21. It still says "`GET /graph` — cosmic_data_v4 format" while the code serves contract v5 (`orchestrator/src/routes/graph.py` line 1).
  - (d) `docs/done/image_pipeline_status.md` (2026-04-08), a one-off status note for one branch.
- Plans are written as checklists but never ticked: 0 `- [x]` across 27 plan files, against 854 unticked `- [ ]` (`cat docs/superpowers/plans/*.md | grep -c -- "- \[ \]"`).
- Spec "Status:" lines are frozen at creation. For example `2026-10-29-summarization-model-split-design.md` still reads "approved (2026-10-29), not yet built", but PR #130 merged it. 29 of the 54 files in `docs/superpowers/{specs,plans}` were touched by exactly one commit, and none was edited more than 7 days after its first commit (per-file `git log`).
- The problem itself shows: issues #116 and #119 are still open although PRs #118 and #120–#123 implemented them. #116 has a comment listing "✅ Done (#118)" plus what was trimmed, so status lives in issue comments, not in a status field.
- Cost: whoever wants to know where the project stands has to read PR bodies or ask the agent.

### P2 A fix keeps coming back
- What they do: they fence the code and add a named regression test. For the simmer loop: CLAUDE.md invariants (lines 240–272), Chesterton's-Fence comments (ddf65ff), and `test_golden_phase_is_judged_not_bare_map`. For duplicated modules: the byte-identity test `test_schema_mirror.py`, whose docstring calls it "a live hazard rather than a hypothetical — every table added in this change had to be written into both files by hand". CLAUDE.md also carries "don't fix it back" notes: "Don't 'unify' these to one number — the asymmetry is the point" (busy_timeout, line 321); "Do not 'fix' this to `:memory:`" (line 493).
- Evidence the problem occurred:
  - The #27 regression and its restore (#29).
  - Image pipeline code lost in a revert cycle: 07191fc revert, a81f5ad reapply, then PR #17 "restore image pipeline code lost during revert cycle".
  - SigLIP wiring "Regressed during the local-first rewrite (commit 848817c); now restored" (future_work.md, DONE 2026-05-19).
  - The silo feature merged (#88), was reverted by mistake (#89, "a misread of the review, which was actually ✅ ship-it", PR #91) and was reapplied (#91), all on 2026-08-24.
  - #141 was merged into its base feature branch instead of main and had to be re-landed as #143.
  - Most fix-touched files (`git log --grep='^fix' --name-only`): `orchestrator/src/routes/ingest.py` 21, `frontend/public/cosmic-viz.html` 21, `sqlite_store.py` 20, `worker/src/db.py` 19, `orchestrator/src/db.py` 18. The two copies of `db.py` are near the top, which supports the case for the mirror test.
- Where it breaks: the guards live in the worker suite, which CI does not run (test.yml has no worker job; PR #27 body says so). One worker guard has failed for days without anyone fixing it: CLAUDE.md line 170 says "A source-scan test (`worker/tests/test_summarization_model_routing.py`) enforces the split". Yet PRs #138, #139, #144, #145, #146, #147, #148 and #149 (2026-12-02 to 12-08) each report the same 7 failures in `test_summarization_model_routing`; #146–#149 call them "the known ones in `test_summarization_model_routing.py`", #144 and #145 "the pre-existing … ones on main". The file has not been changed since f58d88e (2026-10-29).
- Cost: the restore after #27 was "re-deriving the whole process from the spec + judge skill (commits 9829613..a9037e0)" (CLAUDE.md line 272).

### P3 Deferred things vanish
- What they do:
  - Early on, `future_work.md` (abandoned May).
  - Later, deferrals are written in three places: "Deferred" paragraphs in PR bodies (17 bodies mention deferred or out of scope; 25 mention follow-ups); GitHub issues used as parking lots (#107 "Future work: session-trace replay … Not needed right now — checkpointed as possible future work", with draft PR #106 kept open; #132 "Remove dead simmer-sdk refine()… (when we circle back)"); and "Known gap" notes in CLAUDE.md ("`PRAGMA foreign_keys` is left at SQLite's default (OFF)… needs its own change", lines 326–331).
  - Abandoned code is kept reachable through git tags (`exp/pre-decomposition-simmer`, `firebase-archive-v1`).
- Evidence of loss:
  - PR #123's "Deferred (not PR 4)" list (first_seen/last_seen via MCP, multi-noosphere search, perf, redeploy) has no matching issue (none among the 38).
  - future_work.md REMAINING items were never closed out or moved to issues; for example "GHCR Multi-Arch Images" does not appear in any issue title.
  - The 17 checkboxes in issue #7 (UX audit) are all unticked, although PR #8 "fix: UX audit P0+P1" and PR #22 "knock out issue #7 P0 fixes" did the work. The issue is still open eight months later.
  - #87 (galaxy filter UI, deferred from #88) is still open.
- Partial success: deferrals that became issues survive (#87, #107, #114, #115, #132 are still open and specific).

### P4 The instructions keep growing
- What they do: one root CLAUDE.md, auto-loaded. Nothing is moved out to path-scoped files; the only nested file is the scaffold `frontend/AGENTS.md`. Detail is sometimes pointed to rather than copied: the simmer theory points to the simmer-sdk docs ("point to canonical theory rather than duplicating it (so it can't drift from simmer-sdk)", ddf65ff), and corrections point to `docs/graph-corrections.md`.
- Evidence: 214 lines (c4ab264, 2026-03-28) → 253 (Apr) → 244 (848817c, Firebase removed) → 267 (Jun, simmer fence) → 339–394 (Aug, taxonomy/ingest/silos) → 431 (Oct, relay and Ollama) → 507 (Dec 7). That is 2.4× in 8 months, and +53 lines in Dec 5–7 alone from three features. Of 37 commits touching CLAUDE.md, 28 also change code, so CLAUDE.md is updated in the same commit as behaviour (often as a bullet in the commit body: "CLAUDE.md: lanes go in each service's environment…", df498a3).
- The only shrinkages: 253→244 (848817c, cloud removal), 394→363 (the mistaken silo revert, restored minutes later), and 486→484 (f240aeb).
- Cost: 33 KB loaded into every session. The new text is operational detail (env var names, cooldown semantics, Ollama `num_ctx` measurements) that a doc could hold.
- Where it breaks: the old sections are not pruned and have gone stale (see P8), so the file grows and decays at the same time.

### P5 Cannot tell which part a change belongs to
- What they do:
  - CLAUDE.md "Project Structure" gives a per-file map, with "MIRRORED in worker/src/classifier.py" annotations.
  - `ABOUTME:` two-line headers sit in 210 of 398 Python files.
  - CLAUDE.md states which process owns what ("Taxonomy — one authored source, two consumers, two copies", lines 336 onward) and which calls are routed ("Not routed: vision calls…").
  - Boundary tests: `test_schema_mirror.py` (shared tables listed with the reason each crosses the process boundary) and `contracts/` golden tests for the API boundary.
- Evidence: the mirror test's `_MIRRORED_TABLES` comments, for example "The worker WRITES judge verdicts here and the orchestrator serves them to the review UI…"
- Where it breaks: the structure map is stale. It lists 11 route files where 23 exist, and frontend routes `/pipeline`, `/viz` where the code has `/n/[noosphereId]/…` (`git ls-files frontend/src/app`). Each mirrored copy is a place a fix can land in only one process; the test covers this only for listed tables and files.

### P6 Decisions do not persist
- What they do:
  - Chosen decisions are written in CLAUDE.md as imperative invariants with reasons ("Do not.", "do not 'fix' it back").
  - One formal ADR (0001) with a context that cites experiments, "Once accepted, an ADR is immutable: supersede it, never rewrite it" (docs/adr/README.md), and a "Revisit if" clause.
  - Experiment records pin the base commit SHA and arms (`experiments/README.md` template).
  - Specs record decisions in-line ("The guiding decision: Orrery stays the general, unopinionated layer", issue #116 comment).
- Evidence the problem occurred: Author says (CLAUDE.md line 243): "Agents repeatedly try to 'simplify' this by collapsing stages without understanding why they exist". Issue #35: "We keep seeing PRs drift off the simmer framework". The repository shows one concrete instance (#27). After the fence (2026-06-25), `simmer_core.py`/`simmer_general.py`/`simmer_domain.py` were changed only on 2026-06-26 (judge-board injection), so later effectiveness cannot be measured.
- Where it breaks:
  - The ADR practice stopped at one record. Later decisions (worker lanes, fallback semantics, "remote means the same everywhere") live only in CLAUDE.md and PR bodies.
  - CLAUDE.md does not mention `docs/adr/` or `experiments/` at all (grep), so an agent reads the invariant but not the record behind it.
  - Issue #28 (the question ADR-0001 settled) is still open.

### P7 The product drifts from the intent
- What they do: there is no product-level intent document. Intent appears as harperreed's issue batch (#40–#52: "Obsidian vault import", "Hot folder", "Light theme", "Pick your guide: onboarding persona", "Distribution: Docker and desktop app both first-class"). Seven are closed by PRs (#41, #42, #44, #48, #50, #51, #52); #40, #43, #45, #46, #47 and #49 are open.
- There is also one external audit: issue #7 "UX audit: Well Actually Squad findings", in which "Five pedantic personas reviewed the deployed app" and graded it C- to D, ending in a P0–P3 checklist. That is an agent-persona check of the product against quality expectations, but its checklist was never updated (P3).
- Specs open with goals and "Defaults are what runs today" constraints, but they are not re-checked after build.
- Inferred: product direction is steered in conversation with the agent. The September–December work on ingesting agent sessions and transcripts (meridian, horton, ccvault, tubes) is not in any early intent document. Whether that is drift or a deliberate change of direction cannot be told from the repository.

### P8 Documents drift from the code
- What they do, where it works:
  - (a) Generated contracts with tests that fail until the committed file matches the app: `contracts/README.md`, "Changing the API or the graph payload therefore shows up as a diff here in the same PR". CI pins FastAPI via `uv export --frozen` so the byte-for-byte comparison is stable (test.yml lines 34–41). The README states its own limit: "The one exception is layout positions".
  - (b) Updating CLAUDE.md in the same commit as behaviour (28 of 37 commits).
  - (c) CodeRabbit flags doc-vs-code contradictions inside specs: PR #145 inline comments such as "Do not promise automatic job retries" and "Include the required backend in the rollout configuration", against `docs/superpowers/specs/2026-12-05-…-design.md`.
- Drift I found at HEAD 333fd14:
  - CLAUDE.md "Testing" says "Orchestrator: 11 test files, 45+ tests" and "Worker: 2 test files, 7+ tests". Measured: 112 files / 836 tests and 81 files / 564 tests.
  - CLAUDE.md "Data Lives Outside the Repo: `~/orrery-data/`" (unchanged since c4ab264, 2026-03-28). The code uses XDG `~/.local/share/orrery` (`orchestrator/src/config.py` lines 47–50, from harperreed 7a1395b 2026-04-03), and docker-compose bind-mounts `./data:/data`. CLAUDE.md contradicts itself: "Data persists at ./data/" versus "maps to the `orrery-data` volume".
  - The CLAUDE.md structure map lists 11 routes, frontend pages `/pipeline`, `/entities`, `/viz`, and `graph.py — GET /graph (cosmic_data_v4 format …)`. The code has 23 routes, pages under `/n/[noosphereId]/`, and contract v5.
  - `docs/ARCHITECTURE.md` (742 lines, last content change 2026-05-21) documents `cosmic_data_v4` and `/viz/page.tsx`. It has no mention of silos, noospheres, MCP, or v5 (grep).
  - `docs/model-configuration.md` (1857f8b, 2026-09-29) tells users to use LunaRoute through the gateway backend. CLAUDE.md (5f705ae, 2026-10-29) says "use `backend=openai` with `reasoning_effort`, never the `gateway` backend".
  - README lists "Three Backend Options" and does not mention `openai`.
  - CLAUDE.md says the summarization split is "enforced" by a test that fails (P2).
  - docs/README.md's folder rules versus the actual layout (P12).
- Pattern (Inferred): sections written for a current feature stay accurate. Overview sections written in March (structure, testing, data location, ARCHITECTURE.md) are never revisited. The one mechanism that works is the generated, test-checked contract.

### P9 Work is badly sized or handed out
- What they do:
  - The superpowers flow: spec → plan with bite-size TDD tasks → "fresh implementer per task" subagents → independent whole-branch review.
  - Stacked, numbered PRs for big features (graph slices PR1–PR4).
  - An explicit file-overlap check in PR bodies (#60).
  - Worktrees ignored in `.gitignore` (`.worktrees/`, c759181, day 1).
- Evidence of the problem:
  - PR #145 absorbed an unrelated concurrency change during review.
  - 4839cd5 "chore: drop unrelated untracked plan accidentally committed in the fix round" (a plan for a different feature slipped into a PR).
  - #141 was stacked on #140 and merged into the wrong base, needing #143.
  - Draft PR #106 is parked as a checkpoint.
- Hand-out to an autonomous issue bot was tried once: harperreed labelled #112 `jiffy:run` on 2026-10-27, and the `jiffy-2389` bot reported "Setup failed", "Attempt 5", after three "/jiffy retry" comments. The issue is still open and the label is unused elsewhere.

### P10 Cannot trust the output
- What they do:
  - Layered machine review: an agent "independent adversarial pre-merge review", CodeRabbit on every PR (multi-round), CI on four jobs.
  - Tests are written TDD-first per plan; the test count grew from 16 test files (2026-04-01) to 213 (HEAD) (`git ls-tree` counts).
  - PR bodies report suite counts and name known failures.
  - Experiments carry honest n-sizes ("Evidence is **n=1** (bake-off) / **n=2** (board) — directional, not significant", ADR-0001).
  - A domain-level human gate inside the product: graph corrections are "advisory, human-gated — it orders the queue, never auto-applies" (CLAUDE.md line 460).
- Gate gaps found:
  - The `main` ruleset requires one approving review and the checks `orchestrator pytest` and `frontend e2e`. In practice no human has approved a PR since the ruleset was created; the only approval in the history is sugi-chan's on yjaguar's PR #25 (2026-06-25), before it (reviewer logins above).
  - PRs #122, #123, #124 and #125 merged with `orchestrator pytest` failing (check runs for #122/#123 confirmed through the API). #138, #139 and #140 also merged with a failing check.
  - PR #126 then admitted "CI on `main` was actually red on a different set — a real regression from our own slice work that only runs in CI". Those tests `importorskip("mcp")` and so skipped locally.
  - The worker suite (564 tests, including all the simmer guards) never runs in CI.
- What the human reads (Inferred, from PR bodies written for a reader): the PR description's "Shape / Safety / Tests / Rollout" sections, not the diff.

### P11 Overwhelm over time
- What they do: no project-level dashboard or status file survives past May. Continuity across months comes from three things: CLAUDE.md (current behaviour), dated spec/plan filenames (a chronological trail: 3 in Mar, 2 in Jun, 3 in Jul, 10 in Aug, 7 in Sep, 25 in Oct, 4 in Dec, counted by filename prefix), and long PR bodies.
- Evidence of strain:
  - The early management layer (future_work, folder lifecycle, design.md "Current State") was all abandoned in May, when activity dropped to 24 commits.
  - The June–July experiment and ADR layer was not continued once activity resumed in August (188 commits).
  - Releases stopped at v0.5.2 in August (`gh-axi release list`).
  - Known failing tests were carried rather than fixed (P2).
- Inferred: the developer keeps the thread through the agent's own artefacts (specs, PR bodies) and, in Sep–Dec, by building a product feature (ingesting Claude Code sessions into a "Code Sessions noosphere", PRs #95, #127, #138, #144, #149) that indexes agent work. Its relation to managing this repo is not stated anywhere.

### P12 Document sprawl
- What they do: docs/README.md sets rules ("New specs go in `active/`… When a spec is fully implemented, move it to `archive/`… Don't delete docs"). These were never updated and are no longer followed.
- Evidence:
  - 219 Markdown files at HEAD; 118 added in March alone (`git log --diff-filter=A`).
  - Four archive-like folders (`archive/`, `archived/`, `done/`, `active/`).
  - Two superpowers trees (`docs/superpowers/`, `tauri/docs/superpowers/`).
  - Four gotcha locations, plus top-level one-offs (`orrery_impl_spec_from_architect.md`, `pipeline-spec.md`, `umap-layout-design.md`).
  - `docs/orchestrator/implementation-plan.md` (3,311 lines) and `docs/superpowers/plans/2026-03-31-orrery-relay.md` (2,427 lines).
  - Leftover data dirs `test_docs/` and `test_docs copy/` (tracked, though `test_docs/` is in `.gitignore`).
  - No index links CLAUDE.md to `docs/adr`, `experiments`, or the specs tree.
- Cost: there is no single place to look; status questions need archaeology.

### Other: Self-merging past your own protections
- The ruleset (created 2026-07-13) requires review and checks, yet 0 PRs merged after it have an approving review from a second person (the only approval in the history, on #25, predates it), and failing required checks were merged at least 7 times after the ruleset existed (#122–#125, #138–#140). Inferred: an admin bypass is routine, so the ruleset documents an intent rather than enforcing it.

No evidence found for: none of P1–P12 is without evidence.

## Intent and status: the hypothesis

The hypothesis is "write the high-level wishes or decisions, investigate each for where the product does or does not fit, and turn that into checklists that show where things stand". The repository has three partial attempts and one working variant at a narrow scope:

1. **`docs/orchestrator/design.md` "Current State" (2026-05-20).** Closest to the hypothesis. It compares "what has been built relative to what was originally planned": a `- [x]` "Built and Shipped" list, an "Originally Planned, Now Deferred or Changed" list ("Phase C: Search page — Still deferred…"), and "Schema Additions Beyond Original Design". It says "Updated at implementation time", but was updated once (0764607/acf651f, PR #20 "docs: align domain refinement flow with implementation") and never again. It is now wrong (v4 versus v5).
2. **`docs/active/future_work.md` (2026-04-01 to 05-19).** DONE/REMAINING/KNOWN ISSUES. Abandoned.
3. **Issue #7 UX audit (2026-04).** Five agent personas graded the product against quality expectations and produced a P0–P3 checklist. The work was done in PRs #8 and #22, but the checklist was never ticked and the issue is still open.
4. **Working, narrow variant: invariants as checks.**
   - CLAUDE.md states decisions as numbered invariants, each "mapped to its enforcing test" (ddf65ff: "Layering: load-bearing invariants in the auto-loaded CLAUDE.md; the 'why' co-located as fences; theory pointed-to not copied; enforcement in tests").
   - `contracts/` turns the API promise into a golden file that CI checks byte-for-byte.
   - These persist and are maintained, but they check code invariants, not product wishes, and the worker half of the invariants is not checked in CI.

`scenarios.jsonl`, named by the scout as an intent check, is one given/when/then record of a macOS code-signing scenario (1b0c274, harperreed, PR #39, commit "test: record macOS resource signing scenario"). Nothing in the tree references it (`git grep scenario`), and it was never extended. It is not a product-intent check. `contracts/` is an API contract for an outside consumer (the orrery-frontend repo), not an intent list.

Verdict: the wishes-to-checklist-to-status loop was tried in spring 2026 and dropped in May. What survives is decisions written as invariants and enforced by tests. Status is reported per PR rather than kept anywhere.

## Instruction files in detail

| Date | Commit | CLAUDE.md lines | Driver |
|---|---|---|---|
| 2026-03-28 | c4ab264 | 214 | "comprehensive project documentation" |
| 2026-03-31 | a9728c8 (harperreed) | 226 | orrery-relay section |
| 2026-04-06 | e106d7c | 253 | fully local Ollama mode |
| 2026-04-12 | 848817c | 244 | Firebase removed |
| 2026-06-25 | ddf65ff | 267 | simmer theory fence |
| 2026-07-06 | f55eafc | 275 | graph-corrections pointer |
| 2026-08-08 | a6b59d2 | 297 | mirror allow-list, timeouts |
| 2026-08-10 | ce4aed9 / e7d3051 | 339 / 355 | taxonomy, repo ingest |
| 2026-08-24 | 47ddd7c | 394 | silos and provenance |
| 2026-10-29 | 5f705ae … ecf6bff | 408 → 431 | openai backend, Ollama num_ctx pinning |
| 2026-12-05 | 61c1532 | 454 | per-noosphere model targets |
| 2026-12-07 | 2b69b86 | 507 | fallback, worker lanes |

- Structure at HEAD: What This Project Is → Project Structure (file map) → Data Lives Outside the Repo → Starting the Services → Key Patterns. Key Patterns covers relay, model names, per-noosphere targets, deployment tiers, simmer fence, simmer-sdk, worker lanes, SQLite WAL, spec cascade, taxonomy, Ollama context, normalization, silos/provenance, graph corrections and viz. Then CORS → Testing → Common Gotchas.
- Style: second-person imperatives with reasons, "⚠️" headers, "Don't 'unify'…", "Known gap:" notes, measured numbers ("a 189-token extraction took 12.7s on a reload versus 1.8s without one").
- Machine-specific notes leak in: "this Mac has only the standalone `docker-compose` binary" (27ef09a, 2026-10-22); "source /tmp/run-orchestrator.sh" (a file described in IMPLEMENTATION-NOTES as holding credentials).
- Layering: one file only. `frontend/AGENTS.md` is Next.js scaffold boilerplate (never edited), and `docs/README.md` has "Rules for Agents" for docs placement. The superpowers plugin supplies the workflow (plans say "REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development"), but there is no `.claude/` directory and no skills are vendored into the repo.
- How it is kept small: it is not. The only device is pointing to external canonical docs (the simmer-sdk theory, `docs/graph-corrections.md`, `docs/troubleshooting-local-dev.md`). Nothing has been moved out of CLAUDE.md; even the Ollama `num_ctx` analysis (about 30 lines) is inline.

## What the human reads and what is trusted

- Read (Inferred, from how artefacts are written): PR descriptions. They are long and organised for a reader: what, shape, routed/not routed, safety, tests, rollout steps, deferred. Spec and plan files are presented for approval ("Status: design, ready for approval", meridian spec; "approved (conversation, 2026-10-23), building").
- Delegated to agents and bots: line-level review (agent whole-branch reviewer plus CodeRabbit), plan and spec review ("review pass 1", "review pass 2"), test writing, CLAUDE.md upkeep.
- Trusted without a gate: worker behaviour (not in CI), merges with red required checks, and "pre-existing" failures (37 of 110 PR bodies contain "pre-existing").
- Human-gated by design inside the product: graph corrections (judge advises, human approves) and the normalisation review queue (`advise` mode "writes verdicts, a human resolves", CLAUDE.md lines 58–63). Inferred: the author designs human gates into the product but not into the repository's own process.
- harperreed's role: early infrastructure (relay, Docker, release) and desktop signing; filed the product wish batch; ran the persona UX audit; tried the Jiffy bot.

## How practices changed over time

- 2026-03-27: Repo starts. Superpowers spec + plan from day one (`docs/orchestrator/design.md`, `implementation-plan.md`, 7b82356); an "architect" spec for an "implementation agent" (`orrery_impl_spec_from_architect.md`, 1e886e1 2026-03-30); `.worktrees/` ignored (c759181).
- 2026-03-28: CLAUDE.md, README, ARCHITECTURE.md written in one commit (c4ab264).
- 2026-03 (PR #1 onward): CodeRabbit reviews.
- 2026-04-01: `docs/active/future_work.md` created (448708e).
- 2026-04-04: `docs/README.md` "Rules for Agents" with an active/archive lifecycle (9becc3f); first archive moves (fbd6b76).
- 2026-04-08/09: a `done/` folder appears (7bc0e17), then a revert/reapply cycle moves docs back and forth (07191fc, a81f5ad).
- 2026-04-12/13: the local-first rewrite; cloud docs moved to a third folder, `archived/` (848817c, 127f6b3); archive tags.
- 2026-05-19/21: last updates to future_work.md, `done/`, `archived/` and the design.md "Current State" checklist. All abandoned after this.
- 2026-05-28 (fe61699, PR #22): CI test workflow (pytest + Playwright/axe), motivated by "Without this, the test investment doesn't compound" (test.yml header).
- 2026-06-25: theory fence in CLAUDE.md + Chesterton's-Fence comments + structural tests (PR #29).
- 2026-06-30: `experiments/` lab notebook + `docs/adr/` (PR #32). Last experiment 2026-07-06; no further ADRs.
- 2026-07-13: `main` ruleset with required review and checks (API).
- 2026-08-06: harperreed files the product-wish issue batch (#40–#52).
- 2026-08-10: `docs/gotchas.md` (Tauri) begun; one entry batch only.
- 2026-08 to 10: commit messages get a "review(…)" type and "address CodeRabbit" rounds (3677f6b, 2026-08-08, onward). PR bodies adopt "Subagent-driven … independent adversarial pre-merge review" (Oct).
- 2026-10-22: PR #126 repairs a red main and removes `--deselect` flags from CI.
- 2026-10-27 to 11-05: the Jiffy issue bot is tried on #112 and fails.
- 2026-12-02: `contracts/` published with golden tests (PR #140).
- 2026-12-05 to 07: CLAUDE.md +53 lines in three days.

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citations |
|---|---|---|---|---|---|
| `future_work.md` DONE/REMAINING list | 448708e 2026-04-01 | after 58498de 2026-05-19 | PR-body "Deferred" sections and a few parking-lot issues | Not stated. Inferred: it stopped during the May lull and was not resumed; superpowers specs took over | `docs/active/future_work.md` |
| Folder-as-status (`active/` → `archive/`/`done/`/`archived/`) | 9becc3f / fbd6b76 2026-04-04 | 2026-05-19 | Dated specs and plans that are never moved | Not stated. Inferred: three different "finished" folders by mid-April show the convention was already inconsistent | `docs/README.md`; renames 7bc0e17, 127f6b3, 58498de |
| "Current State / Built and Shipped" checklist in the design doc | 0764607 2026-05-20 | after acf651f 2026-05-21 | none | Not stated | `docs/orchestrator/design.md` lines 7–40 |
| Plan checkboxes as progress tracking | 2026-03-27 | Never used (0 ticked in history except design.md) | Commit history and PR bodies | Inferred: subagents execute plans in one session and commit code, not the ticked plan | `git log -G'- \[x\]'` |
| ADR series | 6147af8 2026-06-30 | No second ADR in 5 months | CLAUDE.md invariants, spec "Status" lines | Not stated | `docs/adr/README.md` index has one row |
| Experiments lab notebook | 6147af8 2026-06-30 | Last record 2026-07-06 | Benchmarks quoted in PR bodies (#145 "benchmarked about 4.6× faster") | Not stated | `experiments/README.md` index |
| Jiffy issue-to-agent bot | 2026-10-27 (#112) | 2026-11-05 after 5 failed attempts | Developer-driven Claude Code sessions | "Setup failed" | https://github.com/2389-research/orrery/issues/112 |
| Cloud multi-tenant architecture (product, with its doc set) | Mar–Apr 2026 | 848817c 2026-04-12 | Local-first SQLite | future_work.md "Local-first simplification — removed all Firebase/Firestore/Google Cloud dependencies"; tags preserve it | `docs/archived/*` |
| Agentic `refine()` simmer | 2026-03 | #27/#29, June | Decomposed loop (ADR-0001) | "~27× cheaper, ~3.8× faster" (n=1) | ADR-0001; tag `exp/pre-decomposition-simmer` |
| Issue #35 proposals (CODEOWNERS, SDK pin, required simmer check) | proposed 2026-07-13 (about 5 months before study) | Not implemented | — | Open issue | https://github.com/2389-research/orrery/issues/35 |

## Claims versus evidence

- Claim (CLAUDE.md line 255): the simmer invariants are "enforced by `worker/tests/test_simmer_core.py`". The test exists and covers them, but the worker suite is not in CI (test.yml) and the ruleset does not require it. Enforcement is local only.
- Claim (CLAUDE.md line 170): "A source-scan test (`worker/tests/test_summarization_model_routing.py`) enforces the split." The test fails with 7 failures, which PRs #138, #139 and #144–#149 report as known or pre-existing.
- Claim (`contracts/README.md`): "`openapi.json` … `test_openapi_contract.py` fails until it matches the app". Backed: orchestrator pytest runs in CI, pinned to the lockfile (test.yml lines 34–41), and feature PRs regenerate it (#145 "`contracts/openapi.json` is regenerated, additively").
- Claim (test.yml header): tests run "on every PR … Without this… regressions sneak in." Backed in part: CI runs, but red checks were merged (#122–#125).
- Claim (PR #91): the revert #89 was "a misread of the review, which was actually ✅ ship-it". Consistent with the timeline: #88, #89 and #91 all merged on 2026-08-24 within about an hour (21:01, 21:51 and 22:03 UTC), and the worker code is "byte-identical".
- Claim (docs/README.md): "New specs go in `active/`". Contradicted: no file has been added to `active/` since April. New specs go to `docs/superpowers/specs/`.
- Claim (docs/adr/README.md): "an ADR's Context cites the experiments that justified it". Backed for ADR-0001, the only one.
- Author says (issue #35, CLAUDE.md): agents "repeatedly" simplify the simmer stages. The repository shows one instance (#27). Thin.
- Scout claim: "contracts directory plus a scenarios JSONL file act as an intent check". Not supported, see the hypothesis section. Scout claim: "long structured commit messages with review summaries". Partly: bodies are structured bullet lists (median 8 lines), and "review summaries" are mostly "address review on #N" fix commits. The long structured text is in PR bodies.
- CLAUDE.md "Testing" counts and data paths: contradicted by the code (P8).

## Costs, limits, and what does not transfer

- This approach suits a single developer driving one agent at high throughput (up to 25 specs and plans a month, 150–190 commits a month), with automated review bots and a product whose risky invariants can be expressed as structural tests or golden files.
- The cheapest thing that worked: invariants written next to their reason and their test, and generated contracts checked by CI. Both survive months because they are updated in the same commit as the code.
- What does not transfer or did not hold:
  - Project-level status documents died within 2 months, and nothing replaced them. A second person, or the same person after a break, has to read PR bodies to learn the state.
  - Per-feature spec and plan files pile up (54 under `docs/superpowers`, plus 3 under `tauri/docs`) with frozen statuses, so they record intent at a moment, not state.
  - A single growing CLAUDE.md works while one person remembers which half is stale. Its March-era sections are now wrong about tests, data location, routes and payload version.
  - Gates exist on paper (a ruleset), but self-merge with red checks and an untested worker suite mean trust rests on the agent's own reported test counts.
  - It would not suit a team that needs an external reviewer or a status view, or a project whose correctness cannot be pinned by golden files.

## Notable excerpts

- CLAUDE.md lines 241–245 (333fd14): "Its stages … are **NOT incidental structure**. Each stage prevents a specific, documented failure. Agents repeatedly try to 'simplify' this by collapsing stages without understanding why they exist — and reintroduce the exact failures the design prevents. **Do not.**"
- Commit ddf65ff (2026-06-25): "Layering: load-bearing invariants in the auto-loaded CLAUDE.md; the 'why' co-located as fences; theory pointed-to not copied; enforcement in tests."
- CLAUDE.md line 272: "If you're removing a stage to 'simplify,' you are likely repeating #27."
- docs/adr/README.md: "`experiments/` holds *evidence* … `docs/superpowers/{specs,plans}` holds *design + implementation plans* … `docs/adr/` holds *decisions* … Once accepted, an ADR is immutable: supersede it, never rewrite it."
- experiments/README.md: "if it's knowledge, it goes in git here. If it's a regenerable artifact (or would bloat history), it goes to DS-scratch and is referenced by path."
- docs/orchestrator/design.md lines 7–9: "## Current State (as of 2026-05-20) — This section documents what has been built relative to what was originally planned. Updated at implementation time." (last updated 2026-05-21)
- orchestrator/tests/test_schema_mirror.py docstring: "If a divergence here is intentional, add it to `_ALLOWED_DIVERGENCE` with the reason rather than deleting the assertion."
- PR #126 body: "CI on `main` was actually red on a different set — a real regression from our own slice work that only runs in CI."
- PR #148 body: "Worker suite: 610 passed. The 7 failures are the known ones in `test_summarization_model_routing.py`."
- Issue #35: "These are good but none of them *block* a merge."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Single root CLAUDE.md updated in the same commit as behaviour | P4, P8, P6 | c4ab264 2026-03-28 | In use; 507 lines and growing | CLAUDE.md history; 28/37 co-change commits |
| Invariants with reason + "don't fix it back" notes + enforcing test | P2, P6 | ddf65ff 2026-06-25 | In use; enforcement not in CI | CLAUDE.md lines 240–272; PR #29 |
| Chesterton's-Fence comments and `ABOUTME:` headers in code | P5, P6 | 2026-03 / 2026-06-25 | In use (210/398 .py files) | `git grep ABOUTME` |
| Mirror byte-identity test for duplicated modules | P2, P5 | 2026-08 | In use | `orchestrator/tests/test_schema_mirror.py` |
| Generated API/graph contracts with golden tests | P8, P5 | 318186a 2026-12-02 | In use | `contracts/README.md`; PR #140 |
| Superpowers spec → plan → subagent build → independent review | P9, P10 | 2026-03-27 | In use | `docs/superpowers/plans/*` headers; PR #121, #123 |
| Agent spec and plan review passes before code | P10, P7 | 2026-09 | In use | 47519cb, 18c4efc, ffbb600 |
| Plan checkboxes for progress | P1 | 2026-03-27 | Never used | 0 `- [x]` in 27 plans |
| Spec "Status:" line | P1 | 2026-03-31 | Changed: written once, never updated | spec headers; PR #130 versus "not yet built" |
| future_work.md DONE/REMAINING | P1, P3 | 2026-04-01 | Abandoned 2026-05-19 | `docs/active/future_work.md` |
| Folder lifecycle active/archive/done/archived | P1, P12 | 2026-04-04 | Abandoned 2026-05 | `docs/README.md` |
| Design-doc "Current State / Built and Shipped" checklist | P1, P7 | 2026-05-20 | Abandoned 2026-05-21 | `docs/orchestrator/design.md` |
| ADRs citing experiments | P6 | 2026-06-30 | Stalled at one ADR | `docs/adr/` |
| Experiments lab notebook (pinned SHA, n stated) | P6, P10 | 2026-06-30 | Stalled since 2026-07-06 | `experiments/README.md` |
| Archive tags for abandoned code | P3, P6 | 2026-04 | In use | tags `firebase-archive-v1`, `exp/pre-decomposition-simmer` |
| Issues as parking lot for deferred work | P3 | 2026-08 | In use, light | #107, #132, #87 |
| "Deferred" sections in PR bodies | P3 | 2026-08 | In use, not tracked onward | PR #123 |
| Stacked numbered PRs with per-PR plans | P9 | 2026-10-21 | In use | graph-slices pr1–pr4; PRs #120–#123 |
| CodeRabbit review + "address review" fix commits | P10 | 2026-03 | In use | 71 PRs reviewed; e2bb33b |
| Ruleset requiring review and checks | P10 | 2026-07-13 | Present but bypassed | ruleset 18894383; #122–#125 merged red |
| CI (orchestrator, relay, desktop, e2e; no worker) | P10, P2 | fe61699 2026-05-28 (PR #22) | In use, partial | `.github/workflows/test.yml` |
| Persona UX audit as issue checklist | P7 | 2026-04 (#7) | Checklist never updated | https://github.com/2389-research/orrery/issues/7 |
| Issue-to-agent bot (Jiffy) | P9 | 2026-10-27 | Abandoned | https://github.com/2389-research/orrery/issues/112 |
| Gotcha log "newest first" | P2, P8 | 2026-08-10 | One batch only | `docs/gotchas.md` |

## Open questions and thin evidence

- Whether the merges with red required checks used an admin bypass, or whether the ruleset was set to a mode that allowed them: the ruleset says `enforcement: active`. Bypass actors were not readable in the API response.
- Whether the simmer fence prevented later drift: the simmer files were barely touched after 2026-06-26, so its effect cannot be measured.
- The "agents repeatedly simplify" claim rests on one documented incident (#27).
- How much the human reads: apart from sugi-chan's approval of yjaguar's PR #25, no PR has a human review by a non-author. The inference that PR bodies are the human's reading surface comes from their style, not from recorded behaviour.
- Session-level practice (prompts, how subagents are launched) is not in the repo; only its outputs are (plan headers, PR text). No `.claude/` directory, skills or hooks are committed.
- Spec and plan files may have been edited in uncommitted working trees; committed history shows them as write-once.
- "Michael Sugimura" and "sugi-chan" share one noreply email; I treat them as one person.

