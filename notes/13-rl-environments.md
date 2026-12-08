# RL Environments

*Section: Reinforcement Learning*

## Say it in the interview

An RL environment defines states, actions, rewards and episode endings behind a standard interface — Gymnasium's `reset`/`step` API. Clean environment design decides whether an agent can learn at all.

## Key points

- Standard API: `reset()` returns initial observation; `step(action)` returns obs, reward, done, info.
- Reward shaping guides learning but can be gamed (reward hacking).
- Observation/action spaces must match what the agent can actually sense/do.
- Simulators let agents fail safely and cheaply before real-world deployment.

## Diagram

```mermaid
flowchart LR
    R["env.reset()"] --> O["Observation"]
    O --> A["Agent picks action"]
    A --> S["env.step(action)"]
    S --> N["Next obs, reward, done"]
    N --> O
```

## Likely interview questions

**Q: What does Gymnasium standardise?**

A: The reset/step interface and observation/action spaces, so agents work across environments unchanged.

**Q: What is reward hacking?**

A: The agent exploits the reward definition instead of solving the intended task.

**Q: Why train in simulation first?**

A: Safe, fast, parallel experience; then close the sim-to-real gap with domain randomisation.

## Practice resource

- [Gymnasium (Farama)](https://gymnasium.farama.org)
