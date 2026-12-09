# The documents say things the code no longer does

This chapter covers written material that describes the code (READMEs, architecture pages, contributor guides, instruction files, skills): which claims go wrong first, why, and what people did to keep documents true or to stop stale ones misleading. Status pages are covered in [02](02-cannot-tell-what-is-done.md), the number of documents in [09](09-a-new-file-for-everything.md), and the size of instruction files in [10](10-instructions-keep-growing.md).

## How to recognise it

Every one of the 76 repositories studied had documents that said something the code no longer did, usually found by checking a handful of claims. The same kinds go wrong first:

- **Counts and sizes typed into prose.** One CLAUDE.md says "11 test files, 45+ tests" where there are 112 files and 836 tests.[^1]
- **Versions.** A contributor guide says Python 3.9 to 3.12 while the package requires 3.10 or later.[^2]
- **Paths and section pointers** after a rename, a split or an instruction-file trim. A trim that promised "No rule removed" left a sentence ending "In the same change:" with nothing after it.[^3]
- **Claims that something is enforced.** "THE BUILD WILL FAIL if you introduce ANY hardcoded color", with 21 `rgb(` or `rgba(` lines in the `.tsx` files;[^4] an AGENTS.md that for weeks described a `cargo xtask cleanroom` check that did not exist.[^5]
- **Roadmap and status lines.** A README audit on 2026-09-07 judged the roadmap accurate; within a month three of its five "planned" items had shipped, and the README still listed them.[^6]
- **Overviews written early** and never reopened (Inferred by the evidence reader).[^1]

Some claims were never true. A documentation audit removed "11 fictional test function names" that a model had written;[^7] a README number was wrong at the commit that added it and survived a content audit and a navigation pass;[^8] a hallucinated reference reached a public README and was fixed there but not in the CLAUDE.md and design document that also cite it.[^9]

People hear themselves say "Which of these two files is right?" or "The docs say CI checks this." The harm is concrete. One AGENTS.md advertised a helper that "does NOT exist" until "six live endpoints called it".[^10] An audit of state documents found that most of what was wrong "was not wrong numbers but instructions that would make a fresh session act wrongly", including five places saying payments were still in sandbox mode.[^11]

## Why it happens

**A change updates the document about its own subject, and not the other places that mention the same thing.** It is the most widely seen mechanism. A change to two CI files left two rows of a README table wrong.[^12] A pull request changed a default from 15 to 60 minutes and left the README sentence from the first commit.[^13] A Node upgrade updated AGENTS.md and not the README.[^14] A verified study of 3,602 context files agrees: "a stale claim is usually fixed with the change or not at all". Its median time from writing a path claim to that path being removed was 20 days, and Copilot instruction files got their stale claims fixed far less often (43%) than AGENTS.md (73%) or CLAUDE.md (59%).[^15]

**A number in prose is wrong the next time anything is added.** One repository's commit says exactly that when removing counts.[^16] Another's author: "Counts rot silently."[^17]

**Cuts and renames break pointers.** In one compiler, three files still send readers to CLAUDE.md for a section or procedure it no longer holds; it has been a 7-line pointer since 2026-07-13.[^18] In another project, stale pointers from a CLAUDE.md shrink survived about two weeks until a review sweep caught them.[^19]

**Models write false facts at writing time.** In the same study about 56% of real path errors were wrong from the start.[^15] Watching for drift later cannot catch those.

**Checks cover some files, and drift moves to the rest.** A hygiene script excludes AGENTS.md and CLAUDE.md from its scan;[^20] a doc linter does not cover CLAUDE.md;[^21] a link gate checks file paths under `docs/` only, so the stale pointers to vanished sections, in a crate README, a design index and a skill, pass it.[^18] Checks also test form, not truth: one claim gate let a stale version through because its pattern matched a comment.[^22]

Copies of one fact are a further source (idea [I5](01-underlying-ideas.md)). Inferred: partial checks explain why heavily checked projects still drift.

## What people do about it

The families run from making a claim impossible to get wrong, through catching it, to limiting the damage. One pattern holds across them (idea [I3](01-underlying-ideas.md)): whatever a check covers stays right, and the text next to it drifts.

### Generate the document from the code, and check that it is fresh

**The idea.** Do not type the fact. Produce the document, or a marked block in it, from the code or one data source, commit the output, and fail when the committed copy differs from a fresh run.

**How it looks.** Three repositories show checked and hand-written text side by side.

