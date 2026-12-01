---
title: "10. Linear Maps & Mapping Matrices"
tags:
  - trimmed_down_math
---

# 10. Linear Maps & Mapping Matrices

(book section 11.0-11.4, pages 196-218; full notes: [[math/lecture-19/index|Lecture 19]], [[math/lecture-20/index|Lecture 20]])

## Linear Maps, Kernel & Image (Sections 11.0-11.2, pages 196-206)

- **Linearity axioms (Definition 11.0.1, page 196):** $L: V_1 \to V_2$ is linear iff:
  (i) $L(\mathbf{u} + \mathbf{v}) = L(\mathbf{u}) + L(\mathbf{v})$ and (ii) $L(c\mathbf{u}) = cL(\mathbf{u})$ (equivalently $L(c_1\mathbf{u}+c_2\mathbf{v}) = c_1L(\mathbf{u})+c_2L(\mathbf{v})$).
- **Automatic tests (Eqs (11.1)-(11.2), page 196):** $L(\mathbf{0}_{V_1}) = \mathbf{0}_{V_2}$ and $L(-\mathbf{u}) = -L(\mathbf{u})$.
  **MC Quick Rejection:** If $L(\mathbf{0}) \neq \mathbf{0}$ (e.g., $x \mapsto 2x + 1$), $L$ is immediately **not linear**!
- **Matrix linear map (Definition 11.1.1, Lemma 11.1.1, page 197):** $L_A(\mathbf{v}) = A\mathbf{v}$ is always linear, with $\ker(L_A) = \ker A$ (**Definition 11.1.2**, Eq (11.3)) and $\operatorname{image}(L_A) = \operatorname{colsp} A$ (**Lemma 11.1.2**, page 201).
- **Kernel (Definition 11.2.1, page 205):** $\ker(L) = \{\mathbf{v} \in V_1 \mid L(\mathbf{v}) = \mathbf{0}_{V_2}\} \le V_1$.
  - **Injectivity test:** $L \text{ injective} \iff \ker(L) = \{\mathbf{0}_{V_1}\}$.
- **Image:** $\operatorname{image}(L) = \{L(\mathbf{v}) \mid \mathbf{v} \in V_1\} \le V_2$.
  - **Surjectivity test:** $L \text{ surjective} \iff \operatorname{image}(L) = V_2 \iff \dim(\operatorname{image} L) = \dim V_2$.
- **Composition (Theorem 11.2.1, page 205):** If $L_1, L_2$ are linear, $L_2 \circ L_1$ is linear.

## Mapping Matrices & Composition (Sections 11.3-11.4, pages 207-217)

Let $\beta = (\mathbf{v}_1, \dots, \mathbf{v}_n)$ be an ordered basis of $V_1$ and $\gamma = (\mathbf{w}_1, \dots, \mathbf{w}_m)$ of $V_2$.
- **Mapping matrix ${}_\gamma[L]_\beta$ (Theorem 11.3.1, Definition 11.3.1, pages 207-208):** Unique $m \times n$ matrix whose $j$-th column is $[L(\mathbf{v}_j)]_\gamma$:
  $${}_\gamma[L]_\beta = \big[\, [L(\mathbf{v}_1)]_\gamma \;\dots\; [L(\mathbf{v}_n)]_\gamma \,\big], \qquad [L(\mathbf{v})]_\gamma = {}_\gamma[L]_\beta [\mathbf{v}]_\beta$$
  On standard bases of $F^n, F^m$: $L = L_{{}_{\epsilon'}[L]_\epsilon}$ (**Corollary 11.3.2**, page 208).
- **Composition Theorem (Theorem 11.3.3, page 210):** ${}_\delta[M \circ L]_\beta = {}_\delta[M]_\gamma \cdot {}_\gamma[L]_\beta$.
- **Identity map & Change of Basis (Eq (11.6), Lemma 11.3.4, Lemma 11.3.5, pages 212-213):**
  - ${}_\gamma[\operatorname{id}_V]_\beta = {}_\gamma M_\beta$, ${}_\beta[\operatorname{id}_V]_\beta = I_n$, $({}_\gamma[\operatorname{id}_V]_\beta)^{-1} = {}_\beta[\operatorname{id}_V]_\gamma$.
  - **Basis change for general $L$ (Lemma 11.3.5):** ${}_{\gamma'}[L]_{\beta'} = {}_{\gamma'}[\operatorname{id}_{V_2}]_\gamma \cdot {}_\gamma[L]_\beta \cdot {}_\beta[\operatorname{id}_{V_1}]_{\beta'}$.
  - **For operators $L: V \to V$ (Lemma 12.1.3, page 224):** ${}_\gamma[L]_\gamma = P^{-1}\,{}_\beta[L]_\beta\,P$ where $P = {}_\beta[\operatorname{id}_V]_\gamma$.

## Kernel, Image, Rank-Nullity & Solving $L(\mathbf{v}) = \mathbf{w}$ (Section 11.4, pages 214-217)

- **Computing bases via ${}_\gamma[L]_\beta$ (Theorems 11.4.1 & 11.4.3, pages 214, 216):**
  - **Basis of $\ker(L)$:** Solve ${}_\gamma[L]_\beta \mathbf{c} = \mathbf{0}$ for basis vectors $\mathbf{c}^{(1)}, \dots, \mathbf{c}^{(k)} \in F^n$; convert each back via $\mathbf{v}^{(j)} = \sum_i c_i^{(j)}\mathbf{v}_i$.
  - **Basis of $\operatorname{image}(L)$:** Find pivot columns $j_1, \dots, j_r$ of ${}_\gamma[L]_\beta$; then $(L(\mathbf{v}_{j_1}), \dots, L(\mathbf{v}_{j_r}))$ is an ordered basis of $\operatorname{image}(L)$ (matching $\operatorname{colsp}({}_\gamma[L]_\beta)$).
- **Solving $L(\mathbf{v}) = \mathbf{w}$ (Theorems 11.4.2 & 11.4.3, pages 215-216):** Solution set $S$ is either $\emptyset$ (if $[\mathbf{w}]_\gamma \notin \operatorname{colsp}({}_\gamma[L]_\beta)$) or $\{\mathbf{v}_p + \mathbf{v}_h \mid \mathbf{v}_h \in \ker L\}$. Compute by row-reducing $[{}_\gamma[L]_\beta \mid [\mathbf{w}]_\gamma]$.
- **Rank-Nullity for linear maps (Corollary 11.4.4, page 217):**
  $$\dim(\ker L) + \dim(\operatorname{image} L) = \dim V_1$$
- **MC Dimension Traps:**
  - $\dim V_1 > \dim V_2 \implies \dim(\ker L) > 0 \implies L$ is **never injective**.
  - $\dim V_1 < \dim V_2 \implies \dim(\operatorname{image} L) < \dim V_2 \implies L$ is **never surjective**.
  - $\dim V_1 = \dim V_2 = n \implies (L \text{ injective} \iff \ker L = \{\mathbf{0}\} \iff \dim\operatorname{image} L = n \iff L \text{ surjective} \iff L \text{ bijective})$.
