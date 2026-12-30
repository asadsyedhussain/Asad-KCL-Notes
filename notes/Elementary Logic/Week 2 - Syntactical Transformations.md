## Fundamental logical equivalences

$$
\begin{align}
P \lor P = P  &\qquad \text{idempotency} \\
P \land P = P &\qquad \text{idempotency} \\\\

P \lor Q = Q \lor P &\qquad \text{commutativity} \\
P \land Q = Q \land P &\qquad \text{commutativity} \\\\

P \lor (Q \lor R) = (P \lor Q) \lor R &\qquad \text{associativity} \\
P \land (Q \land R) = (P \land Q) \land R &\qquad \text{associativity} \\\\

P \land (Q \lor R) = (P \land Q) \lor (P \land R) &\qquad \text{distributivity} \\
P \lor (Q \land R) = (P \lor Q) \land (P \lor R) &\qquad \text{distributivity} \\\\

\neg (P \land Q) = \neg P \lor \neg Q &\qquad \text{De Morgan's Law} \\
\neg (P \lor Q) = \neg P \land \neg Q &\qquad \text{De Morgan's Law} \\\\

P \lor \neg P = 1 &\qquad \text{excluded middle} \\
P \land \neg P = 0 &\qquad \text{} \\
\neg \neg P = P &\qquad \text{} \\\\

P \lor 1 = 1 &\qquad \text{} \\
P \land 1 = P &\qquad \text{} \\
P \lor 0 = P &\qquad \text{} \\
P \land 0 = 0 &\qquad \text{} \\\\

P \to Q = \neg P \lor Q &\qquad \text{} \\
P \to Q = \neg Q \to \neg P &\qquad \text{contraposition} \\
\neg(P \to Q) = P \land \neg Q &\qquad \text{} \\

\end{align}
$$

Any subformula can be replaced by an equivalent formula without changing the truth-value of its containing formula. E.g.:

$$
\begin{align}
\text{From}            &\qquad \neg (Q \lor R) \equiv \neg Q \land \neg R \\
\text{we can obtain}   &\qquad (P \to \underline{\mathbf{\neg(Q \lor R))}} \land \neg Q \equiv (P \to \underline{\mathbf{(\neg Q \land \neg R))}} \land \neg Q
\end{align}
$$

A common application is to **simplify formulae**. If we replace the second occurrence of the subformula $\neg (\neg P \land \neg Q)$ in the formula

$$(P \lor Q) \to (R \to \neg (\neg P \land \neg Q))$$

... by the equivalent formula $P \lor Q$, we can obtain the equivalent formula:

$$(P \lor Q) \to (R \to (P\lor Q))$$

... which is perhaps easier to recognise as a tautology than the original formula.

## Normal forms

**Literals** are propositional symbols or a negation of a propositional symbol. E.g. $P$ and $\neg P$ are literals, but $\neg \neg P$ is not a literal.

**Normal forms** are just standard ways of writing formulae which make them more amenable for certain applications. There are two special forms which are especially important:

- **Disjunctive normal form** (DNF)
- **Conjunctive normal form** (CNF)

### Disjunctive normal form (DNF)

A formula is in DNF if:

- It contains no connectives other than conjunction ($\land$), disjunction ($\lor$) and negation ($\neg$).
- Negation is only as part of a literal.
- No disjunction appears in the scope of a conjunction. Every propositional formula is equivalent to some formula in DNF. To put a formula into DNF, apply the following transformations as needed until no further applications are possible:
  
  $$
  \begin{align}
  F \to G &\implies \neg F \lor G \\
  F \iff G &\implies (F \to G) \land (G \to F) \\\\
  \neg (F \lor G) &\implies \neg F \land \neg G \\
  \neg (F \land G) &\implies \neg F \lor \neg G \\\\
  \neg \neg F &\implies F \\\\
  F \land (G \lor H) &\implies (F \land G) \lor (F \land H) \\
  (F \lor G) \land H &\implies (F \land H) \lor (G \land H) \\
  \end{align}
  $$

Any **contradiction** is equivalent to $P \land \neg P$.
Any **tautology** is equivalent to $P \lor \neg P$.

We can obtain a formula in DNF from a truth table by connecting statements that output truth. E.g.:

| interpretation | $P$ | $Q$ | $R$ | $\neg Q$ | $P \lor \neg Q$ | $(P \lor \neg Q) \land R$ |
|----------------|-----|-----|-----|----------|-----------------|---------------------------|
| $v_0$          | 0   | 0   | 0   | 1        | 1               | 0                         |
| $v_1$          | 0   | 0   | 1   | 1        | 1               | 1                         |
| $v_2$          | 0   | 1   | 0   | 0        | 0               | 0                         |
| $v_3$          | 0   | 1   | 1   | 0        | 0               | 0                         |
| $v_4$          | 1   | 0   | 0   | 1        | 1               | 0                         |
| $v_5$          | 1   | 0   | 1   | 1        | 1               | 1                         |
| $v_6$          | 1   | 1   | 0   | 0        | 1               | 0                         |
| $v_7$          | 1   | 1   | 1   | 0        | 1               | 1                         |

The formula holds true for $v_1$, $v_5$ and $v_7$. If we modify the column headings such that they are true for each state and conjoin them, we can say that $(P \lor \neg Q) \land R$ is true if and only if the formula:
$$(\neg P \land \neg Q \land R) \lor (P \land \neg Q \land R) \lor (P \land Q \land R)$$
... is true, which can be further simplified into a formula:
$$(\neg Q \land R) \lor (P \land R)$$
... which is logically equivalent to $(P \lor \neg Q) \land R$ but in DNF.

### Conjunctive normal form (CNF)

A formula is in CNF if:
- It contains no connectives other than conjunction ($\land$), disjunction ($\lor$) and negation ($\neg$).
- Negation is only applied to literals.
- No conjunction appears in the scope of a disjunction. To put a formula into CNF, apply the following transformations until no further applications are possible:
  
  $$
  \begin{align}
  F \to G &\implies \neg F \lor G \\
  F \leftrightarrow G &\implies (F \to G) \land (G \to F) \\\\
  
  \neg(F \lor G) &\implies \neg F \land \neg G \\
  \neg(F \land G) &\implies \neg F \lor \neg G \\\\
  
  \neg\neg F &\implies F \\\\
  
  F \lor (G \land H) &\implies (F \lor G) \land (F \lor H) \\
  (F \land G) \lor H &\implies (F \lor H) \land (G \lor H)
  \end{align}
  $$
  
To obtain a formula in CNF from a truth table, we have to consider the rows that output falsehood. For each row, use literals that make the proposition false in disjunction with others. Then you conjoin the resultant formulae.