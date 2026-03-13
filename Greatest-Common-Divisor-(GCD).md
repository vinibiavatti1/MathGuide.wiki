#### Definition

The **Greatest Common Divisor (GCD)** of two integers is the largest positive integer that divides both numbers without leaving a remainder.

$$
\gcd(a, b) = \max\\{d \in ℕ \mid d \mid a \text{ and } d \mid b\\}
$$

#### Finding the GCD

List all divisors of each number and identify the largest one they have in common.

$$
\gcd(12, 18): \quad \text{divisors of } 12 = \\{1, 2, 3, 4, 6, 12\\}, \quad \text{divisors of } 18 = \\{1, 2, 3, 6, 9, 18\\}
$$

$$
\gcd(12, 18) = 6
$$

#### Properties

- **Commutative**: $\gcd(a, b) = \gcd(b, a)$;
- **Identity**: $\gcd(a, 0) = a$;
- **Coprime numbers**: if $\gcd(a, b) = 1$, then $a$ and $b$ are said to be coprime.

#### Examples

$$
\gcd(12, 18) = 6, \quad \gcd(7, 13) = 1, \quad \gcd(100, 75) = 25
$$