# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

No, it should stay 75. My pipeline uses trip_id as the key, so if the same late trips come again they are already in Silver and they just get matched and updated, not added again. Bronze will have more rows because it saves every delivery, but the number of real trips does not change.

## Evidence from my run

In Lab 03b my PySpark check gave 75 trips and SAR 1875.60. In the intentional_redelivery step Bronze had 150 receipts but Silver still had 75 rows.

## What I corrected after discussion

No correction needed. My answer matched the class discussion.
