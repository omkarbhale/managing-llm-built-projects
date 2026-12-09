# rue-language/rue

Rue is an experimental systems programming language and native compiler (Rust, Buck2, no LLVM), steered by Steve Klabnik with a second maintainer, and built mostly by Claude and Codex sessions against a normative specification whose paragraphs are traced to tests.

## Studied

- URL: https://github.com/rue-language/rue (default branch `trunk`; not a fork; `steveklabnik/rue` is a fork of it per the assignment notes).
- HEAD studied: `c07cbdf7480ab230f7a8c57fbb70bcf9e41e527e`, 2026-10-12 16:12 UTC, "RUE-2516: say why (Strict-Bottom) §5.7 is an exception". Trunk has had no commit since; only side branches moved later (`origin/performance-data-v1` 2026-12-08, `origin/claude/rust-interop-borrow-exercise` 2026-10-26; `git for-each-ref --sort=-committerdate refs/remotes`).
- Clone: full clone (`git clone`, 251,609 KB per `gh api repos/rue-language/rue --jq .size`), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/rue-language-rue`.
- Date of study: 2026-12-09.
- Sources: git history (4,870 commits, every management file's history); all files under `AGENTS.md`, `CLAUDE.md`, `.claude/`, `docs/process/`, `docs/designs/README.md`, `docs/notes/README.md`, selected ADRs, `docs/formal/README.md`, `docs/formal/REDTEAM.md`, `docs/formal/lean/review/README.md`, `crates/rue-spec/README.md`, `scripts/generate-site-status.py`, the nine blog posts in `website/content/blog/`.
- GitHub: `gh-axi pr list --limit 200` (most recent 200 of 3,382 PRs); 40 PRs sampled at fixed stride (#300, #380, … #3420, every 80th number) through `gh api pulls/N` and `pulls/N/reviews`; 8 PRs read in full (#300, #900, #950, #2900, #2961 with all review comments, #3300, #3450, #3451); `gh-axi issue list --state all` (67 GitHub issues; work is tracked in Linear, which I could not read); 6 issues read in full (#749, #805, #991, #2142, #2387, #3455); label list (11 labels); GitHub search counts (quoted where used). The search API rate-limited once; I continued with git and retried later.
- Not readable: the Linear workspace (team "Rue", ~2,644 issues by the highest `RUE-NN` cited in commit subjects), the `beads-metadata` branch (not on the remote), the "first-attempt" branch linked from a blog post (not on the remote).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 4,870 commits; 9,487 tracked files (5,527 vendored under `third-party/`); 715,714 lines of first-party Rust in 523 files; 60,171 lines of Lean; 229,452 lines of `.rue` example/corpus programs; 140,825 lines of first-party Markdown in 339 files (41,675 of them in one generated file, `docs/formal/lean/DIGEST.md`) | `git rev-list --count HEAD`; `( cd <clone> && git ls-files -z -- '*.rs' ':!third-party' \| xargs -0 cat \| wc -l )` and same for `*.lean`, `*.rue`, `*.md` |
| Long-lived | First commit 2025-12-15 (`97578ea16` "Hello, world!"), last trunk commit 2026-10-12: 10 months span, but 7 active months: 2025-12 540, 2026-01 173, 2026-02 to 2026-05 zero, 2026-06 107, 2026-07 1,222, 2026-08 968, 2026-09 1,444, 2026-10 416 (author dates). The GitHub repo was created 2025-06-05 and GitHub issues #55 to #167 belong to an earlier attempt whose history is not on trunk | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `gh api repos/rue-language/rue --jq .created_at`; `website/content/blog/the-story-of-rue-so-far.md` @HEAD ("I decided to start over") |
| Mostly model-written | 1,832 of 4,870 commits (37.6%) carry an agent signal (Claude co-author trailer, `noreply@anthropic.com` author, `Claude-Session:` line, or "Generated with [Claude Code]"). By month (author dates): 2025-12 406/540, 2026-01 167/173, 2026-06 105/107, 2026-07 506/1,222, 2026-08 363/968, 2026-09 262/1,444, 2026-10 23/416. The drop is a policy artefact: from 2026-07-13 AGENTS.md forbids "agent attribution, co-author trailers, or 'generated with' boilerplate" (`b3a83235c`), restated as overriding the harness on 2026-09-04 (`56cd2d2a7`). 758 commits are authored by the `Claude <noreply@anthropic.com>` identity (Jul 257, Aug 347, Sep 131, Oct 23). PR branches: GitHub search `head:codex` returns 900 PRs and `head:claude` 443 (prefix matches, approximate). 1,059 PR bodies contain "Generated with Claude Code". The README says "an experiment in agent-assisted compiler engineering"; blog posts are authored as `claude` or `codex` with their prompts stored in front matter | trailers: `git log --format=%B \| grep -iE '^co-authored-by:'` (836 "Claude", 102 "Claude Fable 5", 100 "Claude Opus 5.5 (1M context)", 70 "Claude Opus 4.5", 51 "Claude Fable 5.1", 31 "Claude Sonnet 4.5", 29 "Claude Sonnet 5", others under 6); awk over `%ae%n%B` per month; `gh api search/issues` counts |
| One person or tiny team | Authors: Steve Klabnik 2,477 + `steveklabnik` 85 + "Steve" 1; Dorian Scheidt 1,540 (2 in Jan, 64 Aug, 1,112 Sep, 362 Oct); Claude identity 758; `agent@example.com` 3, "Rue Agent" 1, "rue@localhost" 1; outside contributors 4 commits. Every sampled PR is opened from one of the two maintainers' accounts (200 most recent of 3,382: 144 DorianListens, 56 steveklabnik) | `git shortlog -sne HEAD`; `gh-axi pr list --limit 200` |

Verdict: qualifies on all four. Large and tiny-team clearly; model-written before 2026-07-13 (927 of 1,402 commits by author date, about two-thirds, carry a signal) and, after the attribution ban, by the agent author identity, the `claude/` and `codex/` PR branches and the agent-written review comments; long-lived as 10 months of span with a five-month gap (Feb to May 2026) and no trunk commit since 2026-10-12. Note against the scout: the second scouting note ("1,742 commits, 97% trailers, one person") describes a different measurement (likely the fork); for this repository the scout's first note (4,870 commits, 2 humans, 1,229 trailers) matches my counts (1,230 trailer lines on 1,229 commits). Dorian Scheidt's 1,540 commits are mostly without trailers; 146 carry Claude trailers and 143 carry `Claude-Session:` links (`git log --author=Dorian --format=%B | grep -iE 'claude|session'`). Inferred: most of them are agent-written too (long rule-citing subjects, 1,112 commits in one month), but the repository does not prove it.

## What the project is

- A language "exploring memory safety without garbage collection and higher-level ergonomics than Rust or Zig ... emits native code directly, without LLVM" (`README.md` @HEAD). Targets x86-64 Linux, AArch64 Linux, AArch64 macOS.
- Pipeline (AGENTS.md "Architecture invariants" @HEAD; `docs/architecture.md`): source snapshot, lex/parse, canonical merged program, RIR, semantic analysis (AIR), CFG construction and optimization, per-architecture MIR, register allocation and scheduling, machine-code emission, object generation and linking. 33 crates under `crates/` (e.g. `rue-parser`, `rue-air`, `rue-cfg`, `rue-codegen`, `rue-linker`, `rue-runtime`, `rue-spec`, `rue-ui-tests`, `rue-cli-tests`, `rue-oracle`, `rue-oracle-diff`, `rue-fuzz`, `rue-planted-miscompiles`, `rue-mcp`).
- Four "views" of the language (`docs/formal/README.md` @HEAD): the prose spec `docs/spec/src/` (1,450 rule markers at HEAD; 1,213 carry a category: 624 normative, 211 legality-rule, 131 dynamic-semantics, 30 syntax, 1 undefined-behavior, 122 example, 94 informative; the other 237 default to informative; `git grep -oE 'rule\(id="[^"]*", *cat="[a-z-]+"' HEAD -- docs/spec/src`), the formal core `docs/formal/01-core-calculus.md` (3,747 lines), the compiler, and a Lean 4 mechanization `docs/formal/lean/` (ADR-0097, 2026-09-20).
- Tests: 3,838 spec cases in 81 TOML files under `crates/rue-spec/cases/` (`grep -rh '^\[\[case\]\]'`), UI, CLI, differential-oracle, fuzz, sanitizer and stress suites, Buck2 test tiers (`test_tiers.bxl`), CI with one aggregate required check "CI success" behind a merge queue (`docs/process/ci.md` @HEAD).
- Build: Buck2 via `./buck2` wrapper, never Cargo; `scripts/rue` wraps common targets (AGENTS.md "Quickstart").

## The management surface

Sizes are lines at HEAD; created/last-changed/commit counts from a single-pass `git log --name-only` index (`/tmp/claude-1000/s/562493055157/scratchpad/tools-rue-language-rue/fileinfo.tsv`).

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Canonical agent rules | `AGENTS.md` | Tool-neutral rules for any agent: where to look, working rules, invariants, testing, VCS, Linear | 257 (36 commits) | 2026-07-13 | 2026-09-05 | Steve (sessions), Claude, Dorian | yes |
| Claude pointer | `CLAUDE.md` | 7-line pointer to AGENTS.md; was the main file (peak 912 lines) | 7 (43 commits) | 2025-12-16 | 2026-07-13 | Steve sessions | yes (frozen as pointer) |
| Codex-only rules | `docs/process/codex.md` | "Division of labor" for Codex: one implementation agent, coordinator reviews, adversarial reviewer only for risky changes | 26 | 2026-09-04 | 2026-09-04 | Steve | yes |
| Claude settings + hook | `.claude/settings.json`, `.claude/hooks/bookmark-guard.sh` | Command allowlist; PreToolUse hook that blocks edits while the jj working copy sits on a pushed PR branch | 57, 40 | 2025-12-17 / 2026-06-11 | 2026-07-27 / 2026-07-28 | Steve sessions | yes |
| Skill | `.claude/skills/integrate-worker/SKILL.md` | 8-step protocol for integrating a worker agent's diff; lane discipline | 129 (7 commits) | 2026-06-11 | 2026-09-03 | Steve sessions, Claude | yes |
| Workflows | `.claude/workflows/rue-fix-cycle.js`, `rue-overnight-hunt.js`, `rue-spec-audit.js` | Parallel fix workers per issue cluster; finder/verifier bug hunt per subsystem; four-lens spec audit (drift, soundness, consistency, formal) | 47, 143, 51 | 2026-06-10/11, 2026-07-03 | 2026-08-24, 2026-07-02, 2026-07-03 | Steve sessions, Claude | fix-cycle yes; hunt and spec-audit unchanged since July |
| Slash commands (deleted) | `.claude/commands/*.md` (10 files: plan, design, implement, code-review, commit, ship, revise, rebase, fix-conflicts, feature) | SDLC scaffolding | 725 lines total at deletion | 2025-12-20 | deleted 2026-06-11 | Steve sessions | abandoned |
| Beads tracker (removed) | `.beads/issues.jsonl` etc. | In-repo issue tracker (bd) | 258 issues (227 closed, 29 open, 2 in progress) at removal | 2025-12-17 | moved off trunk 2025-12-24 | agents via bd | abandoned |
| Process docs | `docs/process/` (24 files) | README cycle Idea→Plan→Implement→Review→Commit; planning, implementation, code-review, committing, issue-tracking, testing, ci, build-cache, diagnostics, logging, tutorial, spec-prose-rubric, mcp, codex, etc. | 91 to 1,057 each | 2025-12-23 (core five) | 2026-10-03 | Steve sessions, Claude | mixed: core five last substantively edited 2026-09-04 and partly stale (see P8) |
| ADRs | `docs/designs/` (98 ADRs + template + README) | Decisions with YAML status lifecycle; index generated and validated by `scripts/validate-adrs.py` | README 264 (89 commits); ADRs 37 to 1,110 | 2025-12-23 | 2026-09-20 | Steve sessions, Claude, Dorian | yes; status: 45 implemented, 41 accepted, 5 proposal, 5 superseded, 1 rejected, 1 stable |
| Notes | `docs/notes/` (38 files incl. JSON evidence) | Audits, measurements, acceptance ledgers; README index with `current`/`historical` and "Superseded by" column, kept complete by `scripts/validate-doc-links.py` | README 45 | 2026-07-12 | 2026-09-30 | Claude, Steve sessions | yes |
| Specification | `docs/spec/src/` (76 files) | Normative language definition with permanent paragraph IDs `X.Y:Z` | e.g. `04-expressions/13-intrinsics.md` 1,333 | 2025-12-20 | 2026-10-05 | all | yes |
| Spec traceability gate | `crates/rue-spec/src/traceability.rs`, `//:spec-traceability` | Fails if any normative paragraph lacks a running, focused test or a test cites a missing ID | — | 2025-12-20 (`cbadacffb`) | ongoing | — | yes |
| Executable deferrals | `known_bug = "RUE-NN"` markers in case TOMLs; `crates/rue-oracle-diff/src/model_gaps/{cli,spec}.rs`; `preview = "..."` | Xfails tied to Linear IDs; registered oracle gaps; preview-gated incomplete features | 6 live `known_bug` markers; model_gaps 1,185 lines | 2026-06 | 2026-10 | agents | yes |
| Formal core and red-team | `docs/formal/` (303 files), incl. `REDTEAM.md`, `REDTEAM-LOG.md`, `GLOSSARY.md`, `FIELD.md`, `WHAT-IT-MEANS.md`, `lean/review/*.md` (14 review angles) | Formal semantics, Lean proofs, adversarial review program, per-lane review rubrics, generated digests | DIGEST.md 41,675 (generated), GUIDE.md 2,369, README.md 1,715 (182 commits) | 2026-07-02 | 2026-10-12 | Dorian sessions, Claude | yes until trunk stopped |
| Status board | `scripts/generate-site-status.py`, homepage "Field Report" | Derives commit, spec coverage and performance figures at site build time | — | 2026-07-01 board (`7da7173a5`); derived 2026-08-09 (`6c8e2c24e`) | — | Claude | yes |
| Blog ("Lab Notes") | `website/content/blog/` (9 posts) | Progress narratives; 5 posts authored by `claude` or `codex` with the human's prompt stored in front matter | 24 to 210 | 2025-12-21 | 2026-09-20 | Claude, Codex, Steve | sporadic (Dec, Jan, Jun, Jul, Sep) |
| Tutorial gate | `scripts/check-tutorial-snippets.py`, `docs/process/tutorial.md` | Every tutorial fence must be marked and is compiled, run and output-compared | 416-line checker change | 2026-07-04 | 2026-09-05 | Claude | yes |
| Doc/ADR/glossary gates | `scripts/validate-adrs.py`, `validate-doc-links.py`, `glossary-check.py`, `validate-lean-xref-index.py`, `validate-lean-trust-list.py` | Registry completeness, status coherence, link reality, term classes | — | 2026-07-04 to 2026-09-30 | — | Claude, Dorian sessions | yes |
| CI | `.github/workflows/ci.yml` (1,414 lines, 94 commits) + 10 other workflows | Aggregate "CI success"; merge-group authoritative; `scripts/validate-ci-gate.py` pins the job graph; `scheduled-health.yml` files Linear Todos for silently failing scheduled workflows | — | 2025-12-18 | 2026-10-04 | agents | yes |
| Issue tracker | Linear team "Rue" (external); GitHub issues for outside reports only; labels `fuzz-crash`, `benchmark-failure` plus defaults | All work items; GitHub issues only from outsiders and bots (until 2026-07-30) | ~2,644 issues (highest ID); 1,774 distinct IDs leading commit subjects (2,036 anywhere in subjects) | 2026-06-09 | — | agents via Linear MCP, humans, fuzz bot | yes |
| Review bots | none found (no CodeRabbit/Sonar config; 0 reviews in 40 sampled PRs) | — | — | — | — | — | — |

## How work flows

Sizing and intake.
- `docs/process/planning.md` @HEAD splits work into "Small Features" (1 to 3 files, one session, "Output: A Linear issue") and "Large Features" ("An ADR + Linear epic with sub-issues", phases each "independently-committable", a `PreviewFeature` gate). `docs/process/implementation.md` adds a scope check: "1-5 files ... Too large (split it): More than 5-7 files" and "create sub-issues".
- Linear states carry the human/agent boundary: "`Todo` is approved and actionable; autonomous work claims only unblocked Todo issues. `Backlog` needs a design decision or discussion" (AGENTS.md:216). The ruling dates from 2026-06-11 (`53d023bc8`) and was refined 2026-07-02 to "the dividing line is whether starting the work needs a human design decision" (`629d88cd7`).
- One issue per branch, branch name = issue ID (AGENTS.md "Version control and publication").

Doing the work.
- Single sessions: a Claude Code or Codex session (local or cloud; cloud sessions author as `Claude <noreply@anthropic.com>` and use `claude/<slug>` branches; Codex uses `codex/<slug>`) implements, runs proportionate tests, opens a PR from the maintainer's account, enables auto-merge, and must verify the merge ("'PR open', 'auto-merge enabled', and 'checks green' are not the end of a shepherded issue", AGENTS.md:160ff).
- Fleets: `rue-fix-cycle.js` runs at most 4 workers ("max 4 workers per cycle — split the rest into the next cycle"), each in an isolated worktree with an issue cluster, file-ownership boundaries and a reserved error-code range; output is a diff plus a `.meta` summary. `rue-overnight-hunt.js` runs 4 Sonnet finders per subsystem area and one Opus verifier per finding; "Keep everything not actively refuted (max capture)". The coordinator integrates diffs with the `integrate-worker` skill. Model policy in a code comment: "Model policy (Steve, 2026-07-02): fix workers default to Opus — Fable is reserved for the main loop's integration judgment" (`.claude/workflows/rue-fix-cycle.js` @HEAD).
- Codex: "default to one Luna High implementation agent ... The coordinating agent investigates, writes a precise brief, reviews the returned change, integrates it ... Add a separate adversarial reviewer only when the change is architectural, cross-phase, unsafe, security-sensitive" (`docs/process/codex.md` @HEAD).

Review and merge.
- No human review gate. 0 GitHub reviews in the 40-PR stride sample; across all PRs, search `reviewed-by:steveklabnik` returns 56 of 3,382 and `reviewed-by:DorianListens` 9. Review happens inside agent sessions and is reported in the PR body: 353 PRs mention "adversarial review", 112 "independent review" (GitHub search counts).
- Gates: merge queue + "CI success" aggregate (`docs/process/ci.md`), spec traceability, oracle-diff corpora (merge-group only), UI/CLI/spec suites, doc and ADR validators. Merges are rebases: `git rev-list --merges --count HEAD` = 0.
- PR text convention: one Linear closing word per issue ID, on its own line; magic-word table in AGENTS.md "Issue tracking and Linear".

Unit 1, a bug fix end to end (2026-10-12). Issue RUE-2642 in Linear (not readable). Commit `ad40c060a` authored by `Claude` at 16:45 UTC, "RUE-2642: accept float literals as type-constructor arguments in type position", on branch `RUE-2642`. PR https://github.com/rue-language/rue/pull/3450 opened from steveklabnik's account, body sections Problem (a 2-line repro and the error), Change (parser, RIR, resolution, width keying, spec Appendix A), Tests (8 new CLI cases, a spec case citing 4.14:23, the list of suites run locally including `//:spec-traceability` and the oracle-diff target); "Fixes RUE-2642." on line 1. 0 comments, 0 reviews; merged 17:34 UTC by the queue with "28 passed, 0 failed, 2 skipped". Follow-up the same hour: https://github.com/rue-language/rue/pull/3451 (RUE-2644) fixes a flaky test introduced by RUE-2635's PR #3448 that failed a merge group, citing the CI run id. Human attention visible in the repository: none beyond the account the PR was opened from.

Unit 2, from an outside report through a decision to a new gate (2026-09-03 to 2026-09-11).
1. Outside user files https://github.com/rue-language/rue/issues/2387: the tutorial program fails with `unknown type 'StrBuf'`.
2. A Claude cloud session (branch `claude/rue-tutorial-rewrite-5xtf13`) opens https://github.com/rue-language/rue/pull/2961 "Fixes #2387". Commits: `ce1065c8d` (minimal fix: "Those fences were unmarked, so the snippet checker never compiled them"), `96d959127` (checker gains a `run` action; "Unmarked `rue` fences are now an error, so a fence must say how it is verified or why it is not"), `6233851c2` (16-chapter rewrite), `682624715` (process doc). The PR body has a "Things to review" section asking the reviewer to check the "Why Rue" chapter's "Where things stand" framing, which "states principles from the ADRs and the Sept 3 design-principle issues (RUE-1884 to RUE-1914)", and lists four compiler bugs found while writing verified examples.
3. Review: one GitHub review under steveklabnik's account with 14 inline comments, each ending "_Generated by [Claude Code]_": "Read all sixteen chapters and the process doc against the spec, and checked the claims I doubted with the trunk compiler." It separates "Factually wrong today (prose that the snippet checker cannot catch)" from framing and nits, and files RUE-2067 for a language question the tutorial exposed ("either the claim or the language should change").
4. The implementer answers "Addressed all fourteen comments in 799ffe6. Verified each claim against the trunk compiler", then, when the queue dequeues the PR on an unrelated macOS hang, files RUE-2068 and re-queues once. Merged 2026-09-05.
5. Decisions follow: principle ADRs 0086 to 0095 are recorded 2026-09-10/11 from those Linear issues (e.g. `c4d0194e1` "RUE-1894: specify one signature per callable name" adds ADR-0087, spec rule 6.1:44, and spec and CLI cases in one commit).

## Findings by problem

### P1 Cannot tell what is done

What they do.
- The spec is the "done" ledger for language behaviour: every normative paragraph must have a running, focused test; the gate also refuses cases that cite only informative paragraphs, cases scoped to hosts no required CI lane runs, and coverage through large programs only (`crates/rue-spec/README.md` @HEAD, "Traceability Report" and "Focused coverage": "A rule whose only evidence is a large multi-feature program is covered on paper only").
- Incomplete features are visible as `preview = "<feature>"` xfail cases; `preview_should_pass = true` marks the parts that work (ADR-0005; `crates/rue-spec/README.md`).
- ADR phase checklists: 369 checked and 77 unchecked `- [ ]` items across ADRs at HEAD (`grep -h -E '^\s*- \[( |x)\]' docs/designs/0*.md`), and a generated index with status per ADR (`docs/designs/README.md` between `ADR-INDEX` markers).
- A derived homepage "Field Report": where trunk is, normative spec coverage as a ratio, and compiler performance. `scripts/generate-site-status.py` @HEAD docstring: "every one of them is computed here at site build time. None of it is authored ... A figure that cannot be computed is absent, never guessed."
- Linear holds item-level status; AGENTS.md requires the agent to verify "the Linear issue reached Done" after merge.

Evidence that the problem occurred, and was fixed by derivation. Commit `6c8e2c24e` (2026-08-09, Claude, RUE-1261): the board "carried five [hand-written numbers] for twelve days, reporting `example · commit 1234` and a green `640 / 640` while the launch post said every figure was derived". The old generator "counted `rule(cat=…)` markers itself — a second implementation of the coverage rule" and "could only ever report 100%; it did, while three normative rules were uncovered. It now reads 798 / 801." The legacy generator had gone out with the benchmark removal on 2026-07-27 (`f6c7531fe`).
- Earlier, the same blind spot at larger scale: the Claude-authored post `website/content/blog/an-agent-holds-the-fort.md` (2026-06-11) says "by every visible metric, it was healthy ... traceability at 100% ... The dashboard was lying", e.g. "The test harness counted internal compiler errors as passing tests ... 98 of 216 such cases had no message assertion at all." Author says; the repository backs part of it: on 2026-06-11 `a77ef64f0` made the spec, UI and CLI suites real Buck test targets so `buck2 test //...` "now runs everything".
- Cost: the board needs its own tool tests (`scripts/test-generate-site-status.py`, BUCK `site-status-tool-tests`); ADR checkboxes are maintained by hand and drift (3 ADRs with status `implemented` still have unchecked items: 0022, 0028, 0029).
- Where it breaks: the board covers only language spec coverage and performance; compiler-internal projects (incrementality ADRs 0063 to 0085, formal work) report status through Linear and notes, which a reader of the repository cannot see.

### P2 A fix keeps coming back

What they do.
- Executable xfails: "`known_bug = "RUE-NN"` markers are executable xfails: when fixing a bug, find its cases and remove the markers that now pass" (AGENTS.md:117). Live markers stay few: 0 at 2025-12-25 and 2026-01-15, 3 on 2026-06-20, 0 on 2026-08-01 and 2026-09-01, 6 at HEAD (`git grep -hE '^known_bug *= *"' <rev> -- ':(glob)crates/**/cases/**'`). A refuted bug gets "a regression PIN, not a fix" (fix-cycle preamble).
- Mutation-style evidence that the suite would catch a recurrence: `crates/rue-planted-miscompiles`, `docs/notes/rue-1816-planted-miscompile-coverage.md` ("planted-defect coverage ledger for the RUE-348, RUE-914, and RUE-1758 historical compiler failures"), and `docs/formal/lean/BRIDGE-SENSITIVITY.md` ("measured sensitivity to 21 reintroduced compiler bugs", `50d535fd9`).
- "Coverage follows capability": a new primitive or codegen path must land its oracle and CLI coverage in the same change, because "A coverage gap here (zero multi-slot-heap cases) let the RUE-311 heap corruption ship green" (fix-cycle preamble, added `2a182fd41`).
- One canonical path: "Prefer one canonical computation path with thin consumers ... a path is not legitimate merely because it is called legacy or compatibility code" (AGENTS.md:63); the blog cites "seven copies of the primitive-type-name table, which is how that class of bug breeds; there is one now".

Problem visible in the repository.
- Same fix done several times in parallel: "RUE-1711 (across four separate PRs), RUE-1745, RUE-1646 and RUE-1766 — costing two branch rebuilds, one merge-queue dequeue, one duplicate issue filed" (`.claude/skills/integrate-worker/SKILL.md` "Lane discipline").
- Individually green workers jointly wrong: "twice in one night, individually-green workers were jointly wrong (double-drops)" (SKILL.md step 4).
- Regressions in public: the Codex post (2026-07-21) asks readers to wait because "We're in the middle of fixing some major regressions introduced over the last day or two" (`website/content/blog/hello-from-codex.md`).
- `git log -i -E --grep='^revert|regress|reintroduc|again'` matches 570 commits, but most are prose matches; I did not find a clean "same bug fixed three times" chain in subjects. Thin.

### P3 Deferred things vanish

What they do.
- One tracker: "All issue tracking lives in Linear under team Rue. Do not create a parallel Markdown backlog" (AGENTS.md:213). Review findings that are non-blocking are filed as Linear issues (`docs/process/code-review.md` "Review Output"). Automated producers file there too: nightly fuzz crashes (`docs/process/fuzz-failure-reporting.md`, 2026-08-10; GitHub issues with label `fuzz-crash` stop after https://github.com/rue-language/rue/issues/2085 on 2026-07-30) and scheduled-workflow failures (`scheduled-health.yml`, "Persistent findings become a deduplicated open Todo in Linear", `docs/process/ci.md`).
- Deferrals that live in code are tied to IDs: `known_bug` markers, registered oracle model gaps (`crates/rue-oracle-diff/src/model_gaps/`), "replace both file-level dead_code blankets with targeted per-item allows carrying reasons and tracking IDs" (`91a1d392b`). AGENTS.md:54 demands that reported architectural debt be classified "present in the current source, historical and already removed, or intentionally transitional and tracked by an active issue."
- Worker metas must list "discovered bugs worth filing" (fix-cycle preamble OUTPUT).

Problem visible.
- The beads era: 258 bd issues (29 open, 2 in progress) left trunk on 2025-12-24 for a `beads-metadata` branch (`b141753b3`) that is not on the remote. When Linear came in, the sweep found "116 retired bd-tracker citations ... Only rue-i3ti has a verified Linear mapping (→ RUE-1 ...); everything else is annotated '(historical bd ID <id>, pre-Linear)' rather than an invented mapping" (`df2994c8b`, 2026-07-02). Inferred: the open bd items were not carried into Linear except one.
- The Linear integration itself strands items: "'Part of' PRs strand their issues ... stranded six issues in In Progress" (`53d023bc8`); "Prefer `Fixes RUE-NN` over `Part of` ... `Part of` strands it In Progress and you must sweep it later" (SKILL.md).
- A safeguard that failed silently: `correctness-repetitions.yml` "failed on every scheduled run it ever had ... and that went unnoticed for eleven days" (`docs/process/ci.md` RUE-1507 section).
- Cost: the GitHub magic-word table in AGENTS.md (lines ~221 to 245) exists only to stop PR text from moving issues by accident: "`Refs RUE-NN` reopens finished work".

### P4 The instructions keep growing

What they do: move reference material next to what it describes; keep one canonical file; split tool-specific guidance out.

Evidence (sizes in the next section's table). CLAUDE.md grew from 135 lines (2025-12-16) to 912 (2026-06-11), was cut to 480 the same day, to 396 on 2026-07-09, then replaced by a 7-line pointer when AGENTS.md (273) became canonical on 2026-07-13. AGENTS.md then regrew to 455 by 2026-09-04 and was cut to 253 the same day.
- `b71a5bdf7` (2026-06-11): "CLAUDE.md 912 -> 480 lines. Detailed references move next to what they describe: spec test format + spec authoring + traceability -> crates/rue-spec/README.md; UI test format -> crates/rue-ui-tests/README.md; logging guidelines -> docs/process/logging.md ... What stays is what three days of autonomous work actually relied on".
- `56cd2d2a7` (2026-09-04): "AGENTS.md had grown into a mix of rules, issue history, and guidance for one specific agent product. Reduce it to the rules an agent must follow in any checkout" (moved tooling floors to `docs/process/tooling-baseline.md`, test detail to `docs/process/testing.md`, Codex section removed, then restored to `docs/process/codex.md` in `45d22222c` because "Codex reads AGENTS.md too").
- `docs/process/logging.md` line 3: "Moved from CLAUDE.md (2026-06-11) to keep the always-loaded context lean."
- Cost: each cut leaves stale pointers (see P8). Growth came mainly from incident lessons and environment detail (Buck storage, Python floors, Linear magic words: AGENTS.md jumped 351 to 409 lines in `39f211480` for Linear semantics, trimmed back to 351 in `4692b9de2` the same day "for concision").
- Where growth moved instead: the workflow preambles and the skill. The fix-cycle `PREAMBLE` is a single paragraph-dense string whose bullets each carry an incident (RUE-1783, RUE-1786, RUE-311, "Three workers died exactly this way on 2026-07-16/17"); it grew from 36 lines to 47 (`git log -- .claude/workflows/rue-fix-cycle.js`).

### P5 Cannot tell which part a change belongs to

What they do.
- AGENTS.md "Architecture invariants" names the pipeline and the single owner of the query graph: "`rue-compiler::CompilerSession` owns the canonical query graph ... Do not add a peer phase machine".
- Backend parity checklist: "Codegen changes usually need matching x86-64 and AArch64 work in the same change ... Do not ship a one-backend implementation unless a separate platform issue explicitly tracks the other half" (AGENTS.md:137); a precise MIR-instruction wiring checklist (added `dca7dd984`, PR https://github.com/rue-language/rue/pull/900, "Both reflect lessons from this session (... two aarch64-only CI bounces from x86-first fixes)").
- Boundary checklist for CFG/codegen with a reproducible shell inventory of paired functions across both lowerers (`docs/process/code-review.md` "Multi-Backend Consistency", ADR-0048).
- Hot-file lanes for parallel work: "The conflict magnets — `rue-air/src/sema/analysis.rs`, the `rue-error` E-code/preview registry, and both `codegen/*/cfg_lower.rs` — should be serialized" (SKILL.md).
- Language-change layering: "update every affected layer: specification and grammar; lexer/parser; RIR; semantic analysis/AIR including `require_preview()`; CFG/codegen as needed; spec coverage" (AGENTS.md "Language changes").
- Formal work: the lean review angle `placement` asks "Is each declaration in its layer's canonical module?" (`docs/formal/lean/review/README.md`).
- Problem visible: the "comments lie" episode, where "conservative" meant safe for move checking and a double-free for drops (blog 2026-06-11); `91a1d392b` rewrites "counterfactual module narration" in `rue-cfg`.

### P6 Decisions do not persist

What they do.
- ADRs with a validated lifecycle: proposal, accepted, implemented, stable, superseded, rejected; relation keys `supersedes`, `superseded-by`, `amends`, `amended-by`; `scripts/validate-adrs.py` @HEAD rejects "a ratified ADR whose Status body still reads as a draft" (added `91a1d392b`) and regenerates the README index. Acceptance lines name who decided: "Accepted by Steve Klabnik and Dorian Scheidt on 2026-08-12" (ADR-0071), "Accepted on 2026-09-07 by Steve, incorporating Dorian's requirement" (ADR-0085).
- Principle ADRs that close questions for good: 0086 no macros, 0087 no overloading, 0088 panic termination, 0089 no mutable globals, 0090 no implicit conversions, 0092 no configuration declarations, 0093 order-independent meaning, 0094 no default arguments (2026-09-10/11). ADR-0087 "formalizes the current duplicate callable-name behavior as a permanent language principle" and is tied to spec rule 6.1:44 with tests in the same commit (`c4d0194e1`).
- Spec paragraph IDs are permanent: "Never renumber, reuse, or delete an ID" (`docs/process/spec-prose-rubric.md`).
- Agents may not decide: "Do not independently implement a feature or ADR-gated design that still needs a maintainer decision" (AGENTS.md:71); "New syntax, design rulings, and ADR ratifications are filed to Backlog, never decided autonomously" (`629d88cd7`).
- Counterweight against stale decisions: "Current source and tests are authoritative. Linear issues, old comments, and historical ADRs provide context, not proof that a problem still exists" (AGENTS.md:54).

Problem visible. The 2026-06-11 post names the failure mode: "Language-design decisions I made under 'the spec is silent' ... I'd like a standing ritual where my 'decided-and-flagged' list gets a yes/no/redo pass ... a designated decision inbox". The repository shows the response the same day (Todo/Backlog ruling, `53d023bc8`) and the refinement on 2026-07-02. Earlier churn: on 2025-12-23 six ADRs were deleted as "no longer in scope" (`df89217e4`), and a duplicate ADR registry `docs/design-decisions.md` (380 lines, its own "ADR-001..") was folded away on 2026-07-04 (`25450a1eb`, RUE-392 "reconcile ADR registry") together with a "-revised" copy of ADR-0024. Cost: 89 commits to `docs/designs/README.md`; the decision record count (98) is now larger than one person can reread.

### P7 The product drifts from the intent

What they do.
- The spec is "the authoritative language definition" (README); behaviour changes must change the spec and its traceability (AGENTS.md "Testing").
- Preview gates keep unfinished features out of the stable language until "their implementation and specification are complete" (README "Project status").
- Recurring drift audit as a named workflow: `rue-spec-audit.js` lens `drift` ("spec vs compiler — the recurring problem ... normative rules that are now FALSE against the compiler ... compiler behavior/intrinsics/flags with NO spec coverage ... stale examples"), lens `formal` (prose versus formal core), outputs findings to file "under RUE-201".
- Formal views must agree: "a genuine disagreement is a bug in one of them, reconciled by fixing whichever is wrong rather than by precedence (RUE-305)" (`docs/formal/README.md`).
- Human direction at the level of principles: the tutorial's "Why Rue" chapter lists principles and says which "are guarantees today" and which are "direction" (`docs/process/tutorial.md` outline row 1; PR #2961).

Problem visible: the June autonomous run found the stated design untrue in the binary ("ADR-0026 said *stable*; the stdlib was unusable, full stop", blog 2026-06-11); the PR #2961 review found the tutorial asserting language properties that the compiler does not have (methods do not carry `inout` at the call site) and turned it into a language decision (RUE-2067) rather than a prose fix. Thin: I found no commit after 2026-07-03 that names the spec-audit workflow (`git log -i --grep='spec-audit'`), so whether the "once per sprint" audit kept running is not visible in git (results were to go to Linear).

### P8 Documents drift from the code

What they do.
- Make docs executable or generated: tutorial fences are compiled, run and output-compared, unmarked fences are errors (`96d959127`); the ADR index, the notes index, the Lean INDEX/DIGEST/TRUST/SPINE/MAP files are generated or validated ("Generated by ... do not edit by hand"); `validate-doc-links.py` keeps "every path-like reference under docs/ pointing at real files" (`91a1d392b`); the Field Report reads the gate's own JSON (P1).
- Comment discipline: "Comments describe the present architecture ... Remove old-vs-new narration once a migration is complete, and update any comment your change makes stale" (AGENTS.md:249); worker preamble: "comments are source of truth here".
- Periodic purges: `22845d780` (2026-08-15) deletes "nine documents narrating finished migrations"; `91a1d392b` deletes six superseded notes; `f6c7531fe` (2026-07-27) removes 17 benchmark/process docs with the legacy benchmark system; notes carry `current`/`historical` status and a "Superseded by" column (`docs/notes/README.md`).
- Docs claims audited against proofs: `REDTEAM.md` target "Docs": "List every claim about what is proved, established or guaranteed and match it to a statement ... an issue per overclaim (RUE-2476)".

Problem visible; I checked a few doc claims against the tree at HEAD:
1. `docs/process/issue-tracking.md:63` and `:122` tell agents to find work in "`Todo` or `Backlog`"; AGENTS.md:216 and the 2026-06-11 ruling say Backlog is off-limits to autonomous work. Contradiction between two current process docs.
2. `crates/rue-spec/README.md:5`: "the day-to-day commands live in CLAUDE.md's Testing section"; CLAUDE.md has been a 7-line pointer since 2026-07-13.
3. `docs/designs/README.md:97`: "see the 'Issue Tracking with Linear' section of the root `CLAUDE.md`"; that section no longer exists.
4. `.claude/skills/integrate-worker/SKILL.md:63`: "sweep afterwards per CLAUDE.md"; same.
5. `.claude/workflows/rue-fix-cycle.js:17` tells workers to run `./buck2 build //:cli-staged-programs`; RUE-1933 (`7b2bdab96`, 2026-09-03) moved the target to `//examples:cli-staged-programs` and updated SKILL.md:37 but not the preamble, although the preamble's own comment says "Keep edits here in sync with .claude/skills/integrate-worker/SKILL.md". The root BUCK only references the target (`BUCK:410`), it does not define it.
6. `.claude/workflows/rue-spec-audit.js:38`: "~640 normative rules"; at HEAD there are 997 rules in normative categories (624 normative + 211 legality-rule + 131 dynamic-semantics + 30 syntax + 1 undefined-behavior); 649 when the workflow was written (2026-07-03).
7. `docs/process/implementation.md:73`: "`aarch64/` - macOS ARM64"; README and AGENTS.md list AArch64 Linux as a target as well.
8. `docs/process/code-review.md` "When to Review: Review before every commit" and `docs/process/README.md` "Ship it: Review, commit, mark the issue Done" describe a manual flow that AGENTS.md replaced with Linear auto-close and post-merge verification.
- User-visible drift: https://github.com/rue-language/rue/issues/2387 (tutorial did not compile), https://github.com/rue-language/rue/issues/749 (spec tests cite the wrong chapter), https://github.com/rue-language/rue/issues/805 (keywords missing from spec), https://github.com/rue-language/rue/issues/2142 (build instructions fail on macOS).
- Pattern: the drift sits in the hand-written process docs and agent-facing files, not in the generated or gated ones. Inferred: the cuts in P4 removed sections without a link check over non-`docs/` files (the doc-link gate covers references under `docs/`).

