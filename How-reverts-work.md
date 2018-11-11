The logged information can be used to revert certain transactions that happened in the past. Reinsert deleted rows, remove imported data, reverse updates etc. See chapter [What is logged](https://github.com/pgMemento/pgMemento/wiki/What-is-logged) for the full list of reverser events.

The procedure is called `pgmemento.revert_transaction`. It loops over each row that was affected by the given transaction. For data
integrity reasons the order of operations and entries in the `row_log` table is important. Imagine three tables A, B and C, with B and C referencing A. Deleting entries in A requires deleting depending rows in B and C. The order of events in one transaction can look like this:

```
Transaction ID 1000
1. DELETE from C
2. DELETE from A
3. DELETE from B
4. DELETE from A
```

As said, pgMemento can only log one DELETE event on A. So, simply reverting the events in reverse order won't work here. An INSERT in B requires exitsing entries in A.

```
Revert Transaction ID 1000
1. INSERT into B <-- ERROR: foreign key violation
2. INSERT into A
3. INSERT into C
```

By joining against the [audit_tables_dependency](https://github.com/pgMemento/pgMemento/wiki/Audit_tables_dependency-VIEW) view we can produce the correct revert order without violating foreign key constraints. B and C have a higher depth than A. The order will be:

```
Revert Transaction ID 1000
1. INSERT into A
2. INSERT into B
3. INSERT into C
```

For INSERTs and UPDATEs the reverse depth order is used. Reverting also works if foreign keys are set to `ON UPDATE CASCADE` or `ON DELETE CASCADE` because the `depth` value in the `audit_tables_dependency` view produces the correct order anyway.

## Self-referencing tables

Until v0.4, pgMemento tried to revert operations in tables with self-references through an ordering of audit_ids. But, since this concept would only work if hierachies have the same order, the idea was dropped. Now, the ID from the `row_log` table is used. This allows for reverting operation against any hierarchies, but **ONLY** if non-cascading
foreign keys are used. Otherwise, the user has to write his own revert script and flip the audit_order.