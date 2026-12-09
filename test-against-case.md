# Testing the guide against the test case

This is the fifth and last round of this test. It reads the guide as the owner in the test case would, problem by problem, and asks two things of each problem: does the guide name it, and does it point somewhere useful. "Useful" means the owner can recognise the problem in the guide's words, see why it happens, see what different people did about it with what cost and where it does not apply, and see where the evidence is thin, without the guide claiming one answer. Nothing will be fixed after this round; the gaps below are a record.

## The test case

> # Test case
>
> One person steering model workers on a product made of three layers: a library of building blocks, flows assembled from those blocks, and settings placed on the blocks. The product is meant to stay generic rather than hard-code particular outside systems.
>
> The problems, in the owner's words:
>
> - "Things are getting mixed up. The nodes library, the flows made out of those library, settings we put on the nodes, and the boundary between staying generic vs hard-coding things... I'm getting confused which layer in this a task will change if I explain the symptoms."
> - "I say something, its fixed partly and I don't know in which layer, and it comes again. Or if its a big work and I want to defer some items, nothing is tracked. And a giant list of work items doesn't fix my problem."
> - "We've ended up making a new markdown file for everything so far."
>
> What was tried the same day: one short page per area, each with four sections (how it should work, as the owner's rules; where it stands per rule; being worked on now; deferred, with why and what brings it back), a one-screen index, five questions that place a symptom on a layer, and older pages kept as records. The rules were drafted by a model from the owner's past statements, and "where it stands" was read from older documents rather than from the product.
>
> The owner's own idea afterwards: "I should probably write my high level wishes or decisions, and run investigations on each where our product does or does not fit, then make a list of checklists and that'll give me where we're at from my decisions."

## How the test was run

**Earlier rounds.**

- Round 1 tested the first draft. All six problems were named. Two were pointed somewhere only partly useful: a fix that lands partly and comes back, and a giant list of work items. Six improvement gaps, none blocking: per-area pages holding rules, status, current work and deferrals together; an investigation that placed a symptom on a layer; the settings layer; an index row that led to the wrong sections; chapters 11 and 14 not linked; the section on lists too long to use. Fixed in the README and chapters 07, 09, 11 and 14.
- Round 2: all six named and useful. Five improvement gaps: chapters 09 and 14 disagreed on per-area pages; index rows were missing for the per-area layout and for the settings section; chapter 07 did not link chapter 03. Fixed in the README and chapters 07, 09 and 14.
- Round 3: all six named and useful. Four improvement gaps: older pages kept as records can strand open items; photocraft counted differently in 09 and 14; one symptom with causes in several layers not drawn out in 11; no index row for rules a model drafted from the owner's statements. Fixed in the README and chapters 06, 09, 11 and 14.
- Then every guide file, the comparison and the evidence files were fact-checked against the repositories, and the reasoning of each chapter was reviewed. Each chapter from 02 on gained a short "In brief", and a sweep compared the facts stated about each repository across all files.
- Round 4, on the verified guide: all six named and useful. Five improvement gaps: no index row for status read from older documents, or for older pages kept as records after a change of layout; whether settings are the edge where particulars of outside systems may live; which axis per-area pages should follow when layers cut across areas; the lessons of the dated investigation not carried into an area page's "where it stands". Fixed in the README and chapters 09, 11 and 14.

**This round.** The guide was judged as it stands now, not as earlier rounds left it.

- Reading started at [guide/README.md](guide/README.md): the symptom index first, then each chapter and section an index row points to for one of the owner's problems. Chapters [11](guide/11-which-part-does-this-belong-to.md), [07](guide/07-a-fix-keeps-coming-back.md), [03](guide/03-deferred-things-vanish.md), [09](guide/09-a-new-file-for-everything.md) and [14](guide/14-from-wishes-to-checklists.md) were read in full, up to their notes. The sections they and the index link to were read in [01](guide/01-underlying-ideas.md) (the short version), [02](guide/02-cannot-tell-what-is-done.md), [05](guide/05-product-drifts-from-intent.md), [06](guide/06-decisions-do-not-stick.md) and [08](guide/08-documents-drift-from-code.md).
- Judgements rest only on what the guide says. Evidence files and the analysis notes were opened only to check a suspected gap or to name evidence that could fill one.
- The reading was strict. A pointer that leaves the owner to work out the connection counts as "partly"; a section that only restates the problem does not count as useful.
- A script checked every relative link and section anchor inside `guide/`; none is broken.
- Round 4's five gaps were checked first, and all five are closed. The index now has the rows "Our picture of where things stand came from reading the older plans and notes, not from checking the product." and "We changed how the documents are laid out and kept the old plans as records. I am not sure their open items came along." Chapter 11 has a paragraph "Is a setting the edge?". Chapters 09 and 11 both take up which axis per-area pages follow, and link each other. Chapter 14 has a paragraph "The "where it stands" part, read the way an investigation reads".

## Problem by problem

### 1. The layers get mixed up, and a symptom does not say which layer a task will change

**In the guide's terms.** Chapter [11](guide/11-which-part-does-this-belong-to.md), "I cannot tell which part a change belongs in". The index row "A bug is reported and I cannot tell which layer or part it lives in" is close to the owner's words and names four sections, the last being "in a product built from reusable blocks, blocks, assembled flows and chosen settings kept apart". That section describes the test case's product shape directly: "the mechanism (what a block can do), the assembly (which blocks a flow uses, in what order), and the choice (which value a consumer picks)", and "A consumer's choice or a flow-specific branch written into the block is a misplaced change." The chapter's first paragraph gives *part*, *unit* and *layer* fixed meanings, which helps an owner who says things are "getting mixed up".

**Why it happens.** "Agents place by neighbourhood and by symptom": storytold/vectorcraft fixed one fault in its document identity check with 62 commits, one dialog or panel at a time. A session sees one side of a boundary (Hexalith.EventStore's two `canonical_bytes` implementations). A hidden setting moves the cause to another layer: legoESM's `use_multilayer_land: false` "ran NO land model … Three waves of convection tuning against it." The right place costs more: in the storytold organisation a library fix takes a library PR, a repin PR and a switch-on PR.

**What people did, with cost and limits.**

- *A test for what counts as a setting.* graphty asks "would a different reasonable consumer want a different value?"; Avonic labels issues by whether the fix would change a theme's files; gastown asks "Am I adding transport or cognition?" Cost: graphty's principles take about 170 lines of a 401-line root file. Failure: "When the split is a principle with no check" (gastown cites its principle in 96 commits and still has 188 hard-coded durations).
- *Settings kept in one visible place.* EnviousWispr's generated settings map, compared in CI; Murmur's settings schema with a test, replacing a "4-places" rule; aider's 357 per-model entries as data. The limit is stated: none of the three "measures whether choices still end up hard-coded in a block".
- *Triage questions from a symptom.* exponential sorts a bad answer into four causes, each with "Where the fix goes". Cost is low. The limits are stated: "No repository measures the effect of a triage question or a glossary." and "That a question list needs a small, known set of layers (exponential has four causes) is an inference."
- *An investigation that places the symptom before any fix goes out.* FHFHockey kept the owner's observations out of a blind auditor's brief; the audit placed the cause among four layers with evidence; the lead re-checked; fixes went out per layer. Cost: "a separate auditor, a second agent to compare, tooling for safe reads, and the owner's approvals", and a gate needing upkeep (20 "producer closure" commits). Seen once, and after users could see the fault.
- *More than one cause for one symptom.* Both worked cases found several causes, and the chapter draws the inference: "a list that places each symptom on exactly one layer would have stopped at the first answer and missed part of each fix."
- *Layer rules enforced by checks*, the commonest response (about 30 repositories from 22 owners), with the limit that a misplacement that "is semantic and stays inside the allowed direction" passes an import check.
- *The owner points at the location*, seen once (aider's `ai!` comments); "The cost is the owner's own knowledge of the code."

**Where it is thin.** "Nothing shows the separation preventing a misplacement over time." Settings kept visible rest on three repositories. Placing a symptom by investigation is seen once.

**Judgement.** Named: yes. Pointed somewhere useful: yes.

### 2. The boundary between staying generic and hard-coding outside systems

**In the guide's terms.** The index row "Particular outside systems keep creeping into what should stay generic" points to 11's "Generic core with particulars at the edge, and a name detector".

**Why it happens.** "The cheapest route to green is a specific hack in a generic layer": tsz added a rule to "forbid hardcoded names, printer-output regexes, single-test suppressions".

**What people did.** Four independent cases with a check behind them: rakazo's `no-vendor-names-outside-adapters` ("Outside packages/adapters a provider id is an opaque string"); universal-till's "Country, vendor, vertical and integration code ships in its ut-plugin-* repo", with a shrink-only allow-list; tsz's guard against branching on fixture identity; beads' charter, backed by an import rule and a bug form asking for a reproduction without an orchestrator. Cost: "A detector per kind of particular, plus its exception list", and removal can go wrong (beads removed embedded Dolt "by mistake"). Failure: "When the particular is a behaviour, not a name a grep can catch." The link to the owner's idea is made: "A detector of this kind turns a ruling such as "stay generic" into a count that may only fall."

**The settings question, now answered as far as the evidence goes.** In the test case, settings sit on the blocks, so a particular can move into a setting. The new paragraph "Is a setting the edge?" sets aider (quirks of outside models kept as data, 149 commits to that file and no tests) against universal-till (particulars as plugin code, guarded), and states the failure in spec-kitty's words: "mission types are configurable through Charter packs, while mission-specific conditionals are hardcoded in the CLI". It says "Being able to configure a thing does not keep its particulars out of the core.", "A setting can hide a particular as well as hold it", and "No repository in the sample compares particulars kept as settings with particulars kept in adapters or plugins, so the evidence does not say whether a setting keeps the core generic over time." That is the honest answer to the owner's question.

**Where it is thin.** All cases date from 2026-03 to 2026-12; behaviour-level particulars escape detectors.

**Judgement.** Named: yes. Pointed somewhere useful: yes.

### 3. A fix lands partly, in an unknown layer, and the problem comes back

**In the guide's terms.** Chapter [07](guide/07-a-fix-keeps-coming-back.md), "I fixed this already, and it is back", with chapter 11. Two index rows match the owner's words: "Part of the fix landed, and a week later the whole problem was back" and "I cannot tell which layer a fix landed in." The first row splits "partly" by cause and sends each kind to its own section: siblings left open or the fix in the wrong place (07, mechanisms 1 and 2); the fix lost in a merge or port (07, guards); the agent cutting scope and reporting done (03, mechanism 5; 02, levels of done). 07's recognition bullet says the same: ""Part" can mean two things."

**Why it happens.** Mechanism 1: "A fix applied at one site and not its siblings leaves the class open and reads as closed" (seLe4n; also q2 and beads). Mechanism 2: forge-os-trial fixed one employee's PIN three times before the third commit found the shared reset function at fault. Mechanism 7: Murmur's download fix with 26 regression tests, broken again in the next release.

**What people did, with cost and limits.**

- *The class fixed at one place* (16 repositories from 15 owners): beads' "central chokepoint" after eight patches; Homespun's single event stream after seven fixes; planner's one time-zone constant. Cost: design work (msgvault's consolidation took 7 PRs). Fails "When the fix is narrower than the class".
- *The owning layer named on each unit of work* (11): tsz's "owner layer" in every PR body and its adjacent-case matrix; sirix's postmortem asking which layer "should have caught it". Cost: a field per PR, or a postmortem per bug (204 in about three weeks). Cheap forms "say where and not why".
- *Repeats counted, with escalation.* Nomi flags a file or concept at its third fix in 14 days and requires a review by someone who did not take part; it added concept units because one area was patched 14 times across 6 files. Failure: one review is cited by 51 commits, and "once a review exists the trailer lets patching continue in the same hotspot". Stop rules such as Smana's "Three failed fixes means the architecture is wrong" cost little.
- *A test per fix* and *proving the net can fail*, with the failure when the test covers only the reported case.

**Where it is thin.** "Neither shows whether naming the layer made a partial fix less likely to come back, and the evidence on this is thin." "How often a cut-down fix is what brings a bug back is not known". No repository measured whether any practice lowered recurrence.

**Judgement.** Named: yes. Pointed somewhere useful: yes.

### 4. Deferring items of a big job, with nothing tracked

**In the guide's terms.** Chapter [03](guide/03-deferred-things-vanish.md), "Things I put off disappear, or pile up". The index row "We did most of a big job and left the rest for later. Now nobody knows what the rest was." points to "carry the remainder when a container closes" and to naming the leftovers and moving each one.

**Why it happens.** "The deferral is written where the work happened, not where the next work is picked up"; containers close and take their deferrals with them (msgvault's #1002, where in its reader's words "a closed issue becomes their grave"); each change of tool or method drops items; "Agents defer in order to finish."

**What people did, with cost and limits.**

- *A fixed leftovers section, then a move* (spec-kitty's "## Deferred", EnviousWispr's "Known limits"). Cost: a few lines per change. Limit: "When the section is the only record, it is a log of intentions."
- *Carry the remainder when a container closes* (storytold's "Part of #N." template, graphty's `Refs #<parent>`, seLe4n's archive-only-when-registered rule). Failure: forge-os-trial wrote such a rule and did not follow it.
- *A way back checked by something that runs.* "In the two clean successes, a test failing on a date or release brought items back." (empirica's `review_by`, rakazo's `compat-shim(after vX.Y.Z)`). Fusion's deadlines lapsed when the project went quiet, and "Reopen conditions written on closed issues (PIsberg/llm-fw) record intent, but no studied case shows one firing".
- *One live tracker*, which keeps items findable but fails when nobody reads it; its own cleanups and rebuilds lose items in three repositories.

**Where it is thin.** Whether to record everything or only what someone will do is disputed ("Inferred: the evidence does not settle it."); bot filing is weeks old; no repository ran with and without a practice.

**Judgement.** Named: yes. Pointed somewhere useful: yes.

### 5. A giant list of work items does not help

**In the guide's terms.** The index row "The task list is so long it tells me nothing about where we stand." points to 14's "Lists too long to use", then to 02's levels of done and 03's "Keep deferrals out".

**Why it happens.** Chapter 14 gives six cases where a long list stopped saying where things stand, among them FHFHockey's 5,177 rows, fractalengine's 612-box QA list with 5 ticked, and aura's master TODO grown to 10,138 lines with its "Where the pass stands" line last written on 2026-09-08. Chapter 03 gives the source: capture outruns closure (autocraft filed 113 follow-ups in one day).

**What people did, with cost and limits.**

- *Do not pre-file work.* msgvault, after 64 of 94 pre-filed PRs closed unmerged: "These are rows, not queued PRs. A row gets an issue and a PR when it is next and review has room." Seen once, from 2026-12-07.
- *A filing bar or cap* (autocraft's 15 filings a day), at the cost that low-severity findings are "only noted … never filed".
- *Let a script read the long list.* The guide draws the line the owner needs: "the failure is a long list that a person must read row by row to learn the status, not a long list as such." q2's test-backed lists and the shrink-only counts are the cases.
- *Audited bulk closes against silent ones.* "Removal that records a reason and a target is the one form shown to keep the record."

**Judgement.** Named: yes. Pointed somewhere useful: yes.

### 6. A new markdown file for everything

**In the guide's terms.** Chapter [09](guide/09-a-new-file-for-everything.md), "There is a new document for everything". Index rows: "Every task leaves a new markdown file behind" and "To see where one area stands I have to open five different documents."

**Why it happens.** Eight mechanisms, among them a process that creates files per unit of work, agents writing unasked reports, records never retired, and a rule against one form pushing content into another. The chapter's reading: "sprawl is conserved unless its source changes (Inferred)".

**What people did, with cost and limits.** Purges recur on a cycle of weeks when the producer is unchanged (claude-mpm's `docs/` at 733, 21 and 379 files); two repositories that also changed what gets written kept volume down over short windows (goread2, cloud-native-ref). Broad prose bans failed (ruflo added 293 markdown files in a month under one). Retiring working files at a merge or release lapsed where it relied on memory, and can delete the only record ("Finish deletes the only record of deferred findings"). A named home per kind "reduces contradictions, not volume". The disputes (public or private, delete or keep, index or none, many short files or a few long ones) are set out.

**Judgement.** Named: yes. Pointed somewhere useful: yes.

## What was tried the same day, read against the guide

**One short page per area with four sections.** Chapters 09 ("One page per area, holding several kinds together") and 14 ("One page per area that holds rules, status, current work and deferrals") tell the same cases the same way. In files, no repository keeps all four kinds on one page per area (Inferred). On the forge, msgvault's "Roadmap:" issues hold all four in one body; photocraft's `EPIC-<AREA>` issues hold status, current work and open items, with the rules one link away. What held: the rules part lasted or grew (llm-fw, no-mistakes). What failed: hand-written status on per-area pages faded once several agents wrote to it (photocraft's `ui-parity.md` at 163, 32 and 0 commits in October, November and December), and msgvault's #1215 still says "Ready to merge" after all 13 of its PRs closed unmerged. What it cost: no view across areas in any case. The guide marks the fading side as resting on one owner and the forge cases as weeks to months old. On the axis, chapter 11 says "When the confusion is about which layer a change belongs to, and the layers cut across areas, a page per area holds only its own slice of each layer rule." (an inference), and that no repository compares the two axes.

**"How it should work", as the owner's rules.** Per-area rule files are the part that lasted (llm-fw's six files, no-mistakes' 15 skills), though they grow: no-mistakes' skills went from 84,899 to 208,707 bytes, and 4 test names they list no longer exist. Rulings narrow enough to count, such as "stay generic", held best as checks (14, "A narrow wish turned into a check whose count is the status").

**"Where it stands" per rule.** 14's table of where status comes from is the most useful reading: status "Written by hand by the agent that did the work" "Decayed within days to weeks"; status "Measured from the product on every change" stayed true where it existed; a model's dedicated pass was "True on the day; swings with how hard the auditor looked". Hand status lasted only on single-owner projects where one driver wrote it at a fixed step (planner, Avonic), which is the owner's own position if the owner writes it. The paragraph added after round 4 ties the area page to the investigation: msgvault's #2553 is "Read against `main` at `4169316`", and the inference is that "a status part dated against a commit says what it is, a record true on that date, while an undated status cell invites being read as current." The guide says plainly that dating was not shown to keep any area page truer.

**"Being worked on now".** 09's "A short hand-kept list of what is being worked on now" and 14's paragraph on it. forge-os-trial's `PENDING.md` reached 2,938 lines with 25 stacked headers before a cut; seLe4n's file is 7,881 lines; Murmur's tool-kept list is empty at HEAD. The tasks-axi reader: the list is "accurate when an orchestrator writes it" and "drifts or rots when it depends on an agent remembering". 14 infers that "a "now" list held where a person or an orchestrator wrote it at a known step", and 09 that no repository "shows a hand-kept list of current work that stayed both short and current for months (Inferred)."

**"Deferred", with why and what brings it back.** This is 03's fixed-section family, and 09 and 14 both say so. Items came back elsewhere only where a date or release was checked by something that runs (empirica, rakazo); prose triggers did not fire in any studied case; none of the per-area pages shows a deferred row with a checked way back. msgvault's roadmap #1002 shows the failure on an area page: it closed with its deferred rows inside, and no open issue on either exists.

**A one-screen index.** 09's "One entry point, checked mechanically, or none": hand-kept indexes fell behind when files arrived in a burst (Murmur's research index stopped at 11 files while the folder reached 50); llm-fw's rule is "An unindexed document is one nobody finds."; three documentation gates, an index check among them, caused 63 of 226 failed runs in Nomi; klicker-uzh bans indexes and then had no "where are we" view. msgvault's line, "Indexes should route readers, not repeat implementation status.", and 09's inference that the argument is about what an index carries, separate a routing index from a status index. 02's "One entry point that says where things stand" shows the status-carrying kind going stale (air-action-sports' block now warns "do not trust a number written here"). The guide answers this element well, but no index row leads to it (gap 2).

**Five questions that place a symptom on a layer.** 11's "Triage questions, vocabulary, and asking the code who depends on a thing": exponential's four causes, gastown's "Which repo would the fix be committed to?", beads' reproduction without the orchestrator. Cheap and unmeasured. The most direct warning for this element is that both worked cases found several causes for one symptom, so a question list that stops at one layer misses part of the fix. FHFHockey's blind audit is the stronger, costlier form, seen once.

**Older pages kept as records.** 09's "Records marked as records (brief)": graphty banners 56 design files "so no link breaks"; marking does not reduce the count; banners need upkeep; "Marking also leaves open items written in the marked files where nobody looks for them." 14 states the risk for this case directly: "a move to area pages that keeps the older plans and lists as records can strand their open items the same way, unless each item is moved or closed before the older page is retired." The cases: planner's 447 follow-ups in 151 frozen plans, at most 10 marked; photocraft's `docs/gaps.md`, still saying "This is the work list agents pick from" after the epics took over; seLe4n's counter-rule of archiving a plan only once its obligations are rows in a register. Thin: no per-area case records a check of the older pages' open items at the switch.

**Rules drafted by a model from the owner's past statements.** The index row "A model wrote down my rules from what I had said, and I am not sure they are mine" leads to 05, 14 and 06. 05's "Intent drafted from history, then ratified by the owner": no-mistakes and firstmate landed drafts byte for byte after approval and kept them in daily use where a per-change check read them; FHFHockey reconstructed intent from the owner's conversations; Murmur's ratified draft went almost uncited. 14's "Intent drafted by a model and never ratified": goread2 closed at least 11 of 23 model-proposed items as won't-do or superseded; spec-kitty had 0 of 41 inferred guarantees ratified. 06: fractalengine tags agent defaults `[DEFAULTED]`, "never treated as settled until the user ratifies them", and one session resolved 64 of 72 entries. The limit that matters most: "A draft taken from what was built records the product, not the wish." The guide's reading: "the evidence separates on ratification and use, not on who typed the first draft."

**"Where it stands" read from older documents rather than the product.** Now reachable from its own index row. 14's "Status read from older documents rather than the product" opens: "An investigation that reads documents inherits their age." asupersync's April check accepted file existence and was overturned in three days; magpie found nine "Known gaps" bullets describing shipped capabilities and added that "a name match is not evidence"; jsse's hand-written "~30%" sat beside a measured "99.99%". The counter-rules are short: "Verify live, never recite" and "Never report from the plan".

## The owner's idea, read against the guide

Chapter [14](guide/14-from-wishes-to-checklists.md) tests the owner's idea almost word for word, and the README's contents line for 14 gives its verdict in a paragraph.

**Where the evidence supports it.**

- *Writing the wishes.* Held where the wishes were short and in the owner's words or ratified (FHFHockey's November intent document; the vision files of no-mistakes and firstmate), though a ratified wish could still go unused (Murmur). "Writing the wish so it can be checked, and so it is owned" gives forms: fractalengine's `[DEFAULTED]` tags, Hexalith's "human-owned intent" blocks, vectorcraft's "measured" and "estimated" labels.
- *Investigations of fit.* This is where false "done" was found again and again: beads_viewer's check found 39 gaps while the tracker read "541/541 beads closed, 0 open", and its vocabulary kept unproven apart from broken ("`UNPROVEN` identifies an unverified promise, not a demonstrated failure"). By inference, the checks worked when they ran the product, when the auditors were not the builders, and when gaps went into the tracker with someone able to work them.
- *A narrow wish turned into a count.* The most consistently kept form, in about 25 independent repositories. graphty's ruling "there are NO SPECIAL LAYER" became a list that went from 103 rows to 13 in a month. For the test case, "stay generic" is such a wish (11's detectors).

**Where it warns.**

- *A standing whole-product checklist kept by hand.* "the evidence does not support the idea as a standing whole-product checklist kept true by hand." llm-fw's plan stopped after 16 days while releases went on; Smana's table lasted about eight days; forge-os-trial's goal checklist was never updated after the day it was written.
- *Status from the agent's ticks or older documents* (the same-day attempt's "where it stands" is the second). air-action-sports' script went from 3 of 95 to 95 of 95 in one day, and an audit eleven weeks later found "a second tier of features looks finished and is actually dead".
- *Scores that swing.* beads_viewer's WORKING count went 25, 33, 34, 39, 12, 41, 4 and 32 across rescores; "The checklist is reliable on what is broken and weak on overall progress."
- *Capacity and attention.* asupersync filed 76 items on 2026-09-04 and 58 are still open; FHFHockey's owner answered about 70 decisions in four days, waived a check, and an outage followed.
- *Where it does not apply.* Wishes about how the product feels; several agents editing one shared status file; no capacity to act on findings.

**Variants that held up elsewhere.** The investigation as a dated event with fresh execution at a pinned commit; narrow wishes as counts that may only fall; a verdict on each change against the written wishes (no-mistakes, firstmate, sirix), which filters incoming change but whose "per-thread verdicts are not rolled up"; and status computed from records (q2, rue). The chapter's closing reading: "Every one of these covers part of the question "where does the product stand against what I wanted". None covers all of it." The thin points are stated: nothing tests the idea directly, and no loop was seen working beyond about three months.

**What the chapter does not connect.** The owner's idea would run inside a three-layer product whose main pain is not knowing which layer a fix lands in. Chapter 14 never says how an investigation's findings were placed on a part or layer before being handed out, and does not link 11's placement material. Its own FHFHockey case says "three audit waves fed 25 fix lanes" without saying that, according to the evidence file, each lane owned exact file patterns and a script showed no file was owned by two lanes (gap 1).

For the owner this is still the most useful chapter in the guide. It confirms the first two steps, says where the third breaks, names the narrower forms that held, and does not hide that none of them answers the whole question.

## Verdict

| Problem | Named | Pointed somewhere useful | Reason |
|---|---|---|---|
| Layers mixed up; which layer a task changes from a symptom | yes | yes | 11 describes blocks, flows and settings in the owner's terms, gives four ways to place a symptom with costs and limits, and warns that one symptom can have causes in several layers. |
| Staying generic against hard-coding | yes | yes | 11's generic-core family has four independent cases with a cost and a failure, links to 14's countable wishes, and now says what the evidence shows, and does not show, about keeping particulars in settings. |
| A fix lands partly, in an unknown layer, and comes back | yes | yes | The index row splits "partly" by cause and sends each kind to its own section in 07, 11, 03 and 02; the thin evidence is stated. |
| Deferring items of a big job, nothing tracked | yes | yes | 03 explains why deferrals vanish and gives leftovers sections, carrying the remainder and checked ways back, each with cost and failure. |
| A giant list of work items does not help | yes | yes | 14 separates a list a person must read from a list a script counts, and gives msgvault's "rows, not queued PRs" and 03's filing bars with their costs. |
| A new markdown file for everything | yes | yes | 09 traces sprawl to its sources, shows purges recurring when the source is unchanged, and gives two cases that held by changing what gets written. |

No problem is unnamed, and no problem has only pointers that lead nowhere useful. Both gaps below are improvements, not blockers.

## Gaps

1. **The owner's idea is not tied back to the layer problem.** Chapter 14's "The investigation as a dated event" and its "Works when" list do not say how an investigation's findings were placed on a part or layer before fixes were handed out, and the chapter does not link 11's investigation that placed a symptom among four layers. In the test case this is the step where the owner's two worries meet: a wish checked against a three-layer product yields gaps, and a gap handed out without its layer is how a fix "lands partly" again. The guide holds the pieces in separate chapters, so the owner has to join them. Where the fix belongs: [guide/14-from-wishes-to-checklists.md](guide/14-from-wishes-to-checklists.md), a sentence or two in "The investigation as a dated event" (FHFHockey paragraph) or "Works when", linking to [guide/11-which-part-does-this-belong-to.md](guide/11-which-part-does-this-belong-to.md#triage-questions-vocabulary-and-asking-the-code-who-depends-on-a-thing), marked as inference where it is one. Evidence: [evidence/FHFHockey-dev-fhfhockey.com.md](evidence/FHFHockey-dev-fhfhockey.com.md) (the November audit's 1,358 calculations in 23 families; `FIX-LANES.md`, where lanes own exact file patterns and a script reports "0 files owned by two lanes, 0 patterns matching nothing"; owner decision 14, which "had to be pushed into "every layer""; the 2026-11-16 blind audit placing the cause among four layers); [evidence/Dicklesworthstone-beads_viewer.md](evidence/Dicklesworthstone-beads_viewer.md) (each goal's status carries file:line evidence and the owning item). The analysis note `/tmp/claude-1000/s/562493055157/scratchpad/synth/analysis/P5.md` records the fix lanes as a placement practice. One repository, so it would be reported as that repository's experience.

2. **Two same-day elements have no row in the symptom index.** The one-screen index and the "what brings it back" field are both answered well in the guide, but no index row leads to either. 09's "One entry point, checked mechanically, or none" (and 02's "One entry point that says where things stand") is reachable only through the chapter's contents; 03's "A way back: a date, trigger or condition, checked by something that runs" is reachable through 03's "In brief" or through the per-area sections of 09 and 14, not from the index rows for deferrals, which name other sections of 03. Where the fix belongs: [guide/README.md](guide/README.md), rows such as "Our index of documents has fallen behind, or says where things stand and is wrong." pointing to [guide/09-a-new-file-for-everything.md](guide/09-a-new-file-for-everything.md) and [guide/02-cannot-tell-what-is-done.md](guide/02-cannot-tell-what-is-done.md), and "I wrote down what would bring a deferred item back, and nothing ever did." pointing to [guide/03-deferred-things-vanish.md](guide/03-deferred-things-vanish.md). Evidence: none new needed; the sections already cite Murmur, llm-fw, Nomi, klicker-uzh and msgvault for the index ([evidence/TeFuirnever-Murmur.md](evidence/TeFuirnever-Murmur.md), [evidence/uzh-bf-klicker-uzh.md](evidence/uzh-bf-klicker-uzh.md), [evidence/kenn-io-msgvault.md](evidence/kenn-io-msgvault.md)), and empirica, rakazo and Fusion for the way back ([evidence/EmpiricaAI-empirica.md](evidence/EmpiricaAI-empirica.md), [evidence/elie222-rakazo.md](evidence/elie222-rakazo.md), [evidence/Runfusion-Fusion.md](evidence/Runfusion-Fusion.md)).

**After this round.** Both gaps were closed afterwards, without a further test round. Chapter 14's "The investigation as a dated event" now has a paragraph, "Handing out what an investigation finds", which gives FHFHockey's fix lanes (each brief lists the exact files its lane owns, and a script, with its documented exceptions, found "0 files owned by two lanes, 0 patterns matching nothing") and links chapter 07 and chapter 11's [triage questions](guide/11-which-part-does-this-belong-to.md#triage-questions-vocabulary-and-asking-the-code-who-depends-on-a-thing). The symptom index has two new rows: "I noted why I put something off, but nothing brings it back when the time comes." leads to 03's "A way back: a date, trigger or condition, checked by something that runs", and "Our one-page index of the documents has fallen behind, or nobody opens it." leads to 09's "One entry point, checked mechanically, or none" and 02's "One entry point that says where things stand".
