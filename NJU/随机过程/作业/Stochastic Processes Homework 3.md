**学生：** Moisés Adame Aguilar
**学号：** 522026375001

---
## Problem 1
### Statement
If $i$ is null recurrent and $i\leftrightarrow j$, prove that $j$ is null recurrent.

### Proof
Because $i\leftrightarrow j$ we know that their periods are the same, thus:
$$
d(i)=d(j)=d\geq1
$$

Also, because $i\leftrightarrow j$ we know that
$$
\exists m,n \geq 0, \quad P_{ij}^m>0, \quad P_{ji}^n>0
$$

Then, we can say that:
$$
P_{ii}^{m+n+kd}\geq  P_{ij}^m  P_{jj}^{kd} P_{ji}^n>0
$$

Therefore
$$
\begin{align}
\lim_{ k \to \infty } P_{ii}^{m+n+kd}
& \geq  \lim_{ k \to \infty }P_{ij}^m  P_{jj}^{kd} P_{ji}^n \\
& = P_{ij}^m P_{ji}^n \lim_{ k \to \infty }  P_{jj}^{kd} 
\end{align}
$$

Since
$$
P_{ii}^{m+n}\geq  P_{ij}^m  P_{ji}^n>0 \implies \text{$d$ divides $m+n$}
$$

Then letting $a = \frac{m+n}{d}$, we have
$$
\begin{align}
\lim_{ k \to \infty } P_{ii}^{d(a+k)}
& \geq P_{ij}^m P_{ji}^n \lim_{ k \to \infty }  P_{jj}^{kd} 
\end{align}
$$

Which is the same as
$$
\begin{align}
\pi_{i}
& \geq P_{ij}^m P_{ji}^n \lim_{ k \to \infty }  P_{jj}^{kd} 
\end{align}
$$

Since $i$ is null recurrent, that means that $\pi_{i}=0$, thus
$$
\begin{align}
0
& \geq P_{ij}^m P_{ji}^n \lim_{ k \to \infty }  P_{jj}^{kd} 
\end{align}
$$

Since $\pi_j = \lim_{ k \to \infty }  P_{jj}^{kd}$ , the only way for the inequality to hold is that
$$
\pi_j = 0
$$

Concluding that the state $j$ must be **null recurrent**.

---
## Problem 2
### Statement
Consider the gambler's ruin problem with $p=0.4$ and $N=6$. Starting in state $3$, determine
- The expected amount of time spent in state $3$ ($m_{3,3}$)
- The expected number of visits to state $2$ ($m_{3,2}$)
- The probability of ever visiting state $4$ ($f_{3, 4}$)

### Proof
Given that this is a Gabler Ruin Problem setting we let $X_{n}$ denote the player's fortune at time $n$, then we have a process $\{ X_{n}, n=0,1,2,\dots \}$ that is a Markov Chain where the transition probabilities are the following:
$$
P_{00} = P_{NN} = 1
$$
$$
P_{i, i+1}=0.4 = 1-P_{i, i-1}, \quad i=1, 2, 3,\dots, N-1
$$

This Markov Chain therefore has 3 classes
$$
\underbrace{\{ 0 \}}_{\text{recurrent}}, \quad
\underbrace{\{ 1, 2, \dots, N-1 \}}_{\text{transitent}}, \quad
\underbrace{\{ N \}}_{\text{recurrent}}
$$

Therefore, we can construct a transient state transition matrix given by
$$
\mathbf{Q}
=
\begin{bmatrix}
0 & 0.4 & 0 & 0 & 0 \\
0.6 & 0 & 0.4 & 0 & 0  \\
0 & 0.6 & 0 & 0.4 & 0  \\
0 & 0 & 0.6 & 0 & 0.4  \\
0 & 0 & 0 & 0.6 & 0  \\
\end{bmatrix}
$$

