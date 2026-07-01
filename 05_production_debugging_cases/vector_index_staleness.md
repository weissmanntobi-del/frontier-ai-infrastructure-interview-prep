# Production Debugging Case: Vector Index Staleness After Incremental Sync Change

## Production context

An internal knowledge assistant must reflect document updates within 30 minutes. The team changed ingestion from nightly rebuilds to incremental sync.

---

## Symptom

Users ask about updated policies, but the assistant returns old policy text. Deleted documents still appear in citations.

---

## Sample logs

```text
2026-07-01T08:02:10Z connector INFO doc_update source=confluence doc_id=pol_77 version=19
2026-07-01T08:02:11Z sync INFO enqueue_update doc_id=pol_77 op=upsert
2026-07-01T08:03:44Z embedder ERROR doc_id=pol_77 error="metadata field missing: tenant_id" retry=false
2026-07-01T09:20:12Z rag WARN stale_doc_returned doc_id=pol_77 indexed_version=18 source_version=19
2026-07-01T09:22:51Z rag WARN deleted_doc_returned doc_id=pol_13 index_version=active
```

---

## Metrics snapshot

| Metric | Before | During incident | Signal |
|---|---:|---:|---|
| freshness_lag_p95 | 18m | 5h 40m | Freshness SLO broken |
| failed_ingestion_jobs/hour | 2 | 187 | Sync pipeline failing |
| stale_doc_rate | 0.5% | 11.8% | User-visible stale answers |
| deleted_doc_retrievals/hour | 0 | 34 | Deletion propagation broken |
| retrieval_latency_p95 | 720ms | 690ms | Performance not the issue |

---

## Investigation flow

1. Check freshness SLO and ingestion failures.  
2. Inspect incremental upsert/delete handling.  
3. Compare source document version vs indexed version.  
4. Identify failed metadata validation.  
5. Decide whether to pause incremental sync and rebuild.  
6. Add dead-letter queue and freshness alerts.

---

## Likely root causes

- Metadata validation failure dropped updates
- Deletes were not propagated to vector index
- Retry=false caused silent data loss
- No alert on freshness lag
- Source version not compared during retrieval

---

## Mitigation

- Rebuild affected index partition
- Reprocess failed update events
- Implement delete propagation
- Add dead-letter queue for failed ingestion
- Display freshness warning for stale categories

---

## Regression prevention

- Alert on freshness_lag_p95
- Add source_version vs index_version consistency check
- Test upsert/delete workflows
- Block retrieval of known stale/deleted docs
- Add ingestion failure budget

---

## Strong interview answer

A strong candidate focuses on data freshness and update semantics. They inspect ingestion events, failed embeddings, document versions, delete propagation, and freshness lag instead of blaming the model.

---

## What weak candidates do

Weak candidates re-embed everything manually without identifying why incremental updates failed.
