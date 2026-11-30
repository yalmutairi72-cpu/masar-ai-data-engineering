# My Masar Mini-Lakehouse project

**Student:** Yousef Al-Mutairi 

**Status: PENDING.** Complete the prompts with your own observations and evidence paths. This file is not a completed learner answer.


Complete this file as `student/PROJECT_README.md`. Add a link from your repository's root `README.md` to this completed project write-up. Replace every prompt with your own work and observations.

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

Describe why repeated deliveries, late trips and fare corrections can make transport reports disagree. Explain which outputs your project supplies.

## Architecture

Describe your source-to-Bronze-to-Silver-to-Gold path and the roles of Spark, Delta, dbt, Kafka and Great Expectations. State where computation runs and where you keep the recovery copy.

## How to run

Link your five notebooks. State the course code version and environment record. Explain how to restore the previous day's handoff before continuing in Colab.

## My observed results

| Stage | My observed result | Evidence path |
|---|---|---|
| Bronze | 144 trip receipts but only 72 unique trips (the trips file came twice: base_001 and replay_002). Also 6 drivers and 216 GPS events. | [bronze.json](results/day01/day01_bronze_9xnq4c3n/reports/bronze.json) |
| Silver and dbt | Silver has 75 trips with total fare SAR 1875.60 (72 + 3 late trips). Bronze grew to 150 receipts but replaying the late file did not change Silver. dbt passed with 72, 72, 75, 75 rows. | [day02_silver.json](results/day02/day01_bronze_9xnq4c3n/reports/day02_silver.json), [dbt_attempt.json](results/day02/dbt_validation_oxrbpaut/reports/dbt_attempt.json) |
| Delta correction | Fill from your run | Link your report |
| Streaming and quality | Fill from your run | Link your report |
| AI/BI and final release | Fill from your run | Link your report |

## Five daily reflections

Link the five files `student/day01/REFLECTION.md` through `student/day05/REFLECTION.md`. From this file inside `student/`, the relative paths are `day01/REFLECTION.md` through `day05/REFLECTION.md`. Keep your first answer, your own observed evidence and any later correction.

## Governance and limitations

Explain synthetic-data use, purpose, ownership, lineage, permitted access and retention decisions. Identify which controls were executed and which are design decisions. State any unfinished step accurately. The project does not claim production scale, an observed future target or a trained-model accuracy result.

## Final version

Repository URL: complete before submission.

Branch: main, unless you used another agreed branch.

Commit SHA: copy the final commit ID.
