---
name: feedback-no-committed-record
description: A pass whose commit adds no script and no out_ record leaves its numbers only in prose; mark them unverifiable, and check a cited out_ for the quoted datum
metadata:
  type: feedback
---

For every figure in a new finding, look for it in a tracked `scripts/out_*` record or script, not only in `FINDINGS.md`/`LOOP_LOG.md`/commit messages. Prose-only figures are marked "no committed record" (not ✅), and list them for the consolidated report.

**Why:** at the pass-87 refresh, passes 84-87 (MC-84 to MC-90) committed no script and no out_ file, so BH deviations, the 65.18% CV and the censuses had no regenerable record; and MC-83 cited `out_173` for a sentence that `out_173` does not contain.

**How to apply:** grep the cited out_ for the quoted string before marking a provenance line ✅; compare `out_133` (governing derived record) per id against `FINDINGS.md`, including the pass tag; check B4 by first-appearance commit (`git log -S`) and note that no ruling permits "declare and proceed". In zsh write `${c}:path`, since `$c:path` is a history modifier.
