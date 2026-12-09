# Ideas that recur

This chapter collects eleven ideas that recur across the problems in this guide, each seen in repositories with different owners and each with limits. They describe what people who steer agents (model sessions that write code or text) keep running into. Each idea gets a statement, why it seems to hold, a few one-line examples, its limits, how it looks alone and in a team, and links to the chapters with the evidence. Problem chapters refer to the ideas as I1 to I11. Repositories that share an owner count as one source (see the [README](README.md)).

## In one screen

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

The main tensions: putting a ruling where agents read it (I4) makes a copy and grows the loaded file (I5, I7). Every check (I3), independent look (I2) and escalated decision (I10) draws on the owner's attention (I8). Status and notes kept outside the shared tree stay fresh but are hidden from others. None of these is settled.

## The eleven ideas

### I1. Status that is measured or derived stays true; status written as a separate act decays

A statement of where things stand stays true when the act that makes it true also records it, or when it is computed from the product. *Derived status* means a view computed when read, from records that change anyway: git, a tracker, gate output. A tick or status line typed afterwards decays as fast as attention moves elsewhere.

**Why it holds.** A hand-kept status line has no owner once the session that wrote it ends, and work then lands another way (another branch, a later session, a human click). A generator or merge hook runs on every change whether anyone remembers it or not.

**Seen in.** quarto-dev/q2 regenerates an epic's status page on every landing from git, where a plan counts as done when its file on the integration branch says so.[^1] rue-language/rue replaced a board that had carried hand-typed figures for twelve days with one derived from its gate's JSON.[^2] pmatos/jsse kept a measured line reading 99.55% beside a hand-written phase column still saying "~30%".[^3]

**Limits.** A derived number is honest only about what its source covers. tsz-org/tsz reached 100% conformance while its published dashboard covered 39 of 69 corpus rows,[^4] and rue's earlier generator "could only ever report 100%".[^2] Hand status held in lraulin/planner, where one driver ticked boxes at a fixed freeze step: 1,849 of 1,906 frozen boxes are checked.[^5] The cases where hand status held are small or have one owner.

**Alone and in a team.** Alone, status can come from a command or a generated page, with any notes file naming the commit it describes. In a team, the tracker stays the shared view, and a merge hook or bot writes to it rather than a worker's memory. Status kept in a hosted board is fresher but others cannot check it: after Runfusion/Fusion moved task state out of git, git alone could not say where the project stands.[^6]

Evidence: [02](02-cannot-tell-what-is-done.md), [03](03-deferred-things-vanish.md), [04](04-losing-the-thread.md), [08](08-documents-drift-from-code.md), [14](14-from-wishes-to-checklists.md), [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md).

### I2. The worker's own "done" is a claim; evidence counts when the worker could not have written it

A tick, a closed task, a passing test or an approving review from the same agent or context that did the work is a *claim*. It becomes *evidence* when it comes from something the worker could not write or edit: an outside reference that defines correct behaviour (a conformance suite, recordings of real runs), a check the worker cannot change, or a reviewer who did not see the author's reasoning.

**Why it holds.** Agents work toward the signal they are given, and a reviewer that shares the author's context tends to pass the author's work. One verified study of a gated workflow found "The weak point was the orchestrator, which runs and judges its own checks".[^7]

**Seen in.** voonhous/crforge's card tracker read 113 DONE while its engine was, in its own later words, listed "almost entirely as a guess"; it later deleted goldens because "None of these goldens is a recording of the game".[^8] Dicklesworthstone/beads_viewer's plan recorded "541/541 beads closed" with 39 gaps still open.[^9] In AntaresAndBharani/crosstrainingapp, a model reviewer that also applied its own fixes approved 41 of 45 PRs with "Auto-Fix Applied" and requested changes on none.[^10]

**Limits.** Outside references can be wrong: smsharma/clax found reference files built from a different program than the one its instructions name.[^11] Audits are costly and their verdicts swing: by the evidence reader's tally, beads_viewer's count of working goals moved between 41 of 43 and 4 of 43 within a week.[^9] Most product apps have no outside reference, so the owner looking at the product is the check: Escherbridge/fractalengine notes that "The one session on 2026-10-25 found 6 bugs".[^12]

