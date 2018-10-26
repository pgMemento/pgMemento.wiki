In order to remove pgMemento open a shell environment, move to the pgMemento directory and run the `UNINSTALL_PGMEMENTO.sql` script with the psql client.

`psql -h localhost -p 5432 -U my_user -d my_database -f UNINSTALL_PGMEMENTO.sql`