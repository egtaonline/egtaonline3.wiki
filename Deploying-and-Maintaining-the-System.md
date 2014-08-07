# Deploying
Deployment is conducted with [Capistrano](http://capistranorb.com/).  Note: currently using version 2, not version 3.  To deploy to the server, you will need to set up SSH Agent Forwarding to work with [github](https://developer.github.com/guides/using-ssh-agent-forwarding/).  Once you have that setup, you deploy by executing the following from the top folder of the app:

```
bundle exec cap deploy
```

You will need to know the password on the server in order to deploy.  If you need to run migrations on the production server, you will need to follow this with:

```
bundle exec cap deploy:migrate
```

Occasionally, the application server, puma, will fail during deploy.  If this happens, you will need to [get puma started again](https://github.com/egtaonline/egtaonline3/wiki/Restarting-Puma).

# Database backup
Currently there is a cron job to backup the database.  The most recent backup is stored next to the database in `/z/new_dump.compressed`.  The next 2 most recent backups are stored in the network file system, to give us some protection against hard drive failure, in `/mnt/nfs/home/egtaonline/data_backup`.  This means that if the database gets corrupted somehow, there is a limited time window in which to recognize the problem before all the backups are corrupted as well.  Coming up with a better backup plan should be a priority in the future.  In the mean time, you may want to backup the database before running a migration using [pg_dump](http://www.postgresql.org/docs/9.3/static/app-pgdump.html).  Before you restore the database, make sure you have a recent backup in case something goes wrong during the restore.  The database can be restored using:

```
pg_restore -Fc -c [the name of the dump file] -d egtaonline3_production
```

# Background workers
Sometimes its useful to stop the background workers, particularly when you are investigating a bug on the production system.  This will effectively stop the server from adding any new data (though objects such as Games can still be made).  To stop the background workers, run

```
sudo stop sidkiq
```

and restart them with:

```
sudo start sidekiq
```