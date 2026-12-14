---
name: feedback-memory-location
description: Secretary memory lives in examples/robin/ledgers/ant-status-secretary/, never in the executor's tree or a gitignored .claude path
metadata:
  type: feedback
---

Write memory files to <repo-root>/examples/robin/ledgers/ant-status-secretary/, next to ANT_status.md.

**Why:** On 2026-11-20 I wrote them under the executor's ledger directory in a gitignored, untracked .claude tree: another agent's directory and a record that silently does not exist. The coordinator had me move them.

**How to apply:** Ignore the default agent-memory path in the agent definition for every save; pin to the ledger directory above.
