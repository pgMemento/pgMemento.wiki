To upgrade from v0.5 to v0.6 simply run the `UPGRADE_v05_to_v061.sql` script with psql from inside a shell enviroment.

`psql -h localhost -p 5432 -U my_user -d my_database -f UPGRADE_05_to_V061.sql`

It will replace all functions and alters/updates the log tables. The script should finish with the message _"pgMemento upgrade completed!"_.

**_Note:_** The replacement of trigger functions will drop the table triggers as well. So, during the upgrade there will be a very short gap of milliseconds where data changes are not logged.

## Breaking changes

* Foreign key on `transaction_id` column (int) in `table_event_log` now references `transaction_log.id` instead of `txid` column (bigint). Reflect change in funtion arguments and range columns addressing the transaction ID.
* Changed bounds behaviour for `txid_range` columns in `audit_table_log` and `audit_column_log` from `'[)'` to `'(]'` to better suite restore queries
* Changed all flag arguments in functions from integer to boolean