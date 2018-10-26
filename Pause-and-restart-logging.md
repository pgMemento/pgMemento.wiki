Logging can be stopped and restarted by running the `STOP_AUDITING.sql` and `START_AUDITING.sql` scripts. Note that theses scripts do not remove the `audit_id` column in the logged tables. Similar to the INIT.sql script you are requested to specify the following things:

**1. **The schema, where you want to stop/start logging
**2. **Define a set of tables you want to exclude from auditing (comma-separated list)

Internally, these scripts are calling other scripts from the `ctl` folder in the pgMemento directory. These scripts should finish with the message "pgMemento is stopped/started for <your_chosen_schema> schema."