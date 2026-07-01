# Backend Coding for AI Infrastructure

Backend coding interviews for AI infrastructure often test API design, reliability, data modeling, and operational thinking.

---

## Core topics

- REST/gRPC API design
- Request validation
- Idempotency
- Pagination
- Rate limiting
- Caching
- Background jobs
- Queues
- Database transactions
- Logging and metrics
- Error categories

---

## Problem 1: Idempotent tool execution API

Design an endpoint:

```http
POST /tool-executions
```

Input:

```json
{
  "idempotency_key": "req_123",
  "tool_name": "create_ticket",
  "arguments": {"customer_id": "c1", "title": "Login issue"}
}
```

Expected behavior:

- Same idempotency key returns same result
- Different key creates a new execution
- Invalid arguments return clear error
- Execution status is persisted

---

## Problem 2: Prompt version registry

Build API operations for:

- Create prompt version
- Get active prompt
- Activate prompt version
- Roll back prompt version
- List versions with metadata

Discuss:

- Who can activate prompts?
- How eval results attach to versions
- How rollback works

---

## Problem 3: Eval run service

Design data models for:

- Eval suite
- Eval scenario
- Eval run
- Eval result
- Failure category

Expected fields:

- model version
- prompt version
- index version
- tool schema version
- pass/fail
- latency
- cost

---

## Problem 4: Rate limiter

Implement a per-tenant rate limiter.

Discuss:

- Token bucket vs fixed window
- Burst handling
- Distributed rate limiting
- What to return when limited

---

## Problem 5: Audit log query

Design an audit log table for agent tool calls.

Fields:

- request_id
- user_id
- tenant_id
- tool_name
- arguments_hash
- action_type
- approval_status
- result_status
- timestamp

---

## What strong candidates mention

- Idempotency for write actions
- Clear error semantics
- Observability hooks
- Security and access control
- Backward-compatible schema changes
- Testing strategy
- Rollback behavior

---

## What weak candidates miss

- Duplicate request handling
- Partial failure
- Race conditions
- Permission checks
- Audit logs
- Operational metrics
