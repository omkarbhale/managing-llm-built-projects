# The instruction file keeps growing

This chapter is about the always-loaded instruction file: the root `CLAUDE.md` or `AGENTS.md` and whatever it imports, which the harness (the program that runs an agent session) puts into every session. It covers why the file grows and what people did about it, at what cost. Decisions stored in the file belong to [06](06-decisions-do-not-stick.md), document growth in general to [09](09-a-new-file-for-everything.md), and rules shared across a team to [17](17-alone-or-in-a-team.md).

## How to recognise it

- You hear yourself say "CLAUDE.md is thousands of lines", or "we cut it, and a month later it was back".
- The same rule appears again, louder: in capitals, with "NEVER", or with a count. One file records "Eleventh ask" and "Twelfth ask" for brevity, and admits "RULE -2 and RULE 0 below already said this and I still shipped multi-section replies".[^1]
- Parts of the file are not instructions: dated session notes, owner decisions, workstream status, a product table.
- `AGENTS.md` and `CLAUDE.md` say different things.
- A tool stops reading part of it. Codex loads 32 KiB of project instructions by default.[^2] One open issue reports a harness that reads only the first 24,000 bytes of a 51,594-byte file, so it "never receives sections 8 to 14".[^3]
- You dare not delete a rule because you no longer know why it is there.

Some measured series (units differ by evidence file):

| Repository | File | From | To | Dates | What happened |
|---|---|---|---|---|---|
| graphty-org/graphty-monorepo | `CLAUDE.md` | 11,681 B | 133,637 B, then 29,333 B | 2026-01-15 to 10-25; cut 10-31 | cut under a byte test[^4] |
| hatter6822/seLe4n | `CLAUDE.md` | 1,072 lines | 14,311 lines (1,013,250 B), then 467 | 2026-05 to 12-09 | three cuts in five months[^5] |
| spec-kitty/spec-kitty | `AGENTS.md` | 14,610 B | 139,652 B | 2026-05 to 12 | no budget[^6] |
| Runfusion/Fusion | `AGENTS.md` | 1,592 B | 126,102, 13,647, 71,073, 8,586, 75,326 B | to 2026-09-17 | cut twice, regrew each time[^7] |
| kunchenguid/no-mistakes | `AGENTS.md` | 3,707 B | 100,259 B, then 36,544 B | 2026-04-11 to 12 | three prunes, regrowth after each[^8] |
| climate-federation/legoESM | `CLAUDE.md` | 84 lines | 1,254 lines | 2026-03-26 to 11-08 | a dated rule per failure[^1] |
| bulletbiter99/air-action-sports | `CLAUDE.md` | 149 lines | 1,734, then 184 | 2026-05-06 to 11-10 | session log, then split[^9] |
| universaltill/universal-till | `CLAUDE.md` | 34 lines | 311, 128, 245 | 2026-07-07 to 12-06 | rewritten, regrew[^10] |
| quarto-dev/q2 | `CLAUDE.md`, then `AGENTS.md` | 3 lines | 723, 677, 786 | 2025-09-12 to 2026-12-07 | outside trim refused[^11] |
| elie222/rakazo | `AGENTS.md` | 119 words | 4,487, then 962 words | 2026-08-14 to 12-04 | cut by deleting what checks hold[^12] |
| wdcossey/Avonic | `CLAUDE.md` | 5,147 B | 84,634, then 58,153 B | 2026-10-14 to 12-05 | trim partly undone within the hour[^13] |

The published studies show the same direction. Instruction count more than triples over a file's life (+226%), and "Maintainers almost never remove instructions".[^14] In 2,303 context files, deletions are "consistently negligible".[^15] Growth is not universal: many files are never edited, and the fast growth here is in repositories with many agents and frequent incidents (idea I7 in [01](01-underlying-ideas.md)). In the repositories studied, the problem was absent in two situations. Some had no instruction file to grow: Aider-AI/aider never committed one, and its versioned prompts are product code (a local file would not show, since `.aider*` is gitignored).[^16] Others kept the always-loaded file small for months. smsharma/clax's `CLAUDE.md` went only from 401 to 521 lines between 2026-02-07 and 2026-09-02, though nothing in it is ever removed, so parts are stale.[^17] sirixdb/sirix's `AGENTS.md` is 53 lines under its own rule, "Prefer rewriting or pruning existing entries over appending new ones".[^18] abdelrahmannasr/yadflow's generated `AGENTS.md` is 15 lines at every version, but it is only weeks old.[^19] A small root did not mean the text stopped growing. sirix's `docs/LESSONS.md`, behind a pointer, went from 18 to 394 lines between 2026-11-15 and 2026-12-05.[^18] PIsberg/llm-fw's root stayed at 49 to 52 lines while its on-demand rule files went from 2,037 to 6,206 words.[^20] Where the instruction file is private or was never committed (voonhous/crforge, saurabhav88/EnviousWispr, anthropics/claudes-c-compiler), the evidence cannot say whether it grew.[^21][^22][^23]

