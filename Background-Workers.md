Background processing is coordinated using the [sidekiq background processing library](https://github.com/mperham/sidekiq) and [Foreman](https://github.com/ddollar/foreman). You can view the current state of the background processors at /background_workers on the web site.
Foreman is used to create services that work with [Ubuntu Upstart](http://upstart.ubuntu.com), so that they can be easily started, stop, and restarted.  Specifically, all background processing can be stopped with

```
sudo stop sidekiq
```

and started with

```
sudo start sidekiq
```

You may want to stop the background processing when investigating a problem on the production server, since it stops the server from queuing up anymore jobs on flux, and it prevents it from processing any new simulation data.

If you need to modify the details of the background processing system, such as the number of workers assigned to each queue, you can modify the upstart files directly (look in `/etc/init/` for sidekiq conf files), or you can modify the Procfile and regenerate the files using [Foreman](http://blog.daviddollar.org/2011/05/06/introducing-foreman.html).