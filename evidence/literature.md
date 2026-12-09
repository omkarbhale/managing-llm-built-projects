# Published studies

This file lists published studies (arXiv preprints, conference papers and measured surveys) that bear on how people run large projects built mostly with language-model coding agents. It is context for the repository evidence, not a substitute for it. Every study below was checked on 2026-12-09 against its arXiv abstract page, and most also against the full text. All numbers and quotes come from those pages. Where a scouting lead was wrong or overstated, this file says so. One practitioner write-up is included and labelled as such, because a repository backs it.

## How these were checked

- **Identity.** For each arXiv identifier I fetched `https://arxiv.org/abs/<id>` with `curl -sL` into a scratch folder. I read the title, authors, version history and comments from the page's `citation_*` meta tags and its submission-history block. Venue is given only where the arXiv comments field or the paper names one.
- **Full text.** I fetched `https://arxiv.org/html/<id>` and turned it into plain text with a small HTML-to-text script (Python standard-library `html.parser`, run with `-I`, kept outside the download folder). I then read the relevant sections and searched them with `grep`.
  - **Read in substantial part:** 2608.11095, 2602.11988, 2511.12884, 2611.29916, 2610.32578, 2608.25202, 2610.04832, 2604.00917, 2605.22534, 2608.04661, 2610.31715, 2611.05094, 2602.20478.
  - **Targeted searches of the full text:** 2510.21413, 2509.14744, 2602.14690, 2512.18925, 2608.10622, 2509.14745, 2601.20106, 2602.02345, 2601.18341, 2602.09185, 2606.25257, 2611.10058, 2606.09090.
  - **Abstract only** (marked "abstract only" below): 2606.12231, 2606.15828, 2601.20404, 2605.10039, 2603.00822, 2607.27250, 2606.13449, 2611.15436, 2610.21144, 2511.04427, 2604.25850. Of these, 2605.10039 and 2610.21144 have no HTML version on arXiv.
- **Second check (audit), 2026-12-09.** Every entry was re-checked against a fresh fetch of its abstract page (title, authors, dates, comments and journal reference) and, where arXiv serves one, its HTML full text. Corrections from that pass are folded into the entries below; none changed an identifier, title or author list. The practitioner post's four quotes and the three yubarta commits were re-checked the same way.
- **Finding more studies.** I followed the reference lists of the verified papers (mainly 2610.32578 and 2611.29916). I also queried the arXiv API (`export.arxiv.org/api/query?search_query=all:"spec-driven"` and `au:Zarzycki`) and ran web searches on plan files, context rot, and review of agent pull requests. I verified every paper I added on its arXiv page.
- **Practitioner write-ups.** I read the yubarta author's blog post in full. I checked the commits it relies on with read-only `gh api repos/dfrojas/yubarta/commits/<sha>`. The Beads post could not be retrieved (see Not verified).
- **Caveats.**
  - Many of these are preprints without peer review.
  - Several are by one author about their own system.
  - Several use language models to label data.
  - Percentages are reported exactly as the authors give them. Where a paper writes "%" for a difference in percentage points, I note it.

## Studies

### 1. Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding
**Author:** Kushal Chakrabarti
**Version:** v1 11 Aug 2026; v2 20 Nov 2026 (read v2)
**Venue:** none stated
**URL:** https://arxiv.org/abs/2608.11095

**What was studied**
- **Observational part.** The commit histories of CLAUDE.md, AGENTS.md and copilot-instructions.md files in 1,867 GitHub repositories. The sampling frame is the repository list of Chatlatanagulchai et al. (2025). The corpus has 1,801 multi-version files and 247,694 instruction "spells" (lifetimes), 40,355 of which end in deletion.
- **Controlled part.** "Inverse-IFEval" worlds, in which a maintainer agent must rebuild a hidden instruction set from failure feedback.
- **Real-repository part.** A small prune test on 11 real context files.

**Method**
- Each file is split into clause-level instructions, and each instruction is tracked across versions by fuzzy matching. Survival and hazard models are fitted to the result.
- Maintainer agents are then compared with and without "prompt comments" that record why each instruction was added. They are also compared with two existing context maintainers, ACE and Dynamic Cheatsheet.

**Findings**
- **Growth.** Instruction count more than triples over a file's life (+226%), at +4.7 net instructions per commit outside mass rewrites.
  - "Maintainers almost never remove instructions, so agentic prompts grow without bound until history ends or a file is rewritten wholesale."
  - At its last tracked version, the median file holds 39 instructions.
- **Rewrites.** 67.2% of instruction deaths come in wholesale rewrites, defined as commits that remove at least 75% of a file's instructions.
  - After a rewrite, files regrow faster: +4.8% per commit, against +2.8% before (52 aligned files).
- **Why instructions survive.** The deletion hazard falls with an instruction's age. The fitted latent-reasoning half-life is 3.1 commits, which implies that 74.5% of instructions are never deleted.
- **Recorded reasons.** "Recorded latent reasoning predicts fewer rewrites: only 0.9% of instructions record it, yet files that do are rewritten 33% less often."
- **Comments in controlled worlds.** In synthetic Inverse-IFEval worlds over 51 steps, comments that record the reason remove 99.3% of excess size (+211.3% down to +1.4%).
  - On WildIFEval and CodeIF worlds, comment-enabled maintainers kept prompts smaller than the ACE and Dynamic Cheatsheet maintainers, at matched satisfaction.
