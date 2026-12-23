A **sequence** is a list of things taken in a **certain order**. Distinguishing between sequences and sets means using brackets instead of braces. <u>The order matters, and so do repeat occurrences of elements.</u>

## Tuples

Finite sequences are called **tuples**. With $k$ elements, a sequence is called a $k$**-tuple**, where the number $k$ is called the **length** of the tuple. A 2-tuple is called an **ordered pair**.

Two tuples are equal if they have the same length and their corresponding elements are the same. E.g.:

$$
(x_1, x_2, x_3, \ldots, x_n) = (y_1, y_2, y_3, \ldots, y_k) \quad\text{ where both are the same length}
$$

Here:

- $n = k$
- $x_n = y_k$
- $x_1 = y_1$, $x_2 = y_2$, etc.

## Cartesian product of sets

The **Cartesian product** of sets $A$ and $B$ is a set that consists of those ordered pairs $(x, y)$ where $x \in A$ and $y \in B$:

$$
A \times B = \{(x,y)\ |\ x \in A \text{ and } y \in B\}
$$

E.g. let $A = {1,2}$ and $B = {a,b,c}$:

$$
A \times B = \{(1,a), (2,a), (1,b), (2,b), (1,c), (2,c)\}
$$

## Relations

A **(binary) relation** between sets $A$ and $B$ is any subset $R$ of the Cartesian product $A \times B$. The notation $aRb$ or $R(a,b)$ denotes that $(a,b) \in R$ and say that $a$ is $R$-related to $b$. If $(a,b) \notin R$, we write $a \not R b$ or $\neg R(a,b)$.

E.g. let $P$ be the set of all people and $C$ be the set of football clubs in the English Premier League. The relation $\text{Fan\_of}$ can be defined as:

$$
\text{Fan\_of} = \{(x,y) \in P \times C\ |\ x \text{ is a fan of } y\}
$$

If one is a fan of MU but not Arsenal, these facts can be written as follows:

$$
\begin{align}

(\text{Person1, MU}) \in \text{Fan\_of} \quad &\text{but} \quad (\text{Person1, Arsenal}) \notin \text{Fan\_of}\\\\

\text{Person1 Fan\_of MU} \quad &\text{and} \quad \text{Person1 } \cancel{\text{Fan\_of}} \text{ Arsenal}

\end{align}
$$

A relation from a set $A$ to itself is called a **relation on** $A$.

- A relation on a set $A$ is a subset of $A \times A$ - i.e. $R \subseteq A \times A$.
- A relation on a set $A$ is a set consisting of some ordered pairs of elements from $A$.

E.g. let $A$ be the set of all people in a class.

$$
\begin{align}

&R_1 = \{(u,v) \in A \times A\ |\ u \text{ likes } v\}\\
&R_2 = \{(u,v) \in A \times A\ |\ u \text{ is taller than } v\}

\end{align}
$$

A subset is a relation on the power set $P(S)$ of any set $S$. E.g.

$$
\begin{align}

\subseteq _S\ &=\ \{(A,B) \in P(S) \times P(S)\ |\ A \text{ is a subset of } B\} \\
              &=\ \{(A,B)\ |\ A,B \subseteq S, A \subseteq B\}

\end{align}
$$

### Properties of relations

#### Reflexive

A relation $R$ on a set $A$ is called **reflexive** if $(a,a) \in R$ for every element $a \in A$. I.e. every single element in $A$ must be present as a pair of duplicates in $R$.

- E.g. $\{(1,1), (1,2), (3,1), (2,2), (3,3)\}$ is reflexive on $\{1,2,3\}$
- ... but $\{(1,1), (1,2), (3,1), (3,3)\}$ isn't reflexive on it because $(2,2)$ is missing.

A relation $R$ on a set $A$ is called **irreflexive** if $(a,a) \notin R$ for every element $a \in A$.

- E.g. $\{(1,2), (3,1)\}$ is irreflexive on $\{1,2,3\}$. <u>Irreflexive is NOT the same as "not reflexive".</u> Irreflexive is a stricter condition whereby **not a single element in** $A$ **has a pair of duplicates in** $R$.

