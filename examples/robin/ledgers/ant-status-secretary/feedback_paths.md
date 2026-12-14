---
name: feedback-repo-relative-paths
description: Write only repo-relative paths or LOCAL_PATH markers in tracked memory and status files; absolute paths get redacted at pre-commit
metadata:
  type: feedback
---

Use repo-relative paths (e.g. examples/robin/ledgers/ant-status-secretary/) or [LOCAL_PATH:robin-corpus] markers in every file under the ledger directory.

**Why:** On 2026-11-20 the coordinator had to redact an absolute path out of one of my memory files in a pre-commit review; the repo must hold no personal filesystem paths.

**How to apply:** Applies to ANT_status.md and all memory files. Tool calls may use absolute paths, the written content must not.