- Aider-AI/aider has generated parts of 17 tracked documents from code since 2024-06-05; the generated model-alias page matches the code entry for entry. The hand-written CONTRIBUTING beside it says Python 3.9 to 3.12 against `requires-python = ">=3.10,<3.15"`, and says tests live in `aider/tests`, which was true only from 2024-06-10 to 2024-07-15.[^2] The generator's `--check` mode is not in CI. It stays right because regeneration is a step of every release, an event that happens anyway ([I4](01-underlying-ideas.md)). When a pull request skipped that step, the website copy of the changelog missed a bullet.[^2]
- peterjpitcher/the-anchor-management-tools has seven standards files, all created on 2025-11-21. One, `UI_UX.md`, is bound to the code by a test that "holds the two together in both directions"; it changed on 2026-12-05. The other six have not changed since 2025-11-21. One still recommends component folders deleted on 2026-05-19, and `docs/TESTING.md` says "The project does not currently ship automated tests" beside 2,013 test files. The evidence reader: "Docs with a test stay current; docs without one rot."[^23]
- storytold/craft-anything checks its generated `docs/tools.md` in CI; it says 313 engine tools. The README beside it says "320 tools (300 in the engine …)", and three translations say 314.[^24]

**Over time.** Kept wherever it was wired into a blocking check or a fixed release step. Where nothing runs the check, the output drifts: lraulin/planner's `--check` is not wired into hooks or CI, and tsz-org/tsz's generated file inventory misses 808 of 6,470 tracked files, and no workflow runs its coverage checker.[^25][^26]

**Cost.** Generators to maintain, and a red main branch when someone forgets to regenerate: in storytold/craft-libs one stale generated index failed the gate "for every pull request".[^27]

**When it fails.** It covers only the generated block. storytold/autocraft's contributor guide says its generator "does not validate the surrounding prose".[^28] It does not apply to reasons, process or intent, which have no code to generate from.

### Pin chosen claims to the code with tests

**The idea.** For claims worth protecting, a test reads both the document and the code and fails when they disagree: a count, a list of names, a constant, a path, a command.

**How it looks.** Smana/cloud-native-ref's `.doc-claims.yaml` reads a value from the source file and requires named pages to contain it. It began with 4 claims on 2026-08-23 after "Four defects found on 2026-08-21/22 were the same shape", peaked at 38, and has 35 at HEAD. Its header: "This file makes it checkable for the specific claims worth pinning."[^29] Dicklesworthstone/mcp_agent_mail_rust tests README and AGENTS.md counts against the live inventory, and a mutated README proves the guard bites.[^30] spec-kitty/spec-kitty's guards treat "a covered file that disappears or is renamed" as a failure, "otherwise the guard drains itself by attrition".[^31]

**Over time.** Mixed; this is the chapter's main disagreement (below). hatter6822/seLe4n added documentation checks on 2026-02-17, removed them on 2026-02-28, re-added and expanded them, and removed them all on 2026-10-05 ("Remove the documentation checks: tests are for code", 4,175 lines).[^32] aqm857886159/Nomi demoted its blocking doc gates to advisory on 2026-10-01 after an audit found them behind 63 of 226 red CI runs (28%); the repair PR has sat open since 2026-11-04 with 429 files of pending stamps and index rows.[^33] elie222/rakazo shows what happens next. Its feature map was a blocking check from 2026-11-29 to 2026-11-30, then a report: "Nothing fails on it". On 2026-12-08 a commit recorded "no unmapped routes", and one and nine minutes later two commits added screens the map does not name.[^34]

**Cost.** Test code and fix commits: "dozens of 'docs: fix stale counts' commits" in mcp_agent_mail_rust.[^30]

**When it fails.** The check protects exactly what it names. Smana pins the README sentence that says which cloud is primary; the commands right below it are still the ones for the other cloud.[^35] mcp_agent_mail_rust's guard checks counts in README and AGENTS.md and phrases in six other documents, not the parity ledger, which still says "34 of 37 tools".[^30] A pin on wording can also hold a reversed decision in place: Runfusion/Fusion's agents re-added a directive the owner had deleted, to satisfy a test ([06](06-decisions-do-not-stick.md) tells this).[^36]

### Check references mechanically

**The idea.** Check that every link, path, anchor and index entry a document names exists. This catches broken pointers, not wrong statements.

**How it looks.** jeffreyp/goread2 has checked links and anchors in CI since 2026-07-09.[^21] rue-language/rue's script keeps "every path-like reference under docs/ pointing at real files".[^18] kenn-io/msgvault checks README and installer command examples against the latest release's `--help`.[^37]