The we have to obtain $\mathbf{I - Q}$ which results in
$$
\begin{align}
\mathbf{I - Q}
& = 
\begin{bmatrix}
1 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 1 \\
\end{bmatrix}
- 
\begin{bmatrix}
0 & 0.4 & 0 & 0 & 0 \\
0.6 & 0 & 0.4 & 0 & 0  \\
0 & 0.6 & 0 & 0.4 & 0  \\
0 & 0 & 0.6 & 0 & 0.4  \\
0 & 0 & 0 & 0.6 & 0  \\
\end{bmatrix}\\
&= 
\begin{bmatrix}
1 & -0.4 & 0 & 0 & 0 \\
-0.6 & 1 & -0.4 & 0 & 0  \\
0 & -0.6 & 1 & -0.4 & 0  \\
0 & 0 & -0.6 & 1 & -0.4  \\
0 & 0 & 0 & -0.6 & 1  \\
\end{bmatrix}\\
\end{align}
$$

Using the gauss jordan method we can obtain $(\mathbf{I - Q})^{-1}$, which is
$$
(\mathbf{I - Q})^{-1}
=
\begin{bmatrix}
\frac{211}{133} & \frac{130}{133} & \frac{4}{7} & \frac{40}{133} & \frac{16}{133} \\[6pt]
\frac{195}{133} & \frac{325}{133} & \frac{10}{7} & \frac{100}{133} & \frac{40}{133} \\[6pt]
\frac{9}{7} & \frac{15}{7} & \frac{19}{7} & \frac{10}{7} & \frac{4}{7} \\[6pt]
\frac{135}{133} & \frac{225}{133} & \frac{15}{7} & \frac{325}{133} & \frac{130}{133} \\[6pt]
\frac{81}{133} & \frac{135}{133} & \frac{9}{7} & \frac{195}{133} & \frac{211}{133}
\end{bmatrix}
$$

Which basically is
$$
\mathbf{M} = (\mathbf{I - Q})^{-1}
$$

Therefore
1. The expected amount of time spent in state $3$ ($m_{3,3}$) is $\frac{19}{7}\approx 2.71429$ units of time.
2. The expected number of visits to state $2$ ($m_{3,2}$) is $\frac{15}{7}\approx2.14286$ visits
3. The probability of ever visiting state $4$ ($f_{3, 4}$). Lets recall that there exists a relationship where $f_{ij} = \frac{m_{ij}}{m_{jj}}$, thus $f_{3,4} = \frac{m_{3,4}}{m_{4,4}}=\frac{10 \cdot 133}{7 \cdot 325}=\frac{38}{65}\approx0.584615$

$$
\boxed{m_{3,3} = \frac{19}{7}\approx 2.71429, \quad m_{3,2}=\frac{15}{7}\approx2.14286, \quad f_{3,4} =\frac{38}{65}\approx0.584615}
$$

---
## Problem 3
### Statement
Consider a branching process. Suppose that $P_{0} > 0$ and $P_{0} +P_{1} < 1$. Prove: $\pi_{0} = 1$ if and only if $\mu \leq 1$, where $\mu = \sum_{j=0}^{\infty} jP_{j}$ is the mean number of offspring produced by each individual.

### Proof
#### Part 0: Laying Ground for the Probability Generating Function
Since we know that $\pi_{0}$ is the probability of the population going extint, we can apply the **Law of Total Probability** to construct a new expression for $\pi_{0}$, that is
$$
\pi_{0} = \sum_{j=0}^{\infty} P\{ \text{population dies out} | X_{1} = j \}P_{j} 
$$

Where $P_{j}$, $j\geq0$ is the probability for each individual of producing $j$ new offspring.

Now, the expression above, can be rewritten considering that the population will die out if and only if, each of the $j$ families that was originally started by the members of the first generation dies out. Since we assume that each famility has and independent behavior and given the fact that the probability of any particulare family dying out is $\pi_{0}$, then, we can state that:
$$
\pi_{0} = \sum_{j=0}^{\infty} \pi_{0}^jP_{j} 
$$

As it is clearly visible, this can be generalized into a probability generating function.

#### Part 1: Probability Generating Function & Function Convexity
We can build our **probability generating function**, where
$$
f(s) = \sum_{j=0}^{\infty} s^j P_{j},  \quad f(\pi_{0})=\pi_{0}, \quad s \in [0, 1]
$$

As we can see, if we obtain the first derivative and then, evaluate it on $s=1$, we get the mean number of ofspring per individual $\mu$, that is
$$
f'(s) = \sum_{j=0}^{\infty} j s^{j-1}P_{j}, \quad f'(1) = \sum_{j=0}^{\infty} j P_{j} = \mu
$$

