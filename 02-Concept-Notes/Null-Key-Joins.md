# NULL-key joins

Ordinary equality involving NULL gives UNKNOWN (standard SQL semantics); ON admits TRUE pairs only. Explicit null-safe matching: `ON A.join_key = B.join_key OR (A.join_key IS NULL AND B.join_key IS NULL)`. SQLite also supports `A.join_key IS B.join_key`; SQL Server 2022+ supports `IS NOT DISTINCT FROM`. Null-safe matching is not automatically correct for missing identifiers; it can cause fan-out.

Fixture A(id,key): (1,10),(2,20),(3,NULL),(4,NULL),(5,30). B: (101,10),(102,20),(103,NULL),(104,NULL),(105,40). Ordinary LEFT 5, FULL 8; null-safe INNER 6, LEFT 7. NULL group creates 2×2=4 pairs. Null-safe LEFT A IDs 1,2,3,3,4,4,5. Actual Python sqlite3 version 3.46.1 verified all four outputs. SQL Server untested.

Three-valued logic: comparisons with NULL are UNKNOWN; IS NULL and IS NOT NULL test missingness. WHERE keeps TRUE only. UNKNOWN AND FALSE = FALSE; UNKNOWN OR TRUE = TRUE; NOT UNKNOWN = UNKNOWN. J011-A assessment deferred.
