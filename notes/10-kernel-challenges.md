# Kernel Challenges

*Section: Performance & Scale*

## Say it in the interview

Writing custom GPU kernels — matmul, softmax, attention — teaches where time actually goes: memory bandwidth, not arithmetic. Tiling and fusion are the two big wins.

## Key points

- Most ML kernels are memory-bound; arithmetic intensity decides optimisation strategy.
- Tiling loads a block into shared memory once and reuses it many times.
- Kernel fusion (e.g. FlashAttention) avoids writing intermediates to global memory.
- Profile first: measure occupancy and bandwidth before optimising.

## Diagram

```mermaid
flowchart LR
    A["Naive kernel: global memory every step"] --> B["Profile: memory-bound"]
    B --> C["Tile into shared memory"]
    C --> D["Fuse operations"]
    D --> E["Faster kernel, same maths"]
```

## Likely interview questions

**Q: What makes a kernel memory-bound?**

A: It moves more bytes than it computes; performance is capped by bandwidth, not FLOPs.

**Q: What does FlashAttention optimise?**

A: It tiles attention and fuses softmax so the big attention matrix never hits global memory.

**Q: First step when a model is slow on GPU?**

A: Profile to find the hot kernel and whether it is compute- or memory-bound.

## Practice resource

- [LeetGPU](https://leetgpu.com)
- [Tensara](https://tensara.org)
