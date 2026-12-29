# Building A Dense Network Using Keras Sequential Model For Regression Task

## Overview

This experiment investigates how we can build dense neural networks with the help of Sequential Models in Keras library for regression tasks.

## Implementation

__Dataset Overview__

The dataset is about the compressive strength of different samples of concrete based on the volumes of the different ingrediants that were used to make them.

The Ingrediants include:
- Cement
- Blast furnace slag
- Fly ash
- Water
- Superplasticizer
- Coarse aggregate
- Fine aggregate


### Requirements

- NumPy
- Pandas
- TensorFlow

### Methodology

__Model Architecture__

Our nerual network architecture is as follows:
- Input: ```n_cols``` 
- Number of hidden layers: 2
- Number neurons in each hidden layer: 50
- Activation function for both hidden layer: ```relu```
- Number of ouput neurons: 1
- Weight Optimization Algorithm: ```Adam```
- Error metric: ```mean_squared_error```

    This is implemented using the ```regression_model()``` function

__Training Strategy and model parameters__

- We train the model on 70% of the data, leaving 30% for validation.
- The model is trained for 100 epochs

__Data Normalization__

We normalize the predictors data by subtracting the mean and dividing by the standard deviation

## Observations

- The dataset is very clean, no null values.

- Based on the results, we notice that:

    - Adding more hidden layers to the model increases its capacity to learn and represent complex relationships within the data. This allows the model to better identify, as a result, the model becomes more effective at fitting the training data and potentially improving its predictions.

    - By reducing the proportion of data set aside for validation and using a larger portion for training, the model has access to more examples to learn from. This additional training data helps the model improve its understanding of the underlying trends, which can lead to better overall performance.

## References

- Keras Activation Function: https://keras.io/api/layers/activations/
- Keras Models: https://keras.io/api/models/
- Keras Optimizers: https://keras.io/api/optimizers/
- Keras Metrics: https://keras.io/api/metrics/