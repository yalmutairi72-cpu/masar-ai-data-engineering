# Day 1 — Lab 01 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 1, Lab 01 (inspect the source, preserve raw Bronze deliveries)
- Run date: 2026-11-29
- Code version: course repository commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3
- Dataset: MASAR_SMALL_V1 (data/masar-small-v1), manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Workspace: outputs/day01_bronze_9xnq4c3n

## What ran

Notebook day01 (STUDENT.ipynb), in order: setup cell, saved-project cell (Drive mounted, new workspace created), Lab 01 source inspection, business-key cell, Lab 01 Bronze ingestion cell. No section was skipped. The first setup attempt failed on the default Python 3.13 runtime; I switched the runtime version to 2026.07 (Python 3.12) and reran setup successfully.

## Evidence and interpretation

Source inspection (outputs/day01_bronze_9xnq4c3n/reports/source_inspection.json):
- trips 72 rows, drivers 6, gps_events 216; no duplicate keys and no missing top-level fields.
- Relations: 0 trips without driver, 0 events without trip, 0 invalid coordinates; three GPS events per trip.

Business key: driver_id gave only 6 distinct values (one per driver, many trips each), so it cannot identify a trip. trip_id gave 72 distinct values, one per business trip. Grain of the trips feed = one row per trip_id.

Bronze (outputs/day01_bronze_9xnq4c3n/reports/bronze.json and the Bronze cell output):
- trips base_001: 72 rows appended, Delta version 0; trips replay_002: 72 rows appended, total 144, Delta version 1.
- drivers 6 and gps_events 216 from base_001.
- Observed: bronze_trip_receipts = 144, unique_trips = 72, drivers = 6, gps_events = 216 (matches the expected values).
- Checks all true: expected_totals, two_trip_deliveries, business_trip_count_unchanged, initial_snapshot_retained, base_csv_columns_are_strings, payloads_and_source_hashes_preserved, real_delta_files_present.

Grain of Bronze trips = one row per delivery receipt (trip_id + _batch_id + _source_file), not per business trip.

What this proves: the raw deliveries are preserved unchanged with source metadata, and the replay did not overwrite history. What it does not prove: that the data is clean or which receipt is the correct business record — that is Silver's job.

Quality risks:
1. Observed: city labels are inconsistent — 10 rows use variants with spaces or lower case (" riyadh " 4, " jeddah " 3, " dammam " 3). After normalization each city has 24 trips. Kept unchanged in Bronze.
2. Observed: every trip arrives twice (base_001 and replay_002), so counting Bronze rows would double the trips (144 instead of 72).
3. Observed: all base CSV columns are strings (fare_sar, distance_km, timestamps), so types must be cast and validated later.
4. Hypothetical (not seen in this run): a later replay could carry changed values for the same trip_id, or late GPS events could reference unknown trips.

## Rerun and recovery

The Bronze ingest ran once in this workspace. Rerunning the saved-project cell reuses the completed Bronze workspace (REUSE_BRONZE) instead of ingesting the same batches again, so counts stay 144/72. Equality should be judged on content (row counts, trip_id set, payload hashes), not on ingestion timestamps, which change on every run. Recovery for Day 2 uses day01_handoff.zip on Drive.

## Decision and next step

Decision: keep Bronze append-only with _batch_id and _source_file, and use trip_id as the business key. Limitation observed: Bronze still contains duplicate receipts and dirty city labels by design. Next step (Day 2): select one business record per trip_id and normalize city in Silver.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
