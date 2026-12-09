# Selection

This file lists every repository considered for the field guide, whether it was studied, and why.

Numbers in this file were taken on 2026-12-09 through the GitHub API, during the scouting pass that built the list. Each evidence file measures its repository again from a full clone. Where the two disagree, trust the evidence file.

## Criteria

A repository qualifies as a project to study when it is all four of these:

1. **Large**: a substantial codebase. As a guide: tens of thousands of lines, or many hundreds of commits.
2. **Long-lived**: months of real activity. As a guide: three months or more.
3. **Mostly model-written**: evidence that most of the code came from language-model agents. Evidence can be commit trailers, "Generated with" footers, agent commit authors, or a measured or explicit statement in the repository's own files. An author's statement made somewhere else counts only where the repository backs it.
4. **Run by one person or a tiny team**: as a guide, one to three people write most of the commits, bots excluded.

Popularity alone never qualifies a repository. A repository also has to show something that manages the work: agent instruction files, plans, specs, trackers, status or decision documents, CI gates or review bots. Without that there is nothing to study.

Five exceptions were studied on purpose and are marked below:

- Repositories named in the ask were studied whether or not they qualify.
- One baseline that fails the long-lived criterion (`anthropics/claudes-c-compiler`) was studied, because many later projects copy its way of handing out work.
- A few near-misses on size or age were studied for one specific practice. The row says which criterion they miss.
- Packaged methods were examined separately, under `evidence/methods/`.
- Second-round leads were chosen for one practice the first readers found unusually clear, mostly ways of checking a product against written intent. Some are teams or older projects that adopted agents late; each evidence file says how far its repository meets the criteria.

## The names in the ask

- **"voonhouse/crforge"**: no GitHub user or organisation called `voonhouse` exists. The only repository named `crforge` is `voonhous/crforge`, one letter different: "Headless game accurate Clash Royale simulator in Java for RL/AI training". That is the repository studied.
- **"gh/storytold"**: resolved to the GitHub organisation `storytold`, display name ArtCraft, with 94 public repositories. It is a company team with dozens of contributors, so it fails the tiny-team criterion. It was studied because it was named, and it serves as the team contrast. All 94 repositories are listed at the end of this file.
- **"kunchenguid/firstmate"**: as given.

## How candidates were found

Five scouting passes ran in parallel on 2026-12-09, each from a different angle:

1. **Practitioners**: people who write publicly about running a large agent-built project, followed back to their repositories.
2. **GitHub signals**: code, commit and repository search for agent trailers and management artefacts, filtered by size, age and authorship.
3. **Packaged methods**: spec-driven kits, agent task trackers, memory-bank conventions, decision records and the other methods below, with an adoption count for each.
4. **Course changes**: commits that delete or replace a method, or shrink an instruction file, plus published studies of instruction files.
5. **Ambitious builds**: compilers, engines, simulators and ports where agents wrote a hard system and the repository documents how the work was organised.

A second round came from the readers themselves: each reader listed leads, and the strongest 18 were read with the same brief (see "Round 2" below).

About 250 repositories and sources were considered. About 200 were measured one by one with the API. Thousands more were screened in batches through code search. The GitHub search API was rate-limited throughout, so some measurements are from the latest 100 commits only. The rows say which.

## Studied in depth

### Named in the ask

| Repository | Why | At selection | Evidence |
|---|---|---|---|
| voonhous/crforge | Named. A deterministic game simulator held tick for tick against recorded battles. | Created 2026-01-24; 1,259 commits; one person (about 97%); no agent trailers, so model authorship is inferred in the evidence file | `evidence/voonhous-crforge.md` |
| kunchenguid/firstmate | Named. An orchestrator for a crew of coding agents, developed with agents. | Created 2026-06-12; one main author plus outside contributors; thousands of issues and pull requests | `evidence/kunchenguid-firstmate.md` |
| storytold (ArtCraft) | Named. A team building about thirty "clean-room" apps in Rust with agents. Read as 15 repositories plus one survey of the organisation. | 94 public repositories; agent-era repositories created from 2025-09; many contributors | `evidence/storytold-*.md` (see the storytold table below) |

### Shortlist: projects that qualify

