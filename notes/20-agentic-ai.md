# Agentic AI

*Section: AI Security & Agents*

## Say it in the interview

An AI agent is an LLM in a loop: it plans, calls tools, observes results and iterates until the goal is met. The engineering is in tool design, memory, guardrails and evaluation — not just the model.

## Key points

- Core loop: reason -> act (tool call) -> observe -> repeat.
- Tools need clear schemas; validate arguments before executing.
- Memory: short-term context plus long-term retrieval (RAG).
- Guardrails: step limits, human approval, sandboxing, full tracing for debugging.
- Evaluate end-to-end task success, not just single responses.

## Diagram

```mermaid
flowchart TD
    G["Goal"] --> P["LLM plans next step"]
    P --> T["Tool call (validated)"]
    T --> O["Observation / result"]
    O --> D{"Goal met?"}
    D -- No --> P
    D -- Yes --> F["Final answer"]
```

## Likely interview questions

**Q: Agent vs plain chatbot?**

A: An agent acts through tools in a loop toward a goal; a chatbot only replies.

**Q: Biggest agent failure modes?**

A: Loops, wrong tool arguments, prompt injection via tool outputs, and no stopping condition.

**Q: How do you make agents safe?**

A: Least-privilege tools, argument validation, step limits, human approval for sensitive actions, and tracing.

## Practice resource

- [Gandalf Agent Breaker (Lakera)](https://gandalf.lakera.ai/agent-breaker)
