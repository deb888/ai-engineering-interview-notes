# Autodiff & Backpropagation

*Section: Foundations*

## Say it in the interview

Automatic differentiation records every operation in a computation graph, then backpropagation applies the chain rule backwards to get gradients for all parameters in one pass. That gradient is what tells the optimiser how to reduce the loss.

## Key points

- Forward pass: compute predictions and loss, saving intermediate values.
- Backward pass: chain rule multiplies local derivatives from loss back to inputs.
- Reverse mode is efficient when there are many parameters and one scalar loss — exactly the ML case.
- Frameworks (PyTorch autograd) build this graph dynamically as code runs.

## Diagram

```mermaid
flowchart LR
    X["Inputs + weights"] --> F["Forward pass"]
    F --> L["Loss"]
    L --> B["Backward: chain rule"]
    B --> G["Gradients dL/dW"]
    G --> U["Optimiser updates weights"]
    U --> X
```

## Likely interview questions

**Q: Why reverse-mode instead of forward-mode?**

A: One backward pass gives gradients for millions of parameters w.r.t. one loss; forward mode would need a pass per input.

**Q: What causes vanishing gradients?**

A: Repeated multiplication by small derivatives (e.g. sigmoid) shrinks gradients through deep layers; ReLU, residuals and normalisation help.

**Q: What is stored during the forward pass?**

A: Intermediate activations needed to compute local derivatives in the backward pass — the main memory cost of training.

## Practice resource

- [Autodiff Puzzles (srush)](https://github.com/srush/Autodiff-Puzzles)
