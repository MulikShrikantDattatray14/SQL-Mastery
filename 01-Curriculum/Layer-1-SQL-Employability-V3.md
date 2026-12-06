# Governing sequence amendment — 2026-12-07
Learner explicitly requires completing the current JOIN sequence and its independent mastery checks first, then restarting from SQL-F01 — Database introduction (not Q003-C as the starting point). Follow the approved competency-map order at Layer 1 depth: fundamentals, functions/aggregation, JOINs retention and any remaining gaps, CASE/sets, subqueries/CTEs, windows, interview patterns, production SQL, final assessments. Previously taught units receive fresh diagnostics and corrective teaching as needed; preserve every original score and revision obligation, including Q003-C at its appropriate position. No unnecessary repetition of independently retained mastery, no skipping unverified fundamentals, no arbitrary topic jumps; spaced recall and prerequisite correction remain allowed. Dates provisional; no advancement based only on time. Current immediate checkpoint unchanged: delayed recall then J014-C. No learning credit for this amendment.

---

# SQL Layer 1 — Employability Mastery V3.0
Approved 2026-12-06. Start 2026-12-07. Target competitive INR 20 LPA+ opportunities, not guaranteed salary. 72 focused hours (12 six-hour equivalents, 13 calendar days provisionally Dec 7–19); 6h Mon–Sat, 3h Sunday. All existing V2 148 units and historical learning preserved. Pareto prioritization, not arbitrary 20% quota. Only SQL primary until exit gate; earlier subject work queued. No new learning credit.

## Approved high-impact modules
1. Foundations (6h): database/relational basics, types including precision/scale, keys/constraints, DDL/DML, SELECT/DISTINCT, filters/predicates, NULL/3VL, sorting/limiting, aliases/calculations, logical order. Diagnostic-first; Q003-C pending.
2. Functions and aggregation (6h): COUNT/SUM/AVG/MIN/MAX, NULL/empty groups, DISTINCT traps, GROUP BY/HAVING, COALESCE/NULLIF/ISNULL, safe ratios, strings, conversion, dates, rounding, cleaning.
3. JOINs (12h): J001–J016, all major joins, multi-table grain/cardinality, ON vs WHERE, NULL, fan-out, preaggregation, semi/anti joins, non-equi/range/temporal joins, boundaries, comprehensive assessment and retention. Existing teaching 13/16; next J014-C. J008-G, FULL emulation, SELF retention, J011-A pending.
4. CASE and sets (6h): simple/searched CASE, branches/order/ELSE/NULL, conditional aggregation/bucketing, UNION/UNION ALL/INTERSECT/EXCEPT, compatibility/duplicates/NULL, set vs JOIN.
5. Subqueries and CTEs (6h): scalar/multi-row, correlated/noncorrelated, EXISTS/NOT EXISTS, IN/NOT IN, SELECT 1, derived tables, nested/multiple CTEs, multistage transformation and rewriting.
6. Windows (12h): OVER, partition/order, ROW_NUMBER/RANK/DENSE_RANK, LAG/LEAD, aggregate windows, ROWS/RANGE, frame boundaries, running/rolling, FIRST/LAST_VALUE, filtering, ties and deterministic order.
7. Interview patterns (12h): nth-highest/top-N/group, duplicates, latest/first/last records, missing transactions, multi-table revenue, running/rolling, MoM/YoY, streaks/gaps and islands, conditional metrics, effective-date matching, reconciliation, weighted averages/ratios, basic retention, multistage reports.
8. Production SQL (6h): views/temp tables, transactions/ACID, indexes/plans/basic optimization, incremental loads/watermarks, inserts/updates/upsert/MERGE, deduplication, quality/idempotency, injection prevention, dialects. SQLite and SQL Server initially; actual runtime claims only when tested.
9. Final assessment (6h): fresh mixed independent coding, two mocks (can span earlier sessions), weakness and delayed recall checks.

## Schedule
| Date | Hours | Focus |
|---|---:|---|
|Dec 7|6|JOIN weakness repair/J014-C|
|Dec 8|6|J015/J016, J008-G, SELF/FULL emulation|
|Dec 9|6|Foundations incl Q003-C and due recall|
|Dec 10|6|Functions and aggregation|
|Dec 11|6|CASE and sets|
|Dec 12|6|Subqueries and CTEs|
|Dec 13|3|Windows part 1|
|Dec 14|6|Windows part 2|
|Dec 15|6|Windows 3h + patterns 3h|
|Dec 16|6|Patterns|
|Dec 17|6|Patterns 3h + production 3h|
|Dec 18|6|Production 3h + mock 3h|
|Dec 19|3|Final gate; spare 3h corrective or Python if ready|

## Dec 7 — Day 1
| Block | Minutes | Status |
|---|---:|---|
|Delayed independent recall R043/R056/R058/R059 and NOT IN NULL trap|60|Planned|
|J014-C fresh range JOIN corrective assessment (no hints)|30|Planned|
|Targeted correction: half-open boundaries, overlapping ranges, unmatched records and LEFT JOIN fan-out|60|Planned|
|Independent multi-child JOIN and NULL-safe metric coding (fresh datasets)|90|Planned|
|Independent advanced JOIN practice: non-equi and temporal matching, boundary cases|60|Planned|
|Timed mixed JOIN assessment, verify outputs and diagnose errors|30|Planned|
|Review, revision queue and GitHub evidence sync|30|Planned|
Total 360 minutes. One concept/question at a time, no hints before attempt. Planned targets are not actual time; no completion credited. Day 1 allocation is coach-selected within approved scope; adapt to actual weakness evidence. If J014-C reveals gaps, repair prerequisites before progressing. Dec 9 R041/R028 recall retained. Python F01 and deferred C9 and DM-F01 queued, not dropped.

## Exit gate
55–80 fresh questions adaptive (10–15 basic, 25–35 medium, 15–20 hard, 5–10 mixed; avoid double counting). Multiple fresh medium >=90%, hard >=80%; two independent mocks; correct grain, population, NULLs, duplicates, boundaries, business metrics; explain alternatives; actual runtime validation where available; delayed recall twice including day 7+; no unresolved critical gaps. Timing targets basic 3–5m, medium 10–15m, hard 20–30m, complex 30–45m, not employer requirements. Extend if necessary; later-taught concepts requiring day-7 recall may extend transition or remain explicitly pending during Python revision, no false mastery claim. Existing 59 revision concepts, 20 indexed, R001–39 backfill pending. Source inventory PNP 205 and BossCoder reported 126; complete atomic source reconciliation and exact question selection pending. All original concepts retained across layers. Deferred examples L2 recursive CTE/hierarchies, advanced grouping, distributions/percentiles, complex cohorts/sessionization, advanced SCD/MERGE; L3 advanced plans/indexes/partition/concurrency; L4 deep internals/programmability. No new runtime test.
