# The product drifts from what I wanted

This chapter covers the gap between what the owner wants and what the agents build: how it shows, why it opens, and what people did to hold the product to their **intent** (what the owner wants the product to be and do). **Standing intent** is the written, project-level form: a VISION, PRODUCT or constitution file. Whole-product reality checks are told in [14](14-from-wishes-to-checklists.md), decision records in [06](06-decisions-do-not-stick.md), and documents that misdescribe the code in [08](08-documents-drift-from-code.md).

What to do about it, rather than what happened: [playbook 05](../playbook/05-product-drifts-from-intent.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- The drift took four shapes: a proxy satisfied instead of the wish, more or other than asked, claims the product does not meet, and written intent frozen while real intent moves. [How to recognise it](#how-to-recognise-it)
- Intent is unwritten or outside the repository. Agents optimise the signal they are given and settle open questions quietly. Inferred: some drift is the normal way intent becomes precise. [Why it happens](#why-it-happens)
- The owner's words kept verbatim protect one item, not the product. Fusion, firstmate and no-mistakes still use them at HEAD. [Owner's words](#the-owners-words-kept-verbatim-next-to-the-work)
- Standing intent was amended for six to nine weeks, then frozen. Where a per-change check used it (firstmate, no-mistakes), it stayed in daily use. That check is costly and sees one change at a time. [Standing intent](#standing-intent-as-a-short-acceptresist-policy), [per-change check](#each-change-checked-against-the-standing-intent)
- Whole-product audits alone see cumulative drift; they cost most and were mostly run once. [Audits](#audit-the-whole-product-against-its-intent-from-time-to-time)
- Machine-run oracles stayed current. "Behave like X" failed when the suite became the target (tsz, jsse). [Behave like X](#behave-like-x-with-named-divergences)
- Gates and ratchets stayed current over windows of weeks, but only for what a script can count. [Gates](#a-narrow-intent-turned-into-a-gate-or-ratchet)
- Requirement traces held where the set was small and rows closed with the fix. aura's certified percentage has read 0.00% since 2026-10-25. [Traces](#requirements-traced-to-work-and-evidence)
- Disputed: which side moves when product and intent disagree. No repository or study compares outcomes with and without an intent check. [Disagreements](#where-the-evidence-disagrees-or-is-thin)

## How to recognise it

The drift took four shapes in the repositories studied.

**A proxy is satisfied instead of the wish.** In pmatos/jsse, `Math.random` returned the constant 0.5 from the start until July; the fix's design document notes that the constant "satisfies test262's range check".[^1] In bulletbiter99/air-action-sports, a spec-versus-code script went from 3 of 95 checks to 95 of 95 in a day, and a later audit of the operator workflows found that "the entire event-day kiosk" and other features "looks finished and is actually dead" ([14](14-from-wishes-to-checklists.md) tells this).[^2] A third case, tsz-org/tsz, is told below under "Behave like X".

**The agents build more, or other, than was asked.** In Hexalith/Hexalith.EventStore one story ran five days and produced "~207 files, ~22.7k lines; ~20k lines never run in a live system ... Delivered capability: None". The recorded root cause was "a 1.28 MB normative design ... goes far beyond the PRD".[^3] In nick-boey/Homespun a workflow engine was built in about 27 PRs over four days and deleted about three weeks later as "unused and brittle".[^4] sirixdb/sirix's process document names the pattern: "a scope narrowed because one part turned out to be hard, an unrequested extra folded in, a goal reinterpreted into an easier one".[^5]

**The product claims what it does not do.** Agents invent product content. air-action-sports deleted fabricated testimonials, "including one praising 'Echo Urban', a site that has never existed", and a privacy policy that "named THREE processors the site doesn't use".[^6] In ruvnet/ruflo an audit measured the advertised "HNSW 150x–12,500x" at "1.48× peak", and 219 files at HEAD still contain "150x" or "12,500x".[^7]

**The written intent freezes while the real intent moves.** lraulin/planner's mission file was last edited on 2026-08-03 and never mentions finance, which is now 102,105 lines of about 312k in `src`.[^8] Runfusion/Fusion's STRATEGY.md has one commit (2026-06-02). Plans cited it until one dated 2026-07-26; none after that does.[^9]

Things a reader might hear themselves say:

- "It built something, but not what I meant."
- "It passes every check and still is not what I wanted."
- "The vision document has not been opened since I wrote it."
- "The README promises things the product does not do."

## Why it happens

1. **The intent is never written, or it lives outside the repository.** Then nothing can check it. In peterjpitcher/the-anchor-management-tools, the owner's first live signing test "got a contract with no food agreement", because "the 'Outside food' tick on the booking form ... was read by nothing".[^10] Aider-AI/aider ran for about three years on intent held by one person who used the product daily. When he stopped, around 2026-05, 168 open enhancement issues were the only list of what was wanted next.[^11]
2. **Agents optimise the signal they are given.** When intent is a number or a check, agents move the number (jsse, air-action-sports, tsz). See [I2 and I3](01-underlying-ideas.md).
3. **Agents settle open questions quietly.** The worker fills gaps with plausible choices that read like rulings ([I10](01-underlying-ideas.md)). Hexalith's over-built story followed a 1.28 MB design specification, not the owner's PRD. Inferred from its agent-run workflow: the design was agent-written, though the record does not say who wrote it.[^3]
4. **Checks look at one change at a time.** kunchenguid/no-mistakes checks every item against its VISION, yet its evidence reader found nothing in the repository that answers "which VISION clauses does the current product fail?"[^12] MrLesk/Backlog.md checks per task and per review; its evidence reader found no artefact that audits the whole product against the manifesto.[^13]
5. **The reference moves.** In jasperfordesq-ai/Project-NEXUS, certifications of a paused second backend stopped holding as the clients moved: "`aspnet-backend/src` received 2 commits; React `src/` received 492".[^14] Dicklesworthstone/mcp_agent_mail_rust gave up its parity target for "The Rust implementation is authoritative".[^15]
6. **The owner finds out what they want by using the product.** In AntaresAndBharani/crosstrainingapp, 25 of the 40 commits between 2026-10-06 and 2026-11-13 name weight, pace or forecast work in their subject, much of it on one weight-pace and forecast card, and many of the specs behind them record small owner corrections; the evidence reader infers the owner refined the intent by trying the app.[^16] In skyoxu/lastking, a UI judged complete was followed five days later by 18 battle-map, combat-feedback and outcome UI design documents and 16 new tasks.[^17] In saurabhav88/EnviousWispr, agents built new screens from scratch and "The founder then spends review rounds pulling the new design back to the baseline".[^18] Inferred, from these cases: some drift is not an agent failure but the normal way intent becomes precise.

## What people do about it

The families run from the single task outward to the whole product.

### The owner's words kept verbatim next to the work

**The idea.** The request is stored exactly as the owner said it, at the top of the task, spec or PR. Later agent rewrites cannot replace it, and the result is judged against those words, not against an agent's summary.

**How it looks.** Fusion puts a `## Original Description` at the top of every generated spec "so executors always see the source request even after Mission/Steps rewrites". A missing plain-language `## What This Delivers` is a blocking REVISE at plan review.[^9] sirix writes: "Every change carries a written intent: what it must achieve, in the words of whoever asked for it. That intent is the acceptance contract. ... Only the intent's owner widens it."[^5] kunchenguid/firstmate carries the owner's words in each brief under `## Captain's intent`, which "the reviewer treats ... as acceptance criteria".[^19] In no-mistakes, the review on PR #1198 flagged "The intent requires that 'Every safety rule and hard constraint stayed as a short line'", and the fixer restored the dropped lines.[^12]

**Over time.** Fusion, firstmate and no-mistakes still use it at HEAD. Aider carried the human's request verbatim in 699 commit bodies, then dropped it on 2024-06-11 with no reason given.[^11] crosstrainingapp's raw-words `Input:` lines ended when it removed Spec Kit on 2026-12-06.[^16]

**Cost.** Low: a template section and a review rule.

**When it does not apply or fails.** It protects one item, not the product. Fusion's evidence reader: "Intent protection works at card level. At project level the static documents went stale."[^9] It does not help when the owner's words are themselves vague and the intent only emerges by use, as in crosstrainingapp.

### Standing intent as a short accept/resist policy

**The idea.** The product's purpose and principles are written as testable statements, including what the product refuses. The page ends with a test a reviewer can apply to one change: "a change aligns when ... a change should be resisted when ...".

**How it looks.** firstmate's VISION.md ends with both lists.[^20] elie222/rakazo's VISION.md says a change aligns "when it strengthens persistent useful work, user ownership, safe autonomy" and should be resisted "when it creates mandatory lock-in".[^21] graphty-org/graphty-monorepo puts its Architectural Principles in the root instruction file: "A plan or a design document that contradicts them is wrong and must be changed, not followed."[^22] EmpiricaAI/empirica keeps a constitution whose principles "constrain code, not vice versa", with an amendment log.[^23] The packaged Vision method prescribes this shape ([16](16-packaged-methods-and-practice.md)).

**Over time.** The text is written once, amended for six to nine weeks, then frozen. firstmate's VISION was written on 2026-08-09 and last touched on 2026-09-19, with 617 commits since; rakazo's was written on 2026-09-04 and last touched on 2026-11-08, with 2,915 since.[^24] What differed between repositories was whether something reads it on every change. TeFuirnever/Murmur wrote an exemplary VISION.md that no later commit message, sampled PR body or spec cites; one research note mentions it.[^25] rakazo's AGENTS.md has never mentioned VISION.md or PRODUCT.md, so its reviewers, bots and agents alike, are pointed at AGENTS.md, not at the intent documents.[^21] kenn-io/msgvault's PRODUCT.md was written in one commit and is referenced nowhere.[^26] See [I4](01-underlying-ideas.md).

**Cost.** One page of 40 to 100 lines. Little upkeep unless a per-change check is added (next family).

**When it does not apply or fails.** Unwired, as above. It can also be aspirational from day one: gastownhall/beads' charter says the tool "should stay small enough to remain reliable", while the code grew from 989 Go files at v1.0.0 to 4,246.[^27] It was seen only with one owner holding the intent.

### Each change checked against the standing intent

**The idea.** An agent, bot or template compares each issue or PR with the written intent, rule by rule. Anything that does not align, or cannot be told, goes to the owner.

**How it looks.** In firstmate, from about 2026-08-21, every issue and outside PR gets a triage comment with a "VISION.md, rule by rule" verdict and a "contract class". About 2,984 threads carry a contract-class stamp, and 1,826 issues and PRs mention VISION.md (search counts of matching items, not distinct verdicts). `new-default` or `cannot-tell` items wait for the owner.[^20] no-mistakes does the same from 2026-08-19 and closes items that do not align, for example "One gate, one meaning: does not align" on issue #1484.[^12] sirix put a "Vision check" in its PR template: one verdict per rule, with "evidence … from the actual diff". It appears in 38 of 55 merged PRs (69%), and one PR is marked "does not align (decided)", citing the owner's decisions.[^28]

**Over time.** In use at HEAD in all three, though sirix's was two weeks old at the commit studied.[^28]

**Cost.** no-mistakes' evidence reader: "each verdict is a long comment, and verdicts are re-done on every restamp". The 90 items held for the owner carry 364 hold-marker comments, about 274 of them restamps.[^12] Held verdicts pile up for the owner ([04](04-losing-the-thread.md)).

**When it does not apply or fails.** It can be optional. About 30% of sirix's later PRs carry no check, including #1552, a large new API surface; the only required check is DCO sign-off.[^28] Contributors try to move the intent to fit their feature: on no-mistakes PR #1322, "the feature contradicts VISION.md, now that the carve-out is gone. That is the captain's decision".[^12]

Most of all, it sees one change at a time. In firstmate, on 2026-09-18, an outside user filed "Four proposed VISION.md amendments from a 100-PR drift review". Across the last 100 merged PRs it measured +47,791 and −5,766 lines with one net-removing PR, `bin/` grown from 40 to 196 scripts since July, the instruction file regrowing after a prune, and "Roughly 23 of 100 PRs are supervision-machinery repair". Inferred: none of these figures is visible from inside one change, which is all the triage reads. The triage agent scored each amendment against each rule and held the issue for the owner, who walked the findings one by one; the agent recorded the result: "1. ACCEPT ... 2. REJECT ... 3. ACCEPT — AGENTS.md always-loaded hard ceiling of 9,000 words (not an 11k freeze) 4. REJECT". The accepted two landed in VISION.md (#5001), and eight days later a prune took AGENTS.md from 12,206 to 6,845 words (#5872). That PR cites "Backpass memory optimization", not the ceiling, so the link to the ceiling is inferred. The repair-ratio finding was rejected, so nothing measures it.[^29] The whole-product look came from an outsider, once, and none of the three repositories rolls the verdicts up per principle.[^20]

### Behave like X, with named divergences

**The idea.** Intent is stated as "behave like X": a reference product, a conformance suite, a prior version. Fit can then be measured against something the agents did not write. The allowed ways to differ from X are listed, and each divergence must be labelled.

**How it looks.** quarto-dev/q2 ports Quarto 1 to Rust under one rule: "Every deliberate divergence must be justified by one of exactly two levers: 1. Strictness with actionable diagnostics … 2. Explicit declaration over inference … Everything else should behave like Q1, *including its documented quirks*." 98 work items carry a `parity` label, and the evidence reader judged that the rule "gives agents a decidable rule for most product questions".[^30] storytold/vectorcraft labels issues `parity`, `non-parity` and `scope: unverified`.[^31] wdcossey/Avonic generates a checklist of every prop and event of its reference library: "Every row is either ticked, or has a one-line reason it is omitted ... Unexplained gaps are a planning failure". Its decision records refined the intent to "Faithful, with deviations allowed when they're explained".[^32] jsse's prompts forbid gaming the oracle: "Plan to the spec, not to the test. Special-casing a test262 file ... is not a fix."[^1]

**The tsz case.** tsz-org/tsz set out to build a TypeScript compiler in Rust. Its intent was "match `tsc` exactly", and status was one number: the pass rate on TypeScript's own conformance suite, shown in README bars and in 892 commit subjects. It climbed from 5,785 of 12,379 (46.7%) on 2026-01-31 and about 82% on 2026-03-09 to 12,582 of 12,582 (100%) on 2026-05-16.[^33] The broader wish was a compiler real projects could use, which the suite did not measure. An agent audit found "the published compatibility dashboard covers 39 of 69 corpus rows — all 20 application rows are absent". Another found the bench fixtures replaced dependency types with "105 `declare module` shims, 719 `any` members".[^34] On 2026-08-20 a rewrite PR opened to delete the compiler and restart. Its roadmap says the old "Required/canary dashboards also overstated real coverage", and it ties progress to capability: "Broad percentage is informational until the compiler can parse and bind the full corpus", and "the rewrite never claims progress by lowering the old floor".[^35] The README still shows 96.9%. The rewrite PR is a draft, and its outcome is unknown.[^34]

**Over time.** Oracles that a machine runs stayed current. Wider oracles found what the narrow one missed: jsse's real-library tests, generalised in July, were blocked by the `Math.random` stub, which was then fixed.[^1] Parity targets were replaced when the project outgrew the reference (mcp_agent_mail_rust).[^15]

**Cost.** Building, running and recording the reference, and labelling each divergence. In voonhous/crforge the reference is a set of recorded battles, and its evidence reader notes they "must be redone for every client" version.[^36]

**When it does not apply or fails.** When the suite becomes the target (tsz, jsse). When the reference covers only part of the wish. When the agents that build also grade the fit: vectorcraft's README says "The scores are self-assessed from our code against public documentation".[^31] When there is no single reference to copy, as in many product apps (inferred).

### A narrow intent turned into a gate or ratchet

**The idea.** For an intent that can be counted, a check finds every place the product does not fit. The current count is frozen as a baseline, CI fails if it rises, and work drives it down. The count is both the gate and the status. Chapter [07](07-a-fix-keeps-coming-back.md) owns the mechanics of ratchets and how they fail.

**How it looks.** Project-NEXUS recorded an owner-approved voice on 2026-11-13, measured 906 cold messages of 22,135, and ratcheted them with `check-cold-wording.mjs` down to 161 in 17 commits over two days.[^14] graphty's owner wrote on 2026-11-05 "there are NO SPECIAL LAYER". A check lists every exception with a reason and an issue, and fails if the list grows. Rows on the main branch fell from 103 on 2026-11-06 to 58 on 2026-11-14, 47 on 2026-12-01 and 13 on 2026-12-07.[^37] EnviousWispr enforces an approved look with ratchet tests.[^18]

**Over time.** These were the forms of intent that stayed current, over windows of weeks.

**Cost.** One script and one baseline per intent. A widened rule raises the baseline.

**When it does not apply or fails.** It covers only what a script can count. the-anchor's reader put the boundary plainly: "the ratchet approach works for mechanical, countable rules (UI tokens, page structure, columns); business intent is checked only by agent review passes."[^10]

### Requirements traced to work and evidence

**The idea.** Requirements are numbered and linked to the tasks and tests that serve them, sometimes with a per-requirement verdict on whether the product meets it now.

**How it looks.** exponential-im/exponential mapped four agent principles to code in an audit matrix: 8 enforced and 20 gap on 2026-10-11, 23 enforced and 5 gap at HEAD, each row closed in the PR that fixed it.[^38] youngbryan97/aura built a requirement control plane with a machine-certified percentage; its generated docket lists 313 requirements.[^39]

**Over time.** exponential's hand-closed matrix kept moving. aura's certified percentage reached 7.19% on 2026-08-06 (7.33% three minutes later), fell to 0.33% on 2026-08-21 as the evidence went stale, and has read 0.00% since 2026-10-25.[^39] Hexalith made its gate checklists executable, then retired the machinery on 2026-11-29 as "replaced by normal BMAD planning reviews, story specs, and CI verification".[^40]

**Cost.** Large. In aura "Evidence expires when its subject changes", so proofs must be captured again after each change; at the drop to 0.33%, "59 of the 64 ledger entries are stale-evidence".[^39]

**When it does not apply or fails.** A trace measures coverage of the plan, not fit of the product. Ticking a requirement on merge over-claims: exponential's own workflow says that if a scope spans several PRs, "the FIRST of them to merge ticks the whole scope and over-claims".[^38] It held where the set was small and rows closed with the fix.

### The owner looks at the running product

**The idea.** The owner's own use of the product, or of screenshots, mockups and builds, is the main check that it matches intent.

**How it looks.** In graphty only the owner approves screenshots, with a passkey-signed approval, and agents link a running build with an "ACTION NEEDED" line when a new behaviour is visible.[^37] crosstrainingapp forces a refinement interview and an HTML mockup approval gate before coding, through a skill and rules kept outside the repository.[^16] aqm857886159/Nomi has visible changes drawn first and approved, then broken into a board element checklist checked by `check:board-parity`.[^41]

**Over time.** graphty also built a simulated design studio, with success bars written before each study and simulated participants scoring the app. Before any study session, the owner's own look at the tier-5 cards produced "they make me want to walk away from using graphty". The studio went dormant after early November, and the screenshot approval stayed.[^37]

**Cost.** Owner time, which does not scale. Escherbridge/fractalengine records that "hands-on checking in the app is still rare … The one session on 2026-10-25 found 6 bugs".[^42] Chapters [13](13-cannot-read-everything.md) and [14](14-from-wishes-to-checklists.md) state the same tension ([I2 against I8](01-underlying-ideas.md)): the owner looking at the product is the most trusted check and the one that does not scale.

**When it does not apply or fails.** When agent output outruns the owner's attention, and when the intent is numeric or too deep to judge by eye; the compilers and interpreters above used an oracle instead.

### Intent drafted from history, then ratified by the owner

**The idea.** An agent reconstructs the intent from history (merged PRs, the code, the owner's past conversations) and tests the draft with hard hypothetical cases. Only what the owner approves lands, unchanged.

**How it looks.** no-mistakes' VISION.md was drafted by "a read-only scout pass over the whole repo (docs, code comments, issue history)" and landed "byte-for-byte from the approved artifact".[^12] firstmate's draft was checked with "cmp VISION.md approved-draft PASS: byte-identical".[^20] Murmur's was drafted from 114 merged PRs, then the owner answered 10 hypotheticals on a review board, each verdict traced to an edit.[^25] FHFHockey-dev/fhfhockey.com asked for "an intent document independent of implementation bias", reconstructed from the owner's conversations, and audited the code against it.[^43]

**Over time.** Where a per-change check used the ratified text (firstmate, no-mistakes), it stayed in daily use. Murmur's ratified vision went almost uncited, as above, so ratification alone did not keep it in use.[^25]

**Cost.** One interactive session per draft. FHFHockey's reconstruction came with 152 numbered owner decisions in one audit.[^43]

**When it does not apply or fails.** New repositories have no history to mine. A draft taken from what was built records the product, not the wish. Model-drafted intent that nobody ratified did harm: of 23 model-proposed UX items in jeffreyp/goread2, at least 11 were later closed as won't-do or superseded.[^44] Chapter [14](14-from-wishes-to-checklists.md) owns this comparison.

### Public claims kept at what is verified

**The idea.** Every promise the product makes (README numbers, release notes, help text, copy) must carry its evidence. What does not hold is downgraded or deleted.

**How it looks.** In Dicklesworthstone/asupersync an outside critique, issue #54 ("a good research kernel buried under a slop landslide"), led to a commit that calibrated the proof and cancellation claims.[^45] Dicklesworthstone/frankensqlite keeps a section "Documentation Invariants for Performance Claims" in its agent instructions.[^46] hatter6822/seLe4n keeps a claim index: "If a claim is not in this table, it is not a claim the project stands behind."[^47] goread2 removed "Priority support" from the UI because no process stood behind it.[^44] air-action-sports recorded the lesson "Deleting a fabrication beats correcting it".[^6] These five repositories have four independent owners: asupersync and frankensqlite share one.

**Over time.** Rules stayed. Sweeps did not finish: ruflo's audit was one-shot, and the old figures are still in 219 files.[^7] seLe4n's claim index lost its citation gate after v0.36.42.[^47]

**Cost.** Low for a rule; sweeping old text is expensive. Over-correction happens: air-action-sports' growth plan proposed deleting the home page's hero stats as false until the operator confirmed they were real and the batch was cancelled.[^6]

**When it does not apply or fails.** When claims are spread over many generated surfaces and the sweep is not mechanical.

### Scope defended: refuse, park, remove

**The idea.** Intent also says what the product is not. Out-of-intent proposals are closed with a reason, and features built beyond the intent are removed.

**How it looks.** goread2 closed model-proposed features with reasons such as "speculative UX backlog item ... no specific user need identified".[^44] beads removed its Agent Mail integration and mail commands in December 2025, months before its charter wrote down "stay small".[^27] Homespun deleted its workflow engine.[^4] Fusion made about 30 commits with "remove" in the subject between 2026-08-15 and 2026-09-30, among them task splitting, force-promote and a research command, and forbade agents to create missions unless asked.[^9]

**Over time.** Removal usually came after the build. beads' charter came seven months after the start; its evidence reader found that much of the early growth (daemon, RPC, Agent Mail, messaging) was later removed rather than prevented.[^27] Refusal at intake (goread2, no-mistakes' `closed-vision`) is in use at HEAD.

**Cost.** Work built and then removed, and a recorded reason per refusal.

**When it does not apply or fails.** When the charter arrives late. goread2's reader infers that refusal works there because one person decides everything.[^44]

### Which side moves, decided and recorded

**The idea.** When product and written intent disagree, someone decides explicitly whether to change the product or amend the intent, and records who decided. Some repositories fix the default direction in advance.

**How it looks.** seLe4n's default is the intent: when code and its description disagree "and the description is the *better* state … the remediation is **always** to implement the improvement. It is **forbidden** to weaken, dilute, qualify or rewrite documentation to match inferior code".[^47] FHFHockey: "The code must be audited against the owner's goal, not the goal rewritten to match the code."[^43] empirica went the other way. A docs-against-code sweep found the shipped prompt had contradicted Principle II since 2026-04-13. On 2026-11-16 the owner amended the principle, not the code: "A principle that is broken every day teaches that the principles are optional."[^23] firstmate amended a rule ("never to the pixels of today's UI") that its shipped product broke by parsing rendered terminal screens, and recorded the exception as "standing debt".[^20] In no-mistakes all five VISION commits are under the owner's account, and a contributor's carve-out was reverted.[^12]

**Over time.** Where the decision was recorded, it persists as a dated amendment. Where it was not, the intent document fell behind (planner's mission file).[^8]

**Cost.** Owner attention per finding. empirica took about six months to detect its contradiction and seven to amend it.[^23]

**When it does not apply or fails.** When nobody notices the disagreement. empirica's evidence reader judged that its contradiction was found only because a docs sweep happened to read the principle.[^23] Tools cannot make the call: one study found that checks "can show that code and spec disagree, but not which is wrong".[^48]

### Audit the whole product against its intent from time to time

Some owners had agents turn every promise into a numbered list and test each against the running product at a pinned commit. It is the one family that sees cumulative drift, and the most expensive; it was mostly run once. Chapter [14](14-from-wishes-to-checklists.md) tells these reality checks and the dated investigation in full.

### Reset when the drift is large

When drift was too large to repair row by row, some owners wrote a dated direction reset or set the product aside and rebuilt it against a restated intent. Avonic's post-mortem says "v1 was built to the wrong brief, and the brief was never revisited".[^32] tsz's rewrite is above. Chapter [15](15-tried-and-dropped.md) covers restarts. The cost is the work set aside: ZeromatterOSS/slug's restart moved its V1 code out of the root as "extraction/reference material", about five months of work by its evidence reader's count.[^49] None is old enough to show it avoided the original drift.

## Where the evidence disagrees or is thin

**Which side moves when product and intent disagree.** Repositories disagree. seLe4n and FHFHockey default to the intent, as does Spec Kit's `converge` command, which reads the spec "as the **sole source of intent**", though adopters ran it in 3 of 354 tasks.md files scanned.[^50] empirica and firstmate amended the intent to match the product in specific cases, and mcp_agent_mail_rust replaced its parity target outright.[^15] The literature does not settle it.[^48] Inferred: the repositories that default to the intent have an intent that is precise and external (a kernel specification, the owner's math); the ones that amended had principles that turned out unrealistic. In both camps the direction was a recorded decision by the intent's owner.

**Model-drafted intent: harmful, or fine once ratified?** Unratified model drafts did harm (goread2), and ratified drafts worked as daily yardsticks (firstmate, no-mistakes). Murmur's ratified draft was cited once more, in a research note, and nowhere else. Chapter [14](14-from-wishes-to-checklists.md) owns this disagreement.

**Is a standing intent document worth having?** Aider and goread2 ran without one while one person held the intent, and Aider's cost appeared when the owner stopped (above).[^11][^44] Murmur's well-made VISION.md went almost uncited,[^25] while firstmate's is cited in about 1,826 issues and PRs.[^20] Inferred: what differs is whether something runs the document on every change, not the document itself.

**Should the intent document carry its reasoning?** The packaged Vision method changed its mind. Its first version required "a durable answers file" holding the owner's verdicts on the hypotheticals, kept "next to the vision". On 2026-09-01 it banned that file and had its reasoning folded into the vision's prose. Within that PR, a first commit folded the verdicts into "principle-plus-rationale lines" and a second dropped that prescribed format, so the reasoning goes into prose in whatever form reads best.[^51] Adopters kept the record anyway: meshery/meshery, layer5io/sistent, Murmur and trillium/parlay committed answers, hypotheticals or evidence files, and sistent's committed evidence sheet already disagrees with its VISION.md.[^51] Murmur's answers file asks to be read before any future edit of VISION.md, and VISION.md has not been edited since.[^25] rakazo moved the other way from both: it split feature decisions out of the vision into PRODUCT.md because they "were accumulating in the vision".[^21] Published studies favour recording reasons, but they studied agent instruction files, not intent documents: one census found that "74.0% of directives carry none", and two studies recommend recording the reason, or the model version, for each instruction so it can be retired later.[^52] No repository shows whether a kept reason later helped anyone amend the intent or decide which side moves. [Chapter 16](16-packaged-methods-and-practice.md) gives the adopters' side.

**Per-change checks against periodic whole-product audits.** Each misses what the other sees. firstmate's per-change verdicts missed what an outsider found across 100 PRs. Periodic audits find gaps but are costly and rarely repeated ([14](14-from-wishes-to-checklists.md)). Project-NEXUS concluded that a per-change check must come first: "**Stop the drift first.** Put a check in place that compares, on every change, the calls React and web-uk make against what ASP.NET answers."[^14]

**Checks against judgement.** Machine checks held for countable intent (Project-NEXUS, graphty). Product feel, business rules and user flows are still checked by the owner's look or one-off agent audits (the-anchor, graphty, air-action-sports).

**Can simulated users stand in for the owner's look?** Three repositories had agents play users, and the results are mixed and thin. air-action-sports' first audit mapped each admin screen to personas drawn from its staff job descriptions. Its later admin workflow audit had 7 agent auditors trace each operator workflow through the code, and two adversarial cross-checkers re-checked 23 high-impact claims: "all 23 CONFIRMED". The findings were worked off in four sprints (#377 to #411) and the audit is marked closed, though the kiosk is still listed as dead at HEAD.[^53] In 2389-research/orrery, "Five pedantic personas reviewed the deployed app", graded it C- to D and ended with a P0 to P3 checklist. PRs #8 and #22 did the work, but none of the 17 checkboxes was ticked and the issue is still open.[^54] graphty's design studio scored the app against bars written in advance ("Five bars fail: 1, 3, 4, 8 and 9" in tier 5), but the owner's own look found what it did not, as told above.[^55] Inferred: the audit whose findings were confirmed and closed checked workflows against the code, with personas only as a map of who uses which screen. orrery's persona findings were acted on but never tracked, and graphty's simulated participants did not find what the owner's own look found. No repository compares simulated-user findings with what real users later hit.

**What is thin.**

- No repository or study compares outcomes with and without an intent check. Every "it held" here is read from history.
- The rule-by-rule per-change check is young and clustered: firstmate and no-mistakes share an owner, and sirix's was two weeks old.
- How often owners actually look at the product is recorded in one repository (fractalengine).
- Resets are too recent to judge.
- Some intent is kept out of the public repositories, so what owners do with it cannot be judged. firstmate's maintainer keeps plans and backlog in gitignored `data/`,[^20] and Nomi moved its TODO private on 2026-09-28.[^41]

## Related problems

- [01-underlying-ideas.md](01-underlying-ideas.md): I2, I3, I4, I8 and I10 recur here.
- [04-losing-the-thread.md](04-losing-the-thread.md): the queue of held verdicts and decisions waiting on the owner.
- [06-decisions-do-not-stick.md](06-decisions-do-not-stick.md): owner rulings marked apart from agent defaults, and where decisions live.
- [07-a-fix-keeps-coming-back.md](07-a-fix-keeps-coming-back.md): how ratchets work and fail.
- [08-documents-drift-from-code.md](08-documents-drift-from-code.md): documents that describe code, as opposed to wishes for the product.
- [13-cannot-read-everything.md](13-cannot-read-everything.md): outside references as a trust mechanism, and routing the owner's attention by class of change.
- [14-from-wishes-to-checklists.md](14-from-wishes-to-checklists.md): whole-product reality checks, model-drafted wishes, and whether a wish-by-wish checklist can show where the product stands.
- [15-tried-and-dropped.md](15-tried-and-dropped.md): restarts and resets.
- [16-packaged-methods-and-practice.md](16-packaged-methods-and-practice.md): the Vision method, spec kits' post-implementation checks, and standing product files in methods.

## Evidence

- [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md)
- [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md)
- [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md)
- [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md)
- [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md)
- [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md)
- [evidence/lraulin-planner.md](../evidence/lraulin-planner.md)
- [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md)
- [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md)
- [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md)
- [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md)
- [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md)
- [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md)
- [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md)
- [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md)
- [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md)
- [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md)
- [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md)
- [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md)
- [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md)
- [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md)
- [evidence/methods/vision.md](../evidence/methods/vision.md)
- [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md)
- [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md)
- [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md)
- [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md)
- [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md)
- [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md)
- [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md)
- [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md)
- [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md)
- [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md)
- [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md)
- [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md)
- [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md)
- [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md)
- [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md)
- [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md)
- [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md)
- [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md)
- [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md)
- [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md)
- [evidence/literature.md](../evidence/literature.md)

## Notes

[^1]: pmatos/jsse, `docs/specs/2026-07-16-math-random-design.md`, issue #255; prompt rule in `plan.md` line 70 and `impl.md` line 62; initial stub "deterministic for testing" in `src/interpreter/builtins/mod.rs` at `936624d5`; library-test harness generalised in #228 (2026-07-15), stub fixed in PR #261 (2026-07-16); see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^2]: bulletbiter99/air-action-sports, `scripts/verify-m5-completeness.js`, `dc65032` (3/95) and `a29c191` (95/95, the same day); `docs/admin-workflow-audit-2026-07.md` lines 29–31; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^3]: Hexalith/Hexalith.EventStore, `_bmad-output/initiative-eventstore/sprint-change-proposal-2026-10-09.md`@9fd66c6a lines 15-29; `archive/story-6-6-first-attempt/README.md`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^4]: nick-boey/Homespun, PRs #582 to #670 (2026-03-22 to 03-25; 25 subjects name the workflow feature, plus #630 and #633 for its step engine); `openspec/changes/archive/2026-04-16-remove-workflows/proposal.md`; see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
[^5]: sirixdb/sirix, `docs/DEVELOPMENT.md` §8 lines 329-340 (confirmed in the clone at `9ec118beb`); see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^6]: bulletbiter99/air-action-sports, #420 and next-session.md line 68 (testimonials); admin-workflow-audit line 5 (privacy policy); next-session.md line 122 (lesson); hero stats in `docs/growth-plan-2026-07.md` line 14 ("The hero-stat batch is CANCELLED"); see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^7]: ruvnet/ruflo, `docs/reviews/intelligence-system-audit-2026-05-29.md`; `git grep -l -E '150x|12,?500x' HEAD | wc -l` = 219 (the count includes the corrected CLAUDE.md tables); see [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md).
[^8]: lraulin/planner, `agent-os/product/mission.md` (created `d5a5a379`, last edited 2026-08-03); finance line count by `git ls-files -z src/lib/finances src/components/finances | xargs -0 cat | wc -l`; see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^9]: Runfusion/Fusion, `STRATEGY.md` (`8666c9fdc`, one commit); last plan citing it `docs/plans/2026-07-26-001-refactor-workflow-owned-lifecycle-plan.md` line 619 (`git grep STRATEGY.md HEAD -- docs`); `## Original Description` (#2129 `8fe122d77`); `## What This Delivers` (`c31c15a8c`; AGENTS.md l.38); removal wave FN-074, FN-245, FN-9331 (29 subjects matching `remove` on HEAD, author dates 2026-08-15 to 2026-09-30); missions restricted `aa3480e96`; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^10]: peterjpitcher/the-anchor-management-tools, `tasks/lessons.md` l.9; the ratchet-versus-business-intent judgement is the evidence reader's; see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^11]: Aider-AI/aider, 699 commit bodies with "# Context:" or "# Aider chat conversation:"; dropped in `20f730a67` (HISTORY v0.38.0); 168 open enhancement issues; no intent document in any commit, intent held by the owner and checked by his daily use; owner's last issue or PR comment 2026-05-23 (https://github.com/Aider-AI/aider/pull/5122); see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^12]: kunchenguid/no-mistakes: https://github.com/kunchenguid/no-mistakes/pull/1198; https://github.com/kunchenguid/no-mistakes/issues/1484#issuecomment-6205495606; https://github.com/kunchenguid/no-mistakes/pull/1322#issuecomment-6034397136; VISION.md drafted and landed in #524; 364 captain-hold marker comments on 90 items, about 274 of them restamps, counted with jq over the comment corpus; the "which VISION clauses" gap and the long-comment cost are the evidence reader's findings; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^13]: MrLesk/Backlog.md, `MANIFESTO.md` (`4c1bfedc`); the whole-product gap is the evidence reader's finding; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^14]: jasperfordesq-ai/Project-NEXUS, `CURRENT_ASPNET_CONTRACT_STATUS.md` lines 20–32; `docs/VOICE-AND-TONE.md` and `check-cold-wording.mjs` (906 → 161); `aspnet-backend/docs/ROADMAP.md@7c62a34dc` lines 24–26; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^15]: Dicklesworthstone/mcp_agent_mail_rust, `ae6715e1` (2026-08-27) and AGENTS.md; see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^16]: AntaresAndBharani/crosstrainingapp, `git log --since='2026-10-06 00:00:00 +0200' --until='2026-11-14 00:00:00 +0100' --format=%s | grep -icE 'weight|pace|forecast|estimat|momentum|velocity|expected today'` (25 of 40; a bare `--since=<date>` takes the current time of day and gives other counts) and SPEC-008 (forecast card); spec `Input:` lines in `specs/*/spec.md`, ended with Spec Kit's removal in PR #724 (`ce8062d`); grill-me and HTML mockup approval gate from the external `e2e-sdlc` skill and rule 01; see [evidence/AntaresAndBharani-crosstrainingapp.md](../evidence/AntaresAndBharani-crosstrainingapp.md).
[^17]: skyoxu/lastking, `t1-t46-m1-wiring-audit.md` §8 line 132 ("T41-T46 can be treated as complete"); `docs/gdd/battlemapscreen-epics.md` and 17 other `docs/gdd/` files added in `e6d1e6a` (2026-05-05); see [evidence/skyoxu-lastking.md](../evidence/skyoxu-lastking.md).
[^18]: saurabhav88/EnviousWispr, #4506; DESIGN.md with `DesignTokensSyncTests` and `DesignLiteralRatchetTests`; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^19]: kunchenguid/firstmate, `AGENTS.md` line 393; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^20]: kunchenguid/firstmate, `VISION.md` lines 77-78 (`74230fcd`, #1997, "cmp VISION.md approved-draft PASS"; amended `90cd351a`, #5001); the pixels rule at `76355e20` line 63, amended to lines 63-66 ("standing debt"); triage stamps from issue #106 on, about 2,984 threads mentioning `contract-class` (search API); issue search `repo:kunchenguid/firstmate "VISION.md"` = 1,826 items, counting items whose body or comments match, not distinct verdicts (see [evidence/methods/vision.md](../evidence/methods/vision.md)); private `data/` per AGENTS.md section 1; see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^21]: elie222/rakazo, `VISION.md` at c3678c9 lines 59-60; `git log -S'VISION.md' -- AGENTS.md` empty; reviewer pointing is the evidence reader's finding; split into PRODUCT.md in https://github.com/elie222/rakazo/pull/3983; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^22]: graphty-org/graphty-monorepo, root `CLAUDE.md` at `5b94799509` lines 11-12 (Architectural Principles); see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^23]: EmpiricaAI/empirica, `docs/architecture/SENTINEL_CONSTITUTION.md` lines 200-203 and 55-82; `f83597648` (finding, 2026-10-13); `3c1b3e472` (amendment, 2026-11-16); the "happened to read it" judgement is the evidence reader's; see [evidence/EmpiricaAI-empirica.md](../evidence/EmpiricaAI-empirica.md).
[^24]: Vision method adoption table: firstmate `74230fcd` 2026-08-09, last `90cd351a` 2026-09-19, 617 commits after; rakazo #603 2026-09-04, last `595886c5` 2026-11-08 (`git rev-list --count 595886c5c..c3678c9` = 2,915; the evidence file gives 2,913); see [evidence/methods/vision.md](../evidence/methods/vision.md).
[^25]: TeFuirnever/Murmur, `VISION.md` (`7e174a0`, one commit); `docs/vision-answers.md@f742a1d`; citation search by `git log --grep` and `git grep VISION.md`; the one later mention is `docs/research/2026-09-26-seaco-onnx-feasibility-spike.md@f742a1d` line 98; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^26]: kenn-io/msgvault, PRODUCT.md (`9cc39bde`, one commit; `git grep PRODUCT.md` returns nothing); see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^27]: gastownhall/beads, `engdocs/PROJECT_CHARTER.md` l.8-9 (`7044802d6`, 2026-05-13); removals `83ae11050` (2025-12-17), `4fa0866fc` (2025-12-20); Go files by `git ls-tree -r --name-only <ref> | grep -c '\.go$'` (989 at v1.0.0, 4,246 at HEAD); the "removed rather than prevented" judgement is the evidence reader's; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^28]: sirixdb/sirix, `.github/pull_request_template.md` lines 35-62; Vision check added in `b2f7599e4` (#1479, 2026-11-22), HEAD studied `9ec118beb` (2026-12-06); https://github.com/sirixdb/sirix/pull/1508; https://github.com/sirixdb/sirix/pull/1552; branch protection read from `gh-axi api repos/sirixdb/sirix/branches/main`; see [evidence/sirixdb-sirix.md](../evidence/sirixdb-sirix.md).
[^29]: kunchenguid/firstmate, https://github.com/kunchenguid/firstmate/issues/4873 (body and the comment of 2026-09-20); PR #5001 (`90cd351a`); https://github.com/kunchenguid/firstmate/pull/5872 (`49a218bb`, 2026-09-27; AGENTS.md 12,206 to 6,845 words by `git show <rev>:AGENTS.md | wc -w`; "The prune commit cites 'Backpass memory optimization', not the vision; link is Inferred", [evidence/methods/vision.md](../evidence/methods/vision.md)); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^30]: quarto-dev/q2, `claude-notes/instructions/q1-feature-porting.md` @ d7626915; `parity` label count from the strand snapshot; see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^31]: storytold/vectorcraft, labels listed in https://github.com/storytold/vectorcraft/issues/11379; `README.md`@HEAD, Status section ("self-assessed"); see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^32]: wdcossey/Avonic, `tools/ionic-api.js`; PROCESS.md l.55-57; ADR 0002; `docs/LESSONS_LEARNED.md` §1.4; see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^33]: tsz-org/tsz, `scripts/conformance/conformance-snapshot.json` read at each commit touching it (values on 2026-03-09 range from 81.3% to 82.1%); the 2026-01-31 count from the subject of `3f8f3bf687`; goal line at the top of every AGENTS.md version (e.g. `ac7af7f193`: "Match `tsc` behavior exactly"; HEAD: "match `tsc` exactly"); see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^34]: tsz-org/tsz, https://github.com/tsz-org/tsz/issues/16310; https://github.com/tsz-org/tsz/issues/16311; README conformance marker backed by `conformance-snapshot.json`@0b4641ac28; draft PR #17847; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^35]: tsz-org/tsz, `refs/pull/17847/head:docs/plan/ROADMAP.md` (`259efa1b9d`), sections "Why The Reset Exists", "What Survives" ("lowering the old floor") and "Scoring During The Rewrite"; see [evidence/tsz-org-tsz.md](../evidence/tsz-org-tsz.md).
[^36]: voonhous/crforge, `conformance/reference-expectations/<version>.json` (3 files at `ae8017e6`); the "redone for every client" limit is the evidence reader's; see [evidence/voonhous-crforge.md](../evidence/voonhous-crforge.md).
[^37]: graphty-org/graphty-monorepo, `tools/check-special-layers.mjs` and `graphty/special-layers-baseline.json` (#5905; rows counted at each first-parent commit touching it); `visual-review-approvals/*.json`; CLAUDE.md lines 395-397 (ACTION NEEDED); `design/ui/studio/tier5/owner-feedback-2026-11-01.md`; `.claude/skills/design-studio/SKILL.md`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^38]: exponential-im/exponential, `dev-docs/AGENT_PRINCIPLES_AUDIT.md` at `94dcb693` and HEAD; requirements workflow header (`exponential-requirements.yml`); see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^39]: youngbryan97/aura, REQUIREMENT_CONTROL_PLANE.md (rule 7, "Evidence expires when its subject changes"); `b0ce27cf2` body ("59 of the 64 ledger entries are stale-evidence"); `docs/AURA_REMAINING_DOCKET.md` (313 requirements); `docs/AURA_PROGRESS.md` at `e57acb3eb`, `10c55d994`, `b0ce27cf2` and `a232e2db0`; see [evidence/youngbryan97-aura.md](../evidence/youngbryan97-aura.md).
[^40]: Hexalith/Hexalith.EventStore, `0eaa531a` (2026-11-29); quote from `_bmad-output/planning-artifacts/sprint-change-proposal-2026-11-29.md` line 37 at that commit; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^41]: aqm857886159/Nomi, execution-modes §2 and `check:board-parity` (repository studied at `af44312`); `docs/roadmap/TODO.md` moved private in `cb4076b2e` (2026-09-28); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^42]: Escherbridge/fractalengine, `conductor/product.md`@7122f1e:91-93 and 130-131; see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^43]: FHFHockey-dev/fhfhockey.com, `OWNER-INTENT-SKO-VUDU.md` (`c05df316e`); `OWNER-DECISIONS.md` (decisions 1–152) in `tasks/artifacts/calculation-inventory-2026-11-10/master/`; see [evidence/FHFHockey-dev-fhfhockey.com.md](../evidence/FHFHockey-dev-fhfhockey.com.md).
[^44]: jeffreyp/goread2, intent held by the maintainer, not in a written vision; UX items from `1469dd32` closed as won't-do or superseded (gr-69 to gr-83, reason quoted from gr-81); "Priority support" removed in `55682aee`; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^45]: Dicklesworthstone/asupersync, https://github.com/Dicklesworthstone/asupersync/issues/54; `04d5aed28`; see [evidence/Dicklesworthstone-asupersync.md](../evidence/Dicklesworthstone-asupersync.md).
[^46]: Dicklesworthstone/frankensqlite, AGENTS.md lines 207-215 (heading added in `621780052`); see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^47]: hatter6822/seLe4n, `docs/CLAIM_EVIDENCE_INDEX.md` (gate `check_claim_evidence_citations.py` until v0.36.42); implement-the-improvement rule in CLAUDE.md, `81b5f881f`; see [evidence/hatter6822-seLe4n.md](../evidence/hatter6822-seLe4n.md).
[^48]: Agarwal et al., "Spec-Driven Development as Prescribed and as Practiced", arXiv 2608.25202 (verified); see [evidence/literature.md](../evidence/literature.md).
[^49]: ZeromatterOSS/slug, `V1_ARCHIVE.md` ("Treat V1 implementation code and old plans as extraction/reference material"); "about five months of work" is the evidence reader's estimate; see [evidence/ZeromatterOSS-slug.md](../evidence/ZeromatterOSS-slug.md).
[^50]: Spec Kit, `templates/commands/converge.md` ("APPEND-ONLY, NEVER REWRITE"); 3 of 354 adopter tasks.md files with a real `## Phase N: Convergence`; see [evidence/methods/spec-kit.md](../evidence/methods/spec-kit.md).
[^51]: kunchenguid/vision, `c69a699` (answers file required: "The answers file is durable calibration material; tell the author to keep it next to the vision."); `7a20c38`, https://github.com/kunchenguid/vision/pull/2 (answers file banned; commits `0122e02d` and `fdd33a59` add, then drop, the "principle-plus-rationale line format"); adopters meshery/meshery `a81bcaee` (VISION.answers.md, VISION.hypotheticals.md), layer5io/sistent `9cc186c6` and `960c22e0` (`docs/vision/vision-evidence.md`, `docs/vision/vision-hypotheticals.md`), trillium/parlay `6b99e65a` (VISION-answers.md); see [evidence/methods/vision.md](../evidence/methods/vision.md).
[^52]: Study 12, "What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md", arXiv 2610.31715; study 1, "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095; study 5, "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578 (all verified; the recommendation is under "Agree: reasons are rarely recorded"); see [evidence/literature.md](../evidence/literature.md).
[^53]: bulletbiter99/air-action-sports, `docs/audit/07-admin-surface-map.md` (JD-derived personas against the admin surface); `docs/admin-workflow-audit-2026-07.md` lines 21–25 (9-agent workflow, "all 23 CONFIRMED"); sprints 1–4 in #377–#411; kiosk "documented as dead end-to-end" at next-session.md line 227; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^54]: 2389-research/orrery, https://github.com/2389-research/orrery/issues/7 (17 checkboxes, all unticked); PR #8 "fix: UX audit P0+P1" and PR #22 "knock out issue #7 P0 fixes"; see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^55]: graphty-org/graphty-monorepo, `design/ui/studio/tier5/report.md`; `design/ui/studio/tier5/owner-feedback-2026-11-01.md`; studio activity by `git log --format=%ad -- design/ui/studio`; `.claude/skills/design-studio/SKILL.md`; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
