# Playbook 09. There is a new document for everything

Evidence and cases: [guide chapter 09](../guide/09-a-new-file-for-everything.md). This page is the practical side: how to tell whether your documents have outgrown what anyone reads, how to set a project up so they do not, how to clear a pile without losing what matters in it, and how to stop it refilling. "Sprawl" means growth in the number or length of documents beyond what anyone reads. A "producer" is whatever makes agents write files: an instruction line, a template, a packaged method, a rule that asks for a record of every step. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- **Find the producer before you cut files.** Purges recurred within weeks in five repositories (among them bobmatnyc/claude-mpm) where what writes the files was unchanged. Two that kept volume down, jeffreyp/goread2 and Smana/cloud-native-ref, also changed what gets written, for about five months and one month. **[Seen]** ([purges and archives](../guide/09-a-new-file-for-everything.md#purges-and-archives-with-and-without-a-change-at-the-source))
- **Use a narrow new-file rule plus a check, not a broad ban.** Broad bans did not hold in two repositories; Dicklesworthstone/asupersync's narrower freeze held better, though nothing was deleted and markdown files still rose. The freeze is **[Seen]** in one repository; pairing it with a check is **[Inferred]** ([prose bans and checks](../guide/09-a-new-file-for-everything.md#prose-bans-on-new-files-and-checks-on-document-shape))
- **Retire working files by script at an event that happens anyway, after moving open items out.** Retirement by memory lapsed, and a skipped event skipped the script once. **[Seen]** ([routine event](../guide/09-a-new-file-for-everything.md#working-files-retired-at-a-routine-event))
- **Give each kind of content one home, but do not expect fewer files.** The chapter reports that a map reduces contradictions, not volume, and status still escaped the map in two repositories. **[Seen]** ([one named home](../guide/09-a-new-file-for-everything.md#one-named-home-per-kind-of-content-and-per-fact))
- **On a small project, do less.** A scratch folder outside the tree and a one-table map may be enough. **[Inferred]** (Aider-AI/aider and goread2 show almost none of the problem, but they are smaller or simpler)

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

Commands are under the table. Leave vendored and generated folders out of every count; they confound it (EmpiricaAI/empirica's 662 files added in 2025-11 include 600 under a vendored `node_modules`).

| Check | A "yes" means | Backing |
|---|---|---|
| Count tracked markdown now and added in the last 1, 3 and 6 months; compare markdown lines with source lines (commands 1 to 3). | Growth much faster than the product means a producer is running. Choose a threshold and write it down. | Check **[Proposed]**. Symptom **[Seen]**: claude-mpm added 3,431 markdown files and deleted 2,495; spec-kitty/spec-kitty holds 2.82 M lines of per-mission records beside 530 k lines of source. |
| List every file that answers "where do we stand". Do they agree? | Different answers: nobody can say which to open first ([playbook 02](02-cannot-tell-what-is-done.md)). | **[Proposed]**; symptom **[Seen]**: storytold/craft-anything keeps status in five places that disagree. |
| List files by size (command 4). Open the largest and find the part you would act on. | More than a minute means it is too long to be read. | **[Proposed]**; symptom **[Seen]**: in storytold/wordcraft's `docs/gaps.md` the ranked table sits at line 103. |
| Count markdown files with exactly one commit (command 5; renames are not followed, so it is an upper bound). | Many means records written once and never maintained. | **[Proposed]**; symptom **[Seen]**: 17 of 31 in smsharma/clax. |
| Read your instruction files, templates and packaged method for lines that make files. | Each one is a producer. | **[Proposed]**; symptom **[Seen]**: claude-mpm's routing line `{docs_path}/{topic}-{date}.md` (the reader infers it is the cause); GSD writes about 15 kinds of file per phase. |

To leave a vendored or generated folder out, add `':!<folder>'` after each `'*.md'` below.

```
git ls-files '*.md' | wc -l                                                         # 1: tracked now
git log --since=<date> --diff-filter=A --name-only --format= -- '*.md' | grep -c .  # 2: added since <date>
git ls-files -z '*.md' | xargs -0 cat | wc -l                                       # 3: markdown lines
git ls-files -z '*.md' | xargs -0 wc -c | sort -n | tail -n 20                      # 4: largest files
git ls-files '*.md' | while read -r f; do printf '%s %s\n' "$(git log --oneline -- "$f" | wc -l)" "$f"; done | grep -c '^1 '   # 5
```

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A purge as the only response (check: a folder you cleaned has refilled) | The producer still runs. **[Seen failing]**: claude-mpm's `docs/` held 733 files, then 21 on 2025-10-29, then 379 on 2025-12-07; gastownhall/gastown, tsz-org/tsz, hatter6822/seLe4n and FHFHockey-dev/fhfhockey.com recur on a cycle of weeks. | Change the producer (section 2, step 2), then purge once (section 3). **[Inferred]**, the reverse of the failure. |
| A broad ban ("never create documentation files unless asked"), or a check that names only some forms | Agents write at volume, or the sprawl takes an unnamed form. **[Seen failing]**: ruvnet/ruflo added 293 markdown files in 2026-10 with the ban in place; ZeromatterOSS/slug's allowlist admits all of `slug-v2-subplans/**`, which grew from about 20 files to 824. | A narrow rule plus a check over the whole tree (section 2, steps 2 and 5). **[Inferred]** from asupersync's freeze and from Project-NEXUS's check, which covers `docs/` only, so imported sub-trees keep dated handoffs in public. |
| "Delete working files when done", kept by memory | Nothing runs it. **[Seen failing]**: in singlepagestartup/singlepagestartup, 58 of 61 issue-numbered handoff files belong to closed issues. | A script tied to the event (section 2, step 3). **[Inferred]** |
| A hand-kept index of every document | Files arrive in bursts, or nothing runs a generator. **[Seen failing]**: TeFuirnever/Murmur's research index stopped on 2026-07-25 listing 11 files, and the folder reached 50; tsz's inventory misses 808 of 6,470 files and its checker is in no workflow. | A generated index with a check that runs, or none (disputed; see the weak section). **[Inferred]** from those two failures; a check on an index has its own cost (aqm857886159/Nomi, section 2, step 5). |
| A living file appended every session | The current part is buried. **[Seen failing]**: craft-anything's ROADMAP went from 708 to 4,653 lines in five weeks; its rule to move finished lines out at each release was not followed at any of five releases. | A size rule something enforces: PIsberg/llm-fw holds its CHANGELOG under a ceiling by test. Or a split on a trigger: voonhous/crforge split a 2,831-line page into three, though its assumptions ledger is still 1,730 lines. **[Seen]**, one repository each; the chapter gives no window. |

### Which situation are you in?

- **Nothing built up yet.** Section 2. Set the rules before the producers run.
- **A pile, or one of the structures above.** Section 3, then section 2's choices for the replacement.
- **It was fine and has started to refill.** Section 3 (one pass), then section 4.
- **It is fine now.** Section 4.

## 2. Set it up from nothing

### Step 1. Name the kinds of content and give each one home

**[Seen]** in four repositories: kenn-io/msgvault gives every fact an owning page ("Update that section instead of appending a running implementation diary"); seLe4n, kunchenguid/no-mistakes and uzh-bf/klicker-uzh keep similar maps ([one named home](../guide/09-a-new-file-for-everything.md#one-named-home-per-kind-of-content-and-per-fact)). It held best for durable reference and user documentation (the chapter's inference), and it did not cut volume: no-mistakes' docs grew from 102,683 to 896,031 bytes under its map (**[Seen failing]** as volume control). Status kept escaping the map in wdcossey/Avonic and storytold/craft-anything, both of which have one. The chapter gives no window. Cost: writing and keeping the map. The template is **[Proposed]**; put it in the instruction file the agent loads at session start.

```
## Where things live
kind                    home                        rule
user docs               <path>                      edit the owning section; never append a diary
rules for agents        <instruction file(s)>       one owner per rule; do not copy it elsewhere
decisions               <decision log or tracker>   one record each; link to it, do not restate it
status                  <single source>             other pages link to it; they do not repeat it
work items, follow-ups  <tracker>                   never a markdown handoff file
working notes           <scratch location>          deleted when <event>
anything else           ask first                   do not create a new kind of file or folder
```

### Step 2. Find the producers and write the new-file rule

**[Proposed]**: list every producer in your project (section 1, last check). For each, write who reads what it writes and when it is deleted. If nobody reads it, stop it or send its output to the scratch location. The chapter found three kinds: a method that writes a folder per feature, issue or phase (AntaresAndBharani/crosstrainingapp's `specs/` reached 20,218 lines against 70,804 of app code; see [playbook 16](16-packaged-methods-and-practice.md)); unasked reports; evidence rules that demand a record of every step.

**[Seen]** (one repository, partial; [prose bans](../guide/09-a-new-file-for-everything.md#prose-bans-on-new-files-and-checks-on-document-shape)): asupersync's freeze allows a new process artefact only if the item "names the feature they gate, their consumer, the observed defect class, and their deletion condition". No artefact JSON was added after Sep 4, but nothing was deleted and markdown still rose from 1,128 to 1,165 files between Oct 1 and Dec 9. The template adapts that form and is **[Proposed]**. Put it in the session-start instruction file, the task or pull request template (fields "Files added", "Delete when"), and as two lines in each documentation folder's instruction file.

```
## New files
Do not create a document, report, summary or folder unless the task asks for it.
If the work needs a working file, put it in <scratch location>. In its first lines
state what it is for, who reads it, and the condition on which it is deleted.
Report your own work in the pull request description, not in a file.
A follow-up or open question goes to <tracker>, never into a file.
If you do not know where something belongs, ask. Do not create a new location.
```

**[Inferred]**: when you ban a form, say where its content goes. After a ban on status reports in one instruction file, root markdown files in ghuntley/cursed went from 156 to 262 to 613 in a month (the chapter infers this from timing). Point any "when there is no ticket" write path at the scratch location, not at a dated file in `docs/`.

### Step 3. Give working files a place and a retirement event

**[Seen]** places ([working notes kept out of the shared tree](../guide/09-a-new-file-for-everything.md#working-notes-kept-out-of-the-shared-tree)): a gitignored folder (claude-mpm gitignored agent research output; of 139 files ever added to `docs/research`, one remains); an orphan branch (no-mistakes moved 125 committed evidence files there); another repository (cloud-native-ref moved 59 AI spec, plan and runbook files out; additions fell from 152 a month to 2, over one month of data). Cost: private scratch is "unbounded and invisible to a fresh clone" (the reader of jasperfordesq-ai/Project-NEXUS). Two repositories moved back the other way (see the table below). Retirement at an event is **[Seen]** in three repositories ([routine event](../guide/09-a-new-file-for-everything.md#working-files-retired-at-a-routine-event); the chapter gives no window): msgvault deletes changelog fragments at release with `make changelog-release`; zudolab/zudo-doc deletes a topic sub-folder when the delegated work merges; universaltill/universal-till's per-card notes went with the commit that finished the card. It lapsed where it relied on memory, and the script slipped once: msgvault tagged v0.27.0 with 154 fragments waiting. The shape below is **[Proposed]**.

```
<scratch location>/README
Temporary. One sub-folder per piece of work: <scratch location>/<work id>/.
Delete the sub-folder when <the work merges / the item closes>.
Before deleting: every open follow-up is a tracker item and every ruling is in <decision home>.
```

**[Proposed]**: run the deletion from the event itself (merge hook or release command). Add to the pull request template: "Scratch removed, follow-ups moved: `<tracker ids>`". **[Inferred]** from msgvault's slip: make the merge or release step fail if a finished item's folder is still there.

### Step 4. Send work items to the tracker, not to markdown

**[Seen]**, one repository: HadrienT/quant-modeling's instruction file says never a markdown handoff file between sessions, and its history holds none ([work items in a tracker](../guide/09-a-new-file-for-everything.md#work-items-in-a-tracker-not-in-markdown)). The volume moved: one issue holds about 70 items, and status sits in five places that disagree. storytold/photocraft's new markdown files fell to 2 a month, with 182 epic issues now. Someone has to groom the tracker ([playbook 03](03-deferred-things-vanish.md)). Design and research are not work items (the chapter's inference). **[Proposed]** wording, adapted from quant-modeling's line: add one line to the session-start instruction file, "A task that outlives the session is a tracker item, never a file", and name the tracker.

### Step 5. Add a check for the shapes you banned

**[Seen]** in three repositories, all in use at HEAD ([checks](../guide/09-a-new-file-for-everything.md#prose-bans-on-new-files-and-checks-on-document-shape); the chapter gives no window): Project-NEXUS's `check-docs-hygiene.mjs` blocks directories such as `plans` and `handoffs`, unindexed pages and root markdown outside an allow-list; Hexalith/Hexalith.EventStore rejects evidence folders and files over 1 MiB; klicker-uzh fails if its removed index files reappear. Each holds exactly what it names, and sprawl in a form a check did not name got through (slug's allowlist; NEXUS's check covers `docs/` only). Gates have a cost: aqm857886159/Nomi turned three documentation gates into warnings after an audit found they caused 63 of 226 failed runs. The spec below is **[Proposed]**. Start short and add a name only when you see the form appear. Put it where it runs on every pull request (the continuous-integration job, or a pre-commit hook), and keep its allow-list in one file.

```
Run on every pull request, over the whole tree, not only <documentation folder>:
- a new tracked file under <documentation folders> matches an allowed name pattern
- no new top-level markdown outside <allow-list>
- no directory named <plans / handoffs / reports> outside <scratch location>
- no tracked file in <documentation folders> over <size limit; choose one and write it down>
Allow-list entries are exact paths or narrow patterns. A pattern that admits a whole
folder needs a one-line reason beside it.
```

### Which way to go when

| Your situation | Start with | Backing |
|---|---|---|
| Small or simple, solo, one agent at a time | Step 1 and a scratch folder out of the tree. No index, no check yet. | **[Inferred]** from low volume seen with the model's notes kept out of the tree (Aider: no markdown added in 2026; goread2: 22 files, 6 new since 2026-07). The chapter says practice and project shape cannot be separated here. |
| Large and long-lived, several agents in parallel | Steps 1 to 4, then 5. Scripted retirement is the step the chapter shows lapsing when left to memory. | **[Inferred]**: assembled from practices seen in separate repositories. |
| Several contributors or outside agents | Keep shared state tracked or in the tracker. Put the new-file rule in the contributor guide. | **[Inferred]**, the reverse of two seen failures: storytold/vectorcraft's local `plan/STATUS.md` was demoted twice; Escherbridge/fractalengine untracked its QA register five days after tracking it. |
| Your rules require a record of every step | Keep the record out of the reading path, off-tree with a manifest. | **[Seen]** once, with limits: fhfhockey moved 12,601 historical files to an off-repository archive with a manifest and a dry-run restore script; `tasks/` regrew past its old size within a month (the chapter lists fhfhockey among purges that recurred with the producer unchanged), and one audit report was archived by mistake and restored. |
| Many areas, each needing rules and status | A rule file per area; status from a test or a per-area issue, not typed by hand. | **[Inferred]**: PIsberg/llm-fw's per-area rule files stayed in use; hand-typed per-area status faded (photocraft's `docs/ui-parity.md`: 163 commits in October, 0 in December), though that side rests on one owner (photocraft and wordcraft). |

## 3. Repair what has already drifted

### Step 1. Stop the producers

**[Inferred]**, the reverse of an observed failure: claude-mpm's routing line was left alone and `docs/` regrew, while gitignoring its research output stuck. Do section 2, steps 2 and 3 before you delete anything, or your cleanup is the first of a series.

### Step 2. Take an inventory (delegate it)

**[Proposed]**. Read yourself first: your instruction files, your templates and the folder counts from section 1. Leave to the investigator: classifying every file, finding what refers to it and tracing what created it. On a large project give each large folder its own investigator. Hand over this brief.

```
Task: inventory the documents under <folders>. Read-only: do not delete, move, edit or
stamp any file, and do not create tracker items.
Read: every tracked file under <folders>; the instruction files and templates at <paths>;
git history; <code, scripts, published pages> for references.
Give each file one class: current reference / record (true on its date) / working note /
copy of another file / generated or vendored / unclear. Decide from the content, not the
file name or heading.
Also give per file: last change; commit count; what refers to it (file, commit message,
published page, nothing); open follow-ups or rulings that exist nowhere else (quote the
line with path and line number); what created it (instruction line, template, method,
hook, unknown).
Output: one table row per file, sorted by folder; counts per class; the producers found,
each with its causing line; each "unclear" file with the question that would settle it.
Do not guess; write "unclear".
```

Then read the counts, the producers, every row that holds open items, every "unclear", and ten rows from the classes you plan to delete.

### Step 3. Move out what must not be lost

**[Seen]**, each in one repository and none with a recorded outcome: zudo-doc moved a scratch folder into `docs/findings/` before deleting it; seLe4n's rules archive a plan only "once any obligation it still holds is a row in docs/REGISTERED_DEBT.md"; rvdbreemen/OTGW-firmware tags an archive before deletes and leaves stubs at paths that published notes cite (the chapter lists its cleanup epic among recent practices with no outcome yet). Without this, things were lost: a user of the Superpowers method reported "Finish deletes the only record of deferred findings". From the inventory's open-items rows, move every follow-up to the tracker ([playbook 03](03-deferred-things-vanish.md)) and every ruling to your decision home, and keep or stub any path cited from code, commit messages or published pages. This is the part to read yourself (**[Proposed]**): check each item against the tracker before its file is touched.

### Step 4. Dispose by class

| Class | Do | Backing |
|---|---|---|
| Current reference, generated or vendored | Keep reference, with an owner and one home per fact ([playbook 08](08-documents-drift-from-code.md)). Take generated and vendored files out of your counts and your agents' search. | **[Proposed]** |
| Record, still cited | Stamp the top ("record, true on `<date>`") and leave it where links point. The count does not fall, banners need upkeep, and open items inside are stranded. Do not mark a folder as history while live material sits in it. | **[Seen]**: graphty-org/graphty-monorepo banners on 56 design files "so no link breaks"; some Project-NEXUS pages now carry two "Last reviewed" lines. **[Seen failing]**: Dicklesworthstone/mcp_agent_mail_rust declares `docs/planning/` historical, yet a running log lives there. |
| Working note, finished | Delete, once step 3 is done. | **[Seen]**: universal-till's per-card notes. |
| Record nobody cites, might be wanted | Archive off-tree with a manifest and a restore script, or tag before deleting. | **[Seen]** once each: fhfhockey's archive (`tasks/` regrew within a month; one audit report was archived by mistake and restored); OTGW's tag (no outcome yet). **[Seen failing]**: claude-mpm deleted `docs/_archive/` as "redundant with git history"; it came back with 195 files. |
| Copy of another text | Replace with a reference to one copy, pinned to a commit if it lives elsewhere. | **[Seen]**: lraulin/planner replaced copies that were 54% of all spec markdown, in 33 specs. Costs one more hop (storytold's RFC-0072 copies instead; its premise that agents do not open links is not measured). Instruction text: [playbook 10](10-instructions-keep-growing.md). |
| Unclear | Ask the owner. If nobody can say, stamp "unverified, `<date>`" and do not delete in this pass. | **[Proposed]** |

**[Inferred]** from three failures: make each deletion commit small and reviewable (one class or folder, with the paths and reason in the message), tag first, and say why when you revert. Seen: gastown's sweeps were, in its reader's words, "a large diff that nobody can review line by line"; youngbryan97/aura condensed 162 files and reverted 29 minutes later with no stated reason; one claude-mpm archive deletion was backed up only to a temporary folder.

### Step 5. Re-measure

**[Proposed]**: re-run the section 1 checks and write the numbers down. Look again in a few weeks; regrowth in the sample took weeks.

## 4. Keep it from coming back

- **Retire working files at the event, by script (section 2, step 3).** **[Seen]**; a skipped event skipped the retirement.
- **Look at the section 1 counts every few weeks.** **[Proposed]** cadence. Reason: claude-mpm went from 21 to 379 files in under six weeks; seLe4n's September cut was undone within a month.
- **Bound living files with a size rule that something enforces.** **[Seen]**, one repository (llm-fw's CHANGELOG test, now at 96% of its ceiling). A rule with no enforcement did not hold: craft-anything missed all five releases.
- **Retire a practice's files the day you stop feeding them.** **[Inferred]** from the idea that practices stop and their files keep asserting old state ([underlying ideas, I11](../guide/01-underlying-ideas.md)); peterjpitcher/the-anchor-management-tools has used eight homes for specs and plans.
- **Fix or remove a check, index or map you cannot keep up.** **[Inferred]** from failures: Nomi's gates became warnings, Murmur's index stopped, tsz's coverage checker runs in no workflow.
- **Do not trust a hand-kept "now" list.** **[Seen failing]**: erpvarsha-star/forge-os-trial's `PENDING.md` reached 2,938 lines before a cut to 69 on 2026-12-09. No studied list stayed short and current for months (wordcraft's short "Current focus" is too recent to judge). If you keep one, have a command or an orchestrator write it rather than an agent's memory: the tasks-axi reader found its list "accurate when an orchestrator writes it" and that it "drifts or rots when it depends on an agent remembering". **[Inferred]** from that reader's verdict.

Signals it is returning (**[Inferred]**, each the reverse of a seen symptom): a cleaned folder refilling; dated file names outside scratch; new top-level files; agents re-adding a condensed document within days (gastown: five within eight days); finished items' folders outliving their merge; commits that exist only to pass a documentation gate; the same status in several places.

## Where this advice is weak

- **"Sprawl is conserved unless its source changes"** is the chapter's inference, not a measurement. The two repositories that held did so for about five months (goread2, which has 22 markdown files) and one month (cloud-native-ref).
- **Public or private working files.** wordcraft dropped a private plan because instructions "must be readable by everyone"; NEXUS and saurabhav88/EnviousWispr went private; adopters of the research-plan-implement method commit the `thoughts/` folder it meant to keep out. The chapter says the evidence settles neither side.
- **Delete or keep.** claude-mpm and pmatos/jsse delete and rely on git history; youngbryan97/aura and graphty keep and mark. Deletion has lost information; keeping has produced unreadable volume (climate-federation/legoESM: "Nobody can read this").
- **Index or no index.** llm-fw, jlevy/squares and NEXUS enforce indexes; klicker-uzh forbids them, and an ADR index was created again six days after removal. Nomi turned its docs-index check into a warning after it caused failed runs.
- **Many short files or a few long ones.** Both cause trouble; no one tests which matters more. This page does not recommend fragments (one small file per item): where they exist they pile up with no joiner (williamblair333/Uncle-J-s-Refinery has 21 uncompiled; see [playbook 12](12-work-badly-sized-or-handed-out.md)), and no storytold repository adopted storytold/craft-contrib's fragment RFCs as written (none of 58 clones has the paths).
- **Per area or per kind.** No repository divides one project both ways. The per-area layouts closest to holding rules, status, current work and deferrals together are issues, months old at most, with gaps already (no roll-up in photocraft; a stale "Ready to merge" in msgvault). Which axis to follow is thin ([playbook 11](11-which-part-does-this-belong-to.md)).
- **Thin evidence.** No repository shows a declared single place for status that stayed single for months. Agents reading the wrong file is asserted far more often than shown: about six incidents, each seen once.
- **No verified study measures sprawl.** Time cost was measured once, in one single-developer study (maintenance overhead of about 1 to 2 hours a week). Most steps here are **[Proposed]** assembly of practices that are weeks to a few months old.

## Related pages

- [03. Things I put off disappear](03-deferred-things-vanish.md): deletion can destroy the only record of deferred work.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): stale copies, records versus current documents.
- [10. The instruction file keeps growing](10-instructions-keep-growing.md): where this page's rules live.
- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): disagreeing status places.
- [12. Work is badly sized or handed out](12-work-badly-sized-or-handed-out.md): handoff files and fragments under parallel work.
- [15. Tried and dropped](15-tried-and-dropped.md): archives created and deleted.
- [16. Packaged methods and practice](16-packaged-methods-and-practice.md): methods as file generators.
- [04. Losing the thread](04-losing-the-thread.md): volume past what the owner can read.
- [11. Which part does this belong to](11-which-part-does-this-belong-to.md) and [14. From wishes to checklists](14-from-wishes-to-checklists.md): per-area pages and checklists.
