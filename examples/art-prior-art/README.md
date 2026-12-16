# Case study 2 — Had the SA1 and UFV_DC4 reverse transcriptases been classified together before?

Yoon and colleagues reported that an AI-assisted search identified an array of tandem repeats next to a phage reverse transcriptase (RT) gene. They proposed a family of array-associated RTs (ART) and characterized RNA from the repeat array in phage SA1. We asked which of the RTs had been grouped together in earlier records and whether we could reproduce the reported RNA measurements. [Yoon et al., *bioRxiv* (2026)](https://doi.org/10.64898/2026.10.05.755809)

Our manuscript and supplementary material describe the comparisons, the reanalysis and their limits. [Zenodo · 10.5281/zenodo.25267110](https://doi.org/10.5281/zenodo.25267110)

## What we found

**An earlier grouping of the two RTs.** Of the seven RTs we examined, those from SA1 and UFV_DC4 matched two entries in the sequence listing of a [patent application published in 2023](https://patents.google.com/patent/US20230235365A1/en). Both matches were exact over the full protein length. The application grouped these entries, SEQ ID NOs 4911 and 4912, in a single phylogenetic clade called *Jumbophage*.

This grouping may provide a classification precedent for the two proteins. How far the *Jumbophage* clade overlaps with the family proposed by Yoon and colleagues remains open. Their characterization of the repeat array and its RNAs in SA1 may represent a distinct contribution.

**RNA from the SA1 repeat array.** We reanalyzed the public RNA sequencing data from [Zhang et al. (2022)](https://doi.org/10.3390/microorganisms10081590). At 15 minutes, the array accounted for up to 8% of the fragments assigned to the phage, consistent with the maximum reported by Yoon and colleagues. We also recovered RNA2 and RNA3, the two regions they identified from RNA coverage.

**What did the percentage tell us?** At 55 minutes, the mean number of fragments assigned to the array was 2,454 times its pre-infection value. Yet the array’s mean share of phage-assigned fragments was smaller, 1.48% compared with 3.03% before infection. In each of the three cultures, the total number of phage-assigned fragments had increased by a larger factor than the array count.

## How we used Descartes

We used [Descartes](../../PROTOCOL.md) at the start of the investigation and again to review our own manuscript. Claude Opus 5 coordinated the agents under human direction. Three questions illustrate how we applied the method.

- **Ant 1 · What could we learn from a search by keywords?** Our initial search found descriptions of similar arrangements in other systems. We could not tell from the wording alone whether those reports concerned the RTs we were studying.
- **Ant 3 · Did the earlier records include the same proteins?** We compared the amino acid sequences with the patent listing and checked the genome identifiers in the original records. We then examined how the application grouped the matching entries.
- **Our own manuscript · What did the number 95 represent?** In revisiting our draft, we checked what the authors had counted in their phylogeny. They had selected one representative per RT cluster. We revised our description of a “95-member family” to specify that the tree represented 95 RT clusters.

GPT-6.1 Sol contributed independent implementations, additional analyses and coordination.
