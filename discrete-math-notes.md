# Propositional Logic

## Logical operators

| Operator | Symbol | LaTeX | Meaning |
|---|---|---|---|
| NOT | $\neg$ | `\neg` | Negation |
| AND | $\land$ | `\land` | Conjunction |
| OR | $\lor$ | `\lor` | Disjunction |
| XOR | $\oplus$ | `\oplus` | Exclusive OR |
| Implication | $\rightarrow$ | `\rightarrow` | If...then |
| Reverse implication | $\leftarrow$ | `\leftarrow` | Is implied by |
| Biconditional | $\leftrightarrow$ | `\leftrightarrow` | If and only if |
| Universal quantifier | $\forall$ | `\forall` | For all |
| Existential quantifier | $\exists$ | `\exists` | There exists |
| Unique existence | $\exists!$ | `\exists!` | There exists exactly one |
| Equivalent | $\equiv$ | `\equiv` | Logically equivalent |
| Not equivalent | $\not\equiv$ | `\not\equiv` | Not logically equivalent |


## Logical Classification

- **Tautology** — A statement that is always true, regardless of the truth values of its variables.
- **Contradiction** — A statement that is always false, regardless of the truth values of its variables.
- **Contingency** — A statement that is sometimes true and sometimes false, depending on the truth values of its variables.

## Order of precedence of logical operations

1. $\neg$
2. $\land$
3. $\lor$
4. $\rightarrow$
5. $\leftrightarrow$

No consensus on $\oplus$

## Sufficient and necessary conditions

![Sufficient and necessary conditions](images/sufficient-necces-cond.png)

# Logical Equivalences

Two propositions p, q are logically equivalent $(p \equiv q)$ if $p \leftrightarrow q$ is a tautology

## Idempotent law 1

![Idempotent law 1](images/idempotent-law-1.png)

## Absorption law 1

![Absorption law 1](images/absorption-law-1.png)

## Distributive laws

![Distributive laws](images/distributive-laws.png)

## De Morgans's laws

