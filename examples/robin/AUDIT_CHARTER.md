# Robin audit — charter

**Object of the audit:** the published article *A multi-agent system for automating scientific discovery*,
Nature **655**, 497–505 (2026), DOI `10.1038/s41586-026-10652-y`, together with its supplements,
deposited data, code and any official corrections.

**Engine:** Descartes (Cartesius). See [`ENGINE_VERSION.md`](ENGINE_VERSION.md) for the exact version in use.

**Commission:** frozen verbatim in [`COMMISSION_from_director.md`](COMMISSION_from_director.md). That file is
received material, not a document of this audit, and it is not paraphrased. The second message amends the first.

**Corpus and measured access:** [`CORPUS_AND_ACCESS.md`](CORPUS_AND_ACCESS.md).

---

## Scope

Reference version is the **published article**. Coverage is all of its results, their figures, tables and
supplementary results, plus the methods needed to evaluate them, and the abstract and discussion claims that
depend on those results. The preprint (arXiv 2505.13400) is consulted only where it is necessary to explain a
discrepancy in the current article; its version history is not itself an object of investigation.

Per the amendment, there is **no obligation** to reconstruct the 7.5-fold → 1.89-fold change. The question is
whether the published 1.89 reproduces and is adequately supported.

Four kinds of verification are kept distinct and never substituted for one another:

| Kind | What it establishes |
|---|---|
| Documentary coverage | what the record says, and where |
| Computational reproduction | that the published number recomputes from the published inputs |
| Independent reanalysis | that a different method agrees |
| Experimental replication | not available to this audit |

Downloading a table or redrawing a figure verifies neither the measure's definition nor its interpretation.

## Fronts

1. **Experimental results** — Y-27632, ripasudil, KL001: correspondence of samples to conditions, controls,
   exclusions, gating, normalization, experimental unit, technical vs biological replication, donors, effect
   sizes, uncertainty, statistical tests, and the negative results and controls that condition the interpretation.
   Where materials permit, whether the measured signal distinguishes the proposed explanation from assay-level
   alternatives. A limitation in the controls can leave an interpretation unresolved without refuting the effect.
2. **RNA-seq and mechanistic interpretation** — samples, metadata, contrasts, processing, normalization,
   differential expression, enrichment. Reproduce the central results first, then contrast them with an
   independent method. For ABCA1 and the other mechanistic readings, keep associated expression, causal
   mediation, necessity and sufficiency separate, and state what level of evidence each conclusion permits.
3. **Novelty** — separated into compound, pharmacological class, mechanism, indication, assay and experimental
   demonstration. Prior art is sought against the **first public disclosure** date of each claim, with later
   literature kept apart. A related antecedent is compared against the exact claim: what it anticipates, and
   what it leaves open. Construction and refutation searches are both documented, with their limits.
4. **Contribution and autonomy** — the documented sequence of proposals, candidate selection, experimental
   decisions, data preparation, instructions, analysis, review and presentation. What is attributed to the
   system is kept apart from what records credit. Human interventions and their function are identified.
   **An absent record leaves a contribution unverified; it does not establish that a human or the AI performed it.**
5. **System evaluations** — ablations, reference and ranking evaluations, the Finch evaluation, comparisons with
   other agents, expert concordance. Task selection, denominators, repetitions, rubrics, data and tool access,
   comparability of conditions, uncertainty. Recomputing archived results is distinguished from re-running a
   stochastic system.
6. **Efficiency** — time and cost claims recalculated from their sources, with observed measurements separated
   from estimates, and the assumptions, included components and sensitivity examined.

Public statements are contrasted against the corresponding scientific result only afterwards, always identifying
speaker, date and version. A formulation that appeared only in a public communication is not attributed to the article.

## Close condition

The audit closes with a matrix covering **every** inventoried claim as one of: supported, supported at reduced
scope, refuted, or not resolvable with the available materials — each with its evidence, confidence and
limitations. The scientific state of a claim is recorded separately from the administrative state of the task.
No claim is left without an explicit state.

---

## Redaction and attribution — these are different things

The working file of this audit is redacted: local filesystem paths, the director's personal name and the name
of an unrelated private project do not enter the repository. `docs/SHARING.md` requires it, and the mapping to
the redacted values is kept outside the repository.

**Redacting the working file does not erase authorship.** If this audit ever produces a deliverable, the
scientific attributions and the authorship are preserved in full: who did the work, who directed it, who
contributed which finding, and who corrected what. A redacted working record and an attributed deliverable are
two separate artifacts with two separate rules, and the privacy rule governs only the first.

The same principle applies to the object under audit. This audit distinguishes what the Robin system is
credited with from what its records establish, and an absent record never becomes an attribution in either
direction — not to the system, and not to a person.

---

## Declared limits of this audit

These are limits, not resolved problems. They are recorded here from the first commit.

1. **Two roles in one session.** The commission asks the same session to perform the protocol's scientific
   preparation (the orchestrator function) and to coordinate the loop. Role separation exists precisely to
   prevent this, because a single instance shares its blind spot across both layers. The director authorized the
   arrangement; it is recorded as an unmitigated structural weakness, and the executor, secretary and doubt
   auditor remain separately invoked so that the data-facing layer stays independent of the reasoning layer.
