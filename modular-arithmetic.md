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
Usually, modular arithmetic only uses integers, more specifically non-negative integers. I like to ignore the rules and do my own stuff and come across interesting things along the way. For instance, in modular arithmetic [(mod 2)](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-2) there are no non-integers, while in mod 4 there exist fractions like $1 \over 2$. At least one would think that. As it turns out, $a \not\mid m$ has to be true for $1 \over a$ to exist $\pmod m$. If not, we get the following result: $\gcd(a,m) > 1 \land \gcd(a,m) = 1$. Generally, this is viewed as a contradiction, but it's not a contradiction in [(mod 1)](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-1), because any integer is congruent to $0$. thus, comparison of size doesn't make sense, since there is only one computable element. This results in the modulus changing from $m$ to $1$. So if you want to stay in $\pmod m$, you should only use multiplicative inverses of numbers that are coprime to $m$.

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