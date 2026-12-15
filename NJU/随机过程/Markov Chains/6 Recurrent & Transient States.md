---
tags:
---
Date: 2026-12-15 : 09:27
***
## The $f_{ij}^n$ notation
The propability of starting in $i$, the transition to $j$ after $n$ hops is $f_{ij}^n$.

Formally
$$
f_{ij}^n = \{ X_{n}=j,X_{n-1}\neq j, \dots, X_{1}\neq j | X_{0}=i \}
$$

The probability of **ever getting from state $i$ to state $j$** is
$$
f_{ij} = \sum_{n=1}^{\infty} f_{ij}^n
$$

(*note*: starts in $n=1$ beacuse going from $i$ to $j$ in 0 hops is impossible, you stay in $i$)

## Recurrent State
The state $i$ is **recurrent** if $f_{ii}=1$.

## Transient State
The state $i$ is **transient** if $f_{ii}\neq1$.

## Proof: The state $j$ is recurrent iff $\sum_{n=1}^{\infty}P_{jj}^n$.




