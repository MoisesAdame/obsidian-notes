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

## Condition for Time Revesibility
### Plain Words Explanation
The probability of going from state $i$ to state $j$ either backwards or "normally" is the same

### Mathematical Expression
$$
P^\star_{ij} = P_{ij}
$$

### Effects
We go from
$$
P_{ij}^\star\pi_{i} = P_{ji}\pi_{j}
$$

To
$$
P_{ij}\pi_{i} = P_{ji}\pi_{j}
$$

## Theorem 4.7.2
### Statement
A stationary Markov Chain is time reversible if and only if in state $i$, any path back to $i$ has the same probability as the reverse path for all $i$, that is
$$
P_{is_{1}}P_{s_{1}s_{2}} \cdots P_{s_{n-1}s_{n}}P_{s_{n}i}=P_{is_{n}}P_{s_{n}s_{n-1}} \cdots P_{s_{2}s_{1}}P_{s_{1}i}
$$

for all states $i, s_{1}, s_{2}, \dots, s_{n}$

### Proof of Necesity ($\to$)
Assume that we have a reversible Markov chain, in that case the equality $P_{ij}\pi_{i} = P_{ji}\pi_{j}$ holds. Then
$$
\begin{align}
P_{is_{1}}P_{s_{1}s_{2}} \cdots P_{s_{n-1}s_{n}}P_{s_{n}i}
& = \frac{P_{s_{1}i}\pi_{s_{1}}}{\pi_{i}} \frac{P_{s_{2}s_{1}}\pi_{s_{2}}}{\pi_{s_{1}}} \cdots \frac{P_{s_{n}s_{n-1}}\pi_{s_{n}}}{\pi_{s_{n-1}}}\frac{P_{is_{n}}\pi_{i}}{\pi_{s_{n}}} \\
& = \frac{P_{s_{1}i}}{\pi_{i}} P_{s_{2}s_{1}} \cdots P_{s_{n}s_{n-1}}P_{is_{n}}\pi_{i} \\
& = P_{s_{1}i} P_{s_{2}s_{1}} \cdots P_{s_{n}s_{n-1}}P_{is_{n}} \\
& = P_{is_{n}}P_{s_{n}s_{n-1}}\cdots P_{s_{2}s_{1}}P_{s_{1}i} 
\end{align}
$$

### Proof of Sufficiency ($\leftarrow$)
LEFT IN BLANK FOR TIME REASONS (I HAD TO WRITE HW)

