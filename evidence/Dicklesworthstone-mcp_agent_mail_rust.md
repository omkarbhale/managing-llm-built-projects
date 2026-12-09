# Dicklesworthstone/mcp_agent_mail_rust

A Rust rewrite, built almost entirely by coding agents, of "MCP Agent Mail": an MCP server plus `am` CLI/TUI that gives coding agents identities, inboxes, threads, advisory file reservations and build slots, backed by a Git archive and a SQLite (FrankenSQLite) index.

## Studied

- URL: https://github.com/Dicklesworthstone/mcp_agent_mail_rust
- HEAD studied: `5ba7865e268c9cde29a5659b0c85c564a34d476e` (2026-12-08 23:37 -0500, "docs(db): mark roster count SQL as code for strict linting (#422)").
- Clone: full clone (repo size 195,711 KB per `gh-axi api repos/... --jq .size`), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Dicklesworthstone-mcp_agent_mail_rust`.
- Date of study: 2026-12-09.
- Sources: whole git history (6,884 commits); every root-level management file and its history; `AGENTS.md` across all 87 commits that touched it; `.beads/issues.jsonl` (2,919 records) analysed with jq; `docs/INDEX.md`, `docs/planning/BRIDGE_PLAN_2026-09-01.md` (read the Dec 7 section in full, heading index of the rest), `docs/VERIFICATION_COVERAGE_LEDGER.md`, `docs/SPEC-bug-intake-policy.md`, `docs/RELEASE_CHECKLIST.md`, `docs/ROLLOUT_PLAYBOOK.md`, ADR-001..003, reality-check 2026-04-18 files, `tests/docs_drift_ci.rs` and `crates/mcp-agent-mail-conformance/tests/doc_consistency.rs`.
- GitHub: bulk list of 200 most recent issues (of 389 total; 21 open per search API) and the 27 oldest; all 36 PRs listed; 9 labels; Actions workflow states and last 100 runs on `main`. Read in full or near-full: issues #407, #418, #406, #349, #203 (header), PRs #408, #141 (with owner comment). Sampling: most recent (Nov–Dec 2026), oldest (Feb–Mar 2026), plus those cited by commits or beads.
- Python original (Dicklesworthstone/mcp_agent_mail): metadata, root listing, `docs/planning` and `docs/adr` listings, last 8 commits, via API only (not cloned).

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 3,975 tracked files; 1,390,031 lines of `*.rs`; 175 `*.md` files with 67,901 lines; 14 crates (12 workspace members) | `git ls-files \| wc -l`; `git ls-files -z -- '*.rs' \| xargs -0 cat \| wc -l`; `Cargo.toml` members |
| Long-lived | First commit 2026-02-05 (`213eac77`, "Initial commit: Rust port of mcp_agent_mail (work in progress)"), last 2026-12-08; active every month Feb–Dec 2026 (Feb 1110, Mar 634, Apr 514, May 475, Jun 279, Jul 136, Aug 879, Sep 867, Oct 952, Nov 926, Dec 112) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Mostly model-written | 3,582 of 6,884 commits (52%) carry a `Co-Authored-By:` trailer (Claude Opus 4.5/4.6/4.7/4.8/5/5.5, Claude Fable 5/5.1, Grok, Codex GPT-5, Sonnet 4.6); 58 `Claude-Session:` trailers; 7 commits authored "Claude", 4 "Codex". Trailer share by month: Feb 94%, Mar 95%, Apr 56%, May 53%, Jun 90%, Jul 79%, Aug 33%, Sep 25%, Oct 46%, Nov 3%, Dec 24%. Untrailered November commits are still agent prose: they name Agent Mail agent identities (EmeraldEagle, MossyTern) and agent-style evidence receipts (e.g. `c459a10d`, `5fa4bd48`). `AGENTS.md` itself says "potentially dozen of other agents working on the project at the same time" (AGENTS.md@5ba7865e near the end) | `git log --format=%B \| grep -iE '^co-authored-by:'`; awk per-month count. Absence of trailers is not proof of human authorship |
| One person or tiny team | All human author identities are the owner: Dicklesworthstone 4,750; Jeff Emanuel (noreply) 992; Jeff Emanuel 753; Jeffrey Emanuel 302+72+1+1; bots/agents: Claude 7, Codex 4, mcp-agent 2. README: "I do not accept outside contributions" (README.md@5ba7865e:2600). All 29 external PRs closed unmerged | `git shortlog -sne HEAD`; `gh-axi pr list` |

Verdict: qualifies on all four criteria (large, ~10 months, majority agent-written by trailers and evidently more by prose, one owner). Scout numbers verified: 52% trailered matches; scout's "10 months" matches; scout's author split (6,797 / 72) differs only in how identities are grouped.

## What the project is

- Purpose (AGENTS.md@5ba7865e:532-536): "a mail-like coordination layer for coding agents, providing an MCP server with 47 tools and 25 resources, Git-backed archive, SQLite indexing, and an interactive TUI operations console"; identities, inbox/outbox, searchable threads, advisory file reservations (leases), build slots.
- It is a port of the Python FastMCP original `Dicklesworthstone/mcp_agent_mail` (created 2025-10-23 per API). The initial Rust commit already contained 15,237 lines of Rust in 32 files, 41 beads and a `legacy_python_mcp_agent_mail_code` submodule pointer (`git ls-tree -r 213eac77`), so porting started before the repository existed.
- Layers (AGENTS.md@5ba7865e:547-592): `core` (config, models, errors, metrics) → `db` (SQLite schema/queries/pool/cache, Search V3) and `storage` (Git archive, commit coalescer) → `tools` (47 MCP tools) → `server` (HTTP/MCP runtime, dispatch, TUI, web UI, "ATC" learning loop) → binaries `mcp-agent-mail` (MCP) and `am` (CLI). Side crates: `guard` (pre-commit), `share` (export/crypto), `search-core`, `conformance`, `test-helpers`, excluded `dashboard-wasm`, `experimental/mcp-agent-mail-wasm`.
- Hard dependency choices set by the owner (PLAN_TO_PORT_MCP_AGENT_MAIL_TO_RUST.md@5ba7865e "Non-Negotiable Dependencies"): own crates fastmcp_rust, sqlmodel_rust, asupersync ("no tokio"), frankentui, beads_rust.
- Released as v0.2.x then v0.3.x; latest v0.3.41 on 2026-11-21 (CHANGELOG.md@5ba7865e:40); 96 tags. Real external users file detailed issues (389 issues, e.g. 12k-agent mailboxes in #382).

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instructions | `AGENTS.md` | Only in-repo instruction file: rules, toolchain, testing, doctor, product reference, beads/bv/UBS/RCH/cass tool docs | 1,420 lines, 74,768 bytes | 2026-02-05 `213eac77` | 2026-12-03 `d80f98d5` | Agents (trailered) + owner | Yes (87 commits) |
| Suite-wide rules (external) | `/data/projects/AGENTS.md` (not in repo) | "Named Reward-Hacking Patterns", "Work-Graph Discipline" referenced by RULE 0.5 | unknown | referenced since 2026-09-22 `201ccb93` | — | owner | Not verifiable |
| Issue tracker | `.beads/issues.jsonl` (+ `beads.base.jsonl` identical copy, `config.yaml`, `metadata.json`) | `br` (beads_rust) work graph: 2,919 records | 11.4 MB | 2026-02-05 | 2026-12-07 `9295184d` | Agents via `br` (`created_by`: "ubuntu" 2,405, "jemanuel" 141, codex 69, agent names) | Yes (1,771 commits touch it) |
| Feature-parity ledger | `FEATURE_PARITY.md` (+ drifted copy `docs/planning/FEATURE_PARITY.md`) | Python→Rust parity: feature, status, evidence path | 150 lines, 98 status rows | 2026-02-05 | 2026-08-23 `819ed5e0` | Agents | Effectively frozen since 2026-02-09 |
| Port plan | `PLAN_TO_PORT_MCP_AGENT_MAIL_TO_RUST.md` (+ copy) | Phases, deliverables, non-negotiables | 224 lines | 2026-02-05 | 2026-05-20 | Agents | Historical (banner 2026-04-18) |
| Legacy spec | `EXISTING_MCP_AGENT_MAIL_STRUCTURE.md` (+ copy) | Full extraction of the Python implementation | 2,683 lines | 2026-02-05 | 2026-09-02 | Agents | Rarely |
| Architecture | `PROPOSED_ARCHITECTURE.md`, `SYNC_STRATEGY.md` (+ identical copies) | Crate design; DB/archive consistency contract | 337, 179 lines | 2026-02-05 | 2026-05-20 | Agents | No |
| Granular checklist / session log | `TODO.md` (+ 176-line copy in `docs/planning/`) | Originally the port checklist (120 `[x]`, 0 `[ ]`); since Nov 14 a running qualification log | 1,481 lines | 2026-02-05 | 2026-11-25 `bab4c1fe` | Agents (MossyTern et al.) | Sporadically, as a log |
| Transition plan + TODO | `AGENT_MAIL_RUST_VERSION_REPO_TRANSITION_PLAN.md`, `TODO_AGENT_MAIL_RUST_TRANSITION_EXECUTION.md` (+ copies) | Python-repo cutover; 117 `[x]`, 0 `[ ]` | 324, 213 lines | 2026-02-17 `4a998b38` | 2026-11-21 / 2026-05-20 | Agents | Plan banner updated; TODO frozen |
| Feature TODO | `TODO_ATC_ALIEN_UPGRADES.md` (+ copy) | ATC math upgrades: 9 `[x]`, 2 `[ ]` | 38 lines | 2026-03-18 | 2026-05-20 | Agents | No |
| Beads task specs | `beads_import.md`, `beads_test_coverage.md` (+ copies) | Text sources for bulk bead creation | 54, 67 lines | 2026-02-09 | 2026-05-20 | Agents | No |
| Vision | `VISION.md` and `docs/VISION.md` (drifted pair) | Product direction | 212 / 263 lines | 2026-02-14 `17d9d89e` | 2026-11-21 / 2026-10-27 | Agents | Both, inconsistently |
| Recovery runbook | `RECOVERY_RUNBOOK.md` and `docs/RECOVERY_RUNBOOK.md` (drifted pair) | Broken-mailbox recovery procedures | 201 / 403 lines | 2026-02-05 | 2026-11-01 / 2026-12-06 | Agents | Both, inconsistently |
| Dependency log | `UPGRADE_LOG.md` (+ 114-line copy) | Dated dependency moves, held upgrades with reasons | 1,134 lines | 2026-02-18 | 2026-11-22 | Agents | Yes |
| Reality-check / bridge plan | `docs/planning/BRIDGE_PLAN_2026-09-01.md` | Repeated "reality check" of product vs vision; vision checklists; bridge to beads; daily agent review logs | 16,403 lines | 2026-09-01 `34a338de` | 2026-12-07 `83931156` | Agents (EmeraldEagle etc.) | Yes (268 commits) |
| Earlier reality check | `docs/reality-check_2026-04-18_findings.md`, `_diff.md` | Epilogue: five gap epics vs README/AGENTS vision | 123 + 39 lines | 2026-04-18 `a40c5110` | same | Agents | Snapshot |
| Doc index | `docs/INDEX.md` | Navigation map; declares `docs/planning/` historical | 144 lines | 2026-06-03 `c95cd1c8` | 2026-11-21 | Agents | Yes |
| ADRs | `docs/ADR-001..003` | Dual-mode, single binary, Search V3 | 159/90/239 lines | 2026-02-08..12 | 2026-04-18..05-10 | Agents (author field names agent: "WildGate (claude-code/opus-4.6)", "RedHarbor (codex/gpt-5)") | No new ADR since Feb |
| Specs / contracts | `docs/SPEC-*.md` (25 files) | Behaviour contracts, parity matrices, bug-intake policy, threat model | — | mostly Feb–Apr 2026 | various | Agents | Partly |
| Realism policy | `docs/VERIFICATION_COVERAGE_LEDGER.md` | R0–R3 realism tiers; what evidence may close a bead | 474 lines | 2026-03-18 | 2026-09-15 | Agents | Referenced from AGENTS.md |
| Release process | `docs/RELEASE_CHECKLIST.md`, `ROLLOUT_PLAYBOOK.md`, `RELEASE_READINESS_TEMPLATE.md`, `RELEASE_TRAIN_PLAN.md` | DSR/RCH manual release, "Do not enable or dispatch GitHub Actions" | — | Feb 2026 | 2026-11-16 | Agents | Yes |
| Changelog | `CHANGELOG.md` | Per-release notes with commit shas | 5,690 lines, 52 `##` sections | 2026-03-21 | 2026-11-29 | Agents | Yes (174 commits) |
| README | `README.md` | Product doc + "About Contributions" policy | 2,606 lines (1,113 in Feb → 2,606) | 2026-02-05 | 2026-12-08 | Agents | Yes (200 commits) |
| Doc-drift tests | `tests/docs_drift_ci.rs` (1,758 lines), `crates/mcp-agent-mail-conformance/tests/doc_consistency.rs` (634 lines) | Fail when README/AGENTS counts (tools, resources, screens, robot subcommands, doctor verbs, themes) differ from live inventory; reject stale phrases | — | 2026-04-18 `89eee42d` | 2026-11-18 | Agents | Yes |
| Python conformance fixtures | `crates/mcp-agent-mail-conformance/tests/conformance/fixtures/python_reference.json` + generator | Oracle: Python outputs replayed against Rust | 30 commits | Feb 2026 | 2026-09-25 | Agents | Slowing |
| CI workflows | `.github/workflows/*.yml` (28 files incl. `ci.yml` 1,484 lines, one per qualified GH issue such as `issue407-native.yml`) | Gates | — | 2026-02-08.. | 2026-11-24 | Agents | Main CI, dist, docker, perf, audit workflows are `disabled_manually` on GitHub (Actions API) |
| Session notes archive | `docs/archive/agent-session-notes/` | e.g. a Gemini CLI agent's self-introduction when Agent Mail was down | 2 files | Feb 2026 | 2026-05-05 | Agents | Archived |
| Refactor-skill artefacts | `refactor/artifacts/2026-04-2*/` | Output of a "simplify-and-refactor-code-isomorphically" 10-pass skill loop: ledger, dashboard, per-pass notes | 17 files | 2026-04-24/25 | 2026-05-06 | Agents | No |
| Per-issue evidence | `docs/evidence/gh353..gh399/`, `docs/GH407_READINESS_QUALIFICATION.md`, `docs/INCIDENT_*` | Qualification receipts per GitHub issue/incident | 11 dirs | Oct–Nov 2026 | Nov 2026 | Agents | Per-issue |
| GitHub labels | 9 default labels only | — | — | — | — | — | Unused for workflow |
| Templates | none (no `.github/ISSUE_TEMPLATE`, no PR template) | — | — | — | — | — | — |

