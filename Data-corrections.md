Sometimes deleting some parts of the data history is intended, e.g. if there are semantic errors in the data that you don't like to see being reproduced when restored. In order to apply corrections against the complete audit trail there are two options:

1. Call `pgmemento.delete_key` and pass the audit_id, column name and old value (any type). This removes the given key-value pair from the JSONB logs. The subsequent value will then also cover the life time of the old value. Keep in mind that this action can also produce emtpy logs in the `row_log` table.

```sql
SELECT pgmemento.delete_key(555, 'column_B', 'old_value'::text);
```

2. Call `pgmemento.update_key`, pass the audit_id, the path to the key in the form of an array, the old and new value which can be of any type.

```sql
SELECT pgmemento.update_key(555, '{column_B}', 'old_value'::text, 'corrected old value'::text);
```