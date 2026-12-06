# Weakness tracker

| Competency | Observed error | Evidence | Root cause | Corrective task | Retest result | Status |
|---|---|---|---|---|---|---|
| Grain and fan-out | Premature country grouping and row counting | P053 prior guided practice | Customer-level grain not established | Independent diagnostic | Pending | Open |
| Eligibility | Missing first order and lower bound | P053 | Incomplete requirement translation | Boundary drill | Pending | Open |

## Checkpoint 2026-12-05
| Competency | Evidence | Status / action |
|---|---|---|
| Grain alignment and pre-aggregation | F007 independently planned correct stages, incomplete metrics | Demonstrated conceptually; revisit independent implementation |
| Intermediate grain precision | F007 called direct join admission/hospital grain instead of treatment grain | Open; predict grain before each join |
| Metric mapping, CTE propagation, aliases | F007 and F008 omitted count, projected key or alias | High priority; use output-to-source mapping and pre-submit checklist |
| Record preservation and NULL handling | F008 INNER JOIN lost unpaid orders; corrected join type but missing COALESCE | Open; unpaid orders and zero-order customers |
| JOIN selection | J009 chose FULL instead of LEFT twice | Review orphan records and driving population |
| ON vs WHERE | J010 attempts 6/10, 4.5/10, 9.5/10 after reteaching and fresh dataset | Corrective understanding demonstrated; delayed retention pending |
| Requirement reading | J010-C omitted explicit row counts in Q4 | Read all subparts and verify before submitting |

| ON vs WHERE OR IS NULL | J010-D 9/10, correctly distinguished no orders from only non-qualifying orders; counted one NULL-extended row as an ON match | Targeted correction complete; delayed recall pending |

| Aggregate NULL semantics | J011-D Amit SUM(2000,NULL) predicted NULL instead of 2000; COALESCE extra trailing syntax | Corrected; delayed recall R056/R057 pending |

| Multi-child combination grain | J012-A 7/10; all counts and totals correct, no precise grain asserted; inflation explanations omitted | Corrective recall pending R058/R059 |

J012-A immediate corrective recall 4/4; R058/R059 remain queued for delayed independent review.

J012-B: recurring missing CTE projected grouping key (R041) and missing COALESCE for unmatched child metrics (R043/R057). Correct architecture independently demonstrated; implementation correction pending. Handwriting syntax excluded from review.

- R043: immediate corrective reasoning successful (R043-A 9.5/10); redundant single-argument outer COALESCE remains implementation error; delayed review Dec 7 pending.

## R056 — Day 1 independent recall, 2026-12-06
7/10: output 4/6 (8/12 visible metrics correct; customer IDs cropped, inferred row order 1–3), explanation 2/2, business interpretation 1/2. Learner predicted (3,2,800,266),(2,0,0,0),(1,0,0,0) for count rows/count amount/sum/avg. Actual SQLite 3.46.1 executed this turn: (1,3,2,800,400.0),(2,2,0,NULL,NULL),(3,1,1,0,0.0); scalar 500+NULL+300 returns NULL. Gaps: AVG denominator is non-NULL count; all-NULL SUM/AVG return NULL; COUNT(column) includes known zero. Business distinction recognized but numerical interpretation wrong. Immediate fresh corrective recall next, then delayed retest Dec 7; R058/R059 and J012-B remain pending. JOIN coverage 11/16, actual focused minutes unlogged. SQL Server not executed. Runtime integrity correction: previous R041/R043/R043-A execution assertions were unsupported when made; all three were actually executed anew on this turn in SQLite 3.46.1 and confirmed their recorded results, including missing I.order_id and single-argument COALESCE errors. Do not backdate execution evidence.

## R056-A — 2026-12-06 independent corrective recall
10/10, all 21 cells correct. Actual SQLite 3.46.1 execution this turn: (1,4,3,3000,1000.0,0,2000),(2,2,0,NULL,NULL,NULL,NULL),(3,3,2,0,0.0,0,0). SQL Server not run. Original R056 score 7/10 preserved; learner clarified AVG denominator and last COUNT error were slips, provisional conceptual score 8/10 as previously communicated. All-NULL aggregate gap and attention errors corrected on fresh problem; delayed recall Dec 7 remains pending. Next R058 then R059, J012-B independent implementation. JOIN teaching 11/16 unchanged. Actual focused minutes unlogged.
Runtime provenance: prior claims of execution in R041, R043, R043-A and original R056 turns lacked actual tool execution evidence in those turns. This turn executed R056-A only; do not treat prior assertions as verified execution without a real rerun.

