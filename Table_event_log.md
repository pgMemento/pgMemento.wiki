The `pgmemento.table_event_log` table stores metadata about different kind of events happing during one transaction against one table. Like transactions, they are inserted by the `pgmemento.log_table_event` function called from [table triggers](https://github.com/pgMemento/pgMemento/wiki/DML-logging) or [event trigger](https://github.com/pgMemento/pgMemento/wiki/DDL-logging). Each event type is only logged once. There is a UNIQUE constraint defined for the combination of `transaction_id`, `table_name`, `schema_name` and `op_id`. The log table contains the following columns:
* `id SERIAL`: The Primary Key
* `transaction_id INTEGER NOT NULL`: Foreign Key to `transaction_log` table 
* `op_id SMALLINT NOT NULL`: ID of event type
* `table_operation VARCHAR(18)`: Text for of event type
* `table_name TEXT`: Name of table that fired the trigger
* `schema_name TEXT`: Schema of firing table
