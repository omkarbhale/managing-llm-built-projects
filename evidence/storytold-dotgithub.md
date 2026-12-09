# storytold/.github

The organisation-wide community-files repository: it holds one default pull request template, which every storytold repository without its own template inherits, mirroring the description order set in craft-contrib's `standards/pull-requests.md`.

## Studied

- URL: https://github.com/storytold/.github
- HEAD studied: `1b4704f0a8f59cf0faba97ec140629a2d40b6f61`, 2026-11-19 22:20:29 -0500 (2026-11-20 03:20 UTC), "Merge pull request #1 from aiongg/pr-template".
- Clone: full clone at `/tmp/claude-1000/s/562493055157/scratchpad/repos/storytold-.github` (API size 2 KB).
- Date of study: 2026-12-09.
- Sources: both files at HEAD, full history (3 commits, with patches), the only pull request (1 of 1, read in full), issues (0), labels (9 defaults). For context, read-only: `standards/pull-requests.md` and `rfcs/0072-shared-agents-md.md` in the craft-contrib clone (HEAD `1eaa257`, 2026-12-07); a sample of pull request bodies in storytold/craft-repo-status-app and storytold/craft-pr-review-tool to see whether the template is used.
- This is a two-file repository. Sections are short and say so.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | No. 2 files: `README.md` (5 lines), `.github/pull_request_template.md` (21 lines). | `git ls-files`; `wc -l` |
| Long-lived | No. All 3 commits on 2026-11-20 (UTC), within 14 minutes. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c` (3 in 2026-11) |
| Commits | 3 | `git rev-list --count HEAD` |
| Authors | aiongg 3 (two web-flow commits under the noreply address, one direct). No bots. | `git shortlog -sne HEAD` |
| Model-written signals | 0 trailers, 0 "Generated with" footers. Not determinable. | `git log --format=%B \| grep -iE '^co-authored-by:'` |
| One person or tiny team | One account wrote and merged everything (aiongg). | PR https://github.com/storytold/.github/pull/1 |

Verdict: does not qualify (tiny, one day); it matters as the organisation's single place for an inherited PR-description standard.

## What the project is

- README.md at `1b4704f`: "Default community files for storytold repositories. A repository that has no file of its own uses the one here." and "`.github/pull_request_template.md`: the pull request description, in the order craft-contrib's standards/pull-requests.md sets. It changes with that document: wording fixes are ordinary pull requests, and a change to the order or the sections follows the document's own process (RFC-0013 point 5)."
- The template (21 lines) asks for, in order: a first line saying "what the user gains", `Fixes #` "only when this fixes the whole issue; otherwise 'Part of #N.' and what is left", **What the user saw**, **Cause**, **What changed** ("and why the change is this wide and no wider"), **Test** ("its name and what it checks"), **Verification** ("what ran and where ... and what did not run"), and a note that "A UI change adds the Accessibility section from standards/accessibility.md."

## The management surface

