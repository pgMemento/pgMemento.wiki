## Ideas for v0.8

* Revisit restore algorithms that work both with `old_data` and `new_data` columns of `row_log` table
* Add replay API to repeat certain transactions based on the `new_data` log
* Add more event triggers for schema changes
* How to cope with custom audit_ids not following a global sequence?
* More [testing](https://github.com/pgMemento/pgMemento/wiki/Testing)

## General ideas

* [Branching](https://github.com/pgMemento/pgMemento/wiki/Branching) strategy
* Table partitioning strategy for `row_log` table (maybe [pg_pathman](https://github.com/postgrespro/pg_pathman) can help)
* Abandon triggers and go for logical decoding
* Can I use WAL to create the same audit trail?