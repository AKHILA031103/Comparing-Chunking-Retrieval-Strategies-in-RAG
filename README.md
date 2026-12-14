# RAG Tutorial: LangChain + Gemini 3.5 Flash-Lite

A runnable project that compares **chunking strategies** and **retrieval strategies** for
Retrieval-Augmented Generation, using `gemini-3.5-flash-lite` as the LLM.

## 1. Setup

**Requirements:** Python 3.10+ and a free Google AI Studio API key (https://aistudio.google.com/apikey).

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Add your API key
cp .env.example .env                 # Windows: copy .env.example .env
# then edit .env and set GOOGLE_API_KEY=...
```

Optional, only for the `hybrid_rerank` retriever (downloads a ~1 GB model on first run):

```bash
pip install sentence-transformers
```

## 2. Quick start

```bash
# See how each chunker splits the sample document (no API key needed)
python demo_chunking.py

# Ask a question
python rag_cli.py -q "How many leave days can I carry over and when do they expire?" --show-context

# Try other combinations
python rag_cli.py --chunker markdown --retriever hybrid -q "What is policy POL-114?"
python rag_cli.py --chunker recursive --retriever multi_query -q "Can I get money for a home desk?"

# Benchmark retrieval hit-rate across combinations
python compare_all.py
python compare_all.py --chunkers recursive markdown --retrievers similarity hybrid mmr
```

To use your own documents, put `.md`, `.txt` or `.pdf` files in `data/` (or pass `--data-dir`).
**Then edit `GOLDEN` in `compare_all.py`** so the benchmark questions match your documents.

## 3. Project layout

```
rag_tutorial/
├── README.md 
├── requirements.txt
├── .env.example
├── data/acme_handbook.md      # sample document
├── demo_chunking.py           # compare chunkers (offline)
├── rag_cli.py                 # ask a question with any chunker + retriever
├── compare_all.py             # retrieval hit-rate benchmark
└── src/
    ├── config.py              # LLM + embedding setup (model names live here)
    ├── loaders.py             # .md/.txt/.pdf loading
    ├── chunking.py            # 5 chunking strategies
    ├── retrievers.py          # 12 retrieval strategies
    └── common.py              # prompt + RAG chain
```

## 4. Chunking strategies (`--chunker`)

| Name | What it does | Notes |
|---|---|---|
| `fixed` | Splits on blank lines only | Simplest. Can leave tiny header-only chunks or oversized paragraphs. |
| `recursive` | Paragraph, then line, then sentence, then word | **Good default.** Keep ~10-15% overlap. |
| `token` | Recursive, sized in tokens (tiktoken) | Counts are approximate for Gemini. Falls back to 4 chars/token if tiktoken can't download its vocabulary. |
| `markdown` | Splits on `#`/`##`/`###`, keeps headers in metadata | Best for docs and wikis. Headers become filterable metadata. |
| `semantic` | Splits where embedding similarity drops | Extra embedding calls at ingest. Chunk sizes vary a lot. |

Parent-child chunking is a retriever (`parent_document`, below).

**Tuning notes:** there is no universal best size. Small chunks give precision, large chunks
give context. Measure on your own questions. On a small, well-structured file like the sample,
several chunkers produce similar results; the differences show up on real, messier corpora.

## 5. Retrieval strategies (`--retriever`)

| Name | What it does | Notes |
|---|---|---|
| `similarity` | Top-k nearest vectors | Baseline. Results can be near-duplicates. |
| `mmr` | Fetch 20, keep k relevant and diverse chunks | Use when the corpus is repetitive. `lambda_mult` 1.0 = relevance, 0.0 = diversity. |
| `threshold` | Only chunks above a relevance score | Can return nothing, which lets your app say "I don't know". Calibrate the cutoff on real scores. |
| `metadata_filter` | Restrict by metadata (default: first source) | Cheap and precise. Good for tenants, doc types, dates. Filter syntax is vector-store specific. |
| `multi_query` | LLM rewrites the question into variants, merges results | +1 LLM call. Helps vague or differently-worded questions. |
| `hyde` | Embeds an LLM-written hypothetical answer | +1 LLM call. Helps short queries against long docs; a wrong guess can mislead retrieval. |
| `bm25` | Keyword search | Strong for IDs, codes and acronyms (e.g. `POL-114`); weak on paraphrase. |
| `hybrid` | BM25 + vectors, merged by Reciprocal Rank Fusion (0.4/0.6) | One of the most reliable upgrades on real corpora. |
| `compression_embeddings` | Over-fetch, drop low-similarity chunks | Cheap, no LLM. Threshold needs tuning. |
| `compression_llm` | LLM extracts only relevant sentences per chunk | One LLM call per chunk; lossy. |
| `hybrid_rerank` | Hybrid top-10, then cross-encoder keeps best k | Best ranking quality; needs `sentence-transformers`. |
| `parent_document` | Search small chunks, return larger parents | Needs a persistent docstore in production (this demo uses in-memory). |

**Common production pipeline:** hybrid retrieval, then rerank, then top 4-5 chunks into the LLM.

## 6. Gemini 3.5 Flash-Lite notes

- Model ID: `gemini-3.5-flash-lite` (override with `LLM_MODEL` in `.env`).
- Do **not** pass `temperature`, `top_p` or `top_k`. Google deprecated them for this model family.
  If you see a parameter error, run `pip install -U langchain-google-genai`.
- The default thinking level is `minimal`, which suits RAG. Higher levels add reasoning tokens and cost.
- Embeddings use a separate model (`EMBEDDING_MODEL`, default `models/gemini-embedding-001`).
  Check Google's docs for newer embedding models and swap the value in `.env`.
- Check Google's pricing and limits before indexing large corpora.

## 7. Troubleshooting

| Problem | Fix |
|---|---|
| `GOOGLE_API_KEY is not set` | Create `.env` from `.env.example` and add your key. |
| 429 / quota errors | Free-tier rate limit. Wait, use fewer retrievers in `compare_all.py`, or enable billing. |
| `ImportError` from `langchain_classic` | `pip install -r requirements.txt` (retrievers moved there in LangChain 1.x). |
| Model not found / parameter errors | Upgrade `langchain-google-genai`; confirm `LLM_MODEL` against Google's model list. |
| `threshold` or compression returns nothing | Lower the threshold; print scores first (`vs.similarity_search_with_relevance_scores`). |
| tiktoken warning | No network access to download the vocabulary; the fallback is fine. |
| `hybrid_rerank` exits with a message | Install `sentence-transformers`. |

## 8. Suggested workflow

1. Start with `recursive` chunking and `similarity` retrieval as a baseline.
2. Run `compare_all.py` on your own golden questions.
3. Add `hybrid`, then reranking. Try `parent_document` or `multi_query` only if you still see misses.
4. Keep an addition only if it improves hit rate enough to justify its latency and cost.

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser