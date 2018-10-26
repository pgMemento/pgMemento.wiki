![alt text](https://github.com/pgMemento/pgMemento/blob/master/material/pgmemento_logo.png "pgMemento Logo")

**pgMemento** provides an audit trail for DML and DDL changes inside a PostgreSQL database. The logged information is bound to table events and transactions and not to timestamp fields, which are often used by other audit trail solutions to specify the validity interval of a tuple. Managing logs with transactions allows for rolling back events selectively by keeping the database consistent.

# How does it work

pgMemento uses triggers to track the changes. The OLD and the NEW version of a tuple are accessable inside the corresponding trigger procedures. pgMemento only takes the OLD version as the recent state can be queried from the table. It goes even further in a way that only values from changed columns are logged, e.g. a delta between OLD and NEW in case of a UPDATE event. This saves up disk space and makes rollbacks easier.

Logging only fragments can produce sparsely filled history/audit tables. Using a semistructured data type like JSONB can make the data logs more compact. In general, using JSONB for auditing has another big advantage: The audit mechanism (triggers and audit tables) does not need to adapt to schema changes. You do not need history tables for each audited table (sometimes also called 'shadow tables'). All logs can be written to one central table with a JSONB field. 

![alt text](https://github.com/pgMemento/pgMemento/blob/master/material/generic_logging.png "Generic logging")

To trace different versions of a tuple in the log table a surrogate key is created in each audited table called `audit_id`. It is easier than relying on a table's primary key which can be defined on multiple columns
and for different data types. Audit_ids are unique in a (single node) database.

# Key features

* Generic audit trail that handles schema changes
* Clear separation of transactions, events and logged data
* On-the-fly queries of historic tuples
* Restoring of former table or schema states in a separate database schema incl. constraints and indexes
* Reverting previous DML and DDL events
* Logs can be dropped without affecting the versioning mechanism
