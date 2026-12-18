---
tags:
---
Date: 2026-12-18 : 10:24
***
## Definition
A stochastic process $\{ Z_{n}, n\geq 1 \}$ is a martingale process if $\forall n: \mathbb{E}[|Z_{n}|]< \infty$ and
$$
\mathbb{E}[Z_{n+1} | Z_{1}, Z_{2}, Z_{3}, \dots, Z_{n}] = Z_{n}
$$


## Example 4
$$
\begin{align}
\mathbb{E}[Z_{n+1} | Z_{1}, \dots, Z_{n}, Y_{1}, \dots, Y_{n}] 
&= \mathbb{E}[Z_{n+1} |Y_{1}, \dots, Y_{n}]  \\
&= \mathbb{E}[\mathbb{E}[X| Y_{1}, Y_{2}, \dots, Y_{+1}]]  \\
&=Z_{n+1}
\end{align}
$$
## Example 5
