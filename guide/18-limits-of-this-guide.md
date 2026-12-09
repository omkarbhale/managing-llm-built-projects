# What this guide cannot tell you

This chapter sets out what the evidence behind the guide can and cannot carry: how the repositories were chosen, how sources were counted, what could not be measured, where each chapter is thinnest, and what nobody tested. It adds no findings, and ends with a way to read the other chapters in light of these limits.

## In brief

- The guide rests on 76 public repositories, found mostly through commit trailers. The sample tilts toward Claude Code, one owner and a short, recent era. Readers disagreed on whether volume can stand in for calendar time. [How the repositories were chosen, and what that tilts](#how-the-repositories-were-chosen-and-what-that-tilts)
- Repositories that share an owner count as one source, leaving about 57 independent owners (Inferred). "Independent" means a different owner, not a different school of thought. [How independent sources were counted](#how-independent-sources-were-counted)
- Model authorship, private state, what happens inside sessions, what the human reads and human time could be measured little or not at all. [What could not be measured](#what-could-not-be-measured)
- Of 37 studies, 26 were checked against their full text. The studied set comes from the far tail of volume, and no study measures that tail. [What the published studies add, and what they do not](#what-the-published-studies-add-and-what-they-do-not)
- No repository ran a project with and without a practice. Every "it held" is a reader's judgement from history, over a stated window. [What nobody tested](#what-nobody-tested)
- Where three pairs of evidence files disagree on a figure, the difference lies in what was counted. [Where the evidence files disagree with each other](#where-the-evidence-files-disagree-with-each-other)
- A practice in the guide reports what happened in named repositories under their conditions. It is not a statement that the practice works. [How to read the guide given all this](#how-to-read-the-guide-given-all-this)

## How the repositories were chosen, and what that tilts

The guide rests on 76 public repositories read in depth, one survey of a company organisation (storytold), 23 packaged methods and 37 published studies. Five scouting passes on 2026-12-09 considered about 250 repositories and sources against four criteria: large, long-lived, mostly model-written, and run by one person or a tiny team ([../selection.md](../selection.md)). Each way of finding them tilts the sample.

- **Public only.** Every repository is public. Private and enterprise projects are absent; `selection.md` notes one practitioner whose main project is under a non-disclosure agreement and not public.
- **Found mostly through commit trailers.** The main search looked for agent commit trailers, the `Co-Authored-By:` lines a harness adds to a commit message. Claude Code adds them by default, so projects that keep the default were the easiest to find. Projects that forbid attribution entered mostly as second-round leads or by name. Inferred: the shortlist over-represents people who keep the default.
- **Chosen by name, for a course change, or for one practice.** Three cases were named before the searches ran (voonhous/crforge, kunchenguid/firstmate and the storytold organisation). Eight were picked because they changed course, mostly by cutting an instruction file or removing a method, which tilts chapters 10, 15 and 16 toward cuts and drops. Eighteen second-round leads were picked because a first reader found one practice "unusually clear", mostly ways of checking a product against written intent ([../selection.md](../selection.md), "Round 2"). Inferred: compared with a random sample, the set over-represents intent-checking, which matters most for chapters 05 and 14.
- **One vendor's tools.** Claude Code is the main harness in the large majority of repositories, with Codex the common second. Only a handful run mainly on something else. Inferred: practices tied to Claude Code features (CLAUDE.md, skills, hooks, the default trailer) are over-sampled.
- **Agent tooling built with agents.** By the analysts' classification, 17 of the 76 are tools for running coding agents. The rest are compilers and ports judged against a reference (17), business or consumer products (14), libraries and infrastructure (9), storytold repositories (9), AI-product apps (6) and scientific codes (4). Inferred: a finding seen across these kinds is better supported than one seen only in tool repositories.
- **A short, recent era.** Nearly all agent-era activity falls between 2025-03 and 2026-12. The exception is Aider-AI/aider, which has written itself through interactive pair-programming since 2023-04 and has tailed off since mid-2025.[^1] Apart from aider, no studied project shows more than about 20 months of agent-era management, and even the longest had a shorter heavy period: peterjpitcher/the-anchor-management-tools starts on 2025-03-29, runs quietly from 2025-08 to 2026-02, and is heavy only from 2026-03.[^2] Nothing in the guide speaks to years.
- **"Long-lived" often means weeks of volume.** In graphty-org/graphty-monorepo about 27,300 of 28,254 commits fall in the last 14 weeks.[^3] The storytold organisation's agent era is about ten weeks.[^4] HadrienT/quant-modeling's "11 months" is calendar span; 928 of its 961 commits fall in September to December 2026.[^5] Readers disagreed on whether volume can stand in for calendar time: storytold/autocraft's reader says it "qualifies on all four criteria" after five weeks, "short, but intense", while the readers of storytold/photocraft and storytold/craft-libs call longer spans (ten weeks, two months) not long-lived.[^6] The guide reports both readings, and gives a window wherever a practice is said to have held.
- **Mostly one owner.** Only seven studied cases are teams, and only one is a company organisation. That one, storytold, is about ten weeks old and has 2,634 distinct author names:[^4] a crowd steered by a few maintainers, not a small team inside an established process. Even "one person" holds only at some dates. firstmate's owner authors 48% of its commits,[^7] and gastownhall/beads' founder has 9 commits since September 2026.[^8] Chapter 17 is the thinnest chapter for this reason.
- **Histories that do not contain their start.** aqm857886159/Nomi's first commit imports 266,614 lines.[^9] Dicklesworthstone/frankensqlite is missing its first 19 days.[^10] wdcossey/Avonic's main branch is an orphan that does not contain v1.[^11] In such repositories, first-commit dates understate age, and early practice is invisible.
- **The methods sample.** Method adopters were found by code search and by scouting, and some were chosen because they had dropped the method: of the ten Taskmaster adopters, four "came from scouting as known retirements".[^12] Five methods (Kiro-style specs, CCPM, memory bank, Spec Workflow MCP and Backpass) have no studied repository that uses them as its main method, so chapter 16 describes them from the method files' own adopter samples alone. Several method authors' own repositories are in the set (beads, MrLesk/Backlog.md, spec-kitty/spec-kitty, firstmate), and a method in its author's hands may behave differently elsewhere.

## How independent sources were counted

Some repositories share an owner. Four groups each count as one source: the four Dicklesworthstone repositories; gastownhall/gastown with gastownhall/beads; firstmate with kunchenguid/no-mistakes and the author's three methods; and the 15 storytold repositories with the organisation survey. That leaves about 57 independent owners among the 76 repositories (Inferred). A general statement in the guide needs repositories from at least two of them. A practice seen once, or only inside one group, is reported as that repository's experience.

This counting has its own limit. It treats different owners as independent even when they share tools and influences. no-mistakes markers and `fm/` branches from firstmate's ecosystem appear in sirixdb/sirix and in TeFuirnever/Murmur.[^13] Beads, or its Rust port, appears in twelve studied repositories under nine owners other than gastownhall.[^14] "Independent" here means a different owner, not a different school of thought.

## What could not be measured

**Model authorship.** Commit trailers are a floor, not a measure. Squash merges drop them unless the PR body carries them; kenn-io/msgvault wrote a rule for exactly this after its marked share fell to 12–48 commits a month from May to October.[^15] Codex and Gemini sessions in Nomi land on the owner's account with no trailer.[^16] pmatos/jsse's prompts tell agents to commit as the owner.[^17] Several repositories forbid attribution (Smana/cloud-native-ref, gematik/zero-lab, singlepagestartup/singlepagestartup, firstmate), and others did for a while (lraulin/planner, sirix, storytold).[^18][^19] While storytold's ban held, craft-libs' weekly trailer share fell to 3% and 7%, then rose to 41% after it ended.[^20] storytold/vectorcraft's top account made 9,261 commits with no AI trailer (15 carry a human co-author's `Co-authored-by`).[^21] For several repositories the "mostly model-written" verdict rests on inference: crforge has no agent trailers,[^22] and cloud-native-ref and zero-lab ban them.[^18] "Model-written" also covers very different working modes: Aider-AI/aider is "one human prompt per small commit", while other repositories run unattended swarms.[^1] Trailers come close to complete where one harness writes every commit, as in Avonic.[^11]

**Code-search counts.** Adoption figures for methods come from GitHub code search. They count files, not repositories; GitHub reports them as estimates; and they include forks, templates and other tools that use the same file names. A repository with 30 specs contributes 30 files.[^23] When the decision-records reader sampled 20 repositories behind such a count, 7 referred to a folder that does not exist.[^24] The search API was rate-limited throughout scouting, so some selection figures come from the latest 100 commits only ([../selection.md](../selection.md)). Each evidence file measured its repository again from a clone with its full history, and where the two disagree the evidence file wins.

**Private state.** Much of how projects are run sits where a reader cannot look. saurabhav88/EnviousWispr gitignores its instruction files and `docs/`;[^25] crforge committed its CLAUDE.md for one day and then gitignored it;[^22] rvdbreemen/OTGW-firmware's build ledgers, "the single truth" by its own rule, live in a repository that is not public;[^26] Runfusion/Fusion's board database is not versioned;[^27] exponential-im/exponential keeps status and decisions in a hosted tracker;[^28] firstmate's backlog, plans and reports are gitignored;[^29] Nomi moved its TODO out of the public repository.[^30] Whether these private layers work cannot be judged, and the guide may understate what their owners actually do.

**Inside sessions.** What an agent read, skipped or misread is mostly inferred from what it produced. Session transcripts, where they exist, are kept out of git (graphty's `.claudehistory/`).[^31]

**What the human reads.** Almost no repository records what the owner opened, read or acted on. Nearly every statement about human reading is inferred from merge timing, missing reviews or how an artefact is addressed. No repository shows that a digest was read.

**Human time.** It is almost unmeasured. jsse's author says on a blog that he spent about four hours of hands-on keyboard time over the first six weeks; the post was read through a summariser, and the figure cannot be checked from the repository.[^32] abdelrahmannasr/yadflow budgets "2–3 hours a day" for review and decisions, as an estimate.[^33] The one measured figure, about 1–2 hours a week of upkeep, is from a single-author case study of one developer's project.[^34]

## What the published studies add, and what they do not

Of the 37 studies in [../evidence/literature.md](../evidence/literature.md), 26 were checked against their full text and 11 were read from the abstract only. The guide uses the abstract-only ones only where it sets out a disagreement. The population studies mostly show how unusual this set is: estimated agent adoption of 22.20% to 28.66% across 128,018 projects, agent instructions in 26.3% of 22,854 popular repositories, many agent PRs in repositories with zero stars, and 70.6% of repositories configuring a single tool, where many studied repositories use two or more harnesses.[^35] The studied set comes from the far tail of volume, and no study measures that tail.

Several of the closest studies describe their authors' own work: the six-week case study of one author's personal repository, the audit-trail study of the authors' own workflow, and the 70-day single-developer case, whose single author is, by inference, that developer.[^36] The developer survey is a non-probability sample.[^37] No study tests the guide's main ideas across projects like these, and the literature file says no study tests the wish-to-checklist idea of chapter 14 directly. No verified study measures what happens to deferred items, how long decisions persist, how often fixed bugs return, or how task size affects outcomes in agent-built projects. The studies disagree on whether context files help at all; chapter 10 sets that out.

## What nobody tested

No repository ran a project with and without a practice. The nearest study is the six-week case study, which replayed five past failures with and without each fix, three runs per condition, in its author's own repository.[^36] Every "it held" or "it worked" in the guide is a reader's judgement from history, over a stated window. The projects differ in size, team shape, age and pace, so a contrast between "repositories that do X" and "repositories that do not" mixes all of these. Specific comparisons that do not exist:

- defect or regression rates for reviewed against unreviewed changes;
- recurrence of fixed bugs before and after a test-per-fix or lessons practice;
- how often settled decisions were reopened before and after a decision record;
- misplaced fixes before and after a boundary check;
- outcomes before and after a size rule for units of work;
- product outcomes with and without an intent check;
- the cost of bookkeeping against what it saved. Tracker upkeep is measured (1,564 `bd sync` commits, 13.4% of beads' history; 31% of frankensqlite's commits touch its tracker file), but no repository weighs it against anything.[^38]

So the guide cannot say how common a practice is, whether it causes success, what happens to it over years, or how teams fare with it.

## The thinnest points, chapter by chapter

- **[02](02-cannot-tell-what-is-done.md).** No repository measures whether the owner reads a status page. Hand-kept status that held is seen only in a few small or single-owner projects. Per-item fragment files were decided in one organisation and never built as designed (one app, vectorcraft, keeps 9 progress fragments with no joiner), so whether they solve the conflict problem is untested.[^39]
- **[03](03-deferred-things-vanish.md).** Bot-filed follow-ups are too young to judge. A deferral with a date that a test checks appears in two repositories, EmpiricaAI/empirica (since 2026-09) and elie222/rakazo (since 2026-11), both only months old, and empirica's has fired once.[^40] Many deferral stores are private.
- **[04](04-losing-the-thread.md).** Reasons for dormancy are rarely written. No compaction held a document's size steady for more than about two months. Human time is almost unmeasured.
- **[05](05-product-drifts-from-intent.md).** Recurring whole-product audits come from one owner's four repositories, run (Inferred) by a skill that is not in them.[^41] How often an owner looks at the running product is measured once: Escherbridge/fractalengine's single session found 6 bugs.[^42]
- **[06](06-decisions-do-not-stick.md).** No repository measures reopening before and after a practice. No recorded reopening condition was seen firing. Long-run durability of decision records comes from human-led projects in the method file, not from model-built ones.
- **[07](07-a-fix-keeps-coming-back.md).** No repository measured whether a practice reduced recurrence. jlevy/squares has the right data shape, but its defect logging nearly stopped after September (417 entries in August, 1 in November).[^43] That giant files cause repeat fixes is inferred everywhere and tested nowhere.
- **[08](08-documents-drift-from-code.md).** Only rue-language/rue is shown compiling and running its tutorial examples. No repository measured what share of its documented claims were false; the nearest is spec-kitty's recovery probe, which found one uncontradicted, correct source for 2 of 20 documentation questions.[^44] No freshness stamp was shown to change what a reader did.
- **[09](09-a-new-file-for-everything.md).** Agents acting on the wrong file is shown in about six incidents, each seen once. Markdown counts often include vendored or generated files. Projects without working notes in git also tend to be smaller and less parallel. Inferred: with this sample, the practice cannot be separated from project shape.
- **[10](10-instructions-keep-growing.md).** Inside repositories, the only test of instruction size is an ablation reported in a rakazo PR body whose harness and results are not in the repository.[^45] Size budgets are weeks old. The studies disagree, and two of the size studies (18 and 20 in the literature file) were read from the abstract only.
- **[11](11-which-part-does-this-belong-to.md).** Misplacement is counted in one repository: spec-kitty, with 0 unrecorded violations in 8,332 module edges.[^46] No before-and-after comparison exists.
- **[12](12-work-badly-sized-or-handed-out.md).** Size rules, claim expiry and concurrency caps have almost no measured effect. Floods of outside contributions are concentrated in one organisation.
- **[13](13-cannot-read-everything.md).** What the human reads is almost never recorded. Only no-mistakes scores its reviewer against human labels.[^47] Whether cross-model review beats same-model review is asserted, not measured.
- **[14](14-from-wishes-to-checklists.md).** No wish-to-status loop was seen working beyond about three months, and no repository keeps a checklist of wishes about how the product feels and flows against the product.
- **[15](15-tried-and-dropped.md).** Reasons for dropping a practice are often unstated, and the timing of a drop is often all there is.
- **[16](16-packaged-methods-and-practice.md).** Adopter figures come from code-search samples, and five methods have no studied repository that uses them as its main method.
- **[17](17-alone-or-in-a-team.md).** Teams are mostly two to five people plus one ten-week organisation, and some team trackers could not be read, such as rue's Linear workspace.[^48]

## Where the evidence files disagree with each other

Scouting figures in `selection.md` were often corrected by the evidence files: ruvnet/ruflo's "about 32% trailered" is 68.9% with all model signals;[^49] jsse's "about 40 dated ADRs" are 101 ADR files;[^50] Avonic's "about 9 months" is about 8 weeks on its main branch.[^11] The guide uses the evidence files' figures.

Three pairs of evidence files give different figures for the same thing, and in each the difference lies in what was counted. Hexalith/Hexalith.EventStore's deferred-work ledger has "552 DW entries (280 open)" in one file and "370 `status: open`" lines in the BMAD method file; both give 7,248 lines. In the clone, 280 of those lines belong to numbered DW entries; the other 90 belong to un-numbered items under "Deferred from:" headings or sit inside other entries' text.[^51] firstmate's VISION.md is 78 lines at the studied HEAD in one file and 65 lines in the other, which measured it at its creation commit `74230fcd`; two later commits changed it.[^52] zero-lab's tracker bookkeeping is 24% of all 2,083 commits in its own file (491 commits whose subject starts "backlog", whole history) and 38% in the Backlog.md method file (465 of 1,231 non-merge commits made since the backlog moved to the repository root on 2026-10-26, counting commits whose every changed file is under `backlog/`).[^53]

## Dates

Everything was measured around 2026-12-09, from clones at that day's HEAD; a few repositories had stopped earlier. Most practices were weeks to a few months old. A practice called "kept" may have been dropped since, a dormant repository may have woken, and open-item counts move daily.

## How to read the guide given all this

- A practice in the guide reports what happened in named repositories under their conditions. It is not a statement that the practice works.
- A finding counts for more when it is seen across independent owners and across kinds of project, products as well as agent tools. One seen inside a single group is that group's experience.
- The observation window is part of every claim.
- How does a given project differ from this sample? Private, run by a team inside an existing process, built mainly with another harness, slower, or meant to last years: each of these moves it further from the evidence.
- Where a chapter says the evidence is thin, the guide has nothing stronger on that point. No better finding is being held back.
- Every claim can be checked: the footnotes lead to the evidence files, and those to commits and issues.

## Related chapters

- [README](README.md): how the guide is organised and how citations work.
- [01](01-underlying-ideas.md): the recurring ideas; each states its own limits.
- [14](14-from-wishes-to-checklists.md): the one idea set against the evidence directly, with what is not known.
- [16](16-packaged-methods-and-practice.md): the method sample and its bias.
- [17](17-alone-or-in-a-team.md): the thin team evidence in full.
- [../comparison.md](../comparison.md): the cross-repository tables, where "kept" means held over the observed window.
- [../selection.md](../selection.md): every repository considered, and why it was or was not studied.
- [../evidence/literature.md](../evidence/literature.md): the studies, and which were checked in full.

## Evidence

- [evidence/literature.md](../evidence/literature.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md)
- [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md)
- [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md)
- [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md)
- [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md)
- [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md)
- [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md)
- [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md)
- [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md)
- [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md)
- [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md)
- [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md)
- [evidence/lraulin-planner.md](../evidence/lraulin-planner.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md)
- [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md)
- [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md)
- [evidence/jlevy-squares.md](../evidence/jlevy-squares.md)
- [evidence/rue-language-rue.md](../evidence/rue-language-rue.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md)
- [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md)
- [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md)
- [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md)
- [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md)
- [evidence/methods/taskmaster.md](../evidence/methods/taskmaster.md), [kiro-specs.md](../evidence/methods/kiro-specs.md), [decision-records.md](../evidence/methods/decision-records.md), [bmad-method.md](../evidence/methods/bmad-method.md), [vision.md](../evidence/methods/vision.md), [backlog-md.md](../evidence/methods/backlog-md.md)

## Notes

[^1]: Aider-AI/aider, Qualification verdict ("interactive pair-programming, one human prompt per small commit inside aider, not autonomous agents"); Long-lived row (first commit `41aed411e` 2023-04-03, last 2026-05-22, tailing off from 2025-06); see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^2]: peterjpitcher/the-anchor-management-tools, first commit `469e7242b` (2025-03-29); monthly counts from `git log --format=%ad --date=format:%Y-%m`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^3]: graphty-org/graphty-monorepo, history at HEAD `5b94799509190adac408d83f2e042de873bc60f9` (≈27,300 of 28,254 commits from 2026-09-01 to 12-09); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^4]: storytold organisation survey: agent era from 2026-09-30 (filmcraft `16489cea`), "About ten weeks"; 2,634 distinct author names across the agent-era repositories (Qualification, "One person or tiny team" row); see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^5]: HadrienT/quant-modeling, first commit `a5fdfde` (2026-01-05); 928 of 961 commits in September to December 2026; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^6]: storytold/autocraft, Qualification verdict ("short, but intense: 6,686 commits"); storytold/photocraft, Qualification verdict ("neither long-lived (ten weeks)"); storytold/craft-libs, Qualification verdict ("long-lived no (two months, though extremely dense)"); see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md), [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md), [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^7]: kunchenguid/firstmate, `git shortlog -sne HEAD` at `b9f97fa5` (630 commits, 48%); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^8]: gastownhall/beads, `git shortlog -sne HEAD` (the founder's own commits: 9 since September 2026, 2 in September and 7 in October, last 2026-10-19); see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^9]: aqm857886159/Nomi, `27ab140a8` ("chore: publish clean Nomi workspace", imports 751 files / 266,614 lines); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^10]: Dicklesworthstone/frankensqlite, first 19 days (2026-02-06..24) not on `main`; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^11]: wdcossey/Avonic, bootstrap commit `4abf4e8a` ("Fresh start on an orphan branch after the v1 review"); `main` runs 2026-10-14 to 2026-12-08; all 869 non-merge commits carry trailers; scout's "about 9 months" corrected in the evidence file; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^12]: Taskmaster method file, limits section ("The adopter sample is small (10) and skewed. Four came from scouting as known retirements"); see [evidence/methods/taskmaster.md](../evidence/methods/taskmaster.md).
[^13]: sirixdb/sirix, 2026 commit signals at HEAD `9ec118beb` (304 `no-mistakes(...)` markers; 31 merges of `claude/`, `codex/` or `fm/` branches); TeFuirnever/Murmur, `docs/agents/no-mistakes-gate.md` and branch `fm/murmur-e2e-repair-pack`, HEAD `f742a1de6272cec3e887c8494b415fe9ed0a737d`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md), [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^14]: `.beads/issues.jsonl` trackers in Dicklesworthstone/asupersync, Dicklesworthstone/beads_viewer, Dicklesworthstone/frankensqlite, Dicklesworthstone/mcp_agent_mail_rust and jeffreyp/goread2; quarto-dev/q2, frozen export `.beads/issues.jsonl` at `bfab083a`; tried and dropped in rue-language/rue (`b141753b3`), nick-boey/Homespun (`c029ef7a`), saurabhav88/EnviousWispr (`.beads/` added `c9c71814`, ignored `0dc30eff`), EmpiricaAI/empirica (`5fd54dd3e`), Runfusion/Fusion (`b9ec794f4`, removed `5301e16ff`) and exponential-im/exponential (`a7295bb0`, deleted `96e5e607`); see each repository's evidence file under [../evidence/](../evidence/).
[^15]: kenn-io/msgvault, AGENTS.md line 52 at HEAD `2f0a9679`, "end every PR description with `Model used: <model>` … and `Co-authored-by:` (squash-merge keeps only the PR body)"; the rule was added by `4ce26c5e` (2026-11-10, #2089), then at lines 33-35; monthly marked share from `git log --format=%B`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^16]: aqm857886159/Nomi, https://github.com/aqm857886159/Nomi/issues/1586 (comment of 2026-11-21: two machines, one GitHub account); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^17]: pmatos/jsse, `symphonika/prompts/impl.md` line 90; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^18]: Smana/cloud-native-ref, `b62a49192` and AGENTS.md@47d1eaa29:70; gematik/zero-lab, `docs/conventions/git-and-releases.md@2530f9ae:27-28`; singlepagestartup/singlepagestartup, `.agents/workflows/engineering/utilities/commit.md` L71; kunchenguid/firstmate, `AGENTS.md` line 53 (HEAD `b9f97fa5`); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md), [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md), [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md), [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^19]: lraulin/planner, `c5441fed` (2026-08-08, attribution ban dropped); sirixdb/sirix, `ba879fe3d` (2026-01-20, "Do not mention Claude in commits or PRs"); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md), [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^20]: storytold/craft-libs, rule 15 in `AGENTS.md` at `33da2e96ca`; weekly trailer share 3% (W46), 7% (W47), 41% (W50); see [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^21]: storytold/vectorcraft, per-author trailer counts over `git log --no-merges` (top account: 9,261 non-merge commits, 0 AI trailers; 15 with a human co-author's `Co-authored-by`); see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^22]: voonhous/crforge, no agent trailers; `CLAUDE.md` added `9e632b56` (2026-03-04), deleted `ec78496c` (2026-03-05), gitignored `f266fdfe` (2026-03-18); see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^23]: Kiro-style specs method file, code-search notes ("Counts are **files**, not repositories, and GitHub reports estimates. A repository with 30 specs contributes 30 files."); see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md).
[^24]: Decision-records method file, limits ("7 of 20 sampled repositories referenced a folder that does not exist"); see [evidence/methods/decision-records.md](../evidence/methods/decision-records.md).
[^25]: saurabhav88/EnviousWispr, `.gitignore` @HEAD (ignores `.claude/`, `CLAUDE.md`, `AGENTS.md`, `.codex/`, `docs/` and `scripts/*`); see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^26]: rvdbreemen/OTGW-firmware, `CLAUDE.md@56548a58:22`; ledgers in `OTGW-field-data/_builds/`, not public; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^27]: Runfusion/Fusion, HEAD `eaa4917a19a3dc31e2ce58f99538a0b1d435e5d3` ("the board DB is not versioned"); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^28]: exponential-im/exponential, HEAD `6f1dbbb9`; the reader's limits section ("the source of truth for status and decisions is outside git"); see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^29]: kunchenguid/firstmate, `AGENTS.md` section 1 (HEAD `b9f97fa5`): "`.env`, `data/`, `state/`, `config/`, `projects/`, and `.no-mistakes/` are captain-private and gitignored"; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^30]: aqm857886159/Nomi, `docs/roadmap/TODO.md` moved private at `cb4076b2e` (2026-09-28); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^31]: graphty-org/graphty-monorepo, `.claudehistory/` (gitignored; "transcripts of past sessions", CLAUDE.md lines 240-241 at HEAD), added `4b763b562f`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^32]: pmatos/jsse, Author says (blog), "Not verifiable from the repository"; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^33]: abdelrahmannasr/yadflow, roadmap section "The estimate" ("Assumes one person reviewing and deciding 2–3 hours a day"); see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md).
[^34]: "Codified Context: Infrastructure for AI Agents in a Complex Codebase", arXiv 2602.20478 (study 26); see [evidence/literature.md](../evidence/literature.md).
[^35]: "Agentic Much? Adoption of Coding Agents on GitHub", arXiv 2601.18341 (study 33); "What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md", arXiv 2610.31715 (study 12); "Investigating Autonomous Agent Contributions in the Wild: Activity Patterns and Code Change over Time", arXiv 2604.00917 (study 31); "Harness Engineering for Agentic AI Coding Tools: An Exploratory Study", arXiv 2602.14690 (study 9); see [evidence/literature.md](../evidence/literature.md).
[^36]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578 (study 5); "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094 (study 25); "Codified Context: Infrastructure for AI Agents in a Complex Codebase", arXiv 2602.20478 (study 26); see [evidence/literature.md](../evidence/literature.md).
[^37]: "From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents", arXiv 2611.10058 (study 35); see [evidence/literature.md](../evidence/literature.md).
[^38]: gastownhall/beads, 1,564 `bd sync` commits (13.4% of history); Dicklesworthstone/frankensqlite, 31% of all commits touch the Beads JSONL; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md), [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^39]: storytold organisation survey: RFC-0017 (progress-log fragments in `docs/progress.d/`) and RFC-0044 (`docs/gaps.d/`) accepted, with no `progress.d`/`gaps.d` paths in any branch of 58 clones; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md). storytold/vectorcraft, progress fragments `docs/progress/*.md` (9 files, first `a666185cc6` 2026-11-28, "never joined into ROADMAP"; "partial (no joiner, path unnamed)"); see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^40]: EmpiricaAI/empirica, `fb790687e` (2026-12-02; `tests/test_docs_temporal_drift.py` failed on the `review_by` date and the 14 documents were decided the next day); elie222/rakazo, `06b31a602` (#4929; `compat-shim(after vX.Y.Z)` markers fail `compat-shims.test.mjs` once two releases pass); see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md), [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^41]: Dicklesworthstone/beads_viewer, `docs/planning/REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` refers to a "frozen bead-generation prompt", a "frozen Phase 5 checklist" and a "skill worksheet" that are not in the repository; that an external skill runs the cycle is the reader's inference; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^42]: Escherbridge/fractalengine, product.md:91-93, 130-131 ("The one session on 2026-10-25 found 6 bugs"), HEAD `7122f1e`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^43]: jlevy/squares, `packing/defects.yaml`@06756c7 (523 entries, 87 `recurrence_of:`; 417 dated August, 92 September, 13 October, 1 November); see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^44]: rue-language/rue, `96d959127` (the snippet checker gains a `run` action); spec-kitty/spec-kitty, wayfinder executive summary ("Documentation questions answered from one authoritative, uncontradicted, correct source: 2 of 20"; the owners' agents' measurement), HEAD `e596bfd7f7`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md), [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^45]: elie222/rakazo, #7773 body (Author says: "An ablation on two recent merged tasks (#7667, #7591), three isolated runs per condition and a blinded judge"); `git grep -il ablation` finds nothing in the repository; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^46]: spec-kitty/spec-kitty, wayfinder F-B1-010 ("of 8,332 module edges"; 5 of 6 planted violations caught), HEAD `e596bfd7f7`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^47]: kunchenguid/no-mistakes, `internal/eval` and `reference/eval.md` (review findings scored against "human gold"); see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^48]: rue-language/rue, "Not readable: the Linear workspace (team "Rue", ~2,644 issues by the highest `RUE-NN` cited in commit subjects)" (evidence file, Studied); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^49]: ruvnet/ruflo, Qualification, scout comparison (3,255 + 2,210 trailer commits plus checkpoint and footer signals, 68.9% in all); see [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md).
[^50]: pmatos/jsse, `docs/adr/` (101 ADR files plus a README); see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^51]: Hexalith/Hexalith.EventStore, `_bmad-output/initiative-eventstore/deferred-work.md` (7,248 lines, 552 DW entries, 280 open); BMAD method file, P3 reading (7,248 lines with 370 `status: open`); at HEAD `9fd66c6a` the file has 280 unindented `status: open` lines (DW entries), 82 indented ones (un-numbered items) and 8 inside `reason:` text; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md), [evidence/methods/bmad-method.md](../evidence/methods/bmad-method.md).
[^52]: kunchenguid/firstmate, `VISION.md` 78 lines at HEAD `b9f97fa5`; Vision method file, 65 lines at `74230fcd` (2026-08-09); later edits `76355e20` (2026-08-10) and `90cd351a` (2026-09-19); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md), [evidence/methods/vision.md](../evidence/methods/vision.md).
[^53]: gematik/zero-lab, P1 cost ("491 backlog commits (24% of all; 371 of 1,136 in November)"; "491 of 2,083 commits have subjects starting "backlog"/"Backlog""), history of 2,083 commits at HEAD `2530f9ae`; Backlog.md method file, bookkeeping volume ("38% in gematik (465/1,231)", backlog-only share of non-merge commits; "731 of 1,389 since the move (465 of 695 non-merge backlog-only)", moved to root `061bf0cc` 2026-10-26); see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md), [evidence/methods/backlog-md.md](../evidence/methods/backlog-md.md).
