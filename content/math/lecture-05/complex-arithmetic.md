---
title: Complex Arithmetic
tags:
  - math
---

# Complex Arithmetic

(book section 4.2, pages 54-58)

Let $a, b, c, d \in \mathbb{R}$ and $z, w \in \mathbb{C}$ where $z = a + bi$ and $w = c + di$. Complex arithmetic satisfies the standard associative, commutative, and distributive laws (Theorem 4.2.2, page 58) with identity elements $0, 1$ and additive/multiplicative inverses (Theorem 4.2.3, page 58).

## Addition (Definition 4.2.1, page 54)

To add two complex numbers, add the real parts and the imaginary parts separately:

$$
z + w = (a + bi) + (c + di) = (a + c) + (b + d)i
$$

## Subtraction (Definition 4.2.1, page 54)

To subtract, subtract the real parts and imaginary parts separately:

$$
z - w = (a + bi) - (c + di) = (a - c) + (b - d)i
$$

## Multiplication (Definition 4.2.2, page 55)

To multiply, expand the product and use $i^2 = -1$ to simplify:

$$
z \times w = (a + bi)(c + di) = ac + adi + bci + bdi^2 = (ac - bd) + (ad + bc)i
$$

## Division (Equations (4.2) and (4.3), page 57)

**Dividing by a real number** $c \in \mathbb{R} \setminus \{0\}$ simply scales both parts:

$$
\frac{a + bi}{c} = \frac{a}{c} + \frac{b}{c}i
$$

**Dividing by a complex number** $w = c + di \neq 0$ (Equations (4.2) and (4.3)) is done by multiplying numerator and denominator by the [[complex-conjugation|complex conjugate]] $\bar{w} = c - di$, using Lemma 4.2.1 ($w\bar{w} = c^2 + d^2$):

$$
\frac{a + bi}{c + di} = \frac{(a + bi)(c - di)}{(c + di)(c - di)} = \frac{(ac + bd) + (bc - ad)i}{c^2 + d^2}
$$

Separating real and imaginary parts gives the standard form:

$$
\frac{a + bi}{c + di} = \frac{ac + bd}{c^2 + d^2} + \frac{bc - ad}{c^2 + d^2}i, \qquad c^2 + d^2 \neq 0
$$

> [!note] Why the conjugate works
> The denominator $(c + di)(c - di) = c^2 + d^2$ is always a positive real number (when $w \neq 0$), so dividing by it is just ordinary real division.