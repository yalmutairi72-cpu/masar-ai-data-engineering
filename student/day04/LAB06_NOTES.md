# Day 4 — Lab 06 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 4, Lab 06 (reject, quarantine and revalidate)
- Run date: 2026-12-02
- Code version: course repository main, commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3, local Apache Kafka broker 4.0.2, Great Expectations 1.7.0
- Dataset: MASAR_SMALL_V1, manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Continued workspace: outputs/day01_bronze_9xnq4c3n (restored from day03_handoff.zip on Drive)

## What ran

The Lab 06 quality cell (Great Expectations checkpoints on Spark data and Delta tables), then record_metrics and stop_kafka. Nothing was skipped.

## Evidence and interpretation

Report: outputs/day01_bronze_9xnq4c3n/reports/day04_quality_latest.json (GX data docs are saved for all three cases).

| GX run | Rows | Result |
|---|---|---|
| trusted Silver | 75 | passed |
| mixed candidate | 82 | failed |
| rechecked candidate | 75 | passed |

Quarantined rows (rule version MASAR_QUALITY_V1):

| Candidate row | trip_id | Reason |
|---|---|---|
| 1 | (missing) | MISSING_TRIP_ID |
| 2 | SYN_BAD002 | INVALID_FARE |
| 3 | SYN_BAD003 | UNKNOWN_DRIVER |
| 4 | SYN_BAD004 | INVALID_TIMESTAMP |
| 5 | SYN_BAD005 | INVALID_DURATION |
| 6 | SYN_BAD006 | INVALID_DISTANCE |
| 7 | SYN_BAD007 | INVALID_CITY |

- Approved rows 75, total fare SAR 1880.60 (same as the trusted Silver after Day 3).
- Checks true: mixed_candidate_fails_gx, failed_candidate_not_promoted, native_reasons_match_reference, quarantine_delta_readback, approved_readback_same_business_contents, source_silver_untouched.
- Freshness: delivery age 240 s (limit 300 s) PASS; source event age 33540 s (limit 43200 s) PASS.
- City distribution stayed 25 / 25 / 25 for Dammam, Jeddah and Riyadh.

My quality rule (your turn): driver_id must exist in the drivers table. Rejected record example: SYN_BAD003 has a driver that is not in drivers, so it was quarantined with UNKNOWN_DRIVER instead of going into the approved table. Monitoring signal: the count of quarantined rows per reason code (and the GX checkpoint failing) would show this right away; any non-zero UNKNOWN_DRIVER count should alert the data steward.

What it does not prove (from the report): production-scale quality performance, permissions enforcement and legal compliance certification.

## Rerun and recovery

The failed 82-row candidate was never promoted. The 7 bad rows were written to a quarantine Delta table with their reasons and raw JSON, and the clean 75-row candidate was validated again before approval. The trusted Silver table was not touched.

## Decision and next step

Decision: block any candidate that fails the gate, quarantine bad rows with a reason code, and approve only after a recheck passes. Observed issue: one bad row has no trip_id at all, so it can only be traced by its candidate row number and raw JSON. Next step (Day 5): Gold, AI/BI and final delivery.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
