---
tags:
---
Date: 2026-12-23 : 16:50
***
## Oblivious (like a final exam)
Why like a final exam? Because the loss vectors $\{ \mathcal{l}_{t} \}_{t=1}^T$ are chosen before the game starts

**Formulation:**
At each round $t = 1, 2, \dots$
1. The player first picks an arm $a_{t} \in [K]$ from $K$ candidate arms.
2. And simultaneously the environment pick a loss vector $\mathcal{l}_{t} \in [0, 1]^K$.
3. The player suffers and only observes loss $\mathcal{l}_{t, a_{t}} \in [0, 1]$, then updates the model.

**Goal:** Minimize the expected Regret
$$
E[Reg_{T}] = E\left[\sum_{t=1}^{T} \mathcal{l}_{t, a_{t}}\right] - \min_{a} \left\{ \sum_{t=1}^{T} \mathcal{l}_{t, a} \right\}
$$
