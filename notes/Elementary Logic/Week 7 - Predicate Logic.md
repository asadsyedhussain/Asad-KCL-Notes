## The issue with propositional logic

Propositional logic fails to capture some aspects of human reasoning that we would like to represent. Let's say we had the following three propositions in an argument:
$$
\begin{align}

P &\qquad \text{Alice is friends with Bob.} \\
Q &\qquad \text{All of Alice's friends study logic.} \\
\hline
R &\qquad \text{Bob studies logic}

\end{align}
$$
We would be tempted to say that this holds with propositional logic. However, it would need a third premise $P \to Q$ to hold logically. And if Alice gets new friends, a new premise like this would have to be made for each. This is because each premise is atomic - a solid block that is either true or false.

An argument similar to above is as follows:
$$
\begin{align}

P &\qquad \text{Grass is green.} \\
Q &\qquad \text{It rains in London.} \\
\hline
R &\qquad \text{Penguins can fly.}

\end{align}
$$
Overall, with propositional logic, you cannot deduce conclusion $R$ purely from $P$ and $Q$.

**Predicate logic** allows us to decompose propositions down into smaller, non-propositional component parts.

## Components of predicate logic
### Constants symbols

A **constant** is a label that we use to denote any individual or object such as people, animals, objects, etc.

The individual is **not** synonymous with their label. One may be known by more than one label. E.g. Bob may also be known as Robert to other people, despite being the same person.

E.g. let's say we're trying to find a hacker and the suspect is Bob. 
- "Hacker" and "Bob" are two separate labels.
- You might reach the logical conclusion that Bob is the hacker - i.e. $\text{hacker} = \text{Bob}$.
- If an individual was synonymous with their label, this would be an impossible conclusion.
- In fact, you wouldn't even be able to logically find the hacker's identity given *any* suspect, since you wouldn't even be able to draft a hypothesis in the form $a=b$.
### Predicate symbols

A **predicate** is any property or relationship about individual objects, such as "studies logic", "is friends with" and "is a cat". We typically denote these with uppercase symbols.

Each predicate symbol can be written with one or more parameters - e.g. $P(a)$, $Q(a,b,c)$. The number of expected parameters is called the **arity**:
- **Unary** predicate symbols have an arity of 1.
- **Binary** predicate symbols have an arity of 2.
- **Ternary** predicate symbols have an arity of 3.
- **$\mathbf{n}$-ary** predicate symbols have an arity of $n$.

### Variables

A **variable** is just a non-specified individual. It's similar to how you can declare a field in a Java class without assigning a value to it:

```Java
public class MyClass
{
	private int x;
	// ...
}
```

We typically use lowercase letters towards the end of the alphabet to denote variables, sometimes with additional subscripts - e.g. $x, y, x_1, z, y_1, v$.
### Quantifiers

A **quantifier** is a scope - i.e. something that tells us how many objects in our world satisfy the statement. Strictly speaking, you only use one variable per quantifier.

There are two main ones:
- The **existential quantifier** ("There exists"), $\exists x$, $\exists x,y$
- The **universal quantifier** ("For all without exception"), $\forall x$, $\forall x,y$

A quantifier is paired with a predicate symbol like this:
$$
\begin{align}

&\text{Let } L(x) \text{ mean "} x \text{ studies logic".} \\
&\exists x\ L(x) \text{ means "Someone studies logic".}

\end{align}
$$

You must be careful mixing quantifiers in order:
$$
\begin{align}

&\text{Let } L(x,y) \text{ mean "} x \text{ loves } y \text{"}\\\\
&\forall x \exists y\ L(x,y) \text{ means "Everyone loves someone".} \\
&\exists x \forall y\ L(x,y) \text{ means "There is someone who everyone loves".}

\end{align}
$$

### Functions

A **function** maps from individual objects (or tuples of objects) to other objects. A function's symbol is usually a lowercase letter from the middle of the alphabet, like $f$ and $g$, or words starting with a lowercase symbol, like "friends".

Like predicate symbols, each function symbol can be written with one or more parameters, written as $f(a)$ or $g(a,b)$. The number of expected parameters in a function symbol is known as the **arity**, similar with predicate symbols.

With binary functions, the function symbol usually appears in the middle of the parameters, similar to how addition and multiplication are written. This is known as **infix notation**, as compared to **prefix notation** where the function symbol appears at the front.

With the introduction of function symbols, it is now more apparent that there are many ways to refer to the same individual objects. We can name them explicitly by a/multiple constant symbol(s), variables, or by their relation to other objects/individuals using function symbols. The "$=$" symbol is a predicate symbol for **equality**, describing two labels that refer to the same object/individual.
## Well-formed formulae of predicate logic
### Signatures

To define a wff, we first need to specify the language we will be working with. This is done by specifying a **signature**, which is analogous to a **vocabulary** for propositional logic. It lists:
- Symbols permitted to use in a given context.
- Logical symbols.
- Punctuation.
- Symbols that are allowed to appear in any wff.

Signatures are written like this:
$$\sigma = (\mathcal{P}, \mathcal{F}, \mathcal{C})$$
... where:
- $\mathcal{P}$ is a (possibly empty) set of **predicate symbols**.
- $\mathcal{F}$ is a (possibly empty) set of **function symbols**.
- $\mathcal{C}$ is a (possibly empty) set of **constant symbols**.
Each of these sets *can* be the empty set $\emptyset$. **Remember** that a set *being* the empty set and *containing* the empty set are very different concepts, as the empty set is a set in itself.

Some examples are below.

The signature for what subjects your friend studies can be:
$$\sigma_1 = (\{\text{Friends, StudiesLogic, StudiesMaths}\}, \emptyset, \{\text{alice, bob, connie}\})$$
A breakdown:
- $\text{Friends}$ is a binary predicate that evaluates to true if two people $x$ and $y$ are friends. $\text{StudiesLogic}$ and $\text{StudiesMaths}$ are unary predicates that evaluate to true if the person $x$ studies the subject.
- There are no functions, as there is no relevant operation where you can (for instance) take two people and calculate a third.
- There are three named people we can write formulae about.
A valid wff with this signature that means "all of Alice's friends study logic":
$$\forall x\ (\text{Friends}(\text{alice, }x) \to \text{StudiesLogic}(x))$$

The signature when talking about sets can be:
  $$\sigma_2 = (\{\in, \subseteq, \supseteq\}, \{P\}, \{\emptyset\})$$
  A breakdown:
  - There are three binary relations that will tell you whether a statement about two given sets is true or false.
  - There is a function $P$ that represents the power set function, which can be executed on a set to return its power set.
  - For formulae made with this signature, you may only use variables and the empty set $\emptyset$.
A valid wff with this signature that means "the empty set is a subset of all sets":
$$\forall x\ (\emptyset \subseteq x)$$
### Constructing formulae

Once the signature is established, we can start to construct predicate formulae.

The first thing we must do is create a rule for all the ways we can refer to an object or individual with our signature. A **term** from a language $\mathcal{L}$ is any symbol that refers to an individual or object - i.e. any expression in logic that evaluates to an object rather than a true/false statement. The set of all terms can be defined inductively:

1. If $c \in C$ is a constant symbol then $c \in \text{Tm}_{\mathcal{L}}$ is a term.
   I.e. any named constant symbol from your signature is automatically a term.
   E.g. alice, bob, 0, $\emptyset$.
2. If $x \in \text{Vars}$ then $x \in \text{Tm}_{\mathcal{L}}$ is a term.
   I.e. any variable placeholder is automatically a term.
   E.g. $x,y,z$.
3. If $f \in \mathcal{F}$ is an $n$-ary function symbol and $t_1, \ldots , t_n \in \text{TM}_{\mathcal{L}}$ are terms then $f(t_1, \ldots , t_n) \in \text{Tm}_{\mathcal{L}}$ is also a term.
   I.e. if $f$ is an $n$-ary function symbol and you plug $n$ valid terms into it, the resulting expression is a brand new term.

The smallest wffs of predicate logic are called **atomic formulae**, which are analogous to the role of propositional variables in propositional logic. They are the smallest units to which we can assign a truth value. Examples of what formulae classifiy as atomic:

- If $t_1, t_2 \in \text{Tm}_{\mathcal{L}}$ are terms then you can make an atomic formula:  $$t_1 = t_2$$
- If $P \in \mathcal{P}$ is an $n$-ary predicate symbol and $t_1, \ldots , t_n \in \text{Tm}_{\mathcal{L}}$ are terms then you can make an atomic formula: $$P(t_1, \ldots , t_n)$$
Once you have atomic formulae, you can construct larger wffs inductively in the same way we do for propositional logic. A wff of predicate logic is defined by the following rules:
- Every atomic formula is a wff.
- If $F$ and $G$ are wffs then so are each of: $$\neg F \quad \neg G \quad (F \land G) \quad (F \lor G) \quad (F \to G) \quad (G \to F) \quad (F \iff G)$$
- If $F$ is a wff and $x \in \text{Vars}$ is a variable then $\forall x\ F$ and $\exists x\ F$ are wffs.
- **Nothing else** is a wff.