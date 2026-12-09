# I cannot tell what is done or where the project stands

This chapter is about the written answer to "what is done, and what is left": plan checkboxes, status pages, tracker fields, dashboards and changelogs. In almost every repository studied, that answer drifts away from the product. The chapter shows what the drift looks like, why it happens, and what people did to keep a status true, at what cost. Getting back into a project after a break is in [04](04-losing-the-thread.md); checking the whole product against what the owner wanted is in [14](14-from-wishes-to-checklists.md).

## How to recognise it

- **Boxes never ticked on work that shipped.** 2389-research/orrery has 0 ticked boxes against 854 unticked across 27 plan files.[^1] peterjpitcher/the-anchor-management-tools has 0 of 2,322 ticked in its Superpowers plans.[^2]
- **"Done" on work that is not done.** bulletbiter99/air-action-sports recorded its Stripe live cutover as "DONE 2026-06-02 but production was actually still in Stripe TEST mode".[^3] In Runfusion/Fusion, "a board audit found 14 tasks marked Done but missing from `main`".[^4]
- **A "where it stands" line that stopped.** PIsberg/llm-fw's plan still names 0.9.6 as the latest release, three releases later, and calls two closed issues open.[^5]
- **"In progress" items nobody is working on.** quarto-dev/q2 has 182 strands `in_progress`, 112 untouched for more than 30 days, four months after an audit cut the count from 55 to 3.[^6]
- **Several pages, several numbers.** storytold/photocraft gives its count of missing tools as 15, 12, 14, 12 and 0 in different files.[^7]
- **Everything closed, the product still short.** Dicklesworthstone/beads_viewer read "541/541 beads closed, 0 open" when an audit found 39 gaps.[^8]

People in this state say things like "The plan says done, but it is not in main", "Every page gives a different number", or "All the tasks are closed, and it still does not work".

## Why it happens

**Status is written as a separate act, after the event.** A tick, a `Status:` line or a tracker field has to be edited after the merge or decision, and nothing fires at that moment. The reader of the-anchor-management-tools notes that "the moment work lands through another branch or a later session, the old checklist is not revisited".[^9] In singlepagestartup/singlepagestartup the files "go stale at the last agent step, because closing happens by a human click that triggers no agent".[^10] Two verified studies find plans and specs mostly written once: "Most plan files ( n=78 ) appeared in one single commit"; "81.5% of spec files have a single recorded commit".[^11]

**The one who did the work writes the status.** In air-action-sports, its reader notes, "the status doc is written by the same agent whose claims it records".[^3] In MrLesk/Backlog.md, "'Done' in a task file means the agent checked its own boxes".[^12] A retro in rvdbreemen/OTGW-firmware found "17 of 41 close proposals refuted".[^13] A verified survey found developers often met agents "claiming completion while parts were missing or broken (41%)".[^14] This is idea I2 in [01](01-underlying-ideas.md).

**What gets counted is a proxy.** Closed tasks count filed paperwork. FHFHockey-dev/fhfhockey.com's reader concluded that "checkbox totals measured paperwork agreement, not product state".[^15] jasperfordesq-ai/Project-NEXUS had "2,027 passing tests" while a member could not write a post.[^16]

**Copies and parallel writers.** The same number lives in several files, each edited by a different change (idea I5). Under parallel agents one status line becomes a collision point: pmatos/jsse measured that "any two concurrent PRs conflict on that line 100% of the time" (idea I9; mechanics in [12](12-work-badly-sized-or-handed-out.md)).[^17]

**Attention moves on.** A status artefact lasts as long as the push that feeds it (idea I11). Smana/cloud-native-ref's programme table was kept for about eight days; llm-fw's plan had 48 revisions in 16 days, then stopped.[^18][^5]

**The true status moves where the reader is not.** Boards in databases stay current while committed files go stale. Fusion's reader found that from git alone there is no answer to where the project stands.[^19]

## What people do about it

Idea I1 in [01](01-underlying-ideas.md) states the pattern: status that is measured or derived stays true; status written as a separate act decays.

### A hand-written "where it stands" page, or plan checkboxes

**The idea.** Someone edits a page, a status column or a plan's `- [ ]` boxes to say what is done.

**In real repositories.** Besides orrery and the-anchor, storytold/vectorcraft's headline, "~170–270 h" to beta, read the same on six dates across about 20,000 commits.[^20] The Superpowers method writes boxes "for tracking" that its executors never tick; an open issue acknowledges it and a draft fix is unmerged.[^2] It held where one driver kept a narrow fact checked at each write:

- zudolab/zudo-doc keeps a receipt on line 3 of CLAUDE.md, "verified 2026-12-09 against the package manifests, `pnpm-lock.yaml` and npm"; the versions it names matched `package.json` at HEAD.[^21]
- smsharma/clax keeps a one-line `## Status:` over dated CHANGELOG entries, the newest saying what was "Not re-measured".[^22]
- lraulin/planner's frozen specs hold 1,849 checked of 1,906 boxes, forced by a freeze step. Even so, a catch-up commit found "Six had every acceptance box met and were only never closed".[^23]

**Over time.** Mostly frozen or dropped. kenn-io/msgvault's "Implementation Status" section was updated once between 2026-01-28 and 2026-09-08, then removed.[^24] storytold/wordcraft dropped its rule that "Every PR updates the progress docs and bumps their status lines"; the share of mainline commits touching ROADMAP.md fell from 37.5% to 7.1%.[^25]

**What it costs.** Cheap to write, costly to keep alive: 47% of vectorcraft's non-merge commits touch `docs/`, `ROADMAP.md` or `README.md`.[^20] Left to decay, it costs a false signal someone acts on.

**When it fails.** When the page carries estimates rather than facts checkable at the moment of writing, when work lands through another branch or session, and when the worker ticks its own box. jsse had a hand-written "Runtime Core 🟡 ~30%" next to a measured "91,572 / 91,986 (99.55%)".[^26] A verified study saw interrupted work "resumed from the task checkboxes and the logs".[^27] Inferred from both: a checkbox serves as a resume point inside one run, not as status across weeks.

### Plans as dated records, with status kept somewhere else

**The idea.** Plans record what was intended on their date and are never updated; "done" comes from git, the tracker or tests.

**In real repositories.** Smana: a merged plan "is **not** updated when the repository moves around it — a 2026-08 plan citing a 2026-09 path would be a retcon".[^18] msgvault: "Do not infer completion or approval from a plan's existence or checkboxes."[^24] graphty-org/graphty-monorepo added "Status: historical record" lines after AI-review issues found design pages calling shipped features "proposals or not built".[^28] The compound engineering method: "Progress is derived, not stored."[^29] All kept at HEAD.

**What it costs and when it fails.** It removes a lying document without answering the question. Smana has no current status page for its core platform; msgvault's status is spread over about 24 roadmap issues and 144 open issues.[^18][^24] It strands follow-ups written inside plans: planner's frozen plans hold 405 follow-up bullets, 15 marked done or superseded (see [03](03-deferred-things-vanish.md)).[^23] It works only paired with a surface that is current.

### Tracker status fields, read as the worker's claim

Trackers answer "where do we stand" with a query over item states, but the agent that did the work writes the states. q2's stale `in_progress` strands show it, as do Backlog.md's own Done tasks, among them 2.0 tasks whose definition of done says "bun run check:types passes" while CI's type check fails on `main`.[^6][^12] jeffreyp/goread2's tracker is accurate at HEAD, with a maintainer who closes most items personally; that case was seen once.[^30] Trackers as stores are in [03](03-deferred-things-vanish.md), and the packaged trackers in [16](16-packaged-methods-and-practice.md).

### The event that makes it true changes the status

**The idea.** Status flips when the fact happens (a merge, sub-issues closing), so nobody has to remember a follow-up edit.

**In real repositories.** exponential-im/exponential's merge hook "ticks a scope's requirements because that scope's PR merged into main green -- i.e. verified-shipped, not merely written".[^31] jsse reads epics from sub-issue states: epic #1214 closed with 0 of 86 body boxes ticked and 100 of 100 sub-issues completed.[^26] q2's epic lanes regenerate a status page on every landing, "correct by construction" for the three epics run that way.[^32] After its lost-work incident Fusion added landing evidence and a post-merge evidence gate.[^4]

**Over time and cost.** exponential's hooks are in use, but its tracker token kept failing (39 of the last 100 auth-canary runs).[^31] Fusion's gate needed about 30 more commits within a month, and an issue found it "unreachable by construction" (0 of 14 tasks ever got a result).[^33]

**When it fails.** When one item is not one merge: "If a scope ever spans multiple PRs, the FIRST of them to merge ticks the whole scope and over-claims", and 15 of exponential's last 30 merges matched no ticket.[^31] A merge is not working software either; tasks-axi marks a task `merged` whenever a PR link is present.[^34]

### A view generated from records, refused when stale

