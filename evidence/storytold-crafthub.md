# storytold/crafthub

A three-commit placeholder repository ("Placeholder for merges") whose only substance is the organisation's shared agent rules file and three open feature-request issues; the actual CraftHub design is discussed in other repositories.

## Studied

- URL: https://github.com/storytold/crafthub
- HEAD studied: `72366b743bcab3bc83f7b3d062e2909f17850182`, 2026-11-24 11:15:28 -0500 ("Merge pull request #5 from FredApps/agents-md-rfc-0072").
- Clone: full clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/storytold-crafthub` (API size 5 KB).
- Date of study: 2026-12-09.
- Sources: every file at HEAD (3), the whole history (3 commits), all pull requests (2 of 2, read in full), all issues (3 of 3, read in full with comments), labels (9 defaults), the repository's public event feed (last 24 events), the only branch (`main`). For context, read-only: craft-contrib clone (HEAD `1eaa257`) for RFC-0072 and RFC-0020, and the craft-common-actions clone (HEAD `18fba6c`).
- The repository is tiny; sections are short and say so.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | No. 3 files: `README.md` (1 line), `AGENTS.md` (69 lines, 8,315 bytes), `CLAUDE.md` (1 line). No code. | `git ls-files`; `wc -l`, `wc -c` |
| Long-lived | No. 2026-10-15 to 2026-11-24; 1 commit in 2026-10, 2 in 2026-11. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` |
| Commits | 3 (README, one PR commit, its merge) | `git rev-list --count HEAD` |
| Authors | tanish2k09 1, FredApps 1, aiongg 1 (merge). No bots. | `git shortlog -sne HEAD`; commits API for handles |
| Model-written signals | 1 of 2 non-merge commits carries `Co-Authored-By: Claude Opus 5.5` (`c87b741`); PR #5 body ends "Generated with [Claude Code]". | `git log --format=%B \| grep -iE '^co-authored-by:'` |
| One person or tiny team | No single owner; three accounts; issues from outsiders. | `gh-axi issue list -R storytold/crafthub --state all` |

Verdict: does not qualify (tiny, six weeks, no product); useful only as a second sample of the org-wide rules rollout and of feature requests filed against an empty repository.

## What the project is

- README.md at `72366b7`: "Placeholder for merges" (the whole file).
- AGENTS.md `## This repository` at `72366b7`, lines 66-69: "A placeholder repository with only a README. There is no code, build or check yet."
- The CraftHub idea itself lives elsewhere: craft-contrib `rfcs/0020-live-collaboration.md` (line 60-62 at `1eaa257`) refers to "the CraftHub (storytold/figcraft#357)" proposal and calls it "itself a generalization of figcraft-collab by its own description". The status dashboard does not watch this repository (`DEFAULT_REPOS` in storytold/craft-repo-status-app `crates/craft-core/src/config.rs` at `b35f491` lines 29-58 has no crafthub entry).

## The management surface

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Shared agent rules plus repository section | `AGENTS.md` | Org-wide 37 rules between `craft-agents` markers (source craft-contrib `e0bf5c9`), then `## This repository` | 69 lines, 8,315 bytes (174 bytes of repository section) | 2026-11-24 (`c87b741`) | same | FredApps with Claude Opus 5.5 (trailer) | Stale against current source (see P8) |
| Claude Code pointer | `CLAUDE.md` | `@AGENTS.md` | 1 line | 2026-11-24 | same | same | Yes |
| Issues | GitHub | 3 open feature requests, no labels, no assignees | - | 2026-10-15 to 2026-10-24 | 2026-11-06 (last comment) | outside users; replies by hasan-sdaif and AbdurRauf-01, follow-ups by the requester koraykoska (2026-10-19) | No triage visible |
| Labels | GitHub | 9 defaults, none used | - | - | - | - | Unused |

No plans, status files, decision records, workflows or templates exist here.

## How work flows

