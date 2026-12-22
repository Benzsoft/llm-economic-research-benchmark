# Implementation roadmap

All milestones below are **planned**, not completed. Estimated pilot effort: 4-6 weeks for a benchmark pilot; more time is required for prospective evaluation or human experiments.

| Stage | Work | Exit artifact |
| --- | --- | --- |
| 0. Literature and estimand | Review closest papers; fix question, primary outcome, population and novelty claim | Literature matrix and dated analysis plan |
| 1. Data feasibility | Write and independently verify 20 financial questions from five filings, including deliberately unanswerable cases. | Small source manifest, coverage table and manual reconciliation |
| 2. Vertical slice | Implement parsing, identities and one end-to-end non-LLM baseline | Reproducible pilot table with tested joins and units |
| 3. Annotation | Write rubric, build human reference labels and adjudicate disagreement | Versioned development/calibration/test labels |
| 4. LLM integration | Implement schema validation, evidence, cache, model/version logs and budgets | Extraction benchmark with costs and failures |
| 5. Economic analysis | Run prespecified baselines and primary analysis with uncertainty | Tables, figures, sensitivity and limitations |
| 6. Inspection and paper | Build read-only evidence app, write paper and audit reproduction | Research demo, manuscript and reproduction release |

## Blocking gate

Run 20 audited tasks without a paid model first. Proceed to API experiments only after answer provenance, unit normalization and usage accounting work. Set a user-controlled spending cap; this specification authorizes no paid execution.

## Definition of done for the MVP

- Real permissible data have been collected and reconciled.
- LLM measurements have independent human evaluation and simple baselines.
- Python produces the primary outcome analysis and uncertainty from frozen inputs.
- Source-level inspection works for sampled results.
- A research report states what is and is not supported.

## Definition of done for a paper submission

- A documented literature comparison establishes a specific contribution.
- Data coverage and statistical precision support the claim.
- Robustness and leakage checks survive review.
- Code/data access and licensing are documented.
- The manuscript contains actual reproducible results; journal acceptance is never guaranteed.

## Costs and dependencies

Public data eliminate a mandatory commercial-data subscription, not all project costs. Human annotation, compute, storage and optional APIs require budgeting. Use a 20-example smoke run to estimate token usage before choosing a paid budget. No paid run or human recruitment is part of this repository setup. Optional local models require separate hardware/license evaluation; do not assume GPU access.