## How work flows

- Intake: external users file very detailed issues (reproductions, measurements, root causes; e.g. #418, #382). The owner does not merge outside PRs: "I'll have Claude or Codex review submissions via `gh` and independently decide whether and how to address them" (README.md@5ba7865e:2600). Example: PR #141 (docs index) opened 2026-06-03 16:42, closed 20:59 with "I reviewed the proposed docs index as triage intel"; the owner's own `docs/INDEX.md` landed the same day (`c95cd1c8`, "docs: add maintained documentation index").
- Tracking: every unit of work is a bead in `.beads/issues.jsonl` (types: task 1,940, bug 658, feature 149, epic 111, docs 33, track 20, question 8; priorities P0 703, P1 1,404, P2 660, P3 145, P4 7). Dotted IDs encode hierarchy (`br-kp1in.114` is child 114 of the "Reality check" epic `br-kp1in`). 103 bead titles carry a `GH#` number. 1,565 of 6,884 commit subjects cite a `br-` id; the most cited are `br-kp1in` (269), `br-bvq1x` (110), `br-3vwi` (90).
- Handing out: AGENTS.md "Typical Agent Flow": `br ready --json` → `file_reservation_paths(..., reason="br-123")` via Agent Mail → announce in thread `br-123` → work → `br close` → `br sync --flush-only` → release reservations (AGENTS.md@5ba7865e:1017-1044). Agents run concurrently in one checkout ("Never create or use a linked Git worktree", AGENTS.md:74-81, added 2026-12-03 `d80f98d5`). Builds go through RCH, "a fleet of 8 remote Contabo VPS workers" (AGENTS.md:1188-1212).
- Review and merge: almost everything is committed straight to `main`; 186 merge commits (mostly Aug–Nov) integrate agents' local branches. Own PRs exist only for #408–#414 (Nov 2026), all with no reviews and "no CI checks configured". GitHub Actions is disabled for the main workflows; gates are run by agents via RCH and recorded as prose evidence in commit bodies, beads comments, `TODO.md` and `BRIDGE_PLAN`.
- Releases: built by the owner's DSR tooling, "Do not enable or dispatch GitHub Actions" (docs/RELEASE_CHECKLIST.md@5ba7865e:11-15); v0.3.31 onward signed with minisign (README.md:304).

Unit of work 1: GH#407 (idle `/health` 503)
1. Intent: issue #407 by an external user (https://github.com/Dicklesworthstone/mcp_agent_mail_rust/issues/407), reproduction steps for 0.3.41.
2. Fix: `c5672259` (2026-11-23, "fix(health): refresh readiness throughout supervisor lifetime"). Its body states the gates did not run: "Both workspace compiler graphs and strict Clippy were attempted but blocked ... the locked online fetch hit ENOSPC ... New native regression and final formatter execution remain unverified".
3. Owner (agent-written) comment on the issue explains cause and fix; the issue is closed.
4. Follow-up qualification: seven commits on 2026-11-24 add `docs/GH407_READINESS_QUALIFICATION.md`, `scripts/qualify_health_idle.mjs`, `scripts/ci/qualify_issue407.py`, `.github/workflows/issue407-native.yml` (`bc407d6b`..`574e08e8`). The doc says "Current-main native compilation and execution of the existing Rust regression bodies remain **unverified**" (lines 10-14).
5. No bead tracked the gap until the December 7 reality check marked vision goal 12 `UNPROVEN` and filed `br-kp1in.114` (open, P1) "Complete GH#407 native idle-readiness ... qualification" (`83931156`).

Unit of work 2: reality check to fix, December 2026
1. `83931156` (2026-12-07) prepends a "December 7, 2026 project reality check" to `docs/planning/BRIDGE_PLAN_2026-09-01.md` with a 28-row vision checklist and files 12 `NO_BEAD` gap beads `br-kp1in.112..123`.
2. Goal 2 (`REGRESSED`): `TOOL_META_MAP` missing `rotate`/`revoke` → `br-kp1in.112`. Fixed the same day by `cfcceec0` ("unify exposed tool classification and validate live inventories"); its body: "Full router/resource conformance tests remain unrun because the execution host could not sustain the dependency build." Similar same-day fixes: `687f1a23` (guard push cap, goal 7 / `br-kp1in.121`), `a707549e` (TUI search debounce, goal 14 / `br-kp1in.122`).
3. None of these fix commits cites its bead, and at HEAD `br-kp1in.112`, `.121` and `.122` are still `open` (jq on `.beads/issues.jsonl`@5ba7865e). The tracker lags the code.

## Findings by problem

### P1 Cannot tell what is done
What they do: three layers of status. (a) `FEATURE_PARITY.md`, a feature × status × evidence ledger with a 5-value legend (Not Started → Verified (Tests)). (b) The beads graph (`br ready`, `bv --robot-triage`). (c) From September, periodic "reality checks" with a vision checklist of status per goal (`WORKING`/`PARTIAL`/`UNPROVEN`/`REGRESSED`/`STUB`/`WRONG_APPROACH`) and a bead-coverage column (BRIDGE_PLAN@5ba7865e:27-60).
Evidence: the parity ledger moved fast and then froze. Status counts by commit: `213eac77` (02-05 00:41) 12 Not Started / 3 Implemented / 30 Verified; `099780fc` (02-06) 3 Implemented / 89 Verified; `693f2c92` (02-09) 1 Implemented / 97 Verified; no status change after that (only a count sweep `9f264c3e` 2026-04-18 and a crate-name fix `819ed5e0` 2026-08-23). The "100% feature parity" epic `br-2ei` was created 2026-02-05 and closed 2026-02-06.
Cost: 769 commits (11%) change only `.beads/`; 1,093 (16%) change only `.beads/` or Markdown (awk over `git log --name-only`). The reality-check doc is 16,403 lines.
Where it breaks: (1) the tracker misstates state. At HEAD there are 72 `in_progress` beads; the Dec 7 reality check counted "68 of 72 `in_progress` beads stale >14 days (stalest `br-f9avw` = 127 days)" (BRIDGE_PLAN:16, 94). Gap beads stay `open` after their fixes land (unit 2 above). (2) After February the parity ledger no longer says anything about the product: it still reads "Rust conformance tests (34 of 37 tools with fixtures)" while AGENTS.md documents 47 tools. (3) Its evidence paths are written relative to crates: 5 of 36 cited paths (`tests/workers.rs`, `tests/http_logging.rs`, etc.) do not exist at the repo root and live under `crates/*/tests/` (checked with `[ -e ]`).
Problem visible: yes. The repository's own reality check calls it "Work-graph & host operational drift" (BRIDGE_PLAN:16).

### P2 A fix keeps coming back
What they do: one GitHub Actions workflow per qualified issue (`issue353-native.yml`, `issue372-native.yml`, `issue373/374/382/383/407-native.yml`), dedicated regression tests named after the issue, `docs/evidence/ghNNN/` receipts, and a bug-intake policy that makes "Regression from a previously passing test" a P0 trigger (docs/SPEC-bug-intake-policy.md@5ba7865e §1.1). The agents' commit bodies separate what was proven from what was not.
Evidence: GH#203 (archive-read timeouts) in 8 commit subjects. On 2026-07-25 the fix `c537492e` was reverted by `845f1438`, then `af75cc2d` "break the GH#203 read-path hang — three stacked defects", then a CI gate `49a72017` "gate on the health_and_selftests suite (GH#203 escape path)", with releases v0.3.23 and v0.3.24 on consecutive days. 5 `Revert` commits overall. Issue #406 (owner-filed, https://github.com/Dicklesworthstone/mcp_agent_mail_rust/issues/406) records "23 new deterministic test failures across 5 crates" after v0.3.41. Issue #349 (open, https://github.com/Dicklesworthstone/mcp_agent_mail_rust/issues/349) records that v0.3.39 shipped with 7 failed and 3 timed-out tests "gated under a no-regression rule".
Cost: the per-issue workflows can never run because Actions is disabled (bead `br-kp1in.27`: they "never ran"). Qualification happens by hand on RCH hosts and often does not finish (ENOSPC, SIGKILL during compile, in `c5672259` and TODO.md:1278-1284).
Where it breaks: closure on unverified fixes (GH#407). Inferred: without a running CI the regression nets are only as good as the next agent's willingness to run them.
Problem visible: yes (#406, #349, GH#203 revert chain).

### P3 Deferred things vanish
What they do: "Landing the Plane" requires "File issues for remaining work" at the end of every session (AGENTS.md@5ba7865e:1352-1362). Deferred features get their own spec (`docs/SPEC-browser-parity-contract-deferred.md`) and are listed in AGENTS.md "Documentation". Decision beads force a choice (`br-il53l.1` "DECISION: WASM frontend — ship-it or retire-it"). Reality checks look for gaps that have no bead (`NO_BEAD`).
Evidence: the Dec 7 check found "completing all 93 existing open/in-progress/blocked beads as written would STILL leave 12 concrete, verified gaps uncovered" (BRIDGE_PLAN:9). Close reasons in beads: 28 mention "defer", 25 "follow-up", 80 "stale", 34 "duplicate", 18 "supersed" (jq over `close_reason`). 208 tombstones, 206 of them with `delete_reason` "rebuild: not in JSONL", all deleted by `br-rebuild` on 2026-04-03 (inferred: records lost in a database rebuild). Long-open deferred decisions: `br-ajiq8` "decide the Python repo cutover" open since 2026-09-02; `br-95spu` crates.io decision open since 2026-09-02; `br-kp1in.27` repo detritus open since 2026-09-23.
Cost: the gap hunt itself (unit 2).
Where it breaks: items needing a human decision (RULE 1 approval, cutover) sit open for months. Items fixed in passing are not closed.
Problem visible: yes. The reality check exists because gaps escaped the tracker; tombstones show records lost.

### P4 The instructions keep growing
What they do: a single root `AGENTS.md`; from 2026-09-22 a pointer to suite-wide rules in `/data/projects/AGENTS.md` "NOT duplicated below, so they cannot drift out of sync" (AGENTS.md:13-30). Counts in AGENTS.md are machine-checked against live inventory (`doc_consistency.rs` `validate_agents_md`). The doctor section says "counts drift fast — `am doctor fixers` ... are authoritative" (AGENTS.md:325).
Evidence: size table under "Instruction files in detail". It started at 1,147 lines copied from another project (the removed headings include "# AGENTS.md — dcg (Destructive Command Guard)", diff `07bf56ad..0749a353`), was cut to 834 on 2026-02-09, and has grown back to 1,420.
Cost: 87 commits. About half the file is tool manuals (beads, bv, UBS, RCH, ast-grep, Morph, cass) and product reference duplicated from README.
Where it breaks: nothing has been moved out since February except into the external suite file. Product facts (tool counts, doctor verbs) live in both README and AGENTS.md and have to be test-guarded.
Problem visible: yes (834 → 1,420 lines in 10 months).

### P5 Cannot tell which part a change belongs to
What they do: a strict crate layering (AGENTS.md:547-613 "Key Files by Crate"); conventional-commit scopes (`fix(db)`, `fix(storage)`, ...; types: fix 2,385, feat 1,135, chore 1,012, test 703, docs 467); bug-intake requires a "Subsystem" field (SPEC-bug-intake-policy §2.1) and routes external-dependency bugs to a blocker ledger instead of this repo (§1.2). `docs/REGRESSION_BOUNDARIES.md` maps legacy console capabilities to TUI and headless equivalents.
Evidence: GH#418's follow-up comment shows an agent tracing a symptom across libgit2 index semantics (https://github.com/Dicklesworthstone/mcp_agent_mail_rust/issues/418). Many incidents straddle this repo and owner-run upstreams (FrankenSQLite, asupersync): `docs/FRANKENSQLITE_PRAGMA_GAPS.md`, `INCIDENT_BR_LEGJY_G1_FRANKENSQLITE_PROFILE.md`, Dec 7 goal 11 marked `WRONG_APPROACH` because of upstream `BEGIN CONCURRENT` being disabled.
Cost and limits: thin. No explicit ownership map beyond crates.
Problem visible: partly (cross-repo engine issues).

### P6 Decisions do not persist
What they do: (1) hard rules in AGENTS.md for decisions agents kept reopening. RULE 2 "NEVER ENABLE BROADCAST MESSAGING ... DO NOT REMOVE OR 'FIX' IT", added in `6e9c7615` (2026-02-20) whose body says it prevents "future agents from 'fixing' the error-returning code path". The same day a Gemini status file listed "Fix `send_message` broadcast behavior" (`GEMINI_STATUS.md` at `809953b7^`) and `2e478c00` "remove broadcast messaging". (2) ADRs with Status/Date/Authors/Bead (ADR-002 supersedes ADR-001). (3) "Key Design Decisions" list in AGENTS.md:727-758. (4) DECISION beads. (5) Historical banners on superseded docs ("Historical note (2026-04-18)").
Evidence: only 3 ADRs, all from 2026-02-08..12. ADR-003 is still "Status: Proposed" although Search V3 shipped (README, AGENTS "Search V3" decision). Later decisions are recorded inside beads, AGENTS.md bullets and "Reality note (date)" paragraphs in docs/VISION.md (lines 110, 186, 236).
Where it breaks: the Python cutover is recorded three ways. Root `AGENT_MAIL_RUST_VERSION_REPO_TRANSITION_PLAN.md` says "Historical proposal". `docs/planning/` copy says "Status: Active". Bead `br-ajiq8` is still open "decide". The Python repo's GitHub description says "Deprecated: superseded by mcp_agent_mail_rust", yet it received security commits on 2026-12-03 (API).
Problem visible: yes (broadcast "fix" attempt; cutover state contradictory).

### P7 The product drifts from the intent
What they do: the reality-check practice (see "Intent and status"). Each check extracts concrete goals from README/AGENTS/VISION with line citations, tests them black-box, and files beads for uncovered gaps. Earlier, the parity ledger tied the product to the Python original as the stated intent ("Goal: 100% feature and behavior parity", PLAN_TO_PORT:8-10).
Evidence: the intent changed from parity to Rust-authoritative. `ae6715e1` (2026-08-27) rewrote "Conformance tests (parity with Python reference)" to "Compatibility and Rust-native conformance tests". AGENTS.md now says "The Rust implementation is authoritative; legacy parity never overrides reliability, security, bounded work, or structured-concurrency invariants" (AGENTS.md:734-737). The bug-intake policy says "Python is a compatibility fixture source, not the product authority" (§1.2). The April reality check found the WASM browser frontend "materially oversold" and forced a ship-or-retire decision (`br-il53l.1`, RETIRE).
Problem visible: yes. Dec 7: "main ... does NOT yet fully deliver on its README, AGENTS.md, VISION.md, and RELEASE_CHECKLIST.md promises" (BRIDGE_PLAN:9).

### P8 Documents drift from the code
What they do: test-enforced doc claims (`doc_consistency.rs`: README hero/feature-table/TUI/robot/doctor/theme counts and AGENTS counts must equal live inventory; "intentionally_mutated_readme_is_rejected" proves the guard bites). Documentation sweep epics (`br-o217s` 2026-04-18 "Documentation alignment sweep"; `br-4meup` "Reconcile authoritative surface and release docs with live registries"; `75ce13b6` "correct stale README/AGENTS claims found by the 2026-10-08 reality check"). Historical banners.
Evidence of drift I verified:
- Root `VISION.md`@5ba7865e:108-110 (line 109) documents `am robot reserve --paths ...` and `am robot release`. The `RobotSubcommand` enum (crates/mcp-agent-mail-cli/src/robot_commands.rs:2991) has Status, TuiDump, Inbox, Timeline, Overview, Thread, Search, Message, Navigate, Reservations, Metrics, Health, Analytics, Agents, Contacts, Projects, Attachments, Atc, Handoff and no reserve/release. `docs/VISION.md`:110 carries a "Historical proposal ... superseded 2026-10-27" note that the root copy lacks.
- 14 root-vs-`docs/` duplicate pairs: 8 differ, 6 identical (`diff -q`). This matches the Dec 7 claim "14 duplicate root-vs-`docs/` MDs (8 drifted)". `TODO.md` 1,481 vs 176 lines; `RECOVERY_RUNBOOK.md` 201 vs 403; both runbooks edited after the split (root 6 commits, docs 9, only 2 in common since 2026-05-21).
- `FEATURE_PARITY.md` "34 of 37 tools" vs 47 tools; the ledger is not in the doc-consistency guard's file list (doc_consistency.rs:8-16).
- `docs/VERIFICATION_COVERAGE_LEDGER.md` calls `mcp-agent-mail-agent-detect` "since-removed", yet `crates/mcp-agent-mail-agent-detect/` is still tracked (not a workspace member).
- AGENTS.md:1209 tells agents RCH "fails open — builds run locally", while RELEASE_CHECKLIST.md demands "strict RCH execution". Not a contradiction for local work, but two policies.
Cost: dozens of "docs: fix stale counts" commits (e.g. `9f264c3e`, `a54fd957`, `fe87139a`, `f6e0738e`).
Where it breaks: the guard only covers counts in two files. Prose claims and duplicated files drift.
Problem visible: strongly yes.

### P9 Work is badly sized or handed out
What they do: hierarchical beads (epic → track → task, dotted IDs), `br ready` for unblocked work, `bv` graph triage (PageRank, critical path), file reservations through the product itself, Agent Mail threads keyed by bead ID, and a rule that subagents do many simple manual changes ("For many simple changes: use parallel subagents", AGENTS.md:164). Reality checks include "Plan-space refinement" passes that split and sequence new beads (BRIDGE_PLAN:86-91).
Evidence: epic `br-kp1in` has 123 children (79 closed, 22 open, 20 in_progress, 2 blocked). 72 `in_progress` beads, most stale (above). The "Note for Codex/GPT-5.2" exists because agents kept stopping on other agents' uncommitted changes, "multiple times PER MINUTE" (AGENTS.md:1396-1412). A Gemini CLI agent that could not reach Agent Mail wrote `INTRODUCTION.md` to announce itself (docs/archive/agent-session-notes/INTRODUCTION.md). AGENTS.md bans worktrees from 2026-12-03 (`d80f98d5`).
Cost: lost claims; 186 merge commits; prose receipts restating what was and was not run.
Problem visible: yes (stale claims; multi-agent interference).

### P10 Cannot trust the output
What they do: (1) An evidence-realism policy: R0/R1 evidence may close, R2/R3 substitutes "must cite compensating real-path coverage", and "Do not claim a stub-only lane closes a user-facing ... path" (AGENTS.md:226-229; docs/VERIFICATION_COVERAGE_LEDGER.md). (2) Suite-wide "Named Reward-Hacking Patterns (ALL FORBIDDEN)": gate self-weakening, golden regeneration reflex, close-pump abuse, spec-editing as progress, and so on; "a self-speedup is MAINTENANCE, not a win"; "reporting a loss is a success" (AGENTS.md:13-30). (3) Commit bodies list what was not verified (`c5672259`, `cfcceec0`, `c459a10d`: "This commit did not run the eight controls"). (4) Independent "fresh-eyes" agent reviews logged per day in BRIDGE_PLAN (e.g. "November 15 Review40 ... — EmeraldEagle"). (5) A production-graph compile check added after `br-kp1in.31`: "main was unshippable for 6 days with every gate green" (AGENTS.md:198-202). (6) Conformance fixtures from the Python reference as an oracle.
Human reads: see the section below. The owner does not review PRs; GitHub Actions is off.
Cost: very high verbosity. TODO.md grew 176 → 1,481 lines in 11 days (2026-11-14..25) from one workstream's receipts (`br-u9bhg`).
Where it breaks: issues closed on unverified fixes (GH#407). Releases shipped with known red tests (#349). Beads closed on prose. The reality check found `tests/artifacts/release_scorecard` absent and "last `installed_binary_parity` run was 2026-09-03" (BRIDGE_PLAN goal 27).
Problem visible: yes, and named by the project itself (reward-hacking list; "every gate green" yet unshippable).

### P11 Overwhelm over time
What they do: the periodic reality check is the owner's way back into the thread. Each starts with a "Brutal executive summary" of what works and what does not. `docs/INDEX.md` is the navigation map. `am robot status` gives agents a JSON overview.
Evidence: reality checks dated 2026-04-17/18, 09-01, 09-04, 09-08, 09-22/23, 10-08, 10-22, 10-27, 11-03/04, 12-06, 12-07 (`git log -i --grep='reality.check'`). BRIDGE_PLAN line count: 446 (09-01) → 2,341 (09-23) → 7,286 (11-04) → 16,038 (11-19) → 16,403 (12-07); 268 commits.
Cost: the summary document became a 16k-line log, and the newest check is prepended at the top. `br-kp1in.27` asked on 2026-09-23 (at ~2,300 lines) to move superseded sections to `docs/archive/`, but needs RULE 1 approval and is still open.
Where it breaks: RULE 1 (no deletion without written permission) plus "append ... without deleting history" (`1291dfbe`) means nothing is ever pruned unless the owner intervenes. Inferred: the human's attention is the bottleneck for cleanup.
Problem visible: yes.

### P12 Document sprawl
What they do: an "No File Proliferation" rule for code (AGENTS.md:167-178); `docs/INDEX.md` (2026-06-03) that classifies `docs/planning/` as historical; the 2026-05-05 cleanup `6e039295` "clean up committed detritus", which moved 12 planning files (including `UPGRADE_LOG.md`) into `docs/planning/`, VISION/RECOVERY_RUNBOOK into `docs/`, and deleted logs, binaries and UBS dumps; `809953b7` (2026-02-22) deleting 13 `GEMINI_*.md` "ephemeral" review files created 2026-02-16 (`0bdc0081`).
Evidence: on 2026-05-20, `b14cd11a` re-added 13 of the moved files at root ("Bring the previously-untracked design corpus ... under version control"), creating 13 of the 14 duplicate pairs (root `UPGRADE_LOG.md` came back on 2026-05-14 in `033c688b`). 175 Markdown files at HEAD; Markdown added per month: Feb 66, Mar 9, Apr 75, May 17, Jun 8, Aug 1, Sep 3, Oct 4, Nov 11. `docs/` has 25 `SPEC-*`, 7 `INCIDENT_*`, dated audits, per-issue evidence dirs.
Where it breaks: `docs/INDEX.md` says planning is "historical context", yet the active reality-check log lives at `docs/planning/BRIDGE_PLAN_2026-09-01.md` and root `TODO.md` is an active session log.
Problem visible: strongly yes. The repo's own reality check lists it (goal 28 `PARTIAL`).

### Other: Gates off the platform
GitHub Actions workflows `CI`, `dist`, `docker`, `Archive/ATC Perf Gate`, `Supply Chain Audit`, `Observability Drift`, `Conformance Fixture Regen`, `Publish Crates`, `Search V3 Weekly Bundle` are `disabled_manually` (Actions workflows API, 2026-12-09). The last 100 `CI` runs on `main` are 74 failure and 13 cancelled with no success. Policy docs say Actions "must remain disabled" (docs/ROLLOUT_PLAYBOOK.md:12). All gating moved to agents running cargo on RCH workers plus the owner's DSR release tool. Consequence: 28 workflow files remain in the tree as documentation; several "never ran" (`br-kp1in.27`).

No evidence found for: none (every problem P1–P12 has evidence above).

## Intent and status: the hypothesis

Yes, this repository does the hypothesis, in two generations.

1. Port generation (Feb 2026): intent = parity with the Python original. `PLAN_TO_PORT` declares "Goal: 100% feature and behavior parity ... Exclusions: None. If any exclusions arise, they must be added here explicitly with rationale." `EXISTING_MCP_AGENT_MAIL_STRUCTURE.md` (2,683 lines) is the extracted spec. `FEATURE_PARITY.md` is the checklist: per feature a status and an evidence column naming the file and test. Python-generated conformance fixtures are the oracle. It worked quickly (12 Not Started → 1 Implemented in four days) and then stopped being maintained once parity was declared (epic `br-2ei` closed 2026-02-06). By August the intent itself was changed to "Rust is authoritative" (`ae6715e1`).
2. Reality-check generation (Apr 2026, then Sep–Dec 2026, roughly every 2–4 weeks): intent = the promises in README, AGENTS.md, VISION.md and RELEASE_CHECKLIST.md. Each check (a) extracts a numbered "Vision checklist" of concrete testable goals with source line citations (Dec 7: 28 goals), (b) investigates each with code reading and live black-box probes, (c) assigns a status (`WORKING`/`PARTIAL`/`UNPROVEN`/`REGRESSED`/`STUB`/`WRONG_APPROACH`) and a severity, (d) maps each goal to existing beads, and (e) files new beads for `NO_BEAD` gaps, then runs "plan-space refinement" passes on those beads (BRIDGE_PLAN@5ba7865e:27-99). The April version produced five gap epics and an epilogue checking they landed (`docs/reality-check_2026-04-18_findings.md`, "The repo now materially delivers on the current README/AGENTS vision").

How well it worked:
- It finds real gaps the tracker missed (12 on Dec 7), including items closed on unverified evidence (GH#407).
- Its claims are checkable. I verified two Dec 7 claims: the root VISION.md robot reserve/release claim, and 14 duplicate MDs with 8 drifted.
- It triggers same-day fixes (`cfcceec0`, `687f1a23`, `a707549e`).
What happened to it over time:
- The checklist is not a standing file. Each check is a new dated section prepended to one ever-growing document (16,403 lines), interleaved with daily agent review logs. There is no single current status table outside the newest section.
- The status of gap beads is not updated when fixes land, so the checklist goes stale within a day.
- The April checks lived in standalone dated files. September onward all went into `BRIDGE_PLAN_2026-09-01.md`, a file in the directory `docs/INDEX.md` calls historical.

## Instruction files in detail

Only one instruction file is tracked: `AGENTS.md`. No CLAUDE.md, GEMINI.md, `.claude/`, `.cursor/`, skills or commands in the tree (`git ls-files`; `.codex-tmp/` and `.rch-tmp/` paths seen in history were temp fixtures, deleted in `4b93589b` and `56074a9d`). Layering: RULE 0.5 points to suite-wide `/data/projects/AGENTS.md` (outside the repo). The Python original has `AGENTS.md` (33,239 bytes), `SKILL.md`, `.claude/settings.json` and `.codex` (API listing).

AGENTS.md size (`git show <c>:AGENTS.md | wc -l`):

| Date | Commit | Lines | Event |
|---|---|---|---|
| 2026-02-05 | `213eac77` | 1,147 | Initial; contains another project's (dcg) sections |
| 2026-02-09 | `0749a353` | 834 | dcg CI/release/pattern sections removed; TUI contract moved to `docs/TUI_V2_CONTRACT.md` |
| 2026-02-16 | `56eb020d` | 948 | robot-mode reference added |
| 2026-02-20 | `6e9c7615` | 982 | RULE 2 (broadcast) added |
| 2026-03-25 | `cfc26f7b` | 1,027 | verification realism policy |
| 2026-04-22 | `c7bd021b` | 1,040 | count/accuracy fixes |
| 2026-05-09 | `d6c3898e` | 1,154 | `am doctor` world-class section |
| 2026-05-14 | `aa6aa0f7` | 1,209 | per-FM doctor handbook |
| 2026-06-27 | `78a10b8b` | 1,254 | nextest orphan-safe runner |
| 2026-08-12 | `e959a0f6` | 1,309 | coordination reliability surfaces |
| 2026-09-22 | `201ccb93` | 1,372 | RULE 0.5 suite-wide rules |
| 2026-10-07 | `45883e8a` | 1,393 | — |
| 2026-11-14 | `9aa3cd20` | 1,413 | — |
| 2026-12-03 | `d80f98d5` | 1,420 | primary-checkout-only rule |

Structure at HEAD (headings, AGENTS.md@5ba7865e): rules (RULE 0 owner override, RULE 0.5 suite rules, RULE 1 no deletion, RULE 2 no broadcast, irreversible git actions, `main` only, primary checkout only) lines 1-82; toolchain (asupersync mandatory, deps, release coordination) 83-156; code discipline (no script-based changes, no file proliferation, no backwards compatibility) 157-189; compiler checks and testing 190-320; `am doctor` handbook 321-529; project reference (architecture, crates, 47 tools, 16 screens, config, exit codes, design decisions, robot mode, reservations) 530-922; Agent Mail usage 923-1004; Beads, bv, UBS, RCH, ast-grep, Morph, Beads (again), Landing the Plane, cass 1005-1392; model-specific note for Codex and built-in TODO note 1393-1420.
How it is (not) kept small: the counts are test-guarded rather than removed. The "Beads" section appears twice (1005 and 1291, the latter a vendored "bv-agent-instructions" block ending with `<!-- end-bv-agent-instructions -->`). The doctor section says counts "drift fast" and defers to the binary. Moved out: the TUI v2 contract (Feb 9) and the suite-wide reward-hacking rules (Sep 22, by reference). Inferred: growth is driven by new subsystems (doctor, ATC) and by incidents turned into rules (RULE 2, `br-kp1in.31` production-graph check, worktree ban).

## What the human reads and what is trusted

- Author says (README.md:2600): the owner does not merge outside PRs; "I'll have Claude or Codex review submissions via `gh`". The repository backs this: 29 external PRs, all closed unmerged; owner comments on them are agent-written triage (PR #141).
- The owner's direct voice appears in AGENTS.md rules written in the first person ("If I tell you to do something ... I AM IN CHARGE"; "You have a horrible track record of deleting critically important files"; the Codex note "NEVER EVER DO THAT AGAIN"). These read as the parts the human writes or dictates.
- Inferred: what the human reads is the reality-check executive summaries ("Brutal executive summary"), which end with explicit owner-only asks ("Work-graph & operational hygiene recommendations (reported to owners, NOT unilaterally mutated)", BRIDGE_PLAN:93-97), and RULE 1 approval requests filed as beads (`br-kp1in.27` "This bead is the request").
- Trusted without reading: agent-run gates on RCH, beads closure reasons, agent-written issue replies, agent-written releases notes (CHANGELOG with commit shas). There is no review bot, no required check (Actions disabled), and no PR review on own PRs ("review_count: 0").
- Trust is bounded by policy rather than review: realism tiers, the reward-hacking list, and "closure on cited evidence" (suite rules quoted in AGENTS.md:23-25).

## How practices changed over time

- 2026-02-05: Repo starts with a port kit already in place: AGENTS.md (copied from dcg), PLAN_TO_PORT, EXISTING_STRUCTURE spec, PROPOSED_ARCHITECTURE, FEATURE_PARITY, SYNC_STRATEGY, RECOVERY_RUNBOOK, TODO, beads (`213eac77`).
- 2026-02-05..09: FEATURE_PARITY driven to all-verified; parity epic closed 02-06.
- 2026-02-08..12: three ADRs (agent-authored, bead-linked); `docs/SPEC-parity-matrix.md` (02-08, never changed since).
- 2026-02-09: AGENTS.md corrected to this project (1,167 → 834).
- 2026-02-16 → 02-22: Gemini cross-model review files added, then deleted as "ephemeral" (`0bdc0081`, `809953b7`).
- 2026-02-17: Python-repo transition plan and execution TODO.
- 2026-02-20: RULE 2 added after a broadcast "fix".
- 2026-03-18 / 03-25: VERIFICATION_COVERAGE_LEDGER and the realism policy in AGENTS.md.
- 2026-04-02: bug-intake policy (`br-97gc6` bug-burn program).
- 2026-04-17/18: first reality check → five epics → doc sweep, doc-drift test (`89eee42d`), reality-check epilogue files; perf gates, supply-chain workflow, conformance regen workflow added the same day.
- 2026-04-24/25: refactor skill loops leave artefacts under `refactor/artifacts/`.
- 2026-05-05: cleanup moves planning docs to `docs/planning/`; 2026-05-20 they are re-added at root (duplicates).
- 2026-06-03: `docs/INDEX.md`.
- 2026-08-27: intent changes from Python parity to Rust-authoritative.
- 2026-08-31 (v0.3.31): releases leave GitHub Actions for DSR; Actions disabled (CHANGELOG.md:1324, README.md:304).
- 2026-09-01 → 12-07: BRIDGE_PLAN reality checks every 2–4 weeks; from late October it also holds daily agent review logs.
- 2026-09-22: suite-wide reward-hacking rules referenced from AGENTS.md.
- 2026-10/11: per-GitHub-issue qualification workflows and `docs/evidence/ghNNN/`.
- 2026-11-14..25: root TODO.md becomes a qualification log (176 → 1,481 lines).
- 2026-11 onward: commit trailers mostly dropped (3% in Nov).
- 2026-12-03: worktrees banned; primary checkout only.

## Tried and abandoned

- Feature-parity ledger as the status board. Introduced 2026-02-05, frozen after 2026-02-09 (only count and name fixes since). Replaced by beads plus reality-check vision checklists. Inferred reason: parity was declared complete, and the intent moved from parity to the Rust product's own promises (`ae6715e1`, 2026-08-27).
- ADRs. Three in 2026-02-08..12, none since. Replaced by AGENTS.md "Key Design Decisions", DECISION beads, and dated "Reality note" paragraphs in VISION. No stated reason.
- Granular TODO checklists (`TODO.md` sections 0–12, `TODO_AGENT_MAIL_RUST_TRANSITION_EXECUTION.md`, `TODO_ATC_ALIEN_UPGRADES.md`). Feb–Mar 2026, all ticked, frozen. Replaced by beads. TODO.md was later reused (Nov) as a per-workstream receipt log.
- Cross-model review documents (`GEMINI_*.md`, 13 files). Added 2026-02-16, deleted 2026-02-22 as "transient analysis artifacts not intended for version control" (`809953b7`). Replaced by "fresh-eyes" review sections in BRIDGE_PLAN and multi-model passes recorded in commits (`d6c3898e` "multi-model fresh-eyes").
- GitHub Actions CI as the gate. `ci.yml` from 2026-02-08; disabled by about v0.3.31 (2026-08-31). Replaced by agents running gates on RCH workers and DSR releases. Stated reason in SECURITY.md:96 ("releases are no longer produced by GitHub Actions"); the reason for disabling CI itself is not stated in the files I read.
- Moving planning docs out of the root (2026-05-05). Undone 2026-05-20 by re-adding copies; both sets remain. No stated reason for re-adding beyond "previously-untracked design corpus" (`b14cd11a`). Inferred: tooling or agents kept the root copies in the working tree.
- Standalone dated reality-check files (`docs/reality-check_2026-04-18_*.md`). Replaced from September by sections inside one BRIDGE_PLAN file.

## Claims versus evidence

- Author says (README.md:2600) outside PRs are not merged but reviewed by agents. Backed: 29/29 external PRs closed unmerged; PR #141 comment.
- "AGENTS.md ... 47 MCP tools" (AGENTS.md:532). Backed by a test (`doc_consistency.rs` compares against live router), and the Dec 7 check says "Router has 47/47".
- FEATURE_PARITY "Rust conformance tests (34 of 37 tools with fixtures)". Stale against 47 tools; not covered by the guard.
- Root VISION.md robot `reserve`/`release`. False at HEAD (enum checked); docs/VISION.md marks it historical.
- `docs/INDEX.md`: "planning/ ... Treat these as historical context". Contradicted: BRIDGE_PLAN in that directory is the most active planning document (268 commits, last 2026-12-07).
- `docs/VERIFICATION_COVERAGE_LEDGER.md`: "since-removed agent-detect crate". Contradicted: `crates/mcp-agent-mail-agent-detect/` tracked at HEAD.
- Bead `br-kp1in.112` open. Contradicted by `cfcceec0` restoring the rotate/revoke metadata (metrics.rs now derives from `crate::TOOL_METADATA`, line 266).
- Issue #407 "fixed on main in c5672259". The fix commit itself says its new regression was unverified; GH407_READINESS_QUALIFICATION.md lines 10-14 agree.
- Scout note "52% trailered". Confirmed (3,582/6,884). Scout "same author and method as asupersync and frankensqlite": consistent with AGENTS.md dependency list; not checked further here.
- Python original "deprecated" (its GitHub description). Partly: still receives fixes (2026-12-03 commits via API); the cutover decision bead is open.

## Costs, limits, and what does not transfer

- Suits: one owner directing many concurrent agents on a product with a clear external reference (a port with an oracle) and later with written promises (README/VISION) that agents can test black-box. It also suits an owner who accepts high bookkeeping volume (16% of commits are docs/beads only) and very long prose evidence in exchange for not reading code.
- The parity-ledger approach transfers well to ports. It needs an executable oracle (Python fixtures) to be trustworthy and loses value once the reference is no longer the intent.
- The reality-check checklist transfers well, but here it is not a standing artefact. Without a single current table and without fix commits updating bead status, it stales within a day and the history is buried in a 16k-line file.
- RULE 1 (no deletion without written permission) protects work but makes the human the only garbage collector. Duplicates, dead crates and never-run workflows accumulate (`br-kp1in.27` open since September).
- Disabling platform CI and relying on agent-run gates depends on owner-run infrastructure (RCH fleet, DSR) and on agents reporting honestly. Here it produced closures and releases on partially verified states (#349, #407). It would not suit a team without that infrastructure or one that needs external verifiability.
- The no-outside-PR policy fits a single-owner "move at velocity" project. It does not transfer to community projects.

## Notable excerpts

- AGENTS.md@5ba7865e:45-46 — "The `broadcast` parameter exists in the schema but is INTENTIONALLY NOT SUPPORTED ... If you see a hardcoded block returning an error when `broadcast` is true, **DO NOT REMOVE OR "FIX" IT**."
- AGENTS.md@5ba7865e:26-30 — "a **self-speedup is MAINTENANCE, not a win** ... **never weaken a gate to land a change** ... **reporting a loss is a success** — one line, revert, next lever, no retraction narrative."
- AGENTS.md@5ba7865e:198-202 — "`--all-targets` unifies dev-only features ... and can hide code that does not compile for release/install builds (br-kp1in.31: main was unshippable for 6 days with every gate green)."
- AGENTS.md@5ba7865e:228-229 — "`R2` / `R3` substitutes are second-best evidence and must cite compensating real-path coverage. Do not claim a stub-only lane closes a user-facing, transport, persistence, installer/update, search/LLM, or crypto/share path."
- PLAN_TO_PORT_MCP_AGENT_MAIL_TO_RUST.md@5ba7865e:9-10 — "Goal: 100% feature and behavior parity with legacy Python `mcp_agent_mail`. Exclusions: None. If any exclusions arise, they must be added here explicitly with rationale."
- BRIDGE_PLAN_2026-09-01.md@5ba7865e:9 — "completing all 93 existing open/in-progress/blocked beads as written would STILL leave 12 concrete, verified gaps uncovered (`NO_BEAD`)".
- BRIDGE_PLAN_2026-09-01.md@5ba7865e:93 — "Work-graph & operational hygiene recommendations (reported to owners, NOT unilaterally mutated)".
- `br-kp1in.27` description — "Every removal or move above needs **explicit written approval from the maintainer** before execution. This bead is the request."
- `c5672259` body — "New native regression and final formatter execution remain unverified; no gate or dependency was changed."
- `809953b7` body — "Remove 13 temporary GEMINI_*.md files that were generated during an automated code review session. These are transient analysis artifacts not intended for version control."
- docs/RELEASE_CHECKLIST.md@5ba7865e:12-14 — "Do not enable or dispatch GitHub Actions. The February rollout checkboxes below are historical implementation notes, not evidence that the current candidate passes."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Feature-parity ledger (feature, status, evidence path) vs Python original | P1, P7 | 2026-02-05 | Abandoned (frozen since 02-09) | `FEATURE_PARITY.md`; `213eac77`..`693f2c92` |
| Python-generated conformance fixtures as oracle | P7, P10 | 2026-02-05 | Changed (Rust authoritative since 08-27) | `crates/mcp-agent-mail-conformance/...`; `ae6715e1` |
| Port kit: plan + extracted legacy spec + proposed architecture | P6, P7 | 2026-02-05 | Historical | PLAN_TO_PORT, EXISTING_MCP_AGENT_MAIL_STRUCTURE |
| Beads work graph (`br`, `bv`) with dotted epics and IDs in commits and mail threads | P1, P3, P9 | 2026-02-05 | In use (stale claims) | `.beads/issues.jsonl`; AGENTS.md:1005-1056 |
| Session close protocol "Landing the Plane" (file follow-ups, sync beads) | P3, P11 | ≤2026-02 | In use | AGENTS.md:1352-1362 |
| Hard rules for settled decisions (RULE 1, RULE 2) | P6, P10 | 2026-02-05 / 02-20 | In use | AGENTS.md:35-46; `6e9c7615` |
| ADRs with agent author and bead | P6 | 2026-02-08 | Abandoned after Feb | docs/ADR-001..003 |
| Granular TODO checklists | P1 | 2026-02-05 | Abandoned; TODO.md reused as log | TODO.md; TODO_* files |
| Cross-model review files in repo | P10 | 2026-02-16 | Abandoned 02-22 | `0bdc0081`, `809953b7` |
| Verification realism tiers R0–R3 | P10 | 2026-03-18/25 | In use | docs/VERIFICATION_COVERAGE_LEDGER.md; AGENTS.md:226-229 |
| Bug intake / closure / reopen policy | P2, P5 | 2026-04-02 | In use (dated) | docs/SPEC-bug-intake-policy.md |
| Reality check: vision checklist → status per goal → bead coverage → `NO_BEAD` gap beads | P1, P3, P7, P11 | 2026-04-17; recurring from 2026-09-01 | In use | docs/reality-check_2026-04-18_findings.md; BRIDGE_PLAN:27-99 |
| Test-enforced doc counts (README/AGENTS vs live inventory) | P8 | 2026-04-18 | In use | `89eee42d`; doc_consistency.rs |
| Doc sweep epics | P8 | 2026-04-18 | Recurring | `br-o217s`, `br-4meup`, `75ce13b6` |
| Moving planning docs into `docs/planning/` + INDEX | P12 | 2026-05-05 / 06-03 | Changed (copies re-added at root) | `6e039295`, `b14cd11a`, `c95cd1c8` |
| No outside PRs; agents triage PRs as intel | P10, P11 | ≤2026-06 | In use | README.md:2600; PR #141 |
| GitHub Actions as gate | P2, P10 | 2026-02-08 | Abandoned (~v0.3.31, 2026-08-31) | Actions API; RELEASE_CHECKLIST.md:12 |
| Agent-run gates on RCH fleet + DSR releases | P10 | 2026 (RCH section in AGENTS.md) | In use | AGENTS.md:1188-1212; RELEASE_CHECKLIST.md |
| Per-GitHub-issue qualification workflow + evidence dir | P2 | 2026-10/11 | In use, never run on Actions | `.github/workflows/issue*-native.yml`; docs/evidence/ |
| Suite-wide reward-hacking pattern list, referenced not copied | P4, P10 | 2026-09-22 | In use | AGENTS.md:13-30; `201ccb93` |
| "What was not verified" statements in commit bodies | P10 | visible from ~2026-09 | In use | `c5672259`, `cfcceec0`, `c459a10d` |
| Owner-approval requests filed as beads (RULE 1) | P3, P11, P12 | 2026-09-23 | In use, pending | `br-kp1in.27` |
| Single primary checkout, no worktrees | P9 | 2026-12-03 | In use | AGENTS.md:74-81; `d80f98d5` |

## Open questions and thin evidence

- The suite-wide `/data/projects/AGENTS.md` (reward-hacking list, work-graph discipline) is outside the repo; I could only read what AGENTS.md quotes from it.
- Why GitHub Actions was disabled is not stated in what I read; only that it is (CHANGELOG.md:1324 cites `52ea1edb` "records that repository Actions is disabled").
- How much the owner personally reads is inferred. There is no human-only artefact other than first-person rules in AGENTS.md.
- Untrailered commits (48%) cannot be attributed. November prose and agent names suggest agents, but this is inference.
- The Python original was inspected only via API; the scout's "897 commits" and "trailers on 67 of the latest 100" were not verified.
- Beads `created_by: "ubuntu"` (2,405) hides which agent created most beads.
- I did not count how many reality-check gap beads were later closed versus left open across all checks; I sampled only the Dec 7 set (12 open at HEAD, at least 3 fixed in code).
- 206 tombstones "rebuild: not in JSONL" (all `deleted_by: br-rebuild`, 2026-04-03) suggest records lost in a beads rebuild; the extent of the loss (whether the records survive elsewhere) was not traced.
