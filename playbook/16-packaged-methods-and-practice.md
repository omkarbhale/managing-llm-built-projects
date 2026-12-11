# Playbook 16. Packaged methods: should I adopt one, trim the one I have, or leave it?

Evidence and cases: [guide chapter 16](../guide/16-packaged-methods-and-practice.md). A packaged method is a published set of templates, commands, skills or conventions that someone installs or copies into a repository. This page is the practical side: how to choose one (or none), adopt it so it can be left again, repair what has rotted, and keep it earning its upkeep. The chapter recommends no method and neither does this page. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Name the problem a method must solve, and what you will see if it does, before you install anything. "No method" is a choice some repositories made. **[Proposed]** (no adopter or study shows a method reducing regressions, drift or rework)
- Keep what is written once; do not rely on what needs upkeep. Opening intent, the per-change folder while hot, project-level context files, and ids with dependency edges lasted; status fields, ticked boxes, archive and sync steps and roadmaps went stale. **[Seen]** ([16, what this chapter covers](../guide/16-packaged-methods-and-practice.md#what-this-chapter-covers); all four families)
- Derive status from something that changes anyway, and scale ceremony to the size of the change. Several method authors converged on both. **[Seen]** as changes the authors made, not as measured results: the chapter reports no outcome ([16, process packs and loops](../guide/16-packaged-methods-and-practice.md#process-packs-and-loops); BMAD v7 went the other way on status and keeps it in the story file)
- Adopt as a trial with a written exit, and wrap the method's instructions in one block you can delete whole. **[Proposed]** (adopters mostly stopped within days to a few months; residue stayed in instruction files)
- When you leave, triage open items against the code first and keep old ids resolvable. **[Seen]** (exponential-im/exponential triaged 148 unclosed issues before deleting its tracker; quarto-dev/q2 kept ids through two moves; rue-language/rue did not, and 1 of 116 citations had a verified mapping)

## 1. Do you have the problem, and is what you have the wrong thing?

You have the problem if you are about to adopt a method without knowing what it must fix, or you run one and its files no longer match the work. Commands for checks 1 and 2 (the last line counts where an id is cited, for section 3):

```
git log -1 --format=%cs -- <method directory or file>
git log -1 --format=%cs <integration branch>
git rev-list --count --no-merges <integration branch> -- <method directory>
git rev-list --count --no-merges <integration branch>
git grep -n "<id prefix>-" | wc -l
```

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| Have the method's files stopped changing while the repository kept changing? | The method is past its burst. Fine if it was a record written once; rotted if it was status. | Check **[Proposed]**. Pattern **[Seen]**: Conductor 10 of 14 adopters, CCPM 10 of 13, ai-dev-tasks 9 of 11 stopped touching its files ([16](../guide/16-packaged-methods-and-practice.md#what-this-chapter-covers); small adopter samples). |
| Do commits touching the method's files make up a large share of all commits? | Weigh that cost against what the files give you; choose a threshold and write it down (the chapter gives none). A share near zero means it is unused. | **[Proposed]**. Seen: commits touching only `.beads` were 27% of non-merge commits in steveyegge/efrit and 3% in quarto-dev/q2 ([16, tracker mechanics](../guide/16-packaged-methods-and-practice.md#tracker-mechanics)). |
| On a sample of five items, does the method's status field disagree with the code? | The field is not status. Stop reading it as status. | Sample **[Proposed]**. Symptom **[Seen]**: "Draft" in 126 specs of monicahq/monica; one spec "Not Started" with 186 of 186 tasks done in meshtastic/Meshtastic-Android ([16, spec-driven kits](../guide/16-packaged-methods-and-practice.md#spec-driven-kits)). |
| Does the instruction file hold a block for a tool you no longer run? | Residue costs tokens every session and may give wrong commands. | **[Proposed]**. Symptom **[Seen]**: rvdbreemen/OTGW-firmware's `AGENTS.md` still holds the old Backlog.md guide (640 lines); exponential-im/exponential imported a 417-line `.taskmaster/CLAUDE.md` for ten months after its tasks were last touched ([16, tracker mechanics](../guide/16-packaged-methods-and-practice.md#tracker-mechanics)). |
| Damage the data on purpose in a way the method's own check should catch. Does it still pass? | The check checks nothing. | **[Proposed]**. Symptom **[Seen]**: CCPM's `validate.sh` "always exits 0" until 2026-11-04. |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| Hand-kept status in the method's files (spec status, state file, plan boxes) | It is read as status and someone must type it. **[Seen failing]**: GSD's `STATE.md`, meant to stay under 100 lines, reached 1,769 in TableTop-Beamer with `completed_plans: 182` against `total_plans: 94`; tasks-axi's list drifted when an agent had to remember. | Derive status from git or disk (Compound Engineering, GSD). **[Seen]** as a change by two method authors; the chapter reports no outcome. See [playbook 02](02-cannot-tell-what-is-done.md). |
| An archive or sync step | It relies on someone remembering. **[Seen failing]**: styler-ai/ProjectAtlas archived 1 of 103 OpenSpec change folders; CCPM's local status and GitHub disagreed in 29 of 46 tasks. | Delete a finished epic after moving its spec or decision to `docs/`. **[Seen]** once: hallfjonas/cerulean-echoes, with sync off. |
| The full chain for every change | Your last five small changes each created several files (check by counting). **[Seen failing]**: simonbrundin/begbot wrote 24 spec folders in six days, one for a "loading-spinner". | A fast path (section 2, step 4). **[Seen]**: four method authors scaled ceremony to the change (no outcome reported). See [playbook 12](12-work-badly-sized-or-handed-out.md). |
| A ledger that only accumulates | Nothing closes or moves items. **[Seen failing]**: BMAD's `deferred-work.md` reached 4,703 lines in allaydesai/Trading-ntrader and 7,248 in Hexalith/Hexalith.EventStore. | A triage event. **[Inferred]**: exponential triaged 148 unclosed issues against the code when it left a tracker (a tracker, not a deferred-work ledger). See [playbook 03](03-deferred-things-vanish.md). |
| A memory bank nothing ties to a commit | It goes stale while sounding current. **[Seen failing]**: nickeprice/TheFishReport's `activeContext.md` grew from 37 to 1,476 lines in four days. Of the long-lived adopters, two reshaped the bank, two let it rot, three deleted it, one kept it. | A checklist run before each commit. **[Seen]** once: u9401066/med-paper-assistant updated its bank in each of 12 months this way; its slower-moving files were rarely touched and its content was not checked against the code. |
| Decision records with a status field and no gate | The status goes stale and no rule is enforced. **[Seen failing]**: MADR's "Confirmation" section filled in 0 of 81 records; mattpocock/skills dropped its Status field. | Binding rules with a CI gate. **[Seen]** once: OTGW, 12 of 311 records binding with a named gate. See [playbook 06](06-decisions-do-not-stick.md). |

### Which situation are you in?

- **Nothing yet, or deciding.** Section 2. "Adopt nothing" is a row in its table.
- **A method is installed and a row above matched.** Section 3, then section 4.
- **A method is installed and the checks pass.** Section 4: set the review events.

## 2. Set it up from nothing

### Step 1. Write the trial note

**[Proposed]** as a form; the reason is seen (adopters mostly stopped within days to a few months). Keep the note where you keep decisions ([playbook 06](06-decisions-do-not-stick.md)), and point to it from the method's block (step 3).

```
# Method trial: <method> (started <date>, owner <name or role>)
Problem it should fix: <lost thread | drift from intent | cannot tell what is done |
  deferred work vanishes | decisions do not stick>
What I will see if it works: <an observation that is cheap to check>
Files it creates: <path> (written once | kept up by <named event>)
Trial ends: <date or event>. Keep only if: <condition>.
If we leave: <what happens to the files, ids and open items; see playbook 15>
```

### Step 2. Which way to go when (by project shape, including "none")

| Your situation | Lean toward | Backing |
|---|---|---|
| Small project, one agent, no recurring pain you can name | Nothing packaged: git history, an instruction file, one issue per unit of work. | **[Inferred]**. Seen: williamblair333/Uncle-J-s-Refinery recorded "No Spec Kit or BMAD"; the storytold organisation (a team, not a small project) runs on RFCs and organisation-wide checks, though its declared shared skill corpus was never filled. The chapter reports no outcome for either ([16, how the methods compare](../guide/16-packaged-methods-and-practice.md#how-the-methods-compare-with-practices-built-without-them)). |
| One person, one feature at a time, approves intent before code | A spec-driven kit; each spec a dated record, or edited in the same change as the code. | **[Inferred]** (the chapter's "suits" lines are inferences). Heavy or light is unsettled: nick-boey/Homespun moved from Spec Kit to OpenSpec in about 22 hours. |
| One owner, many sessions a week, new features, ready to pay tokens and reading time | A process pack with a fast path for small fixes. If tests can judge the work (the chapter's "campaigns that tests can judge"), a loop over a plan with a pass flag per task. | **[Inferred]**. **[Seen]**: BMAD's retrospectives and project-context file lasted where one owner ran many sessions a week; a loop's pass flag survived (mifunedev/agro kept `prd.json`). |
| Existing codebase | Skip the upfront chain; start from the story or epic list. | **[Seen]** once: redhat-cop/vault-config-operator went straight to `epics.md`. |
| Many agents in parallel, one owner or small team, someone reads the ready list | A tracker with ids and dependencies; status written at a fixed event by one writer. | **[Inferred]**. Independent adopters mostly left; jeffreyp/goread2 used Beads from 2025-10-14 to 2026-12-05, its maintainer closing most epics personally; it also lost 21 tombstoned records in a re-initialisation (section 3, step 4). |
| Fix-heavy maintenance | No feature-spec kit. The issue is the unit of work; design decisions go in a record. | **[Inferred]** (kits did not suit bug-fix-heavy work). **[Seen]** once: snicmakino/kolt replaced Kiro specs with an issue-driven flow ("an issue is the unit of work"; design decisions in an ADR). The chapter does not say kolt was fix-heavy or report how the flow fared. |
| A team | Little evidence. See [playbook 17](17-alone-or-in-a-team.md). | Almost every adopter in the chapter is one owner. |

### Step 3. Sort what it creates, then bound its instructions

Before installing, list each artefact the method creates and mark it "written once" or "kept up". For each "kept up" one, name the event that updates it (the change's merge, a closing note); if you cannot, do not create it. **[Inferred]** (from the seen split between the two kinds).

**[Proposed]** placement: put the method's instructions in the instruction file loaded at session start, inside markers. Put rules for starting a change (which kind of change gets which process) in the task or pull-request template the agent fills in when it starts one.

```
<!-- BEGIN method block: <method>, added <date>, trial ends <date or event>. Delete whole with the method. -->
Use <method> only for <kinds of change>. Its files live in <path>.
Do not hand-edit <store or file>; use <command>.
Read an item's status from <source>. Never type status into <file>.
For small changes, see "How much process a change gets"; do not start the method's chain.
<!-- END method block: <method> -->
```

The markers and wording are **[Proposed]**; the harm they prevent is **[Seen failing]** (residue, section 1). Seen ([16, tracker mechanics](../guide/16-packaged-methods-and-practice.md#tracker-mechanics)): trackers that forbid direct edits so one program parses the file held for writes, but readers kept growing second parsers (kunchenguid/firstmate deleted its own awk parser, yet an issue later found a second implementation drifting independently downstream). Backlog.md's pasted guide grew from 118 to 873 lines before a 388-byte nudge replaced it on 2026-12-08; the chapter gives no later history. See [playbook 10](10-instructions-keep-growing.md).

### Step 4. Write the fast path

Scaling is **[Seen]** in four methods: BMAD v6.12.0 ("Build decides how much ceremony a change needs after investigating it, not before"), Superpowers v6.3.0, GSD 1.7.0's Quick Mode, and Research-Plan-Implement ("~40% of tasks get oneshot"). These are changes the authors made; the chapter reports no outcome. The template is **[Proposed]**. Put it in the same session-start instruction file, above the method's block.

```
## How much process a change gets
- <size rule, e.g. one file, no behaviour change>: no spec. An issue or commit message saying what and why.
- <size rule> and up, or touching <area where intent is approved first>: the full chain (<stages>).
- A fix is not a feature: no spec folder. If it changes behaviour a spec describes, edit that spec in the same change.
When unsure which row applies, stop and ask the owner.
```

Editing the spec in the same change is **[Seen]** in memospot/memospot (10 of 27 code commits since adopting OpenSpec on 2026-11-17 also touched `openspec/`, so under a month of history) ([16, spec-driven kits](../guide/16-packaged-methods-and-practice.md#spec-driven-kits)). See [playbook 12](12-work-badly-sized-or-handed-out.md).

### Step 5. Add one mechanical check, then break it

Checks that repositories built on their own records held up: jlevy/squares fails when an open bead sits under a closed parent, OTGW's commit hook rejects a task id with no task file, and EmpiricaAI/empirica lists goals whose status text and completion flag disagree. **[Seen]**, three repositories. Pick rules that fit your records:

```
Fail the check when:
- a record cites an id (task, spec, decision) that has no file or entry;
- an item is closed while a child or dependency is open;
- an item says done and no merged change cites it.
Run it where a failure blocks the change: a CI job or a pre-merge hook, not a reminder. Then copy the data, damage the copy each way, and confirm the check fails.
```

The three rules and the break-it test are **[Proposed]**, because CCPM's validator passed everything (**[Seen failing]**).

### Step 6. If you adopt a tracker, decide where intent lives

**[Seen]**, mixed: tracker only held in goread2 and efrit; elsewhere it did not (q2 kept 1,446 plan files its tracker items point to). **[Inferred]**: tracker only if one person reads and closes the issues; documents for intent if issues must be readable in git or a second person arrives. Write the choice in the instruction file.

## 3. Repair what has already drifted

### Step 1. Stamp what asserts status

Put one line at the top of each spec, plan or state file someone could read as current: "Not maintained. Last checked `<date>` against `<commit>`. Do not infer completion from this page." **[Inferred]**: the chapter says historical specs cost less provided nobody reads them as current, and that neither living nor historical specs were shown to give better results. Pull open follow-ups out first ([playbook 03](03-deferred-things-vanish.md)).

### Step 2. Take the footprint yourself

Run the section 1 commands and list every file, hook, CI step and instruction-file block that belongs to the method. **[Proposed]**.

### Step 3. Delegate the audit

Hand this to a separate session, not the one that wrote the records. **[Proposed]**.

```
Task: audit the records of <method> in this repository against the code. Read-only: edit
nothing, delete nothing, and run no command that rewrites the tool's own store (init, sync,
rebuild, migrate). Work on a scratch copy of the store.
Scope: <paths>, instruction-file text that mentions the method, every check or hook that reads it.
1. For each status field or checkbox (<names>), sample <all | N items; state your rule>. Find on
   <integration branch> at <commit> the merged change or test showing the true state. Record:
   item | field says | evidence says | evidence (commit, file or command you ran, with date).
2. For each path: last commit date and commit count, against the whole repository.
3. For each check the method ships: damage the scratch copy and record whether the check fails.
4. List instruction text naming tools or commands that no longer exist.
5. List items that are the only record of a decision or deferred item.
Output: a table per question, counts at the end, and what you did not check.
```

Read yourself: every row where the field says done and the evidence disagrees, and everything under question 5. Leave the sampling, counting and checking against git to the investigator.

### Step 4. Decide per artefact

| Artefact | Do | Do not lose |
|---|---|---|
| Shipped specs and plans | Stamp as a dated record, or archive with a pointer to the code. **[Inferred]** | Open follow-ups inside them. |
| Tracker records of closed work | Keep readable. Copy the store before any bulk delete, `init`, rebuild or sync. **[Proposed]**. Losses seen (**[Seen failing]**): steveyegge/efrit deleted 285 closed issues with the reason "cleanup"; a `bd init` in goread2 dropped 21 tombstoned records; Dicklesworthstone/asupersync left Beads after a `bd sync` deleted its source tree. | The reasoning on closed items. |
| Instruction blocks, hooks and CI steps of a tool you left, and its decision file | Delete with the tool, or shrink to a nudge (**[Seen]** once: Backlog.md's 388 bytes). Move live decisions to a record you keep ([playbook 06](06-decisions-do-not-stick.md)) first. **[Inferred]** (Agent OS dropped `decisions.md` as "rarely used"). Warning, **[Seen failing]**: after gastownhall/gastown left the git-tracked tracker file, its new CI check rejected the last stale copy, which was "blocking all PRs" until deleted on 2026-03-01. | Any rule still followed, and decisions that exist nowhere else. |

Do removals on a branch and rerun the audit's counts afterwards. **[Proposed]**. Seen, as a warning: on 2026-06-02 Hexalith/Hexalith.EventStore committed "Remove BMAD", deleting 917,873 lines, and reinstalled BMAD 6.8.0 the same day (the chapter gives no reason).

### Step 5. If you are leaving, map before you delete

**[Seen]**: exponential triaged 148 unclosed issues against the code before deleting (53 still-open ones moved to new tickets). q2 kept ids through two moves and carried 1053 of 1053 dependencies through the second. **[Seen failing]**: rue's mapping covered 1 of 116 citations. Hand over this brief **[Proposed]**:

```
Task: before we leave <tracker or method>, map every id it issued to where that work lives now.
Work on a copy of the old store. Do not close, delete, renumber or rewrite anything, and do not
run the old tool's init, sync or rebuild.
Inputs: the old store (<path or export command>); every place ids appear (<paths>); the new home.
1. For each id cited anywhere: id | where cited | old status | new location (link, doc path, or
   "none: dropped, reason") | evidence it covers the item. Write "unverified" where you cannot
   verify. Do not guess.
2. For each open or deferred item, triage against <integration branch>: still needed | already
   done (cite the change) | no longer wanted (the owner decides).
Output: the mapping, a count per outcome, and the ids with no verified mapping.
```

Read yourself every "no longer wanted" and "unverified"; those are your decisions. Then record the retirement ([playbook 15](15-tried-and-dropped.md)) and move status to a derived source ([playbook 02](02-cannot-tell-what-is-done.md)). Adopt no replacement before section 2, step 1 is filled in.

## 4. Keep it from coming back

- **Review at events, not dates.** **[Proposed]**: at the trial's end, at each release, and before you add a second method. Rerun the section 1 checks; choose thresholds and write them in the trial note.
- **Expect weeks to months.** **[Seen]**: rue added Beads on 2025-12-17 and dropped the plugin on 2026-01-02; saurabhav88/EnviousWispr moved to GitHub Issues a month after 70 "bd: backup" commits in five days; lowicz/oncall's trimmed `AGENTS.md` regrew within nine days. Nothing here was seen over years.
- **Read what upstream changes before you upgrade.** **[Inferred]** from changes seen to land on adopters: Agent OS v3.0.0 deleted its agents and workflows; Beads dropped git-tracked JSONL, and users reported "2+ complete database wipes" after its move to Dolt; Taskmaster's open development stopped in April 2026. Copying the store before an upgrade is **[Proposed]**, from the losses in section 3, step 4.
- **Name one person who writes the status and reads the list.** **[Inferred]**: Beads lasted longest with its authors and with one owner (goread2) who closes issues personally; the samples cannot separate the two. For more people, see [playbook 17](17-alone-or-in-a-team.md).
- **Do not switch on novelty.** **[Proposed]**: before a switch, write what the new method fixes that the old one did not. Churn was seen but its outcome was not reported: nick-boey/Homespun moved from Spec Kit to OpenSpec in about 22 hours and replaced Beads with its owner's own tracker within a month; frank-fs/frank uninstalled Spec Kit for Superpowers.
- **Make steps you care about leave a trace.** **[Inferred]**: steps that write no file are invisible (nobody could read from git whether adopters ran Spec Kit's `analyze`), and a skipped step was seen (Agent OS Discussion #325: plan mode skipping the step that saves the spec). Make it write a file a check can read.
- **Retire with a dated ruling.** **[Seen]**: EmpiricaAI/empirica recorded "BEADS retired"; sirixdb/sirix keeps `spec/RETIRED.md`. See [playbook 15](15-tried-and-dropped.md).
- **Cap the method's block and set a retirement trigger.** **[Proposed]**: write a size limit for the method's instruction block in its header, and enforce it with a check that fails, not a periodic run (Backpass's token budget, default 5,000, was a one-off in 6 of the 8 adopters that ran it, **[Seen failing]**). Retire the method ([playbook 15](15-tried-and-dropped.md)) when the trial's "keep only if" condition fails, or when the signals below appear at two review events in a row (choose the number and write it down).
- **Watch for the signals.** **[Proposed]**: method files untouched while the repository moves; status fields disagreeing with the code; injected text growing; small changes creating files; ids that map to nothing.

## Where this advice is weak

- **No outcome measure.** No adopter and no study shows a method reducing regressions, drift or rework. The evidence is about upkeep and decay, not effect.
- **Small samples that lean toward drops.** Mostly 7 to 14 adopters per method; some were chosen because they dropped the method, and eight studied repositories were picked because they changed course. "Most leave" may be overstated; the chapter does not say by how much.
- **Authors' own repositories are in the set** (Beads with gastown and the Dicklesworthstone repositories; kunchenguid/firstmate with tasks-axi, Vision and Backpass). Each group counts as one owner, so "lasts in its authors' hands" partly rests on them.
- **The "suits" lines are inferences** by the evidence readers, and the table in section 2 inherits that. Five methods (Kiro-style specs, CCPM, memory bank, Spec Workflow MCP, Backpass) have no main user in the core set.
- **Team use is close to absent.** Almost every adopter is one owner. The storytold organisation, a team, uses none of the packs, so the "A team" row in section 2 has almost no evidence behind it.
- **Disagreements this page does not settle.**
  - Living or historical specs: memospot and apache/magpie keep editing them; sitkoru/Sitko.Core and l3tnun/EPGStation wrote the rule with six weeks and 17 days of history. Nobody checked specs against code, and neither stance was shown to give better results.
  - Does the agent absorb the method? Agent OS v3 says the tools now do the scaffolding; Spec Kit kept adding steps. A lighter kit is unproven: Spec Kit's `lean` preset was not seen installed, and lcmonteiro/chatinho and dfrojas/yubarta left even OpenSpec.
  - Review rounds: Superpowers v5.0.6 removed reviewer loops, citing "identical quality scores"; Compound Engineering kept its reviewers. Neither side's tests were read.
  - Derived or stored status: Compound Engineering and GSD derive it; BMAD v7 keeps it in the story file. A tracker for a lone owner: EnviousWispr's author said dependency graphs solve a coordination problem teams have; the Beads evidence reader found the clearest fit with one owner or a small team running many agents.
- **Most of sections 2 and 3 is [Proposed] or [Inferred].** The trial note, removal markers, fast-path wording, break-it test, stamp line and both briefs are this page's own design. The idea behind each was seen; the form was not.

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): derived status.
- [03. Things I put off disappear](03-deferred-things-vanish.md): ledgers and follow-ups to pull out before stamping.
- [06. Decisions do not stick](06-decisions-do-not-stick.md): decision records beside dated rulings.
- [05. The product drifts from what I wanted](05-product-drifts-from-intent.md): what spec kits aim at.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): stale specs and memory banks.
- [10. Instructions keep growing](10-instructions-keep-growing.md): injected blocks and budgets.
- [12. Work is badly sized or badly handed out](12-work-badly-sized-or-handed-out.md): scaling ceremony to the change.
- [15. I tried a practice and dropped it](15-tried-and-dropped.md): retirement records and restarting.
- [17. Working alone, or in a team](17-alone-or-in-a-team.md): what changes when a second person arrives.