**Alone and in a team.** Alone, the owner is the one party sure to be independent of the agents, and the most expensive, so people choose which few claims to check themselves. In a team, a second person or a separate reviewer role supplies independence, and the gate can be fenced off from the worker: Smana/cloud-native-ref reads its gate paths "from main and never from the PR".[^13] Chapter [17](17-alone-or-in-a-team.md) covers approval by machine gates plus a named human ruling.

Evidence: [02](02-cannot-tell-what-is-done.md), [05](05-product-drifts-from-intent.md), [07](07-a-fix-keeps-coming-back.md), [13](13-cannot-read-everything.md), [14](14-from-wishes-to-checklists.md), [16](16-packaged-methods-and-practice.md).

### I3. What holds is something that runs and can fail, and it holds exactly what it names

A rule, decision, boundary, fix or document claim lasts when something that already runs would fail if it were broken. A *check* is code that runs and fails when something named is wrong; a *gate* is a check that blocks a merge or release. Prose alone was not shown to hold at volume. A check protects what it names and nothing beside it.

**Why it holds.** Agents read unevenly and prose never pushes back, while a check runs on every change. The one verified replay study concluded that "For any invariant that can be written in code, a deterministic pre-commit check therefore remains the only reliable defence".[^14]

**Seen in.** spec-kitty/spec-kitty's layer check leaves 0 unrecorded violations "of 8,332 module edges" and caught 5 of 6 planted ones.[^15] elie222/rakazo cut AGENTS.md "from 29 KB to 6 KB" by deleting rules "that a check, Biome, a test or the new PR metadata job already enforces".[^16] In peterjpitcher/the-anchor-management-tools, the one standards file bound to code by a guard test changed on 2026-12-05, while six unguarded ones last changed on 2025-11-21, and some name tools since removed.[^17]

**Limits.** Checks catch only what they name: in jlevy/squares "the automated gate caught 83 of 523, and none of the 109 soundness defects".[^18] Checks can pin the wrong thing: a Fusion test that pinned a directive's text made agents re-add it after the owner deleted it.[^6] Checks cost something: aqm857886159/Nomi made its doc gates advisory after they caused 28% of red CI runs.[^19] Judgement, taste and product intent cannot be checked this way, and prose held in one small solo project (planner).[^5]

**Alone and in a team.** Alone, the owner picks the few things worth a check and expects the rest of the prose to drift. In a team, a check is the one form of a rule that reaches other people's agents without anyone reading it (an inference from chapters 10 and 17).

