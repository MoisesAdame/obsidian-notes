---
tags:
---
Date: 2026-12-15 : 14:04
***
## A Recurrent Class is Closed
Lets say $R$ is a recurrent class of a markov chain and we have two states $i \in R$ and $j \not\in R$.

Because $j \not\in R$ we can only choose one: $P_{ij}^n >0$ or $P_{ji}^n >0$ for any $n$.

Lets say $P_{ij}^n >0$

Assume that I went from $i$ to $j$ beacuse there exists a probability $P_{ij}^n >0$ of going. But, because my class is recurrent i know that $f_{ii}=1$, that is, the probability of returning to $i$ is $1$. Having a contradiction, implying that our assumption $P_{ij}^n >0$ is false, therefore
$$
P_{ij}^n = 0, \quad n \geq 0
$$
