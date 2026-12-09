# Hexalith/Hexalith.EventStore

A DAPR-native, CQRS/DDD event-sourcing framework for .NET 10 (gateway, actors, client SDK, admin UI/CLI, REST generator), planned and built through the BMAD method with an autonomous `bmad-loop` runner, by effectively one maintainer.

## Studied

- URL: https://github.com/Hexalith/Hexalith.EventStore
- HEAD studied: `9fd66c6a` (2026-12-09, "test(dapr): verify the PostgreSQL state-store split (#442)").
- Clone: existing partial clone (`--filter=blob:none`, no checkout) reused at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Hexalith-Hexalith.EventStore`; blobs for the HEAD tree fetched in bulk with `git diff --numstat <empty-tree> HEAD`. Repository size from the API: 632,249 KB.
- Also read: the org-shared instruction file `hexalith-llm-instructions.md` in `Hexalith/Hexalith.AI.Tools` at the submodule pin `60b52872` (separate partial clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Hexalith-Hexalith.AI.Tools`).
- Date of study: 2026-12-09.
- Sources: full git history (3,936 commits); files at HEAD; all 14 issues listed, #410 read in full with comments; all 428 pull requests listed via the API (author, dates, body length); reviews and comments checked on a sample of 27 PRs spread across the numbering range (#50 to #442); #412 and #443 bodies read in full. Planning artefacts read: `sprint-status.yaml`, the deferred-work ledger and its archive (counted in full), PRD, architecture, initiative file, `.memlog.md`, the v6 to v7 migration record, the Epic 3 retrospective, five sprint-change proposals (2026-09-26 solo-maintainer, 2026-10-09 Story 6.6 rescope, 2026-11-20 audit, 2026-11-29 governance simplification, plus the evidence-storage simplification spec), two story specs (2.18, postgres-image-governance) and one v7 ticket plan.

## Qualification

| Criterion | Measure | Source / command |
| --- | --- | --- |
| Long-lived | First commit 2026-02-11, latest 2026-12-09; active every month for 11 months. Commits per month: Feb 156, Mar 308, Apr 169, May 513, Jun 142, Jul 599, Aug 233, Sep 329, Oct 660, Nov 670, Dec (9 days) 157 | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Large | 3,936 commits (`git rev-list --count HEAD`); 10,020 tracked files; 705,729 lines of C# (src 242,963 in 2,759 files; tests 456,161 in 2,569 files); 556,407 lines of Markdown; `_bmad-output/` alone 326,978 lines in 1,103 files; 22 src project directories, 39 test directories; API language bytes C# 37.1 MB | `git diff --numstat 4b825dc6 HEAD` summed by path; `gh api repos/.../languages` |
| One person / tiny team | Authors: Jérôme Piquot (jpiquot) 3,324 + 125 + 28 + 1 commits under four identities (about 88%); Quentin Dassi Vignon (QuentinDV) 148 + 99 + 54 = 301 (7.6%), active Feb to May 2026 only; bots: semantic-release-bot 140, dependabot 7, github-actions 4, Codex 4, Cursor Agent 1, copilot-swe-agent 1. PRs: jpiquot 271, QuentinDV 150 (Feb to May), dependabot 7. The repo itself states "the only person on the project" from 2026-09-26 | `git shortlog -sne HEAD`; PR list via API; `_bmad-output/initiative-eventstore/sprint-change-proposal-2026-09-26-solo-maintainer-assurance.md`@9fd66c6a lines 18-20 |
| Mostly model-written | Lower bound: 762 of 3,936 commits (19%) carry an agent `Co-authored-by` trailer (Claude 615, Cursor 195 trailer lines; Codex 1); jpiquot 551 of 3,352, QuentinDV 181 of 301. No "Generated with" footers. Workflow evidence goes further: the loop policy sets `[adapter] name = "codex"`, `model = "gpt-6.1-sol"` for dev and `[adapter.review] name = "claude"`, `model = "opus"` (`.bmad-loop/policy.toml`@9fd66c6a); commits such as "story 1-2-domain-query-handler-routing: implemented and reviewed via bmad-loop" (`b0443695`, 2026-07-06); `.memlog.md` labels entries "decision by assistant"; 303 specs carry a `<frozen-after-approval reason="human-owned intent ...">` block around the only human-owned section. Codex sessions leave no trailer, so the 19% is a floor | `git log --format=%B \| grep -iE '^co-authored-by:'`; `git grep -l frozen-after-approval HEAD -- _bmad-output \| wc -l` |

Verdict: qualifies on all four criteria. Large and long-lived by measurement; one maintainer for June to December (second contributor only Feb to May); mostly model-written by inference from the loop configuration and artefacts (trailers prove only 19%).

## What the project is

