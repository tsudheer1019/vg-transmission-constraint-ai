# Victorian Transmission Constraint Intelligence Platform

A reproducible research platform built on public NEM data (2022–2026). It identifies Victoria-relevant transmission constraints, predicts whether a constraint will bind in the next five-minute dispatch interval, explains the drivers with SHAP, and supports planning investigation through a cited-evidence RAG and agent prototype.

It is a historical association and explainability study. It is not a power-flow simulator, an investment optimiser or an operational system, and it does not recommend investments or engineering solutions. Agent output uses investigation language only ("Investigate", "Assess", "Review", "Consider", "Evaluate").

Full plan: [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md). Target definition: [docs/target_definition.md](docs/target_definition.md).

## Status

| Phase | Status |
|---|---|
| 1. Repo, config, ingestion, MMSDM parser, staging | Run on real AEMO data (2022-01 to 2026-09). 622 files processed; 5 known-missing SPDREGIONCONSTRAINT months |
| 2. Validation framework, curated datasets, data quality report | Run on real data. Duplicate warnings were false alarms on true keys. Open caveats: 242 generation missing intervals (incl. ~20 h on 2025-09-30), 1,566,236 curate rejects (0.2%) |
| 3. Victoria constraint selection, catalogue, EDA outputs | Run on real data. 98,507 Victoria-relevant of 185,417 constraints. All four Victorian interconnectors confirmed in the factor data |
| 4. Weather ingestion, feature registry, leakage gate, modelling dataset | Run on real data. 253,914,206 rows, 86,161 constraints. Leakage tests pass. Weather on 28% of constraints (33-location crosswalk). 12,346 Victoria-relevant constraints have no dispatch observations and are out of scope |
| 5. Baselines, logistic regression, XGBoost grid, experiment log, model registry | Run on real data. Validation PR-AUC: XGBoost 0.9345, logistic 0.9210. Trained on a seeded 20M-row sample of the training split |
| 6. Test evaluation (one-time), event metrics, SHAP, ablation A–D | Run on real data. Test PR-AUC: XGBoost 0.9380, logistic 0.9244. The test split was read twice (a crashed run and a recorded forced rerun) |
| 7. Historical planning findings, dissertation tables, figures, manifest | Run on real data. 298 findings and 15 manifest rows |
| 8. RAG knowledge base, `search_knowledge_base` with citations | Run on real data. 8 documents, 7,612 chunks. Three documents with incomplete dates are excluded |
| 9. Agent: six tools, planning workflow, safety boundary, audit log, replaceable LLM | Tests pass (52 agent and RAG tests). The default summary is offline |
| 10. Master pipeline, reproducibility checks, README | Every stage runs individually on real data. A single end-to-end run from scratch has NOT been done |

Test suite: `pytest` (synthetic-data tests for each stage).

---

## 1. Research problem

Transmission constraints limit how much power can flow across the network. When a constraint binds, dispatch is restricted and the marginal value of the constraint is non-zero. This project asks three questions using public historical data:

1. Which constraints affect Victoria, and how often do they bind?
2. Can the binding state of a constraint in the next five-minute interval be predicted from information known at the time?
3. Which drivers (demand, generation, weather, recent binding history) are associated with binding, and does the model rely on them in a way that is consistent with the power-system explanation?

Target: `is_binding = marginal_value <> 0` at the dispatch interval, with the prediction made at cutoff `t − 5 min` (see `docs/target_definition.md`).

## 2. Architecture

```
AEMO MMSDM archive ──► download (raw ZIP, immutable, SHA-256 manifest)
                    ──► staging (Parquet per dataset, partitioned year=/month=)
                    ──► validation + curated layer (constraint master/outcomes/factors,
                        DUID master, demand, generation, data quality report)
                    ──► constraint selection (Victoria-relevant catalogue) + EDA tables
Open-Meteo ERA5 ────► weather hourly (available 1 h after the hour)
                    ──► feature registry + leakage gate ──► modelling dataset (train/validation/test)
                    ──► baselines, logistic regression, XGBoost grid ──► experiment log, model registry
                    ──► one-time test evaluation, event metrics, SHAP, ablation A–D
                    ──► planning findings, dissertation tables and figures (with manifest)
Documents (PDF/MD/TXT) ──► chunks with citation metadata ──► search_knowledge_base
Agent (src/agent): tools over all of the above ──► planning-support response + audit log
```

Code layout:

| Path | Purpose |
|---|---|
| `src/ingestion` | Download, retries, SHA-256, manifest |
| `src/transformation` | MMSDM parser, staging, curated builders, as-of joins, constraint selection |
| `src/validation` | Checks and data quality report |
| `src/weather` | Open-Meteo ETL and crosswalk |
| `src/features` | Feature registry, leakage gate, modelling dataset |
| `src/modelling` | Baselines, models, tracking, evaluation, events, SHAP |
| `src/analytics` | EDA automation |
| `src/planning` | Association analysis, findings, dissertation outputs |
| `src/rag` | Chunking, ingestion, embeddings, index, search |
| `src/agent` | Tools, workflow, safety, LLM provider, audit, CLI |
| `run_pipeline.py` | Master pipeline with stages and run reports |
| `config/` | All dates, paths, thresholds and parameters |
| `tests/` | Unit, integration, leakage and reproducibility tests |

