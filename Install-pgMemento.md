Open your favorite shell environment and move the directory where you put pgMemeneto. Run the `INSTALL_PGMEMENTO.sql` script with the psql client of PostgreSQL against an already existing database (with plpgsql language).

`psql -h localhost -p 5432 -U my_user -d my_database -f INSTALL_PGMEMENTO.sql`

The script should end with the message "pgMemento setup completed!". Now a new schema will appear in your database called `pgmemento`. It is also added to your database `search_path`.