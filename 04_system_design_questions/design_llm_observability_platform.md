# System Design: LLM Observability Platform

## Problem statement

Design an observability platform for production AI applications that helps teams debug latency, quality, cost, retrieval failures, and tool failures.

---

## Clarifying questions

1. Which applications use the platform?  
2. Do we log prompts and outputs?  
3. What privacy rules apply?  
4. What quality signals are available?  
5. Which incidents should page engineers?

---

## Functional requirements

- Request tracing
- Latency breakdown
- Token and cost tracking
- Retrieval trace capture
- Tool-call trace capture
- Eval result tracking
- Alerting
- Dashboards
- Incident investigation views

---

## Non-functional requirements

- Low instrumentation overhead
- Privacy-preserving logging
- Multi-tenant isolation
- Long-term trend analysis
- High-cardinality trace support
- Role-based access

---

## High-level architecture

```mermaid
flowchart LR
    A[AI Apps] --> B[SDK/Instrumentation]
    B --> C[Trace Collector]
    B --> D[Metrics Collector]
    B --> E[Redacted Logs]
    C --> F[Observability Store]
    D --> F
    E --> F
    F --> G[Dashboards]
    F --> H[Alerts]
    F --> I[Incident Explorer]
    F --> J[Eval/Regression Store]
```

---

## Key design decisions

1. Capture structured traces with request/model/prompt/index/tool versions.  
2. Redact sensitive fields before storage.  
3. Separate operational metrics from quality metrics.  
4. Support incident timelines.  
5. Connect production failures to eval cases.

---

## Metrics and observability

- End-to-end latency
- Retrieval latency
- Model latency
- Tool latency
- Error/timeout rate
- Token usage
- Cost per request
- Citation failure rate
- Hallucination report rate
- Eval pass-rate trend

---

## Failure modes

| Failure | Mitigation |
|---|---|
| Sensitive log exposure | Redaction and access control |
| Too much data | Sampling and retention policies |
| Poor incident search | Standard trace schema |
| No quality signal | Connect feedback and evals |
| High overhead | Async instrumentation and sampling |

---

## Strong answer outline

Decompose observability into metrics, logs, traces, evals, and feedback. Capture AI-specific metadata such as model version, prompt version, index version, retrieved docs, tool calls, token usage, and safety outcomes.

---

## Common follow-ups

1. What would you log?  
2. How do you protect sensitive prompts?  
3. How do you debug hallucination?  
4. How do you debug cost spikes?  
5. How do you turn incidents into evals?

---

## What weak candidates miss

Weak candidates say “use Prometheus and Grafana” without explaining AI-specific quality, retrieval, tool, and cost signals.
