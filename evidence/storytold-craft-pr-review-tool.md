# storytold/craft-pr-review-tool

A one-day, Claude-co-authored tray app that grades every open pull request across the craft repositories by a deterministic truth table, with CodeRabbit findings and advisory Claude summaries; it was folded into storytold/craft-repo-status-app the next day and has been left unarchived and undescribed as superseded, while the organisation's rules rollout kept sending it pull requests.

## Studied

- URL: https://github.com/storytold/craft-pr-review-tool
- HEAD studied: `197a26dc9f03825bfb72b8e2cc376af87b54e4d8`, 2026-11-01 11:32:13 -0500 ("Merge pull request #1 from storytold/bt-repo-categories").
- Clone: full clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/storytold-craft-pr-review-tool` (API size 309 KB).
- Date of study: 2026-12-09.
- Sources: every text file at HEAD (65 tracked files; README, CLAUDE.md, Makefile, config template, and code where needed to check claims); the whole history (5 commits, with full messages and stats); all 3 pull requests read in full with comments and reviews; issues (0); labels (9 defaults); repository metadata (not archived, 10 stars, 34 forks). For the successor, the clone of storytold/craft-repo-status-app (HEAD `b35f491`), especially commit `5bdc9aa` and PR https://github.com/storytold/craft-repo-status-app/pull/41. For the rules rollout, the craft-contrib clone (HEAD `1eaa257`), `rfcs/0072-shared-agents-md.md`.
- This repository is small and short-lived; most of its management story is in its successor, which has its own evidence file (`evidence/storytold-craft-repo-status-app.md`).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | Small-medium. 65 files; 7,937 lines of Rust, 2,144 of TypeScript, 218 of Markdown, 246 CSS, 179 TOML. One commit added 16,358 lines. | `( cd <clone> && git ls-files -z -- '*.rs' \| xargs -0 cat \| wc -l )` etc.; `git show --stat 00e4539` |
| Long-lived | No. 2026-10-31 to 2026-11-01 (2 commits in 2026-10, 3 in 2026-11). Superseded on 2026-11-01. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 5 (4 non-merge) | `git rev-list --count HEAD` |
| Authors | echelon (git name Brandon Thomas) 5 of 5. No bots. | `git shortlog -sne HEAD` |
| Model-written signals | 3 of 4 non-merge commits carry `Co-Authored-By: Claude Opus 5.5`; the fourth is "initial commit" (README and `.gitignore`, 3 lines). PR #1 and PR #3 bodies end "Generated with [Claude Code]". | `git log --format=%B \| grep -iE '^co-authored-by:'` |
| One person or tiny team | One person. | `git shortlog` |

Verdict: entirely model-co-authored and one person, but neither large nor long-lived (two days); a snapshot of an agent-built review tool at birth, plus a case of a superseded repository that nobody retired.

## What the project is

- README.md at `197a26d` (168 lines): "A tray app for working through the open PRs on the craft apps. It polls GitHub, grades how close each PR is to landing, reads CodeRabbit's findings, and has Claude summarize PRs and group the ones possibly related. It runs locally, next to Craft Status, and shares its account, config and cache."
- Crates (CLAUDE.md "Layout" at `197a26d`): `pr-core` ("model, CodeRabbit parser, heuristics (`assess`), overlap detection, fetch schedule, disk store and the views the UI reads. No network."), `pr-github`, `pr-claude` ("the Claude CLI call, prompts, schemas and spending ledger"), `craft-pr-review` (Tauri shell); and path dependencies on `../craft-repo-status-app`'s `craft-core` and `craft-github`, which "has to be checked out next to this repo, on a revision that has `craft_core::shared`."
- Views (README "Views"): Apps table, per-app PR list, one-PR page, Review queue ("what someone can act on across every app: Landable, Promising, Reviewable and CI not run").
- The commit that created it (`00e4539`, 2026-10-31) describes the design: "Each PR has independent flags and one status worked out from them by a truth table ... Claude summarizes PRs and groups possibly related ones through the Claude Code CLI, with no tools or settings and a daily spending limit. PR text is untrusted, so Claude can't change a PR's status or quality ... There are too many PRs to inspect at once within the GitHub budget, so lists come first and inspection is doled out best first, within a limit per hour."
- Successor: on 2026-11-01, about five hours after this repository's last merge (16:32 UTC; `5bdc9aa` is dated 21:45 UTC), `5bdc9aa` in craft-repo-status-app moved `pr-core`, `pr-github` and `pr-claude` there "from craft-pr-review-tool at 197a26d, without its git history" (PR #41 there). I confirmed `crates/pr-core/src/assess.rs` is byte-identical between this HEAD and `5bdc9aa` (`diff` empty).

## The management surface

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `CLAUDE.md` | Rules (no raw JS; PR text is hostile; three copies of the status truth table; shared GitHub quota; tests), Layout, TypeScript setup, Commands | 50 lines, 2,727 bytes | 2026-10-31 (`00e4539`) | same | echelon with Claude | Frozen since 2026-10-31; two open/closed PRs tried to replace it (#2, #3) |
| README | `README.md` | Full user and design doc: views, truth table, grading rules, Claude limits, shared cache with Craft Status, polling tiers, build | 168 lines, 9,084 bytes | 2026-10-31 | 2026-11-01 (`da77ab1`) | echelon with Claude | Frozen; does not say the app is superseded |
| Rule-enforcing test | `ui/src/repo.test.ts` | No committed JS; `index.html` loads only compiled files | 31 lines | 2026-10-31 | same | echelon with Claude | Frozen |
| Status truth table, three copies | `crates/pr-core/src/assess.rs` (`headline`), `ui/src/model.ts` (`STATUS_HELP`), `README.md` | One decision table in code, in-app help and docs | - | 2026-10-31 | 2026-10-31 | echelon with Claude | Frozen (moved to successor) |
| Config template | `craft_pr_review_config.template.toml` | Tunables: budgets, Claude limits, first-party owners, sensitive paths | 74 lines | 2026-10-31 | 2026-11-01 | echelon with Claude | Frozen |
| CI, templates, bots | none in repo | No workflows; inherits the org PR template from storytold/.github | - | - | - | - | - |
| Pull requests | GitHub | #1 merged (Type column); #2 closed (house rules copy); #3 open (shared AGENTS.md) | - | 2026-11-01 | 2026-11-24 | echelon; FredApps | Rollout PR open, unattended |

## How work flows

Unit 1, the only feature change after creation (cross-repository):
1. Intent: Craft Status began watching libraries, assets, CI and tooling repositories (https://github.com/storytold/craft-repo-status-app/pull/39, merged 2026-11-01 16:07 UTC).
2. This app reads the same repo list, so https://github.com/storytold/craft-pr-review-tool/pull/1 (opened 16:30:41 UTC) added a Type column from `craft_core::category_of`. Body: "Needs a `craft-repo-status-app` checkout with #39 next to this repo. Tested with `make test` and `make check`." Commit `da77ab1` has a Claude trailer.
3. No review; merged by echelon at 16:32:13 UTC, 92 seconds after opening.
4. Follow-up: about 5 hours later (2026-11-01 21:45 UTC) the successor PR #41 was opened and this code moved out.

Unit 2, the organisation's rules rollout into a superseded repository:
1. FredApps opened https://github.com/storytold/craft-pr-review-tool/pull/2 on 2026-11-06 ("Copy the shared house rules into AGENTS.md"): RFC-0006 house-rules blocks generated by `house_rules.py write` from storytold/craft-common-actions, an `.github/workflows/house-rules.yml` that "calls the shared check", and CLAUDE.md reduced to `@AGENTS.md`. It "names this repository's Tauri and TypeScript UI as the exception in rust rule 4." Sizes reported: "Core block: 3,052 bytes. Root `AGENTS.md`: 8,856 bytes."
2. 2026-11-14, FredApps commented that the copied blocks had gone stale within eight days: "Since then, `standards/house-rules-rust.md` has gained `Unicode-3.0` (RFC-0026 ...), so the rust block was out of date. I regenerated both blocks".
3. 2026-11-24, FredApps closed #2 (12:14 UTC): "this copies the RFC-0006 house rules, which RFC-0072 (storytold/craft-contrib#72) obsoletes", six minutes after opening https://github.com/storytold/craft-pr-review-tool/pull/3 (12:08 UTC): the RFC-0072 `craft-agents` block at craft-contrib `e0bf5c9` plus a `## This repository` section "about 2.8 KB, under the 4 KB limit", with a table mapping every old CLAUDE.md rule to a new bullet ("None is dropped"), and the same scope statement as in the successor's PR #56: "The repository is a maintainer tool, not a Craft app. Shared rule 11 is about Craft apps, so its Tauri shell and TypeScript UI are stated as facts here."
4. Review: aiongg commented (2026-11-24): "'New code gets tests' reads as a rule and goes further than shared rule 27 (a test earns its place); stated as where tests live it stays a convention." No response, no merge; open at study time.
- What it shows: the rollout treats the repository list in RFC-0072 (which names craft-pr-review-tool, `rfcs/0072-shared-agents-md.md` "Rollout" step 3) as authoritative; nothing in that list or in this repository says the app was retired three weeks before the first rollout PR.

