To restore a complete tuple use the function `pgmemento.restore_record`. It requires the following inputs:

1. `start_from_tid` - transaction ID from where you want to start your search
2. `end_at_tid` - upper transaction ID filter that defines the version of the tuple
3. `table_name` - name of the table the record belongs to
4. `schema_name` - name of the schema the table belongs to
5. `aid` - the `audit_id` that defines which row you are intrested in
6. `all_versions` - flag to retrieve all different historic versions for given audit_id
7. `jsonb_output` - flag to choose for relational of JSONB layout

_**Note:**_ The temporal filter ist defined by the second transaction ID parameter. The first argument is only useful to test if the given row has changed within the transaction ID window. If no event occurred the function returns nothing. So, use 1 to be sure, a record is returned (requires a baseline).
 
`pgmemento.restore_record` returns any record. So, it is necessary to provide a column definition list with the column names and data types which have to match the logs. Again, the `audit_column_log` could be queried but for convenience you can use the function `pgmemento.restore_record_definition` that returns the correct column definition list for you:

```sql
SELECT pgmemento.restore_record_definition(10, 'table_A', 'public');

                    restore_record_definition
---------------------------------------------------------------------
 AS (id integer, column_B text, column_C character, audit_id bigint)
```

The returned text can be attached to the following query:
```sql
SELECT
  *
FROM
  pgmemento.restore_record(1, 10, 'table_A', 'public', 555, FALSE, FALSE)
  AS (id integer, column_B text, column_C character, audit_id bigint);
```

## Returning JSONB

Things become simpler if you want to return historic tuples as JSONB, as the column definition list is reduced to one JSONB column. Note, that the last argument has to be changed to TRUE.

```sql
SELECT
  *
FROM
  pgmemento.restore_record(1, 10, 'table_A', 'public', 555, FALSE, TRUE)
  AS (log JSONB);
```

## Returning multiple versions for given audt_id

If you are not only interested in the historic version before the second transaction ID parameter, but want to inspect the evolution of one row switch the `all_versions` flag to true. This will return all versions within the transaction ID frame. Narrowing the filter window can be really helpful if your audit trail is already quite long.

With the `all_versions` option activated the returned rows also include the corresponding event_id and transaction_id to facilitate the analysis of your audit trail. Therefore, the column definition list needs to be extended by these two columns. The `pgmemento.restore_record_definition` function also provide a flag to include them.

```sql
SELECT pgmemento.restore_record_definition(10, 'table_A', 'public', TRUE);

                                        restore_record_definition
---------------------------------------------------------------------------------------------------------------
 AS (id integer, column_B text, column_C character, audit_id bigint, event_id integer, transaction_id integer)

SELECT
  *
FROM
  pgmemento.restore_record(1, 10, 'table_A', 'public', 555, TRUE, FALSE)
  AS (id integer, column_B text, column_C character, audit_id bigint, event_id integer, transaction_id integer);
``` 

The queried versions can, of course, be restored to JSONB, too.

## The restore query

Another possibility is to call the `pgmemento.restore_query` function which returns the query string that is also used by `pgmemento.restore_record` internally.

```sql
SELECT pgmemento.restore_query(1, 10, 'table_A', 'public', 555, FALSE);
```

The query text can be quite long depending on the number of columns. So, better export the result into a SQL file. Now, it can be used to retrieve a given record in a relational layout without a column definition list.