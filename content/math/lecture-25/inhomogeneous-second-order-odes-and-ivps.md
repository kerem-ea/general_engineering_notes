---
title: Inhomogeneous Second-Order ODEs and Initial Value Problems
tags:
  - math
---

# Inhomogeneous Second-Order ODEs and Initial Value Problems

(book section 13.3, pages 260-261, 264-265)

By the Structural Theorem (**Corollary 13.3.2**, page 261), solving an inhomogeneous second-order linear ODE:

$$
f''(t) + a_1 \cdot f'(t) + a_0 \cdot f(t) = q(t)
$$

consists of two steps:
1. Find one particular solution $f_p(t)$ satisfying the inhomogeneous equation (for instance by the ansatz / guessing method, as in [[guessing-method-for-particular-solutions|Guessing Method for Particular Solutions]]).
2. Find the homogeneous general solution $f_h(t)$ of $f''(t) + a_1 f'(t) + a_0 f(t) = 0$ using [[homogeneous-second-order-odes|Theorems 13.3.3, 13.3.4, or 13.3.5]], and form $f(t) = f_p(t) + f_h(t)$.

## Worked Examples (Example 13.3.5, pages 264-265)

### 1. Linear Polynomial Forcing: $f''(t) - 5f'(t) + 6f(t) = t$
- **Homogeneous part:** From Example 13.3.2 (Theorem 13.3.3), $f_h(t) = c_1 e^{2t} + c_2 e^{3t}$.
- **Particular ansatz:** Try $f_p(t) = at + b$ ($a, b \in \mathbb{R}$), so $f_p'(t) = a$ and $f_p''(t) = 0$.
- Substituting into the ODE:
  $$
  0 - 5a + 6(at + b) = 6at + (-5a + 6b) = t
  $$
  Matching coefficients gives $6a = 1 \implies a = \frac{1}{6}$ and $-5\left(\frac{1}{6}\right) + 6b = 0 \implies b = \frac{5}{36}$.
- **General solution (Corollary 13.3.2 / Corollary 13.4.2):**
  $$
  f(t) = \frac{t}{6} + \frac{5}{36} + c_1 e^{2t} + c_2 e^{3t}, \qquad c_1, c_2 \in \mathbb{R}
  $$

### 2. Exponential Forcing (Given $f_p$): $f''(t) - 4f'(t) + 4f(t) = e^t$
- **Homogeneous part:** From Example 13.3.3 (Theorem 13.3.5), $f_h(t) = c_1 e^{2t} + c_2 t e^{2t}$.
- **Particular solution:** Verify $f_p(t) = e^t$ satisfies $e^t - 4e^t + 4e^t = e^t$.
- **General solution (Corollary 13.3.2):**
  $$
  f(t) = e^t + c_1 e^{2t} + c_2 t e^{2t}, \qquad c_1, c_2 \in \mathbb{R}
  $$

### 3. Constant Forcing: $f''(t) - 4f'(t) + 13f(t) = 1$
- **Homogeneous part:** From Example 13.3.4 (Theorem 13.3.4), $f_h(t) = c_1 e^{2t}\cos(3t) + c_2 e^{2t}\sin(3t)$.
- **Particular ansatz:** Try a constant $f_p(t) = a$ ($a \in \mathbb{R}$). Then $0 - 4(0) + 13a = 1 \implies a = \frac{1}{13}$.
- **General solution (Corollary 13.3.2):**
  $$
  f(t) = \frac{1}{13} + c_1 e^{2t}\cos(3t) + c_2 e^{2t}\sin(3t), \qquad c_1, c_2 \in \mathbb{R}
  $$

## Solving Initial Value Problems (Definition 13.1.2, page 260)

Given initial value conditions $f(t_0) = y_0$ and $f'(t_0) = y_1$:
1. Compute the complete general solution $f(t) = f_p(t) + f_h(t)$ containing constants $c_1, c_2$.
2. Differentiate $f(t)$ to obtain $f'(t)$.
3. Substitute $t = t_0$ into both $f(t_0) = y_0$ and $f'(t_0) = y_1$ to get a $2 \times 2$ linear system in $(c_1, c_2)$ and solve for the unique $(c_1, c_2)$.
