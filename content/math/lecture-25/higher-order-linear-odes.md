---
title: "Higher-Order Linear ODEs (Optional Section 13.4)"
tags:
  - math
---

# Higher-Order Linear ODEs (Optional Section 13.4)

(book section 13.4, pages 265-267)

## Definition ($n$-th Order Linear ODE) (Definition 13.4.1, Equation (13.18), page 265)

By **Definition 13.4.1**, let $n \in \mathbb{N}$, $a_0, \dots, a_{n-1} \in \mathbb{R}$ be constants, and $q: \mathbb{R} \to \mathbb{R}$ a function. A **linear $n$-th order ODE with constant coefficients** has the form (Equation (13.18)):

$$
f^{(n)}(t) + a_{n-1} f^{(n-1)}(t) + \cdots + a_1 f'(t) + a_0 f(t) = q(t)
$$

It is **homogeneous** when $q(t) = 0$ and **inhomogeneous** otherwise. An initial value problem (**Definition 13.1.2**, page 247) specifies $f(t_0) = y_0, f'(t_0) = y_1, \dots, f^{(n-1)}(t_0) = y_{n-1}$, which yields a unique solution when $q(t)$ is differentiable.

## Reduction to a First-Order System (Theorem 13.4.1, Equations (13.19)-(13.20), pages 265-266)

Setting $f_1(t) = f(t), f_2(t) = f'(t), \dots, f_n(t) = f^{(n-1)}(t)$, **Theorem 13.4.1** states that $f(t)$ solves Equation (13.19) if and only if $(f_1(t), \dots, f_n(t))$ solves the $n$-dimensional first-order system (Equation (13.20)):

$$
\begin{pmatrix}
f_1'(t) \\ f_2'(t) \\ \vdots \\ f_{n-1}'(t) \\ f_n'(t)
\end{pmatrix}
=
\begin{pmatrix}
0 & 1 & 0 & \cdots & 0 \\
0 & 0 & 1 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1 \\
-a_0 & -a_1 & -a_2 & \cdots & -a_{n-1}
\end{pmatrix}
\begin{pmatrix}
f_1(t) \\ f_2(t) \\ \vdots \\ f_{n-1}(t) \\ f_n(t)
\end{pmatrix}
+
\begin{pmatrix}
0 \\ 0 \\ \vdots \\ 0 \\ q(t)
\end{pmatrix}
$$

## Structural Theorem (Corollary 13.4.2, Equation (13.21), page 266)

Combining Theorem 13.2.1 and Theorem 13.4.1 yields **Corollary 13.4.2**: if $f_p(t)$ is a particular solution of Equation (13.18), then every solution has the form:

$$
f(t) = f_p(t) + f_h(t)
$$

where $f_h(t)$ solves the corresponding homogeneous $n$-th order ODE (Equation (13.21)):

$$
f^{(n)}(t) + a_{n-1} f^{(n-1)}(t) + \cdots + a_1 f'(t) + a_0 f(t) = 0
$$

The homogeneous solution space forms an $n$-dimensional vector space, so finding its general solution requires $n$ linearly independent solutions.

## Companion Matrix & Characteristic Polynomial (Lemma 13.4.3, pages 266-267)

Let $A \in F^{n \times n}$ ($n \ge 2$) be the **companion matrix** from Equation (13.20):

$$
A =
\begin{pmatrix}
0 & 1 & 0 & \cdots & 0 \\
\vdots & \ddots & \ddots & \ddots & \vdots \\
0 & \cdots & 0 & 1 & 0 \\
0 & \cdots & 0 & 0 & 1 \\
-a_0 & \cdots & \cdots & -a_{n-2} & -a_{n-1}
\end{pmatrix}
$$

By **Lemma 13.4.3** (proved by induction on $n \ge 2$ using Theorem 8.1.5 and Laplace expansion along column 1), the characteristic polynomial of $A$ is:

$$
p_A(Z) = (-1)^n \left(Z^n + a_{n-1} Z^{n-1} + \cdots + a_1 Z + a_0\right)
$$

Consequently, $Z^n + a_{n-1} Z^{n-1} + \cdots + a_1 Z + a_0$ is the **characteristic polynomial** of the homogeneous $n$-th order ODE (Equation (13.21)), and its roots are the eigenvalues of the companion matrix $A$.
