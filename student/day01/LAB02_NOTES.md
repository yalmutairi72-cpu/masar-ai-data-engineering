# Day 1 — Lab 02 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 1, Lab 02 (cost assumptions and local scan comparison)
- Run date: 2026-11-29
- Code version: course repository commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3
- Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Workspace: outputs/day01_bronze_9xnq4c3n

## What ran

The Lab 02 cell: cost_report() then benchmark(spark, SOURCE, WORK, repetitions=4), then record_metrics. No section skipped.

## Evidence and interpretation

Cost model (outputs/day01_bronze_9xnq4c3n/reports/cost_model_result.json), hypothetical teaching units (TU), not real prices:
- Assumptions: 30 days, 4 cores, 0.50 TU per core-hour, 100 GiB storage at 0.20 TU/GiB-month, 2 work hours/day + 0.25 startup hours/day, scheduled extra 30 TU/month.
- Always-on: 720 hours, compute 1440, total 1460 TU.
- Scheduled: 67.5 hours, compute 135, total 185 TU.
- Difference 1275 TU (about 87% lower for scheduled).
- Counterexample: the sensitivity table shows the gap shrinks as work hours grow (8 h/day: 545 vs 1460; 12 h/day: 785 vs 1460) and break-even is 23.25 work hours/day — a workload running almost all day would not benefit from scheduling.

Scan comparison (outputs/day01_bronze_9xnq4c3n/reports/benchmark.json):
- Equal populations: 72 CSV rows vs Delta Bronze version 0 (72 rows), not the 144-row table.
- Same result from both: 72 rows, 72 non-null fares, fare_total 1794.60; checks equal_source_populations, query_results_match_oracle, query_plans_saved all true.
- Timings (1 warm-up + 4 repetitions each, alternating order): CSV median 0.244 s (0.177–0.354); Delta v0 median 2.016 s (1.383–2.799).

Interpretation: on this tiny local sample CSV was faster, most likely because Delta adds transaction-log and metadata overhead that dominates at 72 rows. This does not show that CSV or Delta is faster in general.

## Rerun and recovery

Timings will vary between runs because OS/JVM/metadata caches are not controlled; the query result (72 rows, 1794.60) must stay identical. Compare results by value, not by elapsed time.

## Decision and next step

Decision: prefer a scheduled job for this workload (about 2 hours/day), and choose Delta for its history, schema and audit features rather than for speed. Limitation: tiny synthetic fixture, local CPU only, no cloud pricing or scalability evidence.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
