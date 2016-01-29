# Detecting that Puma has failed
Puma is the application server.  This means that when it fails, users can no longer access the application.  You may observe a puma failure either during deployment explicitly (capistrano gives you an error message for it), or you may see that visiting the website gives you a generic error page.  To restart puma, first ensure it's not running by logging into the server and running the following command:

```
ps ax | grep puma
```

If you see any entries other than "grep puma", record the pid.  Kill puma:

```
sudo kill -9 [the puma pid]
```

Next, we need to remove the control files, since they will prevent puma from restarting.

```
rm /home/deployment/egtaonline3/shared/sockets/*
```

Next, switch to the project directory.

```
cd /home/deployment/egtaonline3/current
```

Then restart the server by running the following command.

```
bundle exec cap puma:start
```

Wait about 60 seconds, then go to the website to ensure that puma has started up and is serving the application.