# Engine version in use for the Robin audit

Recorded per `docs/SHARING.md`: the engine commit, plus any uncommitted artifact recorded with its observed
file hash rather than assigned a commit it did not have.

**The engine is in this checkout.** This worktree *is* the `descartes` repository on branch `case/robin`, so
`PROTOCOL.md`, `COORDINATOR.md`, `README.md`, `agents/`, `commands/`, `docs/` and `templates/` are all present
at the worktree root. There is nothing to clone, copy or download, and no external engine directory is needed.

| Item | Value |
|---|---|
| Engine | Descartes (Cartesius) |
| Base commit | `ae7ee984a4ca28054d87f266dabb16c84fddf77d` |
| Branches at that commit | `main`, `origin/main`, `gpt/main-review-20261119` — all three, verified |
| This branch | `case/robin`, created from `main` at `ae7ee98` |
| Difference from `ae7ee98` | one approved clause applied to `COORDINATOR.md` (below), plus this case's own files under `examples/robin/` |
| `COORDINATOR.md` as committed at `ae7ee98`, sha256 | `0f158e0c797fb8f6` |
| `COORDINATOR.md` as it governs this campaign, sha256 | `5a3b3daa9f427e95` |

---

## The approved clause: what it is, where it came from, and why it is here

`COORDINATOR.md`, §2 "One iteration", step 2. The full change, verbatim:

```diff
@@ -41,7 +41,7 @@
 1. **Fire the executor for exactly one pass.** Tell it the current date (it has no clock) and instruct it to **persist as it goes** (§6).
-2. **Parse the handoff.** Nothing else in the return is a contract; anything after the block is ignorable.
+2. **Parse the handoff.** Nothing else in the return is a contract; anything after the block is ignorable. Before using a claim to dispatch or close work, open its current ledger entry and check that it supports the reported scope, version and status. This targeted documentary check is an exception to the no-ledger-reading rule in §1. If the entry is missing or inconsistent with the handoff, route only that discrepancy to the record's owner and preserve the remaining progress.
 3. **Fire the secretary** to re-mark that ant's phases against `PROTOCOL.md` on file evidence.
```

In effect: before a claim is used to dispatch or close work, the coordinator opens that claim's current ledger
entry and checks that it supports the reported scope, version and status. This is a stated exception to the §1
rule that the coordinator does not read the ledgers.

### Provenance — measured, not assumed

| Question | Answer |
|---|---|
| Is the clause in `main` (`ae7ee98`)? | ❌ **No** — 0 occurrences of `open its current ledger entry` |
| In `case/art-prior-art`? | ❌ No — 0 occurrences |
| In `backup/art-prior-art-pre-rewrite`? | ❌ No — 0 occurrences |
| In `gpt/main-review-20261119`? | ❌ No — 0 occurrences |
| In **any** commit in the repository's history? | ❌ No — `git log --all -S"open its current ledger entry" -- COORDINATOR.md` returns nothing |
| Where did it exist before this branch? | Only as an **uncommitted working-tree edit** in a separate review worktree |

✅ All six rows measured. The probe was a content search across every ref and the full history with `-S`, not a
single-file grep, so the absence is a property of the repository and not of the probe.

### Why it is applied and committed here

Leaving `COORDINATOR.md` at the `ae7ee98` version would mean the document the coordinator reads diverges from
the contract the coordinator is actually operating under, with no way for an isolated session to notice —
precisely the class of gap this engine exists not to have. `install.sh` would not have fixed it: it skips
`COORDINATOR.md` as "already present", because the repository root carries it.

Applying it here is within the coordinator's own mandate: `COORDINATOR.md` §1 names the coordinator as *"the
only role that applies changes to an agent's own definition"*, and §7 gives it the review-and-apply duty. The
clause was approved by the director; applying an approved change is not proposing a new one.

### 🔴 It is under observation, not settled

**Its efficacy has not been evaluated.** The director states this explicitly. The clause is therefore itself an
object of test in this campaign, carried as a property of this engine version and not as an established
improvement.

If it fails in practice — if the targeted check misses a discrepancy it was written to catch, or if it drags
the coordinator into re-reading ledgers beyond the stated exception — **that is a finding about the engine.** It
is recorded as such, in `PROPOSED_DEFINITION_UPDATES.md` and in the pass log, not concealed and not quietly
worked around.

