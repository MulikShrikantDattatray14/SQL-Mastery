# JOIN, grain and aggregation foundations

## Core concepts
- Grain: what one row represents; may be a composite business key.
- Primary key identifies rows; foreign key references an eligible unique key. A junction table can have a composite PK made of two FKs. In SQLite explicitly declare NOT NULL for composite PK columns and enable foreign key enforcement.
- Logical relationship cardinality follows business rules; observed matching multiplicity follows current data. A current 1:1 match does not make a permitted 1:N relationship logically 1:1.
- Equality INNER JOIN emits one row per matching pair: sum of left key frequency times right key frequency, excluding NULL equality keys. LEFT JOIN retains unmatched left rows; FULL JOIN also retains unmatched right rows.
- INNER JOIN, LEFT, RIGHT (swap inputs for equivalent LEFT), FULL, CROSS (Cartesian product), SELF (aliases) covered. FULL emulation: left join UNION ALL reverse left join filtered to unmatched left key; UNION alone can discard legitimate duplicates.
- Grain transformation: one-to-many joins can expand detail; GROUP BY summarizes to grouping columns. Window functions alone preserve row grain.
- Native metric grain: order amount belongs to order; item quantity belongs to item. Repeating an order across item rows inflates its SUM, even after grouping by customer.
- Grain alignment is choosing compatible detail for a business requirement. Pre-aggregation is one technique, not compulsory for all joins.
- Single-stage aggregation groups raw rows directly to requested grain. Multi-stage aggregation summarizes intermediate grains and rolls up to final grain.
- COUNT(column) counts non-null occurrences; COUNT(DISTINCT column) counts unique non-null values; COUNT(*) counts rows. SUM of additive precomputed counts rolls them up; COUNT of those counts counts records, not their values. Distinct counts and averages need special care.
- SUM(DISTINCT amount) can undercount different orders with the same amount. Deduplicate by business identity, not measure value.
- A 1:1 join can still lose unmatched records with INNER JOIN. Validate population as well as multiplicity.

## Example pattern (SQLite / SQL Server)
```sql
WITH item_summary AS (
  SELECT order_id, COUNT(*) AS item_count, SUM(quantity) AS total_quantity
  FROM Order_Items
  GROUP BY order_id
)
SELECT o.customer_id, COUNT(o.order_id) AS total_orders,
       SUM(COALESCE(i.item_count,0)) AS total_items,
       SUM(COALESCE(i.total_quantity,0)) AS total_quantity,
       SUM(o.order_amount) AS total_amount
FROM Orders o
LEFT JOIN item_summary i ON o.order_id = i.order_id
GROUP BY o.customer_id;
```
Assumes Orders has unique order_id; retains orders without items, not customers without orders. Illustrative query, not executed here.

## Query planning checklist
1. Read required output columns and population.
2. Identify input grains, keys and native metric grains.
3. Identify final grain.
4. Predict join matches, intermediate grain and fan-out.
5. Select transformations and aggregate functions.
6. Implement and verify row counts, totals, unmatched records and equal-valued distinct business events.

## Revision / competency notes
- F001 grain, F002 keys, F004 join output cardinality: conceptual checks passed.
- F003 logical versus observed cardinality: corrected through guided follow-up; retention pending.
- F005 grain transformation: demonstrated, with clarification that grouped detail is not automatically retained.
- F006/F006-A/B metric grain and fan-out: corrective conceptual check passed.
- Concepts 08–11 grain alignment, pre-aggregation, multi-stage aggregation and aggregate selection: taught; independent application pending.
- J008-G supplier report: previous attempt missed total amount and overcounted orders; independent reconstruction pending.
- Practice independent full outer join emulation, self join population and aliases, CTE output schema, COUNT versus SUM, and requirement reading.
- Next: final aggregation assessment, query planning, then J009 mixed multiple-table joins.
- Coverage estimate at checkpoint: 7/12 foundation checkpoints, 8/16 JOIN milestones. Not mastery or a source audit.
