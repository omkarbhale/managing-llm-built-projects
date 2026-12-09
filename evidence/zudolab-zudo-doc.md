# zudolab/zudo-doc

A documentation-site framework (MDX, bilingual English and Japanese docs, three lockstep-published npm packages) that is also its own showcase site, built by one owner (GitHub `Takazudo`) almost entirely through Claude Code, Codex and Cursor agents over nine months.

## Studied

- URL: https://github.com/zudolab/zudo-doc
- HEAD studied: `6cf0254fb1ab66de4856de6656e365fa1a83861d`, 2026-12-09 20:59 +0900, "Pin @takazudo/zdtp to 0.10.5 (#4880)".
- Clone: full clone (repo size 27,746 KB per `gh-axi api repos/zudolab/zudo-doc --jq .size`), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/zudolab-zudo-doc`.
- Date of study: 2026-12-09.
- Sources: the git history (7,133 commits); every agent instruction file, skill, allowlist and management document at HEAD, plus their history; a bulk listing of all 3,753 issues and 1,126 pull requests (`gh issue list --state all --limit 5000`, `gh pr list --state all --limit 5000`, saved as JSON in `/tmp/claude-1000/s/562493055157/scratchpad/tools-zudolab-zudo-doc/`); all 28 labels with their descriptions.
- Issues read in full (body and comments): #663, #3086, #3438, #3443, #3445, #4300, #4555, #4837, #4852 (chosen to cover each tracking form: super-epic, epic, agent-found finding, sticky dashboard, deferred item, docs-accuracy audit, late-period spec). PRs read in full: #3464, #4853, #4874. Review data for 17 more PRs, sampled every 75th PR by number from #1 to #4881, plus #3464, #4853 and #4879 (GitHub reviews endpoint and issue-comments endpoint).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 7,133 commits (4,727 non-merge, 2,406 merges); 3,083 tracked files; about 158k lines `.ts`, 53k `.tsx`, 22k `.mjs`, 24k `.css`, 51k `.mdx` docs, 27k `.md` | `git rev-list --count HEAD`; `git log --merges --oneline \| wc -l`; `git ls-files \| wc -l`; `( cd <clone> && git ls-files -z -- '*.ts' \| xargs -0 cat \| wc -l )` per extension |
| Long-lived | First commit 2026-03-11 ("Add all project files from Takazudo/zudoc", so an earlier repository existed before this one), latest 2026-12-09; 10 calendar months active: Mar 796, Apr 749, May 905, Jun 1063, Jul 1039, Aug 939, Sep 694, Oct 634, Nov 274, Dec 40 (to the 9th) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 2,794 commits carry a `Co-Authored-By:` trailer (Claude Sonnet 4.6 374, Opus 4.6 (1M) 335, Opus 4.8 (1M) 324, Fable 5 303, Opus 5.5 262, Opus 5 (1M) 216, Opus 4.6 211, Opus 4.7 200, …; Cursor Agent 5). 515 commits authored as `Claude` (Claude Code cloud, branches `claude/*`), 49 as `Cursor Agent`, 21 as `cursor[bot]` (merges). Of the 4,727 non-merge commits, 2,902 (61%) have a Claude or Cursor trailer or agent author. Monthly share of non-merge commits: Mar 88%, Apr 57%, May 69%, Jun 81%, Jul 47%, Aug 27%, Sep 55%, Oct 52%, Nov 75%, Dec 52% | `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; awk over `git log --no-merges --format='%ad%x09%an%x09%B%x1e'` |
| One person or tiny team | One human: `Takeshi Takatsudo` under three e-mails (6,394 + 87 + 57) plus `高津戸壮` 9 (same person per scout notes; not independently verified). 3,716 of 3,753 issues and all 1,126 PRs opened by `Takazudo`; the rest by `app/github-actions` (28) and `app/cursor` (9) | `git shortlog -sne HEAD`; jq over the issue/PR listing |

Measurement differences from the scout: trailer commits 2,794 (scout 2,778); trailers continue past Opus 4.8 to Fable 5, Opus 5, Opus 5.5 and Sonnet 5. The absence of a trailer does not mean human authorship here: for example `fd2124ba1` (2026-08-02, the CLAUDE.md restructure) and the untrailered August commits read exactly like the trailered agent commits, and the August dip to 27% coincides with Codex adoption (`.codex/` added 2026-08-20 in `a4dca1e40`). Inferred: much of the untrailered work is agent-written too.

Verdict: qualifies on all four criteria. It is large, active for ten months, mostly model-written (at least 61% of non-merge commits are marked, and probably more), and run by one person.

## What the project is

- Purpose (README.md at HEAD): "Documentation base framework built with zfb, MDX, zudo-wind, and zudo-react islands. This repository is both the framework's source and its own showcase: the content under `src/content/` is the live documentation." The site is deployed to Cloudflare Workers (CLAUDE.md "CI Pipeline").
- Layers (CLAUDE.md "Key Directories", lines 99-131):
  - `packages/zudo-doc/`: the shared layout, chrome, routes, islands, plugins and preset. Most logic lives here after the "package-first migration" (epic #2321) and the "minimal-scaffold cutover" (epic #2651).
  - `packages/create-zudo-doc/`: a CLI scaffolder that emits a locked minimal manifest. It is 20 files (`BAREBONE_MANIFEST` in `packages/create-zudo-doc/src/__tests__/scaffold.test.ts:146-167`).
  - `packages/doc-history-server/`: per-page git history.
  - `packages/search-worker/`: an opt-in Cloudflare search API.
  - Root `pages/`, `src/`, `zfb.config.ts`: the showcase host, marked "SHOWCASE".
  - `e2e/`: six Playwright fixtures.
- Engine history: it began on Astro 5, Tailwind v4 and React (first CLAUDE.md, `f36cccc2f`, 2026-03-11). It was migrated to the owner's own zfb framework (super-epic #473 "Replace Astro with zfb", April 2026), then to zfb 3/4 and the "zudo-react" runtime (the `docs/findings/4430-zfb3-migration/` matrix, released as 6.0.0 on 2026-10-11). At HEAD the packages are at 16.0.0 on zfb 8.3.0 (`package.json:95`, `packages/zudo-doc/package.json:787`).
- The repository is unusual in that its agent resources are themselves product content: `.claude/` and `.codex/` are "baked to /docs/claude/ and /docs/codex/ by docSources" (CLAUDE.md:110-111).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Root handbook | `CLAUDE.md` | Canonical agent instructions: current version state, commands, automation, worktree push policy, directory map, the Feature Change Checklist, a pointer index to nested files | 234 lines / 31,492 B | `f36cccc2f` 2026-03-11 | `6cf0254fb` 2026-12-09 | agents (181 commits) | yes, touched by nearly every version bump |
| Codex entry | `AGENTS.md` | Defers to CLAUDE.md; Codex-specific resources and the worktree rule | 26 lines | `a4dca1e40` 2026-08-20 | same | agent | unchanged since creation |
| Nested handbooks | `src/CLAUDE.md`, `src/config/CLAUDE.md`, `src/content/CLAUDE.md`, `e2e/CLAUDE.md`, `packages/{zudo-doc,create-zudo-doc,doc-history-server,search-worker}/CLAUDE.md`, fixture `target-manifest/CLAUDE.md` | Directory-scoped rules that auto-load | 130 / 52 / 59 / 165 / 666 / 138 / 75 / 63 / 13 lines | 2026-03-15 to 2026-06-17 | to 2026-12-09 | agents | yes; `packages/zudo-doc/CLAUDE.md` has 126 commits |
| Removed nested handbooks | `src-tauri/CLAUDE.md`, `packages/zudo-doc-online{,-worker}/CLAUDE.md`, `packages/ai-chat-worker/CLAUDE.md` | Deleted together with their packages | — | — | `af2fb3ce6` 2026-11-12, `f005f0c15` 2026-08-11 | agents | deleted |
| Project skills | `.claude/skills/*/SKILL.md` (18) | Procedures (`b4push`, `l-make-release`, `l-update-generator`, `zudo-doc-version-bump`), writing and design rules, two `test-flow-*` browser journeys, and **two `l-lessons-*` retrospectives** | 39 to 905 lines; about 4,300 total | 2026-03-11 onward | 2026-11 | agents | yes; 4 retired (see Tried and abandoned) |
| Subagent | `.claude/agents/doc-reviewer.md` | Sonnet doc reviewer with a checklist | 24 lines | 2026-03-11 | `0d1628280` 2026-11-06 | agent | lightly |
| Hooks | `.claude/settings.json` + `.claude/web-bootstrap.sh`; `.codex/hooks.json` + `deny-dangerous-shell.sh`; `.codex/rules/default.rules` | SessionStart loader for the owner's external `Takazudo/claude-resources` in Claude Code web; Codex shell deny hook and command allow rules | 15 / 17 / 51 lines | 2026-06-14; 2026-08-20 | 2026-06-14; 2026-08-22 | agent | static |
| Codex skills | `.codex/skills/{b4push,check-docs,l-make-release}` | Symlinks to the `.claude` copies | 3 symlinks | 2026-08-20 | — | agent | static |
| Testing policy | `TESTING.md` | Test levels L1 to L6, tiers T0 to T4, anti-gaming rules, the required-checks contract, quarantine | 872 lines | `8236dc91f` 2026-06-13 | 2026-12-07 | agents (70 commits) | yes; grew from 227 (Jun) to 872 |
| Release runbook | `RELEASE.md` | Release channels, the evidence-bound release procedure, A2 evidence, peer floors, retired procedures | 1,048 lines | `30f9ed7b6` 2026-06-03 | 2026-12-07 | agents (28 commits) | yes; grew from 217 to 1,048 |
| Dependency audits | `DEPENDENCIES.md` | Dated audits with "Decided against (with blockers)" sections, plus a current-state paragraph | 261 lines | `6a10f7641` 2026-09-24 | 2026-12-09 | agents (73 commits) | yes |
| Setup | `CONTRIBUTING.md` | New-machine setup, moved out of CLAUDE.md | 41 lines | `fd2124ba1` 2026-08-02 | 2026-12-07 | agent | yes |
| Pre-push gate | `scripts/run-b4push.sh` (`pnpm b4push`) | A 35-step local gate, cheap to expensive, with per-step timing | 670 lines | `125581cb9` 2026-03-12 | 2026-10-14 | agents (61 commits) | yes |
| Drift and guard scripts | `scripts/check-*.{mjs,sh,ts}` (23 files) | Template drift, fixture-settings drift, chrome-bindings fixture drift, pin parity, b4push and CI parity, required checks, wait-debt, flaky-tracking-issue, compatibility contract (removed-feature survivor scan), spec naming, generated-script drift and more | 23 scripts | 2026-04 onward | to 2026-11 | agents | yes |
| Allowlists | `.template-drift-allowlist` (14 entries), `.fixture-settings-drift-allowlist` (133 entries), `.chrome-bindings-fixture-drift-allowlist`, `.b4push-ci-parity-allowlist` (1), `.required-checks-allowlist` (2), `.check-links-allowlist`, `.content-fallback-allowlist`, `.check-e2e-spec-naming-allowlist` | Every exemption from a guard, each with a `# reason:` comment | 5 to 260 lines | 2026-04-14 to 2026-09-19 | to 2026-11-30 | agents | yes; the fixture allowlist grew from 87 entries (2026-05-10) to 133 (2026-09-19) |
| Required-checks manifest | `.required-checks-manifest` | The reviewed list of 26 required PR contexts; `check-required-checks.mjs` verifies it against `pr-checks.yml` | 32 lines | `cb07a24b6` 2026-08-19 | 2026-10-02 | agent | yes |
| CI | `.github/workflows/*.yml` (9 files, 4,115 lines); `pr-checks.yml` 1,418 lines and 189 commits; `exam.yml` nightly since `903c2309d` 2026-06-13 | Required gates, preview deploy (bot comment on every PR), nightly "exam" that files and closes `exam-failure` issues through `scripts/file-exam-issue.sh` | — | 2026-03-11 | 2026-11-30 | agents | yes |
| Pre-commit and push hooks | `lefthook.yml` (MDX format on commit); `scripts/hooks/pre-push` (blocks pushes from worktrees) | Mechanical enforcement | 6 lines; script | 2026-03-16; 2026-05-13 (`409eeb581`) | 2026-09-24 | agents | yes |
| ADRs | `packages/zudo-doc/docs/adr/route-injection-seam.md` (520 lines), `theme-packs.md` (717) | Design decisions with a Status line | 1,237 lines | `5fdaa36ad` 2026-06-25; `4f5cc90c4` 2026-07-16 | 2026-11-30; 2026-11-12 | agents | yes, amended in place |
| Findings and evidence | `docs/findings/` (234 files, including JSON and zip diagnostics) | Per-issue investigation records; migration matrix `4430-zfb3-migration/` (about 80 md files); one `*-a2-causal-review.md` per release and per zfb bump | 234 files | `9c6586474` 2026-09-19 | 2026-12-09 | agents (241 commits; 202 in October) | yes, append-only per release |
| Scratch handoff | `_temp-resource/<issue>-<slug>/` + README | Committed scratch passed between sessions; deleted when the work merges | README 21 lines | 2026-04 | 2026-08-10 | agents | convention still documented |
| Changelog | `src/content/docs{,-ja}/changelog/<pkg>/{version,unreleased}.mdx` (317 EN files) | User-facing per-version pages; `unreleased.mdx` collects pending changes | — | 2026-09 (unreleased pages) | 2026-12 | agents | yes |
| Issue tracker | 3,753 issues; labels `super-epic`, `epic`, `sub`, `agent-found`, `needs-decision`, `no-auto`, `deferred`, `tech-debt`, `sticky`, `needs-human-verify`, `deferred-verification`, `exam-failure`, `migration-regression`, `blocked-on-upstream`, `ready` | Plans, sub-tasks, agent-found follow-ups, decisions awaiting the human, dashboards | 28 labels | 2026-03 | 2026-12 | the owner's agents through `gh` (all under `Takazudo`) | yes, but far less used since October |
| External orchestration | `/big-plan`, `/x-wt-teams`, `/x-as-pr`, `zdev -m -isask`, `/code-review`, `/light-review`, `/codex-review`, `/verify-ui` | The planning, worktree-team, review and sweep workflows. **Not in this repository**: they are loaded from `Takazudo/claude-resources` (`.claude/web-bootstrap.sh`) | — | — | — | — | outside the repository |

