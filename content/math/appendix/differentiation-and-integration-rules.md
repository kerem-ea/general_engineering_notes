---
title: Differentiation and Integration Rules
tags:
  - math
---

# Differentiation and Integration Rules

(book appendix A.2, page 269; extended with standard integration rules for Chapter 13)

Reference summary of differentiation rules, standard derivatives, antiderivatives, and common integration techniques used throughout differential equations and analysis.

## 1. General Differentiation Rules

Let $f$ and $g$ be differentiable functions of $t$, and let $c \in \mathbb{R}$ be a constant (Appendix A.2, page 269):

| Rule | Formula | Notes |
| :--- | :--- | :--- |
| **Constant Multiple** | $(c \cdot f(t))' = c \cdot f'(t)$ | Linearity of differentiation |
| **Sum / Difference** | $(f(t) \pm g(t))' = f'(t) \pm g'(t)$ | Term-by-term differentiation |
| **Product Rule** | $(f(t) \cdot g(t))' = f'(t) \cdot g(t) + f(t) \cdot g'(t)$ | Used in Theorem 13.1.1 and Lemma 13.1.3 |
| **Quotient Rule** | $\left(\dfrac{f(t)}{g(t)}\right)' = \dfrac{f'(t) \cdot g(t) - f(t) \cdot g'(t)}{(g(t))^2}$ | Requires $g(t) \neq 0$ |
| **Chain Rule** | $(f(g(t)))' = f'(g(t)) \cdot g'(t)$ | Composition of differentiable functions |
| **Inverse Function** | $(f^{-1})'(y) = \dfrac{1}{f'(f^{-1}(y))}$ | Where $f'(f^{-1}(y)) \neq 0$ |

### Complex-Valued Differentiation

For a complex-valued function $f(t) = f_1(t) + i f_2(t)$ where $f_1, f_2 : \mathbb{R} \to \mathbb{R}$ are differentiable (Section 13.1, page 244):

$$
f'(t) = f_1'(t) + i f_2'(t)
$$

In particular, by Lemma 13.1.3, for any $\lambda \in \mathbb{C}$:

$$
\left(e^{\lambda t}\right)' = \lambda e^{\lambda t}
$$

## 2. Standard Derivatives

Here $a, c \in \mathbb{R}$ denote constants (with $a > 0$ for $a^t$ and $a \neq 1$ for $\log_a$), and $n \in \mathbb{R}$:

| Function $f(t)$ | Derivative $f'(t)$ | Domain / Condition |
| :--- | :--- | :--- |
| $c$ | $0$ | All $t \in \mathbb{R}$ |
| $at$ | $a$ | All $t \in \mathbb{R}$ |
| $t^n$ | $n t^{n-1}$ | $n \in \mathbb{R}$ (for $n < 1$, $t > 0$ or $t \neq 0$) |
| $\sqrt{t}$ | $\dfrac{1}{2\sqrt{t}}$ | $t > 0$ |
| $\dfrac{1}{t}$ | $-\dfrac{1}{t^2}$ | $t \neq 0$ |
| $e^t$ | $e^t$ | All $t \in \mathbb{R}$ |
| $e^{kt}$ | $k e^{kt}$ | $k \in \mathbb{C}$, all $t \in \mathbb{R}$ (Lemma 13.1.3) |
| $a^t$ | $\ln(a)\,a^t$ | $a > 0$, all $t \in \mathbb{R}$ |
| $\ln(t)$ | $\dfrac{1}{t}$ | $t > 0$ |
| $\ln\lvert t\rvert$ | $\dfrac{1}{t}$ | $t \neq 0$ |
| $\log_a(t)$ | $\dfrac{1}{t \ln(a)}$ | $t > 0,\ a > 0,\ a \neq 1$ |
| $\sin(t)$ | $\cos(t)$ | All $t \in \mathbb{R}$ |
| $\cos(t)$ | $-\sin(t)$ | All $t \in \mathbb{R}$ |
| $\tan(t)$ | $\dfrac{1}{\cos^2(t)} = 1 + \tan^2(t) = \sec^2(t)$ | $\cos(t) \neq 0$ |
| $\cot(t)$ | $-\dfrac{1}{\sin^2(t)} = -(1 + \cot^2(t)) = -\csc^2(t)$ | $\sin(t) \neq 0$ |
| $\sec(t)$ | $\sec(t)\tan(t)$ | $\cos(t) \neq 0$ |
| $\csc(t)$ | $-\csc(t)\cot(t)$ | $\sin(t) \neq 0$ |
| $\arcsin(t)$ | $\dfrac{1}{\sqrt{1 - t^2}}$ | $t \in (-1, 1)$ |
| $\arccos(t)$ | $-\dfrac{1}{\sqrt{1 - t^2}}$ | $t \in (-1, 1)$ |
| $\arctan(t)$ | $\dfrac{1}{1 + t^2}$ | All $t \in \mathbb{R}$ |
| $\sinh(t)$ | $\cosh(t)$ | All $t \in \mathbb{R}$ |
| $\cosh(t)$ | $\sinh(t)$ | All $t \in \mathbb{R}$ |
| $\tanh(t)$ | $\dfrac{1}{\cosh^2(t)} = 1 - \tanh^2(t)$ | All $t \in \mathbb{R}$ |

