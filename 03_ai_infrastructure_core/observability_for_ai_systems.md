# Observability for AI Systems

AI observability extends traditional logs, metrics, and traces with model-specific signals such as retrieval quality, citation quality, token usage, tool-call behavior, eval failures, and user feedback.

---

## Dashboard architecture

```mermaid
flowchart TD
    A[User requests] --> B[Application/API]
    B --> C[Retrieval layer]
    B --> D[Model inference]
    B --> E[Tool layer]
    C --> F[Traces]
    D --> F
    E --> F
    B --> G[Metrics]
    B --> H[Logs]
    F --> I[Observability backend]
    G --> I
    H --> I
    I --> J[Dashboards]
    I --> K[Alerts]
    I --> L[Eval feedback loop]
```

---

## What to monitor

| Category | Metrics |
|---|---|
| Traffic | request volume, active users, tenant volume |
| Latency | end-to-end, retrieval, model, tool, time to first token |
| Errors | 4xx, 5xx, timeout, rate limit, fallback |
| Cost | tokens/request, cost/request, cost/successful task |
| Retrieval | recall proxy, empty result rate, top-k score distribution |
| Generation | refusal rate, hallucination reports, citation failure rate |
| Agents | tool-call success, invalid arguments, retries, human approvals |
| Evals | pass rate, failure category, regression trend |
| Drift | query distribution, document freshness, user feedback trend |

---

## Trace design

A useful trace should show:

```text
request_id
tenant_id
user_segment
prompt_version
model_version
retrieval_index_version
retrieved_doc_ids
tool_calls
input_tokens
output_tokens
latency_breakdown
safety_filter_result
final_status
```

Avoid logging sensitive raw prompts unless policy allows it. Use redaction and access controls.

---

## Alerts

Good alerts:

- p99 latency above SLO
- timeout rate spike
- retrieval empty-result rate spike
- citation failure rate spike
- eval pass rate regression
- cost per request spike
- tool-call error spike
- human escalation rate spike

Bad alerts:

- “AI quality is bad” without a measurable signal
- alerting only on average latency
- alerting only after customer complaints

---

## Incident investigation flow

```text
Alert
  → classify symptom
  → isolate layer
  → inspect recent changes
  → compare metrics before/after
  → confirm root cause
  → mitigate
  → create eval/regression test
  → postmortem
```

---

## Strong answer pattern

> I would instrument the AI system at each layer: retrieval, model inference, tool execution, validation, and response delivery. For every request, I would capture trace IDs, model version, prompt version, index version, token usage, latency breakdown, and tool-call outcomes. For quality, I would connect production signals to eval failure categories so incidents produce regression tests.

---

## Mini exercise

Hallucination reports increased, but infrastructure latency and error rates are normal.

Which signals do you check?

- Prompt version
- Model version
- Retrieval index version
- Top-k retrieval samples
- Citation validation failures
- Recent document changes
- Eval pass rate by category
