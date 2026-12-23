A formal deductive system:
- Derives a conclusion from a set of premises using a sequence of well-defined **valid** transformations.
- Fully agrees with the semantical notion of logical consequence.
- Is purely syntactical.

However, we can also use **informal** proofs. It's a term used in the sense that we may **omit** some steps and/or borrow some "accepted" results (statements) - e.g. axioms and theorems.
  
## Common proof patterns

### Direct proofs

A statement is an **implication** made up of two parts: the **antecedent** (the "if" part) and the **consequent** (the "then" part).
- It can only be false if the antecedent is shown to be true and the consequent is shown to be false.
- If we assume that the antecedent is true and can show that the consequent holds, then the statement is **always** true.

A **direct proof** involves the successive application of valid inference steps to demonstrate that a conclusion follows from a set of assumptions. E.g. take the statement "if $n$ is an odd integer then $n^2$ is odd":

1. We can use the **assumed mathematical property** that for any integer $k$, $2k$ is always even, so $2k+1$ is always odd. So let $n=2k+1$
2. Then we can say:
   $$
   \begin{align}
   n^2 &= (2k+1)^2 \\
       &= 4k^2 + 4k + 1 \\
       &= 2(2k^2 + 2k) + 1
   \end{align}
   $$
3. Since $2(2k^2+2k)$ is even, that plus 1 is odd. Thus, for all odd integers $n$, $n^2$ is odd.

### Proof by contradiction

To execute this method to prove a claim is true:
1. Assume the opposite of what you want to prove.
2. Use valid logical steps until you find yourself with an impossible contradiction, e.g. $1=0$.
3. Conclude that because the opposite is impossible, the original must be true.

Formally, if the statement is $A \to B$, proof by contradiction involves assuming $A$ holds but $B$ doesn't - i.e. assume $A \land \neg B$ holds, then prove that this assumption yields a logical contradiction. E.g. take the statement "if $3n+2$ is odd then $n$ is odd":
1. Suppose $3n+2$ is odd but $n$ is not odd. Thus, $n$ is even.
2. An even integer $n$ can be represented using $n=2k$, where $k$ is an integer Thus we can substitute:  $$
   \begin{align}
   3n+2 &= 3(2k)+2 \\
        &= 6k+2 \\
        &= 2(3k+1)
   \end{align}$$
3. Since $k$ is an integer, so is $3k+1$. Thus, $2(3k+1)$ is strictly even by definition.
4. However, $3n+2$ must be odd. This is a contradiction, as $3n+2$ cannot be simultaneously odd and even.
5. Therefore, the original statement must be true.

### Proof by contraposition

Here, to prove $A \to B$, you can show that $\neg B \to \neg A$. E.g. take the statement "if $3n+2$ is odd then $n$ is odd":
1. Assume $n$ isn't odd. Hence $n$ is even.
2. If $n$ is even, then $n=2k$ for some integer $k$.
3. It follows that: $$\begin{align} 3n+2 &= 3(2k)+2 \\ &=6k+2 \\ &= 2(3k+1) \end{align}$$
4. Since $k$ is an integer, $3k+1$ is an integer, so $2(3k+1)$ is even by definition.

### Proof by cases

Here, to prove $A \to B$, you want to ensure every conceivable possibility leads to the same conclusion.
Formally, to prove $(A_1 \lor A_2 \lor \ldots \lor A_n) \to B$, you can show $(A_1 \to B) \land (A_2 \to B) \land \ldots \land (A_n \to B)$.

E.g. take the statement "If $n$ is an integer then $n^2 \geq n$":
1. If $n=0$, then $n^2 = 0 \geq 0$. Hence $n^2 \geq n$.
2. If $n \geq 1$, then $n^2 = n \cdot n \geq n$. Hence $n^2 \geq n$.
3. If $n \leq -1$, then $n^2 > 1$ since the product of two negative numbers is positive. Hence $n^2 > n$.
4. Any integer must fall in any of the above cases. Therefore the statement is proven by cases.

## Fallacies

We want every step of our proof to be correct, and by this we mean that if we apply a step of the form "from $P$ and $P \to Q$ we can infer $Q$", then indeed the formula $(P \land (P \to Q)) \to Q$ is a tautology.

A **fallacy** resembles a correct inference, but it is in fact not a valid step, leading to incorrect reasoning.
### Affirming the conclusion

This is where you try to run the implication backwards to affirm the antecedent.