## Findings by problem

### P1 Cannot tell what is done

- What they do: the product grades each PR into one status from a published truth table (README "How PRs are graded") and offers a Review queue. Same design as the successor; see `evidence/storytold-craft-repo-status-app.md` P1.
- For this repository itself: nothing says it is finished or superseded. The repository's state ("done, replaced by the PRs tab of Craft Status") can only be learned from the successor's PR #41.

### P4 The instructions keep growing

- CLAUDE.md has one version (50 lines, 2,727 bytes). The two rollout PRs would have replaced it with an `AGENTS.md` of 8,856 bytes (#2, house-rules blocks plus local text) or about 11 KB (#3, shared block of about 8 KB plus a 2.8 KB section). Inferred: the shared-rules scheme roughly triples to quadruples the instruction size of a small tool repository.
- The repository-section size limit cited in #3 ("under the 4 KB limit") was later dropped in craft-contrib: `d6f6dfe` (2026-12-06, "RFC-0072: AGENTS.md stays minimal instead of under a byte limit") replaced "`## This repository` under 4 KB, measured in bytes" with "stay minimal: only what an agent needs on every task".

### P6 Decisions do not persist

- The design decisions are written as rules with reasons (CLAUDE.md: "Claude's opinion can make a PR look harder and mark it interesting, nothing else: the status and quality in `pr_core::assess` must never depend on it."). They persisted by moving: the successor's CLAUDE.md carries them nearly verbatim (`diff` between `5bdc9aa:CLAUDE.md` and this CLAUDE.md shows the same "PR text is hostile" and "three copies" bullets).
- The organisation's own rule system changed under the rollout PRs: RFC-0006 house rules (#2) were obsoleted by RFC-0072 (#3) within 18 days. Inferred: rules-as-files copied into many repositories churn at the speed of the RFC process, and each change costs one PR per repository.

### P8 Documents drift from the code

- The README still says "It runs locally, next to Craft Status, and shares its account, config and cache" and "`⌘⇧Y` summons it from anywhere"; the successor's README says "Don't run a separate Craft PR Review alongside it: both would write to the same PR cache and spend the same quota" and its PR #41 says "`⌘⇧Y` is gone". This repository was never updated, is not archived (`gh api repos/storytold/craft-pr-review-tool --jq .archived` returns `false`), and has no notice (`grep -iE 'deprecat|archiv|moved|superseded|folded'` over README and CLAUDE.md finds nothing).
- The copied house-rules blocks in PR #2 went stale in eight days (FredApps's comment of 2026-11-14), and were then obsoleted.
- Three-copy truth table: the README table and `STATUS_HELP` in `ui/src/model.ts` match `assess::headline` (I checked the successor's identical `assess.rs`; the README table here is identical to the successor's).

### P10 Cannot trust the output

- The product's trust model: deterministic grading; Claude runs "with no tools, MCP servers or settings (`pr_claude::cli_args`)" (CLAUDE.md) and "its answers are only shown as text. It can mark a PR harder or interesting, but can't change its status or raise its quality or ease." (README "Claude"); a daily spend cap ($5) and hourly run cap (12).
- On its own changes: no CI workflow in the repository (only GitHub's CodeQL code-scanning checks ran on PR #1: 3 passed, per `gh api repos/storytold/craft-pr-review-tool/commits/da77ab1/check-runs`), no review; PR #1 merged 92 seconds after opening on the agent's report of `make test` and `make check`.

### P11 Overwhelm over time

- A superseded repository left open still attracts work: 34 forks (all created 2026-11-01 23:40 UTC or later, after the fold-in, per `gh api repos/storytold/craft-pr-review-tool/forks`) and two rollout PRs (one still open) after its retirement. Inferred: every unretired repository adds to the list that org-wide processes iterate over, and to what reviewers must look at.

### P12 Document sprawl

- For one product there were, for a day, two repositories with overlapping READMEs and CLAUDE.md files; after the fold-in, the old pair remains as a second, stale source of truth.

No evidence found for: P2, P3, P5, P7, P9.

## Intent and status: the hypothesis

Not found. The repository records design decisions (truth table, trust model) and implements them; it has no record of wishes checked against the product, and nothing records its own status (superseded).

## Instruction files in detail

| File | Commit | Date | Lines | Bytes | Note |
|---|---|---|---|---|---|
| `CLAUDE.md` | `00e4539` | 2026-10-31 | 50 | 2,727 | Only version. Sections: Rules (5 bullets), Layout, TypeScript setup, Commands |
| `AGENTS.md` (proposed, PR #2, closed) | FredApps fork | 2026-11-06/14 | - | 8,856 | RFC-0006 core and rust house-rules blocks plus local rules; with a `house-rules.yml` workflow |
| `AGENTS.md` (proposed, PR #3, open) | `26ccd10` (fork) | 2026-11-24 | - | 10,932 (`gh api 'repos/FredApps/craft-pr-review-tool/contents/AGENTS.md?ref=26ccd10'`); local section "about 2.8 KB" per PR body | RFC-0072 shared block plus `## This repository` |

The CLAUDE.md here is the parent of the successor's: the successor's first CLAUDE.md (2026-10-12) had the no-JS rule and the tests rule; this one (2026-10-31) added "PR text is hostile", the three-copies rule and the shared-quota rule, which the successor then absorbed on 2026-11-01.

## What the human reads and what is trusted

- The app is built for a human to read a ranked queue and the reasons behind each status, not every PR. Claude's summaries are shown but never decide.
- On this repository: the owner merged his agent's PR in 92 seconds; the only other reader was the org rollout (FredApps, aiongg).

## How practices changed over time

- 2026-10-31 15:17 UTC: "initial commit" (README stub).
- 2026-10-31 17:03 UTC: the whole app in one Claude-co-authored commit (`00e4539`, +16,358 lines, 65 files).
- 2026-11-01: README link fix (`8c2cc6d`); Type column (PR #1, `da77ab1`, `197a26d`).
- 2026-11-01 (later the same day): code moved into craft-repo-status-app (`5bdc9aa`, PR #41 there).
- 2026-11-06: rollout PR #2 (RFC-0006 house rules).
- 2026-11-24: #2 closed as obsoleted by RFC-0072; #3 opened (shared AGENTS.md); open at 2026-12-09.

## Tried and abandoned

- A separate review app beside the status app: introduced 2026-10-31, abandoned 2026-11-01 by folding it into craft-repo-status-app. Stated reason (successor PR #38 and #41): the two apps "share a budget and were set to walk the same PRs"; "one tray app". Not archived.
- RFC-0006 house-rules blocks with a CI check (PR #2): introduced 2026-11-06, abandoned 2026-11-24, replaced by the RFC-0072 shared `AGENTS.md` (PR #3). Stated reason: "RFC-0072 ... obsoletes" RFC-0006. craft-contrib RFC-0072's motivation: "RFC-0006 put a 3 KB generated block into each repository and left the rest to local text. The local text grew: across 28 public repositories, the same rule appears in up to 20 wordings".

## Claims versus evidence

- README "It runs locally, next to Craft Status": no longer the intended use; contradicted by the successor's README.
- PR #3 "Every rule from the old `CLAUDE.md` now lives in `## This repository`. None is dropped": not verified line by line here (the fork file was not read); the mapping table in the body lists all five Rules bullets and the Layout, TypeScript and Commands sections.
- PR #3 "The repository section is about 2.8 KB, under the 4 KB limit": the limit itself no longer exists in RFC-0072 since `d6f6dfe` (2026-12-06).
- Commit `00e4539`: "PR text is untrusted, so Claude can't change a PR's status or quality": backed by the design of `pr_core::assess` (status from `headline` over signals; I checked the signal list in the successor's identical file) and by `cli_args`.

## Costs, limits, and what does not transfer

- The one-commit, 16,000-line app shows how fast an agent can produce a full tool; the next-day merge into another repository shows the cost of that speed: an orphaned repository with stale docs that org-wide processes still target.
- The review-triage design (deterministic grade, advisory LLM, budgeted inspection) transfers to any maintainer facing more PRs than they can read; it does not help a solo developer who reads every PR.

## Notable excerpts

- CLAUDE.md (`197a26d`): "**PR text is hostile.** Titles, bodies and comments are written by anyone who can open a PR, and Claude reads them. They reach the DOM only as text nodes, links leave the app only through `open_url` (GitHub only), and the Claude CLI runs with no tools, MCP servers or settings (`pr_claude::cli_args`)."
- CLAUDE.md (`197a26d`): "**GitHub quota is shared** with Craft Status: same account, 5000 GraphQL points an hour. ... This app gives way: its floor (`budget_floor`) is far above Craft Status's, and it never waits on the lease."
- PR #2 comment (FredApps, 2026-11-14): "Since then, `standards/house-rules-rust.md` has gained `Unicode-3.0` ..., so the rust block was out of date."
- PR #2 close (FredApps, 2026-11-24): "Closing: this copies the RFC-0006 house rules, which RFC-0072 (storytold/craft-contrib#72) obsoletes."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Deterministic PR status truth table with three synchronised copies | P1, P8, P10 | 2026-10-31 | Moved to successor | `00e4539`; CLAUDE.md |
| LLM summaries advisory only, tool-less CLI, spend caps | P10 | 2026-10-31 | Moved to successor | README "Claude"; CLAUDE.md |
| Rules enforced by a repository test | P4, P6 | 2026-10-31 | Frozen here; in use in successor | `ui/src/repo.test.ts` |
| Fold a sibling app into the main one, move crates without history | P12 | 2026-11-01 | Done; old repo not retired | https://github.com/storytold/craft-repo-status-app/pull/41 |
| RFC-0006 house-rules blocks plus CI check | P4, P8 | 2026-11-06 (here) | Abandoned 2026-11-24 | https://github.com/storytold/craft-pr-review-tool/pull/2 |
| RFC-0072 shared AGENTS.md with a facts-only local section | P4, P6 | 2026-11-24 (here) | Proposed, unmerged | https://github.com/storytold/craft-pr-review-tool/pull/3 |

## Open questions and thin evidence

- Why the repository was not archived after the fold-in; no statement found.
- Whether the RFC-0072 rollout list will drop it; not visible here.
- Two days of history: everything about long-run practice must come from the successor and the organisation's other repositories.
