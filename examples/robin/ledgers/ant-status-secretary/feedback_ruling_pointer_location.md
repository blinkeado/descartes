---
name: feedback-ruling-pointer-location
description: When a coordinator ruling is corrected by a later message, check the correction pointer sits in ANT_ORDER.md next to the ruling, not only in COMMISSION_from_director.md or a commit message
metadata:
  type: feedback
---

Rule: for every ruling B-n that a later director message corrects, grep `ANT_ORDER.md` for the correction itself, and also grep the other tracked files that quote the original claim (`FINDINGS.md`, `CORPUS_AND_ACCESS.md`).

**Why:** at the pass-96 refresh, `B14`/`B15` in `ANT_ORDER.md` still carried the superseded claims while the Message 12 correction lived only in `COMMISSION_from_director.md`, a commit message and `LOOP_LOG.md`; and a log entry's "no finding text cites A5 for a fetch" was false (FINDINGS lines 1111, 1167). Engine rule 10 says a retraction is not in force until it is where the reusing role reads.

**How to apply:** when the director asks "what did I rule or relay that the record does not support", check (1) the ruling file for a pointer, (2) every file that quotes the original wording, (3) any "confined to X" claim by grepping the other files.
