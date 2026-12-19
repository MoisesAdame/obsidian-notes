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
First, for ease of writability, we will say that
$$
S_{a}^b = \bigcap_{t = a}^b \{ X_{_{t}} = i_{t}\}
$$

Also
$$
K = \{ X_{k}=i_{k} \}, \quad K-1 = \{ X_{k-1}=i_{k-1} \}
$$

Therefore
$$
P(X_{k}=i_{k}|X_{j}=i_{j} \text{ for all $j\neq k$})
= P(K| S_{k+1}^\infty, S_{-\infty}^{k-1})
$$

Now, we can say that
$$
P(A | B, C) = \frac{P(A, B, C)}{P(B, C)} \cdot \frac{P(B)}{P(B)} = \frac{P(A, C|B)}{P(C|B)}
$$

Applying $P(A | B, C) = \frac{P(A, C|B)}{P(C|B)}$, we get
$$
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) = \frac{P(K, S_{k+1}^\infty | S_{-\infty}^{k-1})}{P(S_{k+1}^\infty | S_{-\infty}^{k-1})}
$$

By the law of **Total Probability**, the denominator can be rewritten as
$$
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) = \frac{P(K, S_{k+1}^\infty | S_{-\infty}^{k-1})}{\sum_{i}P(S_{k+1}^\infty, X_{k}=i | S_{-\infty}^{k-1})}
$$

By the Markov Chain Property we can rewrite this as
$$
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) 
= \frac{P(S_{k+2}^{\infty}|K+1)P(K+1|K)P(K|K-1)P(K-1|S_{-\infty}^{k-2})}{\sum_{i} P(S_{k+2}^\infty|K+1)P(K+1 | X_{k}=i)P(X_{k}=i | K-1)P(K-1 | S_{-\infty}^{k-2})}
$$

Therefore, cancelling $P(K-1|S_{-\infty}^{k-2})$ and $P(S_{k+2}^{\infty}|K+1)$, we get
$$
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) 
= \frac{P(K+1|K)P(K|K-1)}{\sum_{i} P(K+1 | X_{k}=i)P(X_{k}=i | K-1)}
$$

By the **Law of Total Probability**
$$
\sum_{i} P(K+1 | X_{k}=i)P(X_{k}=i | K-1) = P(K+1  | K-1)
$$

Therefore
$$
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) 
= \frac{P(K+1|K)P(K|K-1)}{P(K+1  | K-1)}
$$

Applying Bayes Rule we get
$$
\begin{align}
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) 
& = \frac{P(K+1, K)}{P(K)} \frac{P(K, K-1)}{P(K-1)} \frac{P(K-1)}{P(K+1, K-1)} \\
& = \frac{P(K+1, K)P(K, K-1)}{P(K)P(K+1, K-1)}
\end{align}
$$

Uinsg the Markov's Property, we know that
$$
P(K+1 | K, K-1) = P(K+1 | K)
$$

This implies that
$$
\frac{P(K+1 K, K-1)}{P(K, K-1)} = \frac{P(K+1, K)}{P(K)}
$$

Rearranging, we get
$$
P(K+1 K, K-1) = \frac{P(K+1, K)P(K, K-1)}{P(K)}
$$

Therefore, goig back to the main equation, we cay say that
$$
\begin{align}
P(K| S_{-\infty}^{k-1}, S_{k+1}^\infty) 
& = \frac{P(K+1, K)P(K, K-1)}{P(K)P(K+1, K-1)} \\
& = \frac{P(K+1, K, K-1)}{P(K+1, K-1)} \\
& = P(K | K+1, K-1)
\end{align}
$$

Rewriting with the original notation, we get
$$
P(X_{k} = i_{k}| X_{j}=i_{j} \text{ for all $j\neq k$}) 
= P(X_{k} = i_{k} | X_{k+1} = i_{k+1}, X_{k-1} = i_{k-1})
$$
---
## Problem 6
### Statement
Please give an instance of using a Markov chain in an AI-related scenario, and introduce it in detail

### Markov Chains in Time Series Forecasting
#### 1 Introduction
As we have studied so far, Markov Chains have the ability to model a sequence of discrete random variables where the probability of the future random variables given the probability of the current random variable as well as past random variables is the same as the probability of the future random variables given the probability of the current random variable, that is the Standard Markov Chain. 

The capability of capturing temporal dependence, without requiering a complete history of the process makes the use of Markov Chains as a natural fit for the forecasting chore in the time series analyisis framework.

If the analyzed time series is previously treated so that it is discretized into a finite set of states, then the Markov Property is satisfied, which allows us to execute the forecastig chore by simply estimating conditional distributions and then propagating them forward.

#### 2 Approach
#### 2.1 Higher Order Markov Chains
Up to this time, we have only studied *Standard Markov Chains*, in this chains, the probability of future states given past states is the same as the probability of future states the current event, namely:
$$
P\{ X_{n+1} = j | X_{n} = i, X_{n-1}=i_{n-1}, \dots, X_{0}=i_{0} \}
=  P\{ X_{n+1} = j | X_{n} = i\}
$$

