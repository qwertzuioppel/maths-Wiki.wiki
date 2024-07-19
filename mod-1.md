This page is dedicated to [modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic) mod 1. This system has some interesting properties.

The cardinality $|\mathbb{R} \mod 1| = 1$.

<details>

<summary>basic properties</summary>

in mod 1 there is only 1 number: $0$.

mod 1 can be defined through $1 \equiv 0$.

we can multiply by $a$ to get $a \equiv 0 (\mod 1)$ for any $a$.

</details>

<details>

<summary>addition</summary>

addition is trivial.

|addition table|   |   |
|--------------|---|---|
|              |$+$|$0$|
|              |$0$|$0$|

the additive inverse of $0$ is $0$ since $0+0 \equiv 0(\mod 1)$

thus, $0 - 0 \equiv 0(\mod 1)$

</details>

<details>

<summary>multiplication</summary>

multiplication is trivial.

|multiplication table|       |   |
|--------------------|-------|---|
|                    |$\cdot$|$0$|
|                    |  $0$  |$0$|

the multiplicative inverse of $0$ is $0$.

$$0 \cdot 0 \equiv 0(\mod 1)$$

since $0 \equiv 1(\mod 1)$

$$0 \cdot 0 \equiv 1(\mod 1)$$

following this statement, ${0 \over 0} \equiv 0(\mod 1)$

</details>

<details>

<summary>exponentiation</summary>

$0^0$ is usually ambiguous, since it is an indeterminate form, but we can rewrite it as follows:

$$x \equiv 0^0(\mod 1)$$

where $e$ is euler's number and $\ln$ is the natural logarithm

$$x \equiv {e^{\ln 0^0}}(\mod 1)$$

through properties of logarithms

$$x \equiv {e^{0 \ln 0}}(\mod 1)$$

since 

$$\lim_{n \to 0} {\ln n} = -\infty$$

we get

$$x \equiv {e^{0 \cdot -\infty}}(\mod 1)$$

and since

$$\lim_{n \to 0^-} {1 \over n} = -\infty$$

we get

$$x \equiv {e^{0 \cdot {1 \over {0^-}}}}(\mod 1)$$

but the multiplicative inverse of $0$ is defined $\mod 1$ as $0$, so we get

$$x \equiv e^{0 \cdot 0}(\mod 1)$$

$$x \equiv e^{0}(\mod 1)$$

since $a^0 = 1$ for $a \in \mathbb{R} \setminus \lbrace 0 \rbrace$

$$x \equiv 1(\mod 1)$$

and because $0 \equiv 1(\mod 1)$

$$x \equiv 0(\mod 1)$$

so $0^0 \equiv 0(\mod 1)$

this argument can be shortened to

$$x \equiv 0^0(\mod 1)$$

since $x \equiv 0(\mod 1)$ for any $x$

$$0 \equiv 0^0(\mod 1)$$

but this leaves more room open for discussion, as a number could be defined to not be congruent to $0$ $\mod 1$

</details>

<details>
<summary>existence of other numbers in mod 1</summary>

It seems, there is no $x$ where $x \not\equiv 0 (\mod 1)$. But just to be sure, let's go over some stuff.

for any algebraic $x$, $x \equiv 0 (\mod 1)$ holds.

to show this, I will go through every operation.

for any natural number $a \in \mathbb{N}$:

$$a \equiv a-0$$

since $0 \equiv 1 (\mod 1)$:

$$a \equiv a-1$$

by induction and using the transitivity of congruence, we will arrive at $a \equiv 0 (\mod 1)$ because $a$ is a natural number and this operation is strictly decreasing.

the same argument can be made for integers $< 0$, using $+1$ instead of $-1$

thus $a \equiv 0 (\mod 1)$ for $a \in \mathbb{Z}$

for any rational $x \in \mathbb{Q}$ there are integers $a,b \in \mathbb{Z}$ such that

$$x = {a \over b}$$

but those integers are $0$ $\mod 1$

$$x \equiv {0 \over 0} (\mod 1)$$

and since ${0 \over 0} \equiv 0 (\mod 1)$

$$x \equiv 0 (\mod 1)$$

this means, any $x \in \mathbb{Q}$ is congruent to $0$

exponents using any rational numbers are congruent to $0^0$ and are thus $0$. this includes radicals, and thus any algebraic $x \in \mathbb{A}$ is congruent to $0$.

this leaves the transcendental numbers. there is an uncountable number of transcendentals, but all of them have to be defined using some limit. The transcendental number $\pi$ for instance can be defined using a sum:

$$\pi = 4 \cdot \lim_{k \to \infty}{\sum_{n=0}^{k}{(-1)^n \over {2n+1}}}$$

$4$ is already congruent to $0$ and thus the whole left side collapses to $0$ $\mod 1$. but even if it didn't, for any finite step in the limit expression, the result is congruent to 0. thus, according to how limits work, any computable transcendental number $a \in \mathbb{K}$ is congruent to $0$ $\mod 1$. if we define $a \not\equiv 0 (\mod 1)$ then we cannot compute $a$.

</details>

<details>

<summary>sources</summary>

[Indeterminate forms](https://en.wikipedia.org/wiki/Indeterminate_form)

[Computable numbers](https://mathvoices.ams.org/featurecolumn/2021/12/01/alan-turing-computable-numbers/)

</details>
