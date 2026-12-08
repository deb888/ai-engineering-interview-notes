# Transformer Puzzles

*Section: LLMs & Transformers*

## Say it in the interview

Building transformer pieces by hand — attention, masking, positional encoding — with only tensor operations shows I understand shapes and mechanics, not just API calls. Most bugs are shape and mask bugs.

## Key points

- Implement attention step by step: project Q/K/V, score, mask, softmax, mix V.
- Track shapes at every step: (batch, heads, seq, head_dim).
- Masking must happen before softmax, using -inf so weights become zero.
- Causal + padding masks combine by broadcasting.

## Diagram

```mermaid
flowchart LR
    X["X (batch, seq, d)"] --> QKV["Project Q, K, V"]
    QKV --> S["Scores QK^T / sqrt(d)"]
    S --> M["Apply mask (-inf)"]
    M --> SM["Softmax"]
    SM --> O["Weighted sum of V"]
```

## Likely interview questions

**Q: Where exactly is the mask applied?**

A: On the attention scores before softmax, so masked positions get zero weight after softmax.

**Q: Common shape bug in attention?**

A: Forgetting to transpose K, or mixing up head and sequence dimensions when reshaping.

**Q: Why split into heads instead of one big attention?**

A: Heads learn different relation types in parallel at the same total compute.

## Practice resource

- [Transformer Puzzles (srush)](https://github.com/srush/Transformer-Puzzles)
