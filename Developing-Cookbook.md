## Running the Development Server

For deployment, puma is used to handle multithreading, but for development the standard rails server can just be run with

```
$ bundle exec rails s
```

By default this will open the server on `0.0.0.0:3000`. If this is on a remote machine that you don't want to open ports on, the following will create an ssh tunnel to that port so you can view the website on a local machine.

```
$ ssh -NL 8000:0.0.0.0:3000 <server>
```

Your local address for the egtaonline server will be `localhost:8000`, and tunnel will be active until you kill the forwarding process.

## Adding a Simulator

For a simulator to be added, egtaonline needs a connection to flux. To connect to flux, checkout and start the flux-proxy. That should allow you to upload a simulator, at which point the proxy shouldn't be necessary anymore.

A more long term solution would be to mock out the call to flux. The flux calls are made by druby talking to the proxy on port 30000. Find out wherever egtaonline connects to flux, by searching for druby in the egtaonline codebase, and mock out the calls by conditioning on RAILS_ENV.

## Authentication

Egtaonline uses rails's ActiveRecord with a postgres backend. This means you can make calls to the rails console to modify them. As an example, to create a new user:

```
$ bundle exec rails c
irb> User.create!(email: <email>, password: <password>, password_confirmation: <password>, admin: true, approved: true)
```

## Development Troubleshooting

After migrating the development database, nearly all of the spec tests may fail. If this occurs, try running:

```
$ bundle exec rake db:test:prepare
```

This will rebuild the test database.
