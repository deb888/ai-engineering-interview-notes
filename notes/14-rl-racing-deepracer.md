# RL Racing (DeepRacer)

*Section: Reinforcement Learning*

## Say it in the interview

AWS DeepRacer is RL applied to a small autonomous car: the agent learns steering and speed from camera input and a reward function based on staying on track and going fast. It is a concrete example of reward design.

## Key points

- Reward function is the product: reward progress, penalise off-track and zig-zagging.
- Action space choices (discrete speeds/angles) change learning difficulty.
- Training happens in simulation, then the model deploys to the physical car.
- Small reward changes produce visibly different driving behaviour.

## Diagram

```mermaid
flowchart LR
    C["Camera image"] --> P["Policy network"]
    P --> A["Steering + speed"]
    A --> T["Track / simulator"]
    T --> RW["Reward: progress, on-track"]
    RW --> P
```

## Likely interview questions

**Q: How would you design the DeepRacer reward?**

A: Reward forward progress and centre-line distance, penalise off-track; keep it smooth so gradients are informative.

**Q: Sim-to-real gap here?**

A: Lighting, track surface and camera differences; domain randomisation and real-track fine-tuning help.

**Q: Discrete vs continuous actions?**

A: Discrete is easier to learn; continuous gives smoother control but harder exploration.

## Practice resource

- [DeepRacer on AWS (self-hosted; no link in the post)](https://lnkd.in/p/g8DGggvb)
