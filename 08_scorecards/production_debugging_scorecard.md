# Scorecard: Production Debugging

Use this scorecard after practicing a production AI incident.

---

## Scoring table

| Area | 1 | 3 | 5 |
|---|---|---|---|
| Impact assessment | No impact analysis | Basic user impact | Clear severity, scope, business/user risk |
| Symptom classification | Random guessing | Some classification | Correctly classifies latency/quality/cost/safety |
| Change awareness | Ignores changes | Checks deploys | Checks code, prompt, model, index, data, tool schema |
| Layer isolation | Blames model | Some isolation | Separates retrieval, model, tools, infra, data |
| Metrics use | Vague | Some metrics | Uses before/after p95/p99 and AI-specific metrics |
| Mitigation | Unclear | Basic rollback | Safe mitigation with user/customer protection |
| Root cause | Assumes | Plausible | Evidence-based and specific |
| Prevention | None | Add alert | Adds eval, test, gate, dashboard, postmortem action |

---

## Strong debugging answer pattern

```text
Impact → symptom → recent changes → isolate layer → compare metrics → mitigate → confirm recovery → regression prevention
```

---

## Passing threshold

A strong answer should:

- Identify the likely layer without overclaiming
- Mention concrete metrics
- Propose safe mitigation
- Add a regression test or eval

---

## Common mistakes

- Blaming the model too early
- Ignoring prompt/index/tool changes
- Looking only at average latency
- Not protecting users during mitigation
- Not adding evals after incident
- Confusing mitigation with root cause