## Why it happens

Most repositories show several of these at once.

- **Each incident becomes a rule.** legoESM went from 240 to 1,016 lines in under four weeks with rules written "after 8 retracted claims".[^1] In Dicklesworthstone/asupersync "each new section cites the incident", and the file never shrank across 69 revisions.[^24] Fusion adds a "Standing Rule" with "Motivating incidents" for each one.[^7]
- **Feature work leaves a line behind.** In 2389-research/orrery, 28 of 37 commits that touch `CLAUDE.md` also change code.[^25] In rakazo, 115 commits touched `AGENTS.md`, "most as one added line inside a feature PR".[^12] This is an inference: nobody owns the question of whether a line belongs in every session.
- **Agents and installers write into it.** `bd init` appended a duplicate 113-line section to jeffreyp/goread2's `AGENTS.md`.[^26] A GSD command added 275 lines to peterjpitcher/the-anchor-management-tools' `CLAUDE.md` in one commit.[^27] A memory tool overwrote bobmatnyc/claude-mpm's `CLAUDE.md` with a 51-line "Framework: Flask" template six times.[^28]
- **The file doubles as something else, and grows at that rate.** air-action-sports used it as a session log; its standing rules began at line 559.[^9] erpvarsha-star/forge-os-trial appended every owner answer as a dated section.[^29] seLe4n's "Active workstream context" reached 9,840 lines.[^5]
- **Copies.** TeFuirnever/Murmur's `AGENTS.md` and `CLAUDE.md` "had drifted in both directions".[^30] jasperfordesq-ai/Project-NEXUS pastes the same 20,256-byte generated index into both.[^31]
- **Adding is cheap and local; removing is global and risky.** In q2, an outside trim from 785 to 109 lines, "No rule is dropped", all checks green, was closed by the project lead: "I seriously do not consider this to be low risk".[^11] forge-os called archiving "a safety-critical edit, not housekeeping".[^29]
- **An ignored rule gets more emphasis, not a different form.** legoESM's counted asks, ghuntley/cursed's guardrails numbered with ever longer runs of 9s, and asupersync's "NEVER EVER DO THAT AGAIN" all restate a rule that did not work.[^1][^32][^24] the-anchor's own audit found one mandatory block "Demanded every session, obeyed 2/30" and concluded "Governance accretes and never sheds".[^33]
- **No limit, or only a tool's limit.** spec-kitty has "no size budget or test that caps it".[^6] apache/airflow and vercel/next.js cut because of the Codex byte cap, not a measured loss of quality.[^2]

This is an inference from the above: every pressure on the file adds text, and only a deliberate, costly human act removes it (idea I7 in [01](01-underlying-ideas.md)).

## What people do about it

### A wholesale cut, and checking that the cut lost nothing

**The idea.** When the file feels too long, someone rewrites it in one pass and removes or relocates most of it. A careful version treats the cut as a move and checks that every removed rule still exists somewhere, or was dropped on purpose.

**How it looks.** It is the most common response, seen in about 35 independent repositories. Fusion compressed `AGENTS.md` from 1,028 to 449 lines, removing "changelog-style fix logs".[^7] seLe4n's third cut opened the file with "This file holds durable rules only".[^5] Two repositories checked their cuts. air-action-sports: "Every heading removed from CLAUDE.md (65 of them) was extracted from the diff and checked against the new files", plus a "Moved out of this file" index.[^9] universal-till's independent review "found 7 dropped/weakened nuances … — all restored".[^10]

