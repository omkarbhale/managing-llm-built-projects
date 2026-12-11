# Decisions I made do not stick

This chapter covers decisions that were made and then lost, undone, contradicted or quietly re-made: a rule the agent never saw, a ruling copied into two files that later disagree, a deliberate oddity "fixed" by the next session, or a choice an agent made that now reads like one the owner made. The size of the queue of decisions waiting on the owner belongs to [04](04-losing-the-thread.md), growth of the instruction file to [10](10-instructions-keep-growing.md), and intent documents to [05](05-product-drifts-from-intent.md).

What to do about it, rather than what happened: [playbook 06](../playbook/06-decisions-do-not-stick.md) gives the steps for checking whether you have this problem, setting up what helps, repairing what has drifted, and keeping it from coming back.

## In brief

- An agent proposes what was ruled out, a record contradicts the code, or two live files disagree. [How to recognise it](#how-to-recognise-it)
- Decisions are rarely unrecorded. Five inferred kinds: the worker never sees it, a stale copy wins, nobody ratified an agent's decision, a deliberate oddity gets "fixed", or the owner changed their mind. [Why it happens](#why-it-happens)
- Record stores fail when nothing points the worker at them. Many stall at one to five records; others explode under agents. [A record store that the reading path points to](#a-record-store-that-the-reading-path-points-to)
- Dated rulings in the instruction file are the sample's most common practice (about 25 independent owners). Each is a second copy; copies decayed when decisions changed. Behind a pointer a ruling is read less; the evidence settles neither. [Rulings in the instruction file, dated, with owner and reason](#rulings-in-the-instruction-file-dated-with-owner-and-reason)
- Checks work for code-level patterns. Tests that pin text failed: at Fusion, agents re-added a deleted directive to satisfy a test. [Enforcing the decision with a check, and the text-pinning trap](#enforcing-the-decision-with-a-check-and-the-text-pinning-trap)
- Marking agent defaults provisional until the owner ratifies them costs owner time and queues; one fractalengine session resolved 64 entries. [Owner rulings marked apart from agent defaults, and executors that stop at open decisions](#owner-rulings-marked-apart-from-agent-defaults-and-executors-that-stop-at-open-decisions)
- Disputed: whether reversals are a problem, and whether settled decisions may be challenged. Nothing measures how often settled questions reopen before and after a practice. [Where the evidence disagrees or is thin](#where-the-evidence-disagrees-or-is-thin)

## How to recognise it

- You hear yourself say "we decided this already", or an agent proposes the very thing you ruled out. In Dicklesworthstone/mcp_agent_mail_rust, an agent status file listed "Fix `send_message` broadcast behavior" as done on the same day a rule was added to AGENTS.md telling agents never to enable broadcast and not to "fix" the code that blocks it.[^1]
- A decision record says one thing and the code another: an ADR (architecture decision record) reads "Accepted" for a feature that was removed, or "Proposed" for one that shipped.[^1][^2]
- Two files state the same decision differently, and both are live.[^3]
- Something deliberate looks like a bug to anyone who does not know the history.[^4]
- You cannot tell which choices you made and which an agent made.
- The decision folder stopped after one or two records, or grows faster than anyone reads it; numbers get used twice.

## Why it happens

Most repositories studied write decisions down somewhere. The problem is rarely that nothing was recorded. The cases fall into five kinds that need different answers: the worker never sees the decision; a stale copy or status is taken as authority; an agent made the decision and nobody ratified it; an agent "fixes" a deliberate oddity; or the owner changed their mind on purpose. This sorting is an inference from the cases below.

**The record is not where the next worker looks.** Aider-AI/aider is the plainest case. Its CONTRIBUTING file says "No Type Hints" (line 164). No agent instruction file exists in any commit, so nothing committed puts that rule in front of the model that writes much of aider's code. All 22 return-annotated function lines in `aider/` are blamed to commits attributed to aider itself.[^5] One caveat: aider's local configuration is gitignored, so a local conventions file may have existed. The same gap shows in 2389-research/orrery, whose CLAUDE.md never mentions its `docs/adr/` folder,[^6] and in elie222/rakazo, whose AGENTS.md has never mentioned PRODUCT.md, where its product decisions live.[^7] Nothing in the decision-records method itself makes a reader consult the log.[^8] This is [I4](01-underlying-ideas.md).

**Copies diverge, and the stale copy wins.** In peterjpitcher/the-anchor-management-tools the large-group deposit threshold moved 7 → 10 → 15 → 7 between 2026-03 and 2026-12. A ruling on 2026-06-28 ratified 10, noting that "live code is authoritative". The code moved to 15 on 2026-08-09, but CLAUDE.md kept the old figure until 2026-09-04, when a commit recorded the cost: "two separate audits took the stale figure from here as authoritative, and one reported a finding against the wrong number. An instruction file that contradicts the code invites someone to 'fix' the code back". On 2026-12-06 the owner moved the threshold back to 7.[^9] These were changes of mind, not lost decisions, but the instruction file was a second, stale copy each time. jasperfordesq-ai/Project-NEXUS prepended the same dated banners to 30 files after one audit, and `web-uk/AGENTS.md` notes that an earlier correction reached its sibling CLAUDE.md but "this file was missed".[^10] This is [I5](01-underlying-ideas.md). One verified study found that 18% of checkable dependency rules in context files were already broken on the day they were written.[^11]

**Status rots inside the decision store.** TeFuirnever/Murmur's ADR-007 calls FTS5 search "Accepted", though FTS5 was removed on 2026-08-15.[^2] spec-kitty/spec-kitty found "Four Accepted ADRs still describe the pre-Convergence world and now govern deleted subsystems, which actively misleads any reader who trusts the decision record".[^12]

**Agents fill gaps with decisions.** climate-federation/legoESM wrote a rule because agents "fill gap in task with plausible decision instead of question. Decision usually defensible — exactly why it go unchallenged and unnoticed."[^13] At rue-language/rue the agent itself, in a Claude-authored post on the project blog, listed "Language-design decisions I made under 'the spec is silent'".[^14] A verified audit-trail study found: "Where the orchestrator decided alone, it mostly decided in favour of continuing."[^15] This is [I10](01-underlying-ideas.md).

**A deliberate choice looks like a bug.** bulletbiter99/air-action-sports wrote into decision D16: "it reads like a seeding bug, and the obvious 'fix' is to grant `customers.write`. It is deliberate".[^4] Without its reason beside it, a deliberate oddity gets "fixed back" ([I6](01-underlying-ideas.md)).

**Some reopening is the owner changing their mind.** nick-boey/Homespun went through four UI stacks, five agent harnesses, four trackers and three spec regimes in five months, mostly between January and March 2026; its decision records date from April.[^16] HadrienT/quant-modeling changed its Yahoo Finance fallback policy three times and wrote each change down.[^17] At the-anchor, the threshold moves described above were changes of mind too.[^9] The inference is that early on much "reopening" is learning, and what differs is whether the reversal is written down. Whether such reversals count as a problem at all is open; see the disagreements below.

## What people do about it

### A record store that the reading path points to

**The idea.** One entry per decision (context, choice, alternatives, status) in a fixed place, so "why is it like this" has one answer, with the instruction file pointing to it.

**In real repositories.** rvdbreemen/OTGW-firmware keeps 311 ADRs with machine-readable front matter (`status`, `binding`, `gate`, `supersedes`), a governance lint and an index check in CI.[^18] exponential-im/exponential writes ADRs only when a decision is hard to reverse, surprising and a real trade-off, and tells agents: "If your work contradicts an existing ADR, flag it explicitly in the PR description — never silently override".[^19] rue's script rejects "a ratified ADR whose body Status still reads as a draft" and regenerates the index.[^14]

**Over time.** Two shapes recur. Many stores stall at one to five records, and decisions migrate to where agents already look: orrery stopped at one ADR;[^6] Dicklesworthstone/frankensqlite's register and two ADRs stopped on 2026-03-18, and owner decisions moved into AGENTS.md and tracker items;[^20] mcp_agent_mail_rust wrote three ADRs in 2026-02 and none since;[^1] graphty-org/graphty-monorepo wrote 54 records in five weeks, then one more.[^21] Agent OS's author dropped its decision log as "rarely used".[^22] Other stores explode under agents: OTGW added 84 ADRs in 2026-11 alone,[^18] and pmatos/jsse has 46 ADR files dated within three days.[^23]

**Cost.** Ceremony, an index, numbering, status upkeep, and reading: one user reported that 68 ADRs come to about 205k tokens per pull request for a reviewer reading them all.[^8] Its evidence reader judges rue's 98 records more than one person can reread.[^14]

**When it fails.** When nothing points the worker at the store (orrery, rakazo), when status is free text that nothing checks, and when parallel agents number records. It does not fit small rulings: wdcossey/Avonic keeps per-control reasoning in each PR and its `PLAN.md`, and ADRs only for "the ones that future controls inherit".[^24]

### Rulings in the instruction file, dated, with owner and reason

**The idea.** Write the owner's ruling into the text every session loads, with who decided and when, often with a warning against "fixing" it.

**In real repositories.** mcp_agent_mail_rust added "NEVER ENABLE BROADCAST MESSAGING ... DO NOT REMOVE OR 'FIX' IT" on the day broadcast was disabled, the commit says to stop "future agents from 'fixing' the error-returning code path"; earlier that day an agent had recorded "fixing" broadcast behaviour.[^1] frankensqlite writes "Owner decision (2026-09-01, bd-0p0sp): Actions stays off".[^20] orrery gives the reason: "Agents repeatedly try to 'simplify' this by collapsing stages without understanding why they exist ... **Do not.**"[^6] graphty carries about 38 dated owner or incident citations and a standing-rules file "so that agents stop asking him about the cases they cover".[^21] It is the most common practice in the sample, seen under about 25 independent owners.

**Over time.** Stalled record stores moved here (frankensqlite, mcp_agent_mail, graphty). The copies then decayed when decisions changed: the-anchor's threshold,[^9] and erpvarsha-star/forge-os-trial's "Payroll math is frozen", after which the engine changed five times on owner decisions with the rule left unchanged. In forge-os, decision sections made up most of CLAUDE.md's growth.[^25]

**Cost.** Every ruling is a second copy that must change with the code, and the file grows ([10](10-instructions-keep-growing.md)). This is the trade-off between [I4](01-underlying-ideas.md) on one side and [I5](01-underlying-ideas.md) and [I7](01-underlying-ideas.md) on the other: in the always-loaded file a ruling is seen but adds a copy and growth; behind a pointer it is single but read less. The evidence shows both costs and settles neither.

**When it fails.** It suits short, stable rules that bind every session (an inference from the cases), and failed when the decision changes often (the-anchor), sits in several files (Project-NEXUS), or turns the file into a decision log (forge-os).

### The reason and the decision id at the point of use

**The idea.** Write why, and which decision, next to the code or guard that carries it, so whoever edits that line meets the reason.

**In real repositories.** the-anchor cites owner decisions in code comments, often by id ("owner decision D33", "BK-119"): 361 source files contain "owner decision" or the owner's first name with a date.[^9] saurabhav88/EnviousWispr's `.gitignore` says "founder decision 2026-07-05, #1329".[^26] storytold/craft-libs had a house rule, "Guards say why", from 2026-11-06 until a shared rule block replaced its house rules on 2026-11-20.[^27] Murmur requires tagged comments that "explain root cause or rationale so future readers don't need git history", 577 of them.[^2]

**Over time.** Kept wherever seen, but comments rot like any copy. In exponential, "The stale 'PRD body' comment led an agent to file a ticket proposing to collapse the PRD into the feature", against an ADR.[^19] rakazo has three code comments still sending readers to VISION.md for decisions that moved to PRODUCT.md.[^7]

**Cost.** Murmur's tag lines are about 3% of its product lines.[^2] Ids whose register is not in the repository leave numbers without text, as at the-anchor, where the register that defines the D- and BK- ids was not found (its evidence reader infers it lives outside the repository).[^9]

**When it fails.** It suits decisions that govern one place in the code, not product-level or cross-cutting ones.

### Enforcing the decision with a check, and the text-pinning trap

**The idea.** Turn the decision into a test or gate that fails when it is broken ([I3](01-underlying-ideas.md)).

**In real repositories.** OTGW wrote ADR-080 after a review found 19 `String` uses in hot-path files against a "binding" ADR: "The rule was binding on paper and guideline in practice." ADR-080 requires each accepted ADR that declares a code-level pattern to have a check within one PR cycle, or be labelled guideline-level.[^18] Coverage stayed partial: of the 311 ADR files, 12 carry `binding: true` with a named gate and 24 name a gate at all.[^8] The 10 of those 12 that are Accepted form the binding list in CLAUDE.md, and a test fails when that list differs from the front matter.[^18] ADR-080 says system-level choices "are not amenable to automated checks in the same way".[^8] jeffreyp/goread2 shows the passive form: a naming decision survived its removal from the docs because deploy workflows "still key off the staging-<sha> prefix".[^28] A verified study: "For any invariant that can be written in code, a deterministic pre-commit check therefore remains the only reliable defence."[^29]

**Over time: the trap.** In Runfusion/Fusion, the owner added a "Buttons Are Frozen" directive to AGENTS.md on 2026-05-13, and a later task pinned it as a required anchor in an invariants test. The owner deleted it on 2026-06-02. Two unrelated agent tasks re-added it to satisfy the test. The owner deleted it twice more, and the anchors were dropped on 2026-06-13. Fusion then ruled: "Tests Assert Behavior, Never Source Text Or Comments".[^30] OTGW had earlier removed language-model workflows that checked pull requests for ADR compliance (2026-03-19, no reason given); deterministic gates followed from 2026-04-19.[^18] monocongo/climate_indices, outside the sample, deleted a source-grep compliance suite because "'the source contains this string' is not evidence about the public API".[^8] Over-enforcement fails too: in kunchenguid/no-mistakes, a contributor made recorded human decisions standing obligations re-checked every round, and it was reverted on 2026-09-25 because it "dead-ended runs" and "overfits one failure mode".[^31]

**Cost.** A check per rule, and its upkeep.

**When it fails.** It works for code-level patterns a scan or behaviour test can detect. It fails when the check pins text, when it is advisory (Fusion's line cap runs `continue-on-error`[^30]), and for product direction, priorities or process.

### Telling the reviewer what is settled

**The idea.** Write settled decisions into the review agent's instructions, so automated review stops raising them.

**In real repositories.** kenn-io/msgvault's reviewer config accretes "Do not flag" paragraphs for documented design decisions; it grew from 4 to 84 lines over 16 commits.[^32] kunchenguid/firstmate's reviewer rules exist "so that a decision already argued out on one pull request is not re-litigated on the next one", and warn that "a rule with its conditions dropped stops being a decision and becomes a blind spot".[^33] no-mistakes, by the same owner, injects "Settled questions on this branch (do not re-raise)" into reviewer prompts.[^31]

**Over time.** msgvault kept growing.[^32] Firstmate's file has held one rule since 2026-08-22.[^33]

**Cost.** One more copy of each decision, in a file that grows: msgvault's went from 4 to 84 lines. Its evidence reader notes that decisions recorded only in the reviewer guidelines are invisible to humans reading the docs.[^32]

**When it fails.** It needs a reviewer bot on every change. It fails when a suppression outlives its premise or was wrong from the start. msgvault's guidelines told the reviewer that anyone with API access is privileged, "so a delegated agent token reading outside its grant would not be reported"; the guideline was corrected on 2026-11-01.[^32] The Superpowers method forbids a close relative, a controller agent coaching its reviewer subagent: "If the prompt you are writing contains "do not flag," "don't treat X as a defect," "at most Minor," or "the plan chose" — stop".[^34] No repository in the evidence measures how many real defects a "do not flag" rule hid, or how many repeat findings it saved. Evidence for the practice is two owners; whether to coach the reviewer at all is debated in [13](13-cannot-read-everything.md).

### Do-not-reopen lists and reopening conditions

**The idea.** List what was confirmed, ruled out or tried and failed, so the next session does not redo it. Some repositories also record what would justify reopening a decision.

**In real repositories.** smsharma/clax keeps "## Confirmed correct (do not re-investigate)" and "## Failed approaches (do not re-attempt)" in its progress log; its CLAUDE.md requires failed approaches to be recorded "so they aren't re-attempted".[^35] frankensqlite's negative-results ledger holds 1,038 entries; an audit of whether rejected ideas rested on void measurements found only 10 of 583 void, because the repository had "already ran this exact audit, four months before".[^20] That is the only measured persistence result in the evidence. Reopening conditions appear as single lines: storytold/craft-common-actions' one ADR says "If winit settles on libdbus for portal drops anyway, we revisit this decision";[^36] gastownhall/beads marks records "settled — do not relitigate without new information".[^37]

**Over time.** The lists were kept and needed a way out: clax reopened one entry with a SUPERSEDED note ("Do not revert ... on the strength of this entry alone"),[^35] and frankensqlite's ledger grew an index for "Verdicts whose scope is narrower than their wording".[^20] No recorded reopening condition was seen firing. aqm857886159/Nomi gave every rule `review_on: 2026-12-01`; the date passed with no recorded review.[^38]

**Cost.** One line per entry, but the lists grow: clax's log is 4,386 lines.

**When it fails.** The cases are empirical questions (bugs ruled out, approaches measured). It fails when a verdict claims more than its evidence or conditions change and nobody re-tests.

### Owner rulings marked apart from agent defaults, and executors that stop at open decisions

**The idea.** Mark who decided, treat agent decisions as provisional until ratified, and keep deciding apart from executing: an open product or design question goes to the owner instead of being settled by a worker ([I10](01-underlying-ideas.md)).

**In real repositories.** Escherbridge/fractalengine tags agent-taken defaults `[DEFAULTED]` and owner calls `[USER]`: "Register entries are **never treated as settled until the user ratifies them**". It started with 72 entries, 38 defaulted. One session with the owner on 2026-10-13 resolved 64: 14 superseded, 28 ratified as written, 22 decided.[^39] Hexalith/Hexalith.EventStore's log tags "decision by assistant", and the owner later retired some of those decisions.[^40] legoESM answered its problem with "ABSOLUTE RULE — NO UNASKED CHOICES" (2026-08-21) and an end-of-task "ASKED / VOTED / UNASKED" list.[^13] On the executing side, rue: "Do not independently implement a feature or ADR-gated design that still needs a maintainer decision".[^14] quarto-dev/q2: "Phase 1 exists to decide — with the user ... Phase 2 executes those decisions without re-litigating them".[^41]

**Over time.** Since 2026-11-03 legoESM sends detail decisions to a majority vote of two models and the author; commits recording votes went from 1 in 2026-07 to 281 in 2026-11.[^13] singlepagestartup/singlepagestartup put content-hash confirmation stamps on intent documents and removed them on 2026-11-01 after they cascaded to "43 of 53 documents" and the "signal became noise".[^42] fractalengine still has four entries open: three need an action from the owner, not an answer, and one waits because the owner did not accept the proposal put to him.[^39]

**Cost.** Owner time, and queues: storytold/wordcraft has 299 open issues labelled `needs decision`; storytold/photocraft has 363 open (391 counting closed ones).[^43] Queue load is covered in [04](04-losing-the-thread.md).

**When it fails.** The cases are projects where agents run long without the owner and the owner can ratify in batches, as in fractalengine's single session. Where the owner does the work alone there are few agent defaults to mark. Ratifying stalls when it needs an action from the owner rather than an answer (three of fractalengine's four open entries). These limits are inferred from the cases.

The same split applies when a model drafts rules or intent from the owner's statements: drafts the owner approved are in [05](05-product-drifts-from-intent.md#intent-drafted-from-history-then-ratified-by-the-owner), drafts nobody approved in [14](14-from-wishes-to-checklists.md#intent-drafted-by-a-model-and-never-ratified), which also states the open disagreement over model-drafted intent.

### Explicit supersession, or one current statement with history in git

**The idea.** When a decision changes, either the new record names what it replaces and the old one says so, or one living statement is edited in place and git holds the past.

**In real repositories.** gematik/zero-lab links both ways ("Superseded by decision-14"; "This supersedes decision-7").[^44] abdelrahmannasr/yadflow keeps superseded rows under their numbers "because code cites them": "**Superseded (2026-11-17).** … this row used to say 'MIT, permanently'".[^45] MrLesk/Backlog.md is the counter-case: decisions reverse deliberately but no record links old to new (its evidence reader's inference), and its one decision record is stale.[^46] On the other side, rakazo's PRODUCT.md says "Update the relevant section when a product decision changes; Git history preserves replaced decisions", and 16 of the 17 changes to VISION.md and PRODUCT.md arrived in the feature pull request that carried the code.[^7]

**Over time.** storytold/craft-contrib tried both. It adopted immutable RFCs on 2026-11-15 so readers could tell "which parts were reviewed and accepted". Three weeks later one-line rule changes were producing 44- to 89-line RFC files and "RFC-0000's current text has to be pieced together from four files", so it switched to in-place amendment and deleted seven RFC files.[^47] The mattpocock/skills ADR guide moved the same way on 2026-11-30, deleting superseded ADRs and the status field "since it went stale".[^8]

**Cost.** Supersession costs discipline and volume. Editing in place puts reasons in git, which agents rarely search: goread2's rules send decisions to commit messages or tracker issues, never to `docs/`, and its evidence reader notes that "decisions in commit messages are not discoverable except by `git log` search".[^28]

**When it fails.** Supersession fails when one side is not updated, or when nothing checks the code: zero-lab's decision-10 keeps its title and `accepted` status though the helper tasks were deleted and no helper exists at HEAD; only an amendment appended on 2026-11-02 (`78d55e9f`), which moves critical flows to Go-native libraries and leaves "what remains of the helper" to be decided per flow, records the change.[^44] The living statement fails when someone needs the rejected alternative.

### Moving decisions out of chat and private memory

**The idea.** A decision kept in a conversation, a personal memory store or a gitignored file does not bind the next session, another harness or another person. The repositories below moved such decisions into tracked text.

**In real repositories.** lraulin/planner found that a budget rule "lived only in Claude's private memory, so every other harness started from the opposite default", and that a second decision "was likewise memory-only"; it moved both into the repository.[^48] williamblair333/Uncle-J-s-Refinery promoted a rule into CLAUDE.md after a fresh session acted on an approval given only in a chat room: "the rule lived only in state/agent-chat/SETTLED.md and memory".[^49] q2's memory policy says project memory "does not sync to colleagues, does not appear in code review", and flags "an architectural decision ('we chose X over Y')" as belonging in the repository.[^41]

**Over time.** No promotion was seen reversed, though the windows are short (planner's since 2026-10-30, Uncle-J's since 2026-12-08). The alternative, searching history instead of curating it, has its own churn: gastown's memory tool is reported broken.[^3]

**Cost.** No repository measures it. The cases show two costs. The promoted text lands in a file every session loads and competes for room there. q2's memory policy itself added 43 lines to CLAUDE.md (452 → 495) on 2026-04-20.[^41] planner moved the budget rule and two memory-only git gotchas into AGENTS.md, and the other decision into a code comment, in the same commit that moved other text out, taking the file from 240 to 227 lines.[^48] Finding what still lives only in private memory takes an audit or an incident. planner found its rules during an audit of the instruction file. Uncle-J found its rule only after a session acted on the wrong approval.[^48][^49] The private layer cannot be read from the repository, so nobody can tell how much is still there.[^48]

**When it fails.** It matters once more than one harness, person or machine works on the project, and the promoted text becomes another copy that can drift. Where the line between the shared tree and private space falls is the trade-off in [01](01-underlying-ideas.md); [09](09-a-new-file-for-everything.md) owns the disagreement over public or private working files, and [17](17-alone-or-in-a-team.md) what private layers cannot bind.

### Identifiers that survive parallel writers

**The idea.** Decision ids that do not collide when several agents write at once, and that keep their meaning when text moves ([I9](01-underlying-ideas.md)).

**In real repositories.** ruvnet/ruflo: "each night's run guessed ADR numbers against a stale view of main and collided repeatedly — ADR-147 alone was independently claimed by 4 different proposals".[^50] exponential has 11 numbers used by two or three files.[^19] jsse moved to timestamp names because "two authors can't independently pick the same real-world minute";[^23] craft-contrib numbers RFCs by pull request after two open PRs were both titled RFC-0001.[^47] Positional references break too: no-mistakes code cites "VISION.md R4", which pointed at another principle after a section was inserted.[^31]

**Cost.** Renumbering: ruflo renumbered 43 proposals in one consolidation.[^50]

**When it fails.** Every collision above comes from parallel writers; serial, single-agent work showed no such pressure (an inference). The replacement schemes can fail too: spec-kitty's date-sequence ids still collided, with at least seven renumbering commits.[^12]

### Shared rules changed only through a central decision repository (brief)

The storytold organisation's app repositories carry a shared rule, "Rules change only through an RFC merged in storytold/craft-contrib", so no single repository can quietly re-decide them.[^43] Each rule change costs a comment period and approval from a maintainer other than the author.[^47] The central process churned: its immutable RFCs lasted three weeks (above), RFC-0105 was merged before its waiting period ended and reverted the same day,[^47] and accepted RFC-0017 and RFC-0044 had no implementation as designed (no `progress.d` or `gaps.d` path) in any of 58 clones a month later; vectorcraft's own `docs/progress/` fragments, with no joiner, are the nearest thing.[^51] Its evidence reader judges that the machinery "assumes many actors" and does not fit a one-person project.[^47] This is one organisation's experience; [17](17-alone-or-in-a-team.md#decisions-that-bind-others-go-into-a-shared-record) tells how its reviews and comment periods slipped.

## Where the evidence disagrees or is thin

**Settled or challengeable.** Many repositories write "do not relitigate". spec-kitty's reset ruling says the opposite: "ADRs may be challenged".[^12] rue: historical ADRs "provide context, not proof".[^14] beads takes a middle line, "without new information".[^37] msgvault's wrong guideline and no-mistakes' reverted re-check loop show harm from settled decisions held too hard.[^32][^31]

**Is reopening the problem?** Several repositories reverse decisions often and record the reversal as a decision, not as a failure. A quant-modeling commit message of 2026-09-19 says "The maintainer decided otherwise: they stay", and CLAUDE.md later records that the fallbacks were "removed by the maintainer on 2026-11-26".[^17] fractalengine dates each flip; its clippy ruling, recorded as "user decision 2026-11-09", reversed months of "compile+clippy gates".[^39] Smana/cloud-native-ref flipped its live primary cluster 7 times between 2026-10-17 and 2026-12-06, and ADR-0027's banner treats the flips as operations: "The decision is unchanged".[^52] zudolab/zudo-doc listed TypeScript 6/7 under "Decided against" in its 2026-10-27 dependency audit, then adopted TypeScript 7.0.2 on 2026-11-10 and left the dated audit as it was.[^53] Backlog.md is the counter-case again: it reverses too, but by its reader's inference no record links old to new.[^46] The inference from these cases is that a reversal hurts when the old ruling stays live in another copy or the change is not written down, not because it happened. No repository measures how many of its reversals were learning and how many were lost decisions.

**Record store or instruction file.** Some owners moved decisions out of record stores into the instruction file (frankensqlite, mcp_agent_mail, graphty); others kept growing their stores and pointed the instruction file at them (OTGW, rue, exponential).[^20][^1][^21][^18][^14][^19] No repository compares how well the two kept decisions.

**What qualifies for a record.** Smana requires an ADR for any technology chosen over a named alternative, and backfilled nine.[^52] exponential and uzh-bf/klicker-uzh use the same three-part bar: the decision is hard to reverse, surprising without context, and the result of a real trade-off.[^19][^54] Avonic records only what future work inherits.[^24] exponential still produced 101 ADRs.[^19]

**Curated standing directions or retrieval.** storytold/autocraft added a curated table of "standing instructions for a repo that the reviews check every PR against" on 2026-11-04 and replaced it the same day with owner statements retrieved by similarity, with no reason stated.[^55] firstmate and msgvault curate. The retrieval side is seen once.

**Immutable records, amended in place, or deleted.** Immutable with supersede links: OTGW, orrery, beads, klicker, exponential, and graphty by rule (its records say "never edited after it lands", yet 42 of its 55 were modified later, 23 of them by commits other than its three spelling fixes). Dated amendment: jsse, wordcraft, zero-lab, clax, spec-kitty. Living text edited in place: rakazo, and craft-contrib after 2026-12-06 and mattpocock/skills, which also delete superseded records.[^56] Each side cites a failure of the other; one method user found appended amendments left "The original text above each amendment still stated the old decision".[^8] There is no evidence yet on which works better over months.

**Ask the owner, or decide and record.** storytold replaced a founder's "Don't stop to ask" with a rule to ask before irreversible steps.[^51] graphty's shared round rules say "Act; never ask", an agent-written heading resting on the owner's words "asking for my permission to act defeats the entire purpose",[^21] and legoESM sends detail decisions to a model vote.[^13] This is the tension between [I10](01-underlying-ideas.md) and [I8](01-underlying-ideas.md): marking rulings and stopping at open decisions grows the owner's queue (wordcraft 299 open `needs decision` issues, photocraft 363 open); letting agents act without asking shrinks it and multiplies unmarked defaults. The evidence shows both costs and settles neither.

**Pinning decisions with tests.** Fusion and climate_indices removed tests that pinned source text, while OTGW keeps checks on code for its binding ADRs.[^18] The inference: the split is between checks on behaviour or code and checks on text, not about tests as such.

**Do context files help?** The verified studies disagree; see [10](10-instructions-keep-growing.md).

**Thin.** Nothing measures how often settled questions reopen before and after a practice; the evidence is incidents and counts. No reopening condition was seen firing. Several practices are seen once: legoESM's model vote,[^13] singlepagestartup's confirmation stamps (since dropped),[^42] and autocraft's retrieval of owner statements.[^55] Private registers cannot be checked (OTGW's since 2026-11-21[^18]). Most repositories are months old, and the storytold, Dicklesworthstone, kunchenguid and gastownhall repositories each count as one owner. One verified study links recorded reasons to 33% fewer wholesale rewrites, but only 0.9% of instructions record one, the result is observational, and it concerns instruction files, not decisions.[^57] No verified study measures how long decisions persist.

## Related problems

- [04](04-losing-the-thread.md): the owner's decision queue.
- [05](05-product-drifts-from-intent.md): standing intent and the owner's own words.
- [07](07-a-fix-keeps-coming-back.md): a fix undone because its reason was lost.
- [08](08-documents-drift-from-code.md): records against current documents; stale copies in general.
- [10](10-instructions-keep-growing.md): rulings are a main driver of instruction growth.
- [13](13-cannot-read-everything.md): coaching the reviewer; provenance at review.
- [16](16-packaged-methods-and-practice.md): the decision-records method compared with others.
- [17](17-alone-or-in-a-team.md): decisions that bind other people; the central decision repository.

## Evidence

[Aider-AI-aider](../evidence/Aider-AI-aider.md), [peterjpitcher-the-anchor-management-tools](../evidence/peterjpitcher-the-anchor-management-tools.md), [2389-research-orrery](../evidence/2389-research-orrery.md), [elie222-rakazo](../evidence/elie222-rakazo.md), [Dicklesworthstone-mcp_agent_mail_rust](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md), [Dicklesworthstone-frankensqlite](../evidence/Dicklesworthstone-frankensqlite.md), [TeFuirnever-Murmur](../evidence/TeFuirnever-Murmur.md), [spec-kitty-spec-kitty](../evidence/spec-kitty-spec-kitty.md), [climate-federation-legoESM](../evidence/climate-federation-legoESM.md), [rue-language-rue](../evidence/rue-language-rue.md), [bulletbiter99-air-action-sports](../evidence/bulletbiter99-air-action-sports.md), [rvdbreemen-OTGW-firmware](../evidence/rvdbreemen-OTGW-firmware.md), [exponential-im-exponential](../evidence/exponential-im-exponential.md), [graphty-org-graphty-monorepo](../evidence/graphty-org-graphty-monorepo.md), [pmatos-jsse](../evidence/pmatos-jsse.md), [wdcossey-Avonic](../evidence/wdcossey-Avonic.md), [erpvarsha-star-forge-os-trial](../evidence/erpvarsha-star-forge-os-trial.md), [jasperfordesq-ai-Project-NEXUS](../evidence/jasperfordesq-ai-Project-NEXUS.md), [gastownhall-gastown](../evidence/gastownhall-gastown.md), [gastownhall-beads](../evidence/gastownhall-beads.md), [saurabhav88-EnviousWispr](../evidence/saurabhav88-EnviousWispr.md), [storytold-craft-libs](../evidence/storytold-craft-libs.md), [jeffreyp-goread2](../evidence/jeffreyp-goread2.md), [Runfusion-Fusion](../evidence/Runfusion-Fusion.md), [kunchenguid-no-mistakes](../evidence/kunchenguid-no-mistakes.md), [kenn-io-msgvault](../evidence/kenn-io-msgvault.md), [kunchenguid-firstmate](../evidence/kunchenguid-firstmate.md), [methods/superpowers](../evidence/methods/superpowers.md), [smsharma-clax](../evidence/smsharma-clax.md), [storytold-craft-common-actions](../evidence/storytold-craft-common-actions.md), [aqm857886159-Nomi](../evidence/aqm857886159-Nomi.md), [Escherbridge-fractalengine](../evidence/Escherbridge-fractalengine.md), [Hexalith-Hexalith.EventStore](../evidence/Hexalith-Hexalith.EventStore.md), [quarto-dev-q2](../evidence/quarto-dev-q2.md), [singlepagestartup-singlepagestartup](../evidence/singlepagestartup-singlepagestartup.md), [storytold-wordcraft](../evidence/storytold-wordcraft.md), [storytold-photocraft](../evidence/storytold-photocraft.md), [gematik-zero-lab](../evidence/gematik-zero-lab.md), [abdelrahmannasr-yadflow](../evidence/abdelrahmannasr-yadflow.md), [MrLesk-Backlog.md](../evidence/MrLesk-Backlog.md.md), [storytold-craft-contrib](../evidence/storytold-craft-contrib.md), [lraulin-planner](../evidence/lraulin-planner.md), [williamblair333-Uncle-J-s-Refinery](../evidence/williamblair333-Uncle-J-s-Refinery.md), [ruvnet-ruflo](../evidence/ruvnet-ruflo.md), [storytold-org-survey](../evidence/storytold-org-survey.md), [Smana-cloud-native-ref](../evidence/Smana-cloud-native-ref.md), [uzh-bf-klicker-uzh](../evidence/uzh-bf-klicker-uzh.md), [storytold-autocraft](../evidence/storytold-autocraft.md), [nick-boey-Homespun](../evidence/nick-boey-Homespun.md), [HadrienT-quant-modeling](../evidence/HadrienT-quant-modeling.md), [zudolab-zudo-doc](../evidence/zudolab-zudo-doc.md), [methods/decision-records](../evidence/methods/decision-records.md), [methods/agent-os](../evidence/methods/agent-os.md), [literature](../evidence/literature.md).

## Notes

[^1]: Dicklesworthstone/mcp_agent_mail_rust, `6e9c7615` (2026-02-20); `GEMINI_STATUS.md` at `809953b7^`; AGENTS.md@5ba7865e:45-46; `docs/ADR-001..003` (ADR-003 still "Status: Proposed"); see [evidence/Dicklesworthstone-mcp_agent_mail_rust.md](../evidence/Dicklesworthstone-mcp_agent_mail_rust.md).
[^2]: TeFuirnever/Murmur, `docs/adr/007-fts5-search.md@f742a1d` against `src/helpers/database.ts@f742a1d:267`; AGENTS.md "Change Annotation Rules"; see [evidence/TeFuirnever-Murmur.md](../evidence/TeFuirnever-Murmur.md).
[^3]: gastownhall/gastown, `bc4cec14` against `.claude/skills/crew-commit/SKILL.md` (`4888c8c2`); `gt remember`, https://github.com/gastownhall/gastown/issues/4879; see [evidence/gastownhall-gastown.md](../evidence/gastownhall-gastown.md).
[^4]: bulletbiter99/air-action-sports, `docs/decisions.md` D16 (last changed `1c1821a`); `docs/m4-discovery/decisions-register-reconciliation.md` lines 3–5; see [evidence/bulletbiter99-air-action-sports.md](../evidence/bulletbiter99-air-action-sports.md).
[^5]: Aider-AI/aider, `CONTRIBUTING.md` line 164; `git blame --line-porcelain`; `.aider.*` gitignored since `619cf47f5`, `.aider*` at HEAD; see [evidence/Aider-AI-aider.md](../evidence/Aider-AI-aider.md).
[^6]: 2389-research/orrery, CLAUDE.md lines 241–245 (333fd14); `docs/adr/README.md` (6147af8, one ADR); see [evidence/2389-research-orrery.md](../evidence/2389-research-orrery.md).
[^7]: elie222/rakazo, `git log -S'PRODUCT.md' -- AGENTS.md` empty; `PRODUCT.md` (c3678c9, line 6); 8c2ba3bfe (#5132); `apps/api/src/spaces/name-claims.ts` line 17; see [evidence/elie222-rakazo.md](../evidence/elie222-rakazo.md).
[^8]: Decision records (method): https://github.com/mattpocock/skills/issues/822, https://github.com/mattpocock/skills/issues/822#issuecomment-7272081347, https://github.com/mattpocock/skills/issues/1114, https://github.com/mattpocock/skills/pull/1507 (`8755a4c9`); OTGW `docs/adr/ADR-080-*.md@56548a58`; climate_indices `docs/adr/0008-*.md@50c677f9`; see [evidence/methods/decision-records.md](../evidence/methods/decision-records.md).
[^9]: peterjpitcher/the-anchor-management-tools, CLAUDE.md@26a798848; `69c64ca07`; `fd4a8be6a`; `57536090e`; decision ids in 361 `src/` files (`git grep -l -i`); see [evidence/peterjpitcher-the-anchor-management-tools.md](../evidence/peterjpitcher-the-anchor-management-tools.md).
[^10]: jasperfordesq-ai/Project-NEXUS, `7bad16055`, `4573b374b`; `web-uk/AGENTS.md` lines 16–17; see [evidence/jasperfordesq-ai-Project-NEXUS.md](../evidence/jasperfordesq-ai-Project-NEXUS.md).
[^11]: "Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code", arXiv 2611.29916 (33 of 184 rules); see [evidence/literature.md](../evidence/literature.md).
[^12]: spec-kitty/spec-kitty, `docs/adr/3.x/2026-09-06-1-...`; `00-mandate-and-rulings.md` (R1); `5b0dd7b859`; see [evidence/spec-kitty-spec-kitty.md](../evidence/spec-kitty-spec-kitty.md).
[^13]: climate-federation/legoESM, CLAUDE.md "ABSOLUTE RULE — NO UNASKED CHOICES" (2026-08-21) and the 2026-11-03 section; commits matching `Votes? \(|VOTED|majority`; see [evidence/climate-federation-legoESM.md](../evidence/climate-federation-legoESM.md).
[^14]: rue-language/rue, blog post of 2026-06-11; AGENTS.md:71; AGENTS.md:54; `scripts/validate-adrs.py` (`91a1d392b`); see [evidence/rue-language-rue.md](../evidence/rue-language-rue.md).
[^15]: "A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work", arXiv 2611.05094; see [evidence/literature.md](../evidence/literature.md).
[^16]: nick-boey/Homespun, `f58012bf`, `98573dc0`, `2a81720b` (UI stacks); `811a8465`, `933d4de0`, `add98a27`, `e6ae69b9` (agent harnesses); see [evidence/nick-boey-Homespun.md](../evidence/nick-boey-Homespun.md).
[^17]: HadrienT/quant-modeling, `d50aaa0` (2026-09-19), `eaa6db9` (2026-11-26); see [evidence/HadrienT-quant-modeling.md](../evidence/HadrienT-quant-modeling.md).
[^18]: rvdbreemen/OTGW-firmware, `docs/adr/` (`git log --diff-filter=A` per month); `docs/adr/ADR-080-...md@56548a58`; `tests/test_adr_governance.py:165-172`; `CLAUDE.md:81`; `a5a8af5d` (https://github.com/rvdbreemen/OTGW-firmware/pull/504); `0c59f2db`; see [evidence/rvdbreemen-OTGW-firmware.md](../evidence/rvdbreemen-OTGW-firmware.md).
[^19]: exponential-im/exponential, CLAUDE.md lines 729 and 731; `docs/adr/` (101 files); `6f92c282`, `e902d12e`, `7924bfd7`; `158922dd` (#630); see [evidence/exponential-im-exponential.md](../evidence/exponential-im-exponential.md).
[^20]: Dicklesworthstone/frankensqlite, `docs/decision_register.jsonl` (`4f472b1bc`); AGENTS.md lines 301-302; `docs/progress/perf-negative-results.md`, perf-negative-results.md@4e60330 lines 15-40; `docs/LEDGER_RESURRECTION.md`@4e60330 lines 11-24; see [evidence/Dicklesworthstone-frankensqlite.md](../evidence/Dicklesworthstone-frankensqlite.md).
[^21]: graphty-org/graphty-monorepo, `design/decisions/` file list @HEAD; `design/owner-standing-rules.md`; `shared.md` Escalation and hard rules; see [evidence/graphty-org-graphty-monorepo.md](../evidence/graphty-org-graphty-monorepo.md).
[^22]: Agent OS (method), `CHANGELOG.md@e892e61` lines 228-230; see [evidence/methods/agent-os.md](../evidence/methods/agent-os.md).
[^23]: pmatos/jsse, `git ls-tree HEAD docs/adr/` (46 ADR files dated 2026-10-26 to 10-28); `docs/adr/README.md` (2026-09-03); see [evidence/pmatos-jsse.md](../evidence/pmatos-jsse.md).
[^24]: wdcossey/Avonic, ADR 0002 (`docs/decisions/`); see [evidence/wdcossey-Avonic.md](../evidence/wdcossey-Avonic.md).
[^25]: erpvarsha-star/forge-os-trial, `AGENTS.md` L13–15 against `38ca865`, `06bf0cc`, `a04d55f`, `bb6b2c1`, `a31209b`; see [evidence/erpvarsha-star-forge-os-trial.md](../evidence/erpvarsha-star-forge-os-trial.md).
[^26]: saurabhav88/EnviousWispr, `.gitignore` @HEAD; see [evidence/saurabhav88-EnviousWispr.md](../evidence/saurabhav88-EnviousWispr.md).
[^27]: storytold/craft-libs, house rule 12 in `AGENTS.md`, added `33da2e96ca` (2026-11-06), removed when the RFC-0072 block replaced the house rules in `8048f8ef92` (2026-11-20); not in `AGENTS.md` at HEAD; see [evidence/storytold-craft-libs.md](../evidence/storytold-craft-libs.md).
[^28]: jeffreyp/goread2, `90ed85e1`; `CONTRIBUTING.md@ed05c73` line 96; see [evidence/jeffreyp-goread2.md](../evidence/jeffreyp-goread2.md).
[^29]: "Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents", arXiv 2610.32578; see [evidence/literature.md](../evidence/literature.md).
[^30]: Runfusion/Fusion, `2908b0c4d`, `d04c7803e`, `9a58c8efa`, `de7847c44`, `8bc3d7b0a`, `3a62b6820`, `733489b01`, `1fddc7ace`; AGENTS.md l.220–235; `scripts/check-file-line-count.mjs`@eaa4917; see [evidence/Runfusion-Fusion.md](../evidence/Runfusion-Fusion.md).
[^31]: kunchenguid/no-mistakes, #1135 (`2c3a3013`) reverted in #1221 (`7e00a9d2`); AGENTS.md line 77; `internal/pipeline/steps/review.go:525`; see [evidence/kunchenguid-no-mistakes.md](../evidence/kunchenguid-no-mistakes.md).
[^32]: kenn-io/msgvault, `.roborev.toml` (af9c7a1c to d73cc761); 070db692; f5d8f3c8; see [evidence/kenn-io-msgvault.md](../evidence/kenn-io-msgvault.md).
[^33]: kunchenguid/firstmate, `.greptile/rules.md` (`fbe37e96`, #2767); see [evidence/kunchenguid-firstmate.md](../evidence/kunchenguid-firstmate.md).
[^34]: obra/superpowers (method), SDD SKILL.md; see [evidence/methods/superpowers.md](../evidence/methods/superpowers.md).
[^35]: smsharma/clax, CHANGELOG.md lines 4167 and 4233; CLAUDE.md line 237; CHANGELOG.md@59196ba lines 4237-4249; see [evidence/smsharma-clax.md](../evidence/smsharma-clax.md).
[^36]: storytold/craft-common-actions, docs/adr/0001...md:41; see [evidence/storytold-craft-common-actions.md](../evidence/storytold-craft-common-actions.md).
[^37]: gastownhall/beads, `engdocs/decisions/2026-07-10-mintlify-docs-overhaul.md` l.6; see [evidence/gastownhall-beads.md](../evidence/gastownhall-beads.md).
[^38]: aqm857886159/Nomi, `docs/engineering/rules.json` (inferred from `git log -- docs/engineering/rules.json`); see [evidence/aqm857886159-Nomi.md](../evidence/aqm857886159-Nomi.md).
[^39]: Escherbridge/fractalengine, workflow.md:47-50; outstanding_decisions_20260715/spec.md@7122f1e:11-13, spec.md:15, spec.md:17-18; tracks.md:36-40; `3c225eb` (2026-11-09); see [evidence/Escherbridge-fractalengine.md](../evidence/Escherbridge-fractalengine.md).
[^40]: Hexalith/Hexalith.EventStore, `_bmad-output/initiative-eventstore/.memlog.md`@9fd66c6a lines 29-46; `0eaa531a`; see [evidence/Hexalith-Hexalith.EventStore.md](../evidence/Hexalith-Hexalith.EventStore.md).
[^41]: quarto-dev/q2, `claude-notes/instructions/feature-porting.md` @ d7626915; `AGENTS.md` @ d7626915 lines 204–245; `c4b8429c` (CLAUDE.md 452 → 495); see [evidence/quarto-dev-q2.md](../evidence/quarto-dev-q2.md).
[^42]: singlepagestartup/singlepagestartup, `document-confirmation.md` @`434791de34`; `thoughts/shared/handoffs/singlepagestartup/general/2026-09-18_09-12-28_agents-pipeline-compaction.md` lines 19 and 52; `e538fea541`; see [evidence/singlepagestartup-singlepagestartup.md](../evidence/singlepagestartup-singlepagestartup.md).
[^43]: storytold/wordcraft, `needs decision` label and AGENTS.md rule 2, see [evidence/storytold-wordcraft.md](../evidence/storytold-wordcraft.md); storytold/photocraft, `needs decision` label (363 open of 391, `search/issues?q=repo:storytold/photocraft+is:issue+is:open+label:"needs decision"` on 2026-12-10) and AGENTS.md rule 2, see [evidence/storytold-photocraft.md](../evidence/storytold-photocraft.md).
[^44]: gematik/zero-lab, `backlog/decisions` decision-7, decision-14 and decision-10 (amendment `78d55e9f`); see [evidence/gematik-zero-lab.md](../evidence/gematik-zero-lab.md).
[^45]: abdelrahmannasr/yadflow, `docs/design-rules.md` lines 15–19 and line 802; see [evidence/abdelrahmannasr-yadflow.md](../evidence/abdelrahmannasr-yadflow.md).
[^46]: MrLesk/Backlog.md, `backlog/decisions/decision-1` against `package.json` lines 39 and 56; BACK-719 against BACK-691; see [evidence/MrLesk-Backlog.md.md](../evidence/MrLesk-Backlog.md.md).
[^47]: storytold/craft-contrib, https://github.com/storytold/craft-contrib/pull/17 (RFC-0013); comment on https://github.com/storytold/craft-contrib/pull/107; #108; RFC-0076 Motivation; RFC-0000 §3.1 and §4.1; 4c019fa, https://github.com/storytold/craft-contrib/pull/116; see [evidence/storytold-craft-contrib.md](../evidence/storytold-craft-contrib.md).
[^48]: lraulin/planner, `4ab3391f` (2026-10-30, 240 → 227); see [evidence/lraulin-planner.md](../evidence/lraulin-planner.md).
[^49]: williamblair333/Uncle-J-s-Refinery, changelog.d/2026-12-08-approval-rule.md; CLAUDE.md l.299–304; see [evidence/williamblair333-Uncle-J-s-Refinery.md](../evidence/williamblair333-Uncle-J-s-Refinery.md).
[^50]: ruvnet/ruflo, `5f8111246`; see [evidence/ruvnet-ruflo.md](../evidence/ruvnet-ruflo.md).
[^51]: storytold organisation survey: RFC-0017 and RFC-0044 (`git log --all -- 'docs/progress.d/*' 'docs/gaps.d/*'` over 58 clones); founder protocol replaced on 2026-11-06 by shared rule 4; see [evidence/storytold-org-survey.md](../evidence/storytold-org-survey.md). storytold/vectorcraft has `docs/progress/` (different path), no joiner or xtask; see [evidence/storytold-vectorcraft.md](../evidence/storytold-vectorcraft.md).
[^52]: Smana/cloud-native-ref, AGENTS.md:62-65; `a7dd5d556`; ADR-0027 banner; see [evidence/Smana-cloud-native-ref.md](../evidence/Smana-cloud-native-ref.md).
[^53]: zudolab/zudo-doc, `DEPENDENCIES.md` lines 77-111; `13e71d713` (2026-11-10); see [evidence/zudolab-zudo-doc.md](../evidence/zudolab-zudo-doc.md).
[^54]: uzh-bf/klicker-uzh, `docs/adr/README.md`:10; see [evidence/uzh-bf-klicker-uzh.md](../evidence/uzh-bf-klicker-uzh.md).
[^55]: storytold/autocraft, `d6631f778`, `db99c99ad`; docs/pipeline.md line 381; see [evidence/storytold-autocraft.md](../evidence/storytold-autocraft.md).
[^56]: rvdbreemen/OTGW-firmware `CLAUDE.md:179` ([evidence](../evidence/rvdbreemen-OTGW-firmware.md)); 2389-research/orrery `docs/adr/README.md` ([evidence](../evidence/2389-research-orrery.md)); gastownhall/beads `engdocs/AGENTS.md` ([evidence](../evidence/gastownhall-beads.md)); uzh-bf/klicker-uzh ADR 0028 ([evidence](../evidence/uzh-bf-klicker-uzh.md)); exponential-im/exponential CLAUDE.md line 732 ([evidence](../evidence/exponential-im-exponential.md)); graphty-org/graphty-monorepo `design/decisions/README.md` @HEAD and `git log --diff-filter=M -- design/decisions` (spelling fixes `c24a0f9633`, `fdeaad3880`, `3798e8fce8`) ([evidence](../evidence/graphty-org-graphty-monorepo.md)); pmatos/jsse `docs/adr/` ([evidence](../evidence/pmatos-jsse.md)); storytold/wordcraft ADR 0001 ([evidence](../evidence/storytold-wordcraft.md)); gematik/zero-lab `backlog/decisions/decision-26 …md@2530f9ae` ([evidence](../evidence/gematik-zero-lab.md)); smsharma/clax `docs/adr/0001`-`0005` addenda ([evidence](../evidence/smsharma-clax.md)); spec-kitty/spec-kitty `test_status_path_ordering_claims.py` ([evidence](../evidence/spec-kitty-spec-kitty.md)); storytold/craft-contrib #107, #108 ([evidence](../evidence/storytold-craft-contrib.md)); elie222/rakazo `PRODUCT.md` (c3678c9, line 6) ([evidence](../evidence/elie222-rakazo.md)); mattpocock/skills PR #1507 ([evidence](../evidence/methods/decision-records.md)).
[^57]: "Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding", arXiv 2608.11095; see [evidence/literature.md](../evidence/literature.md).
