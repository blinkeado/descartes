---
name: guard-caught-the-opposite-defect
description: A control built to catch bias in one direction found a defect in the other; build guards to be informative rather than directional, and wire a frozen abort in code or it is decoration.
metadata:
  type: feedback
---

Build a control to be **informative about the instrument**, not to catch the one direction of bias you fear.
And an abort frozen in a register is decoration until a line of code enforces it.

**Why:** pass 120 built an asymmetry guard for exactly one risk — that the repaired discriminator could only
shrink the confirmed set, i.e. could only protect our own published absence. The guard fired, but on the
opposite defect: the repaired conjunct 2 was satisfied by the candidate's own filename (`expert` inside
`expert_pairwise_ranking.csv`), which manufactures false *confirmations*, i.e. a false refutation of our own
finding. A directional guard would have missed it; a mutation ladder that forces each conjunct to flip and
name itself caught it, because it tests the predicate's behaviour rather than the outcome's direction.
In the same pass a precondition leaf read FALSE and the pass continued, because the abort for it was frozen
in two places in the register and written in none of the code — and that leaf was unsatisfiable anyway, since
it re-measured "next free script id" while the pass's own scripts had to exist before its chain could run.

**How to apply:** when a repair can only move results one way, do not only ask "would this have run in our
favour?" — build a ladder that mutates one property at a time and requires each mutation to flip the verdict
*naming the single conjunct responsible*. A mutation that does not flip means the leaf naming that conjunct
is uninformative, which is worth more than the verdict. Separately: for every abort condition a register
freezes, point at the line that raises; and before freezing a precondition, ask whether the pass's own
artefacts falsify it by the time it runs. See [[fixture-tests-imagined-seduction]] for why a fixture suite
can pass 5 of 5 and catch nothing, and [[control-failure-is-the-product]] for what to do when it fires.
