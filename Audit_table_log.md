The `pgmemento.audit_table_log` table stores information about audited tables, which is important when restoring a whole schema or database. It contains the following columns:
* `id SERIAL`: Primary Key
* `relid OID`: The table's OID to trace a table when changed
* `schema_name TEXT NOT NULL`: The schema the table belongs to
* `table_name TEXT NOT NULL`: The name of the table
* `txid_range numrange`: Stores the transaction IDs when the table has been created and dropped

The `txid_range` column is probably the most interesting here. The numbers within the ranges refer to the ID values in the `pgmemento.transaction_id` table. The lower boundary is exclusive (`(`), the upper boundary inclusive (`]`). Think about it like this: When the first transaction which created the table occurred, the table did not exist so far. When the table is dropped it exists during the final transaction. If the table still exists the upper boundary is not set (it's NULL).

PostgreSQL offers some cool operators for range types which are useful for restoring previous database states. To query all tables that existed during a given transaction ID use the containment operator `@>`. Tables that got created during this ID will not be returned as the lower boundary is exclusive. If you use a transaction ID range to filter tables use the intersection operator `&&`. When filtering by the `txid_range` column, the ID values need to be of type NUMERIC.

## Rename events

When a table is renamed it has a similar effect to the content of the `audit_table_log` like dropping the table. The transaction ID of the RENAME TABLE event is saved as the upper boundary and a new row is inserted using the same ID as the lower boundary. Through the `relid` column you can still tell that it's the same table.

Some functions in pgMemento that allow for filtering by a transaction ID range have to deal with renamed tables. These functions take up the table OID instead of explicit table and schema names. To get the OID simply cast the table name to `::regclass::oid`. This will only work, if the table still exists. To get the OID of a historic table use the `pgmemento.audit_table_check` function. It returns many different parameters which can be helpful for restore workflows, e.g. the OID, the historic table and schema name as well as the ID value from the `audit_table_log`. If the table still exists it also returns values for the current table name, schema name and `audit_table_log` ID. If the table has not been renamed they are the same like the first parameters.

```sql
SELECT
  log_tab_oid,
  log_tab_name,
  log_tab_schema,
  log_tab_id
  recent_tab_name,
  recent_tab_schema,
  recent_tab_id
FROM
  pgmemento.audit_table_check(10, 'table_A', 'public');
```