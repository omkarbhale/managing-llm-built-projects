# What people tried and dropped

Almost every repository in this study dropped practices it had adopted, often within weeks and sometimes within hours. This chapter looks across those drops: which kinds of practice went most often, the reasons people gave (and how often they gave none), what replaced each, what the dropped practices left behind, which protections arrived only after damage, and what restarting from scratch looked like. It is not a list of things to avoid. A drop shows that a practice stopped paying for itself in one project at one point; it does not show the practice is wrong.

What to do about it, rather than what happened: [playbook 15](../playbook/15-tried-and-dropped.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- Six kinds of practice went most often: hand-kept status, one file every change edits, machine output in git, in-repo trackers, packaged-method ceremony, and autonomous machinery and blocking gates. [What gets dropped most often](#what-gets-dropped-most-often)
- Stated reasons include: nothing read it, upkeep grew with parallel work, copies drifted, machinery broke things, and a gate cost more than it caught. [Why things get dropped](#why-things-get-dropped)
- graphty-org/graphty-monorepo counted "six landing systems in five weeks". The replacement was fewer layers, not none, and still needed watching. [A case: six landing systems in five weeks](#a-case-six-landing-systems-in-five-weeks)
- Inferred, with limits, from a handful of repositories: narrow controls added after a specific loss tended to stay; broad machinery added in advance tended to go. [What arrived late, after pain](#what-arrived-late-after-pain)
- Many drops were silent, and the files went on asserting their old state. [What dropped practices leave behind](#what-dropped-practices-leave-behind)
- Every restart is under six months old; none has yet shown it avoided the failure that prompted it. [Restarts](#restarts)
- A practice lasted while something that already runs read or produced its output, though two practices that had readers still went. A drop does not show a practice is wrong. [What the dropping teaches](#what-the-dropping-teaches)
- The drops show one side of three disputes stated elsewhere: whether gates should only increase, whether documentation should be tested, and worktrees or one checkout. Reasons are mostly missing, and nothing compares repositories that kept a practice with ones that dropped it under similar conditions. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)

## What this chapter covers

The subject shows up in sentences like these:

- "We set up a process, and now nobody uses it, but its files are still there."
- "The machinery to manage the agents is now the main work."
- "We switched trackers and lost things."
- "We tried a spec kit for a month and stopped."

The chapter tells three cases in full: graphty-org/graphty-monorepo's run of landing systems, elie222/rakazo's feature map that nothing read, and the restarts. It also owns retirement records, the files some repositories wrote to say a practice had ended. Cases that belong to other chapters appear here in one line with a link.

Repositories that share an owner (the four Dicklesworthstone repositories, the two gastownhall repositories, the 15 storytold repositories, and kunchenguid's two) count as one source when this chapter generalises. Measurements were taken around 2026-12-09.

## What gets dropped most often

Six kinds of practice come up most often among the drops. Each has its own chapter; this section only shows the pattern, and the table further down gives dates and reasons.

**Status kept by hand.** Checkbox plans, status sections and README scoreboards were among the artefacts dropped most often. anthropics/claudes-c-compiler kept a README pass-rate scoreboard for four days, through 29 different x86-64 pass rates, then removed it.[^1] rue-language/rue's hand-written status figures regressed to mock data, and the board was rebuilt to derive its numbers from the gate.[^2] Hand status gave way to a computed number, to a tracker, or to nothing (chapter [02](02-cannot-tell-what-is-done.md)).

**One file that every change edits.** Counts, shared changelog sections, sequential numbers and claim boards went once several agents worked at once. pmatos/jsse found that "any two concurrent PRs conflict on that line **100% of the time**",[^3] and tsz-org/tsz called the claims section of its ROADMAP.md "the single most common cause of merge conflicts".[^4] Fragments, per-item files or derived values replaced them (chapter [12](12-work-badly-sized-or-handed-out.md)).

**Machine output committed to git.** Task state, run evidence and checkpoint commits were committed, then moved out. Hexalith/Hexalith.EventStore removed evidence packets of 56,916 files and 7.4 GB that "dominates checkout size and Git history", with "About 30k lines of validators, seals and closure tests" that existed "only to re-verify it".[^5] kunchenguid/no-mistakes moved its evidence to an orphan branch so that "the shipped branch's history is the author's change and nothing else"[^6] (chapter [09](09-a-new-file-for-everything.md)).

**In-repo trackers.** Beads above all was adopted and swapped. Dicklesworthstone/asupersync dropped the Go `bd` tracker two days in, after a `bd sync` commit deleted all source files.[^7] Runfusion/Fusion tried it for about 27 minutes.[^8] rue moved to Linear and found 115 of 116 old tracker citations unmapped[^9] (chapters [03](03-deferred-things-vanish.md) and [16](16-packaged-methods-and-practice.md)).

**Packaged-method ceremony.** Methods were installed, used for a burst and pared down to one durable piece. nick-boey/Homespun removed Spec Kit about 22 hours after installing it,[^10] and an audit in peterjpitcher/the-anchor-management-tools found GSD "invoked 2× in a month" and its enforcement block "dead letter"[^11] (chapter [16](16-packaged-methods-and-practice.md)).

**Autonomous machinery and blocking gates.** Pipelines, daemons, unattended loops and blocking checks were replaced by simpler things. tsz collapsed "the multi-agent campaign coordination layer into one workflow";[^12] graphty's case is told below; chapter [13](13-cannot-read-everything.md) covers where trust went.

## Why things get dropped

The stated reasons fall into a small number of mechanisms. Each below is backed by at least two independent repositories. Many drops, though, carry no stated reason at all (see "Where the evidence is thin").

### Nothing reads it

Practices whose output had no reader on a trigger went, sometimes within hours.

rakazo's case is the sharpest. On 2026-11-15 the owner added a feature map (a 637-line JSON file linking each feature to routes, tests, screenshots and its product section) together with a guard that made every change touching a route, screen or test update it. It was added at 02:18 and removed at 06:04 the same morning. The stated reason: "In practice nothing reads it... That is upkeep for a file with no consumer, and a single shared JSON file is a merge-conflict magnet at this repo's PR volume... It can come back when something actually uses it."[^13] It came back two weeks later in a different form, tied to an active port, and the port went from 49 missing features on 2026-11-29 to 0 on 2026-12-04. Its check blocked merges only on the first day: when it became a report on 2026-11-30, 46 of the 49 were still missing, so nearly all of the fall happened under a non-blocking report. Chapter [08](08-documents-drift-from-code.md) tells how the map drifted after that.[^14]

The same reason appears elsewhere. gastownhall/beads removed per-change release-gate records as "agent-rig workflow artifacts… no readers here"; they were re-added (31 files between 2026-07-23 and 2026-09-08), and none has been written since.[^15] rue deleted ten slash commands that "went unused through the entire autonomous run".[^16] the-anchor's audit recommended demoting to on-demand a mandatory session step that was "Demanded every session, obeyed 2/30".[^17]

A reader is not always enough. Hexalith's evidence packets had validators reading them and were still removed because of their size,[^5] and Nomi's committed ledger had a reader and failed because its totals could not merge.[^18] A reader kept a practice alive only while its upkeep fitted the rate of change (Inferred from these two cases).

### Upkeep grows with volume and parallel work

A file that every change must edit costs little with one agent and a conflict on every PR with several. jsse and tsz (above) both named merge conflicts. sirixdb/sirix moved to fragment files because shared files "turn each merge into a rebase for every other open pull request".[^19] Nomi took its delivery ledger out of git after about 25 regenerate-only commits, because aggregate counts cannot merge.[^18] kenn-io/msgvault moved its changelog to fragments for the same reason.[^20]

### Copies drift

When two records of one thing existed, one was dropped. hatter6822/seLe4n stopped keeping a second changelog because "Two records of one thing diverge".[^21] TeFuirnever/Murmur merged its AGENTS.md and CLAUDE.md after they "had drifted in both directions".[^22] The storytold organisation replaced generated rule blocks because "the same rule appears in up to 20 wordings" across 28 repositories; chapter [17](17-alone-or-in-a-team.md) tells that case.[^23]

### The machinery breaks things

Tools added to manage agents became a source of failures in their own right. asupersync's tracker sync deleted the source tree.[^7] gastownhall/gastown removed a session-hygiene plugin after it misidentified live crew sessions as zombies in three incidents.[^24] Fusion removed a PR file-claim check after two days because it "caused board tasks to park blocked on unrelated open PRs".[^25] climate-federation/legoESM disabled a loop plugin whose Stop hook ran on every stop because of a stale state file and a missing `jq`.[^26]

### A case: six landing systems in five weeks

graphty-org/graphty-monorepo is a TypeScript monorepo that one owner runs almost entirely through agent sessions. In five weeks of 2026 it went through what it counts as six ways of landing changes, starting from per-PR CI:

- On 2026-10-02 it adopted a Mergify batched merge queue and githerd, a daemon that turned repository events into jobs for agent sessions. On 2026-10-18 both were retired. The decision record says Mergify itself was not the bottleneck ("The stalls were before the merge queue, not in it"), but each change was tested three or four times and screenshot approvals broke when batched. Of the daemon it says: "githerd, built to push work through, added its own failures". The same record carries the owner's words: "we have created a huge mess of complex mechanisms that are creating problems for us and now we are just adding more mechanisms on top".
- golden-local, a local integration branch with one standing PR, replaced them on 2026-10-18, was deprecated on 10-21 and was superseded on 10-25; the later decision record says "a broken landing held everything behind it". A fast pipeline (10-21) and full tests in CI on golden (10-23) came in between.
- On 2026-10-25 a channels pipeline (one PR per change, auto-merge, staged release) replaced all of them.

The repository's own measure, in its budgets document: "six landing systems in five weeks, 21.7% of all commits pipeline work", and "about $800 of cache rebuilds in 27 hours" while agents waited on gates inside their turns. These are the author's figures; the evidence reader's own scope-based count gives 36.4% of October's commits, by a different method.[^27]

What replaced the daemon was deliberately smaller. The round skills that now drive the work say: "Keep it a checklist: no daemons, no scripts of its own, and no state files beyond the free-queue cache and the issue-group ledger". githerd's 223 files are still in the tree, and its instruction file is now a retirement notice: "Retired on 2026-10-18 ... Do not start it".[^28]

The simpler arrangement still needed watching. On 2026-11-19 about 45 agent PRs sat red or conflicting for one to five days while the rounds reported work available, and "the owner found it from a drop in token use (#9136)". When the `/loop` that runs the rounds expired after seven days, "nobody noticed for four days".[^29] What the owner removed was layers, not automation: the loop skills, the gates and the agent identity all stayed (Inferred from what remains at HEAD). Chapter [04](04-losing-the-thread.md) uses this case for the owner's attention, and chapters [12](12-work-badly-sized-or-handed-out.md) and [13](13-cannot-read-everything.md) for landing and trust.

### A gate costs more than it catches

Blocking checks were made advisory or deleted when false alarms, wall-clock time or tokens outweighed what they caught. Nomi's audit found its three documentation gates behind 63 of 226 red runs, and its own reading was that execution jobs catch regressions while registration gates mostly produce paperwork.[^30] seLe4n removed its hand-written documentation checkers "rather than hardened" and added the rule "use the real tool or don't gate".[^31] saurabhav88/EnviousWispr removed nightly and post-merge runs after "Since 2026-09-16, post-merge and nightly found no confirmed real defect".[^32] exponential-im/exponential took PR-Agent suggestions out of its merge gate: they "never scored above 7 here, and generating them was half of every push's model calls".[^33] Inferred from Nomi's audit and seLe4n's removals: the checks that survived these cuts mostly ran the product, and the ones cut mostly checked prose or paperwork. EnviousWispr's cut runs are the exception: they did run the product, and went because they had found nothing for about four weeks. Chapter [13](13-cannot-read-everything.md) states the open disagreement about whether gates should only increase.

### Team controls one person cannot meet

Solo owners dropped controls shaped for a team. Hexalith removed a second-identity approval because "With one person, none of these can pass", and later a seal mechanism as "negative ROI on a single-maintainer repository".[^34] jasperfordesq-ai/Project-NEXUS stopped branching per change: "this is a solo project and the branch-per-change workflow adds unnecessary overhead".[^35] jsse's CI reviewer skips the owner's PRs because "self-reviewing adds no value".[^36] At gastownhall/beads it went the other way once other people shared the branch: the project moved crew agents from pushing to main to PRs because "Gas City… expects a standard PR-based workflow".[^37] Chapter [17](17-alone-or-in-a-team.md) owns this.

### Vendors, credits and harnesses change

Some drops had nothing to do with the practice itself. jsse switched implementers because "Codex is currently out of usage credits and blocks every run it's assigned".[^38] MrLesk/Backlog.md removed vendor-specific instruction files because "Coding agents now read AGENTS.md natively".[^39] the-anchor removed a review workflow that had no API key and "put a red check against work that had actually passed CI"; all 51 requests to it had failed.[^40]

### The phase ended

Some practices did their job. zudolab/zudo-doc retired a parity harness that had filed 745 regression issues, because it was "obsolete after the cutover".[^41] tsz retired its ownership lanes as "built for a launch phase that is over".[^42] This is the benign case, and the evidence rarely lets a reader tell a finished phase from fatigue.

### A measurement said no

A minority of drops followed a measurement. williamblair333/Uncle-J-s-Refinery replaced a memory store after measuring recall@5 = 0.18.[^43] no-mistakes retired a review pre-brief whose "candidate-generation recall against finding locations is 1/98".[^44] PIsberg/llm-fw parked a Spec Kit feature measured at "about 0.5% of the input bill at most".[^45] rakazo moved a design guide into a skill after, by the owner's own trial, agents opened it in 0 of 18 runs.[^46]

## What arrived late, after pain

In several repositories, protective controls arrived only after loss, often repeated:

- Uncle-J added branch protection after five force-reset losses.[^47]
- asupersync banned branches and worktrees after "cleaning up 21 local branches, 56 remote branches, and 53 worktrees"; frankensqlite, by the same owner, did the same after 357 worktrees with stranded work.[^48]
- Smana/cloud-native-ref went the opposite way after a wrong-PR incident, requiring a worktree per task.[^49]
- Murmur wrote release-gate lessons after v1.2.0 to v1.3.2 shipped broken.[^50]
- bulletbiter99/air-action-sports banned "deferred" language in commits after "A previous session declared M5 closed prematurely".[^51]
- storytold/craft-anything added a duplicate-row check after union merges put rows on main twice.[^52]
- msgvault and sirix adopted changelog fragments after merge conflicts.[^20][^19]

Inferred from these cases: narrow controls added after a specific loss tended to stay, while broad preventive machinery added in advance (graphty's landing systems, Hexalith's seals, Nomi's paperwork gates) tended to go. This is an inference from a handful of repositories, and it has limits. seLe4n's rule against session URLs in commits, added after 609 such commits in March, held from May to July, then came back from August to October (7, 80 and 5 commits).[^53] Project-NEXUS softened its worktree ban about seven weeks after making it.[^54]

## What dropped practices leave behind

Many drops were silent. The files stayed and went on asserting their old state:

- jlevy/squares' generated status still lists 20 research agendas as "active" two months after the last one.[^55]
- skyoxu/lastking replaced per-task decision logs and plans (104 and 100 files, 95 of each with no findings) with one debt register, and left the old files marked `active`.[^56]
- youngbryan97/aura's 53,120-line tracker still calls itself "still actively appended to", though nothing has been appended since September.[^57]
- exponential's CLAUDE.md still tells agents to manage a code-index server removed in April.[^58]
- tsz's ROADMAP still says "CI enforces this" for a PR-body gate deleted on 2026-07-02.[^59]

Inferred: an abandoned practice that nobody retires becomes a source of document drift, and an agent that reads it acts on a false picture. One adopter of the decision-records method reported exactly that: "my agent read an ADR marked 'Proposed', concluded the decision had never been built".[^60] Chapter [08](08-documents-drift-from-code.md) covers the drift; idea [I11](01-underlying-ideas.md) states the pattern.

A few repositories wrote **retirement records**, files or entries that say a practice ended, when and why:

- singlepagestartup/singlepagestartup, when it collapsed 31 vendored command files into a small core set on 2026-03-04, recorded the 12 deleted commands and their replacements in `.claude/REMOVED_COMMANDS.md`.[^61]
- sirix keeps withdrawn spec IDs and superseded wording in `spec/RETIRED.md`, each with a dated maintainer decision and reason.[^62]
- no-mistakes keeps a retired config key as "a parse-only tombstone; do not repurpose it".[^63]
- graphty left githerd's instruction file as a three-line retirement notice (above).[^28]
- zudo-doc wrote "do not re-add one" next to a removed port-kill hook, with the reason.[^64]
- Dicklesworthstone/beads_viewer put dated "Status (2026-09-02): historical …" banners on eight old plans and analyses (one reads "historical plan, superseded by the shipped History view"),[^65] and air-action-sports bannered its M6 batch tracker "Not maintained since M6 closed".[^66]

These are the repositories' own inventions. The evidence does not show what they cost beyond the writing, nothing measures whether they reduce agent mistakes, and banners are prose that can go stale like any other (chapter [08](08-documents-drift-from-code.md) covers banners on dated records).

## Restarts

Some owners did not drop one practice but the whole version: plans, architecture and code together.

- ZeromatterOSS/slug began a "clean restart" on 2026-06-26, steered by one plan, and removed the V1 tree from the root on 2026-06-29. The restart cut its working-notes folder from 133 markdown files to 12. At the study date its current milestone was "partial".[^67]
- wdcossey/Avonic started v2 on an orphan branch on 2026-10-14. Its post-mortem says v1 "does not meet that goal and cannot be incrementally fixed into meeting it".[^68]
- storytold/artcraft reset `main` to a "fresh start" on 2026-09-11 after its backend moved to another repository; the old history shares no merge base with the new.[^69]
- voonhous/crforge tagged its original engine `original-engine-final` and replaced it, because three properties of the game "cut across all of `GameEngine`, so they cannot be reached by fixing one system at a time".[^70]
- tsz has an open draft PR to rewrite the compiler from a clean foundation, with main frozen; chapter [05](05-product-drifts-from-intent.md) tells that case.[^71]

Three of the five (Avonic, crforge and tsz) wrote down why repair could not reach the goal; slug's plan lists the V1 parts not to import without redesign, and artcraft's reset followed its backend's move to another repository. Old working files were mostly left behind rather than carried over (slug's notes went from 133 files to 12; Avonic and artcraft started new histories). What they cost: Avonic discarded v1; crforge removed its old engine in nine PRs on one day and deleted 12 documents with it;[^70] tsz froze its main line. When a restart fails or does not fit, the evidence does not show. What is not known: every restart is under six months old at the study date, and none has yet shown that it avoided the failure that prompted it. For this study, restarts also cut history, so first-commit dates understate how old these projects are (chapter [18](18-limits-of-this-guide.md)).

## Method authors removed what their adopters dropped

The packaged methods show the same curve, and their authors cut the parts adopters had left:

- Agent OS's author dropped `decisions.md` in v1.4.1: "In practice, this was rarely used and didn't help future development".[^72]
- The ai-dev-tasks author removed the per-sub-task process file; in FHFHockey-dev/fhfhockey.com, the adopter's copy of that rule had grown from 51 to 211 lines before it was deleted, though it was restored unchanged two months later.[^73]
- Superpowers' maintainer deleted the method's own 17 plans under `docs/superpowers/plans/`, in which 6 of 630 checkboxes were ticked although the work had shipped; four older plans in `docs/plans/` remain.[^74]
- Beads removed its git-tracked JSONL sync in v0.56.0 (2026-02-23); asupersync had already dropped the auto-syncing tool in January, and gastown deleted the file from git a week later.[^75]
- Compound engineering removed its file-based todos as "a write-mostly queue: reviews produced them, and they rarely got picked up or triaged", and culled its own learnings store from 89 documents to 55.[^76]

Adoption was bursty: 8 of the 10 GSD adopters studied stopped GSD's phase work after anything from a day to about four and a half months while their repositories went on.[^77] Chapter [16](16-packaged-methods-and-practice.md) gives the adopter numbers for every method.

The verified studies describe the same shape from outside. In "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", 67.2% of instruction deaths come in wholesale rewrites, and files regrow faster after a rewrite (+4.8% per commit against +2.8% before).[^78] "Spec-Driven Development as Prescribed and as Practiced" finds that "81.5% of spec files have a single recorded commit", an upper bound on specs written once because, as its authors note, "commit counts understate revision".[^79] "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software" finds 78 of 85 plan files "appeared in one single commit" (66 of the 85 come from one repository), and reads plans as "task-specific records rather than documents that are repeatedly maintained over time".[^80]

## Also dropped

- **Memory stores, for versioned documents.** Uncle-J's measured store (above); uzh-bf/klicker-uzh deleted its tool memories because they "duplicated guidance that `docs/` already owns and carried the stale scanning claims";[^81] EnviousWispr retired 88 built-in memories for versioned knowledge files (author says; the memories were not in the repository).[^82]
- **Per-session handoff files, for one current-state block.** erpvarsha-star/forge-os-trial went from stacked resume blocks to one current RESUME STATE block plus one "PREVIOUS STATE" block;[^83] air-action-sports moved to a single `docs/next-session.md`.[^84] A single block can still go stale: squares' "Current Handoff" still points to next steps under a plan the owner had suspended.[^85]
- **Review bots and vendor integrations**, churned by credits, failures and harness switches: the-anchor's failing review bot (above), squares' review-bot trial that lapsed on billing,[^86] and rakazo's three review bots reordered four times.[^87]
- **Rules against marking commits as model-written**, adopted and later dropped in some repositories; chapter [13](13-cannot-read-everything.md) covers them and chapter [18](18-limits-of-this-guide.md) what they do to measurement.

## The clearest dropped practices

The table below lists 30 drops with a clear date and, where one exists, a stated reason. Quoted reasons are stated in the repository; "Inferred" marks a reader's inference; "not stated" means the evidence found none. The full list is in [../comparison.md](../comparison.md#what-was-tried-and-dropped).

| Repository | Practice | Introduced | Dropped | Stated reason | Replaced by | Citation |
|---|---|---|---|---|---|---|
| [anthropics/claudes-c-compiler](../evidence/anthropics-claudes-c-compiler.md) | README pass-rate scoreboard | 2026-01-23 | 2026-01-27 | "Rewrite README.md as a clean project README" | prose status | `99c9052f` |
| [rue-language/rue](../evidence/rue-language-rue.md) | Hand-written status figures | 2026-07-27 | 2026-08-09 | board regressed to mock data | derivation from the gate | `6c8e2c24e` |
| [pmatos/jsse](../evidence/pmatos-jsse.md) | Manual README pass count | ~2026-01 | 2026-09-02 | 100% conflict rate under parallel PRs | README points to the runner: "Run `uv run python scripts/run-test262.py` for the current pass rate." | https://github.com/pmatos/jsse/pull/572 |
| [bulletbiter99/air-action-sports](../evidence/bulletbiter99-air-action-sports.md) | Hardcoded counts in status docs | throughout | 2026-07-31 | "every docs commit changes it" | a `git log` command | `3d5df1e`, `e6d5876` |
| [tsz-org/tsz](../evidence/tsz-org-tsz.md) | Roadmap claim board, then per-PR claim files | 2026-04-25/26 | 2026-05-14 | "the single most common cause of merge conflicts" | PR body as claim, then lanes | `6bc47943d5`, `6e5d1d2d8b` |
| [aqm857886159/Nomi](../evidence/aqm857886159-Nomi.md) | Committed delivery ledger | 2026-08-27 | 2026-09-02 | aggregate counts cannot merge; ~25 regenerate-only commits | local view | `5f0f8a097`, `dfe2540f2` |
| [sirixdb/sirix](../evidence/sirixdb-sirix.md) | Appending to CHANGELOG.md and LESSONS.md | 2026-03 / 2026-11-14 | 2026-11-23 | "turn each merge into a rebase for every other open pull request" | fragment directories | DEVELOPMENT.md §9 |
| [Runfusion/Fusion](../evidence/Runfusion-Fusion.md) | Task specs and state in git | 2026-03 | 2026-04-12 | "remove local state from git" | database and task documents | `abdcc15d0` |
| [Hexalith/Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md) | Committed evidence packets and validators | 2026-07-25 | 2026-10-23 | "dominates checkout size and Git history" | "proof = tests + CI recorded in the story/spec" | `6a0b6441` |
| [kunchenguid/no-mistakes](../evidence/kunchenguid-no-mistakes.md) | Run evidence on the code branch | 2026-06-06 | 2026-08-11 | "the shipped branch's history is the author's change and nothing else" | orphan evidence branch | `89152aaf` (#714) |
| [Dicklesworthstone/asupersync](../evidence/Dicklesworthstone-asupersync.md) | Auto-syncing `bd` tracker | 2026-01-16 | 2026-01-18 | a `bd sync` commit deleted all source files | `br`, which "NEVER runs git commands automatically" | `33a3084e6` |
| [EmpiricaAI/empirica](../evidence/EmpiricaAI-empirica.md) | Beads as tracker | 2025-12-16 | 2026-01 (formally 2026-11-24) | "5/104 goals linked (4.8%)" | the project's own goals | `5fd54dd3e` |
| [gastownhall/gastown](../evidence/gastownhall-gastown.md) | Issue ledger as JSONL in git | 2025-12-15 | 2026-03-01 | stale file "blocking CI … on all open PRs"; 887 sync commits | Dolt, with a CI guard | `a98299b8` |
| [saurabhav88/EnviousWispr](../evidence/saurabhav88-EnviousWispr.md) | Beads | 2026-03-03 | 2026-04-05 | "solve a coordination problem that teams have" (author says) | GitHub Issues | #134 |
| [AntaresAndBharani/crosstrainingapp](../evidence/AntaresAndBharani-crosstrainingapp.md) | Spec Kit with constitution | 2026-10-22 | 2026-12-06 | not stated | global rules and reviewer; principles kept | https://github.com/AntaresAndBharani/crosstrainingapp/pull/724 |
| [PIsberg/llm-fw](../evidence/PIsberg-llm-fw.md) | Spec Kit with an agent team | 2026-10-17 | 2026-10-19 | feature worth "about 0.5% of the input bill at most" | issue loop | `974d7eb7`; #361 |
| [singlepagestartup/singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md) | Vendored command set | 2026-02-27 | 2026-03-04 | "31 command files … with overlapping responsibilities" | four numbered core commands plus `next` | `d61472797f` |
| [peterjpitcher/the-anchor-management-tools](../evidence/peterjpitcher-the-anchor-management-tools.md) | GSD `.planning/` | 2026-05-18 | 2026-06-28 | "GSD invoked 2× in a month"; "dead letter" | plan mode and `tasks/todo.md` | `tasks/claude-code-audit-report.md` l.13, l.91 |
| [graphty-org/graphty-monorepo](../evidence/graphty-org-graphty-monorepo.md) | githerd daemon | 2026-10-02 | 2026-10-18 | "built to push work through, added its own failures" | loop skills, "no daemons" | `design/decisions/2026-10-18-golden-local-adopted.md` |
| [tsz-org/tsz](../evidence/tsz-org-tsz.md) | Multi-agent campaign protocol | 2026-03-14 | 2026-04-20 | "Collapse the multi-agent campaign coordination layer into one workflow" | one workflow | `4c9be6d7ce` |
| [climate-federation/legoESM](../evidence/climate-federation-legoESM.md) | Loop plugin | 2026-04-08 | 2026-06-12 | Stop hook errored on every stop | never re-enabled | `b92419d15d` |
| [spec-kitty/spec-kitty](../evidence/spec-kitty-spec-kitty.md) | Autonomous agent fleet | 2026-08-25 | 2026-10-19 | not stated ("the fleet is switched off") | operator merges | `docs/development/agent-fleet.md` |
| [aqm857886159/Nomi](../evidence/aqm857886159-Nomi.md) | Blocking documentation gates | 2026-08-27 | 2026-10-01 (advisory) | 28% of red CI, paperwork only | bot repair PR | `3bf56a2bd`; #1421 |
| [hatter6822/seLe4n](../evidence/hatter6822-seLe4n.md) | Hand-written documentation checkers | 2026-02-17 | 2026-10 (second time) | "removed rather than hardened" | review alone | `5ab2d4153` |
| [saurabhav88/EnviousWispr](../evidence/saurabhav88-EnviousWispr.md) | Nightly, drift and post-merge runs | — | 2026-10-13 | "found no confirmed real defect" | pre-push receipt | #3734; #3729 |
| [TeFuirnever/Murmur](../evidence/TeFuirnever-Murmur.md) | Two substantive instruction files | 2026-06-01 | 2026-09-26 | "had drifted in both directions" | AGENTS.md only | `73f13b0` (#428) |
| [Hexalith/Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md) | Second-identity approval | 2026-07 | 2026-09-26 | "With one person, none of these can pass" | solo-maintainer control | `sprint-change-proposal-2026-09-26-solo-maintainer-assurance.md` |
| [jasperfordesq-ai/Project-NEXUS](../evidence/jasperfordesq-ai-Project-NEXUS.md) | Branch per change and PR review | 2026-01 | 2026-04-16 | "this is a solo project and the branch-per-change workflow adds unnecessary overhead" | CI on main, deploy verifier, agent review | `f4f9ef4cf` |
| [williamblair333/Uncle-J-s-Refinery](../evidence/williamblair333-Uncle-J-s-Refinery.md) | Memory store | — | 2026-06 | recall@5 = 0.18 | another memory tool | PR #44 |
| [zudolab/zudo-doc](../evidence/zudolab-zudo-doc.md) | Parity harness filing regression issues | ~2026-04-29 | 2026-05-25 | "obsolete after the cutover" | a parity hash gate | `4f497efb9` |

## What the dropping teaches

Each point below rests on several independent repositories and has limits. None is a rule.

- **A practice lasted while something that already runs read or produced its output** (rakazo, beads, rue, the-anchor). Limit: Hexalith's evidence and Nomi's ledger had readers and still went, because their upkeep outgrew the change rate. Idea [I4](01-underlying-ideas.md) states the general form.
- **Status computed from something that changes anyway outlived status typed by hand** (rue, jsse, air-action-sports). Limit: computed numbers die too. aura's generated progress page has read 0.00% certified since 2026-10-25,[^88] and squares' generated status still shows dormant work as active. Computing removes the copying, not the question of whether the number measures the right thing (idea [I1](01-underlying-ideas.md)).
- **Under parallel agents, a file every change edits gave way to per-item or derived forms** (jsse, tsz, Nomi, sirix, msgvault). Limit: serial work shows no such pressure, and klicker-uzh re-added an ADR index six days after removing it for conflicts[^89] (idea [I9](01-underlying-ideas.md)).
- **Machinery added to manage agents became its own failure source, and the replacement was fewer layers, not none** (graphty, tsz, asupersync, gastown, Fusion). Limit: "simpler held" is observed over weeks, not years.
- **Team-shaped controls were dropped by solo owners** (Hexalith, Project-NEXUS, jsse); gastownhall/beads added one when others shared the branch. Limit: Uncle-J, a solo project, added branch protection after losing work, and wordcraft, a multi-contributor project, moved merging from humans to a bot in December, after its roadmap had recorded "Owner review is the bottleneck" (Inferred: the two are connected; the roadmap does not say so).[^90] Inferred: the deciding variable may be who pays for review, not team size alone.
- **Many drops were silent, and the files kept speaking**; in the cases seen, protection came after loss (ideas [I7](01-underlying-ideas.md) and [I11](01-underlying-ideas.md)).

Questions that follow, without being rules: what reads this file, and on what trigger? When I stop feeding this practice, what will its files go on saying? Is this a second copy of something that already has a home?

What the dropping does not teach is that a practice is wrong because a repository dropped it. Chapter [16](16-packaged-methods-and-practice.md) shows the same method kept by some adopters and dropped by others, and some drops mean only that the phase a practice served had ended.

## Where the evidence disagrees or is thin

- **Open disagreements.** The drops above show one side of three disputes that other chapters state in full: whether gates should only increase (chapter [13](13-cannot-read-everything.md)), whether documentation should be tested at all (chapter [08](08-documents-drift-from-code.md)), and whether parallel agents should work in worktrees or in one checkout (chapter [12](12-work-badly-sized-or-handed-out.md)).
- **Reasons are mostly missing.** The analysis behind this chapter counted 109 lines in the repositories' "tried and abandoned" records that say "not stated" or similar, and 152 that rely on a reader's inference. The commit that drops a practice often says only "remove X" (Hexalith's "Remove BMAD" is one).[^91]
- **Dropped or dormant.** Many entries are practices that stopped being updated without being removed (squares' agendas; llm-fw's PLAN-1.0, last updated 2026-11-09).[^92] A practice that resumes months later would look abandoned in a shorter window.
- **Invisible practices.** Gitignored and private practices cannot be seen; EnviousWispr's CLAUDE.md has been untracked since 2026-03-03 and continues only locally, so several of its drops rest on what the author says.[^93]
- **Non-independent samples.** The storytold organisation contributes 15 repository evidence files plus an organisation survey, and one decision repeated across them; the four Dicklesworthstone repositories share suite-wide rules (hosted CI dropped, worktrees banned). Each counts as one source here.
- **Short histories.** Several repositories span weeks; every restart is under six months old.
- **Seen once.** The measured memory-store failure (Uncle-J), the reviewer-session defect (no-mistakes),[^94] the 0-of-18 design-guide runs (rakazo, the author's trial) and the four-hour feature map are each one repository's experience.
- **No comparison and no direct study.** Nothing contrasts repositories that kept a practice with ones that dropped it under similar conditions, and no verified study tests the abandonment of management practices directly.

## Related chapters

- [01 Ideas that recur](01-underlying-ideas.md): I1, I4, I7, I9 and I11 state the general forms of the patterns here.
- [02 I cannot tell what is done](02-cannot-tell-what-is-done.md): hand-kept status and what replaced it.
- [03 Things I put off disappear](03-deferred-things-vanish.md): tracker swaps and bulk closes as loss points.
- [04 Over months I lose the thread](04-losing-the-thread.md): the owner's attention, which graphty's machinery consumed.
- [08 The documents say things the code no longer does](08-documents-drift-from-code.md): residue from silent drops as document drift, and rakazo's map after its check became a report.
- [09 There is a new document for everything](09-a-new-file-for-everything.md): machine output and archives.
- [10 The instruction file keeps growing](10-instructions-keep-growing.md): instruction copies collapsed and logs moved out.
- [12 Work is the wrong size, duplicated, or lost](12-work-badly-sized-or-handed-out.md): files every change edits, and worktree bans.
- [13 I cannot read everything](13-cannot-read-everything.md): gates demoted and what trust moved to.
- [16 Packaged methods and practice](16-packaged-methods-and-practice.md): adopter numbers for every method.
- [17 Working alone or inside a team](17-alone-or-in-a-team.md): team controls added and dropped.

## Evidence

- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md)
- [evidence/rue-language-rue.md](../evidence/rue-language-rue.md)
- [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md)
- [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md)
- [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md)
- [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md)
- [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md)
- [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md)
- [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md)
- [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md)
- [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md)
- [evidence/storytold-craft-anything.md](../evidence/storytold-craft-anything.md)
- [evidence/storytold-artcraft.md](../evidence/storytold-artcraft.md)
- [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md)
- [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md)
- [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md)
- [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md)
- [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md)
- [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md)
- [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md)
- [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md)
- [evidence/jlevy-squares.md](../evidence/jlevy-squares.md)
- [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md)
- [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md)
- [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md)
- [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md)
- [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md)
- [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md)
- [evidence/methods/agent-os.md](../evidence/methods/agent-os.md), [ai-dev-tasks.md](../evidence/methods/ai-dev-tasks.md), [superpowers.md](../evidence/methods/superpowers.md), [beads.md](../evidence/methods/beads.md), [compound-engineering.md](../evidence/methods/compound-engineering.md), [gsd.md](../evidence/methods/gsd.md), [decision-records.md](../evidence/methods/decision-records.md)
- [evidence/literature.md](../evidence/literature.md)

## Notes

[^1]: anthropics/claudes-c-compiler, `26f6f8b2`; `99c9052f` ("Rewrite README.md as a clean project README"); see [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md).
[^2]: rue-language/rue, `7da7173a5`; `6c8e2c24e`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^3]: pmatos/jsse, https://github.com/pmatos/jsse/pull/572; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^4]: tsz-org/tsz, `6bc47943d5` (body); `6e5d1d2d8b` (951 claim files); see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^5]: Hexalith/Hexalith.EventStore, `spec-evidence-storage-simplification.md`; `6a0b6441`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^6]: kunchenguid/no-mistakes, `89152aaf` (#714); VISION line 62; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^7]: Dicklesworthstone/asupersync, `d2488d5`; `33a3084e6` ("Restore source files after bd sync accident"); `28acb3473`; `AGENTS.md` line 1085; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^8]: Runfusion/Fusion, `b9ec794f4` → `5301e16ff`; `43456664c` (FN-6331); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^9]: rue-language/rue, `df00038c0`; `a0dea9bcd`; `3a417999f`; `df2994c8b`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^10]: nick-boey/Homespun, `5c45a0a9`; `17d5228a` (#773); see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
[^11]: peterjpitcher/the-anchor-management-tools, `tasks/claude-code-audit-report.md` l.13, l.91, l.110; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^12]: tsz-org/tsz, `4c9be6d7ce`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^13]: elie222/rakazo, `5adab7f46`; `fe072f021`; #4776 body; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^14]: elie222/rakazo, `scripts/feature-map/feature-map.mjs` (history: 49 missing at `da6a40353`, 2026-11-29; 46 at `130397e50`; 0 from `70c2c33f8`, 2026-12-04); `130397e50` (#7246, 2026-11-30, when the check became a report); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^15]: gastownhall/beads, `187ba85f3`; `release-gates/`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^16]: rue-language/rue, `b71a5bdf7`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^17]: peterjpitcher/the-anchor-management-tools, `tasks/claude-code-audit-report.md` l.99; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^18]: aqm857886159/Nomi, `5f0f8a097`; `dfe2540f2`; build-delivery-ledger.mjs header; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^19]: sirixdb/sirix, DEVELOPMENT.md §9 (lines 385-428); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^20]: kenn-io/msgvault, `5ebd5f34`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^21]: hatter6822/seLe4n, `80b2c2bb5`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^22]: TeFuirnever/Murmur, `73f13b0` (#428); see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^23]: storytold/craft-contrib, RFC-0072 L21-26; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^24]: gastownhall/gastown, `a26928d1`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^25]: Runfusion/Fusion, `scripts/check-file-claimed.mjs`; `1e7f510ee`; `AGENTS.md` line 159; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^26]: climate-federation/legoESM, `b92419d15d`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^27]: graphty-org/graphty-monorepo, `.mergify.yml` 66dbb15405; githerd f02e6960c8; `design/decisions/2026-10-18-golden-local-adopted.md`; `2026-10-25-channels-pipeline-adopted.md`; 0c011ef28f; d99cdf5060; `budgets-and-trust.md` table; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^28]: graphty-org/graphty-monorepo, `githerd/CLAUDE.md`; `.claude/skills/issue-round/SKILL.md` @HEAD (`5b94799509190adac408d83f2e042de873bc60f9`); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^29]: graphty-org/graphty-monorepo, `.claude/skills/issue-round/SKILL.md` (Known situations); #9136; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^30]: aqm857886159/Nomi, `3bf56a2bd`; docs-autosync.yml@af44312 header; `docs/audit/2026-10-01-gate-ledger.md`@af44312; #1421; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^31]: hatter6822/seLe4n, `6630c7d44`; `be256a6ec`; `5ab2d4153`; `1c254f3b1`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^32]: saurabhav88/EnviousWispr, #3734; #3729; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^33]: exponential-im/exponential, `pr-agent-automerge.yml` header; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^34]: Hexalith/Hexalith.EventStore, `sprint-change-proposal-2026-09-26-solo-maintainer-assurance.md`; `sprint-change-proposal-2026-11-29.md` §1; `0eaa531a`; issue #410; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^35]: jasperfordesq-ai/Project-NEXUS, `f4f9ef4cf`; `AGENTS.md` line 576; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^36]: pmatos/jsse, `.github/workflows/claude-code-review.yml` line 34 (since #639); see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^37]: gastownhall/beads, `db7698956`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^38]: pmatos/jsse, https://github.com/pmatos/jsse/pull/594; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^39]: MrLesk/Backlog.md, BACK-896; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^40]: peterjpitcher/the-anchor-management-tools, `862067165`; `85a465518`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^41]: zudolab/zudo-doc, epic #510; `4f497efb9`; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^42]: tsz-org/tsz, `97689e3edc`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^43]: williamblair333/Uncle-J-s-Refinery, PR #44; PR #49; PRs #53–#63; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^44]: kunchenguid/no-mistakes, `d66e3b3` (#1165); see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^45]: PIsberg/llm-fw, `974d7eb7`; https://github.com/PIsberg/llm-fw/issues/361 (closing comment); PR #392; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^46]: elie222/rakazo, `2ba72e370` message (#7773); the trial is the owner's and is not in the repository; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^47]: williamblair333/Uncle-J-s-Refinery, PR #108; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^48]: Dicklesworthstone/asupersync, `572406e18`; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md). Dicklesworthstone/frankensqlite, AGENTS.md lines 71-84; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^49]: Smana/cloud-native-ref, `cf8ed6a9b`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^50]: TeFuirnever/Murmur, release-gate lessons (L7), 2026-08-16; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^51]: bulletbiter99/air-action-sports, `dc65032`; `docs/m5-rework-prompt.md` @f674074 rule 6; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^52]: storytold/craft-anything, `850a7062` (#1317); `docs/pitfalls.md` lines 59–63; see [evidence/storytold-craft-anything.md](../evidence/storytold-craft-anything.md).
[^53]: hatter6822/seLe4n, `d47221887`; monthly counts of commits carrying session URLs; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^54]: jasperfordesq-ai/Project-NEXUS, `0981855dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^55]: jlevy/squares, SYNOPSIS.md@06756c7 (CURRENT-RESEARCH-STATUS block); see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^56]: skyoxu/lastking, PR #115; `docs/technical-debt.md`; see [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md).
[^57]: youngbryan97/aura, `docs/AURA_EXECUTION_TRACKER.md` line 6; docs/AURA_1_0_MASTER_TODO.md; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^58]: exponential-im/exponential, CLAUDE.md lines 579-600; `559abd71`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^59]: tsz-org/tsz, `e7f30b4ba0`; `5a1aa359de`; ROADMAP.md line 157; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^60]: decision records (packaged method), https://github.com/mattpocock/skills/issues/822; see [evidence/methods/decision-records.md](../evidence/methods/decision-records.md).
[^61]: singlepagestartup/singlepagestartup, `9475009193`; `d61472797f`; `.claude/REMOVED_COMMANDS.md`; `2026-03-02-DEVFLOW-linear-cycles-research.md`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^62]: sirixdb/sirix, spec/RETIRED.md (for example FMT-213; CONV-103 row); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^63]: kunchenguid/no-mistakes, AGENTS.md line 58; `internal/config/config.go:341-349, 1551-1556`; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^64]: zudolab/zudo-doc, `1039ad16a`; CLAUDE.md:37; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^65]: Dicklesworthstone/beads_viewer, `fa67c048` (8 banners in an 11-file commit); see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^66]: bulletbiter99/air-action-sports, `docs/m6-batch-tracker.md` banner; `98204e9`; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^67]: ZeromatterOSS/slug, `thoughts/shared/plans/2026-06-26-slug-v2-clean-restart.md` (`c4e73a5f9`; lines 15-28); `62d63209e`; see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md).
[^68]: wdcossey/Avonic, `4abf4e8a`; `docs/LESSONS_LEARNED.md` l.6-8; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^69]: storytold/artcraft, `origin/main-historical` (tip `4c890b790c`); `0004726a36`; see [evidence/storytold-artcraft.md](../evidence/storytold-artcraft.md).
[^70]: voonhous/crforge, PR #42; `8e9e404a` (#438); tag `original-engine-final`; PRs #426, #427, #428, #429, #431, #432, #436, #438 and #439 (2026-10-08); `47da3f6c` (12 docs deleted); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^71]: tsz-org/tsz, https://github.com/tsz-org/tsz/pull/17847 (draft); `153b25adb3`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^72]: Agent OS (packaged method), `CHANGELOG.md@e892e61` lines 228-230; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^73]: AI dev tasks (packaged method), `692b95b`; FHFHockey-dev/fhfhockey.com `34b2518d`, `0f2658b4`, `d75f8f91` (restored 2026-10-09); see [evidence/methods/ai-dev-tasks.md](../evidence/methods/ai-dev-tasks.md).
[^74]: Superpowers (packaged method), `9f4bd1b`; `boxes.sh` at `9f4bd1b^` (6 ticked, 624 open); `docs/plans/` at `22f0b463` (four plans); see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^75]: Beads (packaged method), CHANGELOG l.12500 (v0.56.0); see [evidence/methods/beads.md](../evidence/methods/beads.md). Dicklesworthstone/asupersync, `33a3084e6`, `28acb3473`; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md). gastownhall/gastown, `a98299b8`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^76]: Compound engineering (packaged method), https://github.com/EveryInc/compound-engineering-plugin/pull/635; #1625; see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md).
[^77]: GSD (packaged method), adopter table; see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^78]: "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095; see [evidence/literature.md](../evidence/literature.md), study 1.
[^79]: "Spec-Driven Development as Prescribed and as Practiced", arXiv 2608.25202; see [evidence/literature.md](../evidence/literature.md), study 6.
[^80]: "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software", arXiv 2608.04661; see [evidence/literature.md](../evidence/literature.md), study 23.
[^81]: uzh-bf/klicker-uzh, `41adeb1a4` (#4867); `51b0ed152` (#5924); see [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md).
[^82]: saurabhav88/EnviousWispr, blog posts `website/src/content/blog/building-commercial-software-solo-with-claude-code.md` (88 memories, March) and `website/src/content/blog/claude-code-system-june-2026.md` (memory retired, June) (author says); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^83]: erpvarsha-star/forge-os-trial, `30f3c34` (RESUME STATE adopted); `40fc4cb` (current-plus-previous layout); `PENDING.md` lines 1 and 30; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^84]: bulletbiter99/air-action-sports, `98204e9`; `docs/next-session.md`; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^85]: jlevy/squares, SYNOPSIS line 2255; `docs/project/specs/future/plan-2026-10-10-n17-eight-hour-proof-block.md`@06756c7 lines 1–20; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^86]: jlevy/squares, https://github.com/jlevy/squares/pull/1170 ("trial has ended" notice); see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^87]: elie222/rakazo, `.github/workflows/review-bot.yml` (f53620589; 70459759b); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^88]: youngbryan97/aura, `docs/AURA_PROGRESS.md`; `artifacts/reqproof`; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^89]: uzh-bf/klicker-uzh, #5450; `c8411c567` (#5460); see [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md).
[^90]: storytold/wordcraft, docs/roadmap.md line 28 (Current focus, 2026-11-28); December merge commits by autocraft-bot; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^91]: Hexalith/Hexalith.EventStore, `549c3556`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^92]: PIsberg/llm-fw, `docs/plans/PLAN-1.0.md` (`7b6431f0`; last update `ea14131b`); see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^93]: saurabhav88/EnviousWispr, `54152521`; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^94]: kunchenguid/no-mistakes, `f2538db8` (#634); see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
