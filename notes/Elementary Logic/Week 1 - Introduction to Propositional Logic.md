## Intro

Statements in propositional logic are constructed following some basic rules. The formal language statements that obey these construction rules are called **well-formulated formulas** (aka "wffs").

This is to express formally complex statements in English. The simplest kind of such statements are known as **propositions**, also called **atomic statements**.

An **alphabet** describes the set of symbols used to construct propositional logic. It contains **propositions** and logical **connectives**. 
## Propositions

Propositions are statements that are either true or false, but **not** both.

The truth-value truth is associated with a true proposition, and the truth-value falsehood is associated with a false proposition. True and false are represented differently according to author:

| Author    | Truth | Falsehood |
| --------- | ----- | --------- |
| Rosen     | T     | F         |
| Hein      | true  | false     |
| Rodrigues | 1(⊤)  | 0(⊥)      |
Examples of propositions:
- **Bachelors are unmarried men.**
- **Tom shut the door.**
- **Argument A attacks argument B.**

Examples of what isn't a proposition
- **Tom, shut the door!** (This is a command, not a proposition.)
- **Tom, could you shut the door?** (This is a question, not a proposition.)

For a statement to be classified as a proposition, it must present an idea as an absolute fact so one can describe it with either "true" or "false".

However, we can have paradoxical statements like **"This sentence is false".**
- If it's true, it's false, but both can't be true.
- If it's false, it's true, but both can't be true.

## Connectives

A **connective** is an expression that is used to modify or combine statements to make a more complex one. Connectives have an associated **arity**, defined as the number of arguments they take.

A **unary** connective applies to a single statement:
- **not** (negation)

A **binary** connective applies to two statements.
- **and** (conjunction)
- **or** (disjunction)
- **if... then...** (implication)
- **... if and only if...** (equivalence)

Examples of where connectives are used properly:
- Bachelors are unmarries men **and** Tom shut the door.
- The sky is blue **and** grass is green.

An example of where a connective isn't used properly:
- Tom shut the door **not** the sky is blue. (A unary connective was applied to two propositions instead of a binary connective.)

Use of a unary connective creates a new proposition. So while the above statement is not a well-formed complex statement, it becomes proper if we prefix "not" with "and" like "Tom shut the door **and not** the sky is blue", which can be rephrased as "Tom shut the door **and** the sky is **not** blue".

The implication connective can be stated in English in a variety of ways:
- $Q$ if $P$
- $Q$ when(ever) $P$
- $P$ implies $Q$
- $Q$ follows from $P$
- $P$ only if $Q$
- $P$ is sufficient for $Q$
- a sufficient condition for $Q$ is $P$
- $Q$ is necessary for $P$
- a necessary condition for $P$ is $Q$
- $Q$ unless not $P$

## Components of the Language of Propositional Logic

To better understand a more complex statement, we can represent propositions and connectives with symbols. Symbols for propositions are arbitrary, but there are some standard symbols for connectives:

| Connective         | Symbol            |
| ------------------ | ----------------- |
| not                | $\neg$            |
| and                | $\land$           |
| or                 | $\lor$            |
| if X then Y        | $X \to Y$ |
| X only if Y        | $X \to Y$ |
| X if and only if Y | $X \iff Y$        |
There are also auxiliary symbols to make complex statements easier to understand by separating them into parts: "(" and ")".

With just $\land$, $\lor$ and $\neg$, we can make any other connectives. E.g. $P \iff Q$ can be written as $(P \lor Q) \land (P \land Q)$ and $P \to Q$ can be written as $\neg P \lor Q$.

The propositional symbols, connectives, and formation rules define a formal language. The collection of all correctly constructed statements of the language constitutes the language’s well-formed formulas.

The language of propositional logic is formally constructed from the following components:
- An infinite set of propositional symbols. Can be expanded with subscripts, e.g. $P_1$.
- The above set of logical connectives.
- The auxiliary symbols.

