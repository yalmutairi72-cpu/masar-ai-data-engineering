# Day 3 — Lab 04 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 3, Lab 04a (transactions and approved revisions) and Lab 04b (safe maintenance and recovery)
- Run date: 2026-12-01
- Code version: course repository main, commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Continued workspace: outputs/day01_bronze_9xnq4c3n (restored from day02_handoff.zip on Drive)

## What ran

Notebook day03 (STUDENT.ipynb): setup, saved-project cell (status RESTORED_IN_SEPARATE_WORKSPACE from Day 2), Lab 04a with the "your turn" check on SYN_T0001, and Lab 04b. Nothing was skipped.

## Evidence and interpretation

Lab 04a (outputs/day01_bronze_9xnq4c3n/reports/day03_transactions.json):

| Step | Rows | Delta version | Result |
|---|---|---|---|
| Before (from Day 2) | 75 | 1 | total SAR 1875.60 |
| Approved correction (revision 2) | 75 | 2 | SYN_T0001 fare 18.00 to 23.00 |
| Same correction replayed | 75 | 3 | same business digest, fare still 23.00 |
| Older (stale) revision replayed | 75 | 4 | same business digest, ignored |

- My check: SYN_T0001 fare SAR 23.00, 75 trips, total SAR 1880.60 (1875.60 + 5.00 once).
- A same-revision conflict (same trip and revision, different payload) was rejected explicitly.
- A write that broke a table constraint failed with DELTA_VIOLATE_CONSTRAINT and the committed table stayed at version 2 with the same digest. A mixed valid and invalid batch was rejected as a whole, nothing was half written.
- I read the previous Delta version (version 1) and it still had the old values.

source_revision vs Delta version: source_revision is the business version of a trip that comes from the source system (revision 2 is the approved correction for SYN_T0001). The Delta version is the table's commit number, and it goes up on every write, even when nothing changes in the business data (the replay made version 3 and 4 with the same digest). A correction is applied only when its source_revision is newer than the one already stored for that trip.

Lab 04b (outputs/day01_bronze_9xnq4c3n/reports/day03_maintenance_latest.json), all on isolated copies:
- An unexpected new column was rejected and the copy stayed unchanged. The approved schema change (surcharge) kept all 75 rows; 1 row has a surcharge and the rest are null.
- Compaction kept the same values. A delete on the copy went from 75 to 74 rows, then RESTORE to version 0 made a new commit (version 2) back to 75 rows with the original digest.
- VACUUM ran only as a dry run with the retention threshold kept, so no files were deleted.
- The trusted Silver table was not changed by any of this.

What this does not prove (from the report): concurrent writer stress, multi-table ACID and crash durability.

## Rerun and recovery

Replaying the same or an older correction kept the business digest 1321d375... and the fare at 23.00, only the Delta version number changed. RESTORE creates a new commit instead of deleting history. Recovery for Day 4 uses day03_handoff.zip on Drive.

## Decision and next step

Decision: apply corrections with a revision-aware MERGE on trip_id and source_revision, so a correction is applied once and replays or older revisions do nothing. Observed issue: the Delta version kept increasing on replays even though the data did not change, so the version number alone does not tell you if the business data changed. Next step (Day 4): streaming GPS events and quality checks.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
