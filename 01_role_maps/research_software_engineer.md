# Role Map: Research Software Engineer

A Research Software Engineer is a software engineer who works close to researchers. The role usually requires strong engineering judgment, fast experimentation, and the ability to build tools that make research faster and more reliable.

This role sits between production software engineering and research engineering.

---

## What the role is about

A Research Software Engineer often builds:

- Experiment infrastructure
- Training and evaluation tooling
- Data processing pipelines
- Research dashboards
- Reproducible experiment frameworks
- Internal libraries
- Simulation or benchmark environments
- Model-analysis tools

The core question is:

> Can you help researchers move faster without creating fragile systems?

---

## Key signals

| Signal | What it means |
|---|---|
| Engineering depth | You can build maintainable systems, not one-off scripts |
| Research empathy | You understand experiments, iteration, uncertainty, and changing requirements |
| Reproducibility | You care about seeds, configs, datasets, metrics, and run records |
| Tooling mindset | You build tools that other researchers and engineers can use |
| Performance awareness | You understand bottlenecks in data, training, inference, or evaluation |

---

## Core preparation areas

### Software engineering

Prepare:

- Python design
- Type hints
- Testing
- API design
- CLI tools
- Config management
- Logging
- Error handling
- Packaging

### ML systems

Prepare:

- Dataset versioning
- Experiment tracking
- GPU/TPU utilization basics
- Distributed training concepts
- Evaluation pipelines
- Model checkpoints
- Reproducibility

### Research workflow

Prepare:

- How to turn vague research needs into tools
- How to support fast iteration
- How to avoid over-engineering
- How to write clear experiment records
- How to compare results honestly

---

## Example interview questions

1. How would you design an experiment tracking system for model training?
2. How would you make a research benchmark reproducible?
3. A researcher says last week’s run cannot be reproduced. How do you debug it?
4. How would you speed up a slow evaluation pipeline?
5. How would you design tooling for multi-agent experiments?

---

## Strong answer pattern

> I would start by identifying which parts of the research workflow need stability and which parts need flexibility. I would version configs, datasets, code, model checkpoints, and evaluation scripts. Each run should produce a structured record with git SHA, dependency versions, input dataset version, hyperparameters, metrics, artifacts, and failure logs. The goal is not only to run experiments faster, but to make results comparable and trustworthy.

---

## Common weak answer

> I would just write Python scripts and save results to a CSV.

This is weak because it does not address reproducibility, collaboration, failure recovery, or scaling.

---

## Public portfolio ideas

Build one of these:

- Mini experiment tracker
- Eval runner for RAG systems
- Dataset validation CLI
- Benchmark harness for LLM outputs
- Agent simulation framework
- Reproducible training/eval template

---

## Readiness checklist

You are ready when you can explain:

- Why reproducibility is hard in ML research
- How to design run records
- How to make evals repeatable
- How to profile slow Python pipelines
- How to balance quick research iteration with maintainable engineering
- How to communicate tradeoffs to researchers
