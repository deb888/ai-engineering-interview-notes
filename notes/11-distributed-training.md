# Distributed Training

*Section: Performance & Scale*

## Say it in the interview

Distributed training splits work across GPUs: data parallelism copies the model and averages gradients, while model parallelism splits the model itself when it does not fit on one device.

## Key points

- Data parallel: each GPU sees different data; gradients are all-reduced each step.
- Gradient accumulation simulates a bigger batch on limited memory.
- ZeRO/FSDP shard optimiser states and parameters to save memory.
- Communication cost grows with model size — overlap it with compute.

## Diagram

```mermaid
flowchart TD
    D["Dataset shards"] --> G1["GPU 1: forward/backward"]
    D --> G2["GPU 2: forward/backward"]
    G1 --> AR["All-reduce gradients"]
    G2 --> AR
    AR --> U["Same update on every GPU"]
```

## Likely interview questions

**Q: Data vs model parallelism?**

A: Data parallel replicates the model across data shards; model parallel splits layers/tensors when the model is too big for one GPU.

**Q: What does all-reduce do?**

A: Sums gradients across GPUs so every replica applies the identical update and stays in sync.

**Q: How do you train with a huge effective batch on small GPUs?**

A: Gradient accumulation over micro-batches before each optimiser step.

## Practice resource

- [LLM Training Puzzles (srush)](https://github.com/srush/LLM-Training-Puzzles)
