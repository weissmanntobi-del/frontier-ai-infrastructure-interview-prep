# Start Here

This repo helps you prepare for AI infrastructure and frontier AI engineering interviews in a structured way.

The mistake many candidates make is preparing randomly:

- one day LeetCode
- one day transformer theory
- one day vector databases
- one day reading company blogs
- one day watching agent videos

That creates scattered knowledge. Interviews require a clean story.

---

## Step 1: Pick your target role

Choose one primary path first.

| Path | Best for | Primary signal |
|---|---|---|
| Software Engineer, AI Infra | Backend/distributed systems engineers | Can build reliable AI-serving systems |
| Research Software Engineer | Strong software engineers close to research | Can turn research ideas into robust tools and experiments |
| Research Engineer | ML-heavy engineers | Can implement, scale, and evaluate frontier model experiments |
| Solutions Engineer / Applied AI Architect | Customer-facing technical engineers | Can map business problems to safe, useful AI systems |
| Forward Deployed Engineer | Builders who like ambiguous customer problems | Can ship AI workflows in messy real-world environments |

Do not try to sound like all five roles at once. Pick the role and prepare the matching signals.

---

## Step 2: Learn the core AI infrastructure loop

Every serious AI infrastructure system can be discussed using this loop:

```text
User request
  → routing / orchestration
  → retrieval or context assembly
  → model inference
  → tool calls / external actions
  → evaluation / guardrails
  → response delivery
  → observability feedback
```

For every component, know:

- What can fail?
- What metrics would reveal the failure?
- What logs/traces would you inspect?
- What rollback or mitigation would you use?
- What eval would prevent recurrence?

---

## Step 3: Practice with realistic prompts

Do not only practice “Design Twitter” or “Design URL shortener.” AI infrastructure interviews often use prompts like:

- Design an eval system for enterprise AI agents.
- Design a RAG assistant for regulated documents.
- Debug a sudden hallucination increase after a retrieval change.
- Design an LLM observability dashboard.
- Build a tool-calling agent that can safely execute customer workflows.

Use the `04_system_design_questions/` and `05_production_debugging_cases/` folders for this.

---

## Step 4: Use the 4-layer answer structure

For system design and debugging interviews, use this pattern:

```text
1. Clarify the goal and constraints
2. Decompose the system into layers
3. Identify bottlenecks and failure modes
4. Propose metrics, mitigations, and rollout plan
```

Weak candidates jump to tools. Strong candidates explain tradeoffs.

---

## Step 5: Score yourself honestly

After every mock answer, score yourself across:

- Problem framing
- Architecture depth
- Production reliability
- AI-specific failure modes
- Observability and debugging
- Security/privacy thinking
- Communication clarity

Use files in `08_scorecards/`.

---

## Minimum viable preparation plan

If you have only one weekend:

1. Read one role map.
2. Read `llm_inference_basics.md`.
3. Read `rag_system_design.md`.
4. Read `eval_systems.md`.
5. Practice one system design question.
6. Practice one production debugging case.
7. Score yourself.

If you cannot explain your own answer clearly in 5 minutes, you are not ready yet.

---

## What interviewers usually reward

They reward candidates who can say:

- “I would first isolate whether the regression is retrieval, generation, ranking, or data freshness.”
- “I would track p50, p95, and p99 separately because the average hides user pain.”
- “I would not launch this agent without offline evals, shadow testing, human review, and rollback criteria.”
- “I would instrument token usage and tool-call failure rate because cost and reliability are coupled.”
- “I would design tenant isolation and audit logs before connecting this to enterprise data.”

They do not reward candidates who only say:

- “Use LangChain.”
- “Use a vector database.”
- “Use GPT-4.”
- “Add monitoring.”
- “Fine-tune the model.”

---

## Final advice

Your goal is not to sound like an AI influencer.

Your goal is to sound like an engineer who can build, debug, measure, and safely operate AI systems in production.
