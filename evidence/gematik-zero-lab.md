# gematik/zero-lab

Rust and Go building blocks (PKI/TSL validation, JOSE, Konnektor, IDP, ePA, ZETA clients, server sidecars) for the German health Telematikinfrastruktur, built since mid-2026 at very high speed by one maintainer steering model workers through a rules-in-`docs/` plus Backlog.md task system.

## Studied

- URL: https://github.com/gematik/zero-lab
- HEAD studied: `2530f9ae4dc44b171438fdd4f4f58fc2f462219b`, 2026-12-06 17:44 +0100 ("jwz ADR 0001: the jsonwebtoken issue offered upstream, #568").
- Clone: full clone (repo is ~24 MB by `gh-axi api repos/gematik/zero-lab --jq .size` = 23984 KB) at `/tmp/claude-1000/s/562493055157/scratchpad/repos/gematik-zero-lab-full`. (A blob-less, no-checkout clone of the same repo already existed at `.../repos/gematik-zero-lab`; it was not complete, so a new full clone was made.)
- Date of study: 2026-12-09.
- Sources: whole git history (2083 commits); every agent-instruction file and its history; `docs/` (14 files), the Backlog.md tree (`backlog/`: 431 task files, 39 archived, 25 decisions, 9 docs, 1 draft, 2 milestones) read by frontmatter tallies plus about 20 tasks read in full; Justfiles of both workspaces; traceability tables. GitHub: all 99 pull requests listed (API, with created/merged timestamps), 4 read in full (#63, #65 by list, #75 with its review, #97); the only issue (#20, 1 issue total) read; labels listed (9 GitHub defaults, unused); releases listed (13, all `rust/ti-cli`). No rate limiting was hit.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 134,774 lines of Rust in 438 files; 121,287 lines of Go in 532 files; 42,552 lines of Markdown in 633 files; 2,580 tracked files | `( cd <clone> && git ls-files -z -- '*.rs' \| xargs -0 cat \| wc -l )` and likewise for `*.go`, `*.md`; `git ls-files \| wc -l` |
| Long-lived | First commit 2024-02-26 (`5d5d5696 First commit`), last 2026-12-06; 26 active months in a 34-month span. But 1,734 of 2,083 commits (83%) fall in Sep–Dec 2026, 1,136 in November 2026 alone; the managed (Backlog.md) era is 2026-10-09 to 2026-12-06, about 2 months | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | No `Co-authored-by` trailers at all, and this is policy: "Commits and pull requests carry no tool or assistant attribution; they are the author's" (`docs/conventions/git-and-releases.md@2530f9ae:27-28`). Signals instead: (a) `CLAUDE.md` with a "For agents" section; (b) June 2026 plans headed "For agentic workers: REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development" (`go/pdp/docs/pep-alignment-plan.md`, `go/pep/proxy/docs/pdp-backend-plan.md`, both 2026-06-27); (c) task notes naming branches `worktree-agent-a12070c6fad0cf3a1` etc. in 7 task files (Inferred: Claude Code subagent worktrees); (d) "Fable 5.2 review" in TASK-503 and "Reviewed by Fable 5.2" in archived TASK-516 (Inferred: a model reviewer); (e) 211 of 470 task files record "the maintainer" deciding in the third person, i.e. written by someone other than the maintainer; (f) 370,775 lines of Rust/Go added since 2026-06-01 vs 56,421 before (87%), with up to 107 commits a day (2026-11-15) by one identity | `git log --format=%B \| grep -iE '^co-authored-by:'` (0); `git log --no-merges --since=2026-06-01 --numstat -- '*.rs' '*.go'`; `git log --format=%ad --date=short \| sort \| uniq -c \| sort -rn`; `grep -l -i maintainer backlog/tasks/* backlog/archive/tasks/*` |
| One person or tiny team | 100% of commits by one person under four identities: `Sergej Suskov <108782+spilikin@…>` 1997, `spilikin` 71, `Sergej Suskov <…@gematik.de>` 14, one local identity 1. The account is an organisation (gematik), but the only other contributors are one external PR (#75, unmerged) and one external issue (#20) | `git shortlog -sne HEAD`; `gh-axi api repos/gematik/zero-lab --jq .owner.type` = Organization |

Verdict: qualifies on large, one person, and (by strong inference, not trailers) mostly model-written since June 2026; "long-lived" holds for the repository (34 months) but the model-driven management system studied here is only about two months old, so its durability is not yet tested.

## What the project is

- Purpose (README.md@2530f9ae:1-13): "Libraries and tools for the German Telematikinfrastruktur (TI), in Rust and Go: TI PKI and TSL validation, JOSE with the TI's brainpool profiles, Konnektor, IDP-Dienst and FHIR-Directory clients, ePA, and `ti`, the command-line tool on top. Security-critical: specified once, proven alike in both languages, verified, not only tested." The PDP/PEP are prototypes; `go/pdp` is frozen (decision-19).
- Two workspaces: `rust/` (17 crates, Cargo workspace; `rust/Cargo.toml` members) and `go/` (22 modules in `go/go.work`), each unit versioned by its own git tag (`rust/<crate>/vX.Y.Z`, `go/<module>/vX.Y.Z`; 251 tags). `spec/` holds six language-neutral specifications with rule IDs and test corpora that both languages must pass ("neither the Rust nor the Go code is the specification", `spec/README.md@2530f9ae:3-6`).
- Layers (AGENTS.md@2530f9ae, Rust table): vocabulary (`ti-types`, `ti-cache`) → core (`jwz`, `ti-jwz`, `ti-pki`, `ti-pkcs12`) → engine (product clients without I/O) → adapter (`ti-tls`, `ti-client`) → host (`ti-cli`, `ti-wasm`, `ti-hsm-sidecar`) plus tooling crates (`traceability`, `unsafe-audit`). Go: libraries that "read no environment, flag or file", and commands.
- History in phases (from commit subjects): 2024-02 to 2026-02 sparse, human-style commits ("upda dependencies", `b0fbaf80` 2026-02-25); 2026-06 a burst in conventional-commit style with superpowers plans (`feat(pep): … (S5 R1)`, 2026-06-28); 2026-09 the Rust port ("Add certificate verification command…"); 2026-10-09 onwards the Backlog.md era with a distinctive article-light prose style ("ti-asl-client: the review's findings, and tests for the checks no test caught (TASK-502)").
- No CI at all: no `.github/` directory now or in history (`git log --all -- .github` empty); PR #75 shows "this PR has no CI checks configured". Every gate is a local `just` recipe.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent rules summary | `CLAUDE.md` | Summary of binding rules plus "For agents" bullets; links to `docs/` | 70 lines, 587 words | 2cc415d1 2026-10-14 | 249dd5f7 2026-12-06 | Inferred: agent, by maintainer instruction | Yes (16 commits) |
| Repository map | `AGENTS.md` | One row per crate/module/spec: layer, purpose, deps, "read next"; task→unit table; "states no rules" | 128 lines, 2,006 words | 7a9bd3ec 2026-11-25 (TASK-424) | 03f40218 2026-12-06 | Agent | Yes (20 commits in 11 days, `git log -- AGENTS.md`); completeness checked by `just agents-map` |
| Module pointer | `go/brainpool/CLAUDE.md` | Was 30-line agent notes; now a 5-line pointer to README | 5 lines | 7d20e935 2026-10-13 | be790e19 2026-10-15 | Agent | Frozen as a pointer |
| Tool guide for agents (product) | `rust/ti-cli/AGENTS.md` | How agents use the `ti` CLI; compiled into the binary, printed by `ti agent`; unit test checks error-kind table vs binary | 658 lines | 2026-09-27 (81 lines) | 698c566d 2026-12-04 | Agent | Yes (72 commits) |
| Principles | `docs/principles.md` | 11 criteria "every change is held against"; "Gaps … are backlog tasks" (line 52) | 53 lines | fa52ba67 2026-10-15 | 069af9e3 2026-11-12 | Agent | Yes |
| Binding rules | `docs/architecture.md`, `docs/interop.md`, `docs/languages.md`, `docs/design/{keys,servers,testing}.md`, `docs/conventions/*.md` (6) | "Each rule lives in exactly one document" (`docs/README.md:43-48`) | 1,823 lines total; `servers.md` 702 lines, 32 numbered rules | fa52ba67 2026-10-15 | 2026-12-06 | Agent | Yes; grew 1,068 → 1,823 lines (Oct 15 → Dec 6) |
| Language profiles and dev guides | `rust/docs/design.md`, `go/docs/design.md`, `rust/docs/development.md`, `go/docs/development.md` | Map rules to a language; build/check/release | 245 / 288 / 556 / 238 lines | 2026-09/10 | 2026-12 | Agent | Yes |
| Backlog conventions | `docs/conventions/backlog.md` | Where task changes land, what goes in, how to write and work a task | 72 lines | fa52ba67 2026-10-15 | 9d2a76fb 2026-11-22 | Agent | Yes (6 commits) |
| Text-for-agents conventions | `docs/conventions/agents.md` | Map rules; one guide per tool; skills as entry points | 84 lines | a6bef895 2026-10-26 | 7a9bd3ec 2026-11-25 | Agent | Partly: skills sections describe things never built (see P8) |
| Backlog (Backlog.md CLI) | `backlog/tasks/` | Every piece of work, gap and finding; status, AC, notes, final summary | 431 files (420 Done, 1 In Progress, 10 To Do); median 39 lines | 3a056ceb 2026-10-09 (under `rust/docs/backlog`) | 2026-12-06 | Agent via CLI | Yes; 491 of 2,083 commits have subjects starting "backlog"/"Backlog" |
| Archive | `backlog/archive/tasks/` | Archived (not to be done) tasks | 39 files; 64 archived files were deleted on 2026-11-05 | 17ff72e9 2026-11-02 | 2cef5bed 2026-12-06 | Agent on maintainer decision | Yes |
| Decisions | `backlog/decisions/` | "Decisions that settle a question for good" | 25 files: 17 accepted, 7 proposed, 1 superseded | 3a056ceb 2026-10-09 | 9786d3c5 2026-12-05 | Agent | Yes, but statuses lag (P6) |
| Background docs | `backlog/docs/` | Longer analysis: architecture record (doc-1), audits (doc-6 RFC 9700), plans for review (doc-7), briefs (doc-9) | 9 files, 2,063 lines | 2026-10 | 2026-12 | Agent | Point-in-time snapshots |
| Draft | `backlog/drafts/draft-1` | Observability spec "not binding"; parks gaps from TASK-394 | 86 lines | 1fd23819 2026-11-20 | 33f08eba 2026-11-22 | Agent | Untouched 14 days |
| Milestones | `backlog/milestones/m-0`, `m-1` | Release groupings (ti-cli 0.6.0, jwz 0.2.0) | 2 files; 35 tasks carry a milestone | 2026-10 | 2026-10 | Agent | No new milestones since |
| Crate ADR | `rust/jwz/docs/adr/0001-jwz.md` | jwz library decision, amended in place | 455 lines | 244f799b 2026-10-09 | 2530f9ae 2026-12-06 | Agent | Yes (23 commits) |
| Traceability tables | `rust/*/docs/traceability.md` (11), `go/dpop/TRACEABILITY.md` | Requirement ID → code citing it → tests named after it; generated, test fails if stale | 555 lines (Rust) | f2ac2df3 2026-10-10 (jwz); cfb35c54 2026-11-05 (ti crates) | 2026-12 | Generated | Yes |
| Verification stamps | `rust/jwz/verification/stamps/*.toml` | Hashes of inputs of formal proofs (Kani, hax, browser); test fails when inputs change | 3 files | 2026-10 | 2026-12 | Generated | Yes |
| Release notes | `ReleaseNotes.md` (Go), `rust/ReleaseNotes.md` | Per-unit entries; Rust keeps an "Unreleased" block per crate | 2,101 / 1,879 lines | 2024/2026-09 | 2026-12 | Agent | Yes |
| Gates | `rust/Justfile` `check` (line 415), `go/Justfile` `check` (line 109), `check-changed`, `mutants-gate`, `agents-map`, `core-deps`, `unsafe-free`, `vet`, `deny`, `nonprod-absent` | All checks are local recipes; no CI | rust/Justfile ~1,650 lines | 2026-09 | 2026-12 | Agent | Yes |
| Superpowers plans (abandoned format) | `go/pdp/docs/pep-alignment-plan.md`, `go/pep/proxy/docs/pdp-backend-plan.md`, `go/pep/proxy/docs/gateway-plan.md` | Step-by-step plans with `- [ ]` boxes for subagents | 554 / 790 / 122 lines; 82 unchecked boxes, 0 checked | 2026-06-27/28 | 2026-11 (renames only) | Agent | No; stale |
| Per-module backlog (abandoned format) | `go/pep/proxy/docs/BACKLOG.md` | pep's own backlog | 11 lines | a9f25fa9 2026-06-28 | a11372ad 2026-11-02 | Human or agent | No; contradicts "one backlog" |
| Contribution rules | `CONTRIBUTING.md` | Work starts from a backlog task; maintainer creates tasks for external contributors | 92 lines | 9d8b8af0 2026-10-13 | a6bef895 2026-10-26 | Agent | Yes |
| GitHub issues/labels/PRs | github.com | 1 issue total, 9 default labels unused, 99 PRs (98 opened by the maintainer: 95 merged by him, 3 closed unmerged; 1 external, open) | — | 2024 | PR #100 2026-12-02 | — | PRs largely replaced by local merges after 2026-11-19 |

## How work flows

Sizing and hand-out. Work is a Backlog.md task created on `main` ("New tasks are created on `main` only, never on a branch", `docs/conventions/backlog.md@2530f9ae:16-18`). A task has a unit-prefixed title, a "why" description with concrete facts, observable acceptance criteria (one per line, "not steps"), labels, priority, references to the rule document, and dependencies (lines 34-54). Larger items get subtasks (19 subtask files, e.g. `task-97.1`…`97.4`). Since 2026-11-07 a branch carries several tasks ("Maintainer, 2026-11-07: branches are bigger and carry several tasks; the full check runs once per branch", TASK-260 description; commit 159edcec), with `just check-changed` per change and the full `just check` once per merge. Parallel work shows as branches named `go-batch`, `chore/batch-254-257`, `chore/batch-238-218-233-224-13` (merges 88fd84e0, abe8cc4e, 94aa01c7 on 2026-11-07) and as `worktree-agent-<hex>` branches recorded in task notes (TASK-14, 50, 51, 59, 83, 503, 504).

Doing. The agent sets the task In Progress, writes the plan and implementation notes into the task "while working, not at the end from memory", ticks criteria, and sets Done with a final summary "what changed, how it was verified, what was left out and where it went" (`docs/conventions/backlog.md:56-68`). 969 of 1,358 non-merge commits since 2026-10-09 name a task in the subject (71%) (`git log --no-merges --since=2026-10-09 --format=%s | grep -cE 'TASK-[0-9]+'`).

Review and merge. The written rule is "Changes reach `main` only through a pull request … The maintainer reviews and merges; nobody merges their own pull request" (`docs/conventions/git-and-releases.md:13-15`). In practice 98 of 99 PRs were opened by the maintainer and the 95 merged ones were merged by him (`merged_by: spilikin` spot-checked on #5, #40, #63, #97), typically within seconds to minutes (PR #63 created 20:47:43Z merged 20:48:23Z; PR #100 17:48:43Z → 17:48:49Z; API `pulls?state=all`), with no review recorded on any of them (`gh-axi pr list` review column "none" for all but #75). After PR #98 (2026-11-19) branches are merged locally: since 2026-11-20 main has 78 non-PR merge commits and 1 PR merge (`git log --first-parent --merges --since=2026-11-20 main`). Review happens inside the work: "the review's findings" commits (e78392db), "security review's fixes" (afc43103), "follow-ups from the final review of TASK-315" (a4d00746), and a reviewer named "Fable 5.2" (TASK-503 notes). Inferred: review is done by a separate model pass and the human reads the task notes and decides; the PR is no longer the review surface.

### Unit of work 1: TASK-502, the ZETA/ASL client in Rust (2026-12-05/06)

1. Intent: decision-18 (2026-11-16) put VAU/ASL in zero-lab; decision-26 (2026-12-05 06:33) put it in a Go module `go/asl`; it was amended the same day twice by "the maintainer": first "Go is the server, Rust the client", then "the new zeta-authserver already carries ASL … zero-lab therefore builds no ASL server and no module go/asl" (`backlog/decisions/decision-26 …md@2530f9ae`). Commit 9786d3c5 "Backlog: ASL stops at the Rust client (TASK-502); TASK-456 archived, decision-26 amended".
2. Plan: TASK-502 created 2026-12-05 06:53 with 9 criteria tied to a brief (doc-9 R1–R15) and a defect review of the upstream library (doc-8). Maintainer decisions are recorded as dated notes: "Maintainer, 2026-12-05: CBOR through our own strict decoder, no crate" (febd9c61).
3. Agent work: 2039d5b3 "ti-asl-client: the ZETA/ASL client as a core without I/O"; d1483c26 "unsafe exceptions: keccak and sponge-cursor approved"; notes record live interop runs against a real ZETA Guard, then "AC1 … waived; live interop will be tested differently. The vsdm-ref test code … is removed".
4. Review: e78392db "the review's findings, and tests for the checks no test caught" (26 files, +655/−283).
5. Merge: f852d281 2026-12-06 "Merge ti-asl-client … (TASK-502)" (local merge, no PR). AGENTS.md row and `core-deps` check added in the same work.
6. Follow-up: status stays In Progress because "AC7 open: the fuzz recipe has not run (cargo-fuzz not installed)"; a new TASK-509 "re-evaluate the ML-KEM backend when ml-kem reaches 1.0" (3c1fcdf0). The traceability table `rust/ti-asl-client/docs/traceability.md` lists 46 references, 8 with no test.

### Unit of work 2: an external agent skill, PR #75 (2026-10-25 → still open)

1. Intent: an external contributor (ibeketov) adds a Claude Code skill for `ti` with per-subsystem references (https://github.com/gematik/zero-lab/pull/75). The PR body notes: "No backlog task: the `backlog` CLI was not available in the environment … Happy to have one filed."
2. Review (2026-10-26, changes requested): the maintainer rejects duplication — "it adds a second description of `ti` next to the one we ship … A copy drifts, and this one already had: `output_exists` exits 2, not 5" — moves the useful material into `rust/ti-cli/AGENTS.md`, adds a unit test that fails when the error table and binary differ, and lays out an architecture (decision-9; `docs/conventions/agents.md`) with tasks TASK-141, TASK-144, TASK-145.
3. Follow-up: TASK-141/143/144/145 were archived on 2026-11-02 ("Reduce the backlog to essential tasks … skills and small leftovers", 17ff72e9) and the archive files were deleted on 2026-11-05 ("Delete the archived tasks", 60fd9cce). The PR is still open with changes requested; `docs/conventions/agents.md@2530f9ae:51-57` still states that usage skills "live flat in `skills/`" and that "`just check` fails on a difference" — no `skills/` directory exists and no Justfile recipe mentions skills (`grep -n skill rust/Justfile go/Justfile` finds none).

## Findings by problem

### P1 Cannot tell what is done
What they do: the Backlog.md tree is the status surface: every task carries `status`, ticked acceptance criteria and a final summary with the merge sha ("Merged into main at 50ea3d15", TASK-50). The CLI offers a board and a browser view (`backlog/config.yml`: `default_port: 6420`, `auto_open_browser: true`). Per-requirement status is in generated traceability tables (a "–" in the Tests column is a requirement cited in code with no test). AGENTS.md rows carry a unit status ("unreleased", "frozen"). Rust release notes keep an "Unreleased" block per crate.
Evidence: status counts over time from `git grep '^status: '` at dated commits: 2026-10-15 Done 14 / To Do 104; 2026-11-01 75 / 106; 2026-11-06 170 / 15; 2026-12-06 420 Done / 1 In Progress / 10 To Do.
Cost: 491 backlog commits (24% of all; 371 of 1,136 in November).
Where it breaks: "Done" is not always "all criteria met": 21 Done tasks have unticked criteria (e.g. TASK-304 has 3 unticked boxes and a summary "Shipped in kv v0.2.0"), and 29 Done tasks lack a final summary (`grep` over `backlog/tasks`). Some Done tasks are "Closed without change" (TASK-84: "go/epa's gated tests, which are not continued"), so the Done count mixes shipped and dropped. The June 2026 plan files show 82 unchecked boxes and 0 checked although the work shipped (June commits "S5 R1"…"S5 R7"), so the old plan format is not a status source.
Problem visible: yes, partly (see the unticked-but-Done tasks).

### P2 A fix keeps coming back
What they do: tests are named after the requirement they prove and tables trace them (`docs/design/testing.md@2530f9ae:33-56`); mutation testing is a release gate for security units (`testing.md:103`; `rust/Justfile` `mutants-gate`); "tests for the checks no test caught" passes remove a check and see whether a test fails (TASK-504: "Mutation checks during TASK-503 showed no test fails when one of these is removed: the CRL signature check …"); proof stamps hash their inputs so a stale proof fails (`rust/jwz/verification/stamps/kani.toml`).
Evidence of the problem: the OCSP time window flipped four times in eight days: 49ccbf3e 2026-11-27 "a nonQES certificate's OCSP response is valid for an hour after producedAt (A_23225)" (TASK-448); 3d3a07f7 2026-12-01 "GS-A_5215 for every OCSP response again until TASK-461" (TASK-462); e7b4cf95 2026-12-04 "GS-A_5215 by default, A_23225 for nonQES through the profile" (TASK-460); 698c566d 2026-12-04 "A_23225 by default, GS-A_5215 only for QES and no longer selectable" (TASK-495). The root cause was an ambiguous external requirement; it was settled by an "external" question task to gematik's PKI team (TASK-461, "the PKI team's preliminary answer", 2048d38e). Inferred: the agent re-implemented on each new reading; the oscillation stopped only when the question went outside.
Cost: five tasks and ~12 commits for one parameter.
Where it does not apply: the requirement-ID machinery assumes external numbered requirements (gematik afos, RFC sections); it would be thin on a product without them.

### P3 Deferred things vanish
What they do: findings outside the current change become their own task ("Findings along the way", `docs/conventions/backlog.md:29-30`); review follow-ups become tasks (a4d00746, cd5635e0); work waiting on others gets `type: external` (9d2a76fb); archived tasks get a dated reason ("2026-11-22: archived by the maintainer's decision: zero-epa is not for production", archived TASK-362).
Evidence of the problem: 75 task IDs that existed in history exist neither in `backlog/tasks` nor in `backlog/archive` at HEAD (comparison of `git log --name-only` over both paths with `git ls-tree HEAD`). The 2026-11-02 commit said "Archiving keeps IDs and links, so any of it can come back" (17ff72e9); three days later 60fd9cce "Delete the archived tasks", 64 files. Of the 53 design-gap tasks created by PR #63 (TASK-44..96), 30 are Done, 1 archived and 22 are gone. Six files outside `backlog/` still cite 13 task IDs that exist nowhere at HEAD (12 deleted by 60fd9cce; TASK-116, cited in `docs/interop.md:105`, never existed), ten of them as live plans: `docs/interop.md:27-28` "planned (TASK-120)"; `rust/docs/design.md` cites TASK-61, 62, 64, 173; `go/docs/design.md` cites TASK-65, 70, 87, 90 ("to add, TASK-87"); `docs/languages.md` TASK-172. The others are TASK-120.2 and TASK-116 (`docs/interop.md:105`) and TASK-106 (`ReleaseNotes.md:1634`, `go/pep/proxy/docs/at-rest-encryption.md:106`) (`git grep -ohE 'TASK-[0-9]+(\.[0-9]+)?' 2530f9ae -- ':!backlog'` compared with `git ls-tree -r 2530f9ae -- backlog`). Gaps of TASK-394 (pep-proxy and zaddy have no health probes) were, at the maintainer's request, "carried by DRAFT-1" rather than tasks ("the maintainer asked not to create yet (2026-11-22)"); the draft has not changed since 2026-11-22.
Cost: the prune was deliberate attention management (see P11), but it silently reopened the gap rule.
Problem visible: yes, strongly.

### P4 The instructions keep growing
What they do: one rule lives in one document; CLAUDE.md is "a summary with links" ("each rule lives in one document under `docs/`; change that document, not this file … Keep this file a summary with links", CLAUDE.md@2530f9ae, "Documents" bullet); AGENTS.md "states no rules" (AGENTS.md:8-11); module-level CLAUDE.md content moved into READMEs because CLAUDE.md is "a file one tool reads" (be790e19).
Evidence: CLAUDE.md went 103 → 376 → 426 lines on 2026-10-14 (2cc415d1, 0f9e4c3a, 63a0d405) and fell to 60 the next morning (fa52ba67, "The binding rules lived in CLAUDE.md and two language design documents that repeated each other … They move to docs/"); since then 60 → 70 lines in seven weeks. The rules moved, not vanished: `docs/` grew from 1,068 to 1,823 lines, `servers.md` from 224 to 702 lines and 26 to 32 rules.
Cost: CLAUDE.md repeats a count ("Servers are confidential workloads, 32 rules", line 30), so 5 of its 16 commits (069af9e3, 404ea933, 238be669, 62302a95, 249dd5f7) change only that one line, each alongside a new server rule (`git show <c> --numstat -- CLAUDE.md` = +1 -1).
Where it breaks: the always-loaded file stays small, but an agent must read the relevant `docs/` files ("read the documents a change touches before planning it"), which keep growing.

### P5 Cannot tell which part a change belongs to
What they do: AGENTS.md has a task→unit table and one row per unit with layer, dependencies and the document to read next; `just agents-map` fails `just check` when a workspace member has no row or a row names a gone unit (`rust/Justfile:419-431`, `go/Justfile:111-122`). Layer rules are enforced by `just core-deps`, whose error messages cite the decision ("every TI crate and host depends on ti-types … (decision-15)", `rust/Justfile` `core-deps`). Task titles are prefixed by unit ("`ti-pki: …`", `docs/conventions/backlog.md:36-37`); labels name the unit (go 131, rust 54, ti-cli 50, ti-pki 37 …).
Evidence of the problem: TASK-424's description: "the table of the root README misses egress, tipki, oidftest, ti-client, ti-tls and ti-hsm-proxy, rust/README.md names 2 of the crates, and 10 Go modules have no README, so an agent opens every module and README". I checked: the AGENTS.md rows equal `go.work` members (22) and Cargo members (17) at HEAD.
Limit: "The check proves that every unit has a row, not that the row is still true" (`docs/conventions/agents.md:23-27`); truth is re-read at each release (commit 257bac9e "AGENTS.md: go/hsm is released").

### P6 Decisions do not persist
What they do: `backlog decision` files with Context/Decision/Consequences; supersession recorded both ways (decision-7 "Superseded by decision-14"; decision-14 "This supersedes decision-7"); amendments in place with date (decision-26, jwz ADR 0001 "Amended 2026-11-06 … 2026-11-08 … 2026-12-06"); decisions cited from checks and code (9 code/Justfile files cite a `decision-N`); maintainer rulings recorded in task notes by the agent (148 occurrences of "maintainer:" or "Maintainer, <date>" and 31 of "by the maintainer's decision/word" across task files, case-insensitive `grep -oh`).
Evidence of problems: statuses lag: decision-9 is still `proposed` (dated 2026-10-26) although the PR #75 review calls it "the architecture we settled on" and `docs/conventions/agents.md:4-5` cites it as "the reasons"; 7 of 25 decisions are `proposed`. decision-26's title still says "ZETA ASL lives in its own module go/asl" although its own amendment says go/asl is not built. decision-10 (accepted 2026-11-01) makes "stateless Rust helpers" the server boundary; the helper tasks were archived the next day and deleted on 2026-11-05, no helper exists at HEAD. An "Amendment, 2026-11-02" (78d55e9f) moves critical flows to Go-native libraries and leaves "what remains of the helper" to be decided per flow, but the decision keeps its title and `accepted` status and CLAUDE.md:31 repeats "(stateless helpers in the same image)". Reopening shows in decision-26 (decided and reversed twice within one day) and the OCSP flip-flop (P2).
Problem visible: yes.

### P7 The product drifts from the intent
What they do: intent is written as `docs/principles.md` ("Check a plan against them before writing it and the change before calling it done; a change that falls short of one says so and why, or does not land", lines 13-17) plus binding rules; each new rule comes with an audit task against the code ("TASK-320 servers.md rule 28 … TASK-321 the servers checked against it", 5f2d4f57; TASK-394 for rule 31), and external standards get audits with per-requirement status (doc-6, RFC 9700). See the hypothesis section.
Evidence of drift: binding server rules 19 (per-tenant keys) and 21 (tamper-evident audit trail) (`docs/design/servers.md:316, 324`) have no open task (TASK-80 and TASK-79 were deleted on 2026-11-05) and no code (`git grep -iE 'audit trail|crypto-shred|per-tenant' HEAD -- '*.go' '*.rs'` finds nothing). Inferred: acceptable because the servers are prototypes (README), but the rules still say "binding".
The maintainer also steers scope down to stop drift: freezing go/pdp (decision-19, PR #90), "egress: reduced to the essential functionality" (TASK-503, 4,270 → 3,735 lines).

### P8 Documents drift from the code
What they do: generated artefacts checked by tests (traceability tables, stamps, `rust/ti-cli/AGENTS.md` error table checked in `rust/ti-cli/src/error.rs:878-893` and `tests/schema.rs:1417-1421`); `just agents-map`; "A difference between the guide and the binary is a bug" (`docs/conventions/agents.md:42-43`); a single owner per rule; release step 4 reads AGENTS.md rows.
Checks I made: AGENTS.md rows match both workspaces (pass); CLAUDE.md "32 rules" matches `servers.md` (32 numbered rules, pass); TASK-54's claim of `just coverage` (present at `rust/Justfile:1543`, pass). Failures: (1) `docs/conventions/agents.md:31,51-57` says every CLI owns an `AGENTS.md` guide and skills live in `skills/` checked by `just check`; only `rust/ti-cli/AGENTS.md` exists, there is no `skills/` or `.agents/` directory, and the tasks for them (143, 144, 145) were deleted. (2) 13 dangling task IDs in `docs/`, the profiles and two other files (P3). (3) `spec/README.md` makes `CONFORMANCE.md` part of every spec; `spec/pki-path` and `spec/pki-profiles` have none, and no task mentions it. (4) `go/pep/proxy/docs/BACKLOG.md` still exists against "one backlog" (`docs/conventions/backlog.md:3-6`). (5) The doc-6 audit was written once (d7098a98) and still says "gap" in 17 rows although 14 of its gap tasks are Done.
Pattern: mechanically checked links hold; prose claims about future work drift once the backing task is deleted.

### P9 Work is badly sized or handed out
What they do: several tasks per branch with change-scoped checks (TASK-260); tasks created only on main because the CLI numbers by the highest ID it sees (`backlog.md:16-18`); backlog moved to the root because from `rust/docs/backlog` "each task whose newest version was on another branch failed to load and the board exited" (061bf0cc, TASK-146).
Evidence of problems: TASK-260 records that per-task full checks (15–25 minutes in `rust/`) "ran several times, held the shared target directory (mutation runs slowed down, cargo-mutants' baseline timed out)" in the parallel batches of 2026-11-07. ID collisions recurred despite the rule: d5aaae5b 2026-12-02 "the egress review findings renumbered TASK-466 to TASK-469; 460 to 463 were taken". Task numbering also shows a missing decision-8 (never in history).
Cost: per-branch checks shift failures to merge time.

### P10 Cannot trust the output
What they do: a dense local gate (`rust/Justfile:415`: fmt, clippy, doc, test, wasm32, unsafe-free, core-deps, nonprod-absent, deny, vet, machete, agents-map …; `go/Justfile:109`: lint, golangci, vuln, test-race, api-lint, agents-map); "Never weaken a lint, a check or a proof to get a change through" (CLAUDE.md "Checks"); dependency additions need the maintainer, "with the reason, the transitive cost, the alternatives, whether it contains `unsafe`" (CLAUDE.md "Dependencies"; approvals recorded, d1483c26); mutation gate before releases; model review passes ("Fable 5.2 review"); tests that "could not fail made to" (fa59a6cb); checks guarded against being blind ("repeats with the feature on so the check cannot pass vacuously", `rust/Justfile` `nonprod-absent`).
What the human reads: see the section below. Where it breaks: no CI, so every gate depends on the agent running it and reporting truthfully ("Full just check passed in rust/ and go/ on the branch before the merge", TASK-424 summary) — the repository holds no independent record of check runs. TASK-502 AC7 stayed open because the fuzz tool was not installed, which shows the honesty mechanism working.

### P11 Overwhelm over time
What they do: aggressive pruning plus a rule against speculative tasks: "A task exists because someone will do it. Speculative work … does not get a task" (`backlog.md:22-23`, added 17ff72e9 2026-11-02); periodic "review of the open tasks" (60fd9cce); freezing whole modules (decision-19); "Go consolidation: fewer modules and dependencies" (PR #86); `external` type to keep waiting items out of the startable set. Result: To Do went 106 → 53 → 15 within 2026-11-01..06 and has stayed between 10 and 47 since (dated `git grep` counts above).
Cost: the pruning deleted gap tasks that other documents and rules depend on (P3, P8). Two rules now pull against each other: "Every gap against the rules … is a task" (`backlog.md:27-28`) and "A task exists because someone will do it".
Inferred: the human's attention is spent on decisions recorded as one-line maintainer notes; the agent writes everything else.

### P12 Document sprawl
What they do: one owner per rule (`docs/README.md:43-48`); a single map (AGENTS.md); gap lists removed from documents ("Gaps are backlog tasks, not lists in these documents"); a tool's agent text lives only in its guide (PR #75 review).
Evidence: 633 Markdown files, 502 of them in `backlog/` (tasks are the sprawl, by design). Outside the backlog, 126 Markdown files; older formats linger: three superpowers plan files (1,466 lines), `go/pep/proxy/docs/BACKLOG.md`, `go/docs/backlog/launchpad.md` (261-line design note under a "backlog" folder). Markdown added outside `backlog/` per month: 27 (2026-06), 20 (09), 60 (10), 36 (11), 6 (12) (`git log --diff-filter=A -- '*.md'`).

### Other: Unattributed model work and an external contributor's dead end
The no-attribution policy (`git-and-releases.md:27-28`) hides which commits were model-written, so the history cannot be split by author type; only incidental notes (worktree names, "Fable 5.2") reveal it. Separately, the contributor path assumes the maintainer creates tasks (CONTRIBUTING.md "the maintainer creates the task"); PR #75's promised tasks were deleted, leaving the PR open for six weeks.

No evidence found for: none of P1–P12 lacked evidence.

## Intent and status: the hypothesis

The repository does what the hypothesis describes, at three levels, and shows where it degrades.

1. Rules → gaps → tasks (the main mechanism). Principles and binding rules are written in `docs/`; "the documents state rules only, and a place where the code falls short is a task" (`docs/conventions/backlog.md:27-28`; `docs/principles.md:52-53`; `docs/README.md:47-48`). History: on 2026-10-14 the gaps were first kept as lists inside the design documents ("Gaps the code still has against these are listed in `rust/docs/design.md` and `go/docs/design.md` … a new gap is recorded there", CLAUDE.md@63a0d405:40-42). The same evening PR #63 "Add the design gaps to the backlog" turned them into 53 tasks (TASK-44 to TASK-96) "each with labels, a reference to the document it comes from, a description and acceptance criteria" (https://github.com/gematik/zero-lab/pull/63); the next morning fa52ba67 made "gaps are backlog tasks, not lists" the rule. Outcome by HEAD: 30 Done (some "closed without change"), 1 archived, 22 deleted.
2. New rule → audit task → per-component findings. Each new server rule is paired with an audit task (rule 28 with TASK-321; rule 31 with TASK-394). TASK-394's notes are a checklist per service ("zero-pep-proxy: no health endpoint and no admin listener at all …; hsm-proxy: startup, readiness and liveness as exec probes"), with criteria "Each gap is fixed or has a task of its own". External standards get a full requirement matrix: doc-6 audits RFC 9700 per component with "Statuses: met, gap (new task proposed below, or an existing task named), n/a (with the reason)" and code evidence per row (55 met, 17 gap rows); its gaps became TASK-364..372 and others, of which 14 are Done and 3 archived with reasons.
3. Requirement IDs → code → tests, regenerated. Traceability tables list every cited requirement with the code that cites it and the tests named after it, and fail when stale. They show where things stand without running anything: e.g. `rust/ti-pki/docs/traceability.md` 145 references, 44 without a test; across the ti crates 126 references have no test (awk over the tables' last column). The rule says such a requirement "is a gap, a backlog task until it has one" (`docs/design/testing.md:55-56`); only jwz got such a task (TASK-51, done, 0 untested left); no open task covers the 126.

How well it worked: the rule→task step is reliable and cheap for an agent (53 tasks in one PR; audits produce checklists in task notes). The weak step is keeping the checklist true: audits are point-in-time (doc-6 never updated), the prune of 2026-11-02/05 deleted gap tasks while the rules and the documents that cite them stayed, and the generated tables show gaps that no task tracks. The status that is mechanically regenerated (traceability, AGENTS.md completeness) stays true; the status that depends on a task existing does not.

## Instruction files in detail

| File | Date | Commit | Lines | Words | Event |
|---|---|---|---|---|---|
| `CLAUDE.md` | 2026-10-14 | 2cc415d1 | 103 | 962 | "Add design criteria and dependency policy" |
| | 2026-10-14 | 0f9e4c3a | 376 | 3,916 | "Add Go design, private-key and server rules" |
| | 2026-10-14 | 63a0d405 | 426 | 4,433 | "Require tests to name their requirement" |
| | 2026-10-15 | fa52ba67 | 60 | 484 | rules moved to `docs/`; CLAUDE.md "a summary with links plus what applies to agents" |
| | 2026-10-26 | 061bf0cc, a6bef895 | 60–61 | 486–489 | backlog path; text-for-agents link |
| | 2026-11-05 | cfb35c54 | 63 | 518 | TRACE_BLESS instruction |
| | 2026-11-07 | 159edcec | 65 | 542 | several tasks per branch, `check-changed` |
| | 2026-11-25 | 7a9bd3ec | 70 | 587 | points to AGENTS.md; "Map" bullet |
| | 2026-12-06 | 249dd5f7 | 70 | 587 | rule count 31 → 32 |
| `AGENTS.md` (root) | 2026-11-25 | 7a9bd3ec | 122 | 1,616 | created as the map (TASK-424) |
| | 2026-12-06 | 03f40218 | 128 | 2,006 | rows added as units appear |
| `go/brainpool/CLAUDE.md` | 2026-10-13 | 7d20e935 | 29 | 345 | "agent notes on layout and house rules" |
| | 2026-10-15 | be790e19 | 5 | 25 | moved into README; pointer only |
| `rust/ti-cli/AGENTS.md` (product guide) | 2026-09-27 | 2b87492d | 81 | — | `ti agent` command added |
| | 2026-10-11 | 9246e55b | 381 | — | |
| | 2026-11-01 | 161d2823 | 447 | — | |
| | 2026-12-04 | 698c566d | 658 | — | 72 commits total |

Structure and layering. CLAUDE.md: a one-paragraph stance ("correctness and security before convenience"), the 11 criteria each with a link, a conventions line, and seven "For agents" bullets (Dependencies, Checks, Tests, OpenAPI contracts, Backlog, Documents, Map, Sources). AGENTS.md: map only ("This file is the map. Find the unit here, then read only the document its row names", line 8). `docs/`: the rules, one topic per file. Language profiles map rules to Rust/Go. Per-tool guide (`rust/ti-cli/AGENTS.md`) for agents that use the tool, embedded in the binary. Skills: designed (decision-9) but not built.

How it is kept small: by rule ("change that document, not this file"), by a mechanical completeness check for the map, and by moving per-module agent notes into READMEs "readable by anyone" (be790e19). What was moved out: all design rules (keys, servers, testing, dependencies) and the gap lists (fa52ba67). What grew instead: `docs/` (+755 lines in seven weeks) and the product guide (81 → 658 lines). CLAUDE.md also references one skill outside the repo ("load the `gematik-openapi-lint` skill if it is installed").

## What the human reads and what is trusted

- The human decides; the agent writes the record. 211 task files cite the maintainer; typical forms: "Maintainer, 2026-12-05: CBOR through our own strict decoder, no crate", "archived by the maintainer's decision", "Decided by the maintainer on 2026-11-24" (TASK-424). Inferred: the maintainer reads task descriptions, the decision options the agent lays out, and short summaries, and answers in a sentence.
- Explicit human gates: new dependencies and `unsafe` exceptions (CLAUDE.md "Dependencies"; d1483c26 "keccak and sponge-cursor approved"); what goes in the backlog and what is archived; decisions; scope (freeze, reduce).
- Trusted without human reading: code diffs (PRs self-merged in seconds; local merges after 2026-11-19), check results reported by the agent (no CI), and model reviews ("Fable 5.2 review"). Trust is placed instead in gates that are hard to game: requirement-named tests, generated tables that fail when stale, proof stamps, mutation gates, checks that prove they are not blind.
- External code review only happened once, on the external PR #75, where the maintainer wrote a long, structured review.
- Author says (README.md:92, gematik's standard disclaimer): "Parts of this software and - in isolated cases - content such as text or images may have been developed using the support of AI tools. They are subject to the same reviews, tests, and security checks as any other contribution." The repository backs the "tests and security checks" part (local gates); it does not show code review of the maintainer's own changes, and the volume signals above suggest more than "parts" (Inferred).

## How practices changed over time

- 2024-02 → 2026-02: small, human-style commits; no management files.
- 2026-06-27/28: superpowers-style design specs and plans for subagents ("REQUIRED SUB-SKILL: superpowers:subagent-driven-development"); conventional commits with stage IDs ("S4", "S5 R1"); `go/pep/proxy/docs/BACKLOG.md` (a9f25fa9).
- 2026-09: Rust port; `rust/ti-cli/AGENTS.md` and `ti agent` (2026-09-27); per-crate CHANGELOGs replaced by one release-notes file (b8cbe901 2026-09-27).
- 2026-10-09: Backlog.md adopted under `rust/docs/backlog`, "moved out of personal notes: 13 tasks … and 4 decisions" (3a056ceb); jwz ADR 0001 and traceability (f2ac2df3 2026-10-10).
- 2026-10-13: `go/brainpool/CLAUDE.md` agent notes (7d20e935).
- 2026-10-14: CLAUDE.md created and grown to 426 lines in one day; gaps listed in design docs; PR #63 turns gaps into 53 tasks.
- 2026-10-15: rules split into `docs/`; CLAUDE.md to 60 lines; gap lists banned from docs; commit style rule "without a type prefix" and "no tool or assistant attribution" (fa52ba67 created `git-and-releases.md`).
- 2026-10-26: backlog moved to repo root, task changes on main (061bf0cc); text-for-agents convention and decision-9 (a6bef895, 93c12c15); PR #75 reviewed.
- 2026-11-02: "Reduce the backlog to essential tasks"; rule "A task exists because someone will do it" (17ff72e9).
- 2026-11-05: archived tasks deleted (60fd9cce); traceability tables for all ti crates (cfb35c54).
- 2026-11-07: several tasks per branch, `check-changed` (159edcec); parallel "batch" branches.
- 2026-11-17: first standards audit as a backlog doc (doc-6, d7098a98).
- 2026-11-19: last PR-based merges of the maintainer's work (#97, #98); local merges from then on.
- 2026-11-22: `external` task type (9d2a76fb); DRAFT-1 as a parking place for agreed-but-unwritten rules.
- 2026-11-25: root AGENTS.md map with `just agents-map` (7a9bd3ec).
- 2026-12-02: task ID collision again (d5aaae5b).

## Tried and abandoned

- Superpowers plan files with checkbox steps. Introduced 2026-06-27 (eca60b7c, 6fab154c), last new one 2026-06-28 (0d0003f2). Replaced by Backlog.md tasks with plans and notes inside the task (2026-10-09). Reason not stated; Inferred: checkboxes were never ticked (82 open, 0 done) and per-plan files did not give a cross-project view. The format survives in two task bodies (TASK-166 line 41, TASK-208 line 57 "For agentic workers: use superpowers:…") but not after 2026-11-03.
- Module-local backlog (`go/pep/proxy/docs/BACKLOG.md`, 2026-06-28). Superseded by the single backlog; file not removed.
- Backlog under `rust/docs/backlog` (2026-10-09 → 2026-10-26). Dropped because the CLI failed to load tasks from other branches and "the board exited" (061bf0cc).
- Gap lists inside design documents (2026-10-14 → 2026-10-15). Replaced by gap tasks (PR #63, fa52ba67): "kept gap lists the backlog now holds".
- A large CLAUDE.md holding the rules (426 lines, 2026-10-14). Replaced next day by `docs/` plus a 60-line summary.
- Per-module CLAUDE.md (`go/brainpool`, 2026-10-13 → 10-15). Replaced by README "Development" sections: "a file one tool reads … readable by anyone" (be790e19).
- Archive as a reversible holding area. 2026-11-02: "Archiving keeps IDs and links, so any of it can come back"; 2026-11-05: archive deleted (60fd9cce). The archive was then used again from 2026-11-07 and now holds 39 tasks.
- One branch per task with full checks per task (until 2026-11-07). Replaced by several tasks per branch and change-scoped checks (TASK-260) because full checks collided between parallel batches.
- Pull requests as the merge path for the maintainer's own work (PRs #1–#100, until 2026-11-19/12-02). Replaced by local merges with task IDs in the merge subject; the written rule still requires PRs. No stated reason; Inferred: PRs were self-merged in seconds and added no review.
- Agent skills (TASK-141/143/144/145, decision-9). Designed 2026-10-26, archived 2026-11-02 as "skills and small leftovers", deleted 2026-11-05; the convention text remains.
- Stateless Rust helpers for Go servers (decision-10 accepted 2026-11-01; TASK-120 family archived 2026-11-02, deleted 2026-11-05). Go got its own trust code instead (PR #79 "go/tipki: native TI trust path, held to ti-pki", 2026-11-02). decision-10 got an amendment the same day (78d55e9f, "critical flows use the smallest possible Go-native libraries") but keeps its title and status; `docs/interop.md` and CLAUDE.md:31 still describe the helpers.

## Claims versus evidence

- "`just check` fails when one is missing" (AGENTS.md:19): backed (`agents-map` in both `check` recipes; rows equal members at HEAD).
- "A difference between the guide and the binary is a bug" / error table test (PR #75 review): backed (`rust/ti-cli/src/error.rs:878-893`).
- "Every CLI owns one guide" and skills checked by `just check` (`docs/conventions/agents.md:31, 51-57`): not backed; only one guide exists; no skills; tasks deleted.
- "Every gap against the rules … is a task" (`backlog.md:27`) and "a requirement … without a test is a gap, a backlog task" (`testing.md:55-56`): partly backed; 126 untested references and rules 19/21 have no task.
- "Changes reach `main` only through a pull request … nobody merges their own" (`git-and-releases.md:13-15`): contradicted; 95 self-merged PRs, then 78 local merges since 2026-11-20.
- "Archiving keeps IDs and links, so any of it can come back" (17ff72e9): contradicted three days later (60fd9cce), though git history keeps the files.
- "Use the CLI rather than editing task files by hand": cannot be verified from files; the uniform frontmatter is consistent with it.
- Labels "in the spelling existing tasks use" (`backlog.md:42-44`): partly; both `tests` (18) and `testing` (18), `deps` (20) and `dependencies` (8) occur.
- Author says (README.md:92) AI used for "parts" and "in isolated cases" for text: the repository backs AI use but suggests a far larger share (Inferred).
- Scouting note ("each gap between the rules and the code becomes a task"): verified as the stated rule and as practice in October–November; whether gap tasks "stay true over time": mostly not for deleted ones (13 dangling references; 22 of 53 deleted).

## Costs, limits, and what does not transfer

- Costs: about a quarter of all commits are backlog bookkeeping (491/2,083); the maintainer must answer a steady stream of small decisions; documents that cite task IDs rot when tasks are pruned; Done tasks are not uniformly complete.
- Suits: a security-critical library family with external numbered requirements (gematik afos, RFC sections, spec rule IDs) that make requirement-named tests and traceability tables meaningful; one decisive owner who wants to steer by rulings rather than by reading diffs; a project where local checks can be made strong (formal stamps, mutation gates, dependency audits).
- Does not transfer well: products without numbered requirements (the traceability machinery has nothing to key on); teams that need an independent record of checks (no CI here); contributors outside the owner's loop (PR #75); long horizons — the system is two months old and already shows the tension between "every gap is a task" and "a task exists because someone will do it".
- The Backlog.md CLI shapes the process: branch-blind numbering forces "tasks only on main"; task files on branches become invisible (`check_active_branches: false`).

## Notable excerpts

- CLAUDE.md@2530f9ae ("For agents", Backlog): "A gap against the rules or a finding outside the current change becomes its own task, not a list in a document or a wider change. Use the CLI rather than editing task files by hand."
- CLAUDE.md@2530f9ae ("For agents", Documents): "each rule lives in one document under `docs/`; change that document, not this file. Profiles map rules to their language and do not restate them. Keep this file a summary with links."
- AGENTS.md@2530f9ae:8-9: "This file is the map. Find the unit here, then read only the document its row names; there is no need to open every module or README. It states no rules"
- docs/conventions/backlog.md@2530f9ae:22-23: "A task exists because someone will do it. Speculative work (a client nobody has asked for, a backend that might be useful) does not get a task; it is written down when it becomes real."
- docs/conventions/agents.md@2530f9ae:23-25: "The check proves that every unit has a row, not that the row is still true. A release reads the rows of the units it ships"
- fa52ba67 (2026-10-15): "The binding rules lived in CLAUDE.md and two language design documents that repeated each other … and kept gap lists the backlog now holds. They move to docs/"
- 17ff72e9 (2026-11-02): "Archive what is speculative or superseded … Archiving keeps IDs and links, so any of it can come back."
- PR #75 review (2026-10-26): "A copy drifts, and this one already had: `output_exists` exits 2, not 5; `key_unsupported` exits 4"
- TASK-502 notes: "2026-12-05, maintainer: AC1 (interop against libasl's server and the zeta-authserver) waived; live interop will be tested differently."
- TASK-504 description: "Mutation checks during TASK-503 showed no test fails when one of these is removed: the CRL signature check …"
- `go/pdp/docs/pep-alignment-plan.md` (2026-06-27): "> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Rules in `docs/`, one owner per rule; CLAUDE.md a linked summary | P4, P8, P12 | 2026-10-15 | In use | fa52ba67; `docs/README.md:43-48` |
| Every gap against the rules becomes a backlog task | P3, P7, P1 | 2026-10-14/15 | Changed: weakened by pruning | PR #63; `backlog.md:27-28` |
| Audit task per new rule; standards audit matrix (met/gap/n-a + evidence) | P7, P1 | 2026-11-14 (rule 28), 2026-11-17 (doc-6) | In use; audits are snapshots | 5f2d4f57; d7098a98; TASK-394 |
| Backlog.md tasks with AC, notes, final summary; work starts from a task | P1, P9, P11 | 2026-10-09 | In use | 3a056ceb; `backlog.md` |
| Tasks created only on main; backlog at repo root | P9 | 2026-10-26 | In use; collisions still happen | 061bf0cc; d5aaae5b |
| "A task exists because someone will do it"; periodic backlog review and pruning | P11, P3 | 2026-11-02 | In use | 17ff72e9; 60fd9cce |
| Archive with dated reason | P3, P6 | 2026-11-02 (deleted 11-05, restarted 11-07) | In use | 2cef5bed; archived TASK-362 |
| `external` task type for work waiting on others | P3, P11 | 2026-11-22 | In use (2 tasks) | 9d2a76fb |
| Decisions in `backlog/decisions` with supersession links and amendments | P6 | 2026-10-09 | In use; statuses lag | decision-7/14/26 |
| Maintainer rulings recorded verbatim in task notes | P6, P10, P11 | 2026-10 | In use (148 dated or labelled notes) | TASK-502, TASK-394 |
| Root AGENTS.md map with completeness check (`just agents-map`), reread at release | P5, P8, P12 | 2026-11-25 | In use | 7a9bd3ec; `rust/Justfile:419-431` |
| Layer rules as dependency-tree checks citing decisions | P5, P6 | 2026-10/11 | In use | `rust/Justfile` `core-deps` |
| Requirement-named tests and generated traceability tables | P1, P2, P8 | 2026-10-10 (jwz), 2026-11-05 (ti crates) | In use; untested rows not tasked | f2ac2df3; cfb35c54 |
| Proof stamps over input hashes | P2, P8 | 2026-10 | In use | `rust/jwz/verification/stamps/` |
| Mutation gate before release; "tests for checks no test caught" passes | P2, P10 | 2026-10/11 | In use | `testing.md:103`; TASK-504 |
| Tool guide embedded in the binary, tested against it; no copies in skills | P8, P4 | 2026-09-27 / 2026-10-26 | In use | `rust/ti-cli/src/error.rs:878-893`; PR #75 |
| Skills as entry points generated from the guide | P8, P4 | 2026-10-26 (designed) | Abandoned (tasks deleted; doc remains) | decision-9; 60fd9cce |
| Dependency and `unsafe` additions need the maintainer | P10 | 2026-10-14 | In use | CLAUDE.md; d1483c26 |
| Several tasks per branch; change-scoped checks; full check once per merge | P9 | 2026-11-07 | In use | 159edcec; TASK-260 |
| Model review pass and follow-up tasks from review | P10, P3 | 2026-11 | In use | TASK-503; a4d00746 |
| No tool attribution in commits | Other | 2026-10-15 | In use | `git-and-releases.md:27-28` |
| PRs for all changes, maintainer merges | P10 | written 2026-10-15 | Abandoned in practice after 2026-11-19 | PR list; `git log --first-parent --merges` |
| Superpowers plan files with checkbox steps | P9, P1 | 2026-06-27 | Abandoned | eca60b7c; 6fab154c |
| Gap lists inside design docs | P3 | 2026-10-14 | Abandoned next day | CLAUDE.md@63a0d405:40-42; fa52ba67 |
| Large CLAUDE.md with all rules; per-module CLAUDE.md | P4 | 2026-10-13/14 | Abandoned | 63a0d405; be790e19 |
| Draft as a parking place for agreed rules and their gaps | P3, P7 | 2026-11-20 | In use, stale | DRAFT-1; TASK-394 |

## Open questions and thin evidence

- Model authorship is inferred, not attributed: no trailers by policy; the evidence is indirect (superpowers headers, `worktree-agent-` branch names, "Fable 5.2", third-person maintainer notes, throughput). The split between human-typed and model-typed code cannot be measured.
- Whether `just check` actually ran before merges cannot be verified (no CI, no logs); only the agent's summaries say so.
- The managed era is two months long; whether the To Do list stays near 10 and whether the 126 untested requirements and the unbuilt server rules get tasks later is unknown.
- I did not read all 431 tasks; tallies come from frontmatter and `grep`. Counts of "Done with unticked criteria" (21) and "Done without summary" (29) include tasks closed as not continued, which may be intentional.
- "Fable 5.2" appears twice; I take it to be a model, but the repository never says what it is.
- The sibling repositories named in tasks (zeta-pdp-go, zeta-authserver-go, zero-lab-k8s, zeta-pep-proxy-go) are not public under `gematik/` (`gh-axi api repos/gematik/<name>` → 404), so cross-repository practice could not be checked.
- TASK-116 is cited in `docs/interop.md:105` but no file with that ID appears anywhere in history.
