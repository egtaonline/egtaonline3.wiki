Sometimes jobs get stuck in a particular state on Flux.  When this happens, nothing the server can do will remedy the situation and you will need to log into Flux over ssh to deal with the problem directly.

# Verifying the state of simulations
The first thing to do is make sure that the server is accurately mirroring the state of simulations on Flux.  This is to ensure that the problem is actually with Flux and not with the server.  To get a list of the currently queued or running simulations on Flux, run

```
qstat -n1 | grep egta-
```

This command will list all of our simulations on Flux, and give you information about the state of those simulations.  You should be able to compare this info to the simulations page on the server to ascertain if the server's image of Flux is consistent.  Keep in mind that the server's view of Flux may be lagged by about 5 minutes.

# Determining the cause of stuck jobs
The most common reason for jobs to be stuck is simply that they are not queued in our Flux allocation; Flux supports a best effort service that is open to all users, onto which we schedule a small fraction of our jobs to marginally improve our throughput.  Unfortunately, since this queue is open to all users, it can sometimes have very long queue times, and what you observe as stuck jobs are actually just waiting their turn.  To verify that this is the case, you can run

```
qstat -f [the id of one of the stuck jobs]
```

and check whether the Account_Name is `engin_flux`.  If it is, then your job is just in the slow queue.  If this delay is unacceptable, then delete the jobs that are waiting with

```
qdel [id of the stuck job]
```

and the server will eventually queue the simulation up again.  Note: if there are still a large number of simulations queued up under our allocation, the new simulations may be once again queued up in the general queue.

If the jobs are instead queued under our allocation, and have been queued for a long time, see [https://cac.engin.umich.edu](https://cac.engin.umich.edu) or email [hpc-support@umich.edu](hpc-support@umich.edu) to find out what the problem could be.