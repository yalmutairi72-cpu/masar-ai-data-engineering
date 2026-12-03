# Day 5 — Lab 07 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 5, Lab 07 (build a validated serving release and recover it)
- Run date: 2026-12-03
- Code version: course repository main, commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Continued workspace: outputs/day01_bronze_9xnq4c3n (restored from day04_handoff.zip on Drive; the old Kafka broker was not needed)

## What ran

Notebook day05 (STUDENT.ipynb): setup, saved-project cell (restored Day 4 with the approved 75 trips and the 217-event table), then the Lab 07 recovery cell (run_recovery_exercise). Nothing was skipped.

## Evidence and interpretation

Reports: outputs/day01_bronze_9xnq4c3n/reports/day05_recovery.json and outputs/day01_bronze_9xnq4c3n/reports/day05_gold_latest.json (release manifest).

The release has eight Delta products, each with its own grain and key:

| Product | Rows | One row means |
|---|---|---|
| gold.zone_hourly_demand | 75 | one zone and hour with trips |
| gold.driver_daily | 18 | one driver per day |
| bi.dim_zone | 3 | one zone (Dammam, Jeddah, Riyadh) |
| bi.dim_driver | 6 | one driver |
| bi.dim_date | 3 | one date |
| bi.fact_trips | 75 | one trusted trip |
| ai.zone_hourly_features | 3 | one zone at the prediction cutoff |
| ai.zone_hourly_labels | 3 | one zone and prediction hour |

Recovery checks (all true): injected_failure_observed, previous_release_preserved, rebuild_has_new_identity, content_equal. A controlled bad candidate was created on purpose and it failed, but the last good release (bb9d4aa9...) stayed available. The rebuild got a new release ID with the same business contents.

What this does not prove: public deployment or production scale.

## Rerun and recovery

A failed candidate never replaces the current release, so readers always see the last valid one. Rebuilding gives a new identity but equal content, so a rerun is safe. The full state is in day05_handoff.zip on Drive.

## Decision and next step

Decision: publish products only as a whole validated release with a manifest, and keep the previous release until a new one passes. Observed issue: release IDs change on every rebuild, so comparing releases must use the content, not the ID. Next step: Lab 08 consumers.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
