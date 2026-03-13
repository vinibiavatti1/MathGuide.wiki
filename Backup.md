Primary sets are the primary building blocks of mathematics. They provide the foundation for arithmetic, algebra, and more advanced topics. The main hierarchy of sets is:

```math
ℕ \subset ℤ \subset ℚ \subset ℝ \subset ℂ
```

## Natural Numbers (ℕ)

Natural numbers are used for counting and ordering. They represent quantities of discrete objects and are the most basic numbers in mathematics. In this guide, we include zero as a natural number.

> Note: In some contexts, the set of natural numbers does not include zero and starts at $0$. However, in modern mathematics it is common to include $0$ in the set. In this guide, natural numbers will include $0$.

```math
0,1,2,3,4,5
```

## Integers (ℤ)

Integers extend the natural numbers by including negative numbers. They allow representation of quantities below zero, such as debt, temperature changes, or position relative to a reference point.

```math
-3,-2,-1,0,1,2,3
```

## Rational Numbers (ℚ)

Rational numbers are numbers that can be expressed as a fraction of two integers, where the denominator is not zero. This set includes integers, finite decimals, and repeating decimals.

```math
\frac{1}{2},\frac{-2}{3},2.25,-5
```

## Real Numbers (ℝ)

Real numbers include all rational and irrational numbers. They represent every possible point on the continuous number line and are commonly used to measure quantities such as length, time, and temperature.

```math
−3,0,\frac{1}{2},\sqrt{2},\pi,e
```

## Complex Numbers (ℂ)

Complex numbers extend the real numbers by introducing the imaginary unit $i$, which allows solutions to equations that have no real solutions. A complex number is composed of a real part and an imaginary part.

```math
2+3i,4-5i,-1+i
```

---

These sets are subgroups or special types of numbers within the main sets.

## Irrational Numbers (subset of ℝ)

Irrational numbers are real numbers that cannot be expressed as a fraction of two integers. Their decimal expansion is infinite and non-repeating.

```math
\sqrt{2},\pi,e,\sqrt{3}
```

## Imaginary Numbers (subset of ℂ)

Imaginary numbers are complex numbers whose real part is zero. They are multiples of the imaginary unit $i$ and are used to solve equations with no real solutions.

```math
i,2i,-3i
```

---

Arithmetic classifications are ways to group integers based on their properties. Instead of defining new number systems, they simply describe patterns that exist within the integers.

## Odd Numbers

Odd numbers are integers that are not divisible by 2. When divided by 2, they leave a remainder of 1. Odd numbers alternate with even numbers along the number line and can be expressed in the general form $2k+1$, where $k$ is an integer.

```math
-5, -3, -1, 1, 3, 5
```

## Even Numbers

Even numbers are integers that are divisible by 2 without remainder. They can be written in the form $2k$, where $k$ is an integer. Even numbers include both positive and negative integers as well as zero.

```math
-6, -4, -2, 0, 2, 4, 6
```

## Prime Numbers

Prime numbers are integers greater than 1 that have exactly two distinct positive divisors: 1 and the number itself. They cannot be expressed as a product of two smaller natural numbers. Prime numbers play a fundamental role in number theory because they are the basic building blocks of the integers.

```math
2, 3, 5, 7, 11
```

## Composite Numbers

Composite numbers are integers greater than 1 that have more than two positive divisors. This means they can be expressed as the product of two or more smaller integers. Every composite number can be factored into prime numbers.

```math
4, 6, 8, 9, 10
```

## Perfect Numbers

Perfect numbers are positive integers that are equal to the sum of their proper divisors, excluding the number itself. For example, the divisors of 6 are 1, 2, and 3, and their sum equals 6.

```math
6, 28, 496, 8128
```

---

Arithmetic operations are basic mathematical procedures used to combine numbers and produce new values. The four fundamental operations are **addition**, **subtraction**, **multiplication**, and **division**.

Some of these operations are closely related. In particular, **subtraction is the inverse of addition**, and **division is the inverse of multiplication**. This means one operation can undo the effect of the other.

In algebra, operations are often written using symbolic notation, which may differ slightly from everyday arithmetic notation.

## Addition

Addition is the operation of combining two or more numbers to obtain their total. The result of an addition is called the **sum**. It is commonly represented by the plus symbol.

```math
2 + 3 = 5
```

## Subtraction

Subtraction is the operation of removing one quantity from another. The result of a subtraction is called the **difference**. It is the inverse operation of **addition**, meaning it can undo the effect of an addition.

```math
5 - 3 = 2
```

## Multiplication

Multiplication represents repeated addition or scaling of a number. The result of a multiplication is called the **product**. In elementary arithmetic it is often written using the $\times$ symbol, but in algebra it is more common to use a dot or simply place variables next to each other.

