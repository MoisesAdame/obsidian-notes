---
tags:
---
Date: 2026-12-15 : 13:28
***
## Plain Words Explanation
A stationary probability ($\pi_{i}$ or $P_{i}$) is the long-run (when we run infinitely steps our markov chain) time stent at state $i$.

## Definition
A probability distribution $\{ \pi_{j} \geq 0\}$ is said to be **stationary** for the Markov Chain if
$$
\forall j: P_{j}=\sum_{i=0}^{\infty} P_{i} P_{ij}
$$

## Derivation
$$
P_{j} = P\{ X_{0} = j \}
$$

By **Law of Total Probability**: $P(A)=\sum_{i=0}^{\infty}P(A|B_{i})P(B_{i})$, we have:
$$
P_{j} = P\{ X_{0} = j \} = \sum_{i=0}^{\infty} P\{ X_{0} = j | X_{1} = i\}P\{ X_{1}=i \}
$$

Applying induction, we get:
$$
P_{j} =  \sum_{i=0}^{\infty} P_{i}P_{ij}
$$