## 3. Public data sources

- **AEMO NEM market data (MMSDM archive).** Dispatch constraint, dispatch load, SCADA, unit details, regional demand (DISPATCHREGIONSUM TOTALDEMAND) and related tables. Base URL and file naming are in `config/datasets.yaml`. File naming changed for releases from 2024-08 (`PUBLIC_ARCHIVE#TABLE#FILE01#YYYYMM010000.zip`, URL-encoded as `%23`); both layouts are configured by effective date. Checked against the live archive for 2022-01 to 2026-09.
- **Open-Meteo historical weather (ERA5 archive).** Hourly temperature, wind, radiation and precipitation at crosswalk locations. The endpoint is in `config/config.yaml` under `weather`.
- **Documents for the knowledge base.** Public AEMO constraint and MMS data-model documentation, and selected transmission-planning documents. These are supplied by the user with verified source URLs (see section 10).

No secrets are stored in the repository. See section 5 for environment variables.

## 4. Installation

Python 3.11 or later is recommended.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest
```

## 5. Configuration

All dates, URLs, paths and parameters live in `config/`. Nothing is hard-coded in the source.

| File | Contents |
|---|---|
| `config/config.yaml` | Study period, region, splits (train 2022–2024, validation 2025, test 2026), paths, logging, weather settings |
| `config/datasets.yaml` | AEMO base URL, filename templates, required and optional datasets |
| `config/features.yaml` | Feature registry: group, information lag, allowed flag. Prohibited columns are listed explicitly |
| `config/selection.yaml` | Victoria selection criteria (region, connection points, DUIDs, interconnectors) |
| `config/model.yaml` | Target, logistic regression and XGBoost parameters, grid, ablation groups, risk thresholds (placeholders) |
| `config/planning.yaml` | Descriptive screening thresholds and the allowed/forbidden language lists |
| `config/rag.yaml` | Document rules, chunk sizes, index location, retrieval settings |
| `config/agent.yaml` | Agent preferences, confidence rules, LLM provider, audit path |

Environment variables (see `.env.example`). They are only needed for the optional OpenAI-compatible LLM:

| Variable | Purpose |
|---|---|
| `AGENT_LLM_BASE_URL` | Base URL of an OpenAI-compatible endpoint |
| `AGENT_LLM_MODEL` | Model or deployment name |
| `AGENT_LLM_API_KEY` | API key. Never commit it |
| `CONFIG_PATH` | Optional override for the main config file |
| `LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |

## 6. Data download

```bash
python -m src.ingestion.download --dataset DISPATCHCONSTRAINT --year 2024 --month 7
```

Raw ZIPs land in `data/raw/aemo/<DATASET>/year=YYYY/month=MM/` and are never modified. Each download is recorded in `metadata/source_manifest.csv` with its SHA-256. A file that does not validate as a ZIP is not kept as a valid raw file. Downloads retry with backoff, and a failed required dataset stops the pipeline.

## 7. Pipeline execution

```bash
python run_pipeline.py                          # all stages in order
python run_pipeline.py --stage curate --stage features
python run_pipeline.py --list                   # stage names in order
```

Stages, in order: `download`, `staging`, `curate`, `features`, `train`, `evaluate`, `outputs`, `rag`.

- The run stops at the first failed stage. Later stages are recorded as `NOT_RUN`.
- A failed stage writes `results/exception_reports/<stage>_<timestamp>.txt` with the full traceback.
- Every run writes `results/pipeline_runs/run_<timestamp>.json` with each stage's status, duration and detail.
- A stage that cannot run for a known reason (for example, the test evaluation already exists) is reported as `SKIPPED` with the reason.

Individual stages can also be run directly, for example `python -m src.transformation.build_curated`.

Data quality: `results/data_quality_report.csv` (spec 74) is written by `build_curated`. Missing intervals are reported and never filled.

## 8. Model training

```bash
python -m src.modelling.train
```

Trains the baselines (historical frequency, previous interval), logistic regression and an XGBoost grid, using the train split. The grid is selected by validation PR-AUC. Only the validation split is used for selection. Outputs: `results/metrics/experiments.csv`, calibration tables, logistic odds ratios, XGBoost gain importance, models in `models/*.joblib` and `models/model_registry.json` (status `VALIDATION_ONLY`).

## 9. Evaluation

```bash
python -m src.modelling.evaluate      # 2026 test split, ONE TIME
python -m src.planning.build_outputs  # dissertation tables, figures and planning findings
```