Now, in order to properly analyze the convexity of this probability generating function, we obtain its second derivative
$$
f''(s) = \sum_{j=0}^{\infty} j (j-1)s^{j-2}P_{j}
$$

If we expand the sum, this function would look as follows
$$
f''(s) =  0 (-1)s^{-2}P_{0} + 1 (0)s^{-1}P_{1} + 2 (1)s^{0}P_{2} + 3 (2)s^{1}P_{3} + \cdots
$$

Which can be seen as
$$
f''(s) = 2 (1)s^{0}P_{2} + 3 (2)s^{1}P_{3} + 4 (3)s^{2}P_{4}+ 5 (4)s^{3}P_{5}+\cdots
$$

Since all of the coeficients are positive, then, we can say that 
$$
s \in (0, 1) \quad f''(s) > 0
$$

Therefore the function $f$ is **strictly convex** in the interval $(0, 1)$.

#### Part 2: Function Behavior
Given that we know that $f$ is strictly convex in the interval $(0, 1)$, then we can say that ist first derivative $f'$ is always incleasing, which means that for $s \in (0, 1)$ we have the following inequality
$$
f'(s) \leq f'(1) = \mu
$$

Then we have to options: 
1. $\mu \leq 1$
2. $\mu>1$

**Option 1: $\mu \leq 1$**
This option can only happen when $f(s) >s$ for all $s \in (0, 1)$

**Option 2: $\mu > 1$**
This option can only happen when $f(s) =s$ for some $s \in (0, 1)$

#### Part 3: Conclusion
Since the moment we obtained the probability generating function we knew that $f(\pi_{0})=\pi_{0}$, thus we can state that
$$
\pi_{0} = 1 \iff f'(1) = \mu \leq 1
$$
---
## Problem 4
### Statement
Consider an irreducible Markov Chain with transition probabilities $P_{ij}$. If one can find nonnegative numbers $\pi_{i}, i\geq0$, summing to unity, and a transition probability matrix $P^\star = [P^\star_{ij}]$  such that
$$
\pi_{i} P_{ij} = \pi_{j} P_{ji}^\star
$$

prove that $\pi_{i}, i\geq 0$, are also stationary probabilities of the reverse chain.

### Proof
Given the stationarity condition
$$
\pi_{i} P_{ij} = \pi_{j} P_{ji}^\star
$$

We can perform the summation over $j$ such that
$$
\sum_{j=0}^{\infty} \pi_{j} P_{ji}^\star = \sum_{j=0}^{\infty}\pi_{i} P_{ij}
$$

On the right hand side, we can pull out the $\pi_{i}$ since it acts as a constant
$$
\sum_{j=0}^{\infty} \pi_{j} P_{ji}^\star = \pi_{i} \sum_{j=0}^{\infty}P_{ij}
$$

Since $i$ stays fixed and the summation runs over all $j$, and due to the fact that $\mathbf{P}$ is a transition matrix, all the rows must add up to one, therefore
$$
\sum_{j=0}^{\infty} \pi_{j} P_{ji}^\star = \pi_{i} \cdot 1 = \pi_{i}
$$

Resulting exactly in the estationarity equation for the reversed chain $P^\star$.

---
## Problem 5
### Statement
For a Markov Chain $\{ X_{n}, n \geq 0 \}$, show that
$$
P(X_{k}=i_{k}|X_{j}=i_{j} \text{ for all $j\neq k$})
= P(X_{k}=i_{k}|X_{k-1}=i_{k-1}, X_{k+1}=i_{k+1})
$$

### Proof
We know that the set $\{ X_{j}=i_{j} \text{ for all } j\neq k\}$ can be rewritten as
$$
\{ X_{j}=i_{j} \text{ for all } j\neq k\} = \{ X_{j}=i_{j} \text{ for all } j< k\} \cup \{ X_{j}=i_{j} \text{ for all } j > k\}
$$

Therefore, let
$$
m_{k} = \{ X_{j}=i_{j} \text{ for all } j< k\}, \quad M_{k} = \{ X_{j}=i_{j} \text{ for all } j > k\}
$$

