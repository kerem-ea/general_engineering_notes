---
title: Complex Conjugation
tags:
  - math
---

# Complex Conjugation

(book section 4.2, pages 56-59)

## Definition (Definition 4.2.3, page 56)

Let $z = a + bi$ where $z \in \mathbb{C}$. By Definition 4.2.3, the **complex conjugate** of $z$ is defined as:

$$
\bar{z} = a - bi
$$

The [[functions|function]] $\mathbb{C} \to \mathbb{C}$ defined by $z \mapsto \bar{z}$ is called the **complex conjugation function**. It keeps the real part $\operatorname{Re}(z)$ unchanged and flips the sign of the imaginary part $\operatorname{Im}(z)$.

## Product with its Conjugate (Lemma 4.2.1 and Equation (4.1), page 56)

By Lemma 4.2.1 and Equation (4.1), multiplying a complex number by its conjugate always yields a non-negative real number:

$$
z \times \bar{z} = (a + bi)(a - bi) = a^2 + b^2
$$

This follows from the [[complex-arithmetic|multiplication]] rule with $c = a$ and $d = -b$. The result is real because the imaginary cross-terms cancel.

> [!note] Connection to the modulus
> Since $|z| = \sqrt{a^2 + b^2}$, this means $z \times \bar{z} = |z|^2$. This identity is the key reason conjugates are used in [[complex-arithmetic|complex division]].