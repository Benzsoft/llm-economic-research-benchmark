# Research design

## Question, mechanism and unit

Which LLM research workflow minimizes cost per verified financial answer at a prespecified quality level, after including abstention and human review assumptions?

LLMs substitute for some information-processing labor but create verification and correction costs. The cheapest model per token may not be cheapest per correct research output.

Unit: **Document-question-workflow-model run, with repeated runs grouped by task and issuer**.

Primary outcome: **Measured compute/API cost per verified correct answer, at a prespecified minimum accuracy and evidence-support threshold**.

Secondary outcomes: Coverage, numerical accuracy, unit/period correctness, citation support, latency and scenario-based total cost including review/correction labor.

## Testable hypotheses

- Retrieval plus deterministic calculation can shift the measured cost-quality frontier relative to direct free-text answers.
- Workflow rankings can change when review and error costs are included; the direction is not predetermined.

These are hypotheses, not findings. Register primary definitions and any confirmatory analysis before inspecting its final outcomes; label subsequent exploration separately.

## Estimation and design

- Create tasks covering fact extraction, year-over-year growth, margins and comparison of debt maturities. Derive numerical answers with Python from human-verified inputs; require cited evidence as well as arithmetic correctness.
- Evaluate each workflow on the same held-out tasks, randomize execution order and cache results. Use task/issuer-clustered paired bootstrap intervals; report repeated-run variability.
- Measure token and compute consumption with dated prices. Define cost per correct answer as total run cost divided by the number of verified correct answers; report undefined/infinite cost if there are no correct answers.
- For labor scenarios use total cost = API/compute cost + review hours times hourly rate + correction hours times hourly rate. Keep assumed hours separate from measured hours. Without human observations, report modeled break-even costs, not measured productivity gains.
- Vary accuracy constraints, abstention, model configuration, retrieval depth and assumed review costs. Freeze test tasks before prompt tuning and consider prospectively collected filings to reduce training-contamination risk.

## Comparison designs

- Deterministic structured-fact lookup plus Python arithmetic
- TF-IDF retrieval plus a fixed answer template
- Direct LLM prompting
- Retrieval-augmented LLM
- LLM extraction plus deterministic calculation

Retain simple baselines even if an LLM performs worse. Report sample alignment and computational budgets for fair comparison. Correct arithmetic in Python; do not ask an LLM to invent missing economic observations or calculate the final regression.

## Contribution and novelty audit

An auditable cost-quality frontier and break-even analysis for financial research tasks. The contribution must include economically meaningful costs and quality constraints, not just an LLM leaderboard.

Before implementation, review at least 10 closely related papers and record their question, data, method, identification, result and limitations in a literature matrix. The sources in [SOURCES.md](SOURCES.md) are starting points, not an exhaustive review or certification of novelty. Identify the specific difference in economic question or validated measurement, not simply the use of a newer model.

## Validity threats

- A task benchmark cannot establish causal productivity effects on human workers.
- Self-reported LLM confidence and LLM-only grading are not reliable gold standards.
- Model prices, serving hardware and versions change; record evaluation dates and configurations.
- Historical filings may be in model training data; a time split alone does not eliminate memorization.

Separate model-measurement error from economic sampling uncertainty. Use a probability validation subsample or explicitly weighted validation design when estimating population error; rare-class enrichment alone is not representative. Propagate uncertainty through aggregation and analysis where practical and report human-only sensitivity results.

For historical forecasting, document the model's training cutoff and the public availability of every feature. A chronological train/test split is necessary but does not eliminate knowledge already present in model weights. A frozen-model prospective evaluation is the strongest practical fallback when training data are unknown.

## Paper outline

Working title: **The Cost of a Correct Answer: LLM Workflows in Financial Research Production**

1. Introduction: economic problem, mechanism, contribution and scope.
2. Related work: closest economics and text-as-data papers, including differences from this design.
3. Data: sampling, source coverage, joins, timing, exclusions and access.
4. LLM measurement: taxonomy, prompts, model versions, human validation, cost and errors.
5. Empirical strategy: estimand, assumptions, baselines and uncertainty.
6. Results: primary outcome, comparison methods, economic magnitude and null findings when applicable.
7. Robustness: prompt/model sensitivity, missingness, alternative definitions and leakage checks.
8. Discussion: economic interpretation, limits, generalizability and next research steps.
9. Reproducibility appendix: code version, manifests, configurations, data dictionary and annotation rubric.

## Planned tables and figures

- Sample-flow and coverage table, including missing/abstained observations.
- Human-label agreement and LLM confusion/extraction-error table.
- Baseline-versus-LLM comparison with confidence intervals.
- Primary economic result and sensitivity figure.
- Cost/coverage and model/prompt robustness appendix.

No results exist yet. Choose the target journal or workshop only after evaluating the contribution; do not imply that a general software demo is already a scientific paper.
