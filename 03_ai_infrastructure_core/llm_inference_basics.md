# LLM Inference Basics

LLM inference is the process of turning a user request into generated tokens from a model. For interviews, you do not need to explain every GPU kernel, but you should understand the end-to-end serving path and the main latency/cost tradeoffs.

---

## Basic request flow

```mermaid
flowchart LR
    A[User request] --> B[API gateway]
    B --> C[Auth + rate limit]
    C --> D[Prompt/context assembly]
    D --> E[Model router]
    E --> F[Inference server]
    F --> G[Token streaming]
    G --> H[Response validation]
    H --> I[Client]
    F --> J[Metrics + traces]
```

---

## Key latency components

| Component | Meaning | Debug question |
|---|---|---|
| Queue time | Time waiting before inference starts | Are we overloaded? |
| Context assembly | Prompt, retrieval, tool state, policy text | Is retrieval or prompt construction slow? |
| Prefill | Processing input tokens before generation | Did prompt length increase? |
| Decode | Generating output tokens | Did output length or model size change? |
| Tool latency | External API/database/tool calls | Is an integration slow or failing? |
| Network latency | Client/server transport | Is the region or connection path wrong? |

---

## Metrics to mention in interviews

Track:

- Request volume
- p50 / p95 / p99 latency
- Time to first token
- Tokens per second
- Input tokens per request
- Output tokens per request
- Timeout rate
- Error rate
- Queue depth
- Model fallback rate
- Cost per request
- Cost per successful task

---

## Common optimizations

### 1. Prompt/context reduction

Reduce unnecessary context. Long prompts increase prefill time and cost.

Techniques:

- Better retrieval filtering
- Smaller system prompts
- Context compression
- Remove repeated conversation history
- Summarize older turns

### 2. Caching

Cache:

- Embeddings
- Retrieved document IDs
- Reusable prompt prefixes
- Tool results
- Final responses for deterministic FAQ-style flows

Do not cache sensitive outputs without access-control checks.

### 3. Routing

Use different models for different tasks:

- Small/fast model for classification
- Stronger model for complex reasoning
- Fallback model for reliability
- Specialized model for embeddings or reranking

### 4. Batching

Batch requests to improve throughput, but watch user-perceived latency.

### 5. Streaming

Streaming improves perceived latency even if total latency stays similar.

---

## Failure modes

| Failure | Symptom | First investigation step |
|---|---|---|
| Prompt length explosion | p99 latency and cost spike | Compare input token distribution before/after change |
| Model overload | Queue time increases | Check capacity, queue depth, rate limits |
| Slow retrieval | End-to-end latency increases but model latency normal | Split retrieval latency from inference latency |
| Tool timeout | Intermittent failures | Inspect tool-call traces and retry behavior |
| Bad fallback | Quality drops during traffic spike | Check fallback rate and model routing logs |

---

## Strong interview answer

> I would break latency into queue time, context assembly time, prefill time, decode time, tool-call time, and network time. Then I would inspect p95 and p99 because averages hide tail latency. If latency increased after a prompt or retrieval change, I would compare input token distribution and retrieval timing before changing model infrastructure. For mitigation, I would consider context reduction, caching, routing, capacity changes, and stricter timeouts.

---

## Mini exercise

A release increases the average input prompt from 2,000 tokens to 9,000 tokens. p99 latency doubles and cost triples.

Answer:

1. What metric confirms the root cause?
2. What short-term mitigation would you apply?
3. What long-term eval or guardrail prevents recurrence?
