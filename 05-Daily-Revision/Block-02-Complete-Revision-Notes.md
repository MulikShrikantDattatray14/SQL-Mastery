# Block 2 — Important learnings — Complete revision notes
Closed 2026-12-11. Preserves all seven concept sections of the closure review in standalone study format.

## 1. Overlapping ranges and non-equi JOINs
For valid nonempty half-open intervals, overlap iff A.min_price < B.max_price AND A.max_price > B.min_price. Use A.band_id < B.band_id (unique non-null IDs) to avoid self and mirrored pairs. [0,2000) and [1500,3000) overlap; [1500,3000) and [3000,5000) only touch, not overlap. Read boundary policy carefully. Both comparisons matter; validate intervals before production use.

## 2. LEFT JOIN: ON vs WHERE
LEFT JOIN Orders O ON C.customer_id = O.customer_id AND O.status = 'Completed' retains customers with no qualifying orders. Moving the status predicate into WHERE rejects NULL-extended rows. Original assessment recorded 7 joined rows with ON and 4 with WHERE. Decide required preserved population before placing filters. A right-side NULL-rejecting WHERE filter can remove unmatched rows.

## 3. COUNT and GROUP BY
COUNT(*) counts every joined row; COUNT(C.customer_id) counts non-null parent IDs including repeated and unmatched parents; COUNT(O.order_id) counts non-null matched child IDs at the joined grain; COUNT(DISTINCT O.order_id) counts unique matched orders; SUM(total_orders) combines previously calculated counts. Group by parent ID (and required parent attributes), not nullable child ID, to avoid collapsing unmatched parents into one NULL group. Ensure the count's grain matches the metric.

## 4. Multi-table JOIN fan-out
One order with 2 items, 2 payments and 2 refunds produces 8 joined rows when all independent children join by order_id. Original B2-Q03: 7,9,13 rows across joins. Raw joined vs source totals: order 27500 vs 7500; items 12500 vs 6500; payments 14500 vs 4500; refunds 3500 vs 1000. Successful joins can still inflate metrics; track native grain and multiplicity.

## 5. Pre-aggregation before JOINs
Aggregate independently at the join key and actually reference the aggregated CTEs. B2-Q04 pipeline: raw Installments (transaction grain) -> installments_agg (enrollment grain) -> LEFT JOIN Enrollments and GROUP BY student_id -> intermediate CTE (enrolled student grain) -> LEFT JOIN Students (all registered students). SUM previously computed counts rather than COUNT them. Equal legitimate transaction values must remain included.
Example:
```sql
WITH installments_agg AS (
 SELECT enrollment_id, COUNT(installment_id) AS total_installments,
 SUM(paid_amount) AS total_paid_amount
 FROM Installments GROUP BY enrollment_id
), intermediate AS (
 SELECT E.student_id, COUNT(E.enrollment_id) AS total_enrollments,
 SUM(E.course_fee) AS total_course_fee,
 SUM(I.total_installments) AS total_installments,
 SUM(I.total_paid_amount) AS total_paid_amount
 FROM Enrollments E LEFT JOIN installments_agg I
 ON E.enrollment_id = I.enrollment_id GROUP BY E.student_id
)
SELECT S.student_id,S.student_name,
 COALESCE(I.total_enrollments,0) AS total_enrollments,
 COALESCE(I.total_course_fee,0) AS total_course_fee,
 COALESCE(I.total_installments,0) AS total_installments,
 COALESCE(I.total_paid_amount,0) AS total_paid_amount,
 COALESCE(I.total_course_fee,0)-COALESCE(I.total_paid_amount,0) AS outstanding_fee
FROM Students S LEFT JOIN intermediate I ON S.student_id=I.student_id
ORDER BY S.student_id;
```
Original fixture output: (1,Arjun,2,1000,3,700,300); (2,Neha,1,800,0,0,800); (3,Karan,0,0,0,0,0).

## 6. NULL-safe financial calculations
COALESCE(fee,0)-COALESCE(paid,0) differs from COALESCE(fee-paid,0). Fee 800 and paid NULL -> 800 vs 0; fee 1000 and paid 700 -> 300 both; both NULL -> 0 both. Apply business defaults before arithmetic. Do not invent a zero floor for overpayments.

## 7. Duplicate amounts vs duplicate records
Enrollments 101 and 102 both fee 500: SUM(fee)=1000, SUM(DISTINCT fee)=500. DISTINCT amounts are not a general fan-out remedy. Preserve transaction identity and aggregate at the proper grain.

## Mistake prevention / retention
Review business requirements, driving table and grain, JOIN references and equality predicates, count/grouping ownership, NULL defaults, aliases, separators, output columns and sort order. Q01 implementation 6.5/10 -> 9/10; Q02 independent 7.5 -> guided 10; Q03 first pass 8 -> guided 10; Q04 independent logical 10/10 with syntax normalization. Comparable Q02–Q04 independent mean 85%. Retain delayed recall and executable accuracy checks; full JOIN mastery not certified. Revision-Queue.md contains original scores and verification history; this notes file does not independently establish runtime execution.
