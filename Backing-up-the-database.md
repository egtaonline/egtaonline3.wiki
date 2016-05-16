You should ensure that the database has been backed up regularly. In order to manually take a backup, execute the following command:
* `sudo -u postgres pg_dump -Fc egtaonline3_production > "/z/$(date +'%Y_%m_%d_%H_%M_%S').dump.compressed"`

This saves a copy of the current db to /z. Remember that this takes several hours to run, so keep the time to run this. To restore the database from a compressed dump file, execute the following:

* `pg_restore -Fc -c [the name of the dump file] -d egtaonline3_production`

Always remember to have the latest copy of the current database before restoring, in case something goes wrong.