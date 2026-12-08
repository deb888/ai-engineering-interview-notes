# Prompt Injection

*Section: AI Security & Agents*

## Say it in the interview

Prompt injection is when untrusted input — user text, a web page, a document — contains instructions that hijack the model's behaviour. The model cannot reliably tell instructions from data, so defence must be architectural.

## Key points

- Direct injection: user tries to override the system prompt.
- Indirect injection: malicious instructions hidden in retrieved content (RAG, browsing, email).
- Defences: least-privilege tools, output validation, separating data from instructions, human approval for sensitive actions.
- Never put secrets in the prompt and assume they stay secret.

## Diagram

```mermaid
flowchart TD
    U["Untrusted input with hidden instructions"] --> M["LLM"]
    S["System prompt"] --> M
    M --> X{"Follows injected instruction?"}
    X -- Yes --> H["Harm: leak / wrong action"]
    X -- "Blocked by guardrails" --> OK["Safe response"]
```

## Likely interview questions

**Q: Direct vs indirect prompt injection?**

A: Direct comes from the user; indirect is planted in content the model reads, like a web page or document.

**Q: Can a better system prompt fully fix it?**

A: No — models treat all text similarly; you need tool restrictions, validation and least privilege around the model.

**Q: First defence you would add to an agent?**

A: Restrict tool permissions and require human approval for irreversible actions.

## Practice resource

- [Gandalf (Lakera)](https://gandalf.lakera.ai)
