# Building A Dense Network Using Keras Sequential Model For Classification Task


## Overview

This experiment investigates how keras Sequential Model can be used to build a classification model for MNIST dataset enabling us to compare how traditional neural networks perform in comparison to Convolutional Neural Network.

## Concepts

__Saving the model__

To save the model after training - we use the .save() method:
```
model.save('classification_model.keras')
```
NOTE: The models contains multidimensional arrays of data, therefore we save the model as a ```.keras``` file.

*Other accepted file format include: ```.h5```*


__Using a pre-trained model__

To use a pretrained model, use the ```load_model()``` function from keras.saving

```
pre_trained_model = keras.saving.load_model('classification_model.keras')
```

## Implementation

__Dataset Overview__

The MNIST database, short for Modified National Institute of Standards and Technology database, is a large database of handwritten digits that is commonly used for training various image processing systems. The database is also widely used for training and testing in the field of machine learning.

The MNIST database contains 60,000 training images and 10,000 testing images of digits written by high school students and employees of the United States Census Bureau.

### Requirements

- TensorFlow
- Mathplotlib

### Methodology

__1. Load Dataset__

First we load the data from the keras library

__2. Convert the data into required format__

Since, we cannot pass the image as it is to a convential neural network- We need to flatten the images into 1D vectors.

__3. Normalize the image vectors__

A pixel values lies in the range to 0 to 255. Therefore we normalize each image so that each pixel value lies in the range of 0 to 1.

__4. Build a conventional neural network__

The neural network architecture adopted by this experiment is as follows:

- Input = ```num_pixles```
- Number of hidden layers: 2
- Number of neurons in First hidden layer: ```num_pixels```
- Number of neurons in the second hidden layer: 100
- Activation function for each hidden layer: relu
- Number of neurons in the output layer: 10
- Activation function for the output layer: SoftMax
- Weight optimization algorithm: ```adam```
- Error metric (Loss measure): ```categorical_crossentropy```
- Evaluation metric: Accuracy

__5. Train and Evaluate the model__

We train the model for 10 epochs and observe its performance by monitoring its accuracy.