- Purpose (README.md@9fd66c6a lines 11-15): "a distributed, CQRS and DDD-ready event sourcing framework"; domain logic is a pure `Handle(Command, State?) -> DomainResult` plus `Apply(Event)`.
- Main parts (`src/`@9fd66c6a): Contracts, Client, Server (actors, persistence), Gateway, DomainService SDK, RestApi.Generators (Roslyn), SignalR, Aspire/AppHost/ServiceDefaults, Admin (Abstractions, Server, Server.Host, UI, Cli, Mcp), Operations, PayloadProtection (+AzureKeyVault), Testing and Testing.Integration. 14 NuGet packages are listed in `tools/release-packages.json`.
- It sits in an umbrella of sibling repositories pinned as root-declared submodules under `references/` (Tenants, AI.Tools, Commons, Builds, FrontComposer, PolymorphicSerializations, Memories, Platform, McpCli, CiCd) (`.gitmodules`@9fd66c6a). CI, release and the shared agent baseline live in sibling repos (Hexalith.CiCd, Hexalith.Builds, Hexalith.AI.Tools).
- Product phase at HEAD: "Phase 4 Implementation Readiness Recovery": 9 epics, 147 stories; 101 done, 33 backlog, 11 in progress, 2 in review at the 2026-12-04 migration (`_bmad-output/migration-v6-v7/migration-v6-v7.md`@9fd66c6a "Results and verification").

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Maintained |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Agent entry files (3 identical copies, same blob `07815caf`) | `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md` | Org-wide baseline: pointer to shared instructions, git and commitlint preflight, CI/CD ownership block | 138 lines each | AGENTS.md 2026-02-21 (`66999dbd`); CLAUDE.md 2026-03-01 (`0e587738`) | 2026-12-08 (`442e7ad4`, github-actions bot) | Owner, then a CiCd bot that writes a marked block | Yes |
| Org-shared instructions | `references/Hexalith.AI.Tools/hexalith-llm-instructions.md` (+ git, state, ux, mcpcli-migration topical files) | Stack, DDD layering, C# rules, testing, Git, CI/CD for all Hexalith repos | 391 lines (21,289 bytes) | 2026-06-17 (AI.Tools `ba10958`) | 2026-11-22 | Owner + agents | Yes (28 commits) |
| Project context | `_bmad-output/project-context.md` | 56 "unobvious" repo rules for agents (frontmatter `rule_count: 56`, `optimized_for_llm: true`) | 117 lines | 2026-05-10 (`63655305`); recreated 2026-06-02 | 2026-11-25 | BMAD `bmad-project-context` skill + owner | Yes, stable 109-123 lines |
| Skills | `.agents/skills/` (53 dirs) with symlink mirrors in `.claude/skills`, `.grok/skills`; copies in `.github/skills`, `.opencode/skill`, `references/.agents` | BMAD method skills (agents PM/architect/dev/UX/TEA, build, review, retrospective, loop sweep), Aspire, Playwright, `/pushall` | .agents 136,801 lines / 888 files; references/.agents 128,883 lines | 2026-02-11 (`1177fc7e`) | 2026-12-07 | Vendor installs (BMAD 6.8 to 7.2.1) + owner | Yes |
| BMAD config/customisation | `_bmad/`, `_bmad/custom/bmad-build.toml` | Method config; `persistent_facts` injected into every `/bmad-build` run | 27 files, 14,335 lines | 2026-02-11 | 2026-12-07 | Installer + owner | Yes |
| Loop runner policy and decisions | `.bmad-loop/policy.toml`, `.bmad-loop/decisions.json`, `.bmad-loop/bmad_loop_hook.py`; hooks in `.claude/settings.json`, `.codex/hooks.json` | Autonomous dev/review loop: review cycles, token budget, adapters, deferred-work sweep | policy 170 lines; decisions 84 DW answers | 2026-07-05 | policy 2026-12-04; decisions 2026-09-06 | Owner + tool | Policy yes; sweep decisions dormant since 2026-09-06 |
| Status board (v6) | `_bmad-output/implementation-artifacts/sprint-status.yaml` | Per-story status, epic status, retrospective action items, dense dated comments | 748 lines | 2026-02 (re-generated 2026-07-05) | 2026-12-07 | Agents (903 commits touch it) | Still edited, though declared non-authoritative after 2026-12-04 |
| Status board (v7) | `_bmad-output/initiative-eventstore/tickets/` (`tickets.toml`, per-epic files, 119 `*-plan.md`) | Ticket queue; epics list `covers = [R..]` requirement IDs; `tickets.py next` | 143 files | 2026-12-04 (`b49fb8e3`) | 2026-12-09 | Migration + agents | Yes, the declared live board |
| Initiative | `_bmad-output/initiative-eventstore/initiative-eventstore.md` | Outcome, 56 requirements R1-R56, "Done when", dated Decisions, open action items | 122 lines | 2026-12-04 | 2026-12-06 | Agent | Yes |
| PRD | `_bmad-output/initiative-eventstore/prd-eventstore/prd-eventstore.md` (+ compatibility copy `planning-artifacts/prd.md`) | FR1-FR37, NFR1-NFR19, MVP scope, §11 traceability, §11.4 gate table, §12 owed refinements (OR-n) | 833 lines | 2026-07-05 | 2026-11-29 | Agent (BMAD PM) with owner approvals | Yes (84 commits) |
| Architecture spine | `.../architecture-eventstore/architecture-eventstore.md` | 36 decisions AD-1..AD-36, all `[ADOPTED]` | 628 lines | 2026-07-05 | 2026-11-29 | Agent (BMAD architect) | Yes |
| Epics | `archive-v6/epics.md` (+ copy `planning-artifacts/epics.md`) | Story slicing and acceptance criteria | 8,318 lines | 2026-07-05 | 2026-12 | Agent | Frozen as archive after v7 |
| Story specs | `_bmad-output/implementation-artifacts/spec-*.md`, `*-plan.md` | Per-story Intent (frozen human block), Boundaries, I/O matrix, Code Map, Tasks, Review Triage Log, Verification | 209 `spec-*.md` plus 22 numbered story files in `implementation-artifacts/`; 119 v7 `*-plan.md`; largest spec 5,287 lines | 2026-02 | 2026-12-09 | Agents; owner decisions recorded inline | Yes |
| Deferred-work ledger | `_bmad-output/initiative-eventstore/deferred-work.md` (symlinked from `implementation-artifacts/deferred-work.md`) + `deferred-work-archive.md` | DW-n items with origin, source_spec, severity, status, resolution | 7,248 lines, 552 DW entries (280 open); archive 1,740 lines, 188 entries | 2026-03-26 (`9953bbbf`) | 2026-12 | Review agents; sweep | Yes (573 commits) |
| Sprint-change proposals | `_bmad-output/initiative-eventstore/sprint-change-proposal-*.md` (76 compatibility copies in `planning-artifacts/`) | Course corrections with owner approval, impact on PRD/arch/epics | 93 files | 2026-06 | 2026-12 | Agent (BMAD correct-course), owner approval | Yes |
| Readiness reports, PRD validations, memlog | `implementation-readiness*.md`, `prd-eventstore-2026-07-05/validation-*`, `.memlog.md` | Check plan against PRD/architecture; record decisions | readiness 52 lines; memlog 84 lines | 2026-07-05 | 2026-11-29 | Agent | Episodic |
| Retrospectives | `implementation-artifacts/epic-{D,1,2,3,6}-retro-*.md` | Findings with sources; action items appended to sprint-status | Epic 3 retro 878 lines | 2026-07-05 | 2026-10-10 | `bmad-retrospective` agent, owner facilitated | Last retro 2026-10-10 |
| Boundary and compatibility inventories | `docs/architecture/dapr-infrastructure-inventory.yaml` (1,143), `dapr-infrastructure-exceptions.yaml` (240), `compatibility-baselines/*.json` (6 files, about 4,200 lines) | Machine-checked ownership/boundary and public-surface baselines | as listed | 2026-11 | 2026-12-07 | Agents | Yes |
| Brownfield docs | `docs/brownfield/` (12 files) | Agent-generated project scan after the June reset | about 1,600 lines | 2026-06-02 (`ce096e79`) | 2026-12-01 | Agent | Occasionally |
| FR doc traceability | `docs/fr-traceability.md` | FR1-FR63 of an earlier documentation PRD mapped to doc pages, COVERED/PARTIAL/GAP | 183 lines | 2026-03-02 | 2026-03-10 | Agent | No (stale since March) |
| Commit hygiene gates | `.husky/pre-commit` -> `scripts/check-committed-files.sh`; commitlint in CI | Reject committed evidence and files >1 MiB; Conventional Commits | small | 2026-10-23 | 2026-12-08 | Owner/agents; CiCd | Being moved (PR #443 retires Husky) |
| CI | `.github/workflows/{ci,qualification,release}.yml` calling `Hexalith.Builds` reusable workflows | Build/test, nightly qualification, dispatch-only release | 3 files | 2026-02 | 2026-12-08 | Hexalith.CiCd bot since `442e7ad4` | Yes, centrally owned |
| CodeRabbit config | `.coderabbit.yaml` | Path-specific review instructions | 40 lines | 2026-04-01 (`b072c082`) | same | Owner | Inferred inactive: no coderabbit comment or review on any of 27 sampled PRs |
| Issues | 14 issues | Mostly "approval records" for the retired seal process | 14 | 2026-04 | 2026-12-08 | Owner | Marginal |

## How work flows

Sizing and hand-out. Work is planned top-down by BMAD agents: PRD (FR/NFR) -> architecture decisions (AD-n) -> epics/stories (`epics.md`, 8,318 lines) -> one spec per story. Stories are split when large (6.5 -> 6.5a-6.5d; Story 4.8 delegated to 4.9-4.15, migration record "Scope and decisions"). The loop runs one unit at a time (`max_parallel = 1`, "parallel fan-out unbuilt"), with `max_review_cycles = 3`, `max_dev_attempts = 2`, `max_tokens_per_story = 2000000`, `session_timeout_min = 180` (`.bmad-loop/policy.toml`@9fd66c6a). Dev runs on Codex, review on Claude Opus ("fresh context, different LLM recommended", `sprint-status.yaml`@9fd66c6a header). The owner also runs manual `/bmad-build` sessions and several concurrent sessions: the evidence-simplification spec orders work "in the isolated worktree ... (a concurrent session commits to `main`)" (`spec-evidence-storage-simplification.md`@9fd66c6a), and a root-level file records Codex agents negotiating ownership across repos ("Our existing Prep agent owns ONLY isolated /tmp/...", `.codex-platform-release-coordination-20261112.txt`, added in `9aba65a5`, 2026-11-12, subject "fix: story 87").

Doing and reviewing. Each spec has a frozen Intent block plus agent-maintained sections. Review is multi-lens and done by agents in local sessions: "Blind hunter", "Edge-case hunter", "Verification gap", "Acceptance auditor" prompts (138 files mention blind hunter); triage tables classify each finding Patch / Deferred / Rejected with evidence. Findings that are deferred become DW-n entries in the ledger. GitHub review is absent: none of 27 sampled PRs has a human review; one has `github-advanced-security[bot]` and `cursor[bot]` comments (#380).

Merging and closing. Until 2026-11-29, "high-risk" stories closed through custom seal machinery (issue-comment JSON approvals, 24-hour cooldown, per-story Python adapters). Since then: PR + required green CI on the exact SHA + maintainer approval, with verification commands, pass/fail counts, SHA and CI link recorded in the spec (`_bmad/custom/bmad-build.toml`@9fd66c6a). Many merges still land as local merges by the `/pushall` skill (270 commits mention pushall; 396 merge commits).

### Unit of work 1: Story 2.18 (audit finding to merged PR)

1. Intent: owner-approved repository audit, finding 2 "Query validators ... a later projection lookup can attach revision 2's tag to revision 1's payload" -> "New 2.18" (`sprint-change-proposal-2026-11-20.md`@9fd66c6a, "User approved the seven-finding sprint plan on 2026-11-20").
2. Spec: `spec-2-18-bind-conditional-queries-to-the-returned-representation.md` created 2026-11-28; frozen Intent with "Decisions (owner, 2026-11-28): Option B ... Keep full spec"; Boundaries required `python3 -B tools/validate-phase-4-story-completion.py` and forbade writing `status: done` directly.
3. Agent work and review: 599-line spec with 10 "Code Review Pass" sections (2026-11-28 to 2026-12-01); triage table rows "Blind 1..12", "Edge 1-2", "Verification 1-2" with Patch/Deferred/Rejected.
4. Seal: issue #410 (https://github.com/Hexalith/Hexalith.EventStore/issues/410) demanded "Four separate unedited JSON approval comments from `github:jpiquot` ... at or after 2026-11-30T04:07:54Z". The governance proposal says the product fix was "~80 lines of C#" while completion tooling was "~700+ lines" and "most review findings on `f8e9662cb` were defects in the gate tooling itself" (`sprint-change-proposal-2026-11-29.md`@9fd66c6a §1).
5. Merge: PR #412 (https://github.com/Hexalith/Hexalith.EventStore/pull/412) "close story 2.18 after the eighth review pass", +46/-6, merged 2026-12-01 with zero reviews and zero comments; landed on main via `/pushall` merge `e9af94c8`; #410 closed "as superseded".
6. Follow-up: PR body "2 patches applied, 3 deferrals already in `deferred-work.md`, 14 rejections with evidence".

### Unit of work 2: DW-10 (CI failure to deferred item to sweep to fix)

1. CI failure run 29738838856 -> `spec-gh-29738838856-fix-ci-cd.md` (2026-07-20). Blind-hunter review of the fix deferred "Pin the live-sidecar PostgreSQL image by digest".
2. Ledger: migrated to DW format on 2026-08-30 (`origin: migrated from legacy ledger ("Deferred from: live-sidecar PostgreSQL image pull CI fix (2026-07-20)")`, `deferred-work-archive.md`@9fd66c6a).
3. Sweep decision by the owner: `"DW-10": {"answered_at":"2026-08-28","effect":"build","intent":"Pin one reviewed PostgreSQL digest everywhere and add synchronized rotation governance."}` (`.bmad-loop/decisions.json`@9fd66c6a).
4. Spec `spec-postgres-image-governance.md` (created 2026-08-27, status done) -> PR #355 / commit `83b32fcf` (2026-08-30) -> DW-10 `status: done 2026-08-31`, `archived: 2026-09-18`, resolution "`.github/workflows/integration.yml:80` pulls PostgreSQL by immutable sha256 digest".
5. Afterlife: `integration.yml` was deleted on 2026-12-08 by the CiCd bot (`442e7ad4`), so the archived resolution now points at a file that no longer exists.

## Findings by problem

### P1 Cannot tell what is done

What they do. A single YAML board per phase, `sprint-status.yaml`, with explicit status vocabulary (backlog, ready-for-dev, in-progress, awaiting-operator, review, done) and retrospective action items in the same file; every non-trivial row carries dated comments explaining why it is in that state, with commands, counts, SHAs and CI run IDs (for example row 2-16: "CI green on run 42288133749 (23252aef5). Code review 2026-11-06: 3 test patches applied, 178/178 locally"). Since 2026-12-04 a v7 ticket tree with `tickets.py` board/next commands and per-epic `covers` lists.

Evidence. 903 commits touch `sprint-status.yaml`; 748 lines at HEAD, of which most are comments. The migration verified "The v7 status report matches the old sprint exactly: 101 done, 33 planned, 11 in progress, and two in review" (`migration-v6-v7.md`@9fd66c6a).

Cost and where it breaks. "Done" is not trustworthy without the comments: rows say e.g. "3-15 ... done" followed by "Caveat: both owner roles resolve to one authenticated account and the Test Architect record is self-attested, so 3/3 is not three-party review" (`sprint-status.yaml`@9fd66c6a). Status and spec disagreed repeatedly: "Corrected 2026-09-09 ... The row read 'done' while spec-4-7 frontmatter records status: 'in-progress' ... nothing caught the drift"; the migration found four stories whose plan state disagreed with the board (1.10 blocked vs done, 3.13 in-progress vs done, 3.19 done vs in-progress, 5.4 in-review vs done). At HEAD the two boards diverge again: my comparison of ticket-plan `status` against `sprint-status.yaml` shows 5.5 done vs in-progress, 5.14 built vs in-progress, and plans for 3.17 (built), 3.18 (done), 5.6 (done), 7.2 (in-review), 5.16 (built, new) whose v6 rows still say backlog or do not exist; yet the v6 file was still edited on 2026-12-07 (`6006f014`). Problem visible: yes.

### P2 A fix keeps coming back

What they do. Encode each recurring lesson as a guardrail test and a rule in `project-context.md` with a retro ID (e.g. "`Guid.TryParse` on `messageId`... is FORBIDDEN ... (Epic 2 retro R2-A7; enforced by `ProtectedIdentifierGuidParserAuditTests`)"; header handler "AD-18; enforced by a guardrail test"). Both tests exist: `tests/Hexalith.EventStore.Server.Tests/Governance/ProtectedIdentifierGuidParserAuditTests.cs` and `tests/Hexalith.EventStore.Client.Tests/Registration/DaprRoutingHeaderOwnershipGuardTests.cs`@9fd66c6a.

Evidence of recurrence. Files most touched by `fix` commits are release/CI governance, not product: `docs/ci.md` 68, `ReleasePackageManifestTests.cs` 47, `release.yml` 33, `ci.yml` 31, `ContainerPublishingGovernanceTests.cs` 29 (`git log -i -E --grep='^fix' --name-only`, excluding `_bmad-output` and the submodule pointers under `references/`, which fix commits touch more often still). 25 `spec-gh-<run>-fix-ci-cd*.md` specs, 33 of 37 `spec-gh-*` added in July-August. The Epic 3 retro names the pattern: "guards that are green by construction rather than by observation. Seven distinct instances" and "the project's own memory records this as a recurring pattern across stories 3.3, 3.4, 3.6, 4.3 and 4.5" (`epic-3-retro-2026-09-07.md`@9fd66c6a lines 595-607, 800-808). 172 commits match revert/regress/again/still; two explicit reverts restore earlier evidence states (`67f44fdc` 2026-09-19, `dfc0ac55` 2026-09-13).

Response. The CI churn was ended structurally, not by more tests: CI moved to Hexalith.CiCd (`442e7ad4`, 2026-12-08, 20 of 22 workflow files deleted, -2,441 lines) with the rule "Do not write tests that assert workflow YAML text" and "Checks of CI itself, agent tooling, story evidence or workflow YAML do not belong in module CI" (`CLAUDE.md`@9fd66c6a lines 114-120). Retro lesson A19 "falsify by observation" remains `status: open`.

### P3 Deferred things vanish

What they do. One canonical ledger of numbered items (DW-1..DW-552), each with `origin`, `source_spec`, `location`, `severity`, `reason`, `status`, `resolution`; done items are moved to `deferred-work-archive.md` leaving a stub; a "sweep" mode in `bmad-loop` triages open items and asks the owner per item (build / keep-open); a review-budget cap converts "reviewer still wants another pass" into a DW entry instead of losing it (DW-1..DW-5, origin `review-budget-followup`).

Evidence and growth (lines / DW headings / open, sampled at month ends with `git show <rev>:<ledger>`):

| Date | Lines | DW entries | Open |
| --- | --- | --- | --- |
| 2026-05-31 | 893 (free-form "[OPEN] W1-WS1 ... next-review-date") | 0 | n/a |
| 2026-06-15 | 1 (wiped by "Remove BMAD", `549c3556`) | 0 | 0 |
| 2026-07-31 | 794 | 4 | 1 |
| 2026-08-31 | 1,853 | 5 | 2 |
| 2026-09-15 | 4,558 | 519 | 351 |
| 2026-10-31 | 6,421 | 545 | 364 |
| 2026-11-30 | 7,024 | 553 | 280 |
| 2026-12-09 | 7,248 | 552 | 280 |

At HEAD: 280 open, 269 done (188 archived), 3 accepted; 12 high, 58 medium, 51 low severity among entries that state one; 479 entries came from the legacy free-form ledger migrated by `3f42259f`/`e79f4672` (2026-08-27/28) and `44b79719` (2026-09-06). Open entries by origin: 233 legacy, 47 new.

Where it breaks. The first ledger (Feb-May, with "next-review-date: 2026-06-15" fields) was deleted wholesale with the BMAD reset on 2026-06-02 and those items were not carried into the new ledger (the post-reset ledger restarts at DW-1 on 2026-07-07). Sweep decisions stop on 2026-09-06 (84 answers: 62 build, 22 keep-open) and `[sweep] auto = "never"`. Bundled cleanup specs stall: `spec-next-six-deferred-items{,-2,-3,-4}.md` and `spec-next-seven-deferred-items.md` all `created 2026-11-25`, `status: in-progress` at HEAD; four `spec-five-*-fixes.md` `in-review` since 2026-11-22/23. Retro action items are tracked in `sprint-status.yaml` but eight from Epic 3 (2026-09-07) and five from Epic 6 (2026-10-10) are still `open`, now copied as "Action item:" lines into `initiative-eventstore.md`. Archive resolutions point at deleted files (DW-10 -> `integration.yml:80`). Problem visible: yes; the ledger keeps items from vanishing but the open count has stayed near 280-366 for three months.

### P4 The instructions keep growing

What they do. Layering and relocation: three identical thin entry files -> org-shared `hexalith-llm-instructions.md` (391 lines, "Keep it self-contained ... Never link to the agent-instruction entry points that already point here") -> topical files -> repo `project-context.md` (117 lines, "Keep this file lean ... Remove rules that become obvious over time") -> skills loaded on demand. A bot-owned marked block (`<!-- hexalith-cicd:begin -->`) is injected and protected by `.claude/settings.json` deny rules.

Evidence. `CLAUDE.md` size over time: 118 (2026-03-01) -> 199 (2026-04-26) -> 293 (2026-07-07) -> 15 (2026-07-08, `1eeb4842` "docs: add AI assistant repository instructions", -547 lines across AGENTS/CLAUDE) -> 65 (2026-07-17) -> 87 (2026-08-02, commitlint rules) -> 138 (2026-12-08, CiCd block). The removed content did not disappear: the AI.Tools shared file went 28 (`c120a32`, 2026-07-05) -> 38 (`b7c4081`) -> 369 lines (`485d0aa`, 2026-07-06), and was 380 at `6eca284` on 2026-07-08. Combined always-read text at HEAD is about 138 + 391 + 117 = 646 lines plus whichever topical files apply.

Cost. Vendor skill copies dominate size: `.agents/` 136,801 lines and a second copy under `references/.agents/` 128,883 lines; the v7 migration removed "34 retired skill IDs (102 local copies)" (`migration-v6-v7.md`). Rules also leak into persistent facts injected into every run (`_bmad/custom/bmad-build.toml`) and into review prompts that embed project-context text (`review-prompts/story-4-7-chunk-1-acceptance-auditor.md` line 645). Problem visible: yes, but controlled by moving text up a level rather than deleting it.

### P5 Cannot tell which part a change belongs to

What they do. Ownership is written as architecture decisions and machine-readable inventories: AD-2 "Domain Modules Stay Domain-Centric", AD-3 "Gateway Is The Command And Query Policy Boundary", AD-34 "Infrastructure Operations Are Dapr-Qualified"; `docs/architecture/dapr-infrastructure-inventory.yaml` (1,143 lines) and `dapr-infrastructure-exceptions.yaml` (240) evaluated by `tests/.../Packaging/DaprInfrastructureBoundaryEvaluator.cs`; public-surface baselines in `docs/architecture/compatibility-baselines/*.json`. Specs carry a "Code Map" section listing the files and line ranges to touch. Cross-repo ownership is explicit in the board ("EventStore supplies requirements/assertions; Platform owns concrete profile execution", `sprint-status.yaml` row 3-21) and in the CiCd block ("Hexalith.CiCd owns `.github/workflows/**` ... Propose policy changes in Hexalith.CiCd").

Where it breaks. The Epic 3 retro: "No single story's session saw both sides" of the 3.13/3.14/3.15 boundary, producing two `canonical_bytes` implementations (`epic-3-retro-2026-09-07.md` lines 254-272, 605-607). Problem visible: partly.

### P6 Decisions do not persist

What they do. Several decision stores, each with a declared owner: AD-1..AD-36 all `[ADOPTED]` in the architecture spine; dated "Decision:" bullets in `initiative-eventstore.md`; `.memlog.md` entries tagged `(decision)`, `(decision by assistant)`, `(override by assistant)`, `(change)`; owner decisions in each spec's frozen Intent ("Decisions (owner, 2026-11-28)"); 93 sprint-change proposals with `status: approved` and `approved_date`. Ownership of truth is itself recorded: "The PRD owns functional and non-functional requirement intent ... architecture owns decisions and invariants, UX owns interaction governance, and epics owns slicing and sequencing" (`.memlog.md`@9fd66c6a).

Where it breaks. Decisions are reopened often and quickly. Evidence storage was "approved 2026-10-21" and superseded on 2026-10-23 (`spec-evidence-storage-simplification.md`: "Supersedes Stories 3.22/3.23 and the architecture/PRD 'Evidence storage (approved 2026-10-21)' paragraphs"). The assurance model changed three times: second-identity approval -> "Solo-Maintainer Assurance Control" (2026-09-26) -> retired for PR+CI (2026-11-29). Readiness verdict: READY (2026-08-01) -> FAIL (2026-10-06, 2026-10-15) -> CONCERNS -> PASS on the same day 2026-11-29. PRD §1: "Readiness re-opens whenever FR or NFR text changes, an epic retrospective is rejected, or a proposal alters scope. All three later occurred." The memlog (`_bmad-output/initiative-eventstore/.memlog.md`@9fd66c6a lines 29-46) shows the agent making product decisions ("decision by assistant: Defined MessageId contract versions ..."), some of which the owner later retired: the line 44 decision that gates "enumerate and classify every mandatory gate in a versioned matrix" was removed with `phase-4-gate-risk-matrix.json` in `0eaa531a`. Problem visible: yes.

### P7 The product drifts from the intent

What they do. Intent is written as a PRD with numbered FR/NFR and stable clause IDs, a §11 FR-to-epic/story table, and a §11.4 gate table with "Current result and blocking effect" per gate; readiness assessments compare PRD, architecture, UX and epics; owner-commissioned repository audits produce new stories (`sprint-change-proposal-2026-11-20.md`); specs freeze the human intent block.

Evidence of drift and correction. Story 6.6: "Story 6.6 has run for five days ... without meeting any acceptance criterion ... ~207 files, ~22.7k lines; ~20k lines never run in a live system ... 13 'Dapr logical' models written in 5 days ... Delivered capability: None"; root cause: "a 1.28 MB normative design ... goes far beyond the PRD", and the rescope returns to "What the PRD actually asks for" (FR33-C6: three items) (`sprint-change-proposal-2026-10-09.md`@9fd66c6a). The trigger quote is the owner's: "seems over-engineered; many iterations taking hours without being able to complete". First-attempt code was retired "with their private tests" (`archive/story-6-6-first-attempt/README.md`). Governance drift: model-written PRD gates required "an authenticated second identity independent from the author", which could never pass on a solo project, so "G-READINESS can therefore never compute READY" (discovered 2026-09-26, two and a half months after the PRD). Problem visible: yes, and the PRD comparison is how it was caught.

### P8 Documents drift from the code

What they do. Byte-pinned planning artefacts with SHA-256 tables in readiness reports; guard tests over docs (`Tier-1 doc contracts` spec `spec-gh-29195132839-fix-tier-1-doc-contracts.md`); compatibility copies at old paths so links and pinned bytes survive migrations; migration verifies "200 compatibility paths still expose the original bytes".

Checks I made at HEAD:
- `project-context.md` says the MediatR order is fixed "Authorization → Logging → Validation"; `src/Hexalith.EventStore/Extensions/ServiceCollectionExtensions.cs` lines 487-490 register Authorization -> RouteCatalogEligibility -> Logging -> Validation. Minor drift (order of the three still holds; a fourth behaviour is undocumented).
- `project-context.md` says "Release on merge to main: test → pack → publish 14 packages"; `release.yml`@9fd66c6a is `workflow_dispatch` only and `CLAUDE.md` says "Releases follow the centrally scheduled nightly process". Stale. The 14-package count matches `tools/release-packages.json`.
- `project-context.md` cites "the required `live-sidecar` CI job" in `integration.yml`; that workflow was deleted on 2026-12-08 (`442e7ad4`). Stale.
- `README.md` line 8 badge points to `docs-validation.yml`, deleted 2026-06-02 (`76368f95`). Stale for six months.
- `docs/community/roadmap.md` (last changed 2026-03-21) says current focus is "completing Epic 13", a numbering abandoned in the June reset. Stale.
- `docs/fr-traceability.md` "Last reviewed: 2026-03-10" maps FR1-FR63 of a `prd-documentation.md` that no longer exists at HEAD. Stale.
- PRD frontmatter `implementation_readiness_status: ready`, `result: pass`, while §1 still says "The current verdict is stated in §0 ... the 2026-11-29 implementation-readiness assessment (`CONCERNS`)". Internal contradiction.
- Story records versus board: four conflicts found by the migration; new conflicts at HEAD (see P1).

Cost. Reconciliation is a recurring activity of its own: "sprint-change-proposal-2026-11-29-artifact-reconciliation.md", "spec-3-15-tracker-reconciliation.md", retro AGG-5/AGG-6/AGG-11 (renumbering left action items pointing at a different story; spec pins a Builds commit the release caller no longer uses). Problem visible: yes.

### P9 Work is badly sized or handed out

What they do. Loop limits (3 review cycles, 2 dev attempts, 2M tokens per story, 180-minute session timeout), one unit at a time, story splitting (6.5a-d), worktrees for side tasks, owner-decided rescopes.

Evidence of sizing failures. Story 6.6 (five days, nothing delivered, above). Story 2.18: ~80 lines of product C# against ~700 lines of completion tooling and 10 review passes. Story 3.13: "roughly 188,000 added lines of review transcript, all from Story 3.13" (`epic-3-retro` AGG-10). Specs reach 5,287 lines (`spec-event-versioning-upcasting.md`). Hand-off losses: "Story 3.16 belongs to Epic 3 but was never tracked, so the completeness gate could not see it" (AGG-1); "Six of sixteen stories have zero commits naming them" (AGG-4); concurrent sessions coordinate through a committed text file (`.codex-platform-release-coordination-20261112.txt`). Problem visible: yes.

### P10 Cannot trust the output

What they do. Cross-vendor review (dev Codex, review Claude Opus); four named review lenses; triage tables with Patch/Deferred/Rejected and evidence; "Verify CRITICAL findings before accepting (false-positive CRITICALs are expensive — R1-A8 verification-command rule)" and "Honest severity ... don't overstate" in plans; "Proof = the repo's tests + CI. A story/spec records the commands run, pass/fail counts, commit SHA and CI run link — nothing else" (`project-context.md`); `TreatWarningsAsErrors`, guardrail tests, retro rule "Every finding below carries a source reference. Claims that could not be tied to a file, line, commit, or command result were dropped" (`epic-3-retro`).

Evidence the output needed it. An agent flipped a tracker row in an unrelated test commit: "Commit c83cc4c3 flipped this row 'backlog' -> 'done' in a test-only change whose subject and body never mention a status change" (`sprint-status.yaml` row 5-3; verified: `c83cc4c3` 2026-09-07 "feat(tests): add tests for access token retrieval ..." changes `5-3-...: backlog` to `done`). Tautological guards (Epic 3 retro). Trust machinery overshot: 56,916 committed evidence files (7.4 GB) and "about 30k lines of validators, seals and closure tests exist only to re-verify it" (evidence spec); 17,345 lines of Phase 4 seal tooling. Both were removed (P11, Tried and abandoned). Problem visible: yes.

### P11 Overwhelm over time

What they do. Periodic course corrections written as sprint-change proposals that explicitly weigh ROI for a solo maintainer; two large simplifications; a full reset; a v6 to v7 migration that consolidated the board.

Evidence. 2026-06-02: "Remove BMAD" deleted 3,754 files / 917,873 lines including all planning output (138 stories in 22 epics all `done`) and the same day reinstalled BMAD 6.8.0 and generated brownfield docs (`549c3556`, `0bfd4989`, `ce096e79`); the commit message is only "Remove BMAD". 2026-10-23: "Problem: Committed evidence ... 56,916 files, 7.4 GB ... dominates checkout size and Git history" -> removed in `6a0b6441` (57,391 files, 75,678,701 deleted lines). 2026-11-29: "imposes negative ROI on a single-maintainer repository ... 17,345 lines across 26 files" -> `0eaa531a` (-17,657 lines). 270 `/pushall` commits and 99 commits titled only "fix: story N" or "fix: eventstore" (56 in October, 37 in November) suggest bulk syncing under load. Retros stopped after Epic 6 (2026-10-10); epics 4, 5, 7, 8 retros "optional". Problem visible: yes; the owner repeatedly pays a large one-off cleanup.

### P12 Document sprawl

Evidence. 1,103 tracked files and 326,978 lines under `_bmad-output/`; 93 sprint-change proposals plus 76 compatibility copies; two PRDs (identical except path rewrites, `git diff --stat` 146/145 lines), two architecture files, two epics files; dated folders `prd-eventstore-2026-07-05/` (92 files) and `architecture-eventstore-2026-07-05/` (87 files); `archive-v6/` (116 files); investigation, review-prompt, review-transcript and "bmad-build-auto-result" files alongside specs. The owner's own "single place to look" is now `initiative-eventstore.md` plus `tickets.py`, with dated "Decision: 2026-12-06 — Keep [X] ... not a second governing architecture" lines that declare which copy is authoritative. The evidence policy limits one kind of sprawl mechanically: `scripts/check-committed-files.sh` rejects `_bmad-output/**/evidence/` and files over 1 MiB. Problem visible: yes.

### Other: Commit history is not usable as provenance

"The 48 attributed non-merge commits touch zero files under `src/`" and "Story keys exist in `sprint-status.yaml` ... but are not required in commit subjects" (`epic-3-retro` AGG-4); action A16 "Require the story key in commit subjects" is still `open`. Instruction files instead invest in commit-message format (commitlint preflight, `CLAUDE.md` lines 49-79), not in story linkage. 11 commits carry a `Story-Key:` trailer.

## Intent and status: the hypothesis

Found, in a heavy form, and it partly worked.

- Wishes written down: PRD with FR1-FR37, NFR1-NFR19, stable clause IDs (§7.1), MVP scope and non-goals (§9), success metrics (§10); initiative file restates them as R1-R56 with "Outcome" and "Done when: The accepted MVP scope meets the PRD §10 success metrics and traceability gates in §11".
- Checked against plan and product: §11.1 maps each FR to epic and owning stories; §11.2 maps high-risk NFRs to stories; §11.4 is a gate table (G-OQ8, G-TENANT, G-STATUS-ID, G-APPEND, G-NFR8, G-COMPAT, G-AUTH-HOSTS, G-RUNTIME-PARITY, G-PUBLICATION-AUTH, ...) with "Required evidence and validation", "Evaluator and approval", "Current result and blocking effect". Implementation-readiness assessments check bidirectional traceability ("Every FR1–FR37, NFR1–NFR19, and UX-DR1–UX-DR42 traces forward ... with zero orphan requirements", `implementation-readiness.md`@9fd66c6a). In v7, each epic in `tickets.toml` lists `covers = ["R1", ...]` and "the ticket CLI reports clean coverage for 56 requirement IDs across all nine epics" (migration record). Repository audits (2026-11-20) check the product against claims ("'Any store/broker, zero-code swap' overstates evidence").
- Where it worked: the PRD comparison is what exposed Story 6.6's over-build and allowed a rescope to three PRD items; the 2026-07-05 readiness run found that no standalone PRD existed ("the original epic plan contained FR1-FR35 and NFR1-NFR18, but no standalone PRD existed for PRD-to-epic traceability", PRD §0) and produced one.
- Where it failed: the checklists were made executable and then grew their own maintenance burden. Epic 9 ("Phase 4 Gate Decisions Are Machine-Enforced And Approved At A Declared Assurance Level") built planning-baseline manifests, a clause ledger validator and an MVP-coverage validator (Stories 9.3-9.5) and seal workflows; all retired on 2026-11-29 "replaced by normal BMAD planning reviews, story specs, and CI verification". The gate table remains, with five rows struck through as RETIRED. Readiness flips (READY -> FAIL -> CONCERNS -> PASS) show the check is sensitive to document edits more than to product change.
- Status display today: per-gate "current result" cells in PRD §11.4, row comments in `sprint-status.yaml`, and the v7 ticket board. No single generated dashboard was found; status is read from text.

## Instruction files in detail

| Date | Commit | CLAUDE.md lines | AGENTS.md lines | copilot-instructions lines | Event |
| --- | --- | --- | --- | --- | --- |
| 2026-02-21 | `66999dbd` | - | 60 | - | AGENTS.md first appears |
| 2026-02-26 | `d115bde8` | - | 94 | - | "Add Cursor Cloud specific instructions" (author: Cursor Agent) |
| 2026-03-01 | `0e587738` | 118 | 94 | 58 (BMAD-generated) | |
| 2026-03-13 | `7532c118` | 121 | 94 | 0 (deleted by "BMAD") | |
| 2026-04-26 | `9bde0a40` | 199 | 99 | - | retro clean-ups added rules |
| 2026-06-02 | `a77c5779` | 243 | 119 | - | after reset |
| 2026-06-17 | `ecca2ded` | 267 | 125 | - | |
| 2026-07-07 | `0269cb83` | 293 | 282 | - | peak; 23 sections (build, test, packaging, code review, commit messages, CI) |
| 2026-07-08 | `1eeb4842` | 15 | 15 | 15 | content moved to AI.Tools `hexalith-llm-instructions.md` (28 -> 369 lines on 2026-07-06, AI.Tools `485d0aa`; 380 at `6eca284` the same day as this cut) |
| 2026-07-17 | `4ee739d6` | 65 | 65 | 65 | three files converge to one normalized text |
| 2026-08-02 | `7854f8e5` | 87 | 87 | 87 | commitlint preflight for LLM-authored messages |
| 2026-12-08 | `442e7ad4` | 138 | 138 | 138 | Hexalith.CiCd bot inserts marked CI/CD block |

Structure at HEAD (`CLAUDE.md`@9fd66c6a): "Required Hexalith LLM Baseline" (locate and read the shared file; "If no permitted location exists, stop and report the missing baseline as a blocker"), "Working in a Repository", "Agent Skills" (never load skills from `references/`), "Git and Submodules", "Git Message Preflight" (treat every subject and PR title as "an untrusted Git history candidate" and validate with commitlint), "Shared Entry Points" ("Keep repository-specific instructions in repository documentation or configuration, not in these universal entry points"), and the bot-owned `hexalith-cicd` block (ownership, forbidden files, "When CI fails, fix the product code ... If the pipeline is defective, report the failure ... without working around it", no `[skip ci]`).

Layering: entry file (138) -> `references/Hexalith.AI.Tools/hexalith-llm-instructions.md` (391; sizes over time 5 -> 28 -> 38 -> 369 -> 380 -> 308 -> 335 -> 347 -> 332 -> 345 -> 387 -> 391, AI.Tools history) -> topical files (`hexalith-git-instructions.md` 4,785 bytes, `hexalith-state-instructions.md`, `hexalith-ux-instructions.md`, `hexalith-mcpcli-migration-instructions.md` 17,932 bytes) -> `_bmad-output/project-context.md` (117; history 121-123 before reset, 109-117 after) -> skills and `persistent_facts`. How it stays small: by relocation to the org level, by a "repository-specific rules go elsewhere" rule, and by a project-context file with a rule count. What moved out of CLAUDE.md on 2026-07-08: project overview, solution file rules, Aspire diagnostics, Cursor Cloud notes, build/test commands, dependency modes, container images, project structure, package list, architecture patterns, domain-module authoring, code style, test conventions, code review process, commit messages, branch naming, CI/CD, key dependencies (`0269cb83:CLAUDE.md` headings).

## What the human reads and what is trusted

- Reads: the frozen Intent block of each spec (owner decisions are written there with dates), sprint-change proposals (each needs explicit approval: "Approved by the owner on 2026-10-09 (batch, including D1–D5)"), sweep questions (84 per-item answers in `decisions.json`), retrospectives (facilitated "interactive", Project Lead "Administrator"), readiness verdicts.
- Trusts: CI on the exact SHA and the spec's recorded verification. The owner does not review PR diffs on GitHub (no reviews on 27 sampled PRs; #412 merged with 0 reviews). Code review is delegated to a second model (Claude Opus reviewing Codex output) with bounded cycles; when the bound is hit, the remaining recommendation becomes a DW item.
- Explicitly not trusted: status labels without evidence (retro AGG-2: "Story 3.15 is `done`, but its parity packet fails closed at 0 of 3 receipts"); agent-written commit messages (commitlint preflight); "assistant" decisions (memlog tags them separately).
- Change over time: from "machine-sealed proof" (committed evidence packets July-October, JSON issue approvals and 24-hour cooldown November) to "tests + CI + PR approval" (2026-10-23 and 2026-11-29). Residual risk stated: "approvals remain single-maintainer PR approvals" (`sprint-change-proposal-2026-11-29.md` §3).

## How practices changed over time

- 2026-02-11: BMAD agent configuration added in the first hour (`27a58357`, `1177fc7e`); Feb-May two contributors, epics up to 22, stories via BMAD dev/review with Claude and Cursor.
- 2026-03-02: doc FR traceability matrix (`docs/fr-traceability.md`).
- 2026-03-26: first deferred-work ledger (free-form, "next-review-date").
- 2026-04-01: CodeRabbit configured (no observed activity in sampled PRs).
- 2026-05-10: `project-context.md` introduced.
- 2026-06-02: reset: "Remove BMAD" and reinstall BMAD 6.8.0; brownfield scan docs.
- 2026-06-17: shared org instruction file created in AI.Tools.
- 2026-07-05: Phase 4 PRD, architecture spine, readiness report, new `sprint-status.yaml`; `bmad-loop` adopted (stories "implemented and reviewed via bmad-loop", July only by subject).
- 2026-07-08: instruction files cut to 15 lines; content moved to org level.
- 2026-07-25: committed evidence packets begin (216 files in July, 340 in August, 60,888 in October).
- 2026-08-01/02: commitlint preflight for LLM-authored messages added to instructions.
- 2026-08-27 to 2026-09-06: deferred-work sweep and DW-n format; 84 owner decisions.
- 2026-09-07: Epic 3 retro rejected; 39 action items; GUARDED fences in status file.
- 2026-09-26: solo-maintainer assurance control.
- 2026-10-09: Story 6.6 pragmatic rescope.
- 2026-10-23: evidence-storage simplification; Story 9.1 validator removed; pre-commit size/evidence guard.
- 2026-11-15: Phase 4 seal workflows added (`c5602a46`).
- 2026-11-20: repository audit -> four new stories.
- 2026-11-29: seal machinery retired (`0eaa531a`); Epic 9 closed "by supersession".
- 2026-12-04: BMAD v7 migration; ticket tree becomes the live board; one canonical ledger.
- 2026-12-08: CI moved to Hexalith.CiCd; instruction files gain bot-owned block; Husky/npm being retired (PR #443, open).

## Tried and abandoned

| What | Introduced | Dropped | Replaced by | Reason (stated or inferred) | Citation |
| --- | --- | --- | --- | --- | --- |
| Whole pre-reset BMAD planning output (22 epics, free-form ledger, brainstorming) | 2026-02-11 | 2026-06-02 | Brownfield scan + Phase 4 PRD (2026-07-05) | Not stated ("Remove BMAD"). Inferred: planning had lost traceability (PRD §0: no standalone PRD for PRD-to-epic traceability) | `549c3556`, `0bfd4989`, PRD §0 |
| Long per-repo CLAUDE.md/AGENTS.md (293 lines) | 2026-02 | 2026-07-08 | Org-shared baseline in AI.Tools + project-context | Inferred: share rules across Hexalith repos | `1eeb4842`; AI.Tools `6eca284` |
| Committed evidence packets and their validators | 2026-07-25 | 2026-10-23 | "proof = tests + CI recorded in the story/spec"; pre-commit guard | "dominates checkout size and Git history ... About 30k lines of validators ... exist only to re-verify it" | `spec-evidence-storage-simplification.md`; `6a0b6441` |
| External evidence store design (Stories 3.22/3.23) | 2026-10-21 | 2026-10-23 | same as above | "adds more machinery instead of removing it" | same spec |
| Second-identity independent approval | 2026-07 (PRD) | 2026-09-26 | Solo-maintainer assurance control | "With one person, none of these can pass" | `sprint-change-proposal-2026-09-26-solo-maintainer-assurance.md` |
| Phase 4 seal machinery (Epic 9: JSON issue approvals, 24h cooldown, per-story adapters, 5,224-line schema) | 2026-11-15 (workflows); Epic 9 earlier | 2026-11-29 | GitHub PR + required CI on exact SHA + maintainer approval | "negative ROI on a single-maintainer repository" | `sprint-change-proposal-2026-11-29.md`; `0eaa531a`; issue #410 |
| Story 6.6 first attempt (13 "Dapr logical" models, ~20k unused lines) | 2026-10-04 | 2026-10-09 | Pragmatic rescope to PRD FR33-C6 | "over-engineered; many iterations taking hours" | `sprint-change-proposal-2026-10-09.md`; `archive/story-6-6-first-attempt/README.md` |
| Guards bound to comment prose in `sprint-status.yaml` (GUARDED fences) | 2026-09-08 | 2026-10-23 | Asserting tests deleted with evidence | Retro A18; "the asserting tests were deleted with the committed evidence" | `sprint-status.yaml` action item 38 |
| Deferred-work sweep with per-item owner answers | 2026-08-26 | dormant after 2026-09-06 | Manual bundle specs ("next six deferred items") | Not stated; `[sweep] auto = "never"` | `.bmad-loop/decisions.json`, `policy.toml` |
| In-repo CI workflows (20 files deleted, incl. phase-4, integration, payload-protection) | 2026-02 | 2026-12-08 | Hexalith.CiCd-owned callers of Hexalith.Builds | "Checks of CI itself, agent tooling, story evidence or workflow YAML do not belong in module CI" | `442e7ad4`; `CLAUDE.md` lines 117-121 |
| v6 `sprint-status.yaml` as board | 2026-07-05 | 2026-12-04 (declared) | v7 ticket tree + `tickets.py` | BMAD v7 migration | `migration-v6-v7.md`; but still edited 2026-12-07 (`6006f014`) |
| Docs FR traceability matrix | 2026-03-02 | not maintained after 2026-03-10 | PRD §11 traceability | Inferred: superseded by Phase 4 PRD | `docs/fr-traceability.md` |

## Claims versus evidence

- Author says (PRD frontmatter): `implementation_readiness_status: ready`, `result: pass`. Backed by `implementation-readiness.md` (PASS, 2026-11-29) but contradicted inside the same PRD §1 ("CONCERNS") and by open gates in §11.4 ("G-APPEND remains FAIL/BLOCKED", sprint-status row 4-16).
- Author says (`project-context.md`): rules are "enforced by" named tests. Backed for `ProtectedIdentifierGuidParserAuditTests` and the routing-header guard (files exist at HEAD). Not checked by running.
- Author says: "Release on merge to main". Not backed: release is `workflow_dispatch` only at HEAD.
- Author says (migration): "The v7 status report matches the old sprint exactly". True at 2026-12-04 by their report; no longer true at HEAD (P1).
- Author says (CLAUDE.md): "the installed commit-message hook and blocking CI commitlint gate remain enforcement layers". The CiCd apply deleted `.husky/commit-msg`'s commitlint line and `commitlint.config.mjs` on 2026-12-08; enforcement presumably moved into the central CI (not verifiable from this repo).
- Author says (.coderabbit.yaml exists): implies bot review. No CodeRabbit output in 27 sampled PRs. Inferred: not active.
- Scouting note claims verified: "2,106 of 3,933 commits touch `_bmad-output`" -> I measure 2,106 of 3,936 at `9fd66c6a` (three newer commits). "7,248-line DW-n deferred-work ledger" -> confirmed, 552 entries.

## Costs, limits, and what does not transfer

- Suits: a solo owner with high risk tolerance for tooling churn, steering many agent sessions on an infrastructure product where correctness claims matter (security, idempotency, release provenance), and willing to read specs and proposals rather than diffs.
- Costs: planning text rivals code (327k lines of `_bmad-output` vs 243k lines of `src` C#); 903 commits to one status file; two multi-day simplifications that each deleted tens of thousands of lines of governance; 280 open deferred items; repeated reconciliation proposals.
- Limits: governance written by agents scales faster than one human can satisfy it (second-identity gates, 24-hour seals, 7.4 GB of evidence); tracker fidelity decays whenever two boards coexist; commit history cannot reconstruct story scope; GitHub PR review is not used, so trust rests on CI and the second model.
- Does not transfer: teams with multiple human reviewers (the solo-specific assurance rules would be replaced by branch protection, as the 2026-11-29 proposal itself notes); projects without a framework like BMAD that generates PRD/architecture/epics consistently; small projects where a 600-line spec per 80-line fix is unaffordable.

## Notable excerpts

- "<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">" (303 spec files, e.g. `spec-2-18-...md`@9fd66c6a line 14).
- "Proof = the repo's tests + CI. A story/spec records the commands run, pass/fail counts, commit SHA and CI run link — nothing else." (`_bmad-output/project-context.md`@9fd66c6a line 68)
- "Keep repository-specific instructions in repository documentation or configuration, not in these universal entry points." (`CLAUDE.md`@9fd66c6a lines 86-87)
- "When CI fails, fix the product code, tests or dependencies. If the pipeline is defective, report the failure and run link to Hexalith.CiCd without working around it." (`CLAUDE.md`@9fd66c6a lines 109-111)
- "Six of sixteen stories have **zero** commits naming them." (`epic-3-retro-2026-09-07.md`@9fd66c6a AGG-4)
- "guards that are green by construction rather than by observation" (same, Consolidation)
- "Adopt 'falsify by observation' as the bar for every new guard: name the mutation to production source that makes it fail, and show it failing." (`sprint-status.yaml` action item 39, status open)
- "seems over-engineered; many iterations taking hours without being able to complete. Find a more pragmatic solution that resolves the goal with less resources; avoid any task without real ROI." (`sprint-change-proposal-2026-10-09.md` Trigger)
- "imposes negative ROI on a single-maintainer repository" (`sprint-change-proposal-2026-11-29.md` §1)
- "Review budget (3 cycles) was exhausted with the story finalized ... this entry preserves the lingering follow-up recommendation" (`deferred-work.md` DW-1)
- "(decision by assistant) Defined MessageId contract versions ..." (`_bmad-output/initiative-eventstore/.memlog.md`@9fd66c6a line 30)
- "Commit c83cc4c3 flipped this row 'backlog' -> 'done' in a test-only change whose subject and body never mention a status change" (`sprint-status.yaml` row 5-3 comment)

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
| --- | --- | --- | --- | --- |
| Single YAML status board with dated evidence comments per row | P1, P8 | 2026-02-12 (`bb88124c`; regenerated 2026-07-05) | Changed: superseded by v7 tickets but still edited | `sprint-status.yaml`; `6006f014` |
| v7 ticket tree with requirement `covers` per epic and `tickets.py next` | P1, P7, P12 | 2026-12-04 | In use | `tickets/tickets.toml`; `b49fb8e3` |
| PRD with FR/NFR IDs, FR-to-story table and gate table with current results | P7, P1 | 2026-07-05 | In use (5 gates retired) | PRD §11, §11.4 |
| Implementation-readiness assessments against PRD/arch/UX/epics | P7, P8 | 2026-07-05 | In use, episodic | `implementation-readiness.md` |
| Owner-commissioned repository audit -> new stories | P7, P10 | 2026-11-20 | In use | `sprint-change-proposal-2026-11-20.md` |
| Frozen human-intent block in every spec | P6, P7, P10 | 2026-07 (earliest spec carrying it: created 2026-07-01) | In use (303 files) | `git grep -l frozen-after-approval` |
| Architecture decisions AD-n marked [ADOPTED] | P6, P5 | 2026-07-05 | In use (36) | architecture spine |
| Sprint-change proposals with explicit owner approval | P6, P11 | 2026-06 | In use (93) | `initiative-eventstore/` |
| Memlog with decision provenance (owner vs assistant) | P6, P10 | 2026-07-05 (`9bbf13a9`) | In use | `.memlog.md` |
| Numbered deferred-work ledger with archive and stubs | P3 | 2026-03 (DW-n 2026-08-28) | In use; 280 open | `deferred-work.md` |
| Review-budget overflow becomes a ledger item | P3, P10 | 2026-07-07 | In use | DW-1..DW-5 |
| Loop sweep with per-item owner decisions | P3, P11 | 2026-08-26 | Dormant since 2026-09-06 | `.bmad-loop/decisions.json` |
| Retro action items stored in the status file | P3, P2 | 2026-07-05 | Changed: copied to initiative; many open | `sprint-status.yaml` action_items |
| Cross-vendor dev/review (Codex dev, Claude Opus review) with cycle and token caps | P10, P9 | 2026-07-05 | In use | `.bmad-loop/policy.toml` |
| Four-lens review prompts and triage tables | P10, P2 | 2026-04-14 (first review-prompt file) | In use | `review-prompts/`, spec triage logs |
| Lessons as guardrail tests plus a retro ID in project-context | P2, P4 | 2026-05-10 (project-context; retro IDs from April retros) | In use | `project-context.md`; Governance tests |
| Thin shared entry files + org-level baseline + project-context | P4 | 2026-07-08 | In use (138 lines) | `1eeb4842`; AI.Tools |
| Bot-owned marked block in instruction files, protected by deny rules | P4, P8 | 2026-12-08 | In use | `442e7ad4`; `.claude/settings.json` |
| Commitlint preflight for LLM-written commit messages | Other: provenance, P10 | 2026-08-01 | In use | `CLAUDE.md` lines 49-79 |
| Committed evidence packets as proof | P10 | 2026-07-25 | Abandoned 2026-10-23 | `6a0b6441` |
| Pre-commit/CI guard against evidence folders and files > 1 MiB | P12, P10 | 2026-10-23 | In use (Husky part being retired, PR #443) | `scripts/check-committed-files.sh` |
| Machine-enforced Phase 4 seals (issue JSON approvals, 24h cooldown) | P10, P7 | 2026-11-15 | Abandoned 2026-11-29 | `0eaa531a` |
| Machine-readable boundary inventory and compatibility baselines checked by tests | P5, P8 | 2026-11 | In use | `docs/architecture/*.yaml|json` |
| Central CI ownership in a sibling repo; no tests of workflow YAML | P2, P4 | 2026-12-08 | In use | `442e7ad4` |
| Compatibility copies at old paths during migrations | P8, P12 | 2026-12-04 | In use (200 paths) | migration record |
| Full reset and re-plan (brownfield scan) | P11, P7 | 2026-06-02 | One-off | `549c3556` |

## Open questions and thin evidence

- Model authorship share is inferred: only 19% of commits carry trailers; the loop's Codex dev adapter leaves none. The owner's identity authors 88% of commits regardless of who wrote them.
- Why the June 2026 reset happened is not stated anywhere I found; the commit message is "Remove BMAD". The PRD §0 sentence about missing traceability is my best evidence.
- Whether the v6 `sprint-status.yaml` edits after 2026-12-04 are intentional (compatibility) or drift is not stated; the migration says the paths survive "not as the new board", but an agent updated `last_updated` on 2026-12-07.
- Pre-reset (Feb-May) practices were deleted from the tree; I read them only through history at sampled points (ledger format at `ab9d1da8`, status file at the 2026-05-31 revision). The two-contributor era is under-studied here.
- GitHub review data come from a sample of 27 PRs; CodeRabbit inactivity is inferred from absence.
- I did not run any test, so "enforced by test" claims are checked only by file existence.
- Hexalith.CiCd and Hexalith.Builds now hold the enforcement for commitlint and CI; their contents were not read.
