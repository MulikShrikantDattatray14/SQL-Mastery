# Source vs JOIN-generated NULL

Source NULL exists in a matching source row; outer-join-generated NULL indicates no qualifying match on the non-preserved side. Use a guaranteed non-null right-side identifier to distinguish these situations. For a LEFT JOIN on customer ID with no additional filters, WHERE O.order_id IS NULL identifies customers with no matching order if order_id is non-null in source rows. A nullable measure such as order_amount IS NULL also selects existing orders whose amount is missing. If ON includes filters, the identifier test finds customers with no qualifying order, not necessarily no orders ever.

Fixture: Customers 1 Rahul, 2 Priya, 3 Amit, 4 Neha; Orders (101,1,1500), (102,2,NULL), (103,3,2000). Actual SQLite 3.46.1: amount IS NULL returns 2/Priya and 4/Neha; order_id IS NULL returns only 4/Neha. SQL Server untested.

## Golden rule — JOIN-R053

**The critical distinction is missing information versus missing matching records.**
