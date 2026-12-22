# The Economics of LLM-Assisted Financial Research

**Python research specification | Applied microeconomics / economics of AI / research methods | Project 3 of 7**

> Status: research design and implementation requirements only. The data pipeline, LLM integrations, dashboard and empirical analyses are **not implemented yet**. No findings, performance scores, trained models or publication claims are asserted.

## Research question

Which LLM research workflow minimizes cost per verified financial answer at a prespecified quality level, after including abstention and human review assumptions?

**Economic mechanism:** LLMs substitute for some information-processing labor but create verification and correction costs. The cheapest model per token may not be cheapest per correct research output.

## Review and internship relevance

Replace the participant-dependent help-desk experiment with an immediately buildable benchmark on public financial documents. It studies the cost-quality frontier of research production. This is a methods-oriented fit; Projects 1 and 5 are more direct matches to the internship tracks. A human-worker productivity experiment remains an optional later extension, not an MVP dependency.

This project is designed to demonstrate large-dataset preparation, LLM-based text measurement, Python analysis and scientific writing. The current scope is primarily US public data; it does not claim global representativeness. A cross-country extension would require comparable data and a revised design.

## What the LLM contributes

Extract and answer economically meaningful questions from annual-report evidence using direct prompting, retrieval-augmented prompting and structured extraction with deterministic Python calculations.

**Candidate paper contribution:** An auditable cost-quality frontier and break-even analysis for financial research tasks. The contribution must include economically meaningful costs and quality constraints, not just an LLM leaderboard.

**Working paper title:** *The Cost of a Correct Answer: LLM Workflows in Financial Research Production*

## Feasible starting scope

Pilot 120 manually verified tasks from 20 issuer annual reports across three sectors. Separate issuers into development and held-out evaluation groups. Start with three workflow types and two model configurations under an explicit call budget.

- **Unit of analysis:** Document-question-workflow-model run, with repeated runs grouped by task and issuer.
- **Primary outcome:** Measured compute/API cost per verified correct answer, at a prespecified minimum accuracy and evidence-support threshold.
- **Secondary outcomes:** Coverage, numerical accuracy, unit/period correctness, citation support, latency and scenario-based total cost including review/correction labor.
- **Estimated effort:** 4-6 weeks for a benchmark pilot; more time is required for prospective evaluation or human experiments.
- **First implementation task:** Write and independently verify 20 financial questions from five filings, including deliberately unanswerable cases.

## Data

| Source | Access / limitations |
| --- | --- |
| [SEC annual reports](https://www.sec.gov/search-filings) | Public reports provide realistic multi-period financial tasks. Retain document and filing dates. |
| [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets) | Structured facts help verify numerical answers; reconcile with the actual filing and account for units and restatements. |

Public sources have been identified, but dataset coverage and a working end-to-end download have not yet been audited in this repository. No restricted administrative dataset or paid commercial database is assumed for the MVP. Human annotation and compute still have costs.

## Planned Python workflow

```mermaid
flowchart TD
    A["Source snapshots"] --> B["Clean and link records"]
    B --> C["LLM extraction with evidence"]
    C --> D["Human validation"]
    D --> E["Economic analysis"]
    E --> F["Tables, paper and inspection app"]
```

| Layer | Python tools | Purpose |
| --- | --- | --- |
| Acquisition and parsing | httpx, BeautifulSoup, lxml, pdfplumber | Cached source collection and document parsing |
| Data | pandas, PyArrow, DuckDB | Tables, joins, Parquet storage and local analytical queries |
| LLM integration | httpx, Pydantic; optional Transformers | Provider-neutral inference and structured outputs |
| Retrieval | scikit-learn; optional Sentence Transformers | Keyword/TF-IDF baseline and embedding comparison |
| Economics and evaluation | NumPy, SciPy, statsmodels, scikit-learn | Estimation, uncertainty and project-specific analysis |
| Reporting | matplotlib, Streamlit | Reproducible figures and evidence inspection |

Python 3.11 or 3.12 is the initial target. A laptop with roughly 16 GB RAM is a reasonable pilot starting point when inference is hosted and files are processed in chunks; this is a planning estimate, not a benchmark. Local large-model inference has model-specific memory/GPU requirements. No model training from scratch is required.

## Repository contents

| File | Purpose |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional requirements, acceptance criteria, scope and constraints |
| [docs/RESEARCH_DESIGN.md](docs/RESEARCH_DESIGN.md) | Hypotheses, estimands, methods, validity threats and paper outline |
| [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) | Planned schemas, units, identities and provenance |
| [docs/EVALUATION.md](docs/EVALUATION.md) | Gold-standard annotation, baselines and evaluation protocol |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Milestones and go/no-go criteria |
| [docs/SOURCES.md](docs/SOURCES.md) | Data, methods literature and Python documentation |
| [prompts/extract.md](prompts/extract.md) | Draft evidence-grounded task prompt |
| [schemas/annotation.schema.json](schemas/annotation.schema.json) | Common annotation interchange schema |
| [configs/pilot.json](configs/pilot.json) | Pilot settings; configuration specification, not an executable runner |
| [requirements.txt](requirements.txt) | Proposed base Python dependencies |
| [requirements-llm.txt](requirements-llm.txt) | Optional local-model and embedding dependencies |
| [.env.example](.env.example) | Empty credential/configuration placeholders |

## Preparing a development environment

```bash
git clone https://github.com/Benzsoft/llm-economic-research-benchmark.git
cd llm-economic-research-benchmark
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. Optional local models/embeddings use `python -m pip install -r requirements-llm.txt`; they can require substantial downloads. Dependencies are proposed ranges, not a tested lockfile. The commands above prepare an environment only; no application or analysis command exists yet. Implementation should begin with [the roadmap](docs/ROADMAP.md).

## Evaluation and limits

- Numerical correctness with prespecified absolute/relative tolerance
- Evidence-support precision and answer coverage
- Cost per correct answer and constrained Pareto frontier
- Latency distribution and robustness to review-cost assumptions

**Feasibility gate:** Run 20 audited tasks without a paid model first. Proceed to API experiments only after answer provenance, unit normalization and usage accounting work. Set a user-controlled spending cap; this specification authorizes no paid execution.

- A task benchmark cannot establish causal productivity effects on human workers.
- Self-reported LLM confidence and LLM-only grading are not reliable gold standards.
- Model prices, serving hardware and versions change; record evaluation dates and configurations.
- Historical filings may be in model training data; a time split alone does not eliminate memorization.

Publication potential is conditional on a demonstrable contribution and honest evaluation. Negative/null results are valid; never tune the sample to force the proposed hypothesis. Data and source documents retain their original terms. No license grant is added in this initial specification; choose a code license before a software release.
