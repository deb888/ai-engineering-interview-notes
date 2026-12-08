# Attack & Defend (Tensor Trust)

*Section: AI Security & Agents*

## Say it in the interview

Tensor Trust is a game about prompt extraction and injection: attackers try to steal a secret access code or make the model say a forbidden phrase, defenders write prompts that resist. It shows why prompt-only security fails.

## Key points

- Attack types: extraction (reveal the secret) and injection (force an output).
- Defences layer: input filtering, output checking, and not trusting the prompt alone.
- Any secret in context can potentially be extracted — design accordingly.
- Useful mental model for securing real chatbots and agents.

## Diagram

```mermaid
flowchart LR
    A["Attacker prompt"] --> M["Model + secret in prompt"]
    D["Defender prompt / filters"] --> M
    M --> O{"Secret leaked or phrase forced?"}
    O -- Yes --> W["Attacker wins"]
    O -- No --> S["Defence holds"]
```

## Likely interview questions

**Q: Why is a secret in the system prompt unsafe?**

A: The model can be talked into repeating its context; treat prompt contents as eventually public.

**Q: Extraction vs injection?**

A: Extraction steals hidden instructions/secrets; injection forces the model to produce attacker-chosen output.

**Q: Stronger alternative to prompt defence?**

A: Keep secrets server-side, validate outputs, and gate actions outside the model.

## Practice resource

- [Tensor Trust](https://tensortrust.ai)
