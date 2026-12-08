# Deep Reinforcement Learning

*Section: Reinforcement Learning*

## Say it in the interview

Deep RL trains an agent by trial and error: it acts in an environment, receives rewards, and learns a policy that maximises long-term return. Deep networks approximate the policy or value function.

## Key points

- Core loop: state -> action -> reward -> next state.
- Value-based (DQN) vs policy-based (PPO); actor-critic combines both.
- Exploration vs exploitation is the central trade-off.
- RLHF uses RL (PPO/DPO-style) to align LLMs with human preferences.

## Diagram

```mermaid
flowchart LR
    A["Agent (policy)"] -- action --> E["Environment"]
    E -- "state + reward" --> A
    A --> U["Update policy to maximise return"]
    U --> A
```

## Likely interview questions

**Q: Exploration vs exploitation?**

A: Trying new actions to learn versus using the best known action; epsilon-greedy and entropy bonuses balance them.

**Q: DQN vs PPO in one line?**

A: DQN learns action values off-policy; PPO directly optimises the policy on-policy with clipped updates.

**Q: Where does RL show up in LLMs?**

A: RLHF/RLAIF fine-tuning aligns model outputs with preference rewards.

## Practice resource

- [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course)
