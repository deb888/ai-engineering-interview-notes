# Neural Networks

*Section: Foundations*

## Say it in the interview

A neural network stacks layers of weighted sums plus non-linear activations. Depth lets it compose simple features into complex ones, and training adjusts weights by backpropagation to minimise a loss.

## Key points

- Each neuron: `activation(Wx + b)`; without non-linearity, stacked layers collapse to one linear map.
- Hidden layers learn features; output layer + loss define the task (softmax+cross-entropy for classification).
- Regularisation: weight decay, dropout, early stopping fight overfitting.
- Architecture choice follows data: CNNs for images, transformers for sequences.

## Diagram

```mermaid
flowchart LR
    I["Input layer"] --> H1["Hidden layer + ReLU"]
    H1 --> H2["Hidden layer + ReLU"]
    H2 --> O["Output layer"]
    O --> L["Loss vs labels"]
    L -. "backprop" .-> H1
```

## Likely interview questions

**Q: Why do we need activation functions?**

A: Without them any stack of linear layers equals a single linear layer, so the network cannot model non-linear patterns.

**Q: How do you fight overfitting?**

A: More data, regularisation, dropout, smaller model, early stopping on validation loss.

**Q: ReLU vs sigmoid in hidden layers?**

A: ReLU avoids saturation and vanishing gradients and is cheap; sigmoid saturates and slows learning.

## Practice resource

- [TensorFlow Playground](https://playground.tensorflow.org)