| Repository | Why it is here | At selection | Evidence |
|---|---|---|---|
| Dicklesworthstone/asupersync | The largest single-person agent-swarm repository found. It has dated plans superseded over time, numbered hardening analyses, JSONL audit queues and a definition-of-done checklist. | Created 2026-01-16; 26,057 commits; one person under two identities; about 46% of commits carry agent trailers (commit search) | `evidence/Dicklesworthstone-asupersync.md` |
| Dicklesworthstone/frankensqlite | A clean-room database port by the same author. Agents claim tasks through Beads, decisions go in a register, and conformance contracts are the measure of done. | Created 2026-02-07; 12,269 commits; one person; 94 of the latest 100 commits trailered | `evidence/Dicklesworthstone-frankensqlite.md` |
| Dicklesworthstone/mcp_agent_mail_rust | An agent-driven port. A feature-parity ledger checks the product against intent, and plan files are paired with execution TODO files. | Created 2026-02-05; 6,884 commits; one person; about 52% trailered | `evidence/Dicklesworthstone-mcp_agent_mail_rust.md` |
| gastownhall/beads | The agent task tracker most others copy, and it tracks its own work in itself. Also examined as a method. | Created 2025-10-12 (formerly steveyegge/beads); 11,686 commits; founder about 58% with several heavy contributors (a partial fit for the tiny-team criterion); 99 of the latest 100 trailered | `evidence/gastownhall-beads.md` |
| gastownhall/gastown | A multi-agent orchestrator whose agent roles commit under their own names, so the history shows how work is handed out. | Created 2025-12-16 (formerly steveyegge/gastown); 7,783 commits; founder about 62%; about 52% trailered | `evidence/gastownhall-gastown.md` |
| Aider-AI/aider | The only repository found that measures and publishes the share of each release the agent wrote. Three years long, with few management artefacts. | Created 2023-05-09; 13,138 commits; one person (about 96%); HISTORY.md reports 55-93% agent-written per release; inactive since 2026-05 | `evidence/Aider-AI-aider.md` |
| rue-language/rue | A language and compiler that the README calls an experiment in agent-assisted compiler engineering. A spec with coverage tracking, plus design and process docs. | First commit 2025-12; 4,870 commits; two humans plus an agent author (758 commits); about 25% Claude-trailered | `evidence/rue-language-rue.md` |
| ghuntley/cursed | The origin project of the Ralph loop, with `specs/` as persistent intent. Shows what an unattended loop leaves behind. | 2025-03 to 2025-09; 1,198 commits; one person. The scouts disagreed on the model-written evidence (agent thread trailers on about 259 commits, no Co-Authored-By trailers); the evidence file settles it | `evidence/ghuntley-cursed.md` |
| saurabhav88/EnviousWispr | A solo app whose process changed in public over months: from Beads to GitHub Issues, from many implementer agents to read-only agents, to tiered docs. | Created 2026-02-18; 2,888 commits; one person; about 34% trailered (recent commits untrailered) | `evidence/saurabhav88-EnviousWispr.md` |
| jasperfordesq-ai/Project-NEXUS | A production product, not a developer tool, built solo with agents for most of a year. It has rules on which documents are durable and which are scratch. | History from 2026-01-18; 10,277 commits; one person; about 71% marked | `evidence/jasperfordesq-ai-Project-NEXUS.md` |
| universaltill/universal-till | A two-person product (a till) run through Spec Kit specs at high commit volume. | Created 2025-09-08; 10,204 commits; two humans; about 59% marked | `evidence/universaltill-universal-till.md` |
| zudolab/zudo-doc | Mechanical drift checks between docs, templates, fixtures and CI, with a layered CLAUDE.md designed to stay small. | Created 2026-03-07; 7,133 commits; one person; about 39% trailered plus agent-authored commits | `evidence/zudolab-zudo-doc.md` |
| exponential-im/exponential | The longest-running solo example found. It moved through several management tools in sequence. | Created 2025-02-15; 2,925 commits; one person; about 28% marked overall, 82 of the latest 100 | `evidence/exponential-im-exponential.md` |
| tsz-org/tsz | A compiler whose conformance pass rate is written into commit messages, so the history reads as a progress meter. | Created 2026-01-17 (formerly mohsen1/tsz); 33,438 commits; one person (about 96%); about half of sampled commits trailered | `evidence/tsz-org-tsz.md` |
| pmatos/jsse | A JavaScript engine whose README says the owner wrote none of the code. Test-suite pass lists define done, alongside a trail of decision records. | Created 2026-01-27; 2,021 commits; one person; statement in the README | `evidence/pmatos-jsse.md` |
| hatter6822/seLe4n | The largest instruction-file growth and cut found: one change removed about 14,000 lines each from CLAUDE.md and AGENTS.md. | Created 2026-02-14; 6,666 commits; agent author 'claude' on 5,111 | `evidence/hatter6822-seLe4n.md` |
| graphty-org/graphty-monorepo | An agent account is the top committer. Heavy CI gates, and a CLAUDE.md shrink that moved rules to where they apply. | Created 2025-12-24; 28,251 commits; one human plus an agent account | `evidence/graphty-org-graphty-monorepo.md` |
| peterjpitcher/the-anchor-management-tools | Twenty months, solo. A planning directory with project, requirements, roadmap, state and phases, plus dated specs, reviews and audits. | Created 2025-03-29; 3,933 commits; one person; 99 of the latest 100 trailered | `evidence/peterjpitcher-the-anchor-management-tools.md` |
| nick-boey/Homespun | A full arc: Spec Kit was replaced by OpenSpec, then the project was archived. | 2026-01-02 to 2026-06-03 (archived); 1,288 commits; one person plus bots; 80 of the latest 100 trailered | `evidence/nick-boey-Homespun.md` |
| climate-federation/legoESM | Probably the largest public repository run with the Ralph loop: scientific code behind a physics-validation gate. | Created 2026-02-28; 24,657 commits; two people; about 76% Claude-trailered | `evidence/climate-federation-legoESM.md` |
| kenn-io/msgvault | Constitution and product documents for intent, a review-fix plan that records deferred review findings, and a separate agent-review tool used as a gate. | Created 2026-01-28 (formerly wesm/msgvault); 1,709 commits; three to four humans (a partial fit); about 29% trailered | `evidence/kenn-io-msgvault.md` |
| youngbryan97/aura | Agent identities author nearly every commit. Intent is checked through claims matrices and a documentation status map. | History from 2026-02-23; 15,562 commits; one human | `evidence/youngbryan97-aura.md` |
| MrLesk/Backlog.md | A file-based task tracker whose README says agents working through it write nearly all of its own code. Also examined as a method. | Created 2025-06-04; 1,580 commits; one person; statement in the README | `evidence/MrLesk-Backlog.md.md` |
| EmpiricaAI/empirica | Solo and heavily agent-written for over a year. It tracks and gates agent work with Beads plus its own tooling. | History from 2025-09-26; 5,153 commits; one person (99%); about 76% marked | `evidence/EmpiricaAI-empirica.md` |
| smsharma/clax | Scientific software with a progress file used as long-term memory and validation logs against a reference implementation. Near-miss on size. | Created 2026-02-07; 453 commits; two people; 88 of the latest 100 trailered | `evidence/smsharma-clax.md` |
| jeffreyp/goread2 | A small, long-running hobby product, almost entirely agent-written: the contrast to the giants. | Created 2025-07-27; 1,150 commits; one person; about 80% marked | `evidence/jeffreyp-goread2.md` |
| ruvnet/ruflo | A large agent harness by one person, known for large claims. Its verification folder is an unusual answer to what can be trusted; read critically. | Created 2025-06-02 (formerly claude-flow); 10,761 commits; one person (about 86%); about 32% trailered | `evidence/ruvnet-ruflo.md` |
| PIsberg/llm-fw | A solo Spec Kit project that uses strong verification gates (mutation testing, an LLM-judge test suite) in place of human reading. | Created 2026-05-30; 1,931 commits; one person; about 55% trailered | `evidence/PIsberg-llm-fw.md` |
| jlevy/squares | A research codebase where the agent identity authors most commits. It has documents on epistemics, defects and operating rules. Near-miss on age (about 5 months). | Created 2026-07-14; 12,745 commits; one human plus 'claude' (7,894) | `evidence/jlevy-squares.md` |
| 2389-research/orrery | A contracts directory and a scenarios file act as an intent check. | Created 2026-03-27; 1,013 commits; one main author; 77 of the latest 100 trailered | `evidence/2389-research-orrery.md` |
| spec-kitty/spec-kitty | Possibly the largest public repository built with its own spec method. | Created 2025-10-09; 22,001 commits; two humans plus an agent author (3,087) | `evidence/spec-kitty-spec-kitty.md` |
| kunchenguid/no-mistakes | A validation pipeline by the same author as firstmate, with tests that assert properties of the CI and release workflows. Near-miss on size. | Created 2026-04-05; 978 commits; one maintainer plus drive-by contributors; about 32% trailered | `evidence/kunchenguid-no-mistakes.md` |

### Shortlist: course changes (what people tried and dropped)

These were found by searching for commits that delete or replace a method or shrink an instruction file. Each qualifies or nearly qualifies on its own.

| Repository | The course change | At selection | Evidence |
|---|---|---|---|
| williamblair333/Uncle-J-s-Refinery | Many artefacts manage the work: handoff files, PRD, product, roadmap, standards, change fragments, requests, state and a loop harness. CLAUDE.md was trimmed under a size cap. | Created 2026-04-20; 2,359 commits; one person; 49 of the latest 100 trailered | `evidence/williamblair333-Uncle-J-s-Refinery.md` |
| wdcossey/Avonic | CLAUDE.md was cut from 85 KB to 51 KB, with notes moved into per-component docs. | Created 2026-03-15; 1,130 commits; one person; 71 of the latest 100 trailered | `evidence/wdcossey-Avonic.md` |
| HadrienT/quant-modeling | CLAUDE.md content was moved into on-demand skills "without losing information". | Created 2026-01-05; 961 commits; one person; 64 of the latest 100 trailered | `evidence/HadrienT-quant-modeling.md` |
| abdelrahmannasr/yadflow | Started on BMAD, then removed it from its own engine as an epic of its home-grown planning system. | Created 2026-06-04; 2,439 commits; one person; 37 of the latest 100 trailered | `evidence/abdelrahmannasr-yadflow.md` |
| AntaresAndBharani/crosstrainingapp | Removed Spec Kit entirely (about 14,200 lines across 60 files). | Created 2026-06-28; 389 squash commits over 700+ pull requests; one person; 45 of the latest 100 trailered | `evidence/AntaresAndBharani-crosstrainingapp.md` |
| erpvarsha-star/forge-os-trial | The sharpest instruction-file cut found (CLAUDE.md from 4,068 lines to 191, with history moved to an archive), plus a PENDING list and handoff files between agent vendors. Near-miss on age (about 4 months). | Created 2026-08-02; 579 commits; agent author 507 | `evidence/erpvarsha-star-forge-os-trial.md` |
| bulletbiter99/air-action-sports | CLAUDE.md split from about 1,585 lines into scoped files and a milestone archive. | Created 2026-04-04; 842 commits; one person; 67 of the latest 100 trailered | `evidence/bulletbiter99-air-action-sports.md` |
| bobmatnyc/claude-mpm | A long-running solo agent framework whose author switched task-tracking systems. | Created 2025-07-25; 4,572 commits; one person (about 91%); 74 of the latest 100 trailered | `evidence/bobmatnyc-claude-mpm.md` |

