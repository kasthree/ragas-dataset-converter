# Ragas Dataset Converter

Convert RAG evaluation datasets between **RAGAS** (legacy, current and modern schema),
**TruLens** and **LangSmith** — in the browser, with an explicit report of every field
that was renamed, flattened or dropped.

**Live tool → https://ragasconverter.com/**

No signup. No upload. No server. Evaluation data never leaves the browser tab.

---

## Why this exists

RAG evaluation frameworks store test datasets in incompatible shapes, and they keep
drifting apart. RAGAS renamed `ground_truth` to `reference`, and its current
`SingleTurnSample` calls the question `user_input` and the answer `response`. A dataset
built from an older tutorial still looks like valid JSON, then fails validation with no
obvious cause.

Most converters either want an upload, a signup, or silently drop the fields they cannot
map. This one converts and **tells you what it did**.

---

## Field mapping

The same four columns, named differently by every framework:

| Format | Question | Contexts | Answer | Reference |
|---|---|---|---|---|
| **RAGAS modern** (`SingleTurnSample`) | `user_input` | `retrieved_contexts` or `reference_contexts` | `response` | `reference` |
| **RAGAS current** | `question` | `contexts` | `answer` | `reference` |
| **RAGAS legacy** | `question` | `contexts` | `answer` | `ground_truth` |
| **TruLens** | `query` | `expected_chunks` | `expected_response` | — |
| **LangSmith** | `inputs.question` | `outputs.contexts` | `outputs.answer` | `outputs.reference` |

RAGAS stores datasets as **columnar parallel arrays** — one entry per sample, every array
the same length. TruLens stores **one record per line item**. LangSmith **nests** each
example under `inputs` / `outputs`. Converting between them is therefore both a rename and
a reshape.

### Collapse rules on the way through

TruLens and LangSmith have no equivalent for RAGAS metadata such as `synthesizer_name`,
`persona_name`, `query_style` and `reference_contexts`. These are reported as unmapped
fields rather than dropped silently. `reference` has no TruLens equivalent at all, so a
RAGAS → TruLens conversion lists it as dropped.

---

## What it checks

Four failure modes silently corrupt retrieval metrics instead of raising an error:

- **Unequal parallel array lengths** — a short array shifts every later row onto the wrong
  record. Reported with the record index.
- **`contexts` stored as a plain string** — must be a list of strings
  (`[["chunk one", "chunk two"]]`, not `["chunk one"]`).
- **Empty questions or answers** — flagged per record.
- **Gold contexts in the wrong field** — `reference_contexts` is what a question was built
  from; `retrieved_contexts` is what your retriever returned. Context Recall compares the
  two, so swapping them measures the generator instead of the retriever.

It also reports **which RAGAS metrics the dataset can run right now**, and names the fields
each missing metric needs.

---

## Which metrics need a reference

| Metric | Needs `reference` |
|---|---|
| Faithfulness | No |
| Response Relevancy | No |
| Aspect Critic / Rubrics | No |
| Context Recall | **Yes** |
| Context Precision | **Yes** |
| Answer Correctness | **Yes** |
| Factual Correctness | **Yes** |
| Semantic Similarity | **Yes** |

Without a reference column you can still measure whether an answer is grounded in what was
retrieved, and whether it addresses the question. You cannot measure whether the retriever
found the right chunks.

---

## Reference pages

- [RAGAS dataset format, field by field](https://ragasconverter.com/ragas-dataset-format/)
- [RAGAS without ground truth: which metrics still work](https://ragasconverter.com/ragas-without-ground-truth/)
- [LangSmith to RAGAS: converting an exported dataset](https://ragasconverter.com/langsmith-to-ragas/)
- [RAG Converter vs Ragas Dataset Converter](https://ragasconverter.com/ragasconverter-vs-ragconverter/)

Upstream sources this project follows:
[RAGAS documentation](https://docs.ragas.io/en/stable/concepts/datasets/) ·
[ragas/dataset_schema.py](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/dataset_schema.py) ·
[TruLens](https://www.trulens.org/) ·
[LangSmith dataset docs](https://docs.langchain.com/langsmith/manage-datasets)

---

## Scope of this repository

This repository is the **project home** for the tool: documentation, the field mapping
reference above, and the issue tracker.

The application source code is **not published here**. The tool ships as a client-side
bundle, so its runtime behaviour is inspectable in any browser — this repository simply
does not host that code.

## Reporting a problem

Open an issue with:

1. the input JSON that misbehaves (redact anything private), and
2. the RAGAS version you are targeting.

Schema details are version-dependent, so the version matters more than the description.
A field mapping that does not match the upstream schema is treated as a bug.

---

## Legal

Copyright (c) 2026 kasthree. All rights reserved.

No license is granted for the source code of the application. The documentation in this
repository may be read and referenced with attribution.

This is an independent project. It is not affiliated with, endorsed by, or supported by the
Ragas, TruLens or LangSmith projects, or by any of their maintainers. Product names are
used only to describe format compatibility.
