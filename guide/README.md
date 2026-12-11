# A field guide to steering model workers on large projects

This guide is for people who direct coding agents on a large software project that is meant to last. It is organised by problem. Each chapter starts from something going wrong that the owner can see, explains why it tends to happen, and reports what people in real repositories did about it, what that cost, and whether it lasted.

## What this guide is and is not

It is a reference, read by problem, plus a chapter of ideas that recur across the problems, which opens with a one-page short version ([01](01-underlying-ideas.md)). It is meant as a human skill: ways of noticing trouble and weighing trade-offs that a person can use alone, or inside a team's existing tracker, pull requests, CI and review, without adopting anything new.

It is not a method, an orchestrator or a tool recommendation. No chapter says which practice is best. Tools and packaged methods appear only as examples of an idea, with the kind of project they suited and where they did not. Where evidence is thin or repositories disagree, the chapter says so. The guide reports what people did and what happened over weeks and months. It cannot say how common a practice is outside the repositories studied, whether it causes success, or what happens over years ([18](18-limits-of-this-guide.md)). What to do about each problem is in a separate part, the [playbook](../playbook/README.md), which labels every action by how well this guide's evidence backs it; this guide itself recommends nothing.

## Who it is for

Someone who steers model workers (coding agents run in a harness such as Claude Code or Codex) on a large, long-lived project, as the only human or as one of a few people in a team. The guide assumes the reader knows what an agent, a commit, a pull request and a test are, and nothing about which harness, tracker or method they use. "Owner" always means the person who decides what the project is for and has the final word. Other terms are defined at first use in each chapter.

## How to use it

There are two ways in.

- **From a symptom.** The table below lists things people notice or hear themselves say, and points to the chapter and section that deal with each. Every problem chapter opens with a longer "How to recognise it" section, which helps tell that problem from its neighbours.
- **Front to back.** Chapter 01 opens with the short version: eleven recurring ideas in one line each, and the questions they suggest. The rest of that chapter gives each idea's evidence and limits, and the tensions between them. Parts 1 to 4 take the problems one at a time. Part 5 looks across the problems and ends with the limits. Every chapter from 02 on opens with an "In brief" of seven to nine lines that link into the chapter; read in order, the short version of 01 and the seventeen briefs come to about 4,500 words.

To act on a problem rather than read about it, use the [playbook](../playbook/README.md): one page for each problem chapter from 02 to 17, with checks, templates and briefs, and an entry page that picks a starting page from symptoms.

In each problem chapter, "What people do about it" has one section per family of practices. A family is an idea, not a tool, usually shown in two to four repositories with what it cost and whether it lasted. Each case is told in full in one chapter and linked from the others.

## Symptom index

