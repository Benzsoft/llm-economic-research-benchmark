# Evaluation protocol

## Reference sample

All 120 pilot tasks need human-verified answers; independently verify at least 40 including every task type. The production benchmark should double-check all test answers. Exclude ambiguous questions before opening the test set, and log exclusions.

Use training/development annotations for prompt design, a separate calibration set for thresholds and a final held-out test set for reporting. Split by the relevant entity/document group so near-duplicate passages or records do not appear on both sides. Keep human annotators blind to downstream outcomes where those outcomes could influence labels.

## Baselines

- Deterministic structured-fact lookup plus Python arithmetic
- TF-IDF retrieval plus a fixed answer template
- Direct LLM prompting
- Retrieval-augmented LLM
- LLM extraction plus deterministic calculation

## Primary evaluation measures

- Numerical correctness with prespecified absolute/relative tolerance
- Evidence-support precision and answer coverage
- Cost per correct answer and constrained Pareto frontier
- Latency distribution and robustness to review-cost assumptions

Report sample sizes and uncertainty, not only a headline score. Evaluate the entire pipeline: retrieval/candidate generation, parsing, labeling, linking and downstream economics. A high label score on already-perfect passages does not establish end-to-end performance.

## Proposed quality targets

These are engineering targets, not achieved results or publication guarantees. Freeze or revise them using development data only, then report final results honestly.

| Check | Initial target / decision rule |
| --- | --- |
| Schema validity | 100% of accepted annotations pass the schema; malformed outputs are logged as failures |
| Evidence location | 100% of accepted quotations can be located in preserved source passages |
| Evidence support | At least 95% support precision on an independently reviewed sample, with interval and sample size |
| Classification | Target macro-F1 of at least 0.80; always report every class and the abstention/coverage trade-off |
| Numeric/date extraction | Target at least 95% correct among evaluated fields under prespecified tolerances; report missingness separately |
| Economic result | No minimum sign, effect size, significance or predictive improvement; report null/negative results |
| Reproducibility | Frozen data/configuration reproduce deterministic outputs; saved LLM outputs reproduce the published analysis |

Targets must be adapted when a metric is not applicable (for example pair-resolution rather than numerical extraction). Do not present selectively applicable targets as all passed.

## Error analysis and robustness

- Audit hard negatives, negation, uncertain statements, changed units, repeated reporting and unsupported labels.
- Compare at least two model configurations and two prompt variants after freezing the labeling rubric; predefine which is primary.
- Run an LLM-removed ablation and compare incremental economic value against increased cost.
- Report abstentions, failed requests, unknown labels and missing sources in all denominators.
- Estimate uncertainty at the economic sampling unit; thousands of passages from ten firms are not thousands of independent firms.
- Propagate annotation/matching uncertainty into substantive conclusions with resampling, sensitivity bounds or a documented correction strategy.
- Check both feature availability and model-pretraining contamination. Model self-reported confidence is not a calibrated probability.

## Feasibility decision

Run 20 audited tasks without a paid model first. Proceed to API experiments only after answer provenance, unit normalization and usage accounting work. Set a user-controlled spending cap; this specification authorizes no paid execution.

When a target fails, retain the evidence, narrow the claim and document the next collection or validation step. Never relabel synthetic results as empirical findings or suppress an unfavorable baseline.
