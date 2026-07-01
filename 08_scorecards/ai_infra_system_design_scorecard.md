# Scorecard: AI Infrastructure System Design

Use this scorecard after practicing any AI infrastructure system design question.

Score each area from 1 to 5.

---

## Scoring table

| Area | 1 | 3 | 5 |
|---|---|---|---|
| Problem framing | Jumps to tools | Some requirements | Clear users, scale, SLOs, risks |
| Architecture | Vague LLM box | Basic components | Clear layered design with data flow |
| AI-specific depth | Generic backend | Mentions RAG/model | Explains inference, retrieval, evals, tools |
| Reliability | Little failure handling | Some alerts | SLOs, rollbacks, canaries, incident flow |
| Observability | “Add monitoring” | Basic metrics | Logs/traces/metrics + AI quality signals |
| Security/privacy | Ignored | Mentions auth | ACLs, audit, redaction, retention, tenancy |
| Tradeoffs | One solution | Some pros/cons | Clear cost/latency/quality/safety tradeoffs |
| Communication | Disorganized | Understandable | Structured, concise, senior-level |

---

## Passing threshold

A strong interview answer should score:

- At least 4 in architecture
- At least 4 in reliability
- At least 4 in AI-specific depth
- No score below 3 in security/privacy

---

## Self-review questions

After your answer, ask:

1. Did I clarify the use case and constraints?
2. Did I separate ingestion, retrieval, inference, tools, evals, and observability?
3. Did I explain what can fail?
4. Did I define metrics?
5. Did I explain rollout and rollback?
6. Did I discuss security and privacy?
7. Did I explain cost/latency/quality tradeoffs?

---

## Red flags

- “Use a vector database” without ACLs/evals
- “Use a bigger model” without cost/latency tradeoff
- “Add monitoring” without concrete metrics
- No rollback plan
- No failure modes
- No data privacy discussion
