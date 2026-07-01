# System Design: ChatGPT-like Assistant

## Problem statement

Design a chat assistant that supports authenticated users, conversation history, streaming model responses, safety checks, usage limits, and observability.

---

## Clarifying questions

1. Is this for consumers, enterprise users, or internal employees?  
2. What latency target do we need?  
3. Do we need conversation memory across sessions?  
4. Are tools or retrieval required?  
5. What privacy and retention policies apply?

---

## Functional requirements

- User authentication
- Conversation creation and history
- Streaming responses
- Model routing
- Safety/refusal handling
- Rate limits and quotas
- Feedback capture
- Admin observability

---

## Non-functional requirements

- Low time-to-first-token
- High availability
- Tenant/user isolation
- Cost controls
- Abuse prevention
- Auditability
- Data retention controls

---

## High-level architecture

```mermaid
flowchart LR
    A[Client] --> B[API Gateway]
    B --> C[Auth + Quotas]
    C --> D[Conversation Service]
    D --> E[Context Builder]
    E --> F[Safety + Policy Layer]
    F --> G[Model Router]
    G --> H[Inference Service]
    H --> I[Streaming Response]
    D --> J[Conversation Store]
    H --> K[Metrics/Traces]
    F --> K
```

---

## Key design decisions

1. Store conversation history separately from transient prompt context.  
2. Use streaming to reduce perceived latency.  
3. Enforce token budgets before inference.  
4. Track prompt/model versions for reproducibility.  
5. Apply safety checks before and/or after model generation depending on risk.  
6. Add rate limits and abuse detection at the gateway layer.

---

## Metrics and observability

- Request volume
- Time to first token
- End-to-end p95/p99 latency
- Input/output tokens
- Error and timeout rate
- Safety refusal rate
- User feedback
- Cost per conversation
- Model fallback rate

---

## Failure modes

| Failure | Mitigation |
|---|---|
| Prompt too long | Summarization, token budget, memory pruning |
| Model timeout | Fallback model, retry policy, user-friendly error |
| Abuse traffic | Rate limits, anomaly detection, account restrictions |
| Data leakage | Tenant isolation, redaction, retention controls |
| Cost spike | Quotas, token caps, routing rules |

---

## Strong answer outline

Start with the user experience and SLOs. Decompose into gateway, auth/quota, conversation state, context builder, safety layer, model router, inference, streaming, persistence, and observability. Discuss token budgets, latency breakdown, rate limits, data privacy, and rollout/eval strategy.

---

## Common follow-ups

1. How do you support memory?  
2. How do you reduce cost?  
3. How do you handle abusive prompts?  
4. How do you support enterprise data retention?  
5. How do you debug latency?

---

## What weak candidates miss

Weak candidates only draw client → LLM → response. They miss auth, quotas, streaming, persistence, safety, cost, observability, and failure handling.