Additionally, will rewrite $X_{k}=i_{k} = K$, therefore, we get that
$$
P(X_{k}=i_{k}|X_{j}=i_{j} \text{ for all } j\neq k) = P(K | m_{k}, M_{k})
$$

By the definition of conditional probability
$$
P(K | m_{k}, M_{k}) = \frac{P(K, m_{k}, M_{k})}{P(m_{k}, M_{k})}
$$

Now, by the markov property, we know that
$$
P(M_{k} | K, m_{k}) = P(M_{k} | K) = P(M_{k} | K, K-1)
$$

Which implies that
$$
P(M_{k}, K, m_{k}) = P(M_{k} | K)P(K, m_{k}) 
$$

Since $P(K|K-1)=P(K|m_{k})$, then we can say
$$
P(K|K-1)=P(K|m_{k})=\frac{P(K, m_{k})}{P(m_{k})} \frac{P(m_{k}, K-1)}{P(m_{k}, K-1)}=P(K-1|m_{k})\frac{P(K, m_{k})}{P(m_{k}, K-1)}
$$

Thus
$$
P(K, m_{k}) = P(K|K-1)P(m_{k}, K-1)
$$

Which plgging in in $P(M_{k}, K, m_{k}) = P(M_{k} | K)P(K, m_{k})$, results in
$$
P(M_{k}, K, m_{k}) = P(M_{k} | K)P(K|K-1)P(m_{k}, K-1)
$$

Therefore, we get
$$
P(K | m_{k}, M_{k}) = \frac{P(K, m_{k}, M_{k})}{P(m_{k}, M_{k})}=\frac{P(M_{k} | K)P(K|K-1)P(m_{k}, K-1)}{P(m_{k}, M_{k})}
$$






Now expand the denominator $P(m_k, M_k)$ by conditioning on $X_k$:
$$
P(m_k, M_k) = \sum_x P(m_k, M_k, X_k = x)
$$

Applying the exact same factorization to each term
$$
P(m_k, M_k, X_k = x) = P(M_k \mid X_k = x)P(X_k = x \mid K-1)P(m_k, K-1)
$$

Therefore
$$
P(m_k, M_k) = P(m_k, K-1) \sum_x P(M_k \mid X_k = x)\,P(X_k = x \mid K-1)
$$

Substituting numerator and denominator into the conditional probability, the common factor $P(m_k, X_{k-1}=i_{k-1})$ cancels:
$$
P(K \mid m_k, M_k) = \frac{P(M_k \mid K)\,P(K \mid K-1)}{\sum_x P(M_k \mid X_k = x)\,P(X_k = x \mid K-1)}
$$

Finally, by the Markov property, the future event $M_k = \{X_j = i_j \text{ for all } j > k\}$ depends on $X_k$ only through $X_{k+1}=i_{k+1}$:
$$
P(M_k \mid X_k = x) = P(X_{k+1}=i_{k+1} \mid X_k = x)\,P(M_k' \mid X_{k+1}=i_{k+1}),
$$

where $M_k' = \{X_j = i_j \text{ for all } j > k+1\}$. The factor $P(M_k' \mid X_{k+1}=i_{k+1})$ is independent of $x$, so it cancels from numerator and denominator. Writing $P_{ab} = P(X_{n+1}=b \mid X_n=a)$ and $K = \{X_k = i_k\}$, we obtain
$$
P(X_k = i_k \mid m_k, M_k) = \frac{P_{i_{k-1}i_k}\,P_{i_k i_{k+1}}}{\sum_x P_{i_{k-1}x}\,P_{x i_{k+1}}},
$$

which is precisely the conditional probability given only the two neighbors:
$$
P(X_k = i_k \mid X_{k-1}=i_{k-1}, X_{k+1}=i_{k+1}) = \frac{P(X_k = i_k, X_{k+1}=i_{k+1} \mid X_{k-1}=i_{k-1})}{P(X_{k+1}=i_{k+1} \mid X_{k-1}=i_{k-1})} = \frac{P_{i_{k-1}i_k}P_{i_k i_{k+1}}}{\sum_x P_{i_{k-1}x}P_{x i_{k+1}}}.
$$

Thus
$$
P(X_k = i_k \mid X_j = i_j \text{ for all } j \neq k) = P(X_k = i_k \mid X_{k-1}=i_{k-1}, X_{k+1}=i_{k+1}),
$$






