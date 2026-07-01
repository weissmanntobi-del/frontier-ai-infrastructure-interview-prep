# Scorecard: Research Engineering / Research Software Engineering

Use this scorecard for research engineering and RSE-style interviews.

---

## Scoring table

| Area | 1 | 3 | 5 |
|---|---|---|---|
| Research empathy | Treats research like normal CRUD | Understands iteration | Designs for fast, changing experiments |
| Software quality | Script-only | Basic structure | Clean APIs, tests, configs, packaging |
| Reproducibility | Ignored | Some versioning | Tracks code, data, configs, seeds, artifacts |
| ML systems depth | Generic | Some ML terms | Understands evals, training/inference, bottlenecks |
| Tooling design | One-off scripts | Useful tool | Reusable platform/tool with clear abstractions |
| Performance | Ignored | Basic profiling | Identifies data/compute/I/O bottlenecks |
| Collaboration | Solo mindset | Some communication | Works well with researchers and product/infra teams |
| Experimental rigor | Vibes | Some metrics | Clear comparisons, baselines, and failure analysis |

---

## Strong answer ingredients

- Version everything important
- Make experiments reproducible
- Build tools, not fragile scripts
- Support fast iteration
- Avoid over-engineering too early
- Profile before optimizing
- Create useful run records
- Communicate uncertainty clearly

---

## Eval run record checklist

A good research/eval system stores:

- git SHA
- dependency versions
- dataset version
- model checkpoint
- prompt/config version
- random seed
- hardware/runtime environment
- metrics
- artifacts
- logs
- failure categories

---

## Red flags

- No tests
- No config/version tracking
- Cannot reproduce results
- Manual result copying
- No baseline comparison
- Over-engineered platform before understanding workflow
- No concern for researcher usability
