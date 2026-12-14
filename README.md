| Project Title | Name |
|---|---|
| Comparative Analysis of Chunking and Retrieval Strategies in a Retrieval-Augmented Generation (RAG) System | <!-- TODO: AKHILA MANGALGI --> |


---

# Comparative Analysis of Chunking and Retrieval Strategies in a RAG System

A hands-on evaluation of how **chunking** and **retrieval** choices affect answer quality in a Retrieval-Augmented Generation (RAG) pipeline, tested on a small multi-topic document covering the 2026 Kerala Nipah virus case and the December 2026 Telangana food safety raids.

---

## Table of Contents
1. [Overview](#overview)
2. [Objectives](#objectives)
3. [Dataset](#dataset)
4. [System Architecture](#system-architecture)
5. [Project Structure](#project-structure)
6. [Strategies Compared](#strategies-compared)
7. [Prompts and Outputs](#prompts-and-outputs)
8. [Results Summary](#results-summary)
9. [Key Observations](#key-observations)
10. [Limitations](#limitations)

---

## Overview

RAG systems ground an LLM's answers in external documents, but answer quality depends heavily on two upstream decisions:

- **How the document is split into chunks** (chunking)
- **How relevant chunks are found for a query** (retrieval)

This project builds a command-line RAG pipeline (`rag_cli.py`) where both choices are swappable at runtime through CLI flags. The codebase implements 5 chunking strategies and 12 retrieval strategies; this write-up compares the combinations tested with the `fixed`, `recursive`, `markdown`, `token` and `semantic` chunkers and the `bm25` and `hybrid` retrievers, using factual, summarization, and cross-topic questions.

## Objectives

- Implement multiple chunking strategies behind a single CLI flag.
- Implement lexical (BM25) and hybrid retrieval alongside other retrieval strategies.
- Compare answer correctness, completeness, and failure modes across configurations.
- Identify which strategy suits which type of question.

## Dataset

A single Markdown file (`Telangana.md`) with two unrelated topics, which makes it useful for testing both single-topic and cross-topic questions.

| Topic | Contents |
|---|---|
| **Nipah Virus** | Reservoir, the 2026 Kerala case, contact tracing, transmission routes, symptoms, severe disease, public health response, One Health investigation, prevention |
| **Telangana Food Raids** | TG SAFE enforcement, December 2026 raids, suspended units, unit-level violations, enforcement statistics, consumer guidance |

The file is structured with Markdown headings (`#`, `##`, `###`), which the Markdown-aware chunker uses.

## System Architecture

```mermaid
flowchart LR
    A[Document] --> B[Chunker<br/>fixed / recursive / markdown / token / semantic]
    B --> C[Index<br/>BM25 + Embeddings]
    Q[User Query] --> D[Retriever<br/>bm25 / hybrid / ...]
    C --> D
    D --> E[Top-k Chunks]
    E --> F[LLM with grounded prompt]
    F --> G[Answer with citations]
```

The prompt instructs the LLM to answer only from the retrieved context and to reply *"I don't know based on the provided documents."* when the context does not contain the answer. This keeps failures visible instead of hallucinated.

## Project Structure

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

## Strategies Compared

### Chunking

| Strategy | Description | Chunks produced |
|---|---|---|
| `fixed` | Fixed-size character splitting (target 300) | 56 |
| `recursive` | Recursive splitting on paragraph, sentence, then word boundaries | 48 |
| `markdown` | Splits along Markdown headings to preserve section structure | 52 |
| `token` | Splits by token count | 41 |
| `semantic` | Splits where embedding similarity between sentences drops | 14 |

### Retrieval

| Strategy | Description |
|---|---|
| `bm25` | Lexical keyword matching (sparse retrieval) |
| `hybrid` | Combines BM25 with dense embedding similarity |

Both retrievers are selected with the `--retriever` flag of `rag_cli.py`.

## Prompts and Outputs

Every run below uses the same command format:

```bash
python rag_cli.py --chunker <strategy> --retriever <strategy> -q "<question>"
```

---

### Prompt 1: Factual lookup (fixed chunking + hybrid retrieval)

```bash
python rag_cli.py --chunker fixed --retriever hybrid -q "How much food was seized in the Telangana raids?"
```

```text
Created a chunk of size 748, which is longer than the specified 300
Created a chunk of size 956, which is longer than the specified 300
Created a chunk of size 645, which is longer than the specified 300
Created a chunk of size 351, which is longer than the specified 300
Created a chunk of size 976, which is longer than the specified 300
Created a chunk of size 474, which is longer than the specified 300
Created a chunk of size 400, which is longer than the specified 300
Created a chunk of size 344, which is longer than the specified 300
Created a chunk of size 329, which is longer than the specified 300
[fixed] 56 chunks | retriever=[hybrid]

--- Answer ---
Based on the provided documents, officials seized a total of 19,937 kg of food during the December 2026 raids [2]. Additionally, the text mentions specific amounts seized at individual units:
* **SKR Foods:** 14,807 kg of ginger-garlic paste and titanium dioxide [4].
* **Pintoos Food:** 685 kg of food [5].
* **Jai Ma Bhavani Mixtures:** 4,445 kg of food [6].
```

**Result:** ✅ Correct. The total and per-unit figures match the source.

---

### Prompt 2: Factual lookup (fixed chunking + BM25 retrieval)

```bash
python rag_cli.py --chunker fixed --retriever bm25 -q "What is the natural reservoir of the Nipah virus?"
```

```text
[fixed] 56 chunks | retriever=[bm25]

--- Answer ---
Fruit bats of the *Pteropus* genus are the natural reservoir of the Nipah virus [1].
```

**Result:** ✅ Correct and concise.

---

### Prompt 3: Explanation query (recursive chunking + hybrid retrieval)

```bash
python rag_cli.py --chunker recursive --retriever hybrid -q "Explain the transmission routes of Nipah virus."
```

```text
[recursive] 48 chunks | retriever=[hybrid]

--- Answer ---
Based on the provided documents, the transmission routes of the Nipah virus include:

* **Direct contact with infected animals:** Such as bats or pigs [1].
* **Consumption of contaminated food:** Including food contaminated with bat saliva, urine, or excreta, as well as common food-related routes like raw date palm sap and contaminated fruit [1].
* **Person-to-person spread:** Through close contact with an infected person [1, 3].
```

**Result:** ✅ Correct and complete. All three routes were covered.

---

### Prompt 4: Multi-item listing (recursive chunking + BM25 retrieval)

```bash
python rag_cli.py --chunker recursive --retriever bm25 -q "What violations were found during the Telangana food raids?"
```

```text
[recursive] 48 chunks | retriever=[bm25]

--- Answer ---
Based on the provided documents, the following violations were found during the Telangana food raids:

* **Jai Ma Bhavani Mixtures:** Workers chewed gutka while preparing food, and the premises had a heavy fly and cockroach infestation [2].
* **Laxmi & Co:** Spices and non-food kumkum were processed on the same premises, inspectors found rat traces in the storeroom, and there was a misleading address on packed turmeric powder [2].
```

**Result:** ⚠️ Partial. Only 2 of the 6 suspended units were covered; RB Foods, SKR Foods, Pintoos Food and Varshitha Food Industries were missing.

---

### Prompt 5: Section summary (markdown chunking + hybrid retrieval)

```bash
python rag_cli.py --chunker markdown --retriever hybrid -q "Summarize the Prevention section."
```

```text
[markdown] 52 chunks | retriever=[hybrid]

--- Answer ---
Based on the provided documents, prevention of the Nipah Virus includes:

* Avoiding raw date palm sap and boiling fresh juice [1].
* Washing and peeling fruit, and discarding any fruit with bat bites [1].
* Avoiding contact with bats and pigs [1].
* Using protective equipment when caring for suspected patients [1].
* Seeking immediate medical care if severe fever or neurological symptoms develop after exposure [1].
```

**Result:** ✅ Correct. All five prevention points were captured.

---

### Prompt 6: Section summary (markdown chunking + BM25 retrieval)

```bash
python rag_cli.py --chunker markdown --retriever bm25 -q "Summarize the Public Health Response section."
```

```text
[markdown] 52 chunks | retriever=[bm25]

--- Answer ---
I don't know based on the provided documents.
```

**Result:** ❌ Retrieval failure. The information exists in the document, but BM25 did not surface the right chunk, and the grounded prompt correctly refused to guess.

---

### Prompt 7: Cross-topic query (token chunking + hybrid retrieval)

```bash
python rag_cli.py --chunker token --retriever hybrid -q "How did authorities respond to both issues?"
```

```text
[token] 41 chunks | retriever=[hybrid]

--- Answer ---
Based on the provided documents, the public health response to the Nipah virus included isolation, contact tracing, enhanced surveillance, and risk communication, along with a district mental health programme providing psychosocial support to contacts under quarantine [2]. Additionally, animal health teams conducted a One Health investigation by collecting bat specimens and environmental samples [2].

For the food safety issues, authorities conducted raids (such as the December 2026 raids where eight teams inspected 11 food units in Hyderabad's Core Urban Region Economy area, targeting ginger-garlic paste and spice manufacturers), seized unsafe food and materials (such as seizing 19,937 kg of food, titanium dioxide, and seizing goods from Pintoos Food), shut down eateries, and suspended licences through enforcement results by TG SAFE [3, 4].
```

**Result:** ✅ Correct. Both topics were addressed, with citations from different chunks.

---

### Prompt 8: Conceptual cross-topic query (token chunking + BM25 retrieval)

```bash
python rag_cli.py --chunker token --retriever bm25 -q "What common health concerns appear across the two topics?"
```

```text
[token] 41 chunks | retriever=[bm25]

--- Answer ---
I don't know based on the provided documents.
```

**Result:** ❌ Retrieval failure. The question is conceptual and shares little exact vocabulary with the source text.

---

### Prompt 9: Cross-topic query (semantic chunking + hybrid retrieval)

```bash
python rag_cli.py --chunker semantic --retriever hybrid -q "How did authorities respond to both issues?"
```

```text
[semantic] 14 chunks | retriever=[hybrid]

--- Answer ---
Based on the provided documents:

* **For the Nipah virus outbreak in Kerala:** Authorities responded with isolation, contact tracing, enhanced surveillance, and risk communication [2]. National Centre for Disease Control (NCDC) and Indian Council of Medical Research (ICMR) teams visited Kozhikode, and a district mental health programme provided psychosocial support to contacts under quarantine [2]. Animal health teams also collected bat specimens and environmental samples within 5 km of the epicentre for a One Health investigation [2].
* **For the Telangana food safety issues:** Eight teams of the Telangana Standards Authority for Food and Essential Drugs (TG SAFE) inspected 11 food units in December 2026, targeting ginger-garlic paste and spice manufacturers [2]. Officials seized 19,937 kg of food worth Rs 24.59 lakh along with 225 kg of titanium dioxide [2]. Six units that lost their FSSAI licences were ordered to stop business [2].
```

**Result:** ✅ Correct and detailed, but every claim cites the same chunk `[2]`. With only 14 large chunks, source tracing is coarse.

---

### Prompt 10: Conceptual cross-topic query (semantic chunking + BM25 retrieval)

```bash
python rag_cli.py --chunker semantic --retriever bm25 -q "What common health concerns appear across the two topics?"
```

```text
[semantic] 14 chunks | retriever=[bm25]
--- Answer ---
I don't know based on the provided documents.
```

**Result:** ❌ Retrieval failure, same as Prompt 8, even with a different chunker.

---

## Results Summary

| # | Query | Chunker | Retriever | Chunks | Outcome |
|---|---|---|---|---|---|
| 1 | How much food was seized in the Telangana raids? | fixed | hybrid | 56 | ✅ Correct |
| 2 | What is the natural reservoir of the Nipah virus? | fixed | bm25 | 56 | ✅ Correct |
| 3 | Explain the transmission routes of Nipah virus. | recursive | hybrid | 48 | ✅ Correct and complete |
| 4 | What violations were found during the Telangana food raids? | recursive | bm25 | 48 | ⚠️ Partial (2 of 6 units) |
| 5 | Summarize the Prevention section. | markdown | hybrid | 52 | ✅ Correct |
| 6 | Summarize the Public Health Response section. | markdown | bm25 | 52 | ❌ "I don't know" |
| 7 | How did authorities respond to both issues? | token | hybrid | 41 | ✅ Correct, both topics |
| 8 | What common health concerns appear across the two topics? | token | bm25 | 41 | ❌ "I don't know" |
| 9 | How did authorities respond to both issues? | semantic | hybrid | 14 | ✅ Correct, coarse citations |
| 10 | What common health concerns appear across the two topics? | semantic | bm25 | 14 | ❌ "I don't know" |

## Key Observations

1. **Hybrid retrieval was the most reliable.** All five hybrid runs returned correct answers, including the cross-topic "both issues" query. BM25 failed outright on 3 of 5 runs.
2. **BM25 struggles with conceptual or synthesis queries.** "Common health concerns across the two topics" shares few literal keywords with the source text, which is where sparse retrieval is weakest.
3. **BM25 can return incomplete context.** In Prompt 4, the answer listed only two units' violations, while the document describes six units. Retrieval surfaced only part of the relevant material.
4. **Section-summary queries are sensitive to chunk boundaries.** The Markdown chunker with hybrid retrieval handled "Prevention" well, but the same chunker with BM25 failed on "Public Health Response".
5. **Semantic chunking gives very coarse chunks.** With only 14 chunks, answers were fluent but citations pointed at the same chunk repeatedly, which makes source tracing less precise.
6. **Fixed-size chunking does not strictly respect the size limit.** The logs show warnings such as chunks of 748 and 976 characters against a 300 target. This is typical of separator-based splitters, which prefer to keep natural text units intact rather than enforce a hard limit.
7. **The "I don't know" fallback worked as designed.** When retrieval failed, the system declined to answer instead of fabricating one.

## Limitations

- **Small dataset:** one document with two topics, so results may not generalize.
- **Not a full grid:** each query was run on a subset of chunker/retriever pairs, so the comparison is partly confounded by query type. A fair comparison needs every query on every configuration.
- **Qualitative judging:** correctness of the CLI outputs above was assessed manually, without automated metrics such as faithfulness scores.
- **Single run per configuration:** LLM output variance was not measured.
- **Only two of the 12 retrievers are covered here:** the remaining retrieval strategies in `src/retrievers.py` were not part of this comparison.