**Over time.** Cuts did not hold on their own. HadrienT/quant-modeling's trim regrew the same evening.[^34] The day after no-mistakes' last prune, one contributor PR added about 18.5 KB.[^8] universal-till reached 76% of its old peak in 11 weeks; 30 of 35 later commits made it longer.[^10] Where a root held, the growth went elsewhere: seLe4n's went from 451 to 467 lines in two months, but "the same accretion now happens in files that agents are told to read 'on demand'".[^5] A verified study finds files regrow faster after a wholesale rewrite (+4.8% per commit against +2.8% before).[^14]

**What it costs.** Repair work. seLe4n restored, the same day, two blocks that scripts grep for.[^5] Cuts lose rules: singlepagestartup's compaction dropped a test-format rule from `AGENTS.md`, so "Codex agents no longer receive the rule".[^35] forge-os said its history moved "**verbatim** (nothing dropped)"; the evidence reader's own comparison found 77 of 3,467 unique lines in no file, including the session-start protocol.[^29]

**When it does not apply or fails.** It works best on material that can be named and moved as a block: session logs, workstream narrative, incident history ("~90% was incident history" in universal-till).[^10] It fails when nothing changes the rate of addition afterwards. A check of the cut fails when rules are condensed rather than moved (forge-os), or when it counts the wrong unit: singlepagestartup's duplicate checker treats `AGENTS.md` and `CLAUDE.md` as one home, so it cannot see a rule missing from one.[^35]

### Detail loaded on demand, and rules placed where their code lives

**The idea.** Keep in the always-loaded file only what every session needs. Move the rest into on-demand instructions: skills with trigger descriptions, "read X before Y" pointers, or nested and path-scoped files that load only in their directory.

**How it looks.** kunchenguid/firstmate's "inline-stub pattern" leaves a one-line trigger and moves the detail to a skill; it "exists because `AGENTS.md` grew from 585 to 958 lines between its last two restructures, entirely from conditional detail added inline".[^3] Smana/cloud-native-ref keeps one lazy `AGENTS.md` per directory: "A rule belongs in the directory it governs. Adding it to the root file re-creates the always-on problem".[^36] graphty injects area rules only when a matching file is edited.[^4]

**Over time.** The always-loaded file stayed smaller and the on-demand layer grew, usually faster. In no-mistakes, "Total agent memory is about 245 KB today, against about 100 KB at the August peak. Pruning moved content; it did not remove it".[^8] Escherbridge/fractalengine went from 1 directory file of 263 lines to 91 files and 38,543 lines in about six months; the evidence reader infers they are "effectively a per-module decision log and changelog".[^37] Two splits failed outright. aqm857886159/Nomi merged its split back the next day because the pointer "is read by nobody and is in effect dead".[^38] Smana's first split "silently failed. Every rule used Cursor's `globs:` key, so all rules loaded every session".[^36]

**What it costs.** More files, each needing an owner (firstmate: 5 to 136 Markdown files).[^3] Triggers that do not fire: EmpiricaAI/empirica reports one skill "loaded 3 times against about 4,970" occasions where it applied, "because its trigger … asks the model to catch a moment it cannot see from inside"; the counts come from private telemetry.[^39] Pointers a second tool ignores: in seLe4n, "a tool that loads only `AGENTS.md` (for example the Codex reviewer) gets the rules only if it follows the pointer".[^5] A verified study finds agents keep "about 51% of the action gain" when a skill body loads only on demand.[^40]

**When it does not apply or fails.** When a rule must hold without a trigger. quant-modeling keeps "the rules a session must apply without a trigger" in the root.[^34] The storytold organisation rejected linking for every-task rules: "Agents do not reliably open links".[^41] It does not reduce total text: routing moves text.

### Size ceilings, in bytes rather than lines

**The idea.** Give the always-loaded file a number. A change that would exceed it must prune or move text first.

**The graphty case.** graphty's root `CLAUDE.md` was 11,681 bytes on 2026-01-15. It doubled about every ten days in September and October and peaked at 133,637 bytes on 2026-10-25. On 2026-10-31, `c9bab3857b` cut it to about 28 KB, moved area rules "to where they apply", and listed in the commit message where each block went. A test now fails a root file over 30 KB and a package file over 20 KB. The budget binds: later commits move text out "to make room under its size budget", and the team's issue skill treats `CLAUDE.md` as a collision file because "two clean merges can push CLAUDE.md past its size test". On 2026-12-09 the root was 29,333 bytes, 95% of its budget. But the budget covers `CLAUDE.md` files only. Skills grew fastest (one from 8,104 to 57,656 bytes), and always-loaded plus on-demand text went only from about 544 KB on 10-25 to about 515 KB. The always-loaded file fell 75%; the total fell about 5%.[^4]

