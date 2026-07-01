# Production Debugging Case: RAG Quality Regression After Index Rebuild

## Production context

An enterprise support assistant answers employee questions using internal policy documents. The system uses hybrid retrieval, reranking, and citation validation. A nightly job rebuilds the vector index from source documents.

---

## Symptom

After the nightly rebuild, users report irrelevant answers and wrong citations. The LLM model version and application deployment did not change.

---

## Sample logs

```text
2026-07-01T02:14:11Z indexer INFO rebuild_started index=policy_docs target_version=2026_07_01
2026-07-01T02:21:44Z embedder WARN embedding_model=embed-small-v1 expected=embed-large-v3
2026-07-01T02:42:08Z indexer INFO rebuild_complete docs=18432 chunks=91204 version=2026_07_01
2026-07-01T09:13:02Z rag INFO query_id=q_884 top_k=[doc_42,doc_77,doc_113] avg_score=0.42 index=2026_07_01
2026-07-01T09:13:05Z citation WARN unsupported_citation query_id=q_884 citation_doc=doc_42 claim="remote work allowance"
```

---

## Metrics snapshot

| Metric | Before | During incident | Signal |
|---|---:|---:|---|
| citation_precision | 94% | 61% | Citations no longer support claims |
| retrieval_recall@5 | 88% | 52% | Retrieval layer regressed |
| hallucination_reports/hour | 3 | 29 | User-visible quality issue |
| model_latency_p95 | 2.1s | 2.2s | Model is probably not root cause |
| index_freshness_lag | 15m | 18m | Freshness normal |

---

## Investigation flow

1. Confirm model and prompt versions did not change.  
2. Compare retrieval results before and after index rebuild.  
3. Inspect embedding model version used by the indexer.  
4. Check chunking config and metadata filters.  
5. Run retrieval evals against previous index and current index.  
6. Roll back index if retrieval quality dropped.  
7. Add regression gate before future index promotion.

---

## Likely root causes

- Wrong embedding model used during rebuild
- Chunking config changed accidentally
- Metadata fields missing during ingestion
- Reranker model/version mismatch
- Source connector reintroduced stale or duplicate docs

---

## Mitigation

- Roll back traffic to previous index version
- Rebuild index with correct embedding model
- Run retrieval eval suite before promotion
- Temporarily lower confidence threshold and escalate uncertain answers

---

## Regression prevention

- Store embedding model version in index metadata
- Block index promotion if retrieval_recall@k drops below threshold
- Add canary/shadow queries before switching index alias
- Add citation precision evals for high-risk document categories

---

## Strong interview answer

A strong candidate does not immediately blame the LLM. They isolate retrieval, compare index versions, inspect embedding/chunking/metadata changes, roll back the bad index, and add an index promotion gate tied to retrieval and citation evals.

---

## What weak candidates do

Weak candidates suggest changing the prompt or switching to a bigger model without proving whether retrieval failed.
