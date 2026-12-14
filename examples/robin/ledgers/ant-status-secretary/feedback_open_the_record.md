---
name: feedback-open-the-record
description: Never quote a finding's headline measurement as status evidence without opening the committed output it rests on; a pre-close refresh was caught doing this
metadata:
  type: feedback
---

When a finding states a measurement (e.g. a hitCount moving 47 to 92), open the committed `out_*` record and compare the inputs before repeating it in ANT_status.md.

**Why:** 2026-11-20 pre-close refresh: I quoted MC-46's "index drift" from FINDINGS prose; Audit #17 then killed it (the arm's query had lost a conjunct) and I had to append a correction. Also my first inventory-vs-record probe reported 9 false disagreements (label prefix mismatch); a probe's zero or nonzero is its own property until a control is run.

**How to apply:** before marking or relaying a number, read the record or script that produced it; run the probe against a known-agreeing case; mark relayed-but-unopened numbers as "taken from the finding".
