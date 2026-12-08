# GPU / CUDA

*Section: Performance & Scale*

## Say it in the interview

GPUs run thousands of threads in parallel, which suits the matrix maths of ML. CUDA code launches kernels over a grid of thread blocks; performance comes from coalesced memory access and keeping data on-device.

## Key points

- Threads are grouped in warps (32) and blocks; blocks run on streaming multiprocessors.
- Memory hierarchy: registers > shared memory > global memory — reuse data in shared memory.
- Host-device transfers over PCIe are slow; minimise them.
- Frameworks hide CUDA, but profiling still needs this mental model.

## Diagram

```mermaid
flowchart TD
    CPU["CPU: launch kernel"] --> G["Grid of blocks"]
    G --> B1["Block: threads + shared memory"]
    G --> B2["Block: threads + shared memory"]
    B1 --> GM["Global GPU memory"]
    B2 --> GM
    GM --> R["Results back to CPU"]
```

## Likely interview questions

**Q: Why are GPUs faster than CPUs for ML?**

A: ML is dense parallel maths; GPUs have thousands of simple cores versus a CPU's few complex ones.

**Q: What is memory coalescing?**

A: Adjacent threads reading adjacent addresses so hardware merges them into few transactions.

**Q: Biggest CUDA performance killer?**

A: Uncoalesced global-memory access and frequent CPU-GPU transfers.

## Practice resource

- [GPU Puzzles (srush)](https://github.com/srush/GPU-Puzzles)