| What you notice | Where to go |
|---|---|
| "The plan says done, but it is not in main." | [02](02-cannot-tell-what-is-done.md), why it happens; [13](13-cannot-read-everything.md), reports treated as claims |
| "Half the boxes are unticked, though I know we shipped it." | [02](02-cannot-tell-what-is-done.md), the hand-written status page and plan checkboxes |
| "Nobody knows if the tracker is right." | [02](02-cannot-tell-what-is-done.md), tracker status fields read as the worker's claim; [03](03-deferred-things-vanish.md), sweeps and reconciling lists against the code |
| "Every page gives a different number." | [02](02-cannot-tell-what-is-done.md), how to recognise it; [08](08-documents-drift-from-code.md), copies reduced to one source |
| "All the tasks are closed, and it still does not work." | [14](14-from-wishes-to-checklists.md), the investigation as a dated event; [02](02-cannot-tell-what-is-done.md), levels of done |
| "The test suite is at 100%, and users still hit walls." | [02](02-cannot-tell-what-is-done.md), meters against an outside reference; [05](05-product-drifts-from-intent.md), behave like X |
| "I wrote 'follow-up' in the PR, and it never happened." | [03](03-deferred-things-vanish.md), leftovers named and moved to where work is picked up |
| "We did most of a big job and left the rest for later. Now nobody knows what the rest was." | [03](03-deferred-things-vanish.md), carrying the remainder when a container closes; naming the leftovers and moving each one to where work is picked up |
| "I noted why I put something off, but nothing brings it back when the time comes." | [03](03-deferred-things-vanish.md), a way back: a date, trigger or condition, checked by something that runs |
| "The agent said it was finished, but it had quietly put part of it off." | [03](03-deferred-things-vanish.md), how to recognise it |
| "The task list is so long it tells me nothing about where we stand." | [14](14-from-wishes-to-checklists.md), lists too long to use; [02](02-cannot-tell-what-is-done.md), levels of done; [03](03-deferred-things-vanish.md), keeping deferrals out |
| "The backlog has two thousand items and I never look at it." | [03](03-deferred-things-vanish.md), sweeps and bulk closes; [04](04-losing-the-thread.md), throttling at the source |
| "I came back after two weeks and could not tell where we were." | [04](04-losing-the-thread.md), a fixed starting point |
| "There are forty questions waiting for me." | [04](04-losing-the-thread.md), one decision queue; [06](06-decisions-do-not-stick.md), owner rulings apart from agent defaults |
| "The machinery to manage the agents is now the main work." | [04](04-losing-the-thread.md), the owner's attention as the budget; [15](15-tried-and-dropped.md) |
| "It built something, but not what I meant." | [05](05-product-drifts-from-intent.md), the owner's words kept verbatim |
| "I cannot say how far the product is from what I actually wanted." | [14](14-from-wishes-to-checklists.md), the whole chapter; [05](05-product-drifts-from-intent.md), standing intent checked per change |
| "Our picture of where things stand came from reading the older plans and notes, not from checking the product." | [14](14-from-wishes-to-checklists.md), status read from older documents rather than the product; [02](02-cannot-tell-what-is-done.md), the hand-written "where it stands" page, or plan checkboxes |
| "A model wrote down my rules from what I had said, and I am not sure they are mine." | [05](05-product-drifts-from-intent.md), intent drafted from history, then ratified by the owner; [14](14-from-wishes-to-checklists.md), intent drafted by a model and never ratified; [06](06-decisions-do-not-stick.md), owner rulings marked apart from agent defaults |
| "We decided this already." | [06](06-decisions-do-not-stick.md), records on the reading path |
| "The agent ignored a rule." | [06](06-decisions-do-not-stick.md), enforcing the decision with a check; [10](10-instructions-keep-growing.md), prose rules replaced by checks |
| "The agent undid a choice I made on purpose." | [06](06-decisions-do-not-stick.md), the reason at the point of use; [07](07-a-fix-keeps-coming-back.md), the reason next to the fix |
| "I cannot tell which choices I made and which the agent made." | [06](06-decisions-do-not-stick.md), owner rulings apart from agent defaults; [01](01-underlying-ideas.md), idea I10 |
| "I fixed this last week." | [07](07-a-fix-keeps-coming-back.md), a test per fix; repeats counted |
| "We fixed it in one place, and the same bug turned up in the next screen." | [07](07-a-fix-keeps-coming-back.md), the class fixed at one place; repeats counted, with escalation from instance to class |
| "Part of the fix landed, and a week later the whole problem was back." | [07](07-a-fix-keeps-coming-back.md), why it happens, mechanisms 1 and 2 (siblings left open; the fix in the wrong place); the class fixed at one place; repeats counted, including counts by concept rather than by file; [11](11-which-part-does-this-belong-to.md), the owning layer named on each unit of work. If the landed fix itself went missing: [07](07-a-fix-keeps-coming-back.md), guards against fixes lost in copies, merges and ports. If the agent cut scope and reported the work as done: [03](03-deferred-things-vanish.md), why it happens, mechanism 5 (agents defer in order to finish); carry the remainder when a container closes; [02](02-cannot-tell-what-is-done.md), levels of done, and evidence to close |
| "I cannot tell which layer a fix landed in." | [11](11-which-part-does-this-belong-to.md), the owning layer named on each unit of work; localising along the pipeline, and checking the changed place is live; [07](07-a-fix-keeps-coming-back.md), root cause and the step that missed it |
| "The test was green with the bug still there." | [07](07-a-fix-keeps-coming-back.md), proving the net can fail; [13](13-cannot-read-everything.md), green means it ran |
| "The architecture page describes last spring." | [08](08-documents-drift-from-code.md), dated records apart from current documents |
| "We changed how the documents are laid out and kept the old plans as records. I am not sure their open items came along." | [14](14-from-wishes-to-checklists.md), one page per area, the paragraph on moving to area pages as a change of method; [03](03-deferred-things-vanish.md), carry the remainder when a container closes; [08](08-documents-drift-from-code.md), dated records apart from current documents, where declaring records historical strands their follow-ups |
| "Every task leaves a new markdown file behind." | [09](09-a-new-file-for-everything.md), why it happens; working files retired at a routine event |
| "Our one-page index of the documents has fallen behind, or nobody opens it." | [09](09-a-new-file-for-everything.md), one entry point, checked mechanically, or none; [02](02-cannot-tell-what-is-done.md), one entry point that says where things stand |
| "To see where one area stands I have to open five different documents." | [09](09-a-new-file-for-everything.md), one page per area, holding several kinds together; [14](14-from-wishes-to-checklists.md), one page per area that holds rules, status, current work and deferrals |
| "I cannot say what is being worked on right now." | [09](09-a-new-file-for-everything.md), a short hand-kept list of what is being worked on now; [14](14-from-wishes-to-checklists.md), the hand-kept "being worked on now" list, under one page per area; [12](12-work-badly-sized-or-handed-out.md), claims and a check for work in flight |
| "CLAUDE.md is thousands of lines." | [10](10-instructions-keep-growing.md), how to recognise it; size ceilings |
| "I am afraid to delete a rule because I do not know why it is there." | [10](10-instructions-keep-growing.md), a reason and retirement trigger per rule |
| "The agent fixed it where the error showed, not where it came from." | [11](11-which-part-does-this-belong-to.md), localising along the pipeline |
| "A bug is reported and I cannot tell which layer or part it lives in." | [11](11-which-part-does-this-belong-to.md), triage questions; localising along the pipeline; written maps; in a product built from reusable blocks, blocks, assembled flows and chosen settings kept apart |
| "One screen's or one flow's choice ended up inside the shared part, and everything else changed with it." | [11](11-which-part-does-this-belong-to.md), blocks, assembled flows and chosen settings kept apart, including settings kept in one visible place; a generic core with particulars at the edge |
| "Particular outside systems keep creeping into what should stay generic." | [11](11-which-part-does-this-belong-to.md), a generic core with particulars at the edge |
| "One pull request is too big for anyone to review." | [12](12-work-badly-sized-or-handed-out.md), a size cap a machine enforces; size calibrated from outcomes, in both directions |
| "The units are so small that the bookkeeping is the work." | [12](12-work-badly-sized-or-handed-out.md), size calibrated from outcomes, in both directions |
| "GitHub says it merged, but the change is not in main." | [12](12-work-badly-sized-or-handed-out.md), landing serialised and verified, with one integrator; [07](07-a-fix-keeps-coming-back.md), guards against fixes lost in copies, merges and ports |
| "Work sits on branches that never land." | [12](12-work-badly-sized-or-handed-out.md), how to recognise it; landing serialised and verified, with one integrator; [15](15-tried-and-dropped.md), six landing systems in five weeks |
| "Every PR conflicts on the same file." | [12](12-work-badly-sized-or-handed-out.md), shared files out of parallel changes |
| "Two agents did the same work." | [12](12-work-badly-sized-or-handed-out.md), claims and a check for work in flight |
| "I cannot review all of these PRs." | [13](13-cannot-read-everything.md), attention routed by class of change |
| "The agent made the gate green by changing the gate." | [13](13-cannot-read-everything.md), protecting the gate from the worker |
| "Nobody uses the process any more, but its files are still there." | [15](15-tried-and-dropped.md); [01](01-underlying-ideas.md), idea I11 |
| "We tried a spec kit for a month and stopped." | [16](16-packaged-methods-and-practice.md); [15](15-tried-and-dropped.md) |
| "The process needs a second approver, and there is only me." | [17](17-alone-or-in-a-team.md), team-shaped controls |
| "These problems feel connected, and I keep fixing them one at a time." | [01](01-underlying-ideas.md) |
| "How much of this applies to my kind of project?" | [18](18-limits-of-this-guide.md) |

