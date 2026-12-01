---
title: Second-Order Linear ODEs and System Reduction
tags:
  - math
---

# Second-Order Linear ODEs and System Reduction

(book section 13.3, pages 260-261)

Second-order linear ordinary differential equations with constant coefficients model physical systems such as mechanical vibrations and electric circuits. Rather than developing an unrelated theory, they can be rewritten directly as 2-dimensional systems of linear first-order ODEs from [[systems-of-linear-first-order-odes|Systems of Linear First-Order ODEs]].

## Definition (Definition 13.3.1, Equation (13.11), page 260)

By Definition 13.3.1, let $a_0, a_1 \in \mathbb{R}$ be constants and $q: \mathbb{R} \to \mathbb{R}$ a function. A **linear second-order ODE with constant coefficients** has the form (Equation (13.11)):

$$
f''(t) + a_1 \cdot f'(t) + a_0 \cdot f(t) = q(t)
$$

- The function $q(t)$ is the **forcing function**.
- When $q(t) = 0$ for all $t \in \mathbb{R}$, the ODE is **homogeneous**:
  $$
  f''(t) + a_1 \cdot f'(t) + a_0 \cdot f(t) = 0
  $$
- Otherwise, the ODE is **inhomogeneous**.

## Initial Value Conditions (Definition 13.1.2, page 260)

Following Definition 13.1.2 (page 247), initial value conditions for a second-order ODE prescribe both the function value and its first derivative at $t_0 \in \mathbb{R}$:

$$
f(t_0) = y_0, \qquad f'(t_0) = y_1, \qquad y_0, y_1 \in \mathbb{R}
$$

If $q(t)$ is differentiable, Equation (13.11) has **exactly one** solution satisfying the given initial value conditions (found in practice by computing the general solution and solving for the two arbitrary constants).

## Conversion to a First-Order System (Theorem 13.3.1, Equations (13.12)-(13.13), page 261)

By introducing the auxiliary functions $f_1(t) = f(t)$ and $f_2(t) = f'(t)$, we obtain $f_1'(t) = f_2(t)$ and $f_2'(t) = f''(t) = -a_0 f_1(t) - a_1 f_2(t) + q(t)$.

By **Theorem 13.3.1** (Equations (13.12) and (13.13)):
- If $f(t)$ solves $f''(t) + a_1 f'(t) + a_0 f(t) = q(t)$, then $(f(t), f'(t))$ solves the first-order system:
  $$
  \begin{pmatrix} f_1'(t) \\ f_2'(t) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -a_0 & -a_1 \end{pmatrix} \begin{pmatrix} f_1(t) \\ f_2(t) \end{pmatrix} + \begin{pmatrix} 0 \\ q(t) \end{pmatrix}
  $$
- Conversely, if $(f_1(t), f_2(t))$ solves Equation (13.13), then its first coordinate $f_1(t)$ solves Equation (13.12).

### Example (Example 13.3.1, page 261)

A function $f(t)$ solves $f''(t) + 5f'(t) + 6f(t) = 0$ if and only if $(f(t), f'(t))$ solves:

$$
\begin{pmatrix} f_1'(t) \\ f_2'(t) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -6 & -5 \end{pmatrix} \begin{pmatrix} f_1(t) \\ f_2(t) \end{pmatrix}
$$

## Structural Theorem for Second-Order ODEs (Corollary 13.3.2, Equation (13.14), page 261)

Combining Theorem 13.2.1 (see [[structural-theorem-for-linear-systems|Structural Theorem for Linear Systems]]) with Theorem 13.3.1 yields **Corollary 13.3.2**:

If $f_p(t)$ is any particular solution of the inhomogeneous ODE $f''(t) + a_1 f'(t) + a_0 f(t) = q(t)$, then every solution $f(t)$ has the form:

$$
f(t) = f_p(t) + f_h(t)
$$

where $f_h(t)$ is a solution to the corresponding homogeneous ODE (Equation (13.14)):

$$
f''(t) + a_1 \cdot f'(t) + a_0 \cdot f(t) = 0
$$
