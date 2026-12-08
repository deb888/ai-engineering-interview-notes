# AI Red-Team CTF

*Section: AI Security & Agents*

## Say it in the interview

AI red-teaming is structured adversarial testing of models and agents — jailbreaks, extraction, tool abuse — scored like a CTF. It finds failures before attackers do and feeds fixes back into guardrails.

## Key points

- Scope: prompt attacks, data leakage, unsafe tool use, bias/toxicity probes.
- Automate attack suites and run them in CI like regression tests.
- Every successful attack becomes a test case and a guardrail fix.
- Measure attack success rate over time, not one-off anecdotes.

## Diagram

```mermaid
flowchart LR
    A["Attack suite"] --> M["Model / agent under test"]
    M --> S["Score: success rate"]
    S --> F["Fix guardrails"]
    F --> A
```

## Likely interview questions

**Q: What does an AI red team actually do?**

A: Systematically attacks the system — jailbreaks, extraction, tool misuse — and reports reproducible failures.

**Q: How is this different from normal QA?**

A: QA checks intended behaviour; red-teaming checks adversarial behaviour the designers did not intend.

**Q: What do you do with a successful attack?**

A: Reproduce it, add it to the regression suite, fix the guardrail, and re-test.

## Practice resource

- [Crucible (Dreadnode)](https://crucible.dreadnode.io)
