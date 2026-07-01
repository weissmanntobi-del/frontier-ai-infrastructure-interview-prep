# Python for AI Infrastructure

AI infrastructure coding interviews often test practical Python: data processing, API design, concurrency, parsing logs, and evaluation utilities. You should write clean, testable code, not notebook-only scripts.

---

## Skills to practice

- Type hints
- Dataclasses / Pydantic-style models
- Error handling
- Generators and iterators
- JSON/CSV processing
- Async basics
- Unit tests
- CLI-friendly functions
- Metrics aggregation

---

## Problem 1: Token usage aggregator

Given request logs:

```python
logs = [
    {"tenant": "a", "input_tokens": 1000, "output_tokens": 300, "status": "ok"},
    {"tenant": "a", "input_tokens": 3000, "output_tokens": 800, "status": "timeout"},
    {"tenant": "b", "input_tokens": 500, "output_tokens": 120, "status": "ok"},
]
```

Write a function that returns per-tenant:

- request count
- total input tokens
- total output tokens
- timeout rate

### What interviewers look for

- Handles missing fields carefully
- Avoids division by zero
- Produces clean data structure
- Has simple tests

---

## Problem 2: Eval pass-rate calculator

Given eval records with scenario type and pass/fail, compute pass rate by category.

Edge cases:

- Empty category
- Unknown status
- Weighted critical failures

---

## Problem 3: Prompt budget checker

Given system prompt, retrieved chunks, and conversation history, enforce a maximum token budget using approximate token counts.

Expected behavior:

1. Keep system prompt.
2. Keep latest user message.
3. Drop or summarize older history.
4. Keep top-ranked retrieved chunks until budget is reached.

---

## Problem 4: Tool-call schema validator

Given a tool schema and model-generated arguments, validate required fields and types.

Example failure categories:

- missing_required_field
- wrong_type
- unknown_field
- invalid_enum

---

## Problem 5: Retry with backoff

Implement retry logic for a tool call.

Requirements:

- Retry only transient errors
- Exponential backoff
- Max attempts
- Preserve final error
- Optional idempotency key for write operations

---

## Strong coding answer style

When explaining code, say:

> I would keep the function deterministic and easy to test. I would separate parsing, validation, aggregation, and formatting. For production, I would add structured error categories so bad records do not silently corrupt metrics.

---

## Practice target

Complete at least 10 small Python utilities like these. AI infrastructure coding often rewards practical reliability more than clever algorithms.
