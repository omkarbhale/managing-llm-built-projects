# Playbook 08. The documents say things the code no longer does

Evidence and cases: [guide chapter 08](../guide/08-documents-drift-from-code.md). This page is the practical side: how to tell whether your READMEs, architecture pages, contributor guides and instruction files have drifted from the code, how to set documents up to stay true, how to repair the ones that have not, and how to keep them honest. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Keep volatile facts (counts, versions, step lists, and, though repositories split on it, line numbers) out of hand-written prose. Name the file, command or symbol that owns the fact. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#keep-volatile-facts-out-of-prose-and-keep-descriptions-in-the-code), three owners; kept, with lapses)
- Where a fact must appear in a document, generate it, and run the generator or its freshness check where it cannot be skipped: a blocking check or a fixed release step. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#generate-the-document-from-the-code-and-check-that-it-is-fresh)). What a working check covered stayed right; the text beside it drifted. Pins on named claims have a mixed record (section 2, step 4).
- Say which source wins (usually the code) and tell agents to check the live system. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#declare-which-source-wins-and-verify-live), three owners)
- State only what exists and works; mark plans and unenforced rules as such. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#label-aspirations-apart-from-facts), three owners)
- Audit once to repair, then turn the audit's mechanical checks into a standing check. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#periodic-audits-and-truth-passes), once: jeffreyp/goread2; the chapter does not report how long that check held). An audit alone goes stale (a roadmap judged accurate was stale within weeks), and a same-change rule alone misses other mentions of the same fact. **[Inferred]** from those two failures

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