Given this behavior it is very difficult to express complex time dependent relationships between the states as metioned by \[1\], that is why a better option is the use of *Higher Order Markov Chains*. This type of Markov Chains have the capability of modelling more complex time dependent behavior between states due to their construction, namely a $m$-order Markov Chain has the following property:
$$
\begin{align}
P\{ X_{n+1} = j | X_{n} = i, X_{n-1}=i_{n-1}, \dots, X_{0}=i_{0} \}\\
=  P\{ X_{n+1} = j | X_{n} = i, X_{n-1}=i_{n-1}, \dots, X_{n-m}=i_{n-m}\}
\end{align}
$$

#### 2.2 Ensemble Forecasting
Going further, we can propose the use of ensemble methods, given the fact that the use of this techniques can leverage a number of different predictive models (in our case, different order Markov Chains) which can improve the models *accuracy* and *robustness* as stated by \[2\].

The proposed ensemble would look as follows
$$
P(X_{n+1} = j | \text{ history }) = \sum_{i=0}^{m} \alpha_{i} P(X_{n+1} = j | X_{n} = i, X_{n-1}=i_{n-1}, \dots, X_{n-i}=i_{n-i} )
$$

Where $\alpha_{i}\geq 0$ and $\sum_{i}\alpha_{i} = 1$. Due to the fact that this model relies on Markov Chains of different orders, the weaknesses of each individual one is compensated by the others, leading to a ensemble forecasting behavior which improves the model's robustness to noise and outliers, while at the same time generalizes better than any single member.

Of course, proposing this arises a new problem, whose stem is in the question of: How to calculate the weights? This problem can be approached in many ways, here we propose a few of them:

##### 2.2.1 Regularized Least Squares
Find the weights that best reproduce the observed next states, but adding a penalty, which should help in order to keep them small and stable, therefore:
$$
\text{min}_{w} \left \{ \sum_{t} \left( y_{t} - \sum_{i} w_{i}P_{i}(t) \right)^2 + \lambda||w||^2\right \}
$$

where $P_{i}(s)$ is the chain $i$'s probability for state $s$.

##### 2.2.2 Bayesian Model Averaging
Initially let all the weights be equal, then after each observation, multiply each weight by how well that chain predicted it, and then normalize:
$$
w_{i} \leftarrow w_{i} P_{i}(s_{t})
$$

##### 2.2.3 Error Inverse Weights
Give each cheain weight inversely proportional to its recent error, that prompts that more accurate chains have higher weights, that is:
$$
w_{i} \propto \frac{1}{\text{error}_{i}}
$$

#### 2.3 Point Forecast Rule
As it is evident, the ensemble only returns a distribution over the states, that is $p(s) = P(X_{n+1} = s | \text{ history })$, therefore in order to get a point forecast we could use different point forecast rules depending on the use case, for exaple:

##### 2.3.1 Most probable state
$$
\hat{s} = \text{arg max}_{s} p(s)
$$
- **When to use?** When the forecast is a class label or you need a single discrete decision.
- **Trade-Offs:** Ignores the shape of the distribution and does not return a numeric value.

##### 2.3.2 Expected Value
Give each state $s$ a numeric representative $v(s)$ and take
$$
\hat{y} = \sum_{s} p(s)v(s)
$$

- **When to use?** When you need a numeric forecast and the state values are ordered
- **Trade-Offs:** Sometimes the result can be a state that is not realizable

####  3 Conclussion
As we can see, Markov Chains provide a probabilistic framework for time-series once the series is discretized into different states. The use of higher order markov chains can enrich the model allowing the chains to describe more complex temporal relationships existing inside the data, aditionally, we can make our models more robust via ensembling, allowing us to leverage different order chain's distributions in one single model. Of course, the choice of a weighting schem, such as regularized least squares, bayesian model averaging or error inverse weights controls how members are combined. Finally, the resulting state probabilities are converted into a usable forecast through a decision rule (MAP or mean), with the rule chosen to match the target type and the loss function of the application.

#### 4 References
\[1\] E. E. Belousova and A. Rakitskiy, "Ensemble Method Based on Markov Models for Time Series Forecasting," 2025 IEEE Ural-Siberian Conference on Biomedical Engineering, Radioelectronics and Information Technology (USBEREIT), Yekaterinburg, Russian Federation, 2025, pp. 130-133, doi: 10.1109/USBEREIT65494.2025.11054151

\[2\] L. Boussioux, H. Mao and D. Bertsimais, "Ensemble Modeling for Time Series Forecasting: an Adaptive Robust Optimization Approach" NeurIPS 2026, 2026, pp. 1-27, doi: 10.48550/arXiv.2304.04308