**Over time.** Mostly kept. **Cost.** Low compared with claim tests.

**When it fails.** References written as bare text are invisible to it: storytold/craft-contrib's RFCs cite deleted RFCs by name; a relative-link check finds no broken file links because the references are bare text, not links.[^38] References outside the checked tree, or to sections rather than files, drift, as in rue.

### Update the documents in the same change

**The idea.** The change that alters behaviour also updates what it makes wrong, by a written rule, a checklist item, or a documentation step in the pipeline.

**How it looks.** PIsberg/llm-fw: "Update the docs the change makes wrong, in the same change."[^39] uzh-bf/klicker-uzh: "A PR updates the affected pages in `docs/` and relevant skills ... **in the same PR** ... When documentation or skills disagree with reality, reality wins and the guidance gets fixed."[^40] kunchenguid/firstmate runs an automated documentation step on every pull request: 1,572 `no-mistakes(document)` commit lines.[^41]

**Over time.** Narrowed where it cost most. kunchenguid/no-mistakes cut its wording after it "caused doc commits in 90 of 121 audited PRs" (2026-07-10).[^42] storytold/wordcraft dropped its rule "When work lands, update the gap, the parity doc and the progress log, and bump each touched doc's status line and revision history" on 2026-11-20, after that rule had caused conflicts and duplicated lines in shared status files.[^43] Packaged methods prescribe the same step; adopters mostly skip it and repair drift with later sweeps ([16](16-packaged-methods-and-practice.md)).[^44]

**Cost.** Documents become the most-edited files: 37% of firstmate's commits touch `docs/configuration.md`.[^41]

**When it fails.** It misses other mentions of the same fact (the main mechanism above) and changes made outside the flow.

### Keep volatile facts out of prose, and keep descriptions in the code

**The idea.** Remove counts, versions, line numbers and step lists from hand-written text. Name the file, command or symbol that owns the fact, or put the description in the code itself (a doc comment, a script header, `--help`) tied to behaviour by a test.

**How it looks.** lraulin/planner dropped counts and a Node version "since a number in prose is wrong the next time anything is added".[^16] The-anchor removed "Volatile counts and dated status lines" from CLAUDE.md and embeds a one-line command to recount instead.[^45] gematik/zero-lab embeds its tool guide in the binary and tests it: "A difference between the guide and the binary is a bug."[^46]

**Over time.** Kept, with lapses. planner's own skill still says the roadmap "is ~86 KB"; it is 117,382 bytes.[^16]

**Cost.** The reader has to look the fact up.

**When it fails.** When the writer forgets the rule, and for measured results, which need a date. Unchecked comments drift like prose.

Line numbers split repositories. climate-federation/legoESM re-checks every `file:line` citation in its fidelity receipts, at the cost of 356 re-anchor commits;[^47] Escherbridge/fractalengine's anchors drifted within six days of a pass marked "re-verified".[^48] goread2 and sirixdb/sirix forbid line numbers and cite files and symbols, and seLe4n removed "511 stale source line-citations".[^21][^49][^50] No repository compares the two.

### Reduce copies to one source

**The idea.** When the same text exists in several places, keep one source and make the others pointers or generated copies, or check that they agree.

**How it looks.** mcp_agent_mail_rust has 14 pairs of root and `docs/` files; 8 differ.[^51] seLe4n tried a byte mirror, a mirror gate, a symlink (it broke under `core.symlinks=false`) and a generated copy before making AGENTS.md a static pointer on 2026-10-04.[^52] rvdbreemen/OTGW-firmware keeps one shared block in three instruction files and fails a test if they differ.[^53] In the-anchor, a threshold copied into CLAUDE.md went stale and "two separate audits took the stale figure from here as authoritative" ([06](06-decisions-do-not-stick.md)).[^54]

**Over time.** Repositories with two instruction files tended to end with one: seLe4n's pointer, and TeFuirnever/Murmur's merge of two files that "had drifted in both directions".[^55] **Cost.** Low for pointers. Copies checked by hash need an update in every repository, and storytold's promised update runs show no sign of having run.[^56]

**When it fails.** A check that detects edits does not detect staleness: storytold's hash check accepts any past version, and 0 of 36 copies match the current standard ([17](17-alone-or-in-a-team.md)).[^57] Translations cannot be collapsed (craft-anything's three translations above).

### Separate dated records from current documents, and stamp freshness

**The idea.** Give every document a kind ([I5](01-underlying-ideas.md)). A **current document** describes the present and needs an owner or a check. A **record** (plan, spec, audit, handoff, decision record) was true on its date; it carries that date or commit so nobody reads it as current. Some projects also stamp current pages "last reviewed".

