# Implementing ANN Forward Propogation from sratch 

## Overview
This experiment invetigates the working of a simple Artificial Neural Network (ANN) primarily focusing on the forward propagation step involved in training a ANN.

## Concept
The general architecture of a Neural Network (NN) would have the following attributes:
- Number inputs: ```n```
- It could have many hidden layers with different number of neurons in each layer
- It could have more that 1 output (i.e more than 1 neuron in the output layer)

**Diagram** <br><br>
<img src="http://cocl.us/general_neural_network" alt="Neural Network General" width="600px">

*NOTE: The above diagram does not depict the general architecture of a neural network, however provides a simple visual which has similar characteristics of the general architecture.*

## Implementation
The network is built as a modular pipeline using nested Python dictionaries to represent layer-wise and neuron-wise parameters.

### Requirements
- `numpy`

### Methodology
This approach tries to implement the ANN architecture and forward propagation using following functions:

1. initialize_network()
2. compute_weighted_sum()
3. sigmoid_activation()
4. forward_propagation()

#### `initialize_network()`
*NOTE: This function uses dictionary data structure to store the weights and bias of each neuron (layer wise)*

It initializes the network of required shape with random weights and biases.

**Parameters:**
- num_inputs (int): Number of inputs to the network
- num_hidden_layers (int): Number of hidden layers in the network
- num_hidden_nodes (list): Number of neurons corresponding to each hidden layers
- num_output_nodes (int): Number of outputs of the network

**Returns:** The network in dictionary format

**Expected output:**
```
network = {
    "layer_1" : {
        "node_1" : {"weights" : [], "bias" : []},
        ...
        ...
        "node_n" : {"weights" : [], "bias" : []}
    },
    ...
    ...
    "layer_m" : {
        "node_1" : {"weights" : [], "bias" : []},
        ...
        ...
        "node_n" : {"weights" : [], "bias" : []}
    },
    "output": {
        "node_1" : {"weights" : [], "bias" : []},
        ...
        ...
        "node_n" : {"weights" : [], "bias" : []}
    }
}
```

#### `compute_weighted_sum()`
Computes the weighted sum of inputs.
    
**Parameters:**
- inputs (ndarray): Inputs to the neuron
- weights (ndarray): Weights associated with the neuron
- bias (ndarray): Bias associated with the neuron

**Returns:** weighted sum (float)

#### `sigmoid_activation()`
Computes the sigmoid activation value of the given neuron.

**Parameters:**
- weighted_sum (float): The weighted sum of the given neuron

**Returns:** Activation value (float)

#### `forward_propagate()`
Implements the forward propagation step for a given network.

**Procedure:**
1. Feed the inputs to the first hidden layer
2. Compute the weighted sum at the nodes of the current layer.
3. Compute the output of the nodes of the current layer.
4. Set the ouput of the current layer to be the input to the next layer.
5. Move to the next layer in the network.
6. Repeat step 2 - 5 until we compute the output of the output layer.

**Parameters:**
- network (dict): The neural network for which forward pass must be performed.
- inputs (ndarray): The inputs to the network.

**Returns:** Predicted output for a given input

## Execution
Instructions to run the program:

- STEP 1: Initialize the network using ```initialize_network()```
- STEP 2: Pass the initialized network and the inputs to ```forward_propagate()```