# Block 1 — Important learnings — Complete revision notes
Closed 2026-12-10. Reconstructed from the verified Revision-Queue.md Block 1 closure and assessment records; not a verbatim recovered chat transcript.

## R043 — NULL-safe arithmetic
A missing grouped row is different from an existing group with NULL aggregate. LEFT JOIN can introduce NULL after the CTE. For a known order amount and absent payments, use order_amount - COALESCE(total_paid,0), not COALESCE(order_amount-total_paid,0). Default each operand only when the business definition permits. Example: 1500 minus missing payment is 1500, not 0.

## R056 — Aggregate semantics
COUNT(*) counts rows, COUNT(amount) counts non-NULL values including zero. SUM, AVG, MIN, MAX ignore NULL and yield NULL when no known values exist. AVG divides by non-NULL count, not row count. For 500,NULL,300: count rows 3, count amount 2, sum 800, average 400. COALESCE(SUM(amount),0) may conceal the distinction between no known values and known zero. Scalar arithmetic with NULL returns NULL.

## R058/R059 — Grain and fan-out
Identify native grain, join key, expected cardinality and target grain. A combination grain can be valid yet unsuitable for parent-level totals. Independent children match through their shared parent, not through an invented one-to-one allocation. Two items and three payments yield six pairs; a LEFT JOIN contributes one NULL-extended row when no matches exist. Each parent's amount repeats per pair. Each child metric repeats according to other child multiplicities. Preserve keys and amounts accurately when tracing rows. Aggregate each independent child at the intended join key before combining financial metrics.

## Semi/anti joins — NOT IN versus NOT EXISTS
EXISTS filters without multiplying outer rows; NOT EXISTS tests absence of qualifying matches. SELECT 1 projects a constant and is conventional, not inherently faster. For a non-NULL outer key and right list containing NULL, NOT IN is FALSE on a match and UNKNOWN on a nonmatch; WHERE keeps only TRUE. Prefer correlated NOT EXISTS when expressing no matching child, or exclude right NULL keys for NOT IN when outer-key assumptions permit. Missing attribution is not proof of no historical transaction.

## J014 — Range joins
JOIN type determines preservation; ON determines match. Adjacent half-open intervals use value >= lower AND value < upper. Include the final upper endpoint only when explicitly required; derive MAX(upper) dynamically when policy requires. Example predicate: value >= lower AND (value < upper OR (upper = (SELECT MAX(upper) FROM Bands) AND value = upper)). LEFT JOIN preserves out-of-range and NULL inputs; apply requested fallback after joining. Validate overlapping reference intervals and output grain. Trace endpoint and exact required projection rather than assuming the predicate's result.

## Mistake prevention and verification
Read requirements, predict cardinality, trace NULLs and boundaries, reconcile source totals, verify SELECT projection, aliases and table references; reserve 30–60 seconds for review. Scores: R043 9.5, R056 provisional 9, R058 8, R059 6.5, NOT IN/EXISTS 5.5, J014-C 7.75; mean 77.08%. Guided corrections are not independent mastery. Recall pending for weak areas; consult Revision-Queue.md for dates and historical execution provenance. Block 1 completed, durable mastery pending. SQL Server untested.
