# Frontend Logs
These logs can be found primarily in `egtaonline3/shared/log`.  In `egtaonline3/shared/log`, you can find `production.log`, which will contain errors and information from the application that occurs as part of an HTTP request, and `puma.log`, which shows errors from **puma**, the application server.  Another log to be aware of are the nginx logs, showing messages stemming from the web server, which can be found in `/var/log/nginx'. 

# Background Worker Logs
These logs are found in `egtaonline3/shared/logs` (note the 's'). The logs are as follows:
* `backend_worker-1.log` - logs messages related to interacting with flux, i.e. checking the status of simulations
* `data_worker-1.log` - logs messages related to processing observations
* `profile_space_worker-1.log` - logs messages from the profile_space worker, i.e. high concurrency tasks such as creating a profile space to match a scheduler
* `scheduler-1.log` - logs messages related to the clockwork.rb scheduling of periodic tasks, such as queuing simulations