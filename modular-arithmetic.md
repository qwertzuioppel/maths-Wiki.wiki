Modular arithmetic is a branch of mathematics, where there's finitely many integers arranged in a "loop". One common example is the 12h clock, which gives numbers $\mod 12$.
***
In modular arithmetic, instead of equality ($=$) there is congruence ($\equiv$). On the 12h clock, $12$ is congruent to $0$. This would be written as $12 \equiv 0 (\mod 12)$. In general, $m \equiv 0 {(\mod m)}$ where $m$ is the modulus. For any $m \geq 1$, $a$ and $b$ are congruent $\mod m$ if and only if $a - b = km$ for $k \in {\mathbb{N}}$. For math nerds, this is the mathematical statement defining congruency.

$$\forall (m \geq 1) (a \equiv b (\mod m) \iff a-b = km \land k \in \mathbb{N})$$

Modular congruence is an equivalence relation and has some properties including:

for $m \geq 1$
* reflexivity: $a \equiv a (\mod m)$
* symmetry: $a \equiv b (\mod m) \iff b \equiv a (\mod m)$
* transitivity: $a \equiv b \land b \equiv c \implies a \equiv c$

for more information, you may visit the wikipedia page on [modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)
***
Usually, modular arithmetic only uses integers, more specifically non-negative integers. I like to ignore the rules and do my own stuff and come across interesting things along the way. For instance, in modular arithmetic [mod 2](https://github.com/qwertzuioppel/maths-Wiki/wiki/modular-arithmetic-(mod-2)) there are no fractions, while in mod 4 there exist fractions like $1 \over 2$