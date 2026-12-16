# Descartes (Cartesius)

**Descartes is a human-guided research workflow for re-examining scientific findings and exploring what else the available data might reveal.**

It draws inspiration from [Part IV of *Discourse on Method*](https://www.gutenberg.org/files/59/59-h/59-h.htm), in which René Descartes sought to set aside every belief he had reason to doubt. He wanted to see what remained and whether it was firm enough to build on.

We see this project as an exercise in both science and philosophy, in which we use doubt as a method of inquiry.

As we increasingly use AI in scientific research, we are interested in how we might examine the findings that emerge from its use. An AI system can misinterpret data, draw conclusions beyond what the measurements support, or attribute a finding to a source that says something different. It may also present as new an observation that has already been reported.

In our case studies, we revisit scientific claims, including our own. We go back to the data, the calculations and the original sources. Can we reproduce the result? Does the interpretation follow from the measurements? If a finding is presented as new, what had already been established?

We also ask ourselves a question before testing each hypothesis. **What evidence would lead us to reconsider it?** We then look for that evidence.

Over time, we hope to build a body of findings that others can examine independently, with the supporting evidence and its limitations available to them. These findings may, in turn, provide a starting point for further investigation.

Descartes is organized around four roles defined in Markdown files and a shared research protocol.

> Each finding is initially treated as provisional. Numerical results must be reproducible from committed scripts, and confirmation requires agreement with an independent method and an unsuccessful attempt to refute the finding. We record the level of confidence, the evidence supporting it and any subsequent revisions. A negative result can also be informative, particularly when it helps us understand what the available data allow us to conclude.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/figures/workflow-dark.svg">
    <img src="docs/figures/workflow-light.svg" width="100%"
         alt="The coordinator starts a pass and the executor reports what it found. The secretary checks the records after each pass. At regular intervals, the doubt auditor reviews the questions the executor tested. The coordinator uses the report to decide what happens next.">
  </picture>
</p>

---

## Why we developed Descartes

We were curious to see whether revisiting published findings with existing data could lead to new observations or alternative explanations. We were equally interested in what might happen if we applied the same scrutiny to our own conclusions.

In our [first case study](examples/mpra-eqtl-discordance/), we asked why two methods disagreed on the direction of the effect for 79 genetic variants. We found that 40 of those variants overlapped quantitative trait loci (QTLs) annotated for isoforms or transcripts. We initially thought this overlap might help explain some of the disagreement.

We then asked how often we would see this overlap among other variants from the same library. It was [more frequent in a matched comparison group](examples/mpra-eqtl-discordance/figures/audit_ortho_null.json) (64.6%) than among the variants with discordant measurements (50.6%). We withdrew our initial interpretation.

The observation remained the same. What changed was our understanding of what it could explain.

---

## Case studies

We share these case studies as examples of how we put methodological doubt into practice and what we learn from doing so.

Each investigation explores specific questions arising from published research. Our observations and interpretations are limited to the evidence we examined. We encourage readers to consult the original studies for the authors’ findings and interpretations in their full context.

These exercises are not intended as authoritative assessments of the studies or the researchers whose work we revisit. We approach our own findings with the same doubt that motivated their investigation.

We welcome alternative interpretations, corrections and evidence that might lead us to reconsider our conclusions, including the methods we used to reach them.

- [Case study 1 — Why do MPRA and eQTL effects disagree?](examples/mpra-eqtl-discordance/)
- [Case study 2 — Had the SA1 and UFV_DC4 reverse transcriptases been classified together before?](https://doi.org/10.5281/zenodo.23655644)
  We also reanalyzed public RNA sequencing data to examine how the abundance of RNA from the repeat array changed during infection by phage SA1.
- [Case study 3 — What was previously known about ABCA1 and ripasudil, and could we reproduce Robin’s reported findings?](https://doi.org/10.5281/zenodo.25141500)

### An invitation to contribute

If you revisit one of these questions or try Descartes on a question of your own, we’d be interested in what you find. We’d especially like to hear where you reached a different conclusion or found a limitation in the workflow.

You can clone the repository and commit changes locally. To maintain your own version on GitHub, you can fork the repository and push your changes to your fork. We welcome pull requests if you’d like to propose a correction or share an improvement.

If you share a case study, please [record the commit you used and describe any changes you made](docs/SHARING.md) so others can see how you applied the method.

---

## How it works

We organized Descartes around four roles with different responsibilities. The idea was to give each role an opportunity to identify problems that another might have overlooked, including problems in how we formulated a question or interpreted a result.

| Role | Agent | What it does |
|---|---|---|
| **Executor**, *Descartes* | [`data-reuse-discovery-ant`](agents/data-reuse-discovery-ant.md) | Examines one hypothesis at a time, performs the analysis, revisits earlier findings and records the evidence and confidence associated with each result. |
| **Doubt auditor** | [`ant-doubt-auditor`](agents/ant-doubt-auditor.md) | Evaluates whether the tests the executor chose could have challenged a finding. |
| **Secretary** | [`ant-status-secretary`](agents/ant-status-secretary.md) | Checks the records against the protocol and identifies incomplete or undocumented steps. It does not run analyses or judge the findings. |
| **Coordinator** | [`COORDINATOR.md`](COORDINATOR.md) + [`/descartes-loop`](commands/descartes-loop.md) | Starts each pass, reads the executor’s report and decides how to proceed within the scope authorized by the researcher. |

A researcher can coordinate the passes manually or use a scheduled session. At the end of each pass, the executor reports what it did, which assessments changed and what remains open. The secretary then checks the records. At intervals set for the project, the doubt auditor reviews the doubts raised since its last review.

### Can we also question our own doubts?

As an investigation progresses, we may continue asking questions whose answers would have little bearing on our conclusions. How can we tell whether a test gave us a genuine opportunity to change our minds?

In the first case study, we could have counted the same 40 variants again. That would have checked our count. To question our interpretation, we needed to ask whether the overlap was unusually frequent.

We gave the [doubt auditor](docs/ROLE_SEPARATION.md) a specific task. It checks whether the executor stated in advance which outcome would change its confidence in a finding and whether the test could actually produce that outcome.

The auditor can reject a doubt by identifying a specific, verifiable defect (`KILL`) or report that it found none (`SURVIVES`). It cannot propose new doubts or hypotheses. Both verdicts concern the quality of the test. The underlying finding remains open to examination.

---

## The cycle

The [research protocol](PROTOCOL.md) begins with a review of existing evidence, followed by seven phases for investigating a hypothesis.

| | Phase | Purpose |
|---|---|---|
| 0 | Reconnaissance | Review existing knowledge and identify an open question. In a second search, look for evidence that might challenge its premise. |
| 1 | Rationale and hypothesis | Specify the hypothesis, definitions and criteria for reconsidering it before examining the results. |
| 2 | Data acquisition and verification | Check that the data, identifiers and relationships between records correspond to those required by the analysis. |
| 3 | Initial analysis | Reproduce a published measurement and examine the hypothesis using direct comparisons where possible. |
| 4 | Further investigation | Check the current documentation for relevant tools and examine whether additional evidence supports or refines the interpretation. |
| 5 | Self-audit and revision | Investigate possible artefacts and revise or withdraw findings when warranted. |
| 6 | Reproducibility | Trace numerical results to their inputs and committed scripts, and reconstruct the analysis and figures from those inputs. |
| 7 | Interpretation and closure | Describe what the evidence supports, what remains unresolved and what might warrant further investigation. |

We record each finding as `SUSPECT`, `PLAUSIBLE`, `CONFIRMED` or `REFUTED`, together with the evidence and method behind that [assessment](docs/CONFIDENCE_MODEL.md). We also record how often our confidence in a finding reverses direction as the investigation progresses.

We apply doubt at [five levels](docs/DOUBT_LADDER.md). We examine the numerical result, the method, the way we framed the question, the origin of the evidence and, ultimately, the way we have questioned our own findings.

---

## Quickstart

```sh
git clone https://github.com/blinkeado/descartes.git
cd /path/to/your/project
/path/to/descartes/scripts/install.sh .     # agents, command, protocol
/path/to/descartes/scripts/bootstrap.sh     # the nine empty ledgers
```

Before examining the data, pre-register your first hypothesis in `.claude/agent-memory/data-reuse-discovery-ant/ANT_REGISTRY.md`. Then start the first pass. See the [step-by-step guide](docs/ADOPTING.md).

---

## Repository map

| Path | What it holds |
|---|---|
| [`PROTOCOL.md`](PROTOCOL.md) | Research phases, decision rules and confidence criteria |
| [`COORDINATOR.md`](COORDINATOR.md) | How the coordinator schedules each pass and uses the executor’s report |
| [`agents/`](agents/) | Definitions of the executor, doubt auditor and secretary |
| [`commands/`](commands/) | The `/descartes-loop` command for one iteration of the workflow |
| [`templates/`](templates/) | Nine templates for recording an investigation |
| [`docs/`](docs/) | Guides to the workflow, roles, confidence assessments, potential errors and setup |
| [`examples/`](examples/) | Case study materials, including the data used to reproduce the figures in the first case |
| [`scripts/`](scripts/) | `install.sh`, `bootstrap.sh` |

---

## Workflow definitions and research records

`agents/`, `COORDINATOR.md`, `PROTOCOL.md`, `commands/` and `docs/` define how the workflow is intended to operate. The files in `templates/` are empty starting points. A run's own records are needed to establish which instructions were used, what happened, and what was corrected.

Record the exact engine commit and any project-specific instructions for each run. Workflow definitions can be shared publicly while research records are shared separately with controlled access. Preserve original records and identify any anonymized copies. See [`docs/SHARING.md`](docs/SHARING.md).

---

## Glossary

**ANT** is the name used for the workflow in the protocol. An **ant** follows a single hypothesis from pre-registration through investigation and closure.

**Descartes** is the name of this project and of its executor agent. The name reflects our interest in René Descartes’ use of methodological doubt.

**Cartesius** is the Latin form of Descartes’ name and the root of the term *Cartesian*.

In Spanish, *descartes* also refers to what we set aside. We found the coincidence particularly fitting for a project concerned with examining which interpretations we might retain, revise or discard.

---

## Scope and limits

In our case studies, we used AI agents under human direction. As researchers, we decide which questions to pursue and how to interpret the findings. We take responsibility for checking the evidence and for the conclusions we report.

Within the scope we define, the agents can carry out successive analyses, revisit earlier findings, identify inconsistencies and pursue questions that emerge during the investigation.

AI systems can make mistakes, and some errors may survive repeated examination. Two searches may miss the same source, and different methods of checking a finding may share an assumption that goes unexamined.

Our case studies illustrate how we have used Descartes and what we have learned from doing so. Whether this approach improves the reliability or efficiency of scientific discovery remains an open question.

## License

MIT. See [`LICENSE`](LICENSE).