- The first evaluation writes `results/metrics/test_evaluation.json` before it reads the test split, and marks it complete when it finishes. Later runs are refused unless `--rerun` is passed, and every forced rerun is recorded.
- Each rerun spends part of the held-out test set, so do not iterate on test results.
- Thresholds are chosen on validation. Event definitions in `src/modelling/events.py` are fixed before the test run.
- Outputs include PR-AUC, ROC-AUC, precision, recall, F1, Brier score, calibration, event-level detection and false-event rates, warning lead time, SHAP plots, and ablation groups A–D.
- Dissertation tables and figures are listed in `results/planning_insights/outputs_manifest.csv`. Missing inputs are recorded as `SKIPPED`, not filled in.

## 10. Agent execution

Knowledge base (documents only, never numeric time series):

```bash
# 1. Put the documents in data/raw/documents/
# 2. List each one in metadata/rag_documents.csv: document_id, title, source,
#    source_url (https), publication_date (YYYY-MM-DD), local_file
python -m src.rag.build_index
```

Planning-support agent:

```bash
python -m src.agent.run --question "What should planners investigate about C1?" \
    --constraints C1 --start 2024-01-01 --end 2024-12-31 --timestamp 2024-06-01T10:05
```

- Output follows the spec 63 structure: issue, historical evidence, predicted risk, drivers, supporting documents, recommended investigations, limitations.
- Each recommendation cites evidence IDs. Responses that fail the safety checks are not returned, and the refusal is logged.
- Predictions for the 2026 test window are refused until the one-time evaluation has completed.
- Every call is appended to `results/agent_audit/audit.jsonl`.
- The default summary is offline. To use an OpenAI-compatible endpoint, set the environment variables in section 5 and `llm.provider: openai_compatible` in `config/agent.yaml`. The model writes only a short summary, which is checked for forbidden wording and length. If it fails, the template summary is used and the reason is logged.

## 11. Reproducibility

- **Determinism.** Chunk IDs, experiment IDs and output tables are deterministic. Tests check that the modelling dataset and EDA tables are identical across two runs, and that the pipeline stops and reports correctly on failure.
- **Immutable inputs.** Raw files are never modified. Writes are atomic (temporary file, then replace).
- **Provenance.** The source manifest records SHA-256 for each download. The RAG index manifest records a SHA-256 for each document. Model registry entries record status and artifact paths. The audit log records each agent call.
- **Configuration, not code.** Dates, URLs, thresholds and paths are in `config/`.
- **Leakage gate.** A mandatory test fails if any feature timestamp is later than the cutoff `t − horizon`. The gate was checked with a deliberately planted leak.
- **Held-out split.** The 2026 test split is not used before the one-time evaluation. Historical statistics (Phase 7) include 2026 because they are descriptive and fit nothing.
- **Environment.** Pin versions with `requirements.txt` in a fresh virtual environment.
- **Full reproduction from scratch** is `python run_pipeline.py` on a machine with network access to the AEMO archive and Open-Meteo. This has not yet been run end-to-end on the real archive.

## 12. Known limitations

- **Real data partly verified.** Per-table file availability is confirmed for 2022-01 to 2026-09 for the core tables (DISPATCHCONSTRAINT, GENCONDATA, DISPATCHREGIONSUM). Column names and the staging and curation stages have not yet been run on a real month. Column names for DISPATCHCONSTRAINT and DISPATCHREGIONSUM were checked against a real 2024-07 file; the other tables are not yet.
- **Unverified identifiers.** Interconnector IDs in `config/selection.yaml` need checking against real data.
- **Weather.** The repo `metadata/weather_crosswalk.csv` is still header-only. On the PC, the crosswalk has 33 locations (6 original, 27 from the OpenNEM facility registry). Those 27 coordinates need a spot-check against AEMO or owner sources before they are committed and used for training. No points are invented. ERA5 is retrospective, so it does not show what was knowable in real time (historical forecasts would be P3).
- **Target scope.** The modelling dataset includes only intervals in which a constraint appears in DISPATCHCONSTRAINT. Treating absence as "not binding" would change the target. This is an open decision.
- **Horizon.** Feature names assume the 5-minute horizon. The builder rejects other horizons.
- **Risk bands** in `config/model.yaml` are placeholders until validated on the validation year.
- **Event lookback** (30 minutes) is a judgement call. Refit policy (train-only or train plus validation) is also an open decision.
- **Network outages are not used.** NETWORK_OUTAGEDETAIL and related tables exist only from 2024-08, so they cannot cover the 2022-2024 training years. Outage features, ablation groups E and F, and the outage tables are removed. Restoring them would need a pre-2024-08 outage source or a restricted post-2024-08 study.
- **Association is not causation.** Planning findings are descriptive. They do not replace power-flow or contingency studies.
- **Knowledge base is empty** until real documents with verified URLs are listed.
- **Agent scope.** Area questions match catalogue descriptions only, because the data has no geographic mapping. Area-based questions need constraint IDs, or a region field in the catalogue.
- **Optional LLM.** Only the summary is model-written. The structured response and recommendations are rule-based.
