# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

We should not approve the 82-row candidate as it is, because it failed the quality check. Instead we move the 7 bad rows to quarantine and write the reason for each one (like missing trip_id or unknown driver). Then we make a new candidate with only the 75 good rows and run the quality check again. Only after it passes do we approve those 75 rows. The bad rows stay in quarantine so someone can fix them later.

## Evidence from my run

In Lab 06 the GX check passed for trusted (75 rows), failed for the mixed candidate (82 rows) and passed for the rechecked candidate (75 rows). 7 rows were quarantined, for example SYN_BAD003 with UNKNOWN_DRIVER, and the approved table had 75 rows with total SAR 1880.60.

## What I corrected after discussion

No correction needed. My answer matched the class discussion.
