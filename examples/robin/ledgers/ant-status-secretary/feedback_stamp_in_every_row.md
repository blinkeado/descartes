---
name: feedback-stamp-in-every-row
description: When a pass declares a stamp or not-discharged consequence "inside every row", count it per record AND per ledger file, and check the registry row
metadata:
  type: feedback
---

Check a declared per-row stamp (e.g. CONTAMINATED-ORDER) in the JSON record, in each FINDINGS entry, in the LOOP_LOG table rows and in the ANT_REGISTRY row separately; check a "not discharged" consequence in ANT_REGISTRY, OPEN_QUESTIONS, CONFLICTS and MEMORY too.

**Why:** at the 2026-12-12 refresh (pass 121) the stamp was 7 of 7 in out_304 but 6 of 7 in FINDINGS and 0 in the log table, and the registry row still said "all seven supported" with no E121-2 consequence (rule 10).
**How to apply:** per-file grep counts, then name which file lacks it; also check the registry row's script/record range against the files on disk.
