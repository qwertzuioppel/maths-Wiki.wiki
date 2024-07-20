Modular arithmetic is a branch of mathematics, where there's finitely many integers arranged in a "loop". One common example is the 12h clock, which gives numbers $\pmod {12}$.
***
In modular arithmetic, instead of equality ($=$) there is congruence ($\equiv$). On the 12h clock, $12$ is congruent to $0$. This would be written as $12 \equiv 0 \pmod {12}$. In general, $m \equiv 0 {\pmod m}$ where $m$ is the modulus. For any $m \geq 1$, $a$ and $b$ are congruent $\pmod m$ if and only if $a - b = km$ for $k \in {\mathbb{Z}}$. For math nerds, this is the mathematical statement defining congruency.

$$\forall (m \geq 1) (a \equiv b \pmod m \iff a-b = km \land k \in \mathbb{Z})$$

Modular congruence is an equivalence relation and has some properties including:

For $m \geq 1$
* Reflexivity: $a \equiv a \pmod m$
* Symmetry: $a \equiv b \pmod m \iff b \equiv a \pmod m$
* Transitivity: $a \equiv b \pmod m \land b \equiv c \pmod m \implies a \equiv c \pmod m$

For more information, you may visit the wikipedia page on [modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)
***
Usually, modular arithmetic only uses integers, more specifically non-negative integers. I like to ignore the rules and do my own stuff and come across interesting things along the way. For instance, in modular arithmetic [(mod 2)](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-2) there are no non-integers, while in mod 4 there exist fractions like $1 \over 2$. At least one would think that. As it turns out, $\gcd(a,m) = 1$ has to be true for $1 \over a$ to exist $\pmod m$. If not, we get the following result: $\gcd(a,m) = a \mod m \land \gcd(a,m) = 1$. Generally, this is viewed as a contradiction and I'm treating equality as "congruence $\pmod 0$" or something but if you accept that, it's not a contradiction in $\pmod {(a \mod m - 1)}$ This results in the modulus changing from $m$ to $a \mod m - 1$. So if you want to stay in $\pmod m$, you should only use multiplicative inverses of numbers that are co-prime to $m$. Important to note is, $a \mod m - 1< m$ for all $a$ and $m$. There is one exception: [mod 1](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-1)
***
<details>

<summary>Thoughts</summary>

My way of thinking about modular arithmetic is to assert $m = 0$ for any modulus $m$ and look at what happens when you do that. This again is (incorrectly) treating equality and congruence the same. What actually does hold is $m \equiv 0 \pmod m$. But again, some of the results I'm getting are easier to get when treating equality and congruence as one thing. I will give an example.

Let's assume $2+2 = 5$. Again, this is treating equality and congruence equally, what it's actually asking is something like "In what modulus $m$ does $2+2 \equiv 5 \pmod m$ hold?"

$$2+2 = 5$$

$$4 = 5$$

$$0 = 1$$

Thus, the modulo is 1.

And we can check this:

$$2+2 \equiv 0 \pmod 1$$

$$5 \equiv 0 \pmod 1$$

Therefore

$$2+2 \equiv 5 \pmod 1$$

Let's see another example. This is where I actually picked up my way of thinking.

Let's say the "freshman's dream" is true.

$$(x+y)^2 = x^2 + y^2$$

Expand the left-hand side

$$x^2 + 2xy + y^2 = x^2 + y^2$$

Now subtract $x^2$ and $y^2$

$$2xy = 0$$

There's multiple cases here.

Case 1: Assume $x = 0$

$$2 \cdot 0 \cdot y = 0$$

$$0=0$$

True statement.

Case 2: Assume $x \neq 0$ and $y = 0$

$$2 \cdot x \cdot 0 = 0$$

$$0=0$$

True statement.

Case 3: Assume $x \neq 0$ and $y \neq 0$

$$2xy = 0$$

Divide by $x$. Allowed since $x \neq 0$.

$$2y = 0$$

Divide by $y$. Allowed since $y \neq 0$.

$$2 = 0$$

This yields modular arithmetic $\pmod 2$.

Using this way of thinking allows setting anything equal to any other thing, which, at least in my opinion, makes math have a lot more "exploration" and fun. Normal equality is like congruence $\pmod 0$, because $0 \equiv 0 \pmod 0$. This kinda makes sense when you realize $a \mod b = c \iff \exists (k \in \mathbb{N}) kb + c = a$. Applying this for $b = 0$ yields $a \mod 0 = c \iff \exists (k \in \mathbb{N}) k \cdot 0 + c = a$. If we clean up a bit we get $a \mod 0 = c \iff a = c$. So $a \equiv c \pmod 0 \iff a = c$ for any $a$ and $c$
</details>

<details>

<summary>Existence of other numbers mod m</summary>

First, let's look at $\pmod 1$.

For any algebraic $x$, $x \equiv 0 \pmod 1$ holds.
This leaves the transcendental numbers. There is an uncountable number of transcendentals, but only some of them can be defined using some limit, in particular the so-called [computable](https://github.com/qwertzuioppel/maths-Wiki/wiki/Computable-Numbers) numbers $\mathbb{K}$. The transcendental number $\pi$ for instance can be defined using a sum:

$$\pi = 4 \cdot \lim_{k \to \infty}{\sum_{n=0}^{k}{(-1)^n \over {2n+1}}}$$

$4$ is already congruent to $0$ $\pmod 1$ and thus the whole left side collapses to $0$ $\pmod 1$. But even if it didn't, for any finite step in the limit expression, the result is congruent to 0. Thus, according to how limits work, any computable transcendental number $a \in \mathbb{K}$ is congruent to $0$ $\pmod 1$. If we define $a \not\equiv 0 \pmod 1$ then $a \not\in \mathbb{K}$.

Now for $\pmod m$ for $m > 1$

In $\pmod m$, there are indeterminate forms, which in the context of modular arithmetic can result in the modulus reducing to $1$. A Number like $e$, which is computable, does not exist in $\pmod m$. $e$ can be reached through

$$e = \lim_{k \to \infty}{\sum_{n = 0}^{k}{1 \over n!}}$$

But after $m!$, every denominator in this infinite sum is congruent to $0$ $\pmod m$. Therefore, $e$ is not defined $\pmod m$. But doing the calculation anyways results in reducing modulus to a smaller modulus $n$. But since $n < m$, $\mathbb{Z} \mod n \subset \mathbb{Z} \mod m$. This holds for all computable Numbers resulting in indeterminate forms $\pmod m$ having solutions in $\mathbb{Z} \mod m$

Thus the same argument as in $\pmod 1$ can be made: $a \not\in \mathbb{Z} \mod m \implies a \not\in \mathbb{K}$ where $\mathbb{K}$ is the set of computable numbers. 

</details>

<details>

<summary>See also</summary>

pages on specific moduli:

* [mod 0](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-0)
* [mod 1](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-1)
* [mod 2](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-2)

other:

* [computable numbers](https://github.com/qwertzuioppel/maths-Wiki/wiki/Computable-Numbers)

</details>

<details>

<summary>Sources</summary>

[fractions in modular arithmetic](https://www.nycmathteam.org/wp-content/uploads/2021/04/Fractional_Mods.pdf)(nycmathteam.org)

[modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)(wikipedia.org)

</details>