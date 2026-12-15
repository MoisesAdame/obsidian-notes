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
\pi_{j}=\lim_{ n \to \infty } P_{jj}^{nd}=\frac{d}{\mu_{jj}}
$$

- If $\pi_{j}>0$ it is **positive recurrent**.
- If $\pi_{j}=0$ it is **null recurrent**.

## Proposition
### Statement
If $i$ is **positive (null) recurrent** and $i\leftrightarrow j$, then $j$ is positive (null) recurrent.

### Proof
Let $i$ be positive recurrent, then $\pi_{i}>0$.

If $i\leftrightarrow j$, then there exists some integers $m$ and $n$ such that $P_{ij}^m>0$ and $P_{ji}^n>0$

Then we know that 