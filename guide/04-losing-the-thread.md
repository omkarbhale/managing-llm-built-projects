# Over months I lose the thread and it all feels like too much

This chapter is about the owner's side of a long project: queues, ledgers and questions that pile up faster than one person can read them, and quiet weeks after which nobody can say where things stood. It covers how people kept the owner's attention on the few things that need it, how they got back in after time away, and what that cost. Whether a status page is true is covered in [02](02-cannot-tell-what-is-done.md). Instruction growth is in [10](10-instructions-keep-growing.md), document volume in [09](09-a-new-file-for-everything.md), and routing review by kind of change in [13](13-cannot-read-everything.md).

## How to recognise it

- **Queues that only grow.** kunchenguid/firstmate had 2,008 open pull requests, 1,995 of them from outsiders, and 955 open issues on 2026-12-09.[^1] gastownhall/beads had 1,100 open issues, 780 open PRs and 140 PRs waiting for a human approval.[^2] storytold/photocraft had 4,938 open issues, and 391 carried the `needs decision` label.[^3]
- **Ledgers that nobody can read.** The reality-check plan in Dicklesworthstone/mcp_agent_mail_rust grew from 446 lines on 2026-09-01 to 16,403 on 2026-12-07, with each new check added at the top.[^4] The handoff log in williamblair333/Uncle-J-s-Refinery reached 7,482 lines and 651 KB.[^5] The progress log in smsharma/clax went from 687 lines in February to 4,386 in December.[^6]
- **Dormancy with the status frozen at the last session.** TeFuirnever/Murmur has had no human commit since 2026-10-12, and a user's bug report on the new release sat 29 days with no reply and no triage label.[^7] In rue-language/rue an outside user asked "Has the Rue experimental project been completely abandoned?" and had no maintainer answer.[^8] In bulletbiter99/air-action-sports the handoff file says "No milestone is active and nothing is blocking" next to a 776-line entry document that was stale at HEAD.[^9]
- **The apparatus becoming the load.** An audit of the-anchor-management-tools' own agent setup found "Governance accretes and never sheds. Every plugin added a 'mandatory' layer; none was removed when ignored".[^10] graphty-org/graphty-monorepo counted "six landing systems in five weeks, 21.7% of all commits pipeline work"; [15](15-tried-and-dropped.md) tells that case.[^11]

Things owners in this position say: "There are forty questions waiting for me." "The agents' reports are too long to read." "I came back after two weeks and could not tell where we were." "The handoff file is longer than the code change." "The machinery to manage the agents is now the main work."

## Why it happens

**Output multiplies while one reader stays one reader.** storytold/vectorcraft made 28,250 commits and 8,560 PRs in about ten weeks.[^12] aqm857886159/Nomi made 4,787 commits and 547 PR merges in September 2026, run by one person.[^13] In a survey of 203 developers, "69% (140/202) agreed that line-by-line review could not keep up with agent-generated code" (study 35).[^14] Several evidence files infer that no human reads at the rates their repositories show; that is an inference, because what the owner reads is almost never recorded.

**Records grow by appending, and removal needs the human.** mcp_agent_mail_rust forbids deletion without written permission and tells agents to append "without deleting history". The evidence reader concludes that "nothing is ever pruned unless the owner intervenes".[^15] One verified study of instruction files finds the same shape: files more than triple over their life, and 67.2% of deleted instructions go in wholesale rewrites (study 1).[^16] This is [I7](01-underlying-ideas.md): what only grows regrows after a one-off cut.

**Automation files work faster than anyone absorbs it.** storytold/autocraft's self-evaluation opened 88 issues in two days.[^17] AntaresAndBharani/crosstrainingapp turned review nits into 260 issues in five days, almost all about its own pipeline scripts.[^18] In no-mistakes, the agent's periodic restamps of held items "add noise rather than reduce the queue".[^19]

**Delegation scales everything except decisions.** Agents triage, fix, review and merge, but the questions only the owner can answer wait ([I8](01-underlying-ideas.md)).

**Status needs a writer.** When sessions stop, every status page, digest and handoff stops too. The memory-bank method's adopters report that "Updates stop when the human stops asking".[^20] In climate-federation/legoESM "each campaign's status artefacts freeze when the campaign ends".[^21] Nothing then tells the owner about new input; in Murmur, the evidence reader infers, nothing surfaces user bugs "when no session is active".[^7]

## What people do about it

The families run from naming the problem, through what reaches the owner and how the owner gets back in, to cutting the volume. Across all of them, practices for this problem are dropped more often than kept, and they tend to stop when the owner's attention drops, which is when they are needed (the digests below are the clearest examples). That they stop *because* attention drops is an inference from timing; the repositories rarely say why ([I11](01-underlying-ideas.md)).

### Name the owner's attention as the budget, and measure the owner's load

**The idea.** A project file says the owner's attention, not tokens or build time, is the scarce resource, and mechanisms are judged by what they cost it. A few people also counted the owner's load.

