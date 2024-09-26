## What was covered

1. Pandas basics and a small finance example
2. Started coding a neural network and backprop trainer from scratch in numpy.

## Details for coding neural networks from scratch

### Task
1. **Aim:** Classify images of numbers as one of [0, ... 9]
2. **Data:** MNIST - Images of handwritten numbers.

### Plan
1. Use one-hot representations to represent classes. That is, represent number j as a vector $e_j$ that is zero everywhere except index j.
2. The neural network will output a vector [p(0), p(1), ... p(9)], which will be a vector of probabilities that the image represents number j.
3. We will train the network to minimize the loss between this vector output and the vector representation $e_j$ of the true label j for each example. The loss could be quadratic loss, cross-entropy loss, etc.

### Code structure
1. **Helper functions:** Vectorize output (to get $e_j$ from j), the sigmoid activation function and its derivative sigmoid_prime.
2. **Cost/Loss functions:** Quadratic and Cross-Entropy Loss.
3. **A class called Network**: Holds everything - backprop function, weight update function, cost and accuracy calculation, etc.