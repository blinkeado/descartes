---
name: robin-corpus-marker
description: How to reference the Robin article corpus inside tracked files, and the fact that the corpus holds no copy of the article itself (only a derived text extraction).
metadata:
  type: reference
---

The Robin audit corpus lives **outside** this repository. In any tracked file (ledger, script, finding) it is
referenced as the marker `[LOCAL_PATH:robin-corpus]` plus the filename plus the sha256 prefix — never an
absolute path, never a username. Scripts take the input path as `argv[1]` or an env var so no local path is
ever written into a tracked file.

Files and sha256[:16]: `SuppTables3-10.xlsx` `0939f9c24bcf4cbf` (Supp Tables 3–10; Supp Table 4 = round-2 flow
cytometry) · `SI_Tables1-2_Figs1-20.pdf` `8b8f0a24042c572e` (Supp Figs 1–20; Fig. 15 = human round-2 analysis)
· `Peer_Review_File.pdf` `35d8b4d3269f9c6a` · `Reporting_Summary.pdf` `254c85f5e88b31c2` ·
`PRJNA1464762_runinfo.csv` `5b6173fe63bec8f3` · `article_fulltext_extracted.txt` `47c3625559e6b627`.

**Why:** `docs/SHARING.md` and the director's standing privacy rule forbid personal filesystem paths in git;
the article is CC BY-NC-ND 4.0, so its materials are referenced by DOI, table name and hash and are never
copied into the repository.

**How to apply:** the corpus **does** hold the article proper, added 2026-11-20:
`article_proper/article.pdf` `45266b91379b70d7` (23 pages; it also carries the Reporting Summary and Extended
Data Figs 1-6) and `article_proper/article.html` `383e412420053f98`. Check documentary claims against those,
never against `article_fulltext_extracted.txt`, which remains a derived convenience extraction explicitly
declared "not a source". (This file previously stated the corpus held no copy of the article. That was true
when written and is corrected here rather than deleted.) Also: `pdftotext` over the supplementary PDF sees captions but **not** values drawn inside
raster figure panels, so an empty grep there is a property of the probe, never an absence in the world.
