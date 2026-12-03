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


## Day 4 decision

Day 4 (2026-12-02): Count GPS events by distinct event_id, not by Kafka messages, and keep one checkpoint per topic. Put a Great Expectations quality gate before promotion: a failed candidate is blocked, bad rows go to quarantine with reason codes, and only a rechecked candidate is approved.

Reason and evidence: 219 messages but 217 distinct events (outputs/day01_bronze_9xnq4c3n/reports/day04_stream_latest.json). The 82-row candidate failed, 7 rows were quarantined and the 75-row recheck passed (outputs/day01_bronze_9xnq4c3n/reports/day04_quality_latest.json).

Consequences: replays do not inflate events and bad data never reaches the approved table, but a row with no trip_id can only be traced by its candidate row and raw JSON.


## Day 5 decision

Day 5 (2026-12-03): Serve the data as one validated release of eight products (Gold, BI star schema and AI features/labels), each with a contract, grain and key. A failed candidate never replaces the last good release. AI features use only data available before the cutoff, and future labels stay NULL with UNOBSERVED status.

Reason and evidence: the BI totals reconcile to 75 trips and SAR 1880.60, events are aggregated before the join, and the injected failure kept the previous release (outputs/day01_bronze_9xnq4c3n/reports/day05_serving_latest.json, outputs/day01_bronze_9xnq4c3n/reports/day05_recovery.json).

Consequences: BI and AI consumers get consistent numbers and no future leakage, but the AI part has only 3 feature rows, which is not enough to train or evaluate a model.
