# Case study 1 — Why do MPRA and eQTL effects disagree?

Deng and colleagues used a massively parallel reporter assay (MPRA) to measure how genetic variants affect regulatory activity in the developing human cortex. When they compared the reporter measurements with effects estimated from expression quantitative trait loci (eQTLs), about 55% pointed in the same direction, and the paper left the disagreement unexplained. We asked whether existing data could explain the cases where the two measurements disagreed. [Deng et al., *Science* (2024)](https://doi.org/10.1126/science.adh0559)

**Built with Claude: Life Sciences** (Research track, dataset #2, lentiMPRA in fetal cortex). Source data from the Pollard & Ahituv labs at Gladstone. All data used is public, and every number below re-derives from a committed script.

The full record of this case, including every self-correction as it was written at the time, is in [`CASE_RECORD.md`](CASE_RECORD.md).

## What we found

**The agreement reproduces.** In our recalculation, 55.9% of effects pointed in the same direction and the correlation was 0.17, close to the weak agreement reported in the paper.

**An overlap that looked like an answer, and was not.** We first found that 40 of 79 discordant variants overlapped QTL annotations for isoforms or transcripts. To see whether that was unusual, we compared it with the background in the same library: 50.6% among discordant variants, 64.6% in a matched group of other active entries, and 65.0% across the library. The discordant group overlapped *below* its own library's background, so we withdrew our initial interpretation that the overlap explained part of the discordance. [Archived counts](figures/audit_ortho_null.json)

**Why that happened, and why it matters beyond this study.** The library had been selected from brain QTLs, so every differentially active variant in it is an eQTL by construction. Any question of the form "do the discordant variants overlap QTL annotations?" has its answer fixed before the analysis runs. This is collider bias, and selecting reporter libraries from eQTLs is common practice; we did not find the caveat stated in the indexed literature. That caveat, not a mechanism, is what this case produced. [Munafò et al. (2018)](https://doi.org/10.1093/ije/dyx206)

**No mechanism was found.** Four hypotheses closed negative: splicing, transcript level, chromatin — ruled out by three independent methods — and genomic context.

## How we used Descartes

We used Descartes with Claude to test possible explanations and review the evidence for each. Four questions were taken end to end; three of them show how the analysis developed. [Descartes protocol](../../PROTOCOL.md)

- **Ant 1a · Does an orthogonal regulatory layer explain part of the discordance?** The hypothesis was frozen before the data was opened. It looked supported until a later pass compared the overlap with a background drawn from the same library, which is what changed the interpretation.
- **Ant 2 · Could chromatin accessibility in the developing cortex explain it?** We checked fetal cortex data and found no significant matches among the 79 discordant variants. The expected count was below one, which limits what that result can carry.
- **Ant 3 · Could genomic context distinguish concordant from discordant variants?** The first version of the score was built from variables that included the same selection artefact. Recomputed without them, its correlation was 0.05, below the prespecified threshold of 0.25.
