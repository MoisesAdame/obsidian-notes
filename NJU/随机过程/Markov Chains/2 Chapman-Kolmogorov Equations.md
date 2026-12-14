---
tags:
---
Date: 2026-12-11 : 14:23
***
## Simple Words Explanation
Given the step $k$ with state $i$, what is the probability of after $n$ more steps the state is $j$.

**If a transition function does not satisfy Chapman-Kolmogorov Equations, then then it is not a Markov process**

## Problem Statement
$$
P^n_{ij} = \{ X_{n + k} = j | X_{k} = i \}
$$

## Chapman-Kolmogorov Equations
$$
P_{ij}^{n+m} = \sum_{k=0}^{\infty} P_{ik}^nP_{jk}^m
$$

If $\mathbf{P}$ is our transition matrix, what this equation tells us is that, for example:
$$
P^{(n)} = P^1 P^{(n-1)} = P^1 P^1 P^{(n-2)} = P^n
$$

Which means that the $n$-th transition is the $n$-th power of that matrix.

## Proof
$$
\begin{align}
P_{ij}^{n+m} & = P\{ X_{n+m} = j | X_{0} = i \} \\
& = \sum_{k=0}^{\infty} P\{ X_{n+m} = j, X_{n} = k | X_{0} = i \}
\end{align}
$$

Because $P(A, B | C)=\frac{P(A, B, C)}{P(C)}=\frac{P(A, B, C)}{P(C)} \frac{P(B, C)}{P(B, C)}=P\{ A|B, C \}P\{ B|C \}$, we get
$$
\begin{align}
P_{ij}^{n+m}
& = \sum_{k=0}^{\infty} P\{ X_{n+m} = j, X_{n} = k | X_{0} = i \} \\
& = \sum_{k=0}^{\infty} P\{ X_{n+m} = j| X_{n} = k, X_{0} = i \}P\{ X_{n} = k| X_{0} = i \}
\end{align}
$$

By the **Markov Chain Property**, we only depend on the current state $n$, thus
$$
\begin{align}
P_{ij}^{n+m}
& = \sum_{k=0}^{\infty} P\{ X_{n+m} = j| X_{n} = k, X_{0} = i \}P\{ X_{n} = k| X_{0} = i \} \\
& = \sum_{k=0}^{\infty} P\{ X_{n+m} = j| X_{n} = k \}P\{ X_{n} = k| X_{0} = i \} \\
&= \sum_{k=0}^{\infty} P_{kj}^m P_{ik}^n
\end{align}
$$

