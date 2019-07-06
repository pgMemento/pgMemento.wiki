To upgrade from v0.6 to v0.7 please make sure first that you have update to v0.6.1 already. To check that you can run the following query:

```sql
SELECT table_operation FROM pgmemento.table_event_log  WHERE op_id = 21;
```

If the result is not `ADD AUDIT_ID`, you know you're on v0.6. If there is no such event in the `table_event_log` you can safely run the update to0.7.

Simply run the `UPGRADE_v061_to_v07.sql` script with psql from inside a shell enviroment.

`psql -h localhost -p 5432 -U my_user -d my_database -f UPGRADE_061_to_V07.sql`

It will replace all functions and alter tables `table_event_log` and `audit_table_log` The script should finish with the message _"pgMemento upgrade completed!"_.

## Breaking changes

v0.7 stops relying on OID columns in the log tables. Thus, there are some breaking changes in some function signatures that also required an OID argument.

* `audit_table_check` now returns the `log_id` from `audit_table_log` as first column instead of table OID
* `delete_audit_table_log` works with the new `log_id`
* `delete_table_event_log` now requires table and schema name instead of one OID
* `get_column_list_by_txid_range` replaces `table_oid` argument with `table_log_id`
* `get_txid_bounds_to_table` replaces `table_oid` argument with `table_log_id`
* `log_table_event` second `table_oid` argument is replaced by arguments `tablename` and `schemaname`
* `restore_record_definition` replaces `table_oid` argument with `table_log_id`