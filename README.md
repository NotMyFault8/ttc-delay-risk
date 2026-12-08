# TTC Delay Risk

**Predicts how likely a TTC bus incident is to become a 15+ minute delay, for every route and hour of the day, using a model trained on 155,000 real incident records.**

[![checks](https://github.com/NotMyFault8/ttc-delay-risk/actions/workflows/ci.yml/badge.svg)](https://github.com/NotMyFault8/ttc-delay-risk/actions/workflows/ci.yml)
![Python 3.10–3.12](https://img.shields.io/badge/python-3.10%E2%80%933.12-3776AB?logo=python&logoColor=white)
![CatBoost](https://img.shields.io/badge/model-CatBoost-FFCC00)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Airflow 3.1.5](https://img.shields.io/badge/Airflow-3.1.5-017CEE?logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

- **What I built:** an end-to-end ML pipeline. It ingests and cleans two TTC data sources, then trains and selects a model on strict time-based splits. The result ships as a checksummed model artifact, with Airflow DAGs, a FastAPI service and CI around it.
- **Result:** the selected CatBoost model scores **ROC-AUC 0.829** on a sealed 6-month test set (27,613 incidents) and beats the frequency baseline on Brier score, log loss, average precision and ROC-AUC.
- **Stack:** Python · CatBoost · scikit-learn · FastAPI · SQLAlchemy · PostgreSQL · Apache Airflow 3 · Docker Compose · GitHub Actions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/calibration-dark.svg">
  <img alt="Reliability diagram on the sealed test set. CatBoost and the frequency baseline both track the diagonal." src="docs/images/calibration-light.svg" width="520">
</picture>

## How it works

```mermaid
flowchart LR
    A["Kaggle 2023<br/>.xlsx.zip"] --> C["severity_data.py<br/>XLSX/CSV reader"]
    B["Official 2025+<br/>CSV snapshot"] --> C
    C --> D["Normalize<br/>route · Toronto time · delay"]
    D -->|invalid route / DST time| Q["Rejected<br/>(counted per source)"]
    D --> E["De-duplicate on<br/>route/time/code/delay + context"]
    E --> F["Chronological split<br/>train · validation · test"]
    F --> G["6 candidates<br/>3 models × 2 history cohorts"]
    G -->|min validation Brier| H["Selected: CatBoost, 2025+"]
    H --> I["Sealed test report"]
    H --> J["Prospective refit<br/>on all 2025+ records"]
    J --> K["Checksummed artifact<br/>registry/VERSION"]
    K --> L["Future-date scenarios<br/>route × 24 hours"]
```

- **Target:** for a recorded incident, the probability that `Min Delay >= 15` (threshold configurable).
- **Features:** route, hour, weekday, month and cyclic hour. Incident reason, observed delay, vehicle and realtime data are excluded to prevent leakage.
- **Data:** 155,253 accepted of 158,262 raw records (Kaggle 2023 workbook + official 2025+ CSV). Invalid routes, DST-ambiguous times and duplicates are rejected and counted.
- **Splits:** train through 2025, validate on Jan–Mar 2026, test on Apr–Sep 2026. No shuffling; the test set was scored only once.

## Results

Six candidates (frequency baseline, logistic regression and CatBoost, each trained on two history windows) were compared on validation Brier score. CatBoost trained on 2025+ data won.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/validation-brier-dark.svg">
  <img alt="Validation Brier by model and cohort. CatBoost with 2025+ history is lowest at 0.16412." src="docs/images/validation-brier-light.svg">
</picture>

| Sealed test (Apr–Sep 2026) | CatBoost | Frequency baseline |
| --- | ---: | ---: |
| ROC-AUC | **0.829** | 0.828 |
| Average precision | **0.789** | 0.784 |
| Brier (lower is better) | **0.1681** | 0.1699 |
| Log loss (lower is better) | **0.509** | 0.515 |

Monthly breakdowns, the splits diagram and all metrics are in the [full model write-up](docs/severity-model.md) and [evaluation JSON](reports/severity-evaluation.json).

## Engineering

| Area | What is implemented |
| --- | --- |
| Data ingestion | XLSX/CSV/ZIP reader, Toronto-time normalization, SHA-256 source versions, row quarantine with per-source counts |
| Model registry | Versioned artifacts with code/data hashes, dependency versions, seed and checksum verification on load |
| Inference guards | Refuses models created after the prediction time and past dates; flags unknown and low-support routes |
| Serving | FastAPI service on PostgreSQL with staged batches, atomic publication, rollback and a dashboard |
| Orchestration | Airflow 3.1.5 DAGs for ingestion, training, scenario generation and daily publication |
| Testing and CI | Unit tests for leakage, DST, calendars and recovery; GitHub Actions on Python 3.10/3.12, PostgreSQL and Airflow |

```mermaid
flowchart LR
    subgraph P["ttc_delay_risk_pipeline · 03:30 America/Toronto"]
        V["validate_run_config"] --> BR{"choose_workflow"}
        BR -->|"ingest (scheduled default)"| I["ingest_ttc_delays<br/>CKAN → ttc-risk"]
        BR -->|train_candidate| TC["train_candidate<br/>needs verified evidence"]
        BR -->|predict| PB["predict_batch"]
        BR -->|train_severity / predict_severity| CS["conditional_severity"]
    end
    subgraph D["ttc_delay_risk_daily · 03:30 · paused by default"]
        PF["preflight<br/>pipeline, dataset, release, DB URL"] --> PP["predict_and_publish"]
    end
```

An Airflow run generated 5,424 scenarios (226 routes × 24 hours) for 2026-10-28. A local 200-request benchmark measured p50 2.9 ms and p95 4.4 ms ([details](reports/local-benchmark.json)). The serving layer was built for the earlier [service-hour prototype](docs/legacy-service-hour.md) and is exercised end to end with a synthetic demo.

## Quick start

Python 3.10–3.12:

```sh
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.lock && pip install --no-deps .
python -m unittest discover -s tests -v

# Train on the two source files, then score a future date
python -m ttc_delay_risk.severity train --root data/severity \
  --inputs /path/to/ttc-bus-delay-data-2023.xlsx.zip /path/to/current.csv
python -m ttc_delay_risk.severity predict --root data/severity --date FUTURE-YYYY-MM-DD
```

To run the API and dashboard with Docker and PostgreSQL, see the [service-hour prototype guide](docs/legacy-service-hour.md#try-it-in-five-minutes).

## Limitations

- Predicts severity **given** a recorded incident, not whether an incident happens.
- Evaluation is retrospective on downloaded snapshots; performance on future data is not yet measured.
- Calibration is imperfect in the 0.20–0.30 range (0.246 predicted vs 0.348 observed).
- Independent project, not affiliated with the TTC or the City of Toronto.

## Project layout

| Path | Contents |
| --- | --- |
| `src/ttc_delay_risk/severity.py`, `severity_data.py` | Severity model: data preparation, model selection, evaluation, scenario scoring |
| `src/ttc_delay_risk/` (other modules) | Ingestion, features, registry, batch publication, FastAPI service |
| `dags/` | Airflow 3 DAGs |
| `tests/` | Unit and integration tests |
| `docs/` | [Severity model](docs/severity-model.md) · [Engineering decisions](docs/engineering.md) · [Operations](docs/operations.md) · [Data assessment](docs/data-assessment.md) · [Service-hour prototype](docs/legacy-service-hour.md) |
