# src/celestialvault/instances/inst_network.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_network.py`

## Module Description

Provides neural network-related classes, including a three-layer feedforward neural network, a composable layer abstraction, a sequential network container, and loss functions.

## Imports

- `from __future__ import annotations`
- `random` - data shuffling
- `numpy` - matrix operations
- `numpy.random` - weight initialization
- `scipy.special` - sigmoid function (`expit`)
- `tqdm` - progress bar

## Classes

### `NeuralNetwork`

- Inherits: None
- Description: Three-layer feedforward neural network (input layer, hidden layer, output layer), trained with sigmoid activation and backpropagation.

- Constructor: `__init__(self, inputnodes, hiddennodes, outputnodes, learningrate)`
  - Parameters:
    - `inputnodes` (`int`): Number of input layer nodes.
    - `hiddennodes` (`int`): Number of hidden layer nodes.
    - `outputnodes` (`int`): Number of output layer nodes.
    - `learningrate` (`float`): Learning rate.
  - Attributes:
    - `self.wih` (`ndarray`): Weight matrix from the input layer to the hidden layer, shape `(hiddennodes, inputnodes)`.
    - `self.who` (`ndarray`): Weight matrix from the hidden layer to the output layer, shape `(outputnodes, hiddennodes)`.
    - `self.activation_function`: Sigmoid activation function.

- Methods:

  #### `train(self, input_list, targets_list)`
  - Signature: `train(self, input_list, targets_list) -> tuple`
  - Description: Performs one training pass on the network using the backpropagation algorithm.
  - Parameters:
    - `input_list`: List of input data.
    - `targets_list`: List of target output data.
  - Returns: A `(final output, output layer error, error update matrix)` tuple.

  #### `query(self, input_list)`
  - Signature: `query(self, input_list) -> int`
  - Description: Performs inference using the trained network and returns the predicted class index.
  - Parameters:
    - `input_list`: List of input data.
  - Returns: The index with the largest value in the output layer (the predicted class).

- Usage Example:

```python
from celestialvault.instances.inst_network import NeuralNetwork
import numpy as np

nn = NeuralNetwork(784, 200, 10, 0.1)

# 训练
inputs = np.random.rand(784)
targets = np.zeros(10)
targets[3] = 1.0
nn.train(inputs, targets)

# 推理
prediction = nn.query(inputs)
print(f"预测类别: {prediction}")
```

- Related: Used standalone, with no cross-module dependencies.

---

### `Layer`

- Inherits: None
- Description: Abstract base class for neural network layers, defining the forward and backward propagation interfaces.

- Constructor: `__init__(self)`
  - Attributes:
    - `params` (`list`): List of layer parameters.
    - `previous` (`Layer | None`): Reference to the previous layer.
    - `next` (`Layer | None`): Reference to the next layer.
    - `input_data`, `output_data`: Forward propagation data cache.
    - `input_delta`, `output_delta`: Backward propagation gradient cache.

- Methods:

  #### `connect(self, next_layer)`
  - Signature: `connect(self, next_layer: Layer) -> None`
  - Description: Connects the current layer with the next layer, establishing bidirectional references.

  #### `forward(self)`
  - Description: Forward propagation (implemented by subclasses).

  #### `get_forward_input(self)`
  - Description: Gets the input data for forward propagation: prioritizes the previous layer's output, otherwise takes its own input data.
  - Returns: The input data for forward propagation.

  #### `backward(self)`
  - Description: Backward propagation (implemented by subclasses).

  #### `get_backward_input(self)`
  - Description: Gets the gradient input for backward propagation: prioritizes the next layer's output gradient, otherwise takes its own input gradient.
  - Returns: The gradient input for backward propagation.

  #### `clear_deltas(self)`
  - Description: Clears the accumulated gradients (subclasses may override).

  #### `update_params(self, learning_rate)`
  - Description: Updates the parameters (subclasses may override).

  #### `describe(self)`
  - Description: Prints the layer description (implemented by subclasses).

- Related: Inherited by `ActivationLayer` and `DenseLayer`; used by `SequentialNetwork`.

---

### `ActivationLayer`

- Inherits: `Layer`
- Description: Activation layer using the sigmoid function. The input dimension equals the output dimension.

- Constructor: `__init__(self, input_dim)`
  - Parameters:
    - `input_dim` (`int`): Input dimension (the output dimension is the same as the input).

- Methods: `forward()`, `backward()`, `describe()`

---

### `DenseLayer`

- Inherits: `Layer`
- Description: Fully connected layer, containing a weight matrix and a bias vector.

- Constructor: `__init__(self, input_dim, output_dim)`
  - Parameters:
    - `input_dim` (`int`): Input dimension.
    - `output_dim` (`int`): Output dimension.
  - Attributes:
    - `self.weight` (`ndarray`): Weight matrix, shape `(output_dim, input_dim)`.
    - `self.bias` (`ndarray`): Bias vector, shape `(output_dim, 1)`.

