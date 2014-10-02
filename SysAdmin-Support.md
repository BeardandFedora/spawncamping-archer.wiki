### Simple Linux Shell Script To Export WordPress MySQL Database
This simple shell script will ask for the password of the MySQL user that has access to the particular WordPress MySQL database to be exported and dump it into the the directory specified. Text wrapped in [] requires you to provide your environment's details.

`#!/bin/sh`

`TS=$(date +"%F")`
`DBBKPNAME="[wordpress_database_backup_name].bak-$TS.sql"`
`mysqldump [database_name] -u[database_user] -p > "[/home/backups/my_website/$DBBKPNAME]"`

TS is how the date format is stored for the database exported, in this case it will be `YYYY-MM-DD` format. This is then appended to prefix `[wordpress_database_backup_name]` and entire format is stored in DBBKPNAME which is what the exported database will look like in the specified directory.

# Automating MySQL backups for Wordpress

1. `export-mysql-af.sh` - Move this file where a cron or other job runner can pick up and execute on a schedule. Or, run manually to export 
2. `export-mysql-wp-uploads.sh`  - Transferring using http is sometimes necessary, but not recommended. Use this script to drop the MySQL backup file into the Wordpress `wp-content/uploads/` directory, where a cron job can pick it up through Wordpress, or an admin can provide details on how to access and move/transfer. 