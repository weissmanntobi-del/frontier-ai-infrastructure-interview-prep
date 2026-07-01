# Anthropic Prep Map

This file is a non-official preparation map for candidates targeting Anthropic or similar frontier AI teams. Always verify current openings on the official careers page because role titles and locations change frequently.

Official careers source: [Anthropic Careers](https://www.anthropic.com/careers/jobs)

---

## Best-fit roles to search

Look for role families such as:

- Research Engineer
- Research Scientist / Research Engineer
- Software Engineer, Research Data Platform
- Software Engineer, Safeguards
- Machine Learning Systems Engineer, Research Tools
- Performance Engineer / Inference Systems
- Applied AI Architect / Solutions Architect

Anthropic public career pages include many research engineering, safeguards, performance, infrastructure, and applied AI architecture roles.

---

## What this company-style interview may reward

Anthropic-style preparation should emphasize:

- Safety-aware engineering
- Research/productivity tooling
- ML systems and performance
- Evaluation, safeguards, and failure analysis
- Clear reasoning about risks and limitations
- Strong written and verbal communication

---

## Core preparation topics

1. Evaluation and safety testing  
2. Research tooling and experiment reproducibility  
3. Inference performance and ML systems  
4. Safeguards and abuse/failure detection  
5. RAG and knowledge systems  
6. Agent/tool-use reliability  
7. Human feedback and review loops  
8. Responsible deployment tradeoffs

---

## System design questions to practice

1. Design a safety evaluation pipeline for a model release.  
2. Design a research experiment tracking system.  
3. Design an inference performance dashboard.  
4. Design a safeguard for tool-calling agents.  
5. Design a data platform for research evaluations.

---

## Production debugging cases to practice

Practice:

- eval regression after a model update
- benchmark result cannot be reproduced
- inference latency spike from longer contexts
- safety classifier false positives or false negatives
- agent produces unsafe action suggestion

---

## Strong candidate story

A strong candidate shows careful engineering judgment. They do not only optimize for shipping speed; they also reason about evaluation quality, user harm, safe rollout, reproducibility, and model limitations.

---

## Weak candidate story

A weak candidate talks only about bigger models or prompt engineering while ignoring safety, evals, reproducibility, and production risk.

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
