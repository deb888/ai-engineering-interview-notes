# ML Intuition

*Section: Foundations*

## Say it in the interview

Good ML intuition means reasoning about data, bias-variance, and failure modes before tuning models. I check: is the data representative, is there leakage, and does the metric match the business goal?

## Key points

- Bias-variance: underfit = high bias, overfit = high variance; validation curves show which.
- Data leakage inflates offline scores and collapses in production.
- Class imbalance needs the right metric (precision/recall/F1), not plain accuracy.
- Simple baselines first — beat them before adding complexity.

## Diagram

```mermaid
flowchart TD
    A["Problem + metric"] --> B["Check data quality and leakage"]
    B --> C["Simple baseline"]
    C --> D{"Validation improving?"}
    D -- "No: underfit" --> E["More capacity / features"]
    D -- "No: overfit" --> F["Regularise / more data"]
    D -- Yes --> G["Ship with monitoring"]
```

## Likely interview questions

**Q: Your model is 99% accurate but useless. Why?**

A: Likely class imbalance — predicting the majority class. Use precision, recall and F1 instead.

**Q: How do you detect data leakage?**

A: Suspiciously high validation scores; audit features for anything unavailable at prediction time.

**Q: Bias vs variance in one line?**

A: Bias is error from wrong assumptions, variance is error from sensitivity to the training sample.

## Practice resource

- [ML Intuition (Steam)](https://store.steampowered.com/app/619150)