## 3. General Integration Properties

A function $F(t)$ is a **primitive function** (antiderivative) of $f(t)$ if $F'(t) = f(t)$ (Section 13.1, page 245). Every antiderivative differs by an additive constant $C \in \mathbb{R}$:

- **Linearity:**
  $$
  \int \bigl(a f(t) + b g(t)\bigr)\,dt = a \int f(t)\,dt + b \int g(t)\,dt, \quad a, b \in \mathbb{R}
  $$
- **Fundamental Theorem of Calculus:** If $F'(t) = f(t)$ on $[a, b]$, then:
  $$
  \int_a^b f(t)\,dt = F(b) - F(a), \qquad \frac{d}{dt}\int_a^t f(u)\,du = f(t)
  $$

## 4. Standard Indefinite Integrals (Antiderivatives)

In all formulas below, $C \in \mathbb{R}$ denotes an arbitrary integration constant and $a, k$ denote nonzero constants unless stated otherwise:

| Integrand $f(t)$ | Antiderivative $\int f(t)\,dt$ | Condition |
| :--- | :--- | :--- |
| $0$ | $C$ | All $t \in \mathbb{R}$ |
| $a$ | $at + C$ | $a \in \mathbb{R}$ |
| $t^n$ | $\dfrac{t^{n+1}}{n+1} + C$ | $n \neq -1$ |
| $\dfrac{1}{t}$ | $\ln\lvert t\rvert + C$ | $t \neq 0$ |
| $\dfrac{1}{\sqrt{t}}$ | $2\sqrt{t} + C$ | $t > 0$ |
| $e^t$ | $e^t + C$ | All $t \in \mathbb{R}$ |
| $e^{kt}$ | $\dfrac{1}{k}e^{kt} + C$ | $k \in \mathbb{C} \setminus \{0\}$ |
| $a^t$ | $\dfrac{a^t}{\ln(a)} + C$ | $a > 0,\ a \neq 1$ |
| $\ln(t)$ | $t\ln(t) - t + C$ | $t > 0$ |
| $\sin(t)$ | $-\cos(t) + C$ | All $t \in \mathbb{R}$ |
| $\cos(t)$ | $\sin(t) + C$ | All $t \in \mathbb{R}$ |
| $\sin(kt)$ | $-\dfrac{1}{k}\cos(kt) + C$ | $k \neq 0$ |
| $\cos(kt)$ | $\dfrac{1}{k}\sin(kt) + C$ | $k \neq 0$ |
| $\dfrac{1}{\cos^2(t)} = \sec^2(t)$ | $\tan(t) + C$ | $\cos(t) \neq 0$ |
| $\dfrac{1}{\sin^2(t)} = \csc^2(t)$ | $-\cot(t) + C$ | $\sin(t) \neq 0$ |
| $\tan(t)$ | $-\ln\lvert\cos(t)\rvert + C$ | $\cos(t) \neq 0$ |
| $\cot(t)$ | $\ln\lvert\sin(t)\rvert + C$ | $\sin(t) \neq 0$ |
| $\dfrac{1}{1 + t^2}$ | $\arctan(t) + C$ | All $t \in \mathbb{R}$ |
| $\dfrac{1}{a^2 + t^2}$ | $\dfrac{1}{a}\arctan\!\left(\dfrac{t}{a}\right) + C$ | $a \neq 0$ |
| $\dfrac{1}{\sqrt{1 - t^2}}$ | $\arcsin(t) + C$ | $\lvert t\rvert < 1$ |
| $\dfrac{1}{\sqrt{a^2 - t^2}}$ | $\arcsin\!\left(\dfrac{t}{a}\right) + C$ | $a > 0,\ \lvert t\rvert < a$ |
| $\dfrac{1}{t^2 - a^2}$ | $\dfrac{1}{2a}\ln\left\lvert\dfrac{t - a}{t + a}\right\rvert + C$ | $a \neq 0,\ t \neq \pm a$ |
| $\sinh(t)$ | $\cosh(t) + C$ | All $t \in \mathbb{R}$ |
| $\cosh(t)$ | $\sinh(t) + C$ | All $t \in \mathbb{R}$ |

