---
tags:
---
Date: 2026-12-11 : 14:23
***
## Simple Words Explanation
Given the step $k$ with state $i$, what is the probability of after $n$ more steps the state is $j$.

## Problem Statement
$$
P^n_{ij} = \{ X_{n + k} = j | X_{k} = i \}
$$

## Chapman-Kolmogorov Equations
$$
P_{ij}^{n+m} = \sum_{k=0}^{\infty} P_{ik}^nP_{jk}^m
$$

## Proof
$$
\begin{align}
P_{ij}^{n+m} & = P\{ X_{n+m} = j | X_{0} = i \} \\
& = \sum_{k=0}^{\infty} P\{ X_{n+m} = j, P | X_{0} = i \}
\end{align}
$$




$$
P\{ X_{n} = k| X_{0} = i \}= \frac{P\{ X_{n} = k, X_{0} = i \}}{P\{ X_{0} = i \}}
$$
