# TDParms

The learning algorithm is controlled by several parameters

## Alpha

The alpha is the regularization parameter of the neural networks.
It limits the weights of synapses avoiding them to race the value to instabililty and reducing the
overfitting of the network.

The control of parameter is not applied to the offset synapses allowing the alghoritm to unconstrained change the threshold of neurons.

Any value between 0 and 1 blends the constrain from free changes of weights to all zeros weights.

## Beta

The beta is the step-size parameters that control the action preference of actor. See [Sutton,Barto, 1998](https://webdocs.cs.ualberta.ca/~sutton/book/ebook/node66.html)
