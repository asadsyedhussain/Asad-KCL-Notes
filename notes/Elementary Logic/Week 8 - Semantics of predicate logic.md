## Predicate models

A **predicate model** is expressed as a 4 element tuple of the form:
$$\mathcal{M} = (D,\ \mathcal{I_P},\ \mathcal{I_F},\ \mathcal{I_C})$$
... where:
- $D$ represents a non-empty domain.
- $\mathcal{I_P}$ represents interpretation ($\mathcal{I}$) of predicates ($\mathcal{P}$).
- $\mathcal{I_F}$ represents the interpretation of functions.
- $\mathcal{I_C}$ represents the interpretation of constants.

An **interpretation** is a dictionary that maps symbols to real meanings.
A **domain** contains elements we're operating over, e.g. students in a classroom.

We can use the subscript notation as "lookup functions", which let us "search" for a tuple of something in our domain. As a notational convention, we can denote the actual subset/function/object from our domain by adding a superscript $\mathcal{I}$ to the symbol. E.g.:
$$
\begin{aligned}
\mathcal{I_P}(P) &= P^{\mathcal{I}} \\
\mathcal{I_F}(f) &= f^{\mathcal{I}} \\
\mathcal{I_C}(c) &= c^{\mathcal{I}} \\
\end{aligned}
$$
... for:
- Predicate symbols $P \in \mathcal{P}$
- Function symbols $f \in \mathcal{F}$
- Constant symbols $c \in \mathcal{C}$

Overall, everything we do in predicate logic is in a **model** - a combination of the **signature** and the **domain**, where elements of the signature are accessed via **interpretations**.

