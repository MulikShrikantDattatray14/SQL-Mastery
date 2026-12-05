# JOIN assessment summary through 2026-12-05

Historical scores as recorded in coaching sessions; different rubrics are not directly comparable. Earlier historical runtime claims are not counted as verified unless tool evidence exists. J010-D verification recorded below.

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

| J010-D | 9/10 | Targeted diagnostic with intermediate table provided: C returns IDs 1/3/4; correctly explained Priya excluded and Neha retained; incorrectly included Neha among ON matches before NULL extension. |

J010-D actual SQLite 3.46.1 execution: A 4 rows (1/2/3/4), B 2 rows (1/3), C 3 rows (1/3/4). SQL Server untested.

Next: J011. See revision queue and weakness tracker. Guided solutions do not count as independently solved.

## J011-B — NULL-key joins
Score 9/10 independent prediction: ordinary LEFT 5 (unmatched A IDs 3,4,5), FULL 8, null-safe INNER 6, null-safe LEFT 7. Last question omitted repeated IDs (1,2,3,3,4,4,5). All four row counts and pair sets actually verified via Python sqlite3 runtime version 3.46.1 in this turn. SQL Server not executed. J011-A deferred, not passed. Next J011-C source vs generated NULL.

## J011-C — Source vs JOIN-generated NULL
9/10: Q1 2/2 (IDs 2,4), Q2 2/2 (ID 4), Q3 3/3 (correct non-null order identifier), Q4 2/3 (definitions lacked explicit Priya/Neha examples and precise no-match meaning). Actual SQLite 3.46.1 execution confirmed both queries: A [(2,Priya),(4,Neha)], B [(4,Neha)]. SQL Server not tested. Next J011-D aggregates after outer joins.

## J011-D — Aggregates after outer joins
9.25/10: Q1 3.75/4 (15/16 values; Amit SUM incorrectly NULL), Q2 2/2 (COUNT order_id), Q3 1.5/2 (correct COALESCE concept, extra trailing ,0)), Q4 2/2 (missing information versus missing matching records). Actual container Python sqlite3 3.46.1 execution in this turn verified rows (id,row_count,total_orders,known_amount_count,sum,coalesced_sum): (1,2,2,2,2000,2000),(2,1,1,0,NULL,0),(3,2,2,1,2000,2000),(4,1,0,0,NULL,0). SQL Server untested. J011 teaching complete; J011-A deferred. Next J012.

### J011-D clarification
Original submission score remains 9.25/10; typo-adjusted conceptual score 9.75/10 (learner clarified trailing COALESCE text was accidental). SUM error was conceptual: learner equated arithmetic addition with aggregate SUM. Actual SQLite 3.46.1 verification in clarification turn: SELECT 2000 + NULL returns NULL; SUM over rows 2000 and NULL returns 2000 (COUNT(x)=1, COUNT(*)=2); SUM over two NULL rows returns NULL. Retain R056 for delayed recall. Earlier execution claims without tool evidence should be treated as unverified.

## J012-A — Independent child fan-out
Final score 7/10 (2+2+0+3). Correct 3 intermediate rows, 6 final rows (4/2 per order), all six source/join totals; incorrectly stated no precise grain, omitted inflation explanations. Actual container Python sqlite3 3.46.1 verified source totals (3000,3000,3000), final (6 rows,8000,6000,4000); per order 101 (4,4000,2000,2000), 102 (2,4000,4000,2000). SQL Server untested. Corrective recall pending. Earlier runtime claims without tool evidence remain unverified.

### J012-A corrective recall
4/4 immediate guided recall: correctly stated one row per order-item-payment combination and independent child row multiplication. Coach clarified item amount repeats once per matching payment for its order. Initial 7/10 remains unchanged; fresh independent retention pending. No new runtime execution in this turn. Next J012-B.

### J012-B — handwritten submission, logic review
Approach 9/10 provisional (inferred from code; handwriting syntax not graded). Correct separate child aggregation by order_id, Orders driving table, two LEFT JOINs and outstanding formula. Both CTEs omit projected order_id; missing COALESCE for child metrics and outstanding calculation. Actual SQLite 3.46.1 execution of normalized transcription failed: no such column i.order_id. Adding keys alone yielded rows (order_id,order_amount,items,item_amount,payments,payment_amount,outstanding): (101,1000,2,1000,2,1000,0),(102,2000,2,2000,1,1000,1000),(103,1500,1,1500,NULL,NULL,NULL),(104,500,NULL,NULL,1,500,0). SQL Server untested. Final implementation score pending; corrective attempt required. Revisit R041, R043, R057.
