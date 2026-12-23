---
tags:
---
Date: 2026-12-23 : 17:34
***
## Exponential-weight for Exploration and Exploitation (Exp3) Algorithm
At each round $t = 1, 2, \dots$
1. Compute $\mathbf{p}_{t} \in \Delta_{K}$ such that $p_{t, i} \propto \exp(-\eta L_{t-1, a})$ for $a \in [K]$
2. Chooses $a_t \sim p_t$ suffers and observe loss $\mathcal{l}_{t, a_{t}}$ and construct loss estimator $\widehat{\mathbf{\mathcal{l}}}_{t} \in R^k$
3. Update $\widehat{\mathbf{L}}_{t} = \widehat{\mathbf{L}}_{t-1} + \widehat{\mathbf{\mathcal{l}}}_{t}$

## Regret of Exp3
Suppose that $\forall t \in [T]$ and $a \in [K]$, $0 < \mathcal{l}_{t, a}<1$, then Exp3 with learning rate $\eta = \sqrt{ (\ln K) /( TK) }$ guarantees:
$$
E[Reg_{T}] = E\left[\sum_{t=1}^{T} \mathcal{l}_{t, a_{t}}\right] - \min_{a} \left\{ \sum_{t=1}^{T} \mathcal{l}_{t, a} \right\}
\leq \textcolor{red}{\mathcal{O}(\sqrt{ TL \log K })}
$$