Unit 1, the rules rollout (two attempts):
1. aiongg opened https://github.com/storytold/crafthub/pull/4 as a draft on 2026-11-20 03:18:07 UTC with the same body as https://github.com/storytold/craft-skills/pull/1 (copy from craft-contrib `5b1a2b1`), and closed it at 03:19:45, unmerged, with no comment.
2. Four days later FredApps opened https://github.com/storytold/crafthub/pull/5 (2026-11-24 12:08 UTC), citing "rollout step 3: 'A repository without an `AGENTS.md` gets one'", copying from craft-contrib `e0bf5c9`, and stating "`house_rules.py check` from craft-common-actions passes on the new file." Body ends "Generated with [Claude Code]"; the commit has a Claude trailer.
3. No review, no comment. aiongg merged it at 16:15 UTC (merge commit `72366b7`).
- Inferred: two different operators ran the same rollout on the same repository four days apart; the first was withdrawn without a recorded reason. The duplicate is what the shared rules 5 and 34 ("search open and closed issues and PRs for the same work"; "SHOULD NOT open a duplicate") exist to prevent; here the first was closed before the second, so no duplicate was open at once.

Unit 2, feature requests:
- https://github.com/storytold/crafthub/issues/1 (SSO, koraykoska, 2026-10-15) and https://github.com/storytold/crafthub/issues/2 (multi-account, same day). Both got same-day replies from hasan-sdaif (2026-10-15 14:03 UTC), on #1 "it's now recorded as a roadmap item with this issue as its source", on #2 "recorded in the roadmap with this issue as its source", each describing "the initial contribution", an "identity milestone's rules crate" and "`auth.mode` (`off | local | oauth`)".
- https://github.com/storytold/crafthub/issues/3 (FileCraft proposal, JayBrown, 2026-10-24); the only reply (AbdurRauf-01, 2026-11-06) points to a Discord channel.
- None of the three has a label, assignee, linked PR or close.

## Findings by problem

### P3 Deferred things vanish

- Evidence: issues #1 and #2 are answered with "recorded as a roadmap item with this issue as its source" (hasan-sdaif, 2026-10-15). No roadmap, code, crate or branch exists in this repository: one branch (`main`), three files, README "Placeholder for merges" (`gh-axi api repos/storytold/crafthub/branches`; `git ls-files`). The full comments say where it was to live: "the platform code is ready to land here as one PR for line-by-line review", blocked because "GitHub refuses to fork an empty repository"; "The moment that exists, the PR opens with the roadmap already carrying this request" (#1, linking https://github.com/storytold/figcraft/issues/357). The first commit (`ca18a57`) came about 14.5 hours later (2026-10-16 04:35 UTC); no such PR was ever opened (the only PRs are #4 and #5).
- Problem visible: yes; requests are acknowledged as recorded, but the record is not in the repository they were filed in, and the issues have been open for eight weeks without labels.

### P4 The instructions keep growing

- Same pattern as storytold/craft-skills: the repository section is 174 of 8,315 bytes (2%) (`sed -n '/craft-agents:end/,$p' AGENTS.md | wc -c`); inferred: most of the other 98% are rules about code, lints, `unsafe` and crates that have nothing to act on in a README-only repository.
- The section keeps itself small by stating facts and linking: "- More: [README.md](README.md)." (AGENTS.md line 69).

### P8 Documents drift from the code