**The idea.** A script renders the status page from code, gate output or records, and CI fails when the committed view does not match.

**In real repositories.** rue-language/rue's board "carried five [hand-written numbers] for twelve days, reporting `example · commit 1234` and a green `640 / 640`". Its old generator was "a second implementation of the coverage rule" that "could only ever report 100%; it did, while three normative rules were uncovered". Since `6c8e2c24e` the board reads the JSON the gate fails on, and showed 798 / 801: "A figure that cannot be computed is absent, never guessed."[^35] The storytold apps generate parity checklists checked in CI; in one, the hand-written ROADMAP says 281 / 296 and the generated list 282 / 296.[^36] The GSD method made the same move against "hand-maintained prose that drifts from ground truth".[^37]

**Over time and cost.** rue's board is in use. youngbryan97/aura's generated percentage went 0.00% → 2.23% → 7.19% → 0.00% and is stale.[^38] photocraft has 390 commits to its scorecard and PRs whose "only failure is the scorecard staleness test".[^7]

**When it fails.** The check proves the file matches its sources, "not that the sources are true"; photocraft's performance rows still show a "contended baseline" because the nightly refresh succeeded in 19 of 82 runs.[^7] A generator can be a second, wrong implementation, as rue's was. Derived status is as honest as its checker, often written by the same agents (the I1 against I2 tension in [01](01-underlying-ideas.md)).

### Meters against an outside reference, with a denominator that cannot quietly move

**The idea.** "Done" means matching something the agents did not write: a conformance suite, a reference implementation, recordings of real runs. The count is reported, and any change in it is visible.

**In real repositories.** voonhous/crforge, a battle simulator for a mobile game, shows the whole arc.

- **The hand tracker.** In March `docs/card_tracker.md` said "**109 Done / 12 Partial / 13 Missing**", later 113 DONE, often ticked by the commit that built the card ("... and mark as DONE").[^39]
- **What it hid.** In September a per-class ledger started at "1 PARTIAL (FormationHelper) and 137 GUESS". The engine was "written from observation and a reference port, which the fidelity ledger listed almost entirely as a guess". It was replaced, not repaired; the tracker went with it on 2026-10-08.[^39]
- **The replacement.** Each recorded battle's outcome sits in `conformance/reference-expectations/<version>.json`: "The test fails when any case's outcome changes, a case that newly matches included, so every gain and every regression shows up as a reviewed diff of that file." A coverage score runs over tens of thousands of real battles after each merge.[^40] Goldens that were the simulator's own output were deleted: "None of these goldens is a recording of the game".[^41]
- **The cost.** 623 lines of CI with eight jobs, a private data repository and dataset, and a bot branch with 333 commits.[^40]
- **Where it broke.** When a data version left the supported set, 70 refused battles left with it and survive only as prose. Open work sits in a queue outside the repository. The per-class ledger stopped being kept: 91 of 264 battle files carry no annotation.[^40]

In jsse, the test262 pass list is read from `origin/main` and the runner "exits non-zero for baseline regressions"; the measured line stayed right while hand estimates rotted. After 100% in March, test262 "no longer says what remains", so new references were added per area.[^26] tsz-org/tsz reached 100% conformance with a dashboard covering 39 of 69 corpus rows ([05](05-product-drifts-from-intent.md)).[^42]

**When it fails or does not apply.** When the reference covers less than the goal, when items leave the denominator, when the meter hits 100%, and when no outside reference exists, as in most product applications. It suits re-implementations of recordable behaviour: compilers, interpreters, games, protocols, ports. References as grounds for trust are in [13](13-cannot-read-everything.md).

### Remaining work as a shrink-only count

Where remaining work is countable in code, a check stores the count and fails CI if it rises, and the count is the status. Fusion drove a census from 854 sites to 0 in a month; in the-anchor a guard test says "the baseline may only go down".[^43][^44] It covers only what can be counted. Mechanics and failure modes are in [07](07-a-fix-keeps-coming-back.md).

### A fixed list of obligations, each with a verdict

A closed list of what "done" means, each row with a verdict and evidence, keeps the denominator from drifting. Project-NEXUS froze a ledger of 250 rows ("Reserves exhausted in a tier is an owner escalation, never a silent re-cut"), yet its score went 712 → 598 → 653 → 355 → 270 in twelve days across five rubrics.[^16] Whole-product versions are in [14](14-from-wishes-to-checklists.md).

### Levels of done, and evidence to close

**The idea.** A vocabulary keeps written, merged, verified and live apart, and an item closes only with evidence someone else can check.

