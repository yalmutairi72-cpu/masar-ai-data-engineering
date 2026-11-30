# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

No. Silver should stay at 75 trips, not 78. My pipeline uses trip_id as the business key and MERGEs on it, so when the same late file (SYN_LATE001-003) is delivered again the three trip_ids already exist with identical values: the rows are matched and updated, not inserted again. Bronze still records the new delivery as extra receipts, but the business trip count must not change.

## Evidence from my run

Lab 03b day02_silver.json: intentional_redelivery stage had bronze_receipts 150 but silver_rows 75 (same as late_batch with 147 receipts), same business digest 0d16e279. My PySpark check: 75 distinct trip_id, total fare SAR 1875.60. dbt late_replay phase: 75 rows, SAR 1875.60.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