#### Symmetric

A relation $R$ on a set $A$ is called **symmetric** if for all elements $a,b \in A$, $(b,a) \in R$ whenever $(a,b) \in R$. I.e. every pair in a set has its reverse also present in the set.

- E.g. $\{(1,1), (1,2), (2,1), (2,2), (1,3), (3,1), (3,3)\}$ on $\{1,2,3\}$. but $\{(1,1), (1,2), (2,2), (1,3), (3,1), (3,3)\}$ isn't because $(2,1)$ is missing.

A relation $R$ on a set $A$ is called **antisymmetric** if $(a,b)$ and $(b,a)$ cannot be both in $R$ unless $a=b$.

- E.g. It's only possible for both $a \leq b$ and $a \geq b$ to be true if $a=b$. <u>Antisymmetric is NOT the opposite of symmetric.</u>

#### Transitive

A relation $R$ on a set $A$ is called **transitive** if the following statement holds for all elements $a,b,c \in A$: if both $(a,b) \in R$ and $(b,c) \in R$ then $(a,c) \in R$. I.e. if the first element connects to the second and the second connects to the third, it follows that the first has a direct connection to the third.

- E.g. If Alice is taller than Bob and Bob is taller then Charlie then Alice is taller than Charlie.
- E.g. $\{(1,2), (2,3), (1,3)\}$ is transitive but $\{(1,2), (2,3)\}$ isn't.

The **transitive closure** of $R$ is the smallest transitive relation on $A$ containing $R$ - i.e. it's just $R$ but adds all the missing statements required to make $R$ transitive. This is denoted as $R^*$. If $R$ is already transitive, then $R = R^*$.

The transitive closure can be computed using **Warshall's algorithm**:

1. Given a relation $R$ on a set $A$ with $n$ elements, we begin with its $n \times n$ matrix $M_0$.
2. There are $n$ rounds. In each round, we turn the previous matrix into a new matrix. $M_n$ is $R^*$.
3. There are two rules: a 1 is never changed to a 0; and some 0s turn into 1s.
4. In each round, you consider the $n$th column and row. Where 1s in the row and column meet across from the column and down from the row, you write a 1.

#### Equivalence relations

A relation $R$ on a set $A$ is called an **equivalence relation** if it is reflexive, symmetric and transitive all at once.

#### Partial orders

A relation $R$ on a set $A$ is called a **partial order** if it is reflexive, antisymmetric and transitive. These can be represented on a **Hasse diagram** - a graph of the relation, but:

1. Without loops.
2. Without arrow heads.
3. Rearranged such that all arrows "point" from a lower position upwards.
4. Indicating only "one-step" arrows - i.e. not specifying transitive relationships. This is because, given that the relation is a partial order, we lose no information by abstracting elements of the graph. This gives a simplified visualisation of the relation.

#### Linear orders

A relation $R$ on a set $A$ is called a **linear order** or a **total order** if:

- $R$ is a partial order.
- For all $a,b \in A$, either $(a,b) \in R$ or $(b,a) \in R$. **NOT** both unless $a=b$. The Hasse diagram of a linear order is **always a straight line**.

## Representing relations

### Directed graphs

A **graph** consists of nodes joined by arcs. It becomes **directed** when these arcs explicitly point to other nodes. In the context of relations, nodes represent elements and arcs represent relations.

E.g. let $A = \{1,2,3,4\}$ and $R = \{(1,1), (1,2), (1,3), (1,4), (2,1), (2,2), (2,4), (3,3)\}$. The graph of $R$ would look like this:

![[Drawing 2026-10-06 15.27.30.excalidraw]]

### Matrices

**Matrices** present elements in rows and columns.

$$
\begin{array}{c|cccc}
 & 1 & 2 & 3 & 4 \\
\hline
1 & 1 & 1 & 1 & 1 \\
2 & 1 & 1 & 0 & 1 \\
3 & 0 & 0 & 1 & 0 \\
4 & 0 & 0 & 0 & 0
\end{array}
$$

... as $(\text{row, column})$.