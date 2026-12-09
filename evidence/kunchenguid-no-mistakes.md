# kunchenguid/no-mistakes

A Go CLI/daemon that puts a local git remote ("git push no-mistakes") in front of the real remote and runs an agent-driven validation pipeline (intent, rebase, review, test, document, lint, push, PR, CI) in a disposable worktree before a branch reaches the push target; the repository gates its own development through itself.

## Studied

- URL: https://github.com/kunchenguid/no-mistakes
- HEAD studied: `d456048c1197ffaa201b7c22a6c6f29decdc2461`, 2026-12-09 10:55 +0900, "fix: scope truncated command log hints to the run (#1895)".
- Clone: started as a `--filter=blob:none` clone that already existed in the scratchpad; I re-fetched all blobs (`git fetch --refetch` with the filter removed), so it is effectively a complete clone. No working tree was checked out; files were read with `git show HEAD:<path>`.
- Date of study: 2026-12-09.
- Sources used:
  - Full git history (978 commits), every instruction/management file and its history.
  - GitHub API, read-only:
    - all 1,299 PR records (number, author, head branch, created/merged/closed);
    - all 5,706 issue and PR conversation comments (bulk download through `repos/.../issues/comments`, analysed with jq: authors, triage markers, outcomes, dates);
    - the 317 open issues and PRs with their labels;
    - the 200 most recent issue titles;
    - search-API counts for PRs, issues and labels.
  - Read in full (bodies plus comments):
    - issue https://github.com/kunchenguid/no-mistakes/issues/1894 and PR https://github.com/kunchenguid/no-mistakes/pull/1895 (a unit of work walked end to end);
    - PRs #1198, #1222, #524, #691 and #1158 (bodies);
    - issue #983 (body);
    - about 25 firstmate triage comments, sampled by outcome type (closed-vision, held-captain-decision, merged, merge-ready, ready-for-pr) and across time (Aug–Dec 2026);
    - 4 pre-firstmate owner comments (Apr–Jul).
- Cross-reference only: the same author's `kunchenguid/firstmate` and `kunchenguid/backpass` clones, already in the scratchpad. I grepped them for the triage protocol and did not find it.

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 978 commits. 1,505 tracked files. 1,329 Go files with 397,614 lines, of which 847 test files hold 260,063 lines. 68 markdown files. The docs site content is 896 KB. 1,299 PRs (884 merged) and 582 issues. | `git rev-list --count HEAD`; `git ls-tree -r` plus `git cat-file -p \| wc -l` per pattern; search API `is:pr`, `is:pr+is:merged`, `is:issue` |
| Long-lived | First commit 2026-04-04 ("Initial commit"), latest 2026-12-09. Every month has activity: Apr 237, May 69, Jun 75, Jul 91, Aug 121, Sep 150, Oct 164, Nov 65, Dec (9 days) 6. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | Trailers are weak evidence. 314 of 978 commits carry any `Co-authored-by`, but 201 of those are `github-actions[bot]` on release commits. Only 117 non-bot commits carry a model or agent marker: 65 `gnhf #N:` overnight-agent commits plus 52 with Claude/Cursor/Copilot/firstmate/crewmate trailers. Strong evidence comes from elsewhere. 523 of 770 non-bot squash commits contain `no-mistakes(review\|document\|ci): ...` lines in their bodies, which are fix commits written by the pipeline's agents. 362 of 886 merged PRs came from `fm/...` branches, firstmate (the author's agent orchestrator) task branches: 142 of the owner's 336 merged PRs and many external ones. From Aug 19, 3,818 of the owner account's comments contain "Speaking as Kun's firstmate" (3,440 begin with it). | my classifier script `signals.sh` over `git log`; `grep -E '^\* no-mistakes\(\|^no-mistakes\('` on squash bodies; PR `head.ref` prefixes from the API; comment corpus |
| One person or tiny team | One maintainer (`kunchenguid`: 339 + 88 = 427 commits under two identities). `github-actions[bot]` has 208 release commits. There are 132 author identities, 82 of them with a single commit. External contributors authored 342 merged PRs (PR list; the search API reports 340). From October the owner's own PRs nearly stop (Oct 5 merged, Nov 3, Dec 0) and external PRs dominate (Oct 129 merged). | `git shortlog -sne HEAD`; PR list by author and month |

Verdict: large yes. Long-lived borderline: 8 months, continuous. Mostly model-written yes by pipeline and firstmate evidence, though not by trailers. Tiny team partly: one maintainer, who from September acts mostly through an agent persona, plus a large crowd of drive-by contributors who themselves mostly arrive through agents and the gate.

Scout numbers checked:
- 978 commits, 427/208/37/26: confirmed.
- "314 Co-Authored-By (32%)": confirmed as commits carrying any trailer, but 201 of those are the release bot, so the model share by trailer is about 15% of non-bot commits, not 32%.
- "0 of the latest 100": wrong. The latest 100 commits carry 29 trailer lines (13 bot, 6 "Kun Chen", 4 "Kun firstmate", ...) and 287 `no-mistakes(...)` pipeline-fix lines.

## What the project is

- Purpose (README.md@d456048c lines 37-44):
  - "puts a local git proxy in front of your real remote".
  - It runs an AI-driven validation pipeline in a disposable worktree.
  - It forwards the branch only after every check passes, then opens the PR and watches CI.
  - It is agent-agnostic: claude, codex, grok, rovodev, opencode, pi, copilot, antigravity, cursor/devin/acp. This list matches `internal/types/types.go:325-335` at HEAD.
- Layout (AGENTS.md@d456048c line 6):
  - `cmd/no-mistakes` is the entry point.
  - `internal/cli` holds the CLI plus the non-interactive `axi` agent surface.
  - `internal/daemon` is the per-user daemon.
  - `internal/pipeline` and `internal/pipeline/steps` hold the step executor and the 9 steps (`internal/types/types.go:84-92`: intent, rebase, review, test, document, lint, push, pr, ci).
  - `internal/agent` holds the agent adapters and `internal/tui` the Bubble Tea UI.
  - Shared infrastructure: git, ipc, config, db (SQLite), paths, types.
  - Also `internal/scm` (GitHub, GitLab, Gitea, Forgejo, Bitbucket, Azure, Cursor Origin, plugins), `internal/eval` (local replay and scoring of review findings against "human gold"), `internal/branchsync` (custody recovery), and `internal/gate` (bare gate repos, private mirror reconciliation).
- Docs: an Astro site under `docs/src/content/docs/`, published to GitHub Pages by `.github/workflows/docs.yml`.
  - `reference/pipeline-steps.md` alone is 138 KB and 492 lines.
