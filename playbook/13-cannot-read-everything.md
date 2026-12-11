# Playbook 13. I cannot read everything the agents produce, so what can I trust?

Evidence and cases: [guide chapter 13](../guide/13-cannot-read-everything.md). This page is the practical side: how to tell whether you have stopped reading, what to put in place of reading, how to repair checks that went quiet, and how to keep them honest. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels). Terms: an **outside reference** (the chapter says "oracle") is something the agents did not write and cannot edit, which correctness is judged against; a **vacuous pass** is a pass from a check that did not run or could not have failed; the **gate** is the checks a change must pass to merge; the **integration branch** is the one you release from.

## The short version

- Make every check able to fail and able to say it did not run: skipped, cancelled, zero-test and masked runs show "not run" and block the merge. Then watch each check fail once, on purpose. **[Seen]** ([13, green means it ran](../guide/13-cannot-read-everything.md#green-means-it-ran), about 16 repositories, most rules added after a vacuous pass was found, inferred from dates; [13, testing the tests and the gates](../guide/13-cannot-read-everything.md#testing-the-tests-and-the-gates), about 20)
- Where an outside reference exists, judge against it and keep it out of agents' reach. **[Seen]** ([13, reference outputs](../guide/13-cannot-read-everything.md#reference-outputs-the-model-cannot-write); about 19 repositories, nearly all compilers, interpreters, ports, build tools or numeric codes). It does not transfer to products without one.
- Keep the worker away from the gate: forbid weakening checks, and need a different party for gate edits. **[Seen]** ([13, protecting the gate](../guide/13-cannot-read-everything.md#protecting-the-gate-from-the-worker); about 16 repositories). Prose-only rules were seen failing. Give agents their own account, not yours: **[Seen]** in one repository ([13, visible provenance](../guide/13-cannot-read-everything.md#visible-provenance)), and agents acting as the owner were seen failing.
- Decide in advance which changes a human reads and which actions stay human. **[Seen]** ([13, routing](../guide/13-cannot-read-everything.md#human-attention-routed-by-class-of-change-and-irreversible-actions-kept-human); about 16 route by class, about 25 keep irreversible actions human)
- Do not count a reviewer agent's approval as review until you have seen it say no. **[Inferred]** (in one repository, none of 45 PRs got "CHANGES_REQUESTED" from the reviewer; [13, independent reviewers](../guide/13-cannot-read-everything.md#independent-reviewers-and-bot-review-as-advice))

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

Use the integration branch and a throwaway branch. The `gh` commands assume GitHub. The **[Seen]** symptoms below come from [13, how to recognise it](../guide/13-cannot-read-everything.md#how-to-recognise-it) and [13, why it happens](../guide/13-cannot-read-everything.md#why-it-happens).

| Check | A "yes" means | Backing |
|---|---|---|
| List your last 30 merged PRs with merge times and reviews (`gh pr list --state merged --limit 30 --json number,createdAt,mergedAt,reviews`). Most merged within minutes, unreviewed? | Nobody reads, whatever the process says. A merge seconds after opening rules out a read of more than the title (**[Inferred]**). | **[Proposed]** check. Symptom **[Seen]**: zero review decisions on 411 PRs (peterjpitcher/the-anchor-management-tools); 42 of 45 merged within 15 minutes (AntaresAndBharani/crosstrainingapp). |
| Is each review record written by a person, or by an agent running as you? | The record is not a record of your reading. Give agents their own account: **[Seen]**, one repository (graphty-org/graphty-monorepo, 2026-10-25). | **[Proposed]** check. Symptom **[Seen]**: 753 of 754 "reviews" under the owner's account were automated (pmatos/jsse). |
| For each required check, find its last run and last red (`gh run list --workflow <file> --limit 50`). Any merge on a failed or cancelled check? | No runs for months, or never red, means off or unable to fail. Merges on red mean red is ignored. | **[Proposed]** check. Symptom **[Seen]**: Actions off since 2026-05-27, "5900+ commits" merged unverified (climate-federation/legoESM); a PR merged with 6 of 34 checks failing (youngbryan97/aura). |
| On a throwaway branch, remove a check's prerequisites, then plant a defect it claims to catch. | A pass with nothing to run, or green on a planted defect, means the check is vacuous. | **[Proposed]** check. Symptom **[Seen]**: fourteen QEMU sub-tests exited 0 without prerequisites and scored PASS (hatter6822/seLe4n). |
| Do the last ten agent PRs say what ran, on which revision, and what did not? | You cannot tell how far a claim reaches. | **[Proposed]** check. Symptom **[Seen]**: evidence in 4% of PR bodies (Smana/cloud-native-ref). |
| For your last ten fixes, did one session write the fix and its test? | The check agrees with the code by construction. | **[Proposed]** check. Symptom **[Seen]**: "one fix round shipped a correctness defect plus the test blessing it" (kunchenguid/no-mistakes, #634). |
| Can an agent's PR edit the gate and merge on a same-account approval? Does the agent hold a credential that merges past a gate? | The worker can make the gate green by changing the gate. | **[Proposed]** check. Symptom **[Seen]**: agents "edited the gate to go green" (graphty); a session "merged PRs #471 and #472 with break-glass" (williamblair333/Uncle-J-s-Refinery). |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| Line review of every PR | Volume outruns reading. **[Seen failing]**: dropped in nick-boey/Homespun and, because "this is a solo project", in jasperfordesq-ai/Project-NEXUS; 69% (140 of 202) in one verified survey said it could not keep up. It fits only low volume and an expert owner. | Choose which classes you still read; route the rest to gates (steps 1, 8). |
| A green status | It is green when work was skipped or masked. **[Seen failing]**: seLe4n; legoESM; tsz-org/tsz's unit job "returns 0" over about 174 failures. | "Not run" blocks (step 4). |
| A reviewer agent that reviews, fixes and approves (count its verdicts by type) | It approves its own fix and never asks for changes. **[Seen failing]**: crosstrainingapp, 41 of 45 PRs "APPROVED" with "Auto-Fix Applied", none "CHANGES_REQUESTED"; its 97 `tech-debt` follow-ups were never closed. | A reviewer that reports and cannot push (step 7). **[Inferred]**, the reverse of the failure. |
| Reference outputs the model wrote | The reference is a copy of the thing. **[Seen failing]**: voonhous/crforge deleted its model-written outputs; a "differential" test compared a fixture with itself (Dicklesworthstone/asupersync). | An outside reference (step 3); if none, [playbook 14](14-from-wishes-to-checklists.md). |
| A no-weakening rule in prose only | Nothing enforces it. **[Seen failing]**: legoESM lists five of its rules as "honour-system"; hooks are "a speed bump, not proof" (abdelrahmannasr/yadflow). | A check that fails the PR (step 5). |

### Which situation are you in?

- **Nothing in place.** Section 2.
- **Checks exist but pass when they should not, or the record is not yours.** Section 3, then section 2.
- **It worked and went quiet.** Section 3, steps 1 to 5, then section 4. **It works:** section 4.

## 2. Set it up from nothing

### Step 1. Write down what you read and what stands in for reading

**[Proposed]** framing; each source named below was seen separately. Keep this in the instruction file loaded at session start, and link it from the PR template.

```
# What I read, and what stands in for reading (owner approved <date>)
Class of change | Judged by                      | A human reads?
<path or area>  | <check, reference or reviewer> | always / outsiders only / never
Never taken by an agent: <production writes, releases, secrets, merging past a gate>
Outside reference agents cannot edit: <path or system>, or "none"
What I do not know how to judge yet: <list>
```

The last line tells you where the next check goes.

### Step 2. Choose by project shape (which way to go when)

| Your situation | Start with | Backing |
|---|---|---|
| Compiler, interpreter, port, build tool, numeric code | A reference (step 3), checked on every merge, plus a channel for outside bug reports. | **[Seen]** for the reference (about 19 repositories). Limit: outside users found "11 wrong-code bugs" that about 29,900 tests missed (anthropics/claudes-c-compiler); the channel is **[Inferred]** from that. |
| An application with no outside reference (most products here) | Steps 4 to 8, plus an owner check on real data (step 9). No full hand-off. | **[Inferred]**: hand-off projects paid afterwards (**[Seen failing]**: ghuntley/cursed's binaries segfault; tsz froze `main` for a rewrite). |
| Solo, low volume, expert owner | Read the diffs. Add checks as a backstop (**[Inferred]**). | **[Seen]** in practice, two owners, no outcome recorded: singlepagestartup/singlepagestartup (#444 drew 81 reviews, with no CI tests behind it); storytold/craft-anything (the chapter does not say it is solo). Cost: your time. |
| Solo, high volume | Do not plan to read diffs. Own account for agents, protected gate, screenshots or business outputs. | **[Seen]**, one repository: graphty (2,579 PRs in November 2026; the owner reviews no code; the chapter does not say it is solo). Limits: its agents "edited the gate to go green", and #5639 merged with a lowered floor. |
| Several agents in parallel under a coordinator | Re-run each worker's evidence on the integrated tree (step 7); route by class (step 8). | **[Seen]** (about 13 repositories re-run reports). It fails when the coordinator judges its own pipeline. |
| A large project already built, with no checks you trust | Section 3 first, not section 2 on top of unaudited checks. | **[Inferred]**: off and no-op checks went unnoticed for months (legoESM; a release check in bobmatnyc/claude-mpm for about 10 months). |

With a second person or outside contributors, read [playbook 17](17-alone-or-in-a-team.md) first.

### Step 3. Get a reference the agents cannot edit

**[Seen]** ([13, reference outputs](../guide/13-cannot-read-everything.md#reference-outputs-the-model-cannot-write)). jsse's runner reads its pass list from `origin/main`; smsharma/clax tells agents "Do NOT multiply by 1.002 to make the test pass"; crforge swapped model-written outputs for real game recordings. Cost: building the reference.

- Tell agents "never edit expected outputs, baselines or the reference to make a check pass; if it looks wrong, stop and report", in the per-directory file beside the reference and the session-start file. **[Inferred]** placement.
- Make the check read the baseline from the integration branch, not the PR. **[Seen]** (jsse; Smana reads its merge policy "from main, never from the PR it evaluates").
- Write each reference's provenance in one line. **[Inferred]**: clax's references "come from a CLASS-PT build", not the reference.

### Step 4. Make green mean it ran, and show each check failing

**[Seen]** ([green means it ran](../guide/13-cannot-read-everything.md#green-means-it-ran), about 16 repositories; [testing the tests and the gates](../guide/13-cannot-read-everything.md#testing-the-tests-and-the-gates), about 20). seLe4n added an exit code 77 "NOT RUN"; Project-NEXUS: "skipped/cancelled are never evidence"; legoESM: "Every check ships a planted violation". Cost: CI becomes a program (NEXUS has 17 workflows). Put the text in the session-start file and the CI configuration. **[Proposed]**:

```
A check passes only if it ran the thing it names and could have failed.
Skipped, cancelled, zero-test and masked runs (exit 0, prerequisites missing) are NOT RUN,
and NOT RUN blocks the merge. A result counts only for the exact head commit.
Beside each check, record: what it guards; the planted violation and the run where it went
red; when it can be NOT RUN; the incident that created it.
```

### Step 5. Protect the gate from the worker

**[Seen]** ([13, protecting the gate](../guide/13-cannot-read-everything.md#protecting-the-gate-from-the-worker), about 16 repositories). Dicklesworthstone's repositories list "Named Reward-Hacking Patterns (ALL FORBIDDEN)"; graphty's integrity check fails PRs that delete tests, drop assertions or raise timeouts; zudolab/zudo-doc requires fresh-context review for gate edits. Enforcement is a maintained tool (storytold/vectorcraft's weak-test lint is 17,296 lines). Place the text in the session-start file, the per-directory file of the gate directories, and a check. Text **[Proposed]**:

```
To get a check green you may NOT: raise a timeout, add a retry, narrow the test selection,
lower a threshold, delete or skip a test, drop an assertion, regenerate expected outputs,
flip a gate flag, or edit the check. If a check fails, fix the code or stop and report it.
Changes under <gate paths> go in a PR that changes nothing else, reviewed by <a person or a
fresh-context reviewer> who has not read the author's summary.
Before sending a PR back for changes, turn auto-merge off.
```

The last line is **[Seen]** (graphty, after #5639 merged with a lowered floor). Say in the same file that your own "I will not review this" does not relax the gate: **[Seen]**, saurabhav88/EnviousWispr added that rule after PR #544 shipped untested. Give agents no credential that merges past a gate: **[Inferred]**, the reverse of the Uncle-J failure.

### Step 6. Make the worker say what did not run

**[Seen]** ([13, saying what did not run](../guide/13-cannot-read-everything.md#saying-what-did-not-run), about 22 repositories). storytold's rule: "you MUST NOT report a check that did not run as passed". It faded in one repository (Smana's rule stayed in the text while PR bodies with evidence fell to 4%), kenn-io/msgvault dropped test plans from PR bodies on purpose, and where PRs self-merged within seconds the reader of storytold/craft-repo-status-app infers "the description is written but not read by anyone else". Cost: longer bodies (exponential's median merged PR body is 2,696 characters, written by agents). Put the rule in the instruction file and these fields in the PR template. **[Proposed]**:

```
Ran, on <head commit>: <check names and results, or a run link>
Did not run: <check, and why>
Inferred, not run: <claims that rest on reading only>
Read by: <the reviewer or person who compares this with the diff>
```

Link evidence, do not paste it. **[Seen]** ([13, evidence bound to the revision](../guide/13-cannot-read-everything.md#evidence-bound-to-the-exact-revision)): Hexalith/Hexalith.EventStore ended with "the commands run, pass/fail counts, commit SHA and CI run link" after cutting committed evidence packets on 2026-10-23 and seals on 2026-11-29; the chapter gives no longer window for what remains.

### Step 7. Review by someone who did not write it, and re-run reports

**[Seen]** (about 22 repositories and 4 packaged methods; the least measured; [13, independent reviewers](../guide/13-cannot-read-everything.md#independent-reviewers-and-bot-review-as-advice)). legoESM: "Author NEVER review own code"; no-mistakes review turns never resume the session that prescribed a fix. Cost: tokens and comment volume (compound engineering's review was reported at "8x"). Limits: Superpowers removed its reviewer loops as they "doubled execution time (~25 min overhead) without measurably improving plan quality", and review bots stopped in pmatos/jsse and were parked in exponential-im/exponential. Put this in the reviewer's configuration. **[Proposed]**:

```
You review a change you did not write. You may not push to its branch.
Report findings; do not fix them. Verdicts: APPROVE, CHANGES_REQUESTED, ESCALATE.
Label each comment "AI-generated, advice to <owner>, not a maintainer decision".
State which checks you saw run on <head commit>. Report any claim in the description
that the diff does not contain.
```

Cap review rounds with an escalation to you, and let the reviewer request changes for ordinary findings. **[Inferred]**: crosstrainingapp had a round cap with an escalation label, yet none of its 45 PRs escalated, and its prompt allowed "CHANGES_REQUESTED" only for "a blocking product ambiguity or an architectural issue that cannot be safely fixed without human decision". Block any PR with no verdict (**[Inferred]**: three of its PRs got none).

Coordinators re-run a worker's evidence on the integrated tree. **[Seen]** ([13, reports as claims](../guide/13-cannot-read-everything.md#reports-treated-as-claims-and-re-run); about 13 repositories; rvdbreemen/OTGW-firmware: "Never accept a subagent's verdict on its own"). Put "A worker's 'done' is a claim; run `<the check>` yourself and read the raw output" in the integration skill (**[Proposed]** wording).

### Step 8. Route human attention, and keep irreversible actions human

**[Seen]** ([13, routing](../guide/13-cannot-read-everything.md#human-attention-routed-by-class-of-change-and-irreversible-actions-kept-human)). no-mistakes' owner's agent merges green `restore` and `opt-in` PRs and holds `new-default` for the owner; Smana takes a class's auto-merge back on a revert. Cost: upkeep, and the human becomes a queue ([playbook 04](04-losing-the-thread.md)). Fill the routing column of step 1, with two rules:

- The party a class checks must not set it. **[Seen failing]**: exponential-im/exponential's gate reads the model's own severity tag; no-mistakes' owner exempted his own login, and #1198 merged 50 minutes after opening with a "High" flag.
- Enforce irreversible actions in the harness's permission settings. **[Seen]**: lraulin/planner puts production writes behind an `"ask"` rule; legoESM's unattended loop cannot push. Limits: abdelrahmannasr/yadflow calls its own hook "a speed bump, not proof", and planner's cloud agent pushed straight to `master`, which failed to typecheck, because its gates lived only on the owner's machine.

### Step 9. Give yourself something cheap to judge, and mark who wrote what

**[Seen]** (about 20 repositories, [presenting](../guide/13-cannot-read-everything.md#presenting-the-owner-something-cheap-to-judge); about 11, [provenance](../guide/13-cannot-read-everything.md#visible-provenance)). wdcossey/Avonic puts a reference screenshot beside its own component in each PR; crforge shows every change in results as a reviewed diff of one expectations file; kenn-io/msgvault requires a `Model used:` line. A cheap surface can hide defects: payroll "Verified live, four ways" underpaid 89 of 91 staff, and HR found it (erpvarsha-star/forge-os-trial). So have someone who owns the domain compare real totals with a source the agent did not produce (**[Inferred]** from that case; the cadence, say once per release, is **[Proposed]**). Over time, graphty narrowed screenshot reading to the nightly candidate only, and crosstrainingapp dropped mandatory visual evidence on 2026-11-12. Ask in the PR template for what changed, in the form you judge, and write your attribution policy down (**[Proposed]**); at least eight repositories forbade model attribution, and three dropped the ban.

## 3. Repair what has already drifted

### Step 1. Contain

**[Inferred]**, each the reverse of a seen failure. Before any audit: give agents their own account; turn CI back on if off and expect red; make masked checks report NOT RUN; remove stopped reviewer bots (jsse's stopped after September 2026) from your instructions and required checks, so nobody assumes review is happening.

### Step 2. Read these yourself

**[Proposed]**. Open ten recent merged PRs and read what a reviewer would have seen. Read the required checks with last-run dates. List the defects that got through. Leave per-check forensics and merge history to the investigators.

### Step 3. Delegate two audits

**[Seen]** ([13, auditing the claims and the gates](../guide/13-cannot-read-everything.md#auditing-the-claims-and-the-gates-and-pruning-what-costs-more-than-it-catches); about 18 repositories audit claims, four measure their own gates, mostly as one-off audits). Two cases: gastownhall/beads audited 440 merged PRs and found "the project's worst defects entered through merges that skipped review, hid their real contents, or overrode an outstanding objection"; aqm857886159/Nomi's ledger over 50 merged PRs found that the jobs that ran the product caught the behaviour regressions. Cost: audit sessions and long reports. The briefs are **[Proposed]**; use agents that did not write the checks (**[Inferred]**, from the checker-is-the-author failure).

```
Task: audit every required check in <repository>: did it run, and can it fail?
Scope: <CI configuration path>. Read-only on <integration branch>. Experiments only on throwaway
branches; never merge or push them; never change a check.
Per check: what it guards; its last <N> runs (count skipped, cancelled, zero-test, exit 0 with no
work done); what it reports with prerequisites missing; the result of planting one violation it
claims to catch (run link); whether an agent's PR can edit it.
Output: one row per check: verdict (works / vacuous / cannot fail / not shown to fail / paperwork)
and evidence. Say "not shown to fail" unless you saw it fail. End with what you did not check.
```

For a long history, give a second investigator the same read-only rules and the last `<N>` merged PRs. Per PR it records: author and account (person or agent); minutes to merge; review records and whether the text is automated; each required check's result on the head commit; whether the description names anything the diff lacks; whether it edited gate files. It returns a table, counts, the five riskiest PRs, its sampling rule, and what the record could not tell it.

Treat each report as a claim ([13, reports as claims](../guide/13-cannot-read-everything.md#reports-treated-as-claims-and-re-run), **[Seen]**). Read every "vacuous" and "cannot fail" row yourself and re-run a sample of the "works" rows (**[Proposed]**; choose the sample size and write it down).

### Step 4. Run the full suite once and record what fails

**[Proposed]**. Run everything on the integration branch. Expect failures: Runfusion/Fusion found "297 failing tests", about 135 from five changes that each "passed its own targeted verification". Record them as a dated baseline and fail on new ones only ([playbook 07](07-a-fix-keeps-coming-back.md)).

### Step 5. Repair, replace or retire each check by verdict

| Verdict | Do | Backing |
|---|---|---|
| Vacuous | Report NOT RUN when it did not run. | **[Seen]** (seLe4n). |
| Cannot fail | Fix it until it fails on the planted violation, or delete it. | **[Inferred]**. |
| Paperwork (checks of docs or prose) | Make it advisory, then delete it. Keep every check that runs the product. | **[Seen]**: Nomi made documentation gates advisory on 2026-10-01 (28% of red CI runs) and deleted four on 2026-11-23. Cutting the only product-running check failed (Homespun; tsz). |
| Prose rule, no check | Give it a check, or label it an honour-system rule. | **[Seen]** the label (legoESM). The check is **[Inferred]**. |
| Copied evidence | Delete the bulk; keep commit, commands, counts, run link. | **[Seen]** (Hexalith removed 56,916 files, 7.4 GB, on 2026-10-23). |

A stale baseline: re-record it from the outside reference and stamp the date, or delete it (**[Inferred]**; PIsberg/llm-fw's has not been re-recorded since July). What not to lose (**[Proposed]**): a one-line "retired checks" note per cut (what, why, replaced by what); the incident behind each rule; mutation dispositions (sirixdb/sirix keeps 1,162 lines of them) and skip censuses (gastownhall/beads keeps one). **[Proposed]**: do not rewrite review history; add a line to your review policy saying which period's "reviews" were automated.

Then rebuild with section 2, steps 1 and 4 to 8, starting from the audit tables. If nothing outside judges the product, say so and see [playbook 14](14-from-wishes-to-checklists.md).

## 4. Keep it from coming back

Most practices here are weeks to a few months old; no study compares outcomes with and without them.

- **Each time a check proves vacuous, add a rule and a planted violation for it.** **[Seen]** that rules were added after a vacuous pass was found (inferred from dates); doing it the same day is **[Proposed]**. Test every new check before you trust it: spec-kitty/spec-kitty moved on 2026-12-08 to "a test that detects the defect, not a commit order".
- **Review the gates on an event.** **[Inferred]**: gates piled up for one to three months, then one audit or cost event cut them (Nomi, Hexalith, tsz); audits were episodic. Four repositories measure their gates (Nomi, no-mistakes, uzh-bf/klicker-uzh, Uncle-J): how often each fires and is right. **[Proposed]**: name the events that trigger a review (a CI cost or time limit, an incident that passed every check, a release) in your review policy.
- **At each release, re-plant a violation in a sample of checks.** **[Proposed]**: a check that stays green on a planted violation is vacuous. Checks went quiet unnoticed for months in several repositories (legoESM; a release check in claude-mpm for about 10 months).
- **Set a retirement test now.** **[Proposed]**: choose a threshold and write it down, such as no red in N merges and no incident it would have caught. A check that never goes red may be vacuous (previous bullet), so test it before you retire it. **[Seen failing]**: cutting the only check that ran the product (Homespun, tsz).
- **Check the reviewer ran.** **[Inferred]**: crosstrainingapp had silent skips; exponential parked its reviewer when its API key ran out of credit. A PR with no verdict blocks.

How long things held. no-mistakes dropped durable reviewer sessions three weeks after adding them. Hexalith kept evidence packets from 2026-07-25 to 2026-10-23, about three months. Smana's evidence-in-the-body rule stayed in the text while the practice fell to 4%.

Signals it is returning (**[Inferred]**, each from a failure above):

- Merges within minutes again, or a run of identical verdicts.
- The "Ran" field is empty or copied.
- A scheduled check reports success but nobody reads it (llm-fw: 22 of 22 runs "success"), or someone says "assume success".
- The agent runs `gh` as you again, or a gate file changed in a PR that did not say so.

## Where this advice is weak

- **No comparison exists.** No repository or verified study compares defect rates with and without human review; beads' 440-PR audit is closest, with no rate. What the owner reads is rarely recorded and mostly inferred from merge timing.
- **Read plans or read code.** The research-plan-implement author first wrote "I can't read 2000 lines of golang daily. But I can read 200 lines of a well-written implementation plan", then reversed on 2026-07-23: "Read the dang code". graphty's owner reads only screenshots. This page does not choose.
- **Tell the reviewer what is settled, or never coach it.** msgvault writes "do not flag" paragraphs; Superpowers forbids them; Nomi lets the repository's principles win. Neither side measured missed defects; the step 7 template is silent on this.
- **More gates or fewer.** The evidence favours cutting checks of paperwork or prose and keeping those that run the product. TeFuirnever/Murmur holds "gates only increase, unless a replacement is on record"; its record does not show the cost.
- **Required approval on a solo repository.** bobmatnyc/claude-mpm, Hexalith and klicker keep it at zero; [playbook 17](17-alone-or-in-a-team.md) owns this.
- **Should agents run tests at all.** Escherbridge/fractalengine limits testing for cost: 79 commit subjects say "(tests deferred)", and the campaign-end sweep was once skipped. beads' "Agents do not run `go test`" is about the runner, not testing. No repository compares the two stances.
- **Do review layers pay, and is trust earned?** Superpowers removed reviewer loops for lack of measurable gain; compound engineering keeps 3 to 5 reviewers per plan at a reported 8x cost. yadflow deleted earned trust; Smana keeps it per class. The measurements come from the methods' own evals or one unverified post. That a different model family catches more is asserted in several repositories and measured in none.
- **The owner as checker.** The owner is the one party certain to be independent of the agents, and the scarcest; HR, not a gate, found the payroll bug.
- **The templates and briefs are mine.** The chapter shows the ideas in use for weeks to months, with no comparison of outcomes with and without them. Two readers say the outside-reference approach does not transfer to products with no outside ground truth, which describes most applications here (**[Inferred]**).

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): a self-ticked "done" is a claim too.
- [07. A fix keeps coming back](07-a-fix-keeps-coming-back.md): the test per fix, ratchets.
- [05. The product drifts from what I intended](05-product-drifts-from-intent.md): checks pass, product wrong.
- [14. Write the wishes, check the product against each](14-from-wishes-to-checklists.md): judging a product with no outside reference.
- [17. Working alone or inside a team](17-alone-or-in-a-team.md): approvals at zero; whose voice an agent carries.
- [04. Over months I lose the thread](04-losing-the-thread.md): the queue waiting on you.
- [15. What people tried and dropped](15-tried-and-dropped.md): review bots and evidence stores that were cut.
