# How to...
## Set up run time configuration

To use the web interface for run time configuration of your simulator, you to need to create JSON file that specifies all the parameters that you want to adjust at run time, and provide default values for them.  Your file should look something like this:

    {
        "configuration": {
            "Parm1": 23,
            "Parm2": true,
            "Parm3": "night time"
        }
    }

In this example, "Parm1", "Parm2", and "Parm3" become variables that can be modified in the web interface.  Note that all values will be converted to strings when rendering in the web interface, so although the above is a valid file, if you create a scheduler with these defaults, the simulations will actually be configured with "Parm1" equal to the string "23", rather than an integer.  The web interface will look for this file at the top of your simulator's folder hierarchy under the name "defaults.json".

## Set up your run script

Your simulator will be invoked by calling script/batch [simulation folder] [number of observations to gather], unless you request [multiple nodes](https://github.com/bcassell/egtaonline3/wiki/Do-I-need-multiple-nodes%3F).  Accordingly, at the top folder of your simulator you should have a folder named script that contains a shell script named batch that sets up your simulation environment and takes these two command line arguments.  Here is an example of one such script:

    #!/bin/bash

    module load java

    export CLASSPATH=$CLASSPATH:/home/wellmangroup/many-agent-simulations/epp_sim/lib/jmarketsim.jar
    export CLASSPATH=$CLASSPATH:/home/wellmangroup/many-agent-simulations/epp_sim/lib/commons-math-2.1.jar
    /home/wellmangroup/opt/local/jruby/bin/jruby --server --fast -Ilib main.rb "$@"

In this script, first the java module is loaded. This tells the computer where to find java, since I need that to run my simulator.  A list of available modules can be found #{link_to "here", "http://cac.engin.umich.edu/resources/software"}.  Then an environment variable, "CLASSPATH", is set up to include a couple of jars since this simulator is run with jruby.  Then the simulator is started using jruby, with some optimization flags, passing "$@", which basically just means to pass through the command line arguments used to invoke this script.  Take note that the script will be run from the top of the folder hierarchy, hence why I can say "main.rb" even though the relative path from the location of the script is "../main.rb".

## Handle the run time configuration

In the previous example, I just passed along the command line arguments to my simulator.  My main.rb is what is eventually responsible for handling run time configuration, and it looks like this:

```ruby
require 'rubygems'
require 'equity_sim'
require 'java'
require 'json'

JSON_LOGGER = JSONLogger.new(ARGV[0])
sim_parms = {}
File.open( ARGV[0]+"/simulation_spec.json" ) { |yf| sim_parms = JSON.load(yf) }
ps = Simulator::ProfileSimulator.new(sim_parms['assignment']["All"], sim_parms['configuration'])
1.upto(ARGV[1].to_i) { ps.run() }
```

So what is going on here?  First, I set up a custom logger class that I wrote to keep track of the relevant state of the simulator, passing it ARGV[0] as an argument.  This is because observations of the simulator need to be written to the simulation folder, which has been passed in as the first argument to the simulator.  The next two lines load the 'simulation_spec.json' file which has been provided in the simulation folder to configure the current simulation.  Finally, ARGV[1] observations are taken of the simulator.  

For a 7 player game with the roles 'Buyer' and 'Seller', the simulation_spec.json file might look like this:

    {
        "assignment":{
            "Bidder":[
                "Shade1",
                "Shade1",
                "Shade2"
            ],
            "Seller":[
                "FirstPrice",
                "FirstPrice",
                "FirstPrice",
                "SecondPrice"
            ]
        },
        "configuration":{
            "key1":"value"
            "key2":"other value"
        }
    }

This file illustrates that the simulation_spec file provides you with two types of information.  'assignment' indicates which strategies to instantiate for your agents.  These are provided as a map from the role name to a list of the strategies to assign to players in that role.  'configuration', as the name implies, provides the run-time configuration for this simulation.

## Set up logging

The unit of data recording for EGTAOnline is the observation.  An observation is one run of the simulator for a given configuration and assignment, includes a payoff for each player in the simulation, and optionally records other features.  An example observation file looks like:

    {
        "players": [
            {
                "role": "Buyer",
      	        "strategy": "BidValue",
      	        "payoff": 2992.73,
      	        "features": {
                   "featureA": 0.001,
      	           "featureB": [2.0, 2.1]
      	        }
            },
            {
                "role": "Seller",
      		"strategy": "Shade2",
      		"payoff": 2924.44,
      		"features": {
      		    "featureA": 0.003,
      		    "featureB": [1.4, 1.7]
      		}
      	    },
      	    {
      		"role": "Buyer",
      		"strategy": "BidValue",
      		"payoff": 2990.53,
      		"features": {
      	            "featureA": 0.002,
      		    "featureB": [2.0, 2.1]
      		}
      	    },
      	    {
      		"role": "Seller",
      		"strategy": "Shade1",
      		"payoff": 2929.34,
      		"features": {
      		    "featureA": 0.003,
      		    "featureB": [1.3, 1.7]
      		}
      	    }
      	],
      	"features": {
            "featureA": 34,
      	    "featureB": [37, 38],
            "featureC": {
      	        "subfeature1": 40,
      	        "subfeature2": 42
      	    }
      	}
    }

The highest level of the JSON document includes players and simulation level features.  Features can be arbitrarily nested as necessary.  For each player, you must record its role, strategy, and payoff, and optionally, player-specific features.  In order for the framework to find your observation files, they must be written to the simulation folder, include the word 'observation' in their name, and have the .json extension.  In other words 'some\_observation.json' and 'observation1.json' are both acceptable naming conventions.

## Upload your simulator

Once your simulator is ready, ensure you have the proper directory structure and create a .zip file of the simulator to upload in the web form.  If you have everything in place, when I unzip your simulator I should get the following structure:

      [simulator name]/
        [script]/
          batch
        defaults.json
        ...