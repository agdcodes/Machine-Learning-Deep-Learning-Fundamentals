# Investigating Sigmoid and ReLU activation function

## Overview
This experiment investigates the nature of Sigmoid and ReLU activation function and it's derivative for a range of input values by plotting their graphs to explain vanishing gradient problem.

## Concept

Different activation functions have different type of characteristic output curves. And, the corresponding gradient values or their derivative are also different. In certain cases, with higher input values, the derivative starts to reach to zero, causing vanishing gradient problem.


__Sigmoid Activation Function__

$$f(z) = \frac{1}{1 + e^{-z}}$$

*Output Range: [0, 1]*

- Produces an "S-shaped" curve, making it suitable for probabilistic outputs or binary classification tasks.

- Continuous, differentiable, and monotonically increasing across its domain (-∞, +∞).

- Its derivative is simple to compute:

    $$f'(z) = f(z) \cdot (1 - f(z))$$

    This is essential for backpropagation.

- Useful for output layers where probabilities are required (e.g., logistic regression).

- Enables non-linear decision boundaries, allowing neural nwetworks to learn complex relationships.

    __Limitations__

    - Suffers from the vanishing gradient problem: For large positive and negative inputs, the gradient approached zero, slowing down the learning in deep networks.

    - Computational expensive due to exponential operations involved.

__Rectified Linear Unit (ReLU) Activation Function__

$$f(z) = max(0, z)$$

*Output Range: [0, +∞]*

- Non-linear but simpler than sigmoid; it outputs zero for negative inputs and the input value for positive inputs.

- The derivative is straight forward:

  $$
  f'(z) =
  \begin{cases}
  1, & x > 0 \\
  0, & x \leq 0
  \end{cases}
  $$

- Mitigates vanishing gradient problem by maintaining a constant gradient (1) for positive inputs, enabling faster convergence in deep networks.

- Computationaly efficient due to simplicity.

    __Limitations__

    - Can lead to ```Dead Neurons```. When neurons output zero consistently due to negative inputs. It does not receive any weight updates, as a result the neuron dies. This can be mitigated by using variants like Leaky ReLU.

## Observation

When we execute the following line of code:
```
sigmoid_grad = sigmoid_derivative(z)
```

We are not required to pass each and every value is z one-by-one because
numpy supports vectorization.

__Vectorization__

Vectorization is the process of performing operations on entier NumPy arrays without explicitly iterating over individual elements using loops.

NumPy automatically applies supported mathematical operations element-wise to each element of an array.

E.g:
```
z = np.array([1, 2, 3])
result = np.exp(z)
```

Here np.exp() calculates the exponential for each element individually.

Key Points:
- Operations are applied element-wise.
- No explicit for loop is required.
- Make code shorter, cleaner, and generally more computationally efficient.
- Particulary useful in neural networks, where mathematical operations are performed on entire vectors and matrices.