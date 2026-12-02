# My Masar Mini-Lakehouse project

**Student:** Yousef Al-Mutairi 

**Status: PENDING.** Complete the prompts with your own observations and evidence paths. This file is not a completed learner answer.


Complete this file as `student/PROJECT_README.md`. Add a link from your repository's root `README.md` to this completed project write-up. Replace every prompt with your own work and observations.

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

The transport data comes in as deliveries, not as clean trips. The same trips file can be delivered more than once, some trips arrive late, and a fare can be corrected later. If a report just counts rows, the numbers disagree. In my run Bronze had 144 receipts but only 72 real trips, and later 150 receipts for 75 trips.

My project keeps every raw delivery in Bronze so nothing is lost, and builds a Silver table with one row per trip (trip_id) so retries and replays do not change the trip count or the total fare. Fare corrections are applied once using the source revision, so resending a correction does not change the total again (Day 3). The final Gold and AI/BI outputs (Day 5) will be added as I finish that day.

## Architecture

Source files (trips, drivers, GPS) and GPS events from Kafka go into Bronze, then Silver, then Gold:

- Bronze: every delivery is appended as it arrived, with _batch_id and _source_file. Kafka messages are kept in a raw table, one row per message.
- Silver: Spark types and cleans the data and keeps one row per trip_id. Late trips are merged in, corrections use a revision-aware MERGE, and GPS events are counted by distinct event_id.
- Gold: aggregated data products for BI (Day 5, to be added).

Roles of the tools:
- Spark (PySpark): runs all the transformations and the streaming query.
- Delta Lake: stores every layer as tables with history, MERGE, constraints and RESTORE.
- dbt: runs the same Silver and mart logic as SQL models with tests and source freshness (Day 2).
- Kafka: a local broker that delivers the GPS events; one checkpoint per topic (Day 4).
- Great Expectations: the quality gate that blocks a bad candidate before it is promoted (Day 4).

Everything runs on a Google Colab CPU runtime. The recovery copy is the daily handoff ZIP in my Google Drive (MyDrive/Masar_Project), and the code and evidence are in this GitHub repository.

## How to run

Notebooks (run each one in Google Colab, cells in order):

- Day 1: [day01/STUDENT.ipynb](../day01/STUDENT.ipynb) — Bronze
- Day 2: [day02/STUDENT.ipynb](../day02/STUDENT.ipynb) — Silver and dbt
- Day 3: [day03/STUDENT.ipynb](../day03/STUDENT.ipynb) — Delta corrections and recovery
- Day 4: [day04/STUDENT.ipynb](../day04/STUDENT.ipynb) — Kafka streaming and quality gate
- Day 5: will be added after I finish it

Course code version: course repository commit e5d3d69. Environment: Google Colab CPU runtime, runtime version 2026.07 (Python 3.12), Java 17, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8 with dbt-spark 1.9.1.

To continue from the previous day: open the next day's notebook, set the runtime version to 2026.07, run the setup cell, then run the "Your saved project" cell and allow Google Drive. It restores the previous day from MyDrive/Masar_Project/dayNN_handoff.zip into a separate workspace, then you continue with the labs. At the end of each day the save cell creates a new handoff ZIP in Drive and a small GitHub bundle.

## My observed results

| Stage | My observed result | Evidence path |
|---|---|---|
| Bronze | 144 trip receipts but only 72 unique trips (the trips file came twice: base_001 and replay_002). Also 6 drivers and 216 GPS events. | [bronze.json](results/day01/day01_bronze_9xnq4c3n/reports/bronze.json) |
| Silver and dbt | Silver has 75 trips with total fare SAR 1875.60 (72 + 3 late trips). Bronze grew to 150 receipts but replaying the late file did not change Silver. dbt passed with 72, 72, 75, 75 rows. | [day02_silver.json](results/day02/day01_bronze_9xnq4c3n/reports/day02_silver.json), [dbt_attempt.json](results/day02/dbt_validation_oxrbpaut/reports/dbt_attempt.json) |
| Delta correction | The approved correction changed SYN_T0001 from SAR 18.00 to 23.00. Still 75 trips, total SAR 1880.60. Sending the same correction again or an older revision did not change anything. | [day03_transactions.json](results/day03/day01_bronze_9xnq4c3n/reports/day03_transactions.json), [day03_maintenance_latest.json](results/day03/day01_bronze_9xnq4c3n/reports/day03_maintenance_latest.json) |
| Streaming and quality | Kafka delivered 219 messages but only 217 distinct events (2 replays and 1 late event). The 82-row candidate failed the quality gate, 7 rows were quarantined with reasons and the clean 75 rows passed the recheck. | [day04_stream_latest.json](results/day04/day01_bronze_9xnq4c3n/reports/day04_stream_latest.json), [day04_quality_latest.json](results/day04/day01_bronze_9xnq4c3n/reports/day04_quality_latest.json) |
| AI/BI and final release | Fill from your run | Link your report |

## Five daily reflections

- Day 1: [day01/REFLECTION.md](day01/REFLECTION.md)
- Day 2: [day02/REFLECTION.md](day02/REFLECTION.md)
- Day 3: [day03/REFLECTION.md](day03/REFLECTION.md)
- Day 4: [day04/REFLECTION.md](day04/REFLECTION.md)
- Day 5: to be added

Each file keeps my first answer, the evidence from my own run, and any correction after the class discussion.

## Governance and limitations

Explain synthetic-data use, purpose, ownership, lineage, permitted access and retention decisions. Identify which controls were executed and which are design decisions. State any unfinished step accurately. The project does not claim production scale, an observed future target or a trained-model accuracy result.

## Final version

Repository URL: complete before submission.

Branch: main, unless you used another agreed branch.

Commit SHA: copy the final commit ID.
