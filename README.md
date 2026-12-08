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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/records-by-year-dark.svg">
  <img alt="Accepted incident records by year: 50,025 in 2023, none in 2024, 61,787 in 2025 and 43,441 in 2026 through September." src="docs/images/records-by-year-light.svg">
</picture>

| Source | Raw | Invalid route/time | Duplicate valid context | Accepted |
| --- | ---: | ---: | ---: | ---: |
| Kaggle 2023 | 50,913 | 702 | 186 | 50,025 |
| Official 2025+ | 107,349 | 1,819 | 302 | 105,228 |
| Total | 158,262 | 2,521 | 488 | 155,253 |

2023 lacks December, 2024 is absent, and the current snapshot ends 2026-09-30. Missing periods are not filled.

```mermaid
gantt
    title Event-date splits (no shuffling)
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section History
    2023 workbook (combined cohort only) :done, h23, 2023-01-01, 2023-11-30
    2024 not available                   :crit, gap, 2024-01-01, 2024-12-31
    Train (2025+ cohort)                 :active, tr, 2025-01-01, 2025-12-31
    section Selection
    Validation                           :val, 2026-01-01, 2026-03-31
    section Sealed test
    Test                                 :test, 2026-04-01, 2026-09-30
    section Deployment
    Prospective refit (all 2025+)        :pro, 2025-01-01, 2026-09-30
```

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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/test-improvement-dark.svg">
  <img alt="CatBoost improves on the frequency baseline by 1.04% in Brier, 0.99% in log loss, 0.60% in average precision and 0.18% in ROC-AUC." src="docs/images/test-improvement-light.svg">
</picture>

### Test results by month

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/test-by-month-dark.svg">
  <img alt="Monthly CatBoost test metrics from April to September 2026. Brier rises from 0.160 to 0.177 and ROC-AUC falls from 0.843 to 0.812." src="docs/images/test-by-month-light.svg">
</picture>

| Month | Incidents | Share >= 15 min | Brier | ROC-AUC |
| --- | ---: | ---: | ---: | ---: |
| 2026-04 | 4,870 | 0.441 | 0.1596 | 0.843 |
| 2026-05 | 4,793 | 0.457 | 0.1612 | 0.842 |
| 2026-06 | 4,440 | 0.467 | 0.1732 | 0.822 |
| 2026-07 | 4,257 | 0.465 | 0.1731 | 0.822 |
| 2026-08 | 4,272 | 0.465 | 0.1656 | 0.834 |
| 2026-09 | 4,981 | 0.451 | 0.1765 | 0.812 |

### Prediction output

Inference verifies the artifact checksum, refuses models created after the prediction time, and only scores dates wholly in the future and after all training records. Each route gets 24 hourly scenarios.

```mermaid
flowchart LR
    A["predict --date"] --> B{"Checksum OK and<br/>model existed at prediction time?"}
    B -->|no| X["Error"]
    B -->|yes| C{"Date in the future and<br/>after training data?"}
    C -->|no| X
    C -->|yes| D{"Route training records"}
    D -->|0| U["status: unknown_route"]
    D -->|1–99| W["status: low_support"]
    D -->|100+| R["status: research_scenario"]
```

Output goes to `ROOT/predictions/DATE-VERSION.json` with the probability, threshold, prediction time, training end date and support counts. All metrics are in the [full model write-up](docs/severity-model.md) and [evaluation JSON](reports/severity-evaluation.json).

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

