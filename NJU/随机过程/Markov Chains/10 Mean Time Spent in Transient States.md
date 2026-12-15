---
tags:
---
Date: 2026-12-15 : 15:07
***
## Derivation
Let $T=\{ 1, 2, \dots, t \}$, be the transient states from a markov chain. We can create a transient state transition matrix given by
$$
\mathbf{Q}=
\begin{bmatrix}
P_{1,1} & P_{1,2} & \cdots & P_{1,t} \\
P_{2,1} & P_{2,2} & \cdots & P_{2,t} \\
\vdots & \vdots & \ddots & \vdots \\
P_{t,1} & P_{t,2} & \cdots & P_{t,t} \\
\end{bmatrix}
$$

Now, lets say that $m_{ij}$ denotes the expected time I spent on state $j$ given that I start in state $i$. For this I have to analyze two scenarios:
- The first transtion. Im I at $j$? For this case we will use the function $\delta(i,j)$. If $i=j$ I get $1$ and if $i\neq j$ I get $0$.
- Next transitions. I have to take the expected value, that is $\sum_{k=1}^{t}P_{ik}m_{kj}$. This can be read as, what is the probability of my current state $i$ to another state $k$ times how much time ill spend in $j$ having started at state $k$.

We get
$$
m_{ij} = \delta(i, j) + \sum_{k=1}^{t}P_{ik}m_{kj}
$$

Therefore, using $m_{ij}$ we can build a matrix such that
$$
\mathbf{M}=
\begin{bmatrix}
m_{1,1} & m_{1,2} & \cdots & m_{1,t} \\
m_{2,1} & m_{2,2} & \cdots & m_{2,t} \\
\vdots & \vdots & \ddots & \vdots \\
m_{t,1} & m_{t,2} & \cdots & m_{t,t} \\
\end{bmatrix}
$$

We can express this in matrix equations.
- Because $\delta(i, j)$ is 1 when $i=j$ and $0$ otherwise, this part can be represented as an identity 

Therefore
$$
\mathbf{M}=\mathbf{I} + \mathbf{QM}
$$

So this can be expressed as
$$
\mathbf{M} - \mathbf{QM} =\mathbf{M}(\mathbf{I} - \mathbf{Q})= \mathbf{I}
$$

Concluding that
$$
\mathbf{M}= (\mathbf{I} - \mathbf{Q})^{-1}
$$

## Relationship between $m$ and $f$.
Lets revisit two ideas:
- $m_{ij}$ is the expected number of visits to $j$ starting from $i$.
- $f_{ij}$ is the probability of ever reaching $j$ starting from $i$

By definition
$$
\begin{align}
m_{ij}&=\mathbb{E}[\text{visits to $j$}|\text{starting from $i$}] \\
\end{align}
$$

Two calculate this we have two options:
1. Probability of entering $j$: $f_{ij}$. Visits to $j$ is $m_{jj}$
2. Probability of never entering $j$: $1-f_{ij}$. Visits to $j$ is $0$

Therefore
$$
\begin{align}
m_{ij}
&=\mathbb{E}[\text{visits to $j$}|\text{starting from $i$}] \\ \\
& = f_{ij}m_{jj} + (1-f_{ij})\cdot 0 \\
& = f_{ij}m_{jj} 
\end{align}
$$

Concluding that
$$
f_{ij}= \frac{m_{ij}}{m_{jj}}
$$

