# OpenAI Prep Map

This file is a non-official preparation map for candidates targeting OpenAI or similar frontier AI teams. Always verify current openings on the official careers page because role titles and locations change frequently.

Official careers source: [OpenAI Careers](https://openai.com/careers/search/)

---

## Best-fit roles to search

Look for role families such as:

- Software Engineer, AI Infrastructure
- Software Engineer, Reliability / Applied AI Infrastructure
- Forward Deployed Software Engineer
- Forward Deployed Engineer
- Solutions Engineer / Applied AI roles
- Research Engineer / Research tooling roles

Public OpenAI career pages frequently emphasize customer-focused engineering, scalable solutions, model deployment, reliability, and applied AI systems.

---

## What this company-style interview may reward

OpenAI-style preparation should emphasize:

- Building useful systems around powerful models
- Strong backend and distributed systems fundamentals
- Customer-facing deployment judgment for applied roles
- Reliability and safety thinking
- Ability to reason about latency, evaluation, and production failures
- Clear communication under ambiguity

---

## Core preparation topics

1. LLM inference gateways and model routing  
2. Streaming responses and user-perceived latency  
3. RAG and enterprise context assembly  
4. Tool-calling agents and permission boundaries  
5. Evaluation systems and launch gates  
6. Observability for model-backed applications  
7. Cost control and token usage  
8. Customer deployment patterns for FDE-style roles

---

## System design questions to practice

1. Design a model API gateway for enterprise customers.  
2. Design an eval platform before launching an AI agent.  
3. Design an observability dashboard for LLM applications.  
4. Design a customer-specific AI workflow that integrates internal tools.  
5. Design a safe tool-calling system with approval gates.

---

## Production debugging cases to practice

Practice:

- p99 latency spike after model routing change
- hallucination increase after prompt update
- tool-call failures due to auth or schema drift
- cost spike after longer context windows
- customer demo failure caused by retrieval or permissions

---

## Strong candidate story

A strong candidate sounds like a builder who can ship reliable model-powered systems. They can discuss model APIs, retrieval, evals, observability, deployment, and customer constraints without pretending that the model alone solves the problem.

---

## Weak candidate story

A weak candidate says “I would just call the OpenAI API” without discussing data flow, permissions, evals, latency, reliability, or rollout.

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
