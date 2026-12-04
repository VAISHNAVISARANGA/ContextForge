# ContextForge

**ContextForge is a multimodal Retrieval-Augmented Generation (RAG) system for question answering over PDF documents.** It combines text retrieval with visual retrieval so that relevant information can be found in paragraphs as well as figures, charts, and tables.

## Overview

Conventional text-focused RAG pipelines can miss evidence that is embedded in visual elements of a document. ContextForge addresses this limitation by combining:

- **BM25** for keyword-based retrieval of textual content.
- **OpenAI CLIP** for embedding-based retrieval of visually relevant content.
- **LLaVA-7B** for generating answers from the retrieved context.

The project also includes a React-based interface that presents answers with source-page provenance, helping users inspect the document pages supporting a response.

## Key Features

- Multimodal retrieval over PDF documents.
- Sparse text retrieval with BM25.
- Visual-semantic retrieval using CLIP image embeddings.
- Answer synthesis using the LLaVA-7B vision-language model.
- Source-page provenance in the user interface.
- Evaluation against a text-only retrieval baseline.

## System Workflow

### 1. Document processing

PDF documents are processed to make their textual and visual content available to the retrieval pipeline.

### 2. Text retrieval

BM25 ranks text passages according to their relevance to the user's query. Its scoring considers term frequency, inverse document frequency, and document-length normalization.

### 3. Visual retrieval

CLIP encodes visual content and text into a shared embedding space. The query representation can be compared with image representations to identify visually relevant content, such as figures and charts.

### 4. Context preparation

The relevant text and visual evidence retrieved by the pipeline are prepared as context for the answer-generation stage.

### 5. Answer generation

LLaVA-7B is used to synthesize a natural-language answer from the retrieved context.

### 6. Source inspection

The React interface highlights source-page provenance so users can inspect where the supporting information appears in the original PDF.

## Architecture

```text
                   PDF Documents
                         |
                Document Processing
                         |
             +-----------+-----------+
             |                       |
        Text Content             Visual Content
             |                       |
           BM25                 CLIP Encoder
             |                       |
      Ranked Text Results     Ranked Visual Results
             |                       |
             +-----------+-----------+
                         |
                 Retrieved Evidence
                         |
                  Context Preparation
                         |
                    LLaVA-7B
                         |
                  Generated Answer
                         |
                 React User Interface
                         |
              Answer + Source Provenance
```

## Evaluation

ContextForge was evaluated using **VisR-Bench**, a benchmark for retrieval from visually rich documents.

The evaluation compared:

| System | Retrieval approach |
|---|---|
| Text-only baseline | BM25 |
| ContextForge | BM25 + CLIP visual retrieval |

The reported result was a **9.1 percentage-point improvement in Top-5 retrieval accuracy** over the text-only baseline.

Top-5 retrieval accuracy measures whether relevant evidence is present among the first five retrieved results for a query.

> The reported 9.1 percentage-point improvement is a retrieval result. It should not be interpreted as a 9.1-point improvement in LLaVA answer-generation accuracy.

## Technology Stack

- **Retrieval:** BM25
- **Visual representation:** OpenAI CLIP
- **Answer generation:** LLaVA-7B
- **Interface:** React.js
- **Benchmark:** VisR-Bench

## Getting Started

The exact installation commands, environment variables, model download steps, and run commands depend on the repository's current implementation. Add the verified commands here before publishing this README.

A typical setup section should document:

1. Required Python and Node.js versions.
2. Dependency installation commands.
3. Model and checkpoint setup for CLIP and LLaVA-7B.
4. Required environment variables and configuration.
5. Commands to start the backend and React interface.
6. How to add PDF documents and submit a question.

## Example Use Case

A user uploads a financial report and asks:

> Which year recorded the highest revenue growth?

ContextForge can retrieve relevant text with BM25 and search for relevant charts or figures using CLIP. The retrieved evidence is then provided to LLaVA-7B to generate an answer, while the interface exposes source-page provenance for verification.

## Notes and Limitations

- Retrieval quality depends on document processing and the relevance of the retrieved evidence.
- CLIP provides visual-semantic representations; it does not itself generate the final answer.
- LLaVA-7B is the answer-generation component in this pipeline.
- Answers should be checked against the cited source pages, especially when documents contain dense tables, small labels, or complex charts.

## Project Result

**ContextForge improved Top-5 retrieval accuracy by 9.1 percentage points compared with a text-only BM25 baseline on VisR-Bench.**
