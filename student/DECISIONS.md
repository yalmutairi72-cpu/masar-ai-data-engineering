# Architecture decision log

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Decision

Day 1 (2026-11-29): Build a mini-lakehouse with Bronze / Silver / Gold layers on Delta Lake. Bronze stores every raw delivery append-only with _batch_id and _source_file. The business key for trips is trip_id. Compute runs as a scheduled job, not an always-on cluster.

## Reason and evidence

- trip_id has 72 distinct values; driver_id only 6 (business-key cell, Lab 01).
- The trips file arrived twice (base_001, replay_002): Bronze holds 144 receipts for 72 trips, with all Bronze checks true (outputs/day01_bronze_9xnq4c3n/reports/bronze.json). Keeping both lets us audit and replay.
- City labels have 10 variant rows with spaces/lower case (source_inspection.json), so cleaning must happen downstream, not by editing raw data.
- Cost model: scheduled 185 TU vs always-on 1460 TU per month at 2 work hours/day (cost_model_result.json).

## Consequences

- Bronze row counts are not business counts; Silver must deduplicate by trip_id and normalize city.
- Storage grows with every replay; this is accepted for auditability.
- Scheduled compute adds startup time (0.25 h/day) and is only cheaper while daily work stays well below 23.25 hours.

## Day 2 decision


Day 2 (2026-11-30): Build Silver with one row per trip_id using MERGE, with a 3-day ingestion lookback for incremental runs. Run the dbt models in the same Spark session as the notebook.

Reason and evidence: Silver stayed at 75 rows and SAR 1875.60 across late_batch, same_batch_retry and intentional_redelivery while Bronze grew to 150 receipts (outputs/day01_bronze_9xnq4c3n/reports/day02_silver.json); dbt phases matched 72, 72, 75, 75 (outputs/dbt_validation_oxrbpaut/reports/dbt_attempt.json).

Consequences: retries are safe and Bronze history is kept, but a change arriving outside the lookback window needs the all-history reprocessing path.


## Day 3 decision

Day 3 (2026-12-01): Apply fare corrections with a revision-aware MERGE on trip_id and source_revision. Only a newer approved revision can change a trip; the same revision with a different payload is rejected. Maintenance (schema changes, compaction, delete and restore, vacuum) is tested on copies only.

Reason and evidence: SYN_T0001 changed from 18.00 to 23.00 once and the total became SAR 1880.60 with 75 trips; replaying the correction and an older revision kept the same business digest (outputs/day01_bronze_9xnq4c3n/reports/day03_transactions.json).

Consequences: corrections are safe to resend. The Delta version number keeps growing on every write, so business changes must be checked with the data, not the version number.
