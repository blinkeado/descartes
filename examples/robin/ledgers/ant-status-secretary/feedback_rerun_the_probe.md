---
name: feedback-rerun-the-probe
description: re-run a finding's own regex on its committed sentences, and diff the filter against the raw hit count, before marking a counted figure OK
metadata:
  type: feedback
---

For any count a finding derives from a text probe, apply the script's own regex to the sentences stored in the committed `out_*` record, and compare what the script's filter kept against what it matched.

**Why:** at the pass-101 refresh the `A9-F3` "2 RNA-seq / 2 flow" counts were substring hits (`unfolds`, `AI-generated`), the "69 rule-vocabulary sentences" included 24 stylesheet fragments, and the 62 sentences the filter dropped held the one article sentence that contradicted the finding's "ONLY at gene level" wording. A ✅ on "the record carries the number" would have passed all three.

**How to apply:** (1) re-run the regex on the stored sentences and list which ones match; (2) for any "enumerated not filtered" claim, check the code for a keep-filter and enumerate what it dropped from the source text outside the repo (corpus path is a LOCAL_PATH marker, never written); (3) quote-in-full claims: open the source and check where the probe cut the sentence; (4) label my own re-measurements "measured by me, not a committed record".
