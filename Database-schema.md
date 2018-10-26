As of version 0.6 the `pgmemento` schema consist of 5 log tables and 2 view:
* `TABLE audit_column_log`: Stores information about columns of audited tables (DDL log target)
* `TABLE audit_table_log`: Stores information about audited tables (DDL log target)
* `TABLE row_log`: Table for data log (DML log target)
* `TABLE table_event_log`: Stores metadata about table events related to transactions (DML log target)
* `TABLE transaction_log`: Stores metadata about transactions (DML log target)
* `VIEW audit_tables`: Displays tables currently audited by pgMemento incl. information about the transaction range
* `VIEW audit_tables_dependency`: Lists audited tables in order of their dependencies with each other

The following figure shows how the log tables are referenced with each other:
![alt text](https://github.com/pgMemento/pgMemento/blob/master/material/log_tables.png "Log tables of pgMemento")