**Other examples.** gastownhall/beads fails a root `AGENTS.md` over 20,000 bytes, and its message says to "move area-specific rules into a nested AGENTS.md".[^42] pmatos/jsse caps every authored file at 20,000 bytes in pre-commit and required CI; its `AGENTS.md` sits 25 bytes under.[^43] williamblair333/Uncle-J-s-Refinery turned another tool's 24,000-character cap into a test that has since forced several trims.[^44]

**Over time.** Limits checked by a test held over short windows: graphty since 2026-10-31, jsse since 2026-10-19, beads since 2026-10-05.[^4][^43][^42] Limits held only by review were loosened. Nomi's ratchet went from "bytes only go down; adding a rule must delete two" to "reduce where possible; where it cannot be reduced, it need not be", and the file grew from 6,504 to 8,913 bytes.[^45] storytold/craft-contrib dropped its limit: "A fixed number makes rule changes squeeze text to fit instead of asking whether it belongs there. Nothing checks the limit automatically". The next merge passed 8 KB.[^46]

**What it costs.** Text squeezed to fit, and many small files: jsse's `docs/agents/` holds 73 files. One jsse decision record keeps files in place "because the staged-file token ratchet bars moving an oversized file to a new path".[^43]

**When it does not apply or fails.** When the limit measures something that can grow another way.

- Lines. rvdbreemen/OTGW-firmware's 230-line test was met with longer lines: "+31% in 34 days at +10 lines".[^47] Avonic's trim cut bytes by 39% while lines went from 481 to 432.[^13] spec-kitty has one line of 13,513 characters.[^6]
- Root only. beads' budget "caps only the root file"; graphty's skills have none.[^42][^4]
- Per file. jsse's cap "limits bytes per file, not total instruction volume".[^43]

A verified case study found the same: a size-cap lint shrank one `AGENTS.md`, but "Total rule text did not shrink when the cap came in"; it rose 3.5-fold.[^48]

### Prose rules replaced by checks

**The idea.** If a linter, test, hook or CI job already enforces a rule, delete its prose from the always-loaded file and let the check's failure message teach the agent when it matters (idea I3 in [01](01-underlying-ideas.md)).

**How it looks.** rakazo: "AGENTS.md drops from 29 KB to 6 KB: rules that a check, Biome, a test or the new PR metadata job already enforces are deleted".[^12] kenn-io/msgvault "removed descriptions of checks already enforced by golangci-lint".[^49] legoESM's PR "gates for the rules, not more emphasis on them" says: "Both rules broken in the session that prompted this were ALREADY in this file … adding a MECHANICAL GATE does".[^50] Nomi deleted eleven items a gate already covered.[^51]

**Over time.** Where measured, the deleted prose stayed out, over short windows: rakazo's root was unchanged for the five days observed.[^12] legoESM shows the limit: its PR body says "`CLAUDE.md` shrank", but the file went from 880 to 974 lines in that change and reached 1,254 lines by 2026-11-08; prose stayed for its five "honour-system" rules.[^50]

**What it costs.** Writing and keeping the checks. rakazo's cut needed a new PR-metadata job and two ratchets, and one rule came back "since no check holds that".[^12] Whether more gates are worth their upkeep is disputed. The evidence favours keeping checks that execute the product and cutting checks of paperwork or prose ([13](13-cannot-read-everything.md)); Murmur's vision states the counter-position, that gates "only increase, never decrease, unless there is a recorded replacement".[^52]

**When it does not apply or fails.** When the rule is about judgement, reply style or care in reasoning, like legoESM's honour-system rules.[^50]

### One canonical file with pointers, or generated from one source

**The idea.** Keep one instruction text. Every vendor-specific file becomes a pointer, an import (`@AGENTS.md`) or generated output, so the same rules are not kept, and grown, twice. Chapter [08](08-documents-drift-from-code.md) covers document copies in general.

**How it looks.** msgvault made `CLAUDE.md` import `AGENTS.md`, taking it from 449 lines to 3.[^49] Murmur merged its two drifting files.[^30] singlepagestartup gives the reason: "An adapter that also states a rule creates a second home for it, and the two copies drift the moment either is edited".[^35] seLe4n tried a symlink (it failed under `core.symlinks=false`), then a generator with a check, and settled on a 10-line pointer.[^5] yadflow generates a 15-line `AGENTS.md`.[^19]

