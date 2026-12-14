# Case study 3 — Revisiting Robin’s findings on ABCA1 and ripasudil

Robin is a multi-agent AI system developed by FutureHouse. In a study of dry age-related macular degeneration (AMD), Robin proposed enhancing phagocytosis in the retinal pigment epithelium (RPE). The researchers tested ripasudil and KL001 in cultured cells and described ABCA1 as a possible therapeutic target in their follow-up. We asked what earlier work had proposed for ABCA1 and ripasudil and whether we could recover Robin’s reported responses from the deposited measurements. [Ghareeb et al., *Nature* (2026)](https://doi.org/10.1038/s41586-026-10652-y)

The full audit, with its methods and limits, is deposited as a preprint: [Revisiting Robin’s findings on ABCA1 and ripasudil, *Zenodo* (2026)](https://doi.org/10.5281/zenodo.25141500).

## What we found

**Earlier therapeutic proposals.** Peters and colleagues had proposed enhancing ABCA1-mediated cholesterol efflux in the RPE for AMD. Robin cited their work in its supplementary proposal for T0901317. A 2022 RIKEN patent application listed ripasudil for use with RPE transplantation in conditions including atrophic AMD. The phagocytosis assay described in that application used Y-27632. [Peters et al. (2022)](https://doi.org/10.3390/ijms23063194) · [RIKEN patent application](https://patents.google.com/patent/WO2022009969A1/ja)

**Fluorescence responses.** We recalculated the ripasudil response from the ARPE-19 well measurements. Averaging the well-level ratios gave 1.8906, which rounds to the 1.89 attributed to Finch. Our calculations from the well summaries did not recover the separate value of 1.75 reported for the human analysis. The deposited normalized values use division by plate background. Some supplementary figure descriptions refer to subtraction.

**ABCA1 expression.** In an independent reanalysis of 18 ARPE-19 RNA-seq libraries, we estimated how the ABCA1 response to Y-27632 differed with particle exposure. The treatment-to-control expression ratio was 3.22 with particles and 1.03 without particles.

## How we used Descartes

We used Descartes, coordinated by Claude Opus 5 under human direction, to examine selected claims against their sources. For each question, we defined what would count as evidence and checked whether the available material could answer it. Three of those questions show how this worked. [Descartes protocol](../../PROTOCOL.md)

- **Ant 6 · What was claimed to be new?** We examined novelty at the level of the compound, drug class, mechanism, indication, assay and experimental demonstration. We used those distinctions to compare the claims with the earlier work discussed in the article.
- **Ant 8 · Did Robin find what its stated task required it to find?** We examined what the published record could tell us about the literature search. The record showed where earlier studies were cited, while Robin’s retrieval and use of those sources remained unresolved.
- **Ant 10 · Could the judge and expert ratings be stored on separate sheets?** We tested a third possible layout in which the sheet identifies the rater and a shared identifier joins the entries. Whether the data were stored that way remained open.

Codex contributed to source verification and the independent computational reanalysis.