1. $P =$ it has rained.
2. $Q =$ the ground is wet.
3. Premise 1: $P \to Q$, meaning "If it rains, the ground is wet".
4. Premise 2: $Q$, meaning "Look, the ground is wet".
5. Conclusion: $P$, meaning "It must have rained".

Of course, $P$ isn't necessary. The ground could be wet because someone turned on a garden hose that leaked onto the ground. The argument presented by the two premises is not $P \to Q$ - rather, it is $(Q \land (P \to Q)) \to P$, which is **not** a tautology, so the inference fails:

| $P$ | $Q$ | $P \to Q$ | $Q \land (P \to Q)$ | $(Q \land (P \to Q)) \to P$ |
| --- | --- | --------- | ------------------- | --------------------------- |
| 0   | 0   | 1         | 0                   | 1                           |
| 0   | 1   | 1         | 1                   | **0**                       |
| 1   | 0   | 0         | 0                   | 1                           |
| 1   | 1   | 1         | 1                   | 1                           |
### Denying the antecedent

... or hypothesis.

This is where you deny the antecedent just because the inference is false.

1. $P =$ you get hit by a truck.
2. $Q =$ you die (generally).
3. Premise 1: $P \to Q$, meaning "If you get hit by a truck, you die".
4. Premise 2: $\neg P$, meaning "You didn't get hit by a truck".
5. Conclusion: $\neg Q$, meaning "You're immortal".

Of course this isn't true. Not being hit by a truck doesn't mean you can't choke to death on a bagel.

## Formal proofs

Checking logical consequence using truth tables can lead to checking exponential rows, the number of them being $2^n$ where $n$ is the number of propositions.

However, it is often useful to visualise how the conclusion can be obtained from the premises through a sequence of manipulation steps following well-understood principles. A purely syntactical way of doing this is known as **forward reasoning rules**.

### Natural deduction

