---
tags:
---
Date: 2026-12-23 : 18:02
***
## Definition of IW and IX Loss Estimator
**IW Loss Estimator**
$$
\widehat{\mathcal{l}}_{t, a} = 
\frac{\mathcal{l}_{t, a_{t}}}{p_{t, a}} \mathbb{1}\{ a = a_{t} \}
$$

**Implicit Exploration (IX) Loss Estimator**
$$
\widehat{\mathcal{l}}_{t, a} = 
\frac{\mathcal{l}_{t, a_{t}}}{p_{t, a} + \textcolor{red}{\gamma}} \mathbb{1}\{ a = a_{t} \}
$$

## Properties Comparison
### Unbiasedness / Bias
**IW:** Unbiased $E[\widehat{\mathcal{l}}_{t, a}] = \mathcal{l}_{t, a_{t}}$
**IX:** Biased $E[\widehat{\mathcal{l}}_{t, a}] < \mathcal{l}_{t, a_{t}}$

### Magnitude
**IW:** when $p_{t, a}$ is very small,  $\widehat{\mathcal{l}}_{t, a}$ can be **huge**.
**IX:** $\widehat{\mathcal{l}}_{t, a} \leq \frac{1}{\gamma}$

### Inner Product Identity
**IW:** $\mathcal{l}_{t, a_{t}} = \langle \mathbf{p}_{t}, \widehat{\mathcal{l}_{t}} \rangle$
**IX:** $\mathcal{l}_{t, a_{t}} = \sum_{a=1}^K p_{t, a} \widehat{\mathcal{l}}_{t, a} +\gamma \sum_{a=1}^K \widehat{\mathcal{l}}_{t, a}$
