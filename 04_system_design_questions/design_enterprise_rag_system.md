# System Design: Enterprise RAG System

## Problem statement

Design a RAG assistant for a company with private documents, role-based access control, citations, and freshness requirements.

---

## Clarifying questions

1. What document sources exist?  
2. How strict are access-control requirements?  
3. How fresh must answers be?  
4. Are citations mandatory?  
5. What languages and formats are supported?

---

## Functional requirements

- Document ingestion
- Parsing/chunking
- Embedding and indexing
- Metadata and ACL filters
- Query-time retrieval
- Reranking
- Answer generation with citations
- Feedback and eval capture

---

## Non-functional requirements

- No cross-tenant leakage
- Fresh index updates
- Explainable citations
- Good p95/p99 latency
- Scalable ingestion
- Rollback for bad index builds
- Audit logs

---

## High-level architecture

```mermaid
flowchart TD
    A[Docs: Drive/Confluence/Slack/PDF] --> B[Connector Layer]
    B --> C[Parser + Cleaner]
    C --> D[Chunker]
    D --> E[Embedding Workers]
    E --> F[Vector Index]
    D --> G[Metadata + ACL Store]
    H[User Query] --> I[Query Processor]
    I --> J[Hybrid Search + ACL Filter]
    F --> J
    G --> J
    J --> K[Reranker]
    K --> L[LLM + Citation Builder]
    L --> M[Answer]
    M --> N[Feedback/Eval Store]
```

---

## Key design decisions

1. Apply ACLs before final context building.  
2. Version index builds to support rollback.  
3. Evaluate retrieval separately from generation.  
4. Use hybrid search for exact terms and semantic matches.  
5. Validate that citations support generated claims.  
6. Use incremental updates where freshness matters.

---

## Metrics and observability

- Retrieval recall@k
- Citation precision
- Empty result rate
- Index freshness lag
- Ingestion failures
- Query latency
- Hallucination reports
- Access-control violations
- User escalation rate

---

## Failure modes

| Failure | Mitigation |
|---|---|
| Wrong citations | Citation span validation and evals |
| Stale documents | Freshness alerts and incremental indexing |
| ACL leakage | Mandatory permission filters and negative tests |
| Low recall | Hybrid search, query rewrite, reranking |
| Slow retrieval | Index tuning, caching, better filters |

---

## Strong answer outline

Separate ingestion from serving. Discuss ACLs, metadata, index versions, hybrid retrieval, reranking, citations, evals, and monitoring. Make clear that wrong answers can come from retrieval, generation, stale data, or permissions.

---

## Common follow-ups

1. How do you handle deleted documents?  
2. How do you test ACL isolation?  
3. How do you update embeddings?  
4. How do you handle low-confidence answers?  
5. How do you measure citation quality?

---

## What weak candidates miss

Weak candidates say “store docs in a vector DB and ask the LLM.” They miss ACLs, freshness, citations, evaluation, index rollback, and production monitoring.
