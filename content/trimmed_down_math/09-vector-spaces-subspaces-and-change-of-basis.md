---
title: "09. Vector Spaces, Subspaces & Change of Basis"
tags:
  - trimmed_down_math
---

# 09. Vector Spaces, Subspaces & Change of Basis

(book section 10.1-10.5, pages 173-195; full notes: [[math/lecture-17/index|Lecture 17]], [[math/lecture-18/index|Lecture 18]])

## Abstract Vector Spaces & Bases (Sections 10.1-10.2, pages 173-185)

- **Vector space axioms (Definition 10.1.1, page 173):** 8 axioms (i-viii: addition assoc, comm, zero $\mathbf{0}$, inverse $-\mathbf{u}$; scalar assoc, $1\cdot\mathbf{u}=\mathbf{u}$, both distributivities).
- **Basic identities (Lemma 10.1.1, page 175):** $0 \cdot \mathbf{u} = \mathbf{0}$ (Eq (10.1)), $(-1)\cdot\mathbf{u} = -\mathbf{u}$ (Eq (10.2)), $c\cdot\mathbf{u} = \mathbf{0} \implies c=0 \lor \mathbf{u}=\mathbf{0}$.
- **Independence, Span, Basis (Definitions 10.2.1-10.2.4, pages 176-179):** Same definitions as $F^m$ (for infinite sets, every finite subset is independent, Def 10.2.2).
- **Common spaces & dimensions:**
  - $F^m$: standard ordered basis $\mathcal{E} = (\mathbf{e}_1, \dots, \mathbf{e}_m)$ (**Proposition 10.2.1**, page 179), $\dim_F(F^m) = m$.
  - $\mathbb{C}$ over $\mathbb{R}$: basis $(1, i)$, $\dim_\mathbb{R}(\mathbb{C}) = 2$; over $\mathbb{C}$: basis $(1)$, $\dim_\mathbb{C}(\mathbb{C}) = 1$.
  - $F^{m \times n}$: basis $(E_{ij})$, $\dim_F = mn$.
  - $P_d = \{p \in F[Z] \mid \deg p \le d\}$: monomial basis $(1, Z, \dots, Z^d)$, $\dim_F(P_d) = d + 1$.
  - $F[Z]$ and $C^\infty(\mathbb{R})$: infinite-dimensional.
- **Coordinates in abstract $V$ (Lemma 10.2.2, Definition 10.2.5, Lemma 10.2.3, pages 180-181):** $[\mathbf{v}]_\beta \in F^n$ is unique and **linear**: $[\mathbf{u} + c\mathbf{v}]_\beta = [\mathbf{u}]_\beta + c[\mathbf{v}]_\beta$.
- **Coordinate Equivalence Principle (Theorem 10.2.4, page 181):** $\mathbf{w}_1, \dots, \mathbf{w}_\ell$ are linearly independent in $V$ iff $[\mathbf{w}_1]_\beta, \dots, [\mathbf{w}_\ell]_\beta$ are linearly independent in $F^n$.
- **Dimension theorems (pages 183-184, 195):**
  - **Theorem 10.2.5:** In $\dim V = n$, any $> n$ vectors are linearly dependent.
  - **Corollary 10.2.6:** All bases of $V$ have the exact same size $n = \dim V$.
  - **Theorem 10.2.7 (Eq (10.4)) ($n$-vector shortcut):** If $\dim V = n$, then $n$ linearly independent vectors automatically span $V$ and form an ordered basis! *(Also Theorem 10.5.1, Eq (10.7): maximal lin. indep. set is a basis.)*

## Subspaces (Section 10.4, pages 188-194)

- **Subspace (Definition 10.4.1, page 189) & Subspace Test (Lemma 10.4.2, Eq (10.5), pages 189-190):** A subset $W \subseteq V$ is a subspace iff:
  1. $W \neq \emptyset$ (usually check $\mathbf{0} \in W$), and
  2. $\mathbf{u} + c\mathbf{v} \in W$ for all $\mathbf{u}, \mathbf{v} \in W$ and $c \in F$ (closed under $+$ and scalar $\cdot$).
- **Subspace dimension (Lemma 10.4.1, page 189):** $\dim W \le \dim V$, and $\dim W = \dim V \iff W = V$.
- **Span is a subspace (Proposition 10.4.3, page 191):** $\operatorname{Span}(S) \le V$.
- **Basis of $\operatorname{Span}(\mathbf{v}_1, \dots, \mathbf{v}_k) \subseteq V$ (Theorem 10.4.4, page 193):** Convert each $\mathbf{v}_j$ to $[\mathbf{v}_j]_\beta \in F^n$, row-reduce $A = [[\mathbf{v}_1]_\beta \;\dots\; [\mathbf{v}_k]_\beta]$, locate pivot columns $j_1, \dots, j_d$; then original abstract objects $(\mathbf{v}_{j_1}, \dots, \mathbf{v}_{j_d})$ form an ordered basis of $W$.

## Change-of-Basis Matrices (Section 10.3, pages 185-188)

For ordered bases $\beta = (\mathbf{v}_1, \dots, \mathbf{v}_n)$ and $\gamma = (\mathbf{w}_1, \dots, \mathbf{w}_n)$ of $V$:
$${}_\gamma M_\beta = \big[\, [\mathbf{v}_1]_\gamma \;\dots\; [\mathbf{v}_n]_\gamma \,\big] \in F^{n \times n}$$
- **Transformation law (Theorem 10.3.1, page 185):** ${}_\gamma M_\beta [\mathbf{v}]_\beta = [\mathbf{v}]_\gamma$.
- **Algebraic identities (Lemma 10.3.2, page 187):**
  (i) ${}_\delta M_\gamma \cdot {}_\gamma M_\beta = {}_\delta M_\beta$; (ii) ${}_\beta M_\beta = I_n$; (iii) $({}_\gamma M_\beta)^{-1} = {}_\beta M_\gamma$.
- **Fast computation in $F^n$:** Let $B = [\mathbf{v}_1 \;\dots\; \mathbf{v}_n]$ and $C = [\mathbf{w}_1 \;\dots\; \mathbf{w}_n]$:
  $${}_\mathcal{E} M_\beta = B, \qquad {}_\beta M_\mathcal{E} = B^{-1}, \qquad {}_\gamma M_\beta = C^{-1}B \iff [C \mid B] \xrightarrow{\text{RREF}} [I_n \mid {}_\gamma M_\beta]$$
  **MC / Exam Tip:** Notice the subscript flow reads right-to-left like function composition: $\text{new}\text{ M }\text{old}$ multiplies $[\mathbf{v}]_{\text{old}}$ to produce $[\mathbf{v}]_{\text{new}}$.