![De Morgan's Laws](images/de-morgans-laws.png)

## Absorption law 2

![Absorption law 2](images/absorption-law-2.png)

## Contraposition

![Contraposition](images/contraposition.png)

## Or Formulation

![Or Formulation](images/or-formulation.png)

## And Formulation

![And Formulation](images/and-formulation.png)

## Biconditional (IF AND ONLY IF)

### Main Formula

$$
\boxed{p\iff q\equiv(p\Rightarrow q)\land(q\Rightarrow p)}
$$

### For Negated q

$$
\boxed{p\iff\neg q\equiv\neg(p\iff q)}
$$

### Equivalent Forms

$$
\boxed{p\iff\neg q\equiv\neg p\iff q}
$$

$$
\boxed{p\iff\neg q\equiv
(p\Rightarrow\neg q)\land(\neg q\Rightarrow p)}
$$

$$
\boxed{p\iff\neg q\equiv p\oplus q}
$$


## Biconditional Rules

**Negating both sides:**

$$
\boxed{\neg p\iff q\equiv p\iff\neg q}
$$

**Negating the entire biconditional:**

$$
\boxed{\neg(p\iff q)\equiv p\oplus q}
$$

**Biconditional definition:**

$$
\boxed{p\iff q\equiv(p\Rightarrow q)\land(q\Rightarrow p)}
$$

**Remember:**
- Negation inside the biconditional = opposite truth values.
- Negation outside the biconditional = XOR.

# Open Proposition

An open proposition (propositional function, predicate) is a statement in which one (or more) variables occur

## Quantifiers

![Universal Quantifier](images/universal-quantifier.png)

![Existential Quantifier](images/existential-quantifier.png)

![Uniqueness Quantifier](images/uniqueness-quantifier.png)

## Quantifiers with finite domains

![Quantifiers with finite domains](images/q-with-finite-domains.png)

![Quantification over finite domains](images/q-over-finite-domains.png)

## Quantifiers with restricted domains

![Quantifiers with restricted domains](images/q-with-restricted-domains.png)

## Negating quantifiers

![Negating quantifiers](images/de-morgan-quantifiers.png)

## Nested quantifiers

![Nested quantifiers](images/nested-quantifiers.png)

### Order of nested quantifiers

![Order of nested quantifiers](images/order-of-nested-q.png)

### Negating nested quantifiers

![Negating nested quantifiers](images/negating-nested-q.png)

# Proofs

## Definition of proof

![Definition of proof](images/definition-of-proof.png)

## Prove p AND q

![How to prove p and q](images/prove-p-and-q.png)

## Prove p OR q

![How to prove p or q](images/prove-p-or-q.png)

## Even and Odd numbers

![Even and odd numbers](images/even-odd.png)

## Prove p IMPLIES q

### Direct

![Direct proof](images/prove-p-impl-q-direct.png)

### Contraposition

![By Contraposition](images/prove-p-impl-q-contrap.png)

### Contradiction

![Pigeonhole principle](images/prove-p-impl-q-contrad.png)

![By contradiction](images/prove-p-impl-q-contrad-2.png)

## Prove p EQUIVALENT q

![Direct, double implication](images/prove-p-equiv-q.png)

## Proofs to be continued

Continue with proofs here

# Recursive definitions

## 1. What is a recursive definition?

A recursive definition defines a sequence using:

1. **Initial value(s):** where the sequence starts.
2. **Recursive rule:** how to calculate the next value using previous value(s).

## 2. General structure

A recursive definition often looks like this:

$$
a_n =
\begin{cases}
\text{initial value}, & n = 0 \\
\text{recursive formula}, & n \geq 1
\end{cases}
$$

- $a_n$: the value at position $n$.
- $a_{n-1}$: the previous value.
- $n$: the position in the sequence.

## 3. Example

$$
a_n =
\begin{cases}
2, & n = 0 \\
a_{n-1}+3, & n \geq 1
\end{cases}
$$

**First row — starting value:**

$$
a_0=2
$$

**Second row — recursive rule:**

$$
a_n=a_{n-1}+3
$$

This means: take the previous value and add 3.

## 4. Calculate the sequence

| Position | Calculation | Value |
|---|---|---|
| $a_0$ | Given | 2 |
| $a_1$ | \(2+3\) | 5 |
| $a_2$ | \(5+3\) | 8 |
| $a_3$ | \(8+3\) | 11 |
| $a_4$ | \(11+3\) | 14 |

The sequence is:

$$
2,\ 5,\ 8,\ 11,\ 14,\ldots
$$

## 5. How to approach a recursive definition

1. Find the initial value(s).
2. Identify the recursive formula.
3. Start with the initial value.
4. Substitute the previous value into the formula.
5. Repeat to calculate the next values.

## 6. Important notation

| Notation | Meaning |
|---|---|
| $a_n$ | Current value |
| $a_{n-1}$ | Previous value |
| $a_{n-2}$ | Value two positions before |
| $n=0$ | Starting position |
| $n\geq1$ | Position 1 or higher |

**Remember:** The first part tells you where to start. The second part tells you how to continue.


**Example:**

$$
a_n =
\begin{cases}
n, & 0\leq n\leq 2\\
2a_{n-3}-a_{n-2}+a_{n-1}, & n\geq 3
\end{cases}
$$

**Solution:**

Initial values:

$$
a_0=0,\quad a_1=1,\quad a_2=2
$$

Apply the recursive formula:

$$
\begin{aligned}
a_3 &= 2a_0-a_1+a_2=1\\
a_4 &= 2a_1-a_2+a_3=1\\
a_5 &= 2a_2-a_3+a_4=4
\end{aligned}
$$

**Sequence:**

$$
0,\ 1,\ 2,\ 1,\ 1,\ 4,\ldots
$$

# Matrices

### 1. Matrix Addition

Add corresponding elements (same position) together.

$$
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
+
\begin{bmatrix}
e&f\\
g&h
\end{bmatrix}
=
\begin{bmatrix}
a+e&b+f\\
c+g&d+h
\end{bmatrix}
$$

### 2. Matrix Multiplication

Multiply each row of the first matrix by each column of the second matrix, then add the products.

$$
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
\cdot
\begin{bmatrix}
e&f\\
g&h
\end{bmatrix}
=
\begin{bmatrix}
ae+bg&af+bh\\
ce+dg&cf+dh
\end{bmatrix}
$$

### 3. Boolean Matrix OR (∨)

Compare corresponding elements. The result is 1 if at least one element is 1; otherwise, it is 0.

$$
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
\vee
\begin{bmatrix}
e&f\\
g&h
\end{bmatrix}
=
\begin{bmatrix}
a\vee e&b\vee f\\
c\vee g&d\vee h
\end{bmatrix}
$$

### 4. Boolean Matrix Multiplication (⊙)

Multiply corresponding row and column elements using AND (∧), then combine the results using OR (∨).

$$
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
\odot
\begin{bmatrix}
e&f\\
g&h
\end{bmatrix}
=
\begin{bmatrix}
(a\land e)\vee(b\land g)&(a\land f)\vee(b\land h)\\
(c\land e)\vee(d\land g)&(c\land f)\vee(d\land h)
\end{bmatrix}
$$

### 5. Matrix Transpose (Aᵀ)

Switch rows and columns. The first row becomes the first column, and the second row becomes the second column.

$$
\begin{bmatrix}
a&b&c\\
d&e&f
\end{bmatrix}^{T}
=
\begin{bmatrix}
a&d\\
b&e\\
c&f
\end{bmatrix}
$$

### 6. Symmetric Matrix

A matrix is symmetric if it is equal to its transpose. Elements mirrored across the main diagonal must be equal.

$$
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
=
\begin{bmatrix}
a&c\\
b&d
\end{bmatrix}
$$

Therefore:

$$
b=c
$$

### 7. Identity Matrix (I)

An identity matrix has 1s along the main diagonal and 0s everywhere else. Multiplying a compatible matrix by an identity matrix leaves it unchanged.

$$
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
\cdot
\begin{bmatrix}
1&0\\
0&1
\end{bmatrix}
=
\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
$$

![Identity Matrices](./images/identity-matrix-stuff.png)

![Identity Matrices 2](./images/identity-matrices-stuff2.png)

![Identity Matrices Solution](./images/identity-matrix-sol.png)

### Matrix rows, colums, graph

![Matrices graph](./images/matrices-graph.jpg)

## Definition

![Definition of matrix](./images/def-of-matrix.png)

## Transposition

![Transposition](./images/transposition-matrix.png)

## Pointwise Operations

### Sum of matrices

![Sum of matrices](./images/pointwise-ops.png)

![Sum of matrices](./images/pointwise-ops2.png)

### Matrix Multiplication

![Matrix Multiplication](./images/matrix-multiplication.png)

![Matrix Multiplication](./images/matrix-multiplication2.png)

![Matrix Multiplication](./images/matrix-multi.png)

## Neutral Matrices

![Neutral Matrices](./images/neutral-matrices.png)

## Boolean Matrices

![Boolean Matrices](./images/boolean-matrices.png)

## Matrix Exponentiation

![Matrix Exponentiation](./images/matrix-exponentiation.png)

# Sequences and Summation

## Definition

![Sequences Definition](./images/sequences-def.png)

## Geometric and Arithmetic Sequences

![Geometric and Arithmetic Sequences](./images/geo-ari-seq.png)

## Summations

# Sigma Notation (Summation)

The Greek letter Sigma (\(\sum\)) means **summation**, or adding values together.

## Basic example

$$
\sum_{i=1}^{5} i
$$

Means: Add all values of \(i\), starting at 1 and ending at 5.

$$
1+2+3+4+5=15
$$

## Understanding the notation

$$
\sum_{i=1}^{5} i^2
$$

| Part | Meaning |
|---|---|
| $\sum$ | Add everything |
| $i=1$ | Starting value |
| $5$ | Ending value |
| $i^2$ | Expression to calculate |

Substitute each value of \(i\):

$$
1^2+2^2+3^2+4^2+5^2=55
$$

## Another example

$$
\sum_{i=0}^{3}(2i+1)
$$

Substitute each value:

$$
1+3+5+7=16
$$

## Remember

- Lower number = where to start.
- Upper number = where to stop.
- Expression = what to calculate.
- Add all resulting values.
- Both starting and ending values are included.

## Sigma notation rules

### Sum of a constant

$$
\sum_{i=1}^{n}c=cn
$$

- $i$ = counter, increases with each iteration.
- $n$ = upper limit (where to stop).
- $c$ = constant added \(n\) times.

### Example

$$
\sum_{i=1}^{4}3=3+3+3+3=12
$$

### Constant multiplied by the index

$$
\sum_{i=1}^{n}ci=c\sum_{i=1}^{n}i
$$

Since $c$ is constant, it can be moved outside the summation.

$$
\sum_{i=1}^{4}3i
=3(1)+3(2)+3(3)+3(4)
=3(1+2+3+4)=30
$$

### Example

![Summations](./images/summations.png)

![Geometric and Arithmetic Sums](./images/geo-ari-sums.png)

# Expected Learning Outcome

![Expected Learning Outcome](images/expected-learning-outcome.png)
