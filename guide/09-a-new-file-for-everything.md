# There is a new document for everything

This chapter is about volume: agents write plans, reports, handoffs and evidence faster than anyone reads them, and nobody can say which document to open first. "Sprawl" here means growth in the number or length of documents beyond what anyone reads. Whether a document is still true is chapter [08](08-documents-drift-from-code.md); the instruction file is [10](10-instructions-keep-growing.md); lists of deferred work are [03](03-deferred-things-vanish.md).

## How to recognise it

- **The counts run into thousands.** bobmatnyc/claude-mpm added 3,431 markdown files over its history and deleted 2,555.[^1] climate-federation/legoESM went from 23 markdown files at the end of March to 2,480 at the end of November.[^2] spec-kitty/spec-kitty added 7,974 markdown files in 2026-07 alone, and holds 2.82 M lines of per-mission records beside 530 k lines of product source.[^3] In FHFHockey-dev/fhfhockey.com, `tasks/` is 10,317 of the 16,478 tracked files.[^4]
- **Several places answer "where do we stand", and they disagree.** storytold/craft-anything keeps status in five places that disagree.[^5] wdcossey/Avonic gives its parallel agents a precedence rule instead: "PROCESS wins."[^6]
- **A cleanup, then the same folder full again a few weeks later.**
- **Files too long to open.** storytold/wordcraft's ROADMAP grew from 7,392 bytes to 444,930. In its `docs/gaps.md`, the ranked table agents are told to "pick from the top" begins at line 103, under dozens of per-PR "update" banners.[^7] voonhous/crforge has only 23 markdown files, but its assumptions ledger is 1,730 lines and 217 KB.[^8]
- **Things you might hear yourself say:** "I keep writing new docs." "Every task leaves a new markdown file behind." "We cleaned up the docs folder and it filled up again." "Which of these is the current one?"

A few repositories show almost none of this. Aider-AI/aider added no markdown file in 2026 and has never committed the model's working notes; early stray files were deleted the same day.[^9] jeffreyp/goread2 has 22 markdown files, 6 of them new since 2026-07.[^10] storytold/craft-repo-status-app has two markdown files, and storytold/craft-wiki keeps one README for maintainers and no plan files.[^11] In all of them the model's working notes never enter the tree. They are also smaller or simpler projects, so practice and project shape cannot be separated here (Inferred).

## Why it happens

1. **The process creates files per unit of work.** In AntaresAndBharani/crosstrainingapp, Spec Kit wrote a folder per feature with a spec, plan, research, data model, contract, quickstart, tasks and checklists; `specs/` reached 20,218 lines against 70,804 lines of app code.[^12] singlepagestartup/singlepagestartup produces up to six documents per issue.[^13] The GSD method writes about 15 kinds of file per phase.[^14] In claude-mpm, the reader infers the cause is one routing line: write `{docs_path}/{topic}-{date}.md` when there is no ticket.[^1]
2. **Agents write reports and summaries unless stopped.** EmpiricaAI/empirica restated its policy because of "the recurring issue of AIs creating unsolicited documentation".[^15] peterjpitcher/the-anchor-management-tools had 40 markdown files at its root, such as `eslint-fixes-agent-a.md`, before a purge.[^16]
3. **Evidence rules ask for a record of every step.** The legoESM reader's inference: "The sprawl is the audit trail the epistemic rules demand (pre-register, receipt, cite)"; there are 637 `PREREG_` files.[^2] ZeromatterOSS/slug holds 795 JSON receipts.[^17]
4. **Records are written once and never retired.** In smsharma/clax, 11 of 31 markdown files have exactly one commit.[^18] Two verified studies find the same at scale: "Most plan files ( n=78 ) appeared in one single commit", and "81.5% of spec files have a single recorded commit".[^19]
5. **Tools and later sessions recreate what was moved or deleted.** Dicklesworthstone/beads_viewer's `UPGRADE_LOG.md` was re-created at the root two weeks after it was moved, and both copies are still maintained.[^20] In gastownhall/gastown, agents re-added five documents within four days of a condensation.[^21] claude-mpm's deleted archive came back.[^1]
6. **Old regimes leave their folders behind.** the-anchor-management-tools has used eight homes for specs and plans over time, from root `*_SUMMARY.md` files to an `Obsidian/` folder.[^16] uzh-bf/klicker-uzh has four abandoned subfolder conventions in `project/`.[^22] universaltill/universal-till keeps three generations of guidance side by side.[^23] This is idea I11 in [01](01-underlying-ideas.md): practices stop, and their files keep asserting old state.
7. **A rule against one form pushes content into another.** In ghuntley/cursed, after "DO NOT PLACE STATUS REPORT UPDATES INTO @AGENT.md", root markdown files went from 156 to 262 to 613 in a month (Inferred from timing).[^24] pmatos/jsse's byte cap per file "adds files rather than consolidating them".[^25] A verified study saw the same with instruction text: "Total rule text did not shrink when the cap came in".[^19]
8. **Agents write faster than people read.** Evidence readers inferred that "A human cannot read the docs, the skills or the triage stream end to end; only agents can" (kunchenguid/no-mistakes) and "Nobody can read this" (legoESM).[^26][^2] Past some volume, documentation is written for agents only; this is an inference, not a measurement.

