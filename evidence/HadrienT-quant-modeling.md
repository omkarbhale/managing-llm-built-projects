# HadrienT/quant-modeling

A one-person C++20/CUDA derivatives-pricing library (payoff scripting language, AAD, GPU Monte Carlo, xVA, PDE engines) carried all the way to a self-hosted FastAPI + React site, written since September 2026 almost entirely by Claude Code sessions steered through GitHub issues and per-topic "work package" design files.

## Studied

- URL: https://github.com/HadrienT/quant-modeling
- HEAD studied: `d4a61f3` (2026-12-08, "Merge pull request #476 from HadrienT/feat/wp33-pde-combined"). Date of study 2026-12-09.
- Clone: full clone (repo size 9,005 KB via `gh-axi api repos/HadrienT/quant-modeling --jq .size`), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/HadrienT-quant-modeling`.
- Sources: whole git history (961 commits); every tracked markdown file listed and the management files read (CLAUDE.md and its 65-commit history, `.claude/` skills and agent, `blueprint/` README, decisions, every WP status line, WP 23/26/27/33 in part, `etc/roadmap.md`, `etc/todo.md`, CI, pre-commit, `scripts/test_affected.py` docstring, `web/tests/discipline.test.ts`).
- GitHub: metadata of all 476 issues and PRs pulled through the REST API (140 issues, 336 PRs; comment counts, checkbox use, "Generated with" footers, open/close dates). Read in full: issues #133 (partial), #154, #176 (grep), #217 (body and 27 comments), #378, #384, #435, #448, #458, #467; PRs #8, #52, #232, #300, #443, #465, #472, #476, #480. Sampling: the issues and PRs the assignment notes named, plus the tracking/handoff issues (#217, #154, #384), the earliest PRs, and one whole recent unit of work (WP 33). Labels: only GitHub's nine defaults exist (`gh-axi label list`), none used meaningfully.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 1,565 tracked files; C++ `.cpp` 107,237 lines + `.hpp` 42,363 + `.cu` 4,049; Python 56,807; TS/TSX 58,706; markdown 26,076 lines in 74 files. `include/`+`src/` = 97,685 lines. Code bytes grew 1.4 MB (2026-08-31) → 6.9 MB (09-30) → 8.9 MB (10-31) → 11.5 MB (11-30) → 12.2 MB (12-09) | `( cd <clone> && git ls-files -z -- '*.cpp' \| xargs -0 cat \| wc -l )` etc.; `git ls-tree -r -l <rev>` summed over code extensions |
| Long-lived | First commit 2026-01-05 (`a5fdfde`), last 2026-12-08. Months: 2026-01 2, 02 13, 03 11, 07 7, 09 317, 10 100, 11 413, 12 98. Real activity is Sept–Dec 2026 (~3.3 months, 928 of 961 commits); Jan–Jul is a small human prototype | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 588 of 643 non-merge commits (91%) carry `Co-Authored-By: Claude ...` (non-merge trailer lines: Opus 5.5 383, Sonnet 5 98, Opus 5 92, Fable 5.2 15). Since 2026-09-01: 588 of 610 (96%); every non-merge commit Oct–Dec has the trailer. The 22 September commits without a trailer are in the same conventional-commit, WP-referencing style (Inferred: also model-written; absence of a trailer proves nothing). All 336 PR bodies end with "Generated with Claude Code"; 28 of 140 issue bodies do. Every commit to `CLAUDE.md` (56/56), `blueprint/` (237/238), `.claude/` (12/12) carries the trailer | `git log --format=%B \| grep -iE '^co-authored-by:'`; per-commit loop; API metadata in `tools-HadrienT-quant-modeling/items.tsv` |
| One person / tiny team | All commits by HadrienT (641 + 56 merges under one address, 132 + 130 GitHub-web merges and 1 commit under the noreply address) plus 1 commit authored "Claude" (`03a1e8c`, 2026-10-03). All 140 issues and 336 PRs opened by HadrienT; 0 reviews on any PR | `git log --format='%an\|%ae\|%P'`; `gh-axi pr list` review column = none for 336/336 |

Verdict: qualifies on all four criteria, with one qualification: "long-lived" rests on ~3.3 months of intense model-driven work (Sept–Dec 2026) on top of an older, small human prototype; the scout's "11 months" is calendar span, not activity. The scout's "64 of the latest 100 commits carry trailers" is right when merges are counted (64/100); among the latest 100 non-merge commits it is 100/100.

## What the project is

- Purpose (README.md at `d4a61f3`, CLAUDE.md lines 1–12): a derivatives-pricing library "exposed all the way to a usable product": C++ core → pybind11 wheel → FastAPI API → React/Vite front end, self-hosted behind a Cloudflare tunnel, with a live site deployed automatically from `main` (`deploy/autodeploy@.service`: "Deploy ~/%i when origin/main moves and its CI is green").
- C++ split, stated as an invariant in CLAUDE.md: payoff (`instruments/`), model (`models/`), numerical method (`engines/`), orchestration (`pricers/` registry + adapters); "No engine may branch on a product type; no instrument may read market data."
- Layers (CLAUDE.md "The chain, layer by layer" table): `include/quantModeling` + `src` (core, market, instruments, models, engines analytic/tree/pde/mc/xva, pricers, risk, utils, scripting, aad, gpu); `bindings/python`; `api/app` (routers, audit, telemetry, assistant, backtest, xva, local_vol...); `web/src` (`app/`, `features/`, `shared/`); `main.cpp` demo CLI.
- Four sibling repositories on the same server, each with its own CLAUDE.md, own the non-pricing concerns: `data-ingest` (all market data, Airflow → Postgres), `quant-platform` (Kafka audit, OTel, Grafana), `quant-backtest` (backtest engine as a pinned wheel), `AgenticEnv` (the MCP servers `codeintel`, `cppdev`, `kbase`, `qmharness` that Claude sessions use) (CLAUDE.md "Neighboring repositories").
- Hardware context that shapes the process: two V100 GPUs on the server; CI (GitHub-hosted) has no GPU, so GPU tests run only locally (CLAUDE.md "Tests: three levels").

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `CLAUDE.md` | Architecture, neighbours, commands, test levels, MCP tools, tracking rules, conventions, deployment | 219 lines, 19,266 bytes | `f7e0c70` 2026-09-08 ("adapt CLAUDE.md to this repo") | `66cbff1` 2026-12-04 | Claude (56/56 commits trailered) | Yes, 65 commits |
| Project skills (on demand) | `.claude/skills/{audit-telemetry,deploy,market-data,scripting-assistant}/SKILL.md` | Detail moved out of CLAUDE.md, loaded when the description matches | 35–51 lines each | `3ebd08e` 2026-12-04 | same | Claude | New |
| Method skill | `.claude/skills/hpc-finance/` (SKILL.md 171 + 4 reference files) | Rules for performance work: "measure → change one thing → prove the numbers did not move → record the gain"; library adoption table | 422 lines total | `d4f62fc` 2026-11-10 | `e7bd555` 2026-12-07 | Claude | Yes (8 commits) |
| Vendored skills | `.claude/skills/cccl/`, `.claude/skills/compute-sanitizer-diagnose-cuda-bugs/` | NVIDIA's skills "copied from NVIDIA/skills 75f335b", subordinated to hpc-finance ("these rules win") | 1,469 lines in 10 files | `e7bd555` 2026-12-07 | same | Copied by Claude | New |
| Subagent | `.claude/agents/ci-watcher.md` | Haiku subagent that watches a PR's CI and reports green or the failing log excerpt; read-only | 103 lines | `296077a` 2026-12-04 | same | Claude | New |
| Work packages (design + status + lab notebook) | `blueprint/wp/00…33-*.md` (34 files) | One design file per large piece of work; status row; acceptance criteria; decisions; per-lot "what was done and measured" sections | 16,441 lines in `blueprint/` (WP 26 alone 3,309; WP 23 2,951) | `f7e0c70` 2026-09-08 | `ebc38b8` 2026-12-08 | Claude (237/238) | Yes, but unevenly (see P8) |
| Blueprint index + dependency graph | `blueprint/README.md` | WP table, mermaid dependency graph, sequencing, rules for all lots | 203 lines | 2026-09-08 | `6c8aeeb` 2026-12-05 | Claude | Table yes; graph frozen at WP 00–15 |
| Decision log (ADR) | `blueprint/decisions.md` | "Format ADR allégé", ADR-001…011 | 255 lines | 2026-09-08 | `b77013d` 2026-09-24 | Claude | No: superseded by per-WP decisions |
| Dependency matrix | `blueprint/dependencies.md` | Detailed matrix for WP 00–14 | 164 lines | 2026-09-08 | 2026-09-08 (1 commit) | Claude | No (frozen) |
| Strategy roadmap | `etc/roadmap.md` | "Document de stratégie, pas de spécification"; §0 status table per "chantier" (Fait / Reste); Part II per-derivative plan | 1,243 lines | `0854077` 2026-09-07 | `92f8400` 2026-12-01 | Claude | Status table stale since ~2026-10-12 |
| "Desk grade" checklist | `etc/todo.md` | Target features of a production library, no status markers | 225 lines | `ef655d3` 2026-02-14 | same (1 commit) | Pre-agent era | No (frozen) |
| Target layout | `etc/structure.md` | Target layout of the pricing module | 365 lines | 2026-02-14 | 2026-12-01 | mixed | Rarely |
| Design explainer | `etc/bytecode-aad-gpu-ordre-2.md` | What goes beyond the reference books; CLAUDE.md: "Keep it up to date when this code changes" | 1,187 lines | 2026-10-03 | 2026-12-01 | Claude | Yes (18 commits) |
| Bibliography | `etc/bibliographie.md` | Reading list | 316 lines | 2026-10-01 | 2026-11-11 | Claude | Occasionally |
| Research notes | `reports/…md`, `research_notes/…/` (8 files) | "Deep research run 2026-12-05" on published closed forms usable as test oracles | 8 files | `2206122` 2026-12-07 | same | Claude | Moved out after the studied HEAD (PR #480, merged 2026-12-09) |
| Runbook | `deploy/RUNBOOK.md` | Operations of the self-hosted site | 658 lines | 2026-09-09 | 2026-12-01 | Claude | Yes (24 commits) |
| Issue tracker | GitHub Issues | "The project's 'JIRA'"; tasks, bugs, tracking issues, deferred lists, session-resume notes, maintainer decisions | 140 issues, 26 open; 226 comments | issue #4 (WP 00) | ongoing | Claude through the owner's `gh` account | Yes |
| PRs | GitHub PRs | One per lot or fix; bodies with measurements and gate results; stacks combined into one PR | 336 (273 merged, 61 closed, 2 open), 0 reviews | #8 2026-09-09 | ongoing | Claude | Yes |
| CI | `.github/workflows/ci.yml` | format-check (clang-format 18), build-test (C++), pytest, pytest-ml, web (typecheck, lint, format, vitest, palette, build, bundle budgets, storybook, Playwright e2e), api-contract (OpenAPI + product-library drift), publish-image | 393 lines, 7 jobs | `ecadb5e` 2026-02-03 | `9130767` 2026-11-19 | Claude mostly | Yes (17 commits) |
| Local gate | `scripts/test_affected.py` (+ `scripts/tests/` fixtures, `test_watch.py`) | Three test levels; selects tests a change can affect from Ninja deps; compact output | 1,057 lines | `7ce1058` 2026-11-11 | `66cbff1` 2026-12-04 | Claude | Yes |
| Pre-commit | `.pre-commit-config.yaml` | clang-format 18 + black at commit; a pre-push cmake+ctest stage that "is not installed" | 22 lines | 2026-02-03 | `c8d340b` 2026-09-19 | mixed | Yes |
| Architecture tests | `web/tests/discipline.test.ts` + ESLint `no-restricted-paths` | feature cannot import feature; `shared/` imports neither `features/` nor `app/`; feature file ≤ 230 lines; no wild `fetch`; no hex colours | ~100 lines | `5cf4a6a` 2026-09-08 | — | Claude | Yes (enforced in CI `web`) |
| Ops board | `scripts/status.sh`, `scripts/code_stats.py`, `scripts/check_infrastructure.py` | One-screen production health board; code figures "counted, never typed" for the site's Infrastructure page | — | 2026-09-25 / 2026-12-01 | 2026-12-01 | Claude | Yes |
| Out-of-repo memory | Claude Code memory files on the maintainer's machine | Mentioned only in PR #443 ("two memory files that duplicated CLAUDE.md were deleted") | not in repo | — | — | — | Author says; not checkable |

## How work flows

Sizing and hand-out.
- Large topics get a work package file first: `blueprint/wp/NN-*.md` holds "why", scope, numbered maintainer decisions (D1…), a lot table with "Critère d'acceptation vérifiable" per lot, then per-lot "what was done and measured" sections appended as work lands (e.g. WP 23 §14.1–14.17; WP 33 §9–§14).
- Each lot becomes an issue that links back to the WP and states acceptance criteria as measurable checks (issue #458: "#411's table is within 1e-4 relative of the closed form at 400×200; second order ... measured in log-log; put-call parity holds to 1e-10 ..."). `blueprint/README.md` §7: "Un lot n'est pas terminé tant que ses critères d'acceptation ne sont pas vérifiables par une commande. « Ça a l'air bien » n'est pas un critère."
- One branch per lot; a PR per lot that "Closes #n". Commit sizes since 2026-09-01: median 301 changed lines, p90 1,967 (`git log --no-merges --since=2026-09-01 --shortstat`). Commit messages are long: median 133 words, p90 277.
- Issues are short-lived: 114 closed issues, median 1 day open, p75 4 days, max 43 (API metadata). 26 open issues are mostly measured follow-ups and studies.

Doing the work. Sessions run on the maintainer's server in a dev worktree (`~/quant-modeling`), with MCP tools from AgenticEnv (`codeintel` for clangd queries "instead of reading a whole file or grepping", `cppdev` for bounded builds/tests, `kbase` for literature, `qmharness` for reference pricing cases). Some sessions run unattended overnight: issue #217 comment "Night of 2026-11-13/14 (unattended run, stopped by the usage limit)"; issue #448 comment "Overnight 2026-12-08: resolved in #475".

Review and merge. No PR has a review (336/336 "none"). `main` is unprotected (`gh-axi api repos/HadrienT/quant-modeling/branches/main --jq .protected` → false). Gates are: the local `test_affected.py --pr` (the only place GPU tests run), CI on GitHub, and auto-deploy that only releases a `main` whose CI is green. PR bodies carry the gate output (PR #472 comment: "test_affected on this branch: CPU 1630 passed, pytest 1022 passed, GPU 126/127 (only the pre-existing #448)"). Stacks of dependent PRs are often closed and re-landed as one combined PR (15 merge commits from `combined/*`, `merge/open-prs` or similar branches, e.g. #200, #235, #265, #325, #476). Some PRs merged with failing checks: #8 ("5 passed, 15 failed"), #300 ("10 passed, 2 failed").

Unit of work 1, WP 33 (PDE engines), end to end:
1. Intent: the maintainer's decisions D1–D6 recorded in `blueprint/wp/33-pde.md` §3 "Decisions (maintainer, 2026-12-05)" (commit `6c8aeeb` 2026-12-05 "WP 33: finite-difference PDE engines, scope and decisions"; PR #464).
2. Plan: six issues opened within one minute, #458–#463 (P0, P1, P2, P3, P4, G), each linking the WP section and listing acceptance criteria (https://github.com/HadrienT/quant-modeling/issues/458).
3. Agent work: P0 in PR #465 (merged 2026-12-06; body lists measurements and the 9 property tests rewritten in `tests/testPDE.cpp`), P1a in #466, then an overnight stack #468, #469, #470, #472, #473, #474 plus #475, each with its own measured body.
4. Review/merge: the seven stacked PRs were closed with "Superseded by #476, which combines the whole stack (and #475) into one PR. Branch kept." (https://github.com/HadrienT/quant-modeling/pull/472); #476 merged 2026-12-08 with "6 passed, 0 failed, 1 skipped" checks and the maintainer's decision commit `ebc38b8` ("WP 33: the site keeps the particle SLV calibration (maintainer's decision)").
5. Status: WP 33 header row updated to "*In progress* (2026-12-08). **P0 done** (#458, PR #465) ... the maintainer decided on 2026-12-08 not to switch for now".
6. Follow-up: the new engine was used as an independent oracle and opened bug issues against older code: #467 "Library Monte Carlo prices daily knock-outs high, by 1.5 % on the double no-touch (found by the PDE, #459)", #471 (Heston COS truncation, "found by the 2D PDE"), #478 (Dupire grid "found by the forward PDE"), #479 (deferred measurement "once the GPUs are free").

Unit of work 2, CLAUDE.md trim (the assignment's pointer):
1. Intent: issue #435 (2026-12-04) "Trim CLAUDE.md without losing information (skills, no duplicates with memory, MCP review)": "The maintainer is satisfied with the results it gives, so the goal is a light trim, with **no loss of information**", checklist including "Do **not** compress into abbreviations".
2. Work: `3ebd08e` moves detail to four skills, ML commands to WP 25, test-selection rules to the `test_affected.py` docstring.
3. PR #443 (merged 2026-12-04, no review) states what was kept on purpose ("the rules a session must apply without a trigger") and what was not done ("the `/context` measurement before/after ... interactive ... on the maintainer's side").
4. Follow-up the same evening: `66cbff1` adds the `cppdev` section back into CLAUDE.md (#444), so the file regrows from 215 to 219 lines within hours.

## Findings by problem

### P1 Cannot tell what is done

What they do: three layers of status, none of which needs running the code. (a) A mandatory status row at the top of every work package: "*Done*, *In progress* or *Set aside*, then what was delivered, what was set aside or became obsolete and why, and the issue that holds what remains. Update it in the same PR as the lot that changes it, so that the work packages alone say what is done and what was dropped" (CLAUDE.md "Tracking work", added `c446659` 2026-11-17). (b) Tracking issues with checklists per lot (#133 for WP 23 X0–X14, all ticked with PR numbers; #217 for WP 26 with a "Lots | Issue | State" table and dated "State, 2026-11-xx" comments). (c) "Resume" issues written for the next session: #384 "Where the #381 work stands on 2026-11-26, and what comes next, so that the next session starts from this issue alone".

Evidence: 33 of 34 WP files carry a status at HEAD (loop over `blueprint/wp/*.md` grepping the status row). #217's body opens "Where the performance chantier stands, so that a new session can pick it up from here" and lists "Deployed", "Open PRs (not merged)", "Measured, not adopted", "Left, each a lot of its own", "Decisions pending".

Cost: the status rows are long prose (WP 33's status cell is ~1,000 characters); #217 accumulated 27 comments. WP 26 grew from 408 to 3,309 lines in 23 days (`c6b7e00` 2026-11-10 to `8308ff7` 2026-12-03; 101 commits counting merges, 90 without), much of it measurement logs.

Where it breaks: WP 23 (2,951 lines) has no status row at all, although `c446659` said "WP 23 and 24 follow with their own PRs"; only WP 24 followed. WP 25 says "In progress" while #217 (2026-11-17) says "ML (#176) put aside by the maintainer" and #435 (2026-12-04) says "WP 25 is set aside". The rule ties status updates to "the PR of the lot that changes it", so a decision taken without a lot (setting ML aside) never reaches the WP. Issue #384's closing comment had to be corrected: "#383 is handled in PR #385, which is **not merged yet** (it was open when this issue closed)".

### P2 A fix keeps coming back

What they do: property tests and independent oracles rather than golden numbers (CLAUDE.md: "preferably a *property* test (call-put parity, `in + out = vanilla`, monotonicity bounds, convergence order measured in log-log)"); bit-for-bit determinism rules (hpc-finance rule 1); "The CPU tape stays the oracle" for every new derivative (blueprint README WP 27 row); tests that assert performance properties (register caps); GPU tests run locally because "the CI has no GPU, nothing else will run those tests".

Evidence of recurrence: issue #448 "GPU: 8 library SLV adjoint kernels capped at 128 registers again" — #361 had brought them under; the test caught it; the resolution (#475, `3eba11c`) accepted the cap for knock-out scripts with measurements ("capped they run 3–7 % faster than uncapped with identical bits") and narrowed the test. Register pressure recurs across #130, #350, #361, #427, #448. #293 "did not reach `main`: merged 37 s after #289 into #289's branch. Reopened unchanged as #294" (#217 comment, 2026-11-17) — a stacked-PR mistake. The new PDE engine found bugs in older engines (#467, #471, #478): Inferred: fixes that looked complete under one oracle were wrong under another.

Cost: GPU suite 4–7 minutes (later 29 min in the docstring example), run by hand; every bug found by a new oracle becomes a new open issue.

Where it breaks: CI cannot catch GPU regressions; only the session's discipline to run `--pr` does (issue #448 text: "CI has no GPU, so nothing else catches it").

### P3 Deferred things vanish

What they do: deferred items are kept twice on purpose — a numbered "Améliorations notées" list inside the WP and a mirroring issue. WP 23 §20: "Ce que les lots X4 à X6 ont laissé de côté ou révélé, pour ne pas le perdre ... La même liste est suivie dans l'issue GitHub #154". Issue #154 holds ~70 IDs (A1–A9, B1–B8, S1–S7, K1–K5, G1–G9, C1–C6, T1–T5, P1–P5, X8-A1–A8, M1–M10), ticked with dates and PRs, and a reconciliation note: "*Updated 2026-11-17 against `blueprint/wp/23-xva.md` §20 and the code: twelve items done since the list was written, G6 measured and not adopted ... The other unticked items were checked in the code and are still open.*" "Measured, not adopted" is a recorded outcome (G6, SLEEF in #217). PRs open follow-up issues as they finish (#380 "follow-up" of #369; #452 "(#432 follow-up)"; #479).

Evidence that it still leaks: the "WP 23 status follows in its own PR" promise of `c446659` (2026-11-17) never happened (WP 23 unchanged since `ae5a332` 2026-11-17, no status row). Issue #378 (cleanup) has explicit "Out of scope (left as they are on purpose)" and "C3: needs a decision from the maintainer (list, do not act)", later answered in a comment (2026-12-01).

Cost: two copies of each deferred list must be reconciled by hand (the #154 footnote shows one such pass).

### P4 The instructions keep growing

What they do: one root CLAUDE.md, periodically trimmed, with detail pushed to on-demand skills, a subagent, script docstrings and WP files. PR #443: "CLAUDE.md goes from 3,577 to 2,747 words (-23 %), with no information dropped: every rule stays in CLAUDE.md, the detail moves elsewhere with a one-line pointer." Kept on purpose: "the rules a session must apply without a trigger".

Evidence: CLAUDE.md 107 lines (2026-09-08) → 145 (09-19) → 182 (10-01) → 196 (10-13) → 179 (10-31, translated to English) → 206 (11-11) → 225 (11-26) → 273 lines / 24,543 bytes (12-04, peak) → 215 (trim) → 219 (same evening). Most growth came from operational lessons appended as one-liners (e.g. "two versions wipe each other's `.ninja_log` and the next build rebuilds everything (#439)"; "Never bypass it with `--no-verify`"; "do not filter it (no `| tail`, `| grep` ...)").

Cost: 65 commits touch CLAUDE.md in 3 months; the trim itself was a tracked issue and PR.

Where it breaks: the trim regrew within hours (`66cbff1`). Issue #435 itself notes the file is "not the main cost: tool results are", so instruction size is treated as low priority ("Low priority").

### P5 Cannot tell which part a change belongs to

What they do: boundaries written as rules and enforced where cheap. CLAUDE.md fixes the C++ split and the sibling-repository boundaries ("Missing data is fixed there, not here"; "No backtest computation in this repository"; contracts in `~/quant-platform/docs/contract.md`, `~/quant-backtest/docs/contract.md`). Front-end boundaries are enforced by ESLint and `web/tests/discipline.test.ts` (feature cannot import feature; file ≤ 230 lines). The `codeintel` MCP `code_includes direction: included_by` and `code_callers` are prescribed "before changing a signature or an interface, to know every site". `test_affected.py` maps a change to the tests it can affect from Ninja's dependency graph.

Evidence: discipline test verified at HEAD (largest non-test feature file 229 lines, `web/src/features/pricing/ResultsPanel.tsx`; test excludes `*.test.*`). PR #52 found "`DatedAsianPreview.tsx` was 246 lines (cap 230)" hidden behind a failing lint step. Issue #378 C0 asks for one table of "every way a script runs, what it is for and what checks it" because the roles "are written nowhere in one place" (done in `8fcc7ed`, 2026-12-01).

Where it breaks: C++ boundary rules ("no engine branches on a product type") have no automated check that I found; they rely on the instruction file and the `PdeProblem`-by-visitor style decisions (WP 33 D1).

### P6 Decisions do not persist

What they do: decisions are dated and attributed to the maintainer, and written where the next session reads them: in CLAUDE.md for cross-cutting rules ("**Performance first, the books as references (decided by the maintainer on 2026-11-12).**"), in numbered decision lists in WPs (WP 33 §3 D1–D6; WP 23 §14.12 "Décisions D2, D3 et D4 (2026-10-02)"; per-WP ADR series ADR-A1…A10, G1…G7, M1…M5, S1…S8, X1…X2), and in tracking-issue comments ("**Maintainer's decisions, 2026-11-16 evening** (asked one by one)" in #217, twelve decisions). Six commit subjects contain "(maintainer's decision" (e.g. `ebc38b8`; `3732b00`, "Delete the hand-written GPU derivatives (maintainer's decision, WP 27 §14.13)"). `blueprint/decisions.md` header: "révoquer [une décision] demande d'écrire ici pourquoi, pas de la contourner en douce".

Evidence that decisions do get reopened, visibly: the Yahoo Finance fallback policy changed three times and each change was written down: CLAUDE.md said "to be removed"; `d50aaa0` (2026-09-19) "The maintainer decided otherwise: they stay, so the API keeps working while data-ingest is not reliable"; `eaa6db9` (2026-11-26) removed them ("removed by the maintainer on 2026-11-26 (WP 31: Yahoo's data is not trusted)"). The "stop adding products" rule ("Roadmap rule not to be bypassed") was lifted in `c3e4165` (2026-11-17) with a one-line commit.

Cost: decisions are scattered across CLAUDE.md, ~10 WP files, skills, and issue comments; the central `decisions.md` stopped at ADR-011 (2026-09-24). The lifted product rule is still stated as in force in `etc/roadmap.md` §0 ("Elle est **gelée** : un 43ᵉ script n'aurait pas plus de valeur qu'un 25ᵉ payoff").

### P7 The product drifts from the intent

What they do: intent is written at three levels. `etc/roadmap.md` Part I (strategy: "transformer une bonne librairie de pricing en un projet qui fait passer un entretien quant / quant dev"; chantiers 0–5 with "Ce qu'il ne faut pas faire"); `blueprint/README.md` §2 three "non négociables" qualities for the front end ("jamais un prix sans son erreur standard"; "Un chiffre gris et daté vaut mieux qu'un chiffre faux et confiant"); `etc/todo.md` "Checklist Desk Grade". Product checks against intent are done by measuring against the market and independent references (issue #384: price moves measured across models before switching surfaces "then the maintainer's decision on the price moves"; #393, #467 found by comparison).

Evidence: WP 28 (information architecture) is an explicit intent-vs-product audit: a table of "Finding | Where | Consequence" ("11 navigation entries on one flat line"; "xVA exists twice") then a target, status "done (#290)". The roadmap §0 table was a status-against-intent table ("Chantier | Fait | Reste") updated through 2026-10-12.

Where it breaks: `etc/todo.md` has no status markers and has not changed since 2026-02-14, so it cannot show where the product stands against it; the roadmap §0 table still lists xVA "4c–4d, le capstone" under "Reste" although issue #133 shows lots X0–X14 done by mid-October.

### P8 Documents drift from the code

What they do: generated artefacts with CI drift checks (`api-contract` job: "Regenerate OpenAPI types and check drift", "Regenerate the product library and check drift"; ADR-005 "Types générés depuis l'OpenAPI, avec test de dérive"); a test that fails until `page_requests.json` is regenerated (CLAUDE.md commands table); `pytest` validates the assistant prompt's examples "against the parser"; figures for the site "counted, never typed" (`scripts/code_stats.py` docstring); explicit "correct the stale sections" passes (`6e251ca` 2026-09-19: "CLAUDE.md said the prod worktree is on web/14-deploy (deleted...), that the front is being rewritten (merged), gave outdated size figures, and claimed pre-commit / pre-push hooks that are not installed"); a doc-dedup lot (#378 C2, `92f8400`: `etc/ROADMAP.md` vs `etc/roadmap.md` "collide on a case-insensitive file system").

Doc claims I checked against the code at `d4a61f3`:
- CLAUDE.md "~77,000 LOC of C++ (`include/` + `src/`), ~125 GoogleTest files (over 1,200 cases)" (set in `48343ab` 2026-10-13): measured 97,685 lines in `include/`+`src/`, 164 `tests/*.cpp` files, 1,741 `TEST*(` macros. Stale.
- CLAUDE.md "Front end | `web/src/` | React 18 + Vite + TypeScript": `web/package.json` has `"react": "^19.0.0"` (WP 00 and PR #8 say React 19). Wrong since the first CLAUDE.md.
- README "a local LLM drafts it": the assistant moved to the Anthropic API in `930ff21` (2026-11-19); README last changed 2026-11-04. Stale.
- `blueprint/README.md` dependency graph still contains `WP99[99 · Travail perdu]` and sequencing "4 — Métier | 07, 99, 10" after WP 99 was deleted in `c446659`, whose diff removed only the table row. The graph stops at WP 15 although CLAUDE.md says to consult it "before starting a work package". Title still "Blueprint — réécriture du front `web/`" while it now specifies the C++ core WPs 16–33.
- WP 25 status "In progress" vs "set aside" (see P1); WP 23 no status.
- `etc/roadmap.md` §0 vs #133 (see P7) and vs the lifted product rule (see P6).
- CLAUDE.md "`blueprint/` and `etc/` are historically in French: new content there is in English too": WP 33 (2026-12-05) is in English; `blueprint/README.md` and `decisions.md` remain in French.
- Verified true: `api-contract` drift job exists; discipline test enforces 230 lines; pre-push stage is defined but CLAUDE.md correctly says it "is not installed".

Cost: drift is found by occasional sweeps, not by a check; the hand-typed figures in CLAUDE.md are the kind of thing `code_stats.py` was written to avoid, but only for the site.

### P9 Work is badly sized or handed out

What they do: lots with numbered IDs (X0…X14, P0…P6, L1…L8, P0…P4/G) sized so each is a branch, an issue and a PR; stacked PRs with explicit merge order in bodies ("**Merge #468, #469 and #470 first**: this branch is built on them", #472); stacks combined into one PR when they pile up (#476 body: "Combines the overnight stack into a single PR ... The seven PRs are closed in favour of this one; each one's description stays the reference for its measurements"); a cheap subagent for waiting work (ci-watcher on Haiku: "Use it instead of polling `gh` from the main session"). GPU runs from every session "go one at a time (a host-wide lock)" (hpc-finance skill).

Evidence of handoff failure modes: a stacked PR merged into its base branch instead of `main` (#293 → #294, #217 comment). Unattended runs stop mid-lot at the usage limit and leave "an untracked header ... in the dev directory" (#217 comment, 2026-11-14). 61 PRs closed unmerged, many superseded by combined PRs.

Where it breaks: combined PRs of 7 lots (#476) and PRs merged with failing checks (#8, #300) make the PR an unreliable unit of review; Inferred: this is acceptable here only because nobody reviews PRs and the gate is tests plus measurements.

### P10 Cannot trust the output

What they do: trust is placed in tests and measurements, not reading. Every PR body carries measurements and test counts; the hpc-finance rule "Fast code that changes a price is a bug. Every optimization here is judged on two numbers: the **measured** speed-up and the **proof** that the results did not move"; #378's rule "Every PR of this issue is **behaviour-preserving**: Same bits ... Same API ... Same speed ... A regression of 2 % or more blocks the PR"; oracles kept on purpose ("The tree evaluators ... and the CPU tape: they are the **oracles**, so they stay"); independent references (exact simulation, PDE, published closed forms; research notes "Published oracles and degenerate cases per product", `2206122`); a bounded tolerance decision ("CPU and GPU ... prices within 1e-12 relative, risks within 1e-10 relative"). Regulatory constants must be rechecked against the primary text (WP 23: "un chiffre recopié de mémoire n'a pas sa place dans une formule réglementaire").

Evidence: 0 PR reviews out of 336; the human's role appears as decisions "asked one by one" (#217) and as choices on measured trade-offs (WP 33 "the maintainer decided on 2026-12-08 not to switch for now"). The ci-watcher subagent is "read-only: it never pushes, merges, comments or reruns".

Where it breaks: the model's own reporting can be wrong (#384 correction); GPU correctness depends on a local run nobody else repeats; `main` is unprotected and PRs merged with red checks.

### P11 Overwhelm over time

What they do: GitHub Issues as the single queue ("At the start of a session: `gh issue list --state open`"; "Issue handled → `gh issue close <n> --comment "done in <sha>"`"); tracking issues with a "Start here" block and "Next, in order:" lists (#217 comment 2026-11-25: six numbered next steps); maintainer decisions batched and asked one by one; long commit messages (median 133 words) that explain the measurement; the production health board `scripts/status.sh` ("One-screen health board ... Read-only").

Evidence: velocity is very high (413 commits in November, 16 PRs opened on 2026-12-04 and 12-05 alone, per API metadata) and the backlog stays small (26 open issues; median issue life 1 day). Inferred: the human's attention goes to the tracking issue, the WP status rows, and decision prompts, not to code.

Where it breaks: the tracking issue #217 is itself long (27 comments) and its body has stray blank lines and dated bullets appended; WP files became thousands of lines long, so "read the WP" is no longer a cheap way to re-enter a topic.

### P12 Document sprawl

What they do: an explicit rule against session handoff files: "**Never** a markdown handoff file between sessions. A task that outlives the session is an issue." (present since the first CLAUDE.md, `f7e0c70`, as "**Jamais** de fichier markdown de passation entre sessions"). Design lives in one WP per topic; "A work package that no longer serves anything is deleted, not left stale" (WP 99 deleted). Duplicated docs merged (#378 C2). Research notes moved to the agent-environment repository next to the knowledge-base manifests (PR #480, merged 2026-12-09 after the studied HEAD: "it now lives in AgenticEnv, next to its ingestion manifests").

Evidence: only 2 markdown files ever deleted (`git log --diff-filter=D`: `blueprint/wp/99-recovered-work.md`, `etc/ROADMAP.md` plus `.txt` duplicates); no handoff/notes/plan files exist in history. Markdown files 35 (2026-09-30) → 40 → 51 → 74 (2026-12-09); December's +24 are mostly vendored NVIDIA skills (11 files) and research notes (8).

Where it breaks: sprawl moved inside files instead of across them (WP 26 3,309 lines; WP 23 2,951), and into issues (#154 ~70 items, #217 27 comments). Five places hold "where things stand" (WP status rows, tracking issues, roadmap §0, todo checklist, CLAUDE.md "Reference documents" table) and they disagree (P7, P8).

### Other: Session-cost engineering (context and tokens)

What they do: treat the agent's context as a budget. MCP tools are preferred because "it costs a fraction of the tokens" (CLAUDE.md, `codeintel`); `test_affected.py` output is compact and must not be filtered ("a filter can cut a failure's detail"); the CI watcher runs on Haiku; issue #435 estimates CLAUDE.md at "~5k tokens ... re-sent with every API call ... mostly from the prompt cache" and asks to review MCP servers that "inject long instructions on every call". Evidence: issues #434–#437 (all 2026-12-04) and their PRs.

No evidence found for: none (every problem had some evidence).

## Intent and status: the hypothesis

Partly present, in three generations, and the third is what survives.

1. Strategy roadmap with a status table (2026-09-07 → ~2026-10-12). `etc/roadmap.md` writes the high-level wishes (chantiers 0–5, a thesis, "what not to do") and §0 "Où on en est (septembre 2026)" checks the product against them in a "Chantier | Fait | Reste" table. It was updated by feature commits (`a197f9e` 2026-09-25 "where each chantier stands, library frozen"; `60811f0` 2026-09-28 "chantier 3 done (WP 19), what comes next"; `ad72442` 2026-10-12 ML row). After that, its rows stopped moving: chantier 4 still lists the xVA capstone under "Reste" although tracking issue #133 ticks X0–X14. Inferred: abandoned as a status surface once work moved to WP-level tracking, but never marked as such; CLAUDE.md still calls it "A strategy document, not a spec".
2. Front-end blueprint (2026-09-08). Wishes (three non-negotiable qualities), 16 WPs with verifiable acceptance criteria, a dependency graph and phases. Executed in a single day as PR #8 (31 commits dated 2026-09-08). Its graph and phases were never extended beyond WP 15.
3. Work-package status rows plus tracking issues (2026-11-17 onward). The rule in CLAUDE.md makes each WP say Done / In progress / Set aside, what was delivered, what was dropped and why, and which issue holds the rest; deferred items are kept as numbered checklists in both the WP (§20 in WP 23) and an issue (#154) with a reconciliation note "checked in the code". This is the closest match to the hypothesis: decisions written down (D1…, ADR-*), the product checked against them by measurement, and checklists that show where things stand. It works well per topic (WP 33's status row cites every lot's issue and PR). Its gaps: no roll-up across WPs (the README table has no status column; the graph is stale), WP 23 never got its status, WP 25's status contradicts a later decision, and a decision without a lot never reaches the file.

The desk-grade checklist (`etc/todo.md`) is a wish list with no status column and has never been updated since February; it is an intent document nobody checks the product against.

## Instruction files in detail

Only one instruction file in the repository (no AGENTS.md, no nested CLAUDE.md, no `.cursor` etc.; `git ls-files | grep -iE 'agents.md|claude.md|copilot|cursor|windsurf|cline'` → `CLAUDE.md` only). Layering: CLAUDE.md (always loaded) → `.claude/skills/*` (descriptions always, bodies on demand) → `.claude/agents/ci-watcher.md` (Haiku subagent) → MCP tool descriptions from AgenticEnv (`.mcp.json` "per machine, not tracked") → docstrings (`scripts/test_affected.py`) and WP files referenced by pointer → Claude Code memory files outside the repo (PR #443).

CLAUDE.md size over time (`git show <c>:CLAUDE.md | wc -l`):

| Date | Commit | Lines | Bytes | Event |
|---|---|---|---|---|
| 2026-09-08 | `f7e0c70` | 107 | 5,647 | Adapted "to this repo" (French) |
| 2026-09-19 | `6e251ca` | 142 | 9,416 | Stale sections corrected (PR #52) |
| 2026-09-19 | `8a3c40b` | 145 | 9,647 | Market-data policy decided |
| 2026-09-24 | `b77013d` | 176 | 12,027 | quant-platform wiring |
| 2026-10-02 | `164374f` | 185 | 14,076 | xVA lots |
| 2026-10-13 | `aeca8ed` | 196 | 17,430 | |
| 2026-10-31 | `27349b1` | 179 | 16,303 | Translated to English |
| 2026-11-11 | `7ce1058` | 206 | 18,355 | Three test levels |
| 2026-11-17 | `c3e4165` | 209 | 18,808 | Product rule lifted |
| 2026-11-17 | `c446659` | 215 | 19,311 | WP status rule |
| 2026-11-27 | `9c0a27b` | 225 | 20,533 | Market-data detail |
| 2026-12-04 | `b7b234e` | 263 | 23,390 | MCP tools section |
| 2026-12-04 | `296077a` | 273 | 24,543 | ci-watcher (peak) |
| 2026-12-04 | `3ebd08e` | 215 | 18,544 | Trim to skills (#435) |
| 2026-12-04 | `66cbff1` | 219 | 19,266 | cppdev tools back in (#444) |

Structure at HEAD: what the project is + the inviolable C++ split; layer table; neighbouring repositories; market data (one rule + skill pointer); scripting assistant (one rule + skill pointer); commands table (16 rows, several with measured memory figures, e.g. "16 measured at ~1.7 GB above what already runs on the machine"); three test levels; MCP tools; tracking work; reference documents; a dated maintainer decision; conventions; deployment (+ skill pointer).

How it is kept small: periodic, tracked trims (#435) with a stated principle — rules stay in CLAUDE.md, task-specific detail moves to a skill whose description triggers it, procedures move to the script's own docstring, topic commands move to the WP. Moved out in `3ebd08e`: quota/env vars of the assistant, `QM_OPTION_DATA`/`QM_VOL_SURFACE` detail, quant-platform transport and replay, deployment narrative, ML commands, GPU benchmark list, test selection rules. Explicitly refused: abbreviation ("the saving is tiny and the text becomes easier to misread", #435).

Why it is not smaller: each operational incident adds a one-liner with its issue number (#403, #439, ADR-005), and the commands table carries measured parameters. Inferred: the file is also the only place where cross-repository boundaries and the "never" rules live, so it cannot shrink much below ~200 lines without moving those.

Skills: hpc-finance (171 lines) is the method skill and the most edited (8 commits); its rule 8 subordinates two vendored NVIDIA skills ("NVIDIA's skills ... are advice; these rules win ... never follow an 'upgrade CUDA' suggestion").

## What the human reads and what is trusted

- Read by the human (Inferred from the artefacts that address the maintainer): decision prompts collected in tracking issues ("asked one by one", #217); WP "Decisions" sections; PR bodies' measurement tables when a displayed number moves ("displayed greeks move; the PR says so", #217 comment); the live site (a "front-end test of the live site found Vibrato's gamma wrong", #217 comment 2026-11-16).
- Trusted without reading: the code (0 reviews in 336 PRs); CI results; `test_affected.py --pr` output reported in PR bodies; auto-deploy after green CI.
- Gates that exist: CI (7 jobs, including API-contract drift, bundle budgets, Playwright e2e); pre-commit formatting on the server; local GPU suite; property tests and oracles; bit-for-bit determinism tests; the 230-line front-end cap; deploy only on green CI with rollback ("A failed deploy that was rolled back leaves the unit `failed`", `deploy/autodeploy@.service`).
- Not gated: branch protection (none), review, C++ layering rules, doc freshness.

## How practices changed over time

- 2026-01 → 2026-03: human prototype, terse commits ("(quant-modeling) Feat : A lot", `f44da4f`; "too big to comment", `deb9d32`). CI and pre-commit added 2026-02-03 (`ecadb5e`). `etc/todo.md` checklist 2026-02-14.
- 2026-07-24: "Phase 1/2/3" commits (QMC, Sobol) without trailers (Inferred: early model work).
- 2026-09-07: strategy roadmap (`0854077`).
- 2026-09-08: CLAUDE.md "adapted to this repo"; front-end blueprint WP 00–15 + ADR-001…010 + dependency matrix; whole rewrite landed the same day (PR #8; 31 commits dated 2026-09-08). Rule "GitHub Issues, no handoff markdown" present from day one.
- 2026-09-10 → 09-26: WP 16, 17, 18, 19 added as large design/reading-companion files; ADR-011 (2026-09-24) is the last central ADR.
- 2026-09-19: first "stale sections" correction of CLAUDE.md (PR #52); market-data policy recorded as a maintainer decision.
- 2026-09-25 → 10-12: roadmap §0 status table maintained; then stops.
- 2026-10-01 → 10-13: WP 23 xVA with lot table, tracking issue #133, deferred list §20 + issue #154.
- 2026-10-31: CLAUDE.md translated to English; English becomes the default for all new docs.
- 2026-11-10: hpc-finance skill (first skill); WP 26 + tracking issue #217 with "Start here" handoff block; tag `v1-pedagogical`.
- 2026-11-11: three test levels and `scripts/test_affected.py` (PR #232, merged via #235).
- 2026-11-13/14: first recorded unattended overnight run.
- 2026-11-17: WP status rule; WP 99 deleted; product rule lifted.
- 2026-11-26: "Resume" issue #384 as a session handoff.
- 2026-12-01: cleanup issue #378 lots (doc dedup, dead code, execution-path table).
- 2026-12-04: context-cost day: #434 compact test output, #435 CLAUDE.md trim into skills, #436 MCP tools, #437 Haiku CI watcher, #444.
- 2026-12-05 → 12-08: WP 33 with maintainer decisions up front; overnight stack combined into #476; NVIDIA skills vendored; research notes added then moved to AgenticEnv (#480, merged 2026-12-09, after the studied HEAD).

## Tried and abandoned

- Central ADR log `blueprint/decisions.md`: introduced 2026-09-08 (`f7e0c70`), last entry ADR-011 2026-09-24 (`b77013d`). Replaced by decisions inside each WP (ADR-A*, G*, M*, S*, X*, D1…), dated "maintainer's decision" lines in CLAUDE.md and skills, and decision comments in tracking issues. No stated reason; Inferred: decisions became topic-specific and live next to their measurements.
- Roadmap §0 as the project status board: introduced 2026-09-25 (`a197f9e`), last row change 2026-10-12 (`ad72442`). Replaced by WP status rows (2026-11-17) and tracking issues. Not marked as retired; the stale table remains.
- Blueprint dependency graph and phase plan: introduced 2026-09-08, never extended past WP 15; CLAUDE.md still says to consult it. Effectively replaced by "Depends on" rows inside each WP header (e.g. WP 33 "Depends on WP 30, WP 31, WP 32, WP 17").
- "Stop adding products" rule: introduced 2026-09-08 in CLAUDE.md ("Règle de la roadmap qu'il ne faut pas contourner"), exception added 2026-10-03, lifted 2026-11-17 (`c3e4165`); no reason in the commit.
- Book fidelity for WP 16/17 (Savine): dropped 2026-11-12 ("Performance first, the books as references", CLAUDE.md; WP 27 design `77f8b32`), with the book implementation kept as oracle.
- Pre-push hook running cmake+ctest: claimed in the first CLAUDE.md ("Le hook pre-push lance `cmake + ctest`"), found not installed in PR #52 (2026-09-19); still defined in `.pre-commit-config.yaml`, replaced by the three test levels and `test_affected.py --pr` (2026-11-11).
- Local LLM (`llama-server`) for the product's scripting assistant: replaced by the Anthropic API 2026-11-19 (`930ff21`, issue #333 cost study, #337). Product-side, but it freed the V100s the GPU tests competed with (#217: "GPU tests then hit `out of memory` (environment, not regression)").
- French as the documentation language: dropped 2026-10-31 (`27349b1`); old French docs kept.
- In-repo research notes: added 2026-12-07 (`2206122`), removed by PR #480 (opened and merged 2026-12-09, after the studied HEAD) because they belong next to the knowledge-base ingestion manifests in AgenticEnv.

## Claims versus evidence

- Author says (PR #443): the trim moved detail "with no information dropped". Backed: the diff of `3ebd08e` shows each removed paragraph reappearing in a skill, WP 25 or the docstring. Not backed: the `/context` before/after measurement the issue asked for (PR says it was not done).
- Author says (CLAUDE.md): "the work packages alone say what is done and what was dropped". Partly backed: 33/34 WPs have a status; contradicted by WP 23 (none) and WP 25 (stale).
- Author says (CLAUDE.md): `blueprint/README.md` "holds the dependency graph between work packages". Contradicted: graph covers WP 00–15 and includes the deleted WP 99.
- Author says (CLAUDE.md): "~77,000 LOC of C++ ... ~125 GoogleTest files (over 1,200 cases)". Contradicted: 97,685 lines, 164 files, 1,741 test macros at HEAD.
- Author says (CLAUDE.md): "React 18". Contradicted: React ^19.0.0.
- Author says (CLAUDE.md): "The pre-push stage ... is not installed: nothing stops a push with red tests except CI." Consistent with config and with PR #52's finding.
- Author says (issue #154 footer): unticked items "were checked in the code and are still open". Not independently verified here.
- Scout said "HadrienT has 960 and claude 1": confirmed (960 = 641 + 56 + 132 + 130 + 1 across two addresses).

## Costs, limits, and what does not transfer

- Suits: a single expert owner with strong domain judgment who can state decisions crisply and check numbers (pricing errors in basis points, bit-for-bit reproducibility), on a domain with abundant independent oracles (closed forms, parity, PDE vs MC vs exact simulation, the CPU tape). Here "trust" is cheap to buy with measurements; in domains without oracles the same zero-review flow would not be safe.
- Suits: a single server with dedicated hardware where the agent can run the full suite including GPU; the local gate replaces CI for GPU code. Does not transfer to teams whose CI must be the only gate.
- Costs: very large design files (WP 26 3,309 lines) that double as lab notebooks; two copies of deferred lists; status that depends on the agent remembering to update a WP; 65 CLAUDE.md commits in three months; combined PRs that hide individual lots; no review at all.
- Limits: no cross-WP roll-up of status; README/graph/roadmap drift; decisions scattered across many files; the "never a handoff file" rule pushes handoff into long issue threads (#217) that need their own "Start here" summaries.
- Transferable ideas: per-topic design file with a mandatory status row naming the issue that holds what remains; deferred list as numbered IDs mirrored in an issue with periodic "checked in the code" reconciliation; "measured, not adopted" as a first-class outcome; maintainer decisions batched into a list and asked one by one; test selection by dependency graph with an instruction not to filter its output; moving task-specific instruction detail into triggered skills while keeping trigger-less rules in the root file; a cheap-model subagent for waiting on CI.

## Notable excerpts

- CLAUDE.md "Tracking work" (`d4a61f3`): "**Never** a markdown handoff file between sessions. A task that outlives the session is an issue."
- CLAUDE.md (`c446659`, 2026-11-17): "Update it in the same PR as the lot that changes it, so that the work packages alone say what is done and what was dropped. A work package that no longer serves anything is deleted, not left stale."
- `blueprint/README.md` §7 (`f7e0c70`): "Un lot n'est **pas** terminé tant que ses critères d'acceptation ne sont pas vérifiables par une commande. « Ça a l'air bien » n'est pas un critère."
- `blueprint/decisions.md` header: "Une décision n'est pas un dogme — mais la révoquer demande d'écrire ici pourquoi, pas de la contourner en douce dans un coin du code."
- `.claude/skills/hpc-finance/SKILL.md`: "Fast code that changes a price is a bug. Every optimization here is judged on two numbers: the **measured** speed-up and the **proof** that the results did not move."
- Issue #435: "Do **not** compress into abbreviations: the saving is tiny and the text becomes easier to misread."
- Issue #217 body: "Where the performance chantier stands, so that a new session can pick it up from here."
- Issue #384 body: "Where the #381 work stands on 2026-11-26, and what comes next, so that the next session starts from this issue alone."
- WP 23 §20: "Ce que les lots X4 à X6 ont laissé de côté ou révélé, pour ne pas le perdre. ... La même liste est suivie dans l'issue GitHub #154".
- CLAUDE.md tests section: "**The output of `test_affected.py` is already compact: do not filter it** (no `| tail`, `| grep`, nor a background run read from its end)."
- `scripts/code_stats.py` docstring: "The Infrastructure page's code figures (issue #404), counted, never typed."
- Issue #378: "Every PR of this issue is **behaviour-preserving** ... a test changed by a cleanup PR is a red flag".

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| GitHub Issues as the only task queue; no handoff markdown | P3, P11, P12 | 2026-09-08 | In use | CLAUDE.md `f7e0c70`; `d4a61f3` "Tracking work" |
| One design file per work package with lots, verifiable acceptance criteria, and appended "done and measured" sections | P1, P7, P9 | 2026-09-08 | In use (files very large) | `blueprint/wp/*.md`; WP 23 §14, WP 33 |
| Mandatory status row per work package, updated in the lot's PR | P1, P8 | 2026-11-17 | In use, with gaps (WP 23, WP 25) | `c446659`; PR #300 |
| Tracking issue with "Start here", lot table, dated state comments, "Next, in order" | P1, P11, P9 | 2026-10-01 (#133), 2026-11-10 (#217) | In use | https://github.com/HadrienT/quant-modeling/issues/217 |
| Session "resume" issue | P1, P9 | 2026-11-26 | Occasional | https://github.com/HadrienT/quant-modeling/issues/384 |
| Deferred items as numbered IDs in the WP and a mirroring issue, reconciled against the code | P3 | 2026-10-02 | In use | WP 23 §20; https://github.com/HadrienT/quant-modeling/issues/154 |
| "Measured, not adopted" recorded as an outcome | P3, P6 | 2026-11-16 | In use | #154 G6; #217 SLEEF comment |
| Dated maintainer decisions (D1…, per-WP ADR series, "(maintainer's decision)" commits, decisions asked one by one) | P6, P10 | 2026-09-19 | In use | WP 33 §3; #217 comment 2026-11-16; `ebc38b8` |
| Central ADR log | P6 | 2026-09-08 | Abandoned after ADR-011 (2026-09-24) | `blueprint/decisions.md` |
| Roadmap with chantier status table (Fait / Reste) | P1, P7 | 2026-09-25 | Abandoned in place (stale since 2026-10-12) | `etc/roadmap.md` §0; `a197f9e`, `ad72442` |
| Static "desk grade" checklist | P7 | 2026-02-14 | Frozen | `etc/todo.md` |
| CLAUDE.md trimmed into on-demand skills; rules stay, detail moves | P4 | 2026-12-04 | In use | `3ebd08e`; PR #443; issue #435 |
| Method skill with non-negotiable rules; vendored skills subordinated to it | P4, P10 | 2026-11-10 / 2026-12-07 | In use | `.claude/skills/hpc-finance/SKILL.md` rule 8 |
| Haiku subagent to watch CI | P9, Other: session cost | 2026-12-04 | In use | `.claude/agents/ci-watcher.md`; `296077a` |
| MCP code-intelligence and bounded build/test tools instead of grep and raw logs | P5, Other: session cost | 2026-12-04 | In use | CLAUDE.md MCP section; `b7b234e` |
| Three test levels; dependency-graph test selection; compact unfiltered output | P2, P10 | 2026-11-11 | In use | `scripts/test_affected.py`; PR #232 |
| Property tests and independent oracles (CPU tape, PDE vs MC, exact simulation, published closed forms) | P2, P10 | 2026-09 | In use | CLAUDE.md conventions; issues #467, #471, #478; `2206122` |
| Behaviour-preserving cleanup lot with "same bits / same API / same speed" gates | P2, P8, P12 | 2026-11-25 | In use (C4 pending) | https://github.com/HadrienT/quant-modeling/issues/378 |
| Generated contracts with CI drift checks (OpenAPI types, product library) | P8 | 2026-09-08 | In use | `.github/workflows/ci.yml` api-contract; ADR-005 |
| Figures counted by script, not typed | P8 | 2026-12-01 | In use for the site only | `scripts/code_stats.py` |
| Front-end architecture tests (no cross-feature imports, 230-line cap) | P5 | 2026-09-08 | In use | `web/tests/discipline.test.ts` |
| Stacked PRs combined into one PR | P9 | 2026-11-04 (#200) | In use | PR #476 body; PR #472 comment |
| Unattended overnight agent runs | P9, P11 | 2026-11-13 | In use | #217 comment "Night of 2026-11-13/14"; #448 comment |
| Auto-deploy of `main` only when CI is green, with rollback | P10 | 2026-09 / 2026-10 | In use | `deploy/autodeploy@.service`; `deploy/RUNBOOK.md` |
| Doc-dedup and "correct the stale sections" sweeps | P8, P12 | 2026-09-19 | Occasional | `6e251ca`; `92f8400` |
| Sibling repositories with contracts for non-pricing concerns | P5 | 2026-09-24 / 2026-10-11 | In use | CLAUDE.md "Neighboring repositories" |

## Open questions and thin evidence

- Who writes issue bodies: all issues are opened under HadrienT's account, but many are in the same voice as commits and 28 carry the "Generated with" footer; #435 refers to "the maintainer" in third person. I cannot separate human-typed from model-typed issue text; the human's own words are visible only as relayed decisions.
- Memory files outside the repository (PR #443) are part of the instruction layering but cannot be inspected.
- `.mcp.json` and the AgenticEnv MCP servers are untracked here; their instructions also load into sessions (issue #435 names `claude-artifacts`, Claude Docs, `easel`).
- Whether branch protection or required checks existed earlier is unknown; at HEAD `main` is unprotected.
- I sampled ~20 of 476 issues/PRs in full; the bulk metadata (comment counts, checkboxes, footers) covers all.
- Recurrence (P2) evidence is modest: one explicit "again" issue (#448) and a theme (register pressure) across five issues; I did not compute which files are most often touched by fixes because commit subjects rarely use a "fix" prefix after September (37 subjects match `^fix|fix(`).
- The activity span is short (Sept–Dec 2026); whether the WP-status practice holds over longer periods is untested here.
