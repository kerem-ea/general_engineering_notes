---
title: Logical Equivalence and De Morgan's Laws
tags:
  - math
---

# Logical Equivalence and De Morgan's Laws

(book section 1.3, pages 5-10)

## Logical equivalence ($\equiv$)

Two compound [[propositions-and-truth-values|propositions]] are **logically equivalent** (written $A \equiv B$) if they yield identical truth values under all possible truth assignments of their component variables. That is, $A \leftrightarrow B$ is a [[tautologies-and-contradictions|tautology]].

> [!note] Notation: $\equiv$ vs. $\iff$
> While many informal texts use $\iff$ interchangeably for logical equivalence, $\equiv$ is preferred to distinguish the metalogical relation of equivalence from the object-level [[implications-and-logical-consequence#Biconditional|biconditional connective]] ($P \leftrightarrow Q$).

For example, $(Q \land \neg P) \lor P \equiv Q \lor P$ (Example 1.2.2, Example 1.3.2, and Example 1.3.4):

| $P$ | $Q$ | $\neg P$ | $Q \land \neg P$ | $(Q \land \neg P) \lor P$ | $Q \lor P$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $T$ | $T$ | $F$ | $F$ | $T$ | $T$ |
| $T$ | $F$ | $F$ | $F$ | $T$ | $T$ |
| $F$ | $T$ | $T$ | $T$ | $T$ | $T$ |
| $F$ | $F$ | $T$ | $F$ | $F$ | $F$ |

Because the columns for $(Q \land \neg P) \lor P$ and $Q \lor P$ match for every row, the two expressions are logically equivalent.

## Algebraic laws of propositional logic (Theorem 1.3.1)

By Theorem 1.3.1 (pages 7-8), for logical propositions $P, Q, R$:

- **Idempotent laws:**
  - $P \land P \equiv P$ (Equation (1.1))
  - $P \lor P \equiv P$ (Equation (1.2))
- **Commutative laws:**
  - $P \land Q \equiv Q \land P$ (Equation (1.3))
  - $P \lor Q \equiv Q \lor P$ (Equation (1.4))
- **Associative laws:**
  - $(P \land Q) \land R \equiv P \land (Q \land R)$ (Equation (1.5))
  - $(P \lor Q) \lor R \equiv P \lor (Q \lor R)$ (Equation (1.6))
- **Distributive laws:**
  - $P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R)$ (Equation (1.7))
  - $P \lor (Q \land R) \equiv (P \lor Q) \land (P \lor R)$ (Equation (1.8))

These algebraic properties parallel [[logical-operations|basic logical operations]] and provide the foundation used when solving equations via [[math/lecture-02/absolute-value-equations-and-tautologies|tautologies]].

## De Morgan's laws (Theorem 1.3.2)

By Theorem 1.3.2 (page 9), negating a conjunction yields a disjunction of negations, and negating a disjunction yields a conjunction of negations (also with double negation $P \Leftrightarrow \neg(\neg P)$, Equation (1.11)):

$$
\neg(P \land Q) \equiv \neg P \lor \neg Q \quad \text{(Equation (1.13))}
$$

$$
\neg(P \lor Q) \equiv \neg P \land \neg Q \quad \text{(Equation (1.12))}
$$

## Connection to Boolean algebra

In Boolean arithmetic:

- Conjunction ($\land$) corresponds to multiplication: $1 \times 1 = 1$, $1 \times 0 = 0$.
- Disjunction ($\lor$) corresponds to addition capped at $1$: $\min(1, A + B)$.