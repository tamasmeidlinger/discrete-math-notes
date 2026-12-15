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

# Sets

## Quick reference

| Set Relation / Operation | Symbol | Meaning | Example |
|---|---|---|---|
| Subset | $A \subseteq B$ | Every element of A is also in B. | $A = \{1,2\}, B = \{1,2,3\}$ |
| Proper Subset | $A \subset B$ or $A \subsetneq B$ | A is a subset of B, but A is not equal to B. | $A = \{1,2\}, B = \{1,2,3\}$ |
| Equality of Sets | $A = B$ | Both sets contain exactly the same elements. | $A = \{1,2,3\}, B = \{3,2,1\}$ |
| Disjoint Sets | $A \cap B = \varnothing$ | The sets have no elements in common. | $A = \{1,2\}, B = \{3,4\}$ |
| Overlapping Sets | $A \cap B \neq \varnothing$ | The sets have at least one element in common. | $A = \{1,2,3\}, B = \{3,4,5\}$ |
| Union | $A \cup B$ | All elements in A or B, without duplicates. | $A = \{1,2\}, B = \{2,3\} \Rightarrow A \cup B = \{1,2,3\}$ |
| Intersection | $A \cap B$ | Elements common to both sets. | $A = \{1,2,3\}, B = \{3,4\} \Rightarrow A \cap B = \{3\}$ |
| Set Difference | $A \setminus B$ | Elements in A that are not in B. | $A = \{1,2,3\}, B = \{3,4\} \Rightarrow A \setminus B = \{1,2\}$ |
| Empty Set | $\varnothing$ | A set containing no elements. | $A = \varnothing$ |
| Universal Set | $U$ | The set containing all elements under consideration. | $U = \{1,2,3,4,5\}$ |

| Number Set | Symbol | Meaning | Example |
|---|---|---|---|
| Natural Numbers | $\mathbb{N}$ | Positive whole numbers, sometimes including zero depending on convention. | $\{1,2,3,4,5,\ldots\}$ |
| Whole Numbers | $\mathbb{W}$ | Non-negative integers, including zero. | $\{0,1,2,3,4,\ldots\}$ |
| Integers | $\mathbb{Z}$ | All positive and negative whole numbers, including zero. | $\{\ldots,-3,-2,-1,0,1,2,3,\ldots\}$ |
| Rational Numbers | $\mathbb{Q}$ | Numbers that can be expressed as a fraction of two integers, where the denominator is non-zero. | $\{\frac{1}{2},-\frac{3}{4},2,0.25,\ldots\}$ |
| Irrational Numbers | $\mathbb{I}$ | Numbers that cannot be expressed as a fraction of two integers. | $\{\sqrt{2},\pi,e,\ldots\}$ |
| Real Numbers | $\mathbb{R}$ | All rational and irrational numbers. | $\{-2,0,\frac{1}{2},\sqrt{2},\pi,\ldots\}$ |
| Complex Numbers | $\mathbb{C}$ | Numbers consisting of a real part and an imaginary part. | $\{2+3i,-1+2i,4,\ldots\}$ |

## Rules for the empty set

| Expression | Result |
|---|---|
| $A \cup \emptyset$ | $A$ |
| $A \cap \emptyset$ | $\emptyset$ |
| $A \setminus \emptyset$ | $A$ |
| $\emptyset \setminus A$ | $\emptyset$ |
| $A \times \emptyset$ | $\emptyset$ |
| $\emptyset \times A$ | $\emptyset$ |
| $A \cup A$ | $A$ |
| $A \cap A$ | $A$ |

### Additional rules

$$
|\emptyset| = 0
$$

The empty set has zero elements.

$$
\emptyset \subseteq A
$$

The empty set is a subset of every set, including itself.

### Remember

If you need to create pairs, combinations, or intersections with an empty set, the result is empty because there are no elements to work with.

### Any set S with empty element of S

![Empty set thing](./images/empty-set-thing.png)

## Basics

### Definition

![Definition of Set](images/sets-definition.png)

### Set Builder Notation

![Set builder Notation](images/set-builder-notation.png)

### Venn Diagrams

![Venn Diagrams](images/venn-diagrams.png)

### Cardinality

![Cardinality](images/cardinality-sets.png)

### Equality, Subset, Superset

![Equality, Subset, Superset](images/eq-subset-superset.png)

### Power Set

![Power Set](images/power-set.png)

## Set Operators

### Union

![Union](images/union.png)

### Intersection

![Intersection](images/intersection.png)

### Difference

![Difference](images/difference.png)

### Complement

![Complement](images/complement.png)

## Set Identities

![Set Identities](images/set-identities.png)

## Tuple

![Tuple definition](images/tuple-definition.png)

![Cartesion Product](images/cartesian-product.png)

## Relations

### Injective, surjective, bijective

The easiest way to understand these three is to think about inputs and outputs.

![Input output](./images/input-function-output.png)

#### Injective (one-to-one)

**Every input must produce a unique output.**

![Injective - Not Injective](./images/injective-notinj.png)

#### Surjective (onto)

**Every possible output in the codomain must be reached.**

Every possible output can be reached.

Surjective does NOT mean every output is reached exactly once. It only means every output is reached at least once.

#### Bijective

Bijective means every output has exactly ONE corresponding input.

Both injective and surjective

### Definition

![Relations](./images/relations-1.png)

