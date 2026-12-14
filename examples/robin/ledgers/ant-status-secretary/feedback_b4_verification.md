---
name: feedback-b4-verification
description: How to verify ruling B4 (register committed alone before the work it constrains) on files, per pass
metadata:
  type: feedback
---

Verify B4 per pass by git, never by the log header tag or the announcement: (1) `git show --stat <register>` touches only LOOP_LOG (note any extra file); (2) `git log -1 --format=%P` parent, and name any non-result commit between it and the prior result; (3) diff the register commit's added lines against its parent and test that the block appears contiguous and byte-identical in the result commit's LOOP_LOG; (4) a pass with no result commit yet is "untestable", not "holds".

**Why:** the director asked for B4 to be checked on files after the secretary found ant 6's register first appears in the same commit as the close it constrains.

**How to apply:** every refresh, for every pass since 58; report a breach as the single most important finding. Mark untracked in-flight files as unmarked, not as evidence.