### Baseline outside the criteria

| Repository | Why | At selection | Evidence |
|---|---|---|---|
| anthropics/claudes-c-compiler | Fails long-lived: about three weeks of agent work. Studied because it is the reference design for file-based task claiming and an ideas backlog, which later projects copy. | Created 2026-02-04; 3,982 commits; agent author on 3,980 | `evidence/anthropics-claudes-c-compiler.md` |

### Round 2: leads from the first readers

The first readers named repositories that show one practice unusually clearly, mostly ways of checking a product against written intent. The strongest leads were read in a second round with the same brief. Numbers at selection are from the GitHub API on 2026-12-09 (default-branch commit count). Qualification is measured in each evidence file; several of these are teams or long-lived projects that adopted agents late, and the evidence file says so.

| Repository | Why it is here | At selection | Evidence |
|---|---|---|---|
| Dicklesworthstone/beads_viewer | The owner's 'reality check': README promises become gap epics with a 'Done when' line and are re-scored. The closest real match found to the hypothesis (lead from the Beads method reader). | Created 2025-11-26; 2,527 commits; one person | `evidence/Dicklesworthstone-beads_viewer.md` |
| gematik/zero-lab | Rules kept in docs; each gap between rules and code becomes a task (lead from the Backlog.md method reader). | Created 2024-02-26; 2,083 commits; organisation account | `evidence/gematik-zero-lab.md` |
| Smana/cloud-native-ref | A verify-spec step and verification tables of design criterion against result (lead from the Superpowers method reader). Long-lived, moved into agent-era practice. | Created 2023-10-02; 4,567 commits | `evidence/Smana-cloud-native-ref.md` |
| elie222/rakazo | VISION.md plus PRODUCT.md with a status line and known gaps per capability (lead from the Vision method reader). | Created 2026-08-13; 6,158 commits | `evidence/elie222-rakazo.md` |
| Escherbridge/fractalengine | A doneness ledger, an accountability log and a nine-status scheme (lead from the Conductor method reader). | Created 2026-03-21; 1,673 commits | `evidence/Escherbridge-fractalengine.md` |
| sirixdb/sirix | A pull-request template with a per-rule vision check and a contract class that gates merges, in a project started in 2012 (lead from the Vision method reader). | Created 2012-06-09; 5,408 commits | `evidence/sirixdb-sirix.md` |
| aqm857886159/Nomi | A plan index with a seven-state status legend, a doc-status ratchet gate, a delivery ledger and direction checks (lead from the Superpowers method reader). | Created 2026-05-04; 14,949 commits | `evidence/aqm857886159-Nomi.md` |
| lraulin/planner | About 215 specs and a 1,549-line roadmap ledger kept with Agent OS (lead from the Agent OS method reader). | Created 2026-07-26; 1,892 commits | `evidence/lraulin-planner.md` |
| ZeromatterOSS/slug | One living plan as the scheduling ledger, compacted into archive indexes, with a status-checking script (lead from the research-plan-implement method reader). | Created 2026-05-12; 5,735 commits | `evidence/ZeromatterOSS-slug.md` |
| Hexalith/Hexalith.EventStore | The heaviest BMAD use found, with a deferred-work ledger of about 7,000 lines (lead from the BMAD method reader). | Created 2026-02-11; 3,936 commits | `evidence/Hexalith-Hexalith.EventStore.md` |
| rvdbreemen/OTGW-firmware | Decision records turned into CI checks, a shared instruction block guarded by a test, and a log of the maintainer's directives, in a project started in 2020 (lead from the decision-records and Backlog.md method readers). | Created 2020-10-25; 8,638 commits | `evidence/rvdbreemen-OTGW-firmware.md` |
| Runfusion/Fusion | A 75 KB AGENTS.md, a flake register and frozen plan statuses: a counterexample case (lead from the compound-engineering method reader). | Created 2026-04-13; 14,466 commits | `evidence/Runfusion-Fusion.md` |
| uzh-bf/klicker-uzh | Decision records, area guides and a lessons folder, with an explicit ban on index and log files, in a project started in 2017 (lead from the compound-engineering method reader). | Created 2017-05-16; 9,769 commits | `evidence/uzh-bf-klicker-uzh.md` |
| quarto-dev/q2 | A tracker of about 3,000 items alongside about 2,000 plan files (lead from the Beads method reader). | Created 2025-12-04; 5,732 commits | `evidence/quarto-dev-q2.md` |
| singlepagestartup/singlepagestartup | Adopted research-plan-implement in 2026 on a project started in 2023, with project-board status gates, per-issue logs and retros (lead from the research-plan-implement method reader). | Created 2023-02-13; 4,809 commits | `evidence/singlepagestartup-singlepagestartup.md` |
| FHFHockey-dev/fhfhockey.com | Reconciliation documents between intent, status and code, plus task diaries (lead from the AI-dev-tasks method reader). | Created 2022-07-06; 4,837 commits | `evidence/FHFHockey-dev-fhfhockey.com.md` |
| skyoxu/lastking | Intent turned into obligations, acceptance checklists and test references (lead from the Taskmaster method reader). Near-miss on size: read as a direct example of the hypothesis. | Created 2026-02-08; 588 commits | `evidence/skyoxu-lastking.md` |
| TeFuirnever/Murmur | A vision document plus a full audit turned into backlog tasks that cite the audit (lead from the tasks-axi method reader). Near-miss on size: read as a direct example of the hypothesis. | Created 2026-05-10; 621 commits | `evidence/TeFuirnever-Murmur.md` |

## Packaged methods examined

Each method is examined in its own repository and history, and also in real repositories that adopted it: when they added it, whether they kept it, and what it looks like in use.

