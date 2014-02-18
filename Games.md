Games allow you to get access to your data in multiple forms, depending on what you need.  Here's what you get  when you click on the following buttons:

* Download JSON - gives you the summary representation of your data.  This means that for each profile, you will get payoff data that are sample averages of the relevant observations.  This is typically the format you want, particularly if you are using the GameAnalysis package.
* Download JSON with Aggregated Observations - gives you profiles with observations that are aggregated according to symmetry (i.e. all players in a profile playing 'Strategy1' will be represented by a single entry in a particular observation).
* Download JSON with Unaggregated Observations - gives you profiles with all observation data, no aggregation whatsoever.

To conserve resources, profiles that do not have any observations are never included in game JSONs.