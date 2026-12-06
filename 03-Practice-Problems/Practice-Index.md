# Practice index

| ID | Source/reference | Concepts | Difficulty | Attempt date | Approach /10 | Independent/guided | Time | Verification evidence | Reattempt due |
|---|---|---|---|---|---|---|---|---|---|

Historical backfill incomplete; initial concept-linked entries below. Existing question banks remain in their original repositories. Record links; preserve original learner attempts and final verified solutions separately.

## Starter practice mapping — 2026-12-05
| ID | Source | Primary concept | Outcome | Evidence / next action |
|---|---|---|---|---|
| J010-C | Coach | SQL-JOIN-010 | Independent 9.5/10 | Delayed recall |
| J010-D | Coach | SQL-JOIN-010 | Diagnostic 9/10, intermediate table provided | Delayed recall |
| J011-B | Coach | SQL-JOIN-011 | Independent 9/10 | Delayed recall |
| J011-C | Coach | SQL-JOIN-011 | Independent 9/10 | Delayed recall |
| J011-D | Coach | SQL-JOIN-011 | 9.25/10 submitted; 9.75/10 typo-adjusted | SUM recall |
| J012-A | Coach | SQL-JOIN-012 | Independent 7/10; immediate guided recall 4/4 | Fresh retest |
| J012-B | Coach | SQL-JOIN-012 | Approach 9/10 provisional; corrected solution supplied | Fresh independent implementation pending |
| P053 | PNP | SQL-JOIN-012; date eligibility, aggregation | Historical guided attempt, not independent mastery | Reopen exact source before practice |
| J008-G | Coach | SQL-JOIN-012 | Independent reattempt pending | Supplier report |

See [assessment history](../07-Assessments/Join-Assessment-Summary-2026-12-05.md). PNP/BossCoder full item classification pending; no fabricated mappings. Source questions may have multiple tags; count each unique question once in global coverage.

- R043-A | Product stock and sales | independent corrective | 9.5/10 | R041/R043 | [Evidence](../05-Daily-Revision/Revision-Queue.md#r043-a--2026-12-06-corrective-practice)

- R056-A | Employee bonus aggregate NULL behavior | independent corrective recall | 10/10 | R056 | [Evidence](../05-Daily-Revision/Revision-Queue.md#r056-a--2026-12-06-independent-corrective-recall)

## 2026-12-06 J012-B fresh refund report
16/20 (approach 4, grain 4, aggregation 4, NULL handling 2, implementation 2). Both CTEs and intermediate tables correct, grouping keys projected, both LEFT JOINs correctly preserve Orders. Item metrics lack final COALESCE; refund metrics defaulted in projection but net CASE subtracts raw nullable refund amount and imposes unrequested zero floor. Handwritten row 104 net NULL should be 0. Normalize handwriting/aliases and separate CTEs with comma. Actual container SQLite 3.46.1 executed corrected query: (101,1500,2,1500,2,500,1000),(102,2500,2,2500,1,500,2000),(103,1000,1,1000,0,0,1000),(104,800,0,0,1,800,0). Normalized learner logic produced NULL net for 103 and NULL item metrics for 104. SQL Server not executed. Earlier runtime assertions without execution tools remain unsupported; this test verifies this fixture only. R043 delayed practice needed; R041 projection improved. Next J012-C duplicate diagnosis and DISTINCT trap; teaching 11/16 unchanged until J012 completed. Actual minutes unlogged.

## J012-C — 2026-12-06
Independent 10/10. Actual revenue 4000; direct joined SUM 6000; SUM(DISTINCT amount) 3000; learner correctly explains equal amounts belonging to different orders and proposes pre-aggregating items by order_id. Actual container SQLite 3.46.1 execution this turn returned 4000, (6000,3000), and 4000 after preaggregation; SQL Server not executed. R028 recall successful; delayed review Dec 9. J012 teaching complete, JOIN teaching 12/16 (75%); mastery pending R043 and independent retention. Next J013 semi/anti joins. Actual minutes unlogged. Prior runtime claims not verified by this execution.

## J013-A — 2026-12-06
Independent 10/10 (3/3 INNER vs semi, 2/2 cardinality, 5/5 NOT EXISTS). Correct correlated predicate O.customer_id=C.customer_id AND O.order_id>101. Actual container Python SQLite 3.46.1 execution confirmed [(2,'Priya'),(4,'Neha')]. SQL Server not run. Next J013-B NOT IN NULL trap; teaching remains 12/16 until J013 complete. Revision Dec 9 proposed. Earlier execution claims not verified by this test. Actual minutes unlogged.

## J013-B — 2026-12-06 NOT IN NULL trap
Independent logical score 5/10 (0/3,3/3,0/2,2/2); missing O alias in proposed correlated NOT IN treated as syntax slip. Predicted both outputs IDs 2,4; actual NOT IN empty, NOT EXISTS 2,4. Learner's correlated correction valid after alias repair; simpler uncorrelated correction filters customer_id IS NOT NULL, assuming non-null outer customer IDs. Actual container Python SQLite 3.46.1 executed all four variants this turn, results [],[(2,Priya),(4,Neha)],[(2,Priya),(4,Neha)],[(2,Priya),(4,Neha)]. SQL Server not executed. Earlier runtime claims not established by current test. SELECT 1 recall 4/5, learner reports missed NOT as attention slip, provisional conceptual 5/5, original preserved. Next short fresh NOT IN/NOT EXISTS recall; J013 teaching remains 12/16 pending correction. Review Dec 7. Actual minutes unlogged.

## J013-C — 2026-12-06
Independent corrective recall 5/5. Answers UNKNOWN,FALSE,TRUE,UNKNOWN,TRUE. Actual container SQLite 3.46.1 execution returned (None,0,1,None,1); SQL Server not executed. Learner's exact golden rule and identified root cause: “The NULL value affects NOT IN, but it does not affect our correlated NOT EXISTS query.” Scope: ordinary correlated equality predicate, where right NULL does not match; NOT IN may be UNKNOWN for unmatched values when its list contains NULL. Original J013-B 5/10 preserved; delayed review Dec 7. J013 teaching complete, 13/16 JOIN milestones (81.25%); next J014 advanced interview patterns. Actual minutes unlogged. Earlier execution claims not verified by this test.
