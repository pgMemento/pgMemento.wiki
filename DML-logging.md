pgMemento uses two logging stages. The first trigger is fired before each statement on each audited table. Every transaction is only logged once in the `transaction_log` table. The row ID is stored in a local transaction variable.

Within the trigger procedure the corresponding table operations are logged as well in the `table_event_log` table. A type of table operation (e.g. INSERT, UPDATE, DELETE etc.) is only logged once per table per transaction. For two or more operations of the same kind, logged data of subsequent events are referenced to the first first event that has been
inserted into `table_event_log`. In the next chapter you will see why this doesn't produce consistency issues. The event ID is written into a transaction variable, too.

The second logging stage is related to the data that has changed. Row-level triggers are fired after each operations on the audited tables. Each row is referenced to an event ID saved in the first step.

For example, an UPDATE command on `table_A` changing the value of some rows of `column_B` to `new_value` will appear in the log tables like this:

_**TRANSACTION_LOG** (columns process_id, client_port not displayed)_

| ID  | txid     | stmt_date                | user_name  | client_name  | application_name  | session_info            |
| --- |:-------- |:------------------------:|:----------:|:------------:|:-----------------:|:-----------------------:|
| 1   | 1000000  | 2018-02-22 15:00:00.100  | felix      | ::1/128      | psql              | {"client_user":"fxku"}  |

_**TABLE_EVENT_LOG**_

| ID  | transaction_id | op_id | table_operation | schema_name | table_name  | table_relid |
| --- |:--------------:|:-----:|:---------------:|:-----------:|:-----------:|:-----------:|
| 1   | 1              | 4     | UPDATE          | public      | table_A     | 44444444    |

_**ROW_LOG**_

| ID  | event_id  | audit_id | changes                  |
| --- |:---------:|:--------:|:------------------------:|
| 1   | 1         | 555      | {"column_B":"old_value"} |
| 2   | 1         | 556      | {"column_B":"old_value"} |
| 3   | 1         | 557      | {"column_B":"old_value"} |

As you can see only the changes are logged. DELETE and TRUNCATE commands would cause logging of complete rows while INSERTs would leave a the `changes` field blank. Thus, there is no data redundancy.
