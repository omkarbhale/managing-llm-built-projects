# Work is the wrong size, duplicated, or lost on the way in

This chapter follows a piece of work from "someone should do this" to "it is on the main branch". It covers four ways that path goes wrong once agents do most of the writing: units of work that are too big or too small, two workers doing the same thing, finished work that never lands, and shared files that every parallel change fights over. A *unit of work* is the item, change, pull request or session handed to a worker, not a unit of code (where a change belongs in the code is chapter [11](11-which-part-does-this-belong-to.md)). The owner's own way back in after a break is chapter [04](04-losing-the-thread.md); whether a handed-back report can be trusted is chapter [13](13-cannot-read-everything.md).

What to do about it, rather than what happened: [playbook 12](../playbook/12-work-badly-sized-or-handed-out.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- Signs: changes too big to review, units so small the bookkeeping is the work, duplicated work, merged work missing from `main`, branches that never land, and many pull requests conflicting on one file. [How to recognise it](#how-to-recognise-it)
- Units grow after they start, and owners break their own size rules. Claims stay when a session ends. A file every change touches turns parallel work into conflicts. Landing can fail silently. [Why it happens](#why-it-happens)
- Mechanical size caps stayed in use (q2, Smana, yadflow). Prose caps were broken. [A size cap a machine enforces, with the reviewable change or one session as the unit](#a-size-cap-a-machine-enforces-with-the-reviewable-change-or-one-session-as-the-unit)
- Reshaping shared data (per-item fragments, IDs that cannot collide) was kept where implemented, unless the scheme around it went (tsz). In storytold a rule alone did not hold. [Shared files and counters taken out of parallel changes](#shared-files-and-counters-taken-out-of-parallel-changes)
- tsz dropped four schemes, from roadmap claim lines to a claim board. Races recurred even with claims. [Claims that are atomic, visible and expiring, and a check for work in flight](#claims-that-are-atomic-visible-and-expiring-and-a-check-for-work-in-flight)
- legoESM's merge-verification protocol was kept, but did not prevent a second, stack-shaped loss. [Landing serialised and verified, with one integrator](#landing-serialised-and-verified-with-one-integrator)
- Disputed: worktrees or one shared checkout, and whether tiny units help. Thin: almost no repository measured outcomes before and after a size rule, and none compared two unit sizes on the same kind of work. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)

## How to recognise it

- **One change is too big for anyone to review.** climate-federation/legoESM merged a pull request of 588 commits and +176,618 lines, whose title ends "[Codex-authored] (COMPLETE)".[^1]
- **The units are so small that the bookkeeping is the work.** ZeromatterOSS/slug opened 1,063 work packets in August 2026, and 67% of that month's commits changed only documents and instructions.[^2]
- **"Two agents did the same work."** In anthropics/claudes-c-compiler, 42 commit subjects say a task was already fixed, a duplicate, or taken by another agent.[^3] A claim board in tsz-org/tsz was created twice, 17 seconds apart, and two agents "BOTH claimed #15913".[^4]
- **"Work disappeared during the merge."** GitHub showed seven legoESM pull requests as merged, but their changes were not on `main`.[^5]
- **Branches that never land.** A census in graphty-org/graphty-monorepo found "574 product commits on 70 branches that never reached master".[^6]
- **"Every PR conflicts on the same file."** On 2026-11-06, 5,385 of 9,915 open pull requests across the storytold organisation conflicted with their base. 1,373 of them touched `ROADMAP.md`.[^7]
- **Many people's agents fix the same issue.** In storytold/photocraft, 172 issues drew fixing pull requests from two or more authors, and 148 of those pull requests were closed unmerged.[^8]

## Why it happens

- **Agents make large diffs cheaply, and nothing stops a unit from growing.** Work grows after it starts. Smana/cloud-native-ref's workstream 9 "Grew from 7 planned tasks to 14 during execution".[^9] Parallel lanes also rebuild a giant unit at merge time: quarto-dev/q2's multi-lane epic landed as one +143,852-line pull request.[^10]
- **Owners break their own size rules.** MrLesk/Backlog.md's README promises "one task = one context window = one PR". The maintainer's own 2.0 push broke every one of the project's sizing rules, with a median first-parent commit of 964 changed lines in 2026-12.[^11] bulletbiter99/air-action-sports calls its "10-file cap per PR" a "Hard rule", and #379 changed 52 files.[^12]
- **Splitting has its own cost.** Each unit carries a plan, a status line, a review and a merge, as slug's August packets show.
- **The tracker did not show work in flight.** rue-language/rue's coordinator skill: "Linear tells you what is Done; it does not tell you what is in flight".[^13]
- **Claims die with the worker, and nothing notices.** Sessions end, run out of quota or are reset, and their claims stay. In the C-compiler run, 21 commits cleared stale locks (6 of them alongside other work), besides 14 harness resets that cleared every lock.[^3]
- **A file that every change touches turns parallel work into conflicts.** This is idea I9 in [01](01-underlying-ideas.md). The cases are in the family on shared files below.
- **Landing can fail silently.** In legoESM, squash merges seconds apart orphaned each other, and stacked pull requests merged into their base instead of `main`;[^5] crforge and orrery hit the stack case too (below). In graphty, work stayed on branches that never landed.[^6]
- **A fact one worker finds does not reach the next.** While running its ONNX ticket ladder automatically (13 tickets, #413–#425, delivered in 16 PRs), TeFuirnever/Murmur's owner counted "≥10" implementers who each burned a full round rediscovering the same chain of facts.[^14]
- **Coordination machinery has its own bookkeeping.** In Dicklesworthstone/frankensqlite, where a claim is a committed tracker update, commits with a `docs(beads)`/`chore(beads)` subject are 20% of the history (2,508 commits); 31% (3,798) touch the tracker file.[^15] The tsz evidence reader sums up nine successive coordination schemes as each "simplified away once its own overhead dominated", a reading backed by 951 claim files and 3,600+ board comments.[^16]

Inferred: single-writer projects show neither duplicates nor lost landings between agents. Aider-AI/aider hands nothing out (one human, one chat, one small commit per request; [evidence](../evidence/Aider-AI-aider.md), P9), and ghuntley/cursed's trouble was the size of each loop's batch (see the calibration family below). Duplicates and lost landings appear once two or more writers run at the same time.

## What people do about it

### A size cap a machine enforces, with the reviewable change or one session as the unit

**The idea.** Put an upper bound on a unit of work, and where possible let a tool refuse work over the bound. Two common forms of the unit are one reviewable change (one item, one branch, one pull request) and one fresh session.

**In real repositories.**
- q2's unattended nightly sweep takes only issues that are "Roughly ≤ 3 production files and ≤ ~100 changed lines, excluding tests". Of its 60 `autofix` pull requests, 58 were merged and 2 were closed unmerged, the 2 that had been sent to a human.[^17] Smana's agent factory auto-merges only Markdown documentation changes under 21 changed lines (`modified_lines`) that add or delete no file.[^18]
- abdelrahmannasr/yadflow's `yad commit` refuses more than `ATOMIC_FILE_LIMIT` staged files without `--force`.[^19]
- gastownhall/beads: "One layer per PR… Stack when a fix spans layers… A 13K-line diff will not be reviewed".[^20] Backlog.md refused a 161-file contributor pull request.[^21]
- Session as the unit: rue split large features "into phases that each fit in one session" after features would not land in one.[^22] q2's TeX workers stop "At the first compaction alert", commit what is done and hand off as `PARTIAL`.[^23] williamblair333/Uncle-J-s-Refinery added a hook on 2026-12-08 that shows "context N%" in every reply and at 70% asks for a hand-off and a restart.[^24]

**Over time.** The mechanical caps stayed in use (q2, Smana, yadflow). Prose caps were broken. In air-action-sports, commits touching more than ten files numbered 13 in May, 3 in June, 5 in July and 1 in November.[^12] The session-threshold rules are recent. Packaged loop methods disagree on whether each unit should get a fresh session at all (see the disagreements below).

**What it costs.** Escape hatches (a 15-file mechanical change in yadflow needed `--force` with "the owner's yes"), and more units: one yadflow feature became 5 pull requests in 3 days.[^19] Larger issues are left to humans. A threshold hook can only remind: the q2 evidence reader rates its PreCompact reminder hook "in use, weak".[^23]

**When it fails.** When the cap is prose only, and when the owner does a rewrite or a wide mechanical change. No adopter of a packaged method's size rule was seen measuring it ([16](16-packaged-methods-and-practice.md)).

### Size calibrated from outcomes, in both directions

**The idea.** Units can be too small as well as too large. Some people adjusted the size from what happened.

**In real repositories.**
- graphty saw that "70 of 73 jobs on 11-15 were single issues, among them nine style fidelity issues that changed the same records and collided in CI". It adopted a grouping rubric with caps by risk class, measured targets (collision pairs from 106 per 14 days to fewer than 15), and a rule that a breach files a `priority:high` issue whose fix "lowers that class's cap by about a quarter". The source cap was lowered that way twice, on 2026-11-29 and 2026-11-30.[^25]
- slug moved its design checkpoint into the implementation packet on 2026-09-14 (`09be5c36d`, "tighten packet scope and reduce iteration overhead"). Then the opposite failure followed: one packet ran from 2026-11-07 to 2026-12-09.[^2]
- cursed's batch size per loop started at "Pick the most important problem", moved up and down between 2 and 20, then rose to 50 and "200 things", and became a single goal on 2025-09-04.[^26] The evidence reader infers that the largest batches coincide with the most inflated claims.

**Over time.** graphty's rubric is the only one seen that feeds counted outcomes back into the cap, and its baselines were not recomputed by the evidence reader.[^25] The other calibrations were one adjustment each.

**What it costs.** graphty's round skill is 57 KB plus 43 KB of shared rules, and its grouping tool had 52 commits in three weeks.[^25]

**When it fails.** When outcomes are not counted per unit, or past units do not predict the next. There is little sign that calibration settled anywhere.

### A dependency graph with a "ready" query

**The idea.** Write the order into the data: items with explicit "blocked by" edges, and a query that answers "what can start now". This is a *ready query*.

**In real repositories.**
- jeffreyp/goread2 uses a "decision gate" item so that "nothing else in the epic will appear as ready until this is closed".[^27]
- wdcossey/Avonic wrote its whole plan as 47 dependency-tiered issues ("start one only when its blockers are closed"); all 47 were closed.[^28]
- hatter6822/seLe4n: "Phase number is execution order. If phase 6 has to run second, it is phase 1 — renumber it".[^29]

**Over time.** The ready query outlived its tools: q2 kept it through three trackers, and its last migration checked "`ready` / `blocked` parity" between the old tracker and the new one.[^30] The tracker comparison is in [16](16-packaged-methods-and-practice.md). Inferred: the query's answer is only as good as the statuses under it, and the stale `in_progress` counts in the next family show how far those drift.

**What it costs.** seLe4n's plan grew from 11 rows to 82, and "renumbered" appears 26 times in it.[^29]

**When it fails.** When work is discovered during execution, and when old items swamp the ready set. jlevy/squares: "Take the next slice from the handoff, not from the backlog … `tbd ready` mixes in the historical backlog".[^31]

### Claims that are atomic, visible and expiring, and a check for work in flight

**The idea.** A *claim on work* is a visible record that a worker has taken an item. The schemes seen differ in three ways: whether only one writer can win (atomic), whether the claim sits where other workers look (visible), and whether it lapses when the worker dies (expiring). No repository measured which of these matters. The companion habit is to search open pull requests and branches for the same work immediately before starting.

**In real repositories.**
- The C-compiler run claimed a task by committing a lock file; a push conflict sent the second agent elsewhere. It still had 47 lock paths created more than once, and locks older than "2 hours" were swept by convention.[^3]
- frankensqlite's claim is a pushed tracker update. After "Two beads-push runs raced in one worktree", the push script "now holds an exclusive lock".[^15] squares requires reading the `claimed` and `skipped` fields, "since a skipped claim also exits zero".[^31]
- storytold/craft-contrib lets a comment-only claim expire after 24 hours, and says agents "SHOULD run steps 1 and 2 right before each issue, not once for the whole list".[^32]
- In-flight checks: rue tells its coordinator to "Check open PRs for each target issue ID before dispatching, not just Linear status".[^13] After duplicate pull requests, Murmur's rule ⑤ says to look for an existing pull request with `gh pr list --head <branch>` before opening one, and to reuse it.[^14] gastownhall/beads added a prior-art search after a 44-day-old pull request "sat merge-ready for 20 days while a 5-day-old duplicate was reviewed and auto-merged with zero comments".[^33]

**Over time.** tsz's sequence is the clearest record. It tried roadmap claim lines, then per-PR claim files, then machine lanes, then an issue claim board, and dropped each in turn.[^16] Races recurred even with claims (the board forked 17 seconds apart), and the reverse happened too: "#17310 landed ~20 min after its claim was declared abandoned".[^4] Items left `in_progress` piled up in all three trackers counted: 258 in frankensqlite, 350 in squares, 182 in q2.[^15][^31][^34]

**What it costs.** Claim bookkeeping (`docs(beads)`/`chore(beads)` commits are 20% of frankensqlite's history; 31% touch its tracker file). Expiry can kill live work, as in tsz's #17310 above. A claim check can also block the wrong work: Runfusion/Fusion removed a file-claim check after two days because a board task "parked on unrelated PR #2398".[^35] The in-flight search costs a lookup per dispatch, and it cannot see unpushed work.

**When it fails.** When claims live in one shared file, when no one sweeps them, or when nobody reads them. smsharma/clax specified `IN PROGRESS: <file> (@agent-1)` claims and never used them once.[^36] No repository counted duplicates before and after a claim rule ([17](17-alone-or-in-a-team.md) covers claims across people).

### Writers isolated, or one checkout on purpose

**The idea.** Give each concurrent writer its own working copy (a git worktree or clone). The opposite choice is one shared checkout, with file reservations and precise staging.

**In real repositories.**
- Smana: "Always work in a git worktree", added the day a concurrent session's commits leaked into another branch and "two commits were merged under the wrong PR" (2026-08-18).[^37] rvdbreemen/OTGW-firmware runs one worktree per live session and tells sessions to "Touch only your own branches and worktrees".[^38]
- The other way: the Dicklesworthstone repositories (one owner) run many agents in one checkout. Their instruction files warn that other agents' uncommitted edits appear "multiple times PER MINUTE".[^39] youngbryan97/aura: "Stage precisely. … `git add -A` will commit their half-finished work under your message".[^40]

**Over time.** Several repositories moved toward isolation after an incident: Smana after its wrong-PR merge, singlepagestartup/singlepagestartup after finding "the main checkout is shared with a live Codex session".[^37][^41] Some moved back after worktrees piled up: Dicklesworthstone/asupersync banned branches and worktrees on 2026-04-20 after cleaning up 53 worktrees, frankensqlite on 2026-12-03 after "357 registered worktrees, with useful work stranded in them".[^42] jasperfordesq-ai/Project-NEXUS banned worktrees on 2026-08-10 and allowed them "when there is a concrete need" on 2026-09-27.[^43]

**What it costs.** Worktrees pile up and strand work: NEXUS's owner was left an orphaned Codex worktree folder holding "tens of gigabytes of dependencies and build output".[^43] The machinery causes its own bugs: in bobmatnyc/claude-mpm, "subagent worktrees clobber the primary checkout's .git/hooks/pre-commit".[^44] A shared checkout costs what aura's rule describes: other agents' half-finished work committed under the wrong message.

**When it fails.** When nobody owns cleanup, and when worktrees share a build directory or a machine (next family).

### Ownership partitioned, with one owner for each shared resource

**The idea.** Give parallel lanes files, crates or domains that do not overlap. Anything that cannot be split, such as the build directory, a device or the merge, gets exactly one owner or a lock.

**In real repositories.**
- rue: "Parallelize across disjoint crates, never across the same hot file", plus reserved error-code ranges "after two workers both minted E0436".[^45]
- zudolab/zudo-doc: "The disjoint-file-set invariant holds within every wave (no two same-wave children edit the same file)".[^46]
- OTGW: "One build at a time on this machine across all sessions and worktrees", with a machine-wide lock.[^38] HadrienT/quant-modeling runs GPU jobs "one at a time (a host-wide lock)".[^47]

**Over time.** rue's and Avonic's rules were added after incidents and kept; Avonic's came from "Two agents that shared one [temp folder] overwrote each other's clean clones".[^48]

**What it costs.** Duplication instead of sharing. In Avonic, "Three overlays each copied `BackdropOpacity()`", repaid in later shared-code pull requests, and part is still open.[^48] Inferred: serialised builds lower throughput; no repository measured by how much.

**When it fails.** When work crosses the seams. graphty is the counter-case: it measured that "79 of 99 pairs of open pull requests that share files merged cleanly", so it checks collisions file by file instead of forbidding overlap.[^25]

### Shared files and counters taken out of parallel changes

**The idea.** A *hot file* is one that every change edits: a status line, roadmap, changelog, claim list or the next sequential number. Under parallel work it becomes the main source of conflicts. People fixed this by changing the shape of the data, not by adding rules: each change writes its own *per-item fragment* (a small file joined into a view by a tool), shared tables are rolled up by one owner, and IDs come from something that cannot collide.

**In real repositories.** Three cases show the whole arc.
- pmatos/jsse kept a test pass count in the README. Pull request #572 measured that "any two concurrent PRs conflict on that line 100% of the time … semantically unresolvable", and that #558 "hit this three times in one sitting". The count was removed on 2026-09-02. The test baseline had been read from `origin/main` since 2026-04-17, and decision records were renamed by UTC minute after numbers collided.[^49]
- tsz put claims in a flat section of `ROADMAP.md`. Commit `6bc47943d5` says it "was the single most common cause of merge conflicts in this repo — every parallel PR appended a new line at the same anchor", and replaced it with one claim file per pull request.[^50]
- storytold measured the conflicts across the organisation: 5,385 of 9,915 open pull requests conflicted on 2026-11-06; 1,373 touched `ROADMAP.md` and `docs/gaps.md` was in 911.[^7] storytold/wordcraft removed the rule that told each change, when it landed, to update the gap list, the parity doc and the progress log and bump their status lines, and the share of mainline commits editing `ROADMAP.md` fell from 37.5% to 7.1%.[^51] The organisation decided on progress fragments with a joiner (RFC-0017) and gap items as files (RFC-0044), but neither was implemented in any of 58 clones a month later.[^7]

Other independent owners did the same. spec-kitty/spec-kitty added per-PR changelog fragments after "With four PRs in flight, every merge cost about three wasted CI cycles".[^52] aqm857886159/Nomi keeps only generated files "that remain correct after a textual merge", after two branches each added a plan and git took a count of 31 when the truth was 32.[^53] OTGW added duplicate-ID hooks because "two worktrees that do not see each other's file pick the same next id".[^38]

**Over time.** The data-shape changes were kept where they were implemented, except where the scheme around them went: tsz deleted its 951 per-PR claim files on 2026-05-14 ("update agent operating model") and made the pull request body the claim.[^50] In storytold a rule alone did not hold: its rule to merge `main` into a pull request only when asked did not stop it in storytold/vectorcraft, which had 82 to 176 "Merge main into" merges a day from 2026-12-01 to 2026-12-07.[^54]

**What it costs.** Fragments need a joiner, and vectorcraft has none.[^54] Union merges keep duplicates: peterjpitcher/the-anchor-management-tools resolved a conflict on its task file by keeping both sides, and 22 sections are still duplicated verbatim three months later.[^55]

**When it fails.** When the shared number must be right on every branch before merge, when contributors keep old habits, and when two clean merges edit the same line: Avonic's #136 and #138 both raised a shared limit from 283 to 284, git merged them "cleanly", and "one raise is lost".[^48]

### Landing serialised and verified, with one integrator

**The idea.** Some work is lost after it is written, at merge time. People merge one change at a time and check that it landed, use merge queues, or give one session the sole right to integrate.

**In real repositories.**
- **legoESM** is the fullest case. On 2026-08-10 squash merges landed seconds apart, five of them from a loop that merged the queue back to back. Its `CONTRIBUTING.md` records what followed: "Squash merges that land within a few seconds of each other clobber one another … and GitHub still shows those PRs `MERGED`". Seven pull requests were lost. The recovery commit `8e76f1fc5d` (#1557) restored five of them from their head branches and left #1541 and part of #1540 for a three-way merge; `CONTRIBUTING.md` says all were recovered, "but only because the head branches still existed". The project wrote a protocol: "`gh pr merge` reporting success is not evidence that the change is on `main`"; "Never loop `gh pr merge`"; "Verify both ancestry and content". On 2026-10-26 a second wave hit a different shape: stacked pull requests were merged "into stacked base branches whose own PRs had already merged to main, so none of their content reached main", and eleven `recover/*` pull requests followed.[^5] The protocol was kept; it did not prevent the second, stack-shaped loss.
- Stacks merged into the wrong base elsewhere: voonhous/crforge's #959 merged into its base branch and "never reached main", and was redone as #960.[^56] 2389-research/orrery's #141 had to be re-landed as #143.[^57]
- One integrator: zudo-doc's child agents commit locally only, a pre-push hook blocks them, and one manager merges and runs the heavy gates.[^46] rue's workers return a diff, and a coordinator integrates it.[^45]

**Over time.** legoESM kept its verification protocol, and spec-kitty kept the queue it added with its fragments.[^52] graphty adopted the Mergify queue on 2026-10-02 and retired it on 2026-10-18: "The stalls were before the merge queue, not in it".[^58] Its run of landing systems is told in [15](15-tried-and-dropped.md).

**What it costs.** Merge churn: vectorcraft has 5,068 "Merge main into <branch>" commits against 7,250 pull request merges.[^54] One integrator carries all the integration: in squares one coordinator owns identifiers, shared registries, integration and commits (rule OR-6), and the evidence reader lists that as its cost.[^31] When the integrator moves too early it breaks work in flight: zudo-doc's premature merge "pruned the worktree out from under a still-running review".[^59] crforge's evidence reader infers that "the human's attention is spent on ordering merges rather than on content".[^56]

**When it fails.** When stacked pull requests merge into a base that has already landed (legoESM's second wave, crforge, orrery), and when the coordinator judges its own checks. A study of one gated workflow found "The weak point was the orchestrator, which runs and judges its own checks".[^60]

### Briefs out, handbacks in, and hand-offs on the item

**The idea.** When a coordinator hands a unit to a worker, the *brief* has required fields (goal, interfaces, what not to touch, where to stop, what to report). The worker returns a structured *handback*. Between sessions, the *hand-off* (what one session leaves for the next) sits on the item the next session opens anyway.

**In real repositories.**
- Nomi runs a hook that refuses an agent brief unless it names the caller and the hand-over point.[^61] rue's worker returns a diff plus a `.meta` file stating "what you VERIFIED BY RUNNING, what you refuted, files touched, test counts".[^45] Avonic's brief has a "What to report back" section: "the PR link, the exact commit, CI's result, the test count …".[^48]
- Hand-offs on the item: HadrienT's tracking issue #217 opens "Where the performance chantier stands, so that a new session can pick it up from here".[^62] graphty keeps per-branch done/left/next notes as a comment on the issue.[^63] erpvarsha-star/forge-os-trial keeps one RESUME STATE block at the top of `PENDING.md` as "the only current one".[^64]

**Over time.** Separate hand-off files were often dropped or frozen within weeks. EmpiricaAI/empirica added 61 hand-off files between models in Nov to Dec 2025 and moved them out of the repository.[^65] forge-os-trial's vendor hand-off file is frozen and its earlier summary is marked "SUPERSEDED".[^64] The forms still in use include hand-offs on an item and one block that is overwritten (see also chapter [15](15-tried-and-dropped.md)). An append-only log also survives: Uncle-J's `HANDOFF.md` has 7,482 lines and is still appended to, and since 2026-12-06 it also takes per-PR fragments.[^24]

**What it costs.** Writing briefs takes time, and a brief that bans questions moves decisions into a list: Avonic's "Don't ask the maintainer anything … put it under 'For you to decide'" appears in 79 of 209 pull requests.[^48] A single block can still grow, and forge-os had stacked 25 dated blocks before trimming them.[^64]

**When it fails.** When the fact a worker needs belongs to no item. Murmur ended up writing it into the always-loaded instructions, which grows them ([10](10-instructions-keep-growing.md)).[^14] And when the handback goes unchecked: Nomi's one-day ledger returned 29 implementations and accepted 6 on first pass.[^61]

### Concurrency capped, attempts bounded, and routing by kind

**The idea.** Limit how many writers run at once, give each delegated unit a time or attempt budget, detect workers that stop reporting, and pick the model or effort level by the kind of work.

**In real repositories.**
- Caps were small. Nomi keeps implementation sessions to "about 3", because more sessions mean a higher chance that the same thing is patched twice.[^61] Avonic's first swarm of five became "Two or three components at a time, not five".[^48] rue runs at most 4 fix workers; zudo-doc throttled waves to 6.[^45][^46]
- Bounds: Hexalith/Hexalith.EventStore's loop has 3 review cycles, 2 dev attempts, 2M tokens per story and a 180-minute session timeout.[^66] rue: "a worker whose final message is a wait is DEAD ... Three workers died exactly this way".[^45] jsse added a step after a run "ended its turn waiting on it, and never reached the 'Open the PR' step".[^67]
- Routing: squares picks model and thinking effort from a task table in its rule OR-2 and must "name both in every dispatch".[^31]

**Over time.** Caps fell after experience: Avonic's, and claude-mpm's "prefer **sequential** delegation over large parallel fan-out" after an empty-output defect.[^48][^68] Liveness checks were added after incidents and kept. The routing evidence is thin: Nomi's basis is one day.

**What it costs.** Throughput, and escalations that land on the owner (jsse logged 43 `sym:human-needed`).[^67]

**When it fails.** graphty's owner called "three jobs" "an arbitrary limit", and its rounds set no fixed total: they pace new jobs by free test slots (between 4 and 6), memory and CI's runners.[^25]

### Intake gated, and bots only behind a narrow scope gate

**The idea.** Stop wasted units before work starts: require an issue or maintainer approval first, cap open pull requests per contributor, and give unattended issue-to-PR bots only small, checkable units.

**In real repositories.**
- Backlog.md made pull requests issue-first after refusing the 161-file one.[^21] kenn-io/msgvault now says roadmap rows are not pre-filed as pull requests: "A row gets an issue and a PR when it is next and review has room". Earlier, 64 of 94 stacked-series pull requests (81 of them from one contributor) closed unmerged; that the rule answers those stacks is the evidence reader's inference.[^69] kunchenguid/firstmate made every installation default to "user/operator" after users' agents began "raising PRs against my repo".[^70]
- Bots: q2's nightly sweep, with its scope gate, is kept.[^17] exponential-im/exponential's hourly worker ran 3,412 times and produced one pull request.[^71] orrery's issue bot was tried on one issue and stopped with "Setup failed" on its fifth attempt.[^57]

**Over time.** Intake rules were kept and tightened; bots without a scope gate tied to a check went idle. Chapter [17](17-alone-or-in-a-team.md) has the outside-contributor side.

**What it costs.** A gate can catch the owner's own agents: msgvault's cap of 5 open pull requests per person was changed the same day to forks only, because "Maintainers' agents stop closing their own PRs to stay under the open-PR cap".[^69] Unattended bots cost runs: exponential's 3,412 runs for one pull request. The evidence does not measure work turned away by a gate.

**When it fails.** Inferred: intake gates have little to gate where one owner writes all the issues. Bots without a scope gate ran without producing work (exponential, orrery).

## Where the evidence disagrees or is thin

- **Worktrees or one shared checkout.** Smana, OTGW, rue, q2, singlepagestartup and other repositories that run parallel writers give each one a worktree, several after a collision. The Dicklesworthstone repositories, one owner, banned worktrees instead (asupersync on 2026-04-20; frankensqlite and mcp_agent_mail_rust on 2026-12-03), and Project-NEXUS banned them and relaxed the ban seven weeks later. Inferred: both choices fail the same way, through work that never reaches the shared branch. Worktrees hide it in directories; a shared checkout exposes it to other agents' commits.
- **Disjoint files or collision checks; merge queues or not.** graphty checks per file where others forbid overlap, and dropped the merge queue spec-kitty adopted (both above).
- **Stacks or combined pull requests.** Stacks caused lost or wrong-base merges in legoESM, crforge and orrery. HadrienT closed a seven-PR stack "in favour of" one combined pull request.[^47]
- **How big a pull request may be.** gastownhall/beads will not review a 13K-line diff; elie222/rakazo says "A large PR is fine; bundling unrelated features is not". A verified study of agentic pull requests lists "PR size" among the reasons for rejection, without a threshold.[^72]
- **Fixed caps or measured capacity.** Nomi, Avonic, rue and zudo-doc fix a small number; graphty paces jobs by free test slots and runners; the Dicklesworthstone repositories run "potentially dozen" agents in one tree.[^39]
- **Are tiny units good?** Two packaged methods push toward small units. The Ralph loop playbook says "Tight tasks + 1 task per loop = _100% smart zone context utilization_", and gotalab/cc-sdd (a packaging of Kiro-style specs) wants each sub-task done "usually within 1-3 hours" and answers overhead with "your specs are probably too big. Break them smaller."[^73] Four repositories record the cost of splitting too finely: slug's packets and graphty's single-issue jobs (both above),[^2][^25] and two more. AntaresAndBharani/crosstrainingapp cut work into subtasks of "under two hours, one pull request" and let review file follow-ups automatically. Between 2026-08-23 and 2026-08-27 it made 148 commits, none of which touched `app/src/main`, while `scripts/` grew from 11,311 to 250,664 bytes.[^74] In Hexalith, a small unit's ceremony outweighed it: the project's own proposal says Story 2.18's product fix was "~80 lines of C#" and its completion tooling "totaled ~700+ lines".[^75] Two tools removed splitting machinery outright. Fusion removed automatic task splitting on 2026-08-20 (`eb3eeb887`, FN-074, "remove task splitting and parent deletion"); the commit says what was removed, not why.[^76] buildermethods/agent-os (Agent OS) v3 retired its task groups and `orchestrate-tasks` command: "Implementation/orchestration phases retired—frontier models handle this well on their own now".[^77] That is the method author's statement, and the evidence holds no measurement behind it. In two of the four the opposite failure followed: slug later ran one packet for a month, and crosstrainingapp's average commit grew from 142 changed lines in August to 3,714 in December after its pipeline was dropped.[^2][^74] The evidence is thin on the central question. No repository compared outcomes at two unit sizes on the same kind of work, and graphty's rubric, the only one that adjusts size from counted outcomes, has baselines the evidence reader did not recompute.[^25]
- **Fresh context per task, or one long session?** The Ralph loop's playbook (ghuntley/how-to-ralph-wiggum) makes each iteration "one fresh context window = one task from IMPLEMENTATION_PLAN.md = one commit". Its packagings moved away from that. The official `ralph-loop` plugin runs the loop "inside your current session" through a Stop hook, which blocks the session from exiting and feeds the same prompt back. frankbria/ralph-claude-code now rotates context inside long sessions, "only at clean turn boundaries" (2026-12-04).[^78] obra/superpowers went one way and then partly back. v5.0.0 (2026-03-09) made subagent-driven development, a fresh implementer subagent for each task, "mandatory on capable harnesses". v6.4.1 (2026-09-18) rebuilt inline execution, where one session implements every task, because the old inline skill "measured the same as running with no plugin at all". Both executors are offered again.[^79] That measurement is from the maintainers' own evals, which the evidence reader did not read. The evidence holds no repository that compared the two shapes on its own work.
- **Should a worker ask the owner, or decide and record?** Avonic batches questions into "For you to decide"; in Escherbridge/fractalengine "Finished W0 sat uncommitted + main red ~8 h behind a blocking question".[^80] Chapter [06](06-decisions-do-not-stick.md) owns this disagreement. Asking grows the owner's queue, and deciding multiplies unmarked agent defaults (I10 against I8 in [01](01-underlying-ideas.md)).
- **Thin.** Almost no repository measured outcomes before and after a size rule or claim expiry. No repository measured whether hand-off notes cut rediscovery; Murmur's count of ten is from before its fix. Concurrency numbers come from experience, not measurement. No verified study measures task sizing or parallel-agent coordination directly. Much of the outside-contributor evidence is one organisation (storytold), and three of the heaviest parallel repositories share one owner.

## Related problems

- [02](02-cannot-tell-what-is-done.md): stale claims and unlanded branches make status wrong, and status files are the hot files here.
- [03](03-deferred-things-vanish.md): leftovers from a unit of work need a home when the unit closes.
- [04](04-losing-the-thread.md): overnight parallel work turns into a decision queue for the owner.
- [11](11-which-part-does-this-belong-to.md): partitioning by crate or domain needs the boundaries that chapter is about.
- [13](13-cannot-read-everything.md): size caps exist so someone can review; handbacks are claims.
- [15](15-tried-and-dropped.md): coordination machinery is often dropped; graphty's landing systems are told there.
- [17](17-alone-or-in-a-team.md): claims across people, and outside agents' pull requests.
- [01](01-underlying-ideas.md): ideas I9 (hot files), I2 (handbacks as claims) and I7 (machinery that only grows).

## Evidence

[climate-federation/legoESM](../evidence/climate-federation-legoESM.md) ·
[pmatos/jsse](../evidence/pmatos-jsse.md) ·
[tsz-org/tsz](../evidence/tsz-org-tsz.md) ·
[storytold org survey](../evidence/storytold-org-survey.md) ·
[storytold/craft-contrib](../evidence/storytold-craft-contrib.md) ·
[storytold/wordcraft](../evidence/storytold-wordcraft.md) ·
[storytold/vectorcraft](../evidence/storytold-vectorcraft.md) ·
[graphty-org/graphty-monorepo](../evidence/graphty-org-graphty-monorepo.md) ·
[quarto-dev/q2](../evidence/quarto-dev-q2.md) ·
[Smana/cloud-native-ref](../evidence/Smana-cloud-native-ref.md) ·
[abdelrahmannasr/yadflow](../evidence/abdelrahmannasr-yadflow.md) ·
[MrLesk/Backlog.md](../evidence/MrLesk-Backlog.md.md) ·
[gastownhall/beads](../evidence/gastownhall-beads.md) ·
[bulletbiter99/air-action-sports](../evidence/bulletbiter99-air-action-sports.md) ·
[rue-language/rue](../evidence/rue-language-rue.md) ·
[williamblair333/Uncle-J-s-Refinery](../evidence/williamblair333-Uncle-J-s-Refinery.md) ·
[ZeromatterOSS/slug](../evidence/ZeromatterOSS-slug.md) ·
[ghuntley/cursed](../evidence/ghuntley-cursed.md) ·
[Aider-AI/aider](../evidence/Aider-AI-aider.md) ·
[wdcossey/Avonic](../evidence/wdcossey-Avonic.md) ·
[jeffreyp/goread2](../evidence/jeffreyp-goread2.md) ·
[hatter6822/seLe4n](../evidence/hatter6822-seLe4n.md) ·
[jlevy/squares](../evidence/jlevy-squares.md) ·
[anthropics/claudes-c-compiler](../evidence/anthropics-claudes-c-compiler.md) ·
[Dicklesworthstone/frankensqlite](../evidence/Dicklesworthstone-frankensqlite.md) ·
[Dicklesworthstone/asupersync](../evidence/Dicklesworthstone-asupersync.md) ·
[Dicklesworthstone/mcp_agent_mail_rust](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md) ·
[TeFuirnever/Murmur](../evidence/TeFuirnever-Murmur.md) ·
[Runfusion/Fusion](../evidence/Runfusion-Fusion.md) ·
[smsharma/clax](../evidence/smsharma-clax.md) ·
[rvdbreemen/OTGW-firmware](../evidence/rvdbreemen-OTGW-firmware.md) ·
[youngbryan97/aura](../evidence/youngbryan97-aura.md) ·
[jasperfordesq-ai/Project-NEXUS](../evidence/jasperfordesq-ai-Project-NEXUS.md) ·
[bobmatnyc/claude-mpm](../evidence/bobmatnyc-claude-mpm.md) ·
[zudolab/zudo-doc](../evidence/zudolab-zudo-doc.md) ·
[HadrienT/quant-modeling](../evidence/HadrienT-quant-modeling.md) ·
[spec-kitty/spec-kitty](../evidence/spec-kitty-spec-kitty.md) ·
[aqm857886159/Nomi](../evidence/aqm857886159-Nomi.md) ·
[peterjpitcher/the-anchor-management-tools](../evidence/peterjpitcher-the-anchor-management-tools.md) ·
[voonhous/crforge](../evidence/voonhous-crforge.md) ·
[2389-research/orrery](../evidence/2389-research-orrery.md) ·
[Escherbridge/fractalengine](../evidence/Escherbridge-fractalengine.md) ·
[EmpiricaAI/empirica](../evidence/EmpiricaAI-empirica.md) ·
[erpvarsha-star/forge-os-trial](../evidence/erpvarsha-star-forge-os-trial.md) ·
[Hexalith/Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md) ·
[kenn-io/msgvault](../evidence/kenn-io-msgvault.md) ·
[kunchenguid/firstmate](../evidence/kunchenguid-firstmate.md) ·
[exponential-im/exponential](../evidence/exponential-im-exponential.md) ·
[singlepagestartup/singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md) ·
[elie222/rakazo](../evidence/elie222-rakazo.md) ·
[Dicklesworthstone/beads_viewer](../evidence/Dicklesworthstone-beads_viewer.md) ·
[AntaresAndBharani/crosstrainingapp](../evidence/AntaresAndBharani-crosstrainingapp.md) ·
[Agent OS (method)](../evidence/methods/agent-os.md) ·
[Kiro-style specs (method)](../evidence/methods/kiro-specs.md) ·
[Beads (method)](../evidence/methods/beads.md) ·
[Ralph loop (method)](../evidence/methods/ralph-loop.md) ·
[Superpowers (method)](../evidence/methods/superpowers.md) ·
[published studies](../evidence/literature.md)

## Notes

[^1]: climate-federation/legoESM, pull request https://github.com/climate-federation/legoESM/pull/1696 (588 commits, +176,618 lines, 421 files; `gh-axi api pulls/N`); see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^2]: ZeromatterOSS/slug, packet counts from `git log -G'^Packet: '` over the canonical plan and manifest (2026-08: 1,063); docs-only share for Aug 2026, 1,022 of 1,509 commits; `09be5c36d` (2026-09-14); WP-7-425 from 2026-11-07 to 2026-12-09, manifest `current-packet.md` at 631 lines before compaction `cec8f300c` (checked in the clone); see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md).
[^3]: anthropics/claudes-c-compiler, lock files under `current_tasks/`; 42 subjects such as `4566b5fc` "RISC-V CSR immediate encoding already fixed in bb04cda6" (`git log --format=%s | grep -iE 'already|another agent|duplicate (task|lock)'` gives 43, one unrelated); duplicate lock `befaa9c1`; stale-lock sweeps `002201a4`, `64e99bd8` ("Remove 10 stale current_tasks lock files that were over 2 hours old"); 21 stale-lock commits and 14 harness resets ("Starting new run; clearing task locks"); 47 lock paths created more than once; see [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md).
[^4]: tsz-org/tsz, https://github.com/tsz-org/tsz/issues/15994 and https://github.com/tsz-org/tsz/issues/15995 (created 17 seconds apart; "Aster … and ClaudeT … BOTH claimed #15913"); body of https://github.com/tsz-org/tsz/issues/17314, rule 8 ("Confirmed twice on 2026-08-13: #17310 landed ~20 min after its claim was declared abandoned"); see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^5]: climate-federation/legoESM, `CONTRIBUTING.md` lines 142–160 at HEAD `785d4851f0` ("Merging: one at a time, and verify it landed"); recovery `8e76f1fc5d` (#1557); the 2026-10-26 wave, body of https://github.com/climate-federation/legoESM/pull/2222 and `recover/*` PRs #2210–#2250; `8e76f1fc5d` body lists the seven missing merges and the five restored, and leaves #1541 and #1540's `model_driver.py` wiring out; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md). The quotes were also checked in the clone.
[^6]: graphty-org/graphty-monorepo, `design/decisions/2026-10-18-golden-local-adopted.md` ("A census found 574 product commits on 70 branches that never reached master, 139 of them fixes to code still on master; 203 of 237 unlanded items had no pull request at all"), HEAD `5b94799509190adac408d83f2e042de873bc60f9`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^7]: storytold/craft-contrib, `rfcs/0017-progress-doc-fragments.md` at `1eaa257`, lines 17-20, and RFC-0044 lines 11-14; non-implementation: no `progress.d`/`gaps.d` paths in any branch of 58 clones (`git log --all -- 'docs/progress.d/*' 'docs/gaps.d/*'`); see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md) and [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^8]: storytold/craft-contrib, `rfcs/0003-claiming-issues.md` lines 16-18 ("storytold/photocraft#3561 counted 172 issues with fixing PRs from two or more authors, and 148 of those PRs closed unmerged"); see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^9]: Smana/cloud-native-ref, `docs/superpowers/specs/2026-08-18-gcp-support-design.md` line 215 at `47d1eaa29` ("Grew from 7 planned tasks to 14 during execution"); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^10]: quarto-dev/q2, https://github.com/quarto-dev/q2/pull/1486 (+143,852/−2,020, 1,713 files, from a TeX epic split across lanes A to C, with a fourth worker, lane D), rebase-merged as 35 commits, the largest `5837e62d`; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^11]: MrLesk/Backlog.md, `README.md` line 42 at HEAD `b52fc8b4`; the evidence reader's commit-size measurement over first-parent commits excluding `backlog/`, lockfiles and README (2026-12: 28 commits, median 964 lines, maximum 52,337) and their finding that the 2.0 push breaks every sizing rule (one commit of 417 files); see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^12]: bulletbiter99/air-action-sports, `CONTRIBUTING.md` line 68 ("10-file cap per PR. Hard rule.") and `.github/PULL_REQUEST_TEMPLATE.md` line 30 ("≤10 files"); #379, `git diff --stat 23f841f^1 23f841f` (52 files); monthly counts of commits touching more than 10 files from `git log --first-parent main` (rechecked in the clone); see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^13]: rue-language/rue, `.claude/skills/integrate-worker/SKILL.md` at HEAD `c07cbdf7480ab230f7a8c57fbb70bcf9e41e527e` ("Check open PRs for each target issue ID before dispatching, not just Linear status. Linear tells you what is Done; it does not tell you what is in flight"); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^14]: TeFuirnever/Murmur, `tasks/lessons.md` entry of 2026-10-06 ("ONNX 迁移工单梯 #413–#425 自动执行，16 PR 全程复盘"; "≥10 个实施者各烧掉一整轮修复'从零发现'同一事实链"; rule ⑤ "开 PR 前先 `gh pr list --head <branch>` 查已有 PR"); duplicate PRs #436/#440 and #457/#458; the fact moved into AGENTS.md in `986dcd9`. The count of ten is the author's, partly backed by the duplicate PRs; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^15]: Dicklesworthstone/frankensqlite, tracker counts at HEAD `4e60330dd355a4a04aaaebb9f7b165acc9e37be5` (258 in_progress, 83 with no assignee); `14e90e7ad` (2026-11-27, "Two beads-push runs raced in one worktree … The push script now holds an exclusive lock"); 2,508 `docs(beads)`/`chore(beads)` subjects of 12,269 commits, 20% of history (claims themselves: 385 "claim" and 64 "file and claim" subjects); `.beads/issues.jsonl`, "3,798 commits touch it (31% of all)"; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^16]: tsz-org/tsz, P9 section of the evidence file: nine schemes from director/EM/worker (https://github.com/tsz-org/tsz/pull/58) to the hourly claim board (#15994); 951 claim files deleted in `6e5d1d2d8b`; 3,600+ board comments; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^17]: quarto-dev/q2, `.claude/skills/autonomously-fix-small-issue/SKILL.md` at `d7626915`; nightly sweep since 2026-11-24; 60 `autofix` PRs, 58 merged, 2 closed unmerged (#1384, #1397), which are the 2 labelled `autofix:needs-human` (GitHub search 2026-12-09, rechecked); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^18]: Smana/cloud-native-ref, `.policy.yml` low-risk classes `docs-links` and `dead-links` (Markdown under `docs/` or `website/content/`, `modified_lines` total "< 21", `file_not_added`, `file_not_deleted`); `factory/split-proposed` (#2672); duplicate factory PRs #2697, #2698, #2700; HEAD `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^19]: abdelrahmannasr/yadflow, `cli/commit.mjs` line 100 at HEAD `5b8886c7`; https://github.com/abdelrahmannasr/yadflow/pull/763 ("with the owner's yes (`yad commit --force`)"; 5 PRs #763, #764, #768, #769, #770 for one feature); see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md).
[^20]: gastownhall/beads, `CONTRIBUTING_PR_GUIDELINES.md` lines 19-23 at `b9fabb298`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^21]: MrLesk/Backlog.md, https://github.com/MrLesk/Backlog.md/pull/669 (161 files, +21k); `eeb77bb3` (2026-07-01, issue-first); `7be17167` (2026-11-22, "Maintainer approval" section); see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^22]: rue-language/rue, `website/content/blog/week-two-and-beyond.md` (a model-written summary; its front-matter prompt says "we had some features that were just too large"); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^23]: quarto-dev/q2, TeX worker protocol `claude-notes/plans/2026-11-18-tex-output-epic/worker-protocol.md` line 45 at `d7626915` ("At the **first compaction alert** at any point, stop working, commit what is done … print the handoff as `PARTIAL` and stop"); PreCompact echo hook in `.claude/settings.json`, rated "in use, weak" in the evidence file; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^24]: williamblair333/Uncle-J-s-Refinery, `handoff.d/2026-12-08-context-pct.md` at HEAD `40d52e41011184edf9464b82742a376f230e9128`; `HANDOFF.md` (7,482 lines; touched by 1,164 commits, 853 of them non-merge; append-only) and `handoff.d/` fragments since 2026-12-06 (#587); see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^25]: graphty-org/graphty-monorepo, `design/ci/issue-grouping.md` §1 "Size cap" (source cap lowered on 2026-11-29, #10646, and 2026-11-30, #10795), §4 and §9 ("One breach"), and `.claude/skills/issue-round/SKILL.md` §1 (owner 2026-10-30, "three jobs is an arbitrary limit"; slot count between 4 and 6) and "70 of 73 jobs on 11-15", at HEAD `5b94799509190adac408d83f2e042de873bc60f9` (checked in the clone); the evidence reader notes the claimed baselines were not recomputed; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^26]: ghuntley/cursed, `PROMPT.md` history: "Pick the most important problem" (2025-05-11), then 3, 5, 7, 10, 5, 3, 2, 10, 5, 10, 20, 50, "200 things" at `87b299d` (2025-08-22), a single goal at `4a050e9` (2025-09-04); inflated claims at `021c3f7` (2025-08-24); see [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md).
[^27]: jeffreyp/goread2, item gr-87j ("All subsequent CI/CD issues are blocked on this one — nothing else in the epic will appear as ready until this is closed") in `issues.jsonl@ed05c73`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^28]: wdcossey/Avonic, `78919751` (47 plan issues, 2026-11-05); `docs/PROCESS.md` lines 16-17; all 47 closed between 11-05 and 11-22; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^29]: hatter6822/seLe4n, CLAUDE.md ("Phase number is execution order …"); SX plan from 11 rows at `e04792161` (2026-11-12) to 82 rows at HEAD, "renumbered" 26 times; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^30]: quarto-dev/q2, braid migration plan `claude-notes/plans/2026-06-08-braid-migration.md` line 38 at `bfab083a` ("`ready` / `blocked` parity | computed correctly", checked in the clone; quoted in evidence/methods/beads.md); bd → br in `d0b8229c`, br → braid in `bfab083a`; see [evidence/methods/beads.md](../evidence/methods/beads.md) and [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^31]: jlevy/squares, `operating-rules.md` OR-2 ("name both in every dispatch"), OR-4, OR-6 (one coordinator owns integration; the evidence file lists this as the cost), OR-19; the skipped-claim quote from the OR-19 pointer in AGENTS.md lines 53–56 at `06756c7`; 350 `in_progress` beads by each bead's front-matter `status:`; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^32]: storytold/craft-contrib, `standards/claims.md` line 21 and RFC-0003, at `1eaa257`; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^33]: gastownhall/beads, `PR_MAINTAINER_GUIDELINES.md` lines 54-60 (on https://github.com/gastownhall/beads/pull/4376 and https://github.com/gastownhall/beads/pull/4939); `scripts/pr-preflight.sh`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^34]: quarto-dev/q2, 182 strands `in_progress` at 2026-12-09, 112 untouched for more than 30 days (jq over `.braid/snapshot.jsonl`), after the audit in `520c4ff0` cut them to 3; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^35]: Runfusion/Fusion, `scripts/check-file-claimed.mjs` added 2026-07-31 (`b8bfcd031`), removed in `1e7f510ee` (2026-08-02, "operator decision after FN-8728 parked on unrelated PR #2398"); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^36]: smsharma/clax, CLAUDE.md lines 257-287 ("IN PROGRESS: background.py (@agent-1)"); no `@agent` claim in `git log -p -- CHANGELOG.md PROGRESS.md`; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^37]: Smana/cloud-native-ref, AGENTS.md lines 39-46 at `47d1eaa29` ("on 2026-08-18 two commits were merged under the wrong PR exactly this way (#1765 / #1766)"); `cf8ed6a9b` (2026-08-18); incident #1765/#1766, revert `7502c975b`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^38]: rvdbreemen/OTGW-firmware, CLAUDE.md line 118 and TASK-1488 `09f8c017` (machine-wide build lock); CLAUDE.md line 26 ("Touch only your own branches and worktrees"); `78571bc2` and `.githooks/README.md` (duplicate-ID checks after 29 task IDs existed twice); HEAD `56548a58`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^39]: Dicklesworthstone/beads_viewer, AGENTS.md lines 888-904; Dicklesworthstone/frankensqlite, AGENTS.md lines 1000-1016; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md) and [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^40]: youngbryan97/aura, AGENTS.md line 51 at HEAD; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^41]: singlepagestartup/singlepagestartup, compaction hand-off `thoughts/shared/handoffs/singlepagestartup/general/2026-09-18_09-12-28_agents-pipeline-compaction.md` L45 ("the main checkout is shared with a live Codex session … Never work in the main checkout"); identical commits on two lines of history, committed under a minute apart and merged separately (`d170721056`/`72414f7c20`); see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^42]: Dicklesworthstone/asupersync, `572406e18` (2026-04-20, after 21 local branches, 56 remote branches and 53 worktrees); Dicklesworthstone/frankensqlite, `61085eb83` (2026-12-03) and AGENTS.md lines 71-76; Dicklesworthstone/mcp_agent_mail_rust, `d80f98d5` (2026-12-03); see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md), [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md) and [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^43]: jasperfordesq-ai/Project-NEXUS, AGENTS.md lines 578–596 (2026-08-10 ban) and `0981855dc` (2026-09-27, lines 40–45, "when there is a concrete need"); AGENTS.md lines 583–588 (orphaned worktree, "tens of gigabytes of dependencies and build output, orphaned, for the owner to find and clear up"); HEAD `7c62a34dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^44]: bobmatnyc/claude-mpm, https://github.com/bobmatnyc/claude-mpm/issues/948 and #929; see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^45]: rue-language/rue, `.claude/workflows/rue-fix-cycle.js` (max 4 workers, reserved error-code ranges, diff plus `.meta`); `.claude/skills/integrate-worker/SKILL.md` line 100 ("Parallelize across **disjoint crates**, never across the same hot file"), at HEAD `c07cbdf7480ab230f7a8c57fbb70bcf9e41e527e`; blog of 2026-06-11 ("we learned that one after two workers both minted E0436"); `9e89ccb97` ("a worker whose final message is a wait is DEAD"); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^46]: zudolab/zudo-doc, https://github.com/zudolab/zudo-doc/issues/3086 (disjoint-file-set invariant, "throttled to 6 concurrent children"); CLAUDE.md lines 67-97 and `scripts/hooks/pre-push`, HEAD `6cf0254fb1ab66de4856de6656e365fa1a83861d`; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^47]: HadrienT/quant-modeling, `.claude/skills/hpc-finance/SKILL.md` line 67 at `d4a61f3` (GPU runs "go one at a time (a host-wide lock)", checked in the clone); https://github.com/HadrienT/quant-modeling/pull/476 ("The seven PRs are closed in favour of this one"); see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^48]: wdcossey/Avonic, ADR 0002; `docs/infra/swarm-brief.md` lines 33-47, 50, 84-85 and 190-193, at HEAD `ce85e1b2`; 79 of 209 PR bodies with "For you to decide"; refactor PRs #150-#152 and #273, and #279 (#149, #153 and #154 from the same roll-up are fixes and a feature), still open #242, #266; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^49]: pmatos/jsse, https://github.com/pmatos/jsse/pull/572 (merged 2026-09-02); baseline from `origin/main` since `063d7ea2` (2026-04-17), AGENTS.md line 94; ADR names in `docs/adr/README.md`; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^50]: tsz-org/tsz, `6bc47943d5` (2026-04-26) commit body; the 951 claim files were themselves deleted on 2026-05-14 in `6e5d1d2d8b` ("update agent operating model"), and the PR body became the claim; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^51]: storytold/wordcraft, `49171f117` (2026-11-20); rule at AGENTS.md `eb3186091` line 65; 635 of 1,691 first-parent commits before, 60 of 842 after; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^52]: spec-kitty/spec-kitty, ADR 2026-11-01-1; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^53]: aqm857886159/Nomi, `build-delivery-ledger.mjs` header at `af44312` and `docs/fixes/2026-09-02-unmergeable-generated-artifact.root-cause.json`; ledger taken out of git in `dfe2540f2`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^54]: storytold/vectorcraft, rule 37 (2026-11-20); merge counts from `git log --merges` (5,068 "Merge main into <branch>" against 7,250 PR merges; 82 to 176 a day from 2026-12-01 to 2026-12-07, rechecked in the clone); `docs/progress/` with no joiner; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^55]: peterjpitcher/the-anchor-management-tools, `2f65142ab` (2026-09-13, `tasks/todo.md` 467 → 873 lines); see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^56]: voonhous/crforge, https://github.com/voonhous/crforge/pull/959 and https://github.com/voonhous/crforge/pull/960; the remark on attention is marked Inferred in the evidence file; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^57]: 2389-research/orrery, #141 re-landed as #143; `jiffy:run` bot on https://github.com/2389-research/orrery/issues/112 (bot comment "Jiffy stopped", "Setup failed", attempt 5); see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^58]: graphty-org/graphty-monorepo, `.mergify.yml` added in `66dbb15405` (2026-10-02); retired by `design/decisions/2026-10-18-golden-local-adopted.md`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^59]: zudolab/zudo-doc, skill `l-lessons-wt-teams-orchestration` ("6 of 7 children this run ended their turn parked"; premature merge "pruned the worktree out from under a still-running review"); see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^60]: "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094 (the authors' own projects); see [evidence/literature.md](../evidence/literature.md).
[^61]: aqm857886159/Nomi, `dispatch-brief-gate.sh` (`a5a22248c`, `20a869d0d`); CLAUDE.md at `cb4076b2e` ("同时进行的实现会话控制在 3 个左右——会话越多，同一件事被各自补一份的概率越高"); `docs/engineering/codex/delivery-ledger.jsonl` (68 lines, all 2026-10-08); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^62]: HadrienT/quant-modeling, https://github.com/HadrienT/quant-modeling/issues/217; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^63]: graphty-org/graphty-monorepo, `tools/branch-note.mjs` (comment `<!-- branch-note -->` on the issue); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^64]: erpvarsha-star/forge-os-trial, `CLAUDE.md` line 19; `30f3c34`; `HANDOFF_KIMI_29Oct2026.md` (frozen) and `HANDOFF_SUMMARY.md` (marked "SUPERSEDED" in `100e8b6`); the 25 earlier dated blocks now under `ARCHIVE.md` lines 4917–7763; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^65]: EmpiricaAI/empirica, 61 `*HANDOFF*` Markdown files added Nov–Dec 2025, moved out in `bdf08158c` (2025-12-06) and `6f6809fa2` (2025-12-10); see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^66]: Hexalith/Hexalith.EventStore, `.bmad-loop/policy.toml` at `9fd66c6a`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^67]: pmatos/jsse, https://github.com/pmatos/jsse/pull/627; 43 `sym:human-needed` comments tallied by reason; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^68]: bobmatnyc/claude-mpm, PM_INSTRUCTIONS.md line 151 ("Empty Output Defect (#573)… prefer **sequential** delegation over large parallel fan-out"); see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^69]: kenn-io/msgvault, https://github.com/kenn-io/msgvault/issues/2553 (2026-12-07); 94 stacked-series PRs, 64 closed unmerged, 81 of the 94 by one contributor; the link between the two is marked Inferred in the evidence file; open-PR cap of 5 per person in `d9c7e5b9`, changed the same day in `a361f1d6` (forks only, cap 10); see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^70]: kunchenguid/firstmate, https://github.com/kunchenguid/firstmate/pull/7172 (`7df545bf`, 2026-10-13); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^71]: exponential-im/exponential, `.github/workflows/ai-bug-fixer.yml` (3412 runs, one PR, #435); see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^72]: "On the Use of Agentic Coding: An Empirical Study of Pull Requests on GitHub", arXiv 2509.14745; rakazo's rule is from its pre-cut AGENTS.md line 53, see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md); see also [evidence/literature.md](../evidence/literature.md).
[^73]: Ralph loop, ghuntley/how-to-ralph-wiggum README l.132 at HEAD `88d488a`; see [evidence/methods/ralph-loop.md](../evidence/methods/ralph-loop.md). Kiro-style specs, gotalab/cc-sdd `tools/cc-sdd/templates/shared/settings/rules/tasks-generation.md` line 125 and `docs/guides/why-cc-sdd.md`@e2a0c67 line 70; see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md). The quotes were also checked in the clones.
[^74]: AntaresAndBharani/crosstrainingapp, `.github/ISSUE_TEMPLATE/subtask.yml` line 9 ("One subtask = one deliverable, under two hours, one pull request"); 148 commits dated 2026-08-23 to 2026-08-27 by author date and by commit date, none touching `app/src/main` (`git log --format=%ad --date=short 56c47656c4 [-- app/src/main]` filtered to 2026-08-23..2026-08-27), `scripts/` from 11,311 bytes (commit before the window) to 250,664 bytes (its last commit), 311,760 by the end of 08-28; average changed lines per first-parent commit Aug 142, Dec 3,714; in-repo pipeline deleted in `c57feac` (2026-09-03); HEAD `56c47656c4eda5194f6f914d3784fd52ce2f1a25`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^75]: Hexalith/Hexalith.EventStore, `sprint-change-proposal-2026-11-29.md`@9fd66c6a §1; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md). The quotes were also checked in the clone.
[^76]: Runfusion/Fusion, `eb3eeb887` FN-074, 2026-08-20, "remove task splitting and parent deletion"; the commit body lists the removed behaviour and gives no reason (checked in the clone); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^77]: Agent OS, https://github.com/buildermethods/agent-os, `CHANGELOG.md@e892e61` line 41; v2 task groups and `orchestrate-tasks` in `CHANGELOG.md@e892e61` lines 141-154; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^78]: Ralph loop, ghuntley/how-to-ralph-wiggum README.md@88d488a l.337 (a fork of ClaytonFarr/ralph-playbook); official plugin `plugins/ralph-loop/README.md@97d48671` in https://github.com/anthropics/claude-plugins-official; frankbria/ralph-claude-code `b210d02` (2026-12-04, "rotate only at clean turn boundaries; the handoff records git status"); see [evidence/methods/ralph-loop.md](../evidence/methods/ralph-loop.md). The quotes were also checked in the clones.
[^79]: obra/superpowers, RELEASE-NOTES.md@22f0b463, v5.0.0 (2026-03-09, "Subagent-driven development mandatory on capable harnesses") and v6.4.1 (2026-09-18, `executing-plans` "was a 64-line stub that measured the same as running with no plugin at all"); see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^80]: Escherbridge/fractalengine, AC-5 in the accountability log, HEAD `7122f1e`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
