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