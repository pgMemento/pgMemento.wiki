The restore API also allows for persisting a restored recordset as either a TABLE or a VIEW. Therefore, use the `pgmemento.restore_table_state` function where you can also address a new target schema for storing the history. With the last flag parameter you choose to overrite already restored entities.

```sql
SELECT pgmemento.restore_table_state(1, 10, 'table_A', 'public', 'target_schema', 'VIEW', TRUE)
```

## Persist a whole schema

With the `pgmemento.restore_schema_state` state function you can restore all logged tables of a given schema. It will check the `audit_table_log` table to see which tables need to recreated for the requested transaction ID filter.

```sql
SELECT pgmemento.restore_table_state(1, 10, 'public', 'target_schema', 'VIEW', TRUE)
```