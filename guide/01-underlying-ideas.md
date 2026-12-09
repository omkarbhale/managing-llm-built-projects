# Ideas that recur

This chapter collects eleven ideas that recur across the problems in this guide, each seen in repositories with different owners, each with limits. They describe what people who steer agents (model sessions that write code or text) keep running into. The first section is the short version: each idea in one line, and the questions it suggests. The rest gives each idea's reason, examples, limits, a note on working alone and in a team, and the chapters with the evidence, then the tensions between the ideas. Problem chapters call the ideas I1 to I11; repositories sharing an owner count as one source ([README](README.md)).

## The short version

- **I1.** Status that is measured or derived stays true; status written as a separate act decays.
- **I2.** The worker's own "done" is a claim; evidence counts when the worker could not have written it.
- **I3.** What holds is something that runs and can fail, and it holds exactly what it names.
- **I4.** A record survives where the next worker already looks, updated by an event that already happens.
- **I5.** Every extra copy of a fact becomes a place that disagrees later, and a record read as current misleads.
- **I6.** A rule, decision or fix that has lost its reason gets undone, or kept forever.
- **I7.** What only grows regrows after a one-off cut; what held for a while was a limit at the source or removal tied to an event.
- **I8.** The owner's attention is the budget; decisions are what pile up.
- **I9.** Under parallel workers, a file every change touches becomes the collision point; people fixed it by changing the shape of the data, not by adding rules.
- **I10.** Agents settle open questions quietly; an owner's ruling and an agent's default look the same unless someone marks which is which.
- **I11.** Practices arrive in bursts carried by someone's attention; their files outlive the attention and keep asserting old state unless retired.

### Questions to ask

The ideas suggest these questions, to ask in any order of one file, status line or habit:

- **I1.** Was this status computed from something that changes anyway, or typed afterwards? Which commit does it describe?
- **I2.** Could the worker that did this work have written the thing that says it is done?
- **I3.** What would fail if this were wrong, and what does that check not name?
- **I4.** Where will the next session look first, and what routine event keeps this current?
- **I5.** Is this the current statement, or a record of a day? Where is this fact's one home?
- **I6.** When a later worker meets this oddity, where will it find the reason?
- **I7.** What keeps adding to this, and what, if anything, removes from it?
- **I8.** Which of these needs me, and which can go through on a machine gate?
- **I9.** Which file does every change edit, and what happens when two agents edit it at once?
- **I10.** Which of these did I decide, and which did an agent assume?
- **I11.** When I stop feeding this, what will it keep saying?

In a team, each has a second half: does this reach other people's agents, which know only the committed text they load (I4)?

These ideas are ways of noticing, not a method, and they do not add up to one. They help explain why a status page lies, a rule keeps breaking or a backlog only grows. Every idea has counter-cases, most practices behind them are weeks or months old, and no repository or study compares outcomes with and without them ([18](18-limits-of-this-guide.md)). What fits a given project is the reader's call.

## The eleven ideas in detail

### I1. Derived status stays true; hand-written status decays

A statement of where things stand stays true when the act that makes it true also records it, or when it is computed from the product. *Derived status* is a view computed when read, from records that change anyway: git, a tracker, gate output. A tick or status line typed afterwards decays as attention moves elsewhere.

**Why it holds.** A hand-kept status line has no owner once the session that wrote it ends, and work then lands another way (another branch, a later session, a human click). A generator or merge hook runs on every change, remembered or not.

**Seen in.** quarto-dev/q2 regenerates an epic's status page from git on every landing; a plan counts as done when its file on the integration branch says so.[^1] rue-language/rue replaced a board that had carried hand-typed figures for twelve days with one derived from its gate's JSON.[^2] pmatos/jsse kept a measured line reading 99.99% beside a hand-written phase column still saying "~30%".[^3]

**Limits.** A derived number is honest only about what its source covers. tsz-org/tsz reached 100% conformance in May 2026, and an audit filed on 2026-08-03 found its published compatibility dashboard covered 39 of 69 corpus rows,[^4] and rue's earlier generator "could only ever report 100%".[^2] Hand status held in lraulin/planner, where one person ticked boxes at a fixed step: 1,849 of 1,906 frozen boxes are checked.[^5] That project has one owner and was active for about four and a half months.

