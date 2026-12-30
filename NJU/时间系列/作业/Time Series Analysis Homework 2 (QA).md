**学生：** Moisés Adame Aguilar
**学号：** 522026375001

---
## Exercise 1
Let the zero-mean causal stationary process satisfy

$$
Y_t = \phi Y_{t-1} + \varepsilon_t + \theta\varepsilon_{t-1}, \qquad |\phi| < 1,
$$

where $\{\varepsilon_t\}$ is white noise with variance $\sigma_\varepsilon^2 > 0$. Its variance and autocorrelations are

$$
\gamma(0) = \frac{1 + 2\phi\theta + \theta^2}{1 - \phi^2}\sigma_\varepsilon^2, \qquad \rho(1) = \frac{(\phi + \theta)(1 + \phi\theta)}{1 + 2\phi\theta + \theta^2},
$$

$$
\rho(k) = \phi^{k-1}\rho(1), \qquad k \ge 2.
$$

### Question 1
#### Statement
Treat $\widehat{\gamma}(0) = 7/3$, $r_1 = 5/7$ and $r_2 = 5/14$ as sample moment estimates. Estimate $\phi$, find both solutions for $\theta$, and select the invertible solution. Estimate $\sigma_\varepsilon^2$ for the selected solution and give the AR and MA polynomial roots.

#### Solution





## Question 2
#### Statement
Assume $|\theta| < 1$ and that the infinite observation history through time $t$ is available. Derive an inverse representation for $\varepsilon_t$ in terms of observations. Hence express the one-step best linear forecast $\widehat{Y}_{t+1|t}^{\text{lin}}$ using observations only, and derive its error variance. Treat parameters as known.

#### Solution


## Question 3
#### Statement
Under the same assumptions, derive the $h$-step best linear forecast in terms of $Y_t$ and $\varepsilon_t$. Express its error as a sum of future innovations and derive the error variance $V_h$ for every $h \ge 1$, including its limit as $h \to \infty$. Simplify the forecast and $V_h$ using the parameter estimates from Question 1.

#### Solution