**How it looks.** graphty-org/graphty-monorepo put historical-record banners on 56 design files instead of moving them, "so no link breaks"; its design index says "read it for history, never as a description of current code".[^58] firstmate's verification records must "Include the date, version, exact commands run, and exact output".[^59] Smana's plans are "**not** updated when the repository moves around it".[^60]

**Over time.** Banners were kept where used. Date stamps without a reader decayed: 66 of Smana's 108 stamped pages are still dated 2026-08, and "No script reads the field except the footer template".[^61] Self-written headers lie: Nomi's architecture page says it was last checked on 2026-09-26, and it anchors to a file deleted on 2026-09-08.[^62]

**Cost.** Banners and stamps accrete: wordcraft's ROADMAP carries six "Last reviewed" lines, each "Change:" field a "previously … previously …" chain.[^63]

**When it fails.** Unmarked records sitting among current documents still read as current. A memory bank still says a pull request is pending months after it merged;[^64] 15 per-app migration plans in storytold say work "remains open" on finished migrations;[^65] decision records stay "Accepted" for removed features.[^66] Declaring records historical also strands the follow-ups written in them (planner: 447 follow-ups in 151 frozen plans, at most 10 marked; [03](03-deferred-things-vanish.md)).[^67] A stamp holds only when it is tied to the source it describes and something reads it.

### Declare which source wins, and verify live

**The idea.** Accept that some text will be stale, say which source wins (usually the code), and tell agents to check the live system before acting.

**How it looks.** bulletbiter99/air-action-sports: "Always re-read `/api/sites` and `/api/events` live rather than trusting any doc, including this one."[^68] erpvarsha-star/forge-os-trial: "Verify live, never recite."[^69] OTGW's shared block says CLAUDE.md wins, and the older AGENTS.md and Copilot files were left stale behind that clause.[^70]

**Over time.** Kept everywhere it was seen; it needs no upkeep. **Cost.** Stale text stays loaded into every session.

**When it fails.** When the precedence points at the stale side. In spec-kitty, since 2026-11-01 the charter is the stale side on branch protection, and AGENTS.md's precedence rule ("If the charter and this file ever disagree, the charter wins") points agents at it.[^71] And when the stale file is the one read first: graphty's agents "followed whichever they read".[^19]

### Label aspirations apart from facts

**The idea.** Let instruction files and READMEs state only what exists and works, and mark plans, goals and unenforced rules as such. Inferred: false claims that something is enforced do the most damage, because a reader who believes "CI checks this" stops checking; no repository measures that damage.

**How it looks.** wdcossey/Avonic, rule 7: "This file is ground truth. If it says something exists, it exists and works. Aspirations go in `docs/ROADMAP.md`."[^72] jlevy/squares tags every rule `[checked]` or `[convention]` and lists "What the Gate Actually Enforces".[^73] Dicklesworthstone/beads_viewer tagged README sentences that described unshipped behaviour with a `bv:pending` marker in a 2026-09-01 reality check; all were resolved, and a test now fails if any marker remains.[^74]

**Cost.** Low. **Over time.** Kept where seen.

**When it fails.** The label covers one file: Avonic's rule covers CLAUDE.md, and an issue recording a stale code comment and a stale component README line has been open since 2026-11-17.[^75] Elsewhere enforcement claims are written as facts and are false: tsz's roadmap says "CI enforces this" for a job deleted 2026-07-02.[^76] The verified study found 18% of checkable rules "confirmed broken on the day they were written" and advises: "Mark rules that are goals rather than facts".[^15]

### Periodic audits and truth passes

**The idea.** At intervals or after a phase, a reader (often several parallel model readers) checks documents against the code and fixes or files what is wrong. Audits of the product against intent are in [14](14-from-wishes-to-checklists.md).

**How it looks.** zudolab/zudo-doc's audit used eight parallel readers and produced "27 verified findings, 6 high-severity", including "a '13-step' b4push that is 23 steps".[^77] goread2 ran full audits on 2026-07-08 and 2026-11-06; the second found invented content, and its last child item turned the audit's mechanical checks into a CI linter so "other rules drift between audits" stops.[^7] graphty's one-day review sweep on 2026-11-12 filed 450 issues, 417 closed by HEAD.[^78]

**Over time.** Episodic everywhere; goread2 is the one case where an audit became a standing check.

**Cost.** Large single changes and many issues to triage.

