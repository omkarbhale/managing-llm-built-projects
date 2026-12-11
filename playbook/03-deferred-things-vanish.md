# Playbook 03. Things I put off disappear, or pile up

Evidence and cases: [guide chapter 03](../guide/03-deferred-things-vanish.md). This page is the practical side: how to tell whether deferred work is vanishing or piling up, how to give each deferral one home and a way back, how to repair a gap or a pile, and how to keep it from returning. A deferral is work knowingly left for later: a follow-up named in a pull request (PR), an out-of-scope line in a plan, a known gap, a TODO. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Give each deferral a line where it is written and an item in one live tracker where work starts, and link the item on the line. **[Inferred]**: a "Deferred" section is seen (spec-kitty/spec-kitty, saurabhav88/EnviousWispr) but failed as the only record (storytold/artcraft, 2389-research/orrery). [Chapter](../guide/03-deferred-things-vanish.md#name-the-leftovers-in-a-fixed-section-then-move-each-one-to-where-work-is-picked-up).
- Keep one tracker; ban parallel lists and bare code markers. **[Seen]**: items stay findable, not necessarily worked; whether to ban code markers is disputed (see "Where this advice is weak"). [Chapter](../guide/03-deferred-things-vanish.md#one-live-tracker-with-parallel-lists-and-bare-todos-banned).
- Give items with a natural trigger a way back that something already running checks. **[Seen]** in two clean successes (EmpiricaAI/empirica, elie222/rakazo); it lapsed when a project went quiet (Runfusion/Fusion). [Chapter](../guide/03-deferred-things-vanish.md#a-way-back-a-date-trigger-or-condition-checked-by-something-that-runs).
- Clear a pile only with a reason and a target per item. **[Seen]** in one repository (EnviousWispr); silent bulk closes lost live items in gastownhall/gastown. [Chapter](../guide/03-deferred-things-vanish.md#sweeps-reconciling-lists-against-the-code-and-bulk-closes).
- Limit what may become a deferral, and make agents report scope cuts. **[Seen]** the limit, days old, and it capped volume without showing yet that closure improved (storytold/autocraft); the report rule is **[Inferred]** from bulletbiter99/air-action-sports, where scope cuts hid behind deferral language. [Chapter](../guide/03-deferred-things-vanish.md#keep-deferrals-out-an-admission-bar-a-cap-or-a-ban).

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

A "yes" means you have the problem. Where a check needs a threshold, choose one and write it down.

| Check | A "yes" means | Backing |
|---|---|---|
| Do your last merged PRs say "follow-up", "deferred" or "separate PR" with no tracker item naming it? | Deferrals vanish at the PR. | **[Proposed]**; symptom **[Seen]**: storytold/artcraft's PR #2043 left 29 files in the tree for two months, and no title among 894 issues and 2,178 PRs mentions them. |
| In plans and specs, how many follow-up bullets cite an item or say done, shipped or superseded? | Almost none: the lists are write-only. | **[Proposed]**; symptom **[Seen]**: lraulin/planner has 447 follow-up bullets in 151 frozen plans, 10 containing done, shipped or superseded. |
| Sort the tracker by last activity. Are many open items untouched past your threshold? Are far more opened than closed in a month? | Nobody works from it; it only grows. | **[Proposed]**; symptom **[Seen]**: 534 of quarto-dev/q2's 1,063 open items untouched for 90 days; AntaresAndBharani/crosstrainingapp's review bot opened 97 `tech-debt` issues from 2026-10-23 and closed none. |
| Check ten open items against the code. Is any already done? | The list overstates what remains and will stop being trusted. | **[Proposed]**; symptom **[Seen]**: crosstrainingapp #620 asks to replace a colour that commit `3956f7a` removed. |
| Read recent agent reports. Does any say "deferred" about work you asked for? | Agents cut scope to finish. | **[Proposed]**; symptom **[Seen]**: a bulletbiter99/air-action-sports milestone was declared closed through "per-batch scope reduction with deferral language". |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A "Deferred" section in a PR, or follow-ups in a frozen plan, and nothing else | It is the only record. **[Seen failing]**: artcraft, orrery, and planner's frozen specs, whose follow-ups nothing marks when done. | Keep the section; link a live item on each line (section 2, step 3). **[Inferred]** |
| A review bot filing into the tracker with no closing path | The tracker only grows. **[Seen failing]**: crosstrainingapp; storytold/craft-libs has 167 of 176 bot issues open. | A filing bar and a closing path (section 2, steps 1 and 6). **[Seen]**, one repository, weeks old: autocraft closed 165 of 317 follow-ups as completed, 62 as not planned (noise and owner triage are the cost). |
| A second list: a TODO file, a "later" file, a second register, bare TODO comments | It competes with the tracker. **[Seen failing]**: hatter6822/seLe4n calls a second register "how the first divergence happened". | One tracker; markers cite an item or are banned. **[Seen]**: jeffreyp/goread2, seLe4n, rakazo (seLe4n's register still leaked 13 open bot issues). |
| A date or condition in prose | Nothing checks it. **[Seen failing]**: seLe4n's "(closure: the PR after v0.34.48)" is still open at v0.37.129; the manifest of gastownhall/beads said "The next docs health check executes the deletion", and all 11 files remain. | A test or sweep that reads the field (section 2, step 4). **[Seen]**: empirica, rakazo. |
| A PR, issue or plan closed on a partial result, remainder in a comment or an umbrella | The remainder sits in a closed item. **[Seen failing]**: kenn-io/msgvault #1002; climate-federation/legoESM's rows moved to an umbrella that closed after 13 days. | File the remainder as its own live item before closing (section 2, step 5). **[Inferred]** |
| A bulk close by age, one reason for all | It closes live items. **[Seen failing]**: gastown reopened five live bug reports by hand. | A reason and a target per item (section 3, step 3). **[Seen]**: EnviousWispr. |

### Which situation are you in?

Nothing yet: section 2. Something exists and is the wrong thing: section 3, then rebuild with section 2's choices. It worked and has gone stale or piled up: section 3 from step 1, then section 4. It works: section 4.

## 2. Set it up from nothing

Templates below are **[Proposed]**, assembled from seen parts; each step says which part is seen. No study compares outcomes with and without any of them.

### Step 1. Pick the one home, by project shape

| Your situation | Go with | Backing |
|---|---|---|
| Small, solo, one agent landing at a time | The PR "Deferred" section with a link per line, and one tracker you already use (issue tracker, task database or numbered register file). No schedules or bots yet. | **[Proposed]**: the chapter has no comparison by size. |
| Several agents in parallel, many items a month | One tracker, each item linked to the one that found it, a filing bar and daily cap, a scheduled groom (section 4). | **[Seen]**: q2 links 1,296 of 3,147 items to their source; capture held, closure did not. The bar and cap are **[Seen]** in autocraft only, days old. The groom is **[Proposed]**. |
| A bot or reviewer files follow-ups | A filing bar, a `Location:` line per item, and a groom step that closes an item with a verdict citing path and line when a later change did the work. | **[Seen]**, one repository, weeks old: storytold/autocraft. Cost: noise, and owner triage (62 follow-ups closed as not planned on 2026-12-07). |
| Already built, with follow-ups inside plans and specs | Lift them first (section 3), then apply the rest. | **[Seen]**: seLe4n's PR #906 lifted obligations from 11 plans. |
| A team | The tracker the team already reads, and step 5's line in the PR template. See [playbook 17](17-alone-or-in-a-team.md). | **[Proposed]**: no team-specific evidence in the chapter. |

### Step 2. Write the rule where agents read it

Put it in the session-start instruction file, read before any work. Repeat it in the PR template (step 3) and closing template (step 5), where the deferral happens.

```
## Deferred work
- Deferred work lives in <tracker> only. No TODO lists, "later" files or chat notes.
- A code marker must be TODO(<item id>) for an item that exists. Otherwise do the real fix
  in this change, or file an item and leave no marker in the code.
- Anything left out of a change goes under "Deferred" in the PR or plan, with an item link.
- If you cut scope to finish, say so in the first lines of your report and file each cut.
  Never present a cut as the owner's decision.
```

Wording **[Proposed]**. Seen parts: goread2 bans other tracking methods, and rakazo's rule is "Do the real fix in this change, or open an issue and leave no marker in the code", enforced by a `no-hedge-comments` ratchet (**[Seen]**). A check that fails on a marker with no item ID is **[Proposed]**.

### Step 3. Put a "Deferred" section in PR and plan templates, with links

```
## Deferred
"None", or one line each: <what is left> | not here because: <reason> | item: <link>
File the item before opening this PR. "Follow-up needed" without a link does not count.
```

- **[Seen]** the section in use (adoption, not outcome): spec-kitty requires "## Deferred" in every PR body; EnviousWispr's "Known limits" is in 38 of 100 sampled late-November and December PR bodies, against 3 of 100 in August; 405 of q2's plans carry a deferred or follow-up heading. Cost: a few lines per change.
- The template wording and the link on every line are **[Proposed]**: EnviousWispr's template says "the later PR or plan step that owns it, if any", so a line may have no owner. So is a check that fails on a missing section or an unlinked line.
- In plan templates, require each follow-up to be filed as an item when the follow-up list is written, not left in the plan. **[Inferred]**: q2's plan headings say "file follow-up strands at execution end", and in the one plan traced end to end the items did become tracker items; planner's frozen specs, whose follow-ups nothing marks when done, show the cost of leaving them in the plan.

### Step 4. Give each item its fields and a way back

```
Title:           <what is left, one line>
Left by:         <PR, plan or issue that deferred it>
Why not now:     <reason>
Comes back when: <date | release | condition | owner decides>
Checked by:      <test, sweep or job that reads the line above | none>
Location:        <file and line, if any>
```

Put these fields in the tracker's item template or issue form, so every new item asks for them. Shape **[Proposed]**; seen parts are EnviousWispr's "what it is, why it is not fixed here" and autocraft's `Location:` line. Choose the way back by the kind of deferral:

- **A review date and a test that fails when it passes.** **[Seen]**, one owner: empirica; 14 documents hit their date on 2026-12-01 and were decided the next day.
- **A workaround tied to a release.** **[Seen]**, one owner: rakazo's `compat-shim(after vX.Y.Z)` fails a test once two releases pass. Both successes land on work the maintainer already does.
- **A test-visible state:** refusal that records why, expected failure with an item ID, skip with an issue link. **[Seen]**: voonhous/crforge, rue-language/rue, zudolab/zudo-doc. Test-visible behaviour only; crforge's 70 refused team battles left tracking when its data version changed.
- **No natural trigger** (design questions, performance ideas, UI work, which crforge's reader found "end up in PR prose or the private queue"): write "none" and rely on the groom. **[Proposed]**; the gap is seen, the handling is not.

### Step 5. Carry the remainder when anything closes

In the closing template (PR description or task close note):

```
Fixes #<item>  only if this resolves the whole item.
Otherwise: Part of #<item>. Left: <what is left>, filed as <new item link>.
```

- **[Inferred]** the form, from three repositories that use it (no outcome is recorded for the first two): storytold/.github's PR template carries a "Part of #N." line; graphty-org/graphty-monorepo's job files the rest as a new issue with `Refs #<parent>`; seLe4n archives a plan only once its obligations are rows in its register. The chapter infers it holds when the successor is a live item a tool can follow.
- **[Seen failing]** the rule without a check: erpvarsha-star/forge-os-trial wrote "lift every hit" and did not follow it. rue-language/rue found that "'Part of' PRs strand their issues", which is why the template files the remainder as its own item and does not leave it on the parent.
- The template wording, and a check before a plan is archived or an umbrella closed that every unchecked box or follow-up line names a live item: **[Proposed]**.

### Step 6. Set an admission bar and a scope-cut rule

```
File a deferral only if: the problem is checked in the code and has a visible effect; it is
not wording, style or a test-only gap; no open item names it; today's count is below <cap>.
Otherwise note it in the PR text and do not file it.
```

- **[Seen]**, one owner, days to weeks old: autocraft's "filing bar", deduplication and a cap of 15 a day. Filings fell from 113 on 2026-12-05 to 15 a day (the cap itself) on 12-08 and 12-09. Cost: low-severity findings are "only noted ... never filed". Put the text in the reviewer's or bot's own instructions as well (**[Proposed]**).
- **[Seen failing]** a ban nothing checks: air-action-sports' ban on "deferred" language covered one milestone; Escherbridge/fractalengine's "NO deferrals allowed" covered slice results while tests stayed deferred to a final sweep that was skipped.
- The template wording is **[Proposed]**. The bar suits a project whose main problem is volume. **[Inferred]**

### Step 7. Items waiting on the owner

Mark them apart (a label such as `needs decision`) with the question, and review them in one view at a fixed time. **[Proposed]**. Expect them to stay open longest (**[Inferred]** from item ages across at least ten repositories: kunchenguid/no-mistakes resolved about 10 of 90 held decisions, and storytold/wordcraft has 299 open `needs decision` issues). Only zudo-doc's queue was seen drained: periodic sweeps closed all 94 of its `needs-decision` issues, but the label has been rarely seen since October. See [playbook 04](04-losing-the-thread.md) and [playbook 06](06-decisions-do-not-stick.md).

## 3. Repair what has already drifted

### Step 1. Stop new loss, then measure

**[Proposed]** order: put section 2 steps 2, 3 and 5 in place before cleaning, or the pile refills. A one-off sweep did not hold in q2: an audit on 2026-07-27 cut 55 in-progress items to 3, and four months later 182 were in progress (**[Seen failing]**). Then run the checks of section 1 on small samples yourself, and list every place a deferral lives: trackers and old exports (rue left 258 issues of its old tracker on a branch not on the remote), PR bodies, plans and specs, TODO files, code markers, skipped tests, closed issues whose comments say "stays deferred". You need the list to scope the briefs.

### Step 2. Delegate two investigations

Use separate agents that change nothing. Brief A finds deferrals with no live item:

```
Task: find deferrals that no live item tracks. Read-only: do not edit, close, file or move anything.
Scope: <PRs merged since <date>; plan and spec files under <paths>; issues closed since <date>;
code markers and skipped tests under <paths>>.
Read: sections headed Deferred, Out of scope, Follow-ups or Known limits; closing comments that
say "stays deferred"; TODO, FIXME and HELD markers.
For each deferral: quote the line and where it is; search the tracker, open and closed, for an
item that names it and record the query; check <integration branch> at <commit>.
Output: a table: id | quote | where | tracked as (item or "none") | state in code (done / open /
premise gone / cannot tell) | evidence. End with counts per state. Write "cannot tell" rather
than guess. Do not list a deferral you cannot quote.
```

Brief B, same read-only rules, goes to a second agent for the open pile: for each open item, a verdict (done, still open, premise gone, duplicate of an item you name, cannot tell) with evidence at the integration branch and a commit you name, the command behind it, and a proposed action. A later comment saying "done" is not evidence.

Read yourself: the counts, every "none" and "cannot tell" row, ten random rows per state, and every proposed close of a bug or of an item waiting on you. Rerun a sample of its commands. Leave the item-by-item search to the investigator. Briefs **[Proposed]**; seen part: exponential-im/exponential triaged its old tracker's 148 unclosed issues against the code (53 moved to new tickets, the rest shipped, superseded or duplicates).

### Step 3. Act on the verdicts, in batches, with a reason each

**[Proposed]**: file an item for each vanished deferral still wanted and link it from its source line. Close done items and items whose premise is gone, naming the commit, PR or ruling. Close duplicates with a pointer to the canonical item. Keep open items and fill in the fields of section 2, step 4. Put "cannot tell" items on the owner's list.

The form is **[Seen]**, one owner: EnviousWispr closed 119 issues as not planned on 2026-10-17, 53 on 2026-11-09 and 56 on 2026-11-28, each with a reason ("This close fixed nothing and dropped nothing"); open issues fell from 233 to 76 by 2026-12-09, and the closed set stays searchable. Do not close by age with one reason (**[Seen failing]**: gastown closed 372 items on 2026-02-27, 244 of them with the reason "Stale backlog", and a later reaper run reported "0 closed" while its database recorded 7). Do not put an inactivity bot on deliberate deferrals: Aider-AI/aider's stale bot suits a large public project with many low-value reports (**[Inferred]**).

### Step 4. Handle the rotted artefacts

- **Follow-up lists in frozen plans and closed containers:** lift each open follow-up into a live item first (use Brief A's output), never into an umbrella that will close. **[Seen]**, one repository: seLe4n lifted the obligations of 11 plans (PR #906) before archiving them. **[Seen failing]**: forge-os-trial's archive still holds 29 unchecked items. Then stamp the plan `Follow-ups lifted to <tracker> on <date>; this list is not maintained.` **[Proposed]** More on stamps: [playbook 02](02-cannot-tell-what-is-done.md).
- **Finished or dropped items:** archive with the ID and a dated reason; do not delete. **[Seen]**, though often undermined (next two bullets): empirica ("never deleted, only resolved"), aqm857886159/Nomi (IDs not reused). Keep the archive in the repository: FHFHockey-dev/fhfhockey.com's sits off it, where other checkouts cannot see it.
- **Protect the no-delete rule with a check, and search for each ID before deleting task files.** **[Inferred]**: pmatos/jsse's "Never delete rows" rule did not stop its backlog being deleted through the web interface; gematik/zero-lab deleted 64 archived tasks three days after writing that archiving keeps them, and 13 IDs are still cited and exist nowhere.
- **An old tracker after a swap:** keep an export in the repository and a mapping file (old ID, new ID or "dropped, reason"). **[Proposed]**
- **Stale code markers:** remove one only when its item is filed or its premise is gone. **[Proposed]**
- **Do not lose:** the item ID, the reason, the pointer to the successor, and any owner ruling in comments.

Then run the section 1 checks again and compare with step 1 (**[Proposed]**).

## 4. Keep it from coming back

Routine events:

- **At each PR or plan close:** the "Deferred" section is filled and linked. **[Seen]** for the section; the link check is **[Proposed]**.
- **At each change of tracker, tool or method:** triage item by item and write the mapping file. **[Seen]**, one repository, for the triage: exponential. The mapping file is **[Proposed]**. **[Seen failing]**: Hexalith/Hexalith.EventStore deleted its first deferred-work ledger in a method reset without carrying items over.
- **At each release:** look at what the way-back checks surfaced. **[Seen]**: rakazo's shim failure lands on the release PR.
- **On a schedule you write down:** run the groom. **[Seen]**: EnviousWispr's audited closes recur (three between 2026-10-17 and 2026-11-28); q2's one-off did not hold. A sweep that needed the owner for every item stopped: Hexalith's per-item decisions end on 2026-09-06 after 84 answers (no reason is recorded). Have the groom propose and the owner sample. **[Inferred]** from that stop; no studied repository tried it.
- **Check that your checkers ran.** graphty-org/graphty-monorepo's agent loop expired and "nobody noticed for four days". Fail a check when a sweep's last run is older than its period. **[Inferred]**

Limits and retirement triggers:

- A filing bar and daily cap (section 2, step 6), **[Seen]**, days old. An age limit after which an item is closed with a reason or re-dated by the owner, threshold yours: **[Proposed]**. Re-dating costs: kunchenguid/no-mistakes has 364 hold-marker comments across 90 held items, and its evidence reader found the restamps "add noise rather than reduce the queue".
- **No one reads the tracker.** **[Seen failing]**: exponential left 148 unclosed items in a tracker no session read for five months. If nobody has opened yours within a period you choose, make it the place work starts, or archive it with a pointer.
- **A practice makes more noise than closure.** **[Seen failing]**: compound engineering removed its todo system as "a write-mostly queue"; Fusion's residual-findings practice lasted two days (17 filed findings were fixed within hours in that window). Lift open items first ([playbook 15](15-tried-and-dropped.md)).

How long things held: almost all of this evidence is weeks to a few months old. Fusion's 14-day quarantine ratchet worked while the project was active (entries deleted on 2026-09-09 and 2026-10-02); its next deadlines, 2026-10-13 and 10-19, passed with files still present, and activity stopped on 10-23. Re-date or retire a way-back check on a project that goes quiet (**[Inferred]**). fractalengine's critic log stopped after 2026-11-14, three weeks after its rule of 2026-10-24.

Signs it is returning **[Proposed]**: opened outpaces closed for several weeks; your ten-item sample finds more than a few already done; merged PRs show "Deferred" lines with no link; one reason covers many closes, or items are reopened by hand afterwards; agent reports say "deferred" about work you did not rule on; a sweep's last run is older than its period.

## Where this advice is weak

- **Record everything, or only what someone will do?** FHFHockey wanted every list in one program, and youngbryan97/aura reconciled ten ledgers to "The stranded count is 0", after which its new queue grew to 10,138 lines. Against them: zero-lab's rule that a task exists only because someone will do it, autocraft's bar and compound engineering's removed queue. crosstrainingapp recorded everything in two regimes and failed both times. The chapter says the evidence does not settle it. Section 2, step 6 leans toward a bar; that is an inference, and fits volume problems, not loss problems.
- **A tracker removes parallel lists, not loss.** The chapter infers this from steveyegge/efrit (285 deletions with the reason "cleanup"), goread2 (a re-initialisation dropped records) and Dicklesworthstone/mcp_agent_mail_rust (206 tombstones after a rebuild).
- **Bulk closes and code markers.** "Bulk close" names both gastown's closes by age and EnviousWispr's audited closes. Markers are banned in rakazo, TeFuirnever/Murmur and goread2, allowed with an item citation in q2, seLe4n and rue, and left alone in Aider. No repository compares outcomes.
- **One register or two, in git or outside it.** seLe4n calls a second register "how the first divergence happened"; HadrienT/quant-modeling keeps each deferred list twice on purpose. gastown removed its committed ledger after a CI guard on it blocked all PRs; out of the tree, deferrals become invisible (beads). The evidence picks no side.
- **Dates on owner decisions.** One of kunchenguid's repositories holds a decision as a task with an `--until` date; an issue in kunchenguid/tasks-axi says such a hold "stops being held on its date, so the call becomes ready work"; no-mistakes re-stamps holds instead. All three are one owner's tools.
- **Bot filing.** storytold/wordcraft closed 381 of 566 bot follow-ups as completed; craft-libs, with the same bot, has 167 of 176 open. The chapter does not explain it.
- **Thin evidence.** Bot filing is weeks old, many deferral stores are private, and test-enforced dates appear in two repositories. No repository ran with and without a practice, and no study measures what happens to deferred items. Steps marked **[Proposed]** are this page's own design.

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): a deferral list is also a status list.
- [04. Over months I lose the thread](04-losing-the-thread.md): long lists and the decision queue as load.
- [06. Decisions I made do not stick](06-decisions-do-not-stick.md): deferred decisions.
- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md): shrink-only baselines as deferred failures.
- [09. There is a new document for everything](09-a-new-file-for-everything.md): archives and scattered lists.
- [14. Write the wishes, check the product against each](14-from-wishes-to-checklists.md): a reality check that files an item per gap.
- [15. What people tried and dropped](15-tried-and-dropped.md): later-lists and trackers that were dropped.
- [16. Packaged methods and what repositories actually do](16-packaged-methods-and-practice.md): packaged trackers compared.
