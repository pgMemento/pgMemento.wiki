## Ideas for v0.7

* Have an `audit_schema_log` table to control for which schemas pgMemento has been initialized and where to handle CREATE TABLE events
* Restore previous table state also as MATERIALIZED VIEWs
* What to do with ALTER TABLE ... SET SCHEMA?
* Table partitioning strategy for `row_log` table (maybe [pg_pathman](https://github.com/postgrespro/pg_pathman) can help)
* More [testing](https://github.com/pgMemento/pgMemento/wiki/Testing)

## General ideas

* [Branching](https://github.com/pgMemento/pgMemento/wiki/Branching) strategy
* Build a pgMemento PostgreSQL extension
* Abandon triggers and go for logical decoding
* Can I use WAL to create the same audit trail?