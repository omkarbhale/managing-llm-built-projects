# Playbook: what to do about it

The [guide](../guide/README.md) says what happened in the studied repositories and what practitioners did, with evidence. This playbook is the practical side: what a reader in each situation should do. It has one page for each problem chapter from 02 to 17. It is written for someone who steers coding agents on a large, long-lived project, alone or in a small team, and who may be starting from nothing, from something that exists but tracks the wrong thing, from something that has drifted, or from something that works and must stay that way.

The guide itself recommends nothing. This part does, and says on every action how well the evidence backs it.

## How to read the labels

Every recommended action carries one of these labels.

- **[Seen]**: the studied repositories show this practice working, and the page cites the chapter section and names the repositories. It means the practice held in the cases named, for the window the page gives (usually weeks to a few months). It does not mean it will work for you.
- **[Seen failing]**: the chapter reports this practice failing, rotting or being dropped. These appear as warnings and in the "is what you have the wrong thing" tables.
- **[Inferred]**: suggested by the evidence but not observed as such: a combination of things that were seen, a seen practice placed somewhere the studied repositories did not use it, the reverse of an observed failure, or a conclusion the chapter itself marks as inferred. The page says what it rests on.
- **[Proposed]**: the playbook's own suggestion, with no evidence in the guide. Templates, checklists and briefs written for this playbook fall here unless a chapter shows the same thing. Treat a proposal as a hypothesis to try and check, not as a finding.

Three limits apply to every page. Most of the practices behind a [Seen] label are weeks or months old. Most come from one owner steering agents, so "several owners" in a page counts owners, not repositories, as the guide does. And no repository or study compares outcomes with and without a practice. Where practitioners disagree, or a practice failed, the page says so in "Where this advice is weak". The limits of the whole body of evidence are in [chapter 18](../guide/18-limits-of-this-guide.md).

## How each page is built

Every problem page has the same four parts, so you can jump to the one you need.

1. **Do you have the problem, and is what you have the wrong thing?** Checks you can run in an hour, and a table of common things that exist but track the wrong thing.
2. **Set it up from nothing.** Files and records to create (short templates), what to tell an agent and where that instruction must live so it is read when it matters, and a table of which way to go by project shape.
3. **Repair what has already drifted.** Ordered steps for an existing project, including an investigation to hand to a separate agent, with a brief you can paste.
4. **Keep it from coming back.** The routine events, limits and signals that stop it recurring.

Then "Where this advice is weak" and "Related pages".

## Where to start

### Which situation are you in?

| You have | Do this | Where on each page |
|---|---|---|
| Nothing yet, and the project is young | Read the short version, then set up only what the page's "which way to go" table says fits your project. On a small project that is often very little. | Section 2 |
| Something that exists, but you suspect it tracks the wrong thing (a status that is never right, a rules file nobody follows) | Run the checks, then compare what you have with the "wrong thing" table. Replace the source, not the text. | Sections 1, then 3 |
| Something that worked and has drifted or rotted | Measure how bad it is before touching it, using the investigation brief. Then repair, then add the thing that stops it recurring. | Sections 3, then 4 |
| Something that works | Read "keep it from coming back" and "where this advice is weak", so you know what to watch. | Section 4 |

### From a symptom

Find what you notice, run the first move, then read section 1 of that page to find out whether you really have the problem. The first moves are summaries; the page says what backs each one.