## How work flows

There are two regimes, visible in PR head-branch prefixes (jq over the PR listing, grouped by month).

**Regime 1, March to September 2026: issue-driven epics run by worktree teams.** PR heads are mostly `base/*` and `topic/*`, for example 113 `topic/` and 71 `base/` heads in August. `/big-plan` writes an epic issue with `[Sub]` issues, a "Wave plan" and a base branch. `/x-wt-teams` runs one manager session that spawns child agents in `worktrees/`, one per sub-issue. Children commit locally only. A pre-push hook blocks pushes from worktrees (CLAUDE.md:67-97, `scripts/hooks/pre-push`). The manager merges children into the epic base, runs the heavy gates there, and opens one PR per epic. Super-epics bundle several epics into one "super-PR". Volume: 371 `epic` and 1,653 `sub` issues (about 4.5 subs per epic), and 24 `super-epic` issues. Sizing rules appear in issue bodies: "The disjoint-file-set invariant holds within every wave (no two same-wave children edit the same file)", "throttled to 6 concurrent children", and a per-sub "Model" column choosing sonnet or opus (#3086).

**Regime 2, October to December 2026: cloud agents, one PR per issue.** PR heads become `claude/project-thread-*` (30 in October, 38 in November) and `cursor/*` (16 in November, 11 in December). The last `epic` or `sub` label was applied 2026-11-13 and the last `super-epic` 2026-09-25. Issues per month fell from 479 (September) to 130 (October), 81 (November) and 13 (December). Issues become single long specifications, sometimes in Japanese (#4837, #4838). A PR body carries "Requested by Takazudo · project thread" (#4853). Release PRs are produced by Cursor background agents (#4874).

**Review.** No GitHub reviews were found on any of the 20 PRs whose review data was fetched (17 sampled every 75th PR from #1 to #4881, plus #3464, #4853 and #4879). Every one had zero review objects. PR comments are the `github-actions` preview-deploy bot or `Takazudo` posting progress. No review bot is installed. Review happens inside agent sessions: commit messages cite `/code-review` 24 times, `/light-review` 12 and `/codex-review` 5, and 394 non-merge commit subjects contain "review". Gate edits need "fresh-context review ... do not rely on the author's summary" (TESTING.md "Anti-Gaming Rules"). Merging is protected by 26 required checks. TESTING.md admits "`enforce_admins: false` and no required PR reviews; those are deliberate solo-maintainer deviations".

### Unit of work 1: the 2026-08-18 backlog sweep (Regime 1)

1. Intent. A sweep triages all 8 open issues. #3443 body: "Triage ran against all 8 open issues. Two were resolved before planning began". It also records "Zero issues were triaged as skips, so no `no-auto` labels were applied and no human-check dashboard was minted."
2. Source finding. #3438 (label `agent-found`, opened under the owner's account) was "Found while implementing #3430 (epic #3429)". It lays out three options and says "Why this is worth a decision rather than an immediate fix".
3. Plan. Super-epic #3443 contains 5 child epics, a "Cross-epic ordering" section that names the one real file collision, and a withdrawn rationale ("Plan review disproved it"). Epic #3445 "Supersedes: #3438, #3437" and records "Decision taken: option 2". Its sub-issues #3446 to #3448 are split into 2 waves.
4. Agent work. PR #3464 (`base/sweep-260818-cleanups` into `base/sweep-260818`) has 8 commits. The content commits carry `Co-Authored-By: Claude Opus 5 (1M context)`; the merges of child branches do not.
5. Review. The PR body's "Notable" section says "Review caught that the doc example used the real `foundry` slug ... A second review edit ... was partially reverted". There are no GitHub reviews.
6. Merge. #3464 merged 2026-08-18 13:03. The super-PR #3444 merged to `main` at 17:15 the same day.
7. Follow-up. Comments on #3443 per epic record what landed and what was "Also raised": #3465 and #3469. For example: "**#3439's premise did not survive measurement** ... The #3429 DTP incident's cause **remains open**; no fix was invented for it."

### Unit of work 2: stable tag IDs (Regime 2)

1. Intent and spec. Issue #4852 is a full data contract: an ID grammar, eight rules and a migration map. It states "The owner does **not** require backward compatibility: no aliases, redirects, or dual tag URL formats."
2. Agent work. PR #4853 from `claude/project-thread-57h5v1` (opened 2026-11-30). Its commits are authored as `Claude`: `6a7a5a075` "feat(tags)!: separate stable tag IDs…" and `ac855386b` "fix(tags): address review findings…" six minutes later.
3. Review. In-session only; no GitHub reviews. The bot posted a preview URL.
4. Merge. The owner merged it on 2026-12-07 (`052636a71`), a week after it opened. Inferred: the owner checked the preview before merging.
5. Release. #4874 "Release 16.0.0" by a Cursor agent lists "Tag IDs and labels are separate" and says "Publication waits for a green A2 on this PR, a matching `main` integration, and `release-actions.yml`". The release then needs an A2 rebaseline and a causal-review record (`docs/findings/4874-release-16.0.0-a2-causal-review.md`).

## Findings by problem

### P1 Cannot tell what is done

- What they do:
  - **A "current state" receipt at the top of CLAUDE.md.** Line 3 is a single 3,706-byte paragraph: "Current workspace state (verified 2026-12-09 against the package manifests, `pnpm-lock.yaml` and npm)", giving every package version, pin and peer floor. DEPENDENCIES.md:3 repeats it and says "the root `CLAUDE.md` keeps the verified statement".
  - **"Unreleased" changelog pages** hold the pending changes (CLAUDE.md:3, "Changes planned for the next release are listed in the `unreleased.mdx` changelog pages").
  - **Status headers on long-running efforts.** `docs/findings/4430-zfb3-migration/README.md` opens with "Current status — coordinated 6.0.0 published (2026-10-11)" and a bold "Final verdict", and keeps a per-upstream-issue table (state, first fixed version, consumer impact).
  - **Label counts as progress meters.** Super-epic #663's goal was "Drive the `migration-regression` open-issue label count from **138 → 0**". It closed with "Round 12 verification — `migration-regression` count: **0 open** ✓".
- Evidence: I checked CLAUDE.md line 3 against `package.json:94-125` and `packages/*/package.json`: zfb 8.3.0, zdtp 0.10.5, Wrangler 4.171.1, Node >=26.13.1 and version 16.0.0 all match HEAD.
- Cost: root CLAUDE.md is touched by almost every bump. It had 37 commits in October and 33 in November (`git log --format=%ad --date=format:%Y-%m -- CLAUDE.md | sort | uniq -c`). Older receipts are kept as "Historical" paragraphs (CLAUDE.md:23-31), and their pointers go stale (see P8).
- Where it breaks: the receipt describes versions, not features. There is no file that lists which features are done or remaining; open issues (13 at HEAD) and the sticky dashboard fill that role.
- Visible in repository: yes. The status sentence is maintained by hand in two files.

### P2 A fix keeps coming back

- What they do:
  - **Turn each recurrence into a mechanical guard with a cited issue.** The `scripts/run-b4push.sh` header lists each step with the issue that motivated it, for example "Wait-debt guard (#2538)", "@flaky/@local-only tracking-issue guard (#2292)" and "Search-widget-script commit drift check (#3421, #3431)".
  - **"Recurrence-prevention half" epics.** #3443: "Only the recurrence-prevention half remains, which is the 'Scaffold Pin Staleness Gate' epic". Its result comment: "`create-zudo-doc@5.5.3` shipped a three-week-stale zfb pin and **every gate passed** … The gate now runs … immediately before `npm publish`".
  - **Golden hashes (A2 no-stub parity).** Three hashes of normalized fixture HTML, with a per-release causal review explaining every hash move (`docs/findings/*-a2-causal-review.md`, 52 files).
- Evidence: commit subjects in the form "guard … against … regression": `4aa7e62bd` "guard the emitted bootstrap text against a document.write regression", `ac7d3fc08` "guard desktop TOC sticky scroll-follow against regression". `git log --no-merges --format=%s | grep -ci regress` gives 25. Files most touched by `fix` commits: `scaffold.test.ts` 79, `scaffold.ts` 63, `pr-checks.yml` 59, `src/styles/global.css` 57.
- Cost: 35 b4push steps and 26 required contexts. Each release needs an A2 rebaseline and a causal-review document. Regime 2 shows commits like "ci: retrigger PR Checks for the 16.0.0 candidate" (`719320fee`) and "ci: retry PR Checks after a startup failure" (`f63d44bf7`).
- Visible: the pin-staleness recurrence (#3442, #3469) and the EMITTERS list being "miscalibrated in **both** directions" (#3438).

### P3 Deferred things vanish

- What they do:
  - **Labels with explicit meanings:** `deferred` (10 issues), `tech-debt` "Deferred cleanup / backward-compat removal needing owner judgment" (10), `needs-decision` "Left open: needs a human product/design decision or is too big for an auto-fix session" (94), `no-auto` "Sweep-confirmed: needs a human … skip autonomous handling" (25), and `agent-found` "Raised automatically by a Claude Code agent during a /x-as-pr or /x-wt-teams workflow" (266).
  - **Periodic "Sweep" super-epics** clear these: 74 issues titled `[Sweep …]` from 2026-07-15 to 2026-10-27. Example: #4300, "Parked needs-decision follow-ups … (the four `needs-decision` issues parked by the previous sweep's fix pass)".
  - **Mechanical deferral links.** Every `@flaky` or `@local-only` test must carry an issue URL (`scripts/check-flaky-tracking-issue.mjs`: "exactly the graveyard anti-pattern the refactor was meant to eliminate").
  - **Late "後日検討" (consider-later) issues with entry conditions.** #4837 lists "判断を始める条件" (conditions for starting the decision) and says "検索で利用例が見つからないだけで、利用者ゼロ/削除安全と断定しない" ("not finding any usage in a search does not prove there are zero users or that deletion is safe").
  - **PR bodies end with a "Raised" section** naming new follow-up issues (#3464).
- Evidence: all 94 `needs-decision` issues are closed; the newest issue carrying the label was opened 2026-09-19 (the listing has creation dates, not label-application dates). 13 issues are open at HEAD.
- Where it breaks: the sweep and label system lives in Regime 1. Since October the labels are rarely seen: the newest `agent-found` issue was opened 2026-11-06, and several open issues have no labels (#4837, #4809, #4776). Inferred: deferral now depends on issue titles like `[後日検討]` and `[Backlog][公開版待ち]` (#4835, #4836, "awaiting the published release").
- Visible: deferrals close rather than vanish. But the `deferred` label was used only April to July and then fell out of use.

### P4 The instructions keep growing

- What they do: repeated deliberate splits. Each split moves text into auto-loading nested CLAUDE.md files, skills or runbooks and leaves a pointer.
  - `77391ac47` (2026-03-17): "split CLAUDE.md — extract design tokens and CSS rules to src/ … reducing root from 117 to 71 lines".
  - `e31dba4b2` (2026-05-13): "following /claudemd-refactor's Context Loading Reliability Hierarchy … Trim root CLAUDE.md (193 -> 137 lines)".
  - `fd2124ba1` (2026-08-02, #3167): "Refactor the 9-file CLAUDE.md hierarchy … 1554 -> 1344 lines total, with the always-loaded root cut 437 -> 214 … Fix 10 verified-outdated claims".
  - `509172ffa` (2026-10-09): `packages/zudo-doc/CLAUDE.md` cut 732 to 616.
  - Skills retired into runbooks: `a1d8c96d1` "retire the l-bump-deps skill, fold its knowledge into RELEASE.md".
- Evidence: see "Instruction files in detail". Root line count is held near 220 to 234 lines. Root **bytes** grew 4,497 (March) to 25,127 (end of August) to 31,492 (HEAD). All instruction files together grew 24.5 KB to 136 KB.
- Cost: splitting moves the text rather than removing it. TESTING.md went from 227 to 872 lines and RELEASE.md from 217 to 1,048 in six months. The `l-lessons-zfb-migration-parity` skill alone is 905 lines.
- Where it breaks: line-count discipline is defeated by very long lines (CLAUDE.md line 3 is 3,706 bytes; line 46 lists all 35 b4push steps inline).
- Visible: yes. The root file peaked at 437 lines in July 2026 before the restructure.

### P5 Cannot tell which part a change belongs to

- What they do:
  - **The "Feature Change Checklist"**, declared "the ONE canonical ordering" (CLAUDE.md:193-216). It is a nine-step map of which file in which package must change for a feature, from `packages/zudo-doc/src/config.ts` ("the ONE census") through the generator and tests to the showcase.
  - **Explicit "SHOWCASE" markers** in the directory map, separating demo data from shipped package code.
  - **Guards that enforce the boundary.** `check-no-host-alias-in-package` ("package must not import the `@/` host alias", #2344) and the "Shared-surface (exports / tsup) append convention" section in `packages/zudo-doc/CLAUDE.md`.
- Evidence: `fd2124ba1` notes the nine-step procedure "now lives only at root (the generator copy had already drifted on the same tagGovernance error)".
- Visible: yes. The checklist exists because one feature touches 9 places across 3 packages.

### P6 Decisions do not persist

- What they do:
  - Two ADRs with Status lines. `route-injection-seam.md`: "Status: **Accepted** (A0, epic Package-First Finale #2356 …). Supersedes the route-injection sketch in #2361."
  - "Decided against (with blockers)" lists in DEPENDENCIES.md (lines 77-111).
  - TESTING.md "Archetype and deliberate deltas": "These are decisions, not missing coverage."
  - Instruction-level "do not re-add" notes. CLAUDE.md:37: "A hook used to do this automatically; it was removed because matching by port alone meant `pnpm dev` would silently kill unrelated apps … — do not re-add one." README says "a `--continue-on-error` equivalent is deliberately *not* the fix".
  - Decisions recorded in the epic issue that supersedes the finding (#3445 "Decision taken: option 2").
- Evidence that decisions are revisited deliberately: DEPENDENCIES.md's 2026-10-27 audit lists TypeScript 6/7 under "Decided against", and `13e71d713` (2026-11-10) "adopt TypeScript 7.0.2" later reversed it with its own test repair (PR from `cursor/ts7-slow-test-repair`). The dated audit was not edited, which is consistent with its dated, historical framing.
- Where it breaks: the ADRs are long (520 and 717 lines) and amended in place. `0bd27b8e9` "correct ADR mechanism claim" and `588346770` "correct … ADR provenance" show they drift.
- Visible: partly. The "do not re-add" notes imply settled questions had been reopened before.

### P7 The product drifts from the intent

- What they do:
  - **Feature checklists during migrations.** `audits/feature-checklist.md` (`3c905a9f4`, 2026-05-04, "compile master feature checklist (S2 of #1360)") had one row per feature with doc page, settings key, "Wired in", "Expected behavior" and "Locale parity", mapped to sub-tasks S3 to S14. It was deleted on 2026-08-02 in `a40bc5fd0` as "completed epic #1360 feature-audit set".
  - **Automated parity harness during the Astro to zfb migration** (`/l-zfb-migration-check`). It filed 745 `migration-regression` issues (139 on 2026-04-29, 600 on 2026-04-30). Super-epic #663 drove them to 0, partly with `migration-check:close-stale` ("231 closed").
  - **Showcase docs as the statement of intent**, with e2e fixtures demonstrating each feature. The `doc-reviewer` subagent asks "does an existing page already serve the same reader task".
  - **Owner interviews before each round.** #4555: "The user approved the recommended `zdev -m -isask` scope".
- Where it breaks: there is no standing intent document. Intent is written per epic or issue, or per migration as a checklist, and the checklists are deleted when the epic finishes.
- Visible: indirect. #3437 was "largely overtaken by events". The Docs Accuracy Refresh (P8) found "docs describing removed or never-shipped mechanisms".

### P8 Documents drift from the code

- What they do: the strongest area in this repository.
  - **Mechanical drift gates with reasoned allowlists:**
    - template against showcase (`check-template-drift.sh` + `.template-drift-allowlist`);
    - root settings against six e2e fixtures (`check-fixture-settings-drift.mjs`, CI job "Fixture Settings Drift Check");
    - chrome bindings against fixtures;
    - committed generated scripts against fresh regeneration;
    - pin parity across `package.json` and `scaffold.ts`;
    - **b4push against CI** (`check-b4push-ci-parity.mjs`: "ensures that every lightweight guard gate in scripts/run-b4push.sh also has a corresponding job in CI");
    - **required-checks manifest against workflow job names**;
    - **compatibility contract**, a "literal survivor scan" over the tree for removed features (`check-compatibility-contract.ts`, `compatibility-deletion-matrix.ts`; CLAUDE.md:177);
    - `config-jsdoc.test.ts` enforcing `@default` docs on every config field (CLAUDE.md:200).
  - **Pointing to the single source of truth instead of copying it.** The b4push skill: "The step list, its exact count, and step numbers all drift too often to hand-keep here … that file is the single source of truth".
  - **Periodic full-corpus audits.** #3086 "Docs Accuracy Refresh": "A full-corpus audit (8 parallel readers, one per doc section) cross-checked every hand-written showcase doc page … 27 verified findings, 6 high-severity", including "a '13-step' b4push that is 23 steps". The instruction restructure `fd2124ba1` fixed "10 verified-outdated claims, each re-confirmed still wrong at edit time".
  - **Retiring prose that duplicates a checker.** `a1d8c96d1`: "check:pin-parity already enforces every pin location authoritatively, so a prose map beside it can only rot."
- Checks I ran:
  - Root CLAUDE.md "35-step suite" matches the 35 `step "` calls in `scripts/run-b4push.sh`.
  - TESTING.md "26 required contexts" matches the 26 entries in `.required-checks-manifest`.
  - "all six `e2e/fixtures/*/src/config/settings.ts`": 6 found.
  - "the only three with a template directory are `claudeSkills`, `claudeSkillsWriting`, and `i18n`" matches `templates/features/`.
  - Version receipt on CLAUDE.md:3 matches `package.json`.
- Drift I found anyway:
  - (a) The scaffold manifest size is stated as "locked ~12-file" (`.claude/skills/l-update-generator/SKILL.md:12`, `l-generator-cli-tester/SKILL.md:27,108,305`, `.template-drift-allowlist` header), "17-file" (`packages/zudo-doc/src/__tests__/fixtures/target-manifest/CLAUDE.md`) and "~20-file" (CLAUDE.md:117 and the same l-update-generator SKILL.md at line 213). The test `BAREBONE_MANIFEST` has 20 entries. One skill contradicts itself.
  - (b) `.template-drift-allowlist` header: "Five entries remain, matched 1:1 against the five template↔host pairs". The file has 6 base-pair entries plus 8 skill and favicon entries.
  - (c) CLAUDE.md:23: "Historical (superseded by the 11.0.0 state at the top of this file)". The top now describes 16.0.0.
  - (d) `scripts/run-b4push.sh:472`: "retains its current 34-step shape". There are 35 steps.
  - (e) `AGENTS.md` says `.codex/skills/` "links to the shared project skills". Only 3 of 18 are linked.
- Pattern: the guarded facts (step counts, check names, fixture fields, pins) are correct. Hand-written numbers and pointers in prose drift.
- Cost:
  - `.template-drift-allowlist` has 65 commits. It was once a 265-line list that was "rewritten from scratch" at the cutover (allowlist header).
  - `.fixture-settings-drift-allowlist` grew to 133 entries.
  - 73 commit subjects mention stale, outdated or drift in docs (`git log --no-merges --format=%s | grep -ciE 'stale (doc|claim|count|ref)|outdated|drift'`).

### P9 Work is badly sized or handed out

- What they do (Regime 1):
  - Epics split into waves with a "disjoint-file-set invariant" and a concurrency throttle ("throttled to 6 concurrent children"), and a model chosen per sub-issue (#3086 table "Model: sonnet / opus").
  - Cross-epic file collisions are analysed in super-epic bodies (#3443 "This is the one real file collision in the batch").
  - Children may not push (hook-enforced). Only the manager merges, pushes and runs heavy gates.
  - Lessons are captured as a skill. `l-lessons-wt-teams-orchestration` (2026-07-16): children "park on background reviews" ("6 of 7 children this run ended their turn parked"), and premature merging on green tests "pruned the worktree out from under a still-running review … every one's review then surfaced a real bug".
- Machine contention: `run-b4push.sh` has a "Machine-wide queue for heavy steps, shared by every agent session on this machine" (header, line 63).
- Where it breaks: the per-session overhead shows in the many `= start … dev = [skip ci]` and merge commits (2,406 merges, 34% of all commits). Regime 2 dropped the epic and wave machinery in favour of one cloud-agent PR per issue. Inferred: this is lighter for single-topic work but gives up the explicit collision analysis.
- Visible: yes. Merging partly done children and parked agents are documented failures.

### P10 Cannot trust the output

- What they do:
  - **Mechanical gates.** 35 local steps, 26 required CI contexts, a nightly exam that auto-files issues.
  - **Anti-gaming rules** (TESTING.md): `test.skip`, `@flaky`, loosening tolerances and deleting assertions all require a linked open issue. Promoting a `@verification` spec needs "**Reviewer sign-off, never self-promotion**". "Gate edits need fresh-context review."
  - **Evidence-bound releases** (RELEASE.md "Release-candidate CI: A2 must execute, not just pass": "a job whose test step was skipped still reports success").
  - **Agent summaries that record measured refutations.** #3443: "#3439's premise did not survive measurement … no fix was invented"; "Both regression tests were verified to fail against the pre-fix guard before being kept".
  - **Human-only items tracked separately:** `needs-human-verify`, `deferred-verification`, and the sticky "Human-check central" dashboards (#2698, #3367, #3557, #4177, #4555).
  - **Self-limiting evaluations.** `docs/findings/doc-structure-guide-eval/README.md`: "This is a small editorial evaluation run by the change's author with AI subagents. It is **not** a tree test with real users".
- What the human does not do: GitHub reviews (zero found in the 20 PRs checked).
- Visible: yes. The `migration-check:close-stale` mass closure (231 issues closed by script) shows the human trusting a harness's hash comparison rather than reading each issue.

### P11 Overwhelm over time

- What they do:
  - **Sweeps.** A periodic "zdev -m -isask" scope interview triages all open issues into super-epics. A dated sticky dashboard is minted only when items need the human ("Zero issues were triaged as skips, so no `no-auto` labels were applied and no human-check dashboard was minted", #3443). Each dashboard closes its predecessor ("The prior date-titled dashboard #4177 is closed; it was not reopened or edited", #4555).
  - **Finished-epic scratch deleted on a schedule.** `a40bc5fd0` removed 53 files and 14,484 lines.
  - **Lessons skills.**
- Evidence: open issue count is 13 of 3,753. The human-check dashboard has one unchecked item.
- Where it breaks:
  - The `docs/findings/` directory grew by 202 commits in October alone.
  - Per-release evidence (A2 causal reviews, zipped diagnostics committed to git) piles up.
  - Issue volume peaked at 1,041 in April 2026, mostly harness-filed. Inferred: that was unreadable by a human; it was managed by label counts.

### P12 Document sprawl

- What they do:
  - **One canonical home per topic, named explicitly.** TESTING.md "is the authoritative reference … `CLAUDE.md` and `e2e/CLAUDE.md` link here rather than duplicating policy". The Feature Change Checklist says "do not re-fork it". `src/content/CLAUDE.md` defers to the `zudo-doc-writing-rules` skill ("the canonical copy").
  - **Scratch has a lifecycle.** `_temp-resource/` is "Temporary — delete the topic subdir when the delegated work merges". `__inbox/` and `audits/` were "retired" (`a40bc5fd0`: "directory convention itself is retired").
  - **Instructions published as docs** (`docSources` bakes `.claude/` and `.codex/` into the site).
- Evidence of sprawl anyway: 219 tracked `.md` files outside `src/content`, including about 80 under `docs/findings/4430-zfb3-migration/`. `_temp-resource/4430-zfb3-migration` was moved into `docs/findings/` before deletion (`22c9bc5a2`, 2026-10-11, "#4476 cleanup"). The current version state appears in both CLAUDE.md and DEPENDENCIES.md.
- Visible: yes. Sprawl is actively pruned but returns with each large effort.

### Other: Upstream-dependency tracking (owner-built toolchain)

- The project depends on the owner's own fast-moving zfb and zdtp packages.
- `docs/findings/4430-zfb3-migration/README.md` keeps a table of 34 upstream "dogfood" issues with "First published fix version" and "Consumer impact", and notes "Closure alone does not prove a published fix".
- Pin-parity, scaffold-pin-freshness and scaffold-pin-published gates exist because stale pins shipped (#3442).
- The label `blocked-on-upstream` exists but was never applied (0 issues).

## Intent and status: the hypothesis

The hypothesis: "write the high-level wishes or decisions, investigate each for where the product does or does not fit, and turn that into checklists that show where things stand". This repository does it **per effort, not as a standing practice**, in three forms.

1. **Master feature checklist (May 2026).** During the zfb migration, epic #1360 compiled `audits/feature-checklist.md` (`3c905a9f4`). Each documented feature (one row per doc page) had a settings key, "Wired in", "Expected behavior" in 1 to 3 bullets, locale parity, and the sub-task (S3 to S14) that would verify it. Per-area audit files `audits/03-content-mdx.md` to `14-pipelines.md` recorded fit or misfit. The whole set was deleted on 2026-08-02 as "completed epic #1360 feature-audit set" (`a40bc5fd0`). It worked as a migration acceptance checklist and was not kept as a living status board.
2. **Harness-generated issue checklist (April to May 2026).** `/l-zfb-migration-check` compared Astro and zfb builds page by page. It filed one `migration-regression` issue per mismatch (745 in total). The open-label count was the status meter (#663: "138 → 0", "Round 12 verification … 0 open ✓"). The skill and harness were retired after cutover (`4f497efb9`, 2026-05-25: "The Astro↔zfb parity comparator is obsolete after the cutover").
3. **Migration matrix with verdicts (September to October 2026).** `docs/findings/4430-zfb3-migration/README.md` holds per-topic findings files and acceptance records. It gives "Final verdict … Apple IME NOT RUN / OWNER WAIVED; A3 PARTIAL / UNVERIFIED; A5 NOT RUN", with honest NOT RUN and PARTIAL states instead of passes. After the release it was frozen as history ("The dated sections below are history").

Also partly matching:
- Doc-versus-code accuracy audits (#3086) turn the docs (the product's stated behaviour) into 27 verified findings and a sub-issue per finding.
- The sticky "Human-check central" dashboards are markdown checklists (`- [ ]`) of what only the human can verify.
- The release runbook has a `- [ ]` evidence checklist (RELEASE.md "Freeze the candidate").

What is **not** found: a standing list of high-level product wishes checked continuously against the product. Intent lives in issue bodies (for example #4852's data contract), each verified by its PR and then closed. Inferred: this suits a migration-heavy project where "parity with the previous version" is the intent. Once each migration finished, the checklist was deleted rather than maintained.

## Instruction files in detail

Root `CLAUDE.md` size at month ends, plus all instruction files together (every `CLAUDE.md` and `AGENTS.md` excluding fixtures). Commands: `git rev-list -1 --first-parent --before=<date> HEAD`, then `git show <c>:<f> | wc -l` and `wc -c`.

| Date | Root lines | Instruction files | Total lines | Total bytes |
|---|---|---|---|---|
| 2026-03-31 | 110 | 7 | 530 | 24,502 |
| 2026-04-30 | 185 | 9 | 744 | 35,917 |
| 2026-05-31 | 286 | 10 | 937 | 52,379 |
| 2026-06-30 | 318 | 9 | 1,121 | 74,898 |
| 2026-07-31 | 437 | 9 | 1,554 | 109,671 |
| 2026-08-31 | 218 | 11 | 1,513 | 113,571 |
| 2026-09-30 | 218 | 11 | 1,680 | 129,734 |
| 2026-10-31 | 231 | 11 | 1,613 | 127,353 |
| 2026-11-30 | 234 | 10 | 1,597 | 132,288 |
| 2026-12-09 | 234 | 10 | 1,608 | 136,245 |

Root bytes: 4,497 (`f36cccc2f`, 2026-03-11), 8,308 (2026-04-04), 18,103 (2026-05-27), 32,827 (2026-07-30), 25,127 (2026-08-30), 31,492 (HEAD).

Big root moves (any change of more than 25 lines between consecutive commits):

| Commit | Change | What happened |
|---|---|---|
| `77391ac47` 2026-03-17 | 117 to 70 | split tokens and CSS into `src/CLAUDE.md` |
| `9f4ae7a51` 2026-04-04 | 110 to 168 | |
| `e31dba4b2` 2026-05-13 | 193 to 137 | writing rules moved to `src/content/CLAUDE.md` |
| `409eeb581` 2026-05-13 | 137 to 169 | worktree push guard added |
| `03d85bb5d` 2026-05-25 | 229 to 281 | Workers cutover runbook added |
| `03147ec44` 2026-07-10 | 319 to 366 | |
| `fd2124ba1` 2026-08-02 | 437 to 214 | restructure; runbook moved to `docs/ops/`, setup to `CONTRIBUTING.md`, Tauri to `src-tauri/CLAUDE.md` |

Nested file sizes at month ends:

| Date | `packages/zudo-doc/CLAUDE.md` | `e2e/CLAUDE.md` | `TESTING.md` | `RELEASE.md` |
|---|---|---|---|---|
| 2026-06-30 | 232 | 92 | 227 | 217 |
| 2026-07-31 | 508 | 116 | 390 | 217 |
| 2026-08-31 | 604 | 139 | 587 | 434 |
| 2026-09-30 | 732 | 163 | 684 | 553 |
| 2026-10-31 | 649 | 165 | 863 | 655 |
| 2026-12-09 | 666 | 165 | 872 | 1,048 |

Structure and layering:
- **Root `CLAUDE.md`:**
  - a version receipt;
  - Tech Stack with "do not add" bans (no Tailwind imports, Preact or Shiki);
  - Commands, which includes historical receipts;
  - Automation;
  - Worktree push policy, with Why, enforcement, bypass and agent guidance;
  - Key Directories;
  - content collections, terminology and i18n;
  - doc history architecture, including an env-var decision table;
  - CI pipeline;
  - Feature Change Checklist;
  - testing pointer;
  - an index of directory-scoped files.
- **`AGENTS.md`** (26 lines): "`CLAUDE.md` is the canonical source of project instructions. Read it, and any more specific nested `CLAUDE.md` … this document adds Codex workflow guidance without duplicating the project handbook." It has never been edited since creation.
- **Nested files** auto-load by directory. `packages/zudo-doc/CLAUDE.md` (666 lines) holds the package contract: build passes, shared-surface append convention, factory context, preset, CSS artefacts and Wind manifest, theme-pack hover guard, type shims, docSources.
- **Skills** hold procedures and lessons. Policies live in TESTING.md and RELEASE.md, which the instructions point to.

How it is kept small: the root's line count is policed by explicit restructure passes guided by an external `/claudemd-refactor` skill ("Context Loading Reliability Hierarchy", `e31dba4b2`). That commit named "anti-pattern #1" as passive "See X" pointers to auto-loading files, and kept a section at root only if "it is triggered by user phrasing rather than working directory". Moved out so far: design tokens and CSS, writing rules, the components block, the Workers runbook, setup, Tauri, colour details (to the design-system skill), and the bump-deps map (to RELEASE.md).

Why it still grows:
- **Version receipts.** Root CLAUDE.md:3 and the historical paragraphs at lines 23-31.
- **Inline rationale.** Each rule carries its "why" and issue number, for example `#3129`, `#3053` and `#2927`.
- **Policy documents that absorb what was moved out.** TESTING.md and RELEASE.md each roughly quadrupled.

## What the human reads and what is trusted

- Read by the human, per the evidence:
  - The sticky "Human-check central" dashboard: the only place listing what "Needs human verification" (#4555).
  - The `needs-decision`, `no-auto` and `needs-human-verify` items surfaced by sweeps.
  - Sweep scope interviews: "The user selected the two bounded code fixes for the next maintenance round" (#4555).
  - Releases, which are "owner-run" (CLAUDE.md:3). RELEASE.md has an "npm trusted publishers and credential retirement (owner)" section.
  - Inferred: preview deployments. Every PR gets a Cloudflare preview URL comment, and #4853 sat for a week before the owner merged it.
- Trusted without reading:
  - Agent-written issue bodies and PR bodies, all posted under the owner's account.
  - Required CI contexts.
  - Mechanical drift gates.
  - The harness-driven closure of 231 `migration-regression` issues.
  - In-session `/code-review` and `/codex-review`. There are no GitHub review records.
- Stated limits of trust:
  - "re-read live protection before claiming that GitHub enforces the same set" (TESTING.md).
  - "A clean tree with green package tests is the state a parked-mid-review agent is also in" (`l-lessons-wt-teams-orchestration`).
  - "the historical result stays NOT RUN, not PASS" (4430 README).
- Emergency bypasses are human-only: "`ALLOW_WORKTREE_PUSH=1` … Never set this in agent prompts" (CLAUDE.md:86-92).

## How practices changed over time

| Date | Change | Citation |
|---|---|---|
| 2026-03-11 | Repository starts from the earlier Takazudo/zudoc; 106-line CLAUDE.md (Astro era) | `f36cccc2f` |
| 2026-03-12 | `b4push` local gate introduced | `125581cb9` |
| 2026-03-16 | lefthook MDX formatting on commit | `ac3198015` |
| 2026-03-17 | First CLAUDE.md split into `src/CLAUDE.md` | `77391ac47` |
| 2026-03-19 | Feature Change Checklist in CLAUDE.md, a settings drift test and an `/l-sync-create-zudo-doc` skill, added together as "drift prevention" | `37e85dba6` |
| 2026-04-14 | Template drift check and allowlist | `0ba49eb7c` |
| 2026-04-20 | `epic` and `sub` labels begin (`/big-plan` + `/x-wt-teams`) | issue listing |
| 2026-04-27 | First super-epic (#473, Astro to zfb) | #473 |
| 2026-04-29/30 | Parity harness files 739 `migration-regression` issues in two days | issue listing; #663 |
| 2026-05-04 | Master feature checklist | `3c905a9f4` |
| 2026-05-10 | Fixture-settings drift check | `76231b759` |
| 2026-05-13 | Worktree push guard; second CLAUDE.md split | `409eeb581`, `e31dba4b2` |
| 2026-05-19 | `agent-found` label begins | issue listing |
| 2026-05-25 | Parity harness and `l-zfb-migration-check` skill retired | `4f497efb9` |
| 2026-05-27 | Unsafe predev port-kill hooks dropped; a "do not re-add" note goes into CLAUDE.md | `1039ad16a` |
| 2026-06-03 | RELEASE.md created; `tech-debt` label (used 2 days only) | `30f9ed7b6` |
| 2026-06-05 | `needs-decision` label begins | issue listing |
| 2026-06-07 | b4push and CI parity meta-check | `5936a6211` |
| 2026-06-13 | TESTING.md; nightly `exam.yml` with auto-filed `exam-failure` issues | `8236dc91f`, `903c2309d` |
| 2026-06-25 | First ADR (route-injection seam) | `5fdaa36ad` |
| 2026-07-11 | First sticky "Human-check central" dashboard | #2698 |
| 2026-07-15 | "Sweep" super-epics begin (74 by 2026-10-27) | issue listing |
| 2026-07-16 | Lessons-learned skill after a failed multi-wave run; current-only compatibility contract enforced | `l-lessons-wt-teams-orchestration`, `c8b6d3da2` |
| 2026-07-24 | Full-corpus docs accuracy audit epic | #3086 |
| 2026-08-02 | CLAUDE.md hierarchy restructure (root 437 to 214); finished-epic scratch purge; `__inbox/` and `audits/` conventions retired | `fd2124ba1`, `a40bc5fd0` |
| 2026-08-05 | `l-bump-deps` skill folded into RELEASE.md | `a1d8c96d1` |
| 2026-08-19 | Required-checks manifest | `cb07a24b6` |
| 2026-08-20 | Codex adopted: `AGENTS.md`, `.codex/` | `a4dca1e40` |
| 2026-09-19 | `docs/findings/` begins; last `needs-decision` label | `9c6586474` |
| 2026-09-24 | DEPENDENCIES.md dated audits | `6a10f7641` |
| 2026-10-09/10 | Version-state receipt placed at the top of CLAUDE.md; the 11.0.0 tuple becomes "the current checkpoint" on 2026-11-13 | `509172ffa`, `15c22ae1e`, `16d0bfae2` |
| 2026-10 | Shift to Claude Code cloud project threads (`claude/*`); per-release A2 causal-review records (202 findings commits this month) | PR listing; `docs/findings/` |
| 2026-10-11 | `_temp-resource/4430-…` moved to `docs/findings` and deleted | `22c9bc5a2` |
| 2026-11 | Cursor background agents do bumps and releases (`cursor/*`); last `epic`/`sub` labels 2026-11-13 | PR and issue listings |
| 2026-11-27 | Japanese-language `[後日検討]` (consider-later) and `[Backlog]` issues with entry conditions | #4837, #4835 |

## Tried and abandoned

- **Parity harness and auto-filed regression issues.** Introduced around 2026-04-29 (epic #510; skill `l-zfb-migration-check`). Dropped 2026-05-25 (`4f497efb9`). Replacement: the A2 no-stub parity hash gate (CI job "A2 No-Stub Parity Gate") and per-release causal reviews. Stated reason: "obsolete after the cutover".
- **Master feature checklist and per-area audits (`audits/`).** Introduced 2026-05-04 (`3c905a9f4`). Deleted 2026-08-02 (`a40bc5fd0`). Nothing replaced it as a standing artefact. Reason: "completed epic #1360 feature-audit set".
- **The `__inbox/` wave-report directory.** Deleted 2026-08-02 (`a40bc5fd0`), "directory convention itself is retired". Replacement: issue comments and, from September, `docs/findings/<issue>-…`.
- **`l-bump-deps` skill.** Deleted 2026-08-05 (`a1d8c96d1`). Replacement: RELEASE.md "bump, then run the check and fix what it names". Reason: its hand-written pin map "had drifted … a prose map beside it can only rot."
- **`example-skill` and the `check-docs` command.** Removed 2026-04-11 (`77e1a77a3`), "outdated".
- **Predev port-kill hook.** Removed 2026-05-27 (`1039ad16a` "Drop unsafe predev/prepreview port-kill hooks"). Reason: "matching by port alone meant `pnpm dev` would silently kill unrelated apps … do not re-add one" (CLAUDE.md:37).
- **Labels that fell out of use:**

  | Label | Active period | Count |
  |---|---|---|
  | `tech-debt` | 2026-06-03 to 06-04 | 10 issues |
  | `deferred` | 2026-04-26 to 07-06 | — |
  | `mac` | 2026-06-16 to 07-21 | — |
  | `migration-regression` | to 2026-06-27 | — |
  | `needs-decision` | to 2026-09-19 | — |
  | `no-auto` | to 2026-10-01 | — |
  | `super-epic` | to 2026-09-25 | — |
  | `epic` and `sub` | to 2026-11-13 | — |
  | `blocked-on-upstream` | never applied | 0 |

  Inferred: the Regime 2 move to cloud-agent project threads replaced label-driven epics and sweeps. No commit or issue states this.
- **Merging worktree children on green tests.** Tried in the Theme Core epic (#2812, 2026-07-16). Replaced by "Merge only on the child's explicit completion report" (`l-lessons-wt-teams-orchestration`).
- **Product scope removed:** the Tauri desktop apps (`af2fb3ce6`, 2026-11-12); `zudo-doc-online`, extracted to a private repo (`f005f0c15`, 2026-08-11); `ai-chat-worker` marked deprecated (`e31dba4b2`). These are product changes, but each took its nested CLAUDE.md with it.

## Claims versus evidence

- **Author says** (README): "a `--continue-on-error` equivalent is deliberately *not* the fix". Backed: README points to `packages/zudo-doc/CLAUDE.md`'s `#3129` section, which exists (CLAUDE.md:37 cites it).
- **Author says** (TESTING.md): `.required-checks-manifest` has 26 contexts and "A deliberately failing `Type Check` on scratch PR #3523 produced GitHub's `mergeStateStatus=BLOCKED`". The manifest count is verified (26). I did not re-read live branch protection; TESTING.md itself says to re-read it.
- **CLAUDE.md:** "35-step suite". Verified (35 `step` calls). An inline comment in the same script says 34.
- **CLAUDE.md:** "a generated project's config is a SINGLE file … emits the locked ~20-file minimal manifest". Verified against `BAREBONE_MANIFEST` (20). Skills and a fixture CLAUDE.md say 12 or 17 (P8).
- **Agent says** (#663): "`migration-regression` open count is **0**". Consistent with the listing: all 745 `migration-regression` issues are closed. 231 were closed by a script on hash mismatch, not by reading.
- **Agent says** (TESTING.md L1 row): "903 tests (901 passed, 2 skipped)" and "2,988 tests". Not verified; running tests is out of scope. There are 433 `*.test.ts` and `*.spec.ts` files.
- **Agent says** (#3443): the claim that "Both regression tests were verified to fail against the pre-fix guard" cannot be verified from git.
- **Implicit claim:** the commit trailers suggest agent share is about 40%. Untrailered commits such as `fd2124ba1` are written in the same agent style, so the true share is higher.

## Costs, limits, and what does not transfer

- **Cost:**
  - Every pin bump touches CLAUDE.md, DEPENDENCIES.md, the changelogs and the A2 hashes, and adds a causal-review document.
  - 2,406 merge commits (34%) come from the epic, wave and super-epic branch hierarchy.
  - Allowlists accrete (the fixture allowlist went from 87 to 133 entries).
  - TESTING.md and RELEASE.md each passed 850 lines.
  - Committed zip diagnostics under `docs/findings/`.
- **Suits:**
  - A single owner with heavy agent parallelism.
  - A framework that ships a generator, a template and a showcase, which must agree byte for byte. That is why template, fixture and pin drift checks pay off.
  - Frequent upstream bumps of the owner's own toolchain.
- **Does not transfer:**
  - Golden-hash parity and per-release evidence records assume a deterministic static-site output.
  - The orchestration (`/big-plan`, `/x-wt-teams`, `zdev`) lives in an external personal repo (`Takazudo/claude-resources`), so the management model cannot be reproduced from this repository alone.
  - A team with human reviewers would not accept "no required PR reviews" as a "deliberate solo-maintainer deviation".
- **Limits observed:**
  - Drift gates protect structured facts but not prose numbers (P8).
  - The hypothesis-style checklists were built per migration and deleted afterwards, so there is no running "where does the product stand against intent" view.
  - Sweep and label discipline faded when the workflow moved to cloud agents.

## Notable excerpts

- AGENTS.md (HEAD): "`CLAUDE.md` is the canonical source of project instructions. Read it, and any more specific nested `CLAUDE.md`, before changing files; this document adds Codex workflow guidance without duplicating the project handbook."
- `.claude/skills/b4push/SKILL.md` (HEAD): "The step list, its exact count, and step numbers all drift too often to hand-keep here. Read the numbered header comment at the top of `scripts/run-b4push.sh` …"
- `a1d8c96d1` (2026-08-05): "check:pin-parity already enforces every pin location authoritatively, so a prose map beside it can only rot."
- `fd2124ba1` (2026-08-02): "Fix 10 verified-outdated claims, each re-confirmed still wrong at edit time … the 9-step feature procedure now lives only at root (the generator copy had already drifted on the same tagGovernance error)".
- `.b4push-ci-parity-allowlist` (HEAD): "NO SILENT EXTENSIONS: every new allowlist entry needs a # reason: comment."
- TESTING.md "Anti-Gaming Rules": "Gate edits need fresh-context review … Route these through a code review that reads the gate file from scratch — do not rely on the author's summary."
- `l-lessons-wt-teams-orchestration` SKILL.md: "'Tests pass + tree clean' is not 'the agent is done.' … A clean tree with green package tests is the state a parked-mid-review agent is also in."
- #3443 comment (2026-08-18): "**#3439's premise did not survive measurement.** … The #3429 DTP incident's cause **remains open**; no fix was invented for it."
- #4555 body: "This dashboard is **unpinned** because the connected GitHub tools do not expose issue pinning."
- `docs/findings/4430-zfb3-migration/README.md`: "the historical result stays NOT RUN, not PASS".

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Canonical root CLAUDE.md; AGENTS.md only defers to it | P4, P12 | 2026-08-20 | in use | `AGENTS.md`, `a4dca1e40` |
| Directory-scoped nested CLAUDE.md, split in periodic restructure passes | P4, P5 | 2026-03-17 | in use | `77391ac47`, `e31dba4b2`, `fd2124ba1` |
| Version-state receipt at the top of CLAUDE.md (and DEPENDENCIES.md) | P1 | about 2026-10-09 (`509172ffa`, `15c22ae1e`) | in use (high churn) | CLAUDE.md:3 |
| One canonical Feature Change Checklist across packages, with a drift test | P5, P8 | 2026-03-19 (`37e85dba6`) | in use | CLAUDE.md:193-216 |
| Mechanical drift gates with `# reason:`-allowlists (template, fixtures, pins, generated scripts) | P8, P2 | 2026-04-14 | in use | `scripts/check-*`, allowlists |
| Meta-gates: b4push↔CI parity, required-checks manifest↔workflow | P8, P10 | 2026-06-07 / 2026-08-19 | in use | `check-b4push-ci-parity.mjs`, `.required-checks-manifest` |
| Removed-feature survivor scan (compatibility contract) | P8 | 2026-07-16 (`c8b6d3da2`) | in use | `scripts/check-compatibility-contract.ts` |
| Skills point at scripts instead of copying lists | P8, P4 | by 2026-08 | in use | `.claude/skills/b4push/SKILL.md` |
| Full-corpus docs-accuracy audit by parallel readers | P8, P7 | 2026-07-24 | occasional | #3086 |
| Anti-gaming rules (skip, flaky or delete needs a linked issue; gate edits need fresh-context review) | P10, P3 | 2026-06-13 | in use | TESTING.md |
| @flaky tracking-issue guard | P3, P10 | by 2026-06 | in use | `check-flaky-tracking-issue.mjs` |
| Nightly exam that files and closes deduped issues | P2, P10 | 2026-06-13 | in use | `exam.yml`, `file-exam-issue.sh` |
| Golden A2 parity hashes plus per-release causal review | P2, P10 | 2026-10 | in use | `docs/findings/*-a2-causal-review.md`; RELEASE.md |
| Epic, sub and wave plans with disjoint file sets and per-task model choice | P9 | 2026-04-20 | changed (rare since Oct) | #3086, #3443 |
| Worktree children cannot push; manager merges and runs heavy gates | P9, P10 | 2026-05-13 | in use (rule) | CLAUDE.md:67-97 |
| Lessons-learned skills | P9, P6, P11 | 2026-07-16 | in use | `.claude/skills/l-lessons-*` |
| `agent-found`, `needs-decision`, `no-auto` labels plus periodic sweeps | P3, P11 | 2026-05-19 to 2026-07-15 | abandoned or faded (last labels Sep to Nov) | issue listing; #3443, #4300 |
| Sticky "Human-check central" dashboard | P10, P11 | 2026-07-11 | in use (one open, #4555) | #4555 |
| Master feature checklist (hypothesis-like) | P7, P1 | 2026-05-04 | abandoned after epic | `3c905a9f4`, `a40bc5fd0` |
| Auto-filed parity-regression issues driven to zero | P7, P1, P2 | 2026-04-29 | abandoned after cutover | #663, `4f497efb9` |
| Migration matrix with explicit NOT RUN / PARTIAL verdicts | P1, P10 | 2026-09 | frozen as history | `docs/findings/4430-zfb3-migration/README.md` |
| ADRs with Status lines | P6 | 2026-06-25 | in use (2 ADRs) | `packages/zudo-doc/docs/adr/` |
| Dated dependency audits with "Decided against (with blockers)" | P6 | 2026-09-24 | in use | DEPENDENCIES.md |
| "Do not re-add" notes beside removed mechanisms | P6 | 2026-05-27 onward | in use | CLAUDE.md:37, `1039ad16a` |
| `_temp-resource/` committed scratch, deleted on merge | P12, P9 | 2026-04 | in use | `_temp-resource/README.md` |
| Scheduled purge of finished-epic scratch | P12, P11 | 2026-08-02 | in use (occasional) | `a40bc5fd0`, `22c9bc5a2` |
| Consider-later issues with explicit entry conditions | P3, P6 | 2026-11-27 | in use | #4837 |
| `unreleased.mdx` changelog pages | P1, P3 | 2026-09 | in use | `src/content/docs/changelog/*/unreleased.mdx` |

## Open questions and thin evidence

- The orchestration skills (`/big-plan`, `/x-wt-teams`, `/x-as-pr`, `zdev -m -isask`, `/claudemd-refactor`) live in `Takazudo/claude-resources` and were not read. Their prompts determine much of the observed issue structure.
- Who wrote issue bodies: all are posted under `Takazudo`. Their style and the "agent-found" label imply agents, but which, if any, the owner typed by hand cannot be told from GitHub data.
- The August drop in trailered commits (27%) is unexplained. Codex adoption is a guess; no commit says so.
- Whether the owner reads PR diffs: there are no GitHub reviews. The week-long open window on #4853 suggests some owner checking, but this is inferred.
- Why Regime 1 (labels, sweeps, epics) faded after October: no commit, issue or doc states a reason. The evidence is only the counts.
- Test counts in TESTING.md were not verified (I did not run the tests).

No evidence found for: none. All of P1 to P12 have evidence.
