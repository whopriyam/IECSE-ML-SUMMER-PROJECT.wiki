# Keras

## Overview

Keras is a high-level neural networks API, capable of running on top of Tensorflow, Theano, and CNTK. It enables fast experimentation through a high level, user-friendly, modular and extensible API. Keras can also be run on both CPU and GPU, however, it is advisable to use a GPU when training a Neural Network, built using Keras as doing the same on a CPU would take you ages. If you don't have a laptop with a GPU, you can use Google Colab which allows you to use it's online GPU services for free

## Installing Keras

Keras can be installed using pip:
```python
pip install keras
```
or conda:
```python
conda install keras
```

## Creating a model with the sequential API

The easiest way of creating a model in Keras is by using the sequential API, which lets you stack one layer after the other. The problem with the sequential API is that it doesn’t allow models to have multiple inputs or outputs, which are needed for some problems.
Nevertheless, the sequential API is a perfect choice for most problems.

For building a Neural Network model, start with :
```python
import keras
from keras.models import Sequential
from keras.layers import Dense,Dropout
```
Here, we are importing Sequential that allows us to add layers to our model in a sequential order. After that we are importing the 2 types of layers that we want to use in the model i.e. Dense which is a normal fully connected layer and a Dropout Layer. The exact usage of these layers will be covered as you progress through the project and you can refer to this wiki when you are thorough with their meaning and use.

After this, we build our model as follows:
```python
model = Sequential()

model.add(Dense(512,activation='relu',input_shape=input_shape))
model.add(Dropout(0.25))

model.add(Dense(256,activation='relu'))
model.add(Dropout(0.25))

model.add(Dense(128,activation='relu'))
model.add(Dropout(0.1))

model.add(Dense(10,activation='softmax'))
```

Here, the input shape is the shape of data that will be put into our model. Then, we are adding layers in a sequential order i.e. Dense Layers followed by the Dropout. The number inside the Dense represents the the number of neuron units in the layer while activation gives us the activation function for that layer. The number inside the Dropout layer gives us the percentage of Neurons we want to drop.

## Compiling the Model

```python
model.compile(optimizer='adam',loss = 'categorical_crossentropy',metrics=['categorical_accuracy'])
```
Here, we are choosing our optimization algorithm, our loss function and our metric to score the performance of our model

## Training the Model

```python
batch_size = 64
epochs=10

history = model.fit(X_train,Y_train,batch_size=batch_size,epochs=epochs,verbose=1,validation_data=(X_test,Y_test))
```
Here,we choosing our batch size and the number of epochs for training our model.

## Conclusion 
Concluding this wiki, we have given you a basic overview of how the flow of making a neural network using Keras. However, making a model includes data loading and pre-processing as well. Working on this only comes with practice and experience.

Here is some more reading that you can do
https://victorzhou.com/blog/keras-neural-network-tutorial/