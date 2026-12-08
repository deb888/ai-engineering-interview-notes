# Jailbreak Arena

*Section: AI Security & Agents*

## Say it in the interview

Jailbreaks bypass a model's safety training to get disallowed output. Arenas benchmark attack and defence methods, showing that safety is an arms race — layered defence and monitoring matter more than any single filter.

## Key points

- Common techniques: role-play framing, encoding/obfuscation, many-shot priming.
- Defences: input/output classifiers, refusal training, monitoring and rate limits.
- No defence is perfect; assume some attacks succeed and limit blast radius.
- Track jailbreak success rate as a release metric.

## Diagram

```mermaid
flowchart TD
    A["Jailbreak attempt"] --> F1["Input filter"]
    F1 --> M["Model safety training"]
    M --> F2["Output classifier"]
    F2 --> O{"Disallowed content?"}
    O -- Blocked --> S["Safe refusal"]
    O -- "Slipped through" --> L["Log, learn, patch"]
```

## Likely interview questions

**Q: Name two jailbreak techniques.**

A: Role-play/hypothetical framing and obfuscation such as encoding or splitting the request.

**Q: Why layered defence?**

A: Each layer catches different attacks; a single filter is a single point of failure.

**Q: How do you measure safety progress?**

A: Jailbreak success rate on a fixed adversarial benchmark across releases.

## Practice resource

- [Gray Swan Arena](https://app.grayswan.ai/arena)
