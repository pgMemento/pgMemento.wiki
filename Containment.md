List all transactions that had an effect on a certain column of a given row (`audit_id`) by using the `?` operator:

```sql
SELECT DISTINCT
  e.transaction_id
FROM
  pgmemento.table_event_log e
JOIN
  pgmemento.row_log r
  ON r.event_id = e.id
WHERE 
  r.audit_id = 4 
  AND (r.changes ? 'column_B');
```