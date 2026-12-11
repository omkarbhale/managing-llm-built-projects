# Over months I lose the thread and it all feels like too much

This chapter is about the owner's side of a long project: queues, ledgers and questions that pile up faster than one person can read them, and quiet weeks after which nobody can say where things stood. It covers how people kept the owner's attention on the few things that need it, how they got back in after time away, and what that cost. Whether a status page is true is covered in [02](02-cannot-tell-what-is-done.md). Instruction growth is in [10](10-instructions-keep-growing.md), document volume in [09](09-a-new-file-for-everything.md), and routing review by kind of change in [13](13-cannot-read-everything.md).

What to do about it, rather than what happened: [playbook 04](../playbook/04-losing-the-thread.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- Queues and ledgers grow faster than one owner can read, and status freezes when sessions stop. This showed in almost every repository studied that ran for more than about two months. [How to recognise it](#how-to-recognise-it)
- Output multiplies while one reader stays one reader. Records grow by appending, and removal needs the human. [Why it happens](#why-it-happens)
- The re-entry points that held were computed from git, a tracker or CI. Prose entry points went stale or grew into ledgers. [A fixed starting point for every re-entry, computed from state](#a-fixed-starting-point-for-every-re-entry-computed-from-state)
- Delegation scales everything except decisions. No repository shows a decision queue staying short over months. [One decision queue with recommendations, and shrinking what counts as a decision](#one-decision-queue-with-recommendations-and-shrinking-what-counts-as-a-decision)
- Scheduled digests are dropped more than any other family here, and none of the stopped ones records why. [Scheduled digests, or on demand](#scheduled-digests-or-on-demand)
- After compaction or a reset, regrowth is the rule. [Compact and archive with a removal path, and wholesale resets](#compact-and-archive-with-a-removal-path-and-wholesale-resets)
- Caps on self-generated work cut one organisation's filings within days, but are days old and did nothing for volume from outside. [Throttle at the source, and automate the routine stream](#throttle-at-the-source-and-automate-the-routine-stream)
- Ask the owner or let agents decide: three repositories took the owner out of detail decisions, two kept explicit owner approval, and the evidence settles neither. What the owner reads and the owner's time are mostly unrecorded; histories are short. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)

## How to recognise it

- **Queues that only grow.** kunchenguid/firstmate had 2,008 open pull requests, 1,995 of them from outsiders, and 955 open issues on 2026-12-09.[^1] gastownhall/beads had 1,100 open issues, 780 open PRs and 140 PRs waiting for a human approval.[^2] storytold/photocraft had 4,938 open issues, and 391 issues carried the `needs decision` label (363 of them still open on 2026-12-09).[^3]
- **Ledgers that nobody can read.** The reality-check plan in Dicklesworthstone/mcp_agent_mail_rust grew from 446 lines on 2026-09-01 to 16,403 on 2026-12-07, with each new check added at the top.[^4] The handoff log in williamblair333/Uncle-J-s-Refinery reached 7,482 lines and 651 KB.[^5]
- **Dormancy with the status frozen at the last session.** TeFuirnever/Murmur has had no human commit since 2026-10-12, and a user's bug report on the new release sat 29 days with no reply and no triage label.[^6] In rue-language/rue an outside user asked "Has the Rue experimental project been completely abandoned?" and had no maintainer answer.[^7] In bulletbiter99/air-action-sports the handoff file says "No milestone is active and nothing is blocking" next to a 776-line entry document that was stale at HEAD.[^8]
- **The apparatus becoming the load.** An audit of peterjpitcher/the-anchor-management-tools' own agent setup found "Governance accretes and never sheds".[^9] graphty-org/graphty-monorepo counted "six landing systems in five weeks, 21.7% of all commits pipeline work"; [15](15-tried-and-dropped.md) tells that case.[^10]

These signs showed in almost every repository studied that ran for more than about two months. Two kept their queues small at high output. HadrienT/quant-modeling, which runs every task through GitHub Issues, had 26 of 140 issues open at the end of 2026-12-08, a median issue life of 1 day and 413 commits in November 2026.[^11] zudolab/zudo-doc had 13 of its 3,753 issues open, kept low by periodic triage sweeps (74 between 2026-07-15 and 2026-10-27).[^12] Neither escaped every sign: a quant-modeling work package grew from 408 to 3,309 lines in 23 days, and zudo-doc's issue volume peaked at 1,041 in April 2026, mostly filed by its own harness.

Things owners in this position say: "There are forty questions waiting for me." "I came back after two weeks and could not tell where we were." "The machinery to manage the agents is now the main work."

## Why it happens

**Output multiplies while one reader stays one reader.** storytold/vectorcraft made 28,250 commits and 8,560 PRs in about ten weeks.[^13] aqm857886159/Nomi made 4,787 commits and 547 PR merges in September 2026, run by one person.[^14] In a survey of 203 developers, "69% (140/202) agreed that line-by-line review could not keep up with agent-generated code" (study 35).[^15] That no human reads at these rates is an inference; what the owner reads is almost never recorded.

**Records grow by appending, and removal needs the human.** mcp_agent_mail_rust forbids deleting a file without written permission, and its reality checks are appended "without deleting history" (a commit subject); the evidence reader concludes that "nothing is ever pruned unless the owner intervenes".[^16] Uncle-J's handoff log, above, has been appended to constantly and not pruned since May; a 2026-10-03 proposal to archive it was never carried out.[^5] One verified study of instruction files finds the same shape: files more than triple over their life, and 67.2% of deleted instructions go in wholesale rewrites (study 1).[^17] This is [I7](01-underlying-ideas.md): what only grows regrows after a one-off cut.

**Automation files work faster than anyone absorbs it.** storytold/autocraft's self-evaluation opened 88 issues in two days.[^18] AntaresAndBharani/crosstrainingapp turned review nits into 260 issues in five days, almost all about its own pipeline scripts.[^19]

**Delegation scales everything except decisions.** Agents triage, fix, review and merge, but the questions only the owner can answer wait ([I8](01-underlying-ideas.md)). The kunchenguid/no-mistakes case below shows it.

**Status needs a writer.** When sessions stop, every status page, digest and handoff stops too. A memory-bank adopter found that "none of the memorybank files gets updated" unless they prompted "now update your memory bank files" after every finished task.[^20] In climate-federation/legoESM, the evidence reader notes, "each campaign's status artefacts freeze when the campaign ends".[^21] In Murmur, the evidence reader infers, nothing surfaces user bugs "when no session is active".[^6]

## What people do about it

Practices for this problem are dropped more often than kept, and they tend to stop when the owner's attention drops, which is when they are needed (the digests below are the clearest examples). That they stop *because* attention drops is an inference from timing; the repositories rarely say why ([I11](01-underlying-ideas.md)).

### Name the owner's attention as the budget, and measure the owner's load

**The idea.** A project file says the owner's attention, not tokens or build time, is the scarce resource, and mechanisms are judged by what they cost it.

**How it looks.**
- Uncle-J-s-Refinery's STANDARDS.md says the owner's attention "is the scarce resource" and "Anything that needs him to go and look will be missed." It gives a rate for how often agents ask the owner something: "about 9% of answered turn ends asked him something". An `ask_gate` hook added on 2026-11-06 stops a turn that ends by asking permission for reversible, agreed work.[^22]
- kenn-io/msgvault's commits that add contribution rules state the maintainer time each rule saves, for example: "Maintainers spend less time reviewing and closing changes that help no one".[^23]

**Over time.** All date from 2026-10 to 2026-12 and are in use. Uncle-J measured a baseline of the owner's time once, on 2026-12-03: a proxy built from session transcripts, 14 to 44 hours a week spent steering agents, which by its own caveat cannot separate reviews and fixes from new work.[^22]

**What it costs.** A sentence costs little; a measurement needs a script and someone who acts on the number. Uncle-J's STANDARDS.md gives the 9% figure as the reason for its hook, the clearest case seen of a measure of the owner's load leading to a specific cut.[^22]

**When it fails.** Naming the constraint does not bound the queues: storytold/wordcraft wrote "Owner review is the bottleneck" in a roadmap section dated 2026-11-28 and still had 1,461 open PRs on 2026-12-09.[^24] Apart from Uncle-J's one-off proxy, no repository studied measures the owner's time ([18](18-limits-of-this-guide.md)).

### Quiet by default: push only changes and decisions

**The idea.** Agents and monitors tell the owner only about a change of state, a blocker or a needed decision. Passing checks, retries and progress stay silent or wait for a digest.

**How it looks.**
- jasperfordesq-ai/Project-NEXUS sends alerts to the owner's Telegram only on a change of state: "Nagging every morning about the same known issue would teach its owner to ignore it." The change-only rule was already in its uptime check (2026-08-10); the nightly Sentry alert was added on 2026-09-17 because "Sentry has been receiving everything and telling nobody" during a Redis fault from 2026-09-06 to 09-16 with 1,237 events.[^25]
- firstmate states that "progress, retries, and internal mechanics are never news" and passes on only a short list of events, among them review-ready PRs, real blockers and destructive actions.[^26]
- zudolab/zudo-doc creates a human-check dashboard only when items need the owner: "Zero issues were triaged as skips, so no `no-auto` labels were applied and no human-check dashboard was minted."[^27]

**Over time.** Mostly added from 2026-08 to 2026-12 and still in use. Several followed an incident: NEXUS's Sentry alert came after the unreported fault, and graphty's hook against questions during autonomous rounds came after "one question about a line of wording stopped the issue loop for hours".[^28]

**What it costs.** Monitors need upkeep; in graphty, the evidence reader judges, "the oversight machinery is itself the main maintenance load".[^29] A quiet channel also depends on agents classifying events correctly. In sirixdb/sirix the owner is pulled in only when a PR's vision check flags a change, yet about 30% of later PRs carry no vision check, and nothing gates on its presence.[^30]

**When it fails.**
- A quiet channel does not report its own failure. graphty's owner learned of stalled agent PRs from a drop in token use, and found a lapsed loop after "nobody noticed for four days"; [15](15-tried-and-dropped.md) tells it.[^31]
- A push channel saturates. Smana/cloud-native-ref's main-broken notifier issue #2592 has been open since 2026-10-28 with 12 failure comments.[^32]
- With no session running, nothing pushes at all (Murmur, above).

### Reports written for the reader

**The idea.** Constrain what agents send the owner: short, plain language, the answer first, the current state rather than a history.

**How it looks.**
- Project-NEXUS wrote its rule because "Progress updates and final summaries have become dense and jargon-heavy to the point of being unreadable". The rule: "Lead with the answer … A long dense summary does not get read".[^33]
- saurabhav88/EnviousWispr moved explanations out of its daily digest because the owner "read the earlier shape ... as noise he could not decode".[^34]
- elie222/rakazo enforces a What/Why/Changes/Tested PR template with a CI check; all of the newest 100 closed PRs carry "## What".[^35]

**Over time.** legoESM's brevity rule had to be restated again and again; its instruction file records a "Twelfth ask".[^36] EnviousWispr is the one case of a digest reshaped from the owner's feedback.

**What it costs.** Writing effort moves to the agent, and removed detail has to live somewhere else.

**When it fails.** When the rule is prose only (legoESM). Long agent-written text also outruns the reader: sirix's owner PR bodies average about 34k characters, and its evidence reader infers that no human can read them.[^37] In PIsberg/llm-fw, average commit messages grew from 52 words in May to 240 in August, so, as the evidence reader puts it, "the human's reading budget per change goes to prose".[^38]

### One decision queue with recommendations, and shrinking what counts as a decision

**The idea.** Questions for the owner are collected in one place, each with options and a recommended answer, so the owner can answer quickly and agents keep working meanwhile. Alongside it, people reduce how many questions arise at all. This section covers the queue's size and load; marking the owner's rulings is in [06](06-decisions-do-not-stick.md), and owner decisions as deferred items in [03](03-deferred-things-vanish.md).

**How it looks.**
- lraulin/planner's overnight report is meant to be one "that can be read over coffee", and its "Needs a decision" section lists each item "with your recommendation, not just the question".[^39]
- rvdbreemen/OTGW-firmware sends every question by Discord DM through a coordinating session, one decision per message with a recommendation, and tells agents to "Keep working on what is not blocked while you wait".[^40]
- jlevy/squares funnels owner input into batched issues labelled `blocked:owner-decision` (21 issues).[^41]

**The case: kunchenguid/no-mistakes.** From 2026-08-19 the owner handed almost all project communication to an agent persona that triages every issue and PR. Owner-account comments that do not mention firstmate fell from 25 in August to 4 in September, 4 in October and none in November or December. The agent merges low-risk classes of change itself when CI is green, and holds changes that alter default behaviour for the owner, as "captain-decision hold — waiting on the captain, NOT on the author".[^42] The agent restamps held items, among them on a 14-day re-check. By 2026-12-09, 67 open items had a hold as their latest marker, there had been 364 hold-marker comments (about 274 of them restamps), one item carried 12 hold markers, and the oldest hold dated from 2026-08-29. Owner-authored PRs merged per month fell from 40–49 (July to September) to 5 in October, 3 in November and none in December up to the 10th. A release PR has sat unmerged since 2026-11-05 while 43 commits landed; nothing in the repository says why, and the evidence reader infers it waits for the owner. The evidence file's summary: delegation "scales triage and merging of `restore`/`opt-in` work, but not the captain's decisions. Those queue up, and the agent's restamps add noise rather than reduce the queue."[^43] The same pattern, smaller, appears in planner, whose later overnight reports carry 45 "Needs a decision" items with no closed marker, and in photocraft's 363 open `needs decision` issues.[^44][^3]

**Shrinking what counts as a decision.**
- graphty's hard rule "Act; never ask" (an agent-written heading) rests on the owner's words "asking for my permission to act defeats the entire purpose", and a hook refuses the ask-the-user tool during autonomous rounds.[^28]
- legoESM sends detail questions to a majority vote of two models and the author: "Just ask me big picture / important questions". Votes appear in 281 commits in November.[^45]
- Uncle-J's `ask_gate` hook, above.[^22]

**Over time.** The ways of shrinking what counts as a decision all date from 2026-10 to 2026-12. The one queue seen emptied on a rhythm is zudo-doc's: periodic sweeps closed all 94 `needs-decision` issues, but the newest issue carrying the label was opened on 2026-09-19, and the regime it belonged to has since faded.[^46] OTGW moved from interactive questions to DMs on 2026-11-12 and kept it.

**What it costs.** The owner must still answer, and restamping held items adds noise (no-mistakes). Turning questions into standing rules feeds instruction growth ([10](10-instructions-keep-growing.md)): graphty keeps eight owner standing rules "so that agents stop asking him", and about 38 dated owner or incident citations inline in its instructions and skills.[^47] Shrinking the decisions also moves risk rather than removing it (an inference: an agent or a vote still makes the choice).

**When it fails.** When decisions arrive faster than the owner answers them, the queue becomes the new unread pile (no-mistakes, planner, photocraft). No repository shows a decision queue staying short over months. "Act; never ask" holds where undo is cheap; graphty's evidence file says its approach "Does not transfer to teams without the budget for continuous agent loops".[^29] Some projects keep the owner in, at a cost in the owner's time. FHFHockey-dev/fhfhockey.com required the owner's own pop-up approval for every production write, migration, push or deploy; in one four-day sprint the owner answered about 70 decision pop-ups and waived the scheduled readbacks ("assume success").[^48] Hexalith/Hexalith.EventStore sends its sprint-change proposals (93 files) to the owner for approval.[^49]

### Scheduled digests, or on demand

**The idea.** A report on a fixed rhythm, written by an agent or a script, replaces continuous watching.

**How it looks.**
- EnviousWispr runs a daily report worker, "purely a digest for the founder's morning read", plus a weekly digest.[^34]
- Uncle-J pages only what the owner must act on, and "the rest is read weekly" through a weekly digest script.[^50]
- quarto-dev/q2 has a weekly summary skill that builds a Slack message from merged PRs and direct commits.[^51]

**Over time.** This family is dropped more than any other in this chapter. beads' release newsletter ran from 2026-02-07 to 2026-03-21.[^52] OTGW's daily issue report ran from 2026-04-22 to 2026-07-11.[^53] Runfusion/Fusion's weekly test-velocity dashboard had 29 commits from June 17 to September 30 and then stopped.[^54] planner's overnight reports have been dormant since 2026-10-16.[^39] None of these records a reason for stopping. EnviousWispr's, Uncle-J's and q2's digests still run; the last two are new.

**What it costs.** Compute and CI time (EnviousWispr ran "About 8,100 macOS minutes/week" before cutting its timed runners), plus upkeep.[^55] Where reports stay outside the repository, nobody can check whether they are read; q2's nightly reports are not committed.[^51]

**When it fails.** When the rhythm outlives the attention it serves. The opposite choice exists: squares runs intake only "when the owner asks for one", never on a schedule, and EnviousWispr's CI epic records the founder's direction of 2026-10-13 to "get rid of every automated timed runner; go extremely lean" for its test runs, while its daily digest kept running.[^41][^55]

### A fixed starting point for every re-entry, computed from state

**The idea.** Whoever resumes, the owner after a break or a fresh session after its context was compacted, starts from one named place. The ones that held were a query or a view computed from records that change anyway (git, a tracker, CI), not a document a past session wrote ([I1](01-underlying-ideas.md)). Hand-offs between working sessions are in [12](12-work-badly-sized-or-handed-out.md).

**How it looks.**
- firstmate's `/bearings` renders four fixed sections from one deterministic command and forbids filling gaps from prose: "Do not scrape reports ... to supplement current state".[^56]
- jeffreyp/goread2 starts each session with "Run `bd prime` after compaction or at the start of a new session", and its tracker carried state across bursts of work months apart.[^57]
- HadrienT/quant-modeling writes "resume" issues "so that the next session starts from this issue alone".[^58]
- abdelrahmannasr/yadflow added a computed `yad status --brief` on 2026-10-24, next to the hand-written status paragraph at the top of its roadmap, "for picking up after a break or an AI context reset".[^59]

**Over time.** goread2 is the clearest case of state surviving long gaps, and quant-modeling's single issue queue has held at high output. The prose entry points went the other way: they went stale or grew into the ledgers at the top of this chapter. voonhous/crforge came back from a five-month pause (2026-04-06 to 2026-09-14) and since then keeps status in dated logs, a coverage-badge branch and release tags.[^60]

**What it costs.** A prose entry document needs every session to rewrite it: in air-action-sports, the evidence reader notes, "Each session repeats a full re-sync of three state docs".[^8] A computed view needs tooling that also decays: CCPM's status scripts were wrong from the v2 launch until 2026-11-04, and storytold/craft-repo-status-app's owner made no commit to it after 2026-11-03.[^61][^62]

**When it fails.** When the starting point is a document each session appends to, and when nobody resumes: the entry document freezes. Bearings' reports are private, so a second person cannot use them.[^56]

### Periodic reality checks as a way back in

Some owners re-enter through a dated investigation that re-checks the whole product against its goals and files the gaps; [14](14-from-wishes-to-checklists.md) owns these checks. Here it is enough that a check appended to a growing document adds to the pile (the 16,403-line plan above), and that Dicklesworthstone/asupersync's reality-check plan has been frozen since 2026-09-28.[^63]

### Compact and archive with a removal path, and wholesale resets

**The idea.** Keep the live surface small by moving finished or old material to a retrievable archive, sometimes on a rule that runs without the owner deciding each time. When that fails, some people remove a whole process layer at once ([I7](01-underlying-ideas.md)).

**How it looks.**
- ZeromatterOSS/slug compacts its plan into git-pinned archives ("Original text remains in immutable Git commit `c5e7414d7`") under a rule that compaction is "bounded docs-only" and cannot change milestone state.[^64]
- llm-fw archived its CHANGELOG when GitHub stopped rendering it, then added a test that fails before the file passes 350 KB.[^65]
- mcp_agent_mail_rust is the contrast: an archive request filed on 2026-09-23 at about 2,300 lines needs the owner's written approval under its no-deletion rule, and is still open at 16,403 lines.[^16]

**Resets.** Hexalith's "Remove BMAD" deleted 917,873 lines, including all planning output, and the method was reinstalled the same day; [16](16-packaged-methods-and-practice.md) tells that adoption.[^66] crosstrainingapp deleted process files in bulk twice (6,262 lines on 2026-09-03 and 14,201 on 2026-12-06), and after each, leftovers remained.[^67] Whole restarts of the product are in [15](15-tried-and-dropped.md).

**Over time.** Regrowth is the rule. Escherbridge/fractalengine rolled its runbook from 835 to 147 lines on 2026-10-10; it regrew from 236 lines on 2026-10-11 to 1,770 on 2026-11-20.[^68] slug's plan files went through about ten compaction commits (at least four major compactions of the canonical plan in three months), and the steady burden moved to 795 JSON receipts (13.1 MB) that are not compacted.[^64] llm-fw's changelog sits at 96% of its own ceiling.[^65] After a wholesale rewrite, instruction files regrow faster: +4.8% per commit against +2.8% before (study 1).[^17] No repository shows a compaction rule holding a document's size steady for more than about two months.

**What it costs.** The compaction work itself, and lost obligations when archiving turns into deletion: gematik/zero-lab deleted its archive three days after promising that any of it could come back. [03](03-deferred-things-vanish.md) tells that case.[^69]

**When it fails.** When the cause of growth stays in place, when every removal needs the owner's approval, and when the material archived is still owed work. Bulk closes without a recorded reason recreate the loss. [03](03-deferred-things-vanish.md), under sweeps and bulk closes, contrasts gastownhall/gastown's stale-backlog close and reaper, which closed live bug reports, with EnviousWispr's closes, each with a reason comment, some naming the issue the rest was folded into.[^70][^71]

### Throttle at the source, and automate the routine stream

**The idea.** Limit what enters the owner's queue, above all what agents and bots generate themselves, and hand the routine stream to bots so the owner sees only exceptions.

**How it looks: throttles.**
- autocraft. After 88 self-evaluation issues in two days (#441), it shipped grooming with caps (at most 5 groom closes and 10 investigations per run), and on 2026-12-07 a filing bar and a daily cap of 15 follow-ups (`4d3246dc6`). After grooming shipped (by 2026-12-05), self-evaluation filings fell from 22–37 a day to 15, 10, 12, 26, 7 and 1; follow-up filings fell from 113 on 2026-12-05 to 15 a day on 2026-12-08 and 2026-12-09, after the 2026-12-07 bar and cap.[^18]
- crosstrainingapp dropped its exhaustive triage of review follow-ups on 2026-09-03, after the five-day spiral above.[^19]

**How it looks: automation.**
- Aider-AI/aider's issue bot deduplicates crash reports, ages out questions and closes fixed items; it still ran twice a day on 2026-12-09, six months after the last commit.[^72]
- q2's nightly sweep admits only small, unambiguous issues that need no product decision; of 60 such PRs, 58 merged and 2 were labelled `autofix:needs-human` and closed unmerged.[^73]

**Over time.** autocraft's throttle worked within days, but it is days old. aider's bot keeps intake orderly with nobody deciding, but, as the evidence reader puts it, bug and enhancement intake still need the one human, and "once he stepped back the queue only grows".[^72]

**What it costs.** Throughput lost on purpose, and caps that can drop real items. Bots' own output becomes load: wordcraft's org bot opened 606 issues and made 664 commits, nearly all between 2026-12-01 and 12-09, and storytold/craft-libs' evidence reader notes that "the bot that reduces review load also increases item count".[^74]

**When it fails.** When the volume comes from outside. Throttles on self-generated work did nothing for msgvault, where one contributor opened 116 of 144 open issues, or for firstmate's 1,995 outside PRs.[^75][^1] Teams' handling of outside agents' PRs is in [17](17-alone-or-in-a-team.md).

### One channel between the owner and the agents

**The idea.** The owner talks to one coordinator (an agent or a dispatcher) that filters, translates and holds state, instead of watching boards, PRs and agents directly.

**How it looks.**
- Nomi's instructions say exactly one coordinator session talks to the user; workers never merge and never ask the user directly.[^76]
- OTGW's coordinator owns the DM channel to the maintainer and relays every question.[^40]
- singlepagestartup/singlepagestartup reads the project board for the developer: "The developer should not need to look at GitHub Project to know what to run next".[^77]

**Over time.** In use wherever seen. no-mistakes shows the limit: the owner's own output fell to zero while the decision queue grew.

**What it costs.** The coordinator becomes infrastructure, and a second person cannot see what it filtered. Nomi moved its TODO and raw notes out of the public repository.[^78]

**When it fails or does not apply.** When a team needs a shared view. firstmate's own vision says it "empowers exactly one individual", and its evidence reader judges that it "does not transfer well" to teams.[^79] In a team, the same idea shows up as agents triaging on the owner's behalf and parking only real decisions ([17](17-alone-or-in-a-team.md)).

## Where the evidence disagrees or is thin

**Ask the owner, or decide and record.** graphty, legoESM and Uncle-J took the owner out of detail decisions; FHFHockey and Hexalith kept explicit owner approval; storytold reversed its founder's "Don't stop to ask" on 2026-11-06, when many contributors' agents were working (the reason is the evidence reader's inference).[^80] [06](06-decisions-do-not-stick.md) owns this disagreement. Seen from here, it is the tension between [I10 and I8](01-underlying-ideas.md): marking owner rulings grows the queue, and letting agents act shrinks it and multiplies defaults nobody marked. The evidence shows both costs and settles neither.

**Keep everything or prune.** mcp_agent_mail keeps everything and its re-entry document reached 16,403 lines; zero-lab prunes hard and deleted work that documents still cite.[^69] [03](03-deferred-things-vanish.md) owns this disagreement.

**A schedule or on demand; prose or state.** Many scheduled practices stopped without a stated reason, so it is not known whether they failed or finished. firstmate forbids composing status from prose, while gastown's weekly newsletter was written by a model from the changelog and commits.[^81] No evidence compares how well either kind is read.

**Does automation reduce load or add it?** Both: autocraft's caps cut its own filings, while the same bot added hundreds of issues a week to wordcraft before those caps; after the follow-up cap of 2026-12-07 its daily wordcraft filings fell from 145–164 to 6–17.[^74] Both sides are one organisation's tools, so this is one source; what differs is whether a cap was in place.

**Is dormancy overwhelm?** The evidence files often decline to say. planner: "Whether that is overwhelm or completion cannot be told from the repository".[^82] Of Smana's slowdown, the evidence reader infers "much of this is a change in work mix … not only fatigue".[^83] Fusion: "The repository gives no stated reason for the slowdown".[^54]

**What is thin.**
- What the owner actually reads is mostly invisible. firstmate's planning data and q2's nightly reports are gitignored. No repository shows that a digest was read.
- Measured human time is almost absent. One verified study, of one developer on one project, reports maintenance of its context infrastructure at "approximately 1–2 hours per week" (study 26).[^84]
- Histories are short. autocraft is 38 days old. Most practices here date from 2026-10 to 2026-12, and several (slug's git-pinned compaction, llm-fw's size test, zudo-doc's on-demand dashboard) were seen once.
- Teams. Most evidence is one owner with agents. Overwhelm at team scale shows in the storytold organisation and in beads' maintainer rotation, which is too little to separate solo from team patterns ([17](17-alone-or-in-a-team.md)).

## Related problems

- [02](02-cannot-tell-what-is-done.md): whether the re-entry view and status pages are true.
- [03](03-deferred-things-vanish.md): owner-decision items as the stickiest deferrals, and bulk closing.
- [06](06-decisions-do-not-stick.md): marking owner rulings apart from agent defaults, and the ask-or-decide disagreement.
- [09](09-a-new-file-for-everything.md): the document volume that ledgers and archives add to.
- [10](10-instructions-keep-growing.md): questions turned into standing rules grow the instruction file.
- [12](12-work-badly-sized-or-handed-out.md): hand-offs between sessions, batch sizes and coordinators.
- [13](13-cannot-read-everything.md): routing the owner's review by kind of change.
- [14](14-from-wishes-to-checklists.md): reality checks as a way back in.
- [15](15-tried-and-dropped.md): graphty's machinery case, restarts, and practices dropped without a word.
- [17](17-alone-or-in-a-team.md): the owner's agent triaging for the owner, and what changes with a second person.
- [01](01-underlying-ideas.md): I1, I7, I8, I10 and I11.

## Evidence

- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md)
- [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md)
- [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md)
- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/lraulin-planner.md](../evidence/lraulin-planner.md)
- [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md)
- [evidence/jlevy-squares.md](../evidence/jlevy-squares.md)
- [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md)
- [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md)
- [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md)
- [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md)
- [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md)
- [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md)
- [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md)
- [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md)
- [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md)
- [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md)
- [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md)
- [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md)
- [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md)
- [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md)
- [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md)
- [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md)
- [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/rue-language-rue.md](../evidence/rue-language-rue.md)
- [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md)
- [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md)
- [evidence/methods/ccpm.md](../evidence/methods/ccpm.md)
- [evidence/literature.md](../evidence/literature.md)

## Notes

[^1]: kunchenguid/firstmate, PR and issue totals from `gh-axi api "search/issues?q=repo:kunchenguid/firstmate+is:pr+is:merged"` and the matching counts, taken 2026-12-09; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^2]: gastownhall/beads, totals from the search API on 2026-12-09 (1,100 open issues, 780 open PRs, 140 open PRs labelled `status/awaiting-approval`); see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^3]: storytold/photocraft, `gh-axi pr list/issue list --limit 1` counts (4,938 open issues) and the label list (`needs decision`, 391 issues, open and closed); open count rechecked by search (`repo:storytold/photocraft is:issue is:open label:"needs decision"`: 363 on 2026-12-09, unchanged on 2026-12-10); see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^4]: Dicklesworthstone/mcp_agent_mail_rust, `docs/planning/BRIDGE_PLAN_2026-09-01.md`, created at `34a338de` (2026-09-01), last changed at `83931156` (2026-12-07); line counts 446 → 2,341 → 7,286 → 16,038 → 16,403; checks dated by `git log -i --grep='reality.check'`; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^5]: williamblair333/Uncle-J-s-Refinery, `HANDOFF.md` (7,482 lines, 650,989 bytes at `40d52e4`), first commit `130d5f5`, studied at HEAD `40d52e4`; appended constantly and never pruned since May (the evidence file's table); the 2026-10-03 analysis that proposed archiving HANDOFF to `docs/handoff-archive/YYYY-MM.md` was never carried out and survives only in `bench/doc-claims-baseline.txt`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^6]: TeFuirnever/Murmur, HEAD `f742a1de6272cec3e887c8494b415fe9ed0a737d`, last non-bot commit `cc8f376` (2026-10-12); https://github.com/TeFuirnever/Murmur/issues/485 (open 29 days, no reply, no triage label). The sentence about nothing surfacing user bugs is the evidence reader's inference; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^7]: rue-language/rue, https://github.com/rue-language/rue/issues/3455 (open, no maintainer answer at study time); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^8]: bulletbiter99/air-action-sports, `HANDOFF.md` line 9 and line 1044 ("THE entry point"); `docs/next-session.md` (776 lines, created `98204e9`, last changed `e6d5876`, stale at HEAD); see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^9]: peterjpitcher/the-anchor-management-tools, `tasks/claude-code-audit-report.md` l.122; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^10]: graphty-org/graphty-monorepo, `design/ci/channels-pipeline/budgets-and-trust.md` line 19, table (author's measure); `design/decisions/2026-10-18-golden-local-adopted.md`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^11]: HadrienT/quant-modeling, GitHub Issues as the only task queue (CLAUDE.md `f7e0c70`; `d4a61f3` "Tracking work"); 140 issues, 26 open, 114 closed with a median of 1 day open (API metadata); 413 commits in 2026-11 (`git log --format=%ad --date=format:%Y-%m | sort | uniq -c`); WP 26 (`blueprint/wp/26-performance.md`) grew from 408 lines at `c6b7e00` (2026-11-10) to 3,309 at `8308ff7` (2026-12-03), 23 days and 101 commits; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^12]: zudolab/zudo-doc, bulk listing of all 3,753 issues (`gh issue list --state all --limit 5000`; 13 open); 74 `[Sweep …]` issues from 2026-07-15 to 2026-10-27; sweep issue https://github.com/zudolab/zudo-doc/issues/3443; issue volume peak of 1,041 in April 2026, mostly harness-filed; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^13]: storytold/vectorcraft, `git rev-list --count HEAD` (28,250 commits), 8,560 PRs by the search API, first commit `fa1689bfd8` (2026-09-30); see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^14]: aqm857886159/Nomi, `git log --format=%ad --date=format:%Y-%m | sort | uniq -c` (4,787 commits in 2026-09) and `git log --first-parent --format='%ad %s'` histogram (547 PR merges in September); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^15]: Study 35, "From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents", arXiv 2611.10058; see [evidence/literature.md](../evidence/literature.md).
[^16]: Dicklesworthstone/mcp_agent_mail_rust, RULE 1 and `1291dfbe`; archive request bead `br-kp1in.27` (filed 2026-09-23, still open); the "nothing is ever pruned" sentence is the evidence reader's; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^17]: Study 1, "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095 (+226% instruction growth over a file's life; 67.2% of instruction deaths in wholesale rewrites; +4.8% against +2.8% per commit after a rewrite); see [evidence/literature.md](../evidence/literature.md).
[^18]: storytold/autocraft, https://github.com/storytold/autocraft/issues/441; commit `4d3246dc6` (2026-12-07); `docs/dashboard-spec.md` "Purpose"; daily counts from the evidence reader's export; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^19]: AntaresAndBharani/crosstrainingapp, issues #55–#415 (260 issues in five days); backlog triage added `b97e7d6`, `caaef49` (2026-08-25), removed with `c57feac` (2026-09-03); the reason is inferred in the evidence file; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^20]: Memory-bank method, https://github.com/GreatScottyMac/roo-code-memory-bank/issues/38 (Roo #38); see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^21]: climate-federation/legoESM, `docs/ocean/fidelity/dino_1226_status_board.md` last changed 2026-08-21 (`291daaf389`), `dino_campaign_synthesis.md` last changed 2026-08-30 (`de1426ea31`), both checked in the clone; the quoted sentence is the evidence reader's; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^22]: williamblair333/Uncle-J-s-Refinery, STANDARDS.md@40d52e4 (think-wider section and line 49); `scripts/meta_questions.py` (2026-10-31); PLAN.md Stage 1 item 1. The hook file `hooks/discipline/ask-gate.sh` and its commit `b012ac8` (2026-11-06) were checked in the clone; the evidence file names the hook without a path. The baseline of 14 to 44 hours a week, with the caveat "reviews and fixes can't be separated from new work", is `docs/quality-framework/BASELINES.md` section 3 ("Measured 2026-12-03", `5d16ec9`), checked in the clone and not in the evidence file; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^23]: kenn-io/msgvault, commit message of `ed44430c` (2026-10-05, #1131), and of `0deac31a` (2026-10-22, #1433) for the English-only rule; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^24]: storytold/wordcraft, docs/roadmap.md, Current focus (2026-11-28); 1,461 open PRs at HEAD (items.tsv); see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^25]: jasperfordesq-ai/Project-NEXUS, `.github/workflows/sentry-nightly.yml@7c62a34dc` lines 5–10 and the alerting header; the dates (`uptime-check.yml` added with its change-only rule in `14c7ab535c`, 2026-08-10; `sentry-nightly.yml` added in `57de4f9993`, 2026-09-17) were checked in the clone; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^26]: kunchenguid/firstmate, VISION.md lines 15-16; AGENTS.md lines 350-357; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^27]: zudolab/zudo-doc, https://github.com/zudolab/zudo-doc/issues/3443; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^28]: graphty-org/graphty-monorepo, `.claude/skills/pipeline-round/shared.md` hard rules (owner, 2026-10-25) and "Escalation"; `tools/claude-no-questions-in-rounds.mjs` (added `151cb635f2`, 2026-11-15); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^29]: graphty-org/graphty-monorepo, the evidence reader's assessment in the P11 section; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^30]: sirixdb/sirix, escalation only for "does not align / cannot tell / new-default"; Vision check counts by jq regex over PR bodies after #1479 (38 of 55 merged PRs carry one; #1552 carries none; the only required check is DCO); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^31]: graphty-org/graphty-monorepo, `.claude/skills/issue-round/SKILL.md` @HEAD ("On 2026-11-19 about 45 agent pull requests sat red or conflicting for 1 to 5 days … the owner found it from a drop in token use (#9136)"; Known situations: "The loop stopped running"); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^32]: Smana/cloud-native-ref, notifier job added `4e1f75236` (2026-09-17); https://github.com/Smana/cloud-native-ref/issues/2592 (open since 2026-10-28, 12 bot comments to 2026-12-09); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^33]: jasperfordesq-ai/Project-NEXUS, `CLAUDE.md` lines 18–37 and line 21, `80674f3ad` (2026-08-03); see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^34]: saurabhav88/EnviousWispr, `workers/daily-report/README.md`; `workers/weekly-digest/`; daily report from #1433 (July); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^35]: elie222/rakazo, PR template `f71fb33c8` (#6542, 2026-11-23); PR metadata check `2ba72e370` (2026-12-04); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^36]: climate-federation/legoESM, CLAUDE.md Response Style (RULE 1 "Twelfth ask", 2026-09-08; PLAIN LANGUAGE FIRST, 2026-08-07); see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^37]: sirixdb/sirix, owner PR bodies average 33,720 characters (64 PRs since 2026-11-22); "no human can read the PR bodies" is the evidence reader's inference; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^38]: PIsberg/llm-fw, `git log --format=%B | wc -w` per commit, averaged by month; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^39]: lraulin/planner, `.agents/skills/overnight/SKILL.md` lines 8-10 and 246-248; `agent-os/overnight/YYYY-MM-DD.md` (22 reports, last run 2026-10-16); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^40]: rvdbreemen/OTGW-firmware, `CLAUDE.md:63` at `56548a58` (one question per message with a recommendation; "the coordinator owns the DM channel and relays the answer"); route changed to DM on 2026-11-12 in `1a4c0a48` (TASK-1829); see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^41]: jlevy/squares, https://github.com/jlevy/squares/issues/543 (`blocked:owner-decision`, 21 issues); intake only "when the owner asks for one"; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^42]: kunchenguid/no-mistakes, https://github.com/kunchenguid/no-mistakes/pull/1128#issuecomment-5764565477; owner comment counts (owner-account comments not mentioning firstmate) from the comment corpus; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^43]: kunchenguid/no-mistakes, triage-marker comments 2026-08-19 to 2026-12-09 (jq over the comment corpus); https://github.com/kunchenguid/no-mistakes/pull/1515#issuecomment-7465488201 ("14-day restamp of this captain hold"); release PR #1717 open since 2026-11-05 (43 commits: `git rev-list --count 13b991ee..d456048c`); merged owner PRs per month rechecked with `search/issues?q=repo:kunchenguid/no-mistakes+is:pr+is:merged+author:kunchenguid+merged:<month>` on 2026-12-10 (40, 49, 40, 5, 3, 0); see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^44]: lraulin/planner, overnight reports 2026-08-07 to 2026-10-12 (script count of closed markers); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^45]: climate-federation/legoESM, CLAUDE.md, the 2026-11-03 section; `3520a049bc`, `0a2ff6b2a4`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^46]: zudolab/zudo-doc, `needs-decision` label (94 issues, all closed; newest labelled issue opened 2026-09-19, from creation dates, not label dates); sweep issue https://github.com/zudolab/zudo-doc/issues/4300; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^47]: graphty-org/graphty-monorepo, `design/owner-standing-rules.md` (2026-11-13, eight rules "so that agents stop asking him about the cases they cover"); about 38 dated owner or incident citations such as "(owner, 2026-11-10)" across root CLAUDE.md, the round skills and READMEs; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^48]: FHFHockey-dev/fhfhockey.com, `FIX-SPRINT-DEBRIEF.md` ("Every production action had … pop-up approval"; readbacks waived, "assume success"); TRIAGE.md "C1" (runs withheld 11-13 to 11-16); `tasks/artifacts/calculation-inventory-2026-11-10/master/OWNER-DECISIONS.md` (decisions 83–151 decided by pop-up during the four-day sprint, about 70); see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^49]: Hexalith/Hexalith.EventStore, `_bmad-output/initiative-eventstore/` sprint-change proposals at `9fd66c6a` (93 files counting two `reconcile-` copies; most carry an approved status, a few `proposed`, `open` or `superseded`, checked in the clone); see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^50]: williamblair333/Uncle-J-s-Refinery, STANDARDS `rate-control-limits`; `scripts/qf_weekly_digest.py`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^51]: quarto-dev/q2, `.claude/skills/weekly-summary/SKILL.md` @ d7626915; nightly reports at `.worktrees/autofix-reports/<date>.md` (gitignored); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^52]: gastownhall/beads, `NEWSLETTER.md` (last issue v0.62.0, 2026-03-21); see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^53]: rvdbreemen/OTGW-firmware, `docs/daily-issue-report.md` (2026-04-22 to 2026-07-11, dropped); see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^54]: Runfusion/Fusion, `docs/test-velocity-baseline.md` (29 commits, Jun 17–Sep 30); commits per month from `git log --format=%ad --date=format:%Y-%m | sort | uniq -c`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^55]: saurabhav88/EnviousWispr, https://github.com/saurabhav88/EnviousWispr/issues/3729 (founder direction; CI minutes; "Since 2026-09-16, post-merge and nightly found no confirmed real defect"); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^56]: kunchenguid/firstmate, `.agents/skills/bearings/SKILL.md` lines 48-53, 85-88, 145-160 at `b9f97fa5`, introduced `463cb51d` (2026-07-06); `bin/fm-bearings-snapshot.sh --json`; `data/` is gitignored; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^57]: jeffreyp/goread2, `CLAUDE.md` line 38; commits per month: a quiet stretch 2026-01..04 (17, 18, 16, 7) between busier months 2026-06..07 (93, 122) and 2026-10..11 (104, 105); see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^58]: HadrienT/quant-modeling, issue #384 and https://github.com/HadrienT/quant-modeling/issues/217; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^59]: abdelrahmannasr/yadflow, README "Available now"; https://github.com/abdelrahmannasr/yadflow/issues/349; see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md).
[^60]: voonhous/crforge, commits by month (`git log --format=%ad --date=format:%Y-%m | sort | uniq -c`; dependabot only from 2026-04-06 to 2026-09-14); coverage lock and badges from `b7aaab49` (#551, 2026-10-13); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^61]: CCPM method, https://github.com/automazeio/ccpm/issues/1027, fixed at `0bcfabb` (2026-11-04); see [evidence/methods/ccpm.md](../evidence/methods/ccpm.md).
[^62]: storytold/craft-repo-status-app, last owner commit `dacc011` (2026-11-03); see [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md).
[^63]: Dicklesworthstone/asupersync, `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md`, created `25756c17c`, frozen since `897d7285a` (2026-09-28); see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^64]: ZeromatterOSS/slug, `plan-history.md` lines 5-17; canonical plan peak 8,106 lines on 2026-09-10; `slug-v2-subplans/*.json` (795 files, 13.1 MB); later compactions `2ab04ca8c`, `cec8f300c`; see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md).
[^65]: PIsberg/llm-fw, #816, #817; `test/ci/changelogSize.test.ts` (CHANGELOG at 335,521 bytes, 96% of the ceiling); see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^66]: Hexalith/Hexalith.EventStore, `549c3556`, `0bfd4989`, `ce096e79` (2026-06-02); see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^67]: AntaresAndBharani/crosstrainingapp, `c57feac` (2026-09-03) and `ce8062d` (2026-12-06, PR #724); leftovers #725, #726, #727; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^68]: Escherbridge/fractalengine, `30f10e5` (2026-10-10, "roll RUNBOOK to mission-complete state"); conductor/RUNBOOK.md (1,770 lines, 2026-11-20); see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^69]: gematik/zero-lab, `17ff72e9` (2026-11-02; `backlog.md:22-23`; "any of it can come back") and `60fd9cce` (2026-11-05, "backlog: review of the open tasks", whose body says "Delete the archived tasks"); `backlog.md:27-28`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^70]: gastownhall/gastown, `.beads/backup/issues.jsonl@94cc8228`; https://github.com/gastownhall/gastown/issues/4911; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^71]: saurabhav88/EnviousWispr, issue #4341 comment; also #3618, #5058; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^72]: Aider-AI/aider, `scripts/issues.py` and `.github/workflows/issues.yml` (cron every 12 hours; scheduled runs on 2026-12-09 succeeded); last commit 2026-05-22; the quoted words are the evidence reader's; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^73]: quarto-dev/q2, `.claude/workflows/nightly-autofix.js` (`db699aed`, 2026-11-24); `.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915; `autofix` PRs from `gh-axi pr list --label autofix --state all` (60; 58 merged; #1384 and #1397 closed with `autofix:needs-human`), merged count rechecked by search on 2026-12-10; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^74]: storytold/wordcraft, `autocraft-bot[bot]` (606 issues, 664 commits, first issue #7688 on 2026-11-23; 13 issues before 2026-12-01, commits from 2026-12-02 to 12-09); daily bot issues by `search/issues?q=repo:storytold/wordcraft+is:issue+author:app/autocraft-bot+created:<day>` on 2026-12-10 (164 on 12-05, 145 on 12-06, 17 on 12-07, 6 on 12-08, 11 on 12-09); storytold/craft-libs, P11 section; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md) and [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^75]: kenn-io/msgvault, 144 open issues, 116 by one contributor, 59 opened in the first 9 days of December; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^76]: aqm857886159/Nomi, CLAUDE.md@af44312 "多会话与独立评审"; `docs/engineering/agent-orchestration-playbook.md` §19; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^77]: singlepagestartup/singlepagestartup, `core/next.md`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^78]: aqm857886159/Nomi, `docs/roadmap/TODO.md` moved private at `cb4076b2e` (2026-09-28); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^79]: kunchenguid/firstmate, VISION.md, and the evidence reader's assessment; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^80]: storytold organisation, founder's protocol in CLAUDE.md (2026-09-30), replaced 2026-11-06 by `@AGENTS.md` and shared rule 4; loopcraft CLAUDE.md@4a3c27f lines 8-9; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^81]: gastownhall/gastown, `scripts/generate-newsletter.py`, added `87d73470` (2026-02-05); see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^82]: lraulin/planner, the evidence reader's P11 conclusion; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^83]: Smana/cloud-native-ref, the evidence reader's inference (95 of 142 owner PRs opened since November have a title that mentions a pin, `ai-native-ref` or `maku`); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^84]: Study 26, "Codified Context: Infrastructure for AI Agents in a Complex Codebase", arXiv 2602.20478; see [evidence/literature.md](../evidence/literature.md).
