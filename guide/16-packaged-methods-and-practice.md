# Packaged methods and what repositories actually do

This chapter sets 23 packaged methods beside what the studied repositories did with them and without them. A packaged method is a published set of templates, commands, skills or conventions that someone installs or copies into a repository. Nothing here recommends one. Each appears as an example of an idea, with what it cost, what was still in use after months, and which projects and people it suited.

What to do about it, rather than what happened: [playbook 16](../playbook/16-packaged-methods-and-practice.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- Most adopters used a method hard for days to a few months, then stopped touching its files. What was written once lasted; what needed upkeep went stale. [What this chapter covers](#what-this-chapter-covers)
- In spec kits, the opening intent, the feature folder while hot and the project-level file lasted; status and archiving did not. [Spec-driven kits](#spec-driven-kits)
- Kit authors disagree whether the agent now absorbs the method: Agent OS v3 deleted its agents and workflows; Spec Kit kept adding steps. [Spec-driven kits](#spec-driven-kits)
- In process packs, one file per story or plan survived; hand-kept status did not. Compound Engineering and GSD later derived status from git or disk; BMAD v7 kept it in each story's plan file. Four authors scaled ceremony to the change. [Process packs and loops](#process-packs-and-loops)
- Beads ids and dependency edges mostly outlived the tool. Most independent adopters left. By inference, Beads lasted longest with its authors and one owner who closes issues personally. [Beads in and out of its authors' hands](#beads-in-and-out-of-its-authors-hands)
- 286 of 351 cloned repositories have an instruction file. Decision records backed by gates survived in one repository. Of the long-lived memory-bank adopters, two reshaped the bank, two let it rot, three deleted it and one kept it. [Memory banks, decision records, instruction conventions and intent documents](#memory-banks-decision-records-instruction-conventions-and-intent-documents)
- Repositories built their own status tied to the merge, dated owner rulings and mechanical checks. CCPM's validator passed everything until 2026-11-04. [How the methods compare with practices built without them](#how-the-methods-compare-with-practices-built-without-them)
- No adopter and no study shows a method reducing regressions, drift or rework. Samples are small and lean toward drops. [Where the evidence is thin](#where-the-evidence-is-thin)

## What this chapter covers

The problem chapters use methods as one example among several. This chapter looks across them, family by family.

Three patterns run through all four families:

- **Burst adoption.** Most adopters used a method hard for days to a few months, then stopped touching its files while the repository carried on: Conductor (10 of 14 adopters), Spec Workflow MCP (7 of 9; the other two projects ended or lapsed), ai-dev-tasks (9 of 11), GSD (8 of 10 stopped its phase work; 5 stopped touching `.planning` altogether), CCPM (10 of 13).[^1]
- **Written once survives; kept up decays.** Intent written at the start, the per-change folder while the change is hot, project-level context files, and issue ids with dependency edges last. Status fields, ticked boxes, archive and sync steps, and roadmaps go stale.
- **The authors removed the same parts.** Method authors later removed the parts adopters had stopped using, and several converged on two moves: derive status from something that changes anyway, and scale ceremony to the size of the change.

## Spec-driven kits

Spec Kit, OpenSpec, Kiro-style specs (as packaged by cc-sdd), Spec Workflow MCP, Agent OS and Conductor.

**What they prescribe and aim at.** A specification before code: a spec, a plan and a task checklist per feature, usually in one folder, plus a project-level "constitution", "steering" or "product" file read by every command. Some add approval gates. The target is the product drifting from intent ([chapter 05](05-product-drifts-from-intent.md)).

**What survives.** Intent written at the start, and the feature folder while the feature is built. In monicahq/monica, Spec Kit is in heavy use: 229 feature folders, and 227 of the 543 commits since the first one (2026-08-22) touch them. The project-level file lasts longest: monica's constitution moved from 1.0.0 to 2.20.0, and meshtastic/Meshtastic-Android amended its constitution "to describe the CI that exists".[^2] memospot/memospot edits the owning OpenSpec spec in the same commit as a fix; 10 of its 27 code commits since adopting it also touched `openspec/`.[^3]

**What decays.**

- *Status.* Monica's spec status reads "Draft" in 126 specs. A Meshtastic spec says "Not Started" with 186 of 186 tasks done. In frank-fs/frank a merged feature shows 75 open tasks and 0 done.[^4] Conductor's `metadata.json` says "new" in 47 of 57 files read.[^5]
- *Specs after shipping.* In tomation, 29 of 42 Kiro-style specs were first and last touched on the same day.[^6] The study "Spec-Driven Development as Prescribed and as Practiced" found that "81.5% of spec files have a single recorded commit". Its authors note that "commit counts understate revision" (renames and OpenSpec's archive moves are not followed), so this is an upper bound.[^7]
- *Archiving.* styler-ai/ProjectAtlas has 103 OpenSpec change folders; one was ever archived.[^3]
- *Built-in checks.* Spec Kit's `converge`, which checks code against the spec, appears as a real phase in 3 of 354 adopter `tasks.md` files.[^8]

**What adopters add or replace.** Monica capped specs at 120 lines on 2026-09-01; about a quarter of the specs written since exceed it (53 of the 214 that did not exist at the cap commit).[^8] frank uninstalled Spec Kit for Superpowers.[^4] snicmakino/kolt replaced Kiro specs with an issue-driven flow: "an issue is the unit of work" (its issue), and "Design decisions go in an ADR" (its new `CLAUDE.md`).[^6] dfrojas/yubarta dropped OpenSpec; its author wrote that synchronizing the documents "eventually cost more than the persisten[t] context they provided".[^9]

**What the authors changed.** Spec Kit removed its plan's progress-tracking block, made constitution propagation opt-in, and keeps no feature specs in its own repository. cc-sdd removed its `progress` field.[^10] Agent OS v3.0.0 deleted its agents and workflows, saying "frontier models handle this well on their own now", and an earlier release dropped `decisions.md`: "In practice, this was rarely used and didn't help future development".[^11] OpenSpec reconciled its own drifted specs in bulk and put spec merging "in maintenance mode".[^12]

**Living or historical specs.** OpenSpec says specs "are the source of truth"; cc-sdd says "Code remains the source of truth".[^13] Of the adopters read, two kept editing living specs as the code changed: memospot, in the same commit as a fix, and apache/magpie, through a loop that back-fills them (below). Two more have the rule written down but little history: sitkoru/Sitko.Core requires the canonical spec to be updated before merge (about six weeks of use), and l3tnun/EPGStation says to update the spec "in the same change unit" (17 days of history).[^13] No evidence reader checked these specs against the code. Historical specs cost less, provided nobody reads them as current. Neither stance was shown to give better results.

**Whether the agent absorbs the method.** The kit authors disagree. Agent OS v3 says the tools now do the scaffolding: "Task breakdown — Tools like Claude Code automatically create and track todo lists" and "Implementation orchestration — Frontier models manage task delegation on their own".[^14] Spec Kit went the other way: it kept adding steps (`converge`, `bug`, `assess`, checklists), and its catalogue listed 212 community extensions at v1.4.9 on 2026-12-08.[^15] The adopters back Agent OS only in part. simonbrundin/begbot, szerintedmi/kinetic-mirror-matrix-esp32 and lraulin/planner wrote v3 spec folders, but Discussion #325 reports plan mode skipping the step that saves the spec, the tool's todo lists are per session and never committed, and the adopters that track status (planner, kinetic) do it by hand.[^14]

**Heavier or lighter kit.** OpenSpec's README calls Spec Kit "Thorough but heavyweight. Rigid phase gates, lots of Markdown".[^16] nick-boey/Homespun installed Spec Kit on 2026-04-14 and converted its specs to OpenSpec changes about 22 hours later.[^17] Two adopters later left OpenSpec itself: yubarta (above), and lcmonteiro/chatinho, which needed a whole change only to realign a spec with code and after seven weeks replaced OpenSpec with a home-grown kit; its removal commit gives no reason beyond "specworks is the one spec system".[^16] Spec Kit's own answer to the cost complaint, a bundled `lean` preset (116 lines for 5 commands against 1,144 in core), was not seen installed in its adopters.[^15] With samples this small, the evidence does not show whether a lighter kit lasts longer.

**Cost.** Several files per feature, a review at each gate ("that review is not free", cc-sdd's docs), and a second description of behaviour to keep true. Small changes pay the full price: begbot wrote 24 spec folders in six days, one for a "loading-spinner", and a cc-sdd maintainer agreed that "a full new spec is too heavy for most bug fixes".[^18] One team in the study above reported spec-driven runs "typically consume two to three times as many tokens".[^7]

**Suits and does not suit.** An inference from the adopters: the kits suited one person building one feature at a time who approves intent first and treats each spec as a dated record or edits it with the code. They did not suit bug-fix-heavy work, many parallel changes, or anyone expecting a spec's status to say what was done.

## Process packs and loops

BMAD, GSD, Superpowers, Compound Engineering, ai-dev-tasks, Research-Plan-Implement (RPI) and Ralph.

**What they prescribe and aim at.** A fixed sequence of stages (brainstorm, requirements, plan, implement, review), each producing a document an agent writes and a human approves. Ralph runs an agent in a loop over a plan, one task per iteration. The targets are losing the thread ([chapter 04](04-losing-the-thread.md)), badly sized work ([chapter 12](12-work-badly-sized-or-handed-out.md)) and unreviewed output.

**What survives.** One file per story or plan with acceptance criteria. BMAD's per-epic retrospectives and project-context file lasted where one owner ran many sessions a week.[^19] LexCraft-IT/lexcraft-core runs Superpowers as "rounds: an interview about real use, a spec…, a plan…, then task by task with a review after each".[^20] From Ralph, the per-task pass flag survived: mifunedev/agro deleted the runner but kept `prd.json` as a "four-file task contract".[^21] In Runfusion/Fusion, later plans cite earlier Compound Engineering learnings (104 of 106 citation pairs), though only 33 of 135 learnings are cited.[^22]

**What decays.**

- *Hand-kept status.* GSD's `STATE.md` is meant to stay under 100 lines; in TableTop-Beamer it reached 1,769, with `completed_plans: 182` against `total_plans: 94`.[^23] In treycausey/flowstate all 77 ai-dev-tasks boxes were unticked for a shipped app, so "an agent reading the checklist would conclude nothing was built".[^24] Superpowers plans fared the same: in 9 of 11 adopters checked, between 0% and 6.9% of plan checkboxes were ticked, and the two exceptions (31% and 52%) were ticked by hand.[^25] [Chapter 02](02-cannot-tell-what-is-done.md) covers checkbox decay.
- *Deferred-work ledgers.* BMAD's `deferred-work.md` reached 4,703 lines in Trading-ntrader and 7,248 in Hexalith.[^19]

**What adopters add or replace.** RPI keeps `thoughts/` out of the code repository with a pre-commit hook; adopters committed about 3.8k plan files anyway.[^26] apache/magpie, the longest-lived Ralph adopter, runs an `update` beat that back-fills its specs from the code, and added a staleness check after "nine 'Known gaps' bullets across eight specs described capabilities that had already shipped"; its loop "Never pushes, never opens a PR". Upstream Ralph calls the plan "disposable".[^27] allaydesai/Trading-ntrader replaced BMAD with Superpowers and OpenSpec.[^28]

**What the authors changed.**

- *Derive status.* Compound Engineering: "Progress is derived, not stored. Git is the single source of truth for 'what's done.'" GSD replaced "hand-maintained prose that drifts from ground truth" with status read from disk. BMAD v7 went the other way: status stays in each story's plan file, and only a human, or an orchestrator told to, writes `done`.[^29]
- *Scale ceremony.* BMAD v6.12.0: "Build decides how much ceremony a change needs after investigating it, not before". Superpowers v6.3.0: "Ceremony now scales to the task". GSD 1.7.0 added Quick Mode. RPI's author later wrote "~40% of tasks get oneshot".[^30]
- *Remove queues and old artefacts.* Compound Engineering removed file todos as "a write-mostly queue". ai-dev-tasks removed its per-sub-task approval. Superpowers deleted the 17 plans under its own `docs/superpowers/plans/`, in which 6 of 630 boxes were ticked; four older plans in `docs/plans/` remain. GSD's maintainers stopped tracking their own `.planning/`.[^31] RPI's author also reversed on what the human reads: the first essay (2025-08-29) said "I can't read 2000 lines of golang daily. But I can read 200 lines of a well-written implementation plan", and one added on 2026-07-23 ends with "4. Read the dang code".[^32] [Chapter 13](13-cannot-read-everything.md) sets this beside other owners' choices.

**Cost.** A BMAD user reported agents using "67%+ of Claude's 200K context window during activation"; the method text grew from 67,446 to 265,360 words.[^28] A Compound Engineering maintainer wrote that "every plan gets 3-5 doc reviewers no matter how small the change is".[^33] "For 5-15 minute fixes, this is disproportionate overhead" (BMAD); one Superpowers run "consumes full 5h token budget in a single run". The authors disagree on whether review rounds repay their cost. Superpowers v5.0.6 removed its reviewer loops, saying "Regression testing across 5 versions with 5 trials each showed identical quality scores"; Compound Engineering kept its reviewers. Neither side's tests were read for this guide.[^34]

**An adopter that kept a pack.** Hexalith/Hexalith.EventStore has used BMAD since 2026-02-11; 2,106 of 3,936 commits touch `_bmad-output`. On 2026-06-02 a commit titled "Remove BMAD" deleted 917,873 lines, and BMAD 6.8.0 was reinstalled the same day. The repository moved to v7 on 2026-12-04.[^35] [Chapter 17](17-alone-or-in-a-team.md) covers its gates.

**Suits and does not suit.** An inference: the packs suited one owner running many sessions a week on new features, willing to pay tokens and reading time for a fixed sequence. Ralph suited work that tests can judge. The packs did not suit small fixes until each added a fast path, nor anyone wanting documents to say what was done. On an existing codebase the upfront chain was skipped: redhat-cop/vault-config-operator, a project from 2021, went straight to `epics.md` and kept the rest of BMAD in use.[^19]

## Agent task trackers

Beads, Backlog.md, Taskmaster, CCPM and tasks-axi.

**What they prescribe and aim at.** A task store in or beside the repository, with ids, dependencies and a "ready" query, written by agents through a command-line tool or MCP server, and taught to the agent by a block pasted into the instruction file. The targets are "I cannot tell what is done" ([chapter 02](02-cannot-tell-what-is-done.md)) and deferred work vanishing ([chapter 03](03-deferred-things-vanish.md)).

### Beads in and out of its authors' hands

Beads promised that agents "will automatically file issues for newly-discovered work as they go. No more lost work, ever." Its evidence reader concluded that it "moves the problem from 'vanish' to 'accumulate'".[^36]

Work was also lost inside the tracker itself. In steveyegge/efrit, the Beads author's own repository, closed issues were deleted in bulk: 285 deletions with the reason "cleanup" between 2025-11-27 and 2025-12-03. Whatever reasoning they held is, by inference, recoverable only from git history. In jeffreyp/goread2 a `bd init` re-initialisation on 2026-03-06 dropped 21 tombstoned records (132 rows to 111), including closed work such as gr-0qk. Dicklesworthstone/mcp_agent_mail_rust's tracker, kept with beads_rust, holds 208 tombstones, 206 of them with the reason "rebuild: not in JSONL", all written by `br-rebuild` on 2026-04-03; its evidence reader took these as records lost in a database rebuild but did not trace whether they survive elsewhere. Beads users also reported "2+ complete database wipes" after its storage moved to Dolt.[^37]

In its authors' circles the format stayed. The Beads author's efrit used it while active: 413 of 622 non-merge commits touch `.beads`. gastownhall/gastown, from Beads' own organisation, made 887 "bd sync" commits, then moved its tracker to Dolt and added a CI check that rejects the file; the last stale copy was deleted on 2026-03-01 because it was "blocking all PRs".[^38] The beads_rust author keeps the format in Dicklesworthstone/beads_viewer and ultimate_bug_scanner, in bursts: `.beads` commits were 591 of 833 in beads_viewer in 2025-12, and 1 of 29 in 2026-10. Dicklesworthstone/asupersync left the original tool after a `bd sync` deleted its source tree.[^39]

Independent adopters mostly left:

- rue-language/rue added Beads on 2025-12-17, dropped the plugin on 2026-01-02, and replaced it with Linear on 2026-06-09; of 116 citations of old tracker ids in its ADRs and README, only one had a verified Linear mapping.[^40]
- Homespun replaced it with the owner's own tracker within a month.[^41]
- saurabhav88/EnviousWispr made 70 "bd: backup" commits in five days and moved to GitHub Issues a month later.[^42]
- exponential-im/exponential deleted it on 2026-11-15: "Beads had no activity since June 2026. Its 148 unclosed issues were triaged against the code: 53 still-open ones moved to Exponential tickets…"[^43]
- EmpiricaAI/empirica found "5/104 goals linked (4.8%)" and recorded "BEADS retired".[^44]
- quarto-dev/q2 moved to beads_rust and then to a self-built tracker, keeping the ids: "412 distinct `bd-` ids are referenced across 1141 locations in tracked source/plans/docs".[^45]
- subsy/ralph-tui stopped after 12 days without a removal commit; Runfusion/Fusion tried Beads for about 27 minutes.[^46]

The clearest counter-case is goread2, despite the lost records above: Beads has been its only tracker from 2025-10-14 to 2026-12-05, 404 issues with 382 closed, export committed "for visibility", and the maintainer closes most epics and decisions personally. atgreen/evergreen, three months in, still cites bead ids in 57 of 60 commit bodies in 2026-11, though its issues live in Dolt and could not be read.[^47]

The ids and dependency edges carried over when the tool did not: q2 kept its ids through two moves and all its dependencies ("1053/1053") through the second, to braid, and the Dicklesworthstone repositories kept the format under beads_rust. rue, where old ids stayed cited but unmapped, is the exception.[^45] The storage, sync commits and continuous use did not carry over; Beads itself dropped git-tracked JSONL, and a user wrote "Moving to dolt pretty much made beads unusable for me".[^48] This is an inference from small samples: the tool lasted longest with its authors and with one owner (goread2) who reads and closes issues personally. The samples cannot separate the tool from that attention.

### The other trackers

- **Backlog.md** says "Never edit task… Markdown files directly; use the `backlog` CLI". Done tasks with unticked acceptance criteria are common (114 of 729 in rvdbreemen/OTGW-firmware), and an issue notes "`Done` is accepted unconditionally".[^49]
- **Taskmaster** says "Never manually edit `tasks.json`" and installs 83,706 bytes of always-apply rules for Cursor in five files. Repositories found by code search lived a median of 15 days (repository lifespan, not use). Open development stopped in April 2026.[^50]
- **CCPM** mirrors tasks to GitHub issues; local status and GitHub disagreed in 29 of 46 tasks checked. Its `validate.sh` "always exits 0" until 2026-11-04, and one user reported a completion that "was entirely fictional". hallfjonas/cerulean-echoes kept CCPM by turning sync off, updating status "in the same PR", and deleting each finished epic.[^51]
- **tasks-axi** labelled a task "merged" whenever a pull-request link was present. Its list stayed accurate when an orchestrator wrote it and drifted when it depended on an agent remembering.[^52]

### Tracker mechanics

**One writer for the format.** Several trackers forbid direct edits so that one program parses the file. kunchenguid/firstmate deleted its own awk parser as "the source of the PR #401 body-orphaning drift", yet an issue later found "a second implementation… drifting independently" downstream. OTGW moved from Backlog.md's MCP server to its CLI because the server "serves stale cached task state across worktrees".[^53] One writer held for writes; readers kept growing second parsers.

**Injected instruction blocks and their residue.** The block outlives the tracker. Backlog.md's pasted guide grew from 118 to 873 lines before a 388-byte nudge replaced it on 2026-12-08; OTGW's `AGENTS.md` still holds the old guide in lines 306-945, 640 lines.[^54] exponential imported a 417-line `.taskmaster/CLAUDE.md` for ten months after its Task Master tasks were last touched.[^43] gastown's `AGENTS.md` holds three injected blocks that contradict each other on syncing.[^55] [Chapter 10](10-instructions-keep-growing.md) covers the growth.

**Mechanical consistency checks.** jlevy/squares runs `check_bead_tree`: "No open bead sits under a closed parent"; "Every deferral a record declares names a bead that is still open".[^56] Beads added `bd doctor` to find open issues that commits already reference.[^57] empirica lists goals whose status text and completion flag disagree, and OTGW's commit hook rejects a task id with no task file.[^58] CCPM's validator shows the failure mode: a check that always passed.[^51]

**Tracker for state, documents for intent.** "Tracker only, no markdown" held in goread2, which records decisions in a tracker issue or a commit message and never in `docs/`,[^47] and in the Beads author's efrit, which deleted its status and plan files once the tracker took over. Elsewhere it did not: q2 kept 1,446 plan files (2,276 files in its plans directory) that its tracker items point to; beads_viewer generates beads from planning documents; Beads' `decision` type was unused in four adopter trackers.[^59] cerulean-echoes moves "a spec or a decision" to `docs/` before deleting an epic.[^51]

**Cost.** Commits touching only `.beads` were 27% of non-merge commits in efrit and 3% in q2. An experiment found Beads "measurably *adds* cost" on short tasks, with one to three runs per cell.[^60]

**Suits and does not suit.** An inference: trackers suited projects where an owner or orchestrator writes status at a fixed event and someone reads the ready list. They did not suit status that depends on an agent remembering, teams needing issues visible in git, or projects shorter than the setup. Whether a lone owner gains from one is disputed. EnviousWispr's author said Beads' dependency graphs "solve a coordination problem that teams have";[^42] the Beads evidence reader found the clearest fit in gastown and evergreen, where a single owner or small team runs many parallel agents.[^36]

## Memory banks, decision records, instruction conventions and intent documents

The memory bank, decision records, AGENTS.md, Vision and Backpass.

**What they prescribe and aim at.**

- *Memory bank:* fixed context files the agent reads and updates; its line "I MUST read ALL memory bank files at the start of EVERY task" is in about 1,024 committed files.[^61]
- *Decision records:* one file per decision, with status and supersession links.
- *AGENTS.md:* one root instruction file, treated "as living documentation".[^62]
- *Vision:* a 40-70 line `VISION.md` mined from the owner's merged pull requests, ending in when a change "aligns" and when it "should be resisted".[^63]
- *Backpass:* a token budget (default 5,000) for always-loaded instructions, kept by repeated runs.[^64]

They aim at losing the thread, decisions not sticking ([chapter 06](06-decisions-do-not-stick.md)), instructions growing and drift from intent.

**What survives.**

- *Instruction files:* 286 of 351 cloned repositories have at least one.[^62] They get pruned when a tool cap bites: Codex's default budget is 32 KiB, apache/airflow trimmed to fit it, and vercel/next.js noted its file was "not even fully loaded anymore by codex".[^65]
- *Decision records backed by gates:* OTGW has written 311 records since 2026-01-28, numbered up to ADR-334, and ruled that "Binding ADR rules must have a CI gate"; 12 of the 311 are binding with a named gate. MADR's "Confirmation" section was filled in 0 of 81 records.[^66]
- *A memory bank tied to commits:* u9401066/med-paper-assistant updated its bank in each of 12 months through a checklist run before each commit, though its slower-moving files (`systemPatterns`, `projectBrief`) were rarely touched. Its content was not checked against the code.[^67]
- *A vision used at review:* firstmate gives every incoming issue and pull request "VISION.md, rule by rule" verdicts, although the text has been frozen since 2026-09-19. sirixdb/sirix, whose maintainer works with firstmate, added a per-rule "Vision check" to its pull-request template; 38 of 55 later merged pull requests carry it. Neither step comes from the skill.[^68]

**What decays.**

- *Memory bank.* In nickeprice/TheFishReport, `activeContext.md` grew from 37 to 1,476 lines (119,032 bytes) in four days; a commit archived "119 KB of stale history" and the bank was removed two days later. msitarzewski/brew-browser's bank still says "IN FLIGHT… PR pending" about a pull request merged on 2026-09-13.[^69] Of the long-lived adopters, two reshaped the bank, two let it rot, three deleted it and one kept it.[^70]
- *Instruction files.* The AGENTS.md project's own file says `npm run test` while the project uses `pnpm`. At least 29 of 149 repositories with both `AGENTS.md` and `CLAUDE.md` keep two different files; 47 could not be compared.[^71]
- *Decision tooling.* adr-tools' last commit was on 2020-03-30. mattpocock/skills now deletes superseded records: "The optional Status field is gone, since it went stale".[^72] [Chapter 06](06-decisions-do-not-stick.md) covers whether records should be immutable, amended or deleted.
- *Backpass.* It was a one-off in 6 of the 8 adopters that ran it. In lowicz/oncall it cut `AGENTS.md` from 13,628 to 8,800 bytes on 2026-09-24; nine days later the file was 15,502 bytes. Backpass's own `AGENTS.md` grew to 33,498 bytes and was cut by hand to 7,240.[^73]
- *Vision.* The skill banned its answers file; meshery/meshery and TeFuirnever/Murmur keep theirs, and no adopter checked shows a re-run in the skill's delta mode, which is meant to keep the vision current.[^74] elie222/rakazo moved feature decisions out because they "were accumulating in the vision".[^68]

**Cost.** Always-loaded text costs tokens every session; one commenter reported that a reviewer agent told to read all 68 decision records in their repository spent about 205k tokens per pull request.[^72] Vision costs the owner's answers to 8-12 hypotheticals.[^63]

**Suits and does not suit.** An inference: decision records suited long-lived systems where "why is it like this?" recurs, not progress tracking.[^72] A vision was used per change only where an owner added the step, and both such owners are close to the skill's author (firstmate, sirix). Memory banks suited bursts of days to weeks, and in one adopter (med-paper) commit-tied upkeep; elsewhere they went stale while sounding current. Whether context files help agents at all is disputed between studies; [chapter 10](10-instructions-keep-growing.md) sets out the disagreement.

## All 23 methods side by side

Rows follow the four families above. "Survived" and "decayed" describe what the studied adopters did. "Suited" and "did not suit" are inferences by the evidence readers from adopters and, in places, from the authors' own statements; each method's evidence file gives the detail.

| Method | Idea it carries | Survived in adopters | Decayed | Suited | Did not suit |
|---|---|---|---|---|---|
| Spec Kit | approved spec, plan and tasks per feature, under a constitution | constitution; folders while hot | status; `converge` | one feature at a time | small fixes; tasks read as status |
| OpenSpec | living behaviour specs, changed through change folders | specs edited with code (memospot) | archiving; merges | behaviour-level specs | fast-changing solo work |
| Kiro-style (cc-sdd) | requirements, design and tasks behind three gates | steering; specs as history | specs after shipping | new features | bug fixes; upkeep after shipping |
| Spec Workflow MCP | staged specs approved in a dashboard | the burst's specs | most use after two months | bounded feature bursts | long-lived maintenance; parallel agents |
| Agent OS | house standards written once for the agent | standards | `decisions.md`; workflows | one developer's conventions | status or deferred work |
| Conductor | product file and serial tracks with plans | per-track specs | status metadata | one person, serial features | teams or parallel agents |
| BMAD | role sequence ending in one file per story | stories; retros; context | deferred ledgers grow | one owner, many sessions | work not shaped as stories |
| GSD | phased roadmap with a state file | quick tasks | `STATE.md`; phase loop | solo build-out toward a fixed goal | bug-driven maintenance; teams |
| Superpowers | design, plan and reviewed tasks per feature | specs; review rounds | plan checkboxes | owner reviewing rounds | cross-feature status; parallel agents |
| Compound Engineering | lessons written back and read by later plans | cited learnings | file todos | recurring failures, one codebase | very small tasks; status views |
| ai-dev-tasks | PRD and task list, one sub-task at a time | the PRD | checkboxes; approvals | one bounded feature | team work; a project-level view |
| RPI | research, plan, implement in fresh sessions | committed plans | `thoughts/` outside repo | an engineer engaged per ticket | small fixes; multi-PR work |
| Ralph | a loop over a plan, one task each | pass flags | runner; plans | campaigns that tests can judge | design decisions; parallel work |
| Beads | issue graph with a ready list | ids; edges | storage; continuous use | many parallel agents | short tasks; teams with a public tracker |
| Backlog.md | task files changed only through a CLI | task files; ids | Done claims; old guide | one maintainer, many sessions | concurrent agents without a rule |
| Taskmaster | a task list parsed from a PRD | little | tasks; leftover rules | solo start from a PRD | long-lived projects; teams |
| CCPM | PRD, epic and tasks mirrored to issues | epics while hot | local/GitHub agreement | a feature burst of a few days | fix-heavy maintenance |
| tasks-axi | one markdown backlog behind one CLI | orchestrator-written state | agent-set labels | one orchestrator, one machine | several machines on one backlog |
| Memory bank | context files read every task | `activeContext` as a log | progress; the bank | days to weeks, one agent | months; several agents |
| Decision records | one file per decision with status | gated records | status; indexes | long-lived systems | progress tracking; short projects |
| AGENTS.md | one root instruction file | the file | facts; duplicate files | non-obvious commands and traps | progress, plans, enforcement |
| Vision | a short accept/resist policy from the owner's PRs | review against it | re-runs | an owner who adds a per-change check | unreadable history |
| Backpass | a token budget for loaded instructions | one-off trims | repeat runs | overgrown instruction files | rules better written as checks |

## How the methods compare with practices built without them

- **Status tied to the merge.** exponential ticks requirement rows when a pull request merges, "verified-shipped, not merely written", and its workflow admits that a scope split across pull requests "over-claims".[^75] HadrienT/quant-modeling updates each work package's status "in the same PR as the lot that changes it", which still misses decisions taken without a lot.[^76] Compound Engineering and GSD derive status from git and disk instead.
- **Dated owner rulings.** empirica records "BEADS retired" as an owner ruling.[^44] sirixdb/sirix keeps `spec/RETIRED.md`, listing withdrawn ids with dated maintainer decisions and reasons, and singlepagestartup/singlepagestartup records deleted commands.[^77] The methods' own decision files were removed (Agent OS) or archived with the feature (CCPM).[^11][^51] [Chapter 15](15-tried-and-dropped.md) covers retirement records.
- **Reality checks.** beads_viewer and ultimate_bug_scanner audit their README against the code in "reality check" epics; [chapter 14](14-from-wishes-to-checklists.md) tells that case. magpie's staleness check is the only equivalent seen among packaged-loop adopters.[^27] None of the five trackers, as read, prescribes checking the tracker against the product.
- **Mechanical checks** on records that held up (squares, OTGW, empirica) were built by the repositories. Of the methods' own checks, `bd doctor` finds open issues that commits already reference, and CCPM's `validate.sh` passed everything until 2026-11-04.[^56][^57][^58][^51]
- **No method.** williamblair333/Uncle-J-s-Refinery recorded "No Spec Kit or BMAD."[^78] The storytold organisation runs on RFCs and organisation-wide checks; its declared shared skill corpus was never filled.[^79]

The authors' later changes moved in the same direction as these practices; whether the repositories led is not shown. The study "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software" found plans to be "task-specific records rather than documents that are repeatedly maintained over time";[^80] packaged plans behaved the same way.

## Where the evidence is thin

- **Adoption counts are code-search file counts.** They count files, not repositories, and are the API's estimates. Generic names inflate them (a Spec Kit "Convergence" query returned 5,792 files); some setups hide use (Beads in Dolt; CCPM's v1 README told users to gitignore epics).[^81]
- **Adopter samples are small**, mostly 7 to 14 per method, taken from relevance-ordered search results. Some adopters were chosen because they had dropped the method.
- **Five methods have no main user in the core set.** None of the repositories studied for the guide as a whole uses Kiro-style specs, CCPM, a memory bank, Spec Workflow MCP or Backpass as its main method; what is known comes only from adopter samples.
- **Selection leans toward drops.** Eight studied repositories were picked because they changed course, mostly by cutting an instruction file or removing a method ([../selection.md](../selection.md)).
- **Authors' own repositories are in the set**: Beads with gastown, the Dicklesworthstone repositories, and firstmate with tasks-axi, Vision and Backpass. Each group counts as one owner. "Lasts in its authors' hands" partly rests on them.
- **Some figures are claims.** A "costs 8x" report on Compound Engineering and a commenter's "70 user stories as written became 45" on a Spec Kit issue were not re-derived.[^33]
- **Young methods.** Most are under two years old and changed during the study. In one study, practitioners could not separate the reliability gains they reported from model improvements, and its authors "cannot attribute them to SDD alone"; it does not test method effects.[^7]
- **No outcome measure.** No adopter and no study shows a method reducing regressions, drift or rework. The evidence is about upkeep and decay, not effect.
- **Steps that write no file are invisible.** Whether adopters ran checks such as Spec Kit's `analyze`, OpenSpec's verify or `bd stale` cannot be read from git, so usage figures exist only for steps that leave files.
- **Team use is close to absent.** Almost every adopter is one owner. The storytold organisation, a team, uses none of the packs (above).

## Related chapters

- [01-underlying-ideas.md](01-underlying-ideas.md): the ideas the methods carry.
- [02-cannot-tell-what-is-done.md](02-cannot-tell-what-is-done.md): checkbox decay and whether plans carry status.
- [03-deferred-things-vanish.md](03-deferred-things-vanish.md): trackers and deferred work.
- [05-product-drifts-from-intent.md](05-product-drifts-from-intent.md): what spec kits aim at.
- [06-decisions-do-not-stick.md](06-decisions-do-not-stick.md): decision records beside dated rulings.
- [08-documents-drift-from-code.md](08-documents-drift-from-code.md): stale specs and memory banks.
- [09-a-new-file-for-everything.md](09-a-new-file-for-everything.md): per-feature folders; public or private working files.
- [10-instructions-keep-growing.md](10-instructions-keep-growing.md): injected blocks, budgets, whether context files help.
- [12-work-badly-sized-or-handed-out.md](12-work-badly-sized-or-handed-out.md): ceremony scaled to the change.
- [13-cannot-read-everything.md](13-cannot-read-everything.md): reading plans or code.
- [14-from-wishes-to-checklists.md](14-from-wishes-to-checklists.md): reality checks.
- [15-tried-and-dropped.md](15-tried-and-dropped.md): method drops and retirement records.
- [17-alone-or-in-a-team.md](17-alone-or-in-a-team.md): Hexalith's gates.
- [18-limits-of-this-guide.md](18-limits-of-this-guide.md): sampling limits.

## Evidence

[methods/spec-kit](../evidence/methods/spec-kit.md), [methods/openspec](../evidence/methods/openspec.md), [methods/kiro-specs](../evidence/methods/kiro-specs.md), [methods/spec-workflow-mcp](../evidence/methods/spec-workflow-mcp.md), [methods/agent-os](../evidence/methods/agent-os.md), [methods/conductor](../evidence/methods/conductor.md), [methods/bmad-method](../evidence/methods/bmad-method.md), [methods/gsd](../evidence/methods/gsd.md), [methods/superpowers](../evidence/methods/superpowers.md), [methods/compound-engineering](../evidence/methods/compound-engineering.md), [methods/ai-dev-tasks](../evidence/methods/ai-dev-tasks.md), [methods/research-plan-implement](../evidence/methods/research-plan-implement.md), [methods/ralph-loop](../evidence/methods/ralph-loop.md), [methods/beads](../evidence/methods/beads.md), [methods/backlog-md](../evidence/methods/backlog-md.md), [methods/taskmaster](../evidence/methods/taskmaster.md), [methods/ccpm](../evidence/methods/ccpm.md), [methods/tasks-axi](../evidence/methods/tasks-axi.md), [methods/memory-bank](../evidence/methods/memory-bank.md), [methods/decision-records](../evidence/methods/decision-records.md), [methods/agents-md](../evidence/methods/agents-md.md), [methods/vision](../evidence/methods/vision.md), [methods/backpass](../evidence/methods/backpass.md), [rue-language-rue](../evidence/rue-language-rue.md), [nick-boey-Homespun](../evidence/nick-boey-Homespun.md), [saurabhav88-EnviousWispr](../evidence/saurabhav88-EnviousWispr.md), [exponential-im-exponential](../evidence/exponential-im-exponential.md), [EmpiricaAI-empirica](../evidence/EmpiricaAI-empirica.md), [quarto-dev-q2](../evidence/quarto-dev-q2.md), [jeffreyp-goread2](../evidence/jeffreyp-goread2.md), [Hexalith-Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md), [Dicklesworthstone-asupersync](../evidence/Dicklesworthstone-asupersync.md), [Dicklesworthstone-mcp_agent_mail_rust](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md), [Runfusion-Fusion](../evidence/Runfusion-Fusion.md), [gastownhall-gastown](../evidence/gastownhall-gastown.md), [gastownhall-beads](../evidence/gastownhall-beads.md), [jlevy-squares](../evidence/jlevy-squares.md), [rvdbreemen-OTGW-firmware](../evidence/rvdbreemen-OTGW-firmware.md), [HadrienT-quant-modeling](../evidence/HadrienT-quant-modeling.md), [sirixdb-sirix](../evidence/sirixdb-sirix.md), [singlepagestartup-singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md), [williamblair333-Uncle-J-s-Refinery](../evidence/williamblair333-Uncle-J-s-Refinery.md), [storytold-org-survey](../evidence/storytold-org-survey.md), [literature](../evidence/literature.md)

## Notes

[^1]: Conductor (method), adopter profiles; see [evidence/methods/conductor.md](../evidence/methods/conductor.md). Spec Workflow MCP (method), adopter table; see [evidence/methods/spec-workflow-mcp.md](../evidence/methods/spec-workflow-mcp.md). ai-dev-tasks (method); see [evidence/methods/ai-dev-tasks.md](../evidence/methods/ai-dev-tasks.md). GSD (method); see [evidence/methods/gsd.md](../evidence/methods/gsd.md). CCPM (method); see [evidence/methods/ccpm.md](../evidence/methods/ccpm.md).
[^2]: Spec Kit (method), monicahq/monica `e66b0f20`, `4d6be0a2`, HEAD `142dfecc`, first feature folder `a96614d8`; meshtastic/Meshtastic-Android `1d6153c67`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^3]: OpenSpec (method), memospot/memospot `16d1f93`, adopter table (10 of 27 non-merge code commits since 2026-11-17); styler-ai/ProjectAtlas `396e9f8`; see [evidence/methods/openspec.md](../evidence/methods/openspec.md).
[^4]: Spec Kit (method), monica at `142dfecc`; Meshtastic-Android `20260507-161858-app-docs-markdown`; frank-fs/frank PR #72, `2b453a14`, `a81bdfe7`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^5]: Conductor (method), `new-track/SKILL.md:154`; #103; see [evidence/methods/conductor.md](../evidence/methods/conductor.md).
[^6]: Kiro-style specs (method), tomation; snicmakino/kolt `0142cf5` (`CLAUDE.md` "Workflow"), https://github.com/snicmakino/kolt/issues/537 (issue body, "Done when"); see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md).
[^7]: "Spec-Driven Development as Prescribed and as Practiced", arXiv 2608.25202; see [evidence/literature.md](../evidence/literature.md).
[^8]: Spec Kit (method), `0c29d890` (#3001); monica Principle XI `5a8da1fa`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^9]: OpenSpec (method), dfrojas/yubarta `4436bb8`; https://dfrojas.com/software/why-i-stopped-using-openspec.html; see [evidence/methods/openspec.md](../evidence/methods/openspec.md).
[^10]: Spec Kit (method), `5042c765`, `1354eade`, `.gitignore:62`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md). Kiro-style specs (method), `aaaded0`; see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md).
[^11]: Agent OS (method), `1be88b0`; `CHANGELOG.md@e892e61` line 41, lines 228-230; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^12]: OpenSpec (method), `ebdd9a53`; CHANGELOG 2.3.0 (#2326); see [evidence/methods/openspec.md](../evidence/methods/openspec.md).
[^13]: OpenSpec (method), `docs/concepts.md:46`; see [evidence/methods/openspec.md](../evidence/methods/openspec.md). Kiro-style specs (method), `README.md` line 34; l3tnun/EPGStation `.kiro/steering/roadmap.md`@8b0cc6f5; see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md). Spec Kit (method), sitkoru/Sitko.Core specs/README.md, `23ecf12c`, `440cab4d`, `19175e90`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^14]: Agent OS (method), `CHANGELOG.md@e892e61` lines 19-23; simonbrundin/begbot (`99243a5`), szerintedmi/kinetic-mirror-matrix-esp32 (`82f014c`), lraulin/planner (`9f29b44`); Discussion #325; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^15]: Spec Kit (method), `a172e4cb`, `0c29d890`; `extensions/catalog.community.json@80556f5d`; `presets/lean/preset.yml`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^16]: OpenSpec (method), README.md:180; lcmonteiro/chatinho `7528101`, `0524577`; see [evidence/methods/openspec.md](../evidence/methods/openspec.md).
[^17]: nick-boey/Homespun `5c45a0a9`, `17d5228a` (#773); see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
[^18]: Kiro-style specs (method), `why-cc-sdd.md` line 45; https://github.com/gotalab/cc-sdd/issues/165; see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md). Agent OS (method), simonbrundin/begbot `99243a5`; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^19]: BMAD (method), adopter table (convoke, vault, Hexalith, BATbern2, Trading-ntrader); see [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md).
[^20]: Superpowers (method), LexCraft-IT/lexcraft-core `CLAUDE.md`@HEAD lines 133–135; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^21]: Ralph (method), mifunedev/agro `ac8aa433`; see [evidence/methods/ralph-loop.md](../evidence/methods/ralph-loop.md).
[^22]: Compound Engineering (method), Fusion plan-learning pairs; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md).
[^23]: GSD (method), TableTop-Beamer `.planning/STATE.md`; see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^24]: ai-dev-tasks (method), treycausey/flowstate `c615e1c`; see [evidence/methods/ai-dev-tasks.md](../evidence/methods/ai-dev-tasks.md).
[^25]: Superpowers (method), adopter table ("Boxes", `boxes.sh`); see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^26]: Research-Plan-Implement (method), `hlyr/THOUGHTS.md` (`39f8dbb0`); adopter code search; see [evidence/methods/research-plan-implement.md](../evidence/methods/research-plan-implement.md).
[^27]: Ralph (method), apache/magpie `tools/spec-loop/PROMPT_update.md` (present since `1ced54f0`, 2026-05-27), `tools/spec-loop/specs/spec-gap-staleness.md`@HEAD (added `bc54c927`, 2026-08-02), `tools/spec-loop/README.md`@HEAD; upstream ghuntley/how-to-ralph-wiggum `README.md`@88d488a l.198-207; see [evidence/methods/ralph-loop.md](../evidence/methods/ralph-loop.md).
[^28]: BMAD (method), https://github.com/bmad-code-org/BMAD-METHOD/issues/1343; word counts per tag; allaydesai/Trading-ntrader `828b3eb`; see [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md).
[^29]: Compound Engineering (method), https://github.com/EveryInc/compound-engineering-plugin/pull/666; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md). GSD (method), https://github.com/open-gsd/gsd-core/issues/2562, `137f3fbb9`; see [evidence/methods/gsd.md](../evidence/methods/gsd.md). BMAD (method), `why-bmad-works-this-way.md@5b9138e6` L34-36; see [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md).
[^30]: BMAD (method), v6.12.0; see [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md). Superpowers (method), v6.3.0; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md). GSD (method), 1.7.0; see [evidence/methods/gsd.md](../evidence/methods/gsd.md). Research-Plan-Implement (method), `wsff.md` L405-L620 at `da16ab73`; see [evidence/methods/research-plan-implement.md](../evidence/methods/research-plan-implement.md).
[^31]: Compound Engineering (method), https://github.com/EveryInc/compound-engineering-plugin/pull/635; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md). ai-dev-tasks (method), `692b95b`; see [evidence/methods/ai-dev-tasks.md](../evidence/methods/ai-dev-tasks.md). Superpowers (method), `9f4bd1b`; `docs/plans/` at `22f0b463`; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md). GSD (method), `d0db04f32`; see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^32]: Research-Plan-Implement (method), `ace-fca.md` L357 (created `f1de66e`, 2025-08-29); `wsff.md` (added `445b89c`, 2026-07-23) L405-L620 at `da16ab73`; see [evidence/methods/research-plan-implement.md](../evidence/methods/research-plan-implement.md).
[^33]: Compound Engineering (method), #1999 (maintainer reply by tmchow; the "8x" figure is the issue author's claim); see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md). Spec Kit (method), https://github.com/github/spec-kit/issues/620 (a commenter's figure, 2026-10-20); see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^34]: BMAD (method), https://github.com/bmad-code-org/BMAD-METHOD/issues/1199; see [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md). Superpowers (method), https://github.com/obra/superpowers/issues/1152; `RELEASE-NOTES.md@22f0b463`, v5.0.6; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md). Compound Engineering (method), #1999; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md).
[^35]: Hexalith/Hexalith.EventStore `1177fc7e`, `549c3556`, `b49fb8e3`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md) and [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md).
[^36]: Beads (method), README claim and assessment; "Who it suits" (gastown, evergreen); see [evidence/methods/beads.md](../evidence/methods/beads.md).
[^37]: Beads (method), steveyegge/efrit `.beads/deletions.jsonl` @ a4d9001; #2573; see [evidence/methods/beads.md](../evidence/methods/beads.md). jeffreyp/goread2 `acc7c620` to `0b874cd1`, gr-0qk closed by `88e9720f`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md). Dicklesworthstone/mcp_agent_mail_rust `.beads/issues.jsonl` at `5ba7865e`; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^38]: Beads (method), steveyegge/efrit `06f5dcb`, `a4d9001`; see [evidence/methods/beads.md](../evidence/methods/beads.md). gastownhall/gastown `a98299b8`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^39]: Beads (method), Dicklesworthstone/beads_viewer and ultimate_bug_scanner monthly counts; see [evidence/methods/beads.md](../evidence/methods/beads.md). Dicklesworthstone/asupersync `33a3084e6`, `28acb3473`; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^40]: rue-language/rue `df00038c0`, `a0dea9bcd`, `3a417999f`, `df2994c8b`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^41]: nick-boey/Homespun `99f2675b`, `c029ef7a`, `a94f9ecd`; see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
[^42]: saurabhav88/EnviousWispr `c9c71814`, #134; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^43]: exponential-im/exponential `96e5e607`; Task Master import from `78be3e20`, dropped in `9077a450`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^44]: EmpiricaAI/empirica `.beads/issues.jsonl` (issue empirica-2ap, 2025-12-19); `5fd54dd3e`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^45]: quarto-dev/q2 `d0b8229c`, `bfab083a`; `claude-notes/plans/2026-06-08-braid-migration.md` @ bfab083a; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md) and [evidence/methods/beads.md](../evidence/methods/beads.md).
[^46]: Beads (method), subsy/ralph-tui `3cf6e73`; see [evidence/methods/beads.md](../evidence/methods/beads.md). Runfusion/Fusion `b9ec794f4`, `5301e16ff`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^47]: jeffreyp/goread2 `4c45a817`, `fb83bb6f`, `CONTRIBUTING.md@ed05c73` line 172, `CONTRIBUTING.md` line 96, `4524f787`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md). Beads (method), atgreen/evergreen `385af64c` ("bd init", 2026-08-13), monthly commit-body counts, `refs/dolt/data`; see [evidence/methods/beads.md](../evidence/methods/beads.md).
[^48]: Beads (method), v0.56.0; #2573; see [evidence/methods/beads.md](../evidence/methods/beads.md).
[^49]: Backlog.md (method), `src/guidelines/cli-instructions/overview.md@b52fc8b4`; https://github.com/MrLesk/Backlog.md/issues/1302; see [evidence/methods/backlog-md.md](../evidence/methods/backlog-md.md).
[^50]: Taskmaster (method), `assets/AGENTS.md@c0c98d36` line 408; lifespan sample of 99 repositories; see [evidence/methods/taskmaster.md](../evidence/methods/taskmaster.md).
[^51]: CCPM (method), https://github.com/automazeio/ccpm/issues/1027 (`0bcfabb`); https://github.com/automazeio/ccpm/issues/969; `plan.md` line 83; hallfjonas/cerulean-echoes CONTRIBUTING.md@HEAD, `c4c50a2`; see [evidence/methods/ccpm.md](../evidence/methods/ccpm.md).
[^52]: tasks-axi (method), https://github.com/kunchenguid/tasks-axi/issues/88; see [evidence/methods/tasks-axi.md](../evidence/methods/tasks-axi.md).
[^53]: tasks-axi (method), kunchenguid/firstmate `31afb8c6`; https://github.com/kunchenguid/tasks-axi/issues/55; see [evidence/methods/tasks-axi.md](../evidence/methods/tasks-axi.md). rvdbreemen/OTGW-firmware `2edd6ac5`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^54]: Backlog.md (method), `b2dbe163`; OTGW `AGENTS.md` at `56548a58`; see [evidence/methods/backlog-md.md](../evidence/methods/backlog-md.md).
[^55]: gastownhall/gastown `AGENTS.md` at `94cc8228`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^56]: jlevy/squares `check_bead_tree.py`; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^57]: gastownhall/beads `240a4e2db`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^58]: EmpiricaAI/empirica `checkpoint_parsers.py` lines 2236-2239; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md). Backlog.md (method), OTGW `ab5fba58`; see [evidence/methods/backlog-md.md](../evidence/methods/backlog-md.md).
[^59]: Beads (method), steveyegge/efrit `a5f49bb`; q2 plan files; beads_viewer `7393a06`; see [evidence/methods/beads.md](../evidence/methods/beads.md). quarto-dev/q2 `claude-notes/plans/`; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^60]: Beads (method), `.beads`-only commit shares; adrianco/retort README line 92; see [evidence/methods/beads.md](../evidence/methods/beads.md).
[^61]: Memory bank (method), code search; see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^62]: AGENTS.md (method), convention text line 29; sample of 351 cloned repositories; see [evidence/methods/agents-md.md](../evidence/methods/agents-md.md).
[^63]: Vision (method), `SKILL.md:100-113`, `SKILL.md:180-194`; see [evidence/methods/vision.md](../evidence/methods/vision.md).
[^64]: Backpass (method), `src/config.js:602-615`@2052eac (`budgetTokens: 5000` at line 48); see [evidence/methods/backpass.md](../evidence/methods/backpass.md).
[^65]: AGENTS.md (method), `codex-rs/config/src/config_toml.rs@fdabd8d78e` line 76; https://github.com/apache/airflow/pull/73254; vercel/next.js `bae89014c1`; see [evidence/methods/agents-md.md](../evidence/methods/agents-md.md).
[^66]: Decision records (method), rvdbreemen/OTGW-firmware at `56548a58` (ADR-080); MADR template:50-52; see [evidence/methods/decision-records.md](../evidence/methods/decision-records.md). rvdbreemen/OTGW-firmware `docs/adr/ADR-NNN-*.md`, first records `44ddefc4` (2026-01-28); see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^67]: Memory bank (method), u9401066/med-paper-assistant `AGENTS.md@52a334d` line 216; see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^68]: Vision (method), kunchenguid/firstmate `90cd351a`, https://github.com/kunchenguid/firstmate/pull/9053; https://github.com/elie222/rakazo/pull/3983; sirixdb/sirix `b2f7599e` (https://github.com/sirixdb/sirix/pull/1479), `.github/pull_request_template.md`; see [evidence/methods/vision.md](../evidence/methods/vision.md).
[^69]: Memory bank (method), nickeprice/TheFishReport `1674dd8`, `8ad2440`; msitarzewski/brew-browser `140a8ce`; see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^70]: Memory bank (method), "Author says" assessment (hf2q, ProjectAtlas; brew-browser, ppat; tabula-rasa, mloda, fast_bitrix24; med-paper-assistant); see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^71]: AGENTS.md (method), agentsmd/agents.md `AGENTS.md@d001185`, `package.json@d001185`, `9791049`; see [evidence/methods/agents-md.md](../evidence/methods/agents-md.md).
[^72]: Decision records (method), npryce/adr-tools `b3279ba`; mattpocock/skills `8755a4c9` (https://github.com/mattpocock/skills/pull/1507); https://github.com/mattpocock/skills/issues/822#issuecomment-7272081347; see [evidence/methods/decision-records.md](../evidence/methods/decision-records.md).
[^73]: Backpass (method), lowicz/oncall `2e49644`, `0eec6f7`; kunchenguid/backpass `aa923e6`; see [evidence/methods/backpass.md](../evidence/methods/backpass.md).
[^74]: Vision (method), `7a20c38`; meshery/meshery `a81bcaee`; TeFuirnever/Murmur `7e174a0`; see [evidence/methods/vision.md](../evidence/methods/vision.md).
[^75]: exponential-im/exponential `.github/workflows/exponential-requirements.yml` lines 1-11 (`cfcd20e0`); see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^76]: HadrienT/quant-modeling `c446659`; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^77]: sirixdb/sirix `spec/RETIRED.md`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md). singlepagestartup/singlepagestartup `d61472797f`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^78]: williamblair333/Uncle-J-s-Refinery, PLAN.md "Decisions recorded"; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^79]: storytold/craft-skills `2a55dce` (README; HEAD `1412c55` holds only README.md, AGENTS.md and CLAUDE.md); see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^80]: "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software", arXiv 2608.04661; see [evidence/literature.md](../evidence/literature.md).
[^81]: Spec Kit (method), code-search table; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md). Beads (method), `refs/dolt/data`; see [evidence/methods/beads.md](../evidence/methods/beads.md). CCPM (method), README@1cb9483; see [evidence/methods/ccpm.md](../evidence/methods/ccpm.md).
