# Descartes (Cartesius)

**Descartes is a human-guided workflow for investigating scientific questions using existing data.**

Descartes is a research workflow for re-examining scientific findings and exploring what else the available evidence might reveal.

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
         alt="The Descartes loop: a coordinator holds the clock and fires three agents. The executor runs one pass and returns a fixed handoff block, the secretary re-marks the phases on file evidence, and the doubt auditor can only kill a doubt or let it survive. The handoff decides the next tick.">
  </picture>
</p>

---

## Why this exists

Reanalysis is cheap and getting cheaper, which means the bottleneck is no longer producing a result. It is **trusting one**. An engine that generates findings quickly and cannot catch its own errors just produces plausible-looking output faster than anyone can check it.

So this engine is built around the opposite objective. Its most important output so far is a **retraction**: in its first end-to-end run, the headline finding turned out to be a design artefact, and the engine is what caught it.

---

## Case studies

We use the case studies in [`examples/`](examples/) to test and improve the workflow on real research questions. Each describes what we asked, how we checked it, and what the available evidence supported or left open. Where a case has an accompanying research report, we link to it for the methods and findings.

- [Case study 1 — Why do MPRA and eQTL effects disagree?](examples/mpra-eqtl-discordance/)
- [Case study 2 — Prior classification of two reverse transcriptases examined by ART and reanalysis of repeat-array RNA abundance in phage SA1](https://doi.org/10.5281/zenodo.23655644)
- [Case study 3 — Revisiting Robin’s findings on ABCA1 and ripasudil](https://doi.org/10.5281/zenodo.25141500)

---

## How it works

Four roles, deliberately separated, because **the separation is what produces the self-corrections**. A single agent doing everything shares its blind spot across every layer and has no way to see it.

| Role | Agent | What it does |
|---|---|---|
| **Executor**, *Descartes* | [`data-reuse-discovery-ant`](agents/data-reuse-discovery-ant.md) | Runs one pass per invocation: pre-registers the hypothesis, runs it from committed scripts, grades every finding with a confidence, returns a handoff block. |
| **Doubt auditor** | [`ant-doubt-auditor`](agents/ant-doubt-auditor.md) | Judges whether each doubt the executor ran was a *real* doubt. It can only `KILL` or `SURVIVES`, and **it cannot propose anything.** |
| **Secretary** | [`ant-status-secretary`](agents/ant-status-secretary.md) | Marks every phase ✅/⚠️/❌/⏳ against the protocol, on file evidence only. Runs nothing. |
| **Coordinator** | [`COORDINATOR.md`](COORDINATOR.md) + [`/descartes-loop`](commands/descartes-loop.md) | Holds the clock. Fires one pass, parses the handoff, decides what runs next. |

The loop's heartbeat is **external by design**: the executor is forbidden from scheduling itself, so the coordinator is the only piece that sees the clock. A human firing passes by hand is a completely legitimate heartbeat.

### Why the auditor can only delete

A perpetual doubter eventually runs out of real doubt, and then the structural temptation is to **fabricate a doubt to justify the pass**, while being the worst possible judge of whether it did. An agent that can only delete never needs to invent in order to justify itself, and its failure mode (over-pruning) is the *opposite* of the executor's (fabricating). Opposite failure modes contain each other. Two doubters that share a failure mode just validate each other, which is theatre. See [`docs/ROLE_SEPARATION.md`](docs/ROLE_SEPARATION.md).

---

## The cycle

Pre-phase 0 reconnaissance, then seven phases, in [`PROTOCOL.md`](PROTOCOL.md):

| | Phase | The rule it enforces |
|---|---|---|
| 0 | Reconnaissance | Search in two passes: build, then **refute**. Stand on the authors' own stated gap. |
| 1 | Rationale + hypothesis | Freeze the mechanism and every definition *before* looking, so the hypothesis cannot be written after the result is known (HARKing). |
| 2 | Acquisition + verification | **Test the join, not the filename.** Filenames lie. |
| 3 | Test, model-free first | Reproduce the paper's own number as a sanity light before believing anything. |
| 4 | Enhancement with SOTA | Verify tools against the live web, never against training memory. |
| 5 | Self-audit + retraction | Catch and **retract** artefacts rather than reporting them. |
| 6 | Reproducibility QC | Every number traces to a committed script; figures read their numbers from files. |
| 7 | Close + translation | A close is positive **or** negative-diagnostic. Both are results. |

Findings move `SUSPECT → PLAUSIBLE → CONFIRMED` only on agreement between genuinely independent methods, and carry a flip count because a claim that has reversed four times is not the same claim as one that held ([`docs/CONFIDENCE_MODEL.md`](docs/CONFIDENCE_MODEL.md)). Doubt is aimed up a five-rung ladder, and running out of doubt at one rung means climbing, never fabricating ([`docs/DOUBT_LADDER.md`](docs/DOUBT_LADDER.md)).

---

## Quickstart

```sh
git clone https://github.com/blinkeado/descartes.git
cd /path/to/your/project
/path/to/descartes/scripts/install.sh .     # agents, command, protocol
/path/to/descartes/scripts/bootstrap.sh     # the nine empty ledgers
```

Then pre-register your first ant in `ANT_REGISTRY.md` **before touching any data**, and fire the first pass. Full walkthrough in [`docs/ADOPTING.md`](docs/ADOPTING.md).

---

## Repository map

| Path | What it holds |
|---|---|
| [`PROTOCOL.md`](PROTOCOL.md) | The canonical workflow: phases, decision rules, confidence model |
| [`COORDINATOR.md`](COORDINATOR.md) | The heartbeat contract: who fires whom, what the handoff drives |
| [`agents/`](agents/) | The three agent definitions, Descartes among them, ready to drop into `.claude/agents/` |
| [`commands/`](commands/) | `/descartes-loop`, one coordinator tick as a slash command |
| [`templates/`](templates/) | The nine ledgers, headed and empty |
| [`docs/`](docs/) | Handoff spec, confidence model, doubt ladder, role separation, failure modes, adoption guide |
| [`examples/`](examples/) | Closed end-to-end cases; the first case’s figures are reproducible from JSON |
| [`scripts/`](scripts/) | `install.sh`, `bootstrap.sh` |

---

## Workflow definitions and research records

`agents/`, `COORDINATOR.md`, `PROTOCOL.md`, `commands/` and `docs/` define how the workflow is intended to operate. The files in `templates/` are empty starting points. A run's own records are needed to establish which instructions were used, what happened, and what was corrected.

Record the exact engine commit and any project-specific instructions for each run. Workflow definitions can be shared publicly while research records are shared separately with controlled access. Preserve original records and identify any anonymized copies. See [`docs/SHARING.md`](docs/SHARING.md).

---

## Glossary

**ANT** is the engine. An **ant** is one unit of its work: a single hypothesis taken end to end, pre-registered before the data is touched and closed either positive or negative-diagnostic. One ant at a time, never five half-done.

**Descartes** is the executor's proper name, after *de omnibus dubitandum*: everything must be doubted. It is one of the four roles, not the whole engine, and the repository is named after it because doubting is what the engine is for. **Cartesius** is the Latin he published under, and the root of *Cartesian*. There is a second reading the engine earns: in Spanish, *descartes* also means **the discards**, and most of what this engine produces is the part it threw away.

---

## Scope and limits

Descartes uses AI agents under human direction, and these case studies were developed with AI assistance. AI systems make mistakes, and some errors can survive review. We are responsible for checking the evidence and for the conclusions we report.

- **This is an orchestration pattern with a human in the loop**, not an autonomous research system. The human supplies domain judgement and decides which hypothesis is worth running.
- **The engine finds nothing by itself.** It tests what it is given and refuses to believe the result too early. Most of its outputs are negatives, and that is the point.
- **Translating a verified table into a finding that means something in your field is the human's job**, not the engine's. The engine closes the loop; it does not know what the result means in your discipline.
- **Two search passes reduce error; they do not eliminate it.** A further pass can still surface evidence, or an explanation, that the first two missed.

## License

MIT. See [`LICENSE`](LICENSE).
