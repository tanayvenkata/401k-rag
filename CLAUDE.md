# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
source venv/bin/activate

# Index PDFs into ChromaDB
python src/indexer.py

# Interactive Q&A
python src/interactive_rag.py

# Run evaluation
python src/evaluate.py

# Test individual modules
python src/classifier.py
python src/dispatcher.py
python src/retriever.py
python src/fund_sql.py
```

## Environment

Copy `.env.example` to `.env`:
- `LLM_BACKEND`: "local" (LM Studio localhost:1234) or "openrouter"
- `LLM_MODEL`: model ID (default: `qwen/qwen3-4b-2507`)

## Architecture

```
Question → classifier.py → dispatcher.py
                              ├── RAG: retriever.py → ChromaDB
                              ├── Fund: fund_sql.py → SQLite
                              └── Hybrid: both → merged answer
```

**Pipeline selection**: Classifier uses keyword patterns first (70% confidence threshold), falls back to LLM for ambiguous queries. This avoids unnecessary LLM calls for common patterns.

**Fallback chain**: If Fund SQL fails (bad query, no results), dispatcher falls back to RAG. If classification is uncertain, defaults to RAG. User always gets an answer.

**Query enhancement**: retriever.py injects domain terms (401k vocabulary) into queries before ChromaDB search to improve semantic matching.

## Core Files

| File | Purpose |
|------|---------|
| `dispatcher.py` | Entry point, routes to pipelines |
| `classifier.py` | Query classification (keyword + LLM fallback) |
| `retriever.py` | ChromaDB search + domain term injection |
| `fund_sql.py` | Text-to-SQL for fund data |
| `indexer.py` | PDF chunking + embedding |
| `evaluate.py` | LLM-as-judge evaluation |

## Data

- `data/funds.csv` - Fund data (28 funds)
- `data/golden_set_v4.json` - Test cases
- `data/chroma/` - Vector store (gitignored)
- `docs/` - Source PDFs (gitignored)

## Notes

- LLM calls go to localhost:1234 (LM Studio) by default
- Don't use token limits in prompts, use soft prompts ("2-3 sentences")
- Embedding model: `all-MiniLM-L6-v2`
