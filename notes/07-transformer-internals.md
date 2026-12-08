# Transformer Internals

*Section: LLMs & Transformers*

## Say it in the interview

A transformer block combines multi-head self-attention, which lets every token look at every other token, with a feed-forward network. Residual connections and layer norm keep deep stacks trainable.

## Key points

- Attention: `softmax(QK^T / sqrt(d)) V` — queries match keys to weight values.
- Multi-head = several attention patterns in parallel (syntax, position, semantics).
- Positional encoding / RoPE injects word order, since attention itself is order-blind.
- Decoder-only models (GPT-style) add a causal mask so tokens cannot see the future.

## Diagram

```mermaid
flowchart TD
    X["Token embeddings + position"] --> A["Multi-head self-attention"]
    A --> R1["Add residual + LayerNorm"]
    R1 --> F["Feed-forward network"]
    F --> R2["Add residual + LayerNorm"]
    R2 --> O["Next-token logits"]
```

## Likely interview questions

**Q: Why scale attention by sqrt(d)?**

A: Large dot products push softmax into saturation with tiny gradients; scaling keeps variance stable.

**Q: What does the causal mask do?**

A: It blocks attention to future tokens so the model learns to predict the next token, not copy it.

**Q: Why residual connections?**

A: They give gradients a shortcut path, enabling very deep networks to train.

## Practice resource

- [LLM Visualization (bbycroft)](https://bbycroft.net/llm)
- [Transformer Explainer (Polo Club)](https://poloclub.github.io/transformer-explainer)
