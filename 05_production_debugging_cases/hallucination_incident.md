# Production Debugging Case: Hallucination Increase After Model and Retrieval Change

## Production context

A legal-document assistant answers questions with required citations. The team upgraded the model and adjusted retrieval top-k in the same release.

---

## Symptom

Users report confident answers that are not supported by citations. The incident is high-risk because users may rely on legal interpretations.

---

## Sample logs

```text
2026-07-01T13:00:00Z deploy INFO model=reasoning-v2 retrieval_top_k=12 prompt=legal_v9
2026-07-01T13:11:31Z validator WARN citation_mismatch request_id=l_204 claim_span="termination notice is optional" citation=doc_901:12-16
2026-07-01T13:11:32Z answer INFO confidence=0.86 citation_count=4 unsupported_claims=2
2026-07-01T13:14:09Z feedback WARN user_report=unsupported_answer severity=high request_id=l_209
```

---

## Metrics snapshot

| Metric | Before | During incident | Signal |
|---|---:|---:|---|
| citation_failure_rate | 2.1% | 13.9% | Primary quality regression |
| unsupported_claims_per_100 | 4 | 31 | Hallucination signal |
| retrieval_top_k | 6 | 12 | More context may pollute prompt |
| answer_length_avg | 180 words | 410 words | Model became more verbose |
| escalation_rate | 5% | 19% | Users losing trust |

---

## Investigation flow

1. Freeze or roll back high-risk traffic.  
2. Separate model change from retrieval change using offline evals.  
3. Inspect retrieved documents and generated claims.  
4. Check whether answer length increased unsupported claims.  
5. Enforce citation-supported answer policy.  
6. Add high-risk human review until metrics recover.

---

## Likely root causes

- More retrieved documents introduced conflicting context
- New model became more verbose and inferential
- Citation validator allowed weak support
- Prompt encouraged broad legal interpretation
- Eval suite did not include enough unsupported-claim cases

---

## Mitigation

- Roll back model or retrieval top-k independently
- Tighten citation validation
- Force “not enough information” when support is weak
- Add human review for legal-risk categories
- Communicate incident boundaries to stakeholders

---

## Regression prevention

- Add citation-supported-claim evals
- Add separate model and retrieval canaries
- Track unsupported claims per answer
- Add launch gate for high-risk domains

---

## Strong interview answer

A strong candidate treats hallucination as a system failure, not only a model personality issue. They separate retrieval and model variables, validate citations against claims, reduce unsupported answers, and add domain-specific eval gates.

---

## What weak candidates do

Weak candidates only say “improve the prompt” and ignore retrieval pollution, answer length, citation validation, and domain risk.
