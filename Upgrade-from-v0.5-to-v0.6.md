To upgrade from v0.5 to v0.6 simply run the `UPGRADE_v05_to_v06.sql` script with psql from inside a shell enviroment.

`psql -h localhost -p 5432 -U my_user -d my_database -f UPGRADE_05_to_V06.sql`

It will replace all functions and alters/updates the log tables. The script should finish with the message _"pgMemento upgrade completed!"_.