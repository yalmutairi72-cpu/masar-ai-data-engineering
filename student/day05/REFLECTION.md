# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

No, no trips were lost. The two tables have a different grain. In bi.fact_trips one row is one trip, so it has 75 rows. In ai.zone_hourly_features one row is one zone at the prediction cutoff, so there are only 3 rows (Dammam, Jeddah, Riyadh). The trips are summarized inside the features, for example completed_trips_24h counts the trips that finished in the last 24 hours before the cutoff.

## Evidence from my run

In Lab 08 the BI totals were 25 trips per zone, 75 trips and SAR 1880.60 in total, and the check fact_grain_75 was true. The feature table had 3 rows with completed_trips_24h = [8, 8, 8], and the 3 future labels were NULL with status UNOBSERVED.

## What I corrected after discussion

No correction needed. My answer matched the class discussion.
