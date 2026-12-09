# ruvnet/ruflo
Ruflo (formerly claude-flow): one maintainer's npm-published "agent meta-harness" for Claude Code and Codex (CLI, MCP server, hooks, ~48 Claude Code plugins, memory/"self-learning" layers), built and maintained mostly by Claude Code sessions and scheduled cloud agents.

## Studied
- URL: https://github.com/ruvnet/ruflo (the old name ruvnet/claude-flow redirects).
- HEAD studied: `5d50375c5` (2026-12-08, "chore(release): 3.85.1 (#5313)").
- Clone: partial, `--filter=blob:limit=300k --no-checkout` (repo is 762,656 KB per `gh-axi api repos/ruvnet/ruflo --jq .size`). Files read with `git show HEAD:<path>`; history with `git log`.
- Date of study: 2026-12-09.
- Sources: git history (10,761 commits); files at HEAD; GitHub API read-only. Issues and pull requests: bulk metadata for 900 items (300 newest, 200 oldest, 400 from the middle: API pages 14, 25, 26, 38 in ascending creation order, i.e. 2026-03, 2026-07, 2026-10); search-API counts by label, author and state; 14 items read in full with comments or reviews (#1791, #1880, #2021, #2047 (51 comments, sampled 20), #2324, #3169, #5161, #5202, #5281, #5282, #5288, #5292, PR reviews on 40 recent merged PRs). Repository totals from search: 2,322 issues, 2,797 PRs (1,847 merged, 291 open, 659 closed unmerged).
- Assignment notes from a scouting pass were treated as leads. Where my numbers differ I say so (Qualification).

## Qualification
| Criterion | Measure | Source / command |
|---|---|---|
| Large | 9,259 tracked files at HEAD; TypeScript 1,047,327 lines in 4,280 `.ts` files (671,783 in files whose path does not contain test/spec); Markdown 489,249 lines in 2,323 `.md` files; 57 jobs in one CI workflow | `git ls-tree -r --name-only HEAD \| wc -l`; `git grep -I -c '' HEAD -- '*.ts'` summed; `.github/workflows/v3-ci.yml` job keys |
| Long-lived | First commit 2025-06-02 (`7c1f9402d` "Initial commit"), latest 2026-12-08; commits in all 19 calendar months; bursts 2025-08 (2,326), 2026-01 (2,100), 2026-10 (2,086); quiet 2025-10..12 (87/41/7) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 10,761 (1,182 merges) | `git rev-list --count HEAD`; `git log --merges --oneline \| wc -l` |
| Mostly model-written | 7,419 of 10,761 commits (68.9%) carry at least one model signal: `Co-Authored-By: Claude*` trailer (3,255 commits), `Co-Authored-By: RuFlo/claude-flow` (2,210; `.claude/settings.json` at HEAD sets Claude Code's commit attribution to `Co-Authored-By: RuFlo <ruv@ruv.net>`, so this trailer marks Claude Code commits), "Generated with" footer (2,929), author `Claude` (97) or `ruflo-bot` (17), or an automatic checkpoint commit (2,171 "🔖 Checkpoint/Task" in 2025-07..09 plus 2,665 "Checkpoint: File edits" / "checkpoint: File edit:" and similar in 2026-01..02, bodies say "Automatic checkpoint created by Claude"). The no-trailer remainder includes merges and the maintainer's own commits; absence of a trailer does not prove human authorship. | awk over `git log --format='%H%x01%an%x01%s%x01%B%x00'` (script in this file's history: matched case-insensitive trailers, footers, author names, 🔖 subjects) |
| One person / tiny team | 120 author names. Maintainer identities `rUv`/`ruv`/`ruvnet`/`Reuven`/`RuFlo` (all ruv@ruv.net or the maintainer's machine) = 9,234 commits (85.8%). A further 532 commits by `r <r@x>` (2026-10..12), 335 of them with the RuFlo trailer and first-person agent prose ("My prior regen ran in a source-only worktree", `b37939f3d`); Inferred: a sandboxed agent identity run by the maintainer, giving 90.8%. Next human: Rudy Celekli 320 across three identities; dependabot 18. | `git shortlog -sne HEAD` |
| Scout comparison | Scout counted "about 32% trailered" (Claude plus claude-flow trailers only). I find 3,255 + 2,210 trailer commits plus checkpoint and footer signals, 68.9% in all; the scout missed the RuFlo trailer and the auto-checkpoint commits. Scout author counts match (8,942 = rUv+ruv+ruvnet+RuFlo). | as above |

Verdict: qualifies on all four criteria. Large, 19 months long, mostly model-written (at least two thirds of commits carry a model signal, and the maintainer's own PR comments are Claude Code output), and effectively one person.

## What the project is
- README (HEAD): "An agent meta-harness for Claude Code and Codex." `npx ruflo@latest init` writes `.claude/` agents, hooks, a memory store, an MCP server registration and a `CLAUDE.md` into the user's project (`README.md` lines 1-80).
- Three npm packages form the "release train": `@claude-flow/cli`, `claude-flow`, `ruflo`; four internal `@claude-flow/*` packages are bundled into it; the rest resolve from the registry (`CLAUDE.md` lines 954-1060, "Publishing Rules").
- Layout at HEAD: `v3/` (4,687 files; the pnpm monorepo of `@claude-flow/*` packages: cli, memory, hooks, guidance, security, swarm, codex, mcp…), `plugins/` (2,383 files; 48 Claude Code plugins with `.claude-plugin/plugin.json`), `ruflo/` (wrapper), `docs/` (459), `.claude/` (372: 108 agents, 168 commands, 38 skills, 42 helpers), `.agents/` (145; Codex skills), `verification/` (19), `.harness/` (6), `.github/` (49; 46 workflows).
- History: v1/v2 "Claude-Flow" (2025-06 to 2025-12, JavaScript, SPARC methodology, "hive-mind"); a v3 rewrite started 2026-01-04 (`1b6a1971f` "add comprehensive v3 implementation plans and swarm architecture"); rebrand to ruflo (ADR-046, "Dual Umbrella: claude-flow + ruflo", `v3/docs/adr/README.md`); end of alpha releases at 3.7.0-alpha.81 on 2026-05-23 (`CLAUDE.md` line 956); 3.85.1 at HEAD. Releases are near-daily: release commits per month 42 (2026-05), 61 (2026-07), 119 (2026-10), 50 (2026-11) (`git log -E --grep='^chore\(release\)|^release'`).

## The management surface
| Artefact | Path | Purpose | Size (HEAD) | Created | Last changed | Written by | Maintained? |
|---|---|---|---|---|---|---|---|
| Root agent instructions | `CLAUDE.md` | Rules, architecture, swarm protocol, publishing rules, plugin registry ops, gateway delegation | 1,562 lines / 72.5 KB | 2025-06-10 | 2026-11-19 (`ad343eb14`) | agents (110 commits; many are auto-checkpoints) | yes, grows |
| Codex instructions | `AGENTS.md` | Codex as executor, claude-flow as "ledger"; recipes; MCP | 707 lines | 2026-02-07 (checkpoint commits) | 2026-07-29 | agents | rarely |
| Local instructions (committed) | `CLAUDE.local.md` | env vars, registry steps, hook reference | 45 lines | 2026-02-02 | 2026-02-02 | agent checkpoint | no; still carries retracted "HNSW (150x-12,500x), Flash Attention (2.49x-7.47x)" |
| Sub-tree instructions | `v3/CLAUDE.md` (44), `v3/@claude-flow/cli/CLAUDE.md` (731), `v3/@claude-flow/mcp/CLAUDE.md` (711), `v3/@claude-flow/codex/AGENTS.md` (181), `ruflo/src/ruvocal/CLAUDE.md` (126) | package-level rules; cli/mcp copies are product templates | 1,793 lines together | 2026-01..02 | various | agents | partly |
| Skills, agents, commands | `.claude/`, `.agents/`, `plugins/*/skills`, `v3/**/.claude` | 403 `SKILL.md`, 386 agent `.md`, 168 commands | ~84K lines under `.claude/` | 2025-06 onward | continuous | agents | yes (and partly product) |
| Claude Code hooks | `.claude/settings.json`, `.claude/helpers/hook-handler.cjs` | pre-bash gate (`onFailure: block`), post-edit, prompt routing, session restore/end, memory import/sync | 9 hook events | 2025-07 | 2026-11 | agents | yes |
| Git pre-commit | `.githooks/pre-commit` | API-key redaction check | 661 B | 2025-10-10 | 2025-10-10 | agent | dead: runs `dist-cjs/src/hooks/redaction-hook.js`, which is not in the tree; script then prints "skipping" and exits 0 |
| ADRs (main) | `v3/docs/adr/` | decision records ADR-074..546 | 318 files, 303 distinct numbers | 2026-04 | 2026-12 | agents; nightly bot | yes, but index stale |
| ADRs (v3 start) | `v3/implementation/adrs/` | ADR-001..0xx | 91 files | 2026-01-04 | 2026-01 | agents | frozen |
| Other ADR sets | `v3/@claude-flow/guidance/docs/adrs` (26), `ruflo/docs/adr` (16), plugin `docs/adrs` | package ADRs | ~55 files | 2026 | various | agents | partly |
| ADR index | `v3/docs/adr/README.md` | table of ADRs with status | 144 lines, 92 ids | 2026-01 | 2026-07-30 | agents | no: 92 of 303 numbers; says "All ADRs are located in /v3/implementation/adrs/" |
| Decision→shipped matrix | `v3/docs/adr/INDEX-mod-system.md` | ADRs 404-453 with status, PR, shipped version, tests | 95 lines, 63 rows | 2026-10-04 | 2026-10-23 | agents (`ruv`, `r`) | stopped; ADRs 454-546 not indexed |
| Roadmap with status table | `v3/docs/adr/ADR-451-mod-capability-roadmap.md` §8 | 10 items: shipped yes/no, PR, version, evidence, "not verified" | 287+ lines | 2026-10-04 | 2026-10-10 | agents | stopped after a week |
| Status page | `docs/STATUS.md` | "what currently works", counts, test baseline | 125 lines | 2026-05-03 | 2026-05-25 | agents | no; "Snapshot at ruflo@3.10.2" while HEAD is 3.85.1 |
| Verification folder | `verification/` | witness manifests per OS, history logs, capability inventory, tool baselines, CAPABILITIES.md, results.md | 19 files, ~1.9 MB | 2026-05-09 | 2026-12-04 | agents, CI scripts | partly (details below) |
| Fix register | `verification/witness-fixes.json` | 39 `{id, desc, file, marker}` fixes; manifests carry 117 | 18.9 KB | 2026-05-09 | 2026-10 | agents | yes |
| Ratchet baselines | `verification/skill-cli-command-baseline.json`, `skill-mcp-tool-baseline.json`, `mcp-tool-baseline.json`, `cli-mcp-tool-baseline.json` | "monotone-decreasing" counts of skill text that names CLI commands/MCP tools that do not exist | small JSON | 2026-05-11..10-28 | 2026-12-04 | agents, contributors | yes |
| MetaHarness posture | `.harness/` | MCP policy, hand-authored manifest with file hashes, Darwin lineage JSON from nightly runs | 6 files | 2026-06-16 | 2026-12-07 | agents | yes |
| Nightly research ledger | `docs/dream-cycle/LEDGER.md` | durable memory of the "Dream Cycle" cloud routine: one row per night, verdict, fate of earlier nights | 307 lines | 2026-08-13 | 2026-12-07 | the routine itself | yes, with gaps |
| Dream reports | `docs/dream-cycle/` (75), `docs/dream-cycles/` (10) | nightly SOTA gists | 85 files | 2026-06 | 2026-12 | routine | yes; two directory names |
| Audits | `docs/reviews/intelligence-system-audit-2026-05-29.md`, `docs/QUALITY-SWEEP.md`, `docs/validation/` (29) | one-off claim audits and receipts | — | 2026-05..10 | once each | agents | one-shot |
| v3 plans | `v3/implementation/planning/*`, `swarm-plans/*`, `v3-migration/CAPABILITY-GAP-ANALYSIS.md` | master plan, swarm plan, v2→v3 gap checklist | 20 files | 2026-01-04 | 2026-01-05/07 | agent checkpoints | frozen |
| Deferred list | `.github/supply-chain/follow-ups.md` | "issues that … require work beyond a single PR" | 5.1 KB | 2026-05-19 | 2026-05-19 | agent | no; lists #2047 as "HIGH, open" (closed 2026-07-09) |
| Changelog | `CHANGELOG.md` | Keep-a-Changelog | 1,068 lines | 2025 | 2026-11-27 | agents | stopped at 3.71.0 (2026-11-01); later versions only in GitHub releases |
| CI | `.github/workflows/` | 46 workflows; `v3-ci.yml` 2,930 lines, 57 jobs, most named after an issue or ADR | — | 2025-06 | 2026-11-20 | agents | yes (59 fix commits touched v3-ci.yml since 2026-01) |
| Code owners | `.github/CODEOWNERS` | `* @ruvnet` plus explicit security paths | 33 lines | 2026-05 | — | agent | yes |
| Issue template | `.github/ISSUE_TEMPLATE/rollback-incident.md` | v2-era rollback template; the only template | 2.9 KB | 2025 | — | agent | no; 25 empty "Rollback Incident: [Brief Description]" issues filed from it by drive-by accounts |
| Labels | 60 labels incl. `dream-cycle` (169 issues), `verification` (95), `already-fixed` (129), `needs-merge` (30), `severity:high/medium` | triage | — | — | — | maintainer + bots | yes |
| Scheduled agents (outside repo) | "Ruflo Nightly Dream Cycle" (`trig_01HpEq…`, "runs 06:00 UTC daily"), a "12-hour verification agent", "daily security scan" PRs | research proposals, verification issues, security fixes | — | 2026-05 | ongoing | cloud Claude routines | yes; not in `.github/workflows` |

## How work flows
Sizing and hand-out. There is no backlog file or project board in use (issues show a `status: Backlog` field from GitHub's issue fields, no milestones seen). Work enters four ways:
1. The maintainer's interactive Claude Code sessions, which open PRs under `ruvnet` and merge them; PR bodies and comments end with "_Generated by Claude Code_" (e.g. https://github.com/ruvnet/ruflo/pull/5281).
2. Scheduled cloud agents: the nightly Dream Cycle (one research issue plus, since 2026-08-14, one "evaluated" fix PR per night; 175 PRs titled `dream(…)`, 71 merged, 30 open by search), a 12-hour verification agent that opens `[verification] HIGH/MEDIUM` issues (95 labelled), and daily security-scan PRs (13 "daily scan" PRs).
3. Community issue reports, many of them careful doc-versus-install audits (e.g. https://github.com/ruvnet/ruflo/issues/5288, #5161, #5155-#5160 by one contributor on 2026-11-27).
4. Community PRs, often re-landed by the maintainer's agent in an "integrate"/"sweep" PR that folds several contributions (e.g. `89a00242b` "integrate: dream-cycle memory/neural fixes (#4660, #4973, …)", `810b13dcd` "tracker-sweep 2026-07-26 — 9 bugs", PR #5265 "folds #5264"; 659 PRs are closed unmerged).

Large audits are cut into numbered sub-items, one PR each: #1791 "8 CLI gaps" became `#1791.1` … `#1791.8`, seven fix commits on one day (`3ed34fe06`, `7ebdaf580`, `48da302b3`, `0377945c9`, `3eb6b4d65`, `93b97548e`, `b51b804fa`, all 2026-05-06). The quality sweep split work into "territories T1-T10" (`docs/QUALITY-SWEEP.md`). Autonomous loops number their iterations: 131 commits tagged `(iter N)`, iter 1 to iter 139, on 2026-06-16/17 (MetaHarness integration).

Parallel writers: `CLAUDE.md` lines 64-82 "Never allow two writers in one worktree. Give every writing agent an isolated worktree and explicit file ownership … Only the integration owner edits shared manifests and lockfiles". `AGENTS.md` lines 52-75 repeat this for Codex, with leases. A PR comment shows two sessions coordinating on one branch: "Heads-up to whichever session is driving this branch: I rebased it … Please don't force-push over it" (https://github.com/ruvnet/ruflo/pull/3169, 2026-09-05).

Review and merge. In 40 recent merged PRs (#5238-#5313) there are zero GitHub reviews and every one was merged by `ruvnet` (API `pulls/N/reviews`, `merged_by`). Review happens as agent-written PR comments: an "Independent adversarial critique (fresh-context subagent, no prior context of this PR)" posts a verdict such as "CONFIRMED-WITH-CAVEATS" (#5281). CODEOWNERS assigns everything to `@ruvnet`. The gate that matters is CI: `v3-ci.yml` has 57 jobs; releases go through `stable-npm-release.yml` with SLSA provenance (ADR-545, "from 3.79.0"), and `CLAUDE.md` says publishing is "a separately authorized step".

### Unit of work 1: nightly agent fix, HNSW filtered search (2026-12-07)
- Intent: the Dream Cycle routine picks a "deep" area by rotation (security / intelligence / memory / swarm / performance) and files issue #5280 "[Dream Cycle 2026-12-07] intelligence: HNSWIndex.searchWithFilters() under-fills …" (labels dream-cycle, research).
- Plan and evidence: PR https://github.com/ruvnet/ruflo/pull/5281 has a fixed 13-section body: "1. Hypothesis … Frozen before evaluation", "3. Evaluation Receipt" (stash-isolated baseline: 4/6 new tests fail, candidate 6/6), "4. Baseline Comparison" (751/752 → 757/758), "5. Darwin Lineage" (`.harness/darwin-lineage-2026-12-07.json`, winning parameters "not applied"), "7. Reward Hack Check", "9. Regression Analysis", "10. ADR — None created … does not meet the ADR bar", "13. Witness" (sha256 stamp of the gist plus parent commit).
- Review: four agent comments: CI caught a missing package version bump (fixed in `3f3d4f6`); an adversarial critique subagent reproduced the numbers and found a new pre-existing defect (negative `k` unvalidated) "flagged as a small, separate follow-up"; a lockfile fix; a note that one check "will stay red until @claude-flow/memory@3.4.3 is published … Human action needed".
- Merge: by `ruvnet` 2026-12-07T11:54Z, about four hours after the comments; commit `0a15bd397`; the night's row was appended to `docs/dream-cycle/LEDGER.md`.
- Follow-up: no issue was opened for the negative-`k` defect (search for it after 2026-12-06 returns 0); it lives only in the PR comment and gist. Inferred: deferred items found by critique depend on a later night re-reading the ledger.

### Unit of work 2: external doc audit to doc fix (2026-12-07)
- https://github.com/ruvnet/ruflo/issues/5288 (contributor `marcellogentile`): a section-by-section check of `docs/USERGUIDE.md` against a clean `npm install -g ruflo@3.80.12`; five classes of documented-but-absent things in a table "documented | measured at 3.80.12" (env vars with "0 references in the install", four `npx ruflo` commands that print "Unknown command", a feature section for a helper `init` does not install).
- PR https://github.com/ruvnet/ruflo/pull/5292 by `ruvnet` opened 14:53Z, merged 15:15Z (+62/−95): each item "re-checked against origin/main (3.84.2 source) before editing", with "Found:" and "Changed:" per item; it found that the code disagrees with itself on flag-versus-env precedence and dropped the documented precedence line.
- This is the commonest kind of recent outside report: titles in the newest 300 items include #5155, #5160, #5161, #5167, #5196, #5202, #5219, #5223, #5246, all "skill/init teaches a command or API that does not exist".

## Findings by problem

### P1 Cannot tell what is done
What they do: several partial status surfaces, each generated or refreshed at one moment: `docs/STATUS.md` ("Status — what currently works", capability counts, test baseline); `verification/inventory.json` from `scripts/inventory-capabilities.mjs`; signed witness manifests saying how many registered fixes are present; ADR status lines; the mod-system decision→shipped→tests index; GitHub release notes with "before/after graphics" (`docs(release): 3.85.0 before/after graphics`, #5298); a product feature, the "ruflo console" / Mission Control, for users.
Evidence of the problem: the surfaces disagree and age. MCP tool count: `docs/STATUS.md` says 323 (2026-05-25), `verification/inventory.json` 305 (2026-05-12, generated on Windows, backslash paths), `verification/mcp-tool-baseline.json` 285 (2026-05-11), `SKILL.md` "314+"; a rough `git grep "name: '…'"` over `v3/@claude-flow/cli/src/mcp-tools/*.ts` at HEAD finds 436 distinct names (my rough measure, not authoritative). `CLAUDE.md` line 370 says "26 Commands, 140+ Subcommands" while `docs/STATUS.md` says 45 top-level commands and its header says "do not copy stale version or capability counts into agent guidance" (`CLAUDE.md` lines 3-5). README plugin count ("All 48 plugins") does match the 48 `plugins/*/.claude-plugin/plugin.json` at HEAD.
Cost: each status surface is rewritten by a one-off sweep (STATUS updated in the 2026-05-25 quality sweep, `3b0dc837a`) and then left.
Where it breaks: nothing regenerates `STATUS.md`, `inventory.json` or `results.md`; they were last written 2026-05.
Visible in repo: yes (counts above).

### P2 A fix keeps coming back
What they do: (a) a regression smoke job per incident, named after the issue: `v3-ci.yml` jobs such as `witness-marker-drift-smoke` ("Regression guard for ruvnet/ruflo#2021"), `witness-verify-precondition-smoke` (#1880), `no-cli-optdep-bloat-2561.yml`, `no-phantom-agentic-flow-subpath.yml` (#2578); 404 test or smoke files have an issue number in their name (`git ls-tree … | grep -E '[-_](issue-?)?[0-9]{4}[-_.]' | grep -iE 'test|spec|smoke'`). (b) The witness layer (`verification/README.md`): "Every documented fix in ruflo gets attested by a SHA-256 + marker substring + Ed25519 signature … A regression that deletes the load-bearing line of a fix flips its markerVerified to false." It exists because "Three regressions filed on 2026-05-08 (#1859, #1862, #1867) all passed unit tests on the broken commits but broke for users on first install." (c) A "CI test ratchet" that fails when a passing test starts failing (PR #3169 comment, 2026-09-05).
Evidence of the problem: partial fixes recur by sibling: #5202 "Three more `init`-installed skills still import `createAgentDBAdapter` … the same defect #5161 fixed in the other three"; `CHANGELOG.md` [Unreleased]: "`pre-bash` fails closed on Windows again (#5166)"; `d7fcaf3b2` "ruflo-mods: load again". Fix commits concentrate in the largest files: since 2026-01, fix commits touched `mcp-tools/hooks-tools.ts` 71 times (6,015 lines), `memory/memory-bridge.ts` 69 (4,606), `memory/memory-initializer.ts` 64 (4,583) (`git log --no-merges -i -E --grep='^fix' --name-only`). Inferred: the "Keep files under 500 lines" rule (`CLAUDE.md` line 47) is not met (377 of 1,324 non-test `.ts` files under `v3/` exceed 500 lines; 21 exceed 2,000), and the hot spots are the giant files.
Cost: the witness layer itself produced its own recurring failure: the external 12-hour verification agent ran in a source-only checkout, saw ~95 `dist/` files "missing" and commented on #2047 twice a day from 2026-05-19 until it was closed 2026-07-09 (51 comments; "This is the 14th+ occurrence", 2026-05-24). The committed manifests at HEAD record `"totalFixes":117,"verified":18,"missing":99` for all three OSes because the last regen (`b37939f3d`, 2026-10-22) ran in an unbuilt worktree; the commit body reverted only the history files: "My prior regen ran in a source-only worktree (no pnpm build), so it recorded ~99 dist-dependent fixes as 'missing'".
Where it breaks: marker substrings check presence, not behaviour; the stable release workflow (`stable-npm-release.yml`) does not run witness verification (grep finds no "witness" in it); the `publish` job that does depend on `witness-verify` in `v3-ci.yml` runs only on the `v3` branch and is named "Publish to npm (alpha)", a train that ended.

### P3 Deferred things vanish
What they do: (a) `.github/supply-chain/follow-ups.md`, one triage pass on 2026-05-19, never edited again; (b) deferrals inside sweep docs ("T6 (deferred to 3.12.0)", `docs/QUALITY-SWEEP.md`); (c) the Dream Cycle ledger, which since v2 records each night's verdict and re-checks earlier nights' fates; later rows cite deferred items being picked up: "Deferred 2026-10-30 (scored 4.60/5) … picked up tonight" (row 2026-11-25) and "closes a 3rd-time-deferred dead-code finding"; the Raft log-matching gap noted 2026-11-10 and 2026-11-25 was fixed by #5249 on 2026-12-04.
Evidence of the problem: the ledger's own backfill: the v1 routine "filed 80 nightly research issues … 4 shipped (5%), 1 rejected, 75 (94%) never touched, some over 2.5 months stale" (`docs/dream-cycle/LEDGER.md` lines 9-15). 79 of 169 `dream-cycle` issues are open today. Meta issue https://github.com/ruvnet/ruflo/issues/2324 ("ADR-147 collision across 6 open PRs + 0 merges in 14 nights", 2026-06-08) is still open with 0 comments though `5f8111246` (2026-07-30) consolidated the problem it tracks. `follow-ups.md` still calls #2047 "HIGH, open". The critique-found defect in unit of work 1 got no issue.
Cost: the ledger itself needs "Recovery note" and "Note" paragraphs: "rows for 2026-08-14 through 2026-08-18 were never appended live … the ledger-append step itself has now silently failed for 5 consecutive nights with no alerting"; later notes record rows that exist only on unmerged `dream/*` branches.
Where it breaks: a ledger on `main` only gets rows when a night's PR merges or a later night backfills; with 30 dream PRs open, the durable memory lags.

### P4 The instructions keep growing
What they do: periodic hand edits that correct claims (`08b362375` 2026-05-29 "honest perf numbers"; `b9010cb22` 2026-07-26 "drop unverified Flash Attention speedup claim from CLAUDE.md"). There is no size limit and no splitting of `CLAUDE.md`; behavioural rules at the top are short (8 bullets), and the bulk is reference material.
Evidence: `CLAUDE.md` line counts (table in "Instruction files in detail"): 45-499 lines in 2025-06, a 1,185-line peak on 2025-07-31, cut to 206-352 lines in 2025-08/09, reset to 44 then 693 at the v3 start (2026-01-04), 1,033 by 2026-02-07, then monotone growth to 1,562 (2026-11-19). Since 2026-04 every change but two added lines. Sections added since 2026-06: "MetaHarness Integration (ADR-150)" (`025f3d358`, "make ADR-150 discoverable (iter 22)"), "Gateway-Delegated Development" (2026-07), SLSA publishing rules (`ad343eb14`). The "Publishing Rules" section is a scar list where most bullets cite an incident ("the #3411 mcp disclosure", "published tarballs have leaked .claude-flow/ daemon logs").
The product's own answer to this problem is a package: `v3/@claude-flow/guidance` "takes … CLAUDE.md and CLAUDE.local.md and turns them into a structured control plane that compiles rules, enforces them through gates" (`v3/@claude-flow/guidance/README.md`). Author says this lets "agents operate for days". Repository backing for its own use: the repo's hooks (`.claude/helpers/hook-handler.cjs`) contain 0 occurrences of "guidance"; Inferred: the repository does not use its guidance compiler on its own 1,562-line `CLAUDE.md`.
Cost: 72.5 KB loaded per session; contradictory copies (`CLAUDE.local.md` still states retracted multipliers).
Visible: yes, the file grew 50% since 2026-02 and the 2025 history shows two large cuts and regrowth.

### P5 Cannot tell which part a change belongs to
What they do: `CLAUDE.md` "Key Packages" table and DDD rule ("Follow Domain-Driven Design with bounded contexts"); ADRs carry a `Scope:` line naming files (e.g. ADR-480); area labels (`memory`, `swarm`, `security`, `intelligence`, `plugins`); the nightly routine rotates by area and records "Reachability correction" when a fixed package is not on the shipped path ("`@claude-flow/swarm` is not a dependency of `@claude-flow/cli` … doesn't change the shipped CLI train's behavior today", LEDGER row 2026-11-25).
Evidence of the problem: fixes land in code that no shipped path reaches: PR #5281 "Zero in-repo callers of searchWithFilters today … this PR changes no shipped runtime behavior"; the LEDGER lists the same caveat for the 2026-11-25 and 2026-12-05 fixes. `CLAUDE.md` "Publishing Rules": "A source change in one of those does NOT ship with the train — the release silently carries the last published copy of that package". Helpers exist in two places (repo `.claude/helpers` versus shipped `v3/@claude-flow/cli/.claude/helpers`), which #5292 used to explain why a documented feature is not installed.
Where it breaks: the boundary that matters to users (what ships) is encoded in a script list (`INTERNAL_RUNTIME_PACKAGES` in `scripts/stage-internal-runtime-bundles.mjs`) and CI audits (`audit-leaf-package-publish.mjs`), not in the module layout.

### P6 Decisions do not persist
What they do: ADRs, many of them, plus a plugin (`plugins/ruflo-adr`) and a console page (ADR-480) for managing ADRs in user projects. A link and numbering checker `scripts/check-adr-links.mjs` (2026-10-04, `a95999841`).
Evidence of the problem: numbering collides. Ten numbers have two or more files in `v3/docs/adr` (085, 086, 087, 088, 147, 164, 322 ×5 by design, 402, 430, 454). The consolidation commit `5f8111246` (2026-07-30): "each night's run guessed ADR numbers against a stale view of main and collided repeatedly — ADR-147 alone was independently claimed by 4 different proposals … 43 ADR proposals renumbered sequentially into ADR-334 through ADR-376 … All ADRs land as Proposed". After that, four open dream issues still cite "(ADR-381)" for different topics (#2902, #2932, #2938, #2943), and July items cite ADR-167 for at least three different things (#2527, #2537, #2543). Status distribution by grep of `Status:` lines: 170 accepted, 112 proposed, 33 implemented, 21 "✅". The checker covers only 4xx files, allows one duplicate (430) while 454 is also duplicated, is listed in `scripts/ci-test-excluded.txt`, and ADR-480 says "nothing depends on scripts/check-adr-links.mjs". ADR-480 also records that the repo's own ADR plugin cannot parse most of the repo's ADRs: "Its parser accepts … `**Status**:`-style lines, but not the plain `Status:` / `Date:` lines that most of ruflo's own ADRs use, so those parse as Unknown".
What works: the 2026-05-29 audit's corrections did persist in `CLAUDE.md` and `v3/CLAUDE.md` (the "Performance Targets" tables now say "150x-12,500x NOT reproduced"), and PR bodies cite ADRs as authority ("per CLAUDE.md's publishing section", #5281).

### P7 The product drifts from the intent
What they do: audits that grade claimed capabilities against measured behaviour. `docs/reviews/intelligence-system-audit-2026-05-29.md`: "6 parallel auditors ran real measurements against the built dist exports … Every claim is graded by evidence", with a matrix "CONFIRMED-REAL / PARTIAL / …"; findings: "HNSW 150x–12,500x measured 1.48× peak; Flash Attention 2.49–7.47× is fabricated with Math.random() at runtime" (`attention-coordinator.ts:972`). At HEAD the code reads `this.performanceStats.flashSpeedup = 0; // 0 = unmeasured (no fabrication)` (`v3/@claude-flow/swarm/src/attention-coordinator.ts` line 1021). Skills got "Shipped vs. aspirational" banners (`.claude/skills/verification-quality/SKILL.md` lines 4, 20, 85, 91: "Design notes, not shipped … do not run the examples below"). Code was also changed to match documented usage (`810b13dcd`: "ruflo hooks post-task accepts --task/-t … flags matching CLAUDE.md-documented usage").
Evidence that intent drift persists: the retracted numbers still ship in CLI text: `v3/@claude-flow/cli/src/commands/hooks.ts:5678` "⚡ Flash Attention (2.49x-7.47x speedup)", `neural.ts:27` flag help "Enable Flash Attention (2.49x-7.47x speedup)", `embeddings.ts:1309`, `agent.ts:67`. 219 files at HEAD still contain "150x" or "12,500x" (`git grep -l -E '150x|12,?500x' HEAD | wc -l`), 93 under `v3/@claude-flow`. The owner's high-level intent is mostly expressed as ADRs (many "Proposed" research ideas from the nightly bot) and README marketing; there is no single wishes document.

### P8 Documents drift from the code
What they do: ratchets. `verification/skill-cli-command-baseline.json` ("Monotone-decreasing baseline of shipped SKILL.md files that tell agents to run a ruflo CLI command or subcommand the CLI does not register … NEVER add entries to hide a new reference") fell 25 → 15 → 14 → 12 (2026-10-28 to 2026-12-04); `skill-mcp-tool-baseline.json` fell 48 → 46 → 39 → 35 (2026-10-13 to 2026-11-28); `mcp-tool-baseline.json` and `cli-mcp-tool-baseline.json` (ADR-112) hold 0. CI jobs `init-scaffold-references-smoke`, `tool-descriptions-audit`, `hook-command-audit`. These tests were contributed by an outside contributor (`44675e8fd`, `20b9451f8`, Muhammad Zubair).
Evidence of the problem (checked myself): `docs/STATUS.md` points to `/verification.md` (missing at HEAD) and is a 3.10.2 snapshot; `verification/results.md` (2026-05-06) reports against `verification.md.json`, which does not exist at HEAD; `verification/README.md` says each OS manifest is "signed by Linux/macOS/Windows CI runner", but the three committed manifests carry issuedAt 03:45:25.148Z, .187Z and .225Z on branch `fix/4366-project-slug-witness` from one commit (`b37939f3d`), i.e. one local run; `v3/docs/adr/README.md` says all ADRs are in `v3/implementation/adrs/` while 303 numbers live in `v3/docs/adr`; `status-badges.yml` listens for "🎯 Truth Scoring Pipeline", deleted 2025-11-26 (`0fc8e186e`); `.githooks/pre-commit` targets a file that does not exist; `CHANGELOG.md` stops at 3.71.0. Outside users find the rest: #5288 and the skill-command reports listed in "How work flows".
Cost: an outside audit stream is effectively the drift detector; each report costs one agent PR.

### P9 Work is badly sized or handed out
What they do: numbered sub-items (#1791.1-.8), territories (T1-T10), worktree-per-writer and integration-owner rules (`CLAUDE.md` lines 64-82), lease rules for repository harnesses (`AGENTS.md`), "Never continuously check status after spawning a swarm — wait for results" (`CLAUDE.md` line 14); nightly routine limited to one change per night ("to keep that night's patch … to one conceptual change", LEDGER 2026-11-25).
Evidence of the problem: the REJECT review of a nightly PR under the maintainer's account (human or generated is not determinable, see "What the human reads") asked to "Split the CI/workflow change from the MMR implementation" because "The PR bundles an unrelated Dream backlog workflow with the ranking change" (review on https://github.com/ruvnet/ruflo/pull/3169, 2026-09-04); auto-checkpoint commits make work units unreadable in history (4,836 of 10,761 commits are checkpoints, e.g. `9354acd65` "🔖 Task checkpoint: {{user_prompt}}", an unfilled template); 2,326 commits in 2025-08 of which 1,930 are checkpoints. Releases are cut several times a day (3.84.0, 3.84.1, 3.84.2, 3.84.3 and 3.85.0 all on 2026-12-07, per PR titles #5272-#5297).

### P10 Cannot trust the output
What they do: layered gates, most of them automated: 57-job `v3-ci.yml` with per-incident smoke tests; the witness manifests; ratchet baselines; CODEOWNERS for workflows, lockfiles, `verification/` and audit scripts ("This is the human-review layer of the supply-chain defence", `.github/CODEOWNERS`); SLSA provenance on publish; a signed `helpers.manifest.json` ("CI only verifies it, so the signing key never reaches CI", `CLAUDE.md`); hard invariants that agents must not publish, merge or push without authorization ("Do not commit, push, merge, release, or remove worktrees unless authorized", `AGENTS.md`); in agent PRs, a frozen hypothesis, stash-isolated baseline, "Reward Hack Check" section, and a fresh-context adversarial critic subagent.
Evidence and limits: the witness signature is "self-attested" with `"seedDerivation": "sha256(gitCommit + ':ruflo-witness/v1')"` (`verification/linux/manifest.md.json`); the README says "Anyone with the same git commit can re-derive the public key". Inferred: anyone can also derive the signing key from public data, so the signature shows integrity of a file, not who produced it; the marker check is the real content. `.harness/README.md` says the MetaHarness witness is "NOT YET CREATED" and "genuinely optional". The 2026-05-29 audit found a metric "fabricated with Math.random()" that had shipped as telemetry, i.e. earlier output had been trusted without measurement. The critic subagent and the PR author are the same system under the same account; Inferred: the "independent" critique is independent in context, not in model or incentive.

### P11 Overwhelm over time
Evidence: 291 open PRs (90 drafts) and 312 open issues (search API). The nightly routine's own record: v1 had "0 merges in 14 nights"; the LEDGER notes "the pre-09-14 backlog (#3086 through #3302, ~18 PRs) was fully cleared by human review on 2026-09-14" and "a second bulk human-review pass landed 2026-09-26": the human processes agent output in batches days or weeks later. The 12-hour verification agent posted 51 comments on a single false-positive issue over seven weeks. `label:already-fixed` has 129 issues: reports of things already fixed, Inferred to reflect users running stale versions during daily releases. Releases per month reached 119 in 2026-10.
What they do: consolidation commits (`5f8111246` closing 49 PRs in one), integration sweeps, a durable ledger that "bias[es] toward attempting a real Flywheel evaluation … over another docs-only proposal when the merge rate over the trailing 14 nights is 0" (LEDGER lines 12-15), and the v2 change from "issue only" to "evaluated PR" per night.
Cost: the human's attention goes to merging (all 40 sampled merges by `ruvnet`), not to reading diffs (0 formal reviews in the sample).

### P12 Document sprawl
Evidence: 2,323 Markdown files at HEAD; Markdown files added per month peaked at 1,132 (2025-07), 1,195 (2025-08), 1,079 (2026-01) (`git log --diff-filter=A --name-only`); `CLAUDE.md` line 12 "NEVER proactively create documentation files (*.md) or README files unless explicitly requested" coexists with 293 new `.md` files in 2026-10. ADRs in at least five places (`v3/docs/adr`, `v3/implementation/adrs`, `v3/@claude-flow/guidance/docs/adrs`, `ruflo/docs/adr`, plugin `docs/adrs`); `docs/dream-cycle/` and `docs/dream-cycles/` side by side; four status-like files (`docs/STATUS.md`, `verification/results.md`, `verification/CAPABILITIES.md`, `INDEX-mod-system.md`); `docs/USERGUIDE.md` 7,795 lines; 236 duplicate Markdown blobs (same content at two paths, mostly repo `.claude/` versus shipped template copies).
What they do: occasional mass deletion: `5f0c8455c` (2026-05-10) removed `archive/` (6,446 files, ~127 MB) "to shrink marketplace clone footprint" after a user report (#1882); 2025-07..09 deletions of 787-1,040 `.md` files a month; 1,205 `.md` deleted in 2026-05.

### Other: Automation noise and agent-run commit history
Auto-checkpoint hooks wrote 4,836 commits (45% of all), including template-unfilled subjects ("{{user_prompt}}") and edits to `CLAUDE.md` itself (`9ab945045` "🔖 Checkpoint: Edit /workspaces/claude-code-flow/CLAUDE.md"). The 12-hour verification agent repeated the same finding twice a day. 25 empty rollback-template issues. Inferred: the cost is that `git log` and issue lists stop being readable as a record of intent, which is why later practices moved the record into PR bodies and ledgers.

No evidence found for: none of P1-P12 lacked evidence.

## Intent and status: the hypothesis
Partly present, in several short-lived forms, none of them continuous:
1. v3 start (2026-01-04..07): `v3/implementation/v3-migration/CAPABILITY-GAP-ANALYSIS.md` (308 lines) lists V2 features as ✅ implemented / ❌ missing with V3 locations and "~97% complete". Written by checkpoint commits over four days, never updated after 2026-01-07.
2. Claims audit (2026-05-29): `docs/reviews/intelligence-system-audit-2026-05-29.md` turns README/CLAUDE.md claims into a graded matrix (CONFIRMED-REAL / PARTIAL / unsubstantiated / fabricated) by measurement; its outcomes were written back into `CLAUDE.md` "Performance Targets" ("Source of truth: …audit…"). One-shot; the CLI strings and 219 files with the old multipliers were not swept.
3. Fix register (2026-05-09 onward): `verification/witness-fixes.json` is a list of "documented fixes" each with a marker the code must contain; the manifests are the checklist ("verified: N/N"). Kept alive by CI jobs; the committed snapshot currently reads 18/117 because of an unbuilt regen.
4. Decision→shipped matrix (2026-10-04..23): `v3/docs/adr/INDEX-mod-system.md` ("Checked 2026-10-05 against main at 6c7b6e889 … 'Shipped in' is the version the ADR's own status line names, confirmed against the version in the plugin's plugin.json"), and ADR-451 §8 "Implementation status (checked 2026-10-05 against origin/main)" with per-item "shipped yes/no", evidence, and explicit "not verified" or "not run" notes ("the section 3 A/B … was not run, so the item is shipped but its stop rule is unevaluated"). This is the closest match to the hypothesis: decision, investigation of where the product does or does not fit, a table showing where things stand. It was maintained for about three weeks and stopped while ADRs 454-546 were added.
5. Ratchets (2026-10 onward): per-skill lists of commands and tools the docs name but the product lacks, with counts that may only fall. This one is maintained and falling.
6. The Dream LEDGER: a running table of proposals and their fates (shipped, rejected, stale). It measures follow-through rather than product fit.
How well it worked: the ratchets and witness markers (mechanised, in CI) persisted; the hand-maintained matrices (gap analysis, STATUS, mod index, ADR-451 §8) each stopped within days to weeks. Inferred: in this repository a check survives only when a CI job fails without it.

## Instruction files in detail
`CLAUDE.md` size over time (line counts at commits that touched it; `git show <c>:CLAUDE.md | wc -l`):
| Date | Commit | Lines | Note |
|---|---|---|---|
| 2025-06-10 | `cff0cbd99` | 499 | first |
| 2025-06-10 | `71e0f9f03` | 45 | "updates" |
| 2025-07-12 | `e1e695eab` | 794 | |
| 2025-07-17 | `5cc30a9fe` | 174 | release alpha-61 |
| 2025-07-31 | `e9d1101d1` | 1,185 | release alpha-80 |
| 2025-08-05 | `9354acd65` | 206 | via auto-checkpoint |
| 2025-09-18 | `d09557b25` | 352 | "SPARC Development Environment", "GOLDEN RULE: 1 MESSAGE = ALL RELATED OPERATIONS" |
| 2026-01-04 | `1b6a1971f` / `47d6dd899` | 44 / 693 | v3 start |
| 2026-02-02 | `85102f5f4` → `704ed96f3` | 105 → 775 | checkpoints |
| 2026-02-07 | `ec23b8ea6` | 1,033 | checkpoint |
| 2026-04-06 | `5b3169171` | 1,094 | "memory bridge MCP tools and accurate stats" |
| 2026-06-16 | `025f3d358` | 1,253 | MetaHarness section (iter 22) |
| 2026-07-30 | `b52f54beb` | 1,493 | gateway delegation |
| 2026-09-28 | `643f415db` | 1,550 | |
| 2026-11-19 | `ad343eb14` | 1,562 | SLSA provenance (HEAD) |

`AGENTS.md`: created 2026-02-07 by checkpoint commits, 298 → 634 lines the same day; 707 lines since 2026-07-29.
Structure of root `CLAUDE.md` at HEAD (headings): Behavioral Rules (8 bullets) → Capability Brain loop ("recall → inspect → route → plan → execute → test → validate → benchmark → optimize → receipt → handoff → separately authorized publish") → File Organization → Project Architecture (500-line rule, DDD, TDD London School) → Concurrent Automated Development → Swarm Orchestration / 3-tier model routing → Anti-Drift swarm defaults ("ALWAYS use hierarchical topology … maxAgents at 6-8") → Dual-Mode Claude+Codex (≈150 lines) → CLI reference → headless `claude -p` → 60+ agent types → Agent Teams → hooks and 12 workers → intelligence system → performance targets → env vars → doctor → npm publishing (≈280 lines) → plugin registry on IPFS/Pinata → MetaHarness (ADR-150) → optional plugins → gateway delegation.
Layering: root `CLAUDE.md` plus `CLAUDE.local.md` (committed, stale) plus `v3/CLAUDE.md` ("Root CLAUDE.md rules apply here") plus package files; `AGENTS.md` for Codex repeats much of the same in a louder style ("⛔ DON'T STOP AFTER CALLING CLAUDE-FLOW"). `.claude/settings.json` adds `customInstructions` ("Use concurrent execution for all operations … 15-agent swarm coordination") and `skillListingBudgetFraction: 0.06`.
Kept small? No. The only reductions came from v1/v2 rewrites (2025-08, 2026-01), not from moving content out. Part of the length is because `CLAUDE.md` is also product documentation (the `init` template the product writes into user projects descends from it; the cli package's own `CLAUDE.md` is 731 lines). Moved out: none found; reference material (CLI tables, agent lists) stays inline and goes stale (e.g. "V3 CLI Commands (26 Commands, 140+ Subcommands)").

## What the human reads and what is trusted
- Read: by inference from merge timing and comments, the maintainer reads PR titles, CI status and agent summaries; formal reviews are absent in the 40-PR sample, but at least one detailed REJECT review exists under the maintainer's account ("Dream exact-head review — REJECT … Required remediation: 1. Split … 2. Restore all required exact-head workflows … 3. Freeze a representative corpus", https://github.com/ruvnet/ruflo/pull/3169, 2026-09-04). Whether that review was typed by the human or generated is not determinable; its style matches the agent's.
- Trusted: CI (57 jobs), witness markers, ratchets, adversarial critic subagents, and agent-written PR bodies with "receipts". The LEDGER notes merges happening in bulk human-review passes (2026-09-14, 2026-09-26).
- Reserved for the human: publishing and secrets ("This does not publish the package; that remains a separate, explicitly authorized step per CLAUDE.md", #5281 comment), CODEOWNERS paths, creation of signing secrets (`.harness/README.md`: "requires explicit user authorization").
- Outside reviewers do the reading the maintainer does not: community contributors audit docs against installs (#5288, #5161), add CI tests for doc drift (`44675e8fd`), and report security gaps (#5166, #5176).

## How practices changed over time
- 2025-06-02: repo starts; `CLAUDE.md` 499 lines.
- 2025-07-08..30: hook safety system; GitHub checkpoint system ("🔖 Task checkpoint: Initialize GitHub checkpoint system", `443413b13`, 2025-07-30); `.claude/checkpoints/*.json` written per edit.
- 2025-08: 1,930 checkpoint commits; `truth-scoring.yml` (667 lines) and `verification-pipeline.yml` added via checkpoints (`0e9afd7bb`, `8f5852d18`, 2025-08-12).
- 2025-09-06..18: big clean-ups ("Clean up repository: remove unnecessary files, analysis reports", `cacab5df0`); `CLAUDE.md` down to 258-352 lines.
- 2025-11-26: truth-scoring workflow removed as "non-critical", "failing at setup" (`0fc8e186e`).
- 2026-01-04: v3 rewrite; plans, ADR-001.. in `v3/implementation/adrs`; checkpoint commits resume (2,013 in 2026-01).
- 2026-02-01..11: `@claude-flow/guidance` package (`fab6d72ff`); `AGENTS.md` for Codex; last auto-checkpoint commit 2026-02-11.
- 2026-04: ADRs move to `v3/docs/adr` (first 4 added).
- 2026-05-03: `docs/STATUS.md`. 2026-05-06: #1791 sub-item decomposition. 2026-05-09: witness verification system and per-OS folders (`9817695a6`, `b4a60e037`). 2026-05-10: `archive/` removed. 2026-05-10 onward: external 12-hour verification agent files `[verification]` issues. 2026-05-11/12: ADR-112 tool baselines; the verification-quality skill gets a "Shipped vs. aspirational" banner (`a03f6f6ed`). 2026-05-19: `follow-ups.md`. 2026-05-23: alpha train ends, stable semver. 2026-05-25: quality sweep; Dream Cycle v1 starts (first issue #2149, 2026-05-26). 2026-05-29: intelligence claims audit.
- 2026-06-16/17: 139-iteration MetaHarness loop; `.harness/`.
- 2026-07-30: 49 stale dream PRs consolidated, ADR-334..376 renumbered.
- 2026-08-13/14: Dream Cycle v2 with `LEDGER.md` and an evaluated PR per night.
- 2026-10-04..23: mod-system ADR index and ADR-451 status table maintained; ADR link checker.
- 2026-10-13..28: skill ratchet baselines added by a contributor; witness regen "from a full build (117/117)" in each release commit (2026-10-10..14).
- 2026-11-01: last `CHANGELOG.md` version entry (3.71.0); release notes move to GitHub releases with graphics.
- 2026-11-19: CI-only publishing with SLSA provenance (ADR-545).
- 2026-12-08: HEAD 3.85.1.

## Tried and abandoned
- Auto-checkpoint commits on every edit. Introduced 2025-07-30 (`443413b13`); paused after 2025-09; re-introduced 2026-01-04 ("checkpoint: Testing V3 checkpoint system setup", `47d6dd899`); last 2026-02-11 (`2175d9849`). No commit announces the stop. Replaced by PR-based work with receipts. Inferred reason: unreadable history and mass churn (4,836 commits).
- Truth-scoring CI pipeline. Added 2025-08-12, removed 2025-11-26: "Removed .github/workflows/truth-scoring.yml (6 jobs, failing at setup) … Workflow was not critical for PR validation" (`0fc8e186e`). The skill that describes truth scoring now says "There is no truth-scoring … command" (`.claude/skills/verification-quality/SKILL.md` line 85). `status-badges.yml` still listens for it.
- Hand-maintained status pages: `docs/STATUS.md` (2026-05-03, last 2026-05-25), `verification/results.md` (2026-05-06), `CAPABILITIES.md` performance history (`verification/linux/performance.jsonl` and `windows/performance.jsonl` are 0 bytes; macOS has 3 lines from 2026-05-09). Not replaced; GitHub release notes became the de facto status.
- v3 master plan and gap analysis (2026-01-04..07), frozen; replaced by ADRs.
- Dream Cycle v1 (2026-05-25..08-13): research issues and proposal PRs without follow-through, 94% untouched; replaced by v2 with ledger and evaluated fixes (`docs/dream-cycle/LEDGER.md` lines 9-15).
- `CHANGELOG.md` per release: stopped after 3.71.0 (2026-11-01); replaced by GitHub releases (e.g. v3.85.1, body 1,670 chars).
- `.githooks/pre-commit` redaction hook (2025-10-10): target file gone; silently no-ops. Replaced in effect by `.claude/settings.json` pre-bash hook and CI supply-chain audits.
- `alpha` publish job gated on witness verify (`v3-ci.yml` `publish`, branch `v3` only): superseded by `stable-npm-release.yml`, which does not run the witness check.
- Issue drafts as files (`.github/issues/alpha-89-telemetry-implementation.md`, 2025-08-13; `.github/ISSUE_PATTERN_PERSISTENCE.md`, 2025-10-22), not continued.

## Claims versus evidence
- Author says (README badge alt text) "120.95 million observed npm download events … across 429 packages"; not checkable from the repository (points to another repo).
- Author says the witness is "cryptographically-signed regression-protection … Anyone with the same git commit can re-derive the public key and verify it independently" (`verification/README.md`). Backed in part: manifests exist with signatures; but the key seed is derived from the public commit hash, the three "per-OS" manifests were produced in one local run within 77 ms (issuedAt 03:45:25.148Z to .225Z), and the committed summary says 99 of 117 missing.
- Author says "The CI's witness-verify job blocks publish". Backed only for the old alpha `publish` job on branch `v3`; the stable release workflow does not run it.
- Author says (README, install table) "98 agents, 60+ commands, 30 skills". At HEAD: 108 agent files and 38 skills under `.claude/`, 168 command files; partly consistent, counting rules unclear.
- Author says (`@claude-flow/guidance` README) CLAUDE.md is compiled into enforced gates so "agents … operate for days". Not used on this repository's own instructions (0 references in the repo's hook handler).
- Author says (`CLAUDE.md` "Anti-Drift Coding Swarm (PREFERRED DEFAULT)") hierarchical swarms with 6-8 agents prevent drift. No repository evidence that the maintainer's own work used swarms in this form; the visible practices are single sessions, nightly routines and integration PRs. A dream issue at HEAD says "swarm: topology is cosmetic for 7/8 values" (#5320, 2026-12-09).
- The project's own audit is the strongest counter-evidence to its earlier claims and it is honest about it ("Headline performance multipliers in CLAUDE.md are largely hardcoded doc strings with no benchmark behind them; several are unsubstantiated and one is fabricated at runtime").
- `CLAUDE.md` "Keep files under 500 lines": 377 of 1,324 non-test `.ts` files in `v3/` exceed it (largest 6,015). Contributors still cite it ("500-line rule", `19369460a`).

## Costs, limits, and what does not transfer
- Suits: a single owner who accepts very high churn, ships daily, and has outside users who report problems; where CI capacity is cheap and every regression can become a named smoke job.
- Costs seen: 45% of commits are checkpoint noise; a 1,562-line instruction file; hundreds of open agent PRs; bot comments repeating a false positive 51 times; ADR numbering collisions; status files abandoned within weeks; outside users finding documented commands that do not exist.
- Transfers: the monotone-decreasing ratchet for doc-to-code references; marker-based "is this fix still here" registers (if run after a build); naming regression jobs after the issue; the PR body template for agent work (frozen hypothesis, stash-isolated baseline, reward-hack check, regression analysis, explicit "not verified" notes); a ledger that tracks the fate of agent proposals and biases the agent toward work that gets merged; decision tables with "shipped / not shipped / not verified" columns.
- Does not transfer: self-derived signatures as a trust signal; nightly research agents that propose ADRs faster than anyone reviews them; a single instruction file that doubles as product documentation; per-edit auto-commits.

## Notable excerpts
- `CLAUDE.md` lines 3-5 (HEAD): "Use package manifests and the registry as version truth; do not copy stale version or capability counts into agent guidance."
- `CLAUDE.md` lines 64-70: "Never allow two writers in one worktree. Give every writing agent an isolated worktree and explicit file ownership. … Only the integration owner edits shared manifests and lockfiles".
- `docs/dream-cycle/LEDGER.md` lines 9-15: "the v1 routine (2026-05-25 through 2026-08-13) filed 80 nightly research issues with no durable follow-through signal … 4 shipped (5%), 1 rejected, 75 (94%) never touched".
- `5f8111246` (2026-07-30): "None had ever been merged (tracked in #2324), so each night's run guessed ADR numbers against a stale view of main and collided repeatedly".
- `verification/skill-cli-command-baseline.json`: "Fix one, then re-run with --update-baseline to lower the floor. NEVER add entries to hide a new reference."
- `docs/reviews/intelligence-system-audit-2026-05-29.md`: "'Flash Attention 2.49–7.47×' is fabricated with `Math.random()` at runtime".
- `ADR-451` §8: "the section 3 A/B … was not run, so the item is shipped but its stop rule is unevaluated."
- PR #5281 comment: "Independent adversarial critique (fresh-context subagent, no prior context of this PR): Reproduced every load-bearing number in this PR from scratch".
- `b37939f3d`: "fix(witness): don't append a history snapshot from an unbuilt checkout … history.mjs then read that back as a mass regression".
- `.claude/skills/verification-quality/SKILL.md` line 91: "Design notes, not shipped. … do not run the examples below".

## Practice table
| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Large root CLAUDE.md as rules plus reference | P4, P6 | 2025-06-10 | in use, growing (1,562 lines) | `CLAUDE.md` history |
| Auto-checkpoint commit per edit | P1, P9, Other | 2025-07-30 | abandoned 2026-02-11 | `443413b13`, `2175d9849` |
| Truth-scoring CI pipeline | P10 | 2025-08-12 | abandoned 2025-11-26 | `0e9afd7bb`, `0fc8e186e` |
| v2→v3 capability gap checklist | P1, P7 | 2026-01-05 | frozen since 2026-01-07 | `v3/implementation/v3-migration/CAPABILITY-GAP-ANALYSIS.md` |
| ADRs as decision record (300+) | P6 | 2026-01-04 | in use; collisions; index stale | `v3/docs/adr/`, `5f8111246` |
| Status page (STATUS.md) | P1 | 2026-05-03 | abandoned after 2026-05-25 | `docs/STATUS.md` |
| Audit split into numbered sub-item PRs | P9 | 2026-05-06 | in use | #1791, `3ed34fe06` et al. |
| Witness fix register with marker strings, per-OS manifests | P2, P10 | 2026-05-09 | in use; committed summary 18/117 | `verification/README.md`, `b37939f3d` |
| Regression smoke job named after the issue | P2 | 2026-05 | in use (57 jobs) | `.github/workflows/v3-ci.yml` |
| Monotone-decreasing ratchet baselines for doc→code references | P8 | 2026-05-11 (tools), 2026-10-13 (skills) | in use; counts falling | `verification/*baseline.json` |
| One-off claims audit by measurement | P7, P10 | 2026-05-29 | one-shot; partly propagated | `docs/reviews/intelligence-system-audit-2026-05-29.md` |
| Deferred-items file | P3 | 2026-05-19 | abandoned same day | `.github/supply-chain/follow-ups.md` |
| Scheduled verification agent opening issues | P1, P2 | 2026-05 | in use (95 issues); noisy | #2047, #5282 |
| Nightly research agent (Dream Cycle) | P7, P11 | 2026-05-25 | changed (v2 2026-08-14) | `docs/dream-cycle/LEDGER.md` |
| Agent-proposal fate ledger | P3, P11 | 2026-08-13 | in use, with gaps | `docs/dream-cycle/LEDGER.md` |
| Agent PR template: frozen hypothesis, baseline, reward-hack check, witness | P10 | 2026-08 | in use | PR #5281 |
| Fresh-context adversarial critic subagent | P10 | 2026-09 | in use | PR #3169, #5281 comments |
| One writer per worktree, integration owner | P9 | 2026-07-29 (`ddd27576c`) | in use (stated) | `CLAUDE.md` lines 64-82 |
| Integration/sweep PRs folding contributor PRs | P9, P11 | 2026-07 | in use | `810b13dcd`, `89a00242b`, #5265 |
| Decision→shipped→tests index and per-ADR status table | P1, P6, P7 | 2026-10-04 | abandoned after 2026-10-23 | `INDEX-mod-system.md`, ADR-451 §8 |
| ADR link/numbering checker | P6, P8 | 2026-10-04 | exists, not in CI | `scripts/check-adr-links.mjs`, `scripts/ci-test-excluded.txt` |
| "Shipped vs aspirational" banners in skills | P7, P8 | 2026-05-11 (`a03f6f6ed`) | in use | `.claude/skills/verification-quality/SKILL.md` |
| CHANGELOG per release | P1 | 2025 | abandoned after 3.71.0 (2026-11-01) | `CHANGELOG.md` |
| CI-only publish with SLSA provenance | P10 | 2026-11-19 | in use | ADR-545, `stable-npm-release.yml` |
| CODEOWNERS on workflows, lockfiles, verification | P10 | 2026-05 | in use | `.github/CODEOWNERS` |
| Mass deletion of legacy trees | P12 | 2025-09, 2026-05-10 | occasional | `cacab5df0`, `5f0c8455c` |

## Open questions and thin evidence
- Who or what writes the maintainer's PR comments and reviews: all are under `ruvnet`, most end with "Generated by Claude Code"; the REJECT review on #3169 has no footer. Human reading effort cannot be measured from the repository.
- The `r <r@x>` identity (532 commits, 2026-10..12) is inferred to be an agent sandbox; not confirmed.
- The scheduled agents (Dream Cycle, 12-hour verification, daily security scan) run outside `.github/workflows`; their prompts are not in the repository, so their instructions are known only from the LEDGER and PR text.
- MCP tool count at HEAD (436) is a rough grep of `name: '…'` lines and may include non-tool objects; it shows disagreement among the docs, not the true number.
- Whether witness-verify in CI currently passes on a built tree could not be checked without running anything; the committed manifest snapshot reads 18/117.
- Issue sampling covered 900 of about 5,100 items; label and author totals come from the search API. Comment threads were read for 14 items only.
- The split between human and model authorship in commits without trailers (about 31%) is unknown; many are merges and maintainer commits from sessions where attribution may have been disabled.