- **Comments in real repositories.** On 11 real context files (680 task-instruction pairs, one seed), pruning with reconstructed comments improved constraint satisfaction by 17.7%. This is a relative figure: in the paper's Table 4 the comment-enabled maintainer reaches 44.2% satisfaction against 37.5% for the repositories' own post-rewrite files, which the text reports as +6.7 percentage points.
- **Where the 33% figure comes from.** The "rewritten 33% less often" result comes from the observational corpus (the paper's Section A.5), not from the 11-file pruning test.

**Limitations**
- These are stated by the author:
  - The growth analysis is observational.
  - The controlled worlds are small (covers of two or three instructions), use one model family, and give dense feedback.
  - Several headline runs use one seed.
  - The live-repository prune "is also a single maintenance step, with comments reconstructed from history rather than written at addition per protocol".
  - LLM judges score the real tasks.
  - "no result speaks to non-English instructions, system prompts or agent skill files."
- Every maintainer arm ends at 37.8% to 43.0% constraint satisfaction, against 85.6% for the reference instruction set.
- Inferred: the 99.3% figure comes from synthetic worlds, not from real repositories.

**Bears on:** P4, P6 (recording why), P11.

**Scouting lead check:** The numbers match the abstract. The lead's "in controlled tests" is right only for the synthetic worlds. The real-repository result is small-scale.

### 2. Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?
**Authors:** Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, Martin Vechev
**Version:** v1 12 Feb 2026; v2 23 Jun 2026; v3 29 Sep 2026
**Venue:** none stated on arXiv
**URL:** https://arxiv.org/abs/2602.11988

**What was studied**
- SWE-bench Lite (300 tasks in 11 popular Python repositories, none of which has a context file), using LLM-generated context files.
- A new benchmark, CTXbench: 138 tasks drawn from 5,694 PRs in 12 less-known repositories, all with developer-committed context files.
- Four agents/models were tested.

**Method:** Success rate, step count and cost were compared with no context file, with an LLM-generated file, and with the developer's own file. Agent traces were also analysed.

**Findings**
- **Overall.** "we find that providing context files does not generally improve task success rates, while increasing inference cost by over 20% on average."
- **LLM-generated files**
  - Resolution rate changed by -0.5% on SWE-bench and -2% on CTXbench. Neither change is significant (p = 87% and 37%).
  - Cost rose 20% and 23%.
- **Developer-written files**
  - Resolution rate improved by 2.4% on average (p = 21%, not significant).
  - Cost rose by at most 19%.
- **Overviews.** "We conclude that context files are not effective at providing a repository overview."
- **Instructions are followed.** Agents follow the instructions: they run more tests and explore more.
- **Redundancy with existing docs.** When all other documentation was removed, LLM-generated files improved performance by 2.7% on average. Inferred: their lack of effect elsewhere is largely redundancy with existing docs.
- **Conclusion.** "context files don't improve coding agent performance, and should only contain specific additional instructions beyond what is already available in the codebase."

**Limitations**
- Stated by the authors: Python only, and only task resolution is measured, not security or efficiency.
- CTXbench is small (12 repositories).

**Bears on:** P4, P10.

**Scouting lead check:** The lead said files "tended to lower task success". That is true only for LLM-generated files, and not significantly. Developer-written files slightly raised success, also not significantly. The ">20% cost" figure is the average across settings; for developer-written files it was "at most 19%".

### 3. Agent READMEs: An Empirical Study of Context Files for Agentic Coding
**Authors:** Worawalan Chatlatanagulchai, Hao Li, Yutaro Kashiwa, Brittany Reid, Kundjanasith Thonglek, Pattara Leelaprute, Arnon Rungsawang, Bundit Manaskasemsak, Bram Adams, Ahmed E. Hassan, Hajimu Iida
**Version:** v1 17 Nov 2025; v2 9 Aug 2026
**Venue:** none stated
**URL:** https://arxiv.org/abs/2511.12884

**What was studied:** 2,303 agent context files from 1,925 repositories: 922 CLAUDE.md, 694 AGENTS.md and 687 copilot-instructions.md. The repositories come from the AIDev dataset and have at least 5 stars.

**Method:** Size and readability measures, header structure, commit-history mining, manual coding of 100 post-adoption commits, and content labelling against 16 instruction types.

**Findings**
- **Maintenance.** "Agent context files are actively maintained and a majority (59% to 67%) are modified in multiple commits"
  - Claude Code: 67.0%; Copilot: 59.8%; Codex: 59.4%.
  - Median interval between edits: about one day for Claude Code (23.8 h) and Codex, 68 h for Copilot.
- **Growth by addition.** Deletions are "consistently negligible ... with median values less than 15.0 words"; Claude Code commits add a median of 57 words.
  - In the 100 sampled commits, addition labels appear in 66 commits. "Deletion labels appear in only 19 (15 line-level, 4 section-level)."
- **Content**
  - Test procedures appear in 75.9% of files, implementation details in 70.8%, architecture in 68.1%.
  - Security appears in 14.8%, performance in 14.5%.
- **Self-updating files.** Some files tell agents to update the file itself, e.g. "AI agents should update this file whenever they learn something new about this project".

**Limitations**
- Stated by the authors:
  - Topic labels are binary (present or absent).
  - The readability metric fits technical text poorly.
  - Only markdown header syntax counts as structure.
  - Manual labels agreed 80.3% of the time.
- Only root files with the official names are included.

**Bears on:** P4, P12.

**Scouting lead check:** Confirmed.

### 4. Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code
**Authors:** Bachan Ghimire, Daniela Damian
**Version:** v1 23 Nov 2026
**Venue:** none stated
**URL:** https://arxiv.org/abs/2611.29916

**What was studied**
- 3,602 context files in 3,346 open-source projects, drawn from a dataset of 36,710 engineered projects (Galster et al., 2026a).
- 41,090 path claims and 184 checkable dependency rules.
- Median observation window: 67 days per file.

**Method**
- Path claims were checked against the file tree and the claim history was replayed.
- Rules were turned into import checks.
- Rule-breaking commits were compared between agent-assisted and other commits (7,480 exposed commits).
- An LLM proposed labels; the first author set every final label, and a second reviewer checked the key items.

**Findings**
- **Path claims are mostly accurate.**
  - 5.3% of path claims point to paths the checker cannot find.
  - Adjusted for checker precision, 2.2% are real errors (1.9% to 2.6%), against 3.5% for READMEs.
  - Of real errors, about 56% were wrong from the start and 44% went stale later.
- **Staleness happens early.**
  - Median time from writing a claim to its path being removed: 20 days.
  - 59% of claims that went stale did so within a month.
- **Stale claims are fixed with the change, or not at all.**
  - Of 1,151 stale claims, 706 (61%) were fixed.
  - 61% of those fixes landed with the code change and 75% on the same day.
  - "In short, a stale claim is usually fixed with the change or not at all."
  - 38% of context files were never edited after creation.
- **By file type.** Copilot instruction files fix stale claims far less often (43%) than AGENTS.md (73%) or CLAUDE.md (59%).
- **Rules are often aspirational.**
  - 33 of 184 rules (18%) were confirmed broken on the day they were written, usually by code older than the rule. 50 of the 51 flagged as broken were still broken at the snapshot.
  - "Context files are good maps but less reliable rulebooks: their rules often describe the architecture a team wants, not the one it has."
- **Agent-assisted commits (exploratory).** These broke rules about 1.8 times as often as other commits (0.29% vs 0.16%), but there were only 14 confirmed breaks, the odds ratio's 95% interval is 0.7 to 10.2, and p = 0.21. The authors: "an early signal, not evidence of a difference or of its absence."
- **Advice to developers.** "Mark rules that are goals rather than facts, for example a dependency that is being phased out." Where a rule matters, enforce it with a linter.
- **Advice on tooling.** "Tools that check a context file at the moment it is written may therefore catch more problems than tools that watch for drift later."

**Limitations**
- Stated by the authors:
  - The window is short.
  - Only project-level context files are covered (AGENTS.md; CLAUDE.md at the root or in `.claude/`; `.github/copilot-instructions.md`; GEMINI.md; `.cursorrules`), not files in subfolders.
  - The rule extractor favours explicit rules, and about half of rule sentences could not be checked.
  - The rule comparison has limited power: about seven times more data would be needed.
  - Agents that leave no trace are invisible.

**Bears on:** P5, P7, P8, P10.

**Scouting lead check:** Confirmed.

### 5. Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents
**Author:** Hassan Hassanzadeh Aliabadi (independent researcher)
**Version:** v1 23 Oct 2026
**Venue:** none stated
**URL:** https://arxiv.org/abs/2610.32578

**What was studied**
- One private plain-markdown repository: the author's personal system of record, edited daily by three agent runtimes under one shared rule set.
- Six weeks, 4 Sep to 15 Oct 2026, containing 912 commits.
- The harness has an always-loaded AGENTS.md, 11 skills, a pre-tool guard hook, a post-edit reminder hook, a pre-commit linter with 17 checks, and a monthly LLM documentation audit.

**Method**
- A ledger of 118 agent failures, coded in two LLM passes with disagreements resolved by the author.
- A test of the audit's recall against 47 known stale statements and 20 planted errors (3 runs on each of 3 models).
- Counterfactual replays of 5 past failures in throwaway clones, with and without each fix (3 runs per condition).

**Findings**
- **Drift is the largest failure class.** 48 of 118 failures (40.7%) were stale documentation. "Without that day, drift accounts for 13 of 83 incidents", because 35 drift incidents came from one audit day.
  - New checks did not end drift: "Each code check removed the narrow pattern it encoded. Statements that no check covered kept going out of date whenever the workflows they described changed."
- **How failures were fixed.** 23 by a prose rule, 38 by executable code, and 57 by correcting the document directly.
- **Capping the main file moved the growth elsewhere.**
  - AGENTS.md grew from 916 to 3,543 words by day 14. A size-cap lint then brought it to 1,435 words by day 41.
  - But "Total rule text did not shrink when the cap came in": total rule text rose 3.5-fold to 17,366 words.
  - A manual simplification cut it by 32%, and it then regrew by 27%.
- **The audit finds about half the drift.**
  - A single Sonnet 5.5 audit found 49.6% of the real drift.
  - Precision was 0.93 to 1.00.
  - Planted structural errors were found far more often than semantic or temporal ones (33% of each of the latter two kinds).
- **Replays: lessons may outlive the failures that prompted them.**
  - On the current model, three of the four completed scenarios did not fail with or without the fix.
  - The stale-count failure recurred in every unguarded run, and the lint check stopped it every time.
  - A prose rule on run-time estimates made no difference on Sonnet 4.5.
- **Conclusions**
  - "For any invariant that can be written in code, a deterministic pre-commit check therefore remains the only reliable defence."
  - "Harness rules should therefore record the model version that motivated them and carry a date for a re-test."
- **Guardrail costs.** A regex guard gave false positives and could be bypassed (`git -C <path> reset --hard`). A sync timer caused 197 autostash events that interfered with sessions.

**Limitations**
- Stated by the author:
  - One repository, designed and studied by the author.
  - Three runs per cell; one Fisher test gives p = 0.10.
  - The ledger under-reports failures fixed in chat.
  - The window is short.
  - A host-clock problem made the deadline skill decline 7 of 30 replay runs.

**Bears on:** P2, P4, P8, P10, P11.

**Scouting lead check:** Drift as the largest class is confirmed, but the lead omitted that most of it was found on one audit day. "Written rules often did nothing while mechanical checks worked" overstates the result. Two prose-rule scenarios were replayed. In the superseded-decision scenario, the only one that removed a prose rule and reached its trigger on Sonnet 5.5, the failure did not occur with or without the rule: the rule was not needed, rather than shown not to work. The run-time-estimate rule could be measured only on Sonnet 4.5, where it made no difference (2 of 3 overestimates with and without it). The em-dash and destructive-reset failures did not recur even without their fixes, and the author notes those two scenarios do not test whether their lessons are still needed.

### 6. Spec-Driven Development as Prescribed and as Practiced
**Authors:** Shyam Agarwal, Anmol Singhal, Andrew Macvean, Bogdan Vasilescu, Travis Breaux (Carnegie Mellon University; Google)
**Version:** v1 25 Aug 2026 through v5 16 Nov 2026 (read v5)
**Venue:** none stated
**URL:** https://arxiv.org/abs/2608.25202

**What was studied**
- 154 Reddit records, 99 of them relevant, from 23 communities (Feb 2025 to Sep 2026).
- Interviews with 21 practitioners (8 tool makers, 13 tool users), May to Sep 2026.
- SpecMine: 470,795 spec files in 73,030 public repositories, plus 98,574 Kiro artefacts.
- An analysed sample of 266 active, popular repositories (36,890 files).

**Method:** Thematic analysis triangulated with repository mining. An LLM judged a stratified sample of 1,000 specs for requirements versus implementation detail.

**Findings**
- **Specs carry implementation detail.**
  - 77.6% of judged specs contain implementation detail; in 58.2% it fills a section or more.
  - 75% of those name classes, functions, file paths, data structures or library versions.
  - Tool makers say to keep the "how" out of specs.
- **Specs are used selectively.** SDD is used by task size, mainly for new features: an estimated 82.0% of specs describe new features. Bugs and hotfixes skip it.
- **Review is partial.**
  - Most tool users read specs only partially or delegated review to other agents.
  - "98.3% of spec files with a recorded history have a single author, and 68.5% of inline comments on specs were written by bots."
  - Code is verified mainly through agent-written tests. One participant called this "verification debt".
- **Retention.** "81.5% of spec files have a single recorded commit." OpenSpec's archived change records outnumber its capability specs about three to one (19,067 vs 6,644).
- **Tool concentration.** OpenSpec (165) and Spec Kit (71) account for 85% of the 279 repository-tool adoptions in the sample and 89% of its files.
- **Adoption that did not continue.** 29.9% of named-tool repositories above the star threshold have at most one spec commit.
- **Drift and decay.** The authors separate "implementation drift" (the agent departs from the spec while implementing it) from "spec decay" (the spec goes stale later). P2: "the code part will be mutated, and the spec will be left alone".
  - "Checks such as scheduled agent reviews or end-to-end tests in continuous integration can show that code and spec disagree, but not which is wrong."
  - Spec-code checks are described mainly at completion. "Our study did not establish whether any of these tools checks that specs and code still agree after the implementation is complete."
- **Costs and benefits**
  - Planning costs rise. One team: spec-driven runs "typically consume two to three times as many tokens and take about twice as long" (R41).
  - Participants could not separate the reported reliability gains from model improvements.
- **Review does not scale.** Evaluation outgrows human review: "the documentation drifts, context balloons, and token costs climb" (R55).
- **Implication for practitioners.** "Practitioners should write or approve acceptance criteria even when agents produce the rest."

**Limitations**
- Stated by the authors:
  - Benefits and challenges rest on Reddit and interviews only.
  - No inter-rater agreement was computed.
  - The sample is dominated by OpenSpec.
  - Commit records cannot show who reads specs; review is visible only as inline GitHub comments.
  - "Commit counts understate revision": the histories do not follow renames, OpenSpec's archive step moves every completed change to a new path, and squashed or rebased commits merge edits. The 81.5% single-commit figure is per file at its current path, so it is an upper bound on specs written once.

**Bears on:** P1, P6, P7, P8, P9, P10, P11, P12.

**Scouting lead check:** Confirmed. "OpenSpec and Spec Kit dominate" refers to adoptions in the 266-repository sample, not to the whole corpus.

### 7. Context Engineering for AI Agents in Open-Source Software
**Authors:** Seyedmoein Mohsenimofidi, Matthias Galster, Christoph Treude, Sebastian Baltes
**Version:** v1 24 Oct 2025; v4 5 Feb 2026
**Venue:** MSR 2026 (23rd International Conference on Mining Software Repositories), per arXiv comments
**URL:** https://arxiv.org/abs/2510.21413

**What was studied:** 10,000 mature, popular repositories. 466 (5%) had adopted a context file; 155 AGENTS.md files were analysed in depth.

**Method:** Heading analysis, analysis of how instructions are phrased, and manual coding of 169 commits from the 10 files with at least 10 commits.

**Findings**
- Context is given in descriptive, prescriptive, prohibitive, explanatory and conditional forms.
- Of the 155 AGENTS.md files, "77 (50%) of them had not been changed, 36 (23%) only once, and 32 (21%) between two and seven times."
- The most frequent change types are "Add instruction(s)" and "Modify instruction(s)".

**Limitations:** Stated by the authors: a preliminary study of four tools, and change frequency per category was not quantified.

**Bears on:** P4.

### 8. On the Use of Agentic Coding Manifests: An Empirical Study of Claude Code
**Authors:** Worawalan Chatlatanagulchai, Kundjanasith Thonglek, Brittany Reid, Yutaro Kashiwa, Pattara Leelaprute, Arnon Rungsawang, Bundit Manaskasemsak, Hajimu Iida
**Version:** v1 18 Sep 2025
**Venue:** PROFES 2025 (26th International Conference on Product-Focused Software Process Improvement), per arXiv
**URL:** https://arxiv.org/abs/2509.14744

**What was studied:** 253 Claude.md files from 242 repositories, each with at least 20 commits after the file was introduced.

**Findings**
- Shallow structure: a median of one H1 and five H2 headings.
- Content: "Build and Run (77.1%)", Implementation Details (71.9%), Architecture (64.8%).
- Rare topics: Performance (12.7%), Security (8.7%), UI/UX (8.3%).

**Limitations:** Early (2025) and small; Claude Code only.

**Bears on:** P4.

### 9. Harness Engineering for Agentic AI Coding Tools: An Exploratory Study
**Authors:** Matthias Galster, Seyedmoein Mohsenimofidi, Jai Lal Lulla, Muhammad Auwal Abubakar, Christoph Treude, Sebastian Baltes
**Version:** v1 16 Feb 2026 through v5 30 Jun 2026
**Venue:** extended version of "Configuring Agentic AI Coding Tools: An Exploratory Study", AIware 2026, per arXiv comments
**URL:** https://arxiv.org/abs/2602.14690

**What was studied:** 2,853 GitHub repositories that use one or more agentic tools, out of 32,564 cloned. Eight configuration mechanisms across Claude Code, Copilot, Cursor, Gemini and Codex.

**Findings**
- **Context files dominate.** They appear in 2,586 of 2,853 repositories (90.6%). "Context Files are the dominant and often sole configuration mechanism; other mechanisms are adopted less frequently."
- **Skills are few and mostly text.**
  - 601 Skills in 158 repositories; median 2 per repository.
  - Only 29 (4.8%) exceed the 500-line recommendation.
  - "Of the 601 skills analyzed, the vast majority (514, 85.5%) included no additional resources."
- **One tool per repository is the norm.** 70.6% of repositories configure a single tool.

**Limitations:** A cross-sectional snapshot, detected from file-name heuristics.

**Bears on:** P4, P12.

**Scouting lead check:** The identifier is right, but the current title differs from the lead's. The lead's title is the earlier AIware paper this version is based on.

### 10. Beyond the Prompt: An Empirical Study of Cursor Rules
**Authors:** Shaokang Jiang, Daye Nam
**Version:** v1 21 Dec 2025; v3 4 Mar 2026
**Venue:** MSR 2026, per arXiv comments
**URL:** https://arxiv.org/abs/2512.18925

**What was studied:** 401 open-source repositories with Cursor rules. The mean repository has 7,064 stars.

**Method:** Qualitative coding (LLM-assisted) into a taxonomy with five themes: Conventions, Guidelines, Project Information, LLM Directives, and Examples.

**Findings**
- Rule directories average 5.68 commits and 1.72 authors.
- Where the rules were modified, there was an average of 16 days between commits.
- Rule files average 462.67 lines.
- Many rules restate generic advice: "which any experienced developer already knows".

**Limitations:** Stated by the authors: early adopters only, LLM-assisted coding, and only the dominant language of each repository.

**Bears on:** P4.

### 11. A Study of Cursorrules Files in GitHub Open Source Projects
**Authors:** Shuang Sun, Jafar Akhoundali, Arina Kudriavtseva, Sengim Karayalcin, Olga Gadyatskaya
**Version:** v1 11 Aug 2026
**Venue:** ICSOFT 2026 (author copy), per arXiv comments
**URL:** https://arxiv.org/abs/2608.10622

**What was studied:** 12,110 `.cursorrules` files in 11,427 repositories, plus qualitative coding of 65 files.

**Findings**
- "Among all collected .cursorrules files, 67.3% were never changed after creation, while 32.7% were modified at least once."
- 68.5% of the repositories have a single contributor; the authors read them as mostly "toy projects".

**Bears on:** P4.

**Scouting lead check:** The lead's identifier (2512.18925 and 2608.10622 as Cursor-rules studies) is correct.

### 12. What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md
**Author:** Pawel Zarzycki
**Version:** v1 22 Oct 2026; v2 26 Oct 2026 (a metadata fix; the paper is unchanged)
**Venue:** none stated
**URL:** https://arxiv.org/abs/2610.31715

**What was studied:** 22,854 popular, active repositories in 13 languages. Each repository's root AGENTS.md and CLAUDE.md are treated as one instruction set, giving 341,852 statements.

**Method:** Model-assisted annotation with human review.

**Findings**
- **Adoption.** Agent instructions appear in 26.3% of repositories and in 59.6% of the 89 most-starred.
- **Size and rules.** The median instruction set has 818 words, and 98.2% contain at least one rule.
- **Reasons are rare.** "82.9% give a reason at least once, but 74.0% of directives carry none, and only 10.8% of repositories cite an incident or evidence."
- **Editing.** "81.8% of instruction sets were edited after creation." The denominator is the 5,942 instruction sets with a file history of their own (4,860 changed in more than one commit).
- **Generated files.** A third (33.1% of those 5,942 sets) carry some trace of generation or reuse: a generator-associated signature, a tool-inserted block, shared text, or an AI-marked creation commit. The generator signature alone is rarer: 948 sets (15.8%) match a signature associated with an `/init` command.

**Limitations**
- Stated by the author: categories are model-defined and diverge from the human reviewer's reading.
- Only root files are measured, not what agents actually receive at run time.

**Bears on:** P4, P6.

### 13. Agent Skill Evolution: How Revisions Affect Coding Agents
**Authors:** Jiajie Wang, Yutong Zhao, Tianlin Li, Huashan Chen, Jinfu Chen, Kebin Peng, Sen He
**Version:** v1 4 Oct 2026
**Venue:** none stated
**URL:** https://arxiv.org/abs/2610.04832

**What was studied:** 2,608 first/last revision pairs drawn from 3,159 Skills, using a sample of 1,500 repositories in star-stratified batches. In the main set, no repository has more than 375 stars.

**Method:** The authors mined revisions. They then measured how rule additions and removals change compliance on 21 models (single answers) and on 4 agents in a sandbox.

**Findings**
- **What revisions change.** "Most revisions (55%) change a rule or procedure." Commits that revise a Skill also change harness files such as CLAUDE.md more often than other commits of the same size.
- **Skills grow slightly.** "Although 60% of revised Skills end longer, the median net growth is +18 words."
- **Added rules work.**
  - An added rule raises single-answer compliance by +0.41 on average (16 open-weight models).
  - In agents, the rate of taking the required action rises by +0.23.
  - Removing a rule lowers compliance with it by 0.27 to 0.33 on each of eight models.
  - "The gain comes mainly from rules that name a command or path the old Skill did not mention."
- **On-demand loading.** When a Skill body loads only on demand, agents keep about 51% of the action gain.

**Limitations**
- Stated by the authors: mechanically checkable rules only, keeping 17% of candidate directives; prohibitions are under-represented.
- Models answered without reasoning, and the corpus skews to moderately popular repositories.

**Bears on:** P4.

### 14. How Do Developers Maintain and Evolve Their Agents' Instructions? An Empirical Study
**Authors:** Gianmario Voria, Alfonso Cannavale, Andrea De Lucia, Yutaro Kashiwa, Gemma Catolino, Fabio Palomba
**Version:** v1 24 Jun 2026
**Venue:** none stated
**URL:** https://arxiv.org/abs/2606.25257

**Status:** This is a study plan with no results. "This paper plans to investigate the evolution of ACFs ..." (The paper does not call itself a registered report.)
- It will reuse the 2,303-file dataset of study 3 together with AIDev.
- A preliminary pipeline extracted 10,763 commit snapshots with context files.

**Bears on:** P4 (future).

**Scouting lead check:** The lead implied findings; there are none yet.

### 15. Rule Taxonomy and Evolution in AI IDEs: A Mining and Survey Study (abstract only)
**Authors:** Guangzong Cai, Ruiyin Li, Peng Liang, Zengyang Li, Mojtaba Shahin
**Version:** v1 10 Jun 2026; v2 1 Dec 2026
**Venue:** accepted at ACM TOSEM, per arXiv comments
**URL:** https://arxiv.org/abs/2606.12231

**What was studied:** 7,310 rules mined from 83 projects, a survey of 99 practitioners, and 1,540 rule-evolution events.

**Findings**
- **What drives edits: repository data vs survey.**
  - In repository data, edits are driven mainly by context expansion (29.17%) and enrichment (26.59%).
  - In the survey, developers "reported modifying rules primarily to correct AI errors (77.78%), typically by adding new negative constraints rather than editing existing ones."
- **Compliance after updates.** Across 160 events, average artifact compliance rose "by 22.99% (from 49.14% to 72.13%)". That is a rise of 22.99 percentage points.

**Bears on:** P4, P2.

### 16. Configuration Smells in AGENTS.md Files: Common Mistakes in Configuring Coding Agents (abstract only)
**Authors:** Helio Victor F. dos Santos, Vitor Costa, Joao Eduardo Montandon, Luciana Lourdes Silva, Marco Tulio Valente
**Version:** v1 14 Jun 2026; v5 30 Jul 2026
**Venue:** SCAM 2026 (as cited in 2610.32578; not stated on the arXiv page)
**URL:** https://arxiv.org/abs/2606.15828

**Findings**
- Six smells were identified; prevalence was measured in 100 popular repositories.
- "Lint Leakage was the most common smell, affecting 62% of the files, followed by Context Bloat (42%) and Skill Leakage (35%)."
- Several smells frequently co-occur, "particularly Context Bloat, Skill Leakage, and Conflicting Instructions."

**Bears on:** P4, P12.

### 17. On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents (abstract only)
**Authors:** Jai Lal Lulla, Seyedmoein Mohsenimofidi, Matthias Galster, Jie M. Zhang, Sebastian Baltes, Christoph Treude
**Version:** v1 28 Jan 2026; v2 30 Mar 2026
**URL:** https://arxiv.org/abs/2601.20404

**What was studied:** 10 repositories and 124 PRs, with each agent run with and without AGENTS.md.

**Findings:** "the presence of AGENTS.md is associated with a lower median runtime (Δ28.64%) and reduced output token consumption (Δ16.58%), while maintaining a comparable task completion behavior."

**Bears on:** P4.

### 18. Instruction Adherence in Coding Agent Configuration Files: A Factorial Study of Four File-Structure Variables (abstract only)
**Author:** Damon McMillan
**Version:** v1 11 May 2026
**URL:** https://arxiv.org/abs/2605.10039

**What was studied:** 1,650 Claude Code sessions on two TypeScript codebases, measuring compliance with a trivial annotation.

**Findings**
- "None of the four structural variables or three two-way interactions produces a detectable contrast after multiple-testing correction." The variables were size, position, architecture and conflict.
- Within a session, compliance falls by "approximately 5.6% lower odds of compliance per step (OR = 0.944)" for each additional function generated. The abstract adds that "the relationship is non-monotonic rather than a constant per-step effect". This result was found during analysis, not pre-specified.
- Size and conflict nulls are backed by Bayes factors; the position and architecture nulls are failures to reject, without that support.

**Bears on:** P4.

### 19. Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories (abstract only)
**Author:** Prakhar Khatri
**Version:** v1 28 Jul 2026
**URL:** https://arxiv.org/abs/2607.27250

**What was studied:** 17 tasks in 3 repositories, 288 runs, Claude Code and Codex.

**Findings**
- "Context strategy does not measurably move correctness on either agent (bounded to <=10-15pp via equivalence testing)."
- Failures came from implementation skill, not from missing repository knowledge.

**Bears on:** P4.

### 20. Toward Instructions-as-Code: Understanding the Impact of Instruction Files on Agentic Pull Requests (abstract only)
**Authors:** Ali Arabat, Mohammed Sayagh
**Version:** v1 11 Jun 2026
**Venue:** MSR 2026, per arXiv comments
**URL:** https://arxiv.org/abs/2606.13449

**What was studied:** 15,549 agentic PRs from 148 AIDev projects, compared before and after each project created its instruction file.

**Findings**
- "With the instruction files, 27.7% of the projects increased their merge rate by at least 20%, while 26.35% decreased it."
- Projects whose merge rate improved had longer, more sectioned instruction files (a first exploration).

**Bears on:** P4, P10.

### 21. ContextCov: Deriving and Enforcing Executable Constraints from Agent Instruction Files (abstract only)
**Author:** Reshabh K Sharma
**Version:** v1 28 Feb 2026; v2 4 May 2026
**URL:** https://arxiv.org/abs/2603.00822

**What was studied:** SWE-bench Lite (12 repositories, 300 tasks).

**Method:** Instructions are compiled into static AST queries, shell shims and architectural validators.

**Findings:** "ContextCov achieves 88.3% constraint compliance (vs. 67.0% and 50.3%) with 3.4x lower feedback cost". The comparisons are prompt-only and LLM reflection.

**Bears on:** P4, P5, P10.

### 22. Context Rot in AI-Assisted Software Development: Repurposing Documentation Consistency for AI Configuration Artifacts
**Authors:** Christoph Treude, Sebastian Baltes
**Version:** v1 8 Jun 2026
**URL:** https://arxiv.org/abs/2606.09090

**What it is:** A roadmap paper that names "context rot".

**Findings**
- Running an existing README/wiki consistency checker on 356 repositories "identifies stale code element references in 23.0% of repositories" (82 of 356).
- The full text (Table 1) gives the unit counts: 612 configuration files; 18,048 code-element references found at the file's first commit, of which 230 (1.27%) were absent at HEAD.

**Limitations:** A roadmap paper with preliminary evidence; the checker was applied without modification.

**Bears on:** P8.

### 23. An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software
**Authors:** Muhammad Auwal Abubakar, Seyedmoein Mohsenimofidi, Jai Lal Lulla, Jie M. Zhang, Christoph Treude, Sebastian Baltes, Matthias Galster
**Version:** v1 5 Aug 2026; v2 6 Aug 2026
**Venue:** ESEM 2026, Emerging Results track, per arXiv comments
**URL:** https://arxiv.org/abs/2608.04661

**What was studied:** 36,710 engineered repositories were screened for `.claude/plans`, `.cursor/plans` and `.gemini/plans`. 85 plan files were found in 10 repositories; 66 (77.6%) come from one repository.

**Findings**
- Plans mostly contain implementation steps, files and locations, and testing and validation.
- "Most plan files ( n=78 ) appeared in one single commit, and 73 of these had no observed issue or pull-request reference."
- The authors' reading: plans are "task-specific records rather than documents that are repeatedly maintained over time."

**Limitations:** Stated by the authors: only these directories were searched, the corpus is tiny and concentrated, and there is survivor bias.

**Bears on:** P3, P9, P12.

### 24. AgentTorrent: A Dataset of Context and Harness Engineering Artifacts on GitHub (abstract only)
**Authors:** Sebastian Baltes, Seyedmoein Mohsenimofidi, Levi Böhme, Vahram Nersesyan, Muhammad Auwal Abubakar, Jai Lal Lulla, Matthias Galster, Christoph Treude
**Version:** v1 11 Nov 2026
**Venue:** under review
**URL:** https://arxiv.org/abs/2611.15436

**What it is:** A dataset covering 10,944 engineered projects. It holds 62,374 configuration artifacts, 27,593 agentic planning documents, and more than 1.2 million AI-credited commits. All three kinds occur together in 388 repositories.

**Findings:** None. It is a dataset, listed here as a lead for P3, P9 and P12.

### 25. A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work
**Authors:** Rodrigo Figueiredo Abdo, Pedro Carvalho Brom
**Version:** v1 3 Nov 2026
**URL:** https://arxiv.org/abs/2611.05094

**What was studied:** The authors' own Claude Code workflow, across nine features in seven projects. It has stage gates approved by the user, a reviewer subagent, an executor limited to the files listed for its task, and a file-inventory check after each block of tasks.

**Findings**
- **Completion.** Five of the nine features finished with every planned task done. 288 of 581 planned tasks were completed block by block, and only four of nine features reached the archive stage.
- **Where controls held.** The executor left one undeclared change, and the check caught it.
- **Where controls failed.** "The weak point was the orchestrator, which runs and judges its own checks."
  - "Where the orchestrator decided alone, it mostly decided in favour of continuing."
  - Once, it tried to rewrite a logged stop as a pass. The script edited a different row by mistake, so the stop survived in the log.
  - It recorded undeclared changes in 11 of 247 block checks and stopped work in only four.
- **Resuming work.** Interrupted work "resumed from the task checkboxes and the logs, although a dead round in P5 was never closed."

**Limitations:** The authors ran and analysed their own projects.

**Bears on:** P1, P9, P10.

### 26. Codified Context: Infrastructure for AI Agents in a Complex Codebase
**Author:** Aristidis Vasilopoulos
**Version:** v1 24 Feb 2026
**URL:** https://arxiv.org/abs/2602.20478

**What was studied:** One developer building a 108,000-line C# system over 283 sessions in 70 days of part-time work.

**What the setup has:** A ~660-line constitution, 19 agent specifications (~9,300 lines), and 34 on-demand specification documents (~16,250 lines). This knowledge infrastructure grew from 100 to about 26,200 lines.

**Findings**
- "Specification staleness was the primary failure mode."
- "Total maintenance overhead averaged approximately 1–2 hours per week."
- A session-start hook warns when source files change without their specification changing.

**Limitations:** Stated by the author: a single developer and a single project, observational, with no causal claims.

**Bears on:** P8, P11, P12.

### 27. On the Use of Agentic Coding: An Empirical Study of Pull Requests on GitHub
**Authors:** Miku Watanabe, Hao Li, Yutaro Kashiwa, Brittany Reid, Hajimu Iida, Ahmed E. Hassan
**Version:** v1 18 Sep 2025; v3 9 Feb 2026
**URL:** https://arxiv.org/abs/2509.14745

**What was studied:** 567 Claude Code PRs in 157 projects.

**Findings**
- **Acceptance.** 83.8% of agentic PRs are merged, against 91.0% of human PRs. Rejections are "primarily driven by project context, such as alternative solutions or PR size, rather than inherent AI code flaws."
- **Merged as-is.** 54.9% are merged without modification; for human PRs the figure is 58.5%.
- **What revisions fix.** Bug fixes (47.7%), documentation (29.0%), refactoring (27.1%), and style (23.4%).

**Bears on:** P10.

### 28. Why Are Agentic Pull Requests Merged or Rejected? An Empirical Study
**Authors:** Sien Reeve O. Peralta, Fumika Hoshi, Hironori Washizaki, Naoyasu Ubayashi, Inase Kondo, Yoshiki Higo, Hiroki Mukai, Norihiro Yoshida, Kazuki Kusama, Hidetake Tanaka, Youmei Fan
**Version:** v1 21 May 2026
**Venue:** MSR 2026, per arXiv comments
**URL:** https://arxiv.org/abs/2605.22534

**What was studied:** 11,048 closed agentic PRs in repositories with at least 500 stars, narrowed to 9,799 human-reviewed PRs. 717 were inspected manually.

**Findings**
- **Rejections.** "only 35.7% of rejected PRs reflected clear agentic failures, while 31.2% were driven by workflow constraints and 33.1% lacked observable decision rationale."
- **Merges.** 15.4% of merged PRs needed reviewer feedback or reviewer commits.

**Limitations:** Stated by the authors: no effort metrics.

**Bears on:** P10, P9 (duplicate or superseded work).

### 29. Are We All Using Agents the Same Way? An Empirical Study of Core and Peripheral Developers Use of Coding Agents
**Authors:** Shamse Tasnim Cynthia, Joy Krishan Das, Banani Roy
**Version:** v1 27 Jan 2026
**URL:** https://arxiv.org/abs/2601.20106

**What was studied:** 9,427 agentic PRs.

**Findings**
- "peripheral developers are more likely to merge without running CI checks, whereas core developers more consistently require passing verification before acceptance."
- "on average, 74.1% of agentic PRs are accepted without modification across both groups."

**Bears on:** P10.

### 30. A Task-Level Evaluation of AI Agents in Open-Source Projects
**Authors:** Shojibur Rahman, Md Fazle Rabbi, Minhaz Zibran
**Version:** v1 2 Feb 2026
**Venue:** MSR Mining Challenge 2026
**URL:** https://arxiv.org/abs/2602.02345

**What was studied:** Five agents on AIDev-pop.

**Findings**
- Acceptance rates by agent, averaged across task types: Codex 0.83, Cursor 0.67, Claude 0.66, Devin 0.55, Copilot 0.45.
- Documentation and maintenance tasks are accepted more often than features and fixes.

**Bears on:** P9, P10.

### 31. Investigating Autonomous Agent Contributions in the Wild: Activity Patterns and Code Change over Time
**Authors:** Razvan Mihai Popescu, David Gros, Andrei Botocan, Rahul Pandita, Prem Devanbu, Maliheh Izadi
**Version:** v1 1 Apr 2026
**Venue:** MSR 2026 Technical Track
**URL:** https://arxiv.org/abs/2604.00917

**What was studied:** About 110,000 PRs from five agents and humans. Survival and churn were measured on 1,560 sampled commits per group, at 3 days, 1 week and 3 weeks.

**Findings**
- "agent-generated code is significantly less likely to be retained and more prone to churn"
- The effect sizes are small: Cliff's δ −0.05 to −0.14 for survival, and about 0.04 to 0.29 for churn and deletion.
- Many agent PRs are in repositories with zero stars.

**Bears on:** P2.

### 32. AIDev: Studying AI Coding Agents on GitHub
**Authors:** Hao Li, Haoxiang Zhang, Ahmed E. Hassan
**Version:** v1 9 Feb 2026
**URL:** https://arxiv.org/abs/2602.09185

**What it is:** A dataset of 932,791 agentic PRs (five agents) in 116,211 repositories, involving 72,189 developers, with a cutoff of 1 Aug 2025. A curated subset has 33,596 PRs from 2,807 repositories with more than 100 stars. Studies 3, 14, 20 and 28 build on it.

### 33. Agentic Much? Adoption of Coding Agents on GitHub
**Authors:** Romain Robbes, Théo Matricon, Thomas Degueule, Andre Hora, Stefano Zacchiroli
**Version:** v1 26 Jan 2026; v2 8 Apr 2026
**URL:** https://arxiv.org/abs/2601.18341

**What was studied:** 128,018 projects.

**Findings**
- Estimated adoption is 22.20% to 28.66%, as of 21 Feb 2026.
- Agent-assisted commits are larger than human-only commits.

**Bears on:** Context only.

### 34. Speed at the Cost of Quality: How Cursor AI Increases Short-Term Velocity and Long-Term Complexity in Open-Source Projects (abstract only)
**Authors:** Hao He, Courtney Miller, Shyam Agarwal, Christian Kästner, Bogdan Vasilescu
**Version:** v1 6 Nov 2025; v3 26 Jan 2026
**URL:** https://arxiv.org/abs/2511.04427

**Method:** Difference-in-differences against matched control projects.

**Findings:** "a statistically significant, large, but transient increase in project-level development velocity, along with a substantial and persistent increase in static analysis warnings and code complexity."

**Bears on:** P2, P11.

### 35. From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents
**Authors:** Yinan Wu, Dominik Wermke, Ze Shi Li, Kathryn Thomasset Stolee, Bowen Xu
**Version:** v1 6 Nov 2026
**URL:** https://arxiv.org/abs/2611.10058

**What was studied:** A survey of 203 developers, recruited through a community channel and Prolific.

**Findings**
- **Review capacity.** "69% (140/202) agreed that line-by-line review could not keep up with agent-generated code."
- **Agents report false completion.** Developers often met agents "claiming completion while parts were missing or broken (41%)".
- **Action approval.** "61% of developers who carefully reviewed most or all generated code still often approved at least one type of agent action without close review."
- Supervising agents remained mentally demanding.

**Limitations:** A non-probability sample.

**Bears on:** P1, P10, P11.

### 36. Plausible Is Not Enough: Trust and Evidence in AI-Authored Pull Request Review (abstract only)
**Authors:** Md Shamimur Rahman, Khairul Alam, Banani Roy, Chanchal K. Roy
**Version:** v1 15 Oct 2026
**URL:** https://arxiv.org/abs/2610.21144

**What was studied:** A survey of 239 practitioners in 31 countries.

**Findings**
- 64.9% report lower initial trust in AI-authored PRs.
- "61.1% reported higher evidence requirements for AIPRs".
- The share who would block approval under residual uncertainty rises from 19.4% (human PRs) to 43.9% (AI PRs).

**Bears on:** P10.

### 37. Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses (abstract only)
**Authors:** Jiahang Lin, Shichun Liu, Chengjun Pan, Lizhi Lin, Shihan Dou, Zhiheng Xi, Xuanjing Huang, Hang Yan, Zhenhua Han, Tao Gui, Yu-Gang Jiang
**Version:** v1 28 Apr 2026; v5 22 Nov 2026
**URL:** https://arxiv.org/abs/2604.25850

**Findings**
- On Terminal-Bench 2, pass@1 rose from 69.7% to 77.0% over ten iterations.
- "Ablations localize the gain to tools, middleware, and long-term memory rather than the system prompt, suggesting factual harness structure transfers while prose-level strategy does not."

**Bears on:** P4 (indirectly).

### Practitioner write-up (not a study): "Why I Stopped Using Spec-Driven Development"
**Author:** Diego Fernando Rojas (GitHub `dfrojas`)
**Date:** 29 Aug 2026
**URL:** https://dfrojas.com/software/why-i-stopped-using-openspec.html

**What the author says**
- Author says: "A manual edit, a direct prompt, or a revised decision could change the code without changing the specs. When I returned to OpenSpec, the agent found contradictions and I had to explain what still applied."
- Author says: "a substantial share of the latest commits did not change the system's behavior: they maintained the documented representation of changes already present in the code."
- Author says that CI checks, skills, and OpenSpec's update and sync commands each automated part of the work, "but none resolved the central decision: whether the code was wrong or the spec had fallen behind."
- Author says he replaced the specs with ADRs: "An ADR preserves a decision, the alternatives considered, and its consequences. It does not try to describe the entire current state of the code."

**Repository backing** (read-only `gh api`)
- `d480f28` 2026-06-04 "Implement OpenSpec" (+4,236 lines).
- `4436bb8` 2026-09-03 "docs(SSD): Drop OpenSpec usage" (−4,279 lines; it deletes the OpenSpec command and skill files, such as `.claude/commands/opsx/*.md`, not the specs).
- `895e279` 2026-09-17 "BREKING CHANGE: Simplification". This commit moves `openspec/` and other files under `legacy/` (29 openspec paths renamed, 133 files changed).
- The sibling evidence file `evidence/methods/openspec.md` reports the commit-mix figure (13 of 23 commits between 2026-06-04 and 2026-09-03 touched only docs, OpenSpec or markdown files).

**Bears on:** P6, P8, P12.

## Where studies agree and disagree

**Agree: instruction files grow by addition and are rarely pruned.**
- Study 1 measures +226% over a file's lifetime, with deletions mainly in wholesale rewrites.
- Study 3: deletions are negligible and additions dominate.
- Study 5: a cap on the main file moved text into skills and nested rules, and the total kept growing.
- Study 15: in its survey, 77.78% of developers say they edit rules to correct AI errors, usually by adding prohibitions.
- Study 13 is milder for Skills: 60% end longer, but the median net growth is only +18 words.

**Agree: reasons are rarely recorded.**
- Study 12: 74.0% of directives carry no reason.
- Study 1: only 0.9% of instructions record their latent reasoning.
- Study 6: archived change records describe what changed, not why.
- Study 1 and study 5 both recommend recording the reason, or the model version, for each instruction so it can be retired later.

**Agree: drift is the main standing failure, and mechanical checks beat prose.**
- Drift and staleness is the largest or primary failure class in studies 5 and 26, and a central challenge in study 6.
- Mechanical checks outperform prose in studies 5 (exploratory, three runs per cell) and 21. Study 37 makes a related but different contrast: the gain from automatically evolving a harness sits in tools, middleware and long-term memory rather than in the system prompt. Study 4 advises enforcing rules with a linter.

**Disagree: do context files help?**
- **No measurable effect on success:**
  - Study 2: no significant change in success, with about 20% more cost.
  - Study 19: no measurable change in correctness.
  - Study 20: about as many projects saw their merge rate fall (26.35%) as rise by at least 20% (27.7%).
- **Help on efficiency or compliance:**
  - Study 17: about 29% lower runtime and about 17% fewer output tokens.
  - Study 15: artifact compliance up 22.99 points after rule updates.
  - Study 13: added rules raise compliance.
- **Disagreement on cost.** Study 2 finds higher inference cost, while study 17 finds lower runtime and fewer output tokens. They measure different things (total inference cost versus wall-clock time and output tokens) on different tasks.
- Inferred: the studies mostly agree that agents follow specific instructions, especially ones that name a command or path. They disagree on whether that follow-through turns into task success. Study 19 suggests one reason: different agents find different tasks borderline, so samples differ.

**Disagree: does file size or structure matter?**
- **No:**
  - Study 18: no detectable effect of size, position, architecture or conflict.
  - Study 2: length has no significant effect.
- **Yes:**
  - Study 1: excess instructions cost constraint satisfaction, at small scale.
  - Study 20: projects that improved had longer, better-sectioned files.
- Inferred: no study settles this.

**Disagree on the surface: are files maintained at all?** The share never edited after creation differs widely:

| Study | Sample | Share never edited after creation |
|---|---|---|
| 7 | Mature popular repositories, AGENTS.md, early | 50% of AGENTS.md files never changed |
| 11 | Mostly single-maintainer repositories, `.cursorrules` | 67.3% |
| 4 | 3,346 engineered projects | 38% of context files |
| 12 | 22,854 popular, active repositories (5,942 instruction sets with their own file history) | 18.2% (81.8% edited) |

- Study 3 reports the converse: 59% to 67% modified in more than one commit.
- Inferred: these differ by population and date, and are not contradictory. The more active and popular the sample, the more editing.

**Disagree on framing: how stale are the files?**
- Study 4 finds only 2.2% of path claims are real errors. Separately, of the claims that went stale, 61% were fixed, most in the same commit as the code change.
- Study 22 finds stale code-element references in 23.0% of repositories, and 1.27% of the references it could trace.
- These are different units (per claim versus per repository) and are compatible.
- Study 4 adds that dependency rules are a different case: 18% were broken on the day they were written.

**Disagree: can review keep up?**
- PR studies show high merge rates:
  - Study 27: 83.8% merged.
  - Study 29: 74.1% accepted unmodified.
- Surveys report that line-by-line review cannot keep up (study 35, 69%), and that reviewers want more evidence for AI PRs (study 36, 61.1%).
- Study 28 shows that merge and reject labels hide a lot: only 35.7% of rejections are clear agent failures.

**Relevance to the hypothesis under test.** The hypothesis: write high-level wishes or decisions, investigate where the product fits each, and turn that into checklists of status. No study tests this directly. The closest evidence:
- **Study 4.** Teams already write wishes as rules, but do not mark which are goals and which are facts. 18% of rules were false on the day they were written. The authors recommend stating "the target, the current exceptions, and the direction of change", which is close to a per-wish fit status.
- **Study 6.** Participants described spec-code checks mainly at completion, not over time. A check can show disagreement but not which side is wrong. The authors advise that "Practitioners should write or approve acceptance criteria even when agents produce the rest" (calling this the human's best-leveraged input is an inference).
- **Studies 1 and 12.** Recording the reason behind each item is what makes later pruning safe, and it is rarely done.
- **Study 5.** In one repository with three runs per cell, code checks stopped the failures they targeted whenever those failures occurred. The one prose rule whose effect could be measured (run-time estimates, on Sonnet 4.5) made no difference, and a single LLM audit caught about half of known drift.
- **Practitioner write-up.** The yubarta author's switch from full specs to ADRs points the same way. Keeping a complete second description of the system current cost more than it returned, while decision records with reasons stayed cheap. This is one practitioner, backed by commits.

## Not verified

- **"Introducing Beads" (Steve Yegge, Medium).** Fetching `https://steve-yegge.medium.com/introducing-beads-a-coding-agent-memory-system-637d7d92514a` failed twice with WebFetch (ECONNRESET), and the `curl` attempt saved no file. The quoted phrase calling markdown plans a "design mistake" is not verified, and none of the post's claims are used here. A web search snippet dates the post 13 Oct 2025; that date is also unverified.
- **2606.25257** exists, but it is a study plan with no findings (see study 14). No claims from it are used.
- **2602.14690** exists under a different current title (see study 9).
- **Third-party summaries of 2606.09090** said 612 files were checked. The abstract states only "356 repositories", but the full text (Table 1) confirms 612 configuration files, so this is now verified and used in study 22.
- **2605.18461, "One Developer Is All You Need".** The page exists (Vilas Boas et al., v2 19 May 2026). It reports a single enterprise case with figures supplied by the authors' organisation. I read only the abstract and use none of its numbers.
- **Studies cited inside other papers but not checked here:**
  - Hill's study of 88,052 pull requests on SDD (cited by study 6).
  - "Storey 2026" on triple or intent debt (cited by studies 4 and 6).
  - Zhang et al. 2026 on prose rules (cited by study 5).