**How it looks.**
- Uncle-J-s-Refinery's STANDARDS.md says the owner's attention "is the scarce resource, and it only reaches problems through pushes (Telegram) and session-start notices. Anything that needs him to go and look will be missed." It counts how often agents ask the owner something: "about 9% of answered turn ends asked him something". An `ask_gate` hook added on 2026-11-06 stops a turn that ends by asking permission for reversible, agreed work.[^22]
- kenn-io/msgvault writes the maintainer time saved into each new contribution rule: "Maintainers spend less time reviewing and closing changes that help no one".[^23]
- Hexalith/Hexalith.EventStore retired a layer of its own machinery because it "imposes negative ROI on a single-maintainer repository ... 17,345 lines across 26 files".[^24]
- An agent audited the-anchor-management-tools' setup from its transcripts: "111 sessions, 1,966 subagent runs", and "sessions are marathons (73% >100 messages, ~18 subagents each)".[^25]

**Over time.** All date from 2026-10 to 2026-12 and are in use. Uncle-J's minutes-per-week baseline is still a plan item; the anchor audit was done once.

**What it costs.** A sentence costs little; a measurement needs a script and someone who acts on the number. Uncle-J's 9% figure leading to its hook is the one case seen of a load measure producing a specific cut.

**When it fails.** Naming the constraint does not bound the queues. storytold/wordcraft wrote "Owner review is the bottleneck" on 2026-11-28 and still had 1,461 open PRs on 2026-12-09.[^26] No repository measures the owner's minutes; measured human time is close to absent from the whole study ([18](18-limits-of-this-guide.md)).

### Quiet by default: push only changes and decisions

**The idea.** Agents and monitors tell the owner only about a change of state, a blocker or a needed decision. Passing checks, retries and progress stay silent or wait for a digest.

**How it looks.**
- jasperfordesq-ai/Project-NEXUS sends alerts to the owner's Telegram only on a change of state: "Nagging every morning about the same known issue would teach its owner to ignore it." The rule came after "Sentry has been receiving everything and telling nobody" during a Redis fault from 2026-09-06 to 09-16 with 1,237 events.[^27]
- firstmate states that "progress, retries, and internal mechanics are never news" and limits what reaches the owner to review-ready PRs, finished findings, gate findings, real blockers, destructive actions and credentials.[^28]
- the-anchor-management-tools' cron watchdog: "A quiet day sends nothing".[^29]
- zudolab/zudo-doc creates a human-check dashboard only when items need the owner: "Zero issues were triaged as skips, so no `no-auto` labels were applied and no human-check dashboard was minted."[^30]

**Over time.** Mostly added from 2026-08 to 2026-12 and still in use. Several came from an incident: NEXUS's from the unreported fault, and graphty's hook against questions during autonomous rounds from "one question about a line of wording stopped the issue loop for hours". graphty also allows escalation only as one `ACTION NEEDED` line, marked so it is not repeated.[^31]

**What it costs.** Monitors need upkeep, and a quiet channel depends on agents classifying events correctly.

**When it fails.**
- A quiet channel does not report its own failure. graphty's owner found about 45 agent PRs sitting red or conflicting for one to five days "from a drop in token use (#9136)", and found a lapsed `/loop` after "nobody noticed for four days".[^32]
- A push channel saturates. Smana/cloud-native-ref's main-broken notifier issue #2592 has been open since 2026-10-28 with 12 failure comments.[^33]
- With no session running, nothing pushes at all (Murmur, above).

### Reports written for the reader

**The idea.** Constrain what agents send the owner: short, plain language, the answer first, the current state rather than a history.

**How it looks.**
- Project-NEXUS wrote its rule because "Progress updates and final summaries have become dense and jargon-heavy to the point of being unreadable". The rule: "Lead with the answer … No unexplained jargon … Short sentences. Short summaries. A long dense summary does not get read".[^34]
- saurabhav88/EnviousWispr moved explanations out of its daily digest because the owner "read the earlier shape ... as noise he could not decode".[^35]
- elie222/rakazo enforces a What/Why/Changes/Tested PR template with a CI check; all of the newest 100 closed PRs carry "## What".[^36]

**Over time.** legoESM's brevity rule had to be restated again and again; its instruction file records a "Twelfth ask".[^37] NEXUS's rule is still visible in its commit subjects. EnviousWispr is the one case of a digest reshaped from the owner's feedback.

**What it costs.** Writing effort moves to the agent, and removed detail has to live somewhere else.

