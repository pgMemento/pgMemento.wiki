## Ideas for v0.7

* Build a pgMemento PostgreSQL extension
* Remove OID columns in `audit_table_log` and `table_event_log` to keep audit trail [in sync](https://github.com/pgMemento/pgMemento/wiki/Current-pitfalls#audit-trail-will-be-out-of-sync-after-dump-and-restore) with the data.
* Add a timestamp column to `table_event_log` and feed it with `statement_timestamp()`. This way multiple events of the same type can be logged per transaction.
* Have an `audit_schema_log` table to control for which schemas pgMemento has been initialized and where to handle CREATE TABLE events
* But, what to do with ALTER TABLE ... SET SCHEMA?
* Table partitioning strategy for `row_log` table (maybe [pg_pathman](https://github.com/postgrespro/pg_pathman) can help)
* More [testing](https://github.com/pgMemento/pgMemento/wiki/Testing)

## General ideas

* [Branching](https://github.com/pgMemento/pgMemento/wiki/Branching) strategy
* Abandon triggers and go for logical decoding
* Can I use WAL to create the same audit trail?