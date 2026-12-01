---
title: "08. Span, Basis, Rank-Nullity & Coordinates"
tags:
  - trimmed_down_math
---

# 08. Span, Basis, Rank-Nullity & Coordinates

(book section 9.1-9.5, pages 150-171; full notes: [[math/lecture-15/index|Lecture 15]], [[math/lecture-16/index|Lecture 16]])

## Span & Ordered Basis (Sections 9.1-9.2, pages 150-163)

- **Span (Definition 9.1.1, page 152):** $\operatorname{Span}(\mathbf{v}_1, \dots, \mathbf{v}_n) = \{c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n \mid c_i \in F\}$. Closed under $+$ and scalar $\cdot$; contains $\mathbf{0}$.
- **Membership test:** $\mathbf{w} \in \operatorname{Span}(\mathbf{v}_1, \dots, \mathbf{v}_n) \iff \rho([\mathbf{v}_1 \;\dots\; \mathbf{v}_n]) = \rho([\mathbf{v}_1 \;\dots\; \mathbf{v}_n \mid \mathbf{w}])$ (via Corollary 6.4.3).
- **Redundant vector removal (Theorem 9.1.1, page 156):** If $\mathbf{v}_n \in \operatorname{Span}(\mathbf{v}_1, \dots, \mathbf{v}_{n-1})$, removing $\mathbf{v}_n$ leaves the span unchanged.
- **Ordered basis of Span (Definition 9.2.1, page 158):** minimal spanning sublist (order matters).
- **Basis criterion (Corollary 9.2.2, page 162):** $(\mathbf{v}_1, \dots, \mathbf{v}_n)$ is an ordered basis of $\operatorname{Span}(\mathbf{v}_1, \dots, \mathbf{v}_n)$ iff $\mathbf{v}_1, \dots, \mathbf{v}_n$ are **linearly independent**.
- **Algorithm for ordered basis of $\operatorname{Span}(\mathbf{v}_1, \dots, \mathbf{v}_n)$ (Theorem 9.2.1, page 160):**
  1. Form $A = [\mathbf{v}_1 \;\dots\; \mathbf{v}_n]$ and reduce to $\operatorname{RREF}(A)$.
  2. Locate pivot columns $j_1, \dots, j_d$.
  3. Take the **original columns** $(\mathbf{v}_{j_1}, \dots, \mathbf{v}_{j_d})$ from $A$ (**MC Trap:** NEVER take columns of $\operatorname{RREF}(A)$ unless finding row space!).

## Kernel, Column Space & Rank-Nullity (Sections 9.3-9.4, pages 163-168)

- **Kernel / null space (Definition 9.3.1, page 163):** $\ker(A) = \{\mathbf{v} \in F^n \mid A\mathbf{v} = \mathbf{0}\}$.
  - **Basis of $\ker(A)$ (Corollary 9.2.3, pages 162-163):** Solve $A\mathbf{x} = \mathbf{0}$ via RREF (Theorem 6.4.4); setting one free variable $= 1$ and the rest $= 0$ produces $n - \rho(A)$ ordered basis vectors.
- **Column space (Definition 9.3.2, page 164):** $\operatorname{colsp}(A) = \operatorname{Span}(\mathbf{a}_1, \dots, \mathbf{a}_n) = \{A\mathbf{x} \mid \mathbf{x} \in F^n\}$. Basis = original pivot columns of $A$ (Theorem 9.2.1).
  - Solvability: $A\mathbf{x} = \mathbf{b}$ is solvable $\iff \mathbf{b} \in \operatorname{colsp}(A)$.
- **Dimension & Nullity (Definitions 9.4.1-9.4.2, pages 165-166):** $\dim(W) = $ length of any ordered basis of $W$ ($\dim\{\mathbf{0}\} = 0$); $\operatorname{null}(A) = \dim(\ker A)$.
- **Row rank = Column rank (Theorem 9.4.1, pages 166-167):** $\dim(\operatorname{colsp}(A)) = \rho(A)$.
- **Rank-Nullity Theorem (Theorem 9.4.2, page 167):** For any $A \in F^{m \times n}$:
  $$\rho(A) + \operatorname{null}(A) = n \qquad (\text{pivot cols} + \text{free vars} = \text{total cols})$$

## Coordinate Vectors (Section 9.5, pages 168-171)

- **Uniqueness (Lemma 9.5.1, page 168):** Given ordered basis $\beta = (\mathbf{w}_1, \dots, \mathbf{w}_d)$ of $W$, every $\mathbf{w} \in W$ has a **unique** expansion $\mathbf{w} = c_1\mathbf{w}_1 + \dots + c_d\mathbf{w}_d$.
- **Coordinate vector (Definition 9.5.1, page 169):** $[\mathbf{w}]_\beta = (c_1, \dots, c_d)^T \in F^d$. For standard basis $\mathcal{E}$, $[\mathbf{v}]_\mathcal{E} = \mathbf{v}$.
- **How to compute $[\mathbf{v}]_\beta$ (and test $\mathbf{v} \in W$):**
  1. Row-reduce $[\mathbf{w}_1 \;\dots\; \mathbf{w}_d \mid \mathbf{v}]$.
  2. Pivot in last column $\implies \mathbf{v} \notin W$.
  3. Consistent $\implies$ unique solution column is $[\mathbf{v}]_\beta$. If $d = m$ (basis of $F^m$), $B = [\mathbf{w}_1 \;\dots\; \mathbf{w}_m]$ is invertible and $[\mathbf{v}]_\beta = B^{-1}\mathbf{v}$.
