---
name: feedback-header-commit-tags
description: Do not trust "Committed <hash>" tags in LOOP_LOG pass headers; find the first-appearance commit with git
metadata:
  type: feedback
---

For anti-HARKing order, derive "register before script" from the first commit that contains the register heading (loop over `git log --reverse -- <file>` and `git show <c>:<file> | grep`), never from the "Committed `<hash>`" tag in the log header.

**Why:** at the 2026-11-20 refresh, 6 of 7 checked headers (passes 50A, 51, 52, 54A, 55, 56A) named an earlier commit than the one where the section first appears; pass 55's register and ant 6's close landed together in one commit.
**How to apply:** every phase-1 and close-freeze mark; also check whether a commit message names the register it carries (4a22dc1 carried 56A unnamed).