### Representation of Finite Relations

![Relations](./images/repr-relation-1.png)

![Relations](./images/repr-relations-2.png)

### Functions

![Set Funct](./images/set-func-1.png)

![Set Funct 2](./images/set-func-2.png)

![Injective](./images/injective.png)

![Surjective](./images/surjective.png)

![Bijective](./images/bijective.png)

![Func](./images/relation-is-func.png)

### Relation

![Relation on a Set](./images/rel-on-set.png)

![Relation on a Set Example](./images/rel-on-set-example.png)

### Relation quick reference

Given:

$$
f(x)=x+2
$$

$$
g(x)=x^2
$$

**Calculate $(f \circ g)(x)$**

This means:

$$
(f \circ g)(x)=f(g(x))
$$

**Calculate $(g \circ f)(x)$**

This means:

$$
(g \circ f)(x)=g(f(x))
$$

### Invertse Function

$g(x)$ takes an input and transforms it into an output.

$g^{-1}(x)$ takes that output and transforms it back into the original input.

When it says "The function $g^{-1}(x)$ is defined", it means that the exercise is introducing or specifying the inverse function of $g$.

### Operations on Relations

![Composition of Rel](./images/composition-of-rel.png)

![Composition of Rel](./images/composition-of-rel2.png)

![Composition of Funcs](./images/comp-of-funcs.png)

### Properties of Relations on a Set

#### Quick reference

**1. Reflexive**: Every element must point to itself.

**2. Irreflexive**: No element is allowed to point to itself.

**3. Symmetric**:

If an arrow exists from \(a\) to \(b\), the opposite arrow must also exist from \(b\) to \(a\).

If even ONE arrow is missing its opposite → not symmetric.

**4. Antisymmetric**:

If two **different** elements point to each other, the relation is **NOT** antisymmetric.

If $a \to b$ exists, $b \to a$ cannot exist when $a\neq b$.

**5. Transitivity**

**Transitive** means that if an element points to a second element, and that second element points to a third element, then the first element must also point to the third.

Example:
- $a \to b$
- $b \to c$
- Therefore, $a \to c$ must exist.

If even ONE such required arrow is missing → not transitive.


![Set prop 1](./images/set-prop-1.png)

![Set prop 2](./images/set-prop-2.png)

![Set prop 3](./images/set-prop-3.png)

### Closure of a relation

![Closure stuff](./images/closure-stuff.png)


![Closure Rel](./images/closure-rel.png)

![Closure Rel 2](./images/closure-rel2.png)

![Closure Rel 3](./images/closure-rel3.png)

### Partial Order - Poset

![Partial Order](./images/partial-order.png)

### Hasse diagrams

![Normal](./images/hasse-normal.png)

![No reflex](./images/hasse-no-reflex.png)

![No trans](./images/hasse-no-trans.png)

![Orient](./images/hasse-orient.png)

### Special Elements

![Special Elements](./images/special-elements.png)

### Special Subsets

![Special Subsets](./images/special-subsets.png)

### Total order

![Total Order](./images/total-order.png)

![Total Order](./images/total-order2.png)

### Equivalence Relations

![Equivalence Relations](./images/equi-sets.png)

![Equivalence Relations 2](./images/equi-sets2.png)

![Equivalence Classes](./images/equi-classes.png)

![Equivalence Relations 3](./images/equi-sets3.png)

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

# Number Theory

## Divisibility

![Divisibility](./images/divisibility.png)

![Div](./images/div-num.png)

![Div2](./images/div-num2.png)

## Modular Arithmetic

![Modular Arithmetic](./images/modular-arith.png)

![Add Congruences](./images/add-congruences.png)

![Add Congruences 2](./images/add-congruences2.png)

![Add Congruences 3](./images/mod-compute.png)

## Prime numbers

![Prime Numbers](./images/prime-numbers.png)

### Relatively prime (coprime)

Two integers are relatively prime if their **greatest common divisor (GCD) is 1**.

### Pairwise relatively prime

A set of integers is pairwise relatively prime if **every possible pair of numbers is relatively prime**.

Consider the set:

$$
\{8,15,7\}
$$

We need to check all possible pairs:

| Pair | GCD | Relatively prime? |
|---|---:|---|
| 8 and 15 | 1 | Yes |
| 8 and 7 | 1 | Yes |
| 15 and 7 | 1 | Yes |

All pairs have a GCD of 1.

Therefore, the set is **pairwise relatively prime**.


## Important theorem

![Imp theo](./images/imp-theo.png)

## Greatest Common Divisor

![Greatest Common Divisor](./images/greatest-common-divisor.png)

## Least Common Multiple

$$
\boxed{\operatorname{LCM}(a,b)=\frac{|a\cdot b|}{\operatorname{GCD}(a,b)}}
$$

![Least Common Multiple](./images/least-common-multiple.png)

## Euclidean Algorithm

![Euclidean Algorithm](./images/euclidean-algo.png)

![Euclidean Algorithm 2](./images/euclidean-algo2.png)

## Division of Congruences

![Div of Congruences](./images/div-of-congruences.png)

## Linear Congruence

![Linear Congruence](./images/linear-congruence.png)

## Multiplicative Inverse

**A number has an inverse modulo x if gcd(number, x) = 1**

![Multiplicative Inverse](./images/multiplicative-inverse.png)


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
