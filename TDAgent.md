# TDAgent

The TDAgent implements the temporal difference of reinforcement learning algorithms with the actor/critic
The critic and actor components are implemented by two artificial neural network NLR (Non linear regression) with eligibility trace.

Each network receives the signals from of the status of environment sas a status feature vector,

The actor network computes the preference value for each action for the input status.
The preference determine the probability of selection of each action with the [Gibbs softmax algorithm](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node66.html).

The critic network computes the status value of the current policy and evaluates the error for the selected action.

Both network are trained basing on the error evaluated by the critic network. 

A factory object allows you to create agents:

	val agent = TDAgent(
    	parms = parms,
    	sigma = 1.0,
    	statusSize = 10,
    	actionCount = 4,
    	10)

The constructor parameters are:


## Parms

The `parms` are the algorithm parameters. see [TDPArms](TDParms)


## Sigma

The `sigma` parameter controls the initial weight randomization.
The weights are randomly initialized using a normal distribution with zero average and `sigma` standard deviation.


## Status size

The `statuSize` is the dimension of input status vector. It corresponds with the number of input neurons.


## Action count

The `actionCount` is the number of available action. It corresponds with the number of output neurons of actor network.

 
## Hidden layers

The last parameter `hiddenLayers` is a list with the number of neurons in the hidden layers of the neural networks.

