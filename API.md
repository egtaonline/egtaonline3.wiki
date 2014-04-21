You can do quite a bit with EGTAOnline programmatically through its HTTP-based API.  You can access these using wget or the like, but it's probably easiest if you get familiar with a library for making http requests in the language of your choice, such as [requests for python](https://pypi.python.org/pypi/requests).

[Generic Schedulers](https://github.com/bcassell/egtaonline3/wiki/API#wiki-generic-schedulers)

[Simulators](https://github.com/bcassell/egtaonline3/wiki/API#wiki-simulators)

[Games](https://github.com/bcassell/egtaonline3/wiki/API#wiki-games)

[Profiles](https://github.com/bcassell/egtaonline3/wiki/API#wiki-profiles)

[Schedulers](https://github.com/bcassell/egtaonline3/wiki/API#wiki-schedulers)

# Authentication

For now, come ask me how to authenticate, until a more robust system is in place.

# Detailed API

## Generic Schedulers

### API Endpoint:

/api/v3/generic_schedulers/:id/add_profile.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the scheduler to which you wish to add a profile.

### Parameters:

assignment - the assignment of the profile you want to add.  Look at existing profiles to figure out the format for assignments.

count - the number of observations requested.

### Response on Success

The profile that is going to be scheduled, status 201.

### Description:

Adds a scheduling requirement for the profile with the specified _assignment_, asking for _count_ observations, to the scheduler with id = _:id_.

***

### API Endpoint:

/api/v3/generic_schedulers/:id/remove_profile.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the scheduler with the profile you wish to remove.

### Parameters:

profile_id - the id of the profile you wish to remove.

### Response on Success

Status 204.

### Description:

Removes a scheduling requirement for the profile with the specified _profile_id_ from the scheduler with id = _:id_.

***

### API Endpoint:

/api/v3/generic_schedulers/:id/add_role.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the scheduler to which you would like to add a role.

### Parameters:

role - the name of the role you want to add.

count - the number of players for to put in that role.

### Response on Success

The role that you added, status 204.

### Description:

Adds the role with name _role_ and _count_ number of players to the scheduler with id = _:id_.

***

### API Endpoint:

/api/v3/generic_schedulers/:id/remove_role.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the scheduler from which you would like to remove a role.

### Parameters:

role - the name of the role you want to remove.

### Response on Success

Status 204

### Description:

Removes the role with name _role_ from the scheduler with id = _:id_.

***

### API Endpoint:

/api/v3/generic_schedulers

### HTTP Verb:

GET 

### Response on Success

The list of generic schedulers, status 200.

### Description:

Gives you a list of available generic schedulers.

***

### API Endpoint:

/api/v3/generic_schedulers

### HTTP Verb:

POST 

### Parameters:

**For object creation, the JSON parameters are nested as indicated with indentation.**

scheduler -
  
    simulator_id - the id of the simulator for which you wish to make a scheduler.
  
    name -  the name for the scheduler.
 
    active - true or false, specifying whether the scheduler is initially active.

    process_memory - the amount of memory in MB that your simulations need.

    size - the number of players for the scheduler.

    time_per_observation - the time you require to take a single observation.
          
    observations_per_simulation - the number of observations to take per simulation run.

    nodes - the number of nodes required to run one of your simulations.

    default_observation_requirement: the number of observations to take of a profile in the absence of a specific request.

    configuration - a JSON representation that sets all the run-time parameters for this scheduler.

### Response on Success

The created scheduler, status 201.

### Description:

Allows you to programmatically create a scheduler.  In its current incarnation, this feature is probably more trouble than it is worth.

***

### API Endpoint:

/api/v3/generic_schedulers/:id.json

### HTTP Verb:

GET 

### Path variables: 

Replace :id with the id of the scheduler that you wish to get.

### Parameters:

granularity - if specified as 'with_requirements', the scheduler returned will include its scheduling requirements, i.e. which profiles it is scheduling, and how many observations are requested.

### Response on Success

The scheduler you requested, status 200.

### Description:

Gives you a JSON representation of the requested scheduler.

***

### API Endpoint:

/api/v3/generic_schedulers/:id.json

### HTTP Verb:

PATCH or PUT 

### Path variables: 

Replace :id with the id of the scheduler that you wish to update.

### Parameters:

The same parameters and nesting as in scheduler creation, but you don't have to specify any fields that you are not updating.

### Response on Success

The scheduler you updated, status 204.

### Description:

Updates the scheduler with id = _:id_, using the data provided in the _scheduler_ parameter.

***

### API Endpoint:

/api/v3/generic_schedulers/:id.json

### HTTP Verb:

DELETE

### Path variables: 

Replace :id with the id of the scheduler that you wish to destroy.

### Response on Success

Status 204.

### Description:

Deletes the scheduler with id = _:id_.

## Simulators

### API Endpoint:

/api/v3/simulators/:id/add_strategy.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the simulator to which you would like to add a strategy.

### Parameters:

role - the name of the role to which you want to add the strategy.

strategy - the name of the strategy that you want to add.

### Response on Success

Status 204.

### Description:

Adds the strategy with name _strategy_ to the role named _role_ on the simulator with id = _:id_.

***

### API Endpoint:

/api/v3/simulators/:id/remove_strategy.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the simulator from which you would like to remove a strategy.

### Parameters:

role - the name of the role from which you want to remove the strategy.

strategy - the name of the strategy that you want to remove.

### Response on Success

Status 204.

### Description:

Removes the strategy with name _strategy_ from the role named _role_ on the simulator with id = _:id_.  **Be careful with this call because it destroys data of profiles that use the strategy!**

***

### API Endpoint:

/api/v3/simulators/:id/add_role.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the simulator to which you would like to add a role.

### Parameters:

role - the name of the role you want to add to the simulator.

### Response on Success

Status 204.

### Description:

Adds the role with name _role_ to the simulator with id = _:id_.

***

### API Endpoint:

/api/v3/simulators/:id/remove_role.json

### HTTP Verb:

POST 

### Path variables:

Replace :id with the id of the simulator from which you would like to remove a role.

### Parameters:

role - the name of the role you want to remove from the simulator.

### Response on Success

Status 204.

### Description:

Removes the role with name _role_ from the simulator with id = _:id_.  **Be careful with this call because it will destroy the data of profiles that use this role, which might be all of the data from this simulator!**

***

### API Endpoint:

/api/v3/simulators

### HTTP Verb:

GET 

### Response on Success

The list of simulators, status 200.

### Description:

Gives you a list of available simulators.

***

### API Endpoint:

/api/v3/simulators/:id.json

### HTTP Verb:

GET 

### Path variables: 

Replace :id with the id of the simulator that you wish to get.

### Response on Success

The simulator you requested, status 200.

### Description:

Gives you a JSON representation of the requested simulator.

## Games

### API Endpoint:

/api/v3/games/:id/add_strategy.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the game to which you would like to add a strategy.

### Parameters:

role - the name of the role to which you want to add the strategy.

strategy - the name of the strategy that you want to add.

### Response on Success

Status 204.

### Description:

Adds the strategy with name _strategy_ to the role named _role_ on the game with id = _:id_.

***

### API Endpoint:

/api/v3/games/:id/remove_strategy.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the game from which you would like to remove a strategy.

### Parameters:

role - the name of the role from which you want to remove the strategy.

strategy - the name of the strategy that you want to remove.

### Response on Success

Status 204.

### Description:

Removes the strategy with name _strategy_ from the role named _role_ on the game with id = _:id_.

***

### API Endpoint:

/api/v3/games/:id/add_role.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the game to which you would like to add a role.

### Parameters:

role - the name of the role you want to add.

count - the number of players for to put in that role.

### Response on Success

The role that you added, status 204.

### Description:

Adds the role with name _role_ and _count_ number of players to the game with id = _:id_.

***

### API Endpoint:

/api/v3/games/:id/remove_role.json

### HTTP Verb:

POST 

### Path variables: 

Replace :id with the id of the game from which you would like to remove a role.

### Parameters:

role - the name of the role you want to remove.

### Response on Success

Status 204.

### Description:

Removes the role with name _role_ from the game with id = _:id_.

***

### API Endpoint:

/api/v3/games

### HTTP Verb:

GET 

### Response on Success

The list of games, status 200.

### Description:

Gives you a list of available games.

***

### API Endpoint:

/api/v3/games/:id.json

### HTTP Verb:

GET 

### Path variables: 

Replace :id with the id of the game that you wish to get.

### Parameters:

granularity - the requested level of detail for the game json.  There are 4 options:
* structure - returns the game information but no profile information.
* summary - returns the game information and profiles with aggregated payoffs.
* observations - returns the game information and profiles with data aggregated at the observation level.
* full - returns the game information and profiles with complete observation information.

adjusted - whether the returned json will use payoffs adjusted by control variates.  Defaults to 'false'.
* true - will use adjusted payoff values, representing them as 'payoff' to ensure compatibility with existing scripts

### Response on Success

The game you requested, status 200.

### Description:

Gives you a JSON representation of the requested game.

## Profiles

### API Endpoint:

/api/v3/profiles/:id.json

### HTTP Verb:

GET 

### Path variables: 

Replace :id with the id of the profile that you wish to get.

### Parameters:

granularity - the requested level of detail for the game json.  There are 4 options:
* structure - returns the profile information but no payoff information.
* summary - returns the profile information and aggregated payoffs.
* observations - returns the profile information and payoff data aggregated at the observation level.
* full - returns the profile information and complete observation information.

adjusted - whether the returned json will use payoffs adjusted by control variates.  Defaults to 'false'.
* true - will use adjusted payoff values, representing them as 'payoff' to ensure compatibility with existing scripts

### Response on Success

The profile you requested, status 200.

### Description:

Gives you a JSON representation of the requested profile.

## Schedulers

### API Endpoint:

/api/v3/schedulers/:id.json

### HTTP Verb:

GET 

### Path variables: 

Replace :id with the id of the scheduler that you wish to get.

### Parameters:

granularity - if specified as 'with_requirements', the scheduler returned will include its scheduling requirements, i.e. which profiles it is scheduling, and how many observations are requested.

### Response on Success

The scheduler you requested, status 200.

### Description:

Gives you a JSON representation of the requested scheduler.