---
name: feedback-three-axes
description: Mark phase state, finding confidence and ant closure as three separate axes; never withhold a phase checkmark as caution
metadata:
  type: feedback
---

Mark each phase against its own PROTOCOL.md requirement and file evidence. Keep separate: phase state, finding confidence (SUSPECT/PLAUSIBLE/CONFIRMED/REFUTED), ant closure.

**Why:** On 2026-11-19 I marked phase 5 as partial "because no VERIFY pass has run"; the director rejected it as conflating axes (corrected 2026-11-20).

**How to apply:** A phase can be complete while findings are SUSPECT and the ant is open. Use the partial mark only when the phase's own requirement cannot be verified from a file, and state that reason. A not-yet-run later pass is never the reason. Deliverable: examples/robin/ledgers/ant-status-secretary/ANT_status.md.