| What you notice | A first move | Page |
|---|---|---|
| "The plan says done, but it is not in main." "Every page gives a different number." "All the tasks are closed, and it still does not work." | Pick five items your status calls done and check each on the branch you release from. Then write down what "done" means and where it is recorded. | [02](02-cannot-tell-what-is-done.md) |
| "I wrote 'follow-up' in the PR, and it never happened." "The backlog has two thousand items and I never look at it." | Give each deferral an item in one tracker, linked from where it was written. Clear a pile only with a reason and a target for each item. | [03](03-deferred-things-vanish.md) |
| "I came back after two weeks and could not tell where we were." "There are forty questions waiting for me." "The machinery to manage the agents is now the main work." | Compute one starting point for every return. Keep one queue of what only you can decide. Cap what your own agents and bots file. | [04](04-losing-the-thread.md) |
| "It built something, but not what I meant." "I cannot say how far the product is from what I wanted." | Put your own words, verbatim, at the top of each task. Have agents that did not build it check the product against your wishes at a named commit. | [05](05-product-drifts-from-intent.md), then [14](14-from-wishes-to-checklists.md) |
| "We decided this already." "The agent ignored a rule." "The agent undid a choice I made on purpose." | Work out which case you are in (never saw it, a stale copy won, nobody ratified it). Put the reason next to the code it governs. | [06](06-decisions-do-not-stick.md) |
| "I fixed this last week." "The same bug turned up in the next screen." "The test was green with the bug still there." | Treat "fixed" as a claim until a test that fails on the old code passes on the new. Put the bug back once and watch the test go red. | [07](07-a-fix-keeps-coming-back.md) |
| "The architecture page describes last spring." | Take counts, versions and paths out of prose and name the thing that owns each. Say which source wins. | [08](08-documents-drift-from-code.md) |
| "Every task leaves a new markdown file behind." "To see where one area stands I have to open five documents." | Find what produces the files before you purge any. | [09](09-a-new-file-for-everything.md) |
| "CLAUDE.md is thousands of lines." "I am afraid to delete a rule because I do not know why it is there." | Set a byte limit that a test enforces, then cut by moving, with a second reader checking nothing was lost. | [10](10-instructions-keep-growing.md) |
| "The agent fixed it where the error showed, not where it came from." "One screen's choice ended up inside the shared part." | Turn the dependency rule between layers into a check. Name the owning layer in the pull request before code is written. | [11](11-which-part-does-this-belong-to.md) |
| "One pull request is too big to review." "Two agents did the same work." "GitHub says it merged, but it is not in main." "Every PR conflicts on the same file." | Put a machine-enforced bound on a unit of work. After every merge, check the change is on the integration branch. Take the file every change edits out of parallel changes. | [12](12-work-badly-sized-or-handed-out.md) |
| "I cannot review all of these PRs." "The agent made the gate green by changing the gate." | Make every check able to fail and able to say it did not run. Keep the worker away from the gate. Decide which changes a human reads. | [13](13-cannot-read-everything.md) |
| "Nobody uses the process any more, but its files are still there." | Retire it in one change: remove the machinery, strike the lines that tell agents to follow it, leave a dated record. | [15](15-tried-and-dropped.md) |
| "We tried a spec kit for a month and stopped." "Should we adopt this method?" | Name the problem the method must solve and what you will see if it does. Adopt as a trial with a written exit. | [16](16-packaged-methods-and-practice.md) |
| "The process needs a second approver, and there is only me." "A second person (or outside contributors) just arrived." | Ask who here today could satisfy a control before adopting it. Move every rule that must bind another person's agent into committed text. | [17](17-alone-or-in-a-team.md) |

### If several things are wrong at once

**[Proposed]**: no evidence in the guide orders the problems, and the problems share causes ([chapter 01](../guide/01-underlying-ideas.md)). This order follows one idea the guide does support, that the owner's attention is the budget (I8): stop what is arriving before you repair what has piled up.