Every one of the 76 repositories studied had a document that said something the code no longer did, usually found by checking a handful of claims ([how to recognise it](../guide/08-documents-drift-from-code.md#how-to-recognise-it)). Expect to find some.

| Check | A "yes" means | Backing |
|---|---|---|
| Read the session-start instruction file and root README. Verify a handful of claims of each kind: counts, versions, paths, "enforced", roadmap lines. | A fresh session can act wrongly on a false claim. | Sampling **[Proposed]**; failure **[Seen]**: "11 test files, 45+ tests" against 112 files and 836 tests (2389-research/orrery). |
| Pick one fact (a version, a default, a count). Search every document for it, including subdirectory READMEs and translations. | Different values mean copies nobody owns. | **[Proposed]**; symptom **[Seen]**: a Node upgrade updated AGENTS.md and one README, not the root README (FHFHockey-dev/fhfhockey.com). |
| Extract every path and "see section X" pointer. Open each target. | A dead pointer means a rename, split or trim left it behind. | **[Proposed]**; symptom **[Seen]**: three files in rue-language/rue sent readers to a CLAUDE.md section it no longer holds. |
| Find each sentence that says something is enforced. Find the check behind it. | No check means readers who believe it stop checking. | **[Proposed]**; symptom **[Seen]**: "THE BUILD WILL FAIL if you introduce ANY hardcoded color" beside 21 `rgb(` or `rgba(` lines (exponential-im/exponential). |
| List every check that reads a document. List the files each skips. | Instruction files on the skipped list mean drift moves there. | **[Proposed]**; symptom **[Seen]**: a hygiene script excluding AGENTS.md and CLAUDE.md (jasperfordesq-ai/Project-NEXUS). |
| Has each "planned" roadmap line shipped? Does each plan, audit or decision record carry a date and banner? | Shipped items still listed, or undated records among current pages, read as current. | **[Proposed]**; symptom **[Seen]**: three of five "planned" README items shipped within a month of an audit that judged the roadmap accurate (TeFuirnever/Murmur). |

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| Counts, versions or line numbers typed into prose | A figure changes when anything is added. **[Seen failing]**: lraulin/planner's skill says its roadmap "is ~86 KB"; it is 117,382 bytes. | Name the owner of the fact or give a recount command (section 2, steps 2 and 3). |
| A generator or doc check that nothing runs, or that skips instruction files | No blocking check or release step calls it. **[Seen failing]**: planner's `--check` is not wired into hooks or CI; tsz-org/tsz's generated file inventory misses 808 of 6,470 tracked files. | Wire it to a blocking check or release step; cover the instruction files (steps 3 and 5). |
| A same-change rule as the only protection | It fixes the document about the change's subject, not other mentions. **[Seen failing]**: a default changed from 15 to 60 minutes and the README sentence from the first commit stayed (storytold/craft-repo-status-app). | Use it as a prompt to search for other mentions; cut the copies (steps 2 and 6). |
| A gate on every documentation claim, or a check that only reports | The gate costs more than it protects, or nobody must act on a report. **[Seen failing]**: aqm857886159/Nomi demoted its gates after an audit found them behind 63 of 226 red CI runs (28%); elie222/rakazo's blocking feature map became a report and was stale within days. | Pin a short, named list (step 4); decide in writing whether each check blocks or reports. |
| "Last reviewed" stamps, or old records unmarked among current pages | Nothing reads the stamp, or a reader cannot tell record from current page. **[Seen failing]**: 66 of Smana/cloud-native-ref's 108 stamped pages are still dated 2026-08; 15 plans say verification items "remain open" on finished migrations (storytold organisation). | Banner or date every record; stamp only when tied to a commit that something reads (step 1). |

### Which situation are you in?

- **Nothing yet.** Section 2.
- **Something exists and is the wrong thing** (rows above). Section 3, then section 2's choices for the replacement.
- **It worked and has drifted, or works and must stay that way.** Section 3 if you found false claims, then section 4.

## 2. Set it up from nothing

### Step 1. Give every document a kind

A **current document** describes the present and needs an owner or a check. A **record** (plan, spec, audit, handoff, decision record) was true on its date. Put this banner on every record:

```
> Record, not current. Written <date> at <commit>. It was true then.
> For the present state see <current document or command>.
```

The practice is **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#separate-dated-records-from-current-documents-and-stamp-freshness)): graphty-org/graphty-monorepo put historical-record banners on 56 design files instead of moving them, "so no link breaks". Banners were kept where used, but banners and stamps accrete (storytold/wordcraft's ROADMAP carries six "Last reviewed" lines). The banner wording above is **[Proposed]**. Also keep a one-line-per-document index in the docs folder: path, kind, owner, and the command or test that keeps it true (or "none"). **[Proposed]**

### Step 2. Write the rules where agents read them

Put this in the file loaded at session start, as one short section ([playbook 10](10-instructions-keep-growing.md) on size). **[Proposed]** wording; each rule was seen alone: facts out of prose (planner, peterjpitcher/the-anchor-management-tools, gematik/zero-lab); live verification (bulletbiter99/air-action-sports, erpvarsha-star/forge-os-trial); aspirations apart from facts (wdcossey/Avonic, jlevy/squares), where the limit is that a label covers only the file it is in. The combined block is this page's own assembly.

```
## Writing about the code
- Do not type counts, versions, line numbers or step lists into prose. Name the file,
  command or symbol that owns the fact, or give the command that recounts it. A measured
  result carries its date and the command that produced it.
- State only what exists and works. Put plans and rules that nothing enforces under
  "Not enforced" or in <roadmap file>. Never write "CI checks this" without naming the check.
- If a document and the code disagree, the code wins. Before acting on a document, check
  the live system or run the command it names.
- After a rename, a split or a trim, search all documents for the old name.
```

Line numbers are the contested item (end of this page); if you keep checked `file:line` citations, drop that phrase. Point any precedence rule at the side that has a check or a generator (**[Inferred]**, the reverse of spec-kitty/spec-kitty, whose AGENTS.md sends agents to a charter that is stale on branch protection). In a per-directory instruction file, add one line pointing at the root section, not a second copy (**[Inferred]**, from copies that drifted, step 6).

Add a prompt to the pull request template. **[Proposed]**, a narrowed form of the same-change rule that PIsberg/llm-fw and uzh-bf/klicker-uzh use. That rule was cut back where it cost most: kunchenguid/no-mistakes trimmed its wording after doc commits in 90 of 121 audited pull requests, and storytold/wordcraft dropped its status-line rule. So ask for a search, not an edit in every change.

```
## Documents
- Search run for each fact this change alters: <command and result>
- Documents that mention it and were not updated, with the reason: <paths or "none">
```

### Step 3. Generate what has a source

Where a document restates what the code can produce (a command list, a file inventory, a configuration reference), generate it, commit the output, and fail when the committed copy differs from a fresh run.

```
<generator command>
git diff --exit-code -- <generated paths>   # non-zero when the committed copy is stale
```

**[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#generate-the-document-from-the-code-and-check-that-it-is-fresh)): Aider-AI/aider has generated parts of 17 documents since 2024-06-05. Its `--check` mode is not in CI; the output stays right because regeneration is a step of every release, and when one pull request skipped that step a website copy of the changelog missed a bullet (one repository). Where nothing ran the check, output drifted (planner's `--check`, tsz's file inventory), so put the command in a blocking check or the release checklist. Costs: generators to maintain, and a red main branch when someone forgets (a stale index failed storytold/craft-libs's gate "for every pull request"). Limit: only the generated block is covered; reasons and intent have nothing to generate from. The two-line check above is **[Proposed]**.

### Step 4. Pin a short list of claims you cannot generate

A **pin** is a test that reads a document and the code and fails when they disagree. This shape is **[Proposed]**:

```
# doc-claims: one entry per fact worth pinning
- id: <short name>
  source: <file and key, or command, that yields the value>
  documents: [<path>, <path>]
  expect: the value from source appears in each document
- guard: fail if any path under `documents` no longer exists
```

The idea is **[Seen]** with a mixed record ([chapter](../guide/08-documents-drift-from-code.md#pin-chosen-claims-to-the-code-with-tests)): Smana's `.doc-claims.yaml` began with 4 claims on 2026-08-23, after four defects of the same shape, peaked at 38 and has 35 at HEAD. spec-kitty's guards fail when a covered file vanishes, "otherwise the guard drains itself by attrition". Start from defects you have had (Smana's start). The other side: hatter6822/seLe4n added documentation checks on 2026-02-17, removed them on 2026-02-28, re-added them and removed them again on 2026-10-05; kunchenguid/firstmate deleted its tests pinning instruction text after two weeks; Nomi demoted its blocking gates to advisory (section 4 and the end of this page). Cost: test code and fix commits ("dozens of 'docs: fix stale counts' commits" in Dicklesworthstone/mcp_agent_mail_rust). Limit: a pin protects only what it names, and a pin on wording held a reversed decision in place in Runfusion/Fusion. Pin facts, not phrasing (**[Inferred]**, from that case and MrLesk/Backlog.md's "do not freeze incidental wording"). Run pins and checks in the pull request or a pre-commit hook, so a claim is checked when written. **[Inferred]**: a study of 3,602 context files estimated that about 56% of real path errors were wrong from the start.

### Step 5. Check references

Check that every link, path, anchor and index entry exists, including in the instruction files. This catches broken pointers, not wrong statements. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#check-references-mechanically); three owners, mostly kept): jeffreyp/goread2 has checked links and anchors in CI since 2026-07-09; rue's script keeps path-like references under `docs/` pointing at real files; kenn-io/msgvault checks README and installer command examples against the latest release's `--help`. Limits: rue's check covers `docs/` only, and bare-text references are invisible (storytold/craft-contrib's RFCs cite deleted RFCs by name). Write references as links, and after a trim run `grep -rn "<old heading>" <documents>`. **[Proposed]**

### Step 6. Reduce copies to one source

Where the same text sits in two places (two instruction files, a root and a `docs/` mirror), keep one source and make the other a pointer or generated copy, or fail a test when they differ. **[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#reduce-copies-to-one-source); three owners; cost low for pointers): hatter6822/seLe4n made AGENTS.md a static pointer after trying a mirror, a mirror gate, a symlink and a generated copy; rvdbreemen/OTGW-firmware keeps one shared block in three instruction files and fails a test if they differ; Murmur merged two files that "had drifted in both directions" (diff both first, so rules held by one file survive; **[Inferred]**). A hash that detects only edits fails: storytold's accepts any past version, and 0 of 36 copies match the current standard (**[Seen failing]**; [playbook 17](17-alone-or-in-a-team.md)). Pin the key figures of translations, which cannot be collapsed (**[Inferred]**, from storytold/craft-anything, where a generated page says 313 tools and three translations say 314).

### Which way to go when

| Your situation | Start with | Backing |
|---|---|---|
| Solo, young project, one agent landing at a time | Steps 1 (banners only), 2 and 5. No generator or pin list yet. | **[Inferred]**: the chapter records little or no cost for these (banners accrete); generators and pins carry upkeep. |
| Large, long-lived, several agents landing in parallel | Generate what has a source (in the release step if one exists), pin a short list, check references. Use the pull request prompt, not a rule to edit shared status lines. | **[Seen]** in parts (Aider, Smana; wordcraft's dropped rule made every pull request edit the same status lines). The combination is **[Inferred]**. |
| Team with CI | A check on a short, named list that blocks the merge. Write down who may demote it (**[Proposed]**). | **[Inferred]** from Smana and spec-kitty (named lists; the chapter does not say they block). Demoted checks: **[Seen failing]** (Nomi, rakazo). |
| Hundreds of documents already stale | Section 3 before any blocking gate. | **[Inferred]** from Nomi: its repair pull request has sat open since 2026-11-04 with 429 files of pending stamps and index rows. |

## 3. Repair what has already drifted

### Step 1. Read the session-start files yourself

Read the instruction files your agents load at session start and the root README, line by line. **[Inferred]** that these go first: they are read every session, and an audit at bulletbiter99/air-action-sports found most of what was wrong "was not wrong numbers but instructions that would make a fresh session act wrongly". Take enforcement claims first: with no check behind it, rewrite the claim as an aspiration or add the check. **[Proposed]**

### Step 2. Delegate the audit of everything else

**[Seen]** ([chapter](../guide/08-documents-drift-from-code.md#periodic-audits-and-truth-passes); episodic everywhere): zudolab/zudo-doc's audit used eight parallel readers and produced 27 verified findings, 6 of high severity; graphty's one-day review sweep filed 450 issues, 417 closed by HEAD. Cost: large single changes and many issues to triage. Hand the work to an agent that did not write the documents.

```
Task: audit the documents listed below against the code. Read-only: do not edit any
document, test or code.
Scope: <documents, instruction files first>. Code: <integration branch> at <commit>.
Extract every checkable claim: counts, versions, paths and section pointers, sentences saying
something is enforced, roadmap and status lines, named commands. Skip reasons and intent.
Verify each against the code or by running the command yourself. A document is not evidence.
Record: id | document:line | claim | true / false / cannot check | evidence (file:line, or
command and output) | date checked.
For each false claim, list every other place stating the same fact and say whether it was
ever true (check the line's history).
Output: the table; counts per document and kind; the claims you could not check.
```

**[Proposed]** brief. Read the false claims yourself, instruction files first. Leave extraction, verification and the search for copies to the investigator. Cautions:

- **[Seen failing]** A clean result is not proof. One single-author study found a model audit caught 49.6% of known drift, and planted semantic and temporal errors only 33% of the time (one repository). Spot-check some verdicts.
- **[Seen failing]** Passes add errors. forge-os-trial's 2026-12-06 pass listed a bug as "correctly still open" after its fix had landed on 2026-11-21. Require the command and date for every verdict.

### Step 3. Fix at the source, and for every mention

Fix or remove each false claim, then every other mention the audit listed. **[Inferred]** from the main mechanism (a change updates the document about its own subject and not the others). Where a claim is volatile, remove it rather than correct it, and put the owner of the fact or a recount command in its place (**[Seen]**, the-anchor). After any trim, search for the old section names: one trim that promised "No rule removed" left a sentence ending "In the same change:" with nothing after it (**[Seen failing]**, the-anchor).

### Step 4. Deal with the rotted files

| Artefact | Do | Do not lose |
|---|---|---|
| Plan, spec, audit or handoff, finished or abandoned | Banner it as a record, with date and commit, and keep it in place. **[Seen]** (graphty, 56 files). Or move it to an archive folder and leave a pointer at the old path. **[Proposed]** | Follow-ups inside it: pull them out first ([playbook 03](03-deferred-things-vanish.md)). planner's 151 frozen plans hold 447 follow-ups, at most 10 marked. |
| Stale note with its history in git and no inbound links | Delete. **[Seen]** (tsz, seLe4n, EmpiricaAI/empirica; the chapter reports no outcome, only that deletion breaks links). | Inbound links: search first. Hexalith/Hexalith.EventStore kept "200 compatibility paths" so old links resolve. |
| Stamps, "last checked" headers, decision records "Accepted" for removed features | Remove stamps unless tied to a commit that something reads. Mark the records superseded, with a pointer. **[Inferred]** | The date on measured results, and the reason for each decision ([playbook 06](06-decisions-do-not-stick.md)). |

Banner or delete is disputed (end of this page). **[Inferred]**: banner records that are linked or that you may need; delete unlinked notes.

### Step 5. Map the checks, then install them cheapest first

**[Proposed]**: give a separate read-only agent a second, shorter brief: list every script, test, linter, workflow and hook that reads a document, what it covers and skips, whether it blocks, runs at release or only reports, and its last CI failure; then list every fact stated in more than one document and whether any check ties the copies. Install in this order: the reference check, then pins for the defects the audit found, then generators for blocks the audit found drifting. **[Seen]**: goread2's second audit (2026-11-06) found invented content, and its last child item turned the audit's mechanical checks into a CI linter.

## 4. Keep it from coming back

- **Regenerate at release.** **[Seen]** (Aider, one repository). Make it a named step in the release checklist.
- **After a rename, split or trim, run the reference check and search for old names; after a version bump or changed default, search for the old value.** **[Inferred]** Without it: in rue, three files still point into a CLAUDE.md that has been a 7-line pointer since 2026-07-13; in graphty, stale pointers merged as "non-blocking" and stayed about two weeks (**[Seen failing]**).
- **Set a budget for the checks and write it down.** **[Proposed]**: choose a threshold, for example the share of red CI runs caused by documentation checks. Measured costs of documentation checks and rules: 28% of Nomi's red CI runs; 90 of 121 audited no-mistakes pull requests; 37% of kunchenguid/firstmate's commits touch `docs/configuration.md`.
- **Retire a check when** it stalls work more than the drift it caught, its protected claims are gone, or it pins wording that reverses a decision. **[Proposed]**
- **Re-audit at an event, not a date.** **[Proposed]**: at a release or the end of a phase. Shelf life is short (the Murmur case in section 1: **[Seen failing]**).

How long things held: most checks in the chapter date from 2026, so survival is unknown. Smana's pin list has run since 2026-08-23, goread2's link check since 2026-07-09. seLe4n's documentation checks lasted from 2026-02-17 to 2026-02-28, then were re-added and removed again on 2026-10-05; firstmate deleted its tests pinning instruction text after two weeks; rakazo's feature map blocked for about a day before it became a report. Treat a new check as a trial and review it after a few weeks. **[Proposed]**

Signs it is returning (all **[Proposed]**): "fix stale counts" commits recur; someone asks "which of these two files is right?" or says "the docs say CI checks this"; a check turns advisory or goes red with no owner; a second copy of a fact appears; a document is in no check's coverage list.

## Where this advice is weak

- **Should documentation be tested at all?** seLe4n concluded "Tests are for code, not documentation" (two checks still read README files and a docs register); firstmate deleted tests pinning instruction text after two weeks; Nomi's demoted gates "structurally cannot stop any production bug". Smana, spec-kitty, zudo-doc, the-anchor and the Dicklesworthstone repositories (one owner) kept adding doc tests; Murmur holds that gates only increase unless a recorded replacement exists. The chapter infers the dispute is about which claims deserve a check, not whether unchecked claims drift. This page's short, named list is a position, not a finding.
- **Do model audits help?** Several found real drift; forge-os-trial's passes added stale claims; one study measured 49.6% recall. See [playbook 14](14-from-wishes-to-checklists.md).
- **Banner, amend or delete records?** graphty, air-action-sports and smsharma/clax keep and mark; tsz, seLe4n and empirica delete. Banners accrete into chains; deletion breaks links.
- **Line numbers or symbols?** climate-federation/legoESM re-checks every `file:line` citation at a cost of 356 re-anchor commits; Escherbridge/fractalengine's anchors drifted within six days of a pass marked "re-verified"; goread2 and sirixdb/sirix forbid them. No repository compares the two, nor how much same-change documentation to require (packaged methods prescribe it and adopters mostly skip it; [playbook 16](16-packaged-methods-and-practice.md)).
- **"The code wins" lasts because it needs no upkeep** is **[Inferred]**; it leaves stale text loaded into every session. It fails when the precedence points at the stale side (spec-kitty) or the stale file is read first (graphty's agents "followed whichever they read").
- **Labels and checks cover one file.** Avonic's aspiration rule covers CLAUDE.md, and an issue about a stale code comment and a stale component README line has been open since 2026-11-17. A study found 18% of checkable dependency rules "confirmed broken on the day they were written". Only rue runs its tutorial examples, too little to judge executable documentation.
- **The harm is thin.** About ten repositories tie a stale document to agent behaviour or a near miss; none measures how often drift causes a defect. Reported rates differ by unit (2.2% of path claims in one study, 23.0% of 356 repositories in another).

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): status lines and copies of status numbers.
- [03. Things I put off disappear](03-deferred-things-vanish.md): follow-ups stranded in records.
- [06. Decisions do not stick](06-decisions-do-not-stick.md): stale decision records and copies of a ruling.
- [09. A new file for everything](09-a-new-file-for-everything.md): every extra document is another place to drift.
- [10. Instructions keep growing](10-instructions-keep-growing.md): trimming breaks pointers.
- [11. Which part does this belong to](11-which-part-does-this-belong-to.md): architecture maps drift; checked maps hold.
- [13. I cannot read everything the agents produce](13-cannot-read-everything.md): a false "CI checks this" misleads.
- [14. Write the wishes, check the product against each](14-from-wishes-to-checklists.md): audits against intent.
- [16. Packaged methods and practice](16-packaged-methods-and-practice.md): methods' sync steps.
