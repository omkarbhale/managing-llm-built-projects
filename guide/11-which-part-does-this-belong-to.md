# I cannot tell which part a change belongs in

This chapter covers changes that land in the wrong part of the code: a fix made where the symptom shows instead of where the cause is, a fix made in one of several copies, product-specific code leaking into a shared layer, and every change piling into the one unit that has no inner boundary. Three words are used with fixed meanings. A *part* is any place code can live. A *unit* is a bounded piece of code with an edge a check can see: a module, package, crate or repository. A *layer* is a unit with a rule about what it may depend on.

What to do about it, rather than what happened: [playbook 11](../playbook/11-which-part-does-this-belong-to.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- **What it looks like.** One fault fixed again and again, a fix in one of several callers or copies, one consumer's taste in shared code, and one file or package that takes every change. [How to recognise it](#how-to-recognise-it)
- **Why.** Agents place by neighbourhood and by symptom. A thing can have more than one home, a session sees one side of a boundary, and the right place costs more. [Why it happens](#why-it-happens)
- **Checked layer rules.** The most common response, in about 30 repositories from 22 owners. None removed its layer check as a whole. The checks miss misplacement inside one unit, or inside the allowed direction. [Layer and dependency rules](#layer-and-dependency-rules-enforced-by-checks-with-exceptions-as-named-shrink-only-lists)
- **Maps.** Written maps are close to universal; several drifted. Two repositories kept them current, one small and one for two weeks. A completeness check proves presence, not truth. [Written maps](#written-maps-and-maps-a-check-keeps-complete)
- **Size caps.** Kept in two repositories. They fail when the cap is raised or allow-listed. [Caps on unit size](#caps-on-unit-size)
- **Disputed.** Whether a boundary should be deterministic at all, whether judgement belongs in code, and whether a fix goes to the library first. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)
- **Thin.** Misplacement is rarely measured: the only count is spec-kitty/spec-kitty's, taken by its own agents. No repository compares misplacement before and after adding a check. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)

## How to recognise it

- **One fault, many fixes.** The same kind of bug is fixed again and again in different files, each fix correct where it is. In storytold/vectorcraft, 62 non-merge commits between 2026-11-13 and 2026-12-04 fixed File › Revert behaviour one dialog or panel at a time, a few of them only adding tests or reproductions.[^1]
- **The fix touched one caller.** In Runfusion/Fusion #2566, a lifecycle predicate drove three things on screen. The fix first touched one of the three callers, and a review bot caught the other two.[^2]
- **A fix and its test land on code nobody runs.** The instruction file of peterjpitcher/the-anchor-management-tools warns: "fixes and tests have repeatedly landed on the dead copy".[^3]
- **One consumer's taste appears in shared code.** A port of one app's look into storytold/craft-libs changed shared defaults for every app.[^4]
- **One file or package takes everything.** In Dicklesworthstone/frankensqlite, `connection.rs` grew from 1.23 MB to 15.6 MB (369,931 lines) and was touched by 19% of all commits.[^5] In spec-kitty/spec-kitty, one package holds 77.6% of source lines.[^6]
- **Nobody can say which layer a fix landed in.** Part of a fix lands, the problem returns, and neither the PR nor the issue says whether the change went to the cause or to one place where it showed. Some repositories keep that answer on the record: tsz-org/tsz's PR bodies name an owner layer and test nearby cases, and each sirixdb/sirix postmortem must "say which layer should have caught it".[^7][^8] See [the owning layer named on each unit of work](#the-owning-layer-named-on-each-unit-of-work-and-every-place-a-change-kind-touches-enumerated) below, and in [07](07-a-fix-keeps-coming-back.md) [mechanism 1](07-a-fix-keeps-coming-back.md#why-it-happens), [the class fixed at one place](07-a-fix-keeps-coming-back.md#the-class-fixed-at-one-place) and [repeats counted](07-a-fix-keeps-coming-back.md#repeats-counted-with-escalation-from-instance-to-class).
- **Things people hear themselves say:** "Which of these is the real one?" "The agent fixed it where the error showed." "Every fix breaks something else in the same file." "Which layer did that fix go into?"

## Why it happens

**Agents place by neighbourhood and by symptom.** A commit in singlepagestartup/singlepagestartup names the error: "Three files were placed wrongly in one session before the pattern was named … Each read as the kind of thing its neighbours were, which is the cost — a reader opens the folder, not the file."[^9] The vectorcraft case shows the symptom version at scale. File › Revert keeps a document's uid and raises a revert count, but the dialogs "compared only the uid, so after a revert their OK applied a draft taken from the content the revert discarded" (https://github.com/storytold/vectorcraft/pull/9808). #9808 places the fault in the document identity check, and cites the earlier per-dialog fixes it follows: the 62 commits above.[^1] graphty-org/graphty-monorepo describes the app-versus-library form: "The tell is a comment. If a file in the app explains why the element could not be used here, that comment is a bug report that was never filed."[^10]

**There is more than one home for the same thing.** Each copy, mirror or unshipped package is a wrong place a fix can land: the-anchor's dead component copies,[^3] the mirrored modules in 2389-research/orrery,[^11] and msgvault, where parallel agent PRs each built "their own consent tables, key stores and helpers … A bug fixed in one copy stays in the others" (kenn-io/msgvault #1002).[^12] This is [I5](01-underlying-ideas.md) applied to code.

**A session sees one side of a boundary.** In Hexalith/Hexalith.EventStore, "No single story's session saw both sides" of one boundary, which produced two `canonical_bytes` implementations.[^13]

**The words or the map mislead.** In jasperfordesq-ai/Project-NEXUS a working folder named `staging` led a session to change the local database "believing it was staging".[^14] spec-kitty records the trap of reading a "PRIMARY-partition verdict as a Primary-Branch (`main`) instruction".[^6]

**A hidden setting moves the cause to another layer.** In climate-federation/legoESM a setting, `use_multilayer_land: false`, "ran NO land model … Three waves of convection tuning against it."[^15]

**The cheapest route to green is a specific hack in a generic layer.** tsz added a rule to its instruction file on 2026-04-30 to "forbid hardcoded names, printer-output regexes, single-test suppressions", aimed at fixes that pass a test by naming its fixture or matching its printed output; an architecture guard against production code that branches on conformance fixture identity already ran from 2026-04-22.[^7]

**Big units have no inner boundary.** Where boundaries are checked between units, the unit without one becomes the default home. spec-kitty's own audit found that its module boundary holds, but 464 to 465 of 656 component edges lie inside one package "where no record speaks"; the files most often touched by fix commits sit inside that package too.[^6] frankensqlite's 28 crates keep Cargo-enforced boundaries while `connection.rs` absorbs the work; that the boundaries hold between crates is the evidence reader's inference.[^5] That this is a general pattern is an inference from these cases and the giant files below.

**Written rules describe the architecture people want.** One verified study (Ghimire and Damian, arXiv 2611.29916) checked 184 dependency rules written in agent context files and found 33 (18%) broken on the day they were written, usually by older code: "their rules often describe the architecture a team wants, not the one it has."[^16]

**The right place costs more.** In the storytold organisation, a fix that belongs in the shared library takes a library PR, then a repin PR, then a switch-on PR, and each app moves its craft-libs pin in a PR of its own (shared rule 10: "a `rev` move is its own PR").[^17] That the cheaper local workaround therefore wins is an inference.

## What people do about it

### Written maps, and maps a check keeps complete

**The idea.** A written map of where things live (directories, crates, files, an area-to-document table) lets an agent look up where a change goes. The stronger form makes a check fail when the map misses a unit, or generates the map from the code.

**In real repositories.** Written maps are close to universal. orrery's CLAUDE.md has a per-file map with "MIRRORED in worker/src/classifier.py" notes, yet it lists 11 route files where 23 exist.[^11] PIsberg/llm-fw's file-structure section omits three source directories and shows a `PLAN.md` deleted on 2026-05-31, though the section was edited in November.[^18] Two repositories kept maps current. storytold/craft-repo-status-app edited the layout lines of its CLAUDE.md in the same commits that moved code (`5bdc9aa`, `88abc86`), on a small codebase.[^19] gematik/zero-lab keeps one row per unit in AGENTS.md, and `just agents-map` fails `just check` when a workspace member has no row or a row names a unit that is gone.[^20]

**Over time.** zero-lab's check is kept since 2026-11-25 (two weeks at the time of study), and each release re-reads the rows of the units it ships. MrLesk/Backlog.md's generated architecture map (from 2026-10-07) still lists files deleted on 2026-12-08, and the architecture workflow reported success on those commits; only 14 of about 900 task files cite one of its components.[^21]

**Cost.** A prose map is cheap; its cost is the reader it misleads once it drifts. A completeness check is a recipe per map. zero-lab's checks run locally only, with no CI.[^20]

**When it fails.** When code moves faster than anyone edits the map. When a check proves presence and not truth: zero-lab says so itself, "The check proves that every unit has a row, not that the row is still true".[^20] When a generator tolerates deleted files (Backlog.md). The verified study agrees on timing: path claims in context files are mostly right (2.2% real errors), but "a stale claim is usually fixed with the change or not at all".[^16] Keeping maps true in general is the subject of [08](08-documents-drift-from-code.md).

### Layer and dependency rules enforced by checks, with exceptions as named shrink-only lists

**The idea.** The allowed dependency direction is written down and the build fails on a violation, so a misplaced import surfaces without anyone reading the diff. Exceptions go into a list where each entry has a reason, and the list may only shrink. It is the most common response in the sample, seen in about 30 repositories from 22 owners (the storytold apps counted as one), and an instance of [I3](01-underlying-ideas.md).

**In real repositories.**
- storytold's apps number their crates in layers and enforce them with `cargo xtask layers` ("nothing below L6 depends on egui, eframe, winit or rfd" in vectorcraft).[^1]
- spec-kitty declares that "on conflict the enforced pair wins" over any prose map. Its audit agents counted 0 unrecorded layering violations "of 8,332 module edges", and planted reverse-dependency violations were caught in 5 of 6 cases.[^6] These are the project's own measurements.
- skyoxu/lastking's `check-directory-boundaries` keeps `Game.Core` free of Godot; a spot check at HEAD found no violation.[^22]
- gastownhall/beads uses a `depguard` rule that denies storage-engine imports outside two storage packages; the evidence reader checked it is wired in.[^23]

The comparison cases are prose-only. AntaresAndBharani/crosstrainingapp states its layers in rule files and asks its review bot to "Check MVVM & UDF boundaries"; four data-layer files import UI packages, filed as tech debt (#755), not blocked.[^24] lraulin/planner's four-layer rule is not lint-enforced and held anyway, with one value import against it; planner is small and has one owner.[^25]

For exceptions, craft-libs makes "every exception … a named entry with a reason, a count that 'may fall and never rise' and an optional `expires` milestone" (39 entries in 57 files).[^4] universaltill/universal-till's core-neutral allow-list is shrink-only, each entry cites its move card, and a new offender is "moved to its ut-plugin-* repo or gets a reviewed same-line `// core-neutral:allow <reason>` — never a new line here".[^26] graphty's special-layers baseline fell from 103 rows when it was added on 2026-11-06 (79 later that day) to 13 on 2026-12-07.[^10] The mechanics and failure modes of such ratchets are owned by [07](07-a-fix-keeps-coming-back.md).

**Over time.** No repository in the sample removed its layer check as a whole (vectorcraft's has run since 2026-09-30).[^1] Single checks were loosened or dropped: tsz "ratchet[ed] CheckerContext field-count cap to 255" on 2026-08-02,[^7] and universal-till's dead-code baseline grew from 78 to 132 "through dedicated baseline-only PRs".[^26] storytold/autocraft deleted a write-scan test a day after adding it (2026-11-04), and its README still claims it.[^27]

**Cost.** photocraft's evidence reader judges the mechanical checks low in cost, with placement findings adding follow-up issues. The cost is higher where the check is a product of its own (craft-libs' lint is a crate).[^4] Checks can turn into paperwork: aqm857886159/Nomi's own gate audit of 2026-10-01 counted its concept-owner and door-map gates among five "paperwork" gates whose red runs were fixed by adding documents.[^28]

**When it fails.**
- Inside one unit. spec-kitty's check holds between packages, and the hot spots sit inside the largest one.[^6]
- When the misplacement is semantic and stays inside the allowed direction. vectorcraft's 62 File › Revert commits sat almost all inside the UI layer, where an import check has nothing to say.[^1] tsz's rewrite plan lists, among what the retired implementation accumulated while its guards ran, "about 127 cache-like structures and 111 `TSZ_*` behavior knobs" and "a 258-field checker context".[^7]
- When the rule is a judgement, not syntax (see the disagreement on deterministic boundaries below).

### Caps on unit size

**The idea.** A limit on file, folder or class size keeps any one unit from becoming the default home.

**In real repositories.** elie222/rakazo caps folders at 40 code files and holds files to 1,000 lines with a ratchet; on 2026-11-17, the day the folder cap landed (`814ddcb0f`), six refactor commits grouped every package into topic folders.[^29] HadrienT/quant-modeling enforces a 230-line cap on front-end feature files in CI; at HEAD the largest is 229 lines.[^30] saurabhav88/EnviousWispr, after naming a 965-line `AppState` a "god object", wrote ceilings for it as tests (≤ 19 collaborators, ≤ 1050 lines).[^31] The counter-cases have no cap or a rule pushing the other way. frankensqlite's decomposition plan of 2026-08-18 said "analysis-only; no code moved yet", and the file grew from 11.2 MB at the plan's commit to 15.6 MB after it.[^5] Dicklesworthstone/beads_viewer's "No File Proliferation" rule ("The bar for creating new files is incredibly high") sits beside a 24,044-line `pkg/ui/model.go`; the evidence reader infers the rule concentrates changes.[^32] (frankensqlite and beads_viewer share an owner and count as one source.)

**Over time.** Kept in rakazo and quant-modeling. tsz's rule says no hand-authored file may exceed 2,000 lines, but at HEAD 31 Rust files exceed it under a per-file allow-list.[^7]

**Cost.** A refactor sweep when the cap lands (six commits in one day in rakazo).[^29]

**When it fails.** When the cap is raised or allow-listed (tsz), or another rule pushes against it (beads_viewer). Nothing in the evidence says whether caps produce arbitrary splits.

### Generic core with particulars at the edge, and a name detector

**The idea.** Code for a particular vendor, country, provider or test fixture lives in an adapter, plugin or separate repository. The core names capabilities, not products, and a detector looks for particular names in the core.

**In real repositories.** rakazo's `no-vendor-names-outside-adapters` check: "Outside packages/adapters a provider id is an opaque string".[^29] universal-till's instruction file: "Country, vendor, vertical and integration code ships in its ut-plugin-* repo", from an owner rule of 2026-09-25, enforced by its core-neutral guard from 2026-09-26.[^26] tsz's policy file: "Production code must not branch on conformance fixture identity" (a guard from 2026-04-22, in the policy file since 2026-05-18).[^7] beads' charter says "Beads should not know about orchestration layers built on top of it", backed by the storage `depguard` rule and a bug form that asks for a reproduction "with stock `bd`, without an orchestrator".[^23]

**Over time.** Each is recent (2026-03 to 2026-12) and kept; beads removed orchestration terms from core in v0.62.0 (2026-03-21).[^23] A detector of this kind turns a ruling such as "stay generic" into a count that may only fall. Chapter [14](14-from-wishes-to-checklists.md#a-narrow-wish-turned-into-a-check-whose-count-is-the-status) finds that narrow, countable wishes of this kind held up where whole-product checklists kept by hand did not, with graphty's special-layers list as one case.

**Cost.** A detector per kind of particular, plus its exception list. Removing particulars can go wrong: beads removed embedded Dolt "by mistake" (`2137693da`, it "was only supposed to be removed from Gas Town").[^23]

**When it fails.** When the particular is a behaviour, not a name a grep can catch. quant-modeling's "No engine may branch on a product type" has no automated check.[^30] gastownhall/gastown says "No hardcoded thresholds in Go", yet 188 hard-coded `N * time.Minute|Hour` durations remain in non-test code.[^33] (beads and gastown share an owner and count as one source.)

**Is a setting the edge?** Some repositories keep the particulars of outside systems as data the core reads, not as code in an adapter. aider keeps each model's quirks in `aider/resources/model-settings.yml` (357 model entries, 3128 lines). The code holds generic prompt add-ons such as `overeager_prompt`, and a model's entry switches one on with `overeager: true`. The evidence reader credits this for keeping the global prompt from growing with each model. The cost shows in the same file: it is one of aider's most often changed files since 2025 (149 commits), and those changes have no tests.[^34] universal-till made a different choice: country, vendor, vertical and integration code ships as code in its own plugin repository, and a guard on the core looks for it.[^26] Being able to configure a thing does not keep its particulars out of the core. spec-kitty's recovery mandate names that failure: "mission types are configurable through Charter packs, while mission-specific conditionals are hardcoded in the CLI".[^6] Settings can also pile up: tsz's rewrite plan counts "111 `TSZ_*` behavior knobs" among what the retired implementation accumulated.[^7] A setting can hide a particular as well as hold it, as legoESM's land-model switch did (see [the next section](#blocks-assembled-flows-and-chosen-settings-kept-apart)).[^15] No repository in the sample compares particulars kept as settings with particulars kept in adapters or plugins, so the evidence does not say whether a setting keeps the core generic over time.

### Blocks, assembled flows and chosen settings kept apart

**The idea.** In a product built from reusable blocks (components, engines, commands, workflow templates), three things are kept in different places: the mechanism (what a block can do), the assembly (which blocks a flow uses, in what order), and the choice (which value a consumer picks). A consumer's choice or a flow-specific branch written into the block is a misplaced change.

**In real repositories.**
- graphty's test for a setting: "would a different reasonable consumer want a different value?" If yes, it is a choice; the element "offers choices; consumers make them".[^10]
- craft-libs fixed the shared-defaults leak by making the look "an app root value (`RootEnv::values`) it sets".[^4]
- wdcossey/Avonic: "No visual opinion in Components", with an issue-label test, "would the fix change a theme's files, or how a theme's control looks?" (PR #294).[^35]
- gastown's principle: "Go provides transport. Agents provide cognition… Formulas over subcommands", with 47 workflow formula files as the assembly layer and a triage question, "Am I adding transport or cognition?"[^33]

Three repositories keep the settings themselves in one visible place that code reads or a check compares. EnviousWispr generates a map of every node in its Settings (`reference/settings-map.md` and `.json`, 8,156 lines), marked "Generated ... Do not edit by hand ... CI runs the same comparison"; it dates from 2026-10-07, has 146 commits and is in use.[^31] TeFuirnever/Murmur had a "4-places" discipline for adding a setting (lesson L5, 2026-07-29) and replaced it with a settings schema as the single source, with a test (#403, 2026-09-26); its instruction file now points to the schema instead of repeating the rule.[^36] Aider-AI/aider keeps per-model behaviour as data, not code or prompt text: `aider/resources/model-settings.yml` holds 357 model entries with an edit format and flags such as `overeager: true`, so a settled question ("which edit format for model X") sits where the code reads it.[^34] What that file costs is under [Is a setting the edge?](#generic-core-with-particulars-at-the-edge-and-a-name-detector) above.

**Over time.** gastown cites the principle in 96 commits, 47 of them in 2026-02, and still has the 188 thresholds above.[^33] spec-kitty's 2026-11-28 recovery mandate gives this exact failure as the architect's example of "the class of problem": "mission types are configurable through Charter packs, while mission-specific conditionals are hardcoded in the CLI". It answered with a reset and a new repository for "the allocation of expectations to bounded contexts".[^6] graphty kept its rule; its 2026-09-19 audit found that every app workaround comment "pointed at a real element defect".[^10]

**Cost.** graphty's principles take about 170 lines of a 401-line root file.[^10] For gastown, the evidence reader infers that moving judgement from Go into prompts "shifts recurrence into prompt-following".[^33]

**When it fails.** When the split is a principle with no check (gastown, spec-kitty). And when a choice moved into settings becomes invisible: legoESM's land-model switch turned off a whole layer, and the repository now keeps a "Hidden-choices" list and an "ABSOLUTE RULE (no unasked choices)".[^15]

### Which repository owns a fix

**The idea.** When a symptom appears in a consumer, someone decides on purpose whether the fix belongs upstream (the library, another repository) or locally, and the cross-repository boundary becomes a contract with a check, so a one-sided change fails.

**In real repositories.** graphty: "If graphty-element's API is hard to use, has a bug, or is missing something the app needs, the fix goes in graphty-element. Not in the app".[^10] storytold's shared rule 9 sends reusable parsers, codecs and widgets to craft-libs, and its review bot files "Move … to craft-libs" issues marked "_AI-generated follow-up. Not a maintainer decision._"[^17] Its agent also decides the other way on purpose: "Upstream craft-libs has not fixed this … so the fix is in this app, not a repin" (https://github.com/storytold/wordcraft/pull/8978).[^17] the-anchor fails a PR touching hours, booking or deposit paths unless the body has a "Counterpart checked:" line about the website repository, because "The same defect has been fixed twice, days apart, more than once, because a change … landed in one repository only".[^3] exponential-im/exponential pins the procedures its agent tools call in `contracts/agent-procedures.json` ("A unit test fails until you do").[^37] Among packaged methods, Kiro-style specs tell the agent to "Route the fix back to the owning upstream spec"; no adopter evidence shows it working.[^38]

**Over time.** craft-libs' "No app code" rule dates from 2026-10-09, and shared rule 9 entered its AGENTS.md on 2026-11-20;[^4] six craft-libs cutovers in vectorcraft were reverted in one day (2026-11-19).[^1] the-anchor's counterpart check dates from 2026-11-06.[^3]

**Cost.** The cross-repository cost is quantified only by storytold: a rev-bump PR in every app, a three-PR sequence per fix, and craft-libs as the third-busiest repository at 13,054 non-merge commits.[^17]

**When it fails.** When upstream is slow or outside the project's control, which is when wordcraft fixes locally. When the ownership map lives outside the repository the agent sees: the-anchor's systems map sits in a separate local repository, and its path regex misses a booking change "in a file without those words".[^3] graphty notes its rule does not apply to "projects without one dominant library/app split".[^10]

### One owner per concept, with duplicates removed

**The idea.** Every concept, schema or service has one owning place in the code; other mentions point to it. A copy that must exist is tied to its source by a test; otherwise it is deleted rather than synced.

**In real repositories.** Nomi's rule R33, "the concept's owner before the directory": 482 concept-owner files each name an owner symbol, its write API and forbidden derivations, and `scripts/door-map.mjs` counts the "write doors" for a symbol before a fix.[^28] youngbryan97/aura's OWNERSHIP.md: "Every major responsibility in the system has exactly one owner"; its master TODO records that a list of names deciding one fact was "the thirteenth such list in the tree, and it disagreed with the twelfth".[^39] gastown made its workflow formulas a single source after "repeated sync failures when contributors edited one without the other" (https://github.com/gastownhall/gastown/pull/1824).[^33] Where a copy is structural, orrery ties it with a mirror test that requires each listed shared table's schema to match in both copies, gives for most tables the reason it crosses the process boundary, and holds the copied modules byte-identical.[^11] The failure without such a rule: ghuntley/cursed kept "We want single sources of truth" in its prompt and ended with nine LLVM IR pipeline variants, of which one is wired into the binary.[^40] msgvault needed seven PRs to remove its copies.[^12]

**Over time.** Nomi's registry has been touched by 866 commits and is kept; the markdown reservation board it replaced was abandoned on 2026-09-08.[^28] the-anchor still warns about its dead copies at HEAD.[^3]

**Cost.** Consolidation is a project (msgvault's seven PRs). Nomi's own audit classed its owner gate's red runs as paperwork, though it kept the gate as the core of R33.[^28]

**When it fails.** When the copies are deliberate and untested. When the owner is not something a tool can find; Nomi's door count works because the owner is a code symbol. Document copies are owned by [08](08-documents-drift-from-code.md); instruction copies by [10](10-instructions-keep-growing.md).

### The owning layer named on each unit of work, and every place a change kind touches enumerated

**The idea.** A field in the PR, plan or issue names the layer or owner the change belongs to, so the question is asked before code is written. For a change kind that recurs, a list, or in some repositories a failing test, names every place it must touch.

**In real repositories.** tsz requires an "owner layer" in every PR body and an "Owner Area" dropdown on issues. Its rule "Behavior fixes need adjacent cases: renamed binders, alias/wrapper/nesting, generic and concrete forms" puts a matrix of nearby cases in the PR body as well; #17837 reports "25/25 cases match".[^7] sirix asks the same question after the fact: its postmortem template's load-bearing field, "Why tests missed it", must "say which layer should have caught it".[^8] EnviousWispr's plan gate reads "This will live on [X] because [reason]".[^31] zudolab/zudo-doc keeps a "Feature Change Checklist", "the ONE canonical ordering", of nine steps across two packages and the showcase site.[^41] rue-language/rue: "Codegen changes usually need matching x86-64 and AArch64 work in the same change", plus a wiring checklist added after "two aarch64-only CI bounces from x86-first fixes".[^42] Fusion requires a "Surface Enumeration" section in every bug spec, and its plan review blocks a spec that lacks one.[^2]

**Over time.** tsz requires the field, and its four sampled PRs from June onward all state an owner.[^7] Cheap forms say where and not why: lastking has 50 generic subjects like "chore(core,godot,repo,tests): update core,godot,repo,tests".[^22] zudo-doc moved its checklist to the root only after "the generator copy had already drifted".[^41] sirix's postmortem template dates from 2026-11-14 and is in use, at about nine postmortems a day.[^8]

**Cost.** A field per PR; one checklist per change kind, which itself shows how many places a change kind touches. A postmortem per bug adds up: sirix has 204 postmortems at HEAD, written in about three weeks.[^8]

**When it fails.** Naming an owner does not stop growth inside it (tsz's 258-field context, above). A copied checklist drifts like any copy.

### Localise along the pipeline against a reference, and check the changed place is live

**The idea.** When output is wrong, the pipeline is walked from the start against something known to be right (another implementation, an earlier build, dumped intermediates), and the fix goes at the first stage that diverges. Before the fix is trusted, a check confirms that the changed code is on a path the product executes. ([13](13-cannot-read-everything.md) covers such references as a basis for trust.)

**In real repositories.** smsharma/clax: "trace upstream through the pipeline to find the first module where things diverge. Fix there; downstream improves automatically." PR #24 states "Root cause — this was never a massive-neutrino bug".[^43] legoESM walks dumped intermediates "in execution order … Find the first stage whose err_norm jumps", and its "Attribution Gates" say "PROVE THE PATH EXECUTES before blaming a line".[^15] voonhous/crforge's comparison against recorded battles works the same way: "The first tick on which they differ names the field that differs".[^44] For liveness: hatter6822/seLe4n's pre-commit hook (from 2026-03-19) builds every staged module, since the default build reaches only modules imported from `Main.lean`; later, after steps were "added to `cancelIpcBlockingOnCore`, which no production path calls", it added a reachability census that on its first run found "`API.lean` had **no revocation arm at all**".[^45] ruvnet/ruflo's nightly routine records a "Reachability correction" when a fixed package is not on the shipped path (PR #5281: "Zero in-repo callers").[^46]

**Over time.** clax kept the rule, and still corrects misattributions in public: a follow-up to PR #24 showed the trigger was a precision setting (PR #25).[^43] legoESM's oracle-fidelity skill has been frozen since 2026-09-06.[^15]

**Cost.** A reference, and instrumentation at each stage. A reachability tool per build system; seLe4n's is bespoke.

**When it fails.** Most product apps have no reference. The reference can be configured differently from the code (clax). The cause can sit outside the pipeline entirely.

### Triage questions, vocabulary, and asking the code who depends on a thing

**The idea.** A short written procedure that, given a symptom, names where the fix goes; a glossary that keeps confusable words apart; and code queries in place of a written map.

**In real repositories.** exponential's `dev-docs/AGENT_QUALITY.md` sorts a bad assistant answer into one of four causes (broken tool, missing ability, missing context, model behaviour), each with "Where the fix goes", which may be the agent framework's repository (a tool, the agent's instructions) or this one (a procedure, page context, the chat prompt). #1184 split one symptom into a fix in each repository.[^37] beads asks for a reproduction without the orchestrator; gastown asks "Which repo would the fix be committed to?"[^23][^33] For vocabulary, uzh-bf/klicker-uzh's glossary says what a term is not ("A user is never called a participant"), and its old index sent agents to a boundary decision record "so that work is not written in the wrong place and reclassified later".[^47] For code queries, quant-modeling prescribes its code-intelligence callers query "before changing a signature or an interface, to know every site", and selects tests from the build's dependency graph.[^30]

Most of these are written question lists. Project-NEXUS states the aim as a rule: "confirm the true root cause rather than fixing the first plausible layer".[^14] One repository shows the placement done as an investigation, before any fix was handed out. In FHFHockey-dev/fhfhockey.com on 2026-11-16, the owner saw many players with no projection, injured players missing and slow loading, and these observations went into a triage file. The lead agent's plan kept them out of the first investigator's brief: a blind auditor "audits first with no hints", then an advisor that sees everything compares. A read-only SQL wrapper with statement caps was written first. The blind audit (91 statements) placed the cause among four layers, each with evidence: a serving gate whose allowlist lacked the producer's hash, a pipeline stage stuck `running`, an injury input that "has 0 rows ever", and the bridge into the roster optimiser. The lead re-checked the main finding ("C1 confirmed") before the owner approved fixes, which then went out per layer: #455 for the serving gate, #457, #458 and #460 for the injured display, and #459, which also added a build gate that refuses unlisted producers ("C1 prevention").[^48] The repository still uses the blind-audit-then-triage pattern. The gate it produced needs upkeep: 20 commit subjects register a "producer closure", the latest at HEAD (2026-12-05).[^48]

**Over time.** Mostly recent and kept. A snapshot index decays like a map: rvdbreemen/OTGW-firmware's code graph is "668 src commits" old, and CLAUDE.md still tells agents to query it first.[^49]

**Cost.** Low (text), plus index upkeep. An investigation that places the symptom costs more: a separate auditor, a second agent to compare, tooling for safe reads, and the owner's approvals.[^48]

**When it fails.** No repository measures the effect of a triage question or a glossary. exponential's evidence reader judges its version suited to "a product with many named concepts; less to a library".[^37] That a question list needs a small, known set of layers (exponential has four causes) is an inference. The investigation form is seen once, as a dated event. FHFHockey's fault came from a release in an earlier sprint whose debrief said "no P0 or P1 is open", so the investigation placed the fault after users could see it and did not prevent it.[^48]

Both worked cases in this family found more than one cause for one observation. exponential's chat that went wrong (ticket 957) was fixed in two repositories: a PR in the agent framework's repository for a missing `workspaceId`, and app PR #1184 for the agent's target and its tool errors. The evidence reader notes that the ticket "had three causes at once". The four-cause list was written after that incident, and the evidence does not say whether it expects more than one.[^37] FHFHockey's audit placed findings in several layers, fixed in separate PRs (above).[^48] This is an inference from these two cases: a list that places each symptom on exactly one layer would have stopped at the first answer and missed part of each fix. Neither repository is shown asking, once one cause is found, whether there is another.

### The owner points at the location (seen once)

In aider the human picks the files to edit, and from 2024-10-25 wrote instructions as `ai!` comments at the exact place in the code (`a84893387`: "#ai change all the confirm_ask/webbrowser.open calls to use io.offer_url!"). 341 commits add or remove such lines, then none after 2025-04.[^34] The cost is the owner's own knowledge of the code. It works for one maintainer with years in the code, and aider has no architecture or boundary document for anyone else (its CONTRIBUTING has none).[^34]

## Where the evidence disagrees or is thin

**Should a boundary be deterministic at all?** About 30 repositories from 22 owners encode boundaries as checks, and spec-kitty states the principle that the enforced pair wins.[^6] kunchenguid/no-mistakes says the opposite in its VISION: "Neither a deterministic boundary on what a step may touch nor a rigid guard bolted on after it belongs in the gate", and closed a file-scope enforcement proposal (#1390) as "out of VISION".[^50] It is an inference that the two answer different questions: no-mistakes objects to guards on an agent step's edits, not to import rules in a codebase.

**Judgement in code or out of it?** gastown moves thresholds and policy out of Go into prompts and formulas; tsz, rakazo and universal-till move rules out of prose into code checks.[^33][^7][^29][^26] gastown's 188 remaining thresholds are the one outcome on record.

**Few files or many?** beads_viewer sets a very high bar for new files;[^32] rakazo and quant-modeling cap sizes instead.[^29][^30]

**Library first, or fix locally?** graphty always fixes in the element; wordcraft's agent fixes in the app when upstream has not.[^10][^17] Both decide explicitly and weigh the cross-repository cost differently.

**Organise by technical layer or by responsibility?** storytold numbers technical layers;[^1] Superpowers' planning skill says "Split by responsibility, not by technical layer",[^51] and nick-boey/Homespun uses vertical slices, though its own spec noted cross-slice leakage.[^52] No repository compares the two. The same choice decides the axis for per-area pages, which chapter [09](09-a-new-file-for-everything.md#one-page-per-area-holding-several-kinds-together) defines by subsystem, feature family or workstream. When the confusion is about which layer a change belongs to, and the layers cut across areas, a page per area holds only its own slice of each layer rule. This is an inference. Where layers are checked, the rule is kept whole, in the check and in project-wide files (vectorcraft's `cargo xtask layers`, `AGENTS.md` and `docs/architecture.md`).[^1] No repository in the sample divides its pages both ways or compares the two axes for documentation, so the evidence is thin on which axis such pages should follow.

**Do boundary checks produce fixes or paperwork?** Nomi's audit found two of its ownership gates satisfied by adding documents;[^28] spec-kitty's planted-violation test caught 5 of 6.[^6] How this chapter's checks fit the wider question of more gates or fewer is in [13](13-cannot-read-everything.md).

**Thin points.**
- Misplacement is rarely measured. spec-kitty's count is the only one, and it was taken by the project's own agents.
- No repository compares misplacement before and after adding a check. The prose-against-check contrast rests on a few repositories of different kinds: crosstrainingapp (prose, eroded), planner (prose, held, small and solo), and spec-kitty, lastking and storytold (checked, held).
- One verified study bears on this chapter (arXiv 2611.29916), and it covers project-level context files (AGENTS.md; CLAUDE.md at the root or in `.claude/`; `.github/copilot-instructions.md`; GEMINI.md; `.cursorrules`), not files in subfolders, over a 67-day median window. No verified study examines where agents place fixes.
- Packaged methods describe boundaries in prose templates, and none ships a boundary check; adopters wrote theirs (see [16](16-packaged-methods-and-practice.md)).
- Placing an observed symptom on a layer before handing out the fix is seen as a worked investigation in one repository (FHFHockey), once. Everywhere else it is a written question or rule.
- Keeping blocks, assemblies and choices apart is stated in about ten repositories, but the outcome evidence is the failures that prompted it (gastown, spec-kitty, legoESM, craft-libs). Nothing shows the separation preventing a misplacement over time. Keeping settings visible rests on three repositories: EnviousWispr and Murmur check presence, aider's file is unchecked, and none measures whether choices still end up hard-coded in a block. tsz's 111 behaviour knobs grew while its guards ran.[^7]
- Whether keeping an outside system's particulars in settings keeps the core generic is not settled: aider keeps them as data, universal-till as plugin code, and no repository in the sample compares the two ([Is a setting the edge?](#generic-core-with-particulars-at-the-edge-and-a-name-detector)).
- Some repositories with placement rules record no misplacement at all: klicker has many boundary rules and no explicit incident, and OTGW shows no measured misplacement. Whether their rules prevented anything cannot be told.[^47][^49]

## Related problems

- [07](07-a-fix-keeps-coming-back.md): a fix in the wrong place often comes back; 07 owns ratchet mechanics.
- [12](12-work-badly-sized-or-handed-out.md): dividing files among parallel workers, and hot files.
- [08](08-documents-drift-from-code.md): maps drift like any document; 08 owns document copies.
- [09](09-a-new-file-for-everything.md): where documents, not code, belong.
- [13](13-cannot-read-everything.md): boundary checks as gates that replace reading diffs.
- [14](14-from-wishes-to-checklists.md): a ruling such as "stay generic" is a narrow wish; a name detector or exception list makes it a count that is the status.
- [16](16-packaged-methods-and-practice.md): what packaged methods prescribe for boundaries.

## Evidence

- [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md)
- [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md)
- [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md)
- [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md)
- [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md)
- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md)
- [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md)
- [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md)
- [evidence/literature.md](../evidence/literature.md)
- [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md)
- [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md)
- [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md)
- [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md)
- [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md)
- [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md)
- [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md)
- [evidence/lraulin-planner.md](../evidence/lraulin-planner.md)
- [evidence/universaltill-universal-till.md](../evidence/universaltill-universal-till.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md)
- [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md)
- [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md)
- [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md)
- [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md)
- [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md)
- [evidence/rue-language-rue.md](../evidence/rue-language-rue.md)
- [evidence/smsharma-clax.md](../evidence/smsharma-clax.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md)
- [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md)
- [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md)
- [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/methods/superpowers.md](../evidence/methods/superpowers.md)
- [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md)
- [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)

## Notes

[^1]: storytold/vectorcraft, https://github.com/storytold/vectorcraft/pull/9808; 62 non-merge commits from `40bd6a8811` (2026-11-13) to `dc74e4ed42` (2026-12-04) whose subjects name File › Revert, File > Revert, File Revert, after Revert or before Revert; `AGENTS.md` line 69 (the L6 quote), `xtask/src/layers.rs` and `docs/architecture.md` at HEAD `3b9b9682ff`; layering checked since `8cd8f8f8a7` (2026-09-30); six craft-libs cutovers reverted on 2026-11-19 (`bd23b310ef` and siblings); see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^2]: Runfusion/Fusion, https://github.com/Runfusion/Fusion/pull/2566; "Fix the Invariant, Not the Repro" with `## Surface Enumeration` (`65ddb4d4f`, FN-5893; `AGENTS.md`@eaa4917 l.207–218); see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^3]: peterjpitcher/the-anchor-management-tools, `CLAUDE.md`@65bafddf7 l.52; `a56a27617` (2026-06-25); `.github/workflows/counterpart-check.yml` l.3-6 (from `847c131b4`, 2026-11-06); ownership map rule `CLAUDE.md`@57536090e l.11-17; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^4]: storytold/craft-libs, `CHANGELOG.md` lines 7-9 (after PR #5715, https://github.com/storytold/craft-libs/pull/5715); `crates/design-lint/src/exceptions.rs` lines 1-20; "No app code" in `AGENTS.md` from `3a791fdc41` (2026-10-09), shared rule 9 from `8048f8ef92` (2026-11-20); `design/exceptions/<crate>/*.toml`; `crates/design-lint/README.md` lines 150-175, at HEAD `f5bc55e24f`; see [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md). storytold/photocraft, P5 cost ("low for the mechanical checks; placement findings add follow-up issues"); see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^5]: Dicklesworthstone/frankensqlite, `crates/fsqlite-core/src/connection.rs` sizes by `git ls-tree -l` at month ends to HEAD `4e60330dd355a4a04aaaebb9f7b165acc9e37be5`, and 11,212,258 bytes at the plan's commit `f5577639a`; `docs/progress/bd-oxw4d-connection-decomposition-plan.md` (`f5577639a`, 2026-08-18); see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^6]: spec-kitty/spec-kitty, wayfinder reconnaissance report (`docs/reports/wayfinder-reconnaissance/2026-11-28/`), findings F-B1-010, F-B1-013 and A.2 H03; `AGENTS.md` lines 315-335 ("Modularity SSOT") and "Terminology Canon"; `docs/reports/architecture-recovery-assessment/2026-11-28/00-mandate-and-rulings.md` ("The class of problem"); `20-closure.md` decisions 11-12, at HEAD `e596bfd7f7`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^7]: tsz-org/tsz, `bbbbfa9909` (2026-04-30, `.claude/CLAUDE.md`); fixture-identity guard from `369e8158a3` (2026-04-22), moved into `scripts/arch/arch_guard_policy.toml` by `2f5a4765dd` (2026-05-18); `a0b1263c78` (2026-08-02); `.github/ISSUE_TEMPLATE/project-direction.yml`; `.claude/CLAUDE.md`:55-56 and `scripts/arch/arch_guard_file_limits.py` at HEAD `0b4641ac285f5991a3e805e395e7e4f9ef71f90e`; rewrite plan `refs/pull/17847/head:docs/plan/ROADMAP.md`; sampled PRs #13500, #15000, #16500, #17837; owner-layer and adjacent-case requirements added in `1f317e570a` (2026-05-13, "docs: require generalized fixes in agent guidance"); adjacent-cases rule `.claude/CLAUDE.md` lines 157-158 and https://github.com/tsz-org/tsz/pull/17837 ("25/25 cases match"); see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^8]: sirixdb/sirix, `docs/DEVELOPMENT.md` lines 422-425 and `docs/postmortems/TEMPLATE.md`, at HEAD `9ec118beb`; postmortems from `8c80e9af6` (2026-11-14), 205 Markdown files outside `docs/postmortems/evidence/` at HEAD (204 postmortems plus `TEMPLATE.md`); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^9]: singlepagestartup/singlepagestartup, `353c15ea98` (2026-09-21); `tools/agents/code-placement.mjs`; AGENTS.md key rules, at HEAD `3b66bab1a5`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^10]: graphty-org/graphty-monorepo, root `CLAUDE.md` "Architectural Principles" at HEAD `5b94799509190adac408d83f2e042de873bc60f9`; `graphty/CLAUDE.md` "graphty-element Feedback" (2026-09-19 audit); `tools/check-special-layers.mjs` and `graphty/special-layers-baseline.json` (103 rows at `e44fdb805b` and 79 at `f25fc77945`, both 2026-11-06, to 13 at `c41b41468c` on 2026-12-07); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^11]: 2389-research/orrery, `CLAUDE.md` "Project Structure" and `orchestrator/tests/test_schema_mirror.py` at HEAD `333fd14e559a9eb394ac4bf673d810b194940c47`; route count from `orchestrator/src/routes/` (23 modules besides `__init__.py`); see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^12]: kenn-io/msgvault, https://github.com/kenn-io/msgvault/issues/1002 (PRs #1013, #1015–#1018, #1145, #1204); checklist rule `f5ce8b38` (2026-11-12), `AGENTS.md` line 54; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^13]: Hexalith/Hexalith.EventStore, `_bmad-output/implementation-artifacts/epic-3-retro-2026-09-07.md` lines 254-272, 605-607; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^14]: jasperfordesq-ai/Project-NEXUS, `AGENTS.md` lines 156–170 (environments); `CLAUDE.md` line 149, at HEAD `7c62a34dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^15]: climate-federation/legoESM, `CLAUDE.md` Hidden-choices list, "ABSOLUTE RULE — no unasked choices" and "Attribution Gates"; `.claude/skills/oracle-fidelity/SKILL.md` (frozen since 2026-09-06); `.claude/ralph_dino_fidelity_to_bar_task.md` lines 46-47 (the execution-order walk), at HEAD `785d4851f0`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^16]: Ghimire and Damian, "Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code", arXiv 2611.29916 (verified); see [evidence/literature.md](../evidence/literature.md), study 4.
[^17]: storytold organisation, shared rules 9 and 10 (filmcraft `AGENTS.md`@70dbfce2 lines 24-25); https://github.com/storytold/photocraft/issues/21642; craft-libs at 13,054 non-merge commits; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md). storytold/wordcraft, https://github.com/storytold/wordcraft/pull/8978; epic #7671 "How fixes land"; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^18]: PIsberg/llm-fw, `docs/ARCHITECTURE.md` lines 426-483 at HEAD `c50382bd`; `PLAN.md` deleted in `e18627f3` (2026-05-31); see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^19]: storytold/craft-repo-status-app, `5bdc9aa` (2026-11-01), `88abc86` (2026-11-02); see [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md).
[^20]: gematik/zero-lab, `rust/Justfile:419-431`, `go/Justfile:111-122`; map added `7a9bd3ec` (2026-11-25); `docs/conventions/agents.md:23-27`; commit 257bac9e; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^21]: MrLesk/Backlog.md, `groma/` and `.github/workflows/architecture.yml` (from `6b3f5258`, 2026-10-07); Actions runs for `38e220d1` through `b52fc8b4`; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^22]: skyoxu/lastking, `check-directory-boundaries` (Project Health); spot check `grep -rln 'using Godot\|Godot\.' Game.Core` at HEAD `704880b6881bffb896ed4779d59bb36311041a2a`; see [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md).
[^23]: gastownhall/beads, `.golangci.yml` l.26-90; `engdocs/PROJECT_CHARTER.md` (l.59-74 for the exception); `CONTRIBUTING_PR_GUIDELINES.md` l.11-13; `.github/ISSUE_TEMPLATE/bug_report.yml` l.19; `NEWSLETTER.md` v0.62.0; `2137693da`; at HEAD `b9fabb298`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^24]: AntaresAndBharani/crosstrainingapp, `.agents/rules/01_stack_and_architecture.md`; https://github.com/AntaresAndBharani/crosstrainingapp/issues/755; grep of the data package at HEAD `56c47656c4eda5194f6f914d3784fd52ce2f1a25`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^25]: lraulin/planner, `agent-os/standards/development/clean-code.md`:13-45; `src/components/houses/HouseDrawer.tsx:29`, at HEAD `9f29b44c`; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^26]: universaltill/universal-till, `CLAUDE.md` line 136, `scripts/ci/core-neutral-allowlist.txt` header and `scripts/ci/guard-core-neutral.sh` (from `64a917ec6`, 2026-09-26) at HEAD `52e6a0c99`; `deadcode-baseline.txt` and `guard-deadcode-baseline-growth.sh`; see [evidence/universaltill-universal-till.md](../evidence/universaltill-universal-till.md).
[^27]: storytold/autocraft, `bd57674e5` (2026-11-03), `df653e52b` (2026-11-04); README.md line 49; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^28]: aqm857886159/Nomi, rule R33 (`d25cbb7fb`, 2026-09-22); `docs/engineering/concept-owners/*.json`; `scripts/door-map.mjs`; `docs/audit/2026-10-01-gate-ledger.md`@af44312; `docs/engineering/active-lanes.md`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^29]: elie222/rakazo, `814ddcb0f` (#5165); 7a86f99d0, 72563c96d, 5dc5c7465, 8aa0f7875, 56f1977bb, d8ff063be; `scripts/checks/import-boundaries.test.mjs`; `no-vendor-names-outside-adapters` at HEAD `c3678c9140e908dced442f442464a5536de23da6`; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^30]: HadrienT/quant-modeling, `web/tests/discipline.test.ts` (from `5cf4a6a`, 2026-09-08); CLAUDE.md C++ invariant and "Neighboring repositories"; `scripts/test_affected.py`, at HEAD `d4a61f3`; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^31]: saurabhav88/EnviousWispr, `Tests/EnviousWisprTests/Architecture/` (from 74af4106); plan template v1.23 §3b; 308854fa; settings map `reference/settings-map.md/.json` and `scripts/settings-map/` (from 465dcada, 2026-10-07; 8,156 lines; 146 commits), at HEAD `93ef0e2b`; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^32]: Dicklesworthstone/beads_viewer, `AGENTS.md`@HEAD lines 134-145; `pkg/ui/model.go` at HEAD `4bd0957a7f173c48fc19a906250ebf790dbc4501`; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^33]: gastownhall/gastown, `CONTRIBUTING.md`@94cc8228 ("Zero Framework Cognition"); `internal/config/operational.go:76`; `git log -i -E --grep='ZFC|zero framework'` (96 commits); `3812c2bb` / https://github.com/gastownhall/gastown/pull/1824; `polecat.md.tmpl` line 209; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^34]: Aider-AI/aider, `290500ae1` (2024-10-25); `a84893387` (2024-11-07); `git log -G'(#|//) ?ai[ ,:].*!$|(#|//).* ai!$'` count of `ai!` lines (341 commits, last 2025-04-20); `aider/resources/model-settings.yml` (3128 lines, 357 model entries; 149 commits) and `aider/coders/base_prompts.py` lines 12-20, `CONTRIBUTING.md` (no architecture or boundary section), `overeager: true` from `0fd08fe66` (2025-03-22) and `ec3470cc6` (2026-03-03), at HEAD `5dc9490bb35f9729ef2c95d00a19ccd30c26339c`; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^35]: wdcossey/Avonic, `docs/PROCESS.md` l.40 (from https://github.com/wdcossey/Avonic/pull/294) and `CLAUDE.md` rule 5 (l.424), at HEAD `ce85e1b2`; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^36]: TeFuirnever/Murmur, lesson L5 (2026-07-29) and AGENTS.md Prohibited rule 5; settings schema single source (#403, 2026-09-26), at HEAD `f742a1de6272cec3e887c8494b415fe9ed0a737d`; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^37]: exponential-im/exponential, `dev-docs/AGENT_QUALITY.md` (`63018d8d`, PR #1190) and lines 7-9 (the `woody.spider` incident, ticket 957); https://github.com/exponential-im/exponential/pull/1184 and the Mastra repository PR for the missing `workspaceId`; `contracts/agent-procedures.json` (from `41989969`) and `CLAUDE.md` line 445; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^38]: Kiro-style specs, gotalab/cc-sdd `tools/cc-sdd/templates/agents/claude-code-skills/skills/kiro-impl/SKILL.md` lines 258-260; see [evidence/methods/kiro-specs.md](../evidence/methods/kiro-specs.md).
[^39]: youngbryan97/aura, `OWNERSHIP.md` line 12; `docs/AURA_1_0_MASTER_TODO.md` lines 114-116; `ARCHITECTURE_ASSESSMENT_AUG2026.md` line 53, at HEAD `90ccd8a7e`; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^40]: ghuntley/cursed, `PROMPT.md` from `77ef57a`; `src-zig/` and `cursed_compiler_main.zig`@ecda33d line 11; see [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md).
[^41]: zudolab/zudo-doc, `CLAUDE.md`:193-216 at HEAD `6cf0254fb1ab66de4856de6656e365fa1a83861d`; `fd2124ba1` (2026-08-02); see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^42]: rue-language/rue, `AGENTS.md`:133-134 at HEAD `c07cbdf74`; `dca7dd984`, https://github.com/rue-language/rue/pull/900; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^43]: smsharma/clax, `CLAUDE.md` lines 158-159 at HEAD `59196ba9cc01b09d6d3dd20c9a88004724e0c565`; PR #24 and PR #25; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^44]: voonhous/crforge, `conformance/README.md` lines 31-39 at HEAD `ae8017e6`; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^45]: hatter6822/seLe4n, REGISTERED_DEBT table A row 1 and §A; `scripts/pre-commit-lean-build.sh` (from `c597d91f4`, 2026-03-19) and `CLAUDE.md` line 135; `check_compiled_reach.py`, at HEAD `8afa66a53`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^46]: ruvnet/ruflo, LEDGER rows 2026-11-25 and 2026-12-05; https://github.com/ruvnet/ruflo/pull/5281; see [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md).
[^47]: uzh-bf/klicker-uzh, `CONTEXT.md` (`3ff732d59`, 2026-08-22); `git show 9f38b4e9a^:docs/index.md`; see [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md).
[^48]: FHFHockey-dev/fhfhockey.com, `tasks/artifacts/forge-projection-audit-2026-11-16/TRIAGE.md` (owner observations; "Cause (evidence)" table; "C1"), `blind/AUDIT.md`, `CHEF-VERIFICATION.md`; diary `tasks/diaries/2026-11-16-claude-forge-projection-audit.md`; PRs #455, #457, #458, #460 and https://github.com/FHFHockey-dev/fhfhockey.com/pull/459; release #432 (`e1ab46318`) and `FIX-SPRINT-DEBRIEF.md`; "producer closure" commit subjects to HEAD `40e8ce1d9` (2026-12-05); see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^49]: rvdbreemen/OTGW-firmware, `graphify-out/` (`2f7f4688`); `CLAUDE.md:180` at HEAD `56548a58`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^50]: kunchenguid/no-mistakes, VISION; https://github.com/kunchenguid/no-mistakes/issues/1390#issuecomment-6072486211; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^51]: Superpowers, writing-plans "File Structure" section at `22f0b463`; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^52]: nick-boey/Homespun, CONSTITUTION §II and the CLAUDE.md slice tree; Spec Kit's `projects` spec on cross-slice leakage (A-3 `PullSyncButton`, `specs/projects/spec.md` read at `17d5228a~1`); see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
