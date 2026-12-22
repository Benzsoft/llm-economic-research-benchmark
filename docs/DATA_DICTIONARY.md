# Data dictionary and provenance

This is a planned schema; field names may be refined after the pilot. Record all changes in a versioned migration note.

## Analysis unit

Document-question-workflow-model run, with repeated runs grouped by task and issuer.

## Project fields

| Field | Type | Definition / constraint |
| --- | --- | --- |
| task_id | string | Stable issuer-document-question key |
| issuer_id | string | Grouping and split unit |
| task_type | enum | fact / growth / margin / maturity_comparison |
| gold_answer | decimal or string | Human-verified answer; never produced solely by the tested LLM |
| gold_unit | string | Currency, percentage or other unit |
| workflow | enum | deterministic / direct / retrieval / structured_calculation |
| supported_correct | boolean | Answer and evidence both pass |
| input_tokens | integer | Measured usage |
| output_tokens | integer | Measured usage |
| observed_cost_usd | decimal | Dated API/compute cost |
| review_minutes_assumed | nullable float | Scenario assumption; not measured labor time |

## Common source/annotation fields

| Field | Type | Meaning |
| --- | --- | --- |
| source_id | string | Stable source record identity, independent of local path |
| source_url | URI | Exact public source or authorized data endpoint |
| available_at | UTC datetime or explicit unknown | When the information became publicly available; not download time |
| downloaded_at | UTC datetime | Acquisition timestamp |
| source_version | string | Filing accession, database release or archive version |
| content_checksum | string | Integrity identifier for the stored snapshot |
| passage_id | string | Source and deterministic passage locator |
| start_offset / end_offset | integer | Offsets into the preserved source representation |
| label | enum | Task label or explicit abstention |
| evidence | list | Source ID, passage ID and exact supporting quotation |
| attributes | object | Project-specific extracted terms defined above; version and validate before production |
| model_id / model_revision | string | Actual model and immutable revision when available |
| prompt_version | string | Versioned prompt identifier |
| run_id | string | Execution configuration and manifest identifier |
| review_status | enum | unreviewed / accepted / corrected / rejected |

## Storage conventions

- Raw snapshots: local `data/raw/`, immutable and excluded from Git.
- Intermediate tables: local `data/interim/`, typed Parquet with schema version.
- Analysis tables: local `data/processed/`, frozen manifest and explicit primary key.
- Model-response cache: local `data/cache/`, configuration/model-version aware, excluded from Git.
- Outputs: local `outputs/`, reproducible tables, figures and run manifests; publish only reviewed artifacts.
- Human reference labels: separate development/test splits with an adjudication ledger; publish only when source terms permit.

## Join and missingness rules

Identifiers are strings, with no silent removal of leading zeros. Specify whether each join is one-to-one, one-to-many or many-to-one and report unmatched rows. Null means unknown/missing; false and zero are observed values. Absence of a disclosure is not automatically absence of the economic condition. Keep `abstain`, `not_applicable`, `parse_failure` and `source_unavailable` distinguishable in quality reports.

Dates use ISO 8601 and explicit time zones. Store original and normalized monetary/rate units together. Preserve original publication versions; a later amendment cannot retroactively supply a historical predictor. Never merge current labels into historical outcomes without a defensible availability date.

## Data sources

| Source | Access / limitations |
| --- | --- |
| [SEC annual reports](https://www.sec.gov/search-filings) | Public reports provide realistic multi-period financial tasks. Retain document and filing dates. |
| [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets) | Structured facts help verify numerical answers; reconcile with the actual filing and account for units and restatements. |

Public availability does not automatically grant unrestricted redistribution. Publish download manifests, allowed small examples and derived measurements as permitted by each source. Use synthetic fixtures only for functional tests and mark them explicitly as synthetic.
