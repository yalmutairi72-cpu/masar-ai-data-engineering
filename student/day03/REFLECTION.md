# Day 3 reflection

## Question

A fare was corrected from SAR 18 to SAR 23. If the same approved revision arrives again, should it become SAR 28? Explain why.

## My first answer

No, it should stay SAR 23. The correction is not adding +5 every time, it sets the trip to the approved value for revision 2. When the same correction comes again, the trip already has revision 2, so the MERGE does not change anything. Only a newer revision could change the fare again.

## Evidence from my run

In Lab 04a my check showed SYN_T0001 fare SAR 23.00 and the total was SAR 1880.60 for 75 trips. After the replay the business digest stayed the same (1321d375...), only the Delta version number went up.

## What I corrected after discussion

No correction needed. My answer matched the class discussion.
