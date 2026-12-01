---
title: "12. Differential Equations & Linear Systems"
tags:
  - trimmed_down_math
---

# 12. Differential Equations & Linear Systems

(book section 13.0-13.4, pages 243-267; full notes: [[math/lecture-23/index|Lecture 23]], [[math/lecture-24/index|Lecture 24]], [[math/lecture-25/index|Lecture 25]])

## First-Order Linear Scalar ODEs (Sections 13.0-13.1, pages 243-248)

- **Order & Linearity (Definitions 13.0.1-13.0.2, page 243):** Standard first-order linear ODE (**Eq (13.1)**, page 245): $x'(t) = a(t)x(t) + q(t)$ (homogeneous if $q(t)=0$).
- **General Inhomogeneous Solution (Theorem 13.1.1, page 246):** Let $A(t) = \int a(t)\,dt$ be any antiderivative ($A'(t) = a(t)$). Then:
  $$x(t) = e^{A(t)}\int e^{-A(t)}q(t)\,dt + c e^{A(t)}, \qquad c \in \mathbb{R}$$
- **Constant $a(t) = a$ (Corollary 13.1.2, page 247):** $x(t) = e^{at}\int e^{-at}q(t)\,dt + c e^{at}$ (homogeneous part $c e^{at}$).
- **Initial Value Problem (Definitions 13.1.1-13.1.2, Example 13.1.3, pages 247-248):** $x(t_0) = x_0$ uniquely determines $c = (x_0 - x_{\text{part}}(t_0))e^{-A(t_0)}$ (continuous $a, q \implies$ unique solution).
- **Complex exponential derivative (Lemma 13.1.3, page 248):** For $\lambda = \alpha + i\beta \in \mathbb{C}$:
  $$(e^{\lambda t})' = \lambda e^{\lambda t}, \qquad \operatorname{Re}(e^{\lambda t}) = e^{\alpha t}\cos(\beta t), \qquad \operatorname{Im}(e^{\lambda t}) = e^{\alpha t}\sin(\beta t)$$

## Systems of Linear First-Order ODEs (Section 13.2, pages 249-260)

- **System (Definition 13.2.1, Eq (13.2), page 249):** $\mathbf{x}'(t) = A\mathbf{x}(t) + \mathbf{q}(t)$, $A \in \mathbb{R}^{n\times n}$. Homogeneous (Eq (13.4)): $\mathbf{x}'(t) = A\mathbf{x}(t)$.
- **Structural Theorem (Theorem 13.2.1, page 250; special case of Theorem 11.4.2 on $D_A(\mathbf{x}) = \mathbf{x}' - A\mathbf{x}$, Eq (13.5)):**
  $$\mathbf{x}(t) = \mathbf{x}_{\text{part}}(t) + \mathbf{x}_{\text{hom}}(t), \qquad \dim(V_H) = n$$
- **General solution of homogeneous system (Definition 13.2.2, page 251):** $c_1\mathbf{x}_1(t) + \dots + c_n\mathbf{x}_n(t)$ where $(\mathbf{x}_1, \dots, \mathbf{x}_n)$ is a basis of $V_H$.
- **Eigenvector building block (Lemma 13.2.2, page 252):** If $A\mathbf{v} = \lambda\mathbf{v}$, then $\mathbf{x}(t) = \mathbf{v}e^{\lambda t}$ solves $\mathbf{x}' = A\mathbf{x}$.

### Case A: $A$ Diagonalizable over $\mathbb{R}$ (Theorem 13.2.3 & Corollary 13.2.4, Eqs (13.7)-(13.8), pages 253-255)
With $Q = [\mathbf{v}_1 \;\dots\; \mathbf{v}_n]$ and eigenvalues $\lambda_1, \dots, \lambda_n \in \mathbb{R}$:
$$\mathbf{x}_{\text{hom}}(t) = Q\begin{pmatrix} c_1 e^{\lambda_1 t} \\ \vdots \\ c_n e^{\lambda_n t} \end{pmatrix} = \sum_{i=1}^n c_i e^{\lambda_i t}\mathbf{v}_i, \qquad c_i \in \mathbb{R}$$
**IVP $\mathbf{x}(t_0) = \mathbf{x}_0$ (Definition 13.2.3, page 256):** Shift $t \mapsto t - t_0$ in exponentials ($e^{\lambda_i(t-t_0)}$), then $\mathbf{x}_0 = Q\mathbf{c} \implies \mathbf{c} = Q^{-1}\mathbf{x}_0$ (unique!).

### Case B: Complex Eigenvalues for Real $A \in \mathbb{R}^{n\times n}$ (Theorem 13.2.5 & Corollary 13.2.6, pages 257-259)
If $\lambda = \alpha + i\beta$ ($\beta \neq 0$) has eigenvector $\mathbf{v} = \mathbf{u} + i\mathbf{w}$ ($\mathbf{u}, \mathbf{w} \in \mathbb{R}^n$), then $\bar{\lambda} = \alpha - i\beta$ has $\bar{\mathbf{v}} = \mathbf{u} - i\mathbf{w}$ (Lemma 5.3.3). By **Corollary 13.2.6**, split $\mathbf{z}(t) = e^{(\alpha+i\beta)t}(\mathbf{u}+i\mathbf{w})$ into real & imaginary parts to get **2 linearly independent real solutions**:
$$\mathbf{x}_1(t) = e^{\alpha t}\big(\cos(\beta t)\mathbf{u} - \sin(\beta t)\mathbf{w}\big), \qquad \mathbf{x}_2(t) = e^{\alpha t}\big(\sin(\beta t)\mathbf{u} + \cos(\beta t)\mathbf{w}\big)$$
Contribution to real general solution: $c_1\mathbf{x}_1(t) + c_2\mathbf{x}_2(t)$ ($c_1, c_2 \in \mathbb{R}$). *(Notice you only need one root of the conjugate pair!)*
- **2D Phase Plane Behavior:** $\alpha < 0$ stable spiral; $\alpha = 0$ center (ellipses); $\alpha > 0$ unstable spiral; real $\lambda_1, \lambda_2$: both $<0$ sink, both $>0$ source, opposite signs saddle.

## Finding $\mathbf{x}_{\text{part}}(t)$ via Guessing Method (Theorem 13.2.1 & Example 13.3.5, pages 250, 264-265)

Substitute a trial ansatz matching $\mathbf{q}(t)$ into $\mathbf{x}' = A\mathbf{x} + \mathbf{q}(t)$ and solve for coefficient vectors:

| Forcing $\mathbf{q}(t)$ | Non-Resonance Condition | Trial Ansatz $\mathbf{x}_{\text{part}}(t)$ | Solve Equation |
|---|---|---|---|
| Constant $\mathbf{q}_0$ | $\det(A) \neq 0$ ($\lambda \neq 0$) | $\mathbf{p}_0$ | $\mathbf{p}_0 = -A^{-1}\mathbf{q}_0$ |
| Polynomial $\sum_{k=0}^m \mathbf{q}_k t^k$ | $\det(A) \neq 0$ | $\sum_{k=0}^m \mathbf{p}_k t^k$ | Match powers $t^m \dots t^0$ |
| Exponential $e^{\mu t}\mathbf{q}_0$ | $\mu$ not an eigenvalue | $e^{\mu t}\mathbf{p}_0$ | $(\mu I - A)\mathbf{p}_0 = \mathbf{q}_0$ |
| Harmonic $\cos(\omega t)\mathbf{a} + \sin(\omega t)\mathbf{b}$ | $\pm i\omega$ not eigenvalues | $\cos(\omega t)\mathbf{p}_1 + \sin(\omega t)\mathbf{p}_2$ | Match $\cos(\omega t)$ and $\sin(\omega t)$ |

## Second-Order Linear ODEs (Section 13.3, pages 260-265)

- **Form (Definition 13.3.1, Eq (13.11), page 260):** $f''(t) + a_1 f'(t) + a_0 f(t) = q(t)$ ($a_0, a_1 \in \mathbb{R}$; homogeneous if $q(t)=0$).
- **System reduction (Theorem 13.3.1, Eqs (13.12)-(13.13), page 261):** With $f_1 = f, f_2 = f'$, $f$ solves Eq (13.12) iff $(f_1, f_2)$ solves:
  $$\begin{pmatrix} f_1' \\ f_2' \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -a_0 & -a_1 \end{pmatrix}\begin{pmatrix} f_1 \\ f_2 \end{pmatrix} + \begin{pmatrix} 0 \\ q(t) \end{pmatrix}$$
- **Structural Theorem (Corollary 13.3.2, Eq (13.14), page 261):** $f(t) = f_p(t) + f_h(t)$ ($f_p$ particular, $f_h$ homogeneous).
- **Characteristic polynomial (Definition 13.3.2, page 262):** $Z^2 + a_1 Z + a_0$, with discriminant $D = a_1^2 - 4a_0$:

| Case | Characteristic Roots | Homogeneous General Solution $f_h(t)$ ($c_1, c_2 \in \mathbb{R}$) | Ref |
|---|---|---|---|
| $D > 0$ | Distinct real $\lambda_{1,2} = \frac{-a_1 \pm \sqrt{D}}{2}$ | $c_1 e^{\lambda_1 t} + c_2 e^{\lambda_2 t}$ | Thm 13.3.3, Eq (13.15) |
| $D < 0$ | Complex $\alpha \pm i\beta$ ($\alpha = -\frac{a_1}{2},\ \beta = \frac{\sqrt{\lvert D\rvert}}{2}$) | $e^{\alpha t}\big(c_1 \cos(\beta t) + c_2 \sin(\beta t)\big) = c_1 e^{\alpha t}\cos(\beta t) + c_2 e^{\alpha t}\sin(\beta t)$ | Thm 13.3.4, Eq (13.16) |
| $D = 0$ | Double real $\lambda = -\frac{a_1}{2}$ | $c_1 e^{\lambda t} + c_2 t e^{\lambda t} = e^{\lambda t}(c_1 + c_2 t)$ | Thm 13.3.5, Eq (13.17) |

- **IVP & Inhomogeneous Recipe (Definition 13.1.2, Example 13.3.5, pages 260, 264-265):** Find $f_p$ via ansatz (matching $q(t)$: constant $a$, polynomial $at+b$, or $e^{\mu t}$), add $f_h$ (Corollary 13.3.2), then solve the $2 \times 2$ system from $f(t_0)=y_0, f'(t_0)=y_1$ for $(c_1, c_2)$ (unique if $q$ is differentiable).

## Optional: $n$-th Order Linear ODEs (Section 13.4, pages 265-267)

- **Form & IVP (Definition 13.4.1, Eq (13.18)):** $f^{(n)} + a_{n-1}f^{(n-1)} + \dots + a_1 f' + a_0 f = q(t)$ with $f(t_0)=y_0, \dots, f^{(n-1)}(t_0)=y_{n-1}$.
- **Reduction & Structure (Theorem 13.4.1 Eqs (13.19)-(13.20), Corollary 13.4.2 Eq (13.21)):** Equivalent to $n$-dimensional first-order system with $f_k = f^{(k-1)}$; solutions take $f = f_p + f_h$ ($\dim V_H = n$).
- **Companion matrix & characteristic polynomial (Lemma 13.4.3, pages 266-267):** $p_A(Z) = (-1)^n(Z^n + a_{n-1}Z^{n-1} + \dots + a_1 Z + a_0)$.
