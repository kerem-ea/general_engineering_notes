---
title: "06. Linear Systems, RREF & Rank"
tags:
  - trimmed_down_math
---

# 06. Linear Systems, RREF & Rank

(book section 6.1-6.5, pages 92-116; full notes: [[math/lecture-11/index|Lecture 11]], [[math/lecture-12/index|Lecture 12]])

## Fields & Linear Systems (Sections 6.1-6.2, pages 92-104)

- **Field (Definition 6.1.1, pages 92-93):** $F$ satisfies associativity, commutativity, distributivity, neutral $0 \neq 1$, additive inverses, multiplicative inverses for $a \neq 0$ (e.g., $\mathbb{R}, \mathbb{C}, \mathbb{Q}, \mathbb{F}_2$; **not** $\mathbb{Z}$).
- **Linear equation & system over $F$ (Definitions 6.1.2-6.1.3, pages 93-94):** $a_1 x_1 + \dots + a_n x_n = b$. Solution must lie in $F^n$. Homogeneous iff all $b_i = 0$ (always has $\mathbf{0}$).
- **Homogeneous solution structure (Theorem 6.1.1, pages 95-96):** Closed under scaling ($c\mathbf{v}$) and addition ($\mathbf{v}+\mathbf{w}$).
- **Inhomogeneous solution structure (Theorem 6.1.2, page 96):** If $\mathbf{v}_p$ solves $A\mathbf{x} = \mathbf{b}$, all solutions are $\{\mathbf{v}_p + \mathbf{v}_h \mid \mathbf{v}_h \text{ solves } A\mathbf{x} = \mathbf{0}\}$.
- **Coefficient & augmented matrix (Definition 6.2.1, pages 98-99):** $A \in F^{m \times n}$ and $[A \mid \mathbf{b}] \in F^{m \times (n+1)}$.
- **Elementary row operations preserve solution set (Theorem 6.2.1, page 102):**
  1. Swap rows: $R_i \leftrightarrow R_j$.
  2. Scale row by nonzero scalar: $R_i \leftarrow c R_i$ ($c \in F \setminus \{0\}$).
  3. Add multiple of another row: $R_i \leftarrow R_i + d R_j$ ($i \neq j$, $d \in F$).

## REF, RREF, Rank & Gauss-Jordan (Sections 6.3 & 6.5, pages 104-109, 116)

- **Pivot (Definition 6.3.1, page 104):** leftmost nonzero entry in a nonzero row.
- **REF (Definition 6.3.2, page 105):** (1) zero rows at bottom; (2) each pivot lies strictly right of the pivot above it.
- **RREF (Definition 6.3.2, page 105):** REF plus (3) every pivot $= 1$; (4) all other entries in pivot columns $= 0$.
- **Existence & Uniqueness of RREF:** Every matrix reduces to RREF (**Theorem 6.3.1**, page 107), and RREF is **unique** (**Theorem 6.5.1**, page 116).
- **Rank $\rho(A)$ (Definition 6.3.3, page 109):** number of pivots in $\operatorname{RREF}(A)$; $\rho(A) \le \min(m, n)$.

## Solvability & General Solution (Section 6.4, pages 109-116)

| Condition on $\operatorname{RREF}([A \mid \mathbf{b}])$ | Solution Count | Textbook Ref |
|---|---|---|
| $\rho(A) \neq \rho([A \mid \mathbf{b}])$ (last col has pivot: $0 = c \neq 0$) | **No solution** | Theorem 6.4.1, Corollary 6.4.3 (pp. 110, 112) |
| $\rho(A) = \rho([A \mid \mathbf{b}]) = n$ (no free variables) | **Exactly 1 solution** | Theorem 6.4.2, Corollary 6.4.5 |
| $\rho(A) = \rho([A \mid \mathbf{b}]) < n$ ($n - \rho$ free variables) | **Infinitely many** (over $\mathbb{R}, \mathbb{C}$) | Theorems 6.4.2, 6.4.4, 6.1.2 |

- **Homogeneous trivial-only criterion (Corollary 6.4.5, page 115):** $A\mathbf{x} = \mathbf{0}$ has only $\mathbf{x} = \mathbf{0}$ iff $\rho(A) = n$.

### Open-Ended Solving Recipe (Theorems 6.4.2, 6.4.4, 6.1.2)
1. Form $[A \mid \mathbf{b}]$ and row-reduce to RREF (Theorem 6.3.1).
2. If a pivot appears in the last column ($\rho(A) \neq \rho([A \mid \mathbf{b}])$), state *"no solution"* by **Theorem 6.4.1 / Corollary 6.4.3**.
3. Otherwise identify **pivot variables** (pivot columns) and **free variables** ($n - \rho$ non-pivot columns).
4. **Particular solution $\mathbf{v}_p$ (Theorem 6.4.2):** set all free variables $= 0$; each pivot variable equals the last-column entry of its row.
5. **Homogeneous part (Theorem 6.4.4):** drop the last column (solve $A\mathbf{x}=\mathbf{0}$), express pivot variables in terms of free variables $t_1, \dots, t_{n-\rho}$, and split into $\sum_{k=1}^{n-\rho} t_k \mathbf{v}_k$.
6. **General solution (Theorem 6.1.2):** $\mathbf{x} = \mathbf{v}_p + \sum_{k=1}^{n-\rho} t_k \mathbf{v}_k$.