| Method | Family | Repository | Evidence |
|---|---|---|---|
| Spec Kit | Spec-driven kit | github/spec-kit | `evidence/methods/spec-kit.md` |
| OpenSpec | Spec-driven kit | Fission-AI/OpenSpec | `evidence/methods/openspec.md` |
| BMAD Method | Spec-driven kit and process pack | bmad-code-org/BMAD-METHOD | `evidence/methods/bmad-method.md` |
| GSD | Spec-driven kit with state and roadmap files | open-gsd/gsd-core (and the archived gsd-build/get-shit-done) | `evidence/methods/gsd.md` |
| Kiro-style specs | Spec-driven kit (requirements, design, tasks) | gotalab/cc-sdd | `evidence/methods/kiro-specs.md` |
| Agent OS | Spec-driven kit, later standards only | buildermethods/agent-os | `evidence/methods/agent-os.md` |
| Spec Workflow MCP | Spec workflow with a human approval gate per phase | Pimzino/spec-workflow-mcp | `evidence/methods/spec-workflow-mcp.md` |
| Beads | Agent task tracker | gastownhall/beads | `evidence/methods/beads.md` |
| Backlog.md | Agent task tracker | MrLesk/Backlog.md | `evidence/methods/backlog-md.md` |
| Taskmaster | Agent task tracker | eyaltoledano/claude-task-master | `evidence/methods/taskmaster.md` |
| CCPM | Agent task tracker on GitHub Issues | automazeio/ccpm | `evidence/methods/ccpm.md` |
| tasks-axi | Agent task tracker | kunchenguid/tasks-axi | `evidence/methods/tasks-axi.md` |
| Memory bank | Memory-bank convention | nickbaumann98/cline_docs and its Roo and Cursor descendants | `evidence/methods/memory-bank.md` |
| Decision records | Decision records | npryce/adr-tools, adr/madr, thomvaill/log4brains | `evidence/methods/decision-records.md` |
| Ralph loop | Loop method | ghuntley/how-to-ralph-wiggum and its packagings | `evidence/methods/ralph-loop.md` |
| Superpowers | Process and skill pack | obra/superpowers | `evidence/methods/superpowers.md` |
| Compound engineering | Process pack with a learnings store | EveryInc/compound-engineering-plugin | `evidence/methods/compound-engineering.md` |
| AI dev tasks | Prompt workflow (PRD, then tasks) | snarktank/ai-dev-tasks | `evidence/methods/ai-dev-tasks.md` |
| Research, plan, implement | Prompt workflow with a shared thoughts directory | humanlayer/humanlayer | `evidence/methods/research-plan-implement.md` |
| Conductor | Context files and a tracks ledger | gemini-cli-extensions/conductor | `evidence/methods/conductor.md` |
| AGENTS.md | Instruction-file convention | agentsmd/agents.md | `evidence/methods/agents-md.md` |
| Vision | Intent document, stress-tested | kunchenguid/vision | `evidence/methods/vision.md` |
| Backpass | Instruction files trained from history | kunchenguid/backpass | `evidence/methods/backpass.md` |

## Sources outside repositories

The course-changes pass found published studies of agent instruction files, spec-driven development and agent-authored pull requests. They are checked and summarised in `evidence/literature.md`. The guide uses them only as context, never in place of repository evidence.

## Considered and not studied

One row per repository or group. The scout column names the pass that found it. Reasons are condensed from the scouts' measurements.