```math
2 \cdot 3 = 6 \qquad ab = x
```

## Division

Division represents the process of splitting a quantity into equal parts or determining how many times one number fits into another. The result of a division is called the **quotient**. Division is the inverse operation of **multiplication**. In elementary arithmetic, division may also be written using the division symbol $\div$, although this notation is rarely used in algebra and higher mathematics. In algebra, division is commonly written using a fraction bar.

```math
\frac{6}{3} = 2
```

---

Power operations describe mathematical operations related to repeated multiplication and its inverse. The two main power operations are **exponentiation** and **roots**.

Exponentiation represents multiplying a number by itself multiple times, while roots represent the inverse process of determining which number, when raised to a certain power, produces a given value.

## Exponentiation

Exponentiation represents repeated multiplication of a number by itself. In an expression of the form $a^b$, the number $a$ is called the base and $b$ is called the exponent or power.

```math
2^3 = 2 \cdot 2 \cdot 2 = 8
```

## Roots

Roots represent the **inverse operation of exponentiation**. They determine which number, when raised to a given power, results in a specific value. The most common root is the square root, represented by the radical symbol. Roots can also have different degrees, such as the cube root.

```math
\sqrt{9} = 3 \qquad \sqrt[3]{8} = 2
```

<br>
Roots can also be expressed using fractional exponents. This relationship allows root expressions to be manipulated using the same exponent laws.

```math
\sqrt[n]{a}=a^{\frac{1}{n}}
```

## Exponent Laws

Exponent laws describe how powers behave when multiplied, divided, or raised again to another power. These rules allow expressions with exponents to be simplified and manipulated algebraically.

#### Product of Powers

When multiplying powers that have the same base, the exponents are added.

```math
a^m \cdot a^n = a^{m+n}
```

### Quotient of Powers

When dividing powers with the same base, the exponents are subtracted.

```math
\frac{a^m}{a^n} = a^{m-n}
```

### Power of a Power

When raising a power to another power, the exponents are multiplied.

```math
(a^m)^n = a^{m \cdot n}
```

### Power of a Product

A power applied to a product distributes to each factor.

```math
(ab)^n = a^n \cdot b^n
```

### Power of a Quotient

A power applied to a fraction distributes to both the numerator and the denominator.

```math
\left( \frac{a}{b} \right)^n = \frac{a^n}{b^n}
```

## Special Exponent Values

Some exponent values produce special behaviors that follow directly from the rules of exponentiation.

#### Exponent 1

Any number raised to the power of one equals the number itself

```math
a^1 = a
```

#### Exponent 0

Any non-zero number raised to the power of zero equals one

```math
a^0 = 1
```

#### Negative Exponents

A negative exponent represents the reciprocal of the positive exponent

```math
a^{-n} = \frac{1}{a^n}
```

---

Operator precedence defines the **order in which mathematical operations are evaluated** in an expression. When an expression contains multiple operators, precedence rules determine which operations are performed first. These rules ensure that mathematical expressions produce **consistent and unambiguous results**.

## Precedence Order

Operations at the same level of precedence are **evaluated from left to right** ($\rightarrow$). The standard order of operations in arithmetic is:

1. Parentheses
2. Exponents (Powers and Roots)
3. Multiplication and Division
4. Addition and Subtraction

```math
2 + 3 \cdot 4 = 2 + 12 = 14
```

## Parentheses

Parentheses can be used to override the normal precedence rules and force specific parts of an expression to be evaluated first.

```math
(2 + 3) \cdot 4 = 5 \cdot 4 = 20
```

---

Operator properties describe fundamental rules that determine how arithmetic operations behave. These properties make it possible to rearrange or simplify expressions while preserving their value. They are essential in algebra and appear frequently when manipulating mathematical expressions.

## Commutativity

The commutative property states that **changing the order of the operands does not change the result**. This property applies to **addition** and **multiplication**.

```math
a + b = b + a 
```
```math
a \cdot b = b \cdot a
```

## Associativity

The associative property states that **the way operands are grouped does not change the result** when performing repeated operations of the same type. This property also applies to **addition** and **multiplication**.

```math
(a + b) + c = a + (b + c)
```
```math
(a \cdot b) \cdot c = a \cdot (b \cdot c)
```

## Distributivity

The distributive property describes how **multiplication** distributes over **addition** or **subtraction**.

```math
a(b + c) = a \cdot b + a \cdot c
```
```math
2(x + 4) = 2x + 2 \cdot 4
```

## Identity Elements

An identity element is a value that **does not change a number when used in an operation**. For **addition**, the identity element is 0. For **multiplication**, the identity element is 1.

