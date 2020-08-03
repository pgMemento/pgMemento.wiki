### [Home](https://github.com/pgMemento/pgMemento/wiki/0-Home)

### 1 - General
* [How does it work](https://github.com/pgMemento/pgMemento/wiki/1.1-How-does-it-work)
* [Background](https://github.com/pgMemento/pgMemento/wiki/1.2-Background)
* [Database schema](https://github.com/pgMemento/pgMemento/wiki/1.3-Database-schema)
* [History](https://github.com/pgMemento/pgMemento/wiki/1.4-History)
* [Media](https://github.com/pgMemento/pgMemento/wiki/1.5-Media)

### 2 - Setup
* [Requirements](https://github.com/pgMemento/pgMemento/wiki/2.1-Requirements)
* [Install pgMemento](https://github.com/pgMemento/pgMemento/wiki/2.2-Install-pgMemento)
* [Initialize auditing](https://github.com/pgMemento/pgMemento/wiki/2.3-Initialize-auditing)
* [Pause and restart logging](https://github.com/pgMemento/pgMemento/wiki/2.4-Pause-and-restart-logging)
* [End an audit trail](https://github.com/pgMemento/pgMemento/wiki/2.5-End-an-audit-trail)
* [Uninstall pgMemento](https://github.com/pgMemento/pgMemento/wiki/2.6-Uninstall-pgMemento)
* [Upgrade from v0.6 to v0.6.1](https://github.com/pgMemento/pgMemento/wiki/2.7-Upgrade-from-v0.6-to-v0.6.1)
* [Upgrade from v0.6.1 to v0.7](https://github.com/pgMemento/pgMemento/wiki/2.8-Upgrade-from-v0.6.1-to-v0.7)
* [Upgrade from v0.7 to v0.7.1](https://github.com/pgMemento/pgMemento/wiki/2.9-Upgrade-from-v0.7-to-v0.7.1)

### 3 - Schema
* [Transaction_log](https://github.com/pgMemento/pgMemento/wiki/3.1-Transaction_log)
* [Table_event_log](https://github.com/pgMemento/pgMemento/wiki/3.2-Table_event_log)
* [Row_log](https://github.com/pgMemento/pgMemento/wiki/3.3-Row_log)
* [Audit_schema_log](https://github.com/pgMemento/pgMemento/wiki/3.4-Audit_schema_log)
* [Audit_table_log](https://github.com/pgMemento/pgMemento/wiki/3.5-Audit_table_log)
* [Audit_column_log](https://github.com/pgMemento/pgMemento/wiki/3.6-Audit_column_log)
* [Audit_tables VIEW](https://github.com/pgMemento/pgMemento/wiki/3.7-Audit_tables-VIEW)
* [Audit_tables_dependency VIEW](https://github.com/pgMemento/pgMemento/wiki/3.8-Audit_tables_dependency-VIEW)

### 4 - Logging behaviour
* [What is logged](https://github.com/pgMemento/pgMemento/wiki/4.1-What-is-logged)
* [DML logging](https://github.com/pgMemento/pgMemento/wiki/4.2-DML-logging)
* [DDL logging](https://github.com/pgMemento/pgMemento/wiki/4.3-DDL-logging)
* [User-defined session infos](https://github.com/pgMemento/pgMemento/wiki/4.4-User-defined-session-infos)

### 5 - Query logs
* [Search by key](https://github.com/pgMemento/pgMemento/wiki/5.1-Search-by-key)
* [Search by key and value](https://github.com/pgMemento/pgMemento/wiki/5.2-Search-by-key-and-value)
* [Merge JSONB logs](https://github.com/pgMemento/pgMemento/wiki/5.3-Merge-JSONB-logs)

### 6 - Restore data
* [Thinking in transactions](https://github.com/pgMemento/pgMemento/wiki/6.1-Thinking-in-transactions)
* [Restore a value](https://github.com/pgMemento/pgMemento/wiki/6.2-Restore-a-value)
* [Restore a record](https://github.com/pgMemento/pgMemento/wiki/6.3-Restore-a-record)
* [Restore a recordset (table)](https://github.com/pgMemento/pgMemento/wiki/6.4-Restore-a-recordset)
* [Restore multiple versions at once](https://github.com/pgMemento/pgMemento/wiki/6.5-Restore-multiple-versions-at-once)
* [Persist a restored recordset](https://github.com/pgMemento/pgMemento/wiki/6.6-Persist-a-restored-recordset)

### 7 - Revert transactions
* [How reverts work](https://github.com/pgMemento/pgMemento/wiki/7.1-How-reverts-work)
* [Reverting multiple transactions](https://github.com/pgMemento/pgMemento/wiki/7.2-Reverting-multiple-transactions)

### 8 - Manage the audit trail
* [Delete logs](https://github.com/pgMemento/pgMemento/wiki/8.1-Delete-logs)
* [Data corrections](https://github.com/pgMemento/pgMemento/wiki/8.2-Data-corrections)

### 9 - Future development
* [Branching](https://github.com/pgMemento/pgMemento/wiki/9.1-Branching)
* [More log tables for database objects](https://github.com/pgMemento/pgMemento/wiki/9.2-More-log-tables-for-database-objects)
* [Testing](https://github.com/pgMemento/pgMemento/wiki/9.3-Testing)
* [Collection of ideas](https://github.com/pgMemento/pgMemento/wiki/9.4-Collection-of-ideas)