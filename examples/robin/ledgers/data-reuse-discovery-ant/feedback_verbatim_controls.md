---
name: feedback-verbatim-controls
description: A frozen "re-find this quotation verbatim" control must fold typographic punctuation and sentence-initial case, or it fails on our own ledger's transcription rather than on the article — and the failure must be diagnosed by reading before it is published as an outcome.
metadata:
  type: feedback
---

A pre-registered control that re-finds a quotation in a source must compare under a declared fold —
whitespace, HTML entities, Unicode punctuation (U+2019 apostrophes, en/em dashes, non-breaking
spaces) and sentence-initial case — and must report WHICH fold was load-bearing for each string.
When such a control returns a miss, diagnose it by READING the source before publishing the miss as
an outcome, and record the character-level difference.

**Why:** pass 110's register froze three Methods strings as a void-the-register gate. One missed.
The article carries the sentence in both renditions; our own committed ledger (`A3-F26`) had
lowercased a sentence-initial `T` for mid-sentence embedding and written an ASCII apostrophe for
U+2019. Publishing the frozen O5 would have voided a sound pass on a two-character transcription
artefact of our own — the mirror of inflating a finding, and the error pass 106 named against
`MC-104`: accepting an inaccurate self-accusation is the same error as inflating a result.

**How to apply:** build the fold into the control at register time, not after a miss. If a miss
still occurs, the repair is TRANSPORT-only (encoding and case, never wording, never the universe),
it is gated on reproducing the original form's verdicts first, the original form is kept unedited,
and the evidence for the presence is the READ sentence in two renditions — never the re-run of the
loosened matcher. State the letter-of-the-register alternative in the finding so a reader can
overrule the judgement. See [[robin-corpus-marker]] and [[project-quoting-rule]].

**Third instance, pass 113 (`MC-144`), and it is the sharpest: the needle that quoted the
DIRECTOR's ruling was LINE-BOUNDED, and his sentence wraps across two lines of the committed
blockquote — so the mark written at four finding heads cut *"...no lo convierte"* and dropped
*"retroactivamente en un control aprobado"*, the three words that ARE the ruling.** A quotation
needle must run over a whole-document stream with the blockquote markers folded out, and the
completeness of the quotation must be a LEAF (does the extracted clause end in a terminator?)
checked BEFORE the mark is written, not after. Caught by reading the written mark in the
pre-handback audit; repaired at the emitter, with form 1 and its record kept unedited.
See [[control-failure-is-the-product]].

