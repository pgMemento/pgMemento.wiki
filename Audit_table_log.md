The `pgmemento.audit_table_log` table stores information about audited tables, which is important when restoring a whole schema or database. It contains the following columns:
* id SERIAL: Primary Key
* relid OID: The table's OID to trace a table when changed
* schema_name TEXT NOT NULL: The schema the table belongs to
* table_name TEXT NOT NULL: The name of the table
* txid_range numrange: Stores the transaction IDs when the table has been created and dropped

The `txid_range` column is probably the most interesting here. The numbers within the ranges refer to the ID values in the `pgmemento.transaction_id` table. The lower boundary is exclusive (`(`), the upper boundary inclusive (`]`). Think about it like this: When the first transaction which created the table occurred, the table did not exist so far. When the table is dropped it exists during the final transaction.

PostgreSQL offers some cool operators for range types which are useful for restoring previous database states. To query all tables that existed during a given transaction ID use the containment operator `@>`. Tables that got created during this ID will not be returned as the lower boundary is exclusive. If you use a transaction ID range to filter tables use the intersection operator `&&`.


