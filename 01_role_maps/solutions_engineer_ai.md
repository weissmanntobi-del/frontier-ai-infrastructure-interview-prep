# Role Map: Solutions Engineer / Applied AI Architect

A Solutions Engineer in AI is a customer-facing technical role. You need enough engineering depth to design real systems and enough communication skill to guide customers through ambiguity.

This role is not just demoing APIs. Strong candidates can translate business pain into safe, measurable AI workflows.

---

## Core responsibilities

Common responsibilities include:

- Understanding customer workflows
- Designing AI solution architectures
- Running technical discovery
- Building prototypes and proofs of concept
- Explaining tradeoffs to technical and non-technical stakeholders
- Handling security, privacy, compliance, and deployment constraints
- Supporting adoption and production rollout

---

## Interview signals

| Signal | What strong looks like |
|---|---|
| Discovery | Asks sharp questions before proposing AI |
| Architecture | Designs realistic RAG, agent, eval, and integration flows |
| Customer empathy | Understands business impact, risk, and adoption barriers |
| Technical depth | Can explain latency, reliability, security, and data flows |
| Executive communication | Can simplify without becoming vague |
| Production thinking | Knows how to move from prototype to safe launch |

---

## Discovery questions to practice

Before proposing an AI solution, ask:

1. What workflow are we improving?
2. Who is the user?
3. What does success mean?
4. What is the current baseline?
5. What data is needed?
6. Where does the data live?
7. What actions can the AI system take?
8. What happens when it is wrong?
9. What security or compliance constraints apply?
10. How will humans review or override the system?

---

## Core AI solution patterns

### Enterprise RAG

Use for:

- Knowledge search
- Policy assistants
- Support copilots
- Internal documentation assistants

Key concerns:

- Access control
- Data freshness
- Citation quality
- Tenant isolation
- Retrieval evaluation

### Tool-calling agent

Use for:

- Workflow automation
- Ticket triage
- CRM updates
- Incident assistant
- Back-office automation

Key concerns:

- Tool permissions
- Approval flows
- Audit logs
- Idempotency
- Error recovery

### Evaluation platform

Use for:

- Launch readiness
- Quality regression detection
- Safety testing
- Customer acceptance testing

Key concerns:

- Golden datasets
- Human review
- Scenario coverage
- Regression thresholds

---

## Strong answer pattern

> I would first clarify the workflow, user, data sources, success metrics, and risk tolerance. If this is a knowledge-assistant use case, I would design a RAG system with access-controlled ingestion, hybrid retrieval, reranking, citation validation, and offline evals before launch. I would also define a human-review path for low-confidence answers and monitor quality, latency, adoption, and escalation rate after rollout.

---

## Weak answer pattern

> I would connect the company data to an LLM and build a chatbot.

This is weak because it ignores workflow, risk, permissions, evals, and production adoption.

---

## Metrics to mention

For a customer-facing AI solution, track:

- Task completion rate
- Deflection rate
- Human escalation rate
- Citation correctness
- Retrieval hit rate
- Hallucination reports
- Latency p95/p99
- Cost per successful task
- User adoption
- Customer satisfaction

---

## Portfolio proof

Good public proof:

- A case study turning a customer problem into AI architecture
- A technical discovery checklist
- A RAG proof of concept with evals
- A security/privacy architecture diagram
- A written executive summary explaining AI tradeoffs

---

## Final advice

Solutions roles reward people who can be both technical and commercially realistic.

Do not oversell AI. Explain where it works, where it fails, and how to deploy it safely.
