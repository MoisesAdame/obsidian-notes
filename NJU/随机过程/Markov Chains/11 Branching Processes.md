---
tags:
---
Date: 2026-12-15 : 17:00
***
## Explaination
A branching process is a type of markov chain where $X_{n}$ for every $n\geq0$ represents the number of offsping the generation $X_{n-1}$ had. 

Each individual can produce any number of offspring during their lifetime, where $P_{j}<1$ is the probability of producing $j$ offsprings.

## Expected number of individuals from generation $n$.
By the **Law of Total Expectation** $\mathbb{E}[X]=\mathbb{E}[\mathbb{E}[X | Y]]$, we can say that
$$
\mathbb{E}[X_{n}]=\mathbb{E}[\mathbb{E}[X_{n} | X_{n-1}]]
$$

We have to calculate: $\mathbb{E}[X_{n} | X_{n-1}]$. It reads: "Given $X_{n-1}$ what is the expected value of $X_{n}$, i.e the expected number of individuals".

If we know that the mean number of spring per individual is $\mu$, then:
$$
\mathbb{E}[X_{n} | X_{n-1}] = \mu X_{n-1}
$$

Therefore
$$
\mathbb{E}[X_{n}]=\mathbb{E}[\mathbb{E}[X_{n} | X_{n-1}]]=\mathbb{E}[\mu X_{n-1}]=\mu\mathbb{E}[ X_{n-1}]
$$

Now, what is the value of $\mathbb{E}[ X_{n-1}]$? We can use again the law of total expectation, therefore $\mathbb{E}[ X_{n-1}]=\mathbb{E}[\mathbb{E}[ X_{n-1}|X_{n-2}]]$, following the same logic, we have $\mathbb{E}[ X_{n-1}]=\mu X_{n-2}$

Therefore
$$
\mathbb{E}[X_{n}]=\mu^2\mathbb{E}[ X_{n-2}]
$$

We can go on and on:
$$
\begin{align}
\mathbb{E}[X_{n}]
&=\mu X_{n-1} \\
&=\mu^2 X_{n-2} \\
&= \vdots \\
&= \mu^n
\end{align}
$$

## Death of the Population
We want to know under what circumstances a population where the first generation has only one individual will ever die out, that is
$$
\pi_{0} = \lim_{ n \to \infty } P\{ X_{n} = 0 | X_{0} = 1 \}
$$

By the definition of the expected value, we know that
$$
\begin{align}
\mathbb{E}[X_{n}] & = \sum_{j=0}^{\infty} j P\{ X_{n} =j \} \\
& \geq \sum_{j=1}^{\infty} 1 \cdot P\{ X_{n} =j \} \\
& = \sum_{j=1}^{\infty} P\{ X_{n} = j \} \\
& = P\{ X_{n} \geq 1 \}
\end{align}
$$

This means that
$$
\mu^n \geq P\{ X_{n} \geq 1 \}
$$

Taking the limit
$$
\lim_{ n \to \infty } \mu^n \geq \lim_{ n \to \infty }P\{ X_{n} \geq 1 \}
$$

We can consider when $\mu<1$, that way
$$
0 \geq \lim_{ n \to \infty }P\{ X_{n} \geq 1 \} = 1 - \lim_{ n \to \infty }P\{ X_{n} = 0 \}
$$

Rearranging, we get
$$
\lim_{ n \to \infty }P\{ X_{n} = 0 \} \geq  1
$$

Which results in
$$
\lim_{ n \to \infty }P\{ X_{n} = 0 \} =  1
$$

Therefore if $\mu < 1$ the population will die out.