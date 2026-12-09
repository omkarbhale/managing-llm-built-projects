# Aider-AI/aider
Aider, a terminal "AI pair programming" CLI (Python), which its sole maintainer has built largely by using aider on itself, and which measures and publishes the share of each release's new code that aider wrote.

## Studied
- URL: https://github.com/Aider-AI/aider
- HEAD studied: `5dc9490bb35f9729ef2c95d00a19ccd30c26339c`, 2026-05-22, "Merge pull request #5173 from Cyberfilo/feat/anthropic_models-list-add-opus-4-5". Repository size per API: 140356 KB, so a full clone (not partial) at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Aider-AI-aider`.
- Date of study: 2026-12-09.
- Sources: full git history (13138 commits, 261 tags); every file at HEAD under `scripts/`, `.github/`, `benchmark/README.md`, `CONTRIBUTING.md`, `README.md`, `HISTORY.md`, `aider/website/_data/blame.yml`, `aider/website/docs/faq.md`, `aider/prompts.py`, `aider/coders/base_prompts.py`; GitHub API (read-only): label list; bulk lists of the 200 most recent issues, 200 merged / 200 open / 200 closed-unmerged PRs; counts by label; workflow states and recent scheduled runs; the last 1000 issue comments (paged back to find the owner's last comment).
- Read in full: 7 issues (#5 from 2023, #2100 from 2024, #3600, #3811, #4093 from 2025, #4615, #4724 from late 2025) and 5 PRs (#4748, #4830, #4899, #5122, #5173), sampled early / middle / recent, plus the two issues linked to a regression. The GitHub search API rate-limited me once (label counts were then taken with `gh-axi issue list --label`).

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 13138 commits; 691 tracked files; 38281 lines of Python (20285 in `aider/` excluding website, 12381 in `tests/`); 261 release tags (82 `vX.Y.0`); 4643 issues, 1358 PRs | `git rev-list --count HEAD`; `git ls-files \| wc -l`; `git ls-files -z -- '*.py' \| xargs -0 cat \| wc -l`; `git tag \| wc -l`; GitHub search counts |
| Long-lived | First commit 2023-04-03 (`41aed411e` "initial"), last 2026-05-22; 38 calendar months with commits. Peak 1617 commits in 2024-08; tails off from 2025-06 (125) to single or low double digits per month in 2025-07..2026-05 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | Per-release line share "Aider wrote N% of the code in this release" in `HISTORY.md` for 44 releases v0.43.0..v0.86.0 plus "main branch": 9% (v0.43.0, 2024-07) rising to 42-92% from v0.45.0 onward; 21 of the last 25 releases at 52% or more; outliers v0.85.0 21%, v0.75.0 46%, v0.76.1 0%. By commits: 4389 of 12461 non-merge commits (35%) carry aider attribution (author "(aider)", subject "aider:" or `Co-authored-by: aider`), 15% in 2023, 37% in 2024, 50% in 2025 | `awk` over `HISTORY.md`; `aider/website/_data/blame.yml`; attribution count script below |
| One person or tiny team | 12647 of 13138 commits (96.3%) under the owner's emails (names "Paul Gauthier", "Paul Gauthier (aider)", "paul-gauthier"); next authors Joshua Vial 32, Andrew Grigorev 27 (+20 as "(aider)"); 199 distinct author names; 1 bot author (khulnasoft-bot, 1 commit) | `git shortlog -sne HEAD`; `git log --format=%ae \| grep -cE 'aider@paulg.org\|paul@aider.chat\|paul@geomagical.com\|69695708\+paul-gauthier'` |

Attribution count command: `git log --no-merges --format='%x1e%an%x1f%s%x1f%B' | awk 'BEGIN{RS="\x1e";FS="\x1f"} ... if(a~/\(aider\)/||s~/^aider:/||b~/co-authored-by: aider/) n++'` (same rule as `scripts/blame.py` `get_commit_authors`).

Verdict: qualifies on all four criteria (large; long-lived, about 3 years, effectively dormant since 2026-05; model-written by a measured, published line share that has been above half in most releases since mid-2024; one person). Caveat that matters for the guide: "model-written" here means interactive pair-programming, one human prompt per small commit inside aider, not autonomous agents. The scout's numbers check out (HISTORY percentages, 13138 commits, 96% one person); the scout's "3589 commits authored 'Paul Gauthier (aider)'" matches my 1587+2002 = 3589.

## What the project is
- Purpose (README.md@5dc9490 lines 1-12): "AI Pair Programming in Your Terminal ... pair program with LLMs to start a new project or build on your existing codebase."
- Architecture in brief (layout at HEAD): `aider/main.py`, `args.py` (CLI), `aider/coders/` (one `*_coder.py` plus `*_prompts.py` per edit format: editblock, udiff, wholefile, patch, architect/editor, ask, help, context), `aider/repomap.py` + `aider/queries/` (tree-sitter tag queries, 58 `.scm` files) for the repo map, `aider/repo.py` (git integration, auto-commit and attribution), `aider/models.py` + `aider/resources/model-settings.yml` (3128 lines, 357 model entries: per-model edit format and flags), `aider/watch.py` (IDE "AI comment" watcher), `aider/report.py` (crash reporter that opens pre-filled GitHub issues), `aider/website/` (Jekyll site: docs, blog `_posts/` (30), leaderboards data), `benchmark/` (Exercism/polyglot harness behind the public LLM leaderboards), `scripts/` (release, docs, blame, history, issue-bot tooling), `tests/` (87 files).
- Build/packaging: `pyproject.toml` (`requires-python = ">=3.10,<3.15"`), `requirements/*.in` compiled by `scripts/pip-compile.sh`.

## The management surface
There is no agent instruction file at any depth in any commit (checked `git log --all --name-only` for AGENTS/CLAUDE/GEMINI/CONVENTIONS/.cursor/.claude/.windsurf/.clinerules/copilot-instructions; only the product's user doc `aider/website/docs/usage/conventions.md` matches). Note `.gitignore` contains `.aider*`, so any local `.aider.conf.yml`, chat history or read-only conventions file the owner used would be invisible (Inferred: absence in git is not proof none existed locally).

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Release notes + per-release model share | `HISTORY.md` | What changed per release; "### main branch" section = landed-but-unreleased; last bullet "Aider wrote N% of the code in this release." | 1533 lines, 170 release headings | 2023-07-05 | 2026-05-22 | Drafted by aider via `scripts/update-history.py` (since 2024-11-26), committed by owner; 526 of 539 commits human-attributed, 13 "(aider)" | Partly: v0.86.2 was tagged 2026-02-11 but its changes still sit under "### main branch" (0 occurrences of "v0.86.2" in HISTORY.md) |
| History-drafting prompt | `scripts/history_prompts.py` | Instructions to the model that writes HISTORY bullets | 26 lines | 2024-12-11 (`df300e89a` "refac prompt out") | 2025 | owner | yes |
| History driver | `scripts/update-history.py` | Feeds `git log` + `git diff` since last version to aider with the prompt; runs blame; runs `update-docs.sh` | 162 lines; model changed o3 → sonnet → o3 → gpt-5 → gpt-5.4 → gpt-5.5 | 2024-11-26 (`fa72a89d3`) | 2026-04-25 (`3ec8ec5a7`) | owner + aider | yes |
| Authorship measurement | `scripts/blame.py`, `scripts/update-blame.sh` | `git blame -M100 -C100 -C -C` over each release range; a line is aider's if its commit's author contains "(aider)", subject starts "aider:" or body has `co-authored-by: aider`; excludes `*prompts.py`, docs | 296 lines, 104 commits | 2024-05-24 (`78cc355d5`, itself an "aider:" commit) | 2025-08-09 (`f57c0f624` "blame: Detect aider commits using co-authored-by") | mostly aider | yes until 2025-08 |
| Authorship data | `aider/website/_data/blame.yml` | Per-release line counts by author, 81 releases v0.6.0..v0.86.0; feeds HISTORY page chart and README "Singularity" badge | 81 entries | 2024-07-29 (`4ed4f1400`) | 2025-08-09 (`f3d5f20ad` "blame") | script | stopped at v0.86.0 (no v0.86.1/.2 entries) |
| Generated-docs pipeline | `scripts/update-docs.sh` + `[[[cog` blocks in 17 tracked docs (README, website index, HISTORY copy, commands, options, model aliases, leaderboards, FAQ) | Regenerate doc sections from code/data; `--check` mode exists | 34 lines | 2024-06-05 (`6f9e0ce37`) | — | owner | yes, manually at release; not run in CI |
| Issue bot | `scripts/issues.py` + `.github/workflows/issues.yml` (cron every 12 h) | Closes duplicate auto-reported crash issues ("Uncaught X in Y line N"); labels owner-answered unlabelled issues `question`; marks `question` issues `stale` after 14 days, closes 7 days later; closes `fixed`+`bug`/`enhancement` issues after 3 weeks; skips `priority` | 458 lines, 81 commits | script 2024-09-20 (`eb078906b`); workflow 2024-12-03 (`0b68eea44`) | 2025-02-10 | aider (most commits "(aider)") | runs today: scheduled runs on 2026-12-09 00:00 and 12:00 UTC succeeded (Actions API) |
| Labels | GitHub | bug (238), enhancement (358), question (1033), fixed (197), stale (311), priority (58), duplicate (1), wontfix (0) | 8 labels | — | — | owner + bot | triage stopped: 1210 open unlabelled issues |
| Issue template | `.github/ISSUE_TEMPLATE/issue.yml` | Two fields: issue text, version/model info | 20 lines | 2024-04-28 | 2024-04-29 | owner | static |
| Contributor guide | `CONTRIBUTING.md` | Setup, style, tests, "discuss large changes in an issue first", "No Type Hints" | 241 lines | 2024-04-17 | 2025-01-09 | owner | stale (see P8) |
| CI | `.github/workflows/ubuntu-tests.yml`, `windows-tests.yml`, `pre-commit.yml`, `docker-build-test.yml` | pytest on 3.10-3.14; isort/black/flake8/codespell; docker build | 10 workflows | 2023-07..2025-04 | 2026-03-09 | owner, contributors | active; `main` is not protected (`branches/main .protected = false`) so nothing is required |
| Release | `scripts/versionbump.py`, `release.yml`, `docker-release.yml` | Check branch/clean/up to date, bump, tag, push `--no-verify`, publish on tag | 175 lines | 2023-06-17 | — | owner | yes |
| PyPI install check | `check_pypi_version.yml`, `windows_check_pypi_version.yml` | Daily check that `pip install aider-chat` gets the latest tag (after yanked-dependency breakage, issue #3699) | — | 2025-04-01 | 2026-03-09 | owner/aider | both "disabled_manually" (Actions API) |
| Benchmark harness | `benchmark/` (README 146 lines, `benchmark.py` 259 commits) | Measures model + edit-format success on Exercism/polyglot exercises; results to `aider/website/_data/*leaderboard*.yml` | — | 2023-06-26 | 2025-06-25 | owner + aider + contributors | leaderboard data last changed 2025-10-04 |
| "Why" documents | `aider/website/_posts/` (30 posts, 2023-05..2025-05) | Benchmark-backed write-ups of design decisions (repo map, unified diffs vs laziness, linting, architect/editor, code-in-JSON, polyglot) | 30 files | 2023-05-25 | 2025-05-21 | owner (+aider for some edits) | not since 2025-05 |
| In-code TODOs | 9 `# TODO` comments in `aider/` | Local deferred items | 9 | — | — | mixed | stable count since v0.30.0 |
| "AI comments" | `#ai ... !` comments in code (watch mode) | Owner writes the instruction where the change belongs; aider implements and removes it | 341 commits touch such lines | 2024-10 | 2025-04 | owner (comment) + aider (change) | faded (0 after 2025-04) |

## How work flows
- Sizing and handing out: there is no planning layer (no plan/spec/roadmap files, no project board, no assignment). The owner works in aider chat sessions; each accepted model edit is auto-committed as its own commit. Inferred from numstat (2024-06-18..2025-06-30, Python files only): 2462 aider commits averaging 15.8 changed lines, 2035 human commits averaging 13.1 lines. The unit of work is "one request in the chat", sized by the human choosing which files to add to the chat (the product's core interaction).
- Attribution of each unit changed three times: 2023-05-09 `0fdd5d101` "added aider: prefix to gpt generated edits" with the whole chat transcript in the commit body ("# Context: USER: ... ASSISTANT: ..."); 2024-06-11 `20f730a67` "stop including chat conversation in commits" and 2024-06-18 `9e228670a` "append (aider) to author if aider wrote the code" (HISTORY v0.38.0/v0.39.0); v0.85.0 "Co-authored-by attribution is now enabled by default" (HISTORY.md line 81), with `scripts/blame.py` updated 2025-08-09 (`f57c0f624`). Since 2024-07-31 (`b9d912f43`) the model writes Conventional-Commit subjects for all commits it generates, including the human's own edits: 1600 conventional-format commits carry no aider attribution, 3551 do.
- Fix-up commits by the human: subject "copy" is the single most common subject (2020 commits; 2414 file touches under `aider/website`, 328 on HISTORY.md, 257 on README.md), plus "wip" (151), "cleanup" (142). Aider's own lint fixups: 987 of 1051 `style:` commits are aider-attributed (aider commits with `--no-verify` by default, `aider/repo.py` line 278-279, then auto-lints and fixes, HISTORY v0.36.0).
- Review and merge: the owner pushes straight to `main` (only 283 of 677 merges are PR merges; the rest are "Merge branch 'main' of github.com..."). External PRs get a one-word review: PR https://github.com/Aider-AI/aider/pull/4748, https://github.com/Aider-AI/aider/pull/4830 and https://github.com/Aider-AI/aider/pull/4899 each have exactly one owner comment, "Thanks!", and zero formal reviews; 288 of 1358 PRs were merged, 599 are open.
- Release: `scripts/update-history.py` (model drafts the "main branch" bullets and the share line) → `scripts/update-docs.sh` (cog) → "copy" commits → `scripts/versionbump.py` (tag + push, no test step) → `release.yml` publishes to PyPI. Example: v0.86.0 on 2025-08-09: `f57c0f624` blame detects co-authored-by (09:55), `f3d5f20ad` "blame" regenerates blame.yml (11:23), three "copy" commits, `a4be6ccd8` "version bump to 0.86.0" (12:54).

Unit of work 1 (2023): issue https://github.com/Aider-AI/aider/issues/5 reports a crash on large diffs. The owner writes a fix plan in the issue, then: "Actually, after typing the above I pasted it into aider and it fixed itself" with a link to commit `32e40a3e1` (2023-05-19), whose message is "aider: Prevent gpt-3.5-turbo from generating commit messages for diffs larger than 4k tokens..." followed by "# Context: USER: <the same plan text> ASSISTANT: <the edit>". The reporter re-tested, found a second cause, the owner added a 100-file cap, the reporter closed the issue. Intent, plan and model output are all in one commit message; no review beyond the reporter re-testing.

Unit of work 2 (2025-2026, a regression): `656301cc8` 2025-12-18 "fix: Add ErrorEventError to aider's exceptions list" (1 line, `Co-authored-by: aider (gemini/gemini-3-flash-preview)`, no test). It was an attempt to fix the crash report https://github.com/Aider-AI/aider/issues/4615 (2025-10-31, "Uncaught ValueError in exceptions.py line 66", aider 0.86.1), and it broke `coder` at runtime ("catching classes that do not inherit from BaseException is not allowed"); the crash report https://github.com/Aider-AI/aider/issues/4724 (2025-12-25, "Uncaught TypeError in base_coder.py line 1461", aider 0.86.2.dev) was filed by aider's own crash reporter (PR #4748: "In an attempt to fix issue #4615, commit 656301c introduced a regression"). An outside contributor diagnosed it in PR https://github.com/Aider-AI/aider/pull/4748 ("Reverts commit 656301c"), merged 2026-01-04 with "Thanks!" and no CI checks shown. HISTORY "main branch" records "Fixed exception mapping to only include real exception classes ... by Claudia Pellegrino." Both issues are still open at the time of study (the PR wrote "Fixes issue #4615 and #4724", which does not trigger GitHub auto-close), so the tracker does not show the fix.

## Findings by problem

### P1 Cannot tell what is done
- What they do: `HISTORY.md` is the only status file. Its top "### main branch" section lists user-facing changes landed since the last release; each release section closes with the measured aider share. It is drafted by a model from `git log`/`git diff` since the last version tag (`scripts/update-history.py`, prompt in `scripts/history_prompts.py`: "Succinctly describe actual user-facing changes ... The history doc should only reflect the *final* version of changes"). The README "Singularity" badge (README.md lines 35-36, cog-generated from `blame.yml`) and the website HISTORY page chart (`{% include blame.md %}`) show the share at a glance.
- Evidence: 170 release headings; v0.10.0 97 lines → v0.86.0 1510 → HEAD 1533 (`git show <tag>:HISTORY.md | wc -l`).
- Cost: one model run plus manual "copy" edits per release; no per-feature status.
- Where it breaks: it is a record of what was done, not of what remains; nothing in the repo lists remaining work. It drifts when the release ritual is skipped: v0.86.2 (tag 2026-02-11) never got its heading (HISTORY.md@5dc9490 shows "### main branch" then "### Aider v0.86.1"); `aider/website/HISTORY.md` lacks the last bullet that `HISTORY.md` has (PR #5173 merged without running `update-docs.sh`).
- Problem visible: yes, for "remaining": 1435 open issues, 1210 of them unlabelled (search API, 2026-12-09), so the tracker cannot say what remains either.

### P2 A fix keeps coming back
- What they do: pytest suite in CI (tests grew 1734 lines at v0.10.0 → 12300 at v0.86.0; `git grep -c ''` per tag); aider's own auto-lint after every edit (HISTORY v0.36.0); benchmark for model/edit-format regressions; `check_pypi_version.yml` after yanked dependencies made installs fail ("See https://github.com/Aider-AI/aider/issues/3699", workflow header).
- Evidence of the problem: 51 commits starting "Revert"; dependency bumps reverted repeatedly (47 "bump deps" commits, 4 `Revert "bump deps"`; on 2025-05-23..24: `cb88b7e62` bump deps, `2b9e66993` drop pin of torch, `66bc9cf29` unpin llama-index-core, then `037a36edb`, `0b1d49d63`, `299e6ae7a` revert all three, `ef3f8bb30` bump again, `d9bf69041` revert again). The model-written one-liner regression in Unit of work 2. "fixed regression allowing non-repo files to move from /read to /add" (`817530ccb`, 2024-09-28). Files most touched by `fix` commits: `aider/coders/base_coder.py` 171, `commands.py` 112, `io.py` 97, `main.py` 89, `models.py` 72.
- Cost: the PyPI checks were later disabled manually (Actions API: both "disabled_manually"); no branch protection, so CI is advisory.
- Where it breaks: model-settings data changes (the most frequent work since 2025: `model-settings.yml` 149 commits) have no tests; `/ok` (`4b48d8275`, `edfe0c801`, 2026-02) shipped without a test (`grep -rn cmd_ok tests` returns nothing).

### P3 Deferred things vanish
- What they do: deferred work lives in GitHub issues, a `priority` label (58 issues, 36 open) that exempts an issue from the bot, and a handful of in-code TODOs (9 at HEAD; 9 at v0.30.0, v0.50.0, v0.70.0, v0.86.0 – stable while Python grew from 7412 to 20204 lines). "Add TODO" commits were often instructions to the model rather than deferrals (see P5).
- Evidence: the bot closes `question` issues after 14+7 days of inactivity (311 `stale`), and closes `fixed` bug/enhancement issues after 3 weeks (`scripts/issues.py` comments CLOSE_FIXED_*). `fixed` issues without `bug`/`enhancement` stay open (4 open `fixed` issues, e.g. #1089, #3086).
- Cost: by design, deferral by silence: an unanswered question disappears after 3 weeks.
- Problem visible: yes. 168 open enhancement issues; issues fixed by external PRs stay open (#4615, #4724); the open-PR queue (599) holds contributions whose authors say they are waiting (https://github.com/Aider-AI/aider/issues/4093: "This is fixed and has unit tests. I'm just waiting for the PR to be approved.").

### P4 The instructions keep growing
- What they do: there are no repository instruction files at all (no AGENTS.md etc. in any commit). The only model instructions that are versioned are (a) the product's own prompts, which are also the instructions the owner's model received while building aider, and (b) `scripts/history_prompts.py` (26 lines).
- Evidence: total lines in `*prompts.py` files: 230 (v0.10.0), 511 (v0.30.0), 695 (v0.50.0), 856 (v0.70.0), 1176 (v0.86.0) (`git ls-tree` + `git show` per tag). Growth comes from new edit formats (one prompts file each) and per-model behavioural patches added as flags rather than text: `lazy_prompt` and `overeager_prompt` in `aider/coders/base_prompts.py` lines 12-20, switched on per model through `overeager: true` in `model-settings.yml` (`0fd08fe66` 2025-03-22 for Claude 3.7 Sonnet; `ec3470cc6` 2026-03-03 for gpt-5.2-codex).
- How it stays small: per-model quirks go into data (357 model entries), not into a growing global prompt; `blame.py` excludes `prompts.py` from the share because prompts are human-tuned (FAQ: "Only lines in source code files are counted, not documentation or prompt files").
- Does not apply: the owner's personal conventions, if any, were never versioned (`.aider*` gitignored).

### P5 Cannot tell which part a change belongs to
- What they do: the human decides placement. In aider the human adds the files to edit to the chat; the product's repo map (tree-sitter + PageRank, HISTORY v0.5.0 line 1531) gives the model the rest. From 2024-10-25 (`290500ae1` "feat: add file watcher module") the owner also wrote the instruction as a comment at the exact place in the code, e.g. `a84893387` (2024-11-07) adds `#ai change all the confirm_ask/webbrowser.open calls to use io.offer_url!`, `3a7e4bac3` adds `#ai add some tests for cmd_save and cmd_load!`, `5b84b901b` adds `#ai refactor this into a method!`; aider's commit-message model labelled these "chore: add TODO comment ...".
- Evidence: 341 commits add or remove `ai!` comment lines (`git log -G'(#|//) ?ai[ ,:].*!$|(#|//).* ai!$'`): 77 (2024-10), 47, 101, 54, 22, 34, 6 (2025-04), then none.
- Where it breaks: works when the human already knows the code (one maintainer, 3 years); there is no architecture or boundary doc for anyone else (CONTRIBUTING has none).

### P6 Decisions do not persist
- What they do: decisions persist in three forms. (1) Benchmark-backed blog posts that explain why (e.g. `_posts/2023-12-21-unified-diffs.md`, `2024-05-22-linting.md`, `2024-09-26-architect.md`, `2024-08-14-code-in-json.md`). (2) Data: per-model edit format and flags in `aider/resources/model-settings.yml`, so a settled question ("which edit format for model X") is encoded where code reads it. (3) The owner's issue comments, e.g. rejecting a PR in https://github.com/Aider-AI/aider/issues/2100: "I don't think I can merge this. I personally would find it very annoying... you may want to discuss things in the Issue before taking the time to submit a PR."
- Cost: blog posts stopped 2025-05-21; leaderboard data last changed 2025-10-04.
- Where it breaks: CONTRIBUTING's "No Type Hints" (line 164) never reached the model (no conventions file): all 20 return-annotated function lines in `patch_coder.py`, `openrouter.py` and `waiting.py` (20 of the 22 in `aider/`) were blamed to "Paul Gauthier (aider)" commits (`git blame --line-porcelain`). A small settled rule silently reopened by model output.

### P7 The product drifts from the intent
- What they do: intent is never written as a list of wishes. It lives in the owner's head and is checked by (a) the owner's own daily use (he builds aider with aider), (b) the benchmark/leaderboards, which measure the product's central promise (that models can edit code through aider) per model and edit format, and (c) user crash reports.
- Evidence: `benchmark/README.md` lines 1-17 ("Aider uses benchmarks to quantitatively measure how well it works with various LLMs"); 69 polyglot leaderboard entries; posts like "Sonnet seems as good as ever" (`2024-08-26-sonnet-seems-fine.md`) answer user doubts with measurements.
- Where it breaks: the benchmark measures model + edit-format quality, not feature-level intent; there is no record of what the product should do that could be compared with what it does.

### P8 Documents drift from the code
- What they do: generate documentation from code with cog. 17 tracked files contain `[[[cog` blocks (README, website index, HISTORY copy, commands, options, dotenv, aider_conf, model aliases, model settings, leaderboards, FAQ, privacy); `scripts/update-docs.sh` regenerates them (it has a `--check` mode, not wired into CI or pre-commit).
- Check of generated docs: `aider/website/docs/config/model-aliases.md` matches `MODEL_ALIASES` in `aider/models.py` lines 101-122 entry for entry (e.g. `opus: claude-opus-4-7`); `/ok` appears in `docs/usage/commands.md` line 50 and in `commands.py` line 1198. Generated docs are in sync.
- Check of hand-written docs (drift found): `CONTRIBUTING.md` line 158 "Aider supports Python versions 3.9, 3.10, 3.11, and 3.12" and line 191 "3.9 through 3.12" versus `pyproject.toml` `requires-python = ">=3.10,<3.15"` and CI matrix 3.10-3.14; lines 170, 202, 204 say tests live in `aider/tests` (true only between `ce46ea8d6` 2024-06-10 and `0860e7b30` 2024-07-15; they are in `tests/`); line 211 `pip install -r requirements-dev.txt` (moved to `requirements/` in `bafa8ab71` 2024-07-13; line 90 of the same file has the new path). README.md line 45 "Aider works best with Claude 3.7 Sonnet, DeepSeek R1 & Chat V3, OpenAI o1, o3-mini & GPT-4o" while the code's aliases point to Claude 4.6/4.7 and GPT-5.x. `HISTORY.md` missing the v0.86.2 heading (P1). The 2024 post `2024-05-24-self-assembly.md` has an added banner instead of a rewrite: "This article is quite old and outdated. Aider is currently writing about 70% of the new code".
- Cost: ~2020 "copy" commits are the human's doc upkeep; generation removes the drift where used.

### P9 Work is badly sized or handed out
- What they do: no hand-out at all; one human, one chat, one small commit per request (P5 sizes). Contributors are told to "discuss it in a GitHub issue before submitting the PR" for large changes (CONTRIBUTING.md line 30).
- Problem visible: in the contributor channel, yes. 1358 PRs, 288 merged, 599 open, 471 closed unmerged; open PRs include repeat submitters (13 open PRs from one author, 11 from another in the latest 200). PR https://github.com/Aider-AI/aider/pull/5122 shows contributors pinging the owner and each other for review; a third party points out wrong values ("Many of those values look wrong. Likely just a copy paste").
- Does not apply: nothing here about splitting work among several agents; the owner never did.

### P10 Cannot trust the output
- What they do: the human reads every model edit as it happens (aider shows the diff and commits it; `/undo` reverts the last aider commit). Mechanical gates: auto-lint after every edit (v0.36.0), optional `--test-cmd`, CI pytest on 3.10-3.14 and pre-commit (black, isort, flake8, codespell). The benchmark is the gate for prompt/edit-format changes. Measuring authorship per release (`blame.py`) is a transparency measure, not a quality gate.
- Evidence of trust boundaries: aider commits bypass hooks by default (`--git-commit-verify` default False, HISTORY line 291; `aider/repo.py` 278-279), so lint fixes arrive as separate commits (987 aider `style:` commits). `main` is unprotected; the latest PRs (#4748, #4830) show "this PR has no CI checks configured". The release script pushes with `--no-verify` and runs no tests (`scripts/versionbump.py` lines 124-130).
- Where it breaks: Unit of work 2: a one-line model fix without a test crashed users of the development version for about two weeks (`656301cc8` 2025-12-18 to PR #4748 merged 2026-01-04); the fix came from outside.
- Model-written tests: between 2024-06-18 and 2025-06-30, aider commits touched test files 765 times versus 320 for human commits (`git log --name-only -- 'tests/*.py'`). Inferred: tests and code often come from the same model session, so the tests are not an independent oracle; the benchmark is the independent one.

### P11 Overwhelm over time
- What they do: automate triage instead of reading everything. Crash reports are pre-filled by the product (`aider/report.py` line 148, title `Uncaught {exception_type} in {basename} line {line_number}`), so duplicates can be detected by title; the bot closes duplicates, ages out questions and closes fixed items. Release notes are model-drafted.
- Evidence of the problem: 148 of the latest 200 issues are "Uncaught ..." crash reports; 1210 open unlabelled issues; the owner's last issue/PR comment is 2026-05-23 (https://github.com/Aider-AI/aider/pull/5122, "The CLA is still pending."), found by paging back through 1000 issue comments; commits per month fell from 1292 (2025-03) to 27 (2025-07) and 4-38 per month in 2026. The bot is still running twice a day 6 months after the last commit (scheduled runs 2026-12-09 succeeded).
- Cost / break: automation keeps the tracker from filling with questions, but bug and enhancement intake (and PRs) still need the one human; once he stepped back the queue only grows.

### P12 Document sprawl
- What they do: one place per kind: `HISTORY.md` for change and status, the website for user docs, blog posts for "why", `CONTRIBUTING.md` for contributors. No working markdown (plans, notes, status) for or by the model is ever committed. Markdown added per year: 30 (2023), 116 (2024, mostly website docs during the 2024-06/07 move into `aider/website/`), 23 (2025), 0 (2026). 149 tracked `.md` files, 84 of them user docs under `aider/website/docs`.
- Problem visible: no. Early stray files were deleted the same day (`current.txt`/`desired.txt` added and removed 2023-05-19, `a61d29a55` / `fd66aac15` and `71f6d09c7`; `README.new.md` added and renamed 2025-03-19; `copilot.md` moved into the website 2025-03-28 `0e647dbc0`).

### Other: Measuring model authorship
- What they do: the defining practice. `scripts/blame.py` counts surviving lines added in each release range by attribution; the number goes into `HISTORY.md` and a README badge.
- Evidence: comparing `HISTORY.md` with `blame.yml` for 44 releases: within 5 points for 37; larger gaps at v0.45.0 (42 vs 48.4), v0.46.0 (45 vs 53.3), v0.51.0 (56 vs 62.9), v0.54.0 (64 vs 70.0), v0.68.0 (71 vs 65.1), v0.73.0 (69 vs 33.7), v0.83.0 (55 vs 66.9). The full recompute on 2025-08-09 (`f3d5f20ad`) moved past values by several points (v0.83.0 54.32 → 66.89; v0.73.0 37.47 → 33.7). Inferred: HISTORY numbers are frozen at drafting time (computed on "main" before the release closes), and blame results change with the detection rule and with later line moves.
- Limits: it counts lines, not effort or review; it excludes prompt files and docs; it misses pre-2023-05-09 aider edits (no attribution existed) and human edits re-committed by aider without attribution; the author's own 2024 post says the number "is probably a significant undercount, because periodic reformatting by `black` is likely obscuring aider's authorship". Model-drafted HISTORY.md edits count as human because update-history runs aider with `--no-git`.
- Share of line authorship by release (from `blame.yml`, which counts lines added in the range that survive at the end tag): 2023 releases mostly 1-20% (v0.6.0 31%, v0.18.0 38%); v0.22-v0.43 0-19%; v0.44.0 27%, v0.45.0 48%, v0.46.0 53%; v0.49-v0.70 49-86%; 2025: v0.71 61, v0.72 48, v0.73 34, v0.74 73, v0.75 44, v0.76 83, v0.77 69, v0.78 92, v0.79 65, v0.80 87, v0.81 86, v0.82 92, v0.83 67, v0.84 79, v0.85 23, v0.86 88. The jump in mid-2024 coincides with Claude 3.5 Sonnet becoming the default (`--sonnet`, HISTORY v0.39.0) and the "(aider)" author attribution (v0.39.0). Inferred: part of the rise may come from the attribution change rather than from more model writing; the data cannot separate the two.

No evidence found for: (none; every problem has some evidence, though P7 and P9 are thin).

## Intent and status: the hypothesis
Not found, as a written practice. The repository never writes down high-level wishes or decisions as a list and never checks the product against such a list. The nearest things:
1. The commit-embedded intent of 2023-05 to 2024-06: every aider commit carried the human's request verbatim ("# Context: USER: ..."), so each unit of work had its intent stored next to its diff (699 commit bodies with "# Context:" or "# Aider chat conversation:"). It was a per-change record, never rolled up or checked, and it was dropped on 2024-06-11 (`20f730a67`, HISTORY v0.38.0 "Single line commit messages, without the recent chat messages"). No reason is given in the commit message. Inferred: long transcripts made the log noisy, and one-line Conventional Commits followed (2024-07-31).
2. The benchmark/leaderboard is a quantitative check of the product's one central promise (models can edit code through aider) per model/edit format, published as tables. It is where-things-stand for model support, not for features.
3. HISTORY.md "main branch" plus the per-release share is a status view of what was done, generated from the log, not checked against stated wishes.
Outcome: the project managed for three years without an intent document because one person held the intent and used the product daily. When he stopped (2026-05), nothing in the repository says what was wanted next; 168 open enhancement issues are the only list.

## Instruction files in detail
No repository instruction file has ever existed (no AGENTS.md, CLAUDE.md, CONVENTIONS.md, .cursorrules, .github/copilot-instructions.md, .claude/, at any path, in any commit). `.aider*` has been gitignored since at least 2024-04-17 (`619cf47f5`), so local aider config or conventions files, if used, were not versioned.

The versioned model instructions are product prompts that also steered the model while it built aider:

| Ref | All `*prompts.py` lines | `aider/coders/editblock_prompts.py` | `aider/prompts.py` (commit message etc.) | `aider/coders/base_prompts.py` |
|---|---|---|---|---|
| v0.10.0 (2023-07) | 230 | 57 | 26 | 8 |
| v0.30.0 (2024-04) | 511 | 196 | 48 | 8 |
| v0.50.0 (2024-08) | 695 | 150 | 55 | 45 |
| v0.70.0 (2024-12) | 856 | 200 | 62 | 52 |
| v0.86.0 (2025-08) | 1176 | 174 | 61 | 60 |

Structure and layering: one system-prompt class per edit format (`CoderPrompts` subclasses), with model-specific add-ons (`lazy_prompt`, `overeager_prompt`) switched on by flags in `model-settings.yml`, and a separate commit-message prompt (`aider/prompts.py` `commit_system`, Conventional Commits "<type>: <description>", added `b9d912f43` 2024-07-31). The single management prompt is `scripts/history_prompts.py` (26 lines). Kept small by moving per-model behaviour into data rather than text, and by having one prompt per format instead of one ever-growing file. `editblock_prompts.py` shrank from 196 to 150 lines between v0.30 and v0.50 (Inferred: when shared text moved into `base_prompts.py`, which grew 8 → 45 in the same span).

## What the human reads and what is trusted
- Read: every model edit, live, in the aider chat (the product's design: the human requests, sees the diff, can `/undo`). The commit log (since every aider edit is a commit). Issue reports he chooses to answer. Model-drafted HISTORY bullets (update-history prints `git diff HISTORY.md` at the end for review, `scripts/update-history.py` final lines), then hand-edited via "copy" commits.
- Trusted without reading: external PRs after a skim ("Thanks!" with no formal reviews on all four sampled merged PRs; #4748 and #4830 show no CI checks). Lint fixups (aider `style:` commits). Issue-bot actions (close/stale/duplicate) run unattended every 12 hours. Release tagging (no test step).
- Measured rather than read: authorship share per release; model quality per edit format via the benchmark.

## How practices changed over time
- 2023-04-03 project start; no attribution of model edits.
- 2023-05-07 pre-commit config (`3c98410d6`).
- 2023-05-09 `aider:` subject prefix for model edits, with full chat transcript in body (`0fdd5d101`).
- 2023-06-17 `scripts/versionbump.py`; 2023-06-26 benchmark harness moved to `benchmark/` "run unit tests inside docker for safety" (`095f47593`).
- 2023-07-05 HISTORY.md and Ubuntu CI.
- 2023-12..2024 benchmark-backed blog posts explaining design decisions (unified diffs 2023-12-21; linting 2024-05-22; architect 2024-09-26).
- 2024-04-17 CONTRIBUTING.md; 2024-04-28 issue template (yml).
- 2024-05-22 auto-lint after every model edit (v0.36.0).
- 2024-05-24 `scripts/blame.py`, built in a session of "aider:" commits; blog post "Aider has written 7% of its own code".
- 2024-06-05 cog-generated docs (`6f9e0ce37`).
- 2024-06-11 chat transcripts removed from commit messages (`20f730a67`); 2024-06-18 "(aider)" appended to author/committer names (`9e228670a`).
- 2024-07-07 "Aider wrote N%" line added to HISTORY (`0f8a17e6a`); 2024-07-29 `blame.yml` published.
- 2024-07-31 Conventional Commits prompt for generated commit messages.
- 2024-09-20 `scripts/issues.py` (manual run).
- 2024-10-21 `actions/stale` workflow added; 2024-11-08 removed as "buggy" (`f30225db9`).
- 2024-10-25 file watcher / "AI comments" (`290500ae1`); used until 2025-04.
- 2024-11-26 model-drafted HISTORY (`fa72a89d3`); 2024-12-03 issue bot scheduled every 12 h (`0b68eea44`); 2024-12-13 bot closes "fixed" issues; 2025-02-10 `priority` exemption (`17919d750`).
- 2025-04-01 daily PyPI installability checks; later disabled manually.
- 2025-04-16 pre-commit in CI (`2ebb2103b`, by a contributor).
- 2025-06/v0.85.0 `Co-authored-by: aider (<model>)` becomes the default attribution; 2025-08-09 blame.py detects it (`f57c0f624`).
- 2025-06-25 last "(aider)"-authored commit; 2025-07 onward activity drops to tens of commits per month.
- 2026-02-11 v0.86.2 tagged without a HISTORY heading; 2026-05-22 last commit; 2026-05-23 last owner comment; issue bot still running at 2026-12-09.

## Tried and abandoned
- Chat transcript in every model commit (the "# Context: USER/ASSISTANT" body). Introduced 2023-05-09 (`0fdd5d101`); dropped 2024-06-11 (`20f730a67` "stop including chat conversation in commits", HISTORY v0.38.0). Replaced by one-line generated messages, then Conventional Commits (2024-07-31). No stated reason. Inferred: noise and length.
- `aider:` subject prefix as the attribution marker. 2023-05-09 → 2024-06-18; replaced by "(aider)" in author/committer names (HISTORY v0.39.0), then by `Co-authored-by` trailer (v0.85.0). The last "(aider)" commit is `14af218ea` 2025-06-25. Each change forced a change in `blame.py` detection.
- `actions/stale` workflow (`.github/workflows/close-stale.yml`): added 2024-10-21 (`6c595c261` and 8 follow-ups the same day: "only stale questions", "do not stale prs"), removed 2024-11-08 (`f30225db9` "removing buggy close-stale.yml workflow"). Replaced by the custom `scripts/issues.py` scheduled workflow (2024-12-03), which keeps the same 14/7-day rule with the same comment texts plus reopen and priority handling.
- Markdown issue template `.github/ISSUE_TEMPLATE/bug_report.md` → `new_issue.md` (2024-01-10) → removed 2024-04-28 (`2a116eac6`) for `issue.yml` form.
- "AI comments" (`#ai ... !`) as the way to place instructions in code: heavy use 2024-10 to 2025-03, 4 commits in 2025-04, none after. No stated reason; Inferred: the owner's activity changed (fewer commits overall after mid-2025), not necessarily a rejection.
- Daily PyPI installability checks: added 2025-04-01, now "disabled_manually" (Actions API); no commit records why.
- Tests inside the package (`aider/tests/`): 2024-06-10 → 2024-07-15 ("do not package tests/"). CONTRIBUTING still describes the abandoned layout.

## Claims versus evidence
- Author says (website `aider/website/HISTORY.md` line 10): "Aider writes most of its own code, usually about 70-80% of the new code in each release." FAQ line 241: "usually about 70%". Backed: mean of `blame.yml` shares for the last 10 releases (v0.77.0..v0.86.0) is 74.7%; but the range is 23-92% and the numbers are line counts under a changing attribution rule.
- Author says (README badge title): "Percentage of the new code in Aider's last release written by Aider itself" = 88%. Backed: `blame.yml` v0.86.0 87.75% on 222 of 253 lines. Note the small base: v0.86.0 had only 253 counted lines.
- Author says (FAQ "What LLMs do you use to build aider?"): a table generated from `aider/website/assets/sample-analytics.jsonl`, the last 1000 analytics events of the owner's own use (top: openai/gpt-5.2 38.8%, gpt-5.4 30.6%). Backed in that the file is committed and the table is cog-generated from it; it covers only the last 1000 events.
- Author says (CONTRIBUTING lines 164-166): "The project does not use type hints." Partly contradicted: return type hints exist in model-written code (P6).
- Author says (CONTRIBUTING lines 191-193): tests run "for Python versions 3.9 through 3.12". Contradicted by `ubuntu-tests.yml` (3.10-3.14).
- Scout lead "Some commits are authored 'Paul Gauthier (aider)'": confirmed, 3589; plus 486/2372/1503/28 aider-attributed commits per year 2023-2026 by the combined rule.
- Scout lead "Activity stopped in May 2026": confirmed for commits and owner comments; the issue bot continues.

## Costs, limits, and what does not transfer
- Suits: one expert owner who reads every model edit as it lands, works in small requests, and keeps intent in his head; a product whose main quality question (can model X edit code reliably) can be benchmarked; a public project where user crash reports are structured enough to deduplicate by title.
- Costs seen: ~2000 "copy" commits of hand upkeep; 1051 `style:` fixup commits; repeated dependency churn; an unprotected main and advisory CI; a contributor channel that outgrew one reviewer (599 open PRs); status that depends on a release ritual (v0.86.2 heading missing).
- Does not transfer: to autonomous or parallel agents (no handoff, no plan, no record of intent between sessions); to teams (no architecture or decision docs beyond blog posts); to any project where the human cannot read every diff. The authorship metric only works with consistent attribution and is sensitive to every change in the attribution scheme.
- Transfers: (1) generate docs from code (cog) and keep hand-written docs few; (2) put per-model behaviour into data rather than a growing prompt; (3) let the model draft the changelog from log+diff with a strict "final behaviour only, no duplicates" prompt, then review the diff; (4) measure model authorship per release with blame and a consistent trailer; (5) structured crash reports plus a bot to keep the tracker readable; (6) place the instruction at the code location (AI comments) to settle "which part".

## Notable excerpts
- `scripts/history_prompts.py`@5dc9490 lines 2-13: "Succinctly describe actual user-facing changes, not every single commit or detail ... Do NOT edit or update existing history entries. ... The history doc should only reflect the *final* version of changes which have evolved within a version's commit history."
- `HISTORY.md`@5dc9490 line 20: "- Aider wrote 62% of the code in this release."
- Issue https://github.com/Aider-AI/aider/issues/5 (2023, owner): "Actually, after typing the above I pasted it into aider and it fixed itself".
- Commit `32e40a3e1` (2023-05-19) body: "# Context:\nUSER: `Coder.get_commit_message()` uses gpt-3.5-turbo to summarize the diffs ... A simple fix would be: ..."
- Commit `20f730a67` (2024-06-11): "stop including chat conversation in commits".
- `aider/website/_posts/2024-05-24-self-assembly.md` lines 28-31: "About 7% of the code now in the repo is attributable to an aider commit using `git blame`. This number is probably a significant undercount, because periodic reformatting by `black` is likely obscuring aider's authorship of many lines."
- `aider/coders/base_prompts.py`@5dc9490 lines 17-20: "Pay careful attention to the scope of the user's request. Do what they ask, but no more. Do not improve, comment, fix or modify unrelated parts of the code in any way!"
- `scripts/issues.py`@5dc9490 STALE_COMMENT: "I'm labeling this issue as stale because it has been open for 2 weeks with no activity. If there are no additional comments, I will close it in 7 days." with suffix "Note: [A bot script](...) made these updates to the issue."
- Commit `a84893387` (2024-11-07) adds: "#ai change all the confirm_ask/webbrowser.open calls to use io.offer_url!" (subject generated by the model: "chore: add TODO comment for refactoring URL handling").
- Commit `f30225db9` (2024-11-08): "removing buggy close-stale.yml workflow".
- PR https://github.com/Aider-AI/aider/pull/4748 body: "commit 656301c introduced a regression where running the `coder` feature raises ... TypeError ... Reverts commit 656301c."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Per-release measured model-authorship share in HISTORY + badge | Other: authorship, P10, P1 | 2024-07-07 (`0f8a17e6a`); blame.py 2024-05-24 | in use until v0.86.0 / main (2025-08); blame.yml not updated after | `scripts/blame.py`, `aider/website/_data/blame.yml`, HISTORY.md |
| Attribution of every model edit in git (prefix → author suffix → Co-authored-by trailer) | P10, Other: authorship | 2023-05-09 | changed twice; trailer in use | `0fdd5d101`, `9e228670a`, HISTORY line 81 |
| Chat transcript (intent) in each model commit body | P6, P7 | 2023-05-09 | abandoned 2024-06-11 | `20f730a67` |
| Model-drafted changelog from git log + diff, strict prompt, human review | P1, P11, P8 | 2024-11-26 | in use (model gpt-5.5 as of 2026-04) | `scripts/update-history.py`, `scripts/history_prompts.py` |
| "main branch" section as status of unreleased work | P1 | 2023-07 | in use; drifted (v0.86.2 missing) | HISTORY.md@5dc9490 |
| Cog-generated docs from code/data | P8, P12 | 2024-06-05 | in use, manual, not in CI | `scripts/update-docs.sh`, 17 files |
| Benchmark/leaderboards as quality oracle for models and edit formats | P7, P10, P2 | 2023-06 | dormant since 2025-10 | `benchmark/README.md`, `_data/polyglot_leaderboard.yml` |
| Benchmark-backed blog posts as decision records | P6 | 2023-05 | dormant since 2025-05 | `aider/website/_posts/` |
| Per-model behaviour as data flags (edit format, lazy/overeager) instead of prompt growth | P4, P6 | 2024 (overeager 2025-03-22) | in use | `aider/resources/model-settings.yml`, `base_prompts.py` |
| Auto-lint (and optional test) after each model edit; hooks bypassed | P10, P2 | 2024-05-22 (v0.36.0) | in use | HISTORY v0.36.0; `aider/repo.py` 278 |
| Small one-request commits, human picks files | P9, P5 | 2023 | in use | numstat measurement; product design |
| AI comments placed at the code location | P5, P3 | 2024-10-25 | faded after 2025-04 | `290500ae1`, `a84893387` |
| Structured crash reports filed by the product | P11, P2 | 2024-08-29 (`15434053d`) | in use (148 of last 200 issues) | `aider/report.py` line 148 |
| Issue bot: dedupe crashes, stale questions, close fixed, priority exemption | P11, P3 | 2024-09-20 script; 2024-12-03 cron | running (2026-12-09) | `scripts/issues.py`, `.github/workflows/issues.yml` |
| actions/stale workflow | P11 | 2024-10-21 | abandoned 2024-11-08 | `f30225db9` |
| Daily PyPI installability check | P2 | 2025-04-01 | disabled manually | `check_pypi_version.yml`; Actions API |
| CI tests + pre-commit (advisory, main unprotected) | P10, P2 | 2023-07 / 2025-04 | in use | `.github/workflows/` |
| "Discuss big changes in an issue first" for contributors | P9, P6 | 2024-04-17 | in use, weakly enforced | CONTRIBUTING.md line 30; issue #2100 |

## Open questions and thin evidence
- Whether the owner used a local conventions/read-only instruction file: `.aider*` is gitignored, so the repo cannot show it.
- How much of the 2024 rise in measured share is due to the attribution change (prefix → author suffix, v0.39.0) rather than to more model writing; the data mixes both.
- HISTORY percentages differ from the recomputed `blame.yml` by over 5 points in 7 of 44 releases (v0.73.0 by 35 points); I could not reconstruct the exact moment each HISTORY number was computed.
- Whether CI ran green on each owner push: Actions history visible to me covers only 12 Ubuntu runs on main (2026-02-25..2026-05-22: 11 success, 1 failure); older runs were not returned.
- Why the PyPI check workflows were disabled and why AI-comment usage stopped: no commit or issue says.
- A Copilot PR reviewer appears on one recent open PR (https://github.com/Aider-AI/aider/pull/6097 reviews: `copilot-pull-request-reviewer[bot]`); I could not tell whether the repository or the contributor turned it on. No other PR I sampled had bot reviews.
- PR/issue reading is a sample (7 issues, 5 PRs read in full; 800 listed); the claim that external PRs get no formal review rests on that sample plus the "review: none" column in the 600 listed PRs.
