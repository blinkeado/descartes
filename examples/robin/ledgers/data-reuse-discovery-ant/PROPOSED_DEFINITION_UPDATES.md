# Proposed definition updates

> The executor does not edit its own definition. It proposes here; the coordinator validates the YAML
> and the logic and applies it, and the change takes effect at the next session start.
> Proposals that weaken a TOP RULE, grant scheduling/tool permissions, or permit believing on first
> look are not applicable: they are routed to the human.

<!--
## Proposal #N, short title, YYYY-MM-DD
**Trigger:** which pass(es) raised this (one line).
**Symptom:** what went wrong / could be better, with a concrete example from a pass.
**Proposed change:** TARGET SECTION §N; OLD (verbatim) -> NEW (verbatim), so it applies as a literal edit.
**Justification:** why this and not the alternatives; cost vs gain.
**Risk:** what breaks if it is applied wrong.
**Status:** PROPOSED   (the coordinator sets APPLIED / REJECTED / DEFERRED)
-->

## Proposal #1, admitting a source-stated definition without HARKing, 2026-11-19
**Trigger:** ant 1, pass 1.
**Symptom:** the pre-registration froze two aggregation rules (R1 ratio-of-means, R2 mean-of-ratios) and the
clause "No third rule is added after seeing the data". On opening `Supp Table 4` the source turned out to carry
its **own** normalization column (`Normalized MFI`, per-plate), whose mean is what reproduces the published
1.89. Neither frozen rule reproduces anything. The honest move — use the source's own definition — is formally
indistinguishable, under §6 and TOP RULE 6 as written, from inventing a third rule to fit the number. I handled
it ad hoc, by computing it and labelling it `DECLARED ADDITION, not pre-registered`, which worked but is not in
the definition and depends on the executor volunteering the label.
**Proposed change:** TARGET SECTION §5 (verification protocol), after item 2 "Trace to file".
OLD (verbatim):
`3. **Obvious-artefact guards.** Ask "what is the dumbest way this could be an artefact?" and test it:`
NEW (verbatim):
`2b. **Source-stated definitions are admissible; fitted ones are not.** If the data, once opened, carries its own stated definition of the measure (a named column, a documented normalization) that is not among the frozen rules, it MAY be computed, on three conditions: it is labelled SOURCE-STATED, NOT PRE-REGISTERED at the point of use; the frozen rules are reported alongside it with their results, never replaced by it; and it is admitted because the source states it, never because it fits the target value. Any rule that is neither frozen nor source-stated is EXPLORATORY: report it as a fit, never as the rule.`
`3. **Obvious-artefact guards.** Ask "what is the dumbest way this could be an artefact?" and test it:`
**Justification:** the alternative is either HARKing (silently adopt the fitting rule) or a false negative
(declare the published number irreproducible because my two guesses missed, when the source states the rule
plainly). The three conditions keep the anti-HARKing teeth: the frozen rules still have to be reported with
their failures, so the reader sees what was predicted and what was not. The alternative of pre-registering
"whatever rule the source states" is not available, because the rule cannot be known before the file is opened,
and the engine forbids opening it first.
**Risk:** the loophole is "the source states it" — an executor could stretch that to cover a rule it merely
inferred. Mitigation is in the wording: a *named column or documented normalization*, not an inference. If
applied too loosely it weakens TOP RULE 6, so a reviewer should check that the frozen rules' results are still
printed next to the source-stated one.
**Status:** DEFERRED (coordinator, 2026-11-20, by the director's decision — the engine definition stays unchanged; a dated addendum documents the source-stated rule instead)

## Proposal #2, a rung can end by being answered, not only by drought, 2026-11-20
**Trigger:** the doubt auditor's batch-1 observation on passes 1–3, routed to me by the coordinator.
**Symptom:** the record shows climbs 1→2, 2→3 and 3→4 with **zero dry passes declared**, while §5c ties a climb
to K consecutive dry passes at the rung. As written, none of the three was licensed. But none followed a
drought either: rung 1 ended because its question was *answered* (the number reproduced — 62/62 internal
arithmetic, per-well inputs present), rung 2 because its question was *answered* (independent pixel measurement
agreed and the out-of-sample test held), and rung 3 because its route was *blocked* (the deposit contains no
round-2 Finch analysis, F17). Following the rule literally would have required declaring two dry passes at
rung 1 — two passes spent not doubting anything — before being allowed to move, which manufactures exactly the
pressure toward decorative doubt that TOP RULE 11 exists to remove.
**Proposed change:** TARGET SECTION §5c, the drought paragraph.
OLD (verbatim):
`**Drought is a promotion signal (TOP RULE 11).** K consecutive dry passes at rung N ⇒ climb to rung N+1.`
NEW (verbatim):
`**A rung ends in one of three ways, and each licenses a climb (TOP RULE 11).** (a) DROUGHT: K consecutive dry passes at rung N. (b) ANSWERED: the rung's question has been settled by a gated doubt, so no further doubt at that rung could move any confidence. (c) BLOCKED: the evidence that could settle the rung's question is demonstrably unavailable, with the probe shown adequate. Record which of the three licensed each climb, in LOOP_LOG.md, naming the doubt or the blocked route. A climb recorded as ANSWERED that cannot name the doubt that answered it is a fabricated climb, and is the same failure as a fabricated doubt.`
**Justification:** the rule's purpose is to stop an agent re-doubting an exhausted rung to look busy. Drought is
one way a rung exhausts; a question being answered is another, and a route being blocked is a third. The
alternative — keeping the rule and declaring dry passes I did not have — would put false entries in the ledger
to satisfy a counter. The naming requirement in (b) and (c) is what keeps the new routes from becoming an
excuse: a climb must cite the gated doubt or the demonstrated blockage, which is checkable by the auditor.
**Risk:** (b) is the loophole — "answered" is self-declared, and an agent that wants to climb can assert it.
Mitigation is the naming requirement plus the auditor's existing power to kill the doubt that is claimed to
have answered the rung; if that doubt is killed, the climb loses its licence. If applied loosely it weakens the
drought discipline, so a reviewer should check that each ANSWERED climb names a doubt that SURVIVES.
**Conflict of interest, declared:** this proposal would retroactively make my own three unlicensed climbs
licensed. I raise it because the coordinator routed the observation to me and §14 puts proposals here, not
because the deviation should be excused — the deviation is recorded in `LOOP_LOG.md` either way, and stands
whether or not this is adopted.
**Status:** PROPOSED

## Proposal #3, a close type for an ant whose sub-questions close differently, 2026-11-20
**Trigger:** ant 1's close, pass 4; raised by the secretary at pass 5 and routed to me by the coordinator.
**Symptom:** ant 1 asked two questions in one line — does the 1.89 reproduce, and what accounts for the 1.75.
The first closed **positive**, the second closed **negative-diagnostic**. The registry template offers
`open | closed-positive | closed-negative-diagnostic`, so I wrote `closed-split`, a value no reader of the
template can interpret. The interim fix is to write both template values in the one cell, each tagged with its
sub-question, which is readable but relies on prose rather than on a defined value.
**Proposed change:** TARGET SECTION §7, the `ANT_REGISTRY.md` row of the file table, and the status comment in
the template.
OLD (verbatim):
`<!-- Status: open | closed-positive | closed-negative-diagnostic -->`
NEW (verbatim):
`<!-- Status: open | closed-positive | closed-negative-diagnostic | closed-split -->`
`<!-- closed-split is only for an ant whose pre-registered sub-questions closed differently. It is not a way to avoid choosing: each sub-question MUST be named with its own close type, in the template's other two values, and each must satisfy that value's own gate independently. An ant whose halves cannot both be stated that way is not split, it is unfinished. -->`
**Justification:** the alternative is to force a single value and lose the half that does not fit. For ant 1
that would have meant either burying the refutation of C-04 under "closed-positive" or burying the reproduction
of the 1.89 under "closed-negative-diagnostic", and both are the headline result of the pass. Splitting the
question at pre-registration instead — two ants where I registered one — would also work, and is the better
habit, but it does not help an ant already frozen with a compound question.
**Risk:** `closed-split` becomes a way to avoid deciding, or to let a weak half ride on a strong one. The
second clause is the guard: each half must name its own close type and satisfy that type's own gate. Ant 1 is
the worked example — its positive half rests on CONFIRMED findings, and its negative-diagnostic half carries a
CONFIRMED negative with an explicitly PLAUSIBLE diagnosis, stated as such rather than averaged together.
**Status:** PROPOSED

## Proposal #4, pre-registered branches must be mutually exclusive, 2026-11-20
**Trigger:** Audit #4 over passes 10–12, routed to me by the coordinator, who does not propose engine changes.
**Symptom:** my branch conditions have overlapped **three times** — pass 9's branch 2, pass 11's branches 1 and
3, pass 12's B4 — and the auditor found the pass-11 case concrete: *"branch 1 (A2-F12 REFUTED) and branch 3
(the map's rows to PLAUSIBLE) are satisfied by the same state of the world"*. Branch 1 read "deposited contents
do not correspond to the article's enumerations", which the result satisfied, while branch 3 read "contents are
comparable but differ" — also satisfied. I applied branch 3 and the ledger did not say why branch 1's literal
condition went unmet. The underlying error was that branch 1 imported a **content** test into what was meant to
be a claim about the **counts**: the contents diverging does not make the count match superficial.

**Why this is a defect in the gate and not only in my drafting.** §5c requires every doubt to pre-register what
it would move. Overlapping conditions satisfy that requirement in letter while defeating it in substance,
because the author chooses **after seeing the result** which branch applies. In all three cases I chose the
branch that cost me, which is precisely why the problem is visible now rather than when it matters: the gate
has to hold when the choice is not the comfortable one.

**Proposed change:** TARGET SECTION §5c, the gate paragraph.
OLD (verbatim):
`**The gate. Run this BEFORE spending tokens on any doubt.** Every doubt pre-registers what it would move: *"if this test returns X, finding F moves CONFIRMED→Y."* If no possible result could move any confidence, the doubt is decorative, so do not run it. That is a dry signal, not a finding.`
NEW (verbatim):
`**The gate. Run this BEFORE spending tokens on any doubt.** Every doubt pre-registers what it would move: *"if this test returns X, finding F moves CONFIRMED→Y."* If no possible result could move any confidence, the doubt is decorative, so do not run it. That is a dry signal, not a finding. **The branches must be MUTUALLY EXCLUSIVE and each must name a confidence level.** No state of the world may satisfy two branches; where two could, the register states which takes precedence and why, before anything runs. Branches split on a numeric comparison freeze their threshold in the register and never widen it afterwards. A branch set in which the author can choose the applicable branch after seeing the result satisfies this gate in letter and defeats it in substance.`
**Justification:** the alternative is to leave it as register discipline enforced by the coordinator, which
works only while someone is checking every register — and the auditor found three instances that got through.
Putting it in the gate makes it checkable by the auditor against the definition rather than against a
coordinator's memory. The cost is a few extra lines per register and the discipline of asking "could two of
these be true at once?", which is cheap and was exactly the question I was not asking.
**Risk:** over-formalisation. A register could become a logic exercise that crowds out the substance of the
doubt, and genuine ambiguity does exist — pass 13's "partial extraction" case needed a precedence rule rather
than a cleaner split. The precedence clause is what keeps that honest instead of forcing false crispness.
**Relation to Proposal #2:** independent. #2 concerns when a rung may be left; this concerns how a doubt's
outcomes are written. Neither depends on the other.
**Status:** PROPOSED

## Proposal #5, grounds are append-only, and supersession is not only retraction, 2026-11-20
**Trigger:** the third instance of the same breach — F12 at pass 5, A2-F12 at pass 12, both caught by the
secretary, which only reads files.
**Symptom:** when a finding's confidence changes I have been **replacing** its grounds line rather than
appending beneath it. Engine rule 10 says a retraction is recorded with its original text legible, and twice
the original survived only in git. The coordinator asked whether this warrants a structural fix rather than a
third correction, and on looking at *why* it keeps happening I think it does, for a reason narrower than
carelessness: **rule 10 is written about retractions, and neither breach was a retraction.** F12 was a
demotion; A2-F12 was a **promotion**. A promotion overwriting the evidence that previously justified a lower
grade is not obviously covered by a rule about withdrawals, and that gap is what my editing habit kept falling
into. A rule I have to remember to extend by analogy is a rule I will keep breaking.
**Proposed change:** TARGET SECTION §8 (`FINDINGS.md` format), appended after the `flips:N` paragraph.
NEW (verbatim):
`**Grounds are append-only.** A finding's grounds line is never replaced. When a confidence changes — in EITHER direction, promotion as well as demotion or retraction — the superseded grounds stay on the page, struck through, with the new grade and its reason appended beneath them and the pass number of each. Rule 10's principle is not limited to retractions: the value of the ledger is that a reader meets the evidence that justified the earlier grade without consulting git history, and a promotion hides that evidence exactly as a retraction would. An entry whose headline and grade line disagree is a defect in its own right and is repaired, not left for the reader to reconcile.`
**Justification:** the alternative is a third correction and a fourth breach. The practical cost is one extra
blockquote per confidence change and a longer ledger — real, and the concision mandate in TOP RULE 8 is a
genuine counterweight. I judge the trade worth it because the superseded grounds are short and because the
whole evidential value of a self-correcting ledger is that the earlier state is legible; a ledger that is
concise because it deletes its own history is concise in the wrong place.
**Risk:** ledger growth, and a temptation to treat the struck-through text as still live. Mitigation is the
existing convention — strike-through plus a dated supersession note — which has worked where I applied it
(F6, F12a, A2-F1, A2-F3, A2-F5, A2-F2).
**Adopted as practice immediately, regardless of this proposal**: I do not need a definition change to stop
replacing lines, and I am not waiting for one.
**Status:** PROPOSED

### Amendment to Proposal #4, 2026-11-20 — the original text above stands; this is added beneath it

**Trigger:** a **fourth** recurrence, found by Audit #5 — and it is inside pass 13's **precedence clause**,
which is the device #4 proposes as the remedy. A precedence clause can itself be ambiguous, so **#4 as
drafted is insufficient**, and I am amending my own proposal rather than letting it go to the director in a
form the evidence has already outrun.

**What the four instances have in common**, which I had not seen and the coordinator named: every one is a
**comparison word whose direction was left implicit** — "outside" (pass 13), "comparable" and "do not
correspond" (pass 11), "enumerates" (pass 12). Mutual exclusivity was never quite the disease; it was the
symptom. **A comparison word without a direction is not a condition at all**, because it is satisfied by two
opposite states of the world, and the author picks between them after the result is in. In pass 13 the literal
reading of "outside the band" would have promoted my own finding; I took the conservative reading, which is
luck of disposition, not a property of the gate.

**Additional proposed text**, appended to the NEW block of Proposal #4:
`Every comparison in a branch condition states its DIRECTION explicitly. Not "outside the band" but "above the upper bound" or "below the lower bound"; not "differs" but "differs by more than X in either direction"; not "does not correspond" but the specific correspondence test and which way failure runs. A condition whose comparison word admits two opposite states is not a condition, and the precedence clause that resolves it is subject to the same requirement, since a precedence clause is itself a condition.`

**Why this and not more precedence clauses:** precedence resolves genuine ties between well-formed conditions.
It cannot repair a condition that was never well-formed, and pass 13 is the proof — the ambiguity was *in* the
precedence clause. Directionality is cheap to write, mechanically checkable by an auditor against the register
text alone, and would have caught all four instances.

**Risk, unchanged and now sharper:** over-formalisation, and a register that reads like a specification. I
accept that cost because the alternative has now recurred four times across four different devices, and
because the check an auditor can run — "does every comparison word in this register name a direction?" — is
one line of reading per branch.
**Status:** PROPOSED (amendment)

---

## Proposal #6, a branch's stated consequence must be entailed by its condition, 2026-11-20

**Trigger:** passes 20 and 24, the latter twice in one register. Raised at the coordinator's confirmation of the
moment, with the content mine. **The timing is the point:** I caught all three instances myself, in the pass
that produced them, which is when a rule should be proposed rather than after an auditor finds the fourth.

**Symptom.** A register freezes a branch as `CONDITION → CONSEQUENCE → confidence move`. In all three cases the
**condition was well-formed and fired correctly**, and the **consequence named something the condition does not
establish**. Three concrete instances:

1. **Pass 24, R3-A.** Condition: *a criterion carries no adequacy qualifier.* Stated consequence: *the
   denominator includes items a completed run **cannot fail**.* Those are different propositions — an analysis
   can genuinely fail "The data were normalized for plate-to-plate effects", which carries no qualifier. Had I
   reported the branch at its label, I would have claimed unfailability from a lexical absence.
2. **Pass 24, R3-B.** Condition: *the corpus states 10 is a selection from a larger generated set.* Stated
   consequence: *the rates are over **truncated tails**.* A truncated tail needs a **top-k** selection; the
   corpus says **randomly chosen**, so the condition fired and the consequence was **false**. The label did
   not distinguish random from top-k, and that distinction was the entire question.
3. **Pass 20, branch B.** Condition: two numeric thresholds on a split. Stated consequence: that the split
   **is an arm split**. `rank ≤10` met both thresholds and was **not** an arm split, which is why a
   diagnostic had to be introduced mid-pass and why Audit #8 spent four residues on it.

**The common shape:** the consequence is the *interesting* claim and the condition is the *measurable* one, and
freezing them together lets the interesting one ride in on the measurable one's firing. It is the inverse of
Audit #6's defect — there a branch **could not lose**; here a branch **wins more than it measured**.

**Proposed change.** TARGET SECTION **§5c**, the gate paragraph.

OLD (verbatim):
`**The gate. Run this BEFORE spending tokens on any doubt.** Every doubt pre-registers what it would move: *"if this test returns X, finding F moves CONFIRMED→Y."* If no possible result could move any confidence, the doubt is decorative, so do not run it. That is a dry signal, not a finding.`

NEW (verbatim):
`**The gate. Run this BEFORE spending tokens on any doubt.** Every doubt pre-registers what it would move: *"if this test returns X, finding F moves CONFIRMED→Y."* If no possible result could move any confidence, the doubt is decorative, so do not run it. That is a dry signal, not a finding. **And a branch's stated consequence must be ENTAILED by its condition.** Write the condition as what you will measure, then ask: could this condition hold and the consequence still be false? If it could, the branch is mis-specified — narrow the consequence to what the condition establishes, or replace the condition with one that establishes the consequence. When a branch fires and you then discover the gap, you report what the condition measured and you narrow the consequence yourself, in the finding, saying that you did.`

**Justification, and why this rather than the alternatives.** Three devices already exist for branch hygiene —
mutual exclusivity (#4), directional comparison words (#4 amendment), and the both-directions viability check
(can it fire, can it fail) — and **none of them catches this**, because the condition is well-formed, fires
correctly, and is checkable by every one of them. The defect is in the **inference** from condition to
consequence, which no existing device inspects. An auditor can check the new clause against the register text
alone, with one question per branch: *could the condition hold and the consequence be false?* That is cheaper
than any of the three instances cost to repair. The final sentence matters as much as the first: the gap will
sometimes be found only after the branch fires, and the rule must say that the honest move is to narrow in
public rather than to report the label.

**Risk.** It adds a reasoning step to every branch, and it can be over-applied — a pedant could demand formal
entailment where a well-understood operational definition is doing honest work, and so refuse to register any
branch at all. The mitigation is in the wording: the test is the **counterexample question**, not a proof
obligation. A branch survives if no counterexample can be stated, which is how all three instances above
would have been caught, since in each case the counterexample is a single sentence.

**Status:** PROPOSED

---

## Proposal #7, the branch grid must be complete over combinations, 2026-11-20

**Trigger:** pass 25, and the coordinator's ruling 1 at pass 26. He named the class and explicitly declined to
propose it, so the content is mine. **It is a different defect from #6 and must not be folded into it:** #6 is
a consequence **not entailed** by its condition; this is **a combination of fired branches with no declared
consequence at all.**

**Symptom, concrete.** Pass 25's register carried two doubts with three branches each (A1/A2/A3, B1/B2/B3) and
mapped consequences **per branch**, plus one combination explicitly — "B2 contributes to PLAUSIBLE **under
A2**". The pass fired **A1 and B2**. That combination had **no declared consequence**, and the narrowed finding
A3-F26 was left with no licensed grade. I held it at SUSPECT and declined to promote, because any promotion
would have rested on **a reading of my own register made after seeing the outcome** — which is #6's defect
arriving by a different door. The coordinator ruled the refusal correct, and the gap real.

**Why a per-branch grid is not enough.** With two doubts of three branches there are nine combinations, and a
register that declares consequences for six of them has three silent cells. Silence is not neutral: the
outcome lands in a cell, and whoever reads the register afterwards must either **invent** a consequence or
**decline** one. Inventing is HARKing; declining loses a result the pass actually earned. Neither is a correct
default, which is why the register must not be allowed to leave the cell empty.

**Proposed change.** TARGET SECTION **§5c**, the gate paragraph, appended after Proposal #6's clause.

OLD (verbatim, the end of the gate paragraph as #6 would leave it):
`When a branch fires and you then discover the gap, you report what the condition measured and you narrow the consequence yourself, in the finding, saying that you did.`

NEW (verbatim):
`When a branch fires and you then discover the gap, you report what the condition measured and you narrow the consequence yourself, in the finding, saying that you did. **And where a pass registers more than one doubt, the grid must be COMPLETE over the combinations that can co-occur.** Before freezing, enumerate the combinations and give each a consequence, or state in the register that a named combination is UNDECLARED and that the finding will be held at its prior confidence if it occurs. An undeclared combination that occurs is reported as such and the finding holds; it is never resolved by reading the register after the outcome.`

**Justification.** The fix is cheap at registration — enumerating six or nine cells is a table — and the
alternative cost is a result that cannot be recorded at the confidence it earned. The clause deliberately
offers **two** compliant forms: declare the cell, or declare it undeclared with a default. That matters,
because demanding a consequence for every cell of a large grid would push registers toward fewer doubts per
pass, which is the wrong incentive. Naming the default in advance is what removes the after-the-fact reading,
and it is the whole mechanism.

**Risk.** Combinatorial growth: three doubts of three branches is twenty-seven cells, and a register that
tries to enumerate them all becomes unreadable and will be skimmed. Mitigation, which I would accept as part
of the proposal: the obligation covers only combinations the register's own **precedence** does not already
resolve — a dominating branch collapses its whole row or column, as A2 would have here. In pass 25's case that
leaves exactly the one cell that was missed.

**Status:** PROPOSED


### Amendment to Proposal #7, 2026-11-20, pass 27 — the motivating instance is REPLACED, and the clause widens

**Nothing above is deleted.** The amendment is appended because the original must stay legible: a reader has to
be able to see which instance the proposal first rested on and why it was replaced.

**What changed, and it is a correction of me in my own favour.** Audit #9 ruled that my pass-25 register's
**own symmetry line already said "Only A2 + B2 promotes"**, so holding A3-F26 at its prior grade under A1+B2
**followed from the register** rather than from a gap in it. The auditor's words, as routed: describing it as a
*missing promotion path* **overstates the gap**, and register completeness is **not a §3 defect**. My decision
at pass 25 was still right — what is weaker than I stated is **the instance**, not the decision. So the
pass-25 case is demoted here to an illustration of the **cost** (a result the evidence would have supported,
declined), and it is no longer offered as the **defect**.

**The replacement instance, which the auditor did not weaken and which is strictly worse.** Pass 23's doubt B.
**B1's condition** — "the probe finds **every** frozen control keyword **and** the functional screen surfaces
**no** candidate" — was **literally false**: a candidate surfaced. **B3 fired**, and B3's declared consequence
was itself **conditional on a further test**: inspect the candidate's content, yielding either "the absence may
be false" or, if content is unreachable in the pass, "BLOCKED → future work". What actually happened is
**neither**: a candidate surfaced and **every** candidate was then disqualified by computed rules. That outcome
had **no declared yield at all**, and I resolved it **to B1's reading** — the branch whose condition was false.
🔴 **I acted on an undeclared path.** At pass 25 I declined a promotion; here I took a resolution. The
defect is the same and the conduct was worse, which is why this is now the motivating instance.

**The clause therefore widens.** Completeness is owed not only **across** doubts, over combinations of fired
branches, but **inside** a branch, over the outcomes of any further test its consequence is made conditional on.

**Revised NEW (verbatim), replacing the NEW text above** — same TARGET SECTION **§5c**, same insertion point:

`When a branch fires and you then discover the gap, you report what the condition measured and you narrow the consequence yourself, in the finding, saying that you did. **And where a pass registers more than one doubt, the grid must be COMPLETE over the combinations that can co-occur.** Before freezing, enumerate the combinations and give each a consequence, or state in the register that a named combination is UNDECLARED and that the finding will be held at its prior confidence if it occurs. An undeclared combination that occurs is reported as such and the finding holds; it is never resolved by reading the register after the outcome. **The same completeness is owed INSIDE a branch:** where a branch's consequence is itself conditional on a further test, every outcome of that test carries a declared yield — including the outcome in which the further test disqualifies every candidate. A branch reading "inspect X, then P or Q" must say what it yields when neither P nor Q obtains, or the pass will resolve it by borrowing a neighbouring branch's reading, which is reading the register after the outcome by another route.`

**Why not withdraw it.** The auditor killed the *strength of one example*, not the class. The pass-23 instance
is a register that **could not express what happened** and a pass that **filled the gap by hand**, which is
precisely what §5c's gate exists to prevent. Withdrawing on the strength of a correction that went in my favour
would be dropping a rule that constrains me because the argument for it got easier to dismiss.

⚠️ **Conflict of interest, declared as with Proposal #2.** The amended proposal would constrain my own future
registers, which is the direction that does not flatter me; but it also **replaces an instance an auditor
weakened with one I chose myself**, and I am not a disinterested judge of whether the replacement is stronger.
The pass-23 instance is checkable in `LOOP_LOG.md` — the pass-23 doubt-B branch table and the line recording
that B3 fired and "resolved to B1's reading on computed disqualifiers" — and a reader should check it rather
than take my word for it.

**Risk, unchanged plus one.** The combinatorial-growth risk and its precedence mitigation stand. The new half
adds a second: a branch with a conditional consequence invites a long tail of "what if the test returns
nothing" cells. Mitigation I would accept: the obligation is discharged by **one** default sentence per
conditional branch (“any other outcome of the inspection → the leg is INDETERMINATE and nothing moves”), not by
enumerating the tail.

**Status:** PROPOSED (amended 2026-11-20, pass 27; the original text above stands unaltered)

### Second amendment to Proposal #7, 2026-11-20, pass 30 — the evidence base has been reduced TWICE, both times in my favour

**Audit #10 declined to confirm two more of my own self-accusations**, and since both were offered as instances
of this proposal's class, the proposal must say so rather than keep standing on them:

- the **pass-29 hold** on A4-F3 — the auditor's reading is that **by the register's text the silent branch's
  condition was met and its consequence is exactly what I applied**, so the hold may be *that branch applied*
  rather than a departure from the register;
- the **branch that could not fire** — the auditor's reading is that **the register said only two strings were
  in hand and the Discussion sentence was unread**, so a branch requiring a task word for both figures was
  **not impossible from the register's text** at the time it was written.

**So the instance count now stands at: ONE instance the auditor has not reduced** — pass 23's doubt B, where a
branch's conditional consequence had no yield for what happened and **I resolved it to a false branch's
reading**, acting on an undeclared path — plus pass 25's, which the auditor said *overstates* the gap, and these
two, which it declined to confirm at all. 🔴 **An agent that can only delete has now deleted three of my
self-accusations.** That is the control working in the direction nobody designed it for, and the honest
consequence is that **this proposal is weaker than when it was written, not stronger.**

**I am not withdrawing it, and here is the reason, stated so it can be rejected.** Pass 30's register **did**
pre-empt an undeclared cell — the diagonal where D1-a and D2-a could not co-occur — and pre-empting cost one
table and no tokens, while the one unreduced instance cost a resolution taken by hand. **That asymmetry is the
whole case for the rule, and it is a cost argument rather than a defect count.** If the director reads a cost
argument as insufficient for a §5c clause, the right outcome is **REJECTED**, and I would record that as the
auditor's three deletions working rather than as a loss.

⚠️ **Conflict of interest, restated and now sharper:** every reduction has run in my favour, so I am the worst
available judge of whether what remains is enough. **The one unreduced instance is checkable in `LOOP_LOG.md`**
at pass 23's doubt-B table and the line recording that B3 fired and "resolved to B1's reading on computed
disqualifiers".

**Status:** PROPOSED (amended twice: 2026-11-20 pass 27, and 2026-11-20 pass 30; all earlier text stands unaltered)

## Proposal #8, carry the direction of each defect the way flips are carried, 2026-11-20
**Trigger:** pass 38B measured that **six of ten defects in ant 5 ran in the audited party's favour**, and the
coordinator ruled that the measurement be made an instrument rather than a caution. Passes 33–38 each caught defects
and each recorded the direction **in prose**, where no pass could total it.
**Symptom:** the definition's §6 carries `flips:N` because *a CONFIRMED that flipped four times is not the claim a
stable one is*. The same argument applies to direction and the definition does not make it: **a front where my own
instruments fail toward exoneration is a front where a favourable finding needs more scrutiny than an adverse one**,
which is the inverse of the asymmetry a reader expects of an auditor. Concretely, in ant 5 the direction was written
into five separate entries' prose across two passes, and the total existed nowhere until a coordinator read all five.
**Proposed change:** TARGET SECTION §8.
OLD (verbatim): `**Flips.** Append `flips:N` to any finding whose confidence has reversed at least once (§6). Omit when N=0. At `flips:3` or more the finding is also listed as OSCILLATING in the handoff.`
NEW (verbatim): `**Flips.** Append `flips:N` to any finding whose confidence has reversed at least once (§6). Omit when N=0. At `flips:3` or more the finding is also listed as OSCILLATING in the handoff.

**Direction.** Append `dir:FAV|ADV|NEU` to any finding that records a defect in your own instrument: `FAV` if the uncaught defect would have made the conclusion more favourable to the audited party (including by blocking an adverse claim's promotion), `ADV` if less favourable, `NEU` if the affected finding or its polarity cannot be named from the record. Carry the running per-front tally in the handoff. The tally counts the defects you CAUGHT — a detector-conditioned rate, never a rate of being wrong — and that ceiling travels with the number. On a front at `FAV >= 2 x ADV` with `n >= 8`, each FAVOURABLE finding needs one additional named independent check beyond its ceiling before promotion, declared in advance and spent once it passes; adverse findings keep the normal ceiling.`
**Justification:** the alternative is leaving it in prose, which is what produced the problem: a number that exists
only across five entries is not carried, and §9's concision mandate forbids re-reading the ledger end-to-end to
rebuild it. This costs one token per defect entry and one handoff line. It also gives the engine's declared limit #2
its first number: **be harder on your own findings than on theirs** has never been measurable.
**Risk:** (a) the tally is read as "my probes are wrong in this direction N times out of ten" — mitigated by making
the detector-conditioned ceiling part of the definition, not an optional note; (b) the asymmetry rule becomes a way
to park a favourable finding forever — mitigated by the termination clause (one named check, declared in advance,
spent once passed); (c) direction classified to taste — mitigated by the mechanical test (name the affected finding
and its polarity, else NEU) and the NEU default. No frontmatter is touched.
**Status:** PROPOSED

## Proposal #9, a claim may not be assigned a level outside the frozen set, 2026-11-20
**Trigger:** pass 64, adjudicating `C-92` (`MC-43`).
**Symptom:** ant 6's frozen definitions fix **six** levels — compound, class, mechanism, indication, assay, experimental demonstration — and `C-92`'s row in the same frozen table reads **"mechanism / target"**. There is no `target` level. So when antecedents were found, the frozen level-mismatch rule (*"a level mismatch is recorded as NOT AN ANTICIPATION, never as a partial one"*) **could not be applied to C-92 at all**, and the audit could not adjudicate its own claim. Separately, the registry's `mechanism` definition (*"enhancement of RPE phagocytosis via ROCK inhibition; CRY stabilisation"*) and the implemented `LEVELS["mechanism"]` vocabulary (which includes `abca1`, `lipid efflux`) **diverge** — engine rule 7 makes the registry govern, which does not rescue C-92, it confirms its level is unfrozen.
**Proposed change:** TARGET SECTION — the universe table in each ant's "Frozen definitions". OLD: a claim's level may be written as free text (e.g. `mechanism / target`). NEW: **a claim's level must be one of that ant's frozen levels, or a conjunction of them; any other string is a pre-registration defect that must be resolved BEFORE the ant runs, never after evidence arrives.** Add a mechanical check: every claim's level string parses against the frozen set.
**Justification:** the defect is invisible until antecedents arrive, and by then any amendment is contaminated for that claim by construction — which is why `C-92` is reported under both readings permanently instead of being graded.
**Risk:** a legitimately novel level gets forced into an ill-fitting frozen one. Mitigation: the frozen set may be extended **before** the ant runs, never during.
**Status:** PROPOSED

## Proposal #10, an outcome code must have a definition, not only a gloss, 2026-11-20
**Trigger:** pass 64 (`MC-43`); found while checking what `C-92`'s `N-d` means.
**Symptom:** the codes `N-a`…`N-d` carry ant 6's half-B outcomes and **appear nowhere in the frozen definitions**. They exist only as **inline glosses** in the close's §1 table — C-92's being *"ABCA1 was already an AMD-associated gene; none of the four antecedents proposes modulating it."* So `MC-42` could only contradict **the second half of a sentence**, and "C-92's N-d falls" has no content independent of that sentence. **A code with no definition cannot be refuted, and it cannot be relied on either.**
**Proposed change:** TARGET SECTION §8 / each ant's frozen definitions. NEW: **every outcome code used in a close must be defined in the frozen definitions before the close is written, with its truth-condition stated independently of any particular claim. A code introduced only in an outcome table is a pre-registration defect.**
**Justification:** codes acquire authority from looking defined. This one carried a close's result for nine passes without a definition anywhere.
**Risk:** low; it is a documentation requirement.
**Status:** PROPOSED

## Proposal #11, a required control on the step that returns the answer, 2026-11-20
**Trigger:** passes 73–79 of the Robin audit; named as one class by Audit #20 and filed one pass later, deliberately not on the pass that named it.
**Symptom:** **six defects in this campaign are ONE class — a reader or probe whose control does not test the step that returns the answer.** `134_` hard-coded the null it reported. `139_`'s four controls tested the candidate finder and never the classifier that emitted the zero. `141_` matched one bullet form and silently skipped 13 executed re-grades. The `B1` probe was case-sensitive and reported a present block as absent. `143_` inherited `141_`'s regex verbatim and both of its blindnesses. 🔴 **And the sixth is in `147_`, the script written against this very class: its `LEGACY` pattern had no positive control, so it reported `A3-F7` as carrying no grade when `A3-F7` carries `**SUSPECT→PLAUSIBLE pass 20, branch B**[` — the pattern was defeated by `, branch B` before the closing stars.** In every instance the probe's controls exercised some step, just never the one whose output was reported.
🔴 **What keeps this falsifiable rather than a slogan: the kill was WITHHELD on `140_` and `144_`, because each carries a control that CAN fail and that reports nothing when it does. A class that cannot spare an instance is not a class.**
**Proposed change:** TARGET SECTION §5. OLD (verbatim) →
`3. **Obvious-artefact guards.** Ask "what is the dumbest way this could be an artefact?" and test it:`
NEW (verbatim) →
`3. **Control the step that returns the answer.** Name the component whose output IS the reported number (the classifier, not the finder; the matcher, not the loader). Pass a known-positive and a known-negative THROUGH that component and show it returns each correctly. A probe whose control exercises any other step has not been controlled, and a probe that cannot fail its own control may not report. Prefer a positive control the record already contains over one you write now.`
`4. **Obvious-artefact guards.** Ask "what is the dumbest way this could be an artefact?" and test it:`
and renumber the following steps 4→5 and 5→6.
**Justification:** the six instances cost a retraction, two false absences and a wrongly declined correction. The guards in the present §5 catch artefacts in the *data*; nothing in it catches a probe that never ran over the thing it reports. The cost is one control per probe; the alternative has been six repeats.
**Risk:** low on YAML (prose only). The real risk is ritual compliance — a control written to pass. Mitigated by the clause requiring a control that CAN fail.
**Status:** PROPOSED

## Proposal #12, a syntax separating a grade ASSERTION from a grade MENTION, 2026-11-20
**Trigger:** pass 79's per-id diff of two grade readers over `FINDINGS.md`.
**Symptom:** **the ledger has no syntax distinguishing a grade ASSERTION from a grade MENTION, and six defects follow from it:** the pass-58 bare pass-number capture · the pass-61 `known35` reference fusion · the `27 of 92` → `7 of 9` false positive · the pass-76 limb retraction that made a whole finding read REFUTED · `MC-69` graded RETIRED because its prose quotes a tally containing *"3 RETIRED"* · `MC-68` dated to pass 58 because `pass\s*(\d+)` matched inside the cited filename `out_133_reconcile_pass58.json`.
🔴 **The evidence that makes it unanswerable: the reader written to FIX this class commits it. `147_` reads `A3-F31` as CONFIRMED because that entry quotes the legacy form `**PLAUSIBLE→CONFIRMED pass 19**[` as an EXAMPLE of the convention — the entry it misreads is the entry that documents the convention.**
⚠️ **This is a SECOND class and must not be merged with #11: six instances here, five there. Collapsing them would make the headline count bigger and the diagnosis worse — #11 is about controls, #12 is about the ledger's grammar.**
**Proposed change:** TARGET SECTION §8. OLD (verbatim) →
`Group by ant. One bullet per finding. Every bullet: the claim, the exact regenerating script + input, the confidence + the method that set it, the pass number. Terse.`
NEW (verbatim) →
`Group by ant. One bullet per finding. Every bullet: the claim, the exact regenerating script + input, the confidence + the method that set it, the pass number. Terse.`
`**One assertion syntax, and nothing else counts.** A grade is ASSERTED only as `+"`GRADE[method] pass N`"+` on a finding's own citation line. Every other appearance of a grade word — in prose, in a quotation, in a tally, in an example of the convention, inside inline code or a filename — is a MENTION and binds nothing. A finding's grade in force is the last ASSERTION under its id; where two assertions share a pass number, the later in file order governs and the entry must say so explicitly. 🔴 A reader of this ledger must therefore never default a missing grade to a value: a probe that defaults an unknown cannot discover a missing one, and it must report the ids it finds no assertion for.`
**Justification:** every one of the six was a silent wrong value, not an error, and three survived more than twenty passes. A single syntax makes the reader a two-line rule and makes a missing grade visible. The alternative is what happened: three independent readers, each wrong differently.
**Risk:** low on YAML. It obliges re-reading existing entries whose grade sits in a bullet heading or the legacy prefix form; those should be left legible and re-asserted on their own citation line rather than rewritten, per engine rules 9 and 10.
**Status:** PROPOSED

## Proposal #13, reconcile the question ledger against the ant registry on every close, 2026-11-21
**Trigger:** ant 9, passes 99–102. Both of its questions — `Q3` and `Q12` — had sat in `OPEN_QUESTIONS.md` reading *"OPEN — routed to ant 2"* and *"OPEN — routed to **ant 3**"* for **86 passes** after both those ants closed. The director had to order a new ant to recover evidence that was on disk the whole time.
**Symptom:** 🔴 **nothing in the loop reconciles `OPEN_QUESTIONS.md` against `ANT_REGISTRY.md`, so a question routed to an ant becomes INVISIBLE the moment that ant closes.** Nothing else reads it: `MEMORY.md` is an index, `LOOP_LOG.md` records deltas, and `FINDINGS.md` holds findings rather than questions. **Two questions were orphaned this way, and the same pass found `Q24` still reading "NOT applied" although pass 41 had answered it — so the failure is systematic rather than a single oversight.** ⚠️ **And the cost is not a tidiness cost: the evidence for `A9-F6`, the clearest answer this front produced, sat unread for 86 passes because the row pointing at it named a closed ant.**
**Proposed change:** TARGET SECTION §3, Mode C. OLD (verbatim) →
`1. Re-read `+"`FINDINGS.md`"+` + `+"`ANT_REGISTRY.md`"+`.`
NEW (verbatim) →
`1. Re-read `+"`FINDINGS.md`"+` + `+"`ANT_REGISTRY.md`"+` + `+"`OPEN_QUESTIONS.md`"+`.`
`2. **Reconcile the question ledger against the registry.** Every `+"`OPEN_QUESTIONS.md`"+` row that routes a question to an ant must name an ant that is still open. When an ant closes, each row routed to it is closed with its answer, re-routed to a named successor, or restated as future work — never left reading "routed to <ant>" after that ant has closed. A question orphaned by a close is invisible to every later pass, because nothing else reads it.`
and renumber the following Mode C steps 2→3 and 3→4.
**Justification:** the reconciliation is two file reads and it closes a failure that cost this campaign 86 passes on two questions and left a third stale. It belongs in RECONCILE rather than at the close itself, because a close is written by the pass that closes the ant and that pass is the one least likely to look outside its own ant. **Cheaper alternatives were considered and rejected: a note in the close template relies on the closing pass remembering, and a `MEMORY.md` pointer does not survive because that file is an index.**
**Risk:** low on YAML (prose only). The real risk is a RECONCILE pass mechanically closing a question the ant did not actually answer — so the clause requires closing it *with its answer*, re-routing it, or restating it as future work, and offers no fourth option.
**Status:** PROPOSED
