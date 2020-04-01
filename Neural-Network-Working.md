# Working of a Neural Network
![A gif explaining how a binary classifier neural network works!](https://miro.medium.com/max/2400/1*36MELEhgZsPFuzlZvObnxA.gif)

Hello! Good to see you!
Well, I hope that Andrew Ng's explanation was more than sufficient to help you guys understand how backprop works!
However, we have compiled below a basic summary for the same.

As you can see above, the gif shows a dumbed-down version of a binary dog and cat classifier.
The classifier takes in as input an image and predicts whether it is a dog or a cat!
( You will learn about working with images later.)

That is pretty similar to logistic regression classifier where you can take Dog as one and a Cat as 0 and the image being input as some other arbitrary data!

So we will now move ahead, answering an important question,

#### *How does it work?*

A neural network's functioning is essentially divided into 3 stages:
 - Forward Prop (too lazy to type *propogation*);
 - Back Prop; and, 
 - Gradient Descent
 
 We will go through the above stages one by one!

### Forward propagation

In this stage, the input data travels through the computation graph to give you the required output!
Here *x* is the input data, *w* represents the weights and *b* is the bias (constant).
Using these value, you compute *z*, apply the sigmoid activation function on the computed value to obtain *a*, and finally compute the loss, *L*, indicating how close is our predicted value to the actual value.

![enter image description here](https://lh3.googleusercontent.com/proxy/ZUU4JzmpJk_E81A42LO9PQPoeYs2Fhc8T8fdHUZGlQItwUPelIlYFMDm_t3VbiOTZFpMjl13GN4h6GkGwFFFrkeD4ppDVbPeo3DKWis493sO)

Forward Propagation:
- You get X
- You compute <br>![$A = \sigma(w^T X + b) = (a^{(1)}, a^{(2)}, ..., a^{(m-1)}, a^{(m)})$](https://github.com/whopriyam/IECSE-ML-SUMMER-PROJECT/blob/master/images%20for%20wiki/im1.png?raw=true)
- You calculate the cost function: <br>![$J = -\frac{1}{m}\sum_{i=1}^{m}y^{(i)}\log(a^{(i)})+(1-y^{(i)})\log(1-a^{(i)})$](https://github.com/whopriyam/IECSE-ML-SUMMER-PROJECT/blob/master/images%20for%20wiki/im2.png?raw=true)

### So what do you do with the Loss?
Answer:  You apply **Gradient Descent**.
What is our main goal? To obtain a model that accurately classifies the inputs, or, more accurately, a model in which my predicted values are very close to the actual values. That is, my loss is *minimum.*

Gradient descent is an algorithm that does just that. It helps minimise the loss to get better predictions. 
![enter image description here](https://media3.giphy.com/media/O9rcZVmRcEGqI/source.gif)

When plotting the Loss vs the Weights, we get a graph similar to this
![enter image description here](https://rasbt.github.io/mlxtend/user_guide/general_concepts/gradient-optimization_files/ball.png)
From calculus, we know that the slope at a minimum is 0.
That's what we wanna do, we want to update the weights/parameters, till we reach a point on the curve where the loss has become minimum, i.e. where the slope becomes zero.
The equation for gradient descent is:<br>

![enter image description here](https://github.com/whopriyam/IECSE-ML-SUMMER-PROJECT/blob/master/images%20for%20wiki/im3.png?raw=true)

And to compute the above gradient, we need to perform backprop.
### Back Propagation
Back propagation is basically the process of sending the computed loss backwards through the computation graph in order to compute the gradients in each stage.

**Note**: dx implies <br>![](https://github.com/whopriyam/IECSE-ML-SUMMER-PROJECT/blob/master/images%20for%20wiki/im5.png?raw=true)

![enter image description here](https://lh3.googleusercontent.com/proxy/ZUU4JzmpJk_E81A42LO9PQPoeYs2Fhc8T8fdHUZGlQItwUPelIlYFMDm_t3VbiOTZFpMjl13GN4h6GkGwFFFrkeD4ppDVbPeo3DKWis493sO)
<br>
Here are the formulas for computing the gradients: 
<br>
![enter image description here](https://github.com/whopriyam/IECSE-ML-SUMMER-PROJECT/blob/master/images%20for%20wiki/im4.png?raw=true)


**Note**: J refers to the cost function, the sum of the individual losses.


For a deeper/better understanding of backpropagation, you can watch,

 -  this video part of Stanford's CS231n lectures is amazing:
https://youtu.be/i94OvYb6noo
 - This playlist also explains backprop and gradient descent nicely! https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi

Please have a look at it!

If any doubts, don't hesistate from contacting your mentors!

Regards!
*IECSE ML Team*
