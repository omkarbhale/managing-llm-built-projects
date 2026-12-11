# Playbook 11. I cannot tell which part a change belongs in

Evidence and cases: [guide chapter 11](../guide/11-which-part-does-this-belong-to.md). This page is the practical side: how to tell whether changes land in the wrong place, how to set up placement rules and checks, how to repair a project where they already do, and how to keep it from coming back. Three words have fixed meanings. A *part* is any place code can live. A *unit* is a bounded piece of code with an edge a check can see (a module, package, crate or repository). A *layer* is a unit with a rule about what it may depend on. Every recommended action carries a label saying what backs it; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Make the dependency rule between layers a check that fails the build, with exceptions in a list that may only shrink. **[Seen]** ([layer rules](../guide/11-which-part-does-this-belong-to.md#layer-and-dependency-rules-enforced-by-checks-with-exceptions-as-named-shrink-only-lists): about 30 repositories from 22 owners; none removed its layer check as a whole). It misses misplacement inside one unit or inside the allowed direction.
- Name the owning layer, and why, in the pull request, issue or plan before code is written. **[Seen]** ([owning layer](../guide/11-which-part-does-this-belong-to.md#the-owning-layer-named-on-each-unit-of-work-and-every-place-a-change-kind-touches-enumerated): tsz-org/tsz, Runfusion/Fusion).
- Fix at the first place the output is wrong, not where it shows, and confirm the changed code is code the product runs. **[Seen]** where a reference exists to compare against ([localise along the pipeline](../guide/11-which-part-does-this-belong-to.md#localise-along-the-pipeline-against-a-reference-and-check-the-changed-place-is-live)); **[Inferred]** where none does.
- Give each concept one owner. Delete its copies, or tie each to its source by a test. **[Seen]** ([one owner per concept](../guide/11-which-part-does-this-belong-to.md#one-owner-per-concept-with-duplicates-removed): aqm857886159/Nomi, 2389-research/orrery). Nomi's own audit still counted its owner gate's red runs as "paperwork".
- Do not trust a map or a layer rule that nothing checks. **[Seen failing]** ([written maps](../guide/11-which-part-does-this-belong-to.md#written-maps-and-maps-a-check-keeps-complete): several drifted).

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

| Check | A "yes" means | Backing |
|---|---|---|
| List your last ten fixes: where was the cause, where did the change land? Count commits naming one behaviour and the files they touch (commands below). | They differ, nobody can say, or one behaviour is fixed in many files. | **[Proposed]** check. Symptom **[Seen]**: 62 commits in storytold/vectorcraft fixed File Revert one dialog at a time before pull request #9808 placed the fault in the document identity check. |
| Search a recent fix's code for a second copy, mirror or caller. Does the product run it? | A copy exists, or the fix landed on code nobody runs. | **[Proposed]**. Symptom **[Seen]**: peterjpitcher/the-anchor-management-tools warns that "fixes and tests have repeatedly landed on the dead copy". |
| Rank files by their share of commits (commands below). | One file takes every change. | **[Proposed]**. Symptom **[Seen]**: Dicklesworthstone/frankensqlite's `connection.rs` was touched by 19% of all commits. |
| Search shared code for one consumer's, vendor's or fixture's name (commands below). | Particulars leaked into the shared part. | **[Proposed]**. Symptom **[Seen]**: one app's look ported into storytold/craft-libs changed shared defaults for every app. |
| Search the code for a breach of each "X must not depend on Y" sentence in your instruction files. | The rule describes the architecture you want, not the one you have. | **[Proposed]**. A verified study (arXiv 2611.29916): 33 of 184 such rules (18%) were broken on the day written. |
| Compare your map's unit table with the directories that exist. | The map drifted. | **[Proposed]**. Symptom **[Seen]**: 2389-research/orrery's map lists 11 route files where 23 exist. |

```
# repeats: files touched by commits naming one behaviour
git log --no-merges --name-only --pretty=format: -i --grep='<behaviour keyword>' | grep -v '^$' | sort | uniq -c | sort -rn | head -20
# hot files: commit total, then the files touched most often
git rev-list --no-merges --count HEAD
git log --no-merges --name-only --pretty=format: | grep -v '^$' | sort | uniq -c | sort -rn | head -20
# particulars in shared code
grep -rniE '<consumer>|<vendor>|<country>|<fixture name>' <shared directory>
```

The commands are **[Proposed]**. The chapter gives no threshold for a file's share of commits: choose one and write it down.

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A prose layer rule nothing enforces | Breaches are noted, not blocked. **[Seen failing]**: four data-layer files in AntaresAndBharani/crosstrainingapp import UI packages, filed as tech debt. | A check that fails the build (**[Seen]**, section 2, step 2). Limit: lraulin/planner's prose rule held, with one value import against it; the project is small with one owner. |
| A map edited when someone remembers | It lists fewer units than exist, or deleted ones. **[Seen failing]**: PIsberg/llm-fw's omits three source directories; MrLesk/Backlog.md's generated map listed files deleted on 2026-12-08 while its workflow reported success. | One row per unit and a check that fails when a unit has no row (**[Seen]** in gematik/zero-lab, section 2, step 1); a generator that fails on a deleted file (**[Inferred]**, the reverse of the Backlog.md failure). |
| An import-direction check as the only control | Misplacement is inside one unit or inside the allowed direction. **[Seen failing]**: vectorcraft's 62 commits sat almost all in its UI layer; 464 to 465 of spec-kitty/spec-kitty's 656 component edges lie inside one package. | Keep it; add the owner-layer field and a size cap (section 2, steps 2 and 3). **[Inferred]**: a combination of practices seen separately. |
| A size cap that can be raised, or a "no new files" rule | The cap's allow-list grows, or one file is huge. **[Seen failing]**: tsz has 31 Rust files over its 2,000-line cap, under an allow-list; Dicklesworthstone/beads_viewer's "no new files" rule sits beside a 24,044-line file. | A cap on unit size with a ratchet and a shrink-only allow-list (**[Seen]**, elie222/rakazo; section 2, step 2). |
| A principle with no check, or a gate a document can satisfy | Breaches cannot be counted, or red runs go green by adding a file. **[Seen failing]**: gastownhall/gastown says "No hardcoded thresholds in Go" and 188 hard-coded durations remain; Nomi's own audit counted two of its ownership gates among five "paperwork" gates. | For a forbidden name or pattern, a detector with a shrink-only list (**[Seen]**, section 2, step 5). A behaviour no search can find stays a gap: the chapter shows no check for it. For a gate, sample its red runs (**[Proposed]**, section 4). |

### Which situation are you in?

- **Nothing yet.** Section 2.
- **Something exists but is the wrong kind.** Section 3, then rebuild with section 2.
- **Right kind, drifted.** Section 3, then section 4.
- **It works.** Section 4.

## 2. Set it up from nothing

The templates are written for this page, so **[Proposed]**. The idea each carries is cited where the chapter shows it.

| Your situation | Start with | Backing |
|---|---|---|
| Solo, small, one agent at a time | A prose map and layer rule edited in the same commit that moves code, plus step 4's questions. Add a check at the first repeated misplacement (choose how many; write it down). | **[Seen]**, one repository each: storytold/craft-repo-status-app edited its layout lines in the same commits that moved code (two commits, 2026-11-01 and 2026-11-02, small codebase); planner's prose rule held (small, one owner, one breach). **[Inferred]** that a check can wait. |
| Several agents in parallel, or a team | Layer check from the start (step 2), owner-layer field (step 3), one owner per concept (step 5). | **[Seen]** the checks. **[Inferred]** the added need: in Hexalith/Hexalith.EventStore "No single story's session saw both sides" and two `canonical_bytes` implementations resulted. |
| Large, one unit takes most changes | No split first. Owner-layer field, then a cap at today's size, then split along seams (section 3). | The order is **[Inferred]**. Caps are **[Seen]** kept in elie222/rakazo and HadrienT/quant-modeling; rakazo's folder cap (2026-11-17) came with six refactor commits in one day. **[Seen failing]**: frankensqlite's plan stayed "analysis-only" while the file grew from 11.2 MB to 15.6 MB. |
| A library plus apps, or vendor-specific code in the core | Step 6 and the choice test in step 4; or a detector (step 5). | **[Seen]**: graphty-org/graphty-monorepo's fix-location rule; the detectors in rakazo, universaltill/universal-till and tsz (each recent, 2026-03 to 2026-12, and kept). |

### Step 1. Write the map and the layer rule where the agent reads them

One row per unit is **[Seen]** in gematik/zero-lab: AGENTS.md has a row per unit, and a check fails when a unit has no row or a row names a unit that is gone.

```
## Where things live (last checked <date> against <commit>)
Layers, highest first: <layer A>, <layer B>, <layer C>. A layer may depend only on layers below it.
| Unit | Owns (the only place for) | May depend on | Must not depend on |
|---|---|---|---|
| <unit> | <one line> | <units> | <units> |
If this table and `<layer check command>` disagree, the check wins.
```

The "check wins" line is spec-kitty/spec-kitty's rule ("on conflict the enforced pair wins"). Put the table in the instruction file loaded at session start. Keep the layer rule whole there and in the check; a per-directory file names only its unit's owner and points to the root rule (**[Inferred]**: a page per area holds only a slice of each rule). A completeness check proves presence, not truth, so have each release re-read the rows of the units it ships (**[Seen]** in zero-lab, two weeks old at study).

### Step 2. Turn the layer rule into a check, with exceptions that can only shrink

Use a dependency linter, an import test or a build-graph rule. **[Seen]**: vectorcraft's `cargo xtask layers` (since 2026-09-30); a `depguard` rule in gastownhall/beads. Exceptions go in a file with a reason per entry. **[Seen]** in craft-libs: a count that "may fall and never rise", an optional `expires` (39 entries in 57 files). The shape is **[Proposed]**:

```
# <exceptions file>. The number of lines may fall and never rise.
<path or unit> | <rule it breaks> | <reason> | <owner> | <task that removes it> | expires: <date or milestone>
```

Tell the agent in the instruction file, and repeat it in the check's failure message: "Run `<layer check command>` before you finish. If it fails, move the code to the layer that owns it. Do not add a line to `<exceptions file>` without asking the owner." **[Proposed]**

- Run it in the gate that blocks a merge. **[Inferred]**: zero-lab's checks run locally, with no CI.
- Plant a reverse dependency and confirm the check fails. **[Proposed]**; the seen part: spec-kitty's planted violations were caught in 5 of 6 cases (its own measurement).
- Add size caps next to the layer check, set at today's size so nothing fails on day one, with numbers you choose. **[Inferred]**: the caps are seen (rakazo caps folders at 40 code files and files at 1,000 lines with a ratchet; its folder cap came with six refactor commits in one day), the placement and starting size are not. Caps fail when raised or allow-listed: tsz has 31 Rust files over its 2,000-line cap.
- Cost: low for mechanical checks, higher where the check is a crate of its own (craft-libs). Ratchet mechanics: [playbook 07](07-a-fix-keeps-coming-back.md).

### Step 3. Name the owning layer before code is written

Put this in the pull request, bug-spec and plan templates. **[Seen]**: tsz requires an "owner layer" in every PR body (since 2026-05-13; four sampled PRs from June onward all state an owner); Fusion blocks a bug spec without a "Surface Enumeration" section; saurabhav88/EnviousWispr's plan gate reads "This will live on [X] because [reason]". No repository measures what the field prevents. The template is **[Proposed]**.

```
## Where this change belongs
Owner layer or unit: <unit>
Why here, and not <the other candidate>: <reason>
Where the symptom shows: <place>. Where the cause is: <place>. How I know: <command or reading>.
Other places this kind of change touches (callers, copies, mirrors): <list, or "searched, none">
Nearby cases tested: <renamed, wrapped, nested; generic and concrete forms>
```

Add to the instruction file: "Fill in 'Where this change belongs' before you edit code. If you cannot name the owner layer, stop and ask." **[Proposed]** Require the "why" (**[Inferred]**, the reverse of a failure): cheap forms say where, not why (skyoxu/lastking has 50 generic subjects such as "chore(core,godot,repo,tests): update core,godot,repo,tests"), and naming an owner does not stop growth inside it (**[Seen failing]**). Cost: a field per pull request.

### Step 4. Put a placement triage in the instruction file

**[Proposed]** as a combination. No repository measured the effect of a question list.

```
## Before you change code
1. Where does the symptom show? Where is the first place the output is already wrong? Say how you know.
2. Does the product run the code you will change? Say how you checked.
3. Is there a second copy, mirror or caller? List each and say whether it changes.
4. Would a different reasonable consumer want a different value here? Then it is that consumer's choice, not shared code.
5. Which layer's check should have caught this? If none, name the check to add.
6. Is there a second cause? Say why you think there is or is not.
```

Questions 1 to 5 echo things seen separately: exponential-im/exponential's four-cause list ("Where the fix goes"), graphty's choice test (question 4), sirixdb/sirix's postmortem field to "say which layer should have caught it" (question 5), Fusion's "Surface Enumeration" (question 3). Question 6 is **[Inferred]**: both worked cases in the chapter found more than one cause for one observation. With a known-good reference, walk the pipeline from the start and fix at the first stage that diverges (**[Seen]**: smsharma/clax, voonhous/crforge); most product apps have no such reference. To check the code is live, use a reachability check (**[Seen]** in hatter6822/seLe4n, bespoke).

### Step 5. One owner per concept, and particulars at the edge

Owners are **[Seen]** in Nomi (482 concept-owner files naming an owner symbol, write API and forbidden derivations; a script counts a symbol's "write doors" before a fix; its registry has been touched by 866 commits and is kept, though its own audit counted the owner gate's red runs as paperwork) and orrery (a mirror test ties each copy to its source). The record shape is **[Proposed]**.

```
concept: <name>
owner: <symbol or file that is the only place that decides it>
write API: <functions allowed to change it>
must not be derived elsewhere: <places that must call the owner>
copies: <path, tied to the owner by test <name>> or "none"
```

Start with concepts already fixed twice. A copy that must exist gets a test; any other copy is deleted (kenn-io/msgvault needed seven pull requests). Tell the agent, in the instruction file and the pull request template: "Before changing a rule for a concept, find its owner in `<registry>`; if the same decision is made in a second place, say so in the pull request." **[Proposed]**

For particulars, the core names capabilities, not products. Code for one vendor, country or fixture lives in an adapter or plugin, and a detector fails on a listed name in the core, with a shrink-only list. **[Seen]**: rakazo's `no-vendor-names-outside-adapters`, universal-till's core-neutral guard, tsz's fixture-identity guard. A detector cannot catch a behaviour: HadrienT/quant-modeling's "No engine may branch on a product type" has no check.

### Step 6. If the project spans several repositories, decide who owns a fix

Put the rule in both repositories' instruction files and the pull request template (**[Proposed]** placement). **[Seen]**: graphty's "the fix goes in graphty-element. Not in the app"; the-anchor's "Counterpart checked:" line, required on pull requests touching hours, booking or deposit paths (from 2026-11-06). The wording is **[Proposed]**.

```
Fix location: a defect in <shared repository>'s behaviour is fixed there, then taken up here by <pin or version bump>.
Exception: if <shared repository> cannot ship in time, fix here and open an issue there that links the workaround.
A change touching <paths that cross the boundary> must contain "Counterpart checked: <what you looked at in the other repository>".
```

The exception is **[Seen]** in storytold/wordcraft. Cost in the storytold apps: a library fix takes three pull requests, and each app moves its pin in one of its own. It fails when the ownership map sits outside the repository the agent sees (the-anchor's path regex misses a change "in a file without those words"). graphty says its rule does not apply to "projects without one dominant library/app split".

## 3. Repair what has already drifted

Order: stamp what is untrue, measure, decide per finding, replace what rotted. Do not start by moving code. The order is **[Proposed]**; the chapter shows no repair done in this sequence.

### Step 1. Stamp what you know is untrue

At the top of the map and any layer prose, write "Not verified. Last checked `<date>` against `<commit>`." **[Proposed]** Do not delete them yet.

### Step 2. Delegate a placement audit

Hand it to a separate agent that did not make the changes. **[Proposed]**; the seen part is spec-kitty's audit agents counting violations (a project's own measurement).

```
Task: audit where changes have landed in <repository>. Read-only: edit no file, move no code, change no rule, map or check.
Scope: commits on <integration branch> since <date>, up to <commit>.
Read first: the layer rules and map in <instruction file>, and these check commands: <list>.
One table per item; for each row give the command you ran, or "not run".
1. Repeated faults: groups of 3 or more fix commits naming one behaviour, the files each touched, and where you think the cause belongs, with how you know.
2. Copies: files or directories that duplicate or mirror another; which one the product runs; any fix or test that landed only on the other.
3. Rules against code: every "X must not depend on Y" sentence, with breaches found.
4. Map against reality: units missing from the map; rows naming units that are gone.
5. Hot files: the 20 most-changed files, each with its share of all commits.
6. Particulars: names of <consumers, vendors, countries, fixtures> found in <shared directories>.
End with what you did not check. Do not propose fixes.
```

Read tables 1 and 2 yourself, mismatches first. Skim 3 and 4. Leave the counting in 5 and 6 to the investigator. Re-run one finding before acting (**[Seen]** once: in FHFHockey-dev/fhfhockey.com the lead re-checked the main finding, "C1 confirmed", before the owner approved fixes).

### Step 3. Place a live symptom with a blind audit

**[Seen]** once, in FHFHockey in November 2026. The owner's observations were kept out of the first investigator's brief, a blind auditor that "audits first with no hints", using a read-only query wrapper; a second agent that saw everything then compared. The audit placed the cause among four layers, fixed in separate pull requests. The fault came from a release whose debrief said "no P0 or P1 is open", so the audit placed it after users saw it and did not prevent it. For your own brief (**[Proposed]**): give the symptom as a user sees it, not your guess; make access read-only; say "do not assume one cause"; ask for evidence per layer, including layers found clean. Cost: a separate auditor, a second agent, safe-read tooling.

### Step 4. Decide each finding: fix, list, or leave

- **Breaches.** Fix the cheap ones; list the rest as the starting baseline, so new ones fail. **[Seen]**: graphty's special-layers baseline fell from 103 rows (2026-11-06) to 13 (2026-12-07), but universal-till's dead-code baseline grew from 78 to 132 (see section 4).
- **Repeated faults.** Place the cause once, fix it there, add the test at that layer. **[Proposed]**; see [playbook 07](07-a-fix-keeps-coming-back.md).
- **Copies.** Pick the copy the product runs. Before deleting the other, port every fix and test that landed on it. Then delete it or tie it with a test, in small pull requests. **[Proposed]** A warning alone removes nothing: the-anchor still warns about its dead copies.
- **Particulars in the core.** Move one kind per change and run the tests each time. **[Proposed]**; beads removed embedded Dolt "by mistake" in one such change.
- **The hot file.** Add the owner-layer field, cap it at today's size with a shrink-only list, then split along the audit's seams, one piece per change. **[Inferred]** from rakazo and frankensqlite.

### Step 5. Replace the rotted artefacts

- **The old map.** Replace it with the one-row-per-unit table and its check. Before deleting, copy its notes about copies into the concept records: orrery's map carries "MIRRORED in worker/src/classifier.py". **[Proposed]**
- **Rules never true.** Fix the code, list the breach, or reword the rule to what is true, and say which in the commit. **[Proposed]**
- **A stale index.** Regenerate it on a trigger, or delete the "query it first" line (rvdbreemen/OTGW-firmware's code graph is "668 src commits" old and its CLAUDE.md still says to query it). **[Inferred]**
- **A decomposition plan nobody executes** (frankensqlite's stayed "analysis-only" while the file grew). Move each step still wanted into a task or an allow-list entry with its reason, then archive the plan with a pointer to them. **[Proposed]**

## 4. Keep it from coming back

All **[Proposed]** unless labelled.

- **Every pull request.** The owner-layer field is filled with a reason, and the layer check runs in the merge gate.
- **Every fix.** When another fix of the same kind lands in a different file, stop and place the cause ([playbook 07](07-a-fix-keeps-coming-back.md), repeats counted). Choose the repeat count and write it down.
- **Every release.** Re-read the map rows of the units it ships (**[Seen]** in zero-lab). Re-run the section 1 commands and compare with last time.
- **Treat loosening as a change.** **[Seen failing]**: tsz ratcheted a field-count cap to 255 on 2026-08-02; universal-till's dead-code baseline grew from 78 to 132 through baseline-only pull requests; storytold/autocraft deleted a write-scan test a day after adding it, and its README still claims it. A change that raises a cap, grows an exception list or deletes a check says so in its title and needs the owner. When a check goes, delete the claim in the docs that day.
- **Sample red gates.** Each period you choose, check a few red-to-green runs: did the fix change code or add a document? When a rule stops matching the architecture, delete rule and check together.

Signals it is returning: a fix touches one caller and a search finds more (Fusion #2566: a review bot caught the other two); a fix and its test land in code the product does not run; a comment in a consumer explains why a shared element could not be used (graphty: "that comment is a bug report that was never filed"); the owner-layer field holds the same word every time; one file's share of commits rises between releases.

How long things have held: every practice here is recent. zero-lab's map check was two weeks old at study; vectorcraft's layer check dates from 2026-09-30, the-anchor's counterpart check from 2026-11-06, the name detectors from 2026-03 to 2026-12. None has shown it survives a year.

## Where this advice is weak

- **Should a boundary be deterministic at all?** About 30 repositories from 22 owners encode boundaries as checks. kunchenguid/no-mistakes says the opposite in its VISION ("Neither a deterministic boundary on what a step may touch nor a rigid guard bolted on after it belongs in the gate"). The chapter infers the two answer different questions: guards on an agent step's edits, not import rules in a codebase.
- **Judgement in code or out of it?** gastown moves thresholds into prompts and formulas; tsz, rakazo and universal-till move rules out of prose into checks. gastown's 188 remaining thresholds are the one outcome on record.
- **Few files or many?** beads_viewer sets a high bar for new files; rakazo and quant-modeling cap sizes instead.
- **Library first, or fix locally?** graphty always fixes in the element; wordcraft's agent fixes in the app when upstream has not.
- **Layers or responsibilities?** storytold numbers technical layers; Superpowers' planning skill says "Split by responsibility, not by technical layer". No repository compares them.
- **Checks or paperwork?** Nomi's gates were satisfied by adding documents; spec-kitty's planted-violation test caught 5 of 6.
- **Settings or plugins for an outside system's particulars?** Aider-AI/aider keeps per-model behaviour as data (357 entries in one settings file, 149 commits to it since 2025, no tests on those changes); universal-till keeps it as plugin code. No repository compares the two, so whether settings keep the core generic is not settled. Keeping blocks, assemblies and choices apart is stated in about ten repositories, but the outcome evidence is the failures that prompted it; nothing shows the split preventing misplacement over time.
- **Telling the agent the exact place.** Aider's owner wrote instructions as `ai!` comments at the location in the code; 341 commits touched such lines, then none after 2025-04. It works for one maintainer with years in the code, and aider has no architecture or boundary document for anyone else. Seen once.
- **Thin evidence.** Misplacement is rarely measured: spec-kitty's count is the only one, taken by its own agents. No repository compares misplacement before and after a check. The one verified study covers project-level context files, not where agents place fixes. The blind audit is seen once. Some repositories with many placement rules record no misplacement (uzh-bf/klicker-uzh), so whether the rules prevented anything cannot be told. Every practice here is weeks to a few months old, and no study compares outcomes with and without one.
- **This page.** The templates are written for this page and are not tested. Question 6 in step 4 and the cap-first order in section 3 rest on two cases each.

## Related pages

- [07. I fixed this already, and it is back](07-a-fix-keeps-coming-back.md): a misplaced fix returns; ratchets and repeat counting live there.
- [12. Work is the wrong size, duplicated, or lost on the way in](12-work-badly-sized-or-handed-out.md): dividing files among parallel workers; hot files.
- [08. The documents say things the code no longer does](08-documents-drift-from-code.md): maps drift like any document.
- [09. There is a new document for everything](09-a-new-file-for-everything.md): where documents, not code, belong.
- [13. I cannot read everything the agents produce](13-cannot-read-everything.md): boundary checks as gates that replace reading diffs.
- [14. Write the wishes, check the product against each](14-from-wishes-to-checklists.md): "stay generic" is a narrow wish; a name detector makes it a count.
- [16. Packaged methods](16-packaged-methods-and-practice.md): what packaged methods prescribe for boundaries.