**Alone and in a team.** Alone, status can come from a command or a generated page, and notes can name the commit they describe. In a team, a merge hook or bot writes status into the shared tracker. A hosted board is fresher but others cannot check it: after Runfusion/Fusion moved task state out of git, git alone could not say where the project stands.[^6]

Evidence: [02](02-cannot-tell-what-is-done.md), [03](03-deferred-things-vanish.md), [04](04-losing-the-thread.md), [08](08-documents-drift-from-code.md), [14](14-from-wishes-to-checklists.md), [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md).

### I2. The worker's own "done" is a claim

A tick, a closed task, a passing test or an approving review from the same agent or context that did the work is a *claim*. It becomes *evidence* when it comes from something the worker could not write or edit: an outside reference that defines correct behaviour (a conformance suite, recordings of real runs), a check the worker cannot change, or a reviewer who did not see the author's reasoning.

**Why it holds.** Agents work toward the signal they are given, and a reviewer that shares the author's context tends to pass the author's work. One verified study of a gated workflow found "The weak point was the orchestrator, which runs and judges its own checks".[^7]

**Seen in.** voonhous/crforge's card tracker read 113 DONE while its engine was, in its own later words, listed "almost entirely as a guess"; it later deleted goldens because "None of these goldens is a recording of the game".[^8] Dicklesworthstone/beads_viewer's plan recorded "541/541 beads closed" with 39 gaps still open.[^9] In AntaresAndBharani/crosstrainingapp, a model reviewer that also applied its own fixes approved 41 of 45 PRs with "Auto-Fix Applied" and requested changes on none.[^10]

**Limits.** Outside references can be wrong: smsharma/clax found reference files built from a different program than its instructions name.[^11] Audits are costly and their verdicts swing: by the evidence reader's tally, beads_viewer's working goals moved between 41 of 43 and 4 of 43 within a week.[^9] Most product apps have no outside reference (an inference from the repositories studied); there the owner's own look is the check: Escherbridge/fractalengine notes that "The one session on 2026-10-25 found 6 bugs".[^12]

**Alone and in a team.** Alone, the owner is the one checker sure to be independent, and the most expensive, so people pick the few claims they check themselves. In a team, a second person or separate reviewer supplies independence, and the gate can be fenced off from the worker: Smana/cloud-native-ref's merge policy, itself a gate path agents cannot change, is read "from main, never from the PR it evaluates" (chapter [17](17-alone-or-in-a-team.md)).[^13]

Evidence: [02](02-cannot-tell-what-is-done.md), [05](05-product-drifts-from-intent.md), [07](07-a-fix-keeps-coming-back.md), [13](13-cannot-read-everything.md), [14](14-from-wishes-to-checklists.md), [16](16-packaged-methods-and-practice.md).

### I3. What holds is something that runs and can fail

A rule, decision, boundary, fix or document claim lasts when something that already runs would fail if it were broken. A *check* is code that runs and fails when something named is wrong; a *gate* is a check that blocks a merge or release. Prose alone was not shown to hold at volume. A check protects what it names and nothing beside it.

**Why it holds.** Agents read unevenly and prose never pushes back, while a check runs on every change. The one verified replay study concluded that "For any invariant that can be written in code, a deterministic pre-commit check therefore remains the only reliable defence".[^14]

**Seen in.** spec-kitty/spec-kitty's layer check leaves 0 unrecorded violations "of 8,332 module edges" and caught 5 of 6 planted ones.[^15] In peterjpitcher/the-anchor-management-tools, the one standards file bound to code by a guard test changed on 2026-12-05; six unguarded ones last changed on 2025-11-21, and some name removed tools.[^16]

**Limits.** Checks catch only what they name: in jlevy/squares "the automated gate caught 83 of 523, and none of the 109 soundness defects".[^17] Checks cost: aqm857886159/Nomi made its doc gates advisory after they caused 28% of red CI runs.[^18] Judgement, taste and product intent cannot be checked this way, and prose held in one solo project (planner).[^5]

**Alone and in a team.** Alone, the owner picks the few things worth a check and expects the rest of the prose to drift. In a team, a check is the one form of a rule that reaches other people's agents unread (an inference from chapters 10 and 17).

