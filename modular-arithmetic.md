Modular arithmetic is a branch of mathematics, where there's finitely many integers arranged in a "loop". One common example is the 12h clock, which gives numbers $\pmod {12}$.
***
In modular arithmetic, instead of equality ($=$) there is congruence ($\equiv$). On the 12h clock, $12$ is congruent to $0$. This would be written as $12 \equiv 0 \pmod {12}$. In general, $m \equiv 0 {(\pmod m)}$ where $m$ is the modulus. For any $m \geq 1$, $a$ and $b$ are congruent $\pmod m$ if and only if $a - b = km$ for $k \in {\mathbb{N}}$. For math nerds, this is the mathematical statement defining congruency.

$$\forall (m \geq 1) (a \equiv b \pmod m \iff a-b = km \land k \in \mathbb{N})$$

Modular congruence is an equivalence relation and has some properties including:

for $m \geq 1$
* reflexivity: $a \equiv a \pmod m$
* symmetry: $a \equiv b \pmod m \iff b \equiv a \pmod m$
* transitivity: $a \equiv b \pmod m \land b \equiv c \pmod m \implies a \equiv c \pmod m$

for more information, you may visit the wikipedia page on [modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)
***
Usually, modular arithmetic only uses integers, more specifically non-negative integers. I like to ignore the rules and do my own stuff and come across interesting things along the way. For instance, in modular arithmetic [(mod 2)](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-2) there are no non-integers, while in mod 4 there exist fractions like $1 \over 2$. At least one would think that. As it turns out, $\gcd(a,m) = 1$ has to be true for $1 \over a$ to exist $\pmod m$. If not, we get the following result: $\gcd(a,m) = a \mod m \land \gcd(a,m) = 1$. Generally, this is viewed as a contradiction, but it's not a contradiction in $\pmod {(a \mod m - 1)}$ This results in the modulus changing from $m$ to $a \mod m - 1$. So if you want to stay in $\pmod m$, you should only use multiplicative inverses of numbers that are co-prime to $m$. Important to note is, $a \mod m - 1< m$ for all $a$ and $m$. There is one exception: [mod 1](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-1)

<details>

<summary>Existence of other numbers mod m</summary>

First, let's look at $\pmod 1$.

For any algebraic $x$, $x \equiv 0 \pmod 1$ holds.
This leaves the transcendental numbers. There is an uncountable number of transcendentals, but only some of them can be defined using some limit, in particular the so-called computable numbers $\mathbb{K}$. The transcendental number $\pi$ for instance can be defined using a sum:

$$\pi = 4 \cdot \lim_{k \to \infty}{\sum_{n=0}^{k}{(-1)^n \over {2n+1}}}$$

$4$ is already congruent to $0$ $\pmod 1$ and thus the whole left side collapses to $0$ $\pmod 1$. But even if it didn't, for any finite step in the limit expression, the result is congruent to 0. Thus, according to how limits work, any computable transcendental number $a \in \mathbb{K}$ is congruent to $0$ $\pmod 1$. If we define $a \not\equiv 0 \pmod 1$ then $a \not\in \mathbb{K}$.

Now for $\pmod m$ for $m > 1$

In $\pmod m$, there are indeterminate forms, which in the context of modular arithmetic can result in the modulus reducing to $1$. A Number like $e$, which is computable, does not exist in $\pmod m$. $e$ can be reached through

$$e = \lim_{k \to \infty}{\sum_{n = 0}^{k}{1 \over n!}}$$

But after $m!$, every denominator in this infinite sum is congruent to $0$ $\pmod m$. Therefore, $e$ is not defined $\pmod m$. But doing the calculation anyways results in reducing modulus to a smaller modulus $n$. But since $n < m$, $\mathbb{Z} \mod n \subset \mathbb{Z} \mod m$. This holds for all computable Numbers resulting in indeterminate forms $\pmod m$ having solutions in $\mathbb{Z} \mod m$

Thus the same argument as in $\pmod 1$ can be made: $a \not\in \mathbb{Z} \mod m \implies a \not\in \mathbb{K}$ where $\mathbb{K}$ is the set of computable numbers. 

</details>

<details>

<summary>see also</summary>

pages on specific moduli:

* [mod 1](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-1)
* [mod 2](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-2)

</details>

<details>

<summary>sources</summary>

[fractions in modular arithmetic](https://www.nycmathteam.org/wp-content/uploads/2021/04/Fractional_Mods.pdf)(nycmathteam.org)

[modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)(wikipedia.org)

</details>