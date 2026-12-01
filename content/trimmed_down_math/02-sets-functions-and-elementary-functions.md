---
title: "02. Sets, Functions & Elementary Inverses"
tags:
  - trimmed_down_math
---

# 02. Sets, Functions & Elementary Inverses

(book section 2.1-2.3, pages 16-35; full notes: [[math/lecture-03/index|Lecture 3]], [[math/lecture-06/index|Lecture 6]])

## Sets & Operations (Section 2.1, pages 16-21)

- **Number sets:** $\mathbb{N} = \{1, 2, 3, \dots\}$ (note: $0 \notin \mathbb{N}$ in this book; $\mathbb{N}_0 = \{0,1,2,\dots\}$), $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$, with $\mathbb{N} \subsetneq \mathbb{Z} \subsetneq \mathbb{Q} \subsetneq \mathbb{R} \subsetneq \mathbb{C}$.
- **Intervals:** closed $[a,b]$, half-open $[a,b[$ and $]a,b]$, open $]a,b[$ ($\pm\infty$ never included).
- **Set equality (Lemma 2.1.1, page 18):** $A = B \iff A \subseteq B \land A \supseteq B$.
- **Intersection (Eq (2.1)):** $A \cap B = \{x \mid x \in A \land x \in B\}$ (disjoint if $A \cap B = \varnothing$).
- **Union (Eq (2.2)):** $A \cup B = \{x \mid x \in A \lor x \in B\}$.
- **Set difference:** $A \setminus B = \{x \mid x \in A \land x \notin B\}$.
- **Cartesian power / tuples (Eq (2.3)):** $A^n = \{(a_1, \dots, a_n) \mid a_i \in A\}$ (order and duplicates matter in tuples, unlike sets).
- **Set algebra (Theorem 2.1.2, Eqs (2.4)-(2.11), page 21):** $\cap$ and $\cup$ are idempotent, commutative, associative, and distribute over each other.

## Functions, Injectivity, Surjectivity, Inverses (Section 2.2-2.3, pages 22-28)

For $f: A \to B$ ($A$ = domain, $B$ = codomain, $f(A) = \{f(a) \mid a \in A\} \subseteq B$ = image/range):
- **Composition associativity (Lemma 2.2.1, page 24):** $(f \circ g) \circ h = f \circ (g \circ h)$, where $(g \circ f)(a) = g(f(a))$ ($f$ applied first).
- **Injective (one-to-one):** $a_1 \neq a_2 \Rightarrow f(a_1) \neq f(a_2)$, equivalently $f(a_1) = f(a_2) \Rightarrow a_1 = a_2$ (by Theorem 1.3.4, Eq (1.21)).
- **Surjective (onto):** $\forall b \in B, \exists a \in A: f(a) = b \iff f(A) = B$.
- **Bijective:** both injective and surjective.
- **Inverse function (Definition 2.2.1, page 26):** $f^{-1}: B \to A$ satisfies $f \circ f^{-1} = \operatorname{id}_B$ and $f^{-1} \circ f = \operatorname{id}_A$.
- **Existence criterion (Lemma 2.2.2, page 26):** $f$ has an inverse function $\iff f$ is bijective.
- **Monotonicity criterion (Lemma 2.3.1, Eqs (2.12)-(2.13), page 28):** On $A, B \subseteq \mathbb{R}$, if $f$ is strictly increasing ($a_1 < a_2 \Rightarrow f(a_1) < f(a_2)$, Eq (2.12)) or strictly decreasing ($a_1 < a_2 \Rightarrow f(a_1) > f(a_2)$, Eq (2.13)), then $f$ is **injective**.
  - **Open-ended recipe to prove $f$ has an inverse:** (1) show $f$ is strictly monotone (Lemma 2.3.1 $\Rightarrow$ injective) or solve $f(a_1)=f(a_2)\Rightarrow a_1=a_2$; (2) show $f(A) = B$ (surjective); (3) conclude bijective $\Rightarrow$ invertible by Lemma 2.2.2, then solve $y = f(x)$ for $x$.

## Elementary Functions & Restricted Inverse Branches (Examples 2.3.1-2.3.3, pages 29-35)

| Function | Natural Domain $\to$ Codomain | Bijective? | Restricted Domain $\to$ Codomain | Inverse (Range!) | Ref |
|---|---|---|---|---|---|
| $x^2$ | $\mathbb{R} \to \mathbb{R}$ | No | $\mathbb{R}_{\ge 0} \to \mathbb{R}_{\ge 0}$ | $\sqrt{x}: \mathbb{R}_{\ge 0} \to \mathbb{R}_{\ge 0}$ | Ex 2.3.1 |
| $e^x$ | $\mathbb{R} \to \mathbb{R}_{>0}$ | **Yes** | $\mathbb{R} \to \mathbb{R}_{>0}$ | $\ln x: \mathbb{R}_{>0} \to \mathbb{R}$ | Ex 2.3.2 |
| $\sin x$ | $\mathbb{R} \to [-1, 1]$ | No | $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right] \to [-1, 1]$ | $\arcsin x \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ | Ex 2.3.3 |
| $\cos x$ | $\mathbb{R} \to [-1, 1]$ | No | $[0, \pi] \to [-1, 1]$ | $\arccos x \in [0, \pi]$ | Ex 2.3.3 |
| $\tan x = \frac{\sin x}{\cos x}$ | $\mathbb{R}\setminus\{\frac{\pi}{2}+k\pi\} \to \mathbb{R}$ | No | $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right) \to \mathbb{R}$ | $\arctan x \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ | Ex 2.3.3 |

**MC Trap:** $\arcsin(\sin x) = x$ **only** if $x \in [-\frac{\pi}{2}, \frac{\pi}{2}]$; $\arccos(\cos x) = x$ **only** if $x \in [0, \pi]$; $\arctan(\tan x) = x$ **only** if $x \in (-\frac{\pi}{2}, \frac{\pi}{2})$. Also $\ln(e^x) = x$ ($\forall x \in \mathbb{R}$) and $e^{\ln x} = x$ ($\forall x > 0$).