**Over time.** Unification removes duplication once; it does not stop growth. msgvault's `AGENTS.md` then doubled from 6,972 to 13,965 bytes through about 15 one-rule PRs.[^49] yadflow's generated file stayed fixed while its skills grew from 133,496 to 633,744 bytes.[^19]

**What it costs.** Little, though symlinks break on some platforms.[^5]

**When it does not apply or fails.** When a tool reads only its own file.[^5] Where files stay parallel, the second is never slimmed: OTGW cut `CLAUDE.md` twice, never its 945-line `AGENTS.md` or 1,490-line Copilot file.[^47]

### Shared organisation text (brief)

One shared text, copied into each repository, holds the common rules. In the storytold organisation, local files that had peaked at up to 248 lines fell to under 100 after the shared block came in, and grew by 0 to 6 lines in three weeks.[^53] Hexalith/Hexalith.EventStore cut its `CLAUDE.md` by moving text into an organisation-wide file that grew from 28 to 380 lines the same day.[^54] The full account is in [17](17-alone-or-in-a-team.md).

### A reason and a retirement trigger for each rule

**The idea.** Store why each rule exists and when to review or delete it, so that a later reader can tell which rules are safe to remove (idea I6 in [01](01-underlying-ideas.md)).

**How it looks.** Nomi keeps a registry where every rule names the problem it treats, its enforcement, a `review_on` date and a `delete_when` condition.[^51] OTGW keeps a directive changelog: "The running instruction text states only the rule in force; the history lives here".[^47] universal-till keeps the file "rules only": "the *why* is in the linked ut-docs issue".[^10]

**Over time.** Nomi's review date, 2026-12-01, passed with no visible commit to the registry (an inference from `git log`; a review may have happened privately).[^45] OTGW's changelog has lagged since 2026-11-28.[^47] universal-till's file regrew anyway.[^10]

**What it costs.** One more structure to keep current. Reasons pasted inline cost bytes on every session: forge-os's rule "Keep the reason attached to the rule" turned the file into a decision log.[^29] q2 pruned the other way, removing "rationale-only content that does not change agent behavior".[^11]

**When it does not apply or fails.** When the reason sits in the loaded text, or nobody acts on the review date. The verified literature favours recorded reasons: files that record them are rewritten 33% less often, though only 0.9% of instructions do; the real-file pruning test behind that used 11 files and one seed.[^14]

### Limits on who may add, with personal instructions kept out

**The idea.** Adding to the always-loaded file becomes a human decision; agents may correct wrong facts but not add rules. A related move keeps one person's instructions out of the shared file.

**How it looks.** firstmate tells its agents to edit a managed project's file "only to correct factually wrong information … additions are a deliberate human choice because every entry taxes every agent session of that project".[^55] no-mistakes built the same rule into its pipeline.[^56] cursed's owner wrote "DO NOT PLACE STATUS REPORT UPDATES INTO @AGENT.md".[^32] crforge gitignored its `CLAUDE.md`, and EnviousWispr made its whole instruction set local-only.[^21][^22]

**Over time.** no-mistakes softened its rule to "review memory-file changes without blocking them". It binds only the pipeline's own agents; outside contributors' agents write first, and the file regrew from 11,987 to 36,544 bytes.[^56][^8] cursed's agent memory file was reset four times, then deleted.[^32] Private files make growth invisible, not absent: EnviousWispr's size cannot be measured after 2026-03-03.[^22]

**What it costs.** Knowledge agents would have recorded, and review attention; with private files, other contributors and CI never get the rules.

**When it does not apply or fails.** When many contributors with their own agents edit the file, or when a second person or a CI agent needs the private rules ([17](17-alone-or-in-a-team.md)). The evidence is thin: one author's two repositories plus cursed.

### Tuning the file from evidence of use

**The idea.** Decide what to add, keep or delete from measurements (transcripts, load counts, ablations, audits), not from memory.

**How it looks.** The Backpass method proposes edits only from quotes in at least two sessions, removes a rule only on evidence of harm, and has a human apply each edit ([16](16-packaged-methods-and-practice.md)).[^57] empirica split its constitution skill after counting that it "was loaded 12 times against ~540 session starts" (private telemetry).[^39] rakazo's author reports an ablation in a PR body: full file 85.0, pruned 84.7 at lower cost, almost none 82.5 at higher cost; the repository holds neither harness nor results.[^12] the-anchor's audit produced the "obeyed 2/30" finding, and the block was removed.[^33]

