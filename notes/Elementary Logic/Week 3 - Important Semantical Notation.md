## Complete sets of connectives

A set of connectives is called **complete/adequate** if every formula of propositional logic is equivalent to a formula using only connectives from this set. E.g:
- Since every formula has a DNF, the set of connectives $\{\neg, \land, \lor\}$ is **complete**.
- From the De Morgan's laws, both sets of connectives $\{\land, \neg\}$ and $\{\lor, \neg\}$  are **complete**.

We can show that a given set of connectives is complete by expressing it in terms of a known complete set of connectives. E.g. the set $\{\neg, \to\}$ is complete because $P \lor Q \equiv \neg P \to Q$

No singleton set from the standard set of connectives is complete. However, the non-standard sets containing the **Sheffer stroke** $\{|\}$ and Pierce's arrow $\{\downarrow\}$ are complete.

## Truth functions

A **truth function** is a function whose arguments can only take true/false and return either true/false. Formally defined as:
$$f: \{0,1\}^n \mapsto \{0,1\}$$
## Substitution

### Uniform substitution

**Uniform substitution** is the process of creating a new formula by simultaneously replacing every occurrence of specified propositional variables with other formulae. A $/$ symbol denotes replacement of the variable on the left with the formula on the right.

E.g. let $W,H_1,H_2, \ldots , H_n$ be formulae and $P_1,P_2, \ldots , P_n$ be propositional variables. The following formula denotes the formula obtained by **simultaneously** replacing:
- All occurrences of $P_1$ in $W$ with $H_1$.
- All occurrences of $P_2$ in $W$ with $H_2$.
etc:
$$W(P_1/H_1, P_2/H_2, \ldots , P_n/H_n)$$

E.g. let $W = P \to (Q \to P)$. Then:
$$
\begin{align}

\text{The formula} &\qquad W(P/\neg P \lor R, Q/\neg P) \\
\text{becomes} &\qquad \neg P \lor R \to (\neg P \to \neg P \lor R)

\end{align}
$$
We say that the output formula is a **substitution instance** of the original formula $W$.

Uniform substitution can expand formulae into more complex ones and help in simplifying larger ones for logical examination. However, the resultant formulae won't necessarily be equivalent - e.g. preserved tautologies will be equivalent, but if the original formula was a contingency then the resultant formula may not be equivalent.

## Quine's method

For any formula $W$ and propositional variable $P$:
- $W$ is a tautology iff $W(P/0)$ and $W(P/1)$ are tautologies.
- $W$ is a contradiction iff $W(P/0)$ and $W(P/1)$ are contradictions.

Quine's method can be described graphically with a binary tree. Method:
1. Start with $W$ as the root of the tree.
2. Pick any leaf node $n$ that isn't resolved to either 0 or 1. If every leaf is a 0 or a 1 then you're done.
3. Choose a propositional variable in $n$ - say, $P$. Let the left child of the node $n$ be $n(P/1)$ and let its right child be $n(P/0)$. Resolve and make a new formula at each leaf.
4. Repeat from step 2.
When no propositional symbols remain:
- If all of the leaves are true, $W$ is a tautology.
- If all of the leaves are false, $W$ is a contradiction.
- Otherwise $W$ is a contingency.

***(Insert drawn example here of $P \to Q \land P$)***

## Satisfiability

A formula $F$ is satisfiable if there is at least one interpretation $v$ that makes $F$ true. In such cases, we say that **$\mathbf{v}$ satisfies $\mathbf{F}$**.

A set of propositional formulae $S$ is **satisfiable/consistent** if there is an interpretation $v$ satisfying **every** formula in $S$. E.g.:
$$
\begin{align}

\text{Let} \quad & A_1 = P \to Q \\
                 & A_2 = Q \to R \\
                 & A_3 = R \to P \\\\

\text{Let} \quad & S = {A_1,A_2,A_3}

\end{align}
$$
It is only the case that all formulae in $S$ are true when $P$, $Q$ and $R$ are all either 1 or 0. This can be seen in a truth table. As such, $S$ is satisfiable since $v_0$ and $v_7$ satisfy every formula.

### Models

A **model** is an interpretation that makes a formula (or a set of formulae) true. We denote the fact that $v$ is a model of $A$ by $\boxed{v \models A}$. In the above example, we can say $v_0 \models A_1$, as can $v_1, v_2,v_3,v_6$ and $v_7$ but not $v_4$ and $v_5$.

$\text{mod}(A)$ denotes the set of all models of the formula $A$. The same symbol is used to denote the set of models of a set of formulae $S$. In the above example under "Satisfiability", we have that $\text{mod}(A) = \{v_0,v_7\}$.

## Logical consequence and arguments

An **argument** is a sequence of statements (premises or hypotheses) which are intended to provide **support**, **justification** or **evidence** for the truth of another statement (the **conclusion**). In the following argument:

