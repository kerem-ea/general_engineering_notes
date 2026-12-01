---
title: Homogeneous Second-Order Linear ODEs
tags:
  - math
---

# Homogeneous Second-Order Linear ODEs

(book section 13.3, pages 261-264)

To solve the homogeneous second-order linear ODE $f''(t) + a_1 f'(t) + a_0 f(t) = 0$ via [[second-order-linear-odes-and-system-reduction|Theorem 13.3.1]], we examine the eigenvalues of its coefficient matrix $A = \begin{pmatrix} 0 & 1 \\ -a_0 & -a_1 \end{pmatrix}$.

## Characteristic Polynomial (Definition 13.3.2, pages 261-262)

Computing the characteristic polynomial of the companion matrix gives:

$$
\det\begin{pmatrix} -Z & 1 \\ -a_0 & -a_1 - Z \end{pmatrix} = (-Z)(-a_1 - Z) - 1(-a_0) = Z^2 + a_1 Z + a_0
$$

By **Definition 13.3.2** (page 262), the polynomial:

$$
Z^2 + a_1 Z + a_0
$$

is called the **characteristic polynomial** of the ODE $f''(t) + a_1 f'(t) + a_0 f(t) = 0$.

By Theorem 5.2.1 (see [[degree-two-polynomials|Degree Two Polynomials with Real Coefficients]]), its discriminant $D = a_1^2 - 4a_0$ splits the general solution into three cases.

## Case 1: $D > 0$, Two Distinct Real Roots (Theorem 13.3.3, Equation (13.15), page 262)

Assume $D = a_1^2 - 4a_0 > 0$. The characteristic polynomial has two distinct real roots:

$$
\lambda_1 = \frac{-a_1 + \sqrt{D}}{2}, \qquad \lambda_2 = \frac{-a_1 - \sqrt{D}}{2}
$$

with corresponding eigenvectors $(1, \lambda_1)^T$ and $(1, \lambda_2)^T$ for the matrix $\begin{pmatrix} 0 & 1 \\ -a_0 & -a_1 \end{pmatrix}$. Taking the first coordinate of the system solution (Theorem 13.2.3 and Corollary 13.2.4) yields **Theorem 13.3.3** (Equation (13.15)):

$$
f(t) = c_1 e^{\lambda_1 t} + c_2 e^{\lambda_2 t}, \qquad c_1, c_2 \in \mathbb{R}
$$

In terms of the coefficients ($a_1, a_0$), $f(t) = c_1 e^{\frac{-a_1 + \sqrt{D}}{2}t} + c_2 e^{\frac{-a_1 - \sqrt{D}}{2}t}$.

### Example (Example 13.3.2, page 264)

Solve $f''(t) - 5f'(t) + 6f(t) = 0$:
- Characteristic polynomial: $Z^2 - 5Z + 6$, with $D = (-5)^2 - 4(6) = 1 > 0$ and roots $\lambda_1 = 2$, $\lambda_2 = 3$.
- General solution (Equation (13.15)):
  $$
  f(t) = c_1 e^{2t} + c_2 e^{3t}, \qquad c_1, c_2 \in \mathbb{R}
  $$

## Case 2: $D < 0$, Complex Conjugate Roots (Theorem 13.3.4, Equation (13.16), pages 262-263)

Assume $D = a_1^2 - 4a_0 < 0$. Write the two non-real complex conjugate roots as $\mu = \alpha \pm i\beta$, where:

$$
\alpha = \operatorname{Re}(\mu) = -\frac{a_1}{2}, \qquad \beta = \operatorname{Im}(\mu) = \frac{\sqrt{|D|}}{2}
$$

Applying Corollary 13.2.6 (see [[complex-eigenvalues-and-real-valued-solutions|Complex Eigenvalues and Real-Valued Solutions]]) with $\operatorname{Re}(e^{(\alpha+i\beta)t}) = e^{\alpha t}\cos(\beta t)$ and $\operatorname{Im}(e^{(\alpha+i\beta)t}) = e^{\alpha t}\sin(\beta t)$ gives **Theorem 13.3.4** (Equation (13.16)):

$$
f(t) = c_1 e^{\alpha t}\cos(\beta t) + c_2 e^{\alpha t}\sin(\beta t) = e^{\alpha t}\big(c_1 \cos(\beta t) + c_2 \sin(\beta t)\big), \qquad c_1, c_2 \in \mathbb{R}
$$

Explicitly substituting $\alpha = -\frac{a_1}{2}$ and $\beta = \frac{\sqrt{|D|}}{2}$ gives $f(t) = c_1 e^{-\frac{a_1}{2}t}\cos\!\left(\frac{\sqrt{|D|}}{2}t\right) + c_2 e^{-\frac{a_1}{2}t}\sin\!\left(\frac{\sqrt{|D|}}{2}t\right)$.

### Example (Example 13.3.4, page 264)

Solve $f''(t) - 4f'(t) + 13f(t) = 0$:
- Characteristic polynomial: $Z^2 - 4Z + 13$, with $D = (-4)^2 - 4(13) = -36 < 0$ and roots $2 \pm 3i$ ($\alpha = 2$, $\beta = 3$).
- General solution (Equation (13.16)):
  $$
  f(t) = c_1 e^{2t}\cos(3t) + c_2 e^{2t}\sin(3t) = e^{2t}\big(c_1 \cos(3t) + c_2 \sin(3t)\big), \qquad c_1, c_2 \in \mathbb{R}
  $$

## Case 3: $D = 0$, Double Real Root (Theorem 13.3.5, Equation (13.17), page 263)

Assume $D = a_1^2 - 4a_0 = 0$. The characteristic polynomial has a double root $\lambda = -\frac{a_1}{2}$ (so $a_1 = -2\lambda$ and $a_0 = \lambda^2$). The companion matrix has $\operatorname{am}(\lambda) = 2$ but $\operatorname{gm}(\lambda) = 1$, so it is not diagonalizable.

Instead, setting $g(t) = f'(t) - \lambda f(t)$ yields $g'(t) = \lambda g(t)$, so $g(t) = c e^{\lambda t}$, and solving $f'(t) - \lambda f(t) = c e^{\lambda t}$ via Corollary 13.1.2 (see [[linear-first-order-differential-equations|Linear First-Order Differential Equations]]) gives **Theorem 13.3.5** (Equation (13.17)):

$$
f(t) = c_1 e^{\lambda t} + c_2 t e^{\lambda t} = e^{\lambda t}(c_1 + c_2 t), \qquad c_1, c_2 \in \mathbb{R}
$$

where $\lambda = -\frac{a_1}{2}$.

### Example (Example 13.3.3, page 264)

Solve $f''(t) - 4f'(t) + 4f(t) = 0$:
- Characteristic polynomial: $Z^2 - 4Z + 4 = (Z - 2)^2$, with $D = 0$ and double root $\lambda = 2$.
- General solution (Equation (13.17)):
  $$
  f(t) = c_1 e^{2t} + c_2 t e^{2t}, \qquad c_1, c_2 \in \mathbb{R}
  $$
