# Role Map: Forward Deployed Engineer, AI

A Forward Deployed Engineer works close to customers and turns ambiguous real-world problems into working technical systems. In AI, this often means building workflows around LLMs, retrieval, tools, enterprise data, and evaluation.

The role rewards people who can ship under uncertainty without sacrificing reliability.

---

## Core responsibilities

Common responsibilities include:

- Working directly with customers or internal users
- Understanding messy workflows and data systems
- Building prototypes quickly
- Hardening prototypes into production systems
- Integrating APIs, databases, SaaS tools, and enterprise auth
- Debugging production issues in customer environments
- Explaining tradeoffs to executives, engineers, and operators

---

## Interview signals

| Signal | What strong looks like |
|---|---|
| Ambiguity handling | Can clarify vague business problems |
| Builder mindset | Can prototype and ship useful software quickly |
| Production judgment | Knows when a demo is not production-ready |
| Customer communication | Can explain risks and tradeoffs clearly |
| Integration depth | Can deal with auth, APIs, permissions, data quality, deployment constraints |
| AI reliability | Understands evals, guardrails, hallucination, retrieval failures, and tool failures |

---

## What to prepare

### Technical

- Backend APIs
- Python or TypeScript scripting
- SQL
- Authentication and authorization
- RAG pipelines
- Tool-calling agents
- Observability
- Evals
- Deployment basics

### Customer-facing

- Discovery questions
- Demo recovery
- Executive summaries
- Tradeoff communication
- Scope control
- Incident communication

---

## Example interview prompts

1. A customer wants an AI assistant for 50,000 internal policy documents. How do you scope it?
2. A demo fails because the agent calls the wrong tool. What do you say and what do you fix?
3. A customer asks for full automation, but the workflow is high-risk. How do you respond?
4. You have one week to build a proof of concept. What do you build and what do you defer?
5. A deployed assistant starts producing wrong citations. How do you debug it?

---

## Strong answer pattern

> I would start by narrowing the workflow to one high-value use case with measurable success criteria. For a first deployment, I would avoid full automation unless the risk is low. I would build a RAG or tool-calling workflow with explicit permissions, audit logs, human approval for high-risk actions, and evaluation before launch. I would define what success means, what failure looks like, and when we roll back.

---

## Weak answer pattern

> I would build an AI agent that automates everything.

This is weak because customer environments are messy. Full automation without risk control creates trust and safety problems.

---

## FDE success metrics

Track:

- Time to first working prototype
- Time to production readiness
- Task success rate
- User adoption
- Human escalation rate
- Customer-reported failure rate
- Cost per workflow completion
- Number of manual steps removed
- Safety incidents

---

## Portfolio proof

Good proof:

- A customer-style case study
- A working AI workflow demo
- A postmortem of an AI failure
- A prototype-to-production checklist
- A security and access-control design
- A before/after business workflow diagram

---

## Final advice

FDE interviews are not only about whether you can code.

They test whether you can create useful software in a real environment where requirements are incomplete, data is imperfect, and stakeholders disagree.
