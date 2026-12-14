---
name: enumeration-cannot-precede-the-instrument
description: A frozen enumerated list of a record's decision keys cannot work, because writing the instrument creates keys; four passes failed this way before the cause was measured
metadata:
  type: feedback
---

Do not try to close a control hole by enumerating harder. A list of decision
keys frozen in a register is always behind the instrument, because **writing
the instrument creates keys.**

**Why:** passes 113, 114, 115 and 116 all failed the same rule — a literal or
an undeclared key landing on a decision leaf — and the first three answered by
enumerating better: `MC-140` added a list, `MC-148` hit the same key again,
`MC-152` showed the list hides what it omits, `MC-155` widened it, `MC-158`
withdrew a test. Pass 116 added a declared prose key for the diagnosed cause,
and **the prose key worked: zero leaks.** The failure recurred anyway through
**six keys that did not exist when the list was frozen**, one of them the leaf
that refuted a published finding of ours (`MC-169`). So the diagnosis that
bought the fix was incomplete, and four passes were spent on the wrong hole.

**How to apply:**
- A key-set-independent scan is worth more than any enumeration, and it is the
  only one that can see a key invented after the freeze. Run it, read it, and
  treat a disagreement with the enumerated scan as a finding, not a tie.
- Prefer a rule that needs no list: every record key derived from the frozen
  mapping, or declared at the point of emission.
- Before spending a pass on a granted fix, **measure whether the hole it names
  is the live one.** A grant aimed at the wrong hole is not a bad grant, but
  it buys nothing, and the measurement is cheap (here: one leaf, zero leaks).
- Related: [[fixture-independence]], and the record self-reference class — a
  record that measures KEY NAMES cannot be audited by a guard keyed on key
  names (`MC-168`).