**In real repositories.** FHFHockey: "No checkbox, source file, local test or accepted mock establishes live product completion."[^45] air-action-sports' board had separate "sandbox verify" and "live verify" columns.[^46] Dicklesworthstone/asupersync: "Closure comes from an independent verifier citing green evidence bound to an exact revision".[^47] OTGW: report the commit hash "taken after the command returned ... Never report from the plan."[^48] wdcossey/Avonic: "`Status: done` means that's been done, not that there are no gaps".[^49]

**Over time and cost.** Added after a false "done" was found, then slipping, at the price of longer records. asupersync's bare close reasons fell from 1,671 of 3,363 in February to 0 in September, then rose to 54 of 291 in October.[^47]

**When it fails.** When evidence is a free string (EmpiricaAI/empirica: "Nothing parses or verifies it") or self-attested (Hexalith/Hexalith.EventStore: "3/3 is not three-party review").[^50][^51] Honest levels can also hide progress: in sirixdb/sirix, 1 requirement is `enforced` and 141 `partial`, which "shows how honest the evidence is, not how far the product has got".[^52]

### Periodic independent audits

Agents that did not do the work re-check each "done" against code and running behaviour. FHFHockey's audit verified about 59% of some 627 sampled done rows, warning that its risk-chosen sample "overstates the error rate".[^15] Audits find false "done" more often than anything else, but they are costly snapshots and their verdicts swing. [14](14-from-wishes-to-checklists.md) owns them.

### Per-item status files under parallel work

Each item writes its own status line and a roll-up joins them. Avonic does this per component and warns that "a recently finished control may be missing" from the table; the reader found its 62 components consistent at HEAD.[^49] The storytold organisation decided on fragment files but had not implemented them in the apps sampled.[^36] Mechanics are in [12](12-work-badly-sized-or-handed-out.md).

### Live status in forge issues, a dashboard or a status app

**The idea.** Status is read from a running tool instead of a document.

**In real repositories.** storytold/wordcraft's epic #7671 tracks 42 sub-issues, "Last checked against live PR state: 2026-11-30".[^53] The forge-kept states stayed true while hand-edited bodies drifted: msgvault's roadmap issue said "Ready to merge" after all 13 of its PRs closed unmerged.[^24] storytold/craft-repo-status-app shows a freshness pill (`FRESH`, `REFRESHING`, `STALE`) so that stale data is not taken for current, and its reader infers it tracks "repository activity and PR readiness, not product completeness"; its last commit on `main` was 2026-11-15.[^54] graphty's automated round "reported an empty queue while 33 open bugs were unclaimed".[^55]

**What it costs and when it fails.** Building the tool, and visibility. Fusion's board, exponential's hosted app and singlepagestartup's GitHub Project hold the current state while the repository shows stale files.[^19][^31][^10] This is the trade-off stated in [01](01-underlying-ideas.md): status moved out of the shared tree gets fresher, and other people and agents can no longer read or check it. goread2 keeps its tracker in a database and commits an export "for visibility", a middle path seen once.[^30]

### Reading the changelog as the status

A per-change or per-release record of shipped work stands in for status. Aider-AI/aider's `HISTORY.md` is drafted by a model from `git log` since the last tag; universaltill/universal-till refuses a release without notes; Project-NEXUS requires an entry per change.[^56][^57][^58] The cost is size: NEXUS's changelog is 4 MB, "too large to read as a status view".[^58] It answers what shipped, not what remains; aider's reader calls it "a record of what was done, not of what remains".[^56]

### One entry point that says where things stand

A block or command a fresh session reads first. Written by the session that is ending, it goes stale like any page: air-action-sports' START HERE block still says "NO PR has been opened" for a branch merged as PR #427, and now warns "do not trust a number written here".[^3] kunchenguid/firstmate's `/bearings` instead renders from one deterministic command and forbids composing state from prose.[^59] How the owner uses it is in [04](04-losing-the-thread.md).

## Where the evidence disagrees or is thin

**Should plans carry status at all?** Smana, msgvault, graphty and compound engineering say no.[^18][^24][^28][^29] q2 added "Set `status: done` in the PR that completes the plan", a rule rather than a check, and an outside proposal to keep status only in the tracker is undecided.[^60] planner keeps status in specs and it largely holds.[^23] Inferred: the split follows whether a forcing step exists. The cost of "no" is follow-ups stranded in records ([03](03-deferred-things-vanish.md)).

