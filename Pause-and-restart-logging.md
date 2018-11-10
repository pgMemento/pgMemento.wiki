On a database/schema level, logging can be stopped and restarted by running the `STOP_AUDITING.sql` and `START_AUDITING.sql` scripts with a psql client. Like with the installation script you simply open a shell environment, move to the pgMemento directory and execute the comman.

`psql -h localhost -p 5432 -U my_user -d my_database -f STOP_AUDITING.sql`

Similar to the INIT.sql script you are requested to specify the following things:

1. The schema, where you want to stop/start logging
2. Define a set of tables you want to exclude from auditing (comma-separated list)

Internally, these scripts are calling other scripts from the `ctl` folder in the pgMemento directory. These scripts should finish with the message "pgMemento is stopped/started for <your_chosen_schema> schema.".

## Pause logging for single tables

If you only want to pause/deactivate logging for a single table use the `pgmemento.drop_table_log_trigger` function:

```sql
SELECT pgmemento.drop_table_log_trigger('table_A', 'public');
```

_**Note:**_ All scripts described here do not remove the `audit_id` column in the logged tables.