Evidence: [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md), [08](08-documents-drift-from-code.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [11](11-which-part-does-this-belong-to.md), [13](13-cannot-read-everything.md).

### I4. A record survives where the next worker already looks

A decision, deferred item, rule or checklist survives only if it sits on the path the next worker, agent or human, already reads, and only if something that happens anyway keeps it current: a merge, a session start, triage, a release.

**Why it holds.** Anything that has to be remembered, opened on purpose or updated as a separate step loses its reader once attention moves.

**Seen in.** Aider-AI/aider's "No Type Hints" rule sat in CONTRIBUTING, which never reaches the model, and all 22 return-annotated lines in `aider/` were blamed to model commits.[^19] EmpiricaAI/empirica gave stale documents a `review_by` date that a test checks; the test failed on the date, and 14 documents were decided the next day.[^20] sirixdb/sirix's PR template asks for a Vision check, and 38 of the 55 PRs merged since the rule began carry one.[^21]

**Limits.** Reading is not obeying: the-anchor's agent-setup audit found a mandatory session step "Demanded every session, obeyed 2/30".[^16] Pointers seem to be opened less than inline text: storytold/craft-contrib states "Agents do not reliably open links" without measuring it,[^22] and in one verified study, when a skill loaded only on demand, the four agents tested kept about 51% of the gain in how often they took the required action (95% CI 28-75%), and three open models about 38%. The figure is for taking the required action, not for overall task success.[^23] The triggering event stops when the project goes quiet: a scheduled `/loop` in graphty-org/graphty-monorepo lapsed unnoticed for four days.[^24]

**Alone and in a team.** Alone, where the next session looks first decides where a ruling or a later-item goes. In a team, other people's agents know only the committed text they load: a storytold lesson stayed in one repository's incident file, "which no other repository's agents read".[^22]

Evidence: [03](03-deferred-things-vanish.md), [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [09](09-a-new-file-for-everything.md), [12](12-work-badly-sized-or-handed-out.md), [14](14-from-wishes-to-checklists.md), [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md).

### I5. Every extra copy disagrees later; a record read as current misleads

Every *copy* (a second statement of a fact whose *home*, the one place it is stated, is elsewhere) becomes a place that will disagree later, and the stale copy gets taken as authority. Most written material is a *record*: true on its date and not kept up afterwards. Harm comes when a record is read as current.

**Why it holds.** A change updates the document about its own subject and misses the other places that state the same fact. Agents read whichever copy they meet first.

**Seen in.** In the-anchor, a deposit threshold copied into CLAUDE.md lagged the code, and "two separate audits took the stale figure from here as authoritative".[^16] hatter6822/seLe4n stopped keeping a second changelog because "Two records of one thing diverge".[^25] kenn-io/msgvault's consolidation issue said of helpers duplicated by parallel agent PRs: "A bug fixed in one copy stays in the others".[^26]

**Limits.** One home per fact reduces contradictions, not volume (chapter 09). Consolidation is a project: msgvault's took seven PRs.[^26] Some copies cannot be removed and need a routine to align them: wdcossey/Avonic keeps several status surfaces with a designed lag and roll-up PRs, and at HEAD they agree.[^27]

**Alone and in a team.** Alone, the question is whether a text says if it is the current statement or a record of a day. In a team, storytold keeps one shared instruction text that is copied into each repository's AGENTS.md, and a check fails a repository whose copy differs;[^22] chapter 17 covers the tracker as the home for work state.

Evidence: [02](02-cannot-tell-what-is-done.md), [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md), [08](08-documents-drift-from-code.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [11](11-which-part-does-this-belong-to.md), [16](16-packaged-methods-and-practice.md).

### I6. A rule that has lost its reason gets undone, or kept forever

A rule, decision, fix or deferral whose reason is gone gets "fixed back", reopened, or kept forever because nobody dares delete it. The reason, and the alternative that was rejected, are what a later worker cannot rebuild from the code. Recorded reopening conditions were never seen in use, so they stay a practice in chapter 06.

**Why it holds.** Agents treat a deliberate oddity as a bug, and owners will not remove text they cannot explain.

**Seen in.** In erpvarsha-star/forge-os-trial, "the rule survived, but the *reason* was removed, so a later session 'simplified' it away".[^28] q2's lead declined an outside trim of the instruction file from 785 to 109 lines, all checks green: "Sorry, but I'm not going to merge a huge change to our workflow like this without a _lot_ of discussion and evaluation first."[^1] Recorded reasons made later disposal safe: saurabhav88/EnviousWispr closes backlog items in bulk with a reason on each, and its open issues went from 233 to 76.[^29] One verified study finds files that record reasons are rewritten 33% less often, though only 0.9% of instructions record one.[^30]

**Limits.** Reasons pasted inline grow the loaded file (I7). Reasons and review dates go stale: Nomi gave every rule a `review_on` date, which passed with no recorded review (an inference from the rule file's commit log).[^18] A reason does not help a worker who never reads it (I4).

**Alone and in a team.** Alone, the reason goes where the next agent will meet the thing: a comment, a test name, a dated line. In a team, reasons let someone other than the author delete or reverse a rule (chapter 17).

Evidence: [03](03-deferred-things-vanish.md), [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md), [10](10-instructions-keep-growing.md).

### I7. What only grows regrows after a one-off cut

Instructions, documents, deferred lists, ledgers, gates and coordination machinery all grow by addition. A one-off cut regrows, and blocking one form of growth moves the volume into another. What held, over the short windows observed, was a limit at the source, or removal tied to an event that already happens.

**Why it holds.** Every incident, feature or review adds text or items; only a deliberate act removes them.

**Seen in.** bobmatnyc/claude-mpm added 3,431 markdown files and deleted 2,495; it removed its archive as "redundant with git history", and it came back with 195 files.[^31] graphty's root CLAUDE.md fell 78% under a size test, but its always-loaded plus on-demand text went only from about 544 KB to about 515 KB as skills grew.[^24] storytold/autocraft added grooming after its own evaluation issues reached 22 to 37 a day, and those filings fell to 1 to 26 a day; when 113 follow-up issues were filed in one day, it added a filing bar and a cap of 15 a day.[^32]

**Limits.** No repository shows a limit holding a document's size steady beyond about two months. Bulk removal recreates loss: gastownhall/gastown's reaper "closed five live bug reports in a single day",[^33] and after gematik/zero-lab deleted its archived tasks, six of its files still cite 13 task IDs that exist nowhere, ten of them as planned work.[^34] Event-tied removal lapses too: msgvault deletes changelog fragments at release, yet tagged one release with 154 still in the folder.[^26] Growth is not universal: in an early (2025) sample of mature, popular repositories, one verified study found 77 of 155 AGENTS.md files (50%) unchanged. Later samples find most files edited: 81.8% of 5,942 instruction sets in one study, and 59% to 67% of context files modified in more than one commit in another.[^35]

**Alone and in a team.** Alone, the question is what keeps adding (a method, a routing rule, a bot), asked before cutting what it added. In a team, self-filed volume can be throttled at the source; volume from outside contributors cannot (chapters 04 and 17).

Evidence: [03](03-deferred-things-vanish.md), [04](04-losing-the-thread.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [13](13-cannot-read-everything.md), [15](15-tried-and-dropped.md).

### I8. The owner's attention is the budget

Agents scale everything except the human's decisions and reading. The queue of things waiting on the owner becomes the longest-lived pile, and mechanisms built to save attention become load themselves. People who coped spent attention by kind of change, not by volume.

**Why it holds.** Output grows with the number of agents while the owner's hours stay fixed, and every gate and pipeline needs upkeep.

**Seen in.** kunchenguid/no-mistakes had 67 open items held for the owner's decision, while the owner's own merged PRs fell from 40–49 a month in July to September to 5 in October, 3 in November and none in December to 2026-12-09.[^36] storytold/wordcraft has 299 open issues labelled `needs decision`, and storytold/photocraft 391 issues with that label, 363 of them open on 2026-12-09.[^37] graphty's owner wrote "we have created a huge mess of complex mechanisms that are creating problems for us" during what the repository counts as "six landing systems in five weeks".[^24] exponential-im/exponential auto-merges green PRs but leaves schema migrations and security concerns to a human.[^38] no-mistakes sorts items by class: its agent merges `restore` and `opt-in` PRs when CI is green and the review bot scores 5/5, while `new-default` ones wait "on the captain".[^36]

**Limits.** No repository shows a decision queue staying short over months. zudolab/zudo-doc's sweeps closed all 94 of its `needs-decision` issues, but the newest issue carrying the label was opened on 2026-09-19 (creation dates; when the label was applied is not recorded).[^39] Shrinking what counts as a decision needs reversible work and gates, and moves risk rather than removing it. The class of a change is often assigned by the agent: exponential's gate reads the model's own severity tag.[^38] Measured human time is nearly absent from the evidence.

**Alone and in a team.** Alone, the owner sorts what needs them from what a machine gate can pass. In a team, the same scarcity shows as review capacity; in no-mistakes, human decisions are kept for changes to VISION.md (its rules), `new-default` behaviour changes and flagged items, while its agent merges outside `restore` and `opt-in` PRs (chapter 17).

Evidence: [03](03-deferred-things-vanish.md), [04](04-losing-the-thread.md), [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [13](13-cannot-read-everything.md), [17](17-alone-or-in-a-team.md).

### I9. Under parallel workers, a file every change touches is where they collide

Once several agents work at once, any whole-project file or counter that every change edits becomes the main source of conflicts and lost updates: status lines, roadmaps, claim boards, changelogs, sequential IDs. People fixed it by making the data per-item or derived. Rules telling agents to be careful did not.

**Why it holds.** Each change edits the same lines, so merges conflict, or a clean merge of one line quietly drops one of the edits.

**Seen in.** jsse measured that "any two concurrent PRs conflict on that line 100% of the time" and took the pass count out of the README.[^3] tsz's roadmap claims "was the single most common cause of merge conflicts in this repo" and gave way to per-PR claim files.[^4] Across storytold's apps, 1,373 of 5,385 conflicting PRs touched ROADMAP.md in a count on 2026-11-06.[^40]

**Limits.** Per-item fragments need something to join them back, and per-item forms lose the roll-up. storytold decided on fragments and a month later had built none as designed: no `progress.d` or `gaps.d` path exists in 58 clones. storytold/vectorcraft keeps 9 progress fragments of its own in `docs/progress/`, with no joiner.[^40] Serial solo work feels no pressure.

**Alone and in a team.** Alone, this starts the day a second agent runs at once. In a team, it is among the first things to break, and per-person state moves out of shared files: gastown's root CLAUDE.md was rewritten for one agent clone after another ("customize CLAUDE.md for joe crew member", "Update CLAUDE.md for polecat furiosa") until it became generated per clone and gitignored.[^33]

Evidence: [02](02-cannot-tell-what-is-done.md), [06](06-decisions-do-not-stick.md), [09](09-a-new-file-for-everything.md), [12](12-work-badly-sized-or-handed-out.md), [15](15-tried-and-dropped.md), [17](17-alone-or-in-a-team.md).

### I10. Agents settle open questions quietly

Agents left to execute fill gaps with plausible choices, and agent rewrites of a request drift from what the owner said. Afterwards the owner cannot tell their own *rulings* from *agent defaults* (decisions an agent took without a ruling), and a model-drafted wish list reads like the owner's. People who kept the owner's words verbatim, or marked which entries the owner had ratified, could tell them apart later.

**Why it holds.** A worker that stops to ask is slower than one that decides, so executors decide, and the result is written in the same voice as everything else (an inference; no repository measured it).

**Seen in.** fractalengine's decision register tags entries `[USER]` or `[DEFAULTED]`; it began with 38 of 72 defaulted, and "Register entries are **never treated as settled until the user ratifies them**".[^12] Hexalith/Hexalith.EventStore's log labels entries "decision by assistant"; its model-written gates required a second identity, so on a one-person project "G-READINESS can therefore never compute READY".[^41] Fusion keeps the operator's request verbatim "so executors always see the source request even after Mission/Steps rewrites".[^6]

**Limits.** Marking and asking moves the bottleneck to the owner (I8). Ratification is needed but not enough: TeFuirnever/Murmur's vision file is cited in no later commit, sampled PR or spec, apart from one research note.[^42] Verbatim words protect single items, not the whole product (chapter 05).

**Alone and in a team.** Alone, a mark on each entry later separates the owner's decisions from an agent's assumptions. In a team, the same mark says which person decided, and whether an agent's comment carries anyone's authority (chapter 17).

Evidence: [03](03-deferred-things-vanish.md), [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [13](13-cannot-read-everything.md), [14](14-from-wishes-to-checklists.md).

### I11. Practices arrive in bursts; their files outlive them

Methods, trackers, checklists, digests and status pages are mostly adopted for a push, and stop when the push ends or the owner's attention moves. The files stay, and agents and people read them as current. A few repositories wrote *retirement records*: entries saying a practice or command ended, when and why.

**Why it holds.** Upkeep is a separate act that someone has to want to do, and leaving files in place costs nothing.

**Seen in.** Eight of ten studied adopters of the GSD method stopped its phase work between one day and about four and a half months after starting, while their repositories kept going.[^43] PIsberg/llm-fw's 1.0 plan was updated in 48 commits over 16 days and then left; Smana's workstream table lasted about eight days.[^44] exponential loaded a 417-line tracker instruction file into every session for about ten months after its tasks were done.[^38] singlepagestartup/singlepagestartup lists twelve removed commands with their replacements, and sirix keeps a file of retired IDs with dated reasons.[^45][^21]

**Limits.** Long-lived use exists in single-owner projects: jeffreyp/goread2 has used its beads tracker from 2025-10 to 2026-12.[^46] A phase ending is not a failure, and the evidence rarely separates a finished phase from fatigue (an inference). Retirement banners and similar labels are prose and go stale themselves: forge-os-trial relabelled a banner reading "RESUME STATE 2 Nov (latest)" that was "four days OLDER than the top block".[^28] Nothing measures whether retirement records reduce agent errors.

**Alone and in a team.** Alone: "when I stop feeding this, what will it keep saying?" In a team, abandoned shared files mislead other people's agents too, and retiring them is a change others can see and review (chapter 15).

Evidence: [02](02-cannot-tell-what-is-done.md), [04](04-losing-the-thread.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md).

## Where the ideas pull against each other

- **Where a ruling lives (I4 against I5 and I7).** In the always-loaded file a ruling is seen, but it grows the file and makes a second copy; behind a pointer it has one home but is opened less ([06](06-decisions-do-not-stick.md), [10](10-instructions-keep-growing.md)).
- **More gates or fewer (I3 against I8).** Every check costs attention to build, run and repair. Murmur's vision says gates only increase unless a recorded alternative replaces them ("门禁只增不减,除非有记录在案的替代方案");[^42] Nomi and others cut gates, keeping checks that execute the product and dropping checks of paperwork ([13](13-cannot-read-everything.md)).
- **Mark and ask, or act (I10 against I8).** Marking rulings and stopping executors at open decisions grows the queue (wordcraft, photocraft).[^37] "Act; never ask", as graphty's pipeline rule puts it,[^24] shrinks the queue and multiplies unmarked defaults ([04](04-losing-the-thread.md), [06](06-decisions-do-not-stick.md)).
- **In the shared tree or out of it (I4 and I1 against I7).** Status and notes kept outside the committed tree stay fresher, but others can no longer read or check them (Fusion).[^6] goread2 keeps its tracker in a database and commits "a passive export ... committed to git for visibility", the one middle path, seen once.[^46]
- **Smaller tensions.** Pruning (I7) can delete owed work; removal with a recorded reason and target (I6) is the one form shown to keep the record (EnviousWispr).[^29] Derived status (I1) is as honest as a checker the same agents often write (I2; rue).[^2] Declaring plans historical (I5) stops them lying but strands their follow-ups: planner's frozen specs hold 447 follow-up bullets, 10 of them containing done, shipped or superseded (chapter 03).[^5] The most independent checker, the owner, is also the scarcest (I2, I8).

None of these is settled ([02](02-cannot-tell-what-is-done.md), [03](03-deferred-things-vanish.md), [09](09-a-new-file-for-everything.md), [17](17-alone-or-in-a-team.md)).

## Notes

[^1]: quarto-dev/q2, `scripts/epic-lanes.py` and `claude-notes/plans/2026-12-05-docx-book-output-epic/status.md` at `d7626915`; https://github.com/quarto-dev/q2/pull/1471 (the lead's closing comment); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^2]: rue-language/rue, `6c8e2c24e`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^3]: pmatos/jsse, `657981cd~1:PLAN.md`; https://github.com/pmatos/jsse/pull/572; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^4]: tsz-org/tsz, https://github.com/tsz-org/tsz/issues/16310 (opened 2026-08-03); `6bc47943d5`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^5]: lraulin/planner, `agent-os/specs/README.md` lines 45-48 at `9f29b44c`, with box and follow-up counts over frozen `agent-os/specs/*/plan.md` at `9f29b44c` (follow-ups: top-level bullets under `##`/`###` Follow-ups headings in 151 frozen plans); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^6]: Runfusion/Fusion, `abdcc15d0` (task state removed from git); Original Description #2129, `8fe122d77`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^7]: "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094 (the authors' own projects); see [evidence/literature.md](../evidence/literature.md).
[^8]: voonhous/crforge, `docs/card_tracker.md` at `5b3a15fa`; `battle-core.md` line 15; `c771c4a0` (#426); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^9]: Dicklesworthstone/beads_viewer, `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3496-3497, and lines 68 and 231 for the override rule; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^10]: AntaresAndBharani/crosstrainingapp, PRs #611 to #753; `46adba3`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^11]: smsharma/clax, PR #53 review comment ("Oracle provenance"); see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^12]: Escherbridge/fractalengine, `conductor/product.md` lines 130-131 at `7122f1e`; `conductor/tracks/outstanding_decisions_20260715/spec.md` at `7122f1e` lines 11-13; `conductor/workflow.md` lines 47-50; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^13]: Smana/cloud-native-ref, `.policy.yml` lines 1-2 at `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^14]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578 (one author's repository); see [evidence/literature.md](../evidence/literature.md).
[^15]: spec-kitty/spec-kitty, wayfinder finding F-B1-010; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^16]: peterjpitcher/the-anchor-management-tools, `tests/guards/status-map-docs.test.ts` and `docs/standards/` history; `tasks/claude-code-audit-report.md` l.99; `fd4a8be6a`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^17]: jlevy/squares, `defects.md`@06756c7; `SYNOPSIS.md`@06756c7 (CURRENT-RESEARCH-STATUS block); see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^18]: aqm857886159/Nomi, `3bf56a2bd`; `.github/workflows/docs-autosync.yml`@af44312 header (the 28%); `docs/audit/2026-10-01-gate-ledger.md`@af44312; `docs/engineering/rules.json` (`review_on: 2026-12-01`); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^19]: Aider-AI/aider, `CONTRIBUTING.md` line 164 and `git blame` of `aider/`; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^20]: EmpiricaAI/empirica, `fb790687e`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^21]: sirixdb/sirix, `.github/pull_request_template.md` lines 35-62; https://github.com/sirixdb/sirix/pull/1552; `spec/RETIRED.md`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^22]: storytold/craft-contrib, `rfcs/0072-shared-agents-md.md` L131-133 and RFC-0102 L15-24, at `1eaa257`; `standards/app-agents.md` (copied between hash-checked markers); the integrity check in storytold/craft-common-actions `70fc5d4`; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^23]: "Agent Skill Evolution: How Revisions Affect Coding Agents", arXiv 2610.04832; see [evidence/literature.md](../evidence/literature.md).
[^24]: graphty-org/graphty-monorepo, #9136; the lapsed `/loop` in `.claude/skills/issue-round/SKILL.md` ("The loop stopped running") and `design/ci/channels-pipeline/budgets-and-trust.md` ("six landing systems in five weeks"); `f4b09e0611` (root CLAUDE.md peak) and total text at 2026-10-25 and 2026-12-09; `design/decisions/2026-10-18-golden-local-adopted.md`; `.claude/skills/pipeline-round/shared.md` line 11 at `5b94799509`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^25]: hatter6822/seLe4n, `80b2c2bb5`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^26]: kenn-io/msgvault, roadmap #1002 and its PRs #1013, #1015–#1018, #1145, #1204; `make changelog-release`; v0.27.0 at `830ce8f4` (`docs/changelog.d/`); see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^27]: wdcossey/Avonic, `PROCESS.md` l.168-170 and `CLAUDE.md` l.180-183; the 62-component agreement is the evidence reader's script check, not a check in the repository; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^28]: erpvarsha-star/forge-os-trial, `CLAUDE.md@4a1b887` L42–44; `a24891e` (the relabelled banner); see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^29]: saurabhav88/EnviousWispr, #4341 and #5058; open-issue counts from the issue dump (233 on 2026-10-15, 76 on 2026-12-09); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^30]: "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095 (observational); see [evidence/literature.md](../evidence/literature.md).
[^31]: bobmatnyc/claude-mpm, `33bdb1c4c`; `git log --name-status -- '*.md'`; see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^32]: storytold/autocraft, https://github.com/storytold/autocraft/issues/441 (grooming); `4d3246dc6` (filing bar and daily cap); see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^33]: gastownhall/gastown, https://github.com/gastownhall/gastown/issues/4911; `3b7c8c62`, `1889e2b1`, `3f098019`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^34]: gematik/zero-lab, `17ff72e9` and `60fd9cce`; task IDs cited outside `backlog/` at `2530f9ae`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^35]: "Context Engineering for AI Agents in Open-Source Software", arXiv 2510.21413; "What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md", arXiv 2610.31715; "Agent READMEs: An Empirical Study of Context Files for Agentic Coding", arXiv 2511.12884; see [evidence/literature.md](../evidence/literature.md).
[^36]: kunchenguid/no-mistakes, triage-marker comments, e.g. https://github.com/kunchenguid/no-mistakes/pull/1128#issuecomment-5764565477 and https://github.com/kunchenguid/no-mistakes/pull/1515#issuecomment-7465488201; merge on green, https://github.com/kunchenguid/no-mistakes/pull/1517#issuecomment-6250202218; owner-authored PRs from the PR list by author and month; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^37]: storytold/wordcraft and storytold/photocraft, `needs decision` label tallies (one owner group, one source; photocraft's open count from GitHub search on 2026-12-09); see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md) and [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^38]: exponential-im/exponential, `.github/workflows/pr-agent-automerge.yml` (header); `.taskmaster/CLAUDE.md` import removed in `9077a450`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^39]: zudolab/zudo-doc, `needs-decision` label and `[Sweep …]` issues, e.g. #4300; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^40]: storytold organisation survey, craft-contrib `rfcs/0017-progress-doc-fragments.md`@1eaa257 lines 17-20 and RFC-0044 lines 11-14; no `progress.d` or `gaps.d` path in 58 clones; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md). storytold/vectorcraft, `docs/progress/` (9 files) from `a666185cc6`, read at `3b9b9682ff`; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^41]: Hexalith/Hexalith.EventStore, `_bmad-output/initiative-eventstore/.memlog.md`@9fd66c6a; `_bmad-output/initiative-eventstore/sprint-change-proposal-2026-09-26-solo-maintainer-assurance.md`@9fd66c6a line 26; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^42]: TeFuirnever/Murmur, `VISION.md`@f742a1d:67; no later citation of VISION.md in commits, sampled PRs or specs, except `docs/research/2026-09-26-seaco-onnx-feasibility-spike.md`@f742a1d:98; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^43]: GSD method, adoption table of ten adopters (first to last phase-work touch); see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^44]: PIsberg/llm-fw, `docs/plans/PLAN-1.0.md` from `7b6431f0` (2026-10-24) to `ea14131b` (2026-11-09); Smana/cloud-native-ref, `docs/superpowers/specs/2026-08-18-gcp-support-design.md` lines 210-221, last status edit `c09bab75b`; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md) and [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^45]: singlepagestartup/singlepagestartup, `.claude/REMOVED_COMMANDS.md` (`d61472797f`); see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^46]: jeffreyp/goread2, `.beads/issues.jsonl` from `4c45a817` (2025-10-14) to `fb83bb6f` (2026-12-05); `CONTRIBUTING.md` line 172; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