**Update status documents in every PR?** HadrienT/quant-modeling and q2 require it.[^61][^60] wordcraft dropped the rule, elie222/rakazo removed a guard because it forced unrelated PRs to edit a shared file, and jsse removed its status line.[^25][^62][^17] Avonic designs the lag in.[^49] Inferred: the split follows how many agents land in parallel.

**Tracker in the repository or outside it?** Owned by [03](03-deferred-things-vanish.md); for status it is the visibility trade-off above, unresolved.

**Percentages, or none?** Project-NEXUS ("No current percentage-complete score is justified") and aura ("There is no completion percentage until the evidence-weighted progress engine exists") refuse one; so does beads_viewer for issue counts.[^16][^38][^8] The storytold apps keep headline numbers labelled "measured" or "estimated", and vectorcraft's rescore takes "the lower one with evidence"; its headline still froze.[^36][^20] jsse's and crforge's numbers are accurate for what they cover; tsz's was accurate and misleading.

**Are audit verdicts stable?** beads_viewer's count of working goals went from 41 of 43 to 4 of 43 within a week; its reader calls the checklist "reliable on what is broken and weak on overall progress".[^8] One verified case study found a single model audit caught 49.6% of known drift.[^63] zudo-doc's audit produced "27 verified findings", while in erpvarsha-star/forge-os-trial the audit passes "introduce new stale claims", in its reader's words.[^64] Owned by [14](14-from-wishes-to-checklists.md).

**Thin evidence.** No repository measures how often the owner reads a status artefact. The freshest status often lives in places that could not be read (Fusion, exponential, firstmate, singlepagestartup). Written status that held is rare and small or single-owner (goread2, planner, Avonic, zudo-doc, clax); beyond one driver, a forcing step and a narrow fact, no pattern is established. Bookkeeping costs are measured, the savings are not. Almost all cases are one owner with agents ([17](17-alone-or-in-a-team.md)). No verified study tests a status practice directly.

## Related problems

- [01](01-underlying-ideas.md): ideas I1, I2, I5, I9 and I11.
- [03](03-deferred-things-vanish.md): "remaining" lists are deferral lists; trackers as stores.
- [04](04-losing-the-thread.md): using an entry point after a break.
- [05](05-product-drifts-from-intent.md): tsz's meter at 100%.
- [07](07-a-fix-keeps-coming-back.md): shrink-only counts.
- [08](08-documents-drift-from-code.md): status pages drift as documents do.
- [12](12-work-badly-sized-or-handed-out.md): shared status files and leaked claims under parallel agents.
- [13](13-cannot-read-everything.md): outside references and evidence as grounds for trust.
- [14](14-from-wishes-to-checklists.md): whole-product audits.
- [16](16-packaged-methods-and-practice.md): what packaged trackers and spec kits prescribe for status.

## Evidence