2. **A multi-agent discovery system auditing a multi-agent discovery system.** The failure modes under
   investigation are of the same class as this audit's own: attributing to the system what a human did,
   converting inter-agent agreement into evidence, declaring absence from a narrow probe. Refutation attempts
   apply to this audit's findings at least as hard as to the article's.
3. **Inter-model agreement is not verification.** A bibliographic question does not become settled because two
   agents concur. A claim *about* a coincidence between two sources cannot be confirmed by those two sources.
4. **A zero is a property of the probe.** Before any absence is declared, it must be shown that the probe could
   have seen the thing.
5. **Lack of access is not scientific falsity.** Where materials are missing, the record states which test is
   blocked and which evaluation remains possible.
6. **The engine clause under test.** The engine version in use carries an uncommitted amendment to
   `COORDINATOR.md` whose efficacy has not been evaluated. If it fails in practice, that is a finding about the
   engine, not a defect to be concealed.

## 🔴 Close conditions added during the campaign — coordinator, 2026-11-20

Recorded here because the secretary marked, correctly, that a close condition asserted in `CLAIM_INVENTORY.md`
**is not a close condition of the audit**. A condition lives where the close is governed.

1. **Every claim row's text must be either a quotation that can be searched for, or marked explicitly as
   structural.** 27 of the 92 parseable rows in `CLAIM_INVENTORY.md` currently carry no quoted span, and one of
   them caused a measured defect: a probe control was built from a paraphrase and **tested the wrong string**.
   The rule that follows is **`CLAIM_INVENTORY.md` is a finding aid, never a source** — every probe, control and
   test is built from the article.
2. **The two ragged rows C-38 and C-138 must be made parseable or declared unparseable**, because a row a scan
   skips is a row no automated check covers.
3. **The matrix must name the standard that set each cell** (ruling B1 part 2), with the count under each.

### Ruling A3 — ant 6's pre-phase 0 second adversarial recon pass is NOT owed

Same ground as ruling A2 for ant 4: pre-phase 0 exists to test whether the material supports the question before
passes are spent on it. **Ant 6 half A's material is the article's own prior-art concessions and its own novelty
sentences, both in hand**, and the pass-33 enumeration measured them directly. **Half B's material is not
acquired and is not authorized**, so a recon pass over it is not blocked by judgement but by permission — and a
recon pass cannot be owed for material no one may fetch. **Where the material is in hand but unexamined, the
pass is owed**, as it was for ant 1.

### Ruling A4 — ant 4's phase 4 corroboration stands ⚠️ and no live-web SOTA step is owed

The secretary marked ant 4's phase 4 ⚠️ because independent routes ran but **no live-web SOTA step is on file
and no ruling said none was owed.** The second half was the gap and it is mine. **Ruled: no live-web step is
owed, and the ⚠️ is correct and stays.** Three reasons, and the third is the one that decides it: the
corroboration that mattered was **internal** — a second extraction stack, the preprint as a second document, a
cross-source completeness control — and all three ran; a live-web search would be **ant 6's half B question**
arriving in ant 4's clothing, which the quarantine between fronts forbids; and **the live web is outside the
frozen corpus**, so it is the same access question as `Q20`/`Q21` and belongs to the director, not to a phase
mark. **⚠️ is the honest mark: the phase is partial, and what would complete it needs his decision.**

## 🔴 Reporting taxonomy — required by the director, 2026-11-20 (Message 3 §4)

**Every finding and every summary must say which of these five it is.** They are not grades and they do not
replace confidence; they say what *kind* of statement the finding is, and the campaign has already conflated two
of them:

| Kind | What it asserts |
|---|---|
| **reproduction of a published result** | the published number recomputes from its stated inputs |
| **discrepancy between text and cited evidence** | the text says X, the evidence it cites says Y |
| **documentation limitation** | the record does not state something needed to evaluate the claim |
| 🔴 **change between versions** | a draft and the published article differ. **By itself this is NOT a defect of the published article** |
| **demonstrated scientific error** | the claim is wrong on the evidence, shown |

**Coverage must likewise be reported in four categories, not as one number:** **evaluated** · **not evaluated** ·
**blocked for want of materials** · **pending authorization**. And his sentence, which is the standard this audit
is held to: ***"El número de ants cerradas no sustituye la cobertura de la matriz."***

## 🔴 Matrix criteria — revision of earlier cells AUTHORIZED (Message 3 §2)

Ruling **B1 part 4 is decided by him, against my recommendation.** Revising earlier cells to apply the current
evidence criterion consistently **is authorized within the scope already commissioned**, recorded as **a new
dated revision that preserves the original state and the criterion under which it was assigned.**

🔴 **And the clause that matters more than the permission:** *"Cuando la evidencia no permita sostener un estado,
registra la limitación correspondiente; no lo mantengas únicamente porque ya estaba cerrado."* **A state is not
kept because its ant closed.** The 14 `⚠️ pre-rule` cells are therefore re-derived under the frozen rule, not
merely marked — and where the evidence does not support a state, **the limitation is recorded in its place.**
