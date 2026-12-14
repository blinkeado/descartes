---
name: feedback-reading-a-ledger-with-history
description: How to read a grade or state out of a ledger that records its own history in file order, and why a reader keyed to one bullet form produces silent false grades
metadata:
  type: feedback
---

**Never read a grade, state or status from the first assertion you find in a ledger that records its own history, and never key the reader to a single bullet form. Read the LAST assertion for that id, and prove the reader can see every form the ledger actually uses before trusting any count.**

**Why:** in this campaign (pass 77) a grade reader matched findings as `- **ID.**` — an id followed immediately by a period — while executed re-grades are their own bullets, `- **ID — SUSPECT→CONFIRMED pass 31, branch D1-a.**`, with a dash. The reader matched **no re-grade bullet at all, silently**, and reported every finding's original grade as current: 13 executed promotions dropped, five findings wrongly downgraded, and a decline of a correct external correction. The same pass also read a line saying three findings *"cannot be promoted"* that was overturned 68–74 lines later in the same file. Two adjacent failures, one cause: **a record that keeps its history in file order hands a careless reader the dead state first.**

**How to apply:** before any count over a ledger, run a control that takes a known entry of each form present and shows the pattern catches it — and make the probe report nothing if that control fails. When a probe reports an absence or an unexpectedly low count, suspect the probe's *shape* (bullet form, case, whitespace, reference-number fusion) before the data: in this campaign every one of those four has produced a false zero at least once. And a repair that fixes the error it was built for can still be wrong elsewhere — this one still reached 203 of 235 ids, so the record's own tally governed, not the repaired reader's. See [[feedback-doubt-supplied-from-outside]].