**Over time.** Gains wore off between runs. In one Backpass adopter, lowicz/oncall, `AGENTS.md` was back above its pre-run size within ten days. The tool's own repository cut its `AGENTS.md` from 33,498 to 7,240 bytes by a human-requested audit, not a run.[^57]

**What it costs.** Model cost ("≈ USD 17 per file on 50 sessions" in one report), local transcripts, and for ablations a benchmark.[^57]

**When it does not apply or fails.** When it runs once, when there are no local transcripts (CI-only or cloud agents), or when the budget misses other always-loaded files.[^57]

## Where the evidence disagrees or is thin

- **Do context files help?** Gloaguen et al. (arXiv 2602.11988, verified) find no general gain in task success and over 20% more inference cost.[^58] Lulla et al. (arXiv 2601.20404) report lower runtime, but that study is abstract only, not checked.[^59] They measure different things. In repositories, the only measurement is rakazo's ablation, recorded in a PR body.[^12]
- **Does size itself matter?** Unsettled. Gloaguen et al. find length has no significant effect.[^58] The study that varies size directly (arXiv 2605.10039) is abstract only, not checked.[^60] People cut because of tool caps and token cost: in msgvault "The binding constraint was a tool limit … not a measured quality effect".[^49]
- **Where a ruling lives.** In the always-loaded file it is seen (idea I4), but it grows the file and makes a second copy (ideas I5 and I7). Behind a pointer it has one home but is opened less (storytold's "Agents do not reliably open links"; Nomi's pointer "read by nobody").[^41][^38] The evidence shows both costs and settles neither; chapter [06](06-decisions-do-not-stick.md) states the same trade-off.
- **Is cutting risky?** q2's lead refused a trim with every check green.[^11] Some cuts lost rules (singlepagestartup, forge-os, universal-till).[^35][^29][^10] Others cut 70 to 90% and kept it (beads, graphty, rakazo).[^42][^4][^12] No repository measured agent behaviour before and after a cut.
- **Budgets: helpful or distorting?** graphty's commits show the cap forcing moves; storytold dropped its limit for squeezing text; jsse's cap shapes where code lives; OTGW's line cap was met with longer lines.[^4][^46][^43][^47]
- **Copy or link shared rules.** storytold copies on an unmeasured premise; [17](17-alone-or-in-a-team.md) sets out the disagreement.[^41]
- **Thin.** Enforced budgets are weeks old, so "held" means held over that window. Write limits and per-rule review dates are each seen in very few repositories, and private instruction files cannot be measured.

## Related problems

- [06](06-decisions-do-not-stick.md): rulings written into the file are a main growth cause; 06 covers them as decisions.
- [09](09-a-new-file-for-everything.md): every cut that moves text creates on-demand files.
- [08](08-documents-drift-from-code.md): unpruned instruction files go stale, and copies drift.
- [17](17-alone-or-in-a-team.md): shared organisation text, and what private instructions cannot bind.
- [07](07-a-fix-keeps-coming-back.md): an incident rule is a prose answer to a recurring fault; 07 covers checks.
- [16](16-packaged-methods-and-practice.md): methods that grow the file or fight it, and blocks tools leave behind, such as a 417-line tracker import exponential-im/exponential kept for ten months (idea I11).[^61]

## Evidence

- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md)
- [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md)
- [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md)
- [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md)
- [evidence/universaltill-universal-till.md](../evidence/universaltill-universal-till.md)
- [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md)
- [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md)
- [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md)
- [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md)
- [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md)
- [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md)
- [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md)
- [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md)
- [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md)
- [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md)
- [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md)
- [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md)
- [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md)
- [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/smsharma-clax.md](../evidence/smsharma-clax.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)
- [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md)
- [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md)
- [evidence/methods/agents-md.md](../evidence/methods/agents-md.md)
- [evidence/methods/backpass.md](../evidence/methods/backpass.md)
- [evidence/literature.md](../evidence/literature.md)

## Notes

