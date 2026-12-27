## Implicational form

Every formula can be written in **conjunctive normal form** (CNF) as a conjunction of what we call **clauses**, each of which is a disjunction of **literals**. Given a formula in CNF, we can rewrite it into **implicational form**, which only contains positive literals - i.e. no "$\neg$" symbols.

In a formula that's in CNF, you apply the following three steps sequentially to each disjunctive clause:
1. Collect all the negative literals on one side and all of the positive literals on the other.
2. Apply De Morgan's law so the negation appears on the outside of the negative expression.
3. Rewrite the disjunction as an implication to remove the negation - i.e.:
	1. Drop the negation.
	2. Replace the disjunction after the clause of negations with an implication to the clause of disjunction of literals.
This turns each disjunctive clause into new ones in the form:
$$(A_1 \land \ldots \land A_m) \to (B_1 \lor \ldots \lor B_n)\\
m \geq 0,\ n \geq 0
$$
Note that if the left hand side $(A_1 \land \ldots \land A_m)$ is empty, that is equivalent to **true** ($\top$).
## Horn and definite clauses

A **Horn** clause is a clause of a formula in CNF with **one** or **no** positive literals, but **any** number of negative literals, even none.

A **definite** Horn clause is a Horn clause containing **exactly one** positive literal.
- Can be referred to just as a **definite clause**, since the "Horn" part is implied.
- The good thing about definite clauses is that they have exactly 1 (not 0) positive literal at the head (the right hand side).  This gives one clear conclusion and makes the formula less ambiguous - i.e. it's easier to evaluate the formula.

Definite Horn formulae can be written without their outermost set of brackets, and all the conjuncts ($\land$ symbols) can be replaced with commas like this:
$$((P \land Q \land R) \to S) \quad \text{becomes} \quad P,Q,R \to S$$
Where the antecedent is empty, the consequent is an undisputed fact.
## Propositional logic programs

A **propositional logic program** is an ordered list of definite clauses. It turns this list into a little "deduction engine" that lets you easily deduce new facts.:
$$
\mathcal{P} \quad = \quad
\left\{
	\begin{array}{rrcl}
		1. & & \to & P \\
		2. & P & \to & Q \\
		3. & P & \to & R \\
		4. & Q & \to & S \\
		5. & R, S & \to & T
	\end{array}
\right\}
$$
You can chain these definite clauses together due to the fact that the head only has one positive literal.

Once you have $\mathcal{P}$, you can provide it with a question known as a "**conjunctive/disjunctive query**". This is a list of **ordered** positive literals. When fed into the program, each literal is tested one by one to see if it can be deduced from the program.
## Resolution procedures

The **resolution procedure** takes a logic program $\mathcal{P}$ and a query $?q$ as inputs and either returns true or false depending on whether or not $q$ follows from the rules provided in $\mathcal{P}$. It runs using **proof by contradiction** starting with the assumption the input is false, e.g. $A \to \bot$.

*(Annoyingly and confusingly, the shorthand is to leave out the "$\to \bot$" when the proposition is declared at the top of the tree. This got me confused for a good while.)*
### Resolution

Emptiness at the end represents a **contradiction**.
- If a conjunctive query can be reduced until it's empty, we say that the resolution procedure results in a **success**, and we mark it with a white square, $\square$.
- A disjunctive query requires just one of the literals to resolve to true to warrant a **success**, marked with $\square$.
- Not all resolutions will end in success. These will be ended with a filled square $\blacksquare$.
- The above two symbols are **strictly** speaking about the resolution as a whole. You don't use them to show that a branch results in a success or a failure - e.g. you can't have one branch with a $\square$ and one with a $\blacksquare$.
	- For this reason, indicating the failure of a branch is done by stating "fail", "x" or equivalent expressions of failure at the bottom of the branch. The $\blacksquare$ symbol should be used for the overall procedure in a mini conclusion statement.
### Derivation trees

Resolution procedures generate **derivation trees**, which are constructed upside down.
- The vertices represent goals/queries or success ($\square$).
- Labels on the edges represent rules.
- Each vertex has as many children as there are rules in $\mathcal{P}$ where the literal of the vertex matches the head of the rule. Where vertices have multiple literals, you continue on with choosing one literal to apply to a rule, usually the leftmost one, and the others come along as is.
### Branching and backtracking

Since the list of rules is ordered, if multiple rules appear with the same head, the first one should be used and mark a branching point. E.g. if there's $A \to B$ and $C \to B$ then you use the first one first.
- If taking this path leads to a failure, you **backtrack** to the branching point and go for the next rule with the same head.
- If the path leads to a success, you don't need to backtrack, as the procedure has already succeeded due to the fact that the applied rules were already **sufficient** to answer the query.