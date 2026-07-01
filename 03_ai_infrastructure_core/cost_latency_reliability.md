# Cost, Latency, and Reliability Tradeoffs

In AI infrastructure, cost, latency, and reliability are tightly coupled. A change that improves answer quality may increase latency and cost. A change that reduces cost may harm quality. Strong candidates explain these tradeoffs clearly.

---

## Core tradeoff triangle

```text
Quality
  ▲
  │
  │
  └────────► Cost
   \
    \
     ▼
   Latency
```

You usually cannot optimize all three perfectly at the same time.

---

## Common tradeoffs

| Decision | Improves | Risks |
|---|---|---|
| Larger model | Quality | Cost, latency |
| Longer context | Recall/context | Cost, prefill latency |
| More retrieved docs | Recall | Prompt pollution, latency |
| Reranking | Precision | Extra latency/cost |
| More tool calls | Task completion | Failure rate, latency |
| Aggressive caching | Latency/cost | Staleness, permission errors |
| Fallback model | Reliability | Inconsistent quality |
| Human review | Safety | Slower workflow |

---

## Cost controls

Use:

- Input token budgets
- Output token limits
- Model routing
- Prompt compression
- Retrieval filtering
- Caching
- Batch processing for offline tasks
- Cost alerts
- Tenant/user quotas

---

## Latency controls

Use:

- Streaming
- Parallel retrieval/tool calls
- Precomputed embeddings
- Smaller models for simple tasks
- Rerank only when needed
- Timeouts and fallback paths
- Regional deployment
- Queue management

---

## Reliability controls

Use:

- Retries with backoff
- Idempotency keys
- Circuit breakers
- Fallback models
- Human escalation
- Eval launch gates
- Canary deploys
- Rollback thresholds
- Postmortem regression tests

---

## Strong answer pattern

> I would define the target user experience first: acceptable latency, required quality, and cost budget. Then I would choose model size, context length, retrieval depth, reranking, and tool-use strategy accordingly. I would avoid blindly increasing context or model size because that can hide retrieval problems while increasing cost and latency. I would measure cost per successful task, not only cost per request.

---

## Interview follow-ups

1. When would you use a smaller model?
2. When would you use caching?
3. When would you refuse to automate a workflow?
4. How do you reduce cost without hurting quality?
5. How do you explain latency tradeoffs to a customer?

---

## Mini exercise

A customer wants better answer quality but refuses higher latency or higher cost.

Propose options:

1. Improve retrieval precision before increasing model size.
2. Reduce prompt waste.
3. Add reranking selectively.
4. Use a stronger model only for hard queries.
5. Cache stable answers with permission-aware invalidation.