Taken together, the families below suggest that sprawl is conserved unless its source changes (Inferred). Cutting the files leaves the producer running, and blocking one form moves the volume into another. That is idea I7 in [01](01-underlying-ideas.md).

## What people do about it

The families run from the commonest reaction (cutting back) to changes at the source, then to structure.

### Purges and archives, with and without a change at the source

**The idea.** Delete stale documents in bulk, merge overlapping ones, or move finished material to an archive, and rely on git history as the record. This is the most common response in the sample.

**The case: claude-mpm.** The number of files under `docs/` went 176 (2025-07-31), 733 (2025-09-30), 21 (2025-10-29), 379 (2025-12-07), 152 (2025-12-09) and 487 (2026-06-30, unchanged at HEAD).[^1] Each drop was a purge with its own commit:

- `61fd4f228` (2025-10-28): "Aggressive pruning: 364 files → 13 files (97% reduction)… Documentation: 159,578 lines → 4,313 lines";
- `2d596b625` (2025-12-08): "Remove 200+ obsolete research, implementation, and QA reports", 238 markdown files deleted in one commit;
- `e03ced779` (2026-01-07): "comprehensive documentation restructure and cleanup".

The archive went the same way. `33bdb1c4c` (2025-10-22) removed `docs/_archive/` (1.3 MB, 151 files) because "Archive content is historical and redundant with git history". The folder came back and holds 195 files at HEAD, in dated sub-folders. Recorded costs: commits too large to review, and an archive deletion backed up only to `/tmp`. One source change did stick: agent research output was gitignored on 2025-12-08 (`7c1781059`), and of 139 `docs/research` files ever added, one remains. The routing line that writes dated files was not changed, and `docs/` regrew.[^1]

**Elsewhere.** gastown's `dbd99f4c` cut the docs from 10,882 lines to 280. They stood at 24,598 lines at HEAD, and the README went from 268 to 842 lines. Its reader: each sweep "is a large diff that nobody can review line by line".[^21] tsz-org/tsz went from 49 tracked markdown files to 272, down to 33, back up to 169.[^27] In hatter6822/seLe4n an owner-requested cut (`44c8c7716`) took live markdown from 81,934 lines to 47,186; it was 59,878 at HEAD, and an earlier September cut had been undone within a month.[^28] On 2026-10-25 fhfhockey moved 12,601 historical files out of the checkout to an off-repository archive with a manifest and a dry-run restore script. The two figures for that pass count different things: 12,601 files left the working checkout, and 7,649 task paths were dropped from git tracking (`1ee5127dc`, `25cb5dec`). `tasks/` regrew past its pre-archive size within a month.[^4]

**Where it held.** Two repositories kept volume down after a sweep; both also changed what gets written. goread2 consolidated its root documents (`9c17a1b7`, `2c7ececd`) and banned planning documents from the repository ("Do NOT create planning or design documents … in the repo root"); it has had 6 new markdown files since 2026-07.[^10] Smana/cloud-native-ref deleted 42 AI design, plan and runbook files and moved that work to another repository (`183213359`, 2026-10-16). Markdown files added per month went 152, 87, 72, then 2 in 2026-11.[^29] The windows are short: about five months for goread2 and one month for cloud-native-ref.

**What it costs.** Purges are diffs nobody reads. They also delete by mistake: fhfhockey archived an audit report "by size by mistake" and had to restore it (`b296d52af`).[^4] youngbryan97/aura condensed 162 files (−5,203 lines) and reverted it 29 minutes later, with no stated reason (`72962278e`, `e016bb676`).[^30]

