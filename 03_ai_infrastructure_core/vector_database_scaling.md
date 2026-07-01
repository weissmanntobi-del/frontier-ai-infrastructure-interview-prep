# Vector Database Scaling

Vector databases store embeddings and support approximate nearest-neighbor search. For interviews, you should focus on retrieval quality, indexing tradeoffs, filtering, updates, and operational reliability.

---

## Core concepts

| Concept | Meaning |
|---|---|
| Embedding | Numeric representation of text/image/audio/code |
| Vector index | Data structure optimized for similarity search |
| Top-k search | Return k nearest candidates |
| Metadata filter | Restrict candidates by tenant, user, date, type, etc. |
| Hybrid search | Combine keyword and vector retrieval |
| Reranking | Reorder candidates using a stronger model or scoring function |

---

## Scaling dimensions

Vector search becomes difficult when you scale:

- Number of documents
- Number of tenants
- Query volume
- Update frequency
- Metadata filter complexity
- Multilingual content
- Freshness requirements
- Access-control requirements

---

## Architecture

```mermaid
flowchart LR
    A[Documents] --> B[Parser]
    B --> C[Chunker]
    C --> D[Embedding worker]
    D --> E[Vector index]
    C --> F[Metadata store]
    G[Query] --> H[Query embedding]
    H --> I[Vector search + filters]
    F --> I
    I --> J[Reranker]
    J --> K[Context builder]
```

---

## Operational concerns

### Index freshness

Questions to ask:

- How long after document update should search reflect it?
- Do we support deletes and permission changes quickly?
- Do we need incremental updates or batch rebuilds?

### Multi-tenancy

Questions to ask:

- Is each tenant isolated physically or logically?
- Are metadata filters always applied?
- How do we test for cross-tenant leakage?

### Index versioning

Use index versions so you can:

- Compare old vs new retrieval quality
- Roll back bad rebuilds
- Run shadow queries
- Reproduce eval results

---

## Failure modes

| Failure | Symptom | Investigation |
|---|---|---|
| Missing metadata | Unauthorized or irrelevant retrieval | Inspect stored metadata fields |
| Stale index | New docs missing | Check ingestion lag and index version |
| Embedding mismatch | Quality drops | Compare embedding model versions |
| Bad chunking | Fragmented answers | Inspect chunk boundaries |
| Filter too strict | No results | Compare filtered vs unfiltered search |
| Filter too loose | Irrelevant or leaked results | Test tenant/user filters |

---

## Metrics

Track:

- Query latency
- Index build time
- Index freshness lag
- Recall@k
- Reranker quality
- Empty result rate
- Filtered result count
- Cross-tenant access violations
- Embedding worker failure rate

---

## Strong answer pattern

> I would version the vector index and treat retrieval as a measurable subsystem. I would track recall@k, empty result rate, filtered result count, freshness lag, and query latency. For multi-tenant systems, I would make access-control filters mandatory and test them using negative cases. For index rebuilds, I would run shadow evaluation against the previous index before switching traffic.

---

## Mini exercise

After moving from batch rebuilds to incremental updates, users report that deleted documents still appear in answers.

Explain:

1. Which subsystem likely failed?
2. Which metric would reveal the issue?
3. What rollback or mitigation would you use?
4. What test would prevent recurrence?
