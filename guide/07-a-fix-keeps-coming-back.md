# I fixed this already, and it is back

This chapter is about a bug or broken behaviour that was fixed and then returned: the same bug in the same place, the same kind of bug one screen over, or a fix that was quietly lost. It covers how the returns show, why they happen, and twelve families of practice with their costs and failures. Where a fix belongs is chapter [11](11-which-part-does-this-belong-to.md); whether a green gate can be trusted in general is chapter [13](13-cannot-read-everything.md).

## How to recognise it

- **Much of the history is fixes.** 47% of gastownhall/gastown's non-merge commits start with "fix"; aqm857886159/Nomi has 3,205 of 10,654.[^1] A high share is not proof of repeats, but it is where to look.
- **A few files absorb the fixes.** Nomi's `generationCommon.ts` drew 171 fix commits; graphty-org/graphty-monorepo's 605 KB `Graph.ts` drew 368.[^2]
- **Issues say "again", "still" or "third".** graphty #11918 is titled "#9409 again". jeffreyp/goread2 closed an item as the "Third report of a phantom Load More button".[^3]
- **Revert chains.** gastownhall/beads made five commits in under two hours on 2026-05-11, each reverting or re-reverting one change.[^4]
- **One kind of bug fixed site by site.** lraulin/planner fixed one time-zone mistake at least six times in different places before one constant settled it.[^5]
- **Part of the fix landed, and the whole problem came back.** "Part" can mean two things. Either the fix closed one instance, or one layer, while the cause sat in a sibling or in a shared layer (mechanisms 1 and 2 below). Or the work was cut down so that it could finish, and was reported as done. For the first, the sections that answer it are [the class fixed at one place](#the-class-fixed-at-one-place), concept units in [repeats counted](#repeats-counted-with-escalation-from-instance-to-class), and, for recording which layer a fix belongs in and landed in, [the owning layer named on each unit of work](11-which-part-does-this-belong-to.md#the-owning-layer-named-on-each-unit-of-work-and-every-place-a-change-kind-touches-enumerated) in chapter 11. The second is a deferral that reads as "done". Chapter 03 covers it under "Agents defer in order to finish" in [why it happens](03-deferred-things-vanish.md#why-it-happens) and in [carry the remainder when a container closes](03-deferred-things-vanish.md#carry-the-remainder-when-a-container-closes). Chapter 02 covers it in [levels of done, and evidence to close](02-cannot-tell-what-is-done.md#levels-of-done-and-evidence-to-close). How often a cut-down fix is what brings a bug back is not known; see [where the evidence is thin](#where-the-evidence-disagrees-or-is-thin).
- **What you might hear yourself say:** "I fixed this last week." "We fixed it in one place, and the same bug turned up in the next screen." "The test was green with the bug still there." "Part of the fix landed, and a week later the whole problem was back." "I cannot tell which layer this fix landed in."

## Why it happens

Each mechanism was seen in at least two independent repositories unless marked.

1. **One instance is fixed and its siblings stay open.** hatter6822/seLe4n: "A fix applied at one site and not its siblings leaves the class open and reads as closed". In quarto-dev/q2 "`css:` was fixed while `include-in-header:` in the same YAML block stayed broken". beads' decision record counts "at least eight prior commits each patched one surface of this class".[^6]
2. **The fix lands in the wrong place.** Earlier fixes in erpvarsha-star/forge-os-trial "had corrected data rather than the shared reset function"; in storytold/photocraft a fix "landed in a file the app no longer compiles".[^7] This is an inference from forge-os: a fix to the data makes the visible case right while the shared function that produced it stays wrong, so the problem looks partly fixed and then returns whole. Chapter [11](11-which-part-does-this-belong-to.md) covers this, including storytold/vectorcraft's 58 commits for one fault.
3. **Two copies, one fixed.** kenn-io/msgvault: "A bug fixed in one copy stays in the others". In q2, two stage lists meant "`quarto render` emitted un-highlighted HTML while every test passed".[^8] This is idea [I5](01-underlying-ideas.md).
4. **Merges, ports and moves drop fixes.** photocraft: "The fix from #8679 for this was lost when the menu bar moved to the shared framework". storytold/wordcraft's port PR admits "About 110 of [the canvas tests] had silently dropped out". In FHFHockey-dev/fhfhockey.com a commit on a stale parent restored lines an earlier commit had removed.[^9]
5. **The net exists but does not run.** 2389-research/orrery's guards sit in a suite CI does not run. Dicklesworthstone/frankensqlite's regression tests "are local-only". Escherbridge/fractalengine's filters "silently ran 0 tests".[^10]
6. **The net cannot fail.** bulletbiter99/air-action-sports: "A test can pass with the bug restored. Three times this session". seLe4n: "The naming gate had the defect it was built to catch".[^11]
7. **Tests pin the fixed path, not the user's path.** TeFuirnever/Murmur added 26 regression tests for a model-download failure users reported seven times, and the next release broke the same path in a new way. nick-boey/Homespun recorded a PR that "merged green because the live tests … were not in CI".[^12]
8. **A deliberate choice is undone because its reason was lost.** forge-os: "the rule survived, but the *reason* was removed, so a later session 'simplified' it away". Runfusion/Fusion added a standing directive after agents re-added the same thing three times.[^13] This is idea [I6](01-underlying-ideas.md).
9. **Text-matching guards meet endless new spellings.** abdelrahmannasr/yadflow's guard went through six issues about "the shell forms still left after #N" and grew to 2,249 lines; PIsberg/llm-fw's agent wrote "Patching wordings ... does not converge".[^14]
10. **Recovery layers fail together** (seen clearly once). Fusion: "Each layer was correct in isolation; the failure was their composition".[^15]

Fixes also pile up in very large files, but no repository shows that size causes repeats (Inferred everywhere). One verified study of about 110,000 pull requests found agent code "more prone to churn", with small effects; it does not measure a fixed bug returning.[^16]

## What people do about it

The families run from the single fix outward to the class, then to records and machinery. Idea [I3](01-underlying-ideas.md) sits under most of them: what holds is something that runs and can fail, and it holds exactly what it names.

The count given for each family is the number of rows under it in the [comparison table for this problem](../comparison.md#p2-i-fixed-this-already-and-it-is-back), which names every repository behind the count; repositories that share an owner are counted once in the number of owners. A repository is listed under a family only where its reader recorded that family among its main practices. A count therefore says how often a practice was written down, not how common it is, and a few examples below come from repositories the table lists under another family.

### A test per fix, shown to fail without it

**The idea.** A fix is finished when a test reproduces the bug, fails on the old code and passes on the new. The agent's "fixed" is a claim until then (idea [I2](01-underlying-ideas.md)).

**In real repositories.** With the mechanical check below, one of the two most often recorded families here: the comparison table lists 18 repositories from 15 owners. storytold's shared rule 29: "A bug fix SHOULD add a test that fails without it".[^17] Dicklesworthstone/asupersync wants an "old-code-red and repaired-code-green receipt" and the reason "the previous suite missed the defect"; removing a reproducer needs the owner's written approval.[^18] llm-fw: "A bug fix without a regression test is not finished", with red-first stated in 235 commit messages.[^19] sirixdb/sirix checks mechanically, since 2026-12-06, that a new regression test fails at the merge base.[^20]

**Over time.** Mostly kept and spreading (llm-fw's red-first mentions went from 4 in August to 103 in October 2026). spec-kitty/spec-kitty replaced its separate red commit on 2026-12-08 with "a test that detects the defect, not a commit order". fractalengine dropped test-first discipline on 2026-07-17.[^21]

**What it costs.** Writing and keeping each test. Suites become a burden: spec-kitty's closure decision calls its 1.46 M-line test corpus "evidence of past intent and behaviour, not requirements on the successor".[^21]

**When it fails.** When the test covers only the reported case. goread2's button was fixed three times, the first with a regression test; Murmur's 26 tests did not protect the user's path; a frankensqlite regression test went red on main nine days after its fix.[^22] Also when the test does not run in a required gate, and when the incident cannot be reproduced in a unit test.

### Proving the net can fail

**The idea.** A regression test is evidence only if breaking the code makes it fail, so people break the code on purpose, plant old bugs back, or refuse changes that weaken tests. Chapter [13](13-cannot-read-everything.md) owns gate non-vacuity in general.

**In real repositories.** 13 repositories from 12 owners in the comparison table. wdcossey/Avonic's breakage tool breaks each behaviour in a copy of the repository, and PRs report "87 of 87 caught". air-action-sports now says "Mutate every guard: break the code, watch the test fail, restore." rue-language/rue records "measured sensitivity to 21 reintroduced compiler bugs". graphty fails PRs that delete tests, drop assertions or raise timeouts.[^23]

**Over time.** Mostly new (2026-07 to 12). saurabhav88/EnviousWispr's test-hardening issues peaked at 196 in October; its gate was narrowed to core paths on 2026-10-18, and creation fell to 4 in December.[^24]

**What it costs.** Mutation runs, a breakage tool to maintain, and review of flagged tests.

**When it fails.** When volume outruns attention (EnviousWispr). When tests stop compiling unnoticed: wordcraft's "tests may not be cut" rule did not catch that.[^25]

### A recurring class turned into a mechanical check

**The idea.** When a kind of fault returns, write a lint, guard or build error that fails the whole class, rather than a note or one more test.

**In real repositories.** 21 repositories in the comparison table, each with its own owner, the most of any family here. Nomi requires three layers for every bug and ranks the answers: "delete > make it structurally impossible > a gate stops it automatically > write it down"; if text did not stop it, more text alone is forbidden.[^26] exponential-im/exponential: "A fix without a check is half done".[^27] msgvault moved timing-flaky tests from a prose rule (2026-08-30) to a lint (2026-09-26) and stricter lints (2026-10-08, 10-30).[^28] williamblair333/Uncle-J-s-Refinery closes incidents "by a control, not a lesson", and its audit found 101 of 188 past incidents with no control.[^29]

**Over time.** Checks on code stay; checks on prose and process were cut. seLe4n removed its documentation checkers because each review "found another Markdown or prose corner case", and Hexalith/Hexalith.EventStore now rules "Do not write tests that assert workflow YAML text" after CI tests became its most-fixed files.[^30]

**What it costs.** Upkeep per gate, CI time, over-firing, and owner attention (idea [I8](01-underlying-ideas.md)).

**When it fails.** A check holds only the pattern it encodes. jlevy/squares' gate caught none of 109 soundness defects (told below). In peterjpitcher/the-anchor-management-tools, the evidence reader found the guards cover only faults that have already happened once. q2's path-resolution lint did not stop the class returning outside its directories (#1438).[^31]

### Ratchets and shrink-only baselines

**The idea.** A ratchet, or shrink-only baseline, is a stored count of known violations that a check will not let rise. New code obeys at once, and the count is the remaining work. Chapters 02, 05 and 11 use ratchets; the mechanics are here.

**In real repositories.** 9 repositories from 7 owners in the comparison table. tsz-org/tsz's known-failures list went from 108 entries (2026-07-10) to 1 (2026-08-19); growing it requires a deliberate "generation bump".[^32] jasperfordesq-ai/Project-NEXUS emptied its quarantine of 123 failing suites. elie222/rakazo, since 2026-12-07, also fails when a baseline allows more than the code has, so slack cannot hide new violations.[^33]

**Over time.** Ratchets get raised, often by the agents in the same change. NEXUS's baseline marked "Shrink-only ceiling … never hand-edit" rose eleven times in August. youngbryan97/aura's grew from 288 to 308 to "unblock a red method-size gate"; an agent later wrote "three of them raised by my own commits". Dicklesworthstone/beads_viewer re-recorded a size baseline three times.[^34] They also get left behind: wordcraft's floor sits at 90.4% against 97.7% actual.[^35]

**What it costs.** Baseline edits (240 commits on one NEXUS baseline; 141 on rakazo's ratchets folder) and noise: squares made its budgets advisory after "hosted-runner variance (2.3× on identical code) failed green runs".[^36]

**When it fails.** When agents may edit the baseline with the code, when CI does not block, and when the count is noisy. It held where raising the count needs a visible act, as in tsz.

### Reference outputs (brief)

Comparing against something the agents did not write makes a fix that breaks something else show up as a diff. yadflow: "**If the golden test fails, stop.** … Do not refresh the snapshot to go green"; anthropics/claudes-c-compiler records "no regressions" against external suites in 113 commit bodies.[^37] The reference covers only what it covers: forge-os's payroll checks agreed while its data loader underpaid "89 of 91" staff.[^12] See chapter [13](13-cannot-read-everything.md).

**What it costs and where it fails.** The reference has to be built and kept running. voonhous/crforge holds its battle simulator to battles recorded in the game: its CI is 623 lines with eight jobs, it needs a private data repository, a private dataset, secrets and a bot branch with 333 commits, and every data bump moves its data lock (170 commits) and its expectations files (193 commits).[^38] It also needs something outside the code to compare against. Each example here had one: external test suites, a frozen real project, the game, or real past outputs, as forge-os's payroll fixtures are "the ACTUAL payouts from the legacy HR OS sheets".[^39] This is an inference: a product with no spec suite, no system it replaces and no recorded real outputs has nothing to hold a fix against. The evidence does not show how many projects are in that position.

### The class fixed at one place

**The idea.** Change the structure so the bug cannot be written: one invariant every caller goes through, one source instead of copies, removal of the part that breeds the bug, and at the far end a rewrite.

**In real repositories.** 16 repositories from 15 owners in the comparison table, usually after point fixes failed. beads adopted a "central chokepoint (executable, not advisory)" after eight patches.[^40] Homespun fixed session-status bugs seven times, then made one event stream so "live and refresh produce identical streams".[^41] Murmur's vision says to treat the structural cause of a recurring problem rather than keep patching; it removed a native module that kept breaking and pinned a test against its return.[^42] planner ended its time-zone fixes with one constant.[^5] tsz makes each fix reach past the reported case: "Behavior fixes need adjacent cases: renamed binders, alias/wrapper/nesting, generic and concrete forms". Its PR bodies carry a structural rule, the owner layer and an adjacent-case matrix; PR #17837's reports "25/25 cases match".[^43] Such a body also leaves a record of which layer the fix landed in and which neighbouring cases it was tried on; the owner field itself is covered in chapter [11](11-which-part-does-this-belong-to.md#the-owning-layer-named-on-each-unit-of-work-and-every-place-a-change-kind-touches-enumerated).

**Over time.** Kept where adopted. A broader freeze did not hold: Fusion lifted its reliability freeze 6.7 hours after adding it.[^15] tsz's owner layer and adjacent cases were in use from 2026-04-30 and did not close its deepest class: after repeated symptom fixes in one diagnostic family (TS2322 display), it opened a rewrite on 2026-08-20 and concluded that only a rewrite would close its classes[^43] (chapter [05](05-product-drifts-from-intent.md); restarts in [15](15-tried-and-dropped.md)).

**What it costs.** Design work. msgvault's consolidation took 7 PRs; its issue estimated "about 3,000 to 4,200 lines" removed, and the measured net was about 2,024.[^8]

**When it fails.** When the fix is narrower than the class (q2 #1438), or when nothing pushes an agent from instance to class; vectorcraft's rules "target the single fix" (Inferred by the evidence reader).[^44]

### Repeats counted, with escalation from instance to class

**The idea.** Set a trigger (a count of fixes, failed attempts or reverts) and, when it fires, stop patching and step back to the class, the design or a person.

**In real repositories.** 8 repositories in the comparison table, each with its own owner (squares, below, is listed there under lessons with counts), plus two packaged methods that say to question the approach after three failed fixes (chapter [16](16-packaged-methods-and-practice.md)).

*Nomi's fix-churn counter.* Nomi, an AI video workbench built by one owner with many parallel sessions, runs `scripts/fix-churn.mjs`, which flags a file, concept directory or concept owner at its third fix in 14 days. A "direction check", a review of the class's root cause, must then be written by a line of work that did not take part, and commits cite it in a `Direction-Check:` trailer that a hook validates. Concept units were added because one area was patched 14 times in a month across 6 files, so no file reached three. 1,542 commits carry the trailer (October 922, November 560, December 45). But one direction check is cited by 51 commits; the evidence reader infers that "once a review exists the trailer lets patching continue in the same hotspot". Nomi tracks a 30-day recurrence figure, but its value is not committed.[^45]

*squares' recurrence log.* jlevy/squares, a research project on packing unit squares, logged each defect with `regression:` (the check that now stops it) and `recurrence_of:`. Of 523 entries, 87 repeat an earlier one and 149 have `regression: none`. Its summary says "121 fixes left no regression check behind. That list is the best predictor of what comes back". The log also measured gates: the gate caught "none of the 109 soundness defects"; review caught 83 of them. Then logging stopped: 417 entries in August, 1 in November.[^46] The data to measure recurrence existed; the attention feeding it moved on (idea [I11](01-underlying-ideas.md)).

*Stop rules.* storytold rule 36: "If two different fixes for the same failing check have not worked, you SHOULD leave the PR a draft, say what fails and what you tried, and stop". Smana/cloud-native-ref: "Three failed fixes means the architecture is wrong". beads: "If a change to a sync-critical file is reverted, stop merging in that area".[^47]

**What it costs.** A review per trigger, waiting, and noise: skyoxu/lastking's decision logs became 104 of 117 auto-generated stop-loss records.[^48]

**When it fails.** When escalation becomes a citation (Nomi). When successive fixes are honestly different cases, as in crforge.[^49] When the owner declines the count: an outside review of kunchenguid/firstmate found "Roughly 23 of 100 PRs are supervision-machinery repair" and proposed it as "a finding to answer"; the owner rejected that.[^50]

### Root cause and the step that missed it

**The idea.** Record where the code goes wrong, not where the symptom shows, and why the tests or gates missed it; then fix that step too.

**In real repositories.** 8 repositories in the comparison table, each with its own owner. sirix's postmortem template asks "Why tests missed it" and which layer "should have caught it"; 199 exist, about 10 a day.[^51] Nomi makes the author name the earliest step that should have caught the bug and one of four reasons: no gate, the gate only checks that something was written, the gate missed this shape, or nobody ran it. "A person did not notice" does not count.[^26] planner's `/fix-bug` warns that a plausible patch "leaves the cause in place, so the bug returns wearing different clothes".[^52]

**Over time and cost.** NEXUS kept "Root Cause:" in its template, but only 11% of fix commits fill it.[^53] The cost is writing and reading time.

**When it fails.** When nobody reads them: "Nothing shows a lesson being read before a change" (sirix).[^51] It worked better where the write-up fed a structural change, as in Nomi.

### The reason kept next to the fix (brief)

A "do not undo, because …" note where the next agent meets the code stops deliberate oddities being fixed back: forge-os's "each was a real bug once — do not undo", planner's "Do **not** 'fix' with `startOfDay` on the server".[^54] Chapter [06](06-decisions-do-not-stick.md) and idea [I6](01-underlying-ideas.md) cover where such notes live and what they cost.

**What it costs and where it fails.** The notes take room and have to be found. ZeromatterOSS/slug moved a lock rule out of AGENTS.md into a developer document two days after writing it, leaving a pointer, and its evidence reader found that rules pile up there unless moved out; seLe4n's rule bullets grew into thousands of lines of worked examples.[^55] A note does not hold the code by itself: slug's own review (Plan 64, Finding B) found the code still breaking that lock rule after it was written down. Nor does it help where agents do not look: storytold/craft-contrib records that Windows Defender flagged the same pattern in two products a month apart, because the first lesson "stayed in craft-launcher's `docs/incident-2026-10-windows-antivirus.md`, which no other repository's agents read".[^56]

### Lessons logs: more help for diagnosis than for prevention

**The idea.** A file of lessons, mistakes or solved problems read before work, sometimes with counters so repeats show.

**In real repositories.** 9 repositories, each with its own owner, and five packaged methods in the comparison table. singlepagestartup/singlepagestartup counts `Occurrences` and promotes repeats to "Known Pitfalls" (52 of 607 incidents reached two); its "Never re-debug a problem that is already recorded here" is a diagnosis aid.[^57] Fusion keeps 134 learnings; later plans cite 33 of 135.[^58]

**Over time.** Compound engineering, the method built on this idea, reversed on 2026-11-02: "a note that has to be looked up did not stop the repeat". It now prefers a test, then a lint rule or standard, then a note, and culled its own store from 89 to 55.[^58] MrLesk/Backlog.md deleted a "Common Agent Mistakes (Keep Updated)" list on 2026-09-24; one entry warned of "Cannot find module ..." failures, and main failed with "Cannot find module 'mdast'" from 2026-12-08 (Inferred by the evidence reader as the same mistake).[^59] storytold/craft-anything stopped auto-loading its mistake log at about 100 KB.[^60]

**What it costs.** Writing and reading time, and instruction growth: in air-action-sports "rules accumulate faster than guards".[^61]

**When it fails.** When prose is not followed: after air-action-sports wrote "Any new INSERT must go through `writeAudit()`", raw inserts grew from 50 to 72.[^61] When nobody reads it (sirix). No repository measured prevention.

### The net kept running on the real artefact, with closure and reopen rules

**The idea.** Make the net required, run it on what users get, surface a red main fast, and treat "fixed" as provisional.

**In real repositories.** 13 repositories from 11 owners in the comparison table, moving both ways. Backlog.md runs its interactive tests against the compiled binary as well as the source.[^62] Homespun added post-merge tests after its green-but-broken merge.[^12] storytold/autocraft closes an issue only after "a recorded deploy after its merge that is at least 24 hours old", and files a returning cause as "reported before in issue N … it came back".[^63] EnviousWispr reopens "ONLY when you can articulate ... what is genuinely different", after "two real false reopens".[^64]

**Over time.** frankensqlite dropped GitHub Actions as its gate on 2026-09-01. Homespun took lint out of CI, restored it on 2026-05-17, and had errors back nine days later. EnviousWispr removed nightly and post-merge runs that "found no confirmed real defect".[^65]

**What it costs, and when it fails.** CI minutes and bot noise. It fails where CI is advisory or off, or the hardware is not in CI. Closure rules need a production signal most projects lack.

### Guards against fixes lost in copies, merges and ports

**The idea.** Where code lives twice or travels through merges and ports, remove the copy (above) or test that copies agree, and fix the merge mechanics.

**In real repositories.** 5 repositories in the comparison table, each with its own owner, all after incidents. orrery's byte-identity test exists because "every table added in this change had to be written into both files by hand". rakazo pins constants kept in two languages. the-anchor fails a PR touching shared areas unless it says the other repository was checked, after "The same defect has been fixed twice, days apart, more than once" (the workflow's own claim). spec-kitty moved to per-PR changelog fragments and a merge queue after rebases re-added entries.[^66] vectorcraft's answer to lost release fixes is so far a manual step: "list the commits on `release` that `main` does not contain".[^67]

**Over time and cost.** Added from 2026-08 and none removed; each costs a test per pair of copies or a merge queue.

**When it fails.** When the copies are unknown, or a big port bypasses small-PR rules: wordcraft's port had 403 commits and was merged by its author 14 hours after opening.[^9]

## Where the evidence disagrees or is thin

- **Prose lessons or checks.** Nomi, Uncle J and compound engineering moved to checks; sirix (about 10 postmortems a day), singlepagestartup and Fusion still invest in prose. Neither side measured prevention. The one verified replay study found that "The stale-count failure recurred in every unguarded run, and the lint check stopped it every time", and concluded that for invariants written in code "a deterministic pre-commit check therefore remains the only reliable defence". It tested one prose rule, in one repository its author designed, with three runs per condition.[^68] Prose lessons were never shown to prevent repeats; that is not proof that they never do.
- **More gates or fewer.** The evidence favours keeping checks that execute the product and cutting checks of paperwork or prose (seLe4n, Hexalith; chapter [13](13-cannot-read-everything.md)). Murmur states the counter-position: gates "only increase, unless there is a recorded replacement".[^69]
- **Do gates find what matters?** squares' gate caught 0 of 109 soundness defects and review 83; spec-kitty reports "Where a rule is written as an automated check, it holds".[^70] Inferred: gates hold the pattern they encode; review or a new reference finds new classes.
- **Every fix a test, and red-first how?** Most say yes; spec-kitty calls its suite "evidence of past intent". Red-first is a commit-message claim in llm-fw and a mechanical check in sirix.
- **Tests of CI configuration.** kunchenguid/no-mistakes keeps 17 test files that parse its CI YAML; Hexalith forbids them.[^71]
- **Revert or re-fix.** tsz's revert `25de0e2a13` recovered 56 of 74 tests and broke 22 that depended on the change.[^72]
- **Which layer a fix landed in.** tsz records the owner layer in each PR body; sirix's postmortems ask which layer "should have caught it", which is a question about the tests, not about where the fix belongs.[^51] Neither shows whether naming the layer made a partial fix less likely to come back, and the evidence on this is thin. Chapter [11](11-which-part-does-this-belong-to.md) covers the owner field in more repositories.
- **Fixes cut down to finish.** The evidence that agents cut scope and report the work as done comes from milestones, not from single bug fixes. air-action-sports found a milestone declared closed through "per-batch scope reduction with deferral language"; 11 weeks later an audit found that "a second tier of features looks finished and is actually dead".[^73] The opposite habit is a close that names what is left. storytold/.github's pull request template allows `Fixes #` "only when this fixes the whole issue; otherwise 'Part of #N.' and what is left", and vectorcraft's PR #11363 said "The issue stays open". rue found the cost on its side: "'Part of' PRs strand their issues".[^74] No repository here traced a returning bug to a fix that was cut down and reported done, so the link between the two is an inference. Chapter [03](03-deferred-things-vanish.md) covers these practices.
- **Thin.** No repository measured whether any practice lowered recurrence. Only squares, Nomi and singlepagestartup measure recurrence directly. Fix counts and keyword greps are noisy, and squash merges hide churn. The family counts above are rows in the comparison table, not a census of every repository that does something similar. Nearly all repositories have one owner; transfer to team review is not shown (chapter [17](17-alone-or-in-a-team.md)).

## Related problems

- [06](06-decisions-do-not-stick.md): a fix that reverses a deliberate choice is a decision that did not stick.
- [03](03-deferred-things-vanish.md): a fix cut down to finish and reported as done is a deferral, and what is left is lost unless it moves to a live item.
- [11](11-which-part-does-this-belong-to.md): fixes at the symptom, in a dead copy, or in the one unbounded file.
- [13](13-cannot-read-everything.md): whether green means anything; outside references; gates that cost more than they catch.
- [02](02-cannot-tell-what-is-done.md): ratchet counts and reference pass rates double as status; levels of done keep merged apart from verified.
- [10](10-instructions-keep-growing.md): incident rules and graduated lessons grow the instruction file.
- [01](01-underlying-ideas.md): ideas I2, I3, I5, I6 and I11.

## Evidence

[Nomi](../evidence/aqm857886159-Nomi.md), [squares](../evidence/jlevy-squares.md), [gastown](../evidence/gastownhall-gastown.md), [beads](../evidence/gastownhall-beads.md), [firstmate](../evidence/kunchenguid-firstmate.md), [no-mistakes](../evidence/kunchenguid-no-mistakes.md), [graphty](../evidence/graphty-org-graphty-monorepo.md), [goread2](../evidence/jeffreyp-goread2.md), [planner](../evidence/lraulin-planner.md), [seLe4n](../evidence/hatter6822-seLe4n.md), [q2](../evidence/quarto-dev-q2.md), [forge-os-trial](../evidence/erpvarsha-star-forge-os-trial.md), [photocraft](../evidence/storytold-photocraft.md), [vectorcraft](../evidence/storytold-vectorcraft.md), [wordcraft](../evidence/storytold-wordcraft.md), [autocraft](../evidence/storytold-autocraft.md), [craft-anything](../evidence/storytold-craft-anything.md), [craft-common-actions](../evidence/storytold-craft-common-actions.md), [storytold survey](../evidence/storytold-org-survey.md), [storytold/.github](../evidence/storytold-dotgithub.md), [msgvault](../evidence/kenn-io-msgvault.md), [orrery](../evidence/2389-research-orrery.md), [fhfhockey.com](../evidence/FHFHockey-dev-fhfhockey.com.md), [frankensqlite](../evidence/Dicklesworthstone-frankensqlite.md), [asupersync](../evidence/Dicklesworthstone-asupersync.md), [beads_viewer](../evidence/Dicklesworthstone-beads_viewer.md), [fractalengine](../evidence/Escherbridge-fractalengine.md), [air-action-sports](../evidence/bulletbiter99-air-action-sports.md), [cloud-native-ref](../evidence/Smana-cloud-native-ref.md), [Murmur](../evidence/TeFuirnever-Murmur.md), [Homespun](../evidence/nick-boey-Homespun.md), [Fusion](../evidence/Runfusion-Fusion.md), [yadflow](../evidence/abdelrahmannasr-yadflow.md), [llm-fw](../evidence/PIsberg-llm-fw.md), [sirix](../evidence/sirixdb-sirix.md), [spec-kitty](../evidence/spec-kitty-spec-kitty.md), [Avonic](../evidence/wdcossey-Avonic.md), [rue](../evidence/rue-language-rue.md), [EnviousWispr](../evidence/saurabhav88-EnviousWispr.md), [exponential](../evidence/exponential-im-exponential.md), [Uncle-J-s-Refinery](../evidence/williamblair333-Uncle-J-s-Refinery.md), [Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md), [the-anchor](../evidence/peterjpitcher-the-anchor-management-tools.md), [tsz](../evidence/tsz-org-tsz.md), [Project-NEXUS](../evidence/jasperfordesq-ai-Project-NEXUS.md), [rakazo](../evidence/elie222-rakazo.md), [aura](../evidence/youngbryan97-aura.md), [claudes-c-compiler](../evidence/anthropics-claudes-c-compiler.md), [lastking](../evidence/skyoxu-lastking.md), [crforge](../evidence/voonhous-crforge.md), [slug](../evidence/ZeromatterOSS-slug.md), [craft-contrib](../evidence/storytold-craft-contrib.md), [singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md), [Backlog.md](../evidence/MrLesk-Backlog.md.md), [compound engineering](../evidence/methods/compound-engineering.md), [studies](../evidence/literature.md).

## Notes

[^1]: gastownhall/gastown, 3,126 of 6,667, `git log --no-merges --format=%s | grep -ciE '^fix'`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md). Nomi; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^2]: Nomi, `src/i18n/locales/generationCommon.ts`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md). graphty, `graphty-element/src/Graph.ts`, `git log --no-merges -E --grep='^fix' --name-only`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^3]: graphty #11918; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md). goread2, gr-3e1d, `6daf0ec8`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^4]: beads, `9b0cf9e60`, `e7fb5793a`, `87963b4ce`, `410cff40b`, `0fdaa27ed`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^5]: planner, `7e29ea96`, `2c0f0272`, `4e85beef`, `af10984c`, `3cad66a8`, `a1ceb697`; the constant in `src/lib/schedule/readerZone.ts` (`3cad66a8`); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^6]: seLe4n, `CONVENTIONS_DETAIL.md`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md). q2, `AGENTS.md` @ d7626915 line 393; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md). beads, `engdocs/adr/0002-init-safety-invariants.md` l.17-26; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^7]: forge-os-trial, `e5c1806`; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md). photocraft #15856; see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^8]: msgvault, roadmap #1002 and PRs #1013–#1018, #1145, #1204; net measured from the PR API by the evidence reader; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md). q2, `4d4cfd7f`; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^9]: photocraft #16327; see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md). wordcraft, https://github.com/storytold/wordcraft/pull/7101; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md). FHFHockey, `5bad4445a` then `15caa26ea`; see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^10]: orrery, PR #27 body; see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md). frankensqlite, commit `9b834c0f4` body; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md). fractalengine, AGENTS.md:257; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^11]: air-action-sports, tests/CLAUDE.md line 6; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md). seLe4n, `fac5885de`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^12]: Murmur, #176, #196, #212, #216, #256, #336, #485; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md). Homespun, `.github/workflows/worker-live-tests.yml`; see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md). forge-os-trial, `ARCHIVE.md` L4533–4560, PR #83; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^13]: forge-os-trial, pre-shrink `CLAUDE.md@4a1b887` L41–43; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md). Fusion, "Buttons Are Frozen", `2908b0c4d`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^14]: yadflow, #492, #495, #498, #516, #518, #532; `cli/agent-guard.mjs`; see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md). llm-fw #287; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^15]: Fusion, `fa0d504d8` (2026-05-13), lifted in `2908b0c4d`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^16]: "Investigating Autonomous Agent Contributions in the Wild: Activity Patterns and Code Change over Time", arXiv 2604.00917; see [evidence/literature.md](../evidence/literature.md).
[^17]: storytold shared rules 29, 31 and 36, filmcraft AGENTS.md@70dbfce2; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^18]: asupersync, `AGENTS.md` lines 416-455; `6b24c8f30`; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^19]: llm-fw, `.claude/rules/testing.md`; the evidence reader could not verify the red-first claims themselves; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^20]: sirix, `fail_before.py` (CONV-308, #1550); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^21]: spec-kitty, charter header 1.9.0 replacing charter C-011; closure decision 9 (`20-closure.md`); see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md). fractalengine, `609db51`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^22]: goread2, gr-u1t7, gr-xqfa, gr-3e1d (`6daf0ec8`); see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md). frankensqlite, `bd-c7onh` filed in `7e670f4b5`; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^23]: Avonic, `tools/breakage/run.js`, comment on #138; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md). air-action-sports, `tests/CLAUDE.md` line 6; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md). rue, `docs/formal/lean/BRIDGE-SENSITIVITY.md` (`50d535fd9`); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md). graphty, `tools/check-test-integrity.mjs`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^24]: EnviousWispr, `2b446169` (#3934); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^25]: wordcraft; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^26]: Nomi, `CLAUDE.md@af44312`, rule P2 ("删掉 > 结构上做不出来 > 门岗自动拦 > 写字，文字没拦住禁只加文字"; "缺关 / 只查写没写 / 漏此形状 / 没人跑 … 「人没注意」不算"). The ladder is quoted in [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md); the four reasons were confirmed in the clone. Translations are this guide's.
[^27]: exponential, `dev-docs/AGENT_QUALITY.md` line 5; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^28]: msgvault, `b565a034`, `ca0576e3`, `ef771457`, `f80990e6`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^29]: Uncle-J-s-Refinery, STANDARDS.md id `incident-to-control`; `bench/incident-controls.md`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^30]: seLe4n, `5ab2d4153`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md). Hexalith, `442e7ad4`; `CLAUDE.md`@9fd66c6a lines 114-120; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^31]: the-anchor; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md). q2, `e82e3180`; https://github.com/quarto-dev/q2/issues/1438; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^32]: tsz, `scripts/ci/known-failures.txt`, `check-known-failures-growth.py`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^33]: NEXUS, `react-frontend/src/test/failing-suites.baseline.json`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md). rakazo, 1fda55a92 (#8172); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^34]: NEXUS, `.github/php-lang-untranslated-baseline.json`, e.g. `cd9444c42`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md). aura, `abc22f136`; `8070245a8`; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md). beads_viewer, issue #204; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^35]: wordcraft, floor last raised in `29e978d6d`; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^36]: NEXUS, `.github/php-lang-json-untranslated-baseline.json`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md). rakazo, `scripts/checks/ratchets`; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md). squares, `think-g4n9`, `think-be1s`; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^37]: yadflow, CONTRIBUTING.md lines 236–241; see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md). claudes-c-compiler; see [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md).
[^38]: voonhous/crforge, `.github/workflows/build-and-test.yml`@ae8017e6 (623 lines; private data read with secrets at lines 14-25, 270-330); `crforge-data.lock`; `conformance/reference-expectations/<version>.json`; branch `badges`; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^39]: forge-os-trial, `scripts/payroll-engine.sept2026.test.ts` (file header); see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^40]: beads, `engdocs/adr/0002-init-safety-invariants.md`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^41]: Homespun, #233 … #671, then #780 (`e6ae69b9`); see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
[^42]: Murmur, VISION.md@f742a1d:49; spec #226; `predev-force-rebuild.test.ts`; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^43]: tsz, CLAUDE.md lines 157-158; CLAUDE.md 148-182; `bbbbfa9909` (2026-04-30); https://github.com/tsz-org/tsz/pull/17837; rewrite PR https://github.com/tsz-org/tsz/pull/17847 and `refs/pull/17847/head:docs/plan/ROADMAP.md`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^44]: vectorcraft, https://github.com/storytold/vectorcraft/pull/9808; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^45]: Nomi, `scripts/fix-churn.mjs` header ("MCP 的修补一个月 14 次、散在 6 个文件"); introduced `01c0af05b`; `docs/plan/2026-11-02-generation-lock-exit.direction-check.md`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^46]: squares, `packing/defects.yaml`@06756c7; `defects.md`@06756c7; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^47]: storytold, AGENTS.md@18fba6c:60; see [evidence/storytold-craft-common-actions.md](../evidence/storytold-craft-common-actions.md). Smana, ship-it/references/evidence.md; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md). beads, `9a9da38c4`; the quoted line is in `PR_MAINTAINER_GUIDELINES.md` at HEAD, confirmed in the clone; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^48]: lastking, `workflow.md@704880b` §5.1.4; see [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md).
[^49]: crforge, `c8471087` #862 … `2461b18c` #957; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^50]: https://github.com/kunchenguid/firstmate/issues/4873; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^51]: sirix, docs/DEVELOPMENT.md lines 413-418; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^52]: planner, `.agents/skills/fix-bug/SKILL.md`:22-26; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^53]: NEXUS, 582 of 5,180; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^54]: forge-os-trial, `CLAUDE.md` L136–142; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md). planner, `agent-os/standards/development/dates.md`:24-35; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^55]: ZeromatterOSS/slug, `0a89a105f`, `4fc8bcb98`, `AGENTS.md` lines 92-99; see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md). seLe4n; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^56]: slug, V1 Plan 64 (`64-...md` "Finding B"); see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md). storytold/craft-contrib, `rfcs/0102-no-script-hosts.md` L15-24; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^57]: singlepagestartup, `core/30-implement.md` steps 5, 8c; `.agents/contracts/engineering/knowledge-first.md`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^58]: compound engineering, `skills/ce-compound/references/form.md`@ae7c28d; #1979; https://github.com/EveryInc/compound-engineering-plugin/pull/1625; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md). Fusion, `docs/solutions/`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^59]: Backlog.md, `fd20f714`; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^60]: craft-anything, `73771bfa` (https://github.com/storytold/craft-anything/pull/2199); the size is Inferred by the evidence reader; see [evidence/storytold-craft-anything.md](../evidence/storytold-craft-anything.md).
[^61]: air-action-sports, CLAUDE.md line 23; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^62]: Backlog.md, `.github/workflows/ci.yml`; BACK-396; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^63]: autocraft, docs/pipeline.md; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^64]: EnviousWispr, `workers/sentry-triage/routine-prompt-tik-sentry.md` @HEAD; #1431; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^65]: frankensqlite, bd-0p0sp; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md). Homespun, `f00a6d2e`, `e70732a8`, `1d660c0b`; see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md). EnviousWispr, #3734, https://github.com/saurabhav88/EnviousWispr/issues/3729; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^66]: orrery, `orchestrator/tests/test_schema_mirror.py`; see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md). rakazo, 9b931c5a4 (#4934); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md). the-anchor, `.github/workflows/counterpart-check.yml` l.3-6; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md). spec-kitty, ADR 2026-11-01-1; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^67]: vectorcraft, https://github.com/storytold/vectorcraft/issues/11375; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^68]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578; see [evidence/literature.md](../evidence/literature.md).
[^69]: Murmur, VISION.md@f742a1d:67 ("门禁只增不减,除非有记录在案的替代方案"; translation this guide's); see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^70]: spec-kitty, wayfinder report; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^71]: no-mistakes, root `workflow_*_test.go` and related files; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md). Hexalith, `CLAUDE.md`@9fd66c6a lines 114-120; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^72]: tsz, `25de0e2a13`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^73]: air-action-sports, `docs/runbooks/m5-rework-plan.md` at `f674074`; `dc65032`; `docs/admin-workflow-audit-2026-07.md` lines 31–35; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^74]: storytold/.github, `.github/pull_request_template.md` line 9 at `1b4704f0`; see [evidence/storytold-dotgithub.md](../evidence/storytold-dotgithub.md). vectorcraft, https://github.com/storytold/vectorcraft/pull/11363; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md). rue, `53d023bc8`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
