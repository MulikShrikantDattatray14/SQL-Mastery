# Aggregates after OUTER JOINs

COUNT(*) counts all joined rows including null-extended rows; COUNT(O.order_id) counts non-null IDs (actual orders only when each order appears once); COUNT(O.order_amount) counts known amounts. SUM ignores NULL values, returning NULL when no non-null inputs exist. Ordinary arithmetic 2000 + NULL differs from SUM over two rows containing 2000 and NULL. COALESCE(SUM(O.order_amount),0) AS total_order_amount replaces NULL result with 0 only if business semantics permit. Keep actual order counts and known amount counts to distinguish no order from missing amounts.

Fixture Customers 1 Rahul,2 Priya,3 Amit,4 Neha; Orders (101,1,1500),(102,1,500),(103,2,NULL),(104,3,2000),(105,3,NULL). LEFT JOIN on customer_id, group by customer_id/name. Actual SQLite 3.46.1 execution in J011-D: rows (id,COUNT(*),COUNT(order_id),COUNT(amount),SUM(amount),COALESCE sum): (1,2,2,2,2000,2000),(2,1,1,0,NULL,0),(3,2,2,1,2000,2000),(4,1,0,0,NULL,0). SQL Server untested. R055–R057.