$$
\begin{align}

&A_1\\
&A_2\\
&A_3\\
&...\\
&A_n\\
&\hline\\
&B
\end{align}
$$
$A_1, \ldots , A_n$ are premises and $B$ is the conclusion. It can be read as:
- $\boxed{A_1, \ldots , A_n, \text{ therefore } B}$.
- $B$ is a logical consequence of $A_1, \ldots , A_n$.
- $A_1, \ldots , A_n \models B$
- The argument $A_1, \ldots , A_n \models B$ is valid.
- $B$ is **semantically entailed** (or **implied**) by $A_1, \ldots , A_n$.
- $B$ is a valid consequence of $A_1, \ldots , A_n$.

The "model" symbol "$\models$" describes **semantic entailment** or **logical consequence**. It states that the formula on the right hand side is the consequence of a set of premises on the left.

In a **valid** argument, we say:
- Informally that the conclusion $B$ "follows" from the set of premises $A_1, \ldots , A_n$.
- Formally that the formula $B$ is a logical consequence of the set of formulae $\{A_1, \ldots , A_n\}$. In symbols: $$\{A_1, \ldots , A_n\} \models B$$ if the following implication holds for every interpretation $v$: $$\text{If } v(A_i) = 1, \text{ for all } 1 \leq i \leq n, \text{ then } v(B) = 1$$
Therefore, to show that a conclusion is **not** a valid consequence of a set of premises, it is sufficient to find an interpretation $v$ that satisfies all of the premises but does not satisfy the conclusion. This is called a **counterexample**.

Here's an example of an argument showing a proof by contradiction:

$$
\begin{align}

&\text{Let } I \text{ denote the set of all interpretations.} \\
&\text{Let } S = {A_1,A_2, \ldots , A_n} \\\\

&\text{We have that} \\
&S \models B \text{\textbf{ iff }} \text{mod}(S) \subseteq \text{mod}(B) \\\\

&\text{Since } \text{mod}(\neg B) = I - \text{mod}(B) \text{, then} \\
&\text{mod}(B) \cap \text{mod}(\neg B) = \emptyset \\\\

&\text{Therefore, if } S \models B \text{, then } \text{mod}(S) \cap \text{mod}(\neg B) = \emptyset \text{ and} \\
&\text{hence } S \cup \{\neg B\} \text{ is \textbf{\underline{unsatisfiable.}}}

\end{align}
$$
We say $A_1, \ldots , A_n \models B$ **iff**:
- $A_1 \land \ldots \land A_n \to B$ is a **tautology**.
- $A_1 \land \ldots \land A_n \land \neg B$ is a **contradiction**.
- The set $\{A_1, \ldots , A_n, \neg B\}$ is **unsatisfiable**.

## Special cases

### Unsatisfiable premises

Any conclusion can follow from an unsatisfiable set of premises. As an example, take the following argument:

> If Jack takes a holiday then Paul will be happy and he will not cry.
> Jack will take a holiday and if Paul is happy he will cry.
> Therefore Jack will take a holiday

We can formalise it as:

$$
\begin{align}

\text{Let} \qquad & J = \text{Jack will take a holiday} \\
                    & P = \text{Paul will be happy} \\
                    & C = \text{Paul will cry}

\end{align}
$$
$$J \to (P \land \neg C),\ J \land (P \to C) \models J$$

However, since the statements $J$, $P$ and $C$ are unsatisfiable, the argument would hold true regardless of whichever of the three becomes the conclusion. I.e. all 3 of the following hold true:
$$
\begin{align}

J \to (P \land \neg C),\ J \land (P \to C) &\models J \\
J \to (P \land \neg C),\ J \land (P \to C) &\models P \\
J \to (P \land \neg C),\ J \land (P \to C) &\models C \\

\end{align}
$$

### Tautological conclusions

Tautologies are always true. Hence, if $A$ is a tautology then $\text{mod}(A) = I$. This fact has two immediate effects:
1. A tautology is a logical consequence of any set of formulae.
2. A tautology is a logical consequence of the **empty** set of formulae. (This is special case of 1.)
Any interpretation satisfies all of the formulae in $\emptyset$ because it doesn't have any. Thus $\text{mod}(\emptyset) = I$.

## Invalid arguments

An argument $A_1, \ldots , A_n \models B$ that is **not** valid is said to be **invalid** and denoted by $A_1, \ldots , A_n \not\models B$. By definition, if the argument is invalid, there exists an interpretation such that:
$$v(A_i) = 1 \text{ for all } 1 \leq i \leq n \text{, but } v(B) = 0$$
In order to show that a conclusion does **not** follow from a set of premises, we must find an interpretation that:
- Satisfies **all** of the premises.
- Does **not** satisfy the conclusion.
This particular interpretation is called a **counter-model**.