| Repository | Reason | Scout |
|---|---|---|
| aislopware/slopty | Fails long-lived: about 7 weeks of activity, then archived. | abandonment |
| alex-zaporozhan/medCore | 108 commits; the author's main 385k-line project is under NDA and not public. | practitioners |
| amalik/convoke-agents | A heavy BMAD adopter (898 commits in _bmad), but the model-written share is not shown (51 Claude-trailered commits; 1 of the latest 100). | methods |
| amantus-ai/vibetunnel | Model-written share weakly backed in the repository (15% of history trailered, none of the latest 100); inactive since Aug 2026. | github-signals,practitioners |
| Anantys-oss/koan | Near-miss: about half the 3,496 commits are marked, but the top author is the project's own improvement bot and two humans share the rest; it is a bot that improves code rather than a managed product. | github-signals |
| andrew/git-pkgs | Archived after 3 weeks (156 commits); continued as git-pkgs/git-pkgs. | practitioners |
| anthropics/claude-plugins-official | Hosts the official Ralph loop plugin; covered in evidence/methods/ralph-loop.md. | methods |
| aomi-labs/aomi | Team of four or more (CeciliaZ030, arixon.eth, Han, h4n0); 30% marked. | github-signals |
| artifact-keeper/artifact-keeper-web | 0 trailers in the latest 100 commits. | github-signals |
| aws/aws-emulator | Corporate project with no visible steering humans; about 7 weeks of public history. | ambitious-builds,practitioners |
| aws/aws-emulator-evaluation-suite | Companion fidelity suite to aws/aws-emulator, with only 5 commits. Folded into the aws/aws-emulator entry. | ambitious-builds |
| badlogic/pi-mono | 11851 commits, but only 29 marked, and no in-repo statement that most code is model-written. Many contributors (Armin Ronacher 1105 and others). | github-signals |
| basicalex/agent-ops-cockpit | Borderline model-written share (26 of the latest 100 trailered); its Taskmaster retirement is examined in evidence/methods/taskmaster.md. | abandonment |
| braio-ai/verborra | 0 of 100 commits carry trailers. Adopted an external 'Mangal Git template' and removed its own extra process material. Model-written evidence is lacking. | abandonment |
| BrokkAi/mjolnir | Qualifies (two people, 14,846 commits, 47% trailered) but only 7 months old; not read, because automated quality gates are covered by other reads (graphty-monorepo, llm-fw, no-mistakes). | github-signals |
| cameronzucker/tuxlink | 5675 commits, 4019 marked, solo, but active only Apr to Aug 2026 (4 months) and since abandoned. Borderline on longevity. | github-signals |
| cedricziel/assistant | Qualifies; not read separately. Spec-tool use is covered by the Spec Kit and OpenSpec method files and by universal-till and Homespun. | github-signals |
| chatml/chatml | Found from a 'built 100% with AI' article; 53 stars, created Jan 2026. Not measured further (search rate-limited), so its commit count and authorship were not checked. | github-signals |
| chetjones003/GoSurvey | 53% marked, but three human authors and a smaller, younger project (7 months). Weaker than the selected. | github-signals |
| Chronote-gg/Chronote | 12 of 100 recent commits marked; the overall share is low. | github-signals |
| cloudflare/vinext | Corporate team; 0 of the latest 100 commits trailered; the AI-written claim lives in a blog post, not the repository. | ambitious-builds,practitioners |
| code-yeongyu/oh-my-opencode | Huge (42,421 commits) but only 3% carry agent trailers; model-written share not shown. | github-signals |
| coleam00/Archon | Model-written share weak over the full history (11% trailered); its PRP method has low adoption. | practitioners |
| coleam00/context-engineering-intro | PRP origin, 25 commits; not examined. | methods |
| congyuemao/claude-nes | A NES emulator built in one night (32 commits, created 2026-12-08). Too small and short. | ambitious-builds |
| darkmatter/nixmac | Team (czxtm, scottmcmaster, CasLinden...); 4 of 100 marked. | github-signals |
| dbreunig/nesformer | A single-commit dump. | ambitious-builds |
| dbreunig/whenwords | A spec-only library with no code (14 commits). | ambitious-builds |
| delightful-ai/beads-rs | Rich spec docs (SPEC.md, REALTIME_PLAN.md, CRDT_OVERHAUL.md, INVESTIGATION-*), but only 58 of 1570 commits marked (4%). Near-miss on evidence. | github-signals |
| dfrojas/yubarta | Too small (88 commits); its switch from OpenSpec to decision records is examined in evidence/methods/openspec.md. | abandonment |
| dibstern/conduit | Near-miss: solo, 6,525 commits, .beads, CONTEXT.md and GLOSSARY.md, but only 458 commits carry agent markers, so the model-written share is not shown. | github-signals |
| Dicklesworthstone/coding_agent_session_search | Same author and method as the three Dicklesworthstone repositories read; not read separately. | github-signals,practitioners |
| Dicklesworthstone/frankenlibc | Same author and method as frankensqlite, which was read. | ambitious-builds |
| Dicklesworthstone/frankenpandas | Same author and method as frankensqlite (read); only 7 of the latest 100 commits trailered. | ambitious-builds |
| Dicklesworthstone/frankentui | Same author and method; trailers rare recently (2 of the latest 100). | ambitious-builds,practitioners |
| Dicklesworthstone/mcp_agent_mail | Deprecated Python original of mcp_agent_mail_rust; used only for comparison from that read. | practitioners |
| Dicklesworthstone/ntm | Same author and method as the repositories read; it is the orchestration tool of that method rather than a separate way of managing a project. | practitioners |
| different-ai/openwork | Team-run (ben, reachjalil, OmarMcAdam, yomgui...); 1 trailer in the latest 100 commits. | github-signals |
| Dimillian/CodexMonitor | 972 commits; 0 trailers; active only Jan to Mar 2026 (under 3 months). | github-signals |
| earendil-works/absurd | Armin Ronacher's durable-execution experiment: 319 commits, 0 trailers in the latest 100. Too small and unbacked. | practitioners |
| earendil-works/pi | Model-written share not backed in the repository (2% trailered); the authors' statements are outside it. | practitioners |
| edisonmalasan/spectre-mail | 752 commits but only about 2 months old, with 0 trailers across 300 commits. Removed OpenSpec (PR #274). | abandonment |
| embedding-shapes/one-agent-one-browser | A browser built with one Codex agent in 3 days (51 commits, about 20k lines). Too short. | ambitious-builds |
| emdash-cms/emdash | Team project (several contributors with 200+ commits each); 3 of the latest 100 commits trailered. | ambitious-builds |
| EmilStenstrom/justhtml | Solo and long-lived with a public write-up about agent work, but no repository-backed evidence of model authorship (2 Copilot trailers; no statement in the repository) and modest code size. | ambitious-builds,practitioners |
| eppu-peltonen/paja | Too young (created 2026-11-24). | abandonment |
| eusholli/tabula-rasa | Returns 404 (the upstream template is private or renamed). Its instance tabula-rasa-net is listed instead. | abandonment |
| eusholli/tabula-rasa-net | Borderline longevity (about 4 months); its memory-bank retirement is examined in evidence/methods/memory-bank.md. | abandonment |
| ficfic/incrgame | Author 'claude' has all 435 commits, but the project ran only about 1 month (2026-07-25 to 08-23). | abandonment |
| frankbria/ralph-claude-code | A packaging of the Ralph loop; covered in evidence/methods/ralph-loop.md. | methods |
| frostney/GocciaScript | Model-written share only partly evidenced (Cursor trailers on 16-36% of sampled commits); pmatos/jsse covers the same kind of build. | ambitious-builds |
| gannonh/kata-symphony | 1,549 commits (gannonh 1,283), but only 13 of the latest 100 have trailers. Partial evidence. | methods |
| gastownhall/gascity | Companion SDK to gastown with a larger human team; not read. | practitioners |
| ghuntley/gamma-crown | An alpha-beta-CROWN port to Rust, but a 3-commit snapshot. No history. | ambitious-builds |
| ghuntley/lean5 | A Lean 4 port to Rust, but only a 6-commit snapshot (author andrewdyates). No history to study. | ambitious-builds |
| ghuntley/loom | An AI developer platform (2390 commits, 54 of the latest 100 with trailers), but the dated history covers only Oct to Dec 2026 (it looks rewritten) and it is not an ambitious-systems build. | ambitious-builds |
| ghuntley/overalls | Proprietary licence, and one scout found the dated history looks rewritten; not read. | practitioners |
| ghuntley/rio-build | No model-written evidence (0 of the latest 100 trailered), and 6,130 commits sit on a repository created and pushed the same day. | ambitious-builds |
| ghuntley/scxmljs | An SCXML interpreter with only 27 commits. | ambitious-builds |
| git-pkgs/git-pkgs | 550 commits, 100 of them dependabot; trailers 5/100. Too small and weakly evidenced. | practitioners |
| GrahamDumpleton/wrapture | 303 commits over 3 months; the author says every line is AI-written, but the repository has 1 Claude mention and is small. | practitioners |
| GreatScottyMac/roo-code-memory-bank | Covered in evidence/methods/memory-bank.md. | methods |
| gsd-build/get-shit-done | Archived; its history continues in open-gsd/gsd-core, covered in evidence/methods/gsd.md. | methods |
| HannesOberreiter/btree | Human project since 2020; 0 trailers. Only removed BMAD markers from AGENTS.md. | abandonment |
| Harper Reed spec.md / prompt_plan.md / todo.md workflow | A blog-defined workflow with no canonical repository; file-name counts are contaminated by the Ralph loop's PROMPT_plan.md. | methods |
| harperreed/* (personal repos) | The 30 most recently pushed personal repositories are all small; followed to his company instead, which produced 2389-research/orrery (read). | practitioners |
| Healdan-Project/healdan | Fork of LogicalDOC, a human codebase, with several major authors (coffeemuse 2329, car031 1899). | abandonment |
| hiwavebrowser/hiwave | The umbrella repo; 800 of 982 commits come from a github-actions bot. Code lives in submodules. Folded into the hiwave-windows entry. | ambitious-builds |
| hiwavebrowser/hiwave-windows | Borderline size (465 commits) with long gaps in activity. | ambitious-builds |
| Intense-Visions/harness-engineering | 6,801 commits by chadjw with STRATEGY.md, but 0 of the latest 100 have trailers. Model-written not shown. | methods |
| itechmeat/open-second-brain | OpenSpec adopter; 369 commits, 0 of the latest 100 have trailers. Too small and unshown as a project. | methods |
| jdx/fnox | 1084 commits, of which 348 are renovate; 446 marked (41%). Small codebase (9 MB repo). Borderline. | github-signals |
| jdx/hk | History back to Jan 2024 is largely pre-agent; 608 of 2197 marked. | github-signals |
| jlevy/tbd | The tracker used inside jlevy/squares, which was read; not examined as a separate method. | methods |
| joelklabo/klabo.world | 0 trailers in the latest 100 commits. | github-signals |
| juanpflores/GocciaScript | A copy of frostney/GocciaScript created 2026-10-21. Use the original. | ambitious-builds |
| junyudev/nodex | Qualifies; not read (capacity). Its CONTEXT.md and change-file practice is kept as a lead. | github-signals |
| jush-ai/jush | 6360 solo commits but only 8 marked; no evidence. | github-signals |
| kenn-io/roborev | The review tool used by kenn-io/msgvault; examined there as its gate, not read separately. | practitioners |
| kirodotdev/Kiro | Kiro is a closed IDE; this repository holds issues and docs only. The Kiro spec format is examined through gotalab/cc-sdd. | methods |
| kosred/Neoethos | 825 of 1133 commits marked, solo, but only about 5 months of activity (May to Oct 2026) and a small repository. Borderline; not included. | github-signals |
| kunchenguid/axi | 213 commits, too small. | practitioners |
| kunchenguid/gnhf | 165 commits, too small (same author as firstmate). | practitioners |
| kunchenguid/kun | 123 commits, a content and skills repository, not a codebase. | practitioners |
| kunchenguid/lavish-axi | 288 commits, too small (trailers 16/100). | practitioners |
| kunchenguid/tasks-axi / kunchenguid/vision / kunchenguid/backpass | Each too small to be a project read; examined as methods. | methods |
| kunchenguid/treehouse | 149 commits, too small. | practitioners |
| LalitMaganti/syntaqlite | Solo and 10 months old with a widely read write-up, but only 3 Claude trailers in the history and the author says parts were hand-written. | practitioners |
| Lanlan13-14/zephyr | 2,149 commits with many *_FIX_PLAN.md files, but 0 trailers. Authorship by agents ('Minis Bot') is unclear. | methods |
| lcmonteiro/chatinho | Borderline size and age; its removal of OpenSpec is examined in evidence/methods/openspec.md. | abandonment |
| leshchenko1979/fast_bitrix24 | Long-lived human project since 2020; 0 of 100 commits carry trailers. Removed Memory Bank docs (ef99be68). | abandonment |
| manaflow-ai/cmux | High trailer rate (92/100), but four main human authors (lawrencecchen 7854, austinywang 7592, teamleaderleo 3569, azooz 1882): beyond a tiny team. | github-signals |
| masquevil/idea-studio | Too small (18 commits). Memory bank replaced by AGENTS.md (85f231d2). | abandonment |
| McFredward/TableTop-Beamer | Examined as a GSD adopter in evidence/methods/gsd.md. | methods |
| miku/siskin, damus-io/notedeck, speccytools/fusex, fuse-emulator/fuse and its forks, debrief/debrief, n8n-io/n8n, pingcap/tidb, chromium/chromium | Old human-written projects or teams that merely contain agent files (beads, CLAUDE.md, etc.). | github-signals |
| MinhMPA/clax-pt | A sibling of smsharma/clax that shares the same history (404 commits). Folded into the clax entry. | ambitious-builds |
| mitchellh/ghostty | Mostly human-written, with a team of core maintainers (trailers 14/100). | practitioners |
| mloda-ai/mloda-registry | 0 of 100 commits carry trailers; small org. Dropped the memory bank (baf9e701, PR #357). | abandonment |
| monocongo/climate_indices | Human project since 2017; 1 of 100 commits carries a trailer. Removed BMAD artifacts (98b451c8, PR #870). | abandonment |
| Mpaape/AurumCode | Only 38 of 2525 commits marked; active months 4. | github-signals |
| mvanhorn/printing-press-library | Bot-dominated (github-actions 2,329) library of generated CLIs with several human authors. Kept only as a compound-engineering adopter. | methods |
| netzhuffle/parmelae-bot | Human project since 2016; 0 of 100 commits carry trailers. Removed Taskmaster integration (016f56dd). | abandonment |
| nickeprice/TheFishReport | Fails long-lived (about 7 weeks); its memory-bank removal is examined in evidence/methods/memory-bank.md. | abandonment |
| noamsto/houston | Model-written share not shown (0 of the latest 100 commits trailered). | abandonment |
| Noniv/web-ocean, Noniv/atlantis, Julian-Ivanov/jarvis-voice-assistant, GLAUCOMA82/OldPhoneDeck, zubair-trabzada/holo-gestures and similar 'Built with Claude Code' repository-search hits | Small demos or single-file apps, not large long-lived projects. | github-signals |
| obra/superpowers-chrome | Small (341 commits, 1.6 MB), no trailers in the latest 100. | practitioners |
| open-gsd/gsd-pi | GSD 2 continuation; covered in evidence/methods/gsd.md. | methods |
| openclaw/openclaw | Huge (139,032 commits) but no longer a tiny team: the founder has 51% of commits with several other heavy human contributors and bots; agent trailers are rare (24 Codex trailers). | practitioners |
| openclaw/Peekaboo | Model-written share weakly backed in the repository (13% trailered, possibly including human co-authors). | practitioners |
| oryx-labs/oryxos | Team project (many authors); 3 of 100 marked. | github-signals,methods |
| oven-sh/bun | Its Zig-to-Rust port was agent-driven, but the project has a large multi-person team (Jarred-Sumner 8738, robobun 3102, dylan-conway 1587, and others). | ambitious-builds |
| Pauli-Group/Hegemon | 0 agent markers in 2179 commits. | github-signals |
| pingdotgg/t3code | 17702 commits, but a broad team (juliusmarminge 6550, t3dotgg 1308, saphid 1125, others); trailers 7/100. | practitioners |
| protoLabsAI/protoMaker | Near-miss: 6,666 commits, half marked, but its history includes an upstream project with other main authors, so authorship is mixed. | github-signals |
| purplefish-ai/factory-factory | Near-miss. 2574 commits, 986 marked (38%), martin-purplefish 2136, Jan to Dec 2026. Plausible, but weaker than those listed. | github-signals |
| pydantic/monty | Team (samuelcolvin 538, davidhewitt 217, rewitt94 106 and others); trailers only 19/100. | ambitious-builds,practitioners |
| Random commit-search hits (cyhuh7950/Daon2_User, NoahBPeterson/spore-decomp, deliveryatkh-max/isteel-app, etc.) | Commit search for agent trailers surfaces mostly small personal repositories; not measured further because they were unlikely to be large or long-lived. | github-signals |
| repomirrorhq/repomirror | A hackathon port tool (56 commits over 3 days, Aug 2025). Too small and short, though it has prompt.md and IMPLEMENTATION_PLAN. | ambitious-builds |
| Resonant-Jones/Codexify | 7001 commits but only 151 marked (2%). | github-signals |
| robertelee78/hf2q | Qualifies; not read separately. Its memory-bank use is examined in evidence/methods/memory-bank.md. | github-signals |
| robertzengcn/aiFetchly | 6816 commits, solo, with .planning/.specify/.taskmaster, but only 676 marked (10%), and no in-repo statement found. Near-miss on model-written evidence. | github-signals |
| roborev-dev/roborev | Same tool as kenn-io/roborev; authorship split among several people. | github-signals |
| rustyrazorblade/easy-db-lab | Human project since 2020; 1 of 100 commits carries a trailer. Spec Kit to OpenSpec migration (9f4732e0). | abandonment |
| ruvnet/claude-flow | Renamed; read as ruvnet/ruflo. | github-signals,methods |
| s0s0s0/Browser_GBA_Emulator | Fails long-lived: all work falls in February 2026. | ambitious-builds |
| Sanghel/expense-manager | Borderline size; its two spec-tool changes are examined in evidence/methods/openspec.md. | abandonment |
| sdgoij/slag | Near-miss: 0 trailers and no statement that agents wrote it. | ambitious-builds |
| shanraisshan/claude-code-best-practice, filipecalegario/awesome-vibe-coding, hesreallyhim/awesome-claude-code, jqueryscript/awesome-claude-code | Awesome lists or guides, not projects. The lists catalogue tools rather than showcasing large agent-built products. | github-signals |
| simonw/justjshtml | A JS port of justhtml, 52 commits over about 1 month. Too small. | ambitious-builds |
| simonw/micro-javascript | A Python port of MicroQuickJS (95 commits, all in Dec 2025, claude 67). Too small and short. | ambitious-builds |
| simonw/research | 493 commits, 234 by the 'claude' identity, but a collection of separate research spikes, not a managed project. | practitioners |
| simonw/sqlite-utils | Started in 2018 and mostly human-written. Only the 4.0 release was largely Claude-written (33 'claude' author commits). | practitioners |
| simonw/tools | Description says 'almost entirely generated using LLMs', with 1460 commits and 174 Claude trailers, but it is a collection of small single-file HTML tools, not one large codebase. | practitioners |
| slopus/happy | 0 trailers in the latest 100 commits; two main authors; no measured agent share. | github-signals |
| slowdini/slow-powers | Fork-like skills repo with obra (354) and other contributors, so not one person's product. | abandonment |
| snarktank/ralph | A packaging of the Ralph loop; covered in evidence/methods/ralph-loop.md. | methods |
| specstoryai (SpecStory .specstory/history) | A closed-source extension with tiny public repos (agent-skills, 35 stars). Not measurable as a method repository. | methods |
| steipete/agent-scripts | Small shared rules and scripts repository (716 commits, 2 MB). Cite it as the cross-repository instruction source for the Steinberger repositories. | practitioners |
| steipete/CodexBar | 7938 commits, but steipete has only 63% with many external contributors, and no trailers in the latest 100. The model-written claim is not backed in the repository. | github-signals,practitioners |
| steipete/gogcli | 2046 commits, steipete 76%, but 0 trailers in the latest 100 and no in-repository statement. | practitioners |
| steipete/mcporter | Only 34 of 1048 commits marked; no in-repo evidence found. | github-signals |
| steipete/Peekaboo | Only 340 of 3940 commits marked; no in-repo statement of model authorship found. | github-signals |
| steipete/summarize | 2289 commits, steipete 90%, but 0 trailers in the latest 100 and no in-repository statement. | practitioners |
| steveklabnik/rue | A fork of rue-language/rue; the original was read. | ambitious-builds |
| steveyegge/beads | Renamed; read as gastownhall/beads. | abandonment,github-signals |
| steveyegge/efrit | Borderline size (632 commits); its later adoption of Beads is noted in the Beads files. | practitioners |
| steveyegge/gastown | Renamed; read as gastownhall/gastown. | abandonment,github-signals |
| steveyegge/vc | 1123 commits (Yegge only, trailers 40/100), but active only Oct to Nov 2025 (about 1.5 months). Near-miss; ISSUE_POLLUTION_ANALYSIS.md and DOGFOODING.md are worth citing. | practitioners |
| styler-ai/ProjectAtlas | Heavy OpenSpec plus memory-bank adopter (1,649 commits, 612 in openspec/, styler-ai 1,454), but 0 trailer commits by commit search. Model-written not shown; near-miss. | methods |
| subsy/ralph-tui | 1,652 commits (subsy 1,063, 'AI Agent' 331), but only 38 co-authored-by: claude. Used as a beads adopter only. | methods |
| thedotmack/claude-mem | Near-miss: qualifies on the numbers (5,383 commits, 53% marked), but the contributor tail is long; not read (capacity). | github-signals |
| tiann/hapi | 305 of 2141 commits marked (14%); many contributors. | github-signals |
| tiendvd01/herdsman | Too young (created 2026-11-21) and 0 trailers. Removed Spec Kit (0bc1034c). | abandonment |
| tobi/qmd | Borderline size (812 commits) and model-written share (21% trailered). | github-signals,practitioners |
| trina-app/trina-ax | 14233 commits but history starts 2026-10-21 (about 7 weeks): too young. | github-signals |
| vanzan01/cursor-memory-bank | Covered in evidence/methods/memory-bank.md. | methods |
| vercel-labs/agent-browser | Team project (ctate 430, Railly 148, lahfir 110), 0 trailers in the latest 100. | practitioners |
| vercel-labs/just-bash | 473 commits, small; trailers 22/100. | ambitious-builds,practitioners |
| VincentChuWaiChow/vanguard-frontier-agentic | Model-written (agent author 'claude' 843 of 1,605; 71 of the latest 100), but it is a catalogue of skills and rules content, not a software product. Near-miss. | methods |
| vjeux/pokemon-showdown-rs | Fails long-lived: active for about one month. | ambitious-builds |
| wesm/agentsview | Authorship split among four or more people (rodboev 718, wesm 699, mariusvniekerk 337, cpcloud 277). | github-signals |
| wesm/msgvault | Renamed; read as kenn-io/msgvault. | github-signals |
| wilsonzlin/aero | Fails long-lived: 31,716 of 31,771 commits fall in January 2026. | ambitious-builds |
| wilsonzlin/fastrender | Fails long-lived (about 2 months of activity). | ambitious-builds,practitioners |
| Wirasm/PRPs-agentic-eng | Low adoption (about 190 files with its template); not examined. | methods |
| XL9610/Lapse | Too young (created 2026-11-19). | abandonment |
| yann-pourcenoux/SmoothMyStrategy | Too small (139 commits); 25 of 100 with trailers. Removed Taskmaster and Cursor leftovers (d3d5b9c1). | abandonment |
| Yeachan-Heo/oh-my-claudecode | Only 1530 of 6683 commits marked (23%), and the top author 'Bellman' (2526) differs from the owner. Authorship is spread across several people and bots. | github-signals |
| yjydist/dotlink | Too small (59 commits). Spec Kit to OpenSpec migration in commit ddd87db9. | abandonment |
| zamotkin/extrahealthgarmin | Too small (183 commits); its Taskmaster removal is examined in evidence/methods/taskmaster.md. | abandonment |

## storytold: all 94 repositories

"Read in depth" means one reader read the repository and its history. "Survey only" means the repository is covered by the organisation-wide survey in `evidence/storytold-org-survey.md`. Sizes are GitHub's repository size in KB.

| Repository | Created | Last push | Size (KB) | Status | Reason or evidence |
|---|---|---|---|---|---|
| storytold/torchscript-models | 2020-06-02 | 2020-11-03 | 1668 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/voder-proxy | 2020-06-29 | 2020-09-13 | 102 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/realtime-voice-conversion | 2020-09-11 | 2020-09-11 | 28 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/discord-vocodes | 2020-09-12 | 2026-11-12 | 26 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/point-generator | 2021-01-12 | 2021-01-15 | 16 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/cloudcam | 2021-01-16 | 2022-03-31 | 6298 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/k4a-sys-temp | 2021-01-17 | 2021-01-19 | 5345 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/Azure-Kinect-Sample-for-Unity | 2021-01-23 | 2020-11-18 | 57316 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/CloudCamPlugin | 2021-02-12 | 2022-03-21 | 2540 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/UnrealZeroMQ | 2021-02-13 | 2021-02-28 | 2854 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/EventCenterPlugin | 2021-02-16 | 2021-03-13 | 67 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/StreamTwo | 2021-02-26 | 2022-03-18 | 119892 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/RuntimeAudioImporter | 2021-03-06 | 2021-03-07 | 19589 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/RuntimeFilesDownloader | 2021-03-06 | 2021-03-04 | 305 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/ActorSpawningPlugin | 2021-03-07 | 2021-03-11 | 22 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/LiveScan3D | 2021-03-19 | 2021-03-06 | 41029 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/UE4-OSC | 2021-04-11 | 2020-10-20 | 581 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/redirect-vocodes | 2021-10-19 | 2022-02-19 | 1 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/storyteller-ml | 2022-02-28 | 2026-11-12 | 1883926 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/artcraft | 2022-03-31 | 2026-12-09 | 1375825 | Read in depth | evidence/storytold-artcraft.md |
| storytold/storyteller-frontend | 2022-04-20 | 2026-11-30 | 581751 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/motion-capture-data | 2022-06-27 | 2022-06-27 | 87758 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/xsens-packet-send | 2022-06-29 | 2022-07-12 | 44096 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/AnimationTest | 2022-07-09 | 2022-07-09 | 135156 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/HyperJail | 2022-07-09 | 2023-01-26 | 1156476 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/fakeyou-recast | 2022-09-08 | 2023-04-06 | 1072 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/hanashi-graphics-demo | 2023-04-07 | 2023-04-07 | 33436 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/vits-finetuning | 2023-05-23 | 2023-06-25 | 85806 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/storyteller-bevy | 2023-09-28 | 2026-11-12 | 313037 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/html_test | 2023-10-19 | 2023-10-19 | 6 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/terraform-aws-observability-accelerator | 2024-01-17 | 2026-11-12 | 2542 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/bevy-mocap | 2024-02-06 | 2026-11-12 | 5035 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/irsa-manager | 2024-09-25 | 2026-11-12 | 432 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/FineTrainers-Conditioning | 2025-01-27 | 2026-11-12 | 1837 | Survey only (background) | Created before the organisation's model-written era; used only as background for what changed. |
| storytold/placeholder-artcraft | 2025-09-30 | 2025-09-30 | 37449 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/spark | 2025-11-20 | 2026-11-12 | 26319 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/github-media | 2026-01-06 | 2026-07-16 | 48809 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/tokencraft | 2026-07-20 | 2026-12-08 | 72056 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/artcraftx | 2026-07-30 | 2026-11-17 | 38383 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/cloud-worker | 2026-08-06 | 2026-08-07 | 121 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/artcraft-services | 2026-09-11 | 2026-12-09 | 1327314 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/photocraft | 2026-09-30 | 2026-12-09 | 248793 | Read in depth | evidence/storytold-photocraft.md |
| storytold/pdfcraft | 2026-09-30 | 2026-12-09 | 142516 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/filmcraft | 2026-09-30 | 2026-12-09 | 57338 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/vectorcraft | 2026-09-30 | 2026-12-09 | 1121886 | Read in depth | evidence/storytold-vectorcraft.md |
| storytold/lightcraft | 2026-09-30 | 2026-12-09 | 98006 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/designcraft | 2026-10-01 | 2026-12-09 | 56947 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/effectcraft | 2026-10-01 | 2026-12-09 | 62046 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/photocraft-corpus | 2026-10-05 | 2026-11-26 | 4634 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/craft-fonts | 2026-10-06 | 2026-12-08 | 50407 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/indd-utils | 2026-10-06 | 2026-11-24 | 4090 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/gridcraft | 2026-10-07 | 2026-12-09 | 29104 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/cadcraft | 2026-10-07 | 2026-12-09 | 29966 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/deckcraft | 2026-10-07 | 2026-12-09 | 16949 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/soundcraft | 2026-10-07 | 2026-12-09 | 13887 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/wordcraft | 2026-10-07 | 2026-12-09 | 79067 | Read in depth | evidence/storytold-wordcraft.md |
| storytold/craft-repo-status-app | 2026-10-09 | 2026-11-15 | 1208 | Read in depth | evidence/storytold-craft-repo-status-app.md |
| storytold/craft-libs | 2026-10-09 | 2026-12-09 | 145410 | Read in depth | evidence/storytold-craft-libs.md |
| storytold/figcraft | 2026-10-09 | 2026-12-09 | 61250 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/craft-launcher | 2026-10-09 | 2026-12-09 | 15286 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/craft-ai-integrations | 2026-10-11 | 2026-12-09 | 3815 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/craft-common-actions | 2026-10-11 | 2026-12-09 | 4544 | Read in depth | evidence/storytold-craft-common-actions.md |
| storytold/craft-launcher-assets | 2026-10-12 | 2026-12-03 | 4511 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/winit | 2026-10-12 | 2026-12-08 | 14377 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/winprint.rs | 2026-10-12 | 2026-12-07 | 1067 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/anicraft | 2026-10-14 | 2026-12-09 | 18764 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/texturecraft | 2026-10-14 | 2026-12-09 | 36457 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/loopcraft | 2026-10-15 | 2026-12-09 | 36037 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/crafthub | 2026-10-15 | 2026-11-24 | 5 | Read in depth | evidence/storytold-crafthub.md |
| storytold/craft-contrib | 2026-10-15 | 2026-12-08 | 284 | Read in depth | evidence/storytold-craft-contrib.md |
| storytold/craft-extensions | 2026-10-16 | 2026-12-07 | 292 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/craft-i18n | 2026-10-16 | 2026-12-09 | 72890 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/egui | 2026-10-21 | 2026-12-09 | 80745 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/craft-font-index | 2026-10-21 | 2026-12-06 | 4564 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/font-preview-service | 2026-10-26 | 2026-12-09 | 2174 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/stencilcraft | 2026-10-29 | 2026-12-09 | 6492 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/craft-skills | 2026-10-30 | 2026-11-20 | 2 | Read in depth | evidence/storytold-craft-skills.md |
| storytold/craft-anything | 2026-10-31 | 2026-12-09 | 30925 | Read in depth | evidence/storytold-craft-anything.md |
| storytold/craft-pr-review-tool | 2026-11-01 | 2026-11-01 | 309 | Read in depth | evidence/storytold-craft-pr-review-tool.md |
| storytold/materialcraft | 2026-11-01 | 2026-12-09 | 61048 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/effectcraft-corpus | 2026-11-03 | 2026-11-24 | 598 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/cadcraft-corpus | 2026-11-03 | 2026-11-24 | 51 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/autocraft | 2026-11-05 | 2026-12-09 | 41989 | Read in depth | evidence/storytold-autocraft.md |
| storytold/craft-wiki | 2026-11-06 | 2026-12-09 | 57086 | Read in depth | evidence/storytold-craft-wiki.md |
| storytold/wgpu | 2026-11-09 | 2026-12-06 | 89322 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/discord-github-ticket-relay | 2026-11-10 | 2026-11-14 | 3869 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/harfbuzz | 2026-11-13 | 2026-11-17 | 121086 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/.github | 2026-11-20 | 2026-11-20 | 2 | Read in depth | evidence/storytold-dotgithub.md |
| storytold/craft-arc-runner | 2026-11-22 | 2026-11-22 | 25 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/acadrust | 2026-12-02 | 2026-12-02 | 24357 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
| storytold/anicraft-corpus | 2026-12-03 | 2026-12-03 | 16 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/texturecraft-assets | 2026-12-04 | 2026-12-04 | 0 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/materialcraft-assets | 2026-12-04 | 2026-12-04 | 0 | Survey only | Same organisation conventions as the repositories read in depth; covered in evidence/storytold-org-survey.md. |
| storytold/cpal | 2026-12-08 | 2026-12-08 | 10753 | Not studied | Fork of an outside project; the organisation's own practices are not in its history. |
