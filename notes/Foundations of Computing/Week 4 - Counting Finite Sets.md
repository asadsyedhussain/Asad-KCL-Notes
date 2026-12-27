The size of a finite set $S$ is denoted as $|S|$. E.g. if $S=\{1,2,3\}$, we say $|S|=3$. For the empty set, $|\emptyset|=0$.
## Rules and principles
### Sum rule
The **sum rule** is defined as follows: where you have two sets with no elements in common (aka **mutually disjoint**), you can find the total number of elements by adding their sizes.

### Inclusion-exclusion principle

If two sets share items, merely adding their sizes will double count some elements. In such a situation, you must add their sizes and subtract the size of their intersection. I.e. for sets $A$ and $B$:
$$|A \cup B| = |A|+|B| - |A \cap B|$$
If you also have a third set $C$, you have to add the intersection of all three since too many elements get removed.
$$|A \cup B \cup C| = |A|+|B|+|C| + |A \cap B \cap C| - |A \cap B| - |A \cap C| - |B \cap C|$$

### Product rule

If there is a sequence of $k$ tasks such that:
- There are $n_1$ ways to do the first task.
- There are $n_2$ ways to do the second task.
- ...
- There are $n_k$ ways to do the $k$th task.
... then there are $n_1 \cdot n_2 \cdot \ldots \cdot n_k$ ways to do the whole sequence of tasks.

E.g. if $|A| = n$ and $|B| = m$ then there are $m \cdot m \cdot \ldots = m^n$ different $f: A \to B$ functions.

This rule is how we calculate the number of subsets in a power set. There are two options for each element: it's either **in** a subset or **out** of it. As such, where $n$ is the number of elements in a set $S$, $|P(S)| = 2^n$.

You can also mix the sum and product rules to count elements by:
- Breaking a problem into disjoint cases.
- Using the **product** rule to solve each case.
- Using the **sum** rule to total them up.

### The pigeonhole principle

If you have more items than boxes to put them in, at least one box has to hold more than one item. Formally, if $k \in \mathbb{N^+}$ and you have $k+1$ items to put into $k$ boxes, at least one box holds at least two items. This shows that if you map a larger set onto a smaller one, it cannot be represented by a one-to-one function.

The **generalised pigeonhole principle** states that if you have $n$ items and $k$ boxes, at least one box will contain at least the ceiling of $\lceil{\frac{n}{k}}\rceil$.

## Ways of selecting items

Let's say you have three objects A, B and C. There are four different ways you can figure out the number of ways you can pick two of these objects:

|                       | Order matters: permutations              | Order doesn't matter: combinations |
| --------------------- | ---------------------------------------- | ---------------------------------- |
| Repetition allowed    | AA, AB, AC,<br>BA, BB, BC,<br>CA, CB, CC | AA, AB, AC,<br>BB, BC,<br>CC       |
| Repetition disallowed | AB, AC,<br>BA, BC,<br>CA, CB             | AB, AC, BC                         |

|                       | Order matters: permutations | Order doesn't matter: combinations |
| --------------------- | --------------------------- | ---------------------------------- |
| Repetition allowed    | $n^k$                       | $\binom{k+n-1}{k}$                 |
| Repetition disallowed | $\frac{n!}{(n-k)!}$         | $\binom{n}{k}$                     |
- Order in this case refers to the reverse of a pair of objects counting or not counting as the initial pair - e.g. does it matter that AB and BA are in the same set?
- Repetition in this case refers to to the same object being chosen twice - e.g. AA, BB and CC.

**Choose numbers** (found from $_nC_k$) are known as **binomial coefficients**. They can be found using a calculator or using the following formula:
$$\binom{n}{k} = \frac{n!}{k!(n-k)!}$$
The numbers can be represented in **Pascal's triangle** using **Pascal's identity**, which derives numbers using $\binom{n+1}{k}  = \binom{n}{k-1} + \binom{n}{k}$:

***(Insert drawing of Pascal's triangle)***