[^1]: climate-federation/legoESM, `CLAUDE.md` line counts per commit and response-style section; `772388ea63`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^2]: `codex-rs/config/src/config_toml.rs@fdabd8d78e` line 76; https://github.com/apache/airflow/pull/73254; vercel/next.js `bae89014c1`; see [evidence/methods/agents-md.md](../evidence/methods/agents-md.md).
[^3]: kunchenguid/firstmate, https://github.com/kunchenguid/firstmate/issues/8966; `.agents/skills/firstmate-coding-guidelines/SKILL.md` (585 lines at `9e21160a`, 958 at `a80b62da`); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^4]: graphty-org/graphty-monorepo, root `CLAUDE.md` sizes by `git show <c>:<file> | wc -c` (peak `f4b09e0611`); `c9bab3857b`; `e8fcf71fd2`; `tools/claude-md-size.test.mjs`; `tools/claude-area-rules.mjs`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^5]: hatter6822/seLe4n, `c8fddfe7e`, `7f6887deb`, `4f318ba59`, `23012a5ef` (PR #906), `68eff0348`, `155162a6b`, `5ab2d4153`; #906 Risks; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^6]: spec-kitty/spec-kitty, `AGENTS.md` at `e596bfd7f7` (139,652 bytes; line 639 is 13,513 characters); see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^7]: Runfusion/Fusion, `bd48f1961`, `d04c7803e`; size table in the evidence file; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^8]: kunchenguid/no-mistakes, `0b0f308` (#446), `13cdf1a`, `d9f1f8c`, `0e46580` (#1104); see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^9]: bulletbiter99/air-action-sports, `94ce2bd`, `e6d5876`, `3baa703`; https://github.com/bulletbiter99/air-action-sports/pull/428; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^10]: universaltill/universal-till, `4ac94b681`; `docs/code-reviews/2026-09-23-claude-md-compaction-2455.md`; `CLAUDE.md` lines 3–5; see [evidence/universaltill-universal-till.md](../evidence/universaltill-universal-till.md).
[^11]: quarto-dev/q2, `84ca84de`, `21c23b44`, `cb5c1d64`; https://github.com/quarto-dev/q2/pull/1471; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^12]: elie222/rakazo, `2ba72e370` (#7773); the ablation is in the #7773 body only (Author says); see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^13]: wdcossey/Avonic, `16b1fb93` (PR #320), `99107700`; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^14]: "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095; [evidence/literature.md](../evidence/literature.md), study 1.
[^15]: "Agent READMEs: An Empirical Study of Context Files for Agentic Coding", arXiv 2511.12884; [evidence/literature.md](../evidence/literature.md), study 3.
[^16]: Aider-AI/aider, no agent instruction file at any path in any commit (`git log --all --name-only`); `.aider*` gitignored since `619cf47f5`; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^17]: smsharma/clax, `CLAUDE.md` at `6a6b233` (401 lines) and `7b22f88` (521 lines); see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^18]: sirixdb/sirix, `AGENTS.md@9ec118beb` lines 48-53; `095be6eb3`; `docs/LESSONS.md` by `git show <c>:<file> | wc -l`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^19]: abdelrahmannasr/yadflow, `AGENTS.md` at `cba3da49`, `68f9115f`, `b867f9fc`; skill sizes by `git ls-tree -r -l <rev> skills`; see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md).
[^20]: PIsberg/llm-fw, `CLAUDE.md` at `6fcc2fed` and `347565dd`; `.claude/rules/` word counts in the evidence file; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^21]: voonhous/crforge, `ec78496c`, `f266fdfe`; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^22]: saurabhav88/EnviousWispr, `54152521`; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^23]: anthropics/claudes-c-compiler, `AGENT_PROMPT.md` never committed; https://github.com/anthropics/claudes-c-compiler/issues/222 and https://github.com/anthropics/claudes-c-compiler/issues/226; see [evidence/anthropics-claudes-c-compiler.md](../evidence/anthropics-claudes-c-compiler.md).
[^24]: Dicklesworthstone/asupersync, `AGENTS.md` revisions `b332c4ff0` to `e30c91fd7`; `AGENTS.md` line 1493; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^25]: 2389-research/orrery, `c4ab264`, `2b69b86`; see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^26]: jeffreyp/goread2, `32e426f5`, `d7134c46`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^27]: peterjpitcher/the-anchor-management-tools, `c257af643`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^28]: bobmatnyc/claude-mpm, de19fbba0 … 6d168b1a0 (six overwrites); see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^29]: erpvarsha-star/forge-os-trial, `CLAUDE.md@4a1b887` (L24 and dated sections); `f67cadb`; the 77-line comparison is the evidence reader's own check; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^30]: TeFuirnever/Murmur, `73f13b0` (#428); see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^31]: jasperfordesq-ai/Project-NEXUS, `c3b6325e0`; root session load measured in the evidence file; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^32]: ghuntley/cursed, `30b99f8`; `PROMPT.md` at `87b299d`; `75e028c`, `8c28b37`, `16dadc9`; see [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md).
[^33]: peterjpitcher/the-anchor-management-tools, `tasks/claude-code-audit-report.md` l.99, l.122; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^34]: HadrienT/quant-modeling, PR #443; `66cbff1`; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^35]: singlepagestartup/singlepagestartup, `7094d9195a`; `.agents/README.md`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^36]: Smana/cloud-native-ref, ADR-0038 (`website/content/docs/decisions/0038-agent-instructions-in-agents-md.md`); `39b1e7077`; `36208b5e1`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^37]: Escherbridge/fractalengine, directory `AGENTS.md` totals (`git log --diff-filter=A -- '*/AGENTS.md'`); see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^38]: aqm857886159/Nomi, `ab3d24754`, `67f55d598` ("「详见 CLAUDE-RULES.md」的跳转无人读、形同失效"); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^39]: EmpiricaAI/empirica, `authoring-guidance/SKILL.md`; `d70b392b6`; load counts from private telemetry, not verifiable; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^40]: "Agent Skill Evolution: How Revisions Affect Coding Agents", arXiv 2610.04832; [evidence/literature.md](../evidence/literature.md), study 13.
[^41]: storytold/craft-contrib, RFC-0072 L131-133; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^42]: gastownhall/beads, `0773e6334`; `test/docsync/agentfiles_test.go` (`rootAgentsMaxBytes = 20000`); see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^43]: pmatos/jsse, https://github.com/pmatos/jsse/pull/1131; ADR `2026-10-26-0854-node-host-mode.md`; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^44]: williamblair333/Uncle-J-s-Refinery, `tests/test_ask_agy.py::test_shipped_rules_block_includes_claude_md_and_fits`; `e7ea77a`, `d75bde5`, `2f3a4fa`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^45]: aqm857886159/Nomi, `3a50c5240` ("字节只减不增；加一条规则必须删两条"), `511213779` ("能减就减，实在减不了可以不减"); `git log -- docs/engineering/rules.json`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^46]: storytold/craft-contrib, #112 (`d6f6dfe`); see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^47]: rvdbreemen/OTGW-firmware, `da086ae6`, `243f14d7`; `tests/test_claude_md_core.py`; `directive-changelog.md:3-6`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^48]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578; [evidence/literature.md](../evidence/literature.md), study 5.
[^49]: kenn-io/msgvault, `377d8dd7`, `cd143809`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^50]: climate-federation/legoESM, `1b78058860` (PR #1636); see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^51]: aqm857886159/Nomi, `docs/engineering/rules.json`; `dbda4f01f`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^52]: TeFuirnever/Murmur, VISION.md@f742a1d:67 ("门禁只增不减,除非有记录在案的替代方案"); see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^53]: storytold organisation, craft-contrib `7853567`; filmcraft #5090; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^54]: Hexalith/Hexalith.EventStore, `1eeb4842`; AI.Tools `6eca284`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^55]: kunchenguid/firstmate, `AGENTS.md` line 160; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^56]: kunchenguid/no-mistakes, `agent.MemoryFilesRule` (#1189), softened by #1203; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^57]: Backpass method, `VISION.md:19`; lowicz/oncall `2e49644`, `0eec6f7`; https://github.com/kunchenguid/backpass/pull/156; https://github.com/kunchenguid/backpass/issues/111; see [evidence/methods/backpass.md](../evidence/methods/backpass.md).
[^58]: "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?", arXiv 2602.11988; [evidence/literature.md](../evidence/literature.md), study 2.
[^59]: "On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents", arXiv 2601.20404, abstract only; [evidence/literature.md](../evidence/literature.md), study 17.
[^60]: "Instruction Adherence in Coding Agent Configuration Files: A Factorial Study of Four File-Structure Variables", arXiv 2605.10039, abstract only; [evidence/literature.md](../evidence/literature.md), study 18.
[^61]: exponential-im/exponential, `.taskmaster/CLAUDE.md` imported 2025-08-09 to 2026-06-17, removed in `9077a450`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