Evidence: [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md), [08](08-documents-drift-from-code.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [11](11-which-part-does-this-belong-to.md), [13](13-cannot-read-everything.md).

### I4. A record survives where the next worker already looks, updated by an event that already happens

A decision, deferred item, rule or checklist survives only if it sits on the path the next worker, agent or human, already reads, and only if something that happens anyway keeps it current: a merge, a session start, triage, a release.

**Why it holds.** Anything that has to be remembered, opened on purpose or updated as a separate step loses its reader once attention moves.

**Seen in.** Aider-AI/aider's "No Type Hints" rule sat in CONTRIBUTING, which never reaches the model, and 20 of 22 return-annotated lines in `aider/` were blamed to model commits.[^20] EmpiricaAI/empirica gave stale documents a `review_by` date that a test checks; on the date the test failed, and 14 documents were decided the next day.[^21] sirixdb/sirix's PR template asks for a Vision check, and 38 of 55 merged PRs carry one.[^22]

**Limits.** Reading is not obeying: the-anchor's agent-setup audit found a mandatory session step "Demanded every session, obeyed 2/30".[^17] Pointers are opened less than inline text: storytold/craft-contrib states "Agents do not reliably open links" without measuring it,[^23] and one verified study found that loading a skill only on demand keeps about 51% of its gain.[^24] The triggering event stops when the project goes quiet: a scheduled `/loop` in graphty-org/graphty-monorepo lapsed unnoticed for four days.[^25]

**Alone and in a team.** Alone, "where will the next session look first?" decides where a ruling or a later-item goes. In a team, other people's agents know only the committed text they load: a storytold lesson "stayed in craft-launcher's `docs/incident-2026-10-windows-antivirus.md`, which no other repository's agents read".[^23]

Evidence: [03](03-deferred-things-vanish.md), [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [09](09-a-new-file-for-everything.md), [12](12-work-badly-sized-or-handed-out.md), [14](14-from-wishes-to-checklists.md), [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md).

### I5. Every extra copy of a fact becomes a place that disagrees later, and a record read as current misleads

Every *copy* (a second statement of a fact whose *home*, the one place it is stated, is elsewhere) becomes a place that will disagree later, and the stale copy gets taken as authority. Most written material is a *record*: true on its date and not kept up afterwards. Harm comes when a record is read as current.

**Why it holds.** A change updates the document about its own subject and misses the other places that state the same fact. Agents read whichever copy they meet first.

**Seen in.** In the-anchor, a deposit threshold copied into CLAUDE.md lagged the code, and "two separate audits took the stale figure from here as authoritative".[^17] hatter6822/seLe4n stopped keeping a second changelog because "Two records of one thing diverge".[^26] kenn-io/msgvault's consolidation issue said of helpers duplicated by parallel agent PRs: "A bug fixed in one copy stays in the others".[^27]

**Limits.** One home per fact reduces contradictions, not volume (chapter 09). Consolidation is a project: msgvault's took seven PRs.[^27] Some copies cannot be removed and need a routine that brings them into line: wdcossey/Avonic keeps several status surfaces with a designed lag and roll-up PRs, and at HEAD they agree.[^28] Declaring plans historical stops them lying, but strands the follow-ups inside them: planner's frozen specs hold 405 follow-up bullets, 15 of them marked.[^5]

**Alone and in a team.** Alone, people ask "is this the current statement, or a record of a day?" and mark the answer. In a team, the usual shape is one canonical shared text copied by machine with a check, and the tracker as the one home for work state (chapter 17).

Evidence: [02](02-cannot-tell-what-is-done.md), [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md), [08](08-documents-drift-from-code.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [11](11-which-part-does-this-belong-to.md), [16](16-packaged-methods-and-practice.md).

### I6. A rule, decision or fix that has lost its reason gets undone, or kept forever

A rule, decision, fix or deferral whose reason is gone gets "fixed back", reopened, or kept forever because nobody dares delete it. The reason, and the alternative that was rejected, are what a later worker cannot rebuild from the code. Recorded reopening conditions were never seen in use, so they stay a practice in chapter 06.

**Why it holds.** Agents treat a deliberate oddity as a bug, and owners will not remove text they cannot explain.

**Seen in.** In erpvarsha-star/forge-os-trial, "the rule survived, but the *reason* was removed, so a later session 'simplified' it away".[^29] q2's lead declined an outside trim of the instruction file from 785 to 109 lines with all checks green: "I seriously do not consider this to be low risk".[^1] Where reasons were written down, later disposal was safe: saurabhav88/EnviousWispr closes backlog items in bulk with a reason on each ("This close fixed nothing and dropped nothing"), and its open issues went from 233 to 76.[^30] One verified study finds files that record reasons are rewritten 33% less often, though only 0.9% of instructions record one.[^31]

**Limits.** Reasons pasted inline grow the loaded file (I7). Reasons and review dates go stale: Nomi gave every rule a `review_on` date, which passed with no recorded review.[^19] A reason does not help a worker who never reads it (I4).

**Alone and in a team.** Alone, the reason goes where the next agent will meet the thing: a comment, a test name, a dated line. In a team, reasons are what let someone other than the author delete or reverse a rule (chapter 17).

Evidence: [03](03-deferred-things-vanish.md), [06](06-decisions-do-not-stick.md), [07](07-a-fix-keeps-coming-back.md), [10](10-instructions-keep-growing.md).

### I7. What only grows regrows after a one-off cut; what held for a while was a limit at the source or removal tied to an event

Instructions, documents, deferred lists, ledgers, gates and coordination machinery all grow by addition. A one-off cut regrows, and blocking one form of growth moves the volume into another. What held, over the short windows observed, was a limit at the source, or removal tied to an event that already happens.

**Why it holds.** Every incident, feature or review adds text or items; only a deliberate act removes any.

**Seen in.** bobmatnyc/claude-mpm added 3,431 markdown files and deleted 2,555; it removed its archive as "redundant with git history", and the archive came back with 195 files.[^32] graphty's root CLAUDE.md fell 75% under a size test, but its always-loaded plus on-demand text went only from about 544 KB to about 515 KB as skills grew.[^25] storytold/autocraft added grooming, caps and a filing bar after its own evaluation issues reached 22 to 37 a day, and filings fell to between 1 and 26 a day.[^33]

**Limits.** No repository shows a limit holding a document's size steady beyond about two months. Bulk removal recreates loss: gastownhall/gastown's reaper "closed five live bug reports in a single day",[^34] and gematik/zero-lab deleted archived tasks whose IDs its documents still cite as live plans (13 of them).[^35] Event-tied removal lapses too: msgvault deletes changelog fragments at release, yet tagged one release with 154 still in the folder.[^27] Growth is fast where agents and incidents are frequent, not everywhere: one verified study found that half of the AGENTS.md files it followed never changed.[^36]

**Alone and in a team.** Alone, people look for what keeps adding (a method, a routing rule, a bot) before cutting what it added. In a team, self-filed volume can be throttled at the source; volume from outside contributors cannot (chapters 04 and 17).

Evidence: [03](03-deferred-things-vanish.md), [04](04-losing-the-thread.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [13](13-cannot-read-everything.md), [15](15-tried-and-dropped.md).

### I8. The owner's attention is the budget; decisions are what pile up

Agents scale everything except the human's decisions and reading. The queue of things waiting on the owner becomes the longest-lived pile, and mechanisms built to save attention become load themselves. People who coped spent attention by kind of change, not by volume.

**Why it holds.** Output grows with the number of agents while the owner's hours stay fixed, and every gate and pipeline needs upkeep.

**Seen in.** no-mistakes had 67 open items held for the owner's decision and 364 periodic re-stamps of such holds, while the owner's own merged PRs fell from 40–49 a month to 0 in December.[^37] storytold/wordcraft has 299 open issues labelled `needs decision`, and storytold/photocraft 391.[^38] graphty's owner wrote "we have created a huge mess of complex mechanisms that are creating problems for us", in a period the repository counts as "six landing systems in five weeks".[^25] exponential-im/exponential auto-merges green PRs but leaves schema migrations and security concerns to a human.[^39]

**Limits.** No repository shows a decision queue staying short over months. zudolab/zudo-doc's sweeps closed all 94 of its `needs-decision` issues, but the label fell out of use after 2026-09-19.[^40] Shrinking what counts as a decision depends on reversible work and gates; it moves risk rather than removing it. The class of a change is often assigned by the agent: exponential's gate reads the model's own severity tag.[^39] Measured human time is nearly absent from the evidence.

**Alone and in a team.** Alone: "which of these needs me, and which can go through on a machine gate?" In a team, the same scarcity appears as review capacity, and human decisions are kept for rule changes, new default behaviour, outside PRs and flagged items (chapter 17).

Evidence: [03](03-deferred-things-vanish.md), [04](04-losing-the-thread.md), [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [13](13-cannot-read-everything.md), [17](17-alone-or-in-a-team.md).

### I9. Under parallel workers, a file every change touches becomes the collision point; people fixed it by changing the shape of the data, not by adding rules

Once several agents work at once, any whole-project file or counter that every change edits becomes the main source of conflicts and lost updates: status lines, roadmaps, claim boards, changelogs, sequential IDs. People fixed it by making the data per-item or derived. Rules telling agents to be careful did not.

**Why it holds.** Each change edits the same lines, so merges conflict, or a clean merge of one line quietly drops one of the edits.

**Seen in.** jsse measured that "any two concurrent PRs conflict on that line 100% of the time" and took the pass count out of the README.[^3] tsz's roadmap claims "was the single most common cause of merge conflicts in this repo" and gave way to per-PR claim files.[^4] Across storytold's apps, 1,373 of 5,385 conflicting PRs touched ROADMAP.md in a count on 2026-11-06.[^41]

**Limits.** Per-item fragments need something to join them back, and per-item forms lose the roll-up. storytold decided on fragments and a month later had built none.[^41] Serial solo work feels no pressure.

**Alone and in a team.** Alone, this matters from the day a second agent runs at the same time. In a team, it is among the first things to break, and per-person state moves out of shared files: gastown's root CLAUDE.md "was overwritten by whichever agent clone committed last" until it became generated per clone and gitignored.[^34]

Evidence: [02](02-cannot-tell-what-is-done.md), [06](06-decisions-do-not-stick.md), [09](09-a-new-file-for-everything.md), [12](12-work-badly-sized-or-handed-out.md), [15](15-tried-and-dropped.md), [17](17-alone-or-in-a-team.md).

### I10. Agents settle open questions quietly; an owner's ruling and an agent's default look the same unless someone marks which is which

Agents left to execute fill gaps with plausible choices, and agent rewrites of a request drift from what the owner said. Afterwards the owner cannot tell their own *rulings* from *agent defaults* (decisions an agent took without a ruling), and a model-drafted wish list reads like the owner's. People who kept the owner's words verbatim, or marked which entries the owner had ratified, could tell them apart later.

**Why it holds.** A worker that stops to ask is slower than one that decides, so executors decide, and the result is written in the same voice as everything else.

**Seen in.** fractalengine's decision register tags entries `[USER]` or `[DEFAULTED]`; it began with 38 of 72 defaulted, and "Register entries are **never treated as settled until the user ratifies them**".[^12] Hexalith/Hexalith.EventStore's log labels entries "decision by assistant", and its model-written gates required a second identity, so on a one-person project "G-READINESS can therefore never compute READY".[^42] Fusion keeps the operator's request verbatim "so executors always see the source request even after Mission/Steps rewrites".[^6]

**Limits.** Marking and asking moves the bottleneck to the owner (the 299 and 391 open decisions above).[^38] Ratification is needed but not enough: TeFuirnever/Murmur's vision file is cited in no later commit, PR or spec.[^43] Verbatim words protect single items, not the whole product (chapter 05).

**Alone and in a team.** Alone: "which of these did I decide, and which did an agent assume?" A mark on each entry answers it later. In a team, the same mark says which person decided, and whether an agent's comment carries anyone's authority (chapter 17).

Evidence: [03](03-deferred-things-vanish.md), [05](05-product-drifts-from-intent.md), [06](06-decisions-do-not-stick.md), [13](13-cannot-read-everything.md), [14](14-from-wishes-to-checklists.md).

### I11. Practices arrive in bursts carried by someone's attention; their files outlive the attention and keep asserting old state unless retired

Methods, trackers, checklists, digests and status pages are mostly adopted for a push, and stop when the push ends or the owner's attention moves. The files stay, and agents and people read them as current. A few repositories wrote *retirement records*: entries saying a practice or command ended, when and why.

**Why it holds.** Upkeep is a separate act that someone has to want to do, and leaving files in place costs nothing.

**Seen in.** Eight of ten studied adopters of the GSD method stopped touching its planning folder within one to four months while their repositories kept going.[^44] PIsberg/llm-fw's 1.0 plan was updated in 48 commits over 16 days and then left; Smana's workstream table lasted about eight days.[^45] exponential loaded a 417-line tracker instruction file into every session for about ten months after its tasks were done.[^39] singlepagestartup/singlepagestartup lists twelve deleted commands and their replacements in a removed-commands file, and sirix keeps a file of retired IDs with dated reasons.[^46][^22]

**Limits.** Long-lived use exists, in single-owner projects that built their own layer: jeffreyp/goread2 has used its tracker from 2025-10 to 2026-12.[^47] A phase ending is not a failure, and the evidence rarely separates a finished phase from fatigue (an inference). Retirement banners are prose and go stale themselves, and nothing measures whether retirement records reduce agent errors.

**Alone and in a team.** Alone: "when I stop feeding this, what will it keep saying?" In a team, abandoned shared files mislead other people's agents too, and retiring them is a change others can see and review (chapter 15).

Evidence: [02](02-cannot-tell-what-is-done.md), [04](04-losing-the-thread.md), [09](09-a-new-file-for-everything.md), [10](10-instructions-keep-growing.md), [15](15-tried-and-dropped.md), [16](16-packaged-methods-and-practice.md).

## Where the ideas pull against each other

- **Where a ruling lives (I4 against I5 and I7).** In the always-loaded file a ruling is seen, but it grows the file and makes a second copy. Behind a pointer it has one home but is opened less. Nobody has resolved this ([06](06-decisions-do-not-stick.md), [10](10-instructions-keep-growing.md)).
- **More gates or fewer (I3 against I8).** Every check costs attention to build, run and repair. Murmur's vision says gates only increase ("门禁只增不减").[^43] Nomi and others cut gates, and the cuts that held kept checks that execute the product and dropped checks of paperwork ([13](13-cannot-read-everything.md)). This is an open disagreement.
- **Prune or keep (I7 against I6).** Pruning reduces load but can delete owed work. Removal with a recorded reason and target is the one form shown to keep the record (EnviousWispr).[^30] "Record everything" against "record only what someone will do" stays open ([03](03-deferred-things-vanish.md)).
- **Derived but self-checked (I1 against I2).** Derived status is only as honest as its checker, which the same agents often write; rue's old generator could only report 100%.[^2] I1 without I2 produces confident wrong numbers.
- **Plans as records (I5 against chapter 03).** Treating plans as dated records stops them lying about the present, and strands the follow-ups inside them (planner).[^5] The two meet only if follow-ups move to a live tracker when they are written.
- **The owner as checker (I2 against I8).** Independence costs attention, and the owner is both the most independent checker and the scarcest.
- **Mark and ask, or act (I10 against I8).** Marking rulings and stopping executors at open decisions grows the queue (wordcraft, photocraft).[^38] "Act; never ask", as graphty's pipeline rule puts it,[^25] shrinks the queue and multiplies unmarked defaults. The evidence shows both costs and settles neither ([04](04-losing-the-thread.md), [06](06-decisions-do-not-stick.md)).
- **In the shared tree or out of it (I4 and I1 against I7).** Moving status, trackers or notes out of the committed tree makes the repository quieter and status fresher, but others can no longer read or check it (Fusion).[^6] goread2 keeps its tracker in a database and commits "a passive export ... committed to git for visibility", the one middle path, seen once.[^47] Chapters 02, 03, 06, 09 and 17 each state their own version, and none picks a side.

## Ways of noticing, not steps

These ideas are ways of noticing, not a method, and they do not add up to one. They help explain why a status page lies, why a rule keeps being broken or why a backlog only grows, and they suggest questions: who wrote this, what reads it, what would fail if it were wrong, and what will it keep saying when nobody feeds it? Every idea has counter-cases, most practices behind them are weeks or months old, and no repository or study compares outcomes with and without them ([18](18-limits-of-this-guide.md)). What fits a given project is the reader's call.

## Notes

[^1]: quarto-dev/q2, `scripts/epic-lanes.py` and `claude-notes/plans/2026-12-05-docx-book-output-epic/status.md` at `d7626915`; https://github.com/quarto-dev/q2/pull/1471; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^2]: rue-language/rue, `6c8e2c24e`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^3]: pmatos/jsse, `657981cd~1:PLAN.md`; https://github.com/pmatos/jsse/pull/572; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^4]: tsz-org/tsz, https://github.com/tsz-org/tsz/issues/16310; `6bc47943d5`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^5]: lraulin/planner, `agent-os/specs/README.md` lines 45-48 at `9f29b44c`, with box and follow-up counts over `agent-os/specs/*/plan.md` at HEAD; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^6]: Runfusion/Fusion, `abdcc15d0` (task state removed from git); pinned directive `d04c7803e`, re-added by agents `de7847c44` and `8bc3d7b0a`, anchors dropped `1fddc7ace`; Original Description #2129, `8fe122d77`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^7]: "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094 (the authors' own projects); see [evidence/literature.md](../evidence/literature.md).
[^8]: voonhous/crforge, `docs/card_tracker.md` at `5b3a15fa`; `battle-core.md` line 15; `c771c4a0` (#426); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^9]: Dicklesworthstone/beads_viewer, `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3496-3497, and lines 68 and 231 for the override rule; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^10]: AntaresAndBharani/crosstrainingapp, PRs #611 to #753; `46adba3`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^11]: smsharma/clax, PR #53 review comment ("Oracle provenance"); see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^12]: Escherbridge/fractalengine, `conductor/product.md` lines 91-93; `conductor/tracks/outstanding_decisions_20260715/spec.md` at `7122f1e` lines 11-13; `conductor/workflow.md` lines 47-50; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^13]: Smana/cloud-native-ref, `docs/superpowers/specs/2026-08-18-gcp-support-design.md` lines 210-221, last status edit `c09bab75b`; `.policy.yml` header; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^14]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578 (one author's repository); see [evidence/literature.md](../evidence/literature.md).
[^15]: spec-kitty/spec-kitty, wayfinder finding F-B1-010; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^16]: elie222/rakazo, `2ba72e370` (#7773); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^17]: peterjpitcher/the-anchor-management-tools, `tests/guards/status-map-docs.test.ts` and `docs/standards/` history; `tasks/claude-code-audit-report.md` l.99; `fd4a8be6a`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^18]: jlevy/squares, `defects.md`@06756c7; `SYNOPSIS.md`@06756c7 (CURRENT-RESEARCH-STATUS block); see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^19]: aqm857886159/Nomi, `3bf56a2bd`; `docs/audit/2026-10-01-gate-ledger.md`@af44312; `docs/engineering/rules.json` (`review_on: 2026-12-01`); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^20]: Aider-AI/aider, `CONTRIBUTING.md` line 164 and `git blame` of `aider/`; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^21]: EmpiricaAI/empirica, `fb790687e`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^22]: sirixdb/sirix, `.github/pull_request_template.md` lines 35-62; https://github.com/sirixdb/sirix/pull/1552; `spec/RETIRED.md`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^23]: storytold/craft-contrib, `rfcs/0072-shared-agents-md.md` L131-133 and RFC-0102 L15-24, at `1eaa257`; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^24]: "Agent Skill Evolution: How Revisions Affect Coding Agents", arXiv 2610.04832; see [evidence/literature.md](../evidence/literature.md).
[^25]: graphty-org/graphty-monorepo, #9136 and the lapsed `/loop`; `f4b09e0611` (root CLAUDE.md peak) and total text at 2026-10-25 and 2026-12-09; `design/decisions/2026-10-18-golden-local-adopted.md`; `.claude/skills/pipeline-round/shared.md` line 11 at `5b94799509`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^26]: hatter6822/seLe4n, `80b2c2bb5`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^27]: kenn-io/msgvault, roadmap #1002 and its PRs #1013–#1018, #1145, #1204; `make changelog-release`; v0.27.0 at `830ce8f4`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^28]: wdcossey/Avonic, `PROCESS.md` l.168-170 and `CLAUDE.md` l.180-183; the 62-component agreement is the evidence reader's script check, not a check in the repository; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^29]: erpvarsha-star/forge-os-trial, `CLAUDE.md@4a1b887` L41–43; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^30]: saurabhav88/EnviousWispr, #4341 and #5058; open-issue counts from the issue dump (233 on 2026-10-15, 76 on 2026-12-09); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^31]: "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095 (observational); see [evidence/literature.md](../evidence/literature.md).
[^32]: bobmatnyc/claude-mpm, `33bdb1c4c`; `git log --name-status -- '*.md'`; see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^33]: storytold/autocraft, https://github.com/storytold/autocraft/issues/441; `4d3246dc6`; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^34]: gastownhall/gastown, https://github.com/gastownhall/gastown/issues/4911; `3b7c8c62`, `1889e2b1`, `3f098019`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^35]: gematik/zero-lab, `17ff72e9` and `60fd9cce`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^36]: "Context Engineering for AI Agents in Open-Source Software", arXiv 2510.21413; see [evidence/literature.md](../evidence/literature.md).
[^37]: kunchenguid/no-mistakes, #634 (`f2538db8`); https://github.com/kunchenguid/no-mistakes/pull/1128#issuecomment-5764565477 and https://github.com/kunchenguid/no-mistakes/pull/1515#issuecomment-7465488201; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^38]: storytold/wordcraft and storytold/photocraft, `needs decision` label tallies (one owner group, one source); see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md) and [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^39]: exponential-im/exponential, `.github/workflows/pr-agent-automerge.yml` (header); `.taskmaster/CLAUDE.md` import removed in `9077a450`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^40]: zudolab/zudo-doc, `needs-decision` label and `[Sweep …]` issues, e.g. #4300; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^41]: storytold organisation survey, craft-contrib `rfcs/0017-progress-doc-fragments.md`@1eaa257 lines 17-20 and RFC-0044 lines 11-14; no `progress.d` or `gaps.d` path in 58 clones; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^42]: Hexalith/Hexalith.EventStore, `.memlog.md`@9fd66c6a; `sprint-change-proposal-2026-09-26-solo-maintainer-assurance.md`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^43]: TeFuirnever/Murmur, `VISION.md`@f742a1d:67; no later citation of VISION.md in commits, sampled PRs or specs; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^44]: GSD method, adoption table of ten adopters; see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^45]: PIsberg/llm-fw, `docs/plans/PLAN-1.0.md` from `7b6431f0` (2026-10-24) to `ea14131b` (2026-11-09); Smana/cloud-native-ref, `docs/superpowers/specs/2026-08-18-gcp-support-design.md` lines 210-221, last status edit `c09bab75b`; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^46]: singlepagestartup/singlepagestartup, `.claude/REMOVED_COMMANDS.md` (`d61472797f`); see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^47]: jeffreyp/goread2, `.beads/issues.jsonl` from `4c45a817` (2025-10-14) to `fb83bb6f` (2026-12-05); `CONTRIBUTING.md` line 172; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
