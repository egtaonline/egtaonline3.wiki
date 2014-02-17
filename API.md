You can do quite a bit with EGTAOnline programmatically through its HTTP-based API.  You can access these using wget or the like, but it's probably easiest if you get familiar with a library for making http requests in the language of your choice, such as [requests for python](https://pypi.python.org/pypi/requests).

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

count - the number of observations requested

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

Status 204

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

The role that you added, status 204

### Description:

Adds the role with name _role_ and _count_ number of players to the scheduler with id = _:id_.

***

    remove_role_api_v3_generic_scheduler POST   /api/v3/generic_schedulers/:id/remove_role(.:format)                    api/v3/generic_schedulers#remove_role
               api_v3_generic_schedulers GET    /api/v3/generic_schedulers(.:format)                                    api/v3/generic_schedulers#index
                                         POST   /api/v3/generic_schedulers(.:format)                                    api/v3/generic_schedulers#create
                api_v3_generic_scheduler GET    /api/v3/generic_schedulers/:id(.:format)                                api/v3/generic_schedulers#show
                                         PATCH  /api/v3/generic_schedulers/:id(.:format)                                api/v3/generic_schedulers#update
                                         PUT    /api/v3/generic_schedulers/:id(.:format)                                api/v3/generic_schedulers#update
                                         DELETE /api/v3/generic_schedulers/:id(.:format)                                api/v3/generic_schedulers#destroy
           add_strategy_api_v3_simulator POST   /api/v3/simulators/:id/add_strategy(.:format)                           api/v3/simulators#add_strategy
        remove_strategy_api_v3_simulator POST   /api/v3/simulators/:id/remove_strategy(.:format)                        api/v3/simulators#remove_strategy
               add_role_api_v3_simulator POST   /api/v3/simulators/:id/add_role(.:format)                               api/v3/simulators#add_role
            remove_role_api_v3_simulator POST   /api/v3/simulators/:id/remove_role(.:format)                            api/v3/simulators#remove_role
                       api_v3_simulators GET    /api/v3/simulators(.:format)                                            api/v3/simulators#index
                        api_v3_simulator GET    /api/v3/simulators/:id(.:format)                                        api/v3/simulators#show
                add_strategy_api_v3_game POST   /api/v3/games/:id/add_strategy(.:format)                                api/v3/games#add_strategy
             remove_strategy_api_v3_game POST   /api/v3/games/:id/remove_strategy(.:format)                             api/v3/games#remove_strategy
                    add_role_api_v3_game POST   /api/v3/games/:id/add_role(.:format)                                    api/v3/games#add_role
                 remove_role_api_v3_game POST   /api/v3/games/:id/remove_role(.:format)                                 api/v3/games#remove_role
                            api_v3_games GET    /api/v3/games(.:format)                                                 api/v3/games#index
                             api_v3_game GET    /api/v3/games/:id(.:format)                                             api/v3/games#show
                          api_v3_profile GET    /api/v3/profiles/:id(.:format)                                          api/v3/profiles#show
                        api_v3_scheduler GET    /api/v3/schedulers/:id(.:format)                                        api/v3/schedulers#show