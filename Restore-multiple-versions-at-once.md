If you are not only interested in the historic version before the second transaction ID parameter, but want to inspect the evolution of one row use the `pgmemento.restore_records` function. This will return all versions within the transaction ID frame. Narrowing the filter window can be really helpful if your audit trail is already quite long.

The returned rows also include the corresponding event_id and transaction_id to facilitate the analysis of your audit trail. Therefore, the column definition list needs to be extended by these two columns. The `pgmemento.restore_record_definition` function also provide an optional flag to include them.

```sql
SELECT pgmemento.restore_record_definition(10, 'table_A', 'public', TRUE);

                                        restore_record_definition
---------------------------------------------------------------------------------------------------------------
 AS (id integer, column_B text, column_C character, audit_id bigint, event_id integer, transaction_id integer)

SELECT
  *
FROM
  pgmemento.restore_record(1, 10, 'table_A', 'public', 555, TRUE)
  AS (id integer, column_B text, column_C character, audit_id bigint, event_id integer, transaction_id integer);
``` 

The queried versions can, of course, be restored to JSONB, too.

## Multiple version for all rows

Use `pgmemento.restore_recordsets` to retrieve all versions of all rows that have changed during the given transaction ID frame. Be careful, as this can reproduce the entire history of the given table. Better use it only along with smaller transaction ID windows.