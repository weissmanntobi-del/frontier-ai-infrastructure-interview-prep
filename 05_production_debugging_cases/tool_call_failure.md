# Production Debugging Case: Agent Tool-Call Failure After CRM Schema Change

## Production context

A sales assistant agent reads CRM records and drafts follow-up actions. It can search accounts, create tasks, and update opportunity notes after user approval.

---

## Symptom

The agent starts failing customer lookups and sometimes creates tasks under the wrong account.

---

## Sample logs

```text
2026-07-01T11:02:17Z crm_client WARN schema_version=2026_07 expected=2026_06 field=account_id renamed_to=customer_account_id
2026-07-01T11:03:05Z agent INFO tool=crm.search_account args={"account_id":"acme"} status=400
2026-07-01T11:03:07Z agent WARN retrying_with_inferred_id query="acme" candidate="acme-emea"
2026-07-01T11:03:09Z tool_audit ERROR wrong_account_task_created user=u_71 account=acme-emea expected=acme-global
```

---

## Metrics snapshot

| Metric | Before | During incident | Signal |
|---|---:|---:|---|
| tool_success_rate | 97% | 72% | Tool integration degraded |
| invalid_argument_rate | 1.2% | 22% | Schema mismatch |
| duplicate_or_wrong_task_rate | 0.1% | 4.6% | High-risk write failure |
| human_approval_rate | 35% | 34% | Approval did not catch all issues |
| crm_latency_p95 | 430ms | 440ms | Not a latency issue |

---

## Investigation flow

1. Freeze write actions or require stricter approval.  
2. Check tool schema versions and recent CRM changes.  
3. Inspect invalid argument errors.  
4. Compare agent tool schema with live API schema.  
5. Add deterministic account resolution before write.  
6. Add evals for renamed fields and ambiguous accounts.

---

## Likely root causes

- CRM schema field renamed
- Agent tool description stale
- Retry logic guessed account identity
- Human approval UI did not show enough context
- No contract test against CRM sandbox

---

## Mitigation

- Disable write actions temporarily
- Update tool schema and regenerate client
- Add account disambiguation step
- Require explicit user confirmation for account ID
- Add contract tests

---

## Regression prevention

- Tool schema version checks
- Sandbox contract tests in CI
- Tool-call argument evals
- Approval UI showing target account and action summary
- Idempotency keys for writes

---

## Strong interview answer

A strong candidate isolates the tool layer, notices schema drift, disables risky writes, validates tool arguments, and adds contract tests. They understand that tool choice and tool arguments must be evaluated separately.

---

## What weak candidates do

Weak candidates keep retrying with the LLM and hope it figures out the new schema.
