# Agent Architecture

An AI agent is a system where a model can choose actions, call tools, use memory/context, and iterate toward a goal. In interviews, the important question is not whether you know the word “agent.” The important question is whether you can make agent behavior reliable and safe.

---

## Basic architecture

```mermaid
flowchart TD
    A[User goal] --> B[Agent orchestrator]
    B --> C[Planner]
    C --> D[Tool selector]
    D --> E[Policy + permission check]
    E --> F[Tool execution]
    F --> G[Observation]
    G --> B
    B --> H[Final response]
    B --> I[Trace + audit log]
    E --> J[Human approval gate]
```

---

## Core components

| Component | Responsibility |
|---|---|
| Orchestrator | Manages state, steps, limits, retries, and final response |
| Planner | Breaks goal into steps |
| Tool selector | Chooses tool and arguments |
| Permission layer | Checks whether action is allowed |
| Tool executor | Calls APIs, databases, or services |
| Memory/context | Stores task-relevant state |
| Evaluator/critic | Checks progress, correctness, and safety |
| Audit log | Records decisions and actions |

---

## Tool-calling risks

| Risk | Example | Mitigation |
|---|---|---|
| Wrong tool | Updates CRM instead of searching CRM | Tool descriptions, evals, constrained tool set |
| Wrong arguments | Sends wrong customer ID | Schema validation, dry-run, confirmation |
| Repeated action | Creates duplicate ticket | Idempotency keys |
| Unauthorized action | Reads private data | Permission checks and ACLs |
| Unsafe action | Deletes data without approval | Human approval gate |
| Tool timeout | Partial workflow failure | Timeouts, retries, compensation logic |

---

## Design principles

1. Limit tool access by default.
2. Use structured tool schemas.
3. Validate arguments before execution.
4. Add human approval for high-risk actions.
5. Record every action in an audit log.
6. Set maximum step count and timeout budget.
7. Evaluate tool selection and tool arguments separately.
8. Design recovery for partial failures.

---

## Metrics

Track:

- Task success rate
- Tool-call success rate
- Invalid tool argument rate
- Human approval rate
- Repeated action rate
- Timeout rate
- Escalation rate
- Cost per completed task
- Safety violation rate

---

## Strong answer pattern

> I would treat the agent as an orchestrated workflow, not magic autonomy. The model can propose actions, but a policy layer validates permissions, tool schemas, and risk level before execution. High-risk actions require human approval. Every tool call is traced with inputs, outputs, latency, and result status. I would evaluate tool choice and argument correctness separately, because an agent can choose the right tool with wrong arguments.

---

## Common weak answer

> I would let the LLM decide which tool to call and keep trying until it succeeds.

This is weak because it ignores permission boundaries, duplicate actions, auditability, and runaway loops.

---

## Mini exercise

An agent sent an email to the wrong customer after selecting the right email tool but passing the wrong recipient ID.

Explain:

1. What failed?
2. What logs would you inspect?
3. What validation should have existed?
4. What eval would prevent recurrence?