- Methods: `forward()`, `backward()`, `update_params(learning_rate)`, `clear_deltas()`, `describe()`

---

### `SequentialNetwork`

- Inherits: None
- Description: Sequential neural network container, connecting layers in the order they are added and supporting mini-batch training.

- Constructor: `__init__(self, loss=None)`
  - Parameters:
    - `loss`: Loss function object. It is only assigned `MSE()` when it is `None`; when a custom loss is passed in, the current implementation does not save it to `self.loss`, and subsequent training will raise an error due to the missing `loss` attribute.
  - Prints `Initialize Network...` to the console during construction.

- Methods:

  #### `add(self, layer)`
  - Signature: `add(self, layer) -> None`
  - Description: Adds a layer to the network and automatically connects it to the previous layer.

  #### `train(self, train_data, epochs, mini_batch_size, learning_rate, test_data=None)`
  - Signature: `train(self, train_data, epochs, mini_batch_size, learning_rate, test_data=None) -> None`
  - Description: Trains the network using mini-batch stochastic gradient descent. Each epoch first shuffles the training data, then splits it by `mini_batch_size` and calls `train_batch` for each batch.
  - Parameters:
    - `train_data`: List of training data, where each element is an `(input, target)` tuple.
    - `epochs` (`int`): Number of training epochs.
    - `mini_batch_size` (`int`): Size of each mini-batch.
    - `learning_rate` (`float`): Learning rate.
    - `test_data`: List of test data. Although the default value is `None`, the method unconditionally calls `self.evaluate(test_data)` at the end and prints `correct count / total count`, so in actual use valid test data must be passed in, otherwise iterating over `None` will raise an error.
  - Note: The code for per-epoch evaluation has been commented out; evaluation is performed only once after all `epochs` have finished.

  #### `train_batch(self, mini_batch, learning_rate)`
  - Signature: `train_batch(self, mini_batch, learning_rate) -> None`
  - Description: Performs forward-backward propagation (`forward_backward`) and parameter updates (`update`) for a single mini-batch.

  #### `update(self, mini_batch, learning_rate)`
  - Description: Normalizes the learning rate based on the mini-batch size, updates the parameters of all layers, and clears the gradients.

  #### `forward_backward(self, mini_batch)`
  - Description: Performs forward propagation and backward propagation for each sample in the mini-batch, accumulating gradients.

  #### `single_forward(self, x)`
  - Signature: `single_forward(self, x) -> numpy.ndarray`
  - Description: Performs forward propagation for a single input and returns the final output.

  #### `evaluate(self, test_data)`
  - Signature: `evaluate(self, test_data) -> int`
  - Description: Evaluates the network on the test data and returns the number of correctly predicted samples.

- Usage Example:

```python
from celestialvault.instances.inst_network import SequentialNetwork, DenseLayer, ActivationLayer

net = SequentialNetwork()
net.add(DenseLayer(784, 128))
net.add(ActivationLayer(128))
net.add(DenseLayer(128, 10))
net.add(ActivationLayer(10))

# 训练（train_data 为 [(input_array, target_array), ...] 列表）
net.train(train_data, epochs=5, mini_batch_size=32, learning_rate=0.1, test_data=test_data)
```

- Related: Uses `DenseLayer`, `ActivationLayer`, and the `MSE` loss function.

---

### `MSE`

- Inherits: None
- Description: Mean Squared Error loss function.

- Methods:

  #### `loss(self, predicted, actual)`
  - Signature: `loss(self, predicted, actual) -> float`
  - Description: Computes the mean squared error between the predicted and actual values.

  #### `loss_derivative(self, predicted, actual)`
  - Signature: `loss_derivative(self, predicted, actual) -> numpy.ndarray`
  - Description: Computes the derivative of the mean squared error with respect to the predicted values: `2 * (predicted - actual) / actual.size`.

- Related: Used by default by `SequentialNetwork`.

## Top-Level Functions

### `sigmoid_double(x)`
- Signature: `sigmoid_double(x) -> float`
- Description: Computes the sigmoid value of the scalar x, i.e. `1 / (1 + exp(-x))`.
- Parameters: `x` - input scalar.

### `sigmoid(x)`
- Signature: `sigmoid(x) -> numpy.ndarray`
- Description: Computes the sigmoid activation value element-wise for the array x (via `np.vectorize`).
- Parameters: `x` - input array.

### `sigmoid_prime_double(x)`
- Signature: `sigmoid_prime_double(x) -> float`
- Description: Computes the sigmoid derivative of the scalar x, i.e. `sigmoid(x) * (1 - sigmoid(x))`.
- Parameters: `x` - input scalar.

### `sigmoid_prime(z)`
- Signature: `sigmoid_prime(z) -> numpy.ndarray`
- Description: Computes the sigmoid derivative element-wise for the array z (via `np.vectorize`).
- Parameters: `z` - input array.
