# ML from Scratch

*Section: Foundations*

## Say it in the interview

Implementing core algorithms by hand — linear regression, k-means, a small neural net — proves I understand the maths under the libraries. In interviews I explain the objective, the update rule, and the complexity before naming any library call.

## Key points

- Start from the loss/objective, derive the update, then code it with NumPy.
- Gradient descent: repeat `w -= lr * grad` until convergence; learning rate controls step size.
- Always normalise features so optimisation is well-conditioned.
- Know time/space complexity of what you implement.

## Diagram

```mermaid
flowchart TD
    A["Define objective / loss"] --> B["Derive gradient or update rule"]
    B --> C["Implement with NumPy"]
    C --> D["Test on small known data"]
    D --> E["Compare with library result"]
```

## Likely interview questions

**Q: How would you implement linear regression from scratch?**

A: Minimise MSE; either closed-form normal equation or gradient descent on weights with normalised features.

**Q: Gradient descent vs closed form?**

A: Closed form is exact but O(d^3) and needs matrix inverse; gradient descent scales to large data and non-convex losses.

**Q: How do you check your implementation?**

A: Compare against scikit-learn on the same data and test edge cases like constant features.

## Practice resource

- [Deep-ML](https://www.deep-ml.com)