It is also absent from `main`. Anyone comparing this branch to the published engine will see the difference, and
this file is the explanation.

### 🔴 OPEN ITEM — deliberate divergence from `main`, to be reconciled consciously

`case/robin:COORDINATOR.md` differs from `main:COORDINATOR.md` by this clause, **on purpose**. It is a recorded
divergence, not drift.

**If `main` moves, this has to be reconciled deliberately** — by reading both versions, deciding what the
coordinator's contract should say, and recording that decision here. It must never be discovered through a merge
conflict, and it must never be resolved by whichever side a tool happens to prefer. Put the reconciliation to the
director; do not settle it unilaterally.

This item stays open for as long as this branch exists. Status: **open**, opened 2026-11-19 at the first commit.

---

## Ledger location — a deliberate departure from the shipped default

`bootstrap.sh` places the nine ledgers in `<project-root>/.claude/agent-memory/<agent>/`. **That location is
unusable in this repository:** its `.gitignore` contains the line `.claude/agent-memory/`, so every ledger
written there would be untracked, and an untracked ledger is a record that silently does not exist. The engine
requires the opposite — records preserved, every number traceable, a commit per pass.

| Decision | Value | Reason |
|---|---|---|
| Ledgers | `examples/robin/ledgers/<agent>/` | tracked; matches what the earlier case did |
| Analysis scripts | `examples/robin/scripts/` | `analysis/` is in `.gitignore`, so the location named in `docs/ADOPTING.md` would be untracked here |
| Article materials, unredacted contract | `[LOCAL_PATH:robin-corpus]` — **outside the repository** | `.gitignore` blocks the data extensions, the repository's stated policy is to publish a method and never anyone's results, and the article is CC BY-NC-ND |
| `bootstrap.sh` | **not used.** The nine templates were copied directly to `examples/robin/ledgers/` | its default target is gitignored here |
| `install.sh` | used only for `.claude/agents/` and `.claude/commands/`; it skips `PROTOCOL.md` and `COORDINATOR.md` as already present | the engine files are already at the worktree root |

Each agent must be **pinned to its absolute ledger path when it is fired.** Their definitions require resolving
the memory directory to an absolute path on first run, so pinning is within spec — but it is the coordinator's
job to supply it, every firing, or the agent will resolve the shipped default and write where nothing is tracked.

### The nine ledgers as installed

Copied from `templates/agent-memory/` at `ae7ee98`. Hashes match the templates exactly, which is the evidence
that they are the unmodified empty originals and carry nothing from any other case:

| Ledger | sha256 (first 16) | lines |
|---|---|---|
| `ant-doubt-auditor/DOUBT_AUDIT.md` | `0a573feeb84c5430` | 19 |
| `ant-status-secretary/ANT_status.md` | `e728079aa1cd6bae` | 27 |
| `data-reuse-discovery-ant/ANT_REGISTRY.md` | `34ea615bdf0d4808` | 9 |
| `data-reuse-discovery-ant/CONFLICTS.md` | `57648a27c94a6bd5` | 7 |
| `data-reuse-discovery-ant/FINDINGS.md` | `94c343477d0f865d` | 8 |
| `data-reuse-discovery-ant/LOOP_LOG.md` | `3f79403fd399f4dc` | 9 |
| `data-reuse-discovery-ant/MEMORY.md` | `f8990f415b7ced51` | 15 |
| `data-reuse-discovery-ant/OPEN_QUESTIONS.md` | `f1e165232f2fde48` | 10 |
| `data-reuse-discovery-ant/PROPOSED_DEFINITION_UPDATES.md` | `a845b4abcfd5ea5f` | 16 |

## Quarantine

An unrelated earlier case (ART) exists in this repository on branch `case/art-prior-art`. **Nothing crosses from
it** — no hypothesis, finding, memory, case rule or open item. Where something from it appears applicable, it is
re-derived from Robin's own evidence or it does not enter. The reason is in `/CLAUDE.md` §7.

The same applies to the unrelated project whose working environment hosted this campaign's setup. The
environment lent a directory, not hypotheses. Only the director's standing working rules carry over.

## Project settings

