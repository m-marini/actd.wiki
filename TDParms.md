# TDParms

The learning algorithm is controlled by several parameters:


## Alpha

The `alpha` is the regularization parameter of the neural networks.
It limits the weights of synapses avoiding them to race the value to instability and reducing the
over-fitting of the network.

The control of parameter is not applied to the offset synapses allowing the algorithm to unconstrained change the threshold of neurons.

Any value between 0 and 1 blends the constrain from free changes of weights to all zeros weights.

See [wekipedia](https://en.wikipedia.org/wiki/Regularization_%28mathematics%29)


## Beta

The `beta` is the step-size parameters that control the action preference of actor.

See [Sutton,Barto, 1998](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node66.html)


## Gamma

The `gamma` is the discount rate parameter. It controls how the future rewards are worth in the present step.

See [Sutton,Barto, 1998](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node30.html)


## Epsilon

The `epsilon` is the probability of choosing a random action during action selection.
It implements the epsilon-greedy policy over the Gibbs softmax algorithm.

See [Sutton,Barto, 1998](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node16.html)


## Lambda

The `lambda` is the averaging parameter of n-step backups.
It controls how the backups is done towards the returns or in other word how the present reinforcement are affected by future rewards.

Any value between 0 to 1 modulates the behavior from a TD(0) algorithm where only the present reward affects the learning
to TD(1) or Monte Carlo method where all the future rewards affect the present learning

See [Sutton,Barto, 1998](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node74.html)


## Eta

The `eta` is the learning rate parameter.
It controls the speed of gradient descent algorithm to change the synapse weights of neural network.
Eta must be positive.

See [wikipedia](https://en.wikipedia.org/wiki/Stochastic_gradient_descent), [Sutton,Barto, 1998](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node87.html)


## MaxTrainingSample

The `maxTrainingSample` of the `TDParms` sets the number of recent samples used in background training process.

If the `maxTrainingSample` is set to zero no batch trainer will be created.

It is applied only by akka implementation.
    
