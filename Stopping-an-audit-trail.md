Instead of [pausing](https://github.com/pgMemento/pgMemento/wiki/Pause-and-restart-logging) the logging for a table you can also stop and remove an audit trail. This can be done on schema level with `pgmemento.drop` or for a single table with `pgmemento.drop_table_audit`. This will remove all triggers and drop the given `audit_id` column from a given table. The table will then stop to appear in the [audit_tables](https://github.com/pgMemento/pgMemento/wiki/Audit_tables-VIEW) view.
When you stop a table's audit trail you can choose to keep or drop it from the log tables. This is done with the last argument in `pgmemento.drop_table_audit`. TRUE is the default which will maintain the audit trail.
```sql
SELECT pgmemento.drop_table_audit('table_A', 'public', 'audit_trail_id', TRUE);
```

If the audit trail shall remain in the log tables, a final event called 'DROP AUDIT_ID' is logged in the [table_event_log](https://github.com/pgMemento/pgMemento/wiki/Table_event_log) table. It behaves like a TRUNCATE event, hence it gets the same `op_id`. The whole table content is logged in the [row_log](https://github.com/pgMemento/pgMemento/wiki/Row_log) table, although the table still exists. Otherwise, it would be impossible to reference the rows with the `audit_id`s. In the `audit_table_log` and `audit_column_log` the `txid_ranges` of the affected are closed.

## Drop the audit trail *CAUTION*

If you choose to drop the audit trail, then use FALSE as final parameter for `pgmemento.drop_table_audit`. This will call the `pgmemento.delete_audit_table_log` function which removes all references of the given table from `table_event_log`, `row_log`, `audit_table_log` and `audit_column_log`. This might leave some unreferenced logs in the `transaction_log`.