The set of all well-formed-formulas is defined inductively as:
- All propositional symbols are atomic formulae.
- If A is a formula then $\neg A$ is a formula.
- If A and B are formulae then so are $A \land B$, $A \lor B$ and $A \iff B$.
- Nothing else is a formula.

The precedence order of the connectives are $\neg,\land,\lor,\to,\iff$ which reduces the need to put parentheses around everything. This simplifies the following example statement:

$$
\begin{align}
(((\neg P) \land (Q \lor R)) &\to (\neg(\neg(Q \iff (\neg R))))) \\\\
\neg P \land (Q \lor R) &\to \neg \neg (Q \iff \neg R)
\end{align}
$$
The formula's structure can be visualised with a syntactical decomposition tree:
![[Drawing 2026-10-07 09.21.58.excalidraw]]
You work your way from the bottom up to resolve the output of the formula given the inputs $P$, $Q$ and $R$.

## Truth tables

The syntax of the language determines structure and representation but doesn't provide semantical meaning until interpreted.

An **interpretation** or **valuation** $v$ is a function that assigns to every propositional symbol $P$ a truth-value - i.e. $v(P) \in \{0,1\}$.
- If $v(P) = 1$ then P is said to be true under $v$.
- If $v(P) = 0$ then P is said to be false under $v$.

Truth tables list all possible combinations of truth-values to the propositional symbols of a formula before displaying the actual truth-value of the formula and its sub-formulae under each possible interpretation.

E.g. $A \land B$:

| $A$ | $B$ | $\neg A$ | $\neg B$ | $A \land B$ | $A \lor B$ | $A \to B$ | $A \iff B$ |
| --- | --- | -------- | -------- | ----------- | ---------- | ----------------- | ---------- |
| 0   | 0   | 1        | 1        | 0           | 0          | 1                 | 1          |
| 0   | 1   | 1        | 0        | 0           | 1          | 1                 | 0          |
| 1   | 0   | 0        | 1        | 0           | 1          | 0                 | 0          |
| 1   | 1   | 0        | 0        | 1           | 1          | 1                 | 1          |

## Tautologies, Contradictions and Contingencies

A **tautology** ($\top$) is a formula true under **all** interpretations. E.g. $A \lor \neg A$:

| $A$ | $\neg A$ | $A \lor \neg A$ |
| --- | -------- | --------------- |
| 0   | 1        | 1               |
| 1   | 0        | 1               |
A **contradiction** ($\bot$) is a formula false under **all** interpretations. E.g. $A \land \neg A$:

| $A$ | $\neg A$ | $A \land \neg A$ |
| --- | -------- | ---------------- |
| 0   | 1        | 0                |
| 1   | 0        | 0                |
A formula $A$ can only be a tautology if and only if $\neg A$ is a contradiction.

A **contingency** is a formula that is neither a tautology nor a contradiction.

## Logical equivalence ($\equiv$)

Two formulae $A$ and $B$ are said to be logically equivalent if they have the same truth value under **all** interpretations. I.e. "$A$ and $B$ are equivalent if and only if for every interpretation $v$, $v(A) = v(B)$ ".

E.g. $P \to Q$ and $\neg P \lor Q$ are equivalent:

| $P$ | $Q$ | $P \to Q$ | $\neg P \lor Q$ |
| --- | --- | ----------------- | --------------- |
| 0   | 0   | 1                 | 1               |
| 0   | 1   | 1                 | 1               |
| 1   | 0   | 0                 | 0               |
| 1   | 1   | 1                 | 1               |
We can also show how "$A \iff B$" is equivalent to "$(A \to B) \land (B \to A)$":

| $A$ | $B$ | $A \iff B$ | $(A \to B) \land (B \to A)$ |
| --- | --- | ---------- | --------------------------- |
| 0   | 0   | 1          | 1                           |
| 0   | 1   | 0          | 0                           |
| 1   | 0   | 0          | 0                           |
| 1   | 1   | 1          | 1                           |
