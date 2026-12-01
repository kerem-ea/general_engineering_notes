---
title: "04. Complex Numbers, Polar Form & Exponential"
tags:
  - trimmed_down_math
---

# 04. Complex Numbers, Polar Form & Exponential

(book section 4.1-4.6, pages 51-71; full notes: [[math/lecture-05/index|Lecture 5]], [[math/lecture-07/index|Lecture 7]])

## Basics, Arithmetic & Conjugation (Definitions 4.1.1-4.2.3, pages 52-58)

- **$\mathbb{C}$ (Definition 4.1.1):** $\mathbb{C} = \{a + bi \mid a, b \in \mathbb{R}\}$ with $i^2 = -1$, $\operatorname{Re}(z)=a$, $\operatorname{Im}(z)=b$.
- **Addition / Multiplication (Definitions 4.2.1-4.2.2):** $(a+bi)+(c+di)=(a+c)+(b+d)i$; $(a+bi)(c+di)=(ac-bd)+(ad+bc)i$. Satisfies standard field laws and inverses (Theorems 4.2.2 & 4.2.3, page 58).
- **Complex conjugate (Definition 4.2.3, page 56):** $\bar{z} = a - bi$.
- **Key norm identity (Lemma 4.2.1 & Eq (4.1), page 56):** $z\bar{z} = a^2 + b^2 = |z|^2$.
- **Division (Eqs (4.2)-(4.3), page 57):** Multiply numerator and denominator by $\bar{w}$:
  $$\frac{a+bi}{c+di} = \frac{(a+bi)(c-di)}{c^2+d^2} = \frac{ac+bd}{c^2+d^2} + \frac{bc-ad}{c^2+d^2}i \quad (w \neq 0)$$

## Modulus, Principal Argument & Polar Form (Theorem 4.3.1, Definition 4.6.1, pages 59-67)

- **Equations (4.4)-(4.6):** $|z| = \sqrt{a^2 + b^2}$, $\operatorname{Re}(z) = |z|\cos\arg z$, $\operatorname{Im}(z) = |z|\sin\arg z$, $\tan\arg z = b/a$ ($a \neq 0$).
- **Polar form (Eq (4.5), Definition 4.6.1):** $z = |z|e^{i\arg z} = r(\cos\alpha + i\sin\alpha)$.
- **Principal Argument $\operatorname{Arg}(z) \in (-\pi, \pi]$ (Theorem 4.3.1, page 60)** for $z = a + bi \neq 0$ ($\operatorname{Arg}(0)$ undefined):
  $$\operatorname{Arg}(z) = \begin{cases} \arctan(b/a) & a > 0 \text{ (Q1, Q4)} \\ \pi/2 & a = 0,\, b > 0 \\ \arctan(b/a) + \pi & a < 0,\, b \ge 0 \text{ (Q2, neg. real axis)} \\ -\pi/2 & a = 0,\, b < 0 \\ \arctan(b/a) - \pi & a < 0,\, b < 0 \text{ (Q3)} \end{cases}$$

**MC Trap:** Always check the quadrant of $(a, b)$ before using $\arctan(b/a)$! If $a < 0$, $\arctan(b/a)$ alone is off by $\pm\pi$.

## Complex Exponential, Euler & De Moivre (Sections 4.4-4.6, pages 63-70)

- **Complex exponential (Definition 4.4.1, page 63):** $e^{a+bi} = e^a(\cos b + i\sin b)$.
- **Laws (Lemma 4.4.1, Theorem 4.4.2, Eq (4.10), pages 64, 68):**
  - $e^z \neq 0$ for all $z \in \mathbb{C}$, $e^{z_1}e^{z_2} = e^{z_1+z_2}$, $1/e^z = e^{-z}$, $(e^z)^n = e^{nz}$ ($n \in \mathbb{Z}$).
  - $|e^z| = e^{\operatorname{Re} z}$, $\arg(e^z) = \operatorname{Im} z$ (Eq (4.10)); $e^{z_1} = e^{z_2} \iff z_1 - z_2 = 2\pi k i$ ($k \in \mathbb{Z}$).
- **Euler's formula & trig inversion (Equations (4.7)-(4.9), page 65):**
  $$e^{it} = \cos t + i\sin t \quad (4.7), \qquad \cos t = \frac{e^{it}+e^{-it}}{2} \quad (4.8), \qquad \sin t = \frac{e^{it}-e^{-it}}{2i} \quad (4.9)$$
  **When to use Eqs (4.8)-(4.9):** Linearize products like $\sin(3t)\cos(t)$ before integrating.
- **De Moivre's formula (Theorem 4.5.1, pages 65-66):** $(\cos t + i\sin t)^n = \cos(nt) + i\sin(nt)$ ($\forall n \in \mathbb{Z}$).
- **Polar arithmetic (Theorem 4.6.2, page 69):** For $z_1 = r_1 e^{i\alpha_1}, z_2 = r_2 e^{i\alpha_2}$:
  $$z_1 z_2 = (r_1 r_2)e^{i(\alpha_1+\alpha_2)}, \qquad \frac{z_1}{z_2} = \frac{r_1}{r_2}e^{i(\alpha_1-\alpha_2)}, \qquad z^n = r^n e^{in\alpha}$$

### Solving Exponential Equations $e^z = w$ (Lemma 4.6.1, page 68)
By **Lemma 4.6.1**:
$$e^z = w \iff \begin{cases} \text{no solution} & \text{if } w = 0 \\ z = \ln|w| + (\operatorname{Arg}(w) + 2\pi p)i,\ p \in \mathbb{Z} & \text{if } w \neq 0 \end{cases}$$
**Open-ended recipe:** Write $w = |w|e^{i\operatorname{Arg}(w)}$ using Theorem 4.3.1, then apply Lemma 4.6.1 directly (keep $p \in \mathbb{Z}$ for **all** infinitely many solutions).
