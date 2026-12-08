# Legacy service-hour prototype

This page holds the **service-hour incidence prototype**, moved here from the main README. It predicts the probability that a route-hour service window records any delay event. Unlike the [conditional severity model](severity-model.md), this target needs historical schedules and a verified coverage ledger, so it is not yet trained on real data. Its batch-publication, API and dashboard layers run end to end on a synthetic fixture.

Conditional-severity outputs have their own artifact directory and JSON fields, and this dashboard never serves them as incidence probabilities.

## How the two targets differ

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

## Try it in five minutes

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

## PostgreSQL deployment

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

## What is implemented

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

## Architecture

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

## Leakage control: what a feature may see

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

## Training gate and model lifecycle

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

## Synthetic evaluation

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/demo-rolling-validation-dark.svg">
  <img alt="Synthetic demo validation Brier over three rolling folds. The frequency baseline is lowest on the deciding third fold and is selected." src="images/demo-rolling-validation-light.svg">
</picture>

2,184 synthetic windows across 182 days (three fictitious routes, seed 42). The validation gate selected the historical-frequency baseline; the final test is preserved for all three candidates and does not change selection. These results validate software paths, not TTC forecasting. [Evaluation report](evaluation.md) · [Detailed metrics](../reports/demo-evaluation.json).

## Data evidence

**Ingestion audit:** `reports/source-audit.json` describes an earlier snapshot (102,257 rows, through 2026-08-31) used in this prototype. The conditional-severity model instead uses the source snapshots and row counts in [its model report](../reports/severity-evaluation.json). Parsed route IDs are not automatically verified bus services. [Source assessment](data-assessment.md).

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

The evidence file is a manual research attestation, not an automatic proof. Do not set its flags without documented source review. [Input contracts and runbook](operations.md) explain manifests, backfills and publication.

## Design boundaries

- No event record means **no recorded event**, not proof of punctual vehicles.
- Historic features use only labels available at the prediction cutoff.
- Current GTFS cannot establish historical service; missing coverage leaves labels unknown.
- `ttc_delay_risk_pipeline` retains daily ingestion and explicit model operations. The separate `ttc_delay_risk_daily` DAG publishes reviewed service-window batches at 03:30 Toronto only after an operator prepares its inputs and unpauses it. See the [Airflow runbook](operations.md#scheduling-and-monitoring).
- Frequency-based GTFS requires explicit expansion and is rejected.
- Cloud deployment, prospective real-data validation, a 14-day operating record and cloud cost measurement remain outstanding. No SLA or operational business improvement is claimed.

## Module map

`cli.py` (`ttc-risk`) · `pipeline.py` ingestion and normalization · `gtfs.py` calendars and service windows · `dataset.py` (`ttc-dataset`) labels · `features.py` as-of statistics · `model.py` evaluation and registry · `run.py` (`ttc-pipeline`) batch commands · `store.py` transactions · `api.py` FastAPI queries and dashboard · `demo.py` synthetic fixture.
