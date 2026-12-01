---
title: "01. Logic, Tautologies & Proof Methods"
tags:
  - trimmed_down_math
---

# 01. Logic, Tautologies & Proof Methods

(book section 1.2-1.4, pages 1-14; full notes: [[math/lecture-01/index|Lecture 1]], [[math/lecture-02/index|Lecture 2]])

## Logical Connectives (Definitions 1.2.1-1.3.2, pages 2-6)

| Symbol | Name | Definition | Truth Condition |
|---|---|---|---|
| $P \land Q$ | Conjunction | Definition 1.2.1 | True iff **both** $P, Q$ are T |
| $P \lor Q$ | Disjunction | Definition 1.2.2 | False iff **both** $P, Q$ are F (inclusive OR) |
| $\neg P$ | Negation | Definition 1.2.3 | Flips T $\leftrightarrow$ F |
| $P \Rightarrow Q$ | Implication | Definition 1.3.1 | False **only** when $P$ is T and $Q$ is F |
| $P \Leftrightarrow Q$ | Bi-implication | Definition 1.3.2 | True iff $P$ and $Q$ have the **same** truth value |

**MC Trap on $P \Rightarrow Q$:** When $P$ is false (empty hypothesis), $P \Rightarrow Q$ is **automatically true** (vacuous truth).

**Tautology ($T$):** always true regardless of variable values. **Contradiction ($F$):** always false.
Two expressions are **logically equivalent** ($\equiv$) if they share identical truth-table columns (equivalently, $E_1 \Leftrightarrow E_2$ is a tautology).

## Equivalence Laws (Theorems 1.3.1-1.3.4, pages 7-10)

### Algebra of $\land$ and $\lor$ (Theorem 1.3.1, Equations (1.1)-(1.8), page 7)
- **Idempotence:** $P \land P \equiv P$ (1.1), $P \lor P \equiv P$ (1.2)
- **Commutativity:** $P \land Q \equiv Q \land P$ (1.3), $P \lor Q \equiv Q \lor P$ (1.4)
- **Associativity:** $(P \land Q) \land R \equiv P \land (Q \land R)$ (1.5), $(P \lor Q) \lor R \equiv P \lor (Q \lor R)$ (1.6)
- **Distributivity:**
  $$P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R) \quad (1.7), \qquad P \lor (Q \land R) \equiv (P \lor Q) \land (P \lor R) \quad (1.8)$$

### Negation, De Morgan & Identities (Theorems 1.3.2-1.3.3, page 9)
- **Double negation:** $\neg(\neg P) \equiv P$ (1.11)
- **De Morgan's laws:** $\neg(P \land Q) \equiv \neg P \lor \neg Q$ (1.12), $\neg(P \lor Q) \equiv \neg P \land \neg Q$ (1.13)
- **Contradiction / Excluded middle:** $P \land \neg P \equiv F$ (1.9), $P \lor \neg P \equiv T$ (1.10)
- **Identity / Domination:** $P \land T \equiv P$ (1.16), $P \lor F \equiv P$ (1.17), $P \land F \equiv F$ (1.18), $P \lor T \equiv T$ (1.19)

### Implication Rewrites (Theorem 1.3.4, Equations (1.20)-(1.23), page 10)
- **Implication to OR:** $(P \Rightarrow Q) \equiv (\neg P \lor Q)$ (1.20), useful for negating: $\neg(P \Rightarrow Q) \equiv P \land \neg Q$
- **Contrapositive:** $(P \Rightarrow Q) \equiv (\neg Q \Rightarrow \neg P)$ (1.21)
- **Bi-implication split:** $(P \Leftrightarrow Q) \equiv (P \Rightarrow Q) \land (Q \Rightarrow P)$ (1.22)
- **Contradiction:** $(P \Rightarrow Q) \equiv ((P \land \neg Q) \Rightarrow F)$ (1.23)

## When & How to Use Proof Methods (Section 1.3-1.4)

1. **Direct proof ($P \Rightarrow Q$):** Assume $P$ is true, deduce $Q$. Best when forward algebra is straightforward.
2. **Proof by contrapositive (Theorem 1.3.4, Eq (1.21)):** Assume $\neg Q$, deduce $\neg P$. Use when $P$ is negative or awkward (e.g., proving injectivity $f(a_1) = f(a_2) \Rightarrow a_1 = a_2$ instead of $a_1 \neq a_2 \Rightarrow f(a_1) \neq f(a_2)$).
3. **Proof by contradiction (Theorem 1.3.4, Eq (1.23)):** Assume $P \land \neg Q$, derive $R \land \neg R$ ($F$). Use for irrationality, uniqueness, or impossibility.
4. **Proving $P \Leftrightarrow Q$ (Theorem 1.3.4, Eq (1.22)):** Prove both $P \Rightarrow Q$ and $Q \Rightarrow P$ separately (or a chain of reversible $\iff$ steps).

## Solving Absolute Value Equations via Cases (Examples 1.4.2 & 2.2.7, pages 12-13, 28)

Definition: $|u| = u$ if $u \ge 0$, and $-u$ if $u < 0$.
**Recipe:** To solve an equation with $|A(x)|, |B(x)|$:
1. Find breakpoints where each inside expression equals $0$, partitioning $\mathbb{R}$ into disjoint intervals whose union is $\mathbb{R}$ ($P_1 \lor \dots \lor P_k \equiv T$).
2. Use $E \iff E \land (P_1 \lor \dots \lor P_k) \iff (E \land P_1) \lor \dots \lor (E \land P_k)$ (Eqs (1.16) & (1.7)).
3. Replace each $|u|$ by $+u$ or $-u$ on that interval, solve, and **discard roots outside that case interval**. Take the union of surviving solutions.
