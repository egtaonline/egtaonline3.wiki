# What is a role?

A role specifies a group of players that all have the same available strategies, and are symmetric with respect to payoffs.  What this means is that, all players that play the same strategy within a role in a profile will get the same payoff, and that payoffs only depend on the assignment of strategies in this role with respect to the number of players playing each strategy, as opposed to which players are playing each strategy.

# How should I choose roles for my simulator?

A role corresponds to a group of players that act in the same way in the simulator.  In a market simulator, for example, we might have Buyers and Sellers as roles, or Naive Traders and High Frequency Traders.  If your game is fully asymmetric, you will want to add a role for each player.  Conversely, if your game is fully symmetric, conventionally we add a single role named All.

# How should I label strategies?

You need to be able to convert a strategy name into a fully realized agent.  When strategies are parameterizable, it is often convenient to encode the specifics of these parameterizations with a common pattern that your simulator recognizes.  For example, you might have 3 parameters in addition to the strategy's main category, which will call 'Buy', and encode that with the strategy name 'Buy:23:0.5:true'.  The simulator then knows that when the string is split using a ':' as a separator that the first token is the category, and the next 3 tokens are specific values for strategy parameters in an expected order.