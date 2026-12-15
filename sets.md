# Quick reference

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

# Rules for the empty set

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

## Additional rules

$$
|\emptyset| = 0
$$

The empty set has zero elements.

$$
\emptyset \subseteq A
$$

The empty set is a subset of every set, including itself.

## Remember

If you need to create pairs, combinations, or intersections with an empty set, the result is empty because there are no elements to work with.

## Any set S with empty element of S

![Empty set thing](./images/empty-set-thing.png)

# Basics

## Definition

![Definition of Set](images/sets-definition.png)

## Set Builder Notation

![Set builder Notation](images/set-builder-notation.png)

## Venn Diagrams

![Venn Diagrams](images/venn-diagrams.png)

## Cardinality

![Cardinality](images/cardinality-sets.png)

## Equality, Subset, Superset

![Equality, Subset, Superset](images/eq-subset-superset.png)

## Power Set

![Power Set](images/power-set.png)

# Set Operators

## Union

![Union](images/union.png)

## Intersection

![Intersection](images/intersection.png)

## Difference

![Difference](images/difference.png)

## Complement

![Complement](images/complement.png)

# Set Identities

![Set Identities](images/set-identities.png)

# Tuple

![Tuple definition](images/tuple-definition.png)

![Cartesion Product](images/cartesian-product.png)

# Relations

## Injective, surjective, bijective

The easiest way to understand these three is to think about inputs and outputs.

![Input output](./images/input-function-output.png)

### Injective (one-to-one)

**Every input must produce a unique output.**

![Injective - Not Injective](./images/injective-notinj.png)

### Surjective (onto)

**Every possible output in the codomain must be reached.**

Every possible output can be reached.

Surjective does NOT mean every output is reached exactly once. It only means every output is reached at least once.

### Bijective

Bijective means every output has exactly ONE corresponding input.

Both injective and surjective

## Definition

![Relations](./images/relations-1.png)

## Representation of Finite Relations

![Relations](./images/repr-relation-1.png)

![Relations](./images/repr-relations-2.png)

## Functions

![Set Funct](./images/set-func-1.png)

![Set Funct 2](./images/set-func-2.png)

![Injective](./images/injective.png)

![Surjective](./images/surjective.png)

![Bijective](./images/bijective.png)

![Func](./images/relation-is-func.png)

## Relation

![Relation on a Set](./images/rel-on-set.png)

![Relation on a Set Example](./images/rel-on-set-example.png)

## Relation quick reference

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

### Inverse Function

$g(x)$ takes an input and transforms it into an output.

$g^{-1}(x)$ takes that output and transforms it back into the original input.

When it says "The function $g^{-1}(x)$ is defined", it means that the exercise is introducing or specifying the inverse function of $g$.

## Operations on Relations

![Composition of Rel](./images/composition-of-rel.png)

![Composition of Rel](./images/composition-of-rel2.png)

![Composition of Funcs](./images/comp-of-funcs.png)

## Properties of Relations on a Set

### Quick reference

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
