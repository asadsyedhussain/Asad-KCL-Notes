Given sets $A$ and $B$, a **function** from $A$ to $B$ is a **rule** $f$ that associates: with each element of $A$ **exactly one** element of $B$.
If $f$ is a function from $A$ to $B$ then we write:
$$f: A \to B$$
If $f$ associates $x \in A$ with $y \in B$ then we say:

* $f$ of $x$ is $y$
* $f$ maps $x$ to $y$
* the value of $f$ at $x$ is $y$
* $A$ is the **domain** of $f$
* $B$ is the **codomain** of $f$
This is mathematically written as:
$$f(x) = y$$
We can consider a function $f: A \to B$ to be a special binary relation from $A$ to $B$. There are only two rules/properties for relations that are also functions:
1. **Every** element of the domain has to be mapped somewhere in the codomain, but **not necessarily** vice versa, even if they have the same number of elements.
2. An element from the domain **cannot** be mapped to more than one element in the codomain, but it is possible for multiple elements from the domain to map to the same element of the codomain.

As an example, apply the rules to the set $H$ which represents all humans alive or dead. Here are some associations and explanations as to why they may or may not be a $H \to H$ function:

1. $f(x)$ is a parent of $x$ is **not** a function because people have two parents.
This breaks rule 2, where an element in the domain maps to two elements in the codomain.
2. $f(x)$ is the biological mother of $x$ **is** a function because every person has exactly one biological mother.
3. $f(x)$ is the oldest child of $x$ is **not** a function because some people have no children.
This breaks rule 1, where an element in the domain doesn't map to one element in the codomain.
4. $f(x)$ is the set of all children of $x$ is **not** a function because each person is associated with a **set** of people rather than one person in this scenario.
This is a type mismatch. The function would have to be redefined as $H \to P(H)$ function, where $P(H)$ is the power set of $H$.

## Describing functions

### Types of function

A function $f: A \to B$ is called:

* **One-to-one** (or **injective**) if it maps distinct elements of $A$ onto distinctive elements of $B$ - i.e. for all elements $x,y \in A$, if $x \neq y$ then $f(x) \neq f(y)$.
* **Onto** (or **surjective**) if every element $b$ in $B$ is mapped to by at least one element in $A$ - i.e. if every element $b \in B$ can be obtained as $b = f(a)$ for some $a \in A$.
* A **bijection** if it is both one-to-one and onto. Only bijective functions can possess a two-sided (also bijective) inverse function $f^{-1}: B \to A$ which means $f^{-1}(b) = a \text{ whenever } f(a) = b$. If finite sets have the same number of elements, there is always a bijection between them.

A bijection can be established in the form $f(n) = \text{[polynomial]}$. E.g. if we have a set $A$:
$$A = \{n \in \mathbb{N}\ |\ n \text{ is divisible by } 27\}$$
... the bijection between $\mathbb{N}$ and $A$ is:
$$f(n) = 27n,\ n \in \mathbb{N}\ \text{ or} \\\\ f(n) = \frac{n}{27},\ n \in A$$

For any general function $f: A \to B$, every input $a \in A$ maps to some element $f(a) \in B$. The **range** (also called the **image**) is the set of values actually reached:
$$\text{range}(f) = {f(a) \in B\ |\ a \in A}$$
In general, the range can be a **proper subset** of $B$, meaning some elements of $B$ are left untouched. A function is **onto** precisely when the range covers all of B - i.e. $\text{range}(f) = B$.

### Functions' contents

A function is a rule. Sometimes this rule can be described by a single formula. Let $A = B = \mathbb{Z}$. For every $x \in \mathbb{Z}$, let:
$$f(x) = 6x + 28$$
Then $f(2) = 40$, $f(0) = 28$, etc.

You can also describe a function by case distinction. Let $A=\mathbb{Z}$ and $B=\mathbb{R}$ with $f: A \to B$ be defined by:
$$
f(x) = \begin{cases}
2^x, \& \text{if } x \text{ is odd} \
3x^2 + x + 1, \& \text{if } x \text{ is even}
\end{cases}
$$
Then $f(4) = 53$, $f(3) = 8$, etc.

You don't need to describe a function with a formula at all in some cases:
$$
\begin{align}

