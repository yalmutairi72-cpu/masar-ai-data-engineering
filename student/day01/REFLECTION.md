# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

There are 72 business trips, not 144. The same trips file was ingested twice with two batch IDs (base_001 and replay_002), so Bronze holds 144 receipt rows but only 72 distinct trip_id values. Bronze keeps the raw receipt history unchanged so we can audit what arrived, when and from which batch (_batch_id, _source_file), replay or reprocess later, and trace errors back to the source. Deduplication belongs in Silver, not Bronze.

## Evidence from my run

Lab 01 Bronze cell output: bronze_trip_receipts = 144, unique_trips = 72 (trips replay_002 batch: appended_rows 72, total_rows 144, Delta version 1). Business key cell: trip_id gave 72 distinct values.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