**When it fails.** The code moves on: Murmur's roadmap was right on the audit date and stale within weeks.[^6] Passes can also write new errors. forge-os-trial ran passes on six dates between 2026-11-10 and 2026-12-09. The 2026-12-06 pass "cross-checked every 'NOT done' / '🔴' / '⏳' flag" and listed a bug as "correctly still open" whose fix had landed on 2026-11-21. The evidence reader's conclusion: "the passes themselves introduce new stale claims".[^79] A verified single-author study found one model audit caught 49.6% of known drift, and planted semantic and temporal errors only 33% of the time.[^80]

## Where the evidence disagrees or is thin

**Should documentation be tested at all?** seLe4n concluded "Tests are for code, not documentation", although two remaining checks still read README files and a docs register.[^32] Nomi's demoted gates "结构上拦不住任何生产 bug" ("structurally cannot stop any production bug").[^33] firstmate deleted tests pinning instruction text after two weeks.[^81] MrLesk/Backlog.md: "do not freeze incidental wording".[^82] On the other side, spec-kitty, Smana, zudo-doc, the-anchor and the Dicklesworthstone repositories beads_viewer and mcp_agent_mail_rust (one owner) kept adding doc tests,[^83] and rakazo shows drift arriving within minutes once a check became a report. This is the "more gates or fewer" tension from [01](01-underlying-ideas.md): across the guide, the cuts that held kept checks that execute the product and dropped checks of paperwork, and documentation checks are mostly the second kind. Murmur states the counter-position: "门禁只增不减,除非有记录在案的替代方案" (gates only increase, unless a recorded replacement exists).[^84] Inferred: both sides report real costs, and the disagreement is about which claims are worth a check, not about whether unchecked claims drift.

**Do model audits help, and are their verdicts stable?** zudo-doc, graphty and goread2 report that audits found real drift; forge-os-trial's passes introduced new stale claims; one study measured 49.6% recall. [14](14-from-wishes-to-checklists.md) owns this disagreement.

**Keep records in place, amend them, or delete them?** graphty, air-action-sports and smsharma/clax mark old text and keep it;[^58][^11][^85] tsz ("Delete or rewrite stale notes instead of appending contradictory history"), seLe4n ("stop keeping a second changelog") and EmpiricaAI/empirica delete it.[^86][^87][^88] Banners accrete into chains; deletion breaks links. [06](06-decisions-do-not-stick.md) owns the version of this for decision records.

**Line anchors or symbols**, and **how much same-change documentation**: both open, with no comparison.

**Rates.** The verified study found 2.2% of path claims in context files were real errors. A second study reports stale code-element references in 23.0% of 356 repositories, and in 1.27% of the references it could trace; the two count different units.[^15][^89] Readers here checked claims chosen for being checkable, so this sample gives no rate.

**Thin.** About ten repositories tie a stale document to agent behaviour or a near miss; none measures how often drift causes a defect. Costs of checks were measured in only a few places (Nomi's 28% of red CI, no-mistakes' 90 of 121 pull requests). Most checks date from 2026, so whether they survive is unknown. Only rue compiles and runs its tutorial examples, too little to judge executable documentation.[^90]

## Related problems

- [02](02-cannot-tell-what-is-done.md): status lines and copies of status numbers.
- [06](06-decisions-do-not-stick.md): stale decision records, and a stale copy of a ruling.
- [09](09-a-new-file-for-everything.md): every extra document is another place to drift.
- [10](10-instructions-keep-growing.md): trimming instruction files is a main source of broken pointers.
- [11](11-which-part-does-this-belong-to.md): architecture maps drift; checked maps hold.
- [13](13-cannot-read-everything.md): a false "CI checks this" misleads about what is gated.
- [14](14-from-wishes-to-checklists.md): audits of the whole product against intent.
- [16](16-packaged-methods-and-practice.md): living against historical specs, and methods' sync steps.

## Evidence

- [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md)
- [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md)
- [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md)
- [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md)
- [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md)
- [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md)
- [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md)
- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md)
- [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md)
- [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md)
- [evidence/jlevy-squares.md](../evidence/jlevy-squares.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/literature.md](../evidence/literature.md)
- [evidence/lraulin-planner.md](../evidence/lraulin-planner.md)
- [evidence/methods/conductor.md](../evidence/methods/conductor.md)
- [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md)
- [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md)
- [evidence/rue-language-rue.md](../evidence/rue-language-rue.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)
- [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md)
- [evidence/smsharma-clax.md](../evidence/smsharma-clax.md)
- [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md)
- [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md)
- [evidence/storytold-craft-anything.md](../evidence/storytold-craft-anything.md)
- [evidence/storytold-craft-common-actions.md](../evidence/storytold-craft-common-actions.md)
- [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md)
- [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md)
- [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md)
- [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md)
- [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md)
- [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md)
- [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md)
- [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md)
- [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md)
- [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md)

