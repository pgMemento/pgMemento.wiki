To activate auditing for an entire database schema simply run the `INIT.sql` script from a shell environment with the psql client.

`psql -h localhost -p 5432 -U my_user -d my_database -f INIT.sql`

You will face the follwing prompts:
1. Specify the target database schema you want to log.
2. Define a set of tables you want to exclude from auditing (comma-separated list).
3. Decide to log already existing data as inserted. y for yes, n for no.
4. Choose if newly created tables shall be enabled for auditing automatically (again y or n).

**_Note:_** Logging existing data as inserted is useful to have a proper baseline for the audit trail.

Auditing can also be started manually for single tables using the following function, which adds an additional `audit_id` column to the table and creates triggers that are fired during DML changes.

```sql
SELECT pgmemento.create_table_audit('table_A', 'public', TRUE);
```

With the last argument you define, if existing data is logged or not. For each row in the audited tables another row will be written to the `row_log` table telling the system that it has been 'inserted' at the timestamp the procedure has been executed. Depending on the number of tables to alter and on the amount of data that has to be defined as INSERTed this process can take a while. By passing FALSE for the last argument nothing is logged in the first place. If you change your mind later, you can still call `pgmemento.log_table_baseline` (or `pgmemento.log_schema_baseline`). But for a clean baseline you should do it before the first queries against the table, because rows with existings logs will be excluded from the baseline.

**_Hint:_** When setting up a new database I would recommend to start pgMemento after bulk imports. Otherwise the import will be slower and several different timestamps might appear in the `transaction_log` table.

If `INIT.sql` has not been used event triggers can be created by calling the following procedure:

```sql
SELECT pgmemento.create_schema_event_trigger(TRUE);
```

With `TRUE` an additional event trigger for `CREATE TABLE` events is created (**not for `CREATE TABLE AS` events!**).

**_Note:_** The `CREATE TABLE` event trigger fires no matter in which database schema a table is created. In the future there might be a `audit_schema_log` table to control this.