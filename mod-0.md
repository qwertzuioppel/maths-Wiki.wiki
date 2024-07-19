This page is dedicated to [modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic) $\pmod 0$. This system has some interesting properties.

The cardinality $|\mathbb{R} \mod 0| = 2^{\aleph_0}$, which could be $\aleph_1$ but we don't know. What we do know is that we can't actually prove or disprove it. Here's a wikipedia page about the so-called [continuum hypothesis](https://en.wikipedia.org/wiki/Continuum_hypothesis)

The mathematical modulo operation is usually defined as $a \mod b = c$ where c is the remainder when you divide $a \over b$. Modular arithmetic is just using that modulo operation on both sides using the same modulus $b$. So $a \equiv c \pmod b$. If we just plug in 0 however, we divide by 0.

Luckily, there's a second definition of the modulo operation. $a \mod b = c \iff \exists (k \in \mathbb{N}) kb + c = a$. This gets rid of the division part. If you plug in $0$ for $b$, you get the rather boring result of $a \mod 0 = c \iff a = c$. This means $a \equiv b \pmod 0 \iff a = b$. Well I take it back, that's actually pretty interesting. Equality is just congruence $\pmod 0$

In other words, $\mathbb{R} \mod 0$ **is** $\mathbb{R}$, since the congruence operation doesn't differ from equality.

<details>

<summary>Tackling the first definition</summary>

Let's take a look at the first definition of the modulo operation again. Let's define division first.

$${a \over b} = c$$

$${a = cb}$$

plugging in $0$ for $b$ results in

$$a = 0$$

Now while we could continue with using $\pmod a$, I will not do that as we are defining the operation itself. Rather, let's look at another Example where we plug in some other numbers.

$$2 = c \cdot 3$$

Obviously $c = {2 \over 3}$. But what's the remainder? We need to redefine. The modulo operation is the rest using **integer division**. Let's do this backwards.

$$a = cb + k$$

Where $c$ is the integer quotient and $k$ is the remainder.

$$a - k = cb$$

$${a - k \over b} = c$$

This is integer division. $c$ is always an integer. Now plugging in $0$ for $b$

$${a - k \over 0} = c$$

$$a - k = 0c$$

$$a - k = 0$$

$$a = k$$

This leaves ambiguity for $c$, as any (finite) number satisfies the equation. But $k$, the remainder, is well defined. 

</details>

<details>

<summary>See also</summary>

* [Modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic)

</details>

<details>

<summary>Sources</summary>

* [The continuum hypothesis](https://en.wikipedia.org/wiki/Continuum_hypothesis)(wikipedia.org)

</details>
