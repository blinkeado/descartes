---
name: feedback-mark-against-commit
description: When another pass is running, mark ledger evidence from a named commit via git show, not from the working tree
metadata:
  type: feedback
---

Read every ledger citation with `git show <commit>:<path>` when a pass is mutating the tree, name the commit in ANT_status.md, and label anything seen only in the tree as "tree at time of reading".

**Why:** Coordinator instruction 2026-11-20 (pass 5): pass 6 was rewriting ledgers while I read; a commit is dated and immutable.

**How to apply:** Also use commit dates as ordering evidence (e.g. ant 2's registry in `cf65ec6` precedes any ant-2 artifact), and keep earlier ants' marks unchanged when a later ant does something right.