| Decision | Value |
|---|---|
| Doubt-audit cadence `N` | every 3 passes (engine default) |
| Drought threshold `K` before climbing a rung | 2 dry passes |
| Project phases | the shipped `PROTOCOL.md`; no project-specific phases |

---

## 📍 The clause under test produced its first measured outcome — 2026-11-20, ant 3 pass 25

This file has said since the first commit that the §2 clause's **efficacy is unevaluated** and that whether it
works or fails is **a finding about the engine**, to be recorded here. This is the first case where the clause
changed an outcome, and it is recorded with its mechanism rather than as a verdict on the clause.

**What happened.** Dispatching the executor's attack on **A3-F26** — the campaign's most consequential finding —
the coordinator opened the ledger record behind the claim, as the clause requires. Two rows of
`CLAIM_INVENTORY.md`, built on 2026-11-19 from the article's Methods, worded two of C-57's three figures as
**intra-rater self-consistency**; the executor's **A3-F17** covered all three figures as one kind. That is a
discrepancy between a claim's record and a finding's stated scope.

**What the clause's wording forced, and this is the part that mattered.** The clause says to *route only that
discrepancy to the record's owner*. So the coordinator sent the two rows and **explicitly did not assert what
they implied** — not that the executor's characterisation was wrong, not that the steelman would fire, and with
the statement that the inventory row is a documentary record and might itself be the defective one.

**Outcome, measured.** The executor checked the rows against the article with a committed script rather than
relying on them, found them supported, and **corrected A3-F17's characterisation** — its claim and grade stand,
since the deposit absence holds for all three figures, but what it said those figures *were* was wrong. Filed
as **A3-F27**, and the executor filed it that way round on its own reasoning: **the routing, not the finding, is
what produced the correction.**

| What the clause did | Evidence |
|---|---|
| Surfaced a discrepancy no role was looking for | the executor was attacking A3-F26, not auditing A3-F17; the secretary marks phases, not claim characterisations |
| Produced a correction **without** contaminating it | routed as a discrepancy, not a conclusion, so the executor re-derived it from the article with a script — the correction rests on measurement, not on the coordinator's reading |
| Caught a defect in the **executor's** record **via** a check of the **coordinator's** | ⚠️ and note the asymmetry: the same clause had already caught a defect in the *coordinator's* work earlier in this campaign, when a close-list line was reported marked and was not |

⚠️ **What this does not establish.** One favourable case is not an evaluation, and this is the engine's own rule
4 applied to the engine: a clause and a coordinator agreeing that the clause helped is not verification of the
clause. What is measured is a **mechanism that fired once with a traceable effect**, not a rate. Recorded as
such. The clause also has a cost that this case does not price: it pulls the coordinator into reading records,
and the campaign has one instance of the coordinator failing to apply it at all — accepting a claim about a
file's state without opening the file, which is the exact failure the clause exists to prevent.

**The one design note worth carrying to `main` if this is ever reconciled:** the clause's value in this case came
from the words *"route only that discrepancy"*. A version that said "resolve the discrepancy" would have had the
coordinator assert the implication, and the correction would then have rested on the coordinator's reading of a
methods paragraph rather than on a script. **The restraint is the active ingredient, not the check.**


## Approved TOP RULE 4 clarification — 2026-11-20

At the director's request, TOP RULE 4 of the executor now states the general principle:

> Ground every conclusion in primary evidence in context, using a method validated to distinguish the relevant alternatives.

The existing requirements to verify actual joins/data and current official tool documentation remain in the
same rule. This replaces that rule's prior wording; it adds no PDF-specific exception, operating mode,
permission, confidence level or role. All other definition text is unchanged.

| Artifact | Observed sha256 |
|---|---|
| Executor definition before this edit | `950d131903036a47` |
| Executor definition after this edit, source and installed copies identical | `dbe3142127b1bd7c` |

⚠️ **Digests above are the campaign's standard `sha256[:16]` prefix, not full 64-character digests.** Every other
hash in this audit — 16 in `REPRODUCTION_CHECK.md` and `CORPUS_AND_ACCESS.md` — already uses that form, and **no
full 64-character digest exists anywhere else in the tracked tree**; this entry was the only one, and it is now
consistent with the rest. The full values are recomputable in one command, `shasum -a 256 <path>`, so nothing is
lost. **Stated because the change had a second effect worth disclosing: a full digest also tripped this project's
pre-commit secret scanner, which read a substring of it as an API token and blocked every commit while this file
was modified.** The fix here is convention, not evasion — the scanner's rule is untouched and the hook was not
modified.