Sections are named in words; a chapter's heading may differ slightly.

## Contents

### Start here

- [Playbook](../playbook/README.md): what to do about each problem, and where to start in an existing messy project.
- [01. Ideas that recur](01-underlying-ideas.md): the short version first (eleven observations and the questions they suggest), then each one's evidence and limits.

### Part 1. Knowing where things stand

- [02. I cannot tell what is done or where the project stands](02-cannot-tell-what-is-done.md): status pages, trackers and meters, and which stayed true.
- [03. Things I put off disappear, or pile up](03-deferred-things-vanish.md): deferred work that vanishes or accumulates.
- [04. Over months I lose the thread and it all feels like too much](04-losing-the-thread.md): the owner's attention as the limit.

### Part 2. Keeping intent and decisions

- [05. The product drifts from what I wanted](05-product-drifts-from-intent.md): the product moving away from the owner's intent.
- [06. Decisions I made do not stick](06-decisions-do-not-stick.md): where decisions live, and why agents undo them.
- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md): fixes that return, and what kept them fixed.

### Part 3. Keeping the written material honest

- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): which claims drift first, and what kept documents true.
- [09. There is a new document for everything](09-a-new-file-for-everything.md): where the files come from, and where they go; then two layouts that cut across kinds of document, one page per area of the product and a short list of what is being worked on now.
- [10. The instruction file keeps growing](10-instructions-keep-growing.md): why agent instructions grow, and cuts and ceilings.

