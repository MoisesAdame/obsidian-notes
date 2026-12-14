---
tags:
---
Date: 2026-12-11 : 14:16
***
## Idea
We have the following stochastic process
$$
\{ X_{n}, n = 0, 1, 2, \dots \}
$$

Where the random variables are not independent, they depend on the previous random variables, thus:
$$
P_{ij} = P\{ X_{n+1} = j | X_{n} = i, X_{n-1}=i_{n-1}, \dots, X_{0}=i_{0} \}
$$

To be a Markov Chain, you only depend on the present state, then:
$$
P_{ij} = P\{ X_{n+1} = j | X_{n} = i\}
$$

## Example (Matrix)
Lets say we make a weather forecast whose assumption is that today's weather depends only on yesterday's weather. Aditionally, there are only two possible weathers **rainy** ($state: 0$) and **not rainy**  ($state: 1$) .

Now lets say that:
- If it rained today, the probability of rain tommorow is $\alpha$: $P\{ X_{n+1} = 0 | X_{n} = 0 \} = \alpha$.
- If it didn't rained today, the probability of rain tommorow is $\beta$: $P\{ X_{n+1} = 0 | X_{n} = 1 \} = \beta$.

Now, he have to calculate the states $P_{01}$ and $P_{11}$.
- Because $\sum_{j=0}^{\infty}P_{ij}=1$, and we only have two states, then $P_{01}=1-\alpha$.
- The same goes for $P_{11}=\beta$

We can then construct a matrix for the transition probabilities of our Markov Chain, that is
$$
\mathbf{P}=
\begin{bmatrix}
\alpha & 1-\alpha \\
\beta & 1-\beta
\end{bmatrix}
$$


