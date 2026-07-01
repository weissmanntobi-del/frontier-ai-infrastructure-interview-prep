# Role Map: Software Engineer, AI Infrastructure

A Software Engineer in AI infrastructure is usually evaluated like a backend/distributed systems engineer who understands the special constraints of model-serving systems.

You are not expected to be a pure research scientist. You are expected to build reliable systems around models.

---

## Core responsibilities

Common responsibilities include:

- Building inference gateways and model-serving APIs
- Improving latency, throughput, reliability, and cost
- Designing evaluation, observability, and deployment systems
- Building data and retrieval pipelines
- Supporting model rollouts, canaries, and rollback mechanisms
- Creating internal tools for researchers, product teams, or enterprise customers

---

## Interview signals

| Signal | What strong looks like |
|---|---|
| Distributed systems | Understands queues, concurrency, backpressure, caching, rate limits, retries, idempotency |
| AI infrastructure | Understands inference latency, batching, token streaming, embeddings, retrieval, evals |
| Debugging | Can isolate model, retrieval, infra, data, and deployment issues |
| Ownership | Thinks about incidents, dashboards, alerts, postmortems, regression tests |
| Product sense | Understands user-facing impact of latency, accuracy, hallucination, and cost |

---

## Topics to prepare

### 1. LLM inference

Know how to explain:

- Prefill vs decode latency
- Token streaming
- KV cache basics
- Model routing
- Request batching
- Rate limiting
- Timeout handling
- Fallback models

### 2. RAG systems

Know how to explain:

- Ingestion pipeline
- Chunking strategy
- Embedding model consistency
- Vector index updates
- Hybrid search
- Reranking
- Citation validation
- Data freshness

### 3. Evaluation systems

Know how to explain:

- Golden datasets
- Regression suites
- Online feedback
- Human review
- Safety checks
- Launch gates
- Drift monitoring

### 4. Production operations

Know how to explain:

- Dashboards
- Alerts
- SLOs
- Logs/traces/metrics
- Canary deploys
- Rollbacks
- Incident reviews

---

## System design prompts

Practice these:

1. Design a multi-tenant LLM inference gateway.
2. Design an AI observability platform.
3. Design a RAG system for enterprise knowledge search.
4. Design an eval platform for agentic workflows.
5. Design a cost-control layer for LLM applications.

---

## Strong answer pattern

A strong answer sounds like this:

> I would separate the system into request routing, context assembly, model inference, response validation, and observability. For latency, I would measure retrieval latency, queue time, prefill time, decode time, tool-call latency, and end-to-end p99. I would also track token usage and fallback rate because cost and reliability are coupled. For rollout, I would use offline evals, canary traffic, and rollback thresholds.

---

## Common weak answer

A weak answer sounds like this:

> I would use a vector database, call an LLM, and monitor the system.

This is weak because it skips scaling, reliability, observability, and failure isolation.

---

## Portfolio proof

Good public proof for this role:

- A small inference gateway with retries, rate limits, streaming, and metrics
- A RAG demo with evaluation reports
- A production-style incident case study
- A dashboard showing latency, errors, token usage, and cost
- A technical article explaining an AI infrastructure failure mode

---

## Self-assessment

You are ready when you can explain:

- Why p99 latency matters more than average latency
- Why hallucination is not always a model problem
- Why evals must exist before launch
- How to debug stale embeddings
- How to reduce cost without blindly switching models
- How to roll back a bad prompt, index, or model release
