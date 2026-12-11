# Playbook 07. I fixed this already, and it is back

Evidence and cases: [guide chapter 07](../guide/07-a-fix-keeps-coming-back.md). This page is the practical side: how to tell whether fixes are coming back, how to make a fix stay fixed, how to repair a project where they already return, and how to stop it recurring. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Treat "fixed" as a claim until a test that fails on the old code and passes on the new says otherwise. **[Seen]** ([07, a test per fix](../guide/07-a-fix-keeps-coming-back.md#a-test-per-fix-shown-to-fail-without-it); 18 repositories from 15 owners, mostly kept; it fails when the test covers only the reported case). Run that test in a check that gates merging. **[Inferred]** (reverse of the tests that did not run in CI)
- When a kind of fault returns, fix the class: look for siblings and copies, then let a check or a structure stop the whole kind. Write a note last. **[Seen]** ([07, mechanical check](../guide/07-a-fix-keeps-coming-back.md#a-recurring-class-turned-into-a-mechanical-check), 21 repositories with 21 owners, where checks on code stayed and checks on prose and process were cut; [07, one place](../guide/07-a-fix-keeps-coming-back.md#the-class-fixed-at-one-place), 16 repositories from 15 owners)
- Prove the net can fail: put the bug back and watch the test go red. **[Seen]** ([07, proving the net can fail](../guide/07-a-fix-keeps-coming-back.md#proving-the-net-can-fail); 13 repositories from 12 owners, mostly new, July to December 2026)
- Count repeats, and let the count trigger a stop and a review of the class. **[Seen]** ([07, repeats counted](../guide/07-a-fix-keeps-coming-back.md#repeats-counted-with-escalation-from-instance-to-class); 8 repositories with 8 owners; it fails when a review becomes a citation, as in Nomi, where one review is cited by 51 commits)
- On a small, young project with one agent landing at a time, keep the first two actions and skip the machinery. **[Inferred]** (the studied costs were large; see section 2)

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

```
# 1. Share of fix commits, then the files that absorb them (adjust "fix" to your convention)
git log --no-merges --format=%s | grep -ciE '^fix'
git log --no-merges --format=%s | wc -l
git log --no-merges -E --grep='^fix' --name-only --pretty=format: | grep -v '^$' | sort | uniq -c | sort -rn | head -20
# 2. Reverts in the last 30 days
git log --since='30 days ago' --format='%h %ad %s' --date=iso -i --grep='revert'
# 3. When a line of a fix disappeared, and in which commit
git log -S'<a distinctive line of the fix>' --format='%h %ad %s' --date=short -- <path>
```

| Check | A "yes" means | Backing |
|---|---|---|
| Is the share of fix commits high, or do a few files carry dozens of fixes (block 1)? | Look there first. A high share is not proof of repeats, and squash merges hide churn. | **[Proposed]** check; symptom **[Seen]**: 47% of gastownhall/gastown's non-merge commits start with "fix"; one file in aqm857886159/Nomi drew 171 fix commits. |
| Search issues and messages for "again", "still", "third"; look for revert chains (block 2). | Hits are returns you can name; they are your sample for section 3. | **[Proposed]** check; symptom **[Seen]**: graphty-org/graphty-monorepo #11918 ends "(again after #9409)"; gastownhall/beads made five revert commits in under two hours on 2026-05-11. |
| Take the last ten closed fixes. Did each ship a test, did you see it fail on the old code, and does the required check run it? | Every "no" is a fix with no net. | **[Proposed]** check; symptom **[Seen]**: jlevy/squares logged 87 of 523 defects as repeats and found "121 fixes left no regression check behind". |
| For one of those tests, revert only the production change and run it. | If it passes, the test cannot fail. | **[Proposed]** check; symptom **[Seen]**: bulletbiter99/air-action-sports, "A test can pass with the bug restored. Three times this session". |
| List the test directories on disk, then the ones the required check runs. | A directory the check skips is a net that does not hold. | **[Proposed]** check; symptom **[Seen]**: guards in 2389-research/orrery's worker suite are not run by CI; Escherbridge/fractalengine's filters "silently ran 0 tests". |
| For the last three returned bugs, search for the fixed pattern and for a second copy of what was fixed. | Unfixed siblings or copies mean the class is open. | **[Proposed]** check; symptom **[Seen]**: in quarto-dev/q2 `css:` was fixed while `include-in-header:` in the same block stayed broken. |
| For one returned bug, find when the fix disappeared (block 3). | Removal by a merge, move, port or "simplify" means a lost fix or lost reason, not a new bug. | **[Proposed]** check; symptom **[Seen]**: a storytold/photocraft fix "was lost when the menu bar moved to the shared framework". |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A regression test with every fix | It reproduces only the reported case. **[Seen failing]**: jeffreyp/goread2's first fix, with a test, "only handled the full-page case"; TeFuirnever/Murmur's sixth download report got 26 tests and the next release broke the same user path. | Test the user's path. **[Inferred]** (reverse of the two failures). Add adjacent cases (renamed, aliased, nested). **[Seen]** in tsz-org/tsz's instructions (one repository; its deepest class stayed open). |
| Tests that do not run in the required check, or cannot fail | The check skips them, or they pass with the bug back. **[Seen failing]**: orrery, fractalengine and air-action-sports above. | Make the check run every suite and fail on zero tests. **[Inferred]** (reverse of the failures). Break the code on purpose. **[Seen]**: wdcossey/Avonic's tool, "87 of 87 caught". |
| A prose rule or lessons log as the only answer to a repeat | The mistake keeps happening. **[Seen failing]**: after air-action-sports wrote "Any new INSERT must go through `writeAudit()`", raw inserts grew from 50 to 72; compound engineering reversed on 2026-11-02 ("a note that has to be looked up did not stop the repeat"). | Delete the cause, make it impossible by structure, add a check, then write it down. **[Seen]** (Nomi's ranking). |
| A check that matches text (spellings, documents, workflow files) | Each review finds another corner case. **[Seen failing]**: abdelrahmannasr/yadflow's guard took six issues in five days and grew to 2,249 lines; hatter6822/seLe4n removed its documentation checkers. | Check an effect of the running product, not the wording. **[Inferred]** (the checks that stayed executed the product; [playbook 13](13-cannot-read-everything.md)). |
| A ratchet (a stored count of known violations that must not rise) that agents can raise in their own change | The count rises with the code. **[Seen failing]**: jasperfordesq-ai/Project-NEXUS's baseline marked "never hand-edit" rose eleven times in August. | Make raising a visible act. **[Seen]**: tsz's known-failures list needs a recorded generation bump (108 entries on 2026-07-10, 1 on 2026-08-19); the count still rose through nine such bumps on the way down, but each rise left a record. elie222/rakazo, since 2026-12-07 (days of evidence), also fails when a baseline allows more than the code has, so slack cannot hide new violations. |
| An escalation review that every later fix can cite | Work goes on in the hotspot after one review. **[Seen failing]**: one Nomi direction check is cited by 51 commits. | Cover named files and a short window; require a new review after the next fix there. **[Proposed]** |

### Which situation are you in?

- **Nothing in place.** Section 2.
- **Something exists and is the wrong thing** (rows above). Section 3, then section 2's choices.
- **It worked and has drifted.** Section 3 from step 2, then section 4.
- **It works.** Section 4.

## 2. Set it up from nothing

Steps 1 to 3 suit every project. Steps 4 to 6 come as the project grows; the table at the end says which.

### Step 1. Write what "fixed" means, where closing happens

The test rule is **[Seen]**: the storytold organisation's shared rule 29, "A bug fix SHOULD add a test that fails without it"; Dicklesworthstone/asupersync wants an "old-code-red and repaired-code-green receipt". The "Part of" rule was seen without any outcome reported: storytold/.github's pull request template allows `Fixes #` "only when this fixes the whole issue", otherwise "Part of #N." and what is left, and one storytold/vectorcraft pull request said "The issue stays open" (cost, from rue-language/rue: "'Part of' PRs strand their issues"). The wording below is **[Proposed]**.

```
## What "fixed" means here
A fix is finished when all hold. If one does not, say which and leave the issue open
(write "Part of #<n>" and what is left, not "Fixes #<n>").
1. Test: it fails on the code before the fix and passes after. Say how you saw it fail.
2. Path: it uses the path the user takes, plus one adjacent case (<a sibling, an alias, a nested form>).
3. Siblings: you searched for the same pattern and for copies; fixed here or listed in <tracker>.
4. Place: name the layer that owns the behaviour and why the fix is there, not at the symptom.
5. Gate: the test runs in the required check on <integration branch>.
Never delete or weaken a test that reproduces a past bug without the owner's written approval.
```

Placement, **[Proposed]**: the block goes in the session-start instruction file, read before the work; one field per item goes in the pull request or closing-note template, read at closing; a check tests what can be tested (steps 2 and 3).

### Step 2. Make "fails without the fix" checkable

Two ways to go. A claim in the commit message: **[Seen]** in PIsberg/llm-fw (159 messages say red first; 5 in August, 82 in November 2026), though the evidence reader could not verify the claims. A mechanical check: **[Seen]** in sirixdb/sirix since 2026-12-06 (days of evidence), where a new regression test must fail at the merge base; spec-kitty/spec-kitty replaced its red commit on 2026-12-08 with "a test that detects the defect, not a commit order". The sketch below is **[Proposed]**; run it in a fresh CI clone:

```
base=$(git merge-base origin/<integration branch> HEAD)
tests=$(git diff --name-only --diff-filter=AM "$base" HEAD -- <test paths>)
git checkout --detach "$base" && git checkout <pull request branch> -- $tests
<test command> $tests      # at least one must FAIL here; if all pass, reject the test
```

Read the failure: a test that fails only because it cannot compile or import the new code proves nothing. **[Proposed]**

Some incidents cannot get a unit test (a DNS failure inside a jail, in williamblair333/Uncle-J-s-Refinery's audit). Require the closing note to name another control or `none, because <reason>`. **[Proposed]**

### Step 3. Make the net required, real and able to fail

- **[Inferred]** (reverse of the zero-test and local-only failures): the required check runs every suite and fails on zero tests. List in the instruction file what CI cannot run (hardware, data) and who runs it when.
- **[Seen]** Run tests on what users get (MrLesk/Backlog.md tests the compiled binary as well as the source) and break the code on purpose. Small project: once per fix, by hand (**[Proposed]** form). Larger: Avonic's tool breaks each behaviour in a copy of the repository; graphty fails pull requests that delete tests, drop assertions or raise timeouts. Cost: mutation runs, a tool to maintain, and review of flagged tests. Limits: these practices are mostly new (July to December 2026), and saurabhav88/EnviousWispr's test-hardening issues peaked at 196 in October before its gate was narrowed, so volume can outrun attention.

### Step 4. Turn a returning class into a check, and record it

**[Seen]**: exponential-im/exponential, "A fix without a check is half done"; kenn-io/msgvault moved timing-flaky tests from a prose rule (2026-08-30) to a lint (2026-09-26). Structural fixes were kept where adopted (gastownhall/beads' "central chokepoint (executable, not advisory)" after eight patches; lraulin/planner's one constant, `READER_TIME_ZONE`). Cost: design work (msgvault's consolidation took 7 PRs). Limits: a check holds only the pattern it encodes (squares' gate caught none of 109 soundness defects), and checks on prose and process were cut (seLe4n removed its documentation checkers).

Tell the agent in the instruction file: "If a kind of fault returns, do not patch it a second time. Delete the cause, make it impossible by structure, or add a check that fails the whole class. Write a note only if those were ruled out, and say why." The ranking is **[Seen]** in Nomi (one owner); the wording is **[Proposed]**. Put this record in the pull request template, **[Proposed]**; its fields come from Nomi's four reasons, tsz's pull request bodies and sirix's "Why tests missed it".

```
Class:            <the kind of fault; the pattern to search for>
Siblings found:   <list, with the search you ran>; fixed here / tracked in <item>
Owning layer:     <layer>, and why the fix is here
Earliest step that should have caught it: <step>
Why it did not:   no gate / gate only checks that something was written / gate missed this shape / nobody ran it
Stops the class:  delete / structure / automatic check / note (say why not the first three)
Scope of that check: <what it covers, and what it does not>
```

Ask for fixed reasons, not free text. **[Inferred]** (Project-NEXUS kept a "Root Cause:" line in its template, and only 549 of 5,161 fix commits, 11%, fill it).

Keep the reason beside a deliberate oddity. **[Seen]**: erpvarsha-star/forge-os-trial ("each was a real bug once, do not undo") and orrery's "CHESTERTON'S FENCE" comments (added when lost stages were restored; one instance); the chapter reports no measurement of whether such notes stop reversals. **[Seen failing]**: a note alone did not hold in ZeromatterOSS/slug, whose own review found the code still breaking a lock rule after it was written down, and a lesson kept in one repository was not read by the agents of another (storytold/craft-contrib). Form, **[Proposed]**: `Do not undo: <what>. Reason: <the bug>. Test: <name>.` The test is your addition: a test that fails if the oddity is removed makes the note checkable.

### Step 5. Set an escalation trigger and a stop rule

**[Seen]**: Nomi's `scripts/fix-churn.mjs` flags a file, concept directory or concept owner at its third fix in 14 days, and a direction check by someone who did not take part is then required. It counts areas as well as files: one area was patched 14 times in a month across 6 files, so no file reached three. Stop rules, written down in three repositories with no outcome reported: storytold rule 36 (after two failed fixes, leave the pull request a draft and stop); Smana/cloud-native-ref ("Three failed fixes means the architecture is wrong"); beads (stop merging in an area after a sync-critical revert). Cost: a review per trigger, waiting, and noise. Limits: the trigger fails when a review becomes a citation (Nomi, section 1) and when successive fixes are honestly different cases (voonhous/crforge).

Instruction-file text, **[Inferred]** (the seen stop rules plus Nomi's review):

```
If two different fixes for the same bug or failing check have not worked, stop. Leave the work as a
draft, write what fails and what you tried, and ask for a review of the class.
```

A counter, **[Proposed]**. Choose your window and threshold and write them down (Nomi's: 3 in 14 days).

```
git log --since='14 days ago' --no-merges -E --grep='^fix' --name-only --pretty=format: | grep -v '^$' > fixed-files.txt
sort fixed-files.txt | uniq -c | sort -rn | awk '$1>=3'                        # by file
sed 's|/[^/]*$||' fixed-files.txt | sort | uniq -c | sort -rn | awk '$1>=3'   # by directory
```

### Step 6. Guard copies, merges and ports

**[Seen]**, five repositories, each after an incident since 2026-08, no removal seen: orrery's schema mirror test compares the shared tables of two files; rakazo pins constants kept in two languages; spec-kitty added changelog fragments and a merge queue after rebases re-added entries. Cost: a test per pair of copies, or a queue. storytold/wordcraft's port (403 commits, merged 14 hours after opening) lost about 110 tests that "had silently dropped out", so count the tests that run before and after any port or move. **[Inferred]** (reverse of that failure)

### Which way to go when

| Your situation | Start with | Backing |
|---|---|---|
| Solo, young, one agent landing at a time | Steps 1 to 3 and the stop rule; revert the fix by hand to see the test fail. No counters, ratchets or mutation tool yet. | **[Inferred]**: the heavy forms cost (240 commits on one NEXUS baseline); no study compares small projects with and without them. |
| Solo, long-lived, many agents in parallel | Add the mechanical red-first check, the class record, the counter, and ratchets for counts you can take (raising one must be a visible act, section 1). | **[Inferred]**: a combination of seen parts. Nomi (one owner, many parallel sessions) runs the counter and the ranking; the red-first check is sirix's; ratchets are tsz's and rakazo's. |
| A team | Put the fields in the pull request template and the checks in the required gate; add a merge queue where copies and rebases collide. | **[Inferred]**: nearly all studied repositories have one owner and transfer to team review is not shown; see [playbook 17](17-alone-or-in-a-team.md). |
| One file or area absorbs the fixes | Count by area, and fix the class once in a structure. | **[Seen]** for the structural fix (beads, planner). That size causes the repeats is only an evidence reader's inference; see [playbook 11](11-which-part-does-this-belong-to.md). |
| An outside reference or a production signal exists | Compare against the reference; never refresh the snapshot to go green. Close as fixed only after a deploy and a wait. | **[Seen]**: yadflow, "If the golden test fails, stop"; storytold/autocraft closes only after a deploy at least 24 hours old, using its own telemetry (its rules do not apply without such a signal). A reference covers only what it covers (forge-os-trial's payroll checks agreed while its data loader underpaid "89 of 91" staff) and costs to keep (voonhous/crforge's CI is 623 lines with eight jobs). Without either, nothing outside the code holds a fix (an inference). |

## 3. Repair what has already drifted

### Step 1. Put the stop rule in today

Add section 2, step 5's stop rule to the instruction file. It costs a paragraph, plus a review each time it fires. **[Seen]** written down in storytold, Smana/cloud-native-ref and beads; the chapter reports no outcome for it.

### Step 2. Read the signals yourself

Read the last five "again" issues and the diffs of the top three hotspot files yourself, so you can judge what the investigator brings back. Leave the history sweep and the test runs to it.

### Step 3. Delegate: which fixes returned, why, and did the net hold

Give this to an agent that made none of the fixes. **[Proposed]**; the cause list is the chapter's [why it happens](../guide/07-a-fix-keeps-coming-back.md#why-it-happens), and the net audit echoes Uncle-J-s-Refinery's audit of past incidents (101 of 188 had no control).

```
Task: find fixes that returned in this repository, say why, and test the net behind each.
Do not push, or edit issues or the tracker. Run tests only in a throwaway clone.
Scope: history of <integration branch> since <date>; start from <hotspot files or directories>.
Part 1. Group fix commits and issue titles into clusters, one per bug or kind of bug. Read diffs,
not messages alone; squash merges hide churn, so read pull request and issue titles too. For each
cluster list the fix commits (hash, date) and say whether each later fix was in the same place,
a sibling, or another layer. Name the cause from this list only: sibling left open; fix in the
wrong place or one copy; fix lost in a merge, move or port; test not run in the required check;
test cannot fail; test covers only the reported case; reason for a deliberate choice lost;
text-matching guard met a new spelling; layers that were each correct failed in combination; none of these or cannot tell. Mark a cause you infer
rather than see in a diff as "inferred".
Part 2. For the latest fix in each cluster: find its test, or write "none". Check out the commit
before the fix, bring in only that test, run it, and report whether it fails. Read the CI
configuration and one recent run log: does the required check run it, and how many tests ran in
that suite? Does it use the user's path, or only the reported case?
Output: a table: cluster | files | fix commits | how it returned | cause | test | fails before
fix? | runs in required check? | covers user path? | evidence | commands run. If you could not run
something, write "not run" and why. Never infer a pass. Rank the clusters by number of fix
commits and report at most <N>.
```

Read the rows where a test passes before the fix or does not run in the required check. Those fixes have no net.

### Step 4. Repair the nets, then the classes

First give the hotspots a required check that can fail (section 2, step 3). Then take one cluster at a time and climb the ladder: delete, structure, check, note. Replay each new check: put the old bug back and see it fail. **[Inferred]** (a check holds only the pattern it encodes). Add the user's path beside a test that covers only the reported case; do not replace it. **[Inferred]** (reverse of the goread2 and Murmur failures)

### Step 5. Handle the rotted artefacts

| Artefact | Do | Do not lose |
|---|---|---|
| Baselines raised by agents | Re-measure and reset to the real count in one reviewed change; make raising visible. Floors rot too: wordcraft's floor sits at 90.4% against 97.7% actual. **[Inferred]** | The reason for each past raise: read the baseline file's history first. |
| Lessons logs and mistake lists | For each entry, ask if the mistake can still be made; if so, replace it with a check, then archive the entry with a pointer. Stop auto-loading a large log. **[Seen]** once, with no outcome reported: storytold/craft-anything stopped at about 100 KB on 2026-11-20. | Entries still guarding something: after MrLesk/Backlog.md deleted its list on 2026-09-24, "Cannot find module" failures reached main from 2026-12-08 (the same mistake, by the evidence reader's inference). |
| Text-matching checks that fire on noise | Remove or narrow; in the commit, say what each was added for and what now covers it, or "nothing". **[Proposed]** | The incident each came from; reproducers of real incidents (Dicklesworthstone/asupersync needs written owner approval to remove one). |
| Issues closed as fixed that returned | Link the return to the earlier item; reopen only with a stated difference. **[Seen]**: autocraft, "This cause was reported before in issue N, closed as completed; it came back"; saurabhav88/EnviousWispr reopens only when it can say "what is genuinely different", after "two real false reopens". Closure and reopen rules date from 2026-08, so the evidence is short. | The history on the old item. |

Also compare the number of tests that run now with a past good commit, to find suites that silently stopped. **[Proposed]** A fix cut down to finish and reported as done also looks like a return; the chapter found no repository that traced a return to one, so the link is an inference (see [playbook 03](03-deferred-things-vanish.md) and [playbook 02](02-cannot-tell-what-is-done.md)).

## 4. Keep it from coming back

- **At every fix:** require the section 2 step 1 block. **[Proposed]** (the block is mine); its first line was seen with short windows: llm-fw's red-first mentions went from 5 in August to 82 in November 2026, and sirix's mechanical check dates from 2026-12-06.
- **Weekly or at each release:** run the counter by file and directory; at a trip, require the class review. **[Proposed]** (the cadence is mine). Nomi, one owner, shows the trigger in use: 1,527 commits carry a direction-check trailer (October 922, November 560, December 45). **[Proposed]** guard against its 51-commit citation: one review covers named files and a window, and the next fix there needs a new review.
- **Whenever a baseline or count is raised:** require the reason in the same change and read the baseline file's history monthly. **[Inferred]** (NEXUS raised its "never hand-edit" baseline eleven times in one month, and an agent at youngbryan97/aura wrote that three of its baseline raises were "my own commits"; tsz's recorded bumps left a trail, though the count still rose nine times).
- **Log recurrence, and commit the figure.** **[Seen]**: squares logged `regression:` and `recurrence_of:` per defect, but entries fell from 417 in August to 1 in November when its working regime changed; if entries stop, check whether the bugs or the logging did. Nomi tracks a 30-day recurrence figure whose value is not committed; commit yours. **[Proposed]**
- **Set a retirement trigger when you add a check, and record the replacement or "none".** **[Proposed]** (the trigger is mine). Retirements were seen, after the fact: squares made timing rules advisory on hosted runs after "2.3x on identical code" variance; EnviousWispr removed nightly and post-merge runs that "found no confirmed real defect", and narrowed its gate on 2026-10-18 after test-hardening issues peaked at 196.
- **Treat an advisory or absent gate as no gate.** **[Seen failing]**: Dicklesworthstone/frankensqlite dropped GitHub Actions as its gate on 2026-09-01; nick-boey/Homespun took lint out of CI on 2026-03-09, cleared errors on 2026-05-17, and had errors back nine days later.

Signals it is returning: the fix-commit share rises; "again" appears in titles; a file or area trips the counter; a reproducer goes red on main (one did in frankensqlite, nine days after its fix); the share of fixes with no regression check rises; cleaned-up errors reappear within days. **[Inferred]** (symptoms the chapter lists, used as warnings).

## Where this advice is weak

- **Prose lessons or checks.** Nomi, Uncle-J-s-Refinery and compound engineering moved to checks; sirix (about nine postmortems a day from 2026-11-14 to 2026-12-06), singlepagestartup/singlepagestartup and Runfusion/Fusion still invest in prose. Neither side measured prevention. A verified replay study found a pre-commit lint stopped its one drift scenario every time, and its author concluded that for invariants written in code a deterministic pre-commit check is "the only reliable defence". The same study replayed two prose rules: one failure did not occur with or without its rule, and the other rule made no difference. It used one repository its author designed, with three runs per condition. Prose lessons were never shown to prevent repeats; that is not proof they never do.
- **More gates or fewer.** seLe4n and Hexalith/Hexalith.EventStore cut checks of prose and workflow text; Murmur says gates "only increase, unless there is a recorded replacement"; kunchenguid/no-mistakes keeps 17 root test files on its CI, release and configuration, most parsing its workflow YAML. Section 3 sides with cutting checks of prose and text and keeping checks that run the product; Murmur's rule is the counter-position, and the evidence does not settle it.
- **Do gates find what matters?** squares' gate caught 0 of 109 soundness defects and review 83; spec-kitty reports a rule written as an automated check holds. **[Inferred]**: gates hold the pattern they encode; review or a new reference finds new classes.
- **Every fix a test, and red-first how?** Most say yes. rakazo limits it ("Add a test only for a behavior no existing test would catch breaking"); spec-kitty calls its 1.46 M-line suite "evidence of past intent and behaviour, not requirements on the successor"; Escherbridge/fractalengine dropped test-first discipline on 2026-07-17. Red-first is a commit-message claim in llm-fw and a mechanical check in sirix.
- **Fix again, revert, or accept.** When its GPU register cap came back (#448, after #361), HadrienT/quant-modeling measured it, accepted the cap for some kernels and narrowed the test; tsz's revert `25de0e2a13` recovered 56 of 74 tests and broke 22 that depended on the change.
- **Counts the owner declines.** An outside review of one repository found about 23 of 100 pull requests were supervision-machinery repair; the owner rejected the finding. A count that the owner does not accept triggers nothing.
- **Naming the layer.** tsz records it in each pull request, and its deepest class still led to a rewrite draft (2026-08-20); no repository shows that naming it made a partial fix less likely to return.
- **Thin.** No repository measured whether any practice lowered recurrence; only squares, Nomi and singlepagestartup measure it at all. Fix counts are noisy. The family counts above are rows in the guide's comparison table (how often a practice was written down), not a census and not a measure of effect. Packaged methods' answers to this problem are mostly prescribed, not shown working in adopters. Closure and reopen rules date from 2026-08 and mostly come from one organisation. Nearly all repositories have one owner. Every template and brief here is **[Proposed]**.

## Related pages

- [06. Decisions do not stick](06-decisions-do-not-stick.md): a fix that undoes a deliberate choice.
- [03. Things I put off disappear](03-deferred-things-vanish.md): a fix cut down to finish and reported as done.
- [11. Which part does this belong to](11-which-part-does-this-belong-to.md): fixes at the symptom, in a dead copy, or in one huge file.
- [13. I cannot read everything the agents produce](13-cannot-read-everything.md): whether green means anything; outside references.
- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): ratchet counts as status; levels of done.
- [10. Instructions keep growing](10-instructions-keep-growing.md): incident rules grow the instruction file.
- [17. Alone or in a team](17-alone-or-in-a-team.md): nearly all the evidence has one owner.