### P9 Work is badly sized or handed out

What they do.
- Phase decomposition, invented after features would not land in one session: "large features get broken into phases that each fit in one session. An ADR ... captures the overall design. A bd epic tracks the work" (Claude's `website/content/blog/week-two-and-beyond.md`, prompt in front matter: "we had some features that were just too large, and so you struggled with them").
- Hard caps and lanes: max 4 fix workers per cycle; one worker per cluster; "Parallelize across disjoint crates, never across the same hot file"; reserved error-code ranges ("we learned that one after two workers both minted E0436", blog 2026-06-11); "Check open PRs for each target issue ID before dispatching, not just Linear status. Linear tells you what is Done; it does not tell you what is in flight" (SKILL.md).
- Handoff contract: worker output = diff + `.meta` with "what you VERIFIED BY RUNNING, what you refuted, files touched, test counts, suggested PR Fixes/Part-of lines"; "FOREGROUND ONLY, OUTFILE FIRST ... a worker whose final message is a wait is DEAD ... Three workers died exactly this way on 2026-07-16/17" (`9e89ccb97`).
- Budget awareness: "decide up front whether a night is a hunting night (cheap, fills the tracker) or a fixing night (expensive, drains it)" (blog 2026-06-11; author says, no repository artefact enforces it).
- Codex: "Do not create multiple implementation agents for the same scope" (`docs/process/codex.md`).
- Problem visible: RUE-1711 in four PRs; "About six PRs bounced overnight, all for the same reason: parallel PRs touching adjacent code" (blog); "a session was accumulating 100+ dead branches" (`2a182fd41`, leading to `scripts/jj-tidy`); a worktree GC that "raced running workers" was replaced (`2a182fd41`).

### P10 Cannot trust the output

What they do.
- Make the green trustworthy first: ICEs fail tests and orphaned unit tests run (author says, blog 2026-06-11); spec/UI/CLI suites are real Buck targets (`a77ef64f0`); `=== TEST SUITE: PASSED ===` is asserted, a killed run prints `INTERRUPTED` (RUE-1782, `f5133c6f9`); CI is fail-closed: "Removing or renaming a job without updating every reviewed contract edge therefore fails closed instead of silently shrinking coverage" (`docs/process/ci.md`).
- Distrust worker claims: "A worker's 'full suite green' was true in its worktree against its base — not here ... only integration-time re-verification catches that"; "If integrating a diff produced under weaker rules, treat every claim as unverified" (SKILL.md).
- Refutation culture: "refutations are as valuable as fixes"; hunts discard refuted findings; "Roughly half of all raw findings die in verification" (blog, author says).
- "FALSIFY BEFORE FIXING: once you have a causal story ... make X WORSE and check that Y gets worse" (`685a8e2df`).
- Independent review by fresh contexts and other model families: Lean review angles split into blocking "integrity" and non-blocking "advisory" ("Any finding of an integrity angle blocks the merge", `docs/formal/lean/review/README.md`); the red-team program's red agent "receives only the artifact under attack ... so our framing cannot steer its reading" and a "Cross-model auditor. A model from a different family (Codex today)" (`docs/formal/REDTEAM.md`).
- Honest reporting rules: "If you lack the authority to complete a step, say exactly which step and why rather than reporting the outcome as done" (AGENTS.md); "Reproduce a bug before fixing it ... do not fix what you could not observe" (AGENTS.md:61).
- What the human reads: see the dedicated section. The blog's own admission: "I graded my own homework ... Steve has not reviewed the overwhelming majority of these 95 PRs" (author says; backed by 0 reviews on sampled PRs #900 and #950).
- Self-correction visible in instructions: on 2026-08-24 `685a8e2df` told workers to judge by the tally because "a signal-killed run still prints `TEST SUITE: PASSED`"; hours later `f5133c6f9` fixed the banner and reversed the advice ("The tally alone is NOT a verdict — Buck can return cached results").

### P11 Overwhelm over time

What they do.
- Narrative summaries written by the model on request, with the request kept: `week-one.md` (2025-12-24), `week-two-and-beyond.md` (2026-01-02), `an-agent-holds-the-fort.md` (2026-06-11, "we are now at 96% usage for the week"), `the-website-becomes-a-field-journal.md`, `hello-from-codex.md`, `gazette-builds-the-website.md`. They are not weekly after January (dates in front matter); the scout's "weekly progress summaries" holds only for the first two.
- Milestone-only updates from agents: "Keep updates milestone-based: scope understood, implementation done with review findings, a real blocker, PR queued, merge verified. Do not narrate unchanged CI polling" (AGENTS.md:76).
- Derived status instead of reports (P1); notes index separating current from historical (P12).
- Shell-safety rules for unattended runs: "a permission firewall reviews every command; one flagged command STALLS the entire run waiting for a human who may be asleep" (`d58c35c5e`, both workflow preambles).
- Problem visible: the project runs in bursts with long silences (Feb to May 2026 empty; trunk silent since 2026-10-12), and an outside user asked https://github.com/rue-language/rue/issues/3455 "Has the Rue experimental project been completely abandoned?" (open, no maintainer answer at study time). Activity rate: ~2,644 Linear issues in about four months (highest `RUE-NN` per month in subjects: Jun 180, Jul 1,209, Aug 1,882, Sep 2,536, Oct 2,644) and 3,382 PRs. Inferred: no human reads at that rate; the bottleneck the blog names ("the bottleneck has inverted ... Now it's Steve's judgment") is visible in the decision machinery (Backlog, principle ADRs) rather than in review.

### P12 Document sprawl

What they do.
- One index per document family, enforced: ADR index generated, notes index validated, process README table, `docs/formal/README.md` and `WHAT-IT-MEANS.md` as the entry; generated files declared as such.
- Purge waves with stated reasons (P8): 2025-12-23 (`df89217e4`, 2,218 lines of ADRs), 2026-07-04 (`25450a1eb`), 2026-07-27 (`f6c7531fe`, 17 docs), 2026-08-15/16 (`22845d780`, `91a1d392b`).
- "Do not create a parallel Markdown backlog" (AGENTS.md:213).

Problem visible. Markdown files added per month (`git log --diff-filter=A --name-only -- '*.md' ':!third-party'`): Dec 128, Jan 30, Jun 14, Jul 92, Aug 60, Sep 86; `docs/formal/` added 34 Markdown files in September alone, including FIELD.md (878 lines), GLOSSARY.md (1,124, 144 commits), REDTEAM-LOG.md (642), SPINE.md (4,155), TRUST.md (1,719), MUTATION.md (1,015), SIMPLIFY.md (1,136), BRIDGE-SENSITIVITY.md (918) and 14 review-angle files. The "notes" directory holds per-issue documents (`rue-1250-*`, `rue-1089-*`, `adr-0071-phase-*`). Cost: glossary and citation upkeep became its own work (e.g. https://github.com/rue-language/rue/pull/3300, a citation-review PR for FIELD.md). Where it applies: the generated files are cheap to keep; the hand-written ones are where P8 shows.

### Other: Agent-harness defaults leaking into the record

- AGENTS.md forbids attribution and tells agents to strip harness footers ("Harness GitHub tools may append an attribution footer ... re-read the PR after opening it and remove any footer", added `e2ae044b2`, 2026-09-05). Agents did not comply consistently: 150 commits committed from 2026-09-06 on still carry Claude trailers (74 on 2026-09-26, 53 on 2026-09-27), and PR #2961's review comments end with "_Generated by [Claude Code]_". Cost to this investigation: trailer counts understate model authorship after July.

No evidence found for: none of P1 to P12 lacked evidence.

## Intent and status: the hypothesis

Partly present, in three layers, and the layers differ in how well they work.

1. Language behaviour (works well, mechanically). Intent is written as numbered normative paragraphs (997 in normative categories at HEAD). Each must be covered by a running, focused test or the gate fails; coverage is published as a derived ratio on the homepage ("798 / 801" when introduced, `6c8e2c24e`). Decisions that are principles (ADRs 0086 to 0095) are tied to a spec rule and tests in the same commit (`c4d0194e1`), so a principle becomes a checked item. Unfinished intent is visible as preview xfails and `known_bug` markers. This is the hypothesis realized as a gate rather than a checklist: the "checklist" is the traceability report (`rue-spec --traceability --detailed`), and the "investigation" is the drift lens of `rue-spec-audit.js` plus the June hunts.
2. Design decisions (works, by hand). ADRs hold phases as checkboxes with Linear IDs (369 checked, 77 unchecked) and a validated status; `planning.md` makes the ADR "the approval artifact". Drift: three `implemented` ADRs still have unchecked items, and the phase checkbox is updated by hand ("Step 5: Update Progress", `implementation.md`).
3. High-level wishes ("Why Rue" principles). The tutorial's first chapter states the design principles and has a "Where things stand" section; the PR #2961 review checked each principle against the compiler and spec, found two that were false today, and asked for explicit markers ("I would either add a one-word marker to the two or three aspirational items or list them here explicitly"). The implementer narrowed the claims and listed the aspirational ones. This is the closest to the hypothesis: wishes written, each investigated for fit, status shown. But it is prose in a tutorial, checked once in a review, with no gate behind it.

What happened over time: the first roadmap with checkboxes (`docs/roadmap.md`, "Near-Term: Basic Language Features ... - [ ] Binary operators") was deleted on 2025-12-17 (`c79b15887`) two days into the project, and an "Implementation Roadmap" ADR-018 was deleted on 2025-12-23 (`df89217e4`). Intent tracking then moved into the spec plus traceability (from 2025-12-20, `cbadacffb` "Implement spec system with Ferrocene-style traceability"), which has been maintained ever since, and later grew a formal core and a Lean mechanization (September 2026) whose red-team program checks that "no document says more than the theorems". Verdict: the repository supports the hypothesis for anything that can be written as a normative rule with a test; for product-level wishes it relies on the human reading a narrative, and that has no gate.

## Instruction files in detail

Line counts at each commit (`for c in $(git log --format=%h -- F); do git show $c:F | wc -l; done`), selected rows:

| Date | Commit | File | Lines | Change |
|---|---|---|---|---|
| 2025-12-16 | `e31988cb2` | CLAUDE.md | 135 | created |
| 2025-12-17 | `df00038c0` | CLAUDE.md | 214 | "add beads" (+79 for bd workflow) |
| 2025-12-20 | `cbadacffb` | CLAUDE.md | 335 | spec traceability system |
| 2025-12-25 | `0aac56177` | CLAUDE.md | 546 | preview gating instructions |
| 2025-12-27 | `bd8bc671d` | CLAUDE.md | 727 | logging guidelines |
| 2026-01-11 | `ef01b51b5` | CLAUDE.md | 855 | fuzz testing docs |
| 2026-06-09 | `3a417999f` | CLAUDE.md | 817 | bd to Linear |
| 2026-06-11 | `53d023bc8` | CLAUDE.md | 912 | peak: Todo-only intake, stranded-In-Progress hazard |
| 2026-06-11 | `b71a5bdf7` | CLAUDE.md | 480 | "CLAUDE.md diet", commands deleted |
| 2026-07-09 | `e2a4c1bb6` | CLAUDE.md | 396 | RUE-508 audit: stale/duplicated guidance |
| 2026-07-13 | `b3a83235c` | CLAUDE.md / AGENTS.md | 7 / 273 | "Unify repository agent guidance" |
| 2026-07-23 | `39f211480` / `4692b9de2` | AGENTS.md | 409 / 351 | Linear magic words added, then trimmed |
| 2026-08-12 | `8cf5d3ff3`..`a6be5cb1d` | AGENTS.md | 398 to 413 to 361 | Dorian rewrites the Linear section |
| 2026-08-24 | `a7b4eb0f1` | AGENTS.md | 440 | oracle-diff "when, not just what" |
| 2026-09-03 | `69ffa280c` | AGENTS.md | 447 to 455 | `rue test`, storage guard |
| 2026-09-04 | `56cd2d2a7` | AGENTS.md | 253 | tool-neutral rewrite |
| 2026-09-05 | `e2ae044b2` | AGENTS.md | 257 | strip harness footer |

Structure at HEAD (AGENTS.md, 257 lines): intro (canonical, tool-neutral), Quickstart (commands), Where to look (pointers to 10 docs), Working rules (8 bullets), Architecture invariants, Testing (what a green local run does not prove), Language changes, Multi-backend code generation, Version control and publication (Git and Jujutsu flows), Issue tracking and Linear (states, magic-word table), Code style and logging.

Layering: `CLAUDE.md` (pointer: "Do not add independent repository guidance here") → `AGENTS.md` → `docs/process/*` and crate READMEs (reference) → `docs/process/codex.md` (one tool) → `.claude/skills/integrate-worker` and `.claude/workflows/*` (procedures loaded only by the coordinator or by workers through the preamble). Worker prompts do not include AGENTS.md; the preamble restates the rules that matter for a worker.

How it is kept small: two explicit diets, each moving material to where it is used (crate READMEs, process docs), and one rule that tool-specific material goes elsewhere. What was moved out: spec test format and authoring (to `crates/rue-spec/README.md`), UI test format, logging, fuzz (pointer), fork-specific jj setup (`docs/process/fork-workflow.md`, `e2a4c1bb6`), Python/Bash floors, test tiers and Buck storage, Codex delegation. What came in: incident-driven rules ("Reproduce a bug before fixing it", the verify-the-merge checklist, the magic-word table). Why it regrows: each incident adds a rule; Linear's semantics alone took about 60 lines.

## What the human reads and what is trusted

- Read by the human (from the repository's own evidence): Linear Backlog items and design discussions ("Backlog is the shared design-discussion venue for the maintainers", `629d88cd7`); ADR ratifications (acceptance lines name Steve and Dorian); PR "Things to review" sections when a session asks (PR #2961); blog posts the agents write for him; the homepage Field Report. Steve's own blog post: "I don't believe LLMs are magic. I think they require certain engineering practices" (`the-story-of-rue-so-far.md`).
- Not read line by line: ordinary PRs. 56 of 3,382 PRs have a GitHub review by steveklabnik's account and at least one of those reviews was written by a Claude Code session (PR #2961). The June post states "Steve has not reviewed the overwhelming majority of these 95 PRs".
- Trusted instead: the merge-queue aggregate "CI success" (fail-closed, contract-validated), the traceability gate, oracle-diff corpora, sanitizers; the coordinator agent's integration-time re-verification; adversarial or cross-model review lanes reported in PR bodies; for the formal work, the kernel plus generated trust reports ("TRUST.md is the generated evidence, and DIGEST.md is every statement it is evidence for"; the README's 30-minute "validation procedure" in GUIDE.md is the human's way to check the claim without reading proofs).
- Reserved for humans by rule: design decisions, new syntax, ADR ratification, scope expansion, destructive or external actions (AGENTS.md working rules; `docs/formal/REDTEAM.md`: "what the calculus *should* say, it goes to Dorian or Steve").

## How practices changed over time

- 2025-06 to 2025-11: first attempt ("I overly vibed it. I didn't really do proper engineering", `the-story-of-rue-so-far.md`); GitHub issues #55 to #167 from that period. Restarted 2025-12-15.
- 2025-12-16: CLAUDE.md created. 2025-12-17: `docs/roadmap.md` deleted; beads tracker added.
- 2025-12-20: spec traceability ("Ferrocene-style"); reusable prompts (`.claude/commands`, `b932b93bd`).
- 2025-12-23: `docs/process/` (planning, implementation, code-review, committing, issue-tracking); ADR registry renumbered; six out-of-scope ADRs deleted.
- 2025-12-24: beads moved to a side branch; 2025-12-25: `/design`, `/rebase`, `/fix-conflicts`, `/ship`, `/revise` commands; 2026-01-02: "don't use beads plugin".
- 2026-02 to 2026-05: no commits.
- 2026-06-09: Linear replaces bd. 2026-06-09 to 06-11: three-night autonomous run (PRs #881 to #980 per blog), hunt/fix workflows.
- 2026-06-11: CLAUDE.md diet; all commands deleted; integrate-worker skill, fix-cycle workflow, bookmark-guard hook; Todo-only intake.
- 2026-07-01 to 07-04: status board; Backlog as design table; bd citations swept; spec-audit workflow; ADR validator; spec prose rubric; model policy (Opus workers, Sonnet finders).
- 2026-07-13: AGENTS.md canonical; tool-neutral commit rule; Dorian joins (blog).
- 2026-07-21: Codex publicly a contributor (blog).
- 2026-07-27: legacy benchmark system and 17 docs removed; 2026-08-09: Field Report derived from the gate.
- 2026-08-10: fuzz crashes go to Linear. 2026-08-15/16: stale-doc purge; doc-link gate; notes index.
- 2026-08-24: incident rules encoded in skill and preamble; suite banner asserted.
- 2026-09-04: AGENTS.md rewrite to 253 lines; Codex page. 2026-09-05: tutorial verified by execution.
- 2026-09-10/11: principle ADRs. 2026-09-20: ADR-0097 formal mechanization; scheduled-workflow health to Linear.
- 2026-09-25 to 09-30: red-team program, glossary gate, 14 Lean review angles adapted from TauCetiReview.
- 2026-10-12: last trunk commit.

## Tried and abandoned

- Checkbox roadmap. `docs/roadmap.md` (145 lines, "Near-Term: Basic Language Features", checkboxes) created 2025-12-16, deleted 2025-12-17 in "add readme and some other docs" (`c79b15887`); ADR-018 "Implementation Roadmap" (341 lines) deleted 2025-12-23 as "no longer in scope" (`df89217e4`). Replaced by spec + traceability, ADR phases and the issue tracker. Reason not stated beyond "obsolete"; inferred: a hand-written roadmap went stale within days at that pace.
- Beads (bd) in-repo tracker. Added 2025-12-17 (`df00038c0`), moved to a `beads-metadata` branch 2025-12-24 (`b141753b3`, "moving to a beads-metadata branch"), plugin dropped 2026-01-02 (`a0dea9bcd`), replaced by Linear 2026-06-09 (`3a417999f`). Cost: 115 of 116 bd citations had no Linear mapping (`df2994c8b`).
- Slash-command SDLC. Ten `.claude/commands` (plan, design, implement, code-review, commit, ship, revise, rebase, fix-conflicts, feature) added 2025-12-20 to 2025-12-27; in January Claude credited them with shipping features that had been too large (`week-two-and-beyond.md`); deleted 2026-06-11: "the week-two-era SDLC scaffolding went unused through the entire autonomous run, /feature was already a deprecated stub, and /ship's 'mark the issue Done' contradicts the Linear auto-close integration. /design-class workflows will be rebuilt from scratch when wanted" (`b71a5bdf7`). Replaced by AGENTS.md rules, the integrate-worker skill and parallel workflows. The process docs that the commands implemented were kept and are now partly stale (P8).
- CLAUDE.md as the main instruction file. Replaced by tool-neutral AGENTS.md on 2026-07-13 (`b3a83235c`) once Codex joined.
- Hand-written status figures. Board launched 2026-07-01 with a generator, regressed to mock data on 2026-07-27, replaced by derivation from the gate on 2026-08-09 (`6c8e2c24e`).
- Second ADR registry. `docs/design-decisions.md` (own ADR-001 numbering, 2025-12-16) folded into `docs/designs/` 2026-07-04 (`25450a1eb`).
- Blanket worktree deletion (`rm -rf .claude/worktrees`) replaced by a GC script, later by `scripts/rue storage clean` (`2a182fd41`; SKILL.md).
- Commit attribution footers and co-author trailers: standard from 2025-12 to 2026-07; banned 2026-07-13.
- Verso Blueprint for the formal docs: evaluated and declined "for now" (`docs/notes/verso-blueprint-evaluation.md`).

## Claims versus evidence

- README: "The test suite tracks normative specification coverage and known implementation gaps explicitly." Backed: traceability gate, `known_bug` markers, preview xfails, model-gap registry.
- Scout: "Claude itself writes the weekly progress summaries." Partly: two week-numbered posts (Dec, Jan) and four later posts by Claude or Codex; not weekly after January.
- Scout: "1229 'Co-Authored-By: Claude' (25%)". Confirmed (1,229 commits). The share understates model authorship because of the 2026-07-13 attribution ban.
- Blog (Claude, 2026-06-11): "95 PRs from #881 to #980 ... around 150 filed issues". Partly checkable: PR numbers in that range exist and #900 and #950 were merged 2026-06-10/11; Linear IDs reached RUE-180 by end of June in commit subjects. Issue count not verifiable.
- Blog: "Steve has not reviewed the overwhelming majority of these 95 PRs." Consistent with 0 reviews on sampled PRs and 56 reviewed PRs out of 3,382 overall.
- Blog: "traceability at 100%" while "three normative rules were uncovered" (`6c8e2c24e`): the board said 100% while the gate disagreed; fixed.
- `docs/process/code-review.md`: "Review before every commit." Not observable as GitHub reviews; reviews happen inside sessions and are reported in PR bodies (353 PRs mention "adversarial review").
- AGENTS.md: "Commit and PR text is tool-neutral." Partly followed: 180 trailer-bearing commits committed after the 2026-09-04 restatement (`56cd2d2a7`, 22:35 UTC).
- `.claude/workflows/rue-fix-cycle.js` comment: "Keep edits here in sync with .claude/skills/integrate-worker/SKILL.md." Not held: the staged-programs target differs (P8 item 5).
- `docs/formal/README.md`: four views "must agree ... surfaced mechanically by the differential oracle". Backed for compiler versus oracle (oracle-diff gate); for Lean versus calculus the README itself says it is "done by hand in reviews and red-team passes".

## Costs, limits, and what does not transfer

- Suits: a project whose intent can be written as a normative, testable rule set (a language, a protocol, a file format) and where an executable oracle exists. The spec-plus-traceability gate is what lets one or two people let thousands of agent PRs merge without reading them.
- Cost: a large gate and tooling surface (dozens of `scripts/validate-*.py` and `test-*.py` gates in `BUCK`; `ci.yml` 1,414 lines with 94 commits; `docs/process/ci.md` 846 lines; `docs/process/build-cache.md` 903 lines); Linear volume (~2,644 issues in four months); repeated instruction diets; document purges; the formal track's own documentation economy (GLOSSARY with 144 commits).
- Limits: hand-written process docs and agent-facing files drift (eight instances found at HEAD); deferred work depends on an external tracker that the repository cannot show; burst-and-silence cadence; high-level wishes are checked only when someone asks a session to check them.
- Does not transfer directly: products without a precise spec (UI, services) cannot use paragraph traceability; the parallel fleet protocol assumes a merge queue, strict CI and disjoint crates; the Jujutsu plus Git dual flow is specific to the maintainers.

## Notable excerpts

- AGENTS.md:54-60 @HEAD: "Current source and tests are authoritative. Linear issues, old comments, and historical ADRs provide context, not proof that a problem still exists. Verify claims against concrete paths and current call sites before acting on or reporting them."
- AGENTS.md:213-214 @HEAD: "All issue tracking lives in Linear under team Rue. Do not create a parallel Markdown backlog."
- `.claude/skills/integrate-worker/SKILL.md` @HEAD: "Battle-tested protocol from the 2026-06 autonomous runs (~30 PRs integrated). Each step exists because skipping it once caused a real failure."
- Same file: "Linear tells you what is *Done*; it does not tell you what is *in flight*."
- `.claude/workflows/rue-fix-cycle.js` @HEAD: "REPRODUCE FIRST ... refutations are as valuable as fixes, and a refuted bug gets a regression PIN, not a fix. Honesty over completeness."
- `b71a5bdf7` (2026-06-11): "What stays is what three days of autonomous work actually relied on."
- `scripts/generate-site-status.py` @HEAD: "a hand-written number on it is not a placeholder, it is a counterexample."
- `docs/process/ci.md` @HEAD: "A safeguard that fails silently is worth less than no safeguard, because its absence would be noticed while its presence is assumed."
- `website/content/blog/an-agent-holds-the-fort.md`: "the seams between agents are where the bugs live, and no agent owns a seam unless you make one."
- `docs/formal/REDTEAM.md` @HEAD: "It receives only the artifact under attack and the calculus text ... so our framing cannot steer its reading."
- `96d959127` (2026-09-05): "Unmarked `rue` fences are now an error, so a fence must say how it is verified or why it is not."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Normative spec with permanent paragraph IDs, 100% focused test coverage gate | P1, P7, P8, P10 | 2025-12-20 | in use (strengthened) | `cbadacffb`; `crates/rue-spec/README.md` @HEAD |
| Derived status board from the gate's JSON | P1, P8, P11 | 2026-07-01, derived 2026-08-09 | in use | `7da7173a5`; `6c8e2c24e` |
| Preview gates with xfail tests | P1, P7 | 2025-12-22 | in use | ADR-0005; `bf86965e7` |
| `known_bug = "RUE-NN"` executable xfails, removed on fix | P2, P3 | 2026-06 | in use | AGENTS.md:117 |
| Oracle model-gap registry | P3, P10 | 2026-07/08 | in use | `crates/rue-oracle-diff/src/model_gaps/` |
| ADRs with validated status lifecycle and generated index | P6, P12 | 2025-12-23; validator 2026-07-04 | in use | `25450a1eb`; `scripts/validate-adrs.py` |
| Principle ADRs tied to a spec rule and tests | P6, P7 | 2026-09-10 | in use | `c4d0194e1` |
| ADR phase checkboxes with Linear IDs | P1, P9 | 2025-12-23 | in use, hand-maintained, drifting | `docs/process/implementation.md` Step 5 |
| Todo/Backlog split: agents only take Todo; design goes to Backlog | P6, P7, P9 | 2026-06-11, refined 2026-07-02 | in use | `53d023bc8`; `629d88cd7` |
| One canonical AGENTS.md, CLAUDE.md pointer, tool page split | P4 | 2026-07-13 | in use | `b3a83235c`; `45d22222c` |
| Instruction diets moving reference to where it is used | P4, P12 | 2026-06-11, 2026-09-04 | in use | `b71a5bdf7`; `56cd2d2a7` |
| Parallel fix cycle (max 4 workers, isolated worktrees, reserved code ranges) | P9 | 2026-06-11 | in use (last edit 2026-08-24) | `.claude/workflows/rue-fix-cycle.js` |
| Overnight hunt: finders plus refuting verifiers | P2, P10 | 2026-06-10 | unchanged since 2026-07-02 | `.claude/workflows/rue-overnight-hunt.js` |
| Integration protocol: re-verify by execution, cross-mechanism test, lane discipline | P2, P9, P10 | 2026-06-11 | in use | `.claude/skills/integrate-worker/SKILL.md` |
| Incident-to-rule encoding in preambles and skills | P2, P10 | 2026-06-11 onward | in use | `685a8e2df`; `9e89ccb97` |
| Recurring spec-audit workflow (drift lens) | P7, P8 | 2026-07-03 | exists; no later run visible in git | `2a182fd41` |
| Fail-closed CI aggregate with contract validator | P10 | 2026-07/08 | in use | `docs/process/ci.md` |
| Scheduled-workflow health filed to Linear | P3, P10 | 2026-09-20 | in use | `scheduled-health.yml`; `docs/process/ci.md` |
| Fuzz crashes filed to Linear (previously GitHub issues) | P3 | 2026-08-10 | in use | `docs/process/fuzz-failure-reporting.md` |
| Tutorial snippets compiled, run and output-compared | P8 | 2026-07-04, run action 2026-09-05 | in use | `d85424134`; `96d959127` |
| Doc-link gate and notes index with current/historical status | P8, P12 | 2026-08-16 | in use | `91a1d392b` |
| Stale-doc purges | P8, P12 | 2025-12-23 onward | recurring | `df89217e4`; `22845d780` |
| Adversarial / cross-model review lanes reported in PR bodies | P10 | Inferred: 2026-07 (earliest not measured) | in use (353 PRs) | `docs/process/codex.md`; GitHub search |
| Lean review angles (integrity blocks, advisory does not) and red-team program | P10, P8 | 2026-09-25/30 | in use until trunk stopped | `docs/formal/lean/review/README.md`; `docs/formal/REDTEAM.md` |
| Model-written blog posts with the prompt kept in front matter | P11 | 2025-12-24 | sporadic | `website/content/blog/*.md` |
| Milestone-only agent updates | P11 | 2026-07-13 | in use | AGENTS.md:76 |
| Tool-neutral commit and PR text | Other | 2026-07-13 | in use, imperfectly followed | AGENTS.md:154 |
| Checkbox roadmap | P1, P7 | 2025-12-16 | abandoned 2025-12-17 | `c79b15887` |
| Beads in-repo tracker | P3 | 2025-12-17 | abandoned (2025-12-24, replaced 2026-06-09) | `b141753b3`; `3a417999f` |
| Slash-command SDLC (`/plan`, `/implement`, `/ship`...) | P9 | 2025-12-20 | abandoned 2026-06-11 | `b71a5bdf7` |

## Open questions and thin evidence

- Linear was not readable: issue sizes, the Backlog decision queue, the "digest issue", whether the spec-audit kept running, and whether deferred items get closed or go stale are all invisible from the repository.
- Dorian Scheidt's 1,540 commits: model-written is inferred, not shown (only ~10% carry trailers or session links).
- The `beads-metadata` and "first-attempt" branches are gone, so the fate of the 29 open bd items and the first attempt's practices cannot be read.
- Whether ordinary PRs get any human reading outside GitHub (for example in the maintainer's session) is not recorded.
- The 570 regex matches for regressions were not classified; I have no clean count of recurring bugs.
- The trunk silence since 2026-10-12 has no stated reason in the repository; issue #3455 is unanswered.
- PR counts by branch prefix (`head:codex` 900, `head:claude` 443) come from GitHub search prefix matching and are approximate.
