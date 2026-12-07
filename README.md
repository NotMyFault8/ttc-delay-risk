# TTC Delay Risk

**A reproducible research model for TTC incident severity by route and hour.**

[![checks](https://github.com/NotMyFault8/ttc-delay-risk/actions/workflows/ci.yml/badge.svg)](https://github.com/NotMyFault8/ttc-delay-risk/actions/workflows/ci.yml)
![Python 3.10–3.12](https://img.shields.io/badge/python-3.10%E2%80%933.12-3776AB?logo=python&logoColor=white)
![CatBoost](https://img.shields.io/badge/model-CatBoost-FFCC00)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Airflow 3.1.5](https://img.shields.io/badge/Airflow-3.1.5-017CEE?logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Current real-data target: the probability that a recorded TTC incident has `Min Delay >= 15`, conditional on route and local calendar. This is a probability **among incident records**, not the chance that a bus or service hour experiences a delay. The threshold is configurable.

**Status:** trained and retrospectively evaluated on real snapshots. Validation selected CatBoost using 2025+ records over candidates including 2023. Test ROC-AUC is 0.829; Brier is 0.1681 versus 0.1699 for the frequency baseline. Prospective validity remains unverified. [Model definition, results and commands](docs/severity-model.md) · [Evaluation JSON](reports/severity-evaluation.json). This project is independent of TTC and the City of Toronto.

## At a glance

| | |
| --- | --- |
| **Incident records used** | 155,253 accepted of 158,262 raw (Kaggle 2023 workbook + official 2025+ CSV) |
| **Selected model** | CatBoost trained on 2025+ history, chosen by validation Brier before the test was opened |
| **Sealed test** | 27,613 incidents, Apr–Sep 2026, 45.73% with `Min Delay >= 15` |
| **Test result** | ROC-AUC 0.829 · AP 0.789 · Brier 0.1681 (baseline 0.1699) |
| **Prospective artifact** | Refitted on all 105,228 2025+ records; future performance unmeasured |
| **Engineering** | Immutable ingestion, as-of features, versioned registry, atomic publication, FastAPI, PostgreSQL, Airflow 3, CI |

## Contents

- [Two prediction targets](#two-prediction-targets)
- [Conditional severity model](#conditional-severity-model) — data, splits, selection, results, outputs
- [Legacy service-hour prototype](#legacy-service-hour-prototype) — five-minute demo, architecture, release lifecycle
- [Orchestration with Airflow](#orchestration-with-airflow)
- [Evidence, data work and design boundaries](#evidence-not-promises)
- [Code map](#code-map)

## Two prediction targets

The repository holds two clearly separated workflows. Only the conditional-severity model is trained on real data; the service-hour target stays blocked until its evidence requirements are met.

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

## Conditional severity model

```sh
python -m ttc_delay_risk.severity train --root data/severity \
  --inputs /path/to/ttc-bus-delay-data-2023.xlsx.zip /path/to/current.csv
python -m ttc_delay_risk.severity predict --root data/severity --date FUTURE-YYYY-MM-DD
```

### How it works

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

Features are only route, hour, weekday, month and cyclic hour. Incident reason, observed delay, gap, direction, vehicle and realtime observations are deliberately excluded.

### Data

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

### Chronological splits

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

Default splits hold out the final six calendar months for test and the preceding three for validation. Each partition must contain at least 100 incidents, 30 observed dates and both classes.

### Model selection on validation

Six candidates — a smoothed route/hour frequency baseline, logistic regression and CatBoost, each fitted on combined (2023 + 2025+) history and on 2025+ history only — were compared on Jan–Mar 2026. The lowest validation Brier won. Adding 2023 did not help the winning configuration.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/validation-brier-dark.svg">
  <img alt="Validation Brier by model and cohort. CatBoost with 2025+ history is lowest at 0.16412." src="docs/images/validation-brier-light.svg">
</picture>

| Candidate | Combined validation Brier | 2025+ validation Brier |
| --- | ---: | ---: |
| Frequency baseline | 0.16522 | 0.16532 |
| Logistic regression | 0.16962 | 0.16703 |
| CatBoost | 0.16659 | **0.16412** |

### Sealed test results

The selected configuration was refitted on pre-test records and scored once on Apr–Sep 2026.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/test-improvement-dark.svg">
  <img alt="CatBoost improves on the frequency baseline by 1.04% in Brier, 0.99% in log loss, 0.60% in average precision and 0.18% in ROC-AUC." src="docs/images/test-improvement-light.svg">
</picture>

| Test metric | CatBoost | Frequency baseline |
| --- | ---: | ---: |
| Brier (lower is better) | 0.16812 | 0.16988 |
| Average Precision | 0.78897 | 0.78425 |
| ROC-AUC | 0.82916 | 0.82770 |
| Log loss | 0.50946 | 0.51457 |

The improvement is modest, roughly 1% in Brier. No significance or prospective reliability claim is made.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/calibration-dark.svg">
  <img alt="Reliability diagram on the sealed test. Both models track the diagonal; the CatBoost 0.20–0.30 bin averages 0.246 predicted versus 0.348 observed." src="docs/images/calibration-light.svg" width="560">
</picture>

Probabilities carry calibration error: the 0.20–0.30 test bin averaged 0.246 predicted versus 0.348 observed.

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

This is **retrospective event-date evaluation on downloaded snapshots**, not an historically executable as-of backtest: publication times remain unknown and later revisions may be included. The test has now been inspected; future model changes need fresh evaluation periods.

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

Output goes to `ROOT/predictions/DATE-VERSION.json` with `conditional_severe_delay_probability`, `threshold_minutes`, `condition`, `prediction_time`, `training_event_end`, support counts and `route_service_verified=false`. Default routes are those that appeared in the final 90 source days. Scenarios do not establish that service operates in a given hour, and they are never published to the legacy incidence-risk API.

The real training run produced `severity-1a2f096613d5a5ba-20261027T075906503244`; Airflow run `severity_preview_20261028` generated 5,424 scenarios (226 routes × 24 hours) for 2026-10-28. [Full model write-up](docs/severity-model.md).

## Legacy service-hour prototype

The commands below document the **legacy service-hour incidence prototype**, including its synthetic dashboard. That target still requires historical schedules and coverage evidence. Conditional-severity outputs have their own artifact directory and JSON fields and are not served as incidence probabilities by that dashboard.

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

## Orchestration with Airflow

`Dockerfile.airflow`, `compose.airflow.yaml` and `dags/` form one Airflow **3.1.5** deployment (LocalExecutor, PostgreSQL metadata database, UI on `127.0.0.1:8080`).

```mermaid
flowchart LR
    subgraph P["ttc_delay_risk_pipeline · 03:30 America/Toronto"]
        V["validate_run_config"] --> BR{"choose_workflow"}
        BR -->|"ingest (scheduled default)"| I["ingest_ttc_delays<br/>CKAN → ttc-risk"]
        BR -->|train_candidate| TC["train_candidate<br/>needs verified evidence"]
        BR -->|predict| PB["predict_batch"]
        BR -->|train_severity / predict_severity| CS["conditional_severity<br/>publish=true rejected"]
    end
    subgraph D["ttc_delay_risk_daily · 03:30 · paused by default"]
        PF["preflight<br/>pipeline, dataset, release, DB URL"] --> PP["predict_and_publish"]
    end
    subgraph M["ttc_demo · manual"]
        RD["run_demo"]
    end
```

The daily publisher disables catchup, allows one active run, retries twice and limits each task to two hours. Scheduled runs publish the Toronto date of `data_interval_end` (DST-safe); manual runs must supply a logical date. See the [Airflow runbook](docs/operations.md#scheduling-and-monitoring).

## Evidence, not promises

**Legacy ingestion audit:** `reports/source-audit.json` describes an earlier snapshot (102,257 rows, through 2026-08-31) used in the service-hour prototype. The conditional-severity model instead uses the source snapshots and row counts in [its model report](reports/severity-evaluation.json). Parsed route IDs are not automatically verified bus services. [Source assessment](docs/data-assessment.md).

**Historical schedules:** three GTFS ZIPs were recovered from Internet Archive captures, but their valid spans are short and discontinuous, so the legacy target remains blocked.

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

**Verification:** tests cover data leakage, calendars, DST, revisions, quarantine, replay, publication, corrupt-artifact fallback, severity labels and API constraints. CI runs the suite on Python 3.10 and 3.12, a PostgreSQL demo, and an Airflow job that builds the image, imports the DAGs and checks signed log reads across scheduler replacement. A local 200-request benchmark (concurrency four, 12 synthetic rows) measured p50 2.9 ms and p95 4.4 ms — [scope](reports/local-benchmark.json), not an SLA. See [operations evidence](docs/operations.md).

```mermaid
flowchart LR
    PUSH["push / pull request"] --> T["test<br/>Python 3.10 + 3.12<br/>unittest + demo"]
    PUSH --> PG["postgres<br/>demo against PostgreSQL 16.6"]
    PUSH --> AF["airflow<br/>compose checks · image build ·<br/>DAG tests · signed-log persistence"]
```

## Work with real data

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

## Design boundaries

- No event record means **no recorded event**, not proof of punctual vehicles.
- Historic features use only labels available at the prediction cutoff.
- Current GTFS cannot establish historical service; missing coverage leaves labels unknown.
- Python transformations, SQLAlchemy, a systemd timer template and local Docker Airflow 3.1.5 are implemented. `ttc_delay_risk_pipeline` retains daily ingestion and explicit model operations. The separate `ttc_delay_risk_daily` DAG publishes reviewed service-window batches at 03:30 Toronto only after an operator prepares its inputs and unpauses it. See the [Airflow runbook](docs/operations.md#scheduling-and-monitoring).
- Frequency-based GTFS requires explicit expansion and is rejected. The conditional-severity workflow reads historical XLSX and current CSV snapshots.
- Cloud deployment, prospective real-data validation, a 14-day operating record and cloud cost measurement remain outstanding. No SLA or operational business improvement is claimed.

## Code map

```mermaid
flowchart LR
    subgraph Severity
        SEV["severity.py<br/>train · predict scenarios"] --> SD["severity_data.py<br/>CSV/XLSX events"]
    end
    subgraph Legacy
        CLI["cli.py<br/>ttc-risk"] --> PIPE["pipeline.py<br/>ingest · normalize"]
        DS["dataset.py<br/>ttc-dataset"] --> GTFS["gtfs.py<br/>service windows"]
        DS --> FEAT["features.py<br/>as-of features"]
        RUN["run.py<br/>ttc-pipeline"] --> MODEL["model.py<br/>evaluation · registry"]
        RUN --> STORE["store.py<br/>transactions"]
        RUN --> DEMO["demo.py<br/>synthetic fixture"]
        MODEL --> FEAT
        API["api.py<br/>FastAPI + dashboard"] --> STORE
    end
    SD --> PIPE
    SEV --> PIPE
    DS --> PIPE
    RUN --> PIPE
```

`pipeline.py` ingestion · `gtfs.py` calendars · `dataset.py` labels · `features.py` as-of statistics · `model.py` evaluation/registry · `run.py` batch commands · `store.py` transactions · `api.py` queries/dashboard.

`severity_data.py` CSV/XLSX event preparation · `severity.py` conditional severity, cohort selection, temporal evaluation and future scenario scores.

[Engineering decisions](docs/engineering.md) · [Data assessment](docs/data-assessment.md) · [Evaluation](docs/evaluation.md) · [Operations](docs/operations.md) · [Severity model](docs/severity-model.md)
