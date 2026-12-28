# Implementing Backpropagation

## Overview

This Implementation investigates the backpropagation algorithm by building a neural network to learn the XOR gate.

## Concept

Backpropagation is the key algorithm used for training neural networks, allowing them to learn from data. It is based on the gradient descent optimization technique and works by iteratively adjusting the weights and biases of the network to minimize the error between the predicted and actual outputs.

The neural network works in 5 stages: 
1. Forward pass
    * The input **X** is multiplied by the weights **w1** and passed through the first layer, followed by the application of the sigmoid or ReLU activation function. This gives the output for the hidden layer.
    * The output of the hidden layer is then passed through the second set of weights **w2** to compute the final output. Again, a sigmoid activation function is used to generate the final output **a2**.
    
2. Error calculation
    * The error is computed as the difference between the expected output **(d)** and the actual output **(a2)**.
3. Backward pass
    * **Output Layer**: The derivative of the sigmoid activation function is applied to the error, producing the gradient for the output layer **(da2)**. This is used to calculate how much the weights in the output layer need to be adjusted.
    * **Hidden Layer**: The error is then propagated backward to the hidden layer. The gradient at the hidden layer **(da1)** is computed by taking the dot product of the transpose of the weights **(w2.T)** and the gradient from the output layer. The derivative of the activation function (sigmoid or ReLU) is used to adjust this error.
4. Weights and bias updates
    * After computing the **gradients (dz1, dz2)**, the **weights (w1, w2)** and **biases (b1, b2)** are updated using the **learning rate (lr)** and **the gradients**. The updates are done to minimize the error and improve the model’s predictions.
5. Training:
    * This entire process is repeated over many iterations **(epochs)**. During each epoch, the model adjusts its weights and biases to reduce the error. Over time, the network learns to approximate the XOR function.

## Implementation

Step 1: We define the inputs (X) and outputs (d)
Step 2: We initialize the network with random weights and biases




## Execution

## observation

Understanding how the weights are repersented in matrix format:

```
w1 = np.random.rand(hidden_size, input_size) * 2 - 1
```

this line creates a 2x2 matrix, were each row contains the weights associated with a neuron in the first hidden layer.

1st row --> 1st neuron
2nd row --> 2nd neuron

2. Adding matrices of different order

when we compute the weighted sum for the neurons belogning to the first hidden layer, we come accros the following equation

```
z1 = np.matmul(w1, X) + b1
```

As per the rules of linear algebra, we can only add matrices of same order.
Now, since we are multiplying w1 (2, 2) and X (2, 4) the resultant matrix (lets call it C) would have the order (2, 4).

after computing this, we add b1 (2, 1) to the above result. This clearly violates the rules of matrix addition as O(C) != O(b1). We think we will encounter an error, but nothing happens!

This is because, Numpy uses **broadcasting** to make this operation possible.
Conceptually it broadcasts b1 across all four columns
b1 = [[s1               [[s1  s1  s1  s1
       s2]]      -->      s2  s2  s2  s2]]

Therefore the addition C + b1 now becomes possible as O(C) == O(b1)







## Implementation Changes
Note: we are switching from using np.dot() to np.matmul() for performing matrix multiplication.


## Other things to include:
A diagram of the network clearly showing the weights and biases and then writting it in matrix format (a map from diagram to matrix representation for easy visualization)