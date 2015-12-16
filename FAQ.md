**PLEASE CHECK THE TROUBLESHOOTING SECTION FIRST AND SEE IF YOUR PROBLEM GETS RESOLVED.**

**Q:** The queues seemed to have stopped and no workers are running. What do I do?  
**A:** Log into the deployment server and run `sudo stop sidekiq` and `sudo start sidekiq`. This restarts the sidekiq service. If this doesn't work, there may be an issue with the flux proxy.


**Q:** No jobs seem to be going to flux / nothing is getting queued up.  
**A:** Restart the flux proxy, as outlined in the wiki.

**Q:** The site doesn't seem accessible / the site is down and shows an error message.  
**A:** Restart puma, following the instructions given in the wiki. To restart puma, you need to be in a local dev environment. This can be accessed by <<complete here>>.

**Q:** I'm unable to see the complete error message on my simulations. Where can I find it?  
**A:** Note down the folder number for the job. Log into the deployment server. Execute `cd /mnt/nfs/home/egtaonline`. You should see a folder called simulations in this location. Inside would be a folder corresponding to the folder number of your job, where the error files will exist. (NOTE: There are a large number of folders inside, so don't ls into this directory, or cd or use tab auto-completion...that will take a long time to execute. Instead cd directly into `simulations/your-folder-number')

**Q:** I need to modify / add a cron job for backing the database / doing some stuff. How do I do that?  
**A:** Log into the deployment server and enter `sudo crontab -e`. Please know what you are doing before modifying anything.




