# Work is the wrong size, duplicated, or lost on the way in

This chapter follows a piece of work from "someone should do this" to "it is on the main branch". It covers four ways that path goes wrong once agents do most of the writing: units of work that are too big or too small, two workers doing the same thing, finished work that never lands, and shared files that every parallel change fights over. A *unit of work* is the item, change, pull request or session handed to a worker, not a unit of code (where a change belongs in the code is chapter [11](11-which-part-does-this-belong-to.md)). The owner's own way back in after a break is chapter [04](04-losing-the-thread.md); whether a handed-back report can be trusted is chapter [13](13-cannot-read-everything.md).

## How to recognise it

- **One change is too big for anyone to review.** climate-federation/legoESM merged a pull request of 588 commits and +176,618 lines, titled "[Codex-authored] (COMPLETE)".[^1]
- **The units are so small that the bookkeeping is the work.** ZeromatterOSS/slug opened 1,063 work packets in August 2026, and 67% of that month's commits changed only documents and instructions.[^2]
- **"Two agents did the same work."** In anthropics/claudes-c-compiler, 76 commit subjects say a task was already fixed, a duplicate, or taken by another agent.[^3] A claim board in tsz-org/tsz was created twice, 17 seconds apart, and two agents "BOTH claimed #15913".[^4]
- **"Work disappeared during the merge."** GitHub showed seven legoESM pull requests as merged, but their changes were not on `main`.[^5]
- **Branches that never land.** A census in graphty-org/graphty-monorepo found "574 product commits on 70 branches that never reached master".[^6]
- **"Every PR conflicts on the same file."** On 2026-11-06, 5,385 of 9,915 open pull requests across the storytold organisation conflicted with their base. 1,373 of them touched `ROADMAP.md`.[^7]
- **Many people's agents fix the same issue.** In storytold/photocraft, 172 issues drew fixing pull requests from two or more authors, and 148 of those pull requests were closed unmerged.[^8]

## Why it happens

- **Agents make large diffs cheaply, and nothing stops a unit from growing.** Work grows after it starts. Smana/cloud-native-ref's workstream 9 "Grew from 7 planned tasks to 14 during execution".[^9] Parallel lanes also rebuild a giant unit at merge time: quarto-dev/q2's multi-lane epic landed as one +143,852-line pull request.[^10]
- **Owners break their own size rules.** MrLesk/Backlog.md's maintainer wrote "one task = one context window = one PR", then the 2.0 push "breaks every sizing rule above", with a median commit of 934 lines in 2026-12.[^11] bulletbiter99/air-action-sports calls "≤10 files" a "Hard rule", and #379 changed 52 files.[^12]
- **Splitting has its own cost.** Each unit carries a plan, a status line, a review and a merge, as slug's August packets show.
- **Trackers record what is done, not what is in flight.** rue-language/rue: "Linear tells you what is Done; it does not tell you what is in flight".[^13]
- **Claims die with the worker, and nothing notices.** Sessions end, run out of quota or are reset, and their claims stay. The C-compiler run needed 23 commits only to clear stale locks.[^3]
- **A file that every change touches turns parallel work into conflicts.** This is idea I9 in [01](01-underlying-ideas.md). The cases are in the family on shared files below.
- **Landing can fail silently.** Squash merges seconds apart orphan each other, stacked pull requests merge into their base instead of `main`, and work stays in a local branch.
- **Hand-offs carry instructions but not the facts.** TeFuirnever/Murmur's owner counted "≥10" implementers who each burned a full round rediscovering the same chain of facts.[^14]
- **Coordination machinery has its own bookkeeping.** Claim commits are 20% of Dicklesworthstone/frankensqlite's history (2,508 commits).[^15] The tsz evidence reader sums up nine successive coordination schemes as each "simplified away once its own overhead dominated", a reading backed by 951 claim files and 3,600+ board comments.[^16]

Inferred: single-agent, single-chat projects (Aider-AI/aider, ghuntley/cursed) report sizing problems, but not duplicates or lost landings. Those appear once two or more writers run at the same time.

## What people do about it

### A size cap a machine enforces, with the reviewable change or one session as the unit

**The idea.** Put an upper bound on a unit of work, and where possible let a tool refuse work over the bound. Two common forms of the unit are one reviewable change (one item, one branch, one pull request) and one fresh session.

**In real repositories.**
- q2's unattended nightly sweep takes only issues that are "Roughly ≤ 3 production files and ≤ ~100 changed lines, excluding tests". Its 60 `autofix` pull requests had 56 merged, 2 closed and 2 sent to a human.[^17] Smana's agent factory auto-merges only changes with `modified_lines < 21` and no added or deleted files.[^18]
- abdelrahmannasr/yadflow's `yad commit` refuses more than `ATOMIC_FILE_LIMIT` staged files without `--force`.[^19]
- gastownhall/beads: "One layer per PR… Stack when a fix spans layers… A 13K-line diff will not be reviewed".[^20] Backlog.md refused a 161-file contributor pull request.[^21]
- Session as the unit: rue split large features "into phases that each fit in one session" after features would not land in one.[^22] q2's TeX workers stop "At the first compaction alert", commit what is done and hand off as `PARTIAL`.[^23] williamblair333/Uncle-J-s-Refinery added a hook on 2026-12-08 that shows "context N%" in every reply and at 70% asks for a hand-off and a restart.[^24]

**Over time.** The mechanical caps stayed in use (q2, Smana, yadflow). Prose caps were broken. In air-action-sports, commits touching more than ten files numbered 13 in May, 3 in June, 5 in July and 1 in November.[^12] The session-threshold rules are recent. Packaged loop methods disagree on whether each unit should get a fresh session at all (see the disagreements below).

**What it costs.** Escape hatches (a 15-file mechanical change in yadflow needed `--force` with "the owner's yes"), and more units: one yadflow feature became 5 pull requests in 3 days.[^19] Larger issues are left to humans. A threshold hook can only remind: the q2 evidence reader rates its PreCompact reminder hook "in use, weak".[^23]

