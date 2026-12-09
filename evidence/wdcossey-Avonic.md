# wdcossey/Avonic

A recreation of Ionic Framework's web components (md mode) as an AvaloniaUI (.NET) control library. A second attempt ("v2", from 2026-10-14) after a discarded v1, built almost entirely by Claude Code sessions, sometimes in parallel "swarms", with one maintainer who merges.

## Studied

- URL: https://github.com/wdcossey/Avonic
- HEAD studied: `ce85e1b2` (2026-12-08 15:43 UTC, "Merge pull request #369 from wdcossey/chore/trimming-349"), branch `main`.
- Clone: full clone (repo size 43,029 KB by `gh-axi api repos/wdcossey/Avonic --jq .size`), at `/tmp/claude-1000/s/562493055157/scratchpad/repos/wdcossey-Avonic`. I also fetched tags and read the `origin/v1` branch and the tags `v1-initial`, `v1-docs-oct`, `v2-components-done`.
- Date of study: 2026-12-09.
- Sources: git history (1,130 commits on `main`, plus v1's 7); every markdown management file listed below, read in full or in the sections cited; CLAUDE.md measured at all 117 commits that touched it. GitHub: I listed all 369 issues and PRs with `gh api repos/wdcossey/Avonic/issues?state=all` (160 issues, 209 PRs, all read for titles, labels, dates, authors and body patterns) and the 44 issue/PR comments the comments endpoint returned. I read these in full: issues #3, #7 (two of the 47 plan issues), #131, #155, #164, #226, #242, #266 (the follow-up chain), #167, #176 (a recurring bug), #232 (a review-level trial), #293, #324, #347 (December: the kitchen sink and the review sweep); PRs #57 (ion-label), #73 (the first swarm's roll-up), #320 (the CLAUDE.md trim, with its comment), #357 (a December bug fix). I sampled the PR list every sixth number and checked GitHub reviews and size for 11 PRs.

## Qualification