| Artefact | Path | Purpose | Size | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Default PR template | `.github/pull_request_template.md` | Fixed description shape for every storytold PR without a local template | 21 lines | 2026-11-20 (`dfbe229`) | same | aiongg (PR #1) | Unchanged since creation; its source standard has changed since (see P8) |
| README | `README.md` | Explains inheritance and the change process for the template | 5 lines | 2026-11-20 (`b7c4e13`) | 2026-11-20 (`dfbe229`) | aiongg | Yes |

No workflows, issue templates, CODEOWNERS, CONTRIBUTING, SECURITY or FUNDING files exist here (`git ls-files`).

## How work flows

One unit: aiongg opened https://github.com/storytold/.github/pull/1 on 2026-11-20 03:06 UTC: "Adds the org-wide default pull request template, in the description order of craft-contrib's standards/pull-requests.md (RFC-0072). Repositories without their own template use it; the RFC-0072 rollout PRs remove the per-repository templates." No review, no comments; aiongg merged it 14 minutes later (03:20 UTC). It was opened about ten minutes before RFC-0072 rollout PRs such as https://github.com/storytold/filmcraft/pull/5090 (03:16 UTC), https://github.com/storytold/craft-skills/pull/1 and https://github.com/storytold/crafthub/pull/4 (both 03:18 UTC), and merged a few minutes after they were opened, so the template and the per-repository rollouts went out together.

## Findings by problem

### P10 Cannot trust the output

- What they do: make every PR description carry the same checkable claims: cause, scope argument ("why the change is this wide and no wider"), the named test, and verification including "what did not run". craft-contrib `standards/pull-requests.md` (at `1eaa257`) adds: "A check that did not run MUST NOT be reported as passed" and "Reviewers check the description against this list, and a maintainer MAY ask for a missing section; no CI check enforces it."
- Evidence of use elsewhere: agent-written PRs in sibling repositories already report what did not run, for example https://github.com/storytold/craft-repo-status-app/pull/56 ("No code changed, so I did not run `make check` or `make test`") and https://github.com/storytold/craft-repo-status-app/pull/43 ("`make test` and `make check` pass. Not checked in the running app."). Those PRs were opened before or without this template's headings (they use their own headings), so they show the norm, not the template.
- Where it breaks: nothing enforces the template (stated in the standard itself). Inferred: its value depends on reviewers reading descriptions; in craft-repo-status-app most PRs were self-merged within seconds (see that evidence file), so the description is written but not read by anyone else.

### P3 Deferred things vanish

- What they do: the `Fixes #` line forbids closing an issue on a partial fix: "only when this fixes the whole issue; otherwise 'Part of #N.' and what is left" (template line 9). This keeps the remainder attached to the issue rather than lost when GitHub auto-closes it.
- Evidence of effect: none in this repository; it has no issues or PRs other than #1.

### P8 Documents drift from the code

- What they do: the README names the source document and says the template "changes with that document" (README.md line 5).
- Drift check: I compared the template to craft-contrib `standards/pull-requests.md` at `1eaa257`. The seven "Description" items match the template's order and wording closely (first line, Fixes/Part of, what the user saw, cause, what changed and why this wide, the test, verification). The standard's history after the template was written shows one commit, `c7a41c8` (2026-12-04, "Standards: rule changes follow RFC-0000 §1.2") (`git log -- standards/pull-requests.md`); its diff changes only the process sentence ("Changing a rule needs an RFC." became "Changing a rule follows RFC-0000 §1.2."), and the Description list at `118443f` (2026-11-19, the version the template was copied from) is the same as at `1eaa257`. So the template is not out of date. Inferred: a two-copy arrangement (standard plus template) that has held for three weeks; there is no automated check tying them together.
- The README cites "RFC-0013 point 5" for the change process; the standard itself now says changes follow "RFC-0000 §1.2" (`standards/pull-requests.md` line 5 at `1eaa257`). Inferred: the README's process reference is already stale.

### P12 Document sprawl

- What they do: one inherited template at the organisation level instead of one per repository; PR #1 says the rollout PRs "remove the per-repository templates".
- Evidence: neither storytold/craft-repo-status-app nor storytold/craft-pr-review-tool has its own PR template (`git ls-files` in each), so both inherit this one.

No evidence found for: P1, P2, P4, P5, P6, P7, P9, P11.

## Intent and status: the hypothesis

Not found. The template is a per-change report format, not a record of high-level wishes or of where the product stands.

## Instruction files in detail

None. The repository has no agent instruction file. The PR template is an instruction to authors (human or agent) in HTML comments (e.g. "Keep it short and delete any line that doesn't apply.", template line 4).

## What the human reads and what is trusted

- The template shapes what a reviewer reads: user-visible effect first, then cause, scope, test, and what was and was not verified. The standard states reviewers check descriptions by hand and no CI enforces it.

## How practices changed over time

- 2026-11-20 03:06 UTC: repository created (`b7c4e13`).
- 2026-11-20 03:06-03:20 UTC: template added and merged (`dfbe229`, PR #1).
- No change since.

## Tried and abandoned

Per-repository PR templates, replaced by this org-wide default (PR #1 body: "the RFC-0072 rollout PRs remove the per-repository templates"). I did not verify those removals in other repositories.

## Claims versus evidence

- README says the template follows `standards/pull-requests.md`'s order: backed (compared at craft-contrib `1eaa257`).
- README says changes follow "RFC-0013 point 5": the standard now points to RFC-0000 §1.2 (`c7a41c8`, 2026-12-04); the README's reference is stale.

## Costs, limits, and what does not transfer

- Cheap: 21 lines, written once. The cost is the second copy of the standard's list, which must be kept in step by hand.
- Suits an organisation with many repositories and many outside or agent contributors. A solo developer gains little unless they read the descriptions their agents write.

## Notable excerpts

- Template line 9: "Fixes #<!-- only when this fixes the whole issue; otherwise "Part of #N." and what is left -->"
- Template line 15: "**What changed:** <!-- and why the change is this wide and no wider -->"
- Template line 19: "**Verification:** <!-- what ran and where (CI, a test run, a check in the app), and what did not run -->"

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Org-wide inherited PR template | P10, P12 | 2026-11-20 | In use | `.github/pull_request_template.md` at `1b4704f` |
| "Part of #N and what is left" instead of closing on partial fixes | P3 | 2026-11-20 | In use | template line 9 |
| Verification section must name what did not run | P10 | 2026-11-20 | In use | template line 19; craft-contrib `standards/pull-requests.md` |
| Template declared a copy of a standard, changed only with it | P8 | 2026-11-20 | In use; process reference stale | README.md line 5 |

## Open questions and thin evidence

- Whether contributors actually fill the template: the PRs I read in sibling repositories (opened by maintainers or agents) use their own headings; I did not sample PRs opened after 2026-11-20 in the app repositories.
- Evidence is thin: one day of history, one PR, no review.
