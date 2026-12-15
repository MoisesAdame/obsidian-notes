---
tags:
---
Date: 2026-12-15 : 10:43
***
## Notation
Let $\mu_{jj}$ denote the expected number of transitions needed to return to state $j$.
$$
\mu_{jj} = 
\begin{cases}
\infty & \text{if $j$ is transient} \\
\sum_{n=1}^{\infty} nf_{jj}^n & \text{if $j$ is recurrent}
\end{cases}
$$

## Definition 1
- If $\mu_{jj}<\infty$ it is **positive recurrent**.
- If $\mu_{jj}=\infty$ it is **null recurrent**.

## Definition 2
Let
$$
\pi_{j}
$$