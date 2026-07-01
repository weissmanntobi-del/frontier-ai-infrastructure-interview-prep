# System Design: Agent Tool-Calling System

## Problem statement

Design an AI agent that can call internal tools safely to complete user workflows such as ticket updates, CRM lookups, refund requests, or incident triage.

---

## Clarifying questions

1. What tools can the agent access?  
2. Which actions are read-only vs write actions?  
3. What requires human approval?  
4. What is the maximum allowed workflow duration?  
5. How do users recover from mistakes?

---

## Functional requirements

- Tool registry
- Tool schema validation
- Permission checks
- Agent planning loop
- Tool execution
- Human approval gates
- Audit logs
- Error handling and retries
- Final response generation

---

## Non-functional requirements

- Safety
- Idempotency
- Traceability
- Low duplicate-action risk
- Clear user confirmation
- Strong access control
- Graceful degradation

---

## High-level architecture

```mermaid
flowchart TD
    A[User Task] --> B[Agent Orchestrator]
    B --> C[Plan]
    C --> D[Tool Candidate]
    D --> E[Schema Validation]
    E --> F[Permission/Risk Policy]
    F --> G{High Risk?}
    G -->|Yes| H[Human Approval]
    G -->|No| I[Execute Tool]
    H --> I
    I --> J[Observation]
    J --> B
    B --> K[Final Answer]
    I --> L[Audit Log + Trace]
```

---

## Key design decisions

1. Separate planning from execution.  
2. Validate tool arguments before execution.  
3. Use idempotency keys for write actions.  
4. Add human approval for irreversible or high-risk actions.  
5. Limit maximum steps and retries.  
6. Log every decision and tool result.

---

## Metrics and observability

- Tool-call success rate
- Invalid argument rate
- Duplicate action rate
- Human approval rate
- Task completion rate
- Escalation rate
- Tool latency
- Safety violation rate
- Cost per completed task

---

## Failure modes

| Failure | Mitigation |
|---|---|
| Wrong tool | Tool-choice evals and constrained registry |
| Wrong arguments | Schema validation and confirmation |
| Duplicate write | Idempotency keys |
| Unauthorized access | Policy layer and ACL checks |
| Infinite loop | Step limits and timeout budget |
| Partial failure | Compensation logic and clear status |

---

## Strong answer outline

Treat the agent as a controlled workflow engine. The model proposes actions, but a deterministic policy layer validates permissions, risk, schemas, and approval requirements before execution.

---

## Common follow-ups

1. How do you evaluate tool choice?  
2. How do you prevent duplicate actions?  
3. How do you handle partial failure?  
4. How do you audit agent behavior?  
5. How do you safely add new tools?

---

## What weak candidates miss

Weak candidates let the LLM freely call tools and rely on prompt instructions for safety. That is not enough for production.
