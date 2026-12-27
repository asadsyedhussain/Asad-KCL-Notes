## General notions

We start with a simple set of rules that is **complete** (the "basic rules"). Since the rules will either eliminate or introduce a connective, our **proof system** will have a pair of rules for each connective of the language. Where $\Theta$ is a connective:
- $\Theta I$ will designate the connective's **introduction rule**.
- $\Theta E$ will designate the connective's **elimination rule**.
E.g. $\land E$ denotes the rule that eliminates the connective "$\land$", $\land I$ denotes the rule that introduces the connective "$\land$", etc.

There are some notes about natural deduction:
- Only premises and derived conclusions are allowed.
- The rules have to be used **exactly** as they are given. Equivalences **cannot** be used, but they can be proven.
- Although the set of basic rules is complete, there are some variant rules that offer "shortcuts".

## Connective rules

### Conjunction ($\land$)

In the truth table for $\land$, $A \land B$ is only true when both $A$ and $B$ are both true. With that fact, we can establish the fact that whenever we know that $A \land B$ is true, both $A$ and $B$ have to be true:

| $A$ | $B$ | $A \land B$ |
| --- | --- | ----------- |
| 0   | 0   | 0           |
| 0   | 1   | 0           |
| 1   | 0   | 0           |
| 1   | 1   | 1           |
This can be presented in the following rules:
$$
\begin{align}

\frac{A,B}{A \land B}\ &(\land I) \\\\
\frac{A \land B}{A}\ &(\land E) \\\\
\frac{A \land B}{B}\ &(\land E)

\end{align}
$$
### Disjunction ($\lor$)

In the truth table for $\lor$, we can obtain $A \lor B$ as long as at least one of them is true:

| $A$ | $B$ | $A \lor B$ |
| --- | --- | ---------- |
| 0   | 0   | 0          |
| 0   | 1   | 1          |
| 1   | 0   | 1          |
| 1   | 1   | 1          |
As such, we can obtain the following introduction rules:
$$
\begin{align}

\frac{A}{A \lor B}\ &(\lor I) \\\\
\frac{B}{A \lor B}\ &(\lor I)

\end{align}
$$

We can show the elimination rule $\lor E$ in two ways.

#### Indirect rule

The first is through an indirect rule:
- We can eliminate a disjunction $A \lor B$ by showing that some formula $C$ follows from both $A$ and $B$.
- So whichever of $A$ or $B$ is the case, $C$ will hold.
The following is an example of proof by cases:
$$
\frac{A \to C,\ B \to C,\ A \lor B}{C}\ (\lor E)
$$

| $A$ | $B$ | $C$ | $A \lor B$ | $A \to C$ | $B \to C$ | Critical row |
| --- | --- | --- | ---------- | --------- | --------- | ------------ |
| 0   | 0   | 0   | 0          | 1         | 1         | $\textbf{X}$ |
| 0   | 0   | 1   | 0          | 1         | 1         | $\textbf{X}$ |
| 0   | 1   | 0   | 1          | 1         | 0         | $\textbf{X}$ |
| 0   | 1   | 1   | 1          | 1         | 1         | $\checkmark$ |
| 1   | 0   | 0   | 1          | 0         | 1         | $\textbf{X}$ |
| 1   | 0   | 1   | 1          | 1         | 1         | $\checkmark$ |
| 1   | 1   | 0   | 1          | 0         | 0         | $\textbf{X}$ |
| 1   | 1   | 1   | 1          | 1         | 1         | $\checkmark$ |

To understand, express it like a real world example:

- $A$: It's going to rain.
- $B$: It's going to snow
- $C$: The roads will become slippery.

1. $A \lor B$: It's either going to rain or snow.
2. $A \to C$: If it rains, the roads will become slippery.
3. $B \to C$: If it snows, the roads will become slippery.

It shows that if either $A$ or $B$ are true, the outcome $C$ will always be true.

**REMEMBER:** You can't bring $C$ out of nothing. That breaks the rules of natural deduction. You need to prove it in a sub-proof box - more on that later.

#### Direct rule

This is the more direct way to eliminate a $\lor$ statement. It's often called **disjunctive syllogism**:
- If you have $A \lor B$ as true and you find $\neg A$ ($A$ is false in the row), you can directly conclude $B$.
- Similarly for $B$.
In formal notation, these direct rules look like this:
$$
\begin{align}
\frac{A \lor B,\ \neg A}{B}\ &(\lor E)\\\\
\frac{A \lor B,\ \neg B}{A}\ &(\lor E)
\end{align}
$$

### Negation ($\neg$)