[2389-research/orrery](../evidence/2389-research-orrery.md) · [Aider-AI/aider](../evidence/Aider-AI-aider.md) · [Dicklesworthstone/asupersync](../evidence/Dicklesworthstone-asupersync.md) · [Dicklesworthstone/beads_viewer](../evidence/Dicklesworthstone-beads_viewer.md) · [EmpiricaAI/empirica](../evidence/EmpiricaAI-empirica.md) · [FHFHockey-dev/fhfhockey.com](../evidence/FHFHockey-dev-fhfhockey.com.md) · [HadrienT/quant-modeling](../evidence/HadrienT-quant-modeling.md) · [Hexalith/Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md) · [MrLesk/Backlog.md](../evidence/MrLesk-Backlog.md.md) · [PIsberg/llm-fw](../evidence/PIsberg-llm-fw.md) · [Runfusion/Fusion](../evidence/Runfusion-Fusion.md) · [Smana/cloud-native-ref](../evidence/Smana-cloud-native-ref.md) · [bulletbiter99/air-action-sports](../evidence/bulletbiter99-air-action-sports.md) · [elie222/rakazo](../evidence/elie222-rakazo.md) · [erpvarsha-star/forge-os-trial](../evidence/erpvarsha-star-forge-os-trial.md) · [exponential-im/exponential](../evidence/exponential-im-exponential.md) · [graphty-org/graphty-monorepo](../evidence/graphty-org-graphty-monorepo.md) · [jasperfordesq-ai/Project-NEXUS](../evidence/jasperfordesq-ai-Project-NEXUS.md) · [jeffreyp/goread2](../evidence/jeffreyp-goread2.md) · [kenn-io/msgvault](../evidence/kenn-io-msgvault.md) · [kunchenguid/firstmate](../evidence/kunchenguid-firstmate.md) · [lraulin/planner](../evidence/lraulin-planner.md) · [peterjpitcher/the-anchor-management-tools](../evidence/peterjpitcher-the-anchor-management-tools.md) · [pmatos/jsse](../evidence/pmatos-jsse.md) · [quarto-dev/q2](../evidence/quarto-dev-q2.md) · [rue-language/rue](../evidence/rue-language-rue.md) · [rvdbreemen/OTGW-firmware](../evidence/rvdbreemen-OTGW-firmware.md) · [singlepagestartup/singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md) · [sirixdb/sirix](../evidence/sirixdb-sirix.md) · [smsharma/clax](../evidence/smsharma-clax.md) · [storytold organisation survey](../evidence/storytold-org-survey.md) · [storytold/craft-repo-status-app](../evidence/storytold-craft-repo-status-app.md) · [storytold/photocraft](../evidence/storytold-photocraft.md) · [storytold/vectorcraft](../evidence/storytold-vectorcraft.md) · [storytold/wordcraft](../evidence/storytold-wordcraft.md) · [tsz-org/tsz](../evidence/tsz-org-tsz.md) · [universaltill/universal-till](../evidence/universaltill-universal-till.md) · [voonhous/crforge](../evidence/voonhous-crforge.md) · [wdcossey/Avonic](../evidence/wdcossey-Avonic.md) · [youngbryan97/aura](../evidence/youngbryan97-aura.md) · [zudolab/zudo-doc](../evidence/zudolab-zudo-doc.md) · methods: [Superpowers](../evidence/methods/superpowers.md), [compound engineering](../evidence/methods/compound-engineering.md), [GSD](../evidence/methods/gsd.md), [tasks-axi](../evidence/methods/tasks-axi.md) · [published studies](../evidence/literature.md)

## Notes

