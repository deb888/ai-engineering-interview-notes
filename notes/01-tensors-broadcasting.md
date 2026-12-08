# Tensors & Broadcasting

*Section: Foundations*

## Say it in the interview

A tensor is a multi-dimensional array — scalar, vector, matrix, and beyond. Broadcasting lets operations combine tensors of different shapes by stretching size-1 dimensions, so I can write vectorised code instead of loops.

## Key points

- Shape rules: align dimensions from the right; each pair must be equal or one must be 1.
- A size-1 dimension is virtually repeated — no big copy is made.
- Most shape bugs come from missing an axis; `unsqueeze`/`reshape` fix alignment.
- Vectorised tensor ops run on GPU in parallel — this is why ML code is fast.

## Diagram

```mermaid
flowchart LR
    A["A shape (3, 1)"] --> C["Broadcast align right"]
    B["B shape (1, 4)"] --> C
    C --> D["Result shape (3, 4)"]
    D --> E["Element-wise op, no loops"]
```

## Likely interview questions

**Q: When do two shapes fail to broadcast?**

A: When an aligned pair differs and neither is 1, e.g. (3,) vs (4,).

**Q: Why avoid Python loops over tensors?**

A: Loops run element-by-element on CPU; vectorised ops use parallel GPU kernels and are far faster.

**Q: How do you add a column vector to every row of a matrix?**

A: Keep it shape (n,1); broadcasting stretches it across columns automatically.

## Practice resource

- [Tensor Puzzles (srush)](https://github.com/srush/Tensor-Puzzles)