The rules for negation use indirect reasoning, so are a bit trickier. To conclude $\neg A$, we need to show that a contradiction is reached if $A$ were the case:
$$\frac{A \to B,\ A \to \neg B}{\neg A}\ (\neg I)$$

| $A$ | $B$ | $\neg B$ | $A \to B$ | $A \to \neg B$ | Critical row |
| --- | --- | -------- | --------- | -------------- | ------------ |
| 0   | 0   | 1        | 1         | 1              | $\checkmark$ |
| 0   | 1   | 0        | 1         | 1              | $\checkmark$ |
| 1   | 0   | 1        | 0         | 1              | $\textbf{X}$ |
| 1   | 1   | 0        | 1         | 0              | $\textbf{X}$ |

Negation is also eliminated through the same reasoning, except we start with the negated formula $\neg A$:
$$\frac{\neg A \to B,\ \neg A \to \neg B}{A}\ (\neg E)$$

| $A$ | $B$ | $\neg A$ | $\neg B$ | $\neg A \to B$ | $\neg A \to \neg B$ | Critical row |
| --- | --- | -------- | -------- | -------------- | ------------------- | ------------ |
| 0   | 0   | 1        | 1        | 0              | 1                   | $\textbf{X}$ |
| 0   | 1   | 1        | 0        | 1              | 0                   | $\textbf{X}$ |
| 1   | 0   | 0        | 1        | 1              | 1                   | $\checkmark$ |
| 1   | 1   | 0        | 0        | 1              | 1                   | $\checkmark$ |
### Implication ($\to$)

Introduction of the implication is a little more elaborated. If we want to derive $A \to B$ from some premises, we must show that these premises together with $A$ imply B. Effectively, given that $A$ holding with any other set of premises results in $B$ holding, it follows that the set of premises results in $A \to B$ holding:
$$
\text{if } \frac{\text{premises, } A}{B} \text{ then }\frac{\text{premises}}{A \to B}\ (\to I)
$$
Seem similar? It's logically similar to the **deduction theorem** (see week 4). However, making use of this requires a **subcomputation box** (see below after this section).

For elimination of the implication, as per the truth table, if we know that an implication and its antecedent are both true, the consequent must also be true:
$$\frac{A,\ A \to B}{B}\ (\to E)$$

| $A$ | $B$ | $A \to B$ | Critical row |
| --- | --- | --------- | ------------ |
| 0   | 0   | 1         | $\textbf{X}$ |
| 0   | 1   | 1         | $\textbf{X}$ |
| 1   | 0   | 0         | $\textbf{X}$ |
| 1   | 1   | 1         | $\checkmark$ |
### If and only if ($\iff$)

$$
\begin{align}

\frac{A \to B,\ B \to A}{A \iff B}\ &(\iff I) \\\\
\frac{A \iff B}{(A \to B) \land (B \to A)}\ &(\iff E)

\end{align}
$$
## Subcomputations

A **subcomputation box** defines a sub-proof that is **dependent on an extra assumption**.

In the case of implication introduction for example, the box starts with the extra assumption in the antecedent of an implication and is used to define the scope in which this assumption can be used.
$$
\begin{align}

\boxed{

\text{Original proof} \\\\

\boxed{

\text{Subproof} \\\\
\boxed{
\text{Maybe a subproof in a subproof} \\\\
\boxed{
\text{You get the idea}
}
}

}\\\\

\text{Continuation of proof} \\\\
\boxed{
\text{Oo, lookie here, another subproof} \\\\
\boxed{
\text{Okay I'm dragging it now}
}
}\\\\

\text{Conclusion}

}

\end{align}
$$

There are some rules to abide by when performing a subcomputation:
- The assumption at the beginning of a subcomputation box may **only** be used within it.
- Any previously available conclusions may be used within the box.
- Any conclusion obtained inside the box that depends on the box’s initial assumption cannot be used on their own - e.g. with assumption $A$ and conclusion $C$, you can only make use of $C$ outside of a subcomputation in an implication statement, i.e. $A \to C$.
## Variant rules

Our basic rules work for everything, but sometimes they force us to do tedious extra work. So, we can invent "shortcut rules" to save time, as long as we acknowledge that they are just shortcuts, not fundamentally new logic.

Here are some variant rules:

$$
\begin{align}

\frac{A \lor B,\ \neg A}{B}\ &(\lor E_1) \\\\

\frac{\neg \neg A}{A}\ &(\neg E_1) &\quad \frac{\neg A \to B, A \to B}{B}\ &(\neg E_2) \\\\

\frac{\neg A}{A \to B}\ &(\to I_1) &\quad \frac{B}{A \to B}\ &(\to I_2) \\\\

\frac{A \to B}{\neg A \lor B}\ &(\to E_1) \\\\

\end{align}
$$
