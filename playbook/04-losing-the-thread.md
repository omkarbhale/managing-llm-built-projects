# Playbook 04. Over months I lose the thread and it all feels like too much

Evidence and cases: [guide chapter 04](../guide/04-losing-the-thread.md). This page is the practical side: how to tell whether queues and ledgers have outgrown you, how to set up a way back in and a short list of what needs you, how to repair a pile, and how to stop it regrowing. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Give every return one starting point computed from git, the tracker or CI, not a note a past session wrote. **[Seen]** ([04, re-entry](../guide/04-losing-the-thread.md#a-fixed-starting-point-for-every-re-entry-computed-from-state); several owners, among them jeffreyp/goread2 and HadrienT/quant-modeling)
- Cut what arrives before you clean up: cap what your own agents and bots file. **[Seen]** ([04, throttle](../guide/04-losing-the-thread.md#throttle-at-the-source-and-automate-the-routine-stream); storytold/autocraft, days old; no help for volume from outside; doing it before the cleanup is **[Inferred]**)
- Keep one queue of what only you can decide, each item with options and a recommendation, and shrink what counts as a decision. **[Seen]** ([04, decision queue](../guide/04-losing-the-thread.md#one-decision-queue-with-recommendations-and-shrinking-what-counts-as-a-decision)). No studied repository kept such a queue short over months.
- Push the owner only changes of state, blockers and decisions. **[Seen]** ([04, quiet by default](../guide/04-losing-the-thread.md#quiet-by-default-push-only-changes-and-decisions); jasperfordesq-ai/Project-NEXUS, kunchenguid/firstmate, zudolab/zudo-doc)
- When you start a digest or cleanup rule, write down when and why you would stop it. **[Inferred]** (digests were dropped more than any other family; none records why)

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| List everything waiting for a human (decision labels, PRs awaiting approval, open questions). Note the oldest. Could you clear it in one sitting? | "No" means the queue has outgrown its reader. Choose a threshold and write it down. | Check **[Proposed]**. Symptom **[Seen]**: 363 open `needs decision` issues in storytold/photocraft; 67 items in kunchenguid/no-mistakes on hold, the oldest since 2026-08-29. |
| Compare each handoff log or plan's `wc -l <file>` with `git show <commit>:<file> \| wc -l` from a month ago. | A file that only grows is a ledger nobody can read end to end. | Check **[Proposed]**. Symptom **[Seen]**: Dicklesworthstone/mcp_agent_mail_rust's plan went from 446 to 16,403 lines in three months; williamblair333/Uncle-J-s-Refinery's (Uncle-J below) handoff log reached 7,482. |
| Return test. Start a fresh agent session with only your named entry point. Ask what is in flight, what waits on you, what changed since `<date>`. | A wrong or vague answer means the entry point records a belief, not state. | Check **[Proposed]**. Symptom **[Seen]**: bulletbiter99/air-action-sports' handoff said "No milestone is active and nothing is blocking" beside a stale 776-line entry document. |
| Count what your own agents and bots filed in the last seven days. | More than people file means your automation writes your queue. | Check **[Proposed]**. Symptom **[Seen]**: autocraft opened 88 issues in two days. |
| List each scheduled report: its last output, and when you last acted on it. | One you never act on is a candidate to stop. | Check **[Proposed]**. Symptom **[Seen]**: gastownhall/beads' newsletter, rvdbreemen/OTGW-firmware's daily report, Runfusion/Fusion's dashboard and lraulin/planner's overnight reports stopped; none records why. |
| Sample recent agent turns. What share ended by asking you something? | A high share means decisions that could be rules reach you. | Sampling **[Proposed]**. Seen once: Uncle-J measured "about 9% of answered turn ends asked him something" and added a hook. |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A handoff or "start here" file each session rewrites or appends to | It grows or states the last session's belief. **[Seen failing]**: Uncle-J's log not pruned since May; air-action-sports: "Each session repeats a full re-sync of three state docs". | A starting point computed from git, tracker or CI (section 2, step 4). **[Seen]** (goread2, quant-modeling; abdelrahmannasr/yadflow added a computed `yad status --brief` on 2026-10-24, no outcome reported). |
| A scheduled digest | Nobody can say it is read, or it quietly stopped. **[Seen failing]**: the four above. | Push only changes and decisions, or produce it on demand. **[Inferred]**, the reverse of the failure (jlevy/squares runs intake only "when the owner asks for one"; seen once). |
| A `needs decision` list of bare questions, with an agent that re-stamps held items | Items pile up; restamps add noise. **[Seen failing]**: photocraft's 363; no-mistakes' 364 hold comments, about 274 restamps; planner's 45 unclosed "Needs a decision" items. | One queue with options and a recommendation per item (section 2, step 3). **[Seen]** as a shape (planner, OTGW, squares), though planner's queue still grew. |
| Alerts for everything, or a quiet monitor nobody checks | The channel saturates or fails unnoticed. **[Seen failing]**: Smana/cloud-native-ref's notifier issue, open since 2026-10-28 with 12 failure comments; graphty-org/graphty-monorepo's owner found stalled PRs from a drop in token use. | Alert on change of state only (**[Seen]**, Project-NEXUS); check the monitor ran (**[Inferred]**, reverse of graphty's failure). |
| A cleanup needing owner approval per removal, or a one-off cut | It waits, or the cause of growth remains. **[Seen failing]**: mcp_agent_mail_rust's archive request, filed at about 2,300 lines, was open at 16,403; Escherbridge/fractalengine's runbook went 835 to 147 lines and regrew to 1,770. | A rule that moves old material with no per-item decision (section 2, step 7; **[Seen]**, ZeromatterOSS/slug, PIsberg/llm-fw, one repository each; no repository shows such a rule holding a size steady for more than about two months), after stopping the growth (**[Inferred]**). |
| Agent-written PR bodies, summaries or commit messages that keep getting longer | Nobody reads them. **[Seen failing]**: sirixdb/sirix's owner PR bodies average about 34k characters (the evidence reader infers no human can read them); PIsberg/llm-fw's average commit message grew from 52 words in May to 240 in August. | A short fixed template with the answer first (section 2, step 2). **[Seen]** as a shape: elie222/rakazo, jasperfordesq-ai/Project-NEXUS. A length limit is **[Proposed]**. |

### Which situation are you in?

- **Nothing yet:** section 2 (a young project may need little of it).
- **The wrong kind of thing exists** (any row above): section 3, then rebuild with section 2.
- **It worked and has drifted:** sections 3 and 4. **It works:** section 4.

## 2. Set it up from nothing

The parts below were seen separately, mostly with one owner and several agents; none was compared with going without. Templates and briefs are **[Proposed]** wording.

### Step 1. Which way to go when

| Your situation | Start with | Backing |
|---|---|---|
| Solo, a few weeks old, one agent at a time | Steps 2 and 4. No digest or decision queue yet. | **[Inferred]**: the signs showed in almost every repository running more than about two months. |
| Solo, months old, several agents in parallel | One tracker as the only queue, "resume" items, one coordinator session between you and the agents, periodic sweeps. | **[Seen]**: quant-modeling kept 26 of 140 issues open with 413 commits in one month; zudo-doc kept 13 of 3,753 open (section 4); aqm857886159/Nomi and OTGW use one coordinator. Neither low-queue repository escaped every sign (quant-modeling's work package grew from 408 to 3,309 lines in 23 days), and kunchenguid/no-mistakes shows the coordinator's limit: its decision queue still grew. |
| Most of the queue is outside contributors | A bot for the routine stream, and agent triage that parks only real decisions ([playbook 17](17-alone-or-in-a-team.md)). | **[Seen]**: Aider-AI/aider's bot still ran twice a day six months after the last commit, though intake still needs the one human. Throttling your own agents did nothing for outside volume (kenn-io/msgvault: one contributor opened 116 of 144 open issues). The triage part is **[Inferred]** from the chapter's pointer to playbook 17; no-mistakes' triaging agent still left a growing queue of held items. |
| A team | State in the tracker the team shares; a coordinator's filtered view is invisible to others. | **[Seen]** limit: firstmate's reports are private. The rest **[Inferred]**; see [playbook 17](17-alone-or-in-a-team.md). |

### Step 2. Write what reaches the owner, where agents read it

**[Seen]** that a project file can name the constraint: Uncle-J's STANDARDS.md calls the owner's attention "the scarce resource". **[Seen failing]** that naming it is not enough: storytold/wordcraft wrote "Owner review is the bottleneck" in a roadmap section dated 2026-11-28 and had 1,461 open PRs on 2026-12-09. The rules below were each seen separately: send only changes, blockers and decisions (firstmate, Project-NEXUS), lead with the answer (Project-NEXUS), one decision per message with a recommendation (OTGW), and do not ask about reversible work (Uncle-J's `ask_gate` hook, graphty's "Act; never ask"). The wording is **[Proposed]**.

```
## What reaches the owner
Send the owner only: a change of state, a blocker, a decision only the owner can make,
or a destructive action awaiting approval. Progress, retries and passing checks are not news.
Lead with the answer. One decision per message, with options and a recommendation.
Do not ask permission for reversible work already agreed. Do it and record it in <record>.
```

Put it on the first screen of the session-start instruction file (placement **[Proposed]**), and in the pull request template (What, Why, Changes, Tested) with a CI check on it. **[Seen]**: elie222/rakazo enforces such a template with a CI check, and all its newest 100 closed PRs carry "## What". A prose rule alone did not hold in climate-federation/legoESM (its brevity rule was restated until the instruction file records a "Twelfth ask").

### Step 3. One queue for what only the owner can decide

**[Seen]** as a shape: planner lists each item "with your recommendation, not just the question"; OTGW sends one decision per message with a recommendation; squares batches owner input into 21 `blocked:owner-decision` issues.

```
Title: decision: <question in one line>      Label: blocked:owner-decision
Asked: <date>     Blocked work: <links>
Options: A) <...>  B) <...>     Recommendation: <A or B>, because <one line>
If no answer by <date>: <default an agent takes, or "stays blocked; other work continues">
```

The default line is **[Proposed]**: record any default an agent takes as a default, not as the owner's ruling. Marking which rulings are the owner's is [playbook 06](06-decisions-do-not-stick.md).

Tell agents in the instruction file: when you need the owner, send one decision with a recommendation and keep working on what is not blocked; do not ask in the session. **[Seen]** in OTGW for the Discord-message version: "Keep working on what is not blocked while you wait", moved from interactive questions to direct messages on 2026-11-12 and kept. Filing the decision as a tracker item instead of a message is **[Inferred]** (squares batches owner input into issues).

To shrink what counts as a decision, **[Seen]** in one repository each (2026-10 to 2026-12): graphty's "Act; never ask" rule with a hook that refuses the ask-the-user tool in autonomous rounds; legoESM's majority vote of two models and the author; Uncle-J's `ask_gate` hook. Costs: standing rules feed instruction growth ([playbook 10](10-instructions-keep-growing.md)), and an agent or a vote still makes the choice (the chapter's inference). Where undo is costly (production writes, deploys), keep owner approval (**[Inferred]**: the chapter says "Act; never ask" holds where undo is cheap). FHFHockey-dev/fhfhockey.com required the owner's approval for every production write and the owner answered about 70 pop-ups in one four-day sprint; Hexalith/Hexalith.EventStore sends its sprint-change proposals to the owner.

Cap the queue: choose a number you can clear in a week, write it down, and decide what agents do above it. **[Proposed]**; no studied repository shows this working.

### Step 4. One computed starting point

**[Seen]**, several owners: firstmate's `/bearings` renders four fixed sections from one command and forbids filling gaps from prose; goread2's instruction file says to run `bd prime` after compaction or at session start; quant-modeling writes "resume" issues. Bearings' reports are private, so a second person cannot use them.

```
<status command> prints, from git, the tracker and CI only:
1. Changed since <last-owner-visit date>: merges to <integration branch>, newest first.
2. In flight: open branches and pull requests, with age and check state.
3. Waiting on the owner: decision items, oldest first, with age.
4. Red: failing checks on <integration branch>.
```

First screen of the instruction file: "At session start and after compaction, run `<status command>` and report from its output only. Do not fill gaps from notes or reports." For work spanning sessions add a "resume" issue per area (`resume: <area> as of <date>`: merged work, what is in flight, first command, links). Computed views decay too (CCPM's status scripts were wrong from the v2 launch until 2026-11-04); run the command in CI to notice a break (**[Proposed]**).

### Step 5. Quiet by default, with a check that the monitor is alive

Put the change-only rule in the alert job itself. **[Seen]**: Project-NEXUS's uptime check alerts only on a change of state (since 2026-08-10); its Sentry alert was added on 2026-09-17, after 1,237 events went unreported during a fault. Add a check that pages when the monitor is silent longer than its rhythm. **[Inferred]**: graphty's loop lapsed and "nobody noticed for four days". That check is a scheduled job too and can be dropped. Quiet also depends on agents classifying events correctly: in sirixdb/sirix the owner is pulled in by a PR's vision check, yet about 30% of later PRs carry none and nothing gates on it. With no session running, nothing pushes at all (TeFuirnever/Murmur, the evidence reader's inference).

### Step 6. Throttle at the source, and automate the routine stream

For anything an agent files unprompted, put these rules in the filing agent's instruction and in the job that files (placement and wording **[Proposed]**). The caps are **[Seen]** in autocraft (at most 5 groom closes and 10 investigations per run, then a filing bar and a daily cap of 15 follow-ups); they cut its filings within days, but they are days old:

```
Before filing, search for an open item on the same thing; if one exists, comment there.
File only if the item names a file or a check and says what done looks like.
File at most <N> items per run and <M> per day; list the rest in one summary comment.
```

Bots that dedupe, age out questions and close fixed items are **[Seen]** in Aider-AI/aider; their own output becomes load (storytold/wordcraft's org bot opened 606 issues, nearly all between 2026-12-01 and 12-09).

### Step 7. A ceiling and a removal rule for every file that only grows

**[Seen]**, one repository each: slug compacts its plan into git-pinned archives under a rule that compaction is "bounded docs-only" and cannot change milestone state; llm-fw has a test that fails before its changelog passes 350 KB. No repository shows such a rule holding a document's size steady for more than about two months. The check below is **[Proposed]**:

```
for f in <ledger files>; do
  n=$(wc -l < "$f")
  [ "$n" -le <ceiling> ] || { echo "$f has $n lines (ceiling <ceiling>): archive the oldest to <archive path>"; exit 1; }
done
```

Add to the instruction file: "A file that only grows has a ceiling and an archive path. At the ceiling, archive; do not ask the owner per item." **[Proposed]**. Costs: llm-fw sits at 96% of its own ceiling, and slug's burden moved to 795 uncompacted JSON receipts (13.1 MB), so cover files of every kind (**[Inferred]**).

## 3. Repair what has already drifted

Order: stop the inflow, find what waits on you, answer it, then archive and replace the way back in. After a cut, regrowth is the rule.

### Step 1. Stop the inflow first

Find what produces the pile (self-evaluation, review nits, an org bot) and add section 2, step 6's caps before you clean. **[Inferred]**: the chapter lists "the cause of growth stays in place" as a failure, and fractalengine regrew. If most of the volume comes from outside, this step will not shrink it (kenn-io/msgvault, kunchenguid/firstmate).

### Step 2. Delegate: inventory what waits on you

Hand the counting to an investigator. **[Proposed]** brief:

```
Task: inventory what is waiting for the owner in <tracker or repository>.
Read-only: do not close, relabel, comment on, edit or delete anything.
Scope: open issues and pull requests labelled <labels>, and the files <ledger files>.
One row per item: id | the question | age in days | what is blocked on it (links) |
already answered or overtaken (cite the comment or commit, else "no") |
class: decision / approval / review / informational.
Then: group items asking the same question; list the <N> whose answer unblocks the most
work; list what you could not classify.
Cite a link or commit for every claim; mark inferences "inferred". Do not guess the owner's preferences.
Output: the table in <output file> and a summary of at most 20 lines.
```

Choose `<N>` as the number you can answer in one sitting. Read yourself: the summary, the top `<N>`, and every row marked "overtaken". Leave to the investigator: counting, grouping, finding answers already given.

### Step 3. Answer in one sitting, and close with reasons

Answer the top `<N>`, oldest first, in one time-boxed sitting (**[Proposed]**). Close what is overtaken with a comment giving the reason (**[Inferred]** from a contrast). Seen once, with no outcome reported: saurabhav88/EnviousWispr's closes each carry a reason comment, some naming the issue the rest was folded into. **[Seen failing]**: gastownhall/gastown's stale-backlog close and reaper closed live bug reports. See [playbook 03](03-deferred-things-vanish.md).

### Step 4. Delegate: pull the live obligations out of each ledger

Before archiving, find what is still owed (**[Proposed]**). The failure it guards against is **[Seen failing]**: gematik/zero-lab deleted its archive three days after promising "any of it can come back", and documents still cite the deleted work. Brief:

```
Task: for each file in <ledger files>, list what is still owed before it is archived.
Read-only: do not edit, move or delete any file.
For every follow-up, open question or promise, check git history of <integration branch> and say
whether it was done (cite the commit), dropped (cite where), or is still open.
Output per file: | quoted line | file and line | status | evidence |, then one list of the
still-open items, one line each, ready to file as a tracker item. Do not reword quotes.
```

Read the still-open list yourself and file those items.

### Step 5. Archive with a pointer, or stamp and leave

Only now move old material. Leave one pointer at the top of the live file. Wording **[Proposed]**; the idea is **[Seen]** in slug ("Original text remains in immutable Git commit"):

```
Archived <date>: entries before <date> moved to <archive path>. Original text remains in git commit <hash>.
Open items from it are in <tracker link>. Rule for later compaction: <what may move, what may not>.
```

Keep the archive in the repository (**[Inferred]**: zero-lab deleted its archive). Stamp files you leave alone, for example "Not maintained. Last checked `<date>` against `<commit>`" (**[Proposed]**; see [playbook 02](02-cannot-tell-what-is-done.md)). Delete only what git history and the archive hold and nothing still cites (**[Inferred]** from zero-lab).

### Step 6. Replace the entry point, and decide about each stopped digest

Switch to the command from section 2, step 4, and stamp the old handoff file. For each stopped digest, restart, replace or delete it, and write the reason in the file. Both **[Proposed]**; the chapter cannot tell whether the stopped digests failed or finished. After a long pause, read the command's output first (**[Proposed]**). Seen once: voonhous/crforge came back from a five-month pause (2026-04-06 to 2026-09-14) and since then keeps status in dated logs, a coverage-badge branch and release tags rather than one prose entry document. Some owners re-enter through a dated reality check ([playbook 14](14-from-wishes-to-checklists.md)); appended to a growing document, it adds to the pile.

### Step 7. Resist a wholesale reset

**[Seen failing]**: Hexalith's "Remove BMAD" deleted 917,873 lines and the method was reinstalled the same day; AntaresAndBharani/crosstrainingapp deleted process files twice and leftovers remained. If you reset anyway, first list what generated the growth, then search for references to what you removed (`git grep <name>`; **[Proposed]**). See [playbook 15](15-tried-and-dropped.md).

## 4. Keep it from coming back

- **Run a return routine.** **[Proposed]**: on every return, run the command, clear the decision queue oldest first, and read nothing else until you have.
- **Sweep the queue on a rhythm.** **[Seen]**: zudo-doc ran 74 sweeps from 2026-07-15 to 2026-10-27 (about three and a half months) and kept 13 of 3,753 issues open. The sweeps closed all 94 `needs-decision` issues, but the newest labelled issue was opened on 2026-09-19 and that regime has faded.
- **Re-check ceilings and caps.** **[Proposed]**: on a rhythm you choose, and the daily filing count weekly until a cap has a few weeks of history. Why: **[Seen failing]**, no repository shows a compaction rule holding a document's size steady for more than about two months; autocraft's throttle is days old.
- **Give every digest an exit when you start it.** **[Inferred]** from the stopped ones, which ran about six to fifteen weeks (beads 2026-02-07 to 2026-03-21; OTGW 2026-04-22 to 2026-07-11; Fusion June 17 to September 30; planner's 22 overnight reports ended 2026-10-16). Write a review date and the question "did I act on one of the last `<N>` reports?"; stop it when the answer is no, and record why. Apply the same test to a sweep or a monitor (**[Proposed]**). Digests at EnviousWispr, Uncle-J and quarto-dev/q2 still run; the last two are new.
- **Watch the apparatus and the ask share.** **[Proposed]**: the share of recent commits that touch instruction files, pipeline scripts and ledgers, and the share of agent turns that ask you something; repeat on a rhythm you choose. Each was measured once (graphty: "21.7% of all commits pipeline work"; Uncle-J's 9%).

Signs it is returning (**[Inferred]** from the failures in section 1): the oldest decision item is older than last month's; a ledger gains lines faster than it loses them; bots file more per day than you can read; you restate a rule you already wrote.

## Where this advice is weak

- **Practices here are dropped more often than kept.** They tend to stop when the owner's attention drops, which is when they are needed; that they stop because attention drops is an inference from timing, and the repositories rarely say why. Every practice above is weeks to a few months old, and none was compared with going without.
- **Ask the owner, or decide and record.** graphty, legoESM and Uncle-J took the owner out of detail decisions. FHFHockey required the owner's pop-up approval for every production write (about 70 pop-ups in one four-day sprint); Hexalith sends 93 sprint-change proposals to the owner. The storytold organisation reversed its founder's "Don't stop to ask" on 2026-11-06 (the reason is inferred). The evidence settles neither; see [playbook 06](06-decisions-do-not-stick.md).
- **No decision queue stayed short.** From 2026-08-19 no-mistakes handed almost all project communication to an agent. The owner's merged PRs fell from 40-49 a month (July to September) to 5 in October, 3 in November and none in December to the 10th, while 67 items sat on hold. The agent's re-stamping of held items added noise rather than shrinking the queue. The cap in section 2, step 3 is untested.
- **A schedule or on demand; prose or state.** Many scheduled practices stopped with no stated reason, so it is not known whether they failed or finished. firstmate forbids composing status from prose, while gastown's weekly newsletter was written by a model from the changelog and commits. No evidence compares how well either is read.
- **Does automation reduce load or add it?** Both. autocraft's caps cut its own filings, while its bot added hundreds of issues a week to wordcraft until the cap of 2026-12-07. Both sides are one organisation's tools.
- **Is dormancy overwhelm?** The evidence often cannot say (planner: "Whether that is overwhelm or completion cannot be told from the repository").
- **Keep everything, or prune.** mcp_agent_mail_rust keeps everything and its plan reached 16,403 lines; zero-lab prunes hard and deleted work that documents still cite. Section 3's extract-then-archive route is **[Proposed]**.
- **Thin evidence.** What the owner reads is mostly invisible, and no repository shows a digest was read. Measured human time is nearly absent (one study of one developer: about 1 to 2 hours a week maintaining its context infrastructure). Most practices here date from 2026-10 to 2026-12, and several (slug's compaction, llm-fw's size test) were seen once. Most evidence is one owner with agents; firstmate's evidence reader says it "does not transfer well" to teams.

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): is your starting point true?
- [03. Things I put off disappear](03-deferred-things-vanish.md): owner decisions as deferrals; bulk closing.
- [06. Decisions do not stick](06-decisions-do-not-stick.md): marking owner rulings.
- [09. A new file for everything](09-a-new-file-for-everything.md): the volume ledgers add to.
- [10. Instructions keep growing](10-instructions-keep-growing.md): standing rules grow the instruction file.
- [12. Work badly sized or handed out](12-work-badly-sized-or-handed-out.md): hand-offs and coordinators.
- [13. I cannot read everything the agents produce](13-cannot-read-everything.md): routing your review.
- [14. From wishes to checklists](14-from-wishes-to-checklists.md): reality checks as a way back in.
- [15. Tried and dropped](15-tried-and-dropped.md): digests dropped without a word.
- [17. Alone or in a team](17-alone-or-in-a-team.md): what a second person changes.
