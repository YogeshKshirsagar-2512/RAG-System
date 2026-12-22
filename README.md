# Hybrid RAG System — SQLite + Documents Analytics *(In Progress)*

> **Status:** Active Work in Progress (Steps 1–3 committed: ETL, LLM client wrapper, central config, and 47-question golden evaluation set). Hybrid retrieval, cross-encoder reranking, query routing, and UI modules are not yet pushed.

## Overview
A planned Hybrid Retrieval-Augmented Generation (RAG) system designed to answer business analytics questions accurately by routing structured numerical queries to **SQLite (`sales.db`)** and unstructured policy/context queries to dense + lexical document retrieval (**ChromaDB + BM25 + BGE reranker**).

## Implemented So Far
- **`src/config.py`** — Centralized paths, environment variables, model defaults (`BAAI/bge-small-en-v1.5`, `BAAI/bge-reranker-base`, Groq models), chunking (`650` tokens, `75` overlap), and SQL guardrails (`LIMIT` caps, retries).
- **`src/build_db.py`** — Idempotent Pandas-to-SQLite ETL cleaning `Sample - Superstore.csv` into normalized `orders`, `customers`, and `products` tables, view `v_region_quarterly`, and 5 B-tree indexes.
- **`src/llm.py`** — Groq chat-completion wrapper with exponential backoff retries for HTTP `429`, timeouts, and connection errors.
- **`eval/golden_set.json`** — **47** evaluation questions (`15` docs, `15` SQL, `12` both, `5` refuse) with validation scripts (`eval/check_db.py`, `eval/validate_golden_set.py`).

## Planned Modules
- Hybrid retrieval (`chromadb` + `rank-bm25`) & reranking (`bge-reranker-base`)
- Safe read-only Text-to-SQL router & generator
- Streamlit Q&A interface + recorded evaluation metrics against the 47-item golden set

## Setup
```bash
git clone https://github.com/YogeshKshirsagar-2512/RAG-System.git
cd RAG-System
python -m venv .venv
pip install -r requirements.txt
cp .env.example .env   # Add GROQ_API_KEY (and optional HF_TOKEN)
# Place Sample - Superstore.csv into data/raw/
python src/build_db.py
python test_setup.py
```

## Author
**Yogesh Kshirsagar** — [GitHub](https://github.com/YogeshKshirsagar-2512) · [LinkedIn](https://www.linkedin.com/in/yogesh-kshirsagar-5a612a3b1)