- The copied block's source is craft-contrib `e0bf5c9`, but its sha256 (`41dc0e35...`) equals the one in craft-skills, whose source is `5b1a2b1`. I checked: `git show e0bf5c9:standards/app-agents.md | sha256sum` and the same for `5b1a2b1` both give `41dc0e35...`; the file did not change between those commits. At craft-contrib HEAD (`1eaa257`, 2026-12-07) the file's sha256 is `20a1813e...`; rules 1, 2, 20, 26 and 33 differ. No update PR has reached this repository (only PRs #4 and #5 exist).
- No workflow runs the integrity check here (`git ls-files` has no `.github/`), so RFC-0072's "an intact older copy warns that it is stale" (point 5) never fires in this repository.

### P12 Document sprawl

- The repository name suggests a home for CraftHub, but its design is in https://github.com/storytold/figcraft/issues/357 (per craft-contrib RFC-0020 line 60) and its stated roadmap is somewhere else again (issue replies). Feature requests landed in the empty repository and one responder redirected a requester to Discord (issue #3). Inferred: with placeholder repositories, outsiders cannot tell where a topic lives.

No evidence found for: P1, P2, P5, P6, P7, P9, P10, P11.

## Intent and status: the hypothesis

Not found. Wishes arrive as issues (#1, #2, #3); a maintainer says they are recorded in a roadmap that is not in this repository, and nothing here shows where they stand.

## Instruction files in detail

| File | Commit | Date | Lines | Bytes | Note |
|---|---|---|---|---|---|
| `AGENTS.md` | `c87b741` | 2026-11-24 | 69 | 8,315 | Only version. Lines 1-64 shared block (source `e0bf5c9`), ending with the `## This repository` heading (line 63) and the end marker (line 64); lines 66-69 the repository text |
| `CLAUDE.md` | `c87b741` | 2026-11-24 | 1 | - | `@AGENTS.md` |

Structure and layering as in storytold/craft-skills (same shared text, byte-identical block). Nothing moved out: there was no earlier instruction file (PR #5: "No rules are removed: the repository had no agent file before.").

## What the human reads and what is trusted

- PR #5 merged with no review and no comment, on the strength of the author's statement that `house_rules.py check` passed (PR body). No CI exists to confirm it. Inferred: for rollout PRs into placeholder repositories, the maintainers trust the author's (agent's) check report.

## How practices changed over time

- 2026-10-15: README-only repository created (`ca18a57`, tanish2k09).
- 2026-10-15 to 2026-10-24: three feature requests filed by outsiders.
- 2026-11-20: first rollout PR #4 opened and withdrawn within two minutes.
- 2026-11-24: shared `AGENTS.md` adopted via PR #5, model co-authored, merged unreviewed.

## Tried and abandoned

- PR #4 (aiongg, 2026-11-20): the RFC-0072 copy at `5b1a2b1`, opened as a draft and closed after 98 seconds, unmerged, no stated reason. Replaced by PR #5 (FredApps, 2026-11-24). Inferred reason: unknown; possibly the batch script opened it in error or the repository was not ready.

## Claims versus evidence

- Author says (hasan-sdaif on issues #1 and #2) the requests are "recorded as a roadmap item" and describes an "initial contribution" with an identity crate: not backed by this repository (no code, no roadmap, no other branch).
- PR #5 says "`house_rules.py check` from craft-common-actions passes on the new file": plausible (the block's sha256 matches its source at `e0bf5c9`, which I reproduced), but no CI run exists to show the check ran.

## Costs, limits, and what does not transfer

- A placeholder repository attracts feature requests and process work (rules rollout) but has no owner workflow to triage either. For a solo developer this does not apply; for a large organisation the lesson is that empty repositories need either a pointer to where the work lives or no public issues.

## Notable excerpts

- README.md (`72366b7`): "Placeholder for merges"
- PR #5 body (FredApps, 2026-11-24): "Adds the shared `AGENTS.md` from storytold/craft-contrib, as RFC-0072 asks of every repository in its list (rollout step 3: 'A repository without an `AGENTS.md` gets one')."
- Issue #1 reply (hasan-sdaif, 2026-10-15): "it's now recorded as a roadmap item with this issue as its source."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Shared rules copied verbatim between hash-stamped markers | P4, P6, P8 | 2026-11-24 | In use; copy stale | `AGENTS.md` line 1 at `72366b7` |
| `CLAUDE.md` as `@AGENTS.md` | P4 | 2026-11-24 | In use | `CLAUDE.md` at `72366b7` |
| Repository section that states facts and links the README | P4, P12 | 2026-11-24 | In use | `AGENTS.md` lines 66-69 |
| Acknowledge feature requests as "recorded in the roadmap" | P3, P7 | 2026-10-15 | Unverifiable here | https://github.com/storytold/crafthub/issues/1 |

## Open questions and thin evidence

- Whether the "roadmap" that issues #1 and #2 were recorded in exists anywhere: the replies say it would arrive with a platform-code PR to this repository, which was never opened; I did not search the rest of the organisation for it.
- Why PR #4 was withdrawn.
- Very little evidence overall: three commits, two PRs, three issues.
