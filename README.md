# Groundtruth

Groundtruth is a beginner-friendly RAG evaluation platform. It will help measure retrieval quality and answer quality separately, then compare retrieval and generation configurations using a versioned evaluation dataset.

## Project status

**Current phase: Phase 1 — project setup**

- [x] Initial project structure
- [x] Python environment instructions
- [x] Git ignore rules for secrets and local artifacts
- [x] Add a small set of licensed sample PDFs and record their sources
- [x] Create the local Python environment and install Phase 1 dependencies

## Architecture

```text
PDF documents
    ↓
Ingestion: extract text → split into chunks → embed and index
    ↓
Retrieval: dense, BM25 or hybrid search → optional reranking
    ↓
Generation: answer from retrieved passages using a configurable LLM
    ↓
Evaluation: retrieval metrics and answer quality measured separately
    ↓
Experiments and Streamlit dashboard
```

Python modules under `src/groundtruth/` will hold the application logic. The Streamlit interface will call those modules. Local vector data and experiment outputs belong in ignored `storage/` and `experiments/results/` folders; the reviewed evaluation dataset belongs in version control under `data/evaluation/`.

## Planned stack

- Python 3.13
- Streamlit for the dashboard
- ChromaDB for a local vector database
- Sentence Transformers for local embeddings
- BM25 for keyword retrieval and a cross-encoder for optional reranking
- Custom Python implementations of Recall@K, MRR and nDCG
- Pytest for automated tests

Dependencies will be added as each phase needs them. Phase 1 has no API key requirement. A hosted LLM may require a provider API key in a local `.env` file in a later phase; local LLM options can avoid that service cost.

## Setup

Python 3.13 and Git are recommended. This matches the working Python interpreter on the development machine. From the project root in PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks environment activation, run the commands using `.\.venv\Scripts\python.exe` directly, for example:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` only when a later phase needs local configuration. Never commit `.env` or API keys.

## Folder guide

```text
app.py                         Streamlit entry point (later phase)
src/groundtruth/config.py      Shared application configuration
src/groundtruth/ingestion/     PDF extraction and chunking
src/groundtruth/retrieval/     Dense, BM25 and hybrid retrieval
src/groundtruth/generation/    LLM provider integration
src/groundtruth/evaluation/    Retrieval and answer metrics
data/documents/                Local sample PDFs; document sources are recorded here
data/evaluation/               Versioned manually reviewed evaluation data
experiments/                   Experiment definitions and results
storage/                       Local vector database data, ignored by Git
tests/                         Automated tests
```

## Roadmap

1. **Project setup:** environment, repository, sample documents and documentation.
2. **Basic RAG:** PDF extraction, chunking, embeddings, vector storage, retrieval and answer generation.
3. **Evaluation:** reviewed dataset, retrieval metrics, faithfulness and answer relevance.
4. **Experiments:** chunking, dense versus hybrid retrieval, reranking and saved comparisons.
5. **Dashboard:** metrics, comparisons, and query-level inspection.
6. **Testing and deployment:** regression checks, CI, documentation and deployment.

Evaluation results will only be reported after the corresponding experiments have actually been run.