### Part 4. Handing out and checking work

- [11. I cannot tell which part a change belongs in](11-which-part-does-this-belong-to.md): fixes in the wrong place, maps and layer rules.
- [12. Work is the wrong size, duplicated, or lost on the way in](12-work-badly-sized-or-handed-out.md): sizing, claims on work, and parallel agents.
- [13. I cannot read everything the agents produce, so what can I trust?](13-cannot-read-everything.md): what replaces reading the diffs, and how it fails.

### Part 5. Across the problems

- [14. Testing an idea: write the wishes, check the product against each, keep a checklist](14-from-wishes-to-checklists.md): one proposed approach set against the evidence, and what the test found. Writing the wishes down, short and in the owner's words or ratified, held up. The investigation worked as a dated event, not as a standing document. In the repositories studied, a checklist kept by hand for the whole product stayed true for one campaign at most; the two hand-kept forms that held longer were each written by one driver at a fixed step.[^1] What held was narrower: lists a script can count, whose count is the status; a verdict per change or per unit of work; and status computed from records.[^2] Each covers part of the question "where does the product stand against what I wanted"; none covers all of it. The chapter also sets out one page per area holding rules, status, current work and deferrals, and a hand-kept list of what is being worked on now, with what held of each.
- [15. What people tried and dropped](15-tried-and-dropped.md): abandoned practices, and what they left behind.
- [16. Packaged methods and what repositories actually do](16-packaged-methods-and-practice.md): 23 published methods, and what adopters kept.
- [17. Working alone or inside a team](17-alone-or-in-a-team.md): what changes with a second person.
- [18. What this guide cannot tell you](18-limits-of-this-guide.md): the sample, the measurements and the thinnest points.

## The evidence behind it

The guide rests on 77 repository evidence files, 23 packaged-method files and one file of published studies, all under [../evidence/](../evidence/). The 77 repository files cover 76 public repositories plus a survey of one company organisation, [storytold](../evidence/storytold-org-survey.md), which serves as the team contrast. Repositories were chosen by the criteria in [../selection.md](../selection.md): large, long-lived, mostly model-written, run by one person or a tiny team, and with something that manages the work (instruction files, plans, trackers, gates), with a few stated exceptions studied on purpose. They were found through five scouting passes (people who write about running such projects; GitHub searches for agent commit trailers, the `Co-Authored-By:` style lines a harness adds to a commit message, and for management files; adopters of packaged methods; repositories that changed course; and ambitious builds), plus a second round of leads named by the first readers. About 250 repositories and sources were considered, and `selection.md` gives the reason for each. Each evidence file was written by a reader who measured the repository again from a clone; where it and `selection.md` disagree, the evidence file wins. The 37 studies in [../evidence/literature.md](../evidence/literature.md) were each checked against their arXiv page: 26 against the full text, in whole or by targeted search, and 11 from the abstract only. Everything was studied on 2026-12-09. [../comparison.md](../comparison.md) lists, problem by problem, which repository did what, whether the practice was kept, changed or dropped, and where to check it.

