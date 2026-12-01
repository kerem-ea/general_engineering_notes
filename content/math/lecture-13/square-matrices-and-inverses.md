---
title: Square Matrices and Inverses
tags:
  - math
---

# Square Matrices and Inverses

(book section 7.3, pages 129-134)

Square matrices $A \in F^{n \times n}$ have additional structure not available for rectangular matrices.

## Identity Matrix (Equation (7.10), page 130)

$I_n \in F^{n \times n}$: diagonal entries $= 1$, all others $= 0$.

$$I_n \mathbf{v} = \mathbf{v} \quad \text{and} \quad A I_n = I_n A = A$$

## Inverse Matrix (Definition 7.3.1, pages 130-134)

By Definition 7.3.1, $B = A^{-1}$ is the **inverse** of $A$ if $AB = BA = I_n$ (yielding $\mathbf{x} = A^{-1}\mathbf{b}$ by Equation (7.11)).

**Corollary 7.3.4 (page 134):** if $AB = I_n$ for some $B$, then automatically $BA = I_n$ too.

**Invertibility criterion (Lemma 7.3.1 and Corollary 7.3.5, pages 130, 134):**

$$A \text{ is invertible} \iff \rho(A) = n$$

## Computing the Inverse (Theorem 7.3.2 and Equation (7.12), pages 132-133)

Augment $A$ with $I_n$ and row-reduce (Theorem 7.3.2, Corollary 7.3.3, Equation (7.12)):

$$[A \mid I_n] \xrightarrow{\text{RREF}} [I_n \mid A^{-1}]$$

If the left block does not reduce to $I_n$, then $A$ is not invertible.

## Two-by-Two Inversion Formula (Theorem 8.1.1 and Equation (8.2), page 137)

For a $2 \times 2$ matrix $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ with $\det(A) \neq 0$ (Equation (8.2)):

$$A^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$

(The determinant formula is covered in [[determinants|Determinants]].)

## Diagonal Matrices

Entries nonzero only on diagonal. Multiplying two diagonal matrices: just multiply corresponding diagonal entries.

**Inverse of diagonal $A$:** $(A^{-1})_{ii} = 1/a_{ii}$, exists iff all diagonal entries are nonzero.
