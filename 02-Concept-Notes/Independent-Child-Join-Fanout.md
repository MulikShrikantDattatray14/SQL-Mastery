# Independent child JOIN fan-out

When independent item and payment children join to an order by order_id, matched output grain is one row per order-item-payment combination, not an actual allocation of a payment to an item. For independent LEFT JOINs, per-parent output count is max(1,item count) × max(1,payment count). Order metrics repeat across all combinations; item metrics repeat across payments; payment metrics repeat across items. An identifiable grain is not necessarily the correct business grain.

Fixture orders 101=1000, 102=2000; items (1,101,600),(2,101,400),(3,102,2000); payments (501,101,700),(502,101,300),(503,102,1200),(504,102,800). Actual SQLite 3.46.1 verification: source totals each 3000; final 6 rows, order sum 8000, item sum 6000, payment sum 4000. SQL Server untested. Corrective recall R058/R059 pending.
