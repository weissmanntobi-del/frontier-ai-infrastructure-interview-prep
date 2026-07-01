# Cohere Prep Map

This file is a non-official preparation map for candidates targeting Cohere or similar frontier AI teams. Always verify current openings on the official careers page because role titles and locations change frequently.

Official careers source: [Cohere Careers](https://cohere.com/careers)

---

## Best-fit roles to search

Look for role families such as:

- Software Engineer
- Research Engineer
- Forward Deployed Engineer
- Applied ML Engineer
- Agents / Automations engineering
- Enterprise AI / Solutions-facing roles

Cohere publicly positions itself around secure, scalable enterprise AI, so enterprise deployment, private data, and production readiness are important preparation themes.

---

## What this company-style interview may reward

Cohere-style preparation should emphasize:

- Enterprise AI architecture
- Secure and private deployment patterns
- RAG and retrieval quality
- Agentic workflows for business users
- Customer-facing implementation thinking
- Measurable value in production

---

## Core preparation topics

1. Enterprise RAG  
2. Secure deployment models  
3. Data governance and tenant isolation  
4. Tool-calling workflow automation  
5. Retrieval evaluation  
6. Cost and latency constraints  
7. Customer success metrics  
8. Observability and auditability

---

## System design questions to practice

1. Design an enterprise knowledge assistant with strict access control.  
2. Design a private AI deployment for regulated customer data.  
3. Design a retrieval evaluation framework.  
4. Design an AI workflow automation platform for operations teams.  
5. Design an audit log system for AI-generated actions.

---

## Production debugging cases to practice

Practice:

- wrong answers due to ACL leakage or missing permissions
- retrieval quality regression after index rebuild
- customer-specific data freshness issue
- tool automation creates duplicate actions
- cost increases after adding larger context windows

---

## Strong candidate story

A strong candidate connects AI capabilities to enterprise constraints: security, privacy, auditability, quality measurement, cost, deployment model, and user adoption.

---

## Weak candidate story

A weak candidate treats enterprise AI like a simple chatbot and ignores governance, permissions, integrations, and success metrics.

---

## 7-day targeted prep plan

| Day | Focus | Output |
|---|---|---|
| 1 | Role clarity | Pick SWE / RSE / Solutions / FDE version of your pitch |
| 2 | AI infrastructure | Explain inference, RAG, evals, and observability in one whiteboard flow |
| 3 | System design | Practice one full design question from this file |
| 4 | Production debugging | Practice one failure case with logs and metrics |
| 5 | Coding | Solve two backend/data-processing problems and explain complexity |
| 6 | Communication | Practice a concise tradeoff-heavy answer |
| 7 | Mock interview | Record and score yourself using `08_scorecards/` |

---

## What to avoid

- Do not claim insider knowledge.
- Do not memorize company slogans instead of engineering fundamentals.
- Do not over-index on generic ML theory if the role is applied infrastructure.
- Do not ignore safety, privacy, reliability, and customer impact.
