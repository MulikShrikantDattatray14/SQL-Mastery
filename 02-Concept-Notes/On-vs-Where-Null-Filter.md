# ON vs WHERE — NULL filter trap

For a LEFT JOIN, ON determines eligible matching pairs; a preserved row with zero eligible matches receives one NULL-extended row. WHERE subsequently retains only TRUE predicates. Ordinary deterministic predicates in a simple INNER JOIN can be moved between ON and WHERE without changing the result. Do not generalize this equivalence to outer joins.

With Customers IDs 1–4 and Orders (order_id, customer_id, amount) = (101,1,1500), (102,1,500), (103,2,800), (104,3,2000), compare:

```sql
-- A: filter in ON
FROM Customers C LEFT JOIN Orders O
ON C.customer_id=O.customer_id AND O.order_amount>=1000
-- B: filter in WHERE
FROM Customers C LEFT JOIN Orders O
ON C.customer_id=O.customer_id
WHERE O.order_amount>=1000
-- C: WHERE plus unmatched-key check
FROM Customers C LEFT JOIN Orders O
ON C.customer_id=O.customer_id
WHERE O.order_amount>=1000 OR O.order_id IS NULL
```

A yields 4 rows (1,2,3,4); B yields 2 (1,3); C yields 3 (1,3,4). Actual execution verified on SQLite 3.46.1 in J010-D; SQL Server untested. Assume order_id is non-null in real orders. Customer 2 has an order but fails both WHERE disjuncts; customer 4 has no order and survives C because UNKNOWN OR TRUE = TRUE. For A, only customers 1 and 3 qualify during matching; customers 2 and 4 are added by outer preservation. Rejected right rows do not individually generate null rows.

R050: WHERE ... OR right_key IS NULL is not generally equivalent to an ON filter. Retest using fresh data.
