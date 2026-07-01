# Weak vs Strong Answers

This file gives examples of how to turn shallow AI interview answers into senior-level engineering answers.

---

## Example 1: “How would you reduce LLM latency?”

### Weak answer

> I would use a faster model and add caching.

### Why weak

It is not wrong, but it is incomplete. It does not isolate the latency source.

### Strong answer

> I would first break latency into queue time, retrieval/context assembly, prefill, decode, tool-call latency, and network time. Then I would inspect p95 and p99, not only averages. If input tokens increased, I would reduce prompt/context length. If decode is slow, I would check output length and model choice. If retrieval is slow, I would tune index/filtering or cache results. I would also use streaming to improve perceived latency, and set rollback thresholds for prompt/model changes that increase p99.

---

## Example 2: “How would you improve RAG quality?”

### Weak answer

> I would use a better embedding model and vector database.

### Strong answer

> I would evaluate retrieval and generation separately. For retrieval, I would measure recall@k, empty result rate, metadata-filter correctness, and reranker quality. I would inspect failed examples to see whether the right documents were missing, ranked too low, stale, or blocked by filters. For generation, I would check whether the model used retrieved context faithfully and whether citations support claims. Fixes may include chunking changes, hybrid search, reranking, better metadata, index freshness, and citation validation.

---

## Example 3: “How would you design an eval system?”

### Weak answer

> I would ask another LLM to judge answers.

### Strong answer

> I would build an eval pipeline with versioned scenarios, golden datasets, prompt/model/index/tool version tracking, automated checks, and human review for ambiguous or high-risk cases. I would separate correctness, retrieval quality, citation support, refusal behavior, tool-call accuracy, latency, and cost. The eval report would feed a launch gate so regressions block deployment. Production incidents would become new regression cases.

---

## Example 4: “How would you debug hallucinations?”

### Weak answer

> I would improve the prompt.

### Strong answer

> I would first classify the hallucination. Did retrieval return wrong or stale context? Did the model ignore correct context? Did the answer include unsupported claims? Did a prompt/model change make the model more verbose? I would inspect request traces: prompt version, model version, index version, retrieved docs, citations, and user feedback. Mitigation might be stricter citation validation, lower confidence escalation, index rollback, or prompt changes. Then I would add eval cases for the failure category.

---

## Example 5: “How would you make an AI agent safe?”

### Weak answer

> I would tell the model not to do unsafe things.

### Strong answer

> I would not rely only on prompt instructions. I would place a deterministic policy layer between model decisions and tool execution. The agent can propose a tool call, but schemas, permissions, risk level, and approval requirements are validated before execution. High-risk actions require human approval. Write actions use idempotency keys. Every action is traced and auditable. I would evaluate tool choice and argument correctness separately.

---

## Pattern to remember

A strong answer usually includes:

```text
clarify → decompose → measure → isolate → mitigate → prevent recurrence
```

A weak answer usually jumps directly to a tool.
