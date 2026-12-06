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