**When it fails or does not apply.** It fails when the producing process is unchanged: then purges recur on a cycle of weeks (claude-mpm, gastown, tsz, seLe4n, fhfhockey). It does not apply where rules forbid deletion (Dicklesworthstone/asupersync's RULE 1), or where the project's rules require the record (legoESM).[^31][^2] The trade-off between pruning and keeping is the one framed in [03](03-deferred-things-vanish.md): bulk removal without reasons recreates loss, and removal that records a reason and a target is the one form shown to keep the record.

### Prose bans on new files, and checks on document shape

**The idea.** Tell agents not to create documents unless asked, or have a script fail when a document has a forbidden name, sits in a forbidden place, is missing from an index or is too large.

**Prose bans.** ruvnet/ruflo's CLAUDE.md says "NEVER proactively create documentation files (*.md) or README files unless explicitly requested". The repository added 293 markdown files in 2026-10 with that line in place.[^32] fhfhockey's rule allows "at most one new documentation markdown file" per task list; 2,603 markdown files were added in November.[^4] The clearest partial success is asupersync's freeze: no new process artefact "unless the item names the feature they gate, their consumer, the observed defect class, and their deletion condition". No artefact JSON was added after Sep 4, but nothing was deleted, and markdown files still went from 1,128 to 1,165 between Oct 1 and Dec 9.[^31]

**Checks.** jasperfordesq-ai/Project-NEXUS's `check-docs-hygiene.mjs` blocks directories such as `plans` and `handoffs`, file names such as `report` or `scratch`, unindexed pages, and root markdown outside an allow-list.[^33] Hexalith/Hexalith.EventStore's `check-committed-files.sh` rejects evidence folders and files over 1 MiB.[^34] klicker-uzh's `check-removed-doc-artifacts.mjs` fails if its removed index and log files reappear.[^22] All are in use at HEAD. Each holds exactly what it names (idea I3 in [01](01-underlying-ideas.md)). slug's allowlist admits all of `slug-v2-subplans/**`, and that directory grew from about 20 files to 824.[^17] NEXUS's check covers `docs/` only, so imported sub-trees keep dated handoffs in public.[^33]

**Cost, and when it fails.** A check and its exceptions need upkeep; prose is cheap but grows the instruction file ([10](10-instructions-keep-growing.md)). Prose bans failed wherever they opposed agents' default behaviour at volume (ruflo, fhfhockey). Checks fail where sprawl takes a form they do not name. A verified study agrees on the narrow point: "For any invariant that can be written in code, a deterministic pre-commit check therefore remains the only reliable defence."[^19]

### Working files retired at a routine event

**The idea.** Tie deletion to an event that happens anyway (a merge, a release) instead of a remembered sweep.

**In repositories.** kenn-io/msgvault deletes its changelog fragments at release (`make changelog-release`) and removed method planning files three times.[^35] zudolab/zudo-doc's `_temp-resource/` is "Temporary — delete the topic subdir when the delegated work merges"; one large scratch folder was first moved into `docs/findings/` and then deleted (`22c9bc5a2`).[^36] universal-till's per-card phase notes in `docs/wip/` (738 lines for one card) were deleted by the commit that finished the card.[^23]

**Over time.** It lapsed where it depended on someone remembering. singlepagestartup's rule says progress files are deleted after merge; there is one such deletion (`6395fe386a`), and 58 of 61 issue-numbered handoff files at HEAD belong to closed issues.[^13] fhfhockey's diaries are to be deleted "only when its job or task is done"; of 642 diary paths ever, 485 are still there.[^4] Even the scripted form slips when the event is skipped: msgvault tagged v0.27.0 with no changelog section and 154 fragments still waiting.[^35]

**What it costs.** Deletion can remove the only copy. The Superpowers method deletes its workspace at the end ("the git history is the record now"), and a user reported: "Finish deletes the only record of deferred findings".[^37] It does not apply when the file holds deferred items or rulings with no other home ([03](03-deferred-things-vanish.md)); zudo-doc's move-before-delete step is the counter-practice.

### Working notes kept out of the shared tree

**The idea.** Plans, transcripts, scratch and evidence go somewhere other than the tracked tree: a gitignored folder, an orphan branch, another repository, or the pull-request body.

**In repositories.** Project-NEXUS: "Do not write routine prompts, plans, handoffs, audit dumps, generated reports … into `docs/` … Put local task output in `.local-docs-archive/`."[^33] saurabhav88/EnviousWispr gitignored `docs/` (`5c11361f`, 137 files); 153 of the 167 plan files cited in commit messages are untracked.[^38] no-mistakes moved committed pipeline evidence (125 files) to an orphan branch (`89152aaf`).[^26] universal-till keeps its tracker, decisions and specs in a private repository.[^23]

**Over time.** Mostly kept. Two moved the other way. storytold/vectorcraft's local `plan/STATUS.md` began as "Start every session here", was demoted to "local session notes, may lag the ROADMAP", then to "data, not instructions"; its reader infers that other contributors and agents could not see it.[^39] Escherbridge/fractalengine untracked its QA register five days after starting to track it (`accda61`), while a skill still names those files "the canonical contract".[^40]

**What it costs.** NEXUS's own reader: private scratch is "unbounded and invisible to a fresh clone".[^33] EnviousWispr's `.gitignore` has taken 126 commits and carries 189 re-include lines.[^38] Of universal-till, its reader writes that anyone without access to the private repository "sees only completed work".[^23]

**When it fails.** Several contributors or agents need the same state (vectorcraft, fractalengine), or deferred items and decisions live only in the private notes. This is the in-the-tree-or-out trade-off from [01](01-underlying-ideas.md): out of the tree, the repository gets quieter, and other people and agents can no longer read or check what moved. Chapters 02, 03, 06 and 17 state it for their own objects.

### Work items in a tracker, not in markdown

**The idea.** Tasks, follow-ups, handoffs and gaps go into an issue tracker, not into TODO, plan or handoff files.

**In repositories.** HadrienT/quant-modeling has had "**Never** a markdown handoff file between sessions. A task that outlives the session is an issue" since its first CLAUDE.md (`f7e0c70`).[^41] gastown deleted a `docs/issues/` directory because it "belongs in beads tracker" (`2c88b57f`).[^21] gematik/zero-lab: "Gaps are backlog tasks, not lists in these documents."[^42]

**Over time.** Markdown growth slowed, and the volume moved into the tracker. In storytold/photocraft new markdown files fell to 17 and then 2 a month after status and specs moved to GitHub issues, but there are now 182 epic issues.[^43] zero-lab has 502 of its 633 markdown files in `backlog/`; its reader calls them "the sprawl, by design".[^42]

**Cost, and when it does not apply.** Someone has to groom the tracker, and design and research are not work items. See [03](03-deferred-things-vanish.md) and [16](16-packaged-methods-and-practice.md).

### One named home per kind of content and per fact

**The idea.** Write down where each kind of content lives (user docs, rules, decisions, status, plans, lessons), and give each fact one home that other pages point to.

**In repositories.** msgvault's docs guide gives every fact an owning page: "Update that section instead of appending a running implementation diary … Indexes should route readers, not repeat implementation status."[^35] seLe4n: "One canonical home per topic", with an ownership map.[^28] no-mistakes: "One owner per fact".[^26] klicker-uzh: "User-facing documentation belongs in `apps/docs`, procedures belong in `.agents/skills/`, task plans and reviews belong in `project/`, and change history belongs in Git."[^22]

**Over time.** A map decides where a page goes, not how many pages exist. no-mistakes' docs grew from 102,683 bytes (Apr 30) to 896,031 bytes at HEAD under its map.[^26] kunchenguid/firstmate has a machine-checked audience inventory, and its markdown files went from 5 to 136.[^44] In klicker-uzh the curated `docs/` stayed at 15 area guides, while `project/` grew to 317 files that are never pruned.[^22] Status keeps escaping the map: Avonic and craft-anything both have maps and still hold status in several places.[^6][^5]

**Cost and limits.** Writing and keeping the map. It reduces contradictions, not volume (idea I5 in [01](01-underlying-ideas.md)). It held best for durable reference and user documentation (goread2, klicker-uzh's `docs/`, Aider; Inferred).

### One entry point, checked mechanically, or none

**The idea.** Keep one index or map that lists every document and its role. In stronger versions a script fails when a document is missing from it.

**In repositories.** PIsberg/llm-fw requires a `docs/README.md` row for every new document: "An unindexed document is one nobody finds."[^45] jlevy/squares keeps a document map of 151 entries; `check_documentation` enforces coverage and that "a project document sits where its kind says" (`136b0160b4`).[^46]

**Over time.** Hand-kept indexes fall behind when files arrive in bursts. TeFuirnever/Murmur's research index stopped on 2026-07-25 listing 11 files; the folder reached 50.[^47] Generated ones go stale when nothing runs the generator. tsz's inventory "proves that every repository file path is mentioned", yet 808 of 6,470 tracked files are missing, and its coverage checker is in no workflow.[^27]

**The opposite view.** klicker-uzh bans central indexes: its index and log paths "are intentionally absent and must never be created or restored because they duplicate directory discovery and Git history", and a script enforces it. Six days after removing a hand-kept ADR index, an ADR index was created again (`c8411c567`).[^22] Search has its own cost when copies exist: in lraulin/planner, "any grep over agent-os/specs returned the standard 33 times before it returned the spec that discussed it".[^48]

**Cost, and when it fails or does not apply.** An index is one more document to keep in step, and a check on it can cost more than it catches. aqm857886159/Nomi made three documentation gates, its docs-index check among them, warn instead of block on 2026-10-01, after an audit found they caused 63 of 226 failed runs and 30 commits on main that existed only to pass them. The bot pull request that adds the missing index rows has been open since 2026-11-04 with 429 files.[^49] klicker-uzh removed its indexes because they "create recurring merge conflicts" between parallel branches; its reader notes that the ban also left no single "where are we" view.[^22] The family does not apply where a project has decided, as klicker-uzh has, that directory layout and git history are the index. msgvault draws a narrower limit: the index of its engineering records "must not become a second implementation-status catalog", and indexes "should route readers, not repeat implementation status".[^35]

### Records marked as records (brief)

Plans, audits and handoffs are records, true on their date. Marking them keeps them from being read as current. graphty-org/graphty-monorepo put `Status: historical record` banners on 57 files instead of moving them, "so no link breaks".[^50] Marking does not reduce the count; cloud-native-ref's reader notes that frozen dated artefacts keep "each file honest but multiplies files".[^29] Banners also need upkeep: Project-NEXUS's 2026-10-25 audit prepended the same two dated banners to 30 files, and some pages now carry two "Last reviewed" lines.[^33] Marking fails when live material sits in the place marked as history. Dicklesworthstone/mcp_agent_mail_rust's `docs/INDEX.md` declares `docs/planning/` historical, yet its running reality-check log, `docs/planning/BRIDGE_PLAN_2026-09-01.md`, lives there with 268 commits and was last changed on 2026-12-07.[^51] It does nothing where no marker is written: llm-fw's plans and specs from May to July sit beside the live ones with no "superseded" or "done" marker.[^45] Chapter [08](08-documents-drift-from-code.md) covers records and current documents in full.

### A few living files with bounded growth, and fragments

**The idea.** Keep a few living documents edited in place and bound their growth by splitting, caps or rollover. Or the reverse: one small file per item (a per-item fragment), joined into a view when needed.

**In repositories.** Unbounded living files grew steeply. craft-anything's ROADMAP went from 708 to 4,653 lines in five weeks. Its rule to move finished lines to `roadmap-history.md` at each release lapsed after 2026-11-10, across four releases.[^5] williamblair333/Uncle-J-s-Refinery's `HANDOFF.md` is 7,482 lines and 651 KB, appended constantly and never pruned since May.[^52] Bounding held where someone split on a trigger. crforge split a 2,831-line, 332 KB page into three "word for word" (`5c93378e`).[^8] llm-fw cut its README from 1,761 to 505 lines into 15 guides (`6fcc2fed`), and a test holds its CHANGELOG under a size ceiling, now at 96% of it.[^45]

**Fragments.** storytold's RFC-0044 raises the file count on purpose: "These are not a log. A log only grows. A gap or a parity row has a state that changes, so the fragment is the item, not the change."[^53] The fragment RFCs (0017 and 0044) were decided but not implemented in the apps sampled.[^53] Where fragments exist, they pile up when nothing joins them. Uncle-J has 22 handoff fragments not yet compiled.[^52] vectorcraft's 9 progress fragments were never joined into its ROADMAP.[^39] Fragments as a fix for merge conflicts on shared files are covered in [12](12-work-badly-sized-or-handed-out.md) (idea I9).

**Cost, and when it fails.** Long files push the current part out of sight (wordcraft's table at line 103). Fragments need a joiner that actually runs.

### Reference, don't copy

**The idea.** Keep one copy of a block of text and point to it.

**In repositories.** planner replaced inlined standards in 33 specs with references and a pinned commit (`cf70698c`); the copies had been "3.05 MB ... 54% of all spec markdown".[^48] no-mistakes' 2026-07-10 consolidation (#446) made guides link to reference pages, with 494 deletions against 145 insertions.[^26] Avonic cut a roadmap table that "copied CLAUDE.md's Components table" (`6e61f362`).[^6]

**Over time, cost, limits.** Pointer files stay in use, but copies come back when agents write the same status into several documents at once. The cost is one more hop for the reader, and pinned references need updating. Copies of instructions are in [10](10-instructions-keep-growing.md), of code in [11](11-which-part-does-this-belong-to.md).

## Where the evidence disagrees or is thin

- **Public or private working files.** storytold moved from private plans to committed ones: wordcraft's private plan as session start was dropped, because "Instructions must be readable by everyone. No notes about one machine, and no links to files a reader cannot open."[^7] The research-plan-implement method designed `thoughts/` to be kept out of the code repository, and the adopters checked commit it anyway.[^54] The Roo memory-bank author keeps banks gitignored, while most adopters commit them.[^55] NEXUS and EnviousWispr went private (above). One reading is that the split follows audience: projects with many contributors publish, and single owners with private context hide (Inferred). The evidence settles neither side.
- **Delete or keep.** claude-mpm deletes and calls its archive "redundant with git history"; jsse deleted its plans because "git history preserves the originals if needed".[^1][^25] aura and graphty keep and mark.[^30][^50] rvdbreemen/OTGW-firmware's "Nothing is lost" sits in between: an archive tag before deletes, and stubs at paths that published notes cite.[^56] Deletion has lost information (Superpowers #2253, fhfhockey `b296d52af`), and keeping has produced unreadable volume (legoESM).[^37][^4][^2] The framing is the one in [03](03-deferred-things-vanish.md).
- **Index or no index.** llm-fw, squares and NEXUS enforce indexes; klicker-uzh forbids them.[^45][^46][^33][^22] msgvault's line, that indexes "route readers, not repeat implementation status", suggests the argument is about what an index carries (Inferred).[^35]
- **Many short files or a few long ones.** These are two forms of one problem, and repositories trade one for the other. storytold holds both positions inside one organisation: fragments are decided, while wordcraft and vectorcraft still keep a few very long files.[^53][^7][^39]
- **Does a single place to look exist?** Several repositories declare one. No repository in the sample shows a declared single place for status that stayed single over months (Inferred).
- **Agents reading the wrong file** is asserted far more often than shown. About six concrete incidents exist, each seen once: for example, gastownhall/beads removed files that "confuse… coding agents that treat docs/plans/ as authoritative", and planner's grep returned a copied standard 33 times before the spec that discussed it.[^57][^48] No repository measures how often agents act on a stale copy.
- **Counts are confounded.** Monthly markdown counts often include vendored or generated content, so counts across repositories are not comparable.
- **Recent practices with no outcome yet:** fragments, zero-lab's repository map checked by `just agents-map` (from 2026-11-25), OTGW's cleanup epic.[^42][^56]
- **Time cost** is measured once, in a single-developer study: "Total maintenance overhead averaged approximately 1–2 hours per week."[^58]

## Related problems

- [03](03-deferred-things-vanish.md): deletion can destroy the only record of deferred work; prune-or-keep is framed there.
- [08](08-documents-drift-from-code.md): stale copies, records and current documents.
- [10](10-instructions-keep-growing.md): the instruction file as the one file always read.
- [02](02-cannot-tell-what-is-done.md): disagreeing status places, the commonest symptom.
- [12](12-work-badly-sized-or-handed-out.md): handoff files and fragments under parallel work.
- [15](15-tried-and-dropped.md): machine output untracked; archives created and deleted.
- [16](16-packaged-methods-and-practice.md): packaged methods as file generators.
- [04](04-losing-the-thread.md): volume past what the owner can read.

## Evidence

[bobmatnyc-claude-mpm](../evidence/bobmatnyc-claude-mpm.md), [climate-federation-legoESM](../evidence/climate-federation-legoESM.md), [spec-kitty-spec-kitty](../evidence/spec-kitty-spec-kitty.md), [FHFHockey-dev-fhfhockey.com](../evidence/FHFHockey-dev-fhfhockey.com.md), [storytold-craft-anything](../evidence/storytold-craft-anything.md), [wdcossey-Avonic](../evidence/wdcossey-Avonic.md), [storytold-wordcraft](../evidence/storytold-wordcraft.md), [voonhous-crforge](../evidence/voonhous-crforge.md), [Aider-AI-aider](../evidence/Aider-AI-aider.md), [jeffreyp-goread2](../evidence/jeffreyp-goread2.md), [storytold-craft-repo-status-app](../evidence/storytold-craft-repo-status-app.md), [storytold-craft-wiki](../evidence/storytold-craft-wiki.md), [AntaresAndBharani-crosstrainingapp](../evidence/AntaresAndBharani-crosstrainingapp.md), [singlepagestartup-singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md), [methods/gsd](../evidence/methods/gsd.md), [EmpiricaAI-empirica](../evidence/EmpiricaAI-empirica.md), [peterjpitcher-the-anchor-management-tools](../evidence/peterjpitcher-the-anchor-management-tools.md), [ZeromatterOSS-slug](../evidence/ZeromatterOSS-slug.md), [smsharma-clax](../evidence/smsharma-clax.md), [literature](../evidence/literature.md), [Dicklesworthstone-beads_viewer](../evidence/Dicklesworthstone-beads_viewer.md), [gastownhall-gastown](../evidence/gastownhall-gastown.md), [uzh-bf-klicker-uzh](../evidence/uzh-bf-klicker-uzh.md), [universaltill-universal-till](../evidence/universaltill-universal-till.md), [ghuntley-cursed](../evidence/ghuntley-cursed.md), [pmatos-jsse](../evidence/pmatos-jsse.md), [kunchenguid-no-mistakes](../evidence/kunchenguid-no-mistakes.md), [tsz-org-tsz](../evidence/tsz-org-tsz.md), [hatter6822-seLe4n](../evidence/hatter6822-seLe4n.md), [Smana-cloud-native-ref](../evidence/Smana-cloud-native-ref.md), [youngbryan97-aura](../evidence/youngbryan97-aura.md), [rvdbreemen-OTGW-firmware](../evidence/rvdbreemen-OTGW-firmware.md), [Dicklesworthstone-asupersync](../evidence/Dicklesworthstone-asupersync.md), [ruvnet-ruflo](../evidence/ruvnet-ruflo.md), [jasperfordesq-ai-Project-NEXUS](../evidence/jasperfordesq-ai-Project-NEXUS.md), [Hexalith-Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md), [kenn-io-msgvault](../evidence/kenn-io-msgvault.md), [zudolab-zudo-doc](../evidence/zudolab-zudo-doc.md), [methods/superpowers](../evidence/methods/superpowers.md), [saurabhav88-EnviousWispr](../evidence/saurabhav88-EnviousWispr.md), [storytold-vectorcraft](../evidence/storytold-vectorcraft.md), [Escherbridge-fractalengine](../evidence/Escherbridge-fractalengine.md), [HadrienT-quant-modeling](../evidence/HadrienT-quant-modeling.md), [gematik-zero-lab](../evidence/gematik-zero-lab.md), [storytold-photocraft](../evidence/storytold-photocraft.md), [kunchenguid-firstmate](../evidence/kunchenguid-firstmate.md), [PIsberg-llm-fw](../evidence/PIsberg-llm-fw.md), [jlevy-squares](../evidence/jlevy-squares.md), [TeFuirnever-Murmur](../evidence/TeFuirnever-Murmur.md), [lraulin-planner](../evidence/lraulin-planner.md), [aqm857886159-Nomi](../evidence/aqm857886159-Nomi.md), [graphty-org-graphty-monorepo](../evidence/graphty-org-graphty-monorepo.md), [Dicklesworthstone-mcp_agent_mail_rust](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md), [williamblair333-Uncle-J-s-Refinery](../evidence/williamblair333-Uncle-J-s-Refinery.md), [storytold-craft-contrib](../evidence/storytold-craft-contrib.md), [storytold-org-survey](../evidence/storytold-org-survey.md), [methods/research-plan-implement](../evidence/methods/research-plan-implement.md), [methods/memory-bank](../evidence/methods/memory-bank.md), [gastownhall-beads](../evidence/gastownhall-beads.md).

## Notes

[^1]: bobmatnyc/claude-mpm, `docs/` counts by `git ls-tree`; commits `61fd4f228`, `2d596b625`, `e03ced779`, `33bdb1c4c`, `7c1781059`; routing rule in `PM_INSTRUCTIONS.md` lines 329–335; read at `25203d34f20982c5871574b5059949ab85ab5a6b`; see [evidence/bobmatnyc-claude-mpm.md](../evidence/bobmatnyc-claude-mpm.md).
[^2]: climate-federation/legoESM, `docs/ocean/fidelity/PREREG_*.md`; quotes are the reader's inferences; read at `785d4851f0`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^3]: spec-kitty/spec-kitty, `kitty-specs/`; read at `e596bfd7f7`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^4]: FHFHockey-dev/fhfhockey.com, `git ls-tree -r --name-only HEAD`; archive `1ee5127dc` and `tasks/ARCHIVE-INDEX.md` (`25cb5dec`); restore `b296d52af`; read at `40e8ce1d9`; see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^5]: storytold/craft-anything, `docs/roadmap-history.md` (`8638d6b7`, last edited `c0661697`); read at `e07ce7d0`; see [evidence/storytold-craft-anything.md](../evidence/storytold-craft-anything.md).
[^6]: wdcossey/Avonic, `docs/infra/swarm-brief.md` l.186; `6e61f362`; read at `ce85e1b2`; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^7]: storytold/wordcraft, ROADMAP.md sizes; `docs/gaps.md`@`c0790ef31` l.103 area; private plan introduced `435194f7c`, dropped `5c5c35899`, house rule 13; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^8]: voonhous/crforge, `docs/battle-core-assumptions.md`; splits `943a39c9` and `5c93378e` (#811); `scratch/` gitignored in `f266fdfe`; read at `ae8017e6`; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^9]: Aider-AI/aider, strays `a61d29a55` / `71f6d09c7`; read at `5dc9490bb35f9729ef2c95d00a19ccd30c26339c`; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^10]: jeffreyp/goread2, `9c17a1b7`, `2c7ececd`; `CLAUDE.md` line 116; read at `ed05c73c5d31f778ee4d6a744a610eeb80ed66f6`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^11]: storytold/craft-repo-status-app at `b35f4913eb0015480660441e5e59fdfdc8d24ec8` and storytold/craft-wiki at `9f5b820aee64b2257ff639b0c66e805ad912893e`; see [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md) and [evidence/storytold-craft-wiki.md](../evidence/storytold-craft-wiki.md).
[^12]: AntaresAndBharani/crosstrainingapp, `specs/001-…` to `specs/036-…`; Spec Kit deleted in `ce8062d` (#724); read at `56c47656c4eda5194f6f914d3784fd52ce2f1a25`; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^13]: singlepagestartup/singlepagestartup, `core/30-implement.md`; `6395fe386a`; read at `3b66bab1a5`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^14]: GSD method; see [evidence/methods/gsd.md](../evidence/methods/gsd.md).
[^15]: EmpiricaAI/empirica, `983a2898a`, `c4da5324a`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^16]: peterjpitcher/the-anchor-management-tools, `9acbb1177`; plan homes listed by the reader; read at `65bafddf7`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^17]: ZeromatterOSS/slug, `slug-v2-subplans/*.json`; `scripts/v2_archive_status.sh`; read at `c3dd1b328`; see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md).
[^18]: smsharma/clax, read at `59196ba9cc01b09d6d3dd20c9a88004724e0c565`; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^19]: "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software", arXiv 2608.04661; "Spec-Driven Development as Prescribed and as Practiced", arXiv 2608.25202; "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578 (one author's repository, six weeks); see [evidence/literature.md](../evidence/literature.md).
[^20]: Dicklesworthstone/beads_viewer, `483db1e3`; see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^21]: gastownhall/gastown, `dbd99f4c`, `2c88b57f`; read at `94cc8228`; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^22]: uzh-bf/klicker-uzh, `AGENTS.md`:339 and the wiki skill; `util/check-removed-doc-artifacts.mjs` (`e872be740`); `c8411c567`; https://github.com/uzh-bf/klicker-uzh/pull/5450; read at `46e389708ae22b8ae1a0792eba17f100b80a28a4`; see [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md).
[^23]: universaltill/universal-till, `docs/wip/4160/` added `8703bbdd4`, deleted `26bf8aa63`; `guard-private-repo-links.mjs`; read at `52e6a0c99`; see [evidence/universaltill-universal-till.md](../evidence/universaltill-universal-till.md).
[^24]: ghuntley/cursed, rule first in `30b99f8`; root markdown counts by date (Inferred from timing); see [evidence/ghuntley-cursed.md](../evidence/ghuntley-cursed.md).
[^25]: pmatos/jsse, https://github.com/pmatos/jsse/pull/1131; `3d552aa1`; see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^26]: kunchenguid/no-mistakes, #446; evidence moved in `89152aaf` (#714); quote is the reader's inference; read at `d456048c1197ffaa201b7c22a6c6f29decdc2461`; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^27]: tsz-org/tsz, inventory `00d30427f3`; read at `0b4641ac285f5991a3e805e395e7e4f9ef71f90e`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^28]: hatter6822/seLe4n, `44c8c7716`; `80b2c2bb5`; CLAUDE.md "Documentation rules"; read at `8afa66a53`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^29]: Smana/cloud-native-ref, `183213359`; read at `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^30]: youngbryan97/aura, `72962278e`, `e016bb676`; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^31]: Dicklesworthstone/asupersync, `AGENTS.md` RULE 1; Sep 1 plan lines 1729-1733; read at `6a434c402`; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^32]: ruvnet/ruflo, `CLAUDE.md` line 12; read at `5d50375c5`; see [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md).
[^33]: jasperfordesq-ai/Project-NEXUS, `CONTRIBUTING.md` line 114, `AGENTS.md` lines 106–116, `scripts/check-docs-hygiene.mjs`; `docs/ARCHITECTURE.md` lines 3 and 15; read at `7c62a34dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^34]: Hexalith/Hexalith.EventStore, `scripts/check-committed-files.sh`; read at `9fd66c6a`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^35]: kenn-io/msgvault, docs/README.md lines 5–36 and 101–105; `make changelog-release`; `5d88ee7d`, `1c6dec7f`, `1a959f99`; v0.27.0 tagged at `830ce8f4`; read at `2f0a9679`; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^36]: zudolab/zudo-doc, `_temp-resource/README.md`; `22c9bc5a2`; read at `6cf0254fb1ab66de4856de6656e365fa1a83861d`; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^37]: Superpowers method, `skills/subagent-driven-development/references/final-review.md@22f0b463` lines 33–47; https://github.com/obra/superpowers/issues/2253; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^38]: saurabhav88/EnviousWispr, `5c11361f`; `.gitignore`; read at `93ef0e2b`; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^39]: storytold/vectorcraft, `AGENTS.md`@`8cd8f8f8a7`, `8ae1f7dae6`, `f363f0a3e0`; `docs/progress/` from `a666185cc6`; read at `3b9b9682ff`; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^40]: Escherbridge/fractalengine, `accda61`; read at `7122f1e`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^41]: HadrienT/quant-modeling, CLAUDE.md since `f7e0c70`; see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^42]: gematik/zero-lab, `docs/README.md:43-48`; `AGENTS.md` map (`7a9bd3ec`); read at `2530f9ae4dc44b171438fdd4f4f58fc2f462219b`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^43]: storytold/photocraft, `EPIC-…` issues; read at `c6bd263241`; see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^44]: kunchenguid/firstmate, `docs/documentation-audiences.json`, `bin/fm-doc-audience-check.sh`; read at `b9f97fa549a25a293ad1339a3ca7db7fad57734b`; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^45]: PIsberg/llm-fw, `.claude/rules/docs.md`; `docs/specs/SPEC-*.md`, `docs/plans/PLAN-*.md`; `6fcc2fed`; `test/ci/changelogSize.test.ts`; read at `c50382bd`; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^46]: jlevy/squares, `docs/project/document-map.yaml`; `136b0160b4`; read at `06756c7472d4c0552db3acc8fbd60fda79140325`; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^47]: TeFuirnever/Murmur, `docs/research/README.md`; read at `f742a1de6272cec3e887c8494b415fe9ed0a737d`; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^48]: lraulin/planner, `cf70698c`; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^49]: aqm857886159/Nomi, `docs-autosync.yml`@`af44312` header; `3bf56a2bd`; https://github.com/aqm857886159/Nomi/pull/1421; read at `af44312afca7b9084c26e7b84ee58ec1b66224dd`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^50]: graphty-org/graphty-monorepo, `59b07a0936`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^51]: Dicklesworthstone/mcp_agent_mail_rust, `docs/INDEX.md` (`c95cd1c8`); `docs/planning/BRIDGE_PLAN_2026-09-01.md`, last changed `83931156`; read at `5ba7865e268c9cde29a5659b0c85c564a34d476e`; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^52]: williamblair333/Uncle-J-s-Refinery, `HANDOFF.md` and `handoff.d/` (#587); read at `40d52e41011184edf9464b82742a376f230e9128`; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^53]: storytold/craft-contrib, `rfcs/0044-gap-parity-items.md` L25-26; implementation status from the organisation survey; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md) and [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^54]: research-plan-implement method, `hlyr/THOUGHTS.md` (`39f8dbb0`) and the adopters table; see [evidence/methods/research-plan-implement.md](../evidence/methods/research-plan-implement.md).
[^55]: memory-bank method, https://github.com/GreatScottyMac/roo-code-memory-bank/issues/19; see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^56]: rvdbreemen/OTGW-firmware, `docs/plans/2026-11-20-repo-cleanup-plan.md`; `2cfa6723`; read at `56548a58`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^57]: gastownhall/beads, `187ba85f3`; read at `b9fabb298`; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^58]: "Codified Context: Infrastructure for AI Agents in a Complex Codebase", arXiv 2602.20478 (the author's own project); see [evidence/literature.md](../evidence/literature.md).
