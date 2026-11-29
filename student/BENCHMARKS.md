# Benchmark evidence

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Measurement contract

- Input: 72-row trips CSV vs Delta Bronze trips version 0 (72 rows) — equal populations.
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3, local CPU.
- Query: count rows, count non-null fares and total fare; results compared against the oracle (equal: 72, 72, 1794.60).
- Warm-up: 1 per variant; repetitions: 4 per variant; order alternated (csv/delta, delta/csv, ...).
- Timing scope: query construction, planning, Spark action and collect; excludes session startup and ingestion.
- Caching: no explicit Spark cache; OS/JVM/metadata caches not controlled.
- Source: outputs/day01_bronze_9xnq4c3n/reports/benchmark.json

## Observed values

Measured elapsed times (Day 1, 2026-11-29):
- CSV: 0.177, 0.354, 0.304, 0.183 s — median 0.244 s
- Delta v0: 2.011, 2.799, 2.020, 1.383 s — median 2.016 s

Hypothetical cost assumptions (TU, not currency, from cost_model_result.json): always-on 1460 TU/month vs scheduled 185 TU/month at 2 work hours/day; break-even 23.25 h/day.

## Limits

72 rows on one local machine is far too small to represent cloud cost, production scale or distributed behaviour: fixed overheads (Delta log reading, JVM, planning) dominate, caches were not controlled, and there was no network storage or cluster. It cannot prove any guaranteed speed-up for either format; the TU cost model is a teaching assumption, not provider pricing.
