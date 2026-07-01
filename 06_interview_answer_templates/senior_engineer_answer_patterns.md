# Senior Engineer Answer Patterns

Senior AI infrastructure interviews reward structured thinking. The interviewer is usually testing whether you can operate a system, not whether you know buzzwords.

---

## Pattern 1: Clarify before designing

Use this when the prompt is broad.

```text
Before designing, I want to clarify the user, scale, latency target, data sensitivity, success metric, and failure tolerance.
```

Good clarifying questions:

1. Who uses the system?
2. What is the success metric?
3. What is the latency SLO?
4. Is data private or regulated?
5. Does the system take actions or only answer questions?
6. What happens if the answer is wrong?

---

## Pattern 2: Separate layers

Use this for architecture questions.

```text
I would break the system into ingestion, retrieval/context assembly, model inference, tool execution, validation, and observability.
```

This prevents vague “LLM app” answers.

---

## Pattern 3: Name failure modes early

Use this to sound production-aware.

```text
The main risks are stale data, bad retrieval, unsupported generation, tool-call errors, latency spikes, cost spikes, and access-control leaks.
```

---

## Pattern 4: Discuss metrics, not vibes

Use measurable signals:

- p95/p99 latency
- time to first token
- retrieval recall@k
- citation precision
- tool-call success rate
- invalid argument rate
- hallucination reports
- human escalation rate
- cost per successful task

---

## Pattern 5: Rollout safely

Use this for launch questions.

```text
I would start with offline evals, then shadow traffic, then canary rollout, then full rollout with rollback thresholds and incident playbooks.
```

---

## Pattern 6: Explain tradeoffs

Example:

> Increasing top-k may improve recall but can add irrelevant context, increase latency, and raise cost. I would measure retrieval quality and answer correctness before increasing context blindly.

---

## Pattern 7: Close the loop

Always explain how the system improves after failure.

```text
After the incident, I would add the failed examples to the eval set and create a regression test so this does not reappear silently.
```

---

## Senior-level answer checklist

Before finishing an answer, ensure you covered:

- Goal
- Architecture
- Data flow
- Failure modes
- Metrics
- Tradeoffs
- Security/privacy
- Rollout
- Debugging
- Regression prevention
