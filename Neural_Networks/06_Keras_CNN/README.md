# Convolutional Neural Networks Using Sequential Model In Keras

## Overview

This experiment investigates how Convolutinoal Neural Networks can be built and evaluated using Sequential Model in Keras.

## Implementation

__Dataset Overview__

The MNIST database, short for Modified National Institute of Standards and Technology database, is a large database of handwritten digits that is commonly used for training various image processing systems. The database is also widely used for training and testing in the field of machine learning.

The MNIST database contains 60,000 training images and 10,000 testing images of digits written by high school students and employees of the United States Census Bureau.

### Requirements

- Tensorflow

### Methodology

__Model Architecture__

The architecure tof the model adopted in this implementation is as follows:

- Input: (28, 28, 1)
- Convolutional Block 1
    - Conv2D layer: 16 (5x5) filters, strides = (1,1), activation = ReLU
    - MaxPooling2D layer: pool_size = (2, 2), strides = (2, 2)
- Fully connected layer
    - Dense layer 1: 100 neurons, activation = ReLU
    - output Dense layer: 10 neurons, activation = SoftMax

- Weight Optimzation Algorithm: ```adam```
- Error Measure: ```categorical_crossentropy```
- Evaluation metric: Accuracy
- Epochs = 10
- batch_size = 200


## Observation

__1. The third dimension of a filter__

We need not provide the third dimension of a filter as keras automatically infers it's value from the input shape. Therefore, for RGB image.. it will automatically set it to 3.

## References

1. https://learnopencv.com/understanding-convolutional-neural-networks-cnn/