1. If you cannot keep up with what arrives, start with [04](04-losing-the-thread.md) and [13](13-cannot-read-everything.md).
2. Find out where you stand: [02](02-cannot-tell-what-is-done.md), [03](03-deferred-things-vanish.md), and for the whole product [14](14-from-wishes-to-checklists.md).
3. Write down what you want and what you decided, where agents read it: [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [10](10-instructions-keep-growing.md).
4. Stop the repeats and the misplaced changes: [07](07-a-fix-keeps-coming-back.md), [11](11-which-part-does-this-belong-to.md), [12](12-work-badly-sized-or-handed-out.md).
5. Tidy the written material: [08](08-documents-drift-from-code.md), [09](09-a-new-file-for-everything.md).
6. When you are about to adopt, drop or share a practice: [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md), [17](17-alone-or-in-a-team.md).

Do one problem at a time and run what you set up for a few weeks before starting the next. **[Inferred]**: the guide reports that broad machinery added in advance tended to be dropped, that adopters of packaged methods mostly stopped within days to a few months, and that in one repository (graphty-org/graphty-monorepo) the oversight machinery was itself the main maintenance load ([15](../guide/15-tried-and-dropped.md#what-arrived-late-after-pain), [16](../guide/16-packaged-methods-and-practice.md#what-this-chapter-covers), [04](../guide/04-losing-the-thread.md#quiet-by-default-push-only-changes-and-decisions)).

## Habits that recur across the pages

The pages differ in detail and keep returning to the same six habits. Each follows one of the guide's recurring ideas ([chapter 01](../guide/01-underlying-ideas.md)), with its limits.

1. **Prefer something that runs and can fail to a page someone must remember to update.** **[Seen]** (ideas I1 and I3, several owners). A check protects what it names and nothing beside it, and checks cost attention to build and repair.
2. **Treat the worker's "done" as a claim.** **[Seen]** (idea I2). Ask for evidence the worker could not have written, and hand audits to an agent that did not do the work. The most independent checker, you, is also the scarcest.
3. **Put each instruction where it is read at the moment it matters.** **[Seen]** (idea I4). Reading is not obeying: one repository's audit found a mandatory session step "obeyed 2/30". See the table below.
4. **Give every file you create a reason, an event that keeps it current, and a retirement trigger.** **[Inferred]** (ideas I6, I7 and I11: what only grows regrows after a one-off cut; files outlive the attention that fed them and keep asserting old state).
5. **Keep records apart from current statements, and date both.** **[Seen]** (idea I5). A record read as current misleads, and every extra copy of a fact disagrees later.
6. **Mark what you decided apart from what an agent assumed.** **[Seen]** (idea I10). The cost is a longer queue for you ([06](06-decisions-do-not-stick.md)).

### Where an instruction must live

An instruction that sits in the wrong place is not read when it is needed. This table collects the placements the pages use. **[Seen]** for the principle (idea I4); each page says what backs the particular placement.

| The agent needs it when | Put it in | Pages |
|---|---|---|
| Every session starts | The always-loaded instruction file, kept short, so the rule is not lost among others | [10](10-instructions-keep-growing.md), [04](04-losing-the-thread.md) |
| It works in one area | A per-directory instruction file or an on-demand skill. Expect it to be opened less often than text loaded every time. | [10](10-instructions-keep-growing.md) |
| It creates, closes or reviews a unit of work | The task, plan or pull-request template, with fields the agent must fill | [02](02-cannot-tell-what-is-done.md), [03](03-deferred-things-vanish.md), [05](05-product-drifts-from-intent.md), [12](12-work-badly-sized-or-handed-out.md) |
| It might break a rule whether or not it remembers | A check, hook or test that fails the change | [07](07-a-fix-keeps-coming-back.md), [08](08-documents-drift-from-code.md), [11](11-which-part-does-this-belong-to.md), [13](13-cannot-read-everything.md) |
| It is about to undo a choice | The reason beside the code or setting, with the decision's id | [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md) |
| It is someone else's agent | Committed text that agent loads, not your private notes | [17](17-alone-or-in-a-team.md) |

### How to hand an investigation to a separate agent

Most pages ask you to measure a problem before repairing it, by handing a fixed question to an agent that did not do the work. The shape is the same every time; each page's section 3 has the version for its problem.

```
Task: investigate <one subject: an intent, a decision, an area, a status list> in <repository>
at <commit or branch>. Read-only: do not edit, fix, close or file anything.
Read: <named files, queries or directories>. Do not use as evidence: <the summary or report
that already claims the answer>.
For each <item>: assign one of <the classes you defined>, with evidence you ran yourself
(command, date, output). If you could not check it, write "not checked".
Output: one table in <path>, one row per item, then a count per class. No recommendations.
Limit: <number of items or files>. If the scope is bigger than that, stop and say so.
```

- **One investigation per subject** (per intent, per decision, per area) keeps each brief small and each output checkable. **[Inferred]**: the guide shows read-only auditors split by area on large projects (eleven in one repository, [02](../guide/02-cannot-tell-what-is-done.md#periodic-independent-audits)) and dated whole-product investigations ([14](../guide/14-from-wishes-to-checklists.md#the-investigation-as-a-dated-event)), but not the split by intent or decision as such.
- **Do not let the builder audit its own work.** **[Seen]** (idea I2).
- **Read the mismatches yourself.** An audit is a snapshot, verdicts can swing between runs, and an audit nobody acts on changes nothing ([02](../guide/02-cannot-tell-what-is-done.md#periodic-independent-audits), [14](../guide/14-from-wishes-to-checklists.md#the-investigation-as-a-dated-event)). Name who acts on the findings before you launch it.
- **Date the output and name the commit.** **[Proposed]**, so that the result can be told from a later state of the project.

## Contents

- [02. I cannot tell what is done or where the project stands](02-cannot-tell-what-is-done.md)
- [03. Things I put off disappear, or pile up](03-deferred-things-vanish.md)
- [04. Over months I lose the thread and it all feels like too much](04-losing-the-thread.md)
- [05. The product drifts from what I wanted](05-product-drifts-from-intent.md)
- [06. Decisions I made do not stick](06-decisions-do-not-stick.md)
- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md)
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md)
- [09. There is a new document for everything](09-a-new-file-for-everything.md)
- [10. The instruction file keeps growing](10-instructions-keep-growing.md)
- [11. I cannot tell which part a change belongs in](11-which-part-does-this-belong-to.md)
- [12. Work is the wrong size, duplicated, or lost on the way in](12-work-badly-sized-or-handed-out.md)
- [13. I cannot read everything the agents produce, so what can I trust?](13-cannot-read-everything.md)
- [14. Testing an idea: write the wishes, check the product against each, keep a checklist](14-from-wishes-to-checklists.md)
- [15. What people tried and dropped](15-tried-and-dropped.md)
- [16. Packaged methods and what repositories actually do](16-packaged-methods-and-practice.md)
- [17. Working alone or inside a team](17-alone-or-in-a-team.md)