We know that the set $\{X_j = i_j \text{ for all } j \neq k\}$ can be rewritten as
$$
\{X_j = i_j \text{ for all } j \neq k\} = \{X_j = i_j \text{ for all } j < k\} \cap \{X_j = i_j \text{ for all } j > k\}
$$

Therefore, let
$$
m_k = \{X_j = i_j \text{ for all } j < k\}, \quad M_k = \{X_j = i_j \text{ for all } j > k\}
$$

Additionally, we rewrite $\{X_k = i_k\} = K$, therefore, we get that
$$
P(X_k = i_k \mid X_j = i_j \text{ for all } j \neq k) = P(K \mid m_k, M_k)
$$

By the definition of conditional probability,
$$
P(K \mid m_k, M_k) = \frac{P(K, m_k, M_k)}{P(m_k, M_k)}
$$

Now, by the Markov property, we know that
$$
P(M_k \mid K, m_k) = P(M_k \mid K) = P(M_k \mid K, K-1)
$$

Which implies that
$$
P(M_k, K, m_k) = P(M_k \mid K)\,P(K, m_k)
$$

Since $P(K \mid K-1) = P(K \mid m_k)$, we can factor $P(K, m_k)$ as
$$
P(K, m_k) = P(K \mid K-1)\,P(m_k, K-1)
$$

Thus
$$
P(M_k, K, m_k) = P(M_k \mid K)\,P(K \mid K-1)\,P(m_k, K-1)
$$

Therefore, we get
$$
\begin{align}
P(K \mid m_k, M_k) 
& = \frac{P(K, m_k, M_k)}{P(m_k, M_k)} \\
& = \frac{P(M_k \mid K)\,P(K \mid X_{k-1}=i_{k-1})\,P(m_k, X_{k-1}=i_{k-1})}{P(m_k, M_k)}
\end{align}
$$

Now, expanding the denominator $P(m_k, M_k)$ by conditioning on $X_k$,
$$
P(m_k, M_k) = \sum_i P(m_k, M_k, X_k = i)
$$

Applying the same factorization to each term in the sum,
$$
P(m_k, M_k) = P(m_k, K-1) \sum_i P(M_k \mid X_k = i)\,P(X_k = i \mid K-1)
$$

Substituting this back into the conditional probability, the common factor $P(m_k, K-1)$ cancels out:
$$
P(K \mid m_k, M_k) = \frac{P(M_k \mid K)\,P(K \mid K-1)}{\sum_i P(M_k \mid X_k = i)\,P(X_k = i \mid K-1)}
$$

Finally, by the Markov property, $M_k$ depends on $X_k$ only through $X_{k+1}=i_{k+1}$, so
$$
P(M_k \mid X_k = x) = P(M_k \mid K+1)\,P(K+1 \mid X_k = x)
$$

The factor $P(M_k \mid K+1)$ cancels between numerator and denominator, leaving
$$
\begin{align}
P(K \mid m_k, M_k) 
&= \frac{P(K+1 \mid K)\,P(X_k = i_k \mid K-1)}{\sum_i P(K+1 \mid X_k = i)\,P(X_k = i \mid K-1)} \\
&= \frac{P(X_{k+1}=i_{k+1}, X_k = i_k \mid X_{k-1}=i_{k-1})}{\sum_i P(X_{k+1}=i_{k+1}, X_k = i \mid X_{k-1}=i_{k-1})} \\
&= \frac{P(X_{k+1}=i_{k+1}, X_k = i_k \mid X_{k-1}=i_{k-1})}{P(X_{k+1}=i_{k+1} \mid X_{k-1}=i_{k-1})} \\
&= P(X_k = i_k \mid X_{k-1}=i_{k-1}, X_{k+1}=i_{k+1})
\end{align}
$$


Thus,
$$
P(X_k = i_k \mid X_j = i_j \text{ for all } j \neq k) = P(X_k = i_k \mid X_{k-1}=i_{k-1}, X_{k+1}=i_{k+1}).
$$





$$
P(X_{n}|X_{n-1}, X_{n-2}, \dots, X_{n+1}, X_{n+2},\dots)
$$