**When it fails.** Where the rule is prose only (legoESM's twelve callouts), and where agents write for other agents. sirixdb/sirix owner PR bodies average about 34k characters.[^38] In PIsberg/llm-fw, average commit messages grew from 52 words in May to 240 in August, so, as the evidence reader puts it, "the human's reading budget per change goes to prose".[^39]

### One decision queue with recommendations, and shrinking what counts as a decision

**The idea.** Questions for the owner are collected in one place, each with its options, consequences and a recommended answer, so the owner can answer quickly and agents keep working meanwhile. Alongside it, people reduce how many questions arise at all. This section covers the queue's size and load. Marking which entries are the owner's rulings and which are agent defaults is in [06](06-decisions-do-not-stick.md); owner decisions as the stickiest deferred items are in [03](03-deferred-things-vanish.md).

**How it looks.**
- planner's overnight report is written "to be read over coffee", and its "Needs a decision" section is the queue the owner works from in the morning, each item "with your recommendation, not just the question".[^40]
- OTGW-firmware sends every question by Discord DM through a coordinating session, one decision per message, with options, consequences and a weighed recommendation, and tells agents to "Keep working on what is not blocked while you wait".[^41]
- jlevy/squares funnels owner input into batched issues labelled `blocked:owner-decision` (21 issues).[^42]

**The case: kunchenguid/no-mistakes.** From 2026-08-19 the owner handed almost all project communication to an agent persona that triages every issue and PR. Owner comments not written by that agent fell from 25 in August to about 4 a month. The agent sorts changes into classes, merges the low-risk classes itself when CI is green, and holds changes that alter default behaviour for the owner, as "captain-decision hold — waiting on the captain, NOT on the author".[^43] The holds were restamped every 14 days. By 2026-12-09, 67 open items had a hold as their latest marker, there had been 364 restamp comments, one item had been restamped 12 times, and the oldest hold dated from 2026-08-29.[^19] Owner-authored PRs fell from 40–49 a month (July to September) to 5 in October, 3 in November and 0 merged in December. A release PR has sat unmerged since 2026-11-05 while 46 commits landed, and nothing in the repository says why; the evidence reader infers it waits for the owner. The evidence file's summary: delegation "scales triage and merging of `restore`/`opt-in` work, but not the captain's decisions. Those queue up, and the agent's restamps add noise rather than reduce the queue."[^19] The same pattern, smaller, appears in planner, where only the first three overnight reports mark their decisions closed and the later reports carry 45 "Needs a decision" items with no closed marker, and in photocraft's 391 `needs decision` issues.[^44][^3]

**Shrinking what counts as a decision.**
- graphty's owner wrote "Act; never ask ... asking for my permission to act defeats the entire purpose", and a hook refuses the ask-the-user tool during autonomous rounds.[^31]
- legoESM sends detail questions to a majority vote of two models and the author: "For such detailed question do not ask me but check with [GLM] and codex and use the majority of votes. Just ask me big picture / important questions". Votes appear in 281 commits in November.[^45]
- Uncle-J's `ask_gate` hook, above.[^22]

**Over time.** Adoption is wide and every example is recent (2026-10 to 2026-12). The one queue seen emptied on a rhythm is zudo-doc's: periodic sweeps closed all 94 `needs-decision` issues, but the label was last applied on 2026-09-19, and the regime it belonged to has since faded.[^46] OTGW moved from interactive questions to DMs on 2026-11-12 and kept it.

**What it costs.** The agent must write a good recommendation and the owner must still answer. Restamping held items adds noise. Shrinking the question count turns questions into standing rules, which feeds instruction growth ([10](10-instructions-keep-growing.md)), and it moves risk rather than removing it.

**When it fails.** When decisions arrive faster than the owner answers them, the queue becomes the new unread pile (no-mistakes, planner, photocraft). No repository shows a decision queue staying short over months. "Act, never ask" holds where undo is cheap; graphty's evidence file says its approach "Does not transfer to teams without the budget for continuous agent loops".[^47] Projects with costly or regulated actions keep the owner in: FHFHockey-dev/fhfhockey.com required the owner's own pop-up approval for every production write, migration, push or deploy, and Hexalith keeps explicit owner approval on 93 sprint-change proposals.[^48][^49] FHFHockey also shows the strain: the owner waived scheduled readbacks ("assume success"), and runs were then withheld for three days.[^48]

### Scheduled digests, or on demand

**The idea.** A report on a fixed rhythm, written by an agent or a script, replaces continuous watching.

**How it looks.**
- EnviousWispr runs a daily report worker, "purely a digest for the founder's morning read", plus a weekly digest.[^35]
- Uncle-J pages only what the owner must act on, and "the rest is read weekly" through a weekly digest script.[^50]
- quarto-dev/q2 has a weekly summary skill that builds a Slack message from merged PRs and direct commits.[^51]

**Over time.** This family is dropped more than any other in this chapter. beads' release newsletter ran from 2026-02-07 to 2026-03-21.[^52] OTGW's daily issue report ran from 2026-04-22 to 2026-07-11.[^53] Fusion's weekly test-velocity dashboard had 29 commits from June 17 to September 30 and then stopped.[^54] planner's overnight reports have been dormant since 2026-10-16.[^40] None of these records a reason for stopping. EnviousWispr's digest, Uncle-J's and q2's are still running; the last two are new.

**What it costs.** Compute and CI time (EnviousWispr ran "About 8,100 macOS minutes/week" before cutting its timed runners), plus upkeep.[^55] Where reports are gitignored or sent outside the repository, nobody can check whether they are read: q2's nightly reports "are not committed, so how the human reads them is not visible".[^51]

**When it fails.** When the rhythm outlives the attention it serves. The opposite choice exists: squares runs intake only "when the owner asks for one", never on a schedule, and EnviousWispr's owner later ordered "get rid of every automated timed runner; go extremely lean".[^42][^55]

### A fixed starting point for every re-entry, computed from state

**The idea.** Whoever resumes, the owner after a break or a fresh session after its context was compacted, starts from one named place. The ones that held were a query or a view computed from records that change anyway (git, a tracker, CI), not a document a past session wrote ([I1](01-underlying-ideas.md)). Whether that view is true is [02](02-cannot-tell-what-is-done.md)'s subject; hand-offs between working sessions are [12](12-work-badly-sized-or-handed-out.md)'s.

**How it looks.**
- firstmate's `/bearings` renders four fixed sections from one deterministic command and forbids filling gaps from prose: "Do not scrape reports, visual-review artifacts, raw status-event tails, or visible conversation history to supplement current state".[^56]
- jeffreyp/goread2 starts each session with "Run `bd prime` after compaction or at the start of a new session to reload full workflow context", and its tracker carried state across bursts of work months apart; a UX brainstorm from 2025-10 was triaged eight months later.[^57]
- HadrienT/quant-modeling writes "resume" issues "so that the next session starts from this issue alone".[^58]
- abdelrahmannasr/yadflow moved in November from a hand-written status paragraph to a computed `yad status --brief`, "where the work stands in about 20 lines … for picking up after a break or an AI context reset".[^59]

**Over time.** goread2 and quant-modeling are the clearest cases of state surviving gaps. The prose entry points went the other way: air-action-sports' single entry document was stale at HEAD, and the mcp_agent_mail plan and Uncle-J's handoff grew into the logs listed at the top of this chapter. voonhous/crforge came back from a five-month pause (2026-04-06 to 2026-09-14) and since then keeps status in dated logs, a coverage-badge branch and release tags, so "a red CI run or a dropped badge names the version and the commit".[^60]

**What it costs.** A prose entry document needs every session to rewrite it, and it grows ("Each session repeats a full re-sync of three state docs" in air-action-sports).[^9] A computed view needs tooling that also decays: CCPM's status scripts were wrong from the v2 launch until 2026-11-04, and storytold/craft-repo-status-app stopped being worked on after 2026-11-03.[^61][^62]

**When it fails.** When the starting point is a document each session appends to, and when nobody resumes: the entry document just freezes. Bearings' reports are private, so a second person cannot use them.[^56]

### Periodic reality checks as a way back in (brief)

Some owners re-enter through a dated investigation that re-checks the whole product against its goals from fresh runs and files the gaps; the four Dicklesworthstone repositories are the main example. [14](14-from-wishes-to-checklists.md) owns these checks: what they found, what they cost, and how their output grew into the 16,403-line plan above. Here it is enough that a check appended to a growing document adds to the pile, and that asupersync's reality-check plan has been frozen since 2026-09-28.[^63]

### Compact and archive with a removal path, and wholesale resets

**The idea.** Keep the live surface small by moving finished or old material to an archive that can still be retrieved, ideally on a rule that runs without the owner deciding each time. When that fails, some people remove a whole process layer in one go ([I7](01-underlying-ideas.md)).

**How it looks.**
- ZeromatterOSS/slug compacts its plan into git-pinned archives ("Original text remains in immutable Git commit `c5e7414d7`") under a rule that compaction is "bounded docs-only" and cannot change milestone state.[^64]
- llm-fw archived its CHANGELOG when GitHub stopped rendering it, then added a test that fails before the file passes 350 KB.[^65]
- mcp_agent_mail_rust is the contrast: an archive request was filed on 2026-09-23 at about 2,300 lines, needs the owner's written approval under its no-deletion rule, and is still open at 16,403 lines.[^15]

**Resets.** Hexalith's "Remove BMAD" deleted 3,754 files and 917,873 lines, including all planning output, and reinstalled the method the same day; the commit message is only "Remove BMAD".[^66] crosstrainingapp deleted process files in bulk twice (6,262 lines on 2026-09-03 and 14,201 on 2026-12-06), and after each change leftovers remained: orchestrator labels, an orphan verification doc, absolute local links.[^67] Whole restarts of the product are covered in [15](15-tried-and-dropped.md).

**Over time.** Regrowth is the rule. Escherbridge/fractalengine rolled its runbook from 835 to 147 lines on 2026-10-10; it regrew from 236 lines on 2026-10-11 to 1,770 on 2026-11-20.[^68] slug's plan cycled through about ten compactions, and the steady burden moved to 795 JSON receipts (13.1 MB) that are not compacted.[^64] llm-fw's changelog sits at 96% of its own ceiling.[^65] The verified study of instruction files finds that after a wholesale rewrite, files regrow faster: +4.8% per commit against +2.8% before (study 1).[^16] No repository shows a compaction rule holding a document's size steady for more than about two months.

**What it costs.** The compaction work itself, and lost obligations when archiving is used as deletion. gematik/zero-lab archived tasks with the promise "Archiving keeps IDs and links, so any of it can come back" and deleted the archive three days later; documents still cite 13 of the deleted IDs.[^69]

**When it fails.** When the cause of growth stays in place, when every removal needs the owner's approval, and when the material archived is still owed work. Bulk closing without reasons recreates loss, as in gastownhall/gastown's stale-backlog close and its reaper that "closed five live bug reports in a single day" ([03](03-deferred-things-vanish.md) tells it).[^70] Removal that records a reason and a target is the one form shown to keep the record: EnviousWispr's backlog cleanups close each item with a comment such as "Folded into #3853, which now tracks what is left. This close fixed nothing and dropped nothing."[^71]

### Throttle at the source, and automate the routine stream

**The idea.** Limit what enters the owner's queue, above all what the agents and bots generate themselves, and hand the routine stream (deduplication, stale closing, dependency updates, small fixes) to bots so the owner sees only exceptions.

**How it looks: throttles.**
- storytold/autocraft. After 88 self-evaluation issues in two days (#441), it shipped grooming with caps (at most 5 groom closes and 10 investigations per run), and on 2026-12-07 a filing bar and a daily cap of 15 follow-ups (`4d3246dc6`). Self-evaluation filings fell from 22–37 a day to 15, 10, 12, 26, 7 and 1.[^17]
- crosstrainingapp abandoned its exhaustive triage of review follow-ups on 2026-09-03, after the five-day spiral above. The evidence reader infers it "generated work faster than product work".[^18]
- zero-lab refuses speculative tasks: "A task exists because someone will do it".[^69]

**How it looks: automation.**
- Aider-AI/aider's issue bot deduplicates crash reports, ages out questions and closes fixed items. It still ran twice a day on 2026-12-09, six months after the last commit.[^72]
- q2's nightly sweep admits only small, unambiguous issues that need no product decision; of 60 such PRs, 56 merged and 2 went to a human.[^73]
- In exponential-im/exponential, 75% of PRs opened in November 2026 were merged by its automerge bot.[^74]

**Over time.** autocraft's throttle worked within days, but it is days old. aider's bot keeps intake orderly with nobody deciding: "once he stepped back the queue only grows".[^72]

**What it costs.** Throughput lost on purpose, and caps that can drop real items. Bots' own output becomes load: wordcraft's org bot opened 606 issues and made 664 commits in about a week, and storytold/craft-libs' evidence reader notes that "the bot that reduces review load also increases item count".[^75]

**When it fails.** When the volume comes from outside. Throttles on self-generated work did nothing for msgvault, where one contributor opened 116 of 144 open issues, or for firstmate's 1,995 outside PRs.[^76][^1] Teams' handling of outside agents' PRs is in [17](17-alone-or-in-a-team.md).

### One channel between the owner and the agents

**The idea.** The owner talks to one coordinator (an agent or a dispatcher) that filters, translates and holds state, instead of watching boards, PRs and agents directly.

**How it looks.**
- Nomi's instructions say exactly one coordinator session talks to the user; workers never merge and never ask the user directly.[^77]
- OTGW's coordinator owns the DM channel to the maintainer and relays every question.[^41]
- singlepagestartup/singlepagestartup reads the project board for the developer: "The developer should not need to look at GitHub Project to know what to run next".[^78]

**Over time.** In use wherever seen. no-mistakes shows the limit: the owner's own output fell to zero while the decision queue grew.

**What it costs.** The coordinator becomes infrastructure, and a second person cannot see what it filtered. Nomi moved its TODO and raw notes out of the public repository.[^79]

**When it fails or does not apply.** When a team needs a shared view. firstmate's own vision says it "empowers exactly one individual", and its evidence reader judges that it "does not transfer well" to teams.[^80] In a team, the same idea shows up as agents triaging on the owner's behalf and parking only real decisions ([17](17-alone-or-in-a-team.md)).

## Where the evidence disagrees or is thin

**Ask the owner, or decide and record.** graphty ("Act; never ask"), legoESM (model vote) and Uncle-J (a hook against permission questions) took the owner out of detail decisions. FHFHockey and Hexalith kept explicit owner approval. storytold reversed its founder's "Don't stop to ask" into asking before irreversible steps once many contributors' agents were working.[^81] Chapter [06](06-decisions-do-not-stick.md) owns this disagreement. Seen from this chapter, it is the tension between [I10 and I8](01-underlying-ideas.md): marking owner rulings and stopping agents at open decisions grows the queue (no-mistakes' 67 holds, photocraft's 391); letting agents act shrinks the queue and multiplies agent defaults nobody marked. The evidence shows both costs and settles neither; the cases differ more by how reversible the work is, and by whether others share it, than by belief.

**Keep everything or prune.** mcp_agent_mail keeps everything and its re-entry document reached 16,403 lines; zero-lab prunes hard and deleted work that documents still cite, and its two rules "pull against each other".[^69] As in [03](03-deferred-things-vanish.md): removal with a recorded reason and target is the one form shown to keep the record. slug's git-pinned archive is a middle path, seen once.

**A schedule or on demand; prose or state.** Scheduled digests (EnviousWispr, q2) sit beside squares' on-demand intake and EnviousWispr's later cut of every timed runner. Many scheduled practices stopped without a stated reason, so it is not known whether they failed or finished. firstmate forbids composing status from prose, while gastown's weekly newsletter was written by a model from the changelog and commits.[^82] No evidence compares how well either kind is read.

**Does automation reduce load or add it?** autocraft's caps cut its own filings, while the same organisation's bot added hundreds of issues a week to wordcraft before those caps. The difference is whether a throttle is in place.

**Is dormancy overwhelm?** The evidence files often decline to say. planner: "Whether that is overwhelm or completion cannot be told from the repository".[^83] Smana's slowdown is "much of this is a change in work mix … not only fatigue".[^84] Fusion: "The repository gives no stated reason for the slowdown".[^54] Few cases state a cause; gastown's successor project is one ([15](15-tried-and-dropped.md)).

**What is thin.**
- What the owner actually reads is mostly invisible. firstmate's planning data and q2's nightly reports are gitignored. No repository shows that a digest was read.
- Measured human time is almost absent. Uncle-J plans a minutes-per-week baseline. One verified study, of one developer on one project, reports maintenance of its context infrastructure at "approximately 1–2 hours per week" (study 26).[^85]
- Histories are short. autocraft is 38 days old. Most practices here date from 2026-10 to 2026-12.
- Seen once: compaction that is git-pinned and forbidden to change state (slug); a test that fails before a changelog passes a size ceiling (llm-fw); a dashboard created only when the owner is needed (zudo-doc); an alert on state change with the stated reason that repeated nagging trains the owner to ignore it (NEXUS).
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
- [01](01-underlying-ideas.md): I1, I4, I7, I8, I10 and I11.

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
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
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
- [evidence/smsharma-clax.md](../evidence/smsharma-clax.md)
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
[^3]: storytold/photocraft, `gh-axi pr list/issue list --limit 1` counts (4,938 open issues) and the label list (`needs decision`, 391 issues); see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^4]: Dicklesworthstone/mcp_agent_mail_rust, `docs/planning/BRIDGE_PLAN_2026-09-01.md`, created at `34a338de` (2026-09-01), last changed at `83931156` (2026-12-07); line counts 446 → 2,341 → 7,286 → 16,038 → 16,403; checks dated by `git log -i --grep='reality.check'`; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^5]: williamblair333/Uncle-J-s-Refinery, `HANDOFF.md` (7,482 lines, 651 KB, 867 commits), first commit `130d5f5`, studied at HEAD `40d52e4`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^6]: smsharma/clax, `CHANGELOG.md`, measured with `git show <rev>:CHANGELOG.md | wc -l` at month-end first-parent commits (687 lines on Feb 23, 4,386 on Dec 8); last change `6ceaa22`; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^7]: TeFuirnever/Murmur, HEAD `f742a1de6272cec3e887c8494b415fe9ed0a737d`, last non-bot commit `cc8f376` (2026-10-12); https://github.com/TeFuirnever/Murmur/issues/485 (open 29 days, no reply, no triage label). The sentence about nothing surfacing user bugs is the evidence reader's inference; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^8]: rue-language/rue, https://github.com/rue-language/rue/issues/3455 (open, no maintainer answer at study time); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^9]: bulletbiter99/air-action-sports, `HANDOFF.md` line 9 and line 1044 ("THE entry point"); `docs/next-session.md` (776 lines, created `98204e9`, last changed `e6d5876`, stale at HEAD); see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^10]: peterjpitcher/the-anchor-management-tools, `tasks/claude-code-audit-report.md` l.122; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^11]: graphty-org/graphty-monorepo, `budgets-and-trust.md` table (author's measure); `design/decisions/2026-10-18-golden-local-adopted.md`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^12]: storytold/vectorcraft, `git rev-list --count HEAD` (28,250 commits), 8,560 PRs by the search API, first commit `fa1689bfd8` (2026-09-30); see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^13]: aqm857886159/Nomi, `git log --format=%ad --date=format:%Y-%m | sort | uniq -c` (4,787 commits in 2026-09) and `git log --first-parent --format='%ad %s'` histogram (547 PR merges in September); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^14]: Study 35, "From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents", arXiv 2611.10058; see [evidence/literature.md](../evidence/literature.md).
[^15]: Dicklesworthstone/mcp_agent_mail_rust, RULE 1 and `1291dfbe`; archive request bead `br-kp1in.27` (filed 2026-09-23, still open); the "nothing is ever pruned" sentence is the evidence reader's; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^16]: Study 1, "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095 (+226% instruction growth over a file's life; 67.2% of instruction deaths in wholesale rewrites; +4.8% against +2.8% per commit after a rewrite); see [evidence/literature.md](../evidence/literature.md).
[^17]: storytold/autocraft, https://github.com/storytold/autocraft/issues/441; commit `4d3246dc6` (2026-12-07); `docs/dashboard-spec.md` "Purpose"; daily counts from the evidence reader's export; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^18]: AntaresAndBharani/crosstrainingapp, issues #55–#415 (260 issues in five days); backlog triage added `b97e7d6`, `caaef49` (2026-08-25), removed with `c57feac` (2026-09-03); the reason is inferred in the evidence file; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^19]: kunchenguid/no-mistakes, triage-marker comments 2026-08-19 to 2026-12-09 (jq over the comment corpus); https://github.com/kunchenguid/no-mistakes/pull/1515#issuecomment-7465488201 ("14-day restamp of this captain hold"); release PR #1717 open since 2026-11-05; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^20]: Memory-bank method, https://github.com/GreatScottyMac/roo-code-memory-bank/issues/38 (Roo #38); see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^21]: climate-federation/legoESM, status board last changed 2026-08-21, synthesis 2026-08-30 (campaign digests frozen, `93286444c0`); see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^22]: williamblair333/Uncle-J-s-Refinery, STANDARDS.md@40d52e4 (think-wider section and line 49); `scripts/meta_questions.py` (2026-10-31); PLAN.md Stage 1 item 1. The hook file `hooks/discipline/ask-gate.sh` and its commit `b012ac8` (2026-11-06) were checked in the clone; the evidence file names the hook without a path; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^23]: kenn-io/msgvault, `ed44430c` (2026-10-05) and `0deac31a`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^24]: Hexalith/Hexalith.EventStore, `0eaa531a` (2026-11-29, −17,657 lines); see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^25]: peterjpitcher/the-anchor-management-tools, `tasks/claude-code-audit-report.md` l.2, l.121; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^26]: storytold/wordcraft, docs/roadmap.md, Current focus (2026-11-28); 1,461 open PRs at HEAD (items.tsv); see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^27]: jasperfordesq-ai/Project-NEXUS, `.github/workflows/sentry-nightly.yml@7c62a34dc`; `sentry-nightly.yml` lines 5–10; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^28]: kunchenguid/firstmate, VISION.md lines 15-16; AGENTS.md lines 350-357; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^29]: peterjpitcher/the-anchor-management-tools, `docs/agent-reference.md` l.46; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^30]: zudolab/zudo-doc, https://github.com/zudolab/zudo-doc/issues/3443; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^31]: graphty-org/graphty-monorepo, shared.md hard rules (owner, 2026-10-25) and "Escalation"; `tools/claude-no-questions-in-rounds.mjs` (2026-11-15); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^32]: graphty-org/graphty-monorepo, `.claude/skills/issue-round/SKILL.md` @HEAD ("On 2026-11-19 about 45 agent pull requests sat red or conflicting for 1 to 5 days … the owner found it from a drop in token use (#9136)"; Known situations: "The loop stopped running"); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^33]: Smana/cloud-native-ref, notifier job added `4e1f75236` (2026-09-17); https://github.com/Smana/cloud-native-ref/issues/2592 (open since 2026-10-28, 12 bot comments to 2026-12-09); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^34]: jasperfordesq-ai/Project-NEXUS, `CLAUDE.md` lines 18–37 and line 21, `80674f3ad` (2026-08-03); see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^35]: saurabhav88/EnviousWispr, `workers/daily-report/README.md`; `workers/weekly-digest/`; daily report from #1433 (July); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^36]: elie222/rakazo, PR template `f71fb33c8` (#6542, 2026-11-23); PR metadata check `2ba72e370` (2026-12-04); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^37]: climate-federation/legoESM, CLAUDE.md Response Style (RULE 1 "Twelfth ask", 2026-09-08; PLAIN LANGUAGE FIRST, 2026-08-07); see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^38]: sirixdb/sirix, owner PR bodies average 33,720 characters (64 PRs since 2026-11-22); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^39]: PIsberg/llm-fw, `git log --format=%B | wc -w` per commit, averaged by month; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^40]: lraulin/planner, `.agents/skills/overnight/SKILL.md` lines 8-10 and 246-248; `agent-os/overnight/YYYY-MM-DD.md` (22 reports, last run 2026-10-16); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^41]: rvdbreemen/OTGW-firmware, `CLAUDE.md:63`; route changed to DM on 2026-11-12 in `1a4c0a48` (TASK-1829); `CLAUDE.md:23` for the coordinator's channel; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^42]: jlevy/squares, https://github.com/jlevy/squares/issues/543 (`blocked:owner-decision`, 21 issues); intake only "when the owner asks for one"; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^43]: kunchenguid/no-mistakes, https://github.com/kunchenguid/no-mistakes/pull/1128#issuecomment-5764565477; owner comment counts from the comment corpus; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^44]: lraulin/planner, overnight reports 2026-08-04 to 2026-10-16 (script count of closed markers); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^45]: climate-federation/legoESM, CLAUDE.md, the 2026-11-03 section; `3520a049bc`, `0a2ff6b2a4`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^46]: zudolab/zudo-doc, `needs-decision` label (94 issues, all closed, last applied 2026-09-19); sweep issue https://github.com/zudolab/zudo-doc/issues/4300; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^47]: graphty-org/graphty-monorepo, the evidence reader's assessment in the P11 section; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^48]: FHFHockey-dev/fhfhockey.com, `FIX-SPRINT-DEBRIEF.md` ("Every production action had … pop-up approval"; readbacks waived, "assume success"); TRIAGE.md "C1" (runs withheld 11-13 to 11-16); see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^49]: Hexalith/Hexalith.EventStore, `_bmad-output/initiative-eventstore/sprint-change-proposal-*.md` (93 files, `status: approved`); see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^50]: williamblair333/Uncle-J-s-Refinery, STANDARDS `rate-control-limits`; `scripts/qf_weekly_digest.py`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^51]: quarto-dev/q2, `.claude/skills/weekly-summary/SKILL.md` @ d7626915; nightly reports at `.worktrees/autofix-reports/<date>.md` (gitignored); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^52]: gastownhall/beads, `NEWSLETTER.md` (last issue v0.62.0, 2026-03-21); see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^53]: rvdbreemen/OTGW-firmware, `docs/daily-issue-report.md` (2026-04-22 to 2026-07-11, dropped); see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^54]: Runfusion/Fusion, `docs/test-velocity-baseline.md` (29 commits, Jun 17–Sep 30); commits per month from `git log --format=%ad --date=format:%Y-%m | sort | uniq -c`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^55]: saurabhav88/EnviousWispr, https://github.com/saurabhav88/EnviousWispr/issues/3729 (founder direction; CI minutes; "Since 2026-09-16, post-merge and nightly found no confirmed real defect"); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^56]: kunchenguid/firstmate, `.agents/skills/bearings/SKILL.md` lines 85-88, 145-160 at `b9f97fa5`, introduced `463cb51d` (2026-07-06); `bin/fm-bearings-snapshot.sh --json`; `data/` is gitignored; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^57]: jeffreyp/goread2, `CLAUDE.md` line 38; activity bursts 2026-01..04, 2026-06..07 and 2026-10..11; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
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
[^69]: gematik/zero-lab, `17ff72e9` (2026-11-02; `backlog.md:22-23`) and `60fd9cce` (2026-11-05, "Delete the archived tasks"); `backlog.md:27-28`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^70]: gastownhall/gastown, `.beads/backup/issues.jsonl@94cc8228`; https://github.com/gastownhall/gastown/issues/4911; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^71]: saurabhav88/EnviousWispr, issue #4341 comment; also #3618, #5058; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^72]: Aider-AI/aider, `scripts/issues.py` and `.github/workflows/issues.yml` (scheduled runs on 2026-12-09 succeeded); last commit 2026-05-22; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^73]: quarto-dev/q2, `.claude/workflows/nightly-autofix.js` (`db699aed`, 2026-11-24); `.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915; GitHub search 2026-12-09; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^74]: exponential-im/exponential, `pr-agent-automerge.yml`; merges by `exponential-automerge[bot]` in November 2026; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^75]: storytold/wordcraft, `autocraft-bot[bot]` (606 issues, 664 commits, first issue #7688 on 2026-11-23); storytold/craft-libs, P11 section; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md) and [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^76]: kenn-io/msgvault, 144 open issues, 116 by one contributor, 59 opened in the first 9 days of December; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^77]: aqm857886159/Nomi, CLAUDE.md@af44312 "多会话与独立评审"; `docs/engineering/agent-orchestration-playbook.md` §19; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^78]: singlepagestartup/singlepagestartup, `core/next.md`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^79]: aqm857886159/Nomi, `docs/roadmap/TODO.md` moved private at `cb4076b2e` (2026-09-28); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^80]: kunchenguid/firstmate, VISION.md, and the evidence reader's assessment; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^81]: storytold organisation, founder's protocol in CLAUDE.md (2026-09-30), replaced 2026-11-06 by `@AGENTS.md` and shared rule 4; loopcraft CLAUDE.md@4a3c27f lines 8-9; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^82]: gastownhall/gastown, `scripts/generate-newsletter.py`, added `87d73470` (2026-02-05); see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^83]: lraulin/planner, the evidence reader's P11 conclusion; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^84]: Smana/cloud-native-ref, the evidence reader's inference (95 of 142 owner PRs since November mention a pin, `ai-native-ref` or `maku`); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^85]: Study 26, "Codified Context: Infrastructure for AI Agents in a Complex Codebase", arXiv 2602.20478; see [evidence/literature.md](../evidence/literature.md).
