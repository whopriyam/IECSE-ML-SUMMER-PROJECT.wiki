Now before we proceed we hope you have good about Logistic Regression. You can refer to this link if you are new to Logistic Regression:  [Logistic Regression Theory](https://github.com/whopriyam/IECSE-ML-Winter-19/wiki/Logistic-Regression-Theory) and [Logistic Regression Model](https://github.com/whopriyam/IECSE-ML-Winter-19/wiki/Logistic-Regression-Model) along with its [Implementation](https://github.com/whopriyam/IECSE-ML-Winter-19/tree/master/Week%203/Logistic%20Regression%20Model).

<h2>What is a Shallow Neural Network</h2>

We have seen that a Logistic Regression (LR) model can act as a single neuron. Given an input along with its corresponding weights it generates an output. Thus, if we stack multiple LR Nodes (Neurons) we get a layer of a Neural Network or in technical terms a *Hidden Layer*.

A neuron can be pictured like this :

![LR Node](https://miro.medium.com/max/651/1*eQymgb-r347UOVBvBGvi0Q.png)

A Neural Newtork is built using several such Hidden Layers. A **Shallow Neural Network** consists of only 1 or 2 hidden layers.

A Shallow Neural Network with a single hidden layer looks like this :

![SNN](https://miro.medium.com/max/489/1*CfdaqnNb6RHLzPJTt1UXjQ.png)

<h2>The Hidden Layer - Forward Pass, Loss Computation, Backward Pass</h2>

The hidden layer comprises of various neurons, each of which performs the above 2 calculations. The 4 neurons present in the hidden layer of our shallow neural network compute the following:

![Computing Outputs](https://miro.medium.com/max/636/1*n6VFcapcbmSwR3kDOOCjNA.png)

In the equations given above: 

1. The superscript number [i] denotes the layer number and the subscript number j denotes the neuron number in a particular layer.
2. X is the input vector consisting of 3 features.
3. W[i]j is the weight associated with neuron j present in the layer i.
4. b[i]j is the bias associated with neuron j present in the layer i.
5. Z[i]j is the intermediate output associated with neuron j present in the layer i.
6. A[i]j is the final output associated with neuron j present in the layer i.

7. Sigma is the sigmoid activation function. Mathematically it is defined as:

![Sigmoid Activation function](https://miro.medium.com/max/300/1*s5aP_gj-4Yp4M43rdJOldw.png)

We could vectorize all of the above equations and condense them into a single line: 

![Vectrorization](https://miro.medium.com/max/383/1*Jray1MUI1EJU-W-rGUPPZA.png)

1. The first equation computes all the intermediate outputs Z in single matrix multiplication.
2. The second equation computes all the activations A in single matrix multiplication.

<h2>The Shallow Neural Network</h2>

A neural network is built using various hidden layers. Now that we know the computations that occur in a particular layer, let us understand how the whole neural network computes the output for a given input **X**. These can also be called the **forward-propagation** equations.

![Forward Prop](https://miro.medium.com/max/421/1*YAnJpLREsrnodz6IkKsGFg.png)

1. The first equation calculates the intermediate output Z[1] of the first hidden layer.
2. The second equation calculates the final output A[1] of the first hidden layer.
3. The third equation calculates the intermediate output Z[2] of the output layer.
4. The fourth equation calculates the final output A[2] of the output layer which is also the final output of the whole neural network.

We also have to intialize the weights and the biases of the neural network.

W1 (weight matrix for hidden layer) and W2(wight matrix for output layer) parameters are initialized randomly using the numpy random function. Multiplied by 0.01 as we do not want the initial weights to be large, because it will lead to slower learning. b1 and b2 are initialized to zeros.

After the network undergoes a forward pass we procure our predictions, thus the next step is to check how much our predictions differ from the actual values. We use a metric such as the logarithmic loss function to compute our error as squaring the prediction will results in non-convex function with many local minimums.

The **loss function** to penalize the outputs looks like this :

![Metric](https://miro.medium.com/max/569/1*QJP6E2-ivwxFVFF6S85ykw.png)
where m = Number of training examples

Back propagation is used to calculate the gradients(slope/derivatives) of the loss function with respect to the model parameters. To minimize our cost we use the GD algorithm, which uses the computed gradients to update the parameters so that the our cost keeps reducing over iterations, i.e it help move towards global minimum.

Below are the gradient/slope computing formulae for each of the model parameters. ‘m’ is number of training examples: 

![BackProp](https://miro.medium.com/max/1116/1*TVHDkZdUG4Xn9eJiyHllKw.png)

Once we have computed our gradients, we multiply them with a factor called learning-rate (converging rate) and subtract from the initial parameters to get the updated parameters(weights and biases). Learning rate should be minimal so that we will not miss the global minimum point.

W1 = W1 - learning_rate * dW1
b1 = b1 - learning_rate * db1
W2 = W2 - learning_rate * dW2
b2 = b2 - learning_rate * db2

We'll be applying to the above methods to implement a shallow neural network from scratch using python libraries.



