# Ragas Dataset Converter

A browser-only tool to migrate older RAGAS datasets to the modern field names, and to flag missing columns and type or shape problems before a metric run.

**Live tool → https://ragasconverter.com/**

Nothing is uploaded. No signup. No server. Paste JSON or JSONL, or open a file in the tab. Evaluation data stays in the browser.

The migration renames the older columns:

| Older column | Modern column |
|---|---|
| `question` | `user_input` |
| `contexts` | `retrieved_contexts` |
| `answer` | `response` |
| `ground_truth` | `reference` |

An in-between shape still uses `question`, `contexts`, and `answer`, with the expected answer already named `reference`. On the site, leave the target on RAGAS modern. The field-change list shows every rename. The validation list names missing columns, unequal parallel arrays, and a contexts value stored as a plain string instead of a list of strings, with the record index.

The same page includes a short Python snippet for this migration: columnar JSON on stdin, modern JSON on stdout, and missing columns or type problems on stderr. In the browser, unequal arrays are aligned and a string context is wrapped into a one-element list. The snippet renames the columns and prints those problems.

The same page can still convert to and from TruLens and LangSmith when the dataset comes from another framework.

---

## Field names

| Format | Question | Contexts | Answer | Reference |
|---|---|---|---|---|
| **RAGAS modern** (`SingleTurnSample`) | `user_input` | `retrieved_contexts` or `reference_contexts` | `response` | `reference` |
| **RAGAS current** | `question` | `contexts` | `answer` | `reference` |
| **RAGAS legacy** | `question` | `contexts` | `answer` | `ground_truth` |
| **TruLens** | `query` | `expected_chunks` | `expected_response` | — |
| **LangSmith** | `inputs.question` | `outputs.contexts` | `outputs.answer` | `outputs.reference` |

RAGAS stores a dataset as columnar parallel arrays: one entry per sample, every array the same length, and each contexts entry a list of strings (`[["chunk one", "chunk two"]]`). `reference_contexts` is the gold chunks a question was built from. `retrieved_contexts` is what the retriever returned. Context Recall compares the two.

`TestsetGenerator` exports `user_input`, `reference_contexts`, `reference`, and `synthesizer_name`. Output targeted at RAGAS modern keeps that metadata. TruLens has no field for `reference`, so that conversion omits it, lists it in the field changes, and keeps chunk order.

---

## What it flags

- **Missing columns** — for example `user_input`, `retrieved_contexts`, `response`, or `reference`.
- **Contexts stored as a string** — each entry has to be a list of strings.
- **Unequal parallel arrays** — a short array shifts later rows onto the wrong record. The report includes the record index.

The page also marks which RAGAS metrics the columns can run, and names the fields still missing.

| Metric | Needs `reference` |
|---|---|
| Faithfulness | No |
| Response Relevancy | No |
| Aspect Critic / Rubrics | No |
| Context Entities Recall | Yes |
| Context Precision | Yes by default (`LLMContextPrecisionWithoutReference` does not) |
| Context Recall | Yes |
| Answer Correctness | Yes |
| Factual Correctness | Yes |
| Semantic Similarity | Yes |
| Noise Sensitivity | Yes |

Full field-by-field breakdown: [RAGAS without ground truth](https://ragasconverter.com/ragas-without-ground-truth/).

---

## Reference pages

- [RAGAS dataset format, field by field](https://ragasconverter.com/ragas-dataset-format/)
- [RAGAS without ground truth: which metrics still work](https://ragasconverter.com/ragas-without-ground-truth/)
- [LangSmith to RAGAS: converting an exported dataset](https://ragasconverter.com/langsmith-to-ragas/)
- [RAG Converter vs Ragas Dataset Converter](https://ragasconverter.com/ragasconverter-vs-ragconverter/)

Field names follow the upstream schema:

- [Evaluation dataset](https://docs.ragas.io/en/stable/concepts/components/eval_dataset/) — `EvaluationDataset` and `SingleTurnSample`
- [Evaluation schema](https://docs.ragas.io/en/stable/references/evaluation_schema/) — `SingleTurnSample` field definitions
- [ragas/dataset_schema.py](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/dataset_schema.py)

TruLens and LangSmith: [TruLens](https://www.trulens.org/) · [LangSmith datasets](https://docs.langchain.com/langsmith/manage-datasets)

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
