The connection to Flux can be lost or broken, potentially requiring you to restart the flux_proxy on the server.  The first thing to try is simply to reauthenticate through the web page.  If you cannot connect through the webpage, or you can connect but you still receive errors from the flux_proxy, or simulations cease being updated, you will need to restart the flux_proxy on the server.
To do this, log into the server as the deployment user.  First, determine if the flux_proxy is running with:

```
ps ax | grep flux
```

Note the pid number if the flux_proxy is running, and kill it:

```
sudo kill -9 [the pid number]
```

Start up the flux_proxy

```
cd /home/deployment/egtaonline3/flux_proxy
ruby flux_proxy.rb &
```

Now go the egtaonline homepage and authenticate the Flux connection as usual.

Alternatively, the following one line should do it behind ssh

```
ssh deployment@egtaonline.eecs.umich.edu 'pkill -9f flux && sleep 1 && cd /home/deployment/egtaonline3/flux_proxy && ruby flux_proxy.rb &'
```