[^1]: 2389-research/orrery, `docs/superpowers/plans/*.md` (0 `- [x]` against 854 `- [ ]`, `cat docs/superpowers/plans/*.md | grep -c -- "- \[ \]"`); see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^2]: The Anchor's plans: "Boxes 0/2,322" in the adopter table of [evidence/methods/superpowers.md](../evidence/methods/superpowers.md). The method's checkboxes: writing-plans SKILL.md line 59, "Steps use checkbox (`- [ ]`) syntax for tracking"; https://github.com/obra/superpowers/issues/1075 ("Plans and specs have no completion status after execution"); draft https://github.com/obra/superpowers/pull/2395.
[^3]: bulletbiter99/air-action-sports, `067ed80` (Stripe); `a48b693` (PR #427 merged while `docs/next-session.md` line 3 says "NO PR has been opened"); `e6d5876` and next-session.md line 5 ("do not trust a number written here"); see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^4]: Runfusion/Fusion, `docs/incidents/2026-05-23-lost-work-tasks.md`@eaa4917; `f98115ec8` (FN-9369, post-merge evidence gate); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^5]: PIsberg/llm-fw, `docs/plans/PLAN-1.0.md`, `7b6431f0` (2026-10-24) to `ea14131b` (2026-11-09), 48 revisions; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^6]: quarto-dev/q2, `520c4ff0` and `claude-notes/plans/2026-07-27-in-progress-strand-audit.md` (55 to 3); 182 `in_progress` at HEAD by jq over `.braid/snapshot.jsonl`; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^7]: storytold/photocraft, README.md line 314, ROADMAP.md line 5, docs/roadmap.md "Current focus", gaps.md Summary and G6, generated scorecard; `docs/scorecard.md`@HEAD lines 26-28 (contended baseline); 390 commits to `docs/scorecard.md`; see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^8]: Dicklesworthstone/beads_viewer, `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3496-3497 (541/541, 39 gaps), 3108-3110, 3115 ("No percentage of product completion …"), 68 and 231 (rescore rule); see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^9]: peterjpitcher/the-anchor-management-tools, `tasks/todo.md` (66 open boxes, many shipped, e.g. against `e7c6e54a3`); `.planning/STATE.md`@65bafddf7 l.6-45; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^10]: singlepagestartup/singlepagestartup, status written in up to four places, GitHub Project the only current one; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^11]: "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software", arXiv 2608.04661; "Spec-Driven Development as Prescribed and as Practiced", arXiv 2608.25202; see [evidence/literature.md](../evidence/literature.md).
[^12]: MrLesk/Backlog.md, `backlog/tasks` at HEAD (35 Done files, including the 2.0 tasks); definition-of-done defaults `bae504f9`; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^13]: rvdbreemen/OTGW-firmware, retro 2026-12-09 quoted in TASK-3332; commit `5881e7974`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^14]: "From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents", arXiv 2611.10058; see [evidence/literature.md](../evidence/literature.md).
[^15]: FHFHockey-dev/fhfhockey.com, `tasks/artifacts/super-goal-audit-2026-10-17/AUDIT-REPORT.md` at `0de97e77d` (5,104 of 5,177 boxes checked; ~367 of ~627 sampled done rows verified, 46 contradicted, 44 regressed); see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^16]: jasperfordesq-ai/Project-NEXUS, `mobile/docs/MOBILE_JOURNEY_LEDGER.md` lines 18–22; `JOURNEY_CERTIFICATION_LEDGER.md` lines 41–44; `654d168a7`, `df800a52b`; `aspnet-backend/docs/ROADMAP.md` line 51; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^17]: pmatos/jsse, https://github.com/pmatos/jsse/pull/572; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^18]: Smana/cloud-native-ref, `docs/superpowers/plans/README.md`:3-5; `2026-08-18-gcp-support-design.md`:210-221, last status edit `c09bab75b`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^19]: Runfusion/Fusion, task state removed from git in `abdcc15d0` (2026-04-12); board DB not versioned; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^20]: storytold/vectorcraft, `ROADMAP.md`@HEAD line 3 and "Headline numbers" (dates checked with `git rev-list -1 --before=<date> HEAD -- ROADMAP.md`); `2dc04d8b38`; commit shares by `git log --no-merges --name-only`; https://github.com/storytold/vectorcraft/pull/10199; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^21]: zudolab/zudo-doc, CLAUDE.md:3 checked against `package.json:94-125` and `packages/*/package.json`; 37 commits to CLAUDE.md in October and 33 in November; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^22]: smsharma/clax, CHANGELOG.md line 3; Dec 5 entry lines 11-36; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^23]: lraulin/planner, `agent-os/specs/README.md`:45-48 @9f29b44c; `agent-os/product/roadmap.md` (150 cited spec folders); `5bc3d713` (2026-11-10); follow-up counts over frozen `plan.md` files; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^24]: kenn-io/msgvault, CLAUDE.md "Implementation Status" from af9c7a1c (2026-01-28), updated in 84f50105, dropped in 377d8dd7 (2026-09-08); docs/README.md lines 99–100; roadmap issue #1215 and its 13 PRs; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^25]: storytold/wordcraft, AGENTS.md at `eb3186091` l.65; removed in `49171f117` (2026-11-20); edit rates over first-parent commits; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^26]: pmatos/jsse, `657981cd~1:PLAN.md`; `test262-pass.txt` and AGENTS.md:94; https://github.com/pmatos/jsse/issues/1214 (0 of 86 boxes; 100 of 100 sub-issues completed); see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^27]: "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094; see [evidence/literature.md](../evidence/literature.md).
[^28]: graphty-org/graphty-monorepo, commit 59b07a0936 (2026-11-16) after AI-review issues #6907 and #6909; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^29]: Compound engineering method, PR #666 (2026-04-24) and PR #921 (2026-06-09, plan `status` removed); see [evidence/methods/compound-engineering.md](../evidence/methods/compound-engineering.md).
[^30]: jeffreyp/goread2, `.beads/issues.jsonl` at `ed05c73`; `CONTRIBUTING.md@ed05c73` line 172; `4524f787`, `baa140d5`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^31]: exponential-im/exponential, `.github/workflows/exponential-requirements.yml` lines 1-11; ADR-0039; https://github.com/exponential-im/exponential/issues/574, https://github.com/exponential-im/exponential/issues/895; fixes `64b3c988`, `eec2d6cb`, `54785154`, `bd6b5a76`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^32]: quarto-dev/q2, `scripts/epic-lanes.py` @ d7626915; `claude-notes/plans/2026-12-05-docx-book-output-epic/status.md` @ d7626915; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^33]: Runfusion/Fusion, `f98115ec8` (2026-09-22) and #3690 (2026-10-10); `d623cf82d`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^34]: tasks-axi method, https://github.com/kunchenguid/tasks-axi/issues/88; see [evidence/methods/tasks-axi.md](../evidence/methods/tasks-axi.md).
[^35]: rue-language/rue, `6c8e2c24e` (2026-08-09, RUE-1261); `scripts/generate-site-status.py` @HEAD docstring; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^36]: storytold organisation, gridcraft ROADMAP.md@4d18aaad line 27 against `docs/parity-checklist.md` line 7; gridcraft `xtask/src/parity.rs`@4d18aaad lines 1-6; craft-contrib RFC-0017 and RFC-0044 (decided, not implemented in the apps sampled); 13 of 13 first-wave ROADMAPs mention agent-hours; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^37]: GSD method, https://github.com/open-gsd/gsd-core/issues/2562, fixed in `137f3fbb9` (2026-08-02); see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^38]: youngbryan97/aura, `docs/AURA_PROGRESS.md`; `e57acb3eb`; `a232e2db0`; docs/REQUIREMENT_CONTROL_PLANE.md @HEAD rule 5; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^39]: voonhous/crforge, `b5193684` (2026-03-09); `5b3a15fa`; `12c34619`; `b41cf9b6` and https://github.com/voonhous/crforge/pull/39; docs/battle-core.md line 15; tracker deleted in `47da3f6c` (#439); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^40]: voonhous/crforge, conformance/README.md@ae8017e6 line 69; `b7aaab49` (#551); `.github/workflows/build-and-test.yml`@ae8017e6; `cb03da2a` (#926); docs/battle-core.md line 709; `git grep -L '@Fidelity('`; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^41]: voonhous/crforge, `c771c4a0` (#426), also `baf199cb` (#431); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^42]: tsz-org/tsz, https://github.com/tsz-org/tsz/issues/16310; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^43]: Runfusion/Fusion, `scripts/lib/lifecycle-column-census-baseline.json`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^44]: peterjpitcher/the-anchor-management-tools, `tests/guards/page-contract.test.ts` l.5-11 and `tests/guards/*.baseline.json`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^45]: FHFHockey-dev/fhfhockey.com, `tasks/MASTER-LIST.md` "How to read status"; see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^46]: bulletbiter99/air-action-sports, `docs/m6-batch-tracker.md`; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^47]: Dicklesworthstone/asupersync, `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1736-1737 and 196-198; close-reason counts by jq over `closed_at` month; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^48]: rvdbreemen/OTGW-firmware, `CLAUDE.md@56548a58:29`; `f0b073eb`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^49]: wdcossey/Avonic, PROCESS.md l.106-108 and l.168-170; CLAUDE.md l.180-183; `88260e35`; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^50]: EmpiricaAI/empirica, `docs/architecture/COMPLETION_TRACKING.md`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^51]: Hexalith/Hexalith.EventStore, `sprint-status.yaml`@9fd66c6a; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^52]: sirixdb/sirix, spec/CONV-conventions.md@9ec118beb lines 937-950; status counts by grep over spec/*.md; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^53]: storytold/wordcraft, https://github.com/storytold/wordcraft/issues/7671; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^54]: storytold/craft-repo-status-app, README "Downloads"; `5780653`; HEAD `b35f4913eb0015480660441e5e59fdfdc8d24ec8` (2026-11-15); see [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md).
[^55]: graphty-org/graphty-monorepo, `issue-round/SKILL.md` @HEAD; #9136; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^56]: Aider-AI/aider, `scripts/update-history.py`; HISTORY.md@5dc9490; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^57]: universaltill/universal-till, `guard-release-notes.sh`; `docs/code-reviews/` (2,827 records); see [evidence/universaltill-universal-till.md](../evidence/universaltill-universal-till.md).
[^58]: jasperfordesq-ai/Project-NEXUS, `AGENTS.md` lines 126–132 (`check:changelog`); `CHANGELOG.md` (3,722 commits, 4.0 MB); see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^59]: kunchenguid/firstmate, `.agents/skills/bearings/SKILL.md` lines 85-88, 145-160 at `b9f97fa5`; AGENTS.md line 183 and `bin/fm-ask-freshness.sh`; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^60]: quarto-dev/q2, `5f8e5c07` (2026-12-07); https://github.com/quarto-dev/q2/issues/1469; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^61]: HadrienT/quant-modeling, CLAUDE.md "Tracking work", `c446659` (2026-11-17); WP 25 against https://github.com/HadrienT/quant-modeling/issues/217 and #435; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^62]: elie222/rakazo, #4776 (first feature-map guard removed within hours); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^63]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578; see [evidence/literature.md](../evidence/literature.md).
[^64]: zudolab/zudo-doc, #3086 "Docs Accuracy Refresh"; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md). erpvarsha-star/forge-os-trial, PENDING.md L59 against `5f9df6b`; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
