# Playbook 15. What people tried and dropped

Evidence and cases: [guide chapter 15](../guide/15-tried-and-dropped.md). This page is the practical side: how to tell whether you carry practices nobody feeds, how to adopt one so it is easier to keep or retire, how to retire one (or start over) safely, and how to stop dropped practices' files speaking for the project. A drop is not a verdict: it shows a practice stopped paying for itself in one project at one point. Every action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Before you adopt anything that recurs, name what already runs and reads its output. In several repositories a practice lasted while something already running read or produced its output; a reader was not always enough. **[Seen]** ([15, what the dropping teaches](../guide/15-tried-and-dropped.md#what-the-dropping-teaches), several owners)
- Retire a practice in one change: remove the machinery, strike every line that tells an agent to follow it, leave a dated record. Many drops were silent and the files kept asserting old state. **[Seen failing]** for silent drops ([15, what dropped practices leave behind](../guide/15-tried-and-dropped.md#what-dropped-practices-leave-behind)); the record is **[Inferred]** (the repositories' own records have no measured effect).
- Prefer a narrow control added after a specific loss to broad machinery added in advance. **[Inferred]**, with limits ([15, what arrived late](../guide/15-tried-and-dropped.md#what-arrived-late-after-pain)).
- When layered machinery fails, remove layers, not automation, and watch what is left. **[Inferred]**: told in detail for one repository (graphty-org/graphty-monorepo), named for four more in the chapter, observed over weeks.
- Restart only when you can write down why repair cannot reach the goal. **[Inferred]**: five restarts are on record, all under six months old, none yet shown to have avoided the failure that prompted it.

## 1. Do you have the problem, and is what you have the wrong thing?

You have the problem if you carry practices nobody feeds, or keep changing how work is run.

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| List every recurring duty your instruction files, templates, hooks and checks impose. Name what reads each one's output, and when. | A duty with no named reader is a candidate to demote or drop. | Check **[Proposed]**. Symptom **[Seen failing]**: elie222/rakazo removed a feature map and its guard the same morning they were added ("nothing reads it"); peterjpitcher/the-anchor-management-tools' audit found a session step "Demanded every session, obeyed 2/30". |
| Find when each practice's files last changed (`git log -1 --format=%cs -- <path>`) and compare with the code. | Untouched while the code moved: it stopped unretired. Dormant is not dropped. | Check **[Proposed]**. Symptom **[Seen failing]**: youngbryan97/aura's 53,120-line tracker says "still actively appended to", with nothing appended since September. |
| Search instruction files, READMEs and roadmaps for names of tools, commands, hooks and checks, and for "active" markers on old plans. Does each still exist? | Each that does not is residue that gives an agent a false picture. | Check **[Proposed]**. Symptom **[Seen failing]**: exponential-im/exponential's CLAUDE.md still tells agents to manage a code-index server removed in April; jlevy/squares lists 20 agendas "active" two months after the last. |
| For each blocking check, count how many recent red runs caught a real defect. | A large share from prose or paperwork checks: the gate costs more than it catches. Choose a share and write it down. | Check **[Proposed]**. Symptom **[Seen failing]**: aqm857886159/Nomi's audit found its three documentation gates behind 63 of 226 red runs. |
| Count how often you changed the way work lands in recent weeks, and the share of commits that is process work. | Machinery has become the work. | Check **[Proposed]**. Symptom **[Seen failing]**: graphty-org/graphty-monorepo counted "six landing systems in five weeks, 21.7% of all commits pipeline work" (the author's count; the evidence reader's count differs by method). |

### Is what you have the wrong thing?

Thirty dated drops: [15, the clearest dropped practices](../guide/15-tried-and-dropped.md#the-clearest-dropped-practices).

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| Status typed by hand (scoreboards, checkbox plans) | It is typed after the work, not produced by it. **[Seen failing]**: anthropics/claudes-c-compiler kept a README scoreboard four days; rue-language/rue's hand figures regressed to mock data. | A computed number, a tracker, or nothing: [playbook 02](02-cannot-tell-what-is-done.md). Limit: computed numbers go stale too (youngbryan97/aura's generated progress page has read 0.00% certified since 2026-10-25). |
| One file every change edits (a count, a shared changelog section, a claim board) | More than one agent lands work at a time, and concurrent pull requests conflict on it. **[Seen failing]**: pmatos/jsse measured conflicts "100% of the time"; also tsz-org/tsz, Nomi, sirixdb/sirix, kenn-io/msgvault (five owners). | Per-item files, fragment directories or derived values: [playbook 12](12-work-badly-sized-or-handed-out.md). Adopted in sirix and msgvault (the chapter reports no outcome). Limit: serial work showed no pressure, and uzh-bf/klicker-uzh re-added an ADR index six days after removing it for conflicts. |
| Machine output committed to the code branch | It dominates checkout size or history. **[Seen failing]**: Hexalith/Hexalith.EventStore removed evidence packets of 56,916 files and 7.4 GB. | An orphan evidence branch, **[Seen]** in kunchenguid/no-mistakes: [playbook 09](09-a-new-file-for-everything.md). |
| A packaged method's full ceremony | You cannot name a reader for each part. **[Seen failing]**: nick-boey/Homespun removed Spec Kit about 22 hours after installing it. | Keep the one piece with a reader: [playbook 16](16-packaged-methods-and-practice.md). |
| Daemons, unattended loops, tracker syncs, blocking gates added in advance | They fail on their own account. **[Seen failing]**: graphty's githerd daemon; Dicklesworthstone/asupersync dropped its tracker two days in, after a `bd sync` commit deleted all source files; gastownhall/gastown's plugin flagged live sessions as zombies. | Fewer layers (section 3, step 5); a gate that runs the real tool or no gate (seen once: hatter6822/seLe4n's rule). |
| Team controls on a solo project | The one person cannot meet them. **[Seen failing]**: Hexalith.EventStore ("With one person, none of these can pass"), jasperfordesq-ai/Project-NEXUS, jsse. | A control the owner can meet: [playbook 17](17-alone-or-in-a-team.md). |

### Which situation are you in?

Nothing yet, or about to adopt something: section 2. The wrong thing is in place: section 3, steps 1 to 5. Something that worked has drifted: section 3, steps 1, 3 and 4. Thinking of starting over: section 3, step 6. It works and must stay so: section 4.

## 2. Set it up from nothing

The chapter observes drops and tests no adoption method, so most of this section is **[Proposed]**.

### Step 1. Screen a practice before adopting it

**[Inferred]** from the chapter's closing questions: what reads this, and when? When I stop feeding it, what will its files go on saying? Is it a copy of something that already has a home? The first question rests on a **[Seen]** pattern in several owners: a practice lasted while something already running read or produced its output (elie222/rakazo, rue-language/rue and peterjpitcher/the-anchor-management-tools). The chapter's list also says "beads" without naming an owner or practice, so this page leaves it out. Limit: Hexalith's evidence packets and Nomi's ledger had readers and went anyway.

Put the answers at the top of the practice's own file, hook or workflow, in the change that adds it (**[Proposed]** shape):

```
Practice: <name>   Adopted: <date>   Keeps it true: <who or what>
Added because: <the specific loss or failure; "in case" is a reason to wait>
Read by: <a check, hook, command or person, and the trigger>
Upkeep per change: <what must be edited; does every change edit the same file?>
Duplicates: <the existing home of the same information, or "nothing">
Review on: <event or date>    Drop if: <condition, written now>
Remove with it: <files, instruction lines, hooks, templates that mention it>
```

### Step 2. Tell the agent, where it reads

**[Proposed]**. Agents add templates, hooks and gates as readily as people. Put this in the session-start instruction file, with a "practice record attached" field in the pull request template:

```
Do not add a recurring duty, log, status file, template, hook, gate or command without
filling in the practice record (<path to record template>) in the same change. If you
cannot name something that already runs and reads the output, say so and ask first.
Do not add a file every change must edit. When you remove a practice, remove every line
that mentions it and add an entry to <retired practices file>.
```

Check it by reading the next pull requests that touch instruction files, hooks or workflows: is the record there?

### Step 3. Add narrow controls after a specific loss

**[Inferred]**: narrow controls added after a specific loss tended to stay; broad machinery added in advance (graphty's landing systems, Hexalith's seals, Nomi's paperwork gates) tended to go. Seen after a loss: branch protection after five force-reset losses (williamblair333/Uncle-J-s-Refinery). Narrow controls drift too: seLe4n's rule against session URLs in commits held from May to July, then the commits returned.

Waiting means paying the loss. **[Proposed]**: for losses that destroy work (a deleted source tree, a force-reset), add the narrow guard first. The chapter reports protections that arrived after a loss and none added before one.

### Step 4. Trial it with an exit

**[Proposed]**; the seen part is that some adoptions were short (aqm857886159/Nomi's ledger after six days, nick-boey/Homespun's Spec Kit after about 22 hours, rakazo's feature map the same morning); others lasted longer (AntaresAndBharani/crosstrainingapp's Spec Kit, about six weeks). Set the first review in days to weeks. Install it so removal is one change: files in one directory, instruction lines in one section marked "trial until `<date>`", no other file referring to it. If the decision rests on a number, measure it during the trial.

### Which way to go when

| Your situation | Go this way | Backing |
|---|---|---|
| Solo, young project, one agent at a time | One practice at a time, each with a record. Skip team-shaped controls. Favour status computed from something that changes anyway. | **[Seen]** that solo owners dropped team controls (three owners); skipping them from the start is **[Inferred]**. Counter: Uncle-J, a solo project, added branch protection after losing work. One at a time is **[Proposed]**. Computed status outlasted typed status in rue, jsse and air-action-sports (**[Seen]**), but computed numbers go stale too. |
| Several agents landing in parallel | No file every change edits; per-item files, fragments or derived values from day one. | **[Seen]** after conflicts in several owners; starting that way is **[Inferred]**. |
| A second person or outside contributors arrive | Re-screen team controls; they fit again when others share the branch ([playbook 17](17-alone-or-in-a-team.md)). | **[Seen]** once: gastownhall/beads moved crew agents from pushing to main to pull requests. |
| You want a loop, daemon or pipeline | Start with a checklist skill and no daemon; add section 4's heartbeat. | **[Seen]** in one repository over weeks: graphty's round skills say "no daemons"; the simpler setup still needed watching. |
| Many practices already in place | Do section 3, steps 1 and 2 before adopting anything new. | **[Proposed]**. |

## 3. Repair what has already drifted

### Step 1. Inventory what you carry (delegate the search)

**[Proposed]**. Read yourself the session-start instruction file and the templates, hooks and workflows it names. Delegate the history search to a separate agent:

```
Task: inventory the recurring practices of this project. Read-only: edit, delete, archive
or stamp nothing, and run nothing that changes state.
Scope: <instruction files>, <templates>, <hooks>, <CI workflows>, <directories of plans,
logs, status files or records>.
For each practice (duty, template, log, status file, gate, hook, command, tracker):
1. Give every file and line that defines or mentions it.
2. Find the change that added it and the one that last touched it. Quote the stated
   reason; if none, write "not stated". Do not guess a reason.
3. Name what reads its output and on what trigger. Judge by what runs, not by what files
   claim. If nothing, write "no reader found".
4. Say whether it duplicates another file, and whether its files still describe it as
   live although untouched since <date>.
Output: one table: name | defined in | added (date, reason) | last touched | reader and
trigger | duplicates | state: live / dormant / dropped silently / unclear | not checked.
Do not recommend retiring anything.
```

Read the "dropped silently" and "no reader found" rows yourself, and check three rows by hand. Ask the owner about every "unclear": readers can be people, and gitignored practices are invisible.

### Step 2. Decide per practice

**[Inferred]** from the mechanisms in [15, why things get dropped](../guide/15-tried-and-dropped.md#why-things-get-dropped).

| What the inventory shows | Move | Backing |
|---|---|---|
| A reader exists and upkeep fits the rate of change | Keep. | The reader half is **[Seen]** (section 2, step 1); "upkeep fits the rate of change" is **[Inferred]** by the chapter from Hexalith's and Nomi's cases. |
| No reader, nothing broke | Retire, and write when it may return. | Seen once: rakazo's removal said "It can come back when something actually uses it"; it returned two weeks later tied to an active port. |
| A blocking check costs more than it catches | Make it advisory, or delete it. | Nomi made its documentation gates advisory on 2026-10-01; saurabhav88/EnviousWispr removed nightly runs after "no confirmed real defect" since 2026-09-16. No outcome is reported for either. Disputed: [playbook 13](13-cannot-read-everything.md). |
| Its phase ended | Retire it as done, and say so. | Seen once: zudolab/zudo-doc retired a parity harness as "obsolete after the cutover". The evidence rarely tells a finished phase from fatigue; ask the owner. |

If it was added after a specific loss, keep it or replace it with an equal narrow guard first (**[Inferred]**, section 2, step 3). Drops reverse: gastownhall/beads removed release-gate records as having "no readers here", then re-added 31 files between 2026-07-23 and 2026-09-08 and has written none since. Write the condition for returning.

### Step 3. Retire it in one change, with a record

**[Inferred]**: silent drops left files asserting old state, and a few repositories wrote their own retirement records (the chapter lists seven; their effect is unmeasured). In one pull request:

1. Remove the machinery: hooks, workflows, commands, templates.
2. Strike every line that tells an agent to follow it, in every instruction file, README, roadmap and template (`git grep -n "<name>"`).
3. Deal with its files by kind (**[Proposed]** as a rule; the examples are seen).
    - Copies of state (counts, claim files, run output, evidence packets): delete; history keeps them.
    - Records that hold decisions, lessons or findings: move the findings to the one place still read, then archive or delete. skyoxu/lastking replaced decision logs and plans with one debt register but left the old files marked `active`; do not copy that part.
    - Files you cannot delete yet: stamp a dated banner on top, as Dicklesworthstone/beads_viewer did on eight old plans and analyses ("Status (2026-09-02): historical ..."). Banners are prose and can go stale like any other.
4. Write the record (**[Proposed]** shape):

```
## Retired practices (newest first)
- <practice>, retired <date>.
  Why: <reason, or "not recorded">.   Replaced by: <what, or "nothing">.
  Removed: <files, hooks, commands, instruction lines>.
  Do not re-add unless: <condition>.   Not worth re-creating: <what, and why>.
```

Choose where it lives by volume. One practice: a note beside the removal, as zudo-doc left ("do not re-add one", with the reason). Several: a list file, as in singlepagestartup/singlepagestartup's `.claude/REMOVED_COMMANDS.md` and sirix's `spec/RETIRED.md`. A setting that must not be reused: a tombstone in code, as no-mistakes keeps. **[Proposed]**: add one line to the session-start file pointing to the list.

What not to lose: the reason (commit messages often said only "remove X"), open follow-ups inside the files, and what the practice was added to prevent.

### Step 4. Sweep what still refers to it (delegate)

**[Proposed]**. After the retirement merges, repeat the residue checks from section 1 and hand the wider search to an agent:

```
Task: <practice> was retired (see <entry in the retired list>). Find everything that still
refers to it. Read-only: report, do not fix.
Search for its names, paths, command and hook names, and phrases that point at removed
things ("CI enforces", "run <command>", "see <file>"), in instruction files at every level,
READMEs, roadmaps, plans, templates, workflows, scripts, code comments, generated files.
Output: file | line | the sentence | still true (yes / no / unclear).
```

Read the "no" rows yourself and fix them in one follow-up. Repeat after a few weeks.

### Step 5. Replace layers, not automation

**[Inferred]**: told in detail for one repository (graphty), named for four more (tsz, asupersync, gastown, Runfusion/Fusion) in the chapter, observed over weeks, not years. After six landing systems graphty kept the loop skills, the gates and the agent identity and removed layers (inferred from what remains at HEAD). Its decision record had named the earlier failure: "we are just adding more mechanisms on top". The simpler setup still needed watching: about 45 agent PRs sat red or conflicting for one to five days, and an expired loop went unnoticed for four days.

**[Proposed]**: list the layers between a change and its landing, and write the failure each causes. Remove the failing layer; before adding a mechanism on top, write which layer is failing. Change one layer, then give it a stated window (no evidence shows slower change would have helped).

### Step 6. Restart or repair

**[Inferred]** from five restarts (ZeromatterOSS/slug, wdcossey/Avonic, storytold/artcraft, voonhous/crforge, tsz), all under six months old ([15, restarts](../guide/15-tried-and-dropped.md#restarts)).

- **[Proposed]** Ask first whether the problem is a practice or the code. A practice problem is steps 2 to 4, not a restart.
- **[Inferred]** Restart only if you can name, in writing, properties that cut across the whole: Avonic's post-mortem says v1 "cannot be incrementally fixed into meeting" its goal; crforge named three that "cut across all of `GameEngine`"; tsz also wrote down why.
- **[Inferred]** Keep the old state reachable, as two restarts did: crforge tagged `original-engine-final`, and artcraft's old history survives on `origin/main-historical`. Avonic started v2 on an orphan branch, but the chapter says it discarded v1.
- **[Inferred]** List what must not be imported without redesign, as slug's plan does, and carry only the notes a current reader needs (slug's went from 133 files to 12). **[Proposed]** Screen every practice you would carry over (section 2).
- Count the cost: Avonic discarded v1, crforge removed its old engine in nine PRs on one day, tsz froze main.

## 4. Keep it from coming back

- **Review on an event, early.** **[Proposed]**. Use the record's "Review on" line and ask the three questions again. Make the first review weeks away: 8 of 10 GSD adopters stopped its phase work after a day to about four and a half months.
- **Retire what you stop feeding, the same day.** **[Inferred]** from the pattern that abandoned files keep asserting old state ([01, I11](../guide/01-underlying-ideas.md)).
- **Cap what you carry.** **[Proposed]**: choose a number of recurring duties, gates and instruction-file sections, write it down, and retire one for each addition past it. The chapter gives no number.
- **Judge gates by what they caught.** **[Inferred]** from Nomi's audit (63 of 226 red runs) and EnviousWispr's removal after about four weeks with no confirmed real defect. Removal is not the only answer: rakazo's check blocked merges only on day one, yet nearly all of the fall in missing features came after it became a report.
- **Watch the automation that replaced the old layers.** **[Inferred]**, the reverse of graphty's failure: add a heartbeat, a check that tells you when an unattended loop stops or agent PRs sit red, so you do not learn it from a drop in token use.
- **Signals it is coming back.** **[Proposed]**: practice files unchanged while code changes; instruction files naming things that do not exist; the same process changed again within weeks; a rising share of process commits; red runs from paperwork gates; repeated conflicts on one shared file.

## Where this advice is weak

- **No comparison, and reasons mostly missing.** Nothing contrasts repositories that kept a practice with ones that dropped it under similar conditions, and no verified study tests abandonment directly. The chapter counted 109 lines saying "not stated" or similar and 152 resting on a reader's inference, so the screen in section 2 rests on reasons the chapter calls mostly missing.
- **A finished phase looks like fatigue.** zudo-doc's parity harness and tsz's ownership lanes ended with their phase. The screen may wrongly discourage a practice useful for a phase; adopt it for the phase and plan its retirement.
- **A reader is not enough.** Hexalith's packets and Nomi's ledger had readers; the cause is inferred from those two cases.
- **Narrow after pain, broad in advance.** An inference from a handful of repositories, with counterexamples: seLe4n's rule held about three months; Project-NEXUS softened its ban on separate checkouts about seven weeks after making it. The early guard in section 2, step 3 was not tested.
- **Three disputes.** The drops show one side of whether gates should only increase ([playbook 13](13-cannot-read-everything.md)), whether documentation should be tested ([playbook 08](08-documents-drift-from-code.md)), and whether agents should work in separate checkouts or one ([playbook 12](12-work-badly-sized-or-handed-out.md)). This page takes no side.
- **Records and restarts.** Retirement records are the repositories' own invention, with no measured effect on agent mistakes, and banners go stale. Restarts have no outcome yet.
- **Seen once.** Uncle-J's measured memory store and rakazo's 0-of-18 trial rest on one repository each. Gitignored practices cannot be seen, and repositories sharing an owner count as one source.
- **Most of this page is [Proposed].** The checks, records and briefs are this page's own design; the chapter shows the drops, not these remedies.

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): hand-kept status.
- [03. Things I put off disappear](03-deferred-things-vanish.md): pull open follow-ups out before archiving.
- [04. Over months I lose the thread](04-losing-the-thread.md): the owner's attention, which a landing pipeline's machinery consumed.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): residue is document drift.
- [09. There is a new document for everything](09-a-new-file-for-everything.md): machine output.
- [10. The instruction file keeps growing](10-instructions-keep-growing.md): copies of one rule.
- [12. Work is the wrong size, duplicated, or lost](12-work-badly-sized-or-handed-out.md): files every change edits.
- [13. I cannot read everything](13-cannot-read-everything.md): gates and trust.
- [16. Packaged methods and practice](16-packaged-methods-and-practice.md): which parts of a method last.
- [17. Working alone or inside a team](17-alone-or-in-a-team.md): team controls.
