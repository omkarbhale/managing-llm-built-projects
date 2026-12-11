# Playbook 12. Work is the wrong size, duplicated, or lost on the way in

Evidence and cases: [guide chapter 12](../guide/12-work-badly-sized-or-handed-out.md). This page is the practical side: how to tell whether work is the wrong size, done twice, or lost between "someone should do this" and "it is on the integration branch" (the branch you release from), and how to set up, repair and keep sound the path in between. A *unit of work* is the item, change, pull request or session you hand to a worker. Every recommended action carries a label; [how to read the labels](README.md#how-to-read-the-labels).

## The short version

- Put an upper bound on a unit of work (one reviewable change, or one fresh session) and let a tool refuse work over it. **[Seen]** ([12, size cap](../guide/12-work-badly-sized-or-handed-out.md#a-size-cap-a-machine-enforces-with-the-reviewable-change-or-one-session-as-the-unit); quarto-dev/q2, Smana/cloud-native-ref and abdelrahmannasr/yadflow kept mechanical caps; MrLesk/Backlog.md and bulletbiter99/air-action-sports broke prose ones; the q2 sweep was about two weeks old when measured)
- Reshape any file that every change edits (a status line, roadmap, counter): one fragment file per change, IDs that cannot collide. **[Seen]** ([12, shared files](../guide/12-work-badly-sized-or-handed-out.md#shared-files-and-counters-taken-out-of-parallel-changes); pmatos/jsse, tsz-org/tsz, storytold/wordcraft, several owners; tsz's claim files were deleted 18 days after they replaced claim lines, and a rule alone did not hold in storytold/vectorcraft)
- After every merge, check that the change is on the integration branch. **[Seen]** ([12, landing](../guide/12-work-badly-sized-or-handed-out.md#landing-serialised-and-verified-with-one-integrator); climate-federation/legoESM, one repository; it still suffered a second, stack-shaped loss)
- Search open pull requests and branches for the same work right before each start. **[Seen]** ([12, claims and in-flight checks](../guide/12-work-badly-sized-or-handed-out.md#claims-that-are-atomic-visible-and-expiring-and-a-check-for-work-in-flight); rue-language/rue, TeFuirnever/Murmur, gastownhall/beads, the last two added after duplicate pull requests; no repository counted duplicates before and after). Claim schemes are less settled: tsz dropped four.
- With one writer at a time, skip most of this machinery. **[Inferred]** (single-writer projects such as Aider-AI/aider showed no duplicates or lost landings between agents)

## 1. Do you have the problem, and is what you have the wrong thing?

### Checks you can run in an hour

The chapter gives few thresholds and no study says which are right. For each "many" below, choose a threshold and write it down.

| Check | A "yes" means | Backing |
|---|---|---|
| List your last 20 merged pull requests with changed lines and files (`gh pr list --state merged --limit 20 --json number,additions,deletions,changedFiles`). Could a reviewer read the largest? | Review has become sign-off. | **[Proposed]** check; symptom **[Seen]**: a 588-commit, +176,618-line pull request (legoESM); a +143,852-line one built from parallel lanes (q2). |
| What share of last month's commits change only documents, instructions or tracker files? | The bookkeeping is the work; units may be too small. | **[Proposed]**; symptom **[Seen]**: 67% in one month (ZeromatterOSS/slug); 20% of history is tracker commits (Dicklesworthstone/frankensqlite, where a claim is a committed tracker update). |
| Search commit subjects and pull request titles for "already fixed", "duplicate", "another agent" (command below). Count issues with pull requests from more than one author. | Two workers did the same work. | **[Proposed]**; symptom **[Seen]**: 42 such subjects (anthropics/claudes-c-compiler); 172 issues with fixing pull requests from two or more authors, and 148 of those pull requests closed unmerged (storytold/photocraft). |
| For your last 10 merged pull requests: was the base the integration branch (`gh pr view <n> --json baseRefName`), and is the content on it now? Then list unmerged branches that hold work and have no pull request (`git branch -r --no-merged origin/<integration branch>`). | Work was lost on the way in, or finished work sits where nobody lands it. | **[Proposed]**; symptom **[Seen]**: seven legoESM pull requests shown merged but absent from `main`; 574 product commits on 70 branches that never reached master (graphty-org/graphty-monorepo). |
| Count commits per file over the last month (command below). Is a status, roadmap, changelog or counter file near the top? How many open pull requests conflict with their base? | A *hot file* (one that every change edits) turns parallel work into conflicts. | **[Proposed]**; symptom **[Seen]**: 5,385 of 9,915 open pull requests conflicting, 1,373 touching `ROADMAP.md` (storytold organisation). |
| Count items marked claimed or in progress, sorted by last activity. | Claims outlive their workers. | **[Proposed]**; symptom **[Seen]**: 258 in progress in frankensqlite, 350 in jlevy/squares, 182 in q2. |

Commands for the duplicate-work and hot-file checks (**[Proposed]**):

```
git log --since="1 month ago" --oneline -i --grep='already fixed' --grep='duplicate' --grep='another agent'
git log --since="1 month ago" --name-only --format= | grep -v '^$' | sort | uniq -c | sort -rn | head -20
```

### Is what you have the wrong thing?

| What you have | It is the wrong thing if | What to do instead |
|---|---|---|
| A size limit in prose ("one task = one context window = one PR", "10-file cap per PR. Hard rule.") | Nothing refuses a breach. **[Seen failing]**: Backlog.md's median commit was 964 changed lines in 2026-12; air-action-sports' #379 changed 52 files. | A limit a tool checks (section 2, step 2). |
| One unit per issue, each with its own plan, status and review | The paperwork outweighs the change. **[Seen failing]**: slug opened 1,063 packets in a month; AntaresAndBharani/crosstrainingapp made 148 commits in five days, none touching `app/src/main`. | Group by collision risk; adjust from counted outcomes (step 2, section 4). |
| A rule telling every change to update a shared file | Every change edits it. **[Seen failing]**: 37.5% of wordcraft's mainline commits edited `ROADMAP.md` until the rule went; in storytold/vectorcraft a rule (merge `main` into a pull request only when asked) did not stop 82 to 176 "Merge main into" merges a day. | Change the data shape (step 3). |
| Claims in one shared file or board, no expiry, no sweep | They pile up or nobody reads them. **[Seen failing]**: tsz dropped four schemes; smsharma/clax specified claims and never used one. | A claim on the item, an expiry, a sweep (step 5). |
| "The merge command said success" as proof of landing | Landing is never checked. **[Seen failing]**: legoESM. | Check ancestry and content (step 4). |
| One hand-off file per session | The files freeze. **[Seen failing]**: EmpiricaAI/empirica moved 61 out of the repository within weeks. | Hand-off on the item, or one overwritten block (step 6). |
| An unattended issue-to-pull-request bot with no scope gate | It runs without producing work. **[Seen failing]**: 3,412 runs for one pull request (exponential-im/exponential). | A scope gate (step 1, team row). |
| Linked working copies (extra checkouts) nobody cleans up | They strand work. **[Seen failing]**: 357, "with useful work stranded in them" (frankensqlite). | An owner for cleanup and a limit (step 7). |

### Which situation are you in?

Nothing yet: section 2. Something exists and is the wrong thing: section 3, then the matching step of section 2. It worked and drifted: section 3, steps 1 to 3, then section 4. It works: section 4.

## 2. Set it up from nothing

### Step 1. Which way to go when, by project shape

| Your situation | Start with | Backing |
|---|---|---|
| One agent writing at a time | Only the landing check (step 4). Add a cap (step 2) when units grow. | **[Inferred]**: Aider-AI/aider hands nothing out; ghuntley/cursed's trouble was batch size. |
| You, with two or three agents in parallel | A cap, an isolated working copy per agent, areas that do not overlap, an in-flight search before each start. Skip claim boards. | The count is **[Seen]**: aqm857886159/Nomi keeps sessions to "about 3"; wdcossey/Avonic went from five to "Two or three components at a time". The combination is **[Inferred]** from steps 2, 5 and 7 below; skipping boards is **[Inferred]** from tsz dropping four claim schemes. |
| Many agents at once, one owner | One integrator: children commit locally, a pre-push hook blocks their pushes, one session merges. Pace jobs by free test slots and CI runners. Reshape hot files first. | **[Seen]**: zudolab/zudo-doc, rue (4 workers), graphty (4 to 6 slots). Cost: the integrator carries all integration; an early merge pruned a running review's working copy (zudo-doc). Hot files first is **[Inferred]**. |
| A team, or outside contributors | Issue first; a cap on open pull requests per person; claims on the item with an expiry; unattended bots only on small, checkable units behind a scope gate. See [playbook 17](17-alone-or-in-a-team.md). | **[Seen]**: Backlog.md issue-first after a 161-file pull request; kenn-io/msgvault's cap, narrowed the same day because it caught maintainers' own agents; q2's gated nightly bot (about two weeks old when measured); storytold/craft-contrib's 24-hour comment-claim expiry. Much of the team evidence is one organisation (storytold). |
| A rewrite or wide mechanical change is planned, or the project is already built in large units | Plan an owner-approved exception to the cap. Do not cap old work retroactively; cap new units and repair old ones (section 3). | **[Proposed]**. Prose caps failed in a rewrite (Backlog.md's 2.0 push); yadflow's 15-file mechanical change needed `--force` "with the owner's yes". |

### Step 2. Cap the unit, and let a tool refuse work over the cap

Choose the unit (one reviewable change, or one session), then a limit in files and changed lines, and write it down. For scale only: q2's unattended nightly sweep takes issues of "Roughly ≤ 3 production files and ≤ ~100 changed lines, excluding tests"; 58 of its 60 `autofix` pull requests merged in about two weeks. The chapter shows no figure working for human-steered work (air-action-sports' 10-file cap was prose and was broken). Mechanical refusal is **[Seen]**: yadflow's `yad commit` refuses more than `ATOMIC_FILE_LIMIT` staged files without `--force`. The script is **[Proposed]**.

```
#!/bin/sh
# size-check: fail when a change exceeds the limits. Run in CI and as a pre-push hook.
BASE="origin/<integration branch>"
MAX_FILES=<number you chose>
MAX_LINES=<number you chose>
files=$(git diff --name-only "$BASE"...HEAD | wc -l)
lines=$(git diff --numstat "$BASE"...HEAD | awk '{s += $1 + $2} END {print s + 0}')
if [ "$files" -gt "$MAX_FILES" ] || [ "$lines" -gt "$MAX_LINES" ]; then
  echo "too big: $files files, $lines lines (limits $MAX_FILES, $MAX_LINES)"
  if [ -n "$SIZE_OVERRIDE" ]; then echo "override: $SIZE_OVERRIDE"; exit 0; fi
  exit 1
fi
```

**[Proposed]** placement: the script in CI and as a hook; one line in the session-start instruction file ("Keep each change within the limits in `<size-check>`. If the work needs more, stop, split it into separate items and tell the owner. Never set the override yourself."); and a template field, "Why this is one unit", with `Override: <the owner's decision>`. If a unit grows after it starts (Smana's workstream went from 7 planned tasks to 14), split it. Expect more units: one yadflow feature became 5 pull requests in 3 days.

For a session as the unit, tell the agent to stop at a threshold, commit and hand off. **[Seen]**: q2's TeX workers stop "At the first compaction alert" and hand off as `PARTIAL`; a reminder hook alone is "in use, weak" (q2's evidence reader). Session-threshold rules are recent and no outcome is reported.

### Step 3. Take hot files and counters out of parallel changes

For each file at the top of your commits-per-file count, choose: remove it (jsse deleted a README test count where "any two concurrent PRs conflict on that line 100% of the time"); replace it with one fragment file per change and a joiner that builds the view (spec-kitty/spec-kitty's changelog fragments; tsz's per-pull-request claim files, deleted 18 days later, on 2026-05-14, with the scheme around them); or generate it, keeping only files that stay correct after a textual merge (Nomi). All **[Seen]**, several owners. The layout is **[Proposed]**.

```
<area>/<fragments dir>/<UTC time>-<short-name>.md   one file per change; the change writes its own
<join command>                                      builds the roll-up on demand; nobody edits it
CI check 1: fail a pull request that edits <hot file> directly
CI check 2: fail when two files share an ID
```

Tell agents in the session-start instruction file: "Never edit `<hot file>`. Add a fragment." Add the CI check too: **[Inferred]** from vectorcraft, where a rule alone did not hold. Build the joiner first (**[Inferred]** from storytold and vectorcraft): storytold decided on fragments in two RFCs and a month later neither existed in any of 58 clones; vectorcraft's `docs/progress/` has no joiner. For a number that must be right on every branch, check the integration branch after each merge (**[Inferred]** from this failure): in Avonic two clean merges each raised a limit from 283 to 284 and "one raise is lost" (**[Seen failing]**).

### Step 4. Verify landing; serialise it when many agents land

The rule is **[Proposed]**; its wording comes from legoESM's protocol (**[Seen]**, one repository, kept after a second loss on 2026-10-26).

```
Landing rule, for every agent that merges:
- Merge one change at a time. Never run the merge command in a loop over a list.
- A merge command reporting success is not evidence. After each merge check that the change is
  on <integration branch>: ancestry and content. (After a squash merge the old head commit is
  not an ancestor, so compare content.)
- Never merge a change whose base is another unmerged branch. Retarget it to <integration branch>,
  or merge a stack from the bottom and re-check each base.
- Keep the head branch until the check passes.
```

Put it in the instruction file of every session that merges, and run the section 1 landing check on recent merges on a schedule. The base-branch line and bottom-up order are **[Inferred]**: the protocol did not stop stacks merging into stacked bases (legoESM, voonhous/crforge, 2389-research/orrery). "Keep the head branch" rests on legoESM's record that recovery worked "only because the head branches still existed". With many agents landing, use one integrator (zudo-doc; rue's workers return a diff and a coordinator integrates): **[Seen]**.

### Step 5. Check for work in flight; keep claims short-lived

Put this in the dispatch step and the session-start instruction file. The text is **[Proposed]**. Its parts are seen in use, with no outcome measured: rue's "Check open PRs for each target issue ID before dispatching, not just Linear status", Murmur's look-up before opening a pull request, storytold/craft-contrib's "right before each issue, not once for the whole list"; the expiry is in craft-contrib and the C-compiler run (below). The claim line and the "say so first" step are this page's own.

```
Before you start <item>:
1. Search open pull requests and remote branches for the item ID and the files you expect to change
   (`gh pr list --state open --search "<item id>"`; `git branch -r --list '*<item id>*'`).
2. If one exists, continue it or stop. Do not open a second.
3. Claim the item on the item itself (assignee or state, with the time).
4. A claim older than <expiry> with no commits may be taken: say so on the item first.
Repeat 1 and 2 right before each item, not once for a whole list.
```

Choose the expiry and write it down; the chapter shows 2 hours (lock files in the C-compiler run, swept by convention) and 24 hours (craft-contrib's comment claims). Expiry can kill live work: in tsz, #17310 landed about 20 minutes after its claim was declared abandoned. The search cannot see unpushed work.

### Step 6. Briefs out, handbacks in, hand-offs on the item

**[Seen]**: Nomi's hook refuses an agent brief unless it names the caller and the hand-over point; rue's worker returns a diff plus a file stating "what you VERIFIED BY RUNNING, what you refuted, files touched, test counts". The template is **[Proposed]**; put it in the coordinator's dispatch template.

```
Brief for <item id>
Goal: <one sentence>
Read first: <files, and the item's hand-off notes>
Do not touch: <files and shared resources owned by another worker>
Stop when: <done condition>. If your context is nearly full, commit what is done and hand off as PARTIAL.
Report back: pull request link; exact commit; what you ran and what it printed; what you refuted;
files touched; test counts; what you did not check.
Leave for the next worker, as a comment on the item: done / left / next.
```

Keep hand-offs on the item the next session opens anyway, or in one block that is overwritten. **[Seen]**: graphty's per-branch notes as an issue comment; HadrienT/quant-modeling's tracking issue; erpvarsha-star/forge-os-trial's single RESUME STATE block (25 dated blocks had stacked up before trimming). Separate hand-off files were often dropped or frozen within weeks. Treat a handback as a claim: Nomi's one-day ledger returned 29 implementations and accepted 6 on first pass ([playbook 13](13-cannot-read-everything.md)). A brief that bans questions moves decisions into a list ([playbook 06](06-decisions-do-not-stick.md)).

### Step 7. Isolation, ownership and limits

- **Writers.** Choose: each writer gets its own working copy, or one shared checkout on purpose. Write the choice on the instruction file's first screen, with a rule that sessions touch only their own branches and working copies (rvdbreemen/OTGW-firmware). **[Seen]** both ways, each with costs: some repositories moved back from separate working copies after pile-ups (see section 4 and the weak-advice section). Name who cleans up extra working copies, and cap their number (**[Inferred]** from the pile-ups).
- **Ownership.** Give lanes areas that do not overlap, and reserve number ranges for anything generated (rue, after two workers both minted E0436). Give each unsplittable resource (build directory, device, the merge) one owner or lock, as OTGW's machine-wide build lock does. **[Seen]**. Cost: duplicated code (Avonic's three copies of one helper).
- **Limits.** Start with two or three parallel writers. **[Inferred]** from caps that fell after experience (Avonic; bobmatnyc/claude-mpm's move to sequential delegation). Raise it after a batch with no collisions: **[Proposed]**. Give each delegated unit an attempt and time budget (Hexalith/Hexalith.EventStore: 3 review cycles, 2 dev attempts, 180-minute timeout). **[Seen]**.

## 3. Repair what has already drifted

### Step 1. Stop deleting

**[Proposed]**: until step 2 returns, delete no branch, close no pull request and remove no linked working copy. legoESM's seven lost pull requests were recovered "only because the head branches still existed".

### Step 2. Delegate the landing census

**[Seen]** once: graphty's census found 574 product commits on 70 branches that never reached master, 139 of them fixes to code still on master, and 203 of 237 unlanded items had no pull request. It means reading hundreds of diffs; delegate it to an agent that did not do the merging. Brief (**[Proposed]**):

```
Task: find work that was written but is not on <integration branch>. Read-only: do not merge, rebase,
push, close or delete any branch, pull request or linked working copy, and edit no file.
Scope: every remote branch not merged into <integration branch>; every pull request shown as merged
in the last <period> whose base was not <integration branch>; every linked working copy.
For each: read its diff against <integration branch>; decide whether its content is already there
under another commit (squash, rewrite, re-land). Verdict: landed / unlanded and still wanted /
unlanded and superseded / abandoned / cannot tell. Evidence: the command you ran and what it
printed, not a title, branch name or status.
Output: one table: name | last commit date | has a pull request? | files and lines | verdict |
evidence | what you did not check. End with counts per verdict.
```

Read yourself (**[Proposed]**): the counts, every "still wanted" and "cannot tell" row, and five "landed" rows (a wrong "landed" is the costly error). Leave the diff reading to the investigator. Re-open each "still wanted" row as units within your cap, each with a pull request, not as one old branch. If looped merges or stacks caused the loss, apply section 2, step 4 first.

### Step 3. Delegate the in-flight sweep

**[Seen]** once, and it did not last: q2's audit cut its in-progress strands to 3; later 182 were in progress. Brief (**[Proposed]**):

```
Task: for every item marked claimed or in progress in <tracker or claims location>, find out whether
anyone is working on it. Read-only: change no item.
Sign of life: a commit, push, open pull request or tracker comment in the last <period> that names
the item. None means stale.
Output: item | claimed by | claimed on | last sign of life | verdict (live / stale / already on
<integration branch> / duplicate of <item>) | evidence. End with counts.
```

Read yourself (**[Proposed]**): the duplicate and "already on" rows. Release stale claims with a dated note and keep the items.

### Step 4. Reshape hot files; handle open oversized units

Start with the top file in the commits-per-file count. Do section 2, step 3 for it: joiner first, then fragments, then remove the rule that told every change to edit it (**[Proposed]** order). **[Seen]**: removing storytold/wordcraft's rule cut the share of mainline commits editing `ROADMAP.md` from 37.5% to 7.1%. Before deleting a status line or counter, move any fact that exists only there (**[Proposed]**).

Do not cap old work retroactively (**[Proposed]**). For oversized pull requests still open, either split by layer, **[Seen]** as a rule in gastownhall/beads ("One layer per PR… Stack when a fix spans layers"), merging from the bottom with each base re-checked (**[Inferred]**; stacks lost or misplaced merges in legoESM, crforge and orrery), or combine: HadrienT closed a seven-pull-request stack "in favour of" one (seen once). The chapter compares no outcomes.

### Step 5. Retire the rotted artefacts

- **Claim files, boards and claim lines from dropped schemes.** **[Proposed]**: delete in one commit after the sweep, naming in the message where claims live now; carry claims on live work to the item first. Seen once: tsz deleted 951 per-pull-request claim files in one commit and made the pull request body the claim.
- **Stale in-progress markers.** **[Proposed]**: release with a dated note; keep the item.
- **Separate hand-off files.** Move still-true facts to the item, not the instruction file, which grows (**[Inferred]**: Murmur's fix, writing the fact into the always-loaded instructions, grew them; [playbook 10](10-instructions-keep-growing.md)). Mark the rest "SUPERSEDED" (**[Seen]**: forge-os-trial) or move it out of the repository (**[Seen]**: empirica).
- **Branches and linked working copies.** **[Proposed]**: delete only rows the census marked landed or abandoned, after checking for uncommitted work. Keep the census table with names and last commit hashes.
- **Do not lose** follow-ups written inside old plans ([playbook 03](03-deferred-things-vanish.md)) or decisions recorded only in closed pull requests ([playbook 06](06-decisions-do-not-stick.md)).

## 4. Keep it from coming back

Where the chapter gives a window it is weeks: q2's gated sweep had run about two weeks at the evidence date; graphty's merge queue lasted 16 days; separate hand-off files were dropped within weeks. No practice here is measured past a few months.

- **Every merge: the landing check.** **[Seen]** (legoESM kept its protocol). Add the base-branch check (**[Inferred]**).
- **Every batch, or weekly: a light census** of unmerged branches that hold commits and in-progress items with no sign of life. **[Inferred]**: q2's one-off sweep did not last, so make it routine and name who acts on the output.
- **Count breaches and overrides** per batch: units over the cap, overrides used, units that grew, units closed unmerged. **[Proposed]**. Frequent overrides suggest the cap or the unit shape is wrong. graphty's loop is **[Seen]** once, its baselines were not recomputed by the evidence reader, and it is heavy: a breach files a `priority:high` issue whose fix lowers that class's cap "by about a quarter" (done twice, 2026-11-29 and 2026-11-30); its round skill is 57 KB plus 43 KB of shared rules.
- **Watch the bookkeeping share.** Repeat the documents-only check monthly; when coordination commits dominate, retire machinery. **[Seen]**: tsz's nine coordination schemes were each "simplified away once its own overhead dominated" (the evidence reader's words).
- **Pace writers by capacity.** **[Seen]**, one repository: graphty paces new jobs by free test slots, memory and runners; its owner called "three jobs" "an arbitrary limit". Lower the count after trouble: **[Inferred]** from Avonic and claude-mpm, whose caps fell after experience.
- **Clean up linked working copies on a schedule.** **[Inferred]**: the studied repositories banned them after pile-ups of 53 (Dicklesworthstone/asupersync) and 357, and a scheduled clean-up is the milder reverse.
- **Retire on a trigger.** **[Inferred]** from tsz dropping each claim scheme and graphty retiring its merge queue after 16 days: when the project is back to one writer at a time, delete claim and queue machinery. When you stop updating an in-flight list, delete it that day (**[Proposed]**).

Signals it is returning: a merged pull request missing from the integration branch; two pull requests for one item; a hot file near the top of the commits-per-file list; "Merge main into" commits rising (vectorcraft: 5,068 against 7,250 pull request merges); claims older than the expiry; documents-only commits becoming the majority.

## Where this advice is weak

- **Linked working copies or one shared checkout.** Smana, OTGW, rue, q2 and singlepagestartup/singlepagestartup isolate writers, several after a collision. The Dicklesworthstone repositories (one owner) banned them; jasperfordesq-ai/Project-NEXUS banned them, then relaxed the ban after seven weeks. **[Inferred]**: both fail through work that never reaches the shared branch. Step 7 says only to choose, write it down and name an owner.
- **Disjoint files or collision checks; merge queues or not.** graphty checks per file ("79 of 99 pairs of open pull requests that share files merged cleanly") and dropped the queue spec-kitty adopted.
- **Stacks or combined pull requests.** Stacks lost or misplaced merges in legoESM, crforge and orrery; HadrienT combined one.
- **How big a pull request may be.** beads will not review 13K lines; elie222/rakazo says "A large PR is fine; bundling unrelated features is not"; a verified study lists "PR size" among reasons for rejection, with no threshold. This page gives no threshold of its own; q2's is quoted for scale only.
- **Are tiny units good?** Two packaged methods push for them (the Ralph loop playbook; gotalab/cc-sdd). Four repositories record the cost of splitting too finely (slug, graphty, crosstrainingapp, Hexalith), and two tools removed splitting (Runfusion/Fusion, no reason given; Agent OS v3, a statement with no measurement behind it). In two of the four the opposite failure followed. No repository compared two unit sizes on the same kind of work, so step 2 picks a cap but not a size.
- **Fresh context per task, or one long session?** The Ralph loop playbook says fresh and its packagings moved away; obra/superpowers made fresh subagents mandatory in March 2026, then rebuilt inline execution in September after its own evals, which the evidence reader did not read.
- **Ask the owner, or decide and record?** Avonic batches questions; Escherbridge/fractalengine sat uncommitted and red for about eight hours behind one ([playbook 06](06-decisions-do-not-stick.md)).
- **Do claims work?** tsz tried roadmap claim lines, per-pull-request claim files, machine lanes and a claim board, and dropped each; races recurred even with claims. In-progress counts piled up in frankensqlite, squares and q2. Runfusion/Fusion removed a file-claim check after two days because it parked a task on an unrelated pull request. smsharma/clax specified claims and never used them. No repository measured which of atomic, visible or expiring matters, or counted duplicates before and after a claim rule. Step 5's search-and-short-claim routine is a light version, and no study backs it.
- **Fixed caps or measured capacity.** Nomi, Avonic, rue and zudo-doc fix a small number; graphty paces jobs by free test slots and runners; the Dicklesworthstone repositories run "potentially dozen" agents in one tree. Step 7's "start with two or three" follows the first group.
- **Thin.** Almost no repository measured outcomes before and after a size rule or claim expiry, or whether hand-off notes cut rediscovery. Concurrency numbers come from experience. Team evidence is largely one organisation (storytold), and three of the heaviest parallel repositories share one owner. The scripts and briefs here are this page's own design, not a studied form.

## Related pages

- [02. I cannot tell what is done](02-cannot-tell-what-is-done.md): stale claims and unlanded branches make status wrong; status files are hot files.
- [03. Things I put off disappear](03-deferred-things-vanish.md): leftovers from a unit of work need a home when it closes.
- [04. I lose the thread](04-losing-the-thread.md): overnight parallel work becomes the owner's decision queue.
- [06. Decisions I made do not stick](06-decisions-do-not-stick.md): ask the owner, or decide and record.
- [10. The instruction file keeps growing](10-instructions-keep-growing.md): facts that belong to no item end up in always-loaded instructions.
- [11. Which part a change belongs in](11-which-part-does-this-belong-to.md): partitioning lanes needs those boundaries.
- [13. What can I trust](13-cannot-read-everything.md): size caps exist so someone can review; handbacks are claims.
- [15. What people tried and dropped](15-tried-and-dropped.md): coordination machinery is often dropped; graphty's landing systems are told there.
- [17. Working alone or inside a team](17-alone-or-in-a-team.md): claims across people, and outside agents' pull requests.
