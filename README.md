# SECOM Manufacturing Data Quality Platform

A semiconductor manufacturing analytics case study built on the UCI SECOM dataset. It demonstrates a complete data-engineering workflow: PostgreSQL warehouse with raw, staging, and mart layers; data-quality profiling and feature cataloging; rare-event modeling with walk-forward validation; and a multi-page React dashboard.

![The dashboard's Yield Timeline page: fail rate and number of tested entities per day](docs/assets/readme/secom-yield-timeline.png)

## Project At A Glance

- **1,567** SECOM entities
- **590** measurement features
- **924,530** long-format signal rows
- **104** fails, **6.64%** failure rate
- Feature actions: **446** keep, **116** constant-drop, **28** high-missing review, **0** all-null
- **474** ranked separator features
- **96** model-feature configs, **384** walk-forward CV rows

## Dashboard

The frontend is a React + TypeScript + Vite app that reads generated warehouse marts as JSON. It includes:

- **Home** — hero KPIs, pipeline architecture diagram, and key-findings flip cards
- **Data Quality & Feature Catalog** — label distribution, missingness, and priority buckets
- **Signal Separation** — top signals ranked by effect size with quartile drill-downs
- **Yield Timeline** — daily pass/fail counts, failure-rate trends, and entity volume
- **Risk Modeling** — walk-forward benchmark, anomaly baselines, inspection curves, and final holdout results
- **Architecture** — stack overview, mart table reference, testing summary, and data contract

![Dashboard tour](docs/assets/readme/secom-dashboard-tour.gif)

## Architecture

```
Raw SECOM data
    → PostgreSQL raw layer
    → Staging ETL (cleaning, feature catalog, long-format signals)
    → Analytical marts (overview, trends, separation, groups)
    → Modeling pipeline (walk-forward CV, thresholding, feature selection)
    → JSON export (mart_data.json + landing_summary.json)
    → React website
```

- **Backend:** Python, Pandas, SQLAlchemy, PostgreSQL, scikit-learn
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts
- **Tests:** 75 pytest tests covering warehouse transforms, marts, and modeling logic

## Modeling Results

> **Important:** The trained model is a research benchmark under severe class imbalance, **not a production-ready classifier**. Its value is in the end-to-end pipeline design, leakage-safe evaluation, and signal prioritization.

An entity is one tested production unit. PR-AUC says how well the model ranks failures above passes: 1 is perfect, about 0.06 is guessing. `keep_only` means only the measurements marked `keep`; `keep_plus_review` adds the 28 with many missing values.

These are the figures of the run of April 2026:

- **Final model:** `random_forest` + `keep_only`
- **In the final test it found 1 of the 15 failures**, with 1 false alarm. The test set is the newest 15% of the days: 264 entities.
- **Holdout metrics:** PR-AUC `0.1354`, ROC-AUC `0.6067`, precision `0.5000`, recall `0.0667`, F1 `0.1176`
- **Inspection policy (top-k):**
  - Top 5% catches **2** failures
  - Top 10% catches **2** failures
  - Top 20% catches **6** failures

**Expect other figures from your own run.** A second full run in December 2026, with newer package versions and SQLite, picked `random_forest` + `keep_plus_review` instead. It found **2 of the 15 failures** with 16 false alarms (PR-AUC `0.0768`, ROC-AUC `0.5301`).

With only 15 failures in the test set, small things move the result. 65 rows share their timestamp with another row, and their order is not fixed. In four series of seven fits (two databases, two sets of package versions), only the order of those rows changed within a series: the PR-AUC of `random_forest` + `keep_only` ranged from 0.07 to 0.14. With the newer packages it never passed 0.11. No run came close to a usable failure detector.

The benchmark includes 8 enabled models (two of them baselines that cannot win) × 12 feature sets = 96 configs, producing 384 walk-forward CV rows. Optional boosters (XGBoost, LightGBM) can be enabled via `pip install -e ".[modeling-boosters]"`.

## Run Locally

You need Python 3.11 or newer and Node.js (tried with Python 3.12 and Node 22, on Ubuntu, where `python3 -m venv` may first need `sudo apt install python3-venv`). The data is in the repository. The shortest way uses SQLite, so there is no database to install:

```bash
# 1. Get the code and install the Python packages
git clone https://github.com/Richicinschi/manufacturing-data-quality-platform.git
cd manufacturing-data-quality-platform
python3 -m venv .venv
source .venv/bin/activate
pip install -e .

# 2. Build the tables, train the models and export the data for the website
export MDQP_DB_DRIVER=sqlite
python scripts/run_full_pipeline.py
python scripts/generate_web_data.py

# 3. Build and preview the website
cd website
npm install
npm run build
npm run preview
```

Then open the address the last command prints. Training the models takes most of the time: step 2 took about 8 minutes on a desktop PC. The many warnings about `C` that scikit-learn prints meanwhile are harmless.

### With PostgreSQL

This is what the project is designed for: the tables then stand in separate `raw`, `staging` and `mart` schemas. You need a running PostgreSQL server. Create an empty database, and use these lines in place of the `export` line in step 2:

```bash
unset MDQP_DB_DRIVER   # in case you ran the SQLite way first
createdb -h localhost -U postgres manufacturing_dw
export MDQP_DB_PASSWORD=your-postgres-password
```

The user, host, port and database name can be set too, with `MDQP_DB_USER`, `MDQP_DB_HOST`, `MDQP_DB_PORT` and `MDQP_DB_NAME`. The defaults are `postgres`, `localhost`, `5432` and `manufacturing_dw`.

`python scripts/run_modeling_pipeline.py` trains the models again on its own and prints the results. `run_full_pipeline.py` already includes that step.

### Run The Tests

After step 2, from the project folder and with the same `export` line set (it takes a few minutes):

```bash
python -m pytest tests/ -q
```

Expected: 75 passed. Without the tables from step 2, 4 of them fail.

### Optional: README GIF rebuild

If you update the source screenshots in `data/img/`, regenerate the README GIF:

```bash
cd website
npm run build:readme-gif
```

## Data Contract

The website reads generated data from the warehouse. Two files are produced:

- `website/src/data/generated/mart_data.json` — full data bundle used by inner pages
- `website/src/data/generated/landing_summary.json` — lightweight bundle used by the landing page to keep the initial chunk small

The full bundle currently contains: overview, label distribution, feature missingness, feature catalog, action summary, top signals, daily trend, top signal profiles, feature correlation to failure, daily failure summary, feature groups, model registry, model CV results, model benchmark, model threshold analysis, model threshold cost curve, model probability bins, model feature importance, final model test results, model confusion summary, selected signal shortlist, model inspection metrics, model feature selection summary, anomaly model benchmark, final model inspection curve, and public notebook comparison.

## Limitations

- The SECOM dataset is small and highly imbalanced, so modeling performance is modest.
- This project is a pipeline and dashboarding case study, not a deployed production system.
- Which signals count as `keep` is decided on all 1,567 rows, the final test set included. That step looks at missing and constant values only, never at pass or fail. The model itself is trained on the older data alone.
- The React website is a static build; live data requires re-running the export script.

## Documentation

- `docs/secom_findings.md` — analytical findings from the SECOM dataset
- `docs/secom_modeling_findings.md` — modeling case study, model selection rationale, and scope boundaries
- `docs/secom_data_dictionary.md` — warehouse and export data dictionary

## Data And Licence

The code is under the [MIT licence](LICENSE). The data is not: the SECOM files in `data/raw/secom` come from the UCI Machine Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`data/raw/secom/README.md`](data/raw/secom/README.md).

> McCann, M. & Johnston, A. (2008). SECOM [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C54305