## 5. Common Integration Techniques

### 1. Integration by Substitution ($u$-Substitution)

Reverses the chain rule. Set $u = g(t)$ so that $du = g'(t)\,dt$:

$$
\int f(g(t))\,g'(t)\,dt = \int f(u)\,du
$$

For definite integrals, update limits: $\int_a^b f(g(t))\,g'(t)\,dt = \int_{g(a)}^{g(b)} f(u)\,du$.

**Common special patterns:**
- Logarithmic derivative:
  $$
  \int \frac{g'(t)}{g(t)}\,dt = \ln|g(t)| + C
  $$
- Exponential composite (used in Example 13.1.2b):
  $$
  \int g'(t) e^{g(t)}\,dt = e^{g(t)} + C
  $$

### 2. Integration by Parts (Partial Integration)

Reverses the product rule $(u(t)v(t))' = u'(t)v(t) + u(t)v'(t)$:

$$
\int u(t) v'(t)\,dt = u(t)v(t) - \int u'(t)v(t)\,dt
$$

For definite integrals:

$$
\int_a^b u(t) v'(t)\,dt = \Big[u(t)v(t)\Big]_a^b - \int_a^b u'(t)v(t)\,dt
$$

**LIATE guideline for choosing $u(t)$** (ordered from highest priority to choose as $u$):
1. **L**ogarithmic ($\ln t$)
2. **I**nverse trigonometric ($\arctan t, \arcsin t$)
3. **A**lgebraic / Polynomial ($t^n$)
4. **T**rigonometric ($\sin t, \cos t$)
5. **E**xponential ($e^{kt}$)

**Frequently recurring ODE integrals via integration by parts:**

$$
\int t e^{kt}\,dt = \left(\frac{t}{k} - \frac{1}{k^2}\right) e^{kt} + C, \quad k \neq 0
$$

$$
\int e^{at}\cos(bt)\,dt = \frac{e^{at}\bigl(a\cos(bt) + b\sin(bt)\bigr)}{a^2 + b^2} + C, \quad a^2 + b^2 \neq 0
$$

$$
\int e^{at}\sin(bt)\,dt = \frac{e^{at}\bigl(a\sin(bt) - b\cos(bt)\bigr)}{a^2 + b^2} + C, \quad a^2 + b^2 \neq 0
$$

*(Tip: The last two integrals can also be evaluated immediately without double integration by parts using the complex exponential method below.)*

### 3. Complex Exponential Method (Euler's Formula & Lemma 13.1.3)

Using Euler's formula (Equation (4.7), page 65) and Lemma 13.1.3 (page 248):

1. **Products of $\sin$ and $\cos$** (Equation (4.9), Example 4.5.1, page 65):
   Rewrite using $\cos(t) = \frac{e^{it} + e^{-it}}{2}$ and $\sin(t) = \frac{e^{it} - e^{-it}}{2i}$, expand, and convert back to single harmonics before integrating.
2. **Damped oscillations $\int e^{at}\cos(bt)\,dt$ and $\int e^{at}\sin(bt)\,dt$:**
   Since $e^{(a+ib)t} = e^{at}(\cos(bt) + i\sin(bt))$ (Definition 4.4.1):
   $$
   \int e^{(a+ib)t}\,dt = \frac{1}{a+ib}e^{(a+ib)t} + C = \frac{a - ib}{a^2 + b^2}e^{at}\bigl(\cos(bt) + i\sin(bt)\bigr) + C
   $$
   Taking the real and imaginary parts directly yields $\int e^{at}\cos(bt)\,dt$ and $\int e^{at}\sin(bt)\,dt$.

### 4. Trigonometric Identities for Integration

- **Pythagorean:** $\sin^2(t) + \cos^2(t) = 1$, $\ 1 + \tan^2(t) = \frac{1}{\cos^2(t)}$
- **Power-reduction (half-angle):**
  $$
  \sin^2(t) = \frac{1 - \cos(2t)}{2}, \qquad \cos^2(t) = \frac{1 + \cos(2t)}{2}
  $$
- **Product-to-sum:**
  $$
  \sin(at)\cos(bt) = \frac{1}{2}\bigl(\sin((a+b)t) + \sin((a-b)t)\bigr)
  $$
  $$
  \cos(at)\cos(bt) = \frac{1}{2}\bigl(\cos((a+b)t) + \cos((a-b)t)\bigr)
  $$
  $$
  \sin(at)\sin(bt) = \frac{1}{2}\bigl(\cos((a-b)t) - \cos((a+b)t)\bigr)
  $$

### 5. Partial Fraction Decomposition (Rational Functions)

To integrate $\int \frac{P(t)}{Q(t)}\,dt$ where $P, Q \in \mathbb{R}[t]$:
1. If $\deg(P) \ge \deg(Q)$, apply polynomial long division (Section 5.5, page 85) to write $\frac{P(t)}{Q(t)} = q(t) + \frac{r(t)}{Q(t)}$ with $\deg(r) < \deg(Q)$.
2. Factor $Q(t)$ into real linear factors $(t - \lambda)^m$ and irreducible real quadratic factors $(t^2 + pt + q)^k$ (guaranteed by Corollary 5.6.4, page 90).
3. Decompose $\frac{r(t)}{Q(t)}$ into partial fractions:
   - Each factor $(t - \lambda)^m$ contributes $\frac{A_1}{t-\lambda} + \frac{A_2}{(t-\lambda)^2} + \cdots + \frac{A_m}{(t-\lambda)^m}$.
   - Each irreducible quadratic factor $(t^2 + pt + q)^k$ contributes $\frac{B_1 t + C_1}{t^2 + pt + q} + \cdots + \frac{B_k t + C_k}{(t^2 + pt + q)^k}$.
4. Integrate each term using power, logarithm, or $\arctan$ rules (completing the square on irreducible quadratics).

## Related Notes

- [[exponential-and-logarithm|Exponential and Logarithm Functions]]
- [[inverse-trigonometric-functions|Inverse Trigonometric Functions]]
- [[eulers-formula|Euler's Formula]]
- [[linear-first-order-differential-equations|Linear First-Order Differential Equations]]
