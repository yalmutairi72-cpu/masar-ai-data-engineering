# Day 2 — Lab 03 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 2, Lab 03a (stage and validate), Lab 03b (merge late data safely) and the dbt lab
- Run date: 2026-11-30
- Code version: course repository main, commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8 + dbt-spark 1.9.1 (session adapter)
- Dataset: MASAR_SMALL_V1, manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Continued workspace: outputs/day01_bronze_9xnq4c3n (restored from day01_handoff.zip on Drive into a separate project root)

## What ran

Notebook day02 (STUDENT.ipynb), in order: setup, saved-project cell (Drive mounted, status RESTORED_IN_SEPARATE_WORKSPACE, 48 files restored), Lab 03a staging, Lab 03b incremental Silver with the PySpark "your turn" check, and the dbt lab. Nothing was skipped.

## Evidence and interpretation

Lab 03a — staging (outputs/day01_bronze_9xnq4c3n/reports/day02_staging_latest.json):
- stg_trips 144, stg_drivers 6, stg_gps 216.
- Checks true: counts_verified, typed_values_match_source_oracle, drivers_unique_and_join_safe, gps_valid, delta_readback.
- Staging is still one row per receipt (SYN_T0001 appears twice with fare 18.00), so it is not yet one row per trip. City labels are normalized (e.g. " riyadh " becomes Riyadh) and fares/timestamps are typed. Bronze is left unchanged.

Lab 03b — Silver scenarios (outputs/day01_bronze_9xnq4c3n/reports/day02_silver.json):

| Scenario | Bronze receipts | Silver rows | Delta version |
|---|---|---|---|
| base_and_replay | 144 | 72 | 0 |
| same_input_rerun | 144 | 72 | 0 |
| late_batch | 147 | 75 | 1 |
| same_batch_retry | 147 | 75 | 1 |
| intentional_redelivery | 150 | 75 | 1 |

- The business digest stays 436a9e8c... for both 72-row stages and 0d16e279... for all three 75-row stages, so retries and redeliveries change nothing in Silver.
- Checks true: all_scenarios_match_independent_oracle, business_keys_unique, replay_preserves_business_content, late_rows_retained, actual_delta_files.
- My PySpark check (key trip_id): 75 distinct trips, total fare SAR 1875.60. Late trips SYN_LATE001/002/003 (25.00, 27.00, 29.00 = SAR 81.00) were added.
- Grain: Silver trips = one row per trip_id. Bronze keeps every receipt (150 now).

dbt lab (outputs/dbt_validation_oxrbpaut/reports/dbt_attempt.json): status PASSED_DBT_NATIVE, 4 phases.
- base 72 rows / SAR 1794.60; rerun 72 / 1794.60; late 75 / 1875.60; late_replay 75 / 1875.60.
- Commands included staging run, pre-merge tests (13 results), source freshness (3 sources) and dbt build (29 results). Docs generated: 6 models and 3 sources documented.

What this proves: deduplication by trip_id is idempotent and late data is merged once. What it does not prove: that every business rule is correct — tests only prove the conditions they state, and the 3-day lookback window could miss a change that arrives later than the window.

## Rerun and recovery

The same_input_rerun and same_batch_retry stages kept the same Delta version and the same business digest, so content is identical even though run IDs and timestamps differ. The dbt rerun and late_replay phases also kept the same rows and fares. Recovery for Day 3 uses day02_handoff.zip on Drive.

## Decision and next step

Decision: keep trip_id as the Silver business key and use MERGE, so a replay updates instead of inserting a duplicate. Observed issue: Bronze receipts kept growing (144, 147, 150) while Silver stayed at 75, so counting Bronze rows would overstate trips. Limitation: the incremental lookback window can miss very late changes unless the all-history reprocessing path is run. Next step (Day 3): apply a corrected fare exactly once.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
