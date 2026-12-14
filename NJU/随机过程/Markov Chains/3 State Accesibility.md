---
tags:
---
Date: 2026-12-14 : 21:19
***
## Definition
State $j$ is **accesible** from state $i$ if we can get to it in $n\geq0$ hops, that is $P_{ij}^n$

## Communication
Two states $i$ and $j$ that are accesible two each other are said to **communicate**.

## Example
Cosnider the markov chain, whose transition matrix is
$$
\mathbf{P} = \begin{bmatrix}
\frac{1}{2} & \frac{1}{2} & 0 & 0 \\
\frac{1}{2} & \frac{1}{2} & 0 & 0 \\
\frac{1}{4} & \frac{1}{4} & \frac{1}{4} & \frac{1}{4} \\
0 & 0 & 0 & 1
\end{bmatrix}
$$
```mermaid
flowchart LR
    S1((0))
    S2((1))
    S3((2))
    S4((3))

    S1 -->|1/2| S1
    S1 -->|1/2| S2
    S2 -->|1/2| S1
    S2 -->|1/2| S2
    S3 -->|1/4| S1
    S3 -->|1/4| S2
    S3 -->|1/4| S3
    S3 -->|1/4| S4
    S4 -->|1| S4
```

As we can see, states  $0$ and $1$ are mutually accesible, they communicate, but states $2$ and $3$ are not always accesible.

Because states $0$ and $1$ communicate, they form a class. So we say we have the following classes:
$$
\{ 0, 1 \}, \quad \{ 2 \}, \quad \{ 3 \}
$$

For example, there is no class $\{ 2, 3 \}$ because even though state 3 is accesible from state 2, state 2 is not accesible from state 3.