| Criterion | Measure | Source or command |
|---|---|---|
| Large | 2,391 tracked files. C#: 188,642 lines (src 72,099; tests 107,597; samples 6,295; tools 2,651). AXAML 25,723 lines. 287 markdown files, 91,694 lines (241 under `docs/components`). 4,832 `[Fact]`/`[Theory]` attributes plus 1,183 `InlineData` rows. The README badge says "5,900+" tests, and PR #320 reports "5,907 passed, 9 skipped". | `git ls-files`; `( cd <clone> && git ls-files -z -- '<area>/*.cs' \| xargs -0 cat \| wc -l )`; `git grep -hcE '^\s*\[(AvaloniaFact\|Fact\|AvaloniaTheory\|Theory)' -- tests` |
| Long-lived | v2 (`main`) runs from 2026-10-14 to 2026-12-08, about 8 weeks. Commits by month: 2026-10: 5, 2026-11: 930, 2026-12: 195. There are no commits between 2026-10-15 and 2026-11-05. v1 (branch `v1`, 7 commits, 2026-03-15 to 2026-03-30) was discarded, and `main` is an orphan branch that does not contain it. GitHub's created_at is 2026-03-15. | `git log --format=%ad --date=format:%Y-%m \| sort \| uniq -c`; `git rev-list --count origin/v1`; bootstrap commit `4abf4e8a` body: "Fresh start on an orphan branch after the v1 review" |
| Mostly model-written | All 869 non-merge commits carry a `Co-Authored-By: Claude` trailer (I checked each one: none lacks it). The trailers: Opus 5.5 882, Fable 5.1 10, Fable 5.2 3. Six commits are authored by "Claude" itself (cloud sessions, with a `Claude-Session:` trailer). All 209 PR bodies contain "Generated with [Claude Code]". Of the issues, 47 plan issues and 55 of the 113 later ones carry a Claude Code footer. | `git log --format=%B \| grep -iE '^co-authored-by:' \| sed 's/<.*//' \| sort \| uniq -c`; per-commit loop over `git log --no-merges`; `jq` over the issues dump |
| One person or tiny team | One human, wdcossey, under three identities: `wdcossey@github.com` 771, the noreply address 197+2, "William David Cossey" 154 (mostly merge commits). Claude has 6. Every PR and issue is opened by `wdcossey` (209/209, 160/160). 208 PRs are merged and one (#362) is open; all 11 sampled were merged by `wdcossey`. | `git shortlog -sne HEAD`; `jq -r '.[].user.login'`; `gh api repos/wdcossey/Avonic/pulls/N --jq .merged_by.login` (11 sampled) |

Verdict: large, mostly model-written and run by one person, yes. Long-lived only in part: about 8 weeks of very intense work (up to 125 commits a day), not months. The scout's "about 9 months" counts from repository creation and from v1, which `main` does not contain. The intensity makes up for the short span on P4, P11 and P12: CLAUDE.md went from 5 KB to 85 KB in 7 weeks.

## What the project is

- Purpose: "A faithful recreation of Ionic Framework's components for AvaloniaUI — mobile and tablet first, desktop supported" (README.md@ce85e1b2 l.13-14). "Faithful" is defined as behaviour recreated from Ionic's implementation, an API that mirrors Ionic's (every prop, event, method and slot either present or given a written reason), and visuals that recreate md mode as one skin, with every Ionic CSS variable as an `Avonic.*` resource key (README.md l.42-50; ADR 0001).
- Status claimed: every in-scope component of Ionic 9 is done, 90 elements; the router family is out of scope; 0.0.1-alpha is on NuGet (README.md l.39-41, l.57-129).
- Layout (CLAUDE.md@ce85e1b2 "Repository" l.20-110):
  - `src/Avonic.Components`: behaviour, no visual opinion. Shared infrastructure lives in `Behaviors/`, `Gestures/`, `Overlays/` and `Animation/`, and controls in `Controls/<Name>/`.
  - `src/Avonic.Themes`: md templates, tokens and `Styles/` for `::slotted` rules.
  - `src/Avonic.Fonts.Roboto`, and `src/Avonic` (an umbrella package).
  - `tests/Avonic.Components.Tests`: Avalonia.Headless with xUnit v3, frame capture and a style budget.
  - `samples/`: a sample app, Android heads, a starter app and a "kitchen sink".
  - `tools/`: Node and C# tools that read Ionic's npm package, render real Ionic in headless Chromium, run deliberate-breakage (mutation) runs, drive a real window, and pack.
- The reference material is Ionic's npm package (`@ionic/docs/core.json` as the API spec, the `.js` and `.md.css` as the implementation). It is fetched by `npm install` and not committed (CLAUDE.md l.186-203).
- Stack: Avalonia 12.1.4. Libraries target net8.0 to net11.0, built with the .NET 11 SDK (Directory.Packages.props l.3; Directory.Build.props l.18; global.json). I checked each of these against CLAUDE.md's statements, and they match.

## The management surface

| Artefact | Path | Purpose | Size at HEAD | Created | Last changed | Written by | Still maintained |
|---|---|---|---|---|---|---|---|
| Agent instruction file | `CLAUDE.md` | Persona, repository map, component table, Ionic reference paths, about 202 "mechanical" mapping rules, 8 rules. Says it "states only what exists". | 438 lines, 60,177 B | 2026-10-14 `4abf4e8a` | 2026-12-06 `25214831` | Claude (all 117 touching commits carry the trailer); the human steers | Yes: 117 commits, 113 of them since 2026-11-05 |
| Process | `docs/PROCESS.md` | "The component loop": plan, build, compare, review, document. Issue labels, review levels, roll-up rules. | 170 lines, 11.5 KB | 2026-10-14 | 2026-12-04 | Claude | Yes, 23 commits |
| Brief for parallel agents | `docs/infra/swarm-brief.md` | Given to each of 2-3 agents in worktrees: which shared files not to edit, "how to get this right" (mistakes already made), "Avalonia facts already learned", review and PR rules, what to report back | 193 lines, 21 KB | 2026-11-06 `1a299e00` | 2026-12-04 | Claude, in roll-ups | Yes, 24 commits; last change 12-04, after swarms ended |
| Roadmap | `docs/ROADMAP.md` | Scope (94 Ionic components, 89 targeted), Done summary, follow-ups, "After the tiers", out of scope with dated reversals | 76 lines, 6.9 KB (peaked at 149 lines, 20.8 KB) | 2026-10-14 | 2026-12-04 `6e61f362` (trimmed) | Claude | Yes |
| Post-mortem of v1 | `docs/LESSONS_LEARNED.md` | Why v1 was discarded; principles for v2 | 207 lines | 2026-10-14 (from v1 branch `3ab706e4`) | unchanged since | Claude, in a v1 review | Frozen, by design |
| Founding conversation | `docs/history/CHAT.md` | v1's design chat (March 2026), "preserved as a reference" | 207 lines | 2026-10-14 | unchanged | carried over from v1 | Frozen. LESSONS_LEARNED says its decisions were wrong. |
| Decision records | `docs/decisions/0001`-`0005` | One md skin; decisions from the first swarm; Material 3 as a second theme; keep components Ionic deprecates; don't copy an Ionic bug | 29-99 lines each | 0001 2026-10-14; 0002 11-06; 0003 11-16; 0004 11-17; 0005 11-19 | 2026-12-04 (`915f5e4d`) | Claude, recording the maintainer's rulings | Yes |
| Per-component dossiers | `docs/components/<ion-tag>/{PLAN,COMPARISON,README}.md`, `ref/`, `compare/` | Plan (API checklist, behaviours), side-by-side comparison with real Ionic, docs with `Status:` line and Known gaps | 72 folders; 54 PLAN, 54 COMPARISON, 72 top-level README, 48 `ref/README.md` (generated); 85,125 md lines | 2026-10-14 onward | ongoing | Claude; `ref/` generated by `tools/ionic-ref/render.js` | Yes |
| Infrastructure docs | `docs/infra/<topic>/README.md` (+PLAN) | auto-discovery, colour system, gesture, overlays, performance, accessibility, packaging, ionic-base, and others | 26 md files | 2026-11-05 onward | ongoing | Claude | Yes |
| Upstream-issue ledgers | `docs/infra/avalonia-issues.md`, `docs/infra/ionic-issues.md` | Bugs found in Avalonia and Ionic, "for submitting later"; only the maintainer files them | 299 and 431 lines | 2026-11-06, 2026-11-17 | 2026-12-04, 2026-12-07 | Claude | Yes; grows steadily |
| Visual status | `PREVIEW.md`, `docs/preview/*.png` | Every sample page and showcase screen in light and dark, regenerated by `PreviewCaptureTests` at each roll-up | 229 lines; 78 files | 2026-11-16 | 2026-12-02 | Generated, plus a hand-kept table | Yes, at roll-ups |
| README status table | `README.md` "Status" | ✅/🚧/📋/❌ per component and per piece of work beyond them | 173 lines | 2026-10-14 | 2026-12-05 | Claude | Yes |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Review artefacts, fidelity counts, review passes with level and tokens, checks | 37 lines | 2026-11-05 `78919751` | 2026-12-04 | Claude | Yes, 8 commits |
| CI | `.github/workflows/ci.yml` | npm ci, tool sanity checks, build, test, a page-cost build, an android job | 3 jobs | 2026-10-14 | December | Claude | Yes |
| Release | `.github/workflows/release.yml` | Pack, smoke-test, then push to nuget.org behind the `nuget` environment, which the owner approves | 252 lines | 2026-12-04 `23204a83` | 2026-12-04 | Claude | New |
| Gates as tools | `tools/breakage/run.js`, `tools/real-window/` (`drive.ps1`, 480 checks in 41 sections at 11-22, `e10714a5`), `StyleBudgetTests`, `tools/kitchen-sink/compare.js` | Prove tests can fail (mutation); exercise a real window; cap global style cost; compare every component beside Ionic | -- | 11-06 (breakage), 11-06 (real window, `a376f98f`), 12-03 (kitchen sink, #293) | ongoing | Claude | Yes |
| Spec and diff tools | `tools/ionic-api.js`, `tools/ionic-diff.js`, `tools/ionic-ref/render.js` | core.json to checklist; diff two Ionic versions; render real Ionic | -- | 10-14 onward | ongoing | Claude | Yes |
| MCP config | `.mcp.json` | One server: Avalonia's hosted docs MCP | 127 B | 2026-11-05 `789efbae` | -- | wdcossey's commit with a Claude trailer (PR #48) | Yes |
| Issues and labels | GitHub issues | Priority tiers `P0`-`P4`, `component`/`infra`, area labels (`theme: md`, `theme: md3`, `behaviour`, `accessibility`, `performance`, `tools`, `sample`, `documentation`) | 160 issues, 41 open | 2026-11-05 (47 plan issues created at once) | 2026-12-07 | Claude, through the maintainer's account | Yes |
| Local scratch decision logs | `.scratch/` (gitignored, `.gitignore` l.422) | "Decided on the user's behalf while they were away (log: `.scratch/away-2026-11-12/decisions.md`)" (issue #131 comment) | not in repo | -- | -- | Claude | Unknown: outside the repository |

No `.claude/`, skills, commands, subagent definitions, AGENTS.md, `.cursor` or Copilot files exist at HEAD (`git ls-tree -r --name-only HEAD`). The review step uses Claude Code's built-in `/code-review` (PROCESS.md l.112-126). PROCESS.md l.113 says the review levels come from the developer's shared ways of working, "copied here", and issue #232 places that file at `~/.claude/ways-of-working/PROCESS.md`, "from Stormline". So some instruction material lives outside the repository.

## How work flows

Sizing and handing out:
1. **One plan written as 47 issues.** On 2026-11-05 a cloud session (Fable 5.1) wrote "v2 work plan as 47 GitHub issues; PR-based loop for parallel sessions" (`78919751`): five priority tiers "derived from core.json's dependency graph", covering 82 components plus infrastructure. Each issue is a "Standalone brief for a fresh session", with these parts (issues #3, #7):
   - a "Blocked by" line;
   - Spec;
   - "Notes from the planning pass";
   - 11 deliverable checkboxes;
   - "Rules that bite".

   All 47 were closed between 11-05 and 11-22 (closure dates from the API dump).
2. **The unit is one control or family per PR** (CLAUDE.md rule 2, widened from "one control" by ADR 0002). Feature PRs are large: 4,212 to 18,027 added lines and 25 to 73 files in the sample (#57, #60, #120, #228, #241, by `gh api .../pulls/N`).
3. **Batches of parallel agents.** The first swarm ran five agents. ADR 0002 then set "Two or three components at a time, not five". Each agent gets `docs/infra/swarm-brief.md` plus its issue and works in its own worktree. A "coordinator" or "lead" session runs the batch and the real-window check (#232, and the comment on #210: "The lead ran `1f5064e` on Windows 11").
4. **Conflict avoidance by file ownership.** A control adds only its own files; templates, tokens and sample pages are auto-discovered by globs and attributes (PROCESS.md l.44-48; infra/auto-discovery). Shared files are listed as off-limits. Changes to them go under "Proposed for shared files" in the PR body (swarm-brief l.24-28). 74 of 209 PR bodies contain that heading.
5. **Roll-ups.** When a tier closes, one session raises one PR that adds the finished rows to CLAUDE.md's table, applies the proposed mapping rows, regenerates the README and PREVIEW pictures, and files what it does not do as a follow-up issue (PROCESS.md l.149-170). Roll-up PRs include #54, #73, #112, #132, #147, #225, #243 and #267.
6. **Review.** Each unit runs `/code-review` twice: pass 1 `high` and pass 2 `medium`, since the trial in #232, which is still open. Each also runs deliberate breakage (`tools/breakage/run.js`), a clean-clone Release build and test, a screenshot of Ionic beside Avonic in the PR, and a real-window run per batch (PROCESS.md §4). The agent fixes findings or waives them with a reason in the PR body. The maintainer "reads `PLAN.md`, `COMPARISON.md` and the diff at the PR, and merges or requests changes" (PROCESS.md l.134). There are no GitHub reviews: 0 on all 11 sampled PRs, and the PR review-comments endpoint returns 0. Rulings appear as "## Decided" sections that the agent writes into PR bodies (25 PRs; 15 of those headings read "Decided on the user's behalf", that is, the agent deciding while the maintainer was away), or as issue comments ("The user decided 2026-11-16 ...", #182).
7. **Merge** is by the human only ("The maintainer merges. You never merge." swarm-brief l.8-9). There is no branch protection evidence beyond CI, and CI must be green "on your exact commit" (swarm-brief l.187).

Unit 1, end to end: `ion-label`.
- Intent: LESSONS_LEARNED §3.6 lists ion-label as part of Tier 1.
- Issue: #7 (2026-11-05 01:14), the standalone brief with 11 deliverables. Its last deliverable reads "`CLAUDE.md` component row + `docs/ROADMAP.md` updated". That line was overruled the same day by `88260e35` ("per-control status lines; roll up shared tables by tier").
- Work: commits `6f34019c` feat, `e51466f7` and `b78775ca` ("address first/second review pass"), then `480625ee` fix, all on 11-05.
- PR #57 (opened 11-05 23:03, merged 11-06 13:51). The body contains:
  - pinned-URL screenshots of Ionic beside Avonic;
  - a fidelity section, with a "Known gap, for you to decide" and five deliberate differences with measurements;
  - "Also changed, outside this control's files", which includes six CLAUDE.md mapping rows;
  - the review: "19 raised", "Fixed (13)", "Wrong or waived (6)";
  - deliberate breakage: "144 behaviours broken one at a time ... It found 5 misses";
  - a real-window note.

  It ends with "## Decided: The human ruled: a long label in a start or end slot is fixed by a flex-like layout in the next item PR, and headings keep the direct-or-in-a-panel limit."
- Follow-up: PR #73, the roll-up of the first swarm (`1a299e00`), turned the swarm's open questions into ADR 0002, wrote the swarm brief, and filed #70, #71 and #72 "so that nothing is left only in a merged PR".

Unit 2, end to end: a December bug.
- Intent: on 2026-12-06 a model ran a code review of `main` at `3fa14c5` and filed about 14 issues (#341-#354), each opening "From a code review of `main` at 3fa14c5 (2026-12-06)". Each states how sure it is: "Confirmed by reading the code ... not run on Windows" (#347); "These two are **suspicions**" (#352).
- Issue #347 (CR LF counted twice against maxlength) has a "Suggested fix".
- PR #357 (opened 12-06 23:24, merged 23:34, 4 commits, +167/-3) records, among other things:
  - Chromium measured with playwright-core;
  - "pass 1 (medium, 93,886 tokens): 4 raised, 2 fixed, 2 waived";
  - "pass 2 (medium, 92,148 tokens): 6 raised, 4 fixed, 2 waived";
  - a review finding rejected with evidence ("That's wrong: `SelectedText` goes through ...");
  - the admission "Pass 2's fix ... has had no review pass of its own".
- COMPARISON rows were updated in the same PR.

## Findings by problem

### P1 Cannot tell what is done
- **What they do: four layered status surfaces, each with its own update rhythm.**
  1. A `Status: done · [#N]` line under each component README's heading, written only at the Document step. PROCESS.md calls it the live record: "The current record is the status lines, which `git grep -l "^Status: done" docs/components docs/infra` lists" (PROCESS.md l.168-170). At HEAD, 81 files carry it.
  2. CLAUDE.md's Components table (62 rows), updated only by roll-ups. It warns: "a recently finished control may be missing" (CLAUDE.md l.180-183).
  3. The README Status table (✅/🚧/📋/❌), with a second table for "Work" beyond the components (README.md l.52-129).
  4. Visual status: `PREVIEW.md` shows every page in light and dark. From 12-03 a "kitchen sink" shows every component on one page beside the same page written in Ionic, "so that the whole library can be looked through in one scroll and its niggles spotted" (#293).
- **What "done" means** is fixed by process, not by feeling. "Done means through every step of `docs/PROCESS.md`" (README l.54). "`Status: done` means that's been done, not that there are no gaps" (PROCESS.md l.106-108; ADR 0002). Remaining work per component is in the README's "Known gaps": 46 READMEs have that section, with about 211 bullets (`git grep` count, approximate).
- **Evidence it works:** every component with `Status: done` appears in CLAUDE.md's table at HEAD (I checked all 62 component folders by script).
- **Cost:** roll-up PRs are a recurring maintenance cost: 8+ roll-up PRs, plus review fixes of the roll-ups themselves (`4e57ee8f`, `6b9ca005`, `7dee7d6e`, `f79238f2`). The lag between surfaces is designed in.
- **Where it breaks:** the issue checklists (#3, #7) told agents to edit the CLAUDE.md table. The process was changed the same day and the issues were never edited. The swarm brief patches this with a precedence rule: "Don't edit the `CLAUDE.md` table, whatever the issue says. PROCESS wins." (swarm-brief l.186).

### P2 A fix keeps coming back
- **Recurring bug classes are turned into written "facts" and shared helpers.** "Of two values at one priority, the later wins ... Bind once ... `Behaviors/StyleValue<T>`" (swarm-brief l.144-145). That fact followed the same class of bug in many places:
  - #131 listed 16 places where "values at style priority beat an app's style", fixed in #149;
  - "native-part values no longer beat an app's style" followed in #156;
  - #155 found eight more controls.
- **"Prove the tests can fail."** `tools/breakage/run.js` breaks each behaviour in a copy of the repository. "A new test for a bug has to fail on the bug. One here passed with the bug in place" (swarm-brief l.73-75). PRs report the numbers, for example "87 of 87 caught" (comment on #138).
- **A real window as a separate oracle:** "It found a bug that 1,486 tests had missed" (PROCESS.md l.131; ADR 0002).
- **Visible in the repository.** `ion-refresher` was fixed repeatedly: #142 feat, then #161, #167/#171/#185 (two icons after a cancel), #176/#183 (copied Ionic bugs C3 and C9, then reversed as deviations), and #352/#366 (December). Refresher files are among the files fix commits touch most often: `AvonicRefresherTests.cs` 18 times, `ion-refresher/COMPARISON.md` 16 times, by `git log -i --grep='^fix' --name-only`.
- **Recurring decisions become ADRs.** The question "copy Ionic's bug or not", decided for the refresher (#176), returned with the menu and the toast and was settled as ADR 0005 (2026-11-19).
- **Visible in the repository:** CLAUDE.md is the file fix commits touch most often (24).

### P3 Deferred things vanish
- **Practices:**
  - A gap that can't be closed is recorded in COMPARISON.md and the README's Known gaps, and "One an app would notice gets an issue" (PROCESS.md l.106-108).
  - ADR 0002 adds: "Gaps that would be noticed need an issue, so that they don't only live in a PR" and "A decision that's deferred to something needs that thing to exist. Three of these were deferred to `ion-app` while it was out of scope, and would never have come up."
  - Roll-ups gather every PR's "Proposed for shared files" into one follow-up issue. The chain #131 → #155 → #164 shows it working: #131 was closed with "Everything left for later is in 155"; #155 was closed with "The two 'only if wanted later' items moved to #164", which is still open.
  - Upstream bugs go into `avalonia-issues.md` and `ionic-issues.md` "for submitting later" (299 and 431 lines), never filed by agents (swarm-brief l.51-55).
- **Where it breaks: some deferred items sit open while the code they describe stays wrong.** #226 (opened 2026-11-17, open at HEAD) lists a stale comment and a stale doc line:
  - `src/Avonic.Components/Controls/Content/AvonicContent.cs:1133` at `ce85e1b2` still reads "Avonic has no <c>ion-app</c> or popover yet". Both exist.
  - `docs/components/ion-toolbar/README.md:179` still says "The footer hears the keyboard only on a phone", which #226 says has been wrong for Windows since #210.
- **Where it breaks: a list can look done when it is not.** #266 has all six boxes ticked and is still open, because a decision item remains. #242 has six unticked items, and the README lists both #242 and #266 as "Planned". The ROADMAP says the Material 3 theme "starts after the shared-code clean-up (#266)" (ROADMAP l.47-50), so a stalled follow-up issue blocks the next milestone.
- **Decisions sometimes live in gitignored logs.** Decisions taken "on the user's behalf while they were away" were logged in `.scratch/away-2026-11-12/decisions.md`, which is gitignored (comment on #131). Another ruling cites an "away-day decisions page (card 15)" (comment on #127). Neither is in the repository.

### P4 The instructions keep growing
- **Visible in the repository, sharply.** CLAUDE.md went from 5,147 B (103 lines) on 10-14 to 84,639 B (481 lines) on 12-04: 16 times larger in 7 weeks, nearly all of it after 11-05. See the size table in "Instruction files in detail".
- **The cause is mechanical.** The mapping-rules table grew from 13 to 202 rows, because every PR's "Proposed for shared files" included new mapping rows, and each roll-up merged them (`1a299e00` +5.6 KB; `3d0dc5c0` +6.1 KB; `42ed9dc2` +6.0 KB; `784e42e9` +8.7 KB; `d52c08c6` +6.3 KB; `b65e1dc6` +4.1 KB). The rows accreted per-control measurements, lists of the controls that use each rule, and internals (PR #320 body).
- **The response, a trim.** `16b1fb93` (2026-12-04, PR #320) cut 84,639 B to 51,297 B. The stated reason: "CLAUDE.md is loaded into every session, so its size is a cost on every turn." Method: all 202 rows kept, in order, each with its rule and one example. Per-control detail was moved out, and "Eleven facts no doc held move into the control's or the infra README first". The checks: 67 links resolve, and the set of 92 `ion-*` tags is unchanged.
- **Partial regrowth within an hour.** `99107700` (2026-12-05 00:57, before the merge at 01:08) "give twenty mapping rows their method back": "The trim had cut some rows to what to map to, without how". The file went back to 58,153 B. By HEAD it is 60,177 B (+2 KB in three days, from fix commits that edit the Repository section).
- **Other files grew the same way:**
  - swarm-brief.md: 11.2 KB to 21 KB in 16 days, as each batch added "mistakes this project has already made";
  - avalonia-issues.md: 3.2 KB to 25.3 KB;
  - ionic-issues.md: 2.4 KB to 31.4 KB.

  ROADMAP.md was trimmed the same day as CLAUDE.md (`6e61f362`, 20.8 KB to 6.9 KB; "the Done table copied CLAUDE.md's Components table").
- **Where it breaks:** the line count barely changed in the trim (481 to 432) while the bytes fell 39%. The rows are single long table lines (mean about 140 B per line at HEAD), so a line-based budget would not have caught the growth. The swarm brief (21 KB) is not trimmed and is in effect a second instruction file.

### P5 Cannot tell which part a change belongs to
- **The boundary is fixed and stated:** "No visual opinion in Components" (rule 5). A deliverables table maps each kind of change to a path (PROCESS.md §2). The swarm brief lists "Your files" against shared files.
- **Issue labels** encode the layer: "The test for a theme label: would the fix change a theme's files, or how a theme's control looks? An issue can have both a theme label and `behaviour`" (PROCESS.md l.41-42; added by PR #294, 12-03).
- **Cross-control behaviour is called out:** "Ionic's behaviour for your control can live in another control's `.js` ... put it in your PR with a note at the top naming its files, so that it can be split off" (swarm-brief l.88-90).
- **Code many controls share** (`Overlays/`, `Gestures/`, `Animation/`, `Behaviors/`, and others) is listed by name and always gets a `high` review (PROCESS.md l.118).

### P6 Decisions do not persist
- **ADRs, short and few** (5 in 8 weeks). Each records the maintainer's ruling, often in his words: "The maintainer's words: 'We are attempting to create a faithful recreation ...'" (ADR 0002 l.14-16).
- **Decided issues are linked from where they bite:** a mapping row cites ADR 0004, and rule 8 cites ADRs 0002 and 0005.
- **Scope reversals are kept with dates** rather than rewritten: "(`ion-nav` and `ion-nav-link` were here too ... They're in scope since 2026-11-11, as #130.)" (ROADMAP l.67-76).
- **Reopened questions are visible and answered by an ADR.** v1's founding decision (no modes, shadcn theming) was reopened in LESSONS_LEARNED §1.4 and replaced by ADR 0001. The "copy an Ionic bug?" question recurred and became ADR 0005.
- **Per-PR rulings live in PR bodies** ("## Decided"), not in ADRs. ADR 0002 says: "The reasoning for each control's own choices is in its PR and `PLAN.md`. This records the ones that future controls inherit."
- **Where it breaks:** some rulings are recorded only in gitignored `.scratch/` logs or on an external "decisions page" (see P3).

### P7 The product drifts from the intent
- **This is the problem v2 was built to fix.** LESSONS_LEARNED §1.4: "v1 was built to the wrong brief, and the brief was never revisited." §1.2 measured v1 against the intent at "25–65% per component" fidelity.
- **The intent is made mechanical and checkable:**
  - `tools/ionic-api.js <tag>` prints every prop, event, method, slot, part and CSS variable as a checklist. "Every row is either ticked, or has a one-line reason it is omitted ... Unexplained gaps are a planning failure" (PROCESS.md l.55-57).
  - The compare step renders real Ionic and records match, deliberate difference or gap for each behaviour (PROCESS.md §3).
  - The PR template asks for "Checklist coverage: n / m rows ticked".
- **The intent itself was refined in writing as conflicts appeared:** "Faithful, with deviations allowed when they're explained" (ADR 0002); don't copy an Ionic bug (ADR 0005); keep what the browser does (ADR 0004).
- **The base version moves with a diff tool** (`tools/ionic-diff.js`; infra/ionic-base/README.md), with a table of "What 9.0.11 changed, and what Avonic does", where every row says "Done" with its issue.

### P8 Documents drift from the code
- **Rule 7: "This file is ground truth. If it says something exists, it exists and works. Aspirations go in `docs/ROADMAP.md`."** This comes from LESSONS_LEARNED §1.6: "An LLM reading `CLAUDE.md` as ground truth will confidently build on things that aren't there. It did."
- **Spot checks of CLAUDE.md at HEAD all held:**
  - Avalonia 12.1.4 (Directory.Packages.props l.3);
  - TFMs net8.0 to net11.0 (Directory.Build.props l.18);
  - the .NET 11 SDK (global.json);
  - `tools/xmldocs/fill.cs` and `tools/breakage/run.js` exist;
  - every `Status: done` component is in the table;
  - the README's test badge (5,900+) is consistent with 4,832 test attributes plus 1,183 InlineData rows.
- **Stale reference renders are a documented policy, not drift.** 25 `ref/README.md` headers say Ionic 8.8.1, 13 say 8.8.19, and 10 say 9.0.11. `docs/infra/ionic-base/README.md` step 4 says only changed components are re-rendered, and "The others keep the version they were rendered with in their header".
- **Real drift found** is the #226 pair under P3: a stale code comment and a stale README line, known and recorded, but left open for three weeks.
- **Drift between issue text and process** is handled by precedence ("PROCESS wins"), not by editing the 47 issues.
- **The PR #320 trim ran its own drift checks** (links resolve, tag set unchanged, `ionic-diff.js` runs).
- **Docs-only drift is guarded by a rule.** "No conflict markers ... CI doesn't catch them in a doc" (swarm-brief l.181) was added after markers reached `docs/infra/overlays/README.md` through #230 (`25a72628` body).

### P9 Work is badly sized or handed out
- **Sizing:**
  - "Five agents" in the first swarm became "Two or three components at a time, not five" (ADR 0002).
  - "One control per PR" became "one control or family per PR" (ADR 0002 table).
  - Tiers are gated: "start one only when its blockers are closed" (PROCESS.md l.16-17).
- **Lost work between sessions is guarded against by explicit rules born of incidents:**
  - "Two agents that shared one [temp folder] overwrote each other's clean clones";
  - "An agent waited 9 hours on a background command that never reported back (2026-11-11)";
  - "#136 and #138 both set 283 → 284 ... one raise is lost" when parallel PRs raised the style budget by the same amount (swarm-brief l.33-47).
- **Questions are batched, not asked:** "Don't ask the maintainer anything. Choose the conservative option, and put it under 'For you to decide' in the PR" (swarm-brief l.50). 79 of 209 PR bodies have that heading.
- **Handback format:** "What to report back: the PR link, the exact commit, CI's result, the test count, the deliberate-breakage numbers, each review pass's level and tokens ..." (swarm-brief l.190-193).
- **Visible in the repository:** helpers copied across controls ("Three overlays each copied `BackdropOpacity()`", swarm-brief l.84-85). This is the cost of forbidding shared-file edits in parallel PRs. It is repaid in later shared-code PRs (refactors #150-#152 and #273, and #279; #149, #153 and #154 from the same roll-up are fixes and a feature), and part of it is still open (#242, #266).

### P10 Cannot trust the output
- **The human does not review line by line on GitHub** (0 reviews sampled). Trust rests on gates the agent must report against:
  - the build and test gate before every commit (rule 1);
  - deliberate breakage (mutation testing) with true numbers;
  - two `/code-review` passes at stated levels, each finding "fixed or waived with a reason";
  - a clean-clone Release build;
  - CI green "on your exact commit";
  - Ionic and Avonic screenshots in the PR;
  - a real-window run per batch;
  - a style budget test;
  - honesty rules: "Be honest in the PR: the true test count, what wasn't tried, every known gap ... Don't tick a checklist item that isn't true" (swarm-brief l.188).
- **Agents must flag their own uncertainty.** Examples: "not tried in a real window"; "Not run on Windows" (#357); "These two are suspicions" (#352); "Numbers in docs must be measured. If you read a number off an image, it's a guess. ... An earlier 'doubling' here was really 13%" (swarm-brief l.68-69).
- **Review findings are themselves distrusted:** "Review findings can be wrong. Check each against what Ionic really does before acting, and say so in the PR when one is wrong" (swarm-brief l.79). PR #57 shows a finding refuted by deliberate breakage.
- **Cost, measured and visible:**
  - "Agents' units cost 540k to 660k tokens each on 17 Nov" (#232), which started the trial of review levels;
  - 128 of 209 PR bodies mention tokens;
  - PR #73: "this PR's review used about 144,000 tokens".
- **The human's own eyes are spent on visual surfaces:** the kitchen sink (#293: "niggles reported to Claude, who checks each against Ionic and files it"), the Pixel 8 device runs reported in issue comments (#119, #124, #125), and macOS desktop reports (#324-#329, which carry an "OS: macOS" header).

### P11 Overwhelm over time
- **Measured activity:**
  - 930 commits in November;
  - peaks of 125 commits (11-12) and 107 (11-08) in a day;
  - up to 20 merged PRs in a day (11-12, by the API's `merged_at`; 32 merge commits that day);
  - commits at all hours, with 100 in the 23:00 UTC hour (`git log --format=%ad --date=format:%H`).
- **Attention is rationed:**
  - one review moment per unit, at the PR;
  - a fixed set of human-facing artefacts: PLAN, COMPARISON, diff and the screenshot;
  - decisions batched into "For you to decide" and rolled into ADRs;
  - questions answered while away are logged for later ("away" decision logs, #131).
- **Trimming as hygiene, once the tiers were done.** On 12-04 the roadmap, the performance doc and CLAUDE.md were cut, and two spike runs deleted (`6e61f362`, `16b1fb93`).
- **Thin evidence:** the project is 8 weeks old, so "months" of upkeep is not yet observable.

### P12 Document sprawl
- **The count:** 287 markdown files at HEAD; 269 were added in November alone (`git log --diff-filter=A` by month). Most are per-component triples (PLAN/COMPARISON/README) plus generated `ref/README.md`.
- **The answer is a fixed place per kind of fact, not fewer files:**
  - CLAUDE.md states what exists;
  - ROADMAP holds what is planned;
  - PROCESS holds how work is done;
  - `docs/decisions/` holds why;
  - `docs/components/<tag>/` holds per-control detail;
  - `docs/infra/<topic>/` holds shared infrastructure.

  These are listed in CLAUDE.md l.7-8.
- **Duplication is removed when noticed:** the ROADMAP Done table "copied CLAUDE.md's Components table" and was cut (`6e61f362`). The CLAUDE.md trim moved per-control facts to the control's README.
- **Still sprawling:** some facts exist in three or four places. Status alone lives in the status lines, the CLAUDE.md table, the README table and PREVIEW. Process rules live in PROCESS.md, the swarm brief, the issue bodies and the PR template. Precedence rules ("PROCESS wins") are needed between them.

### Other: Parallel agents colliding on shared files
- **Auto-discovery** (#1, `f325d815`) was built before any component so that "a control adds its own files and never edits another control's" (PROCESS.md l.44-48).
- **Shared tables are updated only by roll-ups,** introduced in `88260e35` because "parallel PRs could still conflict there, and the PR template's only-this-control's-files box contradicted those rows".
- **Silent merge loss** is named as a hazard: two PRs set the same line to the same new value and git merges them "cleanly" (swarm-brief l.34-36).

### Other: Upstream etiquette for agents
- "Never post to a repository we don't own ... Some projects don't want issues raised by an AI" (swarm-brief l.51-55). Upstream bugs are written into the two ledgers, and the maintainer files them by hand.

No evidence found for: none. Every problem above has at least some evidence. The evidence for P11 is thin because of the project's age.

## Intent and status: the hypothesis

The repository does this closely, at two levels.

1. **Project-level intent, checked against the product.** LESSONS_LEARNED.md (October 2026) is an audit of v1 against the stated wish ("a faithful recreation"). It reads like the hypothesis carried out by hand:
   - it states the wish;
   - it investigates where the product fits, with "Fidelity to Ionic is 25–65% per component" over six audited pairs, and a table of headline gaps;
   - it finds systemic misfits ("No `color` property ... Zero of Ionic's CSS custom properties mapped");
   - it decides to discard v1.

   The decision to be made first is recorded as such: "Decision (October 2026): B, with Ionic's `md` mode as the base skin" (§3.1), and became ADR 0001.
2. **Per-unit intent turned into checklists that show where things stand.** The wish "faithful" is turned into a generated checklist per component (`tools/ionic-api.js`), pasted into PLAN.md. Every row is ticked or carries a reason. A behaviour list read from Ionic's `.js` becomes the test list. COMPARISON.md records match, deliberate difference or gap against real Ionic renders. The README carries the final ticked checklist, the `Status:` line and Known gaps. Roll-ups aggregate this into the CLAUDE.md and README status tables. The PR template's "Checklist coverage: n / m rows ticked" makes the fit a number.

How well it worked:
- All 47 plan issues closed in 17 days.
- Each fidelity decision has a recorded home.
- Moving the reference version (8.8.1 to 8.8.19 to 9.0.11) was done as a diff-driven table where every row ends "Done" with its issue (`docs/infra/ionic-base/README.md`).

What happened over time:
- The intent was refined three times in ADRs as the checklists collided with reality (0002 deviations, 0004 keep deprecated, 0005 don't copy bugs).
- The status tables became redundant once all tiers were done, and the ROADMAP's copy was cut on 12-04.
- After the tiers, finding misfits moved from "per-component checklists" to sweeps: the kitchen sink beside Ionic (#293 → issues #296-#303, #324-#329) and a whole-codebase model code review (#341-#354).

Limits:
- The checklists measure fit to an external, machine-readable reference (`core.json` plus a renderable implementation). The repository's own higher-level wishes (the Material 3 theme, iOS heads, the starter) are tracked only as rows in the README "Work" table and in ROADMAP prose, with no checklist.
- A deferred-items list can show all boxes ticked and still be open (#266).

## Instruction files in detail

Only one agent instruction file is loaded automatically: `CLAUDE.md`. `docs/infra/swarm-brief.md` acts as a second instruction file, handed to each parallel agent. `docs/PROCESS.md` is required reading named by both. The 47 issue bodies carry a third layer ("Rules that bite").

CLAUDE.md size over time (bytes by `git show <c>:CLAUDE.md | wc -c`; "mapping rows" counts table lines in the "Mapping rules" section, including the header and separator):

| Commit | Date | Lines | Bytes | Mapping rows | Component rows | Trigger |
|---|---|---|---|---|---|---|
| `4abf4e8a` | 2026-10-14 | 103 | 5,147 | 15 | 0 | v2 bootstrap: "CLAUDE.md rewritten to state only what exists" |
| `510aae31` | 2026-10-15 | 113 | 6,481 | 17 | 1 | ripple signed off |
| `f36ae795` | 2026-11-05 | 133 | 8,686 | 20 | 2 | roll-up of P0 |
| `1a299e00` | 2026-11-06 | 193 | 17,407 | 59 | 13 | roll-up of the first swarm (+23 mapping rows) |
| `3d0dc5c0` | 2026-11-09 | 261 | 30,699 | 99 | 30 | roll-up of P1 |
| `42ed9dc2` | 2026-11-10 | 312 | 39,726 | 130 | 41 | roll-up of P2's mapping rows |
| `784e42e9` | 2026-11-12 | 345 | 48,992 | 149 | 48 | roll-up of input family |
| `5630485c` | 2026-11-17 | 388 | 62,622 | 164 | 49 | roll-up after Ionic 9 |
| `d52c08c6` | 2026-11-18 | 418 | 68,952 | 180 | 54 | roll-up after overlays tier |
| `b65e1dc6` | 2026-11-22 | 458 | 81,000 | 204 | 62 | final roll-up |
| `915f5e4d` | 2026-12-04 | 481 | 84,639 | 204 | 62 | peak (Repository section grows with packaging) |
| `16b1fb93` | 2026-12-04 | 432 | 51,297 | 204 | 62 | trim (PR #320) |
| `99107700` | 2026-12-05 | 432 | 58,153 | 204 | 62 | "give twenty mapping rows their method back" |
| `25214831` | 2026-12-06 (HEAD) | 438 | 60,177 | 205 | 62 | text-field fixes edit the Repository section |

- Commits touching CLAUDE.md: 117, of which 113 are since 2026-11-05 (author dates). By date, the busiest days were 11-05 and 11-12 (15 each) and 11-24 (10). Commit types before the last roll-up: docs 27, fix 21, infra 9, feat 9, refactor 6. After it: mostly refactor, fix and packaging commits, which edit CLAUDE.md directly, because roll-ups ended with the tiers.
- Structure at HEAD:
  - an opening statement of scope ("states only what exists", with pointers to ROADMAP, PROCESS, LESSONS_LEARNED and decisions);
  - Persona (4 lines);
  - Repository (an annotated tree, about 90 lines);
  - Components (a 62-row table);
  - Ionic reference material;
  - Mapping rules ("mechanical — never improvise", 203 rows of Ionic construct → Avonic mapping → example; about 50% of the bytes before the trim, 30 KB of 51 KB after);
  - Rules (8);
  - Attribution.
- Layering: CLAUDE.md (what exists, how to map), PROCESS.md (how to work), swarm-brief (how to work in parallel, plus a growing list of mistakes and "Avalonia facts already learned"), ADRs (why), and per-component docs (detail). The trim enforced the layering by moving per-control facts down into the components' READMEs.
- How it is kept small, or why it is not:
  - Reason for growth: the mapping table is the product's spec for translating CSS, HTML and JS idioms into Avalonia. Every new construct a control met became a row, which is useful for the next agent. Rows grew wordy because they carried evidence (measurements, users of the rule).
  - Mechanisms: shared-file edits only via roll-ups (which batches growth but does not limit it); one trim, justified by per-turn token cost, with a rule for what stays (rule plus one example) and what goes (per-control measurements, lists of users, internals).
  - No size budget, lint or test on CLAUDE.md exists (none found in CI or tests).
- Moved out in the trim (PR #320): per-control measurements, lists of the controls that use a rule, and one control's internals, which already existed in each control's docs. Eleven facts not recorded elsewhere moved into specific READMEs (listed in the PR body). Then 20 rows' "method" came back.
- v1 comparison: v1's CLAUDE.md (branch `v1`) was 242 lines and 10,109 B, with aspirational content stated as fact (LESSONS_LEARNED §1.6 lists four false claims).

swarm-brief.md over time: 113 lines / 11,194 B (11-06) → 151 / 15,640 (11-15) → 192 / 20,870 (11-22) → 193 / 20,965 (HEAD). It is "kept up to date as mistakes are found, so that they aren't repeated" (l.4-5). It has not been trimmed.

PROCESS.md over time: 71 / 3,724 (10-14) → 117 / 6,771 (11-05) → 152 / 10,197 (11-18) → 170 / 11,472 (HEAD).

## What the human reads and what is trusted

- **Read:** at the PR, "`PLAN.md`, `COMPARISON.md` and the diff" (PROCESS.md l.134). Also the screenshot table of Ionic beside Avonic, the "For you to decide" list, and the review summary (raised, fixed, waived, with reasons). Feature PRs are 4-18 thousand lines, so it is inferred that the diff is skimmed rather than read in full. There are no GitHub review comments.
- **Looked at with eyes rather than read:** PREVIEW.md and the README pictures, which each roll-up regenerates with instructions to "look at every one: clipped text, empty areas ... Fix the page, not the capture" (PROCESS.md l.158-159); the kitchen sink (#293); a Pixel 8 phone (comments on #119, #124, #125); a macOS desktop (#324-#329).
- **Decided by the human:** scope reversals, ADR rulings, batch size, review levels (the #232 trial "Then the human decides"), merges, and the release approval (`release.yml` `nuget` environment, "approved by the owner"). Upstream issue filing ("only the maintainer files").
- **Trusted without reading:** the gates listed in P10; the agents' honesty statements; roll-up sessions merging proposals into shared files (the roll-ups are themselves reviewed by `/code-review`).
- **Explicitly not trusted:** review findings ("Review findings can be wrong"); numbers read off images; tests that have not been shown to fail; `gh pr checks` without a commit ("can report an old run", swarm-brief l.187); `--no-build` runs ("runs stale binaries").

## How practices changed over time

- 2026-03-15 to 03-30: v1. One CLAUDE.md with aspirations as facts, CHAT.md as the founding brief, no CI, big-bang commits (LESSONS_LEARNED §1.5, §1.9).
- 2026-10-14: a review of v1 produces LESSONS_LEARNED.md (branch tag `v1-docs-oct`). v2 starts on an orphan branch with PROCESS.md, ADR 0001, ROADMAP, a CLAUDE.md that "states only what exists", `tools/ionic-api.js` and CI (`4abf4e8a`).
- 2026-10-15: ripple-effect done through the whole loop as the worked example. It was signed off by the maintainer mid-flight (the plan was gated).
- 2026-11-05:
  - The 47-issue work plan and a PR-based loop: "plan reviewed at the PR (no mid-flight gate)" (`78919751`).
  - The Avalonia docs MCP added (#48).
  - Auto-discovery (#49).
  - Per-control status lines and roll-ups by tier (`88260e35`).
- 2026-11-06: a hand-run real window finds a bug 1,486 tests missed, and `tools/real-window` is created (`a376f98f`). The first swarm (five agents) is rolled up (PR #73). ADR 0002 sets batches of 2-3, two high reviews plus full breakage, real window per batch, screenshots in PRs. swarm-brief.md is created. Rule 8: "faithful, with deviations explained". The style budget is set (`053fd87e`).
- 2026-11-08 to 11-22: tiers P1-P4 run in batches, each closed by a roll-up that grows CLAUDE.md and the swarm brief. ADRs 0003 (11-16), 0004 (11-17) and 0005 (11-19) are added. The Ionic base moves twice (#188, #190).
- 2026-11-17: review levels change from "both passes at `high`, capped at 10 findings" to pass 1 `high`, pass 2 `medium`, uncapped, as a trial (#232, `25a72628`), driven by token cost.
- 2026-11-22: the final roll-up; every in-scope component is done (tag `v2-components-done` at `238e6f8a`, 11-24).
- 2026-11-24: `v2` is renamed to `main` (`30663ea2`). Shared-code refactors follow, from follow-up issues #242 and #266.
- 2026-12-01 to 12-05: packaging, a release workflow with owner approval, and a first alpha (pushed by hand 12-05).
- 2026-12-03: issue labels by area (PR #294); the kitchen sink (#293) becomes the human's tool for finding niggles.
- 2026-12-04/05: the trims: ROADMAP and the performance doc (`6e61f362`), then CLAUDE.md (`16b1fb93`), and partial restoration (`99107700`).
- 2026-12-06/07: a whole-codebase model code review files about 14 issues (#341-#354), fixed through PRs #355-#369.

## Tried and abandoned

- **v1 as a whole** (2026-03; abandoned 2026-10-14). Replaced by v2 on an orphan branch. Reason given: "v1 does not meet that goal and cannot be incrementally fixed into meeting it ... the components were never built *from* Ionic" (LESSONS_LEARNED l.6-8). It recorded a broken reference path that "nobody checked", dead props, docs stating aspirations as fact, no build or CI, and "Breadth over depth".
- **v1's founding decisions** ("Ionic behaviour, shadcn/ui theming", no modes) in CHAT.md. Replaced by ADR 0001. Reason: "incompatible with the project the author actually wants" (LESSONS_LEARNED §1.4).
- **A mid-flight plan gate by the maintainer** (the ripple was "signed off 2026-10-15"). Dropped 2026-11-05 in favour of "the plan is **not** gated on the maintainer mid-flight ... review happens **once, at the PR**" (PROCESS.md l.20-24; `78919751`). Reason inferred: parallel sessions.
- **Each control's PR editing CLAUDE.md's table and the ROADMAP's Done table.** Dropped 11-05 (`88260e35`) for roll-ups, because of parallel conflicts and a contradiction with the template. Later the ROADMAP Done table was dropped entirely (`6e61f362`, 12-04) as a copy.
- **Swarms of five.** Reduced to "two or three" (ADR 0002). Reason: the checks "aren't free", and the review cost.
- **Both review passes at `high`, capped at 10 findings.** Replaced 11-17 by levels per pass, uncapped (#232). Reason: "review passes are most of a unit's token cost ... 540k to 660k tokens each". The trial is still open, with all boxes unticked, so the outcome is not recorded.
- **Copying Ionic's bugs for fidelity** (the refresher C3 and C9 were first copied, then pinned by tests in #171). Reversed in #176/#183 and generalised as ADR 0005.
- **The verbose CLAUDE.md** (rows carrying evidence and users). Trimmed 12-04, partly reverted an hour later (`99107700`), because the trim lost "how" along with "what".
- **Node packaging script** `tools/packaging/pack.js`. Replaced by the C# file-based `pack.cs` (`70363999`, 12-04).
- **"Tests asserting the implementation"** (v1). Replaced by rule 4, "Tests assert Ionic behaviour", and deliberate breakage.

## Claims versus evidence

- **Author says (README l.39):** "Every in-scope component of Ionic 9 is done: 90 elements." Backed in part: 62 component rows in CLAUDE.md and 81 `Status: done` lines. All 47 plan issues are closed. "Done" is defined as process-complete with recorded gaps, and 41 issues remain open, many of them gaps (#143 legacy refresher, #235, #237 accessibility).
- **Author says (CLAUDE.md rule 7):** "If it says something exists, it exists and works." Backed for the facts I spot-checked (versions, TFMs, tools, the components table). The rule covers CLAUDE.md only. Code comments and component READMEs have known stale lines (#226).
- **Author says (PR #320):** "all 202 rows stay, in the same order". Backed: mapping-table lines were 204 (202 plus header and separator) before and after (my count). But the follow-up commit admits the trim "cut some rows to what to map to, without how", so "every mapping row stays" was true in count but not in content.
- **Author says (PROCESS.md l.131):** the real window "found a bug that 1,486 tests had missed". Also in ADR 0002 and the swarm brief ("A scroller measures with no height and arranges at the viewport's, which hid an invisible button from 1,486 tests"). Backed by `a376f98f` (2026-11-06, "infra: a real-window driver, and no ScrollViewer around every sample page"): "a run by hand found a bug that 1,486 tests had missed ... The sample's shell wrapped each page in a ScrollViewer, which was behind both things that run found". The docs do not cite that commit.
- **Author says (README badge):** 5,900+ tests. Consistent with 4,832 test attributes plus 1,183 InlineData rows and PR #320's "5,907 passed".
- **Scout claims versus my measurements:** "2026-03-15 to 2026-12-08, about 9 months" is wrong for the code on `main` (10-14 to 12-08). "Claude with 6" is correct (author "Claude", 6 commits). "71 of the latest 100 commits carry trailers" understates it: all 869 non-merge commits do; the other 29 of the latest 100 are merges. "CLAUDE.md 85 KB to 51 KB" is correct (84,639 → 51,297), but it is 60 KB at HEAD after the restoration.

## Costs, limits, and what does not transfer

Costs:
- **Tokens:** "Agents' units cost 540k to 660k tokens each on 17 Nov" (#232). Review passes are about 90-145k tokens each (PRs #73, #357).
- **Human time:** PR bodies average 6.4 KB (mean of 209 by `jq`). The maintainer still reads PLAN plus COMPARISON plus screenshots per unit.
- **Process overhead:**
  - roll-ups and their own reviews;
  - the follow-up issues that roll-ups create (#131, #155, #164, #226, #242, #266);
  - duplicated helpers created by the "don't touch shared files" rule, and repaid later;
  - a 60 KB CLAUDE.md loaded every turn;
  - a 21 KB brief per parallel agent.
- **The real-window check takes over the maintainer's PC** ("ask first").

Where it fits:
- The approach rests on an unusually strong external oracle: a machine-readable API spec (`core.json`), a readable reference implementation, and a renderable reference in Chromium to measure against. "Intent" can be turned into generated checklists and side-by-side pixel comparisons.
- The work decomposes into roughly 60 similar, mostly independent units (one per component) with a dependency graph. That makes issue-per-unit, tiers and swarms natural.

Where it would not apply:
- **A product without a reference to copy:** a novel product's wishes cannot be expanded by a tool into per-unit checklists, and there is no "compare with the real thing" step.
- **Work that is not one unit per folder:** the "own files only, roll up shared files later" pattern depends on auto-discovery and per-unit folders. Cross-cutting work (the December review sweep, refactors) does not fit it and reverted to direct edits of CLAUDE.md.
- **CLAUDE.md as the spec:** the mapping table grows with the number of constructs the product touches, so a small instruction file is not achievable this way. The question becomes where the spec lives (always loaded, or looked up).

The person it suits:
- one maintainer able to spend a lot of tokens;
- comfortable delegating all writing, including issues and PR bodies;
- whose own attention goes to rulings, visual checks and devices.

## Notable excerpts

- CLAUDE.md@ce85e1b2 l.7-8: "This file states **only what exists**. Plans live in `docs/ROADMAP.md`; process in `docs/PROCESS.md`; why v1 was discarded in `docs/LESSONS_LEARNED.md`; decisions in `docs/decisions/`."
- LESSONS_LEARNED.md l.82: "An LLM reading `CLAUDE.md` as ground truth will confidently build on things that aren't there. It did."
- LESSONS_LEARNED.md l.102: "Reviews asked 'did you add tests/previews/docs?' *after* the code was written, and got 'yes' — the checklist was satisfied, the goal was not."
- PROCESS.md l.55-57: "Every row is either ticked, or has a one-line reason it is omitted (`out of scope: router`, `not applicable: HTML form`). Unexplained gaps are a planning failure."
- PROCESS.md l.168-170: "The table lags between roll-ups, so don't read a missing row as 'not built'. The current record is the status lines, which `git grep -l "^Status: done" docs/components docs/infra` lists".
- swarm-brief.md l.50: "**Don't ask the maintainer anything.** Choose the conservative option, and put it under **'For you to decide'** in the PR."
- swarm-brief.md l.186: "Don't edit the `CLAUDE.md` table, whatever the issue says. PROCESS wins."
- ADR 0002 consequences: "A decision that's deferred to something needs that thing to exist. Three of these were deferred to `ion-app` while it was out of scope, and would never have come up."
- `16b1fb93` body: "CLAUDE.md is loaded into every session, so its size is a cost on every turn. Every mapping row stays, in order, with its rule and one example; per-control measurements, lists of users and internals go".
- `99107700` body: "The trim had cut some rows to what to map to, without how. Twenty rows get back their steps and conditions".
- PR #73 body: "## New issues, so that nothing is left only in a merged PR".
- Issue #232: "review passes are most of a unit's token cost, so the level follows what the pass checks ... Then the human decides: keep, go back to `high`, or lower further."

## Practice table

| Practice | Problems | Introduced | Status today | Citation |
|---|---|---|---|---|
| Post-mortem of a failed version against the stated intent, then a restart | P7, P6 | 2026-10-14 | done (frozen doc) | `docs/LESSONS_LEARNED.md`; `4abf4e8a` |
| CLAUDE.md "states only what exists"; aspirations go to ROADMAP | P8, P10 | 2026-10-14 | in use | CLAUDE.md l.7-8, rule 7 |
| Generated per-unit fidelity checklist from an external spec, every row ticked or justified | P7, P1 | 2026-10-14 | in use | `tools/ionic-api.js`; PROCESS.md l.55-57 |
| Compare step against the real reference (renders, behaviour table: match/deliberate/gap) | P7, P10 | 2026-10-14 | in use | PROCESS.md §3; `docs/components/*/COMPARISON.md` |
| Whole plan written as dependency-tiered standalone issues | P9, P1 | 2026-11-05 | done (all 47 closed) | `78919751`; issues #3, #7 |
| Per-unit `Status:` line as the live record; shared tables rolled up per tier | P1, P9, Other: parallel collisions | 2026-11-05 | changed (roll-ups ended with tiers) | `88260e35`; PROCESS.md l.149-170 |
| Auto-discovery so a unit only adds its own files | Other: parallel collisions, P5 | 2026-11-05 | in use | #49 `f325d815`; PROCESS.md l.44-48 |
| "Proposed for shared files" in PR bodies, applied by the roll-up | P9, P4 | 2026-11-06 | in use (74 PRs) | swarm-brief l.24-28 |
| Swarm brief with a running list of mistakes and platform facts | P2, P9, P4 | 2026-11-06 | in use, not trimmed | `docs/infra/swarm-brief.md` |
| Batch size 2-3 agents, not 5 | P9, P11 | 2026-11-06 | in use | ADR 0002 |
| "For you to decide" in PRs; rulings recorded as "Decided" and in ADRs | P6, P11 | 2026-11-05/06 | in use (79 and 25 PRs) | swarm-brief l.50; PR #57 |
| Short ADRs for inherited decisions | P6 | 2026-10-14 | in use (5) | `docs/decisions/` |
| Deliberate breakage (mutation testing) with reported numbers | P10, P2 | 2026-11-06 | in use | `tools/breakage/run.js`; PROCESS.md l.127 |
| Two `/code-review` passes with levels and token counts recorded | P10, P11 | 2026-11-05; levels 2026-11-17 | in use; level trial open | PROCESS.md §4; #232 |
| Real-window driver per batch, asking first | P10, P2 | 2026-11-06 | in use | `a376f98f`; `tools/real-window/`; ADR 0002 |
| Style budget test with a checkpoint | Other: performance drift | 2026-11-06 | in use | `053fd87e`; StyleBudgetTests |
| Known gaps in README; an issue for any an app would notice | P3 | 2026-11-06 | in use (46 READMEs) | PROCESS.md l.106-108; ADR 0002 |
| Roll-ups file leftovers as follow-up issues, chained | P3 | 2026-11-06 | in use; some stall (#226, #242, #266) | PR #73; #131→#155→#164 |
| Upstream-bug ledgers instead of agents filing upstream | P3, Other: upstream etiquette | 2026-11-06 / 11-17 | in use | `docs/infra/avalonia-issues.md`, `ionic-issues.md` |
| Precedence rule between conflicting sources ("PROCESS wins") | P8, P12 | by 2026-11-22 | in use | swarm-brief l.186 |
| Screenshots of Ionic beside Avonic pinned to commit in every visual PR | P10, P7 | 2026-11-06 | in use | PR template; PR #57 |
| PREVIEW.md and kitchen sink as visual status for the human | P1, P10 | 2026-11-16; 2026-12-03 | in use | `PREVIEW.md`; #293 |
| Model code review of the whole `main`, filed as issues with confidence stated | P10, P2 | 2026-12-06 | in use (once so far) | #341-#354 |
| Trim of the instruction file by "rule + one example", facts moved to component docs | P4, P12 | 2026-12-04 | done once; partly reverted | PR #320; `16b1fb93`; `99107700` |
| Trim of the roadmap's duplicate Done table | P12, P8 | 2026-12-04 | done | `6e61f362` |
| Release only through an owner-approved environment | P10 | 2026-12-04 | in use | `.github/workflows/release.yml` |
| Mid-flight plan sign-off by the maintainer | P10, P7 | 2026-10-15 | abandoned 2026-11-05 | `510aae31`; PROCESS.md l.20-21 |

## Open questions and thin evidence

- **Who the "coordinator" or "lead" is:** how batches were dispatched (what prompt, which tool) is not in the repository. Only the swarm brief and references to "the lead" and "the coordinator" exist (#210, #232). `.scratch/` decision logs and the "away-day decisions page" are outside the repository.
- **The shared ways of working** (`~/.claude/ways-of-working/PROCESS.md`, "from Stormline", #232) are a cross-project instruction layer I could not see.
- **The review-level trial #232** has no recorded result: it is open with unticked boxes, yet PROCESS.md applies the levels as current.
- **How much of each diff the maintainer reads:** the absence of GitHub reviews shows only that rulings are not made on GitHub.
- **Long-term upkeep:** 8 weeks of history (5 of them intense) is too short to judge P11 over months. Post-tier upkeep (December) is only about 2 weeks old.
- **Pre-v2 history:** `origin/v1` has 7 commits. The October v1 review that produced LESSONS_LEARNED is in `v1-docs-oct` (2 commits). Whatever sessions produced it are not visible.
- **Issue comments:** the comments endpoint returned 44 comments, which equals the sum of the per-item `comments` counts (34 on issues, 10 on PRs). So all conversation comments were seen. Only 17 of 369 items have any comment, and PR review comments number 0.
