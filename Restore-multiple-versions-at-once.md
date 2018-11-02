You are not only interested in the historic version before the second transaction ID parameter and want to inspect the evolution of one row? Then, use the `pgmemento.restore_records` function. This will return all versions within the transaction ID frame. Narrowing the filter window can be really helpful if your audit trail is already quite long.

The returned rows also include the corresponding event_id and transaction_id to facilitate the analysis of your audit trail. Therefore, the column definition list needs to be extended by these two columns. The `pgmemento.restore_record_definition` function also provides an optional flag to include them.

```sql
SELECT pgmemento.restore_record_definition(1, 10, 'table_A', 'public', TRUE);

                                        restore_record_definition
---------------------------------------------------------------------------------------------------------------
 AS (id integer, column_B text, column_C character, audit_id bigint, event_id integer, transaction_id integer)

SELECT
  *
FROM
  pgmemento.restore_records(1, 10, 'table_A', 'public', 555)
  AS (id integer, column_B text, column_C character, audit_id bigint, event_id integer, transaction_id integer);
``` 

The queried versions can, of course, be restored to JSONB, too.

## Consider schema changes

If the table layout of the rows you want to restore has changed, pgMemento will try to restore columns from all versions. To avoid column ambiguity, a count suffix will be appended to the names. The `pgmemento.restore_record_definition` function also follows this behaviour.

_**Note:**_ In the final result there is no way to see, when a column version did not exist. You can only guess when a value hops from one column to another. The JSONB output would be a perfect fit to tackle this problem, but so far the conversion happens after the restore process. Thus, multiple column versions also appear in the JSONB result.   

RENAME COLUMN events represent an edge case which does not produce a row version because nothing is logged in the `pgmemento.row_log` table. However, the renamed column does appear in the result set but without any values. This might change in the future. For now, as soon as an event is logged in the `row_log` table the current value of the renamed column will appear in the result and the value of the previous version will be NULL.

## Multiple version for all rows

Use `pgmemento.restore_recordsets` to retrieve all versions of all rows that have changed during the given transaction ID frame. Be careful, as this can reproduce the entire history of the given table. Better use it only along with smaller transaction ID windows.