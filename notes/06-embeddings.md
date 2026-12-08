# Embeddings

*Section: LLMs & Transformers*

## Say it in the interview

Embeddings map words or documents to dense vectors where similar meanings sit close together. That geometry powers semantic search, RAG retrieval, clustering and recommendations.

## Key points

- Trained so contextually similar items get similar vectors.
- Similarity usually measured by cosine similarity; magnitude is ignored.
- Vector databases index embeddings for fast nearest-neighbour search (ANN).
- Embedding quality decides RAG quality — chunking and model choice matter.

## Diagram

```mermaid
flowchart LR
    T["Text"] --> M["Embedding model"]
    M --> V["Vector e.g. 1536 dims"]
    V --> DB["Vector index"]
    Q["Query text"] --> M2["Same model"]
    M2 --> S["Cosine similarity search"]
    DB --> S
    S --> R["Top-k nearest chunks"]
```

## Likely interview questions

**Q: Why cosine similarity over Euclidean?**

A: It compares direction (meaning) and ignores vector length, which often reflects frequency not relevance.

**Q: How do embeddings enable RAG?**

A: Documents and query are embedded in the same space; nearest chunks are retrieved as context for the LLM.

**Q: What breaks embedding search?**

A: Domain mismatch, bad chunking, or changing the embedding model without re-indexing.

## Practice resource

- [Semantle](https://semantle.com)
- [Contexto](https://contexto.me)
