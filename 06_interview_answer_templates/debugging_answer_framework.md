# Debugging Answer Framework

Use this framework for production incidents involving AI systems.

---

## The 8-step debugging flow

```text
1. Confirm impact
2. Classify symptom
3. Check recent changes
4. Isolate layer
5. Compare before/after metrics
6. Mitigate safely
7. Confirm recovery
8. Add regression prevention
```

---

## Step 1: Confirm impact

Ask:

- How many users/tenants are affected?
- Is this correctness, latency, cost, safety, or availability?
- Is there customer or business impact?
- Should we roll back immediately?

---

## Step 2: Classify symptom

| Symptom | Likely area |
|---|---|
| p99 latency spike | prompt length, model latency, retrieval latency, tool latency, queueing |
| hallucination increase | retrieval, model, prompt, citation validation |
| wrong citations | retrieval, chunking, citation validator |
| tool failures | schema drift, auth, permission, API outage |
| cost spike | token length, traffic, retries, model mix |
| stale answers | ingestion, index freshness, document sync |

---

## Step 3: Check recent changes

Check:

- Code deploys
- Prompt versions
- Model versions
- Retrieval index versions
- Embedding model versions
- Tool schema versions
- Data connector changes
- Feature flags
- Traffic changes

---

## Step 4: Isolate layer

Use traces to separate:

- Client/gateway
- Auth/rate limiting
- Retrieval
- Reranking
- Model inference
- Tool calls
- Validation/safety
- Persistence

---

## Step 5: Compare before/after

Compare:

- p50/p95/p99 latency
- input/output token distribution
- error/timeout rate
- retrieval score distribution
- eval pass rate
- tool-call success rate
- cost per request
- user feedback trend

---

## Step 6: Mitigate safely

Options:

- Roll back prompt/model/index/tool schema
- Disable risky tool actions
- Reduce feature exposure
- Enable fallback model
- Tighten confidence thresholds
- Escalate to human review
- Add temporary rate limits

---

## Step 7: Confirm recovery

Confirm:

- Metrics return to baseline
- Customer impact stops
- Eval suite passes
- New traces show expected versions
- No new failure mode is introduced

---

## Step 8: Prevent recurrence

Add:

- Regression eval
- Alert
- Dashboard panel
- Contract test
- Launch gate
- Postmortem action item

---

## One-minute interview answer

> I would first confirm impact and classify whether this is latency, quality, cost, safety, or availability. Then I would check recent changes across code, prompt, model, index, data, and tool schemas. I would isolate the failing layer using traces and compare before/after metrics. For mitigation, I would roll back the most likely change or reduce exposure. After recovery, I would add a regression eval or alert tied to the failure category.
