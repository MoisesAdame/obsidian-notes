---
tags:
---
Date: 2026-12-16 : 11:04
***
## Definition
Consider a Markov Chain that has transition probabilities $P_{ij}$ and stationary probabilities $\pi_{i}$ ([[8 Stationary Distribution]]). Aditionally, suppose that we know a sequence of steps that go back in time, that is $X_{n}, X_{n-1}, \dots$, this sequeence of states is itself a markov chain where the transition probabilities are $P^\star_{ij}$, that is

We can write $P_{ij}^\star$ as
$$
\begin{align}
P_{ij}^\star & = P\{ X_{m} = j | X_{m+1} = i \} \\
& = \frac{P\{ X_{m} = j,  X_{m+1} = i \}}{P\{ X_{m} = i \}} \cdot \frac{P\{ X_{m} = j \}}{P\{ X_{m} = j \}} \\
& = \frac{P\{ X_{m+1} = i | X_{m} = j \}P\{ X_{m} = j \}}{P\{ X_{m} = i \}} \\
& = \frac{P_{ji}\pi_{j}}{\pi_{i}}
\end{align}
$$