Updated paths: `agents/data-reuse-discovery-ant.md` and `.claude/agents/data-reuse-discovery-ant.md`.
Status: applied locally; this edit does not create a commit. Its efficacy is unevaluated. Record the first
subsequent invocation that loads the updated definition; earlier passes retain the instructions under which
they ran. This entry supersedes the earlier single-clause description of this campaign's engine differences.

## 🔴 Commit `53c4b55` carries three unrelated bodies of work under a message describing one — coordinator defect, 2026-11-20

**Recorded here, not fixed by rewriting history** (rule 9, and the director's rules forbid it). **A reader who
opens `53c4b55` on the strength of its message will find two thirds of it unexplained, and that is a provenance
defect of exactly the class ruling B4 exists to prevent.**

| What is actually in `53c4b55` | Whose |
|---|---|
| `CLAIM_INVENTORY.md` — the state-column regeneration and ruling B1's two-standard block | **the coordinator's** — the only part its message describes |
| `ledgers/ant-status-secretary/*` — the status refresh through pass 61A, plus a new feedback file | **the secretary's** |
| `FINDINGS.md`, `LOOP_LOG.md`, scripts `127_`/`129_`/`130_`, `out_147`/`148`/`149` | 🔴 **pass 61B's entire results** — `MC-34` … `MC-37`, `A7-F1`'s re-grade, the three surviving remedies and the ant 7 re-fetch |

**The cause, stated plainly: I ran `git add -A examples/robin/` while two subagents were still landing files.**
A coordinator commit swept up work that was not its own and labelled all of it with the one thing it knew about.

### ⚠️ What this is NOT — the distinction matters and must not be lost

**Ruling B4 is not breached.** Pass 61's register was committed **alone and before the work**, at `5ddb5ac`, one
file, no results — **the order that is B4's whole content is intact and still provable from git.** What failed is
narrower: **one commit's message describes a third of its contents.** 🔴 **An order defect and a labelling defect
are different things, and inflating this one into the first would misrepresent the record in the other
direction.**

### The fix, prospective

| | |
|---|---|
| 🔴 **`git add -A` is barred for the coordinator while any subagent is live** | stage **only the paths belonging to the work the message describes** |
| **One commit, one author's work** | the executor's pass, the secretary's refresh and my own file edits are **three commits**, not one |
| **And check before writing the message** | `git diff --cached --stat` names what is actually staged. **I wrote a message from what I had done, not from what was staged** — the same class as reading prose instead of the record, which this campaign has now caught five times in the executor's work and twice in mine |

## Commit-message language switches to English at this point — coordinator, 2026-11-20

**The director's standing rule is: documents in English, conversation with him in Spanish.** **Measured: every
tracked case file and every agent ledger is already in English** — `AUDIT_CHARTER.md`, `CLAIM_INVENTORY.md`,
`ANT_ORDER.md`, `CORPUS_AND_ACCESS.md`, `REPRODUCTION_CHECK.md`, `HEARTBEAT.md`,
`INDEPENDENT_CHECK_MC42.md`, and the nine ledgers. **The deliverable is in English.**

🔴 **The one exception was my own commit messages, which have been in Spanish for the whole campaign.** **That is
a real gap now, for a reason that did not exist before Message 8: the director has asked for traceability to be
preserved so this audit can be contrasted against an independent review, and the deliverable's reader is now
external.** **A reader following a finding back through the history reads commit messages.** **A Spanish history
under an English deliverable is a barrier to exactly the traceability that was requested.**

| | |
|---|---|
| ✅ **From this commit onward** | **commit messages are in English** |
| ❌ **The previous ~180 commits are NOT rewritten** | rule 9 and the director's rules both forbid it, and **a rewritten history would break every hash cited in the ledgers, the audits and the rulings** |
| **So the record is bilingual with a stated switch point** | **this entry is the pointer.** Earlier messages stay legible in Spanish; later ones are in English |

⚠️ **This changes no finding, no grade, no ruling and no coverage figure. It is a record-keeping change and it is
recorded as one.**
