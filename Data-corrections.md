Sometimes deleting some parts of the data history is intended, e.g. if there are semantic errors in the data that you don't like to see being reproduced when restored. In order to apply corrections against the complete audit trail there are two options:

1. Call `pgmemento.delete_key` and pass the audit_id and column name. This removes all corresponding key-value pairs from the JSONB logs so that the recent (corrected) value will be the only value of the given column for the entire audit trail. Keep in mind that this action can also produce emtpy logs in the `row_log` table.

```sql
SELECT pgmemento.delete_key(555, 'column_B');
```

2. Call `pgmemento.update_key`, pass the audit_id, the path to the key in the form of an array and the value which can be of any type.

```sql
SELECT pgmemento.update_key(555, '{column_B}', 'corrected old value');
```