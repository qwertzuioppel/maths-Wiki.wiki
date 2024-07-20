This page is dedicated to [modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic) $\pmod 1$. This system has some interesting properties.

The cardinality $|\mathbb{R} \mod 1| = 1$.

<details>

<summary>Basic properties</summary>

In mod 1 there is only 1 number: $0$.

Mod 1 can be defined through $1 \equiv 0$.

We can multiply by $a$ to get $a \equiv 0 \pmod 1$ for any $a$.

</details>

<details>

<summary>Addition</summary>

Addition is trivial.

|Addition table|   |   |
|--------------|---|---|
|              |$+$|$0$|
|              |$0$|$0$|

The additive inverse of $0$ is $0$ since $0+0 \equiv 0 \pmod 1$

Thus, $0 - 0 \equiv 0 \pmod 1$

</details>

<details>

<summary>Multiplication</summary>

Multiplication is trivial.

|Multiplication table|       |   |
|--------------------|-------|---|
|                    |$\cdot$|$0$|
|                    |  $0$  |$0$|

The multiplicative inverse of $0$ is $0$.

$$0 \cdot 0 \equiv 0 \pmod 1$$

since $0 \equiv 1 \pmod 1$

$$0 \cdot 0 \equiv 1 \pmod 1$$

Following this statement, ${0 \over 0} \equiv 0 \pmod 1$

</details>

<details>

<summary>Exponentiation</summary>

$0^0$ is usually ambiguous, since it is an indeterminate form, but we can rewrite it as follows:

$$x \equiv 0^0 \pmod 1$$

where $e$ is euler's number and $\ln$ is the natural logarithm

$$x \equiv {e^{\ln 0^0}} \pmod 1$$

through properties of logarithms

$$x \equiv {e^{0 \ln 0}} \pmod 1$$

since 

$$\lim_{n \to 0} {\ln n} = -\infty$$

we get

$$x \equiv {e^{0 \cdot -\infty}} \pmod 1$$

and since

$$\lim_{n \to 0^-} {1 \over n} = -\infty$$

we get

$$x \equiv {e^{0 \cdot {1 \over {0^-}}}} \pmod 1$$

But the multiplicative inverse of $0$ is defined $\mod 1$ as $0$, so we get

$$x \equiv e^{0 \cdot 0} \pmod 1$$

$$x \equiv e^{0} \pmod 1$$

since $a^0 = 1$ for $a \in \mathbb{R} \setminus \lbrace 0 \rbrace$

$$x \equiv 1 \pmod 1$$

and because $0 \equiv 1 \pmod 1$

$$x \equiv 0 \pmod 1$$

so $0^0 \equiv 0 \pmod 1$

This argument can be shortened to

$$x \equiv 0^0 \pmod 1$$

since $x \equiv 0 \pmod 1$ for any $x$

$$0 \equiv 0^0 \pmod 1$$

But this leaves more room open for discussion, as a number could be defined to not be congruent to $0$ $\pmod 1$

</details>

<details>
<summary>Existence of other numbers in mod 1</summary>

It seems, there is no $x$ where $x \not\equiv 0 \pmod 1$. But just to be sure, let's go over some stuff.

For any algebraic $x$, $x \equiv 0 \pmod 1$ holds.

To show this, I will go through every operation.

For any natural number $a \in \mathbb{N}$:

$$a \equiv a-0 \pmod 1$$

since $0 \equiv 1 \pmod 1$:

$$a \equiv a-1 \pmod 1$$

By induction and using the transitivity of congruence, we will arrive at $a \equiv 0  \pmod 1$ because $a$ is a natural number and this operation is strictly decreasing.

The same argument can be made for integers $< 0$, using $+1$ instead of $-1$.

Thus $a \equiv 0 \pmod 1$ for $a \in \mathbb{Z}$ holds.

For any rational $x \in \mathbb{Q}$ there are integers $a,b \in \mathbb{Z}$ such that

$$x = {a \over b}$$

But those integers are $0$ $\pmod 1$

$$x \equiv {0 \over 0} \pmod 1$$

and since ${0 \over 0} \equiv 0 \pmod 1$

$$x \equiv 0 \pmod 1$$

This means, any $x \in \mathbb{Q}$ is congruent to $0$ $\pmod 1$

Exponents using any rational numbers are congruent to $0^0$ and are thus $0$. This includes radicals, and thus any algebraic $x \in \mathbb{A}$ is congruent to $0$ $\pmod 1$.

This leaves the transcendental numbers. There is an uncountable number of transcendentals, but only some of them can be defined using some limit, in particular the so-called [computable numbers](https://github.com/qwertzuioppel/maths-Wiki/wiki/Computable-Numbers) $\mathbb{K}$. The transcendental number $\pi$ for instance can be defined using a sum:

$$\pi = 4 \cdot \lim_{k \to \infty}{\sum_{n=0}^{k}{(-1)^n \over {2n+1}}}$$

$4$ is already congruent to $0$ $ \pmod 1$ and thus the whole left side collapses to $0$ $\pmod 1$. But even if it didn't, for any finite step in the limit expression, the result is congruent to 0. Thus, according to how limits work, any computable transcendental number $a \in \mathbb{K}$ is congruent to $0$ $\pmod 1$. if we define $a \not\equiv 0 \pmod 1$ then we cannot compute $a$.

</details>

<details>

<summary>See also</summary>

* [Modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic)
* [Computable numbers](https://github.com/qwertzuioppel/maths-Wiki/wiki/Computable-Numbers)

</details>

<details>

<summary>Sources</summary>

* [Indeterminate forms](https://en.wikipedia.org/wiki/Indeterminate_form)(wikipedia.org)
* [Computable numbers](https://mathvoices.ams.org/featurecolumn/2021/12/01/alan-turing-computable-numbers/)(mathvoices.ams.org)

</details>
