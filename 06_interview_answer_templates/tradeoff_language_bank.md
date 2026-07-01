# Tradeoff Language Bank

Use these phrases to sound clear, senior, and realistic in interviews.

---

## Latency vs quality

> Increasing context may improve answer quality, but it increases prefill latency and cost. I would first improve retrieval precision before blindly adding more tokens.

> A larger model might improve reasoning quality, but I would route only hard queries to it and keep simple queries on a faster model.

---

## Automation vs safety

> I would not fully automate high-risk actions at the beginning. I would start with recommendation mode, add human approval, and move to automation only after evals and production metrics show reliability.

> The model can propose an action, but deterministic policy checks should decide whether it is allowed.

---

## RAG vs fine-tuning

> I would use RAG when the knowledge changes frequently or requires citations. I would consider fine-tuning when I need consistent behavior, style, or domain-specific patterns that are not simply knowledge lookup.

---

## Speed vs correctness

> If the workflow is low-risk, we can optimize for speed and recover from mistakes. If the workflow is high-risk, correctness, auditability, and human review matter more than raw speed.

---

## Build vs buy

> I would buy commodity infrastructure where possible, but build the layers that encode our product-specific quality, evaluation, permissions, and workflow logic.

---

## Prototype vs production

> A prototype proves value. A production system needs permissions, evals, monitoring, rollback, data handling, and operational ownership.

---

## Cost vs user value

> I would track cost per successful task, not only cost per request. A cheaper request that fails more often may be more expensive at the workflow level.

---

## Retrieval precision vs recall

> Higher top-k can improve recall, but it can also pollute the prompt with irrelevant context. I would measure both retrieval recall and answer correctness.

---

## Caching vs freshness

> Caching reduces latency and cost, but it can create stale or unauthorized answers if invalidation and permissions are not handled carefully.

---

## Evaluation realism

> I would avoid a single aggregate eval score. I want failure categories: retrieval, citation, refusal, tool choice, tool arguments, latency, and cost.

---

## Incident communication

> I would communicate what we know, what we do not know, what mitigation is active, and when we will provide the next update. I would avoid claiming root cause before evidence supports it.
