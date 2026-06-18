# Auditable Self-Improvement on One Commodity Host

A technical report by **Shai Vignesh** (Independent Researcher, Chennai, India).

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20749065-blue)](https://doi.org/10.5281/zenodo.20749065)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

## What this is

A systems-and-method report on a self-improving agentic system that runs as a single
FastAPI daemon on one commodity host (a Mac Mini M4, 32 GB). The reasoning model is a
frontier model reached over a flat subscription at zero marginal cost, surrounded by
free local specialist models. Memory is a markdown-canonical store indexed into a hybrid
LanceDB retriever (embeddings, BM25, reciprocal-rank fusion, and a reranker grader) and a
typed NetworkX graph.

The contribution is a closed self-improvement loop on one host: the system detects needs,
conducts cited research, authors its own build brief, has an isolated worker build it, and
submits the result to a gate that verifies it. The loop operates under two design
constraints argued to govern safe self-modification regardless of scale:

1. a **frozen evaluator** the self-modifying change provably cannot edit; and
2. an **earned-autonomy dial** that remains propose-only until measured trust widens it.

The headline result is negative and honest: an evaluation rail empowered to reject was
exercised against three plausible upgrades (a graph-RAG rerank fold, a managed reranker,
and document chunking) and rejected all three because they failed to improve, or actively
regressed, recall@5.

## Read it

- **PDF:** [Auditable-Self-Improvement-on-One-Commodity-Host.pdf](./Auditable-Self-Improvement-on-One-Commodity-Host.pdf)
- **Archival record (DOI):** https://doi.org/10.5281/zenodo.20749065

## Scope and availability

This is a technical report and showcase, not a buildable open-source release. The system's
private memory, identity layer, and exact prompts are withheld by design. The numbers in the
report are aggregate measurements over a private corpus, hand-checked against the live
repository. This repository contains only the published PDF and citation metadata.

## Cite

See [`CITATION.cff`](./CITATION.cff), or:

> Vignesh, Shai (2026). *Auditable Self-Improvement on One Commodity Host.* Zenodo.
> https://doi.org/10.5281/zenodo.20749065

## Disclosure

AI assistants supported both implementation and drafting, under the author's direction,
specification, and review. The author is solely responsible for the system design, the
claims, and their verification; every number and citation was hand-checked against the live
repository before publication.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — share and adapt with attribution.
