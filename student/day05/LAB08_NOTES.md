# Day 5 — Lab 08 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 5, Lab 08 (consume BI and AI outputs, export and submit)
- Run date: 2026-12-03
- Code version: course repository main, commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Continued workspace: outputs/day01_bronze_9xnq4c3n (restored from day04_handoff.zip on Drive; the old Kafka broker was not needed)

## What ran

The Lab 08 serving cell (run_serving_lab), including my check of the completed_trips_24h feature, then record_metrics. Nothing was skipped.

## Evidence and interpretation

Report: outputs/day01_bronze_9xnq4c3n/reports/day05_serving_latest.json (source release bb9d4aa9...). All 16 checks were true, including the schema and keys of all eight products, fact_grain_75, foreign_keys_valid, gold_fact_totals_match, events_aggregated_before_join, group_grains_reconcile, labels_not_fabricated and feature_availability_checked.

BI reconciliation:

| Zone | Trips | Fare (SAR) |
|---|---|---|
| Z_DAMMAM | 25 | 670.40 |
| Z_JEDDAH | 25 | 625.20 |
| Z_RIYADH | 25 | 585.00 |
| Total | 75 | 1880.60 |

The total matches the trusted Silver trips (75, SAR 1880.60). GPS events (217) were counted per trip before joining to fares, so the fare is not multiplied by the number of events.

AI features and labels:
- Feature example: Z_DAMMAM, as_of 2026-06-04T03:05Z, prediction hour 04:00Z, completed_trips_24h = 8, avg_duration_seconds_24h = 1470.00, history_available = true, max_source_available_at 03:00Z (before the cutoff).
- Feature inputs: zone_key, completed_trips_24h, avg_duration_seconds_24h, history_available.
- Label example: target_trip_count = NULL, label_status = UNOBSERVED. The status rule is UNOBSERVED_NOT_ZERO, and in the CSV a NULL is an empty field, not 0.

Exports: 8 CSV files (one per product) with SHA-256 hashes in the report.

My check (your turn): completed_trips_24h was [8, 8, 8] for the three zones. It only uses trips that were already finished in the 24 hours before the cutoff, so it was known at decision time. target_trip_count is the number of trips in the next hour, which has not happened yet at the cutoff, so using it as an input would be leakage. Its NULL means "not observed yet", not zero trips.

Fact vs feature rows: bi.fact_trips has 75 rows because one row is one trip. ai.zone_hourly_features has 3 rows because one row is one zone at one cutoff. The 75 trips are summarized into the features, not lost.

What this does not prove (from the report): model training or accuracy, Power BI connector execution, public deployment and full course approval.

## Rerun and recovery

The serving lab reads the saved release, so it does not need the old Kafka broker. Running it again on the same release gives the same totals.

## Decision and next step

Decision: define the grain of every product before joining, aggregate events before joining to fares, and keep future labels NULL with UNOBSERVED status. Observed issue: if I joined 217 events directly to trips, the fares would be counted several times. Next step: save Day 5 and submit the repository.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
