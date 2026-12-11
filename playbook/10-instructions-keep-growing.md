# Playbook 10. The instruction file keeps growing

Evidence and cases: [guide chapter 10](../guide/10-instructions-keep-growing.md). This page is about the always-loaded instruction file: the root `CLAUDE.md` or `AGENTS.md` and whatever it imports, which the harness (the program that runs an agent session) puts into every session. It shows how to tell whether yours is growing the wrong way, how to start one that stays small, how to cut one that has grown, and how to stop it regrowing. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Give the file a limit in bytes and make a test fail when a change goes over it. **[Seen]** ([10, size ceilings](../guide/10-instructions-keep-growing.md#size-ceilings-in-bytes-rather-than-lines): graphty-org/graphty-monorepo, gastownhall/beads and pmatos/jsse, held for weeks). Limits kept only by review were loosened.
- Cut by moving, not deleting, and have a second reader check that nothing was lost. A cut alone did not hold. **[Seen]** ([10, wholesale cut](../guide/10-instructions-keep-growing.md#a-wholesale-cut-and-checking-that-the-cut-lost-nothing): bulletbiter99/air-action-sports, universaltill/universal-till).
- Write a check instead of a rule where a check can catch the fault. **[Seen]** ([10, checks](../guide/10-instructions-keep-growing.md#prose-rules-replaced-by-checks): elie222/rakazo and others, held over short windows; not for rules about judgement).
- Make adding a line a human decision. **[Inferred]** (the rule is seen in kunchenguid/firstmate and kunchenguid/no-mistakes, [10, who may add](../guide/10-instructions-keep-growing.md#limits-on-who-may-add-with-personal-instructions-kept-out), with no outcome measured; no-mistakes softened it and its file regrew).
- Count all loaded and on-demand text, not only the root. **[Inferred]** (graphty's root fell 78%, its total about 5%).
- With nothing yet, write a short file and a byte test; skip registries and splits. **[Inferred]** (small roots held for months in smsharma/clax and sirixdb/sirix; two splits failed outright).

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

The checks are **[Proposed]**; "Backing" names the failure each looks for.

| Check | A "yes" means | Backing |
|---|---|---|
| Run `wc -c` on the root file, every file it imports and nested files. Find each tool's byte cap. | A file over a cap is partly unread. | Symptom **[Seen]**: Codex loads 32 KiB by default; an open issue in kunchenguid/firstmate reports a harness reading 24,000 of 51,594 bytes. |
| At five commits across the file's life, run `git show <commit>:<file>` and count bytes. | Many times its first-month size, or cut and regrown. | Symptom **[Seen]**: graphty's `CLAUDE.md` went from 11,681 bytes (2026-01-15) to 133,637 (2026-10-25); Runfusion/Fusion cut twice and regrew. |
| Read the last ten changes to the file: a person deciding, a feature change with one extra line, or an install command? | Mostly the last two: nobody decides. | Symptom **[Seen]**: 28 of 37 commits touching `CLAUDE.md` also changed code (2389-research/orrery); `bd init` appended a 113-line section (jeffreyp/goread2). |
| Search for dates (`grep -nE '[0-9]{4}-[0-9]{2}-[0-9]{2}' <file>`) and capitals (`grep -n -e NEVER -e ALWAYS <file>`). | Dates: the file is a log. Capitals or counts: a rule was ignored and restated. | Symptom **[Seen]**: "Eleventh ask" in climate-federation/legoESM; standing rules began at line 559 in air-action-sports. |
| Pick ten rules. Why is each there? Does a linter, test or hook already enforce it? Do transcripts show it followed? | Unexplained, enforced or skipped rules are candidates to move. | Symptom **[Seen]**: elie222/rakazo went from 29 KB to 6 KB deleting what checks held; a mandatory block was "obeyed 2/30" (peterjpitcher/the-anchor-management-tools). |
| Count files and bytes in skills (instruction files loaded on demand by a trigger description), nested files and lessons files. | Growth there while the root is flat: the problem moved. | Symptom **[Seen]**: sirixdb/sirix's `docs/LESSONS.md` went from 12 to 394 lines in three weeks behind a 53-line root. |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A wholesale cut, nothing else changed | The file regrows within weeks. **[Seen failing]**: kunchenguid/no-mistakes regrew after each of three prunes; universal-till reached 76% of its peak in 11 weeks; wdcossey/Avonic's trim was partly undone within about an hour. | **[Inferred]** Pair the cut with a byte test and a rule on who may add (section 2, steps 2 and 3). |
| A cut checked by headings or by "nothing dropped" | Rules were condensed, not moved. **[Seen failing]**: erpvarsha-star/forge-os-trial said "verbatim (nothing dropped)", yet 77 of 3,467 unique lines were in no file, including the session-start protocol. | **[Inferred]** Check every old line, not headings, against every file a tool reads (section 3, step 4). Rests on forge-os-trial's 77 missing lines; universal-till's independent review found 7 dropped nuances, all restored. |
| A louder rule (capitals, counts) | The rule was already there and ignored. **[Seen failing]**: legoESM, ghuntley/cursed, Dicklesworthstone/asupersync. | **[Seen]** A check instead: rakazo's cut held for the five days observed; legoESM's pull request added "gates for the rules, not more emphasis", yet its file kept growing. |
| A limit counted in lines, held by review, or on the root only | Lines lengthen, review loosens, other layers escape. **[Seen failing]**: rvdbreemen/OTGW-firmware's 230-line test (bytes up 31% in 34 days, lines up 10); aqm857886159/Nomi's "adding a rule must delete two" became "reduce where possible". | **[Seen]** A byte test that fails; **[Inferred]** that it covers every layer. |
| The file as session log, decision log or status page | It has dated sections or narrative. **[Seen failing]**: air-action-sports (149 to 1,734 lines); hatter6822/seLe4n (9,840 lines of "Active workstream context"). | **[Proposed]** One home per kind (section 2, step 4). |
| A pointer carrying a rule every task needs | Agents do not open it. **[Seen failing]**: Nomi's split merged back the next day ("read by nobody"); storytold/craft-contrib: "Agents do not reliably open links". | **[Seen]** Keep trigger-free rules in the root (one repository: HadrienT/quant-modeling). |

### Which situation are you in?

- **Nothing yet, or a short file.** Section 2.
- **A file exists and is the wrong kind of thing.** Section 3, using section 2's choices for the replacement.
- **Large or regrowing.** Section 3, then 4.
- **Small and healthy.** Section 4. Small is not correct: smsharma/clax's small file kept stale passages.

## 2. Set it up from nothing

The sequence is **[Proposed]**: I arranged practices seen separately. Each step says which part was seen.

### Step 1. Write what the file is for, at the top

**[Proposed]** template. Seen in part: seLe4n's third cut opened with "This file holds durable rules only".

```
# <project> instructions
This file holds rules a session must apply without looking anything up.
It does not hold session notes, status, owner decisions, incident history, long reasons.
Those live in: status <source>; decisions <record>; incidents <tracker>; detail <place>.
Limit: <N> bytes, enforced by <test>. Over the limit, move or remove text first.
```

### Step 2. Put a limit in bytes under a test that fails

**[Seen]**: graphty fails a root file over 30 KB; beads fails a root `AGENTS.md` over 20,000 bytes; jsse caps every authored file at 20,000 bytes in pre-commit and required CI. All are weeks old. Costs: text squeezed to fit, and many small files (jsse's `docs/agents/` holds 73). The chapter gives no general number: choose one below the cap of every tool that reads the file, and write it down. Make the message say what to do, as beads' does. The script below is **[Proposed]**; the seen parts are the byte limit, the test and the message.

```
#!/bin/sh
limit=<bytes>; status=0
for f in <root file> <imported files> <directory instruction files>; do
  [ "$(wc -c < "$f")" -gt "$limit" ] && { status=1
    echo "$f is over $limit bytes. Move area rules to their directory, detail to <on-demand place>, or replace the rule with a check."; }
done; exit $status
```

Add a report-only line printing total bytes of all instruction text, skills included. **[Inferred]**: graphty's budget covers `CLAUDE.md` files only, a skill grew from 8,104 to 57,656 bytes, and the total fell only about 5%. With agents landing in parallel, run the test again on the merged result, not only on each branch (**[Inferred]**: graphty's issue skill treats `CLAUDE.md` as a collision file because "two clean merges can push CLAUDE.md past its size test"; one repository).

### Step 3. Make adding a human decision, in the places agents read

**[Inferred]**: the rule is seen in two repositories with no measured outcome. kunchenguid/firstmate tells agents to edit a managed project's file "only to correct factually wrong information", because "every entry taxes every agent session of that project". no-mistakes built the same rule into its pipeline, then softened it to "review memory-file changes without blocking them"; it bound only the pipeline's own agents, contributors' agents wrote first, and the file regrew from 11,987 to 36,544 bytes. The cost of a write limit was not measured.

So give the rule two homes (**[Proposed]**): the opening lines of the instruction file, and the pull request template, which every author and outside agent reads at the moment of change.

```
Edit this file only to correct information that is factually wrong. Do not add rules,
status, notes, decisions or incident history. If a rule seems missing, say so in your
final report with the incident that shows it. A person decides.
```

```
Instruction files (<root file>, <directory files>, <skills>)
- [ ] Not touched.
- [ ] Touched. Removed or moved to make room: <...>. Why every session needs it: <...>.
      Why no linter, test or hook can enforce it instead: <...>.
```

With outside contributors, add a check that asks a named reviewer on any instruction-file change (**[Inferred]**, from no-mistakes). After any tool's init or install command, diff the instruction file (**[Inferred]**): a GSD command added 275 lines in one commit (the-anchor), and a memory tool overwrote bobmatnyc/claude-mpm's file six times.

### Step 4. Give each kind of content its own home

Splitting moves text; it does not remove it: no-mistakes' total agent memory is about 245 KB against about 100 KB at the August peak.

| Content | Home | Backing |
|---|---|---|
| Rules every session needs, with no trigger | The root file | **[Seen]** (quant-modeling) |
| A rule about one directory | A file in that directory | **[Seen]** (Smana/cloud-native-ref: "A rule belongs in the directory it governs"; graphty injects area rules only when a matching file is edited) |
| A situational procedure | A skill with a trigger line, or a "read X before Y" pointer | **[Seen]** (firstmate's "inline-stub pattern"); costs: more files to own, and triggers that miss (EmpiricaAI/empirica: a skill loaded 3 times against about 4,970 reports, from private telemetry) |
| A rule a check enforces | The check; delete the prose | **[Seen]** (rakazo, kenn-io/msgvault, legoESM, Nomi; rakazo's root unchanged for the five days observed); not for judgement or reply style (legoESM kept five "honour-system" rules). Cost: rakazo needed a new pull-request metadata job and two ratchets (checks that fail when a number rises) |
| Status, notes; owner rulings | Status source; decision record | **[Proposed]**; [playbook 02](02-cannot-tell-what-is-done.md), [06](06-decisions-do-not-stick.md) |

Keep a rule's reason in a linked issue, not inline (**[Seen]** in universal-till, whose file regrew anyway). Before each new rule, ask "can a check do this?" (**[Proposed]**; the pull request template above already asks).

### Step 5. One canonical file when several tools read instructions

**[Seen]**: TeFuirnever/Murmur's two files "had drifted in both directions" before it merged them; msgvault made `CLAUDE.md` import `AGENTS.md` (449 lines to 3). Run `diff AGENTS.md CLAUDE.md` to find where yours differ, reconcile by hand, then put one line in the second file:

```
@AGENTS.md
```

Do not trust a symlink untested: seLe4n's failed under `core.symlinks=false`, and it settled on a 10-line pointer. Unifying removes duplication once: msgvault's `AGENTS.md` then doubled (6,972 to 13,965 bytes) through about 15 one-rule pull requests, so steps 2 and 3 are still needed.

### Step 6. Test that scoped and on-demand rules load

**[Proposed]**, because a split once failed silently: all of Smana's rule files used Cursor's `globs:` key, which Claude Code ignores, so every rule loaded every session. Start a session in the directory a scoped file governs and ask the agent to list the rules it was given. Repeat in an unrelated directory and confirm they are absent. For a skill, ask a question its trigger should catch.

### Which way to go when

| Project shape | Go this way | Backing |
|---|---|---|
| Solo, one agent, new or small | Steps 1 and 2. Add directory files or skills when the root holds a block for one area. | **[Inferred]**. Small roots held for months: clax 401 to 521 lines (2026-02-07 to 09-02); sirix 53 lines under a rule to prefer pruning over appending. Limit: growth moved to on-demand files in sirix and PIsberg/llm-fw. |
| Many agents in parallel, frequent incidents | All steps. Incidents go to the tracker first. | **[Inferred]**: growth was fastest there (the chapter's inference). |
| A team, or outside contributors with agents | Byte test in required CI, a reviewer on instruction-file changes; for shared organisation text, [playbook 17](17-alone-or-in-a-team.md). | Byte test in required CI: **[Seen]** (jsse). Reviewer: **[Inferred]** (no-mistakes reviews memory-file changes without blocking). Shared text: **[Seen]** in the storytold organisation (local files fell from up to 248 lines to under 100), but none of 36 copies carried the current text. |

## 3. Repair what has already drifted

Order matters: freeze additions, classify, cut as a move, check the cut, install the limit, tidy copies.

### Step 1. Measure, then freeze additions

**[Proposed]**: run the section 1 checks and write the numbers down. Read yourself: the first screen, the dated sections and the rules in capitals. Leave rule-by-rule classification to the investigator. For the days the cut takes, tell contributors nobody adds to instruction files. **[Inferred]** from regrowth within an hour (Avonic), the same evening (quant-modeling) and the next day (no-mistakes).

### Step 2. Delegate the classification

**[Proposed]** brief; seen in part: the-anchor's audit of whether a block was obeyed. Give it to a separate agent that will not make the cuts.

```
Task: classify every rule in the always-loaded instruction files so a person can decide
what to cut. Read-only: edit, move or delete nothing; do not reword any rule.
Scope: <root instruction file>, files it imports, <directory instruction files>. To find
enforcement, read <CI config>, <linter config>, <test directory>, <hooks>.
For each block (a heading with its rules, or one rule) record:
1. Kind: every-session | one-directory | situational | enforced-by-check |
   history-log-status-or-decision | duplicate | unclear.
2. Why it exists: the commit, issue or pull request that added it (`git log -S"<phrase>"
   -- <file>`). If none, write "no reason found". Do not guess.
3. If enforced-by-check: the exact check, and whether CI runs it, or "not opened".
4. Bytes; if duplicate, the other file and line.
Output: a table, one row per block, with those fields and a suggested action (keep / move
to <place> / delete / ask owner). End with every "no reason found" and "unclear" row.
```

Read yourself every "no reason found" and "unclear" row, and open the check behind every "enforced-by-check" row. Verify a sample of five other rows before you accept the rest.

### Step 3. Cut as a move, in one change

**[Seen]**: cuts removed most where text could be named and moved as a block: a session log (air-action-sports), workstream narrative (seLe4n), incident history ("~90% was incident history", universal-till). On their own the cuts regrew (section 1). graphty's commit message listed where each block went; air-action-sports left a "Moved out of this file" index.

| Rotted artefact | Do this | Do not lose |
|---|---|---|
| Session log, narrative, incident history, owner rulings | **[Proposed]** Move verbatim to an archive not loaded at session start, headed "Moved out of `<file>` on `<date>` from `<commit>`. Not maintained." Leave a one-line pointer. Rulings go to the decision record ([playbook 06](06-decisions-do-not-stick.md)). | Open follow-ups: pull them out first ([playbook 03](03-deferred-things-vanish.md)). |
| Prose a check enforces | **[Seen]** Delete, after you open the check and see it run in CI (rakazo: root unchanged for the five days observed; one rule came back "since no check holds that"). | The failure message naming the rule. |
| Area rules, procedures | **[Seen]** Move to directory files or skills, then run the load test (section 2, step 6). | Rules that must hold without a trigger. |
| Blocks tools left | **[Inferred]** Remove if the tool is unused; if used, check whether it re-adds them. A 417-line tracker import stayed ten months in exponential-im/exponential. | Hand-written rules beside the block. |
| "No reason found", or cannot classify yet | **[Inferred]** Move to the archive; do not delete in this cut. Or **[Proposed]** stamp in place ("Unreviewed `<date>`; owner decides by `<event>`"), counted in the limit. | The text: forge-os-trial called archiving "a safety-critical edit, not housekeeping". |

Before cutting, grep scripts, CI config and docs for text copied from instruction files. **[Inferred]**, the reverse of an observed failure: seLe4n restored, the same day, two blocks that its scripts grep for.

### Step 4. Check the cut with a second reader

**[Seen]**: air-action-sports extracted all 65 removed headings and checked each against the new files; universal-till's independent review "found 7 dropped/weakened nuances", all restored. Use an agent that did not make the cut (**[Inferred]**, from the independent review). Check every line, since forge-os-trial's "nothing dropped" left 77 lines in no file. The brief below is **[Proposed]**.

```
Task: check that a cut of the instruction files lost nothing. Read-only: edit no file.
Inputs: revisions <old commit> and <new commit>; the file each tool reads: <root file>,
<second tool's file>.
1. For every line of every instruction file at <old commit>, not only headings, find where
   it lives at <new commit>: still always-loaded, moved to <path>, or not found. A
   condensed or reworded rule is "changed": quote both versions.
2. A rule only in a file a tool does not read is missing for that tool.
3. Search scripts, CI config, docs and tests at <new commit> for text copied from the old
   files (grep patterns, section names). List each that no longer matches.
Output: one row per rule (old location, new location or "not found", changed?, tool), then
counts of lines in no file, changed lines and broken references. Report only.
```

### Step 5. Land the limit and the add-rule with the cut

**[Inferred]**, the reverse of the regrowth above. graphty's byte test has held since 2026-10-31, the date of its cut (about 28 KB after, a 30 KB limit). Do section 2, steps 2 and 3 in the cut change or before it.

### Step 6. Reduce copies to one home

Run `diff`, decide each line found in only one file, then apply section 2, step 5 (**[Seen]**: Murmur, msgvault). Include other tools' files: OTGW cut `CLAUDE.md` twice, but its 945-line `AGENTS.md` and 1,490-line Copilot file never had a comparable cut.

### Step 7 (optional). Test the rest against use

**[Inferred]**: use it as an occasional audit, not a cure. It rests on one audit seen once, without a measured outcome (the-anchor's found its "obeyed 2/30" block and its verdict was to demote it to on-demand), and on packaged tuning that did not last ([playbook 16](16-packaged-methods-and-practice.md)): six of eight Backpass adopters with visible runs used it on a single occasion, and lowicz/oncall's file was back above its pre-run size within three days. Cost in one report: about USD 17 per file on 50 sessions. It needs local transcripts.

## 4. Keep it from coming back

- **Let a test own the limit.** **[Seen]** (weeks: beads since 2026-10-05, jsse 10-19, graphty 10-31). Change the limit only in its own reviewed change (**[Proposed]**). Without a test, limits slipped: storytold/craft-contrib dropped its limit ("Nothing checks the limit automatically") and its shared file went from 8,023 to 8,213 bytes over two merges.
- **Cover every layer and watch the total.** **[Inferred]**. In a verified case study "Total rule text did not shrink when the cap came in": it rose 3.5-fold by Day 18 (part before the cap) and regrew 27% after a hand cut on Day 20. No studied repository caps total skill text; choose a threshold for the total and write it down.
- **When an incident tempts a new rule, write a check first.** **[Seen]** (legoESM's pull request added "gates for the rules, not more emphasis"; rakazo). Record the incident in the tracker, not the file (**[Inferred]**: legoESM's file, a dated rule per failure, went from 240 to 1,016 lines in under four weeks). Limit: legoESM's file still went from 880 to 974 lines in that change, and 1,254 by 2026-11-08, while prose stayed for its five "honour-system" rules (rules about judgement). See [playbook 07](07-a-fix-keeps-coming-back.md).
- **Review on events, not dates.** **[Inferred]**: Nomi's registry gives each rule `review_on` and `delete_when`, yet its 2026-12-01 review date passed with no visible commit (a review may have happened privately). Choose events: the root passes a chosen share of its budget (graphty sat at 95%), a tool upgrade, a release, a new contributor. At each, rerun section 3, step 2. Keep each rule's reason and retirement condition outside the loaded file.
- **Retire what you stop feeding.** **[Proposed]**, prompted by OTGW's directive changelog, which has lagged since 2026-11-28: if you stop keeping a registry or changelog current, stamp it "not maintained since `<date>`" or archive it with a pointer that day.
- **Signals it is returning** (**[Proposed]**, from section 1):
    - the root is within a chosen margin of its limit, or the limit was raised more than once;
    - instruction-file edits ride inside feature pull requests (115 commits touched rakazo's `AGENTS.md`);
    - capitals, counts or dates appear in rules, or the two tool files differ again;
    - on-demand bytes rise while the root is flat;
    - a block marked mandatory is skipped in transcripts.

## Where this advice is weak

- **Do context files help at all?** Gloaguen et al. (verified) find no general gain in task success and over 20% more inference cost, and no clear link between length and success or cost (binned results, no significance test). Lulla et al. report lower runtime, from an abstract only. In repositories the one measurement is rakazo's ablation (scores with parts of the file removed), which its author reports in a pull request body: full file 85.0, pruned 84.7 at lower cost, almost none 82.5 at higher cost; the repository holds neither harness nor results. Advice to shrink rests on tool caps and cost, not measured quality.
- **Is cutting risky?** The lead of quarto-dev/q2 refused a trim with all checks green ("I seriously do not consider this to be low risk"). Some cuts lost rules; others cut about four fifths and held over the weeks observed (graphty, rakazo). No repository measured agent behaviour before and after. Section 3's checks catch lost text, not changed behaviour.
- **Budgets: helpful or distorting?** graphty's cap forced moves; storytold dropped its limit for squeezing text; jsse's cap shapes where code lives; OTGW's was met with longer lines.
- **Checks or prose?** Murmur's vision holds that gates "only increase, never decrease, unless there is a recorded replacement"; [playbook 13](13-cannot-read-everything.md) covers which checks repositories kept and cut.
- **Reasons and pointers.** One verified study finds files that record reasons are rewritten 33% less often (observational); pruning with reasons rebuilt from history raised constraint satisfaction 17.7% relative (11 files, one seed). Neither says where a reason should live. A ruling in the root grows the file; behind a pointer it is opened less. Neither cost is settled. For shared rules, copy or link: [playbook 17](17-alone-or-in-a-team.md).
- **Thin.** Enforced budgets are weeks old, so "held" means held over that window. Limits on who may add and per-rule review dates are each seen in very few repositories. A small root did not stop growth elsewhere (PIsberg/llm-fw's rule files grew from 2,037 to 6,206 words behind a 49 to 52 line root). Private instruction files cannot be measured. Shared organisation text is seen at scale in one organisation (storytold). No repository caps total skill text, and only one verified study measures skill growth.

## Related pages

- [06. Decisions I made do not stick](06-decisions-do-not-stick.md): rulings written into the file are a main cause of growth.
- [09. There is a new document for everything](09-a-new-file-for-everything.md): every cut that moves text creates on-demand files.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): unpruned files go stale, and copies drift.
- [17. Working alone or inside a team](17-alone-or-in-a-team.md): shared organisation text, and what private instructions cannot bind.
- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md): an incident rule is a prose answer; a check is the other.
- [16. Packaged methods and what repositories actually do](16-packaged-methods-and-practice.md): methods that grow the file, and blocks tools leave behind.
