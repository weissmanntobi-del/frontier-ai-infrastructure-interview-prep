# Production Debugging Case: LLM Cost Spike After Product Launch

## Production context

A customer-facing AI assistant launched to all users. The team expected 10k daily requests but received 70k due to product placement and repeated retries from the frontend.

---

## Symptom

Daily LLM cost is 6x higher than forecast. Latency is acceptable, but finance and leadership request an immediate explanation.

---

## Sample logs

```text
2026-07-01T07:30:00Z launch INFO feature=ai_assistant audience=100_percent
2026-07-01T08:11:44Z billing INFO tenant=consumer input_tokens=9320 output_tokens=1200 cost_usd=0.184 request_id=c_88
2026-07-01T08:11:45Z frontend WARN retry_without_idempotency request_id=c_88 retry=1
2026-07-01T08:11:47Z frontend WARN retry_without_idempotency request_id=c_88 retry=2
2026-07-01T08:12:02Z prompt WARN context_docs=18 token_budget=6000 actual=9320
```

---

## Metrics snapshot

| Metric | Before | During incident | Signal |
|---|---:|---:|---|
| requests/day | 10k expected | 70k actual | Traffic forecast wrong |
| avg_input_tokens | 2,200 | 8,900 | Context too large |
| avg_output_tokens | 350 | 1,050 | Verbose answers |
| duplicate_request_rate | 0.3% | 9.8% | Frontend retries costly |
| cost/successful_task | $0.06 | $0.41 | Business metric broken |

---

## Investigation flow

1. Break cost into volume, input tokens, output tokens, model mix, retries, and tool calls.  
2. Identify whether cost spike is traffic, token length, or duplicate requests.  
3. Apply immediate caps and idempotency.  
4. Reduce context and output length.  
5. Add tiered model routing.  
6. Update forecast and alerts.

---

## Likely root causes

- Launch traffic higher than expected
- Prompt included too many documents
- Output length not capped
- Frontend retried without idempotency
- No tenant/user quota or cost alert

---

## Mitigation

- Add request idempotency
- Enforce token budgets and output limits
- Reduce retrieval top-k
- Route simple queries to smaller model
- Add quota/cost alerts
- Temporarily limit feature exposure

---

## Regression prevention

- Cost-per-successful-task dashboard
- Pre-launch load and cost simulation
- Token budget CI checks
- Retry/idempotency tests
- Canary launch with cost guardrails

---

## Strong interview answer

A strong candidate decomposes cost into request volume, retries, model mix, input tokens, output tokens, and task success. They mitigate with idempotency, token budgets, routing, quotas, and cost alerts rather than only asking for more budget.

---

## What weak candidates do

Weak candidates say “use a cheaper model” without analyzing retries, prompt size, output length, or success rate.
