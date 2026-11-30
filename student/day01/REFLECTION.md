# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

We have 72 real trips. Bronze shows 144 rows because the same trips file was loaded two times (base_001 and replay_002), so every trip is there twice. I think we should keep all the raw receipts in Bronze because it shows exactly what we received and when. If something goes wrong later we can go back, check it, or run it again. Removing the duplicates should happen later in Silver, not in Bronze.

## Evidence from my run

In my Bronze cell I got bronze_trip_receipts = 144 and unique_trips = 72. When I used trip_id as the key I got 72 distinct values.

## What I corrected after discussion

No correction needed. My answer matched the class discussion.