- Releases:
  - release-please gives 208 releases in 8 months (`chore(main): release 1.111.0 (#1711)` on 2026-11-05).
  - The release PR for 1.112.0 (#1717) has been open since 2026-11-05.
- Product mechanisms that are themselves management ideas (the product is a review-and-trust machine):
  - an append-only "outstanding findings" set;
  - recorded human decisions carried into every later step's prompt;
  - an `intent` step that turns explicit intent, or a summary of the agent transcript, into acceptance criteria for review;
  - PR bodies that carry a machine-readable pipeline attestation;
  - a GitHub Action that refuses PRs without one.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent memory (always loaded) | `AGENTS.md` | Verification sequence, "Where detail lives" ownership map, "Invariants every change must keep", test/CI conventions, two long feature sections, "Maintaining this file" | 97 lines / 36,544 bytes (very long lines) | 2026-04-11 `e26dd762` | 2026-11-03 `67ccc02` | owner and firstmate until 2026-09-24; since then only external contributors' agents (15 commits by 13 people) | yes, but growing again (see P4) |
| Claude shim | `CLAUDE.md` | `@AGENTS.md` import plus a comment "edit AGENTS.md, not this file" | 2 lines | 2026-04-08 (27-line project memory) | 2026-08-16 `6859d1e8` ("use @AGENTS.md import instead of CLAUDE.md symlink") | owner | stable |
| Per-area skills | `.agents/skills/<area>/SKILL.md` (15 areas; `.claude/skills` symlink → `../.agents/skills`) | "Per-area implementation maps (owning functions, invariants, regression lists)", frontmatter `user-invocable: false`, description says when to load | 585 lines / 208,707 bytes total; the largest, `pipeline-review-and-agents`, is 150 lines / 60.8 KB | 2026-08-28 `13cdf1a` "chore: backpass extracting memory to skills" | 2026-12-05 | owner, then many contributors (Kun Chen 22 commits since 08-29; Tim Kleinschmidt 9; etc.) | yes; grew from 84.9 KB to 208.7 KB |
| Vision / intent | `VISION.md` | 8 sections of product principles: "One gate, one meaning", "Never lose work", "Judgment stays human...", "The pipeline runs forward", "Independent, adversarial validation", "Evidence over confidence", "Humans and agents...", "Scope and evaluation" | 84 lines / 1,873 words | 2026-07-20 `6349132` (#524) | 2026-09-25 `c8a6bf5` (#1222) | drafted by a firstmate scout agent, approved by the owner ("captain"), landed verbatim by firstmate; 5 commits, all under the owner's account | yes; cited (match on "vision", case-insensitive) in 2,883 issue/PR comments |
| Dogfood config | `.no-mistakes.yaml` | The repo's own gate config; `document.instructions` holds a documentation ownership map that the pipeline's document step must follow, including "AGENTS.md and CLAUDE.md ... correct them only when their content is factually wrong ... never add sections" | 41 lines | 2026-06-26 | 2026-09-24 | owner/firstmate | yes |
| Contributor contract | `CONTRIBUTING.md` | "All pull requests to this repository must be raised through `no-mistakes`"; required check contract; conventions | 55 lines | 2026-04-21 | 2026-10-30 | owner and contributors | yes |
| Required PR gate | `.github/workflows/no-mistakes-required.yml` + `.github/actions/require-no-mistakes/{action.yml,verify.py,README.md}` | Fails a PR unless its body carries the signature plus a v1 attestation whose `head_sha` equals the PR head and whose review/test/document steps are `completed`; exempts bots and (since 2026-09-22) `kunchenguid` | 66 + 444 (verify.py) + 166 lines | 2026-04-21 `dfae74c8` | 2026-09-22 `41918ac1` | owner/firstmate | yes |
| Generated-file guard | `.github/workflows/guard-generated-files.yml` | Fails a PR that hand-edits `CHANGELOG.md` / `.release-please-manifest.json` | 69 lines | 2026-04-21 | — | owner | yes |
| Tests of CI/release/config | root `workflow_*_test.go`, `require_no_mistakes_*_test.go`, `dogfood_test_contract_test.go`, `makefile_test.go`, `install_script_test.go` (17 files, about 4,600 lines) | Parse the YAML workflows and assert properties: release-please path exclusions derived from `release-please-config.json`, Windows shard coverage, signing, channel publishing after `finalize`, the full race suite staying in CI, dogfood config not running a broad local test, docs phrases | 34–718 lines each | 2026-04-13 onward | 2026-12-08 `e7ecb1bf` | owner/firstmate/contributors | yes |
| Docs-phrase pins | `internal/cli/axi_guidance_test.go`, `dogfood_test_contract_test.go`, `internal/skill/skill_test.go` and others | "canonical invariant sentences" that must appear in `guides/agents.md`, the generated skill and the axi output | — | 2026-07-10 (#446) | — | owner/firstmate | yes |
| Generated product skill | `skills/no-mistakes/SKILL.md` (from `internal/skill/skill.go`) | The `/no-mistakes` skill shipped to users; `make lint` (`skill-check`) fails on drift | 493 lines | 2026-06-07 | 2026-11-26 | generated | yes |
| Changelog | `CHANGELOG.md` | release-please output | 2,100 lines | 2026-04-11 | 2026-11-05 | bot | paused since 11-05 (release PR #1717 open) |
| TUI design spec | `internal/tui/DESIGN.md` | Colour, typography and spacing primitives; the spec the April overnight agent loop polished against | 149 lines | 2026-04-08 | 2026-05-28 | owner | dormant |
| Initial implementation plan | `specs/technical-spec.md` | "no-mistakes: Implementation Plan", a rebuild of airlock in Go | 514 lines | 2026-04-08 `e7e6bef6` | deleted 2026-04-11 `e26dd762` | owner | abandoned |
| Committed run evidence | `.no-mistakes/evidence/<branch>/...` | Pipeline Test-step evidence committed into the code branch (many `fm/nm-...` task branches) | 125 files / 5,782 lines when removed | 2026-06-06 | deleted 2026-08-11 `89152aaf` (#714) "now on orphan branch" | pipeline | replaced by an orphan evidence branch |
| ExecPlan | `.agent/exec-plans/completed/execplan-native-grok-agent.md` + `.agent/exec-plans/tech-debt-tracker.md` | One contributor's Codex-style plan (template v4) and an empty tech-debt table | 239 and 6 lines | 2026-08-21 `4c58ac33` (contributor "Bo") | same | contributor's agent | orphan artefact; never used again |
| Benchmarks | `benchmarks/issue-1055/`, `issue-1125/`, `issue-1284/` | Method and results markdown for "captain-ordered" A/B measurements of product features | 8 md files | 2026-09-19 | 2026-10-05 | contributors / firstmate | per-issue, then frozen |
| Repro sim | `sim/README.md`, `scripts/repro-gate-declines.sh`, before/after transcripts | Reproduction kept for one defect (decline recording) | 56 lines plus transcripts | 2026-10-07 | same | contributor | frozen |
| Issue tracker and triage | GitHub Issues/PRs, labels `ready-for-pr` (335 items), `existing-pr` (45), `bug` (232), `enhancement` (120), `ezoss/*` (6), `wheelhouse:pending-contributor-action` (3) | Field reports from users; triage verdicts by the firstmate persona embedded as `<!-- triage: ... outcome=... contract=... -->` HTML comments | 582 issues (6 by owner), 1,299 PRs, 3,652 triage-marker comments | markers from 2026-08-19 | 2026-12-09 | firstmate under the owner's account | yes, the main management channel |
| Review bots | Greptile (662 comments, from 2026-08), chatgpt-codex-connector (34), devin-ai-integration (20) | Second-opinion PR review; triage treats "Greptile 5/5" as a merge threshold | — | 2026-08 | 2026-12 | bots | yes |
| Release automation | `release-please-config.json`, `.github/workflows/release.yml` (365 lines), `publish-channels.yml` | Versioning, signing, update channel | — | 2026-04-08 | — | owner/bot | yes |

No PR template, no issue templates, no ROADMAP/TODO/STATUS file, and no ADR directory exist at HEAD (`git ls-tree -r --name-only HEAD`). There is one `TODO` in Go code (`internal/pipeline/steps/review.go:260`).

## How work flows

- Four channels feed work, in this order of volume at HEAD:
  - Field reports and feature requests filed as issues by users. Only 6 of the 582 issues were filed by the owner.
  - External PRs, usually opened by contributors' own agents through `git push no-mistakes`. Many use firstmate `fm/` branches too: Azd325 43, WTF-Am-ID 34, tiago-peixoto 22.
  - The owner's own tasks, run by firstmate on `fm/nm-<slug>-<suffix>` branches (for example `fm/nm-agentsmd-trim-r1`, `fm/nm-vision-linear-land-r1`). Each PR body opens with `## Intent` quoting the owner's instruction verbatim.
  - Before June, the owner pushed directly. There are 86 non-PR commits in April, including the 65 `gnhf #N` overnight-loop commits on 2026-04-09.
- Triage (from 2026-08-19): every issue and PR gets a firstmate comment "Speaking as Kun's firstmate: ...". It carries:
  - verification against a named `main` SHA, with file:line citations;
  - a contract class: `restore` (put back promised behaviour), `opt-in` (new behaviour behind configuration), or `new-default` (changes what an unconfigured run does). Counts over all comments (first `contract=` value in each triage-marker comment): 1,269 / 755 / 625, plus 42 `cannot-tell`;
  - a VISION.md "per-rule" alignment verdict (aligns / does not align / cannot tell);
  - an HTML marker such as `<!-- triage: 2026-12-08T21:47:06Z outcome=ready-for-pr kind=bug contract=restore main=e7ecb1bf -->`.
- Outcome counts: `ready-for-pr` 1,276, `existing-pr` 343, `waiting-author` 320, `held-captain-decision` 313, `waiting-ci` 241, `merged` 232, `closed-stale-*` 117, plus a long tail of about 200 ad-hoc outcome spellings.
- Sizing and handing out: a `ready-for-pr` issue gets a narrow shape back. Issue #1894: "you're welcome to open your fork's fix as a PR, the narrow shape you described ... A regression test that pins `--run <id>` in the marker would be great. Please raise it via `git push no-mistakes`" (https://github.com/kunchenguid/no-mistakes/issues/1894). Work is handed to the community rather than done in-house: 184 open items (183 issues, 1 PR) carry `ready-for-pr` at HEAD.
- Gates before merge:
  - the local pipeline (review, test with "live validation" scenarios, document, lint);
  - the required check "PR must be raised via no-mistakes";
  - `Guard generated files`;
  - the CI matrix (ubuntu, macOS, 9 Windows shards, e2e);
  - Greptile.
- Merge authority:
  - firstmate merges `restore` or `opt-in` PRs when CI is green and Greptile scores 5/5. Example: "Contract-class: restore (test-only...) ... Merging now." (https://github.com/kunchenguid/no-mistakes/pull/1517#issuecomment-6250202218)
  - `new-default` PRs park as "captain-decision hold — waiting on the captain, NOT on the author" (https://github.com/kunchenguid/no-mistakes/pull/1128#issuecomment-5764565477).
  - Independent review is done by a "crewmate" ("### Review (crewmate)", https://github.com/kunchenguid/no-mistakes/pull/1072#issuecomment-5718282246).

Unit of work 1 (external restore, about 4 hours end to end):

| Step | What happened |
|---|---|
| Issue | 2026-12-08: @ironerumi files #1894 with Problem / Desired / Evidence, file:line refs, and "A fix is ready and running on a fork". |
| Triage | Firstmate confirms on `e7ecb1bf` with file:line, classes it "Contract-class: restore", cites VISION ("Evidence over confidence"), labels `ready-for-pr`, and asks for the narrow shape plus a regression test. |
| PR | #1895, raised through the gate. The body holds Summary/Validation (author), then the generated `## Intent` (quoting the triage), `## Risk Assessment` ("Low"), `## Testing` (4/4 live scenarios with an evidence table), and `## Pipeline` with the attestation JSON (`head_sha` c294b5a9...). |
| Review | Greptile "Confidence Score: 5/5". |
| Merge | Merged by the `kunchenguid` account at 2026-12-09T01:55Z. |
| Follow-up | Firstmate closes the issue with `<!-- triage: ... outcome=closed-fixed-by-pr existing-pr=1895 contract=restore main=d456048c -->`. |

Sources: https://github.com/kunchenguid/no-mistakes/issues/1894, https://github.com/kunchenguid/no-mistakes/pull/1895, commit `d456048c`.

Unit of work 2 (owner intent, then a decision, then a VISION change, then enforcement):

| Date | Step |
|---|---|
| 2026-09-20 | Contributor PR #1135 (`2c3a3013`, "preserve recorded human fix decisions") makes recorded decisions standing obligations re-checked every round. |
| 2026-09-25 | #1206 (`677b2f51`) layers a loop-prevention skip on top. |
| 2026-09-25 | The owner's firstmate reverts both in #1221 (`7e00a9d2`): "In practice the pair dead-ended runs whose housekeeping steps commit on every pass ... The mechanism also overfits one failure mode". |
| 2026-09-26 | PR #1222 (`c8a6bf5`, branch `fm/nm-vision-linear-land-r1`). Intent: "Approve as written - land it. This approves a proposed VISION.md edit, reviewed on a Lavish board ... prompted by #1135". It adds the VISION section "The pipeline runs forward". |
| After | That section's sentence "Neither a deterministic boundary on what a step may touch nor a rigid guard bolted on after it belongs in the gate" is quoted to close proposals. Example: issue #1390 (fix-round file-scope enforcement) is "closed — out of VISION" (https://github.com/kunchenguid/no-mistakes/issues/1390#issuecomment-6072486211). The phrase "runs forward" appears in 1,246 comments from Sep 2026 to Dec 2026. |

## Findings by problem

### P1 Cannot tell what is done
- What they do:
  - There is no status file. State is distributed in three places:
    - the issue tracker's labels plus machine-readable triage markers (`outcome=`, `contract=`, `main=` SHA) on every item;
    - the release-please CHANGELOG (208 releases);
    - per-PR attestation blocks that state which pipeline steps completed for which head SHA.
  - At product level, `axi status` reports run state ("working, parked waiting on a human, and dead", VISION.md line 65).
- Evidence: 3,652 triage-marker comments from 2026-08-19 to 2026-12-09 (comment corpus). The latest outcome per open item (my jq over the corpus) is: 147 `ready-for-pr`, 67 `held-captain-decision`, 61 `existing-pr`, 14 `waiting-ci-flake`, plus a tail.
- Cost:
  - 3,818 firstmate comments.
  - Outcome vocabulary drift: more than 200 distinct `outcome=` spellings, such as `held-captain-decision`, `captain-hold`, `hold-captain`, `captain-flag-hold`, `held-captain-decision-with-`.
  - Inferred: the markers are meant to be machine-read by firstmate, but the free-form values make aggregate queries unreliable.
- Where it breaks: the "where things stand" view lives outside the repository, in firstmate's state. The repo has no file a newcomer can open to see the backlog shape. I had to reconstruct it from 5,706 comments.
- Problem visible: yes. The release PR #1717 has sat unmerged since 2026-11-05 while 43 commits landed after the 1.111.0 release commit (`git rev-list --count 13b991ee..d456048c`), and nothing in the repo records why.

### P2 A fix keeps coming back
- What they do:
  - VISION.md line 82: "field incidents become regression tests before they become memories".
  - AGENTS.md and the skills attach a "Regressions:" list of named tests to each invariant: 110 such lines across AGENTS.md and 15 skills, naming 644 distinct `Test...` identifiers.
  - `sim/` keeps a before/after reproduction transcript for one defect.
- Evidence of recurrence:
  - Branch "custody" recovery: 11 fix/feat commits from 2026-07-16 to 2026-11-26 (`git log --format=%s | grep -i custody`): #502, #622, #631, #649, #803, #814, #954, #958, #1423, #1742 ("port of #1570"), #1823.
  - Open issues still report locked branches: #1862 "Failed pre-push run permanently locks the branch", #1848, #1809.
  - Windows CI timeouts: #645, #738 ("re-fix two CI flakes"), #1006, #1584, #1686. The triage vocabulary has `waiting-ci-flake` (23) and `waiting-maintainer-flake`.
  - Files most touched by `fix` commits: `internal/pipeline/executor.go` 46, `steps/test.go` 45, `internal/skill/skill.go` 41, `steps/review.go` 40, `steps/ci.go` 38, `daemon.go` 38.
- Cost: 262 commits match `revert|regress|again|re-?fix|still|reintroduc`. The regression lists inflate the skills (see P4).
- Where it breaks: the named-test lists are not checked. 4 test names in skills do not exist as Go functions at HEAD (see P8).

### P3 Deferred things vanish
- What they do:
  - Deferral is pushed outward, to issues labelled `ready-for-pr` for contributors, and to "captain-decision holds" that firstmate re-stamps periodically ("14-day restamp of this captain hold", https://github.com/kunchenguid/no-mistakes/pull/1515#issuecomment-7465488201).
  - Stale items are closed: `closed-stale-*` 117.
- Evidence:
  - 90 items have been held for a captain decision. Only about 10 ended in merged, closed or superseded.
  - 364 captain-hold marker comments across those 90 items, so about 274 restamps after each item's first hold; one item, #1215, carries 12 hold markers (11 restamps) from 2026-10-01 to 2026-11-30. The oldest hold still open is #890, held since 2026-08-29 (jq over the corpus).
  - In code, `internal/pipeline/steps/review.go:260` reads "TODO(intent-conformance-C, HELD): add the deterministic, zero-LLM net-deleted-author-lines git-diff backstop ... Held pending a scope decision." It was added 2026-07-11 in `5b0cb40c` (#448) and is still present. Its premise, a deterministic guard, was ruled out by VISION's 2026-09-25 "Neither a deterministic boundary ... nor a rigid guard bolted on after it belongs in the gate". Inferred: a decision settled the deferred item, but no one went back to delete the deferral.
  - `.agent/exec-plans/tech-debt-tracker.md` ("Accumulated tech debt from exec-plans. Review before starting new plans.") holds an empty table. It came in with a contributor's plan on 2026-08-21 and was never used.
- Problem visible: yes. Deferrals do not vanish, because firstmate re-stamps them. They accumulate instead.

### P4 The instructions keep growing
- What they do:
  - A "Maintaining this file" preamble was added 2026-07-09 (#436): "Prefer rewriting or pruning existing entries over appending new ones".
  - An ownership principle: "Do not repeat what the codebase already shows; point to the authoritative file or command instead".
  - Three prune events (table in "Instruction files in detail").
  - Extraction of per-area detail to `.agents/skills/*` using the author's `backpass` tool (`13cdf1a`).
  - A product-level prompt contract `agent.MemoryFilesRule` (#1189, 2026-09-24): pipeline agents may not add to AGENTS.md or CLAUDE.md. The document step may only correct factually wrong content. The rationale is that "AGENTS.md and CLAUDE.md load into every future agent session, so their content is a human decision about what every session pays tokens for".
- Evidence of growth anyway:
  - AGENTS.md went from 3,707 B (2026-04-11) to 39,845 B (07-10), was pruned to 20,467 B (#446), grew to 100,259 B (08-27), was pruned to 18,257 B (08-28), grew to 56,230 B (09-22), was pruned to 11,987 B (09-24), and is back to 36,544 B at HEAD.
  - The day after the last trim, contributor PR #1104 (`0e46580`, 2026-09-25) added about 18.5 KB to AGENTS.md: a "Review Conversation" section of 17 very long bullets.
  - Since that trim, every AGENTS.md change has come from external contributors (13 people, 15 commits).
  - Skills total 84,899 B (08-28), 147,254 B (09-24) and 208,707 B (HEAD).
  - Total agent memory is about 245 KB today, against about 100 KB at the August peak. Pruning moved content; it did not remove it.
- Cost: three dedicated prune PRs, a tool (backpass), a prompt rule plus 505 lines of prompt-contract tests (`internal/pipeline/steps/memory_files_test.go`, #1189), and per-session token cost. The #446 commit says "243 -> 140 lines, ~9.9k -> ~5.1k tokens per agent session". Inferred: at 36.5 KB the cost is roughly back to the pre-#446 level.
- Where it breaks: the MemoryFilesRule binds only the no-mistakes pipeline's own agents. Contributors' authoring agents write to AGENTS.md before the gate, and the review step reviews these edits rather than blocking them (#1203, "review memory-file changes without blocking them").

### P5 Cannot tell which part a change belongs to
- What they do: they assign "one owner per fact":
  - AGENTS.md "Where detail lives" maps topics to docs pages, skills and source files;
  - each invariant ends with "Owner: `<skill>`" or a file;
  - `.no-mistakes.yaml` `document.instructions` restates the documentation ownership map for the pipeline's document step;
  - the 15 skill descriptions say when to load each ("Use when changing review sessions, finding decisions, ...").
- At product level: VISION.md line 43, "Each step answers for its own edits at its own gate ... no step's edit is grounds to send the run back to Review".
- Triage pins each report to file:line on a named main SHA (issue #1894 comment).
- Evidence: AGENTS.md@d456048c lines 17-22 and 26-58; `.no-mistakes.yaml` lines 20-41; `.agents/skills/documentation-guidance/SKILL.md` lines 9-14.
- Cost: the ownership map has to be kept in three places (AGENTS.md, `.no-mistakes.yaml`, the documentation-guidance skill).

### P6 Decisions do not persist
- What they do:
  - Product decisions go into VISION.md, a principle document that is later cited as precedent.
  - Point decisions are recorded inline where they apply:
    - "Accepted Decision 41-A (issue #983)" in `docs/src/content/docs/concepts/gate-model.md` lines 185-204;
    - "PR #790 decision B - no decline list, no column, no table" in `.agents/skills/pipeline-review-and-agents/SKILL.md` line 19;
    - "captain's call C2 = a, plus the 2026-09-07 no-surface ask-user decision" (same skill, line 103);
    - "captain's ruling" in AGENTS.md line 71;
    - "Unchanged from today, by the captain's ruling of 2026-09-15" in `concepts/review-conversation.md` line 208.
  - Accepted review-bot overrides are recorded in PR threads "verbatim per the captain's decision" (https://github.com/kunchenguid/no-mistakes/pull/994#issuecomment-5558273197).
  - Retired config keys become tombstones: AGENTS.md line 58, "The retired `jev` config key stays a parse-only tombstone; do not repurpose it". This matches `internal/config/config.go:341-349, 1551-1556`.
  - The product persists human gate decisions per branch and injects "Settled questions on this branch (do not re-raise)" into reviewer prompts (AGENTS.md line 77).
- Evidence that it works: after #1222, VISION text was quoted to refuse proposals that would reopen settled questions (#1390, #1476, #1484, #1309; 7 `closed-vision`, 7 `closed-not-aligned`, 4 `closed-out-of-vision` markers).
- Where it breaks:
  - There is no decision log. "Decision 41-A" and "C2 = a" point at option labels from conversations that are not in the repo. Issue #983 has no "41-A" in it; the option lettering is firstmate's.
  - Settled questions do get reopened, and recognised as such only after being built. #1135 re-introduced revalidation loops, which had to be reverted in #1221 and then codified in VISION.

### P7 The product drifts from the intent
- What they do:
  - VISION.md is the written intent. It ends with explicit alignment and resistance criteria (lines 83-84: "A change aligns when ... Changes should be resisted when ...").
  - Every incoming issue and PR is checked against it rule by rule by the firstmate persona (see "Intent and status").
  - At change level, the pipeline's `intent` step turns the author's request into acceptance criteria that review checks the diff against. PR #1198's review flagged "The intent requires that 'Every safety rule and hard constraint stayed as a short line'" and the fixer restored lines (https://github.com/kunchenguid/no-mistakes/pull/1198).
- Contributors sometimes try to change VISION to fit their feature. On PR #1322: "`VISION.md` is no longer touched ... after 'restore vision'. Greptile is at 4/5 ... the feature contradicts VISION.md, now that the carve-out is gone. That is the captain's decision" (https://github.com/kunchenguid/no-mistakes/pull/1322#issuecomment-6034397136). All 5 VISION commits are under the owner's account.
- Cost: each verdict is a long comment, and verdicts are re-done on every restamp ("re-read in full on main `352483cf`").

### P8 Documents drift from the code
- What they do:
  - Generated artefacts carry drift checks. `make lint` runs `skill-check` and `winres-check` (Makefile line 99). `Guard generated files` stops hand edits to the CHANGELOG.
  - Phrase-pinning tests make docs part of the test suite: `canonicalStaleMonitorPhrases` in `internal/cli/axi_guidance_test.go`; `TestRepoConfigDocs_CommandsTestIsTargetedContract` reads `docs/.../repo-config.md` and requires "targeted validation" and similar phrases.
  - Tests derive the expected state of the CI YAML from other config (`TestPullRequestWorkflowsExcludeReleasePleaseOutputs`, `workflow_release_pr_ci_exclusions_test.go` lines 14-20: "the drift check for the release-please zero-run path filter").
  - The pipeline's Document step updates docs in every PR, under a placement policy.
- Drift I found at HEAD:
  1. `internal/pipeline/steps/review.go:525` and `review_test.go:150` cite "VISION.md R4: every review pass covers the complete change". VISION.md has never had R-numbers (grep across all 5 versions). The R-numbering is the triage persona's convention. When the comment was written (#1095, `8f683b53`, 2026-09-17), section 4 was "Independent, adversarial validation". Inserting "The pipeline runs forward" as section 4 on 2026-09-25 shifted it, so "R4" now points at the wrong principle.
  2. Four regression tests named in skills do not exist as Go functions:
     - `TestExecutor_CIRestartRevalidatesBeforePush`: added by #827 `8dc5c158`, carried by backpass `13cdf1a`.
     - `TestModel_RespondFixKeepsAnEarlierFixOutOfTheDeclineSet`: #1351 `fa8c12cf`.
     - `TestRunAgent_HelperStartedJustBeforeTheFirstOutputDoesNotExtendTheBudget`: #1128 `08f6c3d6`.
     - `TestCIStep_PublishRepairSkipsRestampWithoutReader`: removed from code in #994 `80ab4d88`, still named in skills.
     - Command: compare the `Test[A-Z]\w+` names in AGENTS.md and `.agents` against `func Test...` across `*_test.go`, then check each with `git log -S`.
  3. The ExecPlan `.agent/exec-plans/completed/execplan-native-grok-agent.md` points at AGENTS.md sections "Repo Config Trust Boundary (security)", "Context, Concurrency, and Processes" and "When Making Changes". Those existed on 2026-08-16 (`6859d1e8`, lines 51, 128, 263) and were removed in the 08-28 extraction.
  4. README's diagram "review → test → docs → lint → push → PR → CI" omits the `intent` and `rebase` steps (`internal/types/types.go:84-92`). This is a simplification, introduced in #266.
- Claims I checked that match the code:
  - `no-mistakes update` reads `channels.json` (`internal/update/channels.go:14`; no `api.github.com` in non-test update code).
  - `release.yml` calls the channel publisher after `finalize` (lines 328-365).
  - The `jev` tombstone exists.
  - `.claude/skills` is a symlink to `../.agents/skills`.
  - Go 1.25 (`go.mod`) matches CONTRIBUTING.
- Documentation churn caused by agents was measured and acted on. `.agents/skills/documentation-guidance/SKILL.md` line 26: "Do not reintroduce exhaustive-corpus-sweep language; it caused doc commits in 90 of 121 audited PRs" (policy introduced in #444, `48bd29f6`, 2026-07-10).

### P9 Work is badly sized or handed out
- What they do:
  - Firstmate asks for a "narrow shape".
  - Duplicates and overlaps are detected by checking for an existing PR before labelling (`existing-pr` outcome 343 times; label on 45 items).
  - Competing PRs are closed as superseded: "The captain chose #1584 for this one ... closing this as a duplicate" (https://github.com/kunchenguid/no-mistakes/pull/1585#issuecomment-6393595826).
  - Owner tasks run as named firstmate tasks, one per branch (`fm/nm-<slug>-r1`).
- Evidence of waste: 318 external PRs closed unmerged against 342 merged (PR list by author and outcome). Inferred: about half of external effort is discarded. Contributors' agents produce many overlapping fixes for the same field reports.
- Commit size: median lines changed per non-bot commit rose from 160 (Apr) to 615 (Aug), then eased to 326 (Nov). The 90th percentile is 1,500–2,350 from Jul to Nov (numstat by month).

### P10 Cannot trust the output
- What they do: trust is built from layered, mostly automated gates.
  - The pipeline itself: a fresh-context reviewer, "a reviewer never certifies its own prescription". After an incident in #634 (`f2538db8`), review turns never resume the session that prescribed a fix: "one fix round shipped a correctness defect plus the test blessing it, and the resumed session passed both with zero findings".
  - Live-validation scenarios with evidence tables in PR bodies.
  - The PR attestation, verified by `verify.py`, bound to the head SHA.
  - The CI matrix, Greptile at 5/5, and a crewmate review for each merge.
  - `internal/eval`, which replays recorded review passes against "human gold" to measure the reviewer's own quality (`docs/.../reference/eval.md`).
  - "Captain-ordered" benchmarks that publish null results: `benchmarks/issue-1284/results.md`, "The larger real benchmark is also flat ... these measurements do not demonstrate a reliability improvement". A retired feature cites its offline numbers: #1165 `d66e3b3`, "candidate-generation recall against finding locations is 1/98".
- What the human reads: see "What the human reads and what is trusted".
- Where it breaks:
  - The owner exempted himself from the required gate on 2026-09-22 (#1158, `41918ac1`: "Captain override for this change: the action input lets that author pass the check without skipping the job"). This contradicts VISION line 82, "Every change to this repository must pass through its own gate". Inferred: the firstmate persona works under the owner's login (for example "port of #1570" PRs), so the exemption also lets agent-authored owner-account PRs pass without an attestation.
  - #1198's PR body itself says "🚨 High: ... it still omits safety constraints". The PR merged 50 minutes after opening, so a high-risk flag from the pipeline did not block a merge.

### P11 Overwhelm over time
- What they do: from 2026-08-19 the owner delegates almost all project communication to the firstmate persona. Owner comments that do not mention firstmate: 25 in Aug, 4 in Sep, 4 in Oct, none in Nov or Dec. The owner's role becomes "captain", reserved for `new-default` decisions.
- Evidence the human is the bottleneck:
  - 67 open items whose latest marker is `held-captain-decision`; 364 captain-hold marker comments in all (about 274 of them restamps).
  - Owner-authored PRs fell from 40–49 per month (Jul–Sep) to 5 (Oct), 3 (Nov) and 0 merged (Dec).
  - The release PR has been unmerged since 2026-11-05.
  - Earlier triage tools came and went: manual replies (Apr–Jun); "wheelhouse" reminder markers (66 comments, 2026-07-04 to 2026-08-11); `ezoss/*` labels (6 items); firstmate markers (Aug 19 on).
- Where it breaks: delegation scales triage and merging of `restore`/`opt-in` work, but not the captain's decisions. Those queue up, and the agent's restamps add noise rather than reduce the queue.

### P12 Document sprawl
- What they do:
  - "One owner per fact".
  - The 2026-07-10 consolidation (#446): guides link to reference pages instead of restating them; 494 deletions against 145 insertions.
  - Committed evidence was removed from the code branch (#714: "remove committed no-mistakes evidence (now on orphan branch)", 125 files).
  - README is kept "high-level" (CONTRIBUTING line 43).
- Evidence of sprawl anyway:
  - Docs content grew from 102,683 B (Apr 30) to 393,742 B (Aug 31) and 896,031 B (HEAD). One reference page is 138 KB.
  - Skills total 208 KB.
  - Benchmarks are kept as per-issue folders.
  - The comment corpus (5,706 comments, many over 1,500 characters) is the de-facto project journal.
- Cost: Inferred. A human cannot read the docs, the skills or the triage stream end to end; only agents can.

### Other: Untrusted contributions and supply-chain safety of the gate itself
- The pipeline treats the pushed branch as untrusted. VISION line 56: "nothing on it may choose what executes with the owner's credentials". The repo config is read from the default branch (#299 era, "supply-chain RCE" fix, AGENTS.md line 26).
- The required check pins the action to an immutable SHA "never @main: main is editable by the very pull request this gate is judging" (`.github/workflows/no-mistakes-required.yml` lines 58-62).
- Gate agents are kept from loading the target repo's AGENTS.md, so a firstmate-shaped checkout cannot "install a fleet-captain identity on the gate agent" (`internal/agent/codex.go:230`, `claude.go:403`).
- Triage checks first-time fork PRs for workflow changes before approving CI, and keeps a blocked-authors list (`closed-flagged-malicious` 1).

No evidence found for: none. Every problem has some evidence.

## Intent and status: the hypothesis

Found, and in active use, in a split form.

1. Writing the wishes down. VISION.md (2026-07-20, #524) was drafted by "a read-only scout pass over the whole repo (docs, code comments, issue history)". The captain approved it with three explicit stances, and it was landed "byte-for-byte from the approved artifact" (PR #524 Intent). v2 (#691, 2026-08-09) was likewise landed verbatim from a firstmate draft file. v3 (#1222) was "reviewed on a Lavish board" and was prompted by a real failure (#1135). The document is phrased as testable principles, plus closing "aligns when" and "resisted when" sentences.
2. Investigating each item for fit.
   - From 2026-08-19 every issue and PR gets a VISION verdict rule by rule. At first these were "R1–R7" bullets; after #1222, "R1–R8" or named rules. The verdicts are aligns, does not align, or cannot tell, plus a "contract class" (restore, opt-in, new-default).
   - Example (#1484): "One gate, one meaning: does not align. VISION says 'no durable configuration ... may quietly weaken' ... The per-run escape already exists" (https://github.com/kunchenguid/no-mistakes/issues/1484#issuecomment-6205495606).
   - Verdicts that do not align close the item (`closed-vision` and similar). `new-default` verdicts go to the captain.
3. Checklists showing where things stand. Only partly.
   - The state is a machine-readable HTML marker per item, and a GitHub label (`ready-for-pr`, `existing-pr`). There is no aggregated checklist or dashboard in the repository.
   - The per-rule verdict is a checklist per item, not a checklist of VISION clauses against the product.
   - Nothing in the repo answers "which VISION clauses does the current product fail?"
4. How well it worked.
   - It works as a filter on incoming change. Out-of-vision features are refused with quoted text. Settled design questions (deterministic guards, backwards loops, durable skip config) stay settled.
   - It also gives contributors a predictable contract ("Contract-class: restore" means mergeable without the captain).
   - It fails where it routes to the human: 90 captain holds, 364 hold marker comments (about 274 restamps).
   - Small side effects: the R-numbering leaked into code comments and went stale (P8), and the outcome vocabulary sprawled (P1).
5. Over time.
   - Pre-VISION, manual triage (Apr–Jul).
   - VISION written (Jul 20).
   - Triage persona with `class=corrective` (from Aug 19, for example https://github.com/kunchenguid/no-mistakes/pull/650#issuecomment-5385199384).
   - Then the `contract=restore|opt-in|new-default` taxonomy (from 2026-08-29).
   - VISION amended twice in response to incidents (#819 PR enforcement, #887 CI-repair continuity, #1222 runs-forward).
   - Still in use at HEAD (221 marker comments in the first 9 days of December).

## Instruction files in detail

AGENTS.md size history (`git log --format=%h -- AGENTS.md`, `git show <c>:AGENTS.md | wc -l -c`; 161 commits touch it):

| Date | Commit | Lines | Bytes | Event |
|---|---|---|---|---|
| 2026-04-08 | e7e6bef6 | (CLAUDE.md 27 lines) | — | Project memory starts in CLAUDE.md |
| 2026-04-11 | e26dd762 | 88 | 3,707 | AGENTS.md created; `specs/technical-spec.md` (514 lines) deleted in the same commit |
| 2026-06-07 | d3a54e0 | 101 | 4,825 | — |
| 2026-07-09 | 43002ff | 209 | 30,884 | "Maintaining this file" preamble added (#436) |
| 2026-07-10 | 48bd29f | 243 | 39,845 | — |
| 2026-07-10 | 0b0f308 | 140 | 20,467 | Prune 1, #446: "Reduce AGENTS.md incident narratives to durable invariants plus pointers" |
| 2026-08-27 | dc45531 | 363 | 100,259 | Peak |
| 2026-08-28 | 13cdf1a | 82 | 18,257 | Prune 2: "backpass extracting memory to skills" (15 skills created; direct commit by the owner) |
| 2026-09-22 | cd24041 | 204 | 56,230 | — |
| 2026-09-24 | d9f1f8c | 69 | 11,987 | Prune 3, #1198, prompted by the owner's fleet-wide audit after quota-axi |
| 2026-09-25 | 0e46580 | 88 | 30,504 | Contributor #1104 adds the Review Conversation section |
| 2026-11-03 | 67ccc02 | 97 | 36,544 | HEAD state |

- Structure at HEAD (AGENTS.md@d456048c):
  - Intro and layout map (lines 1-15).
  - "Where detail lives" (17-22).
  - "Invariants every change must keep": 33 bullets, each ending in an Owner (24-58).
  - "Test and CI conventions" (60-65).
  - Two un-headed feature blocks. "The Review Conversation" (67-83) is 17 bullets, some over 2,000 characters. "Disk Retention" (86-90).
  - "Maintaining this file" (92-97).
  - Inferred: the two feature blocks violate the file's own bar ("knowledge useful to almost every future agent session"). They are exactly the kind of per-area map the skills were created to hold.
- Layering:
  - CLAUDE.md is a 2-line `@AGENTS.md` import (symlink until #758).
  - `.agents/skills/<area>/SKILL.md` holds 15 files, not user-invocable, loaded by their descriptions.
  - `.no-mistakes.yaml` `document.instructions` holds instructions for the pipeline's own document agent.
  - `skills/no-mistakes/SKILL.md` is the generated product skill shipped to users, which drives the gate.
  - Product prompts carry `agent.MemoryFilesRule` (`internal/agent/memory_files.go`).
- How it is kept small: by periodic human-ordered prunes executed by agents, extraction into skills, a prompt contract forbidding pipeline agents from adding to the file, and ownership pointers. It is not kept small by any automated size check. There is no test on AGENTS.md size, and I found none in `*_test.go`.
- What was moved out:
  - incident narratives (to code comments and tests, per #446);
  - Makefile and directory restatements ("Build, test, and release commands are owned by the `Makefile`; read it");
  - per-area implementation maps (to skills, 08-28 and 09-24);
  - provider CLI traps (to comments in `internal/scm/*/...go`, AGENTS.md line 21);
  - rationale lines (to code owners, #1198: "add the few rationale lines that only lived in AGENTS.md to their code owners").
- Skill files carry the same pattern at larger scale: invariant, then owner, then "Regressions:" test list. Example: the "Recorded Human Decisions on Findings" bullet in `pipeline-review-and-agents/SKILL.md` names about 30 tests.

## What the human reads and what is trusted

- Read by the human:
  - VISION.md drafts, reviewed in full before landing, on a "Lavish board" (#1222 Intent).
  - `new-default` decisions surfaced as captain holds.
  - Review-bot overrides that need acceptance (#994).
  - Questions the product's review conversation raises at a gate (`axi answer ... --by captain`, `docs/.../reference/cli.md:437`).
  - The owner's own instructions are quoted verbatim into `## Intent` in PR bodies, for example #1198: "can we do an audit of my other repos with 100+ stars...".
- Trusted without human reading:
  - `restore` and `opt-in` PRs that pass CI, the attestation check and Greptile 5/5 are merged by firstmate ("Merging now.", #1517).
  - Issue triage and replies.
  - Pruning of agent memory: the #1198 PR says scenarios were "untested ... Human review of the instruction contract is needed", and it merged 50 minutes later.
- Author says (VISION.md lines 29-35): "The human owns intent, judgment calls, and the merge decision ... The ambition is to shrink human attention per change toward the few decisions that genuinely need a human." Backed partly. The repository shows that the routing (captain holds) exists. It also shows the merge decision is in practice delegated for restore and opt-in classes, so the human owns the merge only for `new-default` changes.
- PR bodies are "written for a reviewer who was not there" (VISION line 64). Each PR carries Intent, Risk Assessment, Testing with live-scenario tables, and a per-step Pipeline section (PR #1895).

## How practices changed over time

| Date | Change |
|---|---|
| 2026-04-04 | Repo created. |
| 2026-04-08 | 514-line `specs/technical-spec.md` implementation plan (rebuild of airlock in Go) plus 27-line CLAUDE.md. |
| 2026-04-09 | `gnhf` overnight agent loop: 65 commits in one night polishing the TUI against `internal/tui/DESIGN.md`, each "with 3 new TDD tests". Never repeated. |
| 2026-04-11 | Spec deleted. AGENTS.md (88 lines) becomes the memory. CLAUDE.md is emptied (later symlinked). |
| 2026-04-13 → 04-21 | Tests over CI/release workflows begin (`workflow_docs_test.go` 04-13, `workflow_release_test.go` 04-20). Required checks and the generated-file guard (#125). Dogfooding through the gate begins (PR numbers from #6). |
| 2026-06-06 | Pipeline evidence committed under `.no-mistakes/evidence/`. |
| June | Owner PRs move to `fm/` firstmate branches (10 in Jun, 41 in Jul). |
| 2026-06-09 | "docs: explain the no-mistakes requirement and drop the TDD guideline" (direct commit). |
| 2026-07-04 | Wheelhouse contributor-reminder bot markers begin (to 08-11). |
| 2026-07-09/10 | "Maintaining this file" preamble. Prune 1. One owner per fact for docs. Document placement policy replaces "exhaustive-corpus-sweep" (90/121 PRs had doc commits). |
| 2026-07-20 | VISION.md v1. |
| 2026-07-21 | Dogfood contract test: no broad local test command. |
| 2026-08-01 | Review session reuse (introduced 07-10, #444) reversed: reviewers run session-free (#634). |
| 2026-08-09 | VISION v2. |
| 2026-08-11 | Evidence moved to an orphan branch (#714). |
| 2026-08-19 | Firstmate persona triage with HTML markers begins. Greptile reviews begin in August. |
| 2026-08-21/22 | Attestation required (review/test/document completed, #797). Shared `require-no-mistakes` action for the "fleet" (#819/#821). |
| 2026-08-28 | Prune 2 by extraction to 15 skills (backpass). |
| 2026-08-29 | `contract=restore\|opt-in\|new-default` taxonomy appears. |
| 2026-09-22 | Owner exempted from the required check (#1158). |
| 2026-09-24 | Prune 3. MemoryFilesRule (#1189), loosened next day to review rather than block (#1203). |
| 2026-09-25 | Decision revalidation (#1135/#1206) reverted (#1221). VISION gains "The pipeline runs forward" (#1222). |
| 2026-09-25 → HEAD | AGENTS.md regrows to 36.5 KB through contributor PRs. Skills reach 208 KB. |
| 2026-10 → 12 | Owner PRs nearly stop. External PRs dominate. Captain-decision queue grows to 90 items. Releases pause after 11-05. |

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason |
|---|---|---|---|---|
| Up-front implementation spec `specs/technical-spec.md` | 2026-04-08 `e7e6bef6` | 2026-04-11 `e26dd762` | AGENTS.md | Inferred: once the implementation existed, the plan was superseded. The commit gives no reason ("docs(agents): add agents documentation"). |
| Overnight agent loop polishing against a design doc (`gnhf #N`) | 2026-04-09 | after that one night | Gated PRs | Inferred: none stated. `gnhf` is a separate tool of the author's (assignment notes). |
| Committing pipeline evidence into the code branch | 2026-06-06 | 2026-08-11 `89152aaf` (#714) | Orphan evidence branch | VISION line 62: "artifacts are durable and PR-visible, but the shipped branch's history is the author's change and nothing else". |
| Durable reviewer session across rereviews | 2026-07-10 `48bd29f6` (#444) | 2026-08-01 `f2538db8` (#634) | Session-free review turns plus explicit round history | "one fix round shipped a correctness defect plus the test blessing it". |
| A monolithic AGENTS.md as the single memory | 2026-04-11 | 2026-08-28 `13cdf1a` | AGENTS.md (every-session) plus 15 area skills | Size: 100 KB. |
| Wheelhouse reminder bot / ezoss labels for contributor triage | 2026-07-04 | 2026-08-11 (last marker) | Firstmate persona triage markers | Inferred: replaced by the richer agent triage. |
| `class=corrective` triage tag | 2026-08-19 | about 2026-08-29 | `contract=restore\|opt-in\|new-default` | Inferred: the new taxonomy maps onto VISION's "new default must be opt-in" rule. |
| Recorded-decision revalidation as a pipeline restart (#1135, #1206) | 2026-09-20 | 2026-09-25 `7e00a9d2` (#1221) | Decisions carried as prompt context; VISION "The pipeline runs forward" | "dead-ended runs whose housekeeping steps commit on every pass". |
| Jev/TypeSafe review pre-brief (#1120, #1160) | 2026-09-19 | 2026-09-22 `d66e3b3` (#1165) | Nothing; a tombstone config key | Benchmark: "candidate-generation recall ... is 1/98". |
| Pipeline agents blocked from editing memory files (#1189) | 2026-09-24 | 2026-09-25 `844ac2f` (#1203) | Review without blocking; correction-only for the document step | "review memory-file changes without blocking them". |
| ExecPlan and tech-debt tracker (`.agent/exec-plans/`) | 2026-08-21 (one contributor) | never adopted | — | A contributor's own Codex workflow, not a repo practice. |

## Claims versus evidence

- Author says (VISION line 82): "Every change to this repository must pass through its own gate". Partly backed:
  - Contributors are gated by a required check, and 523/770 non-bot commits carry pipeline fix commits.
  - But the owner's login is exempt since #1158, and 6 direct non-PR commits by contributors landed on 2026-08-20/21 (Bo, Tom Maffia, Andrew Kim, deeto15, Matthias, Eeshaan Sarda; for example `4c58ac33`, `132fb103`). Inferred: these were rebased or squashed in by the maintainer.
- Author says (AGENTS.md line 96): "Prefer rewriting or pruning existing entries over appending new ones". Not backed. AGENTS.md has tripled since the last prune, entirely through appends.
- Author says (VISION line 29): "The human owns ... the merge decision". Partly backed; merges of restore and opt-in PRs are by the firstmate persona.
- Author says (VISION line 82): "field incidents become regression tests before they become memories". Mostly backed: incident commits ship tests, and skills list them. Four listed tests do not exist.
- Author says (`.no-mistakes.yaml`): "AGENTS.md and CLAUDE.md ... never add sections". This binds the pipeline's agents only. Contributor-authored additions passed review (#1104).
- Scout note: "many workflow_*_test.go files that test the CI configuration itself". Confirmed: 17 root-level test files, about 4,600 lines.

## Costs, limits, and what does not transfer

- Suits: a single owner of a popular open-source tool with a high inbound volume of agent-written contributions. It needs a principle document with a crisp classification (restore / opt-in / new-default) that lets an agent triage and merge most changes without the human. The owner must accept the agent speaking publicly under their account.
- Costs:
  - about 3,800 long agent comments in 4 months;
  - per-item VISION re-verdicts on every restamp;
  - a 245 KB agent-memory corpus that needs repeated human-ordered prunes;
  - 896 KB of docs;
  - a 9-shard Windows CI matrix that is itself a recurring flake source;
  - about half of external PRs discarded.
- Limits:
  - The classification routes judgment to the human but does nothing to reduce the human's queue.
  - The state lives in comment markers and labels, not in a view the human can scan.
  - VISION is checked per incoming item, not as a standing audit of the product.
  - The memory-file rule cannot reach contributors' own agents.
- Does not transfer:
  - to private or team projects with no stream of outside PRs, where the triage machinery is overhead;
  - to projects whose "product" is not itself a review gate. Here the repository can dogfood its own trust machinery, with attestations, live-validation evidence and an eval corpus, which most projects would have to build or buy separately.

## Notable excerpts

- AGENTS.md@d456048c lines 94-97: "Keep this file for knowledge useful to almost every future agent session in this project. / Do not repeat what the codebase already shows; point to the authoritative file or command instead. / Prefer rewriting or pruning existing entries over appending new ones."
- Commit `a2ba538` (#1189): "AGENTS.md and CLAUDE.md load into every future agent session, so their content is a human decision about what every session pays tokens for - not automated pipeline output."
- Commit `0b0f308` (#446): "Reduce AGENTS.md incident narratives to durable invariants plus pointers to the authoritative implementation and regression tests ... (243 -> 140 lines, ~9.9k -> ~5.1k tokens per agent session)."
- VISION.md@d456048c line 44: "Neither a deterministic boundary on what a step may touch nor a rigid guard bolted on after it belongs in the gate ... when a step still errs despite what it was told, the answer is better context and instruction for that step and a PR that shows the human what it did."
- VISION.md line 31: "Every judgment has exactly one owner: when two mechanisms would judge the same question, they are reconciled into one, never stacked on top of each other."
- Triage comment, https://github.com/kunchenguid/no-mistakes/pull/1128#issuecomment-5764565477: "This is a **captain-decision hold — waiting on the captain, NOT on the author.** ... **contract=new-default** — bug-fix / VISION motive does not turn that into restore. **No auto-merge. Not rebasing while flagged.**"
- `.agents/skills/documentation-guidance/SKILL.md` line 26: "Do not reintroduce exhaustive-corpus-sweep language; it caused doc commits in 90 of 121 audited PRs."
- `workflow_release_pr_ci_exclusions_test.go` lines 14-20: "TestPullRequestWorkflowsExcludeReleasePleaseOutputs is the drift check for the release-please zero-run path filter ... adding an extra-files entry ... without updating the workflows fails CI."
- PR #691 Intent: "Do not merge, append, partially edit, reword, reformat, re-wrap, or otherwise improve the approved text ... If validation would require changing the approved VISION wording itself, do not change it; escalate to firstmate instead."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| VISION.md as written product intent with align/resist criteria | P7, P6 | 2026-07-20 | in use (v3) | `VISION.md`; #524, #691, #1222 |
| Agent triage of every issue/PR against VISION rule by rule, with a contract class | P7, P1, P9, P11 | 2026-08-19 (taxonomy 08-29) | in use | comment corpus; issue #1894 comment |
| Machine-readable triage markers in HTML comments | P1, P3 | 2026-08-19 | in use, vocabulary sprawled | 3,652 marker comments |
| Captain-decision holds for `new-default` changes, periodic restamps | P11, P3, P10 | 2026-08 | in use; queue of about 70 open | #1128, #1515 comments |
| Agent merges restore/opt-in PRs on green CI + Greptile 5/5 | P10, P11 | 2026-08 | in use | #1517 comment |
| Required check: PR body attestation bound to head SHA | P10 | 2026-04-21; attestation 2026-08-21 | in use; owner exempt since 09-22 | `.github/workflows/no-mistakes-required.yml`; #797, #1158 |
| Tests that parse CI/release YAML and config to assert properties | P8, P2 | 2026-04-13 | in use (17 files) | `workflow_*_test.go`, `dogfood_test_contract_test.go` |
| Docs-phrase pinning tests ("canonical invariant sentences") | P8 | 2026-07-10 | in use | `internal/cli/axi_guidance_test.go` |
| Generated skill plus `make lint` drift check; guard on generated files | P8 | 2026-04-21 / 2026-06-07 | in use | Makefile line 99; `guard-generated-files.yml` |
| One owner per fact; ownership map in AGENTS.md and `.no-mistakes.yaml` | P5, P12, P8 | 2026-07-10 | in use | #446; `.no-mistakes.yaml` lines 20-41 |
| AGENTS.md "Maintaining this file" self-governance preamble | P4 | 2026-07-09 | in place but ineffective | #436 |
| Periodic human-ordered memory prunes; extraction to area skills (backpass) | P4 | 2026-07-10, 08-28, 09-24 | changed (episodic) | `0b0f308`, `13cdf1a`, `d9f1f8c` |
| Prompt contract: pipeline agents do not add to memory files | P4 | 2026-09-24 | in use (softened 09-25) | #1189, #1203 |
| Invariant, then Owner, then "Regressions:" named tests in memory | P2, P5 | 2026-07 onward | in use; 4 phantom names | skills; P8 finding |
| Inline decision labels (Decision 41-A, C2 = a, captain's ruling) | P6 | 2026-09 | in use; no decision log | `concepts/gate-model.md` line 185; skills line 103 |
| Retired config tombstones | P6 | 2026-09-22 | in use | AGENTS.md line 58; `config.go:1551` |
| Owner tasks as firstmate `fm/` branches with verbatim `## Intent` | P9, P7, P11 | 2026-06 | in use | PR #1198, #1222 |
| Pipeline `intent` step: request as acceptance criteria for review | P7, P10 | 2026-04 (explicit intent 07-11 #448) | in use | `docs/.../pipeline-steps.md` lines 59-78 |
| Captain-ordered benchmarks with published null results | P10, P6 | 2026-09-19 | in use, per issue | `benchmarks/issue-*/` |
| Local eval corpus scoring the reviewer against human gold | P10 | 2026-08-11 | in use | `internal/eval`; `reference/eval.md` |
| Evidence on an orphan branch, not in code | P12 | 2026-08-11 | in use | #714 |
| Up-front spec file | P7 | 2026-04-08 | abandoned 04-11 | `specs/technical-spec.md` |
| Overnight agent loop against DESIGN.md | P7, P9 | 2026-04-09 | abandoned | `gnhf #1..#65` commits |
| ExecPlan / tech-debt tracker | P3, P9 | 2026-08-21 | never adopted | `.agent/exec-plans/` |

## Open questions and thin evidence

- The triage protocol itself (contract classes, outcome vocabulary, restamp cadence, merge authority) is not written down in this repository, nor in the `kunchenguid/firstmate` clone (no hits for `contract=`, `new-default` or `held-captain-decision` outside two unrelated files). It is inferred from comments only.
- Who presses merge cannot be told from the API: every merge shows `kunchenguid`. That firstmate merges restore/opt-in PRs autonomously rests on its own comments ("Merging now."), not on repository configuration.
- Why releases paused after 2026-11-05 (release PR #1717 open, no comments) is unknown. Inferred: it waits for the captain.
- "Lavish board" (#1222), and the drafts directory named in #691 (a path on the owner's machine under firstmate's data), show that VISION review happens outside the repository; I could not inspect them.
- Model-written share is measured by proxies (pipeline fix lines, `fm/` branches, persona comments). Human-typed code in the owner's commits cannot be separated from agent-typed code.
- Sampling: I read about 25 triage comments in full, out of 3,652 marker comments. Outcome and contract counts are exact over the corpus, but they are regex counts over free-form text: "outcome=closed-stale-" is truncated by my pattern, and some comments carry several markers.
