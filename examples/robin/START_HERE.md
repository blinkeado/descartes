# Start here

## ⏱️ Execution state — 2026-11-19, maintained by the coordinator

**The campaign has started.** Read this block before the banner below it, because that banner describes the
state at provisioning and is now historical. It is kept legible rather than rewritten, per engine rule 10.

| Item | State, on file evidence |
|---|---|
| Passes run | **1** (ant 1, HUNT, 2026-11-19), plus one round of record-state corrections that added no findings |
| Ant 1 | **open** · rung 2 (method) · 8 findings: F1–F5 and F7–F8 at SUSPECT, F6 REFUTED and withdrawn with its original text preserved |
| Ledgers | no longer empty — `ANT_REGISTRY.md`, `FINDINGS.md`, `LOOP_LOG.md`, `MEMORY.md`, `CONFLICTS.md`, `OPEN_QUESTIONS.md`, `PROPOSED_DEFINITION_UPDATES.md` all carry pass-1 content |
| Open records | `CONFLICTS.md` C1, C2 · `OPEN_QUESTIONS.md` Q1–Q7 (Q6 resolved) · `PROPOSED_DEFINITION_UPDATES.md` Proposal #1, **PROPOSED, not applied**, routed to the director |
| Claim inventory | [`CLAIM_INVENTORY.md`](CLAIM_INVENTORY.md) **v1 exists** — built by the main session as documentary preparation, with its own declared limits. It holds no findings |
| Corpus | the **article proper** is now in the corpus with its hash (`CORPUS_AND_ACCESS.md`), closing the pass-1 Q5 gap |
| Git | `HEAD` still `bc19f35`. Nothing from pass 1 is committed: the director authorizes each git operation individually and this one is pending |
| Next tick | pass 2, VERIFY of F2 and F4 by a route independent of the two cited sources |

**§3 below has been executed and passed** — the nine ledgers were verified byte-identical to the shipped empty
templates, verified tracked by git, and all seven corpus files verified against their recorded hashes, on
2026-11-19 before the first firing. Do not re-run it as though it were pending; re-run it only to re-measure.

---

> 🔴 **The campaign has not started. Zero passes have run.**
>
> You are **not** inheriting work in progress. No ant has been pre-registered, no ledger has a single entry, no
> finding exists at any confidence level, and no doubt has been audited. The nine ledgers are the empty
> templates, byte-identical to the ones shipped with the engine.
>
> What exists is **provisioning only**: the scope is frozen, the corpus is measured, the queue is ordered, and
> the engine version is pinned. Everything in these files is preparation, and none of it is a result.
>
> **Your first move is §3 below, then the pre-registration in §4.** Nothing before that.
>
> Do not report, reuse or cite anything here as a finding. There are no findings yet.

You are the coordinator of an audit that is scoped and provisioned but has not run its first pass. This file
tells you what to read, in what order, what the audit is actually about, and what to do first.

Read `/CLAUDE.md` at the worktree root before this file if you have not. It carries the rules; this file
carries the orientation.

---

## 1. What is being audited, and why it is delicate

**Robin** is a multi-agent AI system built by FutureHouse to automate scientific discovery. Its paper is
*A multi-agent system for automating scientific discovery*, Nature **655**, 497–505 (2026),
DOI `10.1038/s41586-026-10652-y`. The paper reports that Robin — coordinating literature agents (Crow, Falcon)
and a data-analysis agent (Finch) — proposed therapeutic candidates for **dry age-related macular degeneration**,
that the authors tested them experimentally, and that one candidate, **ripasudil**, increased retinal pigment
epithelium phagocytosis **1.89-fold** over control. It also reports an RNA-seq mechanism (ABCA1 upregulation
under the ROCK inhibitor Y-27632), a set of system evaluations, and large efficiency gains.

**The commission** is to determine, claim by claim, which of those assertions hold, which need their scope
narrowed, which are refuted, and which cannot be resolved with the available materials. **Results favourable to
the paper are preserved too** — the director said so explicitly. This is an audit, not a prosecution. An
unsupported attack on a sound claim is as much a failure as a missed defect.

**Why it is delicate, and you should hold this the whole way through:** you are auditing a multi-agent
scientific discovery system *using* a multi-agent scientific discovery system. The failure modes you are
hunting in Robin are of the same class as your own — attributing to the system what a human did, converting
inter-agent agreement into evidence, declaring absences from narrow probes. Be harder on your own findings than
on theirs. This is recorded as declared limit #2 in `AUDIT_CHARTER.md`, and it is not a formality.

## 2. Read in this order

| # | File | Why |
|---|---|---|
| 1 | `/CLAUDE.md` | your role, the engine's rules, the director's rules, the quarantine, the repo geometry |
| 2 | `COMMISSION_from_director.md` | the contract, verbatim. **Two messages: the second amends the first.** Read both; the file states exactly which obligations fell |
| 3 | `AUDIT_CHARTER.md` | the scope, the six fronts, the close condition, and the six declared limits |
| 4 | `CORPUS_AND_ACCESS.md` | what material exists, what was measured, and which test each one permits or blocks |
| 5 | `ANT_ORDER.md` | the queue and the reasoning behind the order |
| 6 | `ENGINE_VERSION.md` | the exact engine version, including one uncommitted clause whose efficacy is unevaluated |
| 7 | `COORDINATOR.md` (worktree root) | the heartbeat contract you operate under. Short. ⚠️ on this branch it carries an approved clause that is in no other branch — `ENGINE_VERSION.md` explains it |
| 8 | `PROTOCOL.md` (worktree root) | the canonical workflow: pre-phase 0 plus seven phases, twelve decision rules, the confidence model |
| 9 | `examples/mpra-eqtl-discordance/CASE_RECORD.md` | the reference example of this engine catching its own error. Not required, but it teaches the standard faster than the protocol does. ⚠️ **POINTER CORRECTED 2026-12-13: this row read `README.md`, which was shortened to a case-study front door that day; the full record it describes moved to `CASE_RECORD.md`. Original cell text, preserved per rule 10: `examples/mpra-eqtl-discordance/README.md`** |

