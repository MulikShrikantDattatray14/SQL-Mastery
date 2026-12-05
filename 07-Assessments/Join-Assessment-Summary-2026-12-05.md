# JOIN assessment summary through 2026-12-05

Historical scores as recorded in coaching sessions; different rubrics are not directly comparable. No new runtime verification performed in this checkpoint.

| Assessment | Score | Outcome |
|---|---:|---|
| J001–J008 | 73/80 | Basic JOIN coverage; corrective tasks remain |
| F001 | 10/10 | Grain |
| F002 | 10/10 | Keys |
| F003 | 3/10 | Cardinality; corrective checks 8/10 and 10/10 |
| F004 | 10/10 | Matching row counts |
| F005 | 9.5/10 | Grain transformation |
| F006 | 7.5/10 | Fan-out; corrective F006-A 3/4, F006-B 10/10 |
| F007 | 14.5/20 | Hospital report independent; guided reattempt 16.5/20, corrected SQL supplied |
| F008 | 6/10 | Customer/order/payment report; LEFT JOIN corrected, incomplete CTE and NULL handling |
| J009 | 9/10 | Multiple joins; FULL vs LEFT choice correction |
| J010-A | 6/10 | ON vs WHERE, null extension and inner equivalence |
| J010 reattempt | 4.5/10 | Same weaknesses persisted |
| J010-C | 9.5/10 | Fresh dataset, correct row counts 8 and 5, null IDs 2/4/5; inner equivalence correct, explicit counts omitted |

Next: J010-D. See revision queue and weakness tracker. Guided solutions do not count as independently solved.
