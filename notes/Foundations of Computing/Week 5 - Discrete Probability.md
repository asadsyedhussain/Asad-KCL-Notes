## Probability theory

An **experiment** is a procedure that yields one of a given set of possible outcomes.

The **sample space** of the experiment is the set of possible outcomes: $$S = \{s_1, s_2, \ldots , s_n\}$$
A **probability distribution** in the sample space $S$ is a function $p$ assigning a number $p(s_i)$ to each possible outcome $s_i$ in $S$ - i.e. $p(s_i)$ gives the **probability** of $s_i$ - such that the following two conditions hold:
- $0 \leq p(s_i) \leq 1$ for every $i = 1,2, \ldots , n$
- $p(s_1) + p(s_2) + \ldots + p(s_n) = 1$
E.g. the **uniform distribution** on $S$:
$$
\begin{align}
&p(s_i) = \frac{1}{n},\ i=1,2,\ldots,n \\
&\text{If a \underline{fair} dice is rolled:} \\
&p(1) = p(2) = p(3) = p(4) = p(5) = p(6) = \frac{1}{6}
\end{align}
$$

An **event** is a subset of the sample space. The **probability of an event $E$**  is the sum of the probabilities of the outcomes in $E$ - e.g. the probability that, when two fair dice are rolled, the sum of the two numbers is 7.
- The outcomes are the possible pairs of numbers on the fair dice.
- The event is "the sum of the two numbers is 7".

The **complement** of an event $E$ in $S$ is the sum of probabilities of events in $S$ that are **not** in $E$. I.e.:
$$P(\bar{E}) = 1 - p(E)$$
## Probability of (the union/intersection of) events

The **principle of inclusion-exclusion for two sets** applies to any two events $E_1$ and $E_2$ in an event space. There are no restrictions on whether the events are independent, dependent, or mutually exclusive - this rule is universally valid:
$$p(E_1 \cup E_2) = p(E_1) + p(E_2) - p(E_1 \cap E_2)$$
## The law of total probability

**The law of total probability** is how we find the total probability of an event $E$ by:
1. Breaking the sample space into non-overlapping, exhaustive cases (aka **partitions**).
2. Calculating how likely $E$ is to happen inside each case, weighted by how likely that case is to occur.
3. Summing the probabilities.

The partitions are presented as $p(E \cap F)$ and can be expanded to:
$$p(E \cap F) = \boxed{p(E|F) \cdot p(F)}$$
With a two-case formula (**complementary events**), the law can be represented with the formula:
$$
\begin{align}

p(E) &= p(E \cap F) + P(E \cap \bar{F}) \\
     &= \boxed{p(E|F) \cdot p(F) + p(E|\bar{F}) \cdot p(\bar{F})}

\end{align}
$$
Generally for $n$ cases:
$$p(E) = \sum_{i=1}^{n} (p(E \mid F_i) \cdot p(F_i))$$
## Conditional probability

The **conditional probability of an event $E$ given $F$** is given as:
$$
\begin{align}
p(E|F) &= \frac{|E \cap F|}{|F|} \\
       &= \frac{\frac{|E \cap F|}{|S|}}{\frac{|F|}{|S|}} \\
       &= \boxed{\frac{p(E \cap F)}{p(F)}}
\end{align}
$$
## Dependence

If events $E$ and $F$ are **independent**, the occurrence of one of the events **gives no information about / does not influence** the other. With conditional probability, this can be shown as:
$$
\begin{align}
p(E|F) = p(E) \\
p(F|E) = p(F)
\end{align}
$$
## Bayes' theorem

**Bayes' theorem** combines two concepts:
- The law of total probability.
- Conditional probability.

Where it is the case that:
- $E$ and $F$ are events from the same sample space $S$.
- $p(E) \neq 0,\ p(F) \neq 0$
- We can easily compute $p(E|F)$.
- **We don't know $p(E)$** (this is the most likely reason why you'd want to use Bayes' theorem).
- We need to know $p(F|E)$.
... we can use the formula:
$$
p(F|E) = \frac{p(E|F) \cdot p(F)}{p(E|F) \cdot p(F) + p(E|\bar{F}) \cdot p(\bar{F})}
$$
This is derived from the conditional probability formula.

| Part        | Part in formula | Expansion with law                                                                                                             |
| ----------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Numerator   | $p(E \cap F)$   | $p(E \cap F) = p(E\|F) \cdot p(F)$                                                                                             |
| Denominator | $p(E)$          | $$\begin{align}p(E) &= p(E \cap F) + P(E \cap \bar{F}) \\ &= p(E\|F) \cdot P(F) + P(E\|\bar{F}) \cdot P(\bar{F}) \end{align}$$ |
