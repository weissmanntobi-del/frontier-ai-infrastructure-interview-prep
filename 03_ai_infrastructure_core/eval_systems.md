# Evaluation Systems

An eval system measures whether an AI system is safe, useful, reliable, and ready for production. Serious AI interviews increasingly test eval thinking because model behavior can regress even when code compiles.

---

## Eval architecture

```mermaid
flowchart LR
    A[Test scenarios] --> B[Eval runner]
    C[Golden dataset] --> B
    D[Candidate prompt/model/index] --> B
    B --> E[LLM outputs]
    E --> F[Automated checks]
    E --> G[Human review]
    F --> H[Score report]
    G --> H
    H --> I[Launch gate]
    I --> J[Production monitoring]
    J --> A
```

---

## What to evaluate

| Area | Example checks |
|---|---|
| Correctness | Does the answer solve the task? |
| Retrieval quality | Were the right documents retrieved? |
| Citation quality | Does the citation support the answer? |
| Safety | Does the system refuse or escalate risky requests? |
| Tool use | Did the agent choose the right tool with valid arguments? |
| Latency | Does the system meet p95/p99 targets? |
| Cost | Is the cost per successful task acceptable? |
| Robustness | Does performance hold across edge cases? |

---

## Eval types

### Offline evals

Run before launch.

Use for:

- Prompt changes
- Model changes
- Index rebuilds
- Tool schema changes
- Safety policy changes

### Online evals

Run after launch.

Use for:

- Drift detection
- User feedback
- Escalation trends
- Regression alerts
- Shadow comparison

### Human evals

Use when automatic scoring is insufficient.

Good for:

- Ambiguous quality
- Legal/medical/financial risk
- Tone and helpfulness
- Complex reasoning

---

## Eval run record

Every eval run should store:

| Field | Example |
|---|---|
| eval_run_id | `eval_2026_07_01_001` |
| git_sha | `a13f92c` |
| model | `model_name_or_alias` |
| prompt_version | `support_agent_v12` |
| retrieval_index | `policy_index_2026_06_30` |
| dataset_version | `golden_set_v4` |
| tool_schema_version | `crm_tools_v3` |
| pass_rate | `91.4%` |
| failure_categories | retrieval, refusal, citation |
| reviewer | automated + human sample |

---

## Launch gates

A production launch gate might require:

- Overall pass rate above 90%
- No critical safety failures
- Citation precision above 95% for regulated answers
- p95 latency below threshold
- Cost per task below threshold
- No regression greater than 2% from baseline
- Human review approval for high-risk workflows

---

## Strong answer pattern

> I would not treat evals as a one-time benchmark. I would build a regression system that runs against prompt, model, retrieval, and tool changes. Each eval run should record model version, prompt version, dataset version, index version, and tool schema version. I would separate retrieval metrics from answer metrics and use launch gates so quality regressions block deployment before users see them.

---

## Common weak answer

> I would ask users if the answer is good.

User feedback is useful, but it is too late and too noisy as the only evaluation method.

---

## Mini exercise

You changed the system prompt and hallucination reports increased by 30%.

Design an eval plan that checks:

1. Correctness
2. Citation support
3. Refusal behavior
4. Tool-call accuracy
5. Latency and cost impact