## How to read a citation

- **Footnotes.** A claim about a repository carries a footnote. The note, under "Notes" at the end of the chapter, gives a file path with the commit it was read at, a short commit sha, or the full URL of an issue or pull request. Citations are copied from the evidence files. Paths and commits can be opened with `git show` in a clone.
- **Evidence files.** Each note links to the repository's file under `../evidence/`, or a method file under `../evidence/methods/`. That file says how each number was measured, quotes what it relies on, and lists what its reader could not settle.
- **Numbers and dates.** Numbers keep their unit, and a date where they change. Most practices were weeks to a few months old, so a chapter that says a practice "held" gives the window.
- **"Inferred".** A conclusion drawn by an evidence reader or chapter writer that the repository does not state or measure. It is always marked.
- **Owners' statements.** Reported as the owner's, with whether the repository backs them.
- **Studies.** Cited by title and arXiv identifier, only from `../evidence/literature.md`. A study read only from its abstract is labelled "abstract only, not checked" and appears only where a chapter sets out a disagreement.

## Counting independent sources

Several studied repositories share an owner, so when a chapter says "people tend to", it counts owners, not repositories. Four groups each count as one source:

- the four Dicklesworthstone repositories;
- gastownhall/gastown and gastownhall/beads;
- kunchenguid/firstmate and kunchenguid/no-mistakes, with the tasks-axi, Vision and Backpass methods by the same author;
- the 15 storytold repositories and the survey of that organisation.

That leaves 57 distinct owners among the 76 repositories. Treating each owner as independent is an inference: different owners can still share people or copy one another. A general statement needs repositories from at least two independent owners, named in the text or the notes. A practice seen in one repository, or only inside one group, is reported as that repository's experience and does not become a rule. Where a method's author also owns a studied repository, chapters say so, because a method in its author's hands may not behave the same for other adopters ([16](16-packaged-methods-and-practice.md)).

## Notes

[^1]: Two examples of a hand-kept checklist kept up for one campaign only, from independent owners: PIsberg/llm-fw, `docs/plans/PLAN-1.0.md`, created `7b6431f0` (2026-10-24), last updated `ea14131b` (2026-11-09), 48 revisions, then left stale while work went on; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md). Smana/cloud-native-ref, `docs/superpowers/specs/2026-08-18-gcp-support-design.md`:210-221, a status table kept for about eight days, last status edit `c09bab75b` (2026-08-26), and not repeated in later programme designs; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md). The two hand-kept forms that held longer: lraulin/planner, `agent-os/product/roadmap.md`, edited at each spec freeze; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md). wdcossey/Avonic, `Status: done` lines (PROCESS.md l.168-170), written only at a documented step; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md). Chapter [14](14-from-wishes-to-checklists.md) gives the other cases.
[^2]: Two examples of a count that is the status, from independent owners: graphty-org/graphty-monorepo, `tools/check-special-layers.mjs` and `graphty/special-layers-baseline.json`: 103 rows when it reached main at `e44fdb805b` (2026-11-06), 79 later that day at `f25fc77945`, 13 at `c41b41468c` (2026-12-07); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md). Runfusion/Fusion, `scripts/lib/lifecycle-column-census-baseline.json`: 854 at `8e211d187` (2026-07-29), 0 at `0bdc9bf4f` (2026-07-31), and 0 at the commit studied after one brief rise to 5 at `a8912ac1c` (2026-08-30); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md). Chapter [14](14-from-wishes-to-checklists.md), "How the idea reads after the evidence", sets out the full reading and its limits.
