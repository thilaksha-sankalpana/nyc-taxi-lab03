# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.

## Lab 03 Results

- **Unit tests (`tests/test_policy.py`, `tests/test_samples.py`)**: 9/9 passed (`OK`).
- **Incremental loading and idempotency (`nyc_taxi_lab03`)**:
  - Initial January load: `2024-01: LOAD` (4 source rows, 3 accepted/loaded, fare total `60.00`).
  - Unchanged January rerun: `2024-01: SKIP` (row count, checksum, and `completed_at` unchanged).
  - February load: `2024-02: LOAD` (2 rows, fare total `40.00`, `tip_amount` is `NULL`).
  - Bounded range backfill (`2024-01` to `2024-03`): January `SKIP`, February `SKIP`, March `LOAD` (2 rows, fare total `30.00`); total 7 rows and `130.00` fare; second backfill run skipped all 3 months with 0 raw-vs-ledger discrepancies.
- **Failure rollback and corrected file replacement**:
  - Staged corrected January CSV and triggered `--force --fail-after-delete`: raised `RuntimeError`, rolled back cleanly (all 7 trips, `130.00` fares, and prior January checksum preserved), and recorded 1 failure entry in `meta.ingestion_failures`.
  - Normal retry (`load --month 2024-01`): `2024-01: REPLACE` updated January to 2 rows / `33.00` fare; final database totals are **6 trips** and **103.00** fare across 3 loaded months (`2024-01` to `2024-03`). Subsequent rerun returned `SKIP`.
- **dbt build and reconciliation**: `dbt debug` verified connection to `nyc_taxi_lab03`; `dbt build` passed **17/17** (5 models, 12 tests, 0 warnings, 0 errors). `raw.yellow_taxi_trips`, `analytics_core.fct_trips`, and `analytics_marts.daily_taxi_report` all reconciled to **6 trips** and **103.00** total fare, with the March unknown pickup zone mapped to `Unknown`.
- **Live integration suite (`tests/integration.py` on `nyc_taxi_lab03_test`)**: `PASS: sample loads, unchanged rerun, range, rollback, correction and retry`.
- **CDC exercise (`cdc_demo`)**:
  - Seeded customers `101`, `102`, `103` (change log events 1-3, checkpoint 0) and verified timestamp watermark window and tuple tie-breaker queries.
  - Applied initial events (`sql/cdc_demo/apply.sql`): checkpoint advanced to `3`, target populated with `101`, `102`, `103`.
  - Executed update (`102 -> Matara`), delete (`103`), and insert (`104 Negombo`) producing events 4-6; simulated rollback left target and checkpoint at `3`; normal apply and idempotent replay advanced checkpoint to `6` with target rows `101 Colombo`, `102 Matara`, `104 Negombo`; both `EXCEPT` equality queries returned 0 rows.
