---
title: "03. Recursion, Summations & Induction"
tags:
  - trimmed_down_math
---

# 03. Recursion, Summations & Induction

(book section 3.1-3.5, pages 36-50; full notes: [[math/lecture-04/index|Lecture 4]], [[math/lecture-10/index|Lecture 10]])

## Recursive Definitions & Key Formulas (Sections 3.1-3.3, pages 39-44)

A valid recursive definition needs (1) a base case and (2) a recursive step strictly approaching the base case.

- **Factorial (Example 3.1.1, Eq (3.1), page 39):** $\operatorname{fac}(1) = 1$, $\operatorname{fac}(n) = \operatorname{fac}(n-1)\cdot n$ ($n \ge 2$).
- **Powers (Eq (3.2), page 39):** $z^1 = z$, $z^n = z^{n-1} \cdot z$ ($n \ge 2$).
- **Fibonacci (Example 3.1.2, Eq (3.3), page 39):** $F(1)=1$, $F(2)=1$, $F(n)=F(n-1)+F(n-2)$ ($n \ge 3$).
  - **Binet's closed form (Eq (3.4), page 40):**
    $$F_n = \frac{1}{\sqrt{5}}\left(\frac{1+\sqrt{5}}{2}\right)^n - \frac{1}{\sqrt{5}}\left(\frac{1-\sqrt{5}}{2}\right)^n$$
- **Summation (Eq (3.5), page 40):** $\sum_{k=1}^1 z_k = z_1$, $\sum_{k=1}^n z_k = \left(\sum_{k=1}^{n-1} z_k\right) + z_n$ ($n > 1$).
- **Towers of Hanoi recurrence (Eq (3.8), page 44):** $T(1) = 1$, $T(n) = 2T(n-1) + 1$ ($n \ge 2$), with closed form $T(n) = 2^n - 1$.

## Mathematical Induction (Sections 3.4-3.5, pages 44-50)

### 1. Set Formulation (Theorem 3.4.1, page 44)
If $S \subseteq \mathbb{N}$ satisfies (1) $1 \in S$ and (2) $\forall n \in \mathbb{N}_{\ge 2}: (n-1 \in S \Rightarrow n \in S)$, then $S = \mathbb{N}$.

### 2. Propositional Formulation (Corollary 3.4.2, page 45)
If (1) $P(1)$ is true and (2) $\forall n \in \mathbb{N}_{\ge 2}: P(n-1) \Rightarrow P(n)$ (equivalently $P(k) \Rightarrow P(k+1)$ for $k \ge 1$), then $\forall n \in \mathbb{N}: P(n)$ is true.

### 3. General Base Case $b \in \mathbb{Z}$ (Theorem 3.5.1, page 49)
If (1) $P(b)$ is true and (2) $\forall n \in \mathbb{Z}_{\ge b+1}: P(n-1) \Rightarrow P(n)$, then $\forall n \in \mathbb{Z}_{\ge b}: P(n)$ is true (choosing $b=1$ recovers Corollary 3.4.2).

### Open-Ended Proof Template (Corollary 3.4.2 / Theorem 3.5.1)
1. State the predicate $P(n)$ and that you prove $\forall n \ge b: P(n)$ by induction on $n$ (Theorem 3.5.1, or Corollary 3.4.2 when $b = 1$).
2. **Base case ($n = b$):** Evaluate LHS and RHS at $n = b$ separately and verify $P(b)$ holds.
3. **Induction step:** Let $n \ge b + 1$ be arbitrary and state the **induction hypothesis** $P(n-1)$. Express the $n$-case in terms of the $(n-1)$-case (e.g., via Equation (3.5) for sums or the recurrence), substitute $P(n-1)$, and deduce $P(n)$.
4. Conclude: *"By Theorem 3.5.1 (or Corollary 3.4.2), $P(n)$ holds for all $n \ge b$."*

## Essential Sum Identities (Example 3.4.1 & Geometric Sum)

$$\sum_{k=1}^n k = \frac{n(n+1)}{2} \quad (\text{Example 3.4.1, page 47}), \qquad \sum_{k=0}^n q^k = \frac{q^{n+1} - 1}{q - 1} \quad (q \neq 1)$$
