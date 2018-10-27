Restoring a set of records from a table works very similar like restoring a single record. Use `pgmemento.restore_recordset` and leave out the `aid` (`audit_id`) parameter.

```sql
SELECT
  *
FROM
  pgmemento.restore_recordset(1, 10, 'table_A', 'public', FALSE, FALSE)
  AS (id integer, column_B text, column_C character, audit_id bigint);
```

Be careful to set the `all_versions` flag to TRUE as this can reproduce the entire history of the given table. Better use it only along with smaller transaction ID windows.