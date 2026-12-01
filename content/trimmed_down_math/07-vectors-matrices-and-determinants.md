---
title: "07. Vectors, Matrices, Inverses & Determinants"
tags:
  - trimmed_down_math
---

# 07. Vectors, Matrices, Inverses & Determinants

(book section 7.1-7.3 & 8.1-8.3, pages 118-149; full notes: [[math/lecture-13/index|Lecture 13]], [[math/lecture-14/index|Lecture 14]])

## Column Vectors & Linear Independence (Section 7.1, pages 118-123)

- **Column vector operations (Remark 7.1.1, Eqs (7.1)-(7.2), Theorem 7.1.1, pages 118-120):** entrywise addition & scalar multiplication satisfy standard vector rules (i-v).
- **Linear independence (Definition 7.1.1, Eqs (7.3)-(7.4), page 121):** $\mathbf{v}_1, \dots, \mathbf{v}_n \in F^m$ are linearly independent iff $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n = \mathbf{0} \implies c_1 = \dots = c_n = 0$.
- **Matrix / Rank test (Lemma 7.1.2, Theorem 7.1.3, page 122):** Let $A = [\mathbf{v}_1 \;\dots\; \mathbf{v}_n] \in F^{m \times n}$.
  $$\mathbf{v}_1, \dots, \mathbf{v}_n \text{ linearly independent} \iff (A\mathbf{x} = \mathbf{0} \text{ has only } \mathbf{x} = \mathbf{0}) \iff \rho(A) = n$$
  **MC Trap:** If $n > m$ (more vectors than dimension $m$), $\rho(A) \le m < n$, so columns are **automatically dependent**.

## Matrix Operations & Inverses (Sections 7.2-7.3, pages 124-134)

- **Matrix-vector product (Definition 7.2.1, Eq (7.5)):** $(A\mathbf{v})_i = \sum_{j=1}^n a_{ij}v_j = v_1\mathbf{a}_1 + \dots + v_n\mathbf{a}_n$; linear system is $A\mathbf{x} = \mathbf{b}$.
- **Matrix-matrix product (Definition 7.2.2, Eq (7.6)):** $(AB)_{ij} = \sum_{r=1}^n a_{ir}b_{rj}$ (requires $\text{cols}(A) = \text{rows}(B)$; in general $AB \neq BA$).
- **Addition, scaling, transpose (Definition 7.2.3, Eqs (7.7)-(7.9), Theorems 7.2.1-7.2.2):** $(A+B)_{ij} = a_{ij}+b_{ij}$; $(A^T)_{ij} = a_{ji}$; $(AB)^T = B^T A^T$ (note reversed order!).
- **Inverse matrix (Definition 7.3.1, Eqs (7.10)-(7.11), page 130):** Square $A \in F^{n \times n}$ is invertible iff $\exists B: AB = BA = I_n$. Then $A\mathbf{x} = \mathbf{b} \iff \mathbf{x} = A^{-1}\mathbf{b}$.
- **One-sided inverse is enough (Corollary 7.3.4, page 134):** $AB = I_n \implies BA = I_n$.
- **Rank criterion & Gauss-Jordan inversion (Lemma 7.3.1, Theorem 7.3.2, Corollaries 7.3.3 & 7.3.5, Eq (7.12), pages 130-134):**
  $$A \text{ invertible} \iff \rho(A) = n \iff [A \mid I_n] \xrightarrow{\text{RREF}} [I_n \mid A^{-1}]$$

## Determinants (Sections 8.1-8.3, pages 135-149)

- **Minor $A(i;j)$ (Definition 8.1.1):** matrix obtained by deleting row $i$ and column $j$.
- **Recursive definition along col 1 (Definition 8.1.2, page 135) & general Laplace expansion (Theorem 8.2.1, Eqs (8.3)-(8.4), page 140):**
  $$\det(A) = \sum_{i=1}^n (-1)^{i+j} a_{ij}\det(A(i;j)) \quad (\text{col } j) \qquad = \sum_{j=1}^n (-1)^{i+j} a_{ij}\det(A(i;j)) \quad (\text{row } i)$$
  *(Tip: expand along the row or column with the most zeros.)*
- **$2 \times 2$ det & inverse (Eq (8.1), Theorem 8.1.1, Eq (8.2), pages 136-137):**
  $$\det\begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad - bc, \qquad A^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix} \quad (\det A \neq 0)$$
- **Special matrices (Definitions 8.1.3-8.1.5, Prop 8.1.2, Thm 8.1.3, Lem 8.1.4, Thm 8.1.5, pages 138-139):**
  - Diagonal, upper triangular, or lower triangular: $\det(A) = a_{11}a_{22}\cdots a_{nn}$ ($\det(I_n)=1$).
  - Zero row (or two identical rows, Thm 8.3.6): $\det(A) = 0$.
- **Algebraic & row-operation properties:**
  - $\det(A^T) = \det(A)$ (**Corollary 8.2.2**, page 142); $\det(AB) = \det(A)\det(B)$ (**Theorem 8.2.3**, page 142); hence $\det(A^{-1}) = 1/\det(A)$.
  - **Row swap** $R_i \leftrightarrow R_j$: multiplies $\det$ by $-1$ (Prop 8.3.5 / Thm 8.3.6).
  - **Row scaling** $R_i \leftarrow c R_i$: multiplies $\det$ by $c$ (**Corollary 8.3.2**, page 144). **MC Trap:** $\det(cA) = c^n \det(A)$ for $n \times n$ matrix $A$!
  - **Row addition** $R_i \leftarrow R_i + c R_j$ ($i \neq j$): $\det$ **unchanged** (**Theorem 8.3.7**, page 147).
- **Invertibility Equivalence Checklist (Corollaries 8.2.4, 8.2.5, 8.2.6, 7.3.5, pages 142-143):** For $A \in F^{n \times n}$, all of these are equivalent:
  $$\det(A) \neq 0 \iff A \text{ invertible} \iff \rho(A) = n \iff \text{columns lin. indep.} \iff (A\mathbf{x} = \mathbf{0} \implies \mathbf{x} = \mathbf{0})$$
