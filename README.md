# RDF Knowledge Graphs used for Retrieval Sufficiency Prediction

## Project overview

This project investigates the use of RDF knowledge graphs for retrieval sufficiency prediction in Retrieval-Augmented Generation (RAG) systems. The objective is to determine whether semantic features extracted from RDF graphs can provide useful information about the sufficiency of retrieved documents.

The proposed approach represents semantic concepts extracted from questions and document pages in an RDF graph. SPARQL queries are subsequently used to compute numerical features describing the relationship between a question and its retrieved context.

The resulting features will be evaluated against conventional retrieval-score-based Query Performance Prediction (QPP) methods.

## Dataset

The experiment uses the English subset of ViDoRe V3 Finance-EN.

Dataset: https://huggingface.co/datasets/vidore/vidore_v3_finance_en

The corresponding notebook with ViDoRe domains EDA is available in `notebooks/01_vidore_domain_selection.ipynb`.

## RDF data model

A lightweight, domain-independent RDF vocabulary will be defined manually using RDF Schema and represented in Turtle format.

The initial vocabulary consists of three main classes:

- `Question` — an input question.
- `SourcePage` — an individual document page.
- `Concept` — a normalized semantic concept extracted from text.

## Proposed methodology

1. Prepare document pages, questions and retrieval results.
2. Extract semantic concepts using a large language model.
3. Normalize extracted concepts.
4. Construct an RDF graph using RDFLib.
5. Extract numerical features using SPARQL queries.
6. Evaluate the predictive performance of the extracted features.

The document graph will be reusable across questions. Feature extraction will be restricted to the pages retrieved for the evaluated question.

## Planned features

- Concept coverage.
- Concept co-occurrence.
- Maximum individual page coverage.
- Evidence redundancy.
- Number of missing concepts.
  ...

## Experimental evaluation

The predictive performance of RDF-derived features will be compared with retrieval-score-based QPP features. A combination of both feature groups will also be evaluated.

The evaluation will consider discrimination metrics such as AUROC and AUPRC.

## Technologies

- Python
- RDF and RDFS
- Turtle
- SPARQL
- RDFLib
- Hugging Face Datasets
- pandas and NumPy
- scikit-learn
- Large language models for semantic concept extraction

## Repository structure

| Directory | Purpose |
|---|---|
| `notebooks/` | Exploratory analysis and experimental demonstrations |
| `rdf/` | RDF vocabulary and example graphs |
| `src/` | Reusable implementation |
| `queries/` | SPARQL queries |
| `docs/` | Additional project documentation |
| `tests/` | Implementation tests |

## Current status

The project is currently in the preparation phase. Comparative dataset exploration and experimental domain selection have been completed. RDF vocabulary design and implementation are in progress.

The use of large language models within the experimental pipeline will be documented separately, including the selected model, prompts and extraction methodology.
