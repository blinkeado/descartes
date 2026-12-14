---
name: fixture-independence
description: A fixture's expectation may never be derived with the machinery under test, and the guard that checks for this must be a computed property of the source, not a leaf that can certify its own circularity
metadata:
  type: feedback
---

**A fixture's expected value may NEVER be produced by the machinery the fixture is
testing. Write the expectation as a hand-typed constant in a module that imports
nothing from the instrument, and make the independence a COMPUTED property of
that module's AST — zero imports of the instrument, zero call nodes — not a
sentence of intent in a register.**

**Why:** at pass 114 I froze the rule *"every fixture asserts only on a value
derived from its own planted body"* and then satisfied it with a circular
comparison: both sides were produced by the same closer machinery, both truncated
identically at the same internal citation, and `recovered == own_expectation` came
back TRUE. The defect was invisible to the comparison and was caught only by a
third condition that compared against an independently written constant. Worse,
the register's own guard leaf — `cross_fixture_expectation_borrowed` — returned
`false`, i.e. it **certified the circular comparison as compliant**. A rule
written to catch a defect can be blind to it by construction, and a guard can
pass on the very thing it exists to stop. (`MC-147`; the fix is `115A` §2.4, and
it held at pass 115: 8 of 8 fixtures passed with 0 imports and 0 call nodes
measured from the expectations module's own AST.)

**How to apply:** whenever a pass builds a fixture, ask which component produced
the expected value. If the answer names any part of the thing under test, the
fixture proves nothing, however green it reads. Three conditions together, all
cheap: (1) the expectation is a literal in a separate module that imports nothing
from the instrument; (2) a leaf parses that module and emits its import list and
its call-node count, both of which must be zero; (3) each expected count is also
derived by a second route that is not the instrument (`len()` over the hand-typed
list), and the agreement of the two routes is itself a leaf. And state plainly
that both routes are still *mine* — independence of the instrument is not
independence of me.

See also [[verbatim-controls]], [[control-failure-is-the-product]].
