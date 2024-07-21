The natural numbers $\mathbb N$ is the set of non-negative integers or the set of positive integers. $\mathbb{N}_0$ is used to specify the inclusion of $0$, $\mathbb{N}^+$ is used to specify the exclusion of $0$.

The natural numbers are closed under addition and multiplication. $a \cdot b \in \mathbb N$ for all $a$ and $b$ in $\mathbb N$ aswell as $a + b \in \mathbb N$ for all $a$ and $b$ in $\mathbb N$. This is regardless of including $0$ or not, in fact, one could remove the first $n$ natural numbers and still have the remaining set to be closed under addition and multiplication. The multiplicative identity is $1$, the additive identity is $0$.

<details>

<summary>Defining $\mathbb{N}$ from set theory</summary>

$0$ is defined as the empty set $\lbrace \rbrace$.

The successor function $S(n)$ is defined as $n \cup \lbrace n \rbrace$.

The finite cardinality $|M|$ is defined to be the natural number $n$ such that

I. $$M = \lbrace \rbrace \implies |M| = 0$$

II. $$\exists x\ (x \in M) \implies |M| = S(M \setminus {x})

By induction: any finite $M$ has a natural number $n$ denoting it's size.

By the axiom of infinity, there exists an infinite set 

$$\exists I\ (\exists o\ (o\in I\ \land \ \lnot \exists n\ \ n\in o)\ \land \ \forall x\ (x\in I\Rightarrow \exists y\ (y\in I\ \land \ \forall a\ (a\in y\Leftrightarrow (a\in x\ \lor \ a=x)))) $$

Very practically, the constructed set is equivalent to the set of all natural numbers. Actually, the set given by the axiom of infinity can be interpreted as the natural cardinal $\aleph_0$.

Addition is defined like so:

$$0 + a = a$$

$$S(a + b) = S(a) + b$$

</details>

<details>

<summary>See also</summary>

</details>

<details>

<summary>Sources</summary>

</details>