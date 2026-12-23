---
tags:
---
Date: 2026-12-23 : 17:01
***
## Formulation of the Hedge for Prediction with Expert Advice (Algorithm)
**Formulation:**
Given $K$ experts and a $\mathbf{L}$ cumulative loss vector, we have

At each round $t = 1,2, \dots$
1. Compute $\mathbf{p}_{t} \in \Delta_{K}$ (the probabilities for each expert) such that $p_{t, i} \propto \exp(-\eta L_{t-1, i})$ for $i \in [K]$
2. The player submits $\mathbf{p}_{t}$, suffers loss $\langle \mathbf{p}_{t}, \mathcal{l}_{t} \rangle$, and observes loss $\mathcal{l}_{t} \in R^K$
3. Update $\mathbf{L}_{t} = \mathbf{L}_{t-1} + \mathcal{l}_{t}$

**Regret:**
$$
REG_{T}^{PEA} = \sum_{t=1}^{T} \langle \mathbf{p}_{t}, \mathcal{l}_{t} \rangle - \sum_{t=1}^{T} \mathcal{l}_{t}
$$

## Reducing Hedge to Multi Armed Bandits
**Construct Importance-Weighted Loss Estimator**
$$
\widehat{\mathcal{l}}_{t, a} = 
\frac{\mathcal{l}_{t, a_{t}}}{p_{t, a}} \mathbb{1}\{ a = a_{t} \}
$$

**Important Properties**
1. Property 1: $\mathcal{l}_{t, a_{t}} = \langle \mathbf{p}_{t}, \widehat{\mathcal{l}_{t}} \rangle$
2. Property 2 (Ubiasedness): $E[\widehat{\mathcal{l}}_{t, a}] = \mathcal{l}_{t, a_{t}}$

**New Regret**
$$
REG_{T}^{MAB} \approx REG_{T}^{PEA} \sum_{t=1}^{T} \langle \mathbf{p}_{t}, \widehat{\mathcal{l}_{t}} \rangle - \sum_{t=1}^{T} \widehat{\mathcal{l}_{t, i}}
$$
