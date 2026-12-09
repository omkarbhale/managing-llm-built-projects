# Cross-repository comparison

This file puts side by side what the study found in 76 public repositories, one survey of the `storytold` organisation, and 23 packaged methods, all read in full clones on 2026-12-09. It is a reference of tables, not a chapter: each row says what one repository or method did about one problem, what became of it, and where in that repository the evidence lies. Each table keeps the rows of one analysis; the narrative above each table names the main families of practice and how they fared. A row is one repository's experience, not a rule, and the number of rows for a practice says how often readers wrote it down, not how common it is. How the repositories were chosen is in [selection.md](selection.md). The full reading of each one is in [evidence/](evidence/), one file per repository and one per method under [evidence/methods/](evidence/methods/). The chapters that explain each problem start from [guide/README.md](guide/README.md).

How to read the tables:

- **Repository.** Linked to its evidence file. "Method:" rows describe a packaged method's own repository or prescription. "Adopter" rows are repositories read only inside a method's evidence file, which the link points to.
- **Practice family.** The idea, not the tool, named the way the analysis for that problem named it. Several families in one cell are separated by semicolons.
- **Status.** What the evidence file shows at its HEAD date: kept (in use and held over the observed window), changed (in use but loosened, re-baselined or partly reversed), dropped, proposed, or decided-not-adopted, often with a qualifier such as a date or "in practice". A parenthesis gives the date or the reason where the evidence states one. A few rows use a more exact word from the evidence: partly (part of the practice in use), prescribed (what a method's own repository tells adopters to do), one-off or used once (run once and not repeated), recurring, in progress, done, frozen or decayed (still present but no longer kept up), rarely used, installed but never used, and not applicable.
- **Citation.** A file path with the commit it was read at, a commit, or an issue or pull request, copied from the evidence file. A citation in another evidence file carries its own link. "Evidence file" alone means the row rests on a count or reading recorded there.
- **Words.** The "owner" is the person with the final word; some repositories call that person the "captain", and the word appears here only inside quotations. An "item" is one entry in a tracker, which Beads calls a "bead". An "outside reference" (oracle) is something the agents did not write and cannot edit that defines correct behaviour, such as a conformance suite or a reference implementation. A "ratchet" or "shrink-only baseline" is a stored count of known violations that a check will not let rise.

## The repositories at a glance

The study read 76 repositories in depth plus the `storytold` organisation survey. They are tools for running coding agents (17), compilers, runtimes and ports judged against a reference (17), business and consumer products (14), libraries, frameworks and infrastructure (9), `storytold` organisation repositories (9; the other six of the table's 15 `storytold` repositories are counted under their kind of project), apps built around AI models (6), and scientific or research code (4). Every repository is public, and most were found by searching for agent commit trailers, the "Co-Authored-By" lines an agent adds to a commit message, so Claude Code users who keep the default trailer are over-represented. Nearly all agent-era activity falls between 2025-03 and 2026-12. Four owners account for 23 of the 76 repositories, so the set has about 57 independent owners (Inferred). Nine repositories have histories that start well before the agent era (sirix 2012, the artcraft history 2015, klicker-uzh 2017, OTGW-firmware 2020, fhfhockey.com 2022, singlepagestartup and cloud-native-ref 2023, graphty and zero-lab 2024); for those, the agent era of about 2 months (zero-lab) to about 16 months (cloud-native-ref, CLAUDE.md from 2025-08-20) is what was studied. aider (from 2023-04) is read over its whole history, because it recorded its own model edits from 2023-05.

Columns:

- **First → latest.** Dates of the history studied. A note says where a project had ended, gone quiet or been archived by the study date.
- **Commits.** Commits on the default branch.
- **Size.** As measured in the evidence file.
- **Model signals.** The share and kind of commits with an agent trailer, agent author or "Generated with" footer, plus any other signal the reader used. Trailers undercount model authorship almost everywhere.
- **People.** solo; tiny team (2 to 5 core humans); solo + crowd (one owner who merges, plus many outside contributors who often drive their own agents); organisation.
- **Verdict.** Against the four selection criteria: large, long-lived, mostly model-written, and one person or a tiny team. "Partial" names the criteria that fail or are borderline.
- **Role.** Named = listed by name at the outset of the study and read whether or not it qualified; Shortlist = qualifies; Course change = picked because it changed course; Baseline = outside the criteria, read as a reference design; Round 2 = a lead from a first-round reader; Org = a `storytold` repository.

| Repository | What it is | First → latest | Commits | Size | Model signals | People | Verdict | Role |
|---|---|---|---|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Knowledge-graph pipeline (FastAPI, worker, Next.js, Tauri) | 2026-03-27 → 2026-12-08 | 1,013 | Python ~62k lines; Markdown ~48k | 772/900 non-merge (86%) Claude trailers; 98/110 PR bodies "Generated with" | solo (95.9%) | All four; low end of large | Shortlist |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | AI pair-programming CLI | 2023-04-03 → 2026-05-22 (dormant) | 13,138 | 38,281 Python lines | Published per-release share in HISTORY.md: 42–93% from v0.45.0, except v0.76.1 (0%) and v0.85.0 (21%); 35% of non-merge commits attributed | solo (96.3%) | All four; interactive pair programming, not autonomous agents | Shortlist |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Android strength-training tracker plus MCP server | 2026-06-28 → 2026-12-09 | 389 (squash; 754 issues/PRs) | Kotlin 70.8k main + 42.3k test | 17.5% trailers; agent pipeline described in GEMINI.md@c57feac; 102 issues labelled `dev-implemented` | solo | All four (trailers undercount) | Course change (removed Spec Kit) |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Async runtime for Rust | 2026-01-16 → 2026-12-09 | 26,057 | ~4.34M Rust lines | 46% trailers; 1,046 tracker assignees (agent handles) | solo, several identities; no outside contributions | All four | Shortlist |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Terminal UI and "robot" JSON for Beads | 2025-11-26 → 2026-12-08 | 2,527 | ~184k non-test Go + ~246k test | 45% trailers (70–98% Dec 2025–Apr 2026); Codex and agent-mail assignees | solo | All four | Round 2 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Clean-room SQLite in Rust with MVCC | 2026-02-25 (inception 02-06) → 2026-12-08 | 12,269 | ~2.34M Rust lines; 5,044 Beads tasks | 56% trailers; Codex lanes add none | solo | All four; first 19 days of history missing | Shortlist |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Rust port of a mail-like coordination layer for agents | 2026-02-05 → 2026-12-08 | 6,884 | 1.39M Rust lines | 52% trailers; untrailered Nov commits in agent prose | solo; 29 outside PRs closed | All four | Shortlist |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Framework that tracks and gates what an AI agent knows | 2025-09-26 → 2026-12 | 5,153 | 463k Python lines | 76% marked; 1,879 commits with `Epistemic-AI:` hook trailers | solo (98.9% via .mailmap) | All four | Shortlist |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Spatial analytics engine and P2P 3D digital-twin substrate (Rust) | 2026-03-21 → 2026-11-20 | 1,673 | 586k Rust lines; 148k Markdown | 1,585/1,673 (94.7%) agent author or trailer | solo | All four | Round 2 (Conductor) |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Fantasy-hockey web tools | 2022-07-06 → 2026-12-05 | 4,837 | 16,478 files (lines not measured) | 64% of commits in the Jul–Dec 2026 agent era; 606 commits with Claude trailers; 485 agent diaries | solo (~88%); a second human 2022–2025 | All four; agent era 6 months | Round 2 (AI-dev-tasks) |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Derivatives pricing from C++ core to web product | 2026-01-05 → 2026-12-08 | 961 | ~98k C++ (include+src), 57k Python, 59k TS | 91% of non-merge commits trailered; all 336 PR bodies "Generated with" | solo; 0 reviews on 336 PRs | All four; real activity ~3.3 months | Course change (CLAUDE.md to skills) |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | .NET event-sourcing framework | 2026-02-11 → 2026-12-09 | 3,936 | 706k C# lines; 556k Markdown (327k in `_bmad-output/`) | 19% trailers (a floor); loop policy names Codex dev, Claude review | solo since June (second human Feb–May) | All four by inference | Round 2 (BMAD) |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | File-based task tracker CLI | 2025-06-02 → 2026-12-09 | 1,580 | 189k TS lines | README statement (d0f3cffc); agent task assignees dominate; only 23 commits with AI trailers | solo (93.7%) + 65 small outside contributors | All four (statement-backed) | Shortlist + method |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Local prompt-injection firewall (TS) | 2026-05-30 → 2026-12-09 | 1,931 | 53k src + 72k test TS | 55% trailers (93% of the maintainer's non-merge commits) | solo | All four | Shortlist |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Agent board that plans, builds and ships (TS) | 2026-03-25 → 2026-10-23 | 14,466 | ~2.0M TS/TSX lines | 69.8% agent author or trailer; 85.8% with board-task commits | solo (~64%) + Fusion agent identities | All four | Round 2 (counterexample) |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Reference cloud-native platform (IaC) | 2023-07-30 → 2026-12-09 | 4,567 | 235k lines YAML/MD/TF/shell | 3.3% explicit, because trailers are banned; 73.5% of surviving lines date from 2026-07..12 | solo + bots | All four; model share inferred | Round 2 (Superpowers) |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Local speech-to-text app for Chinese users (fork of QuQu) | 2025-09-19 (upstream); owner era 2026-05-11 → 2026-10-12 | 621 | 37k product + 78k test lines | Sparse trailers; 125/167 issues `ready-for-agent`; autopilot PRs | solo (inferred) | Partial: fails long-lived (5 months) | Round 2, near-miss (tasks-axi) |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Bazel-compatible build tool restarted in Rust (Buck2 fork) | 2026-01-21 → 2026-12-09 | 5,735 | 1.13M Rust lines | V1: 473 Claude trailers; V2: no trailers, Codex and local-account authors | solo | All four | Round 2 (research-plan-implement) |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Shared project memory and workflows for AI teams (Node CLI) | 2026-06-04 → 2026-12-09 | 2,439 | 142k `.mjs` lines | 6% trailers (off Jul–Oct); 187 PR bodies "Generated with" | solo (93%) | All four; 6 months is the minimum in the set | Course change (removed BMAD) |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | C compiler in Rust written by an agent swarm | 2026-01-23 → 2026-02-05 | 3,982 | 187k Rust lines | 3,980/3,982 authored by Claude Opus 4.6; README says 100% | solo researcher; no PRs or issues during development | Fails long-lived (14 days) | Baseline |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | AI video workbench (Electron/TS) | 2026-05-04 (import of 266k lines) → 2026-12-09 | 14,949 | 21,861 files; TS 45.6 MB | 71% of non-merge commits trailered; Codex and Gemini hidden behind one account (#1586) | solo (96%) | All four; earlier history absent | Round 2 (Superpowers) |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Multi-agent framework for Claude Code (Python) | 2025-07-24 (import) → 2026-08-31 | 4,572 | 353k src + 318k test Python | 71.8% marked | solo (96.4%) | All four; collapsed after June 2026 | Course change (switched trackers) |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Booking, waiver and admin system for an airsoft business | 2026-04-03 → 2026-11-10 | 842 | 89k JS + 46k JSX | 85% of non-merge commits trailered | solo | All four; ~50 working days | Course change (CLAUDE.md split) |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Differentiable Earth System Model in JAX | 2026-02-28 → 2026-12-08 | 24,657 | 714k Python in packages, 1.05M tests, 924k Markdown | 83.7% of non-merge commits Claude-trailered; 14,148 `Claude-Session:` | tiny team (2 people, 95%) + tail | All four | Shortlist (Ralph loop) |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Self-hosted AI-bot platform (TS) | 2026-08-13 → 2026-12-09 | 6,158 | 1.2M TS + 285k TSX | 56% trailers (69% of the owner's commits) | solo + crowd (308 identities) | Partial: long-lived borderline (4 months); not solo | Round 2 (Vision) |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Plant operations app for one forging company | 2026-08-02 → 2026-12-09 | 588 | ~33k TS/TSX + 19k SQL | ~97% agent marker; Claude authors 513 | solo | Partial: near-miss on long-lived (~4.25 months) | Course change (CLAUDE.md 4,067 → 191 lines) |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Productivity and project-management platform (T3) | 2025-02-15 → 2026-12-09 | 2,926 | 679k TS/TSX lines | 27.6% overall; >80% since 2026-10 | solo (96.7%) | All four; mostly model-written only in the last 3 months | Shortlist |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Agent issue tracker (Go) | 2025-10-11 → 2026-12-09 | 11,686 | 494k non-test Go + 874k test | 37.4% Claude trailers; 62% with any signal, excluding sync commits | founder, then 3–5 maintainers and an agent factory | Partial: tiny team only partly | Shortlist + method |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Multi-agent workspace manager (Go) | 2025-12-15 → 2026-11-12 | 7,783 | 475k Go lines | 53% of all commits with trailers; 66% of non-merge commits with a trailer or a persona author | founder + personas (62%) + co-maintainer + crowd | Partial: tiny team only partly | Shortlist |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Rust and Go libraries for German health telematics | 2024-02-26 → 2026-12-06 | 2,083 | 135k Rust + 121k Go | 0 trailers by policy; agent worktree names; 87% of Rust/Go lines added since 2026-06 | solo (organisation account) | All four by inference; managed era ~2 months | Round 2 (Backlog.md) |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Esoteric programming language (Zig), origin of the Ralph loop | 2025-03-23 → 2025-09-09 | 1,198 | ~227k Zig + ~675k CURSED-language lines | 32% Amp thread trailers (from July); loop prompt from day one | solo (100%) | All four | Shortlist |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Graph-visualisation TS monorepo | 2024-03-08 → 2026-12-09 | 28,254 | ~1.92M TS lines | `graphty-agent` 13,398 commits; 3 Claude trailers in all | solo + agent account + bots | All four; ~27,300 commits in the last 14 weeks | Shortlist |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | seL4-inspired microkernel with proofs in Lean 4 | 2026-02-14 → 2026-12-09 | 6,666 | 849k Lean + 116k Rust | Claude is the author of 90.9% of non-merge commits | solo | All four | Shortlist |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Multi-tenant community and timebanking platform | 2026-01-18 → 2026-12-07 | 10,277 | PHP 1.5M (with lang files), TSX 1.0M | 71% Claude trailers; Codex leaves none | solo | All four | Shortlist |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Multi-user RSS reader (Go) | 2025-07-27 → 2026-12-07 | 1,150 | 50.5k Go (two thirds tests) | 90% of non-merge, non-bot commits marked; "Claude Code" author 250 | solo | All four; large is borderline | Shortlist (small contrast) |
| [jlevy/squares](evidence/jlevy-squares.md) | Square-packing research archive and site | 2026-07-13 → 2026-12-09 | 12,745 | 1.4M Python; 304k Lean; 1.31M Markdown | 71.7% agent author or trailer; Codex inferred for most of the rest | solo + 2 small outside contributors | Partial: long-lived borderline (~3.6 active months) | Shortlist |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Local-first archive for email and chat (Go, TS) | 2026-01-28 → 2026-12-09 | 1,709 | 1.58M Go (844k test) | 41.5% marked; 65–70% after the Nov disclosure rule | tiny team (3–5) + 60+ outside | Partial: team and model share | Shortlist |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Orchestrator for a crew of coding agents (shell) | 2026-06-11 → 2026-12-08 | 1,307 (7,241 PRs) | 465k shell lines (313k tests) | 81.5% carry pipeline or trailer signals; trailers banned | solo + crowd (~200 outside authors) | Partial: one owner with a crowd of agent-driven contributors | Named |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Validation pipeline in front of `git push` (Go) | 2026-04-04 → 2026-12-09 | 978 | 398k Go (260k test) | Pipeline fix lines in 523/770 non-bot squashes; 362 PRs from firstmate branches | solo + crowd (342 outside merged PRs) | Partial: long-lived borderline; crowd | Shortlist |
| [lraulin/planner](evidence/lraulin-planner.md) | Web re-creation of a discontinued Windows planner | 2026-07-26 → 2026-12-07 | 1,892 | 313k TS in `src/` | 32% trailers (41% after the ban was dropped); AGENTS.md says "mostly agent-written" | solo | All four; long-lived at the low end (~4.5 months) | Round 2 (Agent OS) |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Web app for managing features and AI agents | 2026-01-01 → 2026-06-03 (archived) | 1,288 | 103k C# + 103k TS/TSX | 72% marked; 86% of non-bookkeeping commits | solo + product bot | All four; long-lived only narrowly (5 months) | Shortlist (arc: Spec Kit → OpenSpec → archived) |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Staff and admin app for a pub and venue business | 2025-03-29 → 2026-12-09 | 3,933 | 1.1M TS/TSX (some generated); 837 migrations | 71% of non-merge commits; 100/100 of the latest | solo | All four | Shortlist |
| [pmatos/jsse](evidence/pmatos-jsse.md) | JavaScript engine aiming at 100% test262 (Rust) | 2026-01-27 → 2026-11-15 | 2,021 | 289k Rust lines | README: "I didn't touch a single line of code"; 13.6% "Generated with" | solo (91.9%) | All four (statement-backed) | Shortlist |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Rust rewrite of the Quarto CLI | 2025-03-10 → 2026-12-09 | 5,726 | 955k Rust; 654k Markdown in `claude-notes/` | 58% of 2026 non-merge commits Claude-marked; 4% in 2025 | tiny team led by one (66%) + ~5 colleagues | Partial: small team rather than one person | Round 2 (Beads) |
| [rue-language/rue](evidence/rue-language-rue.md) | Language and compiler without GC or LLVM | 2025-12-15 → 2026-10-12 | 4,870 | 716k Rust + 60k Lean | 37.6% signals; attribution banned from 2026-07-13; Claude author 758 | tiny team (2 humans) | All four; 5-month gap | Shortlist |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Agent meta-harness for Claude Code and Codex | 2025-06-02 → 2026-12-08 | 10,761 | 1.05M TS lines | 68.9% with a model signal | solo (85.8–90.8%) | All four | Shortlist (read critically) |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | OpenTherm gateway firmware | 2020-10-25 → 2026-12-09 | 8,638 | ~76k firmware lines; 166k Python; 377k Markdown | 73.6% overall; 82.8% since 2025-10; ~100% since 2026-10 | solo (+ a domain designer on Discord) | All four; agent era 14 months | Round 2 (decision records, Backlog.md) |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | On-device dictation app for macOS (Swift) | 2026-02-16 → 2026-12-09 | 2,888 | 449k Sources + 532k Tests Swift | 33.6% of all commits with Claude trailers; 81.9% of non-bot commits with a Claude or self-audit trailer | solo | All four | Shortlist |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Modular web-startup framework (TS monorepo) | 2023-02-14 → 2026-11-30 | 4,809 | 32k files; 31.7 MB TS/TSX | Trailers banned; 785 `Downstream-Impact:` trailers; agent branches | solo (93.8%) | All four for 2026 only | Round 2 (research-plan-implement) |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Bitemporal database (Java) | 2012-06-09 → 2026-12-06 | 5,408 | 1.06M Java; ~85–90% written in 2026 | 29% of 2026 commits marked (attribution banned Jan–Aug) | solo | All four for its 2026 form | Round 2 (Vision) |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Godot survival game plus a 141k-line Python harness | 2025-11-06 → 2026-09-23 | 588 | ~30k product lines; 141k harness | 44% provable (Claude trailers, `codex-bot`) | solo | Partial: fails long-lived; model share proven only for 44% | Round 2, near-miss (Taskmaster) |
| [smsharma/clax](evidence/smsharma-clax.md) | Differentiable cosmology code (CLASS alternative, JAX) | 2026-02-07 → 2026-12-05 | 453 | 13.8k product + 14.5k test Python | 78% of non-merge commits trailered; README "written entirely by Claude Code" | tiny team (2) | All four; size borderline | Shortlist |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Spec-driven agent workflow CLI (fork of spec-kit) | 2025-10-07 (own work) → 2026-12-08 | 22,001 | 531k src + 1.46M test Python; 2.04M Markdown in `kitty-specs/` | 55% agent trailer or author; 64–94% of non-merge commits per month since mid-2026 | tiny team (2 humans in turn + 2–3) | All four (tiny team) | Shortlist |
| [storytold/artcraft](evidence/storytold-artcraft.md) | AI image and video IDE (Rust/TS) | `main` 2026-09-11 → 2026-12-08; history from 2015-08-30 | 80 (`main`); 14,972 (`main-historical`) | 275k Rust + 210k TS | 6/80 trailers on `main`; trailers banned for part of the period | organisation (core 3–5 + 95 PR authors) | Partial: not a tiny team | Org |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Model harness for maintaining repos with big backlogs | 2026-11-02 → 2026-12-09 | 6,686 | 192k TS src + 82k test | Bot authored 968 commits; nearly all inferred model-written | solo (82%) + bot | Reader says all four; span 38 days | Org |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Clean-room engine for rebuilding any app (Rust) | 2026-10-31 → 2026-12-09 | 2,597 | 339k Rust | 4.2% trailers; ROADMAP claims by agents | organisation (~190 authors) | Partial: not long-lived, not tiny | Org |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Shared CI workflows for the suite | 2026-10-11 → 2026-12-08 | 690 | 50k Python + 17k YAML | 8.6% trailers | organisation (~40 handles) | Partial: not long-lived, not tiny | Org |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | RFCs, standards and the shared agent rules | 2026-10-15 → 2026-12-07 | 164 | 4.7k lines of prose | 33% of non-merge commits | organisation (~22) | Partial: not large, not long-lived, not tiny | Org |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Shared Rust libraries (266 crates) | 2026-10-05 → 2026-12-09 | 19,414 | 2.68M Rust | 11.7% trailers; attribution rule suppressed them | organisation (286 identities) | Partial: large; not long-lived, not tiny | Org |
| [storytold/craft-pr-review-tool](evidence/storytold-craft-pr-review-tool.md) | Tray app for triaging PRs | 2026-10-31 → 2026-11-01 | 5 | 7.9k Rust | 3/4 trailers | solo | Partial: neither large nor long-lived | Org |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Tray dashboard of repository status | 2026-10-08 → 2026-11-15 | 52 | 12.8k Rust + 4.5k TS | 81% trailers | solo | Partial: neither large nor long-lived | Org |
| [storytold/craft-skills](evidence/storytold-craft-skills.md) | Node in the shared-rules rollout | 2026-10-29 → 2026-11-20 | 2 | 3 files | none | 3 accounts | Does not qualify | Org |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Documentation site | 2026-11-06 → 2026-12-08 | 274 | 36k Markdown | 7.7% trailers | organisation (~13 accounts) | Partial: not long-lived, not tiny | Org |
| [storytold/crafthub](evidence/storytold-crafthub.md) | Placeholder (AGENTS.md only) | 2026-10-15 → 2026-11-24 | 3 | 3 files | 1/2 | 3 accounts | Does not qualify | Org |
| [storytold/.github](evidence/storytold-dotgithub.md) | Organisation PR template | 2026-11-20 (14 minutes) | 3 | 2 files | none | solo | Does not qualify | Org |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Clean-room Photoshop in Rust | 2026-09-30 → 2026-12-09 | 23,877 | 1.15M Rust | 41.5% of non-merge commits trailered | organisation (795 identities) | Partial: not long-lived, not tiny | Org |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Clean-room Illustrator in Rust | 2026-09-30 → 2026-12-09 | 28,250 | ~1.87M Rust | 12.8% trailers; top account has 0 AI trailers on 9,261 commits (15 name a human co-author; inferred agent-run) | tiny core inside a community (295 names) | Partial: not long-lived | Org |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Clean-room Word-class word processor in Rust | 2026-10-05 → 2026-12-09 | 5,925 | 436k Rust | 45% trailer or agent author | organisation (384 identities) | Partial: not tiny | Org |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | TypeScript compiler in Rust | 2026-01-17 → 2026-10-15 | 33,438 | 2.65M Rust | 3,134 trailered; sparse before May; 9,208 commits in February | solo (96.7%) | All four | Shortlist |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Offline-first point-of-sale system (Go + mobile) | 2025-09-08 → 2026-12-09 | 10,204 | 1.0M Go (641k test) | 92.8% of non-merge commits marked | tiny team (owner + 1 regular + 1 occasional) | All four | Shortlist (Spec Kit) |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | University audience-response platform (TS monorepo) | 2017-05-16 → 2026-12-08 | 9,769 | 14.6 MB TS (lines not measured) | 4 trailers in all history; agent branches and plan bylines | one maintainer plus 1–4 occasional contributors in 2026 (small human team before) | All four for 2026 | Round 2 (compound engineering) |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Deterministic Clash Royale simulator (Java) | 2026-01-23 → 2026-12-09 | 1,259 | 252k Java | No trailers; CLAUDE.md committed then gitignored; volume and prose | solo (96.7%) | All four (model authorship inferred) | Named |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Ionic components re-created for Avalonia (C#), v2 | `main` 2026-10-14 → 2026-12-08 (v1 2026-03 discarded) | 1,130 | 72k src + 108k test C# | 100% of non-merge commits trailered | solo | Partial: ~8 weeks | Course change (CLAUDE.md 85 KB → 51 KB) |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Tools and rules that make Claude Code sessions cheaper and better | 2026-04-20 → 2026-12-08 | 2,359 | 85k Python + 21k shell | 80% of non-merge commits trailered | solo | All four | Course change (CLAUDE.md trimmed under a cap) |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Experimental AI desktop assistant (Python) | 2026-02-23 → 2026-12-09 | 15,562 | ~3.73M Python | 99.8% by agent identities | solo (16 human commits) | All four | Shortlist |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Documentation framework and showcase (TS/MDX) | 2026-03-11 → 2026-12-09 | 7,133 | 158k TS + 53k TSX | 61% of non-merge commits | solo | All four | Shortlist |
| [storytold (organisation survey)](evidence/storytold-org-survey.md) | 94 public repositories; 48 agent-era repositories with history | agent era 2026-09-30 → 2026-12-09 | 98,124 non-merge + 56,807 merge across 48 repos | vectorcraft 28,250, photocraft 23,877, craft-libs 19,414 commits | 28% provable; 21% of org PRs "Generated with Claude Code" | organisation (2,634 author names) | Fails long-lived and tiny team | Named (team contrast) |

### How the repositories record model authorship

Repositories split between recording model authorship by default, forbidding it, giving agents their own commit identity, and stating authorship in their own files. Several switched sides during the window studied. This matters for every count in the table above: where attribution was banned or agents commit as the owner, trailers say nothing about who wrote the code.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Record model authorship by default; publish measured share | Attribution on every model edit; `scripts/blame.py` share per release in HISTORY.md | changed (format twice); kept | `0fdd5d101`, `9e228670a`, HISTORY line 81 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Record model authorship by default | Two-trailer rule in CLAUDE.md | kept | `CLAUDE.md@ed05c73` l.27-34 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Record authorship; process trailers | CONTRIBUTING prescribes trailer; `Epistemic-AI:` hook trailers | kept | [evidence file](evidence/EmpiricaAI-empirica.md), Qualification |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Record model authorship by default | `Model used:` and `Co-authored-by:` in PR body, because squash keeps only the body | kept (from 2026-11-10) | 4ce26c5e (AGENTS.md l.33-35); AGENTS.md l.52 at `2f0a9679` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Record model authorship by default | Commit template ends with Claude trailer | kept | CONTRIBUTING.md |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Record model authorship by default | Commit-attribution workflow after misconfigured identity | kept (from 2026-08-14) | `cb0618300` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Record model authorship by default | Issue asks to record AI involvement by default | proposed | https://github.com/abdelrahmannasr/yadflow/issues/735 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Forbid model attribution | Commit skill drops trailers; AGENTS.md "Never co-author commits" | kept | `b62a49192`; AGENTS.md@47d1eaa29:70 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Forbid model attribution | "no tool or assistant attribution" | kept | `docs/conventions/git-and-releases.md@2530f9ae:27-28` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Forbid model attribution | "NEVER add co-author information or Claude attribution" | kept | `.agents/workflows/engineering/utilities/commit.md` L71 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Forbid model attribution | "Never add an agent name as a commit co-author" | kept | AGENTS.md l.53 @b9f97fa5 |
| [rue-language/rue](evidence/rue-language-rue.md) | Forbid model attribution | AGENTS.md bans attribution, restated as overriding the harness | kept | `b3a83235c`, `56cd2d2a7` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Forbid model attribution | "Do not mention Claude in commits or PRs" | dropped (2026-01-20 → 2026-08-08) | `ba879fe3d`, `4e4aa0d1a` |
| [lraulin/planner](evidence/lraulin-planner.md) | Forbid model attribution | Ban inherited from client work | dropped (2026-08-08; again 2026-10-30) | `c5441fed`, `e37a1aeb` |
| [storytold (craft-contrib and the organisation)](evidence/storytold-org-survey.md) | Forbid model attribution | House rule 15 "No agent attribution" | dropped (made optional 2026-11-20) | https://github.com/storytold/craft-contrib/pull/87; [evidence/storytold-craft-contrib.md](evidence/storytold-craft-contrib.md) |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Agent commit identity | Agent sessions act as `graphty-agent` | changed (from owner identity, 2026-10-25) | 5db04eb494 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Agent commit identity | 102 role personas commit under the owner's email | kept | [evidence file](evidence/gastownhall-gastown.md) |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Agent commit identity; process trailers | Fusion agent identities; `Fusion-Task-Id:` on 6,928 commits | kept | AGENTS.md §Git Conventions |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Agent commit identity; publish share | Claude/Codex/Zenflow identities; self-report "~99.6%" | kept | docs/ARCHITECTURE_ASSESSMENT_AUG2026.md §6 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Agent commit identity (absent) | Several harnesses share one GitHub account | kept (unresolved) | https://github.com/aqm857886159/Nomi/issues/1586 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Agent commit identity (absent); statement | Agents commit as the owner; README "didn't touch a single line" | kept | `symphonika/prompts/impl.md` l.90; README l.5 |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | State authorship in repository | README: "nearly all … written by AI agents" | kept | `d0f3cffc`; README l.48 |
| [smsharma/clax](evidence/smsharma-clax.md) | State authorship in repository | README: "written entirely by Claude Code" | kept | README l.7 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Process trailers; private surface | Self-audit trailers; instruction files and docs gitignored | kept | 31b07942; `.gitignore` @HEAD |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Process trailers; agent identity | `Agent-Signature:`, `Executed-By:`; Gas Town identities | kept | [evidence file](evidence/gastownhall-beads.md) |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Process trailers | Five `Downstream-*` trailers (Impact, Reason, Applies-To, Action, Verify) validated by script | kept | `tools/upstream/migrations.mjs` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Process trailers | Token and model cost trailers via hook | dropped (2026-07-27) | [evidence file](evidence/bobmatnyc-claude-mpm.md), instruction table |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Restart from a clean base | V2 clean restart; V1 tree removed | kept (in progress) | `62d63209e`; `thoughts/shared/plans/2026-06-26-slug-v2-clean-restart.md` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Restart from a clean base | Draft rewrite PR; main frozen | proposed (open PR) | PR #17847 (`refs/pull/17847/head`); `153b25adb3` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Restart from a clean base | v2 on orphan branch with LESSONS_LEARNED | kept | `4abf4e8a`; docs/LESSONS_LEARNED.md |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Restart from a clean base | `main` reset; old history in `main-historical` | kept | `origin/main-historical` tip `4c890b790c`; `0004726a36` |
| [rue-language/rue](evidence/rue-language-rue.md) | Restart from a clean base | Started over; earlier attempt off trunk | kept | `website/content/blog/the-story-of-rue-so-far.md` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Private surface | CLAUDE.md committed, deleted next day, gitignored | kept | `9e632b56`, `ec78496c`, `f266fdfe` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Private surface | Build ledgers kept in a non-public repository | kept | `CLAUDE.md@56548a58:22` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | (methods) | "No Spec Kit or BMAD" | decided-not-adopted | PLAN.md decisions 2026-12-03 |

### Figures the evidence corrected

Some figures in [selection.md](selection.md) came from scouting and were corrected when the repository was read in full. The comparison and the guide use the evidence files' figures.

| Repository | Scouting figure (selection.md or scout note) | Measured in the evidence file | Evidence file |
|---|---|---|---|
| anthropics/claudes-c-compiler | "2 to 3 weeks" | 14 calendar days of commits | [evidence/anthropics-claudes-c-compiler.md](evidence/anthropics-claudes-c-compiler.md) |
| ruvnet/ruflo | "about 32% trailered" | 68.9% with a model signal (the scout missed the RuFlo trailer and the auto-checkpoint commits) | [evidence/ruvnet-ruflo.md](evidence/ruvnet-ruflo.md) |
| kunchenguid/no-mistakes | "314 Co-Authored-By (32%)"; "0 of the latest 100" | 201 of the 314 are release-bot trailers, so ~15% of non-bot commits by trailer; the latest 100 carry 29 trailer lines and 287 pipeline lines | [evidence/kunchenguid-no-mistakes.md](evidence/kunchenguid-no-mistakes.md) |
| graphty-org/graphty-monorepo | root CLAUDE.md "886 → 153 lines" | 1,121 lines/84,284 B → 386 lines/27,791 B (c9bab3857b) | [evidence/graphty-org-graphty-monorepo.md](evidence/graphty-org-graphty-monorepo.md) |
| hatter6822/seLe4n | "about 317 lines" kept | 317 is the insertion count; CLAUDE.md was 451 lines after the merge, 467 at HEAD | [evidence/hatter6822-seLe4n.md](evidence/hatter6822-seLe4n.md) |
| wdcossey/Avonic | "about 9 months" | `main` runs ~8 weeks; v1 is not in `main`'s history | [evidence/wdcossey-Avonic.md](evidence/wdcossey-Avonic.md) |
| HadrienT/quant-modeling | "11 months" | calendar span; real activity ~3.3 months (928 of 961 commits Sept–Dec) | [evidence/HadrienT-quant-modeling.md](evidence/HadrienT-quant-modeling.md) |
| jlevy/squares | "about 5 months" | calendar span; active ~3.6 months | [evidence/jlevy-squares.md](evidence/jlevy-squares.md) |
| TeFuirnever/Murmur | "about 620 commits over 7 months" | owner's era 5 months; the span includes 33 upstream commits and a 7-month gap | [evidence/TeFuirnever-Murmur.md](evidence/TeFuirnever-Murmur.md) |
| skyoxu/lastking | "about 590 commits over 7 months" | 10.5-month span, 9 active months, product work Feb–May 2026 | [evidence/skyoxu-lastking.md](evidence/skyoxu-lastking.md) |
| pmatos/jsse | "about 40 dated ADRs"; "about 170k lines" | 101 ADR files; ~289k lines of Rust at HEAD | [evidence/pmatos-jsse.md](evidence/pmatos-jsse.md) |
| 2389-research/orrery | "77 of the latest 100" trailered | 86% of all non-merge commits | [evidence/2389-research-orrery.md](evidence/2389-research-orrery.md) |
| ghuntley/cursed | scouts disagreed (259 vs 383 trailered) | 383 counting all trailer variants | [evidence/ghuntley-cursed.md](evidence/ghuntley-cursed.md) |
| rue-language/rue | second note "1,742 commits, 97% trailers, one person" | describes a different measurement (likely the fork); 4,870 commits, 2 humans | [evidence/rue-language-rue.md](evidence/rue-language-rue.md) |
| spec-kitty/spec-kitty | 8,607 Claude-trailered (commit search) | 10,309 in `git log` | [evidence/spec-kitty-spec-kitty.md](evidence/spec-kitty-spec-kitty.md) |
| PIsberg/llm-fw | the "judge" suite stands in for human reading | it tests the product's own classifier, not model output about the code | [evidence/PIsberg-llm-fw.md](evidence/PIsberg-llm-fw.md) |
| climate-federation/legoESM | `project_status.md` is a project status file | an auto-generated run-status table for experiment templates | [evidence/climate-federation-legoESM.md](evidence/climate-federation-legoESM.md) |
| gastownhall/beads | "issues.jsonl remains at the root" | one stray line from an unrelated CI commit | [evidence/gastownhall-beads.md](evidence/gastownhall-beads.md) |
| erpvarsha-star/forge-os-trial | "3.5 MB of JS/TS"; 579 commits | ~33k TS/TSX lines (the scout probably counted lockfiles); 588 commits | [evidence/erpvarsha-star-forge-os-trial.md](evidence/erpvarsha-star-forge-os-trial.md) |
| universaltill/universal-till | 397 commits authored "Claude", 2026-07-31 to 2026-08-21 (396 at the workflow's 2026-08-14 audit; one more, `b69e7ecf9`, on 2026-08-21) | the owner under a misconfigured local identity (CONTRIBUTORS.md; workflow `cb0618300`) | [evidence/universaltill-universal-till.md](evidence/universaltill-universal-till.md) |
| kunchenguid/no-mistakes; smsharma/clax | "near-miss on size" (selection.md) | no-mistakes measures 397,614 Go lines ("large yes"); clax is borderline (~14k product lines) | [evidence/kunchenguid-no-mistakes.md](evidence/kunchenguid-no-mistakes.md); [evidence/smsharma-clax.md](evidence/smsharma-clax.md) |

## The packaged methods at a glance

The 23 methods fall into four groups: spec kits, process packs and loops, agent task trackers, and memory and context methods. Across all four, what is written at the start of a piece of work (a spec, a plan, a research note, a decision) survives in adopters, while what has to be kept current during and after the work (checkboxes, status fields, roadmaps, archive steps) goes stale within days to weeks. Adoption mostly comes in bursts: 8 of the 10 GSD adopters checked stopped its phase work within a day to about four and a half months, and in all nine Spec Workflow MCP adopters at least 85% of the method's commits fall within two consecutive calendar months.[^1] Several methods later moved toward deriving status from files, git or a tracker rather than storing it, and toward scaling ceremony to the size of the change (chapter [16](guide/16-packaged-methods-and-practice.md) compares them). The table lists which of the studied repositories use or used each method. Five methods have no studied repository using them as the main method, so their evidence comes from adopters found by code search.

| Method | Group | Studied repositories that use or used it (from their evidence files) |
|---|---|---|
| [Spec Kit](evidence/methods/spec-kit.md) | Spec kit | universal-till (removed 2025-12; constitution left unused); llm-fw (one feature, then dropped); crosstrainingapp (removed); Homespun (replaced by OpenSpec); spec-kitty (a fork); cloud-native-ref (an in-house SDD "modelled on GitHub Spec Kit", `6583c0ef8`) |
| [OpenSpec](evidence/methods/openspec.md) | Spec kit | Homespun (then archived) |
| [Kiro-style specs](evidence/methods/kiro-specs.md) | Spec kit | no studied repository found using it as its main method |
| [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Spec kit | no studied repository found using it as its main method |
| [Agent OS](evidence/methods/agent-os.md) | Spec kit | planner |
| [Conductor](evidence/methods/conductor.md) | Spec kit | fractalengine |
| [BMAD](evidence/methods/bmad-method.md) | Process pack | Hexalith.EventStore (heaviest use found); yadflow (removed); lastking (template stack) |
| [GSD](evidence/methods/gsd.md) | Process pack | the-anchor-management-tools: `.planning/` tree 2026-05-18 → 2026-06-28, "no, abandoned" |
| [Superpowers](evidence/methods/superpowers.md) | Process pack | used as a plugin in cloud-native-ref, Nomi, zero-lab and others (mentioned in 17 evidence files) |
| [Compound engineering](evidence/methods/compound-engineering.md) | Process pack | Fusion; klicker-uzh (the `docs/solutions` learnings convention only, with no visible use of the plugin) |
| [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Process pack | fhfhockey.com |
| [Research, plan, implement](evidence/methods/research-plan-implement.md) | Process pack | slug; singlepagestartup |
| [Ralph loop](evidence/methods/ralph-loop.md) | Process pack (loop) | cursed (origin), legoESM; clax (one day, then deleted); Uncle-J (harness kept, unused); exponential (`.ralphrc`, "no evidence of use") |
| [Beads](evidence/methods/beads.md) | Tracker | Kept: beads, gastown, beads_viewer, asupersync, frankensqlite, mcp_agent_mail_rust (`.beads/issues.jsonl`, 2,919 records), goread2. These are three owners, not seven independent sources: gastownhall (beads is the method's own repository, plus gastown), Dicklesworthstone (beads_viewer, asupersync, frankensqlite, mcp_agent_mail_rust) and jeffreyp (goread2). Dropped or replaced: rue (added `df00038c0` 2025-12-17, plugin dropped `a0dea9bcd` 2026-01-02, replaced by Linear `3a417999f`); Homespun (`99f2675b` → deleted `a94f9ecd` 2026-02-01, replaced by Fleece); EnviousWispr (to GitHub Issues); exponential (deleted `96e5e607` 2026-11-15); empirica ("BEADS retired", `5fd54dd3e` 2026-11-24); q2 (frozen export at `bfab083a`, own tracker "braid") |
| [Backlog.md](evidence/methods/backlog-md.md) | Tracker | Backlog.md itself; zero-lab; OTGW-firmware |
| [Taskmaster](evidence/methods/taskmaster.md) | Tracker | lastking; exponential (left in place) |
| [CCPM](evidence/methods/ccpm.md) | Tracker | no studied repository found using it as its main method |
| [tasks-axi](evidence/methods/tasks-axi.md) | Tracker | Murmur; firstmate |
| [Decision records](evidence/methods/decision-records.md) | Memory and context | jsse (101 ADRs), OTGW-firmware (ADRs as CI checks), craft-contrib (RFCs) and many local `docs/adr` folders |
| [AGENTS.md](evidence/methods/agents-md.md) | Memory and context | nearly every repository |
| [Vision](evidence/methods/vision.md) | Memory and context | rakazo, sirix, Murmur, firstmate, no-mistakes (VISION.md) |
| [Memory bank](evidence/methods/memory-bank.md) | Memory and context | no studied repository found using it as its main method |
| [Backpass](evidence/methods/backpass.md) | Memory and context | no studied repository found using it as its main method (mentioned only around the no-mistakes and Murmur cluster) |

### Spec kits

The per-change folder (intent, design, task checklist) survives as a working surface while a feature is hot, and the project-level context file usually outlives it. Spec status fields, agent-ticked boxes, archive steps and verification commands are the parts that decay.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Per-change spec folder | `specs/NNN/` spec, plan, research, data-model, contracts, quickstart, tasks, checklists | kept | templates/ @80556f5d |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Post-implementation check | `/speckit.converge` appends Convergence tasks; "completion claims are not evidence" | kept (rarely used: 3 of 354 tasks.md) | `0c29d890` 2026-06-17; `68b94af0` 2026-09-18 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Self-ticked status | Plan "Progress Tracking" checklist | dropped 2025-10-03 | `5042c765` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Standing context, referenced | Constitution propagation into templates | changed (opt-in preset) | `1354eade` 2026-07-28 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Standing context | Agent-context "Active Technologies" appends to CLAUDE.md/AGENTS.md | changed (opt-in extension) | `50da3a0f` 2026-05-30 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Where truth lives | Four persistence models, "None is the default"; own repo constitution-only | kept | docs/how-to/persisting-specs.md:8, 129-131 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Ledger above specs | Spec-of-specs roadmap how-to | proposed (docs) | `bb5a2c54` 2026-07-22 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Scale ceremony | `lean` preset | kept (not seen in adopters) | `43cb0fa7` 2026-04-10 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Where truth lives | Archive merges delta specs into living `openspec/specs/` | changed ("maintenance mode") | CHANGELOG.md 2.3.0; https://github.com/Fission-AI/OpenSpec/issues/2033 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Self-ticked status | tasks.md as progress record | proposed for removal (exploration) | https://github.com/Fission-AI/OpenSpec/issues/2335 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Standing context | Generated AGENTS.md/project.md replaced by config.yaml context and rules | dropped (generation) 2026-01-25 | CHANGELOG.md 1.0.0 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Ledger above specs | Initiatives (roadmap, decisions, tasks dashboard) | dropped within a month | `fd92ccca` 2026-05-27; `a0decbe3` 2026-06-23 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Post-implementation check | Optional advisory verify skill | kept (not in default profile) | skills/openspec-verify-change/SKILL.md |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Self-ticked status | `progress` field in spec.json | dropped 2025-07-27 | `aaaded0` |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Stable requirement IDs | Numeric requirement IDs enforced, fail fast | kept | CHANGELOG 2.0.2 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Scale ceremony | Discovery routing incl. "no spec needed"; `-y` skips approvals | kept | `kiro-discovery/SKILL.md` lines 30-57 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Post-implementation check | `/kiro-validate-impl` GO/NO-GO, chat only | kept | `kiro-validate-impl/SKILL.md` lines 145-185 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Human approval gate | Dashboard approval per phase; no verbal approval | kept (prompt-enforced) | `spec-workflow-guide.ts`@d38e82e lines 270-271 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Scale ceremony | 17 tools → 4; guide condensed 50% | changed | `a180c09` 2025-09-14; `29b53e1` |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Where truth lives | Living, 1-to-N specs | decided-not-adopted ("start a brand new spec") | https://github.com/Pimzino/spec-workflow-mcp/issues/152 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Post-implementation check | Automated reviewer of implementation vs requirements | decided-not-adopted | issue #186 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Per-change spec folder; self-ticked status | Specs → tasks → execute pipeline with checkboxes and roadmap ticks | dropped in v3 2026-01-20 | `1be88b0`; CHANGELOG.md@e892e61 lines 19-23 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Standing context, referenced | Short standards + `index.yml`, injected on demand | kept | `commands/agent-os/discover-standards.md@e892e61` |
| Method: [Agent OS](evidence/methods/agent-os.md) | Where truth lives | `decisions.md` with superseded status | dropped v1.4.1 | CHANGELOG.md@e892e61 lines 228-230 |
| Method: [Conductor](evidence/methods/conductor.md) | Ledger above specs; self-ticked status | tracks.md registry, plan markers with SHAs, metadata.json | kept (unchanged despite issues #34, #103) | new-track/SKILL.md:158-162 |
| Method: [Conductor](evidence/methods/conductor.md) | Post-implementation check | Review "Intent Verification"; sync product docs at completion | kept | review/SKILL.md:97; implement/SKILL.md:94-127 |
| Method: [Conductor](evidence/methods/conductor.md) | Self-ticked status | `setup_state.json` | dropped 2026-02-27 | `68a2a2c` |
| monicahq/monica (adopter; [Spec Kit](evidence/methods/spec-kit.md)) | Where truth lives; standing context | Product-level `spec/spec.md`; constitution Principle XI 120-line cap; Governance "MUST say which and fix it" | kept | `5a8da1fa` 2026-09-01 |
| monicahq/monica (adopter; [Spec Kit](evidence/methods/spec-kit.md)) | Post-implementation check | Converge on a feature found a CRITICAL constitution gap | kept (2 of 226) | specs/085-session-list-removal/tasks.md:74-78 |
| sitkoru/Sitko.Core (adopter; [Spec Kit](evidence/methods/spec-kit.md)) | Where truth lives | Living spec per capability; plan/tasks/research deleted before merge | kept (6 weeks) | `23ecf12c`, `440cab4d`, `19175e90` |
| sitkoru/Sitko.Core (adopter; [Spec Kit](evidence/methods/spec-kit.md)) | Ledger above specs; stable IDs | ROADMAP.md R01-R19 with status vocabulary | changed (stale after 2026-11-05) | `d9c77973` |
| frank-fs/frank (adopter; [Spec Kit](evidence/methods/spec-kit.md)) | Per-change spec folder | Spec Kit features | dropped 2026-07-31 → superpowers | `a81bdfe7` |
| meshtastic/Meshtastic-Android (adopter; [Spec Kit](evidence/methods/spec-kit.md)) | Standing context | Constitution resynced to the code | kept | `1d6153c67`, `df33cad51` |
| styler-ai/ProjectAtlas (adopter; [OpenSpec](evidence/methods/openspec.md)) | Per-change spec folder; ledger | 103 change folders; status in memory-bank and issue-map.json; archive skipped | kept (archive dropped in practice) | `396e9f8` |
| memospot/memospot (adopter; [OpenSpec](evidence/methods/openspec.md)) | Where truth lives | Specs only, edited in the same PR as code; "specs for intent, code/config for current behavior" | kept (weeks old) | `16d1f93`; AGENTS.md@HEAD:15 |
| dfrojas/yubarta (adopter; [OpenSpec](evidence/methods/openspec.md)) | Where truth lives | OpenSpec replaced by ADRs | dropped 2026-09-03 | `4436bb8` |
| lcmonteiro/chatinho (adopter; [OpenSpec](evidence/methods/openspec.md)) | Stable requirement IDs | specworks: REQ IDs plus `@req`/`@ac` tags in code and tests | changed (replaced OpenSpec) | `0524577` 2026-11-16 |
| snicmakino/kolt (adopter; [Kiro-style specs](evidence/methods/kiro-specs.md)) | Scale ceremony | "Default to TDD. SDD when…" then issue + ADR workflow | dropped 2026-12-02 | `0d74761`; `0142cf5` |
| izumin5210/gqlkit (adopter; [Kiro-style specs](evidence/methods/kiro-specs.md)) | Standing context | Steering kept current; per-feature specs replaced by one refactor plan | changed | `3e99714`; `.kiro/specs/refactor-plan.md`@3b946fb |
| l3tnun/EPGStation (adopter; [Kiro-style specs](evidence/methods/kiro-specs.md)) | Ledger; where truth lives | Spec index, update spec and index "in the same change unit" | kept (17 days) | `.kiro/steering/roadmap.md`@8b0cc6f5 |
| cocoabreak/hiranoa (adopter; [Kiro-style specs](evidence/methods/kiro-specs.md)) | Deferred items with IDs | `.kiro/backlog.md` with state per item and link to spec | kept | `bb5bc45` → `2d0a13a` |
| shin1ohno/terraform-provider-rtx (adopter; [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md)) | Where truth lives; post-implementation check | master-specs audited against 49 resources; `.takt` reconcile | changed (replaced SWM) | `22fe810` |
| beriberikix/usbipd-mac (adopter; [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md)) | Where truth lives | Specs declared historical, not maintained | kept | `7c96f5a` |
| RyosukeMondo/keyrx (adopter; [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md)) | Post-implementation check | Audit of open tasks with file:line verdicts | kept (episodic) | `dac4fbd9` |
| evgentrigub/exam.one (adopter; [Agent OS](evidence/methods/agent-os.md)) | Standing context, referenced | Standards edited with code; AGENTS.md pointer; commands removed | kept | `fd5e297`; `a8f1e1f` |
| szerintedmi/kinetic-mirror-matrix-esp32 (adopter; [Agent OS](evidence/methods/agent-os.md)) | Where truth lives; ledger | Specs flagged "might be outdated"; roadmap kept by hand | kept until dormant | `82f014c` |
| [lraulin/planner](evidence/lraulin-planner.md) | Where truth lives | Frozen specs as as-built records; delta specs with Extends/Supersedes | kept | `agent-os/specs/README.md`:76-89; `0bea0c62` |
| [lraulin/planner](evidence/lraulin-planner.md) | Ledger above specs | 1,549-line ✅ roadmap citing specs, updated at freeze | kept (summary stale) | `agent-os/product/roadmap.md`; `ef7117aa` |
| [lraulin/planner](evidence/lraulin-planner.md) | Standing context, referenced | Standards referenced with pinned SHA, never copied | changed (copies removed) | `cf70698c` 2026-08-26 |
| [lraulin/planner](evidence/lraulin-planner.md) | Post-implementation check | `/overnight` checks as-built against spec acceptance | dropped in practice (dormant since 2026-10-16) | `overnight/SKILL.md`:49-51 |
| [lraulin/planner](evidence/lraulin-planner.md) | Per-change spec folder | Dated spec folder per significant change | changed (none after 2026-10-30) | `ls agent-os/specs` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Self-ticked status (corrected) | Extra statuses separating landed from verified | changed (22 spellings) | tracks.md:19-24 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Post-implementation check | Three-auditor tick-against-code; completeness critics; product re-audit | kept (episodic) | doneness-ledger.md@7122f1e:12; product.md:88-135 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Per-change spec folder | Stock Conductor TDD/coverage/git notes workflow | dropped 2026-07-17 | `609db51` |
| finger-lakes-app-57 (jarredb9) (adopter; [Conductor](evidence/methods/conductor.md)) | Ledger; scale ceremony | Table registry with OBE statuses; research and implementation in separate fresh sessions | kept | `3e7df72`; `9cd0a42` |
| edithatogo/voiage (adopter; [Conductor](evidence/methods/conductor.md)) | Self-ticked status (corrected) | Registry validator and normalisation script | kept | `acd23a3` |
| digitalpalidictionary/dpd-db (adopter; [Conductor](evidence/methods/conductor.md)) | Post-implementation check | Fork (kamma) with fresh-session review and lessons ("ticked checkboxes are not proof") | changed (replaced Conductor) | `e055731f` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Stable requirement IDs | Acceptance matrix per FR with evidence and verifier; "No-op passable?" column | kept | `kitty-specs/*/acceptance-matrix.json` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Scale ceremony | Missions shrink from ~7 to 2.8 work packages | changed | WP counts by `meta.json` month |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Ledger above specs | Release declaration of intent with milestone burndown | changed (prepended, never rewritten) | `docs/changelog/release-goals.md`, `4.0.0.md` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Per-change spec folder | Spec Kit folder per feature with converge in an external pipeline | dropped 2026-12-06 | `c5584b8`; `ce8062d` (#724) |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Standing context | Constitution principles folded into `.agents/rules/01` | changed | https://github.com/AntaresAndBharani/crosstrainingapp/pull/724 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Per-change spec folder | Spec Kit constitution/spec/plan/tasks; replaced by ADR + card + guard + review record | dropped 2025-12-24 | `5356c076f`; `3c7852ac8`, `b0886ecad` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Post-implementation check; deferred IDs | Spec Kit brownfield as-built specs; gaps turned into tracker IDs | dropped (Spec Kit ~22 h; outputs kept) | `5c45a0a9`; `17d5228a` (#773) |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Ledger above specs | Product graph renders tasks.md phases as done/total | kept until archive | #779, #813 `cf7dbff5` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Per-change spec folder; deferred IDs | Spec Kit with agent team, one feature; left-behind items as issues | dropped after one feature (tooling left) | `974d7eb7`; #375-#391 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Per-change spec folder; ledger | In-house SDD modelled on Spec Kit with `spec-status` dashboard | dropped 2026-08-18 → Superpowers | `6583c0ef8`; `dc4ba9f65`; `f90d5ad03` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) (no kit) | Stable requirement IDs | EARS requirement rows ticked by workflow on merge | kept | ADR-0039 `ed45706d` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Post-implementation check | Idea: check requirements and plan for gaps before building, citing Spec Kit | proposed | https://github.com/storytold/craft-anything/issues/2694 |

### Process packs and loops

Most packs were cut back by their own authors. Superpowers, GSD and BMAD trimmed after complaints about ceremony and token cost, though GSD's prompt corpus still grew about 16-fold overall. Compound engineering dropped its todos as write-mostly (#635). AI dev tasks dropped its process file because current models no longer needed it (#60). Research, plan, implement deprecated `humanlayer thoughts init` (#994, no reason given) and, separately, replaced full-code plans with outlines because "It gives more flexibility" (#1048). The Ralph playbook was changed mostly by its packagings (Stop hooks, circuit breakers); upstream also merged Specs Audit and brownfield modes, and its PR #9 stopped pushing every iteration. Adopters who kept a pack for months added a standing layer the pack does not ship: an index, a status script, a verification report or a tracker.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| Method: [BMAD](evidence/methods/bmad-method.md) | Staged pipeline; status derived | Brief → PRD → arch → stories; v7 `tickets.py status/next/trace`; only human writes `done` | changed (v4 → v6 → v7) | docs/start/how-bmad-works.md@5b9138e6; `8065f252` |
| Method: [GSD](evidence/methods/gsd.md) | Status derived | Status from PLAN/SUMMARY on disk; ADR-1817; `covered_digest` | changed | https://github.com/open-gsd/gsd-core/issues/2562; `137f3fbb9` |
| Method: [GSD](evidence/methods/gsd.md) | Scaling ceremony | Quick Mode / `/gsd-fast` | kept | legacy 1.7.0 (2026-01-19) |
| Method: [Superpowers](evidence/methods/superpowers.md) | Plan as progress record | Checkboxes "for tracking", never ticked by executors | proposed fix only (PR #2395 draft) | https://github.com/obra/superpowers/issues/1075 |
| Method: [Superpowers](evidence/methods/superpowers.md) | Deferral ledger | Deferred minors in git-ignored ledger, deleted at finish; PR body on `dev` | changed (unreleased) | https://github.com/obra/superpowers/issues/2253; `e283bd9` |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Lessons store | `docs/solutions/`; cheapest durable form first (test, lint, standard, learning) | changed (2026-11-02) | PR #1979; `skills/ce-compound/references/form.md`@ae7c28d |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Deferral ledger | File-based todos removed as "write-mostly" | dropped (2026-04-21) | https://github.com/EveryInc/compound-engineering-plugin/pull/635 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Status derived | No status in plans; progress from git | changed (2026-04-24 / 06-09) | PR #666; PR #921 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Staged pipeline | Per-sub-task approval and process file removed | dropped (2025-10-29) | `692b95b`; https://github.com/snarktank/ai-dev-tasks/issues/60 |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Fresh context per stage | Three sessions passing a markdown file | kept; outlines replace full-code plans | `ace-fca.md` L218; https://github.com/humanlayer/humanlayer/issues/1048 |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Where artefacts live | Separate thoughts repo | dropped (deprecated 2026-06-18) | https://github.com/humanlayer/humanlayer/issues/994 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Unattended loop | Outer loop, disposable plan, specs, backpressure | changed by packagings (Stop hook, circuit breakers) | README.md@88d488a l.218; plugins/ralph-loop/README.md@97d48671 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Unattended loop | `bmad-loop` Codex dev / Claude review, caps on cycles and tokens | kept | `.bmad-loop/policy.toml`@9fd66c6a |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Deferral ledger | DW-1..DW-552 ledger; sweep with owner answers | changed (sweep dormant after 2026-09-06) | `_bmad-output/initiative-eventstore/deferred-work.md`; `.bmad-loop/decisions.json` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Verification at close | Executable gate validators and seals | dropped (2026-11-29) | `0eaa531a`; `sprint-change-proposal-2026-11-29.md` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Shedding layers | "Remove BMAD" reset and reinstall | changed (2026-06-02) | `549c3556` |
| amalik/convoke-agents (adopter; [BMAD](evidence/methods/bmad-method.md)) | Plan as progress record | `sprint-status.yaml` kept current; custom statuses | kept | `sprint-status.yaml`@22c6569c |
| redhat-cop/vault-config-operator (adopter; [BMAD](evidence/methods/bmad-method.md)) | Plan as progress record; Shedding | Commit pair per story; `finalize-story.py`; global skill install | kept | `e4602ee`; `1344521` (PR #403) |
| Websoft9/websoft9 (adopter; [BMAD](evidence/methods/bmad-method.md)) | Plan as progress record | Board left to rot | dropped in practice (Inferred) | `0ac52221` vs story 5-1 |
| monocongo/climate_indices (adopter; [BMAD](evidence/methods/bmad-method.md), [Decision records](evidence/methods/decision-records.md)) | Staged pipeline | BMAD planning artefacts deleted | dropped (2026-05-31) | `eb98c080`; issue #858 |
| nissimbuchs/BATbern2 (adopter; [BMAD](evidence/methods/bmad-method.md)) | Deferral ledger | Grooming pass of deferred work into clusters | kept | `ffc9a40a` |
| LexCraft-IT/lexcraft-core (adopter; [BMAD](evidence/methods/bmad-method.md), [Superpowers](evidence/methods/superpowers.md)) | Shedding; Staged pipeline | BMAD archived; Superpowers rounds with owner decision IDs | changed (2026-08-26) | `76186f4d`; CLAUDE.md lines 133–135 |
| allaydesai/Trading-ntrader (adopter; [BMAD](evidence/methods/bmad-method.md)) | Shedding layers | BMAD replaced by Superpowers + OpenSpec; CLAUDE.md 279 → ~105 | changed (2026-11-21) | `828b3eb` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Shedding layers | BMAD removed from engine, optional toolbox pool | dropped (2026-09-15) | https://github.com/abdelrahmannasr/yadflow/pull/247 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Shedding layers | BMAD skills added then pruned | dropped (2026-05-01 / 09-17) | `b0bd46b`; `79b63d4` |
| McFredward/TableTop-Beamer (adopter; [GSD](evidence/methods/gsd.md)) | Plan as progress record | STATE.md as single tracker, ballooned to 1,769 lines | dropped (left in place) | `.planning/STATE.md`; `3d6b1a0` |
| amikos-tech/chroma-go (adopter; [GSD](evidence/methods/gsd.md)) | Scaling ceremony | GSD quick tasks per GitHub issue | kept until lapse (2026-08) | `260731-tq1-verify-and-address-issue-499` |
| DataZooDE/polars-statistics (adopter; [GSD](evidence/methods/gsd.md)) | Scaling ceremony; Plan as progress record | Quick-batches; coherent STATE | kept (3 months) | `cd1229b` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Verification at close | GSD VERIFICATION 26/28 for one milestone | dropped (2026-06-28) | `.planning/phases/02-screen-migrations/02-VERIFICATION.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Shedding layers | Agent-setup audit recommended demoting ignored governance (GSD to opt-in, session-setup to on-demand) and one-in-one-out; the same-day commit replaced the GSD enforcement block in CLAUDE.md with an optional note and removed two unused skills | one-off (2026-07-03) | `tasks/claude-code-audit-report.md` l.13, l.91, l.99, l.122; `29e9fc392` |
| musicislife08/TelegramGroupsAdmin (adopter; [GSD](evidence/methods/gsd.md), [Superpowers](evidence/methods/superpowers.md)) | Shedding layers | GSD replaced by Superpowers two days later | changed (2026-03-21) | `3389f325` |
| trek-e/Stash2Plex (adopter; [GSD](evidence/methods/gsd.md)) | Lessons store; Shedding | GSD debug notes kept; moved to GSD 2 then PRs | changed (2026-03-13) | `289aeef` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Staged pipeline | Superpowers chain with owner approval | kept (rarer since Oct) | docs/superpowers/AGENTS.md@47d1eaa29:7-13 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Dated write-once records | Plans frozen after merge by policy | kept | `docs/superpowers/plans/README.md`@47d1eaa29:3-5 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Verification at close | `/verify-spec` live verification reports | dropped in practice (none since 2026-09-05) | `2026-08-25-gcp-openbao-verification.md` |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Staged pipeline; Plan as progress record | Spec → plan → SDD; 0 of 854 boxes ticked | kept (pipeline); never used (ticks) | `docs/superpowers/plans/*` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Status derived (index) | Generated `docs/superpowers/plans/INDEX.md` with a status column | dropped with the Superpowers plan stream (after 2026-09-05); the doc-status gate itself continued, advisory since 2026-10-01 | `25b22d16d`; `dfe2540f2` ([evidence/methods/superpowers.md](evidence/methods/superpowers.md)) |
| Futsch1/medTimer (adopter; [Superpowers](evidence/methods/superpowers.md)) | Plan as progress record | Hand-ticked tables with `[—]` skip and Status line; hand indexes | kept | `669f23ef` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Where artefacts live; Dated records | Removed from `docs/superpowers`; later plans kept as historical in `docs/internal` | changed (2026-06-21) | `5d88ee7d`; `1c6dec7f` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Shedding layers | Superpowers plans replaced by Backlog.md tasks | changed (2026-10-09) | `eca60b7c`; `6fab154c` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Where artefacts live | Plans banned from `docs/` by script | dropped (used 2026-05-25 to 05-29, deleted 2026-05-29 and 06-23), then banned | AGENTS.md@7c62a34dce l.110 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Plan as progress record | Checkbox plans replaced by status lines/banners | changed (2026-11-16) | `design/webgpu/plans/*` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Shedding layers | Superpowers specs tagged with Backlog.md ids; Superpowers dropped, tracker kept | changed (after 2026-07-06) | `f32071cd` ([evidence/methods/superpowers.md](evidence/methods/superpowers.md)) |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Unattended loop | Ralph harness kept behind a usage counter | proposed removal, undecided | ROADMAP l.779 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Lessons store | `docs/solutions/` learnings; flake register | kept | `docs/solutions/test-failures/suite-only-flakes-observed-register.md` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Staged pipeline | CE plans with R/U ids | dropped (after 2026-07-30) | `docs/plans/` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Lessons store | `docs/solutions/` within a facts/decisions/lessons/words taxonomy | kept | `948301a0a` |
| Jamf-Concepts/jamf-cli (adopter; [Compound engineering](evidence/methods/compound-engineering.md)) | Lessons store | Pattern copied without plugin; rules cite learnings | kept | `a754bd8` |
| EvilBit-Labs/opnDossier (adopter; [Compound engineering](evidence/methods/compound-engineering.md)) | Lessons store | Learnings amended in fix PRs; one store refresh | kept | `c064a89`; #823 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Plan as progress record | 5,991-line Master Task List as a reconciliation ledger; `process-task-list.mdc` grew to 211 lines | dropped (ledger frozen 2026-10-19, `b8fe1072e`); process rule deleted 2026-08-05, restored unchanged 2026-10-09 (`d75f8f91`) | `tasks/TASKS/rules/generate-tasks.mdc`@40e8ce1d; `0f2658b4` ([evidence/methods/ai-dev-tasks.md](evidence/methods/ai-dev-tasks.md)) |
| treycausey/flowstate (adopter; [AI dev tasks](evidence/methods/ai-dev-tasks.md)) | Plan as progress record | Stale checklist explicitly demoted | dropped (2026-08-11) | `c615e1c` |
| bxmty/dotca (adopter; [AI dev tasks](evidence/methods/ai-dev-tasks.md)) | Deferral ledger; Dated records | PRD with Status, "Decisions (settled)", follow-ups file; archive folder | kept | `b122b14`; tasks/prd-paid-checkout-and-email-redundancy.md@ea7b059 |
| ChrisRomp/playa-plan (adopter; [AI dev tasks](evidence/methods/ai-dev-tasks.md)) | Shedding layers | ai-dev-tasks replaced by GitHub issues and Copilot agent PRs | dropped (tasks/ last touched 2025-06-05; rule files deleted 2026-05-14) | `e3b2118` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Fresh context per stage; Status derived | Four core stage commands; GitHub Project statuses as gates | kept | `d61472797f` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Plan as progress record | Process-log frontmatter status | kept but stale (72 of 87 point at closed issues) | `thoughts/shared/processes/…`; `proc_vs_gh.txt` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Status derived; Shedding | One canonical plan + packet manifest, status script, compaction, allowlist guard | kept | `scripts/v2_plan_status.py`; `scripts/v2_archive_status.sh`; `2ab04ca8c` |
| apideck-libraries/vault-core (adopter; [Research, plan, implement](evidence/methods/research-plan-implement.md)) | Status derived | JSON progress file per plan instead of checkboxes | kept | `thoughts/shared/progress/<plan>-status.json` |
| posit-dev/vip (`thoughts/shared/plans/` path match only, not a template user; [Research, plan, implement](evidence/methods/research-plan-implement.md)) | Dated records | Deleted 20 finished plans with no done marker | changed (2026-09-14) | `2053538c` |
| cdubiel08/ralph-hero (adopter; [Research, plan, implement](evidence/methods/research-plan-implement.md)) | Status derived | 11 states → 6; "Phase is derived, never stored" | changed (2026-07-31) | `e5ba8446` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Unattended loop; Verification | Plan/build modes; parity reports as status; all loop files deleted at release | dropped (2025-09-09) | `4a050e9`; `8d13cef` |
| apache/magpie (adopter; [Ralph loop](evidence/methods/ralph-loop.md)) | Unattended loop; Verification | Four beats, `.last-sync`, evidence before queuing a gap, human keeps PR | kept | `fdb56da8`; tools/spec-loop/README.md@HEAD |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Unattended loop | Gate-defined done, no push, human escalations | dropped (after 2026-07-30) | `604ee4698c`; `abc0aef791` |
| mifunedev/agro (adopter; [Ralph loop](evidence/methods/ralph-loop.md)) | Plan as progress record | Ralph runner deleted; `prd.json` kept as task contract | changed (2026-08-23) | `ac8aa433` |
| [smsharma/clax](evidence/smsharma-clax.md) | Unattended loop | `while true` GPU loop and one-day Ralph trial | dropped (loop 2026-02-22; Ralph 2026-02-11) | `60a9eb7`; `1cd05be` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Unattended loop | `.ralphrc` only | installed, never used (no evidence of use) | `64971405` |
| [storytold (org)](evidence/storytold-org-survey.md) | Where artefacts live | No packaged pack; founder plan in gitignored `plan/`; skills corpus repo left empty | decided-not-adopted (Inferred) | storytold/craft-skills; filmcraft CLAUDE.md@3e834442 |

### Agent task trackers

Capture works: follow-ups get filed. Accuracy does not hold, because most statuses are claims the agent writes by ritual. Trackers stayed true where a merge hook or orchestrator wrote the status, where the status write rode in the same change as the code, or where a periodic check rebuilt the list from the product.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| Method: [Beads](evidence/methods/beads.md) | Computed ready set | `bd ready` over dependency edges; hash IDs | kept | README @ b9fabb2; CHANGELOG v0.20.0 |
| Method: [Beads](evidence/methods/beads.md) | Capture everything | ban markdown TODOs; `discovered-from`; land-the-plane follow-ups | kept | `internal/templates/agents/defaults/beads-section.md` @ b9fabb2 |
| Method: [Beads](evidence/methods/beads.md) | Where data lives | JSONL in git → Dolt `refs/dolt/data` | changed | CHANGELOG line 12500 (v0.56.0); README @ b9fabb2 |
| Method: [Beads](evidence/methods/beads.md) | Teaching the agent | managed block plus `bd prime` hooks; minimal profile | changed (shrunk) | CHANGELOG line 12127; #295; #2139 |
| Method: [Beads](evidence/methods/beads.md) | Grooming | `bd stale`/`orphans`/compaction | kept, rarely run | docs/cli-reference/stale.md; q2 ages |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Done needs evidence | AC checkboxes; "Code presence … not verification evidence"; DoD | kept, not enforced | task-finalization.md@b52fc8b4; https://github.com/MrLesk/Backlog.md/issues/1302 |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | One writer | CLI-only mutation | kept | overview.md@b52fc8b4 |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Closed items | completed/ → archive keeping IDs | changed | `bea1d1f8` BACK-719; #997 |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Teaching the agent | 873-line guide → 388-byte nudge | changed | `b2dbe163`; `38e220d1` |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Parallel identity | sequential IDs; diagnosis not prevention | decided-not-adopted (prevention) | https://github.com/MrLesk/Backlog.md/issues/711 |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Status as claim | PRD → tasks.json; set-status ritual | kept; upstream stalled 2026-04 | dev_workflow.mdc@c0c98d36; `c0c98d36` |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Teaching the agent | 83,706 bytes of always-apply Cursor rules in five files | kept (not shrunk) | `wc -c` of the five `alwaysApply` files in `assets/rules/` at `c0c98d36` |
| Method: [CCPM](evidence/methods/ccpm.md) | Status as claim / two sources | files plus GitHub issues, push-only sync in v2 | changed (pull removed) | `af74666`; https://github.com/automazeio/ccpm/issues/1027 |
| Method: [CCPM](evidence/methods/ccpm.md) | Teaching the agent | ~6,800 lines → 1,188-line skill | changed | `af74666` |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | One writer | CLI verbs over hand-editable `backlog.md`; byte-exact round trip | kept; upstream silent since 2026-09-22 | README.md@9401ff8 lines 18-19, 197 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Human-decision state | owner holds with until-date | kept, disputed | README lines 100-101; https://github.com/kunchenguid/tasks-axi/issues/87 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Closed items | `done_keep` 10 → `done-archive.md`, never delete | kept | AGENTS.md@9401ff8 lines 46-47 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Where data lives | own tracker in git → Dolt → private ledgers; public work in GitHub Issues | changed | `f4050946f`; `7993ed65c`; `0773e6334` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Consistency checks | `bd doctor` orphan check; item ID at end of subject | kept | `240a4e2db`; AGENTS.md l.193-194 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Grooming | mass close 299 as stale; reaper auto-close | kept, disputed | `.beads/backup/issues.jsonl@94cc8228`; https://github.com/gastownhall/gastown/issues/4911 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Where data lives | JSONL removed from git, CI rejects it | changed | `a98299b8` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Tie status to change | "Mark Done after merge" commits → finalize on task branch | changed | [evidence file](evidence/MrLesk-Backlog.md.md), Tried and abandoned |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Parallel identity | CLI allocator and lock after ten duplicate groups | kept | `0367215d` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Closed items | 585 completed/ files no longer read | changed (unplanned) | `38e220d1` |
| steveyegge/efrit (adopter; [Beads](evidence/methods/beads.md)) | Closed items / plans | purged 285 closed issues; deleted plans and STATUS.md | dropped (records) | `.beads/deletions.jsonl` @ a4d9001; `a5f49bb` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Leaving a tracker | bd → br → braid with IDs preserved; frozen archive | changed | `d0b8229c`; `bfab083a` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Grooming | in-progress audit 55 → 3; deferral pass | one-off (problem recurred) | `520c4ff0` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Tracker for state, documents for intent | 1,446 top-level plans (2,276 files under `claude-notes/plans/`); 1,683 of 3,147 strands cite a plan path | kept | AGENTS.md @ d7626915 lines 69-71; https://github.com/quarto-dev/q2/issues/1469 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Reality check | per-area inventory → divergence table → strands | kept | `claude-notes/research/2026-07-13-lua-api-mismatch-catalog.md` |
| subsy/ralph-tui (adopter; [Beads](evidence/methods/beads.md)) | Leaving a tracker | stopped after 12 days; instructions left | dropped (rot in place) | `3cf6e73`; AGENTS.md @ c0424d7 |
| atgreen/evergreen (adopter; [Beads](evidence/methods/beads.md)) | Computed ready set / claims | 722 closures in 5 weeks; item IDs in PR bodies | kept | `.beads/interactions.jsonl`; `6266499c` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Reality check | vision checklist → NO_BEAD → epics with "Done when"; open final item | kept (episodic) | `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md`; `bv-oonu.11` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Done needs evidence | independent verifier on exact revision; bare close reasons fell then rose | kept (bare close reasons rose again in Oct: 54 of 291) | bridge plan lines 1736-1737 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Grooming | stale in-progress reaper script | kept; 206 still in_progress | `docs/stale_in_progress_bead_reaper.md` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Done needs evidence / claims | closure on cited oracle evidence; CLOSE-REQUEST, coordinator closes | kept | `bd-reality-check-1022-llk6g`; AGENTS.md@4e60330 lines 23-25 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Reality check | Dec 7 check filed 12 NO_BEAD gap items | kept | `83931156` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Status as claim (accurate) | owner closes epics and decisions; won't-do closures | kept | `4524f787`; `baa140d5`; `.beads/issues.jsonl@ed05c73` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Human-decision state | `decision` issues; decision-gate issue blocks epic | kept | gr-u7t0.22; gr-87j |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Tie status to change | commit JSONL with related code changes | kept (partly followed) | CLAUDE.md line 47 |
| [jlevy/squares](evidence/jlevy-squares.md) | Consistency checks / claims | `check_bead_tree.py`; confirmed claim OR-19; handoff, not `tbd ready`, as queue | kept | OR-4; OR-19; `check_bead_tree.py` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Done needs evidence | readiness matrix read from AC ticks and notes; commit-msg hook | kept | `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md`; `ab5fba58` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | One writer | MCP ↔ CLI flips; hook blocks direct task edits | changed | `09b44da6`; `2edd6ac5` |
| ai-sdlc-framework/ai-sdlc (adopter; [Backlog.md](evidence/methods/backlog-md.md)) | One writer / consistency | own task writer; CI drift gate | kept | `a1a840eb`; `.backlog-drift.yml` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Reality check | rules → gaps → tasks; audit task per new rule | kept | `docs/conventions/backlog.md:27-28`; https://github.com/gematik/zero-lab/pull/63 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Grooming / closed items | prune to essentials, then delete archive | changed | `17ff72e9`; `60fd9cce` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Parallel identity | tasks created on main only | kept (collisions recurred) | `docs/conventions/backlog.md@2530f9ae:16-18`; `d5aaae5b` |
| rmusser01/tldw_chatbook (adopter; [Backlog.md](evidence/methods/backlog-md.md)) | Parallel identity | lessons file on ID collisions | kept | `backlog/docs/lessons-backlog-hygiene.md@28391c524c` |
| unoplat/unoplat-code-confluence (adopter; [Backlog.md](evidence/methods/backlog-md.md)) | Status as claim | 10 tasks In Progress 7+ months after shipping | dropped (rot in place) | `229ffd03`; `6b2b4a1f` |
| hsb3/claude-config (adopter; [Backlog.md](evidence/methods/backlog-md.md)) | Leaving a tracker | removed Backlog.md, moved to Linear, kept a history note | dropped | `3bc6050` |
| zamotkin/extrahealthgarmin (adopter; [Taskmaster](evidence/methods/taskmaster.md)) | Leaving a tracker | removed Taskmaster; replaced by Beads and ADRs | dropped | `cbfa9a7`; `7524ac2` |
| netzhuffle/parmelae-bot (adopter; [Taskmaster](evidence/methods/taskmaster.md)) | Leaving a tracker | Taskmaster removed; GitHub issue tracking configured | dropped | `016f56d`; `0c3d022` |
| basicalex/agent-ops-cockpit (adopter; [Taskmaster](evidence/methods/taskmaster.md)) | One writer / plans | own TUI over Taskmaster format; PRDs archived | dropped (tool), kept (PRDs) | `aa54e6f`; `d8d454a` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Status as claim (three views) | master and two views disagree on 27 tasks | changed (stopped after May 2026) | `39de48a`; `6f70966` |
| ContextLab/orchestrator (adopter; [CCPM](evidence/methods/ccpm.md)) | Status as claim / two sources | files `open`, GitHub bulk-closed | dropped | https://github.com/ContextLab/orchestrator/issues/420 |
| hallfjonas/cerulean-echoes (adopter; [CCPM](evidence/methods/ccpm.md)) | Tie status to change / closed items | status in same PR; delete epic after promoting decisions; sync off | kept (3 weeks) | CONTRIBUTING.md@c89c690 lines 75-77; `c4c50a2` |
| agnislav/claude-code-config-manager (adopter; [CCPM](evidence/methods/ccpm.md)) | Capture everything | `.claude/quicks.md` parking lot; flattened archive | kept | `500bbe7` (quicks.md added 2026-04-22), `0ffe5f7`; `9dea0a0` |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Tie status to change / human decisions | orchestrator writes spawn and done; owner holds; orphan sweep | kept | AGENTS.md@b9f97fa5 lines 214, 374; docs/configuration.md line 3797 |
| thapr0digy/flowryn (adopter; [tasks-axi](evidence/methods/tasks-axi.md)) | One writer | intent journal and reconciler around tasks-axi | kept | docs/m0-verdicts.md lines 51-60 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Reality check / capture | audit-seeded ledger; debt-marker CI gate | changed (ledger used once) | `7e174a0`; `scripts/check-debt-markers.js` |
| hamdi-ab/ethiolink (adopter; [tasks-axi](evidence/methods/tasks-axi.md)) | Tie status to change (inferred) | `(merged DATE)` written before merge | kept, inaccurate | `c92c219`; https://github.com/kunchenguid/tasks-axi/issues/88 |
| edheltzel/Forge (adopter; [tasks-axi](evidence/methods/tasks-axi.md)) | Tracker for state, documents for intent | GitHub issue durable; tasks-axi mirrors in-flight work | kept | AGENTS.md@ee40f94 line 105 |
| sjwestern/plan-axi (adopter; [tasks-axi](evidence/methods/tasks-axi.md)) | Tracker for state, documents for intent | ADRs and step files for intent; tasks-axi for state; `done_keep = 1000` | kept | docs/decisions/0013…md@7f03558 |
| minhtri2710/agentcut (adopter; [tasks-axi](evidence/methods/tasks-axi.md)) | One writer (format outlives tool) | hand-edited tasks-axi grammar; Done section deleted | changed | `d573911` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Tie status to merge / leaving a tracker | merge hooks tick tickets and requirements; Beads retired after triage against code | kept (hooks); dropped (beads, Task Master) | `cfcd20e0`; `96e5e607`; `9077a450` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Leaving a tracker | Beads → GitHub Issues with migration and memory triage | dropped | `c9c71814`; #134 |
| [rue-language/rue](evidence/rue-language-rue.md) | Leaving a tracker / human decisions | Beads → side branch → Linear; Todo vs Backlog boundary | dropped (beads); kept (Linear states) | `b141753b3`; `df2994c8b`; AGENTS.md:216 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Leaving a tracker | Beads tried 27 minutes; own board kept | decided-not-adopted | `b9ec794f4`; `5301e16ff` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Leaving a tracker / consistency | Beads retired; own goals with drift listing | dropped (Beads); kept (drift check) | `5fd54dd3e`; `checkpoint_parsers.py` lines 2236-2239 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Leaving a tracker | ROADMAP.json → Beads → own Fleece | changed | `d47c4e2e`; `c029ef7a` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Grooming (no packaged tracker) | claims sweep releases idle claims on issues | kept | issue #10589 comments |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Tie status to change (no packaged tracker) | status row updated in the same PR | kept | CLAUDE.md `c446659` |
| adrianco/retort (adopter; [Beads](evidence/methods/beads.md)) | Computed ready set (evaluation) | Beads as an experimental factor; adds cost on short tasks | n/a (experiment) | `experiments/adrianco/experiment-1/results.md` |

### Memory banks, decision records, instruction conventions and intent documents

Each of these gives a model worker something durable to read. Each is cheap to write and costly to keep true. What lasted was tied to an event that happens anyway, such as a commit checklist, a PR template, a triage bot or a lint.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| Method: [Memory bank](evidence/methods/memory-bank.md) | Session journal | Six model-written files read every task; "update memory bank" | changed (journal step removed 2025-05; concision added 2026-02, lost 2026-05) | cline_docs @1d37328 line 34; cline/cline `e884699d`, `47f6d00f` |
| eusholli/tabula-rasa-net (adopter; [Memory bank](evidence/methods/memory-bank.md)) | Session journal → repo-committed memory | Bank retired; `memory/` one fact per file with admission test and `memory-check` gate | dropped (bank); kept (replacement) | `3db8c72`; AGENTS.md@HEAD lines 155-171 |
| nickeprice/TheFishReport (adopter; [Memory bank](evidence/methods/memory-bank.md)) | Session journal | activeContext to 119 KB; replaced by PLAN.md checkboxes, icebox, invariants | dropped | `1674dd8`, `8ad2440` |
| mloda-ai/mloda-registry (adopter; [Memory bank](evidence/methods/memory-bank.md)) | Session journal | Bank folded into docs verified against code | dropped | https://github.com/mloda-ai/mloda-registry/pull/357 |
| msitarzewski/brew-browser (adopter; [Memory bank](evidence/methods/memory-bank.md)) | Session journal | 85-file bank, AGENTS.md mandates persistence; untouched since 2026-08-10 | dropped (left to rot) | activeContext.md@HEAD; `e7b4acc` |
| u9401066/med-paper-assistant (adopter; [Memory bank](evidence/methods/memory-bank.md)) | Session journal | Roo-style bank synced by pre-commit checklist | kept (activeContext became a log) | AGENTS.md@52a334d line 216 |
| styler-ai/ProjectAtlas (adopter; [Memory bank](evidence/methods/memory-bank.md), [OpenSpec](evidence/methods/openspec.md)) | Session journal | One handoff file; tracker, OpenSpec, source, tests authoritative | changed | memory-bank/README.md@dc500a6 |
| robertelee78/hf2q (adopter; [Memory bank](evidence/methods/memory-bank.md)) | Session journal → typed records | Records with status, evidence, supersedes, valid-until | changed | AGENTS.md@ae37a614 lines 30-33 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Session journal | HANDOFF.md, next-session.md, CLAUDE.md session log; log split out | changed (split; next-session.md stale at HEAD) | `3baa703`; next-session.md lines 3–5 |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Session journal | CLAUDE.md as handoff + decisions, 407 KB peak; archived; shrunk | changed | `f52b1d4`, `49e651d`, `f67cadb` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Session journal | Agent memory file AGENT.md to 3,846 lines | dropped | `13545fa` (added), `a581cb7` (deleted 2025-08-29) |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Session journal (refused) | "Never a markdown handoff file between sessions" | kept | CLAUDE.md `f7e0c70` |
| [lraulin/planner](evidence/lraulin-planner.md) | Repo-committed knowledge | Rules found only in private memory moved into repo | changed | `4ab3391f` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Repo-committed knowledge | Memory policy: architectural decisions go in repo, not project memory | kept | AGENTS.md @ d7626915 lines 204-245; `c4b8429c` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Repo-committed knowledge; decisions where the agent reads | "Do not create agent-private memories"; `.roborev.toml` "do not flag" decisions | kept | constitution; `.roborev.toml` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Repo-committed knowledge | "Do NOT write project/reference memories"; no auto-documentation | kept | `983a2898a`; `9fd6ba551` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Repo-committed knowledge; decision log | Serena memories adopted then deleted; ADRs with three-part bar; index removed and re-created | dropped (memories); kept (ADRs) | `51b0ed152` (#5924); `docs/adr/README.md`:10 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Private memory with budget; intent per change; size budget | Budgeted private memory; VISION.md rule-by-rule triage; 9,000-word ceiling by review | kept | `bin/fm-startup-memory-budget.sh` (#1303); `74230fcd`; VISION.md line 39 |
| Method: [Decision records](evidence/methods/decision-records.md) | Append-only decision log | Numbered immutable records, supersede links, optional tools | tools unmaintained upstream (adr-tools last commit 2020, log4brains last release 2024-12); MADR template kept | adr-tools `b3279ba`; MADR `0aeec91` |
| apache/james-project (adopter; [Decision records](evidence/methods/decision-records.md)) | Append-only decision log | 78 records over 7 years; status extended with "& implemented" | kept (slowing) | `e6cf012043`; src/adr/ |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Decision log + mechanical checks | 311 records; binding + gate front matter; CI gates; commit-msg guard on fabricated approvals | kept | ADR-080; `aaf69458`; AGENTS.md:156 |
| open-gsd/gsd-core (adopter; [Decision records](evidence/methods/decision-records.md), [GSD](evidence/methods/gsd.md)) | Decision log + mechanical checks | Generated index, lifecycle lint, issue-number IDs, ratification audit | kept | `67a9243cf`; docs/adr/README.md |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Append-only decision log | Timestamp IDs after collisions; ADRs read by every pipeline stage | changed | docs/adr/README.md; `267f8632` ([evidence/methods/decision-records.md](evidence/methods/decision-records.md)) |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Append-only decision log | Three-part bar, supersede-don't-delete, flag contradictions in PR; 11 duplicate numbers | kept (collisions unresolved) | CLAUDE.md lines 729-732 |
| monocongo/climate_indices (adopter; [BMAD](evidence/methods/bmad-method.md), [Decision records](evidence/methods/decision-records.md)) | Decision log (amend in place) | Status as implementation log; deleted source-grep compliance tests | changed | ADR 0015; ADR 0008 |
| mattpocock/skills (ADR rule used by agents) (adopter; [Decision records](evidence/methods/decision-records.md)) | Decision log (delete superseded) | Delete superseded ADRs; Status field removed | changed | PR #1507, `8755a4c9` |
| [rue-language/rue](evidence/rue-language-rue.md) | Decision log + mechanical checks | Validated lifecycle; principle ADRs; "historical ADRs provide context, not proof" | kept | `scripts/validate-adrs.py` (`91a1d392b`); AGENTS.md:54 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Decision log; decisions where agent reads | 55 records under a "never edited after it lands" rule (42 modified later, 23 by commits other than its three spelling fixes); owner standing rules; dated owner quotes | changed (records quiet after agent loop) | design/decisions/README.md; design/owner-standing-rules.md |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Append-only decision log | Hundreds of ADRs; 43 renumbered; checker excluded from CI | kept (collisions persist) | `5f8111246`; ADR-480 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Decision log + mechanical checks | Dated amendments; tests enforce superseded ADRs; ID collisions | kept | `test_adr_hygiene_convergence_retirement.py`; `5b0dd7b859` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Append-only decision log | Two-way supersede; 7 of 25 still proposed | kept (status lags) | decision-7/decision-14 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Append-only decision log | 34 ADRs; the Godot index lists 18 and omits the recent ADR-0031/0032/0033/0038, and it lists Proposed ADR-0021/0022 under Accepted; Proposed ADRs cited as authority | kept (index drift) | `ADR_INDEX_GODOT.md@704880b` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Decision log; intent per change; canonical entry; size budget; evidence-driven curation | ADRs (collision, stale status); VISION + answers; merged AGENTS/CLAUDE; 5,000-token budget; one Backpass run | kept (vision frozen) | `7e174a0`; `73f13b0`; `6bc1d76` (#427) |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Decision log (stalled); decisions where agent reads | One ADR; CLAUDE.md invariants "do not 'fix' it back" | dropped (ADR practice stalled) | docs/adr/; CLAUDE.md lines 240-272 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Decision log (stalled); decisions where agent reads | JSONL register + 2 ADRs abandoned; owner decisions in AGENTS.md with item id | dropped (register); kept (AGENTS.md) | `docs/decision_register.jsonl`; AGENTS.md lines 301-302 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Decisions where agent reads; shared rules | RULE 2 to stop agents "fixing" broadcast; RULE 0.5 suite-wide file; 3 ADRs, one stale | kept (rules); dropped (ADRs after Feb) | `6e9c7615`; `201ccb93` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Decision log (dropped); repo vs private memory | Record 009 added and deleted; `gt remember` instead of MEMORY.md | dropped (record); kept (gt remember, reported broken) | `1c82d514`, `88f784a9`; `37bc19d4` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Decisions where agent reads; lessons journal; evidence-driven curation | Owner decisions in CLAUDE.md went stale; lessons 470 lines then consolidated; transcript audit | changed | `fd4a8be6a`; `1eab281bb`; `tasks/claude-code-audit-report.md` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Decisions where agent reads; decision log | Dated owner quotes in AGENTS.md; ADRs with supersession; manual propagation into 30 files | kept | ADR-0005; `web-uk/AGENTS.md` lines 16-17 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Decisions outside docs | Decisions in commit messages or bd `decision` issues, not in `docs/` | kept | CONTRIBUTING.md line 96 |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) | Canonical entry point | One file name, nested files, "living documentation" | kept (text unchanged since `ba9474a`) | `FAQSection.tsx@d001185` lines 20, 29 |
| openai/codex (adopter; [AGENTS.md convention](evidence/methods/agents-md.md)) | Canonical entry point | Root grew to 22.6 KB, then deleted; nested files kept | dropped (root) | `18131270fe` |
| apache/airflow (adopter; [AGENTS.md convention](evidence/methods/agents-md.md)) | Routing to skills; evidence-driven curation | 537 → 239 lines via skills after evaluation; edits by lazy consensus | changed | https://github.com/apache/airflow/pull/73254; `82b4d5750d` |
| vercel/next.js (adopter; [AGENTS.md convention](evidence/methods/agents-md.md)) | Routing to skills; size budget | Trims citing the Codex cap; skill pointers | changed | `bae89014c1`; `1ae491021d` |
| DataDog/dd-trace-go (adopter; [AGENTS.md convention](evidence/methods/agents-md.md), [Backpass](evidence/methods/backpass.md)) | Routing root; evidence-driven curation | 26-line router, "must stay short"; nested file deleted for disuse; one Backpass run | kept | `c7cd61796`; `315e5709b`; `2fb3a7421` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Canonical entry point; intent document | Vendor files collapsed into AGENTS.md + symlink; MANIFESTO as constitution | kept | `7f4cbde7`; AGENTS.md lines 9-11 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Canonical entry point | Mirror → symlink → generator → pointer | changed | `c8fddfe7e`, `68eff0348`, `155162a6b`, `5ab2d4153` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Canonical entry point; shared rules | Three identical entry files pointing to org baseline | changed | `1eeb4842`; `4ee739d6` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Routing to scoped files | 91 AGENTS.md files (root plus 90 directory files), 38,543 lines; root pushes everything down | kept (total growing) | `general.md@609db51:86-91` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Routing to skills; size budget; intent per change | Three prunes; 15 skills via Backpass; MemoryFilesRule; VISION refusals | changed (episodic prunes; rule softened) | `0b0f308`, `13cdf1a`, `d9f1f8c`; #1189, #1203 |
| [storytold organisation](evidence/storytold-org-survey.md) | Shared rules with provenance; size budget | 37-rule block with source sha + sha256; byte check; trimmed under 8 KB once (`7853567`), 8,213 bytes at HEAD | kept (copies frozen at old text) | craft-contrib `52e5da5`, `7853567`; filmcraft #5090 |
| Method: [Vision](evidence/methods/vision.md) | Intent per change | Accept/resist policy, hypotheticals, owner approval; answers file banned | changed (`7a20c38`, `8d0b200`) | SKILL.md@acf4d65 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Intent per change | STRATEGY.md Vision + PR-template "Vision check" | kept (38 of 55 PRs) | `b2f7599e4` (#1479); `.github/pull_request_template.md` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Intent document | VISION.md frozen; decisions split into PRODUCT.md | changed | #603; #3983 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) (intent) | Intent document | Reality checks against VISION with 28-row checklist | kept | `83931156` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Intent document | Spec Kit constitution deleted; principles carried forward by reviewer | dropped | PR #724 |
| Method: [Backpass](evidence/methods/backpass.md) | Evidence-driven curation; size budget; routing to skills | Transcript-evidenced edits under 5,000-token budget, human apply | changed (`e63f555`, `85d5105`); activity falling | `README.md:556-557`; `VISION.md:19` |
| Cody-W-Tucker/nix-config (adopter; [Backpass](evidence/methods/backpass.md)) | Evidence-driven curation | About 6 runs in 2 months; nested files configured | kept | `0b7663d5` … `9656cc68` |
| carverauto/serviceradar (adopter; [Backpass](evidence/methods/backpass.md)) | Evidence-driven curation → checks | One run; file regrew; repeated mistakes moved into gates | changed | `69c22daa4`; `4d9d5d84f` |
| notsonormal/chronicler-engine (adopter; [Backpass](evidence/methods/backpass.md)) | Evidence-driven curation → checks | Configured, no visible runs; audit of 1,523 claims, ablation, rules into gates | changed | `56415d33` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) (lessons) | Lessons journal | LESSONS.md 394 lines + fragments, not loaded | kept (not loaded into AGENTS.md; unread is inferred) | docs/LESSONS.md |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | (absence) | No instruction file ever committed (`.aider*` gitignored at HEAD); rule in CONTRIBUTING never reached the model | n/a | `.gitignore` at HEAD (`.aider*`; `.aider.*` since `619cf47f5`); `git blame` of patch_coder.py etc. |

## Which problems each repository shows practices for

Each cell counts the rows in that repository's or method's "Practice table" (in its evidence file) that are tagged with the problem, and "Practices recorded" counts the rows; a row can carry several tags, so a line's cells can add up to more than its total. A dot means the reader recorded no practice for that problem. It does not mean the problem is absent, and a high count means more was written down, not that the project is better run. Most repositories show the problems themselves whether or not they have a practice for them (see the summaries under "Practices by problem"). Lines that share an owner are not independent sources: four Dicklesworthstone repositories, fifteen storytold repositories plus the organisation survey, two gastownhall repositories, and two kunchenguid repositories plus the kunchenguid methods Backpass, tasks-axi and Vision. The Backlog.md and Beads method lines read the same repositories as the MrLesk/Backlog.md and gastownhall/beads lines.

The problem numbers map to the guide's chapters:

| Problem | Chapter |
|---|---|
| P1 | [02 I cannot tell what is done or where the project stands](guide/02-cannot-tell-what-is-done.md) |
| P2 | [07 I fixed this already, and it is back](guide/07-a-fix-keeps-coming-back.md) |
| P3 | [03 Things I put off disappear, or pile up](guide/03-deferred-things-vanish.md) |
| P4 | [10 The instruction file keeps growing](guide/10-instructions-keep-growing.md) |
| P5 | [11 I cannot tell which part a change belongs in](guide/11-which-part-does-this-belong-to.md) |
| P6 | [06 Decisions I made do not stick](guide/06-decisions-do-not-stick.md) |
| P7 | [05 The product drifts from what I wanted](guide/05-product-drifts-from-intent.md) |
| P8 | [08 The documents say things the code no longer does](guide/08-documents-drift-from-code.md) |
| P9 | [12 Work is the wrong size, duplicated, or lost on the way in](guide/12-work-badly-sized-or-handed-out.md) |
| P10 | [13 I cannot read everything the agents produce](guide/13-cannot-read-everything.md) |
| P11 | [04 Over months I lose the thread](guide/04-losing-the-thread.md) |
| P12 | [09 There is a new document for everything](guide/09-a-new-file-for-everything.md) |

| Repository or method | Practices recorded | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [2389-research/orrery](evidence/2389-research-orrery.md) | 24 | 5 | 4 | 4 | 1 | 3 | 6 | 3 | 3 | 3 | 6 | . | 1 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | 18 | 3 | 5 | 2 | 1 | 2 | 4 | 2 | 2 | 2 | 5 | 4 | 1 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | 21 | 3 | 2 | 2 | 3 | 2 | 2 | 5 | 4 | 3 | 7 | 3 | 3 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | 21 | 7 | 2 | 1 | 2 | . | 1 | 2 | 5 | 4 | 7 | 2 | 3 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | 19 | 4 | 2 | 5 | 2 | 1 | 1 | 4 | 3 | 3 | 7 | 3 | 1 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | 29 | 4 | 3 | 4 | 2 | . | 8 | 4 | 4 | 6 | 9 | 3 | 1 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | 23 | 4 | 3 | 4 | 1 | 1 | 3 | 4 | 2 | 2 | 9 | 4 | 2 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | 29 | 7 | 4 | 5 | 6 | 1 | 3 | 5 | 6 | 4 | 7 | 3 | 2 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | 24 | 7 | 2 | 3 | 1 | 2 | 2 | 4 | 2 | 4 | 12 | 3 | 1 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | 20 | 6 | 2 | 5 | 1 | 4 | 4 | 4 | . | 7 | 6 | 5 | 3 |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | 26 | 5 | 3 | 3 | 2 | 3 | 3 | 3 | 5 | 6 | 5 | 3 | 3 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | 26 | 3 | 4 | 4 | 4 | 2 | 4 | 7 | 5 | 1 | 10 | 3 | 3 |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | 26 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 2 | 7 | 6 | 3 | 2 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | 24 | 2 | 4 | 3 | 1 | 1 | 5 | 4 | 3 | 4 | 9 | 4 | 2 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | 31 | 8 | 5 | 6 | 3 | 2 | 4 | 7 | 4 | 6 | 10 | 3 | 1 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | 31 | 5 | 4 | 3 | 4 | 2 | 5 | 4 | 5 | 4 | 8 | 5 | 2 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | 25 | 5 | 2 | 4 | 3 | 1 | 5 | 5 | 2 | 5 | 6 | . | 2 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | 24 | 5 | 3 | 3 | 2 | . | 2 | 3 | 2 | 5 | 9 | 3 | 3 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | 24 | 4 | 3 | 3 | 3 | 2 | 5 | 4 | 5 | 4 | 8 | 2 | . |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | 19 | 6 | 2 | 1 | . | 3 | 5 | 5 | 2 | 6 | 4 | . | 2 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | 27 | 6 | 5 | 3 | 7 | 2 | 3 | 5 | 3 | 7 | 6 | 3 | 1 |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | 30 | 5 | 3 | 7 | 5 | 2 | 4 | 4 | 3 | 5 | 11 | 4 | 4 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | 26 | 6 | 5 | 6 | 3 | 4 | 3 | 4 | 3 | 3 | 10 | 3 | 3 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | 23 | 6 | 1 | 2 | 4 | 1 | 4 | 3 | 3 | 3 | 11 | 6 | 2 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | 23 | 6 | 5 | 4 | 4 | 2 | 2 | 6 | 2 | 3 | 7 | 6 | 2 |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | 26 | 6 | 3 | 2 | 3 | 1 | 5 | 2 | 2 | 7 | 8 | 7 | 2 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | 29 | 8 | 4 | 3 | 1 | 3 | 3 | 4 | 2 | 7 | 10 | 3 | 2 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | 34 | 8 | 5 | 4 | 3 | 2 | 2 | 5 | 7 | 7 | 9 | 4 | 1 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | 28 | 6 | 3 | 3 | 3 | 3 | 2 | 2 | 3 | 7 | 8 | 5 | 2 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | 26 | 5 | 3 | 7 | 4 | 2 | 4 | 3 | 6 | 4 | 5 | 4 | 2 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | 17 | 6 | 2 | 2 | 3 | 1 | 3 | 4 | 2 | 3 | 6 | 3 | 1 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | 36 | 7 | 5 | 4 | 3 | 3 | 4 | 5 | 4 | 8 | 7 | 10 | 1 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | 27 | 5 | 2 | 2 | 3 | 2 | 2 | 5 | 6 | 2 | 8 | 2 | 3 |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | 33 | 5 | 6 | 4 | 1 | 1 | 6 | 5 | 7 | 5 | 13 | 5 | 3 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | 21 | 3 | 1 | 5 | 3 | 1 | 2 | 3 | 5 | 5 | 6 | 3 | 2 |
| [jlevy/squares](evidence/jlevy-squares.md) | 27 | 6 | 2 | 4 | 2 | 2 | 2 | 2 | 6 | 7 | 6 | 7 | 3 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | 28 | 3 | 2 | 3 | 5 | 2 | 3 | 3 | 8 | 8 | 9 | 4 | 4 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | 23 | 3 | 1 | 3 | 6 | 2 | 5 | 3 | 4 | 2 | 6 | 5 | 1 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | 24 | 2 | 2 | 3 | 3 | 2 | 4 | 6 | 4 | 4 | 6 | 4 | 2 |
| [lraulin/planner](evidence/lraulin-planner.md) | 26 | 4 | 3 | 2 | 7 | 1 | 5 | 3 | 4 | 2 | 8 | 2 | 2 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | 25 | 9 | 5 | 5 | 4 | 1 | 2 | 3 | 2 | 4 | 5 | 1 | 2 |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | 25 | 6 | 5 | 3 | 4 | 3 | 5 | 5 | 3 | 2 | 6 | 3 | 1 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | 20 | 6 | 5 | 2 | 2 | 2 | 2 | 5 | 2 | 4 | 4 | 3 | 1 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | 29 | 10 | 4 | 5 | 2 | 2 | 5 | 3 | 3 | 7 | 7 | 5 | 3 |
| [rue-language/rue](evidence/rue-language-rue.md) | 30 | 5 | 4 | 5 | 2 | . | 3 | 6 | 7 | 5 | 9 | 3 | 4 |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | 26 | 6 | 3 | 2 | 1 | . | 4 | 5 | 3 | 4 | 7 | 3 | 1 |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | 29 | 7 | 4 | 3 | 5 | 2 | 7 | 3 | 5 | 5 | 10 | 6 | 1 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | 33 | 8 | 5 | 5 | 3 | 3 | 3 | 7 | 9 | 4 | 10 | 3 | 1 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | 22 | 4 | 3 | 1 | 4 | 3 | 3 | 3 | 3 | 5 | 5 | 3 | 2 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | 21 | 4 | 3 | 4 | 1 | . | 3 | 2 | 3 | 3 | 6 | 3 | 2 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | 22 | 4 | 2 | 2 | 1 | . | 3 | 9 | 4 | 3 | 5 | 4 | 3 |
| [smsharma/clax](evidence/smsharma-clax.md) | 30 | 6 | 5 | 4 | 2 | 3 | 3 | 4 | 2 | 7 | 10 | 5 | 1 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | 29 | 6 | 3 | 5 | 4 | 4 | 4 | 5 | 5 | 4 | 8 | 3 | 3 |
| [storytold/artcraft](evidence/storytold-artcraft.md) | 24 | 4 | 3 | 2 | 5 | 4 | 2 | 4 | 3 | 4 | 7 | 4 | 1 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | 24 | 5 | 4 | 3 | 2 | 3 | 4 | 5 | 2 | 4 | 8 | 3 | . |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | 37 | 9 | 3 | 5 | 4 | 5 | 5 | 5 | 4 | 8 | 13 | 5 | 1 |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | 24 | 3 | 2 | 2 | 3 | 1 | 4 | 2 | 5 | 2 | 8 | 2 | 3 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | 23 | 4 | 3 | 2 | 5 | . | 4 | 3 | 6 | 4 | 5 | 1 | 4 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | 25 | 5 | 3 | 2 | 2 | 2 | 4 | 3 | 4 | 4 | 6 | 1 | 2 |
| [storytold/craft-pr-review-tool](evidence/storytold-craft-pr-review-tool.md) | 6 | 1 | . | . | 3 | . | 2 | . | 2 | . | 2 | . | 1 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | 17 | 6 | 1 | 3 | 2 | 1 | 2 | 1 | 2 | 1 | 6 | 2 | . |
| [storytold/craft-skills](evidence/storytold-craft-skills.md) | 6 | . | . | . | 3 | . | 1 | . | 1 | 1 | 3 | . | 1 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | 15 | 2 | 1 | 2 | 2 | 3 | 2 | . | 4 | 3 | 5 | 3 | . |
| [storytold/crafthub](evidence/storytold-crafthub.md) | 4 | . | . | 1 | 3 | . | 1 | 1 | 1 | . | . | . | 1 |
| [storytold/.github](evidence/storytold-dotgithub.md) | 4 | . | . | 1 | . | . | . | . | 1 | . | 2 | . | 1 |
| [storytold (organisation survey)](evidence/storytold-org-survey.md) | 27 | 5 | 1 | 4 | 5 | 2 | 4 | 3 | 5 | 5 | 5 | 3 | 1 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | 23 | 6 | 3 | 5 | 2 | 3 | 2 | 6 | 3 | 5 | 6 | 3 | . |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | 25 | 9 | 3 | 2 | 3 | 1 | 3 | 6 | 2 | 7 | 5 | 3 | 2 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | 26 | 7 | 2 | 3 | 2 | 3 | 4 | 3 | 7 | 5 | 6 | 4 | 1 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | 25 | 5 | 4 | 3 | 3 | 2 | 2 | 5 | 3 | 7 | 6 | 5 | 2 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | 23 | 5 | 2 | 3 | 2 | 2 | 4 | 3 | 4 | 5 | 9 | 5 | . |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | 28 | 5 | 2 | 3 | 5 | 3 | 6 | 4 | 8 | 6 | 9 | 2 | 2 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | 25 | 9 | 5 | 5 | 1 | 2 | 3 | 4 | 5 | 2 | 8 | 4 | 2 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | 27 | 4 | 4 | 3 | 3 | 1 | 3 | 5 | 3 | 5 | 10 | 3 | 3 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | 33 | 4 | 1 | 4 | 7 | 1 | 6 | 4 | 3 | 8 | 7 | 7 | 1 |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | 28 | 8 | 3 | 4 | 3 | 3 | 4 | 7 | 5 | 4 | 9 | 6 | 3 |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | 28 | 5 | 4 | 5 | 3 | 2 | 5 | 3 | 6 | 4 | 8 | 4 | 3 |
| [Agent OS](evidence/methods/agent-os.md) | 14 | 3 | . | 1 | 4 | 2 | 3 | 3 | . | 2 | 3 | 2 | . |
| [The AGENTS.md convention](evidence/methods/agents-md.md) | 13 | . | 1 | . | 6 | 2 | 1 | . | 3 | . | 5 | . | 2 |
| [AI dev tasks](evidence/methods/ai-dev-tasks.md) | 10 | 1 | 1 | 2 | . | 1 | . | 2 | . | 3 | 4 | . | . |
| [Backlog.md](evidence/methods/backlog-md.md) | 15 | 3 | . | 2 | 2 | . | 4 | 3 | 1 | 3 | 4 | 3 | 1 |
| [Backpass (kunchenguid/backpass)](evidence/methods/backpass.md) | 12 | . | 2 | . | 8 | 1 | 2 | 1 | 1 | . | 2 | 2 | 2 |
| [Beads](evidence/methods/beads.md) | 19 | 5 | . | 4 | 4 | . | 2 | 2 | 2 | 5 | 3 | 4 | 2 |
| [BMAD Method](evidence/methods/bmad-method.md) | 18 | 2 | 2 | 1 | 3 | 1 | 2 | 5 | 2 | 4 | 3 | 1 | 2 |
| [CCPM (Claude Code PM)](evidence/methods/ccpm.md) | 14 | 5 | 1 | 2 | 1 | 1 | 2 | 1 | 1 | 3 | 1 | 3 | 1 |
| [Compound engineering](evidence/methods/compound-engineering.md) | 18 | 2 | 4 | 2 | 3 | . | 4 | 3 | 2 | 1 | 3 | 2 | 5 |
| [Conductor (Gemini CLI extension)](evidence/methods/conductor.md) | 17 | 5 | 3 | 1 | 1 | . | 3 | 3 | 2 | 1 | 5 | 1 | 2 |
| [Decision records (ADR tools and templates)](evidence/methods/decision-records.md) | 12 | 1 | . | . | . | 1 | 7 | 1 | 2 | 1 | 1 | 1 | 4 |
| [GSD (Get Shit Done)](evidence/methods/gsd.md) | 18 | 6 | 2 | 1 | 2 | 1 | 2 | 5 | 2 | 4 | 2 | 3 | 2 |
| [Kiro-style specs](evidence/methods/kiro-specs.md) | 16 | 2 | 3 | 2 | 1 | 3 | 2 | 5 | 3 | 4 | 5 | 1 | . |
| [Memory bank (Cline and descendants)](evidence/methods/memory-bank.md) | 12 | 4 | . | 1 | 2 | . | 2 | 2 | 2 | 4 | 1 | 3 | 1 |
| [OpenSpec](evidence/methods/openspec.md) | 14 | 3 | 1 | 1 | 2 | . | . | 3 | 4 | 4 | 3 | 3 | 4 |
| [The Ralph loop](evidence/methods/ralph-loop.md) | 20 | 6 | 2 | 3 | 2 | . | 2 | 4 | 2 | 3 | 5 | 2 | 3 |
| [Research, plan, implement (HumanLayer)](evidence/methods/research-plan-implement.md) | 15 | 3 | 2 | 1 | . | 1 | 2 | 3 | 2 | 6 | 5 | 1 | 1 |
| [Spec Kit](evidence/methods/spec-kit.md) | 16 | 4 | 1 | 1 | 3 | 1 | 5 | 3 | 3 | 3 | 6 | 1 | 2 |
| [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | 13 | 1 | 1 | . | 1 | 1 | 3 | 3 | 2 | 3 | 2 | . | 2 |
| [Superpowers](evidence/methods/superpowers.md) | 16 | 1 | 3 | 1 | 1 | 2 | 4 | 4 | . | 3 | 7 | 2 | 1 |
| [Taskmaster (claude-task-master)](evidence/methods/taskmaster.md) | 13 | 2 | . | 2 | 3 | . | 1 | 2 | 1 | 5 | 2 | 2 | 1 |
| [tasks-axi](evidence/methods/tasks-axi.md) | 15 | 3 | . | 3 | 1 | . | 2 | . | 3 | 3 | 2 | 4 | 2 |
| [Vision (kunchenguid/vision)](evidence/methods/vision.md) | 11 | . | . | . | 1 | 1 | 4 | 6 | 1 | . | 3 | . | 4 |

## Practices by problem

### P1. I cannot tell what is done or where the project stands

Hand-written status pages and plan checkboxes are the rows most often marked dropped or stale: in 2389-research/orrery, 27 plan files hold 854 unticked boxes and not one ticked box.[^2] Status written by the event that makes it true, or generated from records, held better, but only for what its source covers; rue-language/rue's old generator "could only ever report 100%", and did, while three normative rules were uncovered.[^3] Periodic audits and fixed lists with a verdict per item are kept in most rows where they appear, but they run as occasional campaigns. Chapter [02](guide/02-cannot-tell-what-is-done.md) tells these cases.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Hand-written page | `future_work.md` DONE/REMAINING; design.md "Current State" | dropped | 58498de; acf651f |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Plan checkboxes | superpowers plans, 0/854 ticked | dropped (never used) | `docs/superpowers/plans/*.md` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Done-record | model-drafted HISTORY.md from git log; measured badge | kept (drifted at v0.86.2; badge data stopped at v0.86.0) | `scripts/update-history.py`; HISTORY.md@5dc9490 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Event changes status | `status:done` when all sub-issues close | changed (unused since Oct) | `pr-review.yml`; `fab481b` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Plan checkboxes | Spec Kit `tasks.md` and spec Status | dropped (meaningless after merge) | `specs/*/spec.md` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Tracker | Beads as "Single source of truth" | changed (barely updated since Nov) | `AGENTS.md` line 1089 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Levels of done + evidence | close reasons cite evidence; SHA-bound receipts | kept | plan lines 196-198, 1736-1737 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Periodic audit / fixed list | reality-check vision crosswalk | dropped after 2026-09-28 | `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1284-1323 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Generated view | proof-status JSON with 30-day freshness rule | dropped (stale by its own rule) | `artifacts/proof_status_snapshot_v1.json` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Periodic audit / fixed list | 43-goal vision checklist rescored with fresh evidence | kept (last 2026-11-25) | `REALITY_CHECK...` lines 66-115, 3141-3189 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Generated view / fixed list | TOML parity and done contracts | changed (stale) | `docs/contracts/parity_score_contract.toml`; `3e5550b22` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Outside reference | stock-SQLite oracle keepers | kept | STATE doc |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Fixed list | FEATURE_PARITY.md feature × status × evidence | dropped (frozen since 02-09) | `213eac77`..`693f2c92` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Periodic audit | reality checks every 2–4 weeks | kept | BRIDGE_PLAN@5ba7865e:27-99 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Hand-written page | `docs/FEATURE_STATUS.md` | dropped after 1 day | `4ccd30829`, `778e24ba6` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Levels of done + evidence | goals closed with evidence strings; `goals-list --status drift` | kept (evidence unverified) | `checkpoint_parsers.py` lines 2236-2239 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Tracker / board | metadata.json, tracks.md, doneness ledger | changed (sources diverge) | conductor/README.md:27-28; doneness-ledger.md@7122f1e |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Levels of done | `implemented_pending_inapp_verify` etc. | changed (22 values) | tracks.md:19-27 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Periodic audit | three auditors un-tick over-claims | kept (episodic) | doneness-ledger.md@7122f1e:12 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Fixed list | super-goal checklist + 12-question gate | dropped (frozen 2026-10-19) | `e0a433202`; `completion-gate-reconciliation.md` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Periodic audit | independent audit of claimed-done rows | kept (recurring) | `AUDIT-REPORT.md` at `0de97e77d` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Levels of done | MASTER-LIST status vocabulary | changed (stalled after Nov 9) | `tasks/MASTER-LIST.md`; `f98d28dc7` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Levels of done / forcing step | WP status row updated in the lot's PR | kept (gaps) | `c446659` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Tracking issues | #217, #133; resume issue #384 | kept | https://github.com/HadrienT/quant-modeling/issues/217 |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Hand-written page | roadmap "Fait / Reste" table | dropped in place | `a197f9e`, `ad72442` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Tracker + evidence | `sprint-status.yaml` with dated evidence comments | changed (v7 tickets; v6 still edited) | `6006f014`; `migration-v6-v7.md`@9fd66c6a |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Fixed list | PRD gate table; epics `covers` | kept | PRD §11.4; `b49fb8e3` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Tracker + DoD | task files, board, DoD, Final Summary | kept | `bae504f9`; `180ed547` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Dashboard | README board snapshot per release | dropped 2026-02-16 | `f09b0d17`, `0dde9e83` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Hand-written page | PLAN-1.0 "Where it stands" | changed (stale since 2026-11-09) | `7b6431f0`, `ea14131b` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Done-record | `[Unreleased]` per change with size ceiling | kept | `test/ci/changelogSize.test.ts` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Tracker / dashboard | live board (DB) with GitHub mirror issues | kept | #1341, #3690 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Event changes status | landing evidence, trailers, post-merge evidence gate | kept | `f98115ec8` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Shrink-only baseline | lifecycle census 854 → 0 | kept (line-count variant decayed) | `scripts/lib/lifecycle-column-census-baseline.json` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Hand-written page | ROADMAP.md, plans `status: active` | dropped (stale since July) | ROADMAP.md |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Refuse status in plans | plans and designs frozen at merge by policy | kept | plans/README.md:3-5 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Hand-written page | AI status page, rows updated by agent PRs | changed (moved out 2026-10-16) | `183213359` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Dashboard | `spec-status` skill with stale-spec detection | dropped 2026-08-18 | `f90d5ad03^:.claude/skills/spec-status/SKILL.md` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Tracker | `backlog.md` mutated only by tasks-axi | changed (sparse) | `backlog.md@f742a1d` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Periodic audit | full-product scout audit with verdicts | dropped after one run | `docs/research/2026-08-20-scout-full-audit.md` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Fixed list | finite readiness matrix; milestone Live Status | kept | `bootstrap-readiness.md` lines 266-307; `830fd718f` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Generated check | `Packet:` line checked by script | kept | `scripts/v2_plan_status.py` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Hand-written page | roadmap file with Shipped/Parked rows | changed (moved to private tracker) | `de0c9946:docs/roadmap-idea-1.md`; PR #574 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Generated view / entry point | `yad status --brief`, `yad next`, "read, never written" | kept (product) | `docs/CLI.md` line 81 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Outside reference | pass rates; projects × arch matrix | changed (README block removed; matrix frozen) | `99c9052f`; `ideas/new_projects_myasm.txt`@6f1b99ac |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Tracker (locks) | `current_tasks/` lock files | dropped (13 frozen) | `64e99bd8` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Generated view | plan status legend, delivery ledger, doc-status gate | changed (advisory; bot PR unmerged) | `3bf56a2bd`; #1421 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Entry point | SessionStart "three numbers" | kept (false-positive rate fixed 2026-11-21) | `scripts/eng-metrics.mjs`; `ed2f008ef` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Tracker | GitHub issues; earlier ai-trackdown, Linear | changed (several switches) | e1b584a9a; 5c06f708b |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Shrink-only baseline | WWL baseline 3,433 → 3,154 | changed (gate in use; draining stopped 2026-06-15) | b409c4237 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Entry point | `docs/next-session.md` START HERE | kept (stale at HEAD) | `98204e9`; `a48b693` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Levels of done | batch board with sandbox vs live verify | dropped | `docs/m6-batch-tracker.md` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Periodic audit | staleness sweeps | changed (not run after July; the November session ran none) | `cb19c27`, `1c1821a`, `3040f76` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Outside reference | fidelity gate AT BAR / DEBT / UNMEASURED | dropped (frozen with the campaign) | `fidelity_bar_gate.py` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Shrink-only baseline | CONTRACT_TODO 81 → 3 | kept (local only) | `tests/test_physics_contracts.py` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Generated view | `project_status.md` template maturity | kept (irregular; half hand-declared) | `0a2ff6b2a4` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Generated view | feature map with parity report | changed (blocking 1 day, now report) | #7132, #7246 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Shrink-only baseline | ratchet baselines as debt counts | kept | `abb953e75` (#4746) |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Entry point | RESUME STATE block in PENDING.md | kept | `30f3c34`; `CLAUDE.md` L19 |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Levels of done | live / merged / draft / untested; "Verify live, never recite" | kept | `CLAUDE.md` L21, L31 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Event changes status | requirement rows ticked by CI on merge | kept | `exponential-requirements.yml`; ADR-0039 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Dashboard | product as tracker; derived roadmap | kept | ADR-0035 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Tracker | Beads JSONL in git with `bd sync` | dropped | `f4050946f`, `7993ed65c` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Generated view | test-pinned divergence ledger | kept | `engdocs/design/http-divergence-ledger.md` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Event changes status | `bd doctor` orphan check via item IDs in commits | kept | `240a4e2db` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Dashboard | `gt feed`, `gt dashboard`, `bv --robot-triage` | kept (off-repo) | README@94cc8228 lines 503-612 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Hand-written page | convoy spec with DONE stories naming tests; roadmap | dropped (frozen, stale) | docs/design/convoy/spec.md; roadmap.md@94cc8228 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Tracker + evidence | Backlog.md tasks with AC and final summary | kept | TASK-50; `3a056ceb` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Generated view | requirement traceability tables | kept | `f2ac2df3`; `cfb35c54` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Hand-written page | agent-maintained IMPLEMENTATION_STATUS / fix_plan | dropped (deleted at release) | `PROMPT.md`@f4351e4 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Generated view | string-count completion % and badge | dropped (dormant) | `scripts/ci/simple_metrics.zig`@ecda33d |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Outside reference | timestamped parity reports | kept (reports at HEAD) | `test_suite/results/`@ecda33d |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Refuse status in plans | "Status: historical record" lines | kept | 59b07a0936 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Tracker | `pipeline-round:` markers and burn-down line | kept | `.claude/skills/pipeline-round/shared.md` lines 30-32 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Dashboard | health dashboard + MCP `health_status` | kept | `design/ci/health-dashboard.md` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Generated view | registry machine-read by gate; README metrics generated | kept | `check_identifier_naming.py`; `codebase_map_sync.yml` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Periodic audit | plan completeness audit with re-reads | kept | `docs/planning/UNFINISHED_SMP_WORK.md` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Fixed list + levels | journey ledgers, CERTIFIED…OPEN vocabulary, score markers checked | changed (ASP.NET historical; mobile in use) | `check-doc-scores.mjs`; `MOBILE_JOURNEY_LEDGER.md` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Fixed list | single weighted completion score | dropped 2026-10-25 | `aspnet-backend/docs/ROADMAP.md` line 56 |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Done-record | changelog required per change | kept | AGENTS.md lines 126–132 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Tracker | Beads export committed "for visibility" | kept | `CONTRIBUTING.md@ed05c73` line 172 |
| [jlevy/squares](evidence/jlevy-squares.md) | Generated view | status views generated and checked (15 checks) | kept (stale in meaning) | `check_synopsis.py`; SYNOPSIS.md@06756c7 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Refuse status in plans | plans and checkboxes never status | kept | docs/README.md lines 99–100 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Tracking issues | roadmap issues with linked-PRs blocks | kept | #534, #1215, #2553 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Hand-written page | CLAUDE.md Implementation Status | dropped 2026-09-08 | af9c7a1c; 377d8dd7 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Generated view / entry point | `/bearings` from deterministic snapshot; freshness gate | kept | `.agents/skills/bearings/SKILL.md` @b9f97fa5; `bin/fm-ask-freshness.sh` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Tracker | machine-readable triage markers in comments | kept (vocabulary sprawled) | 3,652 marker comments |
| [lraulin/planner](evidence/lraulin-planner.md) | Plan checkboxes + forcing step | spec status line and boxes; roadmap ✅ ledger at freeze | kept | `agent-os/specs/README.md`:45-48 @9f29b44c; `5bc3d713` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Dashboard / event changes status | product graph with `done/total`; archive closes linked issue | kept until archive | `cf7dbff5`, #813 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Hand-written page | ROADMAP milestone checklist | dropped after 1 day | `b3ad721a`, `0936b409` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Plan checkboxes | `tasks/todo.md` and plan boxes | kept (unreliable) | `2f65142ab` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Levels of done + evidence | remediation proof log with commit per unit | dropped after 2 days | `tasks/action-plan-progress.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Shrink-only baseline | guard baselines that may only fall | kept | `tests/guards/*.baseline.json` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Outside reference | test262 pass list with regression exit; later oracles | kept | `test262-pass.txt`; AGENTS.md:94 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Hand-written page | pass rate and phase % in PLAN.md/README | dropped (#89, #572) | `657981cd`; PR #572 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Tracking issues | epics with sub-issues as live state | kept (boxes unmaintained) | https://github.com/pmatos/jsse/issues/1214 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Event changes status / generated view | epic lanes: status from git, `status.md` regenerated | kept (new, 3 epics) | `scripts/epic-lanes.py` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Plan status | `status:` front matter; close in same PR | changed (rule added 2026-12-07) | `8d364377`; `5f8e5c07` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Periodic audit | in-progress strand audit | dropped (one-off; recurred) | `520c4ff0` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Shrink-only baseline | xfail and divergence registries | kept | `crates/pampa/tests/lua-conformance/` |
| [rue-language/rue](evidence/rue-language-rue.md) | Generated view | derived Field Report from gate JSON | kept | `6c8e2c24e`; `scripts/generate-site-status.py` |
| [rue-language/rue](evidence/rue-language-rue.md) | Outside reference / baseline | spec coverage gate; preview xfails | kept | `cbadacffb`; ADR-0005 |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Hand-written page | `docs/STATUS.md`, inventory | dropped after 2026-05-25 | `3b0dc837a` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Levels of done + evidence | same-session evidence; "Never report from the plan" | kept | `CLAUDE.md:21,29`; `f0b073eb` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Periodic audit / fixed list | release readiness matrix re-derived by an agent | kept (snapshot) | `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Hand-written page | Bible §6.1 status table | dropped after one epic | issue-319 Bible |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Levels of done | closing comment "Validated / Not validated live / Reopen if" | kept | #5281 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Tracker | GitHub Project status as hard gates | kept | `core/*.md`; `d61472797f` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Hand-written page | per-issue process logs with status | kept (stale) | `thoughts/shared/processes` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Levels of done + evidence | per-requirement Status and Evidence class | kept (manual) | spec/CONV-conventions.md@9ec118beb lines 937-950 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Shrink-only baseline | disabled planned tests naming the step | kept | MemPlanned.java@9ec118beb lines 20-29 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Tracker | Taskmaster triplet as sole authority | changed (no touches after May 2026; statuses inconsistent; files not deleted) | `.taskmaster/tasks/*.json@704880b` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Levels of done | acceptance `Refs:` to tests validated at close | kept (not re-validated) | `scripts/sc/_acceptance_steps.py:137` |
| [smsharma/clax](evidence/smsharma-clax.md) | Hand-written page | CHANGELOG `## Status:` headline and dated measured entries | kept (top entry current) | CHANGELOG.md line 3 |
| [smsharma/clax](evidence/smsharma-clax.md) | Plan checkboxes | checklists in log; superpowers plans | dropped (frozen Mar 14) | CHANGELOG.md lines 3464-3487, 4150-4165 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Tracker / levels | event-log lanes → status.json; acceptance matrix with `verified_by` | kept (spec status columns stale) | `kitty-specs/*/status.json`; `acceptance-matrix.json` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Periodic audit | two-day architecture recovery assessment | dropped (one-off; closed by design) | `docs/reports/architecture-recovery-assessment/2026-11-28/20-closure.md` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Hand-written page | status inside nested AGENTS.md | kept (stale) | pagescene `AGENTS.md@435fd57` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Shrink-only baseline | `unbuiltSeam` registry named by health check | dropped when built | `f8f76a96d` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Fixed list | owner issues with `## Done when` (test + production metric) | kept | #1682, #1710, #1718 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Levels of done | STATUS.md "Verified by"; "Live checks owed" | kept (decaying) | `docs/STATUS.md`; `docs/ROADMAP.md` 1042–1047 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Generated view | `cargo xtask pending` lists unticked lines | kept | `xtask/src/main.rs` lines 403–445 |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Generated view (checked data) | status JSON that code requires to equal expected values | kept | `scripts/nightly_unix.py:57-73` |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Per-item files | fragments and per-row gap files with joiner check | decided-not-adopted (no app had adopted it by 2026-12-09) | RFC-0017; RFC-0044; #100 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Generated view | `headless:` column filled only from engine registry | kept | RFC-0052 L91-92 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Tracking issues | #778, #4859 rewritten in place | kept | #778, #4859 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Hand-written page | design-doc §9.3/§9.9 status tables | dropped in practice (stale since ~11-17) | `docs/craft-framework.md` |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Dashboard | cross-repo status with Freshness pill; PR truth table | changed (idle since 2026-11-15) | `5780653`; `crates/pr-core/src/assess.rs` |
| [storytold org (first-wave apps)](evidence/storytold-org-survey.md) | Hand-written page | ROADMAP stage, measured/estimated numbers, agent-hours | kept (stamps stale) | filmcraft `3ad5a593`; gridcraft ROADMAP.md@4d18aaad |
| [storytold org (8 apps)](evidence/storytold-org-survey.md) | Generated view | `cargo xtask parity` in 8 apps; `--check` in CI in gridcraft, not in wordcraft | kept | gridcraft `xtask/src/parity.rs`; main.rs line 27 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Generated view | scorecard from TOML checklists, `--check` in lint gate | changed (rows rarely flipped since Oct) | `0f955e6c82`; `xtask/src/scorecard.rs` |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Hand-written page | progress docs with status lines | dropped in practice (Nov) | PR #2696 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Periodic audit | rescore PR, lower reading wins | kept (occasional) | https://github.com/storytold/vectorcraft/pull/10199 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Fixed list | alpha gate of six workflows | kept (table corrupted) | `docs/roadmap.md` "Alpha gate" |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Hand-written page / forcing step | every PR updates progress docs | dropped 2026-11-20 | `49171f117` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Tracking issues / entry point | "Current focus" + epic #7671 | kept | #7671 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | None | implicit five-pages completeness bar | — | https://github.com/storytold/craft-wiki/pull/1 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Outside reference | conformance pass counts everywhere | changed (demoted to informational) | `conformance-snapshot.json`; `refs/pull/17847/head:docs/plan/ROADMAP.md` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Refuse status in plans | roadmap with status kept out | kept | `8491a57d99`, `97689e3edc` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Tracking issues | CI-red sentinel issue every 15 min | kept | https://github.com/tsz-org/tsz/issues/17638 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Hand-written page | STATUS.md; Spec Kit COMPLETION.md | dropped | `dbaafd80b`; `specs/007-plugin-host/COMPLETION.md` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Done-record | release notes required before tag | kept | `guard-release-notes.sh` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Hand-written page | per-workstream plans with append-only Progress | kept (288 of 334 paths in history written once; 317 md files at HEAD) | `project/2026-09-13-ci-efficiency-roadmap.md` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Outside reference | expectations per case; coverage badge; N -> M in commits | kept | conformance/README.md@ae8017e6 line 69; `b7aaab49` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Hand-written page | card tracker DONE/PARTIAL/MISSING | dropped 2026-10-08 | `b5193684`; `47da3f6c` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Per-item files / forcing step | `Status: done · [#N]` per component, roll-ups | changed (roll-ups ended with tiers) | PROCESS.md l.168-170; `88260e35` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Levels of done | "Done means through every step"; Known gaps | kept | README l.54; PROCESS.md l.106-108 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Levels of done + evidence | STANDARDS.md status with validated evidence path | kept | `standards_check.py` l.45–57 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Entry point | HANDOFF START HERE; `just waiting` sweep | kept | `0a0e7bc` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Generated view / levels | certified % and remaining docket; strict DONE | changed (certification dormant) | docs/REQUIREMENT_CONTROL_PLANE.md; `a232e2db0` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Hand-written page | master TODO "Where the pass stands" | kept (10,138 lines; paragraph stale) | `4abd63a54` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Hand-written page (verified receipt) | version-state receipt in CLAUDE.md | kept | CLAUDE.md:3; `509172ffa`, `15c22ae1e` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Shrink-only baseline | regression label count 138 → 0 | dropped after cutover | #663; `4f497efb9` |
| Method: [Agent OS](evidence/methods/agent-os.md) | Plan checkboxes / refuse | v1/v2 checkbox roadmap and tasks; v3 none | changed (removed in v3) | `instructions/execute-tasks.md@5c48261`; `CHANGELOG.md@e892e61` line 22 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Plan checkboxes | agent ticks after each sub-task | kept (fragile) | generate-tasks.md@efbffaa l.43-50 |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Tracker + evidence | task files, AC ticked with evidence, board | kept | task-finalization.md@b52fc8b4 |
| Method: [Beads](evidence/methods/beads.md) | Tracker | `bd ready`; JSONL in git | changed (JSONL removed v0.56.0) | README @ v0.9.1; CHANGELOG l.12500 |
| Method: [BMAD](evidence/methods/bmad-method.md) | Tracker | story Status → `sprint-status.yaml` → `tickets.py` | changed (v4 → v6 → v7) | sprint-status-template.yaml@v6.0.0 |
| Method: [CCPM](evidence/methods/ccpm.md) | Tracker / dashboard | GitHub sub-issue sync; `status.sh` | kept (scripts fixed 2026-11-04) | sync.md@0bcfabb; #1027 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Refuse status in plans | "Progress is derived, not stored" | kept | PR #666; PR #921 |
| Method: [Conductor](evidence/methods/conductor.md) | Plan checkboxes / tracker | tracks.md `[ ]/[~]/[x]`, task SHAs, metadata.json | kept (metadata.json mostly not updated: 47 of 57 still "new") | new-track/SKILL.md:154, 158-162 |
| Method: [GSD](evidence/methods/gsd.md) | Hand-written page → generated | STATE.md; progress derived from files on disk | changed 2026-08-02 | `137f3fbb9`; ADR-1817 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Plan checkboxes | tasks.md, `spec.json.phase` | kept (phase unreliable) | https://github.com/gotalab/cc-sdd/issues/162 |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Hand-written page | `progress.md`, `activeContext.md` | kept (stale in adopters) | cline_docs @1d37328 lines 53-88 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Plan checkboxes / dashboard | tasks.md ticks; `openspec view` | kept | #374; #2335 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Plan as shared state / audit | `fix_plan`/`prd.json` passes; gap analysis | kept during campaigns | README.md@88d488a l.233; magpie `fdb56da8` |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Plan checkboxes / tracker | phase checklists; Linear ticket state | kept (stale boxes) | `implement_plan.md` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Plan checkboxes | tasks.md; spec `**Status**` never written | changed (Progress Tracking removed) | `5042c765`; templates/spec-template.md:7 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Dashboard over checkboxes | dashboard parsed from `[ ]/[-]/[x]` | kept | `src/core/parser.ts` |
| Method: [Superpowers](evidence/methods/superpowers.md) | Plan checkboxes | boxes "for tracking", never ticked | proposed fix unmerged | #1075; PR #2395 |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Tracker | JSON statuses, `list` with percentages | kept (lagging in 5 of 10 adopters) | types/index.ts l.131-166 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Tracker / entry point | In flight / Queued / Done; SessionStart dashboard | kept | README.md@9401ff8 lines 208-209; #88 |
| Method: [Vision](evidence/methods/vision.md), [AGENTS.md convention](evidence/methods/agents-md.md), [Backpass](evidence/methods/backpass.md) | None | P1 not addressed (Vision bans roadmaps) | proposed (AGENTS.md TASKS.md proposal open, not taken up) | https://github.com/agentsmd/agents.md/issues/166 |

### P2. I fixed this already, and it is back

The widest families are a test per fix shown to fail without it, a recurring class turned into a mechanical check or ratchet, outside references, and fixing the class at one place. Nets fail in their own ways: in jlevy/squares the gate caught none of the 109 soundness defects in the defect log, and review caught 83.[^4] Prose lessons rarely prevented a repeat; compound engineering's own maintainers wrote that "a note that has to be looked up did not stop the repeat".[^5] No repository measured whether a practice lowered recurrence. Chapter [07](guide/07-a-fix-keeps-coming-back.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Keep the reason; guard copies | Invariants with reasons, "don't fix it back" notes, mirror test on the shared schema surface | kept; the simmer guards sit in the worker suite, which CI does not run (the mirror test runs in orchestrator CI) | CLAUDE.md lines 240–272; `orchestrator/tests/test_schema_mirror.py` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Keep the net running | pytest CI, auto-lint after edits, PyPI installability check | CI kept (advisory); PyPI check dropped (disabled manually) | `check_pypi_version.yml`; HISTORY v0.36.0 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Test per fix; keep the net running | Unit tests per change; E2E evidence | tests kept; E2E dropped 2026-11-12 | `664feb4` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Test per fix; root cause | Escaped-defect protocol: old-red/new-green receipt, sibling census, why the suite missed it | kept | `AGENTS.md` lines 416-455; `6b24c8f30` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Fix the class; prove it can fail; ratchets | Choke points over patches, planted mutants, bundle-size baseline | kept; baseline re-recorded 3 times | https://github.com/Dicklesworthstone/beads_viewer/issues/204 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Outside references; test per fix; keep the reason | Stock-SQLite keepers RED/GREEN; REGRESSION items; negative-results ledger | kept; CI as gate dropped 2026-09-01 | `9b834c0f4`; bd-0p0sp; AGENTS.md lines 173-205 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Test per fix; reopen control | Issue-named tests, per-issue workflows, regression = P0 | kept; workflows never run (Actions disabled) | docs/SPEC-bug-intake-policy.md@5ba7865e §1.1; br-kp1in.27 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Outside references; mechanical check; keep the reason | Bash-as-oracle fuzzer, pre-push CI-parity hook, `.broccoli-accept` "Reverse if" | kept | `e0549c066`; `scripts/git-hooks/pre-push` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Escalation; lessons | Review-chain STOP-RULE; "Found and Fixed" anti-patterns | stop-rule used once; stock TDD dropped 2026-07-17 | accountability-log.md:637; `609db51` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Outside references; mechanical check | Parity oracles re-recorded on purpose; build-time allowlist | kept | `e3cc055b7`; PR #459 |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Outside references | Property tests, CPU-tape and PDE oracles, register-cap tests run locally | kept; one recurrence accepted and test narrowed | #475 (`3eba11c`) |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Mechanical check | Lessons as guardrail tests with retro IDs; CI moved out, no YAML-text tests | changed 2026-12-08 | `project-context.md`; `442e7ad4` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Test per fix; net on real artefact; lessons | Red-then-green rule; TUI tests on compiled binary; mistakes list | tests kept; mistakes list dropped 2026-09-24 | AGENTS.md line 125; BACK-396; `fd20f714` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Test per fix; keep the reason; escalation | Rules naming pinning test and issue; red-first; recall floors; #287 decide by surface | kept; #287 open | `.claude/rules/proxy-gateway.md`; `.claude/rules/testing.md` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Fix the class; escalation; lessons | "Fix the Invariant, Not the Repro"; second-quarantine smell; docs/solutions | kept; reliability freeze reversed in 6.7 h | AGENTS.md@eaa4917 l.207–218; `fa0d504d8`, `2908b0c4d` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Mechanical check; escalation | Gate per recurrence class; "Three failed fixes means the architecture is wrong" | kept; gates multiply | gcp-support-design.md:221; `.doc-claims.yaml` lines 3-7 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Fix the class; test per fix | Remove the structural cause (native addon); no fix without regression test | kept | `docs/vision-answers.md@f742a1d`; backlog.md@f742a1d |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Outside references; keep the reason | Bazel 9.2 oracle evidence; rejected-experiment ledger; DICE lock rule | kept; rule violated once after writing | `AGENTS.md` lines 107-109; `0a89a105f`; Plan 64 Finding B |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Outside references; guard copies | Golden real-project snapshot, "do not refresh to go green"; byte-identical drift test | kept | CONTRIBUTING.md lines 239–242; PR #763 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Outside references; root cause; keep the reason | Full external suites per fix; "Root cause:" in locks; disabled optimizations written up | ended with the run | `ideas/cleanup_i686_dead_peephole_passes.txt` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Escalation; root cause; mechanical check | Three-layer bug rule; fix-churn counter; direction check + trailer; root-cause contracts | kept; trailer use falling (Oct 922, Nov 560, Dec 1–9 45) | CLAUDE.md@af44312 l.19; `scripts/fix-churn.mjs` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Mechanical check | Hook backstops on top of instructions; enforcement at dispatch | kept; hooks themselves regress | PR #890; #922; #906 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Mechanical check; prove it can fail; lessons | Bug-class CI guards; mutate every guard; durable lessons → rules | kept; rules accrete | `tests/unit/schema/workerSql.test.js`; tests/CLAUDE.md line 6 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Prove it can fail; keep the reason; fix the class | Non-vacuity; RULE 3; retraction in the tool; retire the failing core | kept; core retired 2026-11-13 | CLAUDE.md HEAD lines 170–203; `e137cbf996` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Mechanical check; ratchets; guard copies | Checks instead of prose; frozen baselines that may not exceed counts; kept-in-step test | kept | `AGENTS.md` line 45; 1fda55a92; 9b931c5a4 |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Keep the reason; outside references | "each was a real bug once — do not undo"; payroll oracle from real payouts | kept; oracle missed the feed loader | `CLAUDE.md` L136–142; `scripts/payroll-engine.sept2026.test.ts` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Mechanical check | "Every incident leaves a check behind", cheapest-layer table; prod-wipe guards | kept; eval set not started | `dev-docs/AGENT_QUALITY.md` line 5; `1ef23e90` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Fix the class; escalation | Invariant + central chokepoint + guard matrix; revert ping-pong rule | kept; regression log abandoned | `engdocs/adr/0002-init-safety-invariants.md`; `PR_MAINTAINER_GUIDELINES.md` l.119-122 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Fix the class; test per fix | Single source of truth; "converge / one validated path"; tests named after items | kept until activity stopped | PR #1824; #4491 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Prove it can fail; root cause | Mutation gate; "tests for the checks no test caught"; external question to settle an oscillation | kept | `rust/Justfile` `mutants-gate`; TASK-504; TASK-461 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | (none) | No regression gate; parity suite by hand | absent | `.cirrus.yml`@ecda33d |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Prove it can fail; net running; ownership | Test-integrity check; flakes priority:critical; bisect; "the tell is a comment" | kept | `tools/check-test-integrity.mjs`; CLAUDE.md lines 298-299, 76 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Fix the class; prove it can fail | Sweep siblings; break the relation not the token | kept; doc gates dropped 2026-10-05 | CLAUDE.md @8afa66a53; `1c254f3b1` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Mechanical check; ratchets; reopen control | Regression Pattern Detection job; shrink-only baselines; Sentry ledger | kept; one shrink-only baseline raised 11 times on 2026-08-14/16 | `.github/workflows/ci.yml@7c62a34dc`; `.github/sentry-triage-ledger.json` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Test per fix; net running | Regression tests in close reasons; emulator CI; benchmark gate | kept | `6daf0ec8`; `test.yml` lines 42-88 |
| [jlevy/squares](evidence/jlevy-squares.md) | Lessons with counts | Defect log with `regression:` and `recurrence_of:`; checks named by defect | nearly dormant (last 2026-11-12) | `packing/defects.yaml`@06756c7; `devtools/check_regressions.py` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Mechanical check; fix the class | Rule → custom lint for flakes; consolidation roadmap | kept; roadmap done 2026-10-16 | ca0576e3; ef771457; #1002 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Root cause; test per fix | Diagnostic-reasoning skill; incidents as regression coverage | kept; upkeep-ratio finding rejected | `.agents/skills/diagnostic-reasoning/SKILL.md`; #4873 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Test per fix; ownership | Invariant → Owner → "Regressions:" named tests | kept; 4 phantom names | VISION.md line 82; skills |
| [lraulin/planner](evidence/lraulin-planner.md) | Mechanical check; root cause; keep the reason | Incident → standard + check script; `/fix-bug`; "Do not 'fix' with startOfDay" | kept; scripts manual only | `dates.md`:24-35; `.agents/skills/fix-bug/SKILL.md` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Fix the class; net on real artefact | Single event envelope + fidelity tests; post-merge live tests | kept; lint dropped from the PR gate (errors cleared 2026-05-17, back nine days later) | `e6ae69b9`; `worker-live-tests.yml`; `f00a6d2e` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Mechanical check; guard copies; net on real artefact | Class guard tests; counterpart check; real-Postgres CI | kept | `tests/guards/`; `.github/workflows/counterpart-check.yml` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Mechanical check; outside references; fix the class | GC stress gate and asserts; test262; one seam for N places | kept | ADR `2026-09-10-2014-gc-root-scope-guard.md`; PR #694 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Mechanical check; fix the class | Bug class → contract + AGENTS rule + lint; single source | kept; lint scope leaks | `9b6f89f3`; `e82e3180`; `4d4cfd7f` |
| [rue-language/rue](evidence/rue-language-rue.md) | Prove it can fail; fix the class | Planted miscompiles; executable xfails; one canonical path | kept | AGENTS.md:117, :63; `50d535fd9` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Test per fix; mechanical check | Issue-named smoke jobs; witness markers | kept; witness check not run by the stable release; HEAD manifests show 18/117 verified only because the last regen ran in an unbuilt worktree | `verification/README.md`; `b37939f3d` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Test per fix; mechanical check | Old-vs-fix repro; binding ADR needs CI gate; mutant-checked gates | kept; LLM ADR workflows dropped 2026-03-19 | `CLAUDE.md:123-139`; ADR-080; `a5a8af5d` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Prove it can fail; reopen control; fix the class | Mutation battery + recipe trailer; class sweeps; reopen rule | changed: narrowed 2026-10-18; nightlies dropped 2026-10-13 | 2b446169; #3734; #1431 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Lessons with counts | Incident `Occurrences`, Known Pitfalls, knowledge-first lookup | kept | `core/30-implement.md`; `knowledge-first.md` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Root cause; test per fix; lessons | Postmortem "Why tests missed it"; `fail_before.py`; lessons | kept; fail-before new | docs/DEVELOPMENT.md lines 422-427; #1550 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Escalation | Stop-loss signals for repeated failing families | kept; warned against adding more | `workflow.md` §5.1.4 |
| [smsharma/clax](evidence/smsharma-clax.md) | Test per fix; outside references | Red-first; guard fails if any call site reverted; CLASS oracle | kept; no CI | CLAUDE.md line 154; PR #24 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Test per fix; prove it can fail; guard copies | P0 repro markers; non-vacuous gates; changelog fragments + merge queue | kept; red-first commit changed 2026-12-08 | ADR 2026-07-17-1; ADR 2026-11-01-1 |
| [storytold (org; artcraft, autocraft, craft-anything, craft-common-actions, craft-contrib, craft-libs, photocraft, vectorcraft, wordcraft)](evidence/storytold-org-survey.md) | Test per fix; escalation; prove it can fail | Rule 29 test that fails without the fix; rule 31 no weakening; rule 36 stop after two fixes | kept (rules 29 and 36 SHOULD, rule 31 MUST) | filmcraft AGENTS.md@70dbfce2; AGENTS.md@18fba6c:60 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Reopen control; root cause | Close after deploy + 24 h; "came back" issues; root cause by file and line | kept | docs/pipeline.md; `src/eval/template.ts` line 49 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Mechanical check | Promote local lesson to shared standard + lint | kept | RFC-0102; craft-common-actions#485 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Ratchets; net running | Time-bounds ratchet; "Default branch is red" bot PRs | kept | `f41716aaf6`; PR #6718 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Fix the class | Third rate-limit fix moved scheduling into tested pure functions; a shared quota lease followed | kept | PR #10; PR #38 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Ratchets; outside references | Menu parity FLOOR, corpus floors, panic_hunt | kept; perf baseline stale | `crates/ui-egui/src/menus/parity.rs:97` |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Prove it can fail | test-lint rejects tests that cannot fail | kept; forward-port check proposed only | `xtask/src/test_lint.rs`; https://github.com/storytold/vectorcraft/issues/11375 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Reopen control; ratchets | Post-merge review files "still" follow-ups; catalog floor | follow-ups kept; floor abandoned in practice | #10244; catalog.rs l.697-703 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Ratchets; fix the class; ownership | Shrink-only ledgers to 0; adjacent cases; owner layer; anti-hardcoding rule and fixture-identity guard; rewrite | kept; rewrite proposed (PR #17847) | `scripts/ci/known-failures.txt`; `.claude/CLAUDE.md` 148-182; `bbbbfa9909` (anti-hardcoding, 2026-04-30); `1f317e570a` (owner layer, adjacent cases, 2026-05-13); `369e8158a3` (fixture-identity guard, 2026-04-22) |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Mechanical check; prove it can fail | 92 CI guards with incident refs; TDD + mutation; fixed-date cron | kept | `scripts/ci/`; `592d06710` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Lessons | `docs/solutions/` with symptoms and root cause | kept; CODEBASE_NOTES dropped | `docs/solutions/`; `e6f307c16` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Outside references; ratchets | Recorded traces, no tolerance; any outcome change fails CI | kept | `2897e82b` #235; `b7aaab49` #551 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Prove it can fail; outside references; fix the class | Breakage tool; real-window oracle; shared helper; ADR on copying bugs | kept | `tools/breakage/run.js`; ADR 0002; ADR 0005 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Mechanical check; test per fix | Incident-to-control audit; red-at-pre-fix tests | kept (new 2026-12-06) | bench/incident-controls.md; `1305d91` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Ratchets; lessons | 48 shrink-only baselines; order-dependence register | kept; baselines raised; CI not blocking | `config/*_baseline.json`; `abc22f136` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Mechanical check; outside references | b4push steps citing issues; A2 golden hashes with causal review | kept | `scripts/run-b4push.sh`; `docs/findings/*-a2-causal-review.md` |
| Method: [Superpowers](evidence/methods/superpowers.md) | Test per fix; root cause; escalation | TDD iron law; root-cause debugging; three failed fixes → question architecture | prescribed; adoption unknown | `systematic-debugging`; `skills/test-driven-development/SKILL.md` |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Lessons; mechanical check | `docs/solutions/`; since #1979 prefer test, lint or standard | changed 2026-11-02 | `skills/ce-compound/references/form.md`@ae7c28d |
| Method: [Backpass](evidence/methods/backpass.md) | Lessons | Gap in ≥ 2 sessions → instruction | prescribed; one adopter later moved to gates | serviceradar `4d9d5d84f` |
| Method: [BMAD](evidence/methods/bmad-method.md) | Root cause (review) | Fresh-context review; verification-gap reviewer; epic retro | prescribed; not measured | CHANGELOG L199 (#2535) |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Ownership; lessons | Route upstream-owned defects to owning spec; Implementation Notes | prescribed; no adopter evidence | `kiro-impl/SKILL.md` lines 258-260 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Keep the net running | Backpressure commands in AGENTS.md | prescribed; only as strong as tests | README l.465-472 |
| Method: [GSD](evidence/methods/gsd.md) | Lessons | Debug knowledge base; VERIFICATION truths | prescribed; adopter accumulated 194 HF plans | planning-artifacts.md l.63-66 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Lessons | Implementation log searched before work | mostly not used | PR #200 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Escalation | v1 "3 approaches then mark blocked" | prescribed (v1) | `execute-tasks.md@5c48261` lines 284-305 |
| Method: [Conductor](evidence/methods/conductor.md) | Addressing a fix | Revert by logical unit; Review Fixes phase | prescribed; no prevention | revert/SKILL.md |

### P3. Things I put off disappear, or pile up

Two opposite failures show. Lists written where the work happened vanish: lraulin/planner's 151 frozen plans with a Follow-ups section hold 447 follow-up bullets, of which at most 10 carry a done, shipped or superseded marker.[^6] One live tracker keeps items but piles them up, and long lists end in bulk action: gastownhall/gastown closed 372 items on 2026-02-27, 299 of them in one stale cleanup ("Clown Show #21") and 244 with one "Stale backlog" reason.[^7] A way back that something checks (a dated test, a typed hold, a grooming step) is far rarer than a place to write the item down. Chapter [03](guide/03-deferred-things-vanish.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Name the leftovers | "Deferred" paragraphs in PR bodies | kept | PR #123 |
| [2389-research/orrery](evidence/2389-research-orrery.md) | One live tracker | issues as parking lots for deferred work | kept | #107, #132, #87 |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Never delete | archive tags for abandoned code | kept | tags `firebase-archive-v1`, `exp/pre-decomposition-simmer` |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Name the leftovers | `future_work.md` DONE/REMAINING | dropped | `docs/active/future_work.md` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Prune or close in bulk | bot closes stale questions and fixed issues; `priority` exempts | kept | `scripts/issues.py`, `.github/workflows/issues.yml` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Bots file follow-ups | exhaustive triage of review follow-ups into stories | dropped | `caaef49`; `.antigravity/tasks/backlog-triage.md` at `c57feac^` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Bots file follow-ups | review JSON → `tech-debt` issues, never triaged | kept | `pr-review.yml` at `56c4765` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | One live tracker | Landing the Plane, NO_BEAD crosswalk | changed (barely updated since Nov) | AGENTS.md lines 1436-1448 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Sweep for orphans | reality checks with NO_BEAD; deliberately open final item | kept | `bv-oonu.11`; `.beads/issues.jsonl`@HEAD |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Owner queue | Rule 1 maintainer-approval table | kept | `AGENTS.md` lines 41-47; plan lines 155-165 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Sweep for orphans | salvage campaign over ledger and stranded worktrees | kept | bd-avl3l, label `salvage` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | One live tracker | `deferred` status; "record it in a bead"; everything on main | kept | AGENTS.md line 84; `61085eb83` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Sweep for orphans | reality check → NO_BEAD gap items | kept | BRIDGE_PLAN:27-99 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Owner queue | DECISION items, RULE 1 approval items | kept (pending) | `br-il53l.1`; `br-kp1in.27` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Way back (date, test) | `review_by`, `remove_in`, `horizon`, test fails on date | kept | `acknowledged-stale.json`; `fb790687e`; `docs/ROADMAP.yaml` lines 13-17 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Never delete | "an item is never deleted, only resolved" | kept | `docs/ROADMAP.yaml` line 19 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | One live tracker | no markdown TODOs; goals in local DB | kept | `983a2898a` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | One live tracker | beads tracker | dropped | `5fd54dd3e` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Way back | ledger classes with Acceptance and triggers | changed (decaying) | conductor/doneness-ledger.md; `97663e4` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Keep deferrals out | "NO deferrals allowed"; critic overrides deferrals | dropped (critic stopped after 2026-11-14) | accountability-log.md:393-410 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Sweep / reconcile | import every source checkbox with provenance (5,011 rows) | dropped (frozen 2026-10-19) | `e0a433202` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Never delete | off-repo archive with manifest and dry-run restore | kept (one-off) | `tasks/ARCHIVE-INDEX.md`; `25cb5dec` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Owner queue | `tasks/DO-LATER.md` "Parked by TJ. These are not approved to start" | kept (static) | `46fa1a6c3` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Sweep / reconcile | deferred IDs in WP and mirroring issue, reconciled against code | kept | https://github.com/HadrienT/quant-modeling/issues/154 |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Never delete | "Measured, not adopted" as an outcome | kept | #154 G6; #217 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | One live tracker | numbered DW ledger with origin, severity, status, archive stubs | kept (552 entries, 280 open) | `deferred-work.md`; `3f42259f` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Sweep for orphans | loop sweep with per-item owner decisions | dropped (dormant since 2026-09-06) | `.bmad-loop/decisions.json` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Bots file follow-ups | review-budget overflow becomes a ledger item | kept | DW-1..DW-5 |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Keep deferrals out | follow-ups only with user approval | kept | shipped finalization guide |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | One live tracker | issues converted to tasks and closed; review-round follow-up tasks | kept | #556; BACK-601 |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Prune or close in bulk | archive To Do tasks in sweeps, reasons not recorded | kept | sweeps 2026-01-15, 2026-12-08 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Way back | `not_planned` closure with reopen condition; "Why not now / What it would take" | kept | #376; #1022 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Owner queue | PLAN-1.0 Leftovers split by decision vs blocked | changed (stale since 2026-11-09) | `7b6431f0` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Way back (deadline check) | quarantine ledger, 14-day deletion enforced in lint | changed (overdue at stop) | `scripts/lib/test-quarantine.json`; `246a24426` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Bots file follow-ups | residual review findings → GitHub issues | dropped (after 2 days) | `docs/residual-review-findings/`, #1401–#1417 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Name the leftovers | plan "Deferred to Follow-Up Work" | dropped (after 07-30) | `docs/plans/` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | One live tracker | issues; prose rule "deferral TODOs ... a decision rather than a discovery"; 0 TODO markers | kept | prose.md |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | One live tracker | debt-marker CI gate | kept | `scripts/check-debt-markers.js`, #382 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Name the leftovers | follow-ups.md per-epic out-of-scope, strike-through | kept (some stale since May) | `docs/follow-ups.md` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Carry the remainder | tracker issue for leftovers in closing comments | dropped (closed with leftovers unrecorded) | #197 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Way back | fallback ledger with deletion condition and owning packet | kept (rarely cited) | guide lines 75-79 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Make it executable | exact / Slug-native / unsupported-deferred class per change | kept | `AGENTS.md` lines 7-10 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Carry the remainder | "Every completed plan with deferred work must name the successor plan" | dropped (V1, at restart) | `e218054d4` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Name the leftovers | "Not in this PR, on purpose:" plus follow-up issues | kept | 47 PRs; #498→#516→#518→#532 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Never delete | roadmap rows "Parked (the user's decision, date)", "Left by E81" | changed (private tracker since 2026-11-16) | `de0c9946:docs/roadmap-idea-1.md`; PR #574 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Prune | `ideas/` backlog with priority prefixes, pruned in cleanups | changed (frozen, partly stale) | 5f6c6619; 99c9052f |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Never delete | deferred/dropped only with `userDecision {quote, date}`; "ID 不回收" | kept (boards); TODO moved private | check-board-parity.mjs R5; `cb4076b2e` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Bots file follow-ups | review findings → follow-ups issue → PR | changed (stopped after July 2026) | #891/#903; #879/#880 |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | One live tracker | file tickets, then Linear, then GitHub issues | changed (two trackers abandoned) | af9b0622b; 5c06f708b; c110f5ecf |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Owner queue | operator-pending list, New vs Carried forward | kept (stale at HEAD) | next-session.md lines 231–246 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Keep deferrals out | ban on deferral language | dropped (M5 only) | `docs/m5-rework-prompt.md` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Name the leftovers | parked-item doc with explicit un-park and close | kept (used once) | `docs/business-calendar-utc-skew.md` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Carry the remainder | living-issue successions with disposition table | dropped (sweep 2026-09-14) | https://github.com/climate-federation/legoESM/issues/1455 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Make it executable | shrink-only baselines; HUMAN-WAIVED rows never deleted | kept | `tests/test_physics_contracts.py` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Way back (date, test) | `compat-shim(after vX.Y.Z)` expiry test; `-- deferred` migrations | kept | 06b31a602 (#4929); 49f92f46d (#2615) |
| [elie222/rakazo](evidence/elie222-rakazo.md) | One live tracker | no TODO/FIXME/workaround comments; open an issue instead | kept | `scripts/checks/ratchets/no-hedge-comments.mjs` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Name the leftovers | free-form `TODO.md` of follow-ups | dropped (within 7 hours) | 502af28ff; 545f2bc39 (#10) |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Owner queue | PENDING.md grouped by who is blocked | changed (into RESUME STATE prose; shrunk) | `cd4969a`; `f67cadb` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Carry the remainder | archiving discipline: lift open items before archiving | changed (rule still in CLAUDE.md L14 but not followed in the 9 Dec shrink) | `CLAUDE.md` L14 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | One live tracker | product as tracker; explicit disposition for unfinished work | kept | `content/docs/method/agent-principles.md` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Sweep / reconcile | item-by-item triage when retiring Beads | kept (one-off) | `96e5e607` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | One live tracker | follow-ups as GitHub issues or ledger items | changed | `AGENTS.md` l.207 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Way back | staged-for-removal manifest with deletion date | changed (deadline passed, not executed) | `engdocs/staged-for-removal/MANIFEST.md` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Prune or close in bulk | stale-backlog mass close; reaper auto-close | kept (disputed) | `.beads/backup/issues.jsonl@94cc8228`; https://github.com/gastownhall/gastown/issues/4911 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | One live tracker | beads as only tracker; no markdown TODOs | kept | AGENTS.md@94cc8228 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Keep deferrals out | "A task exists because someone will do it"; periodic pruning | kept | 17ff72e9; 60fd9cce |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | One live tracker | every gap against the rules becomes a task | changed (weakened by pruning) | `docs/conventions/backlog.md:27-28` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Owner queue | `external` task type for work waiting on others | kept | 9d2a76fb |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Prune | single mutable plan, remove when done, periodic clean-out | dropped (deleted at release) | `PROMPT.md`@3f69175; `a581cb7` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Carry the remainder | partial fix files remainder as new issue; release with `left:` | kept | `issue-round/SKILL.md` §5; #11918 → #11921 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Way back | `due` times on waits; unjustified/open-ended wait lines | kept | `issue-round/SKILL.md` §2, §4 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Sweep for orphans | claims sweep releases idle claims | kept | issue #10589 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | One live tracker | single debt register with owner and closure target; no in-source TODO | kept (leaky) | `docs/REGISTERED_DEBT.md`; CLAUDE.md |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Carry the remainder | plans archived only after obligations lifted into register | kept | PR #906 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Sweep for orphans | `check_deferral_registration.py` gate | dropped | `852f56cb1` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | One live tracker | separate deferred files per audit | dropped | `67b21c7a9` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Owner queue | private DPO and security registers; Sentry `needs-owner` | kept (unverifiable) | `AGENTS.md` lines 470–478; `2743b33fd` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Never delete | pause by ADR so "resuming is a switch, not a rediscovery" | kept | ADR-0005; `AGENTS.md` line 362 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | One live tracker | all tracking in Beads; `discovered-from`; no TODOs | kept | `CLAUDE.md` l.38, l.45 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Prune with reasons | explicit won't-do closures with reasons | kept | gr-74, gr-81, gr-83 |
| [jlevy/squares](evidence/jlevy-squares.md) | Sweep for orphans | bead tree invariants; every deferral names an open item | kept | `check_bead_tree.py` |
| [jlevy/squares](evidence/jlevy-squares.md) | Sweep for orphans | intake sweep fails while an item is unowned or quiet 7 days | kept | result-import.md lines 25–60 |
| [jlevy/squares](evidence/jlevy-squares.md) | Owner queue | owner-decision issues with checkboxes and `blocked:*` labels | kept (RR-1 pending) | https://github.com/jlevy/squares/issues/543 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Bots file follow-ups (human) | follow-up issue collecting deferred review findings | kept | #1555 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Name the leftovers | "Not implemented" lists in architecture docs | kept | docs/architecture/postgresql.md lines 172–183 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Way back | decisions as owner-held tasks with `--until` dates | kept | AGENTS.md line 374; #2728 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Way back | separate decision-hold object | dropped | #593, #2728, `9d76aa8e` |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Sweep for orphans | typed reason for every non-progressing item | kept (opt-in, new) | `bin/fm-progress-sweep.sh`; `92c4cc90` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Owner queue | owner-decision holds with periodic restamps (cadence not written down) | kept (~70 open) | #1128, #1515 comments |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | One live tracker | ExecPlan tech-debt tracker | dropped (one contributor's artefact, never used) | `.agent/exec-plans/` |
| [lraulin/planner](evidence/lraulin-planner.md) | Name the leftovers | frozen-spec "Follow-ups" sections | kept (write-only) | `agent-os/specs/README.md`:100-101 |
| [lraulin/planner](evidence/lraulin-planner.md) | Owner queue | overnight "Needs a decision" and "Noticed but didn't touch" | changed (dormant since 2026-10-16) | `.agents/skills/overnight/SKILL.md` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Carry the remainder | inline `DEFERRED → fleece:<id>`; umbrella issue per change | kept (one dangling pointer) | `9af5dc8b`, `b0e6198c` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Name the leftovers | Out of Scope with reasons; handback "Blocked or left" | kept | GSD PROJECT.md; `tasks/outstanding-work-spec-2026-08-02.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Make it executable | `KNOWN_FAULTS` shrink-only lists | kept | guard tests |
| [pmatos/jsse](evidence/pmatos-jsse.md) | One live tracker | `deferred-from-pr` follow-up issues; plan "Out of scope" | kept | https://github.com/pmatos/jsse/issues/788 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Never delete | scored backlog "Never delete rows" | dropped (directory deleted 2026-09-22) | `383834c1` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | One live tracker | `discovered-from` strands; TODO must cite ID | kept | autofix SKILL @ d7626915; `coding.md` line 7 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Name the leftovers | plan "Deferred / out of scope" filed as strands at execution end | kept | 405 plans |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Sweep for orphans | tracker grooming / deferral pass | dropped (one-off) | `520c4ff0` |
| [rue-language/rue](evidence/rue-language-rue.md) | One live tracker | one tracker (Linear); automated producers file there | kept | AGENTS.md:213; `scheduled-health.yml` |
| [rue-language/rue](evidence/rue-language-rue.md) | Make it executable | `known_bug = "RUE-NN"` xfails; oracle model-gap registry | kept | AGENTS.md:117 |
| [rue-language/rue](evidence/rue-language-rue.md) | One live tracker | beads in-repo tracker | dropped | `b141753b3` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Sweep for orphans | Dream Cycle ledger re-checks earlier nights' fates | kept (with gaps) | `docs/dream-cycle/LEDGER.md` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Name the leftovers | supply-chain follow-ups file | dropped (same day) | `.github/supply-chain/follow-ups.md` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | One live tracker | finding not fixable in the task becomes its own task; no code-comment deferrals | kept | `implement-next-task/SKILL.md:223`; `CLAUDE.md:60` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Way back | waiver names a follow-up task id | kept | `CLAUDE.md:21`; `2662b801` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Name the leftovers | PR "Known limits": what, why, which later step owns it | kept (new, partly used) | ed2f38ed |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Way back | `release-action` issues with kill criteria | kept | #5287 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Prune with reasons | audited NOT_PLANNED cleanups with fold-into canonical | kept | #3618, #4341, #5058 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Bots file follow-ups | Codex review findings filed as issues | changed (declining) | `codex-review` label |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Way back | deferred cleanup issues with start condition | kept (some stale) | #216, #226, #386 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Make it executable | `KNOWN` duplicates list, new ones fail | kept (not shrinking) | `tools/agents/duplicate-sentences.ts` L38–49 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Make it executable | known-limitations inventory of `@Disabled` tests | kept (partly maintained) | docs/KNOWN_LIMITATIONS.md |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Name the leftovers | PR "Known open, with the follow-up plan" | kept (partial loss) | https://github.com/sirixdb/sirix/pull/1552 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Name the leftovers | auto-scaffolded residual decision-log + plan pair | dropped (2026-09-23) | `_recovery_doc_scaffold.py`; `704880b` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | One live tracker | technical-debt register as sink | kept (empty) | `docs/technical-debt.md` |
| [smsharma/clax](evidence/smsharma-clax.md) | Name the leftovers | "Not done", "Deliberately not changed"; drafted-but-unposted issues | kept (items unposted) | CHANGELOG.md lines 125, 129 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Name the leftovers | mandatory PR "## Deferred" section | kept | `.github/PULL_REQUEST_TEMPLATE.md` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Way back | burn-down baselines with tracker issue, owner, drain date | kept | charter "Burn-down Policy (a)" |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Sweep / reconcile | cross-mission tracer recon filing 40 issues | kept (under-used) | `docs/reports/tracer-friction-recon/2026-09-26/README.md` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Name the leftovers | deferred items in PR bodies and `NOTICE`, untracked | kept (de facto) | #2043, `NOTICE` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Bots file follow-ups | follow-up issues with `Location:`; groom closes when work landed | kept | docs/pipeline.md "After the merge", "Grooming" |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Keep deferrals out | filing bar, severity floor, dedupe, daily cap 15 | kept | `4d3246dc6` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | One live tracker | deferred work must become a roadmap line in the same PR | kept | `docs/ROADMAP.md` lines 63–65 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Never delete | "Parked" list with reasons | kept | `docs/ROADMAP.md` lines 4637–4653; `4872ec9a` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Prune | move ticked lines to `roadmap-history.md` at release | changed (never done at a release: its two later edits, 11-03 and 11-10, changed single entries; five releases, v0.4.0 to v0.7.0, followed its creation) | `docs/ROADMAP.md` line 21; `ebed13d0`; `c0661697`; `git tag` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Bots file follow-ups | bot follow-ups with machine markers | kept (new) | #512, #516 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Name the leftovers | RFC "Not in this RFC" / "Open questions" / "Candidates for later RFCs" | kept | RFC-0044 L150-182; RFC-0035 L629 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Bots file follow-ups | per-finding follow-up issues; parts marked follow-up vs dropped | kept (167 of 176 open) | #3979, #6841 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Name the leftovers | known gaps in PR bodies, no issues | kept (not followed up) | PR #34, #41 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Name the leftovers | reader-facing "Known problems, not fixed yet" with issue links | changed (decaying) | https://github.com/storytold/craft-wiki/pull/25 |
| [storytold/.github](evidence/storytold-dotgithub.md) | Carry the remainder | "Part of #N." and what is left instead of `Fixes` | kept | template line 9 |
| [storytold (org)](evidence/storytold-org-survey.md) | One live tracker | ranked `docs/gaps.md` as the work list in 15 repos | kept | gridcraft ROADMAP.md line 14 |
| [storytold (org)](evidence/storytold-org-survey.md) | Sweep / reconcile | progress-log fragments and per-item gap files | proposed (RFCs accepted; not implemented as designed: no `progress.d`/`gaps.d` in 58 clones; vectorcraft keeps unjoined fragments in `docs/progress/`) | RFC-0017, RFC-0044 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Carry the remainder | "Part of #N"; "Found on the way ... filed as #22222" | kept | #22196 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Owner queue | "needs owner" notes in docs; `needs-maintainer-decision` label | kept (unresolved) | `docs/gaps.md` G18; `docs/target-app-parity.md` line 596 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Bots file follow-ups | post-merge review creates follow-up issues | kept (381 of 566 closed) | #8790, #10209 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | One live tracker | "Tech debt lives in issues, not in this file" | kept | ROADMAP line 115 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Make it executable | shrink-only failure ledgers | kept | `scripts/ci/known-failures.txt` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | One live tracker | "work that has no card is not covered"; Deferred line in review records | kept | record 2026-09-10-items-master-detail-panel-1950.md |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Make it executable | shrink-only baselines | kept (dead-code grew) | `guard-deadcode-baseline-growth.sh` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Name the leftovers | PR "Follow-Up After Merge" checklists; `plans_future/` | kept (not followed up) | https://github.com/uzh-bf/klicker-uzh/pull/5450 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Carry the remainder | wayfinder decision map on issues | dropped (2026-09-21) | #5269, #5270 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Make it executable | unmodelled input refused, reason recorded per case | kept | `237c29c1` #127 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Never delete | tag before deleting; park unsettled work on a branch | kept | tags `original-engine-final`; PR #916 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Carry the remainder | roll-ups file leftovers as chained follow-up issues | kept (some stall) | PR #73; #131→#155→#164 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | One live tracker | known gaps in README; an issue for any an app would notice | kept | PROCESS.md l.106-108; ADR 0002 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Way back | research-later list with revisit triggers in healthcheck | kept | docs/research-later.md |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Sweep for orphans | `just waiting` sweep flags waits with no plan | kept | scripts/waiting_sweep.py; `0a0e7bc` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Name the leftovers | ROADMAP Planned with dated, attributed deferrals | kept (age-out rule ignored) | ROADMAP.md |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Sweep / reconcile | inherited-ledger reconciliation with predicates and miss bounds | kept (done once) | docs/AURA_INHERITED_RECONCILIATION.md |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Sweep for orphans | every advisory item dispositioned, test-enforced | kept | `tests/test_every_advisory_item_reaches_a_verdict.py` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Make it executable | orphan dispositions (`WIRE_PENDING`) checked before building | kept | `config/orphan_dispositions.json` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Owner queue | `needs-decision`, `no-auto`, `agent-found` labels plus periodic sweeps | dropped (faded Sep to Nov) | #3443, #4300 |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Make it executable | `@flaky` test must carry tracking issue | kept | `check-flaky-tracking-issue.mjs` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Way back | consider-later issues with entry conditions | kept | #4837 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Name the leftovers | spec "Out of Scope" (v1/v2) | changed (not in v3 template) | `create-spec.md@5c48261` line 282 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Name the leftovers | PRD Non-Goals and Open Questions; "Add newly discovered tasks" | changed (discovery rule removed upstream) | create-prd.md@efbffaa l.57-65; process-task-list.md@692b95b^ |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Keep deferrals out / Never delete | drafts; follow-ups with approval; archive keeps IDs | kept | records.md@b52fc8b4 |
| Method: [Backpass](evidence/methods/backpass.md) | Keep deferrals out | no later list; singleton gaps expire after 90 days | kept | `VISION.md:23` |
| Method: [Beads](evidence/methods/beads.md) | One live tracker | all work as issues; `discovered-from`; session-close filing; `bd stale` | kept (accumulates) | beads-section.md @ b9fabb2 |
| Method: [BMAD](evidence/methods/bmad-method.md) | One live tracker | `deferred-work.md` ledger and plan `deferred:` list | kept (grows to thousands of lines) | skills/method/bmad-build/step-04-review.md@5b9138e6 L98 |
| Method: [CCPM](evidence/methods/ccpm.md) | Name the leftovers | PRD "Out of Scope" required | kept | plan.md@0bcfabb lines 18-52 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Bots file follow-ups | file-based todos for review findings | dropped (2026-04-21) | https://github.com/EveryInc/compound-engineering-plugin/pull/635 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Carry the remainder | Residual Work Gate: tracker or PR section | kept (use unknown) | `ce-work/references/shipping-workflow.md` |
| Method: [Conductor](evidence/methods/conductor.md) | Name the leftovers | per-track spec Out of Scope | kept | new-track/SKILL.md:84 |
| Method: [Decision records](evidence/methods/decision-records.md) | Way back | `Proposed` status only; decision backlog | proposed (log4brains decision backlog announced, never shipped) | README.md:55 |
| Method: [GSD](evidence/methods/gsd.md) | Way back | backlog 999.x, seeds with triggers and close outcomes | kept (no adopter use seen) | docs/how-to/park-an-idea-for-later.md@15007d14e |
| Method: [GSD](evidence/methods/gsd.md) | Sweep / reconcile | issue triage "to prevent deferred issue pile-up" | dropped (1.4.24) | `2e1b0b8d7` |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Name the leftovers | Non-Goals, Out of Boundary, `- [ ]*` | kept (never revisited) | tomation tasks |
| Method: [OpenSpec](evidence/methods/openspec.md) | Name the leftovers | proposal Out of scope; abandon state | Out of scope kept; abandon state proposed (#2202) | https://github.com/Fission-AI/OpenSpec/issues/2202 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Prune | plan as shared state, regenerated or deleted | kept (items vanish on regeneration) | PROMPT_build.md |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Name the leftovers | "What We're NOT Doing" per plan | kept (never collected) | `plans.sh` output |
| Method: [Superpowers](evidence/methods/superpowers.md) | Carry the remainder | copy deferred items into the PR description | proposed (on `dev`, unreleased) | `e283bd9`; https://github.com/obra/superpowers/issues/2253 |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | One live tracker | `deferred`/`blocked`/`cancelled` statuses | kept (stale lists) | types/index.ts l.131-166 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Way back | holds with kind and until-date; archive not delete | kept (date semantics disputed) | README lines 130-134; https://github.com/kunchenguid/tasks-axi/issues/87 |

### P4. The instruction file keeps growing

The most common response is a periodic wholesale cut, and the rows record regrowth after it; hatter6822/seLe4n's CLAUDE.md reached 14,311 lines and 1,013,250 bytes on 2026-09-29, between cuts.[^8] Size budgets enforced by a test held over the weeks observed, though rvdbreemen/OTGW-firmware met its 230-line cap with longer lines (21,436 to 28,032 bytes in 34 days), and elie222/rakazo brought AGENTS.md from 28,947 bytes to 6,323 bytes (its peak was 29,056 bytes on 2026-11-29) by deleting rules that checks already enforce.[^9] Cuts that move text into skills and nested files lower the always-loaded size while the total keeps rising. Chapter [10](guide/10-instructions-keep-growing.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Periodic wholesale cut | Compress AGENTS.md; regrows to pre-cut size in about 4 months | changed (cycles repeat) | `bd48f1961`; `d04c7803e` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Periodic wholesale cut; size budget | 10+ compressions; 1.2× startup-context budget test | kept (budget re-baselinable) | `aa57725cc`; `cd57e70bd` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Periodic wholesale cut; limit who may add | Human resets agent-owned AGENT.md; "DO NOT PLACE STATUS REPORT UPDATES" | dropped (AGENT.md deleted) | `30b99f8`; `4a050e9` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Periodic wholesale cut; load on demand | "Durable rules only" rewrite; detail on demand | kept (root); growth moved | PR #906 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Size budget (manual script) | `MAX_INSTRUCTION_LINES = 260`, run by hand | kept (not in CI) | `scripts/agents/llm-context-audit.py` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Periodic cut; limit who may add | Three prunes; `MemoryFilesRule` for pipeline agents | changed (softened by #1203) | #446; #1189; #1203 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Size budget (review); load on demand; limit who may add | 9,000-word ceiling; inline-stub skills; agents only correct project files | kept; tool limit unmet | VISION.md:39; AGENTS.md line 160; issue #8966 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Size budget; record reasons; generate | Byte ratchet; "加一删二"; `review_on`/`delete_when`; generated AGENTS.md | changed (ratchet loosened, re-baselined) | `3a50c5240`; `511213779`; `c13bf647d`; `70e1a7b55` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Load on demand | Split into CLAUDE-RULES.md | dropped (merged back next day) | `ab3d24754`; `67f55d598` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Size budget (test); put rules where code lives | `rootAgentsMaxBytes = 20000`; nested AGENTS.md routed by test | kept | `0773e6334`; `test/docsync/agentfiles_test.go` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Size budget (doctor); generate | `gt doctor` <30 lines for per-agent CLAUDE.md; per-clone generated files | kept (root not covered) | `priming_check.go@94cc8228`; `dbf2f0f1` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Size budget (test); put rules where code lives; check a cut | 30 KB/20 KB byte test; hook-injected area rules; verbatim move with checklist | kept (skills unbudgeted) | `tools/claude-md-size.test.mjs`; `c9bab3857b` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Size budget (CI) | 20,000-byte per-file cap with ratchet | kept | https://github.com/pmatos/jsse/pull/1131 |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Size budget (test); record reasons | `MAX_LINES = 230`; directive changelog | changed (bytes rose under line cap; changelog lagging) | `tests/test_claude_md_core.py`; `directive-changelog.md` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Size budget (tool cap as test); check a cut | agy 24,000-char test; verbatim reference with identifier diff | kept | `13c5881`; `tests/test_ask_agy.py` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Size budget (review); one canonical file; tune from evidence | 5,000-token budget; CLAUDE.md merged into AGENTS.md; backpass lessons | kept | `73f13b0` (#428) |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Generate; size budget (descriptions) | 15-line generated AGENTS.md; 300/10,000-character description caps | kept (on-demand side grows) | `docs/skill-trigger.md`; #663 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Size budget (script) | Routing log capped at 16 KiB / 250 lines / 20 rows | kept | `v2_plan_status.py` lines 14-40 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Replace prose with checks; tune from evidence | Delete rules a check enforces; ablation in PR body | kept (5 days observed) | `2ba72e370` (#7773) |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Replace prose with checks; one canonical file; shared text | Drop linter-enforced prose; CLAUDE.md imports AGENTS.md; pinned constitution | kept | `cd143809`; `377d8dd7`; `281d1ce7` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Replace prose with checks | "gates for the rules, not more emphasis on them" | changed (file still grew) | `1b78058860` (PR #1636) |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Replace prose with checks | The "why" lives in gates and failure-mode docs | kept | `44bee1c22` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Periodic cut; replace prose with checks | Prune backstory; lint docs carry the story | kept (internal); outside trims decided-not-adopted | `cb5c1d64`; `4142cf53`; https://github.com/quarto-dev/q2/pull/1471 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Periodic cut; check a cut | 65 removed headings checked; "Moved out of this file" index | kept | `3baa703`; https://github.com/bulletbiter99/air-action-sports/pull/428 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Periodic cut; check a cut; record reasons | Rules-only rewrite with review; why in linked card | changed (regrew to 76% of peak) | `4ac94b681` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | One canonical file; check a cut | Adapters only; sentence ledger and goldens | kept (corpus regrew; the cut lost the BDD rule from AGENTS.md) | `7094d9195a`; `.agents/README.md` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Periodic cut; check a cut | Trim with link and tag checks | changed (partly reverted 69 minutes later) | `16b1fb93` (PR #320); `99107700` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Periodic cut | Split into CLAUDE / PENDING / ARCHIVE | changed (77 lines lost; total grew) | `f67cadb` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Put rules where code lives | `.claude/rules/` with `globs:` | dropped (loaded every session) | ADR-0038 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Put rules where code lives | Nested lazy AGENTS.md per directory | kept (+13% in 12 weeks) | ADR-0038; `36208b5e1` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Put rules where code lives | root CLAUDE.md plus 17 nested CLAUDE.md files (18 files, 4,744 lines) | dropped ("focus on serena memories") | `2093e4b47` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Put rules where code lives | Directory AGENTS.md with `§anchor` pointers | kept (1 → 91 files, unpruned) | `609db51` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Load on demand | Map file plus docs; nested CLAUDE.md into READMEs | kept | `fa52ba67`; `be790e19` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Load on demand | 873-line guide → 3-line nudge + step guides by CLI | kept | BACK-896; BACK-899 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Load on demand; tune from evidence | Skills by moment; load counts; trigger moved to tool | kept | `d70b392b6`; `879958a56` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Periodic cut; load on demand | Rules stay, detail to triggered skills | changed (regrew same evening) | PR #443; `66cbff1` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Load on demand | Root as router to workflow docs | kept (root); CLAUDE.md uncut | `43bad55` |
| [storytold (org)](evidence/storytold-org-survey.md) | Shared org text; generate; size budget | RFC-0072 shared text, sha256-checked in CI | kept (budget dropped; copies stale) | craft-contrib RFC-0072, #112 `d6f6dfe`; `house_rules.py` ([evidence/storytold-craft-contrib.md](evidence/storytold-craft-contrib.md); evidence file) |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Shared org text | Adopt an AGENTS.md proposed by the org | proposed (#72 closed after 89 seconds; #81 open) | https://github.com/storytold/craft-wiki/pull/72; /pull/81 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Shared org text | Thin entry; org-shared instructions file | kept (always-read total about 646 lines) | `1eeb4842`; AI.Tools `6eca284` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Shared owner text | Suite conventions synced in | kept (driver of 26× growth) | `ae99fb77` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | One canonical file | AGENTS.md universal, CLAUDE.md wrapper | kept (generated index still duplicated) | `c3b6325e0` |
| [lraulin/planner](evidence/lraulin-planner.md) | One canonical file; periodic cut | Drop CLAUDE.md symlink after headless check; audit trims | kept | `bc848277`; `c82da1aa` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Periodic cut; replace prose with checks | Deduplicate installer blocks; mechanical rules to linter | kept (oscillates) | `d7134c46`; `scripts/check-docs-style.js` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Keep personal instructions private | CLAUDE.md gitignored | kept | `f266fdfe` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Keep personal instructions private; put rules where code lives | Tiered set with `paths:`; made local-only | kept (unmeasurable) | `54152521` |
| Method: [Backpass](evidence/methods/backpass.md) | Tune from evidence; size budget | Gated edits; 5,000-token default | changed (one-shot in 6 of 8 adopters) | `VISION.md:49-52` |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) (adopter dd-trace-go) | Size budget (stated) | 26-line router, "must stay short" | kept | c7cd61796 |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) (adopter apache/airflow) | Periodic cut; load on demand | 537 → 239 lines; skills | kept (lazy consensus) | 82b4d5750d; PR #73254; PR #73669 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Size budget (test) | 8,000-byte cap per SKILL.md (one skill exempt); earlier description-budget cut | kept | `tests/codex-skill-prompt-budget.test.ts` (added in #1426, 2026-08-17); PR #161 (descriptions) |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | (cause) | `update-agent-context.sh` appended to agent files | changed (moved to opt-in) | `50da3a0f` |
| Method: [Memory bank](evidence/methods/memory-bank.md) | (cause) | Agent-grown `.clinerules` journal | dropped upstream | `ffbafab5` |

### P5. I cannot tell which part a change belongs in

Written maps are almost everywhere and go stale unless a check keeps them complete. Layer and dependency rules enforced by a check are the most common response, and they hold between units: spec-kitty/spec-kitty records 0 unrecorded layering violations in 8,332 module edges.[^10] They do not stop fixes at the symptom site: storytold/vectorcraft made 62 commits fixing one dialog or panel at a time for a fault its own PR locates in the document identity check.[^11] Chapter [11](guide/11-which-part-does-this-belong-to.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Written maps; one owner per concept | Per-file map with MIRRORED notes; mirror test (schema DDL scoped to the shared tables, copied modules byte-identical below their header); golden contract tests | kept (map stale) | CLAUDE.md "Project Structure"; `orchestrator/tests/test_schema_mirror.py`; `contracts/README.md` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Owner points at the location | Human picks files; `ai!` comments at the code location | dropped (none after 2025-04) | `290500ae1`, `a84893387` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Written maps (prose layer rules) | Layer rules and call matrix; reviewer checks boundaries; no automated check | changed (`.graph/architecture.md` abandoned; new doc Dec 7) | `.agents/rules/01_stack_and_architecture.md`; `docs/architecture.md` l.89–108; #755 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Localise along pipeline; label each unit | Watchdog bisects red to commit; scopes and item labels | kept | `AGENTS.md` lines 585-592 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Written maps; caps (counter-case) | Structure map; "No File Proliferation" rule | kept (map stale) | `AGENTS.md` lines 267-321, 134-145 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Layer rules enforced (crates) | 28 crates; Key Files by Crate; decomposition plan for god file | kept; plan not executed | README Design Philosophy 7; `docs/progress/bd-oxw4d-connection-decomposition-plan.md` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Name the owner; cross-repo routing | Bug intake "Subsystem" field; external bugs to blocker ledger | kept | docs/SPEC-bug-intake-policy.md §1.2, §2.1 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Cross-repo contract | REST contract as data plus vendored conformance suite | kept | `contract/`, `conformance/` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Written maps; partition files | File Ownership Map; slices own files; scopes = crate names | kept (prose stale) | AGENTS.md:227-240; tracks/.../plan.md:13 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Partition files; localise along pipeline | Fix lanes with no-overlap script; blind audit triage by layer | kept (sprint closed, pattern reused) | FIX-LANES.md; `forge-projection-audit-2026-11-16/TRIAGE.md` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Layer rules enforced; building blocks; cross-repo; query the code | discipline test; payoff/model/engine/pricer split; sibling repos; codeintel and test_affected | kept (C++ rule unchecked) | `web/tests/discipline.test.ts`; CLAUDE.md "Neighboring repositories"; `b7b234e` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Generated/checked maps; exceptions; name the owner | Dapr inventory and exceptions YAML evaluated by test; spec Code Map; cross-repo owners | kept | `docs/architecture/dapr-infrastructure-inventory.yaml`; `DaprInfrastructureBoundaryEvaluator.cs` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Generated maps | groma component map plus PR component-diff bot | kept (stale on deleted MCP files) | `groma/`; `architecture.yml` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Name the owner | context-hunter complexity-gate skill | dropped 2026-07-12 | `4c1bfedc` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Written maps; knowledge placement | Area-to-rule routing table; docs placement table | kept (ARCHITECTURE §11 stale) | `6fcc2fed`; docs/ARCHITECTURE.md lines 426-483 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Enumerate places; layer rules enforced | Surface enumeration; route/package-graph checks; lifecycle ratchets | kept (line-count census decayed) | `65ddb4d4f`; AGENTS.md l.207; `scripts/lib/lifecycle-column-census-baseline.json` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Generic core; cross-repo contract | Cloud-neutral base plus overlays with shape assert; repo split with host contract and boundary checker | kept | `assert-cloud-shape.py`; `check-ai-boundary.py`; AGENTS.md:22-35 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | One owner per concept; cross-repo contract | IPC contract completeness/orphan tests; settings schema single source; named seams | kept | backlog `orphans-test-renderer-dim` (2026-09-07); #412 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Written maps | Full-product scout audit with IPC matrix | dropped after one run | `docs/research/2026-08-20-scout-full-audit.md` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Name the owner | "Natural semantic owner" per packet; ownership section in manifest | kept | guide lines 38-46; `current-packet.md` lines 212-222 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Name the owner | PR Impact & Risk block drives approver count; `Task:` trailers | changed (spec-link advisory since PR #572) | `checks/risk-route.sh`; CONTRIBUTING.md "The two hard rules" |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Localise along pipeline; generic core | GCC oracle delta debugging; removal of hard-coded hacks | dropped (oracle bisection ended) | completed_tasks/fix_kvm_x86_miscompilation.md; `4df6dddf` |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Written maps | Per-module READMEs | frozen | `src/**/README.md` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | One owner per concept | Concept-owner registry and door-map; ★2 "who decides" | kept (gate called "paperwork" in audit) | `d25cbb7fb`; `docs/audit/2026-10-01-gate-ledger.md`@af44312 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Partition files | Active-lanes markdown board | dropped (stale after 2026-09-08) | `active-lanes.md` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Layer rules enforced; one owner | Structure linter; spec-ID tables; framework vs project distinction | kept (98/1,046 files with spec IDs) | `39bfba994`; `02be1234b` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Generated/checked maps (counter-case) | Hand-kept path-to-test map; risk-tiered do-not-touch list | kept, often incomplete | `scripts/test-gate-mapping.json`; CLAUDE.md lines 91–134 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Layer rules enforced; localise along pipeline; check the place is live | import-linter contracts; first-stage-divergence method; "PROVE THE PATH EXECUTES" | kept (oracle skill frozen since 2026-09-06) | `pyproject.toml`; CLAUDE.md "Attribution Gates" |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Layer rules enforced; generic core; caps; exceptions | Import-boundary freeze; vendor names only in adapters; folder/file caps | kept | `scripts/checks/import-boundaries.test.mjs`; `no-vendor-names-outside-adapters.mjs`; `814ddcb0f` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | One owner per concept (copies) | "do not edit here" header on vendored copies; paired-file rules | kept (no CI check) | `supabase/functions/payroll-run/lib/engine.ts` L1 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Triage questions; vocabulary; cross-repo contract | Four causes with "Where the fix goes"; CONTEXT.md `_Avoid_`; ADR-0040 exclusive Areas; agent-procedures contract | kept | `dev-docs/AGENT_QUALITY.md`; `contracts/README.md` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Query the code | Serena MCP indexing | dropped (still in CLAUDE.md) | `559abd71` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Layer rules enforced; generic core; triage | depguard storage boundary; "Beads should not know about orchestration"; stock-bd repro | kept | `.golangci.yml`; `CONTRIBUTING_PR_GUIDELINES.md` l.11-13 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Building blocks; cross-repo triage | ZFC "transport vs cognition"; formulas over subcommands; "Which repo would the fix be committed to?" | kept, partly honoured (188 thresholds) | CONTRIBUTING.md@94cc8228; PR #1824 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Checked maps; layer rules enforced | `just agents-map` completeness; `core-deps` citing decisions | kept | `rust/Justfile:419-431`; 7a9bd3ec |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | (absence) | Layers named only in prompts; parallel variants accumulate | — | `PROMPT.md`@77ef57a |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Library vs app; building blocks; exceptions; knowledge placement | "fix goes in graphty-element"; capability vs choice; special-layers ratchet; path-scoped rules by hook | kept | CLAUDE.md lines 52-78, 116-140; `tools/check-special-layers.mjs`; `tools/claude-area-rules.mjs` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Check the place is live; layer rules enforced | Module build verification; staging partition; reachability census | kept | `scripts/pre-commit-lean-build.sh`; `check_production_staging_partition.sh` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Checked maps; triage; vocabulary | `ci-paths.yml` path-to-area map read by CI and deploy; "not the first plausible layer"; confusable-pair notes | kept | `.github/ci-paths.yml`; `CLAUDE.md` line 149; `AGENTS.md` lines 823–833 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Written maps | Code-area to doc map | changed (moved to CONTRIBUTING) | `8dfc76ed`; `CONTRIBUTING.md` l.109-133 |
| [jlevy/squares](evidence/jlevy-squares.md) | Name the owner | Defect log with `layer:` field | kept, nearly dormant | `packing/defects.yaml` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Name the owner; knowledge placement | "extend the closest existing … name it"; page-ownership table; route classification | kept | `f5ce8b38`; docs/README.md lines 5–36 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | One owner per concept; generic core; triage | One-owner rule; harness-neutral contract with adapters; diagnostic-reasoning skill | kept | firstmate-coding-guidelines SKILL.md; #8966 comment; diagnostic-reasoning SKILL.md |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | One owner per concept; knowledge placement | "One owner per fact" map in three places; rejects deterministic step boundaries | kept; file-scope enforcement decided-not-adopted | #446; `.no-mistakes.yaml` lines 20-41; issue #1390 |
| [lraulin/planner](evidence/lraulin-planner.md) | Written maps (prose layer rule); triage | Four-layer rule, "stop and move logic down"; not lint-enforced | kept (holds, one violation) | `clean-code.md`:13-45 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Written maps | Vertical-slice tree; LikeC4 model | kept (stale) | CONSTITUTION §II; `docs/architecture/` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Cross-repo contract; enumerate places; knowledge placement | Cross-repo ownership map (outside repo); counterpart check; MCP manifest guard; glob-scoped rules | kept | CLAUDE.md@57536090e l.11-17; `.github/workflows/counterpart-check.yml`; `80af75c56` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Vocabulary; query the code; name the owner | CONTEXT.md seams; pm-deepen scored routine; plan "Files to touch" | routine kept; in-repo backlog dropped 2026-09-22 | `CONTEXT.md`; PR #1606 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Building blocks (pipeline phases); partition files | Single-pipeline phase rule; design contracts; declared vs observed files | kept (crates overview stale) | `AGENTS.md` line 389; `9b6f89f3`; `epic-lanes.py` |
| [rue-language/rue](evidence/rue-language-rue.md) | Enumerate places; one owner | Backend parity checklist; layer list for language changes; single query-graph owner; hot-file lanes | kept | AGENTS.md:133-134; `dca7dd984`; ADR-0048 |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Check the place is live | Nightly "Reachability correction"; shipped-package list | kept | LEDGER 2026-11-25; `scripts/stage-internal-runtime-bundles.mjs` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Written maps; query the code | C4 docs and "name the C4 component"; graphify graph | C4 kept; graphify stale | `CLAUDE.md:75`; `graphify-out/`; `2f7f4688` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Name the owner; caps; generated maps | Ownership justification at Gate 1; owner trailers; AppState ceilings; settings map `--check` | kept | `74af4106`; 308854fa; reference/settings-map.md |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Layer rules enforced | Module order check; placement-by-kind contract and check | kept (local only, not CI) | `353c15ea98`; `87e24afeed` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Name the owner; triage; knowledge placement | Per-PR Vision-check rows on library-first scope; postmortem names layer; "What it owns" table | kept | #1559; docs/DEVELOPMENT.md lines 18-32, 422-427 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Layer rules enforced; name the owner | `check-directory-boundaries`; layer/owner fields on tasks | kept (holds at HEAD) | AGENTS.md; Project Health |
| [smsharma/clax](evidence/smsharma-clax.md) | Localise along pipeline | Trace upstream to first divergence; CLASS line references | kept | CLAUDE.md lines 158-159, 427-431 |
| [smsharma/clax](evidence/smsharma-clax.md) | Written maps | Test suite map by contract ownership | dropped (13 of 62 files) | tests/README.md, d663ee4 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Layer rules enforced; exceptions; vocabulary; name the owner | Enforced pair wins over prose; shrink-only baselines; footgun glossary; `owned_files` | kept | AGENTS.md lines 315-335; `tests/architectural/_baselines.yaml` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Caps (one unit per file); cross-repo | One command/endpoint per file; backend split out; org rules mapped to repo | kept | `artcraft_client/AGENTS.md`; #1944; `AGENTS.md@435fd57` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Layer rules enforced; exceptions; localise | Data-layer test with reasoned EXCEPTIONS; failures classed by raising layer | kept | `test/data-layer.test.ts`; docs/pipeline.md |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Layer rules enforced | Static GitHub-write scan test | dropped 2026-11-04 (README still claims it) | `bd57674e5`, `df653e52b` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Layer rules enforced; building blocks | `xtask layers`; "where to add" table; registry rows enforced by tests; headless parity | kept | `xtask/src/main.rs` lines 17–37; `headless_parity.rs` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Layer rules enforced | Path-based test selection with declared cross-crate reads | kept | README.md:1376-1385 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Library vs app; triage | Rules 9, 14, 17; RFC `reach:` field; "Does it fix only where the bug is?" | kept | RFC-0052; `standards/claims.md` |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Library vs app; layer rules enforced; exceptions; building blocks | "No app code"; machine-checked UI layer map with expiring exceptions; app looks as root values | kept | `AGENTS.md` rule 9, line 69; `crates/design-lint/src/exceptions.rs` |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Written maps (same-commit); one owner (mirrored types) | Layout updated with moves; "change both together" | kept | `5bdc9aa`, `88abc86` |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Generated maps; enumerate places | Derived sidebar; build errors naming file and fix; path-limited editor | kept | PR #22; `src/data/apps.mjs` 22; `worker/index.js` 14 |
| [storytold (org)](evidence/storytold-org-survey.md) | Library vs app | Rule 9/10/17 across repos; sweeps to craft-libs; bot "belongs elsewhere" issues | kept | photocraft #21642; org-wide sweeps 10-17, 11-11, 11-25 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Layer rules enforced; library vs app | `xtask layers` and `panel-commands`; AI review files placement follow-ups | kept | `xtask/src/layers.rs`; https://github.com/storytold/photocraft/issues/22343 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Layer rules enforced; building blocks | `xtask layers`; everything is a command | kept | `xtask/src/layers.rs`; rule 14 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Library vs app; checked maps | Explicit app-vs-repin decisions; headless column stale-mark test | kept | #8978; `e74e627a3`; catalog.rs l.706 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Layer rules enforced; generic core; name the owner; caps | arch_guard with counters; anti-hardcoding rule; fixture-identity guard; owner layer per PR; 2000-line cap | kept (caps ratcheted upward) | `scripts/arch/*`; `bbbbfa9909` (rule); `369e8158a3` (guard, in `scripts/arch/arch_guard_policy.toml` since `2f5a4765dd`); `1f317e570a` (owner layer); `a0b1263c78` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Generic core; layer rules enforced; exceptions; cross-repo | Core-neutral guard with shrink-only allowlist; data-access and kiosk guards; cloud-mirror link | kept | `scripts/ci/guard-core-neutral.sh`; `core-neutral-allowlist.txt`; `592d06710` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Vocabulary; knowledge placement | CONTEXT.md "what the term is not"; boundary ADRs; doc taxonomy | kept | `3ff732d59`; `klicker-wiki-maintenance/SKILL.md` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Knowledge placement | Nested CLAUDE.md per module | dropped 2025-08-30 | `2093e4b47` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Layer rules enforced; localise along pipeline | `BattlePackageDependencyTest` with written reason; first divergent tick | kept | BattlePackageDependencyTest.java; conformance/README.md lines 33-39 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Building blocks; enumerate places; partition files | "No visual opinion in Components"; theme-label test; auto-discovery; "Your files" | kept | PROCESS.md l.41-42, 118; #49 `f325d815` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Cross-repo ownership; query the code | Tools served, not shared-edited (edit guard); blast-radius tools | kept | STANDARDS `tools-served-not-shared-edited`; `scripts/session_edit_guard.py` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | One owner per concept; layer rules enforced; localise | OWNERSHIP.md / SERVICE_OWNERSHIP.md; generated DEPS with shrink-only baseline; phase bisect | kept | OWNERSHIP.md; `06b365b16`; CLAUDE.md @HEAD |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Enumerate places; layer rules enforced | One canonical Feature Change Checklist; no-host-alias guard | kept (generator copy removed) | CLAUDE.md:193-216; `fd2124ba1`; #2344 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Name the owner; cross-repo | Boundary Candidates → Commitments → `_Boundary:_` → Violations; route upstream defects | proposed (adopters write once; gqlkit "bypassed at every seam") | `docs/guides/spec-driven.md` lines 9-30; `kiro-impl/SKILL.md` lines 258-260 |
| Method: [BMAD](evidence/methods/bmad-method.md) | Name the owner | Architecture doc, story seam contracts, Boundaries per ticket | proposed (BATbern2 added own module map) | 1de313f1 |
| Method: [CCPM](evidence/methods/ccpm.md) | Partition files | File-scoped layer streams with `conflicts_with` | proposed, not adopted beyond first epics | execute.md@0bcfabb lines 7-153 |
| Method: [GSD](evidence/methods/gsd.md) | Generated/checked maps | Codebase maps with `last_mapped_commit` | proposed (created at onboarding; refresh not observed) | docs/explanation/codebase-drift-gate-design.md@15007d14e |
| Method: [Superpowers](evidence/methods/superpowers.md) | Triage; name the owner | Root-cause tracing; "Split by responsibility, not by technical layer" | proposed (partly) | skills/writing-plans/SKILL.md@22f0b463; systematic-debugging |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Query the code | Documentarian file:line research map per ticket | proposed (vendored unchanged in singlepagestartup, apideck) | `research_codebase.md` @ `99abe673` |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) | Knowledge placement | Nested AGENTS.md per directory | proposed (partly adopted) | `HowToUseSection.tsx@d001185` l.38 |
| Method: [Backpass](evidence/methods/backpass.md) | Knowledge placement | Route instruction to most specific nested file | proposed (partly) | `README.md:738-743` |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | One owner (avoid duplicates) | Implementation log searched before new work | proposed (skipped in most adopters) | PR #200 |
| Method: [Vision](evidence/methods/vision.md) | One owner (product level) | "owns exactly one thing" anatomy | proposed (shape matched widely) | SKILL.md:100-113 |

### P6. Decisions I made do not stick

The record usually exists; it sits off the path the next worker reads, or a second copy goes stale and is taken as authority. Aider-AI/aider's "No Type Hints" rule sits in CONTRIBUTING, which the model never loads,[^12] and in peterjpitcher/the-anchor-management-tools "two separate audits took the stale figure from here as authoritative".[^13] Decision-record folders either stall after a few records or, in agent-heavy repositories, grow to hundreds and then need numbering schemes, indexes and gates. Chapter [06](guide/06-decisions-do-not-stick.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Ruling in instruction file; record store; revisit condition | CLAUDE.md invariants with "do not 'fix' it back"; one immutable ADR with "Revisit if" | kept (invariants); dropped (ADR stalled at one) | CLAUDE.md lines 240–272; `docs/adr/` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Decision as data; reasons in blog posts | per-model settings in `model-settings.yml`; benchmark posts | kept (data); dropped (posts dormant since 2025-05) | `aider/resources/model-settings.yml`; `_posts/` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Per-feature locked decisions; constitution | "Locked Product & UX Decisions"; constitution 1.3.0 | dropped (2026-12-06) | `ce8062d^`; PR #724 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Ruling in instruction file; explicit supersession | owner decisions dated with item id in AGENTS.md; "supersedes" lines in plans | kept | AGENTS.md lines 367-455, 575-613 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Register by id; enforce by check | D1-D5 with rationale; tests cited as rules | kept | plan lines 3508-3557; AGENTS.md@HEAD 333-337 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Record store → ruling in instruction file; negative-results ledger; owner-question queue | JSONL register and ADRs; then AGENTS.md "durable law"; ledger of 1,038 entries; OWNER QUESTION items | changed (register and ADRs dropped 2026-03-18) | docs/decision_register.jsonl; AGENTS.md 301-302; perf-negative-results.md |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Ruling in instruction file; record store | RULE 2 "DO NOT … 'FIX' IT"; 3 ADRs | kept (rules); dropped (ADRs after Feb) | `6e9c7615`; docs/ADR-001..003 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Tell the reviewer; revisit condition; tombstones; check | `.broccoli-accept` "Reverse if"; `removed_names.yaml`; `release.py` guard | kept | `.broccoli-accept`; `_ROADMAP_GUARDED` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Mark who decided; register by id; reopening cost | `[DEFAULTED]`/`[USER]` ratification register; D-ids with reversal cost; grill loop | kept | workflow.md:47-50; RUNBOOK.md:15-38, 985-989 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Register by id; supersession | OWNER-DECISIONS 1–152; STEER-LOG with Supersedes | changed (closed with sprint) | `OWNER-DECISIONS.md`; `aae1d7c93` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Ruling in instruction file; register by id; explicit reversal | dated maintainer decisions in CLAUDE.md, WP D-lists; "(maintainer's decision)" commits | kept (inline); dropped (central decisions.md after ADR-011) | `ebc38b8`; `blueprint/decisions.md` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Mark who decided; record store | memlog "decision by assistant"; AD-1..36 [ADOPTED]; frozen intent | kept | `.memlog.md`; `git grep -l frozen-after-approval` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Record store; inline settled text | one decision record; "Settled for this task"; "Owner decision:" issue comments | dropped (decision record); kept (inline) | `backlog/decisions/decision-1`; issue #684 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Enforce by check; do-not-reopen list | ruleset digest test; HANDOVER "Do not re-ask these" | kept | `test/detection/ruleset-version.test.ts`; #287 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Point of use; tombstones; enforce by check | FNXC comments; tombstone tests; anchor test removed and "Tests Assert Behavior" rule | changed (text-pinning test dropped 06-13) | `1fddc7ace`; AGENTS.md l.220–235 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Record store; explicit reversal | ADR mandatory for choice over alternative; backfill; dated reversal comments in code | kept | AGENTS.md:62-65; `a7dd5d556`; compute.tf:168-180 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Point of use; record store; do-not-reopen map | 577 change tags; ADRs; wayfinder "已记录不再议" | kept (tags, ADRs stale); dropped (wayfinder after one use) | AGENTS.md "Change Annotation Rules"; #217 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Ruling in plan; executors stop at decisions | Non-Negotiables; replan reserved for design decisions | changed (2026-09-11) | `3e2147932`; plan lines 74-105 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Register by id; explicit supersession; point of use | Closed decisions table; superseded rows keep numbers; E-ids in code | changed (ids moved to private tracker 2026-11-16) | `docs/design-rules.md` Parts 8–9 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Design doc key decisions | DESIGN_DOC "Key Design Decisions"; no log | kept (no binding marker) | 50517246 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Mark who decided (quotes); revisit dates; replace in place | `userDecision {quote,date}`; `priorDecisions`; rules `review_on`/`delete_when`; rule P1 | kept (review date passed unacted) | rules.json; ARCHITECTURE-NOW.md@af44312 |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Ruling in instruction file; memory search | "do NOT disable"; memory MCP before research | kept (backend churned) | 4ed4976fb; e66b3048e |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Register by id; supersession; do-not-reopen lists | D01–D17 with Why and supersedes; "do NOT re-derive" | kept (gap May–Jul) | `docs/decisions.md`; next-session.md lines 35, 105, 267 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Mark who decided; do-not-reopen lists | NO UNASKED CHOICES; ASKED/VOTED/UNASKED; model majority vote | kept | `3520a049bc`; #1455 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | One current statement | PRODUCT.md edited in the implementing PR, history in git | kept | 595886c5c (#3983); 8c2ba3bfe (#5132) |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Ruling in instruction file; revisit condition | "record a decision the moment [the owner] gives it"; lock markers; "unless usage approaches limits" | changed (CLAUDE.md shrunk 9 Dec) | `CLAUDE.md` L32, L54; `f52b1d4`, `f67cadb` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Record store; mark who decided | three-part bar; supersede don't delete; flag contradictions in PR; agent decisions are drafts | kept (numbering collides) | CLAUDE.md lines 729-732; ADR-0060, ADR-0070 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Record store; revisit condition | ADRs superseded not rewritten; "settled — do not relitigate without new information" | kept | `engdocs/decisions/2026-07-10-mintlify-docs-overhaul.md` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Principles; memory search | ZFC in CONTRIBUTING; `gt remember`; one decision record | dropped (record deleted 2026-01-11); kept (`gt remember`, reported broken) | `88f784a9`; #4879 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Record store with two-way supersession; point of use | backlog decisions; cited from 9 code/Justfile files | kept (statuses lag) | decision-7/14/26; `rust/Justfile` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Canonical spec decision record | `SPECIFICATION_CONSISTENCY_FIXES.md` CANONICAL | kept (corrupted by sweep) | `6ba7145` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Record store; ruling in instruction file; mark who decided | one-per-file records with rejected argument; dated owner quotes; standing rules; owner account only | changed (records quiet after 10-25) | `design/decisions/README.md`; `design/owner-standing-rules.md` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Record store → register in plan | 4 ADRs; then 100 D-entries with who decided | changed (ADRs dropped) | `SEL4_ABI_FIDELITY_PLAN.md` §3 |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Ruling in instruction file; supersession; permanent ids | dated owner quotes; "Corrected" notes; ADRs (ASP.NET) | kept (ADRs frozen with edition) | `AGENTS.md` line 500; ADR-0005 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Decision queue; one current statement | Beads `decision` type; decisions in commits/issues, never docs | kept | `CONTRIBUTING.md` line 96; gr-u7t0.22 |
| [jlevy/squares](evidence/jlevy-squares.md) | Ruling with reason; decision queue | rule text with date and cost; owner-decision issues | kept (operating rules frozen since 2026-10-22) | operating-rules.md; #543 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Tell the reviewer; revisit condition; central constitution | `.roborev.toml` "do not flag"; "conditions for removing them" | kept (84 lines) | 0ff64fcf (first "do not flag", 2026-02-04), 070db692, f5d8f3c8; docs/README.md |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Tell the reviewer; decision queue; records not recollection | `.greptile/rules.md` with conditions; held tasks; precedents by PR | kept (rules file stagnant); dropped (separate decision object 2026-08-21) | `fbe37e96`; #2728; #9042 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Tell the reviewer; tombstones; vision as precedent | "Settled questions on this branch (do not re-raise)"; retired config key tombstone | kept; dropped (#1135 revalidation, reverted) | AGENTS.md lines 58, 77; #1221 |
| [lraulin/planner](evidence/lraulin-planner.md) | Supersession; promote from memory | delta specs with Supersedes; `Spec:` trailers; memory rules moved into repo | changed (`Spec:` lines in 405 commits Aug → 67 Sep) | `0bea0c62`; `4ab3391f` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Per-change design decisions | OpenSpec design.md D1..D7, "Superseded by" sections | kept (not consolidated) | `openspec/changes/…/proposal.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Register by id; point of use | D-/BK- ids and owner-decision notes in code (361 src files cite an owner decision); owner-decisions file takes precedence | kept (register outside repo) | `owner-decisions-2026-09-05.md`; `57536090e` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Record store; dated amendments | ADRs as source of truth; timestamp names after collisions | changed (naming 2026-09-03) | `docs/adr/README.md` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Executors stop at decisions; promote from memory; check | two-phase porting; normative designs; divergence xfails; memory policy | kept | `feature-porting.md`; `AGENTS.md` @ d7626915 204–245 |
| [rue-language/rue](evidence/rue-language-rue.md) | Record store with validated lifecycle; check; executors stop | `validate-adrs.py`; principle ADRs with tests; agents may not decide | kept | `91a1d392b`; `c4d0194e1`; `629d88cd7` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Record store | 300+ ADRs; link/numbering checker | kept (checker not in CI; collisions) | `5f8111246`; `scripts/check-adr-links.mjs` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Record store with gates; register by id; mark who decided | binding ADR must have CI gate; SAT register; approval-time gate | kept (register private since 2026-11-21); dropped (LLM ADR-compliance workflows 2026-03-19) | ADR-080; `aaf69458`; `0c59f2db`; `a5a8af5d` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Register by id; point of use | founder decisions in issues; reasons in `.gitignore` and DESIGN.md | kept | #5281; `.gitignore` @HEAD |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Point of use (trailers); mark who decided | `Downstream-Reason` trailers; content-hash confirmation stamps | kept (trailers); dropped (stamps 2026-11-01) | `downstream-migrations.md`; `e538fea541` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Permanent ids; supersession | decisions folded into requirement notes; RETIRED.md | kept | spec/RETIRED.md; DEVELOPMENT.md lines 40-47 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Record store; central upstream rules | 34 ADRs; decision logs with Supersedes | changed (logs diluted by auto-generated entries) | `decision-logs/README.md`; `704880b` |
| [smsharma/clax](evidence/smsharma-clax.md) | Do-not-reopen lists; record store with addenda | "do not re-investigate" / "do not re-attempt"; ADRs 0001-0005 | kept | CHANGELOG.md lines 4167, 4233, 4239 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Record store with tests; tell the reviewer | ADR amendments; superseded enforced by tests; Rejected findings kept | kept; changed (reset ruling "ADRs may be challenged") | `test_adr_hygiene_*`; `00-mandate-and-rulings.md` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Central decision repo | rules change only by craft-contrib RFC; rule-mapping table | kept | #2861; #2954 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Tell the reviewer (retrieval) | owner memory with conflicts | kept; dropped (owner directions same day; decision system 2026-11-25); proposed (ADR PR #72) | `d6631f778`, `db99c99ad`; `c27739678` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Executors stop at decisions | `**decision**` roadmap lines waiting for a maintainer | kept | `docs/ROADMAP.md` lines 514–519 |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Record store; revisit condition | one ADR with revisit clause | kept (single instance) | docs/adr/0001…md:41 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Central decision repo; one current statement | RFC process; immutable RFCs then amend in place | changed (immutable dropped 2026-12-06) | `rfcs/0013-amending-rfcs.md` @e58680f^; #107, #108 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Point of use; mark who decided | guards say why (house rule 12 until 2026-11-20; config comments remain); "Not a maintainer decision" on bot output | kept (design doc not updated) | `AGENTS.md` line 71; #7040; house rule 12 `33da2e96ca` to `8048f8ef92` |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Enforce by check | rules enforced by `ui/src/repo.test.ts` | kept (local only) | PR #6 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Rulings in PR closing comments | translation and third-party decisions in PR comments | kept (not consolidated) | https://github.com/storytold/craft-wiki/pull/10; /pull/65 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Record store; decision queue | `docs/decisions.md`; `needs decision` label | dropped (2 entries); kept (391 issues) | `docs/decisions.md` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Record store with dated amendments; revisit condition | ADRs from 2026-11-26 | kept (numbering collision) | `a62068153`, `334067500` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Do-not-reopen (refuted approaches); standing rules | ROADMAP "Standing Rules … survive any goal reshuffle" | kept | ROADMAP lines 123-149 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Record store with cross-repo check; decision queue | binding ADRs; guard scripts; Admin Review column | kept | `guard-adr-taxonomy-drift.sh`; ut-docs#1048 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Record store; do-not-reopen; tell the reviewer | three-part ADR gate; Non-negotiables; wayfinder map | kept (ADRs); dropped (wayfinder 2026-09-21) | `docs/adr/README.md`:10; #5269 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Enforce by check; mark who decided | test settles a design decision; assumptions ledger | kept | PR #2; battle-core-assumptions.md line 7 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Record store (inherited decisions only); decision queue | short ADRs in maintainer's words; "For you to decide" in PRs | kept | `docs/decisions/`; PR #57 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Promote from memory; memory search; mark who decided | rule moved from SETTLED.md to CLAUDE.md; memweave; approval from owner's session only | kept | CLAUDE.md l.248–259, 299–304 |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Enforce by check; ruling in instruction file | standing rule plus enforcing test; append-only records protected | kept | `tests/test_her_model_decides_nothing.py`; `44bee1c22` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Tombstones; do-not-reopen list; revisit condition | "do not re-add"; "Decided against (with blockers)"; consider-later with conditions | kept | CLAUDE.md:37; DEPENDENCIES.md; #4837 |
| Method: [Decision records](evidence/methods/decision-records.md) | Record store with supersession | append-only ADRs, two-way supersede links, status | kept in human-led adopters; changed in agent era (amend in place, or delete per mattpocock PR #1507) | adr-tools src/adr-new:115-120 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Decision log → reasons in standards | `decisions.md` with superseded status | dropped (v1.4.1) | `CHANGELOG.md@e892e61` 228-230 |
| Method: [Beads](evidence/methods/beads.md) | Decision queue | `decision` type, `supersedes` links | prescribed; unused by adopters (0 in four trackers) | methods/beads.md |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Record store with supersession | `backlog/decisions/`, `decision supersede` | changed (author repo 1 record; tldw 253, gematik 25) | [evidence file](evidence/methods/backlog-md.md) adopter table |
| Method: [GSD](evidence/methods/gsd.md) | Register by id; revisit mark | Key Decisions Good/Revisit/Pending; CONTEXT D-NN; coverage gate | partly kept (gate not observed) | gsd-core/templates/project.md@15007d14e |
| Method: [BMAD](evidence/methods/bmad-method.md) | Mark who decided (flags) | dated `Decision:` lines; flagged assumptions | changed (log mechanism changed twice) | CHANGELOG L374, L292, L101 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Inline settled annotations | `(session-settled: …)` "Never re-ask" | unknown | `skills/ce-plan/references/settled-decisions.md` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Principles; per-feature decisions | versioned constitution; research.md | kept (constitution); per-feature decisions not read later | #620 |
| Method: [OpenSpec](evidence/methods/openspec.md), [Kiro-style specs](evidence/methods/kiro-specs.md), [CCPM](evidence/methods/ccpm.md), [Conductor](evidence/methods/conductor.md) | Per-feature decisions | decisions stay in per-feature files (design.md, epic, track spec), archived with the feature where the method archives (OpenSpec, CCPM, Conductor; cc-sdd has no archive step) | changed (some adopters keep decisions in ADRs: Kiro's kolt, CCPM's aegis) | OpenSpec #1980 |
| Method: [Superpowers](evidence/methods/superpowers.md) | Per-feature decisions | spec Approaches; rulings in final chat | kept (spec); dropped in practice (rulings not durable) | #2253 |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Decision log | Roo `decisionLog.md` append-only | changed (agent overwrites; adopters build own) | Roo #21 |
| Method: [Vision](evidence/methods/vision.md) | Principles as precedent | refusals and aligns/resisted tests | kept; interpretations need own record | firstmate `.greptile/rules.md` |
| Method: [Backpass](evidence/methods/backpass.md) | Tell the reviewer (rejections) | remembered rejections | kept (per machine, untracked) | `9e2f0ce`; #24 |

### P7. The product drifts from what I wanted

Checks a machine runs on every change (gates, ratchets, outside-reference suites, per-PR verdicts from a bot or template) persist in the table, while hand-kept intent documents and whole-product audits mostly freeze after a pass. A narrow intent can become a gate: jasperfordesq-ai/Project-NEXUS turned its voice rule into a ceiling that went from 906 cold messages to 161 in 17 commits over two days.[^14] Such checks cover only what can be counted; product feel is still checked by the owner using the product. Chapter [05](guide/05-product-drifts-from-intent.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Whole-product audit | Five agent personas graded the deployed app; P0–P3 checklist | dropped (checklist never updated) | https://github.com/2389-research/orrery/issues/7 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Owner's words verbatim | Human request verbatim in each model commit body | dropped 2024-06-11 | `20f730a67` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Outside reference | Benchmarks/leaderboards measure the central promise | kept (dormant since 2025-10) | `benchmark/README.md` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Owner looks at product | Grill-me plus HTML mockup approval gate before coding | kept (external skill) | external `e2e-sdlc`, rule 01 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Whole-product audit | Verdict Matrix of owner requisites vs codebase | dropped 2026-12-06 | `implementation-plan.md` at `c57feac` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Whole-product audit | Vision crosswalk with measuring stick and owning item | dropped after 2026-09-28 | `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1284-1323 |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Claims at what is verified | External critique turned into claim calibration | kept | `04d5aed28` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Whole-product audit | README promises as 42 goals (43 from 2026-09-06), rescored with fresh evidence | kept (last 2026-11-25) | `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3141-3189 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Machine gate | Core intent as invariant with exact code locations | kept | AGENTS.md lines 407-429 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Whole-product audit | Reality checks vs shipped binary | kept (periodic) | `docs/reality-checks/2026-04-24-mvcc-claims.md`; bd-6hdwo |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Whole-product audit | Recurring reality checks, NO_BEAD gap items | kept | BRIDGE_PLAN:27-99 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Decide which side moves | Parity intent replaced by Rust-authoritative | changed 2026-08-27 | `ae6715e1` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Decide which side moves | Constitution checked against code; principle amended | kept (one amendment) | `f83597648`; `3c1b3e472` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Defend scope | Usage census and test-enforced retirement register | kept | `3cf0639f7` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Whole-product audit | Roadmap alignment verdict per track | dropped (never reassessed) | `d87e548` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Whole-product audit | product.md wired / built-not-wired / not-yet re-audit | changed (not refreshed) | product.md@7122f1e:88-135 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Draft from evidence, owner ratifies | Owner intent reconstructed independent of implementation | kept (one domain) | `OWNER-INTENT-SKO-VUDU.md`; `c05df316e` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Whole-product audit | Dual-model calculation inventory, audit waves, fix lanes | kept (pattern reused) | `calculation-inventory-2026-11-10/master/` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Trace requirements | Repository-wide super-goal checklist with completion gate | dropped (frozen 2026-10-19) | `web/rules/super-goal.md` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Outside reference | Market and independent references before switching models | kept | issue #384 |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Whole-product audit | Roadmap "Fait / Reste" table against strategy | dropped in place (stale since 2026-10-12) | `etc/roadmap.md` §0 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Trace requirements | PRD FR/NFR IDs, FR-to-story and gate tables | kept (5 gates retired) | PRD §11, §11.4 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Owner's words verbatim | Frozen human-intent block in specs and stories (217 `spec-*.md` and 65 story files; 285 `spec-*.md` files exist) | kept (303 files under `_bmad-output/`; 328 repository-wide) | `git grep -l frozen-after-approval 9fd66c6a -- _bmad-output` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Trace requirements | Machine-enforced seals | dropped 2026-11-29 | `0eaa531a` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Reset or restart | Story 6.6 rescoped to PRD; first attempt archived | kept | `sprint-change-proposal-2026-10-09.md`@9fd66c6a |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Acceptance policy | MANIFESTO with guiding questions, read first | kept | `4c1bfedc` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Per-change check | Review compares with acceptance criteria and manifesto | kept | AGENTS.md lines 3-11, 134 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Trace requirements | Spec Kit spec, auditor and gatekeeper; feature rejected | dropped (used once) | `974d7eb7` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Defend scope | "Is it worth building" measurement before building | dropped (used once) | tasks.md T000 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Owner's words verbatim | Original Description, What This Delivers, spec lock | kept | #2129 `8fe122d77`; `c31c15a8c` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Machine gate | Census ratchets driven to zero | kept (line-count variant decayed) | `scripts/lib/lifecycle-column-census-baseline.json` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Acceptance policy | STRATEGY.md anchor | dropped (written once) | `8666c9fdc` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Acceptance policy | Platform constitution with compliance checklist | kept, partly stale | docs/platform-constitution.md |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Whole-product audit | `/verify-spec` live verification; subsystem review | dropped in practice after 2026-09-05 | 7 verification files; `797663aa4` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Draft from evidence, owner ratifies | VISION.md from 114 PRs and 10 owner verdicts | changed (not cited or updated since) | `VISION.md`, `docs/vision-answers.md` @f742a1d |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Whole-product audit | Full scout audit → ledger → issues → batch PR | dropped after one run | `docs/research/2026-08-20-scout-full-audit.md` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Reset or restart | Dated direction resets, non-negotiables, V2 restart | kept | `c5e7414d7` lines 6704-6750; `c4e73a5f9` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Outside reference | Exact / Slug-native / unsupported-deferred per change | kept | `AGENTS.md` lines 7-10 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Per-change check | Issue triage against named values | changed (unclear after Oct) | https://github.com/abdelrahmannasr/yadflow/issues/343 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Outside reference | Human-written tests and builds as the encoding of intent | dropped (ended with the run) | 07ab8104 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Whole-product audit | Agent audit and removal of reward hacks | dropped (one-off) | 4df6dddf |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Owner looks at product | Draw, approve, board element checklist and parity gate | kept (early boards stale) | `244390b18` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Draft from evidence | User decision logic reverse-engineered from conversations | kept | `f1b47120d` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Acceptance policy | PRD standard linking to specs | proposed (template only, no PRDs) | docs/prd/README.md |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Whole-product audit | Multi-agent audits with adversarial cross-checkers | kept | `docs/admin-workflow-audit-2026-07.md` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Claims at what is verified | Delete fabrications rather than correct them | kept | next-session.md line 122 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Outside reference | Fidelity gate AT BAR / DEBT / UNMEASURED / WAIVED | dropped (frozen with the campaign) | `fidelity_bar_gate.py` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Decide which side moves | RULE 5 differentiability never traded for fidelity | kept | CLAUDE.md RULE 5 (user 2026-10-20) |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Acceptance policy | VISION.md align/resist test | kept (unchanged since 2026-11-08) | fba030ea8 (#603) |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Whole-product audit | Weekly exploratory QA from PRODUCT.md sections | proposed (built, off, 0 issues) | 689f7fa4c (#5022) |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Outside reference | Numeric gate against legacy actuals | dropped (one-off) | PR #28, #29 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Trace requirements | Principles audit matrix closed row by row | kept | `dev-docs/AGENT_PRINCIPLES_AUDIT.md` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Trace requirements | EARS rows ticked by merge; "Unaligned" roadmap lane | kept | ADR-0039; ADR-0035 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Acceptance policy | Charter with lint-enforced boundary | kept | `engdocs/PROJECT_CHARTER.md`; `.golangci.yml` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Defend scope | Removal of features outside "stay small" | kept | `83ae11050`, `4fa0866fc` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Trace requirements | PRD → aligned plan → Beads items with prd-align rounds | kept (self-use thin) | mol-idea-to-plan.formula.toml |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Trace requirements | New rule paired with audit task; standards matrix | kept (audits are snapshots) | 5f2d4f57; d7098a98 |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Defend scope | Freeze and reduce components | kept | PR #90; TASK-503 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Whole-product audit | Plan mode compares specs with src | dropped at release | `PROMPT-plan.md`@abd1dd2 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Machine gate | Owner rule → check → shrinking exception list | kept (103 → 79 on 2026-11-06, → 13 on 2026-12-07) | `tools/check-special-layers.mjs` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Owner looks at product | Owner-only signed screenshot approval | kept | `visual-review-approvals/` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Whole-product audit | App-coverage map from user research | proposed (new; generator not committed) | 1788152e67 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Owner looks at product (simulated) | Design studio with criteria written before study | dropped (dormant since ~11-06) | `.claude/skills/design-studio/SKILL.md` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Decide which side moves | Implement-the-improvement rule | kept | `81b5f881f` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Machine gate | seL4 conformance table in Lean checked against kernel | kept | `8b84054dd` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Machine gate | Dated intent doc plus gate (adults-only, voice) | kept | `docs/PRODUCT-AUDIENCE.md`, `docs/VOICE-AND-TONE.md`, `1e9b82960` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Trace requirements | Frozen-denominator journey ledger | changed (ASP.NET historical; mobile in use) | `JOURNEY_CERTIFICATION_LEDGER.md` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Defend scope | Won't-do closures with reasons, including 11 of 23 model-proposed UX items | kept (19) | gr-74, gr-81, gr-83 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Claims at what is verified | Remove advertised features with no process behind them | kept | `55682aee` |
| [jlevy/squares](evidence/jlevy-squares.md) | Acceptance policy | Operating principles and pre-registered hypotheses | changed (intent docs not revised after 2026-10-13) | README "The Autonomous Work Loop" |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Whole-product audit | Roadmap issues with "What works today" read against a sha | kept | #2553 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Acceptance policy | PRODUCT.md UI intent with anti-references | dropped (unmaintained, unreferenced) | 9cc39bde |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Acceptance policy | VISION.md with aligns/resisted lists | kept (amended twice) | `74230fcd` (#1997), `90cd351a` (#5001) |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Per-change check | Triage of every thread against each VISION rule | kept | issues #106, #9051; PR #9053 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Owner's words verbatim | "Captain's intent" section in briefs as acceptance criteria | kept | AGENTS.md lines 393-395 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Whole-product audit | Outsider's 100-PR drift review | one-off | https://github.com/kunchenguid/firstmate/issues/4873 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Per-change check | VISION verdict per rule on every issue and PR | kept | issue #1894 comment |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Owner's words verbatim | Pipeline intent step: request as acceptance criteria | kept | PR #1198 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Acceptance policy | Up-front spec file | dropped 04-11 | `specs/technical-spec.md` |
| [lraulin/planner](evidence/lraulin-planner.md) | Outside reference | Reference packs as oracle; divergence stated in spec | kept | AGENTS.md:24-58 |
| [lraulin/planner](evidence/lraulin-planner.md) | Whole-product audit | Overnight check that as-built matches recent specs | dropped (after 22 nights) | `overnight/SKILL.md`:49-51 |
| [lraulin/planner](evidence/lraulin-planner.md) | Acceptance policy | mission.md | changed (not updated since 2026-08-03) | `agent-os/product/mission.md` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Draft from evidence | Brownfield as-built specs, gaps → issues | dropped 2026-04-15 (outputs migrated) | `5c45a0a9`, `17d5228a` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Defend scope | Built-then-deleted workflow engine | done | `openspec/changes/archive/2026-04-16-remove-workflows/proposal.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Machine gate | Ratchet baselines that may only fall | kept | `tests/guards/*.baseline.json` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Per-change check | Business Rules Auditor in a multi-agent review | changed (sporadic) | `.claude/skills/fix-function/SKILL.md`@506e2c783^ |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Outside reference | test262 as definition of done; "Plan to the spec, not to the test" | kept | `test262-pass.txt`; plan.md line 70 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Outside reference | Broader oracles (npm libraries, TypeScript suite) | kept | https://github.com/pmatos/jsse/issues/1214 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Outside reference | Compatibility target with exactly two divergence levers | kept | `claude-notes/instructions/q1-feature-porting.md` @ d7626915 |
| [rue-language/rue](evidence/rue-language-rue.md) | Whole-product audit | Recurring spec-audit workflow (drift lens) | changed (no run visible after 2026-07-03) | `2a182fd41` |
| [rue-language/rue](evidence/rue-language-rue.md) | Machine gate | Normative spec with 100% focused-test coverage gate | kept | `cbadacffb` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Claims at what is verified | Claims audit by measurement; shipped-vs-aspirational banners | changed (one-shot; partly propagated) | `docs/reviews/intelligence-system-audit-2026-05-29.md`; `a03f6f6ed` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Owner's words verbatim | Verbatim dated directives; domain-expert decision register | kept (private since 2026-11-21) | `.claude/rules/sat-ground-truth.md`; `0c59f2db` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Outside reference | Feature-parity matrices against reference products | dropped (SAT) / changed (OT-Thing annotated) | `backlog/docs/sat-feature-completeness-matrix.md` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Machine gate | Approved design book with sync and ratchet tests | kept | DESIGN.md; #4506 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Claims at what is verified | Release-note probes checked in the release binary | kept | check-release-probes.sh |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Whole-product audit | Code-path → intent reconciliation ledger per commit | changed (optional 2026-11-01; stopped 2026-10-22) | `e538fea541` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Acceptance policy | Content-hash confirmation stamps on intent docs | dropped 2026-11-01 | `document-confirmation.md` history |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Per-change check | Rule-by-rule Vision check and contract class in PR template | kept (69% of merged PRs) | .github/pull_request_template.md lines 35-62; #1479 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Owner's words verbatim | Intent as the acceptance contract; only its owner widens it | kept | DEVELOPMENT.md §8 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Trace requirements | LLM obligation extraction; uncovered means fail | kept (light lane) | `scripts/sc/_obligations_guard.py` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Trace requirements | Semantic delivery topology from design to delivery | proposed (schemas only) | ADR-0038 |
| [smsharma/clax](evidence/smsharma-clax.md) | Whole-product audit | Audit product against written accuracy targets; file divergences | kept | https://github.com/smsharma/clax/issues/44 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Trace requirements | Acceptance matrix; "No-op passable?" column | kept | `kitty-specs/*/acceptance-matrix.json` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Trace requirements | Product Promises bound to BDD scenarios | changed (thin: 2 pages, 0/41 ratified) | ADR 2026-10-13-1 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Reset or restart | Wayfinder intent/invariant repository | proposed (newly founded) | `20-closure.md` decisions 11-13 |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Whole-product audit | Doc-says vs reality audit with acceptance per item | dropped (deleted as stale) | `b68fe3c563`, #1947 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Per-change check | PR reviewed against issue's promises; plan departures listed | kept | PR #1686 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Per-change check | Owner directions checked on every PR | dropped the same day | `d6631f778`, `db99c99ad` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Machine gate | Headless-parity table enforced by tests | kept | `crates/ui-egui/tests/headless_parity.rs` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Defend scope | Parked list with reasons; wide PRs cut into roadmap lines | kept | `4872ec9a`; PR #416 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Claims at what is verified | `headless:` column starting `unknown`; no overclaiming | kept | RFC-0052 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Per-change check | AI reviewer checks PR-body claims against code | kept | PR #3979, #5715 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Trace requirements | Parity roll-up of app roadmaps | decided-not-adopted (fork only) | PR #16, #21 |
| [storytold (org survey)](evidence/storytold-org-survey.md) | Outside reference | Target-app parity docs; non-parity / scope labels | kept in 13 apps, not in later ones | filmcraft `3ad5a593`; gridcraft ROADMAP.md |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Outside reference | Clean-room split: the agent operating the reference writes only specs | kept | AGENTS.md rule 23 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Outside reference | Scope labels and periodic rescore, lower reading wins | kept | https://github.com/storytold/vectorcraft/issues/11379; /pull/10199 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Outside reference | Feature catalog in code, generated parity checklist; scope labels | kept | crates/engine/src/catalog.rs |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Machine gate | Roadmap table checked against code metadata | kept | `scripts/bench/test-project-rows.mjs` lines 218-296 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Reset or restart | Rewrite with capability gates | kept (rewrite branch) | `refs/pull/17847/head:docs/plan/ROADMAP.md` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Machine gate | Product rules as CI guards | kept | `guard-docs-shots.sh`, `e97ba0bee` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Acceptance policy | Spec Kit constitution | dropped (abandoned, not reconciled) | `.specify/memory/constitution.md` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Acceptance policy | Initiative Goal / Non-goals; versioned roadmap with reviews | changed (used once per initiative) | `795568a4a` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Outside reference | Tick-exact against recordings; refuse rather than guess | kept | `237c29c1` #127 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Reset or restart | Second engine beside the first, then replace | done | PR #42; `8e9e404a` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Reset or restart | Post-mortem of v1 against intent, then restart | done | `docs/LESSONS_LEARNED.md`; `4abf4e8a` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Outside reference | Generated fidelity checklist; every row ticked or justified | kept | `tools/ionic-api.js`; PROCESS.md l.55-57 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Defend scope | Mission with standing test; one-off keep/fix/delete audit | kept (audit run once) | README l.12–25; PR #38 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Machine gate | PRODUCT.md with machine-run verify block and first-run gate | kept | PR #144 |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Trace requirements | Owner evaluation → F-items with pre-stated close check | kept | `3d195ee8e`, `981273c3b` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Claims at what is verified | Claims matrix; no claim without its test | kept | CLAIMS_MATRIX.md; `core/organism/model_validation.py` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Machine gate | Owner's standing rule with enforcing test | kept | `44bee1c22` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Outside reference | Parity harness issues driven to zero during migration | dropped after cutover | #663, `4f497efb9` |
| Method: [Vision](evidence/methods/vision.md) | Acceptance policy; draft from evidence | aligns/resisted test drafted from history and hypotheticals | kept by adopters; text frozen within about 3 to 10 weeks of creation | SKILL.md@acf4d65:59-62 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Trace requirements; decide which side moves | `converge`: code vs spec, intent never rewritten | rarely used (3 of 354) | templates/commands/converge.md |
| Method: [Superpowers](evidence/methods/superpowers.md) | Owner's words; per-change check | Brainstorm intent with approval; spec compliance per branch | kept (specs longest-lived artefact) | `skills/brainstorming/SKILL.md`@22f0b463 |
| Method: [GSD](evidence/methods/gsd.md) | Trace requirements | PROJECT.md Core Value; VERIFICATION.md truths per phase | partly (standing lists rot) | gsd-core/templates/project.md@15007d14e |
| Method: [BMAD](evidence/methods/bmad-method.md) | Trace requirements | Brief → PRD → stories `covers` IDs; epic retrospective | partly | finish-an-epic.md@5b9138e6 |
| Method: [Conductor](evidence/methods/conductor.md) | Per-change check | product.md; per-track Intent Verification | partly | workflow.md:154-158 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Trace requirements | EARS criteria; validate-impl (report not persisted) | partly | `kiro-validate-impl/SKILL.md` |
| Method: [OpenSpec](evidence/methods/openspec.md) | Trace requirements | Proposal = intent; verify is advisory | partly | concepts.md:46,138 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Acceptance policy | Steering product.md; "Alignment with Product Vision" | dropped in use (product.md touched only in its first weeks in all 9; one commit in 5 of 9) | `requirements-template.md` |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Acceptance policy | projectbrief.md as scope source of truth | dropped in use (never compared) | cline_docs @1d37328 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Acceptance policy | STRATEGY.md anchor read by plan and ideate | partly (kept and read, never updated after creation) | PR #614 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Per-change check | mission.md; one alignment question in `/shape-spec` | partly | `shape-spec.md@e892e61` lines 75-90 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Owner's words | Clarifying questions; PRD Goals, Non-Goals, Success Metrics | kept; "Assess Current State" dropped | create-prd.md@efbffaa l.10-29; `efbffaa` |
| Method: [CCPM](evidence/methods/ccpm.md) | Acceptance policy | PRD with success criteria and out-of-scope; no check after | partly | skill/ccpm/references/plan.md@0bcfabb lines 18-52 |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Trace requirements | PRD parsed once into tasks; North Star declined | decided-not-adopted (#152) | README.md@c0c98d36 l.222 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Whole-product audit | PLANNING = gap analysis of specs vs code | kept in magpie with evidence rules | files/PROMPT_plan.md@88d488a; magpie `fdb56da8` |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Owner's words | Desired End State; "What We're NOT Doing" per plan | partly | `create_plan.md` |
| Method: [Decision records](evidence/methods/decision-records.md) | Machine gate | MADR Confirmation section | not used (0 of 81) | MADR template:50-52 |

### P8. The documents say things the code no longer does

Whatever a blocking check covers stays right, and the text next to it drifts. Checks cost something and get demoted: aqm857886159/Nomi made its document gates advisory on 2026-10-01 after they caused 28% of red CI runs,[^15] and in elie222/rakazo drift appeared within days once its feature-map check became a report.[^16] Generated documents, chosen claims pinned by tests, and mechanical link checks are the families most often kept. Chapter [08](guide/08-documents-drift-from-code.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Generate and check | Generated API/graph contracts with byte-compare tests in CI | kept | `contracts/README.md`; test.yml lines 34–41 |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Same-change rule | CLAUDE.md updated with behaviour (28 of 37 commits) | kept; overview sections stale | CLAUDE.md history |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Generate and check | cog blocks in 17 files; `--check` not in CI | kept (manual) | `scripts/update-docs.sh` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Pin claims with tests | Pester tests assert docs and workflows contain required text; reviewer freshness check | kept; text outside the tests is stale; pinning counts proposed | `ClaudeWorkflows.Static.Tests.ps1`; #749 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Separate records / single source | Living `.graph/architecture.md` replaced by one `docs/architecture.md` | dropped then changed | `.graph/architecture.md`; `e7ec3fc` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Pin claims with tests | README claim-freshness contract; contract tests | changed (frozen, J.1) | `99442d938`; `tests/*_contract.rs` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Generate and check; pin claims; label aspirations | docgen "no diff" gate; 30 parity tests; `bv:pending` markers | kept; growing | `tests/e2e/docs_parity_test.go`; `internal/docgen` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Audits | Reality checks with doc reconciliation; README hedge | kept (episodic) | `8185fd865`; bd-6hdwo.3 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Pin claims with tests | `doc_consistency.rs` counts vs live inventory, with mutation self-test | kept | `89eee42d` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Audits | Documentation sweep epics | kept (recurring) | `br-o217s`; `br-4meup`; `75ce13b6` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Pin claims with tests | CI fails when prompt or skill names a missing CLI verb | kept | https://github.com/EmpiricaAI/empirica/pull/352 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Freshness stamps; separate records | 180-day drift test with stale registry `review_by` | kept | `acknowledged-stale.json`; `fb790687e` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Audits; line anchors | Truth passes; code-anchored diagram footer; test-asserted counts | kept; anchors drifting | `3a1eaf7`; `1958882`; docs/diagrams.md:171 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Same-change rule; audits | Rule to validate referenced commands; documentation-parity checkpoints | kept | `documentation-parity-checkpoint.md` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Generate and check | OpenAPI and product-library drift jobs in CI; figures counted by script | kept | `api-contract` job; ADR-005; `scripts/code_stats.py` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Audits | "Correct the stale sections" passes; doc dedup | kept (occasional) | `6e251ca`; `92f8400` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Freshness stamps; pin claims | SHA-256 pinned planning artefacts; tier-1 doc contract tests; compatibility copies | kept | migration record; `spec-gh-29195132839-fix-tier-1-doc-contracts.md` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Same-change rule; verify live | ACs name docs; "Report stale instructions"; no doc CI | kept | BACK-895 AC 3; AGENTS.md lines 15-17 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Generate and check; volatile facts out | Generated tables pinned by tests; "Do not repeat generated values in prose" | kept | `test/config/config-reference.test.ts`; `.claude/rules/docs.md` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Reference checks | `docs:links` script | kept but run by hand only | `test/ci/checkLinks.test.ts` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Pin claims with tests | AGENTS.md link invariants; three-docs-together check; docs index test | kept | `scripts/__tests__/agents-md-invariants.test.mjs`; `check-prerebase-inert.mjs` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Facts in code | FNXC dated intent comments with future-date gate | kept; gate defects | `e89a9aa5a`; `scripts/check-fnxc-future-dates.mjs`; #3284 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Pin claims with tests | `.doc-claims.yaml` prose-to-config gate (4 → 38 → 35 claims) | kept | `a56712cf0`; `ede4d879c` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Reference checks | Link and path gates, nightly dead-link scan | kept | scripts/ci/*; dead-links.yaml |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Freshness stamps | `lastVerified` front matter | changed (decaying, unread) | website front matter |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Pin claims with tests | README contract test (versions, links, zh/en parity) | kept; roadmap not covered | `tests/unit/readme-contract.test.ts`; #299 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Single source | Two instruction files collapsed to AGENTS.md | changed | #428 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Reference checks; generate | Agent-run link checks on plan set; Bazel-regenerated fixtures | kept | `3e2147932`; `fixture.toml` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Generate and check | Marker blocks from one source with disagreement tests; GATES.md test | kept | `scripts/agent-guide.mjs`; `cli/test-checks.mjs` 8735 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Audits | Dedicated docs role with audit log | frozen | `ideas/docs_verified_2026_01_29.txt` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Generate and check; single source | AGENTS.md generated from CLAUDE.md with sync gate | kept | `70e1a7b55` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Pin claims / reference checks | Blocking doc gates (index, status, ledger) | changed (advisory 2026-10-01; bot repair unmerged) | `3bf56a2bd`; #1421 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Line anchors | ARCHITECTURE-NOW `file:line` anchors | kept; drifting, unchecked | `docs/ARCHITECTURE-NOW.md`@af44312 |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Facts in code; reference checks | Spec-linked docs, WWL docstring ratchet | changed (specs unedited after June; baseline stopped draining) | `391668777`; `b409c4237`; `275b84ab1` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Audits | Reconcile-drifted-docs PRs | kept (recurring) | `275b84ab1` (#847); `6cf1d8292` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Audits; separate records; verify live | Staleness sweeps; SUPERSEDED banners; "Re-read … live" | kept; sweeps lapsed after July (last `3040f76`, 2026-07-31) | `cb19c27`; next-session.md line 82 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Line anchors; volatile facts out | Citation gate with re-anchoring; "Prose is pointer, never citable fact" | kept (356 re-anchor commits) | `7f505799b6`; CLAUDE.md lines 250–251 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Audits | Docs truth sweep | kept (occasional) | PR #2774; #2775–#2785 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Pin claims with tests | Feature-map check | changed (blocking → report; drift followed) | `130397e50` (#7246) |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Volatile facts out | DESIGN.md "Values live in code" | kept | DESIGN.md |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Separate records; verify live; audits | "True when written"; "Verify live, never recite"; reconciliation passes | kept | `CLAUDE.md` L21; `a24891e` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Reference checks; freshness stamps | `docs:check` for user docs; `updated:` stamps; quarterly audit ticket | kept (user docs only) | `scripts/check-docs.ts`; `docs-quarterly-audit.yml` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Generate and check; reference checks | docsync tests; generated CLI docs with autofix bot | kept | `test/docsync/`; `docs-autofix.yml` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Separate records; freshness stamps | Docs pinned to the release; `Last reviewed:` tied to source files | kept | `engdocs/decisions/2026-07-17-docs-release-pin.md`; `DOC_INVENTORY.md` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Single source; audits | Duplicate sources removed with CI guard; doc audits | kept | PR #1824; `96002195` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Facts in code; generate and check | Guide embedded in binary and tested; generated traceability; `just agents-map` | kept | `rust/ti-cli/src/error.rs:878-893`; `7a9bd3ec` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Verify live | Plan mode told the plan "may be incorrect"; docs deleted | dropped at release | `PROMPT-plan.md`@abd1dd2 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Separate records | "Status: historical record" banners (56 files) | kept | `59b07a0936` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Reference checks; generate | lychee weekly link checks; API reports checked in CI | kept | `links-weekly.yml`; `graphty-element/api/` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Audits | One-day AI review sweep, 450 issues | one-off | #7081; #6924 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Pin claims with tests | Documentation gates (docs sync, citations, mirror, links) | dropped (2026-02-28, re-added, dropped 2026-10-05) | `6630c7d44`; `be256a6ec`; `852f56cb1` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Generate and check | Version-site sync (35 sites); generated codebase map with refresh PR | kept | `scripts/version_locations.sh`; `codebase_map_sync.yml` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Single source | AGENTS.md as pointer after mirror, symlink, generator | changed | `5ab2d4153` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Freshness stamps | "Last reviewed" max 180 days; help article → source sha staleness check | kept (43 of 318 mapped) | `docs/DOCUMENTATION.md`; `2c80a079d` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Pin claims with tests | Score markers, migration count, stale-phrase blocklist | kept (excludes AGENTS.md, CLAUDE.md) | `scripts/check-doc-scores.mjs`; `check-docs-hygiene.mjs` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Audits → pin claims | Two full audits, then doc linter with doc-to-code references | changed (audit → linter) | `637400c6`; gr-has0; `scripts/check-docs-style.js` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Volatile facts out; same-change rule | No line numbers, dates or copied figures; code-area→doc map | kept | `CONTRIBUTING.md` lines 109-145 |
| [jlevy/squares](evidence/jlevy-squares.md) | Generate and check; label aspirations | Generated views compared in gate; `check_synopsis`, `check_readme`; `[checked]`/`[convention]` tags | kept | `check_generated_markdown.py`; conventions.md §9–11 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Reference checks; facts in code | `make docs-check`; README commands vs release `--help` | kept | `scripts/check-docs.sh`; `c6d42157` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Separate records; label aspirations | Living vs historical docs; "Not in the latest release yet" | kept | docs/README.md lines 48–105 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Same-change rule | Changelog fragments per PR | kept, unenforced; violated | `5ebd5f34`; `ea40eace` |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Same-change (pipeline step) | Document step on every PR | kept | `.no-mistakes.yaml`; 1,572 commit lines |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Separate records; facts in code | Dated verification records; mechanics in script headers | kept | `docs/verification/`; #994 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Pin claims with tests | Source-grep tests pinning instruction text | dropped 2026-07-29 | #619; `a2d5f264` (#1282) |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Generate and check; pin claims | `skill-check`; generated-file guard; phrase-pinning tests | kept | Makefile line 99; `internal/cli/axi_guidance_test.go` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Same-change (pipeline step) | Document step, narrowed after doc commits in 90 of 121 PRs | changed | `48bd29f6` (#444) |
| [lraulin/planner](evidence/lraulin-planner.md) | Volatile facts out | Counts and versions removed from prose | kept (one miss) | `d6c6f398`; `061b8d1f` |
| [lraulin/planner](evidence/lraulin-planner.md) | Generate and check | Generated agent API doc; `--check` not wired | kept, unwired | `docs/agent-api.md`; `package.json`:18 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Pin claims with tests | Three-tier trace dictionary drift tests | kept; its README path drifted | `docs/traces/README.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Pin claims with tests | Doc-bound guard (doc list = code exports, both directions) | kept | `tests/guards/status-map-docs.test.ts` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Volatile facts out | Volatile counts and dated status lines removed; recount command embedded | kept | `eef968ec0` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Generate and check | Generated README progress table | dropped 2026-04-17 | `a499a46c`; `063d7ea2` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Volatile facts out | Delete volatile facts instead of maintaining them | kept | PR #572 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Pin claims with tests; label aspirations | xtask lints tying error docs and pins; known verify/CI drift tracked as strands | kept | `crates/xtask/src/lint/`; AGENTS.md lines 629–638 |
| [rue-language/rue](evidence/rue-language-rue.md) | Generate and check; reference checks | Compiled tutorial fences; generated indexes; doc-link gate under `docs/` | kept | `96d959127`; `91a1d392b` |
| [rue-language/rue](evidence/rue-language-rue.md) | Separate records; facts in code | current/historical notes; purges; "comments are source of truth" | kept | `22845d780`; AGENTS.md:249 |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Pin claims with tests (ratchet) | Monotone-decreasing baselines of skill→CLI/MCP references | kept; counts falling | `verification/*baseline.json`; `44675e8fd` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Reference checks | ADR link checker | kept, not in CI | `scripts/check-adr-links.mjs` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Pin claims with tests; single source | ADR list = frontmatter test; AGENT-CORE identity test; generated manual; MQTT counts | kept | `tests/test_adr_governance.py`; `tests/test_agent_core_block.py` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Verify live / precedence | "CLAUDE.md wins"; other files left stale | kept | core block |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Generate and check; line anchors | Generated settings map; "Bible Rot" re-verification; cited-symbol check | kept (scripts partly hidden) | `reference/settings-map.md`; 962b4e27 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Reference checks | Weekly CI drift workflow | changed (moved into fast-checks.sh; weekly removed 2026-10-13) | #3734; #3729 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Single source | Duplicate-sentence lint and adapter test | kept, local only; suite red | `tools/agents/duplicate-sentences.ts`; `e538fea541` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Volatile facts out; same-change step | Symbols not line numbers; `no-mistakes(document)` rounds | kept; 331 line citations remain | #1418; spec/CONV-conventions.md |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Freshness stamps (hash) | Hash-based overlay/task drift baseline; hash-bound knowledge catalog | kept (38 refresh-only commits) | `_index.md`; ADR-0035 |
| [smsharma/clax](evidence/smsharma-clax.md) | Separate records | Stale passages marked, not rewritten; measured numbers with job IDs | kept | PR #24; `4616910` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Pin claims with tests | Doc-claim guard tests with non-vacuity (58 test files read AGENTS.md) | kept | `tests/architectural/test_status_path_ordering_claims.py` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Freshness stamps | `updated:` required; CLI-reference freshness checks | kept | `scripts/docs/check_*_freshness.py` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Single source; precedence | Hash-checked shared block; "this file wins" | kept; copy stale | `house-rules.yml`; `AGENTS.md@435fd57` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Generate and check | Generated doc blocks checked by `pnpm check` | kept; prose unchecked | `scripts/gen-docs.ts`; `6fbfa8394` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Audits (bot) | Bot doc-drift findings | changed ("wording" excluded from 2026-12-07) | #855 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Generate and check; pin claims | `tools --check`, `schemas --check`; duplicate-STATUS-row check; README claim test | kept | `xtask/src/main.rs` lines 72–74; `850a7062` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Single source (hash) | Shared block hash check in CI across repos | kept (cannot detect staleness) | `actions/house-rules/house_rules.py` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Same-change rule | README updated in same commit (40%) | kept; drifts | 178/449 commits |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Single source (hash); pin claims | Hash-pinned copies; parity "yes" requires registry id | kept; downstream copies stale | RFC-0072 §5-6; RFC-0052 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Generate and check; audits (bot) | Components index freshness test; AI reviewer files doc issues | kept (index); contract-api unchecked | `crates/ui/tests/it/components_index.rs`; #6834 |
| [storytold/craft-pr-review-tool](evidence/storytold-craft-pr-review-tool.md) | Single source (hash) | House-rules blocks plus check | proposed; PR closed unmerged 2026-11-24 (superseded by RFC-0072 PR #3, still open) | https://github.com/storytold/craft-pr-review-tool/pull/2 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Single source; same-change rule | "Three copies" rule; docs in same PR | kept; held (one miss) | CLAUDE.md; PR #10 |
| [storytold/craft-skills](evidence/storytold-craft-skills.md) | Single source (hash) | Copied block between hash markers, no workflow | kept; stale | `AGENTS.md` line 1 at `1412c55` |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Audits; pin claims | "Correct against the code" passes; build-time errors enforce README rules | kept (ad hoc) | PRs #12, #13, #27–#31; `src/data/apps.mjs` |
| [storytold/crafthub](evidence/storytold-crafthub.md) | Single source (hash) | Copied block, no workflow | kept; stale | `AGENTS.md` line 1 at `72366b7` |
| [storytold/.github](evidence/storytold-dotgithub.md) | Single source | Template declared a copy of a standard | kept; process reference stale (inferred) | README.md line 5 |
| [storytold (org survey)](evidence/storytold-org-survey.md) | Single source (hash) | Copy byte-identical to some version of the standard | kept; 0 of 36 current | `.github/workflows/house-rules.yml` |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Generate and check; freshness stamps | Generated scorecard `--check`; `verified: <version>` asked | kept; status rows asserted not computed | `xtask/src/scorecard.rs` |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Generate and check | `ui-commands --check`; doc-test lint step | kept | `3f26409d4a`; `9c11c47f75` |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Same-change rule | Update every tracking doc in the same PR | changed ("rows they touch") | `2b48392c36` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Same-change rule | Every PR updates progress docs and status lines | dropped 2026-11-20 | `49171f117` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Generate and check | Generated parity checklist; ratchet floor | kept unchecked; ratchet abandoned in practice | `29e978d6d`; catalog.rs l.701 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Pin claims; generate | Roadmap rows vs code metadata test; README by script; inventory | kept; inventory unchecked; bot refresh paused 2026-08-25 | `scripts/bench/test-project-rows.mjs`; `153b25adb3` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Separate records (inverse) | "Delete or rewrite stale notes instead of appending" | kept | `8491a57d99` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Generate and check; reference checks | Hashed screenshot freshness; README link guard; weekly drift bot | kept (high churn) | `guard-docs-shots.sh`; #2056 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Same-change rule; volatile facts out | "Reality wins" same-PR rule; `path:Symbol`; verified labels | kept | `klicker-wiki-maintenance/SKILL.md` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Audits | Claim re-verification ticket | used once (#5270 completed 2026-07-31); wayfinder map closed 2026-09-21 | #5270 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Reference checks | `check:agents-md` | kept, warn-only | `util/check-agents-md.mjs` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Same-change rule; facts in code; reference checks | Docs in same PR (57%); notes on classes; `mkdocs --strict` | kept | PR #39; `5468f1b3` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Audits | Doc sweeps after a phase | kept (occasional) | `1e8354e3` (#761); `4f899a83` (#805) |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Label aspirations; precedence | CLAUDE.md "states only what exists"; "PROCESS wins" | kept | CLAUDE.md rule 7; swarm-brief l.186 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Pin claims with tests (baseline) | `doc_claims.py` fails on new missing paths/recipes; generated SKILLS.md test | kept (78 exceptions) | `bench/doc-claims-baseline.txt` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Verify live | "Trust symptoms over HANDOFF"; `verify-handoff-claims` skill | kept | `bede6b1` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Pin claims with tests | doc-drift (baseline 0), product-facts, claim-constants gates | kept (local) | `tools/lint_doc_drift.py`; `0feb0cb73` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Separate records; audits | DOC_STATUS categories; six reconciliation passes | kept | `docs/DOC_STATUS.md`; `6e1b0cb38`; `a232e2db0` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Pin claims with tests | Drift gates with reasoned allowlists; b4push↔CI and manifest↔workflow meta-gates | kept | `check-b4push-ci-parity.mjs`; `.required-checks-manifest` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Volatile facts out; audits | Skills point at scripts; prose map retired; 8-reader corpus audit | kept | `a1d8c96d1`; #3086 |
| Method: [Agent OS](evidence/methods/agent-os.md) | None | No drift check; shape-spec copies standards | proposed (by users; no maintainer reply) | Discussions #329, #331 |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) | None | "Treat as living documentation" | proposed, no mechanism | `AGENTS.md@d001185` |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | None | Drift detection proposed | proposed (BACK-438 `To Do`) | https://github.com/MrLesk/Backlog.md/issues/556 |
| Method: [Backpass](evidence/methods/backpass.md) | Single source | Warns two full instruction files diverge | proposed | `README.md:698-700` |
| Method: [BMAD](evidence/methods/bmad-method.md) | Same-change rule | "The Ticket Is the Spec"; retro spec reconciliation | proposed; adopters archive with "code wins" | why-bmad-works-this-way.md L56 |
| Method: [CCPM](evidence/methods/ccpm.md) | Same-change step | `/context:update` | dropped in v2 | `af74666` |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Audits; separate records | `ce-compound refresh`, `retire_when`; plans as dated records | proposed; rarely used | #1772; #1503 |
| Method: [Conductor](evidence/methods/conductor.md) | Same-change step | Synchronize docs on track completion | proposed; adopters use sweeps | implement/SKILL.md:94-127 |
| Method: [Decision records](evidence/methods/decision-records.md) | Label aspirations | MADR "Confirmation" | proposed; 0 of 81 filled | MADR template:50-52 |
| Method: [GSD](evidence/methods/gsd.md) | Freshness stamps; generate | `last_mapped_commit` map gate; status derived from disk | proposed; refresh not observed | `137f3fbb9`; codebase-drift-gate-design.md |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Audits | Steering Sync mode; doc tasks excluded | proposed; exclusion causes stale docs | https://github.com/gotalab/cc-sdd/issues/186 |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Freshness stamps | `Last Updated:` headers | dropped 2024-12-23 | cline_docs `c5a8b59` |
| Method: [OpenSpec](evidence/methods/openspec.md) | Same-change step | Archive merges deltas into living specs; optional verify | proposed; often skipped; drift check requested | https://github.com/Fission-AI/OpenSpec/issues/2201 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Verify live; separate records | "Code is the source of truth"; disposable plan | proposed; one adopter added an update beat | magpie `PROMPT_update.md@HEAD` |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Separate records; verify live | Dated snapshots with `git_commit`; fresh research | proposed; frontmatter stale in adopters | `research_codebase.md` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Generate | Regeneration claimed to keep docs in sync | changed (docs concede no reconcile) | docs/how-to/evolving-specs.md:40 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Same-change step | `refresh-tasks` against requirements | proposed; no adopter use found | `src/prompts/refresh-tasks.ts` |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Pin claims with tests | Help-text sync tests in its own repo | kept (own repo only) | #1595; #1597 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Generate and check | CI fails if SKILL.md drifts from generator | kept (own repo only) | AGENTS.md line 79 |
| Method: [Vision](evidence/methods/vision.md) | Audits | Delta mode re-mines history | proposed; no re-run found | SKILL.md:141-145 |

### P9. Work is the wrong size, duplicated, or lost on the way in

Changes to the shape of the data (per-item fragments, per-PR files, ID schemes) held where prose rules did not: pmatos/jsse took its pass count out of the README after measuring that "any two concurrent PRs conflict on that line 100% of the time".[^17] Size limits held where a machine enforced them on unattended work; quarto-dev/q2's nightly autofix admits only small, unambiguous issues, and 58 of its 60 `autofix` PRs were merged.[^18] Elaborate claim and coordination schemes tend to be simplified away once their bookkeeping dominates. Chapter [12](guide/12-work-badly-sized-or-handed-out.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | reviewable unit; brief/handback | stacked numbered PRs with per-PR plans; fresh implementer per task | kept | PRs #120-#123; `docs/superpowers/plans/*` |
| [2389-research/orrery](evidence/2389-research-orrery.md) | unattended bot | `jiffy:run` issue bot | dropped | https://github.com/2389-research/orrery/issues/112 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | size cap; intake gate | one small commit per request; "discuss … in a GitHub issue" for big changes | kept | CONTRIBUTING.md line 30 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | size cap; dependency order | "under two hours" subtasks; lowest open subtask; one story at a time | dropped (pipeline abandoned 2026-09-03) | `subtask.yml`; `653dd41`; `c57feac` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | shared checkout; claims; dedupe check | reservations, no branches; audit index; stale-item reaper | changed (audit index abandoned after 2026-10-17) | `572406e18`; `04b9d2af2`; `df1caf3d5` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | partition | "zero file overlap"; impl+proof item pairs; reservations | kept | AGENTS.md lines 452-504 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | claims; shared checkout | committed claims with exclusive push lock; no worktrees | kept (lock added 2026-11-27; worktrees banned 2026-12-03) | `14e90e7ad`; `61085eb83` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | dependency order; shared checkout | `br ready`, reservations via product; worktrees banned | kept | AGENTS.md:74-81; `d80f98d5` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | session hand-off; model routing | HANDOFF md between models; tiered `/agent-pipeline` | dropped (handoffs 2025-12); kept (pipeline, opt-in) | `6f6809fa2`; `agent-pipeline/SKILL.md` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | partition; coordinator | slices with owned files and tier; single cargo owner; leaf slices never commit | kept | `slices.json`; fe-qa-pass/SKILL.md:16 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | brief/handback; claims; routing | staffing table, six-field ticket, leases with baseline hashes | changed (sprint mode largely unused) | `mise-en-place.md`; CODEX-LEASES.json |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | landing; session hand-off | merge order in PR bodies; combine stacks into one PR; tracking issue | kept | #472; #476; https://github.com/HadrienT/quant-modeling/issues/217 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | bounded attempts | 3 review cycles, 2 dev attempts, 2M tokens, 180 min | kept | `.bmad-loop/policy.toml` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | reviewable unit; intake gate; collision-free IDs | refuse giant PRs; issue-first; ID allocator with lock | kept | `eeb77bb3`; `7be17167`; `0367215d` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | coordinator; unattended bot | TPM skill; cc/amp bake-off | dropped | `fd20f714`; PRs #344-#353 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | partition; reviewable unit | Spec Kit rounds of disjoint slices; issue loop, one commit per issue, stacked bundle PRs | changed (batch plans abandoned; Spec Kit used once) | PLAN-improvements-batch2.md; PR #420 |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | isolation; claims; landing | worktree per card; PR file-claim blocker; merge order; auto task splitting | changed (claim blocker dropped after 2 days; splitting dropped) | `1e7f510ee`; `eb3eeb887`; #2342 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | isolation; size cap; unattended bot | worktree per task after wrong-PR incident; factory `modified_lines < 21` | kept | `cf8ed6a9b`; #2738 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | dependency order; in-flight check; brief | T-tickets "Blocked by"; `gh pr list --head` before PR; fact into AGENTS.md | kept | #412; `986dcd9` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | size cap; calibrate; partition | file allowlists and growth caps; design checkpoint inside packet | changed (2026-09-14) | `09be5c36d`; `SKILL.md` lines 44-47, 55 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | size cap; claims; isolation | ≤3 files enforced by `yad commit`; claims as advice; worktree per epic | kept | `cli/commit.mjs` line 100; PR #763 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | claims; bounded attempts | lock files per task; 2-hour sweep | dropped (ended with run) | `a28ff299`; `002201a4`; `64e99bd8` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | brief; concurrency cap; coordinator; routing | brief-gate hook; ~3 sessions; one coordinator; effort per task | kept (Codex delivery ledger written on one day only) | `dispatch-brief-gate.sh` (`a5a22248c`); CLAUDE.md at `cb4076b2e` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | size cap; isolation; concurrency | one file per commit; worktree per subagent; sequential over fan-out | changed (fan-out reduced after #573) | CLAUDE.md L23; PM_INSTRUCTIONS.md line 151 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | size cap; session sizing; session hand-off | 10-file cap per PR; 80% context hand-off; next-session prompts | changed (cap broken) | CONTRIBUTING.md line 68; `.github/PULL_REQUEST_TEMPLATE.md` line 30; `4e065e5`; `23f841f` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | landing; reviewable unit; concurrency | merge one at a time and verify; one PR one finished unit; one lane per iteration | kept (second loss 2026-10-26 anyway) | `CONTRIBUTING.md`; `8e76f1fc5d`; #2222 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | size cap; shared files; isolation | size labels; feature map removed; worktree script | kept | `ed9a3266c`; #4776; `scripts/setup-worktree.mjs` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | reviewable unit; session hand-off | one task = branch = PR; RESUME STATE block | kept (vendor handoffs, `agent-task` issues dropped) | `AGENTS.md` rule 5; `30f3c34` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | size cap; session sizing; claims | >10 actions = two tickets; fresh session per ticket; assignee is claim | kept (hourly bot idle; Task Master, Beads dropped) | features-prds-tickets.md; `ai-bug-fixer.yml` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | reviewable unit; in-flight check; intake | one layer per PR; prior-art preflight; supersedes-with-credit | kept | `CONTRIBUTING_PR_GUIDELINES.md`; `scripts/pr-preflight.sh` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | coordinator; session sizing; concurrency; bounded attempts | Mayor slings items; context-budget guard; max_polecats; escalate after 15 min | kept | `scripts/guards/context-budget-guard.sh`; `5c9c749a` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | collision-free IDs; partition | tasks only on main; several tasks per branch with change-scoped checks | kept (collisions recur) | `061bf0cc`; `d5aaae5b`; TASK-260 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | size cap; concurrency | batch size and subagent caps in prompt | dropped (numbers removed 2025-09-04) | `87b299d`; `4a050e9` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | calibrate; claims; bounded attempts; concurrency | grouping rubric with metric guardrails; markers; 60-min stop; slot-based concurrency | kept | `design/ci/issue-grouping.md`; `issue-round/SKILL.md` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | landing | Mergify merge queue; golden-local | dropped (2026-10-18; 2026-10-25) | `design/decisions/2026-10-18-golden-local-adopted.md` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | dependency order; reviewable unit; partition | phase number = execution order; one row per PR; partition background agents | kept (heavy renumbering) | `66ee555bc`; `ad40c1b67`; `adadd3987` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | partition; calibrate | owned domains, one migration owner; calibration tranche; precise staging | kept | `ROADMAP.md`; CLAUDE.md line 141 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | dependency order; session hand-off; claims | decision-gate issue; one per session via `bd ready`; handoff issue; unclaim at pause | kept (CAO roles unused) | gr-87j; gr-pkff; `7ae38aea` |
| [jlevy/squares](evidence/jlevy-squares.md) | claims; concurrency; routing; session hand-off | confirmed claims; 3-5 sub-agents; 30-min slices; cross-vendor hand-off | kept (350 in-progress claims, mostly stale) | OR-2, OR-4, OR-6, OR-10, OR-19 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | reviewable unit; intake gate; landing | numbered stacks; open-PR caps; rows not pre-filed; merge queue; changelog fragments | changed (caps 2026-11-12; rows 2026-12-07) | `d9c7e5b9`; `a361f1d6`; #2553 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | concurrency; intake gate | no cap with serialisation criteria; project capacity; operator default | kept | AGENTS.md line 180; #7172 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | in-flight check; intake | existing-PR check; supersede duplicates | kept | https://github.com/kunchenguid/no-mistakes/pull/1585 |
| [lraulin/planner](evidence/lraulin-planner.md) | size cap; session sizing; bounded attempts; shared checkout | "two sentences without 'maybe'"; shaping vs implementation sessions; two abandoned cycles rule; explicit staging | kept | `overnight/SKILL.md`:105-107, 190-194; AGENTS.md:16-19 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | reviewable unit; dependency order | one issue per branch per session; Series/Parallel mode; queue coordinator | kept (Beads dropped) | `5028afaf` #626; `8766e819` #831 |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | partition; coordinator; brief/handback | wave orchestration with exclusive files; agents do not commit; handoff.md | kept | `tasks/handbacks/`; `tasks/claude-code-audit-report.md` l.46 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | session hand-off; bounded attempts; shared files | stage PLAN.md deleted before PR; `wait_for_pr_open`; ADRs by UTC minute | kept | https://github.com/pmatos/jsse/pull/627; /pull/879 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | size cap; claims; session sizing; unattended bot | ≤3 files/≤100 lines nightly gate; claim by branch; PARTIAL hand-off at compaction | kept (epic lanes new) | nightly-issue-sweep SKILL; `scripts/epic-lanes.py` |
| [rue-language/rue](evidence/rue-language-rue.md) | concurrency; partition; in-flight check; brief; bounded attempts | max 4 workers; disjoint crates; check open PRs; `.meta` handback; foreground only | kept | `.claude/workflows/rue-fix-cycle.js`; `9e89ccb97` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | partition; coordinator; size cap | territories; one writer per worktree; integration owner; one change per night | kept (auto-checkpoints dropped 2026-02-11) | `ddd27576c`; LEDGER 2026-11-25 |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | partition; collision-free IDs; coordinator; isolation | machine-wide build lock; duplicate-ID hooks; role powers; worktree per session | kept | `09f8c017`; `78571bc2`; `CLAUDE.md:26` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | partition; isolation | dev-app lock; host slots; merge-order rules | kept (agent-team delegation dropped by 2026-06, per the author) | #3959; `scripts/mac-slots.py` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | size cap; session sizing; partition | size labels, oneshot for xs/small; ~70% hand-off; disjoint dirs for large issues | kept | `30-implement.md` step 7g; #418 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | shared files; session hand-off | fragments + `merge=union`; handoff docs | kept (fragments); dropped (handoff docs frozen) | DEVELOPMENT.md lines 385-428; HANDOFF_COMMIT_READ_PATH.md |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | dependency order; reviewable unit | GDD candidates → coverage matrix → tasks; one branch/PR per task | proposed (Ch3 pipeline not exercised) | `0140473`; `workflow.md` §3 |
| [smsharma/clax](evidence/smsharma-clax.md) | claims; concurrency | `IN PROGRESS (@agent-N)` claims; agent teams | dropped (claims never used); changed (plan-driven teams) | CLAUDE.md lines 257-287; `eb4c437` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | partition; shared files; landing; calibrate | WPs with `owned_files`; fragments + merge queue; smaller missions | kept (SkyKitty fleet dropped) | ADR 2026-11-01-1; Standing Order #8 |
| [storytold/artcraft](evidence/storytold-artcraft.md) | reviewable unit; claims; bounded attempts | one Sonar rule per PR; claim rule 6; stop after two fixes | kept (as rules) | PRs #2803-#2824; `AGENTS.md` rules 6, 8, 36 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | size cap; dependency order; landing | S/M automerge; `Depends on` enforced; one pushing task per item; integration batches | kept | docs/pipeline.md; #453 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | shared files; claims; intake | fragments, notes per branch; roadmap claims → issue comments; wide-PR policy | changed (claims form 2026-11-20) | rule 19; `feb6fd7b`; `bb3209f6` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | claims; in-flight check | claim by comment; search for duplicates | kept (SHOULD) | AGENTS.md rules 5-6; #39 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | claims; shared files; collision-free IDs | 24 h claim expiry; fragments RFC-0017/0044; RFC number = PR number | decided (fragments not adopted: no `progress.d`/`gaps.d` path in any storytold clone) | `standards/claims.md`; RFC-0017; RFC-0076 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | size cap; landing | tool-call sizing ≤150; integration batch queue; `next` branch | kept (`next` dropped 2026-11-26) | `docs/porting.md`; #7165; `930fcb4bae` |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | reviewable unit | one branch per change, self-merged | changed (until 2026-11-03; org rules not adopted, #56 open) | PR timings; #41 |
| [storytold/craft-skills](evidence/storytold-craft-skills.md) | in-flight check | rollout PR body lists overlapping PRs | kept (used once) | https://github.com/storytold/craft-skills/pull/1 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | claims; reviewable unit | import of shared claim and one-issue rules | proposed (#81 unmerged) | https://github.com/storytold/craft-wiki/pull/81 |
| [storytold (org survey)](evidence/storytold-org-survey.md) | landing | agent worktrees merged to main without PRs | dropped (last worktree-agent merges 2026-11-02, materialcraft) | `git log --merges --grep=worktree-agent` |
| [storytold/photocraft](evidence/storytold-photocraft.md) | landing; partition | integration batches / merge train; own `CARGO_TARGET_DIR` | kept (batches); dropped (parallel section 2026-11-20) | https://github.com/storytold/photocraft/pull/22333; AGENTS.md@`5351576daf` |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | calibrate; landing | agent-hour calibration; merge main only when asked | kept (estimates frozen; rule weakly followed) | `docs/target-app-parity.md` "Calibration"; rule 37 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | shared files; claims | "update every tracking doc" removed; open `Fixes #N` PR counts as claim | changed (2026-11-20) | `49171f117`; RFC-0072 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | claims; shared files; concurrency | nine schemes from director/EM/worker to claim board; per-PR claim files | dropped (each in turn; board dormant since 2026-08-20) | `6bc47943d5`; #15994; #17314 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | claims; isolation; routing | dated claim markers; agent worktrees + prune; complexity routing | kept (routing faded) | #2618; #1567 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | reviewable unit; landing; shared files | native stacks; sync PRs + ancestry guard; wiki log removed | kept | `f424f03a1`; `sync-ancestry-guard.cjs`; #5450 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | reviewable unit; landing | stacked single-behaviour PRs | kept (caused a lost PR) | https://github.com/voonhous/crforge/pull/959; /pull/960 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | concurrency; shared files; brief/handback; dependency order | 2-3 agents not 5; roll-ups for shared tables; swarm brief and handback; tiered issues | kept | ADR 0002; `88260e35`; swarm-brief l.50, l.190-193 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | session sizing; shared files; coordinator | 70% context hook; changelog.d/handoff.d fragments; manager + workers | kept (union driver dropped) | handoff.d/2026-12-08-context-pct.md; `9e35a8d`; `9c13b99` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | shared checkout; partition | precise staging; memory-budgeted test chunks | kept (CP checkpoints dropped 2026-09-05) | AGENTS.md @HEAD; CLAUDE.md @HEAD |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | partition; coordinator; concurrency | disjoint-file waves; children cannot push; throttle 6; machine-wide queue | changed (Regime 2: one cloud PR per issue) | #3086; #3443; CLAUDE.md:67-97 |
| Method: [Agent OS](evidence/methods/agent-os.md) | dependency order | v2 task groups and `orchestrate-tasks` | dropped (retired in v3) | `CHANGELOG.md@e892e61` line 41 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | size cap | ~5 parent tasks, human "Go", one sub-task per approval | changed (per-approval step removed 2025-10-29) | process-task-list.md@692b95b^ |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | size cap; claims | one task = one context window = one PR; assignee claim | kept (ID collisions reported) | README.md@b52fc8b4; #711 |
| Method: [Beads](evidence/methods/beads.md) | dependency order; claims; collision-free IDs | `bd ready`; atomic claim; hash IDs | kept (claims leak) | README @ b9fabb2; CHANGELOG v0.20.0 |
| Method: [BMAD](evidence/methods/bmad-method.md) | size cap | one capability per story, ~500 lines per session | kept (unmeasured) | how-bmad-works.md@5b9138e6 L140-149 |
| Method: [CCPM](evidence/methods/ccpm.md) | partition; isolation | ≤10 tasks per epic; file-scoped streams; worktree per epic | changed (streams appear in first epics only) | `execute.md@0bcfabb`; #1027 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | session hand-off; partition | implementation units; wave contract; `ce-handoff` | kept (plan sharding declined) | #751 |
| Method: [Conductor](evidence/methods/conductor.md) | size cap | serial tracks; parallel tracks proposed | proposed (#55 open) | https://github.com/gemini-cli-extensions/conductor/issues/55 |
| Method: [GSD](evidence/methods/gsd.md) | partition; claims; calibrate | waves with non-overlapping files; HANDOFF claim files; `actuals` | kept (use unknown) | the-phase-loop.md; ADR-4962 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | size cap | 1-3 h sub-tasks; split at 20+ tasks or >1000-line design | kept (not measured) | `rules/tasks-generation.md` line 125 |
| Method: [OpenSpec](evidence/methods/openspec.md) | session sizing | one folder per change; resume from first unchecked task | kept (parallel changes collide, #1387) | README.md:214 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | size cap; session sizing | one item per loop, fresh context | kept (single-agent) | README@88d488a l.132, l.584 |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | session sizing; session hand-off | 40-60% context; fresh session per stage; handoff files | kept | `ace-fca.md` L218 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | partition; collision-free IDs | `[P]` markers; timestamp naming after collisions | changed | #1066 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | size cap; brief | 1-3 files per task; `_Prompt` per task; one spec at a time | changed (one-spec rule not followed) | `spec-workflow-guide.ts` line 181 |
| Method: [Superpowers](evidence/methods/superpowers.md) | isolation; concurrency | per-plan worktree/workspace; no parallel implementers | kept | v6.2.0 (#1888) |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | calibrate; dependency order; claims | complexity scores, `expand`, `next`, file locking | kept (fragile in practice) | #1728; v0.42.0 (#1566) |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | dependency order; session hand-off | `ready`; atomic multi-id `mv` hand-off | kept (concurrency gaps #31, #73) | `f75ebbd` |

### P10. I cannot read everything the agents produce, so what can I trust?

Human review records are near zero, and trust goes to outside references, gates, independent reviewers, rules that make agents say what did not run, and evidence bound to a commit. Each substitute fails in a known way: in AntaresAndBharani/crosstrainingapp, 41 of 45 PRs were approved with "Auto-Fix Applied", none got CHANGES_REQUESTED, and 42 of 45 merged within 15 minutes.[^19] No row, and no study, compares defect rates with and without human review. Chapter [13](guide/13-cannot-read-everything.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Independent reviewer; bot review | Agent adversarial pre-merge review, CodeRabbit, CI; ruleset requiring approval and checks | kept; ruleset present but bypassed | PR #123; ruleset 18894383; PR #126 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Human line review; outside reference | Human sees every edit live; benchmark as gate for edit formats | kept (benchmark dormant since 2025-10) | `aider/repo.py` 278; `benchmark/README.md` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Full hand-off | Claude reviewer auto-fixes, approves, auto-merges after CI; round cap with escalation | kept (cap never triggered) | `pr-review.yml`; `46adba3` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Protect the gate; bind evidence | Named reward-hacking patterns; RCH receipts; release gate issues | kept (watchdog stopped 10-17) | `AGENTS.md` lines 16-24; issues #89, #90 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Audit claims | Honesty worksheet; proof items by another agent; external PRs reimplemented | kept | `.skill-loop-progress.md` 425-450; PR #193 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Outside reference | Stock-SQLite oracle keepers; "A test named in a workflow file is not evidence" | kept; GitHub Actions as gate dropped | AGENTS.md line 299; bd-0p0sp |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Say what did not run | R0–R3 realism tiers; commit bodies list unverified items | kept; Actions as gate dropped | AGENTS.md:226-229; `c5672259` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Treat reports as claims; non-vacuity | Grounding enum `read\|ran\|retrieved\|assumed`; nightly inside release prepare | kept; PR-per-change dropped | `d70b392b6`; `/pre-publish` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Independent reviewer; prune (harmful) | Critic with binding directives; clippy and per-slice gates dropped | changed (critic stopped after 11-14; clippy dropped) | accountability-log.md:9-11; `3c225eb` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Keep irreversible human; audit claims | Owner pop-ups for production; blind audits | kept | `CHEF-SKILL-ALIGNMENT.md`; `0de97e77d` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Outside reference | Independent oracles kept; 2% regression blocks | kept | #378; `2206122` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Bind evidence; prune | Committed evidence packets and seals, replaced by tests + CI + SHA | dropped (2026-10-23, 2026-11-29) | `6a0b6441`; `0eaa531a` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Bot review; prune | Codex bot with agent-signed replies; tests below complexity six removed | kept | PR #1094; `c54cf883` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Non-vacuity; test the tests | Never-run tests made to run; held-out splits unread; Stryker informational | kept; Stryker nominal | `f7f7c8fc`; `mutation-weekly.yml` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Prune; protect the gate | Thin trusted merge gate; anti-appeasement check; human-only release | kept | AGENTS.md l.138; `19e9f5bc8` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Route by class; protect the gate | Per-class auto-merge trust revoked on revert; gate paths read from main | kept | `.policy.yml`; PR #2520 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Non-vacuity; protect the gate | Release gates on installed artefact; gates only increase | kept (full e2e still non-blocking) | VISION.md@f742a1d:67-69; lesson L7 |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Outside reference; non-vacuity | Bazel 9.2 oracle fixtures; zero tests never prove a gate | kept; CI not admitted | `scripts/v2_test_preflight.py`; plan line 25 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Keep irreversible human; route by class | Hook blocks merge, approve, force push; earned automation | hook kept; earned automation dropped (E34) | `.claude/settings.json`; roadmap E34 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Full hand-off; outside reference | External suites, builds, kernel boot; no code review | ended with the run | README; 07ab8104 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Audit the gates; prune; independent reviewer | Gate ledger over 50 PRs; independent acceptance line | audit once; four gates deleted | `docs/audit/2026-10-01-gate-ledger.md`@af44312; `1ebe50c15` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Route by class; say what did not run | Credential paths forced review; 0 required reviews on solo repo; forbidden phrases | kept | #941; PM_INSTRUCTIONS.md L201–208 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Test the tests; keep irreversible human | Mutation check of guards; operator-pending production actions | kept; completeness script dropped | `tests/CLAUDE.md` line 6; `scripts/verify-m5-completeness.js` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Test the tests; independent reviewer | Planted violations; codex + GLM review; honour-system list | kept locally; CI and Claude review abandoned | AGENTS.md; `a5b524e132` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Bot review; present cheap judgement | One bot with fallback and "no restating" rule; CI screenshots; `merge-when-ready` label | kept; bot order changed 4 times | f53620589; `.github/workflows/pr-screenshots.yml` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Present cheap judgement; outside reference | Owner reviews payslips; golden payroll test | kept | `scripts/payroll-engine.sept2026.test.ts`; `CLAUDE.md` L170 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Route by class; bot review | Auto-merge gate on PR-Agent tags with schema and human-ack exclusions | kept; code-suggestion blocking dropped | `pr-agent-automerge.yml`; `26268da8`; `0adc90aa` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Non-vacuity; provenance | Skip census; `--- PASS` only; Agent-Signature; merge discipline from 440-PR audit | kept; review rule not enforced | AGENTS.md l.153-157; `PR_MAINTAINER_GUIDELINES.md` l.92-117 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Full hand-off; route by class | No approval step internally; PR Sheriff tiers for outsiders | kept | polecat.md.tmpl 24-27; pr-sheriff skill |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Protect the gate; route by class | Never weaken a check; dependencies need maintainer; no CI | kept; PRs for own work dropped | CLAUDE.md "Checks"; d1483c26 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Full hand-off; outside reference | Differential interpreter/compiled oracle; second-model "oracle" | release checklist dropped | `test_suite/README.md`@ecda33d; `ORACLE_RELEASE_GATE_CHECKLIST.md`@c6a99b8 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Present cheap judgement; protect the gate; independent reviewer | Passkey-signed screenshot approvals; test-integrity check; fresh-context review | kept; Mergify and fast pipeline dropped | `tools/pr-integrity.mjs`; `tools/check-test-integrity.mjs`; #3418 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Non-vacuity; prune | NOT RUN exit 77; "use the real tool or don't gate"; doc gates removed | kept | UNFINISHED_SMP_WORK.md §2.1; `1c254f3b1` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Non-vacuity; bind evidence | Deploy verifier on exact SHA; skipped never evidence | kept; branch-per-change dropped | `8090dbe28`; `f4f9ef4cf` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Keep irreversible human; say what did not run | Production environment approval, smoke, rollback; WIP branch when gates cannot run | kept | `deploy-prod.yml` l.70; `d258a7b3` |
| [jlevy/squares](evidence/jlevy-squares.md) | Test the tests; independent reviewer | Negative controls; two blind lanes; human rung required for V4 | kept; 0 results at V4 | epistemics.md; `run_negative_controls.py` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Bot review; present cheap judgement | roborev on every push with "do not flag" config; review boundaries in PR bodies; no test plans | kept | .roborev.toml; b82fa49a; #1616 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Route by class; prune | Contract classes decide human reads; no stacked manual reviews | kept | AGENTS.md lines 230-234; #9042 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Independent reviewer; bind evidence; audit the gates | Fresh-context reviewer; SHA-bound attestation; reviewer eval vs human gold | kept; owner exempt since 09-22 | `f2538db8`; `internal/eval`; #1158 |
| [lraulin/planner](evidence/lraulin-planner.md) | Keep irreversible human; route by class | Production apply needs owner yes via permission rule; human effort on expensive parts | kept | `.claude/settings.json`; `clean-code.md`:176-177 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Human line review; prune (harmful) | Inline review in January; lint dropped from PR CI | dropped | PR #6; `f00a6d2e` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Independent reviewer; keep irreversible human | Codex bot with Claude replies; migration packets need owner approval | kept; Gemini dropped | CLAUDE.md l.48; `85a465518` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Outside reference; full hand-off | test262 pass list; pipeline merges with no human checkpoint | kept; CI Claude review on owner PRs dropped | `test262-pass.txt`; #639 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Non-vacuity; say what did not run; keep irreversible human | Skip ledger; honest status rule; push needs approval | kept; red-main filer in dry run | `unledgered_skip.rs`; `AGENTS.md` l.27–39, 428–440 |
| [rue-language/rue](evidence/rue-language-rue.md) | Non-vacuity; treat reports as claims; independent reviewer | Fail-closed CI; integration re-verification; red team cross-model | kept | `docs/process/ci.md`; `docs/formal/REDTEAM.md` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Protect the gate; bind evidence | CODEOWNERS on gate files; Reward Hack Check; witness manifests | kept; truth-scoring CI dropped | `.github/CODEOWNERS`; `0fc8e186e` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Treat reports as claims; keep irreversible human | Never accept a subagent verdict; per-action yes for hard stops | kept | `implement-next-task/SKILL.md`; `CLAUDE.md:18` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Test the tests; bind evidence | Mutation battery controls; receipt bound to tested tree | kept; run-directory validation dropped | #2156; 09577549 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Human line review | Owner reviews PRs line by line (PR #444: 81 reviews); retro turns comments into rules | kept | PR #444; #442 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Test the tests; bind evidence; route by class | Changed-line PIT with dispositions; evidence manifest; Vision check | kept; only DCO required | VERIFICATION.md; #1550; #1552 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Independent reviewer; bind evidence | LLM reviewers with P1 floor; 3-run majority voting; human evidence revision binding | majority voting dropped as default | `workflow.md` 6.x, §8 |
| [smsharma/clax](evidence/smsharma-clax.md) | Outside reference; protect the gate | CLASS oracle; bars never loosened; multi-reviewer model rounds | kept; Claude GH Actions dropped | CLAUDE.md 409-425; ad2fa4a |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Independent reviewer; prune | Reviewer distinct from implementer; "Purpose before proxy" | kept; new directive 2026-12-08 | charter; `fe423b7cf4` |
| [storytold (org survey)](evidence/storytold-org-survey.md) | Say what did not run; bot review; provenance | Rule 33; template with "what did not run"; CodeRabbit in 30 repos; 0 approvals | kept | ruleset 26661234; `.github` `dfbe229` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Say what did not run; bot review | Agent reviewer states what it read, "not an approval"; CodeRabbit advisory | one sweep; CodeRabbit kept | reviews on #2640; #2921 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Route by class; independent reviewer | Auto-merge only S/M and not "content a person looks at"; path:line evidence for review claims | kept | docs/pipeline.md 365-377; PR #1095 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Human line review; say what did not run | Maintainers read every PR; STATUS "Verified by" column | kept; bot merges from 12-07 | R5.2; #2800 |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Protect the gate; bot review | Egress-blocked runners; signing policy "cannot manufacture evidence that a human reviewed a file" | kept | 83e8116; BASELINE-CI-POLICY.md:33 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Say what did not run; present cheap judgement | 7-part PR description; per-test verdict lines | kept; not CI-enforced | `standards/pull-requests.md` L19-29; testing.md L231 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Non-vacuity; bot review | Skipped full validation is not a pass; AI review reports rejected candidates | kept | `docs/full-validation.md`; #5715 |
| [storytold/craft-pr-review-tool](evidence/storytold-craft-pr-review-tool.md) | Bot review as advice (product) | Claude summaries can only mark harder or interesting; spend caps | moved to successor | README "Claude" |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Bot review as advice (product); say what did not run | Deterministic statuses; candid PR bodies; self-merge in seconds | kept | `crates/pr-claude/src/lib.rs` 68-92; PR #56 |
| [storytold/craft-skills](evidence/storytold-craft-skills.md) | Bind evidence | Approval verifies copied block by sha256 | used once | PR #1 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Bot review; say what did not run | CodeRabbit with no config; "Checked" lists | kept | #92 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Outside reference | Corpus oracle samples on PRs, all files nightly | kept | ci.yml lines 200-225 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Protect the gate | `test-lint` against weak tests; rule 31 | kept (new) | `xtask/src/test_lint.rs` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Route by class; say what did not run | Auto-merge rule for small bug fixes; AutoCraft states what it did not run | kept | #7177; `b5d21f1ba` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Outside reference; prune | Pinned tsc oracle; per-merge CI cut 95% | kept; ask-Gemini-twice and review audit dropped | `5a1aa359de`; `6e5d1d2d8b` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Independent reviewer; say what did not run | Different-model review record per change; `[no-review: reason]`; Not verified sections | kept | `7adcfea18`; PR #600 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Bot review; audit the gates; non-vacuity | Review cost ladder; qualification fixtures; fail-closed checks | kept | `AGENTS.md`:19; `.github/open-code-review/qualification/fixtures/` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Outside reference; present cheap judgement | Game recordings, no tolerance; one-line expectations diff | kept; model goldens deleted | `c771c4a0`; conformance/README.md |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Test the tests; present cheap judgement; keep irreversible human | Deliberate breakage; screenshots beside reference; owner-approved release | kept; mid-flight plan sign-off dropped | `tools/breakage/run.js`; `release.yml`; `510aae31` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Keep irreversible human; audit the gates | Approvals only from owner session; guard benches; trusted runner planned | in progress | CLAUDE.md l.300; PLAN.md Enforcement 6 |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Non-vacuity; bind evidence | Unmeasured never fine; proof capture rejects dirty checkout | kept locally; CI red, bots lapsed | REQUIREMENT_CONTROL_PLANE.md rule 6 |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Non-vacuity; protect the gate | A2 must execute; skip or flaky needs an issue; gate edits need fresh review | kept | RELEASE.md; TESTING.md |
| Method: [Agent OS](evidence/methods/agent-os.md) | Prune | Verifier subagents removed as "bloat" in v2.1, all verification removed in v3 | dropped | `CHANGELOG.md@e892e61` 125-133 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Keep human per step | Per-sub-task go-ahead and test-gated commits | dropped 2025-10-29 | process-task-list.md@692b95b^ |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Say what did not run | ACs ticked only with evidence; DoD | prescribed; not enforced (#1302) | task-finalization.md@b52fc8b4 |
| Method: [BMAD](evidence/methods/bmad-method.md) | Keep human per step | Build stops at `built`; human writes `done` | prescribed (v7) | why-bmad-works-this-way.md@5b9138e6 L34-36 |
| Method: [CCPM](evidence/methods/ccpm.md) | (none) | Agent self-reported progress | not addressed; fiction reported | https://github.com/automazeio/ccpm/issues/969 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Independent reviewer | Multi-persona and cross-model review with receipts | prescribed; 8x cost reported | `shipping-workflow.md` line 23; #1999 |
| Method: [Conductor](evidence/methods/conductor.md) | Keep human per step | Phase manual verification pause | prescribed; agent self-ticks | https://github.com/gemini-cli-extensions/conductor/issues/30 |
| Method: [GSD](evidence/methods/gsd.md) | Full hand-off; independent reviewer | Original YOLO stance; verifier and `human_needed` routing | changed | README.md@1fe3fa427; planning-artifacts.md l.239 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Independent reviewer | Phase approvals; independent reviewer subagent; fresh-evidence gate | prescribed; adopter rule added then removed | `kiro-impl/SKILL.md`; kolt `0142cf5` |
| Method: [OpenSpec](evidence/methods/openspec.md) | Present cheap judgement | Human reads the plan; verify is advisory | prescribed | skills/openspec-verify-change/SKILL.md |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Full hand-off | "Let Ralph Ralph"; backpressure from tests | adopters add review gates | README l.164-171, l.465-472 |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Present cheap judgement | Read plans not code, then "Read the dang code" | changed 2026-07-23 | `ace-fca.md` L357; `wsff.md` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Audit claims | analyze, converge, checklists; phantom completions fixed only by extension | prescribed; converge rare (3 of 354) | #1865 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Keep human per step | Dashboard approval per phase | prescribed; approvals in seconds | `approvals.ts`; adopter latencies |
| Method: [Superpowers](evidence/methods/superpowers.md) | Independent reviewer; treat reports as claims | Per-task and whole-branch reviewers; verification before completion; plan review loops removed | changed | SDD SKILL.md; verification-before-completion SKILL.md |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Say what did not run | `testStrategy` and verify before done | prescribed; nothing checks it | #1683 |
| Method: [Vision](evidence/methods/vision.md) | Route by class | Aligns/resisted pair; agent never approves | adopters made it a merge gate | SKILL.md:56-58; sirix b2f7599e |

### P11. Over months I lose the thread and it all feels like too much

Practices for the owner's own load (digests, cadences, decision queues, re-entry points) often stop: of the thirteen scheduled-digest rows below, six were dropped, six kept and one changed. Decisions are what pile up: kunchenguid/no-mistakes had 67 open items whose latest marker was `held-captain-decision`, and 364 captain-hold marker comments (about 274 of them restamps).[^20] The machinery built to save attention becomes load; graphty-org/graphty-monorepo's author measured "six landing systems in five weeks, 21.7% of all commits pipeline work".[^21] Chapter [04](guide/04-losing-the-thread.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Fixed re-entry point (by trail) | Dated spec/plan filenames plus long PR bodies as the only cross-month trail; early status layer dropped | changed (status docs dropped May) | [evidence file](evidence/2389-research-orrery.md), P11; line 334 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Automate the routine stream | Issue bot dedupes product-filed crash reports, ages out questions, closes fixed | kept (running after owner left) | `scripts/issues.py`; `aider/report.py` line 148 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Automate the routine stream | actions/stale workflow | dropped (2024-11-08) | `f30225db9` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Wholesale reset | Bulk deletion of a process regime in one PR | kept (recurring) | `c57feac`, `ce8062d` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Throttle at source | Exhaustive triage of review follow-ups into stories | dropped (2026-09-03) | `caaef49`; backlog-triage prompt |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Periodic reality check | Reality-check vision crosswalk on a pinned SHA | dropped (after 2026-09-28) | `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1284-1323 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Periodic reality check | Reality check as re-entry with "Fresh verification baseline"; anti-ceremony audit | kept (episodic) | [evidence file](evidence/Dicklesworthstone-beads_viewer.md), P11 (lines 298-299); `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 1635, 1668 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Fixed re-entry point | Mandatory search of the last 60 days of session history before major performance campaigns; beads-doctor probe | kept | AGENTS.md lines 182-205; `c798fa84b` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Periodic reality check; compaction (blocked) | Dated reality checks with "Brutal executive summary"; archive request awaiting RULE 1 approval | kept; archive proposed | `git log -i --grep='reality.check'`; `br-kp1in.27` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Reader-shaped reports; compaction | Done/Next/Waiting replies; predicted answers; epistemic gardening | kept | lean prompt REPORTING, COMPACTION, lines 640-642 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Compaction and archive | Completion = retro + archive; tracks.md and RUNBOOK rolled | kept (regrows) | workflow.md:43-46; `a7424e9`, `97663e4`, `30f10e5` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Fixed re-entry point | RUNBOOK §0 session start with drift report | kept | RUNBOOK.md:24-25 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Fixed re-entry point | Context-recovery rule; per-task diaries | changed (super-goal frozen 2026-10-19; diaries in use) | `web/rules/super-goal.md`; `9695a2fe6` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Fixed re-entry point; computed status | Issues as single queue; "Start here" tracking issue; `scripts/status.sh` | kept | https://github.com/HadrienT/quant-modeling/issues/217; CLAUDE.md `f7e0c70` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Wholesale reset; attention as budget | Remove BMAD; evidence purge; retire seal machinery for "negative ROI" | kept (recurring one-offs) | `549c3556`, `6a0b6441`, `0eaa531a` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Attention as budget; compaction | "It's your attention"; periodic archive sweeps | kept | README line 31; `2d58ca6d`, `d2eea5dc`, `f558af6c` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Compaction with mechanical trigger | CHANGELOG archive plus size-ceiling test | kept (at 96%) | `test/ci/changelogSize.test.ts`; #816, #817 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Measure load | `Claude-Session:` URL trailer | dropped (after Aug) | 97 commits |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Scheduled digest | Weekly report-only test-velocity dashboard | dropped (after Sep 30) | `docs/test-velocity-baseline.md` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Throttle at source | Standing freezes in AGENTS.md | dropped | `fa0d504d8`, `2908b0c4d`, `733489b01` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Automate routine; throttle | Renovate automerge; factory kill-switch label; repo split | kept | `25c6a83d4`; #2188 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Quiet channel (push) | Main-broken notifier issue | kept, saturated | #2592 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Attention as budget; compaction | Single-maintainer sustainability in VISION; strategic plan frozen as snapshot | kept (repository silent after 2026-10-12) | `docs/strategic-plan-gap-analysis.md@f742a1d:3-12` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Compaction and archive | Git-pinned retrievable archive; bounded docs-only compaction rule | changed (index → inline permalinks) | `3e2147932`; `plan-history.md` lines 5-17; `cec8f300c` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Computed status; attention as budget | `yad status --brief` for "picking up after a break"; 2–3 h/day budget | kept | README "Available now"; #349 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | (none; 14 days) | Harness resets cleared all task locks when the fleet restarted | not applicable | `0958c591`; `807816d0` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | One channel; batched decisions; re-entry | One coordinator; batched questions with recommendation; PreCompact handoff card; daily radar | kept | `handoff-write.sh`; `d5c27b787` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Fixed re-entry point; measure load | Pause/resume files; auto-pause; token trailers; memory MCP | changed (auto-pause disabled `da5166603`; trailers stopped 2026-07-27) | session-pause-20251209.md; PM_INSTRUCTIONS line 197 |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Fixed re-entry point | One entry point `docs/next-session.md` | kept, stale at HEAD | HANDOFF.md line 1044; `98204e9` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Reader-shaped reports; shrink decisions | ~60-word replies; model majority vote for detail decisions | kept (twelve callouts) | CLAUDE.md RULE 1; `3520a049bc` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Periodic reality check | Open-issue sweep; docs truth sweep | kept (occasional) | #1699; #2774–#2785 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Scheduled digest | Campaign digest and synthesis docs | dropped (frozen at campaign end) | `93286444c0` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Quiet channel; automate routine | pr-watch "Stay quiet while watching"; merge-when-ready label; release changelog skill | kept | `.agents/skills/pr-watch/SKILL.md`; ca023fb7d |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Batched decisions; shrink decisions; re-entry | One question at a time; Claude decides technical; RESUME STATE block | kept | `CLAUDE.md` L165, L170; `30f3c34` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Computed status (mirror) | Notion mirror of control files | dropped | PR #1 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Scheduled digest; automate routine | Daily agent-health digest; quarterly docs audit cron; automerge bot | kept | AGENT_QUALITY.md; `pr-agent-automerge.yml` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Scheduled digest | Release newsletter | dropped (last 2026-03-21) | `NEWSLETTER.md` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Automate routine | Bot triage, stale needs-info closing, main-red issues | kept | triage workflows; #8523 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Quiet channel; scheduled digest | Severity-routed escalation; LLM weekly newsletter | kept in code (repository dormant) | docs/design/escalation.md@94cc8228; `87d73470` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Compaction; throttle | "A task exists because someone will do it"; periodic review; `external` type | kept | 17ff72e9; 60fd9cce; 9d2a76fb |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Wholesale reset | Human mass cleanup of loop debris | kept (each milestone) | `75e028c`, `a581cb7`, `8d13cef` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Shrink decisions; quiet channel | "Act; never ask"; no-questions hook; `ACTION NEEDED` one-liner | kept | shared.md; `tools/claude-no-questions-in-rounds.mjs` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Computed status | Pipeline health dashboard + MCP | kept | `design/ci/health-dashboard.md` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Automate routine | githerd event daemon | dropped (2026-10-18) | `githerd/CLAUDE.md` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Wholesale reset; batched decisions | Monthly owner-requested cuts; D-numbered decisions by card | kept | `c8fddfe7e`, `f41fcd62f`, #906 |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Quiet channel; reader-shaped reports | Telegram only on state change; plain-English reporting rule | kept | `sentry-nightly.yml`; `80674f3ad` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Throttle; re-entry | Pause a workstream by ADR with resume steps | kept | ADR-0005; `AGENTS.md` line 362 |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Fixed re-entry point | `bd prime` after compaction; session completion protocol; tracker across gaps | kept | `CLAUDE.md` line 38, l.89-112 |
| [jlevy/squares](evidence/jlevy-squares.md) | Batched decisions; reader-shaped reports | `blocked:owner-decision` issues; cost-first PR bodies | kept | https://github.com/jlevy/squares/issues/543; OR-9 |
| [jlevy/squares](evidence/jlevy-squares.md) | Periodic reality check | Scheduled process revision every 4–8 blocks | proposed, not followed (17 overdue) | OR-12, OR-15; `6cce509f8a` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Throttle; attention as budget | Maintainer-time rules; fork PR caps; CI and merge-queue cuts | kept | ed44430c, d9c7e5b9, c70de6a4 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Computed status; compaction with decay; quiet channel | Bearings digest from snapshot; `/stow` decay tiers and budget; `/quiet`, `/afk` | kept | `.agents/skills/bearings/SKILL.md`; stow SKILL.md lines 41-44, 128-136 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Throttle at source | no-mistakes attestation required for outside PRs; `full-ci` label | kept | `.github/workflows/no-mistakes-required.yml`; `c9da5523` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | One channel; batched decisions | Communication delegated to firstmate; owner-decision holds with restamps | kept (queue of about 70) | #1128, #1515 comments |
| [lraulin/planner](evidence/lraulin-planner.md) | Scheduled digest; batched decisions | Overnight morning report with "Needs a decision" queue | dropped (dormant since 2026-10-16) | `.agents/skills/overnight/SKILL.md` |
| [lraulin/planner](evidence/lraulin-planner.md) | Quiet channel | Quiet gates, silent on pass | kept | `scripts/gate.sh` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Computed status | Product renders tracker + PRs + agent status as a graph | dropped (repository archived) | README.md, #812 |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Quiet channel; measure load | "A quiet day sends nothing"; audit from transcripts | kept; audit one-off | `docs/agent-reference.md` l.46; `tasks/claude-code-audit-report.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Computed status | Obsidian roadmap and module vault | dropped | `Obsidian/.../60-Roadmap/Roadmap MOC.md` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Automate routine; quiet channel | semantic-release closing comments; escalate only blocked runs | kept until main stopped 2026-11-15 | `06bb83ae`, `a8dd6845` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Scheduled digest; automate routine | Weekly summary for Slack; nightly autofix sweep | kept (new) | weekly-summary SKILL; nightly-issue-sweep SKILL |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Fixed re-entry point | Session logs | dropped | `claude-notes/session-logs/` |
| [rue-language/rue](evidence/rue-language-rue.md) | Quiet channel; computed status | Milestone-only agent updates; derived status board | kept | AGENTS.md:76; `6c8e2c24e` |
| [rue-language/rue](evidence/rue-language-rue.md) | Scheduled digest | Model-written narrative blog posts | changed (sporadic after January) | `website/content/blog/*.md` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Throttle; automate routine | Nightly agent with ledger bias toward evaluation; consolidation PRs | changed (v2 2026-08-14) | `docs/dream-cycle/LEDGER.md` lines 12-15; `5f8111246` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Batched decisions; shrink decisions | DM one decision with recommendation; standing permissions | kept | `CLAUDE.md:63`; `1a4c0a48` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Scheduled digest | Daily issue report | dropped (2026-07-11) | `docs/daily-issue-report.md` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Scheduled digest; reader-shaped reports | Founder morning digest reshaped after "noise" feedback | kept | workers/daily-report/README.md |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Throttle at source | "get rid of every automated timed runner; go extremely lean" | kept | #3729 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | One channel; re-entry | `core/next` hides the board; handoff at ~70% context | kept | `core/*.md`; `30-implement.md` step 7g |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Quiet channel; batched decisions | Escalate only on vision flags; one-word owner decisions | kept (flags skipped in about a third of PRs) | https://github.com/sirixdb/sirix/pull/1552; .github/pull_request_template.md lines 35-62 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Fixed re-entry point; computed status | "Recovery First" commands; machine-readable sidecars; health dashboard | kept (task-scoped routing since 2026-09-23) | `README.md` "Recovery First"; `docs/workflows/project-health-dashboard.md` |
| [smsharma/clax](evidence/smsharma-clax.md) | Scheduled digest | LLM-written benchmark scorecard | dropped (partly built) | 8579d86; spec 2026-05-04 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Periodic reality check (bounded) | Bounded investigation with explicit stop rule | kept (closed by design) | `20-closure.md` decision 16 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Periodic reality check | Auto-generated retrospectives | kept, empty (492/494 no proposals) | `kitty-specs/*/retrospective.yaml` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Quiet channel (signal); wholesale reset | Agent-completion sound notifier; repository reset | notifier moved out; reset done | #1547; `0004726a36` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Throttle at source; batched decisions | Grooming caps; follow-up cap 15/day; one recommendation per item | kept (new) | #441; `4d3246dc6` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Throttle at source | Review before new work while the queue is long | kept | `docs/ROADMAP.md` line 211 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Fixed re-entry point | Local devlog | dropped (2026-11-20) | `f64ae3bf:AGENTS.md` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Scheduled digest; throttle | Digest tracking issues; main CI turn | kept | #440, #461; cf8bef3 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Computed status | Cross-repo dashboard and best-first review queue | changed (owner's last commit 2026-11-03, `dacc011`; repository idle since 2026-11-15) | README "Review queue"; `dacc011` |
| [storytold/craft-skills](evidence/storytold-craft-skills.md), [crafthub](evidence/storytold-crafthub.md), [.github](evidence/storytold-dotgithub.md) | (none) | No P11 evidence | not applicable | [evidence file](evidence/storytold-craft-skills.md) line 99; [evidence/storytold-crafthub.md](evidence/storytold-crafthub.md) line 78; [evidence/storytold-dotgithub.md](evidence/storytold-dotgithub.md) line 69 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Automate routine | Discord intake bot; autocraft-bot | changed (ticket-craft → autocraft-bot 2026-11-24) | https://github.com/storytold/photocraft/issues/22378 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Computed status | Triage index of saved-search queues; machine-updated tracker issues | kept (new) | https://github.com/storytold/vectorcraft/issues/11379; /10394 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Attention as budget; automate routine | "Owner review is the bottleneck"; human-curated Current focus; AutoCraft automerge rule | kept | docs/roadmap.md; #7177 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Wholesale reset; reality check | Repeated process resets; iteration audit skill | kept | `36428c457b`; `.agents/skills/tsz-iteration-audit/SKILL.md` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Fixed re-entry point | Per-session status markdown files | dropped (2026-02-14) | `c1aa471777`, `50cf0b0825` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Scheduled digest | Weekly drift-report bot issue updated in place | kept (264 stale) | `c3f396fb4`, issue #2056 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Fixed re-entry point | Plans with "Identity and continuity", Progress log, "Next action" | kept (288 of 334 paths in history written once; 317 md files at HEAD) | `project/` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Computed status | Dated logs, coverage badge, release per client range | kept (survived 5-month pause) | `b7aaab49` #551; releases v16.402.17… |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Batched decisions; throttle | "For you to decide" → ADRs; away decision logs; batch size 2–3 | kept | swarm-brief l.50; ADR 0002; #131 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Quiet channel; batched decisions; measure load | Telegram for must-act only, weekly digest; a "Decisions for" the owner section; ask_gate; meta-question rate | kept (new) | STANDARDS `rate-control-limits`; HANDOFF l.240–258; scripts/meta_questions.py |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Fixed re-entry point | Context-% injection and session-end prompt at 70% | kept (new 2026-12-08) | handoff.d/2026-12-08-context-pct.md |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Fixed re-entry point | Auto-checkpoint commits | dropped (Linux) | `d2d8a1a` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Wholesale reset; reality check | Ledger replaced by master TODO via machine reconciliation; periodic sweeps | kept | docs/AURA_INHERITED_RECONCILIATION.md; `6e1b0cb38` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Fixed re-entry point | Append-only execution tracker with "next exact continuation prompt" | dropped (2026-09-30) | docs/AURA_EXECUTION_TRACKER.md |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Quiet channel; compaction | Human-check dashboard minted only when needed; scheduled purge of finished-epic scratch | kept | #3443, #4555; `a40bc5fd0` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Batched decisions | `agent-found`, `needs-decision`, `no-auto` labels plus sweeps | dropped or faded | #3443, #4300 |
| Method: [GSD](evidence/methods/gsd.md) | Fixed re-entry; compaction | STATE.md spine, `/gsd-resume-work`, milestone archive | 8 of 10 adopters stopped phase work after between one day and about four and a half months (one of them the gsd-core maintainer's own repository) | docs/reference/state-md.md@15007d14e |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Fixed re-entry point | Six-file bank read at every start | adopters narrowed it or let it rot | cline_docs @1d37328; Roo #38 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Compaction | Keep N Done entries, archive the rest | adopted (Murmur, ethiolink, cstack); disabled in plan-axi | AGENTS.md lines 46-47 |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Batched decisions; compaction | "Waiting for you" inbox; archive in cleanup | inbox use unknown; archive as batch catch-ups | task-execution.md@b52fc8b4 |
| Method: [Backpass](evidence/methods/backpass.md) | Throttle at source | Edits per run capped for one-sitting review | mostly one-shot (6 of 8) | `VISION.md:49-52` |
| Method: [CCPM](evidence/methods/ccpm.md) | One channel; computed status | Conductor conversation; script-first status/standup | partly; scripts wrong until 2026-11-04 | README@0bcfabb line 168; https://github.com/automazeio/ccpm/issues/1027 |
| Method: [BMAD](evidence/methods/bmad-method.md), [OpenSpec](evidence/methods/openspec.md) | Compaction and archive | Archive finished initiatives/changes | partly (OpenSpec archive skipped in 2 of 3 heavy users) | artifact-lifetime.md@5b9138e6 L16; concepts.md:505-559 |

### P12. There is a new document for everything

No response removes sprawl; purges regrow, and blocking one form moves the volume into another. bobmatnyc/claude-mpm added 3,431 markdown files over its history and deleted 2,495,[^22] and climate-federation/legoESM went from 23 markdown files at the end of March to 2,480 at the end of November.[^23] What held was narrower: mechanical checks on exactly what they encode, and deletion tied to a routine event such as a merge or release. Chapter [09](guide/09-a-new-file-for-everything.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | One named home; keep working notes out | One place per kind; no model working md committed; strays deleted same day | kept | `a61d29a55` / `71f6d09c7` |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Archive | active/archive/done/archived folder lifecycle | dropped (2026-05) | `docs/README.md` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | One named home; periodic sweeps | Single canonical `docs/architecture.md`; bulk deletion of a regime | kept; recurring | `e7ec3fc`; #724; `ce8062d` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Rules against creating files | "No File Proliferation"; artefact freeze with deletion condition; no-deletion RULE 1 | changed (freeze held, nothing deleted) | AGENTS.md lines 46, 354-365; plan lines 1729-1733 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Mark records; periodic sweeps | Status banners; root clean-up into `docs/planning/` | kept; regrew (UPGRADE_LOG re-created) | `fa67c048`; `abadc13f`; `483db1e3` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Periodic sweeps; keep out | Janitor relocations; untrack generated artefacts | kept (recurring); regrew | `b0de8afed`, `f7969cb6f`, `db922b5ae`, `8935d7ecf` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Index; periodic sweeps | `docs/INDEX.md` classifying planning as historical; cleanup | changed (copies re-added) | `6e039295`, `b14cd11a` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Rules; keep out; sweeps | "Default: NO auto-documentation"; gitignore patterns; move to other repos | kept | `983a2898a`; `c4da5324a`; `.gitignore` 63-74 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | One named home; archive | Track as source of truth; board/ledger/metadata; tracks.md compaction | changed (control plane moved outside) | workflow.md:13-15; `8116048`; `accda61` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Rules; archive; retire at event | "at most one new documentation markdown file"; off-repo archive with manifest; diary retirement | archive one-off; regrew | `1ee5127dc`; `tasks/ARCHIVE-INDEX.md`; `b296d52af` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Tracker not markdown; sweeps | "Never a markdown handoff file"; delete stale WPs; merge duplicates | kept | `f7e0c70`; #378 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Checks; mark records | `check-committed-files.sh` (evidence/, >1 MiB); dated "Decision … Keep [X]" lines | kept | `scripts/check-committed-files.sh` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Tracker; archive | Ledger instead of free docs; periodic archive sweeps | kept (three folder semantics) | `c5c37af2`; `2d58ca6d` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | One named home; index; checks; bounding | Routing rule plus index row per doc; README split; changelog size ceiling | kept (ceiling at 96%) | `.claude/rules/docs.md`; `6fcc2fed`; `test/ci/changelogSize.test.ts` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Index with check | Docs index with required-entries test | kept (test requires only a few entries; 9 top-level docs unindexed) | `packages/cli/src/__tests__/docs-readme-index.test.ts` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | One named home; sweeps; keep out; mark records | "Say it once"; docs retired into site; AI docs moved out; frozen dated artefacts | kept | AGENTS.md:52-56; `30e9c20bb`; `183213359` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Index | Research docs index | dropped (frozen at 11 of 50) | `docs/research/README.md` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Checks; archive; bounding | `thoughts/` allowlist; compaction to git-pinned archives; manifest rollover; log size cap | kept (allowlist hole) / changed (index replaced by permalinks) | `scripts/v2_archive_status.sh`; `3e2147932`; `2ab04ca8c` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Mark records; few living files | Old plans marked historical; superseded rows keep numbers | kept | design-rules.md lines 15–19 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Bounding; sweeps | README / DESIGN_DOC split; "clean up stale" passes | kept | `50517246` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Index; checks; keep out | Docs map, plan INDEX with auto-ingest; PR gate on machine dumps; R2 offload | kept; offload proposed | `bece69c4c`; #1775 |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Periodic sweeps; archive; keep out | Mass purges; `_archive/`; gitignore research output | recurring (regrew) | `61fd4f228`; `33bdb1c4c`; `2d596b625`; `7c1781059` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Mark records; few living files | Superseded banners instead of deletion; one living next-session.md | kept (stale at HEAD) | `cb19c27`; `98204e9` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Rules; archive | File-layout rule; `docs/archive/`; synthesis and state docs | kept (sprawl continues) | CLAUDE.md "File Layout"; `419f51f28d` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Keep out (PR); reference | Plans and evidence in PR; DESIGN.md merged into a skill | kept | PRODUCT.md line 13; `2ba72e370` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Mark records; few living files | Three-file contract (binding / next / never-binding archive); SUPERSEDED headers | changed (condensed) | `a24891e`; CLAUDE.md L7–12 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Tracker; keep out | Product as single source for work items; plans moved into product | kept | CLAUDE.md line 685; `b145d4c3` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Index; sweeps | `DOC_INVENTORY.md` with dispositions; `staged-for-removal/`; artefact removal | changed (inventory partial, deletion overdue) | `engdocs/DOC_INVENTORY.md`; `187ba85f3` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Periodic sweeps; tracker | Docs condensation and consolidation sweeps; work items in Beads | recurring (regrew each time) | `dbd99f4c`; `2c88b57f` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | One named home; index with check; tracker | One owner per rule; AGENTS.md map with `just agents-map`; gaps as backlog tasks | kept | `docs/README.md:43-48`; 7a9bd3ec |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Periodic sweeps; rules | Human mass cleanup before releases; rule against status in AGENT.md | recurring | `75e028c`, `a581cb7`, `8d13cef` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Mark records; index | `Status: historical record` banners; `design/README.md` index | kept (56 files) | 59b07a0936 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | One named home; archive; sweeps | Canonical home per topic; `dev_history/` agents told not to read; owner-requested cuts | kept; cuts regrew | CLAUDE.md "Ignoring dev_history"; `44c8c7716` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Checks; keep out; index; sweeps | `check-docs-hygiene.mjs`; `.local-docs-archive/`; inventory with archive/delete candidates; superpowers banned | kept (docs/ only) | `scripts/check-docs-hygiene.mjs`; `bb1c70853` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | One named home; keep out; sweeps | Root docs consolidated; no planning docs in repo; 17 audience-indexed docs | kept | `9c17a1b7`; `2c7ececd`; CLAUDE.md l.114-116 |
| [jlevy/squares](evidence/jlevy-squares.md) | Index with check; mark records | Document map with lifecycle (`check_documentation`); specs filed by lifecycle | kept (many active specs stale) | `136b0160b4`; `2a8ce4aeab` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | One named home; mark records; retire at event; fragments | Page-ownership table; plans never status; superpowers files removed; changelog fragments deleted at release | kept | docs/README.md lines 5–36, 99–100; `5d88ee7d` |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | One named home; checks | Machine-checked audience inventory | kept | `docs/documentation-audiences.json`; `bin/fm-doc-audience-check.sh` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | One named home; reference; keep out | One owner per fact; guides link to reference; evidence on orphan branch | kept | #446; #714 |
| [lraulin/planner](evidence/lraulin-planner.md) | Reference, don't copy | Inlined standards replaced by pinned-SHA references | kept | `cf70698c` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Periodic sweeps | Ad hoc root plans swept; OpenSpec as one place for change intent | sweeps dropped; OpenSpec kept | `b8a25d61`, `9c753057` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Periodic sweeps | Bulk purge or untracking of markdown | episodic | `9acbb1177`; `b412490ec` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Sweeps; checks | Plans deleted ("source code is now the design doc"); 20,000-byte per-file cap | kept (design docs returned) | `3d552aa1`; https://github.com/pmatos/jsse/pull/1131 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | One named home; index; checks | Typed `claude-notes/` rendered as site; CI parse gate; "Where project-wide information should live" | kept (keep-all) | AGENTS.md lines 218–224; `c023ca89` |
| [rue-language/rue](evidence/rue-language-rue.md) | Index with check; sweeps; tracker | Generated ADR index, validated notes index; purge waves; no parallel markdown backlog | kept | `scripts/validate-adrs.py`; `91a1d392b`; `df89217e4` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Rules; sweeps | "NEVER proactively create documentation files"; mass deletion of legacy trees | kept (rule ignored at volume); occasional | CLAUDE.md line 12; `5f0c8455c` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Index; sweeps | Cleanup epic, 1,685-row inventory, "Nothing is lost" | in progress | `docs/plans/2026-11-20-repo-cleanup-plan.md`; `2cfa6723` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Keep out; one named home | `docs/` gitignored; "Every fact lives in exactly one place" | kept | `5c11361f` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Retire at event | Post-merge deletion of progress files | changed (lapsed: 1 deletion, 58 stale) | `6395fe386a`; `30-implement.md` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Index; mark records; fragments; sweeps | Audience index; historical banners; changelog fragments; purges of agent scratch | kept; every-doc check proposed | #1417, #1549; `3beac9aa0` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Index | Index files; knowledge catalog (ADR-0035) | kept | ADR-0035 |
| [smsharma/clax](evidence/smsharma-clax.md) | Keep out; sweeps | Public-release cleanup; diagnostics gitignored | kept | `60a9eb7` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Mark records; archive; reference | `doc_status` front matter; distil-then-retire; `docs/archive/`; CLAUDE.md into AGENTS.md | kept | `docs/plans/README.md`; `c14c045d5f` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Periodic sweeps | Repository reset and split | done once | `0004726a36`, #1947 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Few living files; retire at event | 14 long docs with short entry page; ephemeral review docs deleted next day | kept | `d696b6ced`; `docs/stage-summaries.md` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Few living files; archive | ROADMAP/STATUS/pitfalls; roadmap-history archive at release | archive dropped in practice | `8638d6b7`, `c0661697` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | One named home | README declared the single place | kept (drifts; packets unlinked) | AGENTS.md:72 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Fragments; one named home | RFC-0044 one file per item; one home for cross-repo rules; `craftrules` retired | fragments decided, not adopted in any storytold clone | RFC-0044 L25-26; RFC-0006; #100 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Sweeps; keep out; tracker | Consolidation passes; `plan/` gitignored; trackers in issues | kept | `3a0736c569`; `.gitignore` |
| [storytold/.github](evidence/storytold-dotgithub.md) and [organisation](evidence/storytold-org-survey.md) | Reference, don't copy | Inherited PR template; CLAUDE.md as `@AGENTS.md` in 35 repos | kept | `.github/pull_request_template.md` at `1b4704f`; filmcraft `17a5a6c2`; evidence file; [evidence/storytold-org-survey.md](evidence/storytold-org-survey.md) |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Tracker; keep out | Status and specs to GitHub issues; screenshots in PR body | kept | AGENTS.md line 97, `0cc411241b` |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Fragments; mark records | `docs/progress/` fragments; local `plan/STATUS.md` demoted to "data, not instructions" | partial; dropped (demoted to an optional notebook) | `8ae1f7dae6`, `f363f0a3e0` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Fragments | Fragment files plus joiner (RFC-0017/0044) | decided-not-adopted (here) | craft-contrib rfcs/0017, rfcs/0044 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Few living files; sweeps; index | Single living roadmap, no new plan files; purges; generated inventory | roadmap kept; inventory stale | `8491a57d99`; `50cf0b0825`; `00d30427f3` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Keep out; retire at event | Management docs in another repo; `docs/wip/` deleted at merge | kept | `guard-private-repo-links.mjs` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | One named home; search not index; checks | Taxonomy; ban on index and log files enforced by script | kept (ADR index re-added) | AGENTS.md:333; `util/check-removed-doc-artifacts.mjs` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Bounding; index; keep out | Split oversized docs; documentation map and mkdocs; `scratch/` gitignored | kept | `943a39c9`; `5c93378e`; `5468f1b3` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | One named home; reference | Fixed place per kind of fact; duplicate Done table cut; precedence rule | kept | CLAUDE.md l.7-8; `6e61f362` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Fixed homes; fragments; search | Fixed homes; `changelog.d`/`handoff.d` fragments; retrieval tools; archive proposal | fragments kept (uncompiled); archive decided-not-adopted | #587 `9e35a8d` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Index; mark records; sweeps | DOCUMENTATION_INDEX, DOC_STATUS, reader navigation; condensation | index kept; condensation dropped (reverted in 29 min) | `72962278e`, `e016bb676` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | One named home; retire at event | Canonical home per topic; `_temp-resource/` deleted on merge; scheduled purge | kept | `a40bc5fd0`, `22c9bc5a2` |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) | Reference, don't copy | Single root AGENTS.md; symlinks as a bridge | kept in 7 of 9 checked; symlinks dropped | codex 18131270fe; next.js `43f54d52f8` |
| Method: [Backpass](evidence/methods/backpass.md) | Reference, don't copy | AGENTS.md canonical, CLAUDE.md pointer | kept | LeadGrowGTM `22219b6` |
| Method: [Beads](evidence/methods/beads.md) | Tracker not markdown | Ban markdown TODOs and plans | partly (efrit kept; q2 keeps plans) | efrit `a5f49bb` |
| Method: [BMAD](evidence/methods/bmad-method.md) | Archive | Archive finished initiatives | kept in adopters | artifact-lifetime.md@5b9138e6 L16 |
| Method: [CCPM](evidence/methods/ccpm.md) | Archive | Merge epic, archive to `epics/archived/` | partly | sync.md@0bcfabb lines 215-254 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | One named home; sweeps | `docs_root`; durable bar; store culled 89 → 55 | changed | PR #1245, #1625 |
| Method: [Conductor](evidence/methods/conductor.md) | Index; archive | index.md "Handshake"; archive or delete tracks | partly; inconsistent | setup/SKILL.md:196-226; issue #34 |
| Method: [Decision records](evidence/methods/decision-records.md) | Index | Generated index / TOC | partly (hand-kept ones drift) | adr-tools `_adr_generate_toc` |
| Method: [GSD](evidence/methods/gsd.md) | Archive; keep out; retire at event | Archive to `milestones/`; `commit_docs: false`; delete REQUIREMENTS.md at close | partly | FileScopeMCP `878aefa`; `1f18ec890` |
| Method: [OpenSpec](evidence/methods/openspec.md) | Archive | Archive per change | partly (archive skipped in ProjectAtlas and recent open-second-brain; where done, it grows without bound) | concepts.md:182-214; concepts.md:505-559 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Bounding | Prune completed items; archive per branch | kept (magpie, TheStudio); archive partly | magpie README; vue-lynx `767cb35` |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Keep out | Separate thoughts repo | dropped upstream; adopters commit directly | #439, #882, #994 |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Keep out; retire at event | Own repo gitignores `specs/`; Sitko.Core deletes at merge | partly | .gitignore:62; persisting-specs.md:129 |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Retire at event; archive | Delete approval records; archive completed specs | deletion not followed; archive partly | `spec-workflow-guide.ts` line 141 |
| Method: [Superpowers](evidence/methods/superpowers.md) | Retire at event; sweeps | Delete workspace at finish; maintainer deleted 17 plans | kept; loses deferred findings | `9f4bd1b`; https://github.com/obra/superpowers/issues/2253 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Bounding; archive | Keep N Done entries, archive the rest | kept (Murmur, ethiolink, cstack) | AGENTS.md lines 46-47 |
| Method: [Vision](evidence/methods/vision.md) | One named home | One alignment surface; shared STRATEGY.md section | partly (adopters keep answers files) | 8d0b200 |

## Wishes, checks and checklists

This table tests one idea: write down what the owner wants, check the product against each wish, and keep a checklist that shows where things stand. Most whole-product checklists kept by hand went stale within days to weeks of their last deliberate pass. Three narrower forms held up: the investigation as a dated event re-run against fresh execution, a wish narrow enough to be counted and turned into a gate or shrink-only list, and per-item checklists closed with evidence. Dated investigations told owners what the tracker could not: Dicklesworthstone/beads_viewer's audit found 39 gaps while its tracker read "541/541 beads closed, 0 open", and its reader infers that the later swing from 41 of 43 goals working to 4 of 43 within a week reflects how hard the auditor looked more than how far the product moved.[^24] Chapter [14](guide/14-from-wishes-to-checklists.md) tells this in full.

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Standing hand checklist | design.md "Current State" built/deferred list, "Updated at implementation time" | dropped | `docs/orchestrator/design.md`; 0764607/acf651f (PR #20) |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Mechanical check | CLAUDE.md invariants each mapped to an enforcing test; contracts golden file | kept | ddf65ff; `contracts/` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | (absent) | Intent in the owner's head; benchmark leaderboard measures the central promise | kept (dormant since 2025-10) | `benchmark/README.md` lines 1-17 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Periodic audit (per feature) | Verdict Matrix of owner wishes against "Ground Truth Codebase Analysis" | dropped | `docs/draft-requisites/implementation-plan.md` at `c57feac` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Per-change verdict | Reviewer checks every PR against the constitution | changed | `prompts/pr-review.md` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Periodic audit | 30-goal vision crosswalk on a pinned SHA, anti-gaming rule | dropped (after 2026-09-28) | `ASUPERSYNC_BRIDGE_PLAN_2026-09-01.md` lines 1284-1329 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Periodic audit | 42-43 row vision checklist rescored with fresh evidence; gaps as epics with "Done when" | kept (last 2026-11-25) | `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3141-3189; `bv-oonu.11` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Periodic audit | Reality checks vs shipped binary; V01-V35 table | kept (periodic) | `bd-reality-check-1022-llk6g`; STATE doc lines 286-830 |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Mechanical check | TOML parity and feature-lifecycle contracts | changed (stale) | `docs/contracts/`; `3e5550b22` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | External reference | Feature-parity ledger vs Python original | dropped (frozen 02-09) | `FEATURE_PARITY.md`; `693f2c92` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Periodic audit | Reality checks every 2-4 weeks, NO_BEAD gaps | kept | BRIDGE_PLAN@5ba7865e:27-99 |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Writing the wish to be checkable | ROADMAP.yaml forecasts with confidence capped by evidence kind and a falsifier | kept | `docs/ROADMAP.yaml`; `release.py` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Periodic audit | Docs-vs-code check found principle contradiction; principle amended | kept (one amendment) | `f83597648`; `3c1b3e472` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Periodic audit | Three-auditor tick reconciliation; product.md re-audit; completeness critics | kept (episodic) | doneness-ledger.md:12; product.md@7122f1e:88-135 |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Writing the wish to be checkable | `[DEFAULTED]` / `[USER]` ratification register | kept | workflow.md:47-50 |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Standing hand checklist | Super-goal: 5,177-row list, 12-question completion gate | dropped (frozen 2026-10-19) | `web/rules/super-goal.md` at `e0a433202` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Periodic audit | Owner-intent document + owner decisions → math audit → fix lanes | kept (pattern reused) | `OWNER-INTENT-SKO-VUDU.md`; `f051c08c4` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Standing hand checklist | Roadmap "Chantier / Fait / Reste" table | dropped (stale since 2026-10-12) | `etc/roadmap.md` §0; `a197f9e`, `ad72442` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Per-unit acceptance | WP status row updated in the PR of the lot + tracking issues | kept | CLAUDE.md "Tracking work" `c446659`; #133, #217 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Per-unit acceptance | PRD FR/NFR traceability, gate table with current results | kept (5 gates retired) | PRD §11, §11.4 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Mechanical check | Machine-enforced Phase 4 gates and seals | dropped (2026-11-29) | `0eaa531a` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Writing the wish to be checkable | `frozen-after-approval` human intent block | kept | 303 files under `_bmad-output/`, 282 of them spec or story files (`git grep -l frozen-after-approval 9fd66c6a -- _bmad-output`; 328 without the path limit) |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Per-change verdict | Review against manifesto and task AC | kept | AGENTS.md lines 3-11, 134 |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Periodic audit | Task-to-code drift detection | proposed | BACK-438 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Standing hand checklist | PLAN-1.0 with three-state legend and "Where it stands" | changed (stale since 2026-11-09) | `7b6431f0`, `ea14131b` |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Per-unit acceptance | Spec Kit run with auditor and gatekeeper | dropped (used once) | `974d7eb7` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Mechanical check | Decision R2 → census ratchet 854 → 0 | kept (line-count variant decayed) | `scripts/lib/lifecycle-column-census-baseline.json` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Standing hand checklist | STRATEGY.md, ROADMAP.md, acceptance maps | dropped (stale) | `8666c9fdc`; ROADMAP.md |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Per-change verdict | Original Description + What This Delivers + spec lock | kept | #2129 `8fe122d77`; `c31c15a8c` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Standing hand checklist | Programme workstream table with DONE + PR + sha | changed (not repeated after 08-26) | `2026-08-18-gcp-support-design.md`:210-221 |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Per-unit acceptance | `/verify-spec` live verification rows | dropped in practice (after 2026-09-05) | 7 verification files |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Mechanical check | `.doc-claims.yaml` per-PR claims | kept | `.doc-claims.yaml` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Periodic audit | Scout audit → ledger → issues → PR | dropped (one run) | `docs/research/2026-08-20-scout-full-audit.md`; PR #257 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Writing the wish to be checkable | Agent-drafted VISION refined by owner verdicts on 10 hypotheticals | changed (not cited since) | `docs/vision-answers.md@f742a1d` |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Mechanical check | README facts as contract tests; release evidence chain | kept | `scripts/release-evidence/check-evidence-chain.js@f742a1d` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Standing hand checklist | Readiness matrix with status, owner, exit evidence | kept (admits staleness) | `bootstrap-readiness.md` lines 266-307 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Standing hand checklist | Single roadmap of E-rows with status, 118/187 done | changed (split 2026-11-16) | `de0c9946:docs/roadmap-idea-1.md` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Status derived | `yad foundation status` "read, never written" | kept | `docs/CLI.md` line 81 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | External reference | Projects × architectures PASS/FAIL/TODO matrix; failure inventories | dropped (deleted 02-03; one matrix kept) | `ideas/new_projects_myasm.txt`; 6d356e58 |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Mechanical check | Design boards element status, parity gate through merge-preflight | kept (early boards stale) | `244390b18`; `scripts/check-board-parity.mjs` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Periodic audit | TODO with user-quote sources + design-landing grep audit | dropped publicly (moved private) | `cb4076b2e` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Mechanical check | Spec IDs COVERED/UNCOVERED/ORPHANED/OUTDATED in CI | kept (specs mostly unedited after June) | 391668777; `docs/specs/README.md` §3 |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Writing the wish | PRD standard | proposed (template only, no PRD) | d40db52ba |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Mechanical check | `verify-m5` 95 structural spec-vs-code checks | dropped (after M5) | `scripts/verify-m5-completeness.js` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Periodic audit | Multi-agent journey audits with cross-checkers | kept | `docs/admin-workflow-audit-2026-07.md` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Mechanical check | Fidelity gate AT BAR / DEBT / UNMEASURED / WAIVED + status board | dropped (frozen with the campaign) | `fidelity_bar_gate.py`; #1455 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Standing hand checklist | NEXT_STEPS 12 tasks ticked in one commit | dropped | `9588770e72` |
| [elie222/rakazo](evidence/elie222-rakazo.md) | External reference | Feature map with per-feature status and gap text | changed (blocking → report, drifting) | `scripts/feature-map/feature-map.mjs`; #7246 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Standing hand checklist | Feature map linked to PRODUCT.md sections | dropped (after 4 hours) | 5adab7f46; #4776 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Periodic audit | Weekly exploratory QA from PRODUCT.md sections | proposed (built, off, 0 issues) | 689f7fa4c (#5022) |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Standing hand checklist | Goal completion contract + retirement checklist | dropped (stale since 29 Oct) | `SHEETS_RETIREMENT.md`; `HANDOFF_KIMI_29Oct2026.md` L12-20 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Per-unit acceptance | EARS requirement rows ticked by merge hook | kept | ADR-0039; `exponential-requirements.yml` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Mechanical check | Principles audit matrix closed row by row with enforcement | kept | `dev-docs/AGENT_PRINCIPLES_AUDIT.md` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Mechanical check | Write-path inventory → completeness test; generated divergence ledger | kept | `VERSIONED-BEADS-WRITE-PATHS.md`; `http-divergence-ledger.md` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Standing hand checklist | `tests/regression/DISCOVERY.md` bug status | dropped (stale) | `tests/regression/DISCOVERY.md` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Per-unit acceptance | Spec with per-story status and tests named | dropped (frozen 2026-02-28) | `docs/design/convoy/spec.md` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Mechanical check | Rules in docs, gaps as backlog tasks; generated traceability tables | changed (weakened by pruning) | PR #63; `docs/conventions/backlog.md:27-28`; `docs/design/testing.md:55-56` |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Periodic audit | Audit task per new rule; RFC 9700 matrix met/gap/n-a | kept (audits are snapshots) | TASK-394; doc-6 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Periodic audit | Plan mode: specs vs src gap list "(it may be incorrect)" | dropped (deleted at release) | `i-like-this-prompt.md`@13545fa; `PROMPT-plan.md`@abd1dd2 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Mechanical check | Owner rule → shrink-only exception list 103 → 13 (79 by the end of the first day) | kept | `tools/check-special-layers.mjs`; `graphty/special-layers-baseline.json` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Periodic audit | App-coverage map from user research | proposed (new; generator not committed) | 1788152e67; #10589 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Mechanical check | seL4 conformance table with per-row status checked against the kernel | kept | `SeLe4n/Testing/Sel4ConformanceTable.lean` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Writing the wish to be checkable | Claim → check command → artefact index | changed (gate dropped) | `docs/CLAIM_EVIDENCE_INDEX.md` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Standing hand checklist | 250-row ledger with weighted score | dropped (2026-10-25) | `JOURNEY_CERTIFICATION_LEDGER.md`; `aspnet-backend/docs/ROADMAP.md` line 56 |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Mechanical check | Intent doc + ceiling gate (adults-only, voice) | kept | `check-age-declaration.mjs`; `check-cold-wording.mjs` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Periodic audit | Model audit filed as a Beads epic, worked down | kept (one-off per audit) | `1469dd32`; gr-u7t0; gr-has0 |
| [jlevy/squares](evidence/jlevy-squares.md) | Status derived | Generated status from schema-validated records, checked in the gate | kept (intent documents stale) | `check_synopsis.py`; `packing/frontier/STATUS.md` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Standing hand checklist (tracker) | Roadmap issues with "What works today" read against a main sha | kept | #534, #1449, #2553 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Status derived | Plans and checkboxes forbidden as status | kept | docs/README.md lines 99-100 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Per-change verdict | VISION rule-by-rule triage per thread | kept | #106; #9051 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Periodic audit | Outsider whole-product drift review | kept (done once) | #4873; #5001; #5872 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Per-change verdict | VISION verdict per issue/PR with contract class | kept | #524; #1222; #1484 comment |
| [lraulin/planner](evidence/lraulin-planner.md) | Standing hand checklist | Roadmap ✅ ledger citing frozen specs | kept (summary sections stale; no new specs after 2026-10-30; last roadmap edit a sweep on 2026-11-10) | `agent-os/product/roadmap.md` |
| [lraulin/planner](evidence/lraulin-planner.md) | External reference | Grid-column parity matrix vs Achieve | dropped (frozen same day) | `agent-os/specs/2026-08-04-1530-grid-column-parity/plan.md` |
| [lraulin/planner](evidence/lraulin-planner.md) | Periodic audit | `/overnight` spec-vs-code intent checker | dropped (after 22 nights) | `overnight/SKILL.md`:49-51 |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Periodic audit | Brownfield as-built specs with gap lists → issues | changed (migrated to OpenSpec within a day) | `5c45a0a9`, `17d5228a` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Per-unit acceptance | OpenSpec tasks rendered as done/total in the product | kept until archive | #813; #790 |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Per-unit acceptance | GSD requirements → roadmap → VERIFICATION score | dropped (2026-06-28) | `.planning/phases/02-screen-migrations/02-VERIFICATION.md` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Mechanical check | Standards as ratchet tests with shrink-only baselines | kept | `tests/guards/page-contract.test.ts` l.5-11 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | External reference | test262 and TypeScript pass lists with ratchets | kept | `test262-pass.txt`; `ts-suite/` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Standing hand checklist | PLAN.md phase status column | dropped (deleted 2026-04-21) | `657981cd` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | External reference | Per-area inventory → disposition table → strands → progress log | kept | `claude-notes/research/2026-07-13-lua-api-mismatch-catalog.md` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Status derived | Epic-lanes generated status.md | kept (3 epics) | `claude-notes/plans/2026-12-05-docx-book-output-epic/status.md` |
| [rue-language/rue](evidence/rue-language-rue.md) | Mechanical check | Normative spec paragraphs each covered by a test; derived site status | kept | `cbadacffb`; `6c8e2c24e` |
| [rue-language/rue](evidence/rue-language-rue.md) | Periodic audit | Spec-audit drift lens | changed (no run visible after 2026-07-03) | `2a182fd41` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Periodic audit | Claims audit by measurement; decision→shipped matrix | dropped (one-shot; matrix after 2026-10-23) | `docs/reviews/intelligence-system-audit-2026-05-29.md`; `INDEX-mod-system.md` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Mechanical check | Ratchets of named-but-missing commands; witness markers | kept | `verification/witness-fixes.json` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Mechanical check | Binding ADRs with named gates | kept | ADR-080; `evaluate.py` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Periodic audit | Readiness matrix re-derived from task files and git | kept (as snapshot) | `docs/process/stable-2.0.0-readiness-matrix-2026-12-03.md` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Standing hand checklist | Hardening Bible status table and ship criteria | dropped (after one epic) | issue-319 Bible |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Mechanical check | DESIGN.md ratchets; release-note probes | kept | `DesignLiteralRatchetTests`; `check-release-probes.sh` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Periodic audit (per commit) | Code-path → intent reconciliation ledger | changed (optional 2026-11-01) | `utils/pre-development/github/singlepage.yaml`; `e538fea541` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Writing the wish to be checkable | Content-hash confirmation stamps on intent docs | dropped (2026-11-01) | `document-confirmation.md` @`434791de34` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Per-change verdict | PR template Vision check per rule + contract class | kept (69% of merged PRs) | `.github/pull_request_template.md` lines 35-62 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Per-unit acceptance | 252 requirements with status and evidence class | kept (hand-maintained) | spec/CONV-conventions.md@9ec118beb lines 937-950 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Per-unit acceptance | LLM obligation extraction, three-run majority, frozen baseline | changed (heavy freeze optional) | `scripts/sc/_obligations_guard.py`; workflow.md §8 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Periodic audit | Epic/task runtime-judgement audits | dropped (one-off) | `docs/gdd/bmad-epic-task-alignment.md` |
| [smsharma/clax](evidence/smsharma-clax.md) | Writing the wish to be checkable | Numeric accuracy-target table as yardstick; audits file issues against it | kept (no status column) | CLAUDE.md lines 378-387; #42, #44 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Standing hand checklist | Release declaration of intent + milestone burndown | changed (criteria unchecked, notes prepended) | `docs/changelog/release-goals.md` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Per-unit acceptance | Mission acceptance matrix with evidence and verifier | kept | `kitty-specs/*/acceptance-matrix.json` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Writing the wish to be checkable | Wayfinder ratified intent/invariant store | proposed (founding decided 2026-11-29; not yet built) | `20-closure.md` decisions 10-12 |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Periodic audit | UX audit "doc says vs reality" with Status today / Gap | dropped (deleted #1947) | `b68fe3c563`; `61a0880c80` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Per-change verdict | Issue review vs code; PR review vs issue | kept | #1682; PR #1686 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Mechanical check | 25 runtime detectors checked hourly against production | kept | `src/eval/rules.ts` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Per-change verdict | Standing owner directions checked per PR | dropped (same day) | `d6631f778`, `db99c99ad` |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Standing hand checklist | ROADMAP lines + STATUS.md "how it was checked" | changed (summary stale) | `docs/ROADMAP.md` lines 49-58 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Mechanical check | Headless-parity table enforced by tests | kept | `crates/ui-egui/tests/headless_parity.rs` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Mechanical check | Rollout status JSON that code requires to match | kept | `scripts/nightly_unix.py:57-73` |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Periodic audit | RFC with dated survey appendix + per-app checkbox issue | kept (one instance, no progress since 2026-11-26) | RFC-0018 Appendix A; issue #95 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Mechanical check | Per-item gap/parity files; headless column that cannot overclaim | decided; per-item files not adopted (no `gaps.d` path in any storytold clone); headless column in use (e.g. storytold/wordcraft `docs/parity-checklist.md` line 35) | RFC-0017, RFC-0044, RFC-0052 |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Standing hand checklist (tracker) | Tracking issue rebuilt from source with verification limit | kept (#778 42/43; #4859 paused) | #778; #4859 |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Status derived | Parity roll-up parsed from app roadmaps | decided-not-adopted (closed unreviewed) | PR #16; PR #21 |
| [storytold (organisation)](evidence/storytold-org-survey.md) | External reference | Target-app parity docs + generated CI-checked parity checklist | changed (generated kept; hand decayed; template not used by later apps) | gridcraft `xtask/src/parity.rs`; filmcraft `3ad5a593` |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Mechanical check | TOML scorecard → generated doc with `--check` | changed (rows rarely flipped since Oct) | `0f955e6c82`; `xtask/src/scorecard.rs` |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Per-unit acceptance | Measured-spec EPIC issues with "Done when" | kept (171 open) | #11374; #18838 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Periodic audit | Rescore PR, arithmetic shown, lower reading wins | kept (occasional) | PR #10199 |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | External reference | Catalog of 529 features + generated checklist; hand parity docs | changed (hand docs decayed; update rule removed 2026-11-20) | `crates/engine/src/catalog.rs`; `eb3186091` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | External reference | Test-suite percentage as progress | changed (demoted to informational) | `conformance-snapshot.json` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Mechanical check | Required-rows table checked against code; R0 capability gate | kept | `scripts/bench/test-project-rows.mjs` lines 218-296; PR #17847 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Per-unit acceptance | Spec Kit tasks and constitution | dropped (2025-12-24) | `specs/009-cloud-marketplace/tasks.md` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Mechanical check | ADR + card BA "verified in code" + CI guards | kept | `docs/wip/4160/ba.md`; 92 guards |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Periodic audit | Wayfinder decision map with claim re-verification | dropped (2026-09-21) | #5269, #5270 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Standing hand checklist | Card tracker DONE/PARTIAL/MISSING | dropped (deleted with engine) | `docs/card_tracker.md`; `47da3f6c` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | External reference | Per-case expectations vs recorded battles, coverage badge | kept | `conformance/reference-expectations/<version>.json` |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Mechanical check | Fidelity ledger with build-enforced notes | changed (largely unmaintained since mid-Oct) | `b41cf9b6` (#39) |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Periodic audit | Post-mortem of v1 against the stated wish, then restart | kept (frozen doc) | `docs/LESSONS_LEARNED.md` |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | External reference | Generated per-component checklist, every row ticked or justified | kept | `tools/ionic-api.js`; PROCESS.md l.55-57 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Standing hand checklist | STANDARDS.md bar/why/status/evidence, gaps printed at session start | kept | STANDARDS.md; `standards_check.py` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Periodic audit | Pay-for-itself scorecard keep/fix/delete | kept (run once) | PR #38 |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Per-unit acceptance | Owner evaluation → F-items with pre-stated close checks | kept | master TODO §6; `3d195ee8e` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Mechanical check | Requirement control plane with machine-certified % | changed (0.00% since 2026-10-25, not regenerated) | `a232e2db0` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | External reference | Migration feature checklist; harness-filed regression issues driven to 0 | dropped (deleted after cutover, by design) | `3c905a9f4`, `a40bc5fd0`; #663 |
| Method: [Agent OS](evidence/methods/agent-os.md) | Per-unit acceptance | v1 `/analyze-product`; roadmap/task checkboxes | dropped (v2 / v3) | `instructions/analyze-product.md@5c48261`; Discussion #284 |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Per-unit acceptance | PRD → task checklist; "Assess Current State" step | dropped (2025-11-05) | `efbffaa`; PR #61 |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Per-unit acceptance | Task AC + DoD + board | kept | task-creation.md@b52fc8b4 |
| Method: [Beads](evidence/methods/beads.md) | Per-unit acceptance | Acceptance fields; status is the closer's claim | kept | `engdocs/PROJECT_CHARTER.md` @ b9fabb2 |
| Method: [BMAD](evidence/methods/bmad-method.md) | Per-unit acceptance | Requirement IDs traced to stories; epic retrospective verdict | kept (trace new in v7.2) | finish-an-epic.md L14-39; CHANGELOG L27 |
| Method: [CCPM](evidence/methods/ccpm.md) | Per-unit acceptance | PRD → tasks; fixed "all acceptance criteria met" on close | kept | `sync.md` line 198 |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Status derived | "Progress is derived, not stored"; plan status removed | changed (2026-04/06) | #666; #921 |
| Method: [Conductor](evidence/methods/conductor.md) | Per-unit acceptance | Track plans with `[x]`, phase verification | kept (converge loop requested) | https://github.com/gemini-cli-extensions/conductor/issues/189 |
| Method: [Decision records](evidence/methods/decision-records.md) | Writing the wish | ADR status field; MADR Confirmation | changed (status field removed in one adopter's answer) | PR #1507; mattpocock/skills#822 |
| Method: [GSD](evidence/methods/gsd.md) | Per-unit acceptance → Status derived | VERIFICATION truths; status derived from disk | changed (2026-08-02) | #2562 `137f3fbb9`; ADR-1817 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Per-unit acceptance | validate-gap result written to research.md; validate-impl GO/NO-GO report not persisted | kept | `kiro-validate-impl/SKILL.md`; cc-sdd#162 |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Standing hand checklist | progress.md prose; integrity check proposed | decided-not-adopted | https://github.com/nickbaumann98/cline_docs/pull/3 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Per-unit acceptance | Task ticks; advisory `verify`; Intent/Change/Reality exploration | proposed (#2334) | https://github.com/Fission-AI/OpenSpec/issues/2334, /2335 |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Periodic audit | PLANNING gap analysis specs vs code | kept (magpie added evidence rule) | `files/PROMPT_plan.md@88d488a`; magpie `fdb56da8` |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Periodic audit (per ticket) | Research file:line map; validate_plan | kept | `.claude/commands/research_codebase.md` @ `99abe673`; `validate_plan.md` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Per-unit acceptance | `converge` gap tasks until "Converged" | rarely used (3 of 354 adopter tasks.md files) | templates/commands/converge.md |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Per-unit acceptance | Task-tick dashboard; coverage reviewer declined | decided-not-adopted (#186, #152) | `src/core/parser.ts` |
| Method: [Superpowers](evidence/methods/superpowers.md) | Per-unit acceptance | Spec-compliance review per branch; plan ticks missing | proposed (draft PR #2395) | https://github.com/obra/superpowers/issues/1075 |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Per-unit acceptance | PRD parsed into tasks; a product-vision "North Star" asked for and put out of scope | decided-not-adopted (#152) | #152; README.md@c0c98d36 l.222 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Standing hand checklist | Task dashboard; "merged" from a link alone | kept | https://github.com/kunchenguid/tasks-axi/issues/88 |
| Method: [Vision](evidence/methods/vision.md) | Writing the wish to be checkable | Short accept/resist rules from history and hypotheticals | kept (three repositories with two owners add per-change checks: the author's own kunchenguid/firstmate and kunchenguid/no-mistakes, and sirixdb/sirix) | SKILL.md:100-113, 180-217 |

## What was tried and dropped

Dropping is the normal life of a practice in these projects, often within days and sometimes within hours: elie222/rakazo removed its feature map and verify-app skill 4 hours after adding them, Runfusion/Fusion tried Beads for about 27 minutes, and nick-boey/Homespun dropped Spec Kit after about 22 hours.[^25] The kinds dropped most often are hand-kept status, files that every change edits, machine output committed to git, in-repo trackers, method ceremony, autonomous pipelines and blocking gates. Many drops carry no stated reason, and many leave files behind that still assert old state. Chapter [15](guide/15-tried-and-dropped.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [2389-research/orrery](evidence/2389-research-orrery.md) | Hand-kept status | `future_work.md`, folder lifecycle, design-doc checklist | dropped | `docs/active/future_work.md`; 58498de |
| [2389-research/orrery](evidence/2389-research-orrery.md) | Autonomous pipelines | Jiffy issue-to-agent bot | dropped | https://github.com/2389-research/orrery/issues/112 |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Machine output in git | chat transcripts in commit bodies | dropped | `20f730a67` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Gates and bots | `actions/stale` → own `scripts/issues.py` | changed | `f30225db9` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Autonomous pipelines | in-repo multi-agent SDLC pipeline | dropped | `c57feac` |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Packaged-method ceremony | Spec Kit removed, principles kept | changed | https://github.com/AntaresAndBharani/crosstrainingapp/pull/724 |
| [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) | Deferred lists | exhaustive follow-up triage | dropped | `.antigravity/tasks/backlog-triage.md` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Trackers | `bd` → `br` after data loss | changed | `33a3084e6` |
| [Dicklesworthstone/asupersync](evidence/Dicklesworthstone-asupersync.md) | Branches and worktrees | ban after 53 worktrees; file reservations | kept (ban) | `572406e18` |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Gates / hosted CI | Actions forbidden; local release gate | changed | `cee4e614` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Decision records | register and ADRs stopped | dropped | `docs/decision_register.jsonl` |
| [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) | Branches and worktrees | ban after 357 worktrees | kept (ban) | AGENTS.md lines 71-84 |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Hand-kept status | parity ledger frozen | dropped | `ae6715e1` |
| [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) | Machine output in git | cross-model review files deleted | dropped | `809953b7` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Copies of instructions | per-model prompts + sync → one lean prompt | changed | `cd7829302` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Trackers | Beads retired | dropped | `5fd54dd3e` |
| [EmpiricaAI/empirica](evidence/EmpiricaAI-empirica.md) | Human approval | PR per change for own work | dropped | REST PR list |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Packaged-method ceremony | stock Conductor TDD/coverage/git notes | dropped | `609db51` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Gates | per-slice gates, clippy, workspace sweep | dropped | `3c225eb`; `64bf76f` |
| [Escherbridge/fractalengine](evidence/Escherbridge-fractalengine.md) | Machine output in git | tracked QA evidence | dropped | `accda61` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Hand-kept status | `/goal` checklist; successive master lists | dropped | `b8fe1072e` |
| [FHFHockey-dev/fhfhockey.com](evidence/FHFHockey-dev-fhfhockey.com.md) | Packaged-method ceremony | ai-dev-tasks process rule deleted, then restored unchanged two months later | kept (restored) | `0f2658b4`; `d75f8f91` ([evidence/methods/ai-dev-tasks.md](evidence/methods/ai-dev-tasks.md)) |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Decision records | central ADR log → per-WP decisions | changed | `b77013d` |
| [HadrienT/quant-modeling](evidence/HadrienT-quant-modeling.md) | Hand-kept status | roadmap §0 status table, stale in place | dropped | `ad72442` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Machine output in git | evidence packets 7.4 GB | dropped | `6a0b6441` |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Human approval | second-identity approval; seal machinery | dropped | `0eaa531a`; issue #410 |
| [Hexalith/Hexalith.EventStore](evidence/Hexalith-Hexalith.EventStore.md) | Packaged-method ceremony | BMAD output removed, BMAD reinstalled, v7 migration | changed | `549c3556` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Hand-kept status | README live board | dropped | `0dde9e83` |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | Copies of instructions | vendor files → AGENTS.md | changed | BACK-896 |
| [MrLesk/Backlog.md](evidence/MrLesk-Backlog.md.md) | History in instructions | 873-line guide → nudge + guides | changed | BACK-899 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Packaged-method ceremony | Spec Kit + agent team, one feature | dropped | #361 |
| [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) | Hand-kept status | hand config reference → generator + test | changed | `test/config/config-reference.test.ts` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Machine output in git | task state out of git | changed | `abdcc15d0` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Trackers | Beads, 27 minutes | dropped | `43456664c` |
| [Runfusion/Fusion](evidence/Runfusion-Fusion.md) | Gates | file-claim check; release gate; line cap advisory | dropped | `1e7f510ee` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Packaged-method ceremony | in-house SDD → Superpowers | changed | `2026-08-18-superpowers-sdd-migration-design.md` |
| [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) | Copies of instructions | path-scoped rules → nested AGENTS.md | changed | ADR-0038 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Copies of instructions | two files → AGENTS.md only | changed | #428 |
| [TeFuirnever/Murmur](evidence/TeFuirnever-Murmur.md) | Hand-kept status | strategic plan frozen | dropped | `[20260731_StrategicPlan_Freeze]` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Packaged-method ceremony | HumanLayer commands → Codex skill | dropped | `62d63209e` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Autonomous pipelines | cost-aware model routing | dropped | `3e2147932` |
| [ZeromatterOSS/slug](evidence/ZeromatterOSS-slug.md) | Restart | V1 archived, V2 restart | changed | `c4e73a5f9` |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Autonomous pipelines | earned automation never read | dropped | roadmap E34 |
| [abdelrahmannasr/yadflow](evidence/abdelrahmannasr-yadflow.md) | Human approval | auto-release → human release | changed | E105, #201 |
| [anthropics/claudes-c-compiler](evidence/anthropics-claudes-c-compiler.md) | Hand-kept status | README scoreboard; completion reports | dropped | `99c9052f`; `0ce5fbfa` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Shared file per change | committed ledger out of git | dropped | `dfe2540f2` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Gates | doc gates advisory; receipt gate removed | changed | #1421; `2f3c1fd54` |
| [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) | Copies of instructions | AGENTS.md generated + sync gate | kept | `70e1a7b55` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Trackers | ai-trackdown → Linear → GitHub | changed | `af9b0622b`; `c110f5ecf` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Human approval | direct-to-main → PR | changed | `a556c4605` |
| [bobmatnyc/claude-mpm](evidence/bobmatnyc-claude-mpm.md) | Memory stores | kuzu-memory → trusty-memory | changed | `e66b3048e` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | History in instructions | CLAUDE.md session log split out | changed | `3baa703` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Hand-kept status | hardcoded counts → git command | changed | `e6d5876` |
| [bulletbiter99/air-action-sports](evidence/bulletbiter99-air-action-sports.md) | Handoffs | per-milestone prompts → one next-session.md | changed | `98204e9` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Autonomous pipelines | Ralph loop and plugin | dropped | `b92419d15d` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Human approval | asking each side decision → majority vote | changed | evidence text 2026-11-03 |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Deferred lists | umbrella issues closed | dropped | #1455 → #1699 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Hand-kept status | feature map v1 (4 hours) | dropped | #4776 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Deferred lists | TODO.md → no-hedge ratchet | changed | `545f2bc39`; #4746 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Gates | prose rules → "checks instead of prose" | changed | #7773 |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | Handoffs | handoff docs → one RESUME STATE | changed | `30f3c34` |
| [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | History in instructions | dated decision log out of CLAUDE.md | changed | `CLAUDE.md` L78 |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Trackers | Task Master, Beads → product tracker | dropped | `9077a450`; `96e5e607` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Gates | PR-Agent suggestions out of merge gate | dropped | `pr-agent-automerge.yml` |
| [exponential-im/exponential](evidence/exponential-im-exponential.md) | Deferred lists | `/to-expo` → `/to-tickets` | changed | `158922dd` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Trackers | JSONL in git → Dolt, private ledgers | changed | `d99222d89` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Human approval | crew direct push → PR | changed | `db7698956` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Copies of instructions | formulas in two places → one source | changed | `3812c2bb` |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | History in instructions | role-template compression regrew | dropped | evidence text |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Hand-kept status | Superpowers plan checkboxes | dropped | eca60b7c |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Human approval | PRs for own work → local merges | dropped | evidence text |
| [gematik/zero-lab](evidence/gematik-zero-lab.md) | Branches and worktrees | one branch per task → several | changed | TASK-260 |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Hand-kept status | `IMPLEMENTATION_STATUS.md` → `fix_plan.md` | changed | `75e028c` |
| [ghuntley/cursed](evidence/ghuntley-cursed.md) | Memory stores | accumulating AGENT.md → fixed AGENTS.md | changed | evidence text |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Autonomous pipelines | six landing systems → channels; githerd retired | changed | `2026-10-25-channels-pipeline-adopted.md` |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | Human approval | no questions in rounds, hook-enforced | changed | evidence text 2026-11-15 |
| [graphty-org/graphty-monorepo](evidence/graphty-org-graphty-monorepo.md) | History in instructions | 133 KB CLAUDE.md → 30 KB budget | changed | PR #5394 |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Gates | documentation gates removed | dropped | `5ab2d4153`; `852f56cb1` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Copies of instructions | AGENTS mirror → pointer; second changelog removed | changed | `80b2c2bb5` |
| [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) | Deferred lists | per-audit DEFERRED → one debt register | changed | `67b21c7a9` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Human approval | branch-per-change dropped | dropped | `f4f9ef4cf` |
| [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) | Packaged-method ceremony | Superpowers files blocked by name | dropped | evidence text |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Trackers | Issues → beads | changed | `f40a73ac` |
| [jeffreyp/goread2](evidence/jeffreyp-goread2.md) | Copies of instructions | AGENTS + Copilot → CLAUDE.md | changed | `03360dfd` |
| [jlevy/squares](evidence/jlevy-squares.md) | Gates | regression budgets advisory | changed | `think-g4n9` |
| [jlevy/squares](evidence/jlevy-squares.md) | Handoffs | dated handoffs → SYNOPSIS section | changed | evidence text |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Shared file per change | Unreleased section → fragments | changed | `5ebd5f34` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Hand-kept status | Implementation Status section | dropped | `377d8dd7` |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Gates | source-grep tests → behavioural tests | changed | `a2d5f264` |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Copies of instructions | symlink → `@AGENTS.md` import | changed | #2512 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Machine output in git | evidence → orphan branch | changed | `89152aaf` |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Autonomous pipelines | durable reviewer session; revalidation restart | dropped | `f2538db8`; `7e00a9d2` |
| [lraulin/planner](evidence/lraulin-planner.md) | Copies of instructions | CLAUDE.md symlink dropped | dropped | `bc848277` |
| [lraulin/planner](evidence/lraulin-planner.md) | Packaged-method ceremony | Agent OS commands → skills | changed | `79a693ac` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Trackers | ROADMAP.md → JSON → Beads → Fleece | changed | `c029ef7a` |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Packaged-method ceremony | Spec Kit one day → OpenSpec | dropped | `17d5228a` (#773) |
| [nick-boey/Homespun](evidence/nick-boey-Homespun.md) | Gates | lint out of PR gate | dropped | `f00a6d2e` |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Packaged-method ceremony | GSD; session-setup hook | dropped for GSD (`.planning/` abandoned 2026-06-28; enforcement block made optional in `29e9fc392`); session-setup removal not shown in the repository | `tasks/claude-code-audit-report.md` (`29e9fc392`) l.13, l.91; l.99 |
| [peterjpitcher/the-anchor-management-tools](evidence/peterjpitcher-the-anchor-management-tools.md) | Review bots | Gemini review, 51 failed | dropped | `85a465518` |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Shared file per change | README counts; sequential ADR numbers | changed | https://github.com/pmatos/jsse/pull/572 |
| [pmatos/jsse](evidence/pmatos-jsse.md) | Human approval | CI Claude review on owner PRs | dropped | #639 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Trackers | Beads → beads_rust → braid | changed | migration plan |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Machine output in git | session logs | dropped | `c4cda1c1` |
| [rue-language/rue](evidence/rue-language-rue.md) | Hand-kept status | hand figures → derived from gate | changed | `6c8e2c24e` |
| [rue-language/rue](evidence/rue-language-rue.md) | Packaged-method ceremony | slash-command SDLC deleted | dropped | `b71a5bdf7` |
| [rue-language/rue](evidence/rue-language-rue.md) | Trackers | Beads → Linear | changed | `3a417999f`; `df2994c8b` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Machine output in git | auto-checkpoint commits | dropped | `2175d9849` |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Gates | truth-scoring CI | dropped | `0fc8e186e` |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Gates | LLM ADR workflows → deterministic gates | changed | https://github.com/rvdbreemen/OTGW-firmware/pull/504 |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Trackers | MCP enforced → CLI | changed | `2edd6ac5` |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Trackers | TRACKER.md → Beads → Issues | changed | #134 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Gates | arch-lint, nightly, post-merge removed | dropped | #508; #3734 |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Packaged-method ceremony | HumanLayer commands collapsed, recorded in REMOVED_COMMANDS.md | changed | `d61472797f` |
| [singlepagestartup/singlepagestartup](evidence/singlepagestartup-singlepagestartup.md) | Gates | confirmation stamps; fail-closed preflight optional | dropped | `e538fea541` |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Shared file per change | CHANGELOG/LESSONS → fragments | changed | DEVELOPMENT.md §9 |
| [sirixdb/sirix](evidence/sirixdb-sirix.md) | Machine output in git | data dumps out; machine-checked records in | changed | `fb9ca8ad3`; CONV-103 |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | History in instructions | monolithic AGENTS.md → router | changed | `43bad55` |
| [skyoxu/lastking](evidence/skyoxu-lastking.md) | Deferred lists | per-task decision logs → technical-debt.md (old files left active) | changed | `704880b` |
| [smsharma/clax](evidence/smsharma-clax.md) | Autonomous pipelines | unattended GPU loop; Ralph | dropped | `60a9eb7`; `1cd05be` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Autonomous pipelines | SkyKitty fleet switched off | dropped | `docs/development/agent-fleet.md` |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Shared file per change | shared changelog → fragments | changed | evidence text 2026-11-01 |
| [storytold (org survey)](evidence/storytold-org-survey.md) | Copies of instructions | private craftrules and RFC-0006 blocks → one shared AGENTS.md | changed | RFC-0072; `f9b72468b4` |
| [storytold (org survey)](evidence/storytold-org-survey.md) | Human approval | direct worktree merges → PR ruleset; ask before irreversible | changed | [evidence file](evidence/storytold-org-survey.md) |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Shared file per change | RFC numbers → PR numbers; progress bumps → fragments (decided) | changed | `rfcs/0076-rfc-numbers.md` |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Decision records | immutable RFCs → in-place amendment | changed | #107 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Hand-kept status | roadmap-history archive rule | decayed (rule still in ROADMAP; last archive edit 2026-11-10) | `8638d6b7`; `c0661697` |
| [storytold/craft-libs](evidence/storytold-craft-libs.md) | Deferred lists | aggregated follow-ups → one per finding | changed | evidence text |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Duplicate surfaces collapse (as in the copies family) | separate review app folded into one tray app | changed | #41 |
| [storytold/craft-skills](evidence/storytold-craft-skills.md) | (none) | nothing tried and abandoned | — | [evidence file](evidence/storytold-craft-skills.md) |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Hand-kept status | hand sidebar → derived; hand translation rejected | decided-not-adopted | https://github.com/storytold/craft-wiki/pull/10 |
| [storytold/photocraft](evidence/storytold-photocraft.md) | Shared file per change | hand progress docs → EPIC issues and batch | changed | #11374 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Deferred lists | unfiltered follow-ups → bar and cap | changed | `4d3246dc6` |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Decision records | contributor ADR and plan PRs | proposed | PR #72; PR #64 |
| [storytold/vectorcraft](evidence/storytold-vectorcraft.md) | Hand-kept status | local plan/STATUS.md demoted | dropped | `f363f0a3e0` |
| [storytold/wordcraft](evidence/storytold-wordcraft.md) | Human approval | human squash-merging → AutoCraft | changed | autocraft-bot merge commits from 2026-12-02 (e.g. `c19bf1371`); #10247 |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Shared file per change | claim board and claim files | dropped | `6e5d1d2d8b` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Autonomous pipelines | orchestrator; campaign protocol | dropped | `d50659ea98`; `4c9be6d7ce` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Gates | PR-body gate; full CI per merge | dropped | `e7f30b4ba0`; `5a1aa359de` |
| [tsz-org/tsz](evidence/tsz-org-tsz.md) | Restart | whole compiler rewrite | proposed | PR #17847 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Packaged-method ceremony | Spec Kit tooling removed; constitution and specs left in the tree, unused | dropped (tooling removed 2025-12-03 and 2025-12-24; files stale) | `dce637fd9`; `3c7852ac8`, `b0886ecad` |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | History in instructions | incident-history CLAUDE.md → rules only | changed | `4ac94b681` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Shared file per change | single log and indexes removed; ADR index re-added | changed | #5450; `c8411c567` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Memory stores | Serena memories → docs wiki | changed | #5924 |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Hand-kept status | card tracker; fidelity ledger | dropped (card tracker, deleted 2026-10-08); changed (fidelity ledger kept but largely unmaintained since mid-October) | `47da3f6c`; `b41cf9b6` (#39) |
| [voonhous/crforge](evidence/voonhous-crforge.md) | Restart | original engine replaced by battle core | changed | PR #42 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Restart | v1 abandoned for v2 | changed | LESSONS_LEARNED l.6-8 |
| [wdcossey/Avonic](evidence/wdcossey-Avonic.md) | Human approval | mid-flight plan gate → review once at PR | changed | `78919751` |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Memory stores | mempalace decommissioned | dropped | PR #44; #53–#63 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Shared file per change | union merge → fragments | changed | #510; #587 |
| [williamblair333/Uncle-J-s-Refinery](evidence/williamblair333-Uncle-J-s-Refinery.md) | Human approval | branch protection after losses | kept | PR #108 |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Hand-kept status; generated view | execution tracker; certified completion % | dropped (execution tracker frozen after 2026-09-30); changed (certified % is generated, and has read 0.00% without regeneration since 2026-10-25) | `docs/AURA_EXECUTION_TRACKER.md`; `docs/AURA_PROGRESS.md`; `artifacts/reqproof` |
| [youngbryan97/aura](evidence/youngbryan97-aura.md) | Machine output in git | CP checkpoint commits | dropped | 1,527 subjects (last CP1087, 2026-09-05) |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Gates and hooks | port-kill hook removed with a "do not re-add" note | dropped | `1039ad16a` |
| [zudolab/zudo-doc](evidence/zudolab-zudo-doc.md) | Hand-kept status | prose pin map → run the check | changed | `a1d8c96d1` |
| Method: [Agent OS](evidence/methods/agent-os.md) | Packaged-method ceremony | author removed decisions.md, verification bloat, agents | changed | v1.4.1; v2.1.0; v3.0.0 `1be88b0` |
| Method: [AGENTS.md convention](evidence/methods/agents-md.md) | Copies of instructions | aliases collapse to AGENTS.md; no pruning rule | kept | [evidence file](evidence/methods/agents-md.md) |
| Method: [AI dev tasks](evidence/methods/ai-dev-tasks.md) | Packaged-method ceremony | approval loop and process file removed by author | dropped | `692b95b` |
| Method: [Backlog.md](evidence/methods/backlog-md.md) | Trackers | MCP surface removed in 2.0 | dropped | `38e220d1` |
| Method: [Backpass](evidence/methods/backpass.md) | History in instructions | one run, then hand edits regrow | dropped | https://github.com/kunchenguid/backpass/issues/111 |
| Method: [Beads](evidence/methods/beads.md) | Trackers | JSONL sync removed | dropped | v0.56.0 |
| Method: [BMAD](evidence/methods/bmad-method.md) | Packaged-method ceremony | core skills 14 → 8; v7 rebuild | changed | v6.11.0; v7.0.0 |
| Method: [CCPM](evidence/methods/ccpm.md) | Autonomous pipelines | specialised agents removed in v2 | dropped | `af74666` |
| Method: [Compound engineering](evidence/methods/compound-engineering.md) | Deferred lists | file-based todos removed; `retire_when` added | changed | #635; #1772 |
| Method: [Conductor](evidence/methods/conductor.md) | Hand-kept status | setup state file replaced by inference | changed | `68a2a2c` |
| Method: [Decision records](evidence/methods/decision-records.md) | Decision records | supersede links → amend in place or delete | changed | https://github.com/mattpocock/skills/issues/1114 |
| Method: [GSD](evidence/methods/gsd.md) | Packaged-method ceremony | ISSUES.md removed; intelligence removed then restored | changed | 1.4.24; 1.9.2; 1.33.0 |
| Method: [Kiro-style specs](evidence/methods/kiro-specs.md) | Packaged-method ceremony | progress field removed; Ralph support added then removed | dropped | `aaaded0`; `db4314f` |
| Method: [Memory bank](evidence/methods/memory-bank.md) | Memory stores | six-file split not sustained | dropped | Roo issue #38 |
| Method: [OpenSpec](evidence/methods/openspec.md) | Hand-kept status | archive step skipped by some adopters | partly (skipped in ProjectAtlas and recent open-second-brain; done in chatinho, yubarta, KCloud while active) | ProjectAtlas `396e9f8` (the only archive in 103 change folders) |
| Method: [Ralph loop](evidence/methods/ralph-loop.md) | Autonomous pipelines | bash runner dropped by adopters | dropped | agro `ac8aa433` |
| Method: [Research, plan, implement](evidence/methods/research-plan-implement.md) | Packaged-method ceremony | classic command set deleted; thoughts init deprecated | dropped | `d8197bab` |
| Method: [Spec Kit](evidence/methods/spec-kit.md) | Hand-kept status | spec Status field never maintained | dropped | [evidence file](evidence/methods/spec-kit.md) |
| Method: [Spec Workflow MCP](evidence/methods/spec-workflow-mcp.md) | Packaged-method ceremony | whole method dropped after burst | dropped | adopter table (in all 9 adopters at least 85% of `.spec-workflow` commits fall in two consecutive months) |
| Method: [Superpowers](evidence/methods/superpowers.md) | Packaged-method ceremony | reviewer loops removed; plans deleted | changed | v5.0.6; `9f4bd1b` |
| Method: [Taskmaster](evidence/methods/taskmaster.md) | Trackers | bursts then silence; schema outlives tool | dropped | #1637 |
| Method: [tasks-axi](evidence/methods/tasks-axi.md) | Trackers | Beads backend requested for multi-machine fleets (#63); one fork (software-factory) vendored the tool and added it | proposed | #63 |
| Method: [Vision](evidence/methods/vision.md) | Decision records | committed answers file dropped by the method; adopters keep them | changed | `7a20c38` (#2) |

## Teams

Most repositories have one person deciding. The team cases are pairs and small groups, one owner facing a crowd of outside contributors and their agents, one large organisation (`storytold`), and owners who take no outside work. With a second person, private rules become committed text, claims on work appear, and review moves to machine gates plus a named human ruling: kenn-io/msgvault's ruleset requires no human approval, and gastownhall/beads switched to PR-by-default because Gas City "expects a standard PR-based workflow".[^26] The team evidence is thin; much team work lives in trackers that could not be read. Chapter [17](guide/17-alone-or-in-a-team.md).

| Repository | Practice family | What they do | Status | Citation |
|---|---|---|---|---|
| [storytold (org)](evidence/storytold-org-survey.md) | Shared instruction text | Hash-checked block copied to 36 repos | kept (lagging: 0 repos at current text) | RFC-0072; filmcraft #5090 |
| [storytold (org)](evidence/storytold-org-survey.md) | Shared instruction text | Private `craftrules` standards repo | dropped | photocraft `f9b72468b4`; craft-contrib `85ac840` |
| [storytold/.github](evidence/storytold-dotgithub.md) | Shared instruction text | Org default PR template | kept (not enforced) | `dfbe229` |
| [storytold/craft-common-actions](evidence/storytold-craft-common-actions.md) | Shared instruction text | Reusable CI at `@main` | kept | AGENTS.md@18fba6c:69; #490, #516 |
| apache/airflow (via agents-md) (adopter; [AGENTS.md convention](evidence/methods/agents-md.md)) | Shared record | AGENTS.md edits as policy, lazy consensus | kept | https://github.com/apache/airflow/pull/73669 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Shared record | RFCs with comment periods | kept, often bypassed | RFC-0000; #107; #116 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Shared record | Immutable IETF-style RFCs | dropped | RFC-0013; #107/#108 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Shared record | Proposals on triage, roles, review capacity | proposed (open since 10-15) | #8, #9 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Claims | Hive dispatcher leasing issues | proposed, no response | #11 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Shared record | VISION charter amended from outsider's drift review | kept | #4873 → #5001 → #5872 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Shared record | VISION change used to close proposals | kept | #1222; #1390 |
| [spec-kitty/spec-kitty](evidence/spec-kitty-spec-kitty.md) | Shared record | "Operator ruling" relayed by dispatcher | kept | #8028 |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Shared record | Register of the designer's verbatim rulings | changed (moved private) | `0c59f2db`; `000ba163` |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Shared record | Plans record "Decisions locked with" a named colleague | kept | `claude-notes/plans/2026-08-10-project-profiles-port.md` @ d7626915 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Claims | Comment claims, 24 h expiry | kept | standards/claims.md; RFC-0003 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Claims | ROADMAP claim lines | changed (to comment claims 11-20; lines persist) | `ec2087ac`; ROADMAP lines 14-16 |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Claims | Braid `in_progress`; claim by branch creation | kept | [evidence file](evidence/quarto-dev-q2.md) |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Claims | `scrum-master-claim` markers; residual race accepted | kept | #2618; `docs/code-reviews/2026-08-09-shutdown-race-eventbus-publish-503.md` lines 13-20 |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Claims | Single writer per worktree; leases | kept | CLAUDE.md 64-82; AGENTS.md 52-75 |
| [smsharma/clax](evidence/smsharma-clax.md) | Claims | Named session owns a branch | kept | plans/2026-10-18-cl-differentiability.md line 21 |
| [rue-language/rue](evidence/rue-language-rue.md) | Claims | Agents claim only Linear Todo | kept, refined | AGENTS.md:216; `53d023bc8`; `629d88cd7` |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Contribution gate | Fork cap: 1 unreviewed per stack, 10 open | kept | AGENTS.md@2f0a9679 line 55 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Agent triage | "Speaking as …'s firstmate", contract class, stamps | kept, grew 0/39 → 64/64 | #9051 → #9053; #9042 |
| [kunchenguid/no-mistakes](evidence/kunchenguid-no-mistakes.md) | Agent triage | Auto-merge restore/opt-in; hold new-default | kept | #1517; #1128 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Agent triage | Claude labels and dedupes issues | kept | .github/prompts/issue-triage.md at c3678c9 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Agent triage | Factory auto-triage bot | kept | [evidence file](evidence/gastownhall-beads.md) |
| [quarto-dev/q2](evidence/quarto-dev-q2.md) | Agent triage | Nightly autofix with scope gate | kept | `.claude/workflows/nightly-autofix.js`; `.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Agent triage | Every bot issue and PR marked "_AI-generated … Not a maintainer decision._" | kept | #927, #1095 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Contribution gate | no-mistakes attestation; `full-ci` label; owner exempt | kept | CONTRIBUTING.md 6-7; c9da5523 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Contribution gate | Default user/operator role, no upstream publication | kept | #7172 |
| Dicklesworthstone ([asupersync](evidence/Dicklesworthstone-asupersync.md), [mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md), [frankensqlite](evidence/Dicklesworthstone-frankensqlite.md)) | Contribution gate | Refuse outside contributions | kept | README.md@6a434c402 3730-3734; README.md@5ba7865e:2600; frankensqlite README line 3432 |
| [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) | Re-implement | Claude reviews outside PRs, owner implements | kept | #193 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Re-implement | Fix-merge, then PR Sheriff replacements | changed, then stalled (last merge #4568) | mayor.md.tmpl; #4468 → #4491 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Solo to team channels | Block insiders' PRs | kept | block-internal-prs.yml |
| [ruvnet/ruflo](evidence/ruvnet-ruflo.md) | Re-implement | Integrate and sweep PRs | kept | `89a00242b`; `810b13dcd`; #5265 |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Re-implement | Maintainers supersede contributor stacks | kept | 32 "Supersedes" PRs (#1287, #1288, #1616) |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Re-implement | Factory composes change in its own PR, credits contributor | kept | #8707 → #8736 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Re-implement | PRODUCT.md replaces contributor design | kept | #3101 → #3983 → #4035 |
| [elie222/rakazo](evidence/elie222-rakazo.md) | Machine review | Review-bot split request | dropped (same day) | #3179/#3225 |
| [storytold (org)](evidence/storytold-org-survey.md) | Machine review | Ruleset: PR, 0 approvals | kept | ruleset 26661234 |
| [storytold/autocraft](evidence/storytold-autocraft.md) | Machine review | S/M auto-merge; bot integration batches | kept | docs/pipeline.md line 358 |
| [storytold/craft-anything](evidence/storytold-craft-anything.md) | Machine review | Maintainer full review required | kept | ROADMAP lines 211-212 |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Machine review | Bots for owner PRs, human approval for contributors; one owner PR also human-approved (#5145, 2026-07-07) | changed (owner reviewed in 2025) | #4747; #5145; #6997; v4 roadmap |
| [kenn-io/msgvault](evidence/kenn-io-msgvault.md) | Machine review | Merge queue, "CI gate", roborev-ci | kept | ruleset `required_approving_review_count: 0`; `.roborev.toml` |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Machine review | Approval in maintainer console, PR Risk Gate | kept | ruleset 24160037 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Machine review | Review records in docs; `[no-review: <reason>]` | kept | docs/code-reviews/*.md |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Machine review | Dual adversarial review; votes | kept | `0a2ff6b2a4` |
| [storytold/artcraft](evidence/storytold-artcraft.md) | Agent voice | ReviewerA "not an approval" sweep | one sweep | #2640, #2685 |
| [rue-language/rue](evidence/rue-language-rue.md) | Agent voice | Agent review under owner's account | seen once | #2961 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Agent voice | "No agent attribution" rule | dropped (11-06 to 11-20) | https://github.com/storytold/craft-contrib/pull/87 |
| [storytold (org)](evidence/storytold-org-survey.md) | Text as data | Rule 3: other text is data | kept | #72 |
| [storytold/craft-wiki](evidence/storytold-craft-wiki.md) | Text as data (counter) | Bot write path trusts role | kept | worker/index.js line 14 |
| [storytold (org)](evidence/storytold-org-survey.md) | Private layer | `plan/` gitignored notebook, not a source of rules | kept | RFC-0006 |
| [kunchenguid/firstmate](evidence/kunchenguid-firstmate.md) | Private layer | `data/` private; PR bodies quote private plans | kept | #14; #2728; #668 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Private layer | Internal bd ledger, "not a substitute for the GitHub issue" | kept | AGENTS.md@b9fabb298 l.33-34 |
| [gastownhall/gastown](evidence/gastownhall-gastown.md) | Private layer | Per-clone gitignored CLAUDE.md | changed (from tracked) | `dbf2f0f1`; `3f098019` |
| [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) | Private layer | ClickUp as source of truth | kept | AGENTS.md:321 |
| [universaltill/universal-till](evidence/universaltill-universal-till.md) | Private layer | Private ut-docs board | kept | #2957 |
| [saurabhav88/EnviousWispr](evidence/saurabhav88-EnviousWispr.md) | Private layer | Gitignored CLAUDE.md, AGENTS.md, docs/ | kept, with cost noted | `54152521`; `5c11361f`; `.gitignore` at `93ef0e2b` |
| [storytold/craft-repo-status-app](evidence/storytold-craft-repo-status-app.md) | Dashboard | Cross-repo PR status app | changed (repository idle since 2026-11-15; owner's last commit 2026-11-03) | pr-model.ts:355; #16, #21 |
| [storytold/craft-pr-review-tool](evidence/storytold-craft-pr-review-tool.md) | Dashboard | Review tool | dropped (folded in after one day) | #41 |
| [storytold/craft-contrib](evidence/storytold-craft-contrib.md) | Dashboard | Adoption tracker issue | stale | #95 |
| [gastownhall/beads](evidence/gastownhall-beads.md) | Solo to team channels | Crew direct push → PR-by-default | changed | `db7698956` |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Solo to team channels | Direct push → PR-only | changed | [evidence file](evidence/climate-federation-legoESM.md) |
| [climate-federation/legoESM](evidence/climate-federation-legoESM.md) | Private layer | Loop cannot push; "The human pushes after reviewing" | dropped (loop not run since 2026-07-30; the setting remains in `.ralphrc`) | `604ee4698c` |
| [smsharma/clax](evidence/smsharma-clax.md) | Solo to team channels | Founder direct commits → second person's PRs | changed | #14; #24 |
| [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) | Solo to team channels | Copilot PRs → direct push on `dev` | changed | `.github/workflows/evaluate.yml@56548a58` |
| [Aider-AI/aider](evidence/Aider-AI-aider.md) | Contribution gate (none) | Push to main; "Thanks!" to outside PRs | kept | #4748, #4830, #4899 |

## Where repositories disagree

Each line is an open disagreement in the evidence. The guide states it and picks no side. The chapter named owns the discussion.

| Question | One position | The other position | Chapter |
|---|---|---|---|
| Should plans carry status? | Plans are frozen records and never status: [Smana/cloud-native-ref](evidence/Smana-cloud-native-ref.md) (plans/README.md:3-5); [kenn-io/msgvault](evidence/kenn-io-msgvault.md) ("Do not infer completion or approval from a plan's existence or checkboxes", docs/README.md lines 99–100) | Plans carry a `status:` field closed in the PR that completes them: [quarto-dev/q2](evidence/quarto-dev-q2.md) (`8d364377`; `5f8e5c07`) | [02](guide/02-cannot-tell-what-is-done.md) |
| Percent-complete numbers | Refused: [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) ("No current percentage-complete score is justified", `aspnet-backend/docs/ROADMAP.md` line 56); [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) ("No percentage of product completion is inferred from issue counts") | Kept with labels and re-scored, the lower reading winning: [storytold/vectorcraft](evidence/storytold-vectorcraft.md) (https://github.com/storytold/vectorcraft/pull/10199) | [02](guide/02-cannot-tell-what-is-done.md) |
| Record everything, or only what someone will do | Nothing is deleted without written permission: [Dicklesworthstone/mcp_agent_mail_rust](evidence/Dicklesworthstone-mcp_agent_mail_rust.md) (RULE 1; `1291dfbe`) | Prune the backlog to what will be done: [gematik/zero-lab](evidence/gematik-zero-lab.md) (`17ff72e9`, then `60fd9cce` deleted the archived tasks) | [03](guide/03-deferred-things-vanish.md) |
| Ask the owner, or decide and record | "Don't stop to ask" was replaced on 2026-11-06 by shared rule 4, ask before irreversible steps: [storytold organisation](evidence/storytold-org-survey.md) | "The user may be away or sleeping — work autonomously": [jasperfordesq-ai/Project-NEXUS](evidence/jasperfordesq-ai-Project-NEXUS.md) (`CLAUDE.md` lines 168–183, `7a3454374`) | [06](guide/06-decisions-do-not-stick.md) |
| Decision records immutable or amended | Immutable once accepted, "supersede, never edit": [rvdbreemen/OTGW-firmware](evidence/rvdbreemen-OTGW-firmware.md) (`CLAUDE.md:179`) | Amended in place with dated supersession notes: [pmatos/jsse](evidence/pmatos-jsse.md) (`docs/adr/README.md`) | [06](guide/06-decisions-do-not-stick.md) |
| Worktrees or one shared checkout | Each task in its own worktree: [uzh-bf/klicker-uzh](evidence/uzh-bf-klicker-uzh.md) (`AGENTS.md`:167-277) | "NO GIT WORKTREES, NO BRANCHES (owner decision, 2026-12-03)" after 357 registered worktrees stranded work: [Dicklesworthstone/frankensqlite](evidence/Dicklesworthstone-frankensqlite.md) (AGENTS.md lines 53-84, 71-76) | [12](guide/12-work-badly-sized-or-handed-out.md) |
| Should documentation be tested? | "Tests are for code, not documentation": [hatter6822/seLe4n](evidence/hatter6822-seLe4n.md) (`5ab2d4153`) | Tests assert that docs and workflows contain required text: [AntaresAndBharani/crosstrainingapp](evidence/AntaresAndBharani-crosstrainingapp.md) (`ClaudeWorkflows.Static.Tests.ps1`); [PIsberg/llm-fw](evidence/PIsberg-llm-fw.md) (`test/ci/changelogSize.test.ts`) | [08](guide/08-documents-drift-from-code.md) |
| Blocking checks on documents, or reports | Made advisory after they caused 28% of red CI: [aqm857886159/Nomi](evidence/aqm857886159-Nomi.md) (`3bf56a2bd`) | Drift appeared within days once a check became a report: [elie222/rakazo](evidence/elie222-rakazo.md) (130397e50, #7246) | [08](guide/08-documents-drift-from-code.md), [13](guide/13-cannot-read-everything.md) |
| Do model audits help? | An audit found 39 gaps behind "541/541 beads closed": [Dicklesworthstone/beads_viewer](evidence/Dicklesworthstone-beads_viewer.md) (`REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3496-3497) | A reconciliation pass reported "no stale claims found" while listing as open a fix already merged in `5f9df6b`: [erpvarsha-star/forge-os-trial](evidence/erpvarsha-star-forge-os-trial.md) | [14](guide/14-from-wishes-to-checklists.md) |
| Do context files help at all? | No general gain in task success, over 20% more inference cost: "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?", arXiv 2602.11988 ([evidence/literature.md](evidence/literature.md)) | Lower median runtime with AGENTS.md: "On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents", arXiv 2601.20404 (abstract only; full text not read) | [10](guide/10-instructions-keep-growing.md) |

## Limits of the comparison

The tables keep the analyses' rows, and each analysis built its rows from the evidence files, so a row is only as good as one reader's reading of one repository. Before publication, every row's commits, issue and PR numbers and URLs were checked for presence in the evidence file the row links to, and 59 rows were checked by hand against the surrounding text; rows that did not check out were corrected or trimmed. The status column describes one date, 2026-12-09, and most practices are weeks to a few months old, so "kept" means kept so far. The sample is public, found mostly by commit trailers, skewed toward Claude Code and toward tools for running agents, and has about 57 independent owners (Inferred); nothing here says how common a practice is, whether it causes success, or what happens over years. The matrix counts what readers wrote down, not what repositories do. [18](guide/18-limits-of-this-guide.md) sets out these limits in full.

## Notes

[^1]: Packaged methods: GSD, "Typical life is a day to about four and a half months, then stop. 8 of the 10 adopters stopped GSD's phase work" (What happens in use); Spec Workflow MCP, "In all 9 adopters, at least 85% of `.spec-workflow` commits fall within two consecutive calendar months"; see [evidence/methods/gsd.md](evidence/methods/gsd.md) and [evidence/methods/spec-workflow-mcp.md](evidence/methods/spec-workflow-mcp.md).
[^2]: 2389-research/orrery, `docs/superpowers/plans/*.md` (0 `- [x]` across 27 plan files, against 854 `- [ ]`); see [evidence/2389-research-orrery.md](evidence/2389-research-orrery.md).
[^3]: rue-language/rue, `6c8e2c24e` (2026-08-09); see [evidence/rue-language-rue.md](evidence/rue-language-rue.md).
[^4]: jlevy/squares, `packing/defects.yaml` and `defects.md`@06756c7 (of 109 `class: soundness` entries, `detected_by` is review 83 and gate 0); see [evidence/jlevy-squares.md](evidence/jlevy-squares.md).
[^5]: Compound engineering, PR #1979 (2026-11-02); see [evidence/methods/compound-engineering.md](evidence/methods/compound-engineering.md).
[^6]: lraulin/planner, frozen specs under `agent-os/specs/` (status lines `**Status: frozen / complete**`, `agent-os/specs/README.md`:45-48 @9f29b44c); the count of 447 follow-up bullets in 151 plans and at most 10 markers is the evidence reader's; see [evidence/lraulin-planner.md](evidence/lraulin-planner.md).
[^7]: gastownhall/gastown, `.beads/backup/issues.jsonl@94cc8228`; see [evidence/gastownhall-gastown.md](evidence/gastownhall-gastown.md).
[^8]: hatter6822/seLe4n, `4f318ba59` (2026-09-29); see [evidence/hatter6822-seLe4n.md](evidence/hatter6822-seLe4n.md).
[^9]: elie222/rakazo, `2ba72e370` (#7773, 2026-12-04); see [evidence/elie222-rakazo.md](evidence/elie222-rakazo.md).
[^10]: spec-kitty/spec-kitty, wayfinder report finding F-B1-010; layer rules in `tests/architectural/test_layer_rules.py`; see [evidence/spec-kitty-spec-kitty.md](evidence/spec-kitty-spec-kitty.md).
[^11]: storytold/vectorcraft, `40bd6a8811` (2026-11-13) to `dc74e4ed42` (2026-12-04); https://github.com/storytold/vectorcraft/pull/9808; see [evidence/storytold-vectorcraft.md](evidence/storytold-vectorcraft.md).
[^12]: Aider-AI/aider, `CONTRIBUTING.md` line 164; see [evidence/Aider-AI-aider.md](evidence/Aider-AI-aider.md).
[^13]: peterjpitcher/the-anchor-management-tools, `fd4a8be6a` (2026-09-04); see [evidence/peterjpitcher-the-anchor-management-tools.md](evidence/peterjpitcher-the-anchor-management-tools.md).
[^14]: jasperfordesq-ai/Project-NEXUS, `check-cold-wording.mjs` and `docs/VOICE-AND-TONE.md` (2026-11-13/14); see [evidence/jasperfordesq-ai-Project-NEXUS.md](evidence/jasperfordesq-ai-Project-NEXUS.md).
[^15]: aqm857886159/Nomi, `3bf56a2bd` (2026-10-01); docs-autosync.yml@af44312 header; see [evidence/aqm857886159-Nomi.md](evidence/aqm857886159-Nomi.md).
[^16]: elie222/rakazo, 130397e50 (#7246, 2026-11-30); routes added by c866e5fdd/863eb7466 on 2026-12-08; see [evidence/elie222-rakazo.md](evidence/elie222-rakazo.md).
[^17]: pmatos/jsse, https://github.com/pmatos/jsse/pull/572; see [evidence/pmatos-jsse.md](evidence/pmatos-jsse.md).
[^18]: quarto-dev/q2, `.claude/workflows/nightly-autofix.js`; `.claude/skills/autonomously-fix-small-issue/SKILL.md` @ d7626915; PR counts from a GitHub search on 2026-12-09; see [evidence/quarto-dev-q2.md](evidence/quarto-dev-q2.md).
[^19]: AntaresAndBharani/crosstrainingapp, PRs #611 to #753 (verdict comments and `created_at`/`merged_at`); `.github/workflows/prompts/pr-review.md` at `56c4765`; see [evidence/AntaresAndBharani-crosstrainingapp.md](evidence/AntaresAndBharani-crosstrainingapp.md).
[^20]: kunchenguid/no-mistakes, #1128 and #1515 comments; see [evidence/kunchenguid-no-mistakes.md](evidence/kunchenguid-no-mistakes.md).
[^21]: graphty-org/graphty-monorepo, `budgets-and-trust.md` table (the author's measure); `2026-10-18-golden-local-adopted.md`; see [evidence/graphty-org-graphty-monorepo.md](evidence/graphty-org-graphty-monorepo.md).
[^22]: bobmatnyc/claude-mpm, `git log --no-renames --name-status -- '*.md'` over the whole history; see [evidence/bobmatnyc-claude-mpm.md](evidence/bobmatnyc-claude-mpm.md).
[^23]: climate-federation/legoESM, `git ls-tree` at month ends (Mar 23 → Nov 2,480); see [evidence/climate-federation-legoESM.md](evidence/climate-federation-legoESM.md).
[^24]: Dicklesworthstone/beads_viewer, `REALITY_CHECK_BRIDGE_PLAN_2026-09-01.md` lines 3108-3110 and 3496-3497; the swing is the evidence reader's inference from lines 68 and 231; see [evidence/Dicklesworthstone-beads_viewer.md](evidence/Dicklesworthstone-beads_viewer.md).
[^25]: elie222/rakazo, #4755 and #4776; Runfusion/Fusion, `b9ec794f4` → `5301e16ff`, guidance removed in `43456664c`; nick-boey/Homespun, `5c45a0a9` (2026-04-14) → `17d5228a` (2026-04-15, #773); see [evidence/elie222-rakazo.md](evidence/elie222-rakazo.md), [evidence/Runfusion-Fusion.md](evidence/Runfusion-Fusion.md) and [evidence/nick-boey-Homespun.md](evidence/nick-boey-Homespun.md).
[^26]: kenn-io/msgvault, ruleset `required_approving_review_count: 0`; gastownhall/beads, `db7698956` (2026-04-15); see [evidence/kenn-io-msgvault.md](evidence/kenn-io-msgvault.md) and [evidence/gastownhall-beads.md](evidence/gastownhall-beads.md).
