# Doubt auditor — cross-audit state, MIRRORED into the tracked tree

⚠️ **This is a verbatim mirror, placed by the coordinator on 2026-11-21. The auditor's own copy lives at
the engine's default memory path, which `.gitignore` line 27 blocks — so its accumulated state across
twenty-one audits was invisible to git and would have been lost with the session.**

🔴 **This is a provisioning defect of mine.** `/CLAUDE.md` §8 says plainly that the engine's default
locations are untracked here, that an untracked ledger is a record that silently does not exist, and that
each agent must be pinned to its absolute ledger path. **I pinned `DOUBT_AUDIT.md` on every one of the
twenty-one dispatches and never pinned the memory path.** From here both are pinned.

⚠️ **And one correction to the status role's report, measured rather than repeated:** it recorded these
files as *"stale (they name Audits #15–#18 only)"*. **Measured on 2026-11-21 they name Audit #20 and
Audit #21.** Its read predates Audit #21's write, so the staleness was true at its read and is not true
now — **a timing artefact, not a defect, and it is corrected here rather than carried forward.**

**The content below is copied without alteration. The auditor's own file is not edited and remains
authoritative for it; this mirror exists so the state survives in git.**

```
---
name: robin-audit-state
description: Where the Robin doubt audits stand and which defect patterns recur (ledger path, last batch, recurring defects)
metadata:
  type: project
---

Ledger is at `examples/robin/ledgers/ant-doubt-auditor/DOUBT_AUDIT.md` (the default agent-memory path is gitignored). Audit #15 covered passes 55-58B against `b74389a`: 13 doubts, 2 KILL (p56B (iii) double-count, p58B MC-25 vocabulary probe). Audit #16 covered passes 59A-61B against `c0a9d69`: 11 doubts, 0 KILL (closest: A6-F19, A6-F9). Audit #18 covered passes 66-71 against `d948633`: 13 doubts, 2 KILL (components: p66B G0 'zero statements scope over novelty' = unused INDEPENDENT regex + order-blind scope regex whose control tested another pattern; MC-50 repo-wide 'no retrieval record exists' = name-level manifest probe, contradicts executor's own A3-F17 NAME-level rule and close s5's 58 MB unopened). Audit #17 covered passes 62A-65B against `a134794`: 9 doubts, 1 KILL (p65B overlap control on C93_construction: pass-50 query had a phagocytosis conjunct, pass-63 query dropped it, so MC-46 'index moved' is a changed query).

**Why:** a ledger in the ignored path silently does not exist.
**How to apply:** append to the tracked path; mark the pass range, not the commit; git read-only.

Recurring patterns (3+ times, for the human to weigh, not a proposal): a condition read as satisfied by a control the register did not ask for (56B, 58A restatement); a probe keyed to a shared vocabulary that cannot see the thing it reports absent (p43 J2, p58 MC-25); a count reported without its list ("~22").

Audit #16 patterns: a committed output that disagrees with the prose grade (out_148 A6-F19 control false; out_147 A6-F9 excess markers disposed only in prose); same two-stack evidence 'not independent' at CONFIRMED (MC-31) but 'one independent check' at PLAUSIBLE; commit messages do not describe content (2349ce9, 53c4b55), so attribute passes by file content.

Audit #17 patterns: a re-run arm reusing a name with a different query (overlap control then cannot fail); level-3/4 truncation asserts that compare an expression with itself; a claim-level count (the six) whose disposition is in prose and not in a committed output (same class as #16 A6-F9); a summary count ('three of four hedged') that disagrees with the register's own table (C-95 is refutable).

Audit #18 patterns: a probe constant or unused control reported as a result (134_ INDEPENDENT never used, field hard-coded None); an adequacy control that tests a different pattern than the one returning the zero (3rd time with p43 J2, p58 MC-25: record for the human); findings with no committed script (MC-50 lists, MC-51 DOI route, MC-52, MC-54 44-file numbers; 4th instance of 'disposition/number in prose, not in an output'); a self-accusation about the coordinator's count not supported ('his had both wrong'); ordinal inconsistency 'second time' in both B2 and B6 amendments.

Audit #19 covered passes 72-74B against `5ccbced`: 5 doubts, 1 KILL (p74B probe `139_`: no control exercises the D1 classifier that returns the zero; real forward-order hits exist in out_162 contradicting 'no real forward sentence'). Also surfaced: MC-57 re-grade to PLAUSIBLE contradicts MC-31/A7-F1/MC-45/MC-55 SUSPECT standard (favourable direction); s17.1 vs s18 contradiction on ROCK sentence; s0 item 2 still says 'wrong twice (s12.6)'; AMBIGUOUS class not in register 370a4fa. Audit #19 patterns: control tests the candidate finder not the classifier (4th instance of zero-from-untested-step); a grade moved up by re-interpretation with no new evidence; 'frozen in advance' claim not in the register commit.

Audit #20 (the campaign's last) covered passes 75-77 against `e850989`: 9 doubts, 3 KILL (p75 `141_` grade reader; p76 B1-block grep; p76 `143_` finding-count limb), all one class: a reader/probe whose control does not test the step returning the answer (`141_`/`143_` share the regex `^\s*-\s+\*\*ID\.\*\*`, blind to dash-headed bullets). Pattern now seen 5+ times (134_, 139_, 141_, B1 grep, 143_): record for the human. Other findings: committed `out_133` at `e850989` is 236 (29/64/131/6+3+1+2ND) but the deliverable s21.1 cites 235 (the `e4348b9` snapshot); s20.5 "MC-64 stays PLAUSIBLE" has no supersession row in s21; "doubt only by audit" overstated (own catches at p75, p76); census attribution not in any committed file; B13's "nine by one cause -> six" keeps an unsupported "one cause". Executor handoff text (RUNG/DRY PASSES) is not committed; DRY PASSES appears nowhere in LOOP_LOG.

Audit #21 covered passes 78-87 against `91374c8`: 15 doubts, 1 KILL (limb: `MC-86` "three independent routes", the Benjamini census counts copies of the same code across ~10 JSON snapshots, so it is not independent of the code route; two routes stand). Surfaced as observations, not kills: `MC-90`'s "deposited fold-changes are plate-normalised" is contradicted by the scales of `flow_results_2`/`_4` (raw-scale, DMSO 4247/45880) while `_0` has DMSO = 1; `MC-79` CONFIRMED on one abstract (binding, not phagocytosis; N1 frozen as engulfment); `MC-87`/`MC-88` "not in the repository" is name-level for 13 .ipynb + 45 .csv outside `data_analysis`; `out_133` at `91374c8` mis-captures `MC-90` as pass 85 and `MC-80` as pass 81. Passes 82A, 84-87 have NO committed script or output (latest is `149_`, pass 83): numbers there are ledger text plus retained fetches in the corpus dir. Coordinator's "three escalations dissolved" has only two located episodes (p85, p86). My Audit #20 "5th/6th/7th instance" ordinal is a slip (five named). Pattern for the human: finding-level inference sentences added at the end of a pass beyond what its register tested (p87 MC-90 extension, p85 "three routes").
```

### And its `MEMORY.md`, one line, verbatim

```
- [Robin audit state](project_audit_state.md) — ledger path, audit #20 result, recurring defect patterns
```
