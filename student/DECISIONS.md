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