***(The following section on satisfiability and validity has been AI generated from my more waffly set of written notes for the section to be less formal and easier to grasp. Cut out ~400 words. I've verified its accuracy.)***

---
## Satisfiability and validity

A model $\mathcal{M}$ handles the **fixed** parts of our language (constants, functions, predicates). To handle **variables**, we use a **variable assignment** function:
$$V: \text{Var} \to D$$
This simply acts as a temporary lookup table mapping every variable to an object in the domain $D$. (It doesn't need to be one-to-one or onto—multiple variables can point to the exact same object.)
### Evaluating terms ($t^{\mathcal{M},V}$)

Given a model $\mathcal{M}$ and variable assignment $V$, $t^{\mathcal{M},V}$ denotes **the single object in $D$ that the term $t$ evaluates to**. We evaluate terms recursively from the inside out:
* **Variable ($t = x$):** Look it up in $V$ $\implies x^{\mathcal{M},V} = V(x)$
* **Constant ($t = a$):** Look it up in $\mathcal{M}$ $\implies a^{\mathcal{M},V} = a^{\mathcal{I}}$
* **Function ($t = f(t_1, \dots, t_n)$):** Evaluate all inner arguments first, then pass them to the actual function $f^{\mathcal{I}}$:
  $$t^{\mathcal{M},V} = f^{\mathcal{I}}(t_1^{\mathcal{M},V}, \dots, t_n^{\mathcal{M},V})$$

**Example:** Let $f^{\mathcal{I}}(x) = x^3$, $g^{\mathcal{I}}(x,y) = x+y$, $a^{\mathcal{I}} = 1$, $b^{\mathcal{I}} = 3$, and $V(x) = 7$. Evaluate $t = g(f(a), g(g(x, f(b)), x))$.

*(Note: Only $\mathcal{I}$ appears in the rules because $a, b, f, g$ are fixed in the model $\mathcal{M}$.)*

The rules state:
- $f^{\mathcal{I}}(x) = x^3$
- $g^{\mathcal{I}}(x,y) = x+y$
- $a^{\mathcal{I}} = 1$
- $b^{\mathcal{I}} = 3$
- $x = 7$
Thus with what's barely GCSE maths (simple substitution), we can evaluate:
$$
\begin{aligned}
t^{\mathcal{M},V} &= g^{\mathcal{I}}\big(f^{\mathcal{I}}(a^{\mathcal{I}}), \; g^{\mathcal{I}}(g^{\mathcal{I}}(V(x), f^{\mathcal{I}}(b^{\mathcal{I}})), V(x))\big) \\
  &= f^{\mathcal{I}}(1) + 7 + f^{\mathcal{I}}(3) + 7 \\
  &= 1^3 + 3^3 + 14 \\
  &= 1 + 27 + 14 \\
  &= \mathbf{42}
\end{aligned}
$$
### Truth and satisfiability ($\mathcal{M}, V \vDash F$)

We write $\mathcal{M}, V \vDash F$ to mean **"Formula $F$ is true in model $\mathcal{M}$ under variable assignment $V$."** We check truth from the smallest building blocks upward:
#### 1. Atomic formulae (the base cases)

First evaluate every term into an object in $D$, then check the relation:
* **Equality ($t_1 = t_2$):** Do both terms point to the exact same object in $D$?$$\mathcal{M},V \vDash t_1 = t_2 \iff t_1^{\mathcal{M},V} = t_2^{\mathcal{M},V}$$
* **Predicate ($P(t_1, \dots, t_n)$):** Does the resulting tuple of objects belong to the relation set $P^{\mathcal{I}}$? $$\mathcal{M},V \vDash P(t_1, \dots, t_n) \iff (t_1^{\mathcal{M},V}, \dots, t_n^{\mathcal{M},V}) \in P^{\mathcal{I}}$$
#### 2. Boolean Combinations

Once atomic formulae evaluate to True or False, connectives work identically to propositional truth tables:
$$
\begin{aligned}
\mathcal{M},V \vDash \neg F \quad &\iff \quad \mathcal{M},V \not\vDash F \\
\mathcal{M},V \vDash (F \land G) \quad &\iff \quad \mathcal{M},V \vDash F \text{ and } \mathcal{M},V \vDash G \\
\mathcal{M},V \vDash (F \lor G) \quad &\iff \quad \mathcal{M},V \vDash F \text{ or } \mathcal{M},V \vDash G \\
\mathcal{M},V \vDash (F \to G) \quad &\iff \quad \mathcal{M},V \not\vDash F \text{ or } \mathcal{M},V \vDash G
\end{aligned}
$$
These formulae recursively break a big compound formula down into smaller sub-formulae that we can check easier.
#### 3. Quantifiers

To evaluate $\forall x$ or $\exists x$, we temporarily override $x$ in our variable assignment with elements $a \in D$ (written $V_{[x \mapsto a]}$, meaning "keep $V$ identical everywhere else, just force $x = a$"):
$$
\begin{aligned}
\mathcal{M}, V \vDash \forall x\ F \quad &\iff \quad \mathcal{M}, V_{[x \mapsto a]} \vDash F \quad \text{for every } a \in D \\
\mathcal{M}, V \vDash \exists x\ F \quad &\iff \quad \mathcal{M}, V_{[x \mapsto a]} \vDash F \quad \text{for at least one } a \in D
\end{aligned}
$$
### Satisfiability vs validity

* **Satisfiable:** There exists **at least one** model $\mathcal{M}$ and variable assignment $V$ that makes the formula true (i.e., it is not self-contradictory).
* **Valid (Tautology):** The formula is true in **every** possible model $\mathcal{M}$ and variable assignment $V$ - its truth comes purely from its logical structure, regardless of what world you plug in.

---

## Logical equivalence

Given two formulae of predicate logic $F$ and $G$, we say that $G$ is a **logical consequence** of $F$ if $G$ is true in any model under any variable assignment that makes $F$ true.

The same formulae may be described as **logically equivalent** if they are satisfied in exactly the same models and variable assignments.

i.e.:
$$
\begin{aligned}

F \vDash G \quad &\iff \quad M,V \vDash G \text{ whenever } M,V \vDash F \\
F \equiv G \quad &\iff \quad F \vDash G \text{ and } G \vDash F

\end{aligned}
$$
### Negations and quantifiers

Both quantifiers can be interchanged with negations. However, when we do so, the quantifier is switched to the other - i.e. $\forall$ to $\exists$ and vice versa:
$$\neg \forall x\ P(x) \quad \equiv \quad \exists x\ \neg P(x)$$
E.g. it means the same thing to say "**It is NOT true** that everyone passed the exam" as "There is at least one person who **did NOT pass the exam**".
### Conjunctions and quantifiers

As a general rule, universal quantifiers work well with conjunctions - i.e. it works both ways:
$$\forall x (P(x) \land Q(x)) \quad \equiv \quad (\forall x P(x) \land \forall x\ Q(x))$$
However, we only get a logical consequence in one direction when using existential quantifiers:
$$\exists x\ (P(x) \land Q(x)) \quad \vDash \quad (\exists x\ P(x) \land \exists x\ Q(x))$$
### Disjunctions and quantifiers

Conversely, as a general rule, existential quantifiers work well with disjunctions:
$$\exists x(P(x) \lor Q(x)) \quad \equiv \quad (\exists x\ P(x) \lor \exists x\ Q(x))$$
However, we only get a logical consequence in one direction when using universal quantifiers:
$$(\forall x\ P(x) \lor \forall x\ Q(x)) \quad \vDash \quad \forall x(P(x) \lor Q(x))$$
### Quantifiers and quantifiers

In general, we cannot swap the order of quantifiers without changing the meaning. Consider:
$$\forall x \exists y\ \text{Friends}(x,y) \quad \not\equiv \quad \exists y \forall x\ \text{Friends}(x,y)$$
The left says "Everyone has a friend", whereas the right says "There is someone that everyone is friends with".

The only exceptions are where the quantifiers are equal:
$$
\begin{aligned}

\forall x \forall y\ \text{Friends}(x,y) \quad &\equiv \quad \forall y \forall x\ \text{Friends}(x,y) \\
\exists x \exists y\ \text{Friends}(x,y) \quad &\equiv \quad \exists y \exists x\ \text{Friends}(x,y)

\end{aligned}
$$
## Prenex normal form

A use of logical equivalences is to use them as "rewrite rules" to define a new syntactic normal form, similar to the role of CNF and DNF in propositional logic.

A predicate formula is said to be in **prenex normal form** (PNF) if it is of the form:
$$\underbrace{Q_1 x_1 \, Q_2 x_2 \dots Q_k x_k}_{\text{1. The Prefix (All Quantifiers)}} \;\; \underbrace{F(x_1, \dots, x_k)}_{\text{2. The Matrix (Zero Quantifiers)}}$$

You'd have a messy predicate formula with quantifiers deep within brackets, behind negations or scattered across implications, a bit like:
$$\neg \forall x\ P(x) \to \exists y\ Q(x,y)$$
**Prenex normal form** simply reorganises this formula into two clean, separate halves without changing its meaning.

### 1 - The prefix

Every single quantifier is pulled out to the far left, lined up in a row before the rest of the formula begins. Each $Q_i$ is either a $\forall$ or $\exists$, and can appear in any order or length - even zero quantifiers if the formula had none to begin with.

Every quantifier at the front must bind a unique variable name - e.g. you can't have both $\forall x$ and $\exists x$ in the same prefix. If a variable name was reused in two separate sub-formulae, you just rename one of them. You'd think this can't be done, but look at this example:
$$(\forall x\ P(x)) \land (\exists x\ Q(x))$$
The instances of $x$ on the left and right hand sides of this formula are completely separate from each other. You could rewrite it as:
$$(\forall x\ P(x)) \land (\exists y\ Q(y))$$
... and it would mean exactly the same thing. It's like having two separate `for i in range(10)` iterative loops in a program. Just remember to **only** rename within that quantifier's own scope and ensure you select a "fresh" variable name.
### 2 - The Matrix

Everything to the right of the quantifier prefix must be fully quantifier free, meaning it only contains:
- Predicates.
- Variables.
- Constants.
- Function symbols.
- Normal propositional connectives ($\neg, \land, \lor, \to$).
### Conversion into PNF

Steps:
1. Eliminate implications ($\to$ and $\iff$) such that you only have $\neg$, $\land$ and $\lor$ remaining.
2. Push negations inward such that $\neg$ only sits in front of atomic predicates. E.g.: $$\begin{aligned} \neg (A \land B) &\equiv \neg A \lor \neg B \\ \neg \forall x \, A &\equiv \exists x \, \neg A \end{aligned}$$
3. Standardise variables - i.e. make sure no two quantifiers share the same variable name, nor with any free variables (e.g. $x$ in $\neg \forall x\ P(x) \to \exists y\ Q(x,y)$ as it appears in $Q(x,y)$ without a quantifier), by renaming where necessary. See above at the end of "**1 - The Prefix**".
4. Pull quantifiers out to the front using the rules under "**Logical equivalence**" above and the following rules: $$
   \begin{aligned}
   
   (\forall x\ F) \land G &\equiv \forall x (F \land G) \quad \text{... and same for } \exists \\
   (\forall x\ F) \lor G &\equiv \forall x (F \lor G) \quad \text{... and same for } \exists \\
   
   \end{aligned}
   $$