```math
a + 0 = a
```
```math
a \cdot 1 = a
```

## Additive Inverse

Multiplying a number by −1 produces its additive inverse, effectively changing its sign.

```math
a \cdot (-1) = -a
```
```math
-a \cdot (-1) = a
```

---

Sign rules describe how **positive and negative numbers interact during arithmetic operations**. These rules determine the sign of the result when numbers with different signs are combined.

## Multiplication and Division

For multiplication and division, the sign of the result follows a simple rule:

- Same signs produce a positive result
- Different signs produce a negative result

#### Multiplication

```math
3 \cdot 2 = 6
```
```math
3 \cdot (-2) = -6
```
```math
-3 \cdot 2 = -6
```
```math
-3 \cdot (-2) = 6
```

#### Division

```math
\frac{6}{3} = 2
```
```math
\frac{6}{-3} = -2
```
```math
\frac{-6}{3} = -2
```
```math
\frac{-6}{-3} = 2
```

## Addition and Subtraction

When adding or subtracting numbers, you can simplify by combining the joined signs:

```math
4 + (-3) = 4 - 3 = 1
```
```math
-4 + (-3) = -4 - 3 = -7
```

Fractions often require finding the **Greatest Common Divisor (GCD)** or **Least Common Multiple (LCM)** to simplify them or to perform addition and subtraction efficiently. These concepts help identify common denominators and reduce fractions to their simplest form.

## Greatest Common Divisor (GCD)

The **GCD** of two numbers is the **largest number that divides both numbers without leaving a remainder**. One way to find it is by listing the divisors of each number and selecting the largest one they have in common:

- **Divisors of 12**: 1, 2, 3, 4, **6**, 12
- **Divisors of 18**: 1, 2, 3, **6**, 9, 18

```math
GCD(12,18) = 6
```

## Least Common Multiple (LCM)

The **LCM** of two numbers is the **smallest number that is divisible by both numbers**. It is particularly useful for **adding or subtracting fractions with different denominators**. The **LCM** can be calculated using the **GCD**:

```math
LCM(a,b) = \frac{a \cdot b}{GCD(a,b)}
```

For example:

```math
LCM(6,4) = \frac{6 \cdot 4}{GCD(6,4)} = \frac{24}{2} = 12
```

---

Fractions are numbers expressed as a **numerator over a denominator**. They represent division and allow arithmetic operations on numbers that are not whole.

```math
\frac{a}{b}, \quad b \neq 0
```

## Simplifying Fractions

Fractions can often be simplified by dividing the numerator and denominator by their **Greatest Common Divisor (GCD)**:

```math
\frac{6}{8} \qquad GCD(6,8)=2 \qquad \frac{6 \div 2}{8 \div 2} = \frac{3}{4}
```

## Multiplication

To multiply fractions, **multiply the numerators together and the denominators together**:

```math
\frac{2}{3} \cdot \frac{3}{4} = \frac{2 \cdot 3}{3 \cdot 4} = \frac{6}{12} = \frac{1}{6}
```

## Division

Dividing by a fraction is the same as **multiplying by its reciprocal**. The reciprocal of a fraction is $\frac{a}{b} = \frac{b}{a}$:

```math
\frac{2}{3} \div \frac{3}{4} = \frac{2}{3} \cdot \frac{4}{3} = \frac{8}{9}
```

## Addition and Subtraction

If the denominators are the same, simply **add or subtract the numerators** while keeping the denominator:

```math
\frac{3}{12} + \frac{2}{12} = \frac{5}{12}
```

If the denominators are different, follow these steps:

```math
\frac{1}{4}+\frac{1}{6}=\frac{?}{?}
```
<br>

**Step 1**: Find the **Least Common Multiple (LCM)** of the denominators.

```math
LCM(4,6)=12
```
<br>

**Step 2**: Determine the **factor** for each denominator:

```math
\frac{12}{4} = 3 \qquad \frac{12}{6} = 2
```
<br>

**Step 3**: Multiply the **numerator and the denominator** by the **factor**:

```math
\frac{1}{4} = \frac{1 \cdot 3}{4 \cdot 3} = \frac{3}{12} \qquad \frac{1}{6} = \frac{1 \cdot 2}{6 \cdot 2} = \frac{2}{12}
```
<br>

**Step 4**: Add the fractions:

```math
\frac{3}{12} + \frac{2}{12} = \frac{5}{12}
```

## Integers as Fractions

An integer can always be written as a fraction with denominator 1. This allows integers to participate in fraction operations.

```math
a = \frac{a}{1}
```

Example:

```math
2 + \frac{3}{4} = \frac{2}{1} + \frac{3}{4}
```
