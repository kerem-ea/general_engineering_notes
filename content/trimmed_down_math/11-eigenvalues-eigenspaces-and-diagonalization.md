---
title: "11. Eigenvalues, Eigenspaces & Diagonalization"
tags:
  - trimmed_down_math
---

# 11. Eigenvalues, Eigenspaces & Diagonalization

(book section 12.1-12.4, pages 219-236; full notes: [[math/lecture-21/index|Lecture 21]], [[math/lecture-22/index|Lecture 22]])

## Eigenvalues, Characteristic Polynomial & Eigenspaces (Sections 12.1-12.2, pages 219-230)

- **Eigenpair (Definitions 12.1.1-12.1.2, pages 219-220):** $\lambda \in \mathbb{F}$ is an **eigenvalue** and $\mathbf{v} \neq \mathbf{0}$ an **eigenvector** if $L(\mathbf{v}) = \lambda\mathbf{v}$ (or $A\mathbf{v} = \lambda\mathbf{v}$).
  **MC Trap:** $\mathbf{v} = \mathbf{0}$ is **never** an eigenvector, whereas $\lambda = 0$ **can** be an eigenvalue (iff $A$ is singular / non-invertible!).
- **Characteristic polynomial & equation (Theorem 12.1.1, Definition 12.1.3, pages 222, 225):**
  $$p_A(Z) = \det(A - Z I_n), \qquad \lambda \text{ is an eigenvalue of } A \iff \det(A - \lambda I_n) = 0$$
  For $A \in \mathbb{C}^{n\times n}$: $\sum \lambda_i = \operatorname{tr}(A)$ and $\prod \lambda_i = \det(A) = p_A(0)$. Eigenvalues of triangular/diagonal matrices are the diagonal entries.
- **Basis invariance (Theorem 12.1.2, Lemma 12.1.3, Theorem 12.1.4, Corollary 12.1.5, pages 223-225):** For any bases $\beta, \gamma$, $p_{{}_\beta[L]_\beta}(Z) = p_{{}_\gamma[L]_\gamma}(Z)$ and $\det{}_\beta[L]_\beta = \det{}_\gamma[L]_\gamma$; $\lambda$ is an eigenvalue of $L$ iff it is an eigenvalue of ${}_\beta[L]_\beta$.
- **Eigenspace (Theorem 12.2.1, Corollary 12.2.2, Lemma 12.2.3, pages 226-227):**
  $$E_\lambda = \ker(L - \lambda\operatorname{id}_V) \le V \qquad \big(\text{for matrices: } E_\lambda = \ker(A - \lambda I_n) \le \mathbb{F}^n\big)$$
- **Algebraic & Geometric Multiplicity (Definition 12.2.1, page 229):**
  - $\operatorname{am}(\lambda)$ = root multiplicity of $\lambda$ in $p_A(Z)$.
  - $\operatorname{gm}(\lambda) = \dim E_\lambda = n - \rho(A - \lambda I_n)$.
- **Fundamental Inequality (Theorem 12.2.4, page 229):**
  $$1 \le \operatorname{gm}(\lambda) \le \operatorname{am}(\lambda) \le n$$
- **Independence across distinct eigenvalues (Lemma 12.3.1, Eqs (12.2)-(12.3), page 230):** Concatenating ordered bases of $E_{\lambda_1}, \dots, E_{\lambda_r}$ for distinct eigenvalues $\lambda_i$ gives a **linearly independent** list.

## Diagonalizability & Powers (Sections 12.3-12.4, pages 230-236)

- **Diagonalizable (Definition 12.3.1, page 230):** $L$ is diagonalizable iff $V$ has an ordered **eigenbasis** $\beta$ (so ${}_\beta[L]_\beta = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$); $A \in \mathbb{F}^{n\times n}$ is diagonalizable iff $\exists$ invertible $Q$ with $Q^{-1}AQ = \Lambda$ diagonal ($A = Q\Lambda Q^{-1}$).
- **Necessary & Sufficient Criteria (Lemma 12.3.2, Theorem 12.3.3, Corollary 12.3.4, pages 231-233):** $A \in \mathbb{F}^{n\times n}$ (or $L$) is diagonalizable over $\mathbb{F}$ **if and only if**:
  1. $p_A(Z)$ splits completely into linear factors over $\mathbb{F}$, **AND**
  2. $\operatorname{gm}(\lambda_i) = \operatorname{am}(\lambda_i)$ for every distinct eigenvalue $\lambda_i$ (equivalently $\sum_i \dim E_{\lambda_i} = n$).
- **Complex case (Corollary 12.3.5, page 233):** Over $\mathbb{C}$, condition 1 always holds (FTA), so $A$ is diagonalizable over $\mathbb{C} \iff \operatorname{am}(\lambda_i) = \operatorname{gm}(\lambda_i)$ for all $\lambda_i$.
- **Distinct eigenvalues shortcut:** If $A$ has $n$ distinct eigenvalues in $\mathbb{F}$, then every $\operatorname{am}=1 \implies \operatorname{gm}=1$, so $A$ is **guaranteed diagonalizable** (sufficient, not necessary: $I_n$ has one eigenvalue).
- **Similarity invariants ($B = P^{-1}AP$):** Same $p(Z)$, eigenvalues, $\operatorname{am}, \operatorname{gm}$, $\det$, $\operatorname{tr}$, rank, nullity.
- **Matrix powers (Lemma 12.4.2, page 235):** If $A = Q\Lambda Q^{-1}$ with $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, then $A^k = Q\Lambda^k Q^{-1}$ where $\Lambda^k = \operatorname{diag}(\lambda_1^k, \dots, \lambda_n^k)$.

### Open-Ended Diagonalization Recipe
1. Compute $p_A(Z) = \det(A - Z I_n)$ and find all roots $\lambda_i$ with $\operatorname{am}(\lambda_i)$ (check roots lie in $\mathbb{F}$!).
2. For each $\lambda_i$, solve $(A - \lambda_i I_n)\mathbf{v} = \mathbf{0}$ (RREF) to get a basis of $E_{\lambda_i}$ and $\operatorname{gm}(\lambda_i) = n - \rho(A - \lambda_i I_n)$.
3. If any $\operatorname{gm}(\lambda_i) < \operatorname{am}(\lambda_i)$ (or complex roots over $\mathbb{R}$), stop: **not diagonalizable** by Corollary 12.3.4.
4. Otherwise assemble $Q = [\mathbf{v}_1 \;\dots\; \mathbf{v}_n]$ and matching $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, so $Q^{-1}AQ = \Lambda$.
