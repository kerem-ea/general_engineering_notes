---
title: Matrix Operations
tags:
  - math
---

# Matrix Operations

(book section 7.2, pages 124-129)

A matrix $A \in F^{m \times n}$ has $m$ rows and $n$ columns; entry in row $i$, column $j$ is $a_{ij}$.

## Matrix-Vector Product (Definition 7.2.1, page 124)

For $A \in F^{m \times n}$, $\mathbf{v} \in F^n$:

$$(A\mathbf{v})_i = \sum_{j=1}^n a_{ij} v_j$$

Equivalently: $A\mathbf{v} = v_1 \mathbf{a}_1 + \cdots + v_n \mathbf{a}_n$ where $\mathbf{a}_j$ are columns of $A$.

A linear system $A\mathbf{x} = \mathbf{b}$ (Equation (7.5), page 125) is just the matrix-vector equation, see [[math/lecture-11/linear-systems|Linear Systems]].

## Matrix-Matrix Product (Definition 7.2.2 and Equation (7.6), pages 125-126)

For $A \in F^{m \times n}$, $B \in F^{n \times \ell}$ (Equation (7.6)):

$$(AB)_{ij} = \sum_{r=1}^n a_{ir} b_{rj}$$

Equivalently: $AB = [A\mathbf{b}_1 \;\cdots\; A\mathbf{b}_\ell]$ where $\mathbf{b}_j$ are columns of $B$.

**Requires:** number of columns of $A$ = number of rows of $B$.

**Not commutative:** $AB \neq BA$ in general (may not even be defined both ways).

## Matrix Addition and Scalar Multiplication (Definition 7.2.3, Theorem 7.2.1, pages 127-128)

Same-size matrices (Definition 7.2.3): $(A + B)_{ij} = a_{ij} + b_{ij}$.

Scalar (Equations (7.7) and (7.8)): $(cA)_{ij} = c \cdot a_{ij}$.

Key rules (Theorem 7.2.1, parts i-v): addition commutes and associates; multiplication associates and distributes, but $AB \neq BA$.

## Transpose (Equation (7.9) and Theorem 7.2.2, pages 128-129)

$A^T \in F^{n \times m}$: $(A^T)_{ij} = a_{ji}$, i.e. swap rows and columns (satisfying Theorem 7.2.2, parts i-iii).
