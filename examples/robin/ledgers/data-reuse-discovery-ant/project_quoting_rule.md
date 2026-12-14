---
name: quoting-measured-values-rule
description: Standing Robin-campaign rule on when a measured value from the article's materials may appear in a tracked ledger, and what counts as prohibited bulk reproduction instead.
metadata:
  type: project
---

Measured values from the article's materials **may** appear in a ledger or a finding when they are **few**,
**necessary to the claim being made**, and **cited with their source and hash**. What may not enter the
repository is **bulk or machine-readable reproduction of rows** — a dump, a sheet, an arm of a table, anything
a reader could use as a substitute for the publisher's file.

**Why:** ruled by the coordinator on 2026-11-20, closing Q7. The two cases differ in kind, not in degree: the
two integers quoted in F7 support a specific finding and cannot substitute for the table, whereas
`out_02_ant1.json` and `out_03_adversarial.json` carried machine-readable per-well arms of `Supp Table 4` and
were moved outside the repository. A ratio substitution to avoid quoting two integers was explicitly declined:
changing a receipt's hash buys no licence safety and makes the record harder to follow.

**How to apply:** quote the value, name the source and its hash, move on — do not raise the question again for
individual values. Do apply the second half of the rule to any new output file: if a script's output contains
rows a reader could use in place of the publisher's file, it goes to
`[LOCAL_PATH:robin-corpus]/audit_receipts/` and is cited from the ledger by marker + sha256. Structure-only
records (headers, type censuses, derived statistics) stay in the repository. See
[[robin-corpus-marker]].
