# elie222/rakazo
Rakazo is an open-source, self-hosted platform for persistent AI "bots" (teammates with memory, routines, apps and their own computer), shipped as web, Electron desktop, Expo mobile and an alpha native client ("Exact"), built mostly with Claude Code by one dominant maintainer plus a large stream of outside contributors.

## Studied
- URL: https://github.com/elie222/rakazo
- HEAD studied: `c3678c9140e908dced442f442464a5536de23da6`, 2026-12-09 15:22 +0200, "Keep keyPool connections warm and index space_keys by masterKeyId, id (#8353)".
- Clone: full clone (`gh-axi api repos/elie222/rakazo --jq .size` gave 277728 KB, under the partial-clone threshold), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/elie222-rakazo`.
- Date of study: 2026-12-09.
- Sources: git history (all 6158 commits; file histories of every instruction, intent and management file); GitHub API (read-only). Issues: bulk list of the latest 200 of 1533; all 76 owner-authored issues listed by title; read in full #404, #3931 (with 3 comments); timelines of #8339, #8232, #7889, #4121, #3065. Pull requests: format/label statistics over three pages of 100 closed PRs (newest, around #4275-#4411, around #594-#696) out of 6816; earliest 30 PRs by title/body; read in full #3983, #3101 (23 comments), #4035, #7773, #4776, #7246, #8314, #8307, #8080 (body, commits, timeline), #1577 (timeline). Labels: all 21. Search counts via `search/issues` (numbers below).
- Assignment lead (from the Vision method reader): "VISION.md plus PRODUCT.md, where PRODUCT.md has per-capability 'Status:' lines and known gaps". Verified only in part: PRODUCT.md has exactly one `Status:` line (Subagents) at every one of its 10 versions (measured with `grep -c '^Status:'` per commit). The real per-capability status checklist in this repository is a different artefact, `scripts/feature-map/feature-map.mjs` (see below).

## Qualification
| Criterion | Measure | Source or command |
|---|---|---|
| Large | 8031 tracked files; TypeScript 1,195,219 lines + TSX 284,629 lines; 2370 `*.test.ts(x)` files with 768,711 lines; 39,506 lines of Exact `.contract` files; 158 markdown files (26,008 lines) | `git ls-files \| wc -l`; `git ls-files -z -- '*.ts' \| xargs -0 cat \| wc -l` (same for other extensions) |
| Long-lived | 2026-08-13 to 2026-12-09, about 4 months; commits per month: Aug 530, Sep 464, Oct 1511, Nov 2910, Dec (9 days) 743 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commit volume | 6158 commits; 5687 subjects end in `(#N)` (squash-merged PRs); 68 merge commits | `git rev-list --count HEAD`; `git log --format=%s \| grep -cE '\(#[0-9]+\)$'` |
| Authors | 308 author identities. Owner `elie222` under three names (Elie Steinbock 3393, Eliezer Steinbock 147, elie222 34) = 3574 commits (58%). Next: zicochaos 301, yxr-2025 291, RJ 188+89, Cursor Agent 171 (bot), ald3b 145, Sebastian 121 | `git shortlog -sne HEAD` |
| Model-written signals | 3451 of 6158 commits (56%) carry a `Co-authored-by:` trailer naming Claude, Cursor, Devin, Codex or Copilot; 2983 name Claude. Owner commits: 2471 of 3574 (69%). Other authors: 1151 of 2585 (45%). Trailer occurrences (squash bodies repeat them): "Claude Opus 5.5" 8363+1565 (1M context), "Claude Fable 5.2" 431, "Cursor Agent" 433, "Claude Sonnet 5.5" 116, "Devin" 42; 40 "Generated with [Devin]" footers. PR bodies of owner PRs end "Generated with [Claude Code]" (e.g. #7773, #4776, #7246). Absence of a trailer does not prove human authorship | awk over `git log --format='%ae%x00%B%x01'`; `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c` |
| PRs and issues | 6816 PRs: 5778 merged, 717 closed unmerged, 321 open; 3514 authored by elie222. 1533 issues, 254 open, 76 by elie222. In the newest 100 closed PRs, 78 were by elie222; around #4300, 52; around #650, 33 | `gh-axi api 'search/issues?q=repo:elie222/rakazo+...'`; `pulls?state=closed&page=1,30,60` |

Verdict: large yes; long-lived only borderline (four months, but extremely intense: about 100 commits a day in November); mostly model-written yes by trailer (56% overall, 69% of the owner's commits); one person or tiny team only partly: one maintainer writes most commits and merges everything, but the project is an open-source community with 300+ outside authors, so it is "one human steering agents plus a large contributor stream" rather than a solo project.

## What the project is
- Purpose: "Rakazo is an open source, self-hosted alternative to Grok Bot. Give each AI bot a job. Each one has its own memory, routines, apps, and computer" (`README.md` at c3678c9, lines 11-14).
- Layout (HEAD): `apps/` = api, worker, web, desktop (Electron, hosts the web UI), mobile (Expo), exact (alpha native client in the Exact framework), cli, www (marketing; moved to a private repo in 1bbe6e0bf, 2026-11-17, "Move marketing pages to a private repository cloned in at build (#5116)"). `packages/` = contracts, core, db (Prisma/Postgres), adapters and adapter-kit (provider-neutral vendor adapters), auth, memory, chat-ui, ui-web, ui-tokens, page-kit, i18n, logging, testkit. `infra/` = compose, sandboxes (computer supervisor), updater, k8s/railway/render.
- Architecture rules are stated as layers in `AGENTS.md` (c3678c9, lines 20-29): frontends express intent, backend owns orchestration; Postgres + Graphile Worker as durable backup only; clients never poll; vendor code only behind `packages/adapters/src/providers/<family>/<id>/`. The package layering is frozen by `scripts/checks/import-boundaries.test.mjs` (leaf packages, core, server packages).
- Releases: 29 dated releases in `CHANGELOG.md` (0.1.0-beta 2026-08-13 to 0.23.0 2026-12-09), 39 git tags.

## The management surface
| Artefact | Path | Purpose | Size (HEAD) | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `AGENTS.md` | "Rules a check cannot hold" (product, UI, architecture, code/tests, PRs) | 45 lines, 962 words, 6323 bytes (peak 28,947 bytes) | 6261bb77d 2026-08-14 | 2ba72e370 2026-12-04 | owner with Claude (trailers) | yes; 115 commits touched it |
| Claude pointer | `CLAUDE.md` | contains only `@AGENTS.md` | 11 bytes | 11a8ee731 2026-08-24 | same | owner | stable |
| Sub-app instructions | `apps/exact/AGENTS.md` (+ `apps/exact/CLAUDE.md` symlink to it) | generated Exact-tool block plus "What building this taught us" lessons | 106 lines, 1912 words | 0a0b569ae 2026-11-29 | 2026-12-03 (ffcc687e8) | owner+Claude; top block written by the Exact tool | yes, 8 commits |
| Skills | `.agents/skills/{pr-watch,release,translate,prune-tests,ui-design,ui-before-after,composio}`; `.claude/skills` symlink to `.agents/skills` | procedures loaded on demand | pr-watch 284 lines (+`pr-digest` script and tests); ui-design 135 + 2 references; release 43; translate 42; prune-tests 13; ui-before-after 11; composio 77 (vendored, pinned in `skills-lock.json`) | 2026-08-13 to 2026-11-29 | 2026-12-04 symlink | owner+Claude | yes; pr-watch 25 commits |
| Vision | `VISION.md` | purpose, principles, boundaries, what to resist | 60 lines, 685 words (peak 1669 words) | fba030ea8 2026-09-04 (#603) | 595886c5c 2026-11-08 (#3983) | owner | frozen since the split |
| Product definition | `PRODUCT.md` | "behavior by capability"; one `Status:` line (Subagents) | 119 lines | 595886c5c 2026-11-08 (#3983) | 5ef7f818b 2026-11-24 (#6672) | owner and one contributor (Quack, #6576; Raphael Barreiros, #4253) | yes; 10 commits, edited inside feature PRs |
| Feature map (status checklist) | `scripts/feature-map/feature-map.mjs` + `parity.mjs` + `scripts/checks/feature-map.test.mjs` | every user feature by area, where web/mobile/Exact have it, Exact `status` done/partial/missing/n/a with `gap` text | 880 + 151 lines; 87 features in 13 areas | da6a40353 2026-11-29 (#7132) | 4ea1ebf1e 2026-12-08 (#8314) | owner+Claude (191 of 192 commits, under two author names) | yes for Exact work; drifting for other work (see P8) |
| Design guide | `DESIGN.md` | token roles front matter plus "Known gaps" needing a maintainer decision | 54 lines (was 408 before 2026-12-04) | c017860d0 2026-11-27 (#6786) | 2ba72e370 2026-12-04 (7 commits) | owner+Claude | yes |
| Initiative task files | `docs/context-and-evals-tasks.md`, `docs/settings-from-chat-tasks.md` | goal, decisions, numbered tasks with checkboxes, "Goal prompt" | 906 and 147 lines; 76/0 and 11/9 checked/unchecked | 5e9162a20 2026-10-08 (#1266); e6292b4fb 2026-10-30 (#2864) | content edits stop 2026-10-21 / 2026-10-30; later only file moves | agent sessions under owner | no (second one stale; see P8) |
| Mechanical checks | `scripts/checks/` (123 files: README, ~40 tests, 51 ratchet rules with frozen baselines, PR-metadata check, kept-in-step, compat-shim expiry, import boundaries, folder size) | conventions as checks whose messages "name the fix" | `README.md` 63 lines | abb953e75 2026-11-15 (#4746) for ratchets; some checks earlier | 1fda55a92 2026-12-07 (#8172) | owner+Claude | yes; 199 commits touched `scripts/checks` |
| PR metadata check | `scripts/checks/pr-metadata.mjs`, `.github/workflows/pr-metadata.yml` | title style, What/Why/Changes/Tested sections, no local paths or emails, CHANGELOG only in release PRs | 126 + 30 lines | 2ba72e370 2026-12-04 | same | owner+Claude | new |
| PR template | `.github/pull_request_template.md` | `## What / ## Why / ## Changes / ## Tested` | 7 lines | f71fb33c8 2026-11-23 (#6542) | same | owner+Claude | yes |
| Issue templates | `.github/ISSUE_TEMPLATE/{bug,feature,self-host,config}.yml` | Problem / Proposal ("the smallest change that would solve it") | | c1cd5f62f 2026-08-13 | f71fb33c8 2026-11-23 | owner | yes |
| Issue triage bot | `.github/workflows/issue-triage.yml`, `.github/prompts/issue-triage.md`, `.github/scripts/apply-issue-triage.sh` | Claude reads AGENTS.md and code, returns type, size (small/medium/large), priority, duplicate; a separate job applies labels from a fixed list | 86-line workflow | ed9a3266c 2026-11-06 (#3250) | e4ec032fe 2026-11-10 | owner+Claude | yes; labels in use: size:small 373, size:medium 206, size:large 264, priority:high 29 |
| Review bots | `.pr_agent.toml` (Qodo, default), `.coderabbit.yaml` (label `review:cr`), `greptile.json` (label `review:greptile`), `.github/workflows/review-bot.yml` (handoff) | automated review on every PR; same one-line instruction in all three configs | 48-line workflow | CodeRabbit 2ae003740 2026-09-07; workflow f53620589 2026-10-21 | 70459759b 2026-12-03 | owner+Claude | yes; 4 reorderings (see timeline) |
| PR screenshot agent | `.github/workflows/pr-screenshots.yml`, `.github/prompts/pr-screenshots.md` | Codex (default) or Claude drives the PR preview and adds 1-3 screenshots to the PR description | 460-line workflow | a255fb7e8 2026-11-12 | d059787e3 2026-12-03 | owner+Claude | yes (seen on #8080, #8307) |
| Weekly exploratory QA | `.github/workflows/exploratory-qa.yml`, `scripts/exploratory-qa/` | a model explores PRODUCT.md sections in a preview stack and files issues labelled `exploratory-qa` | 156-line workflow | 689f7fa4c 2026-11-17 (#5022) | 5493fc4ad 2026-11-22 | owner+Claude | off by default; no `exploratory-qa` label exists, 0 such issues (search count 0) |
| Changelog and release | `CHANGELOG.md`, `.agents/skills/release/SKILL.md` | written once per release from merged PR What/Why/Risk | 1610 lines, 29 releases | fd445cd06 2026-08-13 | 4ca9cb07a 2026-12-09 | release agent, maintainer reviews wording | yes, 86 commits |
| Verification doc | `docs/agent-verification.md` | test layers, evals, exploratory QA, live flows | 1059 lines | a810efbe9 2026-09-06 | 767a9de4a 2026-12-08 | owner+Claude | yes, 46 commits |
| Other bots | Dependabot-like weekly dependency agent (`weekly-dependencies.yml` + prompt), translation-catalog PR bot, model-catalog bump, Vercel, enclave-ai[bot] (seen in PR timelines) | | | 2026-10-25 onward | | | |
| Labels | 21 labels incl. `merge-when-ready` (487 PRs), `review:cr/qodo/greptile`, `size:*`, `priority:high`, `screenshots`, `on-hold` (0 issues), `recommend-close` (0 issues) | | | | | owner applies `merge-when-ready` | yes |
| Dropped | `TODO.md` (2026-08-15 to 08-16), `.agents/skills/verify-app/` + `features.json` (2026-11-15, 4 hours), `.agents/skills/ux-declutter/` (2026-11-05 to 12-04) | see "Tried and abandoned" | | | | | no |

## How work flows
- Intake: issues come mostly from outside users (owner wrote 76 of 1533). A Claude job labels every new issue with type, size and priority and flags duplicates (`.github/prompts/issue-triage.md` at c3678c9: "`small` means one focused change in one or two files... `large` means several packages, a migration, a new surface, or a design decision"). Issues are closed by the owner when a PR lands (timelines of #8339, #8232, #7889: `cross-referenced` by a PR, then `closed elie222`). The owner also files issues from community feedback (e.g. #3931, "Community (Discord, 2026-11-06)"). On 2026-08-30 the owner filed a batch of one-line capability issues #400-#415 (e.g. #404 "Optional coding agent: edit a repo and open a PR", body one line), all now closed: an early roadmap-as-issues dump.
- Sizing and handing out: the rule is "One feature or fix per PR" (`AGENTS.md` line 41); a review-side "ask for a split" clause was added in 1bcd12e0c (2026-11-03, #3179) and dropped the same day in ae3074146 (#3225). No assignment to agents through GitHub: no Copilot/Devin/Cursor app PR authors (`author:app/devin-ai-integration` and `author:app/cursor` both 0). Agent sessions run locally under the owner's account (trailers), with worktrees set up by `pnpm setup:worktree` and a T3 Code action (`t3.json`, `CONTRIBUTING.md` lines 10-22).
- Doing: each owner PR is an agent session that commits several "Co-Authored-By: Claude" commits on a branch, then squash-merges (e.g. da6a40353, 2ba72e370 bodies list 4-5 sub-commits each with a trailer). Large initiatives once had a task file with a "Goal prompt" (`docs/context-and-evals-tasks.md` lines 550-566: "Complete `docs/context-and-evals-tasks.md`... Update this checklist with evidence... Do not merge a PR").
- Review: every PR gets Qodo; on Qodo's "blocked" the workflow labels `review:cr` for CodeRabbit, and on CodeRabbit rate limit it moves to `review:greptile` (`.github/workflows/review-bot.yml` lines 1-9). The agent answers bot findings itself through the pr-watch skill: "Judge each on merits. Review bots are confidently wrong often enough to check... Do not build more code to satisfy a finding about code that should go" (`.agents/skills/pr-watch/SKILL.md` at c3678c9). A CI agent adds screenshots to the PR description; PR metadata is checked mechanically.
- Merge: the owner applies `merge-when-ready` (timeline of #8080: `labeled elie222 merge-when-ready 2026-12-06T23:46:46Z`, then "Merge remote-tracking branch 'origin/main' into pr-8080-..." committed as Eliezer Steinbock at 23:47, merged 00:30). Inferred: an owner-side agent loop picks up labelled PRs, merges main in, waits for green and merges; the label's handling is not in the repository (`git grep merge-when-ready` finds nothing).

Unit of work 1: subagents, from a contributor PR to a written intent to a status flip.
1. Contributor RJ (rjdotdev) opens https://github.com/elie222/rakazo/pull/3101 (background helpers with read-only tools). Owner comment 2026-11-05: "Let's hold it and land it together with the follow-up that actually starts helpers... There's no reason to put the column, route and prompts on main until something uses them." The contributor folds it in; the owner and contributor answer about a dozen Qodo findings in comments ("Fixed Qodo's ... in 1a02a9a41"). Merged 2026-11-06.
2. Two days later the owner writes the intent that disagrees with the merged design: https://github.com/elie222/rakazo/pull/3983 (595886c5c, 2026-11-08) creates `PRODUCT.md` with "## Subagents / Status: intended behavior; implementation remains to be aligned" and "Implementation gap: the existing in-turn subagent call waits for its result... PR #3101 proposes optional background execution with read-only helpers; that proposal does not yet provide the single behavior and action capabilities defined here." PR Why: "Subagents also need a clear definition before choosing an execution design."
3. https://github.com/elie222/rakazo/pull/4035 (8dcc6d299, 2026-11-16, 14 sub-commits with trailers) implements it: "remove the inline runtime and foreground/background choice", and in the same commit rewrites PRODUCT.md to "Status: independent execution and action tools are implemented across conversation surfaces" and deletes the gap lines (diff of 8dcc6d299 on PRODUCT.md). Tested section states what was not rerun ("live evals were not rerun for this update").
4. Follow-up: open issue https://github.com/elie222/rakazo/issues/3931 (owner-filed, "Let a bot keep answering chat ... while a subtask/run is already in progress") still open; a user comment 13 days ago reports on v0.16.0 that a mid-run status question was not answered until the run failed and that `docs/run-execution.md` "says a message sent while a run is going steers that run". Not verified by me; the issue was not linked back to PRODUCT.md.

Unit of work 2: the Exact parity checklist.
1. 0a0b569ae (2026-11-29, #7107) adds the Exact alpha; da6a40353 (same day, #7132) adds `scripts/feature-map/feature-map.mjs` with 13 done, 49 missing, 14 partial, 4 n/a, and an `apps/exact/README.md` section "Where Exact stands... Mark a feature `done` or `partial` only after reading the Exact screen that has it."
2. Over the next six days the owner merges about 180 Exact PRs, each flipping entries in the map (e.g. 5c52a44d0, #7139, moves "Create routine" from `missing` to `partial` with gap "Creates routines on a schedule. No editing, Run now, model or non-schedule triggers.").
3. Measured status counts per commit of the map (`git show $c:scripts/feature-map/feature-map.mjs | grep -oE 'status: "[a-z/]+"' | sort | uniq -c`): 2026-11-29 missing 49 / partial 14 / done 13; 12-02 39/17/21; 12-03 19/30/29; 12-04 1/40/39; 12-05 0/24/57; 12-08 2/24/57.
4. 4ea1ebf1e (2026-12-08 23:37, #8314): "The report showed zero missing features while two local-server workflows were absent from its inventory", adds them as `missing`; "The report finds no unmapped routes." One minute later c866e5fdd (#8307) and nine minutes later 863eb7466 (#8308) add Calendar, Collections and Mail screens that the map does not name (P8).

## Findings by problem

### P1 Cannot tell what is done
- What they do: three layers. (a) `scripts/feature-map/feature-map.mjs` gives per-feature, per-client status with gap text, and `pnpm --filter @rakazo/exact parity` prints "Missing (n)... Partial (n)... Done n" (`scripts/feature-map/parity.mjs` lines 112-145 at c3678c9). (b) Ratchet baselines are a standing count of known debt per rule, e.g. silent catches 585, module mocks in mobile tests 317, hand-written error text 100 (sum of numbers in each `*.baseline.json`, measured with `jq '[.. | numbers] | add'`). (c) `CHANGELOG.md` per release.
- Evidence: the map went from 49 missing to 0 missing in six days, all visible in its history (Unit of work 2). Its validity rules are enforced: "a partial or n/a feature says why in gap", "a done or partial feature names where Exact has it", and every named place must exist (`parity.mjs` lines 88-103).
- Cost: 192 commits touched the map in 10 days, 191 by the owner; 183 of their subjects mention Exact. The first version (2026-11-15) was removed within hours because its guard forced unrelated PRs to edit it (#4776).
- Where it breaks: it answers only "how far is Exact from web" (port parity), not "how far is the product from intent". After #7246 made it non-blocking, new web/mobile screens stop appearing in it (P8).
- Problem visible: yes, in the open-question form; PRODUCT.md says of itself "They define expected behavior, not proof that every path already conforms" (`PRODUCT.md` line 11), so there is no audit of the main product against intent.

### P2 A fix keeps coming back
- What they do: convert recurring mistakes into checks. "New convention that can be checked mechanically: add a check under `scripts/checks/`... instead of prose here" (`AGENTS.md` line 45). Ratchets freeze existing violations so "new code obeys the rule at once" (`scripts/checks/README.md`). The cut of AGENTS.md added a `no-stale-labs-read` ratchet and a `useLab` hook because "Three of nine trial runs missed a Labs switch turned on while the screen was open" (#7773 body). `kept-in-step.test.mjs` (9b931c5a4, 2026-11-16) pins values that two languages must agree on ("Each pair reads both sides, so changing one alone fails here"). Rule on tests: "Add a test only for a behavior no existing test would catch breaking" (`AGENTS.md` line 35), and a `prune-tests` skill to remove redundant ones.
- Evidence of the problem: 10 reverts (`git log -i -E --grep='^revert'`), e.g. 689135c65 (2026-11-11, #4188): "#4182 hid earlier replies' tool steps from bots, which took away the memory #4034 added for every bot... its text-matching cleanup was a fragile rule" (a fix in the wrong place undoing an earlier fix); f2b9cbeda (2026-12-08, #8283) reverts #8257 the same day. 82 commits match `regress|reintroduc`. Fix hotspots: `apps/web/src/pages/Shell.tsx` touched by 135 commits whose subject starts with fix (458 commits overall), `packages/adapters/src/executor.ts` 98 (355). The `max-file-lines` ratchet (limit 1000 lines, 28 frozen files) and a 40-files-per-folder cap (814ddcb0f, #5165) target such hotspots.
- Cost: 141 commits touched `scripts/checks/ratchets`; baselines must be tightened by every cleanup and a 2026-12-07 check fails when a baseline allows more than the code has (1fda55a92, #8172).
- Where it breaks: only for patterns a regex or AST count can see; behavioural regressions rely on tests and bot review.

### P3 Deferred things vanish
- What they do: deferral is forbidden in code and forced into either an issue or a machine-checked marker. `no-hedge-comments` ratchet: "A comment may not excuse a shortcut (workaround, hack, TODO, FIXME, XXX). Do the real fix in this change, or open an issue and leave no marker in the code." Baseline is `{}`; `git grep -nE '\b(TODO|FIXME|XXX|HACK)\b'` over non-test sources finds only the rule itself. Two deferred-work markers are machine-tracked with an expiry: `compat-shim(after vX.Y.Z)` fails `compat-shims.test.mjs` once two releases pass ("That failure usually lands on the release pull request, which removes the shims it names", `scripts/checks/README.md`); destructive migrations start with `-- deferred` (`AGENTS.md` line 25). The pr-watch skill lets the agent decide "moving scope to a follow-up is yours to decide; say what you chose in the report".
- Evidence: the one free-form deferred list, `TODO.md` ("These are deliberate follow-ups from the realtime and background-job architecture review", 8 unchecked items), was added in 502af28ff (2026-08-15) and deleted a day later inside a refactor PR, 545f2bc39 "Refactor and simplify project internals (#10)", with no stated reason. Some items were done later (an advisory lock exists in `packages/adapters/src/calls/call-request.ts`); I found no issue carrying the rest. DESIGN.md keeps a short "Known gaps... need a decision from maintainers" list. Issue labels `on-hold` and `recommend-close` exist with 0 issues each.
- Cost: low; the check is a regex.
- Where it breaks: deferrals that live only in PR conversations or agent reports have no home; `docs/settings-from-chat-tasks.md` still holds 9 unchecked items with no issue (P8).

### P4 The instructions keep growing
- What they do: grew AGENTS.md for 3.5 months, then cut it by 78% and moved rules into checks and skills (details in "Instruction files in detail").
- Evidence: words per version, 119 (2026-08-14) to 4487 (2026-12-03, 57 lines, single bullets up to 3708 characters) to 962 (2026-12-04). Commit 2ba72e370: "AGENTS.md drops from 29 KB to 6 KB: rules that a check, Biome, a test or the new PR metadata job already enforces are deleted". DESIGN.md 408 to 54 lines in the same commit, moved into the `ui-design` skill.
- Cost: 115 commits touched AGENTS.md, most as one added line inside a feature PR. The cut needed new checks (PR-metadata, two ratchets).
- Where it breaks: the sub-app file `apps/exact/AGENTS.md` grew 1534 to 1912 words in 4 days and is now twice the root file. AGENTS.md has been unchanged for only 5 days at the time of study, so whether it stays small is unknown.
- Problem visible: yes, strongly (growth curve in the table below).

### P5 Cannot tell which part a change belongs to
- What they do: layer rules as checks. `import-boundaries.test.mjs` ("Freezes the package layering by walking the imports of every tracked source file"); `no-vendor-names-outside-adapters` ("Outside packages/adapters a provider id is an opaque string"); `core-topic-folders.test.mjs`, `folder-size` cap 40, `max-file-lines` 1000; AGENTS.md lines 8, 9, 22 (shared vs per-platform, vendor adapters, frontend vs backend). The feature map names where each feature lives on each client.
- Evidence: a run of refactors on 2026-11-17 grouped every package into topic folders (7a86f99d0, 72563c96d, 5dc5c7465, 8aa0f7875, 56f1977bb, d8ff063be) the same day the 40-file cap landed (814ddcb0f).
- Where it breaks: rules are about code placement; product-level "which capability" is only in PRODUCT.md headings and the feature map's areas.

### P6 Decisions do not persist
- What they do: product decisions are written into VISION.md (until 2026-11-08) and then PRODUCT.md, in the same PR that implements the change, with a reason after "because". "Update the relevant section when a product decision changes; Git history preserves replaced decisions" (`PRODUCT.md` line 6). Engineering decisions are encoded as checks rather than prose.
- Evidence: VISION.md and PRODUCT.md have 19 commits between them (2 creations, 17 modifications, `git log --diff-filter=M`); 16 of the 17 modifications are feature PRs carrying the decision with the code (the exception is the split itself, #3983), e.g. 8c2ba3bfe (#5132) adds the routines section with "A routine in the chat that is still waiting after five minutes is handed to the running turn"; the code has `CHAT_WAIT_MS = 5 * 60_000` (`packages/adapters/src/runs/lifecycle/chat-wait.ts` line 17). Other spot checks match: "if nobody answers within 30 minutes the card expires" vs `UNATTENDED_APPROVAL_EXPIRE_AFTER_MS = 30 * 60 * 1000` (`packages/core/src/runs/action-approval.ts` line 274); "about a minute" for screen control vs `COMPUTER_CONTROL_LEASE_MS = 90_000` (`packages/core/src/computers/screen-reconnect.ts` line 218). Rule-level decisions in AGENTS.md carry no reasons, but PR bodies do.
- Where it breaks: AGENTS.md never mentions VISION.md or PRODUCT.md in any version (`git log -S'VISION.md' -- AGENTS.md` and `-S'PRODUCT.md'` are empty), so agents are not told to read the decisions. Three code comments still send readers to VISION.md for decisions that moved to PRODUCT.md (P8).
- Problem visible: the subagent case shows a contributor design (#3101) being merged and then superseded by a newly written decision (#3983, #4035) within ten days.

### P7 The product drifts from the intent
- What they do: VISION.md ends with an explicit test for changes: "A change aligns when it strengthens persistent useful work, user ownership, safe autonomy, shared product behavior, or calm interaction... A change should be resisted when it creates mandatory lock-in, fragments the product by surface, exposes internal machinery as user burden..." (`VISION.md` at c3678c9, last two lines). PRODUCT.md records intended-but-unbuilt behaviour with a Status and an "Implementation gap" line. The weekly exploratory-QA workflow is built to give a model each PRODUCT.md `##` section as its brief and file bugs (`scripts/exploratory-qa/qa-lib.mjs` lines 11-27). Reviews are told "judge it against this file and recommend removing code that does not belong" (`AGENTS.md` line 44), and the issue-triage prompt reads AGENTS.md.
- Evidence: the subagent loop worked once end to end (Unit of work 1). The exploratory QA has never filed an issue: the label `exploratory-qa` does not exist and the search count is 0; it is "off until the maintainer turns it on" (`.github/workflows/exploratory-qa.yml` lines 3-6).
- Where it breaks: PRODUCT.md covers 10 capabilities; new capabilities ship without a section (Calendar, Collections and Mail in #8307/#8308 on 2026-12-08; Board, Pages, Voice and Groups have no section either). Only one capability ever had a Status line. Reviewers (bots and agents) are pointed at AGENTS.md, not at the intent documents.

### P8 Documents drift from the code
- What they do: checks that bind docs-like files to code. `feature-map.test.mjs` validates the map's own entries; `kept-in-step.test.mjs` pins cross-language constants; DESIGN.md front matter only names token roles and sources ("Values live in code; this file never copies them"; "If they and the code disagree, the code is the source of truth and the skill should be fixed"). The release skill refuses a tag without a changelog section. No prose-doc drift or link check exists (no test reads `docs/*.md` for claims; `git grep -l 'docs/...md' -- '*.test.*'` hits only feature tests reading fixtures).
- Evidence of drift found in this study:
  1. Feature map: `/app/mail`, `/app/calendar`, `/app/collections` (web, `apps/web/src/App.tsx` lines 528-547) and `calendar/index`, `collections/index`, `mail/index` (mobile) are absent from `scripts/feature-map/feature-map.mjs` (grep count 0 each), although `readInventory()` would report them as "Not in the feature map". They were added by c866e5fdd/863eb7466 on 2026-12-08, minutes after #8314 recorded "no unmapped routes". Cause: 130397e50 (#7246, 2026-11-30) "Nothing fails on it: parity with the Exact alpha is tracked, not enforced."
  2. Task checklist: `docs/settings-from-chat-tasks.md` line 63 "- [ ] Add a `tool-choice` suite to `packages/testkit`" is unchecked, yet the suite was added in the same PR that created the file (e6292b4fb, 2026-10-30, `tool-choice-cases.ts` 554 lines) and exists at HEAD (`packages/testkit/src/evals/suites/tool-choice*.ts`, 84 case ids against a stated target of 60+). The `--cases-file` item is unchecked but `cases-file` exists in `packages/testkit/src/cli/approval-eval.ts` line 51. The file's content has not changed since 2026-10-30.
  3. Stale pointers: `apps/api/src/spaces/name-claims.ts` line 17 ("see VISION.md"), `packages/contracts/src/integrations/approvals.ts` line 63 ("see VISION.md"), `packages/testkit/src/evals/suites/approval.ts` line 10 ("against the Auto mode in VISION.md") refer to decisions moved to PRODUCT.md on 2026-11-08.
  4. PRODUCT.md line 12 says "The subagent section identifies the implemented scope and remaining limitations", but the section lists no remaining limitations after 8dcc6d299.
  5. Spot checks that hold: every path named in AGENTS.md and DESIGN.md `sources` exists at HEAD, and each AGENTS.md primitive (`retry`, `pollUntil`, `bestEffort`, `withLease`, `readJsonColumn`, `useSave`, `useTimeout`, `deferred`, `flush`) is exported where named (grep of `export function` at HEAD). The three PRODUCT.md timings above match constants.
- Cost and where it breaks: the checked artefacts stay correct only while the check blocks; the moment the map's check became a report, drift appeared within 9 days of being "complete".

### P9 Work is badly sized or handed out
- What they do: "One feature or fix per PR" plus a size label from the triage bot on every issue; the PR template forces a short What/Why; "Under ~350 words" and "at most ~8 bullets" (`AGENTS.md` line 42). Parallel work happens in git worktrees (`scripts/setup-worktree.mjs`, `t3.json`). Large initiatives were once run as task files with a goal prompt.
- Evidence: the owner refused a half-feature from a contributor ("hold it and land it together with the follow-up that actually starts helpers", #3101). Unrelated work collides at volume: the first feature map was removed partly because "a single shared JSON file is a merge-conflict magnet at this repo's PR volume" (#4776). pr-watch handles base drift: "Approval to get a PR reviewed, green and merged authorizes routine base-update decisions... Do not pause monitoring or ask for a merge strategy merely because the base advanced".
- Where it breaks: PRs are still very large in places, e.g. #8307 adds five tables, RPC routes, bot tools and web and mobile UIs in one PR; "A large PR is fine; bundling unrelated features is not" was the stated rule (pre-cut AGENTS.md line 53).

### P10 Cannot trust the output
- What they do: stacked automated gates instead of human line review: CI (lint, typecheck, unit, Postgres journeys, Playwright E2E by changed area), ~40 repo checks and 51 ratchets, PR-metadata check, one review bot per PR (Qodo, falling back to CodeRabbit then Greptile), a CI agent that captures screenshots of the change, issue-triage bot, LLM-judged evals with versioned rubrics ("Judge natural-language output with an LLM and a versioned rubric, never keywords", `AGENTS.md` line 29, enforced by `no-keyword-graded-evals`), and offline-only default tests ("Missing live credentials mean **not run**, not a passing model evaluation", `docs/agent-verification.md`). The agent, not the human, answers bot findings, with explicit permission to refute them.
- Evidence: bot instruction identical in all three configs: "Do not request comments that restate code, tests, or schema fields. Request a comment only when you can name a missing contract or constraint the code cannot express" (`.pr_agent.toml`, `.coderabbit.yaml`, `greptile.json`). Qodo comments are routed so "informational = drop". PR Tested sections state what was not run (#4035 "live evals were not rerun"; #8307 "evals not run for these new deferred tools").
- Cost: review-bot choice was reorganised four times in six weeks (see timeline). Per PR: Vercel, Qodo (summary + review), enclave-ai and github-actions comments (timeline of #8080: 9 bot comments on a translation PR).
- Where it breaks: whether the human reads diffs is not recorded; the only visible human acts are the `merge-when-ready` label and the merge (see "What the human reads").

### P11 Overwhelm over time
- What they do: reduce what the human must look at. pr-watch "Reporting: Be concise... leave out anything the user does not need to act on or know. Stay quiet while watching; speak up mid-loop only when you are blocked or need a decision... No routine checks that passed, no recap of each fix round". Triage labels so "the maintainer can sort it at a glance". Changelog written in one pass per release by an agent from PR What/Why sections. Merging is delegated via a label.
- Evidence: volume rose from 464 commits in September to 2910 in November; the owner authored 78 of the newest 100 closed PRs. Releases are every few days (0.22.0 on 2026-12-08, 0.23.0 on 2026-12-09).
- Where it breaks: 254 open issues and 321 open PRs at study time; the intent documents and task files are not part of the daily loop, and drift goes unnoticed once a check stops blocking.

### P12 Document sprawl
- What they do: few root management docs (AGENTS, VISION, PRODUCT, DESIGN, CONTRIBUTING, CHANGELOG, SECURITY); procedures as skills; conventions as checks; user docs under `docs/` turned into a docs site (953160d53, 2026-10-29, #2755). PRODUCT.md says "keep technical plans and verification evidence in the relevant PR or technical documentation" (line 13), i.e. not new files.
- Evidence: markdown files added per month (by first add, excluding locales): Aug 16, Sep 11, Oct 51, Nov 68, Dec 12; 158 tracked md files, most of them user docs and translations. Task/plan files are rare (two). DESIGN.md was not opened by agents: "DESIGN.md went unopened in all 18 trial runs, and ux-declutter was opened once, because Claude Code reads skills from .claude/skills" (2ba72e370 message), so it was merged into a skill. Five READMEs in four languages diverge in size (README.md 428 lines vs README.th-TH.md and README.vi-VN.md 65 lines each).
- Where it breaks: the two initiative task files sit in `docs/` beside user documentation and are not linked from anywhere I found.

### Other: review-bot noise and bot steering
- The repository spends visible effort steering review bots: an instruction line copied into three configs, a handoff workflow, a skill section on reading Qodo's edited summary comment, and an AGENTS.md history of "Point Greptile at AGENTS.md" (2bdd0b0ba, #2540), "Keep review rules in AGENTS.md, not in Greptile's config" (6b446cca4, #2546), "Drop Greptile's AGENTS.md pointer" (00ed792e6, #2551), all on 2026-10-28.

No evidence found for: none of P1-P12 lacked evidence.

## Intent and status: the hypothesis
Partly found, in two separate artefacts that were never joined.
- Intent: `VISION.md` (principles, scope, and an explicit "aligns / should be resisted" test) and `PRODUCT.md` (decided behaviour per capability, each with its reason). PRODUCT.md was split out on 2026-11-08 because "Detailed feature decisions were accumulating in the vision" (#3983 Why). PRODUCT.md disclaims being a status record: "They define expected behavior, not proof that every path already conforms" and "not an exhaustive feature inventory, roadmap, implementation plan, or release checklist" (lines 5, 11). One capability (Subagents) carried a `Status:` line and an "Implementation gap" paragraph; it moved from "intended behavior; implementation remains to be aligned" to "implemented" eight days later in the implementing PR. That is the hypothesis in miniature, done once. No other capability ever got a Status line (10 versions measured).
- Investigation against intent: the weekly exploratory-QA agent is designed exactly to "investigate each [PRODUCT.md section] for where the product does or does not fit" and turn findings into deduplicated issues, but it is off by default and has produced 0 issues.
- Status checklist: `scripts/feature-map/feature-map.mjs` is a real, machine-checked "where things stand" table (87 features, status, gap text, generated report), but its reference point is the web/mobile product, not the written intent, and its purpose is the Exact port. It worked well while it was a blocking check and the owner was driving the port (49 missing to 0 in six days). It drifted as soon as it became a report and the work moved elsewhere (Calendar/Collections/Mail unmapped on 2026-12-08). An earlier version tied features to PRODUCT.md sections (`features.json`, "and its PRODUCT.md section", 5adab7f46) and was deleted four hours later because "Nothing reads the map" (#4776).
- Verdict for the guide: intent docs persist and are kept current by co-committing decisions with code; a status checklist exists and was effective for a bounded campaign; the link between intent and checklist was tried (2026-11-15) and dropped for lack of a consumer, and the automated intent-vs-product investigation was built but not switched on.

## Instruction files in detail
Root `AGENTS.md` size over time (`for c in $(git log --reverse --format=%h -- AGENTS.md); do git show $c:AGENTS.md | wc -lw; done`, selected rows):

| Commit | Date | Lines | Words | Subject (short) |
|---|---|---|---|---|
| 6261bb77d | 2026-08-14 | 6 | 119 | docs: add agent repository guidelines |
| 02076d9ed | 2026-08-18 | 7 | 189 | Enforce PR review follow-through (#66) |
| e2c08ae12 | 2026-08-27 | 10 | 405 | clarify project development principles (#318) |
| 151695558 | 2026-09-07 | 16 | 820 | Add a pr-watch skill and stop prescribing timed polling (#786) |
| abcc5b447 | 2026-10-20 | 20 | 954 | Evaluate routine reply meaning with an LLM judge (#1586) |
| 2bdd0b0ba | 2026-10-28 | 22 | 1208 | Point Greptile at AGENTS.md (#2540) |
| ca023fb7d | 2026-11-01 | 26 | 1553 | changelog at release time (#3028) |
| abb953e75 | 2026-11-15 | 33 | 2143 | add ratchets (#4746) |
| e74e5bd16 | 2026-11-15 | 36 | 2869 | read JSON columns through a schema (#4816) |
| 814ddcb0f | 2026-11-17 | 40 | 3422 | Cap code files per folder at 40 (#5165) |
| 50172eaf4 | 2026-11-22 | 47 | 3905 | Clarify PR descriptions for schema, UI, and prompt changes (#6287) |
| da6a40353 | 2026-11-29 | 55 | 4492 | Map each product feature (#7132) |
| 369a61d8d | 2026-11-29 | 55 | 4365 | Shorten the vendor rule (#6728) |
| 40824cd02 | 2026-12-03 | 57 | 4487 | settings screens use one set of patterns (#7648); 28,947 bytes |
| 2ba72e370 | 2026-12-04 | 45 | 962 | Replace agent instruction prose with checks (#7773); 6,323 bytes |

- Structure before the cut: a flat bullet list, one bullet per rule; bullets accreted inside feature PRs (e.g. a 3708-character bullet listing every shared primitive and its contract, line 17 of the 40824cd02 version). An early rule (2026-11-15 era, quoted in the #7132 diff) said: "When a convention can be checked mechanically, add a check under `scripts/checks/` ... and keep the rule stated here: this file tells you how to work before you start, and the check is the backup". So for two weeks rules were duplicated in prose and checks.
- After the cut: 5 sections (Product, UI, Architecture, Code and tests, Pull requests), opening line "Rules a check cannot hold. `pnpm checks`, `pnpm lint`, typecheck and the PR metadata job enforce the rest, and each failure names its fix". The duplication rule was inverted: "add a check... instead of prose here" (line 45).
- Stated basis for the cut (Author says, in #7773 body): "An ablation on two recent merged tasks (#7667, #7591), three isolated runs per condition and a blinded judge" scored full 85.0 ($5.62), pruned 84.7 ($5.37), almost none 82.5 ($6.22). The repository does not contain the ablation harness or results (`git grep -il ablation` finds nothing); what the repository backs is the size change, the new checks and the skill move.
- Moved out: shared-primitive details into ratchet messages ("the checks name the right one when you miss", line 34); PR format into `pr-metadata.mjs`; UI design into `.agents/skills/ui-design/` (DESIGN.md 408 to 54 lines); PR babysitting into `.agents/skills/pr-watch/SKILL.md` (163 lines at 2026-09-07, 255 at 2026-11-16, 284 now); changelog into the release skill. One rule was restored after the cut because no check holds it ("AGENTS.md again says a dropped column stays nullable or defaulted until its deferred drop applies, since no check holds that", 2ba72e370 message).
- Layering: `CLAUDE.md` is one line `@AGENTS.md` (since 11a8ee731, 2026-08-24); `.claude/skills` symlinks to `.agents/skills` because "Claude Code reads skills from .claude/skills and the repo keeps them in .agents/skills"; `apps/exact/AGENTS.md` (CLAUDE.md symlink) layers a tool-generated block between `<!-- exact:begin -->`/`<!-- exact:end -->` ("Generated, so don't edit") over a hand-kept "What building this taught us" list (Setup, The loop, Contract rules that cost time, Data module rules, Layout, Windows). That file grew 1534 to 1912 words between 2026-11-29 and 2026-12-03 and is not covered by the root file's "checks instead of prose" rule.
- Review bots are pointed at instructions only through one shared sentence; the attempt to point Greptile at AGENTS.md was reverted the same day (#2540, #2546, #2551).

## What the human reads and what is trusted
- Read by the human (stated or visible): PR titles and What/Why sections are written "for a public reader: plain words" (`AGENTS.md` line 41), short enough to scan ("Under ~350 words"); the screenshot embedded in the description for UI changes; the release PR's changelog wording ("The maintainer reviews the changelog wording there", release skill); decisions the agent escalates ("A product decision → stop and ask the user"); declined bot findings ("Review findings you declined that the user might reasonably disagree with, one line each", pr-watch Reporting).
- Trusted to machines: CI and checks; bot review answered by the agent; screenshot capture; issue triage; changelog drafting; merging after the owner's `merge-when-ready` label (487 PRs carry it; first on #1471/#1577 in 2026-10, timeline of #1577 shows the owner labelling and merging).
- Not trusted to agents: "Never merge, and never resolve a review thread, without explicit user approval" (pr-watch Boundaries); "Only distribute a build or submit feedback to Exact when the user asks" (`apps/exact/AGENTS.md`); "obtain explicit authorization before increasing its cap" (task-file goal prompt).
- Inferred: there is no evidence of line-by-line human review: PR review counts are 0 on the PRs read (#3983, #3101, #4035 `review_count: 0`), and the time from label to merge on #8080 was 44 minutes with an owner-account merge commit in between.

## How practices changed over time
- 2026-08-13: initial import with vendored `composio` skill and issue templates; CHANGELOG from day one.
- 2026-08-14: AGENTS.md, 4 bullets.
- 2026-08-15/16: `TODO.md` of deferred architecture follow-ups added and deleted a day later.
- 2026-08-18: "Enforce PR review follow-through (#66)" (first PR-process rule).
- 2026-08-24: `CLAUDE.md` = `@AGENTS.md`.
- 2026-08-30: batch of one-line roadmap issues #400-#415.
- 2026-09-04: `VISION.md` (#603).
- 2026-09-07: `pr-watch` skill with a digest script; CodeRabbit config.
- 2026-10-08: first initiative task file with checklist and goal prompt (#1266).
- 2026-10-21: one review bot per PR, Greptile first with CodeRabbit fallback (#1751).
- 2026-10-28: Greptile pointed at AGENTS.md, then pointer dropped (three PRs in one day).
- 2026-10-30: second task file (#2864).
- 2026-11-01: changelog moved from every PR to release time; release skill (#3028).
- 2026-11-02: Qodo becomes default reviewer, CodeRabbit and Greptile fallbacks (#3052, #3115).
- 2026-11-05: `ux-declutter` skill.
- 2026-11-06: Claude issue-triage bot with size labels (#3250).
- 2026-11-08: `PRODUCT.md` split from VISION.md with one Status line (#3983).
- 2026-11-12: PR screenshot agent workflow.
- 2026-11-15: ratchets (#4746); feature map + verify-app skill added (#4755) and removed 4 hours later (#4776).
- 2026-11-16: kept-in-step check (#4934); compat-shim expiry (#4929); Subagents status flipped (#4035).
- 2026-11-17: exploratory QA, off by default (#5022); topic folders and 40-file cap; prune-tests skill (#5203).
- 2026-11-23: PR template and issue/PR title style (#6542).
- 2026-11-27: `DESIGN.md` long design guide (#6786).
- 2026-11-29: Exact alpha with its own AGENTS.md (#7107); feature map re-added as Exact parity checklist, blocking (#7132).
- 2026-11-30: feature map made a non-blocking report (#7246).
- 2026-12-04: AGENTS.md cut 29 KB to 6 KB; PR-metadata check; DESIGN.md + ux-declutter into `ui-design` skill; `.claude/skills` symlink (#7773).
- 2026-12-05: Exact parity reaches 0 missing.
- 2026-12-07: ratchets grouped into topic folders; baselines may not exceed actual counts (#8166, #8172).
- 2026-12-08: new screens added without updating the feature map.

## Tried and abandoned
- `TODO.md` deferred-work list: added 502af28ff (2026-08-15, "feat: harden portable realtime and jobs"), deleted 545f2bc39 (2026-08-16, #10, a refactor PR with no reason given). Replaced three months later by the no-hedge-comments ratchet (abb953e75, 2026-11-15, #4746: "open an issue and leave no marker") and machine-expiring markers. Inferred reason: a free-form list had no reader.
- Feature map v1 + `verify-app` skill (`.agents/skills/verify-app/features.json`, 637 lines, linking each feature to routes, tests, iOS screenshot sections and its PRODUCT.md section): added 5adab7f46 (2026-11-15 02:18), removed fe072f021 (06:04). Stated reason: "Nothing reads the map, and its guard made every change that adds a route, screen or test update a file with no consumer" (fe072f021 message); "a single shared JSON file is a merge-conflict magnet at this repo's PR volume... It can come back when something actually uses it" (#4776 body). Replaced by the Exact-parity map two weeks later, which had a consumer.
- Blocking feature-map check: 2026-11-29 to 2026-11-30. Reason: "put an alpha client's bookkeeping in the way of production work" (#7246). Replaced by an on-demand report; drift followed.
- Rules duplicated in AGENTS.md and checks ("keep the rule stated here... the check is the backup"): replaced 2026-12-04 by "checks instead of prose" (#7773), on an ablation the author reports.
- `DESIGN.md` as a long design guide (added c017860d0, 2026-11-27, #6786; 408 lines by 2026-12-03) and `ux-declutter` skill (bf921a51b, 2026-11-05): replaced 2026-12-04, a week after DESIGN.md appeared, by the `ui-design` skill because agents never opened them (author's trial, 0 of 18 runs).
- Per-PR CHANGELOG entries: replaced 2026-11-01 by release-time changelog (#3028: "Split the long-growing Unreleased section into the releases each entry actually shipped in"); now enforced ("CHANGELOG only in release PRs", pr-metadata check).
- "When reviewing, ask for a split" clause: added #3179, removed #3225 (2026-11-03); no reason in the message.
- Greptile reading AGENTS.md via its config: #2540 then removed in #2546/#2551 (2026-10-28).
- Initiative task files with checklists and goal prompts: last content change 2026-10-30; no new ones since (Inferred: superseded by PR descriptions plus PRODUCT.md, per PRODUCT.md line 13 "keep technical plans and verification evidence in the relevant PR").
- Review bot order: CodeRabbit (2026-09-07) → Greptile first (2026-10-21) → CodeRabbit/Qodo split (2026-11-02) → Qodo default with fallbacks (2026-11-02, same day).

## Claims versus evidence
- Scout claim "PRODUCT.md has per-capability 'Status:' lines and known gaps": not borne out. One Status line in all versions; "Implementation gap" lines existed only from 2026-11-08 to 2026-11-16. The per-capability status table is `scripts/feature-map/feature-map.mjs`.
- Scout claim "about 6,000 commits since 2026-08": confirmed (6158).
- Author says (#7773): blinded ablation showed full and pruned AGENTS.md score equally. Not reproducible from the repository; only the PR body records it.
- Author says (#7773): PR-metadata check "On the last 200 merged PRs it flagged 11, all real". Not backed in the repository.
- Author says (2ba72e370): "DESIGN.md went unopened in all 18 trial runs". Not backed by repository artefacts; the remedy (symlink, skill) is in the repository.
- `apps/exact/README.md` (da6a40353): "`pnpm checks` fails when a web route... is not in the map" was true for one day and was edited by #7246.
- PRODUCT.md "The subagent section identifies the implemented scope and remaining limitations": the section has no limitations listed; a user report on #3931 describes behaviour that contradicts `docs/run-execution.md` (not verified).
- Timing claims in PRODUCT.md (30 minutes, five minutes, about a minute) match code constants (P6).
- `docs/settings-from-chat-tasks.md` claims work undone that is done (P8).

## Costs, limits, and what does not transfer
- The approach is heavy on machinery: 123 files under `scripts/checks/`, 33 GitHub workflows (5331 lines), three review bots, a CI screenshot agent, an issue-triage agent, and a local merge loop. It suits a maintainer who wants to read summaries and screenshots, not diffs, and who can afford model spend on every PR and issue.
- "Checks instead of prose" transfers to any codebase where conventions are syntactic (no silent catch, no raw sleep, no vendor names outside adapters, folder size). It does not cover product intent; the product-level artefacts here are prose and have only partial machine links.
- A status checklist worked when it had one consumer, one owner and a bounded goal (the Exact port). The same artefact failed twice when it was imposed on everyone (merge conflicts, CI friction) and drifted when made optional. Lesson visible in history: a status table needs either a blocking check that is cheap for others, or an owner who updates it as part of the campaign.
- Intent-co-committed-with-code (PRODUCT.md edited inside feature PRs) keeps decisions current but only for the capabilities someone chose to document; nothing forces a new capability to get a section.
- The open-source contributor stream makes "write it in AGENTS.md" partly a contributor guide as well; a solo private project would not need the public-text hygiene rules or the fork-PR review handoff.

## Notable excerpts
- `AGENTS.md` (c3678c9, line 3): "Rules a check cannot hold. `pnpm checks`, `pnpm lint`, typecheck and the PR metadata job enforce the rest, and each failure names its fix: run them before pushing and follow what they say."
- `AGENTS.md` (c3678c9, line 45): "New convention that can be checked mechanically: add a check under `scripts/checks/` (see its README) instead of prose here."
- `scripts/checks/README.md` (c3678c9): "A ratchet lets a rule land before the old code is clean. Each rule freezes today's count of violations per file in a baseline... a file missing from the baseline is allowed none, so new code obeys the rule at once."
- `scripts/checks/ratchets/no-hedge-comments.mjs` (c3678c9, line 2): "A comment may not excuse a shortcut (workaround, hack, TODO, FIXME, XXX). Do the real fix in this change, or open an issue and leave no marker in the code."
- `PRODUCT.md` (595886c5c): "Status: intended behavior; implementation remains to be aligned." / "Implementation gap: the existing in-turn subagent call waits for its result before the parent continues."
- `PRODUCT.md` (c3678c9, line 6): "Update the relevant section when a product decision changes; Git history preserves replaced decisions."
- `scripts/feature-map/feature-map.mjs` (c3678c9, header): "`exact` is Exact's status: done, partial, missing, or n/a. `gap` says what partial lacks, or why n/a."
- #4776 body: "In practice nothing reads it... That is upkeep for a file with no consumer, and a single shared JSON file is a merge-conflict magnet at this repo's PR volume... It can come back when something actually uses it."
- #7246 body: "Parity with the Exact alpha is something we track, not something web or mobile work should have to stop for."
- `.agents/skills/pr-watch/SKILL.md` (c3678c9): "Review bots are confidently wrong often enough to check, and a wrong fix is worse than a declined comment."
- `.agents/skills/pr-watch/SKILL.md` (c3678c9): "No routine checks that passed, no recap of each fix round, no restating what the change does at length."
- `VISION.md` (c3678c9): "A change should be resisted when it creates mandatory lock-in, fragments the product by surface, exposes internal machinery as user burden, weakens ownership or isolation, or adds capability without a durable place in a bot's work."

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| AGENTS.md limited to "rules a check cannot hold" | P4, P10 | 2026-12-04 | in use (5 days old) | 2ba72e370 (#7773) |
| Conventions as ratchet checks with frozen baselines and fix-naming messages | P2, P4, P5, P1 | 2026-11-15 | in use; baselines may not exceed counts since 2026-12-07 | abb953e75 (#4746), 1fda55a92 (#8172) |
| Feature map: per-feature, per-client status with gap text and parity report | P1, P7 | 2026-11-29 | changed: blocking 1 day, now a report; drifting | da6a40353 (#7132), 130397e50 (#7246) |
| Feature map v1 linked to PRODUCT.md sections and tests | P1, P7 | 2026-11-15 | abandoned after 4 hours | 5adab7f46, fe072f021 (#4776) |
| VISION.md with an explicit align/resist test | P7, P6 | 2026-09-04 | in use, unchanged since 2026-11-08 | fba030ea8 (#603) |
| PRODUCT.md: decisions per capability with reasons, edited in the implementing PR | P6, P7, P8 | 2026-11-08 | in use (10 commits) | 595886c5c (#3983), 8c2ba3bfe (#5132) |
| Status line plus "Implementation gap" for intended behaviour | P7, P1, P3 | 2026-11-08 | used once; closed 2026-11-16 | 595886c5c, 8dcc6d299 (#4035) |
| No TODO/FIXME/workaround comments; open an issue instead | P3 | 2026-11-15 | in use, baseline 0 | `scripts/checks/ratchets/no-hedge-comments.mjs` |
| Expiring compat-shim markers and `-- deferred` migrations | P3, P2 | 2026-11-16 / 2026-10-28 | in use | 06b31a602 (#4929), 49f92f46d (#2615) |
| Free-form TODO.md of follow-ups | P3 | 2026-08-15 | abandoned 2026-08-16 | 502af28ff, 545f2bc39 (#10) |
| Initiative task files with checklist and goal prompt | P9, P1 | 2026-10-08 | abandoned (no edits since 2026-10-30; one stale) | 5e9162a20 (#1266), e6292b4fb (#2864) |
| Kept-in-step check for cross-language constants | P2, P8 | 2026-11-16 | in use | 9b931c5a4 (#4934) |
| Skills for procedures; `.claude/skills` symlink so Claude loads them | P4, P12 | 2026-09-07 (pr-watch); symlink 2026-12-04 | in use | 151695558 (#786), 2ba72e370 |
| pr-watch: agent drives PR to green, refutes wrong bot findings, terse report | P10, P11 | 2026-09-07 | in use, grew 163 to 284 lines | `.agents/skills/pr-watch/SKILL.md` |
| One review bot per PR with fallback chain and a shared "no restating" instruction | P10, P11 | 2026-10-21 | in use; reordered 4 times | f53620589 (#1751), 214be5b2b (#3115) |
| PR template What/Why/Changes/Tested enforced by a CI check | P10, P11, P9 | template 2026-11-23; check 2026-12-04 | in use; 100 of newest 100 closed PRs have "## What" | f71fb33c8 (#6542), 2ba72e370 |
| Agent-captured PR screenshots | P10 | 2026-11-12 | in use | `.github/workflows/pr-screenshots.yml` |
| Claude issue triage with size and priority labels | P9, P11 | 2026-11-06 | in use (843 size labels) | ed9a3266c (#3250) |
| Changelog written at release time by a release skill | P1, P11, P12 | 2026-11-01 | in use (29 releases) | ca023fb7d (#3028) |
| Weekly exploratory QA from PRODUCT.md sections | P7, P10 | 2026-11-17 | built, off, 0 issues filed | 689f7fa4c (#5022) |
| Owner `merge-when-ready` label hands merging to an agent loop | P11, P10 | 2026-10 | in use (487 PRs) | timeline of #8080, #1577 |
| Sub-app AGENTS.md with tool-generated block and "what building this taught us" lessons | P4, P2 | 2026-11-29 | in use, growing | `apps/exact/AGENTS.md` |
| Folder (40 files) and file (1000 lines) caps; import-boundary freeze | P5, P2 | 2026-11-17 | in use | 814ddcb0f (#5165), `scripts/checks/import-boundaries.test.mjs` |

## Open questions and thin evidence
- The repository is four months old; long-term durability of the small AGENTS.md (5 days old) and of PRODUCT.md upkeep is unknown.
- How `merge-when-ready` is processed is not in the repository; the agent loop is inferred from merge commits under the owner's account.
- The ablation and trial-run numbers behind the AGENTS.md cut exist only in a PR body.
- Whether the owner reads diffs is not recorded anywhere; PR review counts of 0 suggest not, but approvals may simply not be used.
- Whether the exploratory-QA job was ever enabled cannot be seen beyond the absence of its label and issues.
- Model share is measured by trailers; the 45% of outside-contributor commits with trailers, and the owner's 31% without, may hide more model authorship. Contributor commit subjects follow the owner's title style, which suggests titles were rewritten at squash time (the title rule is in #6542), so subject style cannot be used to judge authorship.
- The user report on #3931 contradicting `docs/run-execution.md` was not verified against the code.
- Branch protection and required checks could not be read (`rules/branches/main` returned `[]`); 237579802 "Make Web E2E optional for merging (#6463)" implies required checks exist.