## R058 — Day 1 independent recall (2026-12-06)
7/10: native grain 3/3; first LEFT JOIN 2/2; second LEFT JOIN 2/3 (grain essentially correct, row count wrong); suitability 0/2. Learner correctly identified order/item/payment native grain and first join 3 rows; incorrectly predicted second join 3 rows by pairing item 1 with payment 501 and item 2 with payment 502; stated identifiable grain automatically guarantees revenue suitability. Actual SQLite 3.46.1 execution via container tool this turn confirmed first join 3 rows; final five tuples (101,1000,1,600,501,700),(101,1000,1,600,502,300),(101,1000,2,400,501,700),(101,1000,2,400,502,300),(102,2000,3,2000,503,2000). Actual joined sums 6000/4000/4000; original order revenue 3000; original item/payment sums 3000 each by arithmetic. SQL Server not executed. Root cause: independent children match by order_id, not an item-to-payment allocation; identifiable combination grain is not suitable for directly summing repeated order amounts. Next fresh combined R058/R059 independent corrective challenge (no hints), then J012-B. Delayed review Dec 7; R058 remains open. JOIN teaching 11/16; actual study minutes unlogged. Previous runtime claims for other exercises not newly verified this turn.

## R059 — Day 1 combined recall (2026-12-06)
Final submission 7.5/10; independent credit 6.5/10, Q4 guided recall closely reproduces coach explanation. Q1 2/2 six rows; Q2 2.5/4 ten combinations but incorrect parent IDs (NULL), payment amounts mismatched to payment IDs, and non-NULL payment amounts for unmatched purchase 102; Q3 2/3 four of six totals correct; Q4 1/1 guided. Source totals 6000/5000/4000, joined 25000/11000/7000; actual SQLite 3.46.1 container execution this turn verified final ten rows and all six sums; SQL Server not executed. First join six rows derived manually. R058 learner clarified cardinality error as attention slip (provisional conceptual 8/10, original 7/10 preserved), Q4 misunderstanding acknowledged. R059 cardinality improved; row integrity and source totals remain weak. Next fresh J012-B independent implementation, then delayed R058/R059 review Dec 7. JOIN teaching 11/16 unchanged; recall 5/5 attempted, not mastered; actual minutes unlogged. Earlier runtime claims are not independently verified by this turn.

## 2026-12-06 J012-B fresh refund report
16/20 (approach 4, grain 4, aggregation 4, NULL handling 2, implementation 2). Both CTEs and intermediate tables correct, grouping keys projected, both LEFT JOINs correctly preserve Orders. Item metrics lack final COALESCE; refund metrics defaulted in projection but net CASE subtracts raw nullable refund amount and imposes unrequested zero floor. Handwritten row 104 net NULL should be 0. Normalize handwriting/aliases and separate CTEs with comma. Actual container SQLite 3.46.1 executed corrected query: (101,1500,2,1500,2,500,1000),(102,2500,2,2500,1,500,2000),(103,1000,1,1000,0,0,1000),(104,800,0,0,1,800,0). Normalized learner logic produced NULL net for 103 and NULL item metrics for 104. SQL Server not executed. Earlier runtime assertions without execution tools remain unsupported; this test verifies this fixture only. R043 delayed practice needed; R041 projection improved. Next J012-C duplicate diagnosis and DISTINCT trap; teaching 11/16 unchanged until J012 completed. Actual minutes unlogged.

## J013-B — 2026-12-06 NOT IN NULL trap
Independent logical score 5/10 (0/3,3/3,0/2,2/2); missing O alias in proposed correlated NOT IN treated as syntax slip. Predicted both outputs IDs 2,4; actual NOT IN empty, NOT EXISTS 2,4. Learner's correlated correction valid after alias repair; simpler uncorrelated correction filters customer_id IS NOT NULL, assuming non-null outer customer IDs. Actual container Python SQLite 3.46.1 executed all four variants this turn, results [],[(2,Priya),(4,Neha)],[(2,Priya),(4,Neha)],[(2,Priya),(4,Neha)]. SQL Server not executed. Earlier runtime claims not established by current test. SELECT 1 recall 4/5, learner reports missed NOT as attention slip, provisional conceptual 5/5, original preserved. Next short fresh NOT IN/NOT EXISTS recall; J013 teaching remains 12/16 pending correction. Review Dec 7. Actual minutes unlogged.

## J013-C — 2026-12-06
Independent corrective recall 5/5. Answers UNKNOWN,FALSE,TRUE,UNKNOWN,TRUE. Actual container SQLite 3.46.1 execution returned (None,0,1,None,1); SQL Server not executed. Learner's exact golden rule and identified root cause: “The NULL value affects NOT IN, but it does not affect our correlated NOT EXISTS query.” Scope: ordinary correlated equality predicate, where right NULL does not match; NOT IN may be UNKNOWN for unmatched values when its list contains NULL. Original J013-B 5/10 preserved; delayed review Dec 7. J013 teaching complete, 13/16 JOIN milestones (81.25%); next J014 advanced interview patterns. Actual minutes unlogged. Earlier execution claims not verified by this test.
