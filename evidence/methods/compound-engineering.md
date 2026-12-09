# Compound engineering

Compound Engineering is Every's plugin of agent skills (39 in the README at HEAD). It runs a brainstorm, plan, work, review, compound loop. The compound step writes each verified lesson into a learnings store in the repo (`docs/solutions/<category>/*.md` with YAML front matter), and later planning and review runs search that store and read the lessons back.

## Studied

- **Main repository:** https://github.com/EveryInc/compound-engineering-plugin, studied on 2026-12-09.
  - HEAD `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, 2026-12-08, "feat(afg): verify local readiness during repository welcome (#2150)".
  - Size and age: 1,668 commits (`git rev-list --count HEAD`). The first commit is `77de729c`, 2025-10-09, "Initial commit: Every Marketplace for Claude Code".
  - Releases: 250 tags, 137 of them `compound-engineering-v*`, ending at `compound-engineering-v3.40.0` (2026-11-30). The 3.0.0 tags are dated 2026-04-22.
  - GitHub API on 2026-12-09: 26,381 stars, 2,062 forks, 102 open issues.
- **Authors:** `git shortlog -sn HEAD` gives Trevin Chow 999, Kieran Klaassen 277, github-actions[bot] 142, semantic-release-bot 25, Matt Van Horn 23.
  - This differs slightly from the scouting lead (991 and 276).
  - Since 2026-09-01, Trevin Chow wrote 250 of 356 commits.
- **Model-written share:** 411 commit messages carry a `Co-authored-by:` trailer naming Claude or Anthropic, and 106 contain "Generated with". The lead said 379 and 104. My grep counts every trailer line, so one commit with two such lines counts twice.
  - 88 of the last 100 merged PRs carry an "Agent Disclosure" or "Model:" line (`gh pr list --state merged --limit 100`).
  - Inferred: most recent changes are written by a model and steered by one maintainer.
- **Adopters checked in depth:** blobless clones, read with git only. HEAD at time of study:
  - Runfusion/Fusion `eaa4917a1` (2026-12-03)
  - mvanhorn/printing-press-library `c20989f43` (2026-12-09)
  - safe-global/safe-wallet-monorepo `6778df398` (2026-12-09)
  - uzh-bf/klicker-uzh `46e389708` (2026-12-08)
  - Jamf-Concepts/jamf-cli `41a7f4e` (2026-12-07)
  - udecode/kitcn `1d24842` (2026-12-07)
  - daviseford/aos-reminders `ea2668f` (2026-12-08)
  - EvilBit-Labs/opnDossier `f4322fd` (2026-12-09)
  - VirgilSecurity/virgil-crypto-c `0e475720` (2026-11-06)
- **Helper scripts** live under `/tmp/claude-1000/s/562493055157/scratchpad/tools-methods/compound-engineering/`:
  - `cs.sh` runs a code search and lists the repositories in the first 100 hits.
  - `adopter.sh` counts commits per artefact path against all commits since the artefact first appeared.
  - `deep.sh` gives monthly activity, authors, `problem_type` values, statuses and pointers from instruction files.
  - `readback.sh` lists citations from plans to learnings and checks whether the plan was added after the learning.
- **Issues and pull requests read:**
  - The 30 most-commented issues (`gh issue list --state all --limit 400`, sorted by comment count; about 518 issues exist).
  - Keyword searches with `gh search issues` for stale, drift, outdated, docs/solutions, tokens, "too many", abandon and learnings.
  - Read in full: #1999, #726, #494, #655, #751, #884, #866, #2090, #2091, #1503, #1626, #945 and #2083.
  - PR bodies read for the design reasons: #635, #666, #921, #1508, #1624, #1625, #1683, #1772, #1979, #1982, #838 and #614.

## What it prescribes

**The loop.** README.md@ae7c28d says: "brainstorm the requirements, plan the implementation, work through the plan (which simplifies and reviews what it wrote before opening the PR), then compound the learning -- and repeat with better context." The README skill table groups the skills:
- Core loop: `ce-brainstorm`, `ce-plan`, `ce-work`, `ce-compound`.
- Around the loop: `ce-strategy`, `ce-product-pulse`, `ce-sweep`, `ce-retro`, `ce-compound-refresh` (now a deprecated shim).
- Many on-demand skills: review, debug, ideate, handoff, explain, and others.
- `lfg` runs the whole pipeline hands-off. `afg` runs it on a schedule.
- README also states a ratio: "80% is in planning and review, 20% is in execution".

**Artefacts and who writes them.** All of them are written by the agent, inside the user's repo.

- **The learnings store: `docs/solutions/<category>/<slug>.md`.**
  - Written by `ce-compound`. `lfg` and the plugin's own AGENTS.md invoke it automatically "after a solved, verified problem" (AGENTS.md@ae7c28d line 43).
  - The front matter is defined in `skills/ce-compound/references/schema.yaml` and `yaml-schema.md`:
    - required: `module`, `date`, `problem_type` (a closed enum of 17 values, split into a "bug track" and a "knowledge track"), `component`, `severity`;
    - required on the bug track: `symptoms`, `root_cause`, `resolution_type`;
    - optional: `applies_when`, `tags`, and `retire_when` (added 2026-09).
  - Vocabulary is "corpus-first": reuse the spellings the repo already has.
  - Category directories default from `problem_type`, for example `logic_error -> <root>/solutions/logic-errors/`.
  - A capture writes "One learning per run" (`skills/ce-compound/SKILL.md`@ae7c28d).
- **Reading the learnings back.** A `learnings-researcher` sub-agent prompt is copied into `ce-plan`, `ce-ideate`, `ce-code-review` and `ce-optimize`. It works "grep-first" over the front matter, and first grounds itself in `CONCEPTS.md` (`skills/ce-plan/references/agents/learnings-researcher.md`@ae7c28d).
  - The README claims the arrow back: "`/ce-compound` writes learnings that the next `/ce-plan` reads as grounding... That return arrow is the whole point."
- **The bar for writing a lesson.** A lesson qualifies only if it "is not readily recoverable from the current code, tests, checks, coding standards, comments, or documentation, and losing it would plausibly cause recurrence" (`ce-compound/SKILL.md`, the `ce-durable-bar` block).
- **The cheapest form first (since 2026-11-02).** The skill tries, in order:
  1. "One owner and one way" (reported only);
  2. "A check" (a test or lint rule, kept only after it passes on the tree and fails on the defect in a throwaway copy);
  3. "A standard" (one condition in the nearest `CODING_STANDARDS.md`);
  4. "A learning".
  - When a similar learning already exists, the lesson counts as one that "has come back", and the existing note "is the form that failed". The skill then has to move to a stronger form (`skills/ce-compound/references/form.md`@ae7c28d).
- **Refresh.** `ce-compound refresh [scope]` (formerly `ce-compound-refresh`) audits learnings against the code and classifies each as Keep, Update, Consolidate, Replace or Delete. When unsure it marks a doc `status: stale` (`references/refresh/*`).
- **Plans: `docs/plans/YYYY-MM-DD-NNN-<type>-<slug>-plan.md`.**
  - One "unified plan artifact that grows from requirements into implementation planning". `ce-brainstorm` writes the requirements part and `ce-plan` adds the implementation part.
  - Sections include Product Contract, Implementation Units, Verification Contract, Definition of Done, Scope Boundaries and Open Questions (`skills/ce-plan/references/plan-sections.md`).
  - An "Output contract" gate sizes the plan: Direct (a few sentences), Chat brief, or Durable (a file).
  - Since 2026-06-09, plans carry **no status field**. `ce-work` says: "Do not edit the plan body during execution — progress lives in git commits and the task tracker, and legacy `- [ ]` / `- [x]` marks or a `status:` field are not state" (`skills/ce-work/references/workspace-setup.md`@ae7c28d line 11).
- **Settled decisions.** A decision the user made with the alternatives in view is annotated inline in the plan as `(session-settled: user-directed — chosen over <alt>: <reason>)`. The rule is "Never re-ask a settled decision", and it uses "No sidecar files, no frontmatter registry" (`skills/ce-plan/references/settled-decisions.md`).
- **`STRATEGY.md` at the repo root.**
  - Written by `ce-strategy` through an interview.
  - Holds the target problem, approach, users, key metrics and "tracks".
  - Read as grounding by `ce-brainstorm`, `ce-plan`, `ce-ideate` and `ce-dogfood`, and as the source of metrics by `ce-product-pulse` (`grep STRATEGY.md skills/`).
- **`CONCEPTS.md` at the repo root.**
  - A glossary of domain vocabulary, seeded and then accreted by `ce-compound`. Brainstorm and plan refine it, and the learnings researcher reads it (PR #838).
- **`CODING_STANDARDS.md`.** Review criteria read by `ce-code-review` (PR #1572, 2026-08-28). `ce-setup` drafts it from solution records, and `ce-compound` may add one condition to it.
- **Other artefacts:**
  - `.compound-engineering/config.yaml` and a gitignored `config.local.yaml`, holding `docs_root` and other options;
  - `compound.yaml`, which declares Compound Packs (shared rule folders) and an "agents welcome" contract;
  - `<root>/pulse-reports/`, `<root>/dogfood-reports/` and `<root>/ideation/` (HTML);
  - session handoffs, which are temporary files.
- **Review gates.**
  - `ce-work` will not ship without "a completed review receipt" from `ce-code-review` or an explicit skip phrase: "Silent omit is invalid" (`skills/ce-work/references/shipping-workflow.md` line 23).
  - Review findings that are not fixed pass through a "Residual Work Gate": fix now, file tickets in the project tracker, accept into a `## Unapplied review findings` PR section, or stop.

**Roles.** One developer drives one agent through skills. Sub-agents act as researchers and reviewer personas. A "cross-model pass" sends review or authoring to another provider. The human is asked at menus, and `lfg` and `afg` drop the asking.

## Problems it addresses

- **P1 (where things stand).** It deliberately does *not* keep status in documents. PR #666 (2026-04-24) says: "Progress is derived, not stored. Git is the single source of truth for 'what's done.'" PR #921 (2026-06-09) removed the plan `status` field.
  - It offers no board or status view. Plans say what was intended, and git says what happened.
  - My reading: it addresses P1 by refusing to keep status rather than by giving the human something to look at. Plans in adopters (and in the plugin itself) still carry frozen `status: active` (see Adoption).
- **P2 (a fix comes back).** This is the core claim: the compound step exists so the next agent "does not have to learn the same lesson from scratch" (README).
  - Since #1979 (2026-11-02) the method admits a note alone is weak. "A High score against an existing learning means the lesson has come back although a note recorded it, so a note that has to be looked up did not stop the repeat" (`form.md`). It now prefers tests, lint rules and standards.
  - Evidence that a lesson came back less often because of a learning is absent. Retrieval is measurable (see read-back), but prevention is not.
- **P3 (deferred items vanish).**
  - The method had a file-based todo system (`todos/`, later `.context/compound-engineering/todos/`). It removed the system on 2026-04-21 because it was "a write-mostly queue: reviews produced them, and they rarely got picked up or triaged" (PR #635, https://github.com/EveryInc/compound-engineering-plugin/pull/635).
  - Deferred work now goes to the project's tracker or GitHub Issues, or into the PR body.
  - Plans keep "Scope Boundaries" ("deferred for later" against "outside the product's identity") and Open Questions marked blocking or deferred.
- **P4 (instructions grow).** The plugin fights this hard in its own house:
  - an 8,000-byte cap per SKILL.md, enforced by `tests/codex-skill-prompt-budget.test.ts` (AGENTS.md line 112);
  - "phase-loaded kernels" that move mechanics into references (#1508: `ce-plan` went from 31,069 to 6,899 bytes);
  - PR #161 (2026-02-08): "The plugin was consuming 316% of Claude Code's description character budget... causing components to be silently excluded";
  - PR #1683 moved "always-on" AGENTS.md material into a learning (`docs/solutions/developer-experience/always-on-agents-md.md`).
  - For adopters, the method adds instruction surface: a discoverability line in AGENTS.md, CONCEPTS.md, and CODING_STANDARDS.md.
- **P5 (which part a change belongs to).** The learning schema carries `module`, `component` and `related_components`. "Owning layer" in CONCEPTS.md is about where a mechanism should be spelled out inside the skills themselves, not about the user's code. There is no structured answer for product layers.
- **P6 (decisions do not persist).**
  - Within a pipeline: session-settled annotations in plans ("Never re-ask a settled decision").
  - Across time: knowledge-track learnings (`tooling_decision`, `architecture_pattern`, `convention`) and, since 2026-09, Compound Packs with "settled" and "working rule" status (CONCEPTS.md "Compound Pack").
  - There are no ADRs and no supersede links between learnings. Refresh handles a replaced learning by Replace or Delete.
- **P7 (drift from intent).** `STRATEGY.md` anchors brainstorm, plan and ideate, and `ce-product-pulse` reports the strategy's key metrics.
  - Nothing compares the product against the intent and keeps a record of that comparison: no checklist, and no per-wish status. See the hypothesis section.
- **P8 (docs drift from code).** Two mechanisms:
  - `ce-compound refresh`, with grounding validation and `validate-doc-claims.py`;
  - `retire_when` on learnings (#1772).
  - Both are aimed only at the learnings store and CONCEPTS.md. An open proposal for auditing README, AGENTS.md and CLAUDE.md (#1503, https://github.com/EveryInc/compound-engineering-plugin/issues/1503) is not adopted.
- **P9 (sizing and hand-off).**
  - The plan output-contract gate (Direct, Chat brief, Durable) and a "Sizing test" for unrequested mechanisms.
  - Implementation Units inside one plan, and "Wave contract" rules for parallel workers.
  - `ce-handoff` for continuity across sessions.
  - A request to shard large plans into several files was declined (#751, https://github.com/EveryInc/compound-engineering-plugin/issues/751).
- **P10 (trust and review).** This is the heaviest investment:
  - multi-persona `ce-code-review` and `ce-doc-review` on every Durable plan ("every plan gets 3-5 doc reviewers no matter how small the change is", tmchow in #1999);
  - receipts required for review;
  - cross-model passes with "model identity receipts".
  - The human reads the plan at a menu and the PR. Since #1979, `ce-compound` writes tests and lint rules without asking ("The commit or PR is the review").
- **P11 (overwhelm over time).**
  - The claimed mechanism is the learnings store plus CONCEPTS.md.
  - `ce-explain` produces "explainers" so "the human keeps learning when agents do the writing" (CONCEPTS.md).
  - `ce-retro` looks back over sessions for repeated friction.
  - No artefact summarises the project over weeks.
- **P12 (doc sprawl).** The method adds many folders: plans, brainstorms, ideation, solutions, specs, dogfood-reports, pulse-reports, CONCEPTS, STRATEGY and CODING_STANDARDS.
  - Responses so far: `docs_root` (#1245) relocates all of them under one root.
  - Ideation HTML landing untracked in `docs/ideation` "with no stated lifecycle" (#1626, open).
  - The bar for writing a learning was tightened, and the plugin's own store was culled from 89 to 55 (#1625).

## How it changed over time

- **2025-10-09.** First commit: a "compounding-engineering" Claude Code plugin with agents and commands (`plan`, `work`, `review`, `triage`, `resolve_todo_parallel`), Rails reviewer personas and hooks (`77de729c`). There is no learnings store yet. A `feedback-codifier` agent exists.
- **2025-11-24.** v2.0.0 reorganisation (`8cc99ab4`). This is the first appearance of `docs/solutions/` and `critical-patterns`.
- **2025-11-27.** `/codify` renamed to `/compound` (`dbdd9c66`).
- **2025-12-31.** v2.19.0 adds "learnings discovery - spawn sub-agent per learning" (`1603fa5f`): the read-back half.
- **2026-01-21.** `learnings-researcher` agent added (#106).
- **2026-02-08.** v2.31.0, "Reduce context token usage by 79%". The descriptions were at 316% of Claude Code's description budget, so components were silently dropped (`f744b797`, #161).
- **2026-03-12 to 13.** `ce:compound-refresh` added for maintaining learnings, with "drift classification" (`bd3088a8`, `95ad09d3`). Brainstorm refactored to be "requirements-first" (`4d80a59e`).
- **2026-03-24 to 26.** `deepen-plan` merged into `ce:plan` (#404). The `compound-docs` skill consolidated into `ce-compound` (#390). Todo skills renamed (#368).
- **2026-04-21.** File-based todo system removed (#635, quoted above). Five unused skills and `ce-onboarding` removed (#634, #639).
- **2026-04-22.** 3.0.0.
- **2026-04-24.** "plan is a decision artifact; progress comes from git" (#666). Checkboxes in the plan body stop being state.
- **2026-04-30.** `ce-strategy` and `ce-product-pulse` added. They bookend the loop: "strategy anchors it, pulse closes it" (#614). The strategy doc moved to the root as `STRATEGY.md` (#732).
- **2026-06-02.** `CONCEPTS.md` introduced as a "shared vocabulary substrate" (#838).
- **2026-06-09.** Plans stop carrying `status` (#921).
- **2026-06-22.** Plugin made "skills-only and root-native" (#967). About 13 skills deleted, including `ce-agent-native-audit`, `ce-dhh-rails-style` and `ce-sessions`.
- **2026-07-03.** `ce-sweep` added, which sweeps feedback sources and verifies that fixes merged.
- **2026-07-23.** `docs_root` for relocating every artefact folder (#1245).
- **2026-08-18 to 21.** SKILL.md files cut under Codex's 8 KB cap with references loaded per phase (#1478, #1508).
- **2026-08-24.** The plugin repo itself first gets `STRATEGY.md` (#1539), four months after the skill shipped.
- **2026-08-28.** `CODING_STANDARDS.md` becomes the review criteria (#1572).
- **2026-09-02 to 03.** Capture gated on "durable knowledge" (#1624).
  - Its reason: "The previous wording made 'non-trivial, reusable learning' easy to satisfy after almost any fix... an expensive documentation workflow even when the final code and regression tests already preserved everything".
  - The plugin's own store was then culled: "The store goes from 89 docs to 55". 26 docs deleted because the "Rule already lives in AGENTS.md, a test, a code comment, or a skill reference", 8 merged and 35 trimmed (#1625).
- **2026-09-09.** Compound Packs: shared prescriptive rule folders (#1549).
- **2026-09-11.** AGENTS.md material moved into a learning to keep the always-on file small (#1683).
- **2026-09-24.** `retire_when` on learnings, citing arXiv 2609.12039 (#1772).
- **2026-11-02.**
  - `ce-compound` now chooses "its cheapest durable form" (test, lint rule, standard, learning) and "No confirmation in any mode... This reverses the original brief's ask-first and learning-only limits" (#1979).
  - Refresh folded into `ce-compound`, which removed "47 KB of byte-identical files" (#1982).
- **2026-11-04.** Third-party report "This plugin increases costs 8x without increasing performance" (#1999). The maintainer replied: "The 8x cost is fair feedback... every plan gets 3-5 doc reviewers no matter how small the change is."
- **2026-11-11.** `ce-retro` added.
- **2026-11-20.** Issue #2090: stale marks are written by refresh, but "Nothing that reads learnings checks that mark, so a stale-marked doc keeps grounding new plans and reviews as if it were current." Closed. CONCEPTS.md@ae7c28d now says a stale learning reaches readers "labeled stale".
- **2026-12-03.** `afg` added: autonomous mode per repository (#2096).
- **Churn.** Commits per month peaked at 316 in 2026-03 and have run at about 80 to 210 a month since. `skills/ce-compound` and the older `ce-compound` paths were touched by 125 commits, and `ce-plan` by 179. All `skills/**/*.md` bytes grew from about 0.57 MB (2026-01-01) to about 3.6 MB at HEAD (`git ls-tree -r -l`, summed).

## Adoption in real repositories

**Code search.** GitHub `search/code` on 2026-12-09. Counts are of files, not repositories, and GitHub reports them as estimates. The second figure is the number of distinct repositories in the first 100 hits only.

| Query | Files | Distinct repos in first 100 |
|---|---|---|
| `path:docs/solutions` | 39,040 | not sampled; any repo with that folder name |
| `path:docs/solutions problem_type` | 10,672 | 39; Runfusion/Fusion 19 hits, fakechris/lumenbox 13. The lead said 18 |
| `path:docs/solutions resolution_type root_cause` | 4,208 | 28; Runfusion/Fusion 34 hits |
| `path:docs/solutions "problem_type: workflow_issue"` | 898 | 41 |
| `path:.compound-engineering` | 488 | 48; office952/workos-vscode 17, thatsnotmynameio/sextou 16 |
| `filename:compound-engineering.local.md` (older config) | 133 | 100 |
| `"ce-compound" filename:AGENTS.md` | 129 | 93 |
| `"ce:compound" filename:CLAUDE.md` | 25 | 25 |
| `filename:CONCEPTS.md "ce-compound"` | 311 | 96. The seeded preamble names ce-compound |
| `filename:STRATEGY.md "## Tracks" "Key metrics"` | 162 | not sampled |
| `"Built_with-Compound_Engineering"` (PR badge in docs) | 111 | 76; many are forks or mirrors of the plugin |
| `path:docs/dogfood-reports` | 46 | not sampled |
| `path:pulse-reports` | 1 | not sampled |
| `path:docs/plans "session-settled"` | 3,156 | not sampled; may match prose unrelated to the protocol |

Caveats: the `docs/solutions` folder name is generic. The `problem_type` plus `resolution_type`/`root_cause` front matter is the strongest fingerprint. Several adopters copied the pattern without the plugin (see jamf-cli).

**Adopters checked.** Commit counts come from `adopter.sh`. Read-back counts come from `readback.sh`: citations of `docs/solutions/*.md` inside `docs/plans/*` at HEAD, where the plan was added after the learning. This counts retrieval, not whether behaviour changed.

| Repository | Size and age | CE artefacts, first appeared | Activity on `docs/solutions` | Last touched vs last commit | State |
|---|---|---|---|---|---|
| Runfusion/Fusion | 14,466 commits, 300 MB, 1,360★, started 2026-03 | solutions and CONCEPTS 2026-06-03; plans 2026-06-02; STRATEGY 2026-06-02 | 311 of 6,520 commits since 2026-06-03 (4.8%). Monthly 102/71/79/35/24 (Jun–Oct) against all commits 2617/2631/1009/282/128 | Last solutions 2026-10-23; only 2 commits on main since, both dependabot | Alive until the repo itself went quiet. Plans stopped 2026-07-30; CONCEPTS last 2026-08-29; STRATEGY one commit |
| udecode/kitcn | 848 commits, 452★, started 2025-07 | solutions 2026-01-21; plans 2026-01-23; `todos/` 2026-02-16 | 73 of 711 since 2026-01; 45 in 2026-04 alone | Last solutions 2026-08-26; 62 commits since. Plans still added (2026-12-07, other authors) | Learnings stalled. Todos frozen since 2026-04-29 with `pending` and `in-progress` files |
| Jamf-Concepts/jamf-cli | 1,037 commits, 92★, started 2026-02 | solutions 2026-05-11 | 52 of 549 since 2026-05 (9.5%), peak 22 in 2026-08 | Last 2026-11-19; repo last 2026-12-07 | In use. Pattern copied from printing-press, not from the plugin (commit `a754bd8`) |
| uzh-bf/klicker-uzh | 9,769 commits, started 2017 | solutions 2026-07-16 | 49 of 673 since 2026-07 (7.3%) | Last 2026-11-26; repo last 2026-12-08 | In use, folded into its own wiki with ADRs and its own skills; no CE plugin traces in commit messages |
| EvilBit-Labs/opnDossier | 895 commits, started 2024 | solutions 2026-03-17; STRATEGY 2026-05-03; CONCEPTS 2026-07-18 | 31 of 408 since 2026-03; only 1 of 18 files touched once | Last 2026-11-22; repo last 2026-12-09 | In use. Learnings edited inside fix PRs; one store refresh (#823, 2026-09-01). STRATEGY never updated after creation |
| VirgilSecurity/virgil-crypto-c | 4,541 commits, started 2018 | `.compound-engineering` 2026-04-12; plans 2026-04-20; solutions 2026-04-26 | 14 of 377; 18 of 19 files touched once | Last 2026-08-09; 16 commits since | Dormant along with the repo. 12 plans still `status: active` |
| daviseford/aos-reminders | 1,353 commits, started 2019 | plans 2026-07-31 (deleted later); solutions and CONCEPTS 2026-08-01 | 15 of 191 since 2026-08 | Solutions last 2026-10-02 (39 commits since). CONCEPTS last 2026-12-08 | Learnings stalled; glossary still maintained |
| mvanhorn/printing-press-library | 5,161 commits (github-actions dominated), 2,189★ | solutions 2026-04-18; plans 2026-04-10; `.compound-engineering` 2026-08-18 | 8 of 4,963 (0.16%) | Last 2026-11-12; 433 commits since | Marginal. Authors include CE maintainers Trevin Chow and Matt Van Horn. 28 of 34 plan statuses `active` |
| safe-global/safe-wallet-monorepo | 6,344 commits, started 2022 | solutions 2026-03-05 | 4 commits, one author, 3 files | Last 2026-06-10; 1,427 commits since | Abandoned in place. Sits beside spec-kit `.claude/commands/speckit.*` |

**What the artefacts look like in use.**

- **Read back from later plans.** `readback.sh` counts plan→learning citation pairs where the plan was added after the learning:
  - the plugin itself: 251 of 332 pairs, covering 77 of 124 learnings ever written;
  - Fusion: 104 of 106, covering 33 of 135 learnings;
  - kitcn: 28 of 67, covering 23 of 118;
  - virgil-crypto-c: 30 of 31, covering 14 of 19;
  - printing-press: 3 of 5, covering 3 of 8.
  - In repos without CE plans (klicker, jamf, aos, opnDossier), the pointer is in instruction files instead. jamf-cli's `CLAUDE.md` says "When starting work in a package, grep `docs/solutions/`". Two `.claude/rules/*.md` files there cite specific learnings, which promotes them to always-loaded rules.
  - Fusion's AGENTS.md@eaa4917a1 lines 170, 174 and 196 cite learnings by path.
  - So read-back is real where plans are written with `ce-plan`, but it reaches a minority of learnings in most adopters (Inferred, from the "distinct learnings read back" counts).
- **Schema conformance decays at scale.** I compared `problem_type` values at HEAD with the 17-value enum:
  - the plugin itself: 0 of 82 off-enum;
  - Fusion: 59 of 121 off-enum, with 51 distinct values (`suite_only_flake`, `silent-wrong-answer`, `PostgreSQL fixture cleanup and DDL contention`, ...);
  - jamf-cli: 21 of 30;
  - klicker: 8 of 30;
  - printing-press: 5 of 5 (`bug`, `knowledge`);
  - kitcn: 52 files at HEAD have no `problem_type` at all.
  - Issue #655 (https://github.com/EveryInc/compound-engineering-plugin/issues/655) reports the same in a 230-doc shared store: "877 distinct tag values, 74% singletons"; the same author's comment on #494 adds that "grep-on-frontmatter pre-filtering silently drops docs".
- **Learnings mostly written once.** Files touched in only one commit, out of all learning files ever: Fusion 83 of 135, kitcn 84 of 118, virgil 18 of 19, jamf 18 of 31, klicker 23 of 31. opnDossier (1 of 18) is the exception: learnings are amended in the fix PRs that change the behaviour they describe (e.g. `c064a89`, 2026-11-22).
- **Refresh is rare.** Commit subjects mentioning refresh, stale, prune or cull in `docs/solutions` history:
  - opnDossier: one store refresh (`f6d6ebf`, "docs: refresh solutions store against the current codebase (#823)");
  - aos-reminders: one (`8b95a9c`);
  - klicker: one doc refresh (`dfdc27803`);
  - none in virgil, printing-press or safe. Fusion's matches refresh its own durable-write inventory doc, not the store.
  - Only the plugin itself shows a store-wide cull (#1625). Fusion deleted one learning in its whole history, together with the feature it described (`6a13ad175`, 2026-07-09; `git log --diff-filter=D -- docs/solutions`).
- **Learnings turned into status registers.** Fusion's `docs/solutions/test-failures/suite-only-flakes-observed-register.md` (879 lines, 63 commits) is an open/closed register of flake sightings. Its preamble says: "This register has 6 active observation records". AGENTS.md line 170 makes recording in it mandatory. This is a learning file repurposed as a live status list.
- **Plan statuses rot.** Frozen `status: active` survives in:
  - the plugin itself: 30 of 60 statused plans, dated 2026-03 to 2026-08, e.g. `2026-03-23-001-feat-ce-review-beta-pipeline-mode-beta-plan.md` for a beta that was promoted and deleted in March;
  - Fusion: 30;
  - printing-press: 28;
  - virgil: 12.
  - This is the failure #666 and #921 cite as the reason for dropping status.

## What happens in use

- **Survives:**
  - the `docs/solutions/` store with YAML front matter (all nine adopters still have it at HEAD);
  - a pointer in AGENTS.md or CLAUDE.md telling agents to grep it;
  - CONCEPTS.md where it was adopted (Fusion 74 commits; aos-reminders still edited 2026-12-08);
  - in CE-heavy repos, dated `docs/plans/` files that cite learnings.
- **Gets dropped:**
  - file-based todos: dropped by the method itself (#635) and frozen in kitcn;
  - plan status upkeep: frozen everywhere;
  - plans themselves in some repos: jamf-cli `dc07969` "Remove plans directory (development artifacts)"; aos-reminders has 0 plan files at HEAD after 9 commits;
  - STRATEGY.md upkeep: one commit each in Fusion and opnDossier, and in the plugin itself;
  - refresh: rare; two of the nine adopters (opnDossier and aos-reminders) ran a store-wide refresh, once each.
  - safe-wallet abandoned the store after three files.
- **Replaced or adapted with:**
  - local wikis (klicker: "top-level area guides explain _what_ and _how_, docs/adr/ records _why_, and `docs/solutions/` captures reusable lessons", AGENTS.md@46e389708 line 333);
  - rules files citing learnings (jamf-cli);
  - a hand-named GLOSSARY.md in place of CONCEPTS.md (jamf-cli `a754bd8`);
  - repo-specific `problem_type` vocabularies (Fusion);
  - in user reports: shared stores symlinked across about 15 repos, with a semantic retrieval agent added because grep missed docs (#494, #655).
- **The pattern spreads without the plugin.** jamf-cli's commit says the artefacts were "inspired by cli-printing-press". Inferred: the folder convention is the durable unit, not the skill pack.
- **The activity of the store follows the activity of the person.** In Fusion it dropped with overall commits (Oct: 24 of 128 commits touched it). In kitcn it stopped after one author's burst (45 commits in 2026-04).

## Intent and status: the hypothesis

- **Intent is written down.** STRATEGY.md holds the problem, approach, users, metrics and tracks. Brainstorm requirements live in the plan's Product Contract. Settled decisions are annotated in plans.
- **Nothing turns intent into a checklist of where the product stands.** In detail:
  - plans hold intent for one change, and the method explicitly refuses to keep status in them ("there is no state to go stale", #666);
  - completion is derived from git per plan, not across the product;
  - `ce-product-pulse` reports the strategy's key metrics over a time window. It is the nearest thing to "how are we doing against intent", but it measures usage and errors, not fit to wishes. Its output was originally in `~/pulse-reports/` outside the repo, and the code search finds 1 file under `pulse-reports`;
  - `ce-dogfood` judges a branch's flows against STRATEGY personas and writes a report per branch (46 files in code search);
  - learnings record mismatches after they bite, not a standing map of fit.
- **In adopters, STRATEGY.md is written once and left.** Fusion `last_updated: 2026-06-02` with one commit; opnDossier `last_updated: 2026-05-03` with one commit. Fusion keeps a separate hand-edited `ROADMAP.md` (11 commits, last 2026-07-26).
- **Reading.** The method covers "write the wishes" (STRATEGY, Product Contract) and "write the lessons", but deliberately skips "turn them into checklists that show where things stand". Its authors judge stored status a source of drift. Adopters that want status grow it themselves: Fusion's flake register, and ROADMAP.md. Inferred: this method is evidence that stored status rots unless something re-derives it. It is also evidence that people still want a place to look.

## Costs, limits, and where it does not apply

- **Tokens and time.**
  - #1999 (https://github.com/EveryInc/compound-engineering-plugin/issues/1999): a third-party eval found "increased cost 8x without showing a stat sig perf improvement". The maintainer accepted the cost part and disputed the conclusion's scope. The reporter added that "the plugin text accounted for a huge amount of the input tokens relative to the tool calls."
  - #726: review "extraordinarily expensive", including one looping session that cost about 114 USD.
- **Files to keep up.**
  - Plans (159 in the plugin repo after about 10 months; 282 in kitcn), learnings, CONCEPTS.md (42 KB in the plugin, 49 KB in Fusion), STRATEGY.md, CODING_STANDARDS.md and config.
  - #2083 (https://github.com/EveryInc/compound-engineering-plugin/issues/2083) describes a repo where "a single refresh pull request updated 70 learnings, most of them only to move line numbers".
- **Drift risk.**
  - Learnings cite `file:line` and go stale.
  - Stale marks were not honoured by readers until #2090.
  - Tag and `problem_type` vocabularies sprawl and defeat grep retrieval (#655).
- **Lock-in and churn.** The method changes weekly (137 releases in about 9 months for the plugin tag series; 125 commits on the compound skill). Users report having to refresh the marketplace to upgrade (#556, 10 comments). Artefact formats changed under users: plan status removed, todos removed, refresh folded in.
- **Suits:**
  - a single developer or small team working through agents on a codebase with recurring non-obvious failure modes (integration quirks, flaky tests, platform bugs);
  - people who will let `ce-plan` run, so that read-back happens.
- **Does not suit:**
  - teams wanting a project status view or backlog: it explicitly delegates those to git and the tracker;
  - people who do not plan through `ce-plan` (read-back then depends on agents obeying an AGENTS.md pointer);
  - very small tasks, where the review and plan ceremony dominates (#1999);
  - multi-repo knowledge, which is not supported (#494 open).
- **Author says:** "No telemetry, ever... Adoption and effectiveness inside other people's repos are not observable to us, and this doc shouldn't pretend otherwise" (STRATEGY.md@ae7c28d). The method's authors have no effectiveness data beyond their own repo.

## Claims versus evidence

- **Claim:** "`/ce-compound` writes learnings that the next `/ce-plan` reads as grounding" (README).
  - Evidence: partly backed. Plans cite earlier learnings: 251 pairs in the plugin repo and 104 in Fusion. But most learnings are never cited by a later plan (Fusion 33 of 135; kitcn 23 of 118).
  - #2091 found the README also claimed `ce-brainstorm` reads learnings, "which it does not".
- **Claim:** "Each unit of engineering work should make subsequent units easier" / "Run two remembers" (README; the demo GIF is labelled as a replay of "a real pair of sessions 18 days apart").
  - Evidence: one anonymised demo. No adopter metric. #1999's eval found no significant gain on fresh tasks. The authors concede they cannot observe effectiveness (STRATEGY.md).
- **Claim:** a learning stops repeats.
  - Evidence: the method's own reversal in #1979 ("a note that has to be looked up did not stop the repeat") moves prevention to tests, lint rules and standards. That reversal is backed by the cull in #1625 (26 of 89 docs deleted as redundant with AGENTS.md, tests or comments).
- **Claim:** "Progress is derived, not stored" removes stale status (#666).
  - Evidence: backed for new plans by the template change. Old plans in the plugin repo and in adopters keep frozen `status: active`. Nothing cleans them up; #1625 chose to leave `docs/plans/` alone as "dated records".
- **Claim:** "Compounding is the commitment, and the substrate is where it either happens or quietly doesn't" (STRATEGY.md tracks).
  - Evidence: in adopters, the store stalls when the main author's activity stalls (kitcn, virgil, aos, safe), and refresh is rare.

## Notable excerpts

- "In practice the `.context/compound-engineering/todos/` files were a write-mostly queue: reviews produced them, and they rarely got picked up or triaged." (PR #635, https://github.com/EveryInc/compound-engineering-plugin/pull/635)
- "Stale progress after reverts, rebases, or abandoned work is now impossible because there is no state to go stale." (PR #666, https://github.com/EveryInc/compound-engineering-plugin/pull/666)
- "A High score against an existing learning means the lesson has come back although a note recorded it, so a note that has to be looked up did not stop the repeat." (`skills/ce-compound/references/form.md`@ae7c28d)
- "A lesson earns a durable form only when it holds durable project reasoning that is not readily recoverable from the current code, tests, checks, coding standards, comments, or documentation" (`skills/ce-compound/SKILL.md`@ae7c28d)
- "The store goes from 89 docs to 55" (PR #1625, https://github.com/EveryInc/compound-engineering-plugin/pull/1625)
- "The plugin was consuming 316% of Claude Code's description character budget (~50,500 chars vs 16,000 limit), causing components to be silently excluded." (commit `f744b797`, 2026-02-08)
- "Promotion to enforced behavior is *operator-judgment-only.* ... A lesson only changes behavior if an agent happens to retrieve it and chooses to apply it." (issue #866, https://github.com/EveryInc/compound-engineering-plugin/issues/866)
- "Nothing that reads learnings checks that mark, so a stale-marked doc keeps grounding new plans and reviews as if it were current." (issue #2090, https://github.com/EveryInc/compound-engineering-plugin/issues/2090)
- "My pile is ~230 docs with 877 distinct tag values (74% singletons), and grep-on-frontmatter pre-filtering silently drops docs" (comment on #494, https://github.com/EveryInc/compound-engineering-plugin/issues/494)
- "The 8x cost is fair feedback, and the # of agents run isn't a misconfig. That's the pipeline doing what it's built to do." (tmchow on #1999)
- "This register has **6 active observation records**" (Runfusion/Fusion `docs/solutions/test-failures/suite-only-flakes-observed-register.md`@eaa4917a1)
- "Two artifacts inspired by cli-printing-press, designed to compound over time as institutional memory" (Jamf-Concepts/jamf-cli commit `a754bd8`, 2026-05-11)

## Practice table

| Practice | Problems | Seen surviving in adopters | Citation |
|---|---|---|---|
| Write each verified lesson to `docs/solutions/` with front matter (`ce-compound`) | P2, P6, P11 | yes (9 of 9 still have the store; kitcn, aos and virgil stalled, safe-wallet abandoned) | `skills/ce-compound/SKILL.md`@ae7c28d; adopter table |
| Agents search learnings before planning and review (`learnings-researcher`) | P2, P6 | partly (plan citations in CE-plan repos; AGENTS.md grep pointers elsewhere; a minority of learnings reached) | `learnings-researcher.md`; `readback.sh` results |
| Closed `problem_type` enum and corpus-first vocabulary | P12, P2 | no (off-enum 59 of 121 in Fusion, 21 of 30 in jamf-cli) | `yaml-schema.md`; `deep.sh` |
| Durable bar: write only what code, tests and docs cannot carry | P4, P12 | unknown in adopters; applied in the plugin repo (#1625 cull) | PR #1624, #1625 |
| Cheapest form first: test, lint rule or standard before a note | P2, P10 | unknown (added 2026-11-02, too recent) | PR #1979; `form.md` |
| Refresh learnings against the code; stale marks; `retire_when` | P8 | partly (one store refresh each in opnDossier and aos; none elsewhere) | `references/refresh/*`; adopter commit search |
| CONCEPTS.md glossary seeded and accreted by skills | P6, P12, P11 | partly (Fusion 74 commits to 2026-08; aos maintained; jamf uses its own GLOSSARY.md) | PR #838; `adopter.sh` |
| STRATEGY.md as the anchor for intent, read by plan, brainstorm and ideate | P7 | partly (exists, never updated after creation) | PR #614; Fusion and opnDossier STRATEGY.md history |
| Product pulse reports against strategy metrics | P7, P1 | no (1 code-search file) | `ce-product-pulse/SKILL.md`; code search |
| Unified plan file (requirements, then implementation units) in `docs/plans/` | P9, P7 | partly (kitcn, Fusion, virgil, printing-press; jamf and aos removed plans) | `ce-plan/references/plan-sections.md` |
| No status in plans; progress derived from git | P1, P8 | no (old `status: active` persists; adopters keep writing statuses) | PR #666, #921; status counts |
| Session-settled decision annotations in plans | P6 | unknown (code search 3,156 files, not verified) | `settled-decisions.md` |
| File-based todos for review findings | P3 | no (removed by the method 2026-04-21; frozen in kitcn) | PR #635; kitcn `todos/` |
| Review residuals go to the tracker or a PR section (Residual Work Gate) | P3, P10 | unknown | `ce-work/references/shipping-workflow.md` |
| Mandatory review receipt before shipping; multi-persona and cross-model review | P10 | unknown in adopters (not visible in git) | `shipping-workflow.md` line 23; #1999 |
| Byte caps and phase-loaded skill kernels | P4 | n/a (applies to the plugin's own skills) | PR #1508; AGENTS.md line 112 |
| Discoverability line for learnings in AGENTS.md or CLAUDE.md | P4, P12 | yes (Fusion, klicker, jamf, aos, opnDossier, virgil, printing-press) | `deep.sh` instruction-file grep |
| `docs_root` to gather every artefact folder under one root | P12 | unknown (printing-press and virgil have config; root not checked) | PR #1245 |

## Open questions and thin evidence

- **Read-back is measured only by plan citations and instruction-file pointers.** A `learnings-researcher` run that reads a learning and does not cite it leaves no trace in git. Whether a learning changed what was built is not measurable from repositories.
- **Fusion's slowdown.** Commits on `main` fell from about 2,600 a month to 128 in October and 0 in November. Whether development moved elsewhere (other branches or repos) was not established. Its store looks "stopped" only because the repo did.
- **klicker-uzh and jamf-cli use the `docs/solutions` convention without visible plugin use.** They count as adopters of the pattern, not necessarily of the plugin.
- **printing-press-library is not an independent adopter.** Its authors include the CE maintainers, so it is weak evidence of independent adoption.
- **Recent changes are untested in the wild.** Cheapest-form capture (#1979), Compound Packs, `afg` and `ce-retro` are one to three months old. No adopter evidence for them yet.
- **Code-search counts are file estimates.** `path:docs/solutions` (39,040) includes unrelated repos. The `session-settled` count was not verified. The first-100 samples are concentrated (Fusion supplies 19 to 34 of 100 hits).
- **The #1999 evaluation is a third-party blog** linked from the issue. I did not verify it.
- **#2083's "70 learnings" refresh repository** was not identified.