An Airflow run generated 5,424 scenarios (226 routes × 24 hours) for 2026-10-28. A local 200-request benchmark measured p50 2.9 ms and p95 4.4 ms ([details](reports/local-benchmark.json)). The serving layer was built for the earlier [service-hour prototype](#legacy-service-hour-prototype) and is exercised end to end with a synthetic demo.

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

To run the API and dashboard with Docker and PostgreSQL, see the [service-hour prototype guide](#try-it-in-five-minutes).

## Legacy service-hour prototype

This section covers the **service-hour incidence prototype**. It predicts the probability that a route-hour service window records any delay event. Unlike the [conditional severity model](#how-it-works), this target needs historical schedules and a verified coverage ledger, so it is not yet trained on real data. Its batch-publication, API and dashboard layers run end to end on a synthetic fixture.

Conditional-severity outputs have their own artifact directory and JSON fields, and this dashboard never serves them as incidence probabilities.

### How the two targets differ

```mermaid
flowchart TB
    subgraph S["Conditional severity (primary, trained on real data)"]
        direction LR
        S1["One recorded incident"] --> S2["Route · hour · weekday · month"]
        S2 --> S3["P(Min Delay ≥ 15 #124; incident recorded)"]
    end
    subgraph L["Legacy service-hour occurrence risk (prototype)"]
        direction LR
        L1["Route × operating date × hour<br/>from dated GTFS"] --> L2["As-of features + coverage ledger"]
        L2 --> L3["P(recorded event in the window)"]
        L3 -.-> L4["Blocked: coverage, historical schedules,<br/>publication times unverified"]
    end
```

| | Conditional severity | Legacy service-hour risk |
| --- | --- | --- |
| Sample | One incident record | One route-hour service window |
| Label | Recorded `Min Delay >= 15` | Any recorded event in the window |
| Needs historical GTFS? | No | Yes |
| Needs a verified coverage ledger? | No (missing hours never become negatives) | Yes |
| Real-data status | Trained, retrospectively evaluated | Synthetic demo only |
| Output | Research scenario JSON | Published batches served by FastAPI |

### Try it in five minutes

Python 3.10–3.12:

```sh
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.lock
pip install --no-deps .
python -m unittest discover -s tests -v
ttc-pipeline demo --root data/demo
DATABASE_URL=sqlite:///data/demo/predictions.db uvicorn ttc_delay_risk.api:create_app --factory
```

Open **http://127.0.0.1:8000**, select **2025-07-01**, and view the ranking. Interactive API documentation is at `/docs`. The demo deliberately returns HTTP 503 from `/ready`: historical synthetic results do not make a production service ready.

### PostgreSQL deployment

```sh
cp .env.example .env
# Set a local alphanumeric password in .env.
docker compose up -d --build api
docker compose --profile demo run --rm demo
```

The API binds to localhost. PostgreSQL stays on the private Compose network. Model artifacts and source data are excluded from Git.

```mermaid
flowchart LR
    U["Browser / client"] -->|127.0.0.1:8000| API["api<br/>FastAPI + dashboard"]
    DEMO["demo (profile)<br/>ttc-pipeline demo"] -->|publish batch| DB[("db<br/>PostgreSQL 16.6")]
    API -->|read current batch| DB
    API --- VOL[["./data volume"]]
    DEMO --- VOL
```

### What is implemented

| Layer | Capabilities |
| --- | --- |
| Ingestion | HTTPS retries, SHA-256 source versions, immutable raw snapshots, schema checks, row quarantine |
| Samples | Dated GTFS bus services, calendar exceptions, after-midnight times, coverage-aware labels |
| Features | Shared as-of feature builder; calendar, scheduled trips, smoothed historical frequencies |
| Evaluation | Baseline, logistic regression, CatBoost; three temporal folds and a held-out final period |
| Registry | Code/data hashes, dependencies, seed, metrics, versioned artifacts, manual release and rollback |
| Batch serving | Idempotent staged batches, transactional publication, baseline fallback and explicit status |
| API | Health, readiness, paginated predictions, risk ranking, model version and compact dashboard |
| Operations | Run ledger, Docker/PostgreSQL, Airflow 3 ingestion and opt-in daily publication, CI and recovery tests |

### Architecture

```mermaid
flowchart LR
    A[CSV snapshots] --> B[Bronze + source hash]
    B --> C[Normalize and quarantine]
    D[Dated GTFS + coverage ledger] --> E[Service windows and labels]
    C --> E
    E --> F[As-of features]
    F --> G[Rolling validation + final test]
    G --> H[Versioned registry]
    H --> I[Staged prediction batch]
    I --> J[Atomic publication]
    J --> K[PostgreSQL]
    K --> L[FastAPI + dashboard]
```

### Leakage control: what a feature may see

Training and inference share one feature builder. A label enters history only once its window has ended **and** its availability timestamp has passed the prediction cutoff (04:00 Toronto for later windows).

```mermaid
sequenceDiagram
    participant H as Labelled history
    participant F as Feature builder
    participant T as Target window
    Note over F: cutoff = prediction_time
    H->>F: label with max(end, available_at) <= cutoff ✔ counted
    H--xF: label still unavailable at cutoff ✘ ignored
    F->>T: hour sin/cos, weekday, month, scheduled trips,<br/>smoothed route and route-hour frequency, history size
    Note over T: schedule_available_at must also precede the cutoff
```

### Training gate and model lifecycle

Real-data training fails closed unless a reviewed evidence document marks coverage, schedule and availability as verified with references. Training only creates a candidate; release, publication and rollback are explicit operator steps.

```mermaid
stateDiagram-v2
    [*] --> Blocked: evidence flags unverified
    Blocked --> Candidate: ttc-pipeline train (verified evidence)
    Candidate --> Released: ttc-pipeline release --version
    Released --> Staged: ttc-pipeline predict
    Staged --> Published: predict --publish (atomic pointer switch)
    Released --> Released: rollback --version PREVIOUS
    Published --> Published: republish dates after rollback
```

Model selection uses validation only: minimum Brier, provided Average Precision is at least the baseline's and no route with 20+ validation rows regresses by more than 0.05 Brier. Otherwise the baseline is kept.

### Synthetic evaluation

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-rolling-validation-dark.svg">
  <img alt="Synthetic demo validation Brier over three rolling folds. The frequency baseline is lowest on the deciding third fold and is selected." src="docs/images/demo-rolling-validation-light.svg">
</picture>

2,184 synthetic windows across 182 days (three fictitious routes, seed 42). The validation gate selected the historical-frequency baseline; the final test is preserved for all three candidates and does not change selection. These results validate software paths, not TTC forecasting. [Evaluation report](docs/evaluation.md) · [Detailed metrics](reports/demo-evaluation.json).

### Data evidence

**Ingestion audit:** `reports/source-audit.json` describes an earlier snapshot (102,257 rows, through 2026-08-31) used in this prototype. The conditional-severity model instead uses the source snapshots and row counts in [its model report](reports/severity-evaluation.json). Parsed route IDs are not automatically verified bus services. [Source assessment](docs/data-assessment.md).

**Historical schedules:** three GTFS ZIPs were recovered from Internet Archive captures, but their valid spans are short and discontinuous, so this target remains blocked.

```mermaid
gantt
    title Recovered historical GTFS vs. the 2025+ delay feed
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section Delay feed
    Official incident CSV        :done, feed, 2025-01-01, 2026-09-30
    section GTFS snapshots
    Archive 1                    :g1, 2025-03-30, 2025-05-10
    Archive 2                    :g2, 2025-08-31, 2025-10-11
    Archive 3                    :g3, 2026-06-07, 2026-06-20
```

### Work with real data

```sh
ttc-risk --file /path/to/ttc-bus-delay-data-since-2025.csv --output data

ttc-dataset --schedules schedules.json --events events.json \
  --coverage coverage.json --start 2025-01-01 --end 2025-06-30 \
  --codes REVIEWED_CODE --output data/windows.json

ttc-pipeline train --dataset data/windows.json --evidence evidence.json
# Review the generated candidate report before release:
ttc-pipeline release --version CANDIDATE_VERSION
```

The evidence file is a manual research attestation, not an automatic proof. Do not set its flags without documented source review. [Input contracts and runbook](docs/operations.md) explain manifests, backfills and publication.

### Design boundaries

- No event record means **no recorded event**, not proof of punctual vehicles.
- Historic features use only labels available at the prediction cutoff.
- Current GTFS cannot establish historical service; missing coverage leaves labels unknown.
- `ttc_delay_risk_pipeline` retains daily ingestion and explicit model operations. The separate `ttc_delay_risk_daily` DAG publishes reviewed service-window batches at 03:30 Toronto only after an operator prepares its inputs and unpauses it. See the [Airflow runbook](docs/operations.md#scheduling-and-monitoring).
- Frequency-based GTFS requires explicit expansion and is rejected.
- Cloud deployment, prospective real-data validation, a 14-day operating record and cloud cost measurement remain outstanding. No SLA or operational business improvement is claimed.

### Module map

`cli.py` (`ttc-risk`) · `pipeline.py` ingestion and normalization · `gtfs.py` calendars and service windows · `dataset.py` (`ttc-dataset`) labels · `features.py` as-of statistics · `model.py` evaluation and registry · `run.py` (`ttc-pipeline`) batch commands · `store.py` transactions · `api.py` FastAPI queries and dashboard · `demo.py` synthetic fixture.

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
| `docs/` | [Severity model](docs/severity-model.md) · [Engineering decisions](docs/engineering.md) · [Operations](docs/operations.md) · [Data assessment](docs/data-assessment.md) · [Evaluation](docs/evaluation.md) |
