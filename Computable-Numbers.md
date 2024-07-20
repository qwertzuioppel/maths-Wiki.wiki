Computable numbers, sometimes denoted $\mathbb{K}$, are a countably infinite subset of the real numbers $\mathbb{R}$. Computable numbers are numbers that can be calculated to an arbitrary precision using a finite, terminating algorithm.

<details>

<summary>Extent</summary>

### Any computable number $a$ can be used to define another computable number $b$.

Suppose $a$ is computable but cannot be calculated exactly using a finite, terminating algorithm. If we need $a$ to write a finite, terminating algorithm to determine $b$ to arbitrary precision, we can do that. If the approximation for $a$ is within a margin of error of $\pm \delta_0$ where $\delta_0 > 0$, that results in $b$ being within a margin of error of $\pm \epsilon_0$ where $\epsilon_0 > 0$. Now we can get $a$ to a margin of error of $\delta_1$ where $0 < \delta_1 < \delta_0$ such that the new margin of error of $b$ is $\epsilon_1$ where $0 < \epsilon_1 < \epsilon_0$. If we cannot do that, then the algorithm to determine $b$ can detect if the value substituted for $a$ is actually $a$ or just approximated. But that would mean, there is some sort of comparison going on. This means, there has to be a finite, terminating algorithm to find if any given number has the exact value of $a$, in other words compare it to the exact value of $a$. But this is a contradiction with the assumption that $a$ cannot be calculated exactly using a finite, terminating algorithm. Thus, for any arbitrary margin of error $\epsilon_n$, you can find a smaller, positive $\epsilon_{n+1}$, because for every $\delta_n$, there is a smaller, positive $\delta_{n+1}$

### The Naturals (including 0) are computable

This dips into set theory. Summary: There exists a function $S(n)$ which, for any $n \in \mathbb{N}_0$ returns $n + 1$. $0$, the base case, is defined as the empty set. For any natural number $k \in \mathbb{N}^+$ (excluding 0), there is a natural number $n \in \mathbb{N}_0$ (including 0), such that $S(n) = k$. Using finite Induction, any finite natural number $k$ can be found with precise set notation in finitely many steps. Also, any finite natural number has a finite decimal expansion.

### The Integers are computable.

If we define $n \in \mathbb{Z}$ to be represented by the ordered pair $(a, b)$ where $a \in \lbrace 0, 1 \rbrace$ and $b \in \mathbb{N}_0$ in the following way: If $n$ is positive or $0$, then we set $b = n$ and $a = 0$. If $n$ is negative, then we set $b = |n|$ and $a = 1$. Note: An ordered pair is a precise notation defined by set theory. $a$ and $b$ are both Natural numbers and thus computable numbers. Thus we have an algorithm to define any integer $n$ in finite time. Any finite integer has a finite decimal expansion.

### The Rationals are computable.

We again use an ordered pair $(a,b)$ for $a,b in \mathbb{Z}$ to represent $x \in \mathbb{Q}$ such that $x = {a \over b}$. Long division is a finite, terminating algorithm used to find $a \over b$ to any precision. Thus, the rational numbers are computable. Although unlike for integers, not all rationals have a finite decimal expansion.

### The Algebraic numbers are computable.

Similar argument to the Rationals. Newton's method is a finite algorithm can be used to find any algebraic number to arbitrary precision in finite time. Thus algebraic numbers are computable.

The constructable numbers are also computable, since they are a subset of the algebraic numbers.

### Any number defined through a converging limit is computable

A converging limit

$$x \lim_{n \to k} f(n)$$

converges to arbitrary precision if we can get $n$ arbitrarily close to $k$. So as long as $k$ is computable and $f$ is a finite, terminating algorithm, $x$ is also computable.

### Any computable number is definable through a converging limit.

Let's assume $x$ is defined through a finite algorithm $F(n)$ where for any integer $n$, the approximation of $x$ is within $1 \over n$ of $x$. Since any algorithm can be encoded into a mathematical expression, let's define $f(n)$ to be a mathematical expression yielding the same result. Now the limit 

$$\lim_{n \to \infty} f(n)$$ 

converges to $x$.

</details>

<details>

<summary>See also</summary>

</details>

<details>

<summary>Sources</summary>

[computable numbers](https://en.wikipedia.org/wiki/Computable_number)(wikipedia.org)

</details>