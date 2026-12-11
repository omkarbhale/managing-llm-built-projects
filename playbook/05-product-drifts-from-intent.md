# Playbook 05. The product drifts from what I wanted

Evidence and cases: [guide chapter 05](../guide/05-product-drifts-from-intent.md). This page is the practical side: how to tell whether the product has drifted from your **intent** (what you want it to be and do), how to guard it, repair it and keep it from recurring. **Standing intent** is the written, project-level form: a vision, product or constitution file. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Keep the owner's words verbatim at the top of every task, spec and pull request and judge the result against them. **[Seen]** ([05, owner's words](../guide/05-product-drifts-from-intent.md#the-owners-words-kept-verbatim-next-to-the-work); Runfusion/Fusion, sirixdb/sirix, kunchenguid/firstmate, kunchenguid/no-mistakes). It protects one item, not the product.
- Wire the standing intent page to something that reads it on every change (a review check, template or instruction file). **[Seen]** wired in three repositories (two owners: firstmate and no-mistakes share one), **[Seen failing]** unwired in three ([05, standing intent](../guide/05-product-drifts-from-intent.md#standing-intent-as-a-short-acceptresist-policy)).
- Turn what a script can count into a check with a baseline that may only fall. **[Seen]** over weeks (graphty-org/graphty-monorepo, jasperfordesq-ai/Project-NEXUS; [05, gates](../guide/05-product-drifts-from-intent.md#a-narrow-intent-turned-into-a-gate-or-ratchet)). It covers nothing else.
- A per-change check cannot see cumulative drift: at each release add a fresh agent's audit and your own use of the product. **[Inferred]** (one outsider's review of 100 pull requests found what per-change verdicts missed).
- When product and intent disagree, one named person decides which moves and records it. **[Seen]** (EmpiricaAI/empirica, hatter6822/seLe4n; [05, which side moves](../guide/05-product-drifts-from-intent.md#which-side-moves-decided-and-recorded)).

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| Open your intent file. When did a plan, review or pull request last cite it? Does it mention each main area of the product? | Not cited for weeks, or a large area missing: nothing reads it, or it froze while the product moved. | **[Proposed]** check. Symptoms **[Seen]**: Fusion's STRATEGY.md, uncited after 2026-07-26; lraulin/planner's mission file never mentions finance, 102,105 of about 312k lines in `src`. |
| Take the number your status quotes as "how well it fits". Name one wish it misses. | You can: it is a proxy. | **[Proposed]**. Symptom **[Seen]**: tsz-org/tsz hit 100% on its conformance suite while an agent audit found its published dashboard covered 39 of 69 corpus rows. |
| For each number and capability in the README and copy, can you reach a test or run that shows it? | Unevidenced claims. | **[Proposed]**. Symptom **[Seen]**: ruvnet/ruflo's advertised "150x" was measured at "1.48× peak"; 219 files at HEAD still carry the old figures. |
| List what merged last month. Did you ask for each feature? | The agents built more, or other, than asked. | **[Proposed]**. Symptom **[Seen]**: nick-boey/Homespun deleted a workflow engine about three weeks after building it. |
| Use the running product for thirty minutes (my choice of length). Note each "that is not what I meant". | Checks pass; intent missed. | **[Proposed]**. Symptom **[Seen]**: peterjpitcher/the-anchor-management-tools' first live signing test "got a contract with no food agreement". |
| For the last five merged changes, can you find the owner's request, unedited? | Results were judged against an agent's summary. | **[Proposed]**. Symptom **[Seen]**: Aider-AI/aider dropped the request it carried in 699 commit bodies on 2024-06-11, no reason given. |

Before you call a finding agent failure, ask whether you would now want it. **[Inferred]**: some drift is the owner learning what they want by using the product (AntaresAndBharani/crosstrainingapp: 25 of 40 commits between 2026-10-06 and 2026-11-13 name weight, pace or forecast work). If your intent is still forming, look at the product more often (section 2, step 7).

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A vision or product page nothing reads | No review, template or instruction file points at it. **[Seen failing]**: TeFuirnever/Murmur's vision, cited by no later commit message, sampled PR body or spec; kenn-io/msgvault's PRODUCT.md is referenced nowhere; elie222/rakazo's AGENTS.md never mentions its vision. | Wire it to a per-change check (step 3). **[Seen]**: firstmate, no-mistakes, sirix. |
| A charter written late | It states a hope the code does not meet. **[Seen failing]**: gastownhall/beads' charter, written seven months after the start, says the tool "should stay small enough to remain reliable"; Go files went from 989 at v1.0.0 to 4,246. | Write the refusals first; refuse at intake (step 6). **[Inferred]** (reverse of the failure; intake refusal is in use in jeffreyp/goread2 and no-mistakes). |
| A pass rate or spec-versus-code script as the measure of fit | The suite became the target or covers part of the wish. **[Seen failing]**: tsz; pmatos/jsse's `Math.random` returned a constant that passed the range check; bulletbiter99/air-action-sports' script went from 3 of 95 to 95 of 95 in a day, then an audit found its kiosk "actually dead". | A wider oracle with named divergences (step 5), plus an audit through the running product (section 3). **[Seen]**: jsse's wider tests exposed its stub. |
| A requirement trace with a machine-certified percentage | Evidence expires faster than rows close. **[Seen failing]**: youngbryan97/aura read 7.19% on 2026-08-06 and 0.00% since 2026-10-25; Hexalith/Hexalith.EventStore retired its executable checklists on 2026-11-29. | A small matrix, each row closed in the change that fixes it. **[Seen]**: exponential-im/exponential, one repository; its own workflow warns that when a scope spans several PRs, the first to merge "ticks the whole scope and over-claims". |
| Intent drafted by a model, never ratified | **[Seen failing]**: at least 11 of 23 model-proposed UX items in goread2 were later closed as won't-do or superseded. | Draft from history, then ratify with the owner (section 3, step 3). **[Seen]**: no-mistakes, firstmate. |

### Which situation are you in?

- **Nothing written:** section 2. **Exists but tracks a proxy, or nothing reads it:** section 3, then 2. **Worked, going stale:** section 3, steps 1 and 6, then 4. **Works:** section 4.

## 2. Set it up from nothing

Most of this section is **[Proposed]** as written; each step names the part that was seen. Most practices are weeks to a few months old, and no study compares outcomes with and without them.

### Step 1. Keep the owner's words next to the work

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#the-owners-words-kept-verbatim-next-to-the-work)): Fusion puts `## Original Description` at the top of each generated spec; firstmate's reviewer treats the owner's words in each brief as acceptance criteria. It protects one item, not the product: Fusion's reader says "the static documents went stale" at project level (**[Seen failing]**), hence steps 2 and 3. Cost per the chapter: low, a template section and a review rule. Aider dropped the practice on 2024-06-11 with no reason given. Put this in the task and pull-request templates (**[Proposed]** shape):

```
## Owner's request (verbatim, never edited)
<the owner's words, and a link to where they were said>

## What this delivers (plain language, one to three sentences)
<what a user can do afterwards that they could not before>
```

In the session-start instruction file (**[Proposed]** wording): "Copy the owner's request into the template exactly, never as a summary. Judge your result against it. If you cannot meet it, say so; do not narrow it." Fusion blocks review when "What this delivers" is missing.

### Step 2. Write the standing intent page

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#standing-intent-as-a-short-acceptresist-policy)): firstmate's vision page ends with when a change aligns and when it should be resisted, and elie222/rakazo's states both; the chapter puts the cost at one page of 40 to 100 lines. Template (**[Proposed]**):

```
# <product> vision (owner approved <date>)
Purpose: <what it is for, one paragraph>
Principles (each testable by a reviewer reading one diff):
1. <principle>. A change breaks it when <observable condition>.
Refuses: <what this product will not do>
A change aligns when: <list>
A change should be resisted when: <list>
Amendments: only <owner> edits this page; each is dated and says why.
```

Both pages were amended for six to nine weeks, then frozen (firstmate 2026-08-09 to 2026-09-19; rakazo 2026-09-04 to 2026-11-08). The chapter saw standing intent only with one owner holding it.

### Step 3. Make something read it on every change

This decides whether step 2 was worth doing: Murmur's page was well made and almost uncited; firstmate's is mentioned in about 1,826 issues and pull requests (a search count, not distinct verdicts). Pick one or more:

- **An instruction-file line.** **[Inferred]** (rakazo's reviewers and agents were pointed at AGENTS.md, which never named the vision): "Before starting, read `<intent file>`; if the request conflicts with it, stop and ask the owner."
- **A pull-request template section.** **[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#each-change-checked-against-the-standing-intent)): sirix, one verdict per rule with evidence from the diff, in 38 of 55 merged PRs (69%) two weeks after it was added.
- **A triage agent on each issue and outside pull request.** **[Seen]**: firstmate, no-mistakes.

Template (**[Proposed]**):

```
## Intent check against <intent file>
For each principle: aligns | does not align | cannot tell, with evidence from this diff.
Any "does not align" or "cannot tell": stop and hand to <owner>. Do not merge.
Re-judge only when the diff or the intent file changed since the last verdict.
```

Make the check required. **[Inferred]**: about 30% of sirix's later PRs carry no check, and its only required check is sign-off. The last template line answers no-mistakes' cost: verdicts re-done on every restamp. Held verdicts pile up ([playbook 04](04-losing-the-thread.md)).

### Step 4. Turn the countable part into a ratchet

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#a-narrow-intent-turned-into-a-gate-or-ratchet)): jasperfordesq-ai/Project-NEXUS took 906 cold messages of 22,135 down to 161 in 17 commits over two days; graphty-org/graphty-monorepo's exception list fell from 103 rows on 2026-11-06 to 13 on 2026-12-07. Shape (**[Proposed]**):

```
check: count <what the owner said must disappear> in <paths>
baseline file: one line per exception: <location> | <reason> | <issue link>
fail when: the count exceeds the baseline, or an exception lacks a reason or issue
lower the baseline in the change that removes an exception; raise it only with owner approval
```

In CI, and in the instruction file (**[Proposed]** wording): "Run `<check>` before you push. Never raise the baseline to make it pass." Mechanics: [playbook 07](07-a-fix-keeps-coming-back.md). Cost per the chapter: one script and one baseline per intent. It covers countable rules, not business intent.

### Step 5. If your intent is "behave like X"

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#behave-like-x-with-named-divergences)): quarto-dev/q2 allows a divergence only for one of two named reasons; jsse's prompts say "Plan to the spec, not to the test". **[Proposed]** shape: a file naming the reference (pinned), the allowed reasons and one line per divergence with reason and issue. Keep a wider second oracle; do not let the builders grade the fit (storytold/vectorcraft's scores are "self-assessed"). A suite can become the target (tsz, jsse). With no single reference to copy, skip this step (**[Inferred]**, as the chapter says of many product apps).

### Step 6. Keep claims verified; refuse out-of-intent work

**[Seen]** as rules ([chapter](../guide/05-product-drifts-from-intent.md#public-claims-kept-at-what-is-verified), [scope](../guide/05-product-drifts-from-intent.md#scope-defended-refuse-park-remove)): Dicklesworthstone/frankensqlite keeps "Documentation Invariants for Performance Claims" in its agent instructions; goread2 closes model-proposed features with a recorded reason and no-mistakes uses `closed-vision`, both in use at HEAD (goread2's reader infers refusal works there because one person decides everything). In the instruction file (**[Proposed]** wording): "Do not add a number, capability or policy statement to the README, release notes or copy unless a test or recorded run supports it; if you cannot show it, delete it. If a request or idea is on the Refuses list or breaks a principle, do not build it: open an issue stating the conflict and wait." Write the Refuses list before building: beads removed much of its early growth afterwards, and Homespun deleted a feature it had just built. Do not over-correct (section 3, step 1).

### Step 7. Decide which side moves, and look at the product

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#which-side-moves-decided-and-recorded)): hatter6822/seLe4n and FHFHockey-dev/fhfhockey.com default to the intent; EmpiricaAI/empirica amended its principle after a docs sweep found its shipped prompt contradicted it (about six months to detect, seven to amend; found only because the sweep happened to read the principle). Record each decision in the page's amendment log (**[Proposed]**):

```
<date> | Disagreement: <what the product does> vs <what the intent says>
Decision: change the product | amend the intent | exception (standing debt, review by <date>)
Decided by: <owner>. Reason: <one or two sentences>
```

Fix a default direction only if your intent is precise and external, such as a specification (**[Inferred]**); otherwise decide case by case ([playbook 06](06-decisions-do-not-stick.md)).

Then use the product yourself. **[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#the-owner-looks-at-the-running-product)): graphty lets only the owner approve screenshots, and that stayed in use after its design studio went dormant. crosstrainingapp and aqm857886159/Nomi approve a mockup before coding; the chapter reports no outcome for those. It does not scale: Escherbridge/fractalengine's one hands-on session found 6 bugs. **[Proposed]**: thirty minutes at each release, intent page open.

### Which way to go when

| Your situation | Start with | Backing |
|---|---|---|
| Solo, new, intent in your head | Step 1 and a habit of looking (step 7); write something durable before you step away. | **[Inferred]** from two cases: aider and goread2 ran without a written vision while one person held the intent; aider's cost showed when the owner stopped (168 open enhancement issues were the only list of what was wanted next). |
| Solo, large, many agents in parallel | Steps 1 to 4. | **[Inferred]**: each piece is seen, but standing intent only with one owner holding it. |
| Team or outside contributors | Step 3 as a required check; only the intent's owner amends. | **[Inferred]**. Seen: contributors try to move the intent to fit their feature (a no-mistakes carve-out was reverted). |
| Product defined only by your wishes, or still forming | Steps 1 and 7; step 4 for what counts. | **[Inferred]**: the mockup gates in crosstrainingapp and Nomi are reported without an outcome, and no oracle exists for this. |
| Mostly built, no written intent | Section 3, steps 2 and 3, then steps 2 and 3 here. | **[Seen]**: no-mistakes, firstmate drafted from history. |

## 3. Repair what has already drifted

### Step 1. Take down the claims that are false

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#public-claims-kept-at-what-is-verified)): air-action-sports deleted fabricated testimonials and a privacy policy naming three processors the site did not use. **[Proposed]** method: search every file for each headline figure (ruflo's old ones sit in 219 files), list each claim with its evidence or "none", then delete or downgrade. Ask the person who knows before deleting what only looks false (**[Inferred]**: air-action-sports cancelled a plan to delete hero stats as false once the operator confirmed they were real). ruflo's audit was one-shot and its old figures remain, so record match counts before and after.

### Step 2. Write what you want, yourself, first

**[Proposed]**. Before an agent drafts anything, write three lists in an hour: what the product is for, what it refuses, ten changes you would accept or reject. A draft taken from what was built records the product, not the wish (the chapter's stated limit); your lists test it.

### Step 3. Delegate: draft the intent from history

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#intent-drafted-from-history-then-ratified-by-the-owner)): no-mistakes' draft came from a read-only scout pass over docs, code comments and issue history; Murmur's from 114 merged PRs plus 10 hypotheticals the owner answered. Brief (**[Proposed]**):

```
Task: reconstruct what the owner wanted this product to be, from history. Read-only: edit no
file in the repository and open no pull request. Write the draft to <scratch location>.
Read: merged pull requests since <date>, the issue tracker, commit bodies, the README, plans,
and any recorded requests from the owner.
Produce:
1. A draft intent page in the shape of <template>. Tag each clause "owner's words" (quote and
   link) or "inferred from what was built" (say from what).
2. Places where the history contradicts itself, with both sources.
3. Ten hypothetical changes that test the draft: what it says (align or resist) and which
   clause decides; at least three where two clauses pull apart.
Do not add a clause with no source, or settle a contradiction yourself.
```

Read yourself: the hypotheticals, the contradictions and every "inferred" clause; leave the reading of history to the investigator. You answer the hypotheticals and ratify the text unchanged (firstmate compared the landed file byte for byte with the approved draft). Limits from the chapter: ratification alone did not keep Murmur's vision in use (wire it, section 2 step 3), and a new project has no history to mine.

### Step 4. Delegate: audit the product against each promise

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#audit-the-whole-product-against-its-intent-from-time-to-time), [workflow audit](../guide/05-product-drifts-from-intent.md#where-the-evidence-disagrees-or-is-thin)): air-action-sports had 7 agent auditors trace operator workflows through the code, and two adversarial cross-checkers re-check 23 high-impact claims ([playbook 14](14-from-wishes-to-checklists.md) has the whole-product method). The chapter calls this the one family that sees cumulative drift, and the most expensive; it was mostly run once. Brief (**[Proposed]**):

```
Task: test each promise this product makes against the running product at <commit>. Read-only:
change no code, document or tracker item.
Promises: <numbered list from the intent page, README, release notes, help text>.
For each: run the narrowest realistic path, record the command and what you saw, and give one
verdict: met | partly met | not met | dead (code exists, nothing reaches it) | could not test.
A different agent re-checks every "dead" and every "met" on an important promise.
Output: table of promise | verdict | command and observation | what you did not test, with
counts per verdict. Do not rank, fix or propose amendments.
```

Also run the cumulative review from section 4 once. Read yourself: every "not met" and "dead", plus a sample of "met". **[Inferred]** from the two cases that follow: name before launch who acts on the findings and where they live. **[Seen failing]**: air-action-sports' audit is marked closed though the kiosk is still listed dead at HEAD; 2389-research/orrery's findings were acted on but never tracked.

### Step 5. Decide each finding, one at a time

**[Seen]** ([chapter](../guide/05-product-drifts-from-intent.md#each-change-checked-against-the-standing-intent)): in firstmate the owner walked four proposed amendments one by one, each recorded ACCEPT or REJECT; two landed. **[Proposed]**: use section 2, step 7's record for every finding. Only the intent's owner decides, before anyone fixes: the fix runs opposite ways for the two outcomes.

### Step 6. Deal with the rotted artefacts

| Artefact | Do | Do not lose |
|---|---|---|
| A frozen intent page | Amend in place with dated entries. **[Seen]**: empirica's amendment log. | The old text and the owner's original wording. |
| A trace or percentage reading 0.00% | Stop generating it and record why. **[Seen]**: Hexalith's stated reason; aura's meter has read 0.00% since 2026-10-25 (**[Seen failing]**). | The requirements, as a plain list. |
| Features beyond the intent | Remove or park, with the reason recorded. **[Seen]**: Homespun; about 30 removal commits in Fusion. Check first that you do not now want them. | The design, archived with a pointer to why it went (**[Proposed]**). |
| A product built to the wrong brief | Last resort: rebuild against a restated intent. **[Inferred]**: tsz opened a rewrite draft (outcome unknown), ZeromatterOSS/slug restarted (about five months of work set aside as reference) and wdcossey/Avonic's post-mortem says v1 "was built to the wrong brief"; none is old enough to show a reset avoided the drift. See [playbook 15](15-tried-and-dropped.md). | The restated intent, written first. |

**[Proposed]**: then install section 2, steps 2 and 3, so the repaired intent is read on the next change.

## 4. Keep it from coming back

- **Keep the per-change check required and count the changes that skip it.** **[Inferred]** from sirix's roughly 30%. Choose a threshold and write it down.
- **Run a cumulative-drift review at an event.** **[Seen]** once: an outside user's review of firstmate's last 100 merged PRs counted 47,791 lines added against 5,766 removed, scripts grown from 40 to 196 since July, and about 23 of 100 PRs repairing supervision machinery; none of it shows inside one change (the chapter's inference). **[Proposed]** brief: a fresh agent, read-only, over the last `<N>` merged changes (choose N; each release is another trigger): net lines, growth of `<scripts, dependencies or instruction-file words>` since `<date>`, the share of changes repairing the agents' own tooling (each with its command), then which changes strain each principle. The repair-ratio finding was rejected, so nothing there measures it; name who watches any measure you adopt.
- **Amend the intent page when a decision is made.** **[Inferred]**: both pages seen froze after six to nine weeks; the signal is a main area the page misses (rerun the areas check from section 1 at each release).
- **Look at the product at each release.** **[Proposed]**, section 2, step 7.
- **Review baseline changes as decisions.** **[Proposed]**: treat any rise in a baseline as a decision for the owner. Seen: ratchets stayed current over windows of weeks (graphty's fell from 2026-11-06 to 2026-12-07), and a widened rule raises the baseline.
- **Check that each gate still runs.** **[Seen failing]**: seLe4n's claim index lost its citation gate after v0.36.42.
- **Retire on a trigger.** **[Inferred]**: a parity target the product outgrew (Dicklesworthstone/mcp_agent_mail_rust replaced its own); a trace whose evidence goes stale faster than rows close, or a meter at 0.00% (aura) or at 100% while audits disagree (tsz); a per-change check whose held verdicts pile up unread ([playbook 04](04-losing-the-thread.md)).

Signals it is returning (**[Inferred]** from the cases cited): the intent page uncited for weeks (Fusion: no plan after 2026-07-26); features removed weeks after being built (Homespun: about three); a contributor or agent proposing to amend the intent to fit a feature (no-mistakes PR #1322); a quoted number rising while your own use says the product is no closer.

## Where this advice is weak

- **No study compares outcomes with and without an intent check.** Every "it held" is read from history. The per-change check is young and clustered: firstmate and no-mistakes share an owner, and sirix's was two weeks old at the commit studied.
- **Which side moves is disputed.** seLe4n, FHFHockey and Spec Kit's `converge` command default to the intent (adopters ran converge in 3 of 354 tasks.md files scanned); empirica and firstmate amended the intent to fit the product; mcp_agent_mail_rust replaced its target. The literature does not settle it, and one study found that checks "can show that code and spec disagree, but not which is wrong".
- **Model-drafted intent, and a standing page at all.** Unratified drafts did harm (goread2); ratified ones became daily yardsticks (firstmate, no-mistakes), yet Murmur's went almost uncited. aider and goread2 ran without a page while one person held the intent. The chapter infers that what matters is whether something runs the page on every change.
- **Should the page carry its reasoning?** The packaged Vision method required a durable answers file, then banned it on 2026-09-01; adopters kept the record anyway, and published studies favour recording reasons (though they studied agent instruction files, not intent documents). No repository shows a kept reason later helping anyone amend the intent. This page does not choose ([playbook 16](16-packaged-methods-and-practice.md)).
- **Per-change checks against audits, machine checks against judgement.** Each misses what the other sees; Project-NEXUS concluded the per-change check must come first. Machine checks held for countable intent; feel, business rules and user flows relied on the owner's look or one-off audits. Agents playing users gave mixed, thin results (orrery's findings untracked; graphty's design studio dormant after early November; air-action-sports' workflow audit was confirmed and closed, yet its kiosk is still listed dead).
- **Failures the chapter reports.** Standing pages froze after six to nine weeks; unwired pages went uncited; aura's certified percentage reads 0.00%; claim sweeps stayed unfinished (ruflo); the owner's own look does not scale.
- **Gaps.** How often owners look at the product is recorded in one repository (fractalengine). Resets are too recent to judge. Some owners keep intent private (firstmate's plans, Nomi's TODO), so what they do with it cannot be seen.

## Related pages

- [04. Losing the thread](04-losing-the-thread.md): held verdicts waiting on the owner.
- [06. Decisions do not stick](06-decisions-do-not-stick.md): owner rulings against agent defaults.
- [07. A fix keeps coming back](07-a-fix-keeps-coming-back.md): how ratchets work and fail.
- [08. Documents drift from code](08-documents-drift-from-code.md): documents about code, not wishes.
- [13. I cannot read everything](13-cannot-read-everything.md): routing your attention.
- [14. From wishes to checklists](14-from-wishes-to-checklists.md): the whole-product reality check.
- [15. Tried and dropped](15-tried-and-dropped.md): restarts and resets.
- [16. Packaged methods and practice](16-packaged-methods-and-practice.md): the Vision method.