**The engine is in this checkout, not somewhere else.** `PROTOCOL.md`, `COORDINATOR.md`, `agents/`, `commands/`,
`docs/` and `templates/agent-memory/` all sit at the worktree root. You do not need to find, clone or download a
Descartes repository — this worktree is one. `/CLAUDE.md` §1 has the full map.

Do **not** read `examples/art-prior-art/` to orient yourself. See the quarantine in `/CLAUDE.md` §7.

## 3. The first thing to do: verify your own provisioning

Before any science. Three checks, all cheap, because a campaign built on a wrong assumption about its own
records wastes every pass after it:

1. **Are the nine ledgers present and genuinely empty?** They should be at `examples/robin/ledgers/<agent>/`,
   copied from `templates/agent-memory/`. `ENGINE_VERSION.md` carries each template's sha256 so you can prove
   they are the unmodified empty originals and carry nothing from another case.
   **They are not in `.claude/agent-memory/`, and that is deliberate** — `.gitignore` blocks that path here, so
   the shipped default would leave every ledger untracked. You must pin each agent to its absolute ledger path
   on every firing, or it will resolve the default and write where nothing is recorded.
2. **Are they tracked by git?** `git status` and `git log` are free. This repository's `.gitignore` blocks
   `.claude/agent-memory/`, so a ledger in the engine's default location would be invisible to every commit.
   If a ledger is untracked, stop and fix that before a pass writes into it.
3. **Does the corpus match its hashes?** `CORPUS_AND_ACCESS.md` lists them, and
   `[LOCAL_PATH:robin-corpus]/README.md` gives the re-fetch commands. A hash mismatch means
   the publisher changed the file — record it, do not overwrite it.

## 4. The first ant

**Ant 1: does the published 1.89-fold ripasudil result reproduce from the deposited source data, and what
accounts for the 1.75-fold figure the human analysis obtained from the same wells?**

Why this one first, out of six: it is the paper's central experimental claim about its lead candidate; the
source data is complete and in hand (Supplementary Table 4, Supplementary Fig. 15, Fig. 4b), so it is
simultaneously the most important and the cheapest; and the amendment in the commission redirected the audit to
exactly this question. The 1.89-versus-1.75 gap is also the cleanest quantitative handle anywhere in the paper
on the agent-contribution question — two analyses, the same wells, different numbers.

`ANT_ORDER.md` holds the full queue. Work **one ant at a time**.

**Before the pass, not after:** freeze the pre-registration in `ledgers/data-reuse-discovery-ant/ANT_REGISTRY.md`
— the question, the scope, the frozen definitions, the possible outcomes, what would falsify it, what conclusion
could change, and the power gate if the hypothesis compares groups by magnitude or detection. Freezing it
afterwards is HARKing, and it is the easiest rule in the engine to skip.

Then fire the executor for **exactly one pass**, giving it today's date and instructing it to **persist to disk
as it goes**, not at the close. That second instruction is not bureaucratic: a previous run lost an
eighteen-minute pass and an entire audit at once because both were saving only at the end.

## 5. What the director expects, and in what order

1. A **brief** report of the corpus, the real measured access, and the chosen ant order. The substance of this
   is already in `CORPUS_AND_ACCESS.md` and `ANT_ORDER.md` — confirm it still holds rather than redoing it.
2. Then **start ant 1 and keep the cycle running without asking him to confirm each pass.** He authorized the
   scope; stopping after every pass to ask is itself a failure mode.
3. What you *do* put to him every time: **any git operation** beyond `status`/`diff`/`log`, and **any expensive
   compute**. Those two, always.

Surface to him, as `COORDINATOR.md` §8 requires: any finding whose confidence has flipped three or more times
(the question is underdetermined and the confidence level alone hides it); any doubt-audit batch that kills more
than half its items (suspect over-pruning by the auditor, not failure by the executor); any entry in
`PROPOSED_DEFINITION_UPDATES.md`; and any `NEXT PASS SHOULD: human attention:` line.

## 6. One open item you inherit

**`COORDINATOR.md` on this branch diverges from `main` on purpose**, by the one approved clause described in
`ENGINE_VERSION.md`. This is a deliberate, documented divergence, not drift.

It carries an obligation: **if `main` moves, that divergence has to be reconciled consciously** — by reading
both versions and deciding — and never discovered through a merge conflict. The director asked for this to be
recorded as an open item, and it stays open for as long as the branch does. Check it whenever you touch the
engine files, and put the reconciliation to him rather than resolving it yourself.

## 7. What "done" means

The audit closes only with a matrix covering **every** inventoried claim as one of: supported, supported at
reduced scope, refuted, or not resolvable with the available materials — each with its evidence, confidence and
limitations. **Do not close while any claim lacks an explicit state**, and keep the scientific state of a claim
separate from the administrative state of the task. Those two drifting apart is how the previous case got
disordered.

A negative-diagnostic close is a result, equal to a positive one. A negative dressed up as a weak positive is
not a result at all.
