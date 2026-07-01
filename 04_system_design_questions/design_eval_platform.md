# System Design: Eval Platform for AI Agents

## Problem statement

Design an evaluation platform that prevents bad prompt, model, retrieval, or tool changes from reaching production.

---

## Clarifying questions

1. What systems are being evaluated: chatbot, RAG, or agents?  
2. What failure categories matter most?  
3. Are human reviews required?  
4. What blocks a launch?  
5. How often do prompts/models/tools change?

---

## Functional requirements

- Dataset/scenario management
- Eval runner
- Model/prompt/index/tool version tracking
- Automated checks
- Human review workflow
- Score reports
- Launch gates
- Regression history

---

## Non-functional requirements

- Reproducibility
- Auditability
- Stable scoring
- Fast feedback for developers
- CI/CD integration
- Secure handling of eval data
- Clear failure categorization

---

## High-level architecture

```mermaid
flowchart LR
    A[Scenario Store] --> B[Eval Runner]
    C[Candidate Build] --> B
    D[Prompt/Model/Index/Tool Versions] --> B
    B --> E[Outputs]
    E --> F[Automated Scorers]
    E --> G[Human Review]
    F --> H[Eval Report]
    G --> H
    H --> I[Launch Gate]
    I --> J[Deploy or Block]
    H --> K[Regression History]
```

---

## Key design decisions

1. Store eval run records with all relevant versions.  
2. Separate deterministic checks from judgment-based reviews.  
3. Categorize failures by root cause.  
4. Use launch gates for high-risk systems.  
5. Include adversarial and edge-case scenarios.  
6. Feed production incidents back into eval datasets.

---

## Metrics and observability

- Overall pass rate
- Pass rate by scenario type
- Critical failure count
- Citation correctness
- Tool-call accuracy
- Refusal correctness
- Latency/cost per eval
- Regression from baseline
- Human-review disagreement rate

---

## Failure modes

| Failure | Mitigation |
|---|---|
| Flaky evals | Fixed seeds, stable datasets, repeated runs |
| Score gaming | Multiple metrics and human review |
| Missing edge cases | Incident-driven dataset updates |
| Stale dataset | Regular refresh and ownership |
| Slow evals | Tiered eval suites: smoke, regression, full |

---

## Strong answer outline

Explain evals as a product-quality gate, not a side script. Include scenario store, eval runner, automated scoring, human review, version tracking, launch gates, and production feedback loop.

---

## Common follow-ups

1. How do you evaluate free-form answers?  
2. How do you handle judge-model bias?  
3. How do you evaluate tool-calling agents?  
4. How do you integrate this with CI/CD?  
5. How do you update evals after incidents?

---

## What weak candidates miss

Weak candidates say “ask another LLM to grade the answer” and stop there. They miss reproducibility, versioning, human review, launch gates, and failure taxonomy.
