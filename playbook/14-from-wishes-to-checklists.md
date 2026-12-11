# Playbook 14. I want to write down my wishes, check the product against each, and keep a checklist

Evidence and cases: [guide chapter 14](../guide/14-from-wishes-to-checklists.md). This page is the practical side: how to find where the product stands against what the owner wanted, set that up, repair a checklist that has rotted, and keep the answer honest. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels). Much of it is inferred or proposed: no studied repository kept a whole-product checklist of wishes true by hand.

## The short version

- Write each wish short, in the owner's words or approved by the owner, before anything is checked against it. **[Seen]** ([14, what the forms that held have in common](../guide/14-from-wishes-to-checklists.md#what-the-forms-that-held-have-in-common): the vision files of kunchenguid/no-mistakes and kunchenguid/firstmate (one owner), each approved by the owner; sirixdb/sirix's vision, approved after 17 hypotheticals.) Unratified model drafts were seen failing, and an approved draft was still never cited again in one repository.
- Find where the product stands with a dated investigation by agents that did not build it, run against a named commit. **[Seen]** ([14, the investigation](../guide/14-from-wishes-to-checklists.md#the-investigation-as-a-dated-event): about 20 independent repositories ran one once or a few times; recurring only in one owner's, for about three months.)
- Turn each wish a script can check into a shrink-only count. **[Seen]** ([14, a narrow wish](../guide/14-from-wishes-to-checklists.md#a-narrow-wish-turned-into-a-check-whose-count-is-the-status): about 25 independent repositories.) It covers only what can be counted.
- Do not keep a whole-product checklist with a status cell per wish, updated by the agents doing the work. **[Seen failing]** ([14, kept by hand](../guide/14-from-wishes-to-checklists.md#a-standing-whole-product-checklist-kept-by-hand): stale within days to weeks.)
- One person who holds the intent and uses the product daily may need nothing written yet. **[Seen]** ([14, when it does not apply](../guide/14-from-wishes-to-checklists.md#when-it-does-not-apply): Aider-AI/aider ran about three years that way; the cost came when its owner stopped.)

## 1. Do you have the problem, and is what you have the wrong thing?

The problem: you cannot say how far the product is from what you wanted, or the lists you have say something the product does not.

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| Write the five things you most want. Try each on a running copy of the integration branch (the one you release from). Does one fail with no open tracker item? | Your tracker tracks tasks, not wishes. | Sampling **[Proposed]**. Symptom **[Seen]**: Dicklesworthstone/beads_viewer's tracker read "541/541 beads closed, 0 open" while a check against the README found 39 gaps with no tracker item. |
| Take three rows your biggest checklist calls done. Check each against the running product. Does any fail? | The rows are ticks, not verdicts. | Sampling **[Proposed]**. Symptom **[Seen]**: FHFHockey-dev/fhfhockey.com had 5,104 of 5,177 boxes checked; an audit of about 627 risk-selected done rows verified about 59%. |
| For each wish, name what fails if the product stops meeting it. Do most have nothing? | Everything depends on someone remembering to look. | **[Proposed]** check. Lists that held were consumed by something that runs ([14, what the forms that held have in common](../guide/14-from-wishes-to-checklists.md#what-the-forms-that-held-have-in-common)). |
| Can you learn where the product stands without reading the list row by row? | It is too long to be status. | **[Proposed]** check. Symptom **[Seen]**: storytold/craft-libs' tracker had 5 of 239 boxes checked when paused; storytold/vectorcraft's 371 checklist rows all read `unknown`. |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A task list with a box per wish, ticked by the agents | The agent that did the work ticks it. **[Seen failing]**: FHFHockey's 5,177 rows ended "excellent bookkeeping and poor truth". | **[Inferred]** (the reverse of the failure; what held took status from the product or fresh agents): keep it as a work queue. Take status from a dated check by others (step 5) and checks that run (step 3). |
| A hand-kept status page with a cell per wish | Whoever did the work updates it, at arbitrary times. **[Seen failing]**: PIsberg/llm-fw's plan took 48 revisions in 16 days, then stopped while three releases shipped. Under parallel agents one shared status file becomes the conflict point: 1,373 of 5,385 conflicting pull requests in the storytold organisation touched `ROADMAP.md`. | **[Proposed]** Stamp it as a dated record. **[Seen]**: hand status lasted longer only where one driver wrote it at a fixed step on a single-owner project (lraulin/planner, wdcossey/Avonic), and none of those gave a verdict per wish against the running product. |
| A wish list a model drafted and no one ratified | **[Seen failing]**: jeffreyp/goread2 closed at least 11 of 23 model-filed UX ideas as won't-do or superseded; spec-kitty/spec-kitty held 17 promises "PROPOSED, NOT RATIFIED". Ratification alone is not enough (see "Where this advice is weak"). | **[Inferred]** (the reverse of the failure, plus what held): the owner approves each wish, and something that runs uses the list (steps 1, 4, 5). |
| A percent score, a green test count or an undated audit as status | It measures a proxy, or will be read as current. **[Seen failing]**: storytold/wordcraft's catalogue showed 97.7% against its own estimate of about 63%; jasperfordesq-ai/Project-NEXUS had "2,027 passing tests" while a member could not write a post. | **[Inferred]** (the chapter finds checks reliable on what is broken, weak on overall progress): report what is broken, with date and commit. If you keep a number, label it measured or estimated and keep the lower reading (**[Seen]**, storytold/vectorcraft, though its headline froze for weeks). |

### Which situation are you in?

- **Nothing written:** section 2. **Something exists and is the wrong thing** (rows above): section 3, then rebuild with section 2's choices.
- **Right kind of thing, gone stale or too long:** section 3, then 4. **It works:** section 4.

## 2. Set it up from nothing

### Step 1. Write the wishes, short and owned

Create one file at the repository root (call it `WISHES.md`). **[Inferred]** from marking practices seen in use: Escherbridge/fractalengine tags agent-taken defaults `[DEFAULTED]`, "never treated as settled until the user ratifies them" (the chapter reports no outcome); vectorcraft labels headline numbers measured or estimated (its headline froze for weeks). The template is **[Proposed]**.

```
# Wishes (approved by <owner> on <date>; only the owner edits this file)
W1. <what the product does or is, in the owner's words, one or two sentences>
    stated by: owner | agent default, not yet ratified
    claim:     fact | goal      measured | estimated
    check:     script <command> | run the product <steps> | owner looks
    out of scope: <what this wish does not cover>
W2. ...
```

Tell every agent, in the instruction file read at session start (**[Proposed]**; FHFHockey's rule that the code is "audited against the owner's goal, not the goal rewritten to match the code" is **[Seen]** once):

```
The wishes file is the owner's intent. Do not edit, reword or tick it.
If the product contradicts a wish, or a wish looks wrong, say so in your report and ask the
owner which side moves. Never change a wish to match the code.
```

Add a check that fails a change touching the wishes file without the owner's approval (**[Proposed]**). Concretely: require the owner's review on that path (a code-owners rule on a forge), or a check that fails when the change's file list includes `WISHES.md` and the owner has not approved. Do not copy a team-shaped gate onto a solo project: Hexalith/Hexalith.EventStore's readiness gate needed a second identity independent of the author, so it could never pass (**[Seen failing]**, found about two and a half months later; [playbook 17](17-alone-or-in-a-team.md)).

### Step 2. Which way to go when

| Your situation | Use | Backing |
|---|---|---|
| One person holds the intent and uses the product daily | No checklist. Write the wishes file before you hand off or step away. | **[Seen]** aider; aider's 168 open enhancement issues were the only list when its owner stopped. The handover advice is **[Inferred]**. |
| Large and long-lived, many agents in parallel, one owner or a team | Wishes file, shrink-only lists, a per-change verdict, a dated investigation at releases; no shared status file ([playbook 12](12-work-badly-sized-or-handed-out.md)). | **[Inferred]**: the chapter shows each piece working alone, and no combination working as a whole. |
| Much is already built and nothing is written | Section 3, steps 2 to 4: write the wishes from the owner's own description, then investigate. | **[Seen]** once: FHFHockey's November audit. Cost: 10 releases in four days and about 70 decisions from the owner, then an outage after the owner waived a check. The domain-scoped form was still in use in late November. |
| The wish is "be like X" and X can be run | A list generated from X; say what X does not cover. | **[Seen]** pmatos/jsse, storytold's generated parity lists, Avonic; hand-assessed parity decayed. "Say what X does not cover" is **[Inferred]**: the reference can cover only part of the wish (storytold/wordcraft's catalogue showed 97.7% against its own estimate of about 63%). |
| Wishes about feel or how a user gets through | The owner uses the product on a schedule. | No maintained checklist was seen; graphty-org/graphty-monorepo's owner found failures its simulated users missed. The schedule is **[Proposed]**. |
| Areas tracked as issues on a forge | One issue per area: what it must do, where it stands, what is in progress, what is open, dated. | **[Seen]** kenn-io/msgvault (24 roadmap issues from 2026-07-30), storytold/photocraft (from 2026-11-01). Costs: photocraft's status sits in 171 open issue bodies edited by one maintainer, with no roll-up, and its rules sit one link away in item issues; msgvault's #1215 went stale. Both cases are weeks to a few months old, and nothing measures whether one page helps an owner judge an area. |

### Step 3. Countable wishes: a shrink-only list

**[Seen]** (graphty's list went 103, 79, 58, 47, 21, 13 rows between 2026-11-06 and 2026-12-07; Runfusion/Fusion's went from 854 to 0 in two days). For each wish whose misfits a script can find, store the misfits in a file the build compares against. The count is the status. Mechanics: [playbook 07](07-a-fix-keeps-coming-back.md). The template is **[Proposed]**.

```
# <rule id>: <the wish, one sentence>   (shrink-only)
# The check fails if a row is added, a row no longer matches the code, or a row lacks a reason or issue.
<path or site> | reason: <why it is allowed for now> | issue: <tracker id>
```

Tell agents, in the instruction file and the check's failure message (**[Proposed]**; a label alone did not hold: Project-NEXUS's baseline, labelled "Shrink-only ceiling ... never hand-edit", rose eleven times on two days):

```
Never add a row to a shrink-only list to make a check pass. Fix the site, or ask the owner and
link the issue that approves the exception. Lower the list when you fix a site.
```

Costs: upkeep (youngbryan97/aura's ratchet and baseline commits ran at 12 to 41 a month). It decays when the check is made advisory (aqm857886159/Nomi: three documentation gates caused 28% of its red CI runs).

### Step 4. A verdict per wish on every change

**[Seen]** (no-mistakes and firstmate stamp every issue and pull request with a verdict per vision rule; sirix's pull request template asks for one, and 38 of 55 merged pull requests sampled after the rule carry it). Put this in the pull request or task template; the wording is **[Proposed]**.

```
## Wishes this change touches
<wish id> | fits / does not fit / not sure | evidence (test, command, output)
If none, write "none". If the change contradicts a wish, stop and ask the owner.
```

Add a check that fails when the section is missing: sirix has no required check and 17 of 55 sampled pull requests carry none (**[Inferred]**, the reverse of that failure). Limits: it filters incoming change and does not say where the product stands. It also costs upkeep: in no-mistakes each verdict is a long comment, redone on every restamp.

### Step 5. The dated investigation, and where the list lives

**[Seen]** ([14, the investigation](../guide/14-from-wishes-to-checklists.md#the-investigation-as-a-dated-event): one owner's four Dicklesworthstone repositories, counted as one source, ran it on a regular cadence for about three months; about 20 independent repositories ran it once or a few times; it found real gaps each time). The chapter infers it works when the audit ran the product, the auditors were not the builders, "unproven" was kept apart from "broken", and gaps went into the tracker with someone able to work them. Costs: each check was a multi-agent campaign, and the reports grew to 4,144 lines (beads_viewer) and 16,403 lines (mcp_agent_mail_rust). Run it at an event: a release, the end of a campaign, a return after a break (**[Proposed]**). Commit the brief next to the wishes file, because the Dicklesworthstone checks rely on a skill kept outside the repositories (**[Inferred]**). Date each verdict and name the commit. **[Inferred]** (the reverse of beads_viewer's plan, which had no compact current view outside its newest section): keep one report with a one-screen summary on top.

Put the list where the next worker already looks (**[Inferred]** from [14, snapshots read as current](../guide/14-from-wishes-to-checklists.md#snapshots-read-as-current): williamblair333/Uncle-J-s-Refinery's standards list is printed by a session-start hook, though its evidence check "proves only that a file exists"; erpvarsha-star/forge-os-trial's checklist, a separate file not wired into session start, is mentioned by no current control file). The wording below is **[Proposed]**. Add to the instruction file, and keep what is printed short:

```
At session start, read <wishes file> and the summary at the top of <latest check report>.
Report where the product stands only from that report or from <status command>, with its date.
Before closing a task, name the wish ids it serves, or write "none".
```

## 3. Repair what has already drifted

### Step 1. Stamp the stale lists, and carry their open items first

Put one line at the top of every checklist or plan the agents ticked: `Not maintained. Last checked <date> against <commit>. Do not infer completion from this page.` The wording is **[Proposed]**; the idea is **[Inferred]** from two cases that report no outcome for it: kenn-io/msgvault's rule "Do not infer completion or approval from a plan's existence or checkboxes", and FHFHockey's task list, frozen on 2026-10-19 after the audit. Before you stamp or archive, move each open item to the tracker or close it on purpose. **[Seen]**: exponential-im/exponential triaged 148 unclosed issues against the code and moved 53 ([14, one page per area, on moving to a new method](../guide/14-from-wishes-to-checklists.md#one-page-per-area-that-holds-rules-status-current-work-and-deferrals); [guide 03, carry the remainder](../guide/03-deferred-things-vanish.md#carry-the-remainder-when-a-container-closes); [playbook 03](03-deferred-things-vanish.md); [playbook 08](08-documents-drift-from-code.md) on stamping records).

### Step 2. Get the wishes owned

**[Proposed]** Read the existing statements of intent yourself (README promises, vision files, your own decisions) and decide which are really yours. Hand drafting to an agent only if you will approve each wish (**[Inferred]**: the chapter finds the evidence separates on ratification and use, not on who typed the first draft). Seen once, with no outcome yet: spec-kitty decided to rebuild its intent from the owner's own description of the system, not by aggregating its old objections, constraints and ADRs. The brief is **[Proposed]**:

```
Task: draft wishes for <product> from <README, vision files, owner decisions, issues the owner wrote>.
Read-only. Do not infer wishes from the code or tests, and do not turn objections or constraints
into wishes. Quote the owner's words and cite the source file for each.
Output: one entry per wish: id | the wish | source | conflicts with another source. Nothing you
write is a wish until the owner approves it.
```

### Step 3. Delegate the investigation

Give it to agents that did not build the product (**[Seen]**: Dicklesworthstone/asupersync used eleven read-only auditors in one run). One agent per area on a large product, and a second agent to repeat a sample, are **[Proposed]**. The vocabulary is adapted from beads_viewer's, with BROKEN standing for its STUB and WRONG_APPROACH (**[Proposed]**). Its rule "Fresh negative evidence overrides prior `Working` classifications" is **[Seen]**, as is asupersync's ban on closing a package by deleting a promise (the rule did not stop the score swinging, below).

```
Task: check <product> against <wishes file>. You did not build it. Read-only: edit nothing, fix
nothing. Do not delete or reword a wish, or turn a test into a text match.
Scope: wishes <ids or all>. Pin <integration branch> at <commit>. Build and run the product from it.
For each wish:
1. Run the product or the command in its "check" field. A document, a ticked box or an existing
   file is not evidence.
2. One verdict: WORKING | PARTIAL | UNPROVEN | BROKEN | REGRESSED | NOT_STARTED. UNPROVEN means
   nobody showed it either way; it is not a failure. Fresh failing evidence overrides an older WORKING.
3. Record the command, the date and the output. If you could not run it, write "not run".
Output: a summary at the top (counts per verdict, no percentage); a table: id | verdict | evidence |
what you did not check; then a gaps list of proposed tracker items, each with "wish served" and
"done when" (an observable check). Do not file them.
```

Read yourself: the summary, every row that is not WORKING with its evidence, the "not checked" column, and two WORKING rows you run yourself. Leave to the investigator: running the product, reading code, tallying. Verdicts swing (beads_viewer's count of working goals went from 41 of 43 to 4 of 43 in a week), so trust the report on what is broken, not on how far along the product is (**[Inferred]**).

### Step 4. Decide what the findings mean

Each bullet carries its own label.

- **[Proposed]** For each gap, decide which side moves (fix the product or amend the wish) and record who decided. Repositories go both ways: hatter6822/seLe4n forbids weakening a document to match "inferior code"; EmpiricaAI/empirica amended a principle to match shipped behaviour ([playbook 05](05-product-drifts-from-intent.md)).
- **[Proposed]** File only what you can work: asupersync filed 76 items from one check and 58 were still open later (seen failing). msgvault's newest roadmap says "These are rows, not queued PRs" (seen once, 2026-12-07, after 64 of 94 pre-filed pull requests closed unmerged). Budget your attention too: FHFHockey's owner answered about 70 decisions in four days, then waived a check.
- **[Inferred]** For each gap a script can find, write a shrink-only list (section 2, step 3), the form that held for countable wishes.
- Hand each gap out with the part of the product it belongs to ([playbook 11](11-which-part-does-this-belong-to.md)). **[Seen]** once: FHFHockey's fix lanes each listed the files they owned, and a script found no file owned by two lanes.

### Step 5. Retire the rotted artefacts

- **Agent-ticked whole-product checklist:** **[Proposed]**: keep it stamped as a historical record while it holds open items; delete it only when every finding is in the tracker or dropped on purpose. For comparison, zudolab/zudo-doc deleted a per-area audit set as "completed", and nothing replaced it as a standing page (seen once, no outcome reported).
- **Old check reports:** **[Inferred]**: keep the newest as current and archive older ones with a one-line pointer (the reverse of beads_viewer's 4,144-line plan, which had no compact current view).
- **Do not lose** (**[Proposed]**): the owner's numbered decisions and wishes (FHFHockey's decisions 1 to 152 were the contract), open gaps, and the commands that reproduce each verdict.

## 4. Keep it from coming back

- **Re-run the investigation at an event**, on the wishes the work touched. **[Proposed]**. No loop was seen working beyond about three months, so after that long decide whether you still run it.
- **Let the baseline move only down, in review.** **[Seen]** (graphty's list shrank over the month to 2026-12-07; Fusion's census stayed at 0 apart from a brief rise to 5). Watch for baselines raised in the same change as the feature (**[Seen failing]**, Project-NEXUS and aura).
- **Close the gap item when the fix lands.** **[Inferred]**, the reverse of a failure: in Dicklesworthstone/mcp_agent_mail_rust, three gap items fixed on 2026-12-07 were still open at HEAD. The fix names the gap id and closes it.
- **Count the cost and the misses.** **[Proposed]**: commits that only touch status files (llm-fw's plan took 48 revisions in 16 days, then stopped), changes with no verdict (sirix: 17 of 55 sampled), filed items still open long after a run (asupersync's plan is unchanged since 2026-09-28). Choose a threshold for each and write it down.
- **Keep the owner the only editor of the wishes.** **[Proposed]**: review the wishes file's history for other authors.
- **Keep machinery proportionate, and retire what you stop feeding.** **[Seen failing]**: Hexalith retired its machine-enforced Phase 4 seals on 2026-11-29, and aura's certified percentage has read 0.00% since 2026-10-25. Mechanise only what a script can count. **[Inferred]**: stamp or delete a list the day you stop updating it.

Signals the problem is returning (**[Inferred]** from the failures above): a list older than the last release; a headline number that moves without product change; UNPROVEN verdicts that do not fall; a check made advisory or a baseline that rises; agent-drafted wishes the owner has not read.

## Where this advice is weak

- **Nothing tests the idea directly.** No study tests it and no repository compares a project with and without it. Every "it worked" is a reader's judgement from history.
- **Short windows.** The longest recurring case ran about three months. seLe4n's conformance table, graphty's coverage map and sirix's vision layer all date from November 2026.
- **No whole-product hand checklist held.** Every form that held covers part of the question; the combination in section 2 is **[Inferred]**.
- **Are model audits reliable?** goread2's documentation audit closed in a week and left a permanent check; erpvarsha-star/forge-os-trial's cleanup pass of 2026-12-06 reported "no stale claims found" while still listing as open a defect fixed on 2026-11-21; one single-author case study found one audit caught 49.6% of known documentation drift. The chapter infers audits are more reliable on what is broken than on how far along the product is.
- **Model-drafted intent: harmful, or fine once ratified?** goread2, spec-kitty and Hexalith show harm from unratified drafts; no-mistakes, firstmate and sirix show agent-drafted visions, approved by the owner, in use on every change. TeFuirnever/Murmur's owner answered ten hypotheticals, yet no later commit cites its ratified vision. The chapter infers the evidence separates on ratification and use, not on who typed the first draft.
- **Which side moves.** A check shows that code and spec disagree, not which is wrong; repositories go both ways (section 3, step 4).
- **A single score or none?** Project-NEXUS concluded "No current percentage-complete score is justified"; storytold keeps labelled headline numbers with a lower-reading rule, though vectorcraft's headline froze for weeks.
- **Should status be stored at all?** msgvault forbids reading plans or checkboxes as status, and Smana/cloud-native-ref leaves its plans unchanged once their work merges, on purpose. planner and Avonic kept hand status that held; abdelrahmannasr/yadflow kept one about ten weeks, then replaced it with computed status.
- **Area pages.** No repository kept rules, status, current work and deferrals on one page per area inside its tree, and the two forge cases are weeks to months old. msgvault's roadmap #1002 listed "Work leases" and "Run history" as deferred and was closed with no open issue for either ([playbook 03](03-deferred-things-vanish.md)).
- **Thin spots.** What the owner reads is almost never recorded, almost every case is one owner with agents, and some live status sits in private boards.

## Related pages

- [02. I cannot tell what is done or where the project stands](02-cannot-tell-what-is-done.md): where status comes from.
- [03. Things I put off disappear, or pile up](03-deferred-things-vanish.md): where each gap goes.
- [04. Over months I lose the thread and it all feels like too much](04-losing-the-thread.md): a dated check as a way back after a break.
- [05. The product drifts from what I wanted](05-product-drifts-from-intent.md): drift episodes, which side moves.
- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md): how shrink-only lists work and fail.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): stamping records without stranding follow-ups.
- [11. I cannot tell which part a change belongs in](11-which-part-does-this-belong-to.md): placing a gap before handing it out.
- [12. Work is the wrong size, duplicated, or lost on the way in](12-work-badly-sized-or-handed-out.md): shared status files under parallel agents.
- [16. Packaged methods: should I adopt one, trim the one I have, or leave it?](16-packaged-methods-and-practice.md): what packaged methods prescribe.
- [17. Working alone or inside a team](17-alone-or-in-a-team.md): gates shaped for a team.
