# Divisibility

![Divisibility](./images/divisibility.png)

![Div](./images/div-num.png)

![Div2](./images/div-num2.png)

## Divisibility rules

### 0. Fundamentals

$$
a\mid b
$$

Means **a divides b**.

This is true if and only if there exists an integer $k$ such that:

$$
b=a\cdot k,\qquad k\in\mathbb Z
$$

### 1. Addition

$$
a\mid b \text{ and } a\mid c
\implies a\mid(b+c)
$$

### 2. Multiplication

$$
a\mid b
\implies a\mid(bc), \quad c\in\mathbb{Z}
$$

### 3. Transitivity

$$
a\mid b \text{ and } b\mid c
\implies a\mid c
$$

### 4. Linear combination

$$
a\mid b \text{ and } a\mid c
\implies a\mid(\ell b+mc), \quad \ell,m\in\mathbb{Z}
$$

### 5. Negative numbers

$$
a\mid b
\implies a\mid(-b)
$$

### 6. Subtraction

$$
a\mid b \text{ and } a\mid c
\implies a\mid(b-c)
$$

### WATCH OUT NOT TRUE

$$
a\mid b
\not\implies b\mid a
$$

$$
a\mid(b+c)
\not\implies a\mid b \text{ and } a\mid c
$$

$$
a\mid(bc)
\not\implies a\mid b \text{ or } a\mid c
$$

### Remember

- To prove TRUE: Use the definition and show that the result is a multiple of $a$.
- To prove FALSE: Find one counterexample.
- Divisibility does not automatically work backwards.

### How to prove whether a statement is true or false

- **To prove TRUE**: Start with the definition $b=ak$, where $k$ is an integer. Substitute and show that the result can also be written as $a$ multiplied by an integer.
- **To prove FALSE**: Find just ONE counterexample.


# Modular Arithmetic

## Lecture Slides

![Modular Arithmetic](./images/modular-arith.png)

![Add Congruences](./images/add-congruences.png)

![Add Congruences 2](./images/add-congruences2.png)

![Add Congruences 3](./images/mod-compute.png)

## Quick reference

### 1. Definition of congruence

$$
a\equiv b\pmod n
\iff
n\mid(a-b)
$$

### 2. Addition

If:

$a\equiv b\pmod n$

$c\equiv d\pmod n$

Then:

$$
a+c\equiv b+d\pmod n
$$

### 3. Subtraction

If:

$a\equiv b\pmod n$

$c\equiv d\pmod n$

Then:

$$
a-c\equiv b-d\pmod n
$$

### 4. Multiplication

If:

$a\equiv b\pmod n$

Then:

$$
ac\equiv bc\pmod n
$$

### 5. Multiplication of congruences

If:

$a\equiv b\pmod n$

$c\equiv d\pmod n$

Then:

$$
ac\equiv bd\pmod n
$$

### 6. Adding multiples of the modulus

$$
a+kn\equiv a\pmod n
$$

Where $k\in\mathbb{Z}$.

### 7. Changing modulus

If:

$a\equiv b\pmod n$

Then:

$$
a\equiv b\pmod d
$$

Provided that $d\mid n$.

### 8. Cancellation

$$
ac\equiv bc\pmod n
$$

Then:

$$
a\equiv b\pmod{\frac{n}{\gcd(c,n)}}
$$

### 9. Equal remainders

$$
a\bmod c=b\bmod c
\iff
a=b+kc
$$

Where $k\in\mathbb{Z}$.

### Exam tips

- **Prove TRUE:** Use the modular arithmetic rules to show the statement holds.
- **Prove FALSE:** Find one counterexample.
- **Addition/subtraction:** The moduli must be the same.
- **Multiplication:** You can multiply both sides without changing the modulus.
- **Cancellation:** Cancelling a common factor can change the modulus.
- **Changing modulus:** You can go from modulus $n$ to a divisor $d$ of $n$, but not automatically the other way around.

# Prime numbers

![Prime Numbers](./images/prime-numbers.png)

## Relatively prime (coprime)

Two integers are relatively prime if their **greatest common divisor (GCD) is 1**.

## Pairwise relatively prime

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
