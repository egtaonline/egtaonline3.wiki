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