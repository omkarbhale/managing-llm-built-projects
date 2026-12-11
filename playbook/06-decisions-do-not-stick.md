# Playbook 06. Decisions I made do not stick

Evidence and cases: [guide chapter 06](../guide/06-decisions-do-not-stick.md). This page is the practical side: how to tell whether decisions are being lost or quietly re-made, where to put them so the next worker reads them, how to repair a project where they have diverged, and how to keep it from returning. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

Terms: a *ruling* is a decision written as a rule for later workers; a *record* is a longer entry for one decision (context, choice, alternatives, status), such as an architecture decision record (ADR); a *copy* is any second place that states the same decision.

## The short version

- Sort your case first: the worker never saw the decision, a stale copy won, an agent decided and nobody ratified it, a deliberate oddity got "fixed", or you changed your mind. **[Inferred]** (the chapter's sorting; [06, why it happens](../guide/06-decisions-do-not-stick.md#why-it-happens))
- Point the session-start file at wherever decisions live. **[Inferred]** (the reverse of failures at Aider-AI/aider, 2389-research/orrery and elie222/rakazo). Write the reason beside the code it governs. **[Seen]** ([06, the reason at the point of use](../guide/06-decisions-do-not-stick.md#the-reason-and-the-decision-id-at-the-point-of-use), several owners)
- Change a decision's text in the same pull request as the code. **[Seen]** (rakazo, one repository, 16 of 17 changes; [06, one current statement](../guide/06-decisions-do-not-stick.md#explicit-supersession-or-one-current-statement-with-history-in-git)). Changing every other copy in that pull request is **[Inferred]**: rakazo's code comments still pointed at a document the decisions had left, and a stale copy cost peterjpitcher/the-anchor-management-tools two audits.
- Mark owner rulings apart from agent defaults. **[Seen]** (Escherbridge/fractalengine, one repository; [06, owner rulings marked apart](../guide/06-decisions-do-not-stick.md#owner-rulings-marked-apart-from-agent-defaults-and-executors-that-stop-at-open-decisions); cost: owner time). Have workers stop at open questions. **[Seen]** as a written rule (rue-language/rue, quarto-dev/q2); the chapter reports no outcome.
- Check what a scan or behaviour test can check. **[Seen]** (rvdbreemen/OTGW-firmware, called OTGW below; [06, enforcing with a check](../guide/06-decisions-do-not-stick.md#enforcing-the-decision-with-a-check-and-the-text-pinning-trap)). Never pin a ruling's wording in a test. **[Seen failing]** (Runfusion/Fusion)

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| In a fresh session that loads only your session-start instruction file, ask what was decided about each of three decisions you remember making, and why. | A wrong answer or "I do not know": the decision is not where the worker looks. | Test **[Proposed]**. Failure **[Seen]**: aider's "No Type Hints" rule is in no committed instruction file, and all 22 return-annotated function lines in `aider/` come from commits attributed to aider itself (a gitignored local file may exist). |
| Open five records marked accepted or proposed. Does the code match each status? | Any mismatch: status is free text nothing checks. | **[Proposed]** check; symptom **[Seen]**: TeFuirnever/Murmur's ADR-007 reads "Accepted" for FTS5 search, removed on 2026-08-15; Dicklesworthstone/mcp_agent_mail_rust's ADR-003 reads "Proposed" though the feature shipped. |
| Take three values or rules that have changed. Search the whole repository, instruction files included. Do all live copies agree? | Two live files disagree: a stale copy can win. | **[Proposed]** check; symptom **[Seen]**: the-anchor's CLAUDE.md kept an old deposit threshold from 2026-08-09 to 2026-09-04, and two audits took it as authoritative. |
| Take the last ten agent-written changes. List any choice the task did not state. Could you have named it beforehand? | Choices you did not know about stand as yours. | **[Proposed]** check; symptom **[Seen]**: rue-language/rue's agent listed its own "Language-design decisions I made under 'the spec is silent'". |
| Search history for things you removed or reversed (`git log -i --grep=revert --oneline`). Did any come back? List five deliberate oddities in the code: does each have its reason beside it? | Someone undid a decision without knowing the reason, or the next agent may. | **[Proposed]** check; symptom **[Seen]**: two agent tasks at Fusion re-added a directive the owner had deleted; bulletbiter99/air-action-sports' D16 warns "It is deliberate". |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A decision folder no instruction file mentions | Nothing sends the worker to it. **[Seen failing]**: orrery (stopped at one ADR), rakazo. | Add the pointer (section 2, step 2). If the folder stalled, ask where its decisions went: at three stalled stores they moved into the instruction file (Dicklesworthstone/frankensqlite, mcp_agent_mail_rust, graphty-org/graphty-monorepo). **[Inferred]** |
| A status field on each record | Nothing checks it. **[Seen failing]**: Murmur; spec-kitty/spec-kitty's four Accepted ADRs that "govern deleted subsystems". | A script that rejects, for example, a ratified record whose body still reads as a draft (**[Seen]**: rue; OTGW has a governance lint and an index check in CI), or drop the field (**[Seen]**: the mattpocock/skills ADR guide deleted it on 2026-11-30 "since it went stale"). |
| Dated rulings in the instruction file that restate a changing value | The value changes. **[Seen failing]**: the-anchor's threshold went 7, 10, 15, 7 between 2026-03 and 2026-12; erpvarsha-star/forge-os-trial's "Payroll math is frozen" stayed while the engine changed five times. | Keep only short, stable rulings that bind every session (**[Inferred]**). Point to the one place a changing value lives. |
| A rule in chat, private memory or a gitignored file | Another session or tool never sees it. **[Seen failing]**: lraulin/planner's budget rule lived only in private memory, so "every other harness started from the opposite default". | Move it into tracked text (section 3, step 7). |

### Which situation are you in?

- **Nothing yet:** section 2.
- **The wrong kind of thing** (rows above): section 3, then rebuild with section 2.
- **It worked and has diverged:** sections 3 and 4.
- **It works:** section 4.

## 2. Set it up from nothing

The templates and steps are **[Proposed]**; each step says which parts the chapter shows. No study compares outcomes with and without any of them. Matching a practice to a project shape (step 1) is **[Inferred]** throughout; the Backing column says what was seen and where.

### Step 1. Choose by project shape

| Your project | Start with | Backing |
|---|---|---|
| Solo, weeks old, one agent at a time | A few dated rulings in the session-start file, each with its reason, and reasons in comments. No record store yet. | **[Seen]** ([06, rulings in the instruction file](../guide/06-decisions-do-not-stick.md#rulings-in-the-instruction-file-dated-with-owner-and-reason)): dated rulings are the most common practice in the sample (about 25 independent owners); cost: a copy per ruling and a growing file (playbook 10); the copies decayed when decisions changed. Skipping the store is **[Inferred]**: many stores stalled at one to five records. |
| Solo or small, months old, some decisions hard to reverse | A record store. Write a record only when a decision is hard to reverse, surprising without context and a real trade-off. Point the session-start file at it. | **[Seen]** ([06, a record store](../guide/06-decisions-do-not-stick.md#a-record-store-that-the-reading-path-points-to)): exponential-im/exponential and uzh-bf/klicker-uzh use that bar (exponential still wrote 101 ADRs); OTGW keeps 311 with lint. Cost: reading; one user reported 68 ADRs at about 205k tokens per pull request for a reviewer reading them all. |
| Several agents writing decisions in parallel | Ids that cannot collide (a timestamp, or the pull request number), or none. Mark who decided (step 6). | **[Seen]** ([06, identifiers](../guide/06-decisions-do-not-stick.md#identifiers-that-survive-parallel-writers)): pmatos/jsse uses timestamps; storytold/craft-contrib numbers by pull request. Collisions came from parallel writers (ruvnet/ruflo: one ADR number claimed by 4 proposals); spec-kitty/spec-kitty's date-sequence ids still collided, with at least seven renumbering commits. |
| A value that changes often | One living statement in one file, edited in place; every other place points to it. | In-place editing **[Seen]**: rakazo, mattpocock/skills, craft-contrib since 2026-12-06. Pointing, not copying: **[Inferred]** from the-anchor. Cost: reasons go to git history, which agents rarely search (jeffreyp/goread2). No evidence on whether this or supersession lasts longer. |
| Something ruled out by trial or measurement | A do-not-reopen list with a way to reopen an entry. | **[Seen]** ([06, do-not-reopen lists](../guide/06-decisions-do-not-stick.md#do-not-reopen-lists-and-reopening-conditions)): smsharma/clax and frankensqlite, two independent owners. Cost: the lists grow (clax's log is 4,386 lines); a verdict can claim more than its evidence. |
| A team, or repositories sharing rules | Read playbook 17 first. | Seen once, in one organisation (the storytold repositories), and it churned: immutable RFCs lasted three weeks, and two accepted RFCs had no implementation as designed a month later. The chapter judges the machinery does not fit a one-person project. **[Seen failing]** in part. |

### Step 2. Tell the worker where decisions are, where it will read it

Put this in the instruction file the harness loads at session start. The placement is **[Inferred]** (the reverse of aider, orrery and rakazo; exponential tells agents to flag a contradiction "explicitly in the PR description"). The wording is **[Proposed]**. Check it by rerunning the fresh-session question from section 1.

```
## Decisions
- Rulings that bind every session are in this file, each with date, who decided, and why.
- Longer decisions are in <decision folder>, indexed in <index file>. Read the entries for
  <area> before you change <area>.
- If your change would contradict a ruling or record, stop and say so in the pull request
  description. Do not change it silently. Do not "fix" anything marked deliberate.
- If you make a choice the task did not state, write "Defaulted: <choice>, because <reason>"
  in the pull request description. It is not settled until the owner ratifies it.
- If a product or design question is still open, do not implement an answer. Ask the owner.
```

Put area-specific rulings in that area's per-directory instruction file, and three fields in the pull request template, where the agent can still act (both **[Proposed]**; climate-federation/legoESM's end-of-task "ASKED / VOTED / UNASKED" list is the nearest seen form):

```
Contradicts a ruling or record? <no | which one, and why>
Choices I made that the task did not state: <list, or "none">
Changes a decision? <no | the ruling or record I updated in this pull request>
```

### Step 3. Write a ruling so it cannot be mistaken for a bug

Seen parts: mcp_agent_mail_rust's "DO NOT REMOVE OR 'FIX' IT", orrery's stated reason, storytold/craft-common-actions' "we revisit this decision" condition. The template is **[Proposed]**.

```
### <short name> (decided <date> by <owner>)
Rule: <one sentence>
Why: <the reason, including what looks wrong but is deliberate>
Do not: <the tempting "fix">
Reopen if: <a condition that would justify revisiting it, or "none">
Enforced by: <a check or test, or "nothing">
```

Keep only short, stable rulings here. **[Inferred]** (the practice failed where decisions changed often or sat in several files). No recorded reopening condition was seen firing.

### Step 4. Put the reason beside the code

**[Seen]** ([06, the reason at the point of use](../guide/06-decisions-do-not-stick.md#the-reason-and-the-decision-id-at-the-point-of-use)): the-anchor cites owner decisions by id in comments (361 source files); Murmur requires tagged rationale comments (577, about 3% of its product lines). Comments rot (exponential, rakazo), and an id whose register was not found in the repository leaves numbers without text (the-anchor), so the id must name a file you can open (**[Inferred]**). The comment form is **[Proposed]**:

```
<comment marker> DELIBERATE: <what looks wrong>. Why: <reason>. Decision: <id or file>.
Reopen if: <condition>.
```

### Step 5. If you keep a record store

Template **[Proposed]**; front matter with status, supersedes and a gate is **[Seen]** at OTGW.

```
# <id>: <title>
Status: proposed | accepted | superseded by <id> | removed
Date: <date>   Decided by: <owner | agent default, ratified <date>>
Context, decision, alternatives rejected: <a few lines each>
Reopen if: <condition>   Check: <test or gate that fails if broken, or "none">
```

Do not number by hand when several agents write (**[Seen failing]**: ruvnet/ruflo's nightly runs guessed numbers and collided). Have a script check status and the index (**[Seen]**: rue, OTGW), or leave status out (**[Seen]**: the mattpocock/skills guide deleted the field).

### Step 6. Mark whose decision it is

**[Seen]** at fractalengine, one repository ([06, owner rulings marked apart](../guide/06-decisions-do-not-stick.md#owner-rulings-marked-apart-from-agent-defaults-and-executors-that-stop-at-open-decisions)): agent-taken defaults tagged `[DEFAULTED]`, owner calls `[USER]`, and "Register entries are never treated as settled until the user ratifies them". The register started with 72 entries; one owner session on 2026-10-13 resolved 64. Cost: owner time and queues (see playbook 04 and the end of this page). Keep a register, one line per decision: id, tag, decision, who and when, ratified date or "open" (**[Proposed]** layout).

Tell workers to stop at open decisions, in the session-start file (the last line of the step 2 template). **[Seen]** as a written rule, with no outcome reported: rue's "Do not independently implement a feature or ADR-gated design that still needs a maintainer decision", and quarto-dev/q2's split between a phase that decides with the user and a phase that executes. If you work alone there are few agent defaults to mark (**[Inferred]**).

### Step 7. Check what a check can check

**[Seen]** at OTGW (one owner, since 2026-04-19 for the deterministic gates): ADR-080 requires each accepted ADR that declares a code-level pattern to have a check within one pull request cycle, or be labelled guideline-level. Coverage stayed partial: 12 of 311 records carry `binding: true` with a named gate. The trap is **[Seen failing]**: Fusion's "Buttons Are Frozen" directive was pinned by an invariants test, and two agent tasks re-added it after the owner deleted it; the anchors were dropped on 2026-06-13 and the ruling became "Tests Assert Behavior, Never Source Text Or Comments". Over-enforcing failed too: kunchenguid/no-mistakes reverted a change that re-checked recorded decisions every round.

Telling an automated reviewer what is settled ("do not flag") is **[Seen]** under two owners (kenn-io/msgvault; kunchenguid/firstmate) and disputed: msgvault's file grew from 4 to 84 lines and one guideline was wrong until 2026-11-01, and the Superpowers method forbids a controller agent from coaching its reviewer subagent. Give each suppression its premise and a pointer to the record, in the reviewer's own instruction file (**[Proposed]**); see playbook 13.

## 3. Repair what has already drifted

Order: stop stale copies winning, find how far things have diverged, get your rulings, collapse the copies, then repair the records.

### Step 1. Stamp what you cannot yet trust

**[Proposed]**: add one line at the top of each unverified record or ruling section: `Not verified against the code on <date>. Check the code and ask the owner before relying on this.` The stake: the-anchor's commit said a file that contradicts the code "invites someone to 'fix' the code back". Dated banners were used once (jasperfordesq-ai/Project-NEXUS put the same banner on 30 files after one audit; the chapter reports no outcome for them). A stamp is not a fix, and copies are missed: at Project-NEXUS an earlier correction reached one file's sibling but "this file was missed" (**[Seen failing]**, copies diverging). List every copy first (`git grep -l '<key phrase>'`).

### Step 2. Write your own list first

**[Proposed]**: from memory, list decisions you made, ones you reversed, and ones you suspect an agent took. Only you know which were yours. Compare with the audit.

### Step 3. Delegate the audit

**[Proposed]**. A separate agent runs it, not one that built the thing. Read lists 1, 2 and 4 yourself; leave finding copies and comparing with code to the investigator.

```
Task: audit the decisions in this project. Read-only: do not edit any file, record, status or
tracker item, and do not fix anything you find.
Read: <instruction files>, <decision folder>, <plan and intent documents>, code comments that
say "decision" or "deliberate", and the history of <integration branch> for <period>.
One row per decision: name | statement | every place it is stated (file:line) | do those places
agree | does the code at <commit> agree | status as written | status you found (in force,
superseded, removed, unclear) | who decided (owner, agent, unknown) | evidence.
Rules: quote the text. Write "unknown" for who decided unless a source names the person. If
sources disagree, report both. Say what you did not read.
Output: the table, then four lists: (1) decisions stated in two places that disagree; (2) records
whose status contradicts the code; (3) odd code with no reason beside it; (4) decisions that
look agent-made with no owner source.
```

Spot-check a few rows against the code.

### Step 4. Rule in one sitting

**[Seen]** at fractalengine: one session resolved 64 entries (14 superseded, 28 ratified as written, 22 decided). For each item on lists 1, 2 and 4, answer: in force, superseded, or never mine. For list 3, say which oddities are deliberate and why. Write each ruling with the section 2, step 3 template. Some items need an action, not an answer (three of fractalengine's four open entries did).

### Step 5. Give each decision one home

**[Proposed]**: for each decision in force, choose one home and make every other copy point to it or vanish. Hand this to a different agent, one pull request per decision.

```
Task: for each decision in the attached list (owner-ruled, in force), make every place that
states it agree with the ruling. One pull request per decision.
Input: <the audit table with the owner's rulings and the chosen home per decision>.
1. Rewrite the home to say exactly what the owner ruled, without rewording the substance.
2. Replace every other copy with a pointer to the home, or delete it. Search the whole
   repository, instruction files in every directory and code comments included, for the key
   figure or phrase, and list every place found, changed or not.
3. Do not delete a record that code or another record cites: amend its status and add the
   superseding pointer. Do not change code behaviour.
```

### Step 6. Repair the records, and keep what matters

- **Status contradicts the code:** append a dated amendment naming the commit, and fix the status line. **[Seen failing]**: gematik/zero-lab's decision-10 kept `accepted` though its helper was deleted; only a later amendment records the change. Dated amendments are **[Seen]** at several owners (pmatos/jsse, storytold/wordcraft, zero-lab, clax, spec-kitty). One method user found that amendments alone left the old text standing above them, so correcting the status line as well is **[Inferred]**.
- **Superseded record:** keep it under its number if code or another record cites it (**[Seen]**: abdelrahmannasr/yadflow, "because code cites them"). Delete it only if nothing cites it and nobody needs the rejected alternative (**[Seen]**: mattpocock/skills, craft-contrib). That joining rule is **[Inferred]**.
- **Stalled or exploded folder:** if it stalled, replace its index with a line saying where decisions now live and keep the old records (**[Proposed]**; the move was **[Seen]** at frankensqlite and mcp_agent_mail_rust). If it exploded (OTGW added 84 ADRs in 2026-11; jsse has 46 files dated within three days), apply the three-part bar and archive the rest behind a pointer (**[Inferred]**; rue's 98 records are judged more than one person can reread). Keep records that carry a check (**[Proposed]**).
- **Never lose** (**[Proposed]**): the reason, who decided and when, rejected alternatives someone may propose again, any id that code cites, and the commit that carried the change.

### Step 7. Pull decisions out of private layers

**[Seen]** ([06, moving decisions out of chat and private memory](../guide/06-decisions-do-not-stick.md#moving-decisions-out-of-chat-and-private-memory)) at planner (since 2026-10-30) and williamblair333/Uncle-J-s-Refinery (since 2026-12-08): rules found in private memory or a chat room were promoted into tracked text. Read your own private memory, chat history and gitignored files yourself; an investigator working from the repository cannot see them. Move each decision into a ruling or comment and mark the private copy. Cost: the always-loaded file grows (quarto-dev/q2's memory policy added 43 lines). No promotion was seen reversed, but the windows are short. See playbooks 09 and 17.

## 4. Keep it from coming back

- **Change the decision and its copies in the same pull request as the code.** **[Seen]** for the decision text: 16 of rakazo's 17 changes to VISION.md and PRODUCT.md arrived in the feature pull request (the chapter reports no check behind it, and three code comments still pointed to the old document). Doing it for every copy, and the template field in section 2, step 2, are **[Proposed]**.
- **Keep a changing value in one place, and let a check hold status.** **[Inferred]**: the-anchor's copy went stale as its threshold moved three times in nine months; choose how many changes a ruling may have, and past that move the value out of the instruction file. Status checks are **[Seen]** (rue's script, OTGW's lint).
- **Set limits.** **[Proposed]**: rulings in the instruction file (playbook 10), records an agent must read for one change, owner queue size. The chapter gives no thresholds; choose and write them down. Batch the ratifying of agent defaults (**[Inferred]**, from fractalengine).
- **Check reopening conditions at an event, not on a date.** **[Proposed]**: a release, a change of stack. **[Seen failing]**: aqm857886159/Nomi gave every rule `review_on: 2026-12-01`, and the date passed with no recorded review.
- **Retire on a trigger.** Drop a reviewer suppression when its premise changes (msgvault corrected one). **[Inferred]** Mark a reopened do-not-reopen entry SUPERSEDED (clax, one repository). **[Seen]** When the code a ruling or record governs is removed, change its status or delete it in that same pull request (Murmur's ADR-007 still read "Accepted" after FTS5 was removed). **[Proposed]**
- **Know how long things held.** Most practices here are weeks to a few months old; no study measures how long decisions persist. storytold/craft-libs' "Guards say why" rule lasted from 2026-11-06 until a shared rule block replaced its house rules on 2026-11-20; craft-contrib's immutable RFCs, three weeks; Fusion's "Buttons Are Frozen" directive was added on 2026-05-13, deleted three times, and its anchors dropped on 2026-06-13.

Signals it is returning: an agent proposes something you ruled out; a figure differs between two live files; a record says "Accepted" for something you removed; a deleted line reappears; you cannot say whose decision a change was.

## Where this advice is weak

- **Settled or challengeable?** Many repositories write "do not relitigate"; spec-kitty's reset ruling says "ADRs may be challenged"; gastownhall/beads says "without new information". Holding too hard did harm (msgvault, no-mistakes). The "Reopen if" line is a middle path (**[Inferred]**); no reopening condition was seen firing.
- **Is reopening the problem?** Several repositories reverse decisions often and record each reversal (HadrienT/quant-modeling, fractalengine, Smana/cloud-native-ref, zudolab/zudo-doc). The chapter infers a reversal hurts when the old ruling stays live in another copy or goes unrecorded. Nothing measures how many reversals were learning and how many were lost decisions.
- **Record store or instruction file, and what qualifies for a record.** Some owners moved decisions into the instruction file; others kept growing stores and pointed to them. No repository compares the two; the step 1 table is a guess about shapes. Smana requires an ADR for any technology chosen over a named alternative; exponential and klicker use the three-part bar; wdcossey/Avonic records only what future work inherits.
- **Immutable, amended, or deleted.** Each side cites the other's failure; graphty's records say "never edited after it lands", yet 42 of 55 were modified later. No evidence on which lasts.
- **Tests that pin decisions.** Fusion and monocongo/climate_indices (outside the sample) removed text-pinning tests, while OTGW keeps checks on code. The split is text against behaviour or code (**[Inferred]**).
- **Ask the owner, or decide and record.** Steps 2 and 6 lean toward asking, which grows your queue (storytold/wordcraft has 299 open `needs decision` issues). graphty's shared rules say "Act; never ask"; legoESM sends detail decisions to a model vote. The evidence shows both costs and settles neither.
- **Thin evidence.** Nothing measures how often settled questions reopen before and after a practice. legoESM's model vote, singlepagestartup/singlepagestartup's confirmation stamps (since dropped) and storytold/autocraft's retrieval of owner statements are each seen once. OTGW's private register cannot be checked. The storytold, Dicklesworthstone, kunchenguid and gastownhall repositories each count as one owner. One verified study links recorded reasons to 33% fewer wholesale rewrites, but only 0.9% of instructions record one, and it is observational and concerns instruction files, not decisions; verified studies disagree on whether context files help (playbook 10). Every template here is **[Proposed]**.

## Related pages

- [04. Losing the thread](04-losing-the-thread.md): the owner's decision queue.
- [05. The product drifts from what I wanted](05-product-drifts-from-intent.md): standing intent.
- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md): a fix undone because its reason was lost.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): stale copies in general.
- [09. A new document for everything](09-a-new-file-for-everything.md): public or private working files.
- [10. The instruction file keeps growing](10-instructions-keep-growing.md): rulings drive growth.
- [13. I cannot read everything the agents produce](13-cannot-read-everything.md): coaching the reviewer.
- [16. Packaged methods](16-packaged-methods-and-practice.md): the decision-records method.
- [17. Alone or in a team](17-alone-or-in-a-team.md): decisions that bind others.
