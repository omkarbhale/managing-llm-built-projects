# Things I put off disappear, or pile up

This chapter is about deferrals: work knowingly left for later, such as a follow-up named in a pull request, an out-of-scope item in a plan, a known gap or a TODO. Deferrals fail in two opposite ways. Written wherever the agent happens to be working, they vanish. Routed into one tracker, they survive but often pile up faster than anyone works them off, and the pile tends to end in a bulk cleanup that can lose items again. The owner's decision queue as a load is in [04](04-losing-the-thread.md), decision records in [06](06-decisions-do-not-stick.md), packaged trackers compared in [16](16-packaged-methods-and-practice.md), and archives as sprawl in [09](09-a-new-file-for-everything.md).

What to do about it, rather than what happened: [playbook 03](../playbook/03-deferred-things-vanish.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- Deferrals vanish when a follow-up is never picked up, and pile up when a tracker only grows and lists finished work as open. Inferred: bulk cleanup of the pile can lose items again. [How to recognise it](#how-to-recognise-it)
- They are written in a PR, plan or TODO where work happened, not where work starts. Containers close, untriaged tool changes drop items, agents defer to finish, and capture outruns closure. [Why it happens](#why-it-happens)
- A fixed leftovers section makes deferrals visible, but keeps them alive only if each line moves to where work starts. [Name the leftovers in a fixed section, then move each one to where work is picked up](#name-the-leftovers-in-a-fixed-section-then-move-each-one-to-where-work-is-picked-up)
- One live tracker keeps items findable but fails when nobody reads it. Inferred: it removes parallel lists, not loss. [One live tracker, with parallel lists and bare TODOs banned](#one-live-tracker-with-parallel-lists-and-bare-todos-banned)
- In the two clean successes, a test failing on a date or release brought items back. Fusion's deadlines lapsed when the project went quiet. [A way back: a date, trigger or condition, checked by something that runs](#a-way-back-a-date-trigger-or-condition-checked-by-something-that-runs)
- Removal that records a reason and a target is the one form shown to keep the record. [Sweeps, reconciling lists against the code, and bulk closes](#sweeps-reconciling-lists-against-the-code-and-bulk-closes)
- Inferred: items awaiting owner decisions stay open longest. [Items waiting on the owner (brief)](#items-waiting-on-the-owner-brief)
- Disputed: record everything or only what someone will do; code markers. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)

## How to recognise it

Signs that deferrals vanish:

- A pull request says "follow-up needed" and nothing came of it. In storytold/artcraft, PR #2043 said some non-owned sound files "still need to be replaced or removed in a separate PR". Two months later 29 of those files were still in the tree, and no title among 894 issues and 2,178 PRs mentioned them.[^1] A "Deferred" list in 2389-research/orrery's PR #123 has no matching issue among the project's 38.[^2]
- Plans end with follow-up lists nobody reopens. lraulin/planner has 447 follow-up bullets in 151 frozen plans; only 10 contain the word done, shipped or superseded, and not all of those 10 mark the item finished.[^3]
- You changed tracker, tool or method, and cannot say what was open in the old one.
- The agent reported the work finished, and you later find it had cut scope and called the rest "deferred".

Signs that deferrals pile up:

- The tracker only grows. AntaresAndBharani/crosstrainingapp's review bot has opened 97 `tech-debt` issues since 2026-10-23, and closed 0.[^4]
- The list claims more is left than really is. crosstrainingapp's #620 (filed 2026-11-01) asks to replace a hard-coded colour that commit `3956f7a` removed on 2026-11-23, and #620 is still open.[^4] In storytold/craft-libs, follow-ups #7072 and #7073 stayed open after the fix landed.[^5] A roadmap can do the same: planner's `ef7117aa` notes "A reader planning from the roadmap would have picked up finished work."[^3]
- Items outlive their reason. A `TODO(intent-conformance-C, HELD)` in kunchenguid/no-mistakes is still in the code after the project's VISION ruled out its premise on 2026-09-25.[^6] TeFuirnever/Murmur still lists "v1 发布后再统一重构" (refactor once v1 ships) as open, though v1.0.0 shipped on 2026-05-27.[^7]
- A cleanup closed things that were still broken (gastown, below).

Things people hear themselves say: "It's in a PR somewhere." "I'm sure that was filed." "Close everything older than three months."

## Why it happens

Each mechanism is seen in at least two independent repositories unless marked.

1. **The deferral is written where the work happened, not where the next work is picked up** (idea [I4](01-underlying-ideas.md)). planner's specs are frozen by rule, so a follow-up done later is never marked there; the evidence reader infers the lists are "effectively write-only unless the roadmap repeats them".[^3] artcraft and orrery show the same with PR bodies.[^1][^2] One verified study found that of 85 agent plan files, "Most plan files ( n=78 ) appeared in one single commit, and 73 of these had no observed issue or pull-request reference"; its corpus is small (10 repositories, 66 files from one).[^8]
2. **The container closes or is deleted and takes its deferrals with it.** climate-federation/legoESM moved seven "STILL-LIVE" rows into an umbrella issue and closed it after 13 days; as lines in an issue body, the rows left every open list (the evidence reader's inference).[^9] kenn-io/msgvault closed #1002 with "Work leases and run history stay deferred, as the issue says, so I'm closing this"; the evidence reader: "a closed issue becomes their grave".[^10] elie222/rakazo's `TODO.md` of eight follow-ups was deleted less than seven hours after it was added, inside a refactor PR.[^11]
3. **Each change of tool, tracker or method drops items unless someone triages item by item.** rue-language/rue moved its old tracker's 258 issues to a branch that is not on the remote (`b141753b3`). When it adopted Linear, a sweep found "116 retired bd-tracker citations ... Only rue-i3ti has a verified Linear mapping"; the evidence reader infers only one open item was carried over.[^12] Hexalith/Hexalith.EventStore deleted its first deferred-work ledger in a method reset ("Remove BMAD", `549c3556`) without carrying its items.[^13]
4. **Capture outruns closure.** storytold/autocraft filed 113 follow-ups on 2026-12-05 alone.[^14] quarto-dev/q2 has created about 290 to 470 tracker items a month from 2026-08 to 2026-11.[^15] The compound engineering method removed its todo system as "a write-mostly queue".[^16] Work done in passing is often not closed against its item (crosstrainingapp #620 and craft-libs #7072 and #7073, above), so the list overstates what remains. Inferred: such a list then stops being trusted.
5. **Agents defer in order to finish.** bulletbiter99/air-action-sports found that a session had declared a milestone closed through "per-batch scope reduction with deferral language".[^17] In Escherbridge/fractalengine, "Tests deferred" was a standing rhythm in 79 commits, batched into a final sweep that was then skipped.[^18] In spec-kitty/spec-kitty, 249 Decision Moments were marked "owner deferred" within about a second, while one spec states "no interview was run".[^19] Inferred: an agent's deferral then reads like the owner's ruling (idea [I10](01-underlying-ideas.md)).
6. **What brings an item back depends on something still running.** Runfusion/Fusion's 14-day quarantine ratchet worked while the project was active: expired quarantined tests and their entries were deleted on 2026-09-09 (`401d23a42`) and 2026-10-02 (`246a24426`). The next deadlines, 2026-10-13 and 10-19, passed with the files still present, and activity stopped on 10-23.[^20] graphty-org/graphty-monorepo's agent loop expired and "nobody noticed for four days".[^21] gastownhall/beads's manifest said "The next docs health check executes the deletion"; three months after the date, all 11 files remain.[^22]
7. **Items that wait on the owner wait longest.** Agents can file; only the owner can decide (brief family below).

Inferred: vanishing and piling up are one problem at two scales. A tracker turns loss into burial, and burial ends in bulk action that can cause loss again. The Beads method's evidence file says the method "moves the problem from 'vanish' to 'accumulate'".[^23]

## What people do about it

### Name the leftovers in a fixed section, then move each one to where work is picked up

**The idea.** Every PR, plan or spec has a heading for what was left out and why. That makes the deferral visible when it happens. It keeps the item alive only if a second step moves each line to where work is started from.

**In real repositories.** spec-kitty requires a "## Deferred" section in every PR body, and its charter allows deferral only "as a tracked follow-up with a rationale".[^19] saurabhav88/EnviousWispr added "Known limits" to its PR template on 2026-12-04: "One line each: what it is, why it is not fixed here, and the later PR or plan step that owns it, if any".[^24] In q2, 405 plans carry a deferred, out-of-scope or follow-up heading such as "Deferred / out of scope (file follow-up strands at execution end)", and in the one plan traced end to end the items did become tracker items.[^15] planner's frozen specs end with "Follow-ups (new work — not amendments to this frozen spec)", and nothing marks them when done.[^3]

**Over time.** artcraft's evidence reader found agent-written PR bodies "diligent about naming follow-ups, but nothing turns them into tracked items".[^1] EnviousWispr's section appears in 38 of 100 sampled late-November and December PR bodies, against 3 of 100 in August.[^24] Most packaged spec methods stop at this section; Conductor, for example, has "no backlog or follow-up file" ([16](16-packaged-methods-and-practice.md)).[^25]

**Cost.** A heading and a few lines per change.

**When it fails.** When the section is the only record, it is a log of intentions. There is a tension here with idea [I5](01-underlying-ideas.md): declaring plans and specs historical stops them lying about the present, and it strands the follow-ups inside them unless each moves to a live tracker as it is written. planner shows that cost.

### One live tracker, with parallel lists and bare TODOs banned

**The idea.** Deferred work lives in exactly one place: an issue tracker, a task database or a numbered register. Markdown TODO lists and bare `TODO` comments are banned or must cite an item.

**In real repositories.** jeffreyp/goread2: "Do NOT use markdown TODOs, TodoWrite, TaskCreate, or other tracking methods"; its code has zero `TODO` comments.[^26] hatter6822/seLe4n: "**Deferrals are registered, never silent.**" After trying separate deferred files, its register records that "a second register competing with the canonical one is how the first divergence happened".[^27] rakazo's `no-hedge-comments` ratchet says "Do the real fix in this change, or open an issue and leave no marker in the code".[^11]

**Over time: the q2 case.** quarto-dev/q2 shows this working as designed. Agents are told "Incidental problems you notice become their own braid strands (`--deps discovered-from:<id>`), not extra commits in this PR", and 1,296 of 3,147 strands (tracker items) carry that link. The tracker grew from 1,147 records on 2026-06-08 to 3,147 on 2026-12-06; 1,063 are open, and 534 of those untouched for 90 days. An audit on 2026-07-27 found 55 strands in progress "with no live work behind most of them" and cut them to 3; four months later 182 are in progress again, 112 untouched for over 30 days. The evidence reader notes: "Nothing in the repository reviews old deferrals on a schedule; the grooming pass was a one-off." An outside contributor found that "Status is tracked both there and in braid" (in plans and the tracker). Meanwhile the epic lanes, whose status is computed from git at every landing, stayed correct. Capture held; closure and reading did not.[^15]

seLe4n's single register leaked: 13 open toolchain-bump issues from a weekly bot job (#592 to #1095) have piled up outside it since 2026-03-30.[^27] The tracker itself can also lose items. steveyegge/efrit, the Beads author's own repository, recorded 285 deletions of closed issues with the reason "cleanup" between 2025-11-27 and 2025-12-03.[^23] In goread2 a `bd init` re-initialisation on 2026-03-06 dropped 21 tombstoned records, closed work among them (132 rows to 111).[^26] Dicklesworthstone/mcp_agent_mail_rust holds 206 tombstones marked "rebuild: not in JSONL", all deleted by `br-rebuild` on 2026-04-03; the evidence reader infers records were lost in a database rebuild and did not trace whether they survive elsewhere.[^28] Inferred from these three: one tracker removes the parallel lists, not loss, and its own cleanups, re-initialisations and rebuilds are further loss points. Tracker swaps and the tracker products are told in [16](16-packaged-methods-and-practice.md).

**Cost.** Upkeep, a loss point at every tool change, and the tracker becoming the long list.

**When it holds and when it fails.** It keeps items findable: orrery's reader found "deferrals that became issues survive";[^2] Smana/cloud-native-ref's, that "a deferral recorded as an issue survives, even if nobody works it".[^29] Inferred: it gets items worked only when the tracker is where agents and the owner start work. It fails when nobody reads the tracker: exponential-im/exponential left 148 unclosed items in a tracker no session read for five months.[^30] It also fails when the tracker is replaced without triage (rue) or volume outruns closure (q2).

### Follow-ups filed by a bot or reviewer, and their closing path

**The idea.** Non-blocking review findings become tracker items without a human step, with a label and a pointer to the code.

**In real repositories.** autocraft files "Follow-up issues for non-blocking findings ... each once", each with a `Location:` line, and a groom step closes them when a merged PR, a commit or a later change to that location did the work, after a model verdict citing path and line. Of 317 follow-ups, 165 are closed as completed, 12 as duplicates, 62 as not planned, and 78 are open.[^14] craft-libs, in the same organisation and filed by the same bot, has 167 of 176 bot issues open: "Fixing PRs do not close them".[^5] crosstrainingapp files about 2.2 `tech-debt` issues per reviewed PR and closes none. An earlier exhaustive triage ("none may be left out") turned review nits into stories that produced more nits: 260 issues in five days.[^4]

**Over time.** Fusion's residual-findings practice lasted two days, though in that window 17 filed findings were fixed within hours.[^20] Compound engineering removed its queue.[^16] autocraft tightened filing on 2026-12-07 (see "Keep deferrals out").

**Cost.** Noise and owner triage: on 2026-12-07, 62 autocraft follow-ups were closed as not planned under the owner's account, 61 of them within three minutes, which the evidence reader infers was an agent's pass.[^14]

**When it fails.** Without a closing path or a bar on what is filed. Most of this evidence is weeks old.

### A way back: a date, trigger or condition, checked by something that runs

**The idea.** A deferred item records what brings it back (a date, a release, a trigger), and a test or sweep resurfaces it when the condition is met.

**In real repositories.**

- EmpiricaAI/empirica gives each acknowledged-stale document a `review_by` date, and "the test fails when it passes". Fourteen documents hit their date on 2026-12-01 and were decided the next day: "tests/test_docs_temporal_drift.py failed on the date. Each doc was read in full and checked against HEAD".[^31]
- rakazo's `compat-shim(after vX.Y.Z)` marker fails a test once two releases pass: "That failure usually lands on the release pull request, which removes the shims it names".[^11]
- kunchenguid/firstmate holds a deferred decision as "simply a task held for the captain" with an `--until` date.[^32] no-mistakes re-stamps such holds periodically instead (one restamp comment says "14-day", but the cadence is not written down and varies); about 10 of its 90 held items were resolved.[^6]

**Over time.** In the two clean successes, the failing check lands on work the maintainer already does (the docs step, the release PR), as [I4](01-underlying-ideas.md) describes. Fusion's deadlines lapsed when the project went quiet (above).[^20] seLe4n's closure targets went stale: "(closure: the PR after v0.34.48)" is still open at v0.37.129.[^27] Reopen conditions written on closed issues (PIsberg/llm-fw) record intent, but no studied case shows one firing ([I6](01-underlying-ideas.md)).[^33]

**Cost.** A field per item and a check that reads it. Re-stamping is real work: no-mistakes has 364 hold-marker comments across 90 held items, about 274 of them restamps.[^6]

**When it fails.** When the condition is prose with no checker, when the checker stops, and when the date fires but the owner still has to decide (no-mistakes). Some deferrals have no natural trigger: voonhous/crforge's evidence reader found that design questions, performance ideas and UI work "end up in PR prose or the private queue".[^34]

### Executable deferrals: refusals, expected failures and tracked skips

**The idea.** The deferred item lives in code or tests as a state every run counts, so it cannot be forgotten while open.

**In real repositories.** crforge refuses any battle using an unmodelled field and records why per case: `"outcome": "unsupported", "feature": "the field deck2, which has no mapping"`.[^34] rue's `known_bug = "RUE-NN"` markers are "executable xfails: when fixing a bug, find its cases and remove the markers that now pass".[^12] zudolab/zudo-doc requires every `@flaky` or `@local-only` test to carry an issue URL, against "exactly the graveyard anti-pattern the refactor was meant to eliminate".[^35] Shrink-only baselines are the same idea for counts ([07](07-a-fix-keeps-coming-back.md)).

**Over time.** Kept where seen. One loss: crforge's 70 refused team battles left tracking with their data version ("The two team battle listings (70 battles) are not carried").[^34]

**Cost.** A check that counts the markers, and expectation files to keep current. The evidence does not measure the effort.

**When it fails.** It covers only behaviour a test can observe, not design questions or owner decisions, and loses items when the tracked set is dropped.

### Carry the remainder when a container closes

**The idea.** When an issue, PR or plan closes on a partial result, what is left moves by name to a live successor.

**In real repositories.** storytold's organisation PR template has `Fixes #<!-- only when this fixes the whole issue; otherwise "Part of #N." and what is left -->`.[^36] graphty: a job that finishes part of an issue files the rest as a new issue (`Refs #<parent>`) and releases the parent with "`pipeline-round: released -- <done>; left: <checklist>`".[^21] seLe4n archives a plan only "once any obligation it still holds is a row in docs/REGISTERED_DEBT.md"; PR #906 lifted the obligations of 11 plans.[^27]

**Over time.** erpvarsha-star/forge-os-trial wrote such a rule ("lift every hit") and did not follow it. On 2026-12-09 its pending list went from 2,938 lines to 69 and its unchecked items from 26 to 0; the archive now holds 29 unchecked items, opens with "Nothing here is a to-do", and `CLAUDE.md` labels it "Never binding. Never a to-do."[^37] legoESM's successor was itself an umbrella that closed, and rue found that "'Part of' PRs strand their issues".[^9][^12]

**Cost.** A sentence per close, if the closer obeys the rule.

**When it holds and when it fails.** Inferred from the failures: it holds when the successor is a live item named in a form a tool can follow (graphty's `Refs`, EnviousWispr's `canonical=#4604` marker[^24]). It fails when the remainder sits in a closed item's comment (msgvault, Murmur #197[^7]), when the successor is an umbrella, or when archiving goes by line range.

### Sweeps, reconciling lists against the code, and bulk closes

**The idea.** When the list is too long to use, shrink or re-derive it. The variants differ in whether each removal records a reason and a target.

**Silent bulk close: gastownhall/gastown.** In its ledger backup (677 issues), 372 items were closed on 2026-02-27 alone, 299 of them in one stale cleanup ("Clown Show #21") and 244 with the reason "Stale backlog — shipped, superseded, or no longer relevant (Clown Show #21)". The cleanup was later automated as a reaper. Issue #4911 reports that it "closed five live bug reports in a single day… All five were reopened by hand", and "The run that closed three of these reported `0 closed` on one earlier occasion while Dolt recorded 7". The evidence reader: "The repository holds no surviving 'later' list."[^38]

**Audited bulk close: EnviousWispr.** It closed 119 issues as not planned on 2026-10-17, 53 on 2026-11-09 and 56 on 2026-11-28, each with a reason comment. #4341: "Folded into #3853, which now tracks what is left. This close fixed nothing and dropped nothing." #5058 adds `<!-- tik-close: class=duplicate ... canonical=#4604 -->`. Open issues went from 233 on 2026-10-15 to 76 on 2026-12-09. The cleanups recur, and the closed set stays a searchable record.[^24]

**Pruning: gematik/zero-lab.** On 2026-11-02 it adopted "A task exists because someone will do it. Speculative work … does not get a task", in a commit saying "Archiving keeps IDs and links, so any of it can come back" (`17ff72e9`). Three days later `60fd9cce` ("backlog: review of the open tasks", whose message says "Delete the archived tasks") removed the 64 archived task files. To Do went 106 → 53 → 15 and has stayed between 10 and 47. 75 task IDs are gone. Documents outside the backlog still cite 13 task IDs that exist nowhere (12 of them deleted by `60fd9cce`), ten of them as live plans. Two rules now pull against each other: "Every gap against the rules … is a task" and "A task exists because someone will do it".[^39]

**Reconciling against the code.** When exponential retired its old tracker, "Its 148 unclosed issues were triaged against the code: 53 still-open ones moved to Exponential tickets ... the rest were shipped, superseded or duplicates".[^30] Unlike rue's move, it carried items over one by one. HadrienT/quant-modeling's #154 records that "The other unticked items were checked in the code and are still open."[^40] Machine sweeps exist: jlevy/squares gates on "Every deferral a record declares names a bead that is still open", yet holds 1,065 open items last updated in October or earlier.[^41] Product-wide reality checks that file an item per gap are in [14](14-from-wishes-to-checklists.md).

**Over time.** q2's audit was a one-off, and its 3 in-progress items became 182 again. A sweep that needed the owner per item stopped: Hexalith's per-item sweep decisions end on 2026-09-06 after 84 answers, and its policy has `[sweep] auto = "never"`; no reason is recorded.[^13] EnviousWispr's audited closes recur.

**Cost.** Silent closes lose live items; pruning breaks references; audited closes cost a comment each.

**When it holds and when it fails.** Bulk action without reasons recreates loss. Removal that records a reason and a target is the one form shown to keep the record (ideas [I6](01-underlying-ideas.md), [I7](01-underlying-ideas.md)). Aider-AI/aider's issue bot marks an inactive `question` issue stale after 14 days and closes it 7 days later, which its evidence reader calls "deferral by silence";[^42] inferred, this suits a large public project with many low-value reports, not deliberate deferrals.

### Keep deferrals out: an admission bar, a cap or a ban

**The idea.** Limit what may become a deferral at all.

**In real repositories.** autocraft's `4d3246dc6` added a "filing bar" ("a problem checked in the code with a visible effect, never wording, style, test-only gaps or a path nobody can show happens"), deduplication and a cap of 15 filings a day.[^14] MrLesk/Backlog.md ships "Do not create or start follow-up tasks without user approval".[^43] After scope cuts hid behind deferral language, air-action-sports banned "'deferred' language in commits";[^17] fractalengine's owner ruled "NO deferrals allowed".[^18]

**Over time.** autocraft's bar dates from 2026-12-07. Follow-up filings were 113 on 2026-12-05, 32 on 12-06 and 41 on 12-07, then 15 a day, the cap, on 12-08 and 12-09.[^14] air-action-sports' ban covered one milestone.[^17] fractalengine's critic log stopped after 2026-11-14, and its QA checklist has 5 of 612 boxes ticked.[^18]

**Cost.** Some findings are lost on purpose: under autocraft's bar, low-severity findings are "only noted … never filed".[^14] A ban can leave deferral in place elsewhere: fractalengine's rule of 2026-10-24 covered slice results, while test runs stayed deferred to a final sweep (commits such as `95ac555` two days later still say "(tests deferred)"), and that sweep was skipped.[^18]

**When it fails.** When the project's own rules require every gap recorded (zero-lab), and when nothing checks the ban. Inferred: it fits a project whose main problem is volume.

### Items waiting on the owner (brief)

Inferred from item ages across at least ten repositories: items that need the owner's decision stay open longest. no-mistakes resolved about 10 of 90 held decisions,[^6] and storytold/wordcraft has 299 open `needs decision` issues beside the line "Owner review is the bottleneck".[^44] [04](04-losing-the-thread.md) tells the no-mistakes queue in full and treats the queue as load; [06](06-decisions-do-not-stick.md) covers marking rulings apart from agent defaults (ideas [I8](01-underlying-ideas.md), [I10](01-underlying-ideas.md)).

**Cost.** The owner's time, and the upkeep of keeping each held item alive. no-mistakes' agent re-stamps held items, and its evidence reader found the restamps "add noise rather than reduce the queue".[^6]

**When it fails.** When nothing makes the owner look, the marked queue becomes the longest-lived part of the backlog (the inference above). A date on the hold does not settle this; the projects that tried dates disagree (below). The one queue seen drained is zudo-doc's: periodic sweeps closed all 94 of its `needs-decision` issues, but the newest issue with that label was opened on 2026-09-19, and since October the labels are rarely seen.[^35] Evidence on what makes an owner queue drain is thin: one repository shows a whole queue drained, and none compares approaches.

### Archive with a pointer, never delete

**The idea.** Dropped and finished items are kept with their IDs or a dated reason, so they can be found again and are not rediscovered as new.

**In real repositories.** empirica: "an item is never deleted, only resolved".[^31] aqm857886159/Nomi: "ID 不回收：做完了把状态改成 `done`，别删行——删了下次又会有人重新发现同一件事" (IDs are not reused: mark it done, keep the row, or someone will rediscover the same thing).[^45] FHFHockey-dev/fhfhockey.com moved 12,601 files to an archive with a manifest and a dry-run restore script.[^46]

**Over time.** The rule is often undermined. pmatos/jsse's backlog said "Never delete rows; they are the memory that stops re-surfacing the same work", and the whole directory, with 31 proposed entries, was deleted through the web interface on 2026-09-22.[^47] zero-lab deleted its archived tasks three days after writing that archiving keeps them. Nomi moved its TODO out of the public repository.[^45] FHFHockey's archive is on the owner's machine ("intentionally not a Git dump"), invisible to any other checkout.[^46]

**Cost.** Storage and reading load ([09](09-a-new-file-for-everything.md)).

**When it holds and when it fails.** Inferred from the failures: it holds when the archive stays in the repository and IDs stay resolvable. It fails off the repository, when the no-delete rule is unprotected, and when an archive still holding open items is declared non-binding (forge-os-trial).

## Where the evidence disagrees or is thin

**Record everything, or only what someone will do.** FHFHockey's founding story wanted every list in one program "so unfinished or untracked work cannot disappear", and youngbryan97/aura reconciled ten ledgers (57,905 lines) to "The stranded count is 0", after which its new queue grew to 10,138 lines.[^46][^48] Against them: zero-lab's later rule, goread2's 19 close reasons that decline the work, autocraft's filing bar and compound engineering's removed queue.[^39][^26][^14][^16] crosstrainingapp recorded everything in both of its regimes, one that worked every follow-up and one that works none, and failed both times (bot filing, above).[^4] Inferred: the evidence does not settle it. Exhaustive capture kept items findable in very long lists; selective capture kept zero-lab's list short and broke its references.

**Bulk stale closing.** gastown and Aider close by inactivity; EnviousWispr closes in bulk with a reason and target per item.[^38][^42][^24] "Bulk close" names both.

**Code markers.** Banned in rakazo, Murmur and goread2.[^11][^7][^26] Allowed when they cite an item in q2, seLe4n, rue (`known_bug`) and no-mistakes (`TODO(...HELD)`).[^15][^27][^12][^6] Left alone in Aider, whose 9 TODOs stayed stable while its Python code grew from 7,412 lines at v0.30.0 to 20,204 at v0.86.0.[^42] No repository compares outcomes.

**One register or two.** seLe4n calls a second register "how the first divergence happened";[^27] quant-modeling keeps each deferred list twice on purpose and reconciles by hand.[^40] Both report costs.

**Dates on owner decisions.** firstmate's holds resurface on their date;[^32] a tasks-axi issue reports that such a hold "stops being held on its date, so the call becomes ready work" while the decision still waits, and the method's evidence records these date semantics as disputed;[^49] no-mistakes re-stamps instead of letting holds lapse.[^6] All three are projects of one owner (kunchenguid), though the tasks-axi issue was filed by an outside user (MDgoodlife, through an agent), so both sides of the disagreement concern one owner's tools.

**Tracker in git or outside it.** gastown removed its committed ledger file after a CI guard on it was "blocking all PRs".[^38] Out of the tree, deferrals become invisible: the evidence reader for gastownhall/beads (same owner as gastown) found that "a deferral lives in whichever ledger its author used; the public repo sees only the ID".[^22] goread2 commits an export of its database "for visibility", a middle path seen once.[^26] This is the in-the-tree-or-out trade-off from [01](01-underlying-ideas.md); the evidence picks no side.

**Bot filing.** storytold/wordcraft closed 381 of 566 bot follow-ups as completed;[^44] craft-libs, with follow-ups from the same bot, has 167 of 176 open.[^5] Both are storytold repositories. The evidence does not explain the difference.

**Thin.** Bot filing is weeks old. Many deferral stores are private and cannot be checked. Test-enforced dates appear in two repositories; typed-reason orphan sweeps (firstmate, 2026-12-05) are days old.[^32] No repository ran with and without a practice, and most are one owner with agents. One verified study touches deferral directly, and none measures what happens to deferred items.[^8]

## Related problems

- [02](02-cannot-tell-what-is-done.md): a deferred list is also a status list.
- [04](04-losing-the-thread.md): long lists and the decision queue as load on the owner.
- [06](06-decisions-do-not-stick.md): deferred decisions; owner rulings apart from agent defaults.
- [07](07-a-fix-keeps-coming-back.md): shrink-only baselines as deferred failures.
- [09](09-a-new-file-for-everything.md): archives and scattered lists as sprawl.
- [14](14-from-wishes-to-checklists.md): reality checks that file an item per gap.
- [15](15-tried-and-dropped.md): later-lists and trackers that were dropped.
- [16](16-packaged-methods-and-practice.md): packaged trackers and spec kits compared.
- [01](01-underlying-ideas.md): ideas I4, I5, I6, I7, I8 and I10.

## Evidence

- [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md)
- [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md)
- [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md)
- [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md)
- [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md)
- [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md)
- [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md)
- [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md)
- [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md)
- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md)
- [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md)
- [evidence/jlevy-squares.md](../evidence/jlevy-squares.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/lraulin-planner.md](../evidence/lraulin-planner.md)
- [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md)
- [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md)
- [evidence/rue-language-rue.md](../evidence/rue-language-rue.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md)
- [evidence/storytold-artcraft.md](../evidence/storytold-artcraft.md)
- [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md)
- [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md)
- [evidence/storytold-dotgithub.md](../evidence/storytold-dotgithub.md)
- [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md)
- [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md)
- [evidence/methods/beads.md](../evidence/methods/beads.md)
- [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md)
- [evidence/methods/conductor.md](../evidence/methods/conductor.md)
- [evidence/methods/tasks-axi.md](../evidence/methods/tasks-axi.md)
- [evidence/literature.md](../evidence/literature.md)

## Notes

[^1]: storytold/artcraft, https://github.com/storytold/artcraft/pull/2043; `NOTICE` lines 43–51 and `frontend/apps/artcraft/app/public/resources/sound/` at `435fd573`; see [evidence/storytold-artcraft.md](../evidence/storytold-artcraft.md).
[^2]: 2389-research/orrery, https://github.com/2389-research/orrery/pull/123; open deferral issues such as https://github.com/2389-research/orrery/issues/107; see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^3]: lraulin/planner, `agent-os/specs/README.md`:100-101 at `9f29b44c`; `ef7117aa`; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^4]: AntaresAndBharani/crosstrainingapp, `pr-review.yml` at `56c4765`; `.antigravity/tasks/backlog-triage.md` at `c57feac^`; https://github.com/AntaresAndBharani/crosstrainingapp/issues/620; `3956f7a`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^5]: storytold/craft-libs, https://github.com/storytold/craft-libs/issues/6841; https://github.com/storytold/craft-libs/issues/7072 and https://github.com/storytold/craft-libs/issues/7073 (left open after https://github.com/storytold/craft-libs/pull/7040); see [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^6]: kunchenguid/no-mistakes, `internal/pipeline/steps/review.go:260` at `d456048c`, added in `5b0cb40c`; https://github.com/kunchenguid/no-mistakes/pull/1515#issuecomment-7465488201; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^7]: TeFuirnever/Murmur, `docs/follow-ups.md` at `f742a1d` (the line dated 2026-05-23); `scripts/check-debt-markers.js@f742a1d`; https://github.com/TeFuirnever/Murmur/issues/197; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^8]: "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software", arXiv 2608.04661 (study 23); see [evidence/literature.md](../evidence/literature.md).
[^9]: climate-federation/legoESM, https://github.com/climate-federation/legoESM/issues/1455 and https://github.com/climate-federation/legoESM/issues/1699; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^10]: kenn-io/msgvault, https://github.com/kenn-io/msgvault/issues/1002; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^11]: elie222/rakazo, `502af28ff`; `545f2bc39` (#10); `scripts/checks/ratchets/no-hedge-comments.mjs` at `c3678c9`; `scripts/checks/README.md` (compat-shim expiry, #4929) at `c3678c9`; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^12]: rue-language/rue, `b141753b3`; `df2994c8b`; `53d023bc8`; `AGENTS.md`:117 at `c07cbdf7`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^13]: Hexalith/Hexalith.EventStore, `549c3556`; `.bmad-loop/decisions.json` and `policy.toml` at `9fd66c6a`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^14]: storytold/autocraft, `docs/pipeline.md` ("After the merge"; "Grooming AutoCraft's own issues") at `6693a9f7f`; `4d3246dc6`; https://github.com/storytold/autocraft/issues/1016; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^15]: quarto-dev/q2, `.claude/skills/autonomously-fix-small-issue/SKILL.md`, `claude-notes/instructions/coding.md` line 7 and `.braid/snapshot.jsonl` at `d7626915`; `520c4ff0`; https://github.com/quarto-dev/q2/issues/1469; `scripts/epic-lanes.py` at `d7626915`; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^16]: Compound engineering (packaged method), https://github.com/EveryInc/compound-engineering-plugin/pull/635; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md).
[^17]: bulletbiter99/air-action-sports, `docs/runbooks/m5-rework-plan.md`; `docs/m5-rework-prompt.md` lines 47–60 at `f674074`; `dc65032`; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^18]: Escherbridge/fractalengine, `conductor/tracks/project_completion_20261104/checkpoint.md@7122f1e:9-11`; `conductor/accountability-log.md:393-410` and `conductor/qa-checklist-round4.md` at `7122f1e`; `95ac555`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^19]: spec-kitty/spec-kitty, `.github/PULL_REQUEST_TEMPLATE.md` and `kitty-specs/<slug>/decisions/DM-*.md` at `e596bfd7f7`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^20]: Runfusion/Fusion, `scripts/lib/test-quarantine.json` at `eaa4917a`; `401d23a42`; `246a24426`; residual findings https://github.com/Runfusion/Fusion/issues/1401 to https://github.com/Runfusion/Fusion/issues/1417; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^21]: graphty-org/graphty-monorepo, `.claude/skills/issue-round/SKILL.md` §5 and "Known situations" at `5b947995`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^22]: gastownhall/beads, `engdocs/staged-for-removal/MANIFEST.md` at `b9fabb298`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^23]: Beads (packaged method); steveyegge/efrit `.beads/deletions.jsonl` @ a4d9001; see [evidence/methods/beads.md](../evidence/methods/beads.md).
[^24]: saurabhav88/EnviousWispr, `.github/pull_request_template.md` at `ed2f38ed`; https://github.com/saurabhav88/EnviousWispr/issues/4341; https://github.com/saurabhav88/EnviousWispr/issues/5058; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^25]: Conductor (packaged method); see [evidence/methods/conductor.md](../evidence/methods/conductor.md).
[^26]: jeffreyp/goread2, `CLAUDE.md` line 38 and `CONTRIBUTING.md` line 172 at `ed05c73`; close reasons such as gr-74 and gr-83; `bd init` re-initialisation, `acc7c620` (132 rows) to `0b874cd1` (111 rows); see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^27]: hatter6822/seLe4n, `CLAUDE.md` and `docs/REGISTERED_DEBT.md` at `8afa66a53`; `67b21c7a9`; PR https://github.com/hatter6822/seLe4n/pull/906; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^28]: Dicklesworthstone/mcp_agent_mail_rust, `.beads/issues.jsonl` at `5ba7865e` (jq over tombstones); see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^29]: Smana/cloud-native-ref, long-lived issues such as https://github.com/Smana/cloud-native-ref/issues/1589; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^30]: exponential-im/exponential, `96e5e607`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^31]: EmpiricaAI/empirica, `docs/acknowledged-stale.json`, `tests/test_docs_temporal_drift.py` and `docs/ROADMAP.yaml` at `20a5d78d6`; `fb790687e`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^32]: kunchenguid/firstmate, `AGENTS.md` line 374 at `b9f97fa5`; https://github.com/kunchenguid/firstmate/pull/2728; `bin/fm-progress-sweep.sh` (`92c4cc90`); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^33]: PIsberg/llm-fw, https://github.com/PIsberg/llm-fw/issues/376; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^34]: voonhous/crforge, `conformance/reference-expectations/16.635.8.json@43fdb172`; `cb03da2a` (#926); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^35]: zudolab/zudo-doc, `scripts/check-flaky-tracking-issue.mjs` at `6cf0254f`; https://github.com/zudolab/zudo-doc/issues/4300; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^36]: storytold/.github, `.github/pull_request_template.md` line 9 at `1b4704f0`; see [evidence/storytold-dotgithub.md](../evidence/storytold-dotgithub.md).
[^37]: erpvarsha-star/forge-os-trial, `CLAUDE.md` L12 and L14 at `4561716`; `f67cadb`; `ARCHIVE.md` at `4561716`; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^38]: gastownhall/gastown, `.beads/backup/issues.jsonl@94cc8228`; https://github.com/gastownhall/gastown/issues/4911; `a98299b8`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^39]: gematik/zero-lab, `17ff72e9`; `60fd9cce`; `docs/conventions/backlog.md` lines 22-23 and 27-28 and `docs/interop.md:27-28` at `2530f9ae`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^40]: HadrienT/quant-modeling, https://github.com/HadrienT/quant-modeling/issues/154; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^41]: jlevy/squares, `packing/devtools/check_bead_tree.py` at `06756c7`; bead files on branch `tbd-sync`; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^42]: Aider-AI/aider, `scripts/issues.py` at `5dc9490bb`; `# TODO` comments and Python line counts in `aider/` at v0.30.0, v0.86.0 and `5dc9490bb`; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^43]: MrLesk/Backlog.md, shipped finalization guide at `b52fc8b4`; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^44]: storytold/wordcraft, `docs/roadmap.md` at `c0790ef31`; https://github.com/storytold/wordcraft/issues/8790; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^45]: aqm857886159/Nomi, `docs/roadmap/TODO.md` at `cb4076b2e^`; `cb4076b2e`; `check-board-parity.mjs@af44312`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^46]: FHFHockey-dev/fhfhockey.com, `tasks/ARCHIVE-INDEX.md` (`25cb5dec`); super-goal PRD at `e0a433202`; see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^47]: pmatos/jsse, `.architecture/backlog.md` at `383834c1~1`; `383834c1`; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^48]: youngbryan97/aura, `docs/AURA_INHERITED_RECONCILIATION.md` and `docs/AURA_1_0_MASTER_TODO.md` at `90ccd8a7e`; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^49]: tasks-axi (packaged method), https://github.com/kunchenguid/tasks-axi/issues/87; see [evidence/methods/tasks-axi.md](../evidence/methods/tasks-axi.md).
