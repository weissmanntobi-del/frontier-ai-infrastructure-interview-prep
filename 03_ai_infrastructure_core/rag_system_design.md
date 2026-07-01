# RAG System Design

Retrieval-Augmented Generation means the model receives relevant external context at request time instead of relying only on parametric memory.

A strong RAG interview answer separates ingestion, retrieval, ranking, generation, citation validation, and monitoring.

---

## Architecture

```mermaid
flowchart TD
    A[Source documents] --> B[Ingestion pipeline]
    B --> C[Parse + clean]
    C --> D[Chunk]
    D --> E[Embed]
    E --> F[Vector index]
    C --> G[Metadata store]

    H[User query] --> I[Query rewrite / classification]
    I --> J[Hybrid retrieval]
    F --> J
    G --> J
    J --> K[Reranker]
    K --> L[Context builder]
    L --> M[LLM]
    M --> N[Citation validation]
    N --> O[Answer]
    O --> P[Feedback + eval store]
```

---

## Ingestion decisions

| Decision | Tradeoff |
|---|---|
| Chunk size | Smaller chunks improve precision; larger chunks preserve context |
| Overlap | Helps continuity; increases storage and duplicate retrieval |
| Metadata | Enables filters and ACLs; requires clean source-of-truth |
| Embedding model | Affects semantic recall; must stay consistent across index versions |
| Update strategy | Batch rebuild is simple; incremental updates improve freshness |

---

## Retrieval decisions

Use a combination of:

- Keyword search
- Vector search
- Hybrid search
- Metadata filters
- Reranking
- Query rewriting
- Access-control filtering

Do not assume vector search alone is enough.

---

## Metrics

Track:

- Retrieval recall@k
- Citation precision
- Answer correctness
- No-answer accuracy
- Top-k document diversity
- Query-to-answer latency
- Index freshness lag
- Access-control filter failures
- User escalation rate

---

## Common failure modes

| Failure | Symptom | Debug action |
|---|---|---|
| Stale embeddings | New documents not reflected | Check ingestion timestamp and index version |
| Wrong chunking | Answers miss context | Inspect retrieved chunks manually |
| ACL bug | User sees unauthorized data | Test tenant/user permission filters |
| Embedding mismatch | Retrieval quality drops after rebuild | Compare embedding model version used at query and ingestion |
| Over-retrieval | Irrelevant context pollutes prompt | Inspect top-k and reranker output |
| Citation failure | Answer cites wrong source | Validate cited span exists in retrieved context |

---

## Strong answer pattern

> I would design RAG as two systems: ingestion and serving. Ingestion parses documents, chunks them, attaches metadata and ACLs, embeds them, and writes to an index with a version. Serving rewrites the query if needed, applies permission filters, retrieves candidates using hybrid search, reranks, builds context, generates an answer, validates citations, and records feedback. I would evaluate retrieval and answer quality separately because generation errors and retrieval errors require different fixes.

---

## Interview follow-ups

1. How do you handle document permissions?
2. How do you update the index without downtime?
3. How do you know whether retrieval or generation failed?
4. How do you evaluate citation correctness?
5. How do you handle multilingual documents?
6. When would you fine-tune instead of using RAG?

---

## Mini exercise

A customer says answers became worse after a nightly index rebuild, but model version did not change.

Investigate:

1. Embedding model version
2. Chunking config
3. Metadata filters
4. Index version
5. Document source freshness
6. Top-k retrieval comparison before/after rebuild