**Natural deduction** is a type of forward reasoning proof system. The objective is to derive the conclusion of the argument, starting from (some of) its premises. There are two ways of generating new conclusions:
- **Eliminate** a connective from a complex formula in the proof to generate a new conclusion (via the connective's **elimination rule**).
  E.g. given $A \land B$, you know both parts must be true to return truth. So you can pull out just $A$ by itself.
  E.g. given $A \to B$, you can just take $B$ if $A$ is established.
  
- Produce a new conclusion whose main connective is **introduced** by the combination of formulae in the proof (via the connective's **introduction** rule).
  E.g. if you know $A$ is true on one line and $B$ is true on another line, you can connect them into a single line $A \land B$.
### Inference rules

A **proof** of a formula $B$ from a set of premises $A_1, \ldots , A_n$ is a finite sequence of formulae ending in B such that each formula in the sequence is either a premise, an axiom, or can be obtained from previous formulae in the sequence using an **inference rule**.

We denote that "$B$ can be derived from $A_1, \ldots , A_n$" as:
$$A_1, \ldots , A_n \vdash B$$
(We use "$\vdash$" instead of "$\vDash$" because a proof is a syntactical process)

An **inference rule** is the representation of a valid step in a formal proof indicating the conditions that must be satisfied before a conclusion can be obtained in the proof via the application of the rule. I.e. justifying a conclusion by executing a rule from some premises.

They are presented in the form $\frac{A_1, \ldots , A_n}{B} (R)$, where $A_1, \ldots , A_n$ are the premises, $B$ is the conclusion, and $R$ is a rule. There are a few different standard rules:
- $MP$ means Modus Ponens. $$\frac{A, A \to B}{B}\ (MP)$$.
- $\to E$ means implication elimination. Just another name for $MP$.
- $\land I$ means conjunction introduction. $$\frac{A, B}{A \land B}\ (\to I)$$.
- $\to I(ntro)$ means implication introduction. $$\frac{\begin{matrix} [A] \\ \vdots \\ B \end{matrix}}{A \to B}\ (\to I)$$
... and there are many more covered in **week 5**.

### Notation for proofs

A **proof sequence** $W_1, \ldots , W_n$ will be represented as follows:
$$
\begin{align}

W_1 &\qquad \text{Justification} \\
W_2 &\qquad \text{Justification} \\
\text{...} &\qquad \text{...} \\
W_{n-1} &\qquad \text{Justification (maybe inference rule} \\
&\qquad \text{here written as)}\\
&\qquad MP, 1,2 \\
W_n &\qquad \text{Justification}

\end{align}
$$
E.g. let's say we have an argument $P, R \lor S, T, P \to Q \vdash Q$. We can provide a possible proof that follows from this:
$$
\begin{align}

P &\qquad \text{Data} \\
P \to Q &\qquad \text{Data} \\
Q &\qquad \text{From } 1, 2 \text{ and } MP/\to E

\end{align}
$$
Not all premises need to be used. Think of the list of premises on the left of "$\vdash$" as a pile of available data that you can use as you wish to reach the conclusion.

(Fun fact: the concept in the above paragraph has a name: **monotonicity**, which states that as long as you have a valid argument, the addition of any new premises will never invalidate the conclusion.)

## Deduction theorem and proofs

### The deduction theorem

At its heart, the **deduction theorem** states "If assuming $A$ lets you prove $B$, then you have successfully proven the rule $A \to B$." Where $S$ is a set of premises:
$$(S \cup \{A\} \vdash B) \iff (S \vdash A \to B)$$
Formally, there is a proof of $B$ that uses a formula $A$ as a premise **if and only if** there is a proof of the implication $A \to B$ that does not use $A$.:
- **On the left:** You can treat $A$ as a known fact and use it in union with a set $S$ of other premises to prove B.
- **On the right:** You don't get to assume $A$ is true anymore, but, with the left side established, the premises in $S$ alone are sufficient to prove "If $A$ then $B$".

Where $S$ is empty, the statement becomes:
$$(\{A\} \vdash B) \iff (\emptyset \vdash A \to B)$$
... which means $A \to B$ can be proven with no outside assumptions. It shows that as long as the left holds true, $A \to B$ is a tautology.

Natural deduction has its own internal rule whereby you can use the deduction theorem:
1. Open a formal sub-proof box and write assumption $A$.
2. Derive $B$ using the approved rules.
3. Close the box and conclude $A \to B$, citing $\to I$.

### Rules on proofs

1. **Only premises are allowed as assumptions.**
   In formal systems like natural deduction, you cannot arbitrarily invent new assumptions mid proof without formal justification. They can only come from the given premises or from opening a temporary, rule-governed sub-proof.
   
2. **Only rules that have been explicitly defined can be used.**
   Every step in a proof must be explicitly justified by a recognised inference rule from the formal system. Informal mathematical shortcuts, algebraic manipulations, and intuitive leaps (like factorising or "common sense") are **not** permitted.
   
3. **Do not use unnecessary premises.**
   You're not required to use all given premises. Any irrelevant to reaching the conclusion should be omitted. The true antecedent of the proved implication is formed only by the conjunction of premises actively used to derive the conclusion.
   
4. **The order of the premises used is irrelevant.**
   A premise is an unordered mathematical **set** of formulae. Changing the order in which premises are introduced or applied does not change the validity of the argument. Similarly, the matching conditions of an inference rule do not demand a fixed input order. However, you cannot use a line before it's written. E.g.:
   $$\begin{align} 1 &\qquad P &\qquad \text{Data} \\ 2 &\qquad P \to Q &\qquad \text{Data} \\ 3 &\qquad Q &\qquad MP\ 1,2 \\\\ \end{align}$$
   $$\text{Is just as valid as:}$$
   $$\begin{align} 1 &\qquad P \to Q &\qquad \text{Data} \\ 2 &\qquad P &\qquad \text{Data} \\ 3 &\qquad Q &\qquad MP\ 1,2 \\\\ \end{align}$$
   $$\text{But note that \underline{3} \textbf{must} come after 1 and 2.}$$
## Soundness and completeness

In general, you would want a proof system to closely match the semantics of the logic it is used for. There are two important properties describing this relationship:
- **Soundness:** A proof system is sound/correct if all of its rules are also sound. I.e. whenever $A_1, \ldots , A_n \vdash B$, then $A_1, \ldots , A_n \vDash B$.
- **Completeness:** A proof system is complete if whatever's actually true can be proven. I.e. whenever $A_1, \ldots , A_n \vDash B$, $B$ can be derived from $A_1, \ldots , A_n$ using the system's inference rules.
Simply:
- **Soundness:** If you can prove it on paper, it's true.
- **Completeness:** If it's true, you will be able to prove it on paper.

There are consequences if either of these are negated:
- **If the system isn't sound**
  If an argument is semantically invalid (a counterexample exists), no formal proof exists. Trying to construct a proof for an invalid argument is impossible and a waste of effort.
- **If the system isn't complete**
  If an argument cannot be proven, then it is not semantically valid.
  Therefore, we are guaranteed to be able to find a **counter-model** (falsifying truth assignment) to disprove it.