**When it fails.** When the cap is prose only, and when the owner does a rewrite or a wide mechanical change. No adopter of a packaged method's size rule was seen measuring it ([16](16-packaged-methods-and-practice.md)).

### Size calibrated from outcomes, in both directions

**The idea.** Units can be too small as well as too large. Some people adjusted the size from what happened.

**In real repositories.**
- graphty saw that "70 of 73 jobs on 11-15 were single issues, among them nine style fidelity issues that changed the same records and collided in CI". It adopted a grouping rubric with caps by risk class, measured targets (collision pairs from 106 per 14 days to under 15), and a rule that "a breach lowers that class's cap by about a quarter automatically".[^25]
- slug moved its design checkpoint into the implementation packet on 2026-09-14 (`09be5c36d`, "tighten packet scope and reduce iteration overhead"). Then the opposite failure followed: one packet ran from 2026-11-07 to 2026-12-09.[^2]
- cursed's batch size per loop went from "Pick the most important problem" to 3, 10, 50, "200 things", and then to a single goal on 2025-09-04.[^26] The evidence reader infers that the largest batches coincide with the most inflated claims.

**Over time.** graphty's rubric is the only one seen with automatic feedback, and its baselines were not recomputed by the evidence reader.[^25] The other calibrations were one adjustment each.

**What it costs.** graphty's round skill is 57 KB plus 43 KB of shared rules, and its grouping tool had 52 commits in three weeks.[^25]

**When it fails.** When outcomes are not counted per unit, or past units do not predict the next. There is little sign that calibration settled anywhere.

### A dependency graph with a "ready" query

**The idea.** Write the order into the data: items with explicit "blocked by" edges, and a query that answers "what can start now". This is a *ready query*.

**In real repositories.**
- jeffreyp/goread2 uses a "decision gate" item so that "nothing else in the epic will appear as ready until this is closed".[^27]
- wdcossey/Avonic wrote its whole plan as 47 dependency-tiered issues ("start one only when its blockers are closed"); all 47 were closed.[^28]
- hatter6822/seLe4n: "Phase number is execution order. If phase 6 has to run second, it is phase 1 — renumber it".[^29]

**Over time.** The ready query outlived its tools: q2 kept "ready/blocked parity" through three trackers.[^30] The tracker comparison is in [16](16-packaged-methods-and-practice.md). Its answer is only as good as the statuses under it.

**What it costs.** seLe4n's plan grew from 11 rows to 82, and "renumbered" appears 26 times in it.[^29]

**When it fails.** When work is discovered during execution, and when old items swamp the ready set. jlevy/squares: "Take the next slice from the handoff, not from the backlog … `tbd ready` mixes in the historical backlog".[^31]

### Claims that are atomic, visible and expiring, and a check for work in flight

**The idea.** A *claim on work* is a visible record that a worker has taken an item. Claims that held were atomic (one writer wins), visible where other workers look, and expired when the worker died. The companion habit is to search open pull requests and branches for the same work immediately before starting.

**In real repositories.**
- The C-compiler run claimed a task by committing a lock file; a push conflict sent the second agent elsewhere. It still had 47 lock paths created more than once, and locks older than "2 hours" were swept by convention.[^3]
- frankensqlite's claim is a pushed tracker update. After "Two beads-push runs raced in one worktree", the push script "now holds an exclusive lock".[^15] squares requires reading the `claimed` and `skipped` fields, "since a skipped claim also exits zero".[^31]
- storytold/craft-contrib lets a comment-only claim expire after 24 hours, and says agents "SHOULD run steps 1 and 2 right before each issue, not once for the whole list".[^32]
- In-flight checks: rue tells its coordinator to "Check open PRs for each target issue ID before dispatching, not just Linear status".[^13] After duplicate pull requests, Murmur's rule ⑤ says to look for an existing pull request with `gh pr list --head <branch>` before opening one, and to reuse it.[^14] gastownhall/beads added a prior-art search after a 44-day-old pull request "sat merge-ready for 20 days while a 5-day-old duplicate was reviewed and auto-merged with zero comments".[^33]

**Over time.** tsz's sequence is the clearest record. It tried roadmap claim lines, then per-PR claim files, then machine lanes, then an issue claim board, and dropped each in turn.[^16] Races recurred even with claims (the board forked 17 seconds apart), and the reverse happened too: "#17310 landed ~20 min after its claim was declared abandoned".[^4] Stale claims pile up wherever agents write them: 258 `in_progress` in frankensqlite, 356 in squares, 182 in q2.[^15][^31][^34]

**What it costs.** Claim bookkeeping (20% of frankensqlite's history). Expiry can kill live work. Runfusion/Fusion removed a file-claim check after two days because it parked a board task "on unrelated PR #2398".[^35] The in-flight search costs a lookup per dispatch, and it cannot see unpushed work.

**When it fails.** When claims live in one shared file, when no one sweeps them, or when nobody reads them. smsharma/clax specified `IN PROGRESS (@agent-1)` claims and never used them once.[^36] No repository counted duplicates before and after a claim rule ([17](17-alone-or-in-a-team.md) covers claims across people).

### Writers isolated, or one checkout on purpose

**The idea.** Give each concurrent writer its own working copy (a git worktree or clone). The opposite choice is one shared checkout, with file reservations and precise staging.

**In real repositories.**
- Smana: "Always work in a git worktree", added after "commits merged under the wrong PR when a branch inherited another session's commits".[^37] rvdbreemen/OTGW-firmware runs one worktree per live session and tells sessions to "Touch only your own branches and worktrees".[^38]
- The other way: the Dicklesworthstone repositories (one owner) run many agents in one checkout. Their instruction files warn that other agents' uncommitted edits appear "multiple times PER MINUTE".[^39] youngbryan97/aura: "Stage precisely. … `git add -A` will commit their half-finished work under your message".[^40]

**Over time.** Several repositories moved toward isolation after an incident: Smana after its wrong-PR merge, singlepagestartup/singlepagestartup after finding "the main checkout is shared with a live Codex session".[^37][^41] Some moved back after worktrees piled up: Dicklesworthstone/asupersync banned branches and worktrees on 2026-04-20 after cleaning up 53 worktrees, frankensqlite on 2026-12-03 after "357 registered worktrees, with useful work stranded in them".[^42] jasperfordesq-ai/Project-NEXUS banned worktrees on 2026-08-10 and allowed them "when there is a concrete need" on 2026-09-27.[^43]

**What it costs.** Worktrees pile up and strand work: NEXUS's owner was left "an orphaned Codex worktree with 'tens of gigabytes'".[^43] The machinery causes its own bugs: in bobmatnyc/claude-mpm, "subagent worktrees clobber the primary checkout's .git/hooks/pre-commit".[^44] A shared checkout costs what aura's rule describes: other agents' half-finished work committed under the wrong message.

**When it fails.** When nobody owns cleanup, and when worktrees share a build directory or a machine (next family).

### Ownership partitioned, with one owner for each shared resource

**The idea.** Give parallel lanes files, crates or domains that do not overlap. Anything that cannot be split, such as the build directory, a device or the merge, gets exactly one owner or a lock.

**In real repositories.**
- rue: "Parallelize across disjoint crates, never across the same hot file", plus reserved error-code ranges "after two workers both minted E0436".[^45]
- zudolab/zudo-doc: "The disjoint-file-set invariant holds within every wave (no two same-wave children edit the same file)".[^46]
- OTGW: "one build at a time across all sessions and worktrees", with a machine-wide lock.[^38] HadrienT/quant-modeling runs GPU jobs "one at a time (a host-wide lock)".[^47]

**Over time.** These rules were added after incidents and kept; Avonic's came from "Two agents that shared one [temp folder] overwrote each other's clean clones".[^48]

**What it costs.** Duplication instead of sharing. In Avonic, "Three overlays each copied `BackdropOpacity()`", repaid in later refactor pull requests, and part is still open.[^48] Serialised builds lower throughput.

**When it fails.** When work crosses the seams. graphty is the counter-case: it measured that "79 of 99 pairs of open pull requests that share files merged cleanly", so it checks collisions file by file instead of forbidding overlap.[^25]

### Shared files and counters taken out of parallel changes

**The idea.** A *hot file* is one that every change edits: a status line, roadmap, changelog, claim list or the next sequential number. Under parallel work it becomes the main source of conflicts. People fixed this by changing the shape of the data, not by adding rules: each change writes its own *per-item fragment* (a small file joined into a view by a tool), shared tables are rolled up by one owner, and IDs come from something that cannot collide.

**In real repositories.** Three cases show the whole arc.
- pmatos/jsse kept a test pass count in the README. Pull request #572 measured that "any two concurrent PRs conflict on that line 100% of the time … semantically unresolvable", and that #558 "hit this three times in one sitting". The count was removed on 2026-09-02, the baseline is read from `origin/main`, and decision records were renamed by UTC minute after numbers collided.[^49]
- tsz put claims in a flat section of `ROADMAP.md`. Commit `6bc47943d5` says it "was the single most common cause of merge conflicts in this repo — every parallel PR appended a new line at the same anchor", and replaced it with one claim file per pull request.[^50]
- storytold measured the conflicts across the organisation: 5,385 of 9,915 open pull requests conflicted on 2026-11-06; 1,373 touched `ROADMAP.md` and `docs/gaps.md` was in 911.[^7] storytold/wordcraft removed the rule that told every pull request to update every tracking document, and the share of mainline commits editing `ROADMAP.md` fell from 37.5% to 7.1%.[^51] The organisation decided on progress fragments with a joiner (RFC-0017) and gap items as files (RFC-0044), but neither was implemented in any of 58 clones a month later.[^7]

Other independent owners did the same. spec-kitty/spec-kitty added per-PR changelog fragments after "With four PRs in flight, every merge cost about three wasted CI cycles".[^52] aqm857886159/Nomi keeps only generated files "that remain correct after a textual merge", after two branches each added a plan and git took a count of 31 when the truth was 32.[^53] OTGW added duplicate-ID hooks because "two worktrees that do not see each other's file pick the same next id".[^38]

**Over time.** The data-shape changes were kept where they were implemented. Rules alone did not hold: storytold's rule to merge `main` into a pull request only when asked "did not stop it" in storytold/vectorcraft, at 150 to 170 such merges a day in early December.[^54]

**What it costs.** Fragments need a joiner, and vectorcraft has none.[^54] Union merges keep duplicates: peterjpitcher/the-anchor-management-tools resolved a conflict on its task file by keeping both sides, and 22 sections are still duplicated verbatim three months later.[^55]

**When it fails.** When the shared number must be right on every branch before merge, when contributors keep old habits, and when two clean merges edit the same line: Avonic's #136 and #138 "both set 283 → 284 ... one raise is lost".[^48] Serial work feels none of this pressure; it starts the day a second agent runs.

### Landing serialised and verified, with one integrator

**The idea.** Work is lost at merge time. People merge one change at a time and check that it landed, use merge queues, or give one session the sole right to integrate.

**In real repositories.**
- **legoESM** is the fullest case. On 2026-08-10 a loop merged its queue back to back. Its `CONTRIBUTING.md` records what followed: "Squash merges that land within a few seconds of each other clobber one another … and GitHub still shows those PRs `MERGED`". Seven pull requests were lost and recovered by `8e76f1fc5d` "only because the head branches still existed". The project wrote a protocol: "`gh pr merge` reporting success is not evidence that the change is on `main`"; "Never loop `gh pr merge`"; "Verify both ancestry and content". On 2026-10-26 a second wave hit a different shape: stacked pull requests were merged "into stacked base branches whose own PRs had already merged to main, so none of their content reached main", and eleven `recover/*` pull requests followed.[^5] The protocol was kept; it did not prevent the second, stack-shaped loss.
- Stacks merged into the wrong base elsewhere: voonhous/crforge's #959 merged into its base branch and "never reached main", and was redone as #960.[^56] 2389-research/orrery's #141 had to be re-landed as #143.[^57]
- One integrator: zudo-doc's child agents commit locally only, a pre-push hook blocks them, and one manager merges and runs the heavy gates.[^46] rue's workers return a diff, and a coordinator integrates it.[^45]

**Over time.** Verification and merge queues were kept where adopted (spec-kitty added a queue with its fragments).[^52] graphty adopted the Mergify queue on 2026-10-02 and retired it on 2026-10-18: "The stalls were before the merge queue, not in it".[^58] Its run of landing systems is told in [15](15-tried-and-dropped.md).

**What it costs.** Merge churn: vectorcraft has 5,518 "Merge main into <branch>" commits against 7,250 merged pull requests.[^54] The integrator becomes the bottleneck: zudo-doc's premature merge "pruned the worktree out from under a still-running review".[^59] crforge's evidence reader infers that "the human's attention is spent on ordering merges rather than on content".[^56]

**When it fails.** When stacks are deep, and when the coordinator judges its own checks. A study of one gated workflow found "The weak point was the orchestrator, which runs and judges its own checks".[^60]

### Briefs out, handbacks in, and hand-offs on the item

**The idea.** When a coordinator hands a unit to a worker, the *brief* has required fields (goal, interfaces, what not to touch, where to stop, what to report). The worker returns a structured *handback*. Between sessions, the *hand-off* (what one session leaves for the next) sits on the item the next session opens anyway.

**In real repositories.**
- Nomi runs a hook that refuses an agent brief unless it names the caller and the hand-over point.[^61] rue's worker returns a diff plus a `.meta` file stating "what you VERIFIED BY RUNNING, what you refuted, files touched, test counts".[^45] Avonic's brief lists "What to report back: the PR link, the exact commit, CI's result, the test count …".[^48]
- Hand-offs on the item: HadrienT's tracking issue #217 opens "Where the performance chantier stands, so that a new session can pick it up from here".[^62] graphty keeps per-branch done/left/next notes as a comment on the issue.[^63] erpvarsha-star/forge-os-trial keeps one RESUME STATE block at the top of `PENDING.md` as "the only current one".[^64]

**Over time.** Separate hand-off files were mostly dropped or frozen within weeks. EmpiricaAI/empirica added 60 hand-off files between models in Nov to Dec 2025 and moved them out of the repository.[^65] forge-os-trial's vendor hand-off file is frozen and its earlier summary is marked "SUPERSEDED".[^64] The forms still in use sit on an item or are one block that is overwritten (see also chapter [15](15-tried-and-dropped.md)).

**What it costs.** Writing briefs takes time, and a brief that bans questions moves decisions into a list: Avonic's "Don't ask the maintainer anything … put it under 'For you to decide'" appears in 79 of 209 pull requests.[^48] A single block can still grow, and forge-os had stacked 25 dated blocks before trimming them.[^64]

**When it fails.** When the fact a worker needs belongs to no item. Murmur ended up writing it into the always-loaded instructions, which grows them ([10](10-instructions-keep-growing.md)).[^14] And when the handback goes unchecked: Nomi's one-day ledger returned 29 implementations and accepted 6 on first pass.[^61]

### Concurrency capped, attempts bounded, and routing by kind

**The idea.** Limit how many writers run at once, give each delegated unit a time or attempt budget, detect workers that stop reporting, and pick the model or effort level by the kind of work.

**In real repositories.**
- Caps were small. Nomi keeps implementation sessions to "about 3", because more sessions mean a higher chance that the same thing is patched twice.[^61] Avonic's first swarm of five became "Two or three components at a time, not five".[^48] rue runs at most 4 fix workers; zudo-doc throttled waves to 6.[^45][^46]
- Bounds: Hexalith/Hexalith.EventStore's loop has 3 review cycles, 2 dev attempts, 2M tokens per story and a 180-minute session timeout.[^66] rue: "a worker whose final message is a wait is DEAD ... Three workers died exactly this way".[^45] jsse added a step after a run "ended its turn waiting on it, and never reached the 'Open the PR' step".[^67]
- Routing: squares takes model and effort "from a task table, named in every dispatch".[^31]

**Over time.** Caps fell after experience: Avonic's, and claude-mpm's "prefer **sequential** delegation over large parallel fan-out" after an empty-output defect.[^48][^68] Liveness checks were added after incidents and kept. The routing evidence is thin: Nomi's basis is one day.

**What it costs.** Throughput, and escalations that land on the owner (jsse logged 43 `sym:human-needed`).[^67]

**When it fails.** graphty treats "three jobs" as "an arbitrary limit" and follows free test slots (4 to 6) instead.[^25]

### Intake gated, and bots only behind a narrow scope gate

**The idea.** Stop wasted units before work starts: require an issue or maintainer approval first, cap open pull requests per contributor, and give unattended issue-to-PR bots only small, checkable units.

**In real repositories.**
- Backlog.md made pull requests issue-first after refusing the 161-file one.[^21] kenn-io/msgvault stopped pre-filing roadmap rows as pull requests after 64 of 94 stacked-series pull requests closed unmerged: "A row gets an issue and a PR when it is next and review has room".[^69] kunchenguid/firstmate made every installation default to "user/operator" after users' agents began "raising PRs against my repo".[^70]
- Bots: q2's nightly sweep, with its scope gate, is kept.[^17] exponential-im/exponential's hourly worker ran 3,412 times and produced one pull request.[^71] orrery's issue bot was tried once and failed five times.[^57]

**Over time.** Intake rules were kept and tightened; bots without a scope gate tied to a check went idle. Chapter [17](17-alone-or-in-a-team.md) has the outside-contributor side.

**What it costs.** Contributor friction, and maintainer time rebuilding outside work.

**When it fails.** Intake gates have nothing to gate in solo projects; bots fail on large or vague issues.

## Where the evidence disagrees or is thin

- **Worktrees or one shared checkout.** Most repositories that run parallel writers give each one a worktree, several after a collision (Smana, OTGW, rue, q2, singlepagestartup and others). The Dicklesworthstone repositories, one owner, banned worktrees instead (asupersync on 2026-04-20; frankensqlite and mcp_agent_mail_rust on 2026-12-03), and Project-NEXUS banned them and relaxed the ban seven weeks later. Inferred: both choices fail the same way, through work that never reaches the shared branch. Worktrees hide it in directories; a shared checkout exposes it to other agents' commits.
- **Disjoint files or collision checks; merge queues or not.** graphty checks per file where others forbid overlap, and dropped the merge queue spec-kitty adopted (both above).
- **Stacks or combined pull requests.** Stacks caused lost or wrong-base merges in legoESM, crforge and orrery. HadrienT closed a seven-PR stack "in favour of" one combined pull request.[^47]
- **How big a pull request may be.** gastownhall/beads will not review a 13K-line diff; elie222/rakazo says "A large PR is fine; bundling unrelated features is not". A verified study of agentic pull requests lists "PR size" among the reasons for rejection, without a threshold.[^72]
- **Fixed caps or measured capacity.** Most fix a small number; graphty follows free slots; the Dicklesworthstone repositories run "potentially dozen" agents in one tree.[^39]
- **Are tiny units good?** Methods push toward small units. The Ralph loop playbook says "Tight tasks + 1 task per loop = _100% smart zone context utilization_", and gotalab/cc-sdd (a packaging of Kiro-style specs) wants each sub-task done "usually within 1-3 hours" and answers overhead with "your specs are probably too big. Break them smaller."[^73] Four repositories record the cost of splitting too finely. slug opened 1,063 packets in August 2026, and 1,022 of that month's 1,509 commits (67%) changed only documents and instructions.[^2] In graphty, 70 of 73 jobs on 2026-11-15 were single issues, and nine of them "changed the same records and collided in CI".[^25] AntaresAndBharani/crosstrainingapp cut work into subtasks of "under two hours, one pull request" and let review file follow-ups automatically. Between 2026-08-23 and 2026-08-27 it made 149 commits, none of which touched `app/src/main`, while `scripts/` grew from 17,766 to 311,760 bytes.[^74] In Hexalith, a small unit's ceremony outweighed it: the project's own proposal says Story 2.18's product fix was "~80 lines of C#" and its completion tooling "totaled ~700+ lines".[^75] Two tools removed splitting machinery outright. Fusion removed automatic task splitting on 2026-08-20 (`eb3eeb887`, FN-074, "remove task splitting and parent deletion"); the commit says what was removed, not why.[^76] buildermethods/agent-os (Agent OS) v3 retired its task groups and `orchestrate-tasks` command: "Implementation/orchestration phases retired—frontier models handle this well on their own now".[^77] That is the method author's statement, and the evidence holds no measurement behind it. The opposite failure often followed in the same repositories: slug later ran one packet for a month, and crosstrainingapp's average commit grew from 142 changed lines in August to 3,714 in December after its pipeline was dropped.[^2][^74] The evidence is thin on the central question. No repository compared outcomes at two unit sizes on the same kind of work, and graphty's rubric, the only one that adjusts size from counted outcomes, has baselines the evidence reader did not recompute.[^25]
- **Fresh context per task, or one long session?** The Ralph loop's playbook (ghuntley/how-to-ralph-wiggum) makes each iteration "one fresh context window = one task from IMPLEMENTATION_PLAN.md = one commit". Its packagings moved away from that. The official `ralph-loop` plugin runs the loop "inside your current session" through a Stop hook, which blocks the session from exiting and feeds the same prompt back. frankbria/ralph-claude-code now rotates context inside long sessions, "only at clean turn boundaries" (2026-12-04).[^78] obra/superpowers went one way and then partly back. v5.0.0 (2026-03-09) made subagent-driven development, a fresh implementer subagent for each task, "mandatory on capable harnesses". v6.4.1 (2026-09-18) rebuilt inline execution, where one session implements every task, because the old inline skill "measured the same as running with no plugin at all". Both executors are offered again.[^79] That measurement is from the maintainers' own evals, which the evidence reader did not read. The evidence holds no repository that compared the two shapes on its own work.
- **Should a worker ask the owner, or decide and record?** Avonic batches questions into "For you to decide"; in Escherbridge/fractalengine "Finished W0 sat uncommitted + main red ~8 h behind a blocking question".[^80] Chapter [06](06-decisions-do-not-stick.md) owns this disagreement. Asking grows the owner's queue, and deciding multiplies unmarked agent defaults (I10 against I8 in [01](01-underlying-ideas.md)).
- **Thin.** Almost no repository measured outcomes before and after a size rule or claim expiry. Concurrency numbers come from experience, not measurement. No verified study measures task sizing or parallel-agent coordination directly. Much of the outside-contributor evidence is one organisation (storytold), and three of the heaviest parallel repositories share one owner.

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
[^2]: ZeromatterOSS/slug, packet counts from `git log -G'^Packet: '` over the canonical plan and manifest (2026-08: 1,063); docs-only share for Aug 2026, 1,022 of 1,509 commits; `09be5c36d` (2026-09-14); WP-7-425 from 2026-11-07 to 2026-12-09, manifest at 622 lines before compaction `cec8f300c`; see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md).
[^3]: anthropics/claudes-c-compiler, lock files under `current_tasks/`; 76 subjects such as `4566b5fc` "RISC-V CSR immediate encoding already fixed in bb04cda6"; duplicate lock `befaa9c1`; stale-lock sweeps `002201a4`, `64e99bd8` ("Remove 10 stale current_tasks lock files that were over 2 hours old"); 23 cleanup commits; 47 lock paths created more than once; see [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md).
[^4]: tsz-org/tsz, https://github.com/tsz-org/tsz/issues/15994 and https://github.com/tsz-org/tsz/issues/15995 (created 17 seconds apart; "Aster … and ClaudeT … BOTH claimed #15913"); body of https://github.com/tsz-org/tsz/issues/17314, rule 8 ("Confirmed twice on 2026-08-13: #17310 landed ~20 min after its claim was declared abandoned"); see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^5]: climate-federation/legoESM, `CONTRIBUTING.md` lines 142–160 at HEAD `785d4851f0` ("Merging: one at a time, and verify it landed"); recovery `8e76f1fc5d` (#1557); the 2026-10-26 wave, body of https://github.com/climate-federation/legoESM/pull/2222 and `recover/*` PRs #2210–#2250; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md). The quotes were also checked in the clone.
[^6]: graphty-org/graphty-monorepo, `design/decisions/2026-10-18-golden-local-adopted.md` ("A census found 574 product commits on 70 branches that never reached master, 139 of them fixes to code still on master; 203 of 237 unlanded items had no pull request at all"), HEAD `5b94799509190adac408d83f2e042de873bc60f9`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^7]: storytold/craft-contrib, `rfcs/0017-progress-doc-fragments.md` at `1eaa257`, lines 17-20, and RFC-0044 lines 11-14; non-implementation: no `progress.d`/`gaps.d` paths in any branch of 58 clones (`git log --all -- 'docs/progress.d/*' 'docs/gaps.d/*'`); see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md) and [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^8]: storytold/craft-contrib, `rfcs/0003-claiming-issues.md` lines 16-18 ("storytold/photocraft#3561 counted 172 issues with fixing PRs from two or more authors, and 148 of those PRs closed unmerged"); see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^9]: Smana/cloud-native-ref, `gcp-support-design.md` line 215 ("Grew from 7 planned tasks to 14 during execution"); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^10]: quarto-dev/q2, https://github.com/quarto-dev/q2/pull/1486 (+143,852/−2,020, 1,713 files, written by three lane agents) and squash commit `5837e62d`; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^11]: MrLesk/Backlog.md, commit-size measurement over first-parent commits (median 934 lines in 2026-12, maximum 52,337) and the evidence reader's statement that the 2.0 push "breaks every sizing rule above", HEAD `b52fc8b4`; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^12]: bulletbiter99/air-action-sports, `CONTRIBUTING.md` ("≤10 files", "Hard rule"); #379, `git diff --stat 23f841f^1 23f841f` (52 files); monthly counts from `git log --first-parent main`; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^13]: rue-language/rue, `.claude/skills/integrate-worker/SKILL.md` at HEAD `c07cbdf7480ab230f7a8c57fbb70bcf9e41e527e` ("Check open PRs for each target issue ID before dispatching, not just Linear status. Linear tells you what is Done; it does not tell you what is in flight"); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^14]: TeFuirnever/Murmur, `tasks/lessons.md` entry of 2026-10-06 ("≥10 个实施者各烧掉一整轮修复'从零发现'同一事实链"; rule ⑤ "开 PR 前先 `gh pr list --head <branch>` 查已有 PR"); duplicate PRs #436/#440 and #457/#458; the fact moved into AGENTS.md in `986dcd9`. The count of ten is the author's, partly backed by the duplicate PRs; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^15]: Dicklesworthstone/frankensqlite, tracker counts at HEAD `4e60330dd355a4a04aaaebb9f7b165acc9e37be5` (258 in_progress, 83 with no assignee); `14e90e7ad` (2026-11-27, "Two beads-push runs raced in one worktree … The push script now holds an exclusive lock"); 2,508 `docs(beads)`/`chore(beads)` subjects, 20% of history; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^16]: tsz-org/tsz, P9 section of the evidence file: nine schemes from director/EM/worker (https://github.com/tsz-org/tsz/pull/58) to the hourly claim board (#15994); 951 claim files deleted in `6e5d1d2d8b`; 3,600+ board comments; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^17]: quarto-dev/q2, `.claude/skills/autonomously-fix-small-issue/SKILL.md` at `d7626915`; nightly sweep since 2026-11-24; 60 `autofix` PRs, 56 merged, 2 closed unmerged, 2 needs-human (GitHub search 2026-12-09); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^18]: Smana/cloud-native-ref, factory classes with `modified_lines < 21` and no added or deleted files; `factory/split-proposed` (#2672); duplicate factory PRs #2697, #2698, #2700; HEAD `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^19]: abdelrahmannasr/yadflow, `cli/commit.mjs` line 100 at HEAD `5b8886c7`; https://github.com/abdelrahmannasr/yadflow/pull/763 ("with the owner's yes (`yad commit --force`)"; 5 PRs #763, #764, #768, #769, #770 for one feature); see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md).
[^20]: gastownhall/beads, `CONTRIBUTING_PR_GUIDELINES.md` lines 19-23 at `b9fabb298`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^21]: MrLesk/Backlog.md, https://github.com/MrLesk/Backlog.md/pull/669 (161 files, +21k); `eeb77bb3` (2026-07-01, issue-first); `7be17167` (2026-11-22, "Maintainer approval" section); see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^22]: rue-language/rue, `website/content/blog/week-two-and-beyond.md` (a model-written summary; its front-matter prompt says "we had some features that were just too large"); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^23]: quarto-dev/q2, TeX worker protocol at `d7626915` ("At the first compaction alert at any point, stop working, commit what is done … print the handoff as `PARTIAL` and stop"); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^24]: williamblair333/Uncle-J-s-Refinery, `handoff.d/2026-12-08-context-pct.md` at HEAD `40d52e41011184edf9464b82742a376f230e9128`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^25]: graphty-org/graphty-monorepo, `design/ci/issue-grouping.md` §4 and §9 and `.claude/skills/issue-round/SKILL.md` §1, at HEAD `5b94799509190adac408d83f2e042de873bc60f9`; the evidence reader notes the claimed baselines were not recomputed; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^26]: ghuntley/cursed, `PROMPT.md` history: "200 things" at `87b299d` (2025-08-22), a single goal at `4a050e9` (2025-09-04); inflated claims at `021c3f7`; see [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md).
[^27]: jeffreyp/goread2, item gr-87j ("All subsequent CI/CD issues are blocked on this one — nothing else in the epic will appear as ready until this is closed") in `issues.jsonl@ed05c73`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^28]: wdcossey/Avonic, `78919751` (47 plan issues, 2026-11-05); `docs/PROCESS.md` lines 16-17; all 47 closed between 11-05 and 11-22; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^29]: hatter6822/seLe4n, CLAUDE.md ("Phase number is execution order …"); SX plan from 11 rows at `e04792161` (2026-11-12) to 82 rows at HEAD, "renumbered" 26 times; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^30]: quarto-dev/q2, braid migration plan `claude-notes/plans/2026-06-08-braid-migration.md` at `bfab083a` ("ready/blocked parity"; bd → br in `d0b8229c`, br → braid in `bfab083a`); see [evidence/methods/beads.md](../evidence/methods/beads.md) and [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^31]: jlevy/squares, `operating-rules.md` OR-2, OR-4, OR-19; 356 `in_progress` beads; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^32]: storytold/craft-contrib, `standards/claims.md` line 21 and RFC-0003, at `1eaa257`; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^33]: gastownhall/beads, `PR_MAINTAINER_GUIDELINES.md` lines 54-60 (on https://github.com/gastownhall/beads/pull/4376 and https://github.com/gastownhall/beads/pull/4939); `scripts/pr-preflight.sh`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^34]: quarto-dev/q2, 182 strands `in_progress` at 2026-12-09, 112 untouched for more than 30 days (jq over `.braid/snapshot.jsonl`), after the audit in `520c4ff0` cut them to 3; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^35]: Runfusion/Fusion, `scripts/check-file-claimed.mjs` added 2026-07-31, removed in `1e7f510ee` (2026-08-02, "FN-8728 parked on unrelated PR #2398"); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^36]: smsharma/clax, CLAUDE.md lines 257-287; no `@agent` claim in `git log -p -- CHANGELOG.md PROGRESS.md`; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^37]: Smana/cloud-native-ref, AGENTS.md lines 39-46; `cf8ed6a9b`; incident #1765/#1766, revert `7502c975b`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^38]: rvdbreemen/OTGW-firmware, TASK-1488 `09f8c017` (machine-wide build lock); `78571bc2` and `.githooks/README.md` (duplicate-ID checks after 29 task IDs existed twice); HEAD `56548a58`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^39]: Dicklesworthstone/beads_viewer, AGENTS.md lines 888-904; Dicklesworthstone/frankensqlite, AGENTS.md lines 1000-1016; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md) and [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^40]: youngbryan97/aura, AGENTS.md at HEAD; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^41]: singlepagestartup/singlepagestartup, compaction hand-off L48 ("the main checkout is shared with a live Codex session … Never work in the main checkout"); identical commits on two branches 12 minutes apart (`d170721056`/`72414f7c20`); see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^42]: Dicklesworthstone/asupersync, `572406e18` (2026-04-20, after 21 local branches, 56 remote branches and 53 worktrees); Dicklesworthstone/frankensqlite, `61085eb83` (2026-12-03) and AGENTS.md lines 71-76; Dicklesworthstone/mcp_agent_mail_rust, `d80f98d5` (2026-12-03); see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md), [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md) and [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^43]: jasperfordesq-ai/Project-NEXUS, AGENTS.md lines 578–596 (2026-08-10 ban) and `0981855dc` (2026-09-27, lines 40–45); AGENTS.md lines 583–588 (orphaned worktree); HEAD `7c62a34dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^44]: bobmatnyc/claude-mpm, https://github.com/bobmatnyc/claude-mpm/issues/948 and #929; see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^45]: rue-language/rue, `.claude/workflows/rue-fix-cycle.js` (max 4 workers, disjoint crates, reserved error-code ranges, diff plus `.meta`); blog of 2026-06-11 ("we learned that one after two workers both minted E0436"); `9e89ccb97` ("a worker whose final message is a wait is DEAD"); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^46]: zudolab/zudo-doc, https://github.com/zudolab/zudo-doc/issues/3086 (disjoint-file-set invariant, "throttled to 6 concurrent children"); CLAUDE.md lines 67-97 and `scripts/hooks/pre-push`, HEAD `6cf0254fb1ab66de4856de6656e365fa1a83861d`; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^47]: HadrienT/quant-modeling, hpc-finance skill ("go one at a time (a host-wide lock)"); https://github.com/HadrienT/quant-modeling/pull/476 ("The seven PRs are closed in favour of this one"); see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^48]: wdcossey/Avonic, ADR 0002; `docs/infra/swarm-brief.md` lines 33-47, 50, 84-85 and 190-193, at HEAD `ce85e1b2`; 79 of 209 PR bodies with "For you to decide"; refactor PRs #149-#154, #273, #279, open #242, #266; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^49]: pmatos/jsse, https://github.com/pmatos/jsse/pull/572; baseline from `origin/main` since `063d7ea2`; ADR names in `docs/adr/README.md`; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^50]: tsz-org/tsz, `6bc47943d5` (2026-04-26) commit body; the claim files were themselves deleted on 2026-05-14 in `6e5d1d2d8b`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^51]: storytold/wordcraft, `49171f117` (2026-11-20); rule at AGENTS.md `eb3186091` line 65; 635 of 1,693 first-parent commits before, 60 of 840 after; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^52]: spec-kitty/spec-kitty, ADR 2026-11-01-1; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^53]: aqm857886159/Nomi, `build-delivery-ledger.mjs` header at `af44312` and `docs/fixes/2026-09-02-unmergeable-generated-artifact.root-cause.json`; ledger taken out of git in `dfe2540f2`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^54]: storytold/vectorcraft, rule 37 (2026-11-20); merge counts from `git log --merges` (5,518 "Merge main into <branch>" against 7,250 PR merges); `docs/progress/` with no joiner; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^55]: peterjpitcher/the-anchor-management-tools, `2f65142ab` (2026-09-13, `tasks/todo.md` 467 → 873 lines); see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^56]: voonhous/crforge, https://github.com/voonhous/crforge/pull/959 and https://github.com/voonhous/crforge/pull/960; the remark on attention is marked Inferred in the evidence file; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^57]: 2389-research/orrery, #141 re-landed as #143; `jiffy:run` bot on https://github.com/2389-research/orrery/issues/112 ("Tried once, failed 5 times"); see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^58]: graphty-org/graphty-monorepo, `.mergify.yml` added in `66dbb15405` (2026-10-02); retired by `design/decisions/2026-10-18-golden-local-adopted.md`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^59]: zudolab/zudo-doc, skill `l-lessons-wt-teams-orchestration` ("6 of 7 children this run ended their turn parked"; premature merge "pruned the worktree out from under a still-running review"); see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^60]: "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094 (the authors' own projects); see [evidence/literature.md](../evidence/literature.md).
[^61]: aqm857886159/Nomi, `dispatch-brief-gate.sh` (`a5a22248c`, `20a869d0d`); CLAUDE.md at `cb4076b2e` ("同时进行的实现会话控制在 3 个左右——会话越多，同一件事被各自补一份的概率越高"); `docs/engineering/codex/delivery-ledger.jsonl` (68 lines, all 2026-10-08); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^62]: HadrienT/quant-modeling, https://github.com/HadrienT/quant-modeling/issues/217; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^63]: graphty-org/graphty-monorepo, `tools/branch-note.mjs` (comment `<!-- branch-note -->` on the issue); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^64]: erpvarsha-star/forge-os-trial, `CLAUDE.md` line 19; `30f3c34`; `HANDOFF_KIMI_29Oct2026.md` (frozen) and `HANDOFF_SUMMARY.md` (marked "SUPERSEDED" in `100e8b6`); the 25 earlier dated blocks now under `ARCHIVE.md` lines 4917–7763; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^65]: EmpiricaAI/empirica, `bdf08158c` (2025-12-06) and `6f6809fa2` (2025-12-10); see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^66]: Hexalith/Hexalith.EventStore, `.bmad-loop/policy.toml` at `9fd66c6a`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^67]: pmatos/jsse, https://github.com/pmatos/jsse/pull/627; 43 `sym:human-needed` comments tallied by reason; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^68]: bobmatnyc/claude-mpm, PM_INSTRUCTIONS.md line 151 ("Empty Output Defect (#573)… prefer **sequential** delegation over large parallel fan-out"); see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^69]: kenn-io/msgvault, https://github.com/kenn-io/msgvault/issues/2553 (2026-12-07); 94 stacked-series PRs, 64 closed unmerged; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^70]: kunchenguid/firstmate, https://github.com/kunchenguid/firstmate/pull/7172 (`7df545bf`, 2026-10-13); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^71]: exponential-im/exponential, `.github/workflows/ai-bug-fixer.yml` (3412 runs, one PR, #435); see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^72]: "On the Use of Agentic Coding: An Empirical Study of Pull Requests on GitHub", arXiv 2509.14745; rakazo's rule is from its pre-cut AGENTS.md line 53, see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md); see also [evidence/literature.md](../evidence/literature.md).
[^73]: Ralph loop, ghuntley/how-to-ralph-wiggum README l.132 at HEAD `88d488a`; see [evidence/methods/ralph-loop.md](../evidence/methods/ralph-loop.md). Kiro-style specs, gotalab/cc-sdd `rules/tasks-generation.md` line 125 and `docs/guides/why-cc-sdd.md`@e2a0c67 line 70; see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md). The quotes were also checked in the clones.
[^74]: AntaresAndBharani/crosstrainingapp, `.github/ISSUE_TEMPLATE/subtask.yml` line 9 ("One subtask = one deliverable, under two hours, one pull request"); 149 commits from 2026-08-23 to 2026-08-27, none touching `app/src/main` (`git log --since=2026-08-23 --until=2026-08-28 -- app/src/main`), `scripts/` from 17,766 to 311,760 bytes; average changed lines per first-parent commit Aug 142, Dec 3,714; in-repo pipeline deleted in `c57feac` (2026-09-03); HEAD `56c47656c4eda5194f6f914d3784fd52ce2f1a25`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^75]: Hexalith/Hexalith.EventStore, `sprint-change-proposal-2026-11-29.md`@9fd66c6a §1; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md). The quotes were also checked in the clone.
[^76]: Runfusion/Fusion, `eb3eeb887` FN-074, 2026-08-20, "remove task splitting and parent deletion"; the commit body lists the removed behaviour and gives no reason (checked in the clone); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^77]: Agent OS, https://github.com/buildermethods/agent-os, `CHANGELOG.md@e892e61` line 41; v2 task groups and `orchestrate-tasks` in `CHANGELOG.md@e892e61` lines 141-154; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^78]: Ralph loop, ghuntley/how-to-ralph-wiggum README.md@88d488a l.337 (a fork of ClaytonFarr/ralph-playbook); official plugin `plugins/ralph-loop/README.md@97d48671` in https://github.com/anthropics/claude-plugins-official; frankbria/ralph-claude-code `b210d02` (2026-12-04, "rotate only at clean turn boundaries; the handoff records git status"); see [evidence/methods/ralph-loop.md](../evidence/methods/ralph-loop.md). The quotes were also checked in the clones.
[^79]: obra/superpowers, RELEASE-NOTES.md@22f0b463, v5.0.0 (2026-03-09, "Subagent-driven development mandatory on capable harnesses") and v6.4.1 (2026-09-18, `executing-plans` "was a 64-line stub that measured the same as running with no plugin at all"); see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^80]: Escherbridge/fractalengine, AC-5 in the accountability log, HEAD `7122f1e`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
