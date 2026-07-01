# Concurrency Practice for AI Infrastructure

Concurrency shows up in AI infrastructure through batch inference, parallel retrieval, tool calls, ingestion workers, eval runners, and streaming APIs.

---

## Concepts to know

- Threads vs async
- Futures/tasks
- Queues
- Backpressure
- Timeouts
- Cancellation
- Rate limits
- Race conditions
- Idempotency
- Worker pools

---

## Problem 1: Parallel tool calls with timeout

Given multiple read-only tools, call them in parallel and return partial results if some time out.

Requirements:

- Per-tool timeout
- Overall timeout
- Preserve error status
- Do not fail entire request when optional tool fails

---

## Problem 2: Ingestion worker pool

Build a worker pool that processes document chunks and generates embeddings.

Requirements:

- Bounded queue
- Retry transient failures
- Dead-letter permanent failures
- Track success/failure metrics

---

## Problem 3: Concurrent eval runner

Run 1,000 eval scenarios with max concurrency 20.

Requirements:

- Preserve result order or scenario IDs
- Rate-limit model calls
- Retry transient errors
- Record latency per scenario

---

## Problem 4: Streaming response cancellation

A user closes the browser while tokens are streaming.

Explain:

- How cancellation propagates
- Whether model inference can be stopped
- How billing/metrics are recorded
- What cleanup is needed

---

## Problem 5: Race condition in index updates

Two ingestion jobs update the same document version out of order.

Design logic to prevent older versions from overwriting newer indexed content.

---

## Strong explanation pattern

> I would bound concurrency to protect downstream systems. I would distinguish transient and permanent failures, use timeouts, preserve partial results when safe, and emit metrics for queue depth, processing latency, retry count, and dead-letter count.

---

## Red flags

- Unbounded parallel calls
- Infinite retries
- No timeout
- No cancellation handling
- No backpressure
- No idempotency for writes
