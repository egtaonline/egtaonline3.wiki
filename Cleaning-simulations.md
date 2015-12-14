If a simulation has been stuck in the processing or running stage for more than a day (in the case that the simulation should have completed earlier), it's a good idea to force these simulations to fail manually and clean them up. In order to do this:

* Log into the deployment server by executing `ssh deployment@egtaonline.eecs.umich.edu`
* Log in as postgres user by executing `su postgres`
* Log into postgres by executing `psql`
* Connect to the egtaonline3 production db by executing 
`\c egtaonline3_production`
* To manually force failure for all jobs that are more than two days old and stuck in the running state, execute 
`update simulations set state='failed', error_message='stuck in running' where (state='running' and created_at < NOW() - INTERVAL '2 days');`
* This should return the number of rows that have been affected by the update
* To quit postgres, execute `\q`
* Type `exit` to exit postgres user