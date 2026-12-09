# Smana/cloud-native-ref

A one-maintainer reference Kubernetes platform (OpenTofu, Terramate, Flux, Crossplane, Cilium, OpenBao on AWS EKS and GCP GKE). Since mid-2026 it is built mostly by Claude Code sessions driven through the Superpowers workflow, and it is also the test repository for the owner's own agent factory ("Maku").

## Studied

- URL: https://github.com/Smana/cloud-native-ref
- HEAD studied: `47d1eaa29` (2026-12-09 04:47 UTC, "chore(deps): update smana/maku action to v0.60.5 (#3020)")
- Clone: full clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/Smana-cloud-native-ref`. A scouting pass had left a `blob:none` partial clone with no checkout; I refetched it in full and checked out `main`. Every number below comes from the full clone.
- Date of study: 2026-12-09
- Sources:
  - git history: 4,567 commits, all history read with log, show, blame, `-S` and `--diff-filter`.
  - Every issue and PR listed through the REST API: 3,019 items (244 issues, 2,775 PRs), parsed into a table.
  - Issues read in full: #1309, #1365, #1749 (with comments), #1286 (comment), #2188, #2592 (with all 12 comments), #2737, #2741, #2747, plus the closing reasons of 8 spec issues.
  - PRs read in full: #1764, #1827, #2049, #2520, #2521, #2738 (with comments and agent review).
  - PR-body statistics for 727 closed PRs by `Smana` (pages 1–16 of `pulls?state=closed`, which covers 2025-12 to 2026-12): presence of a design link, presence of evidence, body length.
  - Sampling: I picked the issues and PRs to read in full because they were the SDD era (2026-01 to 2026-08), the migration PRs, or factory units of work (2026-10 to 2026-12).
- Not inspected: the GitHub Project board the README links to (https://github.com/users/Smana/projects/1), and the sibling repositories (Smana/ai-native-ref, Smana/crossplane-configuration, Smana/maku) where part of the management surface now lives.

## Qualification

| Criterion | Measure | Source / command |
|---|---|---|
| Large | 1,470 tracked files. 235,398 lines in yaml/yml/tf/hcl/sh/py/md/go/ts: YAML 87,331, Markdown 98,222 (294 files), shell 29,024, OpenTofu/HCL 15,870, Python 4,972 | `git ls-files \| wc -l`; `git ls-files -z -- '*.ext' \| xargs -0 cat \| wc -l` |
| Long-lived | 2023-07-30 (`603a512b`, "first commit") to 2026-12-09. Commits in all 42 calendar months. Peaks: 2026-08 (236), 2026-10 (433), 2026-11 (217) | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 4,567 on main | `git rev-list --count HEAD` |
| Authors | The human owner under four name/email variants (Smaine Kahlouch 2,235 + 76, Smana 272, SmaineTF1 93): 2,676 commits, 58.6%. Bots: renovate[bot] 1,550 (33.9%), Flux 267, ogenki-agents[bot] 59 (the agent factory), github-actions[bot] 13, ogenki-agent-merger[bot] 2. Outside contributors are negligible (one external PR author in the full list) | `git shortlog -sne HEAD`; API PR list |
| Model-written: explicit | 150 commits (3.3%) carry an explicit model signal: Co-authored-by Claude, openhands or ogenki-agents, "Generated with Claude Code", an `Agent-Run:` trailer, or a factory bot author. Trailer lines: renovate 564, ogenki-agents 201, openhands 154, Claude variants ~73. Claude trailers sit in 2025-08 (34) to 2025-11, then 2026-09/10 | `git log --format=%B \| grep -iE '^co-authored-by:'`; `--grep` counts |
| Model-written: why trailers undercount | Trailers are suppressed on purpose. Since `b62a49192` (2025-09-18, "update commit command to exclude co-authoring attribution") the commit skill drops them, and AGENTS.md line 70 at HEAD says "**Never co-author commits** and never add generated-with attribution lines to PRs." | AGENTS.md@47d1eaa29:70 |
| Model-written: indirect | Average commit-message length on the human account: 2 lines (2023, 2024, 2025-H1), 5 lines (2025-H2, 2026-H1), 74 lines (2026-H2, 693 commits, 51,440 lines). PR #2049's body is written in an agent's first person ("I read it as the rules-only figure"). Verification reports are signed "Verifier: Claude". README "AI-Assisted Development": "This repository leverages a coding agent for code generation, troubleshooting, and documentation." | `git log --since/--until --author --format=%B \| wc -l`; https://github.com/Smana/cloud-native-ref/pull/2049; docs/specs/done/2026-Q3/012-…/VERIFICATION.md@47d1eaa29:6 |
| Surviving lines by period | Lines at HEAD by last-touch date: 2026-07..12: 173,056 (73.5%); 2025-08..2026-06: 44,005 (18.7%); before 2025-08: 18,337 (7.8%). By author: the human account 229,968, ogenki-agents 3,167, github-actions 2,063, renovate 119 | `git blame --line-porcelain -w HEAD` over the text file types above |
| Team | One person plus bots. README: "One person maintains cloud-native-ref" (backed: no other human author has a material share) | README.md@47d1eaa29 |

Verdict:
- Large: yes. Long-lived: yes. One person: yes.
- Mostly model-written: yes for the content as it stands, but inferred rather than measured. 73.5% of surviving lines date from 2026-07..12, when commit and PR prose is plainly agent-written and trailers were banned by policy. 2023 to mid-2025 was mostly hand-written (Cursor from 2025-05, Claude Code from 2025-08-20).

## What the project is

- A reference platform. README.md@47d1eaa29: "A reference implementation of a complete cloud-native platform on AWS EKS and GCP GKE: infrastructure as code with OpenTofu and Crossplane, continuous delivery with Flux, a private PKI and zero-trust networking, a full observability stack, and a developer-facing abstraction that turns one small YAML claim into a whole application."
- Layers, from the README tree and the AGENTS.md directory table:
  - `opentofu/{aws,gcp,shared}`: three bootstrap stages (network, then OpenBao, then cluster), orchestrated by Terramate.
  - `flux/`, `clusters/{aws-0,gcp-0}`: the Flux graph.
  - `infrastructure/`, `security/`, `observability/`, `tooling/`, `apps/`: each a `base/` with `aws-0/` and `gcp-0/` overlays.
  - `scripts/{ci,ops,provision,docs}`: validators and operations scripts.
  - `website/`: the Hugo docs site at cnref.ogenki.io.
  - `docs/`: diagrams, the platform constitution, design and plan artefacts.
- Pieces that moved out to sibling repositories, pinned back in by version:
  - Crossplane compositions, to Smana/crossplane-configuration (2026-08-19, `16d8d2d1e`).
  - The AI platform and agent factory, to Smana/ai-native-ref (ADR-0057, `3b51b9018` and `183213359`, 2026-10-16).
  - AGENTS.md@47d1eaa29:22-35 and 153-156: "To change an AI manifest: PR to ai-native-ref, release, then bump the pin here."
- Live state is part of the project: only one cluster runs at a time. AGENTS.md line 88 names it, and that line has flipped six times since 2026-10-30 (see P8).

## The management surface

| Artefact | Path | Purpose | Size (HEAD) | Created | Last changed | Written by | Maintained |
|---|---|---|---|---|---|---|---|
| Root instructions | `AGENTS.md` (`CLAUDE.md` is a symlink) | Repo-wide rules, directory index, deploy/validate commands, skills table | 156 lines | `36208b5e1` 2026-09-17 (CLAUDE.md from `5523a31e6` 2025-08-20) | `29cea5b5c` 2026-12-06 | Agent sessions in the human's PRs. Agents in the factory are blocked from it by `.policy.yml` | Yes, 15 commits since creation |
| Nested instructions | `{opentofu,infrastructure,security,observability,clusters,apps,scripts,docs/architecture,docs/superpowers}/AGENTS.md`, each with a `CLAUDE.md` symlink | Directory-scoped traps and rules, lazy-loaded | 59–146 lines each; 947 total excluding root | 2026-09-17 | clusters 2026-12-06; scripts 2026-10-17; apps unchanged since creation | Same | Yes, uneven |
| Skills | `.agents/skills/{ship-it,sync-branch,commit,create-pr,spec-research,verify-spec,cnref-docs-check}` (`.claude/skills` is a symlink) | Procedures: pre-merge pipeline, rebase, commit, PR body, research, post-merge verification, doc checks for factory runs | 1,170 md lines including references | 2026-09-17 (as `.agents`; `.claude/skills` from 2026-01) | `5bf75e567` 2026-12-07 | Agent sessions | Yes |
| Subagents | `.claude/agents/{kubernetes-reviewer,security-reviewer}.md` | Review checklists | 33 + 51 lines | `39b1e7077` 2026-02-10 | 2026-09-21 | Agent | Lightly |
| Plugin config | `.claude/settings.json` | Enables `superpowers@claude-plugins-official` and `gitops-skills@fluxcd` | 6 lines | 2026-03-29 | 2026-08-18 | — | Yes |
| MCP config | `.mcp.json` | victoriametrics, victorialogs, flux-operator-mcp, flux-schema, steampipe, chrome-devtools | 49 lines | 2025-11-30 | 2026-08-24 | — | Static |
| Constitution | `docs/platform-constitution.md` | Non-negotiables plus compliance checklist | 286 lines | `f90d5ad03` 2026-08-18 (moved from `docs/specs/constitution.md`, origin `bb51f3756` 2026-05-09) | `affdd50b6` 2026-09-21 | Agent | Partly stale (see P8) |
| Designs | `docs/superpowers/specs/*-design.md` (plus `-research`, `-review`, `-verification`) | One design per non-trivial change, with options, decision, success criteria | 38 files, 11,139 lines | `bb51f3756` 2026-05-09 (dir); designs from 2026-08-18 | 2026-12-01 | Agent (Superpowers brainstorming) | New ones still added, rarely (2 since 2026-10-12) |
| Plans | `docs/superpowers/plans/*.md` | Task-by-task implementation plans | 36 files, 52,832 lines (largest 8,199) | 2026-08-18 | 2026-10-16 | Agent (writing-plans) | Frozen by policy after merge (plans/README.md) |
| Verification reports | `docs/superpowers/specs/*-verification.md` | Live-cluster check of a design's criteria | 7 files, 94–744 lines | 2026-08-25 | 2026-09-05 | Agent (verify-spec) | Not used since 2026-09-05 |
| SDD archive | `docs/specs/done/<quarter>/<NNN-slug>/{spec,plan,clarifications}.md` | Retired in-house spec workflow | 14 specs | 2026-01-06 | 2026-10-16 (link fixes) | Agent | Read-only archive |
| ADRs | `website/content/docs/decisions/NNNN-*.md` + `_index.md` table | Technology choices with rejected alternatives | 38 ADRs here (0001–0040, 0063); 18 AI ADRs moved to ai-native-ref | `85b7f6197` 2026-08-20 (site); ADR-0001 dated 2024-09-29 | 2026-12-06 | Agent | Yes, 78 commits |
| Doc-claim gate | `.doc-claims.yaml` + `scripts/ci/validate-doc-claims.sh` | Pins prose claims to the config value they describe | 625 lines, 35 claims | `a56712cf0` 2026-08-23 (4 claims) | 2026-12-06 | Agent | Yes, 38 commits, peak 38 claims |
| Link and path gates | `scripts/ci/validate-links.sh`, `verify-doc-paths.sh`, `.github/workflows/dead-links.yaml` | Relative links; backticked repo paths in the site; external links nightly | — | 2026-08-18 / 2026-08-20 / 2026-10-23 | — | Agent | Yes |
| `lastVerified` front matter | `website/content/**` | Per-page "last checked" date shown in the footer | 108 of 110 pages | 2026-08-20 | — | Agent | Decaying: 66 pages still dated 2026-08, no gate enforces it |
| Status page (AI) | `website/content/docs/platform/ai-platform/status.md` | "The one place the AI platform's state lives" | 333 lines at last version | 2026-10-01 (from `roadmap.md`) | deleted 2026-10-16 | Agent and factory bot | Moved to ai-native-ref |
| CI | `.github/workflows/ci.yaml` (542 lines) and 8 more | pre-commit, security scan, render plus `flux schema validate` plus Polaris, rendered-diff comment, links/claims, notify-main-broken | — | 2023-08-03 | 2026-12 | Agent | Yes |
| Main-broken notifier | job `notify-main-broken` → issue labelled `ci-main-broken` | Opens or comments an issue when main fails after merge | — | `4e1f75236` 2026-09-17 | — | Bot | Yes. Issue #2592 open with 12 bot comments (2026-10-28 to 2026-12-09) |
| Merge policy | `.policy.yml` (policy-bot), `.github/rulesets/*.json` | Who may merge what: human, Renovate, low-risk agent classes, or agent plus maintainer approval; gate paths agents cannot touch | 273 lines + 4 rulesets | `792d64dbf` 2026-10-08 | 2026-11-17 / 2026-12-02 | Agent | Yes |
| Agent factory fence | `.github/agent-factory.yaml`, `.github/agent-checks.yaml` | Which factory may act; per-class merge modes (live, shadow, disabled); the pre-push checks an agent runs | 26 + 44 lines | 2026-10-16 / 2026-10-23 | 2026-12-06 / 2026-12-07 | Agent | Yes |
| Test oracle for agent PRs | `.github/workflows/test-contract.yaml` | An agent-added test must fail at base-plus-tests and pass at head | 42 lines | `33e0778be` 2026-10-23 | 2026-12-09 | Agent, plus Renovate bumps | Yes |
| Restore drill | `.github/workflows/openbao-restore-drill.yml` | Scheduled proof that backups restore | 686 lines | 2026-09-05 | — | Agent | Yes |
| Renovate | `.github/renovate.json` | Dependency PRs; patch and minor automerge on green since `25c6a83d4` 2026-09-12 | — | 2023 | 2026 | — | Yes |
| Issue templates | `.github/ISSUE_TEMPLATE/{bug_report,enhancement}.md` | Generic | — | 2024-05-02 | 2026-08-18 (`spec.md` deleted) | Human | Static |
| Labels | 89 labels | SDD-era `spec:*`, `phase:*`, `task`. Factory-era `factory/*`, `class:*`, `cohort/arm-*`, `workflow:*`, `model:*`. 2024–25 PR-Agent `Review effort` labels | — | — | — | Bots and human | Many dead labels remain |
| Kill switch | Issue #2188 "Agent factory control" | "Apply the label factory/stop to this issue to stop the whole factory" | — | 2026-10-04 | open | Human | In use |

## How work flows

There are three lanes, with different trust.

1. **The human's sessions (most of the work since 2026-07).**
   - The owner drives Claude Code in a git worktree. AGENTS.md:39-46 says "Always work in a git worktree", added after the 2026-08-18 wrong-PR incident #1765/#1766 (revert `7502c975b`).
   - Non-trivial changes go through the Superpowers chain: brainstorming produces a design, writing-plans produces a plan, subagent-driven development executes it, then `/verify-spec`, then `ship-it`. Source: docs/superpowers/AGENTS.md@47d1eaa29:7-13.
   - Gates per phase (same file, lines 25-32):
     - The design must comply with the constitution and carry an ADR if a technology was chosen over a named alternative.
     - Implementation follows the AGENTS.md of the directory being changed.
     - Before claiming done: the evidence table.
     - After merge: `/verify-spec`.
   - Sizing: ship one PR per plan slice, or split a plan into "PR 1/3" and similar, e.g. `85b7f6197`/`3564cf957`/`30e9c20bb` for the docs site and `scripts-restructure-pr1/2/3` plans. PR #1827 was the "code-only half" of workstream 11.
   - Review is in-session: `ship-it` stage 6 runs `/code-review` "matched to blast radius". The PRs I sampled (#1764, #1827, #2049) have `review_count: 0`, and `.policy.yml` passes any PR authored by `Smana` ("human-authored" rule). The owner merges his own agent-written PRs: 722 merged PRs by `Smana` since 2026-07-01 (search API).
2. **Renovate.** 1,697 PRs. Patch and minor updates automerge on green since 2026-09-12 (`25c6a83d4`): "eight of the ten open ones were sitting at mergeable_state=clean waiting on a human. Turn that wait into a merge."
3. **The agent factory (2026-09-27 onward).**
   - An issue is labelled `class:<x>` (docs-links, docs, scripts, tests, dashboards, alert-rules, review, dead-links).
   - The factory ("Maku", hosted on the live cluster) runs an implementer agent, which opens a PR as `ogenki-agents[bot]`. A reviewer agent posts "Agent review: approved" as advice.
   - policy-bot decides. The low-risk classes `docs-links` and `dead-links` auto-merge if the change is Markdown only, under 21 changed lines, adds or deletes no file, and CI is green. Every other agent PR needs a review from `Smana` (`.policy.yml`@47d1eaa29).
   - RunLore, an SRE agent, turns alerts into `factory/proposed` issues, which the factory "publishes" as fix tasks.
   - Volume: 76 factory PRs, 59 merged (search API). 24 issues authored by `ogenki-agent-factory[bot]`.

Unit of work 1: the GCP programme and its OpenBao workstream, end to end.
- **Intent.** `docs/superpowers/specs/2026-08-18-gcp-support-design.md` (620 lines, via `d24da8cde`, #1763). It states the goal ("GCP as a second first-class cloud, maintained in parallel"), two load-bearing unknowns, falsifiable success criteria (lines 337-361), and a workstream table (lines 210-221).
- **Probe.** A throwaway gate cluster settled the unknowns, recorded as a PASS table: "Gate results (2026-08-22) — ADR-0005 validated on a live cluster".
- **Sub-design and plan.** `2026-08-24-gcp-openbao-design.md` (291 lines) and `plans/2026-08-24-gcp-openbao.md` (913 lines, 57 unticked boxes).
- **Build.** PR #1827 (https://github.com/Smana/cloud-native-ref/pull/1827, merged 2026-08-25), "code-only half … Four of the plan's eight tasks". The body has a section "The design decision that changed during review": the design's two-root premise "was wrong, and this PR retracts it".
- **Live half.** PR #1830 (`0b96b4354`).
- **Verification.** `2026-08-25-gcp-openbao-verification.md`: "Four of the plan's eight tasks passed every static gate … Then the first live deploy found **nine more things**, six of which no static analysis could reach." Findings are marked FIXED (with sha), RECORDED, OPEN or PRE-EXISTING.
- **Status rolled up.** The programme design's row 11 became "**DONE — #1827 + #1830, merged 2026-08-25 (f10a2c29, 0b96b435)**".
- **Follow-up.** Finding 4 (OPEN: "add `auto_healing_policies`") was not tracked as an issue. It was handled in code instead:
  - systemd `StartLimitIntervalSec=0`, introduced in #1830 the same day.
  - A dated reversal comment in `opentofu/gcp/openbao/cluster/compute.tf`@47d1eaa29:168-180: "NO auto_healing_policies, deliberately -- and this is a reversal worth explaining".
  - The verification file still says OPEN, because reports are frozen snapshots.

Unit of work 2: an instruction fix through the factory.
- **Issue.** #2737 (https://github.com/Smana/cloud-native-ref/issues/2737, 2026-11-07) asks for two lines in `opentofu/AGENTS.md` about Terramate refusing to run with untracked files. It carries an acceptance check.
- **Factory PR.** #2738 (https://github.com/Smana/cloud-native-ref/pull/2738), from the implementer agent. All checks green (16 passed).
  - The agent reviewer approved, quoting "lines 17-20" of the file.
  - Both agents reported 3 `validate-doc-claims.sh` failures as "pre-existing on main". Inferred: wrong. The missing files (`flux/sources/ocirepo-envoy-gateway.yaml`, `clusters/aws-0-*/README.md`) are AI-overlay paths that CI lays down with `ai-overlay.sh` before the claim check (`ci.yaml`@47d1eaa29:428-437; `scripts/ci/flux-schema/ai-boundary.yaml`:15).
- **Human close.** Smana closed it unmerged: "superseded by #2755 … This PR's description also claimed an opentofu/AGENTS.md edit its diff does not contain."
- **Policy.** `AGENTS.md` is a gate path in `.policy.yml`, so an agent PR touching it could never pass the low-risk rules anyway.
- **Real fix.** `505e316aa` (#2755, 2026-11-08) added the line to `opentofu/AGENTS.md`:111.
- **Left over.** #2737 is still open at HEAD, though its fix merged a month ago.

## Findings by problem

### P1 Cannot tell what is done

What they do:
- Programme designs carry status tables. The GCP design's workstream table records DONE with PR numbers and shas, SUPERSEDED with reasons, and corrections to the original row text (2026-08-18-gcp-support-design.md:210-221).
- An AI "Status and roadmap" page was "the one place the AI platform's state lives". It had an Area / State / Detail table; factory agents filed PRs to update its rows (#2413, #2427, #2442, #2447). It moved to ai-native-ref on 2026-10-16 (`183213359`).
- The SDD era had a `spec-status` skill that rendered a Draft / Implementing / Done pipeline with stale-spec detection (`f90d5ad03^:.claude/skills/spec-status/SKILL.md`). It was deleted 2026-08-18.

Evidence that documents do not show state:
- Plans: 2,013 unticked `- [ ]` against 151 ticked `- [x]` across 36 plans. Only `2026-08-20-docs-hugo-site.md` is fully ticked; the rest show 0 ticked even though the work merged. Command: `grep -c '^\s*- \[ \]'`.
- Design status lines freeze at approval. At least 14 merged designs still read "approved, not yet implemented" or "plan pending", e.g. `2026-08-24-gcp-openbao-design.md`: "design approved 2026-08-24, not yet implemented" after #1827/#1830 merged.
- This is deliberate. plans/README.md:3-5: "Once its work merges it is **not** updated when the repository moves around it — a 2026-08 plan citing a 2026-09 path would be a retcon a reviewer could not distinguish from a real edit." The SDD archive README says "git history is the authority on when each shipped".
- Live state ("which cluster is live") lives in AGENTS.md:88, README:35 and doc-claim `primary-cloud-gcp-pages`.

Cost: every flip of the live cluster rewrites the root instructions, README, ADR-0027 banner and doc claims (see P8).

Where it breaks:
- For the core (non-AI) platform there is no current status page at HEAD. The answer to "what is done" is the merged PRs plus the programme tables, and the last programme table was updated 2026-08-26.

### P2 A fix keeps coming back

What they do:
- They turn each recurrence class into a gate:
  - `check-substitution.py` exists because "workstreams 9 and 13 each shipped a variable Flux would have substituted as an empty string, caught only by someone remembering" (gcp-support-design.md:221).
  - `.doc-claims.yaml` exists because "Four defects found on 2026-08-21/22 were the same shape" (lines 3-7).
  - `assert-zitadel-floor.py`; `test-ci-notify-main-broken.sh`, whose notes record that "Two earlier versions … both passed against a workflow that supplied no GH_REPO at all" (scripts/AGENTS.md).
- The evidence gate says "Three failed fixes means the architecture is wrong" (ship-it/references/evidence.md).

Evidence the problem persists:
- Chart and pin versions in docs drifted again and again, filed as issues: #2196, #2197, #2209, #2211, #2212, #2213, #2223, #2236 and #2238 (a duplicate pair, same title), #2240, #2766, #2767, #2768.
- The `crossplane-configuration-pin` claim notes the pins "went stale twice on 2026-10-16".
- Partial fixes: `eced8447c` "clear the Grafana OnCall leftovers #1927 missed (#1929)". Four Crossplane pins in one day, each "the second half" of a fix (`5c3ecc232`, `186933163`, `8e632e49a`, `41f01ad46`, 2026-08-28).
- Main breaks after merge repeatedly. Issues #2060, #2127 and #2310 were closed. #2592 has stayed open since 2026-10-28 with 12 more failure comments, the last on 2026-12-09. The issue body names the cause: "branch protection runs with `strict: false`".

Cost: gates multiply (the doc-claims file reached 38 entries), and each gate needs its own tests.

### P3 Deferred things vanish

What they do:
- Deferrals go to GitHub issues (34 open), to code comments, to "Deferred (later plans)" sections in designs, and to FIXED/RECORDED/OPEN markers in verification reports.
- prose.md asks the agent to surface "**deferral TODOs** you found, so they are a decision rather than a discovery six months out". Measured: 0 `TODO` markers in yaml/tf/sh/py/hcl at HEAD.

Evidence of loss:
- The queue composition was specced three times: #1249, then #1285 with 14 task issues #1286-#1299 and 5 phase issues #1300-#1304 (all opened and closed 2026-01-24, "Closing: consolidating into phase-level issues"), then #1309 and #1365. Each spec issue was closed `completed`. The code (`7f7c94970`, "add QueueInstance composition") lives only on branch `origin/feat/queueinstance-composition`, not on main.
- SPEC-013 (#1749) "never landed" and was folded into #975, open since 2025-07-19.
- The OPEN item in the OpenBao verification was resolved in code but never closed in the doc. #2737 stayed open after its fix.
- 13 RunLore `factory/proposed` issues sit open with no owner (#2611 … #3027).

Where it works: long-lived open issues exist with sharp titles (#1589, #1700, #2081, #2350), so a deferral recorded as an issue survives, even if nobody works it.

### P4 The instructions keep growing

What they do:
- Measured trimming, recorded in ADR-0038 (`website/content/docs/decisions/0038-agent-instructions-in-agents-md.md`).
- Rules are scoped by directory (nested AGENTS.md, lazy-loaded) and procedures sit in skills with `references/` files.
- The skills README caps a SKILL.md at 500 lines. Agents are fenced from editing instruction files (`.policy.yml` gate paths `(^|/)(AGENTS|CLAUDE)\.md$`, `^\.(agents|claude)/`).

Evidence: see "Instruction files in detail".
- CLAUDE.md went 191 (2025-08-20) → 907 (2026-01-24) → 230 (2026-02-10) → 474 (2026-09-13) → AGENTS.md 136 (2026-09-17) → 156 (HEAD).
- The Feb 2026 split into `.claude/rules/` silently failed. Every rule used Cursor's `globs:` key, so all rules loaded every session. ADR-0038 measures 1,175 always-on lines and calls this "the most likely explanation for instructions that had to be repeated across sessions despite being written down".
- Regrowth since the fix: nested AGENTS.md total 975 → 1,103 lines (+13% in 12 weeks); clusters/AGENTS.md 75 → 124.

Cost: two full restructurings in seven months (`39b1e7077`, `36208b5e1`), and an ADR.

Where it breaks:
- The root file carries volatile operational state, rewritten six times (see P8).
- The skills index lags: `cnref-docs-check` (added 2026-12-07) is missing from both the AGENTS.md skills table and `.agents/skills/README.md`.

### P5 Cannot tell which part a change belongs to

What they do:
- AGENTS.md:10-20 maps directories to scope.
- They split repositories so boundaries are physical:
  - Compositions are "not edited here" (AGENTS.md:153-156).
  - The AI platform has a "host contract" (design §2, "a change lands in both").
  - `check-ai-boundary.py` "fails on a reference across the host/AI boundary that the host contract does not list" (scripts/AGENTS.md).
- Per-cloud overlays over a cloud-neutral `base/`, with `assert-cloud-shape.py` stopping AWS values leaking into gcp-0 renders.
- The `xplane-*` prefix marks resources Crossplane manages.
- Troubleshooting entry points are layered (AGENTS.md:145-151).

Evidence: the boundary checker publishes its own blind spots ("a reference in a script, a doc, … goes unseen").

Problem visible:
- #1765/#1766: commits merged under the wrong PR when a branch inherited another session's commits.
- PR #2738: both agents misattributed overlay-path failures to main.

### P6 Decisions do not persist

What they do:
- ADRs are mandatory for any technology chosen over a named alternative (AGENTS.md:62-65; constitution checklist). Nine were backfilled on 2026-08-21 (`a7dd5d556`) so the rule would not fail "on the repository that introduces it".
- Designs record options and the rejected ones.
- SDD-era `clarifications.md` were "append-only" decision logs with IDs (e.g. `docs/specs/done/2026-Q3/010-…/clarifications.md`).
- Reversals are written next to the code with a date and the measured incident (compute.tf:168-180). Superseded ADRs are marked in the index (0022→0024, 0026→0032).

Evidence of reopening:
- The identity-provider placement was decided three times in about two weeks: ADR-0022 (single IdP on AWS), superseded by 0024 (deployable on either), then 0027 (primary cloud) on 2026-08-29.
- The live primary was flipped 7 times between 2026-10-17 and 2026-12-06. ADR-0027's banner treats these flips as operations: "The decision is unchanged".

### P7 The product drifts from the intent

What they do:
- A constitution with a compliance checklist (docs/platform-constitution.md:259-277).
- Every design states falsifiable success criteria, and `/verify-spec` checks them on the live cluster.
- Periodic subsystem reviews against docs and constitution: `2026-08-29-observability-stack-review.md` ("Author: Claude Code session, 4 parallel investigations"). That review found, among others:
  - "Kubernetes events have never reached VictoriaLogs".
  - "Constitution breach: 1 of 9 observability components has a CiliumNetworkPolicy".
  - It led to PR #1927, "fix(observability): the stack does what the docs say it does" (`797663aa4`).
- External-reviewer passes: `9ea7b22c1` "apply the re-challenged external review", `8d45180fc` "harden SP1 after the external reviews".

Evidence of drift:
- The open issue #1589 ("runlore runs without a CiliumNetworkPolicy (zero-trust gap)", 2026-07-14) is a constitution breach on record. At HEAD `observability/base/runlore/ciliumnetworkpolicy-ingress.yaml` exists, so the issue may be partly stale; I did not determine whether it is default-deny.
- Verification reports caught design text that was false: "a design sentence … can be read by three reviewers, restated in a plan, implemented faithfully, and still be false".

### P8 Documents drift from the code

What they do (the strongest practice here):
- `.doc-claims.yaml`: each entry reads a value from the source-of-truth file with a regex and requires named pages to contain (or not contain) it. It grew 4 → 38 claims, 35 at HEAD.
- Link and path gates, a nightly dead-link scan, and the `lastVerified` front matter.
- Tests for the gate itself ("verified: flipping variables.tfvars to "ha" did not fail the shared pattern", `.doc-claims.yaml` openbao-cluster-mode).

Evidence that the gates miss things:
- I checked the README Quickstart. Since `760c282c1` (2026-11-11) README:35 says GCP-primary whenever `primary_cloud` is gcp, because the claim pins that phrase. But the commands below it are AWS: `cd opentofu && terramate script run deploy` without `TM_CLOUD=gcp`, and `aws eks update-kubeconfig … --name aws-0` (README@47d1eaa29:50-53).
  - AGENTS.md:88-89 says `TM_CLOUD` "defaults to `aws`, so pass `TM_CLOUD=gcp`", confirmed in `opentofu/config.tm.hcl`:26.
  - The same mismatch, in the other direction, was fixed in `505e316aa`: "the README quickstart deployed the GCP lane while calling the config AWS-primary".
  - So the claim gate keeps the prose in sync while the commands drift.
- `how-this-is-built.md` (lastVerified 2026-08-27) says the constitution "is loaded automatically into agent sessions working in the relevant directories". That was true via `.claude/rules/platform-constitution.md` until 2026-09-17. At HEAD AGENTS.md only links it with a summary ("Read it before designing").
- Constitution §3.2 still says secrets are "sourced from AWS Secrets Manager", while AGENTS.md says "External Secrets backed by OpenBao" and app secrets moved to OpenBao in `9c81e284a` (2026-09-10). AWS Secrets Manager stores still exist (`security/aws-0/…/clustersecretstore.yaml`), so this is partial staleness.
- Constitution §7.2 says "When the two disagree, `clusters/aws-0/` wins", while aws-0 is torn down at HEAD. Its footer says "Last Updated: 2026-01-06", but front matter says `lastVerified: 2026-08-20` and git says 2026-09-21.
- `lastVerified`: 66 of 108 stamped pages are still dated 2026-08. No script reads the field except the footer template.
- The claim gate itself was fooled: `ede4d879c` "claim pattern matches a comment" (#2790).
- Author says (how-this-is-built.md): "Every serious defect found while building this site was semantic, and every one was found by a person reading source"; "The worst defect was a fabrication, not a staleness"; "Counts rot silently". Backed by the doc-claims `why:` entries and the issue stream above.

### P9 Work is badly sized or handed out

What they do:
- Plans split into PR-sized slices (PR 1/3, S0–S4, "code-only half").
- Worktree isolation per task.
- Factory classes with narrow fences: `modified_lines < 21` and no added or deleted files for auto-merge.
- A `factory/split-proposed` label (#2672) and `factory/needs-author` (#2648).
- `agent-checks.yaml` declares the exact pre-push subset with timeouts, and lists what is CI-only and why.
- An A/B/C cohort experiment on 15 issues measured factory arms (`932d6cebf` "v2 cohort results; close out its arms (#2377)", labels `cohort/arm-b`, `cohort/arm-c`).

Evidence of bad sizing:
- Plans are huge: image-gallery-v2 is 8,199 lines and openbao-store-of-record-stage1 6,732.
- Workstream 9 "Grew from 7 planned tasks to 14 during execution" (gcp-support-design.md:215).
- Duplicate drill issues (#2513/#2516/#2519) and two factory PRs for the same dead link (#2697 reverted by #2698, then #2700).

### P10 Cannot trust the output

What they do:
- **Evidence rule.** "No "done / fixed / passing / ready" claim without a fresh command run in the same response" (AGENTS.md:48-50; evidence.md has a claim-to-command table and a "Rationalizations that are common and wrong" table, including "The subagent said success | Check git diff yourself").
- **Render-then-validate.** `skipMissingSchemas: false`, with "Skipped: 0 is part of the claim".
- **Live verification** reports.
- **Trust earned per class for agents.** When a maintainer asked for a revert of auto-merged #2520, the factory commented: "Auto-merge of the class `docs-links` goes back to human review until its recent merges pass without a revert (R41)" (PR #2520 comments). The revert came as #2521 by `ogenki-agent-merger[bot]`.
- **Gate paths agents can never change**, read from main and never from the PR (`.policy.yml` header).
- **Test contract** for agent tests.
- **"An agent verdict is advice: it neither approves nor blocks this pull request"** (agent review comment on #2738).

What the human reads: see the section below.

Evidence the problem is real:
- #2738: description claimed an edit the diff lacked. The reviewer agent approved. Both agents misdiagnosed failures.
- PR #2049's self-review found the agent's own arithmetic wrong ("First claimed … −92% | Actual −88%").
- The storage-class verification reports a criterion that "reached this branch marked PASS in an earlier draft" while naming a class GKE does not have.

Cost: in-session review plus live deploys cost cloud money. README: "pays for the AWS and GCP clusters its live tests need".

### P11 Overwhelm over time

What they do:
- Push volume away from the human: Renovate automerge, factory low-risk auto-merge, RunLore turning alerts into tasks.
- Split the repo three ways to cut scope (compositions, AI platform, app-wizard).
- A kill switch issue (#2188).
- A main-broken notifier.

Evidence of strain:
- 2026-10 had 433 commits and 269 PRs by the owner. The notifier issue #2592 has been open six weeks with 12 failure comments. RunLore proposals pile up open (13).
- Ceremony visibly decays. In the owner's closed PRs, the share whose body cites evidence (`## Verification`, `exit 0`, or a check/result table) went:
  - 2026-08: 115 of 161 (71%)
  - 2026-09: 90 of 115 (78%)
  - 2026-10: 86 of 269 (32%)
  - 2026-11: 14 of 97 (14%)
  - 2026-12: 2 of 45 (4%)
- Design links: 12%, 22%, 10%, 4%, 0%. Average body length fell from 3,748 to 439 characters.
- Inferred: much of this is a change in work mix (95 of 142 owner PRs opened since November have a title that mentions a pin, `ai-native-ref` or `maku`), not only fatigue.

### P12 Document sprawl

What they do:
- "Say it once, on the page that owns it" (AGENTS.md:52-56; prose.md).
- `docs/` was retired into one site (`30e9c20bb`, 2026-08-20, deleted 17 docs).
- `technology-choices.md` was retired into ADRs (`6a18a81ba`). The SDD archive is fenced read-only.
- AI docs moved out (deleted 59 spec, plan and runbook files: 31 under docs/superpowers/specs, 15 under docs/superpowers/plans, 13 under docs/runbooks/agent-factory; `183213359`).

Evidence: Markdown is the largest content type, 98,222 lines (more than YAML's 87,331). Markdown files added per month: 152 (2026-08), 87 (2026-09), 72 (2026-10), then 2 (2026-11) (git log `--diff-filter=A`). Plans alone are 52,832 lines.

Cost: the structural answer (frozen dated artefacts) keeps each file honest but multiplies files. There is no index of designs besides the directory listing.

### Other: Live-environment state as documentation

- Which cluster is "live" changes with test sessions. It is written in AGENTS.md, README, ADR banners, several site pages and the factory fence (`.github/agent-factory.yaml` `factory: gcp-0`), and pinned by doc claims.
- Each flip is a multi-file docs PR (`f5f59e7f5`, `760c282c1`, `4012862e9`, `2c72c8273`, `b6f6c56ac`, `29cea5b5c`), and the README commands lag (P8).

No evidence found for: none. All twelve problems have evidence.

## Intent and status: the hypothesis

Found, in three forms, with a clear arc.

1. **Programme design with a status table (closest match).**
   - `2026-08-18-gcp-support-design.md` writes the wish ("GCP as a second first-class cloud, maintained in parallel").
   - It names the load-bearing unknowns and probes them live ("Verified during design (evidence, not assumption)"; gate table with PASS rows).
   - It lists 11 falsifiable success criteria and keeps a 15-row workstream table.
   - That table was updated in place as PRs merged: DONE with PR and sha, SUPERSEDED with reasons, "The description above is corrected twice over".
   - It worked for about eight days (2026-08-18 to 2026-08-26, last status edit `c09bab75b`), while the programme was hot. Later edits are only link retargeting. No later programme design (gcp-parity 2026-09-29, ai-platform-split 2026-10-12) shows the same DONE/merged bookkeeping (`grep -c 'DONE\|merged 2026'` = 0).
2. **Per-design verification checklists.**
   - `/verify-spec` turns a design's Testing table into rows C-1…C-n with Method / Verdict / Evidence. Real files use "Design criterion | Result" or "# | Criterion | Result".
   - Honest verdicts appear: "NOT CHECKABLE BY THE AVAILABLE METHOD", "DID NOT hold as literally stated".
   - Adoption: 7 of 30 designs have a verification file, all dated 2026-08-25 to 2026-09-05; none since. The skill is `disable-model-invocation: true`, so the human must remember to invoke it.
   - The SDD predecessor did the same with `SC-00x` criteria and a VERIFICATION.md (SPEC-012, 2026-07-21).
3. **Constitution, checklist and audit.**
   - The constitution's compliance checklist, used against a whole-subsystem audit ("Observability Stack Review", a TL;DR table with severity and effort), was turned into a design, a plan and PR #1927.
   - Each `.doc-claims.yaml` entry is a tiny intent-to-fact check that runs on every PR. It is the only form that is continuously enforced.

How well it worked:
- It surfaced real defects that no static gate saw: nine live findings on OpenBao; events never reaching VictoriaLogs.
- It decayed when attention moved (the AI factory build-out from late September). The checklist artefacts are frozen snapshots by policy, so none of them answers "where do things stand now".
- The live status page (AI) was the one maintained "where things stand" view, and it left with the AI split.

## Instruction files in detail

| Date | Commit | Root file lines | Other always-on | Event |
|---|---|---|---|---|
| 2025-05-16 | `f26d09315` | `.cursor/rules` (132 lines at removal) | — | Cursor era |
| 2025-08-20 | `5523a31e6` | CLAUDE.md 191 | `.cursor/rules` → `.claude/config` | "replace Cursor with Claude" |
| 2025-10-13 | `49efb6e51` | 588 | — | docs added to CLAUDE.md |
| 2025-12-24 | `83ae24a3a` | 805 | — | — |
| 2026-01-24 | `e2a1b52a4` | 907 (peak) | `.claude` md total 5,978 lines across 18 files | SDD skills |
| 2026-02-10 | `39b1e7077` | 230 | 5 rules, 307 lines (`globs:`, so always loaded) | "Slim CLAUDE.md from 907 to 230 lines (-74%)" |
| 2026-03-29 | `3722825c8` | 230 | `.claude` md 2,258 lines | skills overhaul, FluxCD plugin |
| 2026-05-09 | `bb51f3756` | 256 | rules 493 lines | constitution plus path-scoped rules |
| 2026-08-18 | `f90d5ad03` | 283 | rules 447 lines | Superpowers migration |
| 2026-09-13 | `fc5cd2cce` | 474 | 9 rules, 701 lines, all always-on | the measured 1,175-line peak |
| 2026-09-17 | `36208b5e1` | AGENTS.md 136 (CLAUDE.md is a symlink) | 9 nested AGENTS.md, lazy | ADR-0038 |
| 2026-10-17 | `2441b891b` | 160 | — | AI split pointers |
| 2026-12-06 | `29cea5b5c` | 156 | nested total 947 | — |

- Commands: `git show <c>:CLAUDE.md | wc -l` for each commit touching CLAUDE.md or AGENTS.md; `.claude` totals by summing `git ls-tree` md files.
- Nested files at HEAD: infrastructure 146, scripts 130, clusters 124, security 114, opentofu 113, docs/architecture 110, observability 82, docs/superpowers 69, apps 59.
- Growth since 2026-09-17: clusters 75→124 (23 commits, largely live-state and AI-umbrella notes), scripts 93→130 (19 commits), infrastructure 134→146, root 136→156.
- Structure of the root file: identity; directory index; AI-split pointer; "How work gets done here" (worktree, rebase, evidence, write less, diagrams, ADR rule, English metadata, no co-author); "Non-negotiables" (pointer to constitution plus a 6-bullet summary); Deploying (contains live state); Validating; Skills table; Troubleshooting entry points; "compositions are not edited here".
- How it is kept small:
  - Measured against "Anthropic's own guidance is 200 lines per instruction file".
  - "A rule belongs in the directory it governs. Adding it to the root file re-creates the always-on problem" (ADR-0038 Consequences).
  - Long procedures live in skill `references/` (evidence.md 55 lines, prose.md 68 lines).
  - Nested files carry "traps" written as incident-backed paragraphs, e.g. opentofu/AGENTS.md "Two traps that cost a day each".
- What moved out:
  - `.claude/rules/*` were redistributed into nested files (2026-09-17).
  - The KCL rules left with the compositions (`16d8d2d1e`, 2026-08-19).
  - SDD skills were deleted (2026-08-18).
  - `improve-pr` was retired ("duplicated the built-in review").
  - `factory-handoff` was dropped because the factory CLI installs it (`56a12a2a5`).
- Instruction text is fenced from agent edits by `.policy.yml`; only the owner's sessions change it.

## What the human reads and what is trusted

- **Read:**
  - Designs at approval (Superpowers brainstorming ends in owner approval; status lines record "approved by the owner on 2026-09-29" and "Approved (user, 2026-08-29)").
  - "Owner rulings" on open decisions (gcp-parity design: "four owner rulings (D6, D8–D10)").
  - Every factory PR outside the two low-risk classes (`.policy.yml` "agent change approved by a maintainer").
  - ADRs.
  - The rendered-manifest diff comment on each PR ("No changes to the rendered desired state. ✅").
- **Trusted with evidence:**
  - The owner's own agent-written PRs merge with no second-party review. Trust rests on CI gates, in-session `/code-review`, and the evidence rule requiring "output cited as numbers or an exit code".
- **Trusted without reading:**
  - Renovate patch and minor updates.
  - Factory `docs-links` / `dead-links` changes under 21 lines (auto-merge, revocable per class after a revert).
  - Agent reviewer verdicts are explicitly advisory.
- **Never delegable to agents:** policy files, instruction files, the constitution, `docs/superpowers` and `docs/specs`, ADRs, AI pins and OpenBao policies (`.policy.yml` gate path list).
- **Author says** (how-this-is-built.md): "Review is the expensive step, and it is the one that pays." Backed: PR #2049's own review table, the verification findings, and #2738's closing comment.

## How practices changed over time

- 2023-08 → 2025-07: CI (pre-commit, kubeconform); GitHub issues; Renovate.
- 2023-12-06: PR-Agent AI review bot added (`addca9d6b`). Its "Review effort" labels appear on PRs 2024-01 to 2025-09, ~45/month.
- 2025-05-16: Cursor rules (`.cursor/rules`, Flux MCP rules).
- 2025-08-20: Claude Code replaces Cursor. CLAUDE.md 191 lines.
- 2025-08-29: PR-Agent moved from OpenAI to Gemini (`d5de005bc`).
- 2025-09-18: commit command drops co-author attribution.
- 2025-10-13: PR-Agent workflow deleted (`39e0a650a`).
- 2026-01-06: in-house SDD adopted, modelled on GitHub Spec Kit (`6583c0ef8`), with a spec issue template.
- 2026-01-24: SDD gains pipeline tracking, `spec-status`, an auto-archive workflow and phase/task issues (`dc4ba9f65`). CLAUDE.md peaks at 907.
- 2026-02-10: CLAUDE.md slimmed to 230; `.claude/rules` (broken scoping) and custom subagents added.
- 2026-04-18: SDD simplified to "4-command core flow, 3 artifacts".
- 2026-05: Superpowers becomes the workflow "in practice" (Author says, in the 2026-08-18 migration design; backed by `docs/superpowers` first commit `bb51f3756` 2026-05-09). The constitution is created.
- 2026-08-18:
  - SDD retired; Superpowers documented; constitution promoted; `/verify-spec` adopted (`f90d5ad03`, #1764).
  - Link gate added (#1765).
  - Worktree rule added after the wrong-PR incident (`cf8ed6a9b`).
- 2026-08-20: docs site; `docs/` retired into it; `lastVerified` stamps.
- 2026-08-21/22: ADR backfill; ADR-before-merge rule.
- 2026-08-23: doc-claims gate.
- 2026-08-25 → 09-05: verification reports written (7).
- 2026-09-12: Renovate automerge.
- 2026-09-17: AGENTS.md plus nested files plus `.agents/skills` (ADR-0038); `ship-it`/`sync-branch`; main-broken notifier.
- 2026-09-27 → 10-23: agent factory on this repo. `.policy.yml` (10-08), rulesets (10-07), kill-switch issue (10-04), ownership fence (10-16), `agent-checks.yaml` and test contract (10-23). Cohort experiment closed 10-15.
- 2026-10-16: AI platform split to its own repository, taking its specs, plans, ADRs, status page and runbooks.
- 2026-11 → 12: mostly pin bumps and live-session primary-cloud flips. No new verification reports. Evidence in PR bodies falls to 4%.
- 2026-12-07: `cnref-docs-check` skill for factory implementer and reviewer roles.

## Tried and abandoned

- **PR-Agent AI review bot.**
  - Lifetime: 2023-12-06 (`addca9d6b`) to 2025-10-13 (`39e0a650a`).
  - Replaced by in-session `/code-review`, `.claude/agents/*-reviewer.md`, and later factory reviewer agents.
  - Stated reason: none in the deleting commit ("chore: continue rebase"). Inferred: superseded by in-editor agents.
- **Cursor rules.**
  - Lifetime: 2025-05-16 to 2025-08-20, replaced by CLAUDE.md.
  - Echo: the Cursor-style `globs:` key reappeared in `.claude/rules` and broke scoping (ADR-0038).
- **`.claude/commands/`.**
  - Deleted 2026-01-18 (`6098135d4`), replaced by skills.
- **In-house SDD (spec → clarify → validate; `docs/specs/NNN/`; spec issue template; phase and task issues; `spec-status` dashboard; `spec-archive.yaml`).**
  - Lifetime: 2026-01-06 to 2026-08-18.
  - Replaced by the Superpowers plugin plus repo deltas.
  - Stated reasons (2026-08-18-superpowers-sdd-migration-design.md):
    - it "is documented everywhere … but is no longer used";
    - `spec-archive.yaml` "both failed to archive … and was found to interpolate the PR body directly into a shell script";
    - "docs/specs/ looks like an active pipeline when all eleven directories in it are merged work".
  - The task-per-issue tracker lasted one day (#1286 closed "consolidating into phase-level issues").
- **Path-scoped `.claude/rules/`.**
  - Lifetime: 2026-02-10 to 2026-09-17.
  - Replaced by nested AGENTS.md.
  - Reason: they never scoped; 701 lines always loaded (ADR-0038).
- **`/verify-spec` verification reports.**
  - Not formally dropped, but none written since 2026-09-05; 7 of 30 designs have one.
  - Partly replaced by verification tables in PR bodies (Aug/Sep), which then also declined.
- **Programme status tables in designs.**
  - Used 2026-08-18 to 2026-08-26, not repeated.
- **AI status page** ("the one place the AI platform's state lives").
  - Here from 2026-10-01 to 2026-10-16; moved to ai-native-ref.
- **`roadmap.md` and `llm-platform-future-paths`.**
  - Folded into the status page (`8ad4bc9ad` 2026-10-01; status.md: "A now-retired note … listed seven upgrade paths").
- **`technology-choices.md`.**
  - Retired into ADRs 2026-08-22.
- **Fully commented-out terramate workflows.**
  - Moved to `.github/workflows-disabled/` because they "recorded a failed run — permanent red on every branch" (README there).
- **Dagger CI engine.**
  - Removed 2026-09-21 (`7ead04cd1`) after spec issue #1595.
- **`factory-handoff` skill.**
  - Repo copy dropped 2026-10-27; the tool installs it.

## Claims versus evidence

- "Always-on context falls from 1,175 lines to 135" (ADR-0038). **Backed.** At `fc5cd2cce`, CLAUDE.md 474 + rules 701 = 1,175; AGENTS.md was 136 at `36208b5e1`, which counts the trailing line. Regrown to 156.
- "No fact was removed" (PR #2049 summary). The same PR's self-review table states the first version of the claim was false; the security-context trap was restored. **Corrected in-PR.**
- "Superpowers … has been the actual workflow since 2026-05" (migration design). **Partly backed:** first `docs/superpowers` commit 2026-05-09; most designs date from 2026-08-18 on (the May ones moved to ai-native-ref).
- "`validate-manifests.sh` is the single entry point CI runs" (AGENTS.md:120). **Backed** by `ci.yaml` and scripts/AGENTS.md ("CI calls the entry point below as `task ci:validate`").
- "`TM_CLOUD` is one of **seven** environment variables" (opentofu/AGENTS.md:43). **Backed:** exactly 7 distinct `TM_*` names in `opentofu/**/*.hcl|sh`.
- README Quickstart: "The committed configuration is **GCP-primary**". **Backed for the config** (`opentofu/config.tm.hcl:59 primary_cloud = "gcp"`), **contradicted by its own commands** (README:50-53).
- "[The constitution] is loaded automatically into agent sessions working in the relevant directories" (how-this-is-built.md). **Stale since 2026-09-17.**
- Skills tables in AGENTS.md and `.agents/skills/README.md` list 6 skills. **7 exist** at HEAD.
- `#2737` open as an unresolved instruction gap. **Fixed** in `opentofu/AGENTS.md`:111 by `505e316aa`.
- Agent claim in #2738: 3 doc-claim failures "pre-existing on main". **Inferred false**; they are overlay-path artefacts.
- Author says, in the README: "One person maintains cloud-native-ref". **Backed** by shortlog.

## Costs, limits, and what does not transfer

- **Suits** a single expert owner of an infrastructure reference project who:
  - runs live clusters and accepts spending money to verify;
  - values rationale as a product (it is a public teaching repository);
  - can build tooling (policy-bot rules, claim gates, a factory).
- The enforcement machinery is large. `.policy.yml` repeats a 30-path gate list per rule, guarded by `check-policy-gate-coverage.sh`. `agent-checks.yaml` must list every CI job. The doc-claims file needs its own regex tests.
- **Frozen dated artefacts** keep history honest but give no "now" view. Anyone adopting this needs a separate live status surface. Here that surface was the AI status page, and it left with the split.
- **Verification against a live cluster** is the most valuable check and the first to lapse: it needs a running cluster, human invocation, and money.
- **Pinning prose to config** works for scalar facts (versions, modes, names). It does not cover procedures (README commands) or semantics (how-this-is-built: "blind to meaning").
- **Putting live operational state in instruction files** creates churn proportional to how often the environment changes.
- **Does not transfer** to teams with multiple human reviewers: the owner-merges-own-agent-PR model has no second reader. Nor to repos without a renderable desired state, since the render-then-validate gate is what makes trust in agent output feasible here.

## Notable excerpts

- AGENTS.md@47d1eaa29:48-50: "**Never claim done without fresh evidence.** No "done / fixed / passing / ready" without a command run in the same response, with its output cited as numbers or an exit code."
- AGENTS.md@47d1eaa29:62-65: "**A technology choice with a rejected alternative needs an ADR before merge.** If you can name what it was chosen over, write the record. If nothing credible competed it is an installation, not a decision — say so in the PR rather than leaving it unsaid."
- ADR-0038: "a scoped-looking rule that silently always loads produces no error. This is the most likely explanation for instructions that had to be repeated across sessions despite being written down."
- docs/superpowers/plans/README.md:3-5: "Once its work merges it is **not** updated when the repository moves around it — a 2026-08 plan citing a 2026-09 path would be a retcon a reviewer could not distinguish from a real edit."
- .doc-claims.yaml:3-7: "a page asserted something the manifests contradicted, and every automated gate passed. … Nothing checks whether prose is *true*, because nothing can — in general. This file makes it checkable for the specific claims worth pinning."
- 2026-08-25-gcp-openbao-verification.md: "a design sentence like *"the instance service account needs `cloudkms.cryptoKeyEncrypterDecrypter` and nothing else"* can be read by three reviewers, restated in a plan, implemented faithfully, and still be false."
- scripts/AGENTS.md: "**A gate that can go red on something the repo cannot fix gets switched off.**"
- PR #2520 factory comment: "Auto-merge of the class `docs-links` goes back to human review until its recent merges pass without a revert (R41)."
- PR #2738 closing comment (Smana): "This PR's description also claimed an opentofu/AGENTS.md edit its diff does not contain."
- how-this-is-built.md: "**Counts rot silently.** Every hand-maintained tally checked during this migration was wrong … Prose explaining *why* something works has held up far better than any enumeration."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Nested, directory-scoped AGENTS.md with CLAUDE.md symlinks | P4, P5 | 2026-09-17 | in use (regrowing +13%) | `36208b5e1`; ADR-0038 |
| Measured instruction budget (200-line guidance, always-on vs lazy) | P4 | 2026-09-17 | in use | ADR-0038 |
| Instruction and policy files fenced from agent edits | P4, P10 | 2026-10-08 | in use | `.policy.yml` gate paths |
| Evidence rule: fresh command, cited exit code | P10, P1 | 2026-04 (rules/process.md) → AGENTS.md 2026-09-17 | in use in text; PR-body evidence fell to 4% by 2026-12 | evidence.md; PR stats |
| Superpowers design → plan → execute, committed artefacts | P6, P7, P9 | 2026-05 (documented 2026-08-18) | in use, rarer | docs/superpowers/AGENTS.md |
| Frozen dated plans and designs (no retcon) | P8, P6 | 2026-09 | in use | plans/README.md |
| Programme design with workstream status table | P1, P7 | 2026-08-18 | changed (not repeated after 08-26) | gcp-support-design.md:210-221 |
| `/verify-spec` live verification reports | P7, P10 | 2026-08-18 (SDD predecessor 2026-07) | abandoned in practice after 2026-09-05 | 7 verification files |
| Platform constitution plus compliance checklist | P7, P6 | 2026-05-09 | in use, partly stale | docs/platform-constitution.md |
| ADR required for any choice with a rejected alternative; backfill | P6 | 2026-08-22 | in use | `6a18a81ba`; decisions/_index.md |
| Dated reversal comments next to code | P6, P3 | 2026-08 | in use | compute.tf:168-180 |
| `.doc-claims.yaml` prose-to-config claims gate | P8, P2 | 2026-08-23 | in use (35 claims) | `a56712cf0`; .doc-claims.yaml |
| Link gate plus doc-path gate plus nightly dead-link scan | P8 | 2026-08-18 / 08-20 / 10-23 | in use | scripts/ci/*; dead-links.yaml |
| `lastVerified` page stamps | P8, P1 | 2026-08-20 | decaying (66/108 still 2026-08) | website front matter |
| Render-then-validate, `Skipped: 0` | P10 | 2026-07-15 (SPEC-007) | in use | scripts/AGENTS.md |
| Gate per recurrence class (substitution, cloud-shape, zitadel floor, notifier test) | P2 | 2026-08 → 10 | in use | scripts/AGENTS.md |
| Worktree per task, branch from origin/main | P9 | 2026-08-18 | in use | `cf8ed6a9b`; AGENTS.md:39-42 |
| `ship-it` ordered pre-merge pipeline | P10 | 2026-09-17 | in use | .agents/skills/ship-it |
| Prose-pruning gauntlet ("say it once") | P12, P8 | 2026-09-17 | in use | ship-it/references/prose.md |
| Repo split by boundary, plus host contract and boundary checker | P5, P11, P12 | 2026-08-19; 2026-10-16 | in use | AGENTS.md:22-35; check-ai-boundary.py |
| Agent factory: label-driven issues → agent PR → advisory agent review | P9, P11 | 2026-09-27 | in use | #2738; agent-factory.yaml |
| Per-class merge trust (live, shadow, disabled), revoked on revert | P10 | 2026-10-08 | in use | .policy.yml; PR #2520 |
| Test contract for agent-written tests | P10, P2 | 2026-10-23 | in use | test-contract.yaml |
| Kill-switch issue label | P11 | 2026-10-04 | in use | #2188 |
| Main-broken notifier issue | P2, P11 | 2026-09-17 | in use, saturated | #2592 |
| Renovate patch/minor automerge | P11 | 2026-09-12 | in use | `25c6a83d4` |
| In-house SDD with spec issues and `spec-status` dashboard | P1, P3, P9 | 2026-01-06 | abandoned 2026-08-18 | `f90d5ad03`; migration design |
| Path-scoped `.claude/rules/` | P4 | 2026-02-10 | abandoned 2026-09-17 | ADR-0038 |
| PR-Agent AI review bot | P10 | 2023-12-06 | abandoned 2025-10-13 | `addca9d6b`; `39e0a650a` |
| AI status and roadmap page | P1, P3 | 2026-10-01 | moved to ai-native-ref 2026-10-16 | status.md history |
| Live-cluster state written into AGENTS.md and README | Other | 2026-10-17 | in use, churning | AGENTS.md:88 flips |

## Open questions and thin evidence

- **Model-written share is inferred.** Trailers are banned by policy. I rely on message-length shift, first-person agent prose in PR bodies, "Verifier: Claude" and the README statement. Line-level attribution between owner-typed and agent-typed text is not possible from git.
- **PR-body statistics** cover only the owner's closed PRs on pages 1–16 (2025-12 → 2026-12). I did not separate the work-mix effect from the decline in ceremony.
- **Not inspected:**
  - The Project board.
  - The ai-native-ref, crossplane-configuration and maku repositories. The AI status page, AI specs and factory internals continue there, so the factory's own management practices (rooms, planners, cohort results) are seen here only from the outside.
- **Unresolved:** whether #1589 (runlore default-deny) is resolved at HEAD; whether the 12 comments on #2592 represent 12 distinct breakages or one long one.
- **Unmeasured:** whether the plans' unticked boxes were ever ticked on feature branches before squash merge. Squash merges hide branch history.
