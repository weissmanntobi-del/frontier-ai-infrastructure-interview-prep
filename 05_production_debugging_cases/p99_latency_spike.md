# Production Debugging Case: p99 Latency Spike After Prompt Change

## Production context

A customer-support AI assistant uses RAG plus an LLM. The team shipped a prompt update to improve answer completeness.

---

## Symptom

p99 latency increased from 7 seconds to 22 seconds. Average latency only increased slightly, so the issue was initially missed.

---

## Sample logs

```text
2026-07-01T10:04:12Z deploy INFO prompt_version=support_v18 released_by=ai-platform
2026-07-01T10:08:33Z inference INFO request_id=r_991 input_tokens=11842 output_tokens=612 ttft_ms=6900 total_ms=21440
2026-07-01T10:08:34Z context WARN token_budget_exceeded request_id=r_991 budget=8000 actual=11842
2026-07-01T10:09:10Z gateway WARN timeout_near request_id=r_1002 elapsed_ms=19500 model=large-model
```

---

## Metrics snapshot

| Metric | Before | During incident | Signal |
|---|---:|---:|---|
| p50_latency | 2.8s | 3.4s | Mild average impact |
| p99_latency | 7.0s | 22.0s | Severe tail regression |
| avg_input_tokens | 2,400 | 7,900 | Prompt/context growth |
| timeout_rate | 0.4% | 6.8% | User-visible failures |
| retrieval_latency_p95 | 650ms | 700ms | Retrieval mostly stable |

---

## Investigation flow

1. Split latency into retrieval, queue, prefill, decode, and tool time.  
2. Compare input token distribution before/after prompt release.  
3. Check whether prompt added repeated instructions or too many documents.  
4. Identify affected query types or tenants.  
5. Roll back prompt or enforce token budget.  
6. Add prompt-length eval and latency gate.

---

## Likely root causes

- Prompt template duplicated retrieved context
- New policy text increased system prompt length
- Top-k retrieval increased without reranking
- Conversation history no longer summarized
- Token budget warning did not block request

---

## Mitigation

- Roll back prompt version
- Enforce hard token budget
- Reduce top-k or add reranker filtering
- Summarize conversation history
- Add timeout-aware fallback behavior

---

## Regression prevention

- Add CI check for prompt token length
- Add latency eval with realistic long-context cases
- Alert on input token p95/p99
- Block deployment when p99 latency regression exceeds threshold

---

## Strong interview answer

A strong candidate decomposes latency and notices that p99, not average latency, reveals the incident. They connect prompt/context length to prefill latency and cost, roll back the prompt, and add a token-budget gate.

---

## What weak candidates do

Weak candidates only say “add more servers” without checking token growth or latency breakdown.
