# Attribution sanitation of the PUSHED history — scan, rewrite, and two audits

**Date: 2026-11-28. Performed by: the coordinator session. Ordered by the director, who decided both
scope questions himself.**

⚠️ **This file deliberately does NOT quote the removed session identifier.** A repair note that quotes the
datum it exists to remove re-imports it — the defect family catalogued as `MC-202` and `MC-205`. The
trailer is named by its field (`Claude-Session:`) and the identifier is not reproduced here or anywhere in
git. The mapping stays outside the repository.

## 1. What was found, and the probe that found it

**Probe form:** `git grep -I -niE`, case-insensitive, **no word boundaries**, over (a) the file contents of
all 11 pushed commits and (b) every pushed commit message in full. Patterns: `chatgpt`, `open[ -]?ai`,
`gpt-?[0-9o]`, `claude`, `anthropic`, `sonnet|opus|haiku`, `prepared (with|by)`, `generated (with|by)`,
`built with`, `made with`, `powered by`, `co-authored`, `claude.ai`, `ai-(generated|assisted|written)`,
`with the help of`, `llm`, `🤖`. ✅ **Reach demonstrated in both layers** — each probe returned hits
somewhere, so no zero reported here is probe blindness (engine rule 3).

| | What | Where it lived | Count | Disposition |
|---|---|---|---|---|
| **A1** | a line attributing preparation to a named external model, *"for maintainer review"* | **commit message** of `ae7ee98` | 1 commit | 🔴 **REMOVED** |
| **A2** | `**Built with Claude: Life Sciences**` | **file** `examples/mpra-eqtl-discordance/README.md:5` | 10 of 11 commits | ✅ **KEPT by his decision** — it states what that example case *is*, not who typed it |
| **B1** | `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>` | commit messages | 9 commits | ✅ **KEPT by his decision** — a standard trailer, the credit where credit belongs, and it describes no file |
| **B2** | `Claude-Session:` + a private session URL | commit messages | 6 commits | 🔴 **REMOVED.** Not a credit line: a private session identifier published in public history |
| **C** | mechanism references — `.claude/agents/`, `.claude/agent-memory/`, `.claude/commands/`, `model: sonnet` / `model: opus` frontmatter, `Claude Code /loop` as the external heartbeat | 10 files | 35 of 36 file hits | ✅ **KEPT by his decision** — configuration and tool names, not authorship |

❌ **Zero occurrences, in any pushed file, of** `chatgpt`, `openai`, `gpt-<n>`, `anthropic`,
`generated with`, `ai-generated`, `powered by`, `made with`, `with the help of` or `🤖`.

## 2. How the rewrite was done, and what it did NOT touch

| | |
|---|---|
| **Scope, his decision** | **only the pushed branch.** The 9 dirtiest commits are shared ancestors of five local branches, so a repo-wide rewrite would have rewritten the quarantined `case/art-prior-art` and forced four open worktrees to be reset — one of them holding **200 uncommitted paths**. ❌ Not done |
| **Method** | `git filter-branch --msg-filter` with a two-line `sed`, on a **new** ref `sanitized/main-20261128` cut from the pushed tip. ✅ **No branch with an open worktree was named, and `HEAD` stayed on `case/robin` throughout** |
| **Backup of the pre-rewrite chain** | `refs/sanitize-backup-20261128/` (local, kept) |
| **File contents** | ✅ **PROVEN UNCHANGED: all 11 trees are byte-identical** to the pre-rewrite chain, compared pairwise by tree hash. Only commit objects changed |
| **Identity lines** | ✅ author and committer unchanged on every commit |

## 3. The two audits, by deliberately different routes

| | Route | Result |
|---|---|---|
| **Audit 1** | `git log --format='%B'` over the rewritten chain, same probe battery | ✅ **9 hits, all of them the `Co-Authored-By` trailer kept on purpose.** A1 and B2 gone. Reach control on the same text = 14 |
| **Audit 2** | **a different layer:** raw `git cat-file commit` for all 11 objects — headers included, not `git log` formatting — probed for `chatgpt`, `gpt`, `sol`, `openai`, `session_`, `claude.ai`, `prepared with`, `generated with`, the literal identifier, `🤖`, his name, his domain, `/Users/`, `/Volumes/` | ✅ **0 for every dangerous pattern**, `Co-Authored-By` = 9 as intended, reach control (`^tree `) = 11 |
| **Audit 2b** | blob layer | ✅ `Built with Claude: Life Sciences` present exactly once, as decided; **0** files matching `chatgpt\|gpt-<n>\|session_\|claude.ai` |

🔴 **No second sanitation pass was needed, because nothing dangerous survived the first.** He asked for
sanitize → audit → re-sanitize if anything remained; the condition did not trigger, and that is reported
rather than a second pass invented to look thorough.

## 4. What this does NOT accomplish — stated plainly

| ⚠️ | |
|---|---|
| **A force-push does not erase the old commits from the host.** They stay reachable by their SHA until the host's own garbage collection runs. **The removed session identifier must be treated as already exposed**, not as undone by this operation |
| **The old commits remain in local branches** — `main` (unmoved), `gpt/main-review-20261119`, `case/robin`, `codex/robin-antecedentes`, and the two `art-prior-art` refs. None of them is pushed. **Any future push of any of them re-publishes A1 and B2 unless it is sanitized first** |
| **Three validation claims in `ae7ee98`'s message were left standing** (link count, install behaviour, and a privacy result stated as a bare zero with no probe declared — the `B28` defect). ⚠️ **They are inaccuracy risks, not dangers, so they fell outside the sanitation he authorized.** Listed here, not judged, and not verified by me |
