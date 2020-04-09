Sometimes deleting some parts of the data history is intended, e.g. if there are semantic errors in the data that you don't like to see being reproduced when restored. In order to apply corrections against the complete audit trail there are two options:

1. Call `pgmemento.delete_key` and pass the audit_id, column name and old value (any type). This removes the given key-value pair from the JSONB logs. The subsequent value will then also cover the life time of the old value. Keep in mind that this action can also produce emtpy logs in the `row_log` table.

```sql
SELECT pgmemento.delete_key(555, 'column_B', 'old_value'::text);
```

2. Call `pgmemento.update_key`, pass the audit_id, the path to the key in the form of an array, the old and new value which can be of any type.

```sql
SELECT pgmemento.update_key(555, '{column_B}', 'old_value'::text, 'corrected value'::text);
```

## Removing keys from the data log 

Deleting a key from the `row_log` with `pgmemento.delete_key` can produce an empty JSONB, as explained [here](https://github.com/pgMemento/pgMemento/wiki/Data-corrections). This can have a negative side effect when reverting some events that expect the existence of that specific key, e.g. DELETE, TRUNCATE, ALTER COLUMN, DROP COLUMN. In this case the **restored value will be NULL**. Reverting an ALTER COLUMN event would then transform existing data into NULL.
