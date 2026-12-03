# My Masar Mini-Lakehouse project

**Student:** Yousef Abdullah Al-Mutairi 

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

The transport data comes in as deliveries, not as clean trips. The same trips file can be delivered more than once, some trips arrive late, and a fare can be corrected later. If a report just counts rows, the numbers disagree. In my run Bronze had 144 receipts but only 72 real trips, and later 150 receipts for 75 trips.

My project keeps every raw delivery in Bronze so nothing is lost, and builds a Silver table with one row per trip (trip_id) so retries and replays do not change the trip count or the total fare. Fare corrections are applied once using the source revision, so resending a correction does not change the total again (Day 3). The project supplies eight data products: hourly demand and driver daily summaries, a BI star schema that reconciles to 75 trips and SAR 1880.60, and time-aware AI features with future labels kept as unobserved (Day 5).

## Architecture

Source files (trips, drivers, GPS) and GPS events from Kafka go into Bronze, then Silver, then Gold:

- Bronze: every delivery is appended as it arrived, with _batch_id and _source_file. Kafka messages are kept in a raw table, one row per message.
- Silver: Spark types and cleans the data and keeps one row per trip_id. Late trips are merged in, corrections use a revision-aware MERGE, and GPS events are counted by distinct event_id.
- Gold and serving: one validated release of eight products built from Silver — gold.zone_hourly_demand and gold.driver_daily, a BI star schema (bi.fact_trips with bi.dim_zone, bi.dim_driver and bi.dim_date) and AI inputs (ai.zone_hourly_features and ai.zone_hourly_labels). A failed candidate never replaces the last good release (Day 5).

Roles of the tools:
- Spark (PySpark): runs all the transformations and the streaming query.
- Delta Lake: stores every layer as tables with history, MERGE, constraints and RESTORE.
- dbt: runs the same Silver and mart logic as SQL models with tests and source freshness (Day 2).
- Kafka: a local broker that delivers the GPS events; one checkpoint per topic (Day 4).
- Great Expectations: the quality gate that blocks a bad candidate before it is promoted (Day 4).

Everything runs on a Google Colab CPU runtime. The recovery copy is the daily handoff ZIP in my Google Drive (MyDrive/Masar_Project), and the code and evidence are in this GitHub repository.

Architecture comparison: I compared a simple approach (load CSV files straight into one report table) with this layered lakehouse. The simple approach is faster to build, but replays, late trips and corrections would change the totals and there would be no history to check. The layered approach costs more storage and steps, but Bronze keeps every delivery, Silver gives one trusted row per trip, Delta keeps history and lets me restore, and Gold gives stable numbers to BI and AI.

Compute, storage and cost (Day 1, hypothetical teaching units, not real prices): a 4-core cluster running all month costs 1460 TU, while a scheduled job for about 2 hours a day costs 185 TU (about 87% less). Storage (100 GiB) is the same in both. Scheduling is only cheaper while the daily work stays well below 23.25 hours. Details: [LAB02_NOTES.md](day01/LAB02_NOTES.md) and [BENCHMARKS.md](BENCHMARKS.md).

## How to run

Notebooks (run each one in Google Colab, cells in order):

- Day 1: [day01/STUDENT.ipynb](../day01/STUDENT.ipynb) — Bronze
- Day 2: [day02/STUDENT.ipynb](../day02/STUDENT.ipynb) — Silver and dbt
- Day 3: [day03/STUDENT.ipynb](../day03/STUDENT.ipynb) — Delta corrections and recovery
- Day 4: [day04/STUDENT.ipynb](../day04/STUDENT.ipynb) — Kafka streaming and quality gate
- Day 5: [day05/STUDENT.ipynb](../day05/STUDENT.ipynb) — Gold, BI and AI serving release

Course code version: course repository commit e5d3d69. Environment: Google Colab CPU runtime, runtime version 2026.07 (Python 3.12), Java 17, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8 with dbt-spark 1.9.1.

To continue from the previous day: open the next day's notebook, set the runtime version to 2026.07, run the setup cell, then run the "Your saved project" cell and allow Google Drive. It restores the previous day from MyDrive/Masar_Project/dayNN_handoff.zip into a separate workspace, then you continue with the labs. At the end of each day the save cell creates a new handoff ZIP in Drive and a small GitHub bundle.

## My observed results

| Stage | My observed result | Evidence path |
|---|---|---|
| Bronze | 144 trip receipts but only 72 unique trips (the trips file came twice: base_001 and replay_002). Also 6 drivers and 216 GPS events. | [bronze.json](results/day01/day01_bronze_9xnq4c3n/reports/bronze.json) |
| Silver and dbt | Silver has 75 trips with total fare SAR 1875.60 (72 + 3 late trips). Bronze grew to 150 receipts but replaying the late file did not change Silver. dbt passed with 72, 72, 75, 75 rows. | [day02_silver.json](results/day02/day01_bronze_9xnq4c3n/reports/day02_silver.json), [dbt_attempt.json](results/day02/dbt_validation_oxrbpaut/reports/dbt_attempt.json) |
| Delta correction | The approved correction changed SYN_T0001 from SAR 18.00 to 23.00. Still 75 trips, total SAR 1880.60. Sending the same correction again or an older revision did not change anything. | [day03_transactions.json](results/day03/day01_bronze_9xnq4c3n/reports/day03_transactions.json), [day03_maintenance_latest.json](results/day03/day01_bronze_9xnq4c3n/reports/day03_maintenance_latest.json) |
| Streaming and quality | Kafka delivered 219 messages but only 217 distinct events (2 replays and 1 late event). The 82-row candidate failed the quality gate, 7 rows were quarantined with reasons and the clean 75 rows passed the recheck. | [day04_stream_latest.json](results/day04/day01_bronze_9xnq4c3n/reports/day04_stream_latest.json), [day04_quality_latest.json](results/day04/day01_bronze_9xnq4c3n/reports/day04_quality_latest.json) |
| AI/BI and final release | Eight products passed validation and were exported as 8 CSV files. BI totals: Dammam 25 trips SAR 670.40, Jeddah 25 SAR 625.20, Riyadh 25 SAR 585.00, total 75 trips SAR 1880.60. 217 GPS events were counted per trip before the join. AI: 3 feature rows (completed_trips_24h = 8 each) and 3 labels left NULL as UNOBSERVED. A failed candidate kept the previous release. | [day05_serving_latest.json](results/day05/day01_bronze_9xnq4c3n/reports/day05_serving_latest.json), [day05_recovery.json](results/day05/day01_bronze_9xnq4c3n/reports/day05_recovery.json) |

## Five daily reflections

- Day 1: [day01/REFLECTION.md](day01/REFLECTION.md)
- Day 2: [day02/REFLECTION.md](day02/REFLECTION.md)
- Day 3: [day03/REFLECTION.md](day03/REFLECTION.md)
- Day 4: [day04/REFLECTION.md](day04/REFLECTION.md)
- Day 5: [day05/REFLECTION.md](day05/REFLECTION.md)

Each file keeps my first answer, the evidence from my own run, and any correction after the class discussion.

## Governance and limitations

- Data: MASAR_SMALL_V1 is a synthetic training dataset, so there are no real people or personal data. It is used only for learning in SDA-DSC-214. The course data steward owns it and I run the pipeline as the student engineer.
- Lineage: source files and Kafka GPS events go to Bronze, then Silver, then the Gold, BI and AI release. Every step writes a report that I linked above. Full details are in [GOVERNANCE.md](GOVERNANCE.md).
- Access: raw identifiers stay in Bronze, Silver and quarantine for engineers; BI and AI products show aggregated values. These access rules are design decisions, they were not enforced in Colab.
- Retention: the workspace is deleted when the Colab VM ends; the handoff ZIPs in my Google Drive are the only copy and I will delete them after the course.
- Controls that were executed: quality gate with quarantine, freshness checks, revision rules, constraint rejection, release validation and recovery.
- Limitations: tiny synthetic data on one CPU machine. The project does not prove production scale, cloud cost, distributed streaming, broker failover, model training or accuracy, Power BI execution, permission enforcement or legal compliance. The AI part has only 3 feature rows and the future labels are unobserved, so there is no observed future target or trained-model accuracy result.
- Unfinished: nothing in the five labs was skipped.

## Final version

Repository URL: https://github.com/yalmutairi72-cpu/masar-ai-data-engineering

Branch: main

Commit SHA: 328f2aa92e681decafee8f081a9aa41ad8ae11c6 (all five days of notebooks, notes and evidence are included up to this commit; the only later change is updating my name and this line in this file).
