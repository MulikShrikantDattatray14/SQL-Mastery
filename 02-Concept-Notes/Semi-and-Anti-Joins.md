# Semi and anti joins

Semi join retains each left row with at least one qualifying right match; anti join retains each left row with none. Neither multiplies left rows due to multiple right matches, nor removes pre-existing left duplicates. SQLite and T-SQL express these with correlated EXISTS and NOT EXISTS. Example: SELECT C.customer_id,C.customer_name FROM Customers C WHERE NOT EXISTS (SELECT 1 FROM Orders O WHERE O.customer_id=C.customer_id AND O.order_id>101); returns Priya and Neha for lesson fixture. Actual SQLite 3.46.1 tested Dec 6. J013-A 10/10. NOT IN NULL comparison pending.