## Notes

[^1]: 2389-research/orrery, `CLAUDE.md` "Testing" at `333fd14e559a9eb394ac4bf673d810b194940c47`; see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^2]: Aider-AI/aider, `CONTRIBUTING.md` lines 158, 170, 191 and `aider/models.py` lines 101-122 at `5dc9490bb35f9729ef2c95d00a19ccd30c26339c`; `0860e7b30`, `6f9e0ce37`, `scripts/update-docs.sh`, PR #5173; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^3]: peterjpitcher/the-anchor-management-tools, `CLAUDE.md` l.67 at `65bafddf7`, after PR #460 (`80af75c56`); see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^4]: exponential-im/exponential, `CLAUDE.md` lines 10-11 at `6f1dbbb9`; see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^5]: storytold/vectorcraft, `AGENTS.md`@`8ae1f7dae6`; removed in `f363f0a3e0`; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^6]: TeFuirnever/Murmur, `README.md@f742a1d:281-287`; `docs/research/readme-end-to-end-audit-2026-09-07.md` line 24; `CHANGELOG.md@f742a1d:19` and `:39`, PR #321; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^7]: jeffreyp/goread2, gr-has0, gr-has0.6, gr-has0.19; `637400c6`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^8]: youngbryan97/aura, `README.md` line 709 at `90ccd8a7e`, introduced in `af3f70f74` (2026-09-17); see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^9]: smsharma/clax, Issue #1 and PR #4; `CLAUDE.md` lines 496 and 516 and `DESIGN.md` lines 159, 762 and 1761 at `59196ba9cc01b09d6d3dd20c9a88004724e0c565`; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^10]: jasperfordesq-ai/Project-NEXUS, `AGENTS.md` lines 682–686 at `7c62a34dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^11]: bulletbiter99/air-action-sports, `cb19c27` (#402); see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^12]: storytold/craft-common-actions, `1f36214` (#417); `README.md` lines 1500-1513 at `18fba6c22626f6eab1745e9059375e57a446eb45`; see [evidence/storytold-craft-common-actions.md](../evidence/storytold-craft-common-actions.md).
[^13]: storytold/craft-repo-status-app, PR #10 (2026-10-18); `README.md` line 91, unchanged since `5780653`; see [evidence/storytold-craft-repo-status-app.md](../evidence/storytold-craft-repo-status-app.md).
[^14]: FHFHockey-dev/fhfhockey.com, `9346a63ff` (2026-11-08); see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^15]: Study 4, "Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code", arXiv 2611.29916; see [evidence/literature.md](../evidence/literature.md).
[^16]: lraulin/planner, `d6c6f398`; `.agents/skills/shape-spec/SKILL.md` Step 4 at `9f29b44c`; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^17]: Smana/cloud-native-ref, `how-this-is-built.md` at `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^18]: rue-language/rue, `crates/rue-spec/README.md:5`, `docs/designs/README.md:97` and `.claude/skills/integrate-worker/SKILL.md:63` at `c07cbdf7480ab230f7a8c57fbb70bcf9e41e527e`; `validate-doc-links.py` (`91a1d392b`); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^19]: graphty-org/graphty-monorepo, https://github.com/graphty-org/graphty-monorepo/issues/3304; https://github.com/graphty-org/graphty-monorepo/pull/5394; `82a78cdb6e`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^20]: jasperfordesq-ai/Project-NEXUS, `scripts/check-docs-hygiene.mjs` lines 482–487 at `7c62a34dc`; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^21]: jeffreyp/goread2, link check `3bd5eaf7`; `scripts/check-docs-style.js` (`6b839475`) lines 30-37 and `CONTRIBUTING.md` line 100 at `ed05c73c5d31f778ee4d6a744a610eeb80ed66f6`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^22]: Smana/cloud-native-ref, `ede4d879c` (#2790); see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^23]: peterjpitcher/the-anchor-management-tools, `docs/standards/` (`088592123`) and `tests/guards/status-map-docs.test.ts` l.5-9 at `65bafddf7`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^24]: storytold/craft-anything, `README.md` line 191 and `docs/tools.md` line 5 at `e07ce7d0`; `87174476`; see [evidence/storytold-craft-anything.md](../evidence/storytold-craft-anything.md).
[^25]: lraulin/planner, `package.json`:18 at `9f29b44c`; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^26]: tsz-org/tsz, `docs/how-tsz-works/file-inventory/*.md` against `git ls-files` at `0b4641ac285f5991a3e805e395e7e4f9ef71f90e`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^27]: storytold/craft-libs, issue #7081; see [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^28]: storytold/autocraft, `CONTRIBUTING.md` and `README.md` line 49 at `6693a9f7f`; `scripts/gen-docs.ts` (`6fbfa8394`); test added `bd57674e5`, deleted `df653e52b`; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^29]: Smana/cloud-native-ref, `.doc-claims.yaml` lines 3-7 at `47d1eaa29`; `a56712cf0`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^30]: Dicklesworthstone/mcp_agent_mail_rust, `crates/mcp-agent-mail-conformance/tests/doc_consistency.rs` (`89eee42d`, lines 8-16) and `FEATURE_PARITY.md` at `5ba7865e268c9cde29a5659b0c85c564a34d476e`; fixes such as `9f264c3e`; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^31]: spec-kitty/spec-kitty, `tests/architectural/test_status_path_ordering_claims.py` at `e596bfd7f7`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^32]: hatter6822/seLe4n, `c53e1356c`, `6630c7d44`, `852f56cb1`; `scripts/version_locations.sh` lines 90–140 and `check_identifier_naming.py` (`REGISTRY_REL`, line 211) at `8afa66a53`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^33]: aqm857886159/Nomi, `3bf56a2bd`; `docs-autosync.yml`@af44312 header; https://github.com/aqm857886159/Nomi/pull/1421; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^34]: elie222/rakazo, `130397e50` (#7246), `4ea1ebf1e` (#8314), `c866e5fdd`, `863eb7466`; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^35]: Smana/cloud-native-ref, `760c282c1`; README@47d1eaa29:50-53; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^36]: Runfusion/Fusion, `de7847c44`, `8bc3d7b0a`, `1fddc7ace`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^37]: kenn-io/msgvault, `c6d42157` (2026-11-10); see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^38]: storytold/craft-contrib, RFC-0003, RFC-0014 and RFC-0017 at `1eaa257`; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^39]: PIsberg/llm-fw, `CLAUDE.md` at `c50382bd`; see [evidence/PIsberg-llm-fw.md](../evidence/PIsberg-llm-fw.md).
[^40]: uzh-bf/klicker-uzh, `klicker-wiki-maintenance/SKILL.md` at `46e389708ae22b8ae1a0792eba17f100b80a28a4`; see [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md).
[^41]: kunchenguid/firstmate, history at `b9f97fa549a25a293ad1339a3ca7db7fad57734b`; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^42]: kunchenguid/no-mistakes, `.agents/skills/documentation-guidance/SKILL.md` line 26; `48bd29f6` (#444); see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^43]: storytold/wordcraft, `49171f117` (2026-11-20); see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^44]: Conductor adopters cocoon `2fa2fb18`, FreeXmlToolkit `703253e1`, malgo `7c79dd5b`; see [evidence/methods/conductor.md](../evidence/methods/conductor.md).
[^45]: peterjpitcher/the-anchor-management-tools, `eef968ec0` (2026-11-06); `docs/agent-reference.md` at `65bafddf7`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^46]: gematik/zero-lab, `docs/conventions/agents.md:42-43` and `rust/ti-cli/src/error.rs:878-893` at `2530f9ae4dc44b171438fdd4f4f58fc2f462219b`; see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^47]: climate-federation/legoESM, `7f505799b6`; 356 re-anchor commits; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^48]: Escherbridge/fractalengine, `docs/diagrams.md` at `7122f1e`; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^49]: sirixdb/sirix, the CONV conventions file at `9ec118beb`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^50]: hatter6822/seLe4n, `d8cfe100f`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^51]: Dicklesworthstone/mcp_agent_mail_rust, `b14cd11a`, pairs compared at `5ba7865e268c9cde29a5659b0c85c564a34d476e`; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^52]: hatter6822/seLe4n, `c8fddfe7e`, `f921d69d9`, `68eff0348`, `155162a6b`, `5ab2d4153` (PR #906); see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^53]: rvdbreemen/OTGW-firmware, `tests/test_agent_core_block.py`, `e333e6f8`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^54]: peterjpitcher/the-anchor-management-tools, `fd4a8be6a`; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^55]: TeFuirnever/Murmur, `73f13b0` (#428, 2026-09-26); see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^56]: storytold/craft-contrib, RFC-0072 §6 at `1eaa257`; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^57]: storytold organisation, `.github/workflows/house-rules.yml`; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^58]: graphty-org/graphty-monorepo, `59b07a0936`; `design/README.md` at `5b94799509190adac408d83f2e042de873bc60f9`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^59]: kunchenguid/firstmate, firstmate-coding-guidelines "Harness-dependent checks" at `b9f97fa549a25a293ad1339a3ca7db7fad57734b`; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^60]: Smana/cloud-native-ref, `docs/superpowers/plans/README.md`:3-5 at `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^61]: Smana/cloud-native-ref, `lastVerified` front matter under `website/content/` at `47d1eaa29`; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^62]: aqm857886159/Nomi, `docs/ARCHITECTURE-NOW.md`@af44312 line 46; `decdb70ac`; see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^63]: storytold/wordcraft, `ROADMAP.md` at `c0790ef31`; see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md).
[^64]: Memory bank method, adopter msitarzewski/brew-browser, `activeContext.md` and `140a8ce`; see [evidence/methods/memory-bank.md](../evidence/methods/memory-bank.md).
[^65]: storytold organisation, `docs/egui-037-migration-plan.md` (filmcraft lines 3-12); see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md).
[^66]: TeFuirnever/Murmur, `docs/adr/007-fts5-search.md@f742a1d` against `src/helpers/database.ts@f742a1d:267`; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^67]: lraulin/planner, Follow-ups headings in 151 frozen `agent-os/specs/*/plan.md` at `9f29b44c`; `agent-os/specs/README.md`:76-89; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^68]: bulletbiter99/air-action-sports, `docs/next-session.md` line 82 and `CLAUDE.md` line 40 at `f674074`; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^69]: erpvarsha-star/forge-os-trial, `CLAUDE.md` L21 at `4561716`; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^70]: rvdbreemen/OTGW-firmware, core block line 15 and `copilot-instructions.md` line 27 at `56548a58`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^71]: spec-kitty/spec-kitty, `AGENTS.md` line 22 and charter line 549 (`64a4eaacad`) at `e596bfd7f7`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^72]: wdcossey/Avonic, `CLAUDE.md` rule 7 at `ce85e1b2`, from `docs/LESSONS_LEARNED.md` §1.6; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^73]: jlevy/squares, `conventions.md` §9–11 at `06756c7472d4c0552db3acc8fbd60fda79140325`; see [evidence/jlevy-squares.md](../evidence/jlevy-squares.md).
[^74]: Dicklesworthstone/beads_viewer, `docs_parity_test.go`@HEAD lines 592-600 (HEAD `4bd0957a7f173c48fc19a906250ebf790dbc4501`); see [evidence/Dicklesworthstone-beads_viewer.md](../evidence/Dicklesworthstone-beads_viewer.md).
[^75]: wdcossey/Avonic, issue #226, open at `ce85e1b2`; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^76]: tsz-org/tsz, `ROADMAP.md` line 157 at `0b4641ac285f5991a3e805e395e7e4f9ef71f90e`; job removed in `e7f30b4ba0`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^77]: zudolab/zudo-doc, issue #3086; `fd2124ba1`; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^78]: graphty-org/graphty-monorepo, issues #6924, #7299; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^79]: erpvarsha-star/forge-os-trial, `PENDING.md` L59 at `4561716`; fix `5f9df6b`; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^80]: Study 5, "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578 (one repository, by its author); see [evidence/literature.md](../evidence/literature.md).
[^81]: kunchenguid/firstmate, `tests/fm-instruction-owners.test.sh` (#619), deleted in `a2d5f264` (#1282); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^82]: MrLesk/Backlog.md, `AGENTS.md` lines 109-110 at `b52fc8b4`; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^83]: zudolab/zudo-doc, `scripts/check-*` (23 files) at `6cf0254fb1ab66de4856de6656e365fa1a83861d`; see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^84]: TeFuirnever/Murmur, `VISION.md@f742a1d:67`; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^85]: smsharma/clax, PR #24; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^86]: tsz-org/tsz, `8491a57d99`; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^87]: hatter6822/seLe4n, `80b2c2bb5`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^88]: EmpiricaAI/empirica, `cd7829302`; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^89]: Study 22, "Context Rot in AI-Assisted Software Development: Repurposing Documentation Consistency for AI Configuration Artifacts", arXiv 2606.09090; see [evidence/literature.md](../evidence/literature.md).
[^90]: rue-language/rue, `96d959127`; see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
