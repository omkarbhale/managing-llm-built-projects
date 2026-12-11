# Playbook 02. I cannot tell what is done or where the project stands

Evidence and cases: [guide chapter 02](../guide/02-cannot-tell-what-is-done.md). This page is the practical side: how to tell whether you have the problem, how to set status up, how to repair what has rotted, and how to keep it honest. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Decide which questions your status must answer, then give each question one source that something already running keeps true. **[Inferred]** from two seen facts: status typed afterwards decayed in almost every repository studied ([02, why it happens](../guide/02-cannot-tell-what-is-done.md#why-it-happens)), while measured or derived status held in several cases, only as well as its checker ([02, generated views](../guide/02-cannot-tell-what-is-done.md#a-view-generated-from-records-refused-when-stale)).
- Treat a "done" written by the worker that did the work as a claim. Close an item on evidence the worker could not have written. **[Seen]** in several owners ([02, levels of done](../guide/02-cannot-tell-what-is-done.md#levels-of-done-and-evidence-to-close)); the rule slipped within months in one of them (Dicklesworthstone/asupersync, section 2, step 3).
- If you already have a status page or tracker, do not start by correcting its text. Find out how wrong it is (section 1), then replace the source, not the lines (section 3). **[Inferred]** (voonhous/crforge replaced its tracker and rue-language/rue its generator rather than repairing them)
- On a small project with one agent landing at a time, a small amount of status machinery may be enough. **[Inferred]** (the studied bookkeeping costs were large, and one agent landing at a time has no collisions to prevent; but one owner's daily use did not make the problem vanish, see "Where this advice is weak")

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| Pick five items your status calls done. For each, is the change on the branch you release from, and does it work when you run it? | Any "no" means the status is a claim, not a record. Choose a threshold for "cannot rely on it" and write it down before you sample. | The sampling is **[Proposed]**. The failure it looks for was seen: a board audit found 14 tasks marked Done but missing from `main` (Runfusion/Fusion); 17 of 41 close proposals were refuted in a retro (rvdbreemen/OTGW-firmware). |
| Count ticked against unticked boxes in your plan files, then compare with what you know shipped. | Almost no ticks on shipped work means the boxes are not status. | **[Proposed]** check; symptom **[Seen]**: 0 ticked against 854 in 2389-research/orrery's plans, 0 of 2,322 in peterjpitcher/the-anchor-management-tools. |
| Search for the figures your status quotes (a count, a percentage, an hours estimate). Do the files agree? | Different numbers in different files means copies, and nobody owns them. | **[Proposed]** check; symptom **[Seen]**: storytold/photocraft gave one count as 15, 12, 14, 12 and 0 in different files. |
| List items marked "in progress" and sort by last activity. | Many untouched for 30 days or more means the field is not read. | **[Proposed]** check; symptom **[Seen]**: 112 of 182 untouched for over 30 days in quarto-dev/q2, four months after an audit cut the count from 55 to 3. |
| For each closed item, can you reach the commit or test that closed it? | Items closed with no link mean status and work are not connected. | **[Proposed]** check; symptom **[Seen]**: 259 of 404 non-tracker commits since 09-15 cited no bead in Dicklesworthstone/asupersync's own plan. |
| Compare the date on your status page with the date of your last release or large merge. | A page older than the last big change describes a project that no longer exists. | **[Proposed]**; symptom **[Seen]**: a plan still naming a release three versions old (PIsberg/llm-fw). |

### Is what you have the wrong thing?

A status can exist, be read, and still track the wrong thing. Match what you have against this table.

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| Plan checkboxes | The agent that executes the plan ticks them, or nobody does. **[Seen failing]**: orrery and the-anchor above; the Superpowers method writes boxes "for tracking" that its executors never tick, an open issue acknowledges it and a draft fix is unmerged. | Treat boxes as a resume point inside one run, not as status across weeks (**[Inferred]**, [02](../guide/02-cannot-tell-what-is-done.md#a-hand-written-where-it-stands-page-or-plan-checkboxes)). Keep status somewhere an event updates. |
| A hand-written "where it stands" page | It carries estimates, not facts checkable at the moment of writing, or the agent whose claims it records wrote it. **[Seen failing]**: storytold/vectorcraft's "~170-270 h to beta" headline read the same on six dates across about 26,000 commits. | Keep only narrow, dated, checkable facts, or drop it. **[Seen]** in two repositories, with no window given: it held where one driver verified one narrow fact at each write (zudolab/zudo-doc's receipt line; smsharma/clax's one-line `Status:` over dated changelog entries). |
| A tracker whose "done" means "the worker said so" | The same agent that built the thing closes the item. **[Seen failing]**: MrLesk/Backlog.md's Done tasks whose own definition of done says the type check passes, while CI's type check fails on `main`. | Keep the tracker; change what closing requires (levels of done, section 2). **[Proposed]** |
| A count of passing tests or closed tasks, used as progress | It counts paperwork or a proxy. **[Seen failing]**: "2,027 passing tests" while a member could not write a post (jasperfordesq-ai/Project-NEXUS); "541/541 beads closed" with 39 gaps open (Dicklesworthstone/beads_viewer). | Replace with a named list of obligations with a verdict each (**[Seen]** once, at a high cost, in Project-NEXUS) or a meter against an outside reference where one exists (**[Seen]**, section 2). |
| A generated view or meter | It covers less than the goal, items can leave its denominator, it sits at 100%, or its generator is a second implementation of the thing it measures. **[Seen failing]**: tsz-org/tsz's dashboard covered 39 of 69 corpus rows at "100%"; rue-language/rue's old board "could only ever report 100%". | Check what the source covers before trusting the number; keep the denominator in a file where a change shows as a reviewed diff (**[Seen]** once, in voonhous/crforge, with its own breaks; section 2). |
| A "START HERE" or resume block written by the session that is ending | It states the last session's belief. **[Seen failing]**: bulletbiter99/air-action-sports' block said no pull request had been opened for a branch already merged. | Compute the entry point from one command (section 2, step 5). **[Seen]** once, outcome not measurable. |
| A changelog read as status | You need to know what remains. Limit seen in Aider-AI/aider: its changelog records what shipped, and nothing in the repository lists what remains. | Keep it for "what shipped"; give "what remains" its own source. **[Inferred]** |

### Which situation are you in?

- **Nothing yet.** Go to section 2.
- **Something exists and is the wrong kind of thing** (rows above). Go to section 3 and replace it using section 2's choices.
- **Right kind of thing, gone stale.** Section 3 (audit and reset), then section 4.

## 2. Set it up from nothing

### Step 1. Write down the questions

**[Proposed]** as a framing (the five questions are this page's own; each source below was seen separately). A status can need to answer five different questions. They tend to need different sources, so a single hand-written page is unlikely to do it.

```
# Status questions (owner approved, <date>)
1. What has shipped?                              source:
2. What is in flight right now?                   source:
3. What remains?                                  source:
4. Of the items called done, which are verified?  source:
5. How far is the product from what I wanted?     source: (see playbook 14)
```

Keep this block in the file an agent reads first (the instruction file your harness loads at session start). If a new session cannot see which source answers which question, it may start a new page.

### Step 2. Choose a source per question, by project shape

| Your situation | Start with | Backing |
|---|---|---|
| Solo, weeks old, one agent landing at a time | Almost nothing new. Git history and a changelog answer "what shipped". Add one `Status:` line over dated changelog entries that says what was not re-measured, and a short "remains" list in the same file. Do not build a tracker yet. | **[Seen]** the one-line form (smsharma/clax, one repository). **[Inferred]** that small projects can skip more: the heavy forms cost a lot, e.g. 47% of storytold/vectorcraft's non-merge commits touch `docs/`, `ROADMAP.md` or `README.md`. The "remains" list is **[Proposed]**: a changelog answers what shipped only. |
| Solo or small, several agents landing in parallel | One status record per item, with a roll-up. Avoid one shared status line: pmatos/jsse measured that any two concurrent pull requests conflict on that line 100% of the time. Or generate the whole page from git or the tracker. | **[Seen]** per-item files with a roll-up (wdcossey/Avonic, one repository; 8 or more roll-up pull requests, a recent item may be missing from the table, and it fails if older instructions still say to edit the shared table). Generated pages: **[Seen]** (quarto-dev/q2 on three epics; rue). |
| Remaining work can be counted in code (migrations, missing items, lint debt) | A check that stores the count and fails when it rises. The count is the status. | **[Seen]** in several owners: Fusion drove a census from 854 to 0 in two days. Some stopped counting down: Fusion's line-count ceilings were re-raised by seven tasks within 5 days, and climate-federation/legoESM's CI has not run since 2026-05-27. |
| You are re-implementing something that has an outside reference (compiler, interpreter, protocol, simulator) | A meter against the reference. Record the denominator in a file so that any change to it appears as a reviewed diff. | **[Seen]** (jsse, voonhous/crforge, tsz). Limits: tsz reached 100% with a dashboard covering 39 of 69 corpus rows; crforge cost 623 lines of CI, a private dataset and a bot branch, and its per-class ledger stopped being kept. |
| An application defined only by the owner's wishes | No meter was seen for this. Use a fixed list of obligations with a verdict each, plus the owner looking at the running product. Whole-product method: [playbook 14](14-from-wishes-to-checklists.md). | The list was **seen once**, in jasperfordesq-ai/Project-NEXUS, with a mixed result: it held the denominator still but not the score, which went across five rubrics between 2026-07-14 and 2026-08-21. **[Inferred]** the rest. |
| A team | Put status in the tracker the team already uses, flipped by the merge event (a hook or bot). Accept that the repository alone can no longer say where things stand. | **[Inferred]**: the studied cases are mostly one owner with agents ([playbook 17](17-alone-or-in-a-team.md)); the nearest are exponential-im/exponential's merge hook (its tracker token failed in 39 of the last 100 canary runs) and Runfusion/Fusion's board kept in a database. |

### Step 3. Define levels of done, and write them where closing happens

**[Seen]** in several owners: FHFHockey-dev/fhfhockey.com ("No checkbox, source file, local test or accepted mock establishes live product completion"), bulletbiter99/air-action-sports (separate "sandbox verify" and "live verify" columns), asupersync ("Closure comes from an independent verifier citing green evidence bound to an exact revision"), OTGW (report the commit hash "taken after the command returned"). See [02, levels of done](../guide/02-cannot-tell-what-is-done.md#levels-of-done-and-evidence-to-close). Limits seen: records get longer (748 lines in Hexalith/Hexalith.EventStore's status board); self-attested evidence ("3/3 is not three-party review") or free text ("Nothing parses or verifies it", EmpiricaAI/empirica) verifies nothing; honest levels can hide progress (sirixdb/sirix: 1 requirement `enforced`, 141 `partial`).

The template is **[Proposed]**: the wording is this page's own, and the four levels are the guide's description of the idea.

```
## What "done" means here
- written:  the change exists on a branch.
- merged:   it is on <integration branch> (check with `git branch --contains <commit>`).
- verified: a check the author did not write or edit passes on that exact revision.
- live:     seen working where users meet it.
Close an item only at the level it needs. In the closing note, name the level and the
evidence (commit hash taken after you ran the command; test or run output). Never report
status from a plan or a previous report. If you did not run it, write "not run".
```

Where it must live: **[Proposed]** (the placement is this page's own design). What the guide shows is that a closing rule can slip: asupersync's bare close reasons fell from 1,671 of 3,363 in February to 0 in September, then rose to 54 of 291 in October.

1. In the instruction file the agent loads at session start, in a short section on closing work.
2. In the template the agent fills in when it closes work (task template or pull request description). That is the moment it needs the rule, so the template should have a field "level" and a field "evidence".
3. If you can, a check that fails when the field is empty. A free-text field alone does not verify anything (empirica, above).

### Step 4. Make the event that makes it true write the status

**[Seen]** in several owners ([02](../guide/02-cannot-tell-what-is-done.md#the-event-that-makes-it-true-changes-the-status)): a hook ticks a scope when its pull request merges green (exponential); epics read their state from sub-issues (jsse); an epic's status page is regenerated on every landing (q2, for the three epics run that way). Limits: when one item spans several merges, the first merge ticks the whole scope and over-claims; a merged change is not working software; and Fusion's post-merge evidence gate needed about 30 more commits within a month and was found "unreachable by construction" (0 of 14 tasks ever got a result).

**[Proposed]** For plans, put the status line in a header that the finishing change sets (the header is this page's own). The sources disagree on whether plans should carry status at all (see "Where this advice is weak"); if you choose "no", skip this header.

```
---
Status: draft | active | done | historical record
Date: <the day this plan was written>
Done when: <the check or observable fact that makes this true>
---
```

q2's rule is "Set `status: done` in the PR that completes the plan" (seen once, in one repository; the guide reports no outcome, and it is a rule and not a check, so it can be forgotten). To enforce it, add a check that fails when the pull request that finishes a plan leaves its status at `active` (**[Proposed]**).

### Step 5. One computed entry point

**[Seen once, thin evidence]**: kunchenguid/firstmate's `/bearings` renders from one deterministic command and forbids composing state from prose. Its reports are private, so how well it held could not be measured. Hand-written entry blocks went stale (air-action-sports; erpvarsha-star/forge-os-trial, whose "latest" banner was four days older than the top block). **[Proposed]** Tell the agent, in the first screen of the instruction file:

```
At the start of a session, run `<status command>` and report from its output only.
Do not describe status from memory of earlier sessions or from any plan, note or report.
```

If you have no such command, write one script that prints, from git and your tracker only: items per level of done, items in progress with their last activity date, and the time it ran (**[Proposed]**). Until it exists, run `git log --oneline -20 <integration branch>` and your tracker's query by hand.

## 3. Repair what has already drifted

Order matters: stop the page lying, measure how wrong it is, switch to a better source, then retire the rest.

### Step 1. Freeze and stamp the stale pages

Add one line at the top of each stale status page or plan: "Not maintained. Last checked `<date>` against `<commit>`. Do not infer completion from this page." The wording is **[Proposed]**; the practice is **[Seen]**: graphty-org/graphty-monorepo added "Status: historical record" lines; kenn-io/msgvault's rule is "Do not infer completion or approval from a plan's existence or checkboxes". Costs: stamping removes a lying document without saying where the project stands (Smana/cloud-native-ref has no current status page for its core platform), and it strands follow-ups written inside plans (lraulin/planner's frozen plans hold 447 follow-up bullets, at most 10 of which mention done or superseded). So stamping helps only where another source holds current status (**[Inferred]**); do step 5 as well, and first pull the open follow-ups out ([playbook 03](03-deferred-things-vanish.md)).

### Step 2. Measure the damage with an independent audit

**[Seen]**: FHFHockey's audit verified about 59% of some 627 sampled done rows (46 contradicted, 44 regressed); asupersync used eleven read-only auditors for one reality check; planner's catch-up found six specs fully met but never closed. Errors run both ways.

Hand an investigation to a separate agent, or several (one per area on a large project). The agent must not be the one that did the work. The brief is **[Proposed]** (the audit practice is seen, this wording is not):

```
Task: audit the status claims in <list of files, or a tracker query>. Read-only: do not edit
any status, plan or tracker item, and do not fix anything you find.
For every item claimed done or in progress:
1. Find evidence on <integration branch> at <commit>: the merged change, a test, or output
   you ran yourself. A plan, report or tracker line is not evidence.
2. Give it one level: written / merged / verified / live / not found.
3. Record the command you ran and its date. If you could not run it, write "not run".
Output: a table with one row per item: id | what is claimed | level found | evidence |
what you did not check. End with a count per level. Sample rule: <all items | the N most
suspicious: oldest in progress, closed in bulk, closed with no linked change>.
```

Read the findings yourself, mismatches first. Cautions from the evidence:

- **[Seen]** Verdicts swing. beads_viewer's count of working goals went from 41 of 43 to 4 of 43 within a week. **[Proposed]** Ask for the command that reproduces each verdict, and run a sample twice.
- **[Seen]** A risk-chosen sample overstates the error rate (FHFHockey said so). State the sample rule in the report and do not quote the error rate as a project-wide figure.
- **[Seen failing]** An audit that nobody acts on is a snapshot. asupersync filed 76 items under one check and 58 were still open later. Name who acts on the findings, and by when, before you launch it.
- **[Seen]** Audit passes can add new stale claims (forge-os-trial). Date every claim in the report.

### Step 3. Sweep "in progress"

Take items with no activity in 30 days or more. Each goes back to the queue or is closed with a pointer to where its remainder now lives (**[Proposed]**). **[Seen failing]**: q2's audit cut 55 strands to 3, and four months later 182 were in progress. A one-off sweep does not hold; pair it with section 4.

### Step 4. Reduce repeated numbers to one home

**[Proposed]** Search for the figures from your check in section 1. Keep one, computed or measured; make the other places link to it. See [playbook 08](08-documents-drift-from-code.md), and [02, how to recognise it](../guide/02-cannot-tell-what-is-done.md#how-to-recognise-it) for the symptom.

### Step 5. Switch to the source you chose in section 2

**[Proposed]**: start the new source from the audit's table, not from the old statuses. Do not tick or close old items in bulk to match; an audit that finds an item at "merged" should leave it at "merged".

### Step 6. Archive or delete the stamped pages

Deleting was **[Seen]** done: kenn-io/msgvault removed its "Implementation Status" section and pmatos/jsse deleted its plan. The checklist is **[Proposed]**. Once the new source is live, move each stamped page to an archive folder with a one-line pointer to the new source at the old path, or delete it (git history keeps it). First move out what must not be lost: open follow-ups ([playbook 03](03-deferred-things-vanish.md)), decisions and their reasons ([playbook 06](06-decisions-do-not-stick.md)), and the dated audit table from step 2.

## 4. Keep it from coming back

- **Let the closing event write the status.** **[Seen]** (step 4 above). Then watch the automation as well as the status: exponential's hook matched no ticket in 15 of its last 30 runs.
- **Refuse a stale generated view.** **[Seen]** (rue's board reads the JSON its gate fails on; since then it showed 798 of 801 and "a figure that cannot be computed is absent, never guessed"). Costs and limits seen: photocraft has 390 commits to its generated scorecard and pull requests whose only failure is the staleness test; youngbryan97/aura's generated percentage has not been regenerated since 2026-10-25. A staleness check proves the view matches its sources, "not that the sources are true".
- **Let the denominator change only in review.** **[Seen]** once (crforge: "every gain and every regression shows up as a reviewed diff of that file"; yet 70 refused battles left the supported set and survive only as prose). Look for items leaving the count, and for any meter at 100%: jsse's test262 stopped saying what remained, so new references were added per area.
- **Watch bookkeeping cost.** **[Inferred]**: if a large share of commits only touch status documents, the practice may cost more than it returns. Choose a share, write it down, and measure it: `git log --no-merges --format=%h -- <status paths> | wc -l` against `git rev-list --no-merges --count HEAD` (**[Proposed]**). Seen shares: 47% in vectorcraft, 61% in forge-os-trial (`CLAUDE.md`, `PENDING.md`, `ARCHIVE.md`).
- **Re-run the audit at an event, not a date.** **[Proposed]**: at a release, or at the end of a campaign. The evidence shows audits as dated events whose results age (asupersync's plan was not refreshed after 2026-09-28).
- **Retire what you stop feeding.** **[Inferred]** from the guide's finding that a status artefact lasts as long as the push that feeds it (idea I11 in [01](../guide/01-underlying-ideas.md); examples with dates are under "Where this advice is weak"): when you stop updating a status page, stamp or delete it the same day.
- **Keep the signals visible.** **[Proposed]**: number of items in progress older than 30 days; number of places each headline figure appears; share of closes that carry evidence (a rising share of bare close reasons is the warning: asupersync's went from 0 in September to 54 of 291 in October); pull requests that fail only on a staleness check.

## Where this advice is weak

- No verified study tests a status practice directly. Written status that held is rare, and small or single-owner (jeffreyp/goread2, lraulin/planner, Avonic, zudo-doc, clax). Beyond "one driver, one forcing step, one narrow fact", no pattern is established.
- Several practices decayed within weeks or months: msgvault's status section was updated once between 2026-01-28 and 2026-09-08, then removed; Smana/cloud-native-ref's programme table was kept for about eight days; llm-fw's plan had 48 revisions in 16 days, then stopped. The bookkeeping costs are measured; the savings are not.
- **Plans with status, or without?** Smana/cloud-native-ref, msgvault, graphty and compound engineering say plans should carry no status. planner keeps status in specs, and it largely held (a freeze step forces it). q2 added a rule to set the status in the pull request that completes the plan, and an outside proposal to keep status only in the tracker is undecided. **[Inferred]**: the split follows whether a forcing step exists. The cost of "no" is stranded follow-ups.
- **Update status documents in every pull request?** HadrienT/quant-modeling and q2 require it. storytold/wordcraft dropped the rule, elie222/rakazo removed a guard because it forced unrelated pull requests to edit a shared file, and jsse removed its status line. **[Inferred]**: the split follows how many agents land in parallel.
- **Percentages or none?** Project-NEXUS and aura refuse a completion percentage; so does beads_viewer for issue counts. The storytold apps label headline numbers "measured" or "estimated" and vectorcraft's headline still froze.
- **Are audit verdicts stable?** They can swing. beads_viewer's count of working goals went from 41 of 43 to 4 of 43 within a week, and one verified case study found a single model audit caught 49.6% of known drift. See [playbook 14](14-from-wishes-to-checklists.md).
- **In the repository or hosted?** A hosted board is fresher and nobody else can check it. Unresolved. The freshest status often lives where the guide could not read it (Fusion, exponential, firstmate, singlepagestartup).
- **Meters need an outside reference.** Every meter case here re-implements something recordable. For a product defined only by its owner's wishes, the evidence shows no meter.
- **Alone or in a team?** Almost all cases are one owner with agents. Whether one person's daily use keeps status true on a larger project is not known: Aider-AI/aider's owner checks the product by daily use, yet nothing in the repository lists what remains.

## Related pages

- [03. Things I put off disappear](03-deferred-things-vanish.md): "what remains" is a deferral list; trackers as stores.
- [04. I lose the thread](04-losing-the-thread.md): using an entry point after a break.
- [07. A fix keeps coming back](07-a-fix-keeps-coming-back.md): shrink-only counts.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): copies of one number.
- [12. Work is the wrong size or handed out badly](12-work-badly-sized-or-handed-out.md): shared status files under parallel agents.
- [13. I cannot read everything the agents produce](13-cannot-read-everything.md): outside references; what makes a "done" trustworthy.
- [14. Write the wishes, check the product against each](14-from-wishes-to-checklists.md): the whole-product question (question 5 above).
- [16. Packaged methods and practice](16-packaged-methods-and-practice.md): what packaged trackers prescribe for status.
- [17. Alone or in a team](17-alone-or-in-a-team.md): what changes when a second person arrives.
