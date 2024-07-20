This page is dedicated to [modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic) $\pmod 2$. This system has some interesting properties.

The cardinality $|\mathbb{R} \mod 2| = 2$.

<details>

<summary>Basic properties</summary>

In mod 2 there are 2 numbers: $0$ and $1$.

Mod 2 can be defined through $2 \equiv 0$.

</details>

<details>

<summary>Addition</summary>

Addition is equivalent to the xor operation $\oplus$

|Addition table|   |   |   |
|--------------|---|---|---|
|                    |$+$|$0$|$1$|
|                    |$0$|$0$|$1$|
|                    |$1$|$1$|$0$|

Number|Additive inverse|Proof
------|----------------|-----
$0$   |$0$             |$0+0 = 0$
$1$   |$1$             |$1+1 = 2 \equiv 0 \pmod 2$

</details>

<details>

<summary>Multiplication</summary>

Multiplication is equivalent to the binary and $\land$

|Multiplication table|   |   |   |
|--------------------|---|---|---|
|                    |$\cdot$|$0$|$1$|
|                    |$0$|$0$|$0$|
|                    |$1$|$0$|$1$|

Number|Multiplicative inverse|Proof
------|----------------------|-----
$0$   |$\not\exists$         |division by zero is not defined $\pmod 2$
$1$   |$1$                   |$1*1 = 1 \equiv 0 \pmod 2$

</details>

<details>

<summary>Exponentiation</summary>

$0^0$ is ambiguous, since it is an indeterminate form.

|Exponentiation table|   |   |   |
|--------------------|---|---|---|
|                    |$\uparrow ^ 1$|$0$|$1$|
|                    |$0$|$\not\exists$ |$0$|
|                    |$1$|           $1$|$1$|

</details>

<details>
<summary>Existence of other numbers in mod 2</summary>

In $\pmod 2$, there are indeterminate forms, which in the context of modular arithmetic can result in the modulo reducing to $1$. A Number like $e$, which is [computable](https://github.com/qwertzuioppel/maths-Wiki/wiki/Computable-Numbers), does not exist in $\pmod 2$. $e$ can be reached through

$$e = \lim_{k \to \infty}{\sum_{n = 0}^{k}{1 \over n!}}$$

But after $2!$, every denominator in this infinite sum is congruent to $0$ $\pmod 2$. Therefore, $e$ is not defined $\pmod 2$. But doing the calculation anyways results in changing modulus to $\pmod 1$, where there's only 1 defined number, $0$.

Thus the same argument as in $\pmod 1$ can be made: $a \not\in \lbrace 0, 1 \rbrace \pmod 1 \implies a \not\in \mathbb{K}$ where $\mathbb{K}$ is the set of computable numbers. 

</details>

<details>

<summary>See also</summary>

* [Modular arithmetic](https://github.com/qwertzuioppel/maths-Wiki/wiki/Modular-arithmetic)
* [Mod 1](https://github.com/qwertzuioppel/maths-Wiki/wiki/mod-1)
* [Computable numbers](https://github.com/qwertzuioppel/maths-Wiki/wiki/Computable-Numbers)

</details>

<details>

<summary>Sources</summary>

* [Indeterminate forms](https://en.wikipedia.org/wiki/Indeterminate_form)(wikipedia.org)
* [Computable numbers](https://mathvoices.ams.org/featurecolumn/2021/12/01/alan-turing-computable-numbers/)(mathvoices.ams.org)

</details>