\&\text{Let}  \&A = \&{E\ |\ E \text{ is a healthy African elephant.}} \
\&            \&B = \&{e\ |\ e \text{ is an elephant's ear.}}

\end{align}
$$
$$
\begin{align}

\text{For every } E \in A \text{, let } \boxed{f(E) = E \text{'s left ear}}

\end{align}
$$

A function can be visually described by either:

* Listing all of its associations.
* Drawing its graph.

### Some important functions

#### Identity function

For every set $A$, its **identity function** $\text{id}\_A: A \to A$ is defined for all $a \in A$ by:
$$\text{id}_A(a) = a$$
$\text{id}_A$ is a bijection and its inverse is itself.

#### Characteristic function

This function indicates membership of elements in a set $S$ in a given subset $A$.

Let $S$ be a set. For every subset $A \subseteq S$, its **characteristic function** $f\_A:S \to {0,1}$ for all $x \in S$ is defined by:
$$
f_A(x) = \begin{cases}
1, \& \text{if } x \in A, \
0, \& \text{if } x \notin A\
\end{cases}
$$
E.g. let $S = {\text{apples, bananas, milk, eggs, juice}}$ and $B = {\text{apples, eggs}}$:

* $f_B(\text{apples}) = 1$
* $f_B(\text{bananas}) = 0$
* $f_B(\text{milk}) = 0$
* $f_B(\text{eggs}) = 1$
* $f_B(\text{juice}) = 0$

#### Factorial function

The **factorial function** outputs the product of all integers between $1$ and the input $n$ inclusive. It can be defined recursively:
$$
\begin{align}

\text{Basis step:} \&\qquad f(0) = 1 \text{ and } f(1) = 1 \
\text{Recursive step:} \&\qquad \text{if } n > 1 \text{ then } f(n) = f(n-1) \cdot n

\end{align}
$$
We write $n!$ to represent factorials.

#### Fibonacci function

The **Fibonacci function** is a recursive function for a sequence where $a\_n = a\_{n-2} + a\_{n-1}$.
$$
\begin{align}

\text{Basis step:} &\qquad f(0) = 0 \text{ and } f(1) = 1 \\
\text{Recursive step:} &\qquad \text{if } n > 1 \text{ then } f(n) = f(n-2) + f(n-1)

\end{align}
$$
This gives a sequence $0,1,1,2,3,5,8,13,21,34,55,89,\ldots$

## Functions with multiple arguments

A standard function takes one element from a single set. When a function requires multiple inputs, its domain is defined as a **Cartesian product**. Inputs arrive as an ordered pair $(x\_1,x\_2)$, where $x_1 \in A_1$ and $x_2 \in A_2$.

Where the domain of a function $f$ is a Cartesian product $A_1 \times A_2$, we say **$f$ has arity 2**, **$f$ is a binary function** or **$f$ has 2 arguments**.

For **binary functions** (functions that take two inputs), we may also write $f(x,y) = z$ as $xfy = z$. This is known as **infix notation**.
For example, where $f$ represents the $+$ operator, $xfy = z$ can represent $4+5=9$ where $x=4$ and $y=5$.

## Tuples and sequences as functions

A tuple can be thought of as a function. Take $A = (22,14,55,1,700)$ as an example. It can be thought of as a listing of values for the function $f: {0,1,2,3,4} \to \mathbb{N}$ defined by:
$$f(0) = 22 \qquad f(1) = 14 \qquad f(2) = 55 \qquad f(3) = 1 \qquad f(4) = 700$$
Similarly, an infinite sequence of objects can also be thought of as a function. Take an infinite sequence of objects $(b\_0,b\_1,b\_2,b\_3, \ldots,b\_n,\ldots)$ from a set $S$. This sequence can be thought of as a listing of the values of the function $f: \mathbb{N} \to S$ defined by:
$$f(n) = b\_n$$

## Combining functions: composition

Let $g: A \to B$ and $f: B \to C$ be functions. The **composition** of $f$ and $g$ is the function $\underline{f \circ g: A \to C}$ defined by:
$$(f \circ g)(a) = f(g(a))$$

* The composition $f \circ g$ is **only** defined when the codomain of $g$ is equal to the domain of $f$.
* It is not necessary that $f \circ g$ and $g \circ f$ are identical.

## Countable sets

We call a set $A$ **countable** if you can list its elements in an order - first, second, third, and so on - without missing any. i.e. it is either:

* Finite.
* There is a bijection between $A$ and $\mathbb{N}$ (you can easily count by assigning indices to each element in $A$). Such a set $A$ is called **countably infinite** or **denumerable**.

Not all sets are countable. E.g. $P(\mathbb{N})$ is uncountable because there are more subsets of